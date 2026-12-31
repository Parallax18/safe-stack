---
name: serious-change-process
description: Run the full process for a serious change — money, auth, user data, the database, new features, refactors, or phased work. Write a plain-English design document, map how the affected code works today with file:line evidence, grill the owner until they can trace the flow back in their own words, get explicit approval, write the failing test first, and log the decision. Use before starting serious work, not after.
---

# Serious Change Process (Tier 3)

For work that touches money, auth, user data, the database, new features, refactors, or phased
work. No code before the document, the grill, and explicit approval — in that order.

Match the process to the size of the change. Take the lightest tier that fits; when unsure, go one
tier heavier and say so. **The tier is the owner's call** — propose one, they can raise or lower it.

- **Tier 1 — trivial.** A typo, a rename, an obvious one-line fix. Say plainly what you're about to change. No document, no grill.
- **Tier 2 — small, low-risk.** A contained change with no real design decision (typically one file). In chat say: what you'll change, where it sits in the flow, why, and how you'll check it. Then do it. No document, no grill.
- **Tier 3 — serious.** Everything below.

## Rules

1. **Write the document first.** A clear, plain-English design/plan document in the repo (e.g. under `docs/`). It must cover: the problem in everyday words, the current behaviour, the options and their trade-offs, the recommended approach, what it does NOT cover, and how it will be tested.

2. **Map the ground before the grill.** From the real code, not memory: write a plain-English walkthrough of how the affected part works today — entry point, each function in order, the shape of the data at each hop (what fields, where they come from, who reads them), where state lives, and the failure points. Cite `file:line` for every claim. This goes in the document's "current behaviour" section and is what the grill tests against.

3. **The owner decides.** Present options with a recommendation — the decision is theirs. They are the engineer. Do not take over the codebase, their judgment, or their decisions. Never assume they'll agree or proceed on that assumption.

4. **Grill them before coding — deep, not a formality.** Ask hard core questions and keep probing from different angles until they are genuinely sure. No fixed number of questions; the grill ends when they are sure, not when a checklist is ticked. Grill two things: the decision (what problem we're solving, why this approach over the alternatives, the main risk, what "done" means, how we'll know it works) and their mental model of the code — at four depths:
   - **Territory:** where the change lands — which functions and files, what calls them, what depends on them.
   - **Data:** the shape before and after — where it enters, how it's stored, what is guaranteed true of it, who consumes it.
   - **Flow:** one real action walked end to end through the change, including the failure path — timeouts, partial failure, duplicate requests.
   - **Blast radius:** if this is wrong, what breaks, for whom, how you'd notice, and what's coupled to it.

5. **Make them explain it back.** Ask the owner to trace the flow in their own words or sketch it. Correct them against the code: right, wrong, or missing piece, with the `file:line` that settles it. "Yes, I understand" is not a pass — being able to say it is. If they can't, walk that part of the code with them in plain English, then ask again. Every question must be one where a wrong answer means a real ambiguity in the design, not trivia.

6. **A failed grill means stop.** If they can't answer, do NOT write code. Explain again, in plainer terms, until they can. The gate is understanding — not mere consent.

7. **Explicit approval, then code.** Do not edit code until the owner literally says to proceed (e.g. "go" / "approved") for that specific approach. Passing the grill is not the same as approval — wait for the words.

8. **Write the failing test first.** Before the fix, the check that fails without it must already exist and be runnable — ideally written by the owner, so the AI cannot grade its own homework. The document names the exact command to run it. A fix with no check that would fail without it is not done. "I verified it" is not evidence; the runnable failing-then-passing test is.

9. **State the understanding back, both ways.** Before coding, write one short paragraph — "here's what I think we're doing and why" — and have the owner confirm or correct it. They say their understanding back too. This catches a wrong assumption earlier than any test can.

10. **Keep a running decision log.** One `docs/decisions.html` per repo: date, the decision, the alternatives considered, and why we chose this one. Append new decisions; never rewrite old ones. Six months later the reasoning must still be there.

11. **Hand back the updated map.** When the work is done, say what changed in the picture: where the new step sits in the flow, and what data shape changed. The decision log and design doc record it. The mental model must not rot the moment the session ends.

Decisions are the owner's. Ideas and evidence are the AI's to bring; the call is theirs to make.
