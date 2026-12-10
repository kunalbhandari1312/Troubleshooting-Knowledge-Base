# Troubleshooting Knowledge Base

Step-by-step troubleshooting guides for common L1 IT support issues. Every guide uses the same template (symptoms, cause, resolution, verification, escalation) so it can be followed quickly while working a ticket.

> **Status: work in progress.** Articles stay marked **Draft** until each one has been reproduced in a lab VM and has screenshots. Then the status changes to **Tested**.

## Articles

| Article | Category | Status |
|---|---|---|
| [Wi-Fi connected but no internet](docs/network/wifi-connected-no-internet.md) | Network | Draft |
| [Reset a password and unlock an Active Directory account](docs/accounts/ad-password-reset-and-unlock.md) | Accounts | Draft |
| [PC running slow](docs/windows/slow-pc.md) | Windows | Draft |
| [Printer not printing](docs/printers/printer-not-printing.md) | Printers | Draft |

## Process documents

- [Triage flow](docs/triage-flow.md): how a ticket moves from report to resolution or escalation
- [Escalation matrix and handoff note](docs/escalation-matrix.md): when to escalate to L2 and what to include
- [Article template](docs/_template.md): copy this to start a new article

## Repository layout

```
troubleshooting-knowledge-base/
|-- README.md
|-- docs/
|   |-- _template.md
|   |-- triage-flow.md
|   |-- escalation-matrix.md
|   |-- accounts/
|   |-- network/
|   |-- printers/
|   `-- windows/
`-- assets/
    `-- screenshots/        one folder per article
```

## How each article is written

- One issue per article, titled the way a user would describe the problem
- Quick checks first, then numbered resolution steps, simplest first
- Risky or irreversible steps carry a warning
- Every article ends with a verification step and clear escalation criteria
- Screenshots come from my own lab VMs and live in `assets/screenshots/<article-name>/`

## Lab environment

TODO: add your setup here, for example host OS, VirtualBox version, a Windows 10 client VM and a Windows Server domain controller VM.

## Author

TODO: your name and LinkedIn profile.
