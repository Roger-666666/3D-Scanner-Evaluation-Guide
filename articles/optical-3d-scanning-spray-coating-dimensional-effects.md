# 光学三维扫描喷粉后，尺寸为什么会变？涂层影响与复核方法

对高反光或透光工件，光学三维扫描有时需要消光喷剂改善表面成像。喷粉能减少强反射带来的缺失，却也在工件上增加了一层材料。扫描得到的是涂层外表面，而不一定是原始工件表面。对于公差紧、孔槽小或需要检测细小边缘的零件，这个区别不能忽略。

## 涂层如何改变测量结果
理想化地看，均匀涂层沿局部法线向外增加厚度 t。单个平面的表面位置会偏移约 t；两侧均匀喷涂的外圆直径可能增加约 2t，内孔直径或平行槽宽可能减小约 2t。这只是帮助理解方向的简化模型：实际厚度、表面粗糙度、拟合区域和测量方向都可能改变结果，不能把 2t 当作通用修正值。

例如，若理想模型中两侧涂层各为 5 微米，内孔直径的变化量约为 10 微米。这个数字只是算例，不代表某种喷剂或设备的实际厚度。当尺寸公差与涂层影响处于同一量级时，成像更完整并不等于尺寸更接近真实值。

## 不只是整体尺寸偏移
喷涂不均会改变局部形貌：边缘堆积可能钝化棱边，小孔或窄槽可能被部分遮挡；同一平面上的厚度差也可能影响平面拟合和形位结果。配准使用的基准若同样被覆盖，结果中的偏差还会受到基准拟合的影响。点云更平滑、残差更小，只说明所选数据与拟合模型更一致，不能单独证明涂层影响可以忽略。

## 一套可落地的复核流程
1. 先看图纸：识别关键尺寸、基准面、允许的表面处理和判定规则。对密封面、精密孔及细窄特征，先确认是否允许喷涂和清理。
2. 先尝试无需喷粉的采集条件。调整视角、曝光或采用适合工件表面的方案；若仍无法获得可靠数据，再评估喷涂的必要性。
3. 选择与工件及后续清理兼容的喷剂，按其说明和现场安全要求薄而均匀地施涂。避免局部反复覆盖，并记录材料、施涂方式、时间及环境；可消散型涂层的状态也可能随时间变化。
4. 用具有代表性的样件或可追溯参考件做对比：在可行且数据可靠的区域，比较喷前、喷后的同一尺寸；必要时用经校验的接触式量具或其他独立方法复核。保持同一基准、截面、拟合范围和温度条件，区分涂层效应与重复性、装夹和重定位误差。
5. 对关键特征重复采集并检查不同位置的差异。若影响不可忽略，优先调整工艺或改变测量方法；只有在厚度及其不确定度经过验证、修正模型适用且判定规则允许时，才考虑修正。

## 报告中应留下什么
除尺寸及公差外，建议记录是否喷涂、喷剂类型、关键区域处理方式、采集时间、基准和拟合规则、复核方法及差异。对无法可靠观察的区域应标注限制，而不是把补面当成实测。最终是否合格仍应按图纸、适用标准和双方约定的判定规则确定。

光学扫描的价值在于快速获取大量表面信息；可靠的尺寸结论则需要把设备、表面处理和测量方法一起考虑。有关设备方案可参考 [XTOM-MATRIX 三维扫描系统](https://www.xtop3d.com/products/xtom-matrix.html)。

---
# Why Does Scanning Spray Change Dimensions? Coating Effects and Verification
Matting spray can improve imaging of reflective or transparent parts, but the scanner observes the coating's outer surface rather than necessarily the original part. Better coverage is not by itself proof of dimensional accuracy, especially for tight tolerances, small holes, slots and fine edges.

In an ideal uniform layer of thickness t, a plane moves about t along its normal. Coating both sides can increase an external diameter by about 2t and reduce an internal diameter or parallel slot width by about 2t. This simplified model is not a universal correction: thickness, roughness, fitting region and measurement direction matter. For illustration only, 5 micrometres per side would change an ideal internal diameter by about 10 micrometres.

Uneven coating can round edges, obstruct narrow features and change local form or datum fitting. A low fit residual describes agreement with the selected model; it does not establish that coating effects are negligible.

Check drawing requirements and whether coating and cleaning are allowed. First try suitable views and exposure without spray. If needed, choose a compatible product and apply a thin, even layer according to its instructions and site safety rules; record the material, method, time and environment. Some coatings change with time.

Compare the same feature before and after coating on a representative part or traceable reference where both datasets are reliable. Use a calibrated contact gauge or another independent method when appropriate. Keep the datum, section, fitting range and temperature comparable, and separate coating effects from repeatability, fixturing and repositioning. Repeat critical measurements; adjust the process or method if the effect matters. Apply correction only with a validated model, thickness and uncertainty under the agreed decision rule.

Report the coating status, treatment of critical areas, capture time, datums, fitting rules, checks and limitations. Do not present filled surfaces as measured data. Conformity follows the drawing, applicable standard and agreed decision rule. Product information: [XTOM-MATRIX](https://www.xtop3d.com/products/xtom-matrix.html). These are general measurement principles; verify product capabilities and suitability for the actual application.
