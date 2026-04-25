# 06. 에이전틱 루프와 툴 사용

## 6.1 문제

LLM이 한 번의 응답으로 모든 일을 끝내지 못할 때, **툴을 써서 정보를 모으고 다시 LLM에 물어보는 반복**이 필요하다. 이게 "에이전틱 루프":

```
while True:
    response = llm(messages, tools=tools)
    if response.has_tool_calls:
        for tc in response.tool_calls:
            result = execute_tool(tc)
            messages.append(tool_result(tc, result))
    else:
        return response.text
```

이 루프를 **어디에 둘 것인가** 가 아키텍처에서 가장 큰 결정.

## 6.2 옵션 A — 루프를 skill 안에 (직접)

```python
# 각 skill 내부
async def handle(msg):
    messages = build_messages(msg)
    while True:
        resp = await gateway.complete(messages, tools=tools)
        if not resp.tool_calls:
            return resp.text
        for tc in resp.tool_calls:
            result = await run_tool(tc)
            messages.append({"role": "user", "content": [
                {"type": "tool_result", "tool_use_id": tc["id"], "content": result}
            ]})
```

**장점**
- 게이트웨이는 완전 stateless ("한 번 호출 → 한 번 응답")
- 툴 실행은 skill 프로세스에서 → 로컬 자원 접근 자연스러움
- 중단·취소 자유로움
- 스트리밍·관측·디버깅 쉬움

**단점**
- 모든 skill에 루프 코드 복붙

## 6.3 옵션 B — 루프를 게이트웨이 안에 (`gateway.run`)

```python
# skill 입장
result = await gateway.run(prompt, tools=tool_specs)  # 한 번 호출
```

**장점**
- skill 코드 극단적으로 짧음

**단점 (큼)**
- 게이트웨이가 툴을 실행할 줄 알아야 함 → 두 가지 길:
  - (1) 툴 코드를 게이트웨이에 배포 (커플링 ↑, "외부 통신만 한다"는 게이트웨이 정체성 깨짐)
  - (2) 매 툴 콜마다 skill에 RPC 콜백 (홉 2배, 게이트웨이가 stateful 됨)
- 스트리밍·중단·로컬 자원 접근이 모두 까다로워짐
- 게이트웨이가 "그냥 LLM 프록시"의 단순함을 잃음

## 6.4 옵션 C — 하이브리드 (추천 ✓)

게이트웨이는 옵션 A처럼 **stateless 1회 호출**만 제공. 루프는 **공용 helper** 로 분리:

```python
# core/agent_loop.py  (~30 lines)
from typing import Callable, Awaitable
from core.gateway_client import Gateway, CompletionResult

ToolHandler = Callable[[dict], Awaitable[str]]

class MaxItersExceeded(Exception): pass
class CancellationRequested(Exception): pass

async def run_loop(
    messages: list[dict],
    tools: dict[str, ToolHandler],
    tool_specs: list[dict],
    gateway: Gateway,
    max_iters: int = 20,
    on_step: Callable | None = None,
    cancel_check: Callable[[], bool] | None = None,
) -> CompletionResult:
    for i in range(max_iters):
        if cancel_check and cancel_check():
            raise CancellationRequested()

        resp = await gateway.complete(messages=messages, tools=tool_specs)
        if on_step:
            await on_step(i, resp)

        if not resp.tool_calls:
            return resp

        # tool_use 들을 메시지에 기록
        messages.append({
            "role": "assistant",
            "content": resp.content,
        })

        # 각 tool_use 실행 후 tool_result로 다음 user 메시지 구성
        tool_results = []
        for tc in resp.tool_calls:
            handler = tools.get(tc["name"])
            if handler is None:
                result_str = f"ERROR: unknown tool {tc['name']}"
            else:
                try:
                    result_str = await handler(tc["input"])
                except Exception as e:
                    result_str = f"ERROR: {type(e).__name__}: {e}"
            tool_results.append({
                "type": "tool_result",
                "tool_use_id": tc["id"],
                "content": result_str,
            })

        messages.append({"role": "user", "content": tool_results})

    raise MaxItersExceeded(f"Loop exceeded {max_iters} iterations")
```

각 skill은 짧아진다:

```python
# skills/code/skill.py
from core.agent_loop import run_loop

TOOLS = {
    "read_file": tool_read_file,
    "write_file": tool_write_file,
    "run_shell": tool_run_shell,
}
TOOL_SPECS = [...]  # JSON schema 정의

async def handle(msg, gateway):
    messages = [
        {"role": "system", "content": SYSTEM_PROMPT},
        {"role": "user", "content": extract_text(msg)},
    ]
    result = await run_loop(messages, TOOLS, TOOL_SPECS, gateway)
    return artifact_from(result)
```

## 6.5 옵션 비교 매트릭스

| 항목 | A (직접) | B (게이트웨이) | C (하이브리드 ✓) |
|---|---|---|---|
| 게이트웨이 단순성 | ◎ | ✗ | ◎ |
| skill 코드량 | △ | ◎ | ○ |
| 툴이 로컬 자원 접근 | ◎ | ✗ | ◎ |
| 스트리밍 자연스러움 | ◎ | △ | ◎ |
| 중단/취소 | ◎ | △ | ◎ |
| 관측·디버깅 | ◎ | ✗ | ◎ |
| 테스트 용이성 | ◎ | △ | ◎ |
| 새 skill 추가 비용 | △ (복붙) | ◎ | ○ (helper import) |

→ **C 채택**.

## 6.6 핵심 원칙 (한 번 더)

> **외부 통신** (LLM API 호출) 은 게이트웨이가, **에이전틱 제어 흐름** (루프·툴 실행·상태) 은 skill 프로세스가.

이 분리가 깔끔하면 게이트웨이는 영원히 stateless로 유지된다.

## 6.7 A2A `input-required` 와의 통합

루프 중간에 사용자 입력이 필요한 경우:

```python
class NeedUserInput(Exception):
    def __init__(self, prompt: str):
        self.prompt = prompt

# 어떤 툴이 사용자 확인을 요구할 때:
async def tool_run_shell(args):
    cmd = args["cmd"]
    if is_dangerous(cmd):
        raise NeedUserInput(f"실행할까요? {cmd}")
    return subprocess.check_output(cmd, shell=True, text=True)
```

skill의 `handle` 측:

```python
async def handle(msg, gateway, task):
    messages = task.messages  # 진행 중이면 이어 받음
    try:
        result = await run_loop(messages, TOOLS, TOOL_SPECS, gateway,
                                cancel_check=task.is_canceled)
        task.messages = messages
        return artifact_from(result), "completed"
    except NeedUserInput as e:
        task.messages = messages
        return text_artifact(e.prompt), "input-required"

async def resume(msg, gateway, task):
    # 사용자 응답을 직전 tool_result로 채움
    last_tool_use = find_last_pending_tool_use(task.messages)
    user_text = extract_text(msg)
    task.messages.append({
        "role": "user", "content": [{
            "type": "tool_result",
            "tool_use_id": last_tool_use["id"],
            "content": user_text,
        }]
    })
    result = await run_loop(task.messages, TOOLS, TOOL_SPECS, gateway)
    return artifact_from(result), "completed"
```

> 단순화 옵션: `input-required` 가 일반적이지 않다면, 위험 명령은 **사전에 거부**하고 사용자에게 "다시 안전한 명령으로 부탁"하는 방식으로 우회 가능. 첫 구현은 이쪽이 더 단순함.

## 6.8 툴 정의 포맷

JSON Schema 기반 (Anthropic tool 형식과 호환):

```python
# core/tools/base.py
from dataclasses import dataclass
from typing import Callable, Awaitable

@dataclass
class Tool:
    name: str
    description: str
    input_schema: dict
    handler: Callable[[dict], Awaitable[str]]

    def spec(self) -> dict:
        return {
            "name": self.name,
            "description": self.description,
            "input_schema": self.input_schema,
        }
```

빌트인 예시:

```python
# core/tools/builtins/shell.py
import asyncio

async def run_shell_handler(args: dict) -> str:
    cmd = args["cmd"]
    proc = await asyncio.create_subprocess_shell(
        cmd, stdout=asyncio.subprocess.PIPE, stderr=asyncio.subprocess.STDOUT
    )
    stdout, _ = await proc.communicate()
    return stdout.decode()[:10000]  # 출력 길이 제한

run_shell = Tool(
    name="run_shell",
    description="Run a shell command in the workspace and return stdout.",
    input_schema={
        "type": "object",
        "properties": {"cmd": {"type": "string"}},
        "required": ["cmd"],
    },
    handler=run_shell_handler,
)
```

## 6.8.1 안전장치

| 장치 | 구현 위치 |
|---|---|
| `max_iters` (루프 상한) | `agent_loop.py` |
| `max_tokens` (총 토큰 예산) | `agent_loop.py` (usage 누적 추적) |
| 위험 명령 거부 또는 input-required | 각 툴 핸들러 |
| 툴 출력 길이 제한 | 각 툴 핸들러 |
| 작업 디렉토리 격리 | 툴 빌트인 (e.g. shell의 cwd) |
| 타임아웃 | 게이트웨이 호출 + 툴 실행 |

토큰 예산 추적:

```python
total_tokens = 0
TOKEN_BUDGET = 200_000

# 루프 안에서:
total_tokens += resp.usage["input_tokens"] + resp.usage["output_tokens"]
if total_tokens > TOKEN_BUDGET:
    raise BudgetExceeded()
```

## 6.9 hermes-agent 패턴 참조

- 메인 루프 패턴: `/home/user/hermes-agent/run_agent.py` 의 `AIAgent.run_conversation()` (line 8516 부근), 실제 while 루프는 line 8880 부근에 `while (api_call_count < self.max_iterations and self.iteration_budget.remaining > 0)`. 우리는 이 구조를 훨씬 짧게 (~30줄) 재구현.

- 툴 디스패치: `/home/user/hermes-agent/model_tools.py`, `/home/user/hermes-agent/tools/` 디렉토리 패턴 — 툴 레지스트리 + 디스패치. 우리는 skill별 툴 사전(`dict[str, Tool]`)으로 단순화.

## 6.10 다음 문서

- 세션 히스토리·인사이트·진화 파이프라인 → **07-self-evolution.md**
- 모듈별 분류표 → **08-externalization-map.md**
