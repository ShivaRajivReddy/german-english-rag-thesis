# Reproduction and saved-result analysis

## What is available

This repository contains two unchanged notebooks, 19 CSVs and two one-page PDFs.
Seventeen CSVs are the complete `rq1`–`rq7` output set. The other two,
[actual_inference_timings.csv](../results/actual_inference_timings.csv) and
[item_status.csv](../results/item_status.csv), retain timing IDs, reuse flags and
linked-attempt diagnostics without copying raw evidence checkpoints.
[The README](../README.md) summarizes the results.

The separate **private reproducibility bundle** holds the original corpus,
reviewed inputs and intact final results ZIP, including raw captures. It is not
a public download and is not included here. Do not upload it wholesale.
The executed notebook and joint-reference diagnostic retain outputs and a short
reviewed reference answer. Upstream material is not relicensed by the deposit;
see [licence scope](../LICENSE.md) and [provenance](provenance-and-limitations.md).

## Required inputs

Use the exact original `Thesis_Dataset_Pack.zip`, or its intact extracted tree
with `checksums.sha256` and the supplied structure. The pack contains 2,600 public
Python/PostgreSQL documentation chunks and synthetic permission fixtures.
`read_pack` verifies member safety, checksums, provenance, roles and fixture counts.
Internal pack fingerprint: `3de326a6cdd80cfd3af0f4f9c24ab189965a8ce1aa8c085f279d9db7b0df5e67`.
This is not the outer archive file hash.

The review directory must contain these **eight files: seven CSVs and one JSON**:

| File | Purpose |
| --- | --- |
| `development_cases.csv` | Approved development questions and supporting evidence |
| `development_relevance.csv` | Context/question-bound development pool judgments |
| `development_outcomes.csv` | Content-bound development answer reviews |
| `heldout_cases.csv` | New reserved-family questions, equivalence and review-output selection |
| `heldout_relevance.csv` | Context/question-bound held-out pool judgments |
| `heldout_outcomes.csv` | Content-bound held-out original and robustness answer reviews |
| `robustness_plan.csv` | Approved evidence interventions and joint reference |
| `frozen_config.json` | Completed PILOT's development-selected policy and identity |

These are approved research inputs, not model training data or independent gold.
The frozen policy selects hybrid retrieval and threshold `3.25341796875` under an
observed development error cap of `0.15`. Preserve those values. FULL consumes the
held-out inputs and frozen config; the development files preserve PILOT provenance.
Missing outcomes/relevance can produce a review handoff, not a completed study.

## Recorded environment and fixed configuration

The executed notebook records Python **3.13.16**, kernel `python3`, display name
`Python 3`. The GPU capture records **Tesla T4**, `cuda:0`, Torch **2.11.0+cu130**,
CUDA **13.0**, `float16`, and 14911.6875 MiB device memory.
These are observed versions, not a complete container lock or a guarantee about
another Kaggle image. Torch/Python/CUDA are not notebook dependency-install pins.

The notebook pins Transformers **4.51.3**, SentencePiece **0.2.1** and Matplotlib
**3.10.3**. The source-export cell checks Matplotlib early. If 3.10.0 is already
loaded, install 3.10.3 in that kernel and restart while preserving working files:

```python
%pip install --only-binary=:all: --no-deps matplotlib==3.10.3
```

Then verify the imported version and Run All from the top. This is reproduction
instruction, not an installation performed while assembling this draft. Do not
remove the guard or change the pin. Other dependencies use the frozen installer.
Recorded dependency-conflict and attention warnings are not evidence of a clean,
fully consistent general-purpose environment.

| Setting | Frozen value |
| --- | --- |
| Retrieval | top-k 5; RRF constant 60; BM25 k1 1.5, b 0.75 |
| Token limits | embedding 512; verifier 512; premise 360; generator prompt 4096 |
| Generation | greedy; max new tokens 128; max context spans 5; float16 |
| Item budget | 90 seconds |
| Random seed / bootstrap | 2026 / 2000 replicates |
| Maximum original outcome reviews | 48 (realized 36) |

Model revisions are listed in [provenance](provenance-and-limitations.md). Prompts
require evidence-only answers in the requested language, at most two short
sentences, exact evidence-ID citations, and `ABSTAIN` when evidence is insufficient.
No external inference API, training or fine-tuning is part of the frozen method.

## Settings and Kaggle replay

The source notebook's actual settings defaults are:

```python
MODE = "PREPARE"
ARCHIVE_ROOTS = []  # discovers under /kaggle/input
REVIEW_ROOT = "/kaggle/input/thesis-reviews"
FROZEN_CONFIG = ""
RESUME_FROM = ""
MODEL_SNAPSHOTS = {}
OUTPUT_ROOT = "/kaggle/working"
OFFLINE_MODELS = False
INSTALL_DEPENDENCIES = True
WHEEL_DIR = ""
```

These mount defaults do not mean the inputs are bundled. Import the source into
Kaggle only after authorization to use those inputs; this repository does not
grant access to or redistribution rights over the private input package.
Set the actual mounted primary ZIP/extracted folder in `ARCHIVE_ROOTS` and the
eight-file review directory in `REVIEW_ROOT`. For the README's FULL configuration:

```python
from pathlib import Path
MODE = "FULL"
ARCHIVE_ROOTS = ["<actual primary ZIP or extracted folder>"]
REVIEW_ROOT = "<actual folder containing the eight review files>"
FROZEN_CONFIG = str(Path(REVIEW_ROOT) / "frozen_config.json")
OUTPUT_ROOT = "<separate writable output directory>"
```

Replace placeholders before running. The import belongs before the `Path`
expression, because the settings cell precedes the notebook's normal imports.
Operational settings apply to a working notebook session; the distributed copies
remain unchanged. Use GPU/internet for the fixed downloads. Exact local model
snapshots are optional: mapping keys and directory names must be the fixed revision
hashes, and their file hashes enter the identity. Do not assume changing snapshot
mode remains compatible with existing checkpoints or the frozen policy.

For checkpoint replay, set `RESUME_FROM` to a mounted **byte-identical** final
`thesis_full (1).zip`. The original archive SHA-256 is
`a41a70a85c7070689bb844a1551ee6dd0d1e60a4a2bf26e47b0bde81bd300799`.
Kaggle may unpack uploaded ZIPs; a byte-identical copy renamed with a neutral `.bin`
extension can preserve the archive for restoration. Renaming is not recompression.
No such copy is bundled here. Verify bytes before use and retain all source,
method, corpus, split, review and checkpoint identity guards.

An empty `RESUME_FROM` and fresh output root request new inference, not cached
reanalysis. That may be expensive and has not been run for this draft. A material
output change invalidates answer/context-bound reviews: do not carry labels over
by case ID, change the frozen threshold, or patch the compatibility check.

## Stage status and completion

- PREPARE exports splits and blank templates; terminal success is
  `PREPARATION_COMPLETE`, not evidence of inference or approved review.
- PILOT uses development data. It can stop at
  `PILOT_AWAITING_RELEVANCE_REVIEW` or `PILOT_AWAITING_OUTCOME_REVIEW`;
  `PILOT_COMPLETE` exports the frozen development configuration.
- FULL requires the frozen config and held-out gates. It can stop at
  `FULL_AWAITING_HUMAN_REVIEW`, report `FULL_COMPLETE_WITH_ITEM_FAILURES`, or
  finish `FULL_COMPLETE`. Missing inputs yield a mode-specific BLOCKED status;
  interruptions/failures are separate states, not completion.

The supplied final capture reports `FULL_COMPLETE` and writes `thesis_full.zip`
beneath the chosen output root. That FULL capture's `preparation_complete=false`
and `pilot_complete=false` are mode-specific flags, not proof the prerequisites
were absent. Earlier pilot artifacts and the corrective v1.3 pilot are distinct.

## Saved-result inspection and reanalysis

Open any bundled CSV/PDF without models. To check the primary table using only
Python's standard library, run this from the draft root:

```python
from pathlib import Path
import csv
rows = list(csv.DictReader((Path("results") / "rq3_operating_points.csv").open()))
assert [(r["policy"], int(r["n"]), int(r["released"]),
         int(r["incorrect_or_unsupported_or_incomplete"])) for r in rows] == [
    ("ungated", 36, 36, 22), ("frozen_development_threshold", 36, 11, 7)]
assert all(int(r["acceptable_candidates"]) == 14 for r in rows)
assert int(rows[1]["unnecessarily_withheld"]) == 10
print("Saved RQ3 table checked; no model inference.")
```

That checks the table, not a fresh experiment. Independent recomputation of RQ3
from answers and labels additionally needs authorized access to the private final
ZIP's `per_item_outputs.json`, `heldout_outcomes.csv` and `configuration.json`.
The private bundle README provides that saved-capture example. During this draft's
verification, the frozen `rq3` function reconstructed both operating points and
matched saved counts/rates from those private captures without model inference.
Those context-heavy files were read in memory, not added to this draft.

## Local verification boundary

The README's settings were tested against the actual primary reader, case reader,
robustness reader and frozen-config gate without inference. The 2,600 chunks,
84 held-out cases and three robustness blocks passed **when supplied the recorded
method identity**. This checks data/configuration logic, not the live source guard.
The local Python 3.13.3 compiler produced a different live bytecode fingerprint
from the recorded Python 3.13.16 run, so the unmodified live FULL gate correctly
refused compatibility. A second separate-definition compile also failed that
identity comparison. The precise compiler/runtime cause is unresolved; bytecode
identity is runtime-sensitive. No bypass or notebook edit was made. A matching
Kaggle/runtime source-guard check remains required before replay can be claimed.

Notebook code cells compile locally; hashes and extracted result bytes match their
sources. Both PDFs parse as one-page documents. All authored local Markdown links
resolve. Bounded secret/path checks are screening, not public-release clearance;
see [release limitations](provenance-and-limitations.md).
