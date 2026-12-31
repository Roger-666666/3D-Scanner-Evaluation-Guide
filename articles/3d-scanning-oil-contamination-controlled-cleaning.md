# 三维扫描前有油污怎么办？先定义测量表面，再做受控清洁与复核

一块刚下线的金属件表面有切削液，散射或反光不均，扫描结果出现缺点和局部起伏。直觉是先擦干净再扫，但“擦干净”并不是一个完整的测量条件：要测的是基材、规定保留的涂层，还是来样状态？清洁可能改善成像，也可能改变被测表面。

## 先约定测量对象

对照图纸、工艺和检验目的，明确报告的是哪一层表面，以及允许保留或去除什么。油污、粉尘可能是暂时污染；功能涂层、防护膜或残留物则可能本身就是要检查的对象。若要求保留来样状态，或清洁可能破坏证据、涂层和细小特征，不应自行处理，先与工艺或委托方确认。

给工件和关键区域拍照，记录来样状态、污染位置、基准和待测特征。把“清洁前”和“清洁后”作为两个有明确时间与处理记录的状态，而不是把后者默认当作唯一真值。

## 油污会影响什么

油膜及附着物可能形成被测表面上的额外层，也可能改变局部反射，使曝光不均、饱和、缺点或噪声增加。影响与材料、厚度、光学配置和扫描角度有关，不能仅凭颜色或一个偏差值推断油膜厚度。擦拭留下的残液、纤维或划痕同样会影响结果。

先查看原始图像、有效数据覆盖和不同视角下的点云。平滑处理能让模型更好看，却不能补回真实缺失的几何；缺点处也不要用补洞网格参与关键尺寸判断。

## 用经批准的方法做受控清洁

按试件材料、涂层、设备和现场规程选择已批准的清洁方式；不确定兼容性时先咨询责任人，在允许的位置验证。不要为了得到数据而擅自打磨、刮除涂层或使用不明清洁剂。电子部件和精密表面还要遵守断电、防护及材料兼容要求。

记录方法、区域、工具或介质、时间以及干燥条件；检查是否留有纤维、液迹或新划痕。避免热风或强力擦拭造成温度变化、薄壁变形或损伤。待状态稳定后再测量，并把处理范围与未处理区域标出来。

## 用对照区分成像改善与真实变化

在工件允许且数据可用时，分别重复采集清洁前后状态，保持夹持、路径、标定、曝光策略、坐标系和数据处理规则尽可能一致。保留原始数据与质量信息。比较同一有效覆盖区域，分别看缺点、噪声、特征尺寸和空间分布，不只看整幅色图是否变绿。

对照时采用预先约定的基准与评价方法；若每次都自由最佳拟合，整体偏移可能被吸收。必要时用与扫描独立、适合该特征且经确认的量具或标准件复核，同时核实量具与被测位置、方向和状态一致。清洁前后差值混合了污染、处理、重复性和其他变化，不能直接当成油膜厚度或设备误差。

例如，平板上的油膜影响了局部平面拟合：可先标记同一测区和支撑位置，记录前后各次有效覆盖与拟合结果，再用独立方法检查该区域。若差异超出项目允许范围，检查夹持、温度、残留和清洁损伤，必要时更换方法或报告该区域不可评估；不要为让结果合格而平均两个状态或自行扣除差值。

## 交付时留下判断依据

报告应说明测量表面定义、来样与处理状态、清洁方法和范围、扫描参数、有效覆盖、基准与评价规则、重复结果及独立复核。对未采到或可能被处理改变的区域明确标注限制。能否用于验收应按项目的公差、测量能力和约定的判定规则决定，而不是只看模型是否完整。

清洁的目标不是让画面“更漂亮”，而是在不改变任务定义的前提下，让被测表面和得到的数据都可追溯、可复核。

---

# Oil on a Part Before 3D Scanning: Define the Surface, Clean Under Control, and Verify

A freshly machined metal part may carry cutting fluid. Uneven reflection can produce missing data or local noise, but wiping it is not a complete measurement condition. Is the target the substrate, a specified coating, or the as-received surface? Cleaning can improve imaging while also changing what is measured.

## Define the measurand

Check the drawing, process and inspection purpose. State the surface being reported and whether anything may be removed: oil, dust and swarf may be contamination, while functional coatings, protective films or residues may themselves be the inspection target. If the as-received state must be retained or cleaning could destroy evidence or small features, consult the responsible process or customer before proceeding.

Photograph the workpiece and key areas, recording the incoming condition, contaminated locations, datums and features. Treat before-cleaning and after-cleaning scans as separately dated, documented states rather than automatically combining them into one truth.

## What oil changes

Oil and attached particles may form an extra layer and alter reflectance. Uneven brightness, saturation, holes or noise depend on material, thickness, illumination and view angle; do not convert optical effects into a universal thickness error. Inspect raw images, valid coverage and inaccessible areas. Smoothing may make a model look better but cannot recover missing geometry, and hole filling should not be used as evidence for critical dimensions.

## Clean using an approved method

Select an approved method for the material, coating, equipment and site process. If compatibility is uncertain, ask the responsible party and test only where permitted. Do not grind, scrape a coating or use an unsuitable solvent merely to obtain data; observe requirements for electronics, seals, protection and materials.

Record the method, area, tools or medium, time and drying conditions. Check for fibers, residue or scratches, avoid temperature change or force that could deform thin walls, and scan only after the state stabilizes. Mark treated and untreated areas.

## Separate imaging improvement from physical change

Where both states can be measured, scan them separately with support, path, calibration, exposure, coordinate system and processing as consistent as practical. Keep raw data and quality information. In the same effective region compare coverage, missing points, noise, feature dimensions and spatial distribution, not just the color of a deviation map.

Use the same defined datum and evaluation method. A whole-surface best fit can hide local differences, so align using stable, verified reference regions or fixtures and check their location and orientation. The difference may combine contamination, cleaning, repeatability and deformation; do not attribute it entirely to oil or scanner error.

For example, on a flat plate with local oil affecting plane fit, predefine a comparison area and support positions, record coverage and fit results in each scan, then check the region by an independent method. If differences exceed the agreed limits, inspect support, temperature, residue and cleaning damage; change the method or report the region as not evaluable rather than averaging two states or silently removing difference.

## Leave evidence for the decision

Report the surface definition, incoming and treated states, cleaning method and area, scan settings, valid coverage, datum and evaluation rules, key results and independent checks. Mark inaccessible or potentially altered areas as limitations. Decide suitability against the project's tolerance and measurement capability, not model completeness alone. The goal is traceable, repeatable data for the intended surface, not merely a nicer-looking model.
