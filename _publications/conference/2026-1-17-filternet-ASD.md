---
title: "FilterNet: A Filtered Gait Motion Fusion Network for Classifying Adult Spinal Deformity"
collection: publications
category: conferences
permalink: /publication/filternet-ASD-2026/
date: 2026-1-17
venue: 2026 International Conference on Electronics, Information, and Communication (ICEIC)
paperurl: https://ieeexplore.ieee.org/document/11386438
bibtexurl: "/blog/files/filternet-ASD-2026.bib"
excerpt: "A frame-selection network that keeps phase-relevant gait frames for classifying adult spinal deformity from video."
citation: "Chen K, Asada T, Miura K, Kadone H, Sakashita K, Sunami T, Yamazaki M, Kitahara I, Kuroda Y. FilterNet: A Filtered Gait Motion Fusion Network for Classifying Adult Spinal Deformity. 2026 International Conference on Electronics, Information, and Communication (ICEIC), Macau, China, pp. 1–6 (2026). doi:10.1109/ICEIC69189.2026.11386438."
---

Analyzing periodic human motion from videos is
vital for applications such as action recognition and healthcare.
In gait analysis, models must capture subtle phase-specific motion patterns. However, processing entire sequences often introduces
noise and reduces accuracy. We propose FilterNet, a frame-selection framework that identifies phase-relevant frames to improve temporal modeling and enhance discriminative representation. On a clinical gait video dataset, FilterNet achieves 74.5% accuracy, 75.2% precision, and 74.3% F1-score, outperforming
baseline methods. Though demonstrated in a medical context, the framework is broadly applicable to other periodic motion analysis tasks. 
Code is available at: [FilterNet_ASD_PyTorch](https://github.com/ChenKaiXuSan/FilterNet_ASD_PyTorch).