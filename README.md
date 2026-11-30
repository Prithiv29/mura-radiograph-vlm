# Leak-free multi-task radiograph analysis on MURA

ConvNeXt–Swin fusion, Grad-CAM++ and classifier-grounded report generation, evaluated with a patient-level split.

> **Research prototype. Not a medical device and not for diagnosis or treatment decisions.**
> Generated findings and machine translations are unverified and were not reviewed by a radiologist or a clinician.

## What this is

A re-evaluation of a published MURA system that reported 99.4% accuracy from a random 80/20 image-level split.
This project rebuilds the pipeline with a patient-level split and an untouched test set, then adds statistical
tests, an explainability check, a vision–language report generator and a notebook prototype app.
It does **not** claim to know why its numbers differ from the original paper: the studies differ in several ways
and the cause was not tested.

Pipeline: radiograph → ConvNeXt-Tiny (body part, abnormality probability) → Grad-CAM++ →
Qwen2.5-VL-3B (zero-shot, Findings text) → optional NLLB-200 translation.

## Key results

Test set = official MURA validation set (3,197 images, never used for tuning). One seed per model.
Thresholds come from Youden's J on a patient-level validation split. Brackets are 95% study-level bootstrap intervals.

| Model | AUROC | Kappa | Accuracy | Sensitivity | Specificity |
|---|---|---|---|---|---|
| EfficientNet-B0 | 0.870 [0.850, 0.889] | 0.622 | 0.812 | 0.778 | 0.843 |
| ConvNeXt-Tiny | 0.878 [0.860, 0.895] | 0.639 | 0.821 | 0.752 | 0.884 |
| Swin-Tiny | 0.879 [0.861, 0.897] | 0.625 | 0.813 | 0.787 | 0.837 |
| DenseNet-121 | 0.865 [0.845, 0.884] | 0.592 | 0.798 | 0.727 | 0.863 |
| ConvSwin-MT (fusion) | 0.886 [0.869, 0.903] | 0.624 | 0.813 | 0.752 | 0.869 |
| Four-model mean | 0.891 [0.872, 0.909] | 0.647 | 0.824 | 0.808 | 0.839 |

Full tables with all intervals: [`results/`](results/).

* **Fusion did not beat averaging.** ConvSwin-MT vs the mean of ConvNeXt-Tiny and Swin-Tiny: ΔAUROC −0.003 (95% CI −0.010 to +0.005).
* **Grad-CAM++ deletion test** (298 abnormal test images, equal-area masks): masking the top-20% region lowered the abnormal probability by 0.427;
  the same mask moved elsewhere by 0.073; the least-activated 20% by 0.108. Several heatmaps sit next to lead or side markers, so
  marker reliance cannot be excluded (not tested).
* **VLM grounding (150 test images, 75 abnormal / 75 normal):** prompting Qwen2.5-VL-3B with the classifier output made the body part match
  the classifier in 150/150 cases, but the abnormal/normal accuracy (0.707) was lower than the classifier alone (0.847; exact McNemar p = 0.0002).
  It overrode 23 of 66 abnormal calls to NORMAL.
* **Translation (NLLB-200, round trip on 150 findings):** chrF++ 76.8 (Hindi), 71.2 (Telugu), 60.0 (Malayalam), 58.8 (Tamil).
  This is a consistency check, not a quality measure.

![Grad-CAM++ examples](figures/gradcampp_examples.png)

## Repository layout

```
notebooks/   Kaggle notebooks, run in order (see below)
results/     result tables copied from the notebook outputs
figures/     Grad-CAM++ example figure
docs/        put the paper (PDF) here
```

## Reproducing (Kaggle, GPU T4)

The notebooks were run on Kaggle (Python 3.13 images, November 2026). Each one writes its outputs to `/kaggle/working`;
publish them as a private Kaggle dataset so the next notebook can attach them.

| # | Notebook | Does | Attach | Produces | Time (T4) |
|---|---|---|---|---|---|
| 01 | `01_data` | finds MURA images, patient-level split, caches 256×256 into one `.npy` | MURA | `imgs256.npy`, `splits.csv` → dataset `mura256-splits` | about 20 min, no GPU needed |
| 02 | `02_train_clf` | trains EfficientNet-B0, ConvNeXt-Tiny, Swin-Tiny, DenseNet-121 | `mura256-splits` | per-model `best.pt`, `log.csv` → dataset `clf-all` | about 2 h |
| 03 | `03_test_eval` | test predictions, thresholds, bootstrap CIs, paired tests | `mura256-splits`, `clf-all` | `test_results.csv`, `test_probs_*.csv` | about 10 min |
| 04 | `04_train_fusion` | trains ConvSwin-MT | `mura256-splits` | `convswin_mt/best.pt` → dataset `clf-fusion` | about 75 min |
| 05 | `05_test_fusion` | test evaluation and paired tests against the baselines | the three above, plus the test-evaluation output | `test_results_fusion.csv`, `paired_tests_fusion.csv` | about 10 min |
| 06 | `06_gradcam` | Grad-CAM++ figure and deletion test | `mura256-splits`, `clf-all`, test-evaluation output | `xai/gradcampp_examples.png`, `deletion_test_v3.csv` | about 10 min |
| 07 | `07_report_gen` | Qwen2.5-VL-3B plain vs grounded prompt on 150 images | `mura256-splits`, `clf-all`, test-evaluation output | `vlm/reports.csv`, `vlm/vlm_metrics.csv` | about 15 min |
| 08 | `08_app` | Gradio app, NLLB-200 translation, round-trip check | `mura256-splits`, `clf-all` | HTML reports, `translation_eval.csv` | about 20 min |

Fixed settings: seed 42; patient-level split with `StratifiedGroupKFold(5, shuffle=True, random_state=42)` (first fold)
giving 29,332 train / 7,476 validation images and the official 3,197-image test set; 224×224 input; AdamW (weight decay 0.05),
one-cycle cosine schedule, batch 32, fp16, at most 12 epochs with early stopping (patience 4) on validation AUROC;
loss = BCE (abnormality) + 0.5 × cross-entropy with label smoothing 0.1 (body part).

Local setup (for the notebooks' Python parts): `pip install -r requirements.txt`. Training needs a CUDA GPU.

## Data

MURA is from the Stanford ML Group (Rajpurkar et al., 2017). Get it from the Stanford AIMI shared datasets page and accept its
research-use terms. **Do not commit MURA images or derived image arrays to this repository** (`.gitignore` excludes them).

## Limitations

One seed per model; 224 px inputs and a 12-epoch cap; exploratory paired tests without multiple-comparison correction;
a 150-image VLM test checked against dataset labels only (MURA has no radiologist reports); one VLM and one prompt per condition;
translation checked only by round trip; the app was run only inside a notebook; no external validation.

## Citation

If you use this work, please cite the paper and the dataset:

```
@misc{sumathi2026leakfree,
  title  = {Leak-Free Multi-Task Radiograph Analysis on MURA: ConvNeXt-Swin Fusion, Grad-CAM++ and Classifier-Grounded Report Generation},
  author = {Sumathi S and Prithiv Narayanan A},
  year   = {2026},
  note   = {Research prototype}
}
@article{rajpurkar2017mura,
  title   = {MURA: Large Dataset for Abnormality Detection in Musculoskeletal Radiographs},
  author  = {Rajpurkar, Pranav and others},
  journal = {arXiv:1712.06957},
  year    = {2017}
}
```

The original system re-examined here: R. S. Renjith, S. Sumathi, R. Packiaraj and S. V. George, *Multilingual VLM-based radiographic analysis
system for automated abnormality detection and clinical report generation*, ICCCES 2026, doi:10.1109/ICCCES62661.2026.11436467.

## Authors

* Sumathi S, Dept. of Information Technology, St. Joseph's College of Engineering, Chennai, India
* Prithiv Narayanan A, Dept. of Computer Science and Engineering, St. Joseph's Institute of Technology, Chennai, India

## License

Add a license of your choice before publishing (for example MIT for the code). It does not cover MURA, whose terms come from Stanford.
