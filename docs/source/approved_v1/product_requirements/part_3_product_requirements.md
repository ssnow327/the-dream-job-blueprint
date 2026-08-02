*Thinking...*

> I need to structure a PRD for Part 3 that mirrors whatever format was used for Parts 1 and 2, so I'll establish a consistent template covering purpose, scope, the member journey, key artifacts, step-by-step requirements, AI integration points, content specifications, how it depends on earlier parts, what it feeds into later phases, critical owner decisions, boundaries, and success metrics. I'm settling on a structure with document headers, purpose statement, and product summary, then laying out the five member-facing steps with their teaching content, exercises, and completion checkpoints, followed by the artifacts section that lists the reusable assets produced—all written in prose with minimal lists, using requirement identifiers as inline anchors where needed. I'll keep the formatting clean with headings and prose paragraphs, using bold sparingly for requirement labels and letting the structure do the work rather than relying on excessive formatting.

# Dream Job Blueprint — Product Requirements

## Part 3: Professional Presence

**Document type:** Internal product artifact
**Status:** Draft for review
**Depends on:** Approved production draft of Part 3; approved Product Requirements for Parts 1 and 2
**Constraint:** Technology-agnostic. This document defines what the product must support, not how it is built.

---

## 1. Purpose of This Document

This document translates the approved production draft of Part 3 into product requirements. It defines the member experience the product must deliver, the artifacts the product must support, the dependencies Part 3 places on earlier Parts, the outputs later Parts will rely on, and the decisions the owner must make before implementation. It deliberately avoids software architecture, data models, feature specifications, and platform assumptions. Any delivery format that satisfies these requirements — including a well-produced PDF — is a valid implementation.

---

## 2. Product Summary

Part 3 converts the member's accumulated foundation (direction, evidence, stories, language, positioning) into a coherent public-facing professional presence: a Core Resume, a repeatable tailoring ritual, and a LinkedIn profile — all expressed as one professional identity rendered differently for different audiences.

The emotional promise of the Part, which every requirement below serves, is: **"I never have to start from a blank page again."** The product must make the member experience Part 3 as assembly of existing material, not creation of new material. Any implementation choice that makes Part 3 feel like starting over — blank documents, empty forms disconnected from prior work, exercises that ignore earlier artifacts — violates the core intent of this Part.

---

## 3. Scope

Part 3 comprises five member-facing Steps, delivered in fixed sequence:

Step 3.1 (One Identity, Many Rooms) teaches the single-identity model and produces the Audit List. Step 3.2 (The Core Resume) produces the Core Resume assembled from prior artifacts. Step 3.3 (The Tailoring Pass) teaches a repeatable five-move ritual and produces the member's first tailored resume. Step 3.4 (LinkedIn: The Public Room) produces the member's LinkedIn source text and initiates recommendation requests. Step 3.5 (The Presence Review) applies the Part 2 verification standard (skeptic pass, consistency check, live human test) and closes the Part.

Out of scope for Part 3: job application tracking, interview preparation, outreach and networking activity (Part 4), portfolio hosting, resume file design services, cover letters, and any form of automated resume generation or scoring. The product teaches; it does not write documents for members or grade them algorithmically.

---

## 4. Dependencies on Prior Parts

Part 3 assumes the member possesses, and every exercise draws upon, the following artifacts: the Working Direction Statement, Raw Material Inventory, Proof Story Library (four to six titled stories), Full Story, One-Liner, Through-Line, Market Language Map, Positioning Profile, Gap Plan, Weekly Focus, and AI Playbook.

The product must make these artifacts easy to have at hand while working through Part 3, in whatever way the delivery format allows. In a document-based delivery, this means explicit instructions to gather specific artifacts at the opening of each Step. In richer implementations, prior artifacts may be surfaced alongside exercises. The requirement is proximity of prior work, not any particular mechanism.

The product must not recreate or re-collect any information gathered in Parts 1 and 2. If a member arrives at Part 3 without prerequisite artifacts, the correct product behavior is to direct them back to the relevant earlier Step, not to offer a shortcut version of the missing work.

---

## 5. Member Experience Requirements by Step

### Step 3.1 — One Identity, Many Rooms

The product must deliver the teaching content establishing the "one identity, many rooms" model and the distinction between the resume room (forced, fast, formal reader) and the LinkedIn room (voluntary, slower, warmer reader), including the two governing rules: the documents must never be identical and must always point in the same direction.

The product must support the Presence Audit exercise: gathering current resume and profile (or honestly noting their absence), a timed ten-second stranger read, a sixty-second profile read, comparison against the Positioning Profile, and production of the **Audit List** — a written list of specific misalignments.

The Audit List is a working artifact with a defined lifecycle: created in 3.1, progressively resolved across 3.2 through 3.4, and required to be empty at the close of 3.5. The product must support this lifecycle in a member-visible way. A simple list the member crosses items off is fully sufficient; no richer mechanism is required or preferred.

The product must handle the member who has no existing resume or LinkedIn profile without implying they are behind. The draft's framing ("you're starting clean") must be preserved.

### Step 3.2 — The Core Resume

The product must deliver the teaching content reframing the resume as a positioning document rather than a career history, including: the headline derived from the One-Liner, the summary assembled from the Positioning Profile (with the instruction that it may be written last), evidence lines built by compressing Proof Stories using the "what you did + how + what happened" formula, the story-to-line worked example, honest handling of gaps (fact on the page, gap line spoken, Gap Plan private), skills gated by the Market Language Map, and deliberately plain formatting with the rationale about automated screening.

The product must support the assembly exercise producing the **Core Resume**, including the two per-line tests (stranger comprehension; two-minute defensibility) and the instruction to privately note which working-titled Proof Story sits behind each story-derived evidence line. This story-to-line mapping is a member-private annotation and must never appear in the resume itself; the product must make this boundary unambiguous.

The Core Resume is a permanent, evolving artifact. The product must present it as the master version — never sent as-is to specific postings — and must ensure the member retains it in their own materials.

### Step 3.3 — The Tailoring Pass

The product must deliver the five-move Tailoring Pass as a named, repeatable ritual the member will run for the rest of their search: mark the posting's load-bearing language; check each term against the Market Language Map with three honest outcomes (existing row, genuinely new row, or Gap Plan entry / fit question); reorder rather than rewrite; tilt the summary; final ten-second stranger read.

The product must support the first-run exercise against one real, current posting, including timing the pass to demonstrate speed, and must route unclaimed terms to the correct destination (new Map row only if evidence exists, Gap Plan entry with verdict, or reflection on fit). The pass must never route to fabrication; the teaching content makes this explicit and the product must not soften it.

The Tailoring Pass itself — the five moves — is a reusable process artifact the member keeps. Tailored copies of the resume are disposable byproducts; the product must not treat them as artifacts requiring long-term maintenance.

The product must include the ATS de-escalation content (no tricks, no paid optimization, clean formatting plus honest language is the whole requirement) as a member-protection measure.

### Step 3.4 — LinkedIn: The Public Room

The product must deliver teaching content covering, section by section: the headline (One-Liner adapted for skimming), the About section (Full Story expanded to 150–250 written words, first person, read-aloud test), experience entries (context plus strongest evidence in sentence form, with titles and dates matching the resume exactly while wording deliberately differs), featured work (only where genuine artifacts exist), recommendations (sourced from witnesses inside Proof Stories, with specific easy asks), learning in public (Gap Plan "close" work visible as motion, while the Gap Plan itself remains private), and personality (governed by the interview-comfort test).

The product must support the build exercise, including the read-aloud voice check, identification of one or two recommenders from within Proof Stories, and the explicit requirement that the member keep the master copy of all profile text — headline, About, experience entries — in their own materials rather than only on the platform. This platform-independence requirement is non-negotiable: the member's identity source text must survive any platform change.

The product must include the wobble-handling content for the moment of publishing a public direction, connecting it to the Review Trigger protocol established earlier. This is a load-bearing emotional support moment, not decoration.

The product must not integrate with, automate, or post to LinkedIn on the member's behalf. The member performs all platform actions personally. This is both a simplicity preference and an educational position: the member must own their public presence directly.

### Step 3.5 — The Presence Review

The product must deliver the three tests as the Part's completion standard: the Skeptic Pass on the whole presence ("prove it" against every line), the consistency check (facts identical, wording deliberately different, with word-for-word duplication defined as a failure), and the Ten-Second Test with a real human, including the one additional LinkedIn question ("would you want to talk to me?") and the no-defending listening discipline.

The product must support the closing sequence: emptying the Audit List (with the "resolve or consciously decide — don't drift" standard), the side-by-side check against the Working Direction Statement with routing to the Review Trigger if direction has genuinely shifted, and the Weekly Focus done-and-renew ritual consistent with prior Parts.

The live human test cannot be waived, substituted with AI, or marked complete without occurring. The product may not offer an AI-only path through Step 3.5.

---

## 6. Artifact Summary

Part 3 consumes (without modifying, except where noted): Working Direction Statement, Raw Material Inventory, Proof Story Library, Full Story, One-Liner, Through-Line, Positioning Profile, Gap Plan (may gain new entries in 3.3), Market Language Map (may gain genuinely evidenced new rows in 3.3), Weekly Focus (renewed in 3.5), AI Playbook.

Part 3 produces: the Audit List (temporary; created 3.1, emptied by 3.5), the Core Resume (permanent, evolving), the private story-to-line mapping (permanent member annotation), the Tailoring Pass ritual (permanent process asset), the LinkedIn source text (permanent, member-owned master copy), and initiated recommendation requests (handed forward to Part 4 if deferred).

Later Parts depend on these outputs. Part 4, in particular, assumes the spoken assets are interview-ready via the story-to-line mapping, assumes the LinkedIn profile exists as the destination for people the member meets, and may absorb deferred recommendation asks. Any implementation must ensure Part 3 outputs remain accessible when the member reaches Part 4.

---

## 7. AI Integration Requirements

Part 3 modifies the Part 2 AI rule in exactly one documented direction, and the product must present this modification explicitly as a rule change with its rationale: AI may rephrase what the member has already written; it may never add substance. Any AI suggestion containing a verb, figure, or implication the member's evidence cannot back is rejected regardless of quality of phrasing.

All other Part 2 AI rules carry forward unchanged: AI use is optional at every point; AI outputs are leads to verify, not facts; confidential and identifying details are scrubbed before prompting; AI critiques and flags, the member decides.

The product must support the named patterns from the draft as optional, clearly bounded sidebars: the stranger-read pattern (3.1), the compression pattern and fog-finder pattern (3.2), the match-check pattern (3.3), the voice-check pattern (3.4), and the skeptic and consistency patterns (3.5). Each pattern's boundary — what the AI does versus what remains the member's job — must be preserved as written.

Two prohibitions must survive any implementation: AI must never write the About section (the draft's reasoning about borrowed voice must be retained), and AI must never substitute for the live human test in 3.5. If the product offers embedded AI assistance rather than copy-paste prompts, the embedded experience must enforce these same boundaries and must not drift toward document generation.

---

## 8. Content and Voice Requirements

All member-facing content must maintain the established Blueprint voice: calm, experienced mentor; teach first, explain why, demonstrate, guide reflection; no hype, no buzzwords, no artificial urgency. The Part's recurring hierarchy — evidence before wording, diagnosis before editing, alignment before optimization, truth before marketing, clarity before cleverness — must appear consistently in teaching content, not merely as a slogan.

Two positioning stances from the draft are product requirements, not stylistic choices: the product never encourages members to sound more impressive (the stated goal is "easier to understand"), and the product never sells fear (ATS paranoia, resume-service upselling, and keyword tricks are explicitly de-escalated).

Worked examples must remain modest, concrete, and continuous with examples in prior Parts where practical (the operations-coordinator running example). Examples must model honest, unglamorous evidence, never aspirational inflation.

Each Step must end with a "Check Before You Continue" checkpoint consistent with the format established in Parts 1 and 2. Checkpoints are member self-assessments; the product must not convert them into enforced gates unless the owner decides otherwise (see Section 9).

---

## 9. Owner Decisions Required

**Decision 3-A: Resume template provision.** Should the product include a downloadable plain-format resume template (or several), or teach structure only and let members build in their own tools? A single boring template reduces friction and reinforces the formatting teaching; multiple templates invite choice paralysis and design fixation. Recommendation: one plain template, offered as optional, with the teaching content standing alone without it.

**Decision 3-B: Regional convention handling.** Resume norms vary by country (length, photos, personal details). Version 1 as drafted teaches broadly North American conventions. Options: ship as-is with a brief acknowledgment that local norms vary and members should verify; or produce regional variants. Recommendation for Version 1: brief acknowledgment only. Regional variants are meaningful scope and should be a deliberate later investment.

**Decision 3-C: Checkpoint enforcement.** Consistent with the equivalent decisions in Parts 1 and 2, should Step checkpoints remain self-attested or become required confirmations before proceeding? Recommendation: match whatever was decided for Parts 1 and 2; consistency of the member contract matters more than either option's merits.

**Decision 3-D: Example depth for the LinkedIn About section.** Should the product include one full worked About section (roughly 200 words) for the running example persona? The draft teaches by structure and principle without a complete specimen. A full example accelerates understanding but measurably increases copying. Recommendation: include one full example only if early member feedback shows the About exercise stalling; otherwise ship without.

**Decision 3-E: Platform naming.** The draft names LinkedIn explicitly. Should the product generalize to "professional networking platforms"? Recommendation: keep LinkedIn named. It is where the audience actually is, and the master-copy requirement already protects members against platform dependence. Generalizing would cost clarity for hypothetical portability.

No other owner decisions are identified for this Part. Where the draft already resolved a design question (for example, no LinkedIn automation, no AI-authored About, mandatory live human test), those resolutions are treated as settled and are not reopened here.

---

## 10. Explicitly Out of Scope

The product does not provide, and Version 1 must not drift toward: resume writing services or human review marketplaces; automated resume scoring, grading, or "ATS scan" tools; AI generation of complete documents; LinkedIn API integration, automated posting, or profile syncing; cover letter instruction (a candidate for future content, not silently absorbed here); job boards or application tracking; and design-heavy resume templates. Each of these either contradicts the educational philosophy (the member must own and defend every word) or adds complexity without proportional educational value.

---

## 11. Success Criteria

Part 3 is functioning as intended when a completing member: possesses a Core Resume in which every line traces to their Inventory or a titled Proof Story; can run the Tailoring Pass on a new posting in thirty minutes or less without re-reading instructions; has published a LinkedIn profile whose About section survives their own read-aloud test and whose facts match the resume exactly; has an empty Audit List; has completed a live human Ten-Second Test and changed something because of it; and reports, in whatever feedback mechanism the owner operates, some version of the target feeling — that future professional documents will be assembled from this foundation rather than written from scratch.

The single most important signal of failure would be members experiencing Part 3 as a resume course detached from their prior work. If members are drafting resumes without their Proof Story Library open, the assembly promise has broken, and the implementation — not the member — should be examined first.

---

## 12. Open Questions for Future Versions

Three questions are noted for later consideration without blocking Version 1: whether cover letters deserve a supplementary module built on the same assembly principle (Positioning Profile plus Tailoring Pass logic makes this a natural, cheap extension); whether members changing careers dramatically need additional guidance on experience sections where old titles obscure new direction; and whether an annual "presence refresh" ritual — a lightweight recurring version of Step 3.5 — should eventually be formalized, since the draft's closing promise ("the foundation compounds") implies ongoing maintenance the current Blueprint gestures at but does not yet schedule.

---

*End of Product Requirements — Part 3: Professional Presence.*