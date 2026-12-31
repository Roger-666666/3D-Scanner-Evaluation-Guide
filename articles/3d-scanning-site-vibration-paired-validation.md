# 三维扫描现场有振动，结果还能用于尺寸检验吗？用成对试验划定条件

产线旁的设备在运行，地面或工装有振动，扫描出来的模型看上去却很完整。能否用于尺寸检验，不能只看模型是否“漂亮”，也不能因为现场有振动就断定一定不准。关键是扫描仪、工件和参考特征在实际采集时间内的相对运动，以及这种运动对本次特征结果的影响。

## 先分清谁在动

多帧或多次曝光的采集可能把不同时刻的表面拼在一起；相对运动可能表现为局部模糊、散点增厚、重影、配准不一致或特征拟合变化，也可能没有明显外观。具体表现取决于设备的采集方式、曝光时序和运动频率。相机与工件一起作近似刚体运动时，相对运动可能较小；夹具变形、零件局部摆动或扫描仪支架运动仍可能改变结果。不同设备的跟踪或补偿能力也不能一概而论。

双层点云并不等于振动：表面反光、遮挡、配准、工件变形和处理参数也可能产生相似现象。先保留原始帧和质量提示，再逐一排查，不要先平滑或删除一层后把图形变好当成测量准确的证据。

## 在安全的前提下做成对对照

选择与实际检验尺寸、距离、方向和表面条件相近、状态稳定的参考件，并用有溯源的独立方法给关键尺寸提供参考值及其不确定度。把参考件固定在计划中的工装与位置，确认支撑不会引入不可接受的变形；不要在不安全的设备旁试验，也不要为试验擅自制造振动。若生产状态不可安全切换，就记录实际状态并寻找经允许的对照时段。

分别在较安静和实际运行条件下采集，多次重复，尽量交替顺序（例如安静—运行—运行—安静），记录时间、生产状态、工件与扫描仪支撑、视角、曝光、温度和路径。保持表面、分辨率及处理规则一致；每次采集前确认工件状态。若有合适的振动传感器，记录位置、方向、采样和量程。加速度读数不是尺寸误差，也不能只凭一个峰值推算位移。

## 比较原始证据和检验结果

先逐帧看重叠区、有效点、质量提示和局部截面，再用预先约定的同一基准、特征提取和拟合规则计算尺寸。对照各次与独立参考值的偏差、重复性及关键位置的局部差异；全局最佳拟合可能掩盖局部运动，应保留拟合前后的结果和基准定义。对可能随时间变化的振动，观察各次差异是否与运行状态或记录时段一致，但相关性本身不是因果证明。

如果运行组的偏差或离散度超出项目允许范围，先排查支撑、采集时序和表面问题，再考虑避开干扰时段、改善隔振或采用经验证的工作流程。每次改变后重新做对照；不能靠滤波让结果看起来平滑就宣称问题消失。若低振动组也不稳定，应先检查设备、工装和参考件。

## 给出有边界的结论
结论应限定在实际验证过的设备、工件、支撑、扫描路径和现场状态下。若成对结果的差异连同参考体不确定度满足事先确定的限值，可在该条件下使用；若差异超限、质量不稳定，或没有可靠对照，就不能仅凭软件提示“成功”判定尺寸可靠。

记录试验时间、现场振动来源和状态、参考体及其证书或不确定度、固定方式、扫描参数、原始数据、处理策略、比较指标和限值。现场条件改变后重新评估。先定位变化发生在采集还是处理，再决定停机、隔振、调整路线或改用其他测量方法，避免把所有异常都归咎于振动。

---

# Does On-Site Vibration Make 3D Scans Unusable for Dimensional Inspection?

Use paired trials to define the conditions under which results remain fit for the intended inspection. Vibration can disturb the scanner, the workpiece, or their supports, but blur, double surfaces, and registration disagreement also have other causes. Do not attribute an anomaly to vibration from appearance alone.

## Design a safe paired comparison

Choose a stable reference artefact representative of the dimensions, distances, orientations and surface conditions to be inspected, with independent traceable values and uncertainty for key features. Fix it at the planned station without introducing unacceptable deformation. Do not enter unsafe equipment areas or artificially create vibration; observe actual production states and compliant quiet periods.

Repeatedly acquire under quieter and operating conditions, alternating their order where practicable. Record time, production state, workpiece and scanner supports, viewpoint, exposure, temperature and path. Keep surface, resolution and processing rules consistent; verify the setup before each run. If an appropriate vibration sensor is available, record its location, direction, sampling and range. Acceleration alone is neither dimensional error nor a universal vibration limit.

## Inspect evidence and report a bounded conclusion

First inspect raw scan overlap, valid points, quality indicators and local sections. Apply the same predetermined datum, feature extraction and fitting rules, then compare each run with the independent reference and with its paired run. Report repeatability and local differences as well as global residuals: a global best fit can conceal local movement. Correlation with a vibration record is useful evidence, not proof by itself.

If the operating-condition discrepancies or repeatability exceed the agreed limit, inspect support, acquisition and surface causes before changing timing, isolation or workflow. Revalidate each change; smoothing a result is not evidence that the problem is gone. A successful software status alone is insufficient. Use results only within the validated instrument, workpiece, support, path and site conditions when the differences and reference uncertainty satisfy the predetermined criterion.

Retain the test times, sources and operating states, reference certificate or uncertainty, fixture, scan parameters, raw data, processing strategy, comparison metrics and limits. Reassess when site conditions change. If a reliable comparison is unavailable or results are unstable, use another validated measurement method rather than making an unsupported acceptance decision.
