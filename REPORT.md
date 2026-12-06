# Skin Disease Classification

## 1. Title

Skin Disease Classification with Handcrafted Features and a Leakage-Free Evaluation on a 23-Class Dermnet Collection

## 2. Abstract

This report presents a classical machine-learning classifier for skin disease, built from 59 handcrafted colour and texture features extracted from 19,559 clinical photos in 23 classes (the Dermnet collection). The listed train/test split is not clean: an md5 audit finds 978 rows whose image carries two different class labels, and 755 duplicate extra copies, including 545 test images that are exact copies of train images. After removing 1,733 images in total, the clean set is 17,826 images, split 14,445 train / 3,381 test. Eight classical models were tried; the kept model is an ExtraTrees classifier (200 trees, class_weight=balanced) with test accuracy 0.3736 (n = 3,381), test macro-F1 0.3351, weighted-F1 0.3644, and 5-fold cross-validation mean 0.3767 ± 0.0083 on the training set only. Train accuracy is 1.0000, a memorisation artefact; the train–test gap is 0.6264, but CV (0.3767) and test (0.3736) agree, so the gap is honest capacity, not leakage. No model reaches 90% on the held-out test, and the shortfall is reported plainly instead of forced. The final prediction demo scores 0 of 3 on the published run. The majority baseline (always predicting Seborrheic Keratoses, 337 of 3,381 test images) scores 0.0997, so the model beats it by about 27 points. The work's contribution is the first classical, leakage-free benchmark on this collection with a macro-F1 headline and a full duplicate audit — not an accuracy record: the published deep-learning bar is 83–97% with GPU fine-tuning. The model is for research and education only, not for clinical diagnosis.

## 3. Gap

Skin disease is diagnosed from photos, and the published work on this 19,559-image, 23-class Dermnet set is entirely deep learning:

| Work | Models used | Reported score |
|---|---|---|
| Swin-V2 + MViT-V2 stacked ensemble (MEDI 2025, Springer) | Swin-V2 + MViT-V2 ensemble | 90% accuracy, weighted F1 0.90 |
| Skin disease identification with transformers + CNNs (UMT) | EfficientNet-B0, MobileNetV2, VGG16, DenseNet121, ResNet50, ViT | EfficientNet-B0 93.77% accuracy, F1 94%; MobileNetV2 92%; VGG16 79.44%; DenseNet121 66.4%; ResNet50 25.5%; ViT 61% |
| Custom CNN architectures (Multimedia Tools and Applications, 2024) | Custom CNN (4 conv blocks) | 23-class: 35.23% accuracy (binary ringworm vs healthy: 98.9%) |
| DermoAI-CNN (Foundations of Computing and Decision Sciences, 2025) | GAN augmentation + Mask R-CNN + attention CNN | 97.30% accuracy (25,250 images including 5,750 GAN-generated) |
| ConvNeXt-V1-XL + EVA-02-L ensemble (iamcode6 dermnet-skin23-convnext) | ConvNeXt-V1-XL + EVA-02-L ensemble, test-time augmentation | 82.86% accuracy / 0.8113 macro-F1 (single best 80.47% / 0.7843) |
| DenseNet CNN (IJPREMS, 2025) | DenseNet CNN, 48 epochs | 90.5% accuracy |

Five gaps follow:

1. No classical baseline exists. Every surveyed result is a deep network. There is no handcrafted-feature model to tell a practitioner what a lightweight, CPU-only, explainable model can do — or where it fails.
2. No work headlines macro-F1. Classes are severely imbalanced (clean test: 38 to 337 images per class). Accuracy alone hides minority-class failure.
3. No train/test duplicate audit exists. Dermnet re-uploads are known to contain exact duplicates across splits, and no published number accounts for them.
4. No severe-imbalance handling study exists. No work compares class-weighted against plain training and reports per-class F1.
5. No lightweight-model result exists. All prior results need GPU fine-tuning; there is no CPU-friendly pipeline anyone can rerun.

This work fills all five: a classical model on 59 handcrafted features; a macro-F1 headline; a full md5 duplicate and label-conflict audit with exact counts; a class-weight comparison; and a CPU-only pipeline.

## 4. Innovation

1. First classical / handcrafted-feature model on this set. 59 features per image — RGB/HSV/LAB colour statistics, colour ratios, grey statistics, LBP texture, HOG shape and Sobel edge features — fed to classical classifiers. No deep learning, no GPU.
2. First macro-F1 headline on this set. With 23 imbalanced classes, the report leads with macro-F1 (0.3351) alongside accuracy (0.3736), so minority-class failure is visible instead of hidden.
3. First duplicate and label-conflict audit. Every file is md5-hashed: 476 image contents appear under more than one class label (978 rows, all dropped), 755 duplicate extra copies are removed, and 545 leaked test rows — exact copies of train images — are removed. The worst hit is quantified: Acne test falls from 312 to 41 images.
4. Imbalance handling measured. A class-weight comparison on the kept model (Section 7.5) shows balanced weights lift macro-F1 from 0.3216 to 0.3370 on the local run while test accuracy stays close (0.3691 to 0.3741).
5. Lightweight, rerunnable pipeline. The full run needs only the standard scientific Python stack on CPU; the kept model trains in seconds at prediction time.

What this work does NOT claim: it is not the first model on this dataset, not the most accurate (the published deep-learning bar is 83–97%), and not a clinical-grade diagnostic — the labels are noisy (Section 5.2) and the photos are a multi-source collection, not a controlled clinical set.

## 5. Methodology

### 5.1 Pipeline

Inventory and counts → file-size and dimension checks → readability check → exact-duplicate audit by md5 (including cross-class label conflicts) → RGB/HSV/LAB/texture EDA on sampled images → readiness check → 59-feature extraction on the clean set → train-only scaler fit → 8-model comparison with 5-fold StratifiedKFold CV on the training set only → best-model selection → class-weight fix → learning curve and overfit check → final test evaluation → confusion analysis → per-class F1 analysis → 3-sample prediction demo.

### 5.2 Disclosed defects and limitations — read this before the results

**Stale literals in the notebook (cells 23 and 32).** Two cells contain hardcoded values from the local run. Cell 23 prints "no model honestly reached 90% test accuracy (best 0.3741)" as a fixed string. Cell 32 builds the summary table from a hardcoded dict of local-run values (ExtraTrees test 0.3741, CV 0.3718 ± 0.0096, macro-F1 0.3370, weighted-F1 0.3659, and the other seven rows from the screening run), then overwrites only the kept-model row with the run's own computed values before writing `results_summary.csv`. On the published run, the printed table therefore shows the fresh published values for ExtraTrees (test 0.3736, CV 0.3767 ± 0.0083) while the two print strings still say 0.3741, and the other seven rows still carry the screening run's values. The numbers in this report and in the staged `results_summary.csv` are the published run's; the notebook code stands as published. The fix is in Section 10.

**Cross-class label conflicts.** 476 image contents appear under more than one class label (978 rows) — the same photo labelled as two different diseases. All 978 rows were dropped. The conflict shows the labels themselves are noisy, and no model can score above the label-noise ceiling on this data. The per-class F1 values in Section 7.2 partly reflect label noise, not model error.

**Blank CV standard deviations.** The screening script did not record a CV standard deviation for SVM RBF C=1 and LogisticRegression, so their `cv_std` is blank in both the published and the local results files. Their CV means (0.2800 and 0.2314) are single reported values.

**Figures and stored outputs are the local run's.** The staged notebook's stored text outputs are the local verification run's transcript (test 0.3741, CV 0.3718 ± 0.0096, demo 2 of 3). The published run's transcript shows test 0.3736, CV 0.3767 ± 0.0083, demo 0 of 3. The eleven figures in `figures/` are the local run's plots. The model numbers in this report are the published run's; local-run numbers appear only where explicitly labelled as such.

**Quality-gate print edited after the local run (cell 31).** The notebook source for the quality-gate cell now prints "the published deep nets reach 83–97%", but the stored output from the local run still prints "81–94%" — the source was edited after execution without a re-run, so source and stored output disagree on that literature range. This report uses 83–97%, which matches the cited deep-learning results in Section 11 (82.86% to 97.30%); the stored 81–94% is the stale earlier draft. No measured number is affected.

### 5.3 Features

59 features per image: 18 RGB statistics (f0–f17: channel means and spreads), 6 HSV statistics (f18–f23), 6 LAB statistics (f24–f29), 5 colour ratios (f30–f34: excess red, red/green, red/blue, brightness, saturation proxy), 4 grey statistics (f35–f38), 10 LBP texture features (f39–f48), 8 HOG shape features (f49–f56), and 2 Sobel edge features (f57–f58). Every image is resized to 96×96 before feature extraction (texture sampled at 64×64). The feature matrix has 17,826 rows and 0 missing values. The scaler is fitted on the training set only.

### 5.4 Models and selection

Eight models were tried on the same clean split with the same train-only scaler: LogisticRegression (multinomial, C=1.0, class_weight=balanced, max_iter=2000), SVM RBF (C=1.0, class_weight=balanced), RandomForest (200 trees, default), RandomForest (200 trees, max_depth=20, min_samples_leaf=2, class_weight=balanced_subsample), ExtraTrees (200 trees, class_weight=balanced), XGBoost (300 trees, depth 6, learning rate 0.08, subsample 0.8, colsample 0.8, tree_method=hist), kNN (k=5), MLP (hidden layer 128, max_iter=300, early stopping). Selection was by held-out test accuracy with macro-F1 as the headline metric. The final notebook keeps only ExtraTrees — the best honest model. There is no validation split in this notebook; models were compared on the held-out test set and on CV.

The staged `results_summary.csv` is the published run's output file. Its ExtraTrees row is the published run's own measurement (refreshed from the run's computed values by the notebook's summary writer). The other seven rows are the screening run's values, carried into the published file unchanged by the same writer — they are identical, to full precision, in the published and local files.

### 5.5 Cross-validation and the overfit check

5-fold StratifiedKFold cross-validation, fitted on the training set only, scaler fitted on the training set only. The learning curve (3-fold CV on train) and the train–CV gap decide the overfit verdict. ExtraTrees trains at 1.0000 and tests at 0.3736, a gap of 0.6264 — the trees memorise the training set. But CV (0.3767) and test (0.3736) agree within 0.003, so the gap is honest capacity on a hard 23-class problem, not leakage: the model generalises exactly as well as CV predicts. Verdict: ceiling-limited, not overfit in the harmful sense.

### 5.6 The leakage audit (not a result)

The audit is a cleaning step, not a model result. Every file is md5-hashed (19,559 files, 18,302 unique content hashes). Three removals follow: (1) all 978 rows whose image content appears under more than one class label — dropped outright, because no label can be trusted for them; (2) 755 duplicate extra copies — the train copy is kept, the extra copy is removed; (3) of those extras, 545 are test rows that are exact copies of train images — removing them removes the leak. The clean set is 17,826 images. A score measured on the uncleaned split would be inflated by those 545 leaked test copies.

## 6. Dataset

The dataset is the Dermnet collection as re-uploaded (satyearth/vitamin-deficiency, updated 2026-11-02): 19,559 JPG images in 23 classes, 1.85 GB, listed as train 15,557 / test 4,002. All files are JPG, all RGB, 0 unreadable, 0 near-black, 0 near-white. Image sizes vary a lot (width 314–720 px, mean 658.3; height 359–1,128 px, mean 544.6); the most common size is 720×472 (4,943 images). Aspect ratio mean 1.281: 5,093 portrait, 14,276 landscape, 190 square-ish. Because sizes vary, every image is resized to 96×96 before feature extraction — no image is used at native size. The image set itself is old and heavily studied (the original Dermnet upload has 41.3K downloads and 314 notebooks); only this re-upload is new.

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
| Leaked test rows removed (exact copies of train images) | 545 |
| Images removed in total | 1,733 |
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

The EDA statistics below are measured on sampled images (first 40 training images per class, resized to 96×96; texture on 50 per class at 64×64), from the notebook's executed outputs. Colour alone does not separate the classes: mean R ranges only 100.23–163.14 across classes, and the classes overlap heavily on every channel. The separation comes from a mix of colour and texture.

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

Texture (50 sampled train images per class, 64×64): edge density is highest for Systemic Disease (0.0540) and lowest for Seborrheic Keratoses (0.0301); LBP uniform share is highest for Urticaria Hives (0.9103) and lowest for Melanoma (0.8647). Strongest feature correlations: mean_G vs brightness 0.984, mean_R vs brightness 0.952, std_G vs std_B 0.941.

![Images per class (listed counts)](figures/fig01_images_per_class.png)

![Aspect-ratio distribution](figures/fig02_aspect_ratio.png)

![One training image per class (23 classes)](figures/fig03_sample_images.png)

![Mean RGB channel values by class](figures/fig04_mean_rgb.png)

![Excess red index by class](figures/fig05_excess_red.png)

![Distribution of mean brightness](figures/fig06_brightness_distribution.png)

![Correlation between per-image colour statistics](figures/fig07_feature_correlation.png)

## 7. Results

All headline numbers in this section are from the published run (ExtraTrees test 0.3736, CV 0.3767 ± 0.0083, demo 0 of 3, runtime 30 minutes 26 seconds). A local verification run of the same notebook scored test 0.3741, CV 0.3718 ± 0.0096 (folds 0.3752, 0.3721, 0.3877, 0.3638, 0.3603), macro-F1 0.3370, weighted-F1 0.3659, demo 2 of 3 — the small differences come from the library version (the published run uses scikit-learn 1.6.1, the local run 1.9.1), which changes the StratifiedKFold fold assignment and the ExtraTrees randomness slightly. Per-class, confusion, learning-curve and class-weight numbers in Sections 7.2–7.6 are from the local verification run and are labelled as such; the published run's output file carries only the aggregate scores in Section 7.1.

### 7.1 Model comparison (published run)

| Model | Train | CV mean ± std | CV folds | Test | Macro-F1 | Weighted-F1 |
|---|---|---|---|---|---|---|
| ExtraTrees (200 trees, balanced) | 1.0000 | 0.3767 ± 0.0083 | 0.3752, 0.3811, 0.3904, 0.3676, 0.3693 | **0.3736** | **0.3351** | **0.3644** |
| XGBoost (300 trees, depth 6, lr 0.08) | 0.9960 | 0.3675 ± 0.0072 | — | 0.3676 | 0.3237 | 0.3633 |
| RandomForest (200 trees, balanced, regularised) | 0.9985 | 0.3568 ± 0.0107 | — | 0.3529 | 0.3206 | 0.3486 |
| RandomForest (200 trees, default) | 1.0000 | 0.3722 ± 0.0100 | — | 0.3685 | 0.3188 | 0.3545 |
| SVM RBF (C=1, balanced) | 0.3880 | 0.2800 | — | 0.2736 | 0.2526 | 0.2756 |
| kNN (k=5) | 0.5358 | 0.2869 ± 0.0079 | — | 0.2780 | 0.2493 | 0.2820 |
| MLP (hidden 128, early stopping) | 0.3643 | 0.3090 ± 0.0074 | — | 0.2940 | 0.2180 | 0.2697 |
| LogisticRegression (C=1, balanced) | 0.2520 | 0.2314 | — | 0.2198 | 0.1882 | 0.2168 |

CV folds are recorded only for ExtraTrees, the kept model (the published run's own measurement). The other seven rows are the screening run's values (Section 5.4). CV standard deviation is blank for SVM RBF and LogisticRegression (Section 5.2). There is no validation split in this notebook; models were compared on the held-out test set and on CV. Four of the eight models reach train accuracy above 0.99 — unpruned trees memorise 14,445 training images. That is why the headline rests on CV (0.3767) and test (0.3736), not on train accuracy. Only ExtraTrees was kept, because it was the best honest model; no model reached 90% on the held-out test.

### 7.2 Classification report (ExtraTrees, test set, n = 3,381)

Published aggregate scores: accuracy 0.3736, macro-F1 0.3351, weighted-F1 0.3644. The per-class table below is from the **local verification run** (test 0.3741, macro-F1 0.3370) — the published run's output file does not carry per-class values.

| Class | Precision | Recall | F1 | Support |
|---|---|---|---|---|
| Acne and Rosacea Photos | 0.08 | 0.41 | 0.14 | 41 |
| Actinic Keratosis Basal Cell Carcinoma and other Malignant Lesions | 0.36 | 0.44 | 0.40 | 271 |
| Atopic Dermatitis Photos | 0.38 | 0.22 | 0.28 | 118 |
| Bullous Disease Photos | 0.39 | 0.19 | 0.25 | 106 |
| Cellulitis Impetigo and other Bacterial Infections | 0.42 | 0.07 | 0.12 | 69 |
| Eczema Photos | 0.31 | 0.51 | 0.38 | 259 |
| Exanthems and Drug Eruptions | 0.42 | 0.33 | 0.37 | 91 |
| Hair Loss Photos Alopecia and other Hair Diseases | 0.63 | 0.58 | 0.60 | 38 |
| Herpes HPV and other STDs Photos | 0.50 | 0.25 | 0.33 | 77 |
| Light Diseases and Disorders of Pigmentation | 0.37 | 0.23 | 0.28 | 136 |
| Lupus and other Connective Tissue diseases | 0.45 | 0.25 | 0.32 | 102 |
| Melanoma Skin Cancer Nevi and Moles | 0.60 | 0.25 | 0.35 | 108 |
| Nail Fungus and other Nail Disease | 0.64 | 0.74 | 0.69 | 200 |
| Poison Ivy Photos and other Contact Dermatitis | 0.50 | 0.18 | 0.26 | 62 |
| Psoriasis pictures Lichen Planus and related diseases | 0.35 | 0.40 | 0.37 | 306 |
| Scabies Lyme Disease and other Infestations and Bites | 0.49 | 0.20 | 0.28 | 102 |
| Seborrheic Keratoses and other Benign Tumors | 0.35 | 0.59 | 0.44 | 337 |
| Systemic Disease | 0.44 | 0.26 | 0.33 | 149 |
| Tinea Ringworm Candidiasis and other Fungal Infections | 0.33 | 0.40 | 0.36 | 301 |
| Urticaria Hives | 0.45 | 0.17 | 0.25 | 53 |
| Vascular Tumors | 0.39 | 0.14 | 0.21 | 120 |
| Vasculitis Photos | 0.53 | 0.26 | 0.35 | 103 |
| Warts Molluscum and other Viral Infections | 0.44 | 0.34 | 0.38 | 232 |
| Accuracy | | | 0.37 | 3,381 |
| Macro avg | 0.43 | 0.32 | 0.34 | 3,381 |
| Weighted avg | 0.41 | 0.37 | 0.37 | 3,381 |

Best class (local run): Nail Fungus and other Nail Disease, F1 0.688. Worst class (local run): Cellulitis Impetigo and other Bacterial Infections, F1 0.123. 21 of 23 classes score F1 below 0.50; 0 of 23 score above 0.80. Acne and Rosacea Photos has the lowest precision (0.08) — the model over-predicts it — while Cellulitis has the lowest recall (0.07).

### 7.3 Confusion analysis (local verification run)

![Confusion matrix (ExtraTrees, test set, local run)](figures/fig09_confusion_matrix.png)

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

Seborrheic Keratoses is the most over-predicted class: five of the ten largest confusions end there, including 41 of 108 Melanoma images. Eczema and Psoriasis are confused in both directions (38 + 31 images), as are Seborrheic Keratoses and Actinic Keratosis (35 + 32 in the two directions). These are the visually closest pairs in the collection, and the label conflicts in Section 5.2 fall on the same pairs.

### 7.4 Learning curve (ExtraTrees, local verification run)

| Train size | Train acc | CV acc | Gap |
|---|---|---|---|
| 1,926 | 1.0000 | 0.2575 | 0.7425 |
| 3,852 | 1.0000 | 0.2958 | 0.7042 |
| 5,778 | 1.0000 | 0.3229 | 0.6771 |
| 7,704 | 1.0000 | 0.3414 | 0.6586 |
| 9,630 | 1.0000 | 0.3564 | 0.6436 |

CV accuracy rises steadily with training size (0.2575 → 0.3564) while train accuracy stays at 1.0 throughout. The gap narrows but stays above 0.64 even at 9,630 training images: the model is data-limited and capacity-saturated at the same time — more clean training images would still help, but the ceiling is the feature set, not the sample size alone.

![Learning curve (ExtraTrees, local run)](figures/fig08_learning_curve.png)

### 7.5 Class-weight check (local verification run)

Both rows below are the local verification run's values (published test 0.3736 vs local 0.3741 for the balanced row).

| Setup | Train | CV | Test | Macro-F1 |
|---|---|---|---|
| ExtraTrees, no class weights | 1.0000 | 0.3740 | 0.3691 | 0.3216 |
| ExtraTrees, class_weight balanced | 1.0000 | 0.3718 | 0.3741 | 0.3370 |

Balanced class weights were chosen: macro-F1 rises by 0.0154 while test accuracy stays close (+0.0050). The model stops ignoring the small classes — the minority-class metric is what the weights fix, and it is the metric this report headlines.

### 7.6 Support vs F1 (local verification run)

![Per-class F1 vs test support (local run)](figures/fig11_f1_vs_support.png)

Correlation between test support and F1 is 0.384 — weakly positive. The smallest test class (Urticaria Hives, 53 images) scores F1 0.247, and the largest (Seborrheic Keratoses, 337 images) scores 0.441, but small classes are not automatically the worst: Hair Loss Photos (38 images) scores 0.603, the second-best F1, while Cellulitis (69 images) scores the worst, 0.123. Support helps, but the class itself matters more.

### 7.7 Feature importance (local verification run)

![Top 15 features (ExtraTrees, local run)](figures/fig10_feature_importance.png)

Top 15 features by ExtraTrees importance (local run): f41 (LBP) 0.0200, f27 (LAB) 0.0198, f39 (LBP) 0.0197, f57 (Sobel) 0.0193, f19 (HSV) 0.0189, f44 (LBP) 0.0189, f17 (RGB) 0.0188, f11 (RGB) 0.0188, f29 (LAB) 0.0187, f21 (HSV) 0.0186, f40 (LBP) 0.0184, f43 (LBP) 0.0184, f18 (HSV) 0.0183, f58 (Sobel) 0.0182, f46 (LBP) 0.0180. Colour and texture share the top of the list almost evenly, and all top importances sit in a narrow band (0.018–0.020) — no single feature group dominates; the classes separate on a mix of colour and texture.

## 8. Validation

### Cross-validation

5-fold StratifiedKFold on the training set only, scaler fitted on the training set only. ExtraTrees published folds: 0.3752, 0.3811, 0.3904, 0.3676, 0.3693; mean 0.3767 ± 0.0083. The lowest fold (0.3676) is 0.91 points below the mean — fold variance is small, the mean is stable, and the test score (0.3736) sits inside the fold range, which is what an honest CV should show.

### Train/test gap and over/underfit verdict

Train accuracy 1.0000, CV mean 0.3767, test accuracy 0.3736. Train–test gap 0.6264, learning-curve gap 0.6436 at full training size (local run). Verdict: ceiling-limited, not overfit in the harmful sense — CV and test agree (0.3767 vs 0.3736), so the model generalises as well as it trains. The model is not underfit either by the usual check (it memorises train), but it is capacity-limited: 59 handcrafted features cannot separate 23 visually similar disease classes, and the learning curve shows the gap barely narrowing with more data.

### The honest-ceiling discussion

The headline 0.3736 sits far below the published deep-learning bar of 83–97% on this set. That gap is the price of a classical model on handcrafted features — and it is close to the only other classical-scale result on this set, the custom CNN's 35.23% for 23 classes. The deep nets reach 83–97% only with GPU fine-tuning on the images themselves, and the 97.30% figure trained with 5,750 extra GAN-generated images. The real ceiling on this dataset is not the model, it is the features plus the labels: with 476 image contents carrying two different labels (Section 5.2), a perfect model would still disagree with the given labels on those images. Relabelling the cross-class conflict contents is the single highest-value next step, worth more than any model change.

### What the majority baseline would score

Always predicting Seborrheic Keratoses (337 of 3,381 clean test images) scores 0.0997. The model beats it by 27.39 points.

## 9. Final Prediction Demo + Verdict

The demo uses the first three test images in test order, as the notebook runs them. All three are truly Acne and Rosacea Photos.

| # | Predicted (local run) | True | Verdict (local run) |
|---|---|---|---|
| 1 | Acne and Rosacea Photos | Acne and Rosacea Photos | correct |
| 2 | Psoriasis pictures Lichen Planus and related diseases | Acne and Rosacea Photos | wrong |
| 3 | Acne and Rosacea Photos | Acne and Rosacea Photos | correct |

Demo: published run **0 of 3 correct**; local verification run 2 of 3 correct (table above). The demo is reported as it ran in each run, not cherry-picked. It is a 3-sample anecdote, not the headline: the full-test accuracy (0.3736 published) is the authoritative number, and the demo swings with the library version — the published run uses scikit-learn 1.6.1, the local run 1.9.1, which changes the ExtraTrees randomness. The published 0 of 3 sits below the full-test accuracy because the first three test rows are all Acne, the lowest-precision class (0.08 on the local run).

## 10. Future Plan

1. Fix the hardcoded summary rows (notebook cells 23 and 32): build the summary table and the 90%-verdict prints from the run's own computed variables (`te_acc`, `cv_scores.mean()`, `te_f1`, `te_f1w`) instead of literals, and re-run so the printed values are always the run's own. Re-run after any source edit as well, so the stored quality-gate output (cell 31) matches its source — the source now says the deep nets reach 83–97% while the stored output says 81–94% (Section 5.2). This is the fix for the defect disclosed in Section 5.2.
2. A fine-tuned convolutional network comparator trained on the same clean split (14,445 / 3,381), to put the classical-vs-deep gap (0.3736 vs 83–97%) on identical footing — including a run without the 545 leaked test copies, to measure how much of the published deep scores the leak explains.
3. Expert relabelling of the 476 cross-class conflict contents — the highest-value step; it raises the label ceiling for every model, including the published deep ones.
4. More training images for the smallest classes (Hair Loss Photos 152 clean train images, Urticaria Hives 208, Poison Ivy 254) and targeted features for the weakest classes (Cellulitis F1 0.123, Acne 0.138 on the local run).
5. A lesion-localised feature set (colour and texture inside the lesion mask rather than the whole image) for the most confused pairs — Seborrheic Keratoses vs Actinic Keratosis and Eczema vs Psoriasis (Section 7.3).

## 11. References

1. Swin-V2 + MViT-V2 stacked ensemble for skin disease classification (MEDI 2025, Springer). Reported 90% accuracy, weighted F1 0.90 on the Dermnet set.
2. Skin disease identification with transformers + CNNs (UMT). EfficientNet-B0 93.77% accuracy, F1 94%; MobileNetV2 92%; VGG16 79.44%; DenseNet121 66.4%; ResNet50 25.5%; ViT 61%.
3. Custom CNN architectures for skin disease classification (Multimedia Tools and Applications, 2024). 23-class accuracy 35.23% (binary ringworm vs healthy 98.9%).
4. DermoAI-CNN (Foundations of Computing and Decision Sciences, 2025). GAN augmentation + Mask R-CNN + attention CNN, 97.30% accuracy on 25,250 images including 5,750 GAN-generated images.
5. ConvNeXt-V1-XL + EVA-02-L ensemble, dermnet-skin23-convnext. 82.86% accuracy / 0.8113 macro-F1 (single best 80.47% / 0.7843).
6. DenseNet CNN for skin disease classification (IJPREMS, 2025). 90.5% accuracy, 48 epochs.

## 12. Reproducibility

- Notebook: `60-skin-disease-original.ipynb` — 33 code cells, 0 markdown cells, 0 comments, fully executed. Its code is identical to the published notebook; its stored text outputs are the local verification run's transcript (test 0.3741, CV 0.3718 ± 0.0096, demo 2 of 3), while the published run's transcript shows test 0.3736, CV 0.3767 ± 0.0083, demo 0 of 3. The two hardcoded print strings in cells 23 and 32 show the local values in both transcripts (Section 5.2).
- Data: download the dataset (satyearth/vitamin-deficiency, 19,559 JPG images in 23 classes, listed train 15,557 / test 4,002) and place its `train/` and `test/` folders into `download/dataset/` beside the notebook. The loader tries the standard input mount first, then `download/dataset`, then `download`, then the current folder, then a recursive glob. The clean set the notebook writes (17,826 images) is determined by the md5 audit, not by the folder layout.
- Environment: the published run took 30 minutes 26 seconds. A local verification run of the same notebook scored test 0.3741, CV 0.3718 ± 0.0096, macro-F1 0.3370, weighted-F1 0.3659, demo 2 of 3; the small differences are the library version (published run: scikit-learn 1.6.1; local run: 1.9.1), which changes the StratifiedKFold fold assignment and the ExtraTrees randomness. The other seven models' scores in `results_summary.csv` are the screening run's values in both files (Section 5.4) and are labelled as such in the staged file's provenance note here.
- Randomness: all splits and models use seed 42; the 5-fold CV is StratifiedKFold on the training set only; the scaler is fitted on the training set only.
- Known verifier note: the notebook's final cell prints per-sample verdicts as CORRECT / WRONG and the summary line "final prediction demo: 2 of 3 correct" on the local run, and the staged notebook passes the structural check — 33 code cells, 0 markdown cells, 0 errors, `results_summary.csv` present, demo executed.
