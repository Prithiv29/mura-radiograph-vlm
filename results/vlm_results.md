# Report generation (Qwen2.5-VL-3B-Instruct, zero-shot, 150 test images: 75 abnormal, 75 normal)

| Condition | Body part correct | Abnormal/normal correct | Sensitivity | Abnormal calls on normal studies |
|---|---|---|---|---|
| Plain prompt | 82/150 = 0.547 [0.467, 0.624] | 93/150 = 0.620 [0.540, 0.694] | 0.613 | 28/75 = 0.373 [0.273, 0.486] |
| Grounded prompt | 143/150 = 0.953 [0.907, 0.977] | 106/150 = 0.707 [0.629, 0.774] | 0.547 | 10/75 = 0.133 [0.074, 0.228] |
| ConvNeXt-Tiny classifier alone | 0.953 | 0.847 | 0.787 | 0.093 |

Brackets: Wilson 95% intervals.

* Grounded body part equalled the classifier's in 150/150 cases.
* Grounded impression agreed with the classifier's call in 119/150; 23 of the classifier's 66 abnormal calls became NORMAL, 8 of its 84 normal calls became ABNORMAL.
* Grounded vs classifier alone (exact McNemar): 5 correct only for the VLM, 26 only for the classifier, p = 0.0002.
* Plain vs grounded: 22 against 35, p = 0.111.

MURA has no radiologist reports, so reports are checked against dataset labels only. These tests were exploratory.
