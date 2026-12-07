# Phenomenological Combustion Modeling with Swirl Effects of a Two-Stroke Marine Engine for Digital Twins

[![DOI](https://img.shields.io/badge/DOI-10.1177%2F14680874251364576-blue)](https://doi.org/10.1177/14680874251364576)
[![Journal](https://img.shields.io/badge/Journal-Int.%20J.%20Engine%20Res.-0072B2)](https://doi.org/10.1177/14680874251364576)
[![Volume](https://img.shields.io/badge/Vol.%2027(3)-pp.%20323--336%20(2025)-teal)](https://doi.org/10.1177/14680874251364576)

> **Official Research Overview & Citation Companion** for the peer-reviewed article published in *International Journal of Engine Research* (Vol. 27, Issue 3, pp. 323–336, first published online October 18, 2025).  
> **Authors:** Weiyang Shao, Long Liu, Qian Xia, Yuchao Li, and Dai Liu\*  
> **Official Publication Link:** https://doi.org/10.1177/14680874251364576

![Swirl Spray Combustion Overview](assets/swirl_spray_overview.svg)

---

## 1. What We Did (English Research Summary)

### Engineering Problem
In uniflow-scavenged low-speed two-stroke marine diesel engines equipped with side-mounted injectors, strong in-cylinder swirl flow deflects the fuel spray and flame plume, governing cylinder-liner wall impingement, lubricating-oil film degradation, and liner thermal load. While 3D CFD resolves spatial spray-swirl interaction accurately, its computational cost prevents direct integration into control-oriented Digital Twins; conversely, conventional zero-dimensional Wiebe burn laws cannot predict curved spray trajectories or wall-impingement crank-angle timing.

### Methodology Overview
We developed a **multi-zone Quasi-Dimensional (QD) phenomenological spray and combustion model** tailored to side-injected two-stroke marine diesel engines (`340 mm` bore, `1600 mm` stroke, compression ratio `20.5`, dual 4-hole side injectors, `98.9–157 rpm`):

1. **Swirl-Coupled Multi-Zone Spray Submodel:**  
   The fuel spray is discretized axially by simulation time step and radially into five symmetric zones. Using cell-level mass and momentum conservation with entrained swirling gas, the tangential deflection velocity $u_{\mathrm{def}}$ is derived and vectorially superimposed onto the breakup/post-breakup non-swirl spray velocity to track 2D curved spray trajectories, Sauter Mean Diameter (SMD) evaporation, and local equivalence ratios.
2. **Transient Ignition Delay, Premixed/Diffusion Combustion & Wall Interaction:**  
   Layer-wise ignition delay is evaluated via an Arrhenius Livengood-Wu integral. After ignition, heat release combines pre-ignition evaporated fuel (premixed mode) and remaining liquid/entrained-air-limited burning (diffusion mode), incorporating a wall-impingement combustion modifier $C_{\mathrm{wall}}$ when radial cell position reaches the liner wall ($r_{i,j} > r$), post-injection burnout kinetics, Woschni heat transfer, and extended Zeldovich $\mathrm{NO_x}$ formation.
3. **Genetic Algorithm (GA) Calibration & Multi-Scale Verification:**  
   Spray penetration, non-evaporating/evaporating swirl-deflected spray contours, and ignition delay were validated against optical Constant Volume Combustion Chamber (CVCC, `500 mm × 150 mm`, `760–900 K`, `4.5–9.0 MPa`, `40–55 MPa` injection pressure, `0.5–1.125 mm` orifices) measurements. Engine combustion parameters were calibrated via GA across 25%, 50%, 75%, and 100% MARPOL propulsion loads, and spray impingement characteristics were cross-verified against a 3D CONVERGE CFD model (including `±2 °CA` injection timing perturbations).

### Key Published Findings
- **In-Cylinder Pressure & $\mathrm{NO_x}$ Accuracy:** Across 25%–100% propulsion loads on the `340 mm` two-stroke marine engine, simulated in-cylinder pressure agreed closely with bench measurements (maximum error `< 8.5%`), and both IMEP and $\mathrm{NO_x}$ trends under `±2 °CA` injection timing shifts matched 3D CFD predictions.
- **Wall-Impingement Timing Fidelity:** Predicted spray wall-impingement crank angles matched 3D CONVERGE CFD within **`0.5%` relative error** (`-0.14%` at 100% load, `-0.49%` at 75% load, `0.22%` at `-2 °CA`, and `-0.08%` at `+2 °CA`).
- **Digital-Twin Computational Speed:** Executing a complete engine cycle requires only **`0.2 s`** on a standard `Intel Core i5-13400` processor, enabling fast impingement-aware thermal-load estimation for marine engine Digital Twins.

---

## 2. 研究内容简介（中文概述）

针对直流扫气二冲程低速船用柴油机（缸径 `340 mm`、行程 `1600 mm`、压缩比 `20.5`、双侧置四孔喷油器）缸内强旋流导致燃油喷雾偏转与气缸套碰壁、进而影响滑油膜寿命与燃烧室热负荷，而三维 CFD 难以满足数字孪生实时计算需求的问题，本研究建立了**计及旋流偏转与碰壁效应的多区准维现象学喷雾燃烧模型（QD Model）**：

1. **动量守恒旋流偏转多区喷雾子模型**：沿喷雾轴向按时间步、径向按五层对称分区离散油束，基于卷吸旋流空气的动量守恒关系推导各微元切向偏转速度 $u_{\mathrm{def}}$ 并与无旋流破碎前后射流速度矢量叠加，动态追踪高温高压蒸发条件下受旋流弯曲的油束轮廓与空间当量比分布，并在 `500 mm` 光学定容燃烧弹（CVCC）不同背压、温度、喷射压力与喷孔直径试验数据上完成喷雾贯穿距、旋流偏转形态与着火延迟验证。
2. **预混/扩散燃烧、碰壁修正与遗传算法（GA）智能标定**：耦合 Arrhenius 着火积分、预混与扩散放热、喷雾碰壁放热修正系数 $C_{\mathrm{wall}}$ 及扩展 Zeldovich $\mathrm{NO_x}$ 机理，采用遗传算法在二冲程船机 `25% / 50% / 75% / 100%` 四种推进工况下完成缸压标定验证（最大误差 `< 8.5%`）。
3. **三维 CFD 碰壁时刻交叉验证与数字孪生计算效率**：与 CONVERGE 三维 CFD 模型对比表明，75% 与 100% 负荷及喷油正时提前/推迟 `2 °CA` 变工况下的**喷雾碰壁曲轴转角预测相对误差均在 `0.5%` 以内**（100% 负荷 `-0.14%`、75% 负荷 `-0.49%`），且在普通桌面处理器（`Core i5-13400`）上单循环计算仅耗时 **`0.2 s`**，可为兼顾碰壁与热负荷边界的船机控制决策数字孪生提供快速物理内核。

---

## 3. Related Studies in Our Marine Engine Digital Twin Sequence

1. **Combustion Physics Foundation (*Int. J. Engine Res.*, 2025 — This Work):**  
   Weiyang Shao, Long Liu, Qian Xia, Yuchao Li, Dai Liu\*. *Phenomenological combustion modeling with swirl effects of a two-stroke marine engine for digital twins*. DOI: [10.1177/14680874251364576](https://doi.org/10.1177/14680874251364576)
2. **Adaptive Degradation Identification Foundation (*Energy Convers. Manage.*, 2025):**  
   Long Liu, Weiyang Shao, Yusheng Yan, Dai Liu\*, Jian Zhang. *Intelligent self-adaption of marine engine degradation based on a digital-twin model*. DOI: [10.1016/j.enconman.2025.119995](https://doi.org/10.1016/j.enconman.2025.119995)
3. **Real-Time Sequential Decoupling of 6-Parameter Equifinality (*Energy Convers. Manage.*, 2026):**  
   Weiyang Shao, Long Liu, Xiaodong Qu, Gang Shen, Yangqian Meng, Dai Liu\*. *Physics-informed hybrid Digital Twin for decoupling multi-source degradation in marine propulsion systems*. DOI: [10.1016/j.enconman.2026.121589](https://doi.org/10.1016/j.enconman.2026.121589)

---

## 4. Citation (BibTeX)

If this swirl-coupled phenomenological spray and combustion formulation is relevant to your work, please cite:

```bibtex
@article{Shao2025SwirlPhenomenological,
  title   = {Phenomenological combustion modeling with swirl effects of a two-stroke marine engine for digital twins},
  author  = {Shao, Weiyang and Liu, Long and Xia, Qian and Li, Yuchao and Liu, Dai},
  journal = {International Journal of Engine Research},
  volume  = {27},
  number  = {3},
  pages   = {323--336},
  year    = {2025},
  doi     = {10.1177/14680874251364576}
}
```
