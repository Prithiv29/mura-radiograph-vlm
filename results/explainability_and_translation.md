# Grad-CAM++ deletion test (ConvNeXt-Tiny, 298 usable abnormal test images; 2 of 300 maps were empty and skipped)

All masks cover exactly 20% of the image.

| Mask | Mean drop in abnormal probability |
|---|---|
| Top-20% Grad-CAM++ region | 0.427 |
| Same shape moved to a random location | 0.073 |
| Least-activated 20% | 0.108 |
| 20% random scattered pixels | 0.527 (not comparable: scattered gray patches act as strong noise) |

Top − shifted: +0.353 (95% CI 0.303 to 0.402). Top − least-activated: +0.319 (0.266 to 0.370).
Intervals resample images, not studies, so they are approximate. ConvNeXt-Tiny's last stage is a 7×7 grid.
Several hotspots lie next to lead or side markers; marker reliance was not tested.

# Translation round-trip check (NLLB-200 600M, English → language → English, 150 grounded findings)

| Language | chrF++ | Body part kept | Key terms kept |
|---|---|---|---|
| Hindi | 76.8 | 95/119 | 72/150 |
| Telugu | 71.2 | 68/119 | 62/150 |
| Malayalam | 60.0 | 65/119 | 37/150 |
| Tamil | 58.8 | 62/119 | 43/150 |

Key terms kept counts reports with none of the listed terms as kept, so it overstates retention.
The check is lexical and cannot detect a flipped negation. It measures consistency, not translation quality.
No bilingual clinician reviewed any output.
