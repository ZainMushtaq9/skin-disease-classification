# Phase 3 — Notebook Code Audit (line-by-line + clean-kernel re-execution) — Project 60

**Project:** 60-skin-disease (Dermnet 23-class collection, classical ML)
**Auditor:** Phase 3 worker (subagent 6414034e), 8 Dec 2026
**Original notebook:** `~/workspace/kaggle-original/60-skin-disease/60-skin-disease-original.ipynb` — 33 code cells, 0 markdown, 0 comments, 0 docstrings; md5 `74d45df981f74bb62f515aa84d003cf5`
**Environment:** `~/workspace/venv_nb/bin/python` — Python 3.12, scikit-learn 1.9.1, xgboost 3.4.1, nbclient 0.11.0 (the execution engine behind `jupyter nbconvert`)
**Originals protection:** md5 of all 19,628 project files recorded BEFORE any run in `working/60/pre_run_md5.txt`; re-verified AFTER every run (`working/60/post_run_md5.txt`) — **all original files byte-identical**. `results_summary.csv` and `features.csv` were backed up before the runs (`results_summary.csv.bak`, `features.csv.bak`); the re-executions rewrote `results_summary.csv` with byte-identical content (re-run values equal the stored local values), and the backup was restored after each run regardless (md5 `a09f50cee6612d5372c71883d91e2ae5` throughout). No original file was modified, overwritten or deleted.

## 1. Execution method (and why nbclient, not the nbconvert CLI)

The task specified `jupyter nbconvert`. A probe (`/tmp/nbprobe/probe.ipynb`, since wiped by the 7 Dec 19:44 UTC service restart) established that **nbconvert executes with the kernel cwd set to the notebook file's own directory**. The re-executed copy must live in `working/60/` (originals are read-only), but the notebook's relative paths (`download/dataset`, `features.csv`, `results_summary.csv`) only resolve from the project folder. Executing the copy in place therefore cannot work via the CLI. The runs below use **nbclient directly — the exact engine `jupyter nbconvert` calls — with `resources={'metadata': {'path': <project folder>}}`**, i.e. a clean kernel whose cwd is the project folder, exactly as the original run. Runner scripts (persistent, in `working/60/`): `reexecute_original.py`, `reexecute_corrected.py`, `build_corrected.py`.

## 2. Clean-kernel re-execution of the ORIGINAL notebook

- **Run:** copy of the original (byte-identical, md5 `74d45df981f74bb62f515aa84d003cf5`) → `working/60/60-reexecuted.ipynb`; log `working/60/reexecution_original.log`.
- **First attempt FAILED at 52 s** — kernel died (`nbclient.exceptions.DeadKernelError`) when the VM service restarted mid-run (7 Dec 19:44 UTC); the partial notebook showed cells 1–8 freshly executed and cell 9 (full PIL scan) in flight. The restart also wiped `/tmp`, including the Phase 2 scratch scripts and the cell dump (the Phase 2 *report* was already saved and is unaffected).
- **Second attempt: COMPLETED. Runtime 689.8 s (11.5 min), exit 0, 0 cells with error outputs.**

### Headline deltas: re-executed run vs stored (local) outputs

| Metric (ExtraTrees balanced, kept model) | Stored output | Re-executed | Delta |
|---|---|---|---|
| Train accuracy | 1.0000 | 1.0000 | 0 |
| 5-fold CV (train only) | 0.3718 ± 0.0096 | 0.3718 ± 0.0096 | 0 |
| CV folds | [0.3752, 0.3721, 0.3877, 0.3638, 0.3603] | [0.3752, 0.3721, 0.3877, 0.3638, 0.3603] | 0 |
| Test accuracy (n=3,381) | 0.3741 | 0.3741 | 0 |
| Test macro-F1 / weighted-F1 | 0.3370 / 0.3659 | 0.3370 / 0.3659 | 0 |
| Train–test gap | 0.6259 | 0.6259 | 0 |
| Before-fix (no class weights) test / macro-F1 | 0.3691 / 0.3216 | 0.3691 / 0.3216 | 0 |
| Learning curve CV (1926→9630) | 0.2575 → 0.3564 | 0.2575 → 0.3564 | 0 |
| Per-class F1 (all 23), confusion top-10, support–F1 corr 0.384 | as stored | identical | 0 |
| Demo (first 3 test rows) | 2 of 3 correct | 2 of 3 correct | 0 |
| EDA/audit counts (cells 5/7/9/11/20/21) | as stored | identical | 0 |

**The local run reproduces exactly — bit-for-bit on every measured number.** The only two text differences across all 33 cells:
1. **Cell 13:** "computed in 89.0 s" (stored) vs "15.8 s" (re-executed) — wall-clock only; all RGB values identical.
2. **Cell 31:** stored output says the published deep nets reach "**81–94%**"; the re-executed output says "**83–97%**" — because the cell *source* says 83–97% and the stored output was stale (source edited after execution). The re-execution **resolves** the disclosed source/output mismatch (see issue J4): stored output now matches source. No measured number is affected.

All **11 PNG figure outputs are byte-identical** (md5 of the embedded base64) between the stored notebook and the re-execution.

### Local run vs published run (for the record — not a re-execution delta)

| Metric | Local (this re-execution) | Published (Kaggle, parent-verified) |
|---|---|---|
| Test accuracy | 0.3741 | 0.3736 |
| CV | 0.3718 ± 0.0096 | 0.3767 ± 0.0083 |
| Macro-F1 / weighted-F1 | 0.3370 / 0.3659 | 0.3351 / 0.3644 |
| Demo | 2/3 | 0/3 |

The 0.0005 test-accuracy difference and the demo swing are consistent with the known library-version difference (published scikit-learn 1.6.1 vs local 1.9.1) and with ExtraTrees' `random_state=42` not fully pinning tie-breaking across versions. Both runs are honest measurements of the same pipeline; neither is "wrong".

## 3. Line-by-line audit — issue table

Severity: **Critical** = wrong result or wrong claim; **Major** = misleading code/output that could change a result or a claim, or a stale value presented as current; **Minor** = cosmetic, robustness or design weakness with no effect on any reported number. Every cell (1–33) was read in full (source + stored outputs).

| Cell | Original code (essence) | Problem | Correction (in corrected notebook) | Test result |
|---|---|---|---|---|
| 1 | `warnings.filterwarnings("ignore")`; imports `LogisticRegression, SVC, RandomForestClassifier, ExtraTreesClassifier, HistGradientBoostingClassifier, KNeighborsClassifier, MLPClassifier, xgboost` | **Minor.** All warnings suppressed (hides e.g. sklearn convergence warnings). Six imported models are never used in this notebook — screening lives in `models_screening.py`. Dead imports mislead a reader about what the notebook trains. | Not changed (cosmetic; removing imports would change nothing numerically and the task limits fixes to intended ones). | — |
| 2 | `CLASSES` (23 names), `SEED=42`, `N_FEATURES=59`, `IMG_SIZE=96`, `TSIZE=64` | No issue. Constants match the data (23 folders, 59 features verified in cell 21). | — | Re-executed output identical. |
| 3 | ROOT search: Kaggle path, then `download/dataset`, `download`, `.`; glob fallback | No issue. Resolves to `download/dataset` locally. Deterministic order. | — | Re-executed output identical. |
| 4 | Lists class folders per split | No issue. | — | Identical. |
| 5 | `inventory()` counts all files per class/split | No issue (counts all files, but cell 8 proves all 19,559 are `.jpg`, so counts are exact). | — | Identical; independently verified in Phase 2. |
| 6 | Bar chart of images per class | No issue. | — | PNG byte-identical. |
| 7 | Imbalance stats, test_share | No issue. Acne 27.1% test share correctly reported (uploader's split, not 80/20). | — | Identical; verified in Phase 2. |
| 8 | Extension census; basename-duplicate count (703) | No issue. | — | Identical; basename count re-verified in Phase 2 (703). |
| 9 | Full PIL scan: `Image.open` + `load()`, mode, mean brightness | No issue. | — | Identical; independently re-scanned in Phase 2 (0 unreadable, 0 non-RGB, sizes match). |
| 10 | Aspect-ratio stats + histogram; print claims resize to 96×96 | No issue. | — | Identical; PNG byte-identical. |
| 11 | md5 audit; `parts[-3]`/`parts[-2]` path parsing; keep rule (train first, then path); prints 476/978/755/545/17826/14445/3381/41 | **Minor (wording).** "leaked test rows removed (image also in train): 545" counts test rows sharing an md5 with train, but 145 of the 545 were removed as cross-class conflicts and 400 as duplicate extras — the sentence conflates the two removal reasons. The number and the total accounting (978 + 755 = 1,733) are exact. **Minor (robustness).** Split/class parsed from path depth; breaks if the layout changes. | Not changed (number is correct; rewording alone was out of the intended-fix scope). | Identical; md5 audit independently reproduced exactly in Phase 2. |
| 12 | Sample-image grid (first file per class) | No issue. | — | PNG byte-identical. |
| 13 | RGB stats, first 40 files per class (alphabetical) | **Minor (sampling).** First-40-alphabetical is not random; filenames are source-ordered, so the sample could correlate with image origin. Values are what they are (a descriptive sample, correctly labelled as such). | Not changed (changing the sample would change the reported RGB table; noted for Phase 12). | Identical except wall-clock (89.0 s → 15.8 s). |
| 14 | RGB bar chart + channel separation | No issue. | — | Identical; PNG byte-identical. |
| 15 | Colour ratios (excess red etc.) + chart | No issue. Formulas correct as coded. | — | Identical; PNG byte-identical. |
| 16 | HSV/LAB stats, first 40 per class | **Minor (sampling).** Same first-40 caveat as cell 13. | Not changed (same reason). | Identical. |
| 17 | Texture: `rng = default_rng(42)`, 50 random/class; LBP uniform share, Sobel | No issue. `uniform_share` correctly counts LBP values 0–8 (uniform method → 9 = non-uniform). Seeded, reproducible. | — | Identical. |
| 18 | Brightness by class + histogram | No issue. | — | Identical; PNG byte-identical. |
| 19 | Correlation heatmap; "strongest absolute correlations": `np.argsort(vals.ravel())[::-1][:6]` then filters `a < b` and dedupes | **Minor (genuine bug, incomplete output).** The flat top-6 contains each pair twice ((i,j) and (j,i)), so after the `a < b` filter only **3** pairs print although the heading promises the strongest correlations (6 were clearly intended). Values shown are correct; the list is just truncated. | Rewrote the selection to walk the sorted flat indices, skip the diagonal and already-seen unordered pairs, and stop after 6 unique pairs. | **Fixed — verified:** corrected run prints 6 pairs: brightness–mean_G 0.984, brightness–mean_R 0.952, std_B–std_G 0.941, brightness–mean_B 0.928, mean_G–mean_R 0.920, std_R–std_G 0.919. Figure PNG byte-identical. |
| 20 | Four `print(...)` verdict lines with **hard-coded literals** (19559, 15557, 4002, 1733, 978, 755, 545, 17826, 14445, 3381, 312→41, "270 were exact copies") | **Major (stale literals).** Every number is a literal typed into the print strings, not computed from the run's own variables (`inv`, `audit`, `kept`, …). Correct for this dataset today, wrong on any re-run with different data, and unverifiable from the code alone. | Rewrote all four prints to compute every number from `inv`/`audit`/`clean_audit`/`kept`/`wrong_mode`/`unreadable`/`non_jpg`, including the exact-copy count for Acne (removed Acne test rows whose md5 is in the train md5 set). | **Fixed — verified, with a catch caught by verification:** my first corrected version computed the Acne figure as 312 − 41 = **271**, but the true exact-copy count is **270** — 271 Acne test rows were removed, of which 270 are exact train copies and 1 (`milia-3.jpg`) was removed as a cross-class conflict (Acne vs Light Diseases). The original literal "270" was correct. The corrected cell now computes 270 from the data (verified against `inventory.csv`/`clean_inventory.csv`). Final v3 output matches the original's numbers exactly. |
| 21 | `extract_features()` (59 features: RGB 18, HSV 6, LAB 6, ratios 5, grey 4, LBP 10, HOG 8, Sobel 2); `build_features("features.csv")` cache check | **Minor (cache validation).** Cache reuse checks only `len(cached) == len(inv_rows)` and image_id set equality — not split/class/md5. A dataset change that kept filenames would silently reuse stale features. **Minor (reproducibility).** `Image.resize` uses the implicit Pillow default resample filter (not specified in code). Feature count arithmetic verified: 18+6+6+5+4+10+8+2 = 59 ✓. | Not changed (cache was valid in every run here; the check is a robustness note for Phase 12). | Cache hit in both re-executions: `(17826, 62)`, 0 missing values. `features.csv` keys verified equal to the kept set in Phase 2. |
| 22 | LabelEncoder, train/test split from `features.csv`, `StandardScaler().fit(Xtr)`, `compute_sample_weight("balanced", ytr)` → `sw` | **Minor (dead variable).** `sw` is computed and printed about ("balanced sample weights computed from train only") but never used by any fit in the notebook (see cell 23). The kept model gets its balance from `class_weight="balanced"`, not from `sw`. Scaler correctly fit on train only. | Not changed (kept the computation + print so cell 22's output is unchanged; the dead-variable note stands). | Identical. |
| 23 | `ExtraTreesClassifier(200, class_weight="balanced", random_state=42)`; 5-fold CV; `best_model.fit(Xtr_s, ytr, sample_weight=sw) if "ExtraTrees_balanced" == "XGBoost" else best_model.fit(Xtr_s, ytr)`; prints; final print `"(best 0.3741)"` hard-coded | **Major (dead conditional).** The ternary condition `"ExtraTrees_balanced" == "XGBoost"` is always False, so the `sample_weight=sw` branch can never run; the line always reduces to a plain fit. A reader (and cell 22's print) is led to believe sample weights were applied — they were not. Behaviour is correct (class_weight handles balance), but the code misrepresents it. **Major (stale literal).** The 90% print hard-codes `(best 0.3741)`. | Replaced the ternary with a plain `best_model.fit(Xtr_s, ytr)`; replaced the print with `"... (best %.4f) ..." % te_acc` (literal `%` escaped as `%%`). | **Fixed — verified:** corrected run prints identical numbers (test 0.3741, CV 0.3718 ± 0.0096, folds identical), proving the ternary was behaviourally inert. |
| 24 | Before/after class-weight comparison (fresh 5-fold CV for the unweighted model) | No issue. Same folds (same seed/shuffle), fair comparison. | — | Identical. |
| 25 | `learning_curve` (3-fold, sizes 0.2–1.0) | No issue. | — | Identical; PNG byte-identical. |
| 26 | Classification report + confusion matrix | No issue. | — | Identical; PNG byte-identical. |
| 27 | Feature importances, top 15 | No issue. Band claim (0.018–0.020) matches output. | — | Identical; PNG byte-identical. |
| 28 | Per-class F1 table via `pd.DataFrame(rep).T.iloc[:-3]` | No issue. `iloc[:-3]` correctly drops accuracy/macro/weighted rows (they are last in the dict). | — | Identical. |
| 29 | Top-10 confusion pairs; macro-F1 headline rationale; research-use disclaimer | No issue. | — | Identical. |
| 30 | F1 vs support scatter + correlation | No issue. | — | Identical; PNG byte-identical. |
| 31 | Quality-gate prints; source says deep nets reach "**83–97%**" | **Major (source/output mismatch).** The stored output printed "**81–94%**" — the source was edited after execution without a re-run, so source and stored output disagreed. Disclosed in REPORT §5.2; no measured number affected; REPORT consistently uses 83–97%, matching §11 citations (82.86%–97.30%). | No source change needed: re-execution regenerates the stored output from the source. | **Fixed by re-execution — verified:** both the original re-execution and the corrected run now print "83-97%", matching the source. |
| 32 | `summary_rows` = **hard-coded dict** of local-run values (ExtraTrees 1.0/0.3718/0.0096/0.3741/0.3370/0.3659 + 7 screening rows), then overwrites only the kept row from live variables; writes `results_summary.csv`; final print hard-codes `"(best 0.3741)"` | **Major (stale literals).** The summary table is built from typed-in numbers, not from the run. The live-overwrite rescues the kept row on the run that produced the stored outputs, but the printed table on any other run would show stale kept-row values until the overwrite, and the 7 screening rows are literals by construction (they come from `models_screening.py`, not this run — disclosed in the print and in REPORT §5.2/§5.4). `cv_std` is `NaN` for SVM RBF C=1 and LogReg in both CSVs (screening script did not record it) — disclosed, not a notebook defect. | Kept row now initialised directly from live variables (`tr_acc`, `cv_scores.mean()`, `cv_scores.std()`, `te_acc`, `te_f1`, `te_f1w`); the redundant live-overwrite loop removed; final print uses `"%.4f" % te_acc` (`%%`-escaped). The 7 screening rows stay as literals (they cannot be computed in this notebook; their provenance is stated in the print). | **Fixed — verified:** corrected run's printed table is identical to the original's (kept row 1.0000/0.3718/0.0096/0.3741/0.3370/0.3659; screening rows unchanged), and `results_summary.csv` rewritten by the run is byte-identical to the pre-run file. |
| 33 | Demo: first 3 test rows (`demo_idx = [0, 1, 2]`) | **Minor (design).** The first 3 test rows are all Acne (test set is ordered by class), so the demo never exercises multi-class behaviour; 2/3 local vs 0/3 published is version-sensitive (sklearn 1.6.1 vs 1.9.1). | Not changed (changing the demo sample would change the published demo protocol; noted for Phase 12). | Identical (2/3). |

### Issue counts by severity

| Severity | Count | Cells |
|---|---|---|
| Critical | **0** | — |
| Major | **5** | 20 (hard-coded verdict), 23-print (hard-coded 0.3741), 23-fit (dead ternary), 31 (source/output mismatch), 32 (hard-coded summary) |
| Minor | **10** | 1 (warnings + unused imports), 11 (wording + path parsing), 13/16 (first-40 sampling), 19 (top-6 prints 3), 21 (cache check + implicit resample), 22 (`sw` unused), 33 (demo all-Acne) |
| **Total** | **15** | |

No issue changes any reported headline number: the re-execution reproduces every measured value exactly, and the corrected notebook's numbers are identical to the original's.

## 4. Corrected notebook

- **File:** `working/60/60-corrected.ipynb` (executed, 33 code cells).
- **Builder:** `working/60/build_corrected.py` (reads the original, applies the 4 cell edits, clears outputs, verifies format programmatically).
- **Changes — ONLY cells 19, 20, 23, 32** (verified by source diff against the original). No other cell touched. No markdown cells added, no comments added.
- **Format verification (tokenize, on the executed file):** 33 cells, **0 markdown cells, 0 comment tokens, 0 docstrings**.
- **Execution:** clean kernel, cwd = project folder; **v3 run completed, 511.2 s, exit 0, 0 error outputs** (log `working/60/reexecution_corrected.log`).
  - v1 failed at cell 20 (`TypeError: not enough arguments for format string`) — the literal "100%" in a `%-formatted` string. Fixed by escaping (`100%%`); the same latent trap in the "90%" prints of cells 23/32 was fixed at the same time (`90%%`).
  - v2 completed (514.1 s, 0 errors) but printed **271** for the Acne exact-copy count — wrong (see cell 20 row above: true value 270, verified against `inventory.csv`/`clean_inventory.csv`). The computation was corrected to count removed Acne test rows whose md5 is in the train md5 set, and the notebook was rebuilt and re-executed as v3.
  - v3 output check: text outputs differ from the original re-execution **only in cells 13 (wall-clock) and 19 (6 pairs instead of 3)**; cell 20 now matches the original exactly (including 270); all 11 PNGs byte-identical; headline numbers identical.
- **Results of the corrected run:** test 0.3741, CV 0.3718 ± 0.0096, macro-F1 0.3370, weighted-F1 0.3659, gap 0.6259, demo 2/3 — **identical to the original run**.

## 5. What was NOT fixed (deliberate, for Phase 12)

- The 7 screening rows in `results_summary.csv` remain hard-coded literals (they are screening-run values from `models_screening.py`, disclosed in the notebook print and REPORT §5.2/§5.4). Re-measuring them inside this notebook would change the notebook's scope.
- `cv_std` remains blank (NaN) for SVM RBF C=1 and LogReg in both CSVs (screening script did not record it; disclosed in REPORT §5.2).
- Minor issues (unused imports, warnings suppression, `sw` dead variable, cache-check weakness, first-40 sampling, demo composition) are documented above, not silently fixed — they do not affect any number.
- The Phase 2 residual near-duplicate leakage (18 test images pixel-near-identical to train images, surviving the md5-only cleaning) is a dataset/method finding, not a notebook code defect; a perceptual-hash cleaning step belongs in Phase 12, not in this code fix.

## 6. Verdict (Phase 3)

- **Re-execution: PASS.** The original notebook runs clean from a clean kernel in 689.8 s with 0 errors and reproduces its stored local-run outputs exactly on every measured number and every figure (only wall-clock and the already-disclosed cell-31 stale output differ).
- **Code audit: 15 issues (0 critical, 5 major, 10 minor), all 5 major fixed and verified in the corrected notebook.** The corrected notebook executes clean (511.2 s, 0 errors), keeps 0 markdown / 0 comments / 0 docstrings, and reproduces the original's headline numbers exactly.
- **Originals: untouched** — full-tree md5 re-verified byte-identical after all runs.

## 7. Evidence index

- `working/60/pre_run_md5.txt` (19,628 files, before any run) and `working/60/post_run_md5.txt` (after all runs) — diff empty.
- `working/60/60-reexecuted.ipynb` + `working/60/reexecution_original.log` (+ `reexecute_original.py`).
- `working/60/60-corrected.ipynb` + `working/60/reexecution_corrected.log` (+ `build_corrected.py`, `reexecute_corrected.py`).
- `working/60/results_summary.csv.bak`, `working/60/features.csv.bak` (pre-run backups; md5s `a09f50cee6612d5372c71883d91e2ae5` / `2fcce37c18ceb0d69dcf81b7ffa7b0d8` unchanged throughout).
- Phase 2 companion deliverable: `working/60/phase2_dataset_audit.md`.
- Note: a VM service restart (7 Dec 19:44 UTC) killed the first re-execution attempt at 52 s and wiped `/tmp` (Phase 2 scratch scripts and the cell dump were lost; the Phase 2 report and all `working/60/` files survived). The restart is recorded here because it explains the two-attempt original re-execution and the loss of the `/tmp` scratch artefacts.
