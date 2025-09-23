---
title: "TrajFusionNet+: Transformer-Based Prediction of Pedestrian Crossing Intention via Trajectory Representations and Scene Graphs Fusion"
collection: publications
category: manuscripts
permalink: /publication/2015-10-01-paper-title-number-3
#excerpt: 'This paper is about the number 3. The number 4 is left for future work.'
date: 2025-08-29
venue: 'Submitted to: IEEE Transactions on Intelligent Transportation Systems'
#slidesurl: 'http://academicpages.github.io/files/slides3.pdf'
paperurl: '../files/TrajFusionNetPlus.pdf'
#citation: 'Your Name, You. (2015). &quot;Paper Title Number 3.&quot; <i>Journal 1</i>. 1(3).'
---
Link to preprint: TBD

The pedestrian crossing intention task involves predicting whether pedestrians are likely to cross the road from the point of view of an autonomous vehicle. We introduce TrajFusionNet+, a novel transformer-based model for pedestrian crossing intention prediction. TrajFusionNet+ combines sequential and visual representations of pedestrian trajectory with a graph-based representation of the scene context in order to predict pedestrian crossing intention. The proposed architecture builds upon our previous model, TrajFusionNet, and comprises three branches: a Sequence Attention Module (SAM), which processes a sequential representation of past and predicted pedestrian trajectories; a Visual Attention Module (VAM), which utilizes a visual representation of the pedestrian trajectories by overlaying observed and predicted bounding boxes onto scene images; and a Graph Attention Module (GAM), which extracts pedestrian-centric graphs from segmented scene images and captures non-Euclidean spatial relationships between traffic elements. TrajFusionNet+ achieves improved state-of-the-art performance on the two most widely used pedestrian crossing intention datasets, PIE and JAAD. Furthermore, we introduce a new evaluation protocol in which models are trained jointly on the PIE and JAAD datasets but evaluated separately on each. Under this setting, TrajFusionNet+ demonstrates superior generalization compared to existing approaches.