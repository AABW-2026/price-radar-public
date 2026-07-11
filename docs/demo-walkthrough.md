# Demo walkthrough

The strongest demonstration is a single evidence thread: start with a market signal, inspect why it exists, and show exactly where a person decides what happens next.

## Suggested story

### 1. Start with the decision surface

Open the overview and show the small set of items that deserve attention. Begin with a policy signal or coverage warning rather than with the ingestion machinery.

### 2. Open one opportunity

Select an item classified as above, on, or below the active pricing policy. Explain that the classification comes from a declared benchmark, target position, tolerance band, and rounding rule.

### 3. Follow the evidence

Drill into the comparison and show:

- the anchor product identity;
- the market offer and unit of sale;
- the observed prices and timestamp;
- the source evidence;
- the comparison class and confidence;
- any conflicts or missing fields.

The key message is that the system can show why the result is eligible, not just display a number.

### 4. Show the agent activity trace

Reveal the pipeline stages that produced the result: scope, acquisition, normalization, candidate discovery, adjudication, validation, publication, and review routing. The trace makes autonomous work visible without exposing private model reasoning.

### 5. Ask a bounded question

Use the copilot to ask a question that requires more than one published record, such as which opportunities are most material and what evidence supports them. The answer should show the evidence IDs, caveats, and the tools or records consulted.

### 6. End at the human boundary

Open an uncertain case or a candidate price. Make clear that the system can recommend what to inspect next, but a person must resolve ambiguity and approve consequential action.

## Three messages to leave the audience with

1. **Comparability comes before aggregation.** A price index is only as trustworthy as the relationships behind it.
2. **AI is bounded by evidence and policy.** It accelerates semantic work and explanation; it does not invent facts or approve prices.
3. **Uncertainty is visible.** Low coverage, stale data, missing quantities, and review cases are first-class outputs.

