# CCAO-F Exam Guide: Claude Certified Associate – Foundations (2026)

**CCAO-F (Claude Certified Associate – Foundations)** is the Anthropic certification for business professionals who use Claude as a core productivity tool in claude.ai. It tests whether you can turn a business goal into a well-specified request, judge Claude's output before using it, pick the right capability, model and context strategy, build repeatable workflows, and handle sensitive data responsibly. The exam has **70 items (60 scored)**, lasts **120 minutes**, costs **USD 99**, requires a scaled score of **720 out of 1,000**, and follows **exam guide version 1.1, effective December 7, 2026**. No code is required.

[Back to the Claude Certification Guide](../README.md) · [CCDV-F](../ccdv-f/) · [CCDV-P](../ccdv-p/) · [CCAR-F](../ccar-f/) · [CCAR-P](../ccar-p/)

## Contents

- [CCAO-F exam at a glance](#ccao-f-exam-at-a-glance)
- [Who the CCAO-F exam is for](#who-the-ccao-f-exam-is-for)
- [CCAO-F domains and weights](#ccao-f-domains-and-weights)
- [What each CCAO-F domain tests](#what-each-ccao-f-domain-tests)
- [What changed in CCAO-F version 1.1](#what-changed-in-ccao-f-version-11)
- [5-week CCAO-F study plan](#5-week-ccao-f-study-plan)
- [Common CCAO-F traps](#common-ccao-f-traps)
- [CCAO-F sample questions](#ccao-f-sample-questions)
- [CCAO-F practice exams](#ccao-f-practice-exams)
- [Official sources](#official-sources)

## CCAO-F exam at a glance

| | |
|---|---|
| Official name | Claude Certified Associate – Foundations |
| Exam code | CCAO-F |
| Role and level | Associate, Foundations |
| Exam guide | Version 1.1, effective December 7, 2026 (replaces version 1.0, July 2026) |
| Items | 70: 60 scored and 10 unscored. Unscored items are not identified and do not affect your score. |
| Item format | Scenario-based multiple choice; each item states how many responses to select |
| Time limit | 120 minutes (about 1 minute 43 seconds per item) |
| Passing score | Scaled score of 720 on a 100 to 1,000 scale |
| Exam fee | USD 99 per attempt, before any partner discount |
| Prerequisites | None. Regular, hands-on use of Claude in a professional setting is recommended, not required. |
| Delivery | Proctored, online through Pearson VUE OnVUE or at a Pearson VUE test center |
| Registration | Anthropic Partner Academy, then Pearson VUE |
| Validity | 12 months from the award date; free renewal assessment if you renew on time |
| Score report | Pass or fail, scaled score, and percent correct by domain |

The guide also states that items assess judgment in work scenarios and **do not require recall of published figures** such as pricing, context-window sizes or rate limits.

## Who the CCAO-F exam is for

The official guide targets professionals who use Claude daily and build Claude Projects as part of their job: business analysts, project managers and operations leads; marketing, communications, HR and education professionals; consultants and team leads who drive AI adoption in a department; and knowledge workers who rely on Claude for content, analysis, planning and process support.

The intended candidate works in **claude.ai** on web, desktop or mobile and is comfortable with chat, **Projects**, **Artifacts**, the model selector, **research**, **code-executed analysis**, file and image uploads, pre-built and approved custom **Skills**, **connectors** such as Google Drive, Gmail and calendar, and **memory controls including incognito chats**. The guide expects the four **AI Fluency** competencies, **Delegation, Description, Discernment and Diligence**, to run through every domain.

## CCAO-F domains and weights

| # | Domain | Weight | About how many of the 60 scored items | Skills |
|---|---|---|---|---|
| 1 | Task Definition and Prompting | 15% | 9 | 3 |
| 2 | Output Evaluation and Quality Control | 20% | 12 | 4 |
| 3 | Capability, Model, and Context Selection | 15% | 9 | 3 |
| 4 | Workflow Design and Integration | 18% | 11 | 4 |
| 5 | Configuration and Knowledge Management | 15% | 9 | 4 |
| 6 | Responsible Use, Data Protection, and Governance | 17% | 10 | 3 |

Item counts are estimates: the weight applied to the 60 scored items. The guide gives weights as approximate proportions, not fixed counts.

## What each CCAO-F domain tests

### Domain 1: Task Definition and Prompting (15%)

- **Prompt Construction.** Writing a request that gets a usable first answer: the role, the context, the task, the output format, the audience and constraints, and the context Claude does not have unless you give it.
- **Task Decomposition and Sequencing.** Splitting a deliverable that is too big or too varied for one request into staged prompts, follow-ups or a Project workflow, with checkpoints to validate each step before the next one builds on it. Prompting strategy also differs by task type.
- **Prompt Diagnosis and Iteration.** Reading a weak output and tracing it back to the specification gap behind it: missing context, an ambiguous instruction, an absent constraint, or the wrong strategy for the task. Then deciding whether to iterate, restart or change approach.

### Domain 2: Output Evaluation and Quality Control (20%)

The heaviest domain. It is about what you do between Claude's answer and your use of it.

- **Output Evaluation and Fitness for Purpose.** Checking an output against its requirements, its sources or professional standards (accuracy, completeness, relevance) and classifying it as ready to use, needing revision, or needing human correction.
- **Hallucination Detection and Verification.** Spotting unsupported content such as fabricated citations, confident invented specifics, inconsistencies and bias, and verifying through source checks, citation review and independent confirmation before use.
- **Review Depth and Escalation.** Matching review effort to risk: what an error would cost, internal draft versus external deliverable, and what must be independently verified, corrected or escalated to a human.
- **Output Adaptation and Format Selection.** Editing and reformatting raw output for its audience and channel: inline answer, artifact, structured data, code-executed results when a number must be exact, or a document produced by a Skill.

### Domain 3: Capability, Model, and Context Selection (15%)

- **Capability Selection.** Matching a task to the right mix of chat, Projects, Artifacts, research, code-executed analysis, Skills, connectors and memory.
- **Model and Effort Selection.** Choosing a model tier and effort level for the quality, speed and cost a task needs, including recognizing when the faster, cheaper option is the right one, and defending that choice.
- **Context and Memory Management.** Handling long or multi-session work: when to restart, summarize, move work into a Project or rely on memory, and keeping memory clean through review, edits, deletions and incognito chats.

### Domain 4: Workflow Design and Integration (18%)

- **End-to-End Deliverable Workflows.** Using Claude across the full life of a research, analysis or planning deliverable: requirements, research with cited sources, data analysis through code execution, and synthesis into an actionable plan.
- **Delegation and Workflow Redesign.** Assigning each step of a business workflow as AI-executed, human-retained or human-reviewed, based on reversibility, stakes, the need for human judgment or empathy, and accountability, and recognizing over-delegation.
- **Repeatable Workflow Design.** Turning a recurring manual or ad hoc task into a consistent workflow with Projects, Skills, connectors and code-executed steps, so it runs the same across runs and people, including after you hand it to a colleague.
- **Capability Communication.** Explaining to people with little AI experience what Claude can and cannot reliably do for their use case, what human oversight stays in place, and what outcome to expect, without overselling or underselling.

### Domain 5: Configuration and Knowledge Management (15%)

- **Project Configuration.** Setting up a Project for a recurring use case and deciding, requirement by requirement, whether it belongs in instructions, a knowledge source or a Skill, while keeping unrelated work streams apart.
- **Connector and Knowledge Management.** Connecting the sources a workflow needs, such as Google Drive and Gmail, weighing upload versus connector, curating uploads, and keeping connected knowledge current and free of noise.
- **Persistent-Instruction Design.** Writing Project instructions and other persistent instructions that keep repeated outputs consistent, and deciding what stays in the per-request prompt instead.
- **Configuration Lifecycle and Degradation.** When an established setup starts producing worse output, finding which layer changed (instructions, knowledge freshness, Skill version or accumulated memory) and restoring it.

### Domain 6: Responsible Use, Data Protection, and Governance (17%)

- **Use-Case Appropriateness.** Classifying a proposed use as appropriate, appropriate with safeguards, or inappropriate, with a written reason, considering task suitability, delegation limits, trust in third-party Skills and connectors, and the Anthropic Usage Policy.
- **Data Protection in Practice.** Handling sensitive, confidential or regulated information in line with policy: classification, redaction and anonymization, judgment about what to upload for code-executed analysis, and memory and incognito controls.
- **Policy, Ethics, and Diligence.** Comparing how a team actually uses Claude with its AI policy to find compliance gaps, ethical risks such as bias or lack of transparency, and Diligence lapses, then telling a policy gap from a training gap and picking the fix that closes it.

## What changed in CCAO-F version 1.1

Version 1.1 took effect on **December 7, 2026** and replaced version 1.0 (July 2026). The guide summarizes the change as revised objectives, descriptions and sample items. In practice:

- **60 items became 70** (60 scored, 10 unscored).
- **Seven domains became six.** The version 1.0 domain Troubleshooting and Optimization (10%) no longer exists as a separate domain; diagnosis now sits inside other domains, for example Prompt Diagnosis and Iteration (Domain 1) and Configuration Lifecycle and Degradation (Domain 5).
- **Domains were renamed and reweighted:** Prompting and Task Execution (14%) became Task Definition and Prompting (15%); Output Evaluation and Validation (21%) became Output Evaluation and Quality Control (20%); Product and Model Selection (12%) became Capability, Model, and Context Selection (15%); Workflow Integration and Solution Design (16%) became Workflow Design and Integration (18%); Configuration and Knowledge Management went from 12% to 15%; Governance, Risk, and Responsible Use (15%) became Responsible Use, Data Protection, and Governance (17%).
- **The version 1.1 skills name specific claude.ai features**: Skills, connectors, code-executed analysis, memory and incognito chats, effort levels, and de-identifying data before upload.

If your notes or practice questions predate December 7, 2026, map them to the six domains above.

## 5-week CCAO-F study plan

The plan assumes five to eight hours a week and a claude.ai account where you can use Projects, Skills and at least one connector. Weeks follow the domain weights: Output Evaluation (20%) gets its own week.

| Week | Focus | What to do |
|---|---|---|
| 1 | Baseline + Domain 1 (15%) | Take one full practice exam cold, timed, and record your score per domain. Rewrite three prompts you used at work with role, context, task, format and constraints. Take one large deliverable and split it into staged prompts with a checkpoint after each stage. |
| 2 | Domain 2 (20%) | Ask Claude for a research summary with citations, then check every citation and figure against the source. Classify five real outputs as ready to use, needs revision, or needs human correction, and write one line explaining each verdict. Reformat one output for two audiences. |
| 3 | Domains 3 (15%) and 5 (15%) | Configure one Project for a recurring task: instructions, knowledge files and a Skill. Connect one workplace source such as Google Drive. Review, edit and delete memories, and run one chat in incognito. Try the same task on two model tiers and two effort levels and note the difference. |
| 4 | Domains 4 (18%) and 6 (17%) | Map one team workflow step by step and label each step AI-executed, human-retained or human-reviewed, with the reason. De-identify a sample dataset before using code-executed analysis on it. Read the Anthropic Usage Policy and classify three proposed use cases. |
| 5 | Exam readiness | Take the remaining full practice exams, timed at 120 minutes, one per sitting. Review every explanation the same day. Revisit the two weakest domains. Check your ID name and OnVUE setup or test center route. |

## Common CCAO-F traps

These patterns come from the official sample rationales and the skill descriptions. Wrong options on scenario items often look like reasonable shortcuts.

1. **Asking Claude to confirm its own output is not verification.** Independent confirmation means the source document or another authoritative source, not the model rereading itself.
2. **A citation is not proof.** Named sources and precise percentages are exactly where invented detail tends to appear. Check them, especially in external deliverables.
3. **Do not overcorrect.** Deleting every number "so nothing can be wrong" throws away value. The right move separates what is supported from what is not.
4. **An unchanged layer cannot explain a change.** When a Project degrades and the instructions and Skill have not changed, look at stale knowledge files or accumulated memory first.
5. **A bigger model does not fix stale knowledge.** Model tier and effort change reasoning quality, not whether the Project is grounded in current, correctly scoped sources.
6. **Incognito controls retention, not disclosure.** An incognito chat keeps the conversation out of history and memory, but whatever you upload is still shared.
7. **Protect data before upload.** De-identify first. Asking Claude to anonymize after upload has already disclosed the data, and restricting who sees a Project does not change what was uploaded.
8. **Exact numbers need code-executed analysis.** When a computation must be exact, the guide points to code-executed results rather than an inline estimate.
9. **The cheaper model is sometimes the right answer.** The guide explicitly tests recognizing when a faster, lower-cost model fits the task.
10. **Over-delegation is a governance failure.** If nobody can say who checked an external output, or nobody can explain how a recommendation was reached, too much was delegated.

## CCAO-F sample questions

Five original practice questions from the author's CCAO-F practice exam bank, from five different domains, written against guide version 1.1. They are not real exam questions. Try each one before opening the answer.

### Sample 1: Domain 1, Task Definition and Prompting (multiple choice, medium)

*Skill: Task Decomposition and Sequencing*

A project manager at a consulting firm is coaching her team on when to break work with Claude into staged prompts with checkpoints between steps, rather than sending a single request. Which of these tasks most clearly benefits from a staged approach?

- **A.** A due diligence report for investors that combines financial data, interviews and a risk register.
- **B.** A two-sentence reply to a supplier confirming that next Tuesday's delivery window is accepted.
- **C.** A list of ten possible names for an internal newsletter, to be shared with the team for a vote.
- **D.** A quick rewrite of a meeting invitation so the agenda is clearer and the tone is more friendly.

<details>
<summary>Show answer</summary>

**Correct answer: A.** **A.** A due diligence report for investors that combines financial data, interviews and a risk register.

**Why:** Decomposition pays off when a deliverable is too large or multifaceted for one request, when later parts depend on earlier ones, and when errors are costly. The AI Fluency course lists breaking complex tasks into steps as a core technique, and Anthropic's guidance says chaining is useful when you need to inspect intermediate outputs. The other tasks are short, single-step and low stakes.

**Exam tip:** Stage the work when there are dependent parts worth checking; keep simple, single-step tasks in one well-specified prompt.

**Reference:** <https://academy.claude.com/courses/ai-fluency-framework-foundations/effective-prompting-techniques>

**Option by option:**

- **A:** Correct. This deliverable is large and multifaceted, mixes distinct sources, and has high stakes. Staging it lets the team verify the financial analysis and interview findings before the risk register and conclusions build on them.
- **B:** This is a short, single-purpose message that one clear prompt can handle. Splitting it into stages adds overhead with no intermediate output worth checking.
- **C:** Brainstorming a short list is a single, low-stakes step. The team's vote is the evaluation, so staged prompts and checkpoints would slow the task without improving it.
- **D:** A light edit of a short text fits in one prompt with clear instructions. There are no dependent steps whose intermediate results need validation before moving on.

</details>

### Sample 2: Domain 2, Output Evaluation and Quality Control (multiple response, medium)

*Skill: Hallucination Detection and Verification*

A strategy consultant uploads 14 interview notes and three market reports and asks Claude for a 20-page synthesis. She will have limited time to verify it before a partner review. Which TWO additions to her prompt will best help her check the synthesis quickly and decide where to focus? (Select TWO.)

- **A.** Ask Claude to write in a confident, polished style suited to a partner audience.
- **B.** Ask Claude to cite the specific document and passage behind each key claim.
- **C.** Ask Claude to indicate its confidence for each key finding in the synthesis.
- **D.** Ask Claude to guarantee that the synthesis contains no factual errors at all.
- **E.** Ask Claude to make the synthesis longer so every point is fully explained.

<details>
<summary>Show answer</summary>

**Correct answer: B and C.** **B.** Ask Claude to cite the specific document and passage behind each key claim. **C.** Ask Claude to indicate its confidence for each key finding in the synthesis.

**Why:** Anthropic's Claude 101 guidance suggests asking Claude to cite sources or indicate its confidence when accuracy matters. Citations tied to specific passages let the consultant check a claim in seconds, and confidence indicators help her triage which findings to check first. Neither replaces her own verification of the key claims; they make that verification faster and better targeted.

**Exam tip:** Build verification into the prompt. Citations make checking fast; confidence indicators guide where to check first. Neither counts as verification on its own.

**Reference:** <https://academy.claude.com/courses/claude-101/getting-better-results>, <https://platform.claude.com/docs/en/test-and-evaluate/strengthen-guardrails/reduce-hallucinations>

**Option by option:**

- **A:** A confident style makes unsupported claims harder to spot, not easier. Presentation choices do nothing to ground the content in the uploads.
- **B:** Correct. Claim-level citations to the uploaded notes and reports make the synthesis auditable, so the consultant can check key claims quickly against the right passage.
- **C:** Correct. Confidence indicators do not verify anything, but with limited time they help the consultant decide which findings to check first. Low-confidence findings get her attention before the partner review.
- **D:** Claude cannot guarantee accuracy, and a promise in the output is not a check. The consultant would still need to verify every claim.
- **E:** More text means more claims to verify in the same limited time. Length does not improve grounding and makes review harder.

</details>

### Sample 3: Domain 4, Workflow Design and Integration (multiple response, medium)

*Skill: Delegation and Workflow Redesign*

A consulting firm's quality lead is auditing how teams use Claude. Which TWO observations are the clearest signs of over-delegation? (Select TWO.)

- **A.** Teams use Claude to produce first drafts of internal documents that the authors then edit and finalize.
- **B.** No one on the engagement can say who checked the figures in a client report before it was delivered.
- **C.** Claude often asks clarifying questions about scope before starting a larger analysis for a team.
- **D.** Teams have built a Project for each client so that instructions and knowledge stay separate per engagement.
- **E.** Consultants cannot explain how the recommendations in a deliverable were reached when the client asks.

<details>
<summary>Show answer</summary>

**Correct answer: B and E.** **B.** No one on the engagement can say who checked the figures in a client report before it was delivered. **E.** Consultants cannot explain how the recommendations in a deliverable were reached when the client asks.

**Why:** Over-delegation shows up as missing ownership and missing understanding. If nobody verified client figures, accountability for an external output was effectively given to the AI. If consultants cannot explain their own recommendations, the judgment itself was delegated. Deployment Diligence asks people to verify and vouch for what they share, which neither situation allows.

**Exam tip:** Over-delegation signals: no named verifier, and no one who can explain the reasoning. Drafting with review is not over-delegation.

**Reference:** <https://academy.claude.com/courses/ai-fluency-framework-foundations/a-closer-look-at-diligence>, <https://academy.claude.com/courses/ai-fluency-framework-foundations/a-closer-look-at-delegation>

**Option by option:**

- **A:** Drafting internal documents that authors edit and own is a healthy human-reviewed pattern, not over-delegation.
- **B:** When no one can name who verified client-facing figures, accountability has been handed to the AI. That is a core over-delegation signal: an external output went out without an owner checking it.
- **C:** Clarifying questions show good collaboration on scope. They are a sign the work is being specified carefully, not over-delegated.
- **D:** Scoping Projects per client is good configuration practice that keeps work streams isolated. It says nothing about over-delegation.
- **E:** If consultants cannot explain how recommendations were reached, they have delegated the judgment, not just the drafting. They cannot vouch for work they do not understand, which is a Diligence and accountability failure.

</details>

### Sample 4: Domain 5, Configuration and Knowledge Management (multiple choice, medium)

*Skill: Configuration Lifecycle and Degradation*

A school district's HR team uploaded the staff handbook PDF to a project 14 months ago. Since then HR has kept the handbook as a Google Doc and revised the leave policy twice. Staff now get answers quoting the old leave entitlements. Instructions, Skills and memory settings are unchanged. What is the most likely cause?

- **A.** The uploaded handbook is a static copy that predates both revisions.
- **B.** Project memory kept older leave rules discussed in earlier chats.
- **C.** The instructions conflict with the newer leave policy wording.
- **D.** The model's knowledge cutoff predates the revised leave policy.

<details>
<summary>Show answer</summary>

**Correct answer: A.** **A.** The uploaded handbook is a static copy that predates both revisions.

**Why:** The answers match the content of a file uploaded 14 months ago, and the policy has changed twice since. Outdated documents lead to outdated responses: an uploaded file is a snapshot. Replacing it with a current export of the handbook, and replacing that file again whenever HR revises the policy, restores accurate answers.

**Exam tip:** Ask where the wrong content could come from. If it matches an old uploaded file, the fix is in the knowledge layer.

**Reference:** <https://academy.claude.com/courses/claude-101/introduction-to-projects>, <https://support.claude.com/en/articles/8241126-upload-files-to-claude>

**Option by option:**

- **A:** Correct. An uploaded file is a copy and does not change when the source document is edited. The project still answers from the 14-month-old PDF.
- **B:** Memory settings are unchanged, and the old entitlements match the uploaded PDF exactly. The knowledge file is the simpler and better-supported explanation.
- **C:** The instructions are unchanged, and nothing in them refers to leave entitlements. An unchanged layer cannot explain the answers drifting out of date.
- **D:** A district's internal leave policy is not general world knowledge. The project answers from its knowledge files, so the cutoff is not what supplies these entitlements.

</details>

### Sample 5: Domain 6, Responsible Use, Data Protection, and Governance (multiple choice, medium)

*Skill: Data Protection in Practice*

A communications officer at a city council wants Claude to suggest clearer labels for a public service dashboard. She takes a full-screen screenshot to upload. The screenshot also shows an open side panel from the case system listing residents' names, addresses, and complaint details. What should she do before uploading it?

- **A.** Upload it, since Claude extracts text from documents but does not read images.
- **B.** Upload it and ask Claude to look only at the dashboard part of the image.
- **C.** Crop or retake the screenshot so it shows the dashboard and none of the panel.
- **D.** Blur the residents' names in the panel, then upload the full screenshot.

<details>
<summary>Show answer</summary>

**Correct answer: C.** **C.** Crop or retake the screenshot so it shows the dashboard and none of the panel.

**Why:** Images carry data just like files do. A screenshot that captures a case-system panel discloses residents' personal information. The fix is to remove that content before upload; the labeling task only needs the dashboard itself.

**Exam tip:** Treat screenshots like documents: check every visible area, including side panels, notifications, and browser tabs, before uploading.

**Reference:** <https://support.claude.com/en/articles/8241126-upload-files-to-claude>

**Option by option:**

- **A:** Wrong. Claude accepts image uploads such as PNG and JPEG and works with what they show, so the residents' details in the side panel would be shared with it.
- **B:** Wrong. The residents' personal data would already be disclosed by the upload. Directing Claude's attention does not remove it.
- **C:** Correct. The task needs only the dashboard. Cropping or retaking the image keeps residents' personal data out of Claude entirely.
- **D:** Wrong. Addresses and complaint details would still be visible, and the labeling task needs none of the panel. Partial blurring still discloses personal data the task does not use.

</details>

## CCAO-F practice exams

The author's own Udemy courses: **6 full practice exams, 70 questions each (420 questions)**, written from exam guide version 1.1 with the same domain weighting, and an explanation for every option. Links include the instructor referral code.

- English: [CCAO-F Claude Certified Associate Foundations practice exams](https://www.udemy.com/course/ccao-f-claude-certified-associate-foundations-practice-test/?referralCode=3CCFEED3E63E52B01A8A)
- French: [Examens blancs CCAO-F Claude Certified Associate (français)](https://www.udemy.com/course/examens-blancs-ccao-f-claude-certified-associate-francais/?referralCode=66917FA36BBAED66C944)

<a href="https://www.udemy.com/course/ccao-f-claude-certified-associate-foundations-practice-test/?referralCode=3CCFEED3E63E52B01A8A"><img src="../assets/ccao-f-practice-exams.jpg" alt="CCAO-F practice exams on Udemy: 6 practice exams, 420 questions, every answer explained" width="420"></a>

For a longer walkthrough with question-style analysis and FAQ, read the [CCAO-F exam guide on analystengineering.com](https://www.analystengineering.com/certifications/ccao-f?utm_source=github&utm_medium=readme&utm_campaign=claude-certification-guide).

## Official sources

- CCAO-F exam page on the Anthropic Partner Academy (exam guide download and registration): <https://anthropic-partners.skilljar.com/claude-certified-associate-foundations-certification>
- Claude Certification Program on Pearson VUE: <https://www.pearsonvue.com/us/en/anthropic.html>
- Anthropic Partner Academy: <https://anthropic-partners.skilljar.com/>
- Claude Partner Network: <https://claude.com/partners>

The official guide also recommends reviewing Anthropic's AI Fluency Framework and the claude.ai help center documentation for prompting, Projects, Artifacts, Skills, research, code-executed analysis, connectors, memory and incognito chats, and the Anthropic Usage Policy.

---

Independent study guide by [Analyst Engineering](https://www.analystengineering.com/?utm_source=github&utm_medium=readme&utm_campaign=claude-certification-guide). Not affiliated with Anthropic or Pearson VUE. No real exam questions. Based on the official CCAO-F exam guide version 1.1. Licensed [CC BY 4.0](../LICENSE).

**Last reviewed: 2026-12-10**
