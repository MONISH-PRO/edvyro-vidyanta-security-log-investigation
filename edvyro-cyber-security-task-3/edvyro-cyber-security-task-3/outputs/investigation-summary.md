# Vidyanta Portal Security Log Investigation — Summary

## Scope
Synthetic authentication-related events covering 16–18 November 2026 (IST).
- Raw CSV rows: 4,071
- Exact duplicate rows removed: 50
- Unique normalized events: 4,021
- Login events: 2,590

## Detection results
- Brute-force windows: 0
- Password-spraying windows: 168
- Successful logins matching success-after-failures rule: 3
- Unusual-access review rows: 1204
- High-risk/control events: 62

## Interpretation limits
- Detection thresholds identify patterns for investigation; they do not prove malicious intent.
- Shared campus, mobile-carrier and VPN addresses can represent multiple users.
- Passwords are not present in the logs; spraying and credential stuffing cannot always be distinguished.
- Correlate findings with helpdesk reports, approved changes and user confirmation before attribution.

## Output files
- outputs/normalized-events.csv
- outputs/brute-force-hits.csv
- outputs/password-spray-hits.csv
- outputs/success-after-failures.csv
- outputs/unusual-access-review.csv
- outputs/high-risk-events.csv
- outputs/incident-timeline.csv
- outputs/investigation-findings.csv
- outputs/top-failure-ips.csv
- outputs/top-failure-accounts.csv