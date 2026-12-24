---
name: ae-glowing-xmas-tree-particles
description: 使用 After Effects 制作 3D 螺旋发光金色圣诞树粒子动画（含主体流光条纹 Streaklet、大小金色光斑、抠像雪花精灵粒子与顶部追踪灯光星芒光晕）。触发关键词：圣诞树粒子、发光圣诞树、螺旋粒子圣诞树、金色粒子树、雪花精灵粒子、圣诞开场、AE 圣诞特效、glowing christmas tree particles、spiral particle tree、Trapcode Particular christmas tree、Optical Flares track lights、AE holiday VFX。
---

# AE 绚丽圣诞树粒子

`[需插件: Trapcode Particular, Video Copilot Optical Flares]`

源教程：**AE胡老师**《【AE教程】AE制作绚丽圣诞树粒子》（`BV17fUjzmEuG`）。本技能基于逐帧中文 OCR 与局部像素采样核验编写，严格区分视频录屏帧率与 AE 工程合成帧率。

![成片效果与五层结构总览](images/01_overview_hero.jpg)

## 核心工程规格（像素核验）

| 项目 | 核验值 | 说明 |
| --- | --- | --- |
| 视频录屏规格 | `1920×1080`，`30.00 fps`，`535.97 s` | 仅代表源视频封装参数，非 AE 工程帧率 |
| AE 合成（`合成 1`） | `1920×1080`，像素比 `1.00`，**`25.00 fps`** | 实证取自项目面板（切勿误设为 30 fps） |
| 合成时长 | `0:00:15:00`（15 秒） | 粒子生命值 `6 s`，确保收尖时底部螺旋仍留存 |
| 必需第三方插件 | Trapcode Particular、Video Copilot Optical Flares | 详见文末「无第三方插件时的原生替代方案」 |
| 内置原生效果 | 抠像 → 提取（`ADBE Extract`） | 用于去除雪花素材背景底色 |

## 像素采样真实配色（RGB / HEX）

| 视觉角色 | HEX | RGB | 采样位置与用途 |
| --- | --- | --- | --- |
| 深暖黑背景 | `#0C0805` | `(12, 8, 5)` | 成片暗部底色 |
| 暗金光斑阴影 | `#A36E20` | `(163, 110, 32)` | L2 / L3 散开光斑边缘暗调 |
| 金斑中调 | `#C98F23` | `(201, 143, 35)` | 大光斑主色，避免抢主金丝焦点 |
| 主体金丝中调 | `#ECD050` | `(236, 208, 80)` | L1 Streaklet 螺旋丝带主色 |
| 雪花高光 | `#EDD764` | `(237, 215, 100)` | L4 雪花 Sprite 精灵暖金着色 |
| 核心白金高光 | `#FFFEEE` | `(255, 254, 238)` | 树顶星芒与线条交叠过曝中心 |

## 制作流程（五层叠加架构）

### 步骤 1：搭建 3D 空对象与灯光螺旋锥轨迹

![合成参数与空对象螺旋轨迹原理](images/02_comp_and_null_spiral.jpg)

1. 新建合成 `合成 1`：`1920×1080`，`25.00 fps`，时长 `0:00:15:00`。
2. 新建 **空对象**（`空 1`，开启 3D 开关），再新建 **点光源/灯光** 并重命名为 **`发射器`**。
3. 复制 `空 1` 位置 `(960.0, 540.0, 0.0)` 粘贴给 `发射器`，随后在 X 轴拉开半径偏移（教程实测相对偏移约 `+503.8 px`），再将 `发射器` 的父级链接到 `空 1`。
4. 为 `空 1` 的 **位置（Y 轴）**、**Y 轴旋转** 与 **缩放** 添加关键帧，形成自下而上收尖的 3D 圆锥螺旋：
   - 起点：位置 `(960.0, 540.0, 0.0)`，缩放 `100%`，Y 旋转 `0x + 0.0°`。
   - 中段过渡（约 1/2 处）：缩放收至约 `55.8%`，Y 旋转约 `1x + 119.3°`。
   - 末段收尖：Y 坐标上移（`< 540`），缩放收至约 **`4.6%`**，Y 旋转约 **`2x + 339.8°`**（接近 3 整圈）。

> **原理提示**：只有同时改变「高度（Y 位移）+ 半径（缩放）+ 角度（Y 旋转）」，父子级绑定的灯光才会走出干净的 3D 圣诞树锥形螺旋轨迹。

### 步骤 2：第 1 层 — 主体金色流光条纹（Streaklet）

![第1层主体金色条纹参数核验](images/03_layer1_streaklet.jpg)

1. 新建纯色层（示例命名 `par`），添加 **Trapcode Particular**。
2. 发射器（Emitter）：
   - **Emitter Type（发射器类型）**：`Light(s)`（灯光(s)），自动绑定 `发射器`。
   - **Velocity / Velocity Distribution / Velocity from Motion / Emitter Size Z**：全部归 **`0`**（确保粒子牢牢吸附灯光路径，不四散）。
   - **Particles/sec（粒子/秒）**：初调 `950` → 过渡 `580` → 终调加密至 **`1590`**，防止螺旋线条出现断层。
3. 粒子（Particle）：
   - **Life [sec]（生命[秒]）**：**`6`**（Life Random `0%`）。
   - **Particle Type（粒子类型）**：**`Streaklet`（条纹）**。
   - **Streak Feather（条纹羽化）**：**`50.0`**。
   - **Streak Count（条纹数）**：初设 `7` → 终调 **`10`**。
   - **Streak Size（条纹大小）**：初设 `3` → 终调加宽以增强丝带饱满度。
   - **Size（大小）**：初设 `38.0` → 终调 **`71.0`**。
   - **Opacity（不透明度）**：`100.0`，Color 调整为暖金色（参考 `#ECD050`）。
   - 叠加方式：使用相加/叠加混合模式增强光线穿透感。

### 步骤 3：第 2 / 3 层 — 大小金色光斑粒子层次

![第2/3层大小金色光斑对比](images/04_layer2_3_bokeh_dots.jpg)

1. **第 2 层（大光斑）**：新建或复制纯色层，添加 **Trapcode Particular**：
   - **Emitter Type**：`Light(s)`，**Particles/sec**：**`100`**，**Emitter Size Z**：**`155`**。
   - 给予轻微发射速度与惯性，使光斑离开轨迹后缓缓散开并带有微动（避免完全静止）。
   - **Life**：**`6`** s；**Particle Type**：球体 / 羽化球体（羽化 **`50.0`**）。
   - **Size**：**`21.0`**，**Size Random**：**`19.0%`**。
   - **Opacity**：`100.0`，**Opacity Random**：**`99.0%`**（产生自然的明暗闪烁与景深）。
   - **Color**：偏暗金色（参考 `#C98F23` / `#A36E20`），避免喧宾夺主。
2. **第 3 层（小光点）**：直接复制第 2 层，调小粒子尺寸、维持 `19.0%` 大小随机度与 `99.0%` 不透明度随机度，作为萦绕圣诞树周围的细碎星尘。

### 步骤 4：第 4 层 — 雪花抠像提取与精灵粒子（Sprite）

![第4层雪花抠像提取与精灵粒子](images/05_layer4_snowflake_sprite.jpg)

1. 导入雪花图片素材，添加 AE 内置效果 **抠像 → 提取（`ADBE Extract`）**：
   - **黑场（Black Point）**：**`112`**
   - **白场（White Point）**：**`255`**
   - 用于快速抠出干净的白色雪花轮廓。
2. **关键避坑**：将雪花素材拖回主合成 `合成 1` 并将图层隐藏（小眼睛关闭），同时**务必关闭该层的「持续栅格化 / 小太阳」开关**，否则 Particular 读取纹理层时可能渲染异常或空白。
3. 复制一层光斑粒子层作为雪花粒子层：
   - **Particles/sec**：**`20`**，**Emitter Size Z**：**`376`**。
   - **Velocity**：**`20.0`**，**Velocity Random**：**`20.0%`**，**Velocity Distribution**：**`0.5`**。
   - **Particle Type**：**`Sprite Colorize`（精灵着色）**。
   - **Texture Layer**：选择已抠像的雪花素材层；**Time Sampling**：`Random - Loop`（随机-循环播放），**Random Seed**：**`1`**。
   - **Rotation Random（旋转随机）**：**`100.0`**，让雪花在飘散过程中各自缓慢旋转。
   - 保持 `Size Random: 19.0%`、`Opacity Random: 99.0%`。

### 步骤 5：第 5 层 — 顶部星芒 Optical Flares 跟踪灯光

![第5层 Optical Flares 跟踪灯光](images/06_layer5_optical_flares.jpg)

1. 在图层堆栈最上方新建纯色层（`白色 纯色 2`），添加 **Video Copilot Optical Flares**。
2. 在插件预设浏览器中选择带星芒/Iris 的暖色光晕预设（如 Multi Iris / Glow 类预设），点击确认回到合成。
3. 将该图层的混合模式改为 **`相加（Add）`**。
4. 参数设置：
   - **Brightness**：`100.0`
   - **Scale**：初始 `100.0`，末段可放大至 **`180.0`** 强化树顶之星视觉重心。
   - **Positioning Mode**：设为 **`Track Lights`（跟踪灯光）**。
   - **Track Light Options**：`Select Lights` = **`On`**，`Name Starts With` = **`Anything`**，`Light Color Mix` = **`100.0%`**（自动锁定 `发射器` 灯光轨迹）。

## 最终图层堆栈与无第三方插件原生替代方案

![最终图层堆栈与原生替代方案](images/07_final_palette_and_stack.jpg)

若运行环境未安装 **Trapcode Particular** 或 **Video Copilot Optical Flares**，可按以下纯 AE 原生方案复刻核心效果：

| 目标效果 | 原教程插件 | 纯 AE 原生替代方案 | 核心实现思路 |
| --- | --- | --- | --- |
| 主体螺旋金丝 / 大小光斑 | Trapcode Particular | **CC Particle World**（`CC Particle World`） | 将 `Producer` X/Y/Z 用表达式映射至 `发射器` 灯光位置，粒子类型选 `Faded Sphere`，叠加强化辉光 |
| 雪花旋转精灵粒子 | Particular (Sprite) | **CC Particle World**（Textured QuadPolygon） | `Texture Layer` 绑定已应用 `ADBE Extract` 抠像且关闭小太阳的雪花层 |
| 顶部追踪灯光星芒 | Optical Flares | **镜头光晕**（`ADBE Lens Flare`）+ **发光**（`ADBE Glo2`） | 用表达式 `thisComp.layer("发射器").toComp([0,0,0])` 绑定 `Flare Center`，混合模式设为 `Add` |
| 全局柔化辉光增强 | 内置叠加 | **发光**（`ADBE Glo2`）调整图层 | `Threshold` 约 `65%`，`Radius` 约 `60`，`Intensity` 约 `0.8` 提亮金色交叠处 |

## 供应商中立 AE MCP 执行规范

自动化构建或改写本工程时，应遵循以下中立执行原则，不绑定任何单一 MCP 实现或私有脚本名：

1. **优先使用 `matchName` 检索与添加效果及属性**：
   - 抠像提取：`ADBE Extract`
   - 发光增强：`ADBE Glo2`
   - 镜头光晕：`ADBE Lens Flare`
   - 变换属性组：`ADBE Transform Group`（下含 `ADBE Position`、`ADBE Scale`、`ADBE Rotate Y` 等）
   - 第三方插件（Particular / Optical Flares）在不同版本安装包中 `matchName` 可能存在差异（如 `tc Particular`、`VIDEOCOPILOT OpticalFlares`），执行前应先枚举宿主已安装效果列表确认确切 `matchName`，不可硬编码猜测。
2. **安全操作与可回滚**：创建/修改前先确认目标合成存在，以 `25.00 fps` 校验时间码转换（`秒数 × 25 = 帧数`），每完成一层即记录图层索引与属性读写结果。
3. **表达式绑定替代硬坐标**：当需要将粒子发射器或光晕中心跟随 3D 灯光时，优先写入标准 ExtendScript / 表达式（如 `toComp([0,0,0])`），避免因分辨率或父子级变换导致坐标偏移。

## 私有 UI 三级退化链

当第三方插件内部对话框（如 Particular 的 Designer 面板、Optical Flares 的 Preset Browser）无法通过 `matchName` 或属性接口直接写入时，按以下三级顺序退化处理：

1. **`ok-use`**：优先调用结构化 UI 自动化能力定位弹窗控件、预设列表与确认按钮，完成预设选择与关闭。
2. **`computer use`**：若控件无标准无障碍树，退化至基于截图与坐标的桌面视觉交互完成点击/拖拽，并在操作后二次截图核验结果。
3. **`模板/人工清单`**：若无桌面交互权限或弹窗受阻，跳过该内部 UI 动作，向用户交付带确切参数（预设类别、混合模式、关键帧数值）的人工点选清单与可复用工程模板说明。

## 验收核查清单

- [ ] 合成参数为 `1920×1080`、**`25.00 fps`**、时长 `0:00:15:00`。
- [ ] `发射器` 灯光相对 `空 1` 具备 X 轴半径偏移，且 `空 1` 具备 Y 上移 + 缩放收尖 + Y 轴旋转关键帧。
- [ ] L1 主体条纹层的速度、分布、从运动得速度与发射器 Z 大小均为 `0`，生命 `6 s`。
- [ ] L4 雪花素材已应用 `ADBE Extract`（`112 / 255`），并在主合成中隐藏且**关闭小太阳（持续栅格化）开关**。
- [ ] L5 光晕图层混合模式为 `Add`（相加），`Positioning Mode` 为 `Track Lights`，全程紧跟圣诞树顶点。
