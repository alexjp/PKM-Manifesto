# Logseq DB Platform Implementation Notes

This document describes how to configure the Unified Graph Architecture (v26.3) within Logseq DB. These are **platform-specific implementation details** — the core architecture is platform-agnostic and defined in `manifesto.md`. Platform-specific Architecture Decision Records are contained in the second half of this document (starting at §15).

---

## 1. Honor System: Platform Enforcement

Logseq DB provides mechanical enforcement for:

- **Single-value constraints** — prevents multi-select on physics properties
- **Visual badge rendering** — property icons at end-of-block via `UI position` configuration
- **Case-sensitive tags** — `Closure` and `closure` are distinct tags with distinct pages

---

## 2. Class Definitions as Schema Registry

Logseq DB Class Definitions serve as the schema registry for physics and vocabulary. Properties defined in a Class Definition's `:build/properties` (physics) and `:build/class-properties` (vocabulary) are inherited by data nodes tagged with that class.

---

## 3. Physics Properties Configuration

### 3.1 Single-Value Property Setup

All five physics axes are configured as single-value text properties with `Multiple values: False`. This prevents conflicting values on the same axis. Single-value constraints are enforced at the **Class Property** level via `:build/properties` configuration on the Class Definition.

| Property           | Type                      | Multiple Values | UI Position  |
| :----------------- | :------------------------ | :-------------- | :----------- |
| `Thermodynamics::` | Property Choices (Single) | `False`         | End of block |
| `Epistemology::`   | Property Choices (Single) | `False`         | End of block |
| `Teleology::`      | Property Choices (Single) | `False`         | End of block |
| `Modality::`       | Property Choices (Single) | `False`         | End of block |
| `Topology::`       | Property Choices (Single) | `False`         | End of block |

### 3.2 Property Choices with Icons

Each property uses native Logseq Property Choices with configured icons. The icon row renders as a deterministic visual badge strip at end-of-block via `UI position: At the end of a block`.

| Property           | Choices (with Icons)                                                                     |
| :----------------- | :--------------------------------------------------------------------------------------- |
| `Thermodynamics::` | 🔒 `append-only`, 🚫 `immutable`, ✏️ `free-mutable`, ⚖️ `repeal-only`, ✅ `audited`      |
| `Epistemology::`   | 🔭 `objective`, 🧠 `subjective`, 🏗️ `syntactic`                                          |
| `Teleology::`      | ⏳ `terminal-decay`, 🔄 `cyclic-reset`, 💨 `ephemeral`, 🛡️ `defeasible`, ♾️ `persistent` |
| `Modality::`       | 🟢 `actual`, 🟡 `potential`                                                              |
| `Topology::`       | 📄 `page-native`, 🧱 `block-native`, 📅 `journal-native`, 🌐 `location-agnostic`         |

### 3.3 Entropy Ratchet via Choice Ordering

Order Property Choices from **lowest to highest entropy** within each axis. This creates a cognitive ratchet — a downward transition (e.g., `immutable` → `free-mutable`) requires deliberate retagging rather than a casual dropdown selection.

| Axis           | Low Entropy       | →               | →                           | High Entropy         |
| :------------- | :---------------- | :-------------- | :-------------------------- | :------------------- | ------------- |
| Thermodynamics | 🔒 append-only    | 🚫 immutable    | ⚖️ repeal-only / ✅ audited | ✏️ free-mutable      |
| Teleology      | ⏳ terminal-decay | 🔄 cyclic-reset | 💨 ephemeral                | 🛡️ defeasible        | ♾️ persistent |
| Epistemology   | 🔭 objective      | 🏗️ syntactic    | 🧠 subjective               |                      |
| Modality       | 🟡 potential      | 🟢 actual       |                             |                      |
| Topology       | 📄 page-native    | 🧱 block-native | 📅 journal-native           | 🌐 location-agnostic |

### 3.4 Visual Signaling (Badge Rendering)

Configure `UI position: At the end of a block` for visual badge rendering of physics properties. Property icons render as visual badges adjacent to floating tags when `UI position` is set to end-of-block.

### 3.5 Variant Properties (Deprecated)

Variant properties (`Thermodynamics Immutable::` + `Thermodynamics Append-Only::`) are **deprecated** due to collision risk — they can co-exist on the same node since they are separate properties. Single-axis property with choices is the canonical approach.

---

## 4. The Extends Cascade Problem

### 4.1 The Problem

Logseq DB's `Extends` (Parent Tags) cascades **all** properties from parent to child — both Tag Properties (schema) and Page Properties (physics). If a Core Identity were to `Extend` a Physics Profile like `.Meta/.physics.objective-actual-immutable`, the physics axes (`Thermodynamics::`, `Epistemology::`, etc.) would be available as editable fields on every data node. This pollutes the data layer and violates the principle that data nodes should not carry physics declarations.

### 4.2 Meta-Tagging Resolution

Meta-Tagging exploits Logseq DB's meta-modeling to bind physics without cascade. The Core Identity's **class definition page** is tagged with the Physics Profile, making the Core Identity an instance of the Profile. This inherits the Profile's Tag Properties (with restricted choices) as **Page Properties** on the class definition page — they define physics for the class without becoming Tag Properties that cascade to data nodes.

### 4.3 Procedure

| Step | Action                                                                                                                                                                                                                                                                                                                           | Mechanical Result                                                                                 |
| :--- | :------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | :------------------------------------------------------------------------------------------------ |
| 1    | Configure physics axes with restricted Property Choices on the Physics Profile (e.g., `.physics.objective-actual-immutable` hard-sets `Modality:: actual` and `Epistemology:: objective`, restricts `Thermodynamics::` to immutable bucket, `Teleology::` to `persistent`).                                                      | Makes restricted-choice axes available for inheritance by instances.                              |
| 2    | **Tag** the Core Identity's class definition page with the Physics Profile (e.g., tag `#Closure` page with `#.Meta/.physics.objective-actual-immutable`). **Crucial Guardrail:** The leading dot (`.`) in the physics profile namespace is strictly mandatory to anchor the Meta Sigil and ensure correct autocomplete grouping. | Core Identity becomes an instance, inheriting the restricted axes as its own **Page Properties**. |
| 3    | Select `Thermodynamics::`, `Teleology::`, `Topology::` values from the Profile's restricted choices (e.g., `Thermodynamics:: append-only`).                                                                                                                                                                                      | Binds the final physics profile to the class definition.                                          |
| 4    | Define schema vocabulary (e.g., `Outcome::`) as **Tag Properties** on the Core Identity class.                                                                                                                                                                                                                                   | Schema cascades to data nodes; physics axes do not.                                               |

### 4.4 Guardrails

- **Data nodes receive exactly one Core Tag.** Physics Profiles appear **only** on the class definition page — never on data nodes.
- Relational properties (e.g., Closes::, Mutates::) and optional inline modifiers (e.g., Located-in::, Member-of::) are inlined directly as :node properties on Core Identity Tag Properties. Aspect wrappers for relational linking are abolished. `Extends` is used only for Physics Profiles extending `.Meta`.
- Physics Profiles themselves still extend `.Meta` via `Extends`.
- **Cascade warning:** Because `Extends` cascades all properties, do NOT use it to link a Core Identity to a Physics Profile. This would propagate physics axes as editable fields on data nodes. Use Meta-Tagging instead.

**Cross-reference:** `manifesto.md` §III, ADR-0014 below.

---

## 5. Class Configuration Examples

### 5.1 Core Identity Class: Closure

**Class Definition (Schema):**

```
- Name: `Closure`
- Extends: `Type`
- :build/class-properties (Schema Vocabulary):
  - Outcome:: (Text, choices: success | approved | partial | moot | superseded | cancelled | rejected | failed)
  - Closes:: (Page, :node)
```

**Meta-Tagging (Physics Binding):**
Tag the `#Closure` page with `#.Meta/.physics.objective-actual-immutable`. This instantiates the Profile's physics axes as Page Properties on the `#Closure` page:

```
- #.Meta/.physics.objective-actual-immutable
  Thermodynamics:: 🔒 append-only
  Epistemology:: 🔭 objective
  Teleology:: ♾️ persistent
  Modality:: 🟢 actual
  Topology:: 📅 journal-native
```

These physics values remain Page Properties on the class definition page and do not cascade to `#Closure` data nodes.

### 5.2 Physics Profile Class: objective-actual-immutable

```
Class Definition:
- Name: `.physics.objective-actual-immutable`
- Extends: `.Meta`
- :build/properties (Physics Axes with restricted choices):
  - Modality:: 🟢 actual (hard-set)
  - Epistemology:: 🔭 objective (hard-set)
  - Thermodynamics:: 🔒 append-only | 🚫 immutable | ⚖️ repeal-only | ✅ audited (restricted)
  - Teleology:: ♾️ persistent (restricted)
  - Topology:: 📄 page-native | 🧱 block-native | 📅 journal-native | 🌐 location-agnostic (all values)
- (Zero Tag Properties — profiles carry only physics constraints, no schema)
```

### 5.3 Aspect Class: financial

```
Class Definition:
- Name: `financial`
- Extends: `Aspect`
- :build/class-properties (Schema Vocabulary):
  - Currency:: (Text)
  - Amount:: (Number)
- (No physics properties — aspects do not carry thermodynamics)
```

### 5.4 Closure Example

```markdown
- [timestamp] #Closure
  Closes:: [[Complete the car door repair]]
  Outcome:: success
```

### 5.5 Mutation Example

```markdown
- [timestamp] #Mutation
  Mutates:: [[My Daily Driver]]
  Property:: Mileage
  Before:: 12000
  After:: 12500
  Reason:: Oil change trip
```

---

## 6. The Bicameral Scope Law (Query Behavior)

The Bicameral Scope Law states that in a block-graph database, indentation is a declaration of ontological inheritance — a child block inherits the physics of its closest ancestral tag.

**Mechanical Caveat:** Logseq DB queries evaluate tags and properties strictly at the discrete Node level. Outline depth is _visual_, not a mechanical schema bond. The Bicameral Scope Law is an **operational convention** (Honor System discipline), not a database enforcement. Queries do not cascade physics or tag properties through outline nesting.

**Cross-reference:** `manifesto.md` §VII.2.

---

## 7. Tag-Scoped Page Uniqueness (Same-Name Pages)

Logseq DB supports tag-scoped page uniqueness: two distinct nodes can share the same title but carry different Core Tags (e.g., a Concept node and a File node). This is the canonical defense against the Chimera Ban when a single real-world entity possesses both a conceptual identity (the Map) and a physical byte representation (the Territory).

- The **Conceptual Node** holds epistemological metadata and is governed by `Teleology:: persistent`.
- The **Physical Node** holds thermodynamic/storage metadata and is governed by `Teleology:: ephemeral` or `audited`.

They are bridged relationally via the `Attaches::` linking property (see `tag-definitions.md` §8), preserving strict physical separation.

**Cross-reference:** `manifesto.md` §VII.2.

---

## 8. Property Namespace Bleed (Stateful Aspects)

When a node carries multiple stateful Aspect edges (e.g., `#insurance` and `#warranty`) that share generic scalar keys (e.g., `Premium::`, `Expiration::`), Logseq DB merges them into a single array on the host node, destroying the edge-to-state mapping.

**Mitigation:** Stateful edges that require independent scalar state must be reified as **junction nodes** (Core Identities) rather than stacked Aspects on a single host. See ADR-0017 below for the canonical edge bifurcation pattern.

**Cross-reference:** `manifesto.md` §VI, ADR-0017 below.

---

## 9. Bidirectional Bleed Mitigation

With edge semantics merged into aspects, tag-scoped bidirectional rendering remains a platform debt. The current mitigation is operational discipline — **disable bidirectional rendering globally**. No native platform fix is available as of v26.3.

Tag-scoped bidirectional rendering: Properties defined on a tag page (e.g., `Assisted-by::`, `Belongs-to::`) will render bidirectionally on all data nodes carrying that property. Mitigation:

- Use unique verb property names (`Closes::`, `Mutates::`, `Assisted-by::` instead of a generic `Target::`)
- Disable bidirectional rendering globally if the platform allows

Both `Belongs-to::` and `Member-of::` generate backlinks on `#Organization` pages because the platform lacks native tag-scoped bidirectional filtering. This creates UI noise where "Facilities Owned" and "Membership Branches" appear in a single backlinks list. Mandated mitigation — define custom queries or display templates on `#Organization` pages to separate these two link classes.

**Architectural basis:** The logical foundation for using unique verb property names (and rejecting generic `Target::` and passive-mirror properties) is codified in `manifesto.md` §VI "The Agency Principle (v26.3)" and ADR-0019. The **Strong Agency Bias** — placing the verb in the active present on the source node and forbidding passive mirrors on the target — is the architectural mechanism by which this document's bidirectional bleed mitigation is sustained. Operators must not create passive-mirror properties (e.g., `Produced-By::` to complement `Produces::`) to satisfy inverse-view use cases; the inverse view is rendered through Logseq DB Advanced Query (Datalog) or Table View traversal of the active edge.

**Cross-reference:** `manifesto.md` §II, §VI, ADR-0003 below, ADR-0019.

---

## 10. The Operator Layer (Native System Tags)

Raw cognition enters the system as untagged Raw Substrate on the Journal. To route, flag, or triage these blocks without polluting the graph's semantic taxonomy, the operator MUST use **Native System Tags** (The Operator Layer).

### The Mechanism

Use platform-native features like Node Comments (which implicitly apply the native `#Comment` system tag) to flag a block for future review.

### The Guardrail

Do NOT invent custom Aspect tags (e.g., `#sys-queued`, `#inbox`, `#triage`) or prefix-based taxonomies for personal workflow routing. Custom tags are strictly reserved for the Territory (context/relations). Using custom tags for operator workflow causes namespace creep and lexical collisions.

### The Pipeline

1. **Capture:** Type thought on Journal. Add a Node Comment (e.g., "Review later"). State: Null Physics.
2. **Triage:** Query native system tags (e.g., `(tags #Comment)`) to surface flagged blocks.
3. **Resolve:**
   - _Purge:_ Delete the block and the comment. (Legal under Raw Substrate Exemption).
   - _Promote:_ Delete the comment, apply a Title Case Core Identity (e.g., `#Action`, `#Note`). Physics instantly snap into place, and the node enters the Four-Stroke Engine.

**Cross-reference:** `manifesto.md` §VIII-A, ADR-0015 below.

---

## 11. Storage Constraints

Logseq DB enforces a **100MB Asset limit** for ingested files. This constraint shapes the Storage & Media Topology: media must be partitioned across four tiers (Conceptual Map, Volatile Territory, Permanent Territory, Native Internal) to respect platform limits and the Chimera Ban.

Small files may be ingested natively (promoting to Native Internal). Larger files must remain in external storage with volatile or permanent pointers.

**Cross-reference:** `manifesto.md` §XVIII.

---

## 12. Template Scope Limitation

Templates applied to tags insert content as the first child at page-top. They **cannot** modify properties on the host/tagged node itself. Templates are for body structure, not host configuration.

---

## 13. General Configuration Constraints

1. Tags are case-sensitive. `Closure` and `closure` are distinct. The Typographical Triad relies on this.
2. Aspects carry strictly scalar properties. `:node` linking properties are mechanically forbidden on Aspects to prevent Property Namespace Bleed; stateful relations must be reified as Junction Nodes per ADR-0017.
3. `#association/*` tags remain **[ARCHIVED]**. Existing nodes preserved; do NOT enable bidirectionality on archived tags. Do not create new instances.
4. Physics properties must use single-value text type with `Multiple values: False` to enforce mutual exclusion.
5. `Hide empty value` must be enabled on `Result::` (Text) to prevent UI clutter when no qualitative description is recorded. Property type locking is first-instantiation: configure `Efficacy::` as Property Choices and `Result::` as Text before adding them to the `#Execution` Class Definition.
6. Global property defaults are global per property name. Per-class defaults are set via `:build/properties` on the Class Definition.
7. Inheritance depth is measured by the class `Extends` chain (logical inheritance), not by lexical slash-counting of namespace path segments. The 2-level limit within `.codex` is operational guidance — the platform permits unbounded `Extends` chains.

---

## 14. Operational Templates and Datalog Queries

To operationalize the **Sunset Mandate** and ensure uniform logging compliance, use the following standardized templates and database queries within Logseq DB.

### 14.1 Standardized Block Templates

Configure these template blocks in Logseq DB to guarantee precise property structure and capitalization during daily operations:

**#Mutation Log Template:**

```markdown
- #Mutation
  Mutates:: [[<% current_page %>]]
  Property::
  Before::
  After::
  Reason::
```

**#Closure Log Template:**

```markdown
- #Closure
  Closes:: [[<% current_page %>]]
  Outcome:: success
```

### 14.2 The 1/8/15 Decay Triage Datalog Query

Deploy this native Datalog query in your daily sweep dashboard to pull all active, decaying nodes (`Teleology:: terminal-decay`) that have breached their **Tier 3 (Creation + 15 Days)** temporal anchor:

```clojure
[:find (pull ?b [*])
 :where
 [?b :block/tags "Action"]
 [?b :block/properties ?props]
 [(get ?props :Status) ?status]
 [(= ?status "doing")]
 [?b :block/created-at ?created]
 [(current-time) ?now]
 [(- ?now ?created) ?age-ms]
 [(> ?age-ms 1296000000)]] ; 15 days in milliseconds
```

---

## 15. AI Agent Note: Code Fence Convention

All `## Definition` blocks in legacy documents are wrapped in markdown code fences (` ``` `). This is intentional. These blocks are designed for copy-paste into Logseq DB tag pages, and rendering them as actual markdown headings would break the document's header hierarchy. **Do not remove the code fences.** They are a structural convention for portability, not a formatting error.

---

**END OF LOGSEQ PLATFORM NOTES**

---

## 16. Logseq DB Platform ADRs

Platform-specific Architecture Decision Records for the Unified Graph Architecture (v26.3). These ADRs document decisions influenced by Logseq DB's mechanical constraints.

**Status values:** Ratified · Exhausted · Open · Invalidated

---

### ADR-0003: Bidirectional Backlink Bleed Mitigation

**Status:** Ratified

**Context:** Both `Belongs-to::` and `Member-of::` generate backlinks on `#Organization` pages because the platform lacks native tag-scoped bidirectional filtering. This creates UI noise where "Facilities Owned" and "Membership Branches" appear in a single backlinks list.

**Decision:** Mandated mitigation — define custom queries or display templates on `#Organization` pages to separate these two link classes.

**Consequences:** No platform-level mitigation exists as of this writing. This remains an open operational vector requiring manual query discipline. The logical basis for this operational discipline is codified in `manifesto.md` §VI "The Agency Principle (v26.3)" and ADR-0019 — the **Strong Agency Bias** mandates active-tense verb properties on the source node and prohibits passive-mirror properties on the target, so the platform never has two edges to render bidirectionally.

**Cross-reference:** §9 above.

---

### ADR-0013: Universal Aspect-Wrapping for Node Relations

**Status:** Invalidated

**Context:** The `Target::` universal property was inconsistently applied across five Core Identities. Direct `:node` Tag Properties on Core Identities were presumed to create bidirectional UI bleed and violate the Unified Aspect Doctrine.

**Decision:** The universal Aspect-wrapping mandate was experimentally validated and found to be **mechanically redundant** for DRY schema inheritance and Type Enforcement:

- **DRY is handled globally:** Properties are first-class global pages. Configuring a property (e.g., `Located-In::`) once globally applies its type and restrictions universally. Aspect `Extends` only acts as a visibility template, not a schema inheritance mechanism.
- **Type Enforcement is global:** `Specify node tags` restrictions apply to the property page itself, regardless of whether the property is injected via Aspect inheritance or direct Tag Properties.
- **Aspect-wrapping is a syntactic discipline:** The real purpose is grammatical purity — preventing generic `Target::` properties and maintaining lexical separation per the Typographical Triad. It is an _ontological speedbump_, not a mechanical database requirement.

**Consequences:** Aspect-wrapping for stateless relations is **abolished**. ADR-0017 provides the canonical edge bifurcation pattern: direct `:node` Tag Properties for stateless edges, reified junction nodes for stateful edges. The "grammatical purity" argument for aspect-wrapping was mechanically redundant — global property-level type enforcement and DRY schema inheritance handle both concerns without wrapper indirection. The historical wrapping pattern is retained in `manifesto.md` §VI as a do-not-use reference only.

**Cross-reference:** §13 above.

---

### ADR-0014: Extends-to-Profile Cascade Divergence

**Status:** Ratified

**Context:** The platform's `Extends` mechanism cascades both Tag Properties and Page Properties to all descendant data nodes. Since Physics Profiles carry physics axes as Tag Properties, using `Extends` to link a Core Identity to a Physics Profile propagates editable physics fields onto every data node — polluting the data layer.

**Decision:** Core Identity pages are **tagged** with the Physics Profile (Meta-Tagging), not extended via `Extends`. The tagging mechanics work as follows:

| Step | Action                                                                                                                                                   | Mechanical Result                                                                                 |
| :--- | :------------------------------------------------------------------------------------------------------------------------------------------------------- | :------------------------------------------------------------------------------------------------ |
| 1    | Configure physics axes (`Modality::`, `Epistemology::`, etc.) as **Tag Properties** on the Physics Profile (e.g., `.physics.subjective-actual-mutable`). | Makes restricted-choice axes available for inheritance by instances.                              |
| 2    | **Tag** the Core Identity's class definition page (e.g., `#Diary`) with the Physics Profile.                                                             | Core Identity becomes an instance, inheriting the restricted axes as its own **Page Properties**. |
| 3    | Select `Thermodynamics::`, `Teleology::`, `Topology::` values from the Profile's restricted choices.                                                     | Binds the final physics profile to the class definition.                                          |
| 4    | Define schema vocabulary as **Tag Properties** on the Core Identity.                                                                                     | Schema cascades to data nodes; physics does not.                                                  |

**Preserved invariants:**

- Single Leaf Tag (§II) — data nodes still receive exactly one Core Tag.
- Physics Profiles remain invisible on data nodes (§II).
- `Extends` remains the mechanism for schema inheritance from Aspect classes.

**Consequences:** Physics are bound via FP Composition (Meta-Tagging), not OOP inheritance. Data nodes inherit schema only; physics remain on class definition pages.

**Cross-reference:** §4 above.

---

### ADR-0015: Operator Layer & Raw Substrate

**Status:** Ratified

**Context:** The system initially lacked a layer for the human operator's ephemeral workflow (triage, routing, inboxing), leading to proposals for custom routing tags (e.g., `#sys-queued`, `#inbox`) or prefix-based taxonomies (`#cap-`, `#mod-`).

**Decision:** Rejected. Prefixes and custom routing tags violate the flat, ontological nature of the Typographical Triad and cause semantic pollution. The ratified architecture:

1. **Raw Substrate:** Untagged journal blocks possess Null Physics and are exempt from thermodynamic laws.
2. **The Operator Layer:** Personal workflow routing is delegated exclusively to platform-native system tags (e.g., Node Comments / `#Comment`). This keeps the custom tag registry strictly reserved for the Machine, the Map, and the Territory.

**Consequences:** Custom tags are reserved exclusively for the Machine, the Map, and the Territory. Operator workflow routing uses only platform-native features.

**Cross-reference:** §10 above.

---

### ADR-0016: [Reserved]

**Status:** Reserved

**Context:** This ADR slot was reserved to maintain sequential numbering between ADR-0015 (Operator Layer & Raw Substrate) and ADR-0017 (Stateless vs. Stateful Edge Bifurcation). The numbering gap reflects the v26.2 → v26.3 transition; no decision was associated with this slot.

**Decision:** No decision. Slot reserved for future use. Future platform-specific decisions may claim this slot.

**Consequences:** None.

**Cross-reference:** None.

---

### ADR-0017: Stateless vs. Stateful Edge Bifurcation

**Status:** Ratified

**Context:** ADR-0013 (Universal Aspect-Wrapping) was invalidated as mechanically redundant for DRY and Type-Safety. However, the platform's property model creates a new constraint: when multiple stateful Aspects share scalar keys on a single host node, the platform merges them into arrays, destroying edge-to-state mapping (Property Namespace Bleed). Graph Theory and Functional Programming both mandate Edge Reification (Associative Entities / Tuples) when an edge requires state, to prevent property collisions and preserve type safety.

**Decision:** Edges are bifurcated into two canonical patterns:

| Edge Type     | Mechanical Pattern                                               | Example                                                                     |
| :------------ | :--------------------------------------------------------------- | :-------------------------------------------------------------------------- |
| **Stateless** | Direct `:node` Tag Property on Core Identity                     | `Located-in:: [[NYC]]` on `#Facility`                                       |
| **Stateful**  | Reified Junction Node (Core Identity) carrying edge scalar state | `#Insurance` node with `Premium::`, `Expiration::`, `Insures:: [[Vehicle]]` |

**Stateless edges** carry no scalar state beyond the link itself. They are expressed as direct `:node` properties on the Core Identity. No Aspect wrapper is mechanically required.

**Stateful edges** carry scalar properties (dates, amounts, text) that belong to the edge, not to either endpoint. These must be reified as Core Identity nodes (junction nodes) to preserve edge-to-state mapping and prevent Property Namespace Bleed.

**Validation:** This pattern is validated by the existing `#Facility` model (ADR-0001, ADR-0005): a Facility is a junction node carrying intrinsic properties (`Phone::`, `Hours::`) that belong to the Facility–Organization edge, not to either endpoint alone.

**Consequences:**

- Operators must classify each relation as stateless or stateful before modeling.
- Stateful relations that cannot be reified (due to platform constraints) carry a Property Namespace Bleed risk — document this as technical debt.
- The underlying platform is fundamentally an EAV engine, but Core Identities enforce explicit nouns over duck-typed generics.

**Cross-reference:** §8 above.

---

### ADR-0018: Automated Linter & Operational Sweep Protocols

**Status:** Ratified

**Context:** While the thermodynamic matrix (v26.3) establishes strict constraints, the underlying platform (Logseq DB alpha) lacks native mechanical enforcement. Operating on a pure honor system exposes the graph to cognitive leakage, accidental deletions, and decay necrosis.

**Decision:** Establish a programmatically assisted verification and sweep protocol using the Logseq CLI and AI tools. The validation loop is structured around four pillars:

1. **Linter Runtime:** A local CLI script parses SQLite/Datalog transactions programmatically, generating structured anomaly reports.
2. **Violation Sweep Loop:** When a thermodynamic violation is detected (such as editing an audited node without a mutation log), the linter appends a high-priority warning checklist block directly onto today's Daily Journal page, requiring manual operator sweep resolution.
3. **Stateless-to-Stateful Transition:** Standardize on strict Junction Node reification accompanied by a formal `#Mutation` log to deprecate and clear the outdated stateless property from the parent node.
4. **Automated Temporal Sweep:** The temporal sweep tool runs daily on initialization via the Logseq CLI, automatically injecting a checklist of expired, decaying nodes under a dedicated `[Temporal Necrosis Sweep]` block at the top of today's Daily Journal page, which the operator must resolve or reschedule before starting new kinetic tasks.

**Consequences:**

- The "Honor System" is reinforced with active machine-assisted alerts.
- Data morphology transitions (stateless-to-stateful) are strictly auditable, preventing silent historical retcons.
- Expired intents are aggressively cleared daily, maintaining low-entropy graph integrity.

**Cross-reference:** `manifesto.md` §VIII-A, §XIII, §XIV.

---

**END OF LOGSEQ PLATFORM ADRs**
