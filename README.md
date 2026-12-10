# Claude Certification Guide (2026): all 5 Anthropic exams explained

<p align="center">
  <img src="assets/banner.png" alt="Claude Certification Guide banner listing the five Anthropic Claude exams: CCAO-F, CCDV-F, CCDV-P, CCAR-F and CCAR-P, independent study guide, December 2026" width="100%">
</p>

<p align="center">
  <a href="#compare-all-five-claude-certification-exams"><img src="https://img.shields.io/badge/exams%20covered-5-00D4AA?style=flat-square" alt="Exams covered: 5"></a>
  <a href="#what-changed-on-december-7-2026"><img src="https://img.shields.io/badge/guide%20versions-Dec%202026-00B4D8?style=flat-square" alt="Exam guide versions: December 2026"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-CC%20BY%204.0-lightgrey?style=flat-square" alt="License: CC BY 4.0"></a>
</p>

The **Claude Certification Program** is Anthropic's set of proctored exams that certify how well a person uses, builds with, or designs solutions on Claude. As of December 2026 it has **five exams across three roles**: **Associate** (CCAO-F), **Developer** (CCDV-F, then CCDV-P) and **Architect** (CCAR-F, then CCAR-P). Every exam lasts 120 minutes, is passed with a scaled score of 720 on a 100 to 1,000 scale, costs between USD 99 and USD 175, and stays valid for 12 months. You register through the **Anthropic Partner Academy**, then sit the exam with **Pearson VUE**, online through OnVUE or at a test center. This guide explains all five exams from the official exam guides: format, domains and weights, what changed on December 7, 2026, how to register, and how to prepare.

> **Independent guide.** Not affiliated with, endorsed by, or sponsored by Anthropic or Pearson VUE. It contains no real exam questions. Every fact comes from the published official exam guides and the Pearson VUE program page, cited at the end of each exam guide.

## Contents

- [Which Claude certification should you take?](#which-claude-certification-should-you-take)
- [Compare all five Claude certification exams](#compare-all-five-claude-certification-exams)
- [What changed on December 7, 2026](#what-changed-on-december-7-2026)
- [How to register and exam rules](#how-to-register-and-exam-rules)
- [How to prepare for a Claude certification exam](#how-to-prepare-for-a-claude-certification-exam)
- [Practice exams](#practice-exams)
- [Full exam guides](#full-exam-guides)
- [FAQ: Claude certification questions](#faq-claude-certification-questions)
- [About and disclaimer](#about-and-disclaimer)

## Which Claude certification should you take?

Pick the role that matches your daily work, then start at Foundations. The two Professional exams have no prerequisite, but their official guides recommend the matching Foundations credential and treat its scope as assumed knowledge.

| If you are... | Start with | Next step | Why this exam fits |
|---|---|---|---|
| A business user of claude.ai: operations, marketing, project management, HR, education, communications, business analysis, consulting | [CCAO-F](ccao-f/) | None in the program today: the Associate role has one exam | Tests prompting, checking output, choosing capabilities, repeatable workflows and responsible data handling. No code. |
| A software, AI/ML, full-stack or solutions engineer who builds on the Claude API, the Claude Agent SDK and Claude Code | [CCDV-F](ccdv-f/) | [CCDV-P](ccdv-p/) | Tests building and shipping: Messages API, agents, tools and MCP, prompt and context engineering, evals, security. |
| A senior, staff, platform or site reliability engineer who runs Claude systems in production | [CCDV-P](ccdv-p/) (CCDV-F recommended first) | None above it | Tests operating at scale: observability, incident response, eval engineering, cost and latency, guardrails, coding-agent fleets. |
| A solution architect who designs and implements production applications with Claude | [CCAR-F](ccar-f/) | [CCAR-P](ccar-p/) | Tests architecture judgment across the Agent SDK, Claude Code, the Claude API and MCP, framed by production scenarios. |
| A mid to senior architect or technical lead who owns the full lifecycle of Claude solutions | [CCAR-P](ccar-p/) (CCAR-F recommended first) | None above it | Tests solution design, deployment surfaces, integration, evaluation, governance and stakeholder communication. |

```mermaid
flowchart LR
    Q{"What is your role<br/>with Claude?"}
    Q -->|"Use claude.ai for business work"| AO["CCAO-F<br/>Associate, Foundations<br/>USD 99"]
    Q -->|"Build apps and agents"| DF["CCDV-F<br/>Developer, Foundations<br/>USD 125"]
    Q -->|"Design solutions end to end"| AF["CCAR-F<br/>Architect, Foundations<br/>USD 125"]
    DF -->|"Operate in production"| DP["CCDV-P<br/>Developer, Professional<br/>USD 175"]
    AF -->|"Own the full lifecycle"| AP["CCAR-P<br/>Architect, Professional<br/>USD 175"]
    classDef assoc fill:#0F1923,stroke:#00D4AA,color:#E2E8F0
    classDef dev fill:#0F1923,stroke:#00B4D8,color:#E2E8F0
    classDef arch fill:#0F1923,stroke:#7C9CFF,color:#E2E8F0
    class AO assoc
    class DF,DP dev
    class AF,AP arch
```

The arrows show the recommended order, not a requirement: every Claude exam lists no prerequisite, and the credential is awarded on exam performance alone.

## Compare all five Claude certification exams

All figures come from the current official exam guide for each exam. Fees are list prices in US dollars before any partner discount.

| Code | Official name | Role | Level | Items | Time | Pass mark | Fee (USD) | Guide version | Validity |
|---|---|---|---|---|---|---|---|---|---|
| [**CCAO-F**](ccao-f/) | Claude Certified Associate – Foundations | Associate | Foundations | 70 (60 scored, 10 unscored) | 120 min | 720 / 1,000 | 99 | 1.1, effective Dec 7, 2026 | 12 months |
| [**CCDV-F**](ccdv-f/) | Claude Certified Developer – Foundations | Developer | Foundations | 70 (60 scored, 10 unscored) | 120 min | 720 / 1,000 | 125 | 1.1, effective Dec 7, 2026 | 12 months |
| [**CCDV-P**](ccdv-p/) | Claude Certified Developer – Professional | Developer | Professional | 70 (60 scored, 10 unscored) | 120 min | 720 / 1,000 | 175 | 1.0, effective Nov 2026 | 12 months |
| [**CCAR-F**](ccar-f/) | Claude Certified Architect – Foundations | Architect | Foundations | 60, in 4 scenarios drawn from a bank of 6 | 120 min | 720 / 1,000 | 125 | 1.1, effective Nov 2026 | 12 months |
| [**CCAR-P**](ccar-p/) | Claude Certified Architect – Professional | Architect | Professional | 70 (60 scored, 10 unscored) | 120 min | 720 / 1,000 | 175 | 1.1, effective Dec 7, 2026 | 12 months |

What the five exams share:

- **Item format.** Scenario-based multiple-choice items. Each item states how many responses to select, so some items ask for two or three answers. The CCDV-P and CCAR-F guides name multiple-response items explicitly.
- **Scoring.** Criterion-referenced: you are measured against a fixed standard set by subject matter experts, not against other candidates. Scores are scaled from 100 to 1,000 and the cut score is 720.
- **Unscored items.** CCAO-F, CCDV-F, CCDV-P and CCAR-P each include 10 unscored items that are not identified and are mixed with scored items. Answer every item as if it counts.
- **Score report.** Pass or fail with your scaled score, plus your percent correct by domain. The domain percentages do not decide the result; only the total scaled score does.
- **Domains.** Six domains for CCAO-F, eight for CCDV-F and CCDV-P, five for CCAR-F, seven for CCAR-P. Each exam guide below lists every domain, weight and skill.
- **Time per item.** About 1 minute 43 seconds per item on the 70-item exams, and 2 minutes per item on CCAR-F.

## What changed on December 7, 2026

On December 7, 2026, three of the five exams switched to updated content, according to the Pearson VUE program page: **CCAO-F**, **CCDV-F** and **CCAR-P**. Each now follows exam guide version 1.1. The other two exams did not change on that date.

| Exam | Guide before | Guide from December 7, 2026 | What the guide says changed |
|---|---|---|---|
| CCAO-F | 1.0, July 2026 | 1.1 | Revised objectives, descriptions and sample items. The blueprint went from 7 domains to 6 and the exam from 60 items to 70 (60 scored, 10 unscored). |
| CCDV-F | 1.0, July 2026 | 1.1 | Revised objectives, descriptions and sample items. The 1.1 blueprint has 8 domains, with Claude Code as its own domain at 8%. |
| CCAR-P | 1.0, July 2026 | 1.1 | Revised objectives, descriptions and sample items. The 1.1 blueprint has 7 domains, Integration being the heaviest at 21%. |
| CCDV-P | 1.0, November 2026 | No change | Initial publication in November 2026. |
| CCAR-F | 1.1, November 2026 | No change | Version 1.1 (November 2026) updated registration, identification and support sections. |

The CCAO-F change is the largest one documented in detail. Seven version 1.0 domains became six:

| CCAO-F version 1.0 (July 2026) | Weight | CCAO-F version 1.1 (December 7, 2026) | Weight |
|---|---|---|---|
| 1. Prompting and Task Execution | 14% | 1. Task Definition and Prompting | 15% |
| 2. Output Evaluation and Validation | 21% | 2. Output Evaluation and Quality Control | 20% |
| 3. Product and Model Selection | 12% | 3. Capability, Model, and Context Selection | 15% |
| 4. Workflow Integration and Solution Design | 16% | 4. Workflow Design and Integration | 18% |
| 5. Configuration and Knowledge Management | 12% | 5. Configuration and Knowledge Management | 15% |
| 6. Governance, Risk, and Responsible Use | 15% | 6. Responsible Use, Data Protection, and Governance | 17% |
| 7. Troubleshooting and Optimization | 10% | (no separate domain) | |

If your notes, course or practice questions predate December 7, 2026, check them against the version 1.1 blueprint of CCAO-F, CCDV-F or CCAR-P before you book. Each exam guide in this repository follows the current version.

## How to register and exam rules

### Who can take a Claude certification exam?

According to the Pearson VUE program page, certification is open to organizations in the **Claude Partner Network**, and training on the Anthropic Partner Academy is available to members of the network. Developer and Architect certifications count toward Claude Partner Network eligibility. If your employer is not a partner, check the current rules on the [Partner Academy](https://anthropic-partners.skilljar.com/) and the [Claude Partner Network page](https://claude.com/partners) before you plan.

### How do you register?

1. Sign in to the [Anthropic Partner Academy](https://anthropic-partners.skilljar.com/) with your company credentials and open the certification page of your exam.
2. Download the exam guide and read the Certification Terms and Conditions and the Certification Exam Policy.
3. Select **Register**, confirm the exam and your exam profile, then select **Continue to Pearson**. You do not need a separate Pearson account.
4. At Pearson VUE, choose online proctoring (OnVUE) or a test center, pick a date and time, and pay. The price shown reflects any partner discount.
5. To schedule later, take the exam or see results and receipts, use **Go to my Pearson account** from the Partner Academy.

### OnVUE online or test center?

Both are proctored and use the same rules. The difference is mostly logistics:

| | OnVUE (online proctored) | Pearson VUE test center |
|---|---|---|
| Reschedule or cancel | Up to 1 hour before the appointment | Up to 48 hours before the appointment |
| Name change sync from your Partner Academy profile | Near real time | Once per day: update at least 24 hours before |
| Environment | Your own room: stay in webcam view, clear desk, no second monitor | Pearson's room and equipment |

Changes after the deadline forfeit the fee. Rescheduling keeps your price, including any discount. Canceling triggers an automatic refund of what you paid at Pearson checkout, which takes 7 to 10 business days. If you paid through the Partner Academy before 8 a.m. PT on November 12, 2026, Anthropic refunds you after you cancel, which can take a few extra days. A no-show, or arriving after the late-arrival window, forfeits the fee.

### Identification and accommodations

- Bring a valid, unexpired, government-issued photo ID. The name must match your registration exactly.
- You can correct your name yourself once in your Partner Academy exam profile; it locks when you confirm the profile. Later changes go through certifications-support@anthropic.com.
- Accommodations must be requested and approved by Pearson VUE **before** you schedule. Do not book until the approval arrives.

### Retakes, validity and renewal

- **Retake waits:** 14 days after a first failed attempt, 30 days after a second, 90 days after a third.
- **Attempt cap:** at most 4 attempts per exam in any rolling 12 months. Limits apply per exam, so failing one does not block another. Each attempt costs the full fee.
- **Validity:** 12 months from the date the credential is awarded, for all five exams.
- **Renewal:** free, on time. Review what changed and pass a non-proctored renewal assessment on the Partner Academy before the credential lapses. After a lapse, you retake the full exam at the full fee. If exam content changes significantly, Anthropic may require the full exam instead of the renewal assessment.

### Rules of conduct on exam day

- Stay in view of the proctor and webcam for the whole session when testing online.
- Keep your workspace clear of notes, books, phones, secondary monitors and other materials.
- Do not communicate with anyone, and do not capture, copy, photograph or reproduce any exam content.
- Prohibited items include phones, smart watches, smart glasses, headphones, study materials and recording devices. Any permitted item, such as proctor-provided scratch paper, is set by Pearson VUE.
- Before the exam starts you accept a confidentiality and non-disclosure agreement covering questions, answer options and scenarios. If you decline, the session ends with no refund.
- Cheating, accessing prohibited resources or disclosing exam content can lead to invalidation of the result, revocation of the credential and a ban from future exams.

Appeals go to Pearson VUE support within 14 days of being notified of a decision, or within 14 days of your exam date for a concern about your result. The standard-setting outcome and individual item content cannot be appealed.

## How to prepare for a Claude certification exam

Every official guide says the same thing in different words: there is no single required course, and hands-on work with Claude is the core of preparation. A method that works across all five exams:

1. **Read the official exam guide in full.** Rate yourself 0, 1 or 2 on every skill in the blueprint. The skill descriptions in each exam guide below are written so you can do this quickly.
2. **Take one timed practice exam cold.** Record your percent correct per domain. That baseline tells you where your weeks go.
3. **Build one real project that covers the blueprint.** For CCAO-F, a configured Project with instructions, knowledge, a Skill and a connector. For CCDV-F and CCAR-F, a tool-using agent with an MCP server, structured output, an eval and a deterministic guardrail, plus prompt caching for CCDV-F. For CCDV-P and CCAR-P, operate that agent: tracing, cost telemetry, an eval gate, layered guardrails and an incident drill.
4. **Spend time in proportion to domain weight and your gap.** A 20% domain where you scored 50% deserves more time than an 8% domain where you scored 80%. Each exam guide has a week-by-week plan.
5. **Learn how scenario items are built.** The official sample rationales repeat the same logic: find the constraint that binds, fix the cause and not the symptom, and prefer a deterministic control (a hook, an allowlist, an idempotency key, an approval gate) over a prompt instruction when the stakes are real.
6. **Finish with full timed practice exams.** Sit each one in 120 minutes, one per sitting, and review every explanation the same day, including the questions you got right.
7. **Check the logistics a week out.** ID name match, OnVUE system check or test center route, and the reschedule deadline.

## Practice exams

These are the **author's own Udemy courses** (Analyst Engineering). Each one has **6 full practice exams of 70 questions (420 questions)**, written from the current official exam guide in the same scenario style and domain weighting, with an explanation for every option. They are original questions, not real exam content. Links include the instructor referral code.

| Exam | Course | Language |
|---|---|---|
| CCAO-F | [CCAO-F Claude Certified Associate Foundations practice exams](https://www.udemy.com/course/ccao-f-claude-certified-associate-foundations-practice-test/?referralCode=3CCFEED3E63E52B01A8A) | English |
| CCAO-F | [Examens blancs CCAO-F Claude Certified Associate (français)](https://www.udemy.com/course/examens-blancs-ccao-f-claude-certified-associate-francais/?referralCode=66917FA36BBAED66C944) | French |
| CCDV-F | [CCDV-F Claude Certified Developer Foundations practice exams](https://www.udemy.com/course/ccdv-f-claude-certified-developer-foundations-practice-exams/?referralCode=133BDAA97D14FCA992C1) | English |
| CCDV-F | [Examens blancs CCDV-F Claude Certified Developer (français)](https://www.udemy.com/course/examens-blancs-ccdv-f-claude-certified-developer-francais/?referralCode=4B3FC119AA032CBE625F) | French |
| CCDV-P | [CCDV-P Claude Certified Developer Professional practice exams](https://www.udemy.com/course/ccdv-p-claude-certified-developer-professional-practice-test/?referralCode=373880985509A3784189) | English |
| CCAR-F | [CCAR-F study guide (formerly CCA-F), Gumroad](https://ahmedsqualli.gumroad.com/l/cca-f-claude-certified-architect-study-guide?utm_source=github&utm_medium=readme&utm_campaign=claude-certification-guide) | English |

<p>
  <a href="https://www.udemy.com/course/ccao-f-claude-certified-associate-foundations-practice-test/?referralCode=3CCFEED3E63E52B01A8A"><img src="assets/ccao-f-practice-exams.jpg" alt="CCAO-F practice exams on Udemy: 6 practice exams, 420 questions, every answer explained" width="32%"></a>
  <a href="https://www.udemy.com/course/ccdv-f-claude-certified-developer-foundations-practice-exams/?referralCode=133BDAA97D14FCA992C1"><img src="assets/ccdv-f-practice-exams.jpg" alt="CCDV-F practice exams on Udemy: 6 practice exams, 420 questions, every answer explained" width="32%"></a>
  <a href="https://www.udemy.com/course/ccdv-p-claude-certified-developer-professional-practice-test/?referralCode=373880985509A3784189"><img src="assets/ccdv-p-practice-exams.jpg" alt="CCDV-P practice exams on Udemy: 6 practice exams, 420 questions, every answer explained" width="32%"></a>
</p>

Want to try before buying? The CCAO-F, CCDV-F and CCDV-P guides in this repository each include **5 free sample questions** from these banks, with full explanations. Every official exam guide also includes a few sample questions of its own.

## Full exam guides

Each folder is a complete, standalone study guide: exam at a glance, every domain and skill explained in plain language, a study plan weighted by domain, common traps, sample questions and official sources.

| Exam guide in this repository | Domains | Sample questions | Long-form guide on analystengineering.com |
|---|---|---|---|
| [CCAO-F: Claude Certified Associate – Foundations](ccao-f/) | 6 | 5 | [CCAO-F exam guide](https://www.analystengineering.com/certifications/ccao-f?utm_source=github&utm_medium=readme&utm_campaign=claude-certification-guide) |
| [CCDV-F: Claude Certified Developer – Foundations](ccdv-f/) | 8 | 5 | [CCDV-F exam guide](https://www.analystengineering.com/certifications/ccdv-f?utm_source=github&utm_medium=readme&utm_campaign=claude-certification-guide) |
| [CCDV-P: Claude Certified Developer – Professional](ccdv-p/) | 8 | 5 | [CCDV-P exam guide](https://www.analystengineering.com/certifications/ccdv-p?utm_source=github&utm_medium=readme&utm_campaign=claude-certification-guide) |
| [CCAR-F: Claude Certified Architect – Foundations](ccar-f/) | 5 | Official scenarios summarized | [Certifications hub](https://www.analystengineering.com/certifications?utm_source=github&utm_medium=readme&utm_campaign=claude-certification-guide) |
| [CCAR-P: Claude Certified Architect – Professional](ccar-p/) | 7 | Not yet | [Certifications hub](https://www.analystengineering.com/certifications?utm_source=github&utm_medium=readme&utm_campaign=claude-certification-guide) |

The [Certifications hub](https://www.analystengineering.com/certifications?utm_source=github&utm_medium=readme&utm_campaign=claude-certification-guide) on analystengineering.com also covers which non-Claude certifications are worth it for analysts.

## FAQ: Claude certification questions

### What is the Claude Certification Program?

The Claude Certification Program is Anthropic's credential program for people who work with Claude. It has five proctored exams across three roles (Associate, Developer, Architect), delivered by Pearson VUE online or at test centers. Registration runs through the Anthropic Partner Academy, and each credential is valid for 12 months.

### How many Claude certifications are there?

There are five Claude certifications: Claude Certified Associate – Foundations (CCAO-F); Claude Certified Developer – Foundations (CCDV-F) and Professional (CCDV-P); and Claude Certified Architect – Foundations (CCAR-F) and Professional (CCAR-P).

### Which Claude certification should I take first?

Choose by role and start at Foundations. Take CCAO-F if you use claude.ai for business work without writing code. Take CCDV-F, then CCDV-P, if you build applications and agents on the Claude API. Take CCAR-F, then CCAR-P, if you design Claude solutions end to end.

### How much does a Claude certification exam cost?

The list fees in the official exam guides are USD 99 for CCAO-F, USD 125 for CCDV-F and CCAR-F, and USD 175 for CCDV-P and CCAR-P. The fee applies to every attempt, partner discounts are applied at Pearson VUE checkout, and on-time renewal is free.

### How many questions are on a Claude certification exam, and what is the passing score?

CCAO-F, CCDV-F, CCDV-P and CCAR-P have 70 items, of which 60 are scored and 10 are unscored. CCAR-F has 60 items presented in 4 scenarios drawn from a bank of 6. All five exams last 120 minutes and require a scaled score of 720 on a 100 to 1,000 scale.

### Do I need CCDV-F or CCAR-F before taking a Professional exam?

No. CCDV-P and CCAR-P list no prerequisite, and the credential is awarded on exam performance alone. Their official guides recommend the matching Foundations credential and state that its scope is assumed knowledge, so skipping it means learning that scope another way.

### Who is eligible to take the Claude certification exams?

According to the Pearson VUE program page, Claude certification is open to organizations in the Claude Partner Network. Candidates register by signing in to the Anthropic Partner Academy with company credentials. Developer and Architect certifications also count toward Claude Partner Network eligibility.

### Can I take a Claude certification exam online?

Yes. Every Claude exam can be taken online through Pearson VUE OnVUE or at a Pearson VUE test center. OnVUE appointments can be rescheduled or canceled up to 1 hour before the start, test center appointments up to 48 hours before.

### How long is a Claude certification valid, and how do I renew it?

Each Claude certification is valid for 12 months from the date it is awarded. Renewing before it lapses is free: you review what changed and pass a non-proctored renewal assessment on the Anthropic Partner Academy. After a lapse, you retake the full exam at the full fee.

### What is the retake policy for Claude certification exams?

After a failed attempt you wait 14 days before the second attempt, 30 days before the third and 90 days before the fourth. You can take the same exam at most 4 times in a rolling 12-month period, and each attempt costs the full fee. Limits are per exam.

### Is CCAR-F the same exam as CCA-F?

Yes. The Claude Certified Architect – Foundations exam was previously coded CCA-F and is now coded CCAR-F. Its current official guide is version 1.1, effective November 2026, with five domains led by Agentic Architecture and Orchestration at 27%.

### Where can I find practice questions, and are exam dumps safe?

Each official exam guide includes a few sample questions, and independent practice exams such as the courses listed above add full-length timed practice. Exam dumps are not safe: every candidate accepts a non-disclosure agreement, and disclosing or using exam content can lead to invalidation, revocation and a ban.

## About and disclaimer

This repository is written and maintained by [Analyst Engineering](https://www.analystengineering.com/?utm_source=github&utm_medium=readme&utm_campaign=claude-certification-guide), an independent publication for technical analysts who analyze, code, test and support.

- **Independent.** Not affiliated with, endorsed by, or sponsored by Anthropic or Pearson VUE. The Claude and Anthropic names are used here only to identify the exams.
- **No real exam questions.** Nothing here comes from a live exam. The sample questions are original items written for the author's practice exam courses. The official exam guides are summarized and paraphrased, never reproduced.
- **Sources.** Each exam guide lists the official sources it is built from. When the official guide and this repository disagree, the official guide wins. Corrections are welcome: see [CONTRIBUTING.md](CONTRIBUTING.md).
- **Affiliate disclosure.** Udemy links carry the author's instructor referral code, and the Gumroad link points to the author's own study guide.
- **License.** Text under [CC BY 4.0](LICENSE). Credit "Analyst Engineering, https://www.analystengineering.com".

**Last reviewed: 2026-12-10**
