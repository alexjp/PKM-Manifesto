# Worked Examples

This file provides concrete, worked illustrations of Core Identities and edge patterns defined in `tag-definitions.md` and `manifesto.md`. Examples are organized to mirror `tag-definitions.md`'s top-level section structure (§1 Core Identity Tags, §2 Storage Topology Tags, etc.) so future examples can be added under their corresponding section without re-architecting the table of contents.

**Convention:** Each example is referenced from its theoretical location in the manifesto via a generic pointer that does not depend on this file's internal section numbering, so the architecture can evolve without forcing cross-reference updates.

---

## 1. Core Identity Examples

### #Closure

**Pattern:** Forensic termination record — append-only ledger entry documenting the terminal state of an intent-bearing node. Discharges the Mutation Tax for `audited` targets; serves as time-stream recall for `free-mutable` targets.

- **Target** (`#Project`): `[[V26.3 Migration]]` — the intent-bearing node being terminated
- **Closure** (`#Closure`): `[[V26.3 Migration — Closed]]` — the forensic record (objective-actual-immutable, append-only, journal-native)
  - `Closes:: [[V26.3 Migration]]`
  - `Outcome:: success`

### #Execution

**Pattern:** Kinetic ledger entry — captures physical or cognitive effort expended as a structured, time-stamped record.

- **Effort** (`#Execution`): `[[Refactor Subscription Example — 2026-06-03]]` (objective-actual-immutable, append-only, block-native)
  - `Efficacy:: complete`
  - `Result:: Restructured prose into outline format; surfaced delivery-platform as first-class node.`
  - `Metrics:: 4 nodes, 1 linking edge, 24 lines`
  - `Duration in Minutes:: 35`

### #Mutation

**Pattern:** Forensic delta record — captures the before/after of an audited change, satisfying the Mutation Tax.

- **Target** (`#Subscription`): `[[ChatGPT Plus]]` — the audited node being mutated
- **Mutation log** (`#Mutation`): `[[ChatGPT Plus — Price Increase 2026-06]]` (objective-actual-immutable, append-only, journal-native)
  - `Mutates:: [[ChatGPT Plus]]`
  - `Reason:: OpenAI raised Pro-tier pricing for all accounts`
  - `Property:: Monthly-Cost`
  - `Before:: 20 USD`
  - `After:: 25 USD`

### #Goal

**Pattern:** Teleological anchor — high-level target that grounds the work decomposition hierarchy.

- **Advanced work** (`#Project`): `[[Hypertrophy Block 1]]` — the project this goal drives
- **Goal** (`#Goal`): `[[Reach 80kg Lean Mass by 2027]]` (objective-actual-mutable, audited)
  - `Anchors:: [[Hypertrophy Block 1]]`
  - `Deadline:: 2027-06-01`
  - `Status:: active`

### #Project

**Pattern:** Work decomposition container — bridges high-level goals to atomic operations, optionally adopting a director identity.

- **Director** (`#Persona`): `[[Author Persona]]` — voice adopted for this work
- **Goal delivered** (`#Goal`): `[[Publish Architecture Manifesto]]`
- **Project** (`#Project`): `[[Write Manifesto v26.3]]` (objective-actual-mutable, audited, location-agnostic)
  - `Delivers:: [[Publish Architecture Manifesto]]`
  - `Persona:: [[Author Persona]]`
  - `Deadline:: 2026-09-30`
  - `Status:: active`

### #Action

**Pattern:** Atomic kinetic unit — the smallest unregistered task; advances a project and decays per the Bullet Rule.

- **Advanced target** (`#Project`): `[[Write Manifesto v26.3]]`
- **Action** (`#Action`): `[[Draft §V — Physics Profiles]]` (objective-actual-mutable, free-mutable, terminal-decay, block-native)
  - `Advances:: [[Write Manifesto v26.3]]`
  - `Context:: Need to finalize the 5-axis matrix description`
  - `Status:: pending`

### #Operation

**Pattern:** Registered formal kinetic unit — atomic, requires formal `#Closure` upon completion or failure (unlike `#Action`, which decays silently).

- **Advanced target** (`#Project`): `[[Quarterly Tax Filing]]`
- **Operation** (`#Operation`): `[[File Q2 2026 Estimated Taxes]]` (objective-actual-mutable, free-mutable, terminal-decay, block-native)
  - `Advances:: [[Quarterly Tax Filing]]`
  - `Status:: pending`

### #Persona

**Pattern:** Director identity — lens adopted during a project; repealed via `#Decision` when priorities change.

- **Project** (`#Project`): `[[Write Manifesto v26.3]]` — the work that adopts this persona
- **Persona** (`#Persona`): `[[Author Persona]]` (subjective-actual-mutable, repeal-only)
  - `Role:: Technical Writer`
  - `Description:: Adopts a precise, axiom-first voice; cites ADRs explicitly; defers to the manifesto for definitions.`

### #Axiom

**Pattern:** Ratified law — first principle derived from validated theory; the highest-confidence statement in the graph.

- **Origin** (`#Nexus` or `#Theory`): `[[Thermodynamic Graph Architecture]]` — the framework this axiom was synthesized from
- **Axiom** (`#Axiom`): `[[Anti-Erasure Law]]` (objective-actual-immutable, immutable)
  - `Statement:: Nodes cannot be deleted from the graph, except via the Volatile Proxy Exception for #File nodes.`
  - `Derived-From:: [[Thermodynamic Graph Architecture]]`

### #Directive

**Pattern:** Operational command — binding rule that constrains behavior; repealed via `#Decision` (volitional) or `#Retraction` (epistemic invalidation).

- **Target** (`#Operation`): `[[File Q2 2026 Estimated Taxes]]` — the work the directive constrains
- **Directive** (`#Directive`): `[[File Taxes 5 Days Early]]` (subjective-actual-immutable, repeal-only)
  - `Rule:: Quarterly tax operations must be filed at least 5 business days before the deadline to allow review.`
  - `Applies-To:: [[File Q2 2026 Estimated Taxes]]`

### #Assessment

**Pattern:** Subjective evaluation — records sentiment and reasoning about a failure, abandonment, or outcome; the subjective complement to `#Closure`.

- **Target** (`#Closure`): `[[Q1 Launch — Cancelled]]` — the event being assessed
- **Assessment** (`#Assessment`): `[[Reflection on Q1 Cancellation]]` (subjective-actual-immutable, append-only, block-native)
  - `Evaluates:: [[Q1 Launch — Cancelled]]`
  - `Sentiment:: frustrated`
  - `Confidence:: medium`
  - `Rationale:: Scope creep and unclear requirements led to the cancellation; the team was overcommitted.`

### #Decision

**Pattern:** Governance artifact — transforms deliberation into binding state; records a formal conclusion, ratification, or volitional repeal.

- **Target** (`#Heuristic`): `[[Heuristic: Use Outline Method]]` — the artifact being ratified
- **Decision** (`#Decision`): `[[Ratify Outline Method Heuristic]]` (objective-actual-immutable, repeal-only, block-native)
  - `Decides:: [[Heuristic: Use Outline Method]]`
  - `Outcome:: ratified`
  - `Rationale:: The outline format has been validated across three Core Identity examples; promotes consistency.`

### #Claim

**Pattern:** Atomic epistemic extraction — pulls a single statement from a source artifact with explicit stance metadata.

- **Source** (`#Book`): `[[Designing Data-Intensive Applications]]`
- **Claim** (`#Claim`): `[[DDIA — Immutability Aids Concurrency]]` (objective-actual-mutable, append-only, defeasible, page-native)
  - `Extracted-From:: [[Designing Data-Intensive Applications]]`
  - `Source-Location:: Chapter 11, "Stream Processing"`
  - `Stance:: supports`

### #Heuristic

**Pattern:** Applied rule of thumb — derived from validated claims or hypotheses; sits below `#Theory` and `#Axiom` in the confidence hierarchy.

- **Origin** (`#Nexus`): `[[PKM Schema Patterns]]` — the incubator workspace
- **Heuristic** (`#Heuristic`): `[[Bifurcate at Third Stateful Edge]]` (subjective-potential-mutable, audited, defeasible)
  - `Rule:: When a node accumulates three or more stateful edges of the same type, reify those edges as a junction node.`
  - `Conditions:: Applies to stateful edges carrying scalar state (cost, date, status); not for stateless edges.`
  - `Validity:: accepted`
  - `Derived-From:: [[PKM Schema Patterns]]`

### #Retraction

**Pattern:** Epistemic invalidation — append-only record of why a knowledge artifact or governance rule was falsified by new evidence.

- **Falsified law** (`#Codex` or `#Directive`): `[[Codex: Daily Review at 6am]]` — the rule proven false
- **Evidence source** (`#Book`): `[[Atomic Habits]]` — the source of new information
- **Retraction** (`#Retraction`): `[[Retract 6am Daily Review Mandate]]` (objective-actual-immutable, append-only, journal-native)
  - `Retracts:: [[Codex: Daily Review at 6am]]`
  - `Evidence:: [[Atomic Habits]]`
  - `Reason:: Research on circadian rhythms shows fixed-time review adherence drops 40% when scheduled before peak alertness; the 6am mandate contradicts the operator's documented chronotype.`

### #Book

**Pattern:** Media artifact with multi-author provenance — authors may be `#Person`, `#Organization`, `#LLM Model`, or `#Artificial Intelligence`.

- **Authors** (mixed): `[[Martin Kleppmann]]` (`#Person`), `[[O'Reilly Media]]` (`#Organization`)
- **Book** (`#Book`): `[[Designing Data-Intensive Applications]]` (objective-actual-mutable, audited)
  - `Authors:: [[Martin Kleppmann]], [[O'Reilly Media]]`

### #Conversation

**Pattern:** Subjective dialogue record — captures a multi-party exchange with sentiment and confidence metadata.

- **Participants** (mixed): `[[Alex]]` (`#Person`), `[[Claude]]` (`#Artificial Intelligence`)
- **Conversation** (`#Conversation`): `[[Architecture Review — 2026-06-03]]` (subjective-actual-immutable, append-only, block-native)
  - `Participated By:: [[Alex]], [[Claude]]`
  - `Sentiment:: curious`
  - `Confidence:: high`

### #Subscription

**Pattern:** Service Bifurcation — reify the contract as a junction node separating vendor, delivery platform, and intelligence.

- **Vendor** (`#Organization`): `[[OpenAI]]` — the legal entity receiving payment; carries no subscription scalar state
- **Delivery platform** (`#Software`): `[[ChatGPT]]` — the web/app surface; carries `Provides:: [[GPT-4]]` (Active Agency stateless edge)
- **Intelligence** (`#LLM Model`): `[[GPT-4]]` — the model itself
- **Contract** (`#Subscription`): `[[ChatGPT Plus]]` — the reified junction (objective-actual-mutable, audited, cyclic-reset)
  - `Subscribes-to:: [[OpenAI]]`
  - `Covers:: [[GPT-4]]`
  - `Tier:: Pro`
  - `Monthly-Cost:: 20 USD`
  - `Renewal-Date:: 2026-07-01`
  - `Subscription-Status:: active`

### #Account

**Pattern:** Vendor / Account / Subscription Quadrifurcation — reify the tenant as a junction node between the legal vendor, the delivery platform, and the financial contract. Demonstrates the Implicit Default Custody rule (Scenario A: personal default — `Held-by::` and `Assigned-to::` are omitted) and Scenario B: corporate deviation (explicit override).

**Scenario A — Personal Default (the implicit Operator):**

- **Vendor** (`#Organization`): `[[GitHub]]` — the legal entity; carries no account or subscription state
- **Delivery platform** (`#Software`): `[[GitHub.com]]` — the web surface
- **Tenant** (`#Account`): `[[Alex — Personal GitHub]]` — the reified credential profile (objective-actual-mutable, audited, page-native)
  - `Account-ID:: alex-personal`
  - `Username:: alexcodes`
  - `URL:: https://github.com/alexcodes`
  - `Status:: active`
  - `Hosted-by:: [[GitHub.com]]`
  - `Held-by::` _omitted — implicit Operator custody per §VI_
  - `Assigned-to::` _omitted — implicit Operator seat per §VI_
- **Contract** (`#Subscription`): `[[GitHub Pro — Personal]]` (objective-actual-mutable, audited, cyclic-reset)
  - `Subscribes-to:: [[GitHub]]`
  - `Covers:: [[Alex — Personal GitHub]]` — contract covers the specific tenant account
  - `Tier:: Pro`
  - `Monthly-Cost:: 4 USD`
  - `Renewal-Date:: 2026-07-01`
  - `Subscription-Status:: active`

**Scenario B — Corporate Deviation (explicit override):**

- **Tenant** (`#Account`): `[[Alex — Acme Jira]]` (objective-actual-mutable, audited, page-native)
  - `Username:: alexcodes`
  - `URL:: https://acme.atlassian.net`
  - `Status:: active`
  - `Hosted-by:: [[Acme Atlassian Cloud]]`
  - `Held-by:: [[Acme Inc.]]` — _explicit deviation: the Org holds the tenant_
  - `Assigned-to:: [[Alex]]` — _explicit deviation: Operator occupies the seat held by another entity_

> **Why the split matters:** A `#Person` node holding `[[Alex — Personal GitHub]]` and `[[Alex — Acme Jira]]` does not lose its edge-to-state binding. If `Username::` were stacked on `#Person`, both accounts would share the same property slot and the personal/corporate distinction would collapse on the first `Username::` update. See `manifesto.md` ADR-0020 and §VI (Deviation Properties and Implicit Default Custody) for the architectural rationale.

---

## 2. Storage Topology Examples

### #Artifact

**Pattern:** Catalog entry for media — bridges conceptual identity with the physical or logical location of the binary via the Same-Name Page Protocol.

- **File** (`#File`): `[[ddia.epub]]` — the actual binary on disk
- **Artifact** (`#Artifact`): `[[Designing Data-Intensive Applications — Artifact]]` (objective-actual-mutable, audited)
  - `Attaches:: [[ddia.epub]]`

---

## 3. The Null-Delta Classification Test (v26.3)

The Null-Delta Syntactic Exemption (ADR-0021, `manifesto.md` §IX.X) allows silent in-place edits for clerical corrections while keeping the Mutation Tax in force for structural changes. This section provides worked examples of the classification test.

### The Two-Binary-Test

Apply two binary tests to every edit on an `audited` node:

1. **Schema-Property Test:** Does the edit touch any schema property (`Status::`, `Deadline::`, `Monthly-Cost::`, `Outcome::`, `Validity::`, or any other property defined in `tag-definitions.md`)? If YES → **structural** → taxable.
2. **Meaning-Alteration Test:** Does the edit alter the meaning of any assertion, conclusion, outcome statement, or evaluative judgment in the narrative? If YES → **structural** → taxable.

If both answers are NO, the edit is a **clerical correction** → exempt → execute silently in-place.

### Worked Examples

**Exempt — Clerical Corrections (silent in-place):**

| Edit | Reason for Exemption |
| :--- | :--- |
| `teh` → `the` | Touches only spelling; no schema property; no meaning change. |
| `[link](htttps://example.com)` → `[link](https://example.com)` | Touches only URL formatting; no schema property; no meaning change. |
| `, and` → `,and` (whitespace correction) | Touches only whitespace; no schema property; no meaning change. |
| `Chat Gpt` → `ChatGPT` (proper-noun capitalization) | Touches only capitalization of a proper noun; no schema property; no meaning change. |
| Reformatting a bullet list's indentation | Touches only markdown visual formatting; no schema property; no meaning change. |
| Removing a duplicate word ("the the") | Touches only redundancy; no schema property; no meaning change. |

**Taxable — Structural Changes (require `#Mutation` or paired discharge):**

| Edit | Reason for Taxation |
| :--- | :--- |
| `Status:: doing` → `Status:: done` | Fails Schema-Property Test: `Status::` is a schema property. Discharged by paired `#Closure` log. |
| `Monthly-Cost:: 20 USD` → `Monthly-Cost:: 25 USD` | Fails Schema-Property Test: `Monthly-Cost::` is a schema property. Requires `#Mutation` with `Before::` / `After::` / `Property::`. |
| `Validity:: accepted` → `Validity:: contested` | Fails Schema-Property Test: `Validity::` is a schema property. Discharged by paired `#Decision` or `#Retraction` log. |
| "the project succeeded" → "the project partially succeeded" | Fails Meaning-Alteration Test: outcome statement changed. Requires `#Mutation` with `Mutates::` + `Reason::`. |
| "I made a mistake" → "I made a misstep" | Fails Meaning-Alteration Test: evaluative judgment (mistake = error) altered. Requires `#Mutation` (or `#Assessment` per §IX). |
| "I think X is true" → "I think X is true because Y" (added reasoning) | Fails Meaning-Alteration Test: an assertion was added. Requires `#Mutation` with `Reason::` explaining the addition. |

### Boundary Cases

| Edit | Classification | Rationale |
| :--- | :--- | :--- |
| Capitalization that changes the entity name's canonical form ("My toyota" → "My Toyota") | **Clerical** | Capitalization of proper nouns is rendering, not assertion. Preserve meaning. |
| Adding a missing article ("went to store" → "went to the store") | **Clerical** | Grammar correction; no meaning change. |
| Tightening phrasing without changing content ("in order to" → "to") | **Clerical** | Style refinement; no meaning change. |
| Changing tense ("I ran" → "I run") | **Structural** | Fails Meaning-Alteration Test: tense change alters when the event is asserted to have occurred. |

### Verification Workflow (Audit 8)

After performing a silent in-place edit on an `audited` node, the operator should periodically run Audit 8 (Null-Delta Abuse Check, `manifesto.md` §XIII) to verify the edit remained within the clerical-correction scope. Detection method: diff analysis or post-hoc content review. The previous detection heuristic — querying the platform `Updated` field for un-audited in-place edits — is no longer reliable after ADR-0021; the heuristic must be content-based (does the edit touch a schema property or change meaning?).

If Audit 8 surfaces a false classification (semantic change disguised as clerical), append a retroactive `#Mutation` log per §IX, citing the false clerical classification in `Reason::`.
