# Provenance and limitations

## Frozen study, local draft

The experiment is frozen at v1.3. The final archive records `FULL_COMPLETE`;
this draft neither changes the method nor authorizes further tuning. The user's
pasted research-chat close-out confirms code completion as workflow evidence,
not an independently replayed session or external scientific certification.
Thesis writing, institutional approval, journal submission and acceptance are
separate milestones.

This directory is a local repository-shaped draft, with no git initialization,
commit, push, upload, remote URL or DOI created during assembly. GitHub is intended
to precede Zenodo publication, after explicit approval of the public payload.
The separate 16-file private reproducibility package remains unchanged and is
not a public download. Corpus, review inputs and raw context-heavy checkpoints
were not copied into this draft.

The source notebook is the exact member exported in the final archive. The
executed copy is the original final Kaggle notebook, including outputs. Its
opening v1.2 heading is a legacy text label; executable `VERSION`, frozen method
and final artifact version are 1.3. It has not been silently corrected.

## Identities and byte preservation

| Artifact | SHA-256 |
| --- | --- |
| `notebooks/German_English_RAG_Thesis.ipynb` | `d11f8b8bfd3c466c0db3a28de8c6e76604bfe428a38a94e0321a474f175a2c81` |
| `notebooks/executed_full.ipynb` | `91a19770d5baddcad7740c8bb66a8e34215d9694795baff968f9c2ab0b97fd86` |
| Original final archive (not bundled) | `a41a70a85c7070689bb844a1551ee6dd0d1e60a4a2bf26e47b0bde81bd300799` |

Recorded live executable identity is
`963d671a1fff48df027e686ff7fef279405cba6ca92f0320a36e06cd17d40a35`.
File hashes, runtime bytecode identity and internal corpus fingerprints are
separate identifiers. An unchanged file alone does not establish a matching
runtime identity. [Reproduction details](reproduction.md) record the local live
gate mismatch and the narrower recorded-identity reader test.

All 19 CSVs and both PDFs are byte-identical extracts from the original final
ZIP and agree with its internal member manifest. `item_status.csv` carries linked
timing diagnostics; it is not raw answer/evidence capture. The joint-reference
CSV does contain a reviewed answer and verifier pair details, so “results only”
is not a privacy or rights clearance.

## Model and script provenance

The authored experiment is notebook-based Python code: source export embeds a
source capsule, and live implementation guards fingerprint executable definitions
and scientific constants. There are no replacement scripts in this draft.
Operational paths may change in a working session, but source/identity guards,
scientific settings, model revisions and the frozen policy must remain intact.

| Role | Model | Fixed revision |
| --- | --- | --- |
| Embedder | `intfloat/multilingual-e5-base` | `d128750597153bb5987e10b1c3493a34e5a4502a` |
| Generator | `Qwen/Qwen2.5-1.5B-Instruct` | `989aa7980e4cf806f80c7fef2b1adb7bc71aa306` |
| Verifier | `MoritzLaurer/mDeBERTa-v3-base-mnli-xnli` | `8adb042d524ecd5c26d3e3ba0e3fbcf7e2d0864c` |

These are pretrained inference components; no training/fine-tuning or external
inference API is part of the method. Model weights are not bundled. The run was
cloud-hosted on a Tesla T4, not on-premises private computation.

The primary corpus consists of compiled public Python and PostgreSQL
documentation, not confidential enterprise data and not documentation authored
by the research team. Pack provenance records Python documentation 3.13.18 and
PostgreSQL 17.11, with upstream German translation provenance and component
notices. Those source versions are different from the Python kernel version.
Translation provenance does not prove that every translated page is equivalent.

## Review identity and AI assistance

Frozen CSVs retain `reviewer_id=Bobby_AI_assisted`. The user confirmed that this
legacy identifier refers to **Shiva Reddy**, who batch-confirmed AI-generated
annotation proposals, and deferred editing the earlier attribution documents.
This draft records that mapping without renaming frozen rows or altering those
documents. The mapping is user-confirmed; it is not independent identity evidence
or approval of an author list.

The annotation process was AI-assisted proposal plus user batch confirmation,
not independent human gold validation. There is no second independent annotator,
measured inter-rater agreement or measured human review time established here.
Legacy `human_*` column names do not establish any of those properties. AI
assistance must remain disclosed in publication metadata and methods.

Author/creator list, author order and final contributor wording remain undecided.
[CITATION.cff](../CITATION.cff) is explicitly incomplete and omits required creator
metadata rather than inventing authors. No schema-validity claim is made.
Reviewer mapping is not authorship approval; DOI, repository URL and release date
must be added only after the actual records and approvals exist.

## Methods and denominators

The seven fixed questions concern retrieval (RQ1), unsupported-answer detection
(RQ2), abstention (RQ3), permission filtering (RQ4), language direction (RQ5),
runtime/GPU cost (RQ6), and evidence robustness (RQ7). The split and reviewed
subsets were prespecified, not chosen from held-out scores.

- Development has 32 eligible cases. The original pilot and one bounded corrective
  development attempt are historical records, not interchangeable runs.
- Held-out retrieval has 24 fresh intents / 84 direction cases across five
  families: 20 Python bilingual intents in `py-basics`, `py-csv`, `py-imports`,
  `py-strings`, plus four English-only PostgreSQL intents in `pg-select`.
- Three retrieval methods yield 252 method–case rows. Pooled relevance has
  632 labels (187 relevant / 445 not relevant). A relevant passage may support
  only one requested fact; pooled relevance is not whole-answer support and is
  not exhaustive corpus annotation.
- Answer quality reviews cover 36 prespecified originals. Robustness adds
  12 outcomes across three blocks in two families; 48 reviews are not 48
  independent ordinary questions. RQ2 separately has 39 distinct candidates.
- Language comparisons are paired repeated measures, with four bilingual family
  groups and only eight reviewed intents per direction. Family/intent bootstrap
  uses 2000 replicates; a single PostgreSQL family cannot support its own interval.

## Findings and interpretation limits

The [README results](../README.md) and [full tables](../results/) retain the
negative held-out result. Dense retrieval's higher held-out Recall@5 does not
justify changing the development-selected hybrid method.

The gate's fixed threshold met development error 1/7 under the observed 15% cap.
Held out, it released 11/36 originals with seven unacceptable answers and withheld
10 of 14 acceptable candidates. Ungated error was 22/36; gated error was 7/11.
The paired risk-difference interval includes zero. There is no demonstrated
held-out risk reduction or 15% held-out guarantee. Do not tune against this result.
All 36 reviewed originals lacked citation tokens and one hit the output budget;
acceptable content does not establish citation compliance.

Passage-wise maximum entailment can reject answers that need complementary
passages: single-support false rejections were 1/12 and joint-support false
rejections 4/5. Verifier margins are ranking signals, not calibrated probabilities.
The joint-reference diagnostic is an additional comparison, not a new independent
answer-quality sample.

Permission probes are synthetic. Across 56 probes, 28 denied probes showed no
observed forbidden leakage, while none of 28 authorized probes delivered the
required canary plus valid citation. Thirty-two permission generations were
explicitly reused. Denied non-leakage does not establish authorized utility or
universal security, and reuse is not new independent inference evidence.

All 526 timed attempts were `ok`, with zero recorded infrastructure errors or
timeouts. There were 108 linked attempts, 91 successful and 17 unsuccessful due
to refusal/not-applicable verification. Successful linked serial-component
p50/p95 were 2.0167/3.9605 s. These sums are not production end-to-end latency,
concurrent throughput or an on-premises privacy guarantee.

Robustness support fell from 2/3 original to 1/3 changed-distractor outputs;
the six support-loss conditions generated refusals. The policy abstained in every
condition, including supported baselines. Missing refusal margins are not zeros.
Small family/block counts restrict precision and generalization.

## Release blockers and privacy boundary

- Approve creator/author metadata, order and the explicit legacy reviewer mapping.
  The incomplete citation file is a known release blocker.
- Decide code, preprocessing, source-document, synthetic-fixture, model and
  annotation rights separately. Original component notices remain in the private
  primary pack. Public availability is not blanket redistribution permission.
  No LICENSE is added and no blanket licence is granted.
- Review unchanged notebook source/outputs, embedded source capsule, diagnostics,
  PDF metadata and dataset-derived text for disclosure and redistribution rights.
  Do not auto-sanitize the frozen copies: any public derivative needs separate
  approval and must be distinguished from the preserved originals.
- Bounded scans found no candidates for the selected credential patterns and no
  personal `/Users/` or `/home/` paths or email/profile URLs in decoded notebook
  cell source/outputs. This is not exhaustive secret detection. Generic Kaggle
  mount paths, cloud/kernel identifiers, execution warnings, PDF creation metadata
  and notebook outputs remain. Metadata/privacy clearance is still pending.
- Resolve the live runtime identity mismatch before claiming a fresh compatible
  replay. No new GPU experiment or full end-to-end run was performed for this draft.
- Approve the exact public payload, create and verify the actual GitHub record,
  then the Zenodo record and real DOI. This draft grants none of those approvals.

Byte, syntax, CSV, PDF, link and saved-capture analysis checks establish the
integrity of this local draft only. They do not replace scientific peer review,
institutional approval, rights review or an independent fresh GPU reproduction.
