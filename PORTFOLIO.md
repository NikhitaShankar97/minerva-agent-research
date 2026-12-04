# MINERVA — Portfolio Description

## Short description

Built an evidence-first AI-agent evaluation platform around mini-SWE-agent,
GPT-5.4, Python, Docker, and independent DeepSWE grading. The project tracked
tool calls, trajectories, cached and uncached usage, reasoning tokens, local
cost settlement, interruption state, and candidate patches. It then used clean
checkouts and a network-disabled verifier to distinguish agent completion from
post-hoc patch correctness. Several proposed optimization and stopping ideas
were closed through deterministic falsification or prior-art review rather than
reported as novel algorithms.

## Three resume bullets

- Engineered a reproducible GPT-5.4 / mini-SWE-agent v2.4.6 evaluation path in
  Python 3.12 and Docker, preserving 127 model calls across three incomplete
  attempts with request-level input/cache/output/reasoning accounting and
  explicit fail-closed interruption classification.

- Built an independent DeepSWE diagnostic workflow using fresh frozen-base
  checkouts and network-disabled grading; separated task-specific patch scores
  from agent submission, broader public-suite regressions, provider limits, and
  harness failures, including a 60/60 F2P and 1,038/1,038 P2P diagnostic result
  that remained an incomplete agent run.

- Designed deterministic falsification studies for cost-efficient agents,
  showing 20/20 factorized-DP agreement with joint enumeration and no advantage
  for witness certificates over strong dependency slicing; closed weak novelty
  claims using reproducibility evidence and prior-art analysis.

## Skills and tools

Python · PowerShell · Docker · mini-SWE-agent · LiteLLM · OpenAI Responses
integration · JSON/JSONL telemetry · deterministic fixtures · independent
evaluation · cost accounting · experiment provenance · research triage

## Accurate interview framing

The strongest story is not “the agent solved the benchmark.” It is:

> I built the measurement and isolation needed to tell when a coding-agent
> result is incomplete, externally censored, diagnostically correct, or
> broader-suite incomplete—and preserved enough evidence to make those claims
> auditable.

## Claims to avoid

- solved DeepSWE end to end;
- achieved a general GPT-5.4 success rate;
- reduced production inference cost;
- created a novel compression, cache, recovery, or stopping algorithm; or
- treated the post-hoc reward as an online signal.

