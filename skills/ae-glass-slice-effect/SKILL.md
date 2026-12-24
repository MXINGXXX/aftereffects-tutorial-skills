---
name: ae-glass-slice-effect
description: 在 Adobe After Effects 中用 100% 原生自带效果（梯度渐变 + CC RepeTile + CC Blobbylize + 卡片擦除）制作长虹玻璃/竖条玻璃切片折射与随机错位抖动墙效果。零第三方插件，支持图片/视频一键替换与 ExtendScript/JSX 全自动构建。适用于「玻璃切片」「长虹玻璃折射」「条纹玻璃墙」「竖条错位转场」「CC Blobbylize 玻璃」等视觉需求。
---

# AE 玻璃切片效果（长虹玻璃折射 + 动态错位抖动墙）

> **插件需求标注**：`[纯 AE 原生 · 零第三方插件]`（内置 `梯度渐变 / CC RepeTile / CC Blobbylize / Card Wipe`） ｜ 分类：**纯 AE 原生**

用 100% After Effects 原生自带效果与内置 Cycore FX（CC）插件，复刻经典竖条长虹玻璃折射切片、折痕高光叠加与随机宽窄抖动玻璃墙效果。全流程零第三方插件，既可手工 5 分钟搭建，也可通过 ExtendScript (JSX) 全自动一键生成。

![总览：玻璃切片效果成品对照与四级合成管线](images/01_overview.png)

## 1. 来源规格与实测元数据

| 项目 | 实测信息 |
| --- | --- |
| 原视频标题 | `【AE教程】AE制作玻璃切片效果` |
| UP 主 | AE胡老师 (`https://space.bilibili.com/360442264`) |
| 视频链接 | `https://www.bilibili.com/video/BV17pUaztEQY/`（`BV17pUaztEQY` / `av117806154718539`） |
| 发布日期 | `2026-12-18` |
| 时长 / 画幅 | `201.2s`（约 `03:21`），源画面 `1280×720` |
| 示例工程规格 | 8 bpc；`基础条纹` `200×1080 / 25 fps / 300 帧`；`拓展渐变` 与主合成 `1920×1080 / 25 fps`；成品工程 `合成 4` 为 `60.00 fps` |

## 2. 依赖与环境（零第三方插件）

本效果仅依赖 After Effects 原生内置效果与随 AE 安装捆绑的 Cycore FX（CC）效果，无需安装任何第三方插件。

| 中文菜单名称 | 英文 / 原生菜单名称 | 所属分组 | AE Match Name | 作用 |
| --- | --- | --- | --- | --- |
| 梯度渐变 | Gradient Ramp | 生成 / Generate | `ADBE Ramp` | 制作单条白左黑右线性灰度条纹 |
| CC RepeTile | CC RepeTile | 风格化 / Stylize | `CC RepeTile` | 将单条渐变横向重复平铺为整排条纹 |
| CC Blobbylize | CC Blobbylize | 扭曲 / Distort | `CC Blobbylize` | 核心折射置换效果（音频口播误称「泡泡球」） |
| 卡片擦除 | Card Wipe | 过渡 / Transition | `ADBE Card Wipe` | 在不翻面的前提下用位置抖动制造条纹宽窄随机错位 |

> **[纠偏]** 原片音频转写中 `[01:10]` 提到的「泡泡球」在 AE 效果控件与扭曲菜单中实测准确名称为 **`CC Blobbylize`**（中文界面下亦直显英文，位于 `效果 → 扭曲 → CC Blobbylize`），**不是** `CC Glass`、`CC Ball Action`、`CC Lens` 或 `置换图 (Displacement Map)`。

## 3. 核心原理

1. **灰度高度图驱动折射**：单个 `200×1080` 纯色层用「白左黑右」线性渐变形成一个斜坡周期；用 `CC RepeTile` 横向平铺为 `31` 条连续锯齿波（白→黑硬切边界）。
2. **`CC Blobbylize` 光学置换**：以条纹预合成作为 `Blob Layer`（取 `Lightness / 亮度`），每个锯齿波的渐变斜率被解算为曲面法线，产生竖条圆柱状玻璃折射拉扯；锯齿硬切处形成玻璃切片接缝。
3. **高光折痕增强**：将同一条纹预合成保留在主合成顶层、混合模式设为 **`叠加 (Overlay)`**，亮面增强高光、暗面压暗折痕，玻璃立体感翻倍。
4. **随机错位抖动墙（可选）**：在条纹预合成外再包一层，对其加 `卡片擦除 (Card Wipe)`，固定 **`过渡完成 = 0%`** 阻止翻面，设置 **`行数 = 1`**、**`列数 = 可见条纹根数 (31)`**，仅打开 **`位置抖动 (Position Jitter)`** 的 X 轴抖动，让每根玻璃条独立左右偏移、实时重组。

## 4. 合成依赖树与图层栈

原片演示了从新建合成到套用提前准备的成品工程两段命名，下表同时列出推荐规范名与原片工程对应名：

```text
主合成（原片：合成 6 | 1920×1080, 25 fps）
├── #1 抖动条纹（原片：合成 4 | 混合模式：叠加 Overlay）
│   ├── #1 拓展渐变（原片：合成 1 | fx: 卡片擦除 Card Wipe）
│   │   └── #1 基础条纹（原片：合成 2 | fx: CC RepeTile + X方向缩放约31%）
│   │       └── #1 黑色纯色（200×1080 | fx: 梯度渐变 Gradient Ramp）
│   └── #2 黑色纯色（原片：黑色 纯色 2 | 垫底防抖动露出透明黑洞）
└── #2 目标图片 / 视频（fx: CC Blobbylize | Blob Layer → #1 抖动条纹 / 源）
```

> 若只需要**静态等宽玻璃切片**，可跳过 `抖动条纹` 一层，直接将 `拓展渐变` 放到主合成 `#1` 设为 `叠加 (Overlay)`。

| 合成层级 | 推荐名称（原片名） | 尺寸 / 帧率 | 图层与顺序（自上而下） | 混合模式 / 开关 |
| --- | --- | --- | --- | --- |
| 第 1 级 | `基础条纹`（`合成 2`） | `200×1080` / `25 fps` | `#1 黑色纯色`（`Gradient Ramp`） | 正常（Normal） |
| 第 2 级 | `拓展渐变`（`合成 1`） | `1920×1080` / `25~60 fps` | `#1 基础条纹`（`CC RepeTile` + 缩小） | 正常（Normal） |
| 第 3 级 | `抖动条纹`（`合成 4`，可选） | `1920×1080` / `60 fps` | `#1 拓展渐变`（`Card Wipe`）；`#2 黑色纯色` | 正常（Normal） |
| 第 4 级 | `主合成`（`合成 6`） | `1920×1080` / `25 fps` | `#1 抖动条纹`；`#2 图片或视频素材`（`CC Blobbylize`） | `#1` 为 **叠加 (Overlay)**；`#2` 为正常 |

## 5. 分步操作指南

### 步骤 1：创建基础条纹合成（`200×1080`）

对应原片 `[00:17~00:43]`。

![步骤 1：基础条纹合成设置与梯度渐变坐标实测](images/02_step1_base_stripe.png)

1. `[必做]` 新建合成，命名为 `基础条纹`，宽度 **`200 px`**、高度 **`1080 px`**、方形像素、`25 fps`、持续时间 **`300 帧 (12 s)`**。
2. `[必做]` 在合成内新建同尺寸 `黑色纯色` 图层（原片名 `黑色 纯色 3`）。
3. `[必做]` 添加 `效果 → 生成 → 梯度渐变 (Effect → Generate → Gradient Ramp)`，逐像素核对参数如下：

| 参数（中 / 英） | 原片实测值 `[00:40]` | 推荐整值（脚本/手工） | 说明 |
| --- | --- | --- | --- |
| 渐变起点 / Start of Ramp | **`204.3, 538.7`** | `200, 540` | 位于画布右侧中线 |
| 起始颜色 / Start Color | **黑色 `#000000`** | `#000000` | 右侧为黑 |
| 渐变终点 / End of Ramp | **`2.3, 536.4`** | `0, 540` | 位于画布左侧中线 |
| 结束颜色 / End Color | **白色 `#FFFFFF`** | `#FFFFFF` | 左侧为白 |
| 渐变形状 / Ramp Shape | **线性渐变 (Linear Ramp)** | Linear Ramp | 不可选径向 |
| 渐变散射 / Ramp Scatter | **`0.0`** | `0.0` | 默认 |
| 与原始图像混合 / Blend With Original | **`0.0%`** | `0.0%` | 默认 |

> **[像素核验]** 对 `[00:40]` 帧 `y=300` 行采样确认：左侧 `x=785` 亮度 `L=235`（白），右侧 `x=845` 亮度 `L=19`（黑），呈严格**白左黑右**线性过渡。

---

### 步骤 2：拓展渐变（`CC RepeTile` 平铺 + 缩放）

对应原片 `[00:48~01:10]` 与 `[02:46]`。

![步骤 2：CC RepeTile 演示值与 31 条成品工程值对比](images/03_step2_repetile.png)

1. `[必做]` 新建 `1920×1080` 合成，命名为 `拓展渐变`（原片演示阶段为 `25 fps`；成品工程 `合成 1` 为 `60 fps`）。
2. `[必做]` 拖入 `基础条纹` 合成，居中对齐。
3. `[必做]` 添加 `效果 → 风格化 → CC RepeTile (Effect → Stylize → CC RepeTile)`。

| 参数（中 / 英） | 演示合成实测值 `[01:07]` | 成品工程实测值 `[02:46]`（`合成 1`） | 说明 |
| --- | --- | --- | --- |
| `Expand Right`（向右拓展） | `986` | **`3508`** | 横向重复填充 |
| `Expand Left`（向左拓展） | `1347` | **`4334`** | 横向重复填充 |
| `Expand Down`（向下拓展） | `0` | **`0`** | 不纵向拓展 |
| `Expand Up`（向上拓展） | `0` | **`0`** | 不纵向拓展 |
| `Tiling`（平铺方式） | `Repeat` | **`Repeat`** | 保持锯齿硬切边界 |
| `Blend Borders`（混合边缘） | `0.0%` | **`0.0%`** | 保持锋利切片线 |

4. `[必做]` **缩放图层（Scale）**：原片未展开时间轴的 `变换 → 缩放` 属性栏（**未露出精确百分比 / 按比例调整**）。对 `[02:46]` 画面做亮度跳变峰计数确认：画幅内共 **`31` 根**可见条纹（每条约 `62 px` 宽），按原片单条 `200 px` 折算，**X 轴缩放约 `31%`**（若保持原垂直满高，请关闭等比缩放锁，设置 `Scale = [31%, 100%]`，并将 `Expand Left / Right` 设为左右各 **`3100~4500`** 以铺满 `1920` 宽并留出抖动余量）。
5. `[可调]` 若要更粗/更细的长虹玻璃条纹，可按「`1920 ÷ 期望条数`」反推单条宽度与缩放比例；但若后续叠加 `卡片擦除`，必须同步修改 `列数 (Columns)` 使其相等。

---

### 步骤 3：主合成应用 `CC Blobbylize` 置换与 `叠加` 高光

对应原片 `[01:13~02:28]`。

![步骤 3：CC Blobbylize 菜单核实、静图/视频双参数与叠加模式](images/04_step3_blobbylize.png)

1. `[必做]` 新建主合成（`1920×1080`，`25 fps`）。
2. `[必做]` 放入两层：
   - **`#1` 顶层**：`拓展渐变`（或完成步骤 4 后的 `抖动条纹` 预合成）
   - **`#2` 底层**：要处理的照片或视频素材（原片先演示静图 JPG，后在 `[02:07]` 用 `Alt` 拖拽直接替换为 MP4 视频）
3. `[必做]` 选中 **`#2` 图片/视频层**，添加 **`效果 → 扭曲 → CC Blobbylize (Effect → Distort → CC Blobbylize)`**。
4. `[必做]` 在 `Blobbiness` 组内设置置换来源与属性：

| 参数（中 / 英） | 静图版实测 `[01:52]` | 视频版实测 `[02:28]` | 说明 |
| --- | --- | --- | --- |
| `Blob Layer`（置换图层） | **`1. 合成 4` · `源 (Source)`** | **`1. 合成 4` · `源 (Source)`** | 必须指向已预合成的条纹层 |
| `Property`（采样属性） | **`Lightness`**（亮度） | **`Lightness`**（亮度） | 按灰度明暗折射 |
| `Softness`（柔和度） | **`16.5`**（初试 `20.0 → 17.3 → 16.5`） | **`7.8`**（初试 `16.5 → 2.6 → 8.0 → 7.8`） | 数值越小玻璃折棱越硬朗锐利 |
| `Cut Away`（切除阈值） | **`11.0`**（初试 `25.0 → 0.0 → 11.0`） | **`1.0`**（初试 `19.0 → 0.0 → 1.0`） | 控制暗部切边收缩；越小边缘越饱满连续 |
| `Light` / `Shading` | **未展开修改（默认）** | **未展开修改（默认）** | 原片全程未改动灯光与着色 |

5. `[必做]` 将 **`#1` 条纹层**的混合模式由 `正常 (Normal)` 改为 **`叠加 (Overlay)`**（对应 `[01:56~01:58]` 实测帧；若不开启此层显示，也可独立得到无高光折痕的纯折射版本）。
6. `[说明]` **发光 / 模糊核验**：原片主合成中**未**添加 Glow（发光）、Fast Box Blur（模糊）或调色效果；片头 `[00:02]` 的商业成品光泽感属于进阶包装（见第 8 节）。

> **[技巧]** 需要换素材时，在项目面板按住 `Alt`（macOS 为 `Option`）拖新视频/图片直接覆盖主合成 `#2` 层即可保留全部 `CC Blobbylize` 参数。

---

### 步骤 4：进阶动态错位墙——`卡片擦除 (Card Wipe)`

对应原片 `[02:32~03:04]`。

![步骤 4：卡片擦除完整参数面板、0% 避坑与抖动前后对比](images/05_step4_card_wipe.png)

1. `[必做]` 将 `拓展渐变`（原片 `合成 1`）**预合成**，命名为 `抖动条纹`（原片 `合成 4`，建议 `60 fps` 使抖动更丝滑）。
2. `[必做]` 进入 `抖动条纹` 合成，在 `拓展渐变` **下方**新建一层 `黑色纯色`（原片名 `黑色 纯色 2`）垫底，防止卡片横向抖动后露透明缝隙。
3. `[必做]` 选中顶层 `拓展渐变`，添加 **`效果 → 过渡 → 卡片擦除 (Effect → Transition → Card Wipe)`**，按实测核验逐项填写：

| 参数（中 / 英） | 原片实测值 `[02:55]` / `[03:01]` | 标记 | 说明 |
| --- | --- | --- | --- |
| 过渡完成 / Transition Completion | **`0%`** | `[纠偏]` | 务必固定 `0%`！原片 `[02:40]` 为 `25%` 会误触发卡片翻面变黑 |
| 过渡宽度 / Transition Width | `50%` | 默认 | `0%` 状态下不参与过渡 |
| 背面图层 / Back Layer | `1. 合成 1` · `源 (Source)` | `[必做]` | 指向自身 |
| 行数和列数 / Rows & Columns | **`独立 (Independent)`** | `[必做]` | 解除行列联动 |
| 行数 / Rows | **`1`** | `[纠偏]` | 最小值为 `1`（AE 中不可设为 `0`，只切竖条不切横行） |
| 列数 / Columns | **`31`** | `[必做]` | **须严格等于画面中可见的渐变条纹根数**（原片从 `17` 调至 `31`） |
| 卡片缩放 / Card Scale | `1.00` | 默认 | 保持严丝合缝 |
| 翻转轴 / Flip Axis | `X` | 默认 | `过渡完成=0%` 时不生效 |
| 翻转方向 / Flip Direction | `正向` | 默认 | 同上 |
| 翻转顺序 / Flip Order | `从左到右` | 默认 | 同上 |
| 渐变图层 / Gradient Layer | `1. 合成 1` · `源 (Source)` | 默认 | 保持默认即可 |
| 随机时间 / Jitter Amount | `0.00` | 默认 | 不使用 |
| 随机植入 / Random Seed | `1` | `[可调]` | 换随机分布样式时可修改 |
| 摄像机系统 / Camera System | `摄像机位置` | 默认 | 保持默认 |
| **位置抖动 → X 抖动量** / X Jitter Amount | **`1.51`** | `[必做]` | 核心参数：制造玻璃条宽窄不均、左右错位 |
| **位置抖动 → X 抖动速度** / X Jitter Speed | **`2.00`**（`[02:58]` 初值 `1.00` → `[03:01]` 改为 `2.00`） | `[可调]` | 设为 `0.00` 可静止定格错位；越大动态重组越快 |
| Y / Z 抖动量 | `0.00` / `0.00` | `[必做]` | 关闭纵向与纵深抖动，保持竖条整齐 |
| Y / Z 抖动速度 | `1.00` / `1.00` | 默认 | 抖动量为 `0` 时无效 |

4. `[必做]` 回到主合成，确保 `#1` 层为 `抖动条纹`（混合模式 **`叠加 Overlay`**），`#2` 素材层 `CC Blobbylize` 的 `Blob Layer` 指向 `#1 抖动条纹`。

---

## 6. 供应商中立 AE 自动化边界（ExtendScript / JSX & MCP）

本效果 **100% 由 AE 原生自带效果与内置 CC 插件构成，零第三方插件依赖，完全可通过 ExtendScript (JSX) 一次脚本化全自动生成**（包括创建 4 级合成、新建纯色层、添加全部 4 个效果、写入实测参数、设定 `叠加 (Overlay)` 混合模式）。

### 执行通道优先级

1. **首选（AE 脚本 / JSX 通道）**：若当前环境连接了具备脚本执行能力的 AE 自动化接口，直接运行下方 JSX 蓝图创建完整工程骨架；随后读取渲染帧或预览截图目检条纹对齐与折射强度。
2. **备选一（UI 自动化 `ok-use`）**：无脚本通道时，通过 UI 自动化逐项新建合成、点击效果菜单添加 `CC Blobbylize` 与 `Card Wipe`。
3. **备选二（`computer use`）**：仅在特定对话框或快捷键失焦时介入点击。
4. **最终兜底（人工微调）**：替换最终素材后，根据画面主体的明暗对比手工微调 `Softness`、`Cut Away`、`X 抖动量` 与 `X 抖动速度`。

### 全自动 ExtendScript (JSX) 核心参考（纯原生 Match Name）

```javascript
(function () {
    app.beginUndoGroup("Build Glass Slice Effect");
    var proj = app.project;

    // 1. 基础条纹 (200x1080, 25fps, 12s)
    var baseComp = proj.items.addComp("基础条纹", 200, 1080, 1, 12, 25);
    var rampSolid = baseComp.layers.addSolid([0, 0, 0], "条纹渐变底", 200, 1080, 1, 12);
    var ramp = rampSolid.property("ADBE Effect Parade").addProperty("ADBE Ramp");
    ramp.property("ADBE Ramp-0001").setValue([200, 540]); // 起点右侧
    ramp.property("ADBE Ramp-0002").setValue([0, 0, 0]);  // 黑色
    ramp.property("ADBE Ramp-0003").setValue([0, 540]);   // 终点左侧
    ramp.property("ADBE Ramp-0004").setValue([1, 1, 1]);  // 白色

    // 2. 拓展渐变 (1920x1080, 60fps, 12s) -> 31条可见
    var tileComp = proj.items.addComp("拓展渐变", 1920, 1080, 1, 12, 60);
    var baseLayer = tileComp.layers.add(baseComp);
    var rep = baseLayer.property("ADBE Effect Parade").addProperty("CC RepeTile");
    rep.property("CC RepeTile-0001").setValue(3508); // Expand Right
    rep.property("CC RepeTile-0002").setValue(4334); // Expand Left
    rep.property("CC RepeTile-0003").setValue(0);    // Expand Down
    rep.property("CC RepeTile-0004").setValue(0);    // Expand Up
    baseLayer.property("ADBE Transform Group").property("ADBE Scale").setValue([31, 100]);

    // 3. 抖动条纹 (1920x1080, 60fps, 12s) -> Card Wipe 31列
    var jitterComp = proj.items.addComp("抖动条纹", 1920, 1080, 1, 12, 60);
    jitterComp.layers.addSolid([0, 0, 0], "黑色垫底", 1920, 1080, 1, 12);
    var tileLayer = jitterComp.layers.add(tileComp);
    var cw = tileLayer.property("ADBE Effect Parade").addProperty("ADBE Card Wipe");
    cw.property("ADBE Card Wipe-0001").setValue(0);     // Transition Completion = 0%
    cw.property("ADBE Card Wipe-0004").setValue(2);     // Rows & Columns: Independent
    cw.property("ADBE Card Wipe-0005").setValue(1);     // Rows = 1
    cw.property("ADBE Card Wipe-0006").setValue(31);    // Columns = 31
    cw.property("ADBE Card Wipe-0023").setValue(1.51);  // X Jitter Amount (按AE版本核对属性索引)
    cw.property("ADBE Card Wipe-0024").setValue(2.00);  // X Jitter Speed

    // 4. 主合成 (1920x1080, 25fps, 12s)
    var mainComp = proj.items.addComp("玻璃切片_主合成", 1920, 1080, 1, 12, 25);
    var holder = mainComp.layers.addSolid([0.18, 0.22, 0.30], "替换为图片或视频", 1920, 1080, 1, 12);
    var topStripe = mainComp.layers.add(jitterComp);
    topStripe.blendingMode = BlendingMode.OVERLAY;

    var blob = holder.property("ADBE Effect Parade").addProperty("CC Blobbylize");
    blob.property("CC Blobbylize-0002").setValue(topStripe.index); // Blob Layer = #1
    blob.property("CC Blobbylize-0003").setValue(5);               // Property: Lightness (核对枚举)
    blob.property("CC Blobbylize-0004").setValue(7.8);             // Softness
    blob.property("CC Blobbylize-0005").setValue(1.0);             // Cut Away

    app.endUndoGroup();
})();
```

> **注意**：`Card Wipe` 与 `CC Blobbylize` 在不同 AE 大版本中少量参数索引可能存在微小偏移；脚本执行后应遍历 `property(i).name` 二次核对 `Transition Completion = 0%`、`Rows = 1`、`Columns = 31`、`Property = Lightness` 与 `X Jitter Amount = 1.51`（推荐使用属性显示名匹配或执行后读回验证）。

## 7. 排错速查表

![终效对比与常见排错速查](images/06_mcp_final_compare.png)

| 异常现象 | 根因 | 解决方式 |
| --- | --- | --- |
| 条纹切缝错位、把一条渐变切成了两半 | `Card Wipe` 的 `列数 (Columns)` ≠ `拓展渐变` 内实际可见的条纹数量 | 放大预览数清画幅内条纹总根数（本例实测 `31`），把 `Columns` 改为完全相同的整数 |
| 加了 `CC Blobbylize` 画面完全无折射 | 直接把带有 `Gradient Ramp` 效果的**未预合成纯色层**喂给 `Blob Layer` | 必须先将条纹与平铺效果**预合成**，并在 `Blob Layer` 下拉选择 `源 (Source)` |
| 玻璃折痕平直、锯齿或凹凸方向诡异 | `Gradient Ramp` 设成了垂直方向或径向，或缩放时破坏了横向周期 | 确保为水平线性渐变、白左黑右（`200,540` 黑 → `0,540` 白） |
| 加上 `卡片擦除` 后画面整片变黑或斜着翻过去 | 误改了 `过渡完成 (Transition Completion)` 大于 `0%` | 将 `过渡完成` 固定为 **`0%`**，仅靠 `位置抖动 → X 抖动量` 产生错位 |
| 玻璃墙缝隙太大、露透明底或画面边缘穿帮 | `抖动条纹` 内未垫黑底，或 `X 抖动量` 调得过高 | 在 `抖动条纹` 底部加一层 `黑色纯色`；将 `X 抖动量` 收到 `0.3~1.5`，或把底图略微放大到 `105%` |
| 画面太暗或高光死白 | 顶层条纹用 `叠加 (Overlay)` 且纯黑纯白对比度 `100%` | 降低顶层 `抖动条纹` 的不透明度（如 `30%~60%`），或改用 `柔光 (Soft Light)` |
| 换用新视频后效果太碎/边缘发黑 | 视频素材对比度高，沿用了静图参数 `Cut Away = 11.0` | 将 `Cut Away` 降至 `0.0~1.5`，`Softness` 调至 `6.0~10.0` |

## 8. 商业级进阶扩展

- **复刻片头 `[00:02]` 电影感长虹玻璃**：在主合成 `#1` 与 `#2` 下方或顶部新建调整图层，按需叠加轻度 `发光 (Glow)`、`曲线 (Curves)` 压暗暗部、`色差 / 通道偏移 (Shift Channels)`，即可做出类似商业宣传片封面的冷暖撞色玻璃墙。
- **玻璃擦除入场转场**：给 `拓展渐变` 中 `基础条纹` 的水平位置加关键帧，或给 `抖动条纹` 的 `X 抖动量` 从 `3.0` 收到 `0.0`，同时把 `CC Blobbylize → Cut Away` 键入平滑缓动，可做出丝滑的长虹玻璃扫光入场。
- **局部玻璃遮罩**：在主合成顶部对 `#1 抖动条纹` 画羽化矩形蒙版，并在 `#2` 层复制同一份蒙版控制效果作用域，即可实现人物主体清晰、背景被玻璃切片扭曲的分层景深感。

## 9. 验收清单

- [ ] `基础条纹` 为 `200×1080`，`梯度渐变` 呈水平白左黑右线性渐变
- [ ] `拓展渐变` 使用 `CC RepeTile`（`Tiling = Repeat`、`Blend Borders = 0.0%`）横向铺满 `1920` 宽，画幅内可见条纹数明确（标准版 **`31` 条**）
- [ ] 主合成 `#2` 素材层添加的是 **`CC Blobbylize`**（非 `CC Glass`），`Blob Layer` 指向已预合成的条纹层（`源`），`Property = Lightness`
- [ ] 顶层条纹混合模式设为 **`叠加 (Overlay)`**（可按需降不透明度或换 `柔光`）
- [ ] 若启用动态错位：`抖动条纹` 含垫底 `黑色纯色`，`Card Wipe` 中 `过渡完成 = 0%`、`行数 = 1`、`列数 = 实际条纹数 (31)`、`X 抖动量 > 0`（参考 `1.51`）、`Y/Z 抖动量 = 0`
- [ ] 拖动时间线播放 `10~15` 帧（如帧 `00037` vs `00048`），确认条纹宽窄与黑缝随 `X 抖动速度` 实时错位重组且无报错黑屏
