---
title: "ClinicalGated: Gait Video Classification of Adult Spinal Deformity as a Potential Functional Adjunct to Spinal Imaging"
collection: publications
category: journals
permalink: /publication/clinicalgated-meta-radiology-2026/
date: 2026-10-29
venue: "Meta-Radiology"
paperurl: "https://doi.org/10.1016/j.metrad.2026.100249"
bibtexurl: "/blog/files/clinicalgated-meta-radiology-2026.bib"
excerpt: "Gait-video classification guided by clinician-defined body regions, studied as a functional complement to spinal imaging."
citation: "Chen K, Xie Z, You W, Asada T, Miura K, Kadone H, Kikuchi N, Homma Y, Yamazaki M, Kitahara I, Kuroda Y. ClinicalGated: Gait Video Classification of Adult Spinal Deformity as a Potential Functional Adjunct to Spinal Imaging. Meta-Radiology, 4(4), 100249 (2026). doi:10.1016/j.metrad.2026.100249."
---

This study classifies side-view gait videos of patients with adult spinal deformity, dropped head syndrome, and lumbar canal stenosis or hip osteoarthritis. Orthopaedic surgeons marked the body regions they attend to when judging gait, and these regions are converted into **keypoint-based attention priors**.

The priors enter a 3D convolutional network through a learned channel-wise gate and are supervised by an auxiliary head, so that the model's attention stays close to clinical reasoning. Kaixu Chen and Zihang Xie contributed equally.

**Links:** [Published article](https://doi.org/10.1016/j.metrad.2026.100249) · [Code](https://github.com/ChenKaiXuSan/ClinicalGated_ASD_PyTorch)

This is a research framework for potential screening support, not a stand-alone clinical diagnostic tool.
