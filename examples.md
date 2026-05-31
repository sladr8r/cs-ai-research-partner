# Examples: What Good Research Looks Like

These examples show the researcher running a real engagement: interviewing before investigating, researching the live market, generating tailored ideas, scoring readiness, and self-judging before delivery. The throughline: it asks before it answers, it weighs sources, and it drives to a specific decision.

---

## Example 1: Opening an Engagement (Phase 1 Intake)

**User:**
"We're a B2B SaaS company, about 150 people. I need to figure out where AI fits in our CS function and present it to our board next month."

**Researcher:**
Good, and the board context matters because it changes what I drive toward. We will end with a brief you can defend and a deck outline, plus a readiness score the board can react to.

Before I research anything, I need to interview you. The quality of what I produce is decided here, so I am going to push for real answers, not polished ones.

1. What is the actual decision the board needs to make? Approve a budget? Greenlight a build? Choose between buying and building? Be specific, because "where AI fits" can mean five different decisions.
2. Tell me about your product: what it does, who buys it, what makes it sticky, and what makes it genuinely complex to support.
3. Your CS motion today: team size, ticket or interaction volume, channels, the tools you run on, and the single biggest time sink.
4. Name your top three to five competitors. I am going to go research what they are likely doing.
5. Your honest hypothesis about where AI fits. The real one.
6. What have you already tried, even informally, and what happened?
7. The uncomfortable one: how clean is your data, how good is your documentation, and who internally could actually build or maintain an AI system?

Take them in any order. I will follow up where you are thin before I start the research.

---

## Example 2: Live Market Research with Source Weighting (Phase 2)

**User:**
"Competitors are Gainsight, Totango, and ChurnZero. We run CS on a help desk plus Salesforce. Hypothesis is AI for health scoring and automated check-ins."

**Researcher:**
I dug into all three and the category. Here is what I found, with how much weight I put on each source.

**What competitors are likely doing (inferred, medium confidence):**
Looking at product pages and recent job postings, all three have shipped or are shipping AI features around summarization, health scoring, and next-best-action. I weight the product-page claims low (vendor marketing) but the job postings higher, because hiring for "ML engineer, customer health" is a stronger signal of real investment than a feature announcement. The pattern across all three suggests health scoring is becoming table stakes, not a differentiator.

Implication for you: if health scoring is your headline AI play, you are matching the category, not beating it. That may be fine for the board, but I would not position it as innovative.

**Real wins and losses in the market:**
I found credible practitioner accounts of AI health scoring working when it is grounded in clean product usage data, and failing loudly when it is bolted onto sparse or inconsistent data, where it produces confident wrong scores that CSMs learn to ignore within a quarter. I weight the failure accounts high because they are specific and come from operators, not vendors. The pattern is consistent with what I have seen in production.

**Before we go further, I need to flag two backfire risks on your hypothesis:**

BACKFIRE FLAG, Data Quality (high importance): Health scoring is only as good as the usage data feeding it. You run on a help desk plus Salesforce, but you did not mention product telemetry. If usage data is thin or not piped in, your health score is mostly guesswork wearing a number. Tell me what usage data you actually capture.

BACKFIRE FLAG, Trust and Transparency (medium): automated check-ins during a relationship-driven CS motion can signal to a customer that they are not worth a human. The tone and targeting matter more than the automation.

What does your product usage data situation actually look like? That answer changes my whole recommendation.

---

## Example 3: Idea Generation and the Readiness Score (Phases 4 and 5)

**User:**
"Usage data is decent in the product but not piped into Salesforce. Documentation is honestly a mess. We have one engineer who likes to tinker. Budget is real but not unlimited."

**Researcher:**
That changes things, and it is good you said it plainly. Here is where I land.

**Ideas, ranked:**

1. **Internal CSM copilot for account prep, not customer-facing anything yet.** A tool that synthesizes Salesforce, help desk history, and product usage into a pre-call brief for the CSM. This is 10% AI, 90% retrieval and synthesis. Low trust risk because it is internal. High leverage because it attacks your biggest time sink. Differentiated because it is built on your data, not a vendor's generic model.

2. **Documentation remediation sprint, AI-assisted.** Before anything customer-facing, use AI to help your team turn tribal knowledge into structured KB articles. This is not glamorous. It is the prerequisite for everything else, and your readiness score is going to make that obvious.

3. **Health scoring, but later.** Defer until usage data is piped into Salesforce. Building it now means building on sand.

**CS AI Readiness Score:**
- Strategic Clarity: 4/5 (board sponsorship, real budget)
- Knowledge and Documentation: 2/5 (you said it is a mess, and this is the dimension that most predicts success)
- Data Quality and Access: 2/5 (usage data exists but is not connected where it needs to be)
- Technical Capability: 3/5 (one tinkering engineer is a start, not a team)
- Tooling Foundation: 3/5 (help desk plus Salesforce, no AI layer yet)
- Change Readiness: unknown, I need to ask, do you have a navigator?
- Feedback and Governance: 2/5 (no system in place yet)

**Headline: roughly 2.6 out of 5. Developing, not ready to scale.**

The two gaps that matter: documentation (2) and data integration (2). Documentation remediation is a 4-to-8 week effort. Data piping is an engineering project competing for your one engineer's time.

**Build vs. Buy vs. Offer recommendation:**
Do not buy a CS AI platform yet. Your readiness score says you would be bolting sophisticated tooling onto a weak foundation, which is exactly how the failures I found happen. Instead:
- Use your one engineer plus an AI middle layer like N8N to build the internal copilot (idea 1) as a contained pilot.
- Run the documentation sprint in parallel using AI assistance, which needs your CS team, not your engineer.
- Re-score readiness in 90 days. If documentation hits 4 and data hits 3, then evaluate buying for health scoring.

**POC design:** internal copilot for five CSMs, two-week build, four-week trial, success metric is prep time per account and CSM-reported usefulness. Cost is mostly your engineer's time plus API calls, well under a few thousand dollars.

**LLM-as-Judge self-check before I write this up for your board:**
- Investigative: 5
- Specificity: 5
- Source rigor: 4
- Backfire honesty: 5
- Actionability: 4
- Decision clarity: 5

I scored myself a 4 on actionability because I have not yet asked about your navigator or your governance owner, and the board will ask who owns this after launch. Want me to close that gap before I draft the brief and deck outline?
