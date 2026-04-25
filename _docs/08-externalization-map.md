# 08. hermes-agent 모듈별 분류

각 hermes-agent 모듈을 4가지 가정 하에서 어떻게 처리할지.

- **CORE** — 새 코어에 패턴/코드를 가져옴
- **EXTERNAL** — 별도 서비스로 분리해 A2A로 통신
- **REPLACE** — 기능은 유지하되 다른 구현으로 교체
- **DROP** — 가정 하에 불필요

---

## 8.1 ⚠️ 중요한 발견 — `acp_adapter/`는 A2A가 아니다

`/home/user/hermes-agent/acp_adapter/entry.py` 의 docstring과 코드는 **ACP (Agent Client Protocol)** 를 구현한다. JSON-RPC 전송이지만 메서드 이름·페이로드 구조가 A2A와 다르다.

→ 우리 가정은 "**A2A only**" 이므로, `acp_adapter`는 그대로 가져오는 게 아니라 **A2A 어댑터로 새로 작성**한다 (REPLACE).

ACP 패턴 자체(JSON-RPC 디스패치, 세션 업데이트 알림)는 참고할 만함.

---

## 8.2 CORE — 새 코어에 가져올 모듈

| 모듈 | 역할 | 가져오는 이유 |
|---|---|---|
| `run_agent.py` (`AIAgent.run_conversation`, line 8516; while 루프 line 8880) | 에이전틱 루프 | **루프는 skill 안** 가정. 30줄 helper로 단순화해서 가져옴 (06 문서) |
| `agent/` (provider 어댑터 제외) | 컨텍스트 압축, 프롬프트 빌드, 메모리 매니저 | 인지 루프의 두뇌. provider 어댑터는 게이트웨이로 |
| `agent/insights.py` | 세션 사후 분석 | 진화 입력 #2 (07 문서) |
| `trajectory_compressor.py` | 학습용 압축 | 진화 입력 #3 (07 문서) |
| `hermes_state.py` | SQLite + FTS5 세션·메시지 스토어 | 진화 입력 #1. **거의 그대로** 가져올 가치 있음 |
| `hermes_logging.py` | 세션 상관 로깅, 시크릿 redaction | 가벼운 유틸, 그대로 |
| `hermes_time.py` | 타임존 일관성 | 가벼운 유틸, 그대로 |
| `hermes_constants.py` | 공유 상수, 홈 디렉토리 해석 | 가벼운 유틸, 그대로 |
| `tools/` (76 파일 중 필요한 것만) | 툴 정의·실행 | tool-use 가 skill 안 → in-process. 처음엔 shell·fs·http 정도만 |
| `model_tools.py` | 툴 레지스트리 디스패치 | 단순 dict로 더 줄여서 가져옴 |
| `toolsets.py` | 툴 그룹화 | skill이 자기 툴 셋을 declare 하는 패턴 가져옴 |
| `skills/` | 스킬 코드 | 진화의 단위. 처음엔 chat·code 정도만 |
| `optional-skills/` | 큐레이션된 스킬 팩 | 옵션. 필요할 때 가져옴 |
| `plugins/memory/` | 메모리 백엔드 (8개 어댑터) | 인터페이스만 가져오고, 디폴트는 sqlite_kv 새로 작성 (07 문서) |
| `plugins/context_engine/` | 컨텍스트 엔진 인터페이스 | 메모리·요약 융합 포인트 |
| `environments/` (local만) | 명령 실행 백엔드 | 단일 유저 → local로 충분. docker/modal/k8s는 DROP |

### CORE에서 빼는 부분

- `agent/anthropic_adapter.py`, `bedrock_adapter.py`, `gemini_native_adapter.py`, `gemini_cloudcode_adapter.py`, `codex_responses_adapter.py` → **EXTERNAL (LLM 게이트웨이)**
- `plugins/hooks` → **DROP** (멀티 플랫폼 이벤트 시스템, 단일 유저엔 과함)

---

## 8.3 EXTERNAL — 별도 서비스로 분리

| 모듈 | 어디로 빼는지 | 코어 ↔ 서비스 통신 |
|---|---|---|
| `agent/anthropic_adapter.py` 외 4개 | → **LLM 게이트웨이** (05 문서) | HTTP `/complete` |
| `gateway/platforms/telegram.py`, `discord.py`, `whatsapp.py`, `webhook.py`, `telegram_network.py` | → **메시지 게이트웨이 서비스** | A2A (서비스가 코어에 send) |
| `hermes_cli/` (40+ 파일) | → **CLI 번들** | 별도 패키지. 셋업 마법사·프로필·인증은 런타임이 알 필요 없음 |
| `batch_runner.py` | → **배치 서비스** | A2A로 단건씩 코어 호출 |
| `mini_swe_runner.py` | → **SWE 러너 서비스** | A2A. SWE 도메인 특화 |
| `rl_cli.py` | → **RL 오케스트레이터** | A2A로 trajectories 가져가기, RL 실행은 외부 |
| `cron/` (`scheduler.py`, `jobs.json`) | → **스케줄러 서비스** | A2A로 정해진 시각에 메시지 발송 |
| `mcp_serve.py` | → **MCP 브릿지 (선택)** | A2A ↔ MCP 변환. 없어도 됨 |

### 외부 서비스 공통 패턴

각 서비스는 자기 도메인 일만 한다. 코어와는 **A2A로만** 말한다 → 코어는 누가 부르든 모름.

```
[메시지 게이트웨이]            [스케줄러]            [RL 오케스트레이터]
       │                        │                        │
       └────A2A: message/send───┼────A2A: message/send───┘
                                ▼
                            [코어]
                                │
                                └──────트라젝토리 노출용 skill──┐
                                                                  │
[RL 오케스트레이터] ────A2A: list_trajectories──────────────────┘
```

---

## 8.4 REPLACE — 다른 구현으로 교체

| 모듈 | 무엇으로 교체 | 이유 |
|---|---|---|
| `acp_adapter/` (ACP) | **A2A 어댑터** (`core/a2a/`) | 가정 2: A2A only |
| `acp_registry/` | **`/.well-known/agent.json`** 정적 파일 | A2A 디스커버리 표준 |
| `toolset_distributions.py` | **A2A AgentCard `skills[]`** | 다중 배포 협상 → AgentCard로 충분 |
| 동시성·락 코드 | **단일 프로세스 가정** + atomic write | 가정 1 |

### REPLACE 시 참고만 하고 가져오지 않을 것

- ACP의 `session/update`, `session/cancel` 메서드 시그니처 → A2A의 `tasks/*`로 매핑
- ACP의 capability 협상 → A2A AgentCard의 `capabilities`

---

## 8.5 DROP — 가정 하에 불필요

| 모듈 | 빠지는 이유 |
|---|---|
| `cli.py` (REPL) | A2A 클라이언트가 대체. 터미널은 클라이언트의 일 (04 문서) |
| `tui_gateway/` | TUI 게이트웨이. 클라이언트가 외부 |
| `ui-tui/` | TypeScript TUI. 클라이언트가 외부 |
| `web/` | React 웹 UI. 클라이언트가 외부 |
| `gateway/hooks.py` | 멀티 플랫폼 이벤트 — 단일 유저엔 과함 |
| `environments/docker`, `modal`, `k8s` | 단일 유저면 local로 충분 |
| `tinker-atropos/` | 실험·연구 도구. 코어와 무관 |
| `packaging/`, `docker/`, `nix/`, `flake.nix`, `flake.lock` | DevOps. 별도 작업 |
| `plans/` | 예시 플랜 — 우리 새 코어엔 새로 작성 |
| `plugins/hooks` 관련 | 멀티플랫폼 훅 시스템 |

> **회색 지대**: `plugins/` 전체에서 hooks만 DROP, 나머지는 CORE. 단계별로 들여다봐야 함.

---

## 8.6 모듈 처리표 (한눈에)

```
hermes-agent 루트
├── agent/                         [CORE - provider 어댑터 5개 제외]
│   ├── anthropic_adapter.py       [EXTERNAL → 게이트웨이]
│   ├── bedrock_adapter.py         [EXTERNAL → 게이트웨이]
│   ├── gemini_native_adapter.py   [EXTERNAL → 게이트웨이]
│   ├── gemini_cloudcode_adapter.py[EXTERNAL → 게이트웨이]
│   ├── codex_responses_adapter.py [EXTERNAL → 게이트웨이]
│   └── insights.py                [CORE]
├── run_agent.py                   [CORE - 30줄 helper로 축소]
├── tools/                         [CORE - 부분]
├── model_tools.py                 [CORE - 단순화]
├── toolsets.py                    [CORE]
├── skills/                        [CORE - 시작 시 1~2개만]
├── optional-skills/               [CORE - 옵션]
├── hermes_state.py                [CORE - 거의 그대로]
├── hermes_logging.py              [CORE]
├── hermes_time.py                 [CORE]
├── hermes_constants.py            [CORE]
├── trajectory_compressor.py       [CORE]
├── plugins/
│   ├── memory/                    [CORE - 인터페이스만, 디폴트 새로]
│   ├── context_engine/            [CORE]
│   └── hooks/                     [DROP]
├── environments/                  [CORE - local만, 나머지 DROP]
├── acp_adapter/                   [REPLACE → A2A 어댑터]
├── acp_registry/                  [REPLACE → /.well-known/agent.json]
├── toolset_distributions.py       [REPLACE → AgentCard skills[]]
├── gateway/                       [EXTERNAL → 메시지 게이트웨이 서비스]
│   └── platforms/{tg,discord,whatsapp,webhook}.py [EXTERNAL]
├── hermes_cli/                    [EXTERNAL → CLI 번들]
├── cli.py                         [DROP - A2A 클라이언트로 대체]
├── batch_runner.py                [EXTERNAL → 배치 서비스]
├── mini_swe_runner.py             [EXTERNAL → SWE 서비스]
├── rl_cli.py                      [EXTERNAL → RL 오케스트레이터]
├── cron/                          [EXTERNAL → 스케줄러 서비스]
├── mcp_serve.py                   [EXTERNAL (선택) → MCP 브릿지]
├── tui_gateway/                   [DROP]
├── ui-tui/                        [DROP]
├── web/                           [DROP]
├── tinker-atropos/                [DROP]
├── packaging/, docker/, nix/      [DROP - DevOps 별도]
└── plans/, scripts/, tests/       [참고만, 새로 작성]
```

---

## 8.7 검증된 사실 부록 (Phase 1 fact-check)

이 분류의 근거가 된, 실제 코드 확인 결과:

1. **`hermes_state.py`** — SQLite + FTS5 사용. docstring에 "FTS5 virtual table for fast text search across all session messages" 명시. 스키마는 `SCHEMA_SQL` 상수에 정의.

2. **`agent/`의 provider 어댑터들** — 실제 파일 5개 확인:
   - `agent/anthropic_adapter.py`
   - `agent/bedrock_adapter.py`
   - `agent/gemini_cloudcode_adapter.py`
   - `agent/gemini_native_adapter.py`
   - `agent/codex_responses_adapter.py`

3. **`run_agent.py`의 메인 루프** — `AIAgent.run_conversation()` (line 8516 부근). while 루프는 line 8880 부근의 `while (api_call_count < self.max_iterations and self.iteration_budget.remaining > 0)`. 툴 실행은 `handle_function_call()` 통해 dispatch.

4. **`acp_adapter/` 프로토콜** — **ACP (Agent Client Protocol)** 임이 확인됨. `acp_adapter/entry.py` 의 docstring에 "ACP adapter", "ACP agent server" 명시. JSON-RPC over stdout. → A2A가 아니므로 REPLACE.

5. **`trajectory_compressor.py`** — 완료된 에이전트 trajectory를 토큰 예산에 맞춰 압축. 첫·마지막 턴 보호, 중간 요약. 학습 신호 보존이 목적.

6. **`agent/insights.py`** — SQLite state DB의 세션 데이터 분석. 토큰 사용량, 비용, 툴 사용 패턴, 활동 트렌드, 모델·플랫폼별 분해.

7. **`plugins/`** —
   - `plugins/memory/` 에 8개 백엔드: byterover, honcho, mem0, supermemory, hindsight, holographic, openviking, retaindb
   - `plugins/context_engine/` 단일 entrypoint (`__init__.py`)

8. **`cron/`** —
   - `cron/jobs.json` 이 스케줄러 설정
   - `cron/scheduler.py` 가 `tick()` 으로 실행. gateway 백그라운드 스레드에서 60초마다 호출. 파일 락 사용.

9. **`gateway/platforms/`** — `telegram.py`, `telegram_network.py`, `discord.py`, `whatsapp.py`, `webhook.py` 확인.

10. **`skills/` 최상위 서브디렉토리** (확인된 25개):
    apple, autonomous-ai-agents, creative, data-science, devops, diagramming, dogfood, domain, email, feeds, gaming, gifs, github, index-cache, inference-sh, mcp, media, mlops, note-taking, productivity, red-teaming, research, smart-home, social-media, software-development.

---

## 8.8 다음 문서

- 위 분류를 어떤 순서로 구현할지 → **09-roadmap.md**
