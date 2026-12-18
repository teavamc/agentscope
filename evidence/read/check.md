```python
"""Independent interleaving checks using the repository's memory backend."""
import asyncio
from unittest.mock import patch

from builtin_file_cache_backend_test import _MemoryBackend
from agentscope.state import AgentState
from agentscope.tool import Read


async def check(case):
    backend = _MemoryBackend()
    tool = Read(backend=backend)
    state = AgentState()
    await backend.write_file("/a", b"alpha\n")
    await backend.write_file("/b", b"beta\n")
    await tool(file_path="/b", _agent_state=state)
    sentinel = state.tool_context.read_file_cache[0].model_dump()
    if case == "unknown":
        backend._mtimes.pop("/a")
    started = asyncio.Event()
    release = asyncio.Event()
    original = backend.read_file

    async def read_file(path):
        if not started.is_set():
            started.set()
            await release.wait()
            if case == "error":
                raise OSError("transient")
        return await original(path)

    async def read():
        return await tool(file_path="/a", _agent_state=state)

    async with asyncio.timeout(3), asyncio.TaskGroup() as group:
        with patch.object(backend, "read_file", side_effect=read_file) as io:
            owner = group.create_task(read())
            await started.wait()
            waiter = group.create_task(read())
            await asyncio.sleep(0)
            if case == "waiter_cancel":
                waiter.cancel()
                try:
                    await waiter
                except asyncio.CancelledError:
                    pass
                assert waiter.cancelled() and not owner.done()
            if case == "unknown":
                assert (await waiter).content[0].text.endswith("alpha")
            if case == "distinct":
                await backend.write_file("/c", b"gamma\n")
                other = await tool(file_path="/c", _agent_state=state)
                assert other.content[0].text.endswith("gamma")
                assert not owner.done()
            release.set()
            result = await owner
            if case == "error":
                assert result.state == "error" and "transient" in result.content[0].text
            else:
                assert result.content[0].text.endswith("alpha")
            if case != "waiter_cancel":
                assert (await waiter).content[0].text.endswith("alpha")
            assert (await read()).content[0].text.endswith("alpha")
            assert io.await_count == {
                "waiter_cancel": 1, "unknown": 3, "distinct": 2, "error": 2
            }[case]
    entries = {e.file_path: e.model_dump() for e in state.tool_context.read_file_cache}
    assert entries["/b"] == sentinel
    assert ("/a" in entries) == (case != "unknown")
    if "/a" in entries:
        assert entries["/a"]["lines"] == ["alpha\n"]


async def main():
    for case in ["waiter_cancel", "unknown", "distinct", "error"]:
        for _ in range(20):
            await check(case)
        print(case, "20 passed")


asyncio.run(main())
```
