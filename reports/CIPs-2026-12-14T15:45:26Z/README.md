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

### All-time contributions from non-editors

Past editors included in this list; showing top 50 by review size (see files for full listings).

```bash
curl -s \
  https://raw.githubusercontent.com/rphair/repo-review-stats/refs/heads/main/reports/CIPs-monthly/reviews.txt \
  | awk '$2 !~ /^(rphair|Ryun1|perturbing|ch1bo|Crypto2099)$/' \
  | bash <(curl -s https://raw.githubusercontent.com/rphair/repo-review-stats/refs/heads/main/rr-report)
```
```text
| ***user*** | ***review SIZE*** | ***% total 8318728*** |
| --- | --- | --- |
| KtorZ | 580747 | 6.981% |
| fallen-icarus | 474517 | 5.704% |
| lehins | 395391 | 4.753% |
| colll78 | 376233 | 4.522% |
| michaelpj | 286110 | 3.439% |
| Quantumplation | 235027 | 2.825% |
| dcoutts | 163577 | 1.966% |
| gitmachtl | 145751 | 1.752% |
| JaredCorduan | 139059 | 1.671% |
| Cerkoryn | 124171 | 1.492% |
| WhatisRT | 123039 | 1.479% |
| polinavino | 115763 | 1.391% |
| matiwinnetou | 100649 | 1.209% |
| kwxm | 93505 | 1.124% |
| michael-liesenfelt | 92954 | 1.117% |
| michele-nuzzi | 91548 | 1.100% |
| huths0lo | 89574 | 1.076% |
| alessandrokonrad | 88307 | 1.061% |
| SebastienGllmt | 85049 | 1.022% |
| kingslavcho | 84959 | 1.021% |
| johnshearing | 84062 | 1.010% |
| rooooooooob | 83996 | 1.009% |
| yHSJ | 75307 | .905% |
| thaddeusdiamond | 73832 | .887% |
| willjgould | 73045 | .878% |
| nemo83 | 65180 | .783% |
| L-as | 64293 | .772% |
| papag00se | 60384 | .725% |
| mpizenberg | 58458 | .702% |
| effectfully | 58356 | .701% |
| dependabot[bot] | 58268 | .700% |
| kieransimkin | 58047 | .697% |
| shawnim | 54636 | .656% |
| katomm | 52560 | .631% |
| prometheus-pool | 51736 | .621% |
| GeorgeFlerovsky | 50613 | .608% |
| MicroProofs | 49438 | .594% |
| nhenin | 49405 | .593% |
| zliu41 | 49050 | .589% |
| kenricnelson | 46877 | .563% |
| paweljakubas | 45493 | .546% |
| gufmar | 45020 | .541% |
| MadOrkestra | 42844 | .515% |
| crptmppt | 40279 | .484% |
| kozross | 40050 | .481% |
| thenic95 | 37858 | .455% |
| HeptaSean | 37804 | .454% |
| iquerejeta | 37075 | .445% |
| Willburn | 36328 | .436% |
| ptrdsh | 36325 | .436% |

```
