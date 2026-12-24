---
name: ae-particle-xmas-tree
description: 在 Adobe After Effects 中制作发光螺旋粒子圣诞树动效，支持 Trapcode Particular 灯光发射器流程与原生无插件替代方案（触发词：粒子圣诞树、圣诞树动效、螺旋粒子、AE圣诞、Particle Christmas Tree、Trapcode Particular tree、glowing spiral tree）。
---

# AE 粒子圣诞树制作（发光螺旋粒子与星光氛围）

> **[需插件/扩展: Red Giant Trapcode Particular（发光、星芒与飘雪可使用 AE 原生效果；文内附零插件原生替代方案）]**

---

## 来源与环境规格

- **教程来源**：B站「【AE教程】AE粒子圣诞树制作」（BV1HsUizkEu7）
- **作者主页**：AE胡老师（https://space.bilibili.com/360442264）
- **视频源规格**：`1280×720`、录屏帧率 `30 fps`、总时长约 `534 秒`（8分54秒）
- **AE 工程合成规格**（按 `t_00m09s` 合成设置弹窗核实）：
  - **合成名称**：`合成 1`
  - **画幅尺寸**：`1080×1080`（自定义 `1:1` 方形像素；若用于横屏发布可改为 `1920×1080`）
  - **工程帧速率**：`30 fps`（与录屏帧率一致，无 25fps 抽帧差异）
  - **持续时间**：`0;00;10;00`（10 秒）
  - **背景色**：纯黑 `#000000`
  - **色深建议**：默认 `8 bpc`，若发光过渡出现色带可切至 `16 bpc`
- **核实纠偏说明**：
  1. 音频转写曾误报 `1920×1080`，放大 `t_00m09s` 合成设置弹窗核实原工程为 **`1080×1080` 方形像素（1:1）**。
  2. 原视频 720p 压缩导致部分后期参数小数位模糊，凡在原帧中清晰可辨的初始值（如 `t_00m18s` 的 Particular Emitter 初始值）均按实图记录；其余受压字限制的终值以 `[可调]` 视觉基准范围给出，并明确标注验证方式。
  3. 关键采样色值（直接自成片预览区像素采样）：冷暗背景 `#0C0C11`–`#232322`，粒子中灰过渡 `#7F7C6F`，高亮发光核 `#D3D8BD`（暖白微金）。

---

## 参考图目录

| 序号 | 图片路径 | 对应步骤 / 时间锚点 | 说明 |
| --- | --- | --- | --- |
| 01 | `images/01_overview_and_comp.jpg` | `t_00m03s` / `t_00m09s` | 成片预览总览与 `合成设置` 弹窗放大核对（1080×1080、30fps、10s） |
| 02 | `images/02_emitter_light_and_spiral.jpg` | `t_00m36s` / `t_01m00s` | 发射器点光/纯色层建立与三维圆锥螺旋上升路径预览 |
| 03 | `images/03_particular_emitter.jpg` | `t_00m18s` / `t_01m30s` | Trapcode Particular `Emitter` 参数组放大与树体初步成型对照 |
| 04 | `images/04_particular_particle_color.jpg` | `t_02m00s` / `t_02m30s` | `Particle` 粒子属性、生命值、大小随机度与暖金配色 |
| 05 | `images/05_multilayer_particles_glow.jpg` | `t_03m30s` / `t_04m30s` | 双层/多层粒子叠加、星光点缀与发光质感层次 |
| 06 | `images/06_top_star_and_snow.jpg` | `t_05m30s` / `t_06m30s` | 树顶星光焦点、深色背景渐变暗角与飘雪氛围 |
| 07 | `images/07_final_timeline_stack.jpg` | `t_07m30s` / `t_08m15s` | 最终时间轴图层堆叠结构与导出前验收对照 |

---

## 依赖插件与原生替代

| 插件 / 效果 | 用途 | 必须程度 | 原生无插件替代方案 |
| --- | --- | --- | --- |
| **Red Giant Trapcode Particular** | 沿灯光 3D 螺旋路径发射主树体与辅助星尘粒子 | 教程核心 | 1. **CC Particle World**（原生自带）：用 3D 空对象/表达式绑定 `Producer` 的 X/Y/Z 位置形成螺旋上升；<br>2. **形状层 3D 路径 + 修剪路径 + 发光**：用多段螺旋线叠加点状虚线（Dashed Line）与中继器模拟光带圣诞树。 |
| **Glow（发光）** | 粒子辉光与树顶星光晕开 | 推荐（AE 原生） | 内置 `ADBE Glo2`（无需第三方插件）；叠加双层 Glow（内锐外柔）即可逼近高级辉光插件效果。 |
| **Gradient Ramp（渐变）/ Vignette** | 深蓝黑到纯黑的背景渐变与暗角 | 可选（AE 原生） | 内置 `ADBE Ramp` 径向渐变（`#141B29` → `#05070B`）。 |
| **CC Snowfall（降雪）** | 前后景飘雪与环境氛围光斑 | 可选（AE 原生） | AE 自带 `CC Snowfall`，零插件即可做出景深飘雪。 |

---

## 核心原理

1. **三维圆锥螺旋轨迹（驱动源）**：在三维空间中创建一个点光（Point Light，命名为 `Emitter`），让它的位置随时间在 `X/Z` 平面做圆周旋转、半径从底部最大线性衰减至树顶 `0`，同时 `Y` 轴由下向上匀速攀升，自然形成圆锥螺旋线。
2. **灯光发射粒子（主体成型）**：将 `Trapcode Particular` 的 `Emitter Type` 切换为 `Light`，粒子便会严格沿着点光的 3D 螺旋轨迹持续吐出；通过**高发射率 + 低初速度 + 长生命值**，让已发射的粒子停留在螺旋母线上，构成清晰的圣诞树轮廓。
3. **多层差异化叠加（质感层次）**：复制粒子层作为辅助星光层，改动 `Random Seed`、放大 `Size Random`、调低数量并微调冷暖色，消除单层粒子的“机械塑料感”。
4. **发光与视觉锚点（氛围收口）**：树顶放置高亮星光/十字星芒作为视觉焦点，配合底层冷暗径向渐变、`Add` 混合模式与双层 Glow（内锐外柔），构建“暗底亮金”的节日纵深感。

---

## 合成树与图层堆叠总表

> 按时间轴**自上而下**排列（`#1` 在最顶层）：

| # | 图层名称（建议） | 图层类型 | 3D 开关 | 混合模式 | 轨道遮罩 | 核心效果 / 作用 |
| --- | --- | --- | --- | --- | --- | --- |
| 1 | `Adj_Glow_Color` | 调整图层 | 关 | `Normal` | 无 | 全局轻度曲线/对比度与柔和二次 Glow（防高光断层） |
| 2 | `Top_Star` | 形状层（五角星）/ 光晕层 | 开 | `Add` | 无 | 树顶星光焦点，叠加原生 Glow，父级或坐标对齐螺旋终点 |
| 3 | `Main_Camera` | 摄像机（35mm/50mm） | 默认 | — | — | 缓慢推拉或水平轻微环绕，增强 3D 空间纵深 |
| 4 | `Ctrl_Tree` | 空对象（Null） | 开 | — | — | 集中挂载滑块控制（半径、高度、圈数、转速），便于一键调参 |
| 5 | `Emitter` | 灯光（点光 Point） | 默认 | — | — | **发射器驱动源**，绑定螺旋上升位置表达式或手K关键帧 |
| 6 | `Particle_Tree_Main` | 纯色层（合成尺寸） | 关（插件自带3D） | `Add` / `Screen` | 无 | 主螺旋圣诞树：`Trapcode Particular` + 原生 `Glow` |
| 7 | `Particle_Sparkle` | 纯色层（合成尺寸） | 关 | `Add` | 无 | 辅助星光点缀：复制主层，改 Seed、低数量、大随机尺寸 |
| 8 | `Env_Snowfall` | 纯色层（合成尺寸） | 关 | `Screen` | 无 | 环境飘雪：AE 原生 `CC Snowfall` |
| 9 | `BG_Gradient` | 纯色层（合成尺寸） | 关 | `Normal` | 无 | 底层氛围：原生 `Gradient Ramp`（中心深青蓝 `#121826` → 边缘 `#05070A`） |

---

## 保姆级分步操作

### 第 1 步：新建主合成与画幅核对 `[必做]`
![成片效果与新建合成设置](images/01_overview_and_comp.jpg)

1. 按 `Ctrl+N` 新建合成，命名为 `合成 1`（或 `Particle_Xmas_Tree`）。
2. **`[纠偏]`**：原工程实核为 **`1080×1080`（1:1 方形像素）**、`30 fps`、`0;00;10;00`、背景色 `#000000`；若要交付 B站/YouTube 横屏版本，可在一开始直接设为 `1920×1080`。
3. 底层新建纯色层 `BG_Gradient`，添加原生 `Gradient Ramp`（径向渐变），中心色 `#121826`、外围色 `#05070A` `[可调]`。

### 第 2 步：创建点光发射器与螺旋上升轨迹 `[必做]`
![发射器点光与螺旋运动路径搭建](images/02_emitter_light_and_spiral.jpg)

1. 新建空对象 `Ctrl_Tree`（开启 3D），并新建 **点光（Point Light）**，**名称严格设为 `Emitter`**（必须与后续 Particular 灯光命名匹配）。
2. 按 `P` 展开 `Emitter` 的 `Position` 属性，按住 `Alt` 点击秒表，写入以下圆锥螺旋表达式（替代繁琐手K关键帧）：

```javascript
// 圆锥螺旋上升表达式（挂载在 Emitter 点光的 Position 上）
var startT = 0;           // 开始时间（秒）
var dur    = 5.5;         // 爬升总时长（秒）
var rMax   = 260;         // 底部最大半径（像素）[可调]
var height = 560;         // 圣诞树总高度（像素）[可调]
var turns  = 7.0;         // 螺旋总圈数 [可调]

var p = clamp((time - startT) / dur, 0, 1);
var radius = linear(p, 0, 1, rMax, 0);
var angle  = p * turns * Math.PI * 2;

var cx = thisComp.width  * 0.5;
var cy = thisComp.height * 0.5 + height * 0.5; // 底部起始 Y
var x = cx + Math.cos(angle) * radius;
var y = cy - p * height;
var z = Math.sin(angle) * radius;

[x, y, z];
```

3. **`[可调]`**：拖动时间线确认 `0s` 到 `5.5s` 点光从画幅中下方螺旋收拢至正上方；若 `1920×1080` 横屏，可将 `rMax` 保持 `240–280`、`height` 设为 `600–650`。

### 第 3 步：添加 Trapcode Particular 并配置 Emitter `[必做]`
![Trapcode Particular Emitter 发射器参数](images/03_particular_emitter.jpg)

1. 新建合成尺寸纯色层，命名为 `Particle_Tree_Main`，将混合模式设为 **`Add`（相加）**。
2. 施加效果 **`Red Giant Trapcode Particular`**。
   - **初始面板参考（核实自 `t_00m18s`）**：默认 `Emitter Type = Point`、`Particles/sec = 100.0`、`Emitter Behavior = Continuous`、`Position = 540.0, 540.0`、`Direction = Uniform`、`Direction Spread = 20%`、`Velocity = 100.0`、`Velocity from Motion = 20%`。
3. **`[必做]` 切换灯光发射**：
   - `Emitter Type` → **`Light(s)`**（确认下方 Light Naming 识别到 `Emitter`）。
   - `Particles/sec` → 提高至 **`600–1200`** `[可调]`（保证螺旋丝带连续不中断；可用关键帧在 `5.5s` 到达树顶时归 `0`）。
   - **`[纠偏]` 压低初速度**：将 `Velocity` 降至 **`10–30`**、`Velocity Random` 降至 **`10%–25%`**、`Velocity from Motion` 降至 **`0%–5%`**。如果沿用初始 `Velocity = 100`，粒子会炸散，无法保持圣诞树圆锥外形。

### 第 4 步：调整 Particle 属性、生命值与配色 `[必做]`
![Particle 粒子属性与颜色过渡](images/04_particular_particle_color.jpg)

1. 展开 `Particle` 参数组：
   - **`Life [sec]`（生命值）**：设长至 **`6.0–10.0`** `[可调]`，确保 `0s` 发射的树底粒子到成片结束时仍未提前消失。
   - **`Life Random [%]`**：`15%–30%`，让粒子边缘自然闪烁消散。
   - **`Particle Type`**：选择 `Glow Sphere` 或 `Soft Sphere`（柔和发光球体）。
   - **`Size`**：`4.0–7.0`；**`Size Random [%]`**：`40%–70%`。
   - **`Color`**：使用暖白微金 `#F5E6B8` 或 `Over Life` 从亮白 `#FFFBE8` 过渡到暖金 `#E5B84B` `[可调]`（参考成片高亮采样 `#D3D8BD`）。
2. 在 `Physics` → `Air` 中可轻加 **`Turbulence Field → Affect Position: 8–18`** `[可调]`，给圣诞树带来微微呼吸般的流动感，切勿过大以免破坏锥体轮廓。

### 第 5 步：复制辅助星光层并叠加双层发光 `[可调]`
![多层粒子叠加与发光质感强化](images/05_multilayer_particles_glow.jpg)

1. 复制 `Particle_Tree_Main`，重命名为 `Particle_Sparkle`。
2. 在 `Particle_Sparkle` 中做差异化调整：
   - 修改 `Random Seed`（任意不同整数）。
   - `Particles/sec` 降至 `150–250`，`Velocity` 略提高至 `40–70`，`Size Random` 拉高至 `80%–100%`。
   - 颜色改为冷白 `#E8F6FF` 或偏青金 `#CDEEE8`，与主层暖金形成冷暖微差。
3. 为主粒子层添加**原生 `Glow`（发光）**两层（内锐外柔）：
   - **Glow 1（核心锐亮）**：`Glow Threshold: 65%`、`Glow Radius: 18`、`Glow Intensity: 0.7`
   - **Glow 2（外围弥散）**：`Glow Threshold: 55%`、`Glow Radius: 85`、`Glow Intensity: 0.45`

### 第 6 步：制作树顶星光与环境飘雪 `[必做]`
![树顶星光与背景氛围雪花](images/06_top_star_and_snow.jpg)

1. **树顶星光 `Top_Star`**：用钢笔或星形工具（5 角星，开启 3D）建在螺旋终点坐标 `[thisComp.width*0.5, thisComp.height*0.5 - height*0.5, 0]` 处，填充亮白微黄 `#FFF5D1`，混合模式 `Add`，施加双层原生 `Glow` 并打一个 `0 → 100%` 的缩放出场关键帧（在 `5.2s–5.8s` 间配合粒子登顶亮起）。
2. **环境飘雪 `Env_Snowfall`**：新建纯色层，添加 AE 原生 **`CC Snowfall`**（`Flakes: 400–800`、`Size: 2.0–4.0`、`Speed: 60–110`、`Wind: 15`），混合模式改为 `Screen`。
3. **3D 摄像机**：新建 `Main_Camera`（35mm/50mm），给位置或 Y 轴旋转添加缓慢匀速推近或轻微环绕关键帧，增强立体纵深。

### 第 7 步：全局调色与最终验收 `[必做]`
![最终时间轴图层堆叠与成片验收](images/07_final_timeline_stack.jpg)

1. 顶部新建调整图层 `Adj_Glow_Color`，轻拉 S 型曲线增强明暗反差。
2. 逐帧预览 `0s` → `5.5s` → `10s`，检查树顶星光是否准确咬合螺旋尖端、发光是否被边缘裁切、底层粒子是否提前消失。

---

## 自动化 Agent 实现边界（供应商中立 AE MCP 规范）

在通过自动化代理驱动 After Effects 构建本工程时，应遵循供应商中立的 AE MCP 操作规范，禁止依赖特定私有工具名称或未声明的本地扩展：

1. **只读探测优先**：在执行任何写入前，先探测当前 AE 版本、语言环境、工程帧率与合成尺寸，并枚举已安装效果的真实 `matchName`（确认是否存在 `Trapcode Particular`；若缺失则自动切换至原生 `CC Particle World` 或 3D 形状层螺旋替代路径）。
2. **脚本执行与 MatchName 优先**：所有原生属性操作（新建合成、纯色层、点光 `Emitter`、空对象 `Ctrl_Tree`、3D 开关、混合模式、表达式注入、`ADBE Glo2` 发光、`ADBE Ramp` 渐变、`CC Snowfall`）优先通过属性 `matchName` 定位，避免因中英文界面差异导致脚本失效。
3. **Undo 还原点包裹**：将建层、绑表达式、挂效果、加关键帧等写操作分组包裹在独立的 Undo 还原点（Undo Group）内，失败时可一键无损回滚。
4. **帧预览闭环校验**：在关键时间节点（如 `0s`、`3s`、`5.5s`、`8s`）渲染低分辨率预览帧进行图像验收，确认螺旋锥体完整、树顶星光对齐、无表达式报错后再输出最终成片。
5. **插件私有 UI 三级退化链**：对于 `Trapcode Particular` 的可视化 `Designer...` 预设窗、复杂曲线/渐变色标等脚本接口难以直接完整写入的私有 UI 面板，按以下顺序降级处理：
   1. **`ok-use`**：优先使用受控桌面控件定位与参数键入能力完成有限 UI 操作；
   2. **`computer use`**：若控件树无法读取私有弹窗，退化为视觉识别 + 鼠标键盘模拟操作；
   3. **`模板 / 人工清单`**：若仍不可靠或环境未授权 GUI 控制，保留已建好的骨架工程、灯光表达式与原生发光层，直接输出待手动确认的参数清单或 `.aep` 模板供用户 1 分钟收尾。

---

## 易错点与排错表

| 现象 | 常见原因 | 解决方案 |
| --- | --- | --- |
| 粒子没有跟着点光跑，仍停在中心 | `Emitter Type` 未改为 `Light(s)`，或灯光未命名匹配 | 确认灯光层名为 `Emitter`，并在 Particular 内重新指定 Light Naming |
| 粒子炸成一团雾，看不出圣诞树轮廓 | `Velocity` 或 `Velocity Random` 过高（如保留默认 `100`） | 将 `Velocity` 压到 `10–30`，`Velocity from Motion` 压到 `0%–5%` |
| 粒子画到树顶时，树底已经消失断档 | `Life [sec]` 小于螺旋爬升时长 | 将 `Life [sec]` 提高到 `6.0–10.0`，保证覆盖完整展示窗口 |
| 发光糊成一片死白，丢失粒子细节 | `Glow Threshold` 过低或叠加了过多 `Add` 层 | 将 `Glow Threshold` 提高到 `60%–75%`，减少 `Glow Intensity` 至 `0.4–0.7` |
| 树顶星星和螺旋尖端错位 | `Top_Star` 的 `Y` 坐标未与表达式终点一致 | 检查公式：`cy - height`（即 `comp.height*0.5 - height*0.5`） |
| 渲染/预览极度卡顿 | 多层高发射率 Particular + 全分辨率 + 双层大半径 Glow | 制作期切 `1/3` 或 `1/2` 分辨率预览，定稿导出前再切回 `Full` |
| 表达式报红报错 | 粘贴时带入中文标点或空图层引用 | 确保使用英文半角符号 `()`、`;`、`[]`，且表达式挂在 `Position` 属性上 |

---

## 验收检查清单

- [ ] 合成尺寸、帧率（`30 fps`）和时长（`10s`）符合目标交付规格
- [ ] `Emitter` 点光从 `0s` 平滑螺旋上升至树顶，无折角与跳变
- [ ] 树底粒子在成片结束前持续存在，无明显断档消失
- [ ] 主粒子与辅助星光层具备明显大小、疏密与冷暖层次
- [ ] `Top_Star` 在粒子登顶时刻自然亮起，坐标与螺旋终点精准对齐
- [ ] 双层 `Glow` 晕开自然，高光核心不死白过曝，四边无光晕裁切
- [ ] 背景渐变暗角过渡平滑（无明显 8-bit 色带），飘雪增强前后景纵深
- [ ] 时间轴无红色表达式错误提示，已保存工程并完成至少一轮 MP4 流畅度回放验收
