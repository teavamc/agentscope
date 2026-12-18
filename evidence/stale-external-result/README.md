# Late external results after a reply is interrupted

The first reply requests a client lookup for A with call ID c0. Interrupt that reply, request B in the same session, and restore AgentState from JSON in a new Agent. Deliver one callback through the ChatRequest schema and Agent.reply_stream. For a late callback, restore the state again and submit B's genuine result.

| First callback | Expected | Baseline | Fixed |
| --- | --- | --- | --- |
| late_same, A returns while B waits on c0 | Reject A, accept B | B recorded A-old in 20/20, B rejected | A rejected in 20/20, B accepted |
| late_distinct, A returns while B waits on c1 | Reject A, accept B | 20/20 correct | 20/20 correct |
| current, B returns on c0 | Accept B once | 20/20 correct | 20/20 correct |

The old callback supplied A-old to the next model call on the baseline. On the fixed revision it emitted no terminal events, made no model call and left the entire serialized state unchanged. B stayed submitted and the next valid callback delivered B-final. Earlier messages stayed intact in all trials.

## Reproduce

Linux x86_64, CPython 3.12.14, uv 0.13.9, AgentScope 2.0.14dev. Use the same environment for both checkouts. From a clone of teavamc/agentscope with this evidence branch checked out, run the following commands.

```sh
E="$PWD/evidence/stale-external-result"
BASE=2957760173770269501a10c1c372522ef23a383e
FIX=6a4c0c9ce722f5ce5148482454f34459228024f3
git fetch origin fix/stale-external-result
git worktree add --detach ../baseline "$BASE"
git worktree add --detach ../fixed "$FIX"
uv venv --python 3.12.14 .venv
. .venv/bin/activate
uv pip install -r "$E/requirements.txt"
uv pip install --no-deps -e '../fixed[service]'
sed -n '/^```python$/,/^```$/p' "$E/README.md" | sed '1d;$d' > ../probe.py
export PYTHONPATH=src:tests
for rev in baseline fixed
do
  (cd "../$rev" && python ../probe.py 20) > "../$rev.jsonl"
  cmp "../$rev.jsonl" "$E/$rev.jsonl"
done
git diff "$BASE" "$FIX" -- tests/hitl_external_execution_test.py | git -C ../baseline apply -
(cd ../baseline && python -m pytest -q tests/hitl_external_execution_test.py -k late_result)
(cd ../fixed && python -m pytest -q tests/hitl_external_execution_test.py -k late_result)
(cd ../fixed && python -m pytest -q tests/agent_*_test.py tests/hitl_*_test.py tests/client_external_tool_test.py tests/pipeline_team_test.py tests/realtime_delegation_test.py tests/service_wakeup_dispatcher_test.py tests/service_chat_locking_test.py tests/service_reply_interrupt_test.py)
```

The test overlay failed on the baseline with `AssertionError: ValueError not raised`, then passed on the fixed revision. The fixed selection passed 234 tests and 121 subtests. The initial collection lacked fakeredis. The dependency list includes it. The full suite, a live provider, HTTP service and database were outside this check.

## Data and scope

[Baseline rows](baseline.jsonl) and [fixed rows](fixed.jsonl) cover three deterministic inputs repeated 20 times each per revision in serial order. Each trial has a fresh agent and a 10-second harness timeout. No timeouts or excluded trials. Repetition measures repeatability under this ordering. It cannot estimate how often a provider reuses IDs.

The test model supplies scripted calls and records the OpenAI formatter output at the model boundary. The external tool proxy, input parsing and state serialization use AgentScope code. Synthetic markers replace real client data. The probe omits generated identifiers, local paths and timestamps from the rows. Each event tuple records type, status and whether the reply ID matched B. State and model call counts refer to the first callback. The resubmit and after_retry fields describe the subsequent valid callback.

## Probe

```python
"""Run from AgentScope checkout with PYTHONPATH=src:tests. No model network calls."""
import asyncio
import json
import pathlib
import platform
import sys

import agentscope
from utils import MockModel
from agentscope.agent import Agent, InjectionConfig
from agentscope.app._client_external_tool import (
    ClientExternalTool,
    ClientExternalToolDefinition,
)
from agentscope.app._router._schema import ChatRequest
from agentscope.event import (
    RequireExternalExecutionEvent,
    UserInterruptEvent,
    ToolResultEndEvent,
    ReplyEndEvent,
    ExternalExecutionResultEvent,
)
from agentscope.message import TextBlock, ToolCallBlock, UserMsg
from agentscope.model import ChatResponse
from agentscope.state import AgentState
from agentscope.tool import Toolkit

assert (
    pathlib.Path(agentscope.__file__)
    .resolve()
    .is_relative_to(pathlib.Path("src").resolve())
)
print(
    platform.python_version(),
    agentscope.__version__,
    agentscope.__file__,
    sys.executable,
    file=sys.stderr,
)
name = "client__lookup"


def call(i, label):
    return ChatResponse(
        content=[
            ToolCallBlock(id=i, name=name, input=json.dumps({"item": label}))
        ],
        is_last=True,
    )


class Model(MockModel):
    async def _call_api(self, *args, **kw):
        self.formatted = await self.formatter.format(kw["messages"])
        return await super()._call_api(*args, **kw)


def agent(model, state=None):
    tool = ClientExternalTool(
        ClientExternalToolDefinition(
            name=name,
            description="Look up item",
            read_only=True,
            input_schema={
                "type": "object",
                "properties": {"item": {"type": "string"}},
                "required": ["item"],
            },
        )
    )
    return Agent(
        name="Friday",
        system_prompt="Look up the item.",
        model=model,
        toolkit=Toolkit(tools=[tool]),
        state=state,
        injection_config=InjectionConfig(inject_runtime_state=False),
    )


def reload_state(a):
    return AgentState.model_validate_json(a.state.model_dump_json())


async def park(a, item):
    events = [
        e async for e in a.reply_stream(UserMsg(name="user", content=item))
    ]
    (req,) = [
        e for e in events if isinstance(e, RequireExternalExecutionEvent)
    ]
    assert (
        req.reply_id == a.state.reply_id
        and len(a.state.get_awaiting_tool_calls()) == 1
    )
    return req.reply_id


def event(a, rid, cid, output, status):
    result = dict(id=cid, name=name, output=output)
    if status is not None:
        result["state"] = status
    msg = dict(
        type="EXTERNAL_EXECUTION_RESULT",
        reply_id=rid,
        execution_results=[result],
    )
    req = ChatRequest.model_validate_json(
        json.dumps(
            dict(agent_id="test", session_id=a.state.session_id, input=msg)
        )
    )
    assert isinstance(req.input, ExternalExecutionResultEvent)
    return req.input


async def send(a, ev):
    seen = []
    try:
        async for e in a.reply_stream(ev):
            if isinstance(e, (ToolResultEndEvent, ReplyEndEvent)):
                seen.append(
                    [
                        e.type,
                        str(
                            getattr(
                                e, "state", getattr(e, "finished_reason", None)
                            )
                        ),
                        e.reply_id == a.state.reply_id,
                    ]
                )
    except ValueError as exc:
        if "not waiting" not in str(exc) and "different reply" not in str(exc):
            raise
        return "rejected", seen
    return "accepted", seen


async def run(case):
    m = Model()
    m.set_responses(
        [
            call("c0", "A"),
            call("c1" if case == "late_distinct" else "c0", "B"),
            ChatResponse(content=[TextBlock(text="done")], is_last=True),
        ]
    )
    a = agent(m)
    old = await park(a, "A")
    await a.reply(UserInterruptEvent(reply_id=old))
    assert not a.state.get_awaiting_tool_calls()
    cur = await park(a, "B")
    assert old != cur
    a = agent(m, reload_state(a))
    before = a.state.model_dump()
    cnt = m.cnt
    bad = case.startswith("late")
    status = "success"
    payload = "A-old" if bad else "B-final"
    ev = event(
        a, old if bad else cur, "c0", payload, status
    )
    outcome, seen = await send(a, ev)
    st = reload_state(a)
    msg = st.get_reply_message()
    report = dict(
        case=case,
        received=ev.execution_results[0].state,
        outcome=outcome,
        events=seen,
        saved=[
            (b.id, b.output, b.state)
            for b in msg.get_content_blocks("tool_result")
        ],
        call=[(b.id, b.state) for b in msg.get_content_blocks("tool_call")],
        waiting=[b.id for b in st.get_awaiting_tool_calls()],
        model_calls=m.cnt - cnt,
        formatted_tools=[
            t["content"] for t in m.formatted if t["role"] == "tool"
        ]
        if m.cnt > cnt
        else [],
        old_intact=before["context"][:-1] == st.model_dump()["context"][:-1],
        unchanged=before == st.model_dump(),
    )
    assert report["old_intact"]
    if bad:
        a = agent(m, st)
        retry = event(
            a,
            cur,
            "c1" if case == "late_distinct" else "c0",
            "B-final",
            "success",
        )
        report["resubmit"], _ = await send(a, retry)
        report["after_retry"] = [
            b.output
            for b in reload_state(a)
            .get_reply_message()
            .get_content_blocks("tool_result")
        ]
        report["pass"] = (
            outcome == "rejected"
            and report["unchanged"]
            and not seen
            and m.cnt - cnt == 1
            and report["after_retry"] == ["B-final"]
            and report["resubmit"] == "accepted"
            and m.formatted[-1]["content"] == "B-final"
            and report["model_calls"] == 0
        )
    else:
        report["pass"] = (
            report["saved"] == [("c0", "B-final", status)]
            and report["model_calls"] == 1
            and not report["waiting"]
            and report["formatted_tools"][-1] == "B-final"
        )
    return report


async def main(n):
    for case in ["current", "late_distinct", "late_same"]:
        for i in range(n):
            async with asyncio.timeout(10):
                print(
                    json.dumps(dict(attempt=i + 1, **await run(case))),
                    flush=True,
                )


asyncio.run(main(int(sys.argv[1])))
```
