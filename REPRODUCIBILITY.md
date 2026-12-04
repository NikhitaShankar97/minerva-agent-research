# MINERVA — Reproducibility Guide

## Reproduction boundary

This public package reproduces the **reported conclusions and methodology**;
it is not a self-contained rerunnable DeepSWE benchmark. The live agent runs
required provider credentials and the original task/evaluator environment.
Those materials are intentionally not included here.

No command below makes a model request. No command below runs the agent or the
official verifier.

## Publicly reproducible inspection

With the original repository checkout and its preserved evidence archive, read
the immutable metadata files:

```powershell
Get-Content research/reproduction/mini_swe_baseline/runs/<run-id>/run-result.json
Get-Content research/reproduction/mini_swe_baseline/runs/<run-id>/usage-summary.json
Get-Content research/reproduction/mini_swe_baseline/runs/<run-id>/output/trajectory.json
```

The three run identifiers used by the case study are:

```text
deepswe-gpt54-20261202-210852529
deepswe-gpt54-20261203-092840968
deepswe-gpt54-20261203-104509697
```

Use copies or a read-only archive. Do not reset, clean, or overwrite historical
run directories.

## Offline trajectory-abstraction result

The deterministic abstraction experiment is the only included-style experiment
that can be rerun without a provider:

```powershell
node research/reproduction/mini_swe_baseline/trajectory_abstraction_001/test_experiment.js
node research/reproduction/mini_swe_baseline/trajectory_abstraction_001/run_experiment.js
```

Expected preserved result: 34 applicable cases; M1 dependency closure mean
49,841 bytes; M2 witness abstraction mean 50,253 bytes; both 34/34 predicate
preservation; zero false-safe and false-unsafe decisions. These are local
representation and validation measurements, not provider-token or dollar
savings.

## Rebuilding the agent environment

The original experiments used the following pinned environment description:

| Component | Version/configuration |
|---|---|
| mini-SWE-agent | 2.4.6 |
| Python | 3.12 in Linux Docker |
| LiteLLM | 1.105.1 |
| Model | `openai/gpt-5.4-2026-03-05` |
| Reasoning | `medium` |
| Task base | `8d74ffc93292c604d5827e2b44fffedca0c28c19` |

The actual image digest, provider project settings, and credentials are not
part of this package. Reproduction must obtain the upstream runner and task
materials independently, verify their licenses, and use a fresh disposable
workspace.

## Independent evaluation contract

The diagnostic procedure used a candidate patch and a clean checkout of the
frozen base. The verifier ran in a network-disabled Linux/AMD64 container with
no API credentials. The agent never saw the reference solution, hidden tests,
diagnostic output, or broader-suite failures.

The public release does not provide the verifier image, hidden tests, reference
patches, or raw grading logs. A future public replication must use an
authorized release of those materials and must report any version, network,
container, or evaluator deviation.

## Accounting requirements

A faithful reproduction must preserve, per request:

- input tokens and cached-input tokens separately;
- output and reasoning tokens where supplied;
- request status and provider exceptions;
- reservation, settlement, and uncertainty state;
- retries or auxiliary calls;
- trajectory, tool calls, elapsed time, and final agent status.

Missing usage must remain unknown. A local cost estimate must not be presented
as an account invoice or provider-side hard limit.

## Why the original results are not directly rerunnable here

- The live runs depended on paid model access and the provider's project
  spending state at the time.
- The DeepSWE verifier contains benchmark-derived materials that are not safe
  to redistribute in this documentation bundle.
- The original run artifacts may contain detailed prompts, tool output, and
  environment information requiring privacy review.
- The root MINERVA prototype has no explicit repository license in the current
  checkout.

These are release boundaries, not claims that the experiments are impossible
to reproduce under an authorized, separately provisioned environment.

