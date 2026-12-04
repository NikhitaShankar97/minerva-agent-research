# MINERVA — Audited Results

## Frozen configuration

All three attempts used:

- task: `sqlite-utils-safe-import-checkpoints`;
- base commit: `8d74ffc93292c604d5827e2b44fffedca0c28c19`;
- mini-SWE-agent v2.4.6;
- Python 3.12 Linux container;
- LiteLLM 1.105.1;
- model: `openai/gpt-5.4-2026-03-05`;
- reasoning effort: `medium`;
- automatic restart disabled.

The first two attempts used a 4,096-token output ceiling. The repaired third
attempt used 8,192. That change is reported explicitly; the runs are not a
controlled model comparison.

## Three live attempts

| Attempt | Step ceiling | Calls | Local recorded/reconciled cost | Usage/accounting | Final status | Classification | Patch |
|---|---:|---:|---:|---|---|---|---|
| A — 2026-12-02 | 32 | 32 | `$1.626989` | Complete | `LimitsExceeded` | `INCOMPLETE` | Nonempty |
| B — 2026-12-03 | 96 | 41 | `$0.958507` | Original aggregation uncertain; later offline reconciliation included nested records | `RepeatedFormatError` | `INCOMPLETE` | Empty |
| C — 2026-12-03 | 96 | 54 | `$2.079696` settled | 53 settled; one transmitted uncertain provider exception | `RateLimitError` / project spend stop | `INCOMPLETE` | Nonempty |

The artifact-level total is `$4.665192`. It is not an account invoice. The
third run's uncertain request is retained as uncertain rather than treated as
free or as a confirmed provider charge.

## Independent diagnostic grading

### Attempt A

The saved patch applied to a clean frozen-base checkout. The network-disabled
diagnostic verifier returned:

```text
reward: 0
F2P: 43/60
P2P: 1037/1038
```

The principal failures were missing safe bulk APIs and an undefined CSV helper,
plus one existing count-maintenance regression. The live run itself remained
`INCOMPLETE` and was never reclassified.

### Attempt B

No grader was started. Three consecutive responses reached the 4,096-token
output ceiling, leaving malformed JSON function-call arguments and causing
`RepeatedFormatError`. A globally inherited budget-guard initialization also
caused six agent-launched Python/pytest subprocesses to fail. The patch was
empty.

### Attempt C

The saved patch applied to a clean frozen-base checkout. The task-specific
diagnostic verifier returned:

```text
reward: 1
F2P: 60/60
P2P: 1038/1038
```

The broader public suite reported:

```text
1054 passed, 6 failed, 16 skipped, 2 deselected
```

The six failures were documentation coverage for the new safe-import and
invariant commands. This means the candidate demonstrated strong progress on
the task-specific verifier, but the original agent run was not complete and
the patch was not fully clean under the broader suite.

## Accounting distinctions

| Attempt | Input tokens | Cached input | Output | Reasoning | Interpretation |
|---|---:|---:|---:|---:|---|
| A | 2,300,294 | 2,044,416 | 31,746 | 12,354 | 32 complete usage records |
| B | 1,142,641 | 1,063,936 | 16,528 | 12,547 | 38 ordinary raw rows plus three nested records recovered offline |
| C | 4,571,682 | 4,409,344 | 38,101 | 11,680 | 53 settled rows plus one uncertain transmitted request |

Cached-input fields remain separate from uncached input. Missing or uncertain
usage is not zero usage. A local reservation is not proof of provider billing.

## Scientific interpretation

The experiments support an evaluation-integrity case study, not a new
optimization method or reliability estimate. In particular:

1. Submission success and patch correctness are different outcomes.
2. A diagnostic reward assigned after interruption is not an agent-visible
   stopping signal.
3. Task-specific F2P/P2P counts do not replace broader regression checks.
4. Provider limits, parser truncation, subprocess setup, and accounting defects
   must be reported separately from model quality.

## Negative research findings

### Joint workflow/context optimization

An equally informed factorized dynamic program matched exhaustive joint
enumeration in 20/20 small scenarios, using 40 primitive operations instead of
648. The observed result did not support a novel joint-optimization claim.

### Cache-aware orchestration

The integrated policy averaged `$0.05290750` in a deterministic modeled-cost
simulation versus `$0.04708875` for a hindsight oracle, a 12.357% gap. Seven
gaps were matched by ordinary online policies; the remaining case required
future information unavailable to a deployable policy. This was classified
engineering-only.

### Trajectory abstraction

Across 34 applicable offline cases, dependency closure and witness abstraction
both preserved all declared predicates with zero false-safe and false-unsafe
decisions. Mean representation sizes were 49,841 bytes and 50,253 bytes,
respectively; the certificate method was 0.83% larger and slower. It did not
beat the strong baseline.

### Recovery and stopping

The risk-budgeted recovery and verification-aware stopping proposals were
closed by prior-art audits. The preserved DeepSWE evidence is a motivating
measurement case, not proof of an unresolved algorithmic gap.

## What is not claimed

- No completed DeepSWE baseline.
- No GPT-5.4 success rate.
- No production or provider-billed cost reduction.
- No novel context, cache, recovery, or stopping algorithm.
- No statistical reliability result from three correlated attempts.

See [REPRODUCIBILITY.md](REPRODUCIBILITY.md) for the safe reproduction
boundary and [RELEASE_AUDIT.md](RELEASE_AUDIT.md) for release exclusions.

