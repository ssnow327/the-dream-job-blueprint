*Thinking...*

> I need to structure a PRD for Part 7 that maintains consistency with the earlier parts, covering scope, dependencies, step requirements, artifacts, objects, behaviors, AI interactions, and long-term considerations in a technology-agnostic format.
> 
> The product objects extend existing ones like the Proof Story Library and Decision Record, while introducing new annual and prediction review records. A key design question is whether to track warmth practices and how to handle reminders—both owner decisions. Part 7 marks the shift to indefinite lifecycle support beyond course completion, so the product must enable members to view all artifacts together and support ongoing quarterly and annual prompts.
> 
> Owner decisions cluster around time-based reminders, whether warmth tracking lives in the product or stays external, post-completion mode activation, long-term data ownership and export capabilities, Blueprint completion marking, and six-month prediction review prompts. Open questions include alumni products, promotion systems, leadership features, counter-offer modules, community, and multi-search history. I'm structuring this with prose-heavy sections and requirement lists where they clarify product commitments.

# Dream Job Blueprint

## Part 7 — The Career System

**Product Requirements Document — Version 1**
**Internal product artifact. Not member-facing.**
**Technology-agnostic. Defines what the product must support, not how.**

---

## Scope

Part 7 is the final Part of Dream Job Blueprint. Its purpose is to complete the member's transformation from someone who conducted a successful, well-run job search into someone who intentionally stewards their career on an ongoing basis. Where Parts 1 through 6 built and used a set of artifacts in service of an active search, Part 7 reframes those same artifacts as components of a permanent career system and establishes the small set of practices that keep the system alive.

Part 7 intentionally concludes the Blueprint. It teaches no new career skill and builds no new major artifact from scratch. This is deliberate: the educational thesis of the Part is that everything the member needs already exists, and the remaining work is preservation, not acquisition. The product must resist any temptation to make this Part feel like "one more module." Its content footprint is the smallest of any Part; its time horizon is the longest.

The Part addresses three failure modes of unmanaged careers — evidence fading, relationships cooling, and clarity blurring — and establishes three lightweight counter-practices: Quarterly Capture, the Annual Review, and Staying Warm. It also establishes the Decision Prediction Review as a permanent judgment-improvement habit, and connects the Part 6 Search Retrospective to the member's long-term system as a standing instruction set.

**Explicitly out of scope:** promotion strategy, leadership development, management training, in-role performance skills, financial planning, compensation benchmarking beyond the member's own records, counter-offer handling (deferred to Part 6 Version 2), and any future premium or companion products. Part 7 must not gesture toward paid follow-on offerings within member-facing content. The Blueprint ends cleanly.

---

## Product Scope

Part 7 requires the product to support two distinct phases with very different lifecycles:

**The instructional phase** — the member reads and completes Part 7 itself. This phase resembles the previous six Parts: sequenced steps, reflection prompts, and light artifact activity. It is completed once, over roughly one to two sessions.

**The stewardship phase** — everything after. This phase has no end date. The product must remain useful to a member who returns four times a year for fifteen minutes, once a year for an afternoon, and once per major career decision — potentially for decades. This is the first Part whose primary product surface is the *return visit*, not the first visit.

The stewardship phase is the true deliverable of Part 7. If the product supports the instructional phase perfectly but makes long-gap returns confusing, stale-feeling, or effortful, Part 7 has failed regardless of completion rates.

---

## Dependencies from Previous Parts

Part 7 creates almost nothing new. It depends on the continued existence, integrity, and accessibility of every persistent artifact from Parts 1 through 6:

Direction Statement (with revision history), Proof Story Library, Professional Identity and positioning materials, Resume, LinkedIn presence record, Opportunity Filter (with dated amendments), Opportunity Scorecards and Opportunity History, Conversation History and debriefs, Question Library, Offer Records, Offer Verdicts, Decision Records (including the six-month prediction written in Part 6), and the Search Retrospective (including its "before I search again" answer).

Two dependency requirements are elevated in this Part:

**D-7.1 — Nothing may expire.** No artifact from Parts 1–6 may be archived, locked, hidden, or degraded upon Blueprint completion. Part 7's core teaching is that these artifacts are permanent. The product must treat them accordingly, indefinitely.

**D-7.2 — Everything must remain writable.** Every artifact that was editable during the search must remain editable after it. The Direction Statement must accept new dated revisions years later. The Proof Story Library must accept new stories indefinitely. The Filter must accept amendments indefinitely. Decision Records must accept prediction reviews on their own schedule. Read-only preservation is insufficient; the system is alive or it is nothing.

---

## Step Requirements

### Step 7.1 — The Shelf

The member revisits every artifact created across the Blueprint and reframes the collection as a career system rather than search debris.

- **R-7.1.1** — The product must allow the member to view their complete artifact collection as a single coherent whole. The member should be able to move through all artifacts in one unhurried session without hunting for them across disconnected locations. (This describes a learner experience, not a screen; any presentation that makes the collection feel unified and browsable satisfies it.)
- **R-7.1.2** — The step must include the guided re-reading exercise as instructional content, with the reveal of the Part's central reframe ("the search was never the product; the system was") positioned after the re-reading, not before. The product must not spoil this sequencing.
- **R-7.1.3** — No new artifact is produced in this step. The product must not require any input to mark the step complete beyond the member's own confirmation.

### Step 7.2 — Why Careers Drift

Principle-first instruction covering the three drift mechanisms: evidence fades, relationships cool, clarity blurs.

- **R-7.2.1** — This step is instructional content only. It requires no artifact activity and must not be padded with exercises. Consistent with Blueprint philosophy, the principle precedes the practices in Step 7.3 and must remain a distinct step so the "why" is never skipped.

### Step 7.3 — The Three Practices

Establishes Quarterly Capture, the Annual Review, and Staying Warm, plus the standing statement of AI boundaries for the stewardship phase.

- **R-7.3.1** — The product must support **Quarterly Capture**: the addition of new Proof Stories to the existing Proof Story Library at any time, using the same story structure taught in Part 2 (situation, action, result, member's own voice). New stories must be dated and must coexist with search-era stories in one library.
- **R-7.3.2** — The product must support the **Annual Review** as a repeatable guided session with four movements: re-reading the Direction Statement and optionally revising it (dated revision, existing revision mechanism from Part 1); reviewing the year's captured Proof Stories against Resume and LinkedIn records and noting refresh actions; optionally amending the Opportunity Filter (existing dated-amendment mechanism from Part 4); and writing an **Annual Note** to the member's future self.
- **R-7.3.3** — The Annual Note is a new persistent artifact (defined under Product Objects). Each year's note must be preserved and the accumulated sequence must be readable in order, so that the stack becomes the multi-year record the curriculum describes.
- **R-7.3.4** — The product must present **Staying Warm** as a taught practice but must not require the member to log relationship touches in the product. Whether any optional, lightweight support for this practice exists is an Owner Decision (OD-7.3). The default posture is that this practice lives in the member's life, not in the product.
- **R-7.3.5** — The member must be able to set their own Annual Review date. The curriculum instructs "pick a date and keep it"; the product must let them record that choice.

### Step 7.4 — Your First Appointment

Establishes the Decision Prediction Review as a permanent habit, beginning with the prediction already written in the Part 6 Decision Record.

- **R-7.4.1** — The product must support attaching a **Prediction Review** to any Decision Record: a dated, written self-scoring of the prediction contained in that record. A Decision Record may accumulate reviews over time.
- **R-7.4.2** — The original prediction must remain visible and unaltered alongside its review. The educational value depends entirely on the prediction being un-editable after the fact; the product must preserve the prediction as written at decision time.
- **R-7.4.3** — Future Decision Records (created for career decisions after the Blueprint) must be creatable at any time using the Part 6 Decision Record structure, each carrying its own prediction and eligible for its own review.

### Step 7.5 — The Next Search

Instructional content connecting the maintained system to a hypothetical future search, and connecting the Search Retrospective's "before I search again" answer to the Annual Review.

- **R-7.5.1** — The Search Retrospective's fourth-question answer must be surfaced or easily reachable within the Annual Review experience, since the curriculum designates it a standing instruction to be re-read annually.
- **R-7.5.2** — If the member ever begins a new search, the product must allow the full existing system to serve as the starting point: the Filter, Question Library, Proof Story Library, Direction Statement, and Conversation practices all continue rather than reset. Whether a "new search" is a formally distinguished state in the product is an Owner Decision (OD-7.4); the requirement here is only that nothing forces a restart from zero.

### The Ending

- **R-7.E.1** — The final pages of Part 7 must be delivered exactly as written in the approved production draft, ending on the closing passage. The product must not append anything after it within the member-facing experience: no upsell, no survey, no celebratory badge, no confetti, no "what's next" module. If the product requires any post-completion administrative interaction (e.g., feedback collection), it must be clearly separated from the Blueprint's ending and never interleaved with it. The quiet ending is a product requirement, not a stylistic preference.

---

## Persistent Artifacts

Part 7 introduces two new persistent artifact types and one new attachment to an existing type:

**Annual Note** — a short, dated, free-form note from the member to their future self, written during each Annual Review. Preserved permanently; accumulated notes readable in sequence. Never AI-authored.

**Annual Review Record** — a lightweight record that an Annual Review occurred on a given date, capturing any actions the member noted (Direction revised or reaffirmed, positioning refresh actions, Filter amendments, Annual Note written). This exists so the member's future self can see the review history; it must not become a heavyweight form. If the owner prefers, this may be satisfied simply by the dated Annual Note plus the existing dated-revision trails on other artifacts (see OD-7.2).

**Prediction Review** — a dated written review attached to a Decision Record, scoring the record's original prediction. Multiple reviews per record permitted.

All artifacts from Parts 1–6 persist unchanged and remain the system of record. Part 7 adds to them; it replaces none of them.

---

## Product Objects

New objects: **Annual Note**, **Annual Review Record** (or its minimal equivalent per OD-7.2), **Prediction Review**, and a member-chosen **Annual Review date**.

Modified relationships: Proof Stories gain an ongoing intake path independent of any active search; Decision Records gain the Prediction Review attachment; the Search Retrospective gains a standing relationship to the Annual Review (its fourth answer is re-read there); the Direction Statement and Opportunity Filter continue their existing revision/amendment lifecycles with no modification.

No object created in Parts 1–6 changes shape. This is intentional and should be treated as a design constraint: Part 7's product surface is almost entirely relationships and rhythms, not new structures.

---

## Product Behaviors

- **B-7.1 — Long-gap graceful return.** A member returning after three, nine, or thirty months must be able to reorient within a minute or two: what exists, when they last touched it, and what (if anything) their own schedule suggests doing. Every behavior in this Part should be designed for the member who has forgotten the product's details but not their system.
- **B-7.2 — Gentle rhythm prompts.** Subject to OD-7.1, the product may remind the member of Quarterly Capture and their chosen Annual Review date. If prompts exist, they must be calm, infrequent, easily silenced permanently, and framed in the curriculum's voice (stewardship, not streaks). The product must never use guilt mechanics, gamification, streak counters, or urgency language. A missed quarter is information, not failure — the product's tone must reflect the curriculum's teaching on this exactly.
- **B-7.3 — Prediction review scheduling.** The product should surface a Decision Record's prediction at the horizon the member specified in it (typically six months), subject to the same tone constraints as B-7.2.
- **B-7.4 — Staleness visibility, never staleness nagging.** The product may make artifact age visible (e.g., "Direction Statement last reviewed 14 months ago" as plain fact) but must never editorialize it into alarm.
- **B-7.5 — Permanence and portability.** The member's artifacts must remain accessible for the life of their membership, and the product must provide a way for the member to take their complete career system with them in a durable, human-readable form. The curriculum promises members they "will never start from zero again"; the product must not be capable of breaking that promise through lock-in. The specific commitment level is an Owner Decision (OD-7.5), but some form of full portability is a hard requirement.

---

## AI Interaction Requirements

All established Blueprint AI requirements carry forward unchanged: AI assistance is optional, member-initiated, never default, and never a gate to completing any step or practice.

Within the stewardship phase, AI assistance may be offered for: shaping a quarter's raw accomplishments into a well-structured Proof Story (member's voice preserved, member approves final text); reviewing positioning materials against the current Proof Story Library and flagging staleness; identifying patterns across accumulated Annual Notes and Prediction Reviews when the member asks; brainstorming growth or refinement opportunities; and rehearsing future career conversations using the established Part 5 practice mechanics.

AI must never: author or revise the Direction Statement, Annual Notes, Filter amendments, Offer Verdicts, Decision Records, or Prediction Reviews; recommend or score career decisions; initiate contact suggestions for the Staying Warm practice on its own; or characterize the member's career trajectory unprompted. Prediction Reviews deserve specific protection: their value is the member's unassisted self-honesty, and the product should not offer AI drafting for them at all.

The framing principle remains verbatim across all AI touchpoints: AI prepares. The member performs. The member decides.

---

## Long-Term Maintenance Requirements

The maintenance system the product supports is exactly the three practices plus the prediction habit — no more:

Quarterly Capture (≈15 minutes, 4×/year), the Annual Review (one session, 1×/year, member-chosen date), Staying Warm (taught, largely outside the product), and Prediction Reviews (per decision, at the horizon set in each Decision Record).

The product must make each of these completable in roughly the time the curriculum promises. If a Quarterly Capture session in the product takes materially longer than fifteen minutes for a typical member, the product has violated the curriculum's core promise of lightness and must be simplified. Total deliberate in-product time for a maintaining member should be on the order of a day per year. This is a testable product requirement and should be treated as one.

The product must never grow the maintenance system through feature accretion. Any proposed addition to the stewardship phase requires explicit owner approval against the standard: does this preserve freedom, or does it merely add activity?

---

## Success Criteria

Part 7 succeeds when, measured over member-appropriate time horizons:

- Members complete the Blueprint and can articulate the reframe — their artifacts constitute a career system, not search documents.
- Members return. Meaningful proportions of completers perform at least one Quarterly Capture within four months and at least one Annual Review within fourteen months of completion. Sustained annual return in subsequent years is the strongest single signal the Part can produce.
- Evidence stays current: the median age of a maintaining member's newest Proof Story stays under six months.
- Direction stays honest: Direction Statements show dated reaffirmations or revisions at roughly annual intervals rather than silence.
- Judgment compounds: Decision Records accumulate Prediction Reviews, and members who write them report improved decision confidence.
- Future searches begin warm: members who search again years later start from their existing system — a refresh, not a reconstruction — and report it as such.
- Members describe their careers in ownership language: stewarded, maintained, on purpose.

Explicitly *not* success criteria: session frequency, time-in-product, engagement streaks, or feature usage breadth. A member who spends one calm day per year in the product and never fears a career shift is the product working perfectly.

---

## Owner Decisions

- **OD-7.1 — Rhythm prompts.** Should the product proactively remind members of Quarterly Capture, the Annual Review date, and pending Prediction Reviews, or remain purely member-initiated? Recommendation: offer prompts, default gentle, permanently silenceable, per B-7.2 tone constraints. Long-gap habits rarely survive on memory alone, and a single calm annual reminder is consistent with stewardship.
- **OD-7.2 — Annual Review Record weight.** Should the Annual Review produce its own formal record, or is the dated Annual Note plus existing artifact revision trails sufficient? Recommendation: the minimal version. The Annual Note already timestamps the review; a separate record adds structure without adding value.
- **OD-7.3 — Staying Warm support.** Should the product offer any optional support for relationship warmth (e.g., a member-maintained list of people from the Conversation History), or stay out entirely? Recommendation: at most, keep the existing Conversation History easily browsable so members can see who they know; build nothing new. Tracked kindness stops being kindness.
- **OD-7.4 — "New search" state.** Should beginning a subsequent search be a formally recognized product state (re-opening scorecard and pipeline mechanics), or simply the member resuming use of existing tools? Recommendation: defer. No completer will need this for months at minimum; decide with real returning-member evidence.
- **OD-7.5 — Portability commitment.** What is the product's formal commitment to artifact permanence and member export, including after membership lapse? This is a genuine business decision with cost implications, but B-7.5 establishes the floor: the member must be able to leave with their system intact. Recommendation: treat this as a published promise, because the curriculum has effectively already made it.
- **OD-7.6 — Post-completion feedback.** Whether and how to collect member feedback after the ending, given R-7.E.1's prohibition on interleaving anything with the final pages. Recommendation: a single, clearly separated, delayed invitation — days later, not moments later.

---

## Open Questions

Deferred deliberately; none expands the current Blueprint:

- Whether a future companion offering addresses in-role growth (promotion cases, managing up, leadership development) as a separate product built atop the same artifact system.
- Whether counter-offer handling (already flagged as Part 6 Version 2) ships as a Blueprint revision or as returning-member content within the stewardship phase.
- Whether multi-search members eventually want comparative history across searches (Filter evolution over years, offer records as personal market data), and what product support that would merit.
- Whether long-tenured maintaining members would benefit from a multi-year retrospective experience (e.g., a guided reading of five accumulated Annual Notes) — attractive, but nothing should be built until members with five Annual Notes exist.
- Whether alumni community or peer elements have a place in the stewardship phase, weighed carefully against the Blueprint's deliberately private, reflective character.

---

## Closing Note

Part 7's requirements are the shortest of the seven documents, and this mirrors the Part itself. Nearly everything it needs was built in Parts 1 through 6; what it adds is permanence, rhythm, and restraint. The two greatest product risks are both risks of excess: turning the stewardship phase into an engagement machine, and turning the ending into a marketing surface. Both would break the product's central promise at the exact moment the member has come to believe it. The strongest implementation of Part 7 is the one that does very little, does it calmly, and is still doing it a decade from now.

*— End of Product Requirements, Part 7. End of Blueprint Product Requirements series. —*