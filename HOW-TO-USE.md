# How To Use This Repo

A 5-minute operating manual.

---

## Daily

1. Open the **current module** in `curriculum/`.
2. Pick the next concept from its README.
3. Spend the day on it. **One concept per session, minimum 90 minutes.**
4. Close the day with one of:
   - A line of code committed to a learning repo
   - A 5-bullet note on what you understood
   - One real challenge attempted (even if not finished)

If a session ends with none of those three, the session didn't happen.

---

## Weekly

- **Friday evening:** read the module's "Real Challenges" section. Pick one. Spend Saturday morning on it.
- **Sunday:** check progress against the curriculum timeline. Are you on week N or are you behind?

If behind by more than 1 week, **don't double up next week.** Slow the rhythm — depth matters more than calendar.

---

## Per Module Completion

A module is "done" only when:

1. All concepts in the README are understood (you can explain them)
2. At least 2 of the "Real Challenges" are completed and pushed to a public repo
3. One blog post or LinkedIn post (bilingual: Arabic + English) is published describing what you learned
4. The corresponding Microsoft cert course (where applicable) is completed
5. The module's row in `progress.md` is checked off

Skipping any of those = module not done. Don't progress.

---

## Cert Strategy

The Microsoft Azure AI & ML Engineering Professional Certificate is a 9-course Coursera series.

Run it **in parallel** with the curriculum:
- Module 1–2 (Python) ↔ Microsoft Foundations of AI
- Module 3 (Classical ML) ↔ Microsoft ML with Python
- Module 4 (Deep Learning) ↔ Microsoft Deep Learning + GenAI
- Module 6 (MLOps) ↔ Microsoft Production-Ready ML on Azure
- Module 7 (Azure) ↔ Microsoft Azure for AI/ML
- Module 8 (Advanced) ↔ Microsoft Advanced AI/ML Techniques + Capstone (XAI + FL)

See [`certifications/microsoft-azure-ai-ml.md`](certifications/microsoft-azure-ai-ml.md) for the full mapping.

DataCamp is optional but recommended as a fast practical layer running in parallel.

---

## Real Challenges Vs Exercises (Difference)

**Exercise** (avoided here): "implement a list comprehension that squares numbers."
**Real challenge** (the standard here): "given a 5GB CSV that doesn't fit in memory, implement a streaming aggregation that computes per-region averages and writes results to Parquet — under 30 seconds."

The first one teaches syntax. The second one teaches the actual job.

---

## What To Expect From Each Module's README

Every module follows this template:

```markdown
# Module XX — Title

## What This Module Owns
[1 paragraph: the one thing this module makes you good at]

## Concepts (in learning order)
[a numbered list, each item with: definition + why it matters + depth target]

## Curated Resources (limited list)
[3–5 only — primary, alternatives, in-depth optional]

## Real Challenges
[3–5 demand-driven tasks that prove the skills]

## Microsoft Cert Mapping
[which cert course, which module, which lessons]

## Definition of Done
[the 5-point check]

## Anti-Patterns
[what to avoid]
```

If a module's README skips any of those, it's a bug — flag it.

---

## Tracking Progress

The repo includes [`progress.md`](progress.md) (created on first use) — a simple checklist of all 9 modules and the cert courses, with dates. Update weekly.

That's the only progress system. No fancy dashboards. The work IS the dashboard.

---

## What If You Already Know X?

If you genuinely know a concept (you can explain it, derive it, defend it):
- Read the module's README anyway — you may discover gaps you didn't know you had
- Skip the resources section
- **Still do the Real Challenges** — they're the ground truth, not the readings

If you can do all the Real Challenges in a module already, you're done with that module. Mark it and move on.

---

## What If You Get Stuck

Three steps, in order:

1. Re-read the curated resources for that concept. Most "stuck" comes from skipping the source.
2. Search for one specific question on official docs (PyTorch, sklearn, Microsoft Learn). Skip random tutorials.
3. Ask one specific question to a senior peer or a community forum. Specific question = "why does my model's accuracy drop after epoch 3 with this Adam config" — not "help with my model."

If still stuck after step 3, the gap is in a previous module. Go back.

---

## After Module 9

Pick a track in [`tracks/`](tracks/) and specialize. Or apply for senior MLE roles directly. Or both.

Whatever happens after Module 9 — **the foundations are now permanent**. That's the entire point.
