# MINERVA

## Reproducible evaluation of long-horizon coding agents

MINERVA is an evidence-first case study of AI-agent execution under real
correctness, submission, cost-accounting, and infrastructure constraints. It
uses mini-SWE-agent with GPT-5.4 on a fixed DeepSWE-style software-engineering
task, then separates the live trajectory from independent post-hoc patch
evaluation.

This release is intentionally documentation-only. It does not bundle raw
trajectories, candidate patches, hidden tests, reference solutions, verifier
images, credentials, or provider response identifiers.

## Main result

Three live attempts were made on the same task. None was a completed agent
baseline:

| Attempt | Agent outcome | Patch | Independent evidence |
|---|---|---|---|
| A | `LimitsExceeded`; `INCOMPLETE` | Nonempty | Diagnostic reward 0; F2P 43/60, P2P 1,037/1,038 |
| B | `RepeatedFormatError`; `INCOMPLETE` | Empty | No grader run |
| C | Provider project-spend stop; `INCOMPLETE` | Nonempty | Diagnostic reward **1**; F2P **60/60**, P2P **1,038/1,038**; six broader documentation tests failed |

The reward-1 result is a post-hoc diagnostic grade of the saved patch. It is
not an end-to-end agent success: the originating run did not submit, was
stopped by the provider spending limit, and remained `INCOMPLETE`. The broader
public suite reported 1,054 passed, 6 failed, 16 skipped, and 2 deselected; the
six failures concerned documentation coverage for the new commands.

## Research question

How should an agent evaluation distinguish:

- an agent that actually submits a completed task;
- a patch that would pass a task-specific verifier if graded later;
- broader repository regressions;
- complete, uncertain, or missing provider usage; and
- model behavior versus provider, launcher, and runtime interruption?

MINERVA's answer is procedural rather than algorithmic: preserve the complete
trajectory and usage evidence, grade patches in a fresh isolated checkout, and
never convert a post-hoc score into a claim about the agent's online decision.

## Architecture

```text
task-only agent workspace
          |
          v
mini-SWE-agent v2.4.6 + GPT-5.4 Responses integration
          |
          +--> trajectory, tool calls, usage/cache/reasoning fields, stop status
          |
          v
candidate patch
          |
          v
fresh frozen-base checkout --> independent verifier (network disabled)
                                      |
                                      +--> reward and aggregate test reports
```

The live agent used Docker bridge networking as a documented reproduction
deviation. The verifier used network isolation and received no credentials.
The agent never received the reference solution, hidden evaluator output,
diagnostic reward, or broader-suite failure report.

## What the release contains

- [RESULTS.md](RESULTS.md) — audited results and interpretation.
- [REPRODUCIBILITY.md](REPRODUCIBILITY.md) — what can and cannot be
  reproduced from public materials.
- [PORTFOLIO.md](PORTFOLIO.md) — concise project description and resume
  framing.
- [RELEASE_AUDIT.md](RELEASE_AUDIT.md) — privacy, licensing, provenance, and
  release-scope audit.
- [LICENSE.md](LICENSE.md) and [NOTICE.md](NOTICE.md) — CC BY 4.0 license and
  attribution notice for the original documentation in this directory.

## Negative findings

The project also records disciplined negative results:

- joint workflow/context optimization matched an equally informed factorized
  dynamic program in all 20 small scenarios;
- a cache-aware oracle gap was explained by standard online policies and
  hindsight information;
- witness-preserving trajectory abstraction was 0.83% larger than strong
  dependency slicing after certificate overhead, with no predicate-preservation
  advantage; and
- risk-budgeted recovery and verification-aware stopping overlapped direct
  prior work and were closed without claiming novelty.

These findings are not presented as rejected algorithms or as new methods.

## Upstream references

- [mini-SWE-agent](https://github.com/SWE-agent/mini-swe-agent)
- [SWE-bench](https://www.swebench.com/)
- [DeepSWE](https://github.com/datacurve-ai/deep-swe)
- [sqlite-utils](https://github.com/simonw/sqlite-utils)
- [Done, But Still Working](https://arxiv.org/abs/2611.22901)
- [Continue or Restart?](https://arxiv.org/abs/2610.35971)

## Release status

The documentation-only package is ready for publication review under CC BY 4.0.
Source code remains private, and raw trajectories, patches, benchmark-derived
materials, and evaluator assets remain excluded. See
[RELEASE_AUDIT.md](RELEASE_AUDIT.md).



## Technical Report 001

[Read the Markdown report](reports/minerva_technical_report_001.md) · [Download the PDF report](reports/minerva_technical_report_001.pdf)

This is an independent technical case study, not a peer-reviewed publication. It separates agent completion, post-hoc patch correctness, broader test-suite scope, and execution-cost accounting in one GPT-5.4 coding-agent task.
