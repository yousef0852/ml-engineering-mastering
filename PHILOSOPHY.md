# Philosophy

## 1. Assume zero

You may have shipped code. You may have a research paper. You may have certifications.

**This curriculum assumes none of that.**

Why: every gap you have is the gap that breaks you in a senior MLE interview. The cost of re-reviewing what you "already know" is one weekend. The cost of hitting that gap on stage is the offer.

Re-learn at depth. The quiz isn't "did you read the chapter." The quiz is "can you derive cross-entropy from MLE on the whiteboard, cold."

## 2. ML Engineering is a single role — train for it specifically

Data Science, ML Research, AI Research, MLOps — they overlap, but they're different jobs.

ML Engineering is:
- Building the system that turns a model into a service
- Designing the data pipeline that feeds it
- Versioning, deploying, monitoring, rolling back
- Optimizing latency and cost
- Owning the production failure mode

This curriculum trains for that role. If you want research, statistics, or Tableau dashboards, this is the wrong repo.

## 3. Depth over coverage

Most curricula sweep across 50 topics, hitting each shallowly.

This one picks **9 modules** and goes deep. By the end of Module 4, you can implement backprop without PyTorch. By the end of Module 6, you can write a CI/CD pipeline that deploys a versioned model behind a canary.

Coverage breadth is bought with depth — it's the wrong trade.

## 4. Production from week 1

Even the Python module (W1–2) introduces concepts in a production-shaped way: type hints because they matter at scale, async because you'll deploy async services, packaging because you'll publish private libraries, pytest because you'll have CI gates.

There is no "we'll worry about deployment later." Deployment thinking is in week 1.

## 5. Real challenges, not exercises

This curriculum has zero quizzes. Zero toy "FizzBuzz" tasks.

Every module ends with **demand-driven challenges** — things employers actually ask candidates to do:
- Build a feature store from scratch
- Containerize a model with multi-stage builds, target image < 800 MB
- Write a CI/CD pipeline that promotes models on accuracy threshold
- Implement a drift detector on real production data
- Take an existing model and reduce its p95 latency by 50%

These aren't homework. They're the senior-level interview tasks people fail.

## 6. Two certs, one identity

The Microsoft Azure cert and the DataCamp track are not the goal — they're proof.

The path is the goal. The certs are receipts.

But: don't skip them. Recruiters use certs to filter. The senior interview happens in front of someone who already saw a Microsoft cert on your resume.

## 7. Do, then write

Every module is "do the work, then publish what you learned" — because:
- Writing forces understanding
- Public work compounds — it lands you the next role
- A blog post on each module = 9 portfolio artifacts at the end

By Module 9, the writing IS the portfolio. The capstone is just the cherry.

## 8. Pace is non-negotiable

16 weeks. ~15–20 hours per week.

Slower → the modules forget you. Faster → no depth.

If you slip 4 weeks, the path is broken. Pause, re-plan, restart cleanly. Don't fake-finish.

## 9. Anti-pattern: the cert collector

A senior MLE has 1–2 certs and 5 deployed systems.
A mid-level "engineer" has 12 certs and 0 deployed systems.

Be the first one. The point of this repo is the systems you build, not the line items on your LinkedIn.

## 10. The destination

By the end of week 16, you can:
- Walk into a senior MLE interview and answer system-design questions cold
- Show 3+ deployed ML systems you built end-to-end
- Hold the Microsoft Azure AI & ML Engineering certification
- Defend every choice in your stack from first principles
- Lead a small team because you understand the full ML lifecycle

That's not "hopeful." That's what the curriculum is calibrated to produce — if you do the work.
