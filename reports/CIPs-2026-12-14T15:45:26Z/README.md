## 2026 end-of-year results, for assessment & further planning

Current CIP editors from 12 October 2026 (when recipients of [TSC CIP Editors Stipend](https://technicalsteeringcommittee.docs.intersectmbo.org/tsc-budget-2026-2027/cip-editors-stipend) were announced) until this directory timestamp:
```bash
curl -s \
  https://raw.githubusercontent.com/rphair/repo-review-stats/refs/heads/main/reports/CIPs-monthly/reviews.txt \
  | awk '$1 > "2026-10-12"' \
  | awk '$2 ~ /^(rphair|Ryun1|perturbing|ch1bo|Crypto2099)$/' \
  | bash <(curl -s https://raw.githubusercontent.com/rphair/repo-review-stats/refs/heads/main/rr-report)
```
| ***user*** | ***review SIZE*** | ***% total 357609*** |
| --- | --- | --- |
| rphair | 220183 | 61.570% |
| Crypto2099 | 112657 | 31.502% |
| perturbing | 12850 | 3.593% |
| Ryun1 | 6716 | 1.878% |
| ch1bo | 5203 | 1.454% |

### 3-year contributions from non-editors

Past editors included in this list; beginning December 2023 to match [histogram here](https://github.com/rphair/repo-review-stats/tree/d7d23ad4f0bd3c4ae45dffb8887b78f2c1a9385d/reports/CIPs-trends).  Showing top 40 by review size; see files for full listings.

```bash
curl -s \
  https://raw.githubusercontent.com/rphair/repo-review-stats/refs/heads/main/reports/CIPs-monthly/reviews.txt \
  | awk '$1 > "2023-12"' \
  | awk '$2 !~ /^(rphair|Ryun1|perturbing|ch1bo|Crypto2099)$/' \
  | bash <(curl -s https://raw.githubusercontent.com/rphair/repo-review-stats/refs/heads/main/rr-report)
```
| ***user*** | ***review SIZE*** | ***% total 4470453*** |
| --- | --- | --- |
| lehins | 393888 | 8.810% |
| colll78 | 371272 | 8.305% |
| fallen-icarus | 359627 | 8.044% |
| Quantumplation | 176014 | 3.937% |
| Cerkoryn | 123952 | 2.772% |
| polinavino | 114335 | 2.557% |
| matiwinnetou | 88630 | 1.982% |
| kingslavcho | 84959 | 1.900% |
| dcoutts | 79382 | 1.775% |
| gitmachtl | 76574 | 1.712% |
| WhatisRT | 74362 | 1.663% |
| willjgould | 73045 | 1.633% |
| michele-nuzzi | 68916 | 1.541% |
| kwxm | 68354 | 1.529% |
| nemo83 | 65180 | 1.458% |
| yHSJ | 64813 | 1.449% |
| michaelpj | 61545 | 1.376% |
| mpizenberg | 58458 | 1.307% |
| papag00se | 53204 | 1.190% |
| katomm | 52001 | 1.163% |
| nhenin | 49405 | 1.105% |
| zliu41 | 48771 | 1.090% |
| paweljakubas | 44984 | 1.006% |
| MadOrkestra | 42844 | .958% |
| effectfully | 39559 | .884% |
| MicroProofs | 39550 | .884% |
| ptrdsh | 36325 | .812% |
| thaddeusdiamond | 35366 | .791% |
| will-break-it | 35284 | .789% |
| sierkov | 35180 | .786% |
| johnshearing | 34498 | .771% |
| nfrisby | 34261 | .766% |
| realdecimalist | 34101 | .762% |
| berewt | 32111 | .718% |
| kozross | 32100 | .718% |
| quantova-inc | 29772 | .665% |
| KtorZ | 26606 | .595% |
| GS1973 | 25539 | .571% |
| gufmar | 24649 | .551% |
| thenic95 | 24307 | .543% |
