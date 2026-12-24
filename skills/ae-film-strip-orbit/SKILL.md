---
name: ae-film-strip-orbit
description: 在 Adobe After Effects 中纯原生制作胶卷环绕/照片胶片 3D 圆柱环绕遮挡效果（Film Strip Orbit / CC Cylinder Photo Wrap）。触发词：胶卷环绕、胶片缠绕、照片环绕、圆柱环绕、CC Cylinder、前后交错环绕、Alpha 轨道遮罩填充、Outside Inside 分层、film strip orbit、photo carousel cylinder、film wrap around subject、After Effects orbit animation。
---

# AE 制作胶卷环绕（Film Strip Orbit）


> 来源教程：B站 **AE胡老师**《【AE教程】AE制作胶卷环绕》（`BV1JeU7z9Efz`）
`[纯 AE 原生]`

本教程完全基于 After Effects 内置 Cycore Effects 透视效果 **CC Cylinder**（`matchName`: `CC Cylinder`）实现，**不需要任何第三方插件**。

> **原生替代方案**：如果目标环境需要更真实的多边折线或带厚度的 3D 胶片，也可在纯原生 AE 中使用多个 3D 图层围绕空对象按等角圆周排布（每张图 `anchorPoint` Z 轴偏移半径后绕 Y 轴均分旋转），或使用表达式将多张照片链接到同一旋转空对象控制器；但对于快速制作连续无缝的胶卷环绕，`CC Cylinder` 仍是效率最高、渲染最轻量的纯原生方案。

![胶卷环绕教程总览与纯原生路线](images/01_overview.jpg)

## 核心核实规格与纠偏

| 项目 | 像素/OCR 核实结果 | 说明与纠偏 |
| --- | --- | --- |
| 视频源录屏规格 | `1920 × 1080`，`30.00 fps`，`167.37s`（5021 帧） | 仅为 B 站录屏文件帧率，**切勿误作工程帧率** |
| AE 工程主合成规格 | `1920 × 1080`，方形像素，**`25.00 fps`** | 预设 `HDTV 1080 25`（00:46.5 合成设置弹窗核实） |
| 主合成时长与背景 | `0:00:20:00`（20 秒），背景色 `#000000` | 25 fps × 20s = 500 帧 |
| 核心效果与路径 | `效果 → 透视 → CC Cylinder` | `matchName`: `CC Cylinder`（内置 Cycore 效果） |
| 关键技巧 | 双层 `CC Cylinder` + `Render: Outside / Inside` | 上层只留外侧前半圈，下层只留内侧后半圈，主体夹在正中 |
| 终稿提亮关键参数 | `Shading → Ambient`: `50.0` → **`84.0`** | 消除背光面发暗，中心亮区从 `#805A60` 提升至 `#BB7F85` |

![AE 合成设置与帧率核实](images/02_comp_settings.jpg)

## 制作步骤

### 1. 构建胶卷预合成（`合成 1`）并填充图片

1. 准备长条形胶卷边框素材（或用形状图层/纯色层制作带齿孔与窗口的胶片框），并建立预合成 `合成 1`。
2. 将待展示的照片素材（教程示例为多张 `.jpeg` / `.jpg`）按顺序置于各自胶片孔位遮罩层的上方，成对排列。
3. 为每张照片层开启 **Alpha 遮罩（Track Matte: Alpha）**，使其精确裁切填满对应的胶片孔位。
4. 胶卷左右两端保持视觉衔接，回到主合成后可根据圆柱卷曲效果微调 `合成 1` 的宽高比以匹配环绕尺寸。

> **原帧色彩采样参考（9×9 中位色）**：胶卷预合成画布亮区 `#F4D8CD`、胶片主色 `#E9A892`、胶片边缘 `#D19587`、辅助底色 `#D6B8AC`。

![胶卷预合成与 Alpha 遮罩填充](images/03_film_strip_precomp.jpg)

### 2. 新建主合成并配置 3D 观察视角

1. 新建主合成 `合成 2`：预设选择 `HDTV 1080 25`（`1920 × 1080`、方形像素、**`25.00 fps`**、持续时间 `0:00:20:00`、背景黑色 `#000000`）。
2. 将 `合成 1` 拖入主合成。
3. 新建 **摄像机 1** 与 **3D 空对象 `[空 1]`**，便于整体观察环绕透视与统一控制视角。

### 3. 添加 `CC Cylinder` 并匹配尺寸与角度

1. 选中 `合成 1` 图层，添加 `效果 → 透视 → CC Cylinder`（`matchName`: `CC Cylinder`）。
2. 根据 5× 放大 OCR 核实的参数演进顺序调整：
   - 初始默认：`Radius (%) = 100.0`、`Render = Full`
   - 放大预览：`Radius (%) = 296.0`、`Render = Full`
   - 匹配 `合成 1` 宽高并初调姿态（01:48）：
     - `Radius (%) = 213.0`
     - `Rotation X = 0x -14.0°`
     - `Rotation Y = 0x -110.0°`
     - `Rotation Z = 0x +27.0°`（终稿阶段微调至 **`0x -56.0°`**）
     - `Render = Full`

![添加透视效果 CC Cylinder 与基础参数](images/04_cc_cylinder_effect.jpg)

### 4. 双层拆分 `Outside` / `Inside` 制作前后交错环绕

无需手动绘制蒙版或逐帧擦除，通过复制一层并用 `Render` 下拉选项即可一键劈开前后半圈：

1. 将已调整好角度的 `合成 1` 图层复制为两层（教程中重命名为上层 `a` 与下层 `b`）。
2. 将中心主体素材（人物抠像、标题文字、Logo 或产品图）夹在 `a` 与 `b` 之间。
3. 保持两层 `CC Cylinder` 的 `Radius`（示例放大至 `314.0`）、`Position` 与 `Rotation` 完全同步，仅修改 **`Render`**：
   - **上层 `a`（前景层）**：设为 **`Outside`**（仅渲染圆柱外侧前半圈，从主体前方穿过）
   - **下层 `b`（背景层）**：设为 **`Inside`**（仅渲染圆柱内侧后半圈，从主体背后绕回）

![双层 Render 拆分原理 Outside 与 Inside](images/05_outside_inside_split.jpg)

最终主合成 5 层时间轴堆叠顺序如下（自上而下）：

1. `摄像机 1`（观察 3D 环绕视角）
2. `[空 1]`（3D 视角与空间控制）
3. `a`（`合成 1` 副本 · `CC Cylinder` · `Render = Outside`）
4. 中心主体素材层（夹在前后半圈之间）
5. `b`（`合成 1` 底层 · `CC Cylinder` · `Render = Inside`）

> **工程同步建议**：制作旋转动画时，推荐用表达式将底层 `b` 的 `CC Cylinder` 旋转与半径属性链接到上层 `a`，防止两半圈错位裂开。

![主合成 5 层时间轴堆叠结构](images/06_timeline_stack.jpg)

### 5. 拉高 `Shading → Ambient` 提亮暗部

`CC Cylinder` 默认受光计算容易导致圆柱背光面与侧边发暗。展开 `Shading` 组，将环境光 `Ambient` 从默认 `50.0` 提升至 **`84.0`**，其余保持默认或按画面质感微调：

| `Shading` 参数 | 调整前（02:36） | 终稿核实值（02:40） |
| --- | --- | --- |
| `Ambient` | `50.0` | **`84.0`** |
| `Diffuse` | `50.0` | `50.0` |
| `Specular` | `50.0` | `50.0` |
| `Roughness` | `0.040` | `0.040` |
| `Metal` | `100.0` | `100.0` |

**像素采样验证**：调整后画面中心中位色由 `#805A60` 提升至 **`#BB7F85`**，暗部层次清晰且色彩更通透（同时旋转角核实为 `Rotation X -14.0°`、`Rotation Y -110.0°`、`Rotation Z -56.0°`）。

![Shading 环境光提亮前后对比](images/07_shading_ambient.jpg)

## 供应商中立 AE MCP 执行规范

使用任何兼容 ExtendScript / JSON 的 AE MCP 后端自动化构建本工程时，遵循以下准则：

1. **优先使用 `matchName`**：添加与访问效果统一使用 `CC Cylinder`（及其内部属性 `matchName` 或索引），避免因中英文界面语言差异导致脚本失败。
2. **显式设定工程帧率**：调用 `app.project.items.addComp("合成 2", 1920, 1080, 1, 20, 25)` 创建主合成，确保帧率为 **`25`** 而非录屏流帧率 `30`。
3. **表达式保持双层严格同步**：为下层 `b` 的 `Radius`、`Rotation X/Y/Z`、`Position` 写入引用上层 `a` 的表达式（如 `thisComp.layer("a").effect("CC Cylinder")("Rotation Y")`），保证单点修改与打关键帧时前后半圈严丝合缝。
4. **私有 UI 兼容与三级退化链**：若当前 AE MCP 后端不支持直接控制某个下拉菜单或面板状态（如特定版本的 `Render` 枚举或轨道遮罩交互），严格按以下顺序退化：
   1. **`ok-use`**：优先调用本地 UI 自动化能力完成下拉选择或面板点击。
   2. **`computer use`**：若 `ok-use` 不可用，退化为视觉驱动的 GUI 鼠标/键盘操作。
   3. **`模板/人工清单`**：若无 GUI 执行权限，生成带完整 `.aep` 结构说明与清晰勾选清单，交由用户在 AE 中手动切换 `Render`（`Outside` / `Inside`）与 `Track Matte`（`Alpha`）。

## 常见问题排查

- **前后半圈转起来出现断层或错位**：检查上层 `a` 与下层 `b` 的图层尺寸、缩放比例、`Position`、`Radius` 和 `Rotation X/Y/Z` 是否完全一致，建议使用表达式单向联动。
- **胶卷圆柱侧面发黑、照片辨识度低**：展开 `CC Cylinder → Shading`，将 `Ambient` 提高至 `80–90`（教程终值 `84.0`），或配合主合成添加环境光进一步提亮。
- **胶片接缝处有明显空白**：回到 `合成 1` 检查胶片左右边缘留白，适当收紧宽度或增加首尾重复图片单元后再回到主合成查看闭合度。
