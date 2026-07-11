# AI and trust boundaries

Price Radar uses AI where language and product semantics are difficult to model exhaustively. It keeps calculations, eligibility, and consequential actions under explicit rules and human control.

## Where AI helps

### 1. Product and offer adjudication

AI evaluates a bounded candidate pair and returns structured fields such as:

- proposed comparability class;
- confidence and uncertainty;
- normalized identity attributes;
- pack composition and unit-of-sale interpretation;
- conflicts or missing evidence;
- citations to the source evidence.

The output is a proposal. A deterministic review policy decides whether it is eligible for publication or should enter human review.

### 2. Evidence-bounded explanation

AI can turn published comparisons, indexes, policy evaluations, and review status into a concise briefing or answer. It should explain what the records support, state important evidence gaps, and suggest a next step without presenting a hypothetical price as an approved decision.

## What remains deterministic

- scope and basket membership;
- source/run health and invalidation;
- normalization contracts and unit checks;
- review thresholds and routing;
- index arithmetic and coverage denominators;
- pricing policy evaluation and rounding;
- evidence citation validation;
- write permissions and approval boundaries.

## What the copilot cannot do

The read-only copilot cannot:

- start a market acquisition run;
- access arbitrary sources or networks;
- create, confirm, or overwrite a comparison;
- alter a published observation or index;
- approve a candidate price;
- infer margin, elasticity, inventory, funding, or demand that was not supplied;
- cite records that are not present in the published evidence set.

## Uncertainty is a product outcome

The system treats uncertainty as useful information. Examples include:

- the pack quantity is missing;
- the title suggests a match but the variant conflicts;
- an offer is out of stock or stale;
- an acquisition run has low yield or extraction drift;
- promotion text is present but its mechanics are not known;
- a candidate price would require unavailable commercial constraints.

These cases are labeled and routed, not silently converted into confidence.

## Safe degradation

If AI is unavailable, deterministic parts of the pipeline can still report source health, preserve observations, calculate supported aggregates, and route unresolved pairs to review. A fallback answer must identify itself as a fallback and must follow the same evidence and citation rules.

## Human decision points

People remain responsible for:

1. approving the monitored scope and policy;
2. resolving material identity ambiguity;
3. deciding whether an opportunity warrants commercial action;
4. approving any price or operational change;
5. evaluating whether the evidence boundary is sufficient for the decision.

