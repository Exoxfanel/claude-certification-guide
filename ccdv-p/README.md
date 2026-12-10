# CCDV-P Exam Guide: Claude Certified Developer – Professional (2026)

**CCDV-P (Claude Certified Developer – Professional)** is the Anthropic certification for engineers who operate Claude applications, agents and workflows in production at scale. It tests multi-agent orchestration and durable execution, reliability and retrieval, observability, incident response, evaluation engineering, cost and latency at fleet scale, runtime guardrails and security, and running fleets of coding agents. The exam has **70 items (60 scored)**, lasts **120 minutes**, costs **USD 175**, requires a scaled score of **720 out of 1,000**, and follows **exam guide version 1.0, effective November 2026**, with **eight domains**.

[Back to the Claude Certification Guide](../README.md) · [CCAO-F](../ccao-f/) · [CCDV-F](../ccdv-f/) · [CCAR-F](../ccar-f/) · [CCAR-P](../ccar-p/)

## Contents

- [CCDV-P exam at a glance](#ccdv-p-exam-at-a-glance)
- [Who the CCDV-P exam is for](#who-the-ccdv-p-exam-is-for)
- [CCDV-P domains and weights](#ccdv-p-domains-and-weights)
- [What each CCDV-P domain tests](#what-each-ccdv-p-domain-tests)
- [How CCDV-P differs from CCDV-F](#how-ccdv-p-differs-from-ccdv-f)
- [6-week CCDV-P study plan](#6-week-ccdv-p-study-plan)
- [Common CCDV-P traps](#common-ccdv-p-traps)
- [CCDV-P sample questions](#ccdv-p-sample-questions)
- [CCDV-P practice exams](#ccdv-p-practice-exams)
- [Official sources](#official-sources)

## CCDV-P exam at a glance

| | |
|---|---|
| Official name | Claude Certified Developer – Professional |
| Exam code | CCDV-P |
| Role and level | Developer, Professional |
| Exam guide | Version 1.0, effective November 2026 (initial publication) |
| Items | 70: 60 scored and 10 unscored. Unscored items are not identified and do not affect your score. |
| Item format | Scenario-based multiple-choice and multiple-response items; each item states how many responses to select |
| Time limit | 120 minutes (about 1 minute 43 seconds per item) |
| Passing score | Scaled score of 720 on a 100 to 1,000 scale |
| Exam fee | USD 175 per attempt, before any partner discount |
| Prerequisites | None. CCDV-F is recommended, not required, and its scope is assumed knowledge. |
| Delivery | Proctored, online through Pearson VUE OnVUE or at a Pearson VUE test center |
| Registration | Anthropic Partner Academy, then Pearson VUE |
| Validity | 12 months from the award date; free renewal assessment if you renew on time |
| Score report | Pass or fail, scaled score, and percent correct by domain |

CCDV-P did not change on December 7, 2026: version 1.0 remains current.

## Who the CCDV-P exam is for

The official guide targets technical professionals who own Claude systems in production: senior and staff software engineers, platform and site reliability engineers extending their practice to LLM systems, and solutions engineers accountable for the reliability, quality, cost and safety of deployed Claude applications. Typical environments are healthcare, financial services, government and enterprise SaaS.

Professional candidates **operate**, not only build. They own uptime and quality service level objectives (SLOs), respond to incidents, control spend across applications and tenants, harden agents against adversarial input, and increasingly direct fleets of coding agents. The intended candidate works daily with the Messages API, the Agent SDK, Claude Managed Agents, Claude Code and MCP, knows how first-party API deployments differ from cloud-platform deployments, and **has built and deployed at least one tool-using agent in production**, not only a chatbot or summarizer.

## CCDV-P domains and weights

| # | Domain | Weight | About how many of the 60 scored items | Skills |
|---|---|---|---|---|
| 1 | Advanced Agent Architecture and Orchestration | 17% | 10 | 4 |
| 2 | Production Integration, Reliability, and Knowledge Grounding | 20% | 12 | 4 |
| 3 | Observability and Production Monitoring | 12% | 7 | 3 |
| 4 | Advanced Debugging and Incident Response | 10% | 6 | 2 |
| 5 | Evaluation Engineering and Quality Assurance | 12% | 7 | 3 |
| 6 | Cost and Latency Optimization at Scale | 8% | 5 | 2 |
| 7 | Runtime Guardrails and Production Security | 11% | 7 | 3 |
| 8 | Agent Fleet Operations for Software Delivery | 10% | 6 | 4 |

Item counts are estimates: the weight applied to the 60 scored items.

## What each CCDV-P domain tests

### Domain 1: Advanced Agent Architecture and Orchestration (17%)

- **Multi-Agent Orchestration.** Judging supervisor and worker hierarchies, parallel subagent dispatch, delegation and context-isolation boundaries, inter-agent communication, and human-in-the-loop approval flows, and diagnosing failures between agents.
- **Durable Execution and State Management.** Session persistence, checkpointing, resumability and memory design for long-running agents that must survive interruption, restart and a model version change.
- **Architecture Selection at Scale.** Using production cost, reliability and quality data to decide whether a running system should move between workflow and agentic patterns, and which harness, framework and shared pattern standards a team should adopt.
- **Context and Memory Architecture.** Context policies for agents near context limits or cost ceilings: compaction and context editing, persistent memory, cache-safe instruction changes mid-conversation, and tool-use techniques that keep large tool catalogs out of the context window.

### Domain 2: Production Integration, Reliability, and Knowledge Grounding (20%)

The heaviest domain.

- **Reliability Engineering for Claude Services.** Retry and backoff, circuit breakers, graceful degradation, and cross-model, cross-region and cross-platform fallbacks that tell rate limits, safety refusals and context-window stops apart, while respecting feature parity per platform.
- **Scale and Throughput Management.** Rate-limit strategy, queueing and backpressure, batch pipelines, multi-tenant quotas and isolation, capacity planning, and identifying whether rate limits, token throughput or batch economics is the binding constraint.
- **Production MCP and Change Management.** Remote MCP deployment and authentication, tool and schema versioning, model migration testing against breaking behavior changes, configuration parity across platforms, gateway and routing designs, prompt versioning, and progressive rollout with rollback.
- **Retrieval and Knowledge Grounding at Scale.** Agentic search versus RAG, chunking and embeddings, hybrid search and reranking, grounding practices such as citations, declared uncertainty and confidence signals, and diagnosing retrieval failures stage by stage.

### Domain 3: Observability and Production Monitoring (12%)

- **Telemetry and Instrumentation.** Distributed traces for agent loops and tool calls, token and cost metrics, cache diagnostics, grounding and reasoning traceability, structured log events, and content-capture settings under privacy constraints such as zero data retention.
- **Production Monitoring and Alerting.** Defining service level indicators (SLIs) and SLOs for LLM services, alerting and dashboards with token and cost telemetry, and detecting quality drift, behavioral regressions and anomalous usage, including drift after a model update.
- **Trace Analysis at Scale.** Sampling, aggregation and failure-cohort analysis over high-volume traces to find systemic issues no single trace reveals.

### Domain 4: Advanced Debugging and Incident Response (10%)

- **Complex Failure Diagnosis.** Isolating the origin of multi-turn, multi-agent and non-deterministic failures among model output, agent harness, tools and data, with model refusals and retrieval-grounding failures treated as failure classes of their own.
- **Incident Response and Learning Loops.** Triage, mitigation, rollback and communication during an outage or quality regression, then turning the incident into regression evals, monitoring coverage and postmortem findings.

### Domain 5: Evaluation Engineering and Quality Assurance (12%)

- **Evaluation System Design.** Golden sets, regression suites, behavioral checks, CI/CD evaluation gates, retrieval precision and groundedness metrics, release criteria for prompt, model and agent changes, and keeping suites valid against contamination, saturation and coverage gaps.
- **LLM-as-Judge Engineering.** Measuring a judge against human labels: calibration, rubric design, bias and position effects, inter-rater reliability, and judge drift across model versions.
- **Online Quality Measurement.** Live-traffic sampling, A/B tests, feedback loops, and metrics matched to the task type: extraction, generation, agentic or retrieval-grounded.

### Domain 6: Cost and Latency Optimization at Scale (8%)

- **Cost Architecture at Scale.** Cost modeling and forecasting, model routing and cascades across the Claude model family, caching strategy and cache diagnostics, batch versus realtime economics, and per-tenant budget enforcement.
- **Latency Engineering.** Telling time to first token from total latency, then applying streaming, parallel tool execution, cache checkpointing and effort-level tuning against a latency target.

### Domain 7: Runtime Guardrails and Production Security (11%)

- **Runtime Guardrail Systems.** Input and output filtering, PII redaction, hook-based policy enforcement, destructive-action prevention, sandboxing that allows tool and web access without exposing production, approval gates, refusal handling and safety fallbacks, deterministic enforcement for irreversible actions, and tuning false positives against false negatives.
- **Threat Defense and Adversarial Testing for Agentic Systems.** Prompt injection, tool and memory poisoning, data exfiltration paths, unsafe autonomy, and the high-risk combination of private data access, untrusted input and external communication. Mitigations draw on defense in depth, red-team design, secure MCP configuration, the OWASP Top 10 for LLM Applications, and the NIST AI Risk Management Framework with its Generative AI Profile.
- **Identity, Secrets, and Audit at Scale.** Agent identity, workload identity federation instead of static API keys, secrets management, least-privilege tool permissions, and audit logs of security-relevant agent actions.

### Domain 8: Agent Fleet Operations for Software Delivery (10%)

- **Parallel Agent Orchestration for Engineering Work.** Fanning large engineering tasks out to parallel agents on isolated worktrees, decomposing the task, merging and resolving conflicts, and diagnosing fleet-level failures from fleet telemetry.
- **Verification and AI Code Review Operations.** Verification when code generation outpaces review: introducing AI code review in shadow mode, calibrating it against human review before letting it gate merges, and designing human oversight.
- **Unattended and Event-Driven Agent Operations.** Agents that run toward goals, on schedules, or in response to events such as a CI/CD incident, with checkpointing, notification and escalation.
- **Organization-Wide Coding Agent Configuration.** Managed settings and policies, MCP allowlists, telemetry, gateway routing, and a quality and safety bar for sharing prompts, Skills and MCP servers across teams.

## How CCDV-P differs from CCDV-F

| | CCDV-F | CCDV-P |
|---|---|---|
| Core question | Can you build and ship it? | Can you run it in production at scale? |
| Guide version | 1.1, December 7, 2026 | 1.0, November 2026 |
| Fee | USD 125 | USD 175 |
| Item format | Multiple choice; each item states how many responses | Multiple choice and multiple response; each item states how many responses |
| Distinctive domains | Claude Code, Tools and MCP, Prompt and Context Engineering | Observability, Incident Response, Eval Engineering, Agent Fleet Operations |
| Typical candidate | 1 to 5 years of engineering, 6+ months with Claude | Senior, staff, platform or SRE, at least one tool-using agent in production |

Both have 70 items (60 scored), 120 minutes, a 720 pass mark and 12-month validity. The CCDV-P guide states that the CCDV-F scope is assumed knowledge, so review the [CCDV-F guide](../ccdv-f/) first if you skip that exam.

## 6-week CCDV-P study plan

The plan assumes six to ten hours a week and one tool-using agent you can run like a production service (a staging environment is enough). You operate that same agent all six weeks.

| Week | Focus | What to do |
|---|---|---|
| 1 | Baseline + Domain 2 (20%) | Take one full practice exam cold, timed, and record your score per domain. Give the agent a fallback policy that branches on rate limits, length stops and refusals separately. Add backpressure and a per-tenant quota. Add reranking to retrieval and measure each retrieval stage separately. |
| 2 | Domain 1 (17%) | Split the agent into a supervisor and workers. Add checkpointing so a killed run resumes, then restart it mid-task. Push a long session toward its context limit and compare compaction, context editing and persistent memory. |
| 3 | Domains 3 (12%) and 4 (10%) | Instrument traces for every model and tool call, plus token and cost metrics. Define two SLIs and SLOs and an alert on each. Run an incident drill: break one tool, mitigate without taking down the rest, write the postmortem and the regression eval it produces. |
| 4 | Domains 5 (12%) and 6 (8%) | Build a CI eval gate with a golden set. Calibrate an LLM judge against your labels and check it for position bias. Model monthly cost per tenant, add routing to a cheaper tier for easy requests, and measure time to first token versus total latency. |
| 5 | Domains 7 (11%) and 8 (10%) | Red-team the agent with an injected instruction in untrusted input. Add deterministic controls: allowlists, approval gates and least-privilege scopes. Replace a static key with workload identity federation if your platform supports it. Run two coding agents in parallel on isolated worktrees and review their output in shadow mode. |
| 6 | Exam readiness | Take the remaining full practice exams, timed at 120 minutes, one per sitting, and review every explanation the same day. Revisit the two weakest domains. Check your ID name and exam setup. |

## Common CCDV-P traps

These patterns come from the official sample rationales and the skill descriptions.

1. **One retry path for every failure is the bug.** Rate limits, length stops and refusals are different failure classes. Back off on rate limits, raise the output budget on length stops, and route refusals to a safety path. More retries only amplify cost.
2. **Rerouting all traffic or disabling the fallback trades one failure for another.** The fix is classifying the failure, not choosing a side.
3. **An uncalibrated judge cannot gate releases.** If a judge agrees with humans barely above chance and favors the first response, randomize order, re-measure agreement against human labels, and withhold gating until agreement is acceptable. A bigger judge model does not establish calibration; a lower threshold makes a bad gate more permissive.
4. **Private data + untrusted input + external communication is the danger zone.** In that combination, a prompt instruction is not an enforceable boundary. Close the path deterministically: recipient allowlists, approval gates for external sends, least-privilege data scopes.
5. **Logging detects; it does not prevent.** Audit logs matter, but they are never the answer to "which control closes the exploit".
6. **Lower effort does not remove a capability.** Reducing effort or switching models is not a security control.
7. **Time to first token is not total latency.** Measure both before choosing a fix: streaming, parallel tool execution, cache checkpointing and effort tuning act on different parts of the latency profile.
8. **Fallbacks must respect feature parity.** A cross-platform or cross-model fallback that relies on a feature the target does not support fails exactly when you need it.
9. **AI code review starts in shadow mode.** Calibrate it against human review before it can block merges.
10. **Mitigate narrowly during an incident.** Disable the broken capability and keep what works, then convert the incident into a regression eval and monitoring.

## CCDV-P sample questions

Five original practice questions from the author's CCDV-P practice exam bank, from five different domains, written against guide version 1.0. They are not real exam questions. Try each one before opening the answer.

### Sample 1: Domain 1, Advanced Agent Architecture and Orchestration (multiple response, hard)

*Skill: Durable Execution and State Management*

A team is hardening its multi-session coding agent harness after some sessions left the app broken and others marked features complete without testing them. Which TWO practices directly address these failures? (Select TWO.)

- **A.** Store the feature list in Markdown so that sessions can freely rewrite and reorganize the requirements.
- **B.** Let each session mark a feature complete as soon as its code compiles, to keep momentum high.
- **C.** Keep the feature list in JSON and allow sessions to change only each feature's pass status.
- **D.** Start each session by running a basic end-to-end test to catch broken state left by the last one.
- **E.** Avoid git commits until the whole project passes, so that broken intermediate states are never recorded.

<details>
<summary>Show answer</summary>

**Correct answer: C and D.** **C.** Keep the feature list in JSON and allow sessions to change only each feature's pass status. **D.** Start each session by running a basic end-to-end test to catch broken state left by the last one.

**Why:** The long-running harness pattern protects state integrity in two ways. The feature list is JSON and sessions may change only the pass status, since the model is less likely to inappropriately change JSON than Markdown. Each session also gets its bearings and runs a basic end-to-end test before new work, catching broken state left behind. Git commits and end-to-end verification before marking a feature complete complete the picture.

**Exam tip:** Durable agent state should be hard to corrupt and cheap to validate at the start of each session.

**Reference:** <https://www.anthropic.com/engineering/effective-harnesses-for-long-running-agents>

**Option by option:**

- **A:** Wrong. Letting sessions rewrite requirements is how scope quietly shrinks until the work looks finished. The model is more likely to overwrite Markdown than JSON.
- **B:** Wrong. Compilation is not verification. Marking features done without end-to-end testing is exactly the premature-completion failure the team is trying to fix.
- **C:** Correct. Anthropic chose JSON because the model is less likely to inappropriately change or overwrite it than Markdown, and limiting edits to the pass field protects the definition of done.
- **D:** Correct. Running a basic end-to-end test before new work catches a broken environment early, so the session repairs it first instead of building on top of it.
- **E:** Wrong. Descriptive commits let the agent revert bad changes and recover working states. Withholding them removes the recovery mechanism for broken sessions.

</details>

### Sample 2: Domain 2, Production Integration, Reliability, and Knowledge Grounding (multiple choice, medium)

*Skill: Retrieval and Knowledge Grounding at Scale*

A media company's hybrid retrieval returns 150 candidate chunks per query, and the team passes all of them to Claude. Costs are high, latency is poor, and answers sometimes rely on loosely related chunks. Which change best improves quality and cost together?

- **A.** Drop the lexical index and keep only embedding search, which will naturally return fewer and more relevant candidates.
- **B.** Keep all 150 chunks but enable prompt caching on them so that repeated questions cost less to answer.
- **C.** Ask Claude to ignore any chunk that seems unrelated to the question before writing its answer.
- **D.** Rerank the 150 candidates against the query and pass only the top 20 to Claude.

<details>
<summary>Show answer</summary>

**Correct answer: D.** **D.** Rerank the 150 candidates against the query and pass only the top 20 to Claude.

**Why:** Anthropic's contextual retrieval write-up describes retrieving the top 150 chunks, scoring them with a reranker, and passing the top 20 to the model. Reranking combined with contextual embeddings and contextual BM25 reduced top-20 retrieval failures by 67 percent. Passing fewer, better chunks lowers token cost and latency and removes weakly related evidence.

**Exam tip:** Wide first-stage retrieval plus a reranker and a smaller final k is the standard recall-then-precision pattern.

**Reference:** <https://www.anthropic.com/engineering/contextual-retrieval>

**Option by option:**

- **A:** Removing BM25 loses exact-match recall that hybrid search provides, and candidate count is controlled by k, not by the index type.
- **B:** Candidates differ per query, so caching them rarely hits, and it does nothing for answers that lean on loosely related chunks.
- **C:** This still pays for all 150 chunks and relies on in-prompt filtering rather than a ranking stage designed for relevance.
- **D:** Correct. Anthropic's contextual retrieval setup retrieves 150 candidates, reranks them, and passes the top 20, which improved retrieval and reduced context.

</details>

### Sample 3: Domain 4, Advanced Debugging and Incident Response (multiple choice, hard)

*Skill: Incident Response and Learning Loops*

A fintech support agent can read accounts and issue refunds through a tool. A bug in the refund tool started issuing each approved refund twice. Read-only help still works correctly, and 3,000 customers are in active chats. What is the best immediate mitigation?

- **A.** Disable the refund tool by config, send refunds to humans, and keep read-only help running.
- **B.** Shut down the entire agent until the refund tool has been fixed and fully retested.
- **C.** Add a system prompt instruction telling the agent to call the refund tool only once per request.
- **D.** Keep the tool enabled and reconcile duplicate refunds every night until the fix ships.

<details>
<summary>Show answer</summary>

**Correct answer: A.** **A.** Disable the refund tool by config, send refunds to humans, and keep read-only help running.

**Why:** Good mitigation is targeted: remove the faulty capability and preserve everything that still works. The evidence locates the bug in the refund tool, so disabling that tool, with a human path for refunds, stops financial harm immediately without taking down the whole assistant.

**Exam tip:** Design kill switches at the tool level before you need them. Prefer the narrowest mitigation that fully stops the harm.

**Reference:** <https://platform.claude.com/docs/en/agents-and-tools/tool-use/handle-tool-calls>

**Option by option:**

- **A:** Correct. This stops the harmful action at its source while preserving the working capability for thousands of active customers. It is targeted, reversible, and needs no new code.
- **B:** Incorrect. A full shutdown stops the harm but also cuts off thousands of customers from read-only help that works. A narrower mitigation achieves the same safety with less impact.
- **C:** Incorrect. The duplication happens inside the tool, not in the agent's call pattern. A prompt change cannot fix a bug in the tool implementation.
- **D:** Incorrect. Nightly reconciliation accepts ongoing financial loss and customer confusion. Detection and cleanup after the fact is not mitigation of an active incident.

</details>

### Sample 4: Domain 5, Evaluation Engineering and Quality Assurance (multiple choice, medium)

*Skill: Online Quality Measurement*

A SaaS analytics assistant shows a thumbs-down rate of 0.3%, and the product team reports quality as '99.7% satisfactory'. Only 2% of conversations receive any rating, and most ratings come from a small group of power users. How should the team use this feedback signal?

- **A.** Report it as the satisfaction rate, since the large volume of conversations makes it statistically reliable.
- **B.** Stop collecting it, because feedback this sparse is too biased to contain any useful information.
- **C.** Use it to find failure examples and trends, and measure quality with sampled, graded conversations instead.
- **D.** Require a rating before users can continue, so that every conversation produces feedback.

<details>
<summary>Show answer</summary>

**Correct answer: C.** **C.** Use it to find failure examples and trends, and measure quality with sampled, graded conversations instead.

**Why:** Anthropic's agent-eval guidance describes user feedback as surfacing problems teams did not anticipate, with real examples, but notes it is sparse and self-selected and skews toward severe issues. It should feed discovery and triage, while quality rates come from sampled conversations graded systematically.

**Exam tip:** Feedback finds problems; it does not measure quality rates. Pair it with systematic sampling.

**Reference:** <https://www.anthropic.com/engineering/demystifying-evals-for-ai-agents>

**Option by option:**

- **A:** Volume does not fix selection bias. Ratings come from 2% of conversations, mostly power users, so the figure does not represent overall quality.
- **B:** Sparse feedback still surfaces real failures, often ones the team never anticipated. The problem is treating it as a rate, not collecting it.
- **C:** Correct. Feedback is valuable for discovering problems with real examples. A representative quality number needs systematic sampling and grading.
- **D:** Forced ratings degrade the experience and produce low-effort, noisy answers. They do not yield reliable quality labels.

</details>

### Sample 5: Domain 7, Runtime Guardrails and Production Security (multiple response, medium)

*Skill: Identity, Secrets, and Audit at Scale*

A startup's CI pipeline on GitHub Actions called the Claude API with a Developer API key stored as a plaintext workflow variable. The key has just been found in a public fork of the repository. Which TWO actions best contain the incident and prevent it from recurring? (Select TWO.)

- **A.** Rewrite the repository history to remove the key, and keep using it because the fork will probably be taken down soon.
- **B.** Turn on organization IP allowlisting and keep the leaked key active, since requests from unknown addresses will be rejected.
- **C.** Delete the leaked key in the Claude Console immediately, accepting a short CI outage until a new credential is in place.
- **D.** Rely on the Compliance API activity feed to spot misuse later, and rotate the key at the next scheduled maintenance window.
- **E.** Move CI to Workload Identity Federation using the GitHub Actions OIDC token, so that the pipeline holds no static secret.

<details>
<summary>Show answer</summary>

**Correct answer: C and E.** **C.** Delete the leaked key in the Claude Console immediately, accepting a short CI outage until a new credential is in place. **E.** Move CI to Workload Identity Federation using the GitHub Actions OIDC token, so that the pipeline holds no static secret.

**Why:** Incident response for a leaked credential is containment first: delete the key, accept the outage, and restore service with a new credential. The structural fix is to stop storing a long-lived secret at all. Workload Identity Federation supports GitHub Actions OIDC tokens directly, and Anthropic's docs describe it as replacing keys that never expire with tokens that expire in minutes. The migration guide ends by deleting the old key from the API keys page.

**Exam tip:** Leaked secret questions have two parts: revoke now (containment) and remove the secret class (prevention). Monitoring and obscurity are never the first answer.

**Reference:** <https://platform.claude.com/docs/en/manage-claude/workload-identity-federation>

**Option by option:**

- **A:** Anyone may already have copied the key. Cleaning history hides the evidence without revoking the credential, so abuse can continue.
- **B:** IP allowlisting can make leaked credentials harder to use on covered endpoints, but it is optional hardening, not a reason to keep a known-compromised key alive.
- **C:** Correct. A published key must be considered compromised. Deleting it ends attacker use at once; a brief pipeline outage costs far less than continued abuse.
- **D:** Monitoring is useful but it detects misuse after it happens. Delaying revocation leaves a public credential usable until the next window.
- **E:** Correct. Federation exchanges short-lived identity tokens for Claude API tokens that expire in minutes, so there is no long-lived key to store, rotate, or leak again.

</details>

## CCDV-P practice exams

The author's own Udemy course: **6 full practice exams, 70 questions each (420 questions)**, written from exam guide version 1.0 with the same domain weighting, and an explanation for every option. The link includes the instructor referral code.

- English: [CCDV-P Claude Certified Developer Professional practice exams](https://www.udemy.com/course/ccdv-p-claude-certified-developer-professional-practice-test/?referralCode=373880985509A3784189)

<a href="https://www.udemy.com/course/ccdv-p-claude-certified-developer-professional-practice-test/?referralCode=373880985509A3784189"><img src="../assets/ccdv-p-practice-exams.jpg" alt="CCDV-P practice exams on Udemy: 6 practice exams, 420 questions, every answer explained" width="420"></a>

For a longer walkthrough with question-style analysis and FAQ, read the [CCDV-P exam guide on analystengineering.com](https://www.analystengineering.com/certifications/ccdv-p?utm_source=github&utm_medium=readme&utm_campaign=claude-certification-guide).

## Official sources

- CCDV-P exam page on the Anthropic Partner Academy (exam guide download and registration): <https://anthropic-partners.skilljar.com/claude-certified-developer-professional-certification>
- Claude Certification Program on Pearson VUE: <https://www.pearsonvue.com/us/en/anthropic.html>
- Anthropic Partner Academy: <https://anthropic-partners.skilljar.com/>
- Claude Partner Network: <https://claude.com/partners>

The official guide also recommends reviewing the CCDV-F exam guide, Anthropic's documentation for the Claude API, Agent SDK, Claude Managed Agents, Claude Code (hooks, Skills, plugins, headless operation) and MCP, and operating at least one tool-using agent in production with distributed tracing, cost telemetry, SLIs and SLOs, a release-gating eval suite, layered guardrails, and an incident-response and postmortem practice.

---

Independent study guide by [Analyst Engineering](https://www.analystengineering.com/?utm_source=github&utm_medium=readme&utm_campaign=claude-certification-guide). Not affiliated with Anthropic or Pearson VUE. No real exam questions. Based on the official CCDV-P exam guide version 1.0. Licensed [CC BY 4.0](../LICENSE).

**Last reviewed: 2026-12-10**
