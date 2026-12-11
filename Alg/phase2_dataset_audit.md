# Phase 2 — Dataset Authenticity & Quality Audit — Project 60: Skin Disease Classification

**Project:** 60-skin-disease (Dermnet 23-class collection, classical ML)
**Auditor:** Phase 2 worker (subagent 6414034e), 8 Dec 2026
**Project folder:** `~/workspace/kaggle-original/60-skin-disease/`
**Dataset on disk:** `download/dataset/` (train/ + test/, 23 class folders each)
**Method:** every number below was recomputed from disk in this pass. Nothing was downloaded. The md5 analysis re-uses the fresh full-tree hash file `~/workspace/master-research-audit/working/60/pre_run_md5.txt` (19,628 files hashed 7 Dec 2026 19:29 PKT). PIL scan, dHash scan and pixel-verification scripts ran in this pass (`/tmp/p2_pil_scan.py`, `/tmp/p2_dhash2.py`, follow-up pixel checks; results in `/tmp/p2_pil_results.json`, `/tmp/p2_dhash_results.json`, `/tmp/p2_close_pairs_v2.json`).

## 1. Source, version, licence, permitted use

| Item | Finding | Evidence |
|---|---|---|
| Kaggle slug | `satyearth/vitamin-deficiency`, title "skin-disease-image-dataset" | Kaggle page text fetched 8 Dec 2026 (page crawled 2026-12-05 22:21 UTC); notebook cell 2 `DATASET_SLUG` |
| Version / updated | Updated **2026-11-02** (2026-11-02T09:36:49.597Z) | Kaggle page "Additional Details" |
| Archive on disk | `download/vitamin-deficiency.zip`, **1,847,748,564 B**, md5 `2285353fb3f655f6e9f5e4bb7d307c8a`; `unzip -l` lists **19,559 files**, uncompressed 1,850,517,236 B; zip entry dates 2026-11-02 09:38–09:40 | `md5sum`, `unzip -l` |
| Duplicate storage | `download/part0`–`part3` are 4 equal chunks of **461,937,141 B** each; `cat part0 part1 part2 part3 | md5sum` = `2285353fb3f655f6e9f5e4bb7d307c8a` = zip md5 exactly. The same 1.85 GB is stored twice (zip + 4 parts); `download/` totals 5.3 GB. A leftover `vitamin-deficiency.zip.kaggle-partial` (73 B) is also present. | `stat`, `md5sum`, `cat … | md5sum` |
| Licence | **Unknown.** Stated verbatim as "Unknown" on the Kaggle page ("## License / Unknown"). **No licence file exists on disk** (no LICENSE*/README* in `download/`, none inside the zip — `unzip -l` grep for licen/readme/.txt/.md/.csv returns nothing) and no licence is stated in `github/README.md` / `github/REPORT.md` on disk. **No licence is claimed here; none may be assumed.** | Kaggle page L30–32; `find download -iname '*licen*' -o -iname '*readme*'` (no hits); `unzip -l` grep |
| Stated purpose / limits | "Intended for educational and research purposes, including deep learning, computer vision, transfer learning, image classification, and explainable AI experiments." — "**This dataset is not intended for clinical diagnosis or medical decision-making. The category labels represent broad skin disease groups and require independent validation.**" | Kaggle page L16–22 (About Dataset) |
| Source organisation | **Not stated on the Kaggle page.** The page lists no author, organisation, provenance or source collection (Metadata sections Authors / Coverage / DOI / Provenance are empty in the fetched text; uploader is the Kaggle user `satyearth`). The "Dermnet collection" attribution is **project-asserted, not page-stated**: `novelty_survey.md` and `github/REPORT.md` identify the images as the well-known Dermnet collection, citing the original Kaggle Dermnet upload `shubhamgoel27/dermnet` (41.3K downloads, 314 notebooks). The 23 class-folder names match DermNet NZ's image-library category names, which is consistent with, but not proof of, that origin. No Dermnet/dermnet.com attribution file exists on disk. | Kaggle page L252–266; `novelty_survey.md`; `github/REPORT.md` |
| Research-use limits | Research/education only per the page text above; no clinical use; labels are broad disease groups, not diagnoses; no licence grants any specific reuse right (licence Unknown). Any redistribution or commercial use is unlicensed on the evidence available. | Kaggle page L18–22, L30–32 |

## 2. Exact counts per class (recomputed from disk)

Command: fresh md5 walk of `download/dataset/` (`pre_run_md5.txt`, filtered to 19,559 `.jpg` paths) + `find download/dataset -type f | wc -l`.

| Class | Train | Test | Total | Test share |
|---|---|---|---|---|
| Acne and Rosacea Photos | 840 | 312 | 1,152 | 27.1% |
| Actinic Keratosis Basal Cell Carcinoma and other Malignant Lesions | 1,149 | 288 | 1,437 | 20.0% |
| Atopic Dermatitis Photos | 489 | 123 | 612 | 20.1% |
| Bullous Disease Photos | 448 | 113 | 561 | 20.1% |
| Cellulitis Impetigo and other Bacterial Infections | 288 | 73 | 361 | 20.2% |
| Eczema Photos | 1,235 | 309 | 1,544 | 20.0% |
| Exanthems and Drug Eruptions | 404 | 101 | 505 | 20.0% |
| Hair Loss Photos Alopecia and other Hair Diseases | 239 | 60 | 299 | 20.1% |
| Herpes HPV and other STDs Photos | 405 | 102 | 507 | 20.1% |
| Light Diseases and Disorders of Pigmentation | 568 | 143 | 711 | 20.1% |
| Lupus and other Connective Tissue diseases | 420 | 105 | 525 | 20.0% |
| Melanoma Skin Cancer Nevi and Moles | 463 | 116 | 579 | 20.0% |
| Nail Fungus and other Nail Disease | 1,040 | 261 | 1,301 | 20.1% |
| Poison Ivy Photos and other Contact Dermatitis | 260 | 65 | 325 | 20.0% |
| Psoriasis pictures Lichen Planus and related diseases | 1,405 | 352 | 1,757 | 20.0% |
| Scabies Lyme Disease and other Infestations and Bites | 431 | 108 | 539 | 20.0% |
| Seborrheic Keratoses and other Benign Tumors | 1,371 | 343 | 1,714 | 20.0% |
| Systemic Disease | 606 | 152 | 758 | 20.1% |
| Tinea Ringworm Candidiasis and other Fungal Infections | 1,300 | 325 | 1,625 | 20.0% |
| Urticaria Hives | 212 | 53 | 265 | 20.0% |
| Vascular Tumors | 482 | 121 | 603 | 20.1% |
| Vasculitis Photos | 416 | 105 | 521 | 20.2% |
| Warts Molluscum and other Viral Infections | 1,086 | 272 | 1,358 | 20.0% |
| **TOTAL** | **15,557** | **4,002** | **19,559** | **20.5%** |

- Counts match the notebook cell 5 stored output and the Kaggle page ("Training Images: 15,557, Testing Images: 4,002, Total Images: 19,559, Classes: 23") **exactly, cell for cell**.
- All 23 classes are present in both splits; no empty class folder.
- **Split-ratio anomaly:** 22 of 23 classes are ~80/20 train/test, but **Acne is 840/312 = 72.9/27.1%** — the listed split is not a uniform 80/20. (This is a property of the uploader's split, not an error in the notebook; the notebook reports it in cell 7.)
- **Class imbalance (train):** largest Psoriasis 1,405 vs smallest Urticaria 212 → ratio **6.63**; 13 of 23 classes have <500 train images. Test support ranges 53–352.

## 3. File formats & corruption (full PIL scan, all 19,559 images)

Script `/tmp/p2_pil_scan.py` (PIL `Image.open` + `load()` + RGB conversion + brightness, every file). Result `/tmp/p2_pil_results.json`:

| Check | Result |
|---|---|
| Files checked | 19,559 |
| Extensions | `.jpg` 19,559; non-JPG 0 |
| Decoded format | JPEG 19,559 (all) |
| Unreadable / corrupt | **0** |
| Non-RGB mode | **0** |
| Near-black (mean < 5) | **0** |
| Near-white (mean > 250) | **0** |
| Width | min 314, max 720, mean 658.3 px |
| Height | min 359, max 1,128, mean 544.6 px |
| Most common sizes | 720×472 (4,943), 720×480 (2,249), 480×720 (1,111), 720×474 (602), 720×477 (543) |

All values match the notebook cell 9 stored output exactly. No corrupt, truncated or non-image file exists in the dataset. (Note: PIL `load()` succeeded on every file; no truncated-JPEG warning was raised. EXIF was not stripped or examined beyond the two files checked in §5 — no EXIF was present on those two.)

## 4. Duplicates, label conflicts, train/test contamination (md5, recomputed)

Method: fresh md5 of all 19,559 files (from `pre_run_md5.txt`); group by md5; apply the notebook's own cleaning rule (drop every md5 appearing under >1 class; then keep the first copy per md5 with train ranked before test, ties by path sort). Results in `/tmp/p2_md5_results.json`.

| Measure | This audit | Notebook cell 11 stored output | Match |
|---|---|---|---|
| Total images | 19,559 | 19,559 | ✓ |
| Unique content hashes (md5) | 18,302 | 18,302 | ✓ |
| Cross-class conflicted md5s | 476 | 476 | ✓ |
| Rows in conflicted md5s (dropped) | 978 | 978 | ✓ |
| Duplicate extra copies (same md5, same class) | 755 | 755 | ✓ |
| Images kept | 17,826 | 17,826 | ✓ |
| Kept train / kept test | 14,445 / 3,381 | 14,445 / 3,381 | ✓ |
| Images removed total | 1,733 | 1,733 | ✓ |
| Test rows whose md5 also occurs in train | 545 | 545 ("leaked test rows removed") | ✓ |
| of which same-class test copies of train images | 400 | — (not separately stated) | — |
| of which in cross-class conflicted groups | 145 | — (545 − 400) | — |
| Kept Acne test images | 41 of 312 listed | 41 | ✓ |
| Distinct basenames | 18,856; 698 basenames occur >1×; 703 extra rows share a basename with another file | 703 (cell 8) | ✓ |

Cross-checks against prior audit artefacts (all recomputed here, not trusted):
- `inventory.csv` (19,559 rows): after normalising its absolute paths to the fresh-hash paths, **0 md5 mismatches, 0 missing paths, 0 extra paths**.
- `clean_inventory.csv` (17,826 rows): re-applying the notebook's keep rule reproduces its `keep` flags with **0 differences**.
- `cross_split_duplicates.csv` (1,122 rows): its md5 set equals the recomputed set of md5s present in both splits (**541 md5s**) exactly.
- `features.csv` (17,826 × 62): 0 NaN; row keys (split, class, image_id) are **exactly equal** to the kept set; 0 duplicate rows; feature range −60.01 to 90.89.

Interpretation: the md5 audit is arithmetically exact and fully reproducible. The listed split is heavily contaminated in the exact-byte sense: **13.6% of listed test images (545/4,002) are byte-identical to a train image**, and **5.0% of all images (978/19,559) carry two different class labels**. The notebook's cleaning removes all of it — but only in the exact-byte sense (see §5).

## 5. Near-duplicates — what md5 cannot see (NEW finding)

The notebook's cleaning uses exact md5 only. This pass adds a perceptual check the notebook never ran: 64-bit dHash for all 19,559 images, then pixel verification (mean absolute difference at 64×64 grayscale, re-checked at 256×256 RGB) for every candidate pair. Scripts `/tmp/p2_dhash2.py` + follow-up checks; hashes saved at `/tmp/p2_dhash_hashes.pkl`.

| Measure | Result |
|---|---|
| Images dHash-hashed | 19,559 |
| Exact-dHash collision groups | 1,303 groups / 2,802 rows |
| Groups whose members have differing md5 | 149 groups / 428 rows |
| Pixel-verified close pairs, different md5, mean abs diff < 3/255 at 64×64 | **87 pairs** (median diff of all same-group pairs was 30.3 — the <3 threshold is far outside random similarity) |
| of which cross-split | **27 pairs** (22 same-class, 5 cross-class) |
| of which same-split | 60 pairs |
| Close pairs with BOTH members in the notebook's kept set | 57 pairs |
| Distinct kept images in cross-split close pairs | **36 (18 test + 18 train)** |
| Hamming-distance-1 cross-split pairs | 830 — but a random sample of 8 showed pixel diffs of 14.3–58.8, i.e. these are distinct but visually similar photos, **not** duplicates; do not count them as leakage |

Worked examples (diff < 0.12/255, i.e. pixel-identical for practical purposes; full-resolution 256×256 RGB re-check: 93 of 128 candidate pairs < 1.0, 42 < 0.1):
- `train/Eczema Photos/03ContactDermLids1.jpg` vs `train/Poison Ivy Photos and other Contact Dermatitis/allergic-contact-dermatitis-178.jpg` — diff 0.015
- `train/Poison Ivy Photos and other Contact Dermatitis/allergic-contact-dermatitis-166.jpg` vs `test/Poison Ivy Photos and other Contact Dermatitis/allergic-contact-dermatitis-165.jpg` — diff 0.036 (cross-split)
- `train/Eczema Photos/eczema-chronic-19.jpg` vs `train/Eczema Photos/eczema-face-2.jpg` — diff 0.033

Caution recorded: the dHash=0 group (40 images, all with a zero gradient hash) is a degenerate bucket of smooth/low-gradient photos — its members differ by 10–47/255, so exact-dHash grouping alone overstates duplication; only the pixel-verified <3 pairs are claimed here. Conversely the <3 threshold may still miss re-encodings that differ by cropping or colour shift; 87 is a lower bound for near-duplicates, not an exhaustive count.

**Consequence:** after the notebook's md5 cleaning, **18 test images (0.53% of the 3,381-image clean test set) remain that are pixel-near-identical to a train image**. The "leakage-free" description of the clean set is therefore exact-byte leakage-free only; a small residual near-duplicate leakage (~0.5% of test) survives. At 0.53% of test, the maximum direct effect on test accuracy is bounded by ~0.5 points, and the headline (0.374) is not overturned — but the claim in the report should be qualified, and a perceptual-hash cleaning step is a justified Phase 12 correction.

## 6. Label quality, missing values, bias

- **Labels:** folder names only; no label file, no per-image metadata, no annotator information, no inter-rater data on disk or on the Kaggle page. Label quality is therefore unmeasurable from the artefacts — the only evidence is the internal inconsistency the md5 audit exposes: 476 identical images filed under 2+ different class labels (978 rows), i.e. at least 2.4% of listed rows are provably mislabelled under one of their labels (the true label of those images is unknowable from the data). The notebook drops all of them, which is the conservative choice.
- **Missing values:** not applicable to the image files (no tabular data). `features.csv` has 0 missing values (verified §4).
- **Missing files:** none — every listed class folder is populated; zip file count (19,559) equals disk count (19,559).
- **Sampling / selection bias:** the split is the uploader's, not a documented random split (Acne 27.1% test vs ~20% elsewhere, §2). No patient/subject IDs exist, so same-patient leakage across splits cannot be checked — a structural limitation of this dataset for any clinical claim. Images are web/clinic photos of varying size and framing (314–720 px wide); no skin-tone, age, sex, body-site or device metadata is present, so subgroup/fairness analysis is impossible from the data as supplied.
- **Outliers:** no near-black/near-white images (§3). No other outlier check is meaningful on raw photos without a reference distribution.

## 7. Verdict (Phase 2)

- **Counts, formats, corruption, md5 audit: VERIFIED.** Every notebook CLAIM about the dataset (19,559 / 15,557 / 4,002 / 23 classes / 0 unreadable / 0 non-JPG / all RGB / sizes / 476 conflicts / 978 rows / 755 extras / 1,733 removed / 17,826 kept / 14,445 / 3,381 / 545 leaked / Acne 312→41) reproduces exactly from disk in this independent pass.
- **Licence: UNKNOWN — stated as such on Kaggle; nothing on disk.** No reuse right is established; this must stay disclosed in any report.
- **Source organisation: NOT STATED on the Kaggle page.** "Dermnet collection" is a project-level identification (consistent with folder names and the cited original upload), not a page-stated provenance.
- **NEW — residual near-duplicate leakage: 18 test images (0.53% of clean test) are pixel-near-identical to train images and survive the md5-only cleaning.** Minor severity for the headline numbers (bounded effect ~0.5 pt), but the "leakage-free" wording needs qualification and a perceptual-hash cleaning step belongs in Phase 12.
- **Label noise is structural:** ≥2.4% of rows provably carry conflicting labels; the notebook's drop-all-conflicts handling is conservative and correct; no label ground truth exists to do better.

## 8. Evidence index (commands run in this pass)

- `find . -type f -print0 | sort -z | xargs -0 md5sum > ~/workspace/master-research-audit/working/60/pre_run_md5.txt` (19,628 files; dataset md5s reused for §4)
- `/tmp/p2_md5_audit.py` → `/tmp/p2_md5_results.json` (per-class counts, md5 groups, keep-rule replay, inventory/clean_inventory/cross_split checks)
- `/tmp/p2_pil_scan.py` → `/tmp/p2_pil_results.json` (full 19,559-image PIL scan)
- `/tmp/p2_dhash2.py` → `/tmp/p2_dhash_results.json`, `/tmp/p2_dhash_hashes.pkl` (dHash + md5 for all images)
- Pixel-verification snippets (inline python): 64×64 close-pair search, 256×256 RGB re-check, byte-level `cmp` on sample pairs
- `unzip -l download/vitamin-deficiency.zip` (19,559 files; no licence/readme/txt/md/csv entries); `md5sum` zip vs `cat part0–3 | md5sum` (identical)
- Kaggle page fetch: https://www.kaggle.com/datasets/satyearth/vitamin-deficiency (crawled 2026-12-05 22:21 UTC; fetched 8 Dec 2026)
- `features.csv` key/NaN check (inline python): 17,826×62, 0 NaN, keys == kept set
