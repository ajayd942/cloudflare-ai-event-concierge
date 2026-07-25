# Documentation and Review Standard

Status: Proposed for owner approval under [AJA-7](https://linear.app/ajayd94/issue/AJA-7/seed-34-produce-the-detailed-design-and-assurance-package)

## Owner review guide

- **Problem:** A technically precise document can still be unsafe to approve if
  the owner cannot tell what problem a rule solves, what can fail, or what
  decision is being requested.
- **Decision:** Product, design, implementation-facing, assurance, and
  operational documents must layer ordinary-language review guidance over the
  exact technical contract. The two layers belong in the same artifact.
- **Example:** A publish design must not say only “use an idempotency journal.”
  It must also explain that a timed-out browser retry could otherwise publish
  twice, describe the duplicate-publication failure, and state what recovery
  behavior the owner is approving.
- **Trade-off:** This adds a little repetition and document length, but it lets
  the owner review intent and risk without weakening the detail implementers
  need.
- **Approval requested:** Approve this as the durable writing and review
  standard for this repository. Approval governs future documents; it does not
  approve application code or any production action.

## Required layered structure

Every material decision, risk, constraint, and operational procedure must make
the following understandable to the owner:

1. **Problem and consequence:** explain in ordinary language why the item
   exists and what can go wrong if it is ignored.
2. **Decision or procedure:** state the chosen behavior or ordered action before
   introducing implementation detail.
3. **Concrete scenario:** include an example or failure scenario whenever it
   makes the consequence clearer.
4. **Trade-off and failure posture:** name what the choice costs, what it does
   not solve, and whether failure degrades, fails closed, rolls back, or needs a
   human decision.
5. **Approval requested:** state exactly what the reviewer is approving and
   identify any action that remains separately human-only.
6. **Technical contract and evidence:** retain precise schemas, algorithms,
   state transitions, limits, ownership, validation, and evidence needed to
   implement or verify the behavior.

A document may group related items in one owner guide or decision table when
that remains accurate and easy to trace. A high-level summary must link or lead
directly to the detailed contract; it is not a substitute for it.

## Applicability

This standard applies to:

- product requirements, user journeys, HLDs, LLDs, ADRs, and diagrams;
- API, data, retrieval, prompt, security, privacy, evaluation, and cost
  contracts;
- deployment, administration, troubleshooting, migration, and runbook
  procedures; and
- implementation-facing plans, task specifications, and interface or
  operational documentation changed alongside code.

Short inventories, indexes, and generated references may provide one guide for
the collection rather than repeat it per row. Code comments and self-evident
mechanical changes do not need this full structure unless they encode a
material decision, risk, constraint, or operational step.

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

- [ ] The owner can explain the problem, decision, scenario, trade-off, and
      requested approval without first decoding the implementation detail.
- [ ] The implementer can find an exact contract and validation method.
- [ ] Material failure paths and human-only actions are explicit.
- [ ] Plain-language guidance and technical detail do not contradict.
- [ ] Claims distinguish proposed, validated, measured, and approved states.
- [ ] Examples are fictional or sanitized and contain no secret or private data.
- [ ] The PR review packet links each acceptance criterion and decision to this
      layered evidence.
