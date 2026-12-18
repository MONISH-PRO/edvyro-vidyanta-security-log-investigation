# Task 3 checklist: security log investigation

## Normalise

- [ ] Times converted to UTC for all three sources (and checked on the three example times)
- [ ] Accounts lower case without spaces or the email domain
- [ ] IP addresses without ports, brackets or the proxy
- [ ] Actions, outcomes and reasons mapped to one vocabulary
- [ ] Exact duplicate rows removed and counted

## Detect

- [ ] A baseline: logins per hour and the normal failure rate
- [ ] Rules for brute force, spraying, success after failures and unusual access
- [ ] Every rule has a threshold, a window and expected false positives
- [ ] Hits checked one by one; false positives explained (change calendar, exam rush)

## Explain

- [ ] A timeline in UTC with IST beside it
- [ ] Every line marked evidence, assumption or unknown
- [ ] Affected accounts listed by ID with the action each needs
- [ ] Helpdesk tickets matched to log events

## Report

- [ ] Incident report PDF from the template
- [ ] Containment actions ranked, including what a password reset does not fix
- [ ] Logging improvements
- [ ] No names, emails or real data; IDs and documentation addresses only
- [ ] One public or view-only link with the notebook or spreadsheet and the PDF
