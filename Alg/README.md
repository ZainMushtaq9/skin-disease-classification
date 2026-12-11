# Project 60 — Skin Disease Classification (Dermnet, 23-class)

**Delivery folder:** `~/workspace/master-research-audit/Project_60_Skin_Disease/Alg/`
**Audit:** Master Research Audit, Project 60 (Scope A — Kaggle 58–65). Phases 1–12 + 22 complete; this folder is the Phases 13/14/15 delivery (final structure, quality control, packaging).
**Author:** Muhammad Zain Mushtaq
**Dataset:** Dermnet collection as re-uploaded — Kaggle `satyearth/vitamin-deficiency` (19,559 JPGs, 23 classes; clean set 17,826 after the md5 duplicate / label-conflict audit).

## Headline results (local verification run — primary)

- **ExtraTrees (balanced), test accuracy 0.3741** (1,265 / 3,381), Wilson 95% CI [0.3580, 0.3906]
- **5-fold CV 0.3718 ± 0.0096** (folds 0.3752, 0.3721, 0.3877, 0.3638, 0.3603)
- **Macro-F1 0.3370** (bootstrap 95% CI [0.3170, 0.3549]); weighted-F1 0.3659
- **Published run disclosed alongside:** test 0.3736, CV 0.3767 ± 0.0083, macro-F1 0.3351 — the 0.0005 difference is inside seed noise (5-seed test range 0.3721–0.3836).
- **Qualifications (read before quoting the headline):** the kept-model lead over RandomForest/XGBoost is *not* statistically significant (McNemar p = 0.3639 / 0.3921); model selection used the held-out test set, so CV 0.3718 is the unbiased estimate for the fixed configuration; the validation-redesign run (60/20/20, test touched once) gives test 0.3553 / macro-F1 0.3032. The split is **exact-duplicate-free (md5)** — *not* leakage-free: 18 test images (0.53%) are pixel-near-identical to a train image; excluding them gives test 0.3711, coherent worst case **0.3691**. No CNN / transfer-learning comparator was run on the clean split (S-2, not done); no expert adjudication of the 476 cross-class label conflicts was done (S-10, not done); patient/lesion-level leakage is unmeasurable (no patient IDs exist). Acne test n = 41 after cleaning (312 → 41). The 90% quality gate was **not** reached. This is a methodological / benchmarking contribution (a leakage-audited classical lower bound), **not** a clinical or diagnostic result — melanoma recall is 25% (41 of 108 melanomas called benign seborrheic keratoses).

## Licence — READ BEFORE SUBMISSION

The dataset licence is **UNKNOWN** — stated verbatim on the Kaggle page; no licence file exists on disk or in the archive, and the source organisation is not stated on the Kaggle page. No licence or attribution was invented. **The paper is NOT SUBMITTED and is not submittable until the licence is confirmed.** Target venue: *Multimedia Tools and Applications* (Springer); fallback *Applied Sciences* (MDPI); stretch *Medical Image Analysis*.

## What is in this folder

| File | What it is |
|---|---|
| `60-final.ipynb` | **The EXECUTED final notebook** (3,510,407 B): 41 code cells, 0 markdown, 0 comments, 0 docstrings; exec 1–41 sequential, 0 errors, 15 inline PNGs; runtime 1,127.8 s (Phase 12 delivered run). Unlike Project 61 (whose shipped notebook was the unexecuted source), Project 60 ships the executed copy. |
| `Project_60_Final_Report.docx` | Final research paper, DOCX (10,037,547 B, 41 pages equivalent): 13,865 words, 14 sections, 18 tables, 15 figures, 12 references. |
| `Project_60_Final_Report.pdf` | Same paper, PDF (9,831,637 B, 41 pages, A4). DOCX and PDF were built from one content model, so they cannot drift; Phase 22 cross-check PASS, 0 mismatches. |
| `REPORT-corrected.md` | The Phase 12 corrected report (64,934 B) — the paper's source text. Byte-identical to `working/60/final/REPORT-corrected.md`; 0 placeholders. |
| `graphs/` | The 15 figures (fig01–fig15, PNG, 300 dpi), byte-identical to the Phase 12 verified figures. The PDF vector versions live in `working/60/final/figures/` and were deliberately not duplicated here (the 61 pattern is PNGs only). |
| `phase2_dataset_audit.md` | Phase 2 — dataset authenticity & quality audit (19,559 JPGs; md5 audit; 87 pixel-verified near-duplicate pairs; licence Unknown). |
| `phase3_code_audit.md` | Phase 3 — notebook code audit (original re-execution PASS, 0 errors; corrected notebook; 15 issues, 5 major, all fixed). |
| `phase4_novelty.md` | Phase 4 — research gap & novelty (2020–2026 literature; "no classical baseline" falsified as written; narrowed qualifier). |
| `phase5_6_model_validation.md` | Phases 5+6 — model & technology audit + training/validation verification (8 models reproduce exactly; baselines; ablation; seed stability; near-duplicate sensitivity; test-used-for-selection FAIL). |
| `phase7_8_graphs_consistency.md` | Phases 7+8 — graph audit + report/notebook consistency audit (fig05/fig09/fig11 FAILs fixed in Phase 12; 14 major / 17 minor discrepancies). |
| `phase9_10_domain_robustness.md` | Phases 9+10 — domain review + statistical robustness (TRIPOD+AI/CLAIM; calibration Brier 0.7987 / ECE 0.1408; per-class CIs; worst case 0.3691). |
| `phase11_reviewer_simulation.md` | Phase 11 — three simulated reviewers (R1 Major revision; R2 Reject-and-resubmit; R3 Major revision, desk-reject warning for clinical venues) + 37-item revision plan (MUST-FIX 14 · SHOULD-FIX 10 · NICE-TO-HAVE 7 · CANNOT-FIX 6). |
| `phase12_verification_log.md` | Phase 12 — verification log for the final notebook, figures and corrected report (MUST-FIX 14/14; SHOULD-FIX 8/10). |
| `Verification_Checklist.md` | Phase 14 — this delivery's quality-control record (per-deliverable PASS/FAIL with measured values). |
| `SHA256SUMS.txt` | SHA-256 checksums for every file in this folder except itself. Verify with `sha256sum -c SHA256SUMS.txt` from inside this folder. |

**Deliberately excluded:** `working/60/phase5_6_nearduplicates.json` is **not** in this folder — it still carries the wrong `worst_case` value 0.3708 (a numerator/denominator mix). The final notebook never reads that field; it computes the correct worst case 0.3691 live (cell 36), and the paper/report use 0.3691. See `Verification_Checklist.md` §4.

## How to reproduce

1. Original data and notebooks are under the audit's `kaggle-original/60-skin-disease/` tree (never modified; pre/post-run md5 of 19,628 files identical — see `phase12_verification_log.md` §1).
2. Open `60-final.ipynb` and run all cells in a clean kernel (Python 3.12.3, scikit-learn 1.9.1, XGBoost 3.4.1, pandas 3.1.1, numpy 2.5.5, matplotlib 3.11.2; ~19 min on the audit machine). The notebook reads the original `download/` tree read-only and writes only into its own run directory.
3. The paper is generated from `working/60/build_paper60.py` (python-docx + WeasyPrint 70.0) from `REPORT-corrected.md` + the Phase 12 log; the DOCX/PDF in this folder are the Phase 22 outputs, not re-rendered here.

## How to verify this delivery

```bash
cd ~/workspace/master-research-audit/Project_60_Skin_Disease/Alg
sha256sum -c SHA256SUMS.txt   # every file must report OK
```

`Verification_Checklist.md` records the full QC: notebook cell/comment/docstring/execution counts, DOCX/PDF section and caption counts, key-number counts identical in DOCX and PDF, all 15 figures at 300 dpi and byte-identical to the Phase 12 verified figures, and md5 byte-identity of every copied file against its source.

## Status

Proposed Section 18 label: **VERIFIED WITH LIMITATIONS** (proposal only — the coordinator/parent confirms the final label). See `Verification_Checklist.md` §6 for the justification. Nothing in this folder has been submitted to, or modified on, Kaggle or GitHub.
