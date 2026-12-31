# 卡牌与空间运镜 · Cards & camera

看清运动发生在哪一层：一张卡绕自身轴翻转，整组卡绕公共中心旋转，或相机穿过静止阵列。标题切成翻板见[文字与标志](type.md)，从碎块间穿出见[转场](graphics.md)。

## 卡阵、图库与转台 · Flip / deal / carousel

| 画面 → 教程 | 借用的做法 | 示例依赖或主要路线 |
| --- | --- | --- |
| [整墙照片双面翻转](../../ae-card-atlas-flip/SKILL.md) | 正背图集按行列切片，灰度排翻面顺序 | JSX · AE |
| [亮环从中心扫过，卡牌逐圈翻面](../../ae-form-card-turn/SKILL.md) | 旋转贴图与光环共用时序 | JSX · Form |
| [多张牌依次飞进规则方阵](../../ae-card-dealing-anim/SKILL.md) | 对齐起落队形，按牌号错帧 | E3D / GLB |
| [手牌顺时针开扇、螺旋追叠](../../ae-fan-card-spiral/SKILL.md) | 共享扇根，每张牌滞后转动 | JSX · AE |
| [卡片落下后绕偏心轴归堆](../../ae-stagger-card-axis/SKILL.md) | 锚点移到牌外，错帧转回 | JSX · AE |
| [光标经过时卡片鼓起、点击回弹](../../ae-cursor-card-magnify/SKILL.md) | 光标到牌心的距离驱动缩放 | JSX · AE |
| [图片环绕展示，靠近时放大](../../ae-form-orbit-gallery/SKILL.md) | 环形排布与移动灰度图联动 | JSX · Form |
| [金属卡框翻面，绕边流光](../../ae-magic-card-effect/SKILL.md) | 正背与侧壁分别贴图，光路跟随卡框 | E3D / GLB · 原片用 3D Stroke |
| [人物立绘轮换到镜头前](../../ae-portrait-carousel-cut/SKILL.md) | 十字排位，公转时始终朝向镜头 | JSX · AE |
| [雕花圆镜中的人物交错掠过](../../ae-anime-mirror-character/SKILL.md) | 多种镜框和人像独立配对 | E3D / GLB |
| [四块画屏环绕，推入其中一屏切镜](../../ae-wave-space-cut/SKILL.md) | 落地波纹定位，靠近目标屏切换 | JSX · AE |
| [成群票券沿曲线翻飞](../../ae-flying-tickets-anim/SKILL.md) | 引导运动与沿途出生分开选 | JSX · Particular |

## 胶卷与通道 · Film strip / tunnel

| 画面 → 教程 | 借用的做法 | 示例依赖或主要路线 |
| --- | --- | --- |
| [胶卷绕主体旋转，前后穿插](../../ae-film-strip-orbit/SKILL.md) | 同一圆柱分内外两层夹住主体 | JSX · AE |
| [螺旋胶片被撕开一端](../../ae-spiral-film-shatter/SKILL.md) | 斜排卷绕，互补遮罩限制破碎范围 | JSX · AE |
| [两圈镂空胶卷相互穿插，画格流动](../../ae-oneclick-film-space/SKILL.md) | 区分曲面运动与贴图滚动 | E3D / GLB |
| [成排底片吊挂轻摆](../../ae-hanging-film-effect/SKILL.md) | 每张绕自己的夹点错时转动 | E3D / GLB |
| [卡通胶卷扭动，带彩斑和硬投影](../../ae-cartoon-film-strip/SKILL.md) | 让带状图形贴路径扭转 | BAO Boa |
| [底片随路径弯曲穿行](../../ae-film-negative-motion/SKILL.md) | 点光引导底片路径变形 | Stardust |
| [多条胶片在三维空间飞舞](../../ae-flying-film-strip/SKILL.md) | 用复制阵列组织多条带子 | Stardust |
| [双眼圆环形成强透视隧道](../../ae-cartoon-lines/SKILL.md) | 纵深递减、偏心与水平镜像 | JSX · EchoSpace |
| [黑白方块螺旋通道](../../ae-rhythm-cube-spiral/SKILL.md) | 分环错拍推进，单块逐渐散开 | E3D / GLB |
| [罗马数字与金属框组成时间隧道](../../ae-time-tunnel-effect/SKILL.md) | 逐节复制并累加扭转角 | E3D / GLB |

## 纸页与书群 · Pages

| 画面 → 教程 | 借用的做法 | 主要路线 |
| --- | --- | --- |
| [书群先聚成人像剪影，再向外翻滚](../../ae-stylized-scene-v1/SKILL.md) | 先定剪影落点，再分配散开方向 | E3D / GLB |
| [翻动的纸页展开成伞，星点落下](../../ae-umbrella-page-flip/SKILL.md) | 单页共用折轴错时展开，星点另发射 | E3D / GLB · Particular |
