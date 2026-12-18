```python
import json
from pathlib import Path
from statistics import median
from math import ceil

for case in ["same", "one", "warm", "distinct"]:
    for revision in ["base", "fixed"]:
        rows = []
        for run in [1, 2]:
            sample = [
                json.loads(line)
                for line in Path(f"{revision}{run}.jsonl").read_text().splitlines()
            ]
            assert len(sample) == 88
            selected = [r for r in sample if r["case"] == case]
            assert [r["trial"] for r in selected] == list(range(-1, 21))
            rows.extend(r for r in selected if r["trial"] > 0)
        times = sorted(r["ms"] for r in rows)
        assert len(times) == 40
        assert len({r["sha"] for r in rows}) == 1
        assert all(r["model_calls"] == 2 for r in rows)
        reads = sorted({r["reads"] for r in rows})
        assert all(r["bytes"] == r["reads"] * 4194304 for r in rows)
        print(case, revision, len(times), reads, round(median(times), 2),
              round(times[ceil(.95 * len(times)) - 1], 2))
```
