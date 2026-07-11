# Price Radar

Price Radar is an evidence-first pricing intelligence concept for retail teams. It turns a bounded set of market observations into comparable prices, explainable pricing signals, and reviewable commercial actions.

This repository is the public architecture and approach overview for the hackathon project. It deliberately does not contain the private implementation, live credentials, customer configuration, source-specific acquisition logic, or production deployment details.

## The idea in one sentence

Collect market evidence, resolve whether offers are truly comparable, apply explicit pricing rules, and give people a traceable path from observation to decision.

## System at a glance

```mermaid
flowchart LR
    A[Storefronts and market sources] --> B[Acquisition]
    B --> C[Offer observations]
    C --> D[Normalize and preserve provenance]
    D --> E[Targeted candidate discovery]
    E --> F[AI-assisted adjudication]
    F --> G[Deterministic review policy]
    G --> H[Published comparisons]
    H --> I[Pricing intelligence]
    I --> J[Decision workspace]
    J --> K[Human review and action]
    K -. feedback .-> G

    P[Pricing policy] --> I
    Q[Evidence and audit trail] --- C
    Q --- F
    Q --- H
    Q --- I
    Q --- J
```

The system is intentionally hybrid:

- acquisition and data quality checks are deterministic;
- AI handles the semantic question of whether two differently written offers describe the same sellable product;
- pricing calculations and policy classifications are deterministic;
- people review uncertainty and approve consequential actions.

## What the system produces

| Output | What it means | Used by |
| --- | --- | --- |
| Offer observation | A time-stamped view of price, availability, promotion evidence, and source context | Data quality, comparisons |
| Candidate pair | A proposed relationship between an anchor product and a market listing | AI adjudication, review |
| Comparison | An audited, classified relationship with evidence and confidence | Indexes, policy evaluation |
| Pricing index | A versioned aggregate of comparable prices with coverage | Market overview |
| Strategy deviation | A policy-based classification such as above, on, or below strategy | Opportunity triage |
| Commercial briefing | A ranked summary whose claims link back to evidence | Commercial decision-making |

## How a market check works

1. Define a versioned product basket and the pricing policy to evaluate.
2. Acquire bounded observations from approved market sources.
3. Normalize titles, brands, quantities, units, prices, availability, and promotion signals while retaining the original evidence.
4. Generate a small set of plausible candidates for each anchor product.
5. Ask an AI adjudicator to classify identity and comparability, with cited evidence and explicit uncertainty.
6. Apply deterministic validation and review rules. Uncertain or conflicting cases go to a human queue.
7. Publish only validated comparisons into indexes, policy evaluations, alerts, and briefings.
8. Let users inspect the evidence, ask bounded questions, and decide what action is appropriate.

## Repository map

- [System architecture](docs/system-architecture.md) — components, boundaries, and end-to-end flow.
- [Activities and data products](docs/activities.md) — what each activity does and what it emits.
- [Domain data model](docs/data-model.md) — the public vocabulary for products, offers, evidence, and comparisons.
- [AI and trust boundaries](docs/ai-and-trust.md) — where AI is useful, where it is not authoritative, and how uncertainty is handled.
- [Demo walkthrough](docs/demo-walkthrough.md) — a concise story for presenting the approach.

## What is intentionally out of scope here

This public repository is not a runnable copy of the private service. It omits source-specific collectors, implementation code, infrastructure manifests, database migrations, internal prompts, private datasets, live URLs, credentials, and customer-specific configuration.

The diagrams use neutral names so the approach can be understood without exposing the details of any one deployment.

