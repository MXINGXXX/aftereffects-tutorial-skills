<div align="center">

# After Effects Tutorial Skills

**面向 AI 智能体与动效创作者的 After Effects 逐帧核验实战 Skills 合集**

[简体中文](README.md) · [English](README.en.md)

[![License: CC BY-NC-SA 4.0](https://img.shields.io/badge/License-CC%20BY--NC--SA%204.0-blue.svg)](LICENSE)
[![Skills Count](https://img.shields.io/badge/Skills-7%20(%E6%8C%81%E7%BB%AD%E6%9B%B4%E6%96%B0)-success.svg)](#已收录-skills-总览)
[![Reference Images](https://img.shields.io/badge/Annotated%20Images-48-orange.svg)](#已收录-skills-总览)
[![Source](https://img.shields.io/badge/Source-Bilibili%20AE%E8%83%A1%E8%80%81%E5%B8%88-fb7299.svg)](https://space.bilibili.com/360442264)

</div>

本仓库将 B 站优秀 AE 教程视频逐帧拆解、像素级核对真实 UI 参数，并整理成结构化的 **`SKILL.md` + 高清标注参考图**。无论是人类学习者还是 AI Agent（Claude Code / Codex / ADE / Gemini / Cursor 等），读取任意一份 Skill 即可明白**效果原理、精确参数、图层结构、易错纠偏、无插件替代方案与自动化边界**。

> **持续更新中**：当前首批收录 **7 个核心特效 Skill（共 48 张标注参考图）**，后续会继续补充更多 AE 实战教程（调色、运镜、转场、文字动效、3D 合成、PV 包装等）。

---

## 目录

- [涵盖领域](#涵盖领域)
- [已收录 Skills 总览](#已收录-skills-总览)
- [使用方式](#使用方式)
- [来源致谢与提炼模型说明](#来源致谢与提炼模型说明)
- [常见问题与自动化边界](#常见问题与自动化边界)
- [后续更新路线图](#后续更新路线图)
- [许可协议与版权声明](#许可协议与版权声明)

---

## 涵盖领域

本合集目前覆盖以下 After Effects 特效与动效方向（后续持续扩充）：

| 方向 | 已覆盖内容 | 对应 Skill |
| :--- | :--- | :--- |
| **3D 材质与裂隙合成** | Element 3D 预碎模型、全反射贴图、双层 `Matte Shadow` 抠缝、放射扫光 | `ae-glass-crack-glow` |
| **程序化 2D / 赛璐璐特效** | 纯原生分形杂色 + 阈值硬切、置换图复用、错帧层次与发光外缘 | `ae-anime-fire` |
| **PV 漫剪转场与数据腐蚀** | 扫描遮罩联动、马赛克像素腐蚀、查找边缘线框、0/1 矩阵与图层发射器粒子 | `ae-pv-tech-transition` |
| **3D 文字绑定与动态排版** | Plexus `Beams` 跨组连线、3D 空对象父子级控制、像素方块文字方向性汇聚 | `ae-text-string-connect`、`ae-mc-text-converge` |
| **时间定格与空间残影** | Particular `纹理多边形` + `当前时间-冻结` 零速定格分身拖尾、OBJ 序列导入 | `ae-time-freeze-trail` |
| **抽象概念图形与片头雕塑** | E3D 极细圆环 + 复制器阵列 + 动画引擎 `形状顺序` 线性插值 + 双层错位 | `ae-concept-line-motion` |

---

## 已收录 Skills 总览

> 所有技能均经过**原始分辨率截帧放大核验**，明确标注了原视频里的口播口误、录屏误操作与隐藏默认陷阱。

| # | Skill（点击进入） | 效果简介 | 核心插件 / 工具 | 原视频（B站） | 时长 | 配图 |
| :-: | :--- | :--- | :--- | :--- | :-: | :-: |
| 1 | [`ae-glass-crack-glow`](skills/ae-glass-crack-glow/SKILL.md) | 玻璃破碎与裂缝紫粉自发光、放射光芒 | Element 3D · Deep Glow · Trapcode Shine · Curves | [【AE教程】玻璃破碎 裂缝光效](https://www.bilibili.com/video/BV1yk4y1U7no/) | `05:03` | 6 张 |
| 2 | [`ae-anime-fire`](skills/ae-anime-fire/SKILL.md) | 纯程序化赛璐璐动漫发光火焰（含双层原生 Glow 替代） | AE 原生 + Deep Glow（可选） | [【ae教程】动漫火焰制作](https://www.bilibili.com/video/BV1b2K5e8EFm/) | `06:39` | 8 张 |
| 3 | [`ae-pv-tech-transition`](skills/ae-pv-tech-transition/SKILL.md) | 漫剪 PV 像素腐蚀消散转场（含[`全量参数表`](skills/ae-pv-tech-transition/references/parameter-sheet.md)） | Trapcode Form · Particular · Deep Glow · 原生 | [【AE教程】漫剪PV科技感转场](https://www.bilibili.com/video/BV1LhN7e5E4z/) | `19:38` | 10 张 |
| 4 | [`ae-text-string-connect`](skills/ae-text-string-connect/SKILL.md) | 木偶吊线 / 文字 3D 牵线联动（附原生 `createPath` 替代） | Rowbyte Plexus (3.x) | [【ae教程】文字牵线制作](https://www.bilibili.com/video/BV1oMZSBVEKE/) | `03:39` | 6 张 |
| 5 | [`ae-time-freeze-trail`](skills/ae-time-freeze-trail/SKILL.md) | 《明日方舟》PV 风时间静止/定格残影拖尾 | Trapcode Particular · Element 3D（可替换 2D） | [【ae教程】ae时间静止拖尾效果](https://www.bilibili.com/video/BV1sijczvEKC/) | `04:45` | 6 张 |
| 6 | [`ae-concept-line-motion`](skills/ae-concept-line-motion/SKILL.md) | 抽象概念 3D 线条流体雕塑（零外部素材） | Element 3D (2.2.3) | [【AE教程】AE制作概念线条运动](https://www.bilibili.com/video/BV1auyPzZEQJ/) | `03:22` | 6 张 |
| 7 | [`ae-mc-text-converge`](skills/ae-mc-text-converge/SKILL.md) | Minecraft 风格像素方块文字斜向羽化汇聚 | Trapcode Form · Deep Glow 2（含原生替代） | [【AE教程】AE制作MC文字汇聚](https://www.bilibili.com/video/BV1BhCxzFEPz/) | `04:18` | 6 张 |

### 每份 Skill 的统一内容结构

1. **来源与规格**（原视频 BV 链接、录屏 AE 版本、合成尺寸与帧率）
2. **依赖插件与无插件替代方案**
3. **核心原理**（先讲清数据流与为什么这样做，而非死记按钮）
4. **合成树与图层堆叠总表**（含混合模式、轨道遮罩、时间错帧）
5. **保姆级分步操作**（中英双语菜单路径、实测终值、明确标注 `[必做]` / `[可调]` / `[纠偏]`）
6. **自动化 Agent 实现边界**（区分纯脚本部分与需 GUI 操作的插件私有面板）
7. **易错点与排错表**（症状 → 原因 → 解法）
8. **进阶玩法与验收检查清单**

---

## 仓库目录结构

```text
aftereffects-tutorial-skills/
├── README.md                                  # 中文主页（当前文件）
├── README.en.md                               # English README
├── LICENSE                                    # CC BY-NC-SA 4.0 + 原作者署名声明
├── CHANGELOG.md                               # 版本与更新记录
├── CONTRIBUTING.md                            # 后续新增 Skill 规范
└── skills/
    ├── ae-anime-fire/                         # SKILL.md + 8 images
    ├── ae-concept-line-motion/                # SKILL.md + 6 images
    ├── ae-glass-crack-glow/                   # SKILL.md + 6 images
    ├── ae-mc-text-converge/                   # SKILL.md + 6 images
    ├── ae-pv-tech-transition/                 # SKILL.md + 10 images + references/parameter-sheet.md
    ├── ae-text-string-connect/                # SKILL.md + 6 images
    └── ae-time-freeze-trail/                  # SKILL.md + 6 images
```

---

## 使用方式

### 1. 给 AI 智能体使用（ADE / Claude Code / Codex / Cursor 等）

克隆本仓库后，把 `skills/` 下需要的技能文件夹整个复制到你的 Agent 技能目录即可（务必保留里面的 `images/` 与 `references/`）：

```bash
git clone https://github.com/MXINGXXX/aftereffects-tutorial-skills.git
```

例如：
- 复制某个目录如 `skills/ae-anime-fire/` 到智能体的 `skills/` 目录；
- 或者直接把对应 `skills/<name>/SKILL.md` 路径与内容交给 Agent 阅读。

### 2. 给人类学习者直接浏览

直接在 GitHub 网页点开表格中的 `SKILL.md` 即可图文对照学习，每一步均附带放大核实过的参数面板截图和纠偏提示。

---

## 来源致谢与提炼模型说明

### 教程内容来源

本仓库首批 7 份 Skills 全部提炼、核验自 B 站 UP 主 **[AE胡老师](https://space.bilibili.com/360442264)**（`https://space.bilibili.com/360442264`）公开发布的 After Effects 免费教学视频。  
强烈推荐前往原视频一键三连支持原作者！仓库内仅整理结构化操作步骤、原理总结与教学标注截图，不包含原视频文件、商业插件安装包或付费素材。

### 提炼所用模型与核验流程

- **主控与逐帧核验模型**：**Gemini Helium**（`gemini-helium`，ADE Agent 环境）
- **音频逐字转写与时间轴分析**：`describe_audio` / `describe_video` 多模态分析
- **图像处理与参数核对**：`FFmpeg` 无损分离音轨与按秒抽帧 → `Python (OpenCV / Pillow)` 拼 4×4 带时间戳联系表 → 定位关键帧后截取原始分辨率画面并裁剪放大 → 模型亲自目检逐字核对数值、色值 Hex、混合模式、轨道遮罩与下拉菜单原名 → 绘制中文标注图并二次验收。
- **典型核验纠偏举例**：
  - `ae-pv-tech-transition`：纠偏口播两次误说的“叠加”（实为 **`相加 / Add`**）、`0 1` 合成录屏误敲 `2`、`Form` 映射实为 `RGBA 到 RGBA`、`线性擦除` 定稿角度 `0°`。
  - `ae-text-string-connect`：查明口播「把透明度还原」的真实操作是**取消勾选 `从顶点获取透明度`**（释放 `光束透明度 = 100.0%`）。
  - `ae-glass-crack-glow`：纠偏模型实为 `broken_glass_03`、混合模式实为 **`相加 / Add`**。
  - `ae-concept-line-motion`：纠偏动画引擎中文 UI 原文为 **`形状顺序`**（非“粒子顺序”），并提醒复制带世界空对象的 E3D 层前先点 **`Unlink`**。

---

## 常见问题与自动化边界

1. **为什么部分步骤无法 100% 仅靠 ExtendScript 自动完成？**  
   `Element 3D` 的 `Scene Setup`（载入模型、设圆环半径、勾 `Matte Shadow`）和 `Plexus` 的 `Object Panel` / `<All Layers>` 前缀弹窗属于插件私有界面与二进制数据，普通 AE 脚本接口无法直接写入。
2. **如果没有 `ok-use` 工具怎么办？**  
   仓库内涉及私有面板操作的 Skill 已全部补齐**三级替代方案**：
   1. 优先：**`ok-use`** MCP 控件操作；
   2. 通用替代：**`computer use`** 桌面操控工具（截图/窗口快照定位控件 → 点击输入 → 重新截图核验，勿硬编码固定分辨率像素坐标）；
   3. 兜底方案：预先准备 `.e3d` / `.aep` 模板工程，由脚本替换素材并驱动外部参数，或由人工完成这几步私有弹窗操作。
3. **没有第三方插件（如 Deep Glow、Trapcode、Plexus）能用吗？**  
   `ae-anime-fire`（除辉光外）、`ae-mc-text-converge`（辉光部分）、`ae-text-string-connect` 均给出了原生近似替代思路（如双层原生 `发光 Glow`、`toComp` + `createPath` 表达式）。依赖 E3D / Trapcode 粒子核心能力的 Skill 已在开头明确标出。
4. **中文版与英文版 AE 兼容吗？**  
   原视频录屏为中文版 AE（CC 2017 或 AE 2024+），所有文档尽量提供了**中英文双语参数对照**；新版 AE（2023+）注意轨道遮罩（Track Matte）已支持直接指定任意图层，不再强制紧邻上方。

---

## 后续更新路线图

- [x] 首批 7 个特效 Skills（玻璃裂缝光、动漫火焰、PV 科技转场、文字牵线、时间静止拖尾、概念线条、MC 文字汇聚）
- [ ] 持续扩充更多 AE 教程方向：
  - [ ] 空间撕裂 / 次元斩 / 能量汇聚类 VFX
  - [ ] 文字排版 / 粒子沙化 / 动态海报类动效
  - [ ] PV / MAD 运镜、节奏转场与调色合成
  - [ ] 常用无插件原生替代方案与 `.jsx` 辅助模板片段
- [ ] 补充纯英文版 `SKILL.en.md`（按需）

欢迎通过 Issue 推荐你想看的教程或反馈参数勘误。

---

## 许可协议与版权声明

- 本仓库的原创结构化文档与笔记采用 **[CC BY-NC-SA 4.0](LICENSE)**（署名-非商业性使用-相同方式共享 4.0 国际）协议开源。
- 原教程视频、讲解思路与示例工程的著作权归原作者 **[AE胡老师](https://space.bilibili.com/360442264)** 及相应权利人所有；本仓库中的界面截图裁剪仅用于教学标注与参数核对。如原作者认为存在不妥之处，请随时通过 Issue 联系，我们将第一时间处理或移除。
