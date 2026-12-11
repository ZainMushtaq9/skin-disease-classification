# Phase 12 Verification Log — Project 60 (Skin Disease Classification, Dermnet 23-class)

**Date:** 8 December 2026 (final run 00:42–01:01 UTC; log written 01:05–01:15 UTC)
**Deliverables:** `60-final.ipynb`, `REPORT-corrected.md`, this log, `figures/` (fig01–fig15, PNG + PDF), `results_summary_final_run.csv`
**Venue:** Multimedia Tools and Applications (Springer); fallback Applied Sciences (MDPI); stretch Medical Image Analysis.
**Notebook was NOT re-executed after the delivered run** (coordinator order, 06:03 PKT): all verification below is on the delivered executed notebook.

## 1. Originals integrity (md5, before vs after)

- Pre-run md5: `final/pre_run_md5.txt` (19,628 files, computed 7 Dec 21:56 UTC, matches the Phase-1 baseline).
- Post-run md5: `final/post_run_md5.txt` (computed 8 Dec 01:05 UTC, after the final execution).
- `diff pre_run_md5.txt post_run_md5.txt` → **empty: originals unchanged (19,628 files).**
- Execution sandbox `final/run/`: symlink `download` → original `download/` (read-only source); `features.csv` cache copied into the run dir; `results_summary.csv` written into `run/` only, never into the originals. Copy kept as `final/results_summary_final_run.csv`.

## 2. Final notebook — structure and execution

Source: `working/60/final/60-final.ipynb` (3,510,407 B executed; pre-exec copy `60-final.pre-exec.ipynb`).
Builder: `working/60/build_final.py` (from the Phase 3 corrected notebook, 33 code cells, + 8 new cells 34–41).

- **41 code cells, 0 markdown cells, 0 comment tokens, 0 docstrings** (verified programmatically with nbformat + tokenize on the executed notebook).
- **Execution counts 1–41 sequential, 0 error outputs, 15 inline PNG images** (11 original + 4 new).
- **Runtime 1,127.8 s (~18 min 48 s)**, nbclient, timeout 1,800 s/cell, kernel cwd `final/run/`. `execution_final.log`: "EXECUTION COMPLETED, exit 0, no exception raised".
- Environment (measured in the execution venv `~/workspace/venv_nb`): Python 3.12.3, scikit-learn 1.9.1, XGBoost 3.4.1, pandas 3.1.1, numpy 2.5.5, matplotlib 3.11.2.
- No literal `%%` in any cell output (scanned all 41 cells' stream outputs; one was found in an earlier run in cell 41 and fixed before the final run).

## 3. Headline numbers reproduced (final run vs audit-settled values)

| Quantity | Final run (cell) | Audit value | Match |
|---|---|---|---|
| Test accuracy, ExtraTrees_balanced | 0.3741 (1,265/3,381) (23) | 0.3741 | exact |
| 5-fold CV (train only) | 0.3718 ± 0.0096; folds 0.3752, 0.3721, 0.3877, 0.3638, 0.3603 (23) | 0.3718 ± 0.0096, same folds | exact |
| Macro-F1 / weighted-F1 | 0.3370 / 0.3659 (23) | 0.3370 / 0.3659 | exact |
| Train accuracy / train–test gap | 1.0000 / 0.6259 (23) | 1.0000 / 0.6259 | exact |
| Wilson CI, local test acc | [0.3580, 0.3906] (34) | [0.3580, 0.3906] | exact |
| Wilson CI, published test acc | [0.3574, 0.3900] (34) | [0.3574, 0.3900] | exact |
| Bootstrap macro-F1 CI (10,000 resamples) | [0.3170, 0.3549] (34) | [0.3170, 0.3549] | exact |
| Bootstrap test-acc CI | [0.3579, 0.3904] (34) | [0.3579, 0.3904] | exact |
| McNemar ET vs RF_default (exact p) | 0.3639 (35) | 0.364 | exact |
| McNemar ET vs XGBoost (exact p) | 0.3921 (35) | 0.392 | exact |
| Paired-bootstrap ET−XGBoost macro-F1 CI | [−0.0044, +0.0306] (35) | [−0.0044, +0.0306] | exact |
| Paired-bootstrap ET−RF_default macro-F1 CI | **[+0.0040, +0.0328]** (35) | [+0.0041, +0.0324] | **0.0001–0.0004 difference — see §8** |
| Near-duplicate exclusion | test 0.3711 (1,248/3,363), macro-F1 0.3303, worst case **0.3691** (1,248/3,381), 18/18 matched (36) | 0.3711 / 0.3303 / 0.3691 | exact |
| Redesign split (60/20/20, seed 42) | train 10,695 / val 3,565 / test 3,566 (37) | — | — |
| Redesign validation-selected model | ExtraTrees_balanced: val acc 0.3579, macro-F1 0.3032 (37) | 0.3579 / 0.3032 | exact |
| Redesign test (touched once, n=3,566) | acc 0.3553, Wilson [0.3398, 0.3712], macro-F1 0.3032, weighted-F1 0.3367, bootstrap macro-F1 CI [0.2842, 0.3202] (38) | 0.3553 / [0.3398, 0.3712] / 0.3032 / 0.3367 / [0.2842, 0.3202] | exact |
| Redesign validation-set calibration | Brier 0.8042, log-loss 2.4749, ECE 0.1254, mean max-prob 0.2326 vs val acc 0.3579 (38) | same | exact |
| Ablation drop grey f35–f38 | CV 0.3816, test 0.3780, macro-F1 0.3454 (39) | 0.3780 / 0.3454 | exact |
| Ablation drop LBP f39–f48 | CV 0.3514, test 0.3585, macro-F1 0.3206 (39) | 0.3585 / 0.3206 | exact |
| Demo | 2/3 local (33); published 0/3 (41) | 2/3 / 0/3 | exact |
| SVM cv_std / LogReg cv_std | 0.0105 / 0.0076 (`results_summary_final_run.csv`, cell 32) | 0.0105 / 0.0076 | exact |

Published run disclosed alongside everywhere (test 0.3736, CV 0.3767 ± 0.0083, macro-F1 0.3351); difference is seed noise (5-seed test range 0.3721–0.3836).

## 4. MUST-FIX disposition — 14/14 applied

| # | Item | Where applied | Verified |
|---|---|---|---|
| M-1 | "First classical / no classical baseline" narrowed (Gautam & Dhawle 2025; Razia et al. 2025) | REPORT §3–4 | text present |
| M-2 | "First macro-F1 headline" narrowed (Batista macro-F1 0.644) | REPORT §3–4 | text present |
| M-3 | "83–97%" replaced with auditable per-study numbers (Batista 66.79%/0.644; Aboulmira 68.97% Top-1) | REPORT §2–4, §7, §8; notebook cell 31 | cell 31 output checked |
| M-4 | Refs 2 + 5 deleted; Singh et al. cited as 2026 with DOI; IJPREMS DenseNet as validation accuracy; DermoAI-CNN with both abstract numbers; authors + verified DOIs added | REPORT §3, §11 | references checked |
| M-5 | "Leakage-free" → "exact-duplicate-free (md5)" everywhere incl. title; 18-image residual + patient/lesion disclosure | REPORT §1–2, §5.6, §7.9; notebook cells 36, 41 | 3 remaining "leakage-free" hits in REPORT are all in negated form ("not leakage-free") |
| M-6 | Duplicate accounting: 545 = 400 extras + 145 conflicts; 1,733 removed = 978 cross-class + 755 extras | REPORT §2, §4, §5.6, §6.1; notebook cell 20 | cell 20 output checked |
| M-7 | §7.3 "35 + 32" → "50 + 32" | REPORT §7.3 | text present |
| M-8 | f30–f34 mapping corrected (normalised channel-difference means) | REPORT §5.3 | text present |
| M-9 | CIs added; "best" → best point estimate; McNemar p-values; test-based selection disclosed | REPORT §2, §5.4, §7.1, §7.8; notebook cells 34, 35, 41 | outputs exact (§3) |
| M-10 | Label-noise ceiling → measured ≥2.4% lower bound, ceiling labelled a hypothesis | REPORT §5.2, §8 | text present |
| M-11 | "Generalis­es exactly as well as CV predicts" → internal-consistency wording | REPORT §2, §5.5, §8; notebook cell 24 | cell 24 output checked |
| M-12 | Diagnostic/triage/screening/explainable language removed; melanoma recall + no-per-image-explanation added | REPORT §2, §7.7, §8; notebook cell 41 | cell 41 output checked |
| M-13 | fig05 retitled; fig09 rebuilt with rotated labels; fig11 rebuilt annotating only outliers; all figures at 300 dpi with documented savefig step + PDF vector versions | notebook cells 15, 26, 30, 2; `figures/` | visually verified (§6) |
| M-14 | REPORT §5.2/§10/§12 rewritten to describe the corrected notebook; all 6 correlations listed | REPORT §5.2, §6.3, §10, §12 | fig07 values verified (§6) |

## 5. SHOULD-FIX disposition — 8/10 applied

| # | Item | Disposition |
|---|---|---|
| S-1 | Validation redesign (60/20/20) | **Done** — notebook cells 37–38; REPORT §7.10 (filled with the final-run numbers). |
| S-2 | CNN comparator on the clean split | **Not done** — no CNN run; disclosed as not run in REPORT §10; the classical-vs-deep gap is not stated as head-to-head. |
| S-3 | Perceptual-hash cleaning of the 18 near-duplicate pairs | **Done as sensitivity analysis** — notebook cell 36 re-measures the headline excluding the 18 (0.3711/0.3303/0.3691); the 18 pairs were NOT removed and the model NOT retrained. REPORT §7.9. |
| S-4 | Published-run per-class values labelled unavailable | **Done** — local-run tables labelled throughout (§2, §7, §7.2). |
| S-5 | Calibration reporting, no reject rule | **Done** — REPORT §7.11; notebook cells 38 (validation-set) + post-hoc audit values. |
| S-6 | Per-class CIs in §7.2 table | **Done** — all 23 rows (e.g. Cellulitis F1 0.123 [0.027, 0.225]; Acne 0.138 [0.082, 0.198]; Nail Fungus 0.688 [0.636, 0.737]; Hair Loss 0.603 [0.453, 0.727]); "21/23 classes F1 CI entirely <0.50; 3 entirely <0.30". |
| S-7 | SVM/LogReg cv_std filled in | **Done** — 0.0105 / 0.0076 in REPORT §5.2, §7.1, §12 and in the final notebook's summary CSV. |
| S-8 | Four new figures from already-computed values | **Done** — fig12 per-class F1, fig13 listed-vs-clean, fig14 8-model comparison, fig15 row-normalised confusion matrix; figures/tables numbered in order of appearance. |
| S-9 | TRIPOD+AI/CLAIM limitations table + data-availability statement | **Done** — REPORT §8 (limitations table) + licence Unknown verbatim placeholder (no licence invented). |
| S-10 | Expert adjudication of a conflict sample | **Not done** — no dermatologist was available; disclosed in REPORT §10. |

## 6. Figures — 15 exported, visually checked

All figures exported at **300 dpi** (PNG header 299.9994) with a **PDF vector version** in `final/figures/`; the export step is documented in the notebook (cell 2 `FIGDIR`, `savefig(dpi=300)` + PDF per figure).

| Fig | File | Visual check (final run) |
|---|---|---|
| fig01 | images per class | exported, 300 dpi (not re-viewed; code unchanged from verified run except dpi/export) |
| fig02 | aspect ratio | exported, 300 dpi (as fig01) |
| fig03 | sample images | exported, 300 dpi (as fig01) |
| fig04 | mean RGB | exported, 300 dpi (as fig01) |
| fig05 | excess red | **Viewed: title now "Excess red index by class (whole-image mean, 2R − G − B)"** — M-13 fixed. Y-axis class names truncated at 32 chars (pre-existing minor, same as fig01/fig04/fig12). |
| fig06 | brightness distribution | exported, 300 dpi (as fig01) |
| fig07 | feature correlation | **Viewed: all 121 numeric annotations legible**; six M-14 correlations confirmed (brightness–mean_G 0.98, brightness–mean_R 0.95, std_G–std_B 0.94, brightness–mean_B 0.93, mean_G–mean_R 0.92, std_R–std_G 0.92). |
| fig08 | learning curve | **Viewed: title states "3-fold CV on train"; train curve 1.0, CV curve 0.26→0.36.** |
| fig09 | confusion matrix | **Viewed: x-axis labels rotated 90°, all 23 predicted classes readable; diagonal 17/120/26/20/5/131/30/22/19/31/25/27/149/11/122/20/200/39/120/9/17/27/78; Actinic→SebK 50, Melanoma→SebK 41 visible.** M-13 fixed. |
| fig10 | feature importance | **Viewed: value labels present and readable (f41 0.0200 … f46 0.0180).** |
| fig11 | F1 vs support | **Viewed: only 5 outlier annotations (Hair Loss, Nail Fungus, Acne, Cellulitis, Seborrheic Keratoses), all fully readable — the Seborrheic label was clipped in an earlier run and was fixed by a leftward offset before the final run.** M-13 fixed. |
| fig12 | per-class F1 | **Viewed: sorted bars, Nail Fungus 0.688 top, Cellulitis 0.123 bottom; labels truncated at 32 chars (pre-existing style).** |
| fig13 | listed vs clean | **Viewed: now TEST-split counts (not totals) — the Acne collapse 312→41 is visible as a dramatic bar drop; title "Listed vs clean test images per class (Acne test 312 to 41)".** |
| fig14 | model comparison | **Viewed: 8 models, test accuracy (blue) vs macro-F1 (orange), correct order and values (ExtraTrees 0.3741/0.3370 top).** |
| fig15 | row-normalised confusion matrix | **Viewed: 2-decimal annotations at 6 pt, no overlap — an earlier run's default annotations overlapped into illegibility and were fixed before the final run. Diagonal: Acne 0.41, Actinic 0.44, Nail 0.74, SebK 0.59, Melanoma→SebK 0.38.** |

## 7. NICE-TO-HAVE and CANNOT-FIX disposition

- **N-1** hyperparameter search — not done. **N-2** repeated-seed model comparison — not done (5-seed ExtraTrees range 0.3721–0.3836 already measured in the audit; ranking is seed-sensitive, disclosed in REPORT §10). **N-3** feature pruning — **done as ablation** (cell 39: drop grey 0.3780/0.3454, drop LBP 0.3585/0.3206). **N-4** seed-stability chart + CV-fold plot — not done. **N-5** lesion-localised features — not done (requires segmentation; not promised). **N-6** Kaggle Code-tab live check — not done. **N-7** cosmetic fixes — **partially done**: fig07 numeric annotations + fig10 value labels verified (§6); CV ± convention stated as population std (ddof=0) in REPORT §5.2, §7.1, §12; Gupta et al. cited as 2025.
- **C-1–C-6** (patient/lesion leakage uncheckable; no external validation/subgroups; labels have no ground truth; licence Unknown; published-run per-class values unrecoverable; Acne test n=41) — **all disclosed as structural limitations in REPORT §8** (TRIPOD+AI/CLAIM table) and §10, not promised as future work.

## 8. Residual discrepancies and execution history

1. **Paired-bootstrap ET−RF_default CI: in-notebook [+0.0040, +0.0328] vs audit script [+0.0041, +0.0324].** Difference 0.0001–0.0004, resampling order only; conclusion unchanged (excludes 0). REPORT §7.8 and Appendix A use the in-notebook values and record the audit's values with the reason.
2. **Failed runs before the delivered run (all fixed, none in the delivered notebook):**
   - Run 1 (568.2 s): `ValueError: unsupported format character 'C'` at cell 34 — "95% CI" inside %-formatted prints not escaped. Fixed by escaping to "95%%" in `build_final.py`; rebuilt; static scan clean.
   - Run 2 (848.7 s): OOM-killed (DeadKernelError, oomKills:1) during cell 39 — cells 37/35/39 retained all fitted models. Fixed by a factory-dict restructure (fit one model at a time, `del` + `gc.collect()`, refit only the selected model) plus model deletion in cells 35/39/24 and `plt.close()` in cell 40. Cells 34–38 from Run 2 reproduced the audit values exactly, confirming the restructure did not change results.
   - Run 3 (221.1 s): killed by SIGTERM during cell 9 — VM reboot at ~00:00 UTC (infrastructure restart, not a notebook failure).
   - Run 4 (1,061.8 s): completed, exit 0, 0 errors — but verification of its outputs/figures found four cosmetic defects: cell 41 printed a literal "95%%" (a plain print containing an escaped percent), fig11's Seborrheic Keratoses annotation was clipped at the right edge, fig13 plotted per-class totals instead of test-split counts (the Acne 312→41 collapse was not visible in the bars), and fig15's default row-normalised annotations overlapped into illegibility. All four were fixed in `build_final.py` and the notebook was rebuilt and re-executed.
   - **Final delivered run (1,127.8 s): exit 0, 0 errors, 41 cells exec 1–41, 15 inline PNGs — this is the delivered run; all numbers in §3 are from it.**
3. **Train–test gap in the abstract:** the draft carried 0.6264 (the published run's gap, 1.0000 − 0.3736). Corrected to **0.6259** (local: 1.0000 − 0.3741, as printed by notebook cell 23) during the final report edit.
4. **Audit artifact warning:** `working/60/phase5_6_nearduplicates.json` still contains the wrong `worst_case` field 0.3708 (numerator/denominator mix). Never read it — the notebook loads only the `hits` list and computes 0.3691 live (cell 36).
5. **Pre-existing minor (not fixed, out of scope):** fig05/fig12 y-axis class names are truncated at 32 characters (e.g. "Nail Fungus and other Nail Disea…"). The bars, order, and values are fully readable; the truncation matches the original figures' label style.
6. **REPORT placeholders:** none remain — grep for `RUNTIME`, `to be filled`, `REDESIGN RESULTS`, `PLACEHOLDER`, `0.3708`, `only two positive`, `95%%` in REPORT-corrected.md returns zero hits. §7.10 (redesign) and §12 (runtime 1,127.8 s) are filled with final-run numbers.

## 9. Files delivered

- `working/60/final/60-final.ipynb` (3,510,407 B, executed, 41 cells)
- `working/60/final/60-final.pre-exec.ipynb` (751,334 B)
- `working/60/final/REPORT-corrected.md` (64,934 B)
- `working/60/final/phase12_verification_log.md` (this file)
- `working/60/final/figures/` — fig01–fig15, PNG (300 dpi) + PDF each
- `working/60/final/results_summary_final_run.csv` (564 B; copy of `run/results_summary.csv`)
- `working/60/final/execution_final.log` (run record)
- `working/60/final/pre_run_md5.txt`, `post_run_md5.txt` (identical, 19,628 files)
- `working/60/build_final.py` (notebook builder), `working/60/final/execute_final.py` (nbclient runner)
