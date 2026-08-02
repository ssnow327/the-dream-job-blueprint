*Thinking...*

> I need to write a PRD for Part 6 that maintains consistency with the earlier parts—Direction Statement, Proof Story Library, Filter, Scorecard, Salary Expectations, Question Library, Conversation lifecycle, and the Opportunity object—while keeping it technology-agnostic and matching the established style across all the documentation.

# Dream Job Blueprint — Part 6: The Offer & The Decision

**Product Requirements Document — Version 1**
**Status: Internal product artifact. Not member-facing.**
**Source of truth: Part 6 production draft (approved)**

---

## Scope

Part 6 is the culmination of the search arc of Dream Job Blueprint. Every capability built in Parts 1–5 — direction, evidence, presence, opportunity judgment, and conversational practice — was constructed so that it could be spent well at the moment an offer arrives. Part 6 is where the member spends it. It is the emotional climax of the Blueprint and, deliberately, the Part where the member's judgment operates under the most pressure it will face anywhere in the product.

The transformation Part 6 is responsible for: **the member decides — the offer does not decide for them.** Concretely, the member learns to read an offer as a document rather than a verdict, to detect and correct flattery distortion using their own pre-offer written judgment, to negotiate as a professional conversation using the existing Part 5 conversation system, to document a decision before acting on it, and to close a search honestly and completely.

Part 6 introduces almost no new machinery by design. It reuses the reading discipline of Part 4, the filter and verdict system of Part 4, the conversation lifecycle of Part 5, and the compensation position established across Parts 4–5. The product's obligation in this Part is less to provide new capabilities than to surface existing artifacts at the exact moments the member's emotions would otherwise override them.

Part 6 intentionally **ends the search without ending the Blueprint.** The Part closes on a deliberate reframe: the member's artifacts are not search tools but the first version of a permanent career system. The final artifact of Part 6 — the Search Retrospective — is written as a hinge, and its last section explicitly produces raw material for Part 7.

**Explicitly out of scope for Part 6:** long-term career stewardship, ongoing artifact maintenance cadences, annual direction reviews, network warmth practices, continuous professional development, and any behavior that occurs after the member starts the new role. All of these belong to Part 7 — The Career System. Also out of scope: legal or financial advice of any kind, jurisdiction-specific contract interpretation, and any product behavior that renders, recommends, or ranks an accept/decline decision on the member's behalf.

---

## Product Scope

Part 6 requires the product to support five sequential steps: Offer Deconstruction (6.1), the Offer Verdict (6.2), the Negotiation Conversation (6.3), the Decision (6.4), and Closing the Search (6.5). The Part produces six persistent artifacts and formally closes the Opportunity Pipeline established in Part 4.

Part 6 is the first Part whose steps may be triggered by an external event (an offer arriving) rather than by the member's own pacing. The product must accommodate a member who arrives at Part 6 under a real deadline, potentially before completing it in sequence, without abandoning the educational scaffolding. See Product Behaviors and Owner Decisions.

Part 6 must also gracefully support the member who receives no offer during their engagement with the Blueprint, the member who receives multiple simultaneous offers, and the member whose honest outcome is a declined offer. All four paths are first-class outcomes. A declined offer, decided on the member's own filter and documented in a Decision Record, is defined by the curriculum as a *success*, and the product must treat it as one in tone, sequencing, and any celebratory or completion behavior.

---

## Dependencies from Previous Parts

Part 6 consumes the following existing artifacts and capabilities. Each must be retrievable at the moments specified in the Step Requirements.

1. **Direction Statement (Part 1).** Referenced during the Offer Verdict and the Decision Record, and formally revisited in the Search Retrospective.
2. **Proof Story Library (Part 2).** Supplies negotiation rationale (evidence of value) during Negotiation Prep.
3. **Opportunity object with verdict timeline (Part 4).** Part 6 depends critically on the existence of dated, pre-offer verdict entries. The flattery-distortion mechanic of Step 6.2 is impossible without them.
4. **Personal Filter and Scorecard (Part 4).** Re-run in Step 6.2; formally amendable in Step 6.4.
5. **Compensation floor and verified market ranges (Part 4).** The member's negotiation position; retrieved, not invented, in Step 6.3.
6. **Salary Expectations artifact and rehearsed formulations (Part 5).** Direct inputs to Negotiation Prep Notes.
7. **Conversation lifecycle — Prep Notes, Performance, Debrief (Part 5).** Reused without modification as the container for the negotiation.
8. **Question Library (Part 4/5).** Receives the questions generated by the "missing" and "unclear" piles of the Offer Deconstruction.
9. **Contacts and Conversation History (Part 5).** Consumed during pipeline closing (thank-you loop) and the Search Retrospective (reading debrief history end to end).
10. **Opportunity Pipeline (Part 4).** Part 6 is where every open Opportunity receives a terminal state.

If a member reaches Part 6 with missing dependencies (e.g., no pre-offer verdict exists for the offering company), the product must degrade gracefully: the step proceeds, the member is told plainly what the missing artifact would have provided, and the gap is captured as a lesson for the Search Retrospective rather than silently ignored. This is itself an educational moment and should be treated as one.

---

## Step Requirements

### Step 6.1 — Reading the Offer (Offer Deconstruction)

1. The product must allow the member to create an **Offer Record** attached to an existing Opportunity. An Opportunity may hold more than one Offer Record over time (e.g., pre- and post-negotiation terms); the record must be versionable or amendable such that the negotiation's outcome can be reflected without destroying the original terms. Preserving the original terms is educationally required — the delta between initial and final terms is evidence the member earned.
2. The Offer Record must structure the member's reading into the four piles defined by the curriculum: **guaranteed, conditional, missing, unclear.** The four-pile structure is a teaching instrument, not a data convenience, and must be presented as such — the member sorts, the product does not pre-sort.
3. The product must teach, before the member's first deconstruction, the core distinction: conditional compensation is real but is not guaranteed compensation, and the two must never be presented or totaled as one number. The product itself must never sum guaranteed and conditional values into a single figure anywhere it displays or summarizes an Offer Record.
4. The deconstruction must be time-boxed in the same manner as the Part 4 Posting Read, with the same rationale offered to the member: bounded, deliberate reading beats anxious rereading.
5. Items in the "missing" and "unclear" piles must be convertible into entries in the member's existing Question Library with minimal friction, preserving their link to the originating Offer Record.
6. The product must reinforce, at the moment of deconstruction, the rule that verbal promises not present in the written offer belong in the "missing" pile.
7. The Offer Record must be dated and must join the Opportunity's permanent history.

### Step 6.2 — The Offer Verdict

8. Before the member records a post-offer verdict, the product must **surface the most recent pre-offer verdict for that Opportunity, in the member's own original words, with its date.** This is the single most important product behavior in Part 6. The member must encounter their calm past judgment before recording their pressured present one.
9. The member must then re-run the Opportunity through their existing Filter and Scorecard, incorporating conversation learnings and the Offer Record.
10. The Offer Verdict must include a required written answer to the question: *"What changed between the old verdict and this one — the evidence, or my feelings?"* This field is mandatory and member-authored; the product may not draft it.
11. The product must present, in the step's teaching content, the legitimacy of both a downgraded verdict and a declined offer. The tone must never presume acceptance is the goal state.
12. **Multiple simultaneous offers:** the product must support holding concurrent Offer Records across Opportunities and must sequence comparison as the curriculum dictates — each offer against the member's filter first; head-to-head comparison only among offers that clear it. Any side-by-side view of offers the product provides must be built from the member's Offer Records and Scorecards, not from raw offer terms alone, and must be available only after per-offer verdicts exist.
13. The Offer Verdict joins the Opportunity's verdict timeline as its final or near-final entry.

### Step 6.3 — The Negotiation Conversation

14. A negotiation must be created and handled as a **Conversation** of the existing Part 5 type, at a designated highest-stakes level, with the full lifecycle intact: Prep Notes before, performance outside the product, Debrief after. No new object type is introduced; this reuse is an explicit product requirement, because the educational message is "you already have the system for this."
15. Negotiation Prep Notes must scaffold exactly three components: the member's **position** (retrieved from the existing Salary Expectations artifact and compensation floor — the product should surface these, not ask the member to restate them from memory), the member's **ranked asks beyond salary** (with product guidance that two to three ranked asks is the target and that unranked lists of many asks are a prep failure), and the member's **rationale** (anchored to verified ranges and Proof Stories, with product-level reinforcement that rationale is evidence, never need, apology, or ultimatum).
16. The product must offer the established AI role-play pattern at escalating difficulty (friendly, evasive, firm counterpart) including the specific hard branches named in the curriculum: the flat no, the exploding deadline, and "that's the best we can do."
17. The step's teaching content must deliver the two curriculum truths verbatim in spirit: professional asking is safe, and pressure is data. Where a member records that they experienced an unreasonable deadline or a hostile response to a professional ask, the product should prompt them to log it as filter evidence on the Opportunity.
18. The Negotiation Debrief follows the standard three-move Debrief. Where terms changed, the product must route the member back to update the Offer Record (per requirement 1) and prompt a verdict re-run.

### Step 6.4 — The Decision

19. The product must provide the **Decision Record**: a one-page, member-authored artifact following the curriculum's template — the decision and its *because*, the strongest supporting evidence, the strongest worry and why the member proceeds anyway, and the six-month success prediction. All fields are mandatory and none may be AI-drafted. An incomplete *because* is defined by the curriculum as an incomplete decision; the product should reflect this by treating the Decision Record as complete only when every field is answered, while never blocking the member from taking as long as they need.
20. The Decision Record must be written **before** the member communicates their answer to the company, and the product's sequencing and language must establish this ordering as the practice. The product cannot enforce external behavior; it can and must teach and sequence toward it.
21. Declining must be supported as a fully equal path: the Decision Record template works identically for a decline, and the step's content must include the professional-decline guidance (prompt, warm, brief, grateful). Contacts associated with a declined Opportunity must persist undisturbed in the member's network.
22. **Filter amendment:** where the member's gut and filter disagree, the product must support the honest resolution path defined in the curriculum — an explicit, dated amendment to the Personal Filter, recorded in the member's words, made *before* the decision is finalized. The product should make silent override visible to the member's future self by keeping filter versions dated. It must never prevent the member from deciding as they choose.
23. The six-month prediction must persist in a form Part 7 can later resurface (see Future Product Dependencies).

### Step 6.5 — Closing the Search

24. The product must support assigning a terminal state to every open Opportunity in the Pipeline (e.g., accepted, declined-by-member, withdrawn, closed-notified), and the closing step is not complete until no Opportunity remains open. Terminal states and their dates join each Opportunity's permanent history; closed Opportunities are never deleted.
25. The product must scaffold the closing-the-loop practice: identifying active-process companies owed a prompt notification and Contacts owed a thank-you, drawing on the member's Contacts and Conversation History. The member writes and sends these notes themselves; the product prompts and tracks, and AI assistance follows the established drafting boundaries (assist on request, member's voice, member sends).
26. The product must support the **Search Retrospective**: a structured reading of the member's full Conversation History and closed Opportunity History followed by the four written questions defined in the curriculum (what I learned about what I want, what worked, what I would do differently, what I want to be true before I ever search again). The reading must precede the writing; the product should present the member's own debrief history — including the sequence of "one thing to improve" entries — as the evidence base for the retrospective.
27. The retrospective's first question must explicitly reference the Direction Statement, and any amendments the member makes to it here must be recorded as a dated revision of that Part 1 artifact.
28. The retrospective's fourth answer must be captured as a distinct, separable component, because it is the seed artifact of Part 7 (see Future Product Dependencies).
29. The Part must end on the curriculum's reframe — search toolkit becomes career system — and must not end on a congratulatory terminus. The product's completion experience for Part 6 should point forward to Part 7 in both tone and structure, for accepted and declined outcomes alike.

---

## Persistent Artifacts

Part 6 produces the following artifacts, all permanent and member-owned:

1. **Offer Record** (one or more per offering Opportunity) — the four-pile deconstruction, dated, version-preserving across negotiation.
2. **Offer Verdict** (per offer) — final entries in the Opportunity verdict timeline, including the mandatory "what changed" answer.
3. **Negotiation Conversation** — Prep Notes and Debrief, stored within the existing Conversation History.
4. **Decision Record** (per offer decided) — one page, member-authored, including the six-month prediction.
5. **Closed Opportunity Pipeline** — every Opportunity in a dated terminal state with full history retained.
6. **Search Retrospective** — the four answers, with the fourth ("what I want to be true before I search again") separable as the Part 7 seed.

Additionally, Part 6 may amend two existing artifacts, and both amendments must be dated revisions rather than overwrites: the **Personal Filter** (Step 6.4) and the **Direction Statement** (Step 6.5).

---

## Product Objects

Part 6 introduces two new object types and extends two existing ones.

**New: Offer Record.** Belongs to exactly one Opportunity. Contains the four piles, a date, and a link set to any Question Library entries it generated. Supports amendment with preserved originals (pre/post negotiation).

**New: Decision Record.** Belongs to exactly one Opportunity (via its offer). Contains the five template fields, a date, and the decision outcome. The six-month prediction must be independently addressable for later resurfacing.

**Extended: Opportunity.** Gains terminal states, the capacity to hold Offer Records and a Decision Record, and completion of its verdict timeline.

**Extended: Conversation.** Gains a negotiation designation at the highest stakes level. No structural change to the lifecycle — this is a labeled reuse, and implementers should resist the temptation to build a separate negotiation object.

The **Search Retrospective** is a singular artifact (one per search) rather than an object type with instances; however, the product should anticipate that a member may conduct more than one search over a lifetime, so retrospectives must be datable and non-overwriting.

---

## Product Behaviors

1. **Past-judgment surfacing.** Whenever the member records a post-offer verdict or a Decision Record, the product surfaces the relevant prior written judgment (pre-offer verdict; filter; compensation floor) in the member's own words, dated, before the new writing begins. This behavior is the product's core defense of the member against flattery distortion and pressure, and it must not be skippable by default.
2. **No product-side offer evaluation.** The product never scores, ranks, grades, or characterizes an offer's quality. All evaluation flows through the member's filter and the member's writing.
3. **No summed compensation.** The product never presents guaranteed and conditional compensation as a single combined figure.
4. **Sequencing under deadline.** Because offers arrive with deadlines, the product must allow a member to enter Part 6 directly upon receiving an offer even if their nominal position is earlier in the Blueprint, must surface which dependencies are missing, and must offer the most compressed honest path through 6.1–6.4. Compression may shorten teaching; it may never remove the mandatory member-authored fields or the past-judgment surfacing.
5. **Decline parity.** All completion, congratulation, and progression behaviors function identically for a well-documented decline as for an acceptance.
6. **Loop-closing completeness.** Part 6 cannot be marked complete while open Opportunities remain or the Search Retrospective is unwritten. The Blueprint's definition of "done" includes the honest ending, and the product enforces this at the level of Part completion.
7. **Time-sensitivity honesty.** Where the member records an offer deadline, the product may reflect it back for planning purposes but must never generate urgency of its own (no countdowns, no pressure language). The curriculum teaches that pressure is data; the product must not become a source of it.

---

## AI Interaction Requirements

All established Blueprint AI principles carry forward unchanged: AI is optional at every step; every AI interaction is initiated by the member; scrubbing guidance (removing identifying and confidential details) is presented before offer-related sharing; AI output is never auto-inserted into any artifact; and all mandatory reflective fields are member-authored.

**AI may, at the member's initiation:** explain unfamiliar offer and compensation structures in plain language; identify what offers of a given type commonly include that the member's omits (feeding the "missing" pile); critique the member's four-pile sort; play the devil's advocate against the member's verdict reasoning, steelmanning both directions; role-play negotiation counterparts at escalating difficulty, including the named hard branches; help rehearse formulations aloud; identify blind spots in negotiation prep; and, on request, assist with drafting decline and thank-you notes in the member's voice.

**AI never:** states or implies whether an offer is good or should be accepted; renders, recommends, or leans on the accept/decline decision; drafts any portion of the Offer Verdict's "what changed" answer or any Decision Record field; sets or suggests the member's compensation position or negotiation strategy (it rehearses the member's strategy; it does not author it); or produces a final recommendation of any kind.

Two Part 6-specific requirements: first, wherever the product offers AI assistance in Steps 6.2 and 6.4, it must restate the boundary in member-facing language consistent with the curriculum ("AI prepares; you perform; you decide"). Second, the curriculum's guidance that a member who finds themselves wanting the AI to decide should step away is a teaching moment the product should deliver within the step content of 6.4; the product should not attempt to detect or police this state.

Legal and financial boundary: AI assistance with offer terms is explanatory and educational. The product must present clear guidance that contract terms with legal or financial consequence warrant qualified human professional review, and AI explanations must not be positioned as a substitute for it.

---

## Future Product Dependencies

Part 7 — The Career System — will consume Part 6 outputs extensively. The following must exist as durable, retrievable capabilities:

1. **The Search Retrospective**, with its fourth answer ("what I want to be true before I ever search again") separable as the direct seed of the member's first career-maintenance intentions. Part 7 opens from this artifact.
2. **The Decision Record's six-month prediction**, resurfaceable at approximately the predicted horizon so the member can score their own judgment. This is the founding habit of the Part 7 review practice, and the product must be able to bring a dated prediction back to the member's attention at a future time.
3. **Offer Records and Offer Verdicts**, retained as reference evidence for future searches and future negotiations (the member's own negotiation delta is market evidence they own).
4. **The Closed Opportunity History**, complete and permanent, as the evidentiary base for future filter refinement.
5. **The revised Direction Statement**, carrying its Part 6-era amendments with revision dates, ready to become the object of Part 7's annual direction review.
6. **Contacts and Conversation History**, intact across the search's end, ready to become the warm network Part 7 maintains — including Contacts attached to declined Opportunities.
7. **The dated version history of the Personal Filter**, which Part 7 will treat as a living instrument rather than a search tool.
8. **Lessons learned** as captured in retrospective answers two and three, retrievable at the start of any future search so the member never relearns at full price what they already paid for once.

The general principle for implementers: every Part 6 artifact must be built as a permanent holding of the member's career system, not as a record of a completed transaction. Nothing produced in Part 6 is disposable, and nothing should be architected (in whatever form the product takes) as if the search's end is the artifact's end.

---

## Success Criteria

Part 6 succeeds when member behavior and artifacts show the following. These are transformation criteria, not software metrics.

1. **Members deconstruct before reacting.** Offer Records exist and predate Offer Verdicts and Decision Records; the four piles show genuine sorting, including populated "missing" and "unclear" piles that generated real questions.
2. **Members catch their own distortion.** "What changed" answers demonstrate honest engagement with the pre-offer verdict rather than ritual compliance — including cases where members explicitly identify flattery in their own reasoning.
3. **Members negotiate as professionals.** Negotiation Prep Notes contain a retrieved (not improvised) position, ranked asks, and evidence-anchored rationale; debriefs exist; members report asking rather than accepting first terms by default.
4. **Members decide in writing before acting.** Decision Records are complete, member-voiced, and dated before communicated decisions; the *because* fields are substantive; six-month predictions are specific enough to be scoreable.
5. **Declines happen and are treated as wins.** Some members decline offers on the strength of their own filters, document it well, and report the decision with confidence rather than regret. A product in which no member ever declines an offer is a product whose filter teaching failed.
6. **Searches end honestly.** Pipelines close completely; thank-you loops are reported closed; Search Retrospectives show genuine reading of the member's own history and produce a substantive fourth answer.
7. **Members finish in calm ownership, not relief.** Post-Part member language reflects the target emotional state: not "thank God that's over" but "I know how to do this now" — and members proceed into Part 7 rather than treating acceptance as the exit.
8. **Amended instruments show honesty, not erosion.** Filter amendments made in Step 6.4 are explicit and dated rather than absent alongside decisions that contradict written standards.

---

## Owner Decisions

Decisions requiring product owner approval before implementation:

1. **Early entry to Part 6.** Confirm that a member with an offer in hand may enter Part 6 before completing earlier Parts, with degraded-dependency handling as specified, versus requiring sequential completion. (Draft position: allow early entry; an offer deadline is precisely when the member needs this material.)
2. **Skippability of past-judgment surfacing.** Requirement is "not skippable by default." Owner to decide whether a member may dismiss the surfaced pre-offer verdict without reading confirmation, or whether acknowledgment is required. This is a philosophy-of-ownership question: the Blueprint protects judgment but does not police members.
3. **Multi-offer comparison support.** Confirm whether Version 1 includes the structured side-by-side comparison of filter-cleared offers (requirement 12), or whether Version 1 teaches the sequencing and leaves comparison to the member's own reading of their Offer Records. (Draft position: teach the sequencing; defer structured comparison. Simplicity preferred; the Offer Records already make manual comparison honest.)
4. **Terminal state vocabulary.** Approve the member-facing set of Opportunity terminal states and their tone. Words matter here: "rejected" versus "closed" versus "declined by me" carry different ownership messages.
5. **Six-month prediction resurfacing.** Confirm that the product commits, in Version 1, to bringing the prediction back to the member at the horizon (a Part 7 behavior with a Part 6 dependency), versus deferring resurfacing to a later version and merely preserving the prediction.
6. **Professional-review guidance placement.** Approve the wording and prominence of the guidance directing members to qualified human review for legally or financially consequential terms.
7. **Completion tone for declines.** Approve the completion experience language for the decline path, ensuring genuine parity with acceptance rather than consolation framing.

---

## Open Questions

Deferred beyond Version 1 without expanding current scope:

1. **Counter-offer from the current employer.** The curriculum does not yet address the member whose resignation triggers a counter-offer from their existing employer. This is a real and emotionally loaded scenario that fits the Part 6 machinery (it is simply another offer, deserving its own Offer Record and verdict) but has distinct dynamics. Candidate for a Version 2 addition to Step 6.2 content.
2. **Second-search re-entry.** When a Part 7 member eventually begins a new search, how do Parts 4–6 present themselves to a returning member with a full artifact history? The retrospective's lessons-learned capability anticipates this, but the returning-member experience is undesigned.
3. **Equity and complex compensation depth.** Version 1 treats equity as conditional compensation with AI-assisted explanation. Whether the product should offer deeper structured education on equity, and for which member segments, is deferred.
4. **Prediction-scoring ritual design.** The six-month check-in is a Part 7 design question; Part 6's only obligation is preserving the prediction in resurfaceable form. Flagged here so the dependency is not lost.
5. **Shared or advised decisions.** Some members decide with partners, families, or mentors. Whether the product should acknowledge or scaffold decision conversations beyond the member is deferred; Version 1 holds the line that the Decision Record is individually authored.
6. **Regional negotiation norms.** Negotiation guidance reflects broadly professional norms; regional and industry variance in negotiation culture is real. Deferred, with AI role-play flexibility as the Version 1 mitigation.

---

## Simplification Recommendation

One opportunity, consistent with the guiding principles: resist any temptation to introduce a dedicated "Negotiation" object or module. The strongest educational statement Part 6 makes is structural — that a negotiation is an ordinary Conversation handled by the ordinary lifecycle. Every additional piece of negotiation-specific machinery weakens that statement. The correct implementation of Step 6.3 is almost nothing: a stakes label, prep scaffolding drawn from artifacts the member already owns, and the existing debrief. The product teaches confidence here by *not* building something new.

---

*End of Product Requirements — Part 6. Part 7 Product Requirements to follow upon approval of the Part 7 production draft.*