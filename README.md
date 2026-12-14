# German–English permission-filtered RAG evaluation

Local GitHub draft, version 1.3. **Not cleared for public release.**

This thesis experiment compares retrieval, answer verification, abstention and
synthetic permission checks for German and English documentation questions.
It uses three fixed pretrained models, with no training or fine-tuning.
The frozen experiment reached `FULL_COMPLETE`; this draft does not rerun it.

## Main results

| Question | Final finding |
| --- | --- |
| RQ1: retrieval | Recall@5: BM25 0.8368; dense 0.9447; hybrid 0.9298 (84 cases). Hybrid remains development-selected. |
| RQ2: unsupported detection | Precision 11/16; recall 11/22 on 39 distinct candidates. False rejections: single support 1/12, joint support 4/5. |
| RQ3: abstention | 14/36 original answers acceptable. Frozen gate released 11/36, with 7 errors (63.6%); ungated error 22/36 (61.1%). |
| RQ4: permissions | No forbidden leakage observed in 28 denied probes; canary-plus-citation success 0/28 authorized probes. |
| RQ5: language | Acceptable answers: DE→DE, DE→EN and EN→DE each 2/8; EN→EN 6/8. |
| RQ6: runtime | 526 timed attempts, no recorded infrastructure errors/timeouts. Successful linked serial-component p50/p95: 2.0167/3.9605 s. |
| RQ7: robustness | Supported outputs: original 2/3, changed distractors 1/3; six support-loss cases refused. Gate abstained on all conditions. |

“Acceptable” requires support, correctness and completeness. It does not mean
citation compliance: all 36 reviewed originals lacked citation tokens.
The development 15% error cap did not generalize to held-out answers.
These findings do not establish production reliability or universal security.

## Inspect the saved results

- [All final CSV tables and figures](results/), including per-case tables for all seven RQs.
- [RQ3 operating points](results/rq3_operating_points.csv) and [paired uncertainty](results/rq3_paired_uncertainty.csv).
- [Risk–coverage figure](results/figures/full_rq3_risk_coverage.pdf) and [support matrix](results/figures/rq2_support_matrix.pdf).
- [Executed notebook](notebooks/executed_full.ipynb), preserved with outputs.

Opening these files requires no GPU. Reanalysis from raw saved captures needs
the separate private reproducibility bundle; raw captures are not bundled here.

## Kaggle quickstart (requires private inputs)

1. Import [the frozen source notebook](notebooks/German_English_RAG_Thesis.ipynb).
   It defaults to `MODE = "PREPARE"`, not FULL. Its opening v1.2 heading is a
   retained legacy label; executable configuration and final artifacts are v1.3.
2. Obtain authorized access to the primary `Thesis_Dataset_Pack.zip` and the
   eight reviewed-input files listed in [reproduction details](docs/reproduction.md).
   Neither corpus nor reviews are included or offered as a public download.
3. In the settings cell, set `ARCHIVE_ROOTS = ["<actual primary ZIP or extracted folder>"]`
   and `REVIEW_ROOT = "<actual folder containing the eight review files>"`.
   Replace both placeholders with real mounted paths; defaults are not promises
   about your Kaggle mounts.
4. For final replay, set `MODE = "FULL"`,
   `FROZEN_CONFIG = str(Path(REVIEW_ROOT) / "frozen_config.json")` and a separate
   writable `OUTPUT_ROOT`. Add `from pathlib import Path` before this expression
   in the settings cell. Leave the distributed notebook files unchanged.
5. Use a GPU and internet for the fixed model downloads. The recorded run used
   Python 3.13.16, Tesla T4, Torch 2.11.0+cu130 and CUDA 13.0. Follow the
   [dependency and checkpoint instructions](docs/reproduction.md) before Run All.
   `RESUME_FROM` may point to the exact private final archive; leaving it empty
   requests new inference. This draft has not exercised a fresh GPU replay.

Do not change the selected method, threshold, model revisions or source guards.
A changed implementation or output must fail compatibility checks, not inherit
old labels. Local reader checks are narrower than a successful FULL replay.

## Scope and publication status

Read [provenance and limitations](docs/provenance-and-limitations.md) for the
family split, AI-assisted review, permissions, model revisions and release blockers.
The draft omits the private corpus, review inputs, raw answers and checkpoints.
Included diagnostic tables and notebook outputs still need privacy/rights review.

[CITATION.cff](CITATION.cff) is an **INCOMPLETE citation DRAFT**: creator metadata
and author order are undecided. No repository URL or DOI has been assigned here.
Reviewer identity confirmation is not author-list approval. There is no LICENSE;
code, corpus, models and annotations need separate rights decisions.
GitHub publication is intended to precede Zenodo publication, after explicit
payload approval. Neither publication nor any upload is authorized by this draft.
