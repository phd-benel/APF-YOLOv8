# APF-YOLOv8: Adaptive Path Fusion for UAV-Based Insulator Detection

**APF-YOLOv8** is an enhanced YOLOv8-based object detection model designed for **UAV-based power line inspection**. It addresses two major challenges in insulator detection: **multi-scale object detection** and **intra-class visual variations** caused by differences in insulator materials, appearance, scale, viewing angles, and environmental conditions.


\<p align="center">   \<a href="[https://doi.org/10.12688/f1000research.160650.2](https://doi.org/10.12688/f1000research.160650.2)">     \<img src="[https://img.shields.io/badge/Paper-F1000Research%202025-blue](https://img.shields.io/badge/Paper-F1000Research%202025-blue)" alt="F1000Research Paper">   \</a>   \<img src="[https://img.shields.io/badge/Framework-YOLOv8-orange](https://img.shields.io/badge/Framework-YOLOv8-orange)" alt="YOLOv8">   \<img src="[https://img.shields.io/badge/Task-Object%20Detection-green](https://img.shields.io/badge/Task-Object%20Detection-green)" alt="Object Detection">   \<img src="[https://img.shields.io/badge/Method-Adaptive%20Path%20Fusion-purple](https://img.shields.io/badge/Method-Adaptive%20Path%20Fusion-purple)" alt="Adaptive Path Fusion">   \<img src="[https://img.shields.io/badge/Module-AFAM-blueviolet](https://img.shields.io/badge/Module-AFAM-blueviolet)" alt="AFAM">   \<a href="[https://github.com/phd-benel/MPID](https://github.com/phd-benel/MPID)">     \<img src="[https://img.shields.io/badge/Dataset-MPID-orange](https://img.shields.io/badge/Dataset-MPID-orange)" alt="MPID Dataset">   \</a>   \<img src="[https://img.shields.io/badge/Application-UAV%20Inspection-lightgrey](https://img.shields.io/badge/Application-UAV%20Inspection-lightgrey)" alt="UAV Inspection">   \<img src="[https://img.shields.io/badge/License-CC%20BY%204.0-red](https://img.shields.io/badge/License-CC%20BY%204.0-red)" alt="License"> \</p>

---


---

## Research Overview

UAV-based inspection offers a safer and more efficient approach to monitoring electrical transmission infrastructure. However, detecting insulators in aerial imagery remains challenging.

Insulators can appear at different scales depending on UAV altitude, camera perspective, and acquisition conditions. Furthermore, glass, porcelain, and composite insulators exhibit significant visual differences, increasing intra-class appearance variability.

To address these challenges, we introduce **APF-YOLOv8**, an improved YOLOv8 architecture incorporating two main components:

- **Adaptive Path Fusion (APF):** An enhanced neck architecture designed to improve multi-scale feature fusion and information flow across different feature levels.
- **Adaptive Feature Alignment Module (AFAM):** A feature alignment mechanism combining local and global pathways with attention mechanisms to balance fine-grained spatial details and high-level semantic information.

The proposed architecture aims to improve insulator detection across varying object sizes and visual appearances while preserving practical inference performance.

## Key Contributions

- **Improved YOLOv8 architecture:** Integration of Adaptive Path Fusion and Adaptive Feature Alignment for UAV-based insulator detection.
- **Multi-scale feature representation:** Better handling of insulators appearing at different sizes and resolutions.
- **Intra-class variation handling:** Improved representation of visually diverse insulators, including glass, porcelain, and composite types.
- **Merged Public Insulator Dataset (MPID):** Introduction of a consolidated public dataset for insulator detection.
- **Experimental evaluation:** Comparison with YOLO-based configurations using different neck architectures.

## Experimental Results

Experiments conducted on the MPID dataset demonstrate improvements over the evaluated YOLO-based models with alternative neck configurations.

| Evaluation metric | Improvement |
|---|---:|
| mAP@0.5:0.9 | +2.71% |
| Recall | +1.24% |

The model maintains real-time inference performance in server-grade computing environments. The proposed architecture introduces additional computational requirements compared with the baseline, which should be considered when targeting resource-constrained edge devices.

For the complete experimental analysis, methodology, and quantitative results, please refer to the published paper.

**Publication:** [Read the full research article](https://doi.org/10.12688/f1000research.160650.2)

## Model Architecture

The APF-YOLOv8 architecture integrates Adaptive Path Fusion (APF) and Adaptive Feature Alignment Module (AFAM) into the YOLOv8 detection framework.

### Architecture overview

<img width="100%" alt="APF-YOLOv8 model architecture" src="https://github.com/user-attachments/assets/9a709cea-ec00-432d-8bf8-3a57e3832784" />

### Adaptive feature alignment

<img width="100%" alt="Adaptive Feature Alignment Module (AFAM)" src="https://github.com/user-attachments/assets/407ceabf-3066-45b6-a170-b49a004059f0" />

## Dataset: Merged Public Insulator Dataset (MPID)

The experiments use the **Merged Public Insulator Dataset (MPID)**, a consolidated dataset designed for UAV-based insulator detection.

MPID combines publicly available insulator imagery and provides annotations for a unified detection task. It includes diverse visual conditions, such as:

- Different insulator materials: glass, porcelain, and composite.
- Variations in object scale and camera perspective.
- Partial occlusions and challenging visual backgrounds.
- Different acquisition conditions.

The dataset is available in a separate repository:

**[MPID – Merged Public Insulator Dataset](https://github.com/phd-benel/MPID)**

Researchers can access the dataset, its documentation, and download information from the dedicated repository.

## Experimental Reproducibility

The training configurations, hyperparameters, and experimental execution details are available through the **ClearML MLOps platform**.

The following links provide access to the individual experiment execution records:

1. [ClearML Experiment 01](https://app.clear.ml/projects/0625a3d38e554e7a84e20e37b3240f4b/experiments/837c6f87f72f4dc9b69dead7d65d9238/output/execution)
2. [ClearML Experiment 02](https://app.clear.ml/projects/0625a3d38e554e7a84e20e37b3240f4b/experiments/cf9ee7bbc0554f94966f9ab9bb6216a2/output/execution)
3. [ClearML Experiment 03](https://app.clear.ml/projects/0625a3d38e554e7a84e20e37b3240f4b/experiments/0f4d1d59ef7249aa865651d1fc3fad0c/output/execution)
4. [ClearML Experiment 04](https://app.clear.ml/projects/0625a3d38e554e7a84e20e37b3240f4b/experiments/5ca45b30180b4266a56307cf91a95d70/output/execution)
5. [ClearML Experiment 05](https://app.clear.ml/projects/0625a3d38e554e7a84e20e37b3240f4b/experiments/5035deb1de8b465aa90b1c0ff136a715/output/execution)
6. [ClearML Experiment 06](https://app.clear.ml/projects/0625a3d38e554e7a84e20e37b3240f4b/experiments/3bd82eda556d4266a28785f5f74b7aca/output/execution)
7. [ClearML Experiment 07](https://app.clear.ml/projects/0625a3d38e554e7a84e20e37b3240f4b/experiments/cbc5c11fdf73488081bec6bc62fbe5e2/output/execution)
8. [ClearML Experiment 08](https://app.clear.ml/projects/0625a3d38e554e7a84e20e37b3240f4b/experiments/5d2369e1d3a4489792c83fb063d36489/output/execution)
9. [ClearML Experiment 09](https://app.clear.ml/projects/0625a3d38e554e7a84e20e37b3240f4b/experiments/f3540e5bbdd1449d88ac791636428783/output/execution)
10. [ClearML Experiment 10](https://app.clear.ml/projects/0625a3d38e554e7a84e20e37b3240f4b/experiments/16d8341d69514ac2bdff42ec59171dd7/output/execution)
11. [ClearML Experiment 11](https://app.clear.ml/projects/0625a3d38e554e7a84e20e37b3240f4b/experiments/f042e206ced248e19ce7880d01f1609b/output/execution)
12. [ClearML Experiment 12](https://app.clear.ml/projects/0625a3d38e554e7a84e20e37b3240f4b/experiments/c2be5b5efc7b4702800d803a7f213ecf/output/execution)
13. [ClearML Experiment 13](https://app.clear.ml/projects/0625a3d38e554e7a84e20e37b3240f4b/experiments/c4b910cbbd3942d2ab661fdd3cecb0ab/output/execution)

These records support the inspection of the experimental configurations and training procedures used in the study.

## Code and Software Archive

- **GitHub repository:** [https://github.com/phd-benel/APF-YOLOv8](https://github.com/phd-benel/APF-YOLOv8)
- **Archived software (Zenodo):** [https://doi.org/10.5281/zenodo.14604484](https://doi.org/10.5281/zenodo.14604484)

The Zenodo archive provides a preserved software release associated with this research.

## Qualitative Results

The following visualization illustrates the model's detection results on insulator imagery.

<img width="100%" alt="APF-YOLOv8 qualitative detection results" src="https://github.com/user-attachments/assets/f9ea3d71-567e-426b-9091-f1d8c0d602fc" />

## Citation

If you use APF-YOLOv8 or MPID in your research, please cite the original publication.

```bibtex
@article{aitelhaj2025apfyolov8,
  author    = {Aitelhaj, Rita and Benelmostafa, Badr-Eddine and Medromi, Hicham},
  title     = {{APF-YOLOV8}: Enhancing Multiscale Detection and Intra-Class Variance Handling for UAV-Based Insulator Power Line Inspections},
  journal   = {F1000Research},
  year      = {2025},
  volume    = {14},
  pages     = {141},
  doi       = {10.12688/f1000research.160650.2},
}
```

## License

This project is distributed under the **Creative Commons Attribution 4.0 International (CC BY 4.0)** license.

## Acknowledgments

We acknowledge the [Ultralytics](https://github.com/ultralytics/ultralytics) team and the YOLOv8 community for providing the foundational object detection framework and resources used in this research.

## Related Work

This research is part of our broader work on artificial intelligence and computer vision for UAV-based electrical infrastructure inspection.

- [PowerLine-MTYOLO – Multitask Cable Segmentation and Broken Strand Detection](https://github.com/phd-benel/PowerLine-MTYOLO)
- [YOLOv8-eRFD-AP – Domain Generalization for Insulator Inspection Under Adverse Weather](https://github.com/phd-benel/YOLOv8_eRFD-AP)
- [MPID – Merged Public Insulator Dataset](https://github.com/phd-benel/MPID)

## Contact

For questions, suggestions, or research collaboration, please open an issue in this repository.

---

## APF-YOLOv8：基于深度学习的无人机输电线路绝缘子智能检测

**APF-YOLOv8** 是一种基于 YOLOv8 改进的目标检测模型，专为无人机（UAV）输电线路巡检和电力绝缘子智能识别而设计，旨在提高复杂电力巡检场景下的绝缘子检测精度和多尺度特征表达能力。

在高压输电线路无人机巡检中，绝缘子检测面临着多种挑战，包括目标尺寸变化、拍摄视角差异、背景干扰，以及玻璃、陶瓷和复合材料绝缘子之间显著的类内外观差异。传统目标检测模型在处理不同尺度和外观变化较大的绝缘子时，可能出现特征提取不足和检测精度下降等问题。

为解决上述问题，本研究提出了 **APF-YOLOv8 改进网络架构**，引入两个核心模块：

- **自适应路径融合模块（Adaptive Path Fusion, APF）：** 优化不同尺度特征之间的信息传递与融合，增强模型对大尺寸和小尺寸绝缘子目标的检测能力。
- **自适应特征对齐模块（Adaptive Feature Alignment Module, AFAM）：** 结合局部特征与全局语义信息，并利用注意力机制增强特征表达，提高模型对不同类型绝缘子的识别能力。

### 主要研究贡献

- **改进 YOLOv8 目标检测架构：** 通过 APF 和 AFAM 模块增强无人机电力巡检中的绝缘子检测性能。
- **多尺度目标检测：** 提高不同拍摄距离、目标尺寸和无人机视角下的绝缘子检测能力。
- **类内差异建模：** 改善玻璃绝缘子、陶瓷绝缘子和复合材料绝缘子的特征表示与识别效果。
- **公开数据集 MPID：** 构建并发布 Merged Public Insulator Dataset，为电力绝缘子检测、目标识别和计算机视觉研究提供数据支持。
- **实验性能验证：** 在 MPID 数据集上与多种不同网络结构的 YOLO 检测模型进行对比评估。

### 实验结果

实验结果表明，与所评估的其他 YOLO 网络结构相比，APF-YOLOv8 取得了以下性能提升：

| 评价指标 | 性能提升 |
|---|---:|
| mAP@0.5:0.9 | 至少提升 2.71% |
| Recall（召回率） | 提升 1.24% |

该模型在服务器级计算环境下保持实时推理能力，为无人机输电线路绝缘子自动检测提供了一种有效的深度学习解决方案。

### MPID 公开数据集

本研究使用 **Merged Public Insulator Dataset（MPID）**，这是一个面向电力绝缘子目标检测的多来源整合数据集，包含以下类型：

- 玻璃绝缘子（Glass Insulators）
- 陶瓷绝缘子（Porcelain Insulators）
- 复合材料绝缘子（Composite Insulators）

数据集涵盖不同目标尺度、拍摄视角、遮挡情况和复杂背景，可用于训练、验证和评估基于 YOLO 的绝缘子检测模型。

**数据集地址：** https://github.com/phd-benel/MPID

### 研究论文与资源

- **DOI：** https://doi.org/10.12688/f1000research.160650.2
- **MPID 数据集：** https://github.com/phd-benel/MPID
- **软件归档：** https://doi.org/10.5281/zenodo.14604484

### 关键词

无人机巡检、无人机输电线路巡检、高压输电线路、电力绝缘子检测、绝缘子缺陷检测、YOLOv8、深度学习、计算机视觉、目标检测、多尺度目标检测、自适应特征融合、特征对齐、注意力机制、绝缘子数据集、MPID、智能电网、电力设备智能监测、人工智能电力巡检。
