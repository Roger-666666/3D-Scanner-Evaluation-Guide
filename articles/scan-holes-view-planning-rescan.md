# 三维扫描缺口：视角规划与补扫 / Scan Gaps: View Planning and Rescanning

[中文](#中文) | [English](#english)

## 中文

三维扫描模型出现孔洞，不一定是软件“没补好”。遮挡、表面反光、视角不足和拼接失败都可能让数据缺失。先判断缺口是否位于实际测量区域，再区分真实采集缺失与后处理造成的删除；不要把自动补洞当作实测结果。

## 1. 先找缺口的来源

回看单帧和原始点云：如果原始数据就缺失，可检查遮挡、入射角、工作距离、曝光或表面状态；如果原始数据完整而网格缺失，则检查滤波、裁剪与网格化设置。把原因与位置记录下来，避免只盯着最终模型。

**2. 规划视角和固定方式。** 对孔内、凹槽、背面与边缘预先想好能否看到；相邻视图保留足够重叠和可识别的几何或标记，以支持拼接。夹具要稳固且尽量不遮住关键区域，翻面前后保留共同参考。不同设备对可见角度、距离与表面状态有不同限制，应通过试扫确认。

**3. 补扫时先处理可见性。** 改变视角或工件方向，让关键区域进入有效视野，同时保证与已有数据有可靠重叠。检查曝光和焦距，必要时在允许条件下处理强反光表面；表面处理可能改变尺寸或遮盖细节，应记录并评估其影响。补扫前确认工件没有变形或移动到无法关联的位置。

**4. 拼接后不仅看表面是否连续。** 在重叠区检查错层、双边缘和局部残差，再用稳定基准或独立特征复核整体位置。对重复纹理、平面或对称形状，仅靠局部形状可能出现错误匹配。不要用强平滑掩盖错层；应回到视图、参考和拼接方式排查。

**5. 区分补洞与测量。** 补洞是基于邻域或模型的推断，不是缺失区域的实测数据。可视化展示需要闭合模型时，应保留未补洞版本并标记推断区域；若缺口涉及关键尺寸、配合或形位判断，优先补扫或采用合适的独立方法测量，不应直接用补洞面判定合格。

**6. 留下可复核的交付记录。** 说明设备与设置、视图覆盖、拼接参考、补扫和表面处理、仍未覆盖的位置及补洞区域。用独立尺寸或重复采集抽查关键区域，并结合任务要求评估不确定度和适用范围。完整漂亮的网格不等于完整可靠的测量。

---

## English

Gaps in a 3D scan may arise from occlusion, reflections, inadequate viewpoints or registration failure, not simply a failure to fill the mesh. Determine whether the gap lies in a critical measurement region and whether it was absent in acquisition or removed later. Do not treat automatically filled surfaces as measured data.

**1. Identify the source.** Review individual frames and raw point clouds. If data are missing there, inspect occlusion, angle, working distance, exposure and surface state. If raw data exist but the mesh has gaps, inspect filtering, cropping and meshing. Record the location and cause.

**2. Plan views and fixturing.** Anticipate visibility of holes, grooves, edges and the back. Keep enough overlap and identifiable geometry or markers for registration. Fix the part securely without obscuring critical areas and retain a common reference across repositioning. Verify the device's angle, range and surface limits by a trial scan.

**3. Rescan for visibility.** Change view or part orientation while retaining reliable overlap. Check focus and exposure. Where permitted, treat strong reflections, but record and assess possible effects on dimensions and detail. Ensure the part has not deformed or moved beyond reliable association.

**4. Check registration, not just continuity.** Inspect overlap for double edges, offsets and local residuals. Verify the overall position with a stable reference or independent features; repeated or symmetric geometry can match incorrectly. Do not hide misregistration with heavy smoothing.

**5. Filling is not measurement.** Filling infers geometry from neighboring data or a model. For visualization that requires a closed mesh, retain an unfilled version and label inferred areas. For critical dimensions, fit or form, rescan or use a suitable independent measurement instead of judging conformity from a filled surface.

**6. Make the delivery auditable.** Document equipment and settings, coverage, references, rescans, surface treatment, remaining gaps and inferred areas. Spot-check critical regions against independent dimensions or repeat captures, and assess uncertainty and fitness for the task. A complete-looking mesh is not necessarily a complete, reliable measurement.
