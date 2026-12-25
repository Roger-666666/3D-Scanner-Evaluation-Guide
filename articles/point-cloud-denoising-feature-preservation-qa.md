# 点云去噪与细节保留 / Point Cloud Denoising and Feature Preservation

[中文](#中文) | [English](#english)

## 中文

三维扫描后，点云表面有毛刺或零散点，并不意味着全部数据都应立即“磨平”。处理前先判断干扰来源，再结合测量目标选择方法，并保留原始数据供复核。下面用六个问题梳理常见做法。

## 1. 噪声、离群点和真实细节有什么区别？

噪声通常表现为点在真实表面附近的随机波动；离群点可能远离主体或形成孤立簇。薄边、孔缘、纹理和小凸起也可能点数少，却是真实几何。不要只凭“稀疏”就删除：结合多视角、原始图像和零件结构判断，必要时重新扫描确认。

## 2. 为什么应先检查采集条件？

反光、暗色、透明或遮挡表面可能造成信号不足或误匹配；运动、振动、景深和曝光不合适也会影响质量。先检查工作距离、视角、曝光、标定状态及拼接结果，在允许的条件下改善表面和环境，再补扫问题区域。后处理无法可靠恢复从未采到的几何。

## 3. 滤波有哪些思路？

可先按距离、邻域点数或统计分布识别明显离群点，再按任务需要对局部表面做适度平滑。不同算法的邻域尺度和阈值会改变结果；点密度不均时，同一参数未必适合全区域。先在代表性区域试做，查看被删除的点和残差，不要把默认参数当成通用标准。

## 4. 怎样避免滤掉边缘和小特征？

将孔缘、薄壁、台阶和曲率变化较大的区域单独检查。邻域过大或平滑过强可能圆化边缘、移动表面或抹掉细节；高密度重采样也不会凭空提高真实分辨能力。尽量使用与特征尺度相称的处理范围，必要时分区处理，并与原始点云叠加比较。

## 5. 处理后如何判断是否可用？

对比处理前后的点数、表面形态及关键截面，检查边界、孔径、平面或曲面拟合是否发生有意义的变化。用独立参考或重复采集评估一致性，并留意对齐方式会影响偏差。表面更光滑不等于测量更准确；验收应依据任务要求，而不是视觉效果。

## 6. 报告中应记录什么？

保留原始点云和处理后的版本，记录采集状态、坐标与单位、使用的滤波或重采样方法、参数、处理区域及删除比例。注明补扫、拼接和人工编辑，并说明无法确认或缺失的区域。这样当结果变化时，能够追溯原因并重新处理。

总结：先改进采集，再谨慎过滤，最后以原始数据、关键尺寸和独立参考复核。本文是通用思路，具体方法和参数应按设备、材料与测量目的验证。

## English

Burrs and isolated points in a 3D scan do not mean that the entire cloud should be smoothed. Identify the source of interference, choose a method for the measurement goal, and retain the raw data for review.

### 1. How do noise, outliers and real detail differ?

Noise is random variation near the surface; outliers may be isolated or far from the object. Sparse thin edges, hole rims, texture or small protrusions can still be real. Check multiple views, source images and geometry, and rescan when needed rather than deleting points solely because they are sparse.

### 2. Why check acquisition first?

Reflective, dark, transparent or occluded surfaces can cause weak signals or mismatches. Motion, vibration, exposure and depth of field matter too. Check distance, view, exposure, calibration and registration; improve conditions where allowed and rescan. Processing cannot reliably recover geometry never captured.

### 3. What filtering approaches are useful?

Identify obvious outliers by distance, neighborhood counts or statistics, then smooth locally only as needed. Neighborhood scale and thresholds change results; uneven density makes one setting unsuitable everywhere. Test representative areas and inspect removed points and residuals. Defaults are not universal.

### 4. How can edges and details be protected?

Excessive smoothing can round edges, shift surfaces or erase thin features. Use the smallest suitable neighborhood and separate treatment for critical regions where needed. Compare sections and dimensions against the raw cloud, especially around holes and sharp edges.

### 5. How is the result checked?

Compare raw and processed data in the same coordinate system using sections, point density, retained features and key dimensions. Inspect residuals and removed points; independently verify important features where possible. A smoother appearance alone does not prove greater accuracy.

### 6. What should be recorded?

Preserve raw and processed versions, acquisition and calibration conditions, software version, filter methods and parameters, affected regions and checks. Note rescans, repairs and areas of uncertainty. This makes the result traceable and reproducible rather than hiding processing decisions.
