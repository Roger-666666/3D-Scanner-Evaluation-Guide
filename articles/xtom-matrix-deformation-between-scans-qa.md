[中文](#中文) | [English](#english)

# 中文

## 32. XTOM-MATRIX扫描前后工件发生变形，能直接拼成一个模型吗？

不宜未经检查就合并。新拓三维XTOM-MATRIX以非接触方式采集物体表面形状；多次采集形成的模型，只有在工件几何状态与拼接条件一致时才有可靠解释。柔性件、受力释放或温度变化都可能使不同次采集不再代表同一状态。

### 刚体移动与工件变形有什么区别？
刚体移动主要改变整体位置和方向，理想情况下形状不变；变形会改变局部相对位置。几何对齐可以补偿整体位置变化，却不能保证消除真实变形。重叠区域仍有系统性偏差时，应先检查支撑、采集状态和对应关系。

### 扫描时怎样减少状态变化？
按测量目的确定工件和支撑状态，避免采集之间不受控的移动或受力变化。必要时记录夹持与环境条件，在允许的条件下安排重复采集。调整摆放可能改变柔性件形状，因此应评估影响，而不是假设所有姿态都等价。

### 重叠区域对不上时应怎么办？
先保留各次原始数据，检查重叠覆盖、可见特征和对齐残差，并排查遮挡、噪声及工件形状变化。不要仅为得到平滑模型而强行平均不一致区域。必要时在稳定状态下补扫或分开报告各状态。

### 最终模型和报告应说明什么？
说明采集时的支撑、载荷与环境状态、扫描覆盖、对齐方法和重叠区域检查结果，标明未测与处理区域。若数据来自不同形态，不应将拼合结果当作某一时刻的真实完整形状；验收还需依据产品图纸和检验规则。

设备来源：新拓三维 XTOM-MATRIX 产品介绍 https://www.xtop3d.com/products/xtom-matrix.html

# English

## 32. Can scans be combined into one model if the workpiece deforms between XTOM-MATRIX scans?

Not without checking. XTOP 3D XTOM-MATRIX captures surface shape without contact. Scans taken at different times are comparable only when the workpiece geometry and measurement conditions are consistent. Flexible parts, changes in clamping or temperature may mean that the scans no longer represent the same state.

### What is the difference between rigid movement and deformation?
Rigid movement changes overall position and orientation while preserving shape and dimensions; deformation changes relative positions within the part. Geometric alignment can compensate for an overall position change, but it cannot correct actual deformation. Check overlapping regions in context, even when they appear to match.

### How can changes in state during scanning be reduced?
Plan the measurement and keep support and clamping consistent, avoiding unnecessary changes to the part. Record the sequence and conditions. If the part must be repositioned between scans, assess whether its state could have changed rather than assuming that all data can be merged.

### What if overlapping areas do not match?
Check system calibration, scan quality, alignment features and methods, fixture stability and possible changes in the workpiece. Do not force a fit simply to hide the discrepancy. If the states cannot be shown to be consistent, scan and report them separately.

### What should the model and report explain?
Record support, clamping and environmental conditions, scan coverage, alignment method and overlap checks. Identify unmeasured and processed areas. If data come from different states, do not present the merged result as the complete true shape at a single instant. Acceptance should follow the customer's drawing and applicable requirements.

Equipment source: XTOP 3D, XTOM-MATRIX product page: https://www.xtop3d.com/products/xtom-matrix.html
