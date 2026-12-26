# XTOM-MATRIX导出的STL模型为什么要核对单位和尺度？
STL文件中的坐标数值并不可靠地自带统一的物理单位。XTOM-MATRIX采集物体形状并可生成供后续处理的三维数据；模型进入另一软件后，若双方对单位或缩放的解释不同，形状可能看起来正常，尺寸却相差很大。比较或制造前应核对尺度。

## STL文件能说明坐标使用毫米还是英寸吗？
STL主要描述三角面片及其顶点坐标，通常不包含可供所有软件一致解释的单位信息。同一数值可能被某软件按毫米、另一软件按英寸读取。不要仅凭文件扩展名猜单位，应查看导出设置及接收软件的导入单位，并随文件注明。

## 怎样核对导入后的模型尺度？
在源软件和接收软件中，对同一对清晰可辨的基准点或同一特征测距，并与已知参考尺寸比较。也可检查模型包围盒的长宽高是否与零件量级相符。选择可信的参考尺寸，记录测量位置；仅看屏幕显示大小或相机缩放不能判断真实尺度。

## 尺寸不符时能否直接缩放模型？
先查明导出和导入的单位、转换系数以及坐标变换。确认是单位解释错误时，可在明确记录的条件下转换，再复测多个方向的参考尺寸。不要为了让某一个尺寸符合设计值而随意缩放：局部形状误差、变形或参考选择错误不能用统一尺度修正，非均匀缩放还可能改变几何形状。

## 尺度一致就代表模型准确吗？
不代表。单位和尺度一致只是数据交接的基础检查，还需关注可见性、孔洞、拼接、网格处理和测量系统状态等。根据任务用可追溯的参考或独立测量评估关键特征；在报告中记录单位、导出和导入软件、转换方式、参考尺寸及检查结果。

设备来源：新拓三维 XTOM-MATRIX 产品介绍 https://www.xtop3d.com/products/xtom-matrix.html

# Why Check Units and Scale in an STL Export from XTOM-MATRIX?

STL coordinates do not reliably carry a universal physical unit. XTOM-MATRIX captures object shape and can generate 3D data for downstream processing, but an STL may be interpreted in different units by different software. A model can look normal while its dimensions are wrong, so check scale before comparison or manufacturing.

## Does an STL file say whether coordinates are in millimetres or inches?

STL primarily describes triangular facets and vertex coordinates; it normally does not include unit information that all software interprets consistently. The same number may be read as millimetres by one program and inches by another. Do not infer the unit from the extension alone: check the export settings and the receiving software's import unit, and document the intended unit with the file.

## How can the imported model's scale be checked?

In both source and receiving software, measure the same identifiable pair of points or feature and compare it with a known reference dimension. The bounding box can reveal a gross mismatch. Record the reference and measurement location; screen size or camera zoom cannot establish physical scale.

## Can the model simply be scaled if a dimension does not match?

First check units, conversion factors and coordinate transforms. If a unit error is confirmed, document the conversion and recheck dimensions in several directions. Do not scale arbitrarily to force one dimension to match: uniform scaling cannot fix local shape errors or deformation, and non-uniform scaling can alter geometry.

## Does matching scale prove the model is accurate?

No. Matching units and scale is only a data-exchange check. Visibility, holes, alignment, mesh processing and system condition also matter. Assess critical features against traceable references or independent measurements as needed. Record units, software, conversions, references and check results in the report.

Equipment  source: XTOP 3D, XTOM-MATRIX product page: https://www.xtop3d.com/products/xtom-matrix.html
