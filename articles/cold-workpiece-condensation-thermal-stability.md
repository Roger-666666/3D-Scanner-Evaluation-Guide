# 冷工件搬进暖车间后能马上扫描吗？把凝露与温度稳定分开验证

冬天，冷工件从仓库搬进温暖潮湿的车间，表面可能起雾或形成水膜。扫描画面看起来正常，并不代表测到的是规定的表面，也不代表工件已经达到稳定温度。先分别判断表面状态、工件温度和扫描系统状态，再决定这次数据是否可用于尺寸检验。

## 1. 先定义要测的表面，观察凝露风险

确认图纸或检验协议要求的是裸基材、涂层还是当前状态；水膜不是可以默认忽略的被测表面。记录工件从何处搬来、到场时间、环境温湿度和工件多个代表位置的表面温度。将表面温度与由当地温湿度得到的露点比较：接近或低于露点时有凝露风险，读数和位置也有不确定度。露点判断不能代替检查隐藏面、孔内和接触位置。

如果镜头、标定板或设备上可见凝露，暂停使用，按设备厂商的环境与干燥要求处理；不要用未经批准的热风或溶剂。对工件的擦拭、干燥或清洁也应得到工艺许可，并记录方法，避免改变涂层或功能表面。外观看着干燥只是下一步检查的起点，不是温度稳定的证明。

## 2. 干了不等于尺寸稳定

工件升温可能改变真实尺寸，厚薄不均、受约束或温差不均还可能改变形状。按检验要求选取测温位置，跟踪工件和环境随时间的变化；在规定参考温度及允许温差内，连续读数和关键尺寸不再出现超过任务允许范围的趋势，才考虑开始正式采集。稳定时间不能套用统一分钟数，大件和薄壁件的响应也可能不同。

示例：若一根可近似自由均匀膨胀的钢件长度为500 mm，线膨胀系数假定为12×10⁻⁶/K，温差5 K对应的长度变化量约为0.030 mm。这只是量级估算，不是对任意零件的自动修正值；材料、温度分布、约束和参考温度都要核实。

## 3. 用可追溯对照区分系统与工件

在设备已满足厂商工作条件后，用温度稳定、表面合适的参考体检查扫描系统；参考值应可追溯且适合相关尺寸范围。再以相同基准、路径、曝光和处理参数多次采集工件，并记录各时刻温度、表面状态、关键尺寸和原始数据。必要时在对应时间、位置用独立方法测量，确认测量定义一致。

若参考体读数稳定而工件尺寸与温度共同变化，可能是真实热响应；若参考体也漂移，应检查设备、环境与处理链。两者都不排除表面水膜、支撑变化或配准误差：查看原始图像、缺点、亮斑和局部残差，不能只凭一张彩色偏差图归因。对照尽量只改变一个因素；不要为了验证而在未经许可的工件上人为制造凝露。

## 4. 报告条件和不能判定的范围

报告应包含被测表面定义、到场与稳定时间、温湿度及测温位置、露点风险、表面处理、设备状态、参考体结果、重复测量与独立复核、不确定度及采用的判定规则。未稳定、未覆盖或表面状态无法确认的区域应标为待复测，不能通过补洞或平滑把它变成合格证据。现场节省等待时间的办法是提前计划环境适应，而不是把“看起来干了”当作完整验收。

---

# Can a Cold Workpiece Be Scanned Immediately in a Warm Workshop?

A cold part brought from storage into warm, humid air may fog or develop a water film. A normal-looking scan does not prove that the specified surface was measured or that the part is thermally stable. Assess surface condition, part temperature and scanner condition separately before using the data for dimensional inspection.

## 1. Define the surface and assess condensation

Confirm whether the drawing or agreement specifies bare substrate, coating or the current surface state. Do not assume a water film is negligible. Record origin, arrival time, ambient temperature and humidity, and surface temperature at representative locations. Compare the latter with the local dew point: near or below it there is a condensation risk, with uncertainty in readings and location. This does not replace checking hidden faces, bores and contact areas.

If condensation is visible on lenses, calibration artefacts or equipment, stop and follow the manufacturer's environment and drying instructions. Avoid unapproved hot air or solvents. Obtain process approval for wiping, drying or cleaning the part and record the method so the coating or functional surface is not altered. A dry appearance starts the next check; it does not prove thermal stability.

## 2. Verify thermal stability rather than waiting for a fixed time

Confirm the allowed temperature range and stabilization criteria from the measurement plan and equipment specifications. Track ambient and part temperatures at representative accessible locations, especially thick and thin regions. A single surface reading cannot establish the temperature throughout a large part. Allow the part to equilibrate under controlled conditions and check the trend over time; do not assume that a fixed waiting period fits every material, geometry or temperature difference.

Thermal expansion can be significant relative to the tolerance. For illustration, a one-metre steel length with an expansion coefficient of about 12 × 10⁻⁶/°C changes by roughly 0.12 mm for a 10 °C change. This is an estimate, not a correction for a complex part. If compensation is permitted, use the specified material, reference temperature and validated method; record the actual temperatures and do not compensate away an unknown gradient.

## 3. Use paired checks under the intended conditions

Under an approved procedure, repeat measurements of a stable reference artefact and selected features on the part at defined times, using the same setup, alignment and evaluation. Compare independent dimensions and residual patterns, not just a visually smooth colour map. A stable reference helps monitor the instrument but does not prove that the part has equilibrated. Distinguish changes in the part from changes in the sensor, fixture or ambient conditions.

If results continue to move, condensation returns or the part is outside the validated conditions, pause acceptance measurement. Stabilize and repeat as required; retain failed and repeated results rather than silently choosing the most favourable scan. If the needed conditions cannot be met, report the limitation and seek the responsible engineering decision.

## 4. Record a traceable decision

Record the specified surface, initial condition and approved cleaning or drying, ambient and part temperatures, times and locations, stabilization evidence, reference checks, setup, repeats and any compensation. State the validated conditions and remaining uncertainty alongside the result. The goal is not simply a dry-looking surface, but a measurement of the intended surface under conditions demonstrated to be appropriate for the tolerance.
