# PHANTOM — GNSS-interference forecast record (compact)

**Hourly forecasts of GPS/GNSS interference, published up to 12 hours ahead
and timestamped into Bitcoin, so anyone can check when each one existed.**

This repository starts on 2026-12-16. Earlier forecasts, from 2026-07-31, are in
[phantom-record-mirror](https://github.com/saurabhdxt-labs/phantom-record-mirror).
Both repositories copy the same private primary record.

## What is here

| Path | Content |
|---|---|
| `reports/forecast/<date>/<HH>_h<horizon>.parquet` | One file per observation hour (UTC) and horizon (3, 6 or 12 hours), covering every cell that was scored. |
| `proofs/mirror/` | An OpenTimestamps proof for each forecast commit in this repository. |
| `proofs/primary/` | Daily OpenTimestamps proofs of the primary record. |
| [`VERIFY.md`](VERIFY.md) | How to check the timing and the outcomes yourself. |

Each file has six columns: `h3_index`, `date`, `hour_observed`, `hour_target`,
`horizon_h` and `probability`. Each row is the calibrated probability that a
cell about 5 km across experiences GNSS degradation in the target hour. Rows
with `probability >= 0.7` are the record's high-confidence level.

```python
import pandas as pd
df = pd.read_parquet("reports/forecast/<date>/<HH>_h3.parquet")
alerts = df[df.probability >= 0.7]
```

## How these files differ from the originals

- Every row is kept, in the same order.
- Probabilities are cut down to four decimals and never rounded up, so no row
  reaches an alert level it did not have.
- Each file's metadata carries `source_sha256`, the SHA-256 of the
  full-precision original in the primary record. An original supplied during
  evaluation can be matched to it.

## Rules of the record

- **Late does not count.** A file committed at or after the hour it covers
  stays in the record but is not a forecast of that hour.
- **Gaps are real.** A missing hour is not filled in by a re-run.
- **Forecast files are final.** No file under `reports/forecast/` is revised.
  Documents may be reworded, and a pending timestamp proof is updated in place
  once Bitcoin confirms it.
- **Misses stay in.**

Replay of graded forecasts, hits and misses: https://phantom.saurabhdxt.com

Questions or evaluation: **saurabh@saurabhdxt.com**

*All rights reserved. The record is published for verification; the
forecasting method is proprietary.*
