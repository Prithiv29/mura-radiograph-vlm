# Paired AUROC comparisons (same test images, 2,000 study-level bootstrap resamples)

| Comparison | Difference [95% CI] | Reading |
|---|---|---|
| Four-model mean − Swin-Tiny | +0.012 [+0.006, +0.018] | Significant |
| Four-model mean − ConvNeXt-Tiny | +0.013 [+0.006, +0.020] | Significant |
| ConvNeXt-Tiny − DenseNet-121 | +0.013 [+0.002, +0.025] | Significant, lower bound near zero |
| Swin-Tiny − EfficientNet-B0 | +0.009 [−0.000, +0.019] | Not significant |
| ConvSwin-MT − DenseNet-121 | +0.021 [+0.011, +0.031] | Significant |
| ConvSwin-MT − EfficientNet-B0 | +0.016 [+0.006, +0.027] | Significant |
| ConvSwin-MT − ConvNeXt-Tiny | +0.008 [−0.001, +0.016] | Not significant |
| ConvSwin-MT − Swin-Tiny | +0.007 [−0.002, +0.016] | Not significant |
| ConvSwin-MT − four-model mean | −0.005 [−0.013, +0.003] | Not significant |
| ConvSwin-MT − mean of ConvNeXt-Tiny and Swin-Tiny | −0.003 [−0.010, +0.005] | Not significant |

The two averaging comparisons were added after the fusion result was seen. No multiple-comparison correction was applied. Single seed.
Backbone parameters (M): EfficientNet-B0 4.0, ConvNeXt-Tiny 27.8, Swin-Tiny 27.5, DenseNet-121 7.0; ConvSwin-MT 56.9 in total.
