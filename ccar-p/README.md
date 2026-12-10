# CCAR-P Exam Guide: Claude Certified Architect – Professional (2026)

**CCAR-P (Claude Certified Architect – Professional)** is the Anthropic certification for experienced architects who own the full lifecycle of a Claude solution: design, model and deployment-surface selection, prompt and context engineering, enterprise integration, evaluation, governance, and communication with stakeholders. The exam has **70 items (60 scored)**, lasts **120 minutes**, costs **USD 175**, requires a scaled score of **720 out of 1,000**, and follows **exam guide version 1.1, effective December 7, 2026**, with **seven domains**. Integration is the heaviest domain at 21%.

[Back to the Claude Certification Guide](../README.md) · [CCAO-F](../ccao-f/) · [CCDV-F](../ccdv-f/) · [CCDV-P](../ccdv-p/) · [CCAR-F](../ccar-f/)

## Contents

- [CCAR-P exam at a glance](#ccar-p-exam-at-a-glance)
- [Who the CCAR-P exam is for](#who-the-ccar-p-exam-is-for)
- [CCAR-P domains and weights](#ccar-p-domains-and-weights)
- [What each CCAR-P domain tests](#what-each-ccar-p-domain-tests)
- [What changed in CCAR-P version 1.1](#what-changed-in-ccar-p-version-11)
- [How CCAR-P differs from CCAR-F and CCDV-P](#how-ccar-p-differs-from-ccar-f-and-ccdv-p)
- [6-week CCAR-P study plan](#6-week-ccar-p-study-plan)
- [Common CCAR-P traps](#common-ccar-p-traps)
- [CCAR-P preparation resources](#ccar-p-preparation-resources)
- [Official sources](#official-sources)

## CCAR-P exam at a glance

| | |
|---|---|
| Official name | Claude Certified Architect – Professional |
| Exam code | CCAR-P |
| Role and level | Architect, Professional |
| Exam guide | Version 1.1, effective December 7, 2026 (replaces version 1.0, July 2026) |
| Items | 70: 60 scored and 10 unscored. Unscored items are not identified and do not affect your score. |
| Item format | Scenario-based multiple choice; each item states how many responses to select |
| Time limit | 120 minutes (about 1 minute 43 seconds per item) |
| Passing score | Scaled score of 720 on a 100 to 1,000 scale |
| Exam fee | USD 175 per attempt, before any partner discount |
| Prerequisites | None. CCAR-F is recommended, not required, and its scope is assumed knowledge. |
| Delivery | Proctored, online through Pearson VUE OnVUE or at a Pearson VUE test center |
| Registration | Anthropic Partner Academy, then Pearson VUE |
| Validity | 12 months from the award date; free renewal assessment if you renew on time |
| Score report | Pass or fail, scaled score, and percent correct by domain |

## Who the CCAR-P exam is for

The official guide targets mid to senior technical professionals who design, build and deliver production AI solutions with Claude: solution architects, AI/ML engineers, technical leads and senior software engineers working where business requirements meet implementation. The typical candidate has **three or more years in systems architecture or platform engineering**, **at least six months of hands-on work with Claude in production**, and solid software engineering foundations such as modular design, separation of concerns and scalability.

They lead architecture decisions, advise clients or internal teams, discuss attack surfaces and risk with security, legal and executive stakeholders, debug complex systems from logs, review code and architecture diagrams, and guide teams through production deployment, in industries such as financial services, healthcare, retail, technology, education and government. They work daily with the **Claude Developer Platform**, **Agent Skills**, **Claude Code and the Claude Agent SDK**, **MCP** and **Claude Managed Agents**, and know how the **Anthropic API** differs from **Amazon Bedrock**, **Google Vertex AI** and **Microsoft Foundry**.

## CCAR-P domains and weights

| # | Domain | Weight | About how many of the 60 scored items | Skills |
|---|---|---|---|---|
| 1 | Solution Design and Architecture | 18% | 11 | 6 |
| 2 | Claude Models, Prompting, and Context Engineering | 13% | 8 | 6 |
| 3 | Integration | 21% | 13 | 8 |
| 4 | Evaluation, Testing, and Optimization | 17% | 10 | 7 |
| 5 | Governance, Safety, and Risk Management | 16% | 10 | 6 |
| 6 | Stakeholder Communication and Lifecycle Management | 7% | 4 | 3 |
| 7 | Developer Productivity and Operational Enablement | 8% | 5 | 3 |

Item counts are rounded estimates (the weight applied to the 60 scored items), so they add up to about 60. CCAR-P has 39 skills, the most of any Claude exam.

## What each CCAR-P domain tests

### Domain 1: Solution Design and Architecture (18%)

- **Task Delegation Between Claude and Humans.** Deciding which parts of a business process Claude does, humans keep, or both share, and justifying each by reversibility, stakes and accountability.
- **End-to-End Architecture Evaluation.** Checking whether an architecture (input, processing, output, feedback) meets scalability, maintainability and access-control requirements, and naming the component that fails first under a given load or trust condition.
- **Architectural Pattern Selection.** Choosing among workflow, agentic, augmented-LLM and Skills-based patterns under reuse, governance and risk constraints, and justifying the delegation boundary the pattern sets.
- **Orchestrator and Subagent Decomposition.** Judging an orchestrator and subagent split against observability and error-recovery needs, and spotting where task boundaries, control flow or result synthesis will break.
- **Value-Based Architectural Decisions.** Picking the option with the best measurable business outcome under a cost or SLA ceiling, weighing proposals against value pillars such as efficiency, transformation, productivity, solution cost and performance SLAs.
- **Deployment Surface and Agent Runtime Selection.** Choosing a surface (Anthropic API, Amazon Bedrock, Google Vertex AI, Microsoft Foundry) and a runtime (a Messages API loop, a self-hosted Agent SDK or headless Claude Code, or Claude Managed Agents) under residency, compliance, model-availability and ownership constraints, and stating the trade-offs in latency, feature availability, hosting, session state, sandboxing and data custody.

### Domain 2: Claude Models, Prompting, and Context Engineering (13%)

- **Model Tier Selection.** Choosing the tier that meets every binding latency, cost and quality constraint, and explaining why each rejected tier fails.
- **System Prompt Diagnosis and Revision.** Finding the underspecification behind degraded or inconsistent output and fixing scope, format and behavior without over-constraining legitimate variation.
- **Prompting Technique Selection.** Picking zero-shot, few-shot, prompted reasoning versus native thinking, or structured output to fix an observed failure without wasting tokens.
- **Context Composition and Token Economics.** Analyzing what fills the context and how caching behaves against a token budget and call volume, to cut tokens without losing what the task needs.
- **Cache Breakpoints and Reusable Packaging.** Placing cache breakpoints and packaging prompts modularly or as Skills so stable content precedes dynamic content and reuse is maximal for the call pattern.
- **Reasoning Effort and Context Lifecycle.** Setting reasoning effort and choosing context editing, the memory tool or compaction to keep a long-running agent accurate within latency targets.

### Domain 3: Integration (21%)

The heaviest domain.

- **Least-Privilege Tool Configuration.** Reviewing an agent's tools for least privilege and minimal footprint, and deciding which connections to remove, scope down or replace with a more context-efficient access pattern.
- **Authentication and Authorization Posture.** Finding credential exposure and privilege escalation risks in an integration design and specifying the mitigation for each.
- **Relieving the Binding Performance Constraint.** When accuracy or latency is the binding constraint, choosing the configuration change (retrieval depth, model tier, caching, call pattern) that relieves it at the least cost to the other.
- **Instrumentation and Monitoring Gaps.** Explaining why a failure went unnoticed in a scaled agentic system and choosing the monitoring that would have caught it.
- **Retrieval Architecture Selection.** Choosing a prebuilt RAG pipeline, agentic search with tools, or full-corpus context from corpus, query pattern, latency and cost, and when indexing, specifying contextual retrieval and fallback settings.
- **Connection Mechanism Selection.** Choosing MCP, direct API or CLI, or agent-to-agent handoff based on latency, security and statefulness.
- **Progressive Discovery vs. Monolithic Context Loading.** Deciding whether to load context progressively or all up front, based on context demands and latency tolerance.
- **Production Reliability Controls.** Reading error traces or throughput data and specifying the right control (rate-limit handling, retry and backoff, idempotency for side-effecting tools, fallback routing) without creating duplicate effects.

### Domain 4: Evaluation, Testing, and Optimization (17%)

- **Evaluation Coverage Gaps.** After a failure reached production, finding the missing metric dimension (accuracy, groundedness, latency, cost, safety, security) or grading target that would have caught it.
- **Deriving Evaluations from Business Processes.** Choosing which part of a business process is a valid eval for a given decision (model change, prompt change, release gate), deriving the success criterion from the business outcome, and mixing test methods to cover the real distribution.
- **LLM-as-Judge Design and Bias.** Fixing a judge that disagrees with human review by addressing the responsible bias: position, verbosity, self-preference or judge drift.
- **Experimental Design for Configuration Comparison.** Designing a comparison of two prompt or model configurations within a sample and cost budget, including enough trials per case to separate the real effect from run-to-run variance.
- **Root-Cause Isolation from Logs and Traces.** Telling prompt failure, retrieval failure, hallucination, tool or subagent error and model mismatch apart from logs or traces, and specifying the fix.
- **Cost and Latency Optimization.** Reading cost and latency telemetry, including cache hit rates, to find where spend or latency concentrates and reducing it without breaking the quality floor.
- **Model Version Migration.** Using a deprecation timeline and regression results to choose whether to pin, re-tune prompts, re-baseline evals or defer.

### Domain 5: Governance, Safety, and Risk Management (16%)

- **Guardrail Placement.** Placing the control that closes a described misuse path without degrading a legitimate use case.
- **Prompt Injection Surface and Controls.** Mapping where untrusted content enters the context (retrieved documents, tool results, MCP server responses, third-party Skills) and specifying controls so it is never treated as instruction.
- **Risk Assessment and Ranking.** Ranking risks (attack surface, failure modes, token and quota exhaustion, dependency and supply-chain risk) by exposure.
- **Human-in-the-Loop Checkpoints.** Placing approval gates in an agentic workflow with irreversible or high-stakes actions, without stalling acceptable-risk paths.
- **Architectural Controls for Compliance Obligations.** Mapping an obligation to controls (data residency and deployment surface, retention and zero data retention, PII detection and redaction, audit logging, tenant isolation) that actually evidence it.
- **Bias Source Identification and Mitigation.** When results differ across groups, telling data bias from prompt-framing bias and evaluation-design bias, and choosing the mitigation that fits the source.

### Domain 6: Stakeholder Communication and Lifecycle Management (7%)

- **Unsupportable Commitments in Requirements and SLAs.** Spotting a promise in discovery notes or a draft SLA that the architecture cannot keep, and resolving it by clarifying the requirement or changing the design.
- **Architecture Decision Records.** Revising a draft ADR so it addresses a stakeholder constraint and states the trade-off and residual risk without overstating certainty about model behavior.
- **Operational Handoff Completeness.** Finding the missing assumption, dependency or runbook element that would block the team taking over a Claude system, and writing what closes the gap.

### Domain 7: Developer Productivity and Operational Enablement (8%)

- **Packaging and Distributing Claude Code Workflows.** Scaling a Claude Code workflow from one team to the organization with a plugin (skills, hooks, subagents, commands, MCP configuration), a marketplace and managed settings, and deciding which controls are central so it stays safe unattended.
- **Agent SDK and Claude Code Configuration.** Configuring permission modes (default, acceptEdits, plan, auto, dontAsk, bypassPermissions), hooks, subagent definitions, and headless or CI operation within safety and automation guardrails.
- **Accountability for AI-Generated Code.** Identifying the review control that keeps humans accountable for AI-generated code.

## What changed in CCAR-P version 1.1

Version 1.1 took effect on **December 7, 2026**, replacing version 1.0 (July 2026). It is one of the three exams the Pearson VUE program page lists as updated on that date. The guide's document control summarizes the change as **revised objectives, descriptions and sample items**, without publishing the version 1.0 weights, so this guide does not reconstruct them. Prepare against the version 1.1 blueprint above. The guide also adds a preparation tip specific to this exam: practice reviewing artifacts produced by others (architecture diagrams, configuration files, logs and traces, evaluation results and code), because scenarios present such artifacts and expect you to reason from them.

## How CCAR-P differs from CCAR-F and CCDV-P

| | CCAR-F | CCAR-P | CCDV-P |
|---|---|---|---|
| Core question | Can you make sound architecture and configuration trade-offs with the Claude toolchain? | Can you own a Claude solution end to end, from discovery to operation? | Can you run Claude systems in production at scale? |
| Items | 60, in 4 of 6 scenarios | 70 (60 scored) | 70 (60 scored) |
| Fee | USD 125 | USD 175 | USD 175 |
| Guide | 1.1, November 2026 | 1.1, December 7, 2026 | 1.0, November 2026 |
| Distinctive content | Agent SDK loops and hooks, Claude Code configuration, structured extraction | Deployment surfaces, compliance controls, value-based decisions, ADRs, handoffs | Observability, incident response, fleet operations |

The CCAR-P guide states that the CCAR-F scope is assumed knowledge. If you skip CCAR-F, work through the [CCAR-F guide](../ccar-f/) first.

## 6-week CCAR-P study plan

The plan assumes six to ten hours a week and access to a Claude solution you can inspect end to end, ideally one in production. Weeks follow the domain weights: Integration (21%) and Solution Design (18%) each get their own week.

| Week | Focus | What to do |
|---|---|---|
| 1 | Baseline + Domain 1 (18%) | Read the official guide and attempt its sample questions cold. For one real use case, write the delegation map (Claude, human, shared), pick a pattern, and compare two deployment surfaces and two agent runtimes on residency, features, session state and ownership. |
| 2 | Domain 3 (21%) | Audit one agent's tools for least privilege. Trace one integration's credentials end to end. Compare RAG, agentic search and full-corpus context for one corpus. Add idempotency keys to a side-effecting tool and test retries. |
| 3 | Domains 2 (13%) and 7 (8%) | Diagnose one weak system prompt. Measure what fills the context and place cache breakpoints so stable content comes first. Try context editing, the memory tool and compaction on a long session. Package a Claude Code workflow as a plugin and set a permission mode for CI. |
| 4 | Domain 4 (17%) | Derive an eval from a business outcome. Calibrate an LLM judge and test it for position and verbosity bias. Compare two prompt configurations with several trials per case. Write a migration plan from a model deprecation date. |
| 5 | Domains 5 (16%) and 6 (7%) | Map every point where untrusted content enters the context. Place human approval gates by reversibility and stakes. Map one compliance obligation to architectural controls. Write an ADR with explicit residual risk, and a handoff package with a runbook. |
| 6 | Exam readiness | Review the official sample rationales again, rework every skill you rated below 2, and practice reasoning from artifacts: configs, traces, eval results and diagrams. Check your ID name and exam setup. |

## Common CCAR-P traps

These patterns come from the official sample rationales and the skill descriptions.

1. **Zero data retention is not data residency.** ZDR governs how long data is kept, not where it is processed. A residency obligation is decided by the deployment surface.
2. **"No trade-off" answers are suspect.** The surface constrains which runtimes and features are available. An option claiming every requirement is met at no cost usually ignores a conflict.
3. **Retries plus side effects need idempotency.** If a tool ran before the client saw the result, every retry repeats the action. An idempotency key fixes the mechanism; longer timeouts and fewer retries only make it rarer.
4. **A prompt cannot fix a client-side retry.** The model never sees the earlier result when the wrapper retries, so a "check first" instruction does nothing.
5. **Batch is not for synchronous side effects.** Batch changes throughput, not duplicate semantics.
6. **Gate by reversibility and stakes, not everywhere.** A gate on every tool call stalls the workflow. Keep pre-execution approval on the irreversible step, and constrain or audit the reversible ones.
7. **Post-execution review cannot undo an irreversible action.** And a self-reported confidence threshold is not a reliable gate for one.
8. **Reviewing the plan is not reviewing the action.** Execution can diverge from an approved plan.
9. **Relieve the binding constraint, at least cost to the other.** When accuracy binds, do not pay for it with the latency budget unless nothing cheaper works, and vice versa.
10. **Name the bias before fixing the judge.** Position, verbosity, self-preference and judge drift each need a different correction.
11. **One run per case cannot compare two configurations.** Run enough trials per case to separate the configuration effect from run-to-run variance.
12. **ADRs must not overstate certainty about model behavior.** State the trade-off and the residual risk explicitly.

## CCAR-P preparation resources

There is no CCAR-P practice exam bank in this repository yet.

- **The official guide** includes three sample questions with rationales and a list of practice competencies. Use both.
- **CCAR-F scope.** Because CCAR-F is assumed knowledge, the author's paid [CCAR-F study guide on Gumroad (formerly CCA-F)](https://ahmedsqualli.gumroad.com/l/cca-f-claude-certified-architect-study-guide?utm_source=github&utm_medium=readme&utm_campaign=claude-certification-guide) covers the foundation layer.
- **Overview of all five exams:** the [Certifications hub on analystengineering.com](https://www.analystengineering.com/certifications?utm_source=github&utm_medium=readme&utm_campaign=claude-certification-guide).

## Official sources

- CCAR-P exam page on the Anthropic Partner Academy (exam guide download and registration): <https://anthropic-partners.skilljar.com/claude-certified-architect-professional-certification>
- Claude Certification Program on Pearson VUE: <https://www.pearsonvue.com/us/en/anthropic.html>
- Anthropic Partner Academy: <https://anthropic-partners.skilljar.com/>
- Claude Partner Network: <https://claude.com/partners>

The official guide also recommends Anthropic's documentation for the Claude Developer Platform, Agent Skills, Claude Code and the Claude Agent SDK, Claude Managed Agents and MCP, including feature availability and data handling across the Anthropic API, Amazon Bedrock, Google Vertex AI and Microsoft Foundry, and delivering at least one end-to-end Claude solution in production.

---

Independent study guide by [Analyst Engineering](https://www.analystengineering.com/?utm_source=github&utm_medium=readme&utm_campaign=claude-certification-guide). Not affiliated with Anthropic or Pearson VUE. No real exam questions. Based on the official CCAR-P exam guide version 1.1. Licensed [CC BY 4.0](../LICENSE).

**Last reviewed: 2026-12-10**
