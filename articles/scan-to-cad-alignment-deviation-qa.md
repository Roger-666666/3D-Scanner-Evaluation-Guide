# 三维扫描与CAD对齐：基准、最佳拟合和偏差图 / Scan-to-CAD Alignment

[中文](#中文) | [English](#english)

## 中文

三维扫描得到的点云或网格，只有放进与设计模型可比较的坐标系，偏差图才有明确含义。对齐方式会影响结果：问题不是“哪种颜色最好看”，而是选择符合检验目的的约束。

## 1. 为什么要先对齐再比较？

扫描数据通常处于设备或拼接坐标系，CAD使用设计坐标系。两者的位置和方向不同，即使形状一致也会产生表观偏差。对齐建立坐标变换；它不能修复缺失数据、错误拼接或尺寸本身的误差。

## 2. 基准对齐与最佳拟合有什么区别？

基准对齐优先依据图样或装配要求指定的特征约束位置和方向，适合检查功能关系。最佳拟合通常通过最小化选定区域的总体距离寻找变换，适合观察整体形状趋势，但可能把某些局部误差分摊到其他区域。具体算法、权重和约束应以所用软件定义为准。

## 3. 基准特征怎么选？

从图样和实际功能出发，明确主、次、第三基准及顺序，确认相应表面或特征被充分采集。避开毛刺、遮挡、边缘噪声和不属于基准的区域；检查几何特征拟合是否稳定。基准缺失时不要悄悄替换，应记录限制并与要求方确认。

## 4. 为什么同一零件会得到不同偏差图？

对齐区域、采样密度、过滤、权重、搜索方向和颜色范围改变，都可能改变视觉结果。全局最佳拟合与按功能基准对齐回答的不是同一个问题。比较结果时固定数据版本和设置，并把变换及参与对齐的区域一起保存。

## 5. 颜色图能直接判定合格吗？

不能只看颜色。先核对偏差的正负方向、单位、色标范围、点到面或其他距离定义，再按图样、公差类型和指定基准评价。缺测区不等于零偏差；边缘和高曲率区域也要留意数据质量。必要时用截面、特征尺寸或独立方法复核。

## 6. 报告至少应留下什么？

留存零件与CAD版本、测量范围、数据处理、对齐规则及区域、偏差定义和色标、公差依据、缺测与异常说明。对关键特征提供可追溯的截面或数值，复测时尽量沿用相同流程。本文是通用检查思路，不替代具体图样和检验规范。

## English

Scanned points or meshes need a coordinate frame comparable with the design model before a deviation map is meaningful. Alignment affects the result: choose constraints for the inspection purpose, not merely for an attractive color plot.

### 1. Why align before comparison?

Scan data is usually in a sensor or registration frame, while CAD uses a design frame. Different positions and orientations cause apparent differences even for identical shapes. Alignment defines a transform; it cannot repair missing data, poor registration or actual dimensional errors.

### 2. Datum alignment or best fit?

Datum alignment constrains position and orientation using features specified by the drawing or assembly function. Best fit generally minimizes overall distances over a selected area to show shape trends, but can distribute local errors elsewhere. Algorithms, weights and constraints depend on the software.

### 3. How should datum features be chosen?

Start with the drawing and function; establish primary, secondary and tertiary datums and their order. Ensure adequate coverage, exclude burrs, occlusion, edge noise and non-datum areas, and check fit stability. If a datum is missing, document the limitation and agree on any substitute instead of silently changing it.

### 4. Why do maps differ for the same part?

Alignment region, density, filtering, weights, search direction and color range can all alter the appearance. Global best fit and functional datum alignment answer different questions. Fix the data version and settings for comparisons, and save the transform and participating regions.

### 5. Is a color map enough to determine conformity?

No. Check sign, units, color scale and distance definition first, then evaluate against the drawing, tolerance type and specified datums. Unmeasured areas are not zero deviation. Examine edge and high-curvature data quality; verify critical features with sections, dimensions or an independent method when needed.

### 6. What should the report retain?

Record part and CAD versions, coverage, processing, alignment rules and regions, deviation definition and scale, tolerance basis, missing areas and anomalies. Provide traceable sections or values for critical features and use a consistent process for rechecks. This is general guidance, not a replacement for the applicable drawing or inspection standard.
