# Troubleshooting Knowledge Base

Step-by-step troubleshooting guides for common L1 IT support issues. Every guide uses the same template (symptoms, cause, resolution, verification, escalation) so it can be followed quickly while working a ticket.

## Articles

| Article | Category | Status |
|---|---|---|
| [Wi-Fi connected but no internet](docs/network/wifi-connected-no-internet.md) | Network | Tested |
| [Reset a password and unlock an Active Directory account](docs/accounts/ad-password-reset-and-unlock.md) | Accounts | Tested |
| [PC running slow](docs/windows/slow-pc.md) | Windows | Tested |
| [Printer not printing](docs/printers/printer-not-printing.md) | Printers | Tested |

## Process documents

- [Triage flow](docs/triage-flow.md): how a ticket moves from report to resolution or escalation
- [Escalation matrix and handoff note](docs/escalation-matrix.md): when to escalate to L2 and what to include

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

**Host machine:** [Device name	LAPTOP-47JRTLLM], 
[Processor	Intel(R) Celeron(R) N4020 CPU @ 1.10GHz   1.10 GHz], 
[Installed RAM	4.00 GB], [Windows 11 version 22H2] 

- **Virtualization:**
- 
- Oracle VirtualBox [Version 7.2.8 r173730(Qt6.8.0)]
-   
- **Virtual machines:**
-  
- Windows 10 client: [Pro version], [2.00] GB RAM
- Windows Server (domain controller): [Version 1809(OS Build 17763.3650)], [2.00] GB RAM
- 
- **Articles tested on:**
-
- ["Windows 10 client VM"],
- ["Domain Controller VM"],
- [Ticketing System VM]

## Author

Kunal Bhandari, Tech Support Engineer
LinkedIn: https://linkedin.com/in/kunal-bhandari-696546211/
