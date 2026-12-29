# 三维扫描缺失的一侧，可以直接用另一侧镜像补齐并判定合格吗？

[中文](#中文) | [English](#english)

## 中文

不能。镜像补齐是基于对称假设的建模推断，可以用于展示或经批准的设计参考；缺失一侧并没有因此被测量。不能用补齐网格直接证明该侧尺寸、形位或功能合格。

## 为什么设计对称不等于实物两侧完全相同？

图纸的名义对称并不消除加工、焊接、变形、磨损或装配造成的两侧差异，也可能存在只在一侧出现的孔、缺口或其他特征。镜像会把已测一侧的误差复制过去，不能揭示缺失一侧自己的偏差。先核对图纸和实际结构中的非对称要求。

## 镜像平面选错会有什么影响？

应按图纸基准和坐标系建立、记录镜像平面的依据，而不是只凭外观随意拟合。平面沿法向平移一个量，同一点的镜像位置会移动该量的两倍；平面角度误差的影响也随位置而变化。可用独立实测的对应区域检验假设，但局部吻合不能证明缺失区域真实对称。基准不足时应说明限制。

## 镜像结果可以用在哪些场景？

在用途允许、对称假设有依据且得到适当批准时，可用于展示或逆向设计参考；非对称特征应单独处理。涉及关键尺寸、配合或功能的区域，应优先补扫，或按检验规范采用适当的独立方法测量。不能把镜像数据当作实测数据参与未经限定的合格判定。

## 如何区分和报告镜像区域？

保留原始扫描及未填补版本，标记实测、缺失和镜像推断区域。记录数据来源、基准与镜像平面、变换、验证方法、非对称特征和适用范围；对无法独立核实的项目注明未评定。可视化上连续的表面，不等于完整可靠的测量。

相关产品介绍：[新拓三维 XTOM-MATRIX](https://www.xtop3d.com/products/xtom-matrix.html)。本文讨论一般三维测量与建模原则，不代表产品具备特定镜像补齐或自动判定功能。

## English

### Can a missing side of a 3D scan be mirrored from the other side and accepted as conforming?

No. Mirror fill is a modeling inference based on assumed symmetry; it can serve visualization or approved design reference, but the missing side has not thereby been measured. A filled mesh cannot directly prove that side's dimensions, geometry or function conform.

### Why doesn't nominal symmetry make both sides identical?

Nominal symmetry on the drawing does not eliminate differences from machining, welding, deformation, wear or assembly. Holes, notches or other features may occur on only one side. Mirroring copies errors from the measured side and cannot reveal deviations on the missing side. Check the drawing and actual structure for asymmetric requirements.

### What happens if the mirror plane is wrong?

Establish and document the mirror plane from the drawing datums and coordinate system, not by appearance alone. Moving a plane along its normal shifts the reflected position of a fixed point by twice that amount; angular error also has position-dependent effects. Independently measured corresponding areas can test the assumption, but local agreement does not prove symmetry in the missing region. State limitations when datums are inadequate.

### Where can mirror-filled results be used?

Where the purpose permits, the symmetry assumption is justified and appropriate approval is obtained, mirror fill can support visualization or reverse-design reference. Handle asymmetric features separately. For critical dimensions, fits or function, rescan where possible or use a suitable independent measurement method under the inspection procedure. Do not treat inferred data as measured data for an unrestricted acceptance decision.

### How should mirror-filled areas be distinguished and reported?

Retain the raw scan and an unfilled version, and label measured, missing and mirror-inferred regions. Record the data source, datums and mirror plane, transformation, validation method, asymmetric features and intended scope. Mark items that cannot be independently verified as not evaluated. A visually continuous surface is not necessarily a complete, reliable measurement.

Related product: [XTOM-MATRIX](https://www.xtop3d.com/products/xtom-matrix.html). This article discusses general measurement and modeling principles; it does not claim specific mirror-fill or automatic acceptance capabilities for the product.
