# MINERVA — Public Release Audit

**Audit date:** 2026-12-03  
**Scope:** the five original release documents, their referenced source
materials, and the finalized documentation license and notice in this
directory. No network calls, model calls, benchmark runs, or uploads were
performed.

## 1. Public-content audit

The five release documents were checked for:

- API keys, bearer tokens, passwords, and secret-like credential values;
- account, project, subscription, or billing identifiers;
- personal Windows paths and workstation usernames;
- provider response IDs and raw authorization-bearing URLs;
- hidden-test contents, reference patches, and raw verifier inputs; and
- claims that silently turn post-hoc grading into completed-run success.

No credential values, account identifiers, personal absolute paths, or provider
response IDs are included. The documents mention sensitive categories only to
state the exclusion policy. Aggregate test counts and model identifiers are
retained because they are necessary to understand the case study.

## 2. Ownership verification

The project owner confirmed the following documentation copyright information
for this release:

- copyright holder: **Nikhita Shankar**;
- copyright year: **2026**; and
- documentation license: **CC BY 4.0**.

This owner confirmation is the basis for `LICENSE.md` and `NOTICE.md`. Original
source code remains private and has no public license in this package.

## 3. Content provenance

The public package contains five original MINERVA documents:

| Package content | Provenance | Third-party material included? | Redistribution status |
|---|---|---|---|
| `README.md`, `RESULTS.md`, `REPRODUCIBILITY.md`, `PORTFOLIO.md`, `RELEASE_AUDIT.md` | Original MINERVA prose, tables, methodology descriptions, and aggregate results derived from the private evidence archive | No copied source text; external work is linked and named | Suitable for a documentation-only release after owner approval of a documentation license |
| Model/task/version names and commit identifiers | Factual configuration metadata from preserved run records | No code or benchmark payload | May be stated as factual metadata; does not grant rights to the referenced materials |
| Aggregate F2P/P2P counts, costs, and negative findings | Original analysis of preserved experiment records and reports | No raw grader inputs or hidden-test content | Suitable as attributed project results; raw supporting artifacts remain private |

The release does not copy third-party source code, paper text, task prompts,
reference patches, hidden tests, Docker layers, or raw provider records.

## 3. Provenance and redistribution matrix

| Source or material | Source URL / local basis | License or terms verified | Attribution required | Release decision / unresolved question |
|---|---|---|---|---|
| MINERVA release prose and original tables | This project; files in this directory | CC BY 4.0 finalized in `LICENSE.md` | Attribute MINERVA and Nikhita Shankar; link CC BY 4.0 | Included |
| MINERVA source tree under `minerva/` | This checkout; root `pyproject.toml` | No root `LICENSE`; no declared project license | Copyright owner and contributors must be established | Excluded until ownership and license are resolved |
| `sqlite-utils` source/task checkout | [simonw/sqlite-utils](https://github.com/simonw/sqlite-utils); local `LICENSE` and `pyproject.toml` inspected | Apache-2.0 verified for the checkout | Preserve Apache notice and upstream attribution if redistributed | Not bundled; obtain upstream source separately |
| DeepSWE repository/task/evaluator | [datacurve-ai/deep-swe](https://github.com/datacurve-ai/deep-swe); local checkout has an Apache-2.0 file | Top-level checkout license observed; scope of task images, hidden tests, reference solutions, and benchmark terms not separately verified | Preserve upstream notices if authorized | Excluded; redistribution permission remains unresolved |
| mini-SWE-agent | [SWE-agent/mini-SWE-agent](https://github.com/SWE-agent/mini-SWE-agent) | Upstream license not bundled or independently recorded in this package | Follow current upstream notice | Not bundled; recheck license at reproduction/publication time |
| OpenAI model/API names and usage metadata | [OpenAI API](https://platform.openai.com/docs/) | Provider terms apply; no provider code or credentials included | Identify model/provider as used | Names and aggregate usage may be documented; no raw request/response records released |
| Research papers and external methods | Links in `README.md` and the case-study sources | Individual paper/repository terms not assumed | Normal scholarly citation and link attribution | Link-only references; no text or figures copied |
| Raw trajectories, ledgers, patches, and logs | Preserved private run directories | Mixed generated/third-party content; privacy and redistribution status not established | Would require provenance and privacy review | Excluded |
| Hidden tests, reference solutions, verifier images, and task-derived private inputs | Preserved benchmark/evaluator directories | Benchmark-specific terms and leakage risk unresolved | Would require explicit authorization | Excluded |

The matrix is deliberately conservative: a local Apache-2.0 file does not by
itself establish that every benchmark-derived asset or image may be
redistributed.

## 4. Shareability decision

### Included

- Original explanatory Markdown written for this release.
- Aggregate results, configuration names, model/task identifiers, and
  reproducibility boundaries.
- Links to upstream projects and papers.

### Excluded

- Raw trajectories, usage ledgers, guard logs, and provider error records.
- Candidate patches and detailed tool-output transcripts.
- DeepSWE task images, hidden tests, reference solutions, and verifier logs.
- Docker image layers and dependency caches.
- API credentials, environment dumps, response IDs, and account metadata.
- The root `minerva/` source tree: no explicit root repository license was
  found, so its redistribution status is uncertain.

The exclusions are deliberate. They prevent accidental disclosure and avoid
asserting redistribution rights that were not verified.

## 5. Approved documentation license and excluded source code

The approved documentation license is **CC BY 4.0**, finalized in `LICENSE.md`
with the owner-confirmed holder and year. It applies only to original MINERVA
documentation in this directory. It does not relicense third-party papers,
repositories, task data, verifier assets, model outputs, or raw trajectories.

Original MINERVA source code remains private. The earlier Apache-2.0 source
proposal is not part of this package and has been removed. No source-code
license is being applied.

See [`LICENSE.md`](LICENSE.md) and [`NOTICE.md`](NOTICE.md).

## 6. License review

- The frozen `sqlite-utils` checkout contains an Apache License 2.0 file and
  declares Apache-2.0 in `pyproject.toml`. It is referenced, not bundled.
- The local DeepSWE task/evaluator checkout contains an Apache License 2.0 file,
  but its hidden benchmark materials and image are not bundled. A separate
  benchmark redistribution review is still required.
- The mini-SWE-agent source and Docker image are not bundled. Obtain them from
  the official upstream project and follow its current license and dependency
  notices.
- The current MINERVA root `pyproject.toml` does not declare a license, and no
  root `LICENSE` file was found during this audit. Assign an explicit license
  before publishing MINERVA-authored code or claiming that this repository is
  open source.
- Third-party papers and repositories remain under their own terms. The release
  links to them and does not copy their text or source.

## 7. Claim audit

The release documents explicitly say:

- the three agent runs were `INCOMPLETE`;
- the third reward-1 result was post-hoc diagnostic evidence;
- six broader documentation tests failed;
- local ledger totals are not provider invoices;
- the work is not a novel algorithm or reliability estimate; and
- the negative research findings are closures, not claimed contributions.

No sentence in the release package claims publication, peer review, production
deployment, statistical significance, or general GPT-5.4 reliability.

## 8. Reproducibility audit

The documentation can be read independently and links between release files
are relative and local. The offline trajectory-abstraction command is included
only as a no-provider reproduction path. The live DeepSWE run cannot be
reproduced from this directory alone because it requires separately obtained
upstream code, authorized task/evaluator materials, a Linux container, and
provider access.

The release therefore distinguishes:

- **documentation-ready:** the methodology and audited aggregate results;
- **offline-reproduction-ready:** the deterministic abstraction experiment,
  subject to obtaining the original repository checkout; and
- **full-benchmark-publication-ready:** not established.

## 9. Exact publication set and release checks

### Files approved in principle for the documentation release

The approved publication set is exactly:

```text
README.md
RESULTS.md
REPRODUCIBILITY.md
PORTFOLIO.md
RELEASE_AUDIT.md
LICENSE.md          # final CC BY 4.0 documentation license
NOTICE.md           # final attribution notice
```

No proposed license files remain. No source code,
trajectory, patch, evaluator, task image, hidden test, or Docker image is in
the approved set.

### Final release checks

1. Keep the current seven approved files; do not add raw artifacts by default.
2. Run a final secret-scanning and path-scanning pass on the exact Git commit
   to be published.
3. Recheck upstream license and version notices at publication time.
4. Do not publish or push until the owner performs the final repository review.

## 10. Final verdict

**Documentation-only release: READY.** The seven approved files have explicit
CC BY 4.0 attribution, contain no restricted artifacts, and do not depend on
redistributing private benchmark materials.

**Full repository/artifact release: BLOCKED** because source ownership and any
benchmark-derived or raw-artifact redistribution rights remain unresolved.
The source code and restricted artifacts remain private by decision.

