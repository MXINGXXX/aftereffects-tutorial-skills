---
name: ae-pingpong-effect
description: 在 After Effects 中为高速乒乓球对打视频制作火焰光晕与粒子拖尾特效：通过 AI 逐帧识别（或手动插值）生成空对象追踪点，绑定灯光 Emitter 驱动 Optical Flares 镜头光晕与 Trapcode Particular 烟火粒子尾迹，并附纯 AE 原生替代方案。触发关键词：AE乒乓球特效、球类运动追踪、高速小球追踪、火焰球拖尾、粒子尾迹、光晕追踪灯光、After Effects ping pong effect、ball tracking trail、Optical Flares track lights、Trapcode Particular emitter light。
---

# AE 制作乒乓球火焰光晕与粒子拖尾特效

`[需插件: Optical Flares (Video Copilot), Trapcode Particular (Maxon / Red Giant)]`

> **无第三方插件时的原生替代方案**：若环境未安装上述插件，可使用 AE 内置效果 **`ADBE Lens Flare`（镜头光晕）+ `ADBE Glo2`（发光）** 替代 Optical Flares，使用 **`CC Particle World`** 替代 Trapcode Particular，使用 **`ADBE Fractal Noise`（分形杂色）+ `ADBE Tint`（色调）** 替代 `Fire Loop` 循环火焰素材，完整对照见下文第 5 节。

本技能蒸馏自 AE 实战教程《【AE教程】AE制作乒乓球特效》（UP 主：AE胡老师，B站 `BV1HvmmzrE9g`），全部合成参数、色系、图层层级与效果值均经过本地逐帧 OCR 与像素采样核实。

![成片效果与实测色系总览](images/01_overview_showcase.jpg)

---

## 1. 适用场景与核心思路

当画面中的目标极小、速度极快、伴随运动模糊且频繁被白色衣物或手臂高光干扰时（如乒乓球、羽毛球、网球对打），AE 自带的传统点跟踪器很容易在数帧内脱靶。本工作流通过**「外部逐帧定位写回空对象 → 灯光图层作为统一控制源 → 双层相加特效叠加」**实现稳定且可扩展的运动特效：

1. **精准轨迹获取**：将视频按 `960×540` 降采样逐帧分析，剔除白衣/高光误检，处理重复帧与遮挡插值后 `×2` 还原至 `1920×1080` 坐标，写回空对象 `乒乓球追踪点`。
2. **统一控制源**：新建灯光图层 `Emitter`，复制空对象的位置关键帧，作为所有发光与粒子插件的共用三维坐标源。
3. **双层视觉增强**：
   - **镜头光晕层**（`Optical Flares`，`相加 / Add`）：锁定灯光中心，提供击球与飞行的强高光冲击感。
   - **粒子尾迹层**（`Trapcode Particular`，`相加 / Add`）：以灯光作为发射器（`Light(s)`），叠加循环火焰素材 `Fire Loop 4.mov`，模拟真实的烟火拖尾。

---

## 2. 工程规格与实测色系（像素核实）

### 工程规格与帧率纠偏

| 项目 | 实测值 | 核实说明 |
|---|---|---|
| **主合成分辨率** | `1920 × 1080 (1.00)` | 像素长宽比 1.00（方形像素） |
| **项目色深** | `8 bpc` | 项目面板左下角实测 |
| **录屏 / AI 分析帧率** | `30.00 fps` | 源视频约 `3.23 s`，共 `97` 帧（第 0–96 帧） |
| **主合成显示帧率** | `60.00 fps` | 项目面板主合成信息显示 `60.00 fps`（注意与 30 fps 源素材/分析帧区分，写回关键帧时须按时间戳对齐） |
| **可靠追踪区间** | 第 `0–73` 帧（`74` 个关键帧） | 约 `0–2.433 s`；第 73 帧后球被遮挡或飞出可辨认范围，不凭空补帧 |

### 成片实测色系（RGB / HEX 采样）

| 视觉区域 | HEX | RGB | 用途建议 |
|---|---|---|---|
| 场馆背景暗红 | `#89162B` | `(137, 22, 43)` | 画面暗部环境基调 |
| 球台冷蓝基准 | `#4C5DB2` | `(76, 93, 178)` | 与暖色火焰形成冷暖对比 |
| 火焰外焰橙红 | `#D86E2D` | `(216, 110, 45)` | 粒子生命周期后段 / 外层辉光 |
| 粒子中焰亮橙 | `#F09025` | `(240, 144, 37)` | 核心火焰与 `Tint` 映射高光 |
| 高光粒子金黄 | `#FAE335` | `(250, 227, 53)` | 高速拖尾核心亮部 |
| 光斑中心暖白 | `#F3DDBE` | `(243, 221, 190)` | Optical Flares 中心过曝高光 |

---

## 3. 分步操作流程

### 步骤一：确认传统点跟踪失效原因（避坑）

![传统点跟踪失效原因](images/02_point_tracker_fail.jpg)

在 `1080p` 对打画面中，若直接右键素材选择「跟踪和稳定 → 跟踪运动」：
- 乒乓球直径仅占极少量像素，帧间位移大，容易超出搜索框范围；
- 球员白色衣服、胸前号码、球鞋反光与手臂高光极易触发特征误匹配；
- 球经过球员脸部、球拍或白色球台边缘时会被遮挡，导致跟踪点瞬间飞掉。

### 步骤二：AI 逐帧识别乒乓球并写入空对象

![AI 逐帧追踪工作流](images/03_ai_tracking_workflow.jpg)

1. **导出分析帧**：将目标合成按 `960×540` 逐帧导出为图像序列（本例共 `97` 帧，`30 fps`）。
2. **亮度与帧间差分检测**：结合局部对比度、亮度与前后帧差异寻找高速移动的小白点，同时排除球衣、号码、球鞋及手臂高光。
3. **处理重复帧与遮挡帧**：
   - 源视频存在重复帧（如第 `17–19` 帧、第 `27–28` 帧），直接沿用前一帧坐标；
   - 被脸部/手臂/球拍/白色桌边遮挡的帧（如第 `8`、`26`、`33`、`55` 帧等），采用前后可见帧做线性插值补全；
   - 第 `73` 帧之后目标飞离可辨认范围，停止写入，避免凭空编造轨迹。
4. **坐标换算与写入 AE**：将 `960×540` 下的 `(x, y)` 全部 **`×2`** 还原为 `1920×1080` 合成坐标，新建空对象图层命名为 `乒乓球追踪点`，写入第 `0–73` 帧共 **`74` 个位置关键帧**，全部设为**线性插值（Linear）**。
5. **标记与校验图**：添加 `6` 个时间标记（标识开始追踪、遮挡插值、击球、最后可见帧），并导出校验图（黄色圈=实测、青色圈=遮挡插值、绿色圈=重复帧沿用）。

![空对象校验与合成规格](images/04_null_object_verify.jpg)

### 步骤三：创建 `Emitter` 灯光并绑定 Optical Flares

![Optical Flares 镜头光晕设置](images/05_optical_flares_setup.jpg)

1. 新建**灯光图层**（推荐使用点光 `Point`），命名为 **`Emitter`**。
2. 展开空对象 `乒乓球追踪点` 的 `位置 (Position)`，复制全部 `74` 个关键帧并粘贴给 `Emitter` 的 `位置 (Position)`（或通过表达式将 `Emitter` 位置链接至空对象）。
3. 新建纯色图层 **`黑色纯色 6`**（`1920×1080`），混合模式设为 **`相加 (Add)`**。
4. 为 `黑色纯色 6` 添加效果 **Video Copilot → Optical Flares**，核实参数如下：
   - **Center Position**：`960.0, 540.0`（默认中心基准）
   - **Brightness**：`114.0`
   - **Positioning Mode**：`Track Lights`（追踪灯光）
   - **Track Light Options**：
     - `Select Lights`：`On`
     - `Name Starts`：`Anything`（若场景有多个灯光，可改为 `Emitter` 精确限定）
     - 勾选 `Use Light Intensity` 与 `Use Light Color`

### 步骤四：添加 Trapcode Particular 粒子火焰尾迹

![Trapcode Particular 粒子发射器设置](images/06_particular_emitter.jpg)

1. 新建纯色图层 **`黑色纯色 4`**（`1920×1080`），混合模式设为 **`相加 (Add)`**，置于 `黑色纯色 6` 上方。
2. 为 `黑色纯色 4` 添加效果 **RG Trapcode → Particular**，核心参数如下：
   - **Emitter Type（发射器类型）**：`光（线） / Light(s)`
   - **Position（位置）**：`0.0, 0.0, 0.0`（由同名的 `Emitter` 灯光图层直接驱动）
   - **Particles / sec（粒子/秒）**：`430`（确保高速击球飞行区间拖尾连续、不出现明显断粒）
3. 在 `Emitter` 下方叠加循环火焰视频素材 **`Fire Loop 4.mov`**（可用 `滤色 (Screen)` 或 `相加 (Add)` 去除黑底），补足中心燃烧的纹理层次。

---

## 4. 主合成图层栈结构（自上而下）

![图层栈与原生替代对照](images/07_layer_stack_and_native_alt.jpg)

| 层序 | 图层名称 | 类型 / 效果 | 混合模式 | 核心作用 |
|---|---|---|---|---|
| 1 | `乒乓球追踪点` | 空对象 (Null) | 数据层 | 存储第 0–73 帧共 74 个线性位置关键帧 |
| 2 | `黑色纯色 4` | 纯色 + Trapcode Particular | `相加 (Add)` | 灯光发射器驱动的高速烟火粒子尾迹（430 粒/秒） |
| 3 | `黑色纯色 6` | 纯色 + Optical Flares | `相加 (Add)` | 追踪灯光的强光晕冲击点（Brightness 114.0） |
| 4 | `Emitter` | 灯光 (Light) | 控制源 | 接收空对象轨迹，同时驱动 Particular 与 Optical Flares |
| 5 | `Fire Loop 4.mov` | 循环火焰素材 | 叠加 / 滤色 | 补足火焰中心真实纹理 |
| 6 | `12月16日 (3).mp4` | 原始实拍视频 | 正常 (Normal) | `1920×1080` 乒乓球对打底片 |

---

## 5. 纯 AE 原生替代方案（无第三方插件）

当目标机器未安装 Optical Flares 或 Trapcode Particular 时，按以下映射无损降级为纯 AE 原生效果：

| 原教程插件 / 素材 | 原生替代 `matchName` / 名称 | 配置要点与表达式 |
|---|---|---|
| **Optical Flares** | `ADBE Lens Flare`（镜头光晕）+ `ADBE Glo2`（发光） | 图层混合模式设为 `Add`；将镜头光晕 `Flare Center` 绑定表达式：`thisComp.layer("乒乓球追踪点").transform.position` |
| **Trapcode Particular** | `CC Particle World` | 将 `Producer -> Position X/Y/Z` 通过归一化表达式换算自空对象位置（X: `(pos[0]-width/2)/width`，Y: `(pos[1]-height/2)/width`），粒子类型选 `Faded Sphere`，开启 `Motion Blur` 与 `ADBE Glo2` 模拟拖尾 |
| **Fire Loop 4.mov** | `ADBE Fractal Noise`（分形杂色）+ `ADBE Tint`（色调） | 为分形杂色添加圆形羽化蒙版并驱动 `Evolution` 动画，再用 `Tint` 将白色映射为 `#F09025`（亮橙）或 `#FAE335`（金黄），混合模式设为 `Add` |
| **AI 逐帧追踪工具** | 手动关键帧 + `运动平滑器` | 在第 0–73 帧每隔 2–3 帧手动拖动空对象至球心，并在击球反弹拐点处逐帧精修，开启线性插值 |

---

## 6. 供应商中立 AE MCP 执行规范

任何兼容 ExtendScript / Adobe After Effects 的自动化 MCP 或代理执行本技能时，必须遵循以下规范：

1. **优先使用 `matchName` 而非本地化显示名称**：添加与定位效果时严禁依赖中英文 UI 文本，统一优先使用内部 `matchName`：
   - 镜头光晕：`ADBE Lens Flare`
   - 发光：`ADBE Glo2`
   - 分形杂色：`ADBE Fractal Noise`
   - 色调：`ADBE Tint`
   - 高斯模糊：`ADBE Gaussian Blur 2`
   - 原生粒子：`CC Particle World`
   - 变换位置属性：`ADBE Transform Group` → `ADBE Position`
2. **第三方插件预检与回退**：在执行前先检查目标 AE 实例是否包含对应第三方插件 `matchName`；若检测缺失，自动切换至第 5 节的纯 AE 原生替代方案，并在结果报告中明确标注已启用原生降级。
3. **关键帧与时间戳校验**：写入 `乒乓球追踪点` 位置关键帧时，按源素材时间基准换算 `time = frameIndex / sourceFps`（而非直接硬编码假设工程 fps 等于源 fps），写完后回读 `numKeys`、首尾帧坐标与 `keyInInterpolationType`。
4. **合成与图层的非破坏性操作**：所有特效叠加均在新建纯色层（`黑色纯色 4`、`黑色纯色 6`）上完成，严禁直接覆盖或修改原始实拍底片图层。
5. **私有 UI 三级退化链**：当需要操作仅限 GUI 的插件弹窗（如 Optical Flares 内部 Preset 预设面板或 Particular Designer）且当前环境无脚本 API 可达时，严格按以下三级顺序退化：
   1. **`ok-use`**：优先调用结构化 UI 自动化定位控件与按钮；
   2. **`computer use`**：若控件树不可访问，退化至基于截图坐标的桌面级键鼠操作；
   3. **`模板/人工清单`**：若上述自动化均不可用或受系统权限限制，直接生成预配置参数清单与分步人工操作说明，交由用户在插件弹窗中一键确认。

---

## 7. 常见排查清单

- **光晕不跟着球走**：检查 `Optical Flares` 的 `Positioning Mode` 是否设为 `Track Lights`，且 `Emitter` 灯光名称是否满足 `Name Starts` 规则。
- **粒子出现一截一截断层**：球速过快时提高 `Particles/sec`（基准 `430`，可按实际球速上调至 `600–1200`），或在 `Particular` 的 `Physics / Emitter` 子项提高子采样。
- **纯色层把原画面挡黑**：确认 `黑色纯色 4` 与 `黑色纯色 6` 的混合模式均已设为 **`相加 (Add)`**（或 `滤色 (Screen)`）。
- **第 73 帧后效果停在半空**：在第 73 帧之后给 `Emitter` 的 `Intensity` 或两个特效层的不透明度 `Opacity` 打关键帧收尾归零。
