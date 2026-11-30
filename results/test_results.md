# Test results (3,197 official MURA validation images)

Positive class = abnormal. Thresholds from Youden's J on the validation split: EfficientNet-B0 0.364, ConvNeXt-Tiny 0.474,
Swin-Tiny 0.311, DenseNet-121 0.415, ConvSwin-MT 0.505, four-model mean 0.330.
Brackets: 95% study-level bootstrap intervals (1,000 resamples). One seed per model.

| Model | AUROC | Kappa | Accuracy | Sensitivity | Specificity | F1 | Study AUROC | Body-part acc. |
|---|---|---|---|---|---|---|---|---|
| EfficientNet-B0 | 0.870 [0.850, 0.889] | 0.622 [0.584, 0.658] | 0.812 [0.793, 0.830] | 0.778 [0.746, 0.809] | 0.843 [0.820, 0.864] | 0.798 [0.774, 0.821] | 0.841 | 0.967 |
| ConvNeXt-Tiny | 0.878 [0.860, 0.895] | 0.639 [0.600, 0.677] | 0.821 [0.802, 0.839] | 0.752 [0.719, 0.783] | 0.884 [0.864, 0.903] | 0.801 [0.775, 0.823] | 0.856 | 0.969 |
| Swin-Tiny | 0.879 [0.861, 0.897] | 0.625 [0.586, 0.661] | 0.813 [0.794, 0.831] | 0.787 [0.753, 0.816] | 0.837 [0.813, 0.860] | 0.801 [0.777, 0.824] | 0.852 | 0.969 |
| DenseNet-121 | 0.865 [0.845, 0.884] | 0.592 [0.548, 0.632] | 0.798 [0.776, 0.818] | 0.727 [0.692, 0.760] | 0.863 [0.841, 0.885] | 0.775 [0.746, 0.801] | 0.831 | 0.966 |
| ConvSwin-MT (fusion) | 0.886 [0.869, 0.903] | 0.624 [0.584, 0.661] | 0.813 [0.794, 0.832] | 0.752 [0.720, 0.782] | 0.869 [0.848, 0.890] | 0.794 [0.768, 0.816] | 0.856 | 0.968 |
| Four-model mean | 0.891 [0.872, 0.909] | 0.647 [0.607, 0.685] | 0.824 [0.805, 0.843] | 0.808 [0.777, 0.838] | 0.839 [0.815, 0.862] | 0.814 [0.789, 0.836] | 0.857 | n/a |

Study AUROC averages image probabilities within a study; no interval was computed.
Validation AUROC at the selected epoch: EfficientNet-B0 0.870, ConvNeXt-Tiny 0.867, Swin-Tiny 0.870, DenseNet-121 0.862, ConvSwin-MT 0.875.
These tables were copied from the notebook outputs; the CSV files in the notebooks' outputs are the source of truth.
