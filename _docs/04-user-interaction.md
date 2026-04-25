# 04. 사용자가 A2A를 어떻게 쓰는가

## 4.1 핵심 원칙

> **사용자는 A2A를 직접 보지 않는다. 클라이언트 한 겹이 사용자 ↔ A2A 사이를 번역한다.**

A2A는 "에이전트끼리"의 프로토콜이지만, 우리 설계에서는 **사람 입장의 클라이언트도 그냥 또 하나의 A2A 화자**로 본다. 사용자에게는 평범한 채팅 인터페이스로 보이고, 뒤에서 클라이언트가 JSON-RPC를 만든다.

```
사람 ──입력──▶ [클라이언트] ──A2A──▶ 에이전트 코어
사람 ◀─렌더── [클라이언트] ◀─A2A── 에이전트 코어
```

## 4.2 클라이언트 옵션 비교

| 클라이언트 | 사용자 경험 | 구현 난이도 | 권장 시점 |
|---|---|---|---|
| **터미널 CLI (one-shot)** | `$ chat "안녕"` | ★ (~50 LoC) | 첫 동작 확인 |
| **터미널 REPL** | 대화형 프롬프트, 스트리밍 | ★★ (~150 LoC) | 일상 사용 |
| **웹 UI** | 브라우저 채팅창 | ★★★ | 외부 공유, 모바일 |
| **메신저 봇 (텔레그램·슬랙)** | 평소 쓰는 메신저로 대화 | ★★ | 푸시 알림 |
| **Raw curl** | 명령줄에서 JSON-RPC 직접 | ★ | 디버깅 |

핵심: **이 모두가 같은 A2A 엔드포인트로 말한다.** 코어는 누가 말 거는지 모른다.

## 4.3 최소 CLI (one-shot)

`clients/cli/chat.py`:

```python
import httpx, uuid, sys, os

AGENT = os.environ.get("AGENT_URL", "http://localhost:8000/a2a")
TOKEN = os.environ["AGENT_TOKEN"]

def send(text: str, task_id: str | None = None) -> dict:
    payload = {
        "jsonrpc": "2.0",
        "id": str(uuid.uuid4()),
        "method": "message/send",
        "params": {
            "message": {
                "role": "user",
                "parts": [{"kind": "text", "text": text}],
                **({"taskId": task_id} if task_id else {}),
            },
            "configuration": {"blocking": True},
        },
    }
    headers = {"Authorization": f"Bearer {TOKEN}"}
    r = httpx.post(AGENT, json=payload, headers=headers, timeout=120)
    r.raise_for_status()
    return r.json()["result"]

def main():
    text = " ".join(sys.argv[1:]) or sys.stdin.read()
    result = send(text)
    for part in result["status"]["message"]["parts"]:
        if part["kind"] == "text":
            print(part["text"])

if __name__ == "__main__":
    main()
```

사용:
```bash
$ chat "안녕"
안녕하세요!
```

## 4.4 REPL (대화형, taskId 지속)

```python
import httpx, uuid, os

AGENT = os.environ.get("AGENT_URL", "http://localhost:8000/a2a")
TOKEN = os.environ["AGENT_TOKEN"]

def send(text, task_id=None):
    payload = {
        "jsonrpc": "2.0", "id": str(uuid.uuid4()),
        "method": "message/send",
        "params": {
            "message": {
                "role": "user",
                "parts": [{"kind": "text", "text": text}],
                **({"taskId": task_id} if task_id else {}),
            },
            "configuration": {"blocking": True},
        },
    }
    r = httpx.post(AGENT, json=payload,
                   headers={"Authorization": f"Bearer {TOKEN}"}, timeout=300)
    r.raise_for_status()
    return r.json()["result"]

def render(result):
    state = result["status"]["state"]
    msg = result["status"].get("message")
    text = ""
    if msg:
        for p in msg.get("parts", []):
            if p["kind"] == "text":
                text += p["text"]
    return state, text

def repl():
    task_id = None
    print("(빈 줄이면 종료, /new = 새 대화)")
    while True:
        try:
            line = input("you> ").strip()
        except (EOFError, KeyboardInterrupt):
            break
        if not line:
            break
        if line == "/new":
            task_id = None
            print("[새 대화 시작]")
            continue

        result = send(line, task_id)
        task_id = result["id"]
        state, text = render(result)
        print(f"agent> {text}")
        if state == "input-required":
            print("[에이전트가 응답을 기다리고 있습니다]")

if __name__ == "__main__":
    repl()
```

## 4.5 스트리밍 클라이언트

```python
import httpx, uuid, os, json

AGENT = os.environ["AGENT_URL"].replace("/a2a", "/a2a/stream")
TOKEN = os.environ["AGENT_TOKEN"]

def stream(text, task_id=None):
    payload = {
        "jsonrpc": "2.0", "id": str(uuid.uuid4()),
        "method": "message/stream",
        "params": {
            "message": {
                "role": "user",
                "parts": [{"kind": "text", "text": text}],
                **({"taskId": task_id} if task_id else {}),
            }
        },
    }
    headers = {
        "Authorization": f"Bearer {TOKEN}",
        "Accept": "text/event-stream",
    }
    with httpx.stream("POST", AGENT, json=payload, headers=headers,
                      timeout=None) as r:
        for line in r.iter_lines():
            if not line.startswith("data: "):
                continue
            event = json.loads(line[6:])
            if event["kind"] == "message":
                for p in event["data"].get("parts", []):
                    if p["kind"] == "text":
                        print(p["text"], end="", flush=True)
            elif event["kind"] == "status-update":
                state = event["data"]["state"]
                if state in ("completed", "failed"):
                    print()  # 개행
                    return event["data"]
```

## 4.6 input-required 흐름

```
agent> 정말 이 파일을 지울까요? (y/n)   ← state=input-required
you> y                                  ← 같은 task_id로 다시 보냄
agent> 지웠습니다.                       ← state=completed
```

REPL 입장에서는 "그냥 다음 입력 받아서 보내기"이므로 별도 분기 거의 불필요. 다만 화면에 [에이전트가 응답을 기다림] 같은 힌트를 보여주면 좋음.

## 4.7 task_id를 어디에 저장하나

| 옵션 | 장단 | 권장 |
|---|---|---|
| **메모리만** | REPL 종료하면 대화 끝 | one-shot용 |
| **파일** (`~/.myagent/last_task`) | 다음 실행 시 이어감 | one-shot 모드를 자주 쓰면 |
| **환경변수** (`MYAGENT_TASK_ID`) | 셸에서 명시적 컨트롤 | 스크립트화 |
| **이름 붙은 대화** (`~/.myagent/tasks/{name}`) | 여러 대화 병행 | 본격 사용 |

추천 디폴트: **REPL은 메모리만**, **CLI one-shot은 옵션으로 마지막 task_id를 파일에 기록** (`--continue` 플래그로 이어감).

```bash
$ chat "이 코드 분석해줘 < main.py"  # 새 task
$ chat --continue "그럼 어떻게 고치면 돼?"  # 같은 task로 이어감
```

## 4.8 파일 첨부

CLI에서 파일을 보내려면:

```python
import base64

def send_with_file(text: str, file_path: str, task_id=None):
    with open(file_path, "rb") as f:
        b64 = base64.b64encode(f.read()).decode()
    parts = [
        {"kind": "text", "text": text},
        {"kind": "file", "file": {
            "name": os.path.basename(file_path),
            "mimeType": guess_mime(file_path),
            "bytes": b64,
        }},
    ]
    # ... payload 빌드 동일
```

큰 파일은 `uri` 로 보내고 에이전트가 직접 읽게 (단일 유저, 같은 머신이면 file://).

## 4.9 다중 채널 동시 사용

같은 코어에 CLI, 웹 UI, 텔레그램 봇 셋을 동시에 붙여도 다 같은 `/a2a` 엔드포인트로 말한다.

```
   CLI ────┐
   웹UI ───┼────▶ /a2a  ────▶  코어 (동일 인스턴스)
   TG 봇 ──┘
```

각 클라이언트는 **자기만의 task_id 풀**을 들고 다님 → 코어 입장에선 그냥 다른 대화일 뿐.

> **단일 유저 가정의 한계**: 셋이 동시에 같은 task에 메시지를 쏘면 인메모리 dict 동시성 문제가 생길 수 있다. 인메모리 → SQLite 옮기면 SQLite의 자체 락으로 해결되거나, 각 채널이 다른 task를 쓰면 애초에 충돌 없음.

## 4.10 텔레그램 봇 예시 (외부 서비스로)

```python
# 별도 프로세스, 별도 서비스
from telegram.ext import Application, MessageHandler, filters
import httpx, uuid, os

AGENT = "http://localhost:8000/a2a"
TOKEN = os.environ["AGENT_TOKEN"]
BOT_TOKEN = os.environ["TG_BOT_TOKEN"]
USER_TASKS: dict[int, str] = {}  # chat_id → task_id

async def handle(update, context):
    chat_id = update.effective_chat.id
    text = update.message.text
    task_id = USER_TASKS.get(chat_id)

    payload = {
        "jsonrpc": "2.0", "id": str(uuid.uuid4()),
        "method": "message/send",
        "params": {
            "message": {
                "role": "user",
                "parts": [{"kind": "text", "text": text}],
                **({"taskId": task_id} if task_id else {}),
            },
            "configuration": {"blocking": True},
        },
    }
    async with httpx.AsyncClient(timeout=120) as c:
        r = await c.post(AGENT, json=payload,
                         headers={"Authorization": f"Bearer {TOKEN}"})
    result = r.json()["result"]
    USER_TASKS[chat_id] = result["id"]
    text = result["status"]["message"]["parts"][0]["text"]
    await update.message.reply_text(text)

app = Application.builder().token(BOT_TOKEN).build()
app.add_handler(MessageHandler(filters.TEXT, handle))
app.run_polling()
```

이 봇은 **A2A 클라이언트**일 뿐. 코어에는 텔레그램 코드가 단 한 줄도 없다.

## 4.11 정리

| 사용자가 신경 쓸 것 | 클라이언트가 해주는 것 | 코어가 처리하는 것 |
|---|---|---|
| 무엇을 입력할지 | A2A JSON-RPC 빌드 | 메시지 처리 |
| 응답을 어떻게 받을지 | task_id 들고 다니기 | 태스크 상태 관리 |
| (없음 — 프로토콜 안 봄) | 인증 헤더 부착 | LLM 호출 |
| (없음) | 스트리밍 SSE 파싱 | 게이트웨이/툴 오케스트레이션 |
| (없음) | input-required 처리 | skill dispatch |

**클라이언트가 잘 만들어져 있으면 사용자는 A2A의 존재 자체를 모를 수 있다.** 이게 이 설계의 의도다.

## 4.12 다음 문서

- 코어 안에서 LLM을 어떻게 부르나 → **05-llm-gateway.md**
- skill 안의 루프 구조 → **06-agent-loop-and-tools.md**
