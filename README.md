# Ant Newman

CEO, Tortoise AI | 20 years getting AI into production

I build AI for environments where failure is not an option: defence, nuclear, aviation, and now live sports broadcasting.

When the frameworks I need don't exist, I build them open source.

---

## Frameworks

**[ARMM (Agent Readiness Maturity Model)](https://tortoiseai.co.uk/armm)**  
Assessing organisational readiness to deploy AI agents in production.  
Four dimensions. Five levels. Weakest-link principle. CC BY 4.0.

**Decision Latency Framework** *(coming 2026)*  
A scoring methodology for knowing how much time a decision should take.

---

## Open Source Projects

**[pda-platform](https://github.com/antnewman/pda-platform)**  
Open infrastructure for AI-enabled project delivery. Universal PM data parser, MCP servers for Claude integration, AI reliability tooling. MIT.

**[agent-task-planning](https://pypi.org/project/agent-task-planning/)**  
AI reliability framework with confidence extraction and outlier mining. Multi-provider. Production guardrails. MIT.

**[pm-data-tools](https://pypi.org/project/pm-data-tools/)**  
Universal parser for project management data. 8 formats + NISTA. MIT.

**[ARMM Assessment Tool](https://tortoiseai.co.uk/armm)**  
Interactive self-assessment across 251 criteria. AGPL-3.0.

**[Universal Dashboard Specification](https://github.com/Tortoise-AI/uds)**  
Vendor-neutral declarative format for AI-native analytical dashboards. Apache 2.0.

---

## Open source contributions

### AI evaluation tooling

**[inspect_ai](https://github.com/UKGovernmentBEIS/inspect_ai)** — the UK AI Safety Institute's LLM evaluation framework.

Merged:

- [Atomic log file writes](https://github.com/UKGovernmentBEIS/inspect_ai/pull/3950) — eval logs no longer corrupt when a run fills the disk or is interrupted mid-write.
- [`aggregate(key, agg=...)` metric factory](https://github.com/UKGovernmentBEIS/inspect_ai/pull/3850) — per-key aggregation for metrics computed over grouped samples.
- [Distinguish `math()` answer-extraction failures from wrong answers via `Score.reason`](https://github.com/UKGovernmentBEIS/inspect_ai/pull/4091) — an unparseable answer and an incorrect one used to score identically.
- [Warn when task arguments are entirely unconsumed](https://github.com/UKGovernmentBEIS/inspect_ai/pull/4224) — surfaces silently ignored arguments instead of running an evaluation that quietly differs from the one asked for.
- [Correct the documented `math()` scoring outcomes](https://github.com/UKGovernmentBEIS/inspect_ai/pull/5320) — the reference and Scoring Policy pages both said a malformed answer raises a scoring error, when it returns `INCORRECT` with a reason.
- [Fix the MMLU CLI command on the Evals page](https://github.com/UKGovernmentBEIS/inspect_ai/pull/3852).

**[inspect_evals](https://github.com/UKGovernmentBEIS/inspect_evals)** — the companion suite of published evaluations.

Merged:

- [Flag model roles that can silently fall back to the model under evaluation](https://github.com/UKGovernmentBEIS/inspect_evals/pull/2321) — a lint check for graders that, left unconfigured, end up grading their own output.
- [Fix a `UnicodeDecodeError` that stops the lint tool running on Windows](https://github.com/UKGovernmentBEIS/inspect_evals/pull/2322).

In review:

- [Make the grader configurable via the grader model role](https://github.com/UKGovernmentBEIS/inspect_evals/pull/2172) across agieval, math and frontierscience.

**[inspect_scout](https://github.com/meridianlabs-ai/inspect_scout)** — in-depth analysis of AI agent transcripts.

Merged:

- [Scan resume no longer crashes when restoring from eval logs](https://github.com/meridianlabs-ai/inspect_scout/pull/979) — `transcripts_from_snapshot()` is `async` but called a synchronous indexer, which nested `asyncio.run()` inside the running loop; the nested run drained handles the outer iteration had already counted, killing the loop it was resuming on. Fixes [#912](https://github.com/meridianlabs-ai/inspect_scout/issues/912).
- [Collect concurrent scan reads with `tg_collect`](https://github.com/meridianlabs-ai/inspect_scout/pull/587) — moves the remaining `asyncio.gather` call sites onto the project's structured-concurrency helper, closing a path where a cancelled read could silently truncate the results.
- [`messages=["all"]` and `events=["all"]` scanned nothing instead of everything](https://github.com/meridianlabs-ai/inspect_scout/pull/660) — `"all"` means everything only as a bare filter, so inside a list it reached selection and was matched against role and event names, matching none. It passed validation and raised nothing, so the run was indistinguishable from a correct one.
- [Say what to write when a filter is given as a bare string](https://github.com/meridianlabs-ai/inspect_scout/pull/654) — a string is iterable, so `messages="assistant"` was read as its characters: the error listed the word's own letters as invalid while naming `assistant` on the same line as allowed.

In review:

- [Keep adaptive connections when the scan is certainly single-process](https://github.com/meridianlabs-ai/inspect_scout/pull/622) — `max_connections` was stamped even when nothing could contend for them, putting adaptive sizing out of reach.
- [Opening an eval-log reader no longer kills the event loop](https://github.com/meridianlabs-ai/inspect_scout/pull/997) — the same nested-loop fault on a cache miss in `EvalLogTranscriptsView.connect()`, resolved with the async indexer the fix above introduced. Fixes [#987](https://github.com/meridianlabs-ai/inspect_scout/issues/987).

**[logic-md](https://github.com/SingularityAI-Dev/logic-md)** — a declarative, framework-agnostic format for specifying how an agent thinks.

Merged:

- [A public-sector risk-register assurance worked example](https://github.com/SingularityAI-Dev/logic-md/pull/45) — the format applied end to end to a real assurance workflow.
- [Benchmark scaffold and calibrated assertions](https://github.com/SingularityAI-Dev/logic-md/pull/53) — `npm run bench` over a `__perf__` harness, with three assertions calibrated against measured baselines.
- [Semantic canaries on compiled prompt output](https://github.com/SingularityAI-Dev/logic-md/pull/54) — pins what the compiler emits, not merely that it runs.
- [Repository governance](https://github.com/SingularityAI-Dev/logic-md/pull/9) — code of conduct, issue and pull-request templates, Dependabot, and Actions pinned to commit SHAs.
- Test fixtures covering [imports, parallel execution and the visual builder](https://github.com/SingularityAI-Dev/logic-md/pull/5), their [invalid-case counterparts](https://github.com/SingularityAI-Dev/logic-md/pull/19), and [full parsed expected output](https://github.com/SingularityAI-Dev/logic-md/pull/6) in place of a kitchen-sink note.

### Python and ML ecosystem

**[pytest](https://github.com/pytest-dev/pytest)** — the Python testing framework.

Merged:

- [Do not fail on undecodable subprocess output](https://github.com/pytest-dev/pytest/pull/14963) — `Pytester.run()` read captured output as strict UTF-8, so a child process writing anything else took the whole run down with it, exit code included. Addresses [#7623](https://github.com/pytest-dev/pytest/issues/7623), open since 2020; it stops the crash without making the output decode correctly, so the issue stays open.

**[huggingface/datasets](https://github.com/huggingface/datasets)** — the dataset library behind the Hugging Face Hub.

In review:

- [Close the Arrow writer when `finalize()` fails](https://github.com/huggingface/datasets/pull/8558) — a writer left open meant Windows cleanup raised from inside a `finally`, replacing the real error with a file-lock one. Fixes [#6917](https://github.com/huggingface/datasets/issues/6917).
- [Do not rebuild a finalized `ArrowWriter`](https://github.com/huggingface/datasets/pull/8642) — `finalize()` clears `pa_writer` before closing the stream, so a close that raises leaves the writer indistinguishable from one never built and the next call rebuilds onto a closed stream. Companion to the above, which fixes the builder call sites; this fixes the writer itself.

---

## Published Work

**[Verified Autonomy: A Field Guide to Engineering Trust in AI Systems](https://doi.org/10.5281/zenodo.19096229)** (May 2026)  
A field guide for engineering trust into production AI systems, covering calibration, conformal prediction, audit trails, and constrained autonomy. Ant Newman, Shanti Greene, Malia Hosseini, Philip Kitchener, Rainier Potgieter, Hadley Christoffels. Companion repo: [verified-autonomy](https://github.com/antnewman/verified-autonomy).  
CC BY 4.0 (content), MIT (code).

**[Module-Level versus Chain-Level Stabilisation in Multiparameter Persistence](https://doi.org/10.5281/zenodo.18894819)** (Mar 2026)  
Proves that module-level and chain-level ε-pruning are not equivalent, separating Bjerkevik's pruning of persistence modules from chain-level pruning of the M-invariant of spectral systems. Ant Newman.  
CC BY 4.0.

**[From Policy to Practice: An Open Framework for AI-Ready Project Delivery](https://doi.org/10.5281/zenodo.18711384)** (Feb 2026)  
An open framework for AI-ready project delivery. Ant Newman. Companion repo: [Project-Delivery-Toolkit](https://github.com/Tortoise-AI/Project-Delivery-Toolkit). Also on [SSRN](https://papers.ssrn.com/sol3/papers.cfm?abstract_id=6362778).  
CC BY 4.0.

**[Agent Readiness Maturity Model (ARMM) Framework v1.1](https://doi.org/10.5281/zenodo.18775086)** (Jan 2026)  
A maturity model that scores whether an organisation is ready to deploy AI agents in production, applying a weakest-link rule across four dimensions and five levels. Ant Newman. Interactive tool: [tortoiseai.co.uk/armm](https://tortoiseai.co.uk/armm).  
CC BY 4.0.

**[The Sharon Instability Theorem: Generic Instability of the M-Invariant](https://doi.org/10.5281/zenodo.18777394)** (Dec 2025)  
Proves the M-invariant in multiparameter persistence is generically unstable, resolving an open question in the field. Ant Newman. Companion repo: [sharon-instability](https://github.com/Tortoise-AI/sharon-instability). Also on [SSRN](https://papers.ssrn.com/sol3/papers.cfm?abstract_id=6362819).  
CC BY 4.0.

**[Closing the Gap: A Practical Framework for Implementing Data Analytics and AI into the Built Environment](https://doi.org/10.5281/zenodo.18679716)** (Jun 2025)  
A green paper on embedding AI and data analytics in major government and infrastructure projects, setting out target states, 90-day starter actions and 12-month milestones. Project Data Analytics Task Force, with Ant Newman, Donnie MacNicol, Nermeen Latif, Richard Morgan and Jonah Froggatt.  
CC BY 4.0.

Also indexed at [ORCID](https://orcid.org/0000-0002-8612-3647) · [Google Scholar](https://scholar.google.com/citations?hl=en&user=c4geXOsAAAAJ) · [ResearchGate](https://www.researchgate.net/profile/Ant-Newman-2) · [SSRN](https://papers.ssrn.com/sol3/cf_dev/AbsByAuth.cfm?per_id=10629936) · [Academia](https://ucl.academia.edu/AntNewman).

---

## Writing

I publish on AI deployment, decision-making under complexity, and what production-grade reliability actually requires. I also write Radical Productivity, a weekly Substack on productivity systems and inclusion.

[Radical Productivity](https://antnewman.substack.com) · [LinkedIn](https://linkedin.com/in/ant-newman) · [tortoiseai.co.uk/insights](https://tortoiseai.co.uk/insights)

---

## Contact

antjsnewman@outlook.com  
[tortoiseai.co.uk](https://tortoiseai.co.uk)
