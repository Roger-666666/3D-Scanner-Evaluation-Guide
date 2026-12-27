# XTOM-MATRIX只扫描工件外表面，能直接得到壁厚吗？

通常不能。壁厚涉及内外两个边界，仅有外表面几何无法确定不可见的内表面。新拓三维XTOM-MATRIX用于非接触采集可见表面形状；是否能计算特定位置的厚度，取决于两侧数据是否可获得及厚度定义。

### 为什么外形尺寸不能唯一确定壁厚？
相同外形可以对应不同的内部空腔或壁面位置。即使外径相同，内径和局部厚度也可能不同。未看到的内表面不能从外表面数据直接推断为实测值。

### 两侧都可见时，如何解释厚度？
先按检验要求定义测量位置和方向：法向距离、截面内距离或最短距离可能不同。两侧数据需要处于一致坐标并覆盖目标区域；对应关系、拟合及噪声都会影响结果，不能随意选两点相减。

### 内部不可见时怎样获得补充信息？
根据材料、结构和检验要求，可考虑适当的独立测厚或内部成像方法，并核实其适用范围和不确定度。可视扫描与其他方法提供的信息不同；补洞、建模假设或名义壁厚不能冒充内部实测。

### 结果应如何记录？
记录内外表面的可见范围、配准方法、厚度方向和位置定义、数据处理、缺失区域及验证方式。对无法评估的区域明确标注；是否合格应依据图纸与检验规则，而不是外形完整程度。

设备来源：新拓三维 XTOM-MATRIX 产品介绍 https://www.xtop3d.com/products/xtom-matrix.html

## Can XTOM-MATRIX directly determine wall thickness from an exterior-only scan?

Usually not. Wall thickness involves both inner and outer boundaries. Exterior geometry alone cannot determine an unseen inner surface. XTOP's XTOM-MATRIX captures visible surface geometry without contact. Whether a thickness at a specified location can be calculated depends on the availability of data from both sides and the definition of thickness.

### Why does the outer shape not uniquely determine the inner surface?
The same exterior can correspond to different internal cavities or inner-surface positions. Even with the same outside diameter, the inside diameter and local thickness may differ. Do not treat an inner surface inferred from external data as a measured result.

### If both sides are visible, how should thickness be calculated?
First define the measurement location and direction in the inspection requirements. Normal distance, section distance and minimum distance may differ. Both datasets must be aligned in one coordinate system and cover the target region. Correspondence and fitting residuals affect the result; do not subtract arbitrary points.

### What if the inner surface is inaccessible?
Depending on the material, structure and inspection requirements, consider a suitable independent thickness measurement or internal imaging method and verify its applicability and uncertainty. Optical scanning and other methods provide different information; do not pass off a model assumption as an internal measurement.

### What should the result record?
Record visible coverage of both surfaces, alignment method, thickness direction and location definition, data processing, missing areas and validation method. Mark areas that cannot be assessed. Decide conformity against the drawing and inspection rules, not from the exterior profile alone.

Equipment source: XTOP XTOM-MATRIX product introduction: https://www.xtop3d.com/products/xtom-matrix.html
