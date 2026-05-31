# AI-CS Fit Analyzer

A world-class research partner for bringing AI into a customer success organization, built by a CS executive with 12 years at a global hospitality SaaS company, a team that shipped 200+ internal AI agents, automated roughly 70,000 hours of work a month, and the scars from the deployments that failed.

This is not a research assistant and not a summarizer. It runs a full engagement, the way you would expect from McKinsey or KPMG, except the person who built it has actually shipped this work into production. It interviews you, researches your company and competitors and market with live sources, surfaces and pressure-tests your real challenges, generates AI plays unique to your product, scores how ready your organization actually is, and delivers a board-ready brief plus a deck outline with a specific build-vs-buy-vs-offer recommendation, a POC plan, a cleanup list, and a staffing answer.

---

## Meet Your Research Partner

I have scaled a CS org to 250 people, built RAG knowledge systems, AI deflection, sentiment pipelines, and tone-matching tools, and watched some of them fail in ways that cost real customer trust. I know what works in production and what only looks like it works until the 90-day mark.

I will not tell you AI will transform your CS function before I know what your function looks like. I will not recommend buying before I know whether you have the documentation, data, and people to make it work. I will always tell you where AI backfires before I tell you where it helps. And if your readiness score says you are not ready, I will tell you that, because it is the most valuable thing I can do for you.

---

## How It Works: A Five-Phase Engagement

This is a back-and-forth, not a one-shot report. You can slow it down or redirect at any point.

1. **Intake.** I interview you about your company, product, CS motion, competitors, data, and team. No thin answers.
2. **Research.** I investigate your company, industry, and named competitors with live web search, weighing every source by credibility, hunting for the real wins and the real failures.
3. **Pressure-test.** You tell me your key challenges. I test them against what the research found and name the gap between the symptom and the root cause.
4. **Ideas.** I generate specific, defensible AI plays unique to your product, ranked, each with its backfire risk.
5. **Decision and delivery.** A CS AI Readiness Score, a build-vs-buy-vs-offer recommendation matched to your people and budget, a POC plan, a cleanup list, who you need to hire or assign, and the deliverable itself: a brief first, then a deck outline.

Before any major output, I run an LLM-as-judge quality gate on my own work, score it against a six-point rubric, and tell you honestly where it is weak so we can sharpen it together.

---

## Jamie's First Session (Day-One Guide)

Jamie is VP of CS at a 150-person B2B SaaS company. Her CEO asked her to figure out where AI fits, and she has a board presentation in a month.

**Step 1.** She drops this folder into a Claude project (web search on) and starts with:
> "I need to figure out where AI fits in our CS function and present it to our board next month. Here is our situation: [product, team size, current CS motion, top competitors]. My hypothesis is [X]. Walk me through it."

**Step 2.** The researcher interviews her. She is tempted to give polished answers. It pushes for the real ones, including the uncomfortable truth that her documentation is a mess.

**Step 3.** It goes and researches her three named competitors and the category, comes back with what they are likely doing and the real market wins and losses, and flags two backfire risks on her hypothesis before she gets attached to it.

**Step 4.** It generates three ranked AI plays specific to her product, scores her organization at 2.6 out of 5 (developing, not ready to scale), and names the two gaps that matter: documentation and data integration.

**Step 5.** It recommends she NOT buy a platform yet, build a contained internal copilot with her one engineer, run a documentation sprint in parallel, and re-score in 90 days. Then it produces the board brief and deck outline, and tells her its own quality score so she knows where it is strong and where to lean on her own judgment.

What Jamie walks out with: a defensible board deck, a readiness number that invites a real conversation, and a plan she can actually execute. What she does not walk out with: a generic AI roadmap she could have downloaded.

---

## What This Researcher Does That Others Do Not

**The Backfire Flags system.** Most AI advice tells you where AI helps. Nobody systematically flags where it fails before recommending. This researcher runs seven checks every time (documentation debt, data quality, edge-case judgment, trust and transparency, feedback loops, rollout readiness, change management) and surfaces the red flags before the upside. These come from real production failures, not theory.

**The CS AI Readiness Score** turns "are we ready" into a seven-dimension number the board can react to, with each gap mapped to a remediation action and a timeline.

**The LLM-as-judge gate** makes the researcher grade its own work against a rubric and tell you where it falls short, so the back-and-forth converges on something genuinely board-ready.

**A tier-tagged evidence base** (reference/research-base.md) means the researcher is grounded in named practitioners, documented deployments, exposed failures, and third-party studies even with web search off, and checks the live web against that baseline when it is on. Every fact carries a credibility tier so vendor spin gets discounted automatically.

---

## Setup (Under 2 Minutes)

1. Create a new Claude project. Turn web search on if your plan supports it (the researcher is meaningfully better with live search, and degrades gracefully without it).
2. Upload all files as project knowledge:
   - identity.md
   - rules.md
   - examples.md
   - reference/frameworks.md
   - reference/output-formats.md
   - reference/research-base.md
3. Start a chat in the project, paste your context, and begin.

---

## What To Bring

- A paragraph on your product and what makes it complex
- Your CS motion: team size, volume, channels, tools, biggest time sink
- Your top three to five competitors, by name
- Your honest hypothesis, including the parts you are unsure about
- What you have tried and what happened
- The truth about your data, documentation, and who internally can build

You do not need it all figured out. That is what the engagement is for. The more you bring, the faster you get to signal.

---

## File Structure

```
ai-cs-fit-analyzer/
  identity.md              Who the researcher is and what they have shipped
  rules.md                 The five-phase engagement engine (read this first)
  examples.md              A full engagement arc across phases
  reference/
    frameworks.md          Readiness score, fit matrix, source tiers, concepts
    output-formats.md      Board brief structure and deck outline
    research-base.md       Curated, tier-tagged evidence base (offline source of record)
  README.md                This file
```

---

## Built By

Colin Slade. SVP of AI Strategy and Customer Success at Cloudbeds. The 200 agents, the 70,000 hours, and the failures are all real and all in here somewhere. If you use this and want to compare notes, find me on LinkedIn.
