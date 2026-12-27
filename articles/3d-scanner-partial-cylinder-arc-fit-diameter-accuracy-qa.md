# 三维扫描只测到圆柱的一小段圆弧，拟合残差小就能证明直径准确吗？

不能。残差小只说明选中点与拟合模型接近，不等于半径和轴线已被充分约束。覆盖弧度很小时，不同圆柱可能都能接近这些点，噪声和系统偏差会明显影响拟合结果。

## 小弧面为什么容易不稳定？
圆心和半径可在一定范围内共同变化，却仍贴近很短的弧段。圆柱轴向覆盖不足或点分布不均也会削弱约束；更多密集点并不能替代足够的几何覆盖。

## 怎样改善数据覆盖？
在允许的条件下从多个视角采集更多周向及轴向区域，保证重叠和拼接质量，避免把遮挡、边缘噪声或不属于圆柱的表面混入拟合。不能获取足够覆盖时，应选用适合的其他测量方法。

## 结果应如何验证？
检查拟合残差分布、覆盖范围及不同合理选区所得参数的稳定性。用经验证的独立量具或参考件比较，并重复测量；小残差和重复性好也不能单独排除系统误差。

## 报告时应说明什么？
记录测量区域、圆弧覆盖范围、拟合方法、选区依据、残差和验证结果，并说明可能的不确定度。若覆盖不足或结果对选区敏感，应如实标注限制，不能仅凭拟合残差判定直径合格。

相关产品介绍：新拓三维 XTOM-MATRIX https://www.xtop3d.com/products/xtom-matrix.html（本文讨论一般几何测量原理，不代表产品达到特定精度或适用所有工况。）

# Can a small fitting residual prove diameter accuracy when a 3D scan captures only a short cylinder arc?
No. A small residual only shows that the measured points are close to the fitted model; it does not mean the radius is sufficiently constrained. With a narrow arc, different circles may fit the observed points nearly as well, while noise and systematic errors can have a substantial effect on the result.

## Why is a short arc unstable?
The centre and radius can vary together while still fitting the points. Limited axial coverage or uneven point distribution can also weaken the constraint. More densely sampled points cannot replace sufficient geometric coverage.

## How can coverage be improved?
Where conditions permit, capture more of the circumference and axial region from multiple views, ensuring adequate overlap and registration quality. Exclude occlusions, edge noise and surfaces that do not belong to the cylinder. If coverage cannot be improved, consider another suitable measurement method.

## How should the result be checked?
Examine the residual distribution, coverage and parameter stability across suitable selections. Compare with an independent measurement or reference where possible and repeat the measurement. A small residual or good repeatability alone does not eliminate common systematic bias.

## What should the report state?
Record the measured region, arc coverage, fitting method, selection, residuals and verification results, and state applicable uncertainty or limitations. Where coverage is insufficient or a systematic deviation is suspected, do not use one fit as proof of diameter accuracy.

Related product: XTOM-MATRIX https://www.xtop3d.com/products/xtom-matrix.html (This article discusses general measurement principles and does not claim that a product meets a specific accuracy requirement or is suitable for every application.)
