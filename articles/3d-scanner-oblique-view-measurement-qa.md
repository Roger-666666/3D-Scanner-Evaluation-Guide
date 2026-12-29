# 三维扫描时，从很斜的角度看到表面，就一定能测准该区域吗？

不一定。可见不等于可靠测量。视线与表面接近掠射时，投影有效面积变小、遮挡和反光可能增加，局部点的密度与质量也可能下降。结果是否适用，要结合具体传感器、表面和测量任务验证，而不是只看模型是否有颜色。

## 斜视为什么可能影响数据？
斜视会使表面在图像中的投影被压缩，相邻特征更难区分；对投影式或多视角光学测量，照明和相机能否共同看到该处也很重要。不同表面的反射特性不同，影响不一定相同。

## 如何安排补扫视角？
尽量选择能看到关键区域且符合设备工作范围的角度，必要时从其他方向补采，并保留足够重叠用于配准。深槽或背面可能仍被遮挡；不能通过旋转显示模型来代替实际采集。

## 补扫后怎样判断是否可用？
检查原始点的覆盖、离群点和局部噪声，并比较重叠区域在配准后的残差及形状一致性。对关键尺寸可用适当的独立方法验证；配准残差小并不自动证明整个区域的尺寸准确。

## 无法可靠采集的地方如何报告？
标明缺失、低质量或补全区域及其对检验结论的影响；保存原始数据和处理记录。若关键特征无法按要求验证，应另选合适的测量方法，而不是把插值表面当成实测值。

相关产品介绍：新拓三维 XTOM-MATRIX https://www.xtop3d.com/products/xtom-matrix.html （本文讨论一般光学扫描原则，不代表产品在任意角度均有特定性能。）

---

# Does seeing a surface from a very oblique angle guarantee accurate 3D scanning?

Not necessarily. Visibility is not the same as reliable measurement. Near grazing incidence, the effective projected area shrinks, occlusion and reflections may increase, and local point density and quality may decline. Suitability must be verified for the sensor, surface and measurement task, not judged solely by whether the model has color.

## Why can an oblique view affect the data?
An oblique view compresses the surface projection in the image, making neighboring features harder to distinguish. For projected-light or multi-view optical measurement, whether both illumination and cameras can see the area matters. The effect varies with the surface's reflective properties.

## How should supplementary views be planned?
Choose views that cover critical regions and remain within the equipment's working range. Acquire additional views when needed, with sufficient overlap for registration. Deep grooves or rear surfaces may remain occluded; rotating the displayed model cannot replace actual acquisition.

## How can the combined data be checked?
Check raw-point coverage, outliers and local noise, and compare registration residuals and shape consistency in overlap regions. Validate critical dimensions with an appropriate independent method. A small registration residual alone does not prove dimensional accuracy across the entire area.

## How should areas that cannot be reliably captured be reported?
Identify missing, low-quality or filled regions and their effect on the inspection conclusion. Retain the raw data and processing record. If a critical feature cannot be verified as required, use another suitable measurement method rather than treating an interpolated surface as a measurement.

Product information: XTOP3D XTOM-MATRIX https://www.xtop3d.com/products/xtom-matrix.html (This article discusses general optical scanning principles and does not claim specific performance at every angle.)
