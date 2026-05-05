# 🌿 Plant-Disease-Detection-CV

> Benchmarking Foundation Models (ViT, DINOv2) vs CNNs on 163K+ images for plant disease classification and segmentation — with Transfer Learning, Grad-CAM explainability, and DeepLabV3+ achieving **Dice 0.8612**.

---

## 📄 Paper

**"Plant Disease Detection and Foundation Models with Segmentation-Guided Localisation"**  
SQUALLI EL HOUSSAINI Hachem, OUALI Yassine, ZOUAK Douae  
National School of Applied Science ENSA FES, USMBA — Fez, Morocco  
*Submitted to CVPR 2026*

---

## 📌 Overview

This project proposes a **comprehensive multi-architecture benchmarking framework** for plant disease analysis, covering both **classification** and **pixel-level segmentation** tasks across five heterogeneous datasets.

Key findings:
- Near-perfect lab accuracy (~99.91%) is **misleading** — all models suffered 30–36% degradation on real-world OOD data
- Semantic segmentation (DeepLabV3+) successfully isolates pathogenic tissue from background noise
- Grad-CAM and attention maps validate model decisions, making the pipeline interpretable and trustworthy

---

## 🗂️ Datasets

| Dataset | Images | Classes | Condition |
|---|---|---|---|
| PlantVillage | ~163K | 38 | Controlled lab |
| New Plant Diseases | ~87K | 38 | Diverse benchmark |
| MasterPlant | ~67K | 281 | Large-scale transfer learning |
| PlantDoc | ~2,500 | 27 | Real-world field (OOD) |
| Leaf Disease Segmentation | ~2,900 | Binary/Multi | Pixel-level annotations |

---

## 🧠 Architectures

### Classification — 3 Strategies

**Architecture 1 — Three-Phase Transfer Learning**  
Benchmarked across ResNet-50, EfficientNet, MobileNetV3, and ViT-B/16:
- Phase 1: Classifier head only (frozen backbone)
- Phase 2: Full network fine-tuning
- Phase 3: Domain adaptation on PlantDoc (real-world)

**Architecture 2 — EfficientNetV2-B0**  
- Pretrained on ImageNet-21K, adapted to 38 classes
- Fused-MBConv + Squeeze-and-Excitation (SE) attention
- Stochastic depth 0.2, dropout 0.3, label smoothing ε=0.1
- Achieved **99.91% Top-1 accuracy** on PlantVillage (ID)

**Architecture 3 — DINOv2 ViT-B/14**  
- Self-supervised pretraining on 142M unlabelled images
- Student-teacher knowledge distillation paradigm
- Learns semantics over dataset-specific biases
- Evaluated on MasterPlant (281 classes): **86.84% accuracy**

---

### Segmentation — 3 Architectures

| Model | Encoder/Backbone | Global Dice Score |
|---|---|---|
| **DeepLabV3+** | EfficientNet-B4 | **0.8612** |
| U-Net | EfficientNet-B4 | 0.8470 |
| Mask R-CNN | ResNet-50 + FPN | 0.3668 |

- **DeepLabV3+**: Atrous Spatial Pyramid Pooling (ASPP) at dilation rates {6, 12, 18}, optimal threshold τ=0.30, IoU=0.7563
- **U-Net**: EfficientNet-B4 encoder + skip connections for high-frequency spatial preservation (~22–24M params)
- **Mask R-CNN**: Instance segmentation — lower semantic Dice but superior for counting and localizing individual lesions

---

## 🔬 Explainability

- **Grad-CAM** applied to CNN-based models to visualize decision regions
- **Attention maps** used for ViT and DINOv2 to validate lesion focus
- Identified failure modes: false positives on leaf veins (shadowing), false negatives on thin disease boundaries fused with background

---

## 📊 Classification Results

| Model | Training Data | Classes | Top-1 (ID) | Top-1 (OOD) | Inference |
|---|---|---|---|---|---|
| EfficientNetV2-B0 | PlantVillage | 38 | 99.91% | — | — |
| ResNet-50 | PlantVillage | 38 | ~100% | 69.49% | 71ms |
| MobileNetV3-Large | PlantVillage | 38 | ~100% | 59.75% | 29ms |
| ViT-B/16 | PlantVillage | 28 | — | 68.22% | 175ms |
| DINOv2 ViT-B/14 | MasterPlant | 281 | 86.84% | 50.77% | — |

---

## ⚙️ Data Processing

- Resize to **224×224**, normalized with ImageNet mean/std
- Val/Test: rescale to 256×256 → center crop to 224×224
- **Online augmentation**: random crops, flips, rotations ±45°, color jitter, Gaussian blur, random erasing
- **Offline augmentation**: heavy oversampling of minority classes (rotations ±60°, perspective distortion, autocontrast, equalization)

---

## 🚀 Deployment Trade-offs

| Scenario | Pipeline | Latency |
|---|---|---|
| Cloud API | DINOv2 + DeepLabV3+ | High accuracy |
| Edge / Drone | MobileNetV3 + U-Net | ~29ms, energy-efficient |

---

## 🔑 Key Takeaways

1. **Lab accuracy ≠ field accuracy** — all models degraded 30–36% on OOD data
2. **Segmentation before classification** reduces background interference and improves robustness
3. **DeepLabV3+** is best for bulk severity estimation (total infected area)
4. **Mask R-CNN** is best for lesion counting and spread pattern analysis
5. **Explainability is not optional** — Grad-CAM revealed background overfitting that metrics alone missed

---

## 📚 References

Key references: DINOv2 (Oquab et al., TMLR 2024), DeepLabV3+ (Chen et al., ECCV 2018), Mask R-CNN (He et al., ICCV 2017), ViT (Dosovitskiy et al., ICLR 2021), EfficientNetV2 (Tan & Le, ICML 2021).

---

## 👥 Authors

- **SQUALLI EL HOUSSAINI Hachem**
- **OUALI Yassine**
- **ZOUAK Douae**

*Software Engineering and Artificial Intelligence — ILIA, ENSA FES, USMBA, Fez, Morocco*