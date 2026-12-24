---
name: ae-anime-op-light-rays
description: 在 Adobe After Effects 中复刻《刀剑神域 Alicization》风格三大动漫 OP 粒子光线镜头：镜头一「穿梭冲屏光流线」（Trapcode Particular 定向 X=180° + 速度 500 + Aux 连续拖尾刀刃曲线 + #2589B3 Add）、镜头二「高密度 AI 大脑/星云粒子球」（Trapcode Form 单层球壳 1000×200 + 分形场 Displace 200 + #77DDFF + 原生发光 AB 色 + 反向 Alpha 圆遮罩）、镜头三「三层方形数字光柱」（3 层 Trapcode Particular 差异种子/尺寸/速度 + Inherit Main Velocity 控距 + 顶层调整图层原生发光染琥珀金 #C58427 至暗赤红 #9B1A17）。含全参数核验速查表、10 张原帧高清标注图、中英对照、口播与面板纠偏、插件替代思路、排错表与自动化三级链。适用于动漫 OP 光线、穿梭隧道、粒子星云球、数字方点光柱、Alicization 风格特效。
---

# AE 动漫 OP 光线三镜头（《刀剑神域 Alicization》风）

> **插件依赖声明**：
> - **`[需插件: Trapcode Particular]`**（镜头一 × 1 层；镜头三 × 3 层）
> - **`[需插件: Trapcode Form]`**（镜头二 × 1 层）
> - **`[需插件: Trapcode Starglow (可选)]`**（原片口播曾提及；逐帧核验面板实测**未使用** Starglow，而是使用 **`[AE原生]` 发光 (`Glow`)** 实现 A/B 双色光晕。若需要十字/星芒拉丝可另行叠加 Starglow）

本 Skill 完整提炼 B 站 19 分钟长教程《【ae教程】动漫op光线》中的 **3 套独立可复用镜头**：
1. **穿梭冲屏光流线**：单层定向 `Particular` 迎面冲屏 + 刀刃形 `Aux` 拖尾 + 倒放反向穿梭；
2. **高密度星云粒子球**：单层 `Form` 球壳高密度 `1000×200` + 分形场褶皱 + 反向 `Alpha` 圆遮罩边缘光环；
3. **多层方形数字光柱**：3 层 `Particular` 拆分粗方柱 / 小碎点 / 中心细线 + 全局 `Glow` 统一染琥珀金红。

> **全部精确数值与中间过渡值**请配合阅读完整速查表：`references/parameter-sheet.md`。

---

## 一、来源与规格

| 项目 | 实测信息 |
| --- | --- |
| 教程作者 | B 站 UP 主 **AE胡老师**（`https://space.bilibili.com/360442264`） |
| 教程标题 | `【ae教程】动漫op光线`（BV 号待补录） |
| 源视频规格 | `1920 × 1080`，时长 `1160.7s`（`19:21`），源编码 `30 fps` |
| AE 合成实测 | `合成 1` / `合成 2` / `合成 3` 均为 `1920 × 1080`、**`25.00 fps`**（总时长未露出） |
| 必备插件 | **`[需插件: Trapcode Particular]`**、**`[需插件: Trapcode Form]`** |
| 原生效果 | **`[AE原生]`** `双节点摄像机 (24mm)`、`发光 (Glow · A/B 双色)`、`椭圆蒙版 (Mask)`、`轨道遮罩 (Alpha 反转)`、`时间反向层` |
| 可选插件 | **`[需插件: Trapcode Starglow (可选)]`**（原片未加载，按需增强星芒感） |

---

## 二、参考图目录（10 张原帧像素核验）

所有标注图位于 `images/`，均回源视频 `1920 × 1080` 原帧放大核对、不遮挡关键数值：

1. ![三镜头成品总览](images/01_overview_three_shots.jpg) — `images/01_overview_three_shots.jpg`：三镜头 AE 实操终帧、参考成片对比与核心参数摘要。
2. ![技术架构与插件依赖全景图](images/02_architecture_diagram.jpg) — `images/02_architecture_diagram.jpg`：区分 `[AE原生]` 与 `[需插件]` 的三泳道数据流与图层栈。
3. ![镜头一摄像机与发射器](images/03_shot1_camera_emitter.jpg) — `images/03_shot1_camera_emitter.jpg`：`24mm` 广角、`Directional`、`X=180°`、`Velocity=500` 实测纠偏。
4. ![镜头一 Aux 曲线与拾色器](images/04_shot1_aux_curve_color.jpg) — `images/04_shot1_aux_curve_color.jpg`：`Aux 200/s`、刀刃 `Size over Life`、三次蓝调演变 `#1B5F8F → #3799DD → #2589B3`。
5. ![镜头一成片与倒放](images/05_shot1_final_and_reverse.jpg) — `images/05_shot1_final_and_reverse.jpg`：冲屏成片、断点椭圆珠优化提示与倒放扩展。
6. ![镜头二 Form 基底与分形场](images/06_shot2_form_base_fractal.jpg) — `images/06_shot2_form_base_fractal.jpg`：`Sphere - Layered (1)`、`500×500 → 1000×200`、`Displace 200 / F Scale 15`。
7. ![镜头二冰蓝拾色器与反向遮罩](images/07_shot2_color_glow_mask.jpg) — `images/07_shot2_color_glow_mask.jpg`：`#77DDFF`、`[AE原生] 发光` 纠偏（非 Starglow）与 `Alpha 反转` 圆环。
8. ![镜头三主层方形粒子与继承速度](images/08_shot3_main_square_aux.jpg) — `images/08_shot3_main_square_aux.jpg`：`Square 3.0`、`Aux 5~6/s`、`Inherit Main Velocity 0→59→67` 控距原理。
9. ![镜头三三层差异与全局发光](images/09_shot3_three_layers_glow.jpg) — `images/09_shot3_three_layers_glow.jpg`：主层 / 复制层1 / 复制层2 完整参数矩阵与 `#C58427 / #9B1A17` 色板。
10. ![镜头三叠加验收与速查卡](images/10_shot3_stack_and_cheatsheet.jpg) — `images/10_shot3_stack_and_cheatsheet.jpg`：单层 vs 三层对比、最终时间轴与全教程未露出项透明声明。

---

## 三、逐帧核验重要纠偏（口播 vs 原帧面板）

1. **镜头一 `[01:47]`“加到 500”**：实际改动的是 **`Velocity = 500`**（速度），`Particles/sec` 保持默认 **`100`**。
2. **镜头一 `[05:32]` 最终颜色**：共弹出 3 次拾色器，终值为暗亚蓝 **`#2589B3`**（`RGB 37, 137, 179` / `HSB 198°, 79%, 70%`）。
3. **镜头二 `[08:51]→[10:28]` 密度**：先打 `500×500`，终帧实测 **`Particles in X = 1000`、`Particles in Y = 200`**（降 Y 形成经线流线）。
4. **镜头二 `[10:14]` 发光插件**：口播随口提到 `Starglow`，但逐帧放大原片特效面板实测加载的是 **`[AE原生] 发光 (Glow)`**（阈值 `18.8%`、半径 `10.0`、强度 `1.0`、`A 和 B 颜色`：`#7AEDFB` / `#063894`）。
5. **镜头三 `[15:54~18:30]` 三层分工**：并非仅换种子——主层 `Velocity 400 / Aux 6 / Inherit 67 / Size 3`；复制层 1 `Particles/sec 20 / Velocity 410 / Size 1.5 / Aux 8`；复制层 2 `Velocity 150 (由 200 再降) / Size 1.0 / Aux 50`。

---

## 四、分步操作手册

标记说明：每步均内联标注 **`[需插件: ...]`** 或 **`[AE原生]`**；`[必做]` 为机制关键，`[可调]` 按镜头审美调整。

### 镜头一：穿梭冲屏光流线（`00:12 ~ 05:57`，`合成 2`）

参考图：`images/03_shot1_camera_emitter.jpg`、`images/04_shot1_aux_curve_color.jpg`、`images/05_shot1_final_and_reverse.jpg`。

1. **`[AE原生]` `[必做]` 建合成与广角摄像机**
   - 新建 `合成 2`：`1920 × 1080`，`25.00 fps`（时长按镜头需求自定，原片播放参考至 `7s10f`）。
   - 新建纯色层 `白色 纯色 2`，再建 `双节点摄像机 (Two-Node Camera)`，预设选 **`24 毫米`**（视角 `73.74°`，不开启景深）。广角用于放大 Z 轴迎面冲屏的近大远小冲击力。
2. **`[需插件: Trapcode Particular]` `[必做]` 定向迎面发射（Emitter）**
   - 在纯色层添加 `RG Trapcode → Particular`。
   - `Emitter Behavior`：`Continuous`；`Emitter Type`：`Point`；`Particles/sec`：`100`。
   - `Direction`：由 `Uniform` 改为 **`Directional`**（单向）；`Direction Spread`：`20.0%`。
   - **`X Rotation`**：改为 **`0x+180.0°`**（默认 `0°` 朝远方飞离镜头，必须翻 180° 才冲屏！）。
   - **`Velocity`**：改为 **`500`**（保留 `Velocity Random = 20.0%`）。
3. **`[需插件: Trapcode Particular]` `[必做]` 主粒子硬边处理（Particle）**
   - `Life [sec]`：`3.0`；`Particle Type`：`Sphere`。
   - **`Sphere Feather`**：由 `50.0` 归零为 **`0.0`**。
   - `Size`：`2.0`。**隐藏主粒子圆点技巧**：教学演示保留了 `Size 2.0 / Opacity 100`；正式出片若只想保留纯光流线，可将主 `Particle → Opacity` 设为 **`0`**（先确认所在版本不连带隐藏 Aux）。
4. **`[需插件: Trapcode Particular]` `[必做]` Aux 连续拖尾与刀刃曲线（Aux System）**
   - `Emit`：由 `Off` 改为 **`Continuously`**；`Emit Probability`：`100%`；`Start / Stop`：`0% / 100%`。
   - `Particles/sec`：`10 → 100 →` **`200`**（若近镜端仍见椭圆断珠，可继续提高至 **`400~800`**）。
   - `Particle Velocity`：`0.0`；`Inherit Main Velocity`：`0`；`Life [sec]`：`0.5`。
   - `Feather`：**`0`**；`Size`：由 `5.0 → 2.0 →` **`1.0`**。
   - `Opacity`：取消默认衰减曲线，保持 **`100`**。
   - **`Size over Life`**：从默认线性递减改为**两头细中间粗刀刃曲线**（起点约 `0%`，前段 `30%~35%` 处拱起至 `100%`，尾端缓落至 `0%`）。
   - **`Blend Mode`**：改为 **`Add`**（相加）。
   - **`Color`**：`Set Color = At Start`，拾色器终值 **`#2589B3`**（`RGB 37, 137, 179` / `HSB 198°, 79%, 70%`）；`Color From Main = 0%`。
5. **`[AE原生]` `[可调]` 反向穿梭与换色**
   - **反向穿梭（远离镜头飞入深处）**：将粒子层预合成，右键 → `时间 → 时间反向层 (Time-Reverse Layer)`。
   - **换橙金色 / 赛博紫**：直接修改 `Aux → Color`，或在合成上挂 `[AE原生] 色相/饱和度`。

---

### 镜头二：高密度 AI 大脑 / 星云粒子球（`06:37 ~ 11:20`，`合成 3`）

参考图：`images/06_shot2_form_base_fractal.jpg`、`images/07_shot2_color_glow_mask.jpg`。

1. **`[AE原生]` `[必做]` 建合成与 24mm 摄像机**
   - 新建 `合成 3`：`1920 × 1080`，`25.00 fps`。
   - 新建纯色层 `白色 纯色 3`，再建 **`24 毫米`双节点摄像机**并微调推近观察球壳透视。
2. **`[需插件: Trapcode Form]` `[必做]` 单层超高密度球壳（Base Form）**
   - 在纯色层添加 `RG Trapcode → Form`。
   - `Base Form`：`Box - Grid` → **`Sphere - Layered`**（分层球体）。
   - **`Sphere Layers`**：由 `3` 改为 **`1`**（单层壳体，结构干净）。
   - `Size`：`XYZ Linked`，`Size XYZ =` **`500`**。
   - **`Particles in X`**：拉升至 **`1000`**（可先 `500×500` 预览再拉升）。
   - **`Particles in Y`**：降为 **`200`**（形成清晰经线流线纹理而非均匀麻点）。
3. **`[需插件: Trapcode Form]` `[必做]` 分形场打散褶皱（Fractal Field）**
   - `Affect Size`：`0`；**`Affect Opacity`**：**`69`**（拉开明暗波谷）。
   - `Displacement Mode`：`XYZ Linked`；**`Displace`**：逐步调至 **`200`**（先小值观察勿过散）。
   - `Fractal Sum`：`noise`；**`F Scale`**：**`15.0`**；`Flow Evolution`：默认 `50`（自带缓慢有机流动）。
4. **`[需插件: Trapcode Form]` `[必做]` 硬边微粒与随机层次（Particle）**
   - `Particle Type`：`Sphere`；**`Sphere Feather`**：**`0`**。
   - **`Size`**：`2 →` **`1`**；**`Size Random`**：**`52%`**。
   - `Opacity`：`100`；**`Opacity Random`**：**`100%`**。
   - `Color`：`Solid Color` → **`#77DDFF`**（`RGB 119, 221, 255` / `HSB 195°, 53%, 100%`）。
   - **`Blend Mode`**：改为 **`Add`**（相加）。
5. **`[AE原生]` `[必做]` A/B 双色发光（Glow）**（或按需加 **`[需插件: Trapcode Starglow (可选)]`**）
   - 为 `白色 纯色 3` 添加 `效果 → 风格化 → 发光 (Glow)`：
     - `发光基于`：`颜色通道`；`发光阈值`：**`18.8%`**；`发光半径`：**`10.0`**；`发光强度`：**`1.0`**；
     - `合成原始项目`：`后面`；`发光操作`：`相加`；
     - `发光颜色`：**`A 和 B 颜色`**（`锯齿 A>B`，中点 `50%`，循环 `1.0`）；
     - `颜色 A`：**`#7AEDFB`**（亮冰青）；`颜色 B`：**`#063894`**（深海蓝）；`发光维度`：`水平和垂直`。
   - *可选星芒增强*：若想要更尖锐的十字放射星芒，再叠加 **`[需插件: Trapcode Starglow (可选)]`**（低强度、青蓝 A/B 色预设）。
6. **`[AE原生]` `[必做]` 中心镂空，仅留发光边缘轮廓**
   - 在 `白色 纯色 3` **上方**新建纯色层 `白色 纯色 4`。
   - 用椭圆工具在球体中心画**圆形蒙版 (`Mask`)**，适当拉高 `Mask 羽化`（具体像素直径与羽化值原片未露出，以刚好遮住内芯、柔和过渡到外圈光环为准）。
   - 将 `白色 纯色 3`（Form 层）的**轨道遮罩 (`Track Matte`)** 设为 **`Alpha 反转`**（指向 `白色 纯色 4`）。

---

### 镜头三：多层方形数字光柱（`12:27 ~ 19:17`，`合成 1`）

参考图：`images/08_shot3_main_square_aux.jpg`、`images/09_shot3_three_layers_glow.jpg`、`images/10_shot3_stack_and_cheatsheet.jpg`。

1. **`[AE原生]` `[必做]` 建合成与摄像机**
   - 新建 `合成 1`：`1920 × 1080`，`25.00 fps`，新建白色纯色层与 `摄像机 1`（焦距未露出，建议沿用 **`24 毫米`**）。
2. **`[需插件: Trapcode Particular]` `[必做]` 层 4：主光柱层（粗方柱）**
   - `Emitter`：`Point`、`Directional`、`X Rotation = 0x+180.0°`、`Spread = 20.0%`、`Particles/sec =` **`100`**、`Velocity =` **`400.0`**、`Random Seed =` **`100000`**。
   - `Particle`：`Life = 10.0s`、**`Particle Type = Square`**（正方形）、**`Size = 3.0`**、`Color = #FFFFFF`、`Blend Mode = Normal`。
   - `Aux System`：`Emit = Continuously`、**`Particles/sec = 6`**（起初 `5`，**刻意压低**以免粘成实线！）、**`Inherit Main Velocity = 67`**（`0 → 59 → 67`，拉宽方块透视间距！）、`Life = 0.5s`、**`Feather = 0`**、**`Size = 3.0`**（与主粒子等宽）。
3. **`[AE原生]` `[必做]` 层 1：顶层调整图层统一发光染金红**
   - 在粒子层上方新建**调整图层 `调整图层 1`**，添加 **`[AE原生]` `发光 (Glow)`**：
     - `发光基于`：`颜色通道`；**`发光阈值`**：**`54.1%`**；**`发光半径`**：**`20.0`**；**`发光强度`**：**`3.3`**；
     - `合成原始项目`：`后面`；`发光操作`：`相加`；
     - `发光颜色`：**`A 和 B 颜色`**（`锯齿 A>B`，中点 `50%`，循环 `1.0`）；
     - `颜色 A`：**`#C58427`**（琥珀金）；`颜色 B`：**`#9B1A17`**（暗赤红）。
4. **`[需插件: Trapcode Particular]` `[必做]` 层 3：复制层 1（小碎点层）**
   - 选中主光柱层 `Ctrl+D` 复制一份置于其上方，仅修改以下差异项：
     - `Emitter → Particles/sec`：`100 →` **`20`**；`Velocity`：`410.0`；`Random Seed`：**`100830`**。
     - `Particle → Size`：`3.0 →` **`1.5`**。
     - `Aux System`：`Particles/sec =` **`8`**；`Inherit Main Velocity =` **`20`**；`Feather =` **`30`**；`Size` 终帧未滚动显示（建议与主粒子等宽设 **`1.5`**）。
5. **`[需插件: Trapcode Particular]` `[必做]` 层 2：复制层 2（中心细线层）**
   - 再复制一份置于复制层 1 上方（`调整图层 1` 下方），仅修改以下差异项：
     - `Emitter → Particles/sec`：**`20`**；**`Velocity`**：`410 → 200 →` **`150.0`**（降速使细线簇收敛留在画面远端中心！）；`Random Seed`：**`101740`**。
     - `Particle → Size`：**`1.0`**。
     - `Aux System`：拉高 **`Particles/sec = 50`**（连成细线！）；`Inherit Main Velocity =` **`20`**；`Feather =` **`30`**；**`Size = 1.0`**。
6. **`[可调]` 层次扩展建议**
   - 若画面外围粗方柱显单薄，可再 `Ctrl+D` 复制 1~2 层主层并换不同 `Random Seed`，形成更饱满的 OP 高潮张力。

---

## 五、无插件 / 低版本替代思路

- **无 `[需插件: Trapcode Particular]`（镜头一 / 镜头三）**：
  - 镜头一：可用 `[AE原生]` **`CC Particle World`**（`Birth Rate` 拉高、`Velocity` 沿 Z 轴朝相机、`Line` 或 `Faded Sphere`）配合 **`Directional Blur / Radial Fast Blur`**（Zoom 模式）模拟冲屏流线，缺点是无 `Size over Life` 刀刃曲线精细控制。
  - 镜头三：可用 2~3 层 **`CC Particle World`** 改 `Textured Square`（方形纯色纹理），但难以精准做出等距 `Aux` 方点串，需配合 `CC Wide Time` 或多层错帧拖尾叠加。
- **无 `[需插件: Trapcode Form]`（镜头二）**：
  - 可用 Blender 几何节点/UV 球体导出序列帧，或在 AE 内用 **`CC Ball Action` / `Trapcode Mir`** 近似替代，代价是缺乏 `1000×200` 单层高密经线与实时 `Fractal Field` 有机褶皱。
- **无 `[需插件: Trapcode Starglow (可选)]`**：
  - 原片本就采用 **`[AE原生]` 发光 (`Glow`)**；如要星芒效果，可用 2 层叠加的 `[AE原生] 方向模糊`（0° 与 90°）以 `Screen/Add` 模式低透明度混合。

---

## 六、排错表（高频坑点与解决）

| 症状 | 常见原因 | 解决方案 |
| --- | --- | --- |
| 镜头一粒子往屏幕里面缩，没冲出来 | `Emitter → X Rotation` 仍为 `0°` | 改为 **`0x+180.0°`**，并在自定义视图确认发射锥指向摄像机 |
| 镜头一拖尾是一串串断开的小圆珠 | `Aux Particles/sec` 不够高，或 `Size` 过小 | 将 `Aux Particles/sec` 由 `200` 提到 **`400~800`**，或将 `Aux Size` 略微回升到 `1.5~2.0` |
| 镜头一光流线前端有生硬白点球 | 主粒子 `Size 2.0 / Opacity 100` 仍可见 | 将主 **`Particle → Opacity`** 改为 **`0`**（先预览确认 Aux 仍正常发射） |
| 镜头二球体太密成实心白疙瘩 | 保留了 `Sphere Layers = 3`，或 `Y=500` 未降，或 `Opacity Random=0` | `Sphere Layers` 改 **`1`**，`Particles in Y` 降至 **`200`**，`Opacity Random` 拉满 **`100%`** |
| 镜头二中心没镂空，反而只剩中心圆 | 轨道遮罩误选 `Alpha 遮罩` | 切换为 **`Alpha 反转`**（Inverted Alpha Matte） |
| 镜头三变成实心细线，没有方形数字块感 | 主层 `Aux Particles/sec` 套用了镜头一的 `200+` | 主层 `Aux Particles/sec` 压低到 **`5~6`**，改调 **`Inherit Main Velocity = 59~67`** 拉开间距 |
| 镜头三三层叠加后粒子几乎全重叠 | 复制层未修改 `Random Seed` | 依次错开为 **`100000` / `100830` / `101740`**（任意不同整数即可） |
| 镜头三颜色发死、发灰或缺少琥珀金层次 | 把 `Glow` 分别加在单层且强度偏低，或未改 `A 和 B 颜色` | 在 3 层上方建**统一调整图层**，设 `发光阈值 54.1%`、`强度 3.3`、`A #C58427 / B #9B1A17` |

---

## 七、验收清单

- [ ] 镜头一：粒子迎面冲屏（`X=180°`，`24mm` 广角），呈刀刃状两头细中间粗 `#2589B3` 蓝光流线，`Add` 重叠高光自然。
- [ ] 镜头二：单层球壳（`Layers=1`）呈现清晰经线流线褶皱（`X=1000 / Y=200 / Displace=200`），`#77DDFF` 配原生 Glow `#7AEDFB / #063894`，中心经反向 Alpha 圆遮罩柔和镂空。
- [ ] 镜头三：3 层 `Particular` 层次分明——外围粗方柱等距推进（主层 `Size 3.0 / Aux 6 / Inherit 67`）、中景稀疏小碎点（`Size 1.5 / Seed 错开`）、远端中心高速细线汇聚（`Velocity 150 / Aux 50 / Size 1.0`），统一受顶层调整图层发光染出 `#C58427 → #9B1A17` 琥珀金红。
- [ ] 三合成帧率均为 `25 fps`（或与目标工程帧率一致），未出现意外黑帧或未开启插件水印。

---

## 八、自动化执行边界（三级链，供应商中立）

1. **第一级 · 界面与脚本自动化接口（如 `ok-use`）**：
   - 自动新建 `1920×1080 / 25fps` 合成、`24mm` 双节点摄像机、纯色层、调整图层、添加 `[AE原生] 发光 (Glow)` 与基础 `Mask`、`Track Matte`（Alpha 反转），并批量写入常规图层变换与关键帧。
   - 对 `Trapcode Particular` / `Trapcode Form` 的部分扁平数值（如 `Particles/sec`、`Velocity`、`X Rotation`、`Size`、`Random Seed`）可在已安装插件的前提下按属性 matchName/界面名称尝试读写。
2. **第二级 · 桌面视觉操控（`computer use`）**：
   - 当插件面板存在折叠组、自定义绘图控件（如 **镜头一 `Aux → Size over Life` 刀刃曲线**）、拾色器对话框或特定版本私有属性无法通过脚本写入时，切到视觉操控逐项展开面板点选、`拖曲线` 与截图复核。
3. **第三级 · 模板 / 人工核对清单**：
   - 将本 Skill 中 `references/parameter-sheet.md` 的终值表交给人工在 AE 面板逐项复核（重点检查：`Size over Life` 曲线弧度、`Mask` 直径与羽化、3 层 `Seed` 与 `Inherit Main Velocity` 手感、以及未露出项的视觉比例微调）。
