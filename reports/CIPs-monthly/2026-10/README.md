## CIPs repo review stats - monthly - September 2026

To verify results, copy and run any command below.  Date boundaries are in UTC.

### [CIP editors only](reviews-editors.md)

```bash
curl -s \
  https://raw.githubusercontent.com/rphair/repo-review-stats/refs/heads/main/reports/CIPs-monthly/reviews.txt \
  | grep '^2026-10' \
  | awk '$2 ~ /^(rphair|Ryun1|perturbing|ch1bo|Crypto2099)$/' \
  | bash <(curl -s https://raw.githubusercontent.com/rphair/repo-review-stats/refs/heads/main/rr-report) \
  > reviews-editors.md
```
| ***user*** | ***review SIZE*** | ***% total 91063*** |
| --- | --- | --- |
| rphair | 54766 | 60.140% |
| Crypto2099 | 26108 | 28.670% |
| perturbing | 5449 | 5.983% |
| ch1bo | 4407 | 4.839% |
| Ryun1 | 333 | .365% |

| ***user*** | ***review COUNT*** | ***% total 225*** |
| --- | --- | --- |
| rphair | 104 | 46.222% |
| Crypto2099 | 87 | 38.666% |
| perturbing | 20 | 8.888% |
| ch1bo | 7 | 3.111% |
| Ryun1 | 7 | 3.111% |

### [All users except CIP editors](reviews-non-eds.md)

```bash
curl -s \
  https://raw.githubusercontent.com/rphair/repo-review-stats/refs/heads/main/reports/CIPs-monthly/reviews.txt \
  | grep ^2026-10 \
  | awk '$2 !~ /^(rphair|Ryun1|perturbing|ch1bo|Crypto2099)$/' \
  | bash <(curl -s https://raw.githubusercontent.com/rphair/repo-review-stats/refs/heads/main/rr-report) \
  > reviews-non-eds.md
```
| ***user*** | ***review SIZE*** | ***% total 220686*** |
| --- | --- | --- |
| matiwinnetou | 44225 | 20.039% |
| willjgould | 26296 | 11.915% |
| quantova-inc | 13899 | 6.298% |
| AndrewWestberg | 12838 | 5.817% |
| nhenin | 12236 | 5.544% |
| GS1973 | 11873 | 5.380% |
| basetunnel | 10938 | 4.956% |
| Cerkoryn | 9141 | 4.142% |
| colll78 | 8941 | 4.051% |
| nemo83 | 8610 | 3.901% |
| styamanda | 8040 | 3.643% |
| SupernaviX | 7093 | 3.214% |
| kwxm | 5319 | 2.410% |
| wpennemans | 4053 | 1.836% |
| ptrdsh | 3805 | 1.724% |
| Kammerlo | 3704 | 1.678% |
| redoracle | 3625 | 1.642% |
| GreenSun-Tech | 3478 | 1.575% |
| mpizenberg | 1982 | .898% |
| zliu41 | 1811 | .820% |
| RSoulatIOHK | 1808 | .819% |
| polinavino | 1683 | .762% |
| IanoNjuguna | 1673 | .758% |
| brouwerQ | 1527 | .691% |
| gitmachtl | 1524 | .690% |
| Unisay | 1330 | .602% |
| LallyMack | 1082 | .490% |
| wadler | 898 | .406% |
| paluh | 886 | .401% |
| yHSJ | 681 | .308% |
| lehins | 670 | .303% |
| predge-ai | 653 | .295% |
| gufmar | 640 | .290% |
| SeungheonOh | 634 | .287% |
| katomm | 575 | .260% |
| david-a-clark | 444 | .201% |
| giorgospanagiotakos-iog | 436 | .197% |
| willmtl | 362 | .164% |
| wolf31o2 | 332 | .150% |
| cryptoleo79 | 310 | .140% |
| Benjmhart | 194 | .087% |
| carlostome | 165 | .074% |
| aniketd | 134 | .060% |
| ArmanAbid | 99 | .044% |
| M2AF | 32 | .014% |
| irvenkapata | 7 | .003% |

| ***user*** | ***review COUNT*** | ***% total 194*** |
| --- | --- | --- |
| GS1973 | 23 | 11.855% |
| quantova-inc | 21 | 10.824% |
| basetunnel | 16 | 8.247% |
| SupernaviX | 16 | 8.247% |
| zliu41 | 9 | 4.639% |
| matiwinnetou | 9 | 4.639% |
| kwxm | 9 | 4.639% |
| Kammerlo | 9 | 4.639% |
| colll78 | 6 | 3.092% |
| Cerkoryn | 6 | 3.092% |
| wolf31o2 | 4 | 2.061% |
| willjgould | 4 | 2.061% |
| ptrdsh | 4 | 2.061% |
| yHSJ | 3 | 1.546% |
| styamanda | 3 | 1.546% |
| nhenin | 3 | 1.546% |
| mpizenberg | 3 | 1.546% |
| lehins | 3 | 1.546% |
| giorgospanagiotakos-iog | 3 | 1.546% |
| Unisay | 3 | 1.546% |
| GreenSun-Tech | 3 | 1.546% |
| AndrewWestberg | 3 | 1.546% |
| paluh | 2 | 1.030% |
| nemo83 | 2 | 1.030% |
| gitmachtl | 2 | 1.030% |
| david-a-clark | 2 | 1.030% |
| carlostome | 2 | 1.030% |
| brouwerQ | 2 | 1.030% |
| aniketd | 2 | 1.030% |
| wpennemans | 1 | .515% |
| willmtl | 1 | .515% |
| wadler | 1 | .515% |
| redoracle | 1 | .515% |
| predge-ai | 1 | .515% |
| polinavino | 1 | .515% |
| katomm | 1 | .515% |
| irvenkapata | 1 | .515% |
| gufmar | 1 | .515% |
| cryptoleo79 | 1 | .515% |
| SeungheonOh | 1 | .515% |
| RSoulatIOHK | 1 | .515% |
| M2AF | 1 | .515% |
| LallyMack | 1 | .515% |
| IanoNjuguna | 1 | .515% |
| Benjmhart | 1 | .515% |
| ArmanAbid | 1 | .515% |

### [All users](reviews.md)

```bash
curl -s \
  https://raw.githubusercontent.com/rphair/repo-review-stats/refs/heads/main/reports/CIPs-monthly/reviews.txt \
  | grep ^2026-10 \
  | bash <(curl -s https://raw.githubusercontent.com/rphair/repo-review-stats/refs/heads/main/rr-report) \
  > reviews.md
```
(see link for full listing)
