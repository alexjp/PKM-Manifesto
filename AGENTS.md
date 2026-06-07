# AGENTS.md - Agent Guidelines for This Repository (v26.3)

## Overview

This repository contains the **Unified Graph Architecture (v26.3)**. It is a documentation-only repository defining a highly structured, database-native Personal Knowledge Management (PKM) system governed by thermodynamic axioms.

This repository serves as the canonical "constitution" for the graph's morphology (schema shape) and physics (behavioral rules).

---

## Repository Contents

| File | Purpose |
| ---- | ------- |
| `manifesto.md` | Core architecture - the canonical system design (v26.3) |
| `tag-definitions.md` | Canonical tag reference — definitions, schema properties, and Physics Profile bindings |
| `logseq-db-platform.md` | Platform-specific implementation notes for Logseq DB |
| `examples.md` | Worked examples illustrating Core Identity usage, edge bifurcation patterns, and Property Namespace Bleed mitigation |

---

## The v26.3 Architecture

The v26.3 system is a pure **Computational Physics Engine** operating on a unified Node class. It is structured around the **Primary Bifurcation** (Epistemology + Thermodynamics), **Physics Profiles via FP Composition**, and the **Meta Sigil** convention.

### 1. The Primary Bifurcation
Every node in the graph is governed by two primary axes:
- **Epistemology** (Objective vs. Subjective) — defines the node's relationship to truth
- **Thermodynamics** (Mutable vs. Append-Only) — defines the rules of engagement

Modality (Actual vs. Potential) and Teleology (Decay) are secondary lifecycle axes.

### 2. Physics Profiles (FP Composition)
Physics are bound via Meta-Tagging, not OOP inheritance:
1. **Physics Profiles** (e.g., `.Meta/.physics.objective-actual-immutable`) are meta-tags carrying the 5-Axis Matrix as Tag Properties with restricted Property Choices.
2. **Core Identities** (e.g., `#Closure`, `#Diary`, `#Ledger`) are instantiated by meta-tagging their Tag Page with a Physics Profile.
3. **Data Nodes** tagged with the Core Identity inherit only the Core Identity's Tag Properties (schema). They are mechanically isolated from the physics Page Properties.

### 3. The Meta Sigil (`.`)
Schema-time artifacts (infrastructure tags never applied to data nodes) are prefixed with a dot (`.`). This segregates infrastructure from semantic data in autocomplete dropdowns.
- **Meta-Namespaces:** `.physics.*`, `.schema.*`, `.capability.*`
- **Coordinate Hyphenation:** Orthogonal axes use hyphens (e.g., `.physics.objective-actual`)

### 4. The 5-Axis Physics Matrix

| Axis | Values | Function |
| :--- | :----- | :------- |
| **Thermodynamics** | `append-only`, `immutable`, `repeal-only`, `audited`, `free-mutable` | Governs mutation permissions over time |
| **Epistemology** | `objective`, `subjective`, `syntactic` | Defines the node's relationship to truth |
| **Teleology** | `terminal-decay`, `cyclic-reset`, `ephemeral`, `defeasible`, `persistent` | Dictates the node's lifecycle and expiration |
| **Modality** | `actual`, `potential` | Separates material reality from conceptual intent |
| **Topology** | `page-native`, `block-native`, `journal-native`, `location-agnostic` | Determines structural anchoring behavior |

### 5. The 7 Thermodynamic Axioms
1. **Anti-Erasure Law** — Nodes cannot be deleted (with Volatile Proxy Exception)
2. **Chimera Ban** — Subjective and Objective physics must remain structurally isolated
3. **Mutation Tax** — Changes to audited nodes require formal Mutation logs (clerical corrections per ADR-0021 / §3a.X are exempt)
4. **Decay Principle** — Action-oriented nodes degrade per their Teleology value
5. **Sunset Mandate** — Terminal-decay nodes require explicit closure upon expiry
6. **Append-Only Time** — The past is immutable; the Ledger is the aggregate of append-only nodes
7. **Codex Lock** — Self-imposed laws cannot be altered without public repeal

---

## Operational Guidelines for AI Agents

### 1. Typographical Type-Safety Protocol
A strict casing system separates structural physics from shape schemas:
* **Title Case:** Core Identities and Properties (e.g., `#Closure`, `Outcome::`, `Status::`, `Deadline::`).
* **`.namespace/` Meta Tags:** Schema-time infrastructure tags (e.g., `.Meta/.physics.objective-actual-immutable`).
* **Strictly lowercase:** All aspects (e.g., `#primary`, `#financial`). Dual-capitalization is a syntax error.

### 2. Mandatory Meta-Tagging for Physics
To bind physics to a Core Identity, tag its class definition page with a Physics Profile:
* ✅ Tag `#Closure` page with `#.Meta/.physics.objective-actual-immutable`
* ❌ `Extends` a Physics Profile (cascades physics axes to data nodes)

### 3a. The Mutation Protocol (caloric tax)

Changes to `audited` nodes (e.g., `#Entity`) must be accompanied by a formal `#Mutation` log entry:
* Append a `#Mutation` block on the Journal substrate.
* Required: `Mutates::`, `Reason::`. Property delta fields (`Property::`, `Before::`, `After::`) are required when the mutation is a property value change; omit for non-clerical narrative changes (e.g., refining prose that alters emphasis, tone, or interpretation without touching schema properties).
* The verb property `Mutates::` follows the **Active Agency** family of the Agency Principle (see `manifesto.md` §VI "The Agency Principle (v26.3)" and ADR-0019). Do not create a passive-mirror property (e.g., `Mutated-By::`) on the target node.
* Nodes with `Thermodynamics:: append-only` are **strictly immutable** and cannot be edited.

### 3a.X. The Null-Delta Syntactic Exemption (v26.3)

Clerical corrections — edits that alter only spelling, punctuation, grammar, whitespace, link target URL formatting, or markdown visual formatting, touch no schema property, and preserve the original meaning — are **exempt from the Mutation Tax** and may be executed silently in-place. See `manifesto.md` §IX.X and ADR-0021 for the full definition, the operator classification test, the prevention-to-detection trade, and Audit 8 (Null-Delta Abuse Check) abuse detection.

### 3b. The Repeal Protocol

Repeal-only nodes (`#Codex`, `#Directive`, `#Lens`, `#Persona`, `#Domain`, `#Manifesto`) are invalidated via two distinct pathways:

* **Volitional repeal (operator choice):** Append a `#Decision` block with `Outcome:: repealed` and `Rationale::`, linked via `Decides::`. Use when priorities or intent change.
* **Epistemic invalidation (external discovery):** Append a `#Retraction` block with `Reason::` and `Evidence::`, linked via `Retracts::`. Use when new information proves the rule's factual premise false.

### 4. Modality Transition Protocol
Potential nodes do NOT "change state" to become Actual. They are foreclosed or realized via append-only ledger entries:
* **Realization:** Append a `#Execution` or `#Closure` entry targeting the node.
* **Foreclosure:** Append a `#Closure` entry with `Outcome:: cancelled` for abandoned intent, or `Outcome:: moot` for expired/irrelevant intent.

### 5. Operational Mandates & Lifecycles
* **The Bullet Rule (1/8/15):** Operations with `Teleology:: terminal-decay` decay at Deadline + 1 Day, Scheduled + 8 Days, or Creation + 15 Days.
* **Iteration Reset:** Routines (`Teleology:: cyclic-reset`) are decay-exempt; their deadline advances on iterative fulfillment.
* **The Append-Only Ledger:** Historical records are immutable. Errors are corrected via formal mutation entries, never edited out.

---

## Instructional Context for AI Agents

When assisting with this project, you must:
1. **Adhere to v26.3 Nomenclature:** Use Title Case Core Identities, `.namespace/` Meta Tags, and lowercase Aspects. Never use v24.4 constructs like `#aspect/*`, `#relation/*`, or the 9 Macro-Physics Boundaries.
2. **Prioritize Physics:** Map tasks to their exact physics profile and topological class.
3. **Strict Casing Discipline:** Never capitalize aspects. Ensure all custom properties use Title Case.
4. **Execution Validation:** Ensure all proposed actions conform to the formal Function Layer schemas defined in `manifesto.md`.

---

## Build and Test Commands

**Not applicable.** This repository contains only Markdown documentation. No executable code or build systems are present.

**Operate the machine.**
