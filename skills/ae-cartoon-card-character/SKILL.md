---
name: ae-cartoon-card-character
description: 在 Adobe After Effects 中用 100% 原生效果零第三方插件制作「卡通卡片人物 / 抽帧抖动白边剪影背板」。核心链路：复制立绘底层 → 简单阻塞工具 (Simple Choker，负向扩展 -41.30 + 视图切换为「遮罩 / Matte」) → 抠像·提取 (Extract，明亮度通道黑场100/白场255抽掉黑色得纯白剪影) → 预合成隔离（「将所有属性移动到新合成」）→ 风格化·毛边 (Roughen Edges，边缘类型=剪切/边界62.00/边缘锐度10.00/比例171.0/复杂度2) → 对「演化选项→随机植入」写表达式 `time` / `time*3` / `time*5`（附 `Math.floor(time*N)` 精确节奏控制）。适合二次元 PV、鬼畜/音MAD、综艺贴纸与动态拼贴卡片。
---

# AE 制作卡通卡片人物白边抽帧背板（`ae-cartoon-card-character`）

> **`[纯 AE 原生 · 零第三方插件]`** 本教程全流程仅使用 Adobe After Effects 内置原生效果（**简单阻塞工具 / Simple Choker**、**提取 / Extract**、**毛边 / Roughen Edges**）与基础表达式，兼容 CC 2019–2026 任意平台与渲染节点，无需安装任何第三方插件，可 100% 通过 ExtendScript/JSX 一键自动搭建并校验表达式。

![成品效果总览与工程双层结构](images/01_final_effect_overview.jpg)

---

## 1. 来源规格与像素核验声明

| 项目 | 像素核验值 |
| --- | --- |
| UP 主 / 作者 | **AE胡老师**（`https://space.bilibili.com/360442264`） |
| 教程标题 | `【ae教程】卡通卡片人物制作` |
| BV 号 / 发布日期 | 待补录（源资料未提供 BV 号与发布日期，不编造） |
| 参考 PV（演示开头） | B站《【原创歌曲】粛聖!! ロリ神レクイエム☆ _ 時雨羽衣（9岁）》 |
| 源视频规格 | `1920 × 1080` · `30 fps` · 时长 `165.03 s`（`02:45`）· H.264 / AAC |
| 演示 AE 工程规格 | 主合成 `合成 1` · 帧率 **`25.00 fps`** · 时长 **`0:00:10:00`**（10 秒）· **`8 bpc`**（合成宽高与像素长宽比**未露出**——全片未弹出「合成设置」面板，按常用 `1920 × 1080` 方形像素 `1.00` 或按素材比例新建即可） |
| 演示素材规格 | `timg.png` · **`640 × 669 px`** · 方形像素 **`1.00`** · `数百万种以上颜色（直线）` · `非隔行` |
| 核验方法 | 扫描全部 4 张联系表 + 回源视频抽取 71 张原帧放大裁剪像素核验 |
| 口播勘误 | 1. 字幕 `[00:43]` 将「简单阻塞工具」误识为“简单主色遮罩”，实际面板原文为 **`简单阻塞工具`**。<br>2. `[02:31]` 口播称“抽帧的时间闪现就是 5 倍”时，当前帧 `00:00:01:21` 表达式框内实际仍为 **`time*3`**，随后在 `[02:34]`（帧 `00:00:00:00`）才改为 **`time*5`**。 |

> 标注约定：**`[AE原生]`** 均为 AE 内置功能；**`[必做]`** 决定效果成败的硬约束；**`[可调]`** 按立绘尺寸与画面风格微调；**`[纠偏]`** 对字幕/口播偏差的像素级修正。

---

## 2. 插件依赖与零第三方说明

**`[纯 AE 原生 · 零第三方插件]`**

| 步骤 / 模块 | 中文菜单路径（英文对照） | 依赖类型 | 内部 MatchName（JSX 用） |
| --- | --- | --- | --- |
| 底层剪影外扩 | `效果 → 遮罩 → 简单阻塞工具`（Simple Choker） | **`[AE原生]`** | `ADBE Simple Choker` |
| 去除黑色底框 | `效果 → 抠像 → 提取`（Extract） | **`[AE原生]`** | `ADBE Extract` |
| 不规则折角卡片 | `效果 → 风格化 → 毛边`（Roughen Edges） | **`[AE原生]`** | `ADBE Roughen Edges` |
| 抽帧跳动驱动 | `随机植入` 秒表表达式 `time` / `time*3` / `time*5` | **`[AE原生]`** | JavaScript / Legacy 表达式引擎通用 |

---

## 3. 核心原理（Matte 剪影 → Extract 抠黑 → Precomp 隔离 → Cut 毛边 → Seed 抽帧）

1. **为什么不用普通描边（Stroke / Layer Styles）**：普通描边会严格贴合立绘的每一根发丝和细碎装饰，轮廓过于“圆润柔和”；教程要的是二次元 PV 里像**手工剪纸白卡**一样包裹整个角色的**粗大块状不规则背板**。
2. **先做纯白大轮廓剪影**：复制一份立绘放底层，用 **`简单阻塞工具` 负向数值**向外膨胀连接细碎空隙，再把「视图」切为 **`遮罩 (Matte)`** 得到高反差黑白图，紧接 **`提取 (Extract)`** 把黑色外框抽成透明，得到纯净白底剪影。
3. **预合成隔离再加毛边**：把处理好的纯白剪影打成预合成，让「膨胀+抠黑」先定型为一张独立图像，再在预合成外层挂 **`毛边`（边缘类型 = `剪切`）** 把边缘切出利落硬折角。
4. **零关键帧抽帧跳变**：`毛边` 的 **`随机植入 (Random Seed)`** 只接受整数值（小数会自动四舍五入），写 `time*N` 即可让白卡边缘每秒随机跳变 `N` 种切角造型，无需逐帧 K 关键帧或叠 `色调分离时间`。

---

## 4. 合成树与图层结构表

```text
工程 Project
├── 素材: timg.png  (640 × 669 px | 方形像素 1.00 | RGBA 直线透明底)
│
├── 01_预合成（演示原名: timg.png 合成 1）
│   │   生成方式: 选中 Layer 2 → 预合成 →「将所有属性移动到新合成」
│   └── [Layer 1] timg.png（原立绘复制层）
│       ├── [AE原生] 简单阻塞工具 (Simple Choker)：视图=遮罩，阻塞遮罩=-41.30
│       └── [AE原生] 提取 (Extract)：通道=明亮度，黑场=100，白场=255，柔和度=0/0，反转=关
│
└── 02_主合成（演示原名: 合成 1）
    │   帧率: 25.00 fps | 时长: 0:00:10:00 | 8 bpc | 宽高: 未露出（按需求设定）
    ├── [Layer 1] timg.png（顶层原立绘 · 无任何效果 · 正常混合模式）
    └── [Layer 2] timg.png 合成 1（底层白卡预合成 · 正常混合模式）
        └── [AE原生] 毛边 (Roughen Edges)
            ├── 边缘类型 = 剪切 | 边界 = 62.00 | 边缘锐度 = 10.00
            ├── 分形影响 = 1.00 | 比例 = 171.0 | 复杂度 = 2 | 演化 = 0x+0.0°
            └── 演化选项 → 随机植入 表达式：time*5（演示终态）
```

---

## 5. 分步操作与逐帧核验参数

### 步骤 1：`[AE原生]` 导入立绘、复制底层并添加「简单阻塞工具」

![简单阻塞工具：最终输出 vs 遮罩模式](images/02_choker_matte_mode.jpg)

1. `[必做]` **导入带透明通道的立绘**（演示为 `timg.png`，`640 × 669 px`），拖入新建合成（演示 `合成 1`，`25.00 fps`，`10 s`，`8 bpc`）。
2. `[必做]` **复制一层放底层**：选中图层按 **`Ctrl + D`** 复制。保留 **Layer 1** 在上方显示原人物；先点击 Layer 1 左侧眼睛图标暂时隐藏（或独奏 Layer 2），方便观察底层加工效果。
3. `[必做]` **给 Layer 2 添加 `[AE原生]` 简单阻塞工具**：菜单 `效果 → 遮罩 → 简单阻塞工具 (Simple Choker)`。
4. `[必做]` **参数设置（核验帧 `[00:46]` → `[00:54]`）**：
   - **阻塞遮罩 (Choke Matte)**：拉为**负值**向外扩展白边（演示 `[00:46]` 为 `-41.20`，终态 `[00:54]`~`[01:04]` 实测 **`-41.30`**）。`[可调]` 该值与立绘分辨率直接相关，高清 `2K~4K` 立绘通常需调至 `-80 ~ -150`。
   - **视图 (View)**：**`[纠偏 / 必做]`** 必须从默认 **`最终输出 (Final Output)`** 改为 **`遮罩 (Matte)`**！
   - 切换后效果：人物轮廓变为**纯白实体剪影**，但透明区域外围会多出一个**纯黑矩形底框**（见图 02 右侧）。

> **`[注意]`**：原帧 `[00:54]` 显示在 `遮罩` 模式下，黑色框仅覆盖素材自身边界（`640 × 669` 范围），合成外部仍为透明网格。下一步立即用 `提取` 把黑色抽掉即可。

---

### 步骤 2：`[AE原生]` 添加「提取 (Extract)」抽掉黑色底框

![提取效果控件参数与透明网格核验](images/03_extract_white_card.jpg)

1. `[必做]` **紧接在 `简单阻塞工具` 下方添加 `[AE原生]` 提取**：菜单 `效果 → 抠像 → 提取 (Extract)`。
2. `[必做]` **完整参数核验（核验帧 `[01:04]` 无遮挡放大）**：

| 参数（中文面板原文） | 英文对照 | 像素核验终值 | 说明 |
| --- | --- | --- | --- |
| **通道** | Channel | **`明亮度`** (`Luminance`) | 默认即为明亮度 |
| **黑场** | Black Point | **`100`** | `[必做]` 向右拉动直方图左端滑块，将黑色矩形背景彻底抽透 |
| **白场** | White Point | **`255`** | 保留纯白剪影 |
| **黑色柔和度** | Black Softness | **`0`** | 保持卡片边缘硬朗干净 |
| **白色柔和度** | White Softness | **`0`** | 避免边缘半透明发灰 |
| **反转** | Invert | **未勾选** (`Off`) | 仅保留白色剪影 |

3. `[必做]` 打开 **Layer 1** 的眼睛开关，回到合成预览（见图 03 右上 `[01:08]`），此时人物背后已出现干净平滑的纯白大轮廓背板。

---

### 步骤 3：`[AE原生]` 预合成隔离 Layer 2

![预合成弹窗与毛边终值参数](images/04_precomp_and_roughen_edges.jpg)

1. `[必做]` 选中 **Layer 2（底层白卡）**，按 **`Ctrl + Shift + C`**（或右键 → `预合成...`）。
2. `[必做]` 弹窗核验（原帧 `[01:10]`）：
   - 新合成名称：演示默认 **`timg.png 合成 1`**
   - 单选框：**必须选择 `将所有属性移动到新合成 (Move all attributes into the new composition)`**！
   - 下方两个复选框：`将合成持续时间调整为所选图层的时间范围` = 未勾选；`打开新合成` = 未勾选。
   - 点击 **`确定`**。

> **为何不能跳过预合成？** 若直接在原 Layer 2 上继续挂 `毛边`，① `简单阻塞工具` 产出的大白框受限于 `timg.png` 原图 `640 × 669` 边界，`毛边` 再做大幅度侵蚀/剪切时会边缘裁切不均；② 预合成后 Layer 2 的图层边界变成**整个主合成画幅**，且内部「阻塞+提取」结果被烘焙为稳定像素输入，外层 `毛边` 可以无死角自由切割。

---

### 步骤 4：`[AE原生]` 添加「毛边 (Roughen Edges)」切出不规则折角卡片

1. `[必做]` 选中预合成层 `timg.png 合成 1`，添加 **`[AE原生]` 毛边**：菜单 `效果 → 风格化 → 毛边 (Roughen Edges)`（原帧 `[01:16]`）。
2. `[必做]` **全部参数演化与终值核验（原帧 `[01:20]` → `[01:24]` → `[01:30]` → `[01:34]` → `[01:38]` → `[02:34]`）**：

| 参数（中文面板原文） | 英文对照 | 演示中段变化 | **像素核验终值** | 调节作用 |
| --- | --- | --- | --- | --- |
| **边缘类型** | Edge Type | `粗糙化` → **`剪切`** | **`剪切` (`Cut`)** | `[必做]` 把柔和毛边变为硬朗折线切面，营造手工剪纸感 |
| **边缘颜色** | Edge Color | 置灰不可用 | 置灰（`剪切` 模式不启用） | 仅彩色边缘类型生效 |
| **边界** | Border | `8.00` → `45.50` → `54.20` | **`62.00`** | `[可调]` 控制白边被切掉多少；越大折角越夸张、白边越窄 |
| **边缘锐度** | Edge Sharpness | `1.00`（默认）→ `10.00` | **`10.00`** | `[必做]` 拉满至最高值，保证剪纸折角锋利无羽化 |
| **分形影响** | Fractal Influence | `1.00` | **`1.00`** | 控制不规则扰动强度（演示保持默认 `1.00`） |
| **比例** | Scale | `100.0` → `80.0` → **`171.0`** | **`171.0`** | `[可调]` **关键造型项！** 越大折线边越长、越像卡通大卡片；越小锯齿越碎 |
| **伸缩宽度或高度** | Stretch Width or Height | `0.00` | **`0.00`** | 保持各向均匀 |
| **偏移（湍流）** | Offset (Turbulence) | `0.0, 0.0` | **`0.0, 0.0`** | 未调整，保持默认 |
| **复杂度** | Complexity | `2` | **`2`** | 保持低复杂度才能维持利落几何大折角 |
| **演化** | Evolution | `0x+0.0°` | **`0x+0.0°`** | 教程未 K 演化，改用下方「随机植入」做抽帧跳变 |
| **循环演化** | Cycle Evolution | 未勾选（`关`） | **未勾选（`关`）** | 若需无缝循环可开启 |
| **循环（旋转次数）** | Cycle (in Revolutions) | 置灰 `1` | 置灰 `1` | 随循环演化开关启用 |
| **随机植入** | Random Seed | `0` → `220`（演示手动拖动） | **表达式驱动**（见步骤 5） | 决定切角随机形状 |

---

### 步骤 5：`[AE原生]` 写入抽帧跳动表达式（随机植入 / Random Seed）

![抽帧跳动表达式与随机植入取整实证](images/05_random_seed_expression.jpg)

1. `[必做]` 展开预合成层 `毛边 → 演化选项`，找到 **`随机植入 (Random Seed)`**。
2. `[必做]` 按住 **`Alt` 键点击秒表**打开表达式输入框，按需要的跳动频率写入以下任一表达式：

| 跳动节奏 | 演示表达式原文 | 实测时间码与结果证据 | 适用场景 |
| --- | --- | --- | --- |
| 慢速（1 次/秒） | `time` | `00:00:02:11` (`2.44 s`) → **`2`** | 缓慢节奏、片尾定格、抒情段落 |
| 中速（约 3 次/秒） | `time*3` | `00:00:01:21` (`1.84 s`) → `1.84×3=5.52` → **`6`** | 常规动漫 PV、轻松日常卡点 |
| 快速（约 5 次/秒 · **演示终态**） | `time*5` | `00:00:00:00` (`0.00 s`) → **`0`** | 活泼鬼畜、高能副歌、贴纸闪烁 |

3. **`[重要像素发现：AE 对 Random Seed 的取整机制]`**
   - 核验帧 `[02:31]` 显示：表达式为 `time*3`，当前时间码为 `00:00:01:21`（在 `25 fps` 下即 `1 + 21/25 = 1.84 s`），数学乘积为 `1.84 × 3 = 5.52`，而 AE 红色显示值为 **`6`**！
   - 这实证了 **`随机植入` 属性会对浮点结果自动四舍五入取整**，因此在 `0.5 / N` 秒时会提前发生第一次跳变（`t = 0.00 ~ 0.16s` 值为 `0`，`0.17s` 就跳为 `1`），首段停留时长只有后续周期的一半。
   - **精确等间距抽帧写法（进阶推荐）**：

```javascript
// 精确每秒切换 N 次，且每段停留时长完全等长（推荐 N = 3、4、5 或与 BPM 拍点同步）
Math.floor(time * 5);

// 进阶：精确对齐音乐 BPM（例如 128 BPM，每半拍跳变一次）
var bpm = 128;
var jumpsPerBeat = 2; // 1 = 每拍跳一次，2 = 每半拍跳一次
Math.floor(time * (bpm / 60) * jumpsPerBeat);

// 进阶：若希望不同立绘卡片互不相同，给每个图层加唯一偏移
Math.floor(time * 5) + index * 100;
```

---

## 6. 避坑排错表与进阶玩法

![避坑速查表、参数调优与原生自动化方案](images/06_troubleshooting_and_automation.jpg)

### 6.1 高频排错对照表

| 常见故障现象 | 根因定位 | 精确解决方案 |
| --- | --- | --- |
| 底层白边泛灰、带角色杂色或半透明 | `简单阻塞工具` 的「视图」仍停留在 `最终输出` | 必须改为 **`遮罩 (Matte)`**，才能输出纯黑白高反差轮廓 |
| 人物背后出现一块大**纯黑矩形**遮住背景 | 未添加 `提取 (Extract)`，或黑场仍为 `0` | 紧接 `简单阻塞工具` 后添加 `抠像 → 提取`，设置 `通道=明亮度`、`黑场=100`、`白场=255` |
| 加完 `毛边` 后白边被平直切齐/边缘丢失 | 跳过预合成，直接把 `毛边` 挂在未预合成的 PNG 上 | 先选中 Layer 2 按 `Ctrl+Shift+C` 预合成（选**「将所有属性移动到新合成」**），再在预合成外加 `毛边` |
| 边缘像破碎水渍而不是利落卡通折角 | `边缘类型` 停在默认 `粗糙化`，或 `比例` 过小、`锐度` 太低 | `边缘类型` 改为 **`剪切`**；`边缘锐度` 拉满 **`10.00`**；`比例` 放大到 **`150~220`**（演示 `171.0`）；`复杂度` 保持 **`2`** |
| 白边太薄甚至消失，贴着人物边缘 | `简单阻塞工具` 的负值不够大，或 `毛边` 的 `边界` 太大 | 两者配合调整：扩大阻塞负值（如 `-41.30 → -60`）或适当减小毛边 `边界`（如 `62 → 40`） |
| 第一个跳变比后面的快一倍 | `time*N` 被 AE 对随机植入自动四舍五入取整 | 改写为 **`Math.floor(time * N)`**，确保每次切换间隔严格一致 |
| 人物缩放/位移后卡片和人物脱节 | 仅对 Layer 1 做了变换 | 将 Layer 1 的父子级绑定到 Layer 2（或双层一起再打预合成）统一做位置/缩放/抖动动画 |

### 6.2 进阶美化方向（全部可纯 AE 原生完成）

1. **双层彩色卡纸 / 投影立体感**：再复制一份白卡预合成放底层，用 `[AE原生] 填充 (Fill)` 改成深棕色或主题色并向右下偏移 `8~15 px`（见参考 PV `[00:10]` 中白卡背后的深棕硬投影！）。
2. **卡点切换造型**：不写 `time*N`，改用 `随机植入` 关键帧（右键切换为 **`定格关键帧 Toggle Hold Keyframe`**）精确卡在鼓点上切换剪影形状。
3. **配合父级控制**：为顶层立绘和底层白卡预合成建立统一空对象父级，或给双层整体加轻微 `wiggle(4, 2)` 旋转摇摆，贴合《粛聖!!》等活泼 PV 风格。
4. **高清立绘比例换算公式**：若你的立绘高度为 `H px`，可按演示 `timg.png` 高度 `669 px` 等比放大：`阻塞遮罩 ≈ -41.3 × (H / 669)`，`毛边·边界 ≈ 62 × (H / 669)`，`毛边·比例 ≈ 171 × (H / 669)`。

---

## 7. 自动化执行边界与一键搭建 JSX

### 7.1 工具执行梯队

由于本效果 **`[纯 AE 原生 · 零第三方插件]`**，所有属性、菜单与表达式均可安全脚本化：

1. **首选 · ExtendScript / JSX 脚本一键搭建**：通过宿主 AE 脚本接口运行下方 JSX，直接完成复制底层、添加 `ADBE Simple Choker`、`ADBE Extract`、预合成、添加 `ADBE Roughen Edges`、写入随机植入表达式并回读校验 `expressionError`。
2. **次选 · `ok-use` 面板交互**：仅在需要查看 AE 界面弹窗、检查预合成选项或人工比对预览帧时使用。
3. **兜底 · `computer use` 键鼠操作**：仅在脚本接口不可用时操作顶部菜单与秒表。
4. **人工兜底**：针对不同角色线稿密度、背景对比度及音乐卡点节奏，人工微调 `阻塞遮罩`、`边界`、`比例` 与表达式倍率 `N`。

### 7.2 零插件一键自动搭建 JSX（直接复制运行）

```javascript
// AE 纯原生「卡通卡片人物白边抽帧背板」一键搭建脚本
// 用法：在 AE 合成中选中 1 张带透明通道的人物立绘图层，运行本脚本
(function buildCartoonCardCharacter() {
  var comp = app.project.activeItem;
  if (!(comp instanceof CompItem)) {
    alert("请先打开并激活一个合成！");
    return;
  }
  if (comp.selectedLayers.length !== 1) {
    alert("请仅选中 1 个带透明通道的人物立绘图层！");
    return;
  }

  // ===== 可调参数（默认值为演示素材 640x669 实测终值）=====
  var CFG = {
    chokeMatte: -41.30,           // 简单阻塞工具：负向扩展
    extractBlackPoint: 100,       // 提取：黑场（抽掉黑框）
    extractWhitePoint: 255,       // 提取：白场
    roughenBorder: 62.00,         // 毛边：边界
    roughenSharpness: 10.00,      // 毛边：边缘锐度
    roughenFractalInfluence: 1.0, // 毛边：分形影响
    roughenScale: 171.0,          // 毛边：比例
    roughenComplexity: 2,         // 毛边：复杂度
    seedExpr: "Math.floor(time * 5)" // 精准每秒5次；原教程终态为 "time*5"
  };

  app.beginUndoGroup("Build Cartoon Card Character");
  try {
    var topLayer = comp.selectedLayers[0];
    var cardSourceLayer = topLayer.duplicate();
    cardSourceLayer.moveAfter(topLayer);
    cardSourceLayer.name = topLayer.name + "_白卡底";

    // 1. 简单阻塞工具 (Simple Choker)
    var fx = cardSourceLayer.property("ADBE Effect Parade");
    var choker = fx.addProperty("ADBE Simple Choker");
    choker.property("ADBE Simple Choker-0001").setValue(2); // View = Matte（遮罩）
    choker.property("ADBE Simple Choker-0002").setValue(CFG.chokeMatte);

    // 2. 提取 (Extract)
    var extract = fx.addProperty("ADBE Extract");
    extract.property("ADBE Extract-0001").setValue(1); // Channel = Luminance（明亮度）
    extract.property("ADBE Extract-0002").setValue(CFG.extractBlackPoint);
    extract.property("ADBE Extract-0003").setValue(CFG.extractWhitePoint);
    extract.property("ADBE Extract-0004").setValue(0); // Black Softness
    extract.property("ADBE Extract-0005").setValue(0); // White Softness
    extract.property("ADBE Extract-0006").setValue(0); // Invert = Off

    // 3. 预合成（moveAllAttributes = true，等效勾选「将所有属性移动到新合成」）
    var precompName = topLayer.name + "_白卡预合成";
    var precomp = comp.layers.precompose([cardSourceLayer.index], precompName, true);
    var cardLayer = comp.layer(precompName);

    // 4. 毛边 (Roughen Edges)
    var cardFx = cardLayer.property("ADBE Effect Parade");
    var roughen = cardFx.addProperty("ADBE Roughen Edges");
    roughen.property("ADBE Roughen Edges-0001").setValue(2); // Edge Type = Cut（剪切）
    roughen.property("ADBE Roughen Edges-0003").setValue(CFG.roughenBorder);
    roughen.property("ADBE Roughen Edges-0004").setValue(CFG.roughenSharpness);
    roughen.property("ADBE Roughen Edges-0005").setValue(CFG.roughenFractalInfluence);
    roughen.property("ADBE Roughen Edges-0006").setValue(CFG.roughenScale);
    roughen.property("ADBE Roughen Edges-0009").setValue(CFG.roughenComplexity);

    // 5. 随机植入表达式与回读校验
    var seedProp = roughen.property("ADBE Roughen Edges-0013");
    if (seedProp && seedProp.canSetExpression) {
      seedProp.expression = CFG.seedExpr;
      if (seedProp.expressionError !== "") {
        alert("表达式报错：" + seedProp.expressionError);
      }
    }

    // 6. 可选：让白卡预合成跟随顶层立绘统一移动缩放
    // cardLayer.parent = topLayer; // 注意：仅在无遮挡冲突时启用，或反向绑空对象
  } catch (err) {
    alert("搭建失败：" + err.toString());
  } finally {
    app.endUndoGroup();
  }
})();
```

> **JSX 属性索引提示**：不同版本 AE 中 `ADBE Simple Choker`、`ADBE Extract`、`ADBE Roughen Edges` 的下拉枚举索引与 `Random Seed` 内部后缀偶有差异；自动化执行后请立即回读 `effect.property(i).name` 与 `seedProp.expressionError`，确保 `视图 = 遮罩`、`边缘类型 = 剪切` 且表达式零报错。

---

## 8. 交付前验收清单

- [ ] **零第三方插件验证**：工程仅含 `简单阻塞工具`、`提取`、`毛边` 三个原生效果，打开「效果和预设」无缺失插件告警。
- [ ] **透明背景核验**：开启合成视图「切换透明网格」，确认白卡周围为纯净棋盘格，无任何残留黑色矩形框或灰边。
- [ ] **边缘锐利度核验**：放大到 `200%` 检视白卡外框，确认呈硬朗折线切面（`剪切` + `锐度 10.00`），无柔边羽化。
- [ ] **抽帧跳变核验**：连续播放至少 `3 秒`，确认白卡剪影轮廓按预期频率（如每秒 `3` 或 `5` 次）干脆跳变，而非平滑蠕动变形。
- [ ] **表达式零报错核验**：`随机植入` 数值显示红色激活态，展开表达式栏无黄色警告图标或错误提示。
- [ ] **图层层级与联动核验**：原立绘层置于最上方且未被效果影响，白卡预合成居其正下方；若镜头存在平移缩放，双层同步跟随无错位。
- [ ] **分辨率适配核验**：若更换了大于 `640 × 669` 的立绘，已按比例放大 `阻塞遮罩`、`毛边·边界` 与 `毛边·比例`，人物四肢、发梢均包裹完整。
