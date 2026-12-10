# Escalation matrix and handoff note

## When to escalate

| Issue type | L1 handles | Escalate to L2 when |
|---|---|---|
| Accounts and passwords | Password reset, account unlock, group membership changes allowed by policy | The same account keeps locking out, a privileged account is involved, or the issue affects many users |
| Network | Wi-Fi reconnect, IP renew, basic ping tests, driver checks | The problem also happens on a wired connection, many users are offline, or the default gateway is unreachable |
| Windows and applications | Restart, startup apps, disk space, Windows Update, system file check | A crash repeats after the standard steps, or a fix needs admin changes beyond L1 rights |
| Printers | Queue clearing, spooler restart, driver reinstall on one PC | The printer is offline for several users, or a hardware fault is suspected |
| Security | Report and record | Any suspected phishing, malware or data exposure goes to the security team immediately |

## Handoff note template

Copy this into the ticket when escalating.

```
Ticket ID:
User and device:
Issue summary:
Impact and priority:
Steps already tried (with results):
Error messages / screenshots / logs:
Suggested next step:
```

A good handoff means L2 does not have to ask the user the same questions again.
