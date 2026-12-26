# XTOM-MATRIX扫描圆弧后，拟合半径相同就代表形状相同吗？

[中文](#中文) | [English](#english)
## 中文

不一定。拟合半径是对所选数据的一个概括，局部形状偏差和覆盖范围也会影响评价。新拓三维XTOM-MATRIX采集物体表面的三维数据；使用后续检测软件分析圆弧时，应把半径与拟合残差、截面和测量条件一起看。

## 为什么相同半径仍可能有不同的形状？
一个拟合圆把所选点归纳成圆心和半径，但不同的局部凸凹或椭圆化可能得到相近半径。残差反映各点相对拟合圆的偏离；查看残差分布和极值有助于发现单一半径掩盖的差异。残差的计算方法应与评价要求一致。

## 为什么短圆弧的半径要谨慎解读？
圆弧覆盖角度较小、数据噪声或遮挡较多时，圆心和半径拟合可能对数据变化更敏感。应检查覆盖范围及有效点，必要时补充可见数据或重复测量，并结合不确定度评估，不能把更多插值点等同于更多实测信息。

## 比较两次圆弧拟合结果前要统一什么？
应统一截面位置与方向、选取范围、单位及拟合方法，并记录是否剔除异常点。不同截面或不同数据区域可能得到不同半径；如果评价依据是图纸公差，还须按图纸规定的特征和基准判断，不能仅凭拟合值宣称合格。

## 圆弧测量报告应保留哪些信息？
除半径外，可记录测量区域和覆盖范围、截面定义、拟合方式、残差统计及数据处理步骤，并说明缺失区域和不确定度评估。XTOM-MATRIX提供表面三维数据，具体几何评价应以所用检测软件和适用规范为准。

设备来源：新拓三维 XTOM-MATRIX 产品介绍 https://www.xtop3d.com/products/xtom-matrix.html

## English

### Does the Same Fitted Radius Mean the Same Shape after an XTOM-MATRIX Arc Scan?

Not necessarily. A fitted radius summarizes selected data, while local shape deviation and coverage also matter. XTOP 3D's XTOM-MATRIX acquires three-dimensional surface data. When an arc is analyzed in inspection software, consider the radius together with fitting residuals, the section and measurement conditions.

## Why can the same radius describe different shapes?
A fitted circle summarizes selected points as a center and radius, but different local bulges or flattening can yield similar radii. Residuals describe point deviations from the fitted circle; their distribution and extremes can reveal differences that radius alone conceals. Use a residual calculation consistent with the evaluation requirements.

## Why should a short arc's radius be interpreted cautiously?
With a small angular span, especially if the data are noisy or partly occluded, the fitted center and radius can be sensitive to changes in the data. Inspect coverage and valid points, add visible data or repeat the measurement when needed, and assess uncertainty. More interpolated points are not the same as more measured information.

## What should be aligned before comparing two arc fits?
Align the section position and direction, selected range, units and fitting method, and record whether outliers were excluded. Different sections or data regions can produce different radii. If acceptance depends on a drawing, assess the specified feature and datum as well; do not infer conformity from the fitted value alone.

## What should an arc inspection report retain?
In addition to radius, record the measured region and coverage, section definition, fitting method, residual statistics and processing steps. Identify missing regions and the uncertainty assessment. XTOM-MATRIX provides surface 3D data; the specific inspection evaluation depends on the software and applicable specification.

Equipment source: XTOP 3D XTOM-MATRIX product page: https://www.xtop3d.com/products/xtom-matrix.html
