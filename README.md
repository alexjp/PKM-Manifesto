# Unified Graph Architecture (v26.3)

A documentation-only specification for a database-native Personal Knowledge Management (PKM) system. The architecture is governed by thermodynamic axioms, defined by a 5-axis physics matrix, and implemented as a typed graph on a block-database substrate (Logseq DB).

The repository is the canonical *constitution* of the graph: it defines the schema shape (morphology) and behavioral rules (physics) — not an application. There is no code, no build step, and no runtime. Operators instantiate the architecture in their own PKM substrate and agree to govern it in good faith.

> **Status:** Operational / Database-Native Model. The Honor System is the contract; the platform provides only partial mechanical enforcement.

---

## Canonical Documents

| File | Purpose |
| :--- | :------- |
| [`manifesto.md`](./manifesto.md) | Core architecture — the theory. Defines the 5-Axis Physics Matrix, the Seven Thermodynamic Axioms, the Typographical Triad, the Meta Sigil, the Four-Stroke Engine, the Agency Principle, and the Audit framework. |
| [`tag-definitions.md`](./tag-definitions.md) | Canonical implementation. Defines every Core Identity, Aspect, Physics Profile, and Property in the system — schema, physics, lifecycle, and differential boundaries. |
| [`logseq-db-platform.md`](./logseq-db-platform.md) | Platform-specific implementation notes for Logseq DB, including Class Definition configuration, the Meta-Tagging resolution to the `Extends` cascade problem, and platform-specific ADRs (0003–0021). |
| [`examples.md`](./examples.md) | Worked examples illustrating Core Identity usage, the Vendor/Account/Subscription trifurcation, the Vendor/Account Quadrifurcation with Deviation Properties, and the Null-Delta classification test. |

For agent operational guidelines, see [`AGENTS.md`](./AGENTS.md).

---

## The Primary Bifurcation

Every node in the graph is governed by two primary axes:

- **Epistemology** (Objective vs. Subjective) — the node's relationship to truth
- **Thermodynamics** (Mutable vs. Append-Only) — the rules of engagement

A secondary **Teleology** axis governs lifecycle (terminal decay, cyclic reset, ephemeral, defeasible, persistent). A tertiary **Modality** axis separates material reality (`actual`) from conceptual intent (`potential`). A **Topology** axis determines structural anchoring (page-native, block-native, journal-native, location-agnostic).

Together, these compose the **5-Axis Physics Matrix** that defines the *physics* of every Core Identity.

---

## The Meta Sigil and Functional Composition

The architecture rejects OOP-style physics inheritance in favor of **Functional Composition (FP)**:

- **Physics Profiles** (e.g., `.Meta/.physics.objective-actual-immutable`) are meta-tags under the `.Meta` namespace. They carry the 5-Axis Matrix as Tag Properties with restricted Property Choices. They are *never* applied to data nodes.
- **Core Identities** (e.g., `#Closure`, `#Diary`, `#Mutation`) are instantiated by **tagging** their class definition page with a Physics Profile. This binds physics to the class without cascading physics axes to descendant data nodes.
- The leading dot (`.`) is the **Meta Sigil** — it segregates schema-time infrastructure from semantic data in autocomplete and visually distinguishes Meta Namespaces from Core Identities.

The legacy pattern of using `Extends` to link a Core Identity to a Physics Profile is forbidden: it propagates editable physics fields onto every data node. See `logseq-db-platform.md` ADR-0014 for the full ruling.

---

## The Seven Thermodynamic Axioms

1. **Anti-Erasure Law** — Nodes cannot be deleted. Abandoned intent is forensically critical data. (Volatile Proxy Exception applies to ephemeral file pointers; Raw Substrate Exemption applies to untagged journal blocks.)
2. **Chimera Ban** — Subjective and objective physics must remain structurally isolated. Relational bridging across the boundary requires explicit property pointers.
3. **Mutation Tax** — Changes to `audited` nodes require a formal `#Mutation` log. (Clerical corrections per the Null-Delta Syntactic Exemption, ADR-0021, are exempt.)
4. **Decay Principle** — Action-oriented nodes degrade per their `Teleology::` value.
5. **Sunset Mandate (1/8/15)** — `terminal-decay` nodes decay at Deadline + 1 Day, Scheduled + 8 Days, or Creation + 15 Days. Expiration requires explicit `#Closure`.
6. **Append-Only Time** — The past is immutable. The Ledger is the aggregate of append-only nodes. Retcons are epistemological treason.
7. **Codex Lock** — Self-imposed laws cannot be altered without public repeal.

---

## The Typographical Triad

A strict casing system separates structural physics from shape schemas:

- **Title Case** — Core Identities and Properties (`#Closure`, `Outcome::`, `Status::`, `Deadline::`)
- **`.namespace/`** — Meta Tags (schema-time infrastructure, never applied to data nodes)
- **lowercase** — Aspects (`#primary`, `#financial`). Dual-capitalization is a syntax error.

Core Identity classes should be **nouns**; Aspect classes should be **adjectives or role descriptors**. The lexical separation prevents ambiguity between identity and context.

---

## The Honor System

The architecture operates on an honor system. The immutability constraints, mutation protocols, and thermodynamic laws are **self-imposed disciplines**. The underlying PKM platform cannot enforce them technically.

The operator remains solely responsible for respecting append-only integrity, logging mutations for audited domains, enforcing the Chimera Ban, and applying correct casing per the Typographical Triad.

> **The gap between prescribed behavior and actual behavior is the metric.** A silent violation is useless data; a documented violation is a signal — about operator discipline, or about the rules themselves being misaligned with reality. The architecture is a behavioral telemetry system that uses knowledge management as its substrate.

The Logseq DB platform provides partial mechanical enforcement (single-value property constraints, visual badge rendering, case-sensitive tags) — see `logseq-db-platform.md` §1 for the full inventory. The full audit and linter framework is codified in `manifesto.md` §XIII and ADR-0018.

---

## License

AGPL-3.0. See [`LICENSE`](./LICENSE).
