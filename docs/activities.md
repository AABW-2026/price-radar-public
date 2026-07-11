# Activities and data products

The pipeline is easier to reason about when each activity has a clear input, transformation, and output. The descriptions below are intentionally implementation-neutral.

## Activity 1 — Define scope and policy

**Purpose:** Decide what is being monitored and what “on strategy” means for this run.

**Consumes:** A versioned basket of anchor products, eligible sources, a time scope, a price basis, a benchmark rule, a target position, a tolerance band, and a rounding rule.

**Produces:** A scope record and a policy snapshot that can be attached to every downstream result.

**Boundary:** A scope is explicit. The system does not imply full-catalog coverage, a sales ranking, or a trend from one snapshot.

## Activity 2 — Acquire market observations

**Purpose:** Capture source listings and offer information for the selected scope.

**Consumes:** Source-specific requests or supplied source data.

**Produces:** Raw listing evidence, source outcomes, timestamps, availability signals, price fields, promotion text, and run health metrics.

**Boundary:** Observations are append-only. Empty results, blocking, extraction failures, and stale evidence remain visible as operational outcomes.

## Activity 3 — Normalize and qualify observations

**Purpose:** Make heterogeneous source data comparable enough for downstream reasoning.

**Consumes:** Raw listing evidence and source metadata.

**Produces:** Normalized brand, title, variant, strength, pack composition, unit of sale, list price, effective price, availability, promotion evidence, and provenance links.

**Boundary:** Normalization improves consistency but does not establish product identity. An extracted quantity is still evidence, not a confirmed comparison.

## Activity 4 — Generate targeted candidates

**Purpose:** Find a small, relevant set of competitor listings for each anchor product.

**Consumes:** One anchor listing or product, normalized attributes, and an approved source scope.

**Produces:** Candidate pairs with retrieval signals, source references, and discovery status.

**Boundary:** Candidate generation is a recall step. A candidate is not a match, approval, or index contribution.

## Activity 5 — Adjudicate comparability

**Purpose:** Resolve whether two listings describe the same sellable product and unit of sale.

**Consumes:** A candidate pair, cited source evidence, and the adjudication schema.

**Produces:** A structured proposal with comparability class, confidence, extracted identity attributes, conflicts, rationale, and evidence references.

**Boundary:** AI is used for semantic interpretation, not for inventing missing facts. Missing or conflicting evidence is an explicit outcome.

## Activity 6 — Validate and publish comparisons

**Purpose:** Turn proposals into eligible, reviewable comparisons.

**Consumes:** Adjudication proposals, deterministic quantity and price checks, the active review policy, and optional human decisions.

**Produces:** Published comparisons, review cases, rejection reasons, and an audit trail connecting the outcome to its evidence.

**Boundary:** Only comparisons that pass the active policy contribute to indexes or commercial signals. A human override remains distinguishable from an automated decision.

## Activity 7 — Compute pricing intelligence

**Purpose:** Translate validated comparisons into market and policy signals.

**Consumes:** Published comparisons, offer observations, coverage denominators, and the policy snapshot.

**Produces:** Pricing indexes, competitor contributions, coverage and missing-data reasons, strategy deviations, candidate prices, and business alerts.

**Boundary:** Candidate prices are hypothetical scenarios for review. They do not imply that margin, inventory, supplier funding, or demand constraints have passed.

## Activity 8 — Generate briefings and bounded answers

**Purpose:** Help a commercial user understand what changed and where attention is warranted.

**Consumes:** Published intelligence, selected evidence, the active workspace, and the user's question.

**Produces:** Ranked findings, evidence citations, caveats, suggested next steps, and a visible activity trace.

**Boundary:** The copilot can search and explain published records. It cannot start acquisition, change a comparison, approve a price, or write back to the evidence store.

## Activity 9 — Review and learn

**Purpose:** Resolve uncertainty and improve future runs without erasing history.

**Consumes:** Review cases, source evidence, reviewer decisions, and quality metrics.

**Produces:** Confirmed or rejected outcomes, reason codes, policy feedback, and measurable automation/coverage results.

**Boundary:** Review is a controlled decision point. It is not a license to silently rewrite the original observation or hide an inconvenient result.

## Data-product chain

```text
Scope + policy
    -> run and provenance records
    -> raw listing evidence
    -> normalized offer observations
    -> candidate pairs
    -> adjudication proposals
    -> validated comparisons
    -> indexes, coverage, policy evaluations
    -> briefings and review work
```

