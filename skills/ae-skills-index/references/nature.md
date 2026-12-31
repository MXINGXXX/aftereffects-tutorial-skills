# 自然与流体 · Nature & fluids

先决定要控制单体、整群还是连续表面。花瓣和鱼群可以复用一段透明动画；要看见水膜翻卷和透过液体的折射时，单张精灵或静态 GLB 不够。

## 风、花与群游 · Wind / petals / flocking

| 画面 → 教程 | 借用的做法 | 示例依赖或主要路线 |
| --- | --- | --- |
| [大片花海扎根摇摆](../../ae-flower-sea-anim/SKILL.md) | 以根部为轴，循环纹理随机起播 | JSX · Form |
| [花瓣雨飘落，翻面仍有亮边](../../ae-anime-petal-rain/SKILL.md) | 先做双面单瓣的透明循环，再从盒子发射 | E3D / GLB · Particular · 原片用 Deep Glow 2 |
| [花瓣从逆光教室的拱窗飘进来](../../ae-ark-p3-classroom/SKILL.md) | 发射盒贴窗，风向朝过道，窗影单独处理 | E3D / GLB · Particular · 原片用 Deep Glow 2 |
| [花瓣贴着水面摇曳，倒影破碎](../../ae-cartoon-water-petals/SKILL.md) | 单独翻转倒影，让涟漪只扰动水面 | E3D / GLB |
| [粉色尖尾光带拖出成串花瓣](../../ae-wallpaper-petal-light/SKILL.md) | 花瓣出生点跟随笔尖，光带独立收尾 | JSX · Particular + 3D Stroke |
| [折纸风车旋转，彩叶翻飞](../../ae-cartoon-windmill-spin/SKILL.md) | 转子和握柄分件；飘叶不跟转轴旋转 | E3D / GLB · Particular |
| [鱼群绕物转弯，收窄后留下细丝](../../ae-fish-school/SKILL.md) | 扁盒布鱼，精灵跟随速度转向 | JSX · Particular |

## 星光聚成树 · Particle trees

| 画面 → 教程 | 借用的做法 | 示例依赖或主要路线 |
| --- | --- | --- |
| [螺旋金线绕成圣诞树](../../ae-glowing-xmas-tree-particles/SKILL.md) | 点光绕锥上升，静止粒子保留轨迹 | JSX · Particular |
| [树枝逐层长出，脚下点阵起涟漪](../../ae-particle-xmas-tree/SKILL.md) | 树冠的往返轨迹与地面高度图分开 | JSX · Particular + Form |
| [实拍桌面上，挂饰旋聚成树](../../ae-desk-xmas-tree-converge/SKILL.md) | 树形采样与顶星分开，先对齐桌面机位 | E3D + Form，或预排 GLB · 原片用 Starglow |

## 气泡、水流与酒液 · Bubbles / liquid / splash

| 画面 → 教程 | 借用的做法 | 示例依赖或主要路线 |
| --- | --- | --- |
| [罗盘缓沉，气泡从前后升起](../../ae-compass-underwater-bubbles/SKILL.md) | 前后两组气泡夹住表盘，分别调大小和漂移 | E3D / GLB · Particular |
| [水盘边缘垂下一圈丝瀑](../../ae-particle-waterfall/SKILL.md) | 盘面径向流动，边缘另起一层受重力的粒子 | JSX · Particular |
| [透明水膜和飞滴螺旋绕物](../../ae-liquid-orbit-effect/SKILL.md) | 中心物和液体同机位输出，保留前后遮挡 | E3D / GLB · 水体另渲，原片用 RealFlow |
| [水柱绕剑螺旋上升](../../ae-spiral-water-flow/SKILL.md) | 剑身与水体分层，单独补折射和遮挡 | E3D / GLB · 水体另渲，原片用 RealFlow |
| [酒杯倾斜，红酒越过杯沿飞溅](../../ae-wine-glass-splash/SKILL.md) | 对齐杯体运动和液面模拟的起始帧 | E3D / GLB · 酒液另渲，原片用 RealFlow |
| [三只酒杯环转，红白黑硬边](../../ae-stylized-cup-op/SKILL.md) | 分通道提取玻璃高光与酒液色块 | E3D / GLB |
