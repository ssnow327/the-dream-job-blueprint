*Thinking...*

> I need to write an internal PRD for Part 4 that follows the structure established in the earlier parts—covering product scope, dependencies, step-by-step requirements with member experiences and artifacts, persistent artifacts, product objects and behaviors, AI interaction requirements, future dependencies, success criteria, and owner decisions.
> 
> The Part 4 content includes the Opportunity Filter, Posting Read ritual, Research Hour with Research Notes, a Five-Question Scorecard with three verdict options and pass reasons plus an override rule, a six-stage Pipeline with capacity limits, Weekly Pipeline Review with four moves, Closed history as curriculum, carried items from earlier sections, Review Trigger linkage back to Part 1, and the Weekly Focus rhythm. Since this is a requirements document and the user asked for consistency with the approved PRDs' structure and detail level, I'll use headings with prose and structured lists where appropriate—PRDs conventionally employ lists for requirements, and the user's own instructions suggest this format was already established in prior parts.
> 
> I need to balance prose paragraphs with numbered or bulleted requirements where clarity demands, writing requirements as numbered items within prose sentences rather than as standalone bullet points. I should also flag key assumptions and owner decisions: the system doesn't automate opportunity matching or verdict generation, pipeline maintenance is member-owned with product providing structure only, no numerical scoring is supported, and several features remain deferred—job board integrations, salary data sourcing, aggregate pattern analytics, and team or coach visibility. The open questions include whether the product provides pipeline tooling in V1 or if members maintain it themselves, whether pass-reason writing is required or encouraged, whether capacity numbers are configurable, and whether job posting ingestion is supported.

# Dream Job Blueprint — Part 4: Opportunity Intelligence

**Product Requirements Document — Version 1**

**Internal artifact. Not member-facing.**

---

## Scope

### Purpose within the Blueprint

Part 4 is the pivot point of the Blueprint. Parts 1–3 built the member's assets (direction, positioning, proof, resume, public presence). Parts 5–6 will spend those assets in pursuit of real opportunities. Part 4 sits between them and answers the question the earlier Parts made possible: *which opportunities deserve those assets?*

The product's responsibility in Part 4 is to help the member convert job searching from a reactive volume activity into a deliberate evaluation practice — and to preserve the evidence of that practice so the member's judgment visibly improves over time.

### Learner transformation

The member arrives able to present themselves well but still evaluating opportunities by instinct, anxiety, or brand shine. The member leaves with a personal evaluation system — filter, reading ritual, bounded research process, written verdicts, and a capacity-limited pipeline — and the felt experience: *"I know exactly where I should focus my energy."*

A second, quieter transformation: the member begins producing a written record of their own decisions (verdicts, pass reasons, overrides, closed opportunities) that becomes a self-teaching curriculum. The product must treat this record as a first-class artifact, not exhaust.

### Explicitly out of scope

- **Outreach, referrals, and networking.** Deferred to Part 5 by deliberate curriculum decision (evaluation must precede pursuit). Part 4 references this once, lightly, in the source-check of the Weekly Pipeline Review.
- **Interview preparation.** Part 4 *generates* interview questions (surviving research questions, filter unknowns) but does not teach interviewing.
- **Offer evaluation and compensation negotiation.** Part 4 establishes a compensation floor and verifies market ranges; negotiation is deferred to the Part handling offers.
- **Job discovery and sourcing.** Part 4 assumes the member encounters postings; it does not teach where to find them beyond noting the limitation of posted listings. Sourcing expands in Part 5.
- **Automated opportunity matching or recommendation.** Excluded on philosophical grounds, not merely scope grounds. See Product Behaviors.

---

## Dependencies from Previous Parts

Part 4 consumes existing artifacts continuously. The product must make the following available to the member during Part 4 without re-creation or re-entry:

| Artifact | Origin | Used in Part 4 by |
|---|---|---|
| Working Direction Statement | Part 1 | Steps 4.1, 4.4, closing alignment check |
| Review Trigger protocol | Part 1 | Weekly Pipeline Review calibration move |
| Positioning Profile | Part 1 | Step 4.1 filter construction |
| Weekly Focus rhythm | Part 2 | Carried item, review scheduling, Part close |
| Gap Plan | Part 2 | Steps 4.1, 4.2 (gap routing), 4.4 (growth question) |
| Proof Story Library | Part 2 | Steps 4.2, 4.4 (evidence question) |
| Market Language Map | Part 2 | Steps 4.2, 4.4, calibration move |
| Core Resume + Tailoring Pass ritual | Part 3 | "Pursue lightly" tier depends on the 30-minute Tailoring Pass |
| AI Playbook (incl. scrubbing practice) | Part 2/3 | Every AI sidebar |
| Deferred recommendation requests | Part 3, Step 3.4 | Carried item; must surface at Part 4 open and be confirmable complete by Step 4.5 checkpoint |

**Requirement:** the product must support cross-referencing during exercises — the member works "with the Direction Statement, Positioning Profile, and Gap Plan open beside them." Whatever form delivery takes, prior artifacts must be inspectable while the member drafts new ones.

**Requirement:** the carried item from Part 3 must not silently disappear. It appears in the Part 4 opening and again in the Step 4.5 checkpoint. This is the first cross-Part carried obligation in the Blueprint; the product must support the pattern generically, as later Parts will use it again.

---

## Step Requirements

### Step 4.1 — The Opportunity Filter

**Member experience.** The member assembles (not brainstorms) a personal filter from existing artifacts, in a single ~45-minute session.

**The product must support:**

1. Creation of an **Opportunity Filter** with exactly three sections: non-negotiables (max 5), strong preferences (max 5), disqualifiers (max 3). The size limits are pedagogical, not arbitrary — the product should enforce or firmly encourage them (Owner Decision 1).
2. A **traceability practice**: each filter item carries a one-sentence trace to its source (a prior artifact or a stated life reality). The trace is part of the item, not optional metadata.
3. Inclusion of a **compensation floor** as a specific number within the non-negotiables, flagged as pending verification until Step 4.3.
4. A **side-by-side alignment read**: the finished filter viewed against the Working Direction Statement.
5. **Deliberate revision**: the filter is editable indefinitely, but the teaching frames edits as daylight decisions. At minimum, the product should preserve awareness that the filter changed (Owner Decision 2 addresses depth of revision history).

**Anti-requirement:** the product must not permit or encourage unlimited filter length. A fifteen-item filter is a product failure state.

### Step 4.2 — Reading the Posting

**Member experience.** The member learns to read any posting in three layers (requirements, problem, honesty) and runs a repeatable fifteen-minute ritual — the **Posting Read** — on two real postings.

**The product must support:**

1. Capturing a Posting Read as a structured record containing: the posting itself (or a durable reference to it), a one-sentence **problem inference**, marked load-bearing requirements each tagged *claimable / closable / gap*, a filter check where every non-negotiable and disqualifier is marked *present / absent / unknown*, and an **open question list**.
2. **"Unknown" as a legitimate first-class status.** This is a core teaching. The product must never force a present/absent answer, and unknowns must flow forward: they become the agenda for Step 4.3 research and, if unresolved, interview questions.
3. **Gap routing:** requirement gaps identified during the read must be routable to the existing Gap Plan, extending the Part 2 pattern rather than creating a parallel mechanism.
4. The comparison exercise (an "exciting" posting vs. a "fine" posting) with both readings retained — at least one feeds Steps 4.3–4.4.

**Behavioral note:** the ritual targets ~15 minutes. The product should support this pace, not undermine it with ceremony. If capturing a Posting Read takes longer than doing one, the product has failed this Step.

### Step 4.3 — The Research Hour

**Member experience.** For opportunities that survive the Posting Read, the member conducts exactly one bounded hour of research answering their open questions plus four standing questions (direction, health, people, culture-as-evidence) plus real pay-range verification.

**The product must support:**

1. Creation of **Research Notes** — one page per opportunity — containing: answered unknowns, three conversation-ready verified facts, the verified pay range, and **surviving questions** explicitly carried forward as future interview questions.
2. The **time boundary** as a taught constraint. The product may assist (e.g., by honoring the one-page limit) but the discipline is the member's. The product must not reward research sprawl with expandable, unbounded note structures.
3. Reconciliation of the verified pay range against the Step 4.1 compensation floor, resolving the "pending verification" flag in either direction.
4. The source-quality ladder as guidance content. The optional human-contact message is taught but requires no product mechanics in Part 4; the full capability arrives in Part 5.

**Anti-requirement:** the product must not supply, aggregate, or summarize company facts on the member's behalf. Research is the member's act against primary sources. (See AI Interaction Requirements — this is the strongest verification rule in the Blueprint.)

### Step 4.4 — The Verdict

**Member experience.** The member converts evidence into a decision using a five-question scorecard and assigns one of three tiers, always accompanied by a written verdict in their own words.

**The product must support:**

1. The **Opportunity Scorecard**: five fixed questions (Direction, Evidence, Filter, Growth, Life), each answered *yes / no / not yet*. The question set is product-defined and uniform; members do not customize it in V1.
2. **Explicitly no numerical scoring.** No weights, no totals, no computed recommendations, no rank ordering by score. This is a deliberate product decision with educational rationale (false precision outsources judgment) and is a hard constraint, not a V1 simplification.
3. Three and only three verdict tiers: **Pursue Fully**, **Pursue Lightly**, **Pass** — each with defined cost expectations (full campaign / Tailoring Pass only / one line and done).
4. The **written verdict** as mandatory: a member-authored sentence or two accompanies every tier assignment. A tier without a verdict sentence is incomplete.
5. The **pass reason**: every Pass carries a one-line member-written reason, retained permanently. This feeds the Closed Opportunity History and the Step 4.5 pattern review.
6. The **override record**: when a member's tier contradicts what their own scorecard answers suggest, the member writes why. The product should make override capture natural, without judging the override. Overrides are data for the member's future self, not errors.

### Step 4.5 — The Pipeline

**Member experience.** The member externalizes their entire search into a six-stage pipeline, adopts a capacity limit, and installs a fifteen-minute weekly review into their existing Weekly Focus rhythm.

**The product must support:**

1. The **Opportunity Pipeline** with exactly six stages: *Spotted → Read → Researched → Pursuing → Waiting → Closed*. Stage names and count are fixed in V1; stage meaning is defined by which artifacts exist (Read requires a Posting Read; Researched requires Research Notes and a verdict; Pursuing carries the fully/lightly designation; Closed requires a reason).
2. **Honest staging:** an opportunity cannot occupy a stage whose artifact doesn't exist. How firmly the product enforces this is Owner Decision 3.
3. The **capacity constraint**: 3–5 concurrent full pursuits. The member selects their number within that band; the product surfaces the count and makes exceeding it visible and uncomfortable-by-design, prompting a demote-or-close decision rather than blocking outright.
4. The **Weekly Pipeline Review** as a recurring ritual with four defined moves: honest movement (including the taught "close on silence without mourning" behavior), capacity check, source check, and calibration check. The review attaches to the existing Weekly Focus rhythm — it is an extension of a Part 2 product behavior, not a new scheduling system.
5. The **calibration pathway**: when nothing survives the filter for several weeks, the product must be able to route the member toward the right existing remedy — Market Language Map revisit, filter preference-loosening (preferences before non-negotiables, never honesty), or the Part 1 Review Trigger protocol. This is the second product moment where Part 4 invokes Part 1 machinery; the linkage must work.
6. The **Closed Opportunity History** as a browsable, chronological record of closed opportunities with their reasons and verdicts — explicitly framed as a curriculum, revisited every few weeks for pattern harvesting.
7. The **brain-dump onboarding move**: at pipeline creation, everything floating in the member's head enters a stage, even if only Spotted. First-use experience should make this easy; the felt fog-lifting is a designed emotional beat.

---

## Persistent Artifacts

Part 4 creates the following durable artifacts. All persist beyond Part 4 and must remain accessible and editable for the life of the membership.

| Artifact | Cardinality | Lifespan |
|---|---|---|
| Opportunity Filter | One per member | Permanent; deliberately revisable |
| Posting Read | One per opportunity | Permanent; attached to its opportunity |
| Research Notes | One page per researched opportunity | Permanent; attached to its opportunity |
| Opportunity Scorecard + Written Verdict | One per evaluated opportunity | Permanent; attached to its opportunity |
| Pass reasons and override records | One line each, per occurrence | Permanent; aggregate into history |
| Opportunity Pipeline | One per member | Permanent; living |
| Closed Opportunity History | One per member (accumulating) | Permanent; grows in value over time |
| Weekly Pipeline Review | Recurring ritual record | Ongoing; joined to Weekly Focus |

---

## Product Objects

Part 4 introduces the Blueprint's first true *relational* object, and it is the most significant product-object addition since the Proof Story.

**The Opportunity** is the central new object. An Opportunity is a single real-world role under consideration, and it accretes artifacts over its life: a posting reference, a Posting Read, Research Notes, a Scorecard with verdict, a pursuit designation, stage history, and eventually a closure reason. Everything in Part 4 hangs off this object, and Parts 5–6 will hang more (outreach records, application materials, interview notes, offer details). The product must design the Opportunity as an extensible container from day one, because it is the spine of the remainder of the Blueprint.

**The Pipeline** is the ordered collection of a member's Opportunities by stage, plus the capacity setting and review cadence.

**The Filter** is a standalone member-level object referenced by every Posting Read and Scorecard.

Existing objects gain new relationships rather than new structure: the Gap Plan receives routed gaps from Posting Reads; the Weekly Focus receives the recurring review and the carried recommendation-request item; Proof Stories and the Market Language Map are referenced (read-only) during reads and verdicts.

---

## Product Behaviors

1. **Evaluation before pursuit, structurally.** The artifact chain (Read → Research → Verdict → Pursue) embodies the teaching. The product should make following the chain the path of least resistance and skipping it a visible, deliberate act.
2. **Judgment stays with the member — absolutely.** The product never computes a recommendation, never scores, never ranks, never suggests which opportunity to pursue, never flags an opportunity as "good fit." Every verdict is member-authored. This is the defining behavioral constraint of Part 4 and it binds future versions, not just V1.
3. **Unknowns propagate.** A filter item marked "unknown" at read time must be findable at research time; a question surviving research must be findable at interview time (Part 5/6). The product carries the member's open questions forward across stages without the member re-copying them.
4. **Writing is the mechanism of learning.** Verdicts, pass reasons, and overrides are short, mandatory, member-authored text. The product must never template, suggest, or auto-complete these specific fields — their entire value is that the member's own past self wrote them.
5. **Volume is treated as a risk signal, not a success signal.** The product must never celebrate application counts, display leaderboard-style activity metrics, or otherwise imply that more submissions equal progress. If the product surfaces any quantity, it should be pipeline honesty and review consistency, not throughput.
6. **Closure is normal.** Closing an opportunity — including on employer silence — must feel administratively light and emotionally neutral. No friction, no "are you sure you want to give up?" framing. The reason line is the only requirement.
7. **The history compounds.** The Closed Opportunity History must become more useful as it grows; reviewing it should be easy and periodically encouraged.

---

## AI Interaction Requirements

AI remains optional throughout, invoked through the member's existing AI Playbook practices including scrubbing of identifying details. Part 4 defines four named patterns, one per applicable Step:

| Pattern | Step | AI's role | Hard boundary |
|---|---|---|---|
| Stress-test | 4.1 | Find contradictions between Direction Statement and draft filter; surface unconsidered criteria | No criterion enters the filter unless the member can explain it in one sentence of their own |
| Decoder | 4.2 | Second-opinion read of a public posting (problem inference, load-bearing vs. wish-list) | Member's own read must come first; AI is never the first opinion |
| Question-generator | 4.3 | Generate research questions a skeptical candidate would ask | **No fact about a company enters Research Notes unless the member verified it in a primary source themselves.** Strongest verification rule in the Blueprint; AI proposes questions, never answers |
| Devil's-advocate | 4.4 | Argue against the member's tentative verdict (in either direction) | AI is sparring partner, never referee; the verdict line is member-written |
| Pattern-finder | 4.5 | Surface patterns in scrubbed closed-history reasons (once 8–10 entries exist) | Findings are hypotheses; only member-confirmed patterns inform filter adjustment |

**Absolute prohibitions carried from product philosophy:** AI never selects, ranks, or recommends opportunities; never assigns tiers; never writes verdicts, pass reasons, or override rationales; never asserts company facts into member records.

If the product provides integrated AI assistance, the sequencing rules above (member-first for the Decoder; verdict-last for the Devil's-advocate) are product requirements, not documentation suggestions.

---

## Future Product Dependencies

Parts 5 and 6 are expected to consume the following Part 4 capabilities. Each must be built as durable and extensible:

- **The Opportunity object** — Part 5 attaches outreach and human contacts to it; Part 6 attaches interviews and offers. It must accept new artifact types without redesign.
- **The Opportunity Filter** — Part 6 reuses it directly at offer evaluation ("does this offer still pass the filter written before the flattery started?").
- **Surviving questions** (from Posting Reads and Research Notes) — Part 5/6 interview preparation is built substantially from these. They must be retrievable per-opportunity.
- **Research Notes** — the three conversation-ready facts feed Part 5 outreach and Part 6 interviews.
- **Written Verdicts and pursuit tiers** — Part 5 pursuit intensity (what a "full" campaign includes) keys off the tier.
- **The Pipeline and Weekly Pipeline Review** — Part 5 adds sourcing beyond posted listings (expanding the "source check" move) and adds outreach states; the six-stage spine persists. The review's fourth move (calibration) must retain its live linkage to the Part 1 Review Trigger.
- **Closed Opportunity History** — Part 5 pattern-finding and any future retrospective content depend on this accumulating.
- **Compensation floor + verified ranges** — the future offer/negotiation content consumes both.
- **The carried-obligation pattern** — Part 4 consumed Part 3's deferred recommendation requests; the mechanism should be generic, as later Parts will carry items forward too.

---

## Success Criteria

Part 4 succeeds when, measured through learner outcomes:

1. **Members maintain honest pipelines.** Opportunities sit in stages matching their actual artifacts; the pipeline reflects reality, not aspiration.
2. **Full-pursuit counts stay within capacity.** Members at or under their chosen 3–5 number, with demotions happening as deliberate weekly-review decisions.
3. **Pass reasons exist and get reused.** Every closed opportunity has a reason line, and members periodically revisit the history — the strongest available signal that judgment-building is happening.
4. **The evaluation chain is actually run.** Pursued opportunities have Posting Reads, Research Notes, and written verdicts behind them, at roughly the taught time costs (15 min / 60 min), not hours of sprawl.
5. **Verdicts sound like the member's Direction Statement.** "Pursue fully" opportunities visibly align with Part 1 direction; sideways moves, where chosen, carry an explicit chosen-out-loud rationale.
6. **Application behavior shifts from volume to selection.** Fewer, better-chosen pursuits over time; no evidence of mass-application patterns re-emerging under stress.
7. **The felt outcome is reported:** members describe knowing where to focus, reduced overwhelm, and the replacement of "am I doing enough?" with the three answerable questions from the Part close.
8. **Calibration works.** Members in dry spells adjust filter/language/sourcing or invoke the Review Trigger deliberately — rather than abandoning the filter or reverting to spray-and-pray.

---

## Owner Decisions

**Decision 1 — Filter size limits: enforced or advisory?** The draft teaches hard maxima (5/5/3). Should the product refuse a sixth non-negotiable, or warn and permit? Recommendation: enforce. The limit is the pedagogy, an override serves no learner need, and enforcement is the simpler product.

**Decision 2 — Filter revision history: none, timestamp only, or full versioning?** The teaching says filter changes should be deliberate decisions. Recommendation: lightweight — record that and when the filter changed, with an optional member note; full diff-style versioning is complexity without demonstrated educational value in V1.

**Decision 3 — Stage-honesty enforcement: hard or soft?** Should the product prevent moving an opportunity to Researched without Research Notes, or merely make the absence visible? Recommendation: soft (visible incompleteness, no hard block). Members will have legitimate edge cases (e.g., an opportunity arriving mid-process via a contact), and honesty taught beats honesty forced — but this is a genuine judgment call about product character and deserves owner sign-off.

**Decision 4 — Mandatory writing fields: blocking or persistent-nag?** Verdict sentences, pass reasons, and override notes are pedagogically mandatory. Should the product block tier assignment/closure without them? Recommendation: block for pass reasons and verdicts (they are one line, and their absence destroys the compounding-history value), do not block overrides (an unrecorded override is invisible to the product anyway; nagging is the only honest option).

**Decision 5 — Capacity band: fixed 3–5, or member-configurable beyond it?** Recommendation: member chooses within 3–5 only, in V1. A configurable ceiling of 12 defeats the teaching. Revisit only with evidence of a real member population that needs it.

---

## Open Questions

Deferred without expanding V1 scope:

1. **Posting ingestion.** V1 assumes members bring posting text/references themselves. Whether future versions ease capture from job boards is deferred — and any such capability must not drift into opportunity *recommendation*, which is permanently out of bounds.
2. **Salary data sourcing.** V1 sends members to external market-data sources for range verification. Whether the product ever surfaces compensation data directly (with sourcing and freshness obligations that entails) is deferred.
3. **Posting link rot.** Postings disappear. Does the product eventually preserve posting text at capture time? Deferred; V1 accepts member-pasted text as sufficient.
4. **Aggregate pattern insight.** Once many members accumulate closed histories, anonymized cross-member patterns (e.g., common miscalibrations) could inform curriculum revisions. Product-analytics question for later; no member-facing implication in V1.
5. **Coach or peer visibility.** Whether a future coaching layer can view a member's pipeline and verdict history (with consent) is deferred to any future community/coaching product decision.
6. **Pipeline dormancy.** What the product does when a member's pipeline goes untouched for weeks (gentle re-engagement vs. silence) touches the Blueprint's no-urgency, no-fear philosophy and deserves careful design later rather than a rushed V1 answer.
7. **Multi-search lifecycles.** Members will eventually run a *second* job search years later. Does the pipeline archive and restart? The Closed Opportunity History's long-term value suggests yes, but the mechanics are a future-version question.

---

*End of Part 4 Product Requirements — Version 1.*