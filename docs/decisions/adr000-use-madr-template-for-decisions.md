---
created: 2026-09-12
updated: 2026-11-29T10:30
status: accepted
author: "ejs"
supersedes: ""
superseded_by: ""
tags: [adr]
url:
  - "https://github.com/ejsdotsh/dotfiles/docs/decisions/adr000-use-madr-for-decisions.md"
---
# ADR000 - Use MADR Template For Decisions

## Context and Problem Statement

I want to record architectural decisions in a human- and machine-readable format that is consistent, comprehensible, and complete, yet text-based and minimal.

## Decision Drivers

* **Discoverability** — future readers (including future-me) must find a decision and understand *why* without archaeology.
* **Machine-readability** — the format should be parseable (frontmatter, structured sections) to support search, filtering, and automation.
* **Minimalism** — the overhead of recording a decision must not exceed the overhead of *not* recording it.
* **Solo context** — the format must not assume a team; no RACI ceremony, no sign-off loops.

## Considered Options

* [MADR 4.0.0](https://adr.github.io/madr/) template — detailed, versioned, community-maintained list of decisions at <https://adr.github.io/madr/decisions/>
* Michael Nygard's, [Documenting Architecture Decisions](https://cognitect.com/blog/2011/11/15/documenting-architecture-decisions) — the original ADR format
* Other ADR examples at <https://github.com/architecture-decision-record/architecture-decision-record>

## Decision Outcome

Chosen option: **MADR 4.0.0**, because it is simple, concise, and comprehensive; it provides a reusable catalogue of common decisions; and I had prior experience with it.

### Consequences

* Good: consistent structure across all decisions; frontmatter enables Bases dashboards and tag queries; MADR's decision catalogue offers ready-made scaffolding.
* Bad: the raw MADR template is team-oriented (RACI, multi-author) and required adaptation for solo use.

### Confirmation

* The adapted template exists in the vault at `TEMPLATES/MADR Template.md`.
* New decisions are created from that template and tagged `#adr`.
* The Bases dashboard `TEMPLATES/BASES/Decisions.base` lists all decisions by status and recency.

## Pros and Cons of the Options

### MADR 4.0.0

* Good: active community, versioned, large catalogue of reusable decisions.
* Good: Markdown-native, works directly in Obsidian.
* Bad: raw template assumes team context; requires solo adaptation.

### Nygard's original ADR

* Good: minimal, well-known, simple.
* Bad: no versioning, no frontmatter, no catalogue.

### Other ADR examples

* Good: variety of perspectives.
* Bad: fragmented; no single source of truth.

## More Information

The adapted solo template is the canonical source. It is paired with a Design Template for the ADR → Design workflow:

> **Decisions** (ADRs) record the *choices*.
> **Designs** (Design Docs) apply those choices.

If a design reveals a new decision is needed, create an ADR first, then reference it from the design doc.
