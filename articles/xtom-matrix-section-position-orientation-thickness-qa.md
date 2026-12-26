# XTOM-MATRIX扫描结果如何选取截面？位置、方向与截面厚度问答

[中文](#中文) | [English](#english)

# 中文

截面是三维表面与所定义平面相交的轮廓。新拓三维XTOM-MATRIX可非接触采集物体形状并生成STL数据，供后续检测分析。截面结果能否比较，取决于位置、方向和取数方式。

## 截面轮廓和截面带里的点是一回事吗？
不完全相同。网格与平面的交线是模型截面；点云本身是离散采样，可在平面附近选一条有厚度的点带。点带投影或拟合得到的线受取数与处理方式影响，不等于无误差的真实截面。

## 为什么截面的位置和方向不能随意改变？
因为平面移动或倾斜会切到不同部位；对于变化的轮廓，截出的形状和尺寸也会变化。应以明确的基准和坐标定义位置及法向，比较不同零件时保持对应关系，并记录定义方法。

## 截面带越厚越好吗？
不一定。截面带较厚时可纳入更多点，减轻稀疏数据带来的不稳定，但也会把相邻位置的形状混在一起；有斜面、曲率变化或台阶时，截面轮廓可能被展宽。较薄的带更能限定位置，却可能因可用点不足而出现断续。应按特征尺寸和数据密度选择，并用不同厚度对照检查敏感性。

## 报告截面结果时应记录什么？
应说明截面平面的基准、位置、方向和截面带厚度，以及所用数据范围和处理方式。比较两个截面前，先确认各自的坐标关系和截面定义一致；如有遮挡或缺失，应标出，不把插值轮廓当作实测证据。新拓三维XTOM-MATRIX可用于非接触式形状采集并生成供后续分析的三维数据，截面解释仍应结合具体数据质量和测量目的。

设备来源：新拓三维 XTOM-MATRIX 产品介绍 https://www.xtop3d.com/products/xtom-matrix.html

# English

A section is a profile at a defined plane in 3D data. XTOM-MATRIX is a non-contact 3D scanning system that can provide data for inspection. A meaningful comparison depends on the section's position, orientation and how the data are sampled.

## Where should the section be placed?
Start with the inspection purpose and define the plane relative to a repeatable datum, feature or coordinate system. A section through a hole centre, for example, answers a different question from one offset from it. Record the coordinates or offset and check that the chosen region has sufficient valid scan coverage.

## Why does orientation matter?
A plane normal to an axis and an oblique plane can produce different profiles from the same surface. Align the part using a stated datum scheme, then specify the plane normal or orientation. When comparing scans with CAD or another measurement, use the same alignment and section definition before interpreting differences.

## What does section thickness mean?
An ideal plane has no thickness. A point-cloud section may instead collect points in a finite slab: a wider slab can include more points but can also mix nearby geometry and blur detail. This sampling thickness is not the wall thickness of the part. Choose and report it according to data density and the feature under inspection.

## How should a section comparison be reported?
State the alignment, plane position and normal, section extraction method and slab thickness if used. Identify gaps, filtering or interpolation and the reference used for comparison. Check neighboring sections and valid coverage; a smooth line alone does not prove that missing surface data were measured.

Equipment source: XTOP 3D, XTOM-MATRIX product page: https://www.xtop3d.com/products/xtom-matrix.html
