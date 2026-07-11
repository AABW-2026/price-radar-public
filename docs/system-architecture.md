# System architecture

Price Radar is organized around one evidence pipeline and several decision surfaces. The public architecture below describes responsibilities rather than a particular vendor or deployment topology.

## End-to-end view

```mermaid
flowchart TB
    subgraph Sources[Market evidence]
        S1[Approved storefronts]
        S2[Optional supplied files or feeds]
    end

    subgraph Acquire[1. Acquire]
        A1[Scope selection]
        A2[Source connectors]
        A3[Run health checks]
    end

    subgraph Evidence[2. Preserve evidence]
        E1[Raw listing evidence]
        E2[Normalized offer observations]
        E3[Run and provenance records]
    end

    subgraph Resolve[3. Resolve comparability]
        R1[Candidate generation]
        R2[AI adjudication]
        R3[Deterministic review policy]
        R4[Human review queue]
    end

    subgraph Intelligence[4. Publish intelligence]
        I1[Validated comparisons]
        I2[Pricing indexes and coverage]
        I3[Policy evaluations and candidate prices]
        I4[Briefings and bounded answers]
    end

    subgraph Experience[5. Help people decide]
        X1[Overview]
        X2[Opportunity workspace]
        X3[Evidence and review]
        X4[Read-only copilot]
    end

    S1 --> A2
    S2 --> A2
    A1 --> A2 --> A3
    A3 --> E1
    E1 --> E2
    E1 --> E3
    E2 --> R1 --> R2 --> R3
    E3 --- R2
    R3 -->|approved| I1
    R3 -->|uncertain or conflicting| R4
    R4 -->|review outcome| R3
    I1 --> I2
    I1 --> I3
    I2 --> I4
    I3 --> I4
    I4 --> X1
    I4 --> X2
    I1 --> X3
    R4 --> X3
    I4 --> X4
```

## Component responsibilities

| Component | Responsibility | It must not do |
| --- | --- | --- |
| Scope and policy | Select the monitored basket, time window, source scope, price basis, and comparison policy | Pretend a bounded run is a complete market census |
| Acquisition | Retrieve source listings and capture source outcomes | Overwrite prior observations or hide blocked/empty results |
| Evidence store | Preserve raw evidence, normalized observations, timestamps, and provenance | Treat an extracted value as truth without its source context |
| Candidate generation | Reduce the semantic search space using reproducible signals | Declare two listings comparable by similarity alone |
| AI adjudication | Assess identity, pack composition, unit of sale, conflicts, and confidence | Write a final comparison without review-policy validation |
| Review policy | Apply deterministic thresholds and route uncertain cases | Convert missing evidence into approval |
| Comparison publisher | Publish only eligible, traceable comparisons | Mix invalid runs or unverified pairs into aggregates |
| Intelligence engine | Compute indexes, coverage, strategy deviations, and candidate prices | Invent margin, demand, elasticity, or funding constraints |
| Decision workspace | Make evidence, uncertainty, and suggested next steps visible | Hide the supporting records behind a persuasive summary |
| Copilot | Query published intelligence and explain bounded findings | Acquire data, mutate records, approve prices, or confirm comparisons |

## Two kinds of state

The system separates evidence state from decision state:

1. Evidence state records what was observed, when it was observed, where it came from, and how it was interpreted.
2. Decision state records what the comparison policy accepted, what needs review, and what a commercial user chose to do.

This separation makes it possible to re-run policy calculations without rewriting source evidence, and to inspect why a result changed.

## Control boundaries

The public design uses four explicit boundaries:

- **Acquisition boundary:** only approved sources and bounded scopes are eligible for a run.
- **Semantic boundary:** AI may propose a classification, but missing quantity, unit, or variant evidence remains uncertain.
- **Calculation boundary:** indexes and candidate prices come from versioned rules, not free-form model output.
- **Action boundary:** the copilot is read-only; approvals and consequential commercial actions require explicit human authority.

