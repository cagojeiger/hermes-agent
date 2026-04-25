# 07. 자기 진화·학습 파이프라인

## 7.1 자기 진화의 4가지 입력

```
   세션 히스토리          인사이트              트라젝토리             메모리
   (raw 대화/툴 로그)  →  (요약 통계·패턴)  →  (학습용 압축본)   →   (의미적 회상)
        ↑                      ↑                    ↑                  ↑
        │                      │                    │                  │
        └─ 진행 중 세션 종료 → 사후 분석 → 압축 → 메모리·학습데이터 적재
```

각 단계는 **hermes-agent에 이미 구현돼 있고**, 패턴을 가져온다.

| 단계 | hermes-agent 모듈 | 우리 코어 위치 |
|---|---|---|
| 세션 히스토리 | `hermes_state.py` | `core/state/store.py` |
| 인사이트 | `agent/insights.py` | `core/state/insights.py` |
| 트라젝토리 압축 | `trajectory_compressor.py` | `core/trajectory/compressor.py` |
| 메모리 백엔드 | `plugins/memory/*` | `core/memory/plugins/*` |

## 7.2 세션 히스토리 — SQLite + FTS5

### 왜 SQLite + FTS5

- 단일 유저 → 분산 DB 불필요. 파일 하나로 끝.
- FTS5 → 전문 검색이 코어 내장. 메모리 회상 단순 케이스를 외부 벡터 DB 없이 시작 가능.
- 트랜잭션 → atomic write 보장.

### 스키마 (제안)

```sql
-- core/state/schema.sql
CREATE TABLE IF NOT EXISTS sessions (
    id              TEXT PRIMARY KEY,        -- task_id
    context_id      TEXT,
    skill           TEXT NOT NULL,
    started_at      INTEGER NOT NULL,        -- unix epoch
    ended_at        INTEGER,
    state           TEXT,                    -- completed/failed/canceled/...
    cost_usd        REAL DEFAULT 0,
    tokens_in       INTEGER DEFAULT 0,
    tokens_out      INTEGER DEFAULT 0
);

CREATE INDEX IF NOT EXISTS idx_sessions_started ON sessions(started_at);

CREATE TABLE IF NOT EXISTS messages (
    id              INTEGER PRIMARY KEY AUTOINCREMENT,
    session_id      TEXT NOT NULL REFERENCES sessions(id),
    seq             INTEGER NOT NULL,        -- 순번
    role            TEXT NOT NULL,           -- user/assistant/tool
    content_json    TEXT NOT NULL,           -- 원본 part 배열 그대로
    text            TEXT,                    -- FTS용으로 추출한 평문
    created_at      INTEGER NOT NULL
);

CREATE INDEX IF NOT EXISTS idx_messages_session ON messages(session_id, seq);

-- 전문 검색
CREATE VIRTUAL TABLE IF NOT EXISTS messages_fts USING fts5(
    text,
    content='messages',
    content_rowid='id'
);

CREATE TRIGGER IF NOT EXISTS messages_ai AFTER INSERT ON messages BEGIN
    INSERT INTO messages_fts(rowid, text) VALUES (new.id, new.text);
END;

CREATE TABLE IF NOT EXISTS tool_calls (
    id              INTEGER PRIMARY KEY AUTOINCREMENT,
    session_id      TEXT NOT NULL REFERENCES sessions(id),
    message_id      INTEGER REFERENCES messages(id),
    tool_name       TEXT NOT NULL,
    input_json      TEXT,
    output_text     TEXT,
    duration_ms     INTEGER,
    error           TEXT,
    created_at      INTEGER NOT NULL
);

CREATE INDEX IF NOT EXISTS idx_tool_calls_session ON tool_calls(session_id);

CREATE TABLE IF NOT EXISTS insights (
    session_id      TEXT PRIMARY KEY REFERENCES sessions(id),
    summary         TEXT,
    json            TEXT,                    -- 토큰·비용·툴 패턴 등 구조화 분석
    created_at      INTEGER NOT NULL
);

CREATE TABLE IF NOT EXISTS trajectories (
    session_id      TEXT PRIMARY KEY REFERENCES sessions(id),
    compressed_json TEXT NOT NULL,           -- 압축된 학습용 trajectory
    target_tokens   INTEGER,
    actual_tokens   INTEGER,
    created_at      INTEGER NOT NULL
);
```

### 스토어 인터페이스

```python
# core/state/store.py
import sqlite3, time, json, os
from pathlib import Path

DB_PATH = Path(os.environ.get("AGENT_DB", "~/.myagent/state.db")).expanduser()

class Store:
    def __init__(self, path: Path = DB_PATH):
        path.parent.mkdir(parents=True, exist_ok=True)
        self.conn = sqlite3.connect(path, check_same_thread=False)
        self.conn.execute("PRAGMA journal_mode=WAL")
        self.conn.execute("PRAGMA foreign_keys=ON")
        with open("core/state/schema.sql") as f:
            self.conn.executescript(f.read())

    def start_session(self, session_id: str, skill: str, context_id: str = None):
        self.conn.execute(
            "INSERT INTO sessions(id, context_id, skill, started_at) VALUES(?,?,?,?)",
            (session_id, context_id, skill, int(time.time())),
        )
        self.conn.commit()

    def append_message(self, session_id: str, seq: int, role: str, parts: list):
        text = "\n".join(p.get("text", "") for p in parts if p.get("kind") == "text")
        self.conn.execute(
            "INSERT INTO messages(session_id, seq, role, content_json, text, created_at) "
            "VALUES(?,?,?,?,?,?)",
            (session_id, seq, role, json.dumps(parts), text, int(time.time())),
        )
        self.conn.commit()

    def end_session(self, session_id: str, state: str, usage: dict, cost: float):
        self.conn.execute(
            "UPDATE sessions SET ended_at=?, state=?, tokens_in=?, tokens_out=?, cost_usd=? WHERE id=?",
            (int(time.time()), state, usage.get("input_tokens", 0),
             usage.get("output_tokens", 0), cost, session_id),
        )
        self.conn.commit()

    def search(self, query: str, limit: int = 20) -> list[dict]:
        cur = self.conn.execute(
            "SELECT m.session_id, m.seq, m.role, m.text "
            "FROM messages_fts JOIN messages m ON m.id = messages_fts.rowid "
            "WHERE messages_fts MATCH ? ORDER BY rank LIMIT ?",
            (query, limit),
        )
        return [dict(zip(["session_id", "seq", "role", "text"], row)) for row in cur]
```

> **참고할 hermes-agent 패턴**: `/home/user/hermes-agent/hermes_state.py` — SQLite + FTS5 + 메시지 압축 트리거. 우리 버전은 압축 트리거를 빼고 트라젝토리 압축은 별도 단계에서.

## 7.3 인사이트 — 사후 분석

세션이 끝날 때 자동으로 또는 백그라운드에서 분석.

```python
# core/state/insights.py
import json
from collections import Counter

def analyze_session(store, session_id: str) -> dict:
    cur = store.conn.execute(
        "SELECT role, content_json, text FROM messages WHERE session_id=? ORDER BY seq",
        (session_id,),
    )
    messages = list(cur)

    cur = store.conn.execute(
        "SELECT tool_name, duration_ms, error FROM tool_calls WHERE session_id=?",
        (session_id,),
    )
    tools = list(cur)

    cur = store.conn.execute(
        "SELECT tokens_in, tokens_out, cost_usd, started_at, ended_at FROM sessions WHERE id=?",
        (session_id,),
    )
    sess = cur.fetchone()
    if not sess:
        return {}
    tokens_in, tokens_out, cost, started, ended = sess

    tool_counter = Counter(t[0] for t in tools)
    tool_errors = sum(1 for t in tools if t[2])
    avg_tool_ms = sum(t[1] for t in tools if t[1]) / max(len(tools), 1)

    insight = {
        "tokens_in": tokens_in,
        "tokens_out": tokens_out,
        "cost_usd": cost,
        "duration_s": (ended or 0) - started,
        "messages_count": len(messages),
        "tools_used": dict(tool_counter),
        "tool_errors": tool_errors,
        "avg_tool_ms": avg_tool_ms,
    }

    # 짧은 자연어 요약 (LLM 게이트웨이 호출도 가능)
    summary = build_summary_text(messages, insight)

    store.conn.execute(
        "INSERT OR REPLACE INTO insights(session_id, summary, json, created_at) VALUES(?,?,?,?)",
        (session_id, summary, json.dumps(insight), int(__import__("time").time())),
    )
    store.conn.commit()
    return insight


def build_summary_text(messages, insight) -> str:
    # 매우 단순한 디폴트: 첫 user 메시지 + 마지막 assistant 메시지 + 통계 한 줄
    first_user = next((m[2] for m in messages if m[0] == "user"), "")
    last_assistant = next((m[2] for m in reversed(messages) if m[0] == "assistant"), "")
    return (
        f"Q: {first_user[:200]}\n"
        f"A: {last_assistant[:200]}\n"
        f"({insight['messages_count']} msgs, {insight['tokens_in']+insight['tokens_out']} tokens, "
        f"${insight['cost_usd']:.4f})"
    )
```

> **참고할 hermes-agent 패턴**: `/home/user/hermes-agent/agent/insights.py` 가 토큰 사용량, 비용, 툴 패턴, 활동 트렌드, 모델·플랫폼별 분해를 분석한다. 항목을 그대로 가져오되 우리는 쿼리 한 번으로 끝나는 단순한 형태로 시작.

## 7.4 트라젝토리 압축 — 학습 데이터 만들기

긴 대화를 학습용으로 줄이되 **학습 신호는 보존**한다. hermes-agent의 핵심 아이디어:

- **첫 턴 보존** — 작업 정의(=목표)가 들어 있음
- **마지막 턴 보존** — 결과·평가가 들어 있음
- **중간 턴 요약** — 중요한 의사결정 포인트만 남김
- **툴 호출은 서명만** (`tool_name(args_summary) → result_summary`)

```python
# core/trajectory/compressor.py
import json

def compress_session(store, session_id: str, target_tokens: int = 4000) -> dict:
    cur = store.conn.execute(
        "SELECT seq, role, content_json, text FROM messages "
        "WHERE session_id=? ORDER BY seq",
        (session_id,),
    )
    rows = list(cur)
    if not rows:
        return {}

    # 첫·마지막 턴 분리
    head = rows[:2]   # 시스템/첫 user
    tail = rows[-2:] if len(rows) > 4 else []
    middle = rows[2:-2] if len(rows) > 4 else rows[2:]

    # 중간 턴은 요약: 메시지마다 한 줄
    middle_summary = []
    for seq, role, _, text in middle:
        snippet = (text or "").strip().replace("\n", " ")[:160]
        middle_summary.append(f"[{seq}][{role}] {snippet}")

    # 툴 콜은 별도 라인
    cur = store.conn.execute(
        "SELECT tool_name, input_json, output_text, error FROM tool_calls "
        "WHERE session_id=? ORDER BY id",
        (session_id,),
    )
    tool_lines = []
    for name, inp, out, err in cur:
        inp_short = (inp or "")[:80]
        out_short = (err or out or "")[:120]
        tool_lines.append(f"- {name}({inp_short}) → {out_short}")

    compressed = {
        "head": [{"role": r[1], "text": r[3]} for r in head],
        "middle_summary": middle_summary,
        "tool_calls": tool_lines,
        "tail": [{"role": r[1], "text": r[3]} for r in tail],
    }

    actual_tokens = estimate_tokens(json.dumps(compressed, ensure_ascii=False))

    store.conn.execute(
        "INSERT OR REPLACE INTO trajectories(session_id, compressed_json, "
        "target_tokens, actual_tokens, created_at) VALUES(?,?,?,?,?)",
        (session_id, json.dumps(compressed, ensure_ascii=False),
         target_tokens, actual_tokens, int(__import__("time").time())),
    )
    store.conn.commit()
    return compressed


def estimate_tokens(s: str) -> int:
    # 4 chars ≈ 1 token (영문 기준; 한글은 다르나 근사)
    return len(s) // 4
```

> **참고할 hermes-agent 패턴**: `/home/user/hermes-agent/trajectory_compressor.py` — 첫·마지막 턴 보호, 중간 요약, 토큰 예산 맞추기.

## 7.5 메모리 플러그인

세션을 가로지르는 **의미적 회상**. 단일 유저면 단순 SQLite KV로 시작해도 충분.

### 인터페이스

```python
# core/memory/base.py
from abc import ABC, abstractmethod
from dataclasses import dataclass

@dataclass
class MemoryItem:
    id: str
    text: str
    metadata: dict
    score: float = 0.0

class MemoryBackend(ABC):
    @abstractmethod
    async def add(self, text: str, metadata: dict | None = None) -> str: ...

    @abstractmethod
    async def search(self, query: str, k: int = 5) -> list[MemoryItem]: ...

    @abstractmethod
    async def delete(self, item_id: str) -> None: ...
```

### 가장 단순한 디폴트: SQLite KV + FTS

```python
# core/memory/plugins/sqlite_kv.py
from core.memory.base import MemoryBackend, MemoryItem
import sqlite3, uuid, json, time

class SqliteKvMemory(MemoryBackend):
    def __init__(self, path: str):
        self.conn = sqlite3.connect(path)
        self.conn.executescript("""
            CREATE TABLE IF NOT EXISTS mem(
                id TEXT PRIMARY KEY,
                text TEXT NOT NULL,
                metadata TEXT,
                created_at INTEGER NOT NULL
            );
            CREATE VIRTUAL TABLE IF NOT EXISTS mem_fts USING fts5(text, content='mem', content_rowid='rowid');
        """)

    async def add(self, text, metadata=None):
        item_id = str(uuid.uuid4())
        self.conn.execute(
            "INSERT INTO mem(id, text, metadata, created_at) VALUES(?,?,?,?)",
            (item_id, text, json.dumps(metadata or {}), int(time.time())),
        )
        self.conn.commit()
        return item_id

    async def search(self, query, k=5):
        cur = self.conn.execute(
            "SELECT m.id, m.text, m.metadata FROM mem_fts "
            "JOIN mem m ON m.rowid = mem_fts.rowid "
            "WHERE mem_fts MATCH ? LIMIT ?", (query, k),
        )
        return [MemoryItem(id=row[0], text=row[1],
                            metadata=json.loads(row[2] or "{}"))
                for row in cur]

    async def delete(self, item_id):
        self.conn.execute("DELETE FROM mem WHERE id=?", (item_id,))
        self.conn.commit()
```

### 외부 메모리 백엔드 (선택)

hermes-agent의 `plugins/memory/` 에는 byterover, honcho, mem0, supermemory, hindsight, holographic, openviking, retaindb 등이 있다. 위 인터페이스를 따라 어댑터를 추가하면 swap 가능. 일단 필요할 때 추가.

## 7.6 진화 루프 (전체 흐름)

```
세션 종료 (state=completed/failed/canceled)
        │
        ▼
┌──────────────────────────┐
│ insights.analyze_session │  ── 통계·요약 적재
└─────────┬────────────────┘
          ▼
┌──────────────────────────┐
│ trajectory.compress      │  ── 학습용 압축본 적재
└─────────┬────────────────┘
          ▼
┌──────────────────────────┐
│ memory.add (선택)        │  ── 핵심 사실을 메모리에 적재
└─────────┬────────────────┘
          ▼
   다음 세션 시작 시:
   memory.search(현재 질의) → context 주입
```

### 트리거 위치

가장 단순: **세션 종료 직후 동기로** 실행 (단일 유저, 세션 길이 제한적).

```python
# core/dispatcher.py 끝부분
async def dispatch(task):
    ...
    result_msg, state = await skill.handle(task)
    store.end_session(task.id, state, total_usage, total_cost)
    if state in ("completed", "failed"):
        analyze_session(store, task.id)
        compress_session(store, task.id)
        # 메모리 적재는 skill이 명시적으로 결정하는 게 좋음
    return result_msg, state
```

성능 이슈 생기면 백그라운드 큐로 옮김.

## 7.7 학습 데이터 외부화

내장 학습은 안 한다. 학습은 **별도 RL 오케스트레이터**가 트라젝토리를 가져가서 한다.

### A2A로 트라젝토리 노출

특정 `data` 메시지로 trajectories 조회를 처리:

```python
# skills/internal/admin/skill.py (관리용 skill)
async def handle(msg, gateway, store):
    parts = msg["parts"]
    for p in parts:
        if p["kind"] == "data" and p["data"]["type"] == "list_trajectories":
            since = p["data"].get("since", 0)
            cur = store.conn.execute(
                "SELECT session_id, compressed_json FROM trajectories "
                "WHERE created_at > ? ORDER BY created_at LIMIT 100",
                (since,),
            )
            return [
                {"kind": "data", "data": {"session_id": r[0],
                                          "trajectory": json.loads(r[1])}}
                for r in cur
            ], "completed"
```

외부 RL 오케스트레이터는 단순히 A2A 클라이언트로 이 skill을 부른다. 가져간 데이터로 fine-tune 하든 RL을 돌리든 알아서.

## 7.8 진화의 어떤 단위가 "self-evolving"인가

이 설계에서 "자기 진화" = 다음의 누적:

1. **세션 → 인사이트** (자동, 매 세션)
2. **인사이트 → 메모리** (자동 또는 명시적, 회상 가능)
3. **세션 → 트라젝토리** (자동, 매 세션)
4. **트라젝토리 → skill 또는 모델 갱신** (외부 오케스트레이터 책임, 비동기)

핵심: **데이터 적재는 코어가**, **모델/skill 업데이트는 외부 오케스트레이터가**.
이 분리로 코어는 간단하게 유지.

## 7.9 백업·이전성

모든 진화 상태가 **단일 SQLite 파일** + **`skills/` 디렉토리** 에 들어간다.
백업·이전: 두 가지만 챙기면 됨.

```bash
$ tar czf backup.tar.gz ~/.myagent/state.db ./skills
```

## 7.10 다음 문서

- hermes-agent 모듈별 분류 → **08-externalization-map.md**
- 구현 순서 → **09-roadmap.md**
