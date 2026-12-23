---
title: "Clinical Gait Analysis & Medical AI"
excerpt: "Video-based analysis of gait and posture, with clinically informed and phase-aware models for non-invasive assessment of adult spinal deformity."
collection: research
order: 1
key_papers:
  - "ClinicalGated (*Meta-Radiology*, 2026)"
  - "Clinical knowledge-guided attention (*Journal of Medical Imaging*, 2026)"
  - "PhaseMix (*IEEE Access*, 2024)"
redirect_from:
  - /research/medicial/
---

## Research Overview

My clinical motion-analysis work investigates how ordinary gait videos can provide quantitative and interpretable evidence of movement-related disorders. An important application is the **assessment of adult spinal deformity (ASD)**, where a person's gait can reveal functional characteristics that are not fully captured by static imaging.

I study **spatiotemporal learning**, **phase-aware motion representations**, and **clinical knowledge-guided attention**. These methods connect visual cues with domain knowledge—for example, emphasizing joints or body regions identified as diagnostically meaningful by clinicians—while evaluating performance on patient gait recordings.

### Selected Contributions

- **Two-stage video-based CNNs (2023):** Spatiotemporal gait video classification for adult spinal deformity. [*Frontiers in Neuroscience*](https://doi.org/10.3389/fnins.2023.1278584)
- **PhaseMix (2024):** Periodic motion fusion to improve gait-video classification. [*IEEE Access*](https://ieeexplore.ieee.org/document/10714330)
- **Dual-view gait classification (2025):** Fusion of gait videos from two viewpoints to distinguish adult spinal deformity. [*EMBC 2025*](https://ieeexplore.ieee.org/document/11254342) · [Code](https://github.com/TsuguTsukumo/2stream_3D_CNN_Walk_Pytorch)
- **FilterNet (2026):** Selection of phase-relevant frames for periodic motion analysis. [*ICEIC 2026*](https://doi.org/10.1109/ICEIC69189.2026.11386438) · [Code](https://github.com/ChenKaiXuSan/FilterNet_ASD_PyTorch)
- **Clinical knowledge-guided attention (2026):** An anatomy-informed attention framework evaluated on monocular gait videos. [*SPIE Medical Imaging*](https://doi.org/10.1117/12.3083822) · [*Journal of Medical Imaging*](https://doi.org/10.1117/1.JMI.13.5.054002) · [Code](https://github.com/ChenKaiXuSan/KnowledgeGuided-ASD_PyTorch)
- **ClinicalGated (2026):** Gated fusion of clinician-defined body regions with gait video. [*Meta-Radiology*](https://doi.org/10.1016/j.metrad.2026.100249) · [Code](https://github.com/ChenKaiXuSan/ClinicalGated_ASD_PyTorch)

These methods are intended as **research tools for quantitative assessment and potential screening support**, not replacements for clinical diagnosis.

### Image-Guided Surgical Navigation

I also collaborate on **electrosurgical navigation**. A convolutional neural network identifies the thermal-video frames in which the instrument is in contact with tissue, so that the incision trajectory can be traced more accurately.

- **Incision trajectory tracing (2026):** CNN-based detection of instrument–tissue contact frames. [*Computer Methods and Programs in Biomedicine*](https://doi.org/10.1016/j.cmpb.2026.109612)
