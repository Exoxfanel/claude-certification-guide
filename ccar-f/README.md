# CCAR-F Exam Guide: Claude Certified Architect – Foundations (2026)

**CCAR-F (Claude Certified Architect – Foundations)**, formerly coded **CCA-F**, is the Anthropic certification for solution architects who design and implement production applications with Claude. It tests practical judgment about architecture, configuration and trade-offs across the **Claude Agent SDK**, **Claude Code**, the **Claude API** and the **Model Context Protocol (MCP)**. The exam has **60 items** grouped into **4 scenarios drawn at random from a bank of 6**, lasts **120 minutes**, costs **USD 125**, requires a scaled score of **720 out of 1,000**, and follows **exam guide version 1.1, effective November 2026**, with **five domains**.

[Back to the Claude Certification Guide](../README.md) · [CCAO-F](../ccao-f/) · [CCDV-F](../ccdv-f/) · [CCDV-P](../ccdv-p/) · [CCAR-P](../ccar-p/)

## Contents

- [CCAR-F exam at a glance](#ccar-f-exam-at-a-glance)
- [Who the CCAR-F exam is for](#who-the-ccar-f-exam-is-for)
- [CCAR-F domains and weights](#ccar-f-domains-and-weights)
- [The six CCAR-F exam scenarios](#the-six-ccar-f-exam-scenarios)
- [What each CCAR-F domain tests](#what-each-ccar-f-domain-tests)
- [What is in scope and out of scope](#what-is-in-scope-and-out-of-scope)
- [6-week CCAR-F study plan](#6-week-ccar-f-study-plan)
- [Common CCAR-F traps](#common-ccar-f-traps)
- [CCAR-F study guide and practice](#ccar-f-study-guide-and-practice)
- [Official sources](#official-sources)

## CCAR-F exam at a glance

| | |
|---|---|
| Official name | Claude Certified Architect – Foundations |
| Exam code | CCAR-F (formerly CCA-F) |
| Role and level | Architect, Foundations |
| Exam guide | Version 1.1, effective November 2026. Version 1.1 updated the registration, identification and support sections; version 1.0 dates from July 2026. |
| Items | 60 |
| Exam structure | 4 scenarios, picked at random from a bank of 6. Each scenario frames a set of questions. |
| Item format | Multiple-choice and multiple-response items; each item states how many responses to select |
| Time limit | 120 minutes (2 minutes per item) |
| Passing score | Scaled score of 720 on a 100 to 1,000 scale; scaled scoring equates results across exam forms of slightly different difficulty |
| Exam fee | USD 125 per attempt, before any partner discount |
| Delivery | Proctored, online through Pearson VUE OnVUE or at a Pearson VUE test center |
| Registration | Anthropic Partner Academy, then Pearson VUE |
| Validity | 12 months from the award date; free renewal assessment if you renew on time |
| Score report | Pass or fail, scaled score, and percent correct by domain |
| Next step | [CCAR-P](../ccar-p/), which treats the CCAR-F scope as assumed knowledge |

CCAR-F did not change on December 7, 2026. The guide does not state a prerequisite either way, and it does not report a split between scored and unscored items.

## Who the CCAR-F exam is for

The ideal candidate is a **solution architect** with **6+ months of practical experience** building with the Claude APIs, the Claude Agent SDK, Claude Code and MCP, who understands both the capabilities and the limits of large language models in production. In practice that means hands-on experience with:

- Agentic applications on the Claude Agent SDK: multi-agent orchestration, subagent delegation, tool integration and lifecycle hooks.
- Claude Code for team workflows: CLAUDE.md files, Agent Skills, MCP server integrations and plan mode.
- MCP tool and resource interfaces for backend integration.
- Prompts that produce reliable structured output with JSON schemas, few-shot examples and extraction patterns.
- Context windows across long documents, multi-turn conversations and multi-agent handoffs.
- Claude Code in CI/CD for automated code review, test generation and pull request feedback.
- Escalation and reliability decisions: error handling, human-in-the-loop workflows and self-evaluation.

## CCAR-F domains and weights

| # | Domain | Weight | Task statements |
|---|---|---|---|
| 1 | Agentic Architecture & Orchestration | 27% | 7 |
| 2 | Tool Design & MCP Integration | 18% | 5 |
| 3 | Claude Code Configuration & Workflows | 20% | 6 |
| 4 | Prompt Engineering & Structured Output | 20% | 6 |
| 5 | Context Management & Reliability | 15% | 6 |

Weights are the approximate share of scored items per domain. Domain 1 alone is more than a quarter of the exam.

## The six CCAR-F exam scenarios

Every CCAR-F question sits inside a production scenario. You see 4 of these 6, chosen at random, so prepare for all of them. Summaries below are paraphrased; the full scenario descriptions are in the official guide.

| # | Scenario | What you are building | Primary domains |
|---|---|---|---|
| 1 | Customer Support Resolution Agent | An Agent SDK support agent that resolves returns, billing and account issues through custom MCP tools, with a high first-contact resolution target and correct escalation | 1, 2, 5 |
| 2 | Code Generation with Claude Code | A team development workflow in Claude Code with custom slash commands, CLAUDE.md configuration and the choice between plan mode and direct execution | 3, 5 |
| 3 | Multi-Agent Research System | A coordinator agent delegating to search, document analysis, synthesis and report subagents to produce cited research reports | 1, 2, 5 |
| 4 | Developer Productivity with Claude | An Agent SDK tool that helps engineers explore unfamiliar and legacy codebases, generate boilerplate and automate chores with built-in tools and MCP servers | 2, 3, 1 |
| 5 | Claude Code for Continuous Integration | Claude Code in a CI/CD pipeline running code reviews, generating tests and posting pull request feedback with few false positives | 3, 4 |
| 6 | Structured Data Extraction | An extraction system that pulls data from unstructured documents, validates it against JSON schemas, handles edge cases and feeds downstream systems | 4, 5 |

## What each CCAR-F domain tests

The CCAR-F guide is organized by **task statements**, each with the knowledge and skills it measures. Below, each task statement is followed by what it means in practice.

### Domain 1: Agentic Architecture & Orchestration (27%)

- **1.1 Design and implement agentic loops for autonomous task execution.** The loop lifecycle: send a request, inspect `stop_reason`, run the requested tools, append results, and repeat. Continue on `"tool_use"`, stop on `"end_turn"`.
- **1.2 Orchestrate multi-agent systems with coordinator-subagent patterns.** Hub-and-spoke designs where the coordinator decomposes the task, picks which subagents to invoke, routes all communication and aggregates results, without decomposing so narrowly that coverage suffers.
- **1.3 Configure subagent invocation, context passing, and spawning.** Spawning subagents with the Task tool (the coordinator's `allowedTools` must include `"Task"`), AgentDefinition settings, passing prior findings explicitly in the prompt, and running subagents in parallel from one coordinator response.
- **1.4 Implement multi-step workflows with enforcement and handoff patterns.** Programmatic prerequisites that block a downstream tool until an earlier step succeeds, and structured handoff summaries when escalating to a human who cannot see the transcript.
- **1.5 Apply Agent SDK hooks for tool call interception and data normalization.** PostToolUse hooks that normalize tool results (for example mixed timestamp formats) and hooks that intercept outgoing calls to block policy violations and redirect to escalation.
- **1.6 Design task decomposition strategies for complex workflows.** Fixed prompt chaining for predictable multi-step reviews versus dynamic, adaptive decomposition for open-ended investigation.
- **1.7 Manage session state, resumption, and forking.** Resuming named sessions, forking from a shared baseline to compare approaches, telling a resumed session what changed, and starting fresh with a summary when old tool results are stale.

### Domain 2: Tool Design & MCP Integration (18%)

- **2.1 Design effective tool interfaces with clear descriptions and boundaries.** Tool descriptions are how the model chooses tools. Include input formats, examples, edge cases and boundaries; rename or split overlapping tools; check that system prompt wording does not pull the model toward the wrong tool.
- **2.2 Implement structured error responses for MCP tools.** The MCP `isError` flag, error categories (transient, validation, business, permission), a retryable flag, and telling an access failure apart from a valid empty result.
- **2.3 Distribute tools appropriately across agents and configure tool choice.** Giving each agent only the tools its role needs, and using `tool_choice` `"auto"`, `"any"` or a forced tool on purpose.
- **2.4 Integrate MCP servers into Claude Code and agent workflows.** Project-scoped `.mcp.json` for shared servers versus user-scoped `~/.claude.json` for personal ones, environment variable expansion for credentials, MCP resources for content catalogs, and community servers before custom ones for standard integrations.
- **2.5 Select and apply built-in tools (Read, Write, Edit, Bash, Grep, Glob) effectively.** Grep for content, Glob for file paths, Edit for targeted changes with Read plus Write as the fallback, and building understanding incrementally instead of reading everything up front.

### Domain 3: Claude Code Configuration & Workflows (20%)

- **3.1 Configure CLAUDE.md files with appropriate hierarchy, scoping, and modular organization.** User, project and directory levels, the fact that user-level instructions are not shared through version control, `@import` for modular files, `.claude/rules/` for topic files, and `/memory` to see what is loaded.
- **3.2 Create and configure custom slash commands and skills.** Project commands in `.claude/commands/` versus personal ones in `~/.claude/commands/`, skills in `.claude/skills/` with `SKILL.md` frontmatter (`context: fork`, `allowed-tools`, `argument-hint`), and when a skill beats an always-loaded CLAUDE.md.
- **3.3 Apply path-specific rules for conditional convention loading.** Rules files with YAML paths globs that load only when matching files are edited, which beats directory CLAUDE.md files for conventions spread across the codebase.
- **3.4 Determine when to use plan mode vs direct execution.** Plan mode for large, multi-file or architectural changes with several valid approaches; direct execution for small, well-scoped fixes; the Explore subagent to keep verbose discovery out of the main context.
- **3.5 Apply iterative refinement techniques for progressive improvement.** Concrete input and output examples, test-driven iteration, the interview pattern, and one combined message for interacting issues versus sequential fixes for independent ones.
- **3.6 Integrate Claude Code into CI/CD pipelines.** Non-interactive mode with `-p`, machine-readable output with `--output-format json` and `--json-schema`, CLAUDE.md as CI context, and an independent session to review generated code.

### Domain 4: Prompt Engineering & Structured Output (20%)

- **4.1 Design prompts with explicit criteria to improve precision and reduce false positives.** Specific categorical criteria for what to report and what to skip, instead of "be conservative", and disabling a noisy category while its prompt is fixed.
- **4.2 Apply few-shot prompting to improve output consistency and quality.** Two to four targeted examples for ambiguous cases, showing the reasoning and the exact output format.
- **4.3 Enforce structured output using tool use and JSON schemas.** Tool use with a JSON schema for guaranteed schema-valid output, tool_choice settings, nullable fields so the model does not invent missing values, and "unclear" or "other plus detail" enum patterns.
- **4.4 Implement validation, retry, and feedback loops for extraction quality.** Retrying with the specific validation error, knowing retries fail when the information is absent from the source, and self-check fields such as a calculated total next to the stated total.
- **4.5 Design efficient batch processing strategies.** The Message Batches API for latency-tolerant work, correlation with `custom_id`, resubmitting only failed items, and sizing submission frequency to an SLA.
- **4.6 Design multi-instance and multi-pass review architectures.** An independent instance to review generated work, and per-file passes plus a cross-file integration pass for large reviews.

### Domain 5: Context Management & Reliability (15%)

- **5.1 Manage conversation context to preserve critical information across long interactions.** Keeping amounts, dates and IDs in a persistent "case facts" block, trimming verbose tool output, and ordering inputs to counter the lost-in-the-middle effect.
- **5.2 Design effective escalation and ambiguity resolution patterns.** Escalating on an explicit request for a human, a policy gap, or no progress; asking for more identifiers when several records match.
- **5.3 Implement error propagation strategies across multi-agent systems.** Structured error context with failure type, attempted query, partial results and alternatives; local recovery for transient failures; no silent suppression and no aborting the whole workflow on one failure.
- **5.4 Manage context effectively in large codebase exploration.** Scratchpad files, subagents for verbose exploration, summaries between phases, manifests for crash recovery, and /compact.
- **5.5 Design human review workflows and confidence calibration.** Checking accuracy by document type and field before automating, stratified sampling of high-confidence output, and field-level confidence calibrated on labeled data.
- **5.6 Preserve information provenance and handle uncertainty in multi-source synthesis.** Claim-to-source mappings that survive synthesis, annotating conflicting figures with their sources, and recording publication dates.

## What is in scope and out of scope

The guide's appendix names the technologies that can appear, including: the Claude Agent SDK (agent definitions, loops, stop_reason, hooks, Task tool, allowedTools); MCP (tools, resources, isError, .mcp.json, environment variable expansion); Claude Code (CLAUDE.md hierarchy, `.claude/rules/`, `.claude/commands/`, `.claude/skills/`, plan mode, `/memory`, `/compact`, `--resume`, `fork_session`, the Explore subagent); the Claude Code CLI flags `-p`, `--output-format json` and `--json-schema`; the Claude API (tool_use, tool_choice, stop_reason, max_tokens, system prompts); the Message Batches API; JSON Schema and Pydantic; few-shot prompting, prompt chaining, context window management, session management and confidence scoring.

It also lists topics that **will not appear on CCAR-F**:

- Fine-tuning Claude or training custom models
- Claude API authentication, billing or account management
- Detailed language or framework implementation beyond tool and schema configuration
- Deploying or hosting MCP servers (infrastructure, networking, containers)
- Claude's internal architecture, training process or model weights
- Constitutional AI, RLHF or safety training methods
- Embedding models or vector database internals
- Computer use and vision or image analysis
- Streaming API implementation or server-sent events
- Rate limiting, quotas or API pricing calculations
- OAuth, API key rotation or authentication protocol details
- Specific cloud provider configurations (AWS, GCP, Azure)
- Performance benchmarking or model comparison metrics
- Prompt caching implementation details beyond knowing it exists
- Token counting algorithms or tokenization

This is a useful contrast with [CCDV-F](../ccdv-f/), which does test streaming events, prompt caching breakpoints and API key handling.

## 6-week CCAR-F study plan

The plan assumes six to eight hours a week, an API key, Claude Code, and the four hands-on preparation exercises in the official guide. Domain 1 (27%) gets a week and a half.

| Week | Focus | What to do |
|---|---|---|
| 1 | Baseline + Domain 1, part 1 | Read the official guide in full and attempt its sample questions cold. Build an agentic loop that branches on `stop_reason`. Add a hook that blocks a refund above a threshold and one that normalizes tool output formats. |
| 2 | Domain 1, part 2 (27% total) | Build a coordinator with two subagents spawned through the Task tool, passing findings explicitly. Run them in parallel from one response. Resume a named session and fork one to compare two approaches. |
| 3 | Domain 2 (18%) | Define three or four MCP tools, two of them deliberately similar, and rewrite descriptions until selection is reliable. Return structured errors with a category and a retryable flag. Configure one project-scoped and one user-scoped MCP server. |
| 4 | Domain 3 (20%) | Set up CLAUDE.md at project level, path-scoped rules in `.claude/rules/`, a project skill with `context: fork` and `allowed-tools`, and a slash command. Compare plan mode and direct execution on a one-file fix and a multi-file migration. Run Claude Code in CI with `-p` and JSON output. |
| 5 | Domain 4 (20%) | Build an extraction pipeline with tool use and a JSON schema that has nullable fields and an "other plus detail" enum. Add a validation-retry loop and few-shot examples for varied documents. Submit a small batch with the Message Batches API and resubmit failures by `custom_id`. |
| 6 | Domain 5 (15%) + readiness | Add a case-facts block, structured error propagation between agents, provenance mappings in synthesis, and confidence-based human review routing. Then rework every weak task statement and review the official sample rationales again. |

## Common CCAR-F traps

These come straight from the knowledge statements and anti-patterns the official guide lists.

1. **Loop termination by text.** Parsing natural language, checking for assistant text, or using an iteration cap as the main stop signal are listed anti-patterns. Branch on `stop_reason`.
2. **Assuming subagents share context.** They do not inherit the coordinator's history. Pass what they need in the prompt.
3. **Prompt-only enforcement for must-happen steps.** Prompt instructions have a non-zero failure rate. Identity checks before money moves belong in hooks or prerequisite gates.
4. **Too many tools per agent.** The guide's example: 18 tools instead of 4 or 5 degrades selection. Scope tools to the role.
5. **Generic errors.** "Operation failed" leaves the agent no way to choose a recovery. Return a category, a retryable flag and a readable description, and never report an access failure as an empty result.
6. **Strict schemas do not prevent wrong values.** Tool use with JSON schemas removes syntax errors, not semantic ones such as line items that do not add up. Required fields for absent data invite invented values.
7. **Retrying when the information is not there.** Retries fix format and structure errors, not missing source content.
8. **Batch for blocking work.** The Message Batches API saves 50% but has up to a 24-hour window, no latency guarantee and no multi-turn tool calling in a request. Pre-merge checks stay synchronous.
9. **Self-review in the same session.** A model that keeps its generation reasoning is less likely to question it. Use an independent instance.
10. **Vague precision instructions.** "Only report high-confidence findings" does not cut false positives; explicit categorical criteria do.
11. **Escalating on sentiment.** Sentiment and self-reported confidence are unreliable triggers. Honor explicit requests for a human at once, escalate on policy gaps, and ask for identifiers when several customers match.
12. **Trusting aggregate accuracy.** A high overall figure can hide a weak document type or field. Check by segment before reducing human review.

## CCAR-F study guide and practice

There is no CCAR-F practice exam bank in this repository. Two resources help:

- **The official guide** includes sample questions with rationales and four preparation exercises. Do all of them.
- **The author's own paid study guide on Gumroad**, published under the exam's former code: [Claude Certified Architect – Foundations (CCAR-F, formerly CCA-F) study guide](https://ahmedsqualli.gumroad.com/l/cca-f-claude-certified-architect-study-guide?utm_source=github&utm_medium=readme&utm_campaign=claude-certification-guide).

For how CCAR-F fits with the other Claude exams, see the [Certifications hub on analystengineering.com](https://www.analystengineering.com/certifications?utm_source=github&utm_medium=readme&utm_campaign=claude-certification-guide).

## Official sources

- CCAR-F exam page on the Anthropic Partner Academy (exam guide download and registration): <https://anthropic-partners.skilljar.com/claude-certified-architect-foundations-certification>
- Claude Certification Program on Pearson VUE: <https://www.pearsonvue.com/us/en/anthropic.html>
- Anthropic Partner Academy: <https://anthropic-partners.skilljar.com/>
- Claude Partner Network: <https://claude.com/partners>

---

Independent study guide by [Analyst Engineering](https://www.analystengineering.com/?utm_source=github&utm_medium=readme&utm_campaign=claude-certification-guide). Not affiliated with Anthropic or Pearson VUE. No real exam questions. Based on the official CCAR-F exam guide version 1.1. Licensed [CC BY 4.0](../LICENSE).

**Last reviewed: 2026-12-10**
