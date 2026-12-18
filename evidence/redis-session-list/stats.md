```python
"""Check trial coverage, inputs, responses and send counts per case."""
from collections import defaultdict
import json
from math import ceil
from pathlib import Path
from statistics import median

cases = [(0, 0), (1, 0), (16, 0), (17, 0), (256, 0), (256, 32768)]
groups = defaultdict(list)
digests = defaultdict(set)
for rev, commit in [
    ("base", "2957760173770269501a10c1c372522ef23a383e"),
    ("fixed", "128b0e47c7292d9b70eded7a2e6be968fdba3441"),
]:
    for run in (1, 2):
        rows = list(map(json.loads, Path(f"{rev}{run}.jsonl").read_text().splitlines()))
        assert len(rows) == 168 and all(r["sha"] == commit for r in rows)
        for n, padding in cases:
            sample = [r for r in rows if (r["n"], r["summary_bytes"]) == (n, padding)]
            assert [r["trial"] for r in sample] == list(range(-2, 26))
            for r in sample:
                assert r["items"] == min(20, n)
                assert r["sends"] == 2 + min(n,20) + (n if rev == "base" else ceil(n/16))
                digests[n, padding].add((r["input_sha256"], r["output_sha256"]))
                if r["trial"] > 0:
                    groups[n, padding, rev].append(r["ms"])
for n, pad in cases:
    assert len(digests[n, pad]) == 1
    base, fixed = [sorted(groups[n, pad, rev]) for rev in ("base", "fixed")]
    assert len(base) == len(fixed) == 50
    print(n, pad, *(round(x, 3) for x in (median(base), base[47], median(fixed), fixed[47])),
          round(100*(1-median(fixed)/median(base)), 1))
```
