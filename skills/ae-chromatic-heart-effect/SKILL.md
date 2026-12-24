---
name: ae-chromatic-heart-effect
description: 在 Adobe After Effects 中制作崩坏炫彩 3D 玻璃心脏效果（反射贴图黑白化预处理、Element 3D 导入 heart.obj 折射玻璃材质与自定义环境贴图、35mm 摄像机、SSAO 环境光吸收、Holographic Foil 全息虹彩条纹、Deform 锥化心跳挤压形变、Group 2 环形金属线条）。触发词：崩坏炫彩心脏、炫彩心脏、全息玻璃心脏、3D 心脏特效、折射心脏、Holographic Foil、Element 3D 心脏、chromatic heart、iridescent heart、glitched rainbow heart、3D glass heart AE。
---

# AE 制作崩坏炫彩心脏


> 来源教程：B站 **AE胡老师**《【AE教程】AE制作崩坏炫彩心脏》（`BV1YXCRzqEzK`）
`[需插件: Element 3D v2.2.3, Holographic Foil]`

> **说明**：本效果以 **Video Copilot Element 3D**（简称 E3D）为核心三维渲染容器，并叠加风格化插件 **Holographic Foil** 产生高频虹彩条纹。若环境未安装对应第三方插件，请直接参考文末「无第三方插件原生替代方案」。

![总览与最终成片预览](images/01_overview.jpg)

---

## 工程规格与核验纠偏

| 项目 | 实测终值 | 核验说明 |
| --- | --- | --- |
| 主合成（合成 2） | `1920 × 1080`，方形像素，8 bpc | 新建「合成 2」，放置黑色纯色层挂载 E3D |
| 工程帧率 | **`25.00 fps`** | 教程录屏文件为 `30.00 fps`，但 **AE 工程合成实为 `25 fps`**，勿混淆 |
| 合成时长 | `00:00:30:00` | 合成 1 与贴图合成均为 30 秒 |
| 反射贴图合成 | `700 × 1050`，`25.00 fps` | 由原始紫蓝炫彩贴图单独建合成预处理 |
| 摄像机 | `35 mm` 预设 | 固定观察角度后再调节环境旋转 |
| 主体模型（Group 1） | 卡通心脏 OBJ（顶点 `9027` / 面数 `3009`） | 自备 `heart.obj` 或低多边形心脏模型 |
| 环绕线条（Group 2） | E3D 内置圆柱 `Cylinder`（顶点 `1020` / 面数 `480`） | 粒子复制 `16` 个形成错落金属环绕线 |

### 像素采样主色板

取自成片最终帧（`t=05:48`）心脏高光饱和像素的 K-Means 聚类结果：

- 蓝紫主光：`#8084DA`（27.4%）
- 冰蓝反光：`#7CB6D7`（20.5%）
- 电紫过渡：`#A256DF`（18.0%）
- 玫紫暗部：`#A362B0`（14.6%）
- 粉紫高光：`#CB89E0`（13.5%）
- 暗红点缀：`#8F3941`（6.0%）

---

## 制作流程总览

![五阶段复刻管线与层级结构](images/02_workflow.jpg)

---

## 分步制作指南

### 步骤 1：反射贴图黑白化预处理（`t=00:21–01:21`）

直接使用整张炫彩图作为环境贴图会让玻璃表面颜色过杂、失去高级感。教程先将素材单独拖成 `700 × 1050` 合成，大部分区域处理为高对比黑白，仅用羽化蒙版保留一小块炫彩区域供后续折射反射。

![反射贴图黑白化与局部炫彩保留](images/03_reflection_map.jpg)

1. 将原始紫蓝反光贴图（主色 `#9A93DE` / `#7578D7` / `#C7AAE1`）新建为独立合成（`700 × 1050`、`25.00 fps`）。
2. 新建「调整图层 1」，用矩形蒙版框选需要变为黑白的区域，并适当添加蒙版羽化。
3. 在「调整图层 1」上按顺序添加三个原生效果：
   - **色调（Tint）**：将黑色映射到 `#000000`，将白色映射到 `#FFFFFF`，着色数量 `100.0%`。
   - **快速方框模糊（Fast Box Blur）**：模糊半径 `28.0`，迭代 `3`，模糊方向「水平和垂直」，勾选「重复边缘像素」。
   - **曲线（Curves）**：RGB 通道整体向上拉亮，扩大白色高光面积，形成干净利落的明暗分界。

### 步骤 2：Element 3D 导入心脏与 Glass 折射材质（`t=01:24–02:30`）

![Element 3D 导入心脏与 Glass 折射材质](images/04_e3d_heart_material.jpg)

1. 新建主合成「合成 2」（`1920 × 1080`、`25.00 fps`、`00:00:30:00`）。
2. 新建纯色层「黑色纯色 1」（与合成同尺寸），添加效果 **Element**（v2.2.3）。
3. 在 AE 效果控件中展开 `Custom Layers → Custom Texture Maps`，将「采样图层 1 / 图层 1」指向步骤 1 处理好的贴图合成。
4. 点击 `Scene Setup` 进入 E3D 场景编辑器，点击「导入」载入准备好的心脏模型 `heart.obj`（顶点 `9027` / 面数 `3009`）。
5. 在右侧材质库 `Materials → Physical` 中选择 **`Glass`** 材质赋予心脏，突出透明折射与棱角分明的切面反光。
6. 点击顶部「环境贴图」按钮，在弹窗纹理源中选择「自定义图 1」，并适度调高弹窗内的 **伽玛（Gamma）**（高于默认 `2.20`），压暗中间灰阶，使心脏表面出现零碎、锐利的高光反射斑块。
7. 确认无误后点击 `OK` 返回 AE 时间轴。

### 步骤 3：35mm 摄像机、环境旋转与 SSAO（`t=02:33–03:03`）

![35mm 摄像机、环境光旋转与 SSAO 暗部层次](images/05_env_and_ao.jpg)

1. 在「合成 2」中新建摄像机，预设选择 **`35 mm`**。
2. 回到「黑色纯色 1」的 Element 效果控件，展开 `Render Settings → Environment`：
   - **曝光（Exposure）**：`0.13`
   - **伽玛（Gamma）**：`3.53`
   - **照明变化（Lighting Influence）**：`25.0%`
   - **Rotate Environment（环境贴图旋转）**：`X = +61.0°`、`Y = +69.0°`、`Z = -21.0°`（后续可根据高光分布微调至 `-5.0°` 左右）
3. 展开 `Render Settings → Ambient Occlusion（环境光吸收）`：
   - 勾选 **启用 AO**
   - 模式设为 **`SSAO`**
   - **强度（Intensity）**：`3.9`（加深心脏凹陷与暗部层次）

### 步骤 4：叠加 Holographic Foil 全息虹彩（`t=03:09–03:30`）

在 E3D 之后直接为「黑色纯色 1」叠加风格化插件 **Holographic Foil**，将玻璃反射转为高频炫彩卡通条纹。

![Holographic Foil 虹彩参数与滤色叠加](images/06_holo_foil_params.jpg)

在 `效果 → 风格化 → Holographic Foil` 中设置以下实测终值：

| 参数 | 实测终值 | 说明 |
| --- | --- | --- |
| Preset | `Classic Rainbow` | 经典彩虹预设 |
| Output | `Final` | 输出最终合成结果 |
| Back Face | `Two-Sided` | 双面参与计算 |
| Enable Iridescence | 勾选开启 | 启用虹彩层 |
| Intensity | `134.0%` | 强化炫彩亮度 |
| Blend Mode | `Screen`（滤色） | 与玻璃底色柔和叠加 |
| Wheel Preset | `Rainbow` | 彩虹色轮 |
| Hue Offset | `0.0°` | 默认起始色相 |
| Saturation | `100.0%` | 饱和度（范围 `0–200%`） |
| Contrast | `100.0%` | 对比度（范围 `0–200%`） |
| **Color Frequency** | **`21.40`** | 核心参数：由默认 `1.50` 大幅拉高，形成密集卡通色带 |
| Color Angle | `+47.0°` | 调节色带倾斜方向（初始约 `+45.0°`） |

### 步骤 5：Group 1 锥化变形营造心跳挤压感（`t=03:39–04:12`）

直接对心脏做普通缩放（Scale）显得僵硬，改用 Element 3D 的 **Deform → Taper（锥化）** 更贴近心脏的挤压与膨胀轮廓。

![Group 1 锥化变形打造心跳挤压感](images/07_taper_deform.jpg)

展开 `Group 1 → Particle Look → Deform`：

- 勾选 **Enable（启用）**
- 展开 **Taper（锥化）**，勾选 **Enable（启用）**
- **Amount（数量）**：`-0.4`（负值形成下部/中部膨胀感，调试过程中由 `-0.3` 调至 `-0.4`）
- **Curve（曲线）**：`0.1`
- 勾选 **Symmetry（对称）**
- 若需制作跳动动画，可对 `Amount` 在 `-0.4` 与 `0.0` 之间打周期性缓动关键帧。

### 步骤 6：Group 2 环形金属线条（`t=04:18–05:48`）

![Group 2 环形金属线条与最终成片](images/08_group2_rings.jpg)

1. 重新进入 E3D 的 `Scene Setup`，在顶部「创建」中新增内置几何体 **圆柱（Cylinder）**（顶点 `1020` / 面数 `480`），拖入 **`Group 2`**。
2. 给圆柱赋予 `Materials → Physical → Chrome`（金属铬）材质；可在材质面板中略微提亮漫射颜色，让金属高光更有层次。
3. 返回 AE 面板，展开 **`Group 2 → Particle Replicator`**：
   - **Particle Count（粒子量）**：`16`
   - **Replicator Shape（复制形状）**：`Ring`（环形）
   - **Position XY**：`960.0, 570.0`（相对画面中心 `960, 540` 略向下移，贴合心脏下半部）
   - **Position Z**：`0.0`
   - **Shape Scale（形状缩放）**：`2.60`
   - **Particle Order**：`Random`（随机）
   - **Random Seed**：`5000`
4. 展开 **`Group 2 → Particle Look`**：
   - **Particle Size**：`10.00`
   - **Size Random（粒子大小随机）**：`75.0%`（形成粗细错落）
   - **Orientation（方向）**：`Along Surface`（沿着表面）
   - **X Rotation Particle**：`+60.0°`（`Y = 0.0°`、`Z = 0.0°`）
   - **Rotation Random（旋转随机）**：`+112.0°`（打破整齐感，增强崩坏张力）

---

## 无第三方插件原生替代方案

若当前环境未安装 **Element 3D** 或 **Holographic Foil**，可按以下纯 AE 原生方案近似复刻：

1. **替代 Holographic Foil（炫彩虹彩层）**：
   - 复制一层心脏渲染图层，混合模式改为 **`Screen`（滤色）**。
   - 添加原生 **色光（`ADBE Colorama`）**，输出循环选彩虹预设，调节相位偏移（Phase Shift）模拟高频色带。
   - 或添加原生 **查找边缘（`ADBE Find Edges`）** 并反相，叠加 **四色渐变（`ADBE 4ColorGradient`）**（`#8084DA`、`#7CB6D7`、`#A256DF`、`#CB89E0`）提取炫彩轮廓高光。
2. **替代 Element 3D（心脏与环绕线）**：
   - **心脏主体**：在 AE 高版本（2024+）启用 Advanced 3D 渲染器直接导入 `.obj` / `.glb` 模型并赋予玻璃质感材质与环境光；旧版本可用预处理的心脏透明底 PNG/视频配合 **CC Glass** / **Displacement Map** 制造伪折射起伏。
   - **环绕金属线条**：使用原生 **形状图层（Shape Layer）** 绘制描边圆环或短弧线，启用 3D 图层并围绕心脏旋转 `X +60°`，添加 **修剪路径（Trim Paths）** 与 **渐变填充/CC Light Sweep** 模拟金属扫光。
   - **心跳挤压形变**：对心脏图层添加原生 **凹凸（`ADBE Bulge`）** 或 **液化/网格变形（`ADBE Mesh Warp`）** 关键帧替代 Taper 锥化。

---

## 供应商中立 AE MCP 执行规范

使用任何支持 ExtendScript / Scripting 的 AE MCP 后端自动化构建本工程时，优先使用官方 `matchName` 而非本地化显示名称，避免中英文 AE 版本差异报错：

### 核心原生效果 `matchName` 对照表

| 步骤 / 用途 | 中文显示名 | 推荐 `matchName` | 关键属性设置 |
| --- | --- | --- | --- |
| 贴图黑白化 | 色调 | `ADBE Tint` | Amount to Tint = `100` |
| 贴图柔化 | 快速方框模糊 | `ADBE Box Blur2` | Blur Radius = `28`, Iterations = `3` |
| 贴图提亮 | 曲线 | `ADBE CurvesCustom` | RGB 提亮拉升白色高光 |
| 原生替代虹彩 | 色光 | `ADBE Colorama` | Output Cycle = 彩虹色阶 |
| 原生替代轮廓 | 查找边缘 | `ADBE Find Edges` | Invert 勾选配合滤色 |
| 原生替代四色 | 四色渐变 | `ADBE 4ColorGradient` | `#8084DA` / `#7CB6D7` / `#A256DF` / `#CB89E0` |
| 原生替代挤压 | 凹凸 | `ADBE Bulge` | Bulge Height 关键帧驱动呼吸感 |

### 自动化执行与三级 UI 退化链

Element 3D 的 `Scene Setup`（导入 `heart.obj`、切换 `Glass`/`Chrome` 材质、编辑环境贴图 Gamma）属于插件内部模态弹窗，标准 ExtendScript 无法直接写入其内部节点状态。执行时请遵循三级退化链：

1. **第一级：`ok-use`（无头/语义脚本优先）**
   - 自动创建 `700 × 1050`（`25 fps`）贴图合成、调整图层、羽化蒙版及 `ADBE Tint` / `ADBE Box Blur2` / `ADBE CurvesCustom` 效果与参数。
   - 自动创建主合成 `1920 × 1080`（`25 fps`、`30 s`）、`35 mm` 摄像机、黑色纯色层。
   - 检测已安装的插件 `matchName`（通过 `app.effects` 枚举），自动挂载 E3D 与 `Holographic Foil` 并写入外层可脚本化属性（`Exposure`、`Gamma`、`SSAO`、`Color Frequency`、`Taper`、`Group 2` 环形粒子参数）。
2. **第二级：`computer use`（桌面 UI 自动化兜底）**
   - 若需操作 E3D 内部 `Scene Setup` 模态窗口（导入 OBJ 模型、赋予 `Glass` / `Chrome`、设置环境贴图 Gamma），在确认用户已打开工程且屏幕就绪后，通过桌面 UI 自动化逐步点击完成。
3. **第三级：`模板/人工清单`（零风险交付）**
   - 若无桌面控制权限或插件缺失，则先落盘已完成原生预处理和外层效果挂载的 `.aep` 工程（或 ExtendScript 构造脚本），并向用户输出简洁的 4 步人工操作清单：
     1. 在 E3D `Scene Setup` 中导入 `heart.obj` → Group 1 → 赋予 `Physical / Glass` 材质。
     2. 环境贴图选择「自定义图 1」→ 调高 Gamma 至高光呈零碎斑块。
     3. 创建内置圆柱 → Group 2 → 赋予 `Physical / Chrome` 材质并微提亮漫射色。
     4. 确认渲染结果后微调 `Holographic Foil` 的 `Color Angle` 与 Group 2 的 `Shape Scale`。

---

## 常见问题排查

- **心脏表面反光过花、变成一团糊彩**：检查步骤 1 的贴图合成是否已转为黑白为主，以及 E3D 环境贴图弹窗中的 Gamma 是否足够高。
- **添加 Holographic Foil 后画面过暗或条纹太稀疏**：确认 `Blend Mode` 为 `Screen`、`Intensity` 在 `134.0%` 左右，并将 `Color Frequency` 从默认 `1.50` 拉高至 `21.40`。
- **Group 2 金属线条太整齐像栅栏**：检查 `Size Random` 是否设为 `75.0%`、`Orientation` 是否为 `Along Surface`、并同时开启 `X Rotation Particle +60.0°` 与 `Rotation Random +112.0°`。
- **帧率对不上参考视频节奏**：牢记教程工程本身为 **`25 fps`**，而非录屏文件显示的 `30 fps`。
