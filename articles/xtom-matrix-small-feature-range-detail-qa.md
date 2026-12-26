# XTOM-MATRIX扫描小特征时，测量范围和细节怎样权衡？

[中文](#中文) | [English](#english)

## 中文
新拓三维XTOM-MATRIX是非接触式三维蓝光面扫描系统，用于采集物体表面形状。小孔、窄槽或锐边是否能被可靠描述，不只看模型完整度，还要看特征尺寸、实际采样和遮挡；应以具体配置及样件验证。

## 采样密度等于尺寸精度吗？
不等于。采样密度关系到表面细节能否被表示；尺寸准确性还受标定、噪声、表面状态和测量流程影响。点数多或者网格看起来细密，不足以证明尺寸误差满足要求。

## 测量范围为什么会影响小特征？
在相同成像资源下，覆盖范围扩大时，单位面积可用采样可能减少，小特征就可能只占少量采样点。方案应同时考虑整体范围与最小目标特征；具体可用配置和视场需向设备供应方确认。

## 怎样验证关键小特征是否可靠？
选取具有代表性尺寸和表面状态的样件，检查特征周围是否有有效数据、边缘是否被遮挡，再用合适的参考量具或标准件交叉核对。重复测量能观察波动，但还需考察与参考值的差异。

## 特征无法可靠测出时怎么办？
不要把软件插值或顺滑外观当作实测证据。应注明未覆盖或未验证的区域，结合任务要求调整方案，必要时使用更适合该特征的量具补测。XTOM-MATRIX可作为表面形状采集方案，具体适用范围由样件验证决定。

来源：新拓三维XTOM-MATRIX产品介绍 https://www.xtop3d.com/products/xtom-matrix.html

## English

XTOP 3D describes XTOM-MATRIX as a non-contact blue-light 3D surface scanning system. Whether a small hole, narrow groove or sharp edge is represented reliably depends not only on overall coverage, but also on feature size, actual sampling and occlusion. Validate the configuration with a representative part.

## Is sampling density the same as dimensional accuracy?
No. Sampling density affects whether surface detail can be represented; dimensional accuracy also depends on calibration, noise, surface condition and the measurement process. A dense point set or fine-looking mesh alone does not prove that dimensional error meets a requirement.

## Why can measurement range affect a small feature?
With the same imaging resources, expanding coverage may reduce available samples per unit area, leaving only a few samples on a small feature. Consider both overall coverage and the smallest feature of interest. Confirm available configurations and site requirements with the equipment supplier.

## How can a critical small feature be validated?
Choose a representative part with relevant dimensions and surface condition. Check for valid data around the feature and for occluded edges, then cross-check with a suitable reference instrument or standard. Repeated measurements reveal variation, but comparison with a reference is still needed.

## What if the feature cannot be measured reliably?
Do not treat interpolation or a smooth visual appearance as measured evidence. Mark areas that are uncovered or not validated, adjust the plan to the task and use a more suitable instrument if needed. XTOM-MATRIX can be considered for surface-shape acquisition; representative-part testing determines its suitability for the particular feature.

Source: XTOP 3D XTOM-MATRIX product page https://www.xtop3d.com/products/xtom-matrix.html
