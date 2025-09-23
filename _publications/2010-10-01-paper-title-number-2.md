---
title: "TrajFusionNet: Pedestrian Crossing Intention Prediction via Fusion of Sequential and Visual Trajectory Representations"
collection: publications
category: manuscripts
permalink: /publication/2010-10-01-paper-title-number-2
#excerpt: 'This paper is about the number 2. The number 3 is left for future work.'
date: 2025-08-27
venue: 'Submitted to: IEEE Transactions on Intelligent Vehicles'
#slidesurl: 'http://academicpages.github.io/files/slides2.pdf'
#paperurl: 'https://arxiv.org/abs/2508.19866'
citation: 'F. G. Landry and M. A. Akhloufi, “Trajfusionnet: Pedestrian crossing intention prediction via fusion of sequential and visual trajectory representations,” arXiv preprint arXiv:2508.19866, 2025.'
---
Link to preprint: [https://arxiv.org/abs/2508.19866](https://arxiv.org/abs/2508.19866)

With the introduction of vehicles with autonomous capabilities on public roads, predicting pedestrian crossing intention has emerged as an active area of research. The task of predicting pedestrian crossing intention involves determining whether pedestrians in the scene are likely to cross the road or not. In this work, we propose TrajFusionNet, a novel transformer-based model that combines future pedestrian trajectory and vehicle speed predictions as priors for predicting crossing intention. TrajFusionNet comprises two branches: a Sequence Attention Module (SAM) and a Visual Attention Module (VAM). The SAM branch learns from a sequential representation of the observed and predicted pedestrian trajectory and vehicle speed. Complementarily, the VAM branch enables learning from a visual representation of the predicted pedestrian trajectory by overlaying predicted pedestrian bounding boxes onto scene images. By utilizing a small number of lightweight modalities, TrajFusionNet achieves the lowest total inference time (including model runtime and data preprocessing) among current state-of-the-art approaches. In terms of performance, it achieves state-of-the-art results across the three most commonly used datasets for pedestrian crossing intention prediction. The code for TrajFusionNet is available at: [https://github.com/fglandry/TrajFusionNet](https://github.com/fglandry/TrajFusionNet).
