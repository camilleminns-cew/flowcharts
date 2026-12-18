# Flowchart 1 — How Upgrade & Save gets from a signed bill to a launched program

*Washington HB 2296 (Ch. 136, Laws of 2026), with consumer-protection amendments — ideal implementation timeline.*

> **How to edit:** each box is one line in the diagram below. Change the wording inside the quotes to edit a step. The tag after each line (`:::milestone`, `:::process`, `:::protection`, `:::input`) sets its color — leave it in place. GitHub renders this automatically; no tools needed.

```mermaid
flowchart LR
  billpass["Bill passes"]:::milestone
  rm["Rulemaking sets program design for Upgrade and Save"]:::process
  utc["UTC rulemaking for IOUs (binding)"]:::process
  commerce["Commerce role for COUs<br/>(verify: binding rule vs. model or guidance)"]:::process
  design["With rules set, utilities design programs"]:::process
  funds["Secure low-cost capital<br/>(rate base, conservation bonds)"]:::process
  billing["Update billing systems for the cost-recovery charge"]:::process
  elig["Set measures, contractors, and eligibility;<br/>screen for assistance applied first"]:::process
  enroll["ENROLLMENT PROTECTION<br/>owner authorization, tenant written consent,<br/>and disclosure before any work"]:::protection
  launch["Offerings launch"]:::milestone
  operate["Program operating:<br/>savings measured and verified"]:::process
  fund["Revolving fund grows as payments return to the utility"]:::milestone
  rmprot["PROTECTIONS SET IN RULE<br/>net-savings margin and method, contractor and quality assurance,<br/>disconnection and arrearage, charge adjustment and refund,<br/>tenant disclosure and no rent increase"]:::protection
  opprot["ONGOING PROTECTION<br/>if savings fall short, the charge is adjusted or refunded;<br/>no shutoff for the charge; dispute pathway"]:::protection
  in1["STAKEHOLDER INPUT<br/>public comment, workshops,<br/>Commerce and AG consultation"]:::input
  in2["STAKEHOLDER INPUT<br/>tariff filing and approval (intervention)"]:::input
  eval["STAKEHOLDER INPUT<br/>biennial report to legislature"]:::input

  billpass --> rm --> design
  rm -.-> utc
  rm -.-> commerce
  design --> funds
  design --> billing
  design --> elig
  funds --> enroll
  billing --> enroll
  elig --> enroll
  enroll --> launch --> operate --> fund
  rm -.-> rmprot
  rm -.-> in1
  design -.-> in2
  operate -.-> opprot
  operate -.-> eval
  eval -. refine rules .-> rm

  classDef milestone fill:#102231,stroke:#102231,color:#ffffff;
  classDef process fill:#f4f1ef,stroke:#1e415b,color:#102231;
  classDef protection fill:#f8c037,stroke:#b07d0a,color:#102231;
  classDef input fill:#3f88c5,stroke:#28567f,color:#ffffff;
```

**Legend**

| Color | Meaning |
|---|---|
| New Navy | Milestone |
| Neutral Beige | Process step |
| Electric Yellow | Consumer protection |
| Throwback Blue | Stakeholder input point |

*Dashed connectors mark overlays (protections, input points, and the evaluation loop back into rulemaking); the solid line is the main spine from bill passage to launch.*
