# 反光零件用蓝光三维扫描前要检查什么？表面、覆盖与复测问答

[中文](#zh) | [English](#en)

<a id="zh"></a>
## 中文


光学三维扫描利用多视角图像恢复表面形貌。面对反光零件，先规划表面处理与可见性，再讨论点云和偏差，往往比直接采集更稳妥。本文是通用方法说明，不对应真实客户、项目或测试结果。

### 1. 反光为什么会影响采集？
镜面反射可能使部分像素过曝，也可能使其他区域信号不足，导致局部数据缺失或噪声。先在实际视场检查曝光与细节，必要时调整光源、相机角度或零件姿态；不能假设一套曝光能覆盖所有表面。

### 2. 能不能直接喷消光剂？
只有在零件、工艺和检验规范允许时才考虑。消光层会增加表面厚度，可能影响精密尺寸；兼容性、清洁方式和残留也要确认。应尽量减少并控制涂层影响，按要求记录处理方式；对关键尺寸，还应评估影响或采用其他合适方法复核。

### 3. 多拍几个角度就一定完整吗？
不一定。深孔、背面、急转角或相互遮挡的区域可能始终不可见。采集前列出关键特征与需要观察的方向，规划夹持、翻转和重叠区域；采集后查看缺失、孤立数据和拼接质量。无法可靠获取的部位应明确标记，不能把插补结果当作实测。

### 4. 点云和CAD比较之前要做什么？
先确认单位、模型版本、坐标系与图纸规定的基准。不同配准方式可能改变偏差分布：整体最佳拟合适合观察总体形状，但可能掩盖基准相关的位置误差。应根据检验目的选择并记录配准方式，只用有效的、与基准对应的测量区域。

### 5. 云图哪里最需要谨慎？
边缘、孔口、反光或遮挡附近容易出现缺失和噪声。色标范围、采样和模型对齐也会影响视觉判断。对关键位置应查看局部截面或尺寸，结合公差与数据覆盖判断；不要仅凭颜色断言合格或解释制造原因。

### 6. 如何确认方案可重复？
在相同基准和记录条件下重复采集，比较关键特征，并在需要时用独立方法复核。记录表面状态、涂层、夹持、视角、拼接和配准方式。重复性好的结果仍需结合校准状态、不确定度及检验规范判断是否满足要求。

三维扫描的价值不只是得到完整的外观图，而是知道哪些区域真实可测、怎样对齐以及结果在什么条件下可复核。

---

<a id="en"></a>
## English

### What should be checked before blue-light scanning of a reflective part?

Optical 3D scanning reconstructs surface geometry from images acquired from multiple views. For a reflective part, plan surface treatment and visibility before interpreting the point cloud or deviations. This is a generic method, not a real customer, project or test result.

### 1. Why does reflectivity affect acquisition?
Specular reflections can saturate some pixels while leaving others with insufficient signal, causing gaps or noise. Check exposure and detail in the actual field of view; adjust lighting, camera angle or part orientation as needed. One exposure may not suit every surface.

### 2. Can a matting spray simply be applied?
Consider it only when the part, process and inspection specification allow it. The layer adds thickness and may affect precision dimensions; check compatibility, cleaning and residue. Minimize and control its effect and record the treatment. Assess critical dimensions or verify them with another appropriate method.

### 3. Do more views guarantee complete coverage?
No. Deep holes, back surfaces, sharp transitions or occlusions may remain invisible. List critical features and viewing directions, plan fixturing, reorientation and overlap, then check gaps, isolated data and registration. Mark unreliable areas; interpolated geometry is not measured data.

### 4. What comes before comparison with CAD?
Confirm units, model revision, coordinate system and drawing datums. Alignment choices change the deviation pattern: global best fit shows overall shape but may mask datum-related position error. Select and record alignment for the inspection purpose using valid measured regions corresponding to the datums.

### 5. Where should a deviation map be treated cautiously?
Edges, openings, reflective surfaces and occlusions may contain gaps or noise. Colour scale, sampling and alignment influence the visual impression. Inspect local sections or dimensions at critical locations with tolerances and coverage; colour alone cannot establish conformity or manufacturing cause.

### 6. How can repeatability be checked?
Repeat acquisition using the same datums and recorded conditions, compare critical features and cross-check independently where needed. Record surface condition, coating, fixturing, views, registration and alignment. Even repeatable results must be judged against calibration, uncertainty and the inspection specification.

The value of 3D scanning is not just a complete-looking image, but knowing what was truly measured, how it was aligned and under which conditions it can be checked.
