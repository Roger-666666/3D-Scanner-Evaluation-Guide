# 三维扫描网格简化后还能用于尺寸检验吗？孔边、薄壁与偏差复核

扫描完成后，网格文件太大，传输慢、打开卡顿，团队往往会先做简化。简化可以减少三角面数量，但它不是免费的压缩：局部几何可能改变。能否用于检验，取决于要检验的特征、处理参数和验证结果，而不是文件大小或颜色图是否“好看”。

## 简化改变了什么？

网格简化通常通过合并或删除顶点与三角面近似原表面。平缓的大面可能变化很小；孔边、窄槽、锐边、局部高曲率和薄壁两侧更容易受到影响。小孔可能变得多边形化，边缘位置被移动，局部凸凹被抹平；薄壁内外表面也可能因过度处理而失真。具体表现取决于算法、误差约束、网格质量与特征尺度。

简化不等于扫描精度提高。原始数据中的遮挡、噪声和缺测也不会因文件变小而消失。补洞、平滑、去噪和简化是不同操作：补出来的面不是实测数据，不能把它当作孔边或壁厚的测量依据。

## 先按用途分版本

建议保留原始采集数据、未简化的测量网格及处理记录；另做轻量展示或传输版本。尺寸检验优先使用经过验证的测量版本，尤其保留功能孔、装配边、定位面和薄壁区域。展示版本即使外观看起来一致，也不自动具备相同的检验能力。

## 怎样做受控复核？

先明确关键特征、图纸及验收规则，例如孔径、孔中心、定位面间距和薄壁形貌。确认区域真实可见、点密度和质量足够；缺测处应补采或改用其他方法。从同一份基准网格复制，保持其他步骤不变，仅改变简化参数；记录软件版本、简化方式、目标面数或误差阈值，以及平滑、补洞和边界保护设置。

比较前固定同一坐标系和变换，不要让两个版本分别最佳拟合后掩盖局部变化。检查覆盖率、孔边和薄壁截面；在相同拟合区域、算法与剔除规则下比较孔径、中心和其他关键尺寸，同时查看局部最大偏差及分布，而不只看整体平均值。

按项目事先确定的允许变化量评估，考虑测量不确定度及公差余量。若变化接近或超过预算，降低简化程度、保护局部或回到原网格。关键或临界尺寸还应使用经过验证的独立量具或方法复核。

例如，某定位孔简化前后直径差很小，中心却发生变化；仅看直径会漏掉装配风险。反过来，即使简化前后结果一致，也只能说明对处理较稳定，不能证明两者都准确：它们可能共享同一采集误差。

## 报告需要留下什么？

注明数据版本、采集条件、坐标基准、处理顺序与参数、缺测和补洞位置、关键特征对比结果、独立复核方法及结论适用范围。颜色图要写清比例尺与对齐方式；超出采集覆盖范围的区域标为未测，而不是判为合格。

一句话：网格简化是效率工具，不是精度保证。用同源数据做局部、同基准的受控比较，并保留可追溯版本，才能判断轻量网格是否适合当前检验任务。

---

# Can a Decimated Scan Mesh Still Be Used for Dimensional Inspection?

Decimation reduces face count by approximating the surface; it may move hole boundaries or flatten small details. Sharp edges, narrow slots, high curvature and thin walls are particularly vulnerable. The effect depends on the algorithm, error constraints, mesh quality and feature size. A smaller file is not automatically a more accurate measurement.

Keep the raw capture, an original measurement mesh and the processing history; make a separate lightweight display version. Smoothing, denoising, hole filling and decimation are different operations. Missing or filled surfaces are not measured evidence for a hole edge or wall thickness.

For a controlled check, define critical features, drawing requirements and a change budget first. Verify coverage and point quality, and rescan or use another method where data is missing. Copy the same baseline mesh, vary only decimation, and record software version, parameters and any boundary protection or other processing.

Use the same coordinate system and transform rather than separately best-fitting each version. Compare coverage, sections and key dimensions using identical fit regions and rules; inspect local extremes and distributions, not just the global average. Evaluate changes against the agreed budget, uncertainty and tolerance margin. If needed, reduce simplification or return to the original mesh.

A stable diameter can still hide a shifted hole centre. Conversely, agreement between versions shows processing stability, not accuracy: both may share acquisition error. Check critical or borderline dimensions with a validated independent method.

Report data versions, capture conditions, alignment, processing order and parameters, missing and filled areas, comparisons and independent checks. State the scope and colour scale; label areas outside coverage as unmeasured, not conforming. Decimation is an efficiency tool, not a guarantee of inspection accuracy.
