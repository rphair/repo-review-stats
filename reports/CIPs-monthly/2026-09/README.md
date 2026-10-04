## CIPs repo review stats - monthly - September 2026

To verify results, copy and run any command below.  Date boundaries are in UTC.

### [CIP editors only](reviews-editors.md)

```bash
curl -s \
  https://raw.githubusercontent.com/rphair/repo-review-stats/refs/heads/main/reports/CIPs-monthly/reviews.txt \
  | grep '^2026-09' \
  | awk '$2 ~ /^(rphair|Ryun1|perturbing|ch1bo|Crypto2099)$/' \
  | bash <(curl -s https://raw.githubusercontent.com/rphair/repo-review-stats/refs/heads/main/rr-report) \
  > reviews-editors.md
```
| ***user*** | ***review SIZE*** | ***% total 156955*** |
| --- | --- | --- |
| rphair | 102072 | 65.032% |
| Crypto2099 | 50880 | 32.416% |
| ch1bo | 2768 | 1.763% |
| perturbing | 826 | .526% |
| Ryun1 | 409 | .260% |

| ***user*** | ***review COUNT*** | ***% total 328*** |
| --- | --- | --- |
| rphair | 206 | 62.804% |
| Crypto2099 | 67 | 20.426% |
| perturbing | 23 | 7.012% |
| Ryun1 | 17 | 5.182% |
| ch1bo | 15 | 4.573% |

### [All users except CIP editors](reviews-non-eds.md)

```bash
curl -s \
  https://raw.githubusercontent.com/rphair/repo-review-stats/refs/heads/main/reports/CIPs-monthly/reviews.txt \
  | grep ^2026-09 \
  | awk '$2 !~ /^(rphair|Ryun1|perturbing|ch1bo|Crypto2099)$/' \
  | bash <(curl -s https://raw.githubusercontent.com/rphair/repo-review-stats/refs/heads/main/rr-report) \
  > reviews-non-eds.md
```
| ***user*** | ***review SIZE*** | ***% total 199021*** |
| --- | --- | --- |
| willjgould | 30577 | 15.363% |
| fallen-icarus | 21761 | 10.934% |
| colll78 | 16451 | 8.265% |
| lehins | 15894 | 7.986% |
| wpennemans | 11568 | 5.812% |
| polinavino | 9339 | 4.692% |
| paweljakubas | 8212 | 4.126% |
| gufmar | 7005 | 3.519% |
| yHSJ | 6185 | 3.107% |
| will-break-it | 5637 | 2.832% |
| ptrdsh | 5347 | 2.686% |
| kingslavcho | 4990 | 2.507% |
| katomm | 4850 | 2.436% |
| GS1973 | 4421 | 2.221% |
| SupernaviX | 4164 | 2.092% |
| rrtoledo | 3582 | 1.799% |
| mpizenberg | 3439 | 1.727% |
| thenic95 | 3310 | 1.663% |
| pagio | 3152 | 1.583% |
| MarcelKlammer | 2944 | 1.479% |
| david-a-clark | 2911 | 1.462% |
| Lucsanszky | 2903 | 1.458% |
| kenerik | 2838 | 1.425% |
| dkaidalov | 1802 | .905% |
| nhenin | 1624 | .815% |
| kitounliu | 1609 | .808% |
| gitmachtl | 1598 | .802% |
| nemo83 | 1483 | .745% |
| berewt | 1283 | .644% |
| SeungheonOh | 1204 | .604% |
| copilot-pull-request-reviewer[bot] | 1179 | .592% |
| juanlazarte | 847 | .425% |
| basetunnel | 771 | .387% |
| wolf31o2 | 636 | .319% |
| aniketd | 580 | .291% |
| maureenblack | 571 | .286% |
| Cerkoryn | 519 | .260% |
| btbf | 380 | .190% |
| Kammerlo | 296 | .148% |
| Titan-C | 286 | .143% |
| carlostome | 251 | .126% |
| drospa | 171 | .085% |
| musik-c | 153 | .076% |
| Unisay | 132 | .066% |
| zliu41 | 108 | .054% |
| hjeljeli32 | 58 | .029% |

| ***user*** | ***review COUNT*** | ***% total 248*** |
| --- | --- | --- |
| fallen-icarus | 27 | 10.887% |
| willjgould | 26 | 10.483% |
| lehins | 26 | 10.483% |
| polinavino | 20 | 8.064% |
| GS1973 | 16 | 6.451% |
| yHSJ | 15 | 6.048% |
| colll78 | 12 | 4.838% |
| will-break-it | 11 | 4.435% |
| rrtoledo | 8 | 3.225% |
| ptrdsh | 5 | 2.016% |
| paweljakubas | 5 | 2.016% |
| basetunnel | 5 | 2.016% |
| pagio | 4 | 1.612% |
| nhenin | 4 | 1.612% |
| nemo83 | 4 | 1.612% |
| mpizenberg | 4 | 1.612% |
| gufmar | 4 | 1.612% |
| aniketd | 4 | 1.612% |
| wolf31o2 | 3 | 1.209% |
| kenerik | 3 | 1.209% |
| dkaidalov | 3 | 1.209% |
| david-a-clark | 3 | 1.209% |
| Cerkoryn | 3 | 1.209% |
| zliu41 | 2 | .806% |
| wpennemans | 2 | .806% |
| Unisay | 2 | .806% |
| SupernaviX | 2 | .806% |
| SeungheonOh | 2 | .806% |
| Lucsanszky | 2 | .806% |
| kingslavcho | 2 | .806% |
| katomm | 2 | .806% |
| juanlazarte | 2 | .806% |
| carlostome | 2 | .806% |
| Titan-C | 1 | .403% |
| thenic95 | 1 | .403% |
| musik-c | 1 | .403% |
| maureenblack | 1 | .403% |
| MarcelKlammer | 1 | .403% |
| kitounliu | 1 | .403% |
| Kammerlo | 1 | .403% |
| hjeljeli32 | 1 | .403% |
| gitmachtl | 1 | .403% |
| drospa | 1 | .403% |
| copilot-pull-request-reviewer[bot] | 1 | .403% |
| btbf | 1 | .403% |
| berewt | 1 | .403% |

### [All users](reviews.md)

```bash
curl -s \
  https://raw.githubusercontent.com/rphair/repo-review-stats/refs/heads/main/reports/CIPs-monthly/reviews.txt \
  | grep ^2026-09 \
  | bash <(curl -s https://raw.githubusercontent.com/rphair/repo-review-stats/refs/heads/main/rr-report) \
  > reviews.md
```
(see link for full listing)
