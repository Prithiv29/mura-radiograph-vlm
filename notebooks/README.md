# Notebooks

Download each notebook from Kaggle (File → Download notebook, `.ipynb`) and save it here with the name below.
The notebooks are the source of truth for the results, so use the versions you actually ran.

| File | What it does |
|---|---|
| `01_data.ipynb` | MURA paths, patient-level split, 256×256 cache |
| `02_train_clf.ipynb` | four baseline classifiers |
| `03_test_eval.ipynb` | test evaluation, bootstrap CIs, paired tests |
| `04_train_fusion.ipynb` | ConvSwin-MT training |
| `05_test_fusion.ipynb` | fusion test evaluation and paired tests |
| `06_gradcam.ipynb` | Grad-CAM++ figure and deletion test |
| `07_report_gen.ipynb` | Qwen2.5-VL plain vs grounded prompts |
| `08_app.ipynb` | Gradio app, translation, round-trip check |

Before committing, clear outputs that contain private paths or tokens, and check no notebook contains a Hugging Face or Kaggle token.
