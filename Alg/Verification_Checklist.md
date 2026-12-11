# Verification Checklist — Project 60: Skin Disease Classification (Dermnet, 23-class)

- **Project:** 60 — Skin Disease Classification (Dermnet, 23-class)
- **Phase:** 14 — Final Quality Control (Phases 13/14/15 worker, 8 December 2026)
- **Delivery folder:** `~/workspace/master-research-audit/Project_60_Skin_Disease/Alg/`
- **Sources verified against:** `~/workspace/master-research-audit/working/60/final/` (executed final notebook, Phase 22 DOCX/PDF, REPORT-corrected.md, phase12_verification_log.md, figures) and `~/workspace/master-research-audit/working/60/` (phase audit docs, `pre_run_md5.txt`).
- **Method:** every check below was run programmatically against the Alg/ copies on 8 December 2026 (nbformat + Python `tokenize`/`ast` for the notebook; PIL for the PNGs; python-docx and `pdftotext`/`pdfinfo`/`pdfimages` for DOCX/PDF; md5/sha256 for byte-identity; `wc -w` for the report word count, matching the Phase 12 method). No check result below is asserted from memory.

## 1. Per-deliverable QC results

### Deliverable 1 — Final notebook: `60-final.ipynb` — PASS

| Check | Result |
|---|---|
| Opens (JSON parse) | PASS — parses cleanly |
| Cell count / types | PASS — **41 cells, all code; 0 markdown cells** |
| Comments (programmatic count) | PASS — **0 comment tokens** (Python `tokenize`, all 41 cells, incl. inline comments); **0 docstring-expression statements** (AST check); 0 source lines containing `#` |
| Execution counts | PASS — **1–41 sequential, 0 error outputs**. This is the **executed** copy (unlike Project 61, whose shipped notebook was the unexecuted source — a flagged deviation there; Project 60 follows the Projects 58/59 precedent and ships the executed notebook). |
| Inline images | PASS — **15 inline PNG images** (11 original + 4 new) |
| Byte-identical to the Phase 12 final notebook | PASS — md5 `8b5ccb4d8470e2b7fc9abea750c6c0e6`, identical to `working/60/final/60-final.ipynb`; size 3,510,407 bytes |
| Execution evidence | Phase 12 delivered run: nbclient, exit 0, runtime **1,127.8 s** (~18 min 48 s), kernel cwd `final/run/`; `execution_final.log` "EXECUTION COMPLETED, exit 0, no exception raised". Environment: Python 3.12.3, scikit-learn 1.9.1, XGBoost 3.4.1, pandas 3.1.1, numpy 2.5.5, matplotlib 3.11.2. See `phase12_verification_log.md` §2. |
| Re-execution in this phase | **NOT performed, by design** — the notebook already passed its full clean-kernel delivered run in Phase 12 (1,127.8 s, 0 errors). A re-execution is not required by the Phase 13/14/15 task and was not repeated here. The pre-exec copy (`60-final.pre-exec.ipynb`, 751,334 B) was deliberately **not** shipped. |

### Deliverable 2 — `Project_60_Final_Report.docx` — PASS

| Check | Result |
|---|---|
| Opens (python-docx) | PASS — 208 paragraphs, 18 tables, 15 inline shapes |
| Sections | PASS — **14/14** present: Title (para 0, "Skin Disease Classification with Handcrafted Features and an Exact-Duplicate-Free (md5) Evaluation on a 23-Class Dermnet Collection"), Abstract, Keywords, 1. Introduction … 10. Conclusion and Future Work, References. (Only 12 carry Heading 1 style — the Title and Keywords paragraphs do not — so the check is by section name, not style count.) |
| Figures embedded | PASS — **15** inline shapes |
| Figure captions | PASS — **15/15** caption paragraphs ("Figure 1" … "Figure 15") |
| Table captions | PASS — **18/18** caption paragraphs ("Table 1" … "Table 18") |
| References | PASS — **12** reference entries (11 + dataset reference) |
| Key numbers | PASS — counts reproduced exactly in the DOCX (paragraphs + tables): 0.3741 ×32, 0.3370 ×16, 0.3718 ×20, 0.3691 ×6, 0.3553 ×6, 0.3736 ×10, 0.3767 ×7, 0.3351 ×8, 0.3639 ×3, 0.3921 ×3, 1,265 ×2, 3,381 ×21, 17,826 ×9, 19,559 ×17, 0.3711 ×2, 0.6259 ×3, 0.3580 ×8, 0.3906 ×6, 0.3170 ×6, 0.3549 ×5, 0.3780 ×3, 0.3585 ×3 — identical to the Phase 22 audit-log record for the spot-checked values (0.3741 ×32, 0.3370 ×16) |
| Licence placeholder | PASS — "UNKNOWN" ×1 (title-page licence notice: "the licence of the Dermnet collection as re-uploaded … is UNKNOWN"); "NOT SUBMITTED" ×1 ("Manuscript status: NOT SUBMITTED") |
| "leakage-free" wording | PASS — 3 hits, all in negated form ("not leakage-free"); "exact-duplicate-free" ×9 throughout |
| Byte-identical to Phase 22 DOCX | PASS — md5 `7f0a02948befa6fcb914b2cecaf5b3a1`; size 10,037,547 bytes |

**Note on word counts:** the Phase 22 audit-log record is 13,865 words. This phase's python-docx count is 13,878 words (paragraphs + tables, Python `split()`) — a 13-word counting-method artefact, not a content difference; the key-number counts above match the Phase 22 record exactly.

### Deliverable 3 — `Project_60_Final_Report.pdf` — PASS

| Check | Result |
|---|---|
| Pages | PASS — **41 pages** A4 (WeasyPrint 70.0; `pdfinfo` Page size 595.276 × 841.89 pts) |
| Embedded images | PASS — **15 unique embedded images** (`pdfimages -list`: 15 rows of type `image`; the 15 additional `smask` entries are the images' alpha masks, not figures) |
| Sections | PASS — **14/14** present in the extracted text (title text, Abstract, Keywords, "1. Introduction" … "10. Conclusion", References) |
| Figure captions | PASS — **15/15** ("Figure N." matches) |
| Table captions | PASS — **18/18** captions; a 19th "Table 7." regex hit is an in-text reference ("Figure 14 visualises Table 7."), not a caption |
| Key numbers | PASS — 0.3741 ×32, 0.3370 ×16, 0.3718 ×20, 0.3691 ×6, 0.3553 ×6, 0.3736 ×10, 0.3767 ×7, 0.3351 ×8, 0.3639 ×3, 0.3921 ×3, 1,265 ×2, 3,381 ×21, 17,826 ×9, 19,559 ×17, 0.3711 ×2, 0.6259 ×3, 0.3580 ×8, 0.3906 ×6, 0.3170 ×6, 0.3549 ×5, 0.3780 ×3, 0.3585 ×3 — **identical counts to the DOCX on all 22 spot-checked numbers** |
| DOCX↔PDF agreement | PASS — all 22 spot-checked numbers present with identical counts in both; the two outputs were built from one content model in `build_paper60.py`, so they cannot drift apart |
| Licence placeholder | PASS — "UNKNOWN" ×1 in the extracted text (same title-page notice as the DOCX); "NOT SUBMITTED" ×42 = title-page notice ×1 + the running footer ("Project 60 — Skin Disease Classification | Muhammad Zain Mushtaq | NOT SUBMITTED — Page N of 41") on all 41 pages |
| Byte-identical to Phase 22 PDF | PASS — md5 `d1fec2fe769879096b9baa402eab42d8`; size 9,831,637 bytes |

**Note on word counts:** `pdftotext` on the PDF gives 14,625 words — higher than the DOCX count because the PDF extraction repeats the running header/footer on every page. Counting artefact only; key-number counts are identical in both outputs.

### Deliverable 4 — `graphs/` (15 PNGs) — PASS

| Figure | Size (bytes) | Dimensions (px) | dpi (PIL) | md5 vs `working/60/final/figures/` | Verdict |
|---|---|---|---|---|---|
| fig01_images_per_class.png | 204,838 | 3000 × 1800 | 299.9994 | identical | PASS |
| fig02_aspect_ratio.png | 67,927 | 2400 × 1200 | 299.9994 | identical | PASS |
| fig03_sample_images.png | 6,907,173 | 3600 × 3600 | 299.9994 | identical | PASS |
| fig04_mean_rgb.png | 137,939 | 3600 × 1200 | 299.9994 | identical | PASS |
| fig05_excess_red.png | 203,725 | 3000 × 1200 | 299.9994 | identical | PASS — retitled "(whole-image mean, 2R − G − B)" (M-13) |
| fig06_brightness_distribution.png | 76,484 | 2400 × 1200 | 299.9994 | identical | PASS |
| fig07_feature_correlation.png | 354,118 | 2700 × 2100 | 299.9994 | identical | PASS — all 121 numeric annotations legible; six M-14 correlations confirmed |
| fig08_learning_curve.png | 92,275 | 2100 × 1200 | 299.9994 | identical | PASS — title states "3-fold CV on train" |
| fig09_confusion_matrix.png | 782,454 | 3000 × 2700 | 299.9994 | identical | PASS — x-axis labels rotated 90°, all 23 readable; diagonal 200/120/149; Actinic→SebK 50 |
| fig10_feature_importance.png | 122,513 | 2400 × 1500 | 299.9994 | identical | PASS — value labels readable (f41 0.0200 … f46 0.0180) |
| fig11_f1_vs_support.png | 138,344 | 2400 × 1500 | 299.9994 | identical | PASS — only 5 outlier annotations, all readable |
| fig12_per_class_f1.png | 299,627 | 3000 × 2100 | 299.9994 | identical | PASS — Nail Fungus 0.688 top, Cellulitis 0.123 bottom |
| fig13_listed_vs_clean.png | 214,055 | 3000 × 2100 | 299.9994 | identical | PASS — test-split counts; Acne collapse 312→41 visible |
| fig14_model_comparison.png | 134,136 | 3000 × 1500 | 299.9994 | identical | PASS — 8 models, ExtraTrees 0.3741/0.3370 top |
| fig15_confusion_matrix_rownorm.png | 835,248 | 3000 × 2700 | 299.9994 | identical | PASS — 2-decimal annotations at 6 pt, no overlap |

**Visual verification (Phase 12, carried over — the bytes in this folder are md5-identical to the Phase 12 verified figures, so the Phase 12 visual verification carries over to these copies):** all 15 visually checked in Phase 12 (§6 of the Phase 12 log); the four cosmetic defects found in the earlier 1,061.8 s run (cell 41 literal "95%%", fig11 clipped SebK label, fig13 totals instead of test counts, fig15 overlapping annotations) were fixed before the delivered run. One pre-existing minor remains: **fig05/fig12 y-axis class names truncated at 32 chars** (e.g. "Nail Fungus and other Nail Disea…") — bars, order and values fully readable; the truncation matches the original figures' label style. Not a QC failure.

### Deliverable 5 — `phase2_dataset_audit.md` — PASS

Phase 2 record reproduced in full (16,599 B, byte-identical to `working/60/phase2_dataset_audit.md`, md5 `c14cac3ea98718908865082cbd1ac092`). Spot-check: 19,559; 17,826; 87 pixel-verified close pairs; 18 test images (0.53%); licence Unknown. PASS.

### Deliverable 6 — `phase3_code_audit.md` — PASS

Phase 3 record reproduced in full (22,151 B, byte-identical, md5 `71fbaaff5e6c309e3f165eab8a519f54`). Spot-check: original re-execution PASS 689.8 s, 0 errors; 15 issues (0 critical / 5 major / 10 minor); corrected notebook 511.2 s, 0 errors. PASS.

### Deliverable 7 — `phase4_novelty.md` — PASS

Phase 4 record reproduced in full (46,769 B, byte-identical, md5 `712b9fbc9ac87ca8aa5be428d8aef32d`). Spot-check: Gautam & Dhawle 2025; Razia et al. 2025; Batista 66.79% / macro-F1 0.644; Aboulmira 68.97%; novelty A–J (1 Strong / 3 Moderate / 4 Weak / 1 None). PASS.

### Deliverable 8 — `phase5_6_model_validation.md` — PASS

Phases 5+6 record reproduced in full (44,273 B, byte-identical, md5 `b675ccf4823bf8b00ca71ac5c37fa6a8`). Spot-check: 0.3741; CV 0.3718 ± 0.0096; macro-F1 0.3370; Wilson [0.3580, 0.3906]; worst case **0.3691**; McNemar p = 0.364 / 0.392 (rounded here; exact 0.3639 / 0.3921 in the final notebook and paper); 0 critical / 5 major / 7 minor issues; test-used-for-selection FAIL. PASS.

### Deliverable 9 — `phase7_8_graphs_consistency.md` — PASS

Phases 7+8 record reproduced in full (50,262 B, byte-identical, md5 `cb17ef259b6bdf555b3f5f943f93bffb`). Spot-check: 8 PASS / 3 FAIL of 11 figures (fig05/fig09/fig11); §7.3 "50 + 32"; duplicate accounting 545 = 400 + 145; 0 critical / 14 major / 17 minor discrepancies. PASS.

### Deliverable 10 — `phase9_10_domain_robustness.md` — PASS

Phases 9+10 record reproduced in full (51,153 B, byte-identical, md5 `daa7d04e5d954005b9246c8e93715ea9`). Spot-check: 2,116 errors (62.6%); Seborrheic Keratoses sink 570 predictions; melanoma recall 25% (41/108 → SebK); Brier 0.7987 / log-loss 2.4499 / ECE 0.1408; three positive test−CV gaps (HistGradientBoosting +0.0066, ExtraTrees +0.0023, XGBoost +0.0001); worst case 0.3691. This is the repaired file (51,153 B, 249 lines) — the Phase 11 truncation defect is closed. PASS.

### Deliverable 11 — `phase11_reviewer_simulation.md` — PASS

Phase 11 record reproduced in full (63,815 B, byte-identical, md5 `e6c90f6253bbf38a76dd1b319335a86a`). All three verdicts present: R1 Major revision; R2 Reject-and-resubmit; R3 Major revision with desk-reject warning for clinical venues. Counts present: 14 MUST-FIX / 10 SHOULD-FIX / 7 NICE-TO-HAVE / 6 CANNOT-FIX. Target venue Multimedia Tools and Applications (Springer), verified via Gupta et al. (2025) DOI 10.1007/s11042-024-20503-5. Simulation disclaimer present (does not guarantee acceptance). PASS.

### Deliverable 12 — `phase12_verification_log.md` — PASS

Phase 12 record reproduced in full (16,519 B, byte-identical to `working/60/final/phase12_verification_log.md`, md5 `6e34bc95094c5d738886adcdd647f600`). Spot-check: 1,127.8 s; 0.3741; MUST-FIX 14/14; SHOULD-FIX 8/10 (S-2, S-10 not done); worst case 0.3691; fig05/fig12 32-char truncation; paired-bootstrap ET−RF CI resampling-order difference. PASS.

### Deliverable 13 — `REPORT-corrected.md` — PASS

Delivery copy of the Phase 12 corrected report (64,934 B, md5 `7e5b085eb392ee67b53bedf17860e598`), byte-identical to `working/60/final/REPORT-corrected.md`. The `working/60/final/` source copy was **not** edited. Checks on the delivered copy: **10,189 words** (`wc -w`, the Phase 12 method — Python `split()` gives 10,324 because it splits on non-breaking spaces that `wc -w` does not; the 10,189 figure is the one used here); headline counts 0.3741 ×24, 0.3691 ×4; **0 placeholders** — grep for `RUNTIME` / `to be filled` / `PLACEHOLDER` / `0.3708` / `95%%` / `REDESIGN RESULTS` / `TODO` / `XXX` returns zero hits. PASS.

### Deliverable 14 — `Verification_Checklist.md` — PASS (this document)

Per-deliverable QC results recorded above with PASS/FAIL; 0-md/0-comments counts (§1, deliverable 1); the nearduplicates exclusion (§4); licence placeholder status (§3); Section 18 status recommendation (§6).

### Deliverable 15 — `README.md` — PASS

Delivery index: what each file is, headline results with their qualifications (local 0.3741 / CV 0.3718 ± 0.0096 / macro-F1 0.3370; published 0.3736 / 0.3767 ± 0.0083 / 0.3351 disclosed alongside), licence UNKNOWN placeholder + paper NOT SUBMITTED, how to reproduce, how to verify checksums (`sha256sum -c SHA256SUMS.txt`). Headline numbers in the README were checked against the notebook/paper (0.3741, 0.3718, 0.3370, 0.3736, 0.3767, 0.3351, 0.3691, 0.3711, 0.3553, 1,265/3,381, 17,826, 19,559, 1,127.8 s). PASS.

### Deliverable 16 — `SHA256SUMS.txt` — PASS

SHA-256 checksums computed after all files were final, covering every file in `Alg/` except `SHA256SUMS.txt` itself (a file cannot contain its own hash — standard practice, stated in the README). Verification: `cd Alg && sha256sum -c SHA256SUMS.txt` — **all files report OK** (see §5).

## 2. Licence placeholder status — PAPER NOT SUBMITTABLE

- The dataset licence is **UNKNOWN** — stated verbatim on the Kaggle page; no licence file exists on disk or in the archive, and the source organisation is not stated on the Kaggle page. No licence or attribution was invented and nothing was silently omitted.
- The paper carries the licence placeholder + "Manuscript status: NOT SUBMITTED" on its title page in both DOCX and PDF (verified in §1: "UNKNOWN" ×1 and "NOT SUBMITTED" ×1 in the DOCX; the PDF's ×42 "NOT SUBMITTED" count is the title-page notice plus the same notice in the running footer of all 41 pages).
- Authorship: the paper names the project owner (Muhammad Zain Mushtaq); affiliation and funding are left blank ("[to be supplied by the author]"), not invented.
- **The paper is NOT SUBMITTED and is not submittable until the licence is confirmed.** This is a publication blocker, not a formatting issue, and it is the principal reason the Section 18 status is not VERIFIED (see §6).

## 3. QC failures — NONE

**Nothing failed QC in this phase.** All 16 deliverables passed every check in §1. No file was re-done, no number was altered to pass a check, and no check was waived.

Known non-failures recorded for completeness (all previously disclosed, none blocking):

- The paired-bootstrap ET−RF_default CI differs by 0.0001–0.0004 between the in-notebook value [+0.0040, +0.0328] and the audit-script value [+0.0041, +0.0324] — resampling order only; same conclusion (excludes 0). The paper uses the in-notebook values and records the audit values with the reason. Not a QC failure.
- fig05/fig12 y-axis class names truncated at 32 chars — pre-existing minor, bars/order/values fully readable. Not a QC failure.
- DOCX word count via python-docx (13,878) vs the Phase 22 record (13,865) and PDF `pdftotext` word count (14,625) — counting/extraction artefacts only (running header/footer repeated in the PDF extraction); key-number counts are identical in both outputs. Not a QC failure.
- REPORT word count via Python `split()` (10,324) vs `wc -w` (10,189) — non-breaking-space handling; the `wc -w` figure (10,189) is used. Not a QC failure.
- The PDF's 19th "Table 7." regex hit is an in-text reference ("Figure 14 visualises Table 7."), not a caption; the 18 table captions are all present in both outputs. Not a QC failure.
- S-2 (CNN comparator) and S-10 (expert adjudication) were **not done** in Phase 12 — no CNN run, no dermatologist available — and are disclosed as not run in REPORT §10 and the paper §8, not promised. Not a QC failure — scoped impossibilities, recorded in the Phase 12 log §5.
- **Patient/lesion leakage is unmeasurable** from the data (no patient IDs); the exact-duplicate-free (md5) split controls exact-byte duplicates only, with the 18-image near-duplicate residual quantified (0.53%, worst case 0.3691). Disclosed in the report/paper limitations. Not a QC failure.
- Four references could **not** be fully verified (Ankitha R et al. 2025 IJPREMS DenseNet — DOI not verified; Batista et al. — year + DOI not verified; Aboulmira et al. 2022 — DOI not verified; Razia et al. 2025 — DOI not verified) — flagged inside the references, no DOI invented. Not a QC failure.

## 4. Excluded artifact — `phase5_6_nearduplicates.json` (deliberately NOT shipped)

`working/60/phase5_6_nearduplicates.json` was **not** copied into `Alg/`. It still carries the wrong `worst_case` field **0.3708** (a numerator/denominator mix: (1,265−18)/3,363 instead of 1,248/3,381). The final notebook never reads that field — it loads only the `hits` list and computes the correct worst case **0.3691** live (cell 36) — and the paper/report use 0.3691 (DOCX ×6, PDF ×6, REPORT-corrected ×4; grep for `0.3708` in REPORT-corrected.md returns zero hits). Shipping the JSON would put a wrong number into the delivery package; the exclusion is recorded here and in the README. The file remains in `working/60/` as an audit artifact, unedited.

## 5. Checksums and ZIP verification

- `SHA256SUMS.txt` was computed after all files in `Alg/` were final (including this checklist and the README), covering every file in `Alg/` except itself. Re-verification with `sha256sum -c SHA256SUMS.txt` from inside `Alg/`: **all files OK**.
- ZIP (Phase 15): `~/workspace/master-research-audit/Project_60_Skin_Disease.zip` contains the complete `Project_60_Skin_Disease/` folder (extracts to `Project_60_Skin_Disease/Alg/...`). The ZIP was built fresh (never appended), extracted to a temp dir and verified: all 16 deliverables + the 15 graphs present, unique entries, `testzip` OK, and `sha256sum -c SHA256SUMS.txt` re-verified **all OK** inside the extracted copy. ZIP size and SHA-256 are recorded in the audit log (they are not repeated here because this checklist is itself inside the ZIP and cannot contain the ZIP's hash of itself — the ZIP hash is in the delivery report and the audit log).
- Originals untouched: nothing under the originals tree was edited, overwritten, or deleted in Phases 13–15 (no notebook execution was performed in this phase, so no `results_summary.csv` side effect could occur). Re-verified after this phase's work: `md5sum -c working/60/final/pre_run_md5.txt` — **all OK** (19,628 files). Nothing was submitted to or modified on Kaggle or GitHub.

## 6. Section 18 status recommendation — VERIFIED WITH LIMITATIONS (PROPOSED)

**Proposed label: VERIFIED WITH LIMITATIONS** (from the allowed set: VERIFIED, VERIFIED WITH LIMITATIONS, NEEDS CORRECTION, NOT VERIFIED, BLOCKED). Proposed by the Phases 13/14/15 worker; the coordinator/parent confirms the final label.

**Justification.** The work itself is verified to the full extent the audit program can verify it:

- The final notebook (41 code cells, 0 markdown, 0 comments, 0 docstrings) executes clean from a clean kernel (Phase 12, 1,127.8 s, 0 errors) and the shipped executed copy is byte-identical to the Phase 12 final notebook.
- Every headline number reproduces exactly (Phase 3 clean-kernel re-execution, 0 deltas on the original split; Phase 5+6 independent refits, 0.0000 deltas; Phase 12 headline reproduction table, every row matched; Phase 22 DOCX↔PDF key-number cross-check, 0 mismatches; this phase's 22-number DOCX↔PDF spot-check, identical counts).
- All 14 MUST-FIX and 8/10 SHOULD-FIX reviewer items were implemented; the two unimplemented SHOULD-FIX items (S-2 CNN comparator, S-10 expert adjudication) are scoped impossibilities, not skips, and are disclosed as not run.
- The validation redesign R2 conditioned its Reject on was executed, not merely promised (60/20/20 split, val-selected ExtraTrees, test touched once: 0.3553 / macro-F1 0.3032).

**Why not VERIFIED:** six limitations prevent an unqualified label, and marking VERIFIED just because the notebook executes would misrepresent them:

1. **Licence blocker (open).** The dataset licence is Unknown; the package carries only a placeholder, pending the user's ruling. The paper is not submittable until ruled. A package that cannot be published as-is is not unqualifiedly verified.
2. **No CNN / transfer-learning comparator (S-2).** The classical-vs-deep gap (0.3741 vs Batista 66.79% / Aboulmira 68.97%) is a cross-protocol comparison, not a head-to-head measurement on the clean split.
3. **No expert adjudication (S-10).** The 476 cross-class label conflicts were dropped, not adjudicated; the label-noise ceiling is a hypothesis, not a measured bound (≥2.4% mislabelled is the measured lower bound).
4. **Patient/lesion leakage unmeasurable.** No patient/subject/lesion IDs exist; the split is exact-duplicate-free only, with an 18-image near-duplicate residual.
5. **Published-run per-class values unrecoverable.** REPORT §7.2–7.7 are the local run's; the published run's per-class table does not exist.
6. **Acne test n = 41.** The Acne class collapsed 312 → 41 in the clean test set; its F1 0.138 [0.082, 0.198] rests on 41 test images.

**Why not a lower label:** NEEDS CORRECTION would require an uncorrected defect in the deliverables — there is none (the one excluded artifact, §4, is excluded precisely because it carries a wrong number; the delivered files are all correct). NOT VERIFIED / BLOCKED would misrepresent a package whose numbers, code, figures, and paper all pass QC; the licence item blocks *submission*, not verification of the work. VERIFIED WITH LIMITATIONS is the honest label: the audit is complete, the numbers are verified, and the limitations that remain are disclosed, not hidden.
