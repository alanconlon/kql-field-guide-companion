# KQL Field Guide: companion files

The queries and practice data for *KQL Field Guide: Hunting identity attacks in Microsoft Sentinel* by Alan Conlon.

## Practise for free

`companion-data/setup-book.kql` creates three tables (`SigninLogs`, `AuditLogs`, `OfficeActivity`) holding one fictional week at a company called Contoso, in Microsoft's free Azure Data Explorer cluster:

1. Go to dataexplorer.azure.com/freecluster, sign in with any Microsoft account, and create the free cluster and a database.
2. Click the database in the left-hand panel so it's selected, open a query window, paste in the whole of `setup-book.kql`, select all of it and run it.
3. Check with `SigninLogs | count`: a little over six hundred rows.

`companion-data/all-queries-test-run.kql` is every query in the book, in order, with the placeholders filled in for the Contoso data, so you can check your results against the book.

All names, accounts and companies in the data are invented, and every IP address is from the ranges reserved for documentation.

## The queries

Each file is the version printed in the book, apart from corrections, which are dated at the top of the file. Anything in `[SQUARE_BRACKETS]` is a value only you know. Thresholds and lookback windows are `let` statements at the top.

| Query | Table | Where | File |
| --- | --- | --- | --- |
| Failed sign-ins per user | SigninLogs | Ch 1 | `queries/basics/failed-signins-per-user.kql` |
| Real failures, with the interrupts removed | SigninLogs | Ch 2 | `queries/basics/real-failures.kql` |
| Your tenant's result code mix | SigninLogs | Ch 2 | `queries/basics/resulttype-mix.kql` |
| Password spray: breadth per IP | SigninLogs | Ch 3 | `queries/password-spray/spray-breadth.kql` |
| Password spray then right password | SigninLogs | Ch 3 | `queries/password-spray/spray-then-success.kql` |
| MFA fatigue: denied prompts per user | SigninLogs | Ch 4 | `queries/mfa-fatigue/prompt-burst.kql` |
| MFA fatigue then success | SigninLogs | Ch 4 | `queries/mfa-fatigue/fatigue-then-success.kql` |
| Impossible travel (tuned version) | SigninLogs | Ch 5 | `queries/impossible-travel/impossible-travel.kql` |
| Sign-ins from abroad that didn't get through | SigninLogs | Ch 5 | `queries/impossible-travel/blocked-abroad.kql` |
| Break-glass sign-ins and attempts | SigninLogs | Ch 6 | `queries/break-glass/breakglass-signins.kql` |
| Changes to break-glass accounts | AuditLogs | Ch 6 | `queries/break-glass/breakglass-changes.kql` |
| Privileged role assignments, PIM-aware | AuditLogs | Ch 7 | `queries/privileged-roles/role-assignments.kql` |
| Role assigned outside PIM | AuditLogs | Ch 7 | `queries/privileged-roles/outside-pim.kql` |
| Role-assignable group additions | AuditLogs | Ch 7 | `queries/privileged-roles/role-group-adds.kql` |
| Suspicious inbox rules | OfficeActivity | Ch 8 | `queries/inbox-rules/suspicious-rules.kql` |
| Inbox rule after sign-in | OfficeActivity, SigninLogs | Ch 8 | `queries/inbox-rules/rule-after-signin.kql` |
| Mailbox forwarding set or removed (not a rule) | OfficeActivity | Ch 8 | `queries/inbox-rules/mailbox-forwarding.kql` |
| Forwarding outside the organisation | OfficeActivity | Ch 8 | `queries/inbox-rules/external-forwarding.kql` |
| Rules that hide words like invoice or hacked | OfficeActivity | Ch 8 | `queries/inbox-rules/rule-keywords.kql` |
| Failed sign-in spike per account | SigninLogs | Ch 7b | `queries/more-hunts/01-failed-signin-spike.kql` |
| Legacy authentication | SigninLogs | Ch 7b | `queries/more-hunts/05-legacy-auth.kql` |
| Conditional Access policy changes | AuditLogs | Ch 7b | `queries/more-hunts/07-conditional-access-changes.kql` |
| Security defaults switched off | AuditLogs | Ch 7b | `queries/more-hunts/07b-security-defaults-off.kql` |
| Report-only policies that would have blocked (real tenant only) | SigninLogs | Ch 7b | `queries/more-hunts/07c-report-only-would-block.kql` |
| Service principal and app credentials | AuditLogs | Ch 7b | `queries/more-hunts/08-service-principal-credentials.kql` |
| Sign-ins from unexpected countries | SigninLogs | Ch 7b | `queries/more-hunts/10-unexpected-countries.kql` |
| First-time sign-in to an app | SigninLogs | Ch 7b | `queries/more-hunts/11-first-time-app.kql` |
| Dormant account suddenly active | SigninLogs | Ch 7b | `queries/more-hunts/12-dormant-account.kql` |
| Combining weaker signals into a score | SigninLogs, OfficeActivity | Ch 9 | `queries/rules/weak-signal-score.kql` |
| First-hour account timeline | SigninLogs, OfficeActivity, AuditLogs | Ch 10 | `queries/triage/account-timeline.kql` |
| Threshold baseline with percentiles | SigninLogs | Appendix C | `queries/rules/threshold-baseline.kql` |

## Something not working?

Microsoft changes tables, operation names and portals. If a query stops working, Appendix C of the book has a checklist for finding out why. If it's the query that's wrong, open an issue here and the fix will go into this repo.

Licence: MIT (see LICENSE).
