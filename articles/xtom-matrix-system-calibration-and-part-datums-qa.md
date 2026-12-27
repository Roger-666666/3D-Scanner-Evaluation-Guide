# XTOM-MATRIX扫描前完成系统校准，就不需要定义工件基准了吗？

不能。系统校准与工件基准解决不同问题：前者关系到测量系统的几何状态，后者定义如何按图纸比较工件特征。新拓三维XTOM-MATRIX用于非接触采集物体形状；要得到可解释的检验结果，两者都应按相应流程处理。

### 系统校准主要解决什么？
校准用于建立或检查系统的测量关系，具体步骤、频率和条件应遵循设备说明及实验室程序。校准完成并不等于当前工件所有表面都可见，也不自动保证每个尺寸判定正确。

### 工件基准与扫描坐标有什么关系？
扫描结果最初处于某个测量坐标系；图纸基准指明工件特征之间的功能性参照。按检验计划建立基准并进行坐标转换后，才能在一致的定义下比较位置或方向。任意最佳拟合可能改变偏差分布，不能默认替代图纸要求。

### 校准后为什么还要做测量检查？
实际测量还受视野、表面、支撑、拼接和环境影响。可按质量程序使用适当的已知参考或独立方法检查测量表现，并关注与目标尺寸相近的条件。参考检查通过也有范围限制，不应推断所有特征均满足公差。

### 报告中应记录哪些信息？
记录设备状态、校准或检查依据、测量环境、工件支撑、覆盖范围、基准特征、对齐方式以及判定规则。保留原始数据和不确定度或限制说明；遇到基准区域缺失时，应补充测量或说明影响，不能用想象的面替代。

设备来源：新拓三维 XTOM-MATRIX 产品介绍 https://www.xtop3d.com/products/xtom-matrix.html

# Does System Calibration Before XTOM-MATRIX Scanning Eliminate the Need for Part Datums?

No. System calibration and part datums address different questions. Calibration concerns the measurement system's state; datums define how the part is referenced for inspection. XTOM-MATRIX acquires surface geometry, which still needs appropriate alignment and interpretation.

## What does system calibration address?
Calibration checks or establishes the measurement system's geometric relationships and measurement state according to the prescribed procedure. Completing it does not automatically verify every dimension on the part, nor does it define the inspection datum.

## How do part datums relate to scan coordinates?
Scan data initially has a measurement coordinate system. Use the drawing or inspection plan to establish the part coordinate system from the specified datums and alignment. Results depend on that definition; do not replace the specified datum scheme with an arbitrary alignment.

## Why check repeatability after calibration?
Setup, support, environment and operating conditions can still affect results. Check under appropriate conditions using a suitable reference or repeat measurement, and investigate changes. A calibration check alone does not make every source of uncertainty zero.

## What should the report record?
Record the calibration or check status, measurement conditions, part support, datum features, alignment method and judgment rule. Retain relevant check data and explain uncertainty or limitations where needed so the results can be reproduced and compared.

Equipment source: XTOP 3D, XTOM-MATRIX product page https://www.xtop3d.com/products/xtom-matrix.html
