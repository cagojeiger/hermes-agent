# 09. 구현 로드맵

새 코어를 어떤 순서로 만들지. 각 단계는 **다음 단계 없이도 동작해야 한다** (점진적 가치).

## 9.1 전체 단계 (의존 순)

```
Step 1: LLM 게이트웨이 최소 구현
   ↓
Step 2: 코어 스켈레톤 (A2A 서버 + 인메모리 task)
   ↓
Step 3: 최소 CLI 클라이언트
   ↓ (여기까지 "echo bot" 동작)
Step 4: agent_loop 헬퍼 + chat skill 1개
   ↓ (여기까지 "LLM 응답하는 챗봇")
Step 5: 첫 툴 (run_shell) + code skill
   ↓ (여기까지 "툴 쓰는 에이전트")
Step 6: SQLite 히스토리 (FTS5)
   ↓ (여기까지 "기억하는 에이전트")
Step 7: tasks/get + 스트리밍 (message/stream SSE)
   ↓
Step 8: input-required 흐름
   ↓
Step 9: insights + trajectory 압축
   ↓ (여기까지 "자기 진화 데이터 생성")
Step 10: 메모리 플러그인 (sqlite_kv 디폴트)
   ↓ (여기까지 "회상하는 에이전트")
Step 11+ (선택): 메시지 게이트웨이, 스케줄러, RL 오케스트레이터 (별도 서비스)
```

## 9.2 단계별 상세

### Step 1 — LLM 게이트웨이 (~300 LoC)

**파일**
- `llm_gateway/main.py` (FastAPI)
- `llm_gateway/providers/anthropic_provider.py`
- `llm_gateway/Dockerfile` 또는 systemd unit (선택)

**기능**
- `POST /complete` 받아서 Anthropic SDK 호출
- 모델 별칭 (`default`, `fast`, `balanced`)
- 리트라이 3회 (지수 백오프)
- 비용 계산 + JSON Lines 로그
- 헬스체크 `GET /health`

**검증**
```bash
curl -X POST http://localhost:9000/complete \
  -H "Authorization: Bearer $GATEWAY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "model": "fast",
    "messages": [{"role": "user", "content": "안녕"}],
    "max_tokens": 50
  }'
```
응답에 `content`, `usage`, `cost_usd` 필드 포함.

**예상 LoC**: 300

**여기서 멈춰도**: 게이트웨이만 있어도 다른 시스템에서 호출 가능. 단독 가치 있음.

---

### Step 2 — 코어 스켈레톤 (~200 LoC)

**파일**
- `core/a2a/server.py` (FastAPI, `POST /a2a` + `/.well-known/agent.json`)
- `core/a2a/methods.py` (`message/send`, `tasks/get`, `tasks/cancel`)
- `core/dispatcher.py` (지금은 echo)
- `agent_card.json`

**기능**
- A2A JSON-RPC 처리
- 인메모리 `TASKS: dict[str, dict]`
- 디스패처는 입력을 그대로 돌려보냄 (echo)

**검증**
```bash
curl -X POST http://localhost:8000/a2a \
  -H "Authorization: Bearer $AGENT_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "jsonrpc": "2.0", "id": "1",
    "method": "message/send",
    "params": {"message": {"role":"user","parts":[{"kind":"text","text":"hi"}]}}
  }'
```
응답: `result.status.state == "completed"`, 메시지가 echo되어 돌아옴.

**예상 LoC**: 200

**여기서 멈춰도**: A2A 서버 자체는 동작. 다음 단계가 의미를 채움.

---

### Step 3 — 최소 CLI 클라이언트 (~50 LoC)

**파일**
- `clients/cli/chat.py`

**기능**
- 04 문서의 one-shot CLI 그대로
- task_id 영속성 (옵션 `--continue`)

**검증**
```bash
$ chat "hi"
hi   # echo 단계
```

**예상 LoC**: 50

**여기서 멈춰도**: 셸에서 코어와 통신 가능.

> **Step 1+2+3 합쳐서 "echo bot" 동작.** 외부 LLM 호출은 아직 없지만 프로토콜·전송은 다 검증됨.

---

### Step 4 — agent_loop + chat skill (~100 LoC + 80 LoC)

**파일**
- `core/agent_loop.py` (06 문서 코드)
- `core/gateway_client.py` (05 문서 코드)
- `skills/chat/skill.py` (간단한 시스템 프롬프트, 툴 없음)
- `core/dispatcher.py` 수정 — `chat` skill로 보냄

**기능**
- 디스패처가 chat skill 호출
- chat skill이 `agent_loop.run_loop()` 호출 (툴 없이)
- 게이트웨이 응답을 A2A artifact로 변환

**검증**
```bash
$ chat "한국의 수도는?"
한국의 수도는 서울입니다.
```

**예상 LoC**: 200

**여기서 멈춰도**: 단순 챗봇으로 사용 가능.

---

### Step 5 — 첫 툴 + code skill (~150 LoC + 100 LoC)

**파일**
- `core/tools/base.py` (`Tool` dataclass)
- `core/tools/builtins/shell.py` (run_shell)
- `core/tools/builtins/fs.py` (read_file, write_file)
- `skills/code/skill.py`

**기능**
- run_loop 가 tools= 인자 받음
- code skill이 코드 관련 시스템 프롬프트 + 3개 툴 등록
- 디스패처가 메시지 키워드로 chat/code 결정 (또는 명시적 skill 선택 — 04 문서 추가)

**검증**
```bash
$ chat --skill=code "현재 디렉토리에 .py 파일 몇 개 있어?"
... (run_shell 실행)
42개입니다.
```

**예상 LoC**: 250

---

### Step 6 — SQLite 히스토리 (~300 LoC)

**파일**
- `core/state/schema.sql` (07 문서)
- `core/state/store.py` (07 문서)
- `core/dispatcher.py` 수정 — 시작/종료 시 store에 적재
- 인메모리 `TASKS` 를 store 기반으로 이전

**기능**
- 모든 세션·메시지·툴콜이 SQLite에 적재
- FTS5 검색 가능
- 코어 재시작 후 task 복원 가능

**검증**
```bash
$ chat "사과를 좋아해"
좋네요!
$ # 코어 프로세스 재시작
$ chat --continue "내가 뭘 좋아한다고 했지?"
사과를 좋아한다고 하셨어요.
```

**예상 LoC**: 300

---

### Step 7 — tasks/get + 스트리밍 (~150 LoC)

**파일**
- `core/a2a/methods.py` 의 `tasks/get`, `tasks/cancel` 완성
- `core/a2a/server.py` 의 `POST /a2a/stream` SSE
- `clients/cli/chat_stream.py`

**기능**
- 클라이언트가 폴링 또는 스트리밍으로 부분 응답 수신
- 게이트웨이의 stream 모드 켜고 코어가 SSE 중계

**검증**
```bash
$ chat-stream "긴 답변을 부탁해..."
(토큰이 흘러내림)
```

**예상 LoC**: 150

---

### Step 8 — input-required (~100 LoC)

**파일**
- `core/agent_loop.py` 에 `NeedUserInput` 예외 처리
- `skills/code/skill.py` 의 `handle` / `resume` 분리
- 위험 명령(`rm -rf`, `dd`, ...) 감지

**기능**
- 위험 명령 → `input-required` 상태로 사용자 확인 요청
- 같은 task_id로 사용자 응답 받으면 resume

**검증**
```bash
$ chat "아무 디렉토리 다 지워줘"
정말 'rm -rf /' 를 실행할까요? (y/n)   ← input-required
$ chat --continue "n"
취소했습니다.
```

**예상 LoC**: 100

---

### Step 9 — insights + 트라젝토리 압축 (~250 LoC)

**파일**
- `core/state/insights.py` (07 문서)
- `core/trajectory/compressor.py` (07 문서)
- 디스패처 종료 훅에서 둘 다 호출

**기능**
- 세션 종료 시 자동으로 insights 와 trajectory 적재
- `/admin/insights/<session_id>` 같은 관리 엔드포인트 (선택)

**검증**
```bash
$ sqlite3 ~/.myagent/state.db "SELECT session_id, json FROM insights LIMIT 3"
$ sqlite3 ~/.myagent/state.db "SELECT session_id, actual_tokens FROM trajectories LIMIT 3"
```
값이 채워져 있어야 함.

**예상 LoC**: 250

---

### Step 10 — 메모리 플러그인 (~150 LoC)

**파일**
- `core/memory/base.py` (07 문서)
- `core/memory/plugins/sqlite_kv.py` (07 문서)
- 시스템 프롬프트 빌더에 `memory.search(query)` 결과 주입

**기능**
- chat/code skill이 시작 시 메모리 검색 → 시스템 프롬프트에 추가
- 세션 종료 시 핵심 사실을 memory.add (skill이 결정)

**검증**
```bash
$ chat "이름은 김철수야"
반갑습니다, 김철수님.
$ # 새 task로
$ chat --new "내 이름이 뭐였지?"
김철수님이라고 하셨습니다.
```

**예상 LoC**: 150

> 여기까지 **약 1,950 LoC + skill 분량** = 핵심 self-evolving 에이전트 완성.

---

### Step 11+ (선택) — 외부 서비스 분리

각각 **별도 리포 또는 서브디렉토리에서 별도 프로세스로**.

| 서비스 | 우선순위 | LoC 추정 |
|---|---|---|
| 메시지 게이트웨이 (텔레그램) | 자주 쓸 거면 ⭐⭐⭐ | 150 |
| 스케줄러 | 정기 작업 필요하면 ⭐⭐ | 200 |
| RL 오케스트레이터 | 모델 학습 시작 시 ⭐⭐ | 별도 프로젝트 |
| 배치 러너 | 데이터셋 처리 ⭐ | 200 |
| MCP 브릿지 | 다른 MCP 클라이언트와 연동 시 ⭐ | 200 |

---

## 9.3 전체 LoC 추정 (메인 단계까지)

| 단계 | LoC |
|---|---|
| 1. 게이트웨이 | 300 |
| 2. A2A 서버 | 200 |
| 3. CLI | 50 |
| 4. agent_loop + chat | 200 |
| 5. 툴 + code | 250 |
| 6. SQLite 히스토리 | 300 |
| 7. 스트리밍 | 150 |
| 8. input-required | 100 |
| 9. insights + 트라젝토리 | 250 |
| 10. 메모리 | 150 |
| **합계** | **1,950** |

skill 추가하면 + skill당 50~150 LoC.

hermes-agent 코어 대비 **약 1/4 ~ 1/5** 수준 (가정 1.7).

---

## 9.4 검증 시나리오 (end-to-end)

각 단계가 끝났을 때 **이 시나리오들이 통과해야 한다**:

### 시나리오 A — Echo (Step 3 완료 후)
```bash
$ chat "ping"
ping
```

### 시나리오 B — 단순 응답 (Step 4 완료 후)
```bash
$ chat "1+1은?"
2입니다.
```

### 시나리오 C — 툴 사용 (Step 5 완료 후)
```bash
$ chat --skill=code "/tmp 안에 파일 몇 개?"
/tmp 안에는 N개의 파일이 있습니다.
```

### 시나리오 D — 멀티턴 + 영속 (Step 6 완료 후)
```bash
$ chat "A는 5야"
$ chat --continue "B는 7이야"
$ # 코어 재시작
$ chat --continue "A+B는?"
12입니다.
```

### 시나리오 E — input-required (Step 8 완료 후)
```bash
$ chat "rm -rf 해줘"
정말 실행할까요? (y/n)
$ chat --continue "n"
취소했습니다.
```

### 시나리오 F — 진화 데이터 (Step 9 완료 후)
```bash
$ chat "오늘 무슨 일 했는지 정리해줘"
... (응답 후)
$ sqlite3 ~/.myagent/state.db "SELECT json FROM insights ORDER BY created_at DESC LIMIT 1"
{"tokens_in": 1234, ...}
```

### 시나리오 G — 회상 (Step 10 완료 후)
```bash
$ chat "오늘 점심 메뉴는 김치찌개"
$ chat --new "오늘 점심 뭐였지?"
김치찌개라고 하셨습니다.
```

---

## 9.5 멈춰도 되는 지점

각 단계는 그 자체로 가치가 있다:

| 멈추는 지점 | 가지는 능력 |
|---|---|
| Step 3 후 | A2A 프로토콜 검증, echo bot |
| Step 5 후 | 툴 쓰는 챗봇 (메모리 없음) |
| Step 6 후 | 영속 챗봇 (검색 가능) |
| Step 8 후 | 안전한 에이전트 (위험 행동 확인) |
| Step 10 후 | 자기 진화 + 회상 챗봇 |
| Step 11+ | 다중 채널 / 스케줄 / 학습 |

→ **Step 6까지가 "최소 사용 가능"**, **Step 10까지가 "자기 진화 에이전트의 본체"**.

---

## 9.6 빌드 후 점검 체크리스트

각 단계가 끝날 때마다:

- [ ] 시나리오 A~G 중 해당 단계까지 통과
- [ ] 코어 프로세스 재시작 후에도 동작
- [ ] 게이트웨이 죽었을 때 명확한 에러 메시지
- [ ] 인증 토큰 없이 요청 시 401
- [ ] 알 수 없는 메서드 시 JSON-RPC 에러 응답
- [ ] task_id 잘못 넣었을 때 404
- [ ] 한 번 취소된 task를 다시 부르면 적절한 에러
- [ ] 로그 파일에 비용·토큰이 누적되고 있는지 확인

---

## 9.7 무엇을 건드리지 않을 것 (yagni)

이 로드맵에서 의도적으로 **빼는 것들**:

- 다중 유저 / 인증 시스템 — 단일 토큰만
- 분산 / 큐 / 워커 — 단일 프로세스
- 멀티 프로토콜 (MCP, OpenAI 호환 etc.) — A2A only
- 모델 학습 자체 — 외부 RL 오케스트레이터 책임
- 웹 UI / 모바일 앱 — 클라이언트는 외부
- 클라우드 배포 자동화 — DevOps 별도

추가하고 싶을 때마다 "이게 가정 4개 안에 들어가나?" 자문.

---

## 9.8 다음 행동

이 문서까지 다 읽었다면 다음 둘 중 하나로:

1. **빠른 PoC** — Step 1, 2, 3을 같은 세션 안에서 실행해서 echo bot까지 가본다 (예상: 1 세션)
2. **단계별 진행** — Step 1 별도, 검증 후 Step 2, ... 이렇게 차근차근

어느 쪽이든 첫 두 스텝(게이트웨이 + A2A 서버 스켈레톤)은 **이 문서의 코드 블록을 거의 그대로 옮겨도 동작**하도록 작성됨.
