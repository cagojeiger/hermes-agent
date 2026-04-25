# 03. A2A 프로토콜

## 3.1 A2A 핵심 개념

A2A (Agent2Agent) 는 에이전트 간 통신을 위한 오픈 프로토콜이다. 이 설계에서는 **사람 ↔ 에이전트 통신**도 클라이언트 한 겹을 통해 이 프로토콜로 통일한다.

### 핵심 객체

| 객체 | 역할 |
|---|---|
| **AgentCard** | 에이전트의 정체성·기능·인증 방식을 기술하는 정적 메타데이터 (`/.well-known/agent.json`) |
| **Task** | 한 번의 작업 단위. 상태머신을 가진다. |
| **Message** | 클라이언트 ↔ 에이전트 간 한 메시지. 여러 Part로 구성. |
| **Part** | 메시지의 한 조각. `text`, `file`, `data` 종류. |
| **Artifact** | 에이전트가 생성한 산출물. 여러 Part로 구성. |

### 태스크 상태머신

```
        ┌─────────────┐
        │ submitted   │  ── 클라이언트가 message/send 직후
        └──────┬──────┘
               ▼
        ┌─────────────┐
        │  working    │  ── 에이전트 처리 중
        └──┬───────┬──┘
           │       │
           │       ▼
           │  ┌──────────────┐
           │  │input-required│  ── 사용자 응답 필요, 재개 대기
           │  └──────┬───────┘
           │         │ (사용자 응답)
           │         ▼
           │   working (재개)
           │       │
           ├───────┘
           │
    ┌──────┼──────────────┬─────────────┐
    ▼      ▼              ▼             ▼
┌────────┐ ┌──────┐ ┌──────────┐ ┌──────────┐
│completed│ │failed│ │ canceled │ │ rejected │
└────────┘ └──────┘ └──────────┘ └──────────┘
```

## 3.2 우리가 구현할 메서드

JSON-RPC 2.0 over HTTP. 단일 엔드포인트 `POST /a2a` 가 모든 메서드를 받는다.

| 메서드 | 필수 | 역할 |
|---|---|---|
| `message/send` | ✅ | 메시지 보내고 응답 기다림 (블로킹) |
| `tasks/get` | ✅ | 태스크 상태·결과 조회 |
| `tasks/cancel` | ✅ | 태스크 취소 |
| `message/stream` | 선택 | SSE 스트리밍 응답 |
| `tasks/resubscribe` | 선택 | 끊긴 SSE 재구독 |

**우선순위**: `message/send` → `tasks/get` → `tasks/cancel` → 그다음 스트리밍.

## 3.3 AgentCard (`/.well-known/agent.json`)

정적 JSON 파일. 에이전트가 시작할 때 그냥 같이 서빙.

```json
{
  "name": "myagent",
  "description": "Self-evolving single-user agent",
  "version": "0.1.0",
  "url": "http://localhost:8000/a2a",
  "protocolVersion": "0.2",
  "capabilities": {
    "streaming": true,
    "pushNotifications": false,
    "stateTransitionHistory": false
  },
  "defaultInputModes": ["text/plain"],
  "defaultOutputModes": ["text/plain"],
  "skills": [
    {
      "id": "chat",
      "name": "General chat",
      "description": "Default conversation skill",
      "tags": ["chat", "default"]
    },
    {
      "id": "code",
      "name": "Code assistant",
      "description": "Read/edit code, run commands",
      "tags": ["code", "shell", "fs"]
    }
  ],
  "securitySchemes": {
    "bearer": {
      "type": "http",
      "scheme": "bearer"
    }
  },
  "security": [{"bearer": []}]
}
```

> **참고**: `skills[]` 는 A2A에서 단순 메타데이터다. 라우팅에 쓰지는 않고, 클라이언트가 "어떤 능력이 있는지" 보여주는 용도.

## 3.4 메시지 예시

### 단순 텍스트 요청

```json
{
  "jsonrpc": "2.0",
  "id": "req-001",
  "method": "message/send",
  "params": {
    "message": {
      "role": "user",
      "parts": [
        {"kind": "text", "text": "안녕"}
      ]
    },
    "configuration": {
      "blocking": true
    }
  }
}
```

### 응답

```json
{
  "jsonrpc": "2.0",
  "id": "req-001",
  "result": {
    "id": "task-7f3a",
    "contextId": "ctx-9b2c",
    "status": {
      "state": "completed",
      "message": {
        "role": "agent",
        "parts": [
          {"kind": "text", "text": "안녕하세요!"}
        ]
      },
      "timestamp": "2026-04-25T12:34:56Z"
    },
    "kind": "task"
  }
}
```

### 같은 대화 이어가기

같은 `taskId` 또는 `contextId` 를 다시 보냄.

```json
{
  "jsonrpc": "2.0",
  "id": "req-002",
  "method": "message/send",
  "params": {
    "message": {
      "role": "user",
      "taskId": "task-7f3a",
      "parts": [{"kind": "text", "text": "방금 한 말 다시"}]
    }
  }
}
```

> **정책 결정**: 우리 구현에서는 `taskId` 를 한 대화의 식별자로 사용한다. 새 대화 = 새 task. `contextId` 는 멀티 태스크가 같은 컨텍스트를 공유하는 고급 케이스에서나 쓰니 단일 유저 가정에서는 무시 가능.

### 툴-콜 결과를 다음 턴에 보낼 때

내부 루프에서 처리하므로 클라이언트는 신경 안 쓴다. 단, 툴 결과를 클라이언트가 채워줘야 하는 케이스(예: human-in-the-loop)는 `input-required` 로 처리.

### input-required 응답

```json
{
  "jsonrpc": "2.0",
  "id": "req-003",
  "result": {
    "id": "task-7f3a",
    "status": {
      "state": "input-required",
      "message": {
        "role": "agent",
        "parts": [
          {"kind": "text", "text": "정말 이 디렉토리를 지울까요? (y/n)"}
        ]
      }
    },
    "kind": "task"
  }
}
```

클라이언트는 같은 `taskId` 로 사용자 응답을 다시 `message/send` 한다.

### 파일 part 예시

```json
{
  "kind": "file",
  "file": {
    "name": "report.pdf",
    "mimeType": "application/pdf",
    "uri": "file:///tmp/report.pdf"
  }
}
```

또는 base64 inline:

```json
{
  "kind": "file",
  "file": {
    "name": "image.png",
    "mimeType": "image/png",
    "bytes": "iVBORw0KGgo..."
  }
}
```

### 구조화 데이터 part

```json
{
  "kind": "data",
  "data": {
    "type": "tool_call_request",
    "tool": "search_repo",
    "args": {"query": "TODO"}
  }
}
```

## 3.5 서버 최소 구현 스케치

```python
# core/a2a/server.py  (~150 lines)
import asyncio, uuid, json, time
from typing import Any
from fastapi import FastAPI, Request, HTTPException
from fastapi.responses import JSONResponse, FileResponse

app = FastAPI()
TASKS: dict[str, dict] = {}   # 인메모리 (단일 유저 가정)

# AgentCard 정적 서빙
@app.get("/.well-known/agent.json")
def agent_card():
    return FileResponse("agent_card.json")

@app.post("/a2a")
async def a2a(req: Request):
    body = await req.json()
    method = body.get("method")
    params = body.get("params", {})
    rid = body.get("id")

    try:
        if method == "message/send":
            result = await handle_message_send(params)
        elif method == "tasks/get":
            result = handle_tasks_get(params)
        elif method == "tasks/cancel":
            result = handle_tasks_cancel(params)
        else:
            return JSONResponse({
                "jsonrpc": "2.0", "id": rid,
                "error": {"code": -32601, "message": "Method not found"}
            })
        return JSONResponse({"jsonrpc": "2.0", "id": rid, "result": result})
    except Exception as e:
        return JSONResponse({
            "jsonrpc": "2.0", "id": rid,
            "error": {"code": -32000, "message": str(e)}
        })


async def handle_message_send(params: dict) -> dict:
    msg = params["message"]
    task_id = msg.get("taskId") or f"task-{uuid.uuid4().hex[:8]}"

    # 태스크 가져오거나 새로 만들기
    task = TASKS.get(task_id)
    if task is None:
        task = TASKS[task_id] = {
            "id": task_id,
            "contextId": f"ctx-{uuid.uuid4().hex[:8]}",
            "history": [],
            "status": {"state": "submitted"},
        }

    task["history"].append(msg)
    task["status"] = {"state": "working", "timestamp": _now()}

    # 디스패처 호출
    from core.dispatcher import dispatch
    result_msg, final_state = await dispatch(task)

    task["status"] = {
        "state": final_state,           # "completed" or "input-required"
        "message": result_msg,
        "timestamp": _now(),
    }
    return _task_view(task)


def handle_tasks_get(params: dict) -> dict:
    task_id = params["id"]
    task = TASKS.get(task_id)
    if not task:
        raise HTTPException(404, "Task not found")
    return _task_view(task)


def handle_tasks_cancel(params: dict) -> dict:
    task_id = params["id"]
    task = TASKS.get(task_id)
    if not task:
        raise HTTPException(404, "Task not found")
    task["status"] = {"state": "canceled", "timestamp": _now()}
    # TODO: 실제 비동기 작업 취소 로직 (asyncio.Task.cancel)
    return _task_view(task)


def _task_view(task: dict) -> dict:
    return {
        "id": task["id"],
        "contextId": task["contextId"],
        "status": task["status"],
        "kind": "task",
    }


def _now() -> str:
    return time.strftime("%Y-%m-%dT%H:%M:%SZ", time.gmtime())
```

> **인메모리 → 디스크 전환**: 단일 유저라도 프로세스 재시작 후 태스크가 살아있어야 하면 `TASKS` 를 SQLite 한 테이블로 옮긴다 (07 문서의 히스토리와 통합).

## 3.6 인증

단일 유저 가정에서는 **단순 Bearer 토큰** 하나로 충분.

```python
from fastapi import Header, HTTPException
import os

EXPECTED = os.environ["AGENT_TOKEN"]

async def require_token(authorization: str = Header(...)):
    if not authorization.startswith("Bearer "):
        raise HTTPException(401)
    if authorization[7:] != EXPECTED:
        raise HTTPException(401)
```

`@app.post("/a2a", dependencies=[Depends(require_token)])` 로 적용.

토큰은 환경 변수 또는 `~/.myagent/token` 같은 파일. 클라이언트는 같은 토큰을 헤더에 실어 보냄.

## 3.7 스트리밍 (선택, 나중에)

```python
from fastapi.responses import StreamingResponse

@app.post("/a2a/stream")
async def a2a_stream(req: Request):
    body = await req.json()
    if body.get("method") != "message/stream":
        raise HTTPException(400)

    async def gen():
        async for event in dispatch_streaming(body["params"]):
            # event 형식: {"kind": "status-update"|"artifact-update", "data": ...}
            yield f"data: {json.dumps(event)}\n\n"

    return StreamingResponse(gen(), media_type="text/event-stream")
```

이벤트 종류 (A2A 표준):
- `status-update` — 태스크 상태 전이
- `artifact-update` — 진행 중인 아티팩트 청크
- `message` — 에이전트 메시지 청크

## 3.8 정책 결정 요약

| 결정 사항 | 우리 선택 | 이유 |
|---|---|---|
| 대화 식별자 | `taskId` | 단일 유저 → 멀티 컨텍스트 불필요 |
| 태스크 저장 | 초기엔 인메모리, 후에 SQLite로 | 단순 시작 |
| `pushNotifications` | 미지원 | 단일 유저는 폴링/스트리밍으로 충분 |
| `stateTransitionHistory` | 미지원 (A2A 자체) | 우리 SQLite로 별도 기록 |
| 인증 | Bearer 단일 토큰 | 단순함 |
| 다중 part | 지원 | 파일 첨부 등 자연스러움 |

## 3.9 다음 문서

- 사용자 ↔ A2A 클라이언트 패턴 → **04-user-interaction.md**
- 디스패처가 호출하는 게이트웨이 → **05-llm-gateway.md**
