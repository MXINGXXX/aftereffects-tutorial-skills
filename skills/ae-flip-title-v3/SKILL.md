---
name: ae-flip-title-v3
description: 复刻「流浪地球3」风格双面分块 3D 翻转标题动画 3.0 版本（After Effects）。支持将正反两张海报/文字预合成按 7×4 网格切片为独立 3D 预合成、背面 Z 轴偏移防共面闪烁、正反对应块父子级挂钩，实现任意顺序与节奏的逐块自定义翻转。触发词：流浪地球翻转、翻转标题、分块翻转、卡片翻转、3D 翻牌、双面翻转、逐块翻转、Cut By Mask、flip title、tile flip、split card flip、wandering earth flip、grid flip animation、3D card reveal。
---

# 流浪地球3 翻转动画 3.0（AE 双面分块自定义翻转）

`[需扩展: Cut By Mask]`（注：`Cut By Mask` 为 AE ScriptUI 切片脚本面板，而非 C++ `.aex` 渲染插件；无该扩展时可直接改用下方纯 AE 原生 ExtendScript 自动切片或原生 `Card Dance` 方案替代。）

本技能蒸馏自 B 站 UP 主 **AE胡老师** 的教程《【AE教程】流浪地球3翻转动画3.0版本》（`BV1PcC4zzEwF`），所有尺寸、帧率、坐标步长、摄像机参数及主色系 HEX 均经本地 WinRT 中文 OCR（`zh-Hans-CN`）+ Pillow 放大核验 + 像素采样确认。

![成片总览与色系采样](images/01_overview_v3.jpg)

## 1. 适用场景与版本演进对比

当你需要制作**海报级双面标题翻牌**、**片头 LOGO 切换**，且要求**每一块都能单独控制翻转顺序、速度曲线与停留节奏**时，优先采用本 3.0 方案：

| 版本 | 核心做法 | 优点 | 局限 |
| --- | --- | --- | --- |
| **1.0 基础版** | 平面翻转 + 随机时间偏移 + 影子技巧 | 上手快 | 无真实 3D 厚度，近看扁平 |
| **2.0 E3D 版** | Element 3D 挤出真实厚度 | 侧面厚度与金属质感真实 | 翻转节奏受插件模型组限制，难逐块自由定制 |
| **3.0 自由版（本技能）** | `Cut By Mask` 切分 28 块独立 3D 预合成 + 正反 Z 偏移挂钩 | **任意块、任意顺序、任意缓动自由翻转** | 默认仍是薄片，需明显厚边时可叠层伪厚度 |

## 2. 像素核实参数与主色系

> **帧率纠偏提示**：教程录屏视频本身为 `1920×1080 @ 30.00 fps`（时长 `04:03`），工程内引用的参考预览 MP4 亦为 `30.00 fps`；但实际工作主合成 **`bbbb`** 为 **`25.00 fps`**，请勿混淆。

| 参数项 | 实测终值 | 核实来源 / 说明 |
| --- | --- | --- |
| **主合成 `bbbb` 尺寸** | `1195 × 687 px`（像素长宽比 `1.00`） | 项目面板核实（与正面素材图尺寸一致） |
| **主合成帧率 / 时长** | `25.00 fps` / `00:00:30:00` | 项目面板与时间轴标尺双重核实 |
| **3D 渲染器** | **经典 3D（Classic 3D）** | 合成渲染器下拉框 |
| **网格切片规模** | **7 列 × 4 行 = 28 块** | `imagePreComp1` ～ `imagePreComp28` |
| **单块中心步长** | `ΔX = 170.0 px`、`ΔY = 171.0 px` | `7×170=1190`，`4×171=684`（实测位置 `425, 595, 765, 935`） |
| **双节点摄像机** | 胶片 `36.00 mm`、焦距 `≈56.2 mm`、模糊层次 `10%` | 摄像机设置对话框（接近 `50mm` 预设） |
| **背面 Z 轴偏移** | **`-2.0 px`**（由 `0.0 → -1.5 → -2.0` 确认） | 防止正反两层共面闪烁（Z-fighting） |
| **X 轴翻转角** | 演示值 `0.0° → +72.0° → +158.0° / +182.0°` | 标准翻面终值建议设为 **`+180°` 或 `-180°`** |

### 成片主色系采样（RGB / HEX）

- **主视觉警示红**：`#B72C1D`（`t=00:00` 占 `40.7%`）、`#AF2A1C`（`t=00:12` 占 `26.7%`）
- **合成暗底背景**：`#1D1D1D`（`t=03:00` 画布采样 RGB `29, 29, 29`）
- **亮面浅灰卡片**：`#D7D7D4`（`t=00:12` 占 `32.8%`）、`#CECECC`（`t=00:03` 占 `39.4%`）
- **冷青金属高光**：`#A9B9B5` / `#BBCAC7` / `#AAB4B1`
- **中性阴影灰**：`#6B6B69` / `#6D6E6C` / `#5D605F`
- **文字极亮高光**：`#F9F5EE`

![工程合成与双面素材准备](images/02_comp_and_assets.jpg)

## 3. 分步制作流程（7 步）

### 步骤 1：新建主合成并准备正反双面素材
1. 新建合成（例：`bbbb`），尺寸对齐海报或标题图（教程为 `1195 × 687 px`，实际项目可直接用 `1920 × 1080 px`），帧率设为 **`25.00 fps`**，持续时间 **`30 秒`**，渲染器保持 **经典 3D**。
2. 准备两张同尺寸图片：
   - **正面图**：`bbbb.png`（翻牌前显示内容）
   - **背面图**：`aaaa.png`（翻牌后显示内容；若背面含文字，翻面 `180°` 后可能上下颠倒，需在背面预合成内提前垂直翻转或 `Z` 旋转 `180°` 校准）

### 步骤 2：正面预合成并用 `Cut By Mask` 切片
1. 将正面 `bbbb.png` 拖入主合成，执行 **预合成（Pre-compose）**，选择「将所有属性移动到新合成」（示例名：`bbbb.png 合成 1`）。
2. 在 AE「窗口」菜单打开 **`Cut By Mask`** 扩展脚本面板。
3. 按 **7 列 × 4 行** 规则执行切分，点击 **`OK`** 自动生成 28 个独立预合成图层（`imagePreComp1` ～ `imagePreComp28`）。

![Cut By Mask 扩展脚本面板与切片步骤](images/03_cut_by_mask_ui.jpg)

### 步骤 3：背面图执行完全一致的切片
1. 导入背面 `aaaa.png`，同样先执行 **预合成**（示例名：`aaaa.png 合成 1`）。
2. 再次使用 `Cut By Mask` 按 **完全相同的 7 列 × 4 行** 参数切分为 28 块。
3. 核对两批切片编号与位置一一对应，确保单块中心步长均为 `ΔX = 170.0 px`、`ΔY = 171.0 px`。

### 步骤 4：开启 3D 图层并创建双节点摄像机
1. 选中全部 56 个切片图层（正面 28 + 背面 28），勾选 **3D 图层（3D Layer）** 开关。
2. 新建 **双节点摄像机（Two-Node Camera）**：胶片大小 `36.00 mm`，焦距约 `56.2 mm`（或直接选用 `50mm` 预设），可按需开启景深（模糊层次 `10%`）。

![28块网格坐标推导与双节点摄像机参数](images/04_grid_and_camera.jpg)

### 步骤 5：背面 Z 轴微移 `-2.0 px` 防共面闪烁
1. 选中全部背面切片（`aaaa` 对应的 28 块），展开 **位置（Position）** 属性。
2. 将所有背面切片的 **Z 轴坐标** 由 `0.0` 修改为 **`-2.0 px`**（教程演示先试 `-1.5`，最终定格 `-2.0`）。
3. **避坑**：若 Z 轴差值为 `0`，经典 3D 渲染器在翻转过程中会出现正反面相互穿插闪烁（Z-fighting）；`-2.0 px` 既能彻底消除闪烁，又不会在侧面露出明显缝隙。

### 步骤 6：正反对应块建立父子级挂钩（Parenting）
1. 在时间轴将同一编号的背面块（子层）与正面块（父层）逐对配对。
2. 使用橡皮筋（Pick Whip）或父级下拉菜单，将 **背面切片 `k` 的父级指向正面切片 `k`**（`k = 1..28`），保持当前相对 Z 轴偏移 `-2.0 px`。

![背面Z轴偏移与父子级挂钩](images/05_z_offset_and_parent.jpg)

### 步骤 7：自定义逐块 X 轴翻转关键帧
1. 仅选中需要翻转的 **正面父层**，展开 **X 轴旋转（X Rotation）**。
2. 打关键帧：`0.0°`（正面） → **`+180.0°`** 或 **`-180.0°`**（背面）。教程中演示手动拖动至 `+72.0°`、`+158.0°`、`+182.0°` 展示自由控制效果，正式出片建议落点归整为 `±180°`。
3. 选中关键帧按 `F9` 设为 **缓动（Easy Ease）**，在速度图表中拉出先快后慢或带轻微回弹的机械卡点曲线；将相邻块的起始帧错开 `2–6` 帧，即可做出对角波浪、中心扩散或指定文字顺序的翻转节奏。

![自定义逐块3D X轴翻转动画演示](images/06_custom_flip_rotation.jpg)

## 4. 完整工作流与纯 AE 原生替代方案

![完整工作流与纯AE原生替代方案对照](images/07_workflow_diagram.jpg)

### 原生替代方案 A：ExtendScript 零扩展自动切片（推荐，效果 1:1 等价）
无 `Cut By Mask` 脚本时，可通过 AE 内置 ExtendScript 自动生成 **7 列 × 4 行 = 28 对** 带精确矩形蒙版的预合成，直接挂载父子级并添加 Z 轴偏移 `-2.0 px`（见下方 MCP 执行规范中的脚本模板）。

### 原生替代方案 B：`Card Dance` 卡片舞蹈（免脚本快出）
1. 导入正面图与背面图，对正面图添加原生效果 **`Card Dance`**（`matchName: AD_Card_Dance` 或 `CC` 系列卡片效果）。
2. 设置 **Rows = `4`**、**Columns = `7`**、**Back Layer = `背面图`**。
3. 使用一张黑白渐变纯色预合成作为 `Gradient Layer 1`，驱动卡片 X 轴翻转（`X Rotation` Multiplier = `180`）。
4. **权衡**：搭建速度极快，但无法像独立 3D 预合成那样随意手动选中第 11 块单独拖关键帧改缓动。

### 原生厚度补充方案
若需要明显可见的金属侧边厚度：
- 方式 1：将每个正面切片复制 `2–3` 层，分别设 `Z = -0.5 / -1.0 / -1.5 px` 并用 **填充（`ADBE Fill`）** 染成深灰金属边 `#5D605F`，全部挂钩到正面父层；
- 方式 2：切换为 **Cinema 4D 渲染器** 配合几何选项挤出厚度（渲染耗时高于经典 3D）。

## 5. 供应商中立 AE MCP 执行规范

调用任意兼容 After Effects 的 MCP 执行器时，遵循以下中立规范：

1. **属性定位优先使用 `matchName`**：禁止硬编码中文显示名作为唯一索引，兼容中英文 AE 界面。常用核心 `matchName`：
   - 变换组：`ADBE Transform Group`
   - 位置：`ADBE Position`（3D 数组 `[x, y, z]`）
   - 锚点：`ADBE Anchor Point`
   - X 轴旋转：`ADBE Rotate X`
   - Y 轴旋转：`ADBE Rotate Y`
   - Z 轴旋转：`ADBE Rotate Z`
   - 方向：`ADBE Orientation`
   - 蒙版组：`ADBE Mask Parade` → `ADBE Mask Atom` → `ADBE Mask Shape`
   - 填充效果（伪厚度染色用）：`ADBE Fill`
2. **标准 ExtendScript 自动化执行模板（含 Undo Group 与异常保护）**：

```javascript
app.beginUndoGroup("Build Flip Title v3 (7x4)");
try {
    var proj = app.project;
    var compW = 1190, compH = 684, fps = 25, dur = 30;
    var cols = 7, rows = 4;
    var tileW = compW / cols;   // 170 px
    var tileH = compH / rows;   // 171 px
    var zOffset = -2.0;

    // 假设已存在正面图层 frontSrc 和背面图层 backSrc（同尺寸素材）
    var mainComp = proj.items.addComp("FlipTitle_v3_Main", compW, compH, 1.0, dur, fps);
    mainComp.bgColor = [29/255, 29/255, 29/255]; // #1D1D1D

    var cam = mainComp.layers.addCamera("Camera 1", [compW/2, compH/2]);
    cam.property("ADBE Camera Options Group").property("ADBE Camera Zoom").setValue(compW * 1.56);

    function createTileComp(name, srcItem, col, row) {
        var c = proj.items.addComp(name, tileW, tileH, 1.0, dur, fps);
        var lyr = c.layers.add(srcItem);
        // 反向平移素材使目标区块居中显示
        var px = compW/2 - col * tileW;
        var py = compH/2 - row * tileH;
        lyr.property("ADBE Transform Group").property("ADBE Position").setValue([px, py]);
        return c;
    }

    // 遍历前请替换为实际 projectItem 引用：frontItem / backItem
    if (typeof frontItem !== "undefined" && typeof backItem !== "undefined") {
        var idx = 1;
        for (var r = 0; r < rows; r++) {
            for (var col = 0; col < cols; col++) {
                var cx = tileW * (col + 0.5);
                var cy = tileH * (r + 0.5);

                var fc = createTileComp("Front_PreComp_" + idx, frontItem, col, r);
                var bc = createTileComp("Back_PreComp_" + idx, backItem, col, r);

                var fLyr = mainComp.layers.add(fc);
                fLyr.threeDLayer = true;
                fLyr.property("ADBE Transform Group").property("ADBE Position").setValue([cx, cy, 0]);

                var bLyr = mainComp.layers.add(bc);
                bLyr.threeDLayer = true;
                bLyr.property("ADBE Transform Group").property("ADBE Position").setValue([cx, cy, zOffset]);
                bLyr.parent = fLyr;

                // 示例错峰翻转关键帧（X Rotation: 0 -> 180°）
                var t0 = (idx - 1) * (2 / fps);
                var rx = fLyr.property("ADBE Transform Group").property("ADBE Rotate X");
                rx.setValueAtTime(t0, 0);
                rx.setValueAtTime(t0 + 0.6, 180);
                idx++;
            }
        }
    }
} catch (err) {
    alert("脚本执行失败: " + err.toString());
} finally {
    app.endUndoGroup();
}
```

3. **私有 UI 三级退化链**（当无脚本通道或扩展面板需人工介入时严格按顺序降级）：
   - **第一级：`ok-use`** — 优先调用结构化/无障碍 UI 自动化工具操作 AE「窗口 → `Cut By Mask`」面板、点击 `OK` 并校验图层数是否等于 `28`（双面共 `56` 层）。
   - **第二级：`computer use`** — 若 `ok-use` 无法定位 ScriptUI 控件，退化为基于截图坐标的 GUI 点击/拖拽，逐次确认 `Z = -2.0` 与父子级下拉选项。
   - **第三级：`模板/人工清单`** — 当桌面 UI 不可控或用户仅需离线指引时，直接交付本技能第 3 节的人工操作检查清单与上述 ExtendScript 脚本模板，引导用户在 AE 中「文件 → 脚本 → 运行脚本文件」一键完成。

## 6. 交付自检清单

- [ ] 主合成帧率是否为 `25.00 fps`（未误用录屏 `30.00 fps`）？
- [ ] 正面与背面是否切分为相同数量的 **7 列 × 4 行 = 28 块**（共 `56` 个预合成图层）？
- [ ] 全部 `56` 层是否已开启 **3D 图层** 开关，渲染器为 **经典 3D**？
- [ ] 背面 `28` 层 Z 轴坐标是否统一设为 **`-2.0 px`**（无共面闪烁）？
- [ ] 背面切片 `k` 是否逐一正确 **父级挂钩** 到正面切片 `k`？
- [ ] 背面文字在翻转 `180°` 后是否方向正确（未镜像/倒置）？
- [ ] 翻转关键帧落点是否为标准 **`±180°`**，且已应用 `F9` 缓动曲线？
