# 05. LLM 게이트웨이

## 5.1 왜 분리하나

코어 에이전트가 LLM provider SDK를 직접 import 하면 다음이 코어에 박힌다:

- provider 별 인증·키 관리
- 리트라이 / 백오프 / 서킷브레이커
- 레이트리밋 처리
- 모델 폴백 (Opus 죽으면 Sonnet)
- 프롬프트 캐싱 (`cache_control` 마커, TTL 추적)
- 토큰 카운팅 / 예산 관리
- provider 별 스트리밍 SSE 포맷 차이
- 비용·사용량 로깅

이 모두를 **한 군데**로 모은다. 코어는 "그냥 HTTP 한 번 쏘면 응답"만 알면 된다.

## 5.2 책임 분담

| 책임 | 코어 | 게이트웨이 |
|---|---|---|
| 메시지 빌드 (system, user, tool_result 등) | ✅ | — |
| 툴 정의 스키마 작성 | ✅ | — |
| 모델 이름 선택 | ✅ (논리적, "default") | ✅ (실제 매핑) |
| API 키 관리 | — | ✅ |
| 리트라이 / 백오프 | — | ✅ |
| 캐싱 | — | ✅ |
| 모델 폴백 | — | ✅ |
| 비용 트래킹 | — | ✅ |
| 토큰 카운팅 | (필요 시 응답에서) | ✅ |
| 스트리밍 정규화 | — | ✅ |
| **에이전틱 루프 (툴 콜 ↔ LLM 왕복)** | ✅ | ✗ 절대 안 함 |

> 마지막 줄이 핵심. 06 문서의 **옵션 C (skill 안 루프)** 와 일관됨.

## 5.3 코어 ↔ 게이트웨이 인터페이스

### 엔드포인트
```
POST {GATEWAY_URL}/complete
```

### 요청 본문

```json
{
  "model": "default",
  "messages": [
    {"role": "system", "content": "You are a helpful agent."},
    {"role": "user", "content": "안녕"}
  ],
  "tools": [
    {
      "name": "run_shell",
      "description": "Run a shell command",
      "input_schema": {
        "type": "object",
        "properties": {"cmd": {"type": "string"}},
        "required": ["cmd"]
      }
    }
  ],
  "max_tokens": 4096,
  "temperature": 0.0,
  "stream": false,
  "cache": {"ttl": 300}
}
```

| 필드 | 설명 |
|---|---|
| `model` | 논리적 이름. 게이트웨이가 실제 provider/model로 매핑 ("default" → "claude-opus-4-7") |
| `messages` | OpenAI 스타일 messages 배열로 통일 |
| `tools` | (선택) Anthropic 스타일 tool 정의를 표준으로 채택 |
| `max_tokens` / `temperature` | 그대로 전달 |
| `stream` | true면 SSE 응답 |
| `cache` | (선택) 게이트웨이의 캐시 정책 힌트 |

### 응답 본문 (비스트리밍)

```json
{
  "id": "msg_abc",
  "model_used": "claude-opus-4-7",
  "stop_reason": "tool_use",
  "content": [
    {"type": "text", "text": "검색해볼게요."},
    {"type": "tool_use", "id": "tu_1", "name": "run_shell",
     "input": {"cmd": "ls"}}
  ],
  "usage": {
    "input_tokens": 245,
    "output_tokens": 38,
    "cache_read_tokens": 100,
    "cache_creation_tokens": 0
  },
  "cost_usd": 0.0023
}
```

| 필드 | 설명 |
|---|---|
| `model_used` | 폴백 결과 실제 사용된 모델 |
| `stop_reason` | `end_turn` / `tool_use` / `max_tokens` / `stop_sequence` |
| `content` | text part + tool_use part 배열 (Anthropic 형식 유지) |
| `usage` | 토큰 카운트 (캐시 히트 정보 포함) |
| `cost_usd` | 게이트웨이가 계산해서 알려줌 |

### 응답 본문 (스트리밍)

SSE 이벤트:
```
event: text_delta
data: {"text": "안녕"}

event: text_delta
data: {"text": "하세요"}

event: tool_use_start
data: {"id": "tu_1", "name": "run_shell"}

event: tool_use_delta
data: {"id": "tu_1", "input_json_delta": "{\"cmd\":"}

event: message_stop
data: {"stop_reason": "tool_use", "usage": {...}, "cost_usd": 0.0023}
```

## 5.4 코어 측 클라이언트

```python
# core/gateway_client.py
import httpx, os
from dataclasses import dataclass

GATEWAY_URL = os.environ["GATEWAY_URL"]
GATEWAY_TOKEN = os.environ["GATEWAY_TOKEN"]

@dataclass
class CompletionResult:
    content: list[dict]
    stop_reason: str
    model_used: str
    usage: dict
    cost_usd: float

    @property
    def text(self) -> str:
        return "".join(p["text"] for p in self.content if p["type"] == "text")

    @property
    def tool_calls(self) -> list[dict]:
        return [p for p in self.content if p["type"] == "tool_use"]


class Gateway:
    def __init__(self, client: httpx.AsyncClient | None = None):
        self.client = client or httpx.AsyncClient(timeout=300)

    async def complete(self,
                       messages: list[dict],
                       tools: list[dict] | None = None,
                       model: str = "default",
                       max_tokens: int = 4096,
                       temperature: float = 0.0) -> CompletionResult:
        payload = {
            "model": model,
            "messages": messages,
            "max_tokens": max_tokens,
            "temperature": temperature,
            "stream": False,
        }
        if tools:
            payload["tools"] = tools

        r = await self.client.post(
            f"{GATEWAY_URL}/complete",
            json=payload,
            headers={"Authorization": f"Bearer {GATEWAY_TOKEN}"},
        )
        r.raise_for_status()
        data = r.json()
        return CompletionResult(
            content=data["content"],
            stop_reason=data["stop_reason"],
            model_used=data["model_used"],
            usage=data["usage"],
            cost_usd=data["cost_usd"],
        )
```

코어는 이 클래스만 쓴다. SDK import 0개.

## 5.5 게이트웨이 최소 구현 스케치

`llm_gateway/main.py` (~300 LoC, Anthropic 1개 provider만):

```python
import os, time, asyncio, json
from fastapi import FastAPI, HTTPException, Request, Header
from fastapi.responses import JSONResponse, StreamingResponse
import anthropic

app = FastAPI()
client = anthropic.AsyncAnthropic(api_key=os.environ["ANTHROPIC_API_KEY"])
EXPECTED_TOKEN = os.environ["GATEWAY_TOKEN"]

# 모델 별칭 매핑 (논리 이름 → provider 모델)
MODEL_MAP = {
    "default": "claude-opus-4-7",
    "fast": "claude-haiku-4-5-20251001",
    "balanced": "claude-sonnet-4-6",
}

# 가격표 (예시 — 실제 가격으로 갱신)
PRICING = {
    "claude-opus-4-7":      {"in": 15.0, "out": 75.0, "cache_read": 1.5},
    "claude-sonnet-4-6":    {"in": 3.0,  "out": 15.0, "cache_read": 0.3},
    "claude-haiku-4-5-20251001": {"in": 0.8, "out": 4.0, "cache_read": 0.08},
}

async def auth(authorization: str = Header(...)):
    if authorization != f"Bearer {EXPECTED_TOKEN}":
        raise HTTPException(401)


def calc_cost(model: str, usage: dict) -> float:
    p = PRICING[model]
    return (
        usage.get("input_tokens", 0)        / 1e6 * p["in"] +
        usage.get("output_tokens", 0)       / 1e6 * p["out"] +
        usage.get("cache_read_input_tokens", 0) / 1e6 * p["cache_read"]
    )


async def call_with_retry(model_name: str, **kwargs):
    last_err = None
    for attempt in range(3):
        try:
            return await client.messages.create(model=model_name, **kwargs)
        except (anthropic.APIConnectionError, anthropic.RateLimitError) as e:
            last_err = e
            await asyncio.sleep(2 ** attempt)
    raise last_err


@app.post("/complete")
async def complete(req: Request, authorization: str = Header(...)):
    await auth(authorization)
    body = await req.json()

    logical_model = body.get("model", "default")
    actual_model = MODEL_MAP.get(logical_model, logical_model)

    # Messages → Anthropic 포맷 변환
    sys_msg = None
    msgs = []
    for m in body["messages"]:
        if m["role"] == "system":
            sys_msg = m["content"]
        else:
            msgs.append(m)

    kwargs = {
        "messages": msgs,
        "max_tokens": body.get("max_tokens", 4096),
        "temperature": body.get("temperature", 0.0),
    }
    if sys_msg:
        kwargs["system"] = sys_msg
    if body.get("tools"):
        kwargs["tools"] = body["tools"]

    try:
        resp = await call_with_retry(actual_model, **kwargs)
    except anthropic.APIError as e:
        # 폴백: 다음 후보 모델로
        fallback_model = "claude-sonnet-4-6"
        if actual_model != fallback_model:
            resp = await call_with_retry(fallback_model, **kwargs)
            actual_model = fallback_model
        else:
            raise HTTPException(502, str(e))

    content = [c.model_dump() for c in resp.content]
    usage = resp.usage.model_dump()
    cost = calc_cost(actual_model, usage)

    # 비용 로깅
    log_call(logical_model, actual_model, usage, cost)

    return JSONResponse({
        "id": resp.id,
        "model_used": actual_model,
        "stop_reason": resp.stop_reason,
        "content": content,
        "usage": usage,
        "cost_usd": cost,
    })


def log_call(logical: str, actual: str, usage: dict, cost: float):
    line = json.dumps({
        "ts": time.time(),
        "logical": logical, "actual": actual,
        "usage": usage, "cost_usd": cost,
    })
    with open(os.environ.get("GATEWAY_LOG", "/tmp/gateway.log"), "a") as f:
        f.write(line + "\n")


@app.get("/health")
async def health():
    return {"ok": True}
```

> **참고할 hermes-agent 패턴**: provider별 어댑터 분리 방식은 `/home/user/hermes-agent/agent/anthropic_adapter.py`, `bedrock_adapter.py`, `gemini_native_adapter.py`, `gemini_cloudcode_adapter.py`, `codex_responses_adapter.py` 참조. 우리는 일단 Anthropic 하나로 시작하고, 두 번째 provider 추가할 때 비슷한 구조로 분리.

## 5.6 프롬프트 캐싱

Anthropic의 `cache_control` 을 게이트웨이가 자동으로 붙여준다:

```python
def add_cache_markers(messages):
    """첫 system 메시지와 마지막 user 메시지에 cache_control 부착"""
    if messages and messages[0]["role"] == "system":
        if isinstance(messages[0]["content"], str):
            messages[0]["content"] = [{
                "type": "text",
                "text": messages[0]["content"],
                "cache_control": {"type": "ephemeral"},
            }]
    # 긴 user 메시지에도 추가 가능 (4 마커 한도 주의)
    return messages
```

캐시 히트율은 로그에서 `cache_read_input_tokens / input_tokens` 로 추적.

## 5.7 모델 폴백 정책

```python
FALLBACK_CHAIN = ["claude-opus-4-7", "claude-sonnet-4-6", "claude-haiku-4-5-20251001"]

async def call_with_fallback(messages, **kwargs):
    last_err = None
    for model in FALLBACK_CHAIN:
        try:
            return await call_with_retry(model, messages=messages, **kwargs), model
        except anthropic.APIError as e:
            last_err = e
            continue
    raise last_err
```

폴백이 일어났는지는 `model_used` 응답 필드로 확인.

## 5.8 SPOF 완화

게이트웨이가 죽으면 코어가 죽는다 → 보완책:

1. **헬스체크** — 코어가 시작 시 `GET /health` 확인. 실패면 명확한 에러 메시지로 종료.
2. **로컬 폴백 모드** (선택) — 게이트웨이 부재 시 코어가 직접 SDK 호출하는 비상 경로. 코드 중복이 생기므로 권장 X. 단, 오프라인 개발용으로는 유용.
3. **같은 머신에 게이트웨이 띄우기** — 단일 유저면 supervisord나 systemd user unit으로 같이 띄움. 네트워크 구간 제거.
4. **stale-while-revalidate 캐시** — 마지막 성공 응답을 짧게 캐시. 게이트웨이 일시 장애 시 같은 입력은 그대로 응답.

## 5.9 관측 포인트

게이트웨이 한 곳에서 다음을 다 볼 수 있어야 한다:

- 매 호출의 (logical model, actual model, input tokens, output tokens, cache hit %, cost, latency)
- 모델 폴백 발생 비율
- provider별 에러율
- 누적 비용 (일/월)

가장 단순한 출력: append-only JSON Lines 로그 파일. 후에 SQLite나 ClickHouse로 옮길 수 있음.

## 5.10 인증

게이트웨이는 단일 토큰만 받는다:
- 코어와 같은 호스트면 localhost only + 토큰 1개
- 별도 호스트면 TLS + 토큰 1개

토큰 로테이션은 단일 유저 시나리오에서는 우선순위 낮음. 환경변수 갱신 + 게이트웨이 재시작으로 충분.

## 5.11 다음 문서

- 코어가 게이트웨이를 어떻게 호출하며 루프를 도는지 → **06-agent-loop-and-tools.md**
