
# UniSMART

**UniSMART: A Universal Shared Metadata-Free Adaptation Framework for Real-Time Heterogeneous Collaborative Perception in Urban Environments**

*[WACV 2027](https://wacv.thecvf.com/Conferences/2027/index.html) | [UrbanState Workshop](https://urbanstate-wacv.github.io/)*

**Authors:** Armin Maleki and Hayder Radha  
**Affiliation:** Michigan State University

---

## 📄 Paper

Our paper, **UniSMART: A Universal Shared Metadata-Free Adaptation Framework for Real-Time Heterogeneous Collaborative Perception in Urban Environments**, has been accepted to the UrbanState Workshop at WACV 2027.

The paper will be available on arXiv soon.

---

## 🔍 Overview

Heterogeneous Collaborative Perception (CP) enables autonomous vehicles and infrastructure systems with diverse sensors, perception architectures, and training domains to collaborate. However, feature-domain gaps degrade collaborative fusion, while existing approaches often rely on model retraining, modality-specific interpreters, or runtime interpreter assignment.

We introduce **UniSMART**, a universal shared metadata-free adaptation framework that replaces modality-specific interpreter assignment with **UniDRIFT**, a single feature-conditioned universal interpreter. UniSMART distills knowledge from frozen modality-specific teachers and employs a nonlinear prompt mixer to generate universal low-rank prompts. An adaptive residual gate controls heterogeneous BEV feature alignment within the ego-centric unified space.

Extensive experiments on OPV2V-H and V2XSet demonstrate improved detection performance, real-time inference, scalability, and generalization to unseen modalities and training domains, without proprietary metadata or runtime interpreter assignment.

---

## ✨ Key Features

- **Universal Shared Adaptation:** A single feature-conditioned UniDRIFT interpreter for heterogeneous BEV features.
- **Metadata-Free Deployment:** No proprietary sensor/model metadata, explicit modality identification, or runtime interpreter assignment.
- **Nonlinear Prompt Generation:** Low-rank PARAFAC factor mixing and signature-conditioned transformer refinement.
- **Scalability:** Only 1.33M trainable parameters, with a constant trainable student size as supported modalities expand.
- **Accuracy and Generalization:** Up to 2.4/2.7 percentage-point improvements in AP50/AP70 over HeteroPROMPT, with generalization to unseen modalities and training domains.

---

## 🏗️ Framework Architecture

### Stage-1 and Stage-2: Homogeneous Base and Modality-Specific Teachers

<p align="center">
  <img width="1000" alt="UniSMART Stage-1 and Stage-2" src="figures/Figure1.png" />
</p>

<p align="center">
  <em>Overview of homogeneous base training and modality-specific teacher construction using low-rank PARAFAC prompt-conditioned DRIFT modules.</em>
</p>

### Stage-3: Universal Student Distillation

<p align="center">
  <img width="1000" alt="UniSMART Stage-3 Universal Student" src="figures/Figure2.png" />
</p>

<p align="center">
  <em>Feature-conditioned universal student with multi-level teacher-student distillation, nonlinear prompt mixing, shared UniDRIFT, and adaptive residual gating.</em>
</p>

---

## 📊 Experimental Highlights

- Extensive evaluation on OPV2V-H and V2XSet.
- Up to +2.0/+2.4% in AP50/AP70 over HEAL.
- Up to +2.4/+2.7% in AP50/AP70 over HeteroPROMPT.
- 92.6% fewer trainable parameters than HEAL.
- Ego-side model-forward latency of 23.2–39.2 ms with one to three neighboring agents in the three-modality training setting.
- Generalization to unseen voxelization configurations and cross-dataset feature shifts.

---

## 🚧 Repository Status

This repository is currently under construction.  
The official implementation will be released soon.

---

## 📦 Coming Soon

- Training and inference code
- Pretrained models
- Universal UniDRIFT interpreter
- Feature-conditioned nonlinear prompt mixer
- Metadata-free real-time deployment
- Evaluation scripts

---

## ⭐ Stay Updated

If you're interested in this work, please consider starring the repository to receive updates when the code is released.

---

## 📬 Contact

For questions, feel free to open an issue or contact:

- Armin Maleki: malekiar@msu.edu
- Hayder Radha: radha@msu.edu
