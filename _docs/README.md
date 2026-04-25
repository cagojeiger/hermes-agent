# 자기 진화 에이전트 — 최소 설계 문서

이 문서 세트는 **hermes-agent 리포를 레퍼런스 삼아**, "자체 히스토리를 갖고 진화·학습하는 에이전트"를 **가능한 한 단순한 구조**로 다시 짜기 위한 설계 노트입니다.

## 핵심 가정 (4가지)

1. **단일 유저** — 동시성·멀티테넌시 코드 제거
2. **A2A (Agent2Agent) 프로토콜만** 외부 인터페이스로 사용
3. **외부 LLM 호출은 별도 게이트웨이**로 분리
4. **에이전틱 while-loop + tool-use 는 skill 프로세스 안**에서 실행 (게이트웨이는 stateless 1회 호출만 제공)

## 한 줄 결론

> **외부 통신은 두 종류뿐이다 — 들어오는 A2A, 나가는 LLM 게이트웨이.**

이 단순함이 디버깅·관측·교체를 다 쉽게 만든다. 코어 LoC는 hermes-agent 대비 **약 1/4 ~ 1/5** 수준으로 떨어질 것으로 추정된다.

## 전체 그림

```
┌──────────────────┐   A2A    ┌─────────────────────────────┐   HTTP   ┌──────────────┐
│  외부 클라이언트  │ ───────▶ │  에이전트 코어 (단일 프로세스)│ ───────▶ │ LLM 게이트웨이│
│ (CLI/웹/메신저)   │          │                              │          └──────────────┘
└──────────────────┘          │  • A2A 어댑터                │
       ▲                      │  • run_agent (loop+tools)   │
       │ A2A                  │  • skills + tools            │
       │                      │  • SQLite history (FTS5)     │
┌──────┴───────┐              │  • insights/compressor       │
│ 스케줄러/배치  │ ───A2A────▶ │  • plugins (memory)          │
│ /SWE/RL 등    │              └─────────────────────────────┘
└──────────────┘                              │
                                              ▼ (local exec)
                                       ┌─────────────┐
                                       │ environments│
                                       └─────────────┘
```

## 문서 인덱스

| # | 파일 | 다루는 내용 |
|---|---|---|
| 01 | [overview-and-assumptions](./01-overview-and-assumptions.md) | 왜 이 설계인가, 4가지 가정의 근거와 효과 |
| 02 | [target-architecture](./02-target-architecture.md) | 컴포넌트 책임, 데이터 흐름, 시퀀스 다이어그램 |
| 03 | [a2a-protocol](./03-a2a-protocol.md) | A2A 스펙 핵심, 구현할 메서드, 메시지 예시 |
| 04 | [user-interaction](./04-user-interaction.md) | 사용자가 A2A를 어떻게 쓰는지, 클라이언트 패턴 |
| 05 | [llm-gateway](./05-llm-gateway.md) | 게이트웨이 책임·계약·최소 구현 스케치 |
| 06 | [agent-loop-and-tools](./06-agent-loop-and-tools.md) | 루프 위치 옵션 비교, 추천 구조와 코드 |
| 07 | [self-evolution](./07-self-evolution.md) | 히스토리·인사이트·트라젝토리 학습 파이프라인 |
| 08 | [externalization-map](./08-externalization-map.md) | hermes-agent 모듈별 CORE/EXTERNAL/DROP/REPLACE |
| 09 | [roadmap](./09-roadmap.md) | 구현 우선순위, 단계별 검증 방법 |

## 읽는 순서 추천

- **이 설계가 왜 이렇게 되었는지 알고 싶다** → 01 → 02 → 06 → 07
- **바로 구현하고 싶다** → 09 → 05 → 03 → 06 → 02
- **hermes-agent 모듈 어디로 가는지 보고 싶다** → 08
- **사용자 클라이언트만 빨리 만들고 싶다** → 03 → 04

## 메모

- 모든 문서는 **한국어**로 작성됨
- 코드 블록은 가능한 한 **실제 동작 가능한 최소 예시**
- hermes-agent에서 가져온 패턴은 **파일 경로 명시**
- 미확인 추정은 "추정" 또는 "TBD" 로 표기
