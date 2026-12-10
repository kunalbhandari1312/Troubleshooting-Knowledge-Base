# Triage flow

How an L1 engineer handles a ticket from the first report to resolution or escalation.

```mermaid
flowchart TD
    A[User reports an issue] --> B{How many users are affected}
    B -->|Many users or a critical service is down| C[Set high priority and escalate to L2 immediately]
    B -->|One user| D[Collect details: symptom, exact error, since when, what changed]
    D --> E{Matching knowledge base article}
    E -->|Yes| F[Follow the article steps]
    E -->|No| G[Run basic checks: restart, connectivity, account status]
    F --> H{Resolved}
    G --> H
    H -->|Yes| I[Verify with the user, document the fix, close the ticket]
    H -->|No| J[Escalate to L2 with a clear handoff note]
```

## Details to collect in every ticket

- Who is affected and how many people
- Exact error message or screenshot
- When it started and what changed before that
- Device, operating system and location
- Business impact, which drives the priority
