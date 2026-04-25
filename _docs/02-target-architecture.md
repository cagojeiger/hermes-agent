# 02. 타겟 아키텍처

## 2.1 컴포넌트 다이어그램

```
                                                                  
  ┌────────────────────────────┐                                 
  │  외부 A2A 클라이언트들       │                                 
  │                            │                                 
  │  ┌─────┐ ┌─────┐ ┌──────┐ │                                 
  │  │CLI  │ │ Web │ │TG bot│ │ ◀── 사용자                       
  │  └─────┘ └─────┘ └──────┘ │                                 
  └─────────────┬──────────────┘                                 
                │ A2A (HTTP + JSON-RPC, 선택적 SSE)                
                ▼                                                
  ┌────────────────────────────────────────────────────────┐    
  │  에이전트 코어 (단일 프로세스)                            │    
  │                                                        │    
  │  ┌──────────────────────────────────────────────────┐  │    
  │  │ A2A 서버                                          │  │    
  │  │  • /.well-known/agent.json (정적)                 │  │    
  │  │  • POST /a2a  (message/send, tasks/get, ...)      │  │    
  │  │  • SSE /a2a/stream (선택)                         │  │    
  │  └──────────────────────────────────────────────────┘  │    
  │              │                                         │    
  │              ▼                                         │    
  │  ┌──────────────────────────────────────────────────┐  │    
  │  │ Skill 디스패처                                    │  │    
  │  │  • part.kind / message intent → skill 선택        │  │    
  │  └──────────────────────────────────────────────────┘  │    
  │              │                                         │    
  │              ▼                                         │    
  │  ┌──────────────────────────────────────────────────┐  │    
  │  │ Skill (예: chat, code, research, ...)             │  │    
  │  │  • 공용 agent_loop 헬퍼 호출                       │  │    
  │  │  • 자체 툴 정의 / 컨텍스트 빌드                     │  │    
  │  └──────────────────────────────────────────────────┘  │    
  │              │                                         │    
  │     ┌────────┼─────────┬──────────────┐                │    
  │     ▼        ▼         ▼              ▼                │    
  │  ┌────┐  ┌──────┐  ┌──────────┐  ┌──────────────┐      │    
  │  │툴   │  │SQLite│  │ 메모리    │  │로컬 명령 실행 │      │    
  │  │실행 │  │세션  │  │ 플러그인  │  │ (sandbox)    │      │    
  │  └────┘  │히스토리│  │(벡터 등) │  └──────────────┘      │    
  │          │+FTS5  │  └──────────┘                       │    
  │          └──────┘                                      │    
  │                                                        │    
  │  ┌──────────────────────────────────────────────────┐  │    
  │  │ 진화/학습 파이프라인 (백그라운드 또는 별도 트리거)  │  │    
  │  │  • insights 분석                                  │  │    
  │  │  • trajectory 압축                                │  │    
  │  │  • 메모리 적재                                    │  │    
  │  └──────────────────────────────────────────────────┘  │    
  └─────────────────┬──────────────────────────────────────┘    
                    │ HTTP (POST /complete)                       
                    ▼                                            
        ┌─────────────────────────┐                              
        │  LLM 게이트웨이          │                              
        │  • provider 어댑터       │                              
        │  • 캐싱 / 리트라이       │                              
        │  • 모델 폴백             │                              
        │  • 비용·토큰 트래킹      │                              
        └─────────────────────────┘                              
                                                                  
        ┌─────────────────────────┐  (선택, 모두 A2A로 코어와 통신) 
        │ 부가 서비스              │                              
        │  • 메시지 게이트웨이     │  (텔레그램·디스코드 → A2A로 변환)
        │  • 스케줄러              │  (정기적으로 A2A 메시지 발송)
        │  • 배치/RL 오케스트레이터 │  (트라젝토리 가져가기, 학습)
        └─────────────────────────┘                              
```

## 2.2 컴포넌트 책임표

| 컴포넌트 | 단일 책임 | 외부 의존 | 가정 의존 |
|---|---|---|---|
| A2A 서버 | A2A JSON-RPC 요청 수신·응답·태스크 상태 관리 | 없음 (in-process) | 가정 2 |
| Skill 디스패처 | 메시지를 어느 skill로 보낼지 결정 | 없음 | 가정 2 |
| Skill | 도메인별 에이전틱 작업 실행 | LLM 게이트웨이, 툴, 메모리 | 가정 4 |
| 공용 agent_loop | LLM 호출 ↔ 툴 실행 루프 | LLM 게이트웨이 | 가정 4 |
| 툴 실행기 | 정의된 툴을 안전하게 실행 | 로컬 FS / 명령 | 가정 1 (sandbox 단순화) |
| SQLite 히스토리 | 세션·메시지 영구 저장 + 검색 | 로컬 SQLite 파일 | 가정 1 (락 단순화) |
| 메모리 플러그인 | 의미적 메모리 적재·조회 | 플러그인별 (벡터DB 등) | — |
| 진화 파이프라인 | insights, 압축, 메모리 적재 | SQLite 히스토리 | 가정 1 |
| LLM 게이트웨이 | 외부 LLM API 호출 단일 진입점 | provider API들 | 가정 3 |
| 메시지 게이트웨이 (외부) | 채널 메시지 ↔ A2A 변환 | 채널 API | 가정 2 |
| 스케줄러 (외부) | 정해진 시각에 A2A 메시지 발송 | cron | — |

## 2.3 데이터 흐름 — 단순 텍스트 응답

```
사용자 입력 "안녕"
   │
   ▼
[CLI 클라이언트] ── A2A: message/send (text part) ──▶ [A2A 서버]
                                                          │
                                                          ▼
                                                  [Skill 디스패처]
                                                          │
                                                          ▼
                                              [chat skill.handle()]
                                                          │
                                              build_messages()
                                                          │
                                  ┌───────────────────────┘
                                  ▼
                          [agent_loop.run()]
                                  │
                                  ▼  HTTP POST /complete
                          [LLM 게이트웨이]
                                  │
                                  ▼  Anthropic SDK 호출
                          (외부 Anthropic API)
                                  │
                                  ▼  응답
                          [LLM 게이트웨이]
                                  │ (no tool_calls)
                                  ▼
                          [agent_loop] returns text
                                  │
                                  ▼
                          [chat skill] returns Artifact
                                  │
                                  ▼
                          [A2A 서버] 응답 빌드
                                  │
[CLI 클라이언트] ◀── A2A: result(Task, completed) ──┘
   │
   ▼
"안녕하세요!"
```

**소요 메시지**: A2A 1쌍, LLM 게이트웨이 1쌍.

## 2.4 데이터 흐름 — 툴 콜 멀티턴 + input-required

```
사용자 입력 "이 디렉토리의 파이썬 파일 개수 세줘"
   │
   ▼
[CLI] ── message/send ──▶ [A2A] ──▶ [skill.handle]
                                          │
                                  agent_loop.run()
                                          │
                                          ▼
                                  iter 1: gateway.complete(messages, tools)
                                          │
                                          ▼ tool_calls=[run_shell("find . -name '*.py'")]
                                          │
                                  agent_loop: 위험 명령 감지 → confirm 필요
                                          │
                                          ▼
                                  task.state = "input-required"
                                          │
                                  Artifact: "다음 명령 실행할까요? find . ..."
                                          │
[CLI] ◀── result(state=input-required) ◀──┘
   │
   ▼ "y" 입력
   │
[CLI] ── message/send (taskId 동일, "y") ──▶ [A2A] ──▶ [skill.resume(task)]
                                                              │
                                                  agent_loop.continue()
                                                              │
                                                  iter 2: 명령 실행
                                                              │
                                                  ▼ result: "42 files"
                                                              │
                                                  iter 3: gateway.complete(messages + tool_result)
                                                              │
                                                  ▼ text="42개 파이썬 파일이 있습니다"
                                                              │
                                                  state="completed"
[CLI] ◀── result(state=completed, text) ◀────────────────────┘
```

**소요 메시지**: A2A 2쌍 (input-required로 한 번 끊김), LLM 게이트웨이 2쌍, 툴 1회.

## 2.5 동기/비동기 정책

- **A2A 진입 → skill 종료**까지 비동기 (asyncio).
- **툴 실행**은 동기 또는 비동기 모두 허용. 동기 툴은 `asyncio.to_thread` 로 래핑.
- **LLM 게이트웨이 호출**은 비동기 (`httpx.AsyncClient`).
- **SQLite 쓰기**는 동기 (단일 유저 가정으로 락 부담 없음); 백그라운드 진화 파이프라인이 동시 쓸 때만 짧은 트랜잭션 묶음.

## 2.6 외부 의존 요약

| 외부 의존 | 종류 | 가정·정책 |
|---|---|---|
| LLM 게이트웨이 | HTTP | 같은 호스트 또는 신뢰 네트워크. 인증 토큰 1개. |
| 외부 A2A 클라이언트 | HTTP (A2A) | 신뢰 클라이언트 또는 토큰 인증 |
| 부가 서비스 (스케줄러 등) | A2A | A2A로만 통신 |
| 로컬 SQLite | 파일 | `~/.{app}/state.db` 같은 단일 파일 |
| 메모리 플러그인 | 플러그인 인터페이스 | 선택적, 끄고 시작해도 됨 |

## 2.7 디렉토리 레이아웃 제안

```
.
├── core/
│   ├── a2a/                 # A2A 서버 + AgentCard
│   │   ├── server.py
│   │   ├── methods.py       # message/send, tasks/get, tasks/cancel
│   │   └── well_known.py    # /.well-known/agent.json
│   ├── agent_loop.py        # 공용 while-loop 헬퍼
│   ├── dispatcher.py        # part.kind / intent → skill
│   ├── state/
│   │   ├── schema.sql       # SQLite 스키마 (FTS5 포함)
│   │   ├── store.py         # 세션·메시지 CRUD
│   │   └── insights.py      # 사후 분석
│   ├── trajectory/
│   │   └── compressor.py    # 학습 신호 보존 압축
│   ├── memory/
│   │   ├── base.py          # 메모리 플러그인 인터페이스
│   │   └── plugins/
│   │       └── sqlite_kv.py # 가장 단순한 디폴트
│   ├── tools/
│   │   ├── base.py          # Tool 인터페이스
│   │   └── builtins/
│   │       ├── shell.py
│   │       ├── fs.py
│   │       └── http.py
│   └── gateway_client.py    # LLM 게이트웨이 HTTP 클라이언트
├── skills/
│   ├── chat/
│   │   └── skill.py
│   └── code/
│       └── skill.py
├── _docs/                   # 이 문서들
├── llm_gateway/             # 별도 서비스 (옵션 1: 같은 리포)
│   ├── main.py
│   └── providers/
└── clients/
    └── cli/
        └── chat.py          # 최소 CLI 클라이언트
```

> **메모**: `llm_gateway/`를 별도 리포로 뽑을지 같은 리포의 다른 디렉토리에 둘지는 선택. 개발 편의로 같은 리포에 두고 별도 프로세스로 띄우는 것을 추천.

## 2.8 다음 문서

- A2A 메시지 형태와 서버 구현 → **03-a2a-protocol.md**
- 사용자 클라이언트 만드는 법 → **04-user-interaction.md**
- 게이트웨이 구현 디테일 → **05-llm-gateway.md**
