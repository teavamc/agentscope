```python
"""Measure complete replies with real Read calls and scripted model output."""
import asyncio
import json
import random
import subprocess
import sys
import time
from pathlib import Path
from tempfile import TemporaryDirectory

import agentscope
from utils import MockModel
from agentscope.agent import Agent, InjectionConfig
from agentscope.message import ToolCallBlock, TextBlock, UserMsg
from agentscope.model import ChatResponse
from agentscope.permission import PermissionMode
from agentscope.tool import Read, Toolkit
from agentscope.tool._builtin._backend import LocalBackend

assert (
    Path(agentscope.__file__).resolve().is_relative_to(Path("src").resolve())
)
sha = subprocess.check_output(["git", "rev-parse", "HEAD"], text=True).strip()
print(sys.version, agentscope.__file__, sha, file=sys.stderr)


class CountReads(LocalBackend):
    def __init__(self):
        super().__init__()
        self.sizes = []

    async def read_file(self, path):
        data = await super().read_file(path)
        self.sizes.append(len(data))
        return data


def line(n):
    return f"{n:06d} " + "x" * 56 + "\n"


async def trial(paths, case):
    backend = CountReads()
    tool = Read(backend=backend)
    model = MockModel(context_size=128000)
    a = Agent(
        name="reader",
        system_prompt="Read the requested ranges.",
        model=model,
        toolkit=Toolkit(tools=[tool]),
        injection_config=InjectionConfig(inject_runtime_state=False),
    )
    a.state.permission_context.mode = PermissionMode.EXPLORE
    if case == "warm":
        await tool(file_path=str(paths[0]), limit=1, _agent_state=a.state)
        assert len(backend.sizes) == 1
        backend.sizes.clear()
    count = 1 if case == "one" else 4
    calls = []
    expected = {}
    for i in range(count):
        offset = 1 + i * 8192
        path = paths[i] if case == "distinct" else paths[0]
        calls.append(
            ToolCallBlock(
                id=str(i),
                name="Read",
                input=json.dumps(
                    dict(file_path=str(path), offset=offset, limit=10)
                ),
            )
        )
        expected[str(i)] = "\n".join(
            f"{n:6d}\t{line(n).rstrip()}" for n in range(offset, offset + 10)
        )
    model.set_responses(
        [
            ChatResponse(content=calls, is_last=True),
            ChatResponse(content=[TextBlock(text="done")], is_last=True),
        ]
    )
    request = UserMsg(name="user", content="Read the ranges")
    start = time.perf_counter_ns()
    final = await a.reply(request)
    ms = (time.perf_counter_ns() - start) / 1e6
    assert final.finished_reason == "completed" and model.cnt == 2
    results = a.state.get_reply_message().get_content_blocks("tool_result")
    assert len(results) == count and all(r.state == "success" for r in results)
    assert {r.id: r.output[0].text for r in results} == expected
    cached = a.state.tool_context.read_file_cache
    assert len(cached) == (4 if case == "distinct" else 1)
    assert all(len(e.lines) == 65536 for e in cached)
    return dict(
        case=case,
        ms=ms,
        reads=len(backend.sizes),
        bytes=sum(backend.sizes),
        results=len(results),
        cache_entries=len(cached),
        model_calls=model.cnt,
    )


async def main(n):
    with TemporaryDirectory(dir="..") as tmp:
        paths = [(Path(tmp) / f"{i}.log").resolve() for i in range(4)]
        data = "".join(line(i) for i in range(1, 65537)).encode()
        assert len(data) == 4194304
        for path in paths:
            path.write_bytes(data)
        rng = random.Random(411)
        for i in range(-2, n):
            order = ["one", "same", "warm", "distinct"]
            rng.shuffle(order)
            for case in order:
                async with asyncio.timeout(10):
                    row = await trial(paths, case)
                print(
                    json.dumps(dict(sha=sha, trial=i + 1, **row)), flush=True
                )


asyncio.run(main(int(sys.argv[1])))
```
