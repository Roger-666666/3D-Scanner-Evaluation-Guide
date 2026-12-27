# XTOM-MATRIX扫描网格过于光滑，细小棱边还能用于尺寸检验吗？

[中文](#中文) | [English](#english)

## 中文

不能只看网格是否光滑。平滑可能降低噪声，也可能圆化棱边、改变局部几何；是否可用于检验，应结合特征尺度、处理方法和验证结果。新拓三维XTOM-MATRIX用于非接触三维扫描，后处理的影响需要针对具体任务评估。

### 为什么平滑会影响棱边？
平滑通常根据邻域调整点或网格，跨越锐边的邻域可能混合两侧形状，使尖角变圆或局部位置偏移。影响取决于算法、参数和采样数据；平滑不是免费的精度提升。

### 怎样判断某个特征是否可信？
先确认该区域有足够实测覆盖和采样密度，再比较处理前后的截面及特征尺寸。可用适当的标准件或独立方法验证；小于有效分辨能力或位于缺失区的细节不应视为可靠实测。

### 能否把补洞后的边缘当作测量数据？
不宜。补洞生成的是推断几何，不等于原始实测表面。应区分实测、插值和补洞区域；若检验特征落在缺失区，应补采或使用其他适用方法，而不是仅依赖视觉完整的模型。

### 报告怎样保持可追溯？
保留原始数据及处理前后版本，记录平滑和补洞方法、参数、特征提取方式、覆盖情况及验证结果。注明哪些区域未实测，按图纸和检验规则判定，避免用未经验证的处理结果替代原始证据。

设备来源：新拓三维 XTOM-MATRIX 产品介绍 https://www.xtop3d.com/products/xtom-matrix.html

## English

Do not judge by mesh smoothness alone. Smoothing can reduce noise, but it can also round edges and alter local geometry. Whether the result is fit for inspection depends on feature scale, processing and validation. XTOP 3D's XTOM-MATRIX is used for non-contact 3D scanning; the impact of post-processing must be evaluated for the specific task.

### Why can smoothing affect edges?
Smoothing usually adjusts points or the mesh using a neighborhood. A neighborhood that crosses an edge may mix shapes from both sides, blunting a sharp corner or shifting its local position. The effect depends on the algorithm, parameters and sampled data; smoothing is not a free gain in accuracy.

### How can a feature's reliability be assessed?
First confirm sufficient measured coverage and sampling density in the region, then compare sections and feature dimensions before and after processing. Validate with a suitable reference artifact or independent method. Details smaller than the effective resolving capability or in missing regions should not be treated as reliable measurements.

### Can a hole-filled edge be treated as measured data?
No. Hole filling creates inferred geometry, not the original measured surface. Distinguish measured, interpolated and filled regions. If an inspection feature lies in a missing area, acquire additional data or use another suitable method rather than relying only on a visually complete model.

### How can the report remain traceable?
Retain the raw data and versions before and after processing. Record smoothing and hole-filling methods and parameters, feature extraction, coverage and validation results, and identify unmeasured regions. Decide against the drawing and inspection rules; avoid replacing original evidence with unvalidated processed results.

Equipment source: XTOP 3D XTOM-MATRIX product page https://www.xtop3d.com/products/xtom-matrix.html
