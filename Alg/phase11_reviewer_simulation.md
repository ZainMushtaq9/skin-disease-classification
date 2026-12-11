# Phase 11 — Three Independent Journal Reviewers (Simulated) — Project 60: Skin Disease Classification

- **Project:** 60-skin-disease (Dermnet-derived, 23-class, classical ML on 59 handcrafted features)
- **Phase 11 worker:** subagent, 8 Dec 2026
- **Inputs read:** `audit_logs/audit_log_60.md` (complete Phases 1–10 record); `working/60/phase2_dataset_audit.md`; `working/60/phase3_code_audit.md`; `working/60/phase4_novelty.md`; `working/60/phase5_6_model_validation.md`; `working/60/phase7_8_graphs_consistency.md`; `working/60/phase9_10_domain_robustness.md`; `kaggle-original/60-skin-disease/github/REPORT.md`; `kaggle-original/60-skin-disease/github/README.md`.
- **Method:** simulation only. No number, citation, or DOI in this document is new. Every reviewer concern traces to a cited audit finding (phase + section). Where the audit phases disagree, the later/corrected value is used and the disagreement is flagged, not hidden.
- **Scope warning — source-file truncation:** the Phase 9+10 file on disk (`phase9_10_domain_robustness.md`, 27,001 B) ends mid-sentence at §9.10 sentence 6(b) ("Generalis…") followed by a literal `[truncated 14025 chars]` marker. Its §9.10 sentences 7–9 and the Phase 10 body are therefore **not available in that file**. Phase 10 numbers used here are taken from the audit log's Phase 10 summary (which records them in full: 2,116 errors, Seborrheic Keratoses sink, per-class CIs, calibration values, worst-case bound 0.3691) and from the Phase 5+6 file. Nothing from the missing tail has been reconstructed or guessed. The missing tail should be recovered or re-written before Phase 12, because R3's clinical-validity concerns rest partly on it.
- **Arithmetic correction carried forward:** Phase 5+6 §6.4 states a worst-case bound of 0.3708, computed as (1,265−18)/3,363. Phase 10 flags this as an arithmetic inconsistency (numerator and denominator mixed) and corrects it to **0.3691** (1,248/3,381). This document uses **0.3691** throughout, per the audit-log coordinator note.
- **Simulation disclaimer (read first): this is a simulated review, not a real peer review, and it does not guarantee acceptance at any venue.** No reviewer here is a real person, no journal has seen this manuscript, and a favourable simulated verdict is not evidence that a real editor or reviewer will accept the paper. The verdicts below are only as strong as the audit record they rest on.

## 0. Verified numbers every reviewer used (do not dispute; do not re-derive)

| Quantity | Local run | Published run |
|---|---|---|
| Test accuracy (n = 3,381) | **0.3741** (1,265/3,381) | **0.3736** (1,263/3,381) |
| 5-fold CV | **0.3718 ± 0.0096** (folds 0.3752, 0.3721, 0.3877, 0.3638, 0.3603) | **0.3767 ± 0.0083** (folds 0.3752, 0.3811, 0.3904, 0.3676, 0.3693) |
| Macro-F1 | **0.3370** | **0.3351** |
| Weighted-F1 | 0.3659 | 0.3644 |
| Demo (first 3 test rows, all Acne) | 2/3 | 0/3 |
| Wilson 95% CI, test accuracy | [0.3580, 0.3906] | [0.3574, 0.3900] |
| Bootstrap 95% CI, macro-F1 (10k, seed 42) | [0.3170, 0.3549] | not computable (no published-run predictions saved) |

Dataset: 19,559 JPG, 23 classes, listed train 15,557 / test 4,002; cleaned 17,826 (14,445 / 3,381) after removing 1,733 = 978 rows in 476 cross-class md5 conflicts + 755 duplicate extras, including 545 leaked test rows (400 as duplicate extras + 145 as conflict rows). Licence: **Unknown** (stated verbatim on the Kaggle page); source organisation **not stated** on the Kaggle page; research/education only, explicitly **not** clinical diagnosis. Kept model: ExtraTrees, 200 trees, `class_weight="balanced"`, 59 handcrafted features, seed 42. Majority baseline 0.0997. Honest deep bar on the same listed split: Batista et al. InceptionV3 **66.79%** test / macro-F1 0.644; Aboulmira et al. DenseNet **68.97%** Top-1.

## Verdicts at a glance

| Reviewer | Verdict | One-line reason |
|---|---|---|
| R1 — Technical | **Major revision** | Code reproduces bit-exact and the pipeline is sound, but there is no tuning, no CNN comparator, no validation split, three figures are unreadable or mislabelled, and the REPORT is stale relative to the corrected notebook. |
| R2 — Statistical & Methodological | **Reject-and-resubmit** | The headline estimate is selection-influenced (test used for selection; no validation split), the kept-model lead is not significant, and no uncertainty was reported — the validation design must be redone, which is new analysis, not a text edit. |
| R3 — Domain Expert & Journal Editor | **Major revision** (with a desk-reject warning for clinical venues) | The contribution is real but narrow and methodological, the novelty claims are false as written, and the work has no clinical validity — it can only survive reframed as a dataset-audit/benchmark paper at a methods venue. |

**Consolidated editorial position:** not acceptable as submitted. The manuscript needs the R2 redesign (a validation split or nested CV, with CIs and significance tests reported) plus the R1/R3 text, citation, and figure corrections. If the validation redesign is completed, the decision becomes major revision; without it, R2's reject-and-resubmit stands.

---

# R1 — Technical Reviewer (algorithm selection, architecture, coding correctness, implementation, reproducibility, performance comparison)

## Verdict: Major revision

**Venue reasoning:** the work is technically honest and reproducible — the original notebook re-executes clean from a clean kernel (689.8 s, 0 errors) and reproduces every measured number exactly (Phase 3 §2), and the corrected notebook executes clean (511.2 s, 0 errors) with identical headline numbers (Phase 3 §4). That rules out desk-reject and reject on technical grounds. But the technical package is incomplete in ways a reviewer cannot overlook: no hyperparameter tuning anywhere, no deep-learning comparator on the same split, model selection performed on the test set, and three of eleven figures unusable as printed. All of these are fixable without changing the paper's character, which is why the verdict is major rather than reject-and-resubmit — provided the authors either run the missing comparator or honestly reframe the paper as a benchmark/audit paper that does not need one.

## Major concerns

1. **No hyperparameter tuning for any model — "best" means best of 8 fixed configurations only.** All eight screening models use default or round-number settings; there is no tuning protocol, no search, and no validation-based tuning (Phase 5+6, issue M5; Phase 5+6 §5.8). The REPORT's "best honest model" language (§5.4, §7.1; README, twice) therefore overstates what was established. A technical reviewer will ask why ExtraTrees at 200 trees with default settings is presented as the kept model when no neighbouring configuration was ever tried.
2. **No CNN / transfer-learning comparator was run on the clean split — the single largest technical gap.** Phase 5 §5.1 and §5.8, Phase 4 open item 5, and REPORT §10 item 2 all record this as the highest-value missing experiment. Until a fine-tuned CNN (e.g. Batista's InceptionV3 recipe) is run on the same clean 14,445 / 3,381 split, the classical-vs-deep gap (0.3741 vs 66.79%) is a cross-protocol comparison (different splits), not a head-to-head measurement (Phase 5 §5.1). A reviewer will not accept the gap as a measured result.
3. **Model selection used the held-out test set; there is no validation split.** REPORT §5.4 states this plainly, and Phase 6 §6.2 check 1 rates it FAIL: CV alone would pick RandomForest_default (0.3722) over ExtraTrees (0.3718), and the class-weight choice is also test-driven (balanced CV 0.3718 is *worse* than unweighted CV 0.3740; balanced was chosen because test accuracy and macro-F1 favoured it). The test set is a selection set, not an untouched holdout (Phase 5+6 §6.2 check 1; Phase 6 issue M1). Technically this invalidates the headline as an unbiased holdout estimate.
4. **The kept model's lead is not significant, and the ranking is seed-sensitive.** McNemar ExtraTrees vs RF_default p = 0.364, vs XGBoost p = 0.392; paired-bootstrap macro-F1 CI for ET−XGBoost [−0.0044, +0.0306] includes 0 (Phase 5+6 §5.5, issue M2). The 5-seed test range (0.0115) exceeds both leads (+0.0056, +0.0065) (Phase 5+6 §5.7). The three tree ensembles form a statistical tie at 0.367–0.374 test accuracy (Phase 5+6 §5.5). A technical reviewer will require the "best model" claim to be downgraded to "best point estimate among the 8 screened at fixed settings".
5. **Three of eleven figures fail as printed.** fig05's title claims "(redness of the lesion area)" but the quantity is whole-image excess red — no lesion mask exists anywhere in the notebook (Phase 7 §7.1 fig05). fig09's predicted-label x-axis tick labels overlap into a fully illegible black smear, so the columns cannot be read (Phase 7 §7.1 fig09). fig11's ~8–10 annotations in the dense cluster overlap into unreadable text and two right-edge labels are clipped (Phase 7 §7.1 fig11). A confusion matrix whose column axis cannot be read fails its sole purpose. All figures are ~100 dpi with no `savefig`/`dpi` in the notebook, so the `figures/` export step is undocumented and no vector versions exist (Phase 7 §7.0; Phase 8 minor 8-m6).
6. **The REPORT is stale relative to the corrected notebook.** Phase 3 fixed cells 19, 20, 23, 32 (hard-coded verdict prints, dead ternary fit line, hard-coded summary dict, top-6 correlations printing only 3 pairs) and re-execution regenerated cell 31 as "83–97%", yet REPORT §5.2/§10.1/§12 still describe the original defects as current (Phase 8 major 8-M14). A reviewer comparing paper and code will find the paper describing code that no longer exists.
7. **Feature-set redundancy was never pruned, and the feature mapping in the REPORT is wrong.** Grey features f35–f38 are exact linear functions of RGB, and dropping them *improves* test accuracy to 0.3780 / macro-F1 to 0.3454 (within seed noise, recorded not claimed) (Phase 5+6 §5.6, minor m5). Separately, REPORT §5.3 misdescribes f30–f34 as "excess red, red/green, red/blue, brightness, saturation proxy" — cell 21 actually computes normalised channel differences (Phase 8 major 8-M11). A technical reviewer will ask for the mapping to be corrected and the redundancy to be disclosed or removed with a re-run.
8. **"Leakage-free" is exact-byte-only, and the residual behaves like leakage.** 18 test images (0.53% of clean test) are pixel-near-identical to train images; 17/18 are predicted correctly (94.4% vs 37.41% overall); excluding them drops test accuracy to 0.3711 (−0.0031), worst case 0.3691 (Phase 2 §5; Phase 5+6 §6.4, issue M3; Phase 8 major 8-M8). The headline is not overturned, but the title/abstract wording is technically false without the "exact-duplicate-free (md5)" qualifier.
9. **No uncertainty quantification appears anywhere in REPORT/README.** No CI of any kind occurs in either file (Phase 8 §8.0; Phase 8 major 8-M12). Phase 5+6 computed the first CIs for this project (Wilson local [0.3580, 0.3906]; bootstrap macro-F1 [0.3170, 0.3549]) — a technical reviewer will require them in the paper, not just in the audit.
10. **Inconsistent balancing mechanisms and dead code in the comparison.** XGBoost uses `sample_weight` (balanced) while the other models use `class_weight`; the notebook's own `sw` is computed but never used (Phase 3 cell 22; Phase 5+6 minor m6; Phase 3 cell 23 dead ternary, fixed in the corrected notebook). The scaler is pre-fit before CV, so validation folds contribute to scaler statistics (quantified delta +0.0002, negligible — Phase 6 §6.2 check 3, minor m2). These are individually small, but together they show the comparison protocol was not assembled as one clean design.

## Minor concerns

- Warnings are suppressed wholesale and six imported models are never used in the notebook (Phase 3 cell 1, minor).
- The 7 screening rows in `results_summary.csv` remain hard-coded literals by design, and `cv_std` is blank for SVM (measured 0.0105) and LogReg (measured 0.0076) in both CSVs (Phase 3 §5; Phase 5+6 §5.3, minor m3; Phase 8 minor 8-m10).
- The demo is n = 3, all Acne, version-sensitive (0/3 published vs 2/3 local) (Phase 5+6 §6.5, minor m4; Phase 3 cell 33).
- EDA sampling is first-40-alphabetical per class, not random (Phase 3 cells 13/16, minor).
- The learning curve uses 3-fold CV while the headline CV is 5-fold, and fig08's title does not state this (Phase 5+6 minor m7; Phase 7 §7.1 fig08).
- The CV "±" is the population std (ddof=0): local ±0.0096 (sample 0.0107), published ±0.0083 (sample 0.0093); the convention is unstated (Phase 5+6 minor m1).
- Feature-cache reuse checks only length and image_id set, not split/class/md5; `Image.resize` uses the implicit Pillow default resample filter (Phase 3 cell 21, minor).
- Truncated class-name labels in fig01/fig03/fig04/fig05; fig07 has no numeric cell annotations and fig10 no value labels on bars (Phase 7 §7.1; Phase 8 minors 8-m16, 8-m17).
- REPORT §5.2/§10.1/§12 staleness (see major concern 6) also covers §6.3 listing only 3 correlations where the corrected notebook now prints 6 (Phase 8 minor 8-m8).
- The published run's runtime "30 minutes 26 seconds" is unverified from on-disk artefacts (Phase 8 minor 8-m11).

## Missing experiments (R1)

1. Fine-tuned CNN / transfer-learning comparator on the same clean 14,445 / 3,381 split (Phase 4 open item 5; Phase 5+6 §5.8; REPORT §10 item 2) — highest value.
2. Hyperparameter search for at least the kept model and the two tied tree ensembles, with selection on a validation split (Phase 5+6 issue M5).
3. Perceptual-hash cleaning of the 18 near-duplicate pairs, with the headline re-measured on the cleaned set (Phase 2 §7; Phase 5+6 issue M3).
4. Repeated-seed model comparison to settle whether the top-3 ranking is stable (Phase 5+6 §5.8).
5. A feature-selection / pruning study following the ablation (drop the 4 grey features at minimum) (Phase 5+6 §5.6).
6. Per-class F1 bar chart and listed-vs-clean counts chart from already-computed values (Phase 7 §7.3, priorities 1–2) — figures, not experiments, but a reviewer will ask for them.

## Weak arguments (R1)

- "Best honest model" (REPORT §5.4, §7.1; README) — contradicted by the non-significant lead and the test-based selection (Phase 5+6 M1/M2; Phase 8 M12).
- "The model generalises exactly as well as CV predicts" (REPORT §5.5) — ignores the near-duplicate residual and the unverifiable same-lesion leakage (Phase 9 §9.10 sentence 6).
- "Lightweight model rivals deep learning" or any borrowing of Pattnaik et al.'s conclusion — Pattnaik's classical models rival CNNs on a 4-class balanced task; Project 60's classical model is ~29 points below the honest deep result on this 23-class task (Phase 4 banned-claim 18; Phase 5 §5.1).
- "Explainable" as a property of the model (REPORT §3 gap 1) — the only explanation artefact is a flat top-15 importance list (0.018–0.020) with no per-image explanation (Phase 9 §9.8).
- The 59-feature set presented as a designed whole — it contains exact linear redundancy (grey features) and was never pruned (Phase 5+6 §5.6).

## Potential rejection reasons (R1)

- A reviewer who treats the missing CNN comparator as essential will recommend reject: without it the paper cannot state the classical-vs-deep gap it repeatedly invokes.
- A reviewer who treats test-based selection as fatal to the headline will recommend reject-and-resubmit (this is R2's position; R1 rates it major-revision because the CV numbers already exist and can be led with).
- The three failed figures, if submitted as-is, are sufficient on their own for a major-revision verdict at any venue with figure-quality standards.

## Required corrections (R1)

- Run, or explicitly scope out with a stated limitation, the CNN comparator; do not quote 0.3741 vs 66.79% as a head-to-head gap.
- Add a validation split or nested CV; lead with CV numbers and label test numbers selection-influenced until then.
- Downgrade "best" to "best point estimate among the 8 screened at fixed settings"; report McNemar p = 0.364 / 0.392 and the paired-bootstrap CI.
- Rebuild fig05 (retitle), fig09 (rotate x-labels 45–90° and/or use codes with a legend), fig11 (annotate only outliers); re-export all figures at ≥300 dpi with a documented `savefig` step and vector versions.
- Update REPORT §5.2/§10.1/§12 to describe the corrected notebook; fix §5.3 f30–f34 mapping; fill in SVM/LogReg `cv_std` (0.0105 / 0.0076); add all CIs.
- Qualify every "leakage-free" to "exact-duplicate-free (md5)" and disclose the 18-image residual with its −0.0031 / worst-case 0.3691 effect.

---

# R2 — Statistical & Methodological Reviewer (design, dataset validity, leakage, validation strategy, statistical tests, generalisation, interpretation)

## Verdict: Reject-and-resubmit

**Venue reasoning:** the statistics in this manuscript are honest — every number recomputes exactly, the baselines are verified (majority 0.0997, stratified-random 0.0599, colour-only 0.3271, texture-only 0.2544; Phase 5+6 §5.4), and the audit itself supplied the uncertainty quantification the paper lacks (Wilson and bootstrap CIs, McNemar, paired bootstrap, 5-seed stability). But the *design* that produced the headline is not salvageable by editing: there is no validation split, model selection consumed the test set, and the headline is therefore a selection-influenced estimate, not an unbiased holdout estimate. A new validation design (validation split or nested CV, with selection and calibration on validation only and the test set touched once — Phase 10 open item 4 / Phase 5+6 §6.2) is new analysis that changes the numbers the paper reports. That is the definition of reject-and-resubmit, not revision. R2 would welcome a resubmission with that design in place; the underlying data work (the md5 audit) is strong enough to carry it.

## Major concerns

1. **Test used for tuning — the 8-check tally's only FAIL.** Phase 6 §6.2 check 1: "Selection was by held-out test accuracy with macro-F1 as the headline metric. There is no validation split in this notebook." Consequences measured in Phase 5+6: CV ranking would select RF_default (0.3722), not ExtraTrees (0.3718); the class-weight decision is test-driven (balanced CV 0.3718 < unweighted 0.3740); the 90% quality gate is evaluated on test. The honest correction is a validation split or nested CV (Phase 5+6 issue M1). Until then, test accuracy 0.3741/0.3736 must not be presented as an unbiased holdout estimate.
2. **The kept-model lead is not statistically significant, on either headline metric.** McNemar ET vs RF_default p = 0.364, vs XGBoost p = 0.392; paired-bootstrap macro-F1 CI for ET−XGBoost [−0.0044, +0.0306] includes 0 (Phase 5+6 §5.5, issue M2). The macro-F1 lead over RF_default is significant ([+0.0041, +0.0324]), but the lead over XGBoost is not (P(diff > 0) = 0.929 — suggestive, not conclusive). The paper may claim "best macro-F1 among the screened models" as a point estimate only.
3. **No uncertainty was reported in the manuscript at all.** No CI of any kind appears in REPORT.md or README.md (Phase 8 §8.0). The audit's first CIs — Wilson test accuracy local [0.3580, 0.3906], published [0.3574, 0.3900]; bootstrap macro-F1 [0.3170, 0.3549] (Phase 5+6 §6.3) — must be in the paper, together with the seed sd (±0.0047) and the 5-seed test range 0.3721–0.3836 (Phase 5+6 §5.7). Presenting 0.3741 to four decimals without an interval overstates its precision.
4. **"Leakage-free" is exact-byte-only, and the residual is measurable and behaves like leakage.** 87 pixel-verified close pairs, 27 cross-split, 18 test images (0.53%) in the kept set; 17/18 predicted correctly (94.4% vs 37.41% overall); excluding them gives test 0.3711 (−0.0031) and macro-F1 0.3303 (−0.0067); coherent worst case 0.3691 (Phase 2 §5; Phase 5+6 §6.4; Phase 10 sensitivity). The −0.31-point effect is of the same order as the ExtraTrees lead over RF_default (+0.56 points) (Phase 5+6 §6.4). The 87-pair count is a lower bound (cropping/colour-shift re-encodings may be missed) (Phase 2 §5).
5. **Patient/lesion-level leakage cannot be checked at all — a structural, not fixable, limitation that the paper understates.** No patient, subject, lesion, date, site, skin-tone, or modality IDs exist anywhere in the data (Phase 9 §9.3). Filename "stems" are disease descriptors (559 stems for 3,381 test images), not lesion IDs. Same-lesion leakage at different views/crops is unmeasured, not absent — the Kesimal & Özcan (2026) category, where same-lesion leakage inflated ISIC macro-F1 by +0.155–0.213 (Phase 4 §1 row 18; Phase 9 §9.3). A lesion-grouped split is impossible from these files.
6. **Label noise is a hard lower bound, not a measured ceiling — and the paper mislocates it.** The 476 cross-class conflicts prove ≥2.4% of rows mislabelled (lower bound only); handling was drop-not-adjudicate (Phase 9 §9.4). REPORT §5.2's "no model can score above the label-noise ceiling on this data" is asserted, not measured — no relabelling or noise-rate estimate was done (Phase 4 banned-claim 12; Phase 9 §9.10 sentence 5) — and the ceiling, if one exists, applies to the *listed* labels, while the clean test set has already had all 978 conflict rows removed.
7. **No generalisation evidence beyond this image pool.** Single dataset, single cleaned split, no external validation, no second site/camera/population; the split itself is anomalous (Acne 27.1% test vs ~20% elsewhere) and is the uploader's, not a documented random split (Phase 9 §9.7; Phase 2 §2). Seed stability (±0.005) measures run-to-run noise, not robustness to new data (Phase 9 §9.7). No generalisation claim is defensible (Phase 5+6 §6.6).
8. **Calibration is systematically wrong and the probabilities are unusable for decisions.** Post-hoc refit (Phase 9 §9.6): multiclass Brier 0.7987, log-loss 2.4499, ECE 0.1408 — systematically underconfident (mean max-prob 0.233 vs accuracy 0.374; observed accuracy exceeds confidence in 9/10 bins, gap up to −0.32). A ≤0.5 reject rule would refer 95% of test. Melanoma: mean P(melanoma) 0.145 for true melanoma, only 3/108 exceed 0.5. No probability from this model may be presented as a risk estimate, and no threshold-based triage rule may be derived from it without a fresh calibration study on a validation set (Phase 9 §9.6). The paper currently reports no calibration at all — which is better than reporting these numbers as if they were calibrated, but the limitation must be stated.
9. **The published run cannot be audited below the aggregate level.** REPORT §7.2–7.7 per-class tables, confusion matrix, and feature importance are the local run's; the published run carries only aggregates, and no published-run predictions were saved, so no published macro-F1 CI is computable (Phase 5+6 issue M4; Phase 6 §6.2 check 8). A paper leading with published numbers (0.3736 / 0.3767 / 0.3351) cannot cite local per-class values as the published run's.
10. **The duplicate accounting as presented does not add up.** REPORT §5.6/§6.1/README list 978 + 755 + 545 = 2,278 ≠ 1,733 removed: the 545 leaked test rows are not a subset of the 755 extras (only 400 are; 145 are conflict rows) (Phase 8 major 8-M9; Phase 2 §4). A methodological reviewer will treat an arithmetic error in the paper's central audit table as a credibility problem for the whole audit.

## Minor concerns

- CV "±" is population std (ddof=0), understating fold spread slightly; convention unstated (Phase 5+6 minor m1).
- Scaler pre-fit before CV (delta +0.0002, negligible but methodologically unclean) (Phase 5+6 minor m2).
- Learning curve uses 3-fold CV vs headline 5-fold (Phase 5+6 minor m7).
- Demo n = 3, all Acne, version-sensitive (Phase 5+6 minor m4).
- Grey features redundant (exact linear functions of RGB) (Phase 5+6 minor m5).
- Inconsistent balancing mechanisms across models (Phase 5+6 minor m6).
- Per-class estimates for small classes are imprecise and unstated as such: Acne test n = 41 with recall Wilson CI [0.278, 0.566] — 29 points wide; Hair Loss n = 38 (Phase 9 §9.5; Phase 9 §9.9 TRIPOD+AI sample-size Fail).
- No sample-size justification or power/precision calculation for any class (Phase 9 §9.9).
- EDA statistics are computed on the listed (uncleaned) train split, unstated in REPORT §6.3 (Phase 8 minor 8-m7).
- The class-weight prose (§7.5) omits that balanced weights *lower* local CV (0.3740 → 0.3718) (Phase 8 minor 8-m1).

## Missing experiments (R2)

1. Validation split or nested CV: 60/20/20 stratified train/val/test, or 5-fold outer × 3-fold inner nested CV — selection and calibration on validation only, test touched once (Phase 10 open item 4; Phase 5+6 §6.2 check 1). **This is the resubmission condition.**
2. Perceptual-hash cleaning of the 18 near-duplicate pairs + embedding-similarity grouping to bound same-lesion leakage (Phase 10 open item 2).
3. Expert adjudication / relabelling of a sample of the 476 cross-class conflicts, to measure (not hypothesise) the label-noise ceiling (Phase 10 open item 3; Phase 4 open item 7).
4. Validation-set recalibration (e.g. temperature scaling or isotonic on validation only) before any probability is reported (Phase 10 open item 4; Phase 9 §9.6).
5. Repeated-seed model comparison across the top 3 models (Phase 5+6 §5.8).
6. Published-run per-class values, or explicit labelling of the local-run tables as the verification replicate (Phase 5+6 issue M4).

## Weak arguments (R2)

- "Best honest model" — the lead is not significant and the selection was test-driven (Phase 5+6 M1/M2; Phase 8 M12).
- "The gap is honest capacity … not leakage: the model generalises exactly as well as CV predicts" (REPORT §5.5) — ignores the measured near-duplicate residual and unverifiable same-lesion leakage; also, CV/test agreement is internal consistency on the same pool, not external validity (Phase 9 §9.2 item 4, §9.10 sentence 6).
- "No model can score above the label-noise ceiling" (REPORT §5.2) — hypothesised, not measured; mislocated to the clean test set (Phase 9 §9.4, §9.10 sentence 5).
- "This work fills all five [gaps]" (REPORT §3) — gap 1 is false as written and gap 5 ("no lightweight-model result exists") is overstated (Phase 8 minors 8-m9; Phase 4 §4.1).
- Any sentence attributing specific per-class failures to label noise without evidence — no number in the project separates label noise from model error (Phase 9 §9.4).

## Potential rejection reasons (R2)

- Test-based selection with no validation split is, on its own, a standard reject-and-resubmit ground at methods venues: the headline estimate cannot be trusted as stated, and the fix requires re-running the analysis.
- The non-significant kept-model lead combined with seed-sensitive ranking means the paper's model-choice conclusion does not survive its own statistics.
- The uncheckable patient/lesion leakage plus the Unknown licence and unstated source organisation (Phase 2 §1) together undermine the dataset-validity half of the paper; a reviewer may conclude the dataset cannot support a publishable benchmark without provenance.

## Required corrections (R2)

- Redesign validation (validation split or nested CV) and re-report all headline numbers from the new design; until then, lead with CV 0.3718 (local) / 0.3767 (published) and label test numbers selection-influenced.
- Report Wilson CIs for test accuracy, bootstrap CI for macro-F1, seed sd, McNemar p-values, and paired-bootstrap CIs for every "best" claim.
- Qualify "leakage-free" to "exact-duplicate-free (md5)"; disclose the 18-image residual, the 0.3711 exclusion value, and the 0.3691 worst case; state that patient/lesion-disjointness could not be verified.
- Fix the duplicate accounting (545 = 400 extras + 145 conflicts; 978 + 755 = 1,733).
- Replace the label-noise-ceiling sentence with the measured lower bound (≥2.4% of rows provably mislabelled) and label the ceiling as a hypothesis.
- State the calibration findings (Brier 0.7987, log-loss 2.4499, ECE 0.1408, systematically underconfident) and that no probability is a risk estimate; do not add a threshold/triage rule.

---

# R3 — Domain Expert & Journal Editor (contribution, novelty, literature coverage, domain relevance, scientific significance, limitations, writing quality, journal suitability)

## Verdict: Major revision — with a desk-reject warning for clinical venues

**Venue reasoning:** as a domain expert, R3's first judgement is about what kind of paper this is. It is not a dermatology paper and not a diagnostic paper: the labels are folder names with no biopsy or dermatologist ground truth, several classes bundle malignant with benign conditions, and at 37% accuracy with melanoma recalled at 25% the model cannot support any diagnostic, triage, or screening claim (Phase 9 §9.1–9.2). Any submission to a clinical, dermatology, or diagnostic journal should be **desk-rejected** on scope alone. What it *is* is a methodological/benchmarking paper whose single Strong dimension is the duplicate/label-conflict audit (Phase 4 §5, dimension C). That contribution is real — no prior work did a cross-class duplicate/label-conflict audit or leakage-free classical benchmark on this exact dataset (Phase 4 §3) — and it is the reason the verdict is major revision rather than reject, *provided* the manuscript is reframed as an audit/benchmark paper and sent to a methods venue. The reframing is not cosmetic: the title, abstract, gap, innovation, and limitations sections all currently make claims the evidence does not support.

## Major concerns

1. **The central novelty claim is false as written.** REPORT §3 gap 1 ("No classical baseline exists. Every surveyed result is a deep network.") and §4 innovation 1 ("First classical / handcrafted-feature model on this set.") are FALSE: Gautam & Dhawle (2025, Research Square preprint, full text) applied SVM (72%) and RF (70%) to DermNet images, and Razia et al. (2025) report classical SVM 93.1% on "DermNet" (Phase 4 §0.1, §4.1; Phase 8 major 8-M1; Phase 9 §9.10 sentence 3). This falsifies the paper's central novelty claim in its unqualified form (Phase 8 §8.4). A domain reviewer will check this first, find it, and lose trust in the rest of the manuscript.
2. **The "first macro-F1 headline" claim is false unqualified.** Batista et al. already report macro-F1 0.644 for InceptionV3 on this same 19,559-image listed split (Phase 4 §4.10; Phase 8 major 8-M2; Phase 9 §9.10 sentence 4). The defensible form is "first macro-F1 headline *for a classical / handcrafted-feature model*".
3. **The "83–97% deep-learning bar" misstates the comparable evidence by ~17–29 points.** The only auditable deep results on the same listed split with a held-out test set are Batista 66.79% / macro-F1 0.644 and Aboulmira DenseNet 68.97% Top-1 (Phase 4 §0.2, §2.1). The 90–97% figures use random uncleaned splits, resampling-before-split validation accuracy, or unstated splits — and REPORT's own §3 table lists the custom CNN at 35.23%, below the claimed 83% floor (Phase 8 major 8-M3). The range cherry-picks maxima and must be replaced by per-study numbers with protocols.
4. **Two of six references are unverifiable and must be excluded.** Ref 2 (UMT EfficientNet-B0 93.77%) and ref 5 (ConvNeXt+EVA-02-L 82.86% / 0.8113) could not be verified despite targeted searches; ref 5 also supplies the 82.86% floor of the "83–97%" bar (Phase 4 §0.4; Phase 8 majors 8-M4, 8-M5). Ref 6 (DenseNet 90.5%) is validation accuracy after resampling-before-split, presented as test accuracy (Phase 8 major 8-M6). Ref 4 (DermoAI-CNN 97.30%) omits that the same abstract states 95.65% (Phase 8 major 8-M7). Ref 1's year is wrong (MEDI 2025 proceedings published 2026; cite Singh et al. 2026) (Phase 8 major 8-M13). Zero DOIs appear in §11 (Phase 8 minor 8-m4). A reviewer will treat unverifiable references as a reason to doubt the literature review as a whole.
5. **No clinical validity — TRIPOD+AI/CLAIM clinical-validity half failed.** The project meets the reproducibility half and fails the clinical-validity half: no reference standard, no external validation, no calibration, no subgroup analysis, no utility analysis (Phase 9 §9.9). Outcome = folder name; the 476 cross-class conflicts prove the outcome definition is internally inconsistent; no annotation protocol, annotator, or inter-rater data exists (Phase 9 §9.9). The manuscript must state it is a reproducible benchmark, not a clinically validated model.
6. **The melanoma failure is the paper's most serious domain finding and is underplayed.** Melanoma recall is 25% (Wilson CI [0.178, 0.339]); 41 of 108 melanoma/nevi images are called benign seborrheic keratoses (Phase 9 §9.1–9.2; Phase 10). The class "Melanoma Skin Cancer Nevi and Moles" mixes melanoma with benign nevi, so a "correct" prediction does not distinguish cancer from a benign mole (Phase 9 §9.4). A triage tool that sends 38% of its melanoma-class images to the benign bucket is not a triage tool (Phase 9 §9.2). Any hint of diagnostic, triage, or screening utility must be removed, and the melanoma result must be foregrounded in the limitations.
7. **No subgroup or fairness analysis is possible, and the paper does not say so.** No skin-tone (Fitzpatrick), age, sex, body-site, device, or modality metadata exists; the set mixes clinical photographs, dermoscopy, and histopathology slides without modality labels (Phase 9 §9.7). This is the single largest domain gap for a dermatology reader (Phase 9 §9.7).
8. **Explainability is claimed but not delivered.** The only explanation artefact is a flat top-15 importance list (0.018–0.020) with no per-image explanation; the 59 features are whole-image statistics that cannot say where in an image the evidence is, or whether the model looked at the lesion at all (Phase 9 §9.8). Batista (Grad-CAM), Pattnaik (SHAP), and Mohan (Grad-CAM + SHAP) all provide stronger, decision-level explanation for the same task. "Explainable" must be replaced by "a fixed, auditable feature list with a global importance ranking".
9. **The error structure is the paper's best domain content and is not used as such.** 2,116 errors (62.6%); Seborrheic Keratoses is the sink — predicted 570 times (16.9% of test vs 10.0% true share), 370 errors (17.5%) end there; top pairs Actinic→SebK 50, Melanoma→SebK 41/108, Psoriasis→SebK 40, Psoriasis↔Eczema 38+31 (Phase 10). Weakest Cellulitis F1 0.123 [0.027, 0.225] (recall 0.072, predicted only 12 times), Acne 0.138 [0.082, 0.198] (precision 0.083, 188 FP vs 17 TP); best Nail Fungus 0.688 [0.636, 0.737], Hair Loss 0.603 [0.453, 0.727]; 21/23 classes have F1 CI entirely <0.50, 3 entirely <0.30 (Phase 10). An editor will want this failure analysis — with per-class CIs — moved to the centre of the paper, and the accuracy headline de-emphasised.
10. **Licence Unknown and source organisation unstated — no reuse right is established.** Licence is Unknown on the Kaggle page; no licence file on disk or in the zip; source organisation is not stated on the Kaggle page ("Dermnet collection" is project-asserted, not page-stated) (Phase 2 §1, §7). A journal will require a data-availability/provenance statement the authors currently cannot write honestly without these disclosures — and any redistribution or commercial use is unlicensed on the evidence available.
11. **Writing quality: the manuscript contradicts itself on its own numbers.** The duplicate accounting sums to 2,278 ≠ 1,733 (Phase 8 M9); §7.3 prose says "35 + 32" where the correct pair is "50 + 32" (35 is Tinea→Seborrheic) (Phase 8 major 8-M10); §5.3 misdescribes f30–f34 (Phase 8 M11); the "83–97%" bar contradicts the paper's own §3 table (Phase 8 M3). Figures appear out of numeric order (§7.3 embeds fig09 before §7.4 embeds fig08; §7.6 embeds fig11 before §7.7 embeds fig10), and no figure or table carries a number or caption (Phase 8 minor 8-m5). An editor reads these as signs the manuscript was not proof-read against its own tables.

## Minor concerns

- "This work fills all five [gaps]" (REPORT §3) — gap 5 ("No lightweight-model result exists") is overstated: Gautam & Dhawle's SVM/RF are lightweight classifiers (though fed by VGG16 deep features) (Phase 8 minor 8-m9).
- REPORT §4 innovation 5 wording is garbled: "the kept model trains in seconds at prediction time" (Phase 8 minor 8-m12).
- The "41.3K downloads and 314 notebooks" claim (§6) is unverified from a source checked in the audit (Phase 8 minor 8-m2).
- Gupta et al. cited as 2024; the journal volume is 2025 (online 16 Dec 2024) (Phase 8 minor 8-m3).
- The "Foahom Gouabou 77.53%" attribution flagged in Phase 4 does **not** appear in REPORT.md, README.md, or `novelty_survey.md` (Phase 8 §8.2) — do not add it; the substance of the warning (that paper is ISIC melanoma work) stands.
- The demo (0/3 published, 2/3 local) is reported as an anecdote, which is correct — but a domain reader will still notice it, and it must never be quoted as evidence (Phase 4 banned-claim 17).
- The EDA sample is drawn from the listed (uncleaned) train split, unstated (Phase 8 minor 8-m7).

## Missing experiments (R3)

1. Fine-tuned CNN comparator on the clean split (Phase 4 open item 5) — without it, the paper cannot quantify how much of the published deep scores the 545 leaked copies explain.
2. Expert adjudication of the 476 cross-class conflicts (Phase 4 open item 7; REPORT §10 item 3) — the highest-value domain step; it raises the label ceiling for every model.
3. External validation on a second dataset, or at minimum a modality/skin-tone subgroup analysis — **not obtainable from the current files** (Phase 10 open item 5); if it cannot be done, the limitation must be stated as structural, not as future work the authors will casually complete.
4. Per-image explainability (e.g. lesion-localised features, or a SHAP-style analysis of the tree model) if any clinical-facing claim is ever intended (Phase 10 open item 6).
5. A lesion-localised feature set for the most confused pairs — Seborrheic Keratoses vs Actinic Keratosis and Eczema vs Psoriasis (REPORT §10 item 5).
6. Sensitivity at a fixed specificity / operating-point analysis for the melanoma class — currently absent (Phase 9 §9.2, §9.6); do not attempt without a validation set and calibration.

## Weak arguments (R3)

- "First classical / handcrafted-feature model" and "No classical baseline exists" — false as written (Phase 8 M1; Phase 4 §4.1).
- "First macro-F1 headline on this set" — Batista 0.644 predates it (Phase 8 M2).
- "The published deep-learning bar is 83–97%" — protocol-incomparable range (Phase 8 M3).
- "Full duplicate audit" — exact-duplicate only; near-duplicates were not audited in the project (Phase 9 §9.10 sentence 2(d)).
- "Label-noise ceiling" — hypothesised, not measured (Phase 4 banned-claim 12).
- "Explainable" / "a baseline for practitioners" — unsupported; no per-image explanation, no clinical validity (Phase 9 §9.8, §9.9).
- "Generalises" / "robust" / "externally validated" — no external validation, no second dataset, no repeated-seed analysis in the project (Phase 4 banned-claim 15; Phase 9 §9.7).
- "Beats the custom CNN (35.23%)" as a head-to-head win — different splits; at most "in the same band as the custom CNN's 35.23% on its own split" (Phase 4 banned-claim 6).

## Potential rejection reasons (R3)

- **Desk-reject at any clinical/dermatology/diagnostic venue:** no reference standard, no external validation, 37% accuracy, melanoma recall 25% — the paper is out of scope for a clinical journal regardless of revision.
- **Reject on novelty:** a reviewer who finds Gautam & Dhawle (2025) will conclude the paper's stated contribution does not exist; the narrowed qualifier must be in the title/abstract, not buried in the limitations.
- **Reject on literature coverage:** two unverifiable references, a misattributed deep-learning bar, a wrong reference year, and zero DOIs together read as an unreliable literature review.
- **Reject on significance:** novelty verdicts are 1 Strong (C methodological/audit), 3 Moderate (D, E, H), 4 Weak (A, F, G, I), 1 None (B), clinical None (Phase 4 §5) — a reviewer at a venue that requires a modelling or clinical contribution will find the paper below its bar even after revision. The paper's only viable claim is methodological.

## Required corrections (R3)

- Rewrite the title, abstract, §3 gap 1, and §4 innovations 1–2 with the narrowed qualifier and the Gautam & Dhawle / Razia / Batista citations; delete refs 2 and 5; fix ref 1 to Singh et al. (2026); add authors and DOIs to all references (verified DOIs only: Gupta 10.1007/s11042-024-20503-5; Prasad 10.2478/fcds-2025-0021; Singh 10.1007/978-3-032-19865-5_21; Gautam preprint 10.21203/rs.3.rs-6722148/v1).
- Replace the "83–97%" bar with per-study numbers and protocols, led by Batista 66.79% / macro-F1 0.644 and Aboulmira 68.97% Top-1, with the protocol caveats for DermoAI-CNN (95.65% in the same abstract; random uncleaned split) and the IJPREMS DenseNet (90.5% is validation accuracy after resampling-before-split).
- Remove every diagnostic/triage/screening/explainable claim; foreground the melanoma recall (25%, 41/108 called benign seborrheic keratoses) and the calibration findings in the limitations.
- Add a TRIPOD+AI/CLAIM limitations table (reproducibility half met, clinical-validity half failed) and a data-availability statement disclosing licence Unknown and unstated source organisation.
- Move the per-class failure analysis (with CIs) to the centre of the results; de-emphasise the accuracy headline.

---

# Consolidated revision plan

Counts: **MUST-FIX 14 · SHOULD-FIX 10 · NICE-TO-HAVE 7 · CANNOT-FIX 6** (37 items total). "MUST-FIX" items block any submission. "CANNOT-FIX" items cannot be repaired from the current files and must be disclosed as structural limitations, not promised as future work.

## MUST-FIX (14)

| # | Item (audit trace) | Exact proposed disclosure / correction wording |
|---|---|---|
| M-1 | False "no classical baseline" / "first classical" claims (Phase 4 §4.1; Phase 8 M1) | Replace REPORT §3 gap 1 and §4 innovation 1 with: "No prior classical model using only handcrafted features on the full 23-class set with an exact-duplicate-free (md5) split and a macro-F1 headline was found. Gautam & Dhawle (2025) applied SVM (72%) and Random Forest (70%) to DermNet images on a 4-class subset using VGG16 deep features, and Razia et al. (2025) report a classical SVM at 93.1% on 'DermNet' with an unverifiable protocol; neither is a handcrafted-only, full-23-class, leakage-audited benchmark." |
| M-2 | False "first macro-F1 headline" (Phase 8 M2; Phase 4 §4.10) | Replace with: "First macro-F1 headline for a classical / handcrafted-feature model on this set. Batista et al. previously reported macro-F1 0.644 for a deep (InceptionV3) model on the same listed split." |
| M-3 | Misleading "83–97%" deep bar (Phase 8 M3; Phase 4 §0.2) | Replace every occurrence with: "The only auditable deep results on the same listed 19,559-image split with a held-out test set are Batista et al. (InceptionV3) 66.79% test accuracy / macro-F1 0.644 and Aboulmira et al. (2022) DenseNet 68.97% Top-1. Higher figures reported elsewhere (90–97%) use random uncleaned splits, resampling before splitting, validation accuracy, or unstated splits and are not comparable." |
| M-4 | Unverifiable refs 2 and 5; wrong ref 1 year; validation-as-test ref 6; inconsistent ref 4 (Phase 8 M4–M7, M13) | Delete refs 2 and 5 from the reference list and from the §3 table. Cite Singh et al. (2026) (MEDI 2025 proceedings, published 1 May 2026, LNCS 16427, DOI 10.1007/978-3-032-19865-5_21). Present the IJPREMS DenseNet figure only as: "90.5% validation accuracy, measured after classes were over/under-sampled to 1,405 before the 80:10:10 split." Present DermoAI-CNN only as: "97.30% headline; the same abstract states accuracy 95.65%; random 80:20 split on uncleaned data." Add authors and verified DOIs to every remaining reference. |
| M-5 | Unqualified "leakage-free" incl. title (Phase 8 M8; Phase 2 §5; Phase 5+6 M3) | Replace the title phrase with "Exact-Duplicate-Free (md5) Evaluation" and every "leakage-free" with "exact-duplicate-free (md5)". Add: "After md5 cleaning, 18 test images (0.53% of the clean test set) remain pixel-near-identical to training images; 17 of 18 are predicted correctly. Excluding them, test accuracy is 0.3711 (worst case 0.3691) and macro-F1 is 0.3303. Patient/lesion-disjointness could not be verified: no patient, subject, or lesion identifiers exist in the data." |
| M-6 | Duplicate accounting sums to 2,278 ≠ 1,733 (Phase 8 M9) | Replace §5.6/§6.1/README accounting with: "1,733 images removed in total: 978 rows whose image content appears under more than one class label, plus 755 duplicate extra copies. Of the 545 test rows whose md5 also occurs in train, 400 were removed as duplicate extras and 145 as cross-class conflict rows." |
| M-7 | Wrong §7.3 prose "35 + 32" (Phase 8 M10) | Replace with: "Seborrheic Keratoses and Actinic Keratosis are confused in both directions (50 + 32 images)." (35 is Tinea → Seborrheic Keratoses.) |
| M-8 | Wrong §5.3 f30–f34 mapping (Phase 8 M11) | Replace with: "5 colour ratios (f30–f34: normalised channel-difference means — mean((g−r)/(g+r)), mean((b−g)/(b+g)), mean((r−b)/(r+b)), mean(2g−r−b), mean(max−min))." |
| M-9 | No CIs anywhere; "best" overstated; test-based selection undisclosed as a limitation (Phase 8 M12; Phase 5+6 M1/M2) | Add to the abstract and §7.1: "Test accuracy 0.3736 (published run; Wilson 95% CI [0.3574, 0.3900]); local run 0.3741 (Wilson 95% CI [0.3580, 0.3906]); macro-F1 0.3351 published, 0.3370 local (bootstrap 95% CI [0.3170, 0.3549]). ExtraTrees is the best point estimate among the 8 screened models at fixed settings; its lead over RandomForest (default) and XGBoost is not statistically significant (McNemar p = 0.364 and p = 0.392). Model selection used the held-out test set; there is no validation split, so the test figures are selection-influenced and the cross-validation means (0.3767 published, 0.3718 local) are the unbiased estimates for the fixed configuration." |
| M-10 | Label-noise ceiling asserted, not measured (Phase 9 §9.10 sentence 5; Phase 4 banned-claim 12) | Replace REPORT §5.2 with: "The 476 cross-class conflicts prove at least 476 rows (≥2.4% of 19,559) are mislabelled — a lower bound on the label-error rate. No relabelling or noise-rate estimation was done, so no label-noise ceiling on achievable accuracy has been measured; the ceiling is a hypothesis, not a result. The per-class F1 values may partly reflect label noise, but no number in this work separates label noise from model error." |
| M-11 | "Generalis­es exactly as well as CV predicts" / "not leakage" (Phase 9 §9.10 sentence 6) | Replace REPORT §5.5 with: "CV (0.3767 published; 0.3718 local) and test (0.3736; 0.3741) agree, which is internal consistency on this same image pool, not external validity. The agreement does not rule out leakage: 18 near-duplicate test images remain (see M-5), and same-lesion leakage at different views cannot be checked." |
| M-12 | Clinical/diagnostic/triage/explainable language (Phase 9 §9.1–9.2, §9.8) | Delete every diagnostic, triage, screening, "clinical-grade", "supports dermatologists", and "explainable" claim. Add: "This model is for research and education only, not for clinical diagnosis. Melanoma recall is 0.25 (41 of 108 melanoma/nevi images called benign seborrheic keratoses). The model is a fixed, auditable feature list with a global importance ranking; it provides no per-image explanation and cannot show why it assigned any label." |
| M-13 | Figures fig05, fig09, fig11 unusable as printed (Phase 7 §7.1) | Retitle fig05 to "Excess red index by class (whole-image mean, 2R − G − B)". Rebuild fig09 with x-axis labels rotated 45–90° (and/or abbreviated codes with a legend) so every predicted class is readable. Rebuild fig11 annotating only outliers (Hair Loss, Nail Fungus, Acne, Cellulitis, Seborrheic Keratoses) with leader lines or a numbered key. Re-export all figures at ≥300 dpi with a documented `savefig` step; add vector (PDF/SVG) versions. |
| M-14 | REPORT stale vs corrected notebook (Phase 8 M14) | Rewrite REPORT §5.2/§10.1/§12 to describe the corrected notebook: cells 19, 20, 23, 32 fixed (computed values replace hard-coded literals; top-6 correlations now print 6 pairs); cell 31 regenerated as "83–97%" — and then apply M-3 to that range as well. List all 6 correlations (brightness–mean_G 0.984, brightness–mean_R 0.952, std_B–std_G 0.941, brightness–mean_B 0.928, mean_G–mean_R 0.920, std_R–std_G 0.919). |

## SHOULD-FIX (10)

| # | Item (audit trace) | Proposed wording / action |
|---|---|---|
| S-1 | Validation redesign — validation split or nested CV (Phase 5+6 M1; Phase 10 open item 4) | Run 60/20/20 stratified train/val/test (or 5-fold outer × 3-fold inner nested CV); selection and calibration on validation only; test touched once. Re-report headline numbers from the new design. (R2's resubmission condition; if done, the decision becomes major revision.) |
| S-2 | CNN comparator on the clean split (Phase 4 open item 5; Phase 5+6 §5.8) | Run a fine-tuned CNN (e.g. Batista's InceptionV3 recipe) on the clean 14,445 / 3,381 split, including a run measuring how much of the published deep scores the 545 leaked copies explain. Until then, do not state the classical-vs-deep gap as head-to-head. |
| S-3 | Perceptual-hash cleaning of the 18 near-duplicate pairs (Phase 2 §7; Phase 10 open item 2) | Apply dHash + pixel-verification cleaning (pairs saved in `phase5_6_nearduplicates.json`), re-measure the headline, and report the cleaned numbers alongside the md5-only numbers. |
| S-4 | Published-run per-class values (Phase 5+6 M4) | Either obtain published-run per-class values, or label every §7.2–7.7 table explicitly: "Per-class values are from the local verification run (test 0.3741, macro-F1 0.3370) and are not the published run's; the published run carries only aggregate scores." |
| S-5 | Calibration reporting (Phase 9 §9.6) | Add: "Post-hoc refit probabilities are systematically underconfident (multiclass Brier 0.7987, log-loss 2.4499, ECE 0.1408; mean maximum probability 0.233 vs accuracy 0.374). No probability from this model is a risk estimate, and no threshold-based triage rule is derived from it." Do not add a reject/abstain rule. |
| S-6 | Per-class CIs in the results (Phase 10) | Add bootstrap/Wilson CIs to the §7.2 table, e.g. Cellulitis F1 0.123 [0.027, 0.225]; Acne 0.138 [0.082, 0.198]; Nail Fungus 0.688 [0.636, 0.737]; Hair Loss 0.603 [0.453, 0.727]; and the statement "21/23 classes have F1 CI entirely below 0.50; 3 entirely below 0.30." |
| S-7 | Fill in SVM/LogReg `cv_std` (Phase 5+6 §5.3; Phase 8 minor 8-m10) | Fill in 0.0105 (SVM) and 0.0076 (LogReg) in both CSVs and REPORT §7.1. |
| S-8 | New figures from already-computed values (Phase 7 §7.3) | Add (1) a per-class F1 bar chart for all 23 classes and (2) a listed-vs-clean counts chart showing the Acne 312→41 collapse; then (3) an 8-model comparison chart and (4) a row-normalised confusion matrix from saved predictions. Number all figures/tables and fix the §7.3/§7.4 and §7.6/§7.7 embedding order. |
| S-9 | TRIPOD+AI/CLAIM limitations table + data-availability statement (Phase 9 §9.9; Phase 2 §1) | Add a limitations table stating the reproducibility half is met and the clinical-validity half failed, and: "Dataset licence: Unknown (as stated on the Kaggle page); source organisation is not stated on the Kaggle page; the 'Dermnet collection' attribution is the authors' identification, not a page-stated provenance. No reuse right beyond research/education use is established." |
| S-10 | Expert adjudication of a conflict sample (Phase 4 open item 7; Phase 10 open item 3) | Have a dermatologist adjudicate a random sample of the 476 cross-class conflict contents (or state that none was available) and report the adjudicated error rate; use it to replace the hypothesised label-noise ceiling with a measured estimate. |

## NICE-TO-HAVE (7)

| # | Item (audit trace) | Note |
|---|---|---|
| N-1 | Hyperparameter search for the top 3 tree ensembles (Phase 5+6 M5) | Selection on validation only; would strengthen "best point estimate" into a defensible model choice. Not required if the paper is framed as a benchmark. |
| N-2 | Repeated-seed model comparison (Phase 5+6 §5.8) | Settles whether the top-3 ranking is stable across seeds; cheap (5 seeds already measured for ExtraTrees: test 0.3721–0.3836). |
| N-3 | Feature-selection / pruning study (Phase 5+6 §5.6) | Drop the 4 grey features (exact linear functions of RGB; dropping them gives test 0.3780 / macro-F1 0.3454, within seed noise) or run a proper selection study. |
| N-4 | Seed-stability chart + CV-fold plot (Phase 7 §7.3 priorities 5–6) | Visualises the ±0.005 seed noise from already-computed values. |
| N-5 | Lesion-localised features for the most confused pairs (REPORT §10 item 5) | Colour/texture inside the lesion mask rather than whole-image, for Seborrheic Keratoses vs Actinic Keratosis and Eczema vs Psoriasis. Requires segmentation work; do not promise it lightly. |
| N-6 | Kaggle Code-tab live check (Phase 4 open item 4) | Open the Code tabs of `satyearth/vitamin-deficiency` and `shubhamgoel27/dermnet` in a live browser to confirm no prior notebook did this audit; until then the "none found" finding rests on web search only. |
| N-7 | Cosmetic fixes (Phase 8 minors 8-m1, 8-m3, 8-m8, 8-m12, 8-m16, 8-m17) | State the CV ± convention (population std, ddof=0); cite Gupta et al. as 2025; fix "trains in seconds at prediction time"; add value labels to fig10 and numeric annotations to fig07; note the EDA sample is from the listed train split. |

## CANNOT-FIX (6) — disclose as structural limitations, do not promise as future work

| # | Item (audit trace) | Required disclosure wording |
|---|---|---|
| C-1 | Patient/lesion-level leakage uncheckable (Phase 9 §9.3) | "No patient, subject, or lesion identifiers, dates, body-site, age, sex, skin-tone, camera, or modality fields exist in the data. Same-lesion leakage at different views or crops cannot be checked, and a lesion-grouped split is impossible from these files." |
| C-2 | No external validation / subgroup analysis possible from these data (Phase 9 §9.7; Phase 10 open item 5) | "No external validation was performed, and no skin-tone, modality, age, or sex subgroup analysis is possible from the supplied data, which mix clinical photographs, dermoscopy, and histopathology slides without modality labels." |
| C-3 | Labels have no ground truth (Phase 9 §9.4) | "Labels are folder names inherited from a web re-upload. There is no biopsy, dermatologist adjudication, annotation protocol, annotator identity, or inter-rater agreement. Several classes bundle malignant with benign conditions (e.g. 'Melanoma Skin Cancer Nevi and Moles' mixes melanoma with benign nevi)." |
| C-4 | Licence Unknown; source organisation unstated (Phase 2 §1) | See S-9 wording. No reuse right can be established from the evidence available; this cannot be fixed by the authors without the uploader's statement. |
| C-5 | Published-run per-class values do not exist and cannot be recovered (Phase 5+6 M4) | "The published run's predictions were not saved; its per-class values cannot be recomputed. Per-class tables in this paper are the local verification run's." (Unless the published run is re-executed and its predictions saved — in which case it moves to S-4.) |
| C-6 | Acne test set is n = 41 after cleaning (Phase 9 §9.5) | "Acne lost 87% of its listed test images to exact-duplicate removal (270 exact train copies + 1 conflict row); its test F1 (0.138) is estimated on n = 41 with a recall Wilson CI [0.278, 0.566]. No precise claim about Acne specifically is possible from this test set." |

---

# Target venue, fallback, and stretch venue

All three venues were verified by web search in this phase (8 Dec 2026) to publish this kind of work. No venue, impact factor, or acceptance claim beyond what the search results establish is made here.

## Recommended target — Multimedia Tools and Applications (Springer)

**Why it fits (verified):** the journal published Gupta, Nirmal & Mehendale (2025), "Custom CNN architectures for skin disease classification: binary and multi-class performance", *Multimedia Tools and Applications* 84(27):32505–32532, DOI 10.1007/s11042-024-20503-5 — a 23-class DermNet skin-disease classification paper on the same dataset reporting 35.23% accuracy, explicitly discussing multi-class dermatological classification challenges (class imbalance, interclass visual similarity, intraclass variability). The journal's scope covers computer vision, machine learning, and multimedia applications, and its back catalogue includes multiple skin-disease classification papers. The precedent matters: an honest low score (35.23%) on this exact task was publishable there, so a 0.3741 classical benchmark framed as an audit/benchmark paper is within the journal's demonstrated appetite — provided the MUST-FIX corrections are made and the CNN comparator (S-2) or an honest scoping-out is included.

## Fallback — Applied Sciences (MDPI)

**Why it fits (verified):** *Applied Sciences* has published multiple skin-lesion classification papers using handcrafted edge, colour, and texture features and lightweight frameworks (e.g. skin-lesion classification with hybrid CNN edge/colour/texture features, *Appl. Sci.* 2023; hybrid transform-based feature extraction for skin-lesion classification, *Appl. Sci.* 2025; multiclass skin-lesion classification with a lightweight deep-learning framework, *Appl. Sci.* 2022), and it published Kesimal & Özcan (2026), "Quantifying Performance Inflation from Same-Lesion Data Leakage in Skin Lesion Classification", *Appl. Sci.* 16(23):11866 — a leakage-quantification paper directly analogous to Project 60's audit contribution. If *Multimedia Tools and Applications* rejects on significance, *Applied Sciences* is the natural fallback for the audit/benchmark framing.

## Stretch venue — Medical Image Analysis (Elsevier)

**Why it fits (verified):** the journal published Cassidy et al. (2022), "Analysis of the ISIC image datasets: Usage, benchmarks and recommendations", *Medical Image Analysis* 75:102305, DOI 10.1016/j.media.2021.102305 — the direct methodological precedent for Project 60's audit (14,310 duplicates removed from ISIC training data; a duplicate-removal strategy and curated benchmark). A dataset-audit/benchmark paper is therefore in scope.

**Condition for attempting it (all must hold):** (1) the validation redesign (S-1) is completed; (2) the CNN comparator on the clean split (S-2) is run; (3) the perceptual-hash cleaning (S-3) is completed; (4) a dermatologist-adjudicated sample of the cross-class conflicts (S-10) is reported; and (5) the paper is submitted strictly as a dataset-quality and benchmarking study, not as a classification paper. Even then, acceptance is unlikely — the 0.3741 accuracy against a 66.79% auditable deep bar is far below what the journal normally publishes for a classifier, and the audit would need to be the paper's entire contribution. Do not submit here without all five conditions.

**Venues to avoid:** any clinical, dermatology, or diagnostic journal (desk-reject on scope — no reference standard, no external validation, melanoma recall 25%; Phase 9 §9.1–9.2, §9.9). Any venue requiring a modelling or accuracy contribution rather than a methodological one (novelty verdicts: 1 Strong, 3 Moderate, 4 Weak, 1 None, clinical None; Phase 4 §5).

---

# Strongest defensible contribution sentence

> On an exact-duplicate-free (md5) split of the 19,559-image, 23-class Dermnet collection (17,826 images after removing 978 rows whose image carries two different class labels and 755 duplicate copies, including 545 test images that are exact copies of training images), a CPU-only ExtraTrees classifier on 59 handcrafted colour and texture features scored 0.3741 test accuracy (Wilson 95% CI [0.3580, 0.3906]) with macro-F1 0.3370 (bootstrap 95% CI [0.3170, 0.3549]) on the local run (0.3736 and 0.3351 on the published run; 5-fold CV 0.3718 ± 0.0096 local, 0.3767 ± 0.0083 published) — the first classical, exact-duplicate-free benchmark with a macro-F1 headline for a handcrafted-feature model on this dataset, establishing how far handcrafted features alone can go and quantifying the label-noise and leakage problems that also affect the published deep-learning scores; it is a benchmark and audit result for research and education only, not a diagnostic result.

Notes on the sentence: it uses both runs' numbers with the local run first (local per-class tables are the ones available); it claims "first" only with the full qualifier (classical + exact-duplicate-free + macro-F1 headline + handcrafted-feature model + this dataset); it carries the CIs; it claims no accuracy record, no clinical use, no comparison with any deep score whose protocol is unverified, and no unqualified "leakage-free". The 18-image near-duplicate residual (exclusion value 0.3711, worst case 0.3691) is disclosed in the paper body alongside this sentence, not hidden by it.

---

# What the simulation does and does not establish

- It establishes that, on the verified audit record, the manuscript is **not acceptable as submitted** under any of the three reviewer lenses, for reasons that are all traceable to cited audit findings.
- It does **not** establish that the paper will be accepted after revision at any venue, including the recommended target. Real reviewers may raise issues this simulation did not (notably anything in the truncated tail of the Phase 9+10 file), may weigh the same findings differently, and may desk-reject on significance even after the MUST-FIX items are completed.
- It does not authorise submission, publication, or any public modification of the user's Kaggle project. All corrections stay local (audit integrity rules, Section 19).
- Open items carried to Phase 12: recover or re-write the truncated tail of `phase9_10_domain_robustness.md` (§9.10 sentences 7–9 and the Phase 10 body); complete the revision plan above, starting with M-1–M-14 and the R2 validation redesign (S-1).

## Evidence index

- Audit log: `~/workspace/master-research-audit/audit_logs/audit_log_60.md` (Phases 1–10).
- Phase 2: `~/workspace/master-research-audit/working/60/phase2_dataset_audit.md`; Phase 3: `phase3_code_audit.md`; Phase 4: `phase4_novelty.md`; Phases 5+6: `phase5_6_model_validation.md`; Phases 7+8: `phase7_8_graphs_consistency.md`; Phases 9+10: `phase9_10_domain_robustness.md` (truncated on disk — see scope warning above).
- Original report: `~/workspace/kaggle-original/60-skin-disease/github/REPORT.md`, `README.md`.
- Venue verification (web search, 8 Dec 2026): Gupta et al. 2025 in *Multimedia Tools and Applications*, DOI 10.1007/s11042-024-20503-5; *Applied Sciences* skin-lesion classification papers and Kesimal & Özcan 2026, *Appl. Sci.* 16(23):11866; Cassidy et al. 2022 in *Medical Image Analysis* 75:102305, DOI 10.1016/j.media.2021.102305.
- No original file was touched; no notebook was executed in this phase.
