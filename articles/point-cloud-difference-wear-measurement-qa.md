# 三维扫描前后两次点云相减，就能直接得到零件的磨损量吗？

不能直接把所有表面差异都归为磨损。测量状态、配准误差、清洁程度和覆盖范围都会影响比较；变形、腐蚀或附着物也可能改变表面。需要定义磨损指标并验证测量方法。

## 两次数据如何建立可比基准？
尽量使用两次均稳定且未受磨损影响的基准特征，按检验计划对齐，并检查基准区域的残差。若用整个待比较表面最佳拟合，真实的局部变化可能被部分抵消或重新分布。

## 表面差值等于材料损失吗？
不一定。法向距离反映的是对齐后的几何差异，可能包含变形、沉积、腐蚀和测量噪声。若估算材料损失体积，还需定义边界、方向和积分方法，处理缺测区，并说明假设与不确定度。

## 采集时应控制哪些条件？
保持可比的支撑和温度条件，按一致的方法清洁表面并记录处理；检查两次目标区域的覆盖、点密度和质量。缺测、反光或遮挡区域不应被自动填补后当成实际磨损数据。

## 如何判断变化是否可信？
对未变化样品重复扫描和配准以评估重复性，用适当的独立量具或标准样件核验关键位置；比较差异与不确定度。报告基准、覆盖、算法及处理版本，小于方法可分辨范围的变化不要作确定结论。

相关产品介绍：新拓三维 XTOM-MATRIX https://www.xtop3d.com/products/xtom-matrix.html（本文讨论一般扫描比较方法，不代表该产品具备特定磨损量计算功能或精度。）

# Can subtracting two 3D scans directly measure a part's wear?

Not directly. Differences can also reflect the measurement state, registration error, cleaning and coverage, as well as deformation, corrosion or deposits. Define the wear metric and validate the measurement method.

## How can the two datasets share a comparable reference?
Use datum features present in both scans and unaffected by wear where possible. Align according to the design or fixture, then check residuals in the reference region. Aligning over the entire changed region can reduce apparent differences and obscure real wear.

## Does surface difference equal material loss?
Not necessarily. Normal or nearest-point distances describe geometric differences that may include deformation, deposits, corrosion and measurement noise. Estimating lost volume also requires a defined boundary, direction and integration method, treatment of missing areas, and disclosure of assumptions and uncertainty.

## What should be controlled during acquisition?
Keep support and temperature conditions comparable, clean consistently and record surface treatment. Check coverage of the target region in both scans, especially edges and recesses. Missing data or reflective areas should not be interpreted as wear.

## How can the change be judged reliable?
Repeat scans of an unchanged sample to assess repeatability, and compare the measured change with the method's uncertainty. Report the reference, overlap and processing choices. Changes below the method's resolving capability should not be treated as definitive.

Related product: [XTOM-MATRIX](https://www.xtop3d.com/products/xtom-matrix.html). The comparison principles are general and do not represent a product-specific wear measurement or accuracy claim.
