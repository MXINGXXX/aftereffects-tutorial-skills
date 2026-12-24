---
name: ae-compass-underwater-bubbles
description: 在 Adobe After Effects 中复刻崩坏罗盘沉入水底与 3D 环绕气泡效果（Element 3D 2.2.3 + Trapcode Particular Rising Bubbles 预设 + 双层夹心深度遮挡）。触发关键词：崩坏罗盘、水下气泡、沉入水底、Element 3D 玻璃材质、Trapcode Particular 3D模型发射器、前后夹心遮挡、SSAO、Form in Particular、Rising Bubbles、compass underwater bubbles、underwater sinking object、depth interleaving bubbles。
---

# 崩坏罗盘水下气泡效果

`[需插件: Element 3D + Trapcode Particular]`

> **来源教程**：B 站 UP 主 AE胡老师《【AE教程】AE制作崩坏罗盘水下气泡效果》（`BV1icyPzPEXy`，总时长约 07:30）。  
> **核实说明**：本 Skill 所有参数、帧率、色彩与混合模式均经本地帧级裁剪放大、中文 OCR 与 RGB/HEX 像素采样双重核验。

![成品效果总览与实测水下青蓝色系](images/01_overview_palette.jpg)

## 插件依赖与无第三方插件原生替代方案

- **教程原配插件**：
  - **Element 3D（`Element 2.2.3`，Video Copilot）**：加载并渲染 3D 罗盘模型（`.obj`），赋予玻璃折射与环境光吸收。
  - **Trapcode Particular（Red Giant / Maxon，含 `Form in Particular` 与 Designer）**：以 3D 模型表面作为粒子发射器生成上升水下气泡，并利用 `可见性` 深度裁剪实现前后穿插。
- **无第三方插件原生替代方案**：
  - **主体**：After Effects 2024+ 可使用 **Advanced 3D** 渲染器直接导入 `.obj/.glb` 罗盘模型，搭配原生环境光（Environment Light）与投影；旧版本可用多层 PSD/PNG 分层伪 3D 旋转（表盘/玻璃盖/指针/边框沿 Z 轴错开 2–8 px）。
  - **气泡**：新建两层纯色分别添加原生 **`Foam`（泡沫）** 或 **`CC Particle World`**（自定义水滴精灵贴图，重力设为负值向上浮升），手动调整 Z 轴位置或使用 **`Z 深度` / 形状蒙版** 在主体前后拆分两层气泡并设为 **`屏幕`（Screen）** 混合模式。
  - **水下氛围**：添加调整图层叠加青蓝色渐变映射（`Tint` / `Tritone`），暗部 `#0F2234`、中调 `#386898`、高光 `#6FAAC9`，再叠加柔和 `Fractal Noise` 焦散光波层（`Screen` / `Overlay`）。

## 工程规格与像素实测色板

| 项目 | 像素核实终值 | 备注与纠偏 |
| --- | --- | --- |
| 视频录屏规格 | `1920 × 1080` · `30.00 fps` · `07:29.7` | B 站成片/录屏帧率 |
| AE 合成设置 | `1920 × 1080` · **`25 fps`** · `00:00:30:00` | **纠偏**：工程为 `25 fps` 无丢帧（非录屏 `30 fps`） |
| 像素长宽比 / 背景色 | 方形像素 · 黑色 `#000000` | 8bpc 分辨率完整 |
| 摄像机 | 双节点摄像机 · **`35.00 mm`** | 胶片大小 `36.00 mm`（水平） |
| 片头水下平均色 | `#38668E` / `#36678D` | 深海青蓝主基调 |
| 水体主色 / 中调 | `#4888B8`（20.5%）/ `#386898`（13.0%） | 暗蓝背景 `#284868`（11.1%） |
| 暗部 / 水波高光 / 气泡高光 | `#0F2234` / `#6FAAC9` / `#BBD4F3` | `Lo10` / `Hi98` 实测采样 |

![合成设置与 35mm 双节点摄像机](images/02_comp_and_camera.jpg)

## 分步制作流程

### 1. 创建主合成与 35mm 双节点摄像机

1. 新建主合成（`合成 1`）：预设 `HD · 1920 × 1080 · 25 fps`，持续时间 `00:00:30:00`，背景色 `#000000`。
2. 新建 **双节点摄像机**（`摄像机 1`），预设选择 **`35 mm`**（焦距 `35.00 mm`，胶片大小 `36.00 mm` 水平度量）。

### 2. 导入 3D 罗盘并重构 Element 3D 玻璃材质

![Element 3D 2.2.3 玻璃材质与幽蓝反射](images/03_e3d_glass_material.jpg)

1. 新建纯色层（`白色纯色 1`），添加 **Element 3D（`Element 2.2.3`）**，进入 **Scene Setup**。
2. 导入 3D 罗盘模型（教程使用 `luopan ok.obj`）。若模型过小，启用 `正常大小`（Normalize Size）或在外部调整群组缩放。
3. **手动替换玻璃材质**：VRay 导出的玻璃材质（`3d66_VRayMtl_34022210_07`）无法直接继承透明折射，需从内置材质库将 **`Glass`** 拖到表镜槽位。
4. 调节 `Glass` 关键参数：
   - **混合模式**：教程口播建议 `叠加`（初始面板为 `混合`，按场景光感选择 `叠加` 或 `屏幕`）。
   - **菲涅尔 / 菲涅尔偏移**：`0.00` / **`0.50`**，增强边缘反射层次。
   - **光泽度（Glossiness）**：由 `85.0%` 提升至 **`100.0%`**。
   - **环境贴图（Environment）**：选择 **`Basic_2K_01`**（偏水底青蓝冷色调），并把反射颜色微调为幽蓝冷色。
5. 点击确定返回主合成，在效果控件展开 **`群组 1` → 创建群组空对象**，生成 **`群组 1 Null`** 用于驱动罗盘位姿与关键帧动画。

### 3. 设置 E3D 环境光吸收（SSAO）与物理环境

![E3D 渲染设置：SSAO 环境光吸收与物理环境](images/04_e3d_ssao_lighting.jpg)

在 `白色纯色 1` 的 Element 3D 效果控件 → **`渲染设置`** 中完成以下像素核实配置：

| 参数组 | 参数名 | 核实终值 | 作用 |
| --- | --- | --- | --- |
| 环境光吸收 | 启用 AO | 勾选 | 增强罗盘表盘凹槽与刻度立体感 |
| 环境光吸收 | AO 模式 | **`SSAO`** | 屏幕空间环境光吸收 |
| 环境光吸收 | SSAO 强度 / 采样 | **`2.0`** / **`8`** | 多重采样保持 `0` |
| 物理环境 | 曝光 / 伽玛 | **`1.41`** / **`1.64`** | 初始值均为 `1.00` |
| 物理环境 | 照明强化 | **`25.0`** | 提升水下漫反射亮度 |
| 物理环境 | 旋转环境贴图 X / Y / Z | **`+39.0°`** / **`+21.0°`** / **`+15.0°`** | 旋转高光避开死黑角度 |

- **模型尺寸匹配（纠偏记录）**：在匹配气泡轮廓时，实际是在 **Element 3D → `群组 1` → `粒子样式` → `1.粒子大小`** 由 `8.00` 微调为 **`7.00`**（并非修改 Particular 的粒子大小）。

### 4. 配置 Trapcode Particular 上升气泡与 3D 模型发射器

![Trapcode Particular 上升气泡预设与 3D 模型发射器](images/05_particular_rising_bubbles.jpg)

1. 将同一份 `luopan ok.obj` 拖入 AE 项目面板，在导入对话框选择 **`3D Models for use with Trapcode`**。
2. 将导入的 `[luopan ok.obj]` 拖入主合成（可放在最底层并关闭小眼睛隐藏，仅作发射器引用）。
3. 新建纯色层（重命名为 `前面的`），添加 **Trapcode Particular**，点击打开 **Designer**。
4. 在预设面板进入 **`Form Behaviors`** → 选择 **`Rising Bubbles`**（上升气泡）预设并点击应用。该预设会自动导入精灵贴图 `Water Drop 6 Still.png` 与 `Water Drop 5 Still.png`，并包含 **`主要系统`（Primary）** 与 **`系统 2`（S2）**。
5. 将发射器从默认 `盒子`（Box）改为 **`3D 模型`（3D Model）**，并在 **`模型发射器`** 中选择 `luopan ok.obj`（`发射器行为` 为 **`Form in Particular`**）。
6. 关键发射参数参考（像素核实）：
   - **粒子/秒**：主要系统 `1000` ｜ S2 系统 `5432`
   - **发射器大小 XYZ（联动）**：`255`
   - **扩展方向**：`20.0` ｜ **速率**：`100.0` ｜ **速率随机**：`20.0`
   - **口播/画面纠偏**：教程在 `t_03m42s` 口播提到「把系统 2 暂时关闭」，但实际界面仍保持双系统可见（`5,567 粒子可见 / 7,262 粒子总数`）并继续调节 S2 发射器参数。复刻时若显卡吃紧可关闭 S2 仅留主系统，追求层次则保留双系统。

### 5. 创建 Particular 控制器并绑定至 E3D 罗盘空对象

![控制器绑定：气泡发射器 1:1 跟随罗盘运动](images/06_null_rig_parenting.jpg)

1. 在 Particular 的 **`发射器` → `Null`** 栏点击 **`创建 Null`**，自动生成 **`Particular ((1) 主要系统 Null)`**。
2. 展开该空对象的 **位置（Position）** 属性，从默认偏移手动归中至合成中心 **`[960.0, 540.0, 0.0]`**。
3. 在时间线「父级和链接」列，将 `Particular ((1) 主要系统 Null)` 绑定到 **`群组 1 Null`**（E3D 罗盘控制器）。
4. 之后只需在 **`群组 1 Null`** 上为位置和旋转打关键帧（模拟罗盘沉入水底、缓慢翻滚），气泡发射器即会与 3D 罗盘 1:1 同步运动。

### 6. 核心夹心遮挡（Depth Interleaving）与终帧混合模式

![核心夹心遮挡架构：前后双层气泡包裹 3D 罗盘](images/07_depth_interleaving_stack.jpg)

为避免所有气泡全部浮在罗盘前方或全部被罗盘遮住，将 Particular 层复制为前后两层，把 E3D 罗盘层夹在中间，通过 **`可见性`（Visibility）** 的深度消失值切分前后景：

| 图层顺序（从上到下） | 图层名称 | 混合模式 | `远处消失` | `远处开始淡出` | `近处消失` | `近处开始淡出` |
| --- | --- | --- | --- | --- | --- | --- |
| 1 | `Particular ((1) 主要系统 Null)` | 正常 | — | — | — | — |
| 2–3 | `Water Drop 6/5 Still.png`（精灵源层） | 正常（隐藏） | — | — | — | — |
| 4 | `群组 1 Null (47)` | 正常 | — | — | — | — |
| 5 | `摄像机 1` | — | — | — | — | — |
| **6（前层气泡）** | **`前面的`** | **`屏幕`（Screen）** | **`1500`** | `19000` | `1` | `10` |
| **7（主体罗盘）** | **`[白色纯色 1]`（Element 3D）** | `正常` | — | — | — | — |
| **8（后层气泡）** | **`前面的 2`** | `正常` | **`74100`** | `19000` | **`1500`** | `10` |
| 9（发射器源） | `[luopan ok.obj]` | 正常（隐藏） | — | — | — | — |

- **混合模式纠偏**：教程在 `t_06m36s` 口播说把前方气泡层改成「叠加」模式，但 **终帧像素核验（`t_07m12s` / `t_07m24s`）实际使用的混合模式是 `屏幕`（Screen）**。`屏幕` 能在黑底上无损保留气泡透明高光，比 `叠加` 更适合作为水下亮部叠加。

### 7. 水底氛围收尾与模型选型建议

- 在底层叠加水下背景素材或青蓝色渐变背景（参考色板 `#0F2234` → `#386898` → `#6FAAC9`），并可在顶层加调整图层微调冷青色调。
- 教程结尾提示：模型细节直接决定成片精致度，建议尽量选用雕刻丰富、表盘与玻璃盖分件清晰的 3D 罗盘模型。

## 供应商中立 AE MCP 执行规范

使用任何兼容 After Effects 的 MCP 服务端自动化构建本工程时，应优先使用 **AE `matchName`** 定位效果与属性，避免因中英文界面语言差异导致属性寻址失败：

| 目标对象 | 推荐定位方式（`matchName` / 属性路径） | 关键赋值 |
| --- | --- | --- |
| 主合成 | `app.project.items.addComp(...)` | `width=1920, height=1080, pixelAspect=1, duration=30, frameRate=25` |
| 双节点摄像机 | `comp.layers.addCamera("摄像机 1", [960, 540])` | `ADBE Camera Zoom` 按 `35mm / 36mm` 传感器换算（约 `1866.67 px`） |
| E3D 空对象 | `ADBE Null Layer` / 插件内部 `Create Group Null` | 作为顶层运动控制器打位置/旋转关键帧 |
| Element 3D | `VIDEOCOPILOT 3DArray` | Scene Setup 需走 UI 或预设 `.e3d` 文件；属性端调 `Group 1 Particle Size = 7.0`、`SSAO Enable = true`、`SSAO Intensity = 2.0`、`Exposure = 1.41`、`Gamma = 1.64` |
| Trapcode Particular | `tc Particular` | 前层：`Visibility Far Vanish = 1500` + `BlendingMode.SCREEN`；后层：`Visibility Near Vanish = 1500`、`Far Vanish = 74100` |
| 父子级绑定 | `particularNull.parent = group1Null` | 绑定前先设 `particularNull.property("ADBE Transform Group").property("ADBE Position").setValue([960, 540, 0])` |

### 私有 UI 三级退化链

由于 **Element 3D Scene Setup** 与 **Trapcode Particular Designer** 属于插件私有模态对话框，标准 ExtendScript / `matchName` 无法直接点击其内部材质库或预设浏览器。自动化执行时必须严格按以下三级顺序退化：

1. **第一级：`ok-use`（专用 UI 自动化工具）**  
   通过受控窗口定位与点击操作，在 Scene Setup 内加载 `luopan ok.obj` 与 `Glass` 材质，在 Particular Designer 内选中 `Form Behaviors → Rising Bubbles` 并点击应用。
2. **第二级：`computer use`（通用屏幕视觉操作）**  
   若 `ok-use` 未安装或控件树无法暴露私有 OpenGL 界面，退化为基于截图坐标的视觉点击与键盘输入完成上述模态窗口配置，并在关闭弹窗后回读合成状态校验。
3. **第三级：`模板 / 人工清单`**  
   若当前环境禁止 GUI 接管或未授权插件许可证，直接输出可复用的 `.aep` 工程骨架（含 `25 fps` 合成、`35 mm` 摄像机、居中空对象父子级链路、前后双层纯色与 `屏幕` 混合模式）并附带简洁人工操作清单，由用户仅需在两个模态弹窗内完成：① 导入 `luopan ok.obj` 并拖入 `Glass` 材质；② 在 Designer 应用 `Rising Bubbles` 并选择 `3D Model = luopan ok.obj`。
