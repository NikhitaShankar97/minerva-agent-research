# Separating Agent Completion, Patch Correctness, and Evaluation Scope: A GPT-5.4 Coding-Agent Case Study

**Technical Report 001**  
**Date:** 2026-12-03  
**Status:** archival reproducibility and evaluation-integrity report

## Abstract

What should a benchmark report when a coding agent leaves behind a promising
patch but never reaches its submission step? MINERVA examines that question in
three real executions of GPT-5.4 on the same repository-level task, using a
pinned mini-SWE-agent environment and preserved run evidence. All three
executions were incomplete, meaning that the runner did not reach its required
terminal submission protocol. The first reached its turn limit with a nonempty
patch and received a post-hoc diagnostic reward of 0. The second entered a
parser loop after three provider responses were truncated at the output limit
and also exposed a subprocess guard-inheritance defect. The third produced a
substantial patch before a provider project-spend error. An independent,
post-hoc evaluation of that saved patch returned reward 1, with 60/60
fail-to-pass and 1,038/1,038 pass-to-pass tests, while six broader public-suite
documentation tests failed.

This report does not estimate GPT-5.4 reliability, present a completed
benchmark baseline, or propose a new attribution or stopping method. Its
contribution is narrower and practical: it separates agent completion,
candidate-patch correctness, evaluator scope, accounting completeness, and
provider or harness termination as distinct observables. The case shows why a
post-hoc patch grade cannot replace an agent-visible submission outcome, and
why a task-specific evaluator cannot automatically stand for broader
repository correctness. The evidence supports a public technical report or
reproducibility case study, not a novel algorithmic claim.

## 1. Introduction

The central reporting problem is easy to state: a coding agent can make a
useful change and still fail to complete the task. A provider may stop the
conversation after the patch is written. A runner may reject a malformed tool
call. A narrow evaluator may confirm the requested behavior while broader
repository tests still fail. Each event can be real at the same time, but a
single `success` or `failure` label hides the distinction.

I use a few terms in a deliberately operational sense. The **harness** is the
software around the model that manages prompts, tools, processes, parsing,
limits, retries, budgets, and submission. An **incomplete execution** is a run
that ends without reaching the runner's required terminal or submission
protocol, regardless of whether it has already produced a patch. **Post-hoc
grading** is an independent evaluation of a saved patch after the agent has
stopped; it says something about that artifact, not about what the agent knew
or whether it completed its workflow.

This distinction matters for long-horizon coding-agent research. Without it,
an empty patch caused by a harness failure can be reported like an ordinary
model error, or a strong intermediate patch can be counted as a completed
task. Cost can be misread in the same way: a local ledger may reconcile
provider usage even when the agent never submits, while a transmitted error
may leave billing uncertain.

MINERVA studies the issue through preserved evidence rather than a new
algorithm. I ran GPT-5.4 three times on the same `sqlite-utils` task and the
same frozen base revision in a pinned Linux container. The task, repository
base revision, model snapshot, runner version, and network arrangement were
the shared pinned substrate. Output-token ceilings and budget-guard
integration changed between attempts as the execution failures were
diagnosed; those changes are recorded explicitly below. I retained
trajectories, usage summaries, patches, guard events, run statuses, and
independent grading artifacts. I then separated what the agent could observe,
what the runner recorded, and what an independent verifier learned only after
the run.

The report asks:

1. Which execution, patch, evaluator, and accounting facts can be verified
   independently from a long-horizon agent run?
2. How can an incomplete run and a post-hoc patch grade be reported without
   turning one into the other?
3. What does one real task reveal about the limits of scalar benchmark
   outcomes?

The answers are intentionally narrow. This is one model snapshot, one task,
and three correlated attempts - not a reliability estimate. The main result is
a reporting lesson grounded in a real trace: a post-hoc diagnostic reward is
evidence about a saved patch, not evidence that the agent completed the task
or should have stopped.

## 2. Related work and scope

Recent work increasingly treats the harness and evaluator as part of an agent
system rather than invisible plumbing. *Trial by Trace* introduces a 95-task
benchmark over seven harness dimensions and separates Agent and Harness scores
using normalized traces, workspace evidence, and criterion-specific
attribution evidence [1]. It is the closest large-scale precedent for
separating model-visible events from execution and harness events.

*Which Agent Causes Task Failures and When?* defines a counterfactual decisive
error and evaluates automated attribution on logs from 127 multi-agent systems
[2]. The CDC-MAS framework adds causal inversion, Shapley attribution,
conditional-independence structure, and counterfactual reasoning for
multi-agent bottlenecks [3]. These papers make failure attribution an
algorithmic problem with formal interventions and nontrivial baselines; a new
descriptive taxonomy would not be a sufficient contribution.

*Done, But Still Working* replays coding-agent prefixes, scores intermediate
patches with hidden tests, and prices continuation decisions [4]. It directly
studies the difference between a patch that is good at an intermediate prefix
and an agent that actually stops and submits. *Agents Are Systems, Not Models*
uses repeated, factorial agent evaluations and reports incomplete runs as a
separate outcome [5]. *Identical Runs, Different Results* shows that run-to-run
variation can exceed pairing differences and that cache behavior can materially
change cost [6].

Evaluation validity is also an active research concern. *When Evaluators of AI
Agents Disagree* compares native state scoring, LLM judges, policy-aware
judges, boundary checks, and blinded human labels over 2,160 tau2-bench
episodes [7]. *When Agent Evaluation Becomes Unreliable* treats the oracle and
evaluation harness as software under test, using fault injection and
state-integrity invariants to expose score contamination [8]. ReproBoundary
independently recomputes paper-reproduction results and scores execution,
performance, efficiency, and safety across 423 runs [9]. *Engineering
Reliable Coding Agents* provides a broader evidence-ledger and quarantine
framework for timeouts, rate limits, malformed outputs, and infrastructure
failures [10].

MINERVA is narrower than these methods. It is not a new attribution algorithm,
evaluator, or stopping policy. It is an auditable case study of how the same
real workflow can produce separate facts about execution, artifacts,
evaluation scope, and accounting, and how those facts should be reported.

## 3. Experimental setup

### 3.1 Pinned task and runtime

I pinned the task, repository base revision, runner, model snapshot, and
network arrangement before the three runs. The output-token ceilings and
budget-guard integration were not constant: the first two runs used 4,096
output tokens, while the third used 8,192; the guard was absent from the first
run and introduced, then repaired, in later attempts. These were descriptive
diagnostic changes, not randomized treatments.

| Item | Pinned/shared value |
|---|---|
| Task | `sqlite-utils-safe-import-checkpoints` |
| Repository | `https://github.com/simonw/sqlite-utils` |
| Base commit | `8d74ffc93292c604d5827e2b44fffedca0c28c19` |
| Task snapshot | `0b9fabbb63b9104d678fe965e1632f2dd9eaa2ea` |
| Task-instruction SHA-256 | `2c6666efa9b5995cf2a2cb488641998b389345d3d24bd4c71cf3c5e21a1ca941` |
| Agent | mini-SWE-agent v2.4.6 |
| Runtime | Python 3.12 Linux Docker image |
| LiteLLM | 1.105.1 |
| Model | `openai/gpt-5.4-2026-03-05` |
| Reasoning | `medium` |
| Automatic retries/restarts | disabled |
| Agent networking | Docker bridge networking |
| Verifier networking | disabled; no credentials passed |

The agent worked in a clean, writable checkout. Reference solutions, hidden
tests, and evaluator files were not mounted into that workspace. The bridge
network was a documented reproduction deviation; the verifier itself ran with
network isolation.

### 3.2 Run protocol

These were descriptive attempts, not a randomized comparison. The first run
allowed 32 agent turns and 4,096 output tokens. The second allowed 96 turns
with the same output ceiling and an external pre-request budget guard. The
third allowed 96 turns and 8,192 output tokens after offline repairs to the
guard integration. Local cost limits were advisory controls, not provider-side
spending guarantees.

I preserved the original agent status. Saved patches were evaluated only
afterward in fresh verifier workspaces based on the frozen repository commit.
The agent did not receive diagnostic rewards, hidden-test results, reference
patches, or the broader-suite report.

### 3.3 Evaluation and accounting

To avoid collapsing different outcomes into one score, I report four
quantities separately:

1. **Agent completion:** whether the runner reached its required submission
   protocol.
2. **Task-specific patch quality:** post-hoc grading of the saved patch. Here
   **F2P** means fail-to-pass tests that should fail before the patch and pass
   after it; **P2P** means pass-to-pass tests that should remain passing.
3. **Broader repository behavior:** the public suite executed in the
   diagnostic verifier.
4. **Execution and accounting evidence:** provider usage fields, locally
   calculated cost, guard state, and terminal errors.

The local cost values are runner calculations from preserved token usage and
pricing fields, not provider invoices. Cached input is retained as a separate
category, and a transmitted request with uncertain accounting is not treated
as free.

## 4. Results

### 4.1 Three-run comparison

All three runs were incomplete. The tables use only preserved historical
measurements; the post-hoc grades are not agent-completion outcomes.

| Run | Turns / output ceiling | Calls | Local cost | Terminal status | Patch | Post-hoc evaluation |
|---|---:|---:|---:|---|---|---|
| 2026-12-02 21:08 | 32 / 4,096 | 32 | $1.626989 | `LimitsExceeded`; `INCOMPLETE` | Nonempty | Reward 0; F2P 43/60; P2P 1,037/1,038 |
| 2026-12-03 09:28 | 96 / 4,096 | 41 | $0.958507 reconciled | `RepeatedFormatError`; `INCOMPLETE` | Empty | Not started |
| 2026-12-03 10:45 | 96 / 8,192 | 54 | $2.079696 settled | `RateLimitError`; `INCOMPLETE` | Nonempty | Reward 1; F2P 60/60; P2P 1,038/1,038 |

The three local amounts sum to $4.665192. This is an artifact-level total,
not an account invoice. The third run included 53 settled requests and one
transmitted provider exception with uncertain billing.

### 4.2 First run: useful partial patch, no submission

The first execution did substantial work before its 32-call limit. It left a
nonempty patch, but never reached the runner's submission protocol. In a clean
diagnostic workspace, that patch received reward 0: 43 of 60 F2P tests and
1,037 of 1,038 P2P tests passed. The result records partial implementation
progress and one existing-regression failure; it does not turn the original
incomplete execution into a completed run.

### 4.3 Guarded 96-turn run: truncation and subprocess contamination

The second execution ended after 41 calls with `RepeatedFormatError` and no
patch. Three consecutive provider responses reached
`max_output_tokens=4096`. Their function-call argument JSON was cut off before
the closing structure, so the runner could not dispatch the calls and then
repeated the format error until its terminal threshold.

The same run inherited the budget guard's Python initialization into six
agent-launched Python or pytest subprocesses. Those calls failed with the
guard's `MINERVA_BUDGET_GUARD_INIT_FAILED` marker. The guard did not directly
cause the provider truncation, but it changed the tool environment visible to
the agent. This is therefore not a clean model-quality comparison.

The guard ledger nevertheless reconciled all 41 transmitted requests to
$0.958507. The first usage summary omitted nested usage records inside the
format-error objects and was initially marked uncertain; later offline
reconciliation restored the missing accounting without altering the historical
run or its classification.

### 4.4 Repaired 96-turn run: diagnostic patch success after external stop

The third execution used repaired process isolation and an 8,192-token output
ceiling. It produced a substantial patch, but after 54 calls the provider
returned `project_spend_limit_exceeded`. The runner stopped without restart;
the run remained `INCOMPLETE`.

The saved patch applied to a clean frozen-base checkout and passed all 60
task-specific F2P tests and all 1,038 P2P tests, producing post-hoc reward 1.
The broader public suite reported 1,054 passed, 6 failed, 16 skipped, and 2
deselected. The six failures were documentation coverage checks for the newly
added safe-import and invariant commands. The agent did not see these results;
its last recorded turns were still running tests and debugging streaming
behavior rather than submitting.

### 4.5 Evidence-to-claim provenance

The public report names evidence classes and run labels, not sensitive paths,
provider response IDs, credentials, hidden test contents, or private absolute
paths.

| Major claim in this report | Exact private artifact class | Public-safe evidence reported |
|---|---|---|
| Run status, call count, local cost, configuration, and classification | `run-result.json`, `preflight.json`, and `usage-summary.json` for each preserved run label | The comparison table and setup table |
| Agent-visible action sequence and termination cause | `output/trajectory.json`, agent stdout/stderr, and container-state metadata | The three run narratives; no raw prompts or response IDs |
| First diagnostic reward 0 | First-run saved patch plus isolated verifier `reward.json`, F2P/P2P reports, and diagnostic report | Reward 0; 43/60 F2P; 1,037/1,038 P2P |
| Third diagnostic reward 1 | Third-run saved patch plus isolated verifier `reward.json`, XML/CTRF reports, and diagnostic report | Reward 1; 60/60 F2P; 1,038/1,038 P2P |
| Six broader-suite failures | Third diagnostic verifier logs and broader test report | Aggregate counts and documentation-failure description only |
| Three truncations and parser loop | Guarded-run trajectory, response metadata, and format-failure diagnostic | `max_output_tokens=4096`, incomplete responses, and `RepeatedFormatError` |
| Six subprocess guard failures | Guarded-run trajectory and guard-integration diagnostic | Safe marker and count; no private environment data |
| Reconciled accounting and uncertain billing | Per-request usage summary and budget-guard ledger for each run | Local calculated/settled amounts and explicit uncertainty wording |
| No hidden evaluator leakage | Preflight mount manifest, launcher logs, and verifier isolation records | Statement that reference/evaluator materials were not mounted into the agent |

The artifacts named above remain private evidence. This table maps claims to
evidence; it does not release the artifacts themselves.

## 5. Analysis

### 5.1 Completion is not patch correctness

Completion is a protocol fact, not a code-quality judgment. The runner only
counts a completed run when the agent reaches its required terminal action. A
saved patch is an intermediate artifact. The first and third runs had nonempty
patches but no completed submission; the second had no patch. A post-hoc
verifier can say whether a patch satisfies a chosen test slice, but it cannot
change what the agent observed or whether the workflow completed.

### 5.2 Task-specific and broader correctness are different constructs

Two evaluators can both be correct while answering different questions. The
task-specific verifier measured the required safe-import behavior and
preservation of existing pass-to-pass behavior. The broader suite measured
documentation coverage and other repository behavior. The third patch's
reward 1 is accurate for its declared F2P/P2P slice, while the six broader
failures are accurate for a different slice. Neither score invalidates the
other.

### 5.3 Harness failures are evidence, not automatically model failures

The second run's output truncation and inherited guard failures belong to the
execution system. Calling the resulting empty patch an ordinary model failure
would overstate what the evidence shows. At the same time, the harness defect
does not prove that the model would have succeeded under a corrected
configuration. The defensible label is an incomplete, confounded execution.

### 5.4 Accounting completeness is a separate validity axis

The guarded runs show why usage must be tracked at the provider boundary and
why nested error responses matter. The corrected local ledger reconciled every
request in the second run and separately retained the third run's uncertain
transmitted exception. That improves auditability, but it does not establish
provider billing or task success.

## 6. Threats to validity

1. **Small and correlated sample.** There are three attempts on one task with
   one model snapshot. No reliability or significance estimate is possible.
2. **Configuration changes.** The third run used 8,192 output tokens while the
   first two used 4,096. The runs cannot be pooled as a controlled turn-budget
   comparison.
3. **External censoring.** Turn limits, provider project limits, and parser
   failures determined terminal states. These are not randomized treatments.
4. **Network asymmetry.** The agent used bridge networking and the verifier
   used network isolation. This was retained for faithful reproduction of the
   recorded setup but limits environmental equivalence.
5. **Evaluator scope.** F2P/P2P results cover the official task slice, not all
   repository requirements. The broader six failures do not by themselves
   prove an invalid evaluator.
6. **Post-hoc grading.** The agent never saw reference solutions, hidden
   tests, diagnostic rewards, or broader-suite results. Diagnostic grades
   cannot be used as online evidence.
7. **Cost measurement.** Costs are local calculations from preserved usage and
   pricing fields. They are not independently verified provider invoices.
8. **Artifact access.** Raw traces, patches, hidden materials, and some
   runner artifacts remain private. A public reader cannot rerun every claim
   without equivalent access and licensing.

## 7. Artifact availability and release boundary

The public documentation package contains the audited narrative, results,
reproducibility notes, portfolio summary, release audit, license, and notice.
The raw run directories, trajectories, patches, guard ledgers, Docker images,
hidden tests, reference solutions, evaluator internals, credentials, and
provider-specific response identifiers remain private.

This boundary is intentional. Some materials contain sensitive operational
metadata; some are benchmark-hidden or reference artifacts; and redistribution
rights are not uniform. Accordingly, this report is auditable against a
preserved private evidence set but should not be described as a fully
self-contained reproduction package. The public release exposes no hidden
tests, reference patch, credentials, or raw model transcript.

## 8. Discussion

MINERVA's narrowest defensible contribution is methodological: a real
long-horizon coding-agent record should report completion, artifact quality,
evaluator scope, accounting status, and harness/provider termination as
separate axes. The three-run case makes that requirement concrete without
claiming a new taxonomy or algorithm.

This framing is consistent with, but narrower than, Trial by Trace's explicit
Agent/Harness evidence model, Who&When and CDC-MAS's causal attribution
methods, Done's replay-based anytime evaluation, and recent evaluator-
integrity studies. MINERVA should therefore be positioned as an
evidence-preserving case study and negative-results record, not as a competing
method.

The rejected MINERVA directions reinforce the same conclusion. Joint
optimization collapsed under a stronger factorized dynamic-programming
baseline; dependency-aware reuse matched its small exact oracle;
witness-preserving abstraction did not beat dependency closure; and
risk-budgeted recovery and verification-aware stopping overlapped existing
methods. These are useful negative findings, but they do not combine into a
new contribution.

## 9. Conclusion

This report presents three incomplete GPT-5.4 executions of one pinned coding
task and the independent evidence attached to them. The main result is not a
model ranking or success rate. It is a distinction that the records make
concrete: execution completion, post-hoc patch correctness, evaluator scope,
accounting completeness, and provider or harness termination are separate
facts, and they can disagree.

The third patch's task-specific reward 1 is worth preserving as diagnostic
evidence, but it does not make the originating run complete and does not erase
the six broader public-suite failures. The evidence supports a transparent
technical report or reproducibility case study. It does not support a novel
failure-attribution method, a general reliability claim, or another paid
experiment.

## References

1. [Trial by Trace: Benchmarking AI Agent Harnesses for Reliability and Failure Attribution](https://arxiv.org/html/2610.32285v1), Zhiyong Cao et al., arXiv v1 submitted 2026-10-23.
2. [Which Agent Causes Task Failures and When? On Automated Failure Attribution of LLM Multi-Agent Systems](https://arxiv.org/html/2505.00212v3), Shaokun Zhang et al., arXiv v3 dated 2025-06-02.
3. [Automatic Failure Attribution and Critical Step Prediction Method for Multi-Agent Systems Based on Causal Inference](https://arxiv.org/html/2509.08682v1), Guoqing Ma, Jia Zhu, Hanghui Guo, Weijie Shi, Jiawei Shen, Jingjiang Liu, and Yidan Liang, arXiv v1 submitted 2025-09-10.
4. [Done, But Still Working: Anytime Evaluation of When Coding Agents Should Stop](https://arxiv.org/html/2611.22901v1), Zerui Yang et al., arXiv v1 submitted 2026-11-17.
5. [Agents Are Systems, Not Models: Rethinking Agentic Evaluation](https://arxiv.org/html/2610.01618v2), Luis Wiedmann, Leander Girrbach, Cordelia Schmid, and Zeynep Akata, arXiv v2 revised 2026-12-01.
6. [Identical Runs, Different Results: Benchmarking AI Coding Agents on Open-Weight Models](https://arxiv.org/html/2609.33812v1), Eduardo Ariño de la Rubia and Szilard Pafka, arXiv v1 dated 2026-09-27.
7. [When Evaluators of AI Agents Disagree: An Empirical Study of Native Scoring, LLM Judges, and Commit-Boundary Checks on tau2-bench](https://arxiv.org/html/2611.14581v1), Sungbin Im, arXiv v1 submitted 2026-11-10.
8. [When Agent Evaluation Becomes Unreliable: An Empirical Study of Oracle Failures and Configuration-Dependent Measurement in an LLM Agent Benchmark](https://arxiv.org/html/2610.16067v3), Junjie Chen, arXiv v3 dated 2026-11-26.
9. [ReproBoundary: How Reliably Can Coding Agents Reproduce AI Research Papers?](https://arxiv.org/html/2612.03381v1), Suping Sun, Yelin Chen, Fanjin Zhang, Shu Zhao, Jie Tang, and Juanzi Li, arXiv v1 submitted 2026-12-02.
10. [Engineering Reliable Coding Agents: Evaluating and Operating the System Around the Model](https://arxiv.org/html/2608.13867v1), Stephanie Jarmak, arXiv v1 submitted 2026-08-14.
11. [mini-SWE-agent](https://github.com/SWE-agent/mini-swe-agent), pinned runner used by MINERVA.
12. [SWE-bench](https://www.swebench.com/), benchmark context.
