# Tag Definitions — Canonical Reference

**Purpose:** This document is the canonical implementation of the Manifest. It defines every tag in the Unified Graph Architecture — its name, definition, role, schema properties, physics, and lifecycle rules.

**Status:** Derived from `manifesto.md` (v26.3) — the theory. This is the implementation.

---

## 1. Core Identity Tags (Title Case)

**Physics Binding Note:** All Core Identities bind physics via Meta-Tagging on the tag page (e.g., tag `#Closure` with `#.Meta/.physics.objective-actual-immutable`). Do NOT use `Extends` to link a Core Identity to a Physics Profile — this cascades physics axes onto data nodes. See `logseq-db-platform.md` §4.3 for the full procedure.

### #Closure

**Definition:** Records the termination of an intent-bearing node. Closure is strictly objective — it records what happened, not what you felt about it.

**Role:** Forensic record of termination. Preserves the history of abandonment, fulfillment, and expiration.

**Schema Properties:**
| Property | Type | Purpose |
| :------- | :--- | :------ |
| `Closes::` | `:node` | Link to terminated node |
| `Outcome::` | Property Choices (Single) | Resolution state — see Closure Taxonomy below |

**Closure Taxonomy (Outcome values):**
| Value | Description |
| :---- | :---------- |
| `success` | Successfully completed |
| `approved` | Formally ratified |
| `partial` | Incomplete but accepted |
| `moot` | No longer relevant to decide |
| `superseded` | Replaced by better method |
| `cancelled` | Operator chose to stop before completion |
| `rejected` | Formally declined |
| `failed` | Attempted but could not complete |

> **Note:** Previous values `abandoned`, `blocked`, `dead` are retired. `Cancelled` subsumes `abandoned`. `Rejected` and `Moot` subsume `dead`. `Blocked` is no longer a terminal state; use `Status:: blocked` on the active node instead.

**Physics Profile:** `.Meta/.physics.objective-actual-immutable`

**Physics:** `Teleology:: persistent`, `Thermodynamics:: append-only`, `Topology:: journal-native`, `Epistemology:: objective`

**Engine Alignment:** Stroke 4: Calibration / Foreclosure.

**Trigger Condition:** An intent-bearing node (Action, Project, Goal, Inquiry) is fulfilled, abandoned, expired, or formally rejected.

**Dual-Role:** `#Closure` serves two distinct semantic roles depending on the target's physics:

- **Audit Discharge** (target is `audited`, e.g., `#Entity`, `#Goal`, `#Project`): The Closure discharges the Mutation Tax for the `Status::` flip. No separate `#Mutation` is required for the terminal status transition.
- **Terminal Record** (target is `free-mutable`, e.g., `#Operation`, `#Routine` on terminal iteration): The Closure documents the terminal state transition as an append-only forensic marker. No tax is owed because the target is `free-mutable`; the Closure exists for time-stream recall, not tax relief.

The on-page artifact is identical in both cases. The semantic role is recorded in `Reason::` (e.g., "audit discharge for Goal ratification" vs. "terminal record for completed Operation").

**Differential Boundary:** DO NOT use for physical effort expended (use `#Execution`). DO NOT use for subjective feelings about the outcome (use `#Assessment`). DO NOT use for active ongoing work (use `#Action` or `#Operation`).

---

### #Execution

**Definition:** Records physical or cognitive effort expended. Documents the structured state of work performed.

**Role:** Append-only record of caloric expenditure. The ledger of what the body or system actually did.

**Schema Properties:**
| Property | Type | Configuration | Purpose |
| :------- | :--- | :------------ | :------ |
| `Efficacy::` | Property Choices (Single) | `complete`, `partial`, `failed`, `aborted` | Structured state of physical effort |
| `Result::` | Text | `Hide empty value` enabled | Qualitative free-text description of the event |
| `Metrics::` | Text | — | Quantitative measurement of the effort |
| `Duration in Minutes::` | Number | — | Time spent on the effort |

> **Guardrail:** Do not use `success`, `cancelled`, or `rejected` for `Efficacy::` — those are reserved for Closure's `Outcome::`.

**Physics Profile:** `.Meta/.physics.objective-actual-immutable`

**Physics:** `Teleology:: persistent`, `Thermodynamics:: append-only`, `Topology:: block-native`, `Epistemology:: objective`

**Engine Alignment:** Stroke 3: Execution (Kinetic Ledger).

**Trigger Condition:** Physical or cognitive effort has been expended. Caloric burn occurred.

**Differential Boundary:** DO NOT use for intent resolution or task completion status (use `#Closure`). DO NOT use for un-executed plans or tasks (use `#Action` or `#Operation`). DO NOT use for subjective reflections on the work (use `#Assessment`).

---

### #Mutation

**Definition:** Formal log documenting a change to an audited or immutable node. Captures the delta between before and after.

**Role:** Mutation tax record. Preserves forensic integrity when the map must change.

**Schema Properties:**
| Property | Type | Required | Purpose |
| :------- | :--- | :------- | :------ |
| `Mutates::` | `:node` | ✅ | Link to node being mutated |
| `Reason::` | Text | ✅ | Why the change was made |
| `Property::` | Text | When applicable | Which property changed (required for property-value mutations; omit for non-clerical narrative changes) |
| `Before::` | Text | When applicable | Previous value (required for property-value mutations; omit for non-clerical narrative changes) |
| `After::` | Text | When applicable | New value (required for property-value mutations; omit for non-clerical narrative changes) |

**Physics Profile:** `.Meta/.physics.objective-actual-immutable`

**Physics:** `Teleology:: persistent`, `Thermodynamics:: append-only`, `Topology:: journal-native`, `Epistemology:: objective`

**Engine Alignment:** Thermodynamic Governance (Map Correction).

**Trigger Condition:** An `audited` node's historical data must be corrected or updated. For existential repeal of a `repeal-only` node (revoking a law or domain), use `#Retraction` instead.

**Differential Boundary:** DO NOT use for updating `free-mutable` nodes (edit them directly). DO NOT use for recording physical work (use `#Execution`). DO NOT use for changing a task's status (use `#Closure` or update `Status::` directly if mutable).

**Clerical Correction Exemption (v26.3):** A `#Mutation` log is **not** required for clerical corrections — edits that alter only spelling, punctuation, grammar, whitespace, link target URL formatting, or markdown visual formatting, touch no schema property, and preserve the original meaning. Such edits may be executed silently in-place on `audited` nodes per the Null-Delta Syntactic Exemption (ADR-0021, `manifesto.md` §IX.X). Non-clerical narrative changes (refining prose that alters emphasis, tone, or interpretation without touching schema properties) still require a `#Mutation` log with `Mutates::` + `Reason::` per the Field-Applicability Rule. Abuse of the exemption is detected by Audit 8 (Null-Delta Abuse Check).

---

### #Person

**Definition:** Represents a human individual. A persistent entity with biographical properties.

**Role:** Objective entity record for individuals within the graph.

**Schema Properties:**
| Property | Type |
| :------- | :--- |
| `Name::` | Text |
| `Birth-Date::` | Date |
| `Contact::` | Text (many) |
| `Email::` | Text (many) |

**Physics Profile:** `.Meta/.physics.objective-actual-mutable`

**Physics:** `Teleology:: persistent`, `Thermodynamics:: audited`, `Topology:: page-native`, `Epistemology:: objective`

---

### #Goal

**Definition:** A high-level target or objective. Serves as an anchor for intent-bearing nodes.

**Role:** Teleological anchor. Defines the destination that projects and operations serve.

**Schema Properties:**
| Property | Type |
| :------- | :--- |
| `Anchors::` | `:node` |
| `Deadline::` | Date |
| `Status::` | Property Choices |

**Physics Profile:** `.Meta/.physics.objective-actual-mutable`

**Physics:** `Teleology:: persistent`, `Thermodynamics:: audited`, `Topology:: page-native`, `Epistemology:: objective`

**Audit Discharge:** Anchor changes (`Anchors::`) and deadline extensions (`Deadline::`) require a `#Mutation` log. `Status::` flips are discharged by `#Closure` (terminal), `#Execution` (intermediate progress), or `#Decision` (volitional shift) per §IX.

---

### #Project

**Definition:** A structured container for decomposing complex intent into atomic operations.

**Role:** Work decomposition container. Bridges high-level goals with executable operations.

**Schema Properties:**
| Property | Type |
| :------- | :--- |
| `Deadline::` | Date |
| `Status::` | Property Choices |

**Recommended Relations:**
| Property | Type | Purpose |
| :------- | :--- | :------ |
| `Delivers::` | `:node` | Goal or Initiative the project delivers |
| `Persona::` | `:node` | Director identity adopted for this project (recommended at Inception) |

**Physics Profile:** `.Meta/.physics.objective-actual-mutable`

**Physics:** `Teleology:: persistent`, `Thermodynamics:: audited`, `Topology:: location-agnostic`, `Epistemology:: objective`

**Audit Discharge:** Scope changes (`Delivers::`, `Deadline::`) require a `#Mutation` log. `Status::` flips are discharged by `#Closure` (terminal), `#Execution` (intermediate progress), or `#Decision` (volitional shift) per §IX. Changes to `Persona::` on an existing Project also require a `#Mutation` log (or `#Decision` if the change is volitional). Setting `Persona::` at Inception is encouraged but not schema-mandatory; absence does not invalidate the project.

**Engine Alignment:** Stroke 1: Inception (Container).

**Trigger Condition:** A structured container for decomposing complex intent into atomic operations.

**Differential Boundary:** DO NOT use for a single atomic task (use `#Action`). DO NOT use for high-level strategic intent spanning multiple projects (use `#Initiative` or `#Goal`).

---

### #Action

**Definition:** An atomic unit of intent. A single executable task.

**Role:** Minimal intent-bearing unit. The smallest actionable node in the kinetic layer.

**Schema Properties:**
| Property | Type |
| :------- | :--- |
| `Context::` | Text |
| `Status::` | Property Choices |

**Recommended Relations:**
| Property | Type |
| :------- | :--- |
| `Advances::` | `:node` |

**Physics Profile:** `.Meta/.physics.objective-actual-mutable`

**Physics:** `Teleology:: terminal-decay`, `Thermodynamics:: free-mutable`, `Topology:: block-native`, `Epistemology:: objective`

**Engine Alignment:** Stroke 1: Inception (Kinetic).

**Trigger Condition:** A single, atomic, executable unit of intent is born.

**Differential Boundary:** DO NOT use for complex multi-step containers (use `#Project`). DO NOT use for registered formal operations requiring strict closure (use `#Operation`). DO NOT use for physical effort already spent (use `#Execution`).

---

### #Persona

**Definition:** A director identity or role adopted during a project. Defines perspective and authority.

**Role:** Operational identity. Assigns a lens through which work is governed.

**Schema Properties:**
| Property | Type |
| :------- | :--- |
| `Role::` | Text |
| `Description::` | Text |

**Physics Profile:** `.Meta/.physics.subjective-actual-mutable`

**Physics:** `Teleology:: persistent`, `Thermodynamics:: repeal-only`, `Topology:: page-native`, `Epistemology:: subjective`

---

### #Axiom

**Definition:** A ratified law or first principle. Derived from validated theory, never assumed.

**Role:** Canonical knowledge artifact. The highest-confidence statement in the graph.

**Schema Properties:**
| Property | Type |
| :------- | :--- |
| `Statement::` | Text |
| `Derived-From::` | `:node` |

**Physics Profile:** `.Meta/.physics.objective-actual-immutable`

**Physics:** `Teleology:: persistent`, `Thermodynamics:: immutable`, `Topology:: page-native`, `Epistemology:: objective`

---

### #Directive

**Definition:** A rule that governs behavior. A binding operational command.

**Role:** Operational law. Constrains action within defined boundaries.

**Schema Properties:**
| Property | Type |
| :------- | :--- |
| `Rule::` | Text |
| `Applies-To::` | `:node` |

**Physics Profile:** `.Meta/.physics.subjective-actual-immutable`

**Physics:** `Teleology:: persistent`, `Thermodynamics:: repeal-only`, `Topology:: page-native`, `Epistemology:: subjective`

---

### #Lens

**Definition:** A filtering perspective or priority framework. Shapes how information is interpreted.

**Role:** Cognitive filter. Defines what matters and what does not.

**Schema Properties:**
| Property | Type |
| :------- | :--- |
| `Filter::` | Text |
| `Priority::` | Text |

**Physics Profile:** `.Meta/.physics.subjective-actual-immutable`

**Physics:** `Teleology:: persistent`, `Thermodynamics:: repeal-only`, `Topology:: page-native`, `Epistemology:: subjective`

---

### #Assessment

**Definition:** Subjective reasoning about a situation, abandonment, supersession, or failure.

**Role:** Subjective complement to objective closure. Records what you felt; closure records what happened.

**Schema Properties:**
| Property | Type | Purpose |
| :------- | :--- | :------ |
| `Sentiment::` | Property Choices (many) | Emotional valence of the assessment |
| `Confidence::` | Property Choices (single) | Confidence level in the assessment |
| `Rationale::` | Text | Reasoning behind the assessment |

**Recommended Relations:**
| Property | Type | Purpose |
| :------- | :--- | :------ |
| `Evaluates::` | `:node` | Link to node being assessed |

**Physics Profile:** `.Meta/.physics.subjective-actual-immutable`

**Physics:** `Teleology:: persistent`, `Thermodynamics:: append-only`, `Topology:: block-native`, `Epistemology:: subjective`

**Engine Alignment:** Stroke 4: Calibration (Subjective).

**Trigger Condition:** Subjective reasoning, emotional valence, or evaluation regarding a situation, failure, abandonment, or outcome.

**Differential Boundary:** DO NOT use for objective resolution facts (use `#Closure`). DO NOT use for raw, unstructured immediate feelings (use `#Impression`). DO NOT use for general thoughts (use `#Note`).

---

### #Decision

**Definition:** A formal declaration of a conclusion or new law. Ratifies reasoning into operational truth.

**Role:** Governance artifact. Transforms deliberation into binding state.

**Schema Properties:**
| Property | Type |
| :------- | :--- |
| `Outcome::` | Text |
| `Rationale::` | Text |

**Recommended Relations:**
| Property | Type |
| :------- | :--- |
| `Decides::` | `:node` |

**Physics Profile:** `.Meta/.physics.objective-actual-immutable`

**Physics:** `Teleology:: persistent`, `Thermodynamics:: repeal-only`, `Topology:: block-native`, `Epistemology:: objective`

**Engine Alignment:** Governance / Foreclosure.

**Trigger Condition:** A formal declaration of a conclusion or new law that ratifies reasoning into operational truth.

**Differential Boundary:** DO NOT use for subjective feelings about a choice (use `#Assessment`). DO NOT use for the physical execution of the choice (use `#Execution`).

**Repeal Pathway Distinction:**
- **Volitional repeal (operator choice):** Use `#Decision` with `Outcome:: repealed`. Triggers when the operator decides to revoke a repeal-only node (`#Codex`, `#Directive`, `#Lens`, `#Persona`, `#Domain`, `#Manifesto`). Records *why you chose to act*.
- **Epistemic invalidation (external discovery):** Use `#Retraction`. Triggers when new information from the world proves the rule's premise false. Records *what proved it wrong*.

**Cross-reference:** `#Retraction` Differential Boundary below.

---

### #Facility

**Definition:** A physical branch or location belonging to an organization. Carries intrinsic properties — not an anonymous junction.

**Role:** Objective entity record for physical places of business. Resolves the Chimera Ban by separating physical attributes from conceptual brand and geographic anchor.

**Schema Properties:**
| Property | Type | Purpose |
| :------- | :--- | :------ |
| `Phone::` | Text | Contact number for the branch |
| `Hours::` | Text | Operating hours for the branch |
| `Address::` | Text | Physical address of the branch |

**Physics Profile:** `.Meta/.physics.objective-actual-mutable`

**Physics:** `Teleology:: persistent`, `Thermodynamics:: audited`, `Topology:: page-native`, `Epistemology:: objective`

---

### #Inquiry

**Definition:** A question requiring resolution. A pending epistemic gap.

**Role:** Epistemic placeholder. Registers a question that demands an answer or foreclosure.

**Schema Properties:**
| Property | Type |
| :------- | :--- |
| `Question::` | Text |
| `Deadline::` | Date |
| `Status::` | Property Choices |

**Physics Profile:** `.Meta/.physics.objective-potential-mutable`

**Physics:** `Teleology:: defeasible`, `Thermodynamics:: audited`, `Topology:: block-native`, `Epistemology:: objective`

---

### #Hypothesis

**Definition:** A testable prediction. A candidate truth awaiting validation.

**Role:** Scientific claim. Proposes a falsifiable relationship between variables.

**Schema Properties:**
| Property | Type |
| :------- | :--- |
| `Prediction::` | Text |
| `Validity::` | Property Choices (Single) |

**Physics Profile:** `.Meta/.physics.objective-potential-mutable`

**Physics:** `Teleology:: defeasible`, `Thermodynamics:: audited`, `Topology:: block-native`, `Epistemology:: objective`

**Engine Alignment:** Epistemic Engine: Synthesize (Defeasible).

**Trigger Condition:** A testable prediction or candidate truth awaiting validation/falsification.

**Differential Boundary:** DO NOT use for a validated, proven framework (use `#Theory` or `#Axiom`). DO NOT use for a practical rule of thumb (use `#Heuristic`).

---

### #Initiative

**Definition:** A high-level strategic intent. A complex goal decomposed into projects.

**Role:** Strategic container. Anchors the top of the work decomposition hierarchy.

**Physics Profile:** `.Meta/.physics.objective-actual-mutable`

**Physics:** `Teleology:: terminal-decay`, `Thermodynamics:: audited`, `Topology:: page-native`, `Epistemology:: objective`

**Audit Discharge:** As an `audited` container, structural changes require a `#Mutation` log. Termination is exclusively via `#Closure` log (no `Status::` property). Decay per §XI Tiered Sunset Protocol requires `#Closure` upon expiry.

---

### #Operation

**Definition:** An atomic, registered intent to perform work. The executable unit in the Four-Stroke Engine.

**Role:** Registered intent. The smallest node in the kinetic layer that requires formal closure.

**Schema Properties:**
| Property | Type |
| :------- | :--- |
| `Status::` | Property Choices |

**Recommended Relations:**
| Property | Type |
| :------- | :--- |
| `Advances::` | `:node` |

**Physics Profile:** `.Meta/.physics.objective-actual-mutable`

**Physics:** `Teleology:: terminal-decay`, `Thermodynamics:: free-mutable`, `Topology:: block-native`, `Epistemology:: objective`

**Engine Alignment:** Stroke 1: Inception (Formal Kinetic).

**Trigger Condition:** An atomic, registered intent to perform work that strictly requires formal `#Closure` upon completion or failure.

**Differential Boundary:** DO NOT use for casual, unregistered ad-hoc tasks (use `#Action`). DO NOT use for recurring cyclic tasks (use `#Routine`). DO NOT use for the work itself (use `#Execution`).

---

### #Routine

**Definition:** A recurring operation. A cyclic-reset node that repeats on a schedule.

**Role:** Iterative intent. Exempt from terminal necrosis via the cyclic-reset exception.

**Physics Profile:** `.Meta/.physics.objective-actual-mutable`

**Physics:** `Teleology:: cyclic-reset`, `Thermodynamics:: audited`, `Topology:: block-native`, `Epistemology:: objective`

**Engine Alignment:** Kinetic Engine: Cyclic Execution.

**Trigger Condition:** A recurring task or operation that repeats on a schedule and undergoes iterative reset.

**Differential Boundary:** DO NOT use for one-off tasks (use `#Operation`). DO NOT use for recurring events that do not require formal closure tracking (use native Journal recurrence or `#Note`).

---

### #Diary

**Definition:** A subjective, append-only record of personal experience. A free note on the chronological substrate.

**Role:** Subjective journal. Captures personal narrative without objective truth claims.

**Physics Profile:** `.Meta/.physics.subjective-actual-immutable`

**Physics:** `Teleology:: persistent`, `Thermodynamics:: append-only`, `Topology:: journal-native`, `Epistemology:: subjective`

**Engine Alignment:** Subjective Journal (Chronological Substrate).

**Trigger Condition:** A subjective, append-only record of personal experience tied to a specific chronological date.

**Differential Boundary:** DO NOT use for location-agnostic thoughts (use `#Note`). DO NOT use for objective historical records or ledger entries (use `#Ledger` or `#Execution`).

---

### #Note

**Definition:** A free-form subjective thought. Carries no objective truth claim.

**Role:** Flexible capture. The catch-all for subjective cognition.

**Physics Profile:** `.Meta/.physics.subjective-actual-mutable`

**Physics:** `Teleology:: ephemeral`, `Thermodynamics:: free-mutable`, `Topology:: location-agnostic`, `Epistemology:: subjective`

**Engine Alignment:** Flexible Capture (Subjective Cognition).

**Trigger Condition:** A free-form, location-agnostic subjective thought, idea, or reference.

**Differential Boundary:** DO NOT use for chronological personal narratives tied to a specific day (use `#Diary`). DO NOT use for subjective evaluations of a specific node's failure or outcome (use `#Assessment`). DO NOT use for objective facts (use `#Observation` or `#Entity`).

---

### #Entity

**Definition:** An objective, persistent thing in the world. A noun that exists independently of the observer.

**Role:** Objective anchor. The stable reference point for all material reality tracking.

**Physics Profile:** `.Meta/.physics.objective-actual-immutable`

**Physics:** `Teleology:: persistent`, `Thermodynamics:: audited`, `Topology:: page-native`, `Epistemology:: objective`

---

### #Codex

**Definition:** A self-imposed operational law. The binding constitution of graph behavior.

**Role:** Subjective law. Cannot be altered to accommodate friction; requires public repeal.

**Physics Profile:** `.Meta/.physics.subjective-actual-immutable`

**Physics:** `Teleology:: persistent`, `Thermodynamics:: repeal-only`, `Topology:: page-native`, `Epistemology:: subjective`

---

### #Synthesis

**Definition:** A ratification entry that validates a theory into operational truth.

**Role:** Integration artifact. Connects hypothesis validation to axiom creation. As an audit discharge mechanism (per §IX), records the ratification event for `Validity::` reaching `ratified` on an audited Theory or Hypothesis.

**Physics Profile:** `.Meta/.physics.objective-actual-immutable`

**Physics:** `Teleology:: persistent`, `Thermodynamics:: append-only`, `Topology:: block-native`, `Epistemology:: objective`

> **v26.3 Update:** Thermodynamics changed from `immutable` to `append-only`. A Theory may be re-synthesized as new evidence accumulates; multiple `#Synthesis` events can be appended to the same target over time. The `append-only` profile correctly models this as a logged time series rather than a single final statement.

---

### #Theory

**Definition:** A candidate framework of understanding. Subject to operator-check decay on a 30-day cycle.

**Role:** Epistemic framework. A structured model awaiting ratification or falsification.

**Schema Properties:**
| Property | Type |
| :------- | :--- |
| `Validity::` | Property Choices (Single) |

**Physics Profile:** `.Meta/.physics.objective-potential-mutable`

**Physics:** `Teleology:: defeasible`, `Thermodynamics:: free-mutable`, `Topology:: page-native`, `Epistemology:: objective`

---

### #Domain

**Definition:** A persistent syntactic boundary. Never decays.

**Role:** Structural fabric. Partitions the graph into stable conceptual territories.

**Physics Profile:** `.Meta/.physics.objective-actual-immutable`

**Physics:** `Teleology:: persistent`, `Thermodynamics:: repeal-only`, `Topology:: page-native`, `Epistemology:: syntactic`

---

### #Organization

**Definition:** A brand, company, or institution. The conceptual entity behind facilities.

**Role:** Objective entity. Holds ownership and membership relationships to facilities.

**Schema Properties:**
| Property | Type | Purpose |
| :------- | :--- | :------ |
| `Services::` | Property Choices (many) | Services or products offered by the organization |

**Physics Profile:** `.Meta/.physics.objective-actual-mutable`

**Physics:** `Teleology:: persistent`, `Thermodynamics:: audited`, `Topology:: page-native`, `Epistemology:: objective`

---

### #Location

**Definition:** A geographic anchor. Represents a physical place.

**Role:** Objective coordinate. Grounds facilities and events in physical space.

**Physics Profile:** `.Meta/.physics.objective-actual-mutable`

**Physics:** `Teleology:: persistent`, `Thermodynamics:: audited`, `Topology:: page-native`, `Epistemology:: objective`

---

### #Track

**Definition:** A conceptual metadata node for a real-world entity. The Map layer in the Same-Name Page Protocol.

**Role:** Conceptual identity. Holds epistemological metadata about a real-world entity.

**Physics Profile:** `.Meta/.physics.subjective-actual-mutable`

**Physics:** `Teleology:: persistent`, `Thermodynamics:: audited`, `Topology:: page-native`, `Epistemology:: subjective`

---

### #Claim

**Definition:** An atomic, objective extraction of a statement, finding, or data point from a Source Artifact.

**Role:** Epistemic bridge. Translates raw media into linkable, queriable atomic facts for downstream synthesis.

**Schema Properties:**
| Property | Type | Purpose |
| :------- | :--- | :------ |
| `Stance::` | Property Choices (Single) | Epistemic relationship — see §Stance:: for the canonical value table |

**Recommended Relations:**
| Property | Type | Purpose |
| :------- | :--- | :------ |
| `Source-Location::` | Text | Page number, timestamp, or chapter in the source artifact |
| `Extracted-From::` | `:node` | Link to originating `#Artifact` |

**Physics Profile:** `.Meta/.physics.objective-actual-mutable`

**Physics:** `Teleology:: defeasible`, `Thermodynamics:: append-only`, `Topology:: page-native`, `Epistemology:: objective`

**Engine Alignment:** Epistemic Engine: Forage.

**Trigger Condition:** An atomic, objective extraction of a statement, finding, or data point from a Source Artifact.

**Differential Boundary:** DO NOT use for the media itself (use `#Artifact` or `#Book`). DO NOT use for synthesized frameworks (use `#Theory` or `#Nexus`). DO NOT use for subjective impressions of the media (use `#Impression`).

---

### #Nexus

**Definition:** A persistent, mutable workspace for aggregating claims, hypotheses, and notes around a central theme.

**Role:** Epistemic container. Serves as the "Incubator" for long-term scholarly synthesis.

**Schema Properties:**
| Property | Type | Purpose |
| :------- | :--- | :------ |
| `Theme::` | Text | The central subject of the incubator |

**Physics Profile:** `.Meta/.physics.subjective-actual-mutable`

**Physics:** `Teleology:: persistent`, `Thermodynamics:: free-mutable`, `Topology:: page-native`, `Epistemology:: subjective`

**Engine Alignment:** Epistemic Engine: Incubate.

**Trigger Condition:** A persistent, mutable workspace aggregating claims, hypotheses, and notes around a central theme.

**Differential Boundary:** DO NOT use for a finalized, validated framework (use `#Theory` or `#Axiom`). DO NOT use for a single atomic fact (use `#Claim`).

---

### #Heuristic

**Definition:** A practical, synthesized rule of thumb or framework derived from validated claims and hypotheses.

**Role:** Epistemic artifact. Sits below `#Theory` and `#Axiom`, representing applied, contextual knowledge.

**Schema Properties:**
| Property | Type | Purpose |
| :------- | :--- | :------ |
| `Rule::` | Text | The core heuristic statement |
| `Conditions::` | Text | Boundary conditions where the heuristic applies |
| `Validity::` | Property Choices (Single) | Epistemic state (`accepted` [Default], `contested`, `deprecated`, `ratified`) |

**Recommended Relations:**
| Property | Type | Purpose |
| :------- | :--- | :------ |
| `Derived-From::` | `:node` | Link to originating `#Nexus` or `#Hypothesis` |

**Physics Profile:** `.Meta/.physics.subjective-potential-mutable`

**Physics:** `Teleology:: defeasible`, `Thermodynamics:: audited`, `Topology:: page-native`, `Epistemology:: subjective`

---

### #Retraction

**Definition:** Formal log documenting the invalidation or death of a knowledge artifact or governance rule.

**Role:** Epistemic or governance foreclosure. Preserves the forensic record of why a model was proven false or a law was repealed.

**Schema Properties:**
| Property | Type | Purpose |
| :------- | :--- | :------ |
| `Reason::` | Text | Why the artifact was invalidated or repealed |
| `Retracts::` | `:node` | Link to falsified or repealed node |

**Recommended Relations:**
| Property | Type | Purpose |
| :------- | :--- | :------ |
| `Evidence::` | `:node` | The source that falsified or invalidated it |

**Physics Profile:** `.Meta/.physics.objective-actual-immutable`

**Physics:** `Teleology:: persistent`, `Thermodynamics:: append-only`, `Topology:: journal-native`, `Epistemology:: objective`

**Repeal Pathway Distinction:**
- **Epistemic invalidation (external discovery):** Use `#Retraction` with `Reason::` and `Evidence::`. New information from the world falsifies the factual premise of a repeal-only node (`#Codex`, `#Directive`, `#Lens`, `#Persona`, `#Domain`, `#Manifesto`).
- **Volitional repeal (operator choice):** Use `#Decision` with `Outcome:: repealed`. Operator decides to revoke a node based on changed priorities, not new facts.

**Cross-reference:** `#Decision` note above.

---

### #Account

**Definition:** A reified stateful edge representing your specific credential profile or tenant boundary at a vendor. The third ontological layer in the Vendor / Account / Subscription trifurcation.

**Role:** Edge reification per **ADR-0017** (Stateless vs. Stateful Edge Bifurcation) and **ADR-0020** (Vendor / Account / Subscription Ontological Split). Isolates scalar credential state (`Username::`, `Account-ID::`) from the conceptual vendor (`#Organization`) and the financial contract (`#Subscription`), preventing Property Namespace Bleed when a single `#Person` holds multiple accounts at the same vendor, when a free-tier account exists without a `#Subscription`, or when an Enterprise contract spans multiple tenants.

**Extends:** `#Entity` (inherits Entity schema; specializes for tenant/credential state)

**Schema Properties:**
| Property          | Type                       | Purpose                                                                                  |
| :---------------- | :------------------------- | :--------------------------------------------------------------------------------------- |
| `Account-ID::`    | Text                       | Vendor-issued tenant or credential identifier (UUID, numeric ID, login handle)          |
| `Username::`      | Text                       | Human-readable handle for the account                                                    |
| `URL::`           | `:url` (many)              | Account management URL, profile URL, or login endpoint                                  |
| `Status::`        | Property Choices (Single)  | Lifecycle state — see Account-Status Taxonomy below                                      |

**Account-Status Taxonomy** (uses `Status::` with a constrained choice set to maintain alignment with the kinetic `Status::` vocabulary):
| Value       | Meaning                                                                |
| :---------- | :--------------------------------------------------------------------- |
| `active`    | Account in good standing, full or partial access                       |
| `suspended` | Temporarily disabled by vendor or operator (e.g., payment failure, ToS violation) |
| `closed`    | Operator-initiated termination, credentials still exist at the vendor  |
| `dead`      | Tenant purged by vendor or operator — no recovery possible             |

**Physics Profile:** `.Meta/.physics.objective-actual-mutable`

**Physics:** `Teleology:: persistent`, `Thermodynamics:: audited`, `Topology:: page-native`, `Epistemology:: objective`

**Audit Discharge:** Credential property changes (`Username::`, `Account-ID::`, `URL::`) are state changes to a financial/access record and require a `#Mutation` log. `Status::` flips to terminal values (`closed`, `dead`) require a paired `#Closure` log per §IX Audit Discharge Mechanisms. The forensic record of the account persists indefinitely per §VII.1 Anti-Erasure — use `Status:: dead` rather than deleting the node.

**Recommended Relations (Prepositional — Deviation Properties per §VI):**
| Property        | Type      | Target Restriction      | Purpose                                                                   |
| :-------------- | :-------- | :---------------------- | :------------------------------------------------------------------------ |
| `Hosted-by::`   | `:node`   | `#Software`, `#Organization` | The platform or vendor hosting the tenant                              |
| `Held-by::`     | `:node`   | `#Person`, `#Organization`   | The entity possessing the credentials (Deviation Property — omit when implicitly held by the Operator per §VI) |
| `Assigned-to::` | `:node`   | `#Person`, `#Organization`, `#Artificial Intelligence`, `#LLM Model` | The entity occupying or operating the seat (Deviation Property — omit when the holder is also the operator per §VI) |

**Differential Boundary:** DO NOT use for the vendor/legal entity (use `#Organization`). DO NOT use for the billing contract (use `#Subscription`). DO NOT use for the delivery platform itself (use `#Software`). DO NOT stack `Username::` / `Account-ID::` directly on a `#Person` or `#Software` node — reify the credential state in this junction node per ADR-0017 Property Namespace Bleed and ADR-0020.

---

### #Artificial Intelligence

**Definition:** An AI system, agent, or model. A non-human intelligent entity.

**Role:** Objective entity record for AI actors within the graph.

**Physics Profile:** `.Meta/.physics.objective-actual-mutable`

**Physics:** `Teleology:: persistent`, `Thermodynamics:: audited`, `Topology:: page-native`, `Epistemology:: objective`

---

### #Book

**Definition:** A published written work — objective media artifact.

**Role:** Objective entity record for books. Bridges the conceptual `#Artifact` layer with bibliographic metadata.

**Schema Properties:**
| Property | Type | Purpose |
| :------- | :--- | :------ |
| `Authors::` | `:node` (many) | Creators of the work — targets `#Person`, `#Organization`, `#LLM Model`, or `#Artificial Intelligence` |

**Physics Profile:** `.Meta/.physics.objective-actual-mutable`

**Physics:** `Teleology:: persistent`, `Thermodynamics:: audited`, `Topology:: page-native`, `Epistemology:: objective`

---

### #Bookmark

**Definition:** A saved reference to an external URL or resource.

**Role:** External pointer. Provides structured capture of web resources with status tracking.

**Schema Properties:**
| Property | Type | Purpose |
| :------- | :--- | :------ |
| `URL::` | `:url` (many) | Saved link |

**Physics Profile:** `.Meta/.physics.objective-actual-mutable`

**Physics:** `Teleology:: persistent`, `Thermodynamics:: audited`, `Topology:: block-native`, `Epistemology:: objective`

---

### #Broker

**Definition:** A financial intermediary or trading entity.

**Role:** Objective entity record for brokerages and trading platforms.

**Physics Profile:** `.Meta/.physics.objective-actual-mutable`

**Physics:** `Teleology:: persistent`, `Thermodynamics:: audited`, `Topology:: page-native`, `Epistemology:: objective`

---

### #Car

**Definition:** A physical vehicle owned or operated.

**Role:** Objective entity record for vehicles.

**Physics Profile:** `.Meta/.physics.objective-actual-mutable`

**Physics:** `Teleology:: persistent`, `Thermodynamics:: audited`, `Topology:: page-native`, `Epistemology:: objective`

---

### #Construct

**Definition:** An abstract conceptual model or theoretical framework. A mental object with no physical correlate.

**Role:** Subjective entity. Represents a structured idea, concept, or model that exists only in reasoning space.

**Physics Profile:** `.Meta/.physics.subjective-actual-mutable`

**Physics:** `Teleology:: persistent`, `Thermodynamics:: audited`, `Topology:: page-native`, `Epistemology:: subjective`

---

### #Conversation

**Definition:** A recorded dialogue between participants.

**Role:** Subjective record of discourse. Captures the exchange of ideas, sentiment, and confidence.

**Schema Properties:**
| Property | Type | Purpose |
| :------- | :--- | :------ |
| `Sentiment::` | Property Choices (many) | Emotional valence of the conversation |
| `Confidence::` | Property Choices (single) | Confidence level in the conversation's outcome |
| `Participated By::` | `:node` (many) | Entities that took part |

**Physics Profile:** `.Meta/.physics.subjective-actual-immutable`

**Physics:** `Teleology:: persistent`, `Thermodynamics:: append-only`, `Topology:: block-native`, `Epistemology:: subjective`

---

### #Impression

**Definition:** A subjective, immediate reaction to an experience or artifact.

**Role:** Subjective capture. Lighter than `#Assessment` — records raw feeling without structured evaluation.

**Physics Profile:** `.Meta/.physics.subjective-actual-immutable`

**Physics:** `Teleology:: persistent`, `Thermodynamics:: append-only`, `Topology:: block-native`, `Epistemology:: subjective`

---

### #Incident

**Definition:** An unexpected event or disruption that occurred.

**Role:** Objective record of anomalies. Preserves what happened and associated sentiment.

**Schema Properties:**
| Property | Type | Purpose |
| :------- | :--- | :------ |
| `Sentiment::` | Property Choices (many) | Emotional response to the incident |

**Physics Profile:** `.Meta/.physics.objective-actual-immutable`

**Physics:** `Teleology:: persistent`, `Thermodynamics:: append-only`, `Topology:: block-native`, `Epistemology:: objective`

---

### #Ledger

**Definition:** The aggregate append-only record of time-bound events and transactions. The canonical timeline.

**Role:** Chronological anchor. Every `#Execution`, `#Closure`, and time-stamped event lives on this substrate. Referenced in Axiom 6: "the Ledger is the aggregate of append-only nodes."

**Self-referential note:** The `#Ledger` tag page itself carries `Thermodynamics:: append-only` and is included in its own aggregate query by design. The definition of the ledger is part of the ledger.

**Schema Properties:**
| Property | Type | Purpose |
| :------- | :--- | :------ |
| `Time::` | Datetime | When the event occurred |
| `Duration in Minutes::` | Number | How long the event lasted |

**Physics Profile:** `.Meta/.physics.objective-actual-immutable`

**Physics:** `Teleology:: persistent`, `Thermodynamics:: append-only`, `Topology:: journal-native`, `Epistemology:: objective`

---

### #LLM Model

**Definition:** A large language model or AI model identified by architecture and parameter count. A specialized subtype of `#Artificial Intelligence` for LLM-class systems.

**Role:** Objective entity record for AI/LLM systems. Inherits the `#Artificial Intelligence` schema; specializes with architecture and parameter metadata.

**Extends:** `#Artificial Intelligence` (inherits all parent schema; specializes for LLM-specific metadata)

**Differential Boundary:** Use `#LLM Model` when the entity is specifically a language model with countable parameters and a named architecture (e.g., GPT-4, Claude, Llama). Use `#Artificial Intelligence` for any AI agent — LLM, vision model, robotics controller, or agentic system where parameter count is not the primary identifier. `#LLM Model` is to `#Artificial Intelligence` as `#Car` is to `#Entity` (specialized subtype).

**Schema Properties:**
| Property | Type | Purpose |
| :------- | :--- | :------ |
| `Architecture::` | Property Choices (many) | Model architecture (e.g., Transformer) |
| `Parameter Count::` | Number | Number of parameters in the model |

**Physics Profile:** `.Meta/.physics.objective-actual-mutable`

**Physics:** `Teleology:: persistent`, `Thermodynamics:: audited`, `Topology:: page-native`, `Epistemology:: objective`

---

### #Manifesto

**Definition:** A self-binding constitutional document that defines rules, laws, or principles.

**Role:** Governance artifact. Cannot be altered without public repeal. The highest authority in the graph.

**Physics Profile:** `.Meta/.physics.subjective-actual-immutable`

**Physics:** `Teleology:: persistent`, `Thermodynamics:: repeal-only`, `Topology:: page-native`, `Epistemology:: subjective`

---

### #Memoir

**Definition:** A narrative recollection of past events from the author's perspective.

**Role:** Subjective historical record. A structured subjective account, more formal than `#Diary`.

**Physics Profile:** `.Meta/.physics.subjective-actual-immutable`

**Physics:** `Teleology:: persistent`, `Thermodynamics:: append-only`, `Topology:: block-native`, `Epistemology:: subjective`

---

### #Music

**Definition:** A musical work — objective media artifact.

**Role:** Objective entity record for music (songs, albums, compositions).

**Physics Profile:** `.Meta/.physics.objective-actual-mutable`

**Physics:** `Teleology:: persistent`, `Thermodynamics:: audited`, `Topology:: block-native`, `Epistemology:: objective`

---

### #Observation

**Definition:** A specific observed fact or data point about the world.

**Role:** Objective capture. Records what was perceived without interpretation.

**Physics Profile:** `.Meta/.physics.objective-actual-immutable`

**Physics:** `Teleology:: persistent`, `Thermodynamics:: append-only`, `Topology:: block-native`, `Epistemology:: objective`

---

### #Phenomenon

**Definition:** A thing that occurs or is observed to occur. A happening in the world.

**Role:** Objective entity. Captures observed events or natural occurrences.

**Physics Profile:** `.Meta/.physics.objective-actual-immutable`

**Physics:** `Teleology:: persistent`, `Thermodynamics:: append-only`, `Topology:: page-native`, `Epistemology:: objective`

---

### #Reflection

**Definition:** A structured subjective analysis of past experience. A considered `#Diary` entry with evaluation.

**Role:** Subjective introspection. Extends `#Diary` with deliberative content.

**Schema Properties:** (Inherits `#Diary` schema — none additional)

**Physics Profile:** `.Meta/.physics.subjective-actual-immutable`

**Physics:** `Teleology:: persistent`, `Thermodynamics:: append-only`, `Topology:: block-native`, `Epistemology:: subjective`

---

### #Show

**Definition:** A television series, season, or video program — objective media artifact.

**Role:** Objective entity record for episodic video content.

**Physics Profile:** `.Meta/.physics.objective-actual-mutable`

**Physics:** `Teleology:: persistent`, `Thermodynamics:: audited`, `Topology:: page-native`, `Epistemology:: objective`

---

### #Software

**Definition:** A software application, tool, or system.

**Role:** Objective entity record for software with structured tracking of usage, licensing, and pricing.

**Schema Properties:**
| Property | Type | Purpose |
| :------- | :--- | :------ |
| `Usage::` | Property Choices (single) | Current usage state (`Using`, `Review`, `On Hold`, `Not Using`, `Ignore`) |
| `Software Class::` | Property Choices (many) | Categorization (e.g., `AI Tool`, `Plugin`, `Linux Distribution`, `API Gateway`, `AI Platform`, `Compute Provider`) |
| `Is Open Source::` | Property Choices (single) | Licensing model (`Yes`, `Source Available`, `No`) |
| `URL::` | `:url` (many) | Project website or repository |
| `Pricing::` | Text (many) | Cost information |

**Physics Profile:** `.Meta/.physics.objective-actual-mutable`

**Physics:** `Teleology:: persistent`, `Thermodynamics:: audited`, `Topology:: page-native`, `Epistemology:: objective`

---

### #Subscription

**Definition:** A stateful commercial agreement granting access to a software platform, AI model, or service. A reified junction node capturing the scalar metadata of a specific contract with a provider.

**Role:** Edge reification per **ADR-0017** (Stateless vs. Stateful Edge Bifurcation). Prevents Property Namespace Bleed that would occur if contract state (`Tier::`, `Monthly-Cost::`, `Renewal-Date::`) were stacked as scalar properties on the `#Organization` or `#Software` host node, especially when the same host carries multiple stateful edges.

**Extends:** `#Entity` (inherits Entity schema; specializes for contractual state)

**Schema Properties:**
| Property                  | Type                       | Purpose                                                                 |
| :------------------------ | :------------------------- | :---------------------------------------------------------------------- |
| `Subscribes-to::`         | `:node`                    | Prepositional link to the vendor (`#Organization` or `#Software`)      |
| `Covers::`                | `:node`                    | Prepositional link to the subscribed resource (`#LLM Model`, `#Artificial Intelligence`, `#Software`, `#Account`, or `#Organization`) |
| `Tier::`                  | Text                       | Service tier (e.g., `Enterprise`, `Pay-as-you-go`, `Free`)             |
| `Monthly-Cost::`          | Number                     | Recurring cost in account currency                                      |
| `Renewal-Date::`          | Date                       | Next renewal or termination anchor (teleological clock)                 |
| `Subscription-Status::`   | Property Choices (Single)  | Lifecycle state — see Subscription-Status Taxonomy below                |

**Subscription-Status Taxonomy** (dedicated property — does **not** reuse `Status::` from the kinetic taxonomy to prevent semantic bleed):
| Value       | Meaning                                                       |
| :---------- | :------------------------------------------------------------ |
| `trialing`  | Free trial period, not yet paid                              |
| `active`    | In good standing, full access                                |
| `past-due`  | Payment failed, in grace period                              |
| `cancelled` | Operator-initiated termination, awaiting expiry              |
| `expired`   | Term naturally ended (lapsed renewal or one-off completion)  |

**Physics Profile:** `.Meta/.physics.objective-actual-mutable`

**Physics:** `Teleology:: cyclic-reset` (recurring subscription) or `terminal-decay` (one-off lifetime license), `Thermodynamics:: audited`, `Topology:: page-native`, `Epistemology:: objective`

**Audit Discharge:** `Monthly-Cost::` and `Renewal-Date::` changes are state changes to a financial record and require a `#Mutation` log. `Subscription-Status::` flips to a terminal value (`cancelled`, `expired`) require a paired `#Closure` log per §IX Audit Discharge Mechanisms. Intermediate flips to `past-due` may be discharged by `#Execution` (automatic payment-failure event) or `#Decision` (volitional pause), depending on cause.

**Differential Boundary:** DO NOT use for the delivery platform itself (use `#Software`). DO NOT use for the underlying legal entity (use `#Organization`). DO NOT use for a one-time purchase without recurring state (use `#Entity` directly). DO NOT stack scalar contract state on `#Organization` or `#Software` — reify as this junction node per ADR-0017.

---

### #Tax

**Definition:** A tax record, declaration, or obligation.

**Role:** Objective entity record for tax-related financial data.

**Physics Profile:** `.Meta/.physics.objective-actual-mutable`

**Physics:** `Teleology:: persistent`, `Thermodynamics:: audited`, `Topology:: page-native`, `Epistemology:: objective`

---

## 2. Storage Topology Tags

### #Artifact

**Definition:** The permanent, objective catalog entry of a media object (e.g., a movie, a book, a software release).

**Role:** Conceptual map of media. Survives the deletion of physical bytes.

**Recommended Relations:**
| Property | Type | Purpose |
| :------- | :--- | :------ |
| `Attaches::` | `:node` | Link to the corresponding `#File`, `#Archive`, or `#Asset` node per the Same-Name Page Protocol |

**Physics Profile:** `.Meta/.physics.objective-actual-mutable`

**Physics:** `Teleology:: persistent`, `Thermodynamics:: audited`, `Topology:: page-native`, `Epistemology:: objective`

---

### #File

**Definition:** A pointer to a heavy binary living outside the PKM's native sync/backup pipeline (e.g., local SSD, triage folder).

**Role:** Volatile territory pointer. Governed by the Volatile Proxy Exception.

**Schema Properties:**
| Property | Type | Purpose |
| :------- | :--- | :------ |
| `URL::` | `:url` (many) | Link to the file location |
| `File Format::` | Property Choices (many) | File type or format |

**Physics Profile:** `.Meta/.physics.objective-actual-mutable`

**Physics:** `Teleology:: ephemeral`, `Thermodynamics:: free-mutable`, `Topology:: block-native`, `Epistemology:: objective`

**Lifecycle:** When the physical bytes are purged to save space, the `#File` node is legally deleted.

---

### #Archive

**Definition:** A pointer to a heavy binary moved to permanent external storage (e.g., NAS, Cold Cloud).

**Role:** Permanent territory pointer. Governed by the Anti-Erasure Law.

**Physics Profile:** `.Meta/.physics.objective-actual-mutable`

**Physics:** `Teleology:: persistent`, `Thermodynamics:: audited`, `Topology:: page-native`, `Epistemology:: objective`

**Lifecycle:** If the external drive fails, the node is not deleted; it is updated via a formal `#Mutation` log to reflect the physical loss.

---

### #Asset

**Definition:** A binary file ingested into the PKM's native asset pipeline (e.g., Logseq's `assets/` folder).

**Role:** Native internal binary. Strictly reserved for files under the platform's maximum size limit (e.g., <100MB).

**Physics Profile:** `.Meta/.physics.objective-actual-mutable`

**Physics:** `Teleology:: persistent`, `Thermodynamics:: audited`, `Topology:: block-native`, `Epistemology:: objective`

---

## 3. Physics Profiles (`.Meta/.physics.*`)

Physics Profiles are meta-tags under the `.Meta` namespace that carry the 5-Axis Matrix as Tag Properties with restricted Property Choices. They are never applied to data nodes; Core Identity tag pages are tagged with a Profile to bind physics via Meta-Tagging (FP Composition).

### .Meta

**Definition:** Root base class for all Meta Tags and Physics Profiles.

**Role:** Carries zero Tag Properties. All `.physics.*` profiles extend this class.

---

### .Meta/.physics.objective-actual-immutable

**Definition:** Physics Profile for objective, actual nodes with immutable thermodynamics.

**Role:** Physics definition. Hard-sets `Modality:: actual` and `Epistemology:: objective`. Restricts `Thermodynamics::` to `append-only`, `immutable`, `repeal-only`. Restricts `Teleology::` to `persistent`. Topology is fully open.

**Suitable for:** Ledger entries, append-only records, immutable artifacts, source documents, references.

---

### .Meta/.physics.objective-actual-mutable

**Definition:** Physics Profile for objective, actual nodes with mutable thermodynamics.

**Role:** Physics definition. Hard-sets `Modality:: actual` and `Epistemology:: objective`. Thermodynamics (including `audited`), Teleology, and Topology are fully open.

**Suitable for:** Facilities, Locations, Organizations, Projects, Goals, Initiatives, Books, Archives, Assets, and other nodes undergoing active updates or audited mutation.

---

### .Meta/.physics.objective-potential-immutable

**Definition:** Physics Profile for objective, potential nodes with immutable thermodynamics.

**Role:** Physics definition. Hard-sets `Modality:: potential` and `Epistemology:: objective`. Restricts `Thermodynamics::` to `append-only`, `immutable`, `repeal-only`. Restricts `Teleology::` to `persistent`. Topology is fully open.

**Suitable for:** Long-term architectural plans, technical specifications.

---

### .Meta/.physics.objective-potential-mutable

**Definition:** Physics Profile for objective, potential nodes with mutable thermodynamics.

**Role:** Physics definition. Hard-sets `Modality:: potential` and `Epistemology:: objective`. Thermodynamics (including `audited`), Teleology, and Topology are fully open.

**Suitable for:** Flexible project roadmaps, operational intent documents, hypotheses, inquiries.

---

### .Meta/.physics.subjective-actual-immutable

**Definition:** Physics Profile for subjective, actual nodes with immutable thermodynamics.

**Role:** Physics definition. Hard-sets `Modality:: actual` and `Epistemology:: subjective`. Restricts `Thermodynamics::` to `append-only`, `immutable`, `repeal-only`. Restricts `Teleology::` to `persistent`. Topology is fully open.

**Suitable for:** Structured diaries, immutable personal records.

---

### .Meta/.physics.subjective-actual-mutable

**Definition:** Physics Profile for subjective, actual nodes with mutable thermodynamics.

**Role:** Physics definition. Hard-sets `Modality:: actual` and `Epistemology:: subjective`. Thermodynamics (including `audited`), Teleology, and Topology are fully open.

**Suitable for:** Free notes, flexible personal capture, decisions, directives, lenses, personas.

---

### .Meta/.physics.subjective-potential-immutable

**Definition:** Physics Profile for subjective, potential nodes with immutable thermodynamics.

**Role:** Physics definition. Hard-sets `Modality:: potential` and `Epistemology:: subjective`. Restricts `Thermodynamics::` to `append-only`, `immutable`, `repeal-only`. Restricts `Teleology::` to `persistent`. Topology is fully open.

**Suitable for:** Long-standing theories, persistent hypotheses.

---

### .Meta/.physics.subjective-potential-mutable

**Definition:** Physics Profile for subjective, potential nodes with mutable thermodynamics.

**Role:** Physics definition. Hard-sets `Modality:: potential` and `Epistemology:: subjective`. Thermodynamics (including `audited`), Teleology, and Topology are fully open.

**Suitable for:** Emerging theories, mutable intent statements, heuristics.

---

### .Meta/.physics.syntactic-actual-immutable

**Definition:** Physics Profile for syntactic, actual nodes with immutable thermodynamics.

**Role:** Physics definition. Hard-sets `Modality:: actual` and `Epistemology:: syntactic`. Restricts `Thermodynamics::` to `append-only`, `immutable`, `repeal-only`. Restricts `Teleology::` to `persistent`. Topology is fully open.

**Suitable for:** Class definitions, schemas, metadata keys, configuration locks.

---

### .Meta/.physics.syntactic-actual-mutable

**Definition:** Physics Profile for syntactic, actual nodes with mutable thermodynamics.

**Role:** Physics definition. Hard-sets `Modality:: actual` and `Epistemology:: syntactic`. Thermodynamics (including `audited`), Teleology, and Topology are fully open.

**Suitable for:** Active namespace prefixes, modifiable schemas, templates.

---

## 4. Aspect Classes

**Note:** Aspect Classes are lowercase tags that carry strictly scalar properties as optional modifiers on data nodes. `:node` linking properties are **forbidden** on Aspects. Stateful relations must be reified as Junction Nodes (Core Identities) per ADR-0017. Stateless relations are configured as direct `:node` properties on Core Identity classes (see §5).

### #financial

**Definition:** Supplementary financial context for a transaction or entity.

**Role:** Adjective/role descriptor — modifies a financial relationship.

---

### #agent

**Definition:** A capability aspect that designates that a `#Person`, `#Organization`, or `#Artificial Intelligence` has agency.

**Role:** Capability aspect.

---

## 5. Optional Inline Modifiers

Stateless relations that carry no metadata beyond the link itself. Per the Unified Aspect Doctrine (manifesto.md §VI), these are configured as direct `:node` properties on Core Identity Tag Properties. **They are not separate tags. Do not create Aspect wrappers for them.**

| Property            | Definition                                                              | Target Restriction |
| :------------------ | :---------------------------------------------------------------------- | :----------------- |
| `Accompanied-by::`  | Records incidental co-presence where no measurable effort was contributed | `#Person`          |
| `Assigned-to::`     | The entity occupying or operating the seat on a `#Account` (Deviation Property — omit when the holder is also the operator per §VI) | `#Person`, `#Organization`, `#Artificial Intelligence`, `#LLM Model` |
| `Assisted-by::`     | Indicates secondary involvement with measurable effort contribution     | Any `#Person`      |
| `Attaches::`        | Bridges conceptual node to physical file node (Same-Name Page Protocol) | Any node           |
| `Belongs-to::`      | Indicates ownership of a resource by an organization                    | `#Organization`    |
| `Held-by::`         | The entity possessing the credentials for a tenant `#Account` (Deviation Property — omit when implicitly held by the Operator per §VI) | `#Person`, `#Organization` |
| `Hosted-at::`       | Indicates hosting location of a service or deployment                   | `#Facility`        |
| `Hosted-by::`       | The platform or vendor hosting a service, deployment, or tenant account | `#Software`, `#Organization` |
| `Located-in::`      | Indicates geographic location anchoring                                 | `#Location`        |
| `Member-of::`       | Indicates affiliation with an organization                              | `#Organization`    |
| `Participated By::` | Records entities whose presence was important or vital but contributed low or no measurable effort | `#agent`           |

> **Effort-Presence Hierarchy:** These three modifiers form a strict ordinal scale of involvement. `Assisted-by::` = measurable effort contribution; `Participated By::` = vital/important presence with low or no effort; `Accompanied-by::` = incidental presence with no effort. Do not invent synonyms (e.g., `Accompanied::`) — the schema provides exactly one bucket per tier.

> **Deviation Properties (Implicit Default Custody):** `Held-by::` and `Assigned-to::` are **Deviation Properties** registered on `#Account`. They are only instantiated when custody or usage deviates from the implicit default — the Operator (`[[Me]]`) as default custodian. When the Operator holds the credentials and occupies the seat, omit both properties. See `manifesto.md` §VI (Deviation Properties and Implicit Default Custody) for the canonical scenarios and the query-layer fallback rule.

---

## 6. The 5-Axis Physics Profile

Each Core Identity tag inherits a deterministic physics profile via FP Composition (Meta-Tagging a Physics Profile onto the Core Identity's tag page). The following values are available for each axis:

| Axis               | Values                                                                    |
| :----------------- | :------------------------------------------------------------------------ |
| **Thermodynamics** | `append-only`, `immutable`, `repeal-only`, `audited`, `free-mutable`      |
| **Epistemology**   | `objective`, `subjective`, `syntactic`                                    |
| **Teleology**      | `terminal-decay`, `cyclic-reset`, `ephemeral`, `defeasible`, `persistent` |
| **Modality**       | `actual`, `potential`                                                     |
| **Topology**       | `page-native`, `block-native`, `journal-native`, `location-agnostic`      |

Physics values are configured in Physics Profiles (Tag Properties with restricted choices) and bound to Core Identities via Meta-Tagging. Data nodes never carry physics declarations themselves.

---

## 7. Execution Property Configuration

### Efficacy::

| Value      | Meaning                                     |
| :--------- | :------------------------------------------ |
| `complete` | Effort was fully executed                   |
| `partial`  | Effort was partially executed               |
| `failed`   | Effort was attempted but could not complete |
| `aborted`  | Effort was stopped before completion        |

> **Guardrail:** Do not use `success`, `cancelled`, or `rejected` — those are reserved for Closure's `Outcome::`.

### Result::

Free-text qualitative description of the event (e.g., "Jumped 3 meters instead of 5"). Configured with `Hide empty value` enabled.

**Implementation Sequence (Critical):** Configure `Efficacy::` as Property Choices (Single) first, then `Result::` as Text with `Hide empty value`, then update the `#Execution` Class Definition.

### Status::

The state property for kinetic nodes (§III of `manifesto.md`). Configured as Property Choices (Single).

| Value       | Meaning                                                                                                          |
| :---------- | :--------------------------------------------------------------------------------------------------------------- |
| `backlog`   | Registered intent, not yet started                                                                               |
| `doing`     | Active work in progress                                                                                          |
| `done`      | Successfully completed (use `#Closure` for terminal discharge; mutation discharge per §IX)                       |
| `cancelled` | Operator abandoned before completion (use `#Closure`)                                                            |
| `active`    | Cyclic-reset node, current iteration live (`#Routine` per §XI Iteration Reset)                                 |
| `closed`    | Terminal state for container nodes (use `#Closure`)                                                              |
| `blocked`   | Blocked on external dependency (NOT terminal; resolve by re-routing or cancellation)                              |
| `dead`      | No longer exists in possession or reality (Entity Resolution per §XIII)                                          |

> **Guardrail:** `blocked` is a **non-terminal** state per `tag-definitions.md` §Closure Taxonomy. Do not use `#Closure` for blocked nodes — re-route, reschedule, or cancel instead. `dead` and `closed` are terminal states that REQUIRE a paired `#Closure` log per §IX Audit Discharge.

### Stance::

The epistemic-relationship property for `#Claim` nodes (see `#Claim` schema in §1). Configured as Property Choices (Single). Indicates how the claim relates to the linked position or hypothesis.

| Value             | Meaning                                                                                |
| :---------------- | :------------------------------------------------------------------------------------- |
| `supports`        | The claim provides positive evidence for the linked position                           |
| `refutes`         | The claim provides negative evidence against the linked position                       |
| `neutral`         | The claim is relevant but does not bear directly on the position                      |
| `contextualizes`  | The claim provides background or framing without direct evidentiary weight             |

> **Guardrail:** `Stance::` is distinct from `Validity::` (used on `#Heuristic`, `#Hypothesis`, `#Theory`). `Stance::` is an evidentiary relationship of a single `#Claim` to a position; `Validity::` is the truth-state of an epistemic node as a whole. Do not conflate the two.

---

## 8. The 5 Physics Properties

These single-value properties govern the physics profile of every tag. This table lists the available values for each axis:

| Property           | Type         | Function                                          |
| :----------------- | :----------- | :------------------------------------------------ |
| `Thermodynamics::` | Single-value | Governs mutation permissions over time            |
| `Epistemology::`   | Single-value | Defines the node's relationship to truth          |
| `Teleology::`      | Single-value | Dictates the node's lifecycle pattern             |
| `Modality::`       | Single-value | Separates material reality from conceptual intent |
| `Topology::`       | Single-value | Determines structural anchoring behavior          |

**Topology values:** `page-native`, `block-native`, `journal-native`, `location-agnostic`

---

## 9. Linking Properties

`:node` properties that create relational edges between nodes. Target restrictions ensure type safety. These properties are defined directly on Core Identity Tag Properties (§1).

All linking properties follow the **Agency Principle** (see `manifesto.md` §VI "The Agency Principle (v26.3)" and ADR-0019). The Tense column below classifies each property into one of three families:

- **Active** — Active present tense. Used when the source node has agency (exerts force, executes work, or governs state). The platform's native Linked References engine renders the inverse view on the target.
- **Past Participle** — Passive voice / past participle. Used when the source is a zero-agency epistemic artifact that exists solely to point to its origin.
- **Prepositional** — Stative prepositional phrase. Used when neither node is actively transforming the other (structural, geographic, or affiliative state).

**Strict Rule:** A passive past-participle property may **not** be created on the target as a mirror of an active property on the source. Inverse views are rendered through Logseq DB Advanced Query (Datalog) or Table View traversal, never through bidirectional property pairs. This rule is the **Strong Agency Bias** and is enforced architecturally by ADR-0019 and `logseq-db-platform.md` ADR-0003.

### Core Tag Properties (§1)

| Property           | Tense              | Source Core Tags                      | Target Restriction                                                   |
| :----------------- | :----------------- | :------------------------------------ | :------------------------------------------------------------------- |
| `Advances::`       | Active             | `#Action`, `#Execution`, `#Operation` | `#Operation`, `#Routine`, `#Project`                                 |
| `Anchors::`        | Active             | `#Goal`                               | Any target node                                                      |
| `Authors::`        | Active             | `#Book`                               | `#Person`, `#Organization`, `#LLM Model`, `#Artificial Intelligence` (note: `#LLM Model` is a subtype of `#Artificial Intelligence` — the property accepts both via parent-child inheritance) |
| `Closes::`         | Active             | `#Closure`                            | `#Project`, `#Goal`, `#Initiative`, `#Operation`, `#Routine`, `#Action`, `#Inquiry`, or any other intent-bearing node |
| `Decides::`        | Active             | `#Decision`                           | `#Heuristic`, `#Directive`, `#Codex`                                 |
| `Delivers::`       | Active             | `#Project`                            | `#Goal`                                                              |
| `Evaluates::`      | Active             | `#Assessment`                         | Any node                                                             |
| `Executes::`       | Active             | `#Execution`                          | `#Operation`, `#Routine`                                             |
| `Extracted-From::` | Past Participle    | `#Claim`                              | `#Artifact`                                                          |
| `Mutates::`        | Active             | `#Mutation`                           | Any audited node                                                     |
| `Provides::`       | Active             | `#Software`                           | `#LLM Model`, `#Artificial Intelligence`, `#Software`                |
| `Retracts::`       | Active             | `#Retraction`                         | `#Hypothesis`, `#Heuristic`, `#Theory`, `#Codex`, `#Directive`, `#Lens`, `#Persona`, `#Domain`, `#Manifesto`, `#Decision` |

The `Tense` column validates the Agency Principle against the canonical schema: every property on an agency-bearing source is Active, and the single property on a zero-agency epistemic source (`Extracted-From::` on `#Claim`) is Past Participle. Prepositional properties (e.g., `Located-in::`, `Belongs-to::`, `Member-of::`) are listed separately in §5.

---

**END OF TAG DEFINITIONS**

_Canonical reference document derived from `manifesto.md` v26.3._
