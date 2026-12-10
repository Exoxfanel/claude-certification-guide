# CCDV-F Exam Guide: Claude Certified Developer – Foundations (2026)

**CCDV-F (Claude Certified Developer – Foundations)** is the Anthropic certification for developers who build and ship applications, agents and workflows with Claude. It tests the Messages API and SDKs, the Claude Agent SDK, Claude Code, tools and MCP servers, prompt and context engineering, model selection and cost, evaluation and debugging, and secure-by-design practice. The exam has **70 items (60 scored)**, lasts **120 minutes**, costs **USD 125**, requires a scaled score of **720 out of 1,000**, and follows **exam guide version 1.1, effective December 7, 2026**, with **eight domains**.

[Back to the Claude Certification Guide](../README.md) · [CCAO-F](../ccao-f/) · [CCDV-P](../ccdv-p/) · [CCAR-F](../ccar-f/) · [CCAR-P](../ccar-p/)

## Contents

- [CCDV-F exam at a glance](#ccdv-f-exam-at-a-glance)
- [Who the CCDV-F exam is for](#who-the-ccdv-f-exam-is-for)
- [CCDV-F domains and weights](#ccdv-f-domains-and-weights)
- [What each CCDV-F domain tests](#what-each-ccdv-f-domain-tests)
- [What changed in CCDV-F version 1.1](#what-changed-in-ccdv-f-version-11)
- [6-week CCDV-F study plan](#6-week-ccdv-f-study-plan)
- [Common CCDV-F traps](#common-ccdv-f-traps)
- [CCDV-F sample questions](#ccdv-f-sample-questions)
- [CCDV-F practice exams](#ccdv-f-practice-exams)
- [Official sources](#official-sources)

## CCDV-F exam at a glance

| | |
|---|---|
| Official name | Claude Certified Developer – Foundations |
| Exam code | CCDV-F |
| Role and level | Developer, Foundations |
| Exam guide | Version 1.1, effective December 7, 2026 (replaces version 1.0, July 2026) |
| Items | 70: 60 scored and 10 unscored. Unscored items are not identified and do not affect your score. |
| Item format | Scenario-based multiple choice; each item states how many responses to select |
| Time limit | 120 minutes (about 1 minute 43 seconds per item) |
| Passing score | Scaled score of 720 on a 100 to 1,000 scale |
| Exam fee | USD 125 per attempt, before any partner discount |
| Prerequisites | None. The credential is awarded on exam performance alone. |
| Delivery | Proctored, online through Pearson VUE OnVUE or at a Pearson VUE test center |
| Registration | Anthropic Partner Academy, then Pearson VUE |
| Validity | 12 months from the award date; free renewal assessment if you renew on time |
| Score report | Pass or fail, scaled score, and percent correct by domain |
| Next step | [CCDV-P](../ccdv-p/), which treats the CCDV-F scope as assumed knowledge |

## Who the CCDV-F exam is for

The official guide targets software engineers, AI/ML engineers, full-stack and backend developers, and solutions engineers who build agents and workflows, integrate Claude into applications and ship Claude-powered products, in industries such as healthcare, retail, technology, fintech and enterprise SaaS.

The typical candidate has **one to five years of software engineering** and **at least six months of hands-on work with Claude**, is proficient in **Python or TypeScript**, and is fluent with REST APIs, JSON and CLI tools. They work with the Claude Developer Platform (the **Messages API**, the **Claude Agent SDK** and **Claude Managed Agents**), with **Claude Code** across the CLI, desktop, IDE, web and mobile surfaces, and with the **Model Context Protocol (MCP)**, inside CI/CD pipelines using tools such as Git and GitHub Actions.

## CCDV-F domains and weights

| # | Domain | Weight | About how many of the 60 scored items | Skills |
|---|---|---|---|---|
| 1 | Agents and Workflows | 17% | 10 | 3 |
| 2 | Applications and Integration | 20% | 12 | 4 |
| 3 | Claude Code | 8% | 5 | 2 |
| 4 | Eval, Testing, and Debugging | 10% | 6 | 2 |
| 5 | Model Selection and Optimization | 12% | 7 | 3 |
| 6 | Prompt and Context Engineering | 15% | 9 | 4 |
| 7 | Security and Safety | 8% | 5 | 3 |
| 8 | Tools and MCP | 10% | 6 | 3 |

Item counts are estimates: the weight applied to the 60 scored items. Domains 1, 2 and 6 together make up just over half of the exam.

## What each CCDV-F domain tests

### Domain 1: Agents and Workflows (17%)

- **Architecture and Runtime Selection.** Deciding whether a workflow or an agent fits the requirements, error tolerance and audit constraints; choosing the orchestrator and subagent split; and choosing where it runs: a self-hosted harness or a managed, sandboxed agent runtime.
- **Agent SDK Construction and Hooks.** Writing and fixing Claude Agent SDK agent definitions, custom agent loops and harnesses, and hooks, so that a required action always runs instead of depending on the model's choice.
- **Agent Pattern Diagnosis.** Reading a trace of a misbehaving agent and naming the missing or misapplied pattern (tool-use loop termination, subagent isolation, memory, context-window management), then picking the pattern that fixes it.

### Domain 2: Applications and Integration (20%)

The heaviest domain: getting the API integration exactly right.

- **Messages API Mechanics.** Message structure, tool use, streaming, vision, thinking, prompt caching, structured output and stop reasons in real request and response code, plus choosing between realtime and batch processing.
- **Application Boundary and Surface Behavior.** How Claude reads instructions on different surfaces, what content crosses your application boundary, and whether the schema and session design meet the requirements.
- **Configuration and SDLC Integration.** Reading configuration artifacts (CLAUDE.md files, settings.json, model version pinning, prompt versioning, plugin dependencies, CI integration) and predicting what a change does in each environment.
- **Integration Resilience.** Finding the defect in failing integration code from its error output: mishandled streaming events and terminal-event semantics, retry and fallback logic that does not tell Anthropic's error classes apart (rate limit, overloaded, invalid request, timeout), and broken multi-format ingestion through the Files API.

### Domain 3: Claude Code (8%)

- **Claude Code Operation.** Running Claude Code correctly on CLI, desktop, IDE, web and mobile: sessions, the CLAUDE.md hierarchy and precedence, settings.json, permission modes, headless and streaming modes, and built-in commands.
- **Claude Code Customization and Extension.** Picking the right extension for a repeatable team workflow (Skill, plugin, Rules file, hook, subagent or slash command), then writing and packaging it for distribution.

### Domain 4: Eval, Testing, and Debugging (10%)

- **Evaluation Design.** Building an eval that measures a stated quality goal: LLM-as-judge harnesses calibrated against human labels, golden sets, regression tests, behavioral checks and defensible metrics.
- **Failure-Mode Diagnosis.** Naming the failure mode in a trace or reproduction (hallucination, refusal, under-acting, context loss, format drift, inconsistent output), locating it in the integration layer or the model output, and fixing the cause rather than the symptom.

### Domain 5: Model Selection and Optimization (12%)

- **Generation Mechanics and Model Options.** Using tokens, context windows, sampling and non-determinism, and options such as adaptive thinking and effort levels to predict, explain and control a behavior.
- **Model Tier Selection and Release Planning.** Choosing a tier on quality, latency and cost against the constraint that binds, justifying it, and planning for behavior changes across model releases with regression evals.
- **Cost Diagnosis and Optimization.** Finding the dominant cost driver in usage data and applying the fix that targets it: prompt caching (single, layered and rolling breakpoints, checkpoint placement), batch processing or token budgets, with an estimate of the saving.

### Domain 6: Prompt and Context Engineering (15%)

- **Context Management for Long-Running Sessions.** Spotting context bloat or drift and choosing compaction, tool-output pruning, subagent isolation or a fresh session.
- **Prompt Revision.** Closing a gap that regression evals exposed, using clearer instructions, system versus user placement, zero-, single- or multi-shot examples, output constraints and input sanitization, and keeping the gap closed.
- **Structured Output and Defensive Parsing.** Strict schema validation, response validation and defensive parsing of free-text fallbacks so downstream code survives malformed output.
- **Grounding and Source Citation.** Building requests that answer only from supplied documents, cite the source, and return "not found" when the answer is absent, and deciding between full documents in context and retrieving only relevant passages based on corpus size, cost and freshness.

### Domain 7: Security and Safety (8%)

- **Prompt Injection and Jailbreak Defense.** Assessing the exposure of an agent that reads untrusted content and layering mitigations that stop data leakage and unintended actions without breaking the agent.
- **Deterministic Guardrails and Least Privilege.** Layered guardrails, least privilege and hooks as deterministic enforcement, so destructive actions cannot run even under adversarial instructions.
- **API Key and Credential Handling.** Server-side proxying instead of embedding keys in clients, workspace-scoped keys versus admin keys, environment separation, rotation and access monitoring.

### Domain 8: Tools and MCP (10%)

- **Tool Design and Response Shaping.** Function schema, a description that drives correct calls, a minimal actionable result, error handling, where the tool executes, an approval pattern, and a tool set assembled for performance.
- **MCP Server Development and Integration.** Building, deploying and integrating an MCP server with its resources, tools and prompts, choosing stdio or HTTP transport, and handling authentication.
- **Capability Mechanism Selection.** Choosing among built-in tools, custom tools, Skills and MCP servers based on where the capability lives, who maintains it, and how Claude discovers and invokes it.

## What changed in CCDV-F version 1.1

Version 1.1 took effect on **December 7, 2026**, replacing version 1.0 (July 2026). The guide's document control summarizes the change as **revised objectives, descriptions and sample items**. It does not publish the version 1.0 weights side by side, so this guide does not reconstruct them. What matters for preparation is the version 1.1 blueprint above:

- **Eight domains and 24 skills**, weighted from 8% to 20%.
- **Claude Code is its own domain** (Domain 3, 8%), and Claude Code configuration files also appear in Domain 2 as SDLC artifacts.
- The skill descriptions name specific mechanisms you should be able to use: managed agent runtimes, hooks as enforcement, Skills, plugins and Rules files, model version pinning and prompt versioning, adaptive thinking and effort levels, layered and rolling cache breakpoints, Anthropic's error classes, the Files API, and workspace-scoped versus admin keys.

## 6-week CCDV-F study plan

The plan assumes five to eight hours a week, an API key with a small budget, and Claude Code. You grow **one project** all six weeks: a small assistant in Python or TypeScript that answers questions from a folder of documents and can open a ticket through one tool.

| Week | Focus | What to do |
|---|---|---|
| 1 | Baseline + Domain 2 (20%) | Take one full practice exam cold, timed, and record your score per domain. Call the Messages API with streaming on and log every stop reason. Send a PDF and an image through the Files API. Write retry logic that treats rate limit, overloaded, invalid request and timeout differently. |
| 2 | Domain 1 (17%) | Rebuild the assistant twice: once as a fixed workflow, once as an agent with the Claude Agent SDK. Add a hook that forces a required step to run. Break the tool loop on purpose and read the trace. |
| 3 | Domain 6 (15%) | Add structured output with a strict schema and a parser that survives a malformed reply. Make the assistant cite the source document and answer "not found" when the documents do not contain the answer. Run a long session until it drifts, then fix it with compaction or a subagent. |
| 4 | Domains 8 (10%) and 5 (12%) | Move the ticket tool into an MCP server (stdio first, then HTTP). Rewrite one tool description until the model calls it correctly every time. Place two prompt cache breakpoints by change cadence and read cache reads in the usage data. Compare two model tiers on cost and latency. |
| 5 | Domains 4 (10%), 3 (8%) and 7 (8%) | Build a golden set of 30 cases and an LLM-as-judge calibrated against your own labels. Configure Claude Code for the repository: CLAUDE.md, settings.json, a permission mode and one Skill or hook. Plant a prompt injection in a document and add layered, deterministic mitigations. Move the API key behind a server-side proxy. |
| 6 | Exam readiness | Take the remaining full practice exams, timed at 120 minutes, one per sitting, and review every explanation the same day. Revisit the two weakest domains. Check your ID name and exam setup. |

## Common CCDV-F traps

These patterns come from the official sample rationales and the skill descriptions.

1. **`content_block_stop` is not the end of the message.** It closes one content block. `message_stop` is the terminal event, and the stop reason arrives in `message_delta`. Treating the first block stop as the end truncates multi-block answers.
2. **Raising the output limit does not detect truncation.** It only makes it rarer. Read the stop reason and flag a response that stopped at max tokens.
3. **Do not retry a deterministic stop.** A response that hit the output limit will hit it again. Retries are for transient errors, and each error class (rate limit, overloaded, invalid request, timeout) needs its own handling.
4. **A cache breakpoint after variable content never hits.** Caching matches an exact prefix. Place breakpoints after stable content, layered by how often each part changes. A longer cache lifetime does not help entries that never match.
5. **A smaller model tier is not a free cost fix.** It changes behavior and quality. When a question asks for a saving without changing behavior, prefer an optimization that leaves what the model sees unchanged, such as correct cache placement.
6. **Fix tool misuse in the tool definition.** The model decides how to call a tool from its description and schema. Name the expected parameter, give its format and an example, and return a structured error. A general system prompt rule is weaker, and forcing `tool_choice` does not fix the argument.
7. **Hooks enforce; prompts ask.** When an action must always happen or must never happen, the answer is a hook or another deterministic control, not a stronger instruction.
8. **Never ship an API key to the browser.** Proxy calls through your server, scope keys to a workspace, separate environments, rotate and monitor.
9. **Grounded answers need a "not found" path.** A request that cannot say "not found" will invent an answer when the documents are silent.
10. **Fix the cause, not the symptom.** Options that hide a defect or make it less frequent are usually the distractor.

## CCDV-F sample questions

Five original practice questions from the author's CCDV-F practice exam bank, from five different domains, written against guide version 1.1. They are not real exam questions. Try each one before opening the answer.

### Sample 1: Domain 1, Agents and Workflows (multiple response, medium)

*Skill: Architecture and Runtime Selection*

A product manager lists requirements for a new Claude feature in a travel company's booking-change system. Which TWO requirements most strongly point toward a workflow with predefined code paths rather than an agent that directs its own steps? (Select TWO.)

- **A.** Some requests need an unknown number of searches across fares, hotels, and loyalty rules before an answer is possible.
- **B.** Requests often arrive with incomplete details that the system must explore and resolve case by case.
- **C.** Every booking change follows the same five documented steps, and the step sequence does not vary between cases.
- **D.** The feature must handle customers with long booking histories of up to several hundred prior reservations.
- **E.** Regulators may ask the company to show that each booking change was processed with the same procedure.

<details>
<summary>Show answer</summary>

**Correct answer: C and E.** **C.** Every booking change follows the same five documented steps, and the step sequence does not vary between cases. **E.** Regulators may ask the company to show that each booking change was processed with the same procedure.

**Why:** Workflows orchestrate the model and tools through predefined code paths and suit predictable, well-defined tasks. Agents fit open-ended problems where the number of steps cannot be predicted. A fixed five-step sequence and an audit demand for the same procedure in every case both reward predefined paths.

**Exam tip:** sort each requirement into 'steps known in advance and must be repeatable' (workflow) or 'steps depend on what is found' (agent); requirements about data size usually belong to neither.

**Reference:** <https://www.anthropic.com/engineering/building-effective-agents>

**Option by option:**

- **A:** An unpredictable number of steps is the signal for an agent, not a workflow, so this requirement points the other way.
- **B:** Open-ended, case-by-case exploration is what agents are for, so this requirement argues for agentic behavior rather than predefined paths.
- **C:** Correct. A task that decomposes into fixed, known steps is the textbook case for a workflow such as prompt chaining; an agent's ability to choose its own steps buys nothing here.
- **D:** Input size is a context and retrieval question that applies to both designs equally; it does not decide between a workflow and an agent.
- **E:** Correct. Proving that every case followed the same procedure is easiest when the procedure is the code path itself, which is what a workflow provides and an agent does not.

</details>

### Sample 2: Domain 2, Applications and Integration (multiple choice, medium)

*Skill: Messages API Mechanics*

A media studio generates podcast scripts one segment per call. Generation must end at whichever marker Claude writes first, "[END_SEGMENT]" or "[AD_BREAK]", and the backend must know which marker it was to schedule the next step. Which request and response handling fits?

- **A.** Ask in the system prompt to stop after either marker, then search the text for one.
- **B.** Set stop_sequences to both markers and read the response stop_sequence field.
- **C.** Set max_tokens to the usual segment length and check for stop_reason "end_turn".
- **D.** Set stop_sequences to both markers and treat every "end_turn" as a segment end.

<details>
<summary>Show answer</summary>

**Correct answer: B.** **B.** Set stop_sequences to both markers and read the response stop_sequence field.

**Why:** stop_sequences is an optional array of custom strings that stop generation. When one fires, stop_reason is "stop_sequence" and the response's stop_sequence field holds the matched string, so the backend can branch on the exact marker. The code should still branch on the other stop reasons: "end_turn" means no marker was written, and "max_tokens" means the segment was cut off.

**Exam tip:** Need to know which delimiter ended the output? stop_sequences plus the response's stop_sequence field, after checking stop_reason.

**Reference:** <https://platform.claude.com/docs/en/build-with-claude/handling-stop-reasons>

**Option by option:**

- **A:** Incorrect. A prompt instruction does not stop generation, so Claude may keep writing past the marker, and string searching is fragile when both markers could appear in the text.
- **B:** Correct. When one of the stop_sequences is generated, stop_reason is "stop_sequence" and the response's stop_sequence field names which one fired, which tells the backend the next step.
- **C:** Incorrect. Hitting max_tokens truncates output mid-sentence and reports stop_reason "max_tokens", not "end_turn". Neither outcome tells the backend which marker was reached.
- **D:** Incorrect. When a stop sequence fires, stop_reason is "stop_sequence", not "end_turn". An "end_turn" means Claude finished naturally without writing either marker.

</details>

### Sample 3: Domain 4, Eval, Testing, and Debugging (multiple response, medium)

*Skill: Evaluation Design*

A legal-tech team's Next.js app summarizes contracts with Claude. A customer reports that summaries of contracts with numbered annexes omit the termination clause. The team fixes the prompt and confirms the reported contract now works. Which TWO steps best keep this failure from returning unnoticed? (Select TWO.)

- **A.** Add the reported contract and some annex-style variants as test cases, checking that each summary covers termination.
- **B.** Ask the customer success team to reread that one contract's summary by hand before each new release goes out.
- **C.** Run that regression suite automatically on every prompt or configuration change, expecting it to stay near 100%.
- **D.** Add a sentence to the prompt saying never to omit termination clauses, and treat that sentence as the safeguard.
- **E.** Track support tickets about missing clauses each month, and investigate only if the number of such reports rises.

<details>
<summary>Show answer</summary>

**Correct answer: A and C.** **A.** Add the reported contract and some annex-style variants as test cases, checking that each summary covers termination. **C.** Run that regression suite automatically on every prompt or configuration change, expecting it to stay near 100%.

**Why:** Anthropic's agent eval guidance recommends converting production failures from bug trackers and support queues into test cases, and describes regression evals as suites that should sit near 100% and run continuously to catch drift. A test that exists but never runs, or runs on one file only, does not keep the failure closed.

**Exam tip:** Every fixed production bug should leave behind an automated test case, plus close variants, in a suite that runs on every change.

**Reference:** <https://www.anthropic.com/engineering/demystifying-evals-for-ai-agents>

**Option by option:**

- **A:** Correct. Turning the production failure and close variants into test cases makes the fix measurable. Variants matter because the bug is tied to a document pattern, not to one file, so siblings of the same failure are covered too.
- **B:** Wrong. A manual check of one contract is slow, easy to skip, and blind to other contracts with the same annex pattern. It does not scale into a repeatable test that runs on every change.
- **C:** Correct. A regression suite only protects the fix if it runs on every change. Regression evals should sit near a 100% pass rate, so any drop is a clear signal that a previously fixed behavior broke again.
- **D:** Wrong. A prompt sentence may help the model, but it is not a measurement. Without a test, a later prompt edit could undo the fix and nobody would know until another customer reports it.
- **E:** Wrong. Waiting for tickets means customers detect regressions after release. Production feedback is a useful extra layer, but it does not stop a broken change from shipping in the first place.

</details>

### Sample 4: Domain 6, Prompt and Context Engineering (multiple choice, medium)

*Skill: Prompt Revision*

A logistics app pushes delivery-delay notices to phone lock screens, which show about 120 characters. The prompt says 'Keep it short.' A regression eval finds 30 percent of notices over 120 characters, and the cut-off text often hides the new delivery time. Which revision best closes the gap?

- **A.** Set max_tokens to 30 so the model cannot produce a notice longer than the lock screen allows.
- **B.** State the 120-character limit, say the lock screen cuts the rest, and require the new time first.
- **C.** Change 'Keep it short' to 'Be very concise' and add 'Do not write long notices' as a second line.
- **D.** Move 'Keep it short' from the user message into the system prompt so it carries more weight.

<details>
<summary>Show answer</summary>

**Correct answer: B.** **B.** State the 120-character limit, say the lock screen cuts the rest, and require the new time first.

**Why:** 'Keep it short' leaves Claude to guess what short means, and nothing says which fact must survive a cut. Anthropic's guidance is to be specific about the output format and constraints you want and to explain why a rule matters so Claude can apply it sensibly. Stating the 120-character limit, the lock screen reason, and that the new time comes first closes both failures in the eval.

**Exam tip:** Vague size words such as 'short' or 'concise' are a common cause of length gaps. Replace them with the real limit and its reason.

**Reference:** <https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/claude-prompting-best-practices>

**Option by option:**

- **A:** Wrong. max_tokens is a hard cutoff that ends the response mid-sentence with stop_reason max_tokens. Notices would still lose their ending, just inside the model call instead of on the screen.
- **B:** Correct. The guidance asks for specific output constraints and the reason behind them. A concrete limit, the motive, and an ordering rule that protects the critical fact address both parts of the eval finding.
- **C:** Wrong. Both phrases stay vague about the actual limit, and the second is a negative instruction. Claude still does not know that 120 characters is the hard boundary.
- **D:** Wrong. Placement is not the problem. The instruction is vague wherever it sits, because it never states the limit or which content matters most.

</details>

### Sample 5: Domain 8, Tools and MCP (multiple choice, medium)

*Skill: MCP Server Development and Integration*

A logistics company's developer maintains a Node.js MCP server that runs over the stdio transport. To trace shipment lookups, the developer adds console.log calls, which write to standard output. After the change, the client intermittently reports messages it cannot parse and the shipment tools stop responding. Nothing else changed. What is the most likely root cause?

- **A.** The trace lines go to stdout, which the stdio transport reserves for valid MCP messages.
- **B.** The client treats any output on stderr as an error and closes the server subprocess.
- **C.** Stdio servers have no logging channel, so trace output must be sent to an HTTP endpoint.
- **D.** The trace lines exceed a stdio message size limit and are split across several frames.

<details>
<summary>Show answer</summary>

**Correct answer: A.** **A.** The trace lines go to stdout, which the stdio transport reserves for valid MCP messages.

**Why:** In the stdio transport the client reads newline-delimited JSON-RPC messages from the server's stdout, and the specification says the server must not write anything else there. console.log in Node.js writes to stdout, so trace lines land between protocol messages and the client fails to parse them. Logs may go to stderr, which the client may capture, forward or ignore.

**Exam tip:** For stdio servers, stdout is the protocol channel and stderr is the log channel; console.log and print go to stdout by default.

**Reference:** <https://modelcontextprotocol.io/specification/2026-07-28/basic/transports/stdio>

**Option by option:**

- **A:** Correct. In the stdio binding the server must not write anything to stdout that is not a valid MCP message. Trace text interleaved with JSON-RPC lines corrupts the stream the client parses. Logging belongs on stderr.
- **B:** The specification says the client should not assume stderr output indicates an error, and stderr is the sanctioned logging channel. Here the logs went to stdout anyway, so stderr handling cannot explain the failure.
- **C:** The stdio binding explicitly allows the server to write UTF-8 log strings to stderr for informational, debug and error messages. No HTTP endpoint is needed; the fix is to move the logging to stderr.
- **D:** The stdio binding frames messages by newline, one JSON-RPC message per line; it defines no size-based framing. The symptom fits non-MCP text on stdout, which the specification forbids, not a size limit.

</details>

## CCDV-F practice exams

The author's own Udemy courses: **6 full practice exams, 70 questions each (420 questions)**, written from exam guide version 1.1 with the same domain weighting, and an explanation for every option. Links include the instructor referral code.

- English: [CCDV-F Claude Certified Developer Foundations practice exams](https://www.udemy.com/course/ccdv-f-claude-certified-developer-foundations-practice-exams/?referralCode=133BDAA97D14FCA992C1)
- French: [Examens blancs CCDV-F Claude Certified Developer (français)](https://www.udemy.com/course/examens-blancs-ccdv-f-claude-certified-developer-francais/?referralCode=4B3FC119AA032CBE625F)

<a href="https://www.udemy.com/course/ccdv-f-claude-certified-developer-foundations-practice-exams/?referralCode=133BDAA97D14FCA992C1"><img src="../assets/ccdv-f-practice-exams.jpg" alt="CCDV-F practice exams on Udemy: 6 practice exams, 420 questions, every answer explained" width="420"></a>

For a longer walkthrough with question-style analysis and FAQ, read the [CCDV-F exam guide on analystengineering.com](https://www.analystengineering.com/certifications/ccdv-f?utm_source=github&utm_medium=readme&utm_campaign=claude-certification-guide).

## Official sources

- CCDV-F exam page on the Anthropic Partner Academy (exam guide download and registration): <https://anthropic-partners.skilljar.com/claude-certified-developer-foundations-certification>
- Claude Certification Program on Pearson VUE: <https://www.pearsonvue.com/us/en/anthropic.html>
- Anthropic Partner Academy: <https://anthropic-partners.skilljar.com/>
- Claude Partner Network: <https://claude.com/partners>

The official guide also recommends Anthropic's documentation and engineering guidance for the Claude Developer Platform (Messages API, Claude Agent SDK, Claude Managed Agents), Claude Code (Skills, plugins, Rules files, hooks, subagents) and MCP, including the differences between first-party API and cloud-platform deployments, and building at least one tool-using agent with custom tools or an MCP server, structured outputs, prompt caching, a golden-set eval and deterministic guardrails.

---

Independent study guide by [Analyst Engineering](https://www.analystengineering.com/?utm_source=github&utm_medium=readme&utm_campaign=claude-certification-guide). Not affiliated with Anthropic or Pearson VUE. No real exam questions. Based on the official CCDV-F exam guide version 1.1. Licensed [CC BY 4.0](../LICENSE).

**Last reviewed: 2026-12-10**
