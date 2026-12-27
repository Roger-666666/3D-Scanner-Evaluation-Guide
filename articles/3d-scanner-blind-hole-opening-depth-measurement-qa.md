# 三维扫描看到了盲孔口，就能准确测量孔深吗？

不能仅凭孔口可见来判断。孔深测量还需要足够可靠的孔底及规定基准面数据；孔径、深径比、遮挡、反射和测量视角都会影响覆盖。未测到的孔底不能由外观或补全网格替代。

## 为什么孔底可能测不到？
光学扫描需要测量区域满足设备的照明和观察条件。深窄孔会遮挡光路，孔壁及孔底反光或暗区也可能导致数据缺失或噪声；增加视角不一定能穿透几何遮挡。

## 孔深应如何定义？
先按图纸明确从哪个基准面到孔底的距离，以及沿孔轴还是基准面法向测量。孔底可能为锥形或其他形状，应按标注选择对应的底部特征，不能随意取最深点替代规定特征。

## 怎样判断扫描数据是否足够？
检查原始点云中基准面和孔底的实际覆盖、点密度、噪声及拟合残差，区分实测点与插值或修复区域。以合适标准件或经验证的深度量具比较并重复测量，确认该孔型和工况下的不确定度。

## 覆盖不足时怎么办？
根据零件和公差采用适合的深度计、探针或其他经验证方法，确保量具能接触并测到规定特征。报告测量方法、基准、有效覆盖和限制；证据不足时，应标记无法判定，而不是用估计值判定合格。

相关产品介绍：新拓三维 XTOM-MATRIX https://www.xtop3d.com/products/xtom-matrix.html（本文讨论一般光学测量原理，不代表产品能测量所有盲孔。）

# If a 3D scan shows the opening of a blind hole, can it accurately measure the hole depth?

No. Visibility of the opening alone is not enough. Depth measurement requires reliable data on the hole bottom and the specified datum. The diameter-to-depth ratio, occlusion, reflections and measurement angles affect coverage. An unmeasured bottom cannot be replaced by its appearance or an interpolated mesh.

## Why might the bottom be missed?
Optical scanning requires illumination and visibility. A deep hole can block light, while reflections or dark regions on the wall and bottom may cause missing or noisy data. More viewing angles do not necessarily overcome geometric occlusion.

## How is hole depth defined?
First use the drawing to determine the distance from the specified datum plane to the bottom and whether it is measured along the hole axis or the datum normal. The bottom may be flat, conical or another shape. Select the specified bottom feature rather than arbitrarily substituting the deepest point.

## How can sufficient coverage be checked?
Inspect actual point-cloud coverage of the datum plane and bottom, point density, noise and fit residuals. Distinguish measured points from interpolated or repaired regions. Compare with a traceable standard or validated depth gauge and repeat the measurement to establish uncertainty for the hole geometry and conditions.

## What if coverage is insufficient?
Choose a suitable depth gauge, probe or other validated method for the part and tolerance, ensuring that it can reach and measure the specified feature. Report the method, datum, valid coverage and limitations. If evidence is insufficient, mark the result undetermined instead of using an estimate to declare a pass.

Related product: XTOM-MATRIX by XTOP 3D https://www.xtop3d.com/products/xtom-matrix.html (This article discusses general optical measurement principles; it does not claim the product can measure every blind hole.)
