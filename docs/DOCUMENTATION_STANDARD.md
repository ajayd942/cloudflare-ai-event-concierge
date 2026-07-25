# Documentation and Review Standard

Status: Proposed for owner approval under [AJA-7](https://linear.app/ajayd94/issue/AJA-7/seed-34-produce-the-detailed-design-and-assurance-package)

Technical precision is not enough when the owner cannot tell why a rule exists,
what can fail, or what approval is being requested. Product, design,
implementation-facing, assurance, and operational documents therefore explain
material decisions in ordinary language where those decisions are specified,
while retaining the exact contract an implementer needs.

This is a writing standard, not a required `Owner Review Guide` section or a
template to repeat in every file. Authors must integrate context with the
relevant decision, risk, constraint, or procedure and remove generic summaries
that make the reader reconcile two versions of the same rule.

The owner is asked to approve this standard for future repository documents.
That approval does not approve application code, production configuration, or
any production action.

## Required writing pattern

For each material item, use the elements that make the item understandable and
reviewable:

1. **Problem and consequence:** explain in ordinary language why the item
   exists and what can go wrong if it is ignored, next to the relevant rule.
2. **Decision or procedure:** state the chosen behavior or ordered action before
   introducing implementation detail.
3. **Terms:** define unfamiliar terminology or acronyms on first use when they
   affect the decision.
4. **Concrete scenario:** include an example or failure scenario only when it
   materially improves comprehension.
5. **Trade-off and failure posture:** name what the choice costs, what it does
   not solve, and whether failure degrades, fails closed, rolls back, or needs a
   human decision.
6. **Approval boundary:** at the document or review-packet level, state what the
   reviewer is approving and what remains separately human-only.
7. **Technical contract and evidence:** retain precise schemas, algorithms,
   state transitions, limits, ownership, validation, and evidence needed to
   implement or verify the behavior.

Do not force every element into every paragraph. Self-explanatory content does
not need an example, and related decisions may share context where the
relationship is clear. A high-level summary may orient the reader, but it must
lead directly to the detailed contract and must not repeat a document-wide
boilerplate checklist.

## Applicability

This standard applies to:

- product requirements, user journeys, HLDs, LLDs, ADRs, and diagrams;
- API, data, retrieval, prompt, security, privacy, evaluation, and cost
  contracts;
- deployment, administration, troubleshooting, migration, and runbook
  procedures; and
- implementation-facing plans, task specifications, and interface or
  operational documentation changed alongside code.

Short inventories, indexes, and generated references may provide one concise
introduction for the collection rather than repeat context per row. Code
comments and self-evident mechanical changes do not need this pattern unless
they encode a material decision, risk, constraint, or operational step.

## Evidence language

- Distinguish a target, proposal, or planning assumption from a measured result.
- Give the evidence source, date, version, and validation status when making a
  review claim.
- Explain unfamiliar terms on first use and define acronyms that affect a
  decision.
- Do not use technical vocabulary to hide uncertainty. Surface missing owner
  inputs and stop conditions explicitly.
- Do not include secrets, private event data, raw conversations, identities, or
  unsupported production claims in examples.

## Author and reviewer checklist

- [ ] The owner can explain each material problem, decision, trade-off, and
      requested approval without first decoding the implementation detail.
- [ ] The implementer can find an exact contract and validation method.
- [ ] Explanations appear with the rules they clarify rather than in a repeated
      guide block.
- [ ] Examples are present where they materially improve comprehension and
      omitted where the rule is already self-explanatory.
- [ ] Material failure paths and human-only actions are explicit.
- [ ] Plain-language guidance and technical detail do not contradict.
- [ ] Claims distinguish proposed, validated, measured, and approved states.
- [ ] Examples are fictional or sanitized and contain no secret or private data.
- [ ] The PR review packet links each acceptance criterion and decision to this
      layered evidence.
