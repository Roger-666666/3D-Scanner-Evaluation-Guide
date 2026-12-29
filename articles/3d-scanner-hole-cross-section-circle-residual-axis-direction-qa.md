# 三维扫描中一个孔的截面圆拟合残差很小，就能证明孔轴方向正确吗？

## 问：截面圆拟合残差很小，能证明孔轴方向正确吗？

不能。残差小只说明参与拟合的点在该截面内接近所选圆，不直接验证孔的空间轴线。一个截面最多提供局部圆心；以截面法向当作孔轴，需要截面确实垂直于真实孔轴这一前提。截面选错、只看到一小段圆弧或拟合范围受遮挡影响，都可能得到看似很小的残差，却不能证明方向正确。

## 问：为什么单个圆心不够？

空间中的一条轴线需要方向和位置。单个圆心只是一个位置，无法单独确定轴线方向。即使多个截面分别拟合出圆，也要确认截面定义、孔壁覆盖与圆心稳定性；倾斜孔与截面平面的交线并不一定是真圆，强行拟合圆可能引入偏差。

## 问：怎样检查孔轴方向更可靠？

尽可能采集不同深度、足够周向范围的有效孔壁点，清理边缘毛刺、反光噪声与明显无效点，再按测量目的拟合三维圆柱或分析多个深度的截面中心。检查拟合残差的空间分布、圆心随深度的变化，以及改变点选范围后轴线是否稳定。有效深度短或只覆盖窄弧时，轴向估计可能很敏感；残差小不等于方向不确定度小。若孔壁弯曲、锥度明显或非圆柱，应先确认轴线的定义和拟合模型是否适用。

## 问：如何判断方向是否合格？

按图纸和检验方案建立规定基准，把拟合轴线与基准方向比较，并按指定的角度、位置或几何公差要求评价。记录孔壁覆盖、有效深度、拟合方法和测量不确定度；必要时用独立方法复测。截面圆残差可作为局部拟合质量的线索，不能替代孔轴方向的基准比较和合格判定。

相关产品介绍：[新拓三维 XTOM-MATRIX](https://www.xtop3d.com/products/xtom-matrix.html)。本文讨论一般测量原则，不代表产品具备特定孔轴拟合或评价功能。

# Does a small circular-fit residual in one hole cross-section prove that the hole axis direction is correct?

## Does a small residual prove the axis direction?

No. A small residual only says that the selected points lie close to the fitted circle within that section; it does not directly validate the spatial axis. Using the section normal as the axis assumes that the section is perpendicular to the true axis. A misplaced section, a short visible arc or occlusion can still produce a small residual without proving the direction.

## Why is one circle center not enough?

A spatial axis needs both position and direction. One center supplies a location, not a unique direction. Even with circles fitted at several depths, check section definitions, wall coverage and center stability. An oblique plane need not intersect a cylindrical hole in a true circle; forcing a circle fit may introduce bias.

## How can the axis be checked more reliably?

Capture valid wall points at different depths and over as much of the circumference as practical. Remove burrs and obvious invalid or reflection-noise points, then fit a 3D cylinder or analyze centers at multiple depths as appropriate. Check the spatial residual pattern, center changes and axis sensitivity to the selected region. Short depth or narrow arc coverage can make the estimate unstable despite a small residual. If the wall is bent, tapered or non-cylindrical, first define the axis and a suitable model.

## How is conformity assessed?

Establish the specified datums from the drawing and inspection plan, compare the fitted axis with the datum direction, and assess the specified angle, position or geometric tolerance. Record coverage, effective depth, fit method and measurement uncertainty; repeat with an independent method if needed. A circle residual is a local fit-quality clue, not a substitute for datum comparison and conformity assessment.

Related product information: [XTOM-MATRIX](https://www.xtop3d.com/products/xtom-matrix.html). This article discusses general measurement principles and does not claim specific hole-axis fitting or evaluation features for the product.
