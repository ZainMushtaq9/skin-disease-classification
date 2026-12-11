# Skin Disease Classification — Corrected Report

## Revision note

This is the corrected version of the original report, produced in Phase 12 of the Master Research Audit (Project 60). It applies the Phase 11 revision plan: all 14 MUST-FIX items and the feasible SHOULD-FIX items. Local verification-run numbers are primary throughout; published-run numbers are disclosed alongside with the reason for the difference (seed noise / library version). Per-class, confusion, learning-curve and class-weight values are the local verification run's — the published run carries only aggregate scores. Target venue: *Multimedia Tools and Applications* (Springer); fallback: *Applied Sciences* (MDPI). This paper is a benchmark and audit result for research and education only, not a diagnostic result. No submission has been made.

## 1. Title

Skin Disease Classification with Handcrafted Features and an Exact-Duplicate-Free (md5) Evaluation on a 23-Class Dermnet Collection

## 2. Abstract

This report presents a classical machine-learning classifier for skin disease, built from 59 handcrafted colour and texture features extracted from 19,559 clinical photos in 23 classes (the Dermnet collection). The listed train/test split is not clean: an md5 audit finds 978 rows whose image carries two different class labels, and 755 duplicate extra copies. Of the 545 test rows whose md5 also occurs in train, 400 were removed as duplicate extras and 145 as cross-class conflict rows. After removing 1,733 images in total, the clean set is 17,826 images, split 14,445 train / 3,381 test. Eight classical models were tried; the kept model is an ExtraTrees classifier (200 trees, class_weight=balanced). On the local verification run it scores test accuracy 0.3741 (n = 3,381; Wilson 95% CI [0.3580, 0.3906]), test macro-F1 0.3370 (bootstrap 95% CI [0.3170, 0.3549]), weighted-F1 0.3659, and 5-fold cross-validation mean 0.3718 ± 0.0096 on the training set only. On the published run it scores test accuracy 0.3736 (Wilson 95% CI [0.3574, 0.3900]), macro-F1 0.3351, weighted-F1 0.3644, and CV 0.3767 ± 0.0083; the small differences come from the library version (the published run uses scikit-learn 1.6.1, the local run 1.9.1), which changes the StratifiedKFold fold assignment and the ExtraTrees randomness slightly, and are well inside seed noise (5-seed test range 0.3721–0.3836). Train accuracy is 1.0000, a memorisation artefact; the train–test gap is 0.6259, but CV (0.3718) and test (0.3741) agree, which is internal consistency on this same image pool, not external validity. ExtraTrees is the best point estimate among the 8 screened models at fixed settings; its lead over RandomForest (default) and XGBoost is not statistically significant (McNemar p = 0.364 and p = 0.392). Model selection used the held-out test set; there is no validation split in the original design, so the test figures are selection-influenced and the cross-validation means (0.3767 published, 0.3718 local) are the unbiased estimates for the fixed configuration. A validation-redesign analysis (60/20/20 train/validation/test, selection on validation only, test touched once) is reported in Section 7.10. No model reaches 90% on the held-out test, and the shortfall is reported plainly instead of forced. The final prediction demo scores 2 of 3 on the local run and 0 of 3 on the published run. The majority baseline (always predicting Seborrheic Keratoses, 337 of 3,381 test images) scores 0.0997, so the model beats it by about 27 points. The work's contribution is the first classical, exact-duplicate-free benchmark with a macro-F1 headline for a handcrafted-feature model on this collection, with a full duplicate audit — not an accuracy record: the only auditable deep results on the same listed split with a held-out test set are Batista et al. (InceptionV3) 66.79% test accuracy / macro-F1 0.644 and Aboulmira et al. (2022) DenseNet 68.97% Top-1. The model is for research and education only, not for clinical diagnosis. Melanoma recall is 0.25 (41 of 108 melanoma/nevi images called benign seborrheic keratoses).

## 3. Gap

Skin disease is diagnosed from photos, and the published work on this 19,559-image, 23-class Dermnet set is mostly deep learning:

| Work | Models used | Reported score |
|---|---|---|
| Swin-V2 + MViT-V2 stacked ensemble (Singh et al. 2026; MEDI 2025 proceedings, published 1 May 2026) | Swin-V2 + MViT-V2 ensemble | 90% accuracy, weighted F1 0.90 ("unseen data"; split protocol not specified) |
| Custom CNN architectures (Gupta et al. 2025, Multimedia Tools and Applications) | Custom CNN (4 conv blocks) | 23-class: 35.23% accuracy (binary ringworm vs healthy: 98.9%) |
| DermoAI-CNN (Prasad et al. 2025, Foundations of Computing and Decision Sciences) | GAN augmentation + Mask R-CNN + attention CNN | 97.30% headline; the same abstract states accuracy 95.65%; random 80:20 split on uncleaned data, 25,250 images including 5,750 GAN-generated |
| DenseNet CNN (IJPREMS, 2025) | DenseNet CNN, 48 epochs | 90.5% validation accuracy, measured after classes were over/under-sampled to 1,405 before the 80:10:10 split |

The only auditable deep results on the same listed 19,559-image split with a held-out test set are Batista et al. (InceptionV3) 66.79% test accuracy / macro-F1 0.644 and Aboulmira et al. (2022) DenseNet 68.97% Top-1. Higher figures reported elsewhere (90–97%) use random uncleaned splits, resampling before splitting, validation accuracy, or unstated splits and are not comparable. Two works cited in the original report could not be verified despite targeted searches and are excluded from this corrected report: the UMT EfficientNet-B0 93.77% paper and the ConvNeXt+EVA-02-L ensemble 82.86% / 0.8113 Kaggle notebook.

Five gaps follow:

1. No prior classical model using only handcrafted features on the full 23-class set with an exact-duplicate-free (md5) split and a macro-F1 headline was found. Gautam & Dhawle (2025) applied SVM (72%) and Random Forest (70%) to DermNet images on a 4-class subset using VGG16 deep features, and Razia et al. (2025) report a classical SVM at 93.1% on "DermNet" with an unverifiable protocol; neither is a handcrafted-only, full-23-class, leakage-audited benchmark. There is no handcrafted-feature model to tell a practitioner what a lightweight, CPU-only model can do — or where it fails.
2. No work headlines macro-F1 for a classical model. Classes are severely imbalanced (clean test: 38 to 337 images per class). Accuracy alone hides minority-class failure. (Batista et al. previously reported macro-F1 0.644 for a deep InceptionV3 model on the same listed split.)
3. No train/test duplicate audit exists. Dermnet re-uploads are known to contain exact duplicates across splits, and no published number accounts for them.
4. No severe-imbalance handling study exists. No work compares class-weighted against plain training and reports per-class F1.
5. No lightweight-model result on the full 23 classes with handcrafted features only exists. All prior full-23-class results need GPU fine-tuning; there is no CPU-friendly pipeline anyone can rerun. (Gautam & Dhawle's SVM/RF are lightweight classifiers, but they are fed by VGG16 deep features on a 4-class subset.)

This work addresses all five: a classical model on 59 handcrafted features; a macro-F1 headline for a classical model; a full md5 duplicate and label-conflict audit with exact counts; a class-weight comparison; and a CPU-only pipeline.

## 4. Innovation

1. First classical / handcrafted-feature model on this set with an exact-duplicate-free (md5) split and a macro-F1 headline. 59 features per image — RGB/HSV/LAB colour statistics, colour ratios, grey statistics, LBP texture, HOG shape and Sobel edge features — fed to classical classifiers. No deep learning, no GPU. (Qualified as in Section 3, gap 1: Gautam & Dhawle 2025 and Razia et al. 2025 are the prior classical reports, neither handcrafted-only, full-23-class, and leakage-audited.)
2. First macro-F1 headline for a classical / handcrafted-feature model on this set. With 23 imbalanced classes, the report leads with macro-F1 (0.3370 local; 0.3351 published) alongside accuracy (0.3741 local; 0.3736 published), so minority-class failure is visible instead of hidden. Batista et al. previously reported macro-F1 0.644 for a deep (InceptionV3) model on the same listed split.
3. First duplicate and label-conflict audit. Every file is md5-hashed: 476 image contents appear under more than one class label (978 rows, all dropped), 755 duplicate extra copies are removed, and 545 test rows whose md5 also occurs in train are removed — 400 as duplicate extras and 145 as cross-class conflict rows. The worst hit is quantified: Acne test falls from 312 to 41 images.
4. Imbalance handling measured. A class-weight comparison on the kept model (Section 7.5) shows balanced weights lift macro-F1 from 0.3216 to 0.3370 on the local run while test accuracy stays close (0.3691 to 0.3741). Balanced weights lower local CV slightly (0.3740 to 0.3718), so the choice is test-driven and is disclosed as such in Section 7.1.
5. Lightweight, rerunnable pipeline. The full run needs only the standard scientific Python stack on CPU; no GPU and no deep-learning framework.

What this work does NOT claim: it is not the first model on this dataset, not the most accurate (the only auditable deep results on the same listed split are Batista et al. 66.79% and Aboulmira et al. 68.97% Top-1), and not a clinical-grade diagnostic — the labels are noisy (Section 5.2) and the photos are a multi-source collection, not a controlled clinical set. It is not "leakage-free": the evaluation is exact-duplicate-free (md5) only (Section 5.6).

## 5. Methodology

### 5.1 Pipeline

Inventory and counts → file-size and dimension checks → readability check → exact-duplicate audit by md5 (including cross-class label conflicts) → RGB/HSV/LAB/texture EDA on sampled images → readiness check → 59-feature extraction on the clean set → train-only scaler fit → 8-model comparison with 5-fold StratifiedKFold CV on the training set only → best-model selection → class-weight fix → learning curve and overfit check → final test evaluation → confusion analysis → per-class F1 analysis → 3-sample prediction demo → uncertainty quantification (Wilson and bootstrap confidence intervals, McNemar tests, paired-bootstrap intervals) → near-duplicate sensitivity analysis → validation redesign (60/20/20 train/validation/test, selection on validation only, test touched once) → figure export at 300 dpi with PDF vector versions.

### 5.2 Disclosed defects and limitations — read this before the results

**Corrected notebook.** The final notebook (`60-final.ipynb`, 41 code cells, 0 markdown cells, 0 comments, 0 docstrings) is built on the Phase 3 corrected notebook, which fixed the original defects: cells 19, 20, 23 and 32 now compute their values from the run's own variables instead of hard-coded literals (the top-6 correlation print now prints 6 pairs; the EDA verdict prints are computed; the dead ternary fit line in cell 23 is a plain fit; the summary table in cell 32 is built from live run variables). Cell 31 was regenerated in the Phase 3 re-execution and now carries the corrected deep-learning bar (Section 5.2, below). The final notebook additionally fixes the figure generation (Section 5.2, figures), fills in the measured SVM/LogReg `cv_std` values (Section 7.1), and adds the uncertainty, near-duplicate, validation-redesign, ablation and new-figure analyses. The original notebook's defects are described here so the correction is auditable; they are not present in the final notebook.

**Cross-class label conflicts.** 476 image contents appear under more than one class label (978 rows) — the same photo labelled as two different diseases. All 978 rows were dropped. The 476 cross-class conflicts prove at least 476 rows (≥2.4% of 19,559) are mislabelled — a lower bound on the label-error rate. No relabelling or noise-rate estimation was done, so no label-noise ceiling on achievable accuracy has been measured; the ceiling is a hypothesis, not a result. The per-class F1 values in Section 7.2 may partly reflect label noise, but no number in this work separates label noise from model error.

**CV standard deviations.** The screening script did not record a CV standard deviation for SVM RBF C=1 and LogisticRegression, so their `cv_std` was blank in both the published and the local results files. The values have since been measured in the audit refit: SVM 0.0105, LogisticRegression 0.0076. They are filled in throughout this corrected report and in the final notebook's summary table. The reported "±" is the population standard deviation (NumPy default, ddof=0); the sample standard deviation (ddof=1) is 0.0107 local / 0.0093 published, so the "±" understates fold spread slightly.

**Figures and stored outputs are the local run's.** The final notebook's stored text outputs are the local verification run's transcript (test 0.3741, CV 0.3718 ± 0.0096, demo 2 of 3). The published run's transcript shows test 0.3736, CV 0.3767 ± 0.0083, demo 0 of 3. All fifteen figures in `figures/` are the local run's plots, exported at 300 dpi with PDF vector versions by a documented `savefig` step in the notebook. The headline numbers in this report are the local run's; published-run numbers appear only where explicitly labelled as such.

**Quality-gate cell (cell 31).** The original notebook's source printed a deep-learning range of "83–97%" while its stored output said "81–94%". The Phase 3 re-execution regenerated the cell, and the final notebook replaces the range with the auditable numbers (Section 3): Batista et al. 66.79% / macro-F1 0.644 and Aboulmira et al. 68.97% Top-1. No measured number is affected.

### 5.3 Features

59 features per image: 18 RGB statistics (f0–f17: channel means and spreads), 6 HSV statistics (f18–f23), 6 LAB statistics (f24–f29), 5 colour ratios (f30–f34: normalised channel-difference means — mean((g−r)/(g+r)), mean((b−g)/(b+g)), mean((r−b)/(r+b)), mean(2g−r−b), mean(max−min)), 4 grey statistics (f35–f38), 10 LBP texture features (f39–f48), 8 HOG shape features (f49–f56), and 2 Sobel edge features (f57–f58). Every image is resized to 96×96 before feature extraction (texture sampled at 64×64). The feature matrix has 17,826 rows and 0 missing values. The scaler is fitted on the training set only. Note: the grey features (f35–f38) are exact linear functions of RGB (grey = 0.299·R + 0.587·G + 0.114·B), so they add no information; dropping them gives test 0.3780 / macro-F1 0.3454 in the audit ablation, within seed noise, recorded not claimed (Section 7.11). The 59-feature set was never pruned.

### 5.4 Models and selection

Eight models were tried on the same clean split with the same train-only scaler: LogisticRegression (multinomial, C=1.0, class_weight=balanced, max_iter=2000), SVM RBF (C=1.0, class_weight=balanced), RandomForest (200 trees, default), RandomForest (200 trees, max_depth=20, min_samples_leaf=2, class_weight=balanced_subsample), ExtraTrees (200 trees, class_weight=balanced), XGBoost (300 trees, depth 6, learning rate 0.08, subsample 0.8, colsample 0.8, tree_method=hist), kNN (k=5), MLP (hidden layer 128, max_iter=300, early stopping). Selection was by held-out test accuracy with macro-F1 as the headline metric. The final notebook keeps only ExtraTrees — the best point estimate among the 8 screened models at fixed settings. There is no validation split in the original design; models were compared on the held-out test set and on CV. CV alone would have picked RandomForest (default) (0.3722) over ExtraTrees (0.3718), and the class-weight choice is also test-driven (balanced CV 0.3718 is worse than unweighted CV 0.3740; balanced was chosen because test accuracy and macro-F1 favoured it). The test figures are therefore selection-influenced; the validation redesign in Section 7.10 replaces test-based selection with selection on a validation set.

The `results_summary.csv` written by the final notebook is the final run's own output file. Its ExtraTrees row is the run's own measurement (refreshed from the run's computed values by the notebook's summary writer). The other seven rows are the screening run's values, carried into the file unchanged by the same writer — they are identical, to full precision, in the published and local files. The audit refit added a ninth model, HistGradientBoosting (300 iterations, learning rate 0.08; test 0.3354, macro-F1 0.2734), which is reported in Section 7.1 but is not part of the notebook's summary table.

### 5.5 Cross-validation and the overfit check

5-fold StratifiedKFold cross-validation, fitted on the training set only, scaler fitted on the training set only. The learning curve (3-fold CV on train) and the train–CV gap decide the overfit verdict. ExtraTrees trains at 1.0000 and tests at 0.3741, a gap of 0.6259 — the trees memorise the training set. But CV (0.3718) and test (0.3741) agree within 0.003, which is internal consistency on this same image pool, not external validity. The agreement does not rule out leakage: 18 near-duplicate test images remain (Section 5.6), and same-lesion leakage at different views cannot be checked. Verdict: ceiling-limited, not overfit in the harmful sense.

### 5.6 The leakage audit (not a result)

The audit is a cleaning step, not a model result. Every file is md5-hashed (19,559 files, 18,302 unique content hashes). Two removals follow: (1) all 978 rows whose image content appears under more than one class label — dropped outright, because no label can be trusted for them; (2) 755 duplicate extra copies — the train copy is kept, the extra copy is removed. Of the 545 test rows whose md5 also occurs in train, 400 were removed as duplicate extras and 145 as cross-class conflict rows. The clean set is 17,826 images. A score measured on the uncleaned split would be inflated by those 545 leaked test copies.

The evaluation is exact-duplicate-free (md5), not leakage-free. After md5 cleaning, 18 test images (0.53% of the clean test set) remain pixel-near-identical to training images; 17 of 18 are predicted correctly. Excluding them, test accuracy is 0.3711 (worst case 0.3691) and macro-F1 is 0.3303 (Section 7.9). Patient/lesion-disjointness could not be verified: no patient, subject, or lesion identifiers exist in the data. No patient, subject, or lesion identifiers, dates, body-site, age, sex, skin-tone, camera, or modality fields exist in the data. Same-lesion leakage at different views or crops cannot be checked, and a lesion-grouped split is impossible from these files.

## 6. Dataset

The dataset is the Dermnet collection as re-uploaded (satyearth/vitamin-deficiency, updated 2026-11-02): 19,559 JPG images in 23 classes, 1.85 GB, listed as train 15,557 / test 4,002. All files are JPG, all RGB, 0 unreadable, 0 near-black, 0 near-white. Image sizes vary a lot (width 314–720 px, mean 658.3; height 359–1,128 px, mean 544.6); the most common size is 720×472 (4,943 images). Aspect ratio mean 1.281: 5,093 portrait, 14,276 landscape, 190 square-ish. Because sizes vary, every image is resized to 96×96 before feature extraction — no image is used at native size. The image set itself is old and heavily studied; only this re-upload is new.

Dataset licence: Unknown (as stated on the Kaggle page); source organisation is not stated on the Kaggle page; the "Dermnet collection" attribution is the authors' identification, not a page-stated provenance. No reuse right beyond research/education use is established.

| Class | Listed train | Listed test | Listed total |
|---|---|---|---|
| Acne and Rosacea Photos | 840 | 312 | 1,152 |
| Actinic Keratosis Basal Cell Carcinoma and other Malignant Lesions | 1,149 | 288 | 1,437 |
| Atopic Dermatitis Photos | 489 | 123 | 612 |
| Bullous Disease Photos | 448 | 113 | 561 |
| Cellulitis Impetigo and other Bacterial Infections | 288 | 73 | 361 |
| Eczema Photos | 1,235 | 309 | 1,544 |
| Exanthems and Drug Eruptions | 404 | 101 | 505 |
| Hair Loss Photos Alopecia and other Hair Diseases | 239 | 60 | 299 |
| Herpes HPV and other STDs Photos | 405 | 102 | 507 |
| Light Diseases and Disorders of Pigmentation | 568 | 143 | 711 |
| Lupus and other Connective Tissue diseases | 420 | 105 | 525 |
| Melanoma Skin Cancer Nevi and Moles | 463 | 116 | 579 |
| Nail Fungus and other Nail Disease | 1,040 | 261 | 1,301 |
| Poison Ivy Photos and other Contact Dermatitis | 260 | 65 | 325 |
| Psoriasis pictures Lichen Planus and related diseases | 1,405 | 352 | 1,757 |
| Scabies Lyme Disease and other Infestations and Bites | 431 | 108 | 539 |
| Seborrheic Keratoses and other Benign Tumors | 1,371 | 343 | 1,714 |
| Systemic Disease | 606 | 152 | 758 |
| Tinea Ringworm Candidiasis and other Fungal Infections | 1,300 | 325 | 1,625 |
| Urticaria Hives | 212 | 53 | 265 |
| Vascular Tumors | 482 | 121 | 603 |
| Vasculitis Photos | 416 | 105 | 521 |
| Warts Molluscum and other Viral Infections | 1,086 | 272 | 1,358 |
| Total | 15,557 | 4,002 | 19,559 |

Imbalance ratio (largest / smallest class, train) is 6.63: Psoriasis pictures Lichen Planus and related diseases has 1,405 train images, Urticaria Hives 212. 13 of 23 classes have fewer than 500 train images. Every class except Acne has a test share of 20.0–20.2%; Acne and Rosacea Photos is at 27.1% — the first sign of the duplicate problem (Section 6.1).

### 6.1 Noise audit (exact counts)

| Check | Result |
|---|---|
| Corrupt or unreadable images | 0 of 19,559 |
| Non-JPG files | 0 |
| Non-RGB images | 0 |
| Near-black images (mean brightness below 5) | 0 |
| Near-white images (mean brightness above 250) | 0 |
| Same base file name in two places | 703 |
| Images hashed (md5) | 19,559 |
| Unique content hashes | 18,302 |
| Image contents under more than one class label (conflicts) | 476 contents, 978 rows — all dropped |
| Duplicate extra copies removed (train copy kept) | 755 |
| Test rows whose md5 also occurs in train, removed | 545 (400 as duplicate extras, 145 as cross-class conflict rows) |
| Images removed in total | 1,733 (978 + 755) |
| NaN values in the 59-feature matrix | 0 |

### 6.2 Clean set and split

After removing the 1,733 images, the clean set is 17,826 images: train 14,445, test 3,381, all 23 classes in both splits.

| Class | Clean train | Clean test |
|---|---|---|
| Acne and Rosacea Photos | 792 | 41 |
| Actinic Keratosis Basal Cell Carcinoma and other Malignant Lesions | 1,117 | 271 |
| Atopic Dermatitis Photos | 475 | 118 |
| Bullous Disease Photos | 438 | 106 |
| Cellulitis Impetigo and other Bacterial Infections | 277 | 69 |
| Eczema Photos | 1,141 | 259 |
| Exanthems and Drug Eruptions | 362 | 91 |
| Hair Loss Photos Alopecia and other Hair Diseases | 152 | 38 |
| Herpes HPV and other STDs Photos | 297 | 77 |
| Light Diseases and Disorders of Pigmentation | 545 | 136 |
| Lupus and other Connective Tissue diseases | 410 | 102 |
| Melanoma Skin Cancer Nevi and Moles | 448 | 108 |
| Nail Fungus and other Nail Disease | 837 | 200 |
| Poison Ivy Photos and other Contact Dermatitis | 254 | 62 |
| Psoriasis pictures Lichen Planus and related diseases | 1,267 | 306 |
| Scabies Lyme Disease and other Infestations and Bites | 420 | 102 |
| Seborrheic Keratoses and other Benign Tumors | 1,341 | 337 |
| Systemic Disease | 587 | 149 |
| Tinea Ringworm Candidiasis and other Fungal Infections | 1,247 | 301 |
| Urticaria Hives | 208 | 53 |
| Vascular Tumors | 472 | 120 |
| Vasculitis Photos | 407 | 103 |
| Warts Molluscum and other Viral Infections | 951 | 232 |
| Total | 14,445 | 3,381 |

### 6.3 EDA — what separates the classes

The EDA statistics below are measured on sampled images (first 40 training images per class from the listed, uncleaned train split, resized to 96×96; texture on 50 per class at 64×64), from the notebook's executed outputs. Colour alone does not separate the classes: mean R ranges only 100.23–163.14 across classes, and the classes overlap heavily on every channel. The separation comes from a mix of colour and texture.

Mean RGB channel values by class (0–255 scale, sampled):

| Class | mean_R | mean_G | mean_B | std_R | std_G | std_B |
|---|---|---|---|---|---|---|
| Acne and Rosacea Photos | 135.16 | 94.74 | 89.44 | 42.97 | 31.54 | 31.05 |
| Actinic Keratosis Basal Cell Carcinoma and other Malignant Lesions | 136.28 | 96.20 | 91.84 | 38.27 | 33.46 | 31.67 |
| Atopic Dermatitis Photos | 134.39 | 107.34 | 100.26 | 54.63 | 45.77 | 41.87 |
| Bullous Disease Photos | 151.95 | 119.83 | 109.13 | 38.25 | 36.75 | 36.79 |
| Cellulitis Impetigo and other Bacterial Infections | 127.55 | 97.64 | 93.05 | 51.20 | 41.45 | 38.60 |
| Eczema Photos | 128.37 | 93.86 | 88.43 | 52.99 | 41.08 | 37.98 |
| Exanthems and Drug Eruptions | 103.92 | 81.29 | 80.17 | 54.90 | 43.55 | 40.89 |
| Hair Loss Photos Alopecia and other Hair Diseases | 119.30 | 90.72 | 80.01 | 42.71 | 34.34 | 30.57 |
| Herpes HPV and other STDs Photos | 132.14 | 100.08 | 77.06 | 58.93 | 45.77 | 40.21 |
| Light Diseases and Disorders of Pigmentation | 129.37 | 104.16 | 103.95 | 41.50 | 34.99 | 36.90 |
| Lupus and other Connective Tissue diseases | 100.23 | 80.76 | 77.19 | 59.51 | 48.28 | 44.45 |
| Melanoma Skin Cancer Nevi and Moles | 163.14 | 131.35 | 118.02 | 20.03 | 23.48 | 25.04 |
| Nail Fungus and other Nail Disease | 118.99 | 91.69 | 86.05 | 58.28 | 49.36 | 45.61 |
| Poison Ivy Photos and other Contact Dermatitis | 117.56 | 89.23 | 83.51 | 47.57 | 37.14 | 35.05 |
| Psoriasis pictures Lichen Planus and related diseases | 130.43 | 96.87 | 92.47 | 37.80 | 31.06 | 30.41 |
| Scabies Lyme Disease and other Infestations and Bites | 124.61 | 100.29 | 92.65 | 48.68 | 40.52 | 36.92 |
| Seborrheic Keratoses and other Benign Tumors | 124.52 | 100.26 | 99.88 | 42.36 | 37.84 | 37.71 |
| Systemic Disease | 139.87 | 108.32 | 96.97 | 37.94 | 32.99 | 31.14 |
| Tinea Ringworm Candidiasis and other Fungal Infections | 139.95 | 106.22 | 99.20 | 37.22 | 32.43 | 32.06 |
| Urticaria Hives | 138.45 | 104.63 | 98.84 | 62.02 | 48.06 | 45.78 |
| Vascular Tumors | 144.60 | 111.96 | 107.85 | 41.73 | 37.70 | 35.42 |
| Vasculitis Photos | 128.80 | 100.89 | 97.62 | 46.20 | 38.57 | 35.58 |
| Warts Molluscum and other Viral Infections | 145.05 | 108.24 | 96.88 | 45.72 | 37.39 | 35.79 |

Largest single-channel separation: mean_R max–min across classes is 62.91 (Melanoma highest, Lupus lowest); mean_G 50.59 (Melanoma highest, Lupus lowest); mean_B 40.96 (Melanoma highest, Herpes lowest). Melanoma Skin Cancer Nevi and Moles is the brightest class (mean brightness 137.50, LAB L 57.277) and the least saturated (0.285); Lupus and other Connective Tissue diseases is the darkest (mean brightness 86.06, LAB L 35.522). Redness (LAB a*) is highest for Actinic Keratosis (15.675) and lowest for Lupus (8.247); saturation is highest for Herpes HPV and other STDs (0.478). Excess red (2R − G − B) is highest for Herpes (87.130) and Acne (86.147), lowest for Lupus (42.508).

Texture (50 sampled train images per class, 64×64): edge density is highest for Systemic Disease (0.0540) and lowest for Seborrheic Keratoses (0.0301); LBP uniform share is highest for Urticaria Hives (0.9103) and lowest for Melanoma (0.8647). Strongest feature correlations (all six printed by the corrected notebook): brightness–mean_G 0.984, brightness–mean_R 0.952, std_B–std_G 0.941, brightness–mean_B 0.928, mean_G–mean_R 0.920, std_R–std_G 0.919.

Figure 1 — Images per class (listed counts) (`figures/fig01_images_per_class.png`)

Figure 2 — Aspect-ratio distribution (`figures/fig02_aspect_ratio.png`)

Figure 3 — One training image per class (23 classes) (`figures/fig03_sample_images.png`)

Figure 4 — Mean RGB channel values by class (`figures/fig04_mean_rgb.png`)

Figure 5 — Excess red index by class (whole-image mean, 2R − G − B) (`figures/fig05_excess_red.png`)

Figure 6 — Distribution of mean brightness (`figures/fig06_brightness_distribution.png`)

Figure 7 — Correlation between per-image colour statistics, with numeric cell values (`figures/fig07_feature_correlation.png`)

## 7. Results

All headline numbers in this section are from the local verification run (ExtraTrees test 0.3741, CV 0.3718 ± 0.0096, macro-F1 0.3370, weighted-F1 0.3659, demo 2 of 3), unless explicitly labelled as the published run's. The published run scored test 0.3736, CV 0.3767 ± 0.0083 (folds 0.3752, 0.3811, 0.3904, 0.3676, 0.3693), macro-F1 0.3351, weighted-F1 0.3644, demo 0 of 3 — the small differences come from the library version (the published run uses scikit-learn 1.6.1, the local run 1.9.1), which changes the StratifiedKFold fold assignment and the ExtraTrees randomness slightly, and are well inside seed noise (5-seed test range 0.3721–0.3836, seed sd ±0.0047). Per-class, confusion, learning-curve and class-weight numbers in Sections 7.2–7.7 are from the local verification run and are labelled as such; the published run's output file carries only the aggregate scores in Section 7.1, and its per-class values cannot be recomputed because its predictions were not saved.

### 7.1 Model comparison (local verification run)

| Model | Train | CV mean ± std | CV folds | Test | Macro-F1 | Weighted-F1 |
|---|---|---|---|---|---|---|
| ExtraTrees (200 trees, balanced) | 1.0000 | 0.3718 ± 0.0096 | 0.3752, 0.3721, 0.3877, 0.3638, 0.3603 | **0.3741** | **0.3370** | **0.3659** |
| XGBoost (300 trees, depth 6, lr 0.08) | 0.9960 | 0.3675 ± 0.0072 | — | 0.3676 | 0.3237 | 0.3633 |
| RandomForest (200 trees, balanced, regularised) | 0.9985 | 0.3568 ± 0.0107 | — | 0.3529 | 0.3206 | 0.3486 |
| RandomForest (200 trees, default) | 1.0000 | 0.3722 ± 0.0100 | — | 0.3685 | 0.3188 | 0.3545 |
| SVM RBF (C=1, balanced) | 0.3880 | 0.2800 ± 0.0105 | — | 0.2736 | 0.2526 | 0.2756 |
| kNN (k=5) | 0.5358 | 0.2869 ± 0.0079 | — | 0.2780 | 0.2493 | 0.2820 |
| MLP (hidden 128, early stopping) | 0.3643 | 0.3090 ± 0.0074 | — | 0.2940 | 0.2180 | 0.2697 |
| LogisticRegression (C=1, balanced) | 0.2520 | 0.2314 ± 0.0076 | — | 0.2198 | 0.1882 | 0.2168 |
| HistGradientBoosting (300 iters, lr 0.08; audit addition, not in the notebook summary) | 0.9212 | 0.3288 ± 0.0067 | — | 0.3354 | 0.2734 | 0.3201 |

Published run, ExtraTrees row only: train 1.0000, CV 0.3767 ± 0.0083, test 0.3736, macro-F1 0.3351, weighted-F1 0.3644. CV folds are recorded only for ExtraTrees, the kept model. The other seven rows are the screening run's values (Section 5.4). CV standard deviations for SVM RBF and LogisticRegression (0.0105 and 0.0076) were measured in the audit refit (Section 5.2). The "±" is the population standard deviation (ddof=0). There is no validation split in the original design; models were compared on the held-out test set and on CV. Four of the eight models reach train accuracy above 0.99 — unpruned trees memorise 14,445 training images. That is why the headline rests on CV (0.3718) and test (0.3741), not on train accuracy. ExtraTrees was kept because it was the best point estimate among the 8 screened models at fixed settings; no model reached 90% on the held-out test. Its lead is not statistically significant (Section 7.8), and CV alone would have picked RandomForest (default) (0.3722) over ExtraTrees (0.3718).

### 7.2 Classification report (ExtraTrees, test set, n = 3,381; local verification run)

Published aggregate scores: accuracy 0.3736, macro-F1 0.3351, weighted-F1 0.3644. The per-class table below is from the **local verification run** (test 0.3741, macro-F1 0.3370) — the published run's output file does not carry per-class values, and its predictions were not saved, so its per-class values cannot be recomputed. F1 confidence intervals are bootstrap 95% intervals (10,000 resamples, seed 42).

| Class | Precision | Recall | F1 | F1 95% CI | Support |
|---|---|---|---|---|---|
| Acne and Rosacea Photos | 0.08 | 0.41 | 0.138 | [0.082, 0.198] | 41 |
| Actinic Keratosis Basal Cell Carcinoma and other Malignant Lesions | 0.36 | 0.44 | 0.396 | [0.345, 0.445] | 271 |
| Atopic Dermatitis Photos | 0.38 | 0.22 | 0.280 | [0.194, 0.362] | 118 |
| Bullous Disease Photos | 0.39 | 0.19 | 0.255 | [0.162, 0.342] | 106 |
| Cellulitis Impetigo and other Bacterial Infections | 0.42 | 0.07 | 0.123 | [0.027, 0.225] | 69 |
| Eczema Photos | 0.31 | 0.51 | 0.381 | [0.334, 0.426] | 259 |
| Exanthems and Drug Eruptions | 0.42 | 0.33 | 0.368 | [0.271, 0.460] | 91 |
| Hair Loss Photos Alopecia and other Hair Diseases | 0.63 | 0.58 | 0.603 | [0.453, 0.727] | 38 |
| Herpes HPV and other STDs Photos | 0.50 | 0.25 | 0.330 | [0.216, 0.439] | 77 |
| Light Diseases and Disorders of Pigmentation | 0.37 | 0.23 | 0.283 | [0.203, 0.359] | 136 |
| Lupus and other Connective Tissue diseases | 0.45 | 0.25 | 0.318 | [0.221, 0.412] | 102 |
| Melanoma Skin Cancer Nevi and Moles | 0.60 | 0.25 | 0.353 | [0.252, 0.447] | 108 |
| Nail Fungus and other Nail Disease | 0.64 | 0.74 | 0.688 | [0.636, 0.737] | 200 |
| Poison Ivy Photos and other Contact Dermatitis | 0.50 | 0.18 | 0.262 | [0.133, 0.384] | 62 |
| Psoriasis pictures Lichen Planus and related diseases | 0.35 | 0.40 | 0.374 | [0.327, 0.421] | 306 |
| Scabies Lyme Disease and other Infestations and Bites | 0.49 | 0.20 | 0.280 | [0.182, 0.377] | 102 |
| Seborrheic Keratoses and other Benign Tumors | 0.35 | 0.59 | 0.441 | [0.400, 0.481] | 337 |
| Systemic Disease | 0.44 | 0.26 | 0.328 | [0.250, 0.402] | 149 |
| Tinea Ringworm Candidiasis and other Fungal Infections | 0.33 | 0.40 | 0.364 | [0.316, 0.410] | 301 |
| Urticaria Hives | 0.45 | 0.17 | 0.247 | [0.116, 0.378] | 53 |
| Vascular Tumors | 0.39 | 0.14 | 0.207 | [0.126, 0.291] | 120 |
| Vasculitis Photos | 0.53 | 0.26 | 0.351 | [0.252, 0.444] | 103 |
| Warts Molluscum and other Viral Infections | 0.44 | 0.34 | 0.380 | [0.319, 0.439] | 232 |
| Accuracy | | | 0.374 | | 3,381 |
| Macro avg | 0.43 | 0.32 | 0.337 | [0.317, 0.355] | 3,381 |
| Weighted avg | 0.41 | 0.37 | 0.366 | | 3,381 |

Best class (local run): Nail Fungus and other Nail Disease, F1 0.688 [0.636, 0.737]. Worst class (local run): Cellulitis Impetigo and other Bacterial Infections, F1 0.123 [0.027, 0.225]. 21 of 23 classes score F1 below 0.50; 21 of 23 classes have an F1 confidence interval entirely below 0.50, and 3 entirely below 0.30; 0 of 23 score above 0.80. Acne and Rosacea Photos has the lowest precision (0.08) — the model over-predicts it — while Cellulitis has the lowest recall (0.07). Acne lost 87% of its listed test images to exact-duplicate removal (270 exact train copies + 1 conflict row); its test F1 (0.138) is estimated on n = 41 with a recall Wilson CI [0.278, 0.566]. No precise claim about Acne specifically is possible from this test set.

### 7.3 Confusion analysis (local verification run)

Figure 8 — Confusion matrix (ExtraTrees, test set, local run; x-axis labels rotated 90° so every predicted class is readable) (`figures/fig09_confusion_matrix.png`)

Largest confusions on the local run (true → predicted, test set):

| True | Predicted | Images |
|---|---|---|
| Actinic Keratosis Basal Cell Carcinoma and other Malignant Lesions | Seborrheic Keratoses and other Benign Tumors | 50 |
| Melanoma Skin Cancer Nevi and Moles | Seborrheic Keratoses and other Benign Tumors | 41 |
| Psoriasis pictures Lichen Planus and related diseases | Seborrheic Keratoses and other Benign Tumors | 40 |
| Psoriasis pictures Lichen Planus and related diseases | Eczema Photos | 38 |
| Tinea Ringworm Candidiasis and other Fungal Infections | Seborrheic Keratoses and other Benign Tumors | 35 |
| Warts Molluscum and other Viral Infections | Seborrheic Keratoses and other Benign Tumors | 33 |
| Tinea Ringworm Candidiasis and other Fungal Infections | Eczema Photos | 32 |
| Seborrheic Keratoses and other Benign Tumors | Actinic Keratosis Basal Cell Carcinoma and other Malignant Lesions | 32 |
| Eczema Photos | Psoriasis pictures Lichen Planus and related diseases | 31 |
| Atopic Dermatitis Photos | Eczema Photos | 28 |

Seborrheic Keratoses is the most over-predicted class: it is predicted 570 times (16.9% of test, against a 10.0% true share), 370 of all 2,116 errors (17.5%) end there, and five of the ten largest confusions end there, including 41 of 108 Melanoma images. Eczema and Psoriasis are confused in both directions (38 + 31 images), as are Seborrheic Keratoses and Actinic Keratosis (50 + 32 in the two directions). These are the visually closest pairs in the collection, and the label conflicts in Section 5.2 fall on the same pairs.

### 7.4 Learning curve (ExtraTrees, local verification run)

| Train size | Train acc | CV acc | Gap |
|---|---|---|---|
| 1,926 | 1.0000 | 0.2575 | 0.7425 |
| 3,852 | 1.0000 | 0.2958 | 0.7042 |
| 5,778 | 1.0000 | 0.3229 | 0.6771 |
| 7,704 | 1.0000 | 0.3414 | 0.6586 |
| 9,630 | 1.0000 | 0.3564 | 0.6436 |

CV accuracy rises steadily with training size (0.2575 → 0.3564) while train accuracy stays at 1.0 throughout. The gap narrows but stays above 0.64 even at 9,630 training images: the model is data-limited and capacity-saturated at the same time — more clean training images would still help, but the ceiling is the feature set, not the sample size alone. The learning curve uses 3-fold CV while the headline CV is 5-fold.

Figure 9 — Learning curve (ExtraTrees, local run; 3-fold CV on train) (`figures/fig08_learning_curve.png`)

### 7.5 Class-weight check (local verification run)

Both rows below are the local verification run's values (published test 0.3736 vs local 0.3741 for the balanced row).

| Setup | Train | CV | Test | Macro-F1 |
|---|---|---|---|---|
| ExtraTrees, no class weights | 1.0000 | 0.3740 | 0.3691 | 0.3216 |
| ExtraTrees, class_weight balanced | 1.0000 | 0.3718 | 0.3741 | 0.3370 |

Balanced class weights were chosen: macro-F1 rises by 0.0154 while test accuracy stays close (+0.0050). The model stops ignoring the small classes — the minority-class metric is what the weights fix, and it is the metric this report headlines. Note that balanced weights lower local CV (0.3740 → 0.3718), so the choice is test-driven (Section 5.4).

### 7.6 Support vs F1 (local verification run)

Figure 10 — Per-class F1 vs test support (local run; only the outlying classes are annotated) (`figures/fig11_f1_vs_support.png`)

Correlation between test support and F1 is 0.384 — weakly positive. The smallest test class (Urticaria Hives, 53 images) scores F1 0.247, and the largest (Seborrheic Keratoses, 337 images) scores 0.441, but small classes are not automatically the worst: Hair Loss Photos (38 images) scores 0.603, the second-best F1, while Cellulitis (69 images) scores the worst, 0.123. Support helps, but the class itself matters more.

### 7.7 Feature importance (local verification run)

Figure 11 — Top 15 features (ExtraTrees, local run; value labels on bars) (`figures/fig10_feature_importance.png`)

Top 15 features by ExtraTrees importance (local run): f41 (LBP) 0.0200, f27 (LAB) 0.0198, f39 (LBP) 0.0197, f57 (Sobel) 0.0193, f19 (HSV) 0.0189, f44 (LBP) 0.0189, f17 (RGB) 0.0188, f11 (RGB) 0.0188, f29 (LAB) 0.0187, f21 (HSV) 0.0186, f40 (LBP) 0.0184, f43 (LBP) 0.0184, f18 (HSV) 0.0183, f58 (Sobel) 0.0182, f46 (LBP) 0.0180. Colour and texture share the top of the list almost evenly, and all top importances sit in a narrow band (0.018–0.020) — no single feature group dominates; the classes separate on a mix of colour and texture. The model is a fixed, auditable feature list with a global importance ranking; it provides no per-image explanation and cannot show why it assigned any label.

### 7.8 Uncertainty quantification (local verification run; computed in the final notebook)

Test accuracy 0.3741 (1,265/3,381), Wilson 95% CI [0.3580, 0.3906]; published 0.3736 (1,263/3,381), Wilson 95% CI [0.3574, 0.3900]. Macro-F1 0.3370, bootstrap 95% CI [0.3170, 0.3549] (10,000 resamples, seed 42); bootstrap 95% CI for test accuracy [0.3579, 0.3904]. Seed stability (audit, 5 seeds): test 0.3721–0.3836, mean 0.3766 ± 0.0047 — the published/local difference (0.0005) is well inside seed noise, and the seed range (0.0115) exceeds the ExtraTrees lead over RandomForest (default) (+0.0056) and over XGBoost (+0.0065).

McNemar exact tests (n = 3,381): ExtraTrees vs RandomForest (default) p = 0.364; ExtraTrees vs XGBoost p = 0.392. Paired-bootstrap 95% CI for the macro-F1 difference: ExtraTrees − XGBoost [−0.0044, +0.0306] (includes 0); ExtraTrees − RandomForest (default) [+0.0040, +0.0328] (excludes 0; the audit's paired-bootstrap script reported [+0.0041, +0.0324] — the 0.0001–0.0004 difference is resampling order, and the conclusion is unchanged). The three tree ensembles form a statistical tie at 0.367–0.374 test accuracy. ExtraTrees is significantly better than 6 of the 8 screened models on test accuracy, but statistically tied with the other two tree ensembles.

### 7.9 Near-duplicate sensitivity (local verification run; computed in the final notebook)

After md5 cleaning, 18 test images (0.53% of the clean test set) remain pixel-near-identical to training images (dHash + pixel verification; 87 pixel-verified close pairs in total, 27 cross-split; the count is a lower bound, since cropping or colour-shift re-encodings may be missed). 17 of the 18 are predicted correctly (94.4%, against 37.41% overall); only 1 of the 18 is an error. Excluding them, test accuracy is 0.3711 (1,248/3,363, −0.0031) and macro-F1 is 0.3303 (−0.0067). The coherent worst case — all 18 counted wrong on the full test set — is 0.3691 (1,248/3,381). The headline is not overturned: the worst case sits inside the Wilson CI [0.3580, 0.3906]. The −0.31-point effect is of the same order as the ExtraTrees lead over RandomForest (default) (+0.56 points).

### 7.10 Validation redesign (60/20/20 train/validation/test; computed in the final notebook)

The clean 17,826-image feature set is re-split 60/20/20 stratified (seed 42): train 10,695, validation 3,565, test 3,566. The same 9 models are trained on the redesign train set with a redesign-train-only scaler; the best model is selected by macro-F1 on the validation set only; that single model is evaluated once on the redesign test set; calibration (Brier, log-loss, ECE) is computed on the validation set only.

Validation results (macro-F1): ExtraTrees (balanced) 0.3032 (accuracy 0.3579), XGBoost 0.3015 (0.3585), RandomForest (balanced, regularised) 0.2916 (0.3388), RandomForest (default) 0.2905 (0.3537), HistGradientBoosting 0.2524 (0.3170), SVM RBF 0.2404 (0.2721), kNN (k=5) 0.2249 (0.2746), MLP 0.2205 (0.2945), LogisticRegression 0.1893 (0.2222). The validation-selected model is ExtraTrees (balanced) — XGBoost has the slightly higher validation accuracy (0.3585 vs 0.3579) but the lower macro-F1, and macro-F1 is the headline metric.

Single test evaluation (touched once, n = 3,566): ExtraTrees (balanced) test accuracy 0.3553 (Wilson 95% CI [0.3398, 0.3712]), macro-F1 0.3032 (bootstrap 95% CI [0.2842, 0.3202], 10,000 resamples, seed 42), weighted-F1 0.3367. Validation-set calibration for the selected model: Brier 0.8042, log-loss 2.4749, ECE 0.1254, mean maximum probability 0.2326 vs validation accuracy 0.3579 — the same systematic underconfidence as the post-hoc test-set calibration (Section 7.11).

The redesign test set is a fresh random 20% partition of the same 17,826 clean images, so it overlaps the original split; its numbers are a second, selection-clean estimate, not a replication of the original headline. The selection-clean test accuracy (0.3553) sits below the original test accuracy (0.3741) and below the original CV mean (0.3718), and just below the original Wilson CI's lower bound (0.3580) by 0.0027 — while the two intervals overlap substantially (redesign [0.3398, 0.3712] vs original [0.3580, 0.3906], overlap [0.3580, 0.3712]). The headline is therefore somewhat lower when selection is kept off the test set, which is exactly the selection effect the redesign was built to measure; it does not overturn the headline, and it confirms that the unbiased estimate for the fixed configuration is the CV mean, not the test figure.

### 7.11 Calibration and ablation (local verification run)

**Calibration (post-hoc refit on the test set, labelled as such; audit measurement).** Multiclass Brier score 0.7987, log-loss 2.4499, ECE 0.1408 — systematically underconfident (mean maximum probability 0.233 vs accuracy 0.374; observed accuracy exceeds confidence in 9 of 10 bins, gap up to −0.32). A ≤0.5 reject rule would refer 95% of test. Melanoma: mean P(melanoma) 0.145 for true melanoma, only 3 of 108 exceed 0.5 — its apparently good one-vs-rest Brier (0.0262) and ECE (0.0110) are a low-prevalence artefact. No probability from this model is a risk estimate, and no threshold-based triage rule is derived from it. The validation redesign (Section 7.10) computes calibration on the validation set only.

**Ablation (audit measurement; reproduced in outline in the final notebook).** LBP is the most valuable feature family (dropping it costs −0.0157 test accuracy / −0.0164 macro-F1). Colour-only ExtraTrees scores 0.3271 test / macro-F1 0.2943; texture-only 0.2544 / 0.2016; the two families are complementary. Grey features (f35–f38) are exact linear functions of RGB; dropping them gives test 0.3780 / macro-F1 0.3454 — within seed noise, recorded not claimed.

Figure 12 — Per-class F1 bar chart, all 23 classes (local run) (`figures/fig12_per_class_f1.png`)

Figure 13 — Listed vs clean test images per class, showing the Acne 312→41 collapse (`figures/fig13_listed_vs_clean.png`)

Figure 14 — Model comparison: test accuracy and macro-F1 for the 8 screened models (`figures/fig14_model_comparison.png`)

Figure 15 — Row-normalised confusion matrix (ExtraTrees, test set, local run) (`figures/fig15_confusion_matrix_rownorm.png`)

## 8. Validation

### Cross-validation

5-fold StratifiedKFold on the training set only, scaler fitted on the training set only. ExtraTrees local folds: 0.3752, 0.3721, 0.3877, 0.3638, 0.3603; mean 0.3718 ± 0.0096 (population std). Published folds: 0.3752, 0.3811, 0.3904, 0.3676, 0.3693; mean 0.3767 ± 0.0083. The lowest local fold (0.3603) is 1.15 points below the mean — fold variance is small, the mean is stable, and the test score (0.3741) sits inside the fold range, which is what an honest CV should show.

### Test–CV gaps (local run, 9 screened models)

| Model | CV | Test | Test−CV |
|---|---|---|---|
| LogisticRegression (balanced) | 0.2314 | 0.2198 | −0.0116 |
| SVM RBF (C=1, balanced) | 0.2800 | 0.2736 | −0.0064 |
| RandomForest (default) | 0.3722 | 0.3685 | −0.0037 |
| RandomForest (balanced, regularised) | 0.3568 | 0.3529 | −0.0039 |
| ExtraTrees (balanced) | 0.3718 | 0.3741 | +0.0023 |
| XGBoost | 0.3675 | 0.3676 | +0.0001 |
| kNN (k=5) | 0.2869 | 0.2780 | −0.0089 |
| MLP | 0.3090 | 0.2940 | −0.0150 |
| HistGradientBoosting | 0.3288 | 0.3354 | +0.0066 |

Across all 9 screened models, test−CV averages −0.0045. Three models have positive test−CV gaps — HistGradientBoosting +0.0066 (largest), ExtraTrees +0.0023, XGBoost +0.0001. CV alone would have picked RandomForest (default) (0.3722), not ExtraTrees (0.3718); ExtraTrees is a positive-gap model that was then selected on test — the direction of selection bias. The CV–test gap (+0.0023) is 0.14 Wilson half-widths and 0.49 seed standard deviations.

### Train/test gap and over/underfit verdict

Train accuracy 1.0000, CV mean 0.3718, test accuracy 0.3741. Train–test gap 0.6259, learning-curve gap 0.6436 at full training size (local run). Verdict: ceiling-limited, not overfit in the harmful sense — CV and test agree (0.3718 vs 0.3741), which is internal consistency on this same image pool, not external validity. The model is not underfit either by the usual check (it memorises train), but it is capacity-limited: 59 handcrafted features cannot separate 23 visually similar disease classes, and the learning curve shows the gap barely narrowing with more data.

### The honest-ceiling discussion

The headline 0.3741 sits far below the only auditable deep results on the same listed split (Batista et al. 66.79%, Aboulmira et al. 68.97% Top-1). That gap is the price of a classical model on handcrafted features — and it is close to the only other classical-scale result on this set, the custom CNN's 35.23% for 23 classes, on a different split (at most "in the same band", not a head-to-head win). The deep nets reach 66.79–68.97% only with GPU fine-tuning on the images themselves. The real ceiling on this dataset is not the model, it is the features plus the labels: with 476 image contents carrying two different labels (Section 5.2), a perfect model would still disagree with the given labels on those images — but no label-noise ceiling has been measured (Section 5.2), so that ceiling remains a hypothesis. Relabelling the cross-class conflict contents is the single highest-value next step, worth more than any model change.

### What the majority baseline would score

Always predicting Seborrheic Keratoses (337 of 3,381 clean test images) scores 0.0997. The model beats it by 27.44 points.

### TRIPOD+AI / CLAIM limitations

| Dimension | Status |
|---|---|
| Reproducibility (code, data audit, seeds, splits) | Met: the final notebook re-executes clean from a clean kernel with identical headline numbers; every number recomputes exactly. |
| Reference standard | Failed: labels are folder names with no biopsy or dermatologist ground truth; 476 cross-class conflicts prove the outcome definition is internally inconsistent. |
| External validation | Failed: single dataset, single cleaned split, no second site, camera, or population. |
| Calibration | Failed as a decision tool: post-hoc probabilities are systematically underconfident (Section 7.11); no threshold rule is derived. |
| Subgroup / fairness analysis | Failed: no skin-tone, age, sex, body-site, device, or modality metadata exists; the set mixes clinical photographs, dermoscopy, and histopathology slides without modality labels. |
| Clinical utility | Failed: no utility analysis; at 37% accuracy with melanoma recalled at 25%, the model cannot support any diagnostic, triage, or screening claim. |

### Structural limitations (cannot be fixed from the current files)

- No patient, subject, or lesion identifiers, dates, body-site, age, sex, skin-tone, camera, or modality fields exist in the data. Same-lesion leakage at different views or crops cannot be checked, and a lesion-grouped split is impossible from these files.
- No external validation was performed, and no skin-tone, modality, age, or sex subgroup analysis is possible from the supplied data, which mix clinical photographs, dermoscopy, and histopathology slides without modality labels.
- Labels are folder names inherited from a web re-upload. There is no biopsy, dermatologist adjudication, annotation protocol, annotator identity, or inter-rater agreement. Several classes bundle malignant with benign conditions (e.g. "Melanoma Skin Cancer Nevi and Moles" mixes melanoma with benign nevi).
- Dataset licence: Unknown (as stated on the Kaggle page); source organisation is not stated on the Kaggle page. No reuse right can be established from the evidence available; this cannot be fixed by the authors without the uploader's statement.
- The published run's predictions were not saved; its per-class values cannot be recomputed. Per-class tables in this paper are the local verification run's.
- Acne lost 87% of its listed test images to exact-duplicate removal (270 exact train copies + 1 conflict row); its test F1 (0.138) is estimated on n = 41 with a recall Wilson CI [0.278, 0.566]. No precise claim about Acne specifically is possible from this test set.

This model is for research and education only, not for clinical diagnosis. Melanoma recall is 0.25 (41 of 108 melanoma/nevi images called benign seborrheic keratoses). The model is a fixed, auditable feature list with a global importance ranking; it provides no per-image explanation and cannot show why it assigned any label.

## 9. Final Prediction Demo + Verdict

The demo uses the first three test images in test order, as the notebook runs them. All three are truly Acne and Rosacea Photos.

| # | Predicted (local run) | True | Verdict (local run) |
|---|---|---|---|
| 1 | Acne and Rosacea Photos | Acne and Rosacea Photos | correct |
| 2 | Psoriasis pictures Lichen Planus and related diseases | Acne and Rosacea Photos | wrong |
| 3 | Acne and Rosacea Photos | Acne and Rosacea Photos | correct |

Demo: local verification run 2 of 3 correct (table above); published run **0 of 3 correct**. The demo is reported as it ran in each run, not cherry-picked. It is a 3-sample anecdote, not the headline: the full-test accuracy (0.3741 local) is the authoritative number, and the demo swings with the library version — the published run uses scikit-learn 1.6.1, the local run 1.9.1, which changes the ExtraTrees randomness. The published 0 of 3 sits below the full-test accuracy because the first three test rows are all Acne, the lowest-precision class (0.08 on the local run). The demo must never be quoted as evidence.

## 10. What remains open (not promised as future work)

1. **A fine-tuned convolutional network comparator trained on the same clean split (14,445 / 3,381)** — not run. Until it is run, the classical-vs-deep gap (0.3741 vs 66.79%) is a cross-protocol comparison (different splits), not a head-to-head measurement, and is not stated as one. A run without the 545 leaked test copies would also measure how much of the published deep scores the leak explains.
2. **Expert adjudication of the 476 cross-class conflict contents** — not done; no dermatologist was available. It is the highest-value domain step: it raises the label ceiling for every model, including the published deep ones. The hypothesised label-noise ceiling is not presented as a measured result.
3. **Hyperparameter search for the kept model and the two tied tree ensembles** — not run. "Best" means best point estimate among the 8 screened models at fixed settings; selection would have to be on a validation split.
4. **Repeated-seed model comparison** — not run. Single-seed comparison only; the 5-seed stability analysis (test 0.3721–0.3836) shows the top-3 ranking is seed-sensitive.
5. **A lesion-localised feature set** (colour and texture inside the lesion mask rather than the whole image) for the most confused pairs — Seborrheic Keratoses vs Actinic Keratosis and Eczema vs Psoriasis. Requires segmentation work; not promised lightly. No lesion mask exists anywhere in the current work.
6. **External validation and skin-tone / modality subgroup analysis** — not obtainable from the current files (Section 8, structural limitations). Stated as a structural limitation, not as work the authors will casually complete.
7. **Per-image explainability** (e.g. lesion-localised features, or a SHAP-style analysis of the tree model) — not done; required before any clinical-facing claim is ever intended.

## 11. References

1. Singh et al. (2026). Swin-V2 + MViT-V2 stacked ensemble for skin disease classification. MEDI 2025 proceedings, published 1 May 2026, LNCS 16427. DOI: 10.1007/978-3-032-19865-5_21. Reported 90% accuracy, weighted F1 0.90 on the Dermnet set ("unseen data"; split protocol not specified in the retrieved abstract).
2. Gupta, Nirmal & Mehendale (2025). Custom CNN architectures for skin disease classification: binary and multi-class performance. *Multimedia Tools and Applications* 84(27):32505–32532. DOI: 10.1007/s11042-024-20503-5. 23-class accuracy 35.23% (binary ringworm vs healthy 98.9%).
3. Prasad et al. (2025). DermoAI-CNN. *Foundations of Computing and Decision Sciences* 50(4):537–569. DOI: 10.2478/fcds-2025-0021. GAN augmentation + Mask R-CNN + attention CNN, 97.30% headline; the same abstract states accuracy 95.65%; random 80:20 split on uncleaned data, 25,250 images including 5,750 GAN-generated images.
4. DenseNet CNN for skin disease classification (IJPREMS, 2025). 90.5% validation accuracy, measured after classes were over/under-sampled to 1,405 before the 80:10:10 split; 48 epochs. (Presented as validation accuracy, not test accuracy.)
5. Batista et al. InceptionV3 on the Dermnet listed split (ERAMIARS proceedings). Test accuracy 66.79%, macro-F1 0.644, weighted F1 0.667, Top-3 83.31%. Uses the listed (uncleaned) split, so its test set still contains leaked copies.
6. Aboulmira et al. (2022). Comparison of 10 pretrained CNNs on DermNet, 23 classes. *International Journal of Online and Biomedical Engineering* 18(11):127–142. Best DenseNet 68.97% Top-1 / 89.05% Top-5.
7. Gautam & Dhawle (2025). Classical machine learning on DermNet images (Research Square preprint). DOI: 10.21203/rs.3.rs-6722148/v1. SVM 72% and Random Forest 70% on a 4-class papulosquamous subset using VGG16 deep features.
8. Razia et al. (2025). Classical machine learning on DermNet (and PH2, ISIC). *Engineering, Technology & Applied Science Research* (online 21 Oct 2025). Classical SVM 93.1% on "DermNet" with no class count, split, or feature detail in the retrieved abstract — protocol unverifiable, not comparable.
9. Cassidy et al. (2022). Analysis of the ISIC image datasets: usage, benchmarks and recommendations. *Medical Image Analysis* 75:102305. DOI: 10.1016/j.media.2021.102305. 14,310 duplicate images removed from ISIC training data — the methodological precedent for this project's audit.
10. Kesimal & Özcan (2026). Quantifying performance inflation from same-lesion data leakage in skin lesion classification. *Applied Sciences* 16(23):11866. Same-lesion leakage inflated ISIC macro-F1 by +0.155–0.213.
11. Pattnaik et al. (2025). Handcrafted-feature RF/GBDT on dermoscopic images (4 balanced classes). *Cureus* 17(9):e92432. DOI: 10.7759/cureus.92432. GBDT 89% accuracy, macro-F1 0.88 — shows handcrafted features plus tree ensembles can rival compact CNNs on a clean, balanced task, which makes this project's 0.3741 on 23 messy clinical classes interpretable as a data/feature ceiling, not a modelling failure.

Excluded from the original report's references (unverifiable despite targeted searches): the UMT EfficientNet-B0 93.77% paper and the ConvNeXt+EVA-02-L ensemble 82.86% / 0.8113 Kaggle notebook.

## 12. Reproducibility

- Notebook: `60-final.ipynb` — 41 code cells, 0 markdown cells, 0 comments, 0 docstrings, fully executed. It is built on the Phase 3 corrected notebook (33 cells; the 5 major code issues fixed) with the Phase 11 corrections applied: figure generation fixed (fig05 retitled, fig09 x-labels rotated, fig11 outliers only, fig07 numeric annotations, fig10 value labels, fig08 title states 3-fold CV), all figures exported at 300 dpi with PDF vector versions by a documented `savefig` step, SVM/LogReg `cv_std` filled in (0.0105 / 0.0076), duplicate accounting corrected (545 = 400 extras + 145 conflicts), the "83–97%" deep bar replaced with the auditable numbers, and 8 new cells (uncertainty quantification, McNemar + paired bootstrap, near-duplicate sensitivity, 60/20/20 validation redesign, validation-set calibration, ablation, 4 new figures, final corrected headline). Its stored text outputs are the final run's transcript.
- Data: download the dataset (satyearth/vitamin-deficiency, 19,559 JPG images in 23 classes, listed train 15,557 / test 4,002) and place its `train/` and `test/` folders into `download/dataset/` beside the notebook. The loader tries the standard input mount first, then `download/dataset`, then `download`, then the current folder, then a recursive glob. The clean set the notebook writes (17,826 images) is determined by the md5 audit, not by the folder layout. Dataset licence: Unknown (as stated on the Kaggle page) — no licence is invented here and no reuse right beyond research/education use is established.
- Environment: the published run took 30 minutes 26 seconds (as reported by the published run; unverified from on-disk artefacts). The final local run took 1,127.8 s (~18 min 48 s). Local environment: scikit-learn 1.9.1 (published run: 1.6.1), which changes the StratifiedKFold fold assignment and the ExtraTrees randomness slightly; the headline difference (0.3741 vs 0.3736) is well inside seed noise. The other seven models' scores in `results_summary.csv` are the screening run's values in both files (Section 5.4) and are labelled as such.
- Randomness: all splits and models use seed 42; the 5-fold CV is StratifiedKFold on the training set only; the scaler is fitted on the training set only; the validation redesign uses a 60/20/20 stratified split (seed 42) of the clean set.
- Known verifier note: the notebook's final cell prints the corrected headline with Wilson and bootstrap confidence intervals, the selection disclosure, the validation-redesign result, and the exact-duplicate-free (md5) qualifier. The notebook passes the structural check — 41 code cells, 0 markdown cells, 0 errors, `results_summary.csv` present, demo executed.

## Appendix A — Revision disposition (Phase 11 plan)

MUST-FIX (14/14 applied): M-1 narrowed "first classical" qualifier with Gautam/Razia citations (Sections 3–4); M-2 narrowed "first macro-F1 headline" with the Batista citation (Sections 3–4); M-3 "83–97%" replaced with the auditable per-study numbers everywhere (Sections 2–4, 7, 8); M-4 refs 2 and 5 deleted, Singh et al. cited as 2026 with DOI, IJPREMS DenseNet presented as validation accuracy, DermoAI-CNN presented with both abstract numbers, authors and verified DOIs added (Sections 3, 11); M-5 "leakage-free" replaced with "exact-duplicate-free (md5)" everywhere including the title, with the 18-image residual and the patient/lesion disclosure (Sections 1–2, 5.6, 7.9); M-6 duplicate accounting corrected to 545 = 400 extras + 145 conflicts (Sections 2, 4, 5.6, 6.1); M-7 "50 + 32" (Section 7.3); M-8 f30–f34 mapping corrected (Section 5.3); M-9 CIs added, "best" downgraded to best point estimate, McNemar p-values reported, test-based selection disclosed (Sections 2, 5.4, 7.1, 7.8); M-10 label-noise ceiling replaced with the measured ≥2.4% lower bound and the ceiling labelled a hypothesis (Sections 5.2, 8); M-11 "generalis­es exactly as well as CV predicts" replaced with the internal-consistency wording (Sections 2, 5.5, 8); M-12 diagnostic/triage/screening/explainable language removed, melanoma recall and the no-per-image-explanation statement added (Sections 2, 7.7, 8); M-13 fig05 retitled, fig09 rebuilt with rotated labels, fig11 rebuilt annotating only outliers, all figures re-exported at 300 dpi with a documented savefig step and PDF vector versions (Sections 5.2, 7.3, 7.6, 12); M-14 Sections 5.2/10/12 rewritten to describe the corrected notebook, all 6 correlations listed (Sections 5.2, 6.3, 10, 12).

SHOULD-FIX: S-1 validation redesign executed in the final notebook (Section 7.10); S-2 CNN comparator NOT run — disclosed as not run in Section 10, and the classical-vs-deep gap is not stated as head-to-head; S-3 perceptual-hash cleaning applied as the in-notebook near-duplicate sensitivity analysis, headline re-measured (Section 7.9); S-4 published-run per-class values labelled as unavailable, local-run tables labelled throughout (Sections 2, 7, 7.2); S-5 calibration reported (Section 7.11), no reject rule added; S-6 per-class CIs added to the Section 7.2 table; S-7 SVM/LogReg cv_std filled in (Sections 5.2, 7.1, 12); S-8 four new figures added from already-computed values, figures and tables numbered in order of appearance (Sections 6.3, 7.3–7.7, 7.11); S-9 TRIPOD+AI/CLAIM limitations table and data-availability statement added (Section 8); S-10 expert adjudication NOT done — no dermatologist was available (Section 10).

CANNOT-FIX (6/6 disclosed as structural limitations, not promised as future work): C-1 patient/lesion leakage uncheckable; C-2 no external validation or subgroup analysis possible; C-3 labels have no ground truth; C-4 licence Unknown and source organisation unstated; C-5 published-run per-class values do not exist and cannot be recovered; C-6 Acne test set n = 41 (all in Section 8).

NICE-TO-HAVE applied where cheap: N-3 grey-feature ablation (Section 7.11); N-7 CV ± convention stated, Gupta cited as 2025, "trains in seconds at prediction time" removed, value labels on fig10, numeric annotations on fig07, EDA sample source stated (Sections 5.2–5.3, 6.3, 7.1, 7.7). Not done: N-1 hyperparameter search, N-2 repeated-seed model comparison, N-4 seed-stability chart and CV-fold plot, N-5 lesion-localised features, N-6 Kaggle Code-tab live check.
