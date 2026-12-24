---
name: ae-mc-shatter-effect
description: 在 After Effects 中制作 Minecraft（MC）方块角色石材质化与三维物理破碎效果。涵盖方块人偶搭建、Granite 花岗岩材质预设、Even Pieces 均匀破碎参数、GLB 碎片序列导出、PD3D Orbit 轨道摄像机与聚光灯/周围光布光，以及无插件纯 AE 原生 Shatter（碎片）替代方案。触发关键词：MC风格破碎、我的世界破碎、史蒂夫变石头碎掉、方块破碎、均匀破碎、三维物理破碎、Physic3D、Minecraft shatter effect、block fracture、even pieces、GLB debris、Shatter fallback。
---

# AE MC 风格三维破碎效果（Minecraft Block Shatter）

`[需扩展: Physic3D]` ｜ 原生替代方案：`[纯 AE 原生]` **Shatter（碎片，`ADBE Shatter`）** + 3D 摄像机与双灯光系统

本 Skill 蒸馏自 B 站 **AE胡老师** 教程《【AE教程】MC风格破碎效果》（`BV1JsC2zRETx`），所有参数、色值、合成规格与界面术语均通过本地二次放大裁剪、中文 OCR 与像素采样核实。

![成品总览与五步工作流](images/01_effect_overview.jpg)

## 1. 插件依赖结论与工程规格核实

- **核心依赖**：教程主体流程使用 **Physic3D**（After Effects 三维物理模拟扩展）完成方块搭建、材质预设、刚体均匀破碎（Fracture）与 `.glb` 三维碎片导出；扩展之外的摄像机与灯光全部使用 AE 原生 3D 功能（支持 **Advanced 3D / 草图 3D** 实时预览）。
- **无扩展替代**：若环境未安装 Physic3D，请直接跳转到第 5 节使用纯 AE 原生 `ADBE Shatter`（碎片）方案近似复刻。
- **核实工程规格纠偏**：
  - 录屏视频：`1920 × 1080`，`30.00 fps`，总时长 `06:19`。
  - 教程初始参考图与导出合成（`Physic3D · Rec 1`）：`1000 × 500 px`（像素比 `1.00`，`8 bpc`），`25.00 fps`，时长 `0:00:05:00`（5 秒）。
  - 教程中段演示工程（`合成1`）：`1920 × 1080 px`，`25.00 fps`。
  - **实战建议**：正式项目统一新建 `1920 × 1080`（横屏）或 `1080 × 1920`（竖屏）、`25 fps` 或 `30 fps`、`5–10 s` 合成，避免参考图尺寸覆盖主合成画幅。
- **像素采样色板**：
  - 暗场背景：`#08090D`
  - 暗面石块：`#2F3135`
  - 受光碎块：`#71767A`
  - 材质面板基色：`#837D78`
  - 花岗岩高光：`#A69C94`
  - 最终布光中心中位色：`#3C3C3C`

## 2. 完整工作流（Physic3D 扩展路径）

### 阶段 1：启动 Physic3D 并搭建 MC 方块角色（01:00–02:40）

![Physic3D 启动与方块角色搭建](images/02_physic3d_block_rig.jpg)

1. 打开 AE 后启动 **Physic3D** 扩展面板，选择「从当前合成创建」或自定义画面尺寸（如 `1920 × 1080`，`25 fps`）。
2. 新建并复制（`Ctrl+D`）共 **6 个 Dynamic 刚体 Cube**，拼装出 Minecraft 史蒂夫比例的方块角色：
   - `Cube 1`：头部（适当放大比例，增强辨识度）
   - `Cube 2`：躯干（与头部底面对齐，允许轻微穿插）
   - `Cube 3` / `Cube 3 COPY`：左右双腿
   - `Cube 3 COPY COPY` / `Cube 3 COPY COPY COPY`：左右双臂
3. 此阶段无需调整单个方块颜色，后续统一批量赋予材质预设。

### 阶段 2：批量赋予花岗岩（Granite）材质预设（02:42–03:03）

![花岗岩材质预设与色板](images/03_material_granite.jpg)

1. 在对象列表中按住 `Shift` 全选全部 **6 个方块**（面板显示「已选 6 个物体」）。
2. 打开右侧 `Mesh Options → 材质 → 预设`，在 **Stone & Tiles** 分类下选择 **Granite**（花岗岩）；若想贴合“史蒂夫变铁块”质感，也可替换为同库中的 **Rusty Iron**（生锈铁）或 **Diamond Plate**。
3. 核实基础材质与物理默认值：
   - 自定义基色：`#837D78`
   - 不透明度：`100%`
   - 物理模式：`custom`
   - 摩擦 / 弹性：`0.5` / `0.3`
   - 纹理旋转偏移：`0°`

### 阶段 3：Fracture 破碎参数 — 切换为均匀破碎（03:06–04:05）

![Fracture 均匀破碎参数对比](images/04_fracture_settings.jpg)

选中每个角色方块并依次添加 **Fracture（破碎）** 修改器，按以下参数修改（**核心视觉关键点**）：

| 参数项 | 默认值（放射破碎） | 教程核实终值（均匀破碎） | 说明 |
| --- | --- | --- | --- |
| **图案（Pattern）** | `Round an impact` | **`Even Pieces`** | 改为均匀破碎，还原 MC 方块像素化碎裂感 |
| **碎块数（Pieces）** | `24` | 适当降低（如按部件体量调低） | 控制碎片数量可大幅缩短导出与预览耗时 |
| **触发条件（Break）** | `When hit hard enough` | `When hit hard enough` | 撞击受力达到阈值时触发碎裂 |
| **破碎自旋（Spin）** | `180` | `180` | 碎块飞散时的随机角速度 |
| **随机种子（Seed）** | — | `12`（可按需微调） | 控制切块分布形态 |
| **物理类型（Physics）** | `Dynamic (falls)` | `Dynamic (falls)` | 受重力下落并与其他刚体/地面碰撞 |
| **爆发 / 摩擦** | `0.5` | `0.5` | 保持默认值即可 |
| **AE 缩放%** | `100%` | `100%` | 与 AE 世界单位保持 1:1 映射 |

> 对头部、躯干、双腿、双臂分别执行 Fracture，并统一改为 `Even Pieces`。

### 阶段 4：物理模拟计算与 GLB 碎片导出（04:06–04:24）

![物理模拟与 GLB 碎片导出](images/05_export_glb_workflow.jpg)

1. 播放预览物理模拟，在碎裂状态最舒展的帧暂停检查（教程演示停在约 `98f paused`）。
2. 点击导出（Export），等待 `Physic3D - Export` 进度条完成（本例共导出 **31 个图层**：`Layer 1` 至 `Layer 31`）。
3. 导出后会在 AE 项目面板中生成一系列带材质贴图的 3D 模型文件（命名类似 `P3D_tex_..._granite_...glb`），并自动创建包含所有碎片变换关键帧的合成 **`Physic3D · Rec 1`**。
4. 在 AE 合成预览栏中开启 **「草图 3D（Draft 3D）」**，避免 30+ 个 `.glb` 图层拖动视角时卡顿。

### 阶段 5：AE 高级 3D 摄像机与双灯光布光（04:24–06:15）

![AE 3D 轨道摄像机与双灯光布光](images/06_ae_3d_lighting.jpg)

1. **轨道摄像机**：使用自动生成的 **`PD3D Orbit`** 空对象调整观看视角（教程参考位置 `1529.7, 482, -931.6`，可配合活动摄像机实时环绕构图）。
2. **碎片材质开关**：确认 `.glb` 碎片图层开启 **「接受阴影」** 与 **「接受灯光」**。
3. **主光 — 聚光 1（Spot Light）**：
   - 新建聚光灯，摆放于角色斜上方（教程参考位置 `346.9, -981.8, -20x`）。
   - 调整「灯光选项」中的 **强度、颜色、锥形角度、锥形羽化、阴影深度与阴影扩散**，打出高对比体积光与地面投影。
   - *注意*：AE 中阴影仅从启用「投影」的图层投射到启用「接受阴影」的图层。
4. **补光 — 周围光 1（Ambient Light）**：
   - 新建周围光，适度提亮背光死黑暗部，保持石材质纹理细节可见，最终画面中心区中位亮度约 `#3C3C3C`。
5. 最终渲染前关闭「草图 3D」，切回完整品质输出。

## 3. 无第三方插件：纯 AE 原生替代方案

![无插件纯 AE 原生替代方案架构](images/07_native_fallback_pipeline.jpg)

当运行环境未安装 Physic3D 扩展时，使用 AE 内置效果复刻同等视觉语言：

1. **准备方块贴图层**：新建预合成（如 `600 × 600`），用纯色 `#837D78` 叠加 `ADBE Noise`（杂色）+ `ADBE Mosaic`（马赛克，水平/垂直块 `16–24`）做出像素石材质，或直接导入 MC 方块贴图。
2. **添加 `ADBE Shatter`（碎片）**：
   - `View`（视图）：`Rendered`（已渲染）
   - `Shape → Pattern`（形状 → 图案）：选 `Bricks`（砖块）并调整长宽比接近正方形，或使用 `Custom Shatter Map` 接入像素网格黑白图
   - `Repetitions`（重复次数）：`8–14`（按角色大小调整方块颗粒度）
   - `Extrusion Depth`（挤出深度）：`0.15–0.30`（赋予方块立体厚度）
3. **驱动物理碎裂与掉落**：
   - `Force 1 → Radius`（力 1 半径）：从 `0.00` 关键帧动画增大至 `1.00–1.50` 触发破碎
   - `Force 1 → Strength`（力度）：`0.6–1.5`（不宜过大以免飞出画面）
   - `Physics → Gravity`（重力）：`2.5–4.0`
   - `Physics → Rotation Speed`（旋转速度）：适中（`0.5–1.2`）
4. **摄像机与双灯光绑定**：
   - 新建 `3D 摄像机`，将 `ADBE Shatter` 的 `Camera System` 切换为 `Comp Camera`（合成摄像机）。
   - 添加原生 **聚光灯**（开启 `Cast Shadows`）+ **周围光**，并把 `Lighting` 切换为 `Comp Lights`（合成灯光）。

## 4. 供应商中立 AE MCP 执行规范（优先 `matchName`）

任何支持 After Effects ExtendScript 执行的通用 MCP 网关（不绑定特定厂商工具名），在构建本效果时**必须优先使用 `matchName`**，避免中英文版 AE 属性名称差异导致脚本报错：

```javascript
// 1. 创建标准合成（可按需改为 1920x1080 / 25fps 或 1080x1920 / 30fps）
var comp = app.project.items.addComp("MC_Shatter_Main", 1920, 1080, 1.0, 5.0, 25);

// 2. 创建主光（聚光灯）与补光（周围光）
var spot = comp.layers.addLight("Spot Key Light", [comp.width / 2, comp.height / 2]);
spot.lightType = LightType.SPOT;
spot.property("ADBE Transform Group").property("ADBE Position").setValue([347, -982, -205]);
var spotOpt = spot.property("ADBE Light Options Group");
spotOpt.property("ADBE Light Intensity").setValue(150);
spotOpt.property("ADBE Light Cast Shadows").setValue(1);
spotOpt.property("ADBE Light Shadow Darkness").setValue(75);
spotOpt.property("ADBE Light Shadow Diffusion").setValue(20);

var ambient = comp.layers.addLight("Ambient Fill", [comp.width / 2, comp.height / 2]);
ambient.lightType = LightType.AMBIENT;
ambient.property("ADBE Light Options Group").property("ADBE Light Intensity").setValue(25);

// 3. 原生替代方案：创建石材质层并添加 ADBE Shatter（碎片）
var blockLayer = comp.layers.addSolid([0x83 / 255, 0x7d / 255, 0x78 / 255], "MC_Stone_Block", 600, 600, 1.0);
var fx = blockLayer.property("ADBE Effect Parade");
fx.addProperty("ADBE Noise");
var mosaic = fx.addProperty("ADBE Mosaic");
mosaic.property("ADBE Mosaic-0001").setValue(16); // Horizontal Blocks
mosaic.property("ADBE Mosaic-0002").setValue(16); // Vertical Blocks

var shatter = fx.addProperty("ADBE Shatter");
// 说明：不同 AE 版本 Shatter 子属性索引可能微调，建议按 matchName 枚举校验后再写入关键帧。
```

### 常用 `matchName` 速查表

| 界面功能 | 推荐 `matchName` |
| --- | --- |
| 效果组 | `ADBE Effect Parade` |
| 碎片（原生替代） | `ADBE Shatter` |
| 杂色 | `ADBE Noise` |
| 马赛克（像素化贴图） | `ADBE Mosaic` |
| 变换组 / 位置 | `ADBE Transform Group` / `ADBE Position` |
| 灯光选项组 | `ADBE Light Options Group` |
| 灯光强度 / 投影 | `ADBE Light Intensity` / `ADBE Light Cast Shadows` |
| 阴影深度 / 阴影扩散 | `ADBE Light Shadow Darkness` / `ADBE Light Shadow Diffusion` |

## 5. 私有 UI 自动化三级退化链

由于 **Physic3D** 为第三方交互式扩展面板（部分预设浏览、模拟回放与 `.glb` 导出操作不暴露完整 ExtendScript API），自动化执行按以下三级依次退化：

1. **Level 1 — `ok-use`（轻量原生 UI 自动化）**：优先用于稳定定位并点击 Physic3D 面板内的「从当前合成创建」「材质预设 → Granite」「Fracture → Even Pieces」「Export」等固定控件。
2. **Level 2 — `computer use`（视觉屏幕操作）**：当扩展面板为 Web/CEF 内嵌渲染导致控件树不可见时，降级为截图识别坐标后执行点击与拖拽。
3. **Level 3 — `模板/人工清单`（零风险兜底）**：当无桌面自动化权限或扩展未安装时，直接使用第 4 节脚本搭好纯 AE 原生 `ADBE Shatter` 工程框架，并向用户交付如下人工操作清单：
   - [ ] 新建 `1920×1080`（或目标竖屏）`25fps / 5s` 合成
   - [ ] （Physic3D 路径）搭建 6 个方块 → 全选套用 `Granite` 预设（`#837D78`）
   - [ ] （Physic3D 路径）逐个添加 `Fracture` → 图案改为 **`Even Pieces`** → 适当降低碎块数
   - [ ] （Physic3D 路径）模拟到合适帧暂停 → 点击 Export 导出 `.glb` 至 AE
   - [ ] 开启「草图 3D」预览，微调 `PD3D Orbit` 视角
   - [ ] 添加「聚光 1」（开启投影）+「周围光 1」（补亮暗部）并切回完整品质渲染

## 6. 常见问题与避坑指南

- **预览卡顿或内存飙升**：导出 `.glb` 碎片层数超过 20–30 层时，务必开启合成面板下方的 **草图 3D（Draft 3D）**，并尽量在 Fracture 中将碎块数控制在合理范围。
- **碎片没有投影**：检查两处——① 聚光灯是否开启 `Cast Shadows`（投射阴影）；② `.glb` 碎片图层材质选项是否开启 `接受阴影` 与 `投影`。
- **破碎不像 MC 方块、显得太尖锐**：确认 Fracture 的图案（Pattern）已从默认的 `Round an impact` 改为 **`Even Pieces`**（均匀破碎）。
- **材质发黑没层次**：`Granite` 在无补光暗场下极易死黑，必须叠加一盏低强度 `Ambient Light（周围光）` 或提高聚光灯位置与锥形羽化。
