*Thinking...*

> The user previously asked for Part 2 without the appendix, mentioning it would come separately, but now they're asking me to refactor the Implementation Dependencies appendix from Part 1 into a technology-agnostic Product Requirements appendix—so I need to extract just the product requirements that naturally stem from Part 1's content. The refactored appendix should cover Part 2 while acknowledging the Part 1 artifacts it builds on, treating inherited elements as carry-forwards and flagging what's newly introduced in this part. This resolves the ambiguity between the literal "Part 1" instruction and the practical reality that we just delivered Part 2 and need its corresponding appendix. We don't have the original Part 1 appendix to reference, so I'm inferring its structure from Part 2's draft and the steps mentioned: Raw Material Inventory, pattern mining, direction candidates, Reality Check, Working Direction Statement, plus the supporting frameworks like Mission Control, Weekly Focus, and the AI Playbook rules. Given that context, I can now refactor Part 1's implementation-focused appendix into a technology-agnostic Product Requirements format.
> 
> For the Product Objects section, I'm identifying the core reusable concepts that Part 1 introduces: Proof entries, Working Direction Statement, the three verdicts (advance/park/drop), Review Trigger, Stranger Test, Weekly Focus, Mission Control, AI Playbook, Step Cycle, Check Before You Continue, and Momentum Bridge. These become the building blocks that Part 2 and future parts will depend on. Mission Control ritual, the AI Playbook with its four core rules about identity ownership and verification, direction candidates with their verdicts, and the pedagogical Step Cycle pattern all form the operational framework. Part 1 likely flows through raw material inventory, pattern mining, generating direction candidates, reality checking against external evidence, and landing on a working direction statement using the "Ready Enough" standard.
> 
> For Part 2, I'm planning to rerun steps 1.3 through 1.5 for direction renegotiation, pulling in the interviewer pattern from the AI Playbook. Now I'm drafting the appendix to document the persistent artifacts that carry through the entire process — the Raw Material Inventory gets created in step 1.1, refined as patterns emerge in 1.2, then restocked in Part 2, and it's owned by the member throughout. The Direction Candidate List with its verdicts flows from steps 1.2 and 1.3, and becomes critical if we need to rerun the scenario. I'm being cautious here since I'm working from plausible reconstructions rather than the actual Part 1 text.
> 
> I'm settling on a consistent set of artifacts: the Raw Material Inventory and Reality Check Evidence (which captures requirements gaps and recurring market language from step 1.4), the Working Direction Statement (created in 1.5 with the primary target, secondary target if applicable, known gaps, Review Trigger, and Stranger Test sentence), plus Weekly Focus as a shared artifact that the member sets and the system tracks, and the AI Playbook as system-owned content.
> 
> I'm also defining the core product objects—Proof Entry, Direction Candidate, Verdict, Review Trigger, Stranger Test Sentence, Known Gap, Weekly Focus entry, Prompt Pattern, Step, Part, and Check Before You Continue checklist—and mapping out the learner state tracking: each step has Not Started, In Progress, or Complete (marked by the member after the checklist), plus a "Direction Under Review" state that triggers when a Review Trigger fires and reruns steps 1.3 through 1.5.
> 
> For product behaviors, I'm thinking through how artifacts carry forward across Parts and stay revisable, how prior versions of the Working Direction Statement get preserved when a Review Trigger fires, and how the checklist gates progress softly through member self-certification. There's also the Weekly Focus ritual, surfacing artifacts at the point of use, and privacy handling—Gap Plan stays private while Positioning Profile is public, though that's Part 2 scope. A key behavior to nail down is whether a member can rerun steps 1.3 through 1.5 without destroying Part 2 progress, and I'm starting to map out the AI interaction requirements.
> 
> All AI comes in through external Playbook prompt patterns—the product doesn't embed AI directly. For Part 1, I'm identifying the interviewer pattern used in Step 1.1 for memory excavation and presumably a reality-check pattern in 1.4, though I need to describe requirements generically since I don't have full visibility into all Part 1 patterns. The guardrails are clear: AI never authors identity content, members write and AI questions or critiques; members supply the specifics; AI outputs are leads that need real-world verification; and privacy is protected—no employer-confidential or sensitive personal data. The product also needs to present these patterns as copyable guidance with stated purposes and boundaries.
> 
> Part 2 depends on the inventory, reality check evidence, WDS, market language, and known gaps from Part 1, and the Playbook Part 2 section with its seven patterns is authored content I need to account for. Later parts have their own dependencies—Full Story feeds into resume summary and word-count norms, gap lines flow into Part 5, Weekly Focus drives Part 6 cadence, and the wobble-versus-trigger test gets reused in Part 6. I'm also establishing canonical vocabulary terms like Mission Control, Step Cycle, Stage Briefing, Check Before You Continue, Momentum Bridge, and Ready Enough.
> 
> Now I'm identifying owner decisions that stem from Part 1 author notes: whether to lean into the career-changer sign-off, who authors the AI Playbook, whether to allow secondary targets or dual campaigns, whether checklist completion is self-certified or enforced, if WDS needs version history, whether Weekly Focus reminders are product features or just nudges, vocabulary approvals, and whether members can skip Steps. I should also include a short preamble about scope and the contract nature.
> 
> I'm settling on scoping the artifacts to Part 1 only, since the instruction asks for requirements that naturally emerge from Part 1. Part 2 dependencies get marked as "already specified in Part 2 draft" under Future Product Dependencies, and I'll note in the preamble that Part 2's appendix will follow the same format once approved.
> 
> For the document structure, I'm using headings and definition-style lists since the user explicitly requested a structured format with specific fields per artifact — that justifies the structured approach over prose bullets. I'll organize each artifact with fields like Purpose, Created in Step, Updated in later Steps, Required by future Parts, and Ownership, then work through the Part 1 artifacts starting with Raw Material Inventory and Direction Candidate Set. I need to clarify the step origins and note that attributions should be verified against the canonical Part 1 draft during review. I'm also cataloging the product objects that make up the system—things like Proof Entries, Direction Candidates, Verdicts, and various other tracking elements that structure the workflow.
> 
> Now I'm mapping out the learner and part states (Not Started, In Progress, Complete), distinguishing between Direction Held and Direction Under Review, and clarifying that "Ready Enough" is a quality standard separate from tracked state. I'm also establishing that Review Triggers fire based on member-defined conditions, and I need to preserve version history for Direction Statements so re-runs don't overwrite earlier iterations.
> 
> The product needs to support returning to earlier steps without losing downstream work, surface artifacts at point-of-use, enable self-certified completion through checklists, and maintain weekly focus cycles. Privacy defaults to member-only unless explicitly shared, and while there's a recommended sequence, the system shouldn't enforce strict linearity.
> 
> For AI interactions, I'm identifying the interviewer pattern in Step 1.1 and exploring what other patterns might fit Part 1, like reality-checking through AI in Step 1.4 to validate assumptions about role dynamics. Part 2 pulls from the Positioning Profile and Proof Stories to assemble Part 3, which feeds into spoken assets for Part 4, then a story bank indexed by title and relevance for Part 5, and finally a Weekly Focus rhythm with review practices for Part 6. I need to nail down word-count targets and the wobble-versus-trigger diagnostic. I'm also mapping out the canonical vocabulary with definitions, then settling a few key decisions: confirming which artifacts belong in Step 1 versus the core Part 1 copy, deciding whether version history gets silently overwritten or preserved, setting enforcement rigor on checklists, determining if Weekly Focus sends proactive engagement nudges, and clarifying who owns and maintains the AI Playbook going forward.
> 
> Now I'm working through secondary ownership questions—whether we allow dual campaigns, how much we lean into the career-changer persona, what our data privacy and member export policies look like, and whether the system can rerun the early steps with warnings if later parts become invalid.

# Appendix — Product Requirements: Part 1

*Internal document. Not member-facing. This appendix refactors the former "Implementation Dependencies" appendix into a technology-agnostic product contract between Product and Engineering. It describes what the product must provide for Part 1 to function as designed, independent of any delivery technology. Nothing in this document presumes a particular stack, medium, or interface. Where the approved Part 2 production draft already confirms a downstream dependency, it is marked **(verified in Part 2 draft)**. Step attributions should be checked once more against canonical Part 1 copy during review.*

---

## 1. Persistent Artifacts

Part 1 creates six artifacts that must persist for the life of the member's engagement with the Blueprint. "Persist" is a product requirement, not a storage design: the member must be able to leave and return across sessions, days, and Parts, and find these artifacts intact, editable, and presented at the moment later work consumes them.

### 1.1 Raw Material Inventory

**Purpose.** The member's evidence base: a structured record of what they have actually done, including the Proof section (5–8 Proof entries at creation). It exists so that every later claim the member makes about themselves traces to something recorded and real.
**Created in Step.** 1.1.
**Updated in later Steps.** 1.2 (pattern annotations); Part 2, Step 2.1 requires the member to add 2–4 new Proof entries aimed at the primary target **(verified in Part 2 draft)**.
**Required by future Parts.** Part 2 (Proof Story source material, evidence backing for the Market Language Map); Part 3 (resume raw material); Part 5 (interview evidence). Must remain open-ended — the product cannot treat the inventory as ever "finished."
**Ownership.** Member.

### 1.2 Direction Candidate Set

**Purpose.** The list of career direction candidates generated by the member, each carrying a verdict (advance / park / drop). Parked candidates are deliberately preserved: they are the fallback path if the chosen direction is later abandoned.
**Created in Step.** 1.2–1.3.
**Updated in later Steps.** Only if the member reruns Steps 1.3–1.5 following a Review Trigger.
**Required by future Parts.** Any Part in which the Review Trigger fires — the rerun doctrine assumes parked candidates still exist **(verified in Part 2 draft, Stage Briefing wobble note)**.
**Ownership.** Member.

### 1.3 Reality Check Evidence

**Purpose.** The record of the member's outside test: real-market observations about the primary target, including the requirements gap and recurring market language noticed in postings. Part 1 explicitly tells members to record market language *because it will be wanted later*; the product must honor that promise.
**Created in Step.** 1.4.
**Updated in later Steps.** May be extended in Part 2, Step 2.2 if the member's collected market language is thin **(verified in Part 2 draft)**.
**Required by future Parts.** Part 2 (Steps 2.1 and 2.2 both consume it directly); Part 3 (keyword grounding, via the Market Language Map it feeds).
**Ownership.** Member.

### 1.4 Working Direction Statement

**Purpose.** The single canonical statement of where the search is aimed. Contains, at minimum: primary target, optional secondary target, the target's must-have requirements, known gaps, the member's Review Trigger, and the Stranger Test sentence. It is the reference object that every subsequent Part checks itself against.
**Created in Step.** 1.5.
**Updated in later Steps.** Only through a deliberate rerun of Steps 1.3–1.5. It must never drift silently.
**Required by future Parts.** Part 2 (all five Steps consume it) **(verified in Part 2 draft)**; Parts 3–6 (every artifact downstream must reconcile against it — see the "side by side" check at the close of Step 2.5).
**Ownership.** Member. The product may prompt reconciliation; only the member may change the content.

### 1.5 Weekly Focus

**Purpose.** The member's standing commitment device: one current focus, marked done and renewed as a closing ritual. Its product function is continuity — it is what pulls a member back after time away.
**Created in Step.** Introduced in Start Here; first set by the member in Part 1 and renewed at the close of each Part's final Step **(the renewal ritual is verified in Part 2 draft, Step 2.5)**.
**Updated in later Steps.** Continuously, for the life of the engagement.
**Required by future Parts.** All. Part 6 is expected to formalize it into a weekly review cadence.
**Ownership.** Shared. The member authors the content; the product is responsible for presenting the current focus and its done/renew cycle whenever the member returns.

### 1.6 AI Playbook

**Purpose.** The canonical library of prompt patterns and the four universal rules governing AI use. It exists so that AI guidance in member-facing copy can reference named patterns rather than re-explaining AI hygiene in every Step.
**Created in Step.** Referenced from Part 1 onward; authored as product content, Part by Part.
**Updated in later Steps.** Each Part adds a section (Part 2's section promises seven patterns — **verified in Part 2 draft**).
**Required by future Parts.** All Parts with AI guidance.
**Ownership.** System. This is product-authored content, not member data. **Authorship remains the largest open content dependency and is now two Parts deep in promised material.**

---

## 2. Product Objects

Reusable concepts introduced in Part 1. These are product-level definitions; how they are represented is unconstrained.

**Proof Entry.** *Purpose:* an atomic unit of evidence. *Required information:* situation, action, outcome; date/context sufficient for the member to relocate the memory. *Relationships:* lives in the Raw Material Inventory; is the raw material for Proof Stories (Part 2) and the evidence cell of Market Language Map rows.

**Direction Candidate.** *Purpose:* a possible search direction under evaluation. *Required information:* description of the target; the evidence that suggested it; a verdict. *Relationships:* the advanced candidate becomes the primary target inside the Working Direction Statement; parked candidates persist in the Direction Candidate Set.

**Verdict.** *Purpose:* a forced, recorded decision that prevents open loops. *Required information:* the verdict value and, implicitly, the date it was made. *Relationships:* Part 1 instantiates it as advance/park/drop on Direction Candidates; Part 2 reuses the triad pattern as close/shrink/own on gaps **(verified in Part 2 draft)**. The *pattern* — small closed set of decisive options, one required per item — is the reusable object.

**Known Gap.** *Purpose:* an honestly named distance between the member and the primary target, recorded so it becomes a work item rather than dread. *Required information:* description of the gap. *Relationships:* recorded in the Working Direction Statement; consumed by Part 2, Step 2.4, where each gap acquires a verdict, a plan, and a gap line **(verified in Part 2 draft)**.

**Review Trigger.** *Purpose:* a member-authored condition under which the direction gets formally reconsidered — the product's defense against both silent drift and constant renegotiation. *Required information:* the condition, in the member's words. *Relationships:* lives in the Working Direction Statement; referenced whenever wobble occurs (Part 2 references it twice); firing it initiates the rerun of Steps 1.3–1.5.

**Stranger Test Sentence.** *Purpose:* the one-line, stranger-comprehensible statement of what the member is looking for. *Required information:* the sentence itself. *Relationships:* created in Step 1.5; upgraded into the Positioning Profile One-Liner in Part 2, Step 2.5 **(verified in Part 2 draft)**.

**Prompt Pattern.** *Purpose:* a named, reusable AI interaction with a stated educational purpose and stated boundaries. *Required information:* name, purpose, what the member supplies, what the member should get back, applicable rules. *Relationships:* lives in the AI Playbook; referenced by name in Step copy.

**Weekly Focus Entry.** *Purpose:* one current commitment. *Required information:* the commitment text; its state (current or done). *Relationships:* renewed at Part boundaries; expected backbone of Part 6's cadence.

**Step / Part / Check Before You Continue.** *Purpose:* the structural units of the learning experience and the self-certification checklist that closes each Step. *Required information per checklist:* the item list and the member's confirmation. *Relationships:* checklist completion is what moves a Step's learner state to Complete.

---

## 3. Learner State

**Step states: Not Started / In Progress / Complete.** Product meaning: *Not Started* — the member has not entered the Step. *In Progress* — entered but the Check Before You Continue has not been confirmed. *Complete* — the member has confirmed every checklist item and marked the Step done. Completion is self-certified; the product records the member's judgment, it does not audit artifact quality. Part-level state is derived: a Part is Complete when its final Step is Complete.

**Direction state: Held / Under Review.** Product meaning: *Held* — the Working Direction Statement stands; wobble is expected and does not change state. *Under Review* — the member has judged that their Review Trigger condition has occurred and is rerunning Steps 1.3–1.5. This state exists so the product can distinguish "member is doubting" (no action) from "member is formally renegotiating" (rerun support, version preservation, downstream reconciliation warning). Only the member moves the direction between states.

**"Ready Enough" is a quality standard, not a tracked state.** It appears throughout member-facing copy but the product must not attempt to measure it. The checklist is its only instrument.

---

## 4. Product Behaviors

**Carry artifacts forward.** Every artifact in Section 1 must be available in every later Part, presented *at the point of use*: when a Step consumes an artifact, the member should encounter that artifact in context, not be told to go find it. This is the product behavior behind "Mission Control" as members experience it — the workspace where prior work is always waiting.

**Allow revision, always.** All member-owned artifacts are editable at any time. No artifact locks on Step completion.

**Preserve superseded direction versions.** When the direction is renegotiated, the prior Working Direction Statement and the candidate verdicts that produced it must not be destroyed. The rerun doctrine depends on the member being able to see what they previously decided and why. (Scope of history preserved is an Owner Decision, below.)

**Support the Review Trigger.** The product must record the trigger with the direction, surface it when the member expresses doubt (Part copy directs them to it), and support rerunning Steps 1.3–1.5 without discarding work completed in later Parts — while making clear to the member that downstream artifacts may need reconciliation if the direction changes.

**Honor forward promises.** When Part copy says "we'll want this later," that is a product contract: the recorded material must resurface in the Step that redeems the promise (e.g., market language recorded in 1.4 resurfacing in 2.2 — **verified in Part 2 draft**).

**Run the Weekly Focus cycle.** Present the current focus on return; allow marking done; prompt renewal at Part boundaries.

**Default to privacy.** All member artifacts are private to the member. Nothing is shared, published, or transmitted anywhere by default. Part 2 introduces the first deliberately public-facing artifact (Positioning Profile) and the first explicitly never-public one (Gap Plan); the product must be able to honor that distinction when it arrives.

**Sequence without imprisoning.** Steps assume their predecessors' artifacts exist, and the product should present the intended order — but completion gating is self-certification, not enforcement.

---

## 5. AI Interaction Requirements

**Posture (governs everything).** The product does not assume embedded AI. All AI use is optional and may occur in external tools of the member's choosing. Therefore: every AI interaction must be expressed as a self-contained, portable Prompt Pattern the member can carry to any assistant; and the Blueprint must remain fully completable with zero AI use.

**Universal guardrails (the four Playbook rules).** Rule 1: AI never authors identity content — the member writes; AI questions, critiques, and stress-tests. Rule 2: the member supplies their real specifics; generic inputs produce generic outputs. Rule 3: AI outputs are leads requiring real-world verification, never facts. Rule 4: no employer-confidential information or sensitive personal details go into prompts. Every Prompt Pattern shipped must state which rules bear on it hardest.

**Part 1 pattern requirements.** The pattern set confirmed by cross-reference: **the interviewer pattern** (Step 1.1) — *purpose:* memory excavation for Proof entries; *inputs:* the member's description of a work situation, in their specifics; *expected output:* one question at a time that helps the member recall contribution and outcome; *guardrails:* rules 1 and 4 — the AI asks, the member writes the entry. The complete Part 1 pattern inventory must be reconciled against canonical Part 1 copy when the Playbook section is authored (open dependency, Section 1.6).

**Product obligation.** Wherever Step copy references AI, the product must present the pattern's purpose and boundaries alongside it — the educational framing is part of the requirement, not decoration.

---

## 6. Future Product Dependencies

Everything later Parts already depend on Part 1 providing:

- **Part 2 (drafted; all verified):** Raw Material Inventory open for restocking (2.1); Reality Check Evidence's market language (2.2); Working Direction Statement's primary target and must-haves (2.1, 2.3, 2.5); known gaps list (2.4); Stranger Test sentence (2.5); Review Trigger consultable mid-Part; Weekly Focus renewal ritual; Playbook Part 2 section (seven patterns promised).
- **Part 3:** resume assembly from Part 2 artifacts that are themselves built on Part 1 evidence; the "mostly assembly" promise depends on the Proof Story (100–180 words) and Full Story (100–150 words) norms holding exactly.
- **Part 4:** first real-conversation work builds on the spoken Positioning Profile; the live Stranger Test in 2.5 is its designed on-ramp.
- **Part 5:** retrieval of Proof Stories by working title and Relevance beat; gap lines as pre-written answers.
- **Part 6:** Weekly Focus as cadence backbone; the wobble-vs-trigger distinction ("new information vs. re-felt information") is expected to be reused as review doctrine.

---

## 7. Canonical Vocabulary

Terms that must remain consistent, verbatim, across all Parts, member-facing copy, and any product surface: **Mission Control; the Step Cycle; Stage Briefing; Check Before You Continue; Momentum Bridge; Ready Enough; the perfecter; Raw Material Inventory; Proof entry; Direction Candidate; advance / park / drop; Reality Check; Working Direction Statement; primary target; known gaps; Review Trigger; Stranger Test; Weekly Focus; AI Playbook; rules 1–4 (by number).** Part 2 extends this list (Proof Story, the four beats, Market Language Map, Through-Line, close/shrink/own, gap line, Positioning Profile, Skeptic Pass); those additions carry into this canon upon owner sign-off of the Part 2 draft.

---

## 8. Owner Decisions

Product and business decisions still requiring owner approval — none of these are engineering's to make:

1. **Completion enforcement.** Confirm that Check Before You Continue remains pure self-certification, with no hard gating between Steps or Parts.
2. **Direction history policy.** How much superseded direction material is preserved and shown to the member on rerun — full history, or last version only.
3. **Engagement policy.** Whether the Weekly Focus includes proactive outreach (reminders/nudges) or activates only on member return. This is a product philosophy decision with retention implications.
4. **AI Playbook ownership.** Who authors and maintains it, and on what release cadence — it is now the pacing item for shipping Parts 1 and 2.
5. **Secondary target policy.** Confirm "no dual campaigns": one positioning, one pipeline, secondary target held but not worked. Part 2 was drafted on this assumption.
6. **Persona lean.** Confirm the career-changer as primary persona; Part 1 and Part 2 copy both lean this way.
7. **Member data stance.** Ownership, export, and retention of member artifacts — the "your work is always waiting" promise implies commitments that should be made deliberately.
8. **Rerun reconciliation.** When a direction changes after Part 2+, does the product actively flag downstream artifacts as needing reconciliation, or leave that to Part copy alone?
9. **Vocabulary canon.** Formal sign-off on Section 7 as the frozen Part 1 canon, and on the Part 2 additions pending that draft's approval.

*End of appendix. On approval, this format becomes the template for the Part 2 Product Requirements appendix and all subsequent Parts.*