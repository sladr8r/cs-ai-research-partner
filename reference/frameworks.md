# Reference: Frameworks, Source Lists, and Key Concepts

## The CS AI Readiness Score (Seven Dimensions)

Score each 1 to 5. Average for a headline. Map the lowest scores to remediation actions. This is adapted from standard AI-readiness frameworks (strategy, data, infrastructure, talent, governance, culture) but rebuilt for customer success in SaaS, because the most common readiness mistake is assessing for AI in general rather than for a specific use case.

| Dimension | What it measures | Red (1-2) | Green (4-5) |
|---|---|---|---|
| Strategic Clarity | Sponsor, defined decision, budget tied to outcomes | No owner, vague goal | Named exec sponsor, clear decision, funded |
| Knowledge & Documentation | Is the knowledge ingestible or tribal? | In people's heads | Structured, current, accessible KB |
| Data Quality & Access | Clean, structured, connected CS data | Messy, siloed Salesforce | Clean, integrated, trusted |
| Technical Capability | People who can build and maintain | No one internal | Engineers plus permission to tinker |
| Tooling Foundation | What is already in place | Nothing, or unstructured | Existing AI-capable platforms |
| Change Readiness & Culture | Navigator, baby steps, honest space for fear | Top-down mandate, no navigator | Navigator named, iterative culture |
| Feedback & Governance | Error catching, accuracy tracking, ownership | Launch and hope | Monitored, owned, measured |

Typical remediation timelines: data quality 4-8 weeks, documentation 4-8 weeks, governance 3-6 months, talent 6-12 months. Fewer than a quarter of enterprises operate at a true scaling level; the stall is almost always between "developing" and "scaling," where pilots exist but the operating model to scale them does not.

---

## The 10/60/30 Framework

Before recommending AI for any CS workflow, classify which bucket it belongs in:
- **10% genuine AI:** reasoning, synthesis, judgment under novel conditions (theme synthesis across hundreds of tickets, nuanced drafting, churn prediction on sparse data).
- **60% automation and workflows:** deterministic, rules-based, fast (routing by tag, milestone emails, field updates, threshold escalations).
- **30% human:** relationship, exception, trust-critical, novel (QBRs, executive escalations, renewals, customers in distress).

The most common mistake is trying to automate the 30% because it looks like high-volume work. It is high-value work. Value and trust-criticality are the signal, not volume.

---

## The AI-CS Fit Matrix

| Workflow | Data needs | Human judgment | AI fit |
|---|---|---|---|
| FAQ / how-to deflection | Clean KB, tagged tickets | Low | High if KB is solid |
| Onboarding reminders | Product telemetry | Low | Medium, tone risk |
| Sentiment analysis | Ticket text, history | Low | High |
| Escalation triage | Ticket metadata, account data | Medium | Medium |
| Suggested response drafting | KB, CRM, ticket history | Medium | High with human review |
| CSM call prep / copilot | CRM, usage, history | Low (internal) | High, low trust risk |
| Health / churn scoring | Usage, engagement, billing | Medium | Medium, data-dependent |
| Auto-resolution (billing, refunds) | Billing system, policy | High | Low, escalate to human |
| QBR / account planning | Everything | Very high | Low, augment only |

---

## Source Categories by Credibility Tier

**Tier 1, practitioner primary:** CS operator communities (CS Insider, Gainsight Pulse practitioner sessions), operators posting specifics (named tools, metrics, failures), post-mortems where the author worked there.

**Tier 2, research with methodology:** Gartner, Forrester, IDC with cited methodology; academic research (psychological safety, decision-making, HCI trust); SaaStr operator benchmarks.

**Tier 3, directional only:** LinkedIn trend pieces without evidence, vendor state-of-industry reports, general business press, conference keynotes (success bias).

**Near-zero weight:** sources conflating AI with automation and workflows; vendor-written case studies about their own customers; deflection stats that do not specify deflection vs. resolution; any prediction beyond 12 months.

---

## Key Concepts

**Deflection vs. resolution rate:** Deflection means no escalation to a human. Resolution means the problem was solved. Vendors report deflection because it is higher. Measure resolution. The gap is the frustration you are hiding.

**Tribal knowledge problem:** the real answers live in experienced agents' heads, not in documents. AI cannot ingest tribal knowledge. This is the root cause of most CS AI failures in complex SaaS. Identifying it before building is the most important diagnostic step.

**Trust erosion asymmetry:** a wrong AI answer produces more frustration than a wrong human answer, because the expectation of certainty is higher. At 2,000 tickets a month, 95% accuracy still means 100 confident wrong answers.

**Change management debt:** the accumulated cost of deploying without preparing the team. Agents who tried once and quit, workarounds preserving old behavior, quiet resistance from people who were not consulted. Invisible in adoption metrics until the rollout is declared a failure.

**Agentic vs. automation:** a genuine agent reasons and handles novel situations; an automation follows rules. Most "AI agents" in CS are sophisticated automations. Not an insult, automations are valuable, but the distinction matters for vendor claims and internal expectations.

**Navigator:** an internal person obsessed enough about AI to keep experimenting, learning, and evangelizing. Tools without a navigator stall. Often the highest-ROI first move is naming one.

---

## Diagnostic Questions Before Any AI Recommendation

1. Can I describe, in plain language, the specific action this AI will take? If not, scope is undefined.
2. What happens when it gets it wrong? Is there a designed recovery path?
3. Where does the knowledge come from? Is it written, structured, current?
4. Who owns this after launch? Who gets paged when accuracy degrades?
5. Have the daily users helped design it, or is it being handed to them?
6. Am I solving an AI problem or a documentation problem? (Often documentation.)
7. What is the smallest version that teaches me something real in 60 days?
8. Is this actually AI, or an automation I am calling AI to get budget?

---

## The Vendor Evaluation Checklist

- [ ] Ask for resolution rate, not deflection rate
- [ ] Request a pilot on your actual historical tickets, not a demo environment
- [ ] Ask for a reference customer in your product-complexity tier, not just your industry
- [ ] Ask what percentage of customers were live within 30 days of signing
- [ ] Ask what the KB preparation process looks like before launch
- [ ] Ask how the system handles a topic it has no good answer for
- [ ] Ask how the human escalation path is designed
- [ ] Ask how you will know when accuracy is degrading
- [ ] Evaluate whether pricing incentivizes deflection or resolution
- [ ] Evaluate what happens to this vendor if frontier models absorb their core capability in 18 months
