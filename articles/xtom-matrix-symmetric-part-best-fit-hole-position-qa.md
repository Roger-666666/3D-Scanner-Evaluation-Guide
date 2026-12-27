# XTOM-MATRIX扫描对称件后，整体最佳拟合很小就能确认孔位正确吗？

[中文](#中文) | [English](#english)

## 中文

不能。整体残差主要反映所选区域的拟合效果，不等于每个孔相对图纸基准的位置合格；对称形状还可能产生多个相似配准解。新拓三维XTOM-MATRIX用于非接触三维扫描，孔位检验需要正确识别特征并建立基准。

### 为什么对称件容易出现配准歧义？
重复或对称表面在多个旋转位置可能相似，算法可能得到残差接近但方向或孔编号不同的解。应利用经确认的非对称特征、标识或约束消除歧义，并检查配准方向。

### 整体最佳拟合为什么可能掩盖局部偏差？
最佳拟合会在参与区域之间折中分配偏差，大面积表面可能主导结果；均方残差小不排除单个孔超差。是否采用此对齐方式应由检验目的决定，不能代替图纸基准。

### 孔位检验需要哪些前提？
按图纸建立基准体系并确认孔编号和对应关系，检查孔壁或边缘覆盖是否足以提取特征。拟合区域、孔形和遮挡会影响中心或轴线；数据不足时应补测或用独立方法核验。

### 报告应包含什么？
记录对齐方式与参与区域、基准和方向、孔编号、特征提取方式、覆盖情况、位置结果及公差规则。整体残差可作为辅助质量信息，但应与逐孔结果分开表达。

设备来源：新拓三维 XTOM-MATRIX 产品介绍 https://www.xtop3d.com/products/xtom-matrix.html

## English

No. The overall residual mainly describes the fit over the selected regions; it does not prove that every hole is correctly positioned relative to the drawing datums. Symmetry can produce several similar alignments. XTOP 3D XTOM-MATRIX supports non-contact 3D scanning; hole inspection requires correct feature identification and datum establishment.

### Why can a symmetric part produce an ambiguous alignment?
Repeated or symmetric surfaces can look similar at several rotations. The algorithm may converge to a different orientation or hole numbering. Use confirmed asymmetric features, marks or constraints to resolve the ambiguity, and check the alignment direction.

### Why can a small overall fit hide local errors?
Best fit distributes deviations over the participating regions, and large surfaces can dominate the result. A low mean residual does not rule out an individual hole exceeding tolerance. The alignment should follow the inspection purpose and cannot replace the drawing datums.

### What should be checked for hole position?
Establish datums according to the drawing and confirm hole numbering and correspondence. Check that the hole wall and edges provide enough data for feature extraction. The fitting region, hole form and occlusion affect the estimated center or axis; supplement the scan or use an independent method if coverage is insufficient.

### What should the report include?
Record the alignment method and regions, datums and directions, hole numbers, feature extraction, coverage, position results and applicable tolerances. The overall residual is supplementary quality information; report each hole result separately.

Equipment source: XTOP 3D XTOM-MATRIX product page https://www.xtop3d.com/products/xtom-matrix.html
