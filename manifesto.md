# THE UNIFIED GRAPH ARCHITECTURE: CORE MANIFEST (v26.3)

## Purpose

This document defines the canonical system design for the Unified Graph Architecture — a **physics-composition architecture** governed by the Typographical Triad, Meta Sigil, Schema Registry Protocol (Class Definitions), Unified Aspect Doctrine, and Property-Choice-based signaling.

**Status:** Operational / Database-Native Model

---

## 0. The Honor System

**This architecture operates on an honor system.** The immutability constraints, mutation protocols, and thermodynamic laws defined herein are **self-imposed disciplines** for the operator. The underlying PKM platform will not and cannot enforce these rules technically.

The operator remains solely responsible for:

- Respecting the immutability of append-only and immutable nodes
- Logging mutations for audited domains
- Maintaining append-only integrity for ledger entries
- Enforcing the separation of physics as defined by Class Definition configuration and inheritance
- Applying correct casing per the Typographical Triad

**The system is a contract with yourself. Operate in good faith.**

**The Honor System as Feature, Not Bug:**

This architecture's actual value proposition is not "this system prevents you from breaking rules." It is "this system makes it visible when you break rules." The gap between prescribed behavior and actual behavior is the metric. A silent violation is useless data; a documented violation is a signal about operator behavior, discipline, or — critically — about the rules themselves being misaligned with reality.

This reframes the entire architecture: it is not a PKM system that happens to be self-enforcing. It is a behavioral telemetry system that happens to use knowledge management as its substrate. The ledger does not just record what you did — it records what you failed to do according to your own standards. That is genuinely powerful if you are willing to look.

---

### Document vs. Node (Resolving the #Manifesto Paradox)

The `manifesto.md` file is **documentation, not a governed node**. The graph is governed by `#Manifesto` tag pages (a Core Identity with `repeal-only` thermodynamics per `tag-definitions.md`). Multiple `#Manifesto` node versions can coexist in the graph (e.g., `[[Manifesto v26.2]]`, `[[Manifesto v26.3]]`), each subject to the standard repeal cycle (§IX, §XIV Function Retract/Govern Artifact).

The `manifesto.md` file represents the *latest ratified* `#Manifesto` node and is updated in-place when a new version is ratified. The file's version header (v26.3) tracks the latest node version, not the file's own history.

In-place updates to the `manifesto.md` file are **not** a violation of the Codex Lock (§VII.7) — the lock applies to `#Manifesto` *nodes*, not to their documentation rendering. The transition from v26.2 to v26.3 reflects the ratification of a new `#Manifesto` node and the archived status of the previous one. For prior versions, refer to the version-control history of this file.

---

## I. The Epistemology of the System

This architecture enforces strict ontological boundaries. It renders **Intent** (what is desired), **Capacity** (what exists), and **History** (what occurred) as mathematically distinct states. Blurring these states is the root of all system collapse.

Tags define identity. Physics Profiles define tag physics via functional composition (Meta-Tagging). Aspects encode supplementary context. The Ledger defines the truth. The system relies on FP composition and rigorous thermodynamic laws.

### The 5-Axis Physics Matrix

**The Primary Bifurcation:** The architecture's primary ontological split is governed by **Epistemology** (Truth relationship: Objective vs. Subjective) and **Thermodynamics** (Governance: Mutable vs. Append-Only). These axes define _what the data is_ and _the rules for handling it_. Teleology is a secondary lifecycle axis governing decay over time. Modality is a tertiary axis separating material reality from conceptual intent.

Every Core Tag possesses a deterministic physics profile defined by five single-value properties.

| Axis               | Values                                                                    | Function                                           |
| :----------------- | :------------------------------------------------------------------------ | :------------------------------------------------- |
| **Thermodynamics** | `append-only`, `immutable`, `repeal-only`, `audited`, `free-mutable`      | Governs mutation permissions over time.            |
| **Epistemology**   | `objective`, `subjective`, `syntactic`                                    | Defines the node's relationship to truth.          |
| **Teleology**      | `terminal-decay`, `cyclic-reset`, `ephemeral`, `defeasible`, `persistent` | Dictates the node's lifecycle and expiration.      |
| **Modality**       | `actual`, `potential`                                                     | Separates material reality from conceptual intent. |
| **Topology**       | `page-native`, `block-native`, `journal-native`, `location-agnostic`      | Determines structural anchoring behavior.          |

### The 4-Layer Ontological Stack

These are layers of concern, not mechanically separated tiers. The Machine and the Operator are structurally isolated from data nodes, but the Map (Core Tag) and the Territory (Aspects) co-locate on the same data node as orthogonal axes of identity and context.

The architecture strictly separates the domains of the system to prevent ontological pollution:

1. **The Machine** (`#.Meta`): Infrastructure, schema registries, physics profiles. Never touches data nodes.
2. **The Map** (`#Core`): Identity, thermodynamic laws, objective/subjective truth. (Title Case).
3. **The Territory** (`#aspect`): Context, relations, supplementary vectors. (lowercase).
4. **The Operator** (Native System Tags): Platform-native features (e.g., `#Comment`, `#Task`) used for personal workflow, routing, and ephemeral state.

---

## II. The Typographical Triad & Meta Sigil

The system utilizes a typographical convention to signal ontological function, implemented mechanically via Class Definitions. While the platform permits flexible casing, the operator adheres to this discipline for cognitive parsing.

| Tier              | Casing Convention | Mechanical Implementation | Role                                                                                                          |
| :---------------- | :---------------- | :------------------------ | :------------------------------------------------------------------------------------------------------------ |
| **Core Identity** | Title Case        | Class extending `Type`    | Primary ontological identity. Represents what a node _is_.                                                    |
| **Meta Tags**     | `.namespace/`     | Class extending `.Meta`   | Schema-time artifacts prefixed with a dot (`.`). Segregate infrastructure from semantic data in autocomplete. |
| **Aspects**       | lowercase         | Class extending `Aspect`  | Supplementary orthogonal context. Carry strictly scalar payloads. (`:node` linking properties forbidden).                       |

> **Platform Note:** The parent classes `Type`, `.Meta`, and `Aspect` are platform-specific class hierarchy anchors. See `logseq-db-platform.md` §2 for platform-specific class configuration.

### The Meta Sigil (`.`)

Schema-time artifacts (infrastructure tags never applied to data nodes) are prefixed with a dot (`.`). This serves as a universal Meta Sigil, segregating infrastructure from semantic data in autocomplete dropdowns.

- **Meta-Namespaces:** Operators may use dot-separated prefixes to categorize schema tags (e.g., `.schema.*`, `.relation.*`, `.capability.*`).
- **Coordinate Hyphenation:** When a meta-tag represents the intersection of orthogonal axes (a matrix coordinate), a hyphen MUST be used to prevent false hierarchical implications (e.g., `.physics.objective-actual`, NOT `.physics.objective.actual`).

### Key Rules

- **Lexical Discipline is Operational:** Platform keys are immutable legacy artifacts. Identity is determined solely by the **Node Title**. Operators must maintain Title Case for Core Identity titles and lowercase for Aspect titles to preserve visual hierarchy.
- **Functional Cores:** Lowercase titles that extend `Aspect` but serve as primary identity markers are permitted as "Functional Cores." These are mechanical exceptions to the Title Case rule but retain Core Identity semantics.
- **Class Inheritance Replaces Flat Tags:** The `Extends` property is the canonical mechanism for schema propagation. Physics is bound via Meta-Tagging (§III, `logseq-db-platform.md` ADR-0014). Deep inheritance chains are permitted and encouraged.
- **Single Leaf Tag:** Data nodes receive exactly one Class tag. Aspects remain optional modifiers.

### Lexical Separation Guardrail

Core Identity and Aspect classes must have **distinct lexical forms** to prevent ambiguity. As a rule of thumb:

- Core Identity classes should be **nouns** or **short phrases** (e.g., `Closure`, `Person`, `Operation`)
- Aspect classes should be **adjectives**, **participles**, or **role descriptors** (e.g., `primary`, `financial`)

### Visual Effect

- **Title Case** Core Identity names stand out as primary identity markers.
- **`.namespace/*`** Meta Tags are never seen on data nodes — they live in the class hierarchy behind Core Identities.
- **lowercase** Aspects visually recede on data nodes, correctly signaling supplementary context.

---

## II.1. Flat Classification Namespaces

Namespaces are permitted **EXCLUSIVELY** for ontological classification of Tag Pages (e.g., `#.physics/*`, `#.schema/*`). They serve no other function.

> **Honor System Note:** The inheritance depth constraint below is **operational guidance**, not mechanical enforcement. Per §0, the platform does not enforce this limit. Compliance is operator discipline.

### Constraints

1. **Maximum inheritance depth: 2 levels measured from within the `.codex` namespace.** Depth is measured by the class `Extends` chain (logical inheritance), not by lexical slash-counting of namespace segments. Namespaces deeper than two levels are prohibited, except within `.codex` where inheritance chains may exceed 2 levels.
2. **Namespace roots carry zero properties and zero physics.** The root tag defines no schema, no Tag Properties, and no physics values.
3. **Data nodes are ALWAYS tagged with leaf names only.** A data node never receives a namespaced tag. The leaf name must be a valid Core Tag (Title Case) or Aspect (lowercase) per the Typographical Triad.
4. **No dual-tagging automation.** This exception does not authorize dual-tagging patterns. Data nodes receive exactly one Core Tag — the leaf.

This exception is narrow. Any use of namespaces outside these constraints violates the physics-composition architecture of v26.3.

---

## III. Schema Registry Protocol (Class Definitions)

Physics state and schema vocabulary are properties of **Class Definitions**, not page-level meta-tag instances.

### Class Definition as Registry

- **Physics Binding:** Physics values (`Thermodynamics`, `Teleology`, etc.) are configured directly in the Class Definition or inherited via class inheritance.
- **Schema Vocabulary:** Tag Properties are defined in the Class Definition. Data nodes inherit these properties automatically when tagged with the class.

### Inheritance Mechanics

- `Extends` cascades **both** Tag Properties (schema) AND Page Properties (physics values).
- Physics values set on a parent class serve as defaults; child classes may override them.
- Data nodes inherit the resolved physics profile from their Class definition chain. They do not carry physics declarations themselves.

> **Platform Detail:** The inheritance cascade behavior varies by platform. See `logseq-db-platform.md` §4 for the platform-specific cascade problem and Meta-Tagging resolution.

### Schema Tag Properties

Core Tags configure **schema Tag Properties** that define the property vocabulary available on any node tagged with that Core Tag. See `tag-definitions.md` for the complete schema properties of each Core Identity.

### Physics Profiles (Functional Composition)

Physics are not inherited via OOP `Extends` chains, which risk polluting data nodes with physics declarations. Instead, physics are bound via **Functional Composition (Meta-Tagging)**.

**Physics Profiles** (e.g., `#.Meta/.physics.objective-actual-immutable`) are meta-tags that carry the 5-Axis Matrix as **Tag Properties** with restricted Property Choices. Each profile hard-sets `Modality::` and `Epistemology::`, configures `Thermodynamics::` and `Teleology::` with restricted choices based on the physics bucket, and leaves `Topology::` fully open. Profiles are _never_ applied to data nodes.

The 10 canonical Physics Profiles:

| Physics Profile                           | Modality::  | Epistemology:: | Thermodynamics:: (restricted)         | Teleology:: (restricted) | Topology:: |
| :---------------------------------------- | :---------- | :------------- | :------------------------------------ | :----------------------- | :--------- |
| `.physics.objective-actual-immutable`     | `actual`    | `objective`    | `append-only`, `immutable`, `repeal-only`           | `persistent`             | all values |
| `.physics.objective-actual-mutable`       | `actual`    | `objective`    | all values (including `audited`)                    | all values               | all values |
| `.physics.objective-potential-immutable`  | `potential` | `objective`    | `append-only`, `immutable`, `repeal-only`           | `persistent`             | all values |
| `.physics.objective-potential-mutable`    | `potential` | `objective`    | all values (including `audited`)                    | all values               | all values |
| `.physics.subjective-actual-immutable`    | `actual`    | `subjective`   | `append-only`, `immutable`, `repeal-only`           | `persistent`             | all values |
| `.physics.subjective-actual-mutable`      | `actual`    | `subjective`   | all values (including `audited`)                    | all values               | all values |
| `.physics.subjective-potential-immutable` | `potential` | `subjective`   | `append-only`, `immutable`, `repeal-only`           | `persistent`             | all values |
| `.physics.subjective-potential-mutable`   | `potential` | `subjective`   | all values (including `audited`)                    | all values               | all values |
| `.physics.syntactic-actual-immutable`     | `actual`    | `syntactic`    | `append-only`, `immutable`, `repeal-only`           | `persistent`             | all values |
| `.physics.syntactic-actual-mutable`       | `actual`    | `syntactic`    | all values (including `audited`)                    | all values               | all values |

**Bucket Semantics (v26.3):** The "immutable" bucket now strictly holds low-entropy thermodynamics where in-place content cannot change (`append-only`, `immutable`, `repeal-only`). The `audited` Thermodynamics — which allows logged in-place edits — belongs in the "mutable" bucket. This corrects a v26.2 misplacement where `audited` was erroneously included in the immutable bucket's restricted set.

**Guardrail:** Physics Profiles carry zero schema Tag Properties. They exist solely to constrain the 5-Axis Matrix. Core Identity classes configure their schema properties independently.

#### Cascade Divergence: Meta-Tagging over Extends

The platform's inheritance mechanism propagates **all** properties — both Tag Properties and Page Properties — to descendant data nodes. If a Core Identity were to extend a Physics Profile via `Extends`, the physics axes would pollute every data node with editable fields.

**Resolution (FP Composition):** Core Identity pages are **tagged** with the Physics Profile (Meta-Tagging), not extended via `Extends`. Tagging the Core Identity page makes it an instance of the Profile, inheriting its Tag Properties as **Page Properties** on the class definition page. These Page Properties define physics for the class without cascading to data nodes.

Data nodes receive exactly one Core Tag (§II). Physics Profile tags appear **only** on the Core Identity's class definition page — never on data nodes. See `logseq-db-platform.md` ADR-0014 for the full schema ruling.

### Execution Property Configuration

The Execution class uses two complementary properties to record physical effort, splitting "what happened" into structured state and optional narrative. See `tag-definitions.md` for the complete Execution property configuration.

### Physics Lives in Class Definitions

- Data nodes are categorized by identity
- Physics is resolved from the Class Definition chain
- Data nodes inherit physics but do not carry physics declarations themselves

### Page Properties vs. Child Blocks (Conceptual Clarification)

A Page-native data node has two distinct structural regions:

- **Page Properties** — The governed schema, rendered at the top of the page as a property block. These are the metadata layer (`Deadline::`, `Status::`, `Delivers::`, `Anchors::`, etc.). Their accessibility, audit, and decay are governed by the host Page's Core Tag physics via the Schema Registry Protocol.
- **Child Blocks** — The narrative body of the page, structured as a tree of indented blocks. In a block-graph database, page prose is *not* a special "page body" — it is simply a hierarchy of child blocks subject to the Bicameral Scope Law (§VII.2). Untagged child blocks inherit the host Page's Core Tag physics by default.

This separation clarifies that page prose is not exempt from thermodynamic governance simply by virtue of being "on the page." Operators can edit narrative freely *only* if the host Page's Core Tag is `free-mutable` (Null Physics excluded). For `audited` host pages, narrative edits inherit `audited` thermodynamics and are subject to the Mutation Tax — dischargeable per §IX Audit Discharge Mechanisms.

### The Lexical Separation of State (`Validity::` vs. `Status::`)

To prevent semantic bleed between the Kinetic Layer (execution progress) and the Epistemic Layer (truth validity), the architecture enforces strict lexical separation for state tracking:

1. **Kinetic Nodes** (`#Action`, `#Operation`, `#Routine`, `#Project`, `#Goal`, `#Inquiry`): Use `Status::` (Choices: see `tag-definitions.md` §Status for the canonical enumeration: `backlog`, `doing`, `done`, `cancelled`, `active`, `closed`, `blocked`, `dead`).
2. **Epistemic Nodes** (`#Heuristic`, `#Hypothesis`, `#Theory`): Use `Validity::` (Choices: `accepted`, `contested`, `deprecated`, `ratified`).
3. **Default Validity:** If a `defeasible` node (e.g., `#Hypothesis`, `#Heuristic`, `#Theory`) lacks a `Validity::` property, it is implicitly treated as `accepted`. Operators may rely on this default at Inception; the property is required for explicit lifecycle tracking.

**Guardrail:** A query for stalled work (`Status:: doing`) must never accidentally surface a contested heuristic.

---

## IV. Physics Properties & Visual Signaling

### The 5 Single-Value Physics Properties

All five physics axes are configured as single-value properties. This prevents conflicting values on the same axis.

| Property           | Type         | Function                                          |
| :----------------- | :----------- | :------------------------------------------------ |
| `Thermodynamics::` | Single-value | Governs mutation permissions over time            |
| `Epistemology::`   | Single-value | Defines the node's relationship to truth          |
| `Teleology::`      | Single-value | Dictates the node's lifecycle pattern             |
| `Modality::`       | Single-value | Separates material reality from conceptual intent |
| `Topology::`       | Single-value | Determines structural anchoring behavior          |

### Canonical Property Values

| Property           | Values                                                                    |
| :----------------- | :------------------------------------------------------------------------ |
| `Thermodynamics::` | `append-only`, `immutable`, `repeal-only`, `audited`, `free-mutable`      |
| `Epistemology::`   | `objective`, `subjective`, `syntactic`                                    |
| `Teleology::`      | `terminal-decay`, `cyclic-reset`, `ephemeral`, `defeasible`, `persistent` |
| `Modality::`       | `actual`, `potential`                                                     |
| `Topology::`       | `page-native`, `block-native`, `journal-native`, `location-agnostic`      |

### Entropy Ratchet Protocol

Order values from **lowest to highest entropy** within each axis. This creates a cognitive ratchet — a downward transition (e.g., `immutable` → `free-mutable`) requires deliberate retagging.

#### Epistemology

| Low Entropy  | →           | →            | High Entropy |
| :----------- | :---------- | :----------- | :----------- |
| `objective`  | `syntactic` | `subjective` |              |

#### Thermodynamics

| Low Entropy   | →           | →                       | →            | High Entropy   |
| :------------ | :---------- | :---------------------- | :----------- | :------------- |
| `append-only` | `immutable` | `repeal-only`/`audited` | `free-mutable` |              |

#### Teleology

| Low Entropy      | →              | →           | →            | →           | High Entropy |
| :--------------- | :------------- | :---------- | :----------- | :---------- | :----------- |
| `terminal-decay` | `cyclic-reset` | `ephemeral` | `defeasible` | `persistent` |             |

#### Modality

| Low Entropy | →        | High Entropy |
| :---------- | :------- | :----------- |
| `potential` | `actual` |              |

#### Topology

| Low Entropy   | →            | →               | High Entropy        |
| :------------ | :----------- | :-------------- | :------------------ |
| `page-native` | `block-native` | `journal-native` | `location-agnostic` |

---

## V. Class Configuration Protocol

### Core Identity Class Setup

1. **Create Class Definition.** Set name (Title Case) and `Extends` to appropriate parent class. See `logseq-db-platform.md` §5 for platform-specific parent class options.
2. **Configure schema vocabulary.** Define Tag Properties for the node's vocabulary (e.g., `Outcome::`, `Status::`).
3. **Bind physics via Meta-Tagging.** Open the Core Identity's tag page and tag it with the appropriate Physics Profile. This instantiates the Profile's Tag Properties as Page Properties on the Core Identity page. See `logseq-db-platform.md` §4 for the procedure.
4. **Select physics values.** Choose the appropriate `Thermodynamics::`, `Teleology::`, and `Topology::` values from the Profile's restricted Property Choices (e.g., `Thermodynamics:: append-only`, `Teleology:: terminal-decay`). These remain Page Properties and do not cascade to data nodes.
5. **Verify separation.** Data nodes tagged with the Core Identity inherit only the schema vocabulary (Tag Properties). Physics axes remain on the class definition page.

### Physics Profile Setup

1. Create Class under `.Meta` namespace (e.g., `.physics.objective-actual-immutable`)
2. Set `Extends` to `.Meta`
3. Configure physics axes as Tag Properties with restricted Property Choices:
   - Hard-set `Modality::` and `Epistemology::`
   - Restrict `Thermodynamics::` and `Teleology::` per the profile bucket
   - Leave `Topology::` with all values
4. Zero schema Tag Properties — profiles carry only physics constraints, no schema

See `tag-definitions.md` for the canonical Physics Profiles and §III.Physics Profiles for the full profile matrix.

### Aspect Class Setup

1. Create Class with lowercase title
2. Set `Extends` to `Aspect`
3. Configure Tag Properties for supplementary fields
4. Do NOT set physics values — aspects augment context, not thermodynamics

---

## VI. Unified Aspect Doctrine

### Aspects Carry Strictly Scalar Properties

Aspects carry strictly scalar properties — text, number, date, checkbox values (e.g., `Amount::`, `Currency::`). `:node` linking properties are **forbidden** on Aspects. Any relation requiring scalar state must be reified as a Junction Node (Core Identity).

Aspects are applied to **data nodes** as optional modifiers alongside a Core Tag. They are reserved for multi-property context augmentation and do not define tag physics.

### Semantic Verb Properties

Unique verb property names (e.g., `Closes::`, `Mutates::`) remain **mandatory** on linking properties. This prevents bidirectional UI bleed when multiple properties are applied to a single node. The `Target::` universal property is not used for node-to-node edge linking.

### The Agency Principle (Verb Tense Discipline) (v26.3)

The grammatical tense of a `:node` linking property is determined by the **ontological agency of the source node** — not by `Teleology::`, not by the link's direction, and not by the target. This codifies a Strong Agency Bias: when in doubt, place the verb in the active present on the node that does the action. Rely on the platform's native Linked References engine to render the inverse view on the target.

#### Causal Evidence

`Teleology::` cannot be the tense determinant, because past-participle and active-present properties coexist across all `Teleology::` values:

| Source                  | `Teleology::`     | Property            | Tense              |
| :---------------------- | :---------------- | :------------------ | :----------------- |
| `#Action`               | `terminal-decay`  | `Advances::`        | Active Present     |
| `#Closure`              | `persistent`      | `Closes::`          | Active Present     |
| `#Claim`                | `defeasible`      | `Extracted-From::`  | Past Participle    |

`#Action` is non-persistent yet uses the active present. `#Claim` is non-persistent yet uses the past participle. The actual determinant is whether the source node *exerts force, executes work, or governs state* — i.e., its ontological agency.

#### The Three Tense Families

| Family                       | Source Agency Test                                                                                       | Tense Form                        | Source Node Examples                                  | Property Examples                                                                                     |
| :--------------------------- | :------------------------------------------------------------------------------------------------------- | :-------------------------------- | :---------------------------------------------------- | :---------------------------------------------------------------------------------------------------- |
| **Active Agency**            | Source exerts force, executes work, or governs state                                                     | Active present, 3rd-person singular | `#Action`, `#Operation`, `#Execution`, `#Closure`, `#Decision`, `#Mutation`, `#Retraction`, `#Assessment`, `#Synthesis`, `#Project`, `#Goal`, `#Organization`, `#Person` | `Advances::`, `Closes::`, `Mutates::`, `Decides::`, `Retracts::`, `Evaluates::`, `Executes::`, `Anchors::`, `Delivers::`, `Produces::`, `Authors::` |
| **Zero-Agency Provenance**   | Source is a passive epistemic artifact with no capacity to act — it exists solely to point to its origin | Past participle / passive voice   | `#Claim`, `#Axiom`, `#Heuristic`                      | `Extracted-From::`, `Derived-From::`                                                                  |
| **Prepositional / Stateless** | Neither node is actively "doing" work; structural, geographic, or affiliative state                     | Prepositional / stative passive   | `#Facility`, `#Person`, `#Book`, `#Artifact`           | `Located-in::`, `Belongs-to::`, `Member-of::`, `Hosted-at::`, `Hosted-by::`, `Attaches::`, `Assisted-by::`, `Accompanied-by::`, `Participated By::` |

#### The Rule of Thumb

When defining a `:node` linking property, look at the node you are currently typing on:

- Is it *doing* the action? → **Active Present** (`Closes::`, `Advances::`, `Produces::`).
- Is it merely *pointing to its creator or origin* because it has no agency? → **Past Participle** (`Extracted-From::`, `Derived-From::`).
- Is neither node actively transforming the other? → **Prepositional** (`Located-in::`, `Belongs-to::`).

#### The Strong Agency Bias (Strict Architectural Rule)

A passive past-participle property may **not** be created on the target node as a mirror of an active property on the source. For example, when `#Organization` `Produces::` `#Music`, the architecture **forbids** the creation of a `Produced-By::` property on the `#Music` node. The inverse view is rendered exclusively through Logseq DB's native Advanced Query (Datalog) or Table View grouping, which walks the inverse edge of the active property.

This rule is strict — not advisory. Bidirectional mirrors cause asymmetric data decay (one edge is updated, the other is not) and violate ADR-0003 (Bidirectional Backlink Bleed Mitigation). If a dashboard or table view must show the inverse perspective, build the query to walk the active edge from the target side; do not solve the problem by adding a passive property.

#### Non-Examples (Guardrail)

- Do not invent active-voice properties for zero-agency nodes (e.g., `Extracting::`, `Deriving::`).
- Do not create passive-mirror properties for active properties (e.g., `Produced-By::` to complement `Produces::`; `Closed-By::` to complement `Closes::`).
- Do not rephrase prepositional properties as verbs (e.g., do not invent `Hosts::` to replace `Hosted-at::`; the prepositional form correctly signals that the relation is structural, not active).

**Cross-reference:** `tag-definitions.md` §5 (Optional Inline Modifiers) and §9 (Linking Properties); `logseq-db-platform.md` §9 and ADR-0003; ADR-0019 (in this document).

#### Deviation Properties and Implicit Default Custody

In a Personal Knowledge Management (PKM) architecture, the **Operator** — the `#Person` node representing the graph owner — is the **implicit default custodian** of all unassigned stateful edges. The PKM substrate is single-tenant; the graph exists for one human. Properties must carry meaningful epistemic weight, and forcing the operator to type `Held-by:: [[Me]]` on every personal `#Account` dilutes the signal-to-noise ratio with zero forensic gain.

To honor this, the architecture classifies certain properties as **Deviation Properties**: they are only instantiated when custody or usage deviates from the implicit default. The two canonical Deviation Properties are:

| Property         | Deviation Axis         | Omit When                                                                                       |
| :--------------- | :--------------------- | :---------------------------------------------------------------------------------------------- |
| `Held-by::`      | Custody (legal/billing ownership) | The Operator holds the credentials (the default)                                          |
| `Assigned-to::`  | Usage (seat occupancy)            | The Operator is the one using the account (the default)                                  |

Both are registered on `#Account` (see `tag-definitions.md` §1) and registered as Optional Inline Modifiers in §5.

**The Canonical Scenarios:**

| Scenario                                | `Held-by::`         | `Assigned-to::`            | Resolution                                                                  |
| :-------------------------------------- | :------------------ | :------------------------- | :-------------------------------------------------------------------------- |
| **A. Personal default** (e.g., Netflix) | _omitted_           | _omitted_                  | Implicit Operator custody and seat occupancy                                |
| **B. Corporate deviation** (e.g., Jira) | `[[Employer Inc.]]` | `[[Me]]`                   | The Org holds the tenant; Operator occupies the seat                        |
| **C. Family usage** (e.g., Spotify)     | `[[Spouse]]`        | `[[Me]]`                   | Spouse holds billing; Operator is one of several assigned seats             |
| **D. Delegated agent** (e.g., API key)  | `[[Me]]`            | `[[AI Agent]]` or `[[Virtual Assistant]]` | Operator holds the legal boundary; non-operator entity operates the seat |

**Caloric Rationale (Stroke 3: Execution):** Per the Mutation Tax and the broader thermodynamic governance of the system, operator calories should not be wasted on redundant state declarations. Deviation Properties surface *only* the signal of who deviates from the default; absence of the property IS the data that says "the Operator is the holder."

**Query-Layer Fallback Rule:** When building dashboards or Table Views to audit accounts (e.g., "Total Monthly Spend by Custodian"), Datalog/Query logic MUST account for the implicit default. Instead of querying strictly for `Held-by:: [[Me]]`, queries must use a logical fallback:

> _If `Held-by::` is empty, treat the value as `[[Me]]` for the purpose of aggregation._

Logseq DB handles null/empty properties natively. An omitted `Held-by::` property does not break the schema; it leaves the edge unassigned, which the query layer interprets as "Operator-held." See ADR-0020 for the architectural rationale.

**Guardrail — Do Not Create Active Mirrors:** The Deviation Property pattern does NOT authorize passive-mirror properties on the inverse target. There is no `Account-Held::` mirror of `Held-by::` on the `#Person` node. The inverse view is rendered exclusively through Logseq DB's native Linked References or Advanced Query (Datalog) traversal per the Strong Agency Bias (§VI, ADR-0003, ADR-0019).

**Cross-reference:** `tag-definitions.md` §1 (`#Account`) and §5 (`Held-by::`, `Assigned-to::`, `Hosted-by::` tightening); ADR-0020 (in this document).

### Scalar Properties and Naming

- **Scalar Properties (Nouns Permitted):** Aspects may carry scalar properties (Text, Number, Date, Checkbox) using noun-based names (e.g., `Cost::`, `Size::`, `Duration::`). These do not generate bidirectional graph edges and pose no lexical threat.
- **Aspect Class Names:** The Aspect tag itself must remain an adjective, participle, or role descriptor (e.g., `#financial`, `#primary`), never a primary noun.

### Standard Linking Properties (Stateless vs. Stateful Bifurcation)

Stateless relations (e.g. `Located-in::`, `Belongs-to::`, `Member-of::`, `Assisted-by::`) carry no metadata beyond the link itself. **Aspect-wrapping for stateless relations is formally abolished.** Operators and systems must configure stateless relations as direct `:node` properties on the respective Core Identity classes, entirely eliminating the use of auxiliary Aspect tags.

For stateful relations (where the link carries its own scalar metadata), the edge must be reified as a first-class junction node (Core Identity) per §VI.Property Namespace Bleed and ADR-0017.

For unregistered ad-hoc actions, no linking property is needed — the Execution stands as a terminal leaf in the time stream with `Efficacy::` recording the physical result directly.

### Aspect-Wrapped Relations — Abolished

> **ADR-0013 (Invalidated/Abolished):** The pattern of using Aspect classes or Aspect tags to wrap, represent, or inject relational properties is completely abolished. All relations are modeled as either direct properties (stateless) or junction nodes (stateful).

**Historical Pattern (Do Not Use):**

1. Create an Aspect class (lowercase) carrying the linking property
2. Apply the Aspect tag to a data node to represent the relation link
3. Have the Core Identity class inherit the relation via aspect properties

**Current Convention:** All stateless relations are defined directly as Tag Properties on the Core Identity class. No Aspect wrapper is created, configured, or applied.

> **Purpose Clarification:** Aspect-wrapping was originally designed for grammatical discipline. Because type safety and DRY schemas are handled globally at the property registry level, aspect-wrapping for stateless relationships introduced redundant structural complexity and high operational friction without adding database-level security.

### Property Namespace Bleed (Stateful Aspect Risk)

> **Operational Warning:** When a node carries multiple stateful Aspect edges (e.g., `#insurance` and `#warranty`) that share generic scalar keys (e.g., `Premium::`, `Expiration::`), the platform may merge them into a single array on the host node, destroying the edge-to-state mapping.

**Mitigation:** Stateful edges that require independent scalar state must be reified as **junction nodes** (Core Identities) rather than stacked Aspects on a single host. See `logseq-db-platform.md` ADR-0017 for the canonical edge bifurcation pattern.

> This risk is now **structurally prevented** by the Aspect `:node` ban — Aspects cannot carry linking properties, so stacked scalar Aspects on the same host cannot produce namespace collisions. The mitigation above exists as a fallback for any legacy or exceptional cases.

A worked illustration of this bifurcation is provided in `examples.md`.

---

### Association Namespace Archived

Multi-node state junctions remain archived pending platform property-scoped bidirectionality. Existing nodes are preserved for forensic integrity. Do not create new instances.

---

## VII. The Seven Axioms of Thermodynamic Governance

These are the non-negotiable laws of physics within the graph. To violate them is to corrupt the forensic integrity of the record.

### 1. The Anti-Erasure Law

A node, once instantiated and engaged in chronological time, cannot be deleted. Erasure destroys the negative space of the graph. Abandoned intent is mathematically critical data. Abandoned projects are as forensically important as completed ones. **You may not hide your failures.**

**The Volatile Proxy Exception (External Storage):**
The Anti-Erasure Law protects the _chronological time stream_ and _conceptual ledger_. It does not protect volatile pointers to external physical storage. A node classified as `Teleology:: ephemeral` that serves strictly as a proxy for an external, unmanaged file (e.g., `#File` pointing to a local SSD) may be legally deleted when the underlying physical bytes are purged. Deleting the proxy node accurately synchronizes the map with the physical territory and does not constitute erasure of historical intent.

**The Raw Substrate Exemption (Untagged Journal Blocks):**

Blocks residing natively on a `#Journal` page that possess _no_ Core Tag and _no_ Aspect are classified as "Raw Substrate" (or Ambient Stream). Because they possess no Class Definition, they inherit no Physics Profile and exist in a thermodynamic vacuum (Null Physics). They are entirely exempt from the Anti-Erasure Law, the Mutation Tax, and the Decay Principle. They represent chronological exhaust, not intent, and may be silently deleted or freely edited without a `#Closure` or `#Mutation` log until they are promoted to a Core Identity.

**Negative Constraint:** The Raw Substrate Exemption applies *exclusively* to untagged blocks on `#Journal` pages. Untagged blocks residing on governed (non-Journal) pages — including Entity, Project, Goal, Initiative, and any other Core-Tagged host page — do _not_ qualify for the exemption. Such blocks inherit the host Page's Core Tag physics per the Bicameral Scope Law (§VII.2) and are subject to the host's thermodynamic governance.

**Raw Substrate as Ambient Layer, Not Shadow Taxonomy:**

Raw Substrate is not an unregulated zone — it is a designed feature: ambient cognitive exhaust. The distinction is:

- **Governed nodes** — appear in queries, links, decay clocks, closure requirements
- **Raw Substrate** — exists chronologically for browsing/recall, deliberately invisible to the query layer

This creates two modes of information access:

1. **Retrieval mode** (queries, links, dashboards) — for nodes the operator has committed to governing
2. **Browsing mode** (journal timeline) — for ambient recall of everything that was captured

Not all captured information is equally retrievable, and that is intentional. The architecture does not treat all journal entries as equal citizens. Some are **citizens** with rights and responsibilities (Core Identity nodes). Some are **visitors** who leave no trace (Raw Substrate).

The triage pipeline (Capture → Triage → Promote/Purge) is the mechanism for ensuring ambient notes do not accumulate into unmanageable noise. Raw Substrate is the decompression chamber between the operator's cognitive stream and the governed graph. It is where thoughts go to be evaluated for their governance worth before they are promoted to full citizenship.

### 2. The Chimera Ban (Separation of Physics)

Subjective interpretation must remain structurally isolated from objective fact. A `Diary` node cannot carry `Entity` physics. A `Note` Core Tag is not an `Entity`. Relational bridging across physics boundaries requires explicit property pointers (e.g., `Attaches::`).

**The Bicameral Scope Law (Block-Level Inheritance):** In a block-graph database, indentation is a declaration of ontological inheritance. A child block inherits the physics of its closest ancestral tag.

**Host-Page Codification:** For an untagged child block lacking any tagged ancestor block, the "closest ancestral tag" is the Core Tag of the host Page itself. Therefore, untagged narrative prose on an `audited` Entity page inherits `audited` thermodynamics and is legally bound by the Mutation Tax — dischargeable per §IX Audit Discharge Mechanisms. This codification closes the loophole that would otherwise allow silent narrative rewriting on governed pages.

**Clerical-Correction Exception (v26.3):** The Host-Page Codification is narrowed by the Null-Delta Syntactic Exemption (ADR-0021, §IX.X). Silent in-place edits remain prohibited for **structural narrative shifts** — edits that alter the meaning, conclusion, or factual assertion of the prose. Silent in-place edits are *permitted* for **clerical corrections** — edits that touch only spelling, punctuation, grammar, whitespace, link target URL formatting, or markdown visual formatting, and preserve the original meaning. The codification's semantic-protection intent is preserved; only its orthographic-protection posture is relaxed.

> **Mechanical Caveat:** The platform evaluates tags and properties strictly at the discrete Node level. Outline depth is _visual_, not a mechanical schema bond. The Bicameral Scope Law — including the host-Page codification — is an **operational convention** (Honor System discipline), not a database enforcement. Queries do not cascade physics or tag properties through outline nesting. See `logseq-db-platform.md` §6 for platform-specific query behavior.

> **The `#Note` Escape Hatch.** Operators who need to evolve narrative about an Entity frequently are not required to pay the Mutation Tax on every Entity-page edit. Instead, route the evolving narrative through a free-mutable `#Note` node that references the Entity (e.g., `Context:: [[My Toyota Prius]]`). The Entity page holds the canonical, slow-changing schema; the `#Note` holds the fast-changing prose. This pattern preserves forensic integrity on the Entity while allowing natural narrative evolution. The Entity page stays untouched (no Mutation Tax); the `#Note` is `free-mutable` (no audit needed on the note itself).

1. **No Mixed-Entity Nesting:** You may NOT nest an Executable block inside an Entity page.
2. **Relational Bridging:** To associate an action with an asset, you must instantiate the Executable on the Journal Substrate and use a relational property to bridge the boundary.

**Map vs. Territory Separation (Same-Name Page Protocol):**
When a single real-world entity possesses both a conceptual identity (the Map) and a physical byte representation (the Territory), they must not be merged into a single Chimera node.

Leveraging the platform's tag-scoped page uniqueness, operators must instantiate two distinct nodes with the same title but different Core Tags (e.g., a Concept node and a File node — see `tag-definitions.md` for the `#Track` and `#File` definitions). See `logseq-db-platform.md` §7 for platform-specific mechanics.

- The **Conceptual Node** holds epistemological metadata and is governed by `Teleology:: persistent`.
- The **Physical Node** holds thermodynamic/storage metadata and is governed by `Teleology:: ephemeral` or `audited`.

They are bridged relationally via the `Attaches::` linking property (see `tag-definitions.md` §8), preserving strict physical separation.

### 3. The Mutation Tax (The Cost of Changing the Map)

The map must match the territory, but altering the map requires caloric expenditure. Immutable and audited nodes cannot be silently edited — with the narrow exception of Null-Delta clerical corrections per §IX.X and ADR-0021. State changes require a discrete `Mutation` log detailing the delta (`Before::`, `After::`, `Reason::`).

**Mutation log structure:** A block tagged with the `Mutation` Core Tag, optionally supplemented with the `mutation` Aspect, carrying `Mutates::`, `Reason::`, `Property::`, `Before::`, and `After::`.

**Null-Delta Exemption (v26.3):** The Mutation Tax attaches only to *semantic* state changes. Edits that produce no semantic delta — classified as **clerical corrections** per ADR-0021 and §IX.X — are exempt from the tax and may be executed silently in-place. A clerical correction alters only spelling, punctuation, grammar, whitespace, link target URL formatting, or markdown visual formatting; touches no schema property; and preserves the original meaning. All other edits — including structural narrative shifts that alter the meaning, conclusion, or factual assertion of the prose — remain fully taxable under the existing protocol. Abuse of the exemption (semantic changes disguised as clerical corrections) is detected by **Audit 8 (Null-Delta Abuse Check)** in §XIII. See ADR-0021 for full rationale, the prevention-to-detection trade, and the migration path for legacy typo logs.

### 4. The Decay Principle

Action-oriented nodes are wasting assets. They degrade according to their `Teleology::` value. Nodes lacking the momentum to be completed within their temporal bounds are noise, not signal.

**Total Physical Symmetry:** Cognitive labor is subject to the same decay as kinetic labor. If a question lacks the momentum to be answered within 15 days, it is noise, not signal.

### 5. The Sunset Mandate (The 1/8/15 Rule)

Intent without execution is dead. The system enforces strict temporal boundaries on `terminal-decay` nodes. Expiration requires explicit foreclosure via a `Closure` log. Silent deletion is forbidden. There is no such thing as a "someday" project.

### 6. The Ledger Absolute (Append-Only Time)

The past is immutable. The Ledger is not a physical location or a single tag page; it is the aggregate query of all nodes possessing `Thermodynamics:: append-only` — including `#Ledger` nodes and the `#Ledger` tag page itself. Variances in outcomes are addressed by appending new logs, never by revising old ones. **Retcons are epistemological treason.**

### 7. The Codex Lock

Self-imposed operational laws (`Codex`) cannot be altered to accommodate friction. Overwriting a law requires public repeal via a formal `Mutation` log within the append-only time stream.

---

## VIII. Operational Dynamics: The Four-Stroke Engine

All state changes in the graph cycle through four deterministic phases.

### Stroke 1: Inception

Intent is born on the chronological substrate (daily temporal anchor). It is instantiated as an intent-bearing node (see `tag-definitions.md` for the available kinetic and epistemic nodes). The "Definition of Done" must be defined at creation — without it, the clock cannot tick.

**Physics:** The block is now decaying. The teleological clock begins immediately.

**Clarification:** Container nodes without a goal still require a Definition of Done. Without a goal as anchor, the Definition of Done must be stated explicitly on the container page.

### Stroke 2: Constraint

Intent is filtered through governing laws. The operator verifies alignment against `Codex`, `Axiom`, `Directive`, `Persona`, and `Lens` Core Tags before caloric expenditure is authorized.

### Stroke 3: Execution

Work is performed. The resulting state change is written to the append-only Ledger.

- **Work Performed:** Log an execution entry with `Efficacy::`, `Result::`, `Duration in Minutes::`, and `Metrics::`. For unregistered ad-hoc actions, `Efficacy::` records the physical result directly — no Closure is needed because no Intent was registered.
- **Completed/Failed (Registered Intent):** Log a Closure entry with `Outcome::` per `tag-definitions.md`.
- **Modified Reality:** Log a Mutation entry capturing the delta (`Before::`, `After::`, `Reason::`).
- **Subjective Refinement:** Log an Assessment entry with `Sentiment::`, `Rationale::`, and `Confidence::` for subjective rationale, narrative refinement, or judgment context on an `audited` node. Per §IX, Assessment discharges the audit obligation for non-structural changes (e.g., refining prose on an Entity page).

### Stroke 4: Calibration

If the Execution altered the physical or digital facts of the world, `Entity` nodes are updated to synchronize with reality. The Ledger remains the authority; the Entity is the reflection.

**Constraint:** Calibrate AFTER Execute.

### VIII-A. Cognitive Triage & The Operator Layer

Raw cognition enters the system as untagged Raw Substrate on the Journal. To route, flag, or triage these blocks without polluting the graph's semantic taxonomy (The Map and The Territory), the operator MUST use **Native System Tags** (The Operator Layer).

- **The Mechanism:** Use platform-native features like Node Comments (which implicitly apply the native `#Comment` system tag) to flag a block for future review. See `logseq-db-platform.md` §10 for platform-specific mechanics and the triage pipeline.
- **The Guardrail:** Do NOT invent custom Aspect tags (e.g., `#sys-queued`, `#inbox`, `#triage`) or prefix-based taxonomies for personal workflow routing. Custom tags are strictly reserved for the Territory (context/relations). Using custom tags for operator workflow causes namespace creep and lexical collisions.
- **The Pipeline:**
  1. **Capture:** Type thought on Journal. Add a Node Comment (e.g., "Review later"). State: Null Physics.
  2. **Triage:** Query native system tags (e.g., `(tags #Comment)`) to surface flagged blocks.
  3. **Resolve:**
     - _Purge:_ Delete the block and the comment. (Legal under Raw Substrate Exemption).
     - _Promote:_ Delete the comment, apply a Title Case Core Identity (e.g., `#Action`, `#Note`). Physics instantly snap into place, and the node enters the Four-Stroke Engine.

### VIII-B. The Epistemic Engine (Forage & Incubate)

While the Four-Stroke Engine governs kinetic intent, the Epistemic Engine governs scholarly sensemaking and theory-building. It relies on "Incubator Physics" (`Thermodynamics:: free-mutable`, `Teleology:: persistent`) for synthesis, and "Defeasible Physics" (`Thermodynamics:: audited`, `Teleology:: defeasible`) for applied knowledge.

1. **Forage:** Raw media is cataloged as `#Artifact`. Atomic facts are extracted as `#Claim` nodes. Because `#Claim` is `append-only`, the forensic record of the source is preserved.
2. **Incubate:** `#Claim` nodes are aggregated into a `#Nexus`. The `#Nexus` operates in "Incubator Physics" — it is `free-mutable` (bypassing the Mutation Tax for rapid sensemaking) and `persistent` (immune to terminal decay).
3. **Synthesize:** Operators use Logseq DB native Queries on the `#Nexus` page to dynamically index `#Claim` nodes by `Stance::`. Dense synthesis spawns `#Heuristic` or `#Hypothesis` nodes.
4. **Ratify/Foreclose:** Once validated, nodes re-enter the standard epistemic lifecycle via Function Ratify Theory. If proven false or contextually obsolete, they are foreclosed via Function Retract Artifact or Function Govern Artifact.

---

## IX. The Mutation Protocol

### When to Log

The mutation requirement is governed by the **`Thermodynamics::`** value of the node's Core Tag, not by its name.

| `Thermodynamics::` Value | Mutation Required? | Rule                                                                                                                   |
| :----------------------- | :----------------- | :--------------------------------------------------------------------------------------------------------------------- |
| `audited`                | ✅ **Yes**         | Every change must be accompanied by an audit discharge record. `#Mutation` is the catch-all; six other records (`#Closure`, `#Execution`, `#Decision`, `#Assessment`, `#Retraction`, `#Synthesis`) may discharge specific state-transition types. See Audit Discharge Mechanisms below. |
| `append-only`            | ❌ **Forbidden**   | Nodes are immutable once written. New information is appended alongside; retroactive mutation is prohibited.           |
| `immutable`              | ❌ **Forbidden**   | Content cannot be changed under any circumstances.                                                                     |
| `free-mutable`           | ❌ **No**          | Nodes can be freely edited without a `Mutation` log.                                                                   |
| `repeal-only`            | ⚠️ **Via repeal**  | Contents cannot be edited, but the entire node may be repealed via a `#Retraction` log targeting the revocation.       |

### Fields

Every `Mutation` log MUST contain:

| Field    | Type     | Required | Example                   |
| :------- | :------- | :------- | :------------------------ |
| Mutates  | Property | ✅       | `[[My Toyota Prius]]`     |
| Reason   | Content  | ✅       | Fixed typo in paragraph 3 |
| Property | Property | When applicable | Mileage              |
| Before   | Content  | When applicable | 12000                |
| After    | Content  | When applicable | 12500                |

> **Field-Applicability Rule (Non-Clerical Only):** `Property::`, `Before::`, and `After::` are required when the mutation records a property value change. For *non-clerical* narrative changes (e.g., refining prose that alters emphasis, tone, or interpretation without touching schema properties), these fields are omitted and only `Mutates::` + `Reason::` are logged. The When-applicable designation in the table above is honored uniformly across `AGENTS.md`, `tag-definitions.md`, and this document. **Clerical corrections** (spelling, punctuation, grammar, whitespace, URL formatting, markdown visual formatting) are exempt from the Mutation Tax per §IX.X and ADR-0021 — they do not require a `#Mutation` log at all. The Field-Applicability Rule governs structural narrative shifts, not clerical corrections.

### Audit Discharge Mechanisms

The goal of the Mutation Tax is **forensic change tracking** — preserving the history of what changed on `audited` nodes. The audit obligation is discharged by any of seven append-only change records targeting the audited node, matched to the nature of the change. `#Mutation` is the catch-all; the other six serve specific state-transition types.

| Discharge   | Captures                                                 | Typical Use Case                                                              |
| :---------- | :------------------------------------------------------- | :---------------------------------------------------------------------------- |
| `#Mutation` | Structured property delta (`Before::`/`After::`/`Property::`/`Reason::`) | Catch-all for deltas not fitting other records; factual corrections           |
| `#Closure`  | Terminal state transition (`Outcome::`)                  | `Status::` reaches a terminal value; intent resolution; container termination |
| `#Execution`| Kinetic progress (`Efficacy::`/`Result::`)               | Intermediate `Status::` flips; effort logs; kinetic progression records       |
| `#Decision` | Volitional governance change (`Outcome::`/`Rationale::`) | Scope shifts; priority changes; volitional property edits                     |
| `#Assessment`| Subjective rationale (`Sentiment::`/`Rationale::`)       | Narrative refinement; judgment context; subjective evaluation                |
| `#Retraction`| Epistemic invalidation (`Reason::`/`Evidence::`)        | Factual falsification; premise refutation; knowledge invalidation             |
| `#Synthesis`| Ratification / validation                                 | `Validity::` reaches `ratified` on an `audited` `#Hypothesis` or `#Heuristic`. For `free-mutable` `#Theory`, no audit discharge is required; `#Synthesis` may still be used to document the ratification event as a record-keeping artifact (see Closure dual-role below). |

**Selection Rule:** A single change event requires exactly one matched discharge record. Choose the record whose capture mode best fits the nature of the change. When no specific record fits, use `#Mutation` as the catch-all.

**`#Synthesis` Dual-Role:** `#Synthesis` is a dual-role record. On `audited` targets (e.g., `#Hypothesis`, `#Heuristic`), it discharges the Mutation Tax for the `Validity::` flip. On `free-mutable` targets (e.g., `#Theory`), it documents the ratification as a terminal record in the time stream without discharging any tax — because no tax is owed. The semantic role is recorded in `Reason::` (e.g., "audit discharge for hypothesis ratification" vs. "terminal record for theory ratification").

**Inception Exemption:** Initial property assignment at Inception (Stroke 1) is exempt from the Mutation Tax — no prior state exists, so no change is being made. The Mutation Tax applies only to *edits* of properties that already have values.

**Discharge Targeting:** The discharge record MUST target the audited node via its primary verb property (`Mutates::`, `Closes::`, `Executes::`, `Decides::`, `Evaluates::`, `Retracts::`, or `Synthesizes::` if defined). A free-floating discharge with no target does not discharge any audit obligation.

### The Null-Delta Syntactic Exemption (v26.3)

The Mutation Tax attaches to *semantic* state changes. Edits that produce no semantic delta — classified as **clerical corrections** — are exempt from the tax and may be executed silently in-place on `audited` nodes. This subsection codifies the rule operationally; the full architectural rationale, prevention-to-detection trade, and migration guidance live in ADR-0021.

#### Definition

A **clerical correction** is an edit that satisfies *all* of the following:

- Touches only spelling, punctuation, grammar, whitespace, link target URL formatting, or markdown visual formatting;
- Touches no schema property (`Status::`, `Deadline::`, `Monthly-Cost::`, `Outcome::`, `Validity::`, or any other property defined in `tag-definitions.md`);
- Alters no assertion of fact, conclusion, outcome, or evaluative judgment in the node's narrative content;
- Preserves the original meaning of the text after correction.

A **structural narrative shift** is the complement category: any edit that rewrites the actual outcome, conclusion, or stated fact of an event; alters evaluative judgments; or refines emphasis in a way that changes interpretation. Structural narrative shifts remain taxable under the existing protocol — the Field-Applicability Rule's lighter `Mutates::` + `Reason::` field set applies when no schema property is touched.

The two categories are disjoint.

#### Operator Classification Test

To classify an edit, apply the following test:

1. **Does the edit touch any schema property?** (`Status::`, `Deadline::`, `Monthly-Cost::`, `Outcome::`, `Validity::`, etc.) If yes → **structural** → taxable.
2. **Does the edit alter the meaning of any assertion, conclusion, or outcome statement?** If yes → **structural** → taxable.
3. Otherwise → **clerical** → exempt. Execute in-place silently.

If the answer to (1) and (2) is unambiguously no, the edit may be performed immediately without a `#Mutation` log. The classification is operator-judgment; Audit 8 (§XIII) verifies the classification post-hoc.

#### Examples

| Edit                                                                                          | Classification   | Mutation Log Required?                       |
| :-------------------------------------------------------------------------------------------- | :--------------- | :------------------------------------------- |
| `teh` → `the`                                                                                 | Clerical        | No — silent in-place correction              |
| `[link](htttps://example.com)` → `[link](https://example.com)`                                | Clerical        | No — silent in-place correction              |
| `Status:: doing` → `Status:: done`                                                            | Structural      | Yes — discharged by paired `#Closure` log   |
| `Monthly-Cost:: 20 USD` → `Monthly-Cost:: 25 USD`                                              | Structural      | Yes — `#Mutation` with `Before::`/`After::` |
| "the project succeeded" → "the project partially succeeded"                                   | Structural (narrative shift — outcome changed) | Yes — `#Mutation` with `Mutates::`+`Reason::` |
| "the project succeeded" → "The project succeeded" (capitalization only)                        | Clerical        | No — silent in-place correction              |

#### Boundaries

- **Append-only and immutable nodes remain strictly immutable.** The exemption applies only to `audited` nodes. Nodes with `Thermodynamics:: append-only` or `immutable` cannot be edited under any circumstances.
- **Repal-only nodes (`#Codex`, `#Directive`, `#Lens`, `#Persona`, `#Domain`, `#Manifesto`) are governed by §XIV Function Retract/Govern Artifact.** The clerical-correction exemption does not apply to constitutional nodes. Edits to those nodes — even orthographic — must be paired with a `#Retraction` or `#Decision` log.
- **The `#Mutation` log itself is `append-only` and is not subject to its own tax.** Operators may still log a clerical correction voluntarily if they want the forensic record; the rule is permissive, not prohibitive.
- **The Inception Exemption and the Null-Delta Exemption form a family.** Inception: "no prior state → no change → no tax." Null-Delta: "no semantic delta → no change → no tax." Tax obligations attach only to *actual semantic change*.

#### Cross-references

ADR-0021 (full rationale, trade, migration guidance); §VII.2 (Host-Page Codification, amended); §VII.3 (Mutation Tax axiom, amended); §XIII (Audit 8: Null-Delta Abuse Check); `AGENTS.md` §3a; `tag-definitions.md` `#Mutation`; `examples.md` (worked example).

---

## X. The Closure Protocol

This section defines how nodes die. The ledger is append-only — closure entries preserve the forensic record. `#Closure` has two distinct roles depending on the target's physics: **audit discharge** (for `audited` targets, where it discharges the Mutation Tax per §IX) and **terminal record** (for `free-mutable` targets like `#Operation` and `#Routine`, where it documents the terminal state transition without discharging any tax). Both roles produce the same on-page artifact; the difference is semantic and is recorded in `Reason::`. See `tag-definitions.md` §#Closure for the canonical dual-role description.

### Closure Taxonomy

Closure is strictly objective — it records **what happened**, not what you felt about it.

See `tag-definitions.md` for the complete Closure Taxonomy including all `Outcome::` values (`success`, `approved`, `partial`, `moot`, `superseded`, `cancelled`, `rejected`, `failed`) and retired values.

**The Assessment Complement:** For subjective reasoning about abandonment, supersession, or failure, create a separate Assessment block, linked via `Evaluates::` to the closure entry. Assessment records what you felt; closure records what happened.

**Execution vs. Closure Epistemology:** `Efficacy::` documents the structured state of physical effort — what the body or system actually did. `Outcome::` documents intent resolution — whether a registered Intent was satisfied. They occupy distinct ontological layers per §I/§VII.2. `Efficacy::` values must never collide with `Outcome::` values. An ad-hoc action logged as an Execution with `Efficacy::` requires no Closure unless a formal intent was registered in Stroke 1.

**Closure as Audit Discharge (v26.3):** `#Closure` is the canonical audit discharge record for terminal state transitions on `audited` nodes per §IX. For container-tier nodes (`#Project`, `#Goal`, `#Initiative`), Closure is the sole termination mechanism — there is no separate "the container is done" status. When a `#Closure` resolves an `audited` target's `Status::` to a terminal value (`done`, `cancelled`, `rejected`, etc.), the Closure itself discharges the Mutation Tax obligation for that status flip. No separate `#Mutation` is required.

**Closure as Terminal Record (free-mutable, not audit discharge):** `#Operation`, `#Action`, and `#Routine` are `free-mutable` and do not owe a Mutation Tax. They may still require a paired `#Closure` log as a **terminal record** documenting intent resolution. The Closure is an append-only forensic marker — it does not "discharge" anything because no tax is owed. The two roles produce identical on-page artifacts; the distinction is recorded in `Reason::` and operational context. Do not infer that a Closure on a `free-mutable` target implies audit discharge.

---

## XI. The Decay Protocol

All nodes are subject to decay rules governed by their `Teleology::` value.

### Teleology-Driven Decay

| `Teleology::` Value | Decay Behavior                                                                                                                                                                                       |
| :------------------ | :--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `terminal-decay`    | Strict 1/8/15 timeline. Node rots and requires explicit closure.                                                                                                                                     |
| `cyclic-reset`      | Iteration-reset. Deadline advances on fulfillment; no terminal rot.                                                                                                                                  |
| `ephemeral`         | No decay clock. No closure required. Persists until explicitly purged by the operator.                                                                                                                                                             |
| `defeasible`        | No temporal decay. Exempt from 1/8/15 Sunset Mandate. Survives indefinitely until formally foreclosed via `#Retraction` (falsification) or `#Decision` (governance). Mandates `Validity::` tracking. |
| `persistent`        | No decay. Node lives indefinitely.                                                                                                                                                                   |

### Tiered Sunset Protocol (for terminal-decay)

**Applies to:** ALL nodes with `Teleology:: terminal-decay`.

1. **Tier 1 (Deadline Anchor):** Rots at **Deadline + 1 Day**
2. **Tier 2 (Schedule Anchor):** Rots at **Scheduled + 8 Days**
3. **Tier 3 (Creation Anchor):** Rots at **Creation + 15 Days**

### Operator Check Protocol

`Initiative` pages follow operator-check decay based on their `Teleology::` value. `Theory` pages follow a 30-day operator-check cycle. `Domain` pages never decay.

### Teleological Necrosis

Nodes with `Teleology:: terminal-decay` require daily sweeping. A dashboard query must display all nodes that have breached the 1/8/15 threshold. When a node breaches its temporal anchor, it must be cleared via `Closure`. This queue must be cleared daily.

### Iteration Reset (Cyclic Exception)

Recurring nodes (`Teleology:: cyclic-reset`) are exempt from terminal necrosis. Upon fulfillment or failure:

1. Log `Closure` with `Outcome:: success`, `Outcome:: failed`, or `Outcome:: cancelled`.
2. Preserve `Status:: active` on the recurring node.
3. Advance `Deadline::` to the next scheduled iteration.

---

## XII. Modality & Resolution Protocols

### Modality Foreclosure

Potential nodes (`Modality:: potential`) do not morph into Actual nodes. They are resolved via append-only logs pointing back to them. The history of what was intended remains structurally distinct from the history of what occurred.

- **Realization:** When intent is completed, a `Closure` or `Execution` entry is appended. The Potential node retains its original tag; the Actual event is recorded separately in the Ledger.
- **Foreclosure:** When intent is abandoned or expires, a `Closure` entry is appended with `Outcome:: cancelled`, `Outcome:: moot` or `Outcome:: rejected`. The Potential node is not deleted or retagged.

**This preserves forensic integrity:** The history of what was intended remains distinct from the history of what actually occurred. The Ledger bridges the two via verb properties (e.g., `Closes::`, `Executes::`).

### The Consumption Intent Separation

Operators must not conflate the un-consumed state of a media object with `Modality:: potential`.

- **The Artifact:** A media object (see `tag-definitions.md` for the `#Artifact` definition) is an objective fact. It exists in the library and carries objective physics.
- **The Intent:** The _act of consuming or processing_ the artifact is an intent-bearing node, born with `Modality:: potential` and `Teleology:: terminal-decay`.

If the operator never consumes the media, the _Intent_ expires and is foreclosed via Closure, but the _Artifact_ remains as an `actual` historical record of acquisition.

---

## XIII. Audit and Resolution

The seven audits below mirror the seven axioms (§VII). Each audit surfaces violations of its corresponding axiom. Run audits periodically; their findings are signals about operator discipline and rule fitness, not punishments.

### Audit 1: The Anti-Erasure Sweep

Query: Surface nodes marked with `Teleology:: ephemeral` or `Status:: dead` that have been hard-deleted (no block record remains) within the last 7 days. Cross-reference any deletion against an explicit `#Closure` or `#Retraction` log authorizing the removal.

What it finds: Volatile Proxy Exceptions that were misapplied; abandoned-but-not-foreclosed nodes; accidental deletions outside the lawful exemption.

Action: Either reinstate the node (re-create from memory) or document the deletion as intentional via `#Retraction` (epistemic invalidation) or `#Closure` (terminal state) per §IX.

### Audit 2: The Chimera Cross-Contamination Check

Query: Find data nodes carrying both an `objective` Core Identity and a `subjective` Aspect (or vice versa) where the same property carries both objective and subjective values, or where a single node bridges physics boundaries without a relational property.

What it finds: Cross-physics contamination; relational edges that violate the Chimera Ban (§VII.2); narrative refinement of an `audited` Entity page without a paired `#Assessment` or `#Mutation` log.

Action: Split the node into separate nodes bridged via a `Closes::` or `Attaches::` property per §VII.2 Map vs. Territory Separation.

### Audit 3: The Mutation Integrity Check (alias — see Audit 6)

Audit 3 in the v26.2 numbering was consolidated with Audit 6. See **Audit 6** below for the canonical mutation-integrity check.

### Audit 4: The Decay Compliance Check

Query: Find `terminal-decay` nodes (Teleology) that have breached their 1/8/15 anchor (Deadline + 1 Day, Scheduled + 8 Days, or Creation + 15 Days) and have not received a paired `#Closure`.

What it finds: Decay necrosis; abandoned intent persisting past their temporal bound; calendar drift between promise and execution.

Action: Foreclose via `#Closure` per §XI. If the intent remains valid, reschedule by renewing the `Deadline::` and resetting the decay clock (must be paired with a `#Decision` log on `audited` nodes).

### Audit 5: The Sunset Mandate Check

Query: Same temporal logic as Audit 4, but cross-referenced with `Status:: doing` to find in-progress nodes that have breached decay. Surfaces operators still working on items past their 1/8/15 anchor.

What it finds: Operators working on items past their temporal bound without rescheduling; the "someday project" anti-pattern explicitly forbidden by §VII.5.

Action: Either reschedule (renew `Deadline::` + paired `#Decision` for audited targets) or close per §XI. Silent continuation is not permitted.

### Audit 6: The Mutation Integrity Check

Query: Sample 5 `Mutation` logs. Verify each has `Mutates`, `Reason`, `Property`, `Before`, and `After`. Confirm temporal sequence is valid.

What it finds: Incomplete audit trails or mutations logged without full delta data.

Action: Append a correction `Mutation` log explaining the variance, referencing the original entry. Append-only nodes cannot be retroactively edited.

### Audit 7: The Codex Lock Verification

Query: Find `#Codex`, `#Manifesto`, `#Directive`, `#Lens`, `#Persona`, `#Domain` nodes that have been directly edited in-place (not via `#Retraction` or `#Decision`) within the last 30 days. Surface any in-place edit that was not paired with a formal repeal or governance record.

What it finds: Violations of the self-imposed law architecture (§VII.7); silent rewrites of constitutional nodes.

Action: Either log the in-place edit retroactively via `#Retraction` (re-stating the change as a repeal-and-replace) or revert the edit. Going forward, all in-place changes to `repeal-only` nodes MUST be paired with a `#Retraction` or `#Decision` per §XIV Function Retract/Govern Artifact.

### Audit 8: The Null-Delta Abuse Check (v26.3)

Query: Sample recent in-place edits to `audited` nodes that did NOT receive a paired audit discharge record (`#Mutation`, `#Closure`, `#Execution`, `#Decision`, `#Assessment`, `#Retraction`, or `#Synthesis`). For each, verify the edit was a Null-Delta per §IX.X and ADR-0021 — the edit touched only spelling, punctuation, grammar, whitespace, link target URL formatting, or markdown visual formatting; touched no schema property; and preserved the original meaning. Detection method: diff analysis or post-hoc content review. The previous detection heuristic — querying the platform `Updated` field for un-audited in-place edits on `audited` nodes — is no longer reliable after ADR-0021; the heuristic must be content-based.

What it finds: Operators using the Null-Delta Exemption to disguise semantic state changes as clerical corrections. Typical false-classification patterns: rewriting an outcome statement under cover of "fixed a typo," altering a `Status::` value while citing "normalized formatting," or rewriting a `Reason::` field while claiming "corrected a link."

Action: Append a retroactive `#Mutation` log per §IX, citing the false clerical classification in `Reason::` (e.g., "Retroactive audit discharge: edit reclassified as structural, not clerical, per Audit 8"). If the false classification is systemic (multiple instances), re-evaluate the operator's understanding of the §IX.X classification test and consider whether the rule's narrow scope needs adjustment in a future ADR.

The Honor System framing (`manifesto.md:25-29`) motivates this audit explicitly: silent violations are useless data; documented violations are signal about operator behavior, discipline, or — critically — about the rules themselves being misaligned with reality. A high false-classification rate is a signal that the Null-Delta scope may be too permissive, not a signal to relax enforcement.

### Entity Resolution

**Rule:** If it no longer exists in your possession or ownership, update `Status:: dead`.

- **Owned Entity:** Update `Status:: dead`. If tracking ownership for reference, create new Entity page and note former owner.
- **Entity (e.g., organization dissolved):** Update `Status:: dead`. Unless actively tracking its successor.

### Reopening Historical Nodes

The ledger is append-only. You cannot "travel to the past."

- To resume work on a resolved action: Create new `Operation` node, link to historical node for context via `Context::`.
- The historical node remains with `Status:: done` or `Status:: closed`, immutable.
- Never edit the ledger entry.

### Goal Resolution

When a `Goal` resolves:

1. Log `Closure` (Success or Abandoned) targeting the `Goal`.
2. Update the `Goal` page: `Status:: done` or `Status:: closed`.
3. Historical `Operation` nodes linked to the `Goal` remain unchanged.

> **Audit Discharge (v26.3):** The `#Closure` log in step 1 discharges the `Status::` flip on the `audited` Goal per §IX. Anchor changes (`Anchors::`) and deadline extensions (`Deadline::`) require a separate `#Mutation` log.

### Project Resolution

When a `Project` resolves:

1. All child `Operation` blocks with `Status:: active` get `Status:: done` (today).
2. Children already with `Status:: done` or `Status:: closed` remain unchanged.
3. Update the `Project` page: `Status:: done`.

> **Audit Discharge (v26.3):** The `Status::` flip in step 3 on the `audited` Project must be accompanied by a matching audit discharge per §IX — canonical: `#Closure` for the terminal transition, or `#Decision` if the closure is volitional (priority shift). Scope changes to `Delivers::` or `Deadline::` require a separate `#Mutation` log.

---

## XIV. The Function Layer

This section defines the system's operations as composable functions.

### Function Initialize Initiative

**Input:** Complex Intent or High-Level Goal
**Output:** Container nodes (see `tag-definitions.md` for `#Initiative`, `#Project`, `#Operation`), associated executable blocks
**Postcondition:** Project node assigned a `Persona::`; execution anchors instantiated on Journal.

**Protocol:**

1. Select or create a Persona node (Director identity).
2. Create the container nodes. Assign the mandatory `Persona::` property on the Project node.
3. Add property `Delivers:: [[Goal Name]]` to the Project node.
4. Go to today's Journal Page.
5. Decompose the complex intent into atomic, executable blocks.
6. Add property `Advances:: [[Project Name]]` to each block.

> **Audit Exemption (v26.3):** Initial property assignment at Inception (steps 2-3) is exempt from the Mutation Tax per §IX — no prior state exists, so no change is being made. Subsequent scope changes to `Delivers::` or `Deadline::` on the `audited` Project require a `#Mutation` log. Changing the assigned `Persona::` on an existing Project also requires a `#Mutation` log (or a `#Decision` if the persona change is volitional).

### Function Fulfill Operation/Routine

**Input:** Actionable node (see `tag-definitions.md` for `#Operation`, `#Routine`)
**Output:** Resolution entry (`#Closure`)
**Postcondition:** Status changed to `done`.

### Function Close Operation/Routine

**Input:** Actionable node
**Output:** Resolution entry (`#Closure`)
**Postcondition:** Status changed to `closed` or `dead`.

### Function Ratify Theory

**Input:** Theory node, Hypothesis node (see `tag-definitions.md` for `#Theory`, `#Hypothesis`)
**Output:** Ratification entries (`#Synthesis`, `#Decision`, `#Axiom`)
**Postcondition:** Axiom page linked back to the theory via `Derived-From::`

**Protocol:**

1. Log a Synthesis entry targeting the theory.
2. Log a Decision entry declaring the new law.
3. Create a new Axiom page.
4. Link the axiom to the theory (`Derived-From:: [[Theory Name]]`).
5. Update the theory node: `Validity:: ratified`.

> **Dual-Role Note:** When ratifying a `free-mutable` `#Theory`, the `#Synthesis` log in step 1 is documentary, not a tax discharge — the `Validity::` flip on a `free-mutable` node requires no paired record. The Synthesis exists to anchor the ratification in the time stream for forensic recall. When ratifying an `audited` `#Hypothesis` or `#Heuristic`, the same Synthesis IS the audit discharge per §IX.

### Function Mutate Property

**Input:** Audited node
**Output:** Mutation entry (see `tag-definitions.md` for `#Mutation`)

### Function Publish Artifact

**Input:** Project node
**Output:** Resolution entry (`#Closure`)
**Postcondition:** Entity created, Project status updated to `done`.

**Protocol:**

1. Log a Closure entry for the project.
2. Create an Entity page.
3. Add `Version:: 1.0`.
4. Link back to originating project (`Derived-From::`).
5. Update project node: `Status:: done`.

> **Audit Discharge (v26.3):** The `#Closure` in step 1 and the `Status::` flip in step 5 form a paired discharge for the `audited` Project per §IX. The Closure IS the audit record for the terminal state transition — no separate `#Mutation` is required for the status update. Entity creation in step 2 is an Inception event and is exempt from the Mutation Tax.

### Function Retract Artifact

**Input:** `#Hypothesis`, `#Heuristic`, `#Theory`, or any repeal-only node (`#Codex`, `#Directive`, `#Lens`, `#Persona`, `#Domain`, `#Manifesto`, `#Decision`) whose factual premise has been falsified by new information.
**Output:** Resolution entry (`#Retraction`).
**Postcondition:** Target node `Validity::` updated to `deprecated` (for epistemic nodes). For repeal-only nodes without `Validity::`, the presence of the `#Retraction` entry targeting the node serves as the forensic record of its invalidation.

**Protocol:**

1. Log a `#Retraction` entry detailing the `Evidence::` and `Reason::`.
2. Link via `Retracts:: [[Target Node]]`.
3. Update target node `Validity:: deprecated` if applicable. (Node is preserved per Anti-Erasure Law).

> **Note:** For volitional repeal by operator choice (changed priorities, not new facts), use `Function Govern Artifact` instead.

### Function Govern Artifact

**Input:** `#Heuristic`, `#Directive`, or any repeal-only node (`#Codex`, `#Lens`, `#Persona`, `#Domain`, `#Manifesto`) whose scope, context, or applicability has changed.
**Output:** Governance entry (`#Decision`).
**Postcondition:** Target node `Validity::` updated to `contested` (for epistemic nodes). For repeal-only nodes without `Validity::`, the `#Decision` entry serves as the forensic record of the repeal.

**Protocol:**

1. Log a `#Decision` entry detailing the `Outcome::` (e.g., `repealed`) and `Rationale::`.
2. Link via `Decides:: [[Target Node]]`.
3. Update target node `Validity:: contested` if applicable.

> **Note:** For complete invalidation triggered by external discovery (new information falsifying the factual premise), use `Function Retract Artifact` instead.

---

## XV. The Final Covenant

> **The Typographical Triad:** Title Case = Core Identity (convention). `.namespace/` = Meta Tags (mechanical). lowercase = Aspects (convention). **Node Titles are the source of truth; platform keys are legacy artifacts.**
>
> **Schema Registry:** Every Core Identity Class defines its physics profile via **Class Definition configuration and inheritance**. Data nodes inherit the class's identity, schema, and physics but carry no physics declarations themselves.
>
> **Unified Aspects:** Aspects carry strictly scalar payloads. Relational edges require Junction Nodes or direct Core Identity properties.
>
> **The 5 Axes:** Epistemology, Thermodynamics, Teleology, Modality, Topology. Single-value properties. Entropy-ordered ratchet.
>
> **The 7 Axioms:** Anti-Erasure. Chimera Ban. Mutation Tax. Decay Principle. Sunset Mandate. Append-Only Time. Codex Lock.
>
> **The Ledger defines the truth.** Status is a UI cache. The Ledger is the immutable source.
>
> **The seven audit discharge records** — `#Mutation`, `#Closure`, `#Execution`, `#Decision`, `#Assessment`, `#Retraction`, `#Synthesis` — are the forensic mechanisms for tracking changes to `audited` nodes (see §IX). `#Mutation` is the catch-all for property deltas not fitting other records; the other six serve specific state-transition types. The goal of the Mutation Tax is change-tracking, not tag-purity. A `#Closure`, `#Execution`, `#Decision`, `#Assessment`, `#Retraction`, or `#Synthesis` entry targeting the audited node — matched to the nature of the change — discharges the audit obligation as effectively as a `#Mutation` log.
>
> **Potential nodes do not change state** — they are foreclosed or realized via append-only Ledger entries.
>
> **Operate the machine.**
>
> **The Volatile Proxy Exception:** Ephemeral pointers to external storage may be deleted when the physical bytes are purged, bypassing the Anti-Erasure Law.
>
> **Same-Name Page Protocol:** Tag-scoped same-name pages (e.g., `[[Entity]] #Concept` and `[[Entity]] #File`) are the canonical defense against the Chimera Ban.
>
> **Storage Topology:** Media is strictly partitioned into four tiers — Conceptual Map, Volatile Territory, Permanent Territory, and Native Internal. See `tag-definitions.md` for the canonical Storage Topology tags.

---

## XVI. Lexical Collision Guardrails

Class titles must not collide with reserved Core Identity names unless they _are_ that Core Identity.

- **Prohibited:** Naming an Aspect class `"Closure"` or `"Execution"` — this creates ambiguity between identity and supplementary context.
- **Resolution:** Rename colliding classes to distinct lexical forms (e.g., `"Discharge"` instead of `"Closure"` for the discharge aspect; `"closure-execution"` for the execution aspect of closure).
- **Enforcement:** This is an honor-system constraint. The platform does not prevent collisions; the operator must audit class titles periodically.

---

## XVII. Audit: Orphaned Executions

Run a query for `#Execution` nodes lacking both an `Efficacy::` value and any linking Aspect (`Advances::`, `Executes::`, `Assisted-by::`). These represent "dark matter" in the ledger — effort expended with no recorded efficacy and no relational anchor. While permitted under the Ledger Absolute (§VII.6), a high volume indicates a breakdown in Stroke 1 (Inception) where intents are not being registered before caloric expenditure.

**Query Optimization:** Because `Efficacy::` uses Property Choices, create a Table View filtered by `#Execution` and group by `Efficacy::` to surface failure and abortion rates for physical efforts, providing raw data needed for Stroke 4: Calibration without polluting Intent Resolution (`Closure`) metrics.

## XVIII. The Storage & Media Topology

To manage physical binaries while respecting platform constraints (e.g., Asset size limits) and the Chimera Ban, the architecture enforces a strict four-tier storage topology. See `logseq-db-platform.md` §11 for platform-specific storage constraints.

See `tag-definitions.md` for the canonical Storage Topology tags — `#Artifact` (Conceptual Map), `#File` (Volatile Territory), `#Archive` (Permanent Territory), and `#Asset` (Native Internal) — including their physics, lifecycle rules, and constraints.

**The Triage Pipeline:**
Media enters as a Conceptual Map entry linked to an ephemeral Volatile Territory pointer. Upon evaluation, the operator either purges the bytes (deleting the Volatile Territory node), moves the bytes to permanent external storage (promoting the pointer to Permanent Territory), or ingests small files natively (promoting to Native Internal).

---

## XIX. Architecture Decision Records

This section contains ratified Architecture Decision Records (ADRs). Each record captures a design decision, its context, and its outcome. Platform-specific ADRs (influenced by Logseq DB mechanical constraints) live in `logseq-db-platform.md`.

**Status values:** Ratified · Exhausted · Open · Invalidated

---

### ADR-0001: Facility as First-Class Core Identity

**Status:** Ratified

**Context:** The system needed to represent physical branch locations. A naive approach would use an anonymous M:N junction table, but this violates the Chimera Ban (§VII.2) by conflating physical branch attributes with the conceptual brand.

**Decision:** Facility is a **first-class Core Identity** (Title Case), not an anonymous junction table. It carries `Phone::` and `Hours::` as direct schema properties. Relation properties (`Belongs-to::`, `Member-of::`, `Located-in::`) are used as optional inline modifiers on individual Facility nodes as needed — see `tag-definitions.md` §8.

**Consequences:** Physical branch attributes are structurally separated from the conceptual brand and geographic anchor. The Chimera Ban is resolved for facility representation.

---

### ADR-0002: Ownership vs. Affiliation Dual-Property Pattern

**Status:** Ratified

**Context:** The relationship between a `#Facility` and an `#Organization` could be modeled with a single property, but ownership and affiliation are ontologically distinct concepts.

**Decision:** Two distinct properties govern the relationship:

| Property       | Semantics   | Type Restriction |
| :------------- | :---------- | :--------------- |
| `Belongs-to::` | Ownership   | `#Organization`  |
| `Member-of::`  | Affiliation | `#Organization`  |

**Consequences:** Operators must apply the correct property per relationship type. Both properties generate backlinks on `#Organization` pages (see `logseq-db-platform.md` ADR-0003). These are used as optional inline modifiers — see `tag-definitions.md` §8.

---

### ADR-0004: Member-of Semantic Validity

**Status:** Ratified

**Context:** Needed to validate whether `Member-of::` linking to `#Organization` is semantically appropriate for affiliation relationships.

**Decision:** `Member-of::` linking to `#Organization` is semantically appropriate for affiliation. Retained as canonical.

**Consequences:** The dual-property pattern (ADR-0002) is confirmed as architecturally sound.

---

### ADR-0005: Facility as Intrinsic-Property Junction Node

**Status:** Ratified

**Context:** Needed to validate whether `#Facility` should carry intrinsic properties (phone, hours, address) or be a flat anonymous junction node.

**Decision:** `#Facility` as a junction node carrying intrinsic properties is architecturally necessary — not schema debt. Flat anonymous junction tables are insufficient.

**Consequences:** Facility nodes carry schema vocabulary that would be lost in a flat junction model. The Chimera Ban is upheld by keeping physical attributes on the facility node.

---

### ADR-0006: Located-in and Hosted-at Edge Semantics

**Status:** Ratified

**Context:** Needed to validate whether `Located-in::` → `#Location` and `Hosted-at::` → `#Facility` edge semantics are correct and non-overlapping.

**Decision:** `Located-in::` → `#Location` and `Hosted-at::` → `#Facility` edge semantics are correct and non-overlapping.

**Consequences:** Geographic anchoring and hosting context are cleanly separated into distinct relation axes.

---

### ADR-0007: Belongs-to Retirement Rejected

**Status:** Invalidated

**Context:** Initial recommendation was to retire `Belongs-to::` in favor of `Member-of::` only, conflating ownership with affiliation.

**Decision:** The ontological distinction (ownership ≠ membership) is valid. The dual-property pattern (ADR-0002) is adopted. `Belongs-to::` is retained.

**Consequences:** Two properties govern Facility–Organization relationships. Operators must distinguish ownership from affiliation when tagging.

---

### ADR-0008: Flat Namespace Organization

**Status:** Exhausted

**Context:** A flat namespace or folder-based organization was investigated as a structural approach.

**Decision:** Rejected. The user adopted the graph-relational model. Flat namespaces cannot express the ontological distinctions required by the 5-Axis Physics Matrix.

**Consequences:** Do not revisit. The graph-relational model is the canonical structural approach.

---

### ADR-0009: Generic Target:: Linking

**Status:** Exhausted

**Context:** A universal `Target::` property was proposed for node-to-node edge linking.

**Decision:** Universally banned for node-to-node edges. `Target::` creates bidirectional UI bleed and lacks semantic precision. See §VI for the Unified Aspect Doctrine's unique verb property mandate.

**Consequences:** All node-to-node linking must use unique verb properties (e.g., `Closes::`, `Advances::`, `Attaches::`). See `tag-definitions.md` §8.

---

### ADR-0010: Anonymous Edge Junction Tables

**Status:** Exhausted

**Context:** Anonymous M:N junction tables were proposed for multi-entity relationships.

**Decision:** Fully invalidated. `#Facility` must carry intrinsic properties (phone, hours, address). Anonymous junction tables cannot hold schema vocabulary.

**Consequences:** All junction nodes that carry intrinsic properties must be modeled as first-class Core Identities.

---

### ADR-0011: Single-Property Ownership/Affiliation Conflation

**Status:** Exhausted

**Context:** A single property to model both ownership and affiliation was proposed for simplicity.

**Decision:** Rejected. The user demonstrated a valid ontological distinction between ownership and membership. See ADR-0002.

**Consequences:** Dual-property pattern is canonical. Do not conflate distinct relationship types into single properties.

---

### ADR-0012: Retiring Belongs-to

**Status:** Exhausted

**Context:** Merging `Belongs-to::` into `Member-of::` was proposed to reduce property count.

**Decision:** Rejected. User determined ownership ≠ membership. See ADR-0007.

**Consequences:** `Belongs-to::` is retained as a distinct property. Do not revisit this consolidation.

---

### Platform-Specific ADRs

The following ADRs document decisions influenced by platform-specific mechanical constraints and live in `logseq-db-platform.md`:

- **ADR-0003:** Bidirectional Backlink Bleed Mitigation (Ratified)
- **ADR-0013:** Universal Aspect-Wrapping for Node Relations (Invalidated)
- **ADR-0014:** Extends-to-Profile Cascade Divergence (Ratified)
- **ADR-0015:** Operator Layer & Raw Substrate (Ratified)
- **ADR-0017:** Stateless vs. Stateful Edge Bifurcation (Ratified)

---

### ADR-0019: The Agency Principle (Verb Tense by Source-Node Agency) (v26.3)

**Status:** Ratified

**Context:** The unique-verb-name mandate (§VI "Semantic Verb Properties") governs the *naming* of linking properties but leaves *tense* undecided. An intuitive "always active present" rule is tempting but invalid: the canonical schema in `tag-definitions.md` §1 (`#Claim`, `#Axiom`, `#Heuristic`) uses past participles (`Extracted-From::`, `Derived-From::`) precisely because these source nodes are zero-agency epistemic artifacts that exist solely to point backward to their origin. The architecture requires a principled rule that explains why the canon looks the way it does and prevents future drift.

**Decision:** Codify the **Agency Principle** as a three-family classification of `:node` linking property tense, governed by the source node's ontological agency:

- **Active Agency** (default): Active present, third-person singular, when the source exerts force, executes work, or governs state.
- **Zero-Agency Provenance** (exception): Past participle, when the source is a passive epistemic artifact with no capacity to act.
- **Prepositional / Stateless** (stateless default): Prepositional or stative passive for structural, geographic, or affiliative relations.

Codify the **Strong Agency Bias** as a strict architectural rule: passive past-participle mirrors of active properties on the source node are **forbidden**. The inverse view is rendered exclusively through Logseq DB Advanced Query (Datalog) or Table View traversal of the active edge. This prevents asymmetric data decay and satisfies the operational discipline required by ADR-0003 (Bidirectional Backlink Bleed Mitigation).

**Consequences:**

- Future Core Identity schemas must classify each linking property by source-node agency *before* naming it.
- The schema in `tag-definitions.md` §9 (Linking Properties) is internally validated by this principle; a "Tense" column is added to the table to make the canon self-documenting.
- The unique-verb-name mandate and the Agency Principle are sibling rules: the first governs *naming*, the second governs *tense*. Both are required for linking property grammar to be complete.
- In-place edits to this `manifesto.md` file are not a Codex Lock violation per the Document vs. Node convention (lines 33–39 of this document); the lock applies to `#Manifesto` *nodes*, not their documentation rendering.
- The `Authors::` property on `#Book` is a recognized edge case: the Book-as-source does not strictly "author" its authors, but the active voice correctly signals that the Book is the entity *carrying* the bibliographic authorship declaration. When a Core Identity's agency is ambiguous, defer to the platform's native Linked References engine rather than inventing a passive mirror.

**Cross-references:** §VI "The Agency Principle (v26.3)"; `logseq-db-platform.md` §9 and ADR-0003; `tag-definitions.md` §5 (Optional Inline Modifiers) and §9 (Linking Properties).

---

### ADR-0020: The `#Organization` / `#Account` / `#Subscription` Ontological Split (v26.3)

**Status:** Ratified

**Context:** Three distinct ontological layers were frequently (and incorrectly) collapsed in standard PKM practice:

1. **`#Organization`** — the conceptual brand or institution providing the service (e.g., OpenAI, GitHub). `Teleology:: persistent`.
2. **`#Account`** — the reified stateful edge representing the operator's specific credential profile, tenant ID, or access boundary _at_ the vendor. Carries scalar state (`Username::`, `Account-ID::`, `Region::`).
3. **`#Subscription`** — the reified stateful edge representing the billing and service-level agreement. Carries scalar state (`Tier::`, `Monthly-Cost::`, `Renewal-Date::`).

Three edge cases force the split to be architecturally mandatory:

- **The Free-Tier / Suspended Edge Case:** An `#Account` can exist without a `#Subscription` (e.g., a free-tier account, or a suspended account where the subscription expired but the data/tenant ID remains). Merging account and subscription into one node would either lose the free-tier state or falsely bind an orphaned tenant to a non-existent contract.
- **Property Namespace Bleed (ADR-0017):** If account properties (`Username::`, `Account-ID::`) are stacked directly on a `#Person` or `#Software` node, the edge-to-state mapping is destroyed the moment a Person holds two accounts for the same Software (e.g., a personal vs. corporate GitHub account). Reifying `#Account` isolates this scalar state.
- **The Enterprise Edge Case:** A single `#Subscription` (Enterprise Agreement) may cover multiple `#Account` nodes (tenant IDs) or be billed directly to an `#Organization` without a traditional user-facing account. Merging subscription and account would prevent the Enterprise topology from being expressed.

**Decision:** Three distinct Core Identities with strict separation:

- `#Account` is a first-class Core Identity in `tag-definitions.md` §1 with its own schema (`Account-ID::`, `Username::`, `URL::`, `Status::`) and prepositional relations (`Hosted-by::` → `#Software` / `#Organization`; `Held-by::` → `#Person` / `#Organization`; `Assigned-to::` → `#Person` / `#Organization` / `#Artificial Intelligence` / `#LLM Model`).
- `#Account` `Extends` `#Entity` (inherits Entity schema; specializes for tenant/credential state).
- `#Subscription`'s `Covers::` target restriction is expanded to include `#Account` and `#Organization` so contracts can express Enterprise coverage of tenants or entire legal entities.
- `Hosted-by::` (currently a generic "Any node" prepositional property in §5) is tightened to target `#Software` and `#Organization`, eliminating the loose target set and aligning the property with the noun cohort it semantically governs.
- `Belongs-to::` is reaffirmed as restricted to organizational ownership of facilities/assets (per ADR-0002 / ADR-0007); credential possession by persons MUST use `Held-by::` (a Deviation Property on `#Account`), NOT `Belongs-to::`.

**Consequences:**

- Future Core Identity schemas that introduce a new stateful edge between a Person and a Service must reify the edge as a junction node, not stack scalar properties on the host. This is a reinforcement of the ADR-0017 bifurcation pattern.
- The `#Subscription` `Covers::` semantic is now explicitly "what does this contract grant access to?" — covering a model (intelligence), a software surface, a tenant account, or an entire organization.
- `Hosted-by::` is no longer a catch-all prepositional; it has a specific semantic ("the platform or vendor hosting a service, deployment, or tenant account") and a tight target set.
- The Deviation Property pattern (`Held-by::`, `Assigned-to::` as optional-only-on-deviation) and the Implicit Default Custody rule are codified in §VI of this document. Query layers MUST implement the fallback: *if `Held-by::` is empty, treat as `[[Me]]` for aggregation*.
- The bifurcation prevents the most common PKM failure mode: a single `#Person` node accumulating dozens of `Username::` properties that lose their vendor binding the moment the second account arrives.

**Cross-references:** `tag-definitions.md` §1 (`#Account`, updated `#Subscription` `Covers::`); `tag-definitions.md` §5 (tightened `Hosted-by::`, new `Held-by::` and `Assigned-to::`); §VI "Deviation Properties and Implicit Default Custody"; ADR-0017 (Stateless vs. Stateful Edge Bifurcation); ADR-0002 / ADR-0007 (`Belongs-to::` semantic restriction).

---

### ADR-0021: The Null-Delta Syntactic Exemption (Clerical Correction Exemption from the Mutation Tax) (v26.3)

**Status:** Ratified

**Context:** The v26.3 Mutation Tax (Axiom #3, §VII.3) requires a formal `#Mutation` log for every edit to an `audited` node. The Field-Applicability Rule (§IX) carves out a lighter log for "narrative-only mutations like fixing a typo" — requiring only `Mutates::` and `Reason::` — but does not exempt such edits from the tax itself. Under real-world use, this creates an operational friction point: the transaction cost of basic data hygiene (correcting a misspelled word, fixing a broken URL, normalizing whitespace) is artificially inflated by the requirement to log each correction. Operators respond to this friction in one of three ways: (1) tolerate a degraded, typo-ridden database; (2) perform silent edits in violation of the tax; or (3) flood the ledger with zero-entropy entries that obscure higher-value semantic changes.

The categorical distinction is real. A typo correction has a net-zero semantic delta: it does not alter state, status, schema properties, relations, or assertions. Treating syntactic noise as semantically equivalent to state changes is a category error — it conflates the rendering of the map (orthography, formatting) with the content of the map (assertions, claims, outcomes). The Inception Exemption (§IX) already establishes the principle: where no change occurs, no tax is owed. Null-delta edits are a generalization of that principle from "no prior state" to "no semantic delta."

**Decision:** Edits classified as **clerical corrections** are exempt from the Mutation Tax and may be executed silently in-place on `audited` nodes. The exemption is narrow, the boundaries are precise, and the abuse vector is explicitly addressed by a dedicated audit.

A **clerical correction** is an edit that satisfies *all* of the following:

- Touches only spelling, punctuation, grammar, whitespace, link target URL formatting, or markdown visual formatting;
- Touches no schema property (`Status::`, `Deadline::`, `Monthly-Cost::`, `Outcome::`, `Validity::`, or any other property defined in `tag-definitions.md`);
- Alters no assertion of fact, conclusion, outcome, or evaluative judgment in the node's narrative content;
- Preserves the original meaning of the text after correction.

A **structural narrative shift** is the complement category: any edit that rewrites the actual outcome, conclusion, or stated fact of an event; alters evaluative judgments; or refines emphasis in a way that changes interpretation. Structural narrative shifts remain taxable under the existing protocol (§IX Field-Applicability Rule, with the lighter `Mutates::` + `Reason::` field set when no schema property is touched).

The two categories are disjoint. The decision introduces a clean bifurcation: silent clerical corrections vs. logged structural changes. The Field-Applicability Rule's lighter logging requirement remains in force for structural narrative shifts but no longer applies to clerical corrections.

**Rationale:** The exemption is grounded in three converging arguments:

1. **Information-theoretic.** A ledger flooded with zero-entropy events degrades the diagnostic utility of the behavioral telemetry the architecture exists to capture. High-value signals — project cancellations, scope changes, validity flips — become harder to surface when diluted by typo logs. Zero-delta events add no forensic information.
2. **Transaction-cost.** When the cost of legal compliance (logging a typo) is high relative to the value of the action, the operator either abandons the action or performs it illegally. Both outcomes are worse than the exemption. A legal, zero-tax pathway for syntactic edits preserves the authority of the tax on the categories that warrant it.
3. **Ashby's Law of Requisite Variety.** "Only variety can absorb variety." A binary rule ("all edits need logs") applied to a varied substrate (typos vs. state changes) cannot match the substrate's complexity. The governance rule must possess the internal variety to differentiate the categories it governs.

**Consequences:**

1. **Trade: prevention → detection.** The previous regime was *preventive*: silent edits on `audited` nodes were prohibited. The new regime is *detective*: silent edits are permitted within the narrow clerical-correction scope, and abuse is caught post-hoc by **Audit 8 (Null-Delta Abuse Check)** added to §XIII. The detection loss on the prevented category is partially recovered by Audit 8 sampling in-place edits and verifying they remain within scope. The operator acknowledges the trade explicitly: an "Updated" timestamp on an `audited` node is no longer a sufficient signal that the tax was paid; absence of a paired `#Mutation` log is no longer a violation in itself. Audit 8 is the new verification mechanism. The previous detection mechanism — querying the database `Updated` field for un-audited in-place edits — is no longer reliable; the new mechanism is content-based (does the edit touch a schema property or change meaning?).
2. **§VII.2 Host-Page Codification narrowed.** The codification at `manifesto.md:486` closes a loophole that would otherwise allow silent narrative rewriting on `audited` Entity pages. The new rule reopens a *narrow* version of that loophole — only for clerical corrections, not for structural narrative shifts. The Bicameral Scope Law's "loophole-closing" intent is preserved for semantic edits and relaxed for syntactic edits.
3. **Field-Applicability Rule superseded for clerical cases.** The rule at `manifesto.md:612` (typo → log with `Mutates::` + `Reason::`) is superseded for clerical corrections. The lighter logging pathway remains in force for non-clerical narrative changes (e.g., refining prose that changes emphasis or interpretation without altering schema properties).
4. **Audit 8 added.** §XIII gains a new audit sampling in-place edits to `audited` nodes and verifying the edits remain within the clerical-correction scope. False clerical classifications (semantic changes disguised as typos) trigger a retroactive `#Mutation` log per §IX, citing the false classification in `Reason::`. The Honor System framing (`manifesto.md:25-29`) motivates this audit explicitly: silent violations are useless data; documented violations are signal about operator behavior or rule fitness.
5. **Migration of legacy typo logs.** Pre-ADR-0021 `#Mutation` logs whose only purpose was to record a clerical correction may be deleted at the operator's discretion. The Anti-Erasure Law (§VII.1) does not apply to entries that, under the new rule, never required logging in the first place — the Anti-Erasure Law protects the chronological time stream and conceptual ledger, not zero-entropy clerical records. Operators who wish to preserve the historical record of their pre-reform discipline may retain them; operators who wish to clean the ledger may delete them. No guidance is imposed on the choice.
6. **Reframing of the Bicameral Scope Law posture.** The Bicameral Scope Law has always been an Honor System convention rather than a platform enforcement (per `manifesto.md:488`); the platform evaluates tags and properties strictly at the discrete Node level and outline depth is visual, not mechanical. The Host-Page Codification's preventive posture is therefore grounded in operator discipline, not platform mechanics. The clerical-correction exemption does not weaken the codification's semantic-protection intent — it only relaxes the orthographic-protection posture, which was always Honor-System in nature.
7. **Cross-document updates.** `AGENTS.md` §3a and `tag-definitions.md` `#Mutation` schema are updated to reflect the exemption. `examples.md` gains a worked illustration of the Null-Delta classification test.
8. **Generalization of the Inception Exemption.** The Inception Exemption (§IX) holds that "no prior state → no change → no tax." The Null-Delta Exemption generalizes this to "no semantic delta → no change → no tax." The two exemptions form a family: tax obligations attach only to *actual semantic change*, whether measured from inception or from prior state.

**Cross-references:** §VII.2 (Host-Page Codification, amended); §VII.3 (The Mutation Tax, amended); §IX (Field-Applicability Rule, superseded for clerical cases); §IX.X (The Null-Delta Syntactic Exemption, new subsection); §XIII (Audit 8: The Null-Delta Abuse Check, new); `AGENTS.md` §3a; `tag-definitions.md` `#Mutation`; `examples.md` (worked example).

---

**END OF MANIFEST v26.3**
