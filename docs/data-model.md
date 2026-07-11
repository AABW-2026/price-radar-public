# Domain data model

The vocabulary below is deliberately precise. Separating source evidence, sellable identity, and commercial interpretation prevents a plausible-looking title or price from becoming an untraceable business fact.

## Core entities

| Entity | Public definition | Why it exists |
| --- | --- | --- |
| Basket | A versioned set of anchor products selected for monitoring | Makes scope and coverage measurable |
| Product | A real-world sellable identity defined by brand, family, variant, strength, and pack composition | Separates identity from any one source listing |
| Listing | A source-owned page or record that describes something offered for sale | Preserves source language and evidence |
| Offer | A storefront's purchasable proposition for one product and unit of sale | Separates commercial proposition from product identity |
| Offer observation | A time-stamped capture of an offer's price, availability, promotion evidence, and provenance | Preserves what was observed at a point in time |
| Collection cycle | A coordinated market check across one or more storefront runs | Establishes the comparison time boundary |
| Storefront run | One acquisition attempt against one storefront in a collection cycle | Makes partial failure and source health visible |
| Candidate pair | One anchor listing and one market listing proposed for evaluation | Keeps retrieval separate from confirmation |
| Adjudication | A structured interpretation of a candidate pair with confidence and cited evidence | Makes AI output inspectable |
| Comparison | An audited relationship classified as comparable, non-comparable, or needing review | Defines eligibility for intelligence |
| Pricing index | A versioned aggregate of comparable price relatives with coverage and contributions | Prevents unexplained headline numbers |
| Pricing policy | A versioned rule combining benchmark, target position, tolerance, price basis, and rounding | Keeps commercial logic explicit and reproducible |
| Strategy deviation | A policy-based classification of an anchor price relative to the allowed range | Turns comparison data into a decision signal |
| Commercial briefing | A ranked narrative whose claims link back to supporting records | Makes summaries evidence-bounded |
| Review case | A human work item for uncertainty, conflict, or material action | Gives ambiguity a visible destination |

## Why Listing, Product, and Offer are separate

The same product can appear under different titles, quantities, languages, or promotion mechanics. Conversely, one source listing can describe a bundle, a different pack composition, or a different unit of sale.

```mermaid
flowchart LR
    L[Source Listing] -->|describes| P[Product identity]
    P -->|sold as| O[Offer]
    O -->|observed at a time| OO[Offer Observation]
    L -->|provides evidence for| C[Comparison]
    O -->|contributes to| C
```

This separation lets the system say “the evidence is similar but the unit of sale is unresolved” instead of forcing a false yes/no match.

## Evidence lineage

Every published commercial result should be traceable through a chain like this:

```text
Briefing or policy signal
    -> pricing index or strategy evaluation
    -> published comparison
    -> offer observation
    -> source listing evidence
    -> collection cycle and storefront run
```

The lineage supports three practical questions:

1. What exactly was observed?
2. Which rules allowed it to contribute?
3. What should a reviewer inspect if the result looks surprising?

## Status vocabulary

- **Comparable:** evidence supports the declared product and unit-of-sale relationship.
- **Non-comparable:** evidence identifies a material difference.
- **Needs review:** evidence is incomplete or conflicting.
- **Invalid run:** acquisition or validation failed, so its data must not feed comparisons or aggregates.
- **Coverage:** the share of eligible basket products with a usable, valid comparison; the denominator and missing-data reasons must always be stated.
