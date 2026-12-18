```python
"""Time AgentScope's session handler on a private Redis Unix socket."""
import asyncio
from datetime import datetime
from hashlib import sha256
import json
from pathlib import Path
import random
import subprocess
import sys
import tempfile
import time

import redis.asyncio as redis
import agentscope
from agentscope.app._router._session import list_sessions
from agentscope.app._service import ResourceAccessService
from agentscope.app.access import DenyAllResourceAccessPolicy
from agentscope.app.message_bus import RedisMessageBus, MessageBusKeys
from agentscope.app.storage import RedisStorage, SessionConfig, SessionRecord
from agentscope.state import AgentState
from storage_redis_test import make_agent_record

assert (
    Path(agentscope.__file__).resolve().is_relative_to(Path("src").resolve())
)
sha = subprocess.check_output(["git", "rev-parse", "HEAD"], text=True).strip()
print(sha, agentscope.__file__, sys.version, file=sys.stderr)


class CountSends(redis.UnixDomainSocketConnection):
    sends = 0

    async def send_packed_command(self, *args, **kwargs):
        CountSends.sends += 1
        return await super().send_packed_command(*args, **kwargs)


async def measure(sock, runs):
    pool = redis.ConnectionPool(
        connection_class=CountSends, path=str(sock), decode_responses=True
    )
    try:
        async with (
            RedisStorage(connection_pool=pool) as storage,
            RedisMessageBus(connection_pool=pool) as bus,
        ):
            access = ResourceAccessService(
                storage, DenyAllResourceAccessPolicy()
            )
            client = storage._client
            cases = [(0, 0), (1, 0), (16, 0), (17, 0), (256, 0), (256, 32768)]
            expected = {}
            inputs = {}
            now = datetime(2026, 1, 1)
            for size, padding in cases:
                agent = f"a-{size}-{padding}"
                owner = make_agent_record("u")
                owner.id = agent
                await storage.upsert_agent("u", owner)
                ids = [f"{agent}-{i:04d}" for i in range(size)]
                expected[agent] = ids[::-1][:20]
                digest = sha256()
                for sid in ids:
                    state = AgentState(session_id=sid, summary="x" * padding)
                    state.reply_id = f"reply-{sid}"
                    record = SessionRecord(
                        id=sid,
                        user_id="u",
                        agent_id=agent,
                        state=state,
                        created_at=now,
                        updated_at=now,
                        config=SessionConfig(name=sid, workspace_id="w"),
                    )
                    key = storage.key_config.session.format(
                        user_id="u", session_id=sid
                    )
                    index = storage.key_config.session_index.format(
                        user_id="u", agent_id=agent
                    )
                    payload = record.model_dump_json()
                    digest.update(payload.encode())
                    await client.set(key, payload)
                    await client.sadd(index, sid)
                inputs[agent] = digest.hexdigest()
                if ids:
                    await client.set(
                        MessageBusKeys.session_lock(ids[-1]), "live"
                    )

            rng = random.Random(73)
            for trial in range(-2, runs + 1):
                order = cases.copy()
                rng.shuffle(order)
                for size, padding in order:
                    agent = f"a-{size}-{padding}"
                    async with asyncio.timeout(10):
                        CountSends.sends = 0
                        start = time.perf_counter_ns()
                        response = await list_sessions(
                            user_id="u",
                            agent_id=agent,
                            storage=storage,
                            access=access,
                            message_bus=bus,
                            limit=20,
                            offset=0,
                        )
                        elapsed = (time.perf_counter_ns() - start) / 1e6
                    assert response.total == size
                    assert [
                        v.session.id for v in response.sessions
                    ] == expected[agent]
                    for i, view in enumerate(response.sessions):
                        assert not view.session.state.summary
                        assert view.is_running == (i == 0)
                        assert view.status == ("running" if i == 0 else "idle")
                    result_hash = sha256(
                        response.model_dump_json().encode()
                    ).hexdigest()
                    print(
                        json.dumps(
                            dict(
                                sha=sha,
                                trial=trial,
                                n=size,
                                summary_bytes=padding,
                                ms=elapsed,
                                sends=CountSends.sends,
                                items=len(response.sessions),
                                input_sha256=inputs[agent],
                                output_sha256=result_hash,
                            )
                        ),
                        flush=True,
                    )
    finally:
        await pool.aclose()


async def main(binary, runs):
    with tempfile.TemporaryDirectory(dir="..") as tmp:
        sock = Path(tmp).resolve() / "redis.sock"
        server = subprocess.Popen(
            [
                binary,
                "--port",
                "0",
                "--unixsocket",
                str(sock),
                "--unixsocketperm",
                "700",
                "--save",
                "",
                "--appendonly",
                "no",
                "--dir",
                str(sock.parent),
            ],
            stdout=subprocess.DEVNULL,
        )
        try:
            async with asyncio.timeout(10):
                while not sock.exists():
                    assert server.poll() is None
                    await asyncio.sleep(0.01)
            await measure(sock, runs)
        finally:
            server.terminate()
            server.wait(timeout=10)


asyncio.run(main(sys.argv[1], int(sys.argv[2])))
```
