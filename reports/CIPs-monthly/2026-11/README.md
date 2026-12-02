## CIPs repo review stats - monthly - November 2026

To verify results, copy and run any command below.  Date boundaries are in UTC.

### [CIP editors only](reviews-editors.md)

```bash
curl -s \
  https://raw.githubusercontent.com/rphair/repo-review-stats/refs/heads/main/reports/CIPs-monthly/reviews.txt \
  | grep '^2026-11' \
  | awk '$2 ~ /^(rphair|Ryun1|perturbing|ch1bo|Crypto2099)$/' \
  | bash <(curl -s https://raw.githubusercontent.com/rphair/repo-review-stats/refs/heads/main/rr-report) \
  > reviews-editors.md
```
| ***user*** | ***review SIZE*** | ***% total 181236*** |
| --- | --- | --- |
| rphair | 122818 | 67.766% |
| Crypto2099 | 45664 | 25.195% |
| perturbing | 7401 | 4.083% |
| Ryun1 | 5353 | 2.953% |

| ***user*** | ***review COUNT*** | ***% total 510*** |
| --- | --- | --- |
| rphair | 267 | 52.352% |
| Crypto2099 | 173 | 33.921% |
| perturbing | 38 | 7.450% |
| Ryun1 | 32 | 6.274% |

### [All users except CIP editors](reviews-non-eds.md)

```bash
curl -s \
  https://raw.githubusercontent.com/rphair/repo-review-stats/refs/heads/main/reports/CIPs-monthly/reviews.txt \
  | grep ^2026-11 \
  | awk '$2 !~ /^(rphair|Ryun1|perturbing|ch1bo|Crypto2099)$/' \
  | bash <(curl -s https://raw.githubusercontent.com/rphair/repo-review-stats/refs/heads/main/rr-report) \
  > reviews-non-eds.md
```
| ***user*** | ***review SIZE*** | ***% total 181089*** |
| --- | --- | --- |
| katomm | 33346 | 18.414% |
| quantova-inc | 14411 | 7.957% |
| yHSJ | 11005 | 6.077% |
| Agora-Cardano | 10424 | 5.756% |
| willjgould | 10289 | 5.681% |
| GS1973 | 7424 | 4.099% |
| Cerkoryn | 7410 | 4.091% |
| matiwinnetou | 6252 | 3.452% |
| keyan-m | 6148 | 3.395% |
| giorgospanagiotakos-iog | 5499 | 3.036% |
| paweljakubas | 5291 | 2.921% |
| styg-DRep | 4471 | 2.468% |
| basetunnel | 4172 | 2.303% |
| angerman | 3651 | 2.016% |
| mezuny | 3562 | 1.966% |
| wolf31o2 | 2960 | 1.634% |
| polinavino | 2907 | 1.605% |
| lehins | 2842 | 1.569% |
| colll78 | 2841 | 1.568% |
| david-a-clark | 2765 | 1.526% |
| fallen-icarus | 2712 | 1.497% |
| emmanuel-musau | 2487 | 1.373% |
| wadler | 2078 | 1.147% |
| gufmar | 2067 | 1.141% |
| ptrdsh | 2017 | 1.113% |
| Emmanuel-Tyty | 2001 | 1.104% |
| drospa | 1883 | 1.039% |
| hjeljeli32 | 1882 | 1.039% |
| thenic95 | 1732 | .956% |
| scasplte2 | 1711 | .944% |
| Luivatra | 1630 | .900% |
| KtorZ | 1408 | .777% |
| curiecrypt | 1364 | .753% |
| gitmachtl | 1241 | .685% |
| Soupstraw | 1178 | .650% |
| kwxm | 1123 | .620% |
| Quantumplation | 1045 | .577% |
| Robariano | 866 | .478% |
| WhatisRT | 728 | .402% |
| nhenin | 695 | .383% |
| mpizenberg | 555 | .306% |
| maureenblack | 430 | .237% |
| cryptoleo79 | 318 | .175% |
| SeungheonOh | 160 | .088% |
| kenerik | 59 | .032% |
| wpennemans | 34 | .018% |
| damrobi | 15 | .008% |
| zliu41 | 0 | 0% |

| ***user*** | ***review COUNT*** | ***% total 438*** |
| --- | --- | --- |
| katomm | 130 | 29.680% |
| styg-DRep | 32 | 7.305% |
| giorgospanagiotakos-iog | 27 | 6.164% |
| paweljakubas | 21 | 4.794% |
| GS1973 | 21 | 4.794% |
| quantova-inc | 19 | 4.337% |
| Cerkoryn | 15 | 3.424% |
| yHSJ | 14 | 3.196% |
| willjgould | 13 | 2.968% |
| thenic95 | 11 | 2.511% |
| lehins | 11 | 2.511% |
| hjeljeli32 | 11 | 2.511% |
| mezuny | 10 | 2.283% |
| angerman | 8 | 1.826% |
| ptrdsh | 7 | 1.598% |
| fallen-icarus | 7 | 1.598% |
| curiecrypt | 6 | 1.369% |
| KtorZ | 6 | 1.369% |
| wolf31o2 | 5 | 1.141% |
| keyan-m | 4 | .913% |
| gufmar | 4 | .913% |
| colll78 | 4 | .913% |
| Agora-Cardano | 4 | .913% |
| wadler | 3 | .684% |
| scasplte2 | 3 | .684% |
| polinavino | 3 | .684% |
| mpizenberg | 3 | .684% |
| gitmachtl | 3 | .684% |
| drospa | 3 | .684% |
| david-a-clark | 3 | .684% |
| basetunnel | 3 | .684% |
| Emmanuel-Tyty | 3 | .684% |
| maureenblack | 2 | .456% |
| emmanuel-musau | 2 | .456% |
| Soupstraw | 2 | .456% |
| Robariano | 2 | .456% |
| Luivatra | 2 | .456% |
| zliu41 | 1 | .228% |
| wpennemans | 1 | .228% |
| nhenin | 1 | .228% |
| matiwinnetou | 1 | .228% |
| kwxm | 1 | .228% |
| kenerik | 1 | .228% |
| damrobi | 1 | .228% |
| cryptoleo79 | 1 | .228% |
| WhatisRT | 1 | .228% |
| SeungheonOh | 1 | .228% |
| Quantumplation | 1 | .228% |

### [All users](reviews.md)

```bash
curl -s \
  https://raw.githubusercontent.com/rphair/repo-review-stats/refs/heads/main/reports/CIPs-monthly/reviews.txt \
  | grep ^2026-11 \
  | bash <(curl -s https://raw.githubusercontent.com/rphair/repo-review-stats/refs/heads/main/rr-report) \
  > reviews.md
```
(see link for full listing)
