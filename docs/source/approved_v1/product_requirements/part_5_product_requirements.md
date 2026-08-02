*Thinking...*

> I'm structuring the Part 5 PRD to match the established format from earlier parts, keeping the same sections for scope, dependencies, requirements, artifacts, objects, behaviors, AI interactions, and future dependencies.
> 
> For Part 5 on Professional Conversations, I'm designing five steps that build on Part 4's foundation: starting with a unified conversation framework and contact mapping, then moving through outreach and information gathering phases. Conversation prep ritual with role-play practice, recruiter conversations covering salary expectations, and then a debrief phase to capture outcomes and update verdicts. I'm thinking six steps total makes sense here since Part 5 naturally expands to cover the full conversation lifecycle.
> 
> I need to keep the six-stage pipeline consistent but add Conversations as a new object type that attaches to both Opportunities and Contacts, with outreach states flowing through the Pursuing stage. The key carryover from Part 4 is maintaining those survival questions and conversation-ready frameworks.
> 
> I'm also establishing a set of named AI patterns—like Sparring-partner for mock interviews, Ramble-detector, Clarity critique, and others—that guide the member through preparation without ever writing outreach messages for them. The hard boundary is clear: AI prepares and critiques, the member performs and writes first. This keeps the member-first sequencing consistent with Part 4's philosophy, and I need to make sure AI never generates answers to memorize or outreach copy in the member's voice.
> 
> The prep notes stay to one page of cues, not scripts, with mandatory debriefs and retrieval-based practice. I'm also mapping out the dependencies—how the Proof Story Library feeds into spoken adaptation, how the Positioning Profile connects to the "walk me through" answer, and how all the artifacts like Contact Map, Conversation Prep Notes, Interview Story Library, and Question Library flow through the process.
> 
> Now I'm thinking through what carries forward into Part 6 around offers and negotiation—the Salary Expectations statement and verified ranges inform negotiation strategy, debriefs and verdict updates shape the decision, and the Conversation History itself becomes part of negotiation conversations. I need to nail down some owner decisions too: whether debriefs are truly blocking, how lightweight or robust the Contact object should be, whether Conversations attach to Opportunities, Contacts, or both, and how much of the practice happens through recording and AI role-play versus staying within the playbook.
> 
> There's also the Interview Story Library question—whether it's a separate artifact or just a spoken layer on top of the existing Proof Story Library. I'm leaning toward treating it as an extension rather than duplicating the library, which feels like a cleaner simplification. That's worth flagging as a recommendation.
> 
> I'm also flagging some open questions that could expand scope if I'm not careful: full CRM-style contact relationship management, real interview recording, calendar integration, thank-you note templates, community mock-interview peers, and multi-language support. I'll weave simplification recommendations into the Owner Decisions section the way I did in Part 4.
> 
> For the curriculum, I'm consolidating everything under Professional Conversations—one prep ritual, one debrief ritual, one Conversation object with a stakes level instead of separate systems. That's actually a product simplification: a single conversation lifecycle (Prep → Conversation → Debrief) that works across all four conversation types. For salary expectations, members convert their compensation floor and verified ranges into a spoken, rehearsed statement that they can use in recruiter conversations. The product stores this statement per member, maybe tied to specific opportunity ranges. Interview outcomes get recorded per conversation type—advanced, rejected, ghosted.
> 
> After conversations, members re-run the scorecard and verdict on opportunities, and verdicts become living documents with a timeline showing how they've changed. The product needs to support re-verdicting with full history so we can see the verdict at the time an offer was made. I'm also building a member-level chronological record of all conversations across types, similar to how we track closed opportunity history—this becomes useful for pattern harvesting. Now I'm detailing the steps, starting with unifying the conversation system itself. The Question Library branches into two types — questions members anticipate being asked, mapped back to their stories, and questions they'll ask themselves, drawn from a seed list. I'm thinking through retrieval practice to reinforce these. For prep, members create a one-page Conversation Prep Notes document taking about thirty minutes for interviews or ten for informationals, covering purpose, key facts, story options, their own questions, and salary readiness if it's a recruiter call — cues rather than scripts, with AI role-play practice available. Recruiter conversations get special attention since the stakes and incentives differ; salary expectations are built from a floor and verified range, rehearsed aloud, with taught deflection techniques and answer choices.
> 
> The debrief happens within twenty-four hours and takes about ten minutes — capturing what they learned about the opportunity to update their filter and scorecard, one concrete improvement in their own performance, the outcome recorded, and a verdict update if new evidence emerged. I'm deciding whether to add a fifth move to the Weekly Pipeline Review or keep it at four, letting debriefs feed into the calibration and honest movement instead. The Interview Story Library should extend the existing Proof Story Library rather than stand alone, adding a spoken layer. For debrief enforcement, I'm leaning toward soft accountability — visible incompleteness rather than blocking — but outcome recording stays required for stage movement.
> 
> On the Contact object, I want to keep it lightweight with just name, relationship, and conversation links rather than building out full CRM functionality. Verdicts should track a timeline instead of overwriting, which actually refines the single-verdict approach from earlier and becomes important when we need a verdict at offer stage. For AI role-play, the product should ship with playbook-guided external use in V1 rather than integrated practice, with sequencing rules if we integrate later. On salary expectations, there's a question about whether to capture one member-level statement or handle it per-conversation.
> 
> There are several open questions still: recording and transcribing real conversations, peer mock interviews through community, contact consent and privacy implications since we're storing information about third parties, thank-you and follow-up messaging support, and relationship maintenance after the search ends. The privacy consideration around storing third-party contact data is worth flagging as a product philosophy note—we'll need scrubbing practices for AI and clear thinking on what we retain.
> 
> I should write this out now in Part 4's style, using headers, tables, and "Anti-requirement" notes with member experience callouts for each step, keeping it reasonably comprehensive to match the length of that section.

# Dream Job Blueprint — Part 5: Professional Conversations

**Product Requirements Document — Version 1**

**Internal artifact. Not member-facing.**

---

## Scope

### Purpose within the Blueprint

Part 5 is where the Blueprint's accumulated assets meet other human beings. Parts 1–3 built the member's positioning and materials; Part 4 built the judgment system that decides which opportunities deserve them. Part 5 teaches the member to pursue those chosen opportunities through conversation — reaching people, learning from them, and performing well when the stakes rise.

The product's responsibility in Part 5 is to give every conversation the same reliable spine — prepare, converse, debrief — and to make the member's conversational skill *compound* the way Part 4 made their judgment compound.

### Curriculum update: one conversational system

Part 5 deliberately revises an earlier curriculum assumption. Networking, informational conversations, recruiter conversations, and interviews are no longer treated as separate topics. They are one skill at four stakes levels, sharing a single anatomy (purpose, exchange, mutual evaluation) and a single lifecycle (Prep → Conversation → Debrief).

This is also a product simplification, and the product must honor it as such. There is **one** prep ritual, **one** debrief ritual, and **one** Conversation object — differentiated by stakes level, not by parallel mechanisms. Building separate "networking features" and "interview features" would contradict the curriculum and is explicitly disallowed.

### Learner transformation

The member arrives with strong written assets but treats conversations — especially interviews — as performances to be survived: scripts memorized, outcomes prayed for, silence afterward. The member leaves with a repeatable conversational practice: they initiate outreach without dread, prepare in bounded time, retrieve stories rather than recite answers, hold their ground on compensation, and debrief every conversation so the next one is better. The felt outcome: *"I don't perform interviews anymore. I have conversations, and I get better at them every week."*

The stance shift underneath everything: conversations are **mutual evaluation**. The member is assessing the opportunity as much as being assessed — a direct continuation of Part 4's filter and evidence practices, now conducted live.

### Explicitly out of scope

- **Offer evaluation and acceptance.** Part 5 ends when offers arrive. Reading, comparing, and deciding on offers is Part 6.
- **Negotiation strategy.** Part 5 establishes and rehearses Salary Expectations and teaches the recruiter compensation exchange; the negotiation itself belongs to Part 6.
- **Starting the new role and long-term career growth.** Out of Blueprint pursuit scope entirely; addressed, if ever, beyond Part 6.
- **Interview logistics.** Scheduling, calendaring, and travel are the member's business; the product tracks conversations, not calendars.
- **Relationship management as a lifetime practice.** Part 5 teaches search-oriented outreach and follow-through. Ongoing network cultivation beyond the search is acknowledged, encouraged, and deferred (see Open Questions).

---

## Dependencies from Previous Parts

Part 5 is the heaviest consumer of prior artifacts in the Blueprint so far. The product must make the following available in-context, without re-creation:

| Artifact | Origin | Used in Part 5 by |
|---|---|---|
| Working Direction Statement + Positioning Profile | Part 1 | 5.1 (the spoken positioning answer: "walk me through your background") |
| Proof Story Library | Part 2 | 5.3 (spoken adaptation into the Interview Story Library) |
| Market Language Map | Part 2 | 5.2 outreach language, 5.3 story tagging, 5.4 prep |
| Gap Plan | Part 2 | 5.3 (answering gap questions honestly), debrief routing |
| AI Playbook (incl. scrubbing practice) | Parts 2–3 | Every AI sidebar; scrubbing now covers *third parties*, not just the member |
| Core Resume + Tailoring Pass | Part 3 | Referenced during prep; conversations must match the submitted document |
| Opportunity object + Pipeline + Weekly Pipeline Review | Part 4 | The spine of all Part 5 activity; conversations attach to Opportunities |
| Opportunity Filter | Part 4 | Live evidence-checking during and after conversations |
| Research Notes — three conversation-ready facts | Part 4 | 5.2 outreach and 5.4 prep, exactly as Part 4 promised |
| Surviving questions (Posting Reads + Research Notes) | Part 4 | Seed the member's side of the Question Library — the unknown-propagation chain completes here |
| Written Verdicts + pursuit tiers | Part 4 | Tier determines conversational investment: Pursue Fully earns full prep; Pursue Lightly earns the light prep variant |
| Compensation floor + verified pay ranges | Part 4 | 5.5 Salary Expectations construction |
| Closed Opportunity History | Part 4 | Pattern context for the debrief loop |

**Requirement:** Part 4 committed to "unknowns propagate" as a cross-Part behavior. Part 5 is where the product must pay that debt: a question that survived a Research Hour must be surfaceable, without re-copying, inside the Conversation Prep Notes for that Opportunity. If this chain breaks, a core Blueprint promise breaks.

**Requirement:** the source-check move of the Weekly Pipeline Review, described in Part 4 as expanding in Part 5, now formally includes human sources (outreach, referrals, informational conversations). This is an extension of the existing review, not a new ritual.

---

## Step Requirements

### Step 5.1 — One Conversation, Four Stakes

**Member experience.** The member adopts the unified framework: every professional conversation shares an anatomy (a purpose, an exchange of value, and mutual evaluation), and the four types differ only in stakes. The member writes their **spoken positioning answer** — the sixty-second response to "tell me about yourself" — assembled from the Direction Statement and Positioning Profile, spoken aloud, not memorized word-for-word but retrieved beat-by-beat. The member also performs a **contact brain-dump**: everyone they already know who touches their target field enters the product, however thin the entry.

**The product must support:**

1. The **spoken positioning answer** as a durable artifact: member-authored beats (not a verbatim script), traceable to the Direction Statement, revisable as positioning evolves.
2. Creation of **Contacts**: lightweight records of real people (name, relationship, relevance, conversation links). The brain-dump onboarding move mirrors Part 4's pipeline brain-dump — designed fog-lifting, made easy at first use.
3. The stakes ladder as framing: informational → networking → recruiter → interview. Stakes level is a property of a conversation, not a different kind of object.

**Anti-requirement:** the Contact is not a CRM record. No enrichment, no reminders-to-ping, no relationship scores. Depth is bounded by Owner Decision 3.

### Step 5.2 — Outreach and Informational Conversations

**Member experience.** The member learns the outreach anatomy (specific reason, evidence of homework, small ask, easy exit) and sends real messages in their own voice — the capability Part 4's Research Hour previewed now arrives in full. They conduct their first low-stakes conversations using the full Prep → Conversation → Debrief lifecycle, learning the system where failure is cheap.

**The product must support:**

1. **Outreach records** attached to a Contact and, where applicable, an Opportunity: what was sent, when, and what came of it. Silence is a normal recorded outcome, handled with Part 4's "close without mourning" emotional register.
2. Member-authored outreach: the product never sends, templates, or auto-drafts messages. The three conversation-ready facts from Research Notes must be at hand while drafting.
3. Informational conversations running through the same lifecycle as interviews — the product must demonstrate, structurally, that the system is one system.
4. The expanded **source check**: the weekly review now asks where opportunities and conversations are coming from, making posted-listing-only pipelines visible as a limitation.

**Anti-requirement:** no volume mechanics. Outreach counts are not celebrated, targeted, or gamified. Five thoughtful messages beat fifty broadcast ones; the product must never imply otherwise.

### Step 5.3 — The Interview Story Library and the Question Library

**Member experience.** The member converts written Proof Stories into **spoken tellings**: sixty-to-ninety-second versions rehearsed aloud, each tagged with the questions it answers ("tell me about a conflict," "biggest failure," load-bearing requirements from Posting Reads). The member then builds the **Question Library** in both directions: questions they expect to face (each mapped to a story or an honest gap answer) and questions they will ask (seeded automatically from their surviving questions). Practice is **retrieval practice**: given a question, reach for the right story.

**The product must support:**

1. The **Interview Story Library** as the spoken layer of the existing Proof Story Library — see Owner Decision 1, where this document recommends extension over duplication. Each story gains: a told version (beats, not script), a duration expectation, and question tags.
2. The **Question Library**, two-sided: *their questions* (expected, mapped to stories/gap answers) and *my questions* (member's own, per-opportunity, auto-seeded from surviving Posting Read and Research Note questions, member-editable).
3. **Retrieval practice** as an activity: question in, story out, aloud, repeatedly. The product supports the drill (see AI Interaction Requirements) but the member's mouth does the work.
4. Honest gap answers: questions that hit a known gap route to the Gap Plan's language ("here's what I haven't done, and here's what I'm doing about it"), not to spin.

**Anti-requirement:** the product must never store or encourage verbatim scripted answers. Beats, tags, and told-aloud practice only. A memorized paragraph is a failure state of this Step.

### Step 5.4 — The Prep Ritual

**Member experience.** Before any conversation, the member runs a bounded prep: roughly thirty minutes for an interview, ten for an informational or recruiter call. The output is one page of **Conversation Prep Notes**: the purpose of this conversation, the three facts, a shortlist of three-to-five likely stories, the member's own questions, and — when compensation may arise — their Salary Expectations line. Cues, not scripts.

**The product must support:**

1. **Conversation Prep Notes** as a per-conversation artifact, one page, assembled substantially from existing material (facts from Research Notes, stories from the Library, questions from the Question Library) rather than written from scratch. Prep should feel like *gathering*, because the member spent Parts 1–4 building exactly this.
2. Tier-sensitive prep depth: Pursue Fully opportunities get full prep; Pursue Lightly gets the light variant. The pursuit tier from Part 4 keys this, as promised.
3. The **time boundary** as a taught constraint, in the tradition of the Posting Read and Research Hour. If assembling Prep Notes takes longer than the prep time itself, the product has failed this Step.
4. Practice sessions (role-play, retrieval drills) as an optional pre-conversation activity, governed by the AI requirements below.

### Step 5.5 — Recruiter Conversations and Salary Expectations

**Member experience.** The member learns the recruiter conversation as its own stakes level with its own incentive structure — the recruiter is neither enemy nor friend, but a professional with a different objective function. The member constructs their **Salary Expectations**: a spoken, rehearsed statement built from the Part 4 compensation floor and verified market ranges, plus a deliberate, pre-decided choice about when to state a number and when to redirect. Rehearsed aloud before it is ever needed, because composure under the compensation question cannot be improvised.

**The product must support:**

1. **Salary Expectations** as a member-level artifact: the floor (from the Filter), the verified market range(s), the member's chosen spoken formulation, and their pre-decided disclosure stance. Per-opportunity verified ranges from Research Notes remain attached to their Opportunities and are visible alongside.
2. Recruiter conversations as ordinary Conversations at the recruiter stakes level — same lifecycle, with the Salary Expectations line included in prep.
3. Recording what the recruiter revealed (range, process, timeline) as conversation evidence flowing into the debrief and the Opportunity record.

**Anti-requirement:** the product must never suggest a number, compute a "market value," or advise on disclosure stance. The floor is the member's, the range verification was the member's, the formulation is the member's.

### Step 5.6 — The Debrief and the Loop

**Member experience.** Within a day of any conversation, the member runs a ten-minute **Conversation Debrief** with three moves: *evidence* (what did I learn about this opportunity — checked against the Filter and Scorecard), *performance* (what did I do well, and what one thing improves next time), and *outcome* (what happened, what's next). When evidence has materially changed, the member **re-runs the verdict** — verdicts are living documents now. Interview outcomes move Opportunities through the pipeline honestly, including offers, which close Part 5 and open Part 6.

**The product must support:**

1. **Conversation Debriefs** as per-conversation artifacts with the three moves above, member-written, short by design.
2. **Interview Outcomes** as recorded facts on the Conversation and its Opportunity: advanced, rejected, silence, offer. Outcomes drive honest pipeline staging (Waiting, Closed) under the Part 4 rules, including close-on-silence.
3. **Verdict updates**: the member can re-run the Opportunity Scorecard and write a new verdict when conversation evidence changes the picture. Prior verdicts are preserved, not overwritten — Part 6 will need the verdict *as it stood when the offer arrived* (Owner Decision 4).
4. The **Conversation History**: a member-level chronological record of all conversations with their debriefs — the Part 5 sibling of the Closed Opportunity History, and like it, a compounding curriculum. The "one thing to improve" entries, read in sequence, are the member's visible skill curve.
5. Debrief evidence routing: a fact learned in conversation that resolves a filter "unknown" or answers a surviving question must land on the Opportunity, completing the unknown-propagation chain end to end.
6. Weekly Pipeline Review continuity: conversations and their outcomes are inputs to the existing four moves. No fifth move is added; the review stays fifteen minutes.

---

## Persistent Artifacts

| Artifact | Cardinality | Lifespan |
|---|---|---|
| Spoken positioning answer | One per member | Permanent; revised with positioning |
| Contacts | One per real person | Permanent |
| Outreach records | One per outreach | Permanent; attached to Contact/Opportunity |
| Interview Story Library (spoken layer) | One told version per Proof Story used | Permanent; grows with the Proof Story Library |
| Question Library | One per member (two-sided; my-questions portion is per-opportunity) | Permanent; living |
| Conversation Prep Notes | One per conversation | Permanent; attached to the Conversation |
| Conversation Debriefs | One per conversation | Permanent; attached to the Conversation |
| Interview Outcomes | One per applicable conversation | Permanent |
| Updated Opportunity Verdicts | Timeline per Opportunity | Permanent; append-only in effect |
| Salary Expectations | One per member | Permanent; deliberately revisable |
| Conversation History | One per member (accumulating) | Permanent; grows in value |

---

## Product Objects

**The Conversation** is the central new object — the second true relational object after Part 4's Opportunity, and designed in the same accreting pattern. A Conversation has: a stakes level (informational / networking / recruiter / interview), a link to a Contact and usually an Opportunity, Prep Notes, a Debrief, and an outcome. The unified curriculum decision lives or dies on this object being singular: four stakes levels, one object, one lifecycle.

**The Contact** is a deliberately lightweight record of a real person, existing to anchor outreach and conversations. Because Contacts describe third parties, the AI Playbook's scrubbing practice extends to them, and product handling of Contact information should be conservative by default (see Open Questions).

The **Opportunity** gains what Part 4 promised it would: attached conversations, outreach, interview outcomes, and a verdict timeline. No structural redesign should be needed if Part 4's extensible-container requirement was honored.

Existing objects gain relationships: Proof Stories gain their spoken layer; the Pipeline consumes outcomes; the Gap Plan receives gap-question routing; the Filter and Scorecard receive live conversational evidence.

---

## Product Behaviors

1. **One lifecycle, always.** Prep → Conversation → Debrief applies at every stakes level. The product makes running the lifecycle the path of least resistance and skipping it a visible, deliberate act — the same structural-honesty pattern as Part 4's artifact chain.
2. **AI prepares; the member performs.** The defining behavioral constraint of Part 5. Everything the product or AI does happens *before or after* the conversation. Nothing crosses into the room. The product never supplies live assistance, real-time coaching, or in-conversation prompts of any kind — and this binds future versions, not just V1.
3. **Retrieval, not recitation.** The product stores beats, tags, and cues; it refuses to become a script vault. Practice features drill retrieval under mild pressure, not memorization.
4. **The member's voice is inviolable.** Outreach messages, positioning answers, debrief reflections, and salary formulations are member-authored. The product never templates, auto-drafts, or auto-completes these fields — extending Part 4's rule about verdicts and pass reasons to everything spoken or sent.
5. **Verdicts are living.** New evidence from conversations legitimately changes verdicts; the product makes re-verdicting easy while preserving the record of what was believed when. Changing one's mind on evidence is taught as a success behavior.
6. **Mutual evaluation is structural.** Every prep includes the member's own questions; every debrief begins with what the member learned about *them*, not how the member was judged. The product's own ordering reinforces the stance.
7. **Skill compounds visibly.** The Conversation History must make improvement perceivable — the sequence of "one thing to improve" entries is the member's growth record and should be easy to read as a sequence.
8. **Rejection and silence stay emotionally cheap.** Recording a rejection or closing on silence is administratively light and neutral, per the Part 4 register. No condolence theater, no streak-breaking shame.

---

## AI Interaction Requirements

AI remains optional throughout, invoked through the member's AI Playbook — with the scrubbing practice now explicitly covering third-party details (Contacts, interviewers, named colleagues in stories). Part 5 defines five named patterns:

| Pattern | Step | AI's role | Hard boundary |
|---|---|---|---|
| Clarity-critic | 5.1, 5.2 | Critique the member's spoken positioning answer or outreach draft for clarity, length, and rambling | Member writes first; AI critiques, never rewrites. No AI-drafted outreach, ever |
| Ramble-detector | 5.3 | Listen to / read a told story and flag where it wanders, buries the outcome, or exceeds its duration | Feedback on structure only; the words stay the member's |
| Retrieval-driller | 5.3, 5.4 | Fire realistic questions (including from the member's own Question Library and the posting's load-bearing requirements) so the member practices reaching for stories aloud | AI asks; the member answers aloud. AI never supplies model answers to be memorized |
| Role-player | 5.4, 5.5 | Play the interviewer or recruiter — including the compensation question — at adjustable difficulty; identify blind spots afterward | Practice only, before the conversation. Nothing live. The Salary Expectations formulation is member-authored before rehearsal begins |
| Pattern-finder | 5.6 | Surface patterns across scrubbed Conversation Debriefs (recurring stumbles, recurring strengths) once enough exist | Findings are hypotheses; only member-confirmed patterns inform practice priorities |

**Absolute prohibitions:** AI never joins, monitors, or assists a live conversation; never drafts outreach, answers, thank-you notes, or salary statements; never evaluates a Contact or interviewer as a person; never advises whether to pursue, accept, or decline anything.

If integrated AI assistance is provided, the sequencing rules (member-first for critique patterns; practice strictly pre-conversation) are product requirements, not documentation suggestions.

---

## Future Product Dependencies

Part 6 (offers, negotiation, decision) is expected to consume:

- **Salary Expectations** — the floor, verified ranges, and rehearsed formulation become the foundation of negotiation. The most direct dependency in the Blueprint.
- **The verdict timeline per Opportunity** — Part 6's offer evaluation compares the offer against the Filter *and* against what the member believed before the flattery started. The verdict as-of-offer-arrival must be retrievable.
- **Conversation Debriefs and recorded evidence** — everything learned about the team, the manager, and the work feeds the offer decision.
- **The Question Library's unresolved items** — questions still unanswered at offer time become offer-stage diligence questions.
- **Interview Outcomes and pipeline staging** — an offer is a pipeline event; Part 6 picks up the Opportunity exactly where Part 5's staging leaves it.
- **The Conversation lifecycle itself** — negotiation conversations *are* professional conversations at the highest stakes level yet. Part 6 should reuse Prep → Conversation → Debrief rather than invent a negotiation-specific mechanism. The product should build nothing in Part 5 that would prevent this reuse.
- **Recruiter conversation records** — process, timeline, and range disclosures inform negotiation posture.
- **Contacts and Conversation History** — references, back-channels, and the eventual "I took the job" follow-ups draw on the relationships built here.

---

## Success Criteria

Part 5 succeeds when, measured through learner outcomes:

1. **Members initiate.** Outreach happens without weeks of dread-delay; pipelines show human sources, not only posted listings.
2. **The lifecycle is actually run.** Conversations — including low-stakes ones — show Prep Notes before and Debriefs after, at roughly the taught time costs.
3. **Interviews become retrieval.** Members report reaching for stories rather than reciting scripts; retrieval drills replace memorization as the practice mode.
4. **The compensation question loses its terror.** Members state or deflect by prior decision, at or above their floor, without improvising under pressure.
5. **Debriefs change behavior.** The "one thing to improve" sequence shows movement — later debriefs cite different weaknesses than early ones.
6. **Verdicts respond to evidence.** Members demote or close opportunities when conversations reveal misalignment — including opportunities that flattered them. Walking away after a good interview, for filter reasons, is the strongest single signal Part 5 worked.
7. **Voice survives.** Outreach and answers sound like the member's Part 1–2 language, not like templates. Recipients respond accordingly.
8. **The felt outcome is reported:** conversations feel like mutual evaluation, not auditions; confidence is attributed to preparation, not personality change.

---

## Owner Decisions

**Decision 1 — Interview Story Library: extension or separate library?** The spoken tellings could be a new library or a spoken layer on the existing Proof Story Library. Recommendation: **extension**. One story, two forms (written for documents, told for conversations). A duplicate library guarantees drift between what the resume claims and what the member says aloud — the exact failure the Blueprint exists to prevent. This is the document's primary simplification recommendation.

**Decision 2 — Debrief enforcement: blocking or encouraged?** Recommendation: split, following the Part 4 Decision 4 logic — recording the **outcome** is required for honest pipeline movement (it is one selection and its absence corrupts the pipeline), while the reflective debrief content is strongly encouraged but not blocking. A coerced reflection is worthless; a missing outcome is a lie in the pipeline.

**Decision 3 — Contact depth.** Recommendation: minimal — name, relationship, relevance, linked conversations, member notes. Anything resembling CRM functionality (reminders, cadences, relationship health) is scope creep with real privacy weight and no Part 5 educational value. Requires owner sign-off because pressure to expand this object will be constant.

**Decision 4 — Verdict history: overwrite or timeline?** Part 4's V1 stored a single living verdict with lightweight change-awareness. Part 5 genuinely requires refinement: Part 6 needs the verdict as it stood at offer arrival. Recommendation: **timeline** — each re-verdict appends; nothing is lost. This is the one place this document recommends revising a Part 4 decision, and it should be ratified explicitly.

**Decision 5 — Integrated practice or playbook-guided?** Role-play and retrieval drills can be delivered as product-integrated AI experiences or as guided practices using the member's own AI tools per the Playbook. This is a genuine product-investment decision with member-experience implications on both sides. If integrated: the sequencing rules and prohibitions above are binding. If playbook-guided: the product must still deliver the drill *structure* (question sources, difficulty framing, blind-spot review prompts) as content.

**Decision 6 — Salary Expectations scope: member-level or per-opportunity?** Recommendation: one member-level statement (floor + formulation + stance), with per-opportunity verified ranges attached to their Opportunities. Per-opportunity salary scripts invite over-engineering of what should be one clear, rehearsed sentence.

---

## Open Questions

Deferred without expanding V1 scope:

1. **Third-party information stewardship.** Contacts and debriefs contain information about real people who are not members. V1 relies on the scrubbing practice and minimal Contact depth; whether the product needs a formal stance on third-party data (retention, member exports, deletion) is deferred but flagged as the most consequential open question in this Part.
2. **Recording and transcribing real conversations.** Members may want to review actual interviews. Consent, legality by jurisdiction, and the risk of turning debriefs into film study make this a careful future decision, not a V1 feature.
3. **Peer practice.** Mock interviews with other members would be powerful and implies a community layer the Blueprint does not yet have. Deferred alongside Part 4's coaching-visibility question — they are probably the same future decision.
4. **Follow-up and thank-you support.** Taught as content in the debrief move; whether the product ever provides follow-up tracking is deferred. Any future version must preserve the member-voice rule — no templates.
5. **Post-search relationship upkeep.** The Contacts built here have value beyond the search. Whether the product supports light relationship maintenance after Part 6 belongs to any future "beyond the Blueprint" product conversation.
6. **Multi-round and panel modeling.** V1 treats each conversation as one Conversation; a five-round process is five Conversations on one Opportunity. Whether processes ever need first-class structure (rounds, panels, stages-within-Pursuing) is deferred until member evidence demands it.
7. **Practice difficulty progression.** If integrated practice ships (Decision 5), whether drills should adapt difficulty over time is a later design question; V1 needs only adjustable, member-chosen difficulty.

---

*End of Part 5 Product Requirements — Version 1.*