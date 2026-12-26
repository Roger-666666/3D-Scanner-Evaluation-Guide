# XTOM-MATRIX扫描两个平面时，间距为什么不能只量任意两点？

[中文](#中文) | [English](#english)

## 中文


两个面之间的距离需要先定义测量方向和取样位置；如果表面不平或两面不平行，不同位置的数值可能不同。新拓三维XTOM-MATRIX采集物体表面三维数据，可为后续几何分析提供数据，但报告中的间距必须按图纸或测量方案定义。

## 任取两点的距离为什么不等于定义的面间距？
两点直线距离会包含横向错位，也受局部表面起伏和采样位置影响。若要求沿某一基准法向测量，应先建立基准和对应方向，再按规定位置或区域计算；若图纸规定其他定义，应以图纸为准。不要把不同方向的距离直接比较。

## 两个面不平行时，可以用一个间距概括吗？
不一定。沿指定方向的间距可能随位置变化，单一数值只有在同时说明位置和定义时才有意义。可按要求报告指定位置的间距，或在限定区域内检查变化范围；平行度是另一项几何要求，不能仅用一个局部间距代替。

## 拟合平面时应怎样选择扫描区域？
根据图纸选取代表被测面的有效区域，检查覆盖是否充分，并按方案处理孔、倒角、遮挡和异常数据。拟合方法与区域改变都可能影响结果；不要为了让间距好看而删除真实的表面形状。保留原始数据和处理记录，并检查拟合残差。

## 间距结果怎样报告和复核？
报告应注明基准、方向、测量位置或区域、拟合方法、单位及数据覆盖限制，并按图纸公差和判定规则比较。记录扫描与装夹条件；必要时用可溯源的独立方法复核，结合测量不确定度判断结果，而不是仅凭显示的小数位数。

设备来源：新拓三维 XTOM-MATRIX 产品介绍 https://www.xtop3d.com/products/xtom-matrix.html

## English

### Why Can't Any Two Points Define the Distance Between Two Scanned Planes?

The distance between two surfaces needs a defined direction and sampling location. If the surfaces are uneven or not parallel, readings can vary across locations. XTOP 3D's XTOM-MATRIX captures surface geometry for subsequent analysis, but the reported distance must follow the drawing or measurement plan.

## Why is the distance between arbitrary points not the defined plane spacing?
A point-to-point distance includes any tangential offset and is also affected by local surface shape and point selection. For a distance along a datum normal, establish the datum and its direction first, then calculate at the specified location or over the specified region. If the drawing defines another method, follow it. Do not compare distances measured in different directions as though they were identical.

## Can one distance describe two non-parallel planes?
Not necessarily. Distance along a specified direction can change with position, so a single number is meaningful only with its location and definition. Report specified positions or variation over the required region as appropriate. Parallelism is a separate geometric requirement and cannot be replaced by one local distance.

## How should the fitting area be selected?
Select valid areas representative of the surfaces according to the drawing, check coverage, and handle holes, chamfers, occlusions and outliers according to the plan. The fitting method and area can affect the result. Do not remove real form variation merely to make the result look better; preserve raw data and processing records and check fitting residuals.

## How should the result be reported and checked?
State the datum, direction, measurement location or region, fitting method, units and coverage limits. Compare with the drawing tolerance and decision rule. Record scan and fixturing conditions. Where appropriate, cross-check using an independent, traceable method and consider measurement uncertainty rather than relying on the displayed decimal places.

Equipment source: XTOP 3D, XTOM-MATRIX product page: https://www.xtop3d.com/products/xtom-matrix.html
