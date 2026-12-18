[flowchart-2-customer-experience.md](https://github.com/user-attachments/files/36561901/flowchart-2-customer-experience.md)
# Flowchart 2 — How Upgrade & Save works for a customer

*Yellow steps are the consumer protections — and where a renter's protections attach.*

> **How to edit:** each box is one line in the diagram below. Change the wording inside the quotes to edit a step. The tag after each line (`:::milestone`, `:::process`, `:::protection`, `:::decision`) sets its color — leave it in place. GitHub renders this automatically; no tools needed.

```mermaid
flowchart TD
  start["Customer contacts the utility to start"]:::milestone
  elig["Utility confirms household and measure eligibility"]:::process
  screen["PROTECTION: available grants, weatherization, and incentives<br/>applied FIRST to cut the amount financed"]:::protection
  apply["Owner applies and is approved to participate"]:::process
  quote["Approved contractor list; customer gets quotes,<br/>savings estimate, and cost-recovery charge estimate"]:::process
  test{"Charge at or below 80% of savings?"}:::decision
  buydown["PROTECTION: owner (never the tenant) may make an optional<br/>copay to reach 80% or less; if not, the project is<br/>re-scoped or does not proceed"]:::protection
  consent["RENTER PROTECTION: owner gives tenant full written disclosure<br/>(charge, term, estimated savings, non-payment terms, not personal debt)<br/>and obtains written consent before work begins"]:::protection
  install["Installation proceeds; contractor bills utility;<br/>utility reimburses contractor"]:::process
  charge["Cost-recovery charge added to each bill;<br/>actual energy savings measured"]:::process
  adjust["PROTECTION: if realized savings fall short,<br/>the charge is adjusted or refunded"]:::protection
  nodisc["PROTECTION: sole nonpayment of the charge does not cause<br/>disconnection; dispute pathway through utility or UTC"]:::protection
  move["RENTER PROTECTION: on move or turnover the charge stays with the meter,<br/>and the successor tenant gets disclosure (and consent) before signing a lease"]:::protection
  done["Charge continues until the utility's investment is fully recovered"]:::milestone

  start --> elig --> screen --> apply --> quote --> test
  test -->|no| buydown
  buydown --> consent
  test -->|yes| consent
  consent --> install --> charge --> adjust --> nodisc --> move --> done

  classDef milestone fill:#102231,stroke:#102231,color:#ffffff;
  classDef process fill:#f4f1ef,stroke:#1e415b,color:#102231;
  classDef protection fill:#f8c037,stroke:#b07d0a,color:#102231;
  classDef decision fill:#5F98D7,stroke:#1e415b,color:#102231;
```

**Legend**

| Color | Meaning |
|---|---|
| New Navy | Start / end |
| Neutral Beige | Process step |
| Electric Yellow | Consumer / renter protection |
| Throwback Blue | Decision |

*For an owner-occupant, the tenant-specific steps (disclosure and consent, successor disclosure) simply do not apply; everything else is the same path.*
