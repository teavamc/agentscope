# Concurrent ranges of one text file

Four parallel Read calls for ten lines each fetched 16 MiB from the local backend on the baseline and 4 MiB with the patch. Each caller received its own numbered lines. The median complete reply took 65.5% less time in this workload. The three controls had slightly higher medians on the patched revision.

- [Upstream baseline](https://github.com/agentscope-ai/agentscope/commit/2957760173770269501a10c1c372522ef23a383e)
- [Tested change](https://github.com/teavamc/agentscope/commit/1ed79336029d5d758a0d2347ce1cb766266b87dd)
- Raw runs in execution order [base 1](base1.jsonl), [fixed 1](fixed1.jsonl), [fixed 2](fixed2.jsonl), [base 2](base2.jsonl)

| Input per reply | Backend reads before / after | Baseline median / p95 (ms) | Fixed median / p95 (ms) |
| --- | --- | --- | --- |
| Four ranges, one cold file | 4 / 1 | 68.11 / 91.04 | 23.49 / 45.66 |
| One range, cold | 1 / 1 | 17.49 / 33.53 | 18.31 / 35.66 |
| Four ranges, one warm file | 0 / 0 | 7.37 / 8.15 | 7.74 / 8.61 |
| Four ranges, four cold files | 4 / 4 | 68.17 / 116.18 | 70.44 / 122.02 |

## What the numbers cover

Runs used the same Linux x86-64 VM (AMD EPYC 9V74, four CPU quota), CPython 3.12.14, AgentScope 2.0.14dev and [installed dependencies](requirements.txt). The benchmark checks the loaded package path in each checkout. Each process makes four synthetic 4 MiB files of 65,536 numbered ASCII lines, 64 bytes each. The repeated lookup uses offsets 1, 8193, 16385 and 24577 with limit 10. The single read uses the first offset. There is no injected I/O delay.

Each trial uses a new Agent, Toolkit, Read and counting LocalBackend. Cold and warm describe the AgentScope file cache. The warm control primes that cache outside the timer. OS page cache stays enabled. A scripted model requests tools in one round and answers in the next. The timer spans Agent.reply, including permission checks in EXPLORE mode, tool dispatch, local reads, decoding, cache updates and both scripted calls. Runtime state injection is disabled. Each response is checked against exact output by call ID, successful result count, cached line counts and two model calls. Bytes count the payload returned by read_file. Physical disk traffic, provider latency and remote sandboxes were not measured.

Each of four processes runs the cases in a seeded shuffled order, with two warmups per case (trial -1 and 0) followed by 20 measurements per case. The table pools 40 measured samples per case per revision, 320 measurements plus 32 warmups. No timeout or failed trial. The 10-second guard is a harness limit. Median uses the midpoint of the two central values and p95 uses nearest rank. Timing noise and the small sample limit conclusions about the controls. A separate exploratory baseline run preceded this paired comparison.

The implementation coordinates only one Read instance, event loop, tool context and exact path. Each waiter checks mtime again. That can add a metadata round trip on remote backends. If a read fails or the content cannot be cached, a waiter may need its own full read. Files with unknown mtime bypass coordination. The existing mtime resolution still limits change detection.

## Reproduction

Start in a clone of teavamc/agentscope on the evidence/coalesce-file-reads branch with a clean parent directory. The scripts below use only synthetic data. Run the regression overlay after the timing runs.

```bash
BASE=2957760173770269501a10c1c372522ef23a383e
FIX=1ed79336029d5d758a0d2347ce1cb766266b87dd
git fetch origin perf/coalesce-file-reads
git worktree add --detach ../base "$BASE"
git worktree add --detach ../fixed "$FIX"
uv venv --python 3.12.14 .venv
. .venv/bin/activate
uv pip install -r evidence/read/requirements.txt
uv pip install --no-deps -e '../fixed[service]'
export PYTHONPATH=src:tests
for name in bench stats check
do
  sed -n '/^```python$/,/^```$/p' "evidence/read/$name.md" | sed '1d;$d' > "../$name.py"
done
mkdir -p ../results
for run in base1 fixed1 fixed2 base2
do
  (cd "../${run%?}" && python ../bench.py 20) > "../results/$run.jsonl"
done
(cd ../results && python ../stats.py)
(cd evidence/read && python ../../../stats.py)
git diff "$BASE" "$FIX" -- tests/builtin_file_cache_backend_test.py | git -C ../base apply -
(cd ../base && python -m pytest -q tests/builtin_file_cache_backend_test.py)
(cd ../fixed && python -m pytest -q tests/builtin_file_cache_backend_test.py)
(cd ../fixed && python -m pytest -q tests/builtin_read_test.py tests/builtin_file_cache*_test.py tests/builtin_edit_test.py tests/builtin_write_test.py tests/backend_local_test.py tests/backend_stat_mtime_test.py tests/toolkit_test.py tests/agent_basic_test.py tests/agent_interrupt_test.py tests/compress_context_test.py -rs)
(cd ../fixed && python ../check.py)
```

## Regression checks

The same test overlay failed three cases on the baseline. Three requests caused three reads, the second caller finished independently while the first was blocked, and a delayed old snapshot replaced the newer cache entry. The baseline file had 10 passes and 3 failures. The fixed file had 13 passes. Both reported 6 passing subtests.

The wider fixed selection included that file and passed 258 tests with 131 passing subtests and one skip. The ownership test in backend_local_test.py requires root or a supplementary group. The full suite was not run.

[Additional checks](check.md) on the fixed revision passed 20 repetitions each for cancelling a waiter, unavailable timestamps, progress on a different path and retry after an I/O error. All checked that an unrelated cached file stayed unchanged. These local probes are separate from the pytest counts.

[Benchmark script](bench.md) · [Summary script](stats.md)
