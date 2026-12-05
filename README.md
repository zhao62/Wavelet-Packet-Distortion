# Highly Imbalanced Fault Diagnosis of Mechanical Systems Based on Wavelet Packet Distortion and Convolutional Neural Networks

*Minghang Zhao\*, Xuyun Fu, Yongjian Zhang, Linghui Meng, Baoping Tang*  
*Harbin Institute of Technology, China Electronic Product Reliability and Environmental Testing Institute, and Chongqing University*

[![DOI](https://img.shields.io/badge/DOI-10.1016%2Fj.aei.2022.101535-blue)](https://doi.org/10.1016/j.aei.2022.101535)
[![Free PDF](https://img.shields.io/badge/PDF-Author's_Manuscript-brightgreen)](https://zhao62.github.io/Wavelet-Packet-Distortion/Wavelet-Packet-Distortion-Imbalanced-Fault-Diagnosis-Zhao-2022.pdf)
[![Project Page](https://img.shields.io/badge/Website-Project_Page-informational)](https://zhao62.github.io/Wavelet-Packet-Distortion/)
[![Journal](https://img.shields.io/badge/Adv._Eng._Inform._(Elsevier)-2022-orange)](https://doi.org/10.1016/j.aei.2022.101535)

---

### 📄 Free Full-Text Access (Open-Access Author's Manuscript)

* **Download Free PDF:** **[Wavelet-Packet-Distortion-Imbalanced-Fault-Diagnosis-Zhao-2022.pdf](https://zhao62.github.io/Wavelet-Packet-Distortion/Wavelet-Packet-Distortion-Imbalanced-Fault-Diagnosis-Zhao-2022.pdf)**
* **Publisher Version (Version of Record):** [ScienceDirect (Elsevier)](https://doi.org/10.1016/j.aei.2022.101535)

> *Copyright & License Notice: This is the author's accepted manuscript of an article published in Advanced Engineering Informatics, Vol. 51, 101535 (2022), available online at https://doi.org/10.1016/j.aei.2022.101535. Made available under a [CC BY-NC-ND 4.0](https://creativecommons.org/licenses/by-nc-nd/4.0/) license for non-commercial use.*

---

## 🔍 Research Problem: Extreme Class Imbalance in Vibration Diagnostics

In **Prognostics and Health Management (PHM)** of critical mechanical systems such as civil aviation hydraulic pumps, healthy operational records are plentiful whereas labeled fault samples are extremely scarce (often only a handful of samples per fault mode). Under such severe **class imbalance**, standard deep learning models tend to overfit the scarce faulty samples and misclassify defects as healthy.

Existing rebalancing strategies—such as naive random oversampling or undersampling—either introduce little sample diversity or discard valuable healthy operating information. To bridge this gap, this work introduces **Wavelet Packet Distortion (WPD)** combined with a **Convolutional Neural Network (CNN)** for vibration-based imbalanced fault diagnosis.

---

## ⚙️ Methodology Overview

<p align="center">
  <img src="fig1.png" alt="Fig. 1. Procedures of wavelet packet distortion" width="85%">
</p>
<p align="center">
  <em>Fig. 1. Procedures of Wavelet Packet Distortion (WPD): decomposing signals, nonlinearly distorting a randomly selected packet node, and reconstructing augmented vibration samples.</em>
</p>

1. **Wavelet Packet Distortion (Frequency-Preserving Augmentation):** Raw vibration signals are decomposed into multi-band wavelet packet coefficients. A randomly chosen packet node undergoes nonlinear power distortion (`w̃ = sign(w) · |w|^d`, with random coefficient `d` around `1.0`) before inverse reconstruction, preserving fault-characteristic frequency components while introducing controlled waveform diversity and maintaining original standard deviations.
2. **Epoch-Wise Dynamic Rebalancing:** Rather than generating a static augmented dataset once before training, WPD dynamically synthesizes a fresh class-balanced training set at every epoch to continuously regularize the classifier against overfitting.

<p align="center">
  <img src="fig4.png" alt="Fig. 4. Overall procedure of the imbalanced fault diagnosis approach" width="48%">
</p>
<p align="center">
  <em>Fig. 4. Overall epoch-wise dynamic augmentation and CNN training workflow.</em>
</p>

3. **Compact 1D ConvNet Feature Learning:** Balanced time-domain signals are fed into a lightweight 1D convolutional neural network (`ConvL → BN → ReLU → GAP → Softmax`) to automatically extract discriminative features without manual feature engineering.

---

## 🌐 Key Findings & Cross-Disciplinary Relevance

Validated on a civil aviation hydraulic pump simulation test rig under severe class imbalance (see full paper for detailed experiments, confusion matrices, and t-SNE visualizations):

Qualitative Takeaways:
* **Mitigating Overfitting Under Extreme Scarcity:** Dynamically synthesizing frequency-consistent faulty signals at each epoch prevents memorization of scarce minority samples and yields tighter intra-class feature clusters.
* **Sensitivity to Distortion Range (`d`):** Exploring different stochastic intervals for distortion coefficient `d` shows consistent diagnostic robustness and highlights the practical synergy between augmentation diversity and network capacity.
* **Cross-Disciplinary Applicability:** As a lightweight, model-agnostic signal augmentation mechanism, **Wavelet Packet Distortion** can be integrated with diverse deep architectures (CNNs, ResNets, Transformers) for **wind turbines, gas turbines, aero-engines, rotating machinery, and imbalanced time-series analytics**.

---

## 🔗 Related Work in Our Group (PHM & Intelligent Diagnostics)

* **CAAN (Ships and Offshore Structures, 2026):** *Control-aware affine network: a novel framework for reliable fault diagnosis of marine diesel engines in dynamic maneuvers* — [Project Page & Free PDF](https://zhao62.github.io/Control-Aware-Affine-Network/)
* **CA-DANN (Transactions of the Institute of Measurement and Control, 2026):** *Fault diagnosis of marine diesel engine via control-aware domain adversarial network: A control-diagnosis collaboration perspective* — [Project Page & Free PDF](https://zhao62.github.io/Control-Aware-Domain-Adversarial-Network/)
* **TSRF (Measurement, 2025):** *Thermodynamic Simulation-assisted Random Forest: Towards explainable fault diagnosis of combustion chamber components of marine diesel engines* — [Project Page & Free PDF](https://zhao62.github.io/Thermodynamic-Simulation-Assisted-Random-Forest/)
* **SDTL (Journal of Power Sources, 2025):** *Deep transfer learning enabled online state-of-health estimation of lithium-ion batteries under small samples across different cathode materials, ambient temperature and charge-discharge protocols* — [Project Page & Free PDF](https://zhao62.github.io/SDTL-Battery-SOH/)
* **BMSFormer (Energy, 2024):** *BMSFormer: An efficient deep learning model for online state-of-health estimation of lithium-ion batteries under high-frequency early SOC data with strong correlated single health indicator* — [Project Page & Free PDF](https://zhao62.github.io/BMSFormer/)
* **RWE (IEEE TIM, 2022):** *Data Augmentation via Randomized Wavelet Expansion and Its Application in Few-Shot Fault Diagnosis of Aviation Hydraulic Pumps* — [Project Page & Free PDF](https://zhao62.github.io/Randomized-Wavelet-Expansion/)
* **EMR (Computers in Industry, 2022):** *Empirical Mode Reconstruction: Preserving Intrinsic Components in Data Augmentation for Intelligent Fault Diagnosis of Civil Aviation Hydraulic Pumps* — [Project Page & Free PDF](https://zhao62.github.io/Empirical-Mode-Reconstruction/)
* **ResNet-APReLU (IEEE TIE, 2021):** *Deep Residual Networks With Adaptively Parametric Rectifier Linear Units for Fault Diagnosis* — [Project Page & Free PDF](https://zhao62.github.io/Adaptively-Parametric-ReLU/)

---

## 📝 Citation

If you find this method or paper helpful for your research, please consider citing:

```bibtex
@article{zhao2022wpd,
  title={Highly imbalanced fault diagnosis of mechanical systems based on wavelet packet distortion and convolutional neural networks},
  author={Zhao, Minghang and Fu, Xuyun and Zhang, Yongjian and Meng, Linghui and Tang, Baoping},
  journal={Advanced Engineering Informatics},
  volume={51},
  pages={101535},
  year={2022},
  publisher={Elsevier},
  doi={10.1016/j.aei.2022.101535}
}
```

---

## 📬 Contact

For academic inquiries or collaboration requests, please contact the corresponding author:  
**Minghang Zhao** (`zhaomh@hit.edu.cn`), Harbin Institute of Technology.

---

**Topics:** `Class Imbalance` · `Imbalanced Fault Diagnosis` · `Data Augmentation` · `Wavelet Packet Transform` · `Convolutional Neural Network` · `Vibration Signal` · `Hydraulic Pump` · `PHM`
