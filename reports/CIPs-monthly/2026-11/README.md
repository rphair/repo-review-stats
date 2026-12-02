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

### [All users except CIP editors](reviews-non-eds.md)

```bash
curl -s \
  https://raw.githubusercontent.com/rphair/repo-review-stats/refs/heads/main/reports/CIPs-monthly/reviews.txt \
  | grep ^2026-11 \
  | awk '$2 !~ /^(rphair|Ryun1|perturbing|ch1bo|Crypto2099)$/' \
  | bash <(curl -s https://raw.githubusercontent.com/rphair/repo-review-stats/refs/heads/main/rr-report) \
  > reviews-non-eds.md
```

### [All users](reviews.md)

```bash
curl -s \
  https://raw.githubusercontent.com/rphair/repo-review-stats/refs/heads/main/reports/CIPs-monthly/reviews.txt \
  | grep ^2026-11 \
  | bash <(curl -s https://raw.githubusercontent.com/rphair/repo-review-stats/refs/heads/main/rr-report) \
  > reviews.md
```
(see link for full listing)
