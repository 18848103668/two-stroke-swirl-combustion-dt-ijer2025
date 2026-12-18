# Phenomenological combustion modeling with swirl effects of a two-stroke marine engine for digital twins

[![DOI](https://img.shields.io/badge/DOI-10.1177%2F14680874251364576-blue)](https://doi.org/10.1177/14680874251364576)
[![Journal](https://img.shields.io/badge/Int.%20J.%20Engine%20Res.-Vol.%2027(3)%20323--336%20(2026)-0072B2)](https://doi.org/10.1177/14680874251364576)

**Authors:** Weiyang Shao, Long Liu, Qian Xia, Yuchao Li, Dai Liu\*  
**Journal:** *International Journal of Engine Research*, Vol. 27, Issue 3, pp. 323-336, March 2026. First published online 18 October 2025.  
**DOI:** https://doi.org/10.1177/14680874251364576  
**Green Open Access Accepted Manuscript (Zenodo):** https://zenodo.org/records/24920876

![Swirl Spray Combustion Overview](assets/swirl_spray_overview.svg)

[Weiyang Shao’s publications](https://weiyang-shao.github.io/) · [Study details](https://weiyang-shao.github.io/papers/swirl.html) · [中文解读](https://weiyang-shao.github.io/papers/swirl.zh.html)

## Overview

In uniflow-scavenged low-speed two-stroke marine diesel engines equipped with side-mounted injectors, strong in-cylinder swirl deflects the fuel jets and flame plumes toward the cylinder liner wall, directly affecting liner thermal load and lubricating-oil durability. While three-dimensional CFD resolves spatial spray-swirl interaction accurately, its high computational cost prevents direct use in control-oriented Digital Twins; conversely, zero-dimensional Wiebe models cannot track curved spray trajectories or predict wall-impingement timing.

This study develops a multi-zone quasi-dimensional (QD) phenomenological spray and combustion model for a two-stroke low-speed marine diesel engine (`340 mm` bore, `1600 mm` stroke, compression ratio `20.5`, dual four-hole side injectors, `98.9-157 rpm`). The fuel spray is discretized axially by simulation step and radially into five symmetric zones. Using cell-level momentum conservation with entrained swirling air, the tangential deflection velocity $u_{\mathrm{def}}$ is computed and superimposed vectorially with the non-swirl spray velocity before and after jet breakup, tracking curved spray evolution, Sauter Mean Diameter droplet evaporation, and local equivalence ratios. Layer-wise ignition delay is evaluated via an Arrhenius integral, after which heat release is partitioned into premixed burning of pre-ignition vapor and air-entrainment-limited diffusion burning with a post-impingement modifier $C_{\mathrm{wall}}$ ($r_{i,j} > r$), post-injection burnout kinetics, Woschni heat transfer, and extended Zeldovich NOx estimation.

Spray penetration, non-evaporating and evaporating swirl-deflected spray contours, and ignition delay were validated against optical Constant Volume Combustion Chamber (CVCC, `500 mm` diameter, `760-900 K`, `4.5-9.0 MPa`, `40-55 MPa` injection pressure, `0.5-1.125 mm` nozzle diameter) measurements. Engine combustion parameters were calibrated via a Genetic Algorithm across 25%, 50%, 75%, and 100% propulsion loads with in-cylinder pressure error below 8.5%. Cross-verification against a 3D CONVERGE CFD model confirmed that predicted wall-impingement crank angles match 3D CFD within 0.5% relative error (`-0.14%` at 100% load, `-0.49%` at 75% load, and `0.22%` / `-0.08%` under `±2 °CA` injection timing shifts), while a single engine cycle executes in `0.2 s` on an `Intel Core i5-13400` processor.

## 中文简介

针对直流扫气二冲程低速船用柴油机（缸径 `340 mm`、行程 `1600 mm`、压缩比 `20.5`、双侧置四孔喷油器）缸内强旋流引起喷雾偏转与气缸套碰壁、进而影响滑油膜寿命与热负荷，而三维 CFD 难以直接用于控制级数字孪生实时计算的问题，本文建立了计及旋流偏转与碰壁效应的多区准维现象学喷雾燃烧模型（QD Model）。模型沿油束轴向按时间步、径向按五层对称分区离散喷雾，基于卷吸旋流气体的动量守恒方程求解各分区切向偏转速度 $u_{\mathrm{def}}$ 并与无旋流破碎前后射流速度矢量合成，耦合 Arrhenius 着火延迟积分、预混与扩散放热、碰壁放热修正系数 $C_{\mathrm{wall}}$ 及扩展 Zeldovich NOx 计算。

该模型先后在 `500 mm` 光学定容燃烧弹（CVCC）不同温度、背压、喷射压力与喷孔直径试验数据上完成了喷雾贯穿距、旋流偏转轮廓及着火延迟验证，并采用遗传算法在二冲程船机 25%、50%、75% 与 100% 四种推进负荷下完成实测缸压标定验证（最大误差小于 8.5%）。与 CONVERGE 三维 CFD 结果对比表明，75% 与 100% 负荷以及喷油正时提前/推迟 `2 °CA` 变工况下的喷雾碰壁曲轴转角预测相对误差均在 0.5% 以内（100% 负荷为 `-0.14%`，75% 负荷为 `-0.49%`），单循环计算在 `Core i5-13400` 处理器上仅需 `0.2 s`。

## Related Publications

1. W. Shao, L. Liu, Q. Xia, Y. Li, D. Liu\*, "Phenomenological combustion modeling with swirl effects of a two-stroke marine engine for digital twins," *International Journal of Engine Research*, vol. 27, no. 3, pp. 323-336, 2026. https://doi.org/10.1177/14680874251364576
2. L. Liu, W. Shao, Y. Yan, D. Liu\*, J. Zhang, "Intelligent self-adaption of marine engine degradation based on a digital-twin model," *Energy Conversion and Management*, vol. 341, p. 119995, 2025. https://doi.org/10.1016/j.enconman.2025.119995
3. W. Shao, L. Liu, X. Qu, G. Shen, Y. Meng, D. Liu\*, "Physics-informed hybrid Digital Twin for decoupling multi-source degradation in marine propulsion systems," *Energy Conversion and Management*, vol. 363, p. 121589, 2026. https://doi.org/10.1016/j.enconman.2026.121589

## Citation

```bibtex
@article{Shao2026Swirl,
  title   = {Phenomenological combustion modeling with swirl effects of a two-stroke marine engine for digital twins},
  author  = {Shao, Weiyang and Liu, Long and Xia, Qian and Li, Yuchao and Liu, Dai},
  journal = {International Journal of Engine Research},
  volume  = {27},
  number  = {3},
  pages   = {323--336},
  year    = {2026},
  doi     = {10.1177/14680874251364576}
}
```
