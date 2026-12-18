# Redis session listing measurements

The first page requests 20 sessions. RedisStorage still fetches all indexed records to validate, sort and paginate them. Batching the GETs reduces sequential waits while bounding the number of raw replies buffered per batch. It leaves the amount of session data read and the number of Redis commands unchanged.

- [Upstream main at baseline](https://github.com/agentscope-ai/agentscope/commit/2957760173770269501a10c1c372522ef23a383e)
- [Patched revision](https://github.com/teavamc/agentscope/commit/128b0e47c7292d9b70eded7a2e6be968fdba3441)
- [Handler benchmark](bench.md) and [sample checks](stats.md)

## Results

Elapsed time in milliseconds, pooled by revision. Each cell gives median / nearest-rank p95 over 50 measured calls. A positive percentage means a lower median.

| Sessions | Summary per record | Base ms | Patched ms | Median reduction | redis-py sends per call |
| ---: | ---: | ---: | ---: | ---: | ---: |
| 0 | empty | 0.225 / 0.330 | 0.238 / 0.324 | -6.0% | 2 → 2 |
| 1 | empty | 0.426 / 0.706 | 0.451 / 0.709 | -5.9% | 4 → 4 |
| 16 | empty | 2.305 / 3.486 | 1.704 / 2.345 | 26.1% | 34 → 19 |
| 17 | empty | 2.556 / 2.933 | 1.966 / 2.448 | 23.1% | 36 → 21 |
| 256 | empty | 20.587 / 123.308 | 11.045 / 14.082 | 46.3% | 278 → 38 |
| 256 | 32 KiB | 30.277 / 123.710 | 21.085 / 118.961 | 30.4% | 278 → 38 |

The small controls show no speedup. Tail latency varied substantially, especially with large summaries. All outliers are retained. These data do not establish a production p95 improvement.

## Workload and controls

Linux x86-64 on AMD EPYC 9V74 with a four-CPU quota, CPython 3.12.14, redis-py 8.2.1, Redis 7.2.17 using libc. One caller awaited the session list route directly with offset 0 and limit 20. The timer covered the owner check, index lookup, record retrieval and validation, ordering, pagination and per-item running status via RedisMessageBus. It excluded seeding, response serialization, HTTP and result checks. No artificial latency, TCP, remote deployment or concurrent writers. Peak memory was not measured.

Each block launched a fresh Redis process on a private Unix socket with persistence disabled. Synthetic sessions had tied timestamps, deterministic IDs, one running session where possible and two summary sizes. Cases were shuffled each round with seed 73. Block order was [base1](base1.jsonl), [fixed1](fixed1.jsonl), [fixed2](fixed2.jsonl), [base2](base2.jsonl). Each case had three warmups (trials -2 through 0) and 25 measured calls per block. The four files contain all 72 warmups and 600 timed samples from this comparison. An earlier setup pilot was separate.

Every call checked the total, ordered IDs, stripped summaries and running flags. The SHA-256 digests of seeded session JSON and serialized responses matched within each case across all four blocks. The send counter counts calls to redis-py's send_packed_command. For 256 sessions this includes one owner lookup, one index read, 256 individual reads or 16 batches and 20 lock checks. Transport packets were not measured.

## Reproduce

Start in a checkout of this evidence commit from the teavamc/agentscope fork with uv, curl, GNU make and a C toolchain. Use a short path for Unix sockets and unused sibling directories. To verify archived data alone, extract stats.py and run it in this evidence directory with Python 3.12.

```bash
set -eu
E="$PWD/evidence/redis-session-list"
BASE=2957760173770269501a10c1c372522ef23a383e
FIX=128b0e47c7292d9b70eded7a2e6be968fdba3441
git fetch origin perf/redis-session-list
git worktree add --detach ../base "$BASE"
git worktree add --detach ../fixed "$FIX"
uv venv --python 3.12.14 .venv
. .venv/bin/activate
uv pip install -r "$E/requirements.txt"
uv pip install --no-deps -e '../fixed[service,storage-redis]'
export PYTHONPATH=src:tests
mkdir ../results
for name in bench stats; do
  sed -n '/^```python$/,/^```$/p' "$E/$name.md" | sed '1d;$d' > "../results/$name.py"
done
(cd "$E" && python ../../../results/stats.py)
(
  cd ../results
  curl -fsSLO https://download.redis.io/releases/redis-7.2.17.tar.gz
  echo '07c679c013fd82513299733bddf91999bbbc830351ec9ea985a533b09a595d76  redis-7.2.17.tar.gz' | sha256sum -c -
  tar xzf redis-7.2.17.tar.gz
  make -C redis-7.2.17 -j4 MALLOC=libc OPTIMIZATION=-O2 redis-server
)
for run in base1 fixed1 fixed2 base2; do
  (cd "../${run%?}" && python ../results/bench.py ../results/redis-7.2.17/src/redis-server 25) > "../results/$run.jsonl"
done
(cd ../results && python stats.py)
```

## Regression checks

Apply only the test diff to the baseline after timing. The baseline failed the batch-count and binary-ID tests and passed the wrong-type retry check. All three passed on the patch. The pagination test also verifies that listing leaves the index untouched when an indexed record is missing.

```bash
git diff "$BASE" "$FIX" -- tests/storage_redis_test.py | git -C ../base apply -
(cd ../base && python -m pytest -q tests/storage_redis_test.py::TestSession -k list_sessions) || test "$?" = 1
(cd ../fixed && python -m pytest -q tests/storage_redis_test.py::TestSession -k list_sessions)
(cd ../fixed && python -m pytest -q -rs tests/storage_redis_test.py tests/storage_redis_knowledge_base_test.py tests/session_list_test.py tests/session_search_test.py tests/session_message_window_test.py tests/session_service_delete_test.py tests/session_config_patch_test.py tests/resource_access_policy_test.py)
```

The wider selection passed 185 tests with 45 passing subtests, 6 skips for live MySQL and PostgreSQL and 26 warnings. The full test suite was not run.
