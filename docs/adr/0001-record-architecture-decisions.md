# ADR-0001: Record architecture decisions

* **Status:** Accepted
* **Date:** 2026-07-21
* **Related issues:** None
* **Supersedes:** None
* **Superseded by:** None

## Context

Architectural decisions have long-term impacts on the design, implementation, and maintenance of this project. Without a consistent approach to documenting these decisions, the rationale behind important technical choices can be lost over time, making future maintenance and onboarding more difficult.

The project requires a lightweight, version-controlled mechanism for capturing significant architectural decisions alongside the source code.

Important considerations include:

* Providing a durable record of architectural intent.
* Ensuring decision history is easy to discover and review.
* Supporting collaboration through code review.
* Keeping documentation lightweight enough that it is maintained consistently.

## Decision drivers

* Maintain a permanent history of architectural decisions.
* Keep documentation simple and easy to author.
* Store documentation alongside source code under version control.
* Make decision rationale available to current and future contributors.
* Use an established and widely understood format.

## Considered options

### Option 1: Architecture Decision Records (ADRs)

Maintain one Architecture Decision Record per significant architectural decision in the repository.

**Advantages**

* Lightweight and easy to maintain.
* Version-controlled alongside the codebase.
* Captures both the decision and its rationale.
* Widely recognised within the software engineering community.
* Encourages thoughtful architectural discussions.

**Disadvantages**

* Requires discipline to keep ADRs up to date.
* Can become outdated if decisions change without creating superseding ADRs.

### Option 2: Wiki or external documentation

Record architectural decisions in an external documentation platform.

**Advantages**

* Easy to edit.
* Can include richer formatting and navigation.

**Disadvantages**

* Can become disconnected from the code.
* More difficult to review as part of code changes.
* Version history may not align with software changes.

### Option 3: No formal decision records

Rely on source code, pull requests, and commit history.

**Advantages**

* No additional documentation effort.

**Disadvantages**

* Decision rationale is difficult to reconstruct.
* Historical context is easily lost.
* Increases onboarding and maintenance effort.

## Decision

We will use **Architecture Decision Records (ADRs)** to document significant architectural decisions for this project.

Each ADR will be stored in the repository using the project's ADR template and committed alongside the code implementing the decision. ADRs will describe the context, decision drivers, considered options, selected decision, and resulting consequences.

This approach was selected because it provides a lightweight, durable, and version-controlled record of architectural reasoning while minimising documentation overhead.

Alternative approaches were rejected because they either separate documentation from the source code or fail to preserve the reasoning behind architectural choices.

## Consequences

### Positive

* Architectural rationale is preserved for future contributors.
* Decisions can be reviewed through the normal pull request process.
* Documentation evolves with the codebase.
* New team members can understand why technical decisions were made.
* Superseded decisions remain available for historical reference.

### Negative

* Contributors must spend additional time creating and maintaining ADRs.
* Poorly maintained ADRs may become outdated.

### Risks

* **Risk:** Contributors may bypass the ADR process for significant changes.

  * **Mitigation:** Require ADRs for major architectural decisions during code review.

* **Risk:** ADRs become stale over time.

  * **Mitigation:** Create superseding ADRs whenever architectural decisions change rather than editing historical records.

## Implementation notes

* Store ADRs in the project's `docs/adr/` (or equivalent) directory.
* Number ADRs sequentially.
* Do not modify accepted ADRs except for minor corrections.
* When a decision changes, create a new ADR and reference the previous decision using the **Supersedes** and **Superseded by** fields.
* Use the project's standard ADR template for all future records.

## Validation

This decision will be considered successful if:

* Significant architectural changes are accompanied by an ADR.
* ADRs are reviewed as part of the normal pull request process.
* Contributors can identify the rationale for major architectural decisions from the ADR repository.
* Historical architectural decisions remain traceable over the lifetime of the project.

## References

* Michael Nygard, *Documenting Architecture Decisions*
  https://cognitect.com/blog/2011/11/15/documenting-architecture-decisions.html
* Josh Rotenberg, *adrs*
  https://github.com/joshrotenberg/adrs
