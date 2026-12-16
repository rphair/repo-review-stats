## Overall trends

As of the time of this writing (EOY 2026) the most significant trend is the geometric increase of CIP review volume — shown in the amount of total CIP review necessary to maintain the _status quo_ — which can be quickly aggregated with UNIX command line tools.
* NOTE to generate this text histogram you will need [`termgraph`](https://github.com/mkaz/termgraph) which can usually be installed for CLI usage with `pipx install termgraph` (after `apt install pipx`, or equivalent, if needed).

```bash
curl -s \
  https://raw.githubusercontent.com/rphair/repo-review-stats/refs/heads/main/reports/CIPs-monthly/reviews.txt | \
  awk '$1 > "2023-12" && $1 < "2026-12" {print $1, $3}' | \
  sed 's/...T.* / /' | \
  awk '{sum[$1] += $2} END {for (month in sum) print month, sum[month]}' | \
  sort | termgraph --no-readable --format '{:.0f}'
```
What this does, line by line:
* The `curl` command fetches the up-to-date review summary last collected from the `CIPs` repository.
* The first `awk` line passes through the latest 36 full months — three years representing Cardano's latest market & development cycle — printing only the UTC date/time and review size.
* The `sed` strips out the day, hours, minutes & seconds from the UTC time string: so only the ISO year & month remain.
* The second `awk` aggregates all individual review contributions for that month.
* Finally the totals are sorted (otherwise months appear out of order) and passed to `termgraph` (to display integers only).

### Current result

Relative CIP repository review volume as of mid-December 2026:
```text
2023-12: ▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇ 144525
2024-01: ▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇ 144534
2024-02: ▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇ 146379
2024-03: ▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇ 120945
2024-04: ▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇ 164257
2024-05: ▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇ 130247
2024-06: ▇▇▇▇▇▇▇▇▇▇▇▇▇▇ 106296
2024-07: ▇▇▇▇▇▇▇▇▇▇▇▇▇▇ 104245
2024-08: ▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇ 346083
2024-09: ▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇ 151103
2024-10: ▇▇▇▇▇▇▇▇▇▇▇ 82303
2024-11: ▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇ 131133
2024-12: ▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇ 128995
2025-01: ▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇ 113146
2025-02: ▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇ 217583
2025-03: ▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇ 175019
2025-04: ▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇ 137217
2025-05: ▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇ 126663
2025-06: ▇▇▇▇▇▇▇▇▇▇▇▇▇ 96263
2025-07: ▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇ 272746
2025-08: ▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇ 180915
2025-09: ▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇ 245604
2025-10: ▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇ 209275
2025-11: ▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇ 121530
2025-12: ▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇ 144793
2026-01: ▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇ 218464
2026-02: ▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇ 325678
2026-03: ▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇ 206098
2026-04: ▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇ 157368
2026-05: ▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇ 346010
2026-06: ▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇ 201453
2026-07: ▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇ 308143
2026-08: ▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇ 323618
2026-09: ▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇ 355472
2026-10: ▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇ 311710
2026-11: ▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇ 362427
```

**Note, for verification**: These totals can be cross-checked with [each monthly report](https://github.com/rphair/repo-review-stats/tree/main/reports/CIPs-monthly) but please keep in mind that editing of PR/issue postings & review comments since these reports were generated will cause slight fluctuations in the review size.
