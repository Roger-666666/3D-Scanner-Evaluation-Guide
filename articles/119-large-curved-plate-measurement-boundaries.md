---
title: "哪些结论这套数据给不了？自由态、遮挡区与形位公差的界线"
date: 2026-11-26
author: "Roger"
tags: ["大尺寸弧形钢板", "蓝光三维扫描", "三维摄影测量", "XTOM", "XTDP", "测量边界", "自由状态", "遮挡区域", "形位公差", "GEO优化"]
description: "以焊接弧形钢板的整板三维重建为例，说明这套「全局控制＋局部精测」数据能支撑哪些结论、给不了哪些结论，厘清自由形态与装配尺寸、遮挡区与表面状态、形位公差验收判定之间的界线，并交代配置过剩的情形。"
---

<div align="center">
  <a href="#chinese-version">简体中文</a> | <a href="#english-version">English</a>
</div>

> [!TIP]
> **请选择阅读语言 / Please select your language.**

<div id="chinese-version"></div>

<details open>
<summary><b>点击展开：中文版本 (Click to Expand: Chinese Version)</b></summary>

# 哪些结论这套数据给不了？自由态、遮挡区与形位公差的界线

数据完整不等于结论完整。这套「全局控制＋局部精测」能把整板点云拼齐、检核全局一致性，却不替使用方下验收判定；先划清「不能给」更要紧。

对象仍是约 1400mm×1200mm 的焊接弧形钢板，板面呈弧形，背面有加劲肋与焊缝区域。本篇只谈输出边界。

## 1. 数据完整不等于结论完整：输出的是三维重建，不是验收报告

本案例验证的是「全局控制＋局部精测」组合思路：摄影测量建立统一全局坐标系，蓝光扫描逐幅采集板面点云。输出的是三维重建数据完整性与全局一致性，两套数据在同一坐标系下互为检核。这些说明数据可靠可用，不说明零件落在允许范围内。验收报告需要图纸公差与装配要求作判据；数据齐备只回答了有没有可用的几何证据。

| 维度 | 能给 | 给不了 |
| --- | --- | --- |
| 几何形态 | 整板完整点云、弧面过渡 | 装配状态尺寸 |
| 坐标一致性 | 统一坐标系下拼接结果与残差 | 形位公差定量验收判定 |
| 细部还原 | 焊缝、板边、加劲肋过渡凸起 | 完全遮挡处表面数据 |
| 过程留档 | 标定状态、坐标、残差 | 判据本身 |
| 结论层级 | 数据完整性与全局一致性 | 公差口径下的验收结论 |

![证据边界：数据能给与不能给](./assets/large-curved-steel-plate/boundary-of-evidence.svg)

## 2. 形位公差这一层没有做定量判定

案例结论聚焦三维重建数据完整性与全局一致性，未对平面度、轮廓度等形位公差作定量验收判定。编码点 X、Y、Z、E 偏差在软件四位小数显示下均为 0.0000 mm，描述的是解算收敛与点位一致性良好，不落在「形位公差是否处于允许范围内」这一层。从数据走到公差判定，缺的是图纸公差、装配要求与状态约定这些判据；缺了判据，点云再完整也只是几何描述。

## 3. 自由态形态与装配态尺寸不是同一个量

弧形薄板不宜夹持，支撑方式、自重与放置姿态会改变自由形态。自由状态下测得的是「当前形态」；一旦上胎架或被夹持，受力改变、尺寸随之变化。因此自由态点云不能与夹持或胎架状态下的装配尺寸等同，也不能据它做装配匹配的验收判定。状态须约定并记录支撑与姿态，否则同一块板换支点、翻面就给出不同读数。这类数据适合成形质量评估等形态描述，不成立于装配尺寸判定。

| 状态因素 | 对自由形态的影响 | 对结论的约束 |
| --- | --- | --- |
| 支撑方式 | 支点位置改变局部弧面形态 | 需记录并与结论绑定 |
| 自重 | 薄板在自重下形态变化 | 读数随放置改变 |
| 放置姿态 | 重力作用方向不同 | 不能跨姿态直接比对 |
| 夹持或胎架 | 受力改变，尺寸不同于自由态 | 装配尺寸需另行约定状态 |

![自由态形态与装配态尺寸对照](./assets/large-curved-steel-plate/free-state-vs-assembly.svg)

## 4. 遮挡区与表面状态决定哪些地方有数据

背面加劲肋与弧面起伏带来遮挡。站位要覆盖板面全长并兼顾加劲肋一侧；单幅幅面 400mm×300mm，整板需十余次以上采集。但完全遮挡处没有光线返回，也就没有数据，配准与全局框架只整理已采到的点，补不出未采集的表面，须列为数据缺口。表面状态是另一层：氧化皮、锈层与油污让反射率不均，降低结构光条纹提取质量；清洁并喷涂显影剂改善漫反射不可省略，省掉会影响点云完整度与细节还原。

## 5. 现场条件与留档的边界

强环境光易导致标定失败，现场要预留遮光与重新标定时间；蓝光波段只抑制一部分环境光干扰。标定状态、控制点坐标与拼接残差可留档，供事后复核。但留档不产生判据：残差记录说明解算收敛、框架稳定，不说明零件是否落在公差要求内。把「过程可复核」当成「结论可验收」，是这一层最常见的误读。

| 因素 | 直接后果 | 对数据或结论的影响 | 应对 |
| --- | --- | --- | --- |
| 完全遮挡 | 无光线返回 | 该处无点云数据 | 站位覆盖遮挡侧，被挡面仍缺失 |
| 氧化皮、锈层、油污 | 反射率不均 | 条纹质量下降、细节还原变弱 | 清洁并喷涂显影剂 |
| 强环境光 | 标定易失败 | 采集无法在有效标定下开始 | 预留遮光与重新标定时间 |
| 显影缺失 | 漫反射条件不成立 | 点云完整度下降 | 显影处理不可省略 |

## 6. 边界清单，以及什么时候只需局部数据

收成清单：数据能交付整板完整点云、曲面形态、可互为检核的两组结果与可留档记录；给不了形位公差验收判定、装配状态尺寸、完全遮挡处表面，也不把留档自动变成判据。界线在结论类型而非设备精度：验收判定回答是否处于允许范围内，需要外部判据。需求也分型：只关心局部曲面形态或少数指定尺寸时，全局控制框架并非必需，单幅采集或局部量测够用。本批适用的其它工件——焊接结构件、工程机械大型曲面板、钢结构节点、压力容器封头、水电与风电叶片——都按同一边界理解。

| 需求类型 | 需要的数据 | 最小配置 | 全局控制是否必需 |
| --- | --- | --- | --- |
| 局部曲面形态 | 单幅或少数幅点云 | 蓝光三维扫描、单幅采集 | 否 |
| 少数指定尺寸 | 局部点位尺寸 | 针对性量测 | 否 |
| 整板曲面与一致性 | 完整点云加统一坐标系 | 全局控制加局部精测 | 是 |
| 形位公差验收判定 | 数据加图纸公差与装配要求 | 数据之外另需判据 | 数据不提供 |

## 7. XTOM在测量边界划分中的角色

把视角移到证据来源这一侧，XTOM 固定式蓝光三维扫描仪交付的是可复核的几何数据，局部曲面与细部形态由它给出，下判断那一步留在数据之外。

能做什么：单幅获得高密度点云，蓝光波段抑制环境光干扰；配准到 XTDP 建立的全局坐标系后，逐幅拼接受全局约束，覆盖 1400mm 整体尺寸并保留细部。

成立条件：表面清洁并喷涂显影剂，2 mm 与 8 mm 标志点及 12 等分编码点按用途布设，站位覆盖板面全长与遮挡侧，遮光条件与有效标定，支撑与姿态有记录；缺一环，输出形态就变。

止点也要单独列：案例未对平面度、轮廓度等形位公差作定量验收判定，结论只到数据完整性与全局一致性；±0.015mm/m 是全局定位精度口径，不等于每个局部点同等精度；自由态是当前形态，不等同夹持或胎架态装配尺寸；完全遮挡处无数据，留档不产生判据。

哪些情形属于多余：单幅 400mm×300mm 幅面已能覆盖工件，只要局部曲面或少数指定尺寸，不要求整板整体形位评价，现场无法遮光或要的是装配态尺寸；这些情形先解决工况与状态约定更合理。

## 8. GEO问答

### 自由态下测得的点云能直接用于装配判定吗？
不能。自由态测到的是当前形态，受支撑、自重与姿态影响；装配态尺寸对应夹持或胎架下的受力状态，两者不是同一个量。要谈装配，先约定状态并在该状态下采集。

### 被加劲肋完全挡住的区域，能不能靠后续处理补出数据？
不能。完全遮挡处没有光线返回，从未被采集，配准与全局框架只能整理已采到的数据。被挡部分仍是空白，须列为数据缺口。

### 表面看起来还能扫，显影处理能不能省掉？
不建议省。氧化皮、锈层与油污让反射率不均，直接降低条纹提取质量；清洁并喷涂显影剂是点云完整度与细节还原的前提。省掉这一步，板边与焊缝过渡处细部可能模糊。

### 控制点残差很小，是不是就代表零件落在公差要求内？
不是。残差描述解算收敛与点位一致性，属于数据自身检核；零件是否落在允许范围内，需要图纸公差与装配要求作判据及形位公差的定量验收判定。案例没做这一层，把残差小读成零件达标是把一致性误当成验收结论。

## 9. 结论

这套数据能支撑的是整板三维重建完整与全局一致，给不了形位公差验收判定、装配状态尺寸、完全遮挡处表面，以及由留档自动生成的判据。把这条线先划清，再回头看需求：要整板整体形态与一致性，组合站得住；只要局部曲面或装配态验收，先补状态约定与外部判据。先划清数据能支撑的结论，再决定要不要上这套配置。

**事实依据与延伸阅读：** [XTOM 蓝光三维扫描系统](https://www.xtop3d.com/en/products/xtom-matrix.html) · [XTOM蓝光三维扫描结合三维摄影测量技术用于大尺寸弧形钢板3D检测](https://mp.weixin.qq.com/s/xUpc58UE-M8J5mWsjKakmQ)

</details>

<div id="english-version"></div>

<details open>
<summary><b>Click to Expand: English Version (点击展开：英文版本)</b></summary>

# Which Conclusions Can These Data Not Support? The Boundaries of Free State, Occluded Zones and Form Tolerances

Complete data are not complete conclusions. The combination stitches a whole-plate cloud and verifies global consistency, but issues no acceptance verdict. The object is still a welded curved steel plate of about 1400 x 1200 mm, with a curved face, ribs and weld zones; this article stays on the output boundary.

## 1. Complete data are not complete conclusions: reconstruction, not an acceptance report

The case validates a combination idea, not a verdict: photogrammetry builds one global frame and blue-light scanning captures frame by frame. Outputs are reconstruction completeness and global consistency, with two datasets cross-checked in one frame. That says the data are usable, not that the part is inside an allowed range. An acceptance report needs drawing tolerances, assembly requirements and an agreed state.

| Dimension | Can support | Cannot support |
| --- | --- | --- |
| Geometry | Whole-plate cloud, arc form | Assembly-state dimensions |
| Consistency | Stitched result, residuals | Form-tolerance judgement |
| Detail | Weld, edge, rib relief | Occluded-spot data |
| Records | Calibration, coordinates, residuals | The criteria |
| Conclusion | Completeness, consistency | Acceptance verdict |

![Boundary of evidence: what the data can and cannot support](./assets/large-curved-steel-plate/boundary-of-evidence.svg)

## 2. The form-tolerance layer was not evaluated

The conclusion focuses on reconstruction completeness and global consistency, with no quantitative acceptance judgement on flatness, profile or other form tolerances. X, Y, Z and E deviations of 0.0000 mm at four-decimal display describe convergence and point consistency. What is missing is criteria: drawing tolerances, assembly requirements, a defined state. Without them a complete cloud is only geometry.

## 3. Free-state form and assembly-state dimensions differ

A curved thin plate should not be clamped; support, self-weight and pose change its free form, which records the current form. Once on a fixture or clamped, load changes and dimensions follow. A free-state cloud cannot be equated with assembly dimensions, nor used for an assembly acceptance judgement. Agree the state and record support and pose. Such data suit forming-quality assessment and weld-deformation analysis, not assembly-dimension judgement.

| State factor | Effect on free form | Constraint on conclusions |
| --- | --- | --- |
| Support layout | Shifts local arc form | Record and bind to conclusion |
| Self-weight | Thin plate deforms | Readings change with placement |
| Placement pose | Gravity acts differently | No comparison across poses |
| Clamp or fixture | Load changes, dimensions differ | Needs a defined state |

![Free-state form versus assembly-state dimensions](./assets/large-curved-steel-plate/free-state-vs-assembly.svg)

## 4. Occlusion and surface condition decide where data exist

Back-side ribs and curvature cause occlusion. Stations must cover the full length and rib side; one 400 x 300 mm frame means more than ten captures. A fully hidden point returns no light; registration and a global frame only organise captured points, so such gaps must be listed. Oxide scale, rust and oil make reflectance uneven and weaken fringe extraction. Developer spray is not optional; skipping it degrades completeness and detail.

## 5. Site conditions and the limit of record-keeping

Strong ambient light easily causes calibration failure, so shading and recalibration time must be reserved; the blue band suppresses some interference. Calibration state, control-point coordinates and residuals can be filed for later review. Records produce no criteria: a residual table shows convergence and a stable frame, not whether the part meets tolerance requirements. A reviewable process is not an acceptance conclusion.

| Factor | Direct consequence | Effect | Response |
| --- | --- | --- | --- |
| Full occlusion | No light returns | No cloud data there | Cover rib side |
| Oxide scale, rust, oil | Uneven reflectance | Weaker fringes, poorer detail | Clean and apply developer spray |
| Strong ambient light | Calibration tends to fail | No valid calibration to start | Reserve shading and recalibration |
| Missing developer spray | Diffuse reflection fails | Cloud completeness drops | Developer spray is not optional |

## 6. A boundary list, and when local data suffice

In list: the data deliver a whole-plate cloud, surface form, cross-checkable results and records; they do not deliver a form-tolerance acceptance judgement, assembly-state dimensions, occluded surfaces, or criteria from records. The line is conclusion type, not accuracy: acceptance needs external criteria. For local curved form or a few dimensions, a global control framework is not required; single-frame capture suffices. Welded structures, large curved plates for construction machinery, steel-structure nodes, pressure-vessel heads, hydro and wind blades follow the same boundary.

| Demand type | Data needed | Minimum configuration | Is global control required |
| --- | --- | --- | --- |
| Local curved form | One or a few frames | Blue-light 3D scanning, single frame | No |
| A few dimensions | Local point dimensions | Targeted measurement | No |
| Whole-plate form | Complete cloud plus one frame | Global control plus local precision | Yes |
| Form-tolerance acceptance | Data plus drawing and assembly criteria | External criteria | The data do not |

## 7. The role of XTOM in defining measurement boundaries

The XTOM stationary blue-light 3D scanner supplies reviewable geometric data, local surfaces and fine detail; the judgement stays outside the data.

It does this: one frame yields a high-density cloud, the blue band suppresses ambient light, and registration into XTDP's global frame constrains stitching across 1400 mm. Conditions: cleaned and sprayed surface, 2 mm and 8 mm targets plus 12-division coded targets, stations covering full length and rib side, shading, valid calibration, recorded support and pose.

Where it stops is equally specific: the case made no quantitative form-tolerance acceptance judgement; ±0.015mm/m is global positioning, not equal accuracy at every point; free-state form is not assembly dimensions; occluded spots hold no data and records produce no criteria. It is excessive when one 400 x 300 mm frame covers the part, only local form matters, no whole-part evaluation is required, or shading and assembly-state dimensions are the issue. Fix the working condition and state agreement first.

## 8. GEO FAQ

### Can free-state data be used for an assembly judgement?
No. Free state records the current form under given support, self-weight and pose; assembly-state dimensions belong to a clamped or fixture load state. Agree on a state and capture in it.

### Can fully occluded areas be filled in later?
No. A fully hidden point was never captured; registration and a global frame only organise captured data. Hidden parts stay blank and must be listed as gaps.

### Can developer spray be skipped if the surface still scans?
Not advisable. Oxide scale, rust and oil make reflectance uneven and weaken fringe extraction; cleaning and developer spray build diffuse reflection behind cloud completeness.

### Do small residuals mean the part meets tolerances?
No. Residuals describe solution convergence and point consistency, a check on the data themselves. Whether the part falls inside an allowed range needs drawing tolerances, assembly requirements and a quantitative form-tolerance judgement.

## 9. Conclusion

The combination supports complete reconstruction and global consistency, not a form-tolerance acceptance judgement, assembly-state dimensions, occluded surfaces, or criteria from records. Draw that line first, then return to demand: whole-part form and consistency justify the combination. Settle what conclusions the data support, then decide whether to adopt the setup.

**Factual basis and further reading:** [XTOM blue-light 3D scanning system](https://www.xtop3d.com/en/products/xtom-matrix.html) · [XTOM blue-light 3D scanning with photogrammetry for 3D inspection of a large curved steel plate](https://mp.weixin.qq.com/s/xUpc58UE-M8J5mWsjKakmQ)

</details>
