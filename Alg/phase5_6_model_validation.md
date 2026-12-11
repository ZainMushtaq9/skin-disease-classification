# Phases 5 + 6 — Model & Technology Audit and Training & Validation Verification — Project 60: Skin Disease Classification

- **Project:** 60-skin-disease (Dermnet-derived, 23-class, classical ML on 59 handcrafted features)
- **Auditor:** Phases 5+6 worker (subagent), 8 Dec 2026
- **Inputs read:** `audit_logs/audit_log_60.md`, `working/60/phase2_dataset_audit.md`, `working/60/phase3_code_audit.md`, `working/60/phase4_novelty.md`, `kaggle-original/60-skin-disease/github/REPORT.md`, `working/60/60-corrected.ipynb` (cells 21–33 re-read), `models_screening.py`, `models_screening.csv`, `results_summary.csv`
- **Environment:** `~/workspace/venv_nb/bin/python` — Python 3.12, scikit-learn 1.9.1, xgboost 3.4.1, numpy 2.5.5, pandas 3.1.1, scipy 1.18.1 (same environment as the Phase 3 re-execution; published run used scikit-learn 1.6.1)
- **Method:** every number below was recomputed from `features.csv` (read-only) in this pass. No notebook was re-executed; no project file was written. Pre/post-run md5s of `features.csv`, `results_summary.csv`, `results_summary_published.csv`, `models_screening.csv` are identical (`phase5_6_pre_run_md5.txt` vs `phase5_6_post_run_md5.txt` — diff empty).
- **Headline under audit (local run):** ExtraTrees (balanced) test accuracy **0.3741** (n = 3,381), 5-fold CV **0.3718 ± 0.0096**, macro-F1 **0.3370**, weighted-F1 0.3659, demo 2/3. **Published run:** test 0.3736, CV 0.3767 ± 0.0083, macro-F1 0.3351, demo 0/3.

## 0. What this phase verified, in one paragraph

The model comparison is arithmetically honest: an independent refit of all 8 screening models reproduces `models_screening.csv` **exactly (deltas 0.0000 on every metric)**, and the kept ExtraTrees model reproduces the local run exactly (test 0.3741, CV 0.3718 ± 0.0096, macro-F1 0.3370, demo 2/3). The model beats every meaningful baseline by a wide margin (majority 0.0997, stratified-random 0.0599, colour-only 0.3271, texture-only 0.2544). But three findings qualify the paper's conclusions: (1) **model selection used the held-out test set** — there is no validation split, and CV alone would have picked RandomForest_default (0.3722) over ExtraTrees (0.3718); (2) **the kept model's lead over the other tree ensembles is not statistically significant** (McNemar p = 0.36 vs RF_default, p = 0.39 vs XGBoost; paired-bootstrap macro-F1 CI for ET−XGBoost includes 0); and (3) **"leakage-free" is exact-byte-only** — 18 test images (0.53%) are pixel-near-identical to train images, 17/18 predicted correctly, and removing them drops test accuracy to 0.3711. New in this phase: Wilson 95% CIs for test accuracy (local [0.3580, 0.3906]; published [0.3574, 0.3900]), bootstrap 95% CI for macro-F1 ([0.3170, 0.3549], 10k resamples, seed 42), a full feature-group ablation, a 5-seed stability analysis, and a HistGradientBoosting comparator (test 0.3354 — below ExtraTrees).

---

# PHASE 5 — Model & Technology Audit

## 5.1 Is classical ML justified for this 23-class problem?

**Verdict: justified as a CPU-only baseline and audit vehicle; NOT justified as an accuracy-competitive approach, and the paper must not present it as one.**

Evidence, using only Phase 4's verified comparators on this dataset:

| Comparator (Phase 4, verified) | Score on this dataset | What it means for classical ML here |
|---|---|---|
| Batista et al., InceptionV3, listed split, held-out test (full text) | **66.79% test, macro-F1 0.644** | The honest deep bar on the same split is ~29 points above the classical best (0.3741). Transfer learning wins decisively. |
| Aboulmira et al. (2022), DenseNet, 23-class | **68.97% Top-1** | Same conclusion from a second pretrained architecture. |
| Gupta et al. (2025), custom CNN trained from scratch, own splits | **35.23% (23-class)** | The non-pretrained floor. Project 60 (0.3741) sits in the same band — the classical result is a *feature* ceiling, not a modelling failure. |
| Gautam & Dhawle (2025), SVM/RF on VGG16 deep features, 4-class subset | SVM 72%, RF 70% | Classical classifiers are competitive only when fed deep features — i.e. the handcrafted features, not the classifiers, are the bottleneck. |
| Pattnaik et al. (2025), GBDT/RF on handcrafted features, 4-class dermoscopic | GBDT 89%, macro-F1 0.88 | Handcrafted + trees CAN rival compact CNNs on a narrow, clean, balanced task — which makes 0.3741 on 23 messy clinical classes interpretable as a data/feature ceiling. |

So the classical approach is justified for exactly the purpose the REPORT states: a lightweight, CPU-only, rerunnable **lower bound** plus the duplicate-audit vehicle — not for accuracy. The 59-feature set (RGB/HSV/LAB statistics, colour ratios, grey statistics, LBP, HOG, Sobel, all whole-image at 96×96) is a documented, standard descriptor combination; no new descriptor is claimed and none is needed for a baseline. The honest framing, per Phase 4, is: "how far handcrafted features alone can go" — and the answer is 0.3741, roughly half the transfer-learning score. Any sentence implying classical ML is competitive with deep learning on this task is false and belongs on the banned-claims list (Phase 4 §7, items 5 and 18).

**Technology choices assessed:**

- **ExtraTrees / RandomForest (tree ensembles):** appropriate for 59 heterogeneous, partly redundant tabular features; no feature scaling sensitivity; fast on CPU. Correct family for the problem as posed.
- **XGBoost / HistGradientBoosting (gradient boosting):** tried (XGBoost in screening; HistGB added in this audit, §5.4). Both below ExtraTrees here; boosting's advantage (bias reduction) does not materialise on these noisy, weakly separable features.
- **SVM RBF / LogReg / kNN / MLP:** reasonable screening breadth; all clearly worse (test 0.22–0.29). Their inclusion is what makes the "8-model comparison" claim legitimate.
- **No CNN / transfer-learning comparator run:** the single largest gap in the technology audit. It is a *missing experiment*, not a Phase 5 requirement (the task states this explicitly), and it is REPORT §10 item 2 and Phase 4 open item 5. Until a fine-tuned CNN is run on the same clean 14,445 / 3,381 split, the classical-vs-deep gap (0.3741 vs 66.79%) is a cross-protocol comparison (different splits), not a head-to-head measurement.
- **LightGBM:** not available in the audit environment (`import lightgbm` fails); the Project 59 pattern of LightGBM refits could not be replicated. HistGradientBoostingClassifier (scikit-learn's native gradient boosting, imported in notebook cell 1 but never used) is the substitute run here.

## 5.2 Model comparison table

Performance is the **local run** (independently refit in this phase, §5.3) unless marked "published". CV is 5-fold StratifiedKFold on train only. Ranks are by test accuracy / macro-F1 as the REPORT ranks them; statistical significance is assessed in §5.5, not in this table.

| Model | Reason for Selection | Performance (test acc / macro-F1 / CV) | Limitations | Final Decision |
|---|---|---|---|---|
| **ExtraTrees (200 trees, class_weight=balanced) — KEPT** | Best test accuracy and best macro-F1 of the 8 screened; tree ensemble suited to 59 mixed tabular features; CPU-fast; class weights lift minority-class F1 | **0.3741 / 0.3370 / 0.3718 ± 0.0096** (published 0.3736 / 0.3351 / 0.3767 ± 0.0083) | Train acc 1.0000 (memorises train); lead over RF_default/XGBoost is NOT significant (§5.5); selected on the test set (§6.2, check 1); no tuning; per-class F1 < 0.50 for 21/23 classes | **KEEP as the reported model, but downgrade "best" to "best point estimate among the 8 screened at fixed settings".** The honest claim is the macro-F1 lead over RF_default only. |
| XGBoost (300 trees, depth 6, lr 0.08, subsample 0.8, colsample 0.8, sample_weight=balanced) | Standard gradient-boosting comparator; strongest non-tree-ensemble baseline in most tabular tasks | 0.3676 / 0.3237 / 0.3675 ± 0.0072 | Statistically tied with ExtraTrees (§5.5); train 0.9960 (also memorises); slowest model in the comparison (533 s refit; 1,087 s in the original screening log) | **REJECT as kept model, RETAIN as the runner-up comparator.** The ET−XGBoost gap (+0.0065 acc, +0.0132 macro-F1) is within noise. |
| RandomForest (200 trees, default) | Canonical tree-ensemble baseline; the unregularised counterpart to the balanced regularised RF | 0.3685 / 0.3188 / **0.3722 ± 0.0100** | **Highest CV of all models** — CV alone would select this model, not ExtraTrees; macro-F1 lowest of the three tree ensembles; train 1.0000 | **REJECT as kept model, RETAIN as the key counterfactual.** Its CV win is the cleanest evidence that test-based selection changed the outcome (§6.2, check 1). |
| RandomForest (200 trees, max_depth=20, min_samples_leaf=2, class_weight=balanced_subsample) | Regularised + balanced variant: tests whether depth/leaf limits + subsample weights beat the default forest | 0.3529 / 0.3206 / 0.3568 ± 0.0107 | Worst of the tree ensembles on test (−0.0212 vs ExtraTrees, McNemar p = 0.0011); regularisation hurts here | **REJECT.** Regularisation does not help on these features. |
| HistGradientBoosting (300 iters, lr 0.08) — NEW in this audit | Gradient-boosting alternative; notebook cell 1 imports it but never uses it; LightGBM unavailable in this environment | 0.3354 / 0.2734 / 0.3288 ± 0.0067 | Clearly below ExtraTrees (−0.0387 test, McNemar p = 7.1e-07); train 0.9212 (least memorisation, but still far behind) | **REJECT.** Closes the "untried gradient boosting" gap in the original comparison; does not change the ranking. |
| SVM RBF (C=1, class_weight=balanced) | Standard strong classifier for small tabular data; tests whether a margin method beats trees | 0.2736 / 0.2526 / 0.2800 ± 0.0105 | Far below trees (−0.10 test); `cv_std` was blank in both CSVs (recording gap, now measured as 0.0105 in this audit) | **REJECT.** |
| kNN (k=5) | Non-parametric baseline; tests local similarity in feature space | 0.2780 / 0.2493 / 0.2869 ± 0.0079 | Far below trees; 59-dim space with noisy labels defeats neighbourhood methods | **REJECT.** |
| MLP (hidden 128, early stopping, max_iter=300) | Only neural model in the screen; tests whether a learned non-linear map on handcrafted features helps | 0.2940 / 0.2180 / 0.3090 ± 0.0074 | Worst macro-F1 of all (0.2180) despite mid-table accuracy — it sacrifices minority classes; early stopping + 300 iters is an untuned configuration | **REJECT.** |
| LogisticRegression (multinomial, C=1, balanced) | Linear baseline; the floor a non-linear model must clear | 0.2198 / 0.1882 / 0.2314 ± 0.0076 | Worst test accuracy; `cv_std` was blank in both CSVs (now measured as 0.0076); linear model cannot separate these classes | **REJECT as a model; RETAIN as the linear floor.** |

## 5.3 Independent refit of the screening comparison (script B)

All 8 screening models were refit from `features.csv` with the exact hyper-parameters of `models_screening.py` (same scaler fit on train only, same 5-fold StratifiedKFold shuffle/seed 42, same `sample_weight=balanced` for XGBoost). **Every number reproduces exactly: deltas 0.0000 on train, CV, test, macro-F1 and weighted-F1 for all 8 models** (`phase5_6_screening_refit.csv`; predictions in `phase5_6_screening_preds.npz`). Runtime 27 min (XGBoost 533 s dominates). Two recording gaps in the project CSVs are closed by this refit:

- `cv_std` for SVM RBF C=1 = **0.0105** and for LogisticRegression = **0.0076** (blank/NaN in both `models_screening.csv` and `results_summary.csv`). They were computable all along; the screening script's CSV write dropped them. The REPORT's "did not record" explanation is accurate as a description of the files, but the values are now measured and should be filled in.
- The screening rows in `results_summary.csv` match `models_screening.csv` to full precision (verified by the refit, not just by file comparison).

Rankings from the refit: by **CV** — RF_default 0.3722 > ExtraTrees 0.3718 > XGBoost 0.3675 > RF_bal_reg 0.3568 > HistGB 0.3288 > MLP 0.3090 > kNN 0.2869 > SVM 0.2800 > LogReg 0.2314. By **test** — ExtraTrees 0.3741 > RF_default 0.3685 > XGBoost 0.3676 > RF_bal_reg 0.3529 > HistGB 0.3354 > MLP 0.2940 > kNN 0.2780 > SVM 0.2736 > LogReg 0.2198. By **macro-F1** — ExtraTrees 0.3370 > XGBoost 0.3237 > RF_bal_reg 0.3206 > RF_default 0.3188 > HistGB 0.2734 > SVM 0.2526 > kNN 0.2493 > MLP 0.2180 > LogReg 0.1882. The CV ranking and the test ranking disagree at the top — that disagreement is the substance of issue M1 (§6.2).

## 5.4 Baselines — the final model beats every meaningful one

| Baseline | Value | Source / method | Margin vs ExtraTrees (0.3741) |
|---|---|---|---|
| Majority (always Seborrheic Keratoses, 337/3,381) | **0.0997** | Recomputed from clean test class counts (script A) — matches REPORT exactly | +0.2744 |
| Stratified-random (expected accuracy Σ p_i² on test distribution) | **0.0599** | Computed from clean test class counts (script A) | +0.3142 |
| Uniform-random (1/23) | 0.0435 | 1/23 | +0.3306 |
| Colour-only ExtraTrees (f0–f38: RGB+HSV+LAB+ratios+grey) | **0.3271** / macro-F1 0.2943 | Ablation refit (script C) | +0.0470 acc / +0.0427 macro-F1 |
| Texture-only ExtraTrees (f39–f58: LBP+HOG+Sobel) | **0.2544** / macro-F1 0.2016 | Ablation refit (script C) | +0.1197 acc / +0.1354 macro-F1 |
| Best single feature group (RGB only, f0–f17) | 0.2774 / macro-F1 0.2393 | Ablation refit (script C) | +0.0967 acc |
| Best single texture group (LBP only, f39–f48) | 0.1996 / macro-F1 0.1482 | Ablation refit (script C) | +0.1745 acc |

The majority baseline is verified, not assumed: Seborrheic Keratoses is the largest clean test class (337 of 3,381). The model beats it by 27.44 points — the REPORT's "about 27 points" is exact. Colour alone beats texture alone by a wide margin, and neither alone approaches the full 59-feature model: the two families are complementary, which is the positive result of the ablation (§5.6).

## 5.5 Is the kept model's lead real? (McNemar + paired bootstrap)

Test-set predictions from the independent refit (script B) and paired bootstrap (script F, 10k resamples, seed 42):

| Comparison (ExtraTrees vs) | Test-acc diff | McNemar exact p (n=3,381) | Macro-F1 diff | Paired-bootstrap 95% CI (macro-F1) |
|---|---|---|---|---|
| XGBoost | +0.0065 | 0.3921 (ns) | +0.0132 | **[−0.0044, +0.0306] — includes 0** |
| RandomForest_default | +0.0056 | 0.3639 (ns) | +0.0182 | **[+0.0041, +0.0324] — excludes 0** |
| RandomForest_balanced_reg | +0.0212 | 0.0011 | +0.0164 | not computed (McNemar already significant) |
| HistGradientBoosting | +0.0387 | 7.1e-07 | +0.0636 | not computed |
| SVM / kNN / MLP / LogReg | +0.08 to +0.15 | < 1e-22 | +0.08 to +0.15 | not computed |

**Reading:** ExtraTrees is significantly better than 6 of the 8 screened models on test accuracy, but **statistically tied with the other two tree ensembles** (RF_default and XGBoost). On the headline metric (macro-F1), its lead over XGBoost is not significant at 95% (P(diff > 0) = 0.929 — suggestive but not conclusive), while its lead over RF_default is significant (P(diff > 0) = 0.994). The paper may therefore claim "best macro-F1 among the screened models" as a point estimate, but must not claim ExtraTrees is *demonstrated* superior to XGBoost. The three tree ensembles form a statistical tie at the top; the honest statement is that tree ensembles cluster at 0.367–0.374 test accuracy and 0.319–0.337 macro-F1 on these features.

## 5.6 Feature-group ablation (script C)

ExtraTrees (balanced, 200 trees, seed 42), same protocol as the notebook: 5-fold CV on train + test. Full 59-feature reference: CV 0.3718, test 0.3741, macro-F1 0.3370.

**Single-group models (what each family can do alone):**

| Config | k | CV | Test | Macro-F1 | Δ test vs full |
|---|---|---|---|---|---|
| RGB only (f0–17) | 18 | 0.2753 | 0.2774 | 0.2393 | −0.0967 |
| LAB only (f24–29) | 6 | 0.2521 | 0.2579 | 0.2153 | −0.1162 |
| HSV only (f18–23) | 6 | 0.2499 | 0.2452 | 0.2054 | −0.1289 |
| LBP only (f39–48) | 10 | 0.2071 | 0.1996 | 0.1482 | −0.1745 |
| HOG only (f49–56) | 8 | 0.1641 | 0.1588 | 0.1110 | −0.2153 |
| ratios only (f30–34) | 5 | 0.1544 | 0.1559 | 0.1287 | −0.2182 |
| grey only (f35–38) | 4 | 0.1280 | 0.1236 | 0.0956 | −0.2505 |
| Sobel only (f57–58) | 2 | 0.0930 | 0.0938 | 0.0699 | −0.2804 |

No single group comes close to the full set; RGB is the strongest single family, LBP the strongest texture family, Sobel alone is barely above the majority baseline (0.0938 vs 0.0997 — actually *below* it).

**Leave-one-group-out (what each family contributes):**

| Config | k | CV | Test | Macro-F1 | Δ test / Δ macro-F1 vs full |
|---|---|---|---|---|---|
| drop LBP (f39–48) | 49 | 0.3514 | 0.3585 | 0.3206 | **−0.0157 / −0.0164** (largest loss) |
| drop LAB (f24–29) | 53 | 0.3641 | 0.3632 | 0.3248 | −0.0109 / −0.0122 |
| drop ratios (f30–34) | 54 | 0.3695 | 0.3668 | 0.3285 | −0.0074 / −0.0085 |
| drop Sobel (f57–58) | 57 | 0.3653 | 0.3668 | 0.3300 | −0.0074 / −0.0069 |
| drop HSV (f18–23) | 53 | 0.3693 | 0.3682 | 0.3322 | −0.0059 / −0.0048 |
| drop HOG (f49–56) | 51 | 0.3665 | 0.3688 | 0.3312 | −0.0053 / −0.0058 |
| drop RGB (f0–17) | 41 | 0.3693 | 0.3747 | 0.3411 | +0.0006 / +0.0041 |
| drop grey (f35–38) | 55 | **0.3816** | **0.3780** | **0.3454** | **+0.0038 / +0.0084** |

**Reading:** LBP is the most valuable single family (dropping it costs the most), followed by LAB. Every other family's marginal contribution is small (±0.01), which is consistent with the flat feature-importance band (0.018–0.020) in the REPORT — the model uses the whole set diffusely, and no group dominates. Two drop-one results are *better* than the full set (drop grey: test 0.3780, CV 0.3816, macro-F1 0.3454; drop RGB: test 0.3747, macro-F1 0.3411). The grey result is expected, not surprising: the grey features are exact linear functions of RGB (gray = 0.299·R + 0.587·G + 0.114·B, notebook cell 21), so they add zero information and only add noise dimensions for the trees. The gains are small (≤0.0084 macro-F1) and within seed noise (seed sd 0.0046–0.0047, §5.7), so they are **not** claimed as improvements — they are recorded as evidence that the 59-feature set contains redundancy and was never pruned. No feature selection was performed in the project; this ablation is the first such analysis, and it supports a Phase 12 recommendation (drop the 4 grey features, or run a proper selection study) rather than a change to the headline.

## 5.7 Seed stability (script D)

ExtraTrees (balanced, 200 trees), same protocol, seeds 0, 1, 2, 42, 123 (seed changes both the CV fold assignment and the ExtraTrees randomness):

| Seed | CV | Test | Macro-F1 |
|---|---|---|---|
| 0 | 0.3769 ± 0.0078 | 0.3741 | 0.3361 |
| 1 | 0.3718 ± 0.0071 | **0.3836** | 0.3456 |
| 2 | 0.3723 ± 0.0084 | 0.3721 | 0.3380 |
| 42 (reported) | 0.3718 ± 0.0096 | 0.3741 | 0.3370 |
| 123 | 0.3704 ± 0.0073 | 0.3789 | 0.3450 |
| **Mean ± sd** | 0.3726 ± 0.0025 | **0.3766 ± 0.0047** | **0.3403 ± 0.0046** |
| **Range** | 0.0065 | **0.0115** | 0.0095 |

The headline is seed-stable to about ±0.005 (1 sd): test accuracy 0.3721–0.3836 across 5 seeds. Two consequences: (a) the published-vs-local difference (0.3736 vs 0.3741, Δ 0.0005) is far inside seed noise — both runs are the same measurement, and the library-version explanation is sufficient; (b) the **seed range (0.0115) exceeds the ExtraTrees lead over RF_default (0.0056) and over XGBoost (0.0065)** — the model ranking itself is seed-sensitive, which independently corroborates the non-significance finding in §5.5. The paper should report the seed-42 numbers as the primary result and note the ±0.005 seed sd; it must not present the third decimal of 0.3741 as precise.

## 5.8 Missing experiments (recorded, not run)

| Missing experiment | Why it matters | Status |
|---|---|---|
| Fine-tuned CNN / transfer-learning comparator on the same clean 14,445 / 3,381 split (e.g. Batista's InceptionV3 recipe) | The only way to state the classical-vs-deep gap head-to-head; also measures how much of the published deep scores the 545 leaked copies explain | **Not run** (REPORT §10 item 2; Phase 4 open item 5). Highest-value future work. |
| Hyperparameter search for any model | All 8 models use default/round-number settings; "best model" means best at these settings only | **Not run.** No tuning protocol exists in the project. |
| LightGBM refit (Project 59 pattern) | Would complete the gradient-boosting family | **Blocked:** `lightgbm` is not installed in the audit environment. HistGB run instead (§5.2). |
| Feature-selection study (beyond this audit's ablation) | The ablation shows redundancy (grey features); a selection study could shrink the 59-feature set | **Not run in the project.** This audit's ablation is the first analysis. |
| Repeated-seed model comparison (ranking stability across seeds) | §5.7 shows the top-3 ranking is seed-sensitive; a multi-seed comparison would settle it | **Not run.** Single-seed comparison only. |

No CNN was run in this phase: a small transfer-learning comparator would be legitimate future work, not a Phase 5 requirement, and running one here would have needed GPU time and a training protocol the audit does not own. Its absence is recorded as a limitation of the *project*, not of this audit.

---

# PHASE 6 — Training & Validation Verification

## 6.1 The procedure as built (notebook cells 22–25, corrected notebook)

1. **Features:** 59 handcrafted features per image, precomputed in `features.csv` (17,826 × 62, 0 NaN — verified in Phase 2). Split is read from the file's `split` column (train 14,445 / test 3,381); no re-splitting, no shuffling of the split.
2. **Scaling:** `StandardScaler().fit(Xtr)` — fit on the training matrix only; `transform` applied to both splits (cell 22). Verified in code and by refit.
3. **Class weights:** `compute_sample_weight("balanced", ytr)` computed from train only (cell 22) — but **never used** by any fit in the notebook (Phase 3: dead variable `sw`; the kept model gets its balance from `class_weight="balanced"`). The screening script *does* pass `sample_weight=sw` to XGBoost only.
4. **Model selection:** 8 models compared on the held-out test set (test accuracy + macro-F1) and on 5-fold CV; ExtraTrees kept. **No validation split exists.**
5. **CV:** 5-fold `StratifiedKFold(shuffle=True, random_state=42)` on the training set only (cell 23), on the pre-scaled training matrix.
6. **Class-weight check:** unweighted vs balanced ExtraTrees compared on test + CV (cell 24); balanced kept.
7. **Learning curve:** 3-fold CV, train sizes 0.2–1.0 (cell 25).
8. **Final evaluation:** classification report, confusion matrix, per-class F1, top-10 confusions, F1-vs-support, feature importance, 3-sample demo (cells 26–33).
9. **Seed:** 42 everywhere (CV shuffle, ExtraTrees, screening models, learning curve).

## 6.2 The 8 checks — strictly verified

| # | Check | Verdict | Evidence |
|---|---|---|---|
| 1 | Test never used for tuning | **FAIL** | REPORT §5.4 states it plainly: "Selection was by held-out test accuracy with macro-F1 as the headline metric. There is no validation split in this notebook; models were compared on the held-out test set and on CV." Consequences measured in this phase: (a) CV ranking would select **RF_default (0.3722)**, not ExtraTrees (0.3718); (b) the class-weight decision is test-driven — balanced CV (0.3718) is *worse* than unweighted CV (0.3740), and balanced was chosen because test accuracy (0.3741 vs 0.3691) and macro-F1 (0.3370 vs 0.3216) favoured it; (c) the 90% quality gate is evaluated on test. The test set is therefore a *selection* set, not an untouched holdout, and the headline test numbers carry an optimistic selection bias of unquantified size (bounded by the small spread between the top models, and by the seed sd of ±0.005). The honest correction is a validation split or nested CV in Phase 12 — or, at minimum, leading with the CV numbers and labelling the test numbers as selection-influenced. |
| 2 | Feature selection uses no test info | **PASS** | No feature selection was performed in the project: all 59 features are used, for all models. The EDA sampling (first 40 train images per class) uses train only. This audit's ablation (§5.6) was computed *after* the fact and does not feed back into any reported model. Nothing to leak. (Corollary: the redundancy the ablation finds — grey features — was never exploited, so no selection bias arises from it either.) |
| 3 | Scaling / imputation fit on train only | **PASS, with a minor caveat** | Scaler: `StandardScaler().fit(Xtr)` in cell 22 and in the screening script — train only, verified by code read and by exact refit. Imputation: none needed (0 NaN in `features.csv`, verified Phase 2 and in this pass). Caveat (minor, issue m2): the CV in cell 23 runs on the *pre-scaled* training matrix, so the scaler's statistics include the validation folds. Quantified in this phase by re-running CV with the scaler inside each fold: 0.3716 ± 0.0089 vs 0.3718 ± 0.0096 pre-fit — delta **+0.0002**, negligible. The flaw is real but immaterial at n = 14,445. |
| 4 | CV correctly implemented | **PASS, with a reporting note** | 5-fold StratifiedKFold (shuffle, seed 42) on train only; folds reproduce exactly in the independent refit ([0.3752, 0.3721, 0.3877, 0.3638, 0.3603], mean 0.3718). Test accuracy (0.3741) sits inside the fold range, as an honest CV should show. Two notes: (a) the reported "±" is the **population** std (NumPy default, ddof=0) — sample std (ddof=1) is 0.0107 local / 0.0093 published, so the ± understates fold spread slightly (issue m1); (b) the learning curve uses 3-fold CV while the headline uses 5-fold — disclosed, but the two CVs are not the same protocol (issue m7). |
| 5 | Validation independent where required | **PARTIAL** | CV itself is independent of the test set (train only) — that part is clean. But because model selection consumed the test set (check 1), there is no independent validation of the *selected* model anywhere in the project. The CV numbers validate the *procedure* (ExtraTrees at fixed settings generalises as CV predicts: 0.3718 vs 0.3741), not the *selection*. This is the same root cause as check 1, counted once (issue M1). |
| 6 | Duplicates cannot leak between splits | **PARTIAL — exact-byte clean, near-duplicate residual** | Exact-byte: VERIFIED. The md5 audit removes all 545 leaked test rows and all 476 cross-class conflicts (Phase 2, reproduced exactly). Residual: **18 test images (0.53% of the clean test set) are pixel-near-identical to train images** (Phase 2 finding, independently reproduced in this phase — §6.4). The "leakage-free" description is therefore exact-byte-only. Effect on the headline is measured, small, and bounded (§6.4). Structural limit: no patient/subject IDs exist, so same-lesion leakage (the Kesimal/Gröger category) cannot be checked at all. |
| 7 | Results come from actual predictions | **PASS** | Independent refits from `features.csv` reproduce every reported number exactly: all 8 screening models (deltas 0.0000, §5.3), the kept model (test 0.3741, CV 0.3718 ± 0.0096, macro-F1 0.3370, demo 2/3, per-class table identical, top-10 confusion pairs identical — script A), and the class-weight comparison (unweighted: CV 0.3740, test 0.3691, macro-F1 0.3216 — script D). Predictions saved (`phase5_6_predictions_extratrees.csv`, `phase5_6_screening_preds.npz`). Nothing is a typed-in number in the *results*; the hard-coded literals Phase 3 found were in print strings/summary construction, and the corrected notebook removes them. |
| 8 | Reported performance reproducible | **PASS for the local run; qualified for the published run** | Local run: bit-exact on refit (see check 7). Published run (0.3736 / 0.3767 ± 0.0083 / 0.3351): differs from local by 0.0005 test / 0.0049 CV — inside seed noise (seed sd 0.0047, §5.7) and explained by the library version (scikit-learn 1.6.1 vs 1.9.1 changing fold assignment and ExtraTrees tie-breaking). Both runs are honest measurements of the same pipeline. Qualification: the published run's *per-class* values do not exist — REPORT §7.2–7.7 tables are the local run's, labelled as such (issue M4). A paper leading with published aggregates cannot cite local per-class values as the published run's. |

**Check tally: 4 PASS (2, 3, 4, 7 — with minor caveats on 3 and 4), 1 qualified PASS (8), 2 PARTIAL (5, 6), 1 FAIL (1).**

## 6.3 Recomputed headline numbers + confidence intervals

All from the independent refit (script A), local run, n = 3,381 test / 14,445 train:

| Quantity | Point estimate | 95% interval | Method |
|---|---|---|---|
| Test accuracy (local) | **0.3741** (1,265/3,381) | **[0.3580, 0.3906]** | Wilson score interval |
| Test accuracy (published) | **0.3736** (1,263/3,381 — the only integer count consistent with 0.3736 to 4 dp) | **[0.3574, 0.3900]** | Wilson score interval |
| Test accuracy (local, bootstrap) | 0.3741 | [0.3579, 0.3904] | Percentile bootstrap, 10k resamples, seed 42 |
| Macro-F1 (local) | **0.3370** | **[0.3170, 0.3549]** | Percentile bootstrap, 10k resamples, seed 42 (bootstrap mean 0.3358, sd 0.0097) |
| Macro-F1 (published) | 0.3351 | not computable — no published-run predictions exist | — |
| 5-fold CV (local) | 0.3718 ± 0.0096 (ddof=0) | fold range [0.3603, 0.3877] | Folds [0.3752, 0.3721, 0.3877, 0.3638, 0.3603] |
| 5-fold CV (published) | 0.3767 ± 0.0083 (ddof=0) | fold range [0.3676, 0.3904] | Folds [0.3752, 0.3811, 0.3904, 0.3676, 0.3693] |
| Train accuracy | 1.0000 | — | Memorisation artefact (see §6.6) |
| Train–test gap | 0.6259 (local) / 0.6264 (published) | — | — |

Notes: (a) the Wilson and bootstrap intervals for test accuracy agree to ~0.0002, as expected at this n; (b) the macro-F1 bootstrap CI ([0.3170, 0.3549]) is the first uncertainty quantification on the headline metric — the REPORT previously reported no CI of any kind; (c) the published-run Wilson CI assumes k = 1,263 correct, the unique integer consistent with the reported 0.3736; (d) no CI is claimed for the published macro-F1 because the published predictions were never saved — that is itself a reproducibility gap (issue M4's companion: the published run is an aggregate-only record).

## 6.4 Near-duplicate residual leakage — bound on the headline (check 6 detail)

Independently reproduced in this phase (script E): dHash (64-bit, 9×8 grayscale) for all 19,559 images, pixel verification (mean abs diff at 64×64 grayscale < 3/255) of same-dHash pairs with differing md5.

| Measure | Phase 2 | This phase (recomputed) |
|---|---|---|
| Pixel-verified close pairs (diff < 3/255, different md5) | 87 | **87** |
| of which cross-split | 27 | **27** |
| of which same-split | 60 | **60** |
| Close pairs with both members in the kept set | 57 | **57** |
| Kept cross-split close pairs | 18 | **18** |
| Distinct kept test images in cross-split close pairs | 18 (0.53% of clean test) | **18 (0.53%)** |
| Distinct train partners | 18 | **18** |

**Effect on the headline (new measurement):** of the 18 near-duplicate test images, the local ExtraTrees model predicts **17 correctly (94.4%)**, against 37.41% overall accuracy — the near-duplicate subset behaves exactly as leaked images should (the model has effectively seen them). Excluding all 18 from the test set: test accuracy **0.3711** (1,248/3,363), a delta of **−0.0031**. Worst-case bound (all 18 correct only via leakage): **0.3708** (delta −0.0033). Maximum possible inflation if all 18 counted correct: 0.53 points.

**Verdict:** the headline is not overturned — 0.3741 becomes 0.3711 at worst, and both sit inside the Wilson CI [0.3580, 0.3906]. But the residual is *real and measurable*, not hypothetical: a 94.4% hit rate on the leaked subset vs 37.4% overall is the signature of memorisation transfer, and the −0.31-point effect is of the same order as the ExtraTrees lead over RF_default (+0.56 points). Two consequences: (a) the words "leakage-free" in the REPORT title/abstract (§1, §4) must be qualified to "exact-duplicate-free (md5)"; (b) a perceptual-hash cleaning step belongs in Phase 12 — the 18 pairs are saved in `phase5_6_nearduplicates.json` (with per-image prediction outcomes) for exactly that step. The 87-pair count is a lower bound (cropping/colour-shift re-encodings may be missed), as Phase 2 noted.

## 6.5 Per-class performance and the demo (honest record)

Per-class table reproduced exactly from the independent refit (script A; full table in `phase5_6_per_class_extratrees.csv`):

| Class | Precision | Recall | F1 | Support |
|---|---|---|---|---|
| Cellulitis Impetigo and other Bacterial Infections | 0.417 | **0.072** | **0.123** | 69 |
| Acne and Rosacea Photos | **0.083** | 0.415 | 0.138 | 41 |
| Vascular Tumors | 0.386 | 0.142 | 0.207 | 120 |
| Urticaria Hives | 0.450 | 0.170 | 0.247 | 53 |
| Bullous Disease Photos | 0.392 | 0.189 | 0.255 | 106 |
| … (18 classes between 0.26 and 0.44) … | | | | |
| Seborrheic Keratoses and other Benign Tumors | 0.351 | 0.593 | 0.441 | 337 |
| Hair Loss Photos Alopecia and other Hair Diseases | 0.629 | 0.579 | 0.603 | 38 |
| Nail Fungus and other Nail Disease | 0.639 | **0.745** | **0.688** | 200 |

- Weakest classes: **Cellulitis F1 0.123** (recall 0.072 — the model almost never predicts it; only 5 of 69 found) and **Acne F1 0.138** (precision 0.083 — the model massively over-predicts it; Acne is the predicted label for a large share of errors, consistent with its test set collapsing 312 → 41 after cleaning).
- Best classes: Nail Fungus 0.688, Hair Loss 0.603 (despite only 38 test images — support does not determine F1).
- **21 of 23 classes score F1 below 0.50; 0 of 23 above 0.80.** Macro-F1 0.3370, weighted-F1 0.3659.
- Support–F1 correlation 0.384 (reproduced exactly) — weakly positive; the class itself matters more than its size.
- Top confusions (reproduced exactly): Actinic Keratosis → Seborrheic Keratoses 50; Melanoma → Seborrheic Keratoses 41 (of 108 Melanoma images); Psoriasis → Seborrheic Keratoses 40; Psoriasis ↔ Eczema 38 + 31; Seborrheic Keratoses is the sink for 5 of the top 10 confusions. These are the visually closest pairs, and the same pairs carry the label conflicts (§6.2, check 6 context).
- **Demo (first 3 test rows, all Acne):** local run **2/3 correct** (rows 1, 3 correct; row 2 predicted Psoriasis), published run **0/3**. Both are correct records of their runs; the swing is library-version noise on a 3-sample anecdote, and the demo must never be quoted as evidence. The REPORT already labels it an anecdote (§9); this audit confirms the numbers and the all-Acne composition (test rows 0–2 are all "Acne and Rosacea Photos" by the file's ordering).

## 6.6 Overfitting / underfitting / generalisation verdict

- **Train accuracy 1.0000** (ExtraTrees, RF_default) — the trees memorise the 14,445 training images. This is overfitting in the capacity sense, and it is disclosed in the REPORT.
- **But CV (0.3718) and test (0.3741) agree to 0.0023**, and the test score sits inside the CV fold range. The model generalises exactly as well as CV predicts. The gap is therefore **honest capacity on a hard problem, not leakage** — the REPORT's verdict ("ceiling-limited, not overfit in the harmful sense") is supported by the recomputation, with the §6.4 qualification that 0.31 points of the test score is near-duplicate leakage.
- **Learning curve (reproduced):** CV rises steadily with training size (0.2575 → 0.3564 from 1,926 to 9,630 images) while train stays at 1.0; the gap narrows but stays above 0.64. The model is data-limited *and* feature-ceiling-limited: more clean training images would still help, but the ceiling is the feature set plus the label noise (476 cross-class conflicts), not sample size alone.
- **Class-weight effect (reproduced):** balanced weights lift macro-F1 0.3216 → 0.3370 (+0.0154) and test accuracy 0.3691 → 0.3741 (+0.0050), while CV *falls* 0.3740 → 0.3718 (−0.0022). The weights fix minority-class recall at a small CV cost — the trade is real on the headline metric, but the decision was made on test, not CV (issue M1).
- **Generalisation beyond this dataset: none demonstrated.** Single dataset, single cleaned split, no external validation, no second dataset, no skin-tone/modality stratification (no such metadata exists). The seed analysis (§5.7) is the only robustness evidence, and it shows ±0.005 seed noise. No generalisation claim is defensible, and none is made in the REPORT.

## 6.7 Reproducibility verdict

- **Local run: REPRODUCIBLE, bit-exact.** Independent refit reproduces every measured number (all 8 screening models, kept model, CV folds, per-class table, confusion pairs, class-weight comparison, demo). Seed 42 is used consistently; the environment (sklearn 1.9.1) is recorded.
- **Published run: reproducible in substance, not bit-exact.** Δ test 0.0005, Δ CV 0.0049 — inside seed noise, explained by sklearn 1.6.1 vs 1.9.1. The published run's per-class values and predictions were never saved, so the published run cannot be audited below the aggregate level (issue M4).
- **Uncertainty now quantified for the first time:** Wilson CIs for test accuracy, bootstrap CI for macro-F1, seed sd ±0.005, paired-bootstrap CIs for model differences. None of these existed in the REPORT.

---

# ISSUE LIST (Phases 5 + 6)

## Critical (0)

None. No reported headline number is wrong; no result is fabricated; no model was evaluated on data it trained on (exact-byte).

## Major (5)

| # | Issue | Evidence | Required action (Phase 12 / final paper) |
|---|---|---|---|
| M1 | **Model selection used the held-out test set; no validation split exists.** CV ranking would select RF_default (0.3722) over ExtraTrees (0.3718); the class-weight choice is also test-driven (balanced CV 0.3718 < unweighted 0.3740). The test set is a selection set, not an untouched holdout. | REPORT §5.4 (admitted); §5.3 rankings; §6.2 check 1; cell-24 refit | Add a validation split or nested CV; or lead with CV numbers and label test numbers selection-influenced. Do not present test accuracy as an unbiased holdout estimate. |
| M2 | **Kept-model lead over the other tree ensembles is not statistically significant.** McNemar ET vs RF_default p = 0.364, vs XGBoost p = 0.392; paired-bootstrap macro-F1 CI for ET−XGBoost [−0.0044, +0.0306] includes 0. Seed range (0.0115) exceeds the ET leads (+0.0056, +0.0065). | §5.5, §5.7 | Downgrade "best model" to "best point estimate among the 8 screened at fixed settings"; report the tie (tree ensembles 0.367–0.374) and the CIs. |
| M3 | **"Leakage-free" is exact-byte-only.** 18 test images (0.53%) are pixel-near-identical to train images; 17/18 predicted correctly (94.4% vs 37.41% overall); excluding them drops test accuracy to 0.3711 (−0.0031), worst case 0.3708. | §6.4; `phase5_6_nearduplicates.json` | Qualify every "leakage-free" to "exact-duplicate-free (md5)", including the REPORT title/abstract; add a perceptual-hash cleaning step in Phase 12. |
| M4 | **Published-run per-class analysis does not exist.** REPORT §7.2–7.7 tables, confusion matrix and feature importance are the local run's; the published run carries only aggregates (0.3736 / 0.3767 / 0.3351). No published-run predictions were saved, so no published macro-F1 CI is computable either. | REPORT §5.2/§7 (disclosed); §6.2 checks 7–8 | A paper leading with published numbers must either obtain published-run per-class values or label the local-run tables as the verification replicate — never present them as the published run's. |
| M5 | **No hyperparameter tuning was performed for any model.** All 8 models use default/round-number settings; there is no tuning protocol, no search, and no validation-based tuning. "Best model" means best at these fixed settings only. | `models_screening.py` (fixed dicts); §5.8 | Disclose as a limitation; do not claim the comparison identifies the best classical model, only the best of the 8 fixed configurations. |

## Minor (7)

| # | Issue | Evidence |
|---|---|---|
| m1 | CV "±" is the **population** std (NumPy ddof=0), not the sample std: local ±0.0096 (sample 0.0107), published ±0.0083 (sample 0.0093). The ± understates fold spread slightly and the convention is unstated. | §6.3; script A fold checks |
| m2 | Scaler pre-fit on the full training set before CV (cells 22–23, screening script), so validation folds contribute to scaler statistics. Quantified: CV delta +0.0002 — negligible at n = 14,445, but methodologically unclean. | §6.2 check 3; script A |
| m3 | `cv_std` blank (NaN) for SVM and LogReg in both CSVs — a recording gap only. Measured in this audit's refit: SVM 0.0105, LogReg 0.0076. Fill them in. | §5.3; script B |
| m4 | Demo is n = 3, all Acne, version-sensitive (0/3 published vs 2/3 local). REPORT already labels it an anecdote; keep it that way and never quote it as evidence. | §6.5 |
| m5 | Grey features (f35–38) are exact linear functions of RGB (gray = 0.299R + 0.587G + 0.114B); dropping them *improves* test +0.0038 / macro-F1 +0.0084 (within seed noise, not claimed as an improvement). The 59-feature set was never pruned. | §5.6 |
| m6 | Inconsistent balancing mechanisms across the comparison: XGBoost uses `sample_weight` (balanced) while the other models use `class_weight`; the notebook's own `sw` is computed but never used (Phase 3 dead variable). Both are "balanced" handling, but not the same mechanism. | Cell 22–23; `models_screening.py` |
| m7 | Learning curve uses 3-fold CV while the headline CV is 5-fold — disclosed, but the two CVs are different protocols and their values are not directly comparable. | Cell 25; §6.2 check 4 |

**Issue count: 0 critical, 5 major, 7 minor — 12 total (Phases 5+6 only).**

---

# Evidence index

All files under `~/workspace/master-research-audit/working/60/` (originals untouched; pre/post md5 diff empty):

| File | Contents |
|---|---|
| `phase5_6_model_validation.md` (this file) | Phases 5 + 6 report |
| `phase5_6_a.py` + `phase5_6_log_a.txt` | Independent ExtraTrees refit; baselines; Wilson CIs; bootstrap macro-F1 CI (10k, seed 42); CV scaler-in-fold; per-class table; confusion pairs |
| `phase5_6_b.py` + `phase5_6_log_b.txt` | Independent refit of all 8 screening models + HistGradientBoosting; McNemar tests; rankings |
| `phase5_6_c.py` + `phase5_6_log_c_run.txt` | Feature-group ablation (21 configs) |
| `phase5_6_d.py` + `phase5_6_log_d.txt` | 5-seed stability + unweighted ExtraTrees refit |
| `phase5_6_e.py` + `phase5_6_log_e_run.txt` | dHash + pixel-verified near-duplicate recomputation (19,559 images) |
| `phase5_6_f.py` + `phase5_6_log_f.txt` | Paired-bootstrap CIs for ET−XGBoost / ET−RF_default (macro-F1 and test accuracy) |
| `phase5_6_screening_refit.csv` | Refit screening table (8 models + HistGB, full precision) |
| `phase5_6_screening_preds.npz` | Test predictions (yte + 9 models) for McNemar/bootstrap |
| `phase5_6_predictions_extratrees.csv` | ExtraTrees test predictions (y_true, y_pred) |
| `phase5_6_per_class_extratrees.csv` | Per-class precision/recall/F1/support (refit) |
| `phase5_6_ablation.csv` | Full ablation table (21 configs) |
| `phase5_6_seed_stability.csv` | 5-seed CV/test/macro-F1 |
| `phase5_6_nearduplicates.json` | 87 close pairs; 18 kept cross-split pairs with per-image prediction outcomes |
| `phase5_6_yte.npy`, `phase5_6_pred_extratrees.npy` | Saved label/prediction arrays |
| `phase5_6_pre_run_md5.txt`, `phase5_6_post_run_md5.txt` | md5s of the 4 project CSVs before/after — identical |

**Blockers:** none. **Open items carried forward:** the CNN/transfer-learning comparator on the clean split (highest-value missing experiment); the perceptual-hash cleaning step for the 18 near-duplicate pairs; a validation split or nested CV to replace test-based selection; published-run per-class values (or explicit labelling of the local-run tables as the verification replicate).
