# 从四个控制值换成 AE 时间手柄

适用：可做时间贝塞尔的标量，或非空间多维属性的单个分量。设 `D = t1 − t0`（秒），`m = (v1 − v0) / D`。标准化三次曲线依次为 `(0,0), (x1,y1), (x2,y2), (1,1)`。下式按正向时间、`D > 0`、`0 < x1 ≤ x2 < 1` 的常规曲线计算。

| 写到哪一侧 | speed | influence |
| --- | --- | --- |
| 左键的出手柄 | `m × y1 / x1` | `100 × x1` |
| 右键的入手柄 | `m × (1 − y2) / (1 − x2)` | `100 × (1 − x2)` |

- 控制点不是 AE 的速度值。下降段的标量速度要保留符号。时间重映射单位是源秒/合成秒，旋转为度/秒。不同步长先换成秒。固定分量保持固定。等值两端想要中间隆起就明确给峰键，不用零行程套公式。
- 影响必须满足目标属性允许的范围；AE `KeyframeEase` 的 influence 为 `0.1–100`。竖直、超范围及超调曲线须单独处理，别截断后声称原样。若把行程乘 `g`、时长乘 `h`，对应速度乘 `g/h`，影响不变。交给空间位置的速度需基于真实路径弧长，不能直接套有符号的单轴位移。

## 三键算例

单轴 `0.00 s:100 / 0.20 s:112 / 0.60 s:100`。前段控制点 `(0.50,0,0.80,0.50)`，平均速度 `+60`，故首出 `0,50%`、峰入 `+150,20%`。后段 `(0.18,0.70,0.40,1)`，平均速度 `−30`，故峰出 `−116.6667,18%`、末入 `0,60%`。向量缩放把结果写入变化的相应维度。

## 脚本接口对照（可选）

1. 使用 AE 脚本时先检查 `isInterpolationTypeValid`、`isSpatial` 和表达式。查询目标键 `keyInTemporalEase(k).length` 和 `keyOutTemporalEase(k).length`。空间 Position 常为一项，非空间 Scale 可为两或三项，分离轴分别处理。空间切线分量数另查。
2. 先写目标键时刻和值。用 `setInterpolationTypeAtKey` 设需修改侧为 `KeyframeInterpolationType.BEZIER`。自定义不对称手柄时，按需用 `setTemporalAutoBezierAtKey` 和 `setTemporalContinuousAtKey` 解除相应联动。未改的一侧用记录的原类型和手柄，不能把邻段一起重置。
3. 以 `new KeyframeEase(speed, influence)` 构造每项，按 `setTemporalEaseAtKey(k, inArray, outArray)` 的顺序一次提交该键两侧。用 `keyInInterpolationType`、`keyOutInterpolationType` 和两侧 ease 回读。若属性受限、值被更正或保护边界变化，停在副本核对。
4. 独立验算：`B(u,a,b) = 3(1−u)²ua + 3(1−u)u²b + u³`。先解 `B(u,x1,x2) = (t−t0)/D`，再计算 `v0 + (v1−v0) × B(u,y1,y2)`。看最终效果还要读表达式生效后的值和画面。**检查取样不增加任何关键帧。**
