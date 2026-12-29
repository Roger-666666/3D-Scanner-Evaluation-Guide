# 三维扫描同一尺寸多次取平均，就能消除系统误差吗？

## 为什么平均后仍可能有偏差？

不能。多次结果共享的尺度校准偏差、温度影响、表面处理层或基准与拟合方法带来的偏差，不会因为重复同一流程而自动消失。平均可能减小部分随机波动，但前提是测量对象稳定、各次测量可比，且相关随机误差足够独立。若误差相关或存在漂移，改善程度可能远小于理想情况。

## 多次结果很接近，说明准确吗？

不一定。结果集中只能反映所考察条件下的重复程度，不能单独证明平均值接近真实尺寸。重新处理同一份点云也不等于独立重复扫描。应记录独立采集次数、测量条件、结果散布和时间变化；同一标定、工装或配准方式可能让各次结果共享误差。

## 怎样检查可能的系统偏差？

用具有溯源证书、尺寸范围和特征尽量接近被测对象的标准件，在相应条件下测量并将结果与标准值及其不确定度比较。也可按计划改变摆放方向、装夹或测量条件，或与适用的独立方法交叉验证，逐项排查标定、温度、表面状态和特征拟合的影响。若需要修正，应依据验证结果建立修正及其剩余不确定度，而不是凭重复次数假定偏差为零。

## 什么时候可以报告平均值？

先明确被测尺寸、基准、表面处理和特征提取方法，确认各次测量的是同一量，并按事先规定的规则处理无效数据。报告平均值时同时给出次数、散布、条件和不确定度评估；只有在独立等假设成立时，随机分量才可按平方根规律估计。校准、标准件、温度和方法等共同分量仍需计入，总不确定度不能一概除以次数的平方根。接近公差边界时，按约定的判定规则处理。

相关产品介绍：[新拓三维 XTOM-MATRIX](https://www.xtop3d.com/products/xtom-matrix.html)（本文讨论一般测量原则，不代表产品在所有条件下的性能。）

---

# Can averaging repeated 3D-scan measurements eliminate systematic error?

## Why can the average still be biased?

No. A shared scale-calibration bias, temperature effect, surface coating, datum or fitting-method bias does not disappear merely by repeating the same workflow. Averaging can reduce some random variation when the measurand is stable, the measurements are comparable, and the random errors are sufficiently independent. Correlation or drift can make the improvement much smaller than the ideal.

## Do close results prove accuracy?

Not necessarily. A tight spread describes repeatability under the conditions tested, not closeness to the true value. Reprocessing one point cloud is not an independent repeat scan. Record the number of independent acquisitions, conditions, spread and changes over time; a shared calibration, fixture or registration can produce common errors.

## How can possible systematic bias be checked?

Measure a traceably certified reference with a comparable size range and features under relevant conditions, and compare the result with its reference value and uncertainty. Planned changes in orientation, fixturing or conditions, and cross-checks with a suitable independent method, can help isolate calibration, temperature, surface and fitting effects. Base any correction and residual uncertainty on validation, not on an assumption that repeated measurements have zero bias.

## When can the average be reported?

Report the mean when the measurement procedure and independence of repetitions are defined and the sampling scope is appropriate. State the number of measurements, conditions, spread and the evaluated uncertainty, including relevant systematic effects. Compare with specifications only after applying the agreed decision rule; averaging alone is not evidence of accuracy.

Related product: [XTOM-MATRIX](https://www.xtop3d.com/products/xtom-matrix.html) (3D scanning). Measurement accuracy must be verified for the actual task and conditions.
