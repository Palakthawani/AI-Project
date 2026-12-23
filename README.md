# Stylometric Emotion Classification of Poetic Texts

Author: **Palak Thawani** (`palakthawani.130212@marwadiuniversity.ac.in`)

## Overview
Multimodal deep learning pipeline fusing 12 poetic stylometric/phonetic features with head-and-tail tokenized `DeBERTa-v3-base`, `RoBERTa-base`, and a calibrated sparse hybrid `Linear SVM` under Russell's Circumplex Model of Affect.

## Results (N = 1,981 Test Poems)
- **Calibrated Hybrid Deep Ensemble:** **78.39% Accuracy** | **0.7691 Macro-F1** | **0.7796 Weighted-F1**
- **Stylometric-DeBERTa-v3 (Proposed):** 78.24% Accuracy | 0.7695 Macro-F1
- **Calibrated Linear SVM (Hybrid):** 67.19% Accuracy | 0.6296 Macro-F1
- **Logistic Regression (Hybrid):** 65.22% Accuracy | 0.6436 Macro-F1
- **Random Forest (Hybrid):** 64.71% Accuracy | 0.5729 Macro-F1
- **Fine-Tuned RoBERTa-Base:** 59.01% Accuracy | 0.3711 Macro-F1
