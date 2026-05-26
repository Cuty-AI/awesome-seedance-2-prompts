<div align="center">

<img src="https://supabase.cuty.ai/storage/v1/object/public/pub-resource/image/awesome/seedance_2_banner.webp" alt="Awesome Seedance 2.0 Prompts" width="100%" />

# 🎬 Awesome Seedance 2.0 Prompts

*一本持续更新的实战提示词手册，专为字节跳动新一代视频模型打造 —— 精挑细选、分门别类、定期更新。*

[![Awesome](https://awesome.re/badge.svg)](https://github.com/sindresorhus/awesome)
[![License: CC BY 4.0](https://img.shields.io/badge/License-CC%20BY%204.0-lightgrey.svg)](https://creativecommons.org/licenses/by/4.0/)
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)](docs/CONTRIBUTING.md)
[![Updated Regularly](https://img.shields.io/badge/Updated-Regularly-blue.svg)](#)

</div>

> ⚖️ **声明：** 所有提示词均来自作者的公开发布，仅用于研究和教育目的。每一条都标注了原作者署名。

---

<div align="center">

[![English](https://img.shields.io/badge/English-Click%20to%20View-lightgrey)](README.md)
[![简体中文](https://img.shields.io/badge/%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87-Current-brightgreen)](README.zh-CN.md)
[![日本語](https://img.shields.io/badge/%E6%97%A5%E6%9C%AC%E8%AA%9E-Click%20to%20View-lightgrey)](README.ja.md)
[![한국어](https://img.shields.io/badge/%ED%95%9C%EA%B5%AD%EC%96%B4-Click%20to%20View-lightgrey)](README.ko.md)
[![Español](https://img.shields.io/badge/Espa%C3%B1ol-Click%20to%20View-lightgrey)](README.es.md)
[![Français](https://img.shields.io/badge/Fran%C3%A7ais-Click%20to%20View-lightgrey)](README.fr.md)
[![Deutsch](https://img.shields.io/badge/Deutsch-Click%20to%20View-lightgrey)](README.de.md)
[![Português](https://img.shields.io/badge/Portugu%C3%AAs-Click%20to%20View-lightgrey)](README.pt.md)
[![العربية](https://img.shields.io/badge/%D8%A7%D9%84%D8%B9%D8%B1%D8%A8%D9%8A%D8%A9-Click%20to%20View-lightgrey)](README.ar.md)
[![Русский](https://img.shields.io/badge/%D0%A0%D1%83%D1%81%D1%81%D0%BA%D0%B8%D0%B9-Click%20to%20View-lightgrey)](README.ru.md)

</div>

---

## 🎬 认识 Seedance 2.0

**Seedance 2.0** 是字节跳动新一代视频生成模型，由字节跳动 Seed 团队于 **2026 年 2 月 12 日**正式发布。它构建在**统一多模态音视频联合生成架构**之上，原生支持文本、图像、音频和视频输入，一次推理即可输出音画同步、连贯一致的成片。

它最擅长的能力：

| 能力 | 价值所在 |
|---|---|
| 🧬 **统一多模态输入** | 单次生成可同时引用 **多达 9 张图片、3 段视频和 3 段音频**，再叠加自然语言 —— 任意素材都可作为构图、动作、镜头语言和音效的参考。 |
| 🏋️ **物理感知的运动建模** | 运动、舞蹈、物体碰撞等复杂交互均以真实世界的物理合理性呈现 —— 消除了绝大多数抖动、漂移和结构崩坏。 |
| 🎞️ **15 秒多镜头输出** | 生成连续的多镜头序列，同时在切换镜头时保持人物身份、视觉风格与叙事节奏的连贯。 |
| 🔊 **原生双声道音频** | 对白、音效、环境音和背景音乐与画面*一同*生成 —— 立体声同步，无需后期拼接。 |
| 🧑‍🤝‍🧑 **角色与风格一致性** | 提供参考图后，人脸、服装与视觉风格可在所有镜头间稳定锁定。 |
| ✂️ **编辑与续写** | 可对片段、角色、动作和剧情进行精准编辑 —— 还可基于提示词进行视频续写，让镜头"继续拍下去"。 |
| 🎥 **提示词驱动的运镜** | 模型会根据描述自动规划镜头语言（推拉、横摇、航拍、手持等）与景别。 |
| 🗣️ **多语言口型同步** | 在提示词中用双引号包裹台词，即可在主流语言下获得匹配的口型动画。 |

**模型家族。** Seedance 2.0 提供两个档位：用于成片级最终渲染的 **Seedance 2.0 Pro**（最高保真度、复杂运动、严格遵循提示词），以及面向快速迭代和预览的 **Seedance 2.0 Lite**（更快、更低成本）。

---

## 📚 所有提示词

### 1. 移动的墙：沙漠超级城市的末日

**描述：** 一面巨大的黑色墙壁无声地向日落超级城市推进，引发恐慌，随后神秘地停止并在电子设备故障时溶解成雾气。

<a href="https://x.com/AllaAisling/status/2058319311635353837"><img src="https://supabase.cuty.ai/storage/v1/object/public/pub-resource/image/awesome/3580dc9f3b56-cover.webp" alt="移动的墙：沙漠超级城市的末日" width="640" /></a>

<a href="https://supabase.cuty.ai/storage/v1/object/public/pub-resource/video/awesome/3580dc9f3b56.mp4"><img src="https://img.shields.io/badge/%E2%96%B6%20%E8%A7%82%E7%9C%8B%E8%A7%86%E9%A2%91-FF0000?style=for-the-badge&logoColor=white" alt="观看视频" /></a>

**提示词：**

```text
巨大的沙漠超级城市在日落时分。
橙色的尘暴在无尽的高速公路上移动。
人们照常过着日常生活。
远处的地平线上：一面巨大的黑色墙壁无尽地延伸在风景中。起初它看起来像是天气。
然后人们意识到：这面墙在移动。缓慢地。直接朝城市走来。
一名在拥挤街道上驾驶的男子注意到恐慌逐渐蔓延。
紧急广播开始。军用车辆在交叉路口飞驰。
这面墙每分钟变得更大：比摩天大楼还高，表面光滑，完全无声，吞噬着后面的阳光。
随着它的接近：阴影不自然地拉长，温度下降，电子设备故障，鸟类在空中逃离。
这名男子放弃了他的车辆，穿过混乱的撤离人群。
在天际线的背后：巨大的移动墙壁现在主宰着地平线。尘暴向上旋转进入它。
在高潮时：巨大的黑色墙壁到达城市的外区。整个天际线在它身后消失在黑暗中。
男子转过身来，看到墙壁高高耸立在市中心上方。
然后突然：墙壁停止了移动。寂静。
几秒钟后，结构缓慢溶解成雾气并消失。
超电影感的科幻神秘惊悚片，巨大的视觉效果，环境紧张，真实的恐慌，沙漠赛博朋克氛围，电影般的灯光，扎根于现实主义。
```

**来源：** [@AllaAisling](https://x.com/AllaAisling) · [查看原帖](https://x.com/AllaAisling/status/2058319311635353837)

---

### 2. 电影感咖啡师：奔跑的马拿铁艺术

**描述：** 一位咖啡师在阳光明媚的咖啡馆中拉出无底浓缩咖啡，打发丝滑的微泡沫，并倒出复杂的奔跑马拿铁艺术，最后以电影感的景深对焦揭示结束。

<a href="https://x.com/EricoolWong/status/2058318221414109445"><img src="https://supabase.cuty.ai/storage/v1/object/public/pub-resource/image/awesome/479578e2ec87-cover.webp" alt="电影感咖啡师：奔跑的马拿铁艺术" width="640" /></a>

<a href="https://supabase.cuty.ai/storage/v1/object/public/pub-resource/video/awesome/479578e2ec87.mp4"><img src="https://img.shields.io/badge/%E2%96%B6%20%E8%A7%82%E7%9C%8B%E8%A7%86%E9%A2%91-FF0000?style=for-the-badge&logoColor=white" alt="观看视频" /></a>

**提示词：**

```text
1中景 / 眼平视慢推镜头一位年轻男性咖啡师站在现代工业风格咖啡馆的柜台后。晨光透过大型玻璃窗洒入，形成柔和的体积光束。他穿着黑色高领毛衣和灰色围裙，营造出一种高档而宁静的氛围。低保真电子节拍开始；微妙的咖啡馆氛围2秒
2极端微距 / 低角度静态底无底咖啡滤杯的萃取开始。浓郁的浓缩咖啡如熔岩般流下，层叠着厚厚的金色奶泡。放大的浓缩咖啡萃取声1秒
3特写 / 侧视轻微跟踪蒸汽喷嘴在不锈钢壶内打发牛奶。白色蒸汽环绕着壶体，牛奶旋转成丝滑的微泡沫质地。清脆的高压蒸汽“嘶嘶”声1秒
4特写 / 俯视角度推镜头咖啡师开始倒出拿铁艺术。顺滑的白色牛奶精确地流向浓缩咖啡表面，逐渐形成奔跑的马的图案。咖啡反射出温暖的琥珀色高光，液体超细致；轻微增强；细腻的倒入声3秒
5特写 / 眼平视景深对焦完成的拿铁轻轻放在木质柜台上。镜头首先对焦在完美的马形拿铁艺术上，然后慢慢转移焦点到背景中咖啡师满意的微笑上。柔和的陶瓷杯“碰撞”声；音乐轻轻淡出3秒

节奏

将工作流程简化为基本视觉序列：萃取 → 打奶泡 → 拿铁艺术 → 最终揭示

更快的节奏优化用于：

TikTok

Instagram Reels

小红书

AI生成的短视频

视觉焦点

关键视觉亮点：

金色浓缩咖啡奶泡

丝滑的牛奶质地

奔跑的马拿铁艺术揭示

情感景深对焦结尾

AI视频生成关键词

电影感咖啡馆

微距拿铁艺术

浓缩咖啡萃取

浅景深

温暖阳光

体积光照

奶油牛奶质地

ASMR咖啡声

电影感景深对焦

超真实

舒适的工业咖啡馆

85mm镜头

柔和的琥珀色调

高细节液体模拟
```

**来源：** [@EricoolWong](https://x.com/EricoolWong) · [查看原帖](https://x.com/EricoolWong/status/2058318221414109445)

---

### 3. 虚空中的液态汞舞蹈

**描述：** 一位孤独的舞者在黑暗虚空中的反射汞海洋上表演超现实的编排，涟漪、漂浮的水滴、镜面双胞胎和崩溃的重力扭曲现实。

<a href="https://x.com/LudovicCreator/status/2058265477982384185"><img src="https://supabase.cuty.ai/storage/v1/object/public/pub-resource/image/awesome/c6bce1ee1685-cover.webp" alt="虚空中的液态汞舞蹈" width="640" /></a>

<a href="https://supabase.cuty.ai/storage/v1/object/public/pub-resource/video/awesome/c6bce1ee1685.mp4"><img src="https://img.shields.io/badge/%E2%96%B6%20%E8%A7%82%E7%9C%8B%E8%A7%86%E9%A2%91-FF0000?style=for-the-badge&logoColor=white" alt="观看视频" /></a>

**提示词：**

```text
超电影感的超现实艺术序列，在一个充满反射液态汞的无尽黑暗虚空中。一位孤独的当代舞者赤脚站在镜面般的金属表面上，柔和的银光照耀着她。

当舞者开始缓慢移动时，汞对每一个动作产生不自然的反应。涟漪像液体镜子一样向外扩散，而反射则独立于现实扭曲。舞者的身体以优雅流畅的编排移动，长长的飘逸布料在金属波浪中拖曳。

摄像机在表演周围不断旋转，形成一个不间断的电影运动。每一步都创造出悬浮的反射汞滴，在空中轻盈漂浮。手和脚留下暂时的银色轨迹，缓慢溶解成液态烟雾。

舞者优雅地旋转，汞在身体周围上升，仿佛活生生的雕塑。金属波浪向上扭曲成巨大的反射丝带和镜面人形，稍微延迟地模仿着编排。

在序列中段，重力似乎崩溃。舞者短暂地漂浮在汞的表面上，成千上万的液态银滴围绕着身体旋转，宛如一个冻结的星系。反射在表面下无限破裂。

柔和的白光在液态环境中脉动，而舞者则进行越来越超现实的动作，这在正常物理下是不可能的。汞在编排周围拉伸、弯曲和折叠现实。

最终的电影揭示：舞者在最后一个姿势中定格，而整个汞海洋向上升起，形成一个巨大的反射漩涡，将轮廓包围在完全的黑暗中。

风格：超电影感的超现实主义，液态汞物理模拟，反射金属表面，优雅的当代舞蹈动作，漂浮粒子，梦幻般的氛围，不可能的流体行为，高端时尚艺术电影美学，流畅的电影摄像机运动，单色银色调，AAA视觉效果质量，无文本，无叠加。
```

**来源：** [@LudovicCreator](https://x.com/LudovicCreator) · [查看原帖](https://x.com/LudovicCreator/status/2058265477982384185)

---

### 4. 动漫高速公路摩托车特技

**描述：** 一位动漫风格的骑手在阴云密布的高速公路上表演轮胎竖起、S形穿梭、急停和戏剧性的侧滑姿势，通过低角度、无人机俯拍和云台跟踪捕捉。

<a href="https://x.com/jpsky23/status/2058258554931618161"><img src="https://supabase.cuty.ai/storage/v1/object/public/pub-resource/image/awesome/cda7f2970c41-cover.webp" alt="动漫高速公路摩托车特技" width="640" /></a>

<a href="https://supabase.cuty.ai/storage/v1/object/public/pub-resource/video/awesome/cda7f2970c41.mp4"><img src="https://img.shields.io/badge/%E2%96%B6%20%E8%A7%82%E7%9C%8B%E8%A7%86%E9%A2%91-FF0000?style=for-the-badge&logoColor=white" alt="观看视频" /></a>

**提示词：**

```text
@'Image1 作为角色参考（保持一致的外观：耳长短黑发，超大黑皮夹克，米色褶皱裙，橙红色运动紧身裤带有白色条纹，磨损的白橙色运动鞋，小银耳环，自然表情，20多岁的女性骑手）。

@'Image2 作为环境和视觉风格参考（匹配一致的色彩调色板：柔和的珊瑚红摩托车，平坦的光照天空，漂白的沥青道路，阴云弥漫的漫射日光，动漫插图风格的色调，低饱和度的暖色）。

[0-3s]：极低角度正面拍摄，摄像机固定在沥青水平。骑手骑着一辆磨损的红色越野摩托车缓缓驶入宽阔的高速公路。她在后踏板上站立，平稳地做出轮胎竖起的动作，双臂自然垂放，夹克下摆在风中飘动。摩托车在阴云密布的天空下稳步上升。

[3-8s]：无人机航拍，垂直俯视图，静态摄像机。骑手在阳光炙烤的高速公路上以精确流畅的S形穿梭于四辆稀疏的汽车之间，路径呈现完美的正弦波。每个转弯都稳健而从容。漫射光消除了阴影变化，顺畅过渡到：

[8-12s]：骑手速度侧拍，配备云台稳定。骑手猛踩前刹车，后轮干净地抬起，保持固定构图的暂停瞬间。然后她松开刹车，平稳加速。硬切换到：

[12-15s]：前方3/4中景拍摄，云台控制。骑手在中速下滑出移动摩托车的左侧，双脚并拢在踏板上，躯干几乎水平，一只手伸出画框之外。短发保持静止，表情平静。稳定构图。

电影色调，即使在阴云弥漫的日光下，漫射光，漂白的旁路分级，暖色调，丰富的阴影细节，轻微的35mm胶卷颗粒，整体动漫插图风格带有青色和橙色色调。

@'Image1 确保镜头间面部特征一致，避免模糊、抖动、肢体扭曲或时间闪烁。清晰锐利，自然色彩，稳定画面。没有背景音乐。宽高比：16:9。
```

**来源：** [@jpsky23](https://x.com/jpsky23) · [查看原帖](https://x.com/jpsky23/status/2058258554931618161)

---

### 5. 东京棒球场网红视频

**描述：** 一位21岁的日本网红记录了一个潮湿的夏夜，在一个发光的棒球场，融合了iPhone自拍视频博客与体育转播长焦镜头和粉丝摄像头时刻。

<a href="https://x.com/meng_dagg695/status/2058191084157874248"><img src="https://supabase.cuty.ai/storage/v1/object/public/pub-resource/image/awesome/e700a43b111e-cover.webp" alt="东京棒球场网红视频" width="640" /></a>

<a href="https://supabase.cuty.ai/storage/v1/object/public/pub-resource/video/awesome/e700a43b111e.mp4"><img src="https://img.shields.io/badge/%E2%96%B6%20%E8%A7%82%E7%9C%8B%E8%A7%86%E9%A2%91-FF0000?style=for-the-badge&logoColor=white" alt="观看视频" /></a>

**提示词：**

```text
创建一个15秒的超现实主义电影风格网红视频，设定在一个夜间的日本棒球比赛现场。将真实的iPhone视频博客风格与电视体育转播美学和情感丰富的Z世代粉丝能量融合在一起。主要角色：真实的日本女性，21岁，肤色自然白皙，光泽的嘴唇，长深棕色头发，柔和的刘海，自然的可爱妆容，宽大的棒球球衣，褶皱迷你裙，宽松袜子，白色运动鞋，可爱的球场配饰。仅限真实的日本外观——不是动漫。风格：iPhone 14 Pro HDR现实主义，手持自拍镜头与体育转播长焦镜头混合，潮湿的夏夜氛围，LED球场光辉，运动模糊，观众欢呼，浅景深，广播压缩伪影，电影纪录片现实主义。柔和的情感背景音乐灵感来自Ariana Grande的“bye”。CUT SCENE 1 — 体育场外（0–4秒）前置摄像头手持自拍，在夜间发光的日本棒球场外。穿着球衣的人群在霓虹灯下走过，她的头发在风中自然飘动。对话（带有日语口音的英语）：“今天我要去看现场棒球比赛！”快速的快速切换过渡。CUT SCENE 2 — 体育场内（4–8秒）在一个拥挤的体育场内的电视体育转播镜头。她坐在欢呼的观众中，身后是发光的棒球场。粉丝们挥舞着雷鸣棒和饮料。对话：“我们实际上得到了这么好的视野！”添加真实的日本/韩国风格的体育叠加：记分牌图形，局数计数，体育频道水印，投球速度显示。CUT SCENE 3 — 粉丝摄像头时刻（8–11秒）巨大的粉丝摄像头捕捉到她。她害羞地笑着，向镜头做出韩国手指心的手势，附近的粉丝们大声欢呼。对话：“哦不……摄像头找到了我！”体育转播的变焦镜头框架，真实的观众运动模糊。CUT SCENE 4 — 结束镜头（11–15秒）梦幻般的特写，LED球场虚化在她身后。她将右手放在脸颊旁，拇指和食指形成一个心形的一半，微笑着朝镜头。对话：“拜拜~”缓慢的电影推近，情感丰富的球场氛围渐渐消退。标签：照片真实感，日本棒球场，现场体育转播，东京Z世代网红视频，随意的粉丝摄像头，电影纪录片现实主义，真实的观众氛围。负面提示：动漫，卡通，CGI，过于光滑的皮肤，工作室肖像灯光，空旷的体育场，扭曲的解剖，非现实的美颜滤镜，电子竞技美学。
```

**来源：** [@meng_dagg695](https://x.com/meng_dagg695) · [查看原帖](https://x.com/meng_dagg695/status/2058191084157874248)

---

### 6. 变异鲨鱼吞噬被淹没的超级城市

**描述：** 一只怪异的变异鲨鱼从被飓风淹没的超级城市的街道中猛然冲出，吞噬装甲车，摧毁摩天大楼，闪电在上空肆虐。

<a href="https://x.com/CharaspowerAI/status/2058186210854490416"><img src="https://supabase.cuty.ai/storage/v1/object/public/pub-resource/image/awesome/1de6cf65e9b0-cover.webp" alt="变异鲨鱼吞噬被淹没的超级城市" width="640" /></a>

<a href="https://supabase.cuty.ai/storage/v1/object/public/pub-resource/video/awesome/1de6cf65e9b0.mp4"><img src="https://img.shields.io/badge/%E2%96%B6%20%E8%A7%82%E7%9C%8B%E8%A7%86%E9%A2%91-FF0000?style=for-the-badge&logoColor=white" alt="观看视频" /></a>

**提示词：**

```text
一只巨大的变异鲨鱼，身体上布满发光的蓝色伤疤，露出排排巨大的牙齿，眼中燃烧着掠食者的愤怒
在暴风雨中从被淹没的城市街道猛然冲出，摧毁建筑物，吞噬装甲车，同时巨浪吞没整个城市
沿海的超级城市在飓风条件下完全被淹没，闪电击中摩天大楼，碎片在剧烈的水流中漂浮
从水下跟踪开始，穿过黑暗的淹没街道，远处的动静带来微妙的紧张感，突然的撞击镜头，鲨鱼猛然从水中爆发而出，空中环绕着它巨大的身体，第一人称视角穿越倒塌的建筑和波浪，水的模拟和碎片淹没画面，最后鲨鱼消失在海洋下，而被淹没的城市在闪电风暴中燃烧，镜头缓缓拉回进入无尽的末日景象
```

**来源：** [@CharaspowerAI](https://x.com/CharaspowerAI) · [查看原帖](https://x.com/CharaspowerAI/status/2058186210854490416)

---

### 7. Billy's Power Protein Bar 广告

**描述：** 一位疲惫的年轻女性在咬了一口Billy's Power Protein Bar后转变，获得敏锐的专注、健身力量和自信的能量，通过带有光辉转变效果的电影蒙太奇展现。

<a href="https://x.com/jji1jj/status/2058155607572553891"><img src="https://supabase.cuty.ai/storage/v1/object/public/pub-resource/image/awesome/342a079112a4-cover.webp" alt="Billy's Power Protein Bar 广告" width="640" /></a>

<a href="https://supabase.cuty.ai/storage/v1/object/public/pub-resource/video/awesome/342a079112a4.mp4"><img src="https://img.shields.io/badge/%E2%96%B6%20%E8%A7%82%E7%9C%8B%E8%A7%86%E9%A2%91-FF0000?style=for-the-badge&logoColor=white" alt="观看视频" /></a>

**提示词：**

```text
为现代能量蛋白零食品牌“Billy’s Power Protein Bar”制作一个超现实主义的15秒电影广告。视频应呈现高端健身+生活方式广告的感觉，快速的情感转变叙事。

🎞️ 风格

超现实主义，电影灯光，平滑的手持iPhone + DSLR混合效果，浅景深，转变时刻的柔和光晕能量效果，动态速度变化。
切换场景（总共15秒）
⏱️ 0–3秒 | “低能量开始”

特写主角坐在桌子/家居环境中，略显疲惫。
她看起来心不在焉，手部动作缓慢。
镜头缓慢推进。

🎙️ 旁白（平静，略低的语调）：
“有些日子……你的能量就是不见了。”

⏱️ 3–6秒 | “一口”

特写手打开Billy’s Power Protein Bar。
她咬了一口。她脸周围开始出现微妙的电影光晕。

🎙️ 旁白（略微上升的语调）：
“然后一口改变了一切……”

⏱️ 6–9秒 | “能量转变”
她的眼神变得敏锐，姿势挺直。
快速闪切能量激增效果。
灯光变得更亮，更生动。

🎙️ 旁白（自信的语调）：
“这不仅仅是巧克力……这是能量燃料。”

⏱️ 9–12秒 | “力量蒙太奇”

快速剪辑蒙太奇：

在桌子前高强度工作
跑步/健身动作
在超市过道自信走动
所有动作都锐利、有力、专注。

🎙️ 旁白（强烈的商业语调）：
“Billy’s Power Protein Bar提供专注、力量和不可阻挡的动力。”

⏱️ 12–15秒 | “最终英雄镜头”
慢动作特写手中的能量棒。
她自信地微笑，城市/光背景发光。
标志出现。

🎙️ 旁白（最后一句有冲击力的话）：
“Billy’s Power Protein Bar — 解锁你的能量。”

🔊 重要导演备注
背景音乐：高能量的电影节拍，整个15秒内强度逐渐上升
保持连续性：同一个主角，同一张脸，同一身份贯穿所有场景
强调从疲惫到强大的平滑转变
在咬的瞬间使用微妙的光晕/能量视觉效果
保持高端商业美学（Nike风格 + 奢华食品广告感觉）
```

**来源：** [@jji1jj](https://x.com/jji1jj) · [查看原帖](https://x.com/jji1jj/status/2058155607572553891)

---

### 8. 动漫新娘：婚礼日准备

**描述：** 一位动漫新娘在阳光明媚的候诊室中准备婚礼早晨，经历试穿婚纱、紧身衣系带、面纱佩戴和配饰，最终走向仪式。

<a href="https://x.com/YaReYaRu30Life/status/2058117100993175847"><img src="https://supabase.cuty.ai/storage/v1/object/public/pub-resource/image/awesome/de9eac3f21c0-cover.webp" alt="动漫新娘：婚礼日准备" width="640" /></a>

<a href="https://supabase.cuty.ai/storage/v1/object/public/pub-resource/video/awesome/de9eac3f21c0.mp4"><img src="https://img.shields.io/badge/%E2%96%B6%20%E8%A7%82%E7%9C%8B%E8%A7%86%E9%A2%91-FF0000?style=for-the-badge&logoColor=white" alt="观看视频" /></a>

**提示词：**

```text
严格统一角色的面部特征、眼型、发型、发色、体型和服装细节，完全基于输入图像在所有场景中保持一致。固定为同一个人。
日本全彩剧场动画风格。
大型动漫风格的眼睛，干净的线条艺术和柔和的动漫阴影。
自然、高质量的动漫绘画，而非现实主义。
精致的渐变和透明的颜色。
流畅的动画。
自然的头发摆动、布料运动和情感表达。
婚礼当天的早晨。婚礼场地的安静新娘房间。
白色窗帘、大镜子、梳妆台、衣架、配饰、小物件和花束美丽地排列着。
一个柔和的早晨阳光与温暖灯光交融的宁静空间。
像剧场动漫一样的安静氛围和沉浸感。
角色绘制在所有场景中保持稳定。
不要在每个场景中改变面部或比例。

--- 场景 1: 在候诊室等待 --- 
角色穿着薄款休闲服坐在镜子前。
平静的表情中带着一丝紧张。
头发自然披散。
早晨的阳光柔和地照亮脸颊和头发。
化妆工具和配饰放在桌子上。
轻轻移动肩膀，深吸一口气。
镜头慢慢从肩膀上方拉远，展示整个房间。

--- 场景 2: 准备婚纱 --- 
工作人员小心地展开一件纯白色婚纱。
美丽地描绘蕾丝、丝带、刺绣和褶边。
婚纱的下摆柔和地铺在地板上。
角色静静地通过镜子观看。
用柔和的逆光强调婚纱的轮廓。

--- 场景 3: 穿上新娘内衣 --- 
工作人员调整新娘内衣。
依次固定肩带和背部。
角色安静地调整姿势。
自然地描绘试穿过程中的变化。
优雅而平静的指导。

--- 场景 4: 穿上婚纱 --- 
工作人员提起婚纱的下摆。
角色小心地迈入婚纱。
婚纱的面料轻柔地摆动。
小心调整腰部和肩部的位置。
婚纱自然贴合身体。

--- 场景 5: 固定背部 --- 
慢慢拉上背部的拉链。
调整丝带和紧身衣的绳带。
小心调整背部的蕾丝。
角色的表情逐渐紧绷。

--- 场景 6: 发型造型和面纱 --- 
将头发聚集在后面。
细致地调整刘海和散落的头发。
固定发饰。
佩戴一条纯白色的面纱。
透明的面纱柔和地落在肩上。
在镜子中反映出即将完成的状态。

--- 场景 7: 佩戴配饰 --- 
依次佩戴耳环、项链和手套。
工作人员调整婚纱的下摆。
角色接过花束。
在镜子前安静地检查全身。
自然的微笑中夹杂着紧张和幸福。

--- 场景 8: 出发前 --- 
站在候诊室门前。
工作人员对面纱和下摆进行最后调整。
角色缓缓向前看。
稳住呼吸，轻轻点头。
在宁静的空气中，门缓缓打开。
以一种如同剧场动漫最后一幕的余韵结束。
```

**来源：** [@YaReYaRu30Life](https://x.com/YaReYaRu30Life) · [查看原帖](https://x.com/YaReYaRu30Life/status/2058117100993175847)

---

### 9. 悬浮沙威玛高端食品商业

**描述：** 高端悬浮食品摄影，展示无缝白色摄影棚背景下的沙威玛主角构图，悬浮的食材、柔和的阴影和清晰的宏观灯光，采用8K编辑风格。

<a href="https://x.com/HumanBeing34061/status/2058081051692699917"><img src="https://supabase.cuty.ai/storage/v1/object/public/pub-resource/image/awesome/40828f2339e2-cover.webp" alt="悬浮沙威玛高端食品商业" width="640" /></a>

<a href="https://supabase.cuty.ai/storage/v1/object/public/pub-resource/video/awesome/40828f2339e2.mp4"><img src="https://img.shields.io/badge/%E2%96%B6%20%E8%A7%82%E7%9C%8B%E8%A7%86%E9%A2%91-FF0000?style=for-the-badge&logoColor=white" alt="观看视频" /></a>

**提示词：**

```text
高端食品商业摄影，背景为无缝白色。
明亮的摄影棚灯光，柔和的方向性高光增强形状、纹理和新鲜感。
浮动的多层构图，微妙的悬浮效果带来动态深度，创造出干净现代的主角镜头。
与沙威玛相关的食材和天然装饰轻轻悬浮在空中，极简且精确排列。
干净的极简风格，强烈的视觉焦点集中在主角产品上。
清晰而柔和的触感阴影为构图提供支撑。
超现实的宏观食品渲染，100mm镜头，f/8以获得完全清晰度。
精细的表面纹理和自然瑕疵清晰可见。
商业编辑级美学，奢华的美食外观。
照片真实感，超高分辨率8K
```

**来源：** [@HumanBeing34061](https://x.com/HumanBeing34061) · [查看原帖](https://x.com/HumanBeing34061/status/2058081051692699917)

---

### 10. 温馨的韩国盐面包烘焙视频博客

**描述：** 一个韩国女孩在阳光明媚的舒适厨房里烘焙自制盐面包，揉面团，卷入黄油，从发光的烤箱中取出冒着热气的金色面包，然后开心地咬一口。

<a href="https://x.com/SimplyAnnisa/status/2058068924806160785"><img src="https://supabase.cuty.ai/storage/v1/object/public/pub-resource/image/awesome/82e0f69d1668-cover.webp" alt="温馨的韩国盐面包烘焙视频博客" width="640" /></a>

<a href="https://supabase.cuty.ai/storage/v1/object/public/pub-resource/video/awesome/82e0f69d1668.mp4"><img src="https://img.shields.io/badge/%E2%96%B6%20%E8%A7%82%E7%9C%8B%E8%A7%86%E9%A2%91-FF0000?style=for-the-badge&logoColor=white" alt="观看视频" /></a>

**提示词：**

```text
超现实主义电影风格的自制盐面包烘焙视频，温馨舒适的厨房，金色的晨光，具有美学的韩国面包店氛围，柔和的米色调，浅景深，平滑的手持摄像机运动，真实的烹饪动作，ASMR烘焙声音，竖屏9:16，4K。

场景1：特写面粉倒入玻璃碗。
场景2：女孩微笑着混合面团。
场景3：从上方拍摄在木桌上揉软面团。
场景4：将黄油放入面团中并滚动成盐面包形状。
场景5：将面包整齐地放在烤盘上。
场景6：将烤盘放入发光的烤箱中，温暖的橙色光线。
场景7：新鲜的金色盐面包上融化的黄油和蒸汽。
场景8：女孩开心地咬一口，温馨的结尾文字“自制盐面包”。

温暖的电影灯光，平滑的过渡，真实的黄油面包质感，舒适的低保真氛围，照片现实主义的食品广告风格。
```

**来源：** [@SimplyAnnisa](https://x.com/SimplyAnnisa) · [查看原帖](https://x.com/SimplyAnnisa/status/2058068924806160785)

---

### 11. 赛博朋克购物中心：枪手与刀刃使用者的对决

**描述：** 一个戴面具的枪手在废弃的赛博朋克购物中心中发射黑白能量弹，与一个灵活的橙色刀刃剑士进行对决，交换墙面奔跑、瞬移冲刺和子弹时间的冲突。

<a href="https://x.com/colossalmeiraz/status/2057984427662233646"><img src="https://supabase.cuty.ai/storage/v1/object/public/pub-resource/image/awesome/209c8edd0990-cover.webp" alt="赛博朋克购物中心：枪手与刀刃使用者的对决" width="640" /></a>

<a href="https://supabase.cuty.ai/storage/v1/object/public/pub-resource/video/awesome/209c8edd0990.mp4"><img src="https://img.shields.io/badge/%E2%96%B6%20%E8%A7%82%E7%9C%8B%E8%A7%86%E9%A2%91-FF0000?style=for-the-badge&logoColor=white" alt="观看视频" /></a>

**提示词：**

```text
电影感手绘2.5D混合动画（3D基础模型 + 2D笔触上色），24fps，13秒。能量枪使用者参考图像1。刀刃使用者参考图像2，使用图像3中的刀刃设计。场景参考图像4。

**摄影：**
多镜头剪辑，6个镜头。18–35mm超广角/广角镜头，具有强烈的透视和明显的视差。动态手持跟踪，自然微抖动和轻微的脚步移动（没有平滑的云台运动）；偶尔的荷兰角度；快速但可读的运动轨迹和构图。角色稳定性高，没有闪烁、伪影或多余的肢体。没有文字、标志或水印。

**环境：**
在一个赛博朋克废弃购物中心内部。特征包括破碎的玻璃穹顶、倒塌的结构、蓝色尘雾和霓虹紫红/粉色光泄漏。包括受损的自动扶梯、大型开放的中庭、悬挂的电缆、散落的碎片、闪烁的标志、体积光束和漂浮的尘埃。

**角色设置：**
*   **枪手：**全脸面具，黑色衣物带有白色闪电装饰。发射带有“黑色核心 + 白色闪电”纹理的能量弹。
*   **刀刃使用者：**使用橙色能量刀（橙色发光边缘 + 机械结构）。灵活的动作，专注于墙面奔跑、空中躲避和闪电般的瞬移/残影冲刺。

**动作序列（13秒，6个镜头）：**
*   **镜头1（0–2秒）：**低角度广角镜头。枪手以高速闪电步伐横向移动，发射三发黑白能量弹。手持相机跟随，具有夸张的透视和地面视差。
*   **镜头2（2–4秒）：**刀刃使用者以低姿态滑入，轻松用能量刀偏转能量弹。火花和气压环向外扩散。快速的甩镜头跟随弹道轨迹，没有跳切。
*   **镜头3（4–6秒）：**高到低的倾斜镜头。枪手在空中旋转，同时发射带有电弧轨迹的精准射击。刀刃使用者沿着柱子墙面奔跑，跃过破损的护栏，创造出前景和背景之间强烈的深度感。
*   **镜头4（6–8秒）：**短暂的子弹时间（慢动作），当一发能量弹擦过面具；立即恢复到全速。刀刃使用者用刀尖格挡一发能量弹，形成清晰的反射轨迹。
*   **镜头5（8–10.5秒）：**刀刃使用者进行锯齿形瞬移冲刺，留下残影，从上方落下进行重击。枪手在调整姿势的同时后退。
*   **镜头6（10.5–13秒）：**枪手用空闲手部署一个半透明的弧形能量护盾来阻挡重击。两人在自动扶梯的虚空中空中交锋，快速交换能量弹和刀刃。最后一次重击产生一个环形的尘埃和碎片冲击波，双方落地并分开。

**特效和运动：**
能量弹具有黑色核心、白色闪电纹理、噼啪声电弧和气压锥。刀刃具有橙色发光边缘 + 机械结构。
```

**来源：** [@colossalmeiraz](https://x.com/colossalmeiraz) · [查看原帖](https://x.com/colossalmeiraz/status/2057984427662233646)

---

### 12. 奥林匹斯神爵士三重奏表演

**描述：** 宙斯、波塞冬和哈迪斯在一个天体艺术装饰休息室中作为风格化的幻想爵士三重奏演出，演奏闪电萨克斯风、海洋能量吉他，并通过画意的神话视觉唱歌。

<a href="https://x.com/craftian_keskin/status/2057803161742545351"><img src="https://supabase.cuty.ai/storage/v1/object/public/pub-resource/image/awesome/2d3d322f6d9e-cover.webp" alt="奥林匹斯神爵士三重奏表演" width="640" /></a>

<a href="https://supabase.cuty.ai/storage/v1/object/public/pub-resource/video/awesome/2d3d322f6d9e.mp4"><img src="https://img.shields.io/badge/%E2%96%B6%20%E8%A7%82%E7%9C%8B%E8%A7%86%E9%A2%91-FF0000?style=for-the-badge&logoColor=white" alt="观看视频" /></a>

**提示词：**

```text
15秒风格化的幻想爵士表演，宙斯、哈迪斯和波塞冬作为优雅的神圣爵士三重奏，在一个超现实的神话爵士俱乐部内。环境绝不能现实——它必须完全符合绘画的电影幻想艺术风格、纹理、光线和角色参考图的视觉呈现。每一帧都应看起来像一幅动态的高端幻想插图。

保持角色外观、比例、面部结构、服装细节、配饰、颜色和气场与参考图完全一致。

环境：
巨大的天体爵士休息室漂浮在梦幻般的神话虚空中。黑金色的艺术装饰建筑，发光的大理石地板，漂浮的如星座般的吊灯，画意的烟雾在空气中飘荡，巨大的窗户外有神奇的发光云彩。风格化的幻想氛围，画意的光线，超现实的倒影，柔和的金色轮廓，神圣的环境光。所有内容都以与角色图相同的优雅插画风格呈现。

宙斯：
白发的王神，穿着完全相同的白金色西装。演奏发光的金色萨克斯风，发出风格化的闪电形状的音乐能量。自信的姿态，迷人的微笑，优雅夸张的爵士动作。

波塞冬：
蓝肤的海神，穿着完全相同的海军蓝和金色西装。演奏由流动的海洋能量和金色装饰形成的魔法电吉他。风格化的水粒子有节奏地在他周围漂浮。

哈迪斯：
高大的蓝色冥界之神，穿着完全相同的黑紫色西装。主唱手持复古发光麦克风。平滑深沉的爵士嗓音，冷静神秘的气场，微妙的魔法阴影缕缕环绕着他。

视频流程：
[00:00–00:03]
超现实的天体爵士舞台的广角镜头。漂浮的魔法灯光随着柔和的爵士钢琴脉动。相机缓慢滑过发光的烟雾，朝向三重奏。

[00:03–00:06]
宙斯开始强劲的萨克斯风独奏。金色闪电般的音乐轨迹在空中旋转，形成风格化的动画弧线。

[00:06–00:10]
波塞冬加入，演奏流畅的吉他旋律。画意的水波在他脚下流动，映射在地板上。哈迪斯开始情感地对着麦克风唱歌。

[00:10–00:13]
三者之间的动态多镜头切换。环境对音乐作出反应：漂浮的灯光脉动，魔法雾气有节奏地移动，金色粒子在空中漂浮。

[00:13–00:15]
最终戏剧性的结束。宙斯将萨克斯风举起，波塞冬弹奏最后一个和弦，创造出一波发光的蓝色能量，哈迪斯微笑着轻轻放下麦克风。天体舞台的灯光闪耀。

风格：
风格化的幻想插画动画，画意的电影视觉，优雅的神话爵士美学，柔和的魔法光线，流畅的动画笔触纹理，超现实的幻想氛围，无现实主义。

音频：
流畅的幻想爵士音乐，魔法萨克斯风旋律，优雅的电吉他旋律，柔和的立式低音，刷弦
```

**来源：** [@craftian_keskin](https://x.com/craftian_keskin) · [查看原帖](https://x.com/craftian_keskin/status/2057803161742545351)

---

### 13. 森林杯面：动漫烹饪仪式

**描述：** 一个动漫角色在阳光明媚的针叶林深处，平静地在树桩上准备NIPPON杯面，通过每个细节的宏观镜头捕捉从点燃到啧啧声的过程。

<a href="https://x.com/studio_oneroom/status/2057763237790453863"><img src="https://supabase.cuty.ai/storage/v1/object/public/pub-resource/image/awesome/5e3d87896e59-cover.webp" alt="森林杯面：动漫烹饪仪式" width="640" /></a>

<a href="https://supabase.cuty.ai/storage/v1/object/public/pub-resource/video/awesome/5e3d87896e59.mp4"><img src="https://img.shields.io/badge/%E2%96%B6%20%E8%A7%82%E7%9C%8B%E8%A7%86%E9%A2%91-FF0000?style=for-the-badge&logoColor=white" alt="观看视频" /></a>

**提示词：**

```text
附图中的人制作杯面的视频。第一帧不要使用附图。所有对话均为日语，并包含环境音效。

# 风格
日本全彩动漫，具有浓重的电影色彩分级。

# 约束
每个镜头的角度和视野都要改变，以避免单调。

# 场景
地点：白天的深针叶林中。阳光透过树木在地面上形成斑驳的光影。角色坐在一个粗大的树桩上。脚边有一个小煤气炉和一个金属杯。杯面在一个红色杯子里，上面有白色的“NIPPON”标志。

# 场景
展示在森林中独自制作和享用NIPPON杯面的步骤的序列。展示详细的手部动作，节奏良好。

cut1: 侧面宏观镜头。地上只有NIPPON杯。阳光照亮杯子。环境音：风声，鸟鸣。
cut2: 极近特写。一个拇指甲勾住盖子的边缘，开始撕开。环境音：撕开的声音。
cut3: 宏观镜头。手在地上展开小煤气炉。环境音：金属展开的声音。
cut4: 极近特写。一个拇指按下打火机，第一次失败。环境音：失败的点击声。
cut5: 极近特写。第二次尝试时蓝色火焰点燃。[速度变化：慢，然后在点燃时加速]。环境音：点燃声，火焰呼啸声。
cut6: 极近特写。蓝色火焰缓慢闪烁。环境音：火焰声。
cut7: 宏观镜头。将金属杯放在炉子上。环境音：金属碰撞声。
cut8: 从正上方的极近特写。水面上出现第一个气泡，慢慢开始煮沸。环境音：煮沸声。
cut9: 极近特写。一个手指尖短暂触碰杯缘，迅速因热量而缩回。环境音：轻微的触碰声。
cut10: 广角镜头。阳光缓慢移动在地面上。安静而空旷的森林。环境音：树叶中的风声，鸟鸣。持续时间较长。
cut11: 从对角侧面视角的宏观镜头。双手缓慢将水从杯中倒入NIPPON杯。白色蒸汽在阳光中升起，闪烁着。环境音：倒水声，蒸汽声。
cut12: 宏观镜头。手将盖子折叠合上，并将杯子放在上面作为重物。环境音：盖子折叠声。
cut13: 宏观镜头。蒸汽从NIPPON杯的缝隙中升起，并在风中消失。环境音：风声，寂静。
cut14: 宏观镜头。双手从袋子中取出一次性筷子并将其打开。环境音：折断声。
cut15: 从正上方的宏观镜头。手打开NIPPON杯的盖子，用筷子搅拌。蒸汽突然扩散。环境音：筷子碰杯声，蒸汽声。
cut16: 从对角侧面视角的宏观镜头。侧面视图。用筷子喝拉面。环境音：啧啧声。
cut17: 从对角侧面视角的半身镜头。叹气，空洞地凝视远处的树木。眼睛微微眯起。镜头缓慢放大到侧面。环境音：叹气声，风声。环境音在场景结束时逐渐消失。
```

**来源：** [@studio_oneroom](https://x.com/studio_oneroom) · [查看原帖](https://x.com/studio_oneroom/status/2057763237790453863)

---

### 14. 森林生物的发光浆果冒险

**描述：** 一个奇幻的发光森林生物发现了一个超大的魔法浆果，在撞到一朵蘑菇后追逐它穿过苔藓和萤火虫，然后抓住它并跳起小胜利舞。

<a href="https://x.com/umesh_ai/status/2057711837052064215"><img src="https://supabase.cuty.ai/storage/v1/object/public/pub-resource/image/awesome/4f6dde901436-cover.webp" alt="森林生物的发光浆果冒险" width="640" /></a>

<a href="https://supabase.cuty.ai/storage/v1/object/public/pub-resource/video/awesome/4f6dde901436.mp4"><img src="https://img.shields.io/badge/%E2%96%B6%20%E8%A7%82%E7%9C%8B%E8%A7%86%E9%A2%91-FF0000?style=for-the-badge&logoColor=white" alt="观看视频" /></a>

**提示词：**

```text
在一个奇幻的喜剧场景中，动画可爱的森林生物：它发现了一个超大的发光浆果，兴奋地摇摇晃晃地朝它走去，然后不小心撞上了一朵蘑菇。浆果滚开了，开始了一场愚蠢的追逐，穿过苔藓、花朵、萤火虫和微小的闪光叶子。生物发出 squeak 声，跳过树根，滑下柔软的苔藓，安全地跌落在一根倒下的树干上。最后，它抓住了浆果，自豪地拥抱着它，跳起了小胜利舞，而森林在它周围闪烁着光芒，魔法的闪光点缀着四周。
```

**来源：** [@umesh_ai](https://x.com/umesh_ai) · [查看原帖](https://x.com/umesh_ai/status/2057711837052064215)

---

### 15. 手持蒸汽朋克飞艇空中战斗

**描述：** 一段原始手持iPhone风格的追逐，讲述一位蒸汽朋克剑士登上巨型飞艇，在爆炸中切割外星人，慢动作踢击敌人，并在蒸汽降落伞下下降。

<a href="https://x.com/john87445528/status/2057596282173305004"><img src="https://supabase.cuty.ai/storage/v1/object/public/pub-resource/image/awesome/d6aac7439543-cover.webp" alt="手持蒸汽朋克飞艇空中战斗" width="640" /></a>

<a href="https://supabase.cuty.ai/storage/v1/object/public/pub-resource/video/awesome/d6aac7439543.mp4"><img src="https://img.shields.io/badge/%E2%96%B6%20%E8%A7%82%E7%9C%8B%E8%A7%86%E9%A2%91-FF0000?style=for-the-badge&logoColor=white" alt="观看视频" /></a>

**提示词：**

```text
以原始、未编辑的iPhone手持视频风格呈现，所有设置均为自动。强烈的手持抖动和呼吸效果，自动对焦在高速目标之间激烈搜索，频繁出现延迟模糊。自动白平衡在日落和爆炸闪光之间剧烈切换。保留镜头光晕、高光剪切、紫色/绿色边缘、运动模糊和灰尘痕迹。仅使用相机内音频，麦克风在爆炸和风中经历严重的低频失真。路人的视角疯狂追踪空中狗斗，镜头完全跟随本能反应，偶尔构图不完美。在0秒时，镜头剧烈抖动，瞄准远处沙漠天空中的蓝色机械飞行器和巨大的蒸汽朋克中国飞艇；自动对焦搜索，风和沙子模糊了画面的底部，日落的高对比边缘出现紫色/绿色边缘。在1-2秒时，一名剑士骑着hf_20260512_141032_8f8cd055-45ea-4e24-8b08-7ff27f30476a的飞行器，紧密接近飞艇hf_20260521_005449_eff30408-8705-4af1-adbd-d1db757b34a0；镜头快速平移跟随，风噪声突然增加，自动曝光在日落过曝后迅速恢复。在3-4秒时，她从飞行器hf_20260521_005321_c57813c6-17b8-4d85-8d59-fc3b67a9dec3跳下，使用光剑切开船体，冲进舱内进行屠杀；剑光和外星人轮廓在狭窄的舱内快速交织；镜头剧烈左右抖动，短暂被墙壁和管道挡住，焦点在光剑光芒和快速移动的目标之间激烈挣扎。在4-5秒时，她划破舱壁逃出，伴随强烈的运动模糊和残影。在5-6秒时，飞船剧烈震动并爆炸，火焰吞噬甲板，剑士被冲击波吹离边缘，快速坠落；镜头跟随她的下落，爆炸的轰鸣声导致麦克风严重失真，风声在屏幕上回荡，一名外星人迅速从边缘靠近试图抓住她。在6-7秒时，时间进入移动慢动作模式，但手持抖动依然强烈；自动对焦在旋转时挣扎，一名外星人几乎在空中抓住她，镜头跟随她的第一次踢击；火焰、烟雾、碎片、头发和衣物在画面中缓慢漂浮，操作员本能地旋转手机围绕镜头，显示明显的滚动快门失真和运动模糊。在7-10秒时，她在空中灵活机动，时尚地慢动作踢开外星人；每一次击打都戏剧性地将他们击退穿过漂浮的碎片；尽管剧烈抖动和频繁失焦，镜头仍在她周围高速旋转；一群外星人在她身后缓慢下落，仿佛悬浮。她冷静地拿出手机，做出和平手势，眨眼并顽皮地对着镜头吐舌头自拍，周围是下落的外星人；镜头在整个过程中仍然在旋转和抖动。 在10-12秒时，时间恢复正常速度，外星人被猛烈吹向四面八方，她快速下降，轻松躲避其余的外星人；群体继续在她身后穿过云层下落；镜头迅速回到中心，但仍然不稳定。在12-13秒时，她快速下降以躲避最后一名外星人，镜头跟随她的俯冲，背景中仍有燃烧的残骸爆炸。在13-15秒时，一架蒸汽动力降落伞在她上方完全打开，镜头显著拉远，燃烧的蒸汽朋克飞艇在远处的日落中继续爆炸；最后一帧定格在她孤独的身影在充满火焰和毁灭的沙漠天空下平静下降的画面；镜头最终轻微倾斜，呈现出原始未编辑的手持视频质量，具有纪录片级别的自然缺陷，没有后期调色或特效。所有相机行为与自动iPhone录制的物理特性一致。
```

**来源：** [@john87445528](https://x.com/john87445528) · [查看原帖](https://x.com/john87445528/status/2057596282173305004)

---

### 16. 阿努比斯的拜访：怕痒的神

**描述：** 一个年轻人回家发现肌肉发达的豺狼神阿努比斯懒洋洋地躺在他的床上；挠神的耳后让他 uncontrollable giggles，打破了他的冷静。

<a href="https://x.com/migrok293703/status/2057586735597375803"><img src="https://supabase.cuty.ai/storage/v1/object/public/pub-resource/image/awesome/8abc06c20b93-cover.webp" alt="阿努比斯的拜访：怕痒的神" width="640" /></a>

<a href="https://supabase.cuty.ai/storage/v1/object/public/pub-resource/video/awesome/8abc06c20b93.mp4"><img src="https://img.shields.io/badge/%E2%96%B6%20%E8%A7%82%E7%9C%8B%E8%A7%86%E9%A2%91-FF0000?style=for-the-badge&logoColor=white" alt="观看视频" /></a>

**提示词：**

```text
现代中国3D动画风格。场景1：我们跟随一个普通的年轻人下班回家。他走进家，打开卧室的门，看到雄伟的豺狼神阿努比斯懒洋洋地靠在床上，一只手肘撑着身子，一只手托着头，另一只手随意地放在腰间，懒散而随意地看着他。阿努比斯打了个哈欠，对年轻人说：“凡人，你真慢。”场景2：年轻人坐在阿努比斯旁边，阿努比斯好奇地看着他。场景3：年轻人伸手轻轻地挠阿努比斯的耳后。阿努比斯立刻咯咯笑起来，耳朵微微颤动；他转过头试图躲避，但年轻人跟着他的动作继续挠。场景4：人类继续挠阿努比斯的耳后，阿努比斯咯咯笑着。在笑声中，阿努比斯轻轻地拍开人类的手以停止挠痒。笑过之后，阿努比斯双手叉腰，坐直身子，恢复之前那种懒散而严肃的表情，看着人类说：“够了，人类。”人类天真地微笑。阿努比斯肌肉发达，手臂和脖子上戴着戒指，还有耳环。他的声音低沉而沙哑，符合神祇的形象。阿努比斯非常怕痒。对话用英语进行。
```

**来源：** [@migrok293703](https://x.com/migrok293703) · [查看原帖](https://x.com/migrok293703/status/2057586735597375803)

---

### 17. 中世纪骑士与巨狼

**描述：** 在阳光明媚的森林中，盔甲骑士与巨大的狼进行特写电影战斗，野兽践踏、咬住并将士兵抛向空中，伴随着倒下的树木和尘埃。

<a href="https://x.com/Artsvisiongb/status/2057580247885721690"><img src="https://supabase.cuty.ai/storage/v1/object/public/pub-resource/image/awesome/3eaa764f0dd9-cover.webp" alt="中世纪骑士与巨狼" width="640" /></a>

<a href="https://supabase.cuty.ai/storage/v1/object/public/pub-resource/video/awesome/3eaa764f0dd9.mp4"><img src="https://img.shields.io/badge/%E2%96%B6%20%E8%A7%82%E7%9C%8B%E8%A7%86%E9%A2%91-FF0000?style=for-the-badge&logoColor=white" alt="观看视频" /></a>

**提示词：**

```text
相机在晃动，特写动态中世纪战斗，骑士们攻击巨大的狼，狼践踏、咬住并将骑士抛向空中，镜头跟随飞翔的骑士，然后回到狼身上，躲避、格挡，军队作战，树木倒下，飞扬的碎片，尘埃颗粒，阳光透过树叶和树木，超现实主义，电影感，照片级真实，超现实电影感，超现实主义，电影感，照片级真实，超现实电影感，4k，8k，复杂细节，详细，HDR，清晰，体积光，准确且详细，蒸汽朋克，Rob Liefeld，虚幻引擎5，Octane渲染，柔和色彩
```

**来源：** [@Artsvisiongb](https://x.com/Artsvisiongb) · [查看原帖](https://x.com/Artsvisiongb/status/2057580247885721690)

---

### 18. 潜水器追逐：深渊捕食者逃脱

**描述：** 一艘高科技研究潜水器在生物发光的深海峡谷中逃离，追逐它的是一只巨大的史前捕食者，整个过程采用一个不间断的电影镜头，以垂直向上的逃脱结束。

<a href="https://x.com/IqraSaifiii/status/2057556032457678880"><img src="https://supabase.cuty.ai/storage/v1/object/public/pub-resource/image/awesome/a46357b24e35-cover.webp" alt="潜水器追逐：深渊捕食者逃脱" width="640" /></a>

<a href="https://supabase.cuty.ai/storage/v1/object/public/pub-resource/video/awesome/a46357b24e35.mp4"><img src="https://img.shields.io/badge/%E2%96%B6%20%E8%A7%82%E7%9C%8B%E8%A7%86%E9%A2%91-FF0000?style=for-the-badge&logoColor=white" alt="观看视频" /></a>

**提示词：**

```text
超现实主义大片电影风格的15秒动作序列，采用真实的连续镜头，没有剪辑、没有变形、没有场景转换。一艘高科技研究潜水器在狭窄的生物发光水下峡谷中机动，同时被一只巨大的史前捕食者追逐，在阴暗的深海中。镜头开始时是对静谧、发光的深渊的宽广全景。当捕食者袭来时，镜头迅速向前推进，潜入一个狭窄的跟踪镜头，沿着岩石峡谷壁滑行，捕捉到潜水器推进器激起的气泡和碎片。它围绕着船体旋转，移动到通过强化玻璃看到的飞行员惊慌失措的面孔的特写，然后穿过外部灯光，揭示出从后方逼近的巨大牙齿。镜头以急剧向上的倾斜结束，跟踪潜水器向闪烁的表面光线发射，险些逃脱闭合的巨口。
```

**来源：** [@IqraSaifiii](https://x.com/IqraSaifiii) · [查看原帖](https://x.com/IqraSaifiii/status/2057556032457678880)

---

### 19. 信使的奔跑：三位泰坦相撞

**描述：** 一名信使在崩塌的沿海巨型城市中奔跑，风暴泰坦、熔岩巨人和海洋巨兽撕裂天际线，碰撞成一个高潮的多元素冲击波。

<a href="https://x.com/LudovicCreator/status/2057536938278572529"><img src="https://supabase.cuty.ai/storage/v1/object/public/pub-resource/image/awesome/3d2d5eb50777-cover.webp" alt="信使的奔跑：三位泰坦相撞" width="640" /></a>

<a href="https://supabase.cuty.ai/storage/v1/object/public/pub-resource/video/awesome/3d2d5eb50777.mp4"><img src="https://img.shields.io/badge/%E2%96%B6%20%E8%A7%82%E7%9C%8B%E8%A7%86%E9%A2%91-FF0000?style=for-the-badge&logoColor=white" alt="观看视频" /></a>

**提示词：**

```text
一名27岁的信使穿着破旧的仪式盔甲，在前两秒内冲过一座沿海巨型城市的桥梁，身后三股巨大的力量相撞：一只从天空降下的雷电与云朵交织的风暴泰坦，一只从城市核心喷发的熔岩巨人，以及一只从港口升起的海洋巨兽，瞬间撕裂天际线，雷电击碎摩天大楼，熔岩淹没街道，潮浪冲击整个区域，信使在崩塌的高速公路、被淹没的隧道、燃烧的广场和破碎的交通线路上奔跑，三种实体不断交锋——雷电击中熔融表面，产生爆炸性的蒸汽喷发，波浪与熔岩流碰撞，形成剧烈的蒸汽爆炸，冲击波在一切中涟漪，迫使她跨越缝隙，穿越碎片，穿梭于惊慌失措的人群中，整个建筑在层层毁灭中崩塌。

以超真实的多元素模拟渲染，体积云、火、水的相互作用、动态光照变化，摄像机锁定在无情的前进追逐中，突然宽广地展示三种力量的交汇，在高潮时，三种实体在一个点相撞，停顿了一个瞬间，然后释放出巨大的多元素冲击波，充满整个画面。
```

**来源：** [@LudovicCreator](https://x.com/LudovicCreator) · [查看原帖](https://x.com/LudovicCreator/status/2057536938278572529)

---

### 20. 生物发光深渊：深海沉船潜水

**描述：** 一位未来派深海潜水员在发光的生物发光深渊中滑行，周围是水母、海葵和银色鱼群，最终发现了一艘被体积光环绕的古老沉船。

<a href="https://x.com/john_my07/status/2057486242649133097"><img src="https://supabase.cuty.ai/storage/v1/object/public/pub-resource/image/awesome/8d78faf435f3-cover.webp" alt="生物发光深渊：深海沉船潜水" width="640" /></a>

<a href="https://supabase.cuty.ai/storage/v1/object/public/pub-resource/video/awesome/8d78faf435f3.mp4"><img src="https://img.shields.io/badge/%E2%96%B6%20%E8%A7%82%E7%9C%8B%E8%A7%86%E9%A2%91-FF0000?style=for-the-badge&logoColor=white" alt="观看视频" /></a>

**提示词：**

```text
在黑暗的钴蓝色海洋下，广阔的水下深渊无尽延伸，微弱的阳光透过细薄的闪烁光线洒落在 jagged seabed cliffs 和古老的珊瑚覆盖的遗迹上。发光的水母在水中静静漂浮，而微小的发光颗粒在水流中漂浮。远处，一位穿着流线型未来派潜水服的深海探险者稳稳地向前游去，周围海洋生物的柔和反射仅仅照亮了他。相机缓缓靠近，营造出一种身临其境的孤独与奇观的电影感。
潜水员优雅地穿过一个充满巨型海葵、摇曳的软珊瑚和在完美和谐中改变方向的银色鱼群的发光水下生态系统。温和的气泡轨迹向看不见的水面上升，水流自然地环绕着环境。来自隐藏在珊瑚礁中的生物发光生物的青绿色和翡翠色光线柔和地脉动着，而相机则流畅地跟随潜水员，展现出流畅的水下运动和真实的电影深度。
在海底附近，探险者发现了一艘巨大的古老沉船，静静地躺在漂浮沉积物和海洋生长物的层下。生锈的金属结构从黑暗中浮现，仿佛是另一个时代被遗忘的遗迹。潜水员缓缓伸出手去触摸那风化的表面，而悬浮的颗粒在过滤光线的光束中旋转。微弱的沉船光线的反射在潜水员的面罩上闪烁，相机轻柔地围绕他们旋转，强调了水下发现的宁静规模、神秘和敬畏。细腻的胶卷颗粒、水下镜头折射和体积光照营造出真实的电影氛围。
```

**来源：** [@john_my07](https://x.com/john_my07) · [查看原帖](https://x.com/john_my07/status/2057486242649133097)

---

### 21. 孤独的狙击手：荒原车队打击

**描述：** 一名专注的狙击手隐藏在废墟塔楼中，通过瞄准镜追踪车队，开出一枪精准的射击引发连锁爆炸，然后静静放下武器。

<a href="https://x.com/CharaspowerAI/status/2057468988620231046"><img src="https://supabase.cuty.ai/storage/v1/object/public/pub-resource/image/awesome/d4f78af28f8f-cover.webp" alt="孤独的狙击手：荒原车队打击" width="640" /></a>

<a href="https://supabase.cuty.ai/storage/v1/object/public/pub-resource/video/awesome/d4f78af28f8f.mp4"><img src="https://img.shields.io/badge/%E2%96%B6%20%E8%A7%82%E7%9C%8B%E8%A7%86%E9%A2%91-FF0000?style=for-the-badge&logoColor=white" alt="观看视频" /></a>

**提示词：**

```text
一名孤独的狙击手隐藏在一座废墟塔楼中，面容平静但紧张，眼睛锁定在瞄准镜上，呼吸缓慢而稳定
追踪着下方荒原中移动的车队，等待完美时机开火，精准的一击引发一连串巨大的爆炸
城市边缘，废弃的车辆，尘土飞扬，只有远处的发动机声打破寂静
慢慢推进到狙击手眼中的反射，过渡到瞄准镜视角追踪目标，微妙的相机抖动，然后突然开枪，快速拉近镜头跟随子弹，爆炸链点燃，最后车队完全被摧毁，狙击手默默放下武器，镜头拉回到空旷的地方
```

**来源：** [@CharaspowerAI](https://x.com/CharaspowerAI) · [查看原帖](https://x.com/CharaspowerAI/status/2057468988620231046)

---

### 22. 从小马驹到冠军：马匹训练预告片

**描述：** 一部感人的电影预告片，讲述一位年轻女性在日出马厩中抚养一只小马驹的故事，随着季节的变化共同训练，直到他们成长为冠军赛马搭档。

<a href="https://x.com/heyfatema/status/2057401743114383831"><img src="https://supabase.cuty.ai/storage/v1/object/public/pub-resource/image/awesome/665da84f45e8-cover.webp" alt="从小马驹到冠军：马匹训练预告片" width="640" /></a>

<a href="https://supabase.cuty.ai/storage/v1/object/public/pub-resource/video/awesome/665da84f45e8.mp4"><img src="https://img.shields.io/badge/%E2%96%B6%20%E8%A7%82%E7%9C%8B%E8%A7%86%E9%A2%91-FF0000?style=for-the-badge&logoColor=white" alt="观看视频" /></a>

**提示词：**

```text
电影感情感马匹训练预告片，讲述一位年轻女性与她的小马驹共同成长为赛马冠军的故事。以日出时分的宁静乡村马厩开始，女性温柔地与一只在金色干草上的小马驹相遇。慢
```

**来源：** [@heyfatema](https://x.com/heyfatema) · [查看原帖](https://x.com/heyfatema/status/2057401743114383831)

---

### 23. NOIR ATLAS：奢华香水广告

**描述：** 一个黑暗、高档的15秒电影广告，宣传NOIR ATLAS男士香水，展示一个黑色玻璃瓶配有金色细节，旋转的烟雾，慢动作揭示，以及情绪化的夜间城市灯光。

<a href="https://x.com/maarcoofdezz/status/2057371189207584943"><img src="https://supabase.cuty.ai/storage/v1/object/public/pub-resource/image/awesome/1dd876bc6770-cover.webp" alt="NOIR ATLAS：奢华香水广告" width="640" /></a>

<a href="https://supabase.cuty.ai/storage/v1/object/public/pub-resource/video/awesome/1dd876bc6770.mp4"><img src="https://img.shields.io/badge/%E2%96%B6%20%E8%A7%82%E7%9C%8B%E8%A7%86%E9%A2%91-FF0000?style=for-the-badge&logoColor=white" alt="观看视频" /></a>

**提示词：**

```text
制作一个15秒的逼真奢华广告，宣传NOIR ATLAS男士香水。黑暗的电影美学。黑色玻璃瓶配有金色细节。神秘、大胆和高档的氛围。慢动作镜头。烟雾效果。夜晚的城市灯光。
```

**来源：** [@maarcoofdezz](https://x.com/maarcoofdezz) · [查看原帖](https://x.com/maarcoofdezz/status/2057371189207584943)

---

### 24. 选角局出口：戴面具的动漫文员

**描述：** 一位动漫选角局接待员戴着古老面具走向出口门，将面具印章放在黄铜读取器上，然后穿过木门走入黄昏的夕阳中。

<a href="https://x.com/Toshi_nyaruo_AI/status/2057371056063553628"><img src="https://supabase.cuty.ai/storage/v1/object/public/pub-resource/image/awesome/f1d87e5b1060-cover.webp" alt="选角局出口：戴面具的动漫文员" width="640" /></a>

<a href="https://supabase.cuty.ai/storage/v1/object/public/pub-resource/video/awesome/f1d87e5b1060.mp4"><img src="https://img.shields.io/badge/%E2%96%B6%20%E8%A7%82%E7%9C%8B%E8%A7%86%E9%A2%91-FF0000?style=for-the-badge&logoColor=white" alt="观看视频" /></a>

**提示词：**

```text
[REFERENCE]
日本全彩动漫，无字幕，无背景音乐，高绘制数量，24帧每秒。
@出口门黄昏背景14_ExitGate.png（精确环境锁定）

@主角美织：Miori_CharSheet.png（精确角色锁定）

[GLOBAL]
- 行政城市，19世纪末古典建筑
- 选角局出口门区域（黄昏）
- 灰色石材，黄铜硬件，深色木材，大理石地板
- 温暖的电灯，黄昏的光线
- MS风格（适中/咸味），行政，文书

[AUDIO]
无对话，无唇部动作
环境音：远处的黄昏街道声音，电灯嗡嗡声
音效在[3.5s]：单一尖锐金属铃声（印章读取声音）
音效在[9.0s]：沉重的门开启吱吱声

[CHARACTER]
美织：
- 25岁女性
- 选角局接待员制服（白色-米色立领衬衫，深灰色裙子，米色领巾，腰间权威带）
- 全脸古老面具（古董叶子色，青铜，磨损印章，比现代面具大一号）
- 双手轻轻叠放在前面

[TIMELINE]
[0.0-2.5s]
中景跟踪镜头从后方
美织从后方走向后面的门区域
黄铜地板带延伸向门口
相机从低位跟随美织的背部

[2.5-4.5s]
慢速推进细节
相机向前移动，靠近一个印章机（腰高的黄铜装饰机器）
美织的手和头从右侧进入
特写在机器顶部的读取部分

[4.5-6.5s]
中近景
美织在机器前停下
将古老面具的额头印章按在读取器上
指示灯变为绿色（微弱光芒）
金属“叮”的声音

[6.5-9.0s]
中景跟踪镜头
相机水平移动，捕捉穿过门的瞬间
美织在门的隔板之间通过
运动是从左到右（或从前景到背景）

[9.0-11.5s]
宽景镜头看向门口
相机拉回，显示后面的沉重木出口门
门安静地打开，温暖的黄昏光线照射进来

[11.5-14.0s]
内部低角度
美织的背影消失在夕阳光中
前景是昏暗的室内，背景是黄昏街道
美织的轮廓被夕阳光线勾勒

[CONSISTENCY]
美织的精确角色锁定
整个镜头的精确环境锁定
单一连续空间 - 无场景转换
温暖的电灯光线室内，温暖的夕阳光线透过门口
```

**来源：** [@Toshi_nyaruo_AI](https://x.com/Toshi_nyaruo_AI) · [查看原帖](https://x.com/Toshi_nyaruo_AI/status/2057371056063553628)

---

### 25. 诗歌朗读：结束握手

**描述：** 一场诗歌朗读会结束，穿黑衬衫的朗读者与穿红卫衣的参与者握手，通过频繁的快速剪辑和动态镜头角度戏剧性地捕捉，包括 sweeping high-angle landscape views.

<a href="https://x.com/koheii/status/2057366338075779578"><img src="https://supabase.cuty.ai/storage/v1/object/public/pub-resource/image/awesome/6b1a96d0a8e6-cover.webp" alt="诗歌朗读：结束握手" width="640" /></a>

<a href="https://supabase.cuty.ai/storage/v1/object/public/pub-resource/video/awesome/6b1a96d0a8e6.mp4"><img src="https://img.shields.io/badge/%E2%96%B6%20%E8%A7%82%E7%9C%8B%E8%A7%86%E9%A2%91-FF0000?style=for-the-badge&logoColor=white" alt="观看视频" /></a>

**提示词：**

```text
@Image1 一场诗歌朗读会即将结束；一位穿黑衬衫的朗读者与一位穿红卫衣的参与者握手。场景通过频繁的剪辑和动态的镜头角度戏剧性地呈现，包括高角度的全景视图。
```

**来源：** [@koheii](https://x.com/koheii) · [查看原帖](https://x.com/koheii/status/2057366338075779578)

---

### 26. 河马攻击：手电筒视角船上混乱

**描述：** 手电筒视角捕捉到一只巨大的河马在夜间向小船猛扑，伴随着尖叫声、掉落的灯光、旋转的光束混乱，以及以一次沉重的水花结束的突然黑暗。

<a href="https://x.com/rahulnanda86/status/2057209986548421005"><img src="https://supabase.cuty.ai/storage/v1/object/public/pub-resource/image/awesome/57222ca01b8c-cover.webp" alt="河马攻击：手电筒视角船上混乱" width="640" /></a>

<a href="https://supabase.cuty.ai/storage/v1/object/public/pub-resource/video/awesome/57222ca01b8c.mp4"><img src="https://img.shields.io/badge/%E2%96%B6%20%E8%A7%82%E7%9C%8B%E8%A7%86%E9%A2%91-FF0000?style=for-the-badge&logoColor=white" alt="观看视频" /></a>

**提示词：**

```text
0秒–2秒（钩子 — 面对面）

POV手电筒已经锁定在一只巨大的河马脸旁边的小船上。

太近了。

眼睛反射出强烈的光。

水从它的嘴里滴落。

有人尖叫：
 “后退！后退！后退！”

河马瞬间向前猛扑 — 下颚填满画面。
相机剧烈抖动。

2秒–5秒

相机侧翻进了船里。

手电筒掉落 — 旋转的光束混乱。

光闪烁：

金属栏杆

水溅入

有人滑倒

尖叫声重叠：
 “快！快！”
船剧烈摇晃。
5秒–8秒（混乱 — 无法控制）

相机再次抓住手电筒 — 颤抖的光束。
指向水面 —

那里什么都没有。

只有涟漪。

安静了半秒钟。

沉重的呼吸。

8秒–11秒（第二次接近震惊）

光束向右摆动 —

河马已经再次出现，比之前更近。

嘴巴张开。

有人在相机旁边尖叫：
 “就在这里！”

水花四溅，向前冲来。

光线因水花而闪烁。

11秒–14秒（混乱高峰）

相机被向后撞击 — 半个身子悬在船外。

手电筒光束现在低角度照射水面。

我们看到：
翻腾的水

部分头部

什么都不清晰

声音传来：
水花声 + 尖叫声 + 木头击打水面声

14秒–15秒（高潮）

手电筒闪烁了一次…

然后熄灭。

完全黑暗。

最后一次沉重的水花声就在相机旁边。
切换。
关键视觉钩子

河马的脸已经在第一帧的手电筒光束中 — 没有搜索，没有铺垫 — 立即攻击。
```

**来源：** [@rahulnanda86](https://x.com/rahulnanda86) · [查看原帖](https://x.com/rahulnanda86/status/2057209986548421005)

---

### 27. 吸血鬼Draev：阴影闪击战斗

**描述：** Draev，一个白发红眼的吸血鬼，从阴影中冲出，将一个黑帮分子撞向墙壁，同时旋转踢向另一个吸血鬼，进行残酷的近身武术。

<a href="https://x.com/Cortex__Visual/status/2057169968660103528"><img src="https://supabase.cuty.ai/storage/v1/object/public/pub-resource/image/awesome/cf9612e598f2-cover.webp" alt="吸血鬼Draev：阴影闪击战斗" width="640" /></a>

<a href="https://supabase.cuty.ai/storage/v1/object/public/pub-resource/video/awesome/cf9612e598f2.mp4"><img src="https://img.shields.io/badge/%E2%96%B6%20%E8%A7%82%E7%9C%8B%E8%A7%86%E9%A2%91-FF0000?style=for-the-badge&logoColor=white" alt="观看视频" /></a>

**提示词：**

```text
高速动作镜头。从阴影中，白发红眼的DRAEV模糊地冲入画面。他用左手将说话的黑帮分子撞向墙壁，紧握着他的喉咙，身体化为黑烟。同时，DRAEV旋转并踢向第二个吸血鬼的胸口，将他猛烈地扔向混凝土块。快速的甩镜头，强烈的运动模糊，暴力流畅的武术动作。没有音乐，没有开场声音。
```

**来源：** [@Cortex__Visual](https://x.com/Cortex__Visual) · [查看原帖](https://x.com/Cortex__Visual/status/2057169968660103528)

---

### 28. 卧底特工：奢华酒店枪法舞蹈

**描述：** 一名受伤的卧底特工在霓虹灯照亮的奢华酒店走廊中进行流畅的枪法舞蹈，砸碎玻璃墙，进行近距离射击，最后独自站在燃烧的残骸中。

<a href="https://x.com/CharaspowerAI/status/2057106600817557875"><img src="https://supabase.cuty.ai/storage/v1/object/public/pub-resource/image/awesome/75d543f2cc4b-cover.webp" alt="卧底特工：奢华酒店枪法舞蹈" width="640" /></a>

<a href="https://supabase.cuty.ai/storage/v1/object/public/pub-resource/video/awesome/75d543f2cc4b.mp4"><img src="https://img.shields.io/badge/%E2%96%B6%20%E8%A7%82%E7%9C%8B%E8%A7%86%E9%A2%91-FF0000?style=for-the-badge&logoColor=white" alt="观看视频" /></a>

**提示词：**

```text
一名孤独的卧底特工穿着黑色战术服，脸上有淤伤，眼神专注而强烈，呼吸急促，紧握着一把颤抖的手枪
缓慢走过奢华酒店的走廊，敌人从每个房间涌出，瞬间转入残酷的近战，流畅的枪法舞蹈，砸碎玻璃墙，进行近距离射击，同时身后爆炸声轰鸣
霓虹灯照亮的奢华酒店内部，破碎的镜子，闪烁的灯光，烟雾和碎片覆盖地面
从后方缓慢推进的电影镜头开始，微妙的手持紧张感，突然快速切换到第一声枪响，持续的跟踪镜头穿梭于战斗中，撞击时的快速变焦，慢动作玻璃爆炸时的环绕镜头，枪口闪光照亮走廊，碎片和火花涌入镜头，最后特工独自站在被毁坏的走廊中，喷淋系统在燃烧的残骸上洒下水，镜头缓缓拉远，宁静取代混乱
```

**来源：** [@CharaspowerAI](https://x.com/CharaspowerAI) · [查看原帖](https://x.com/CharaspowerAI/status/2057106600817557875)

---

### 29. Móguǐ家族：英雄的复仇预告片

**描述：** 一位以复仇为驱动的女英雄开始了她穿越火焰和黑暗的旅程，追捕屠杀了她家庭的可怕Móguǐ家族，面对致命的战士和她自己的恐惧。

<a href="https://x.com/Elevatestudio3/status/2057090370803273904"><img src="https://supabase.cuty.ai/storage/v1/object/public/pub-resource/image/awesome/02223aa2b8a7-cover.webp" alt="Móguǐ家族：英雄的复仇预告片" width="640" /></a>

<a href="https://supabase.cuty.ai/storage/v1/object/public/pub-resource/video/awesome/02223aa2b8a7.mp4"><img src="https://img.shields.io/badge/%E2%96%B6%20%E8%A7%82%E7%9C%8B%E8%A7%86%E9%A2%91-FF0000?style=for-the-badge&logoColor=white" alt="观看视频" /></a>

**提示词：**

```text
在一个被火焰、背叛和黑暗吞噬的世界里，一位英雄开始了她对可怕的Móguǐ家族复仇的旅程，他们摧毁了她的家庭，屠杀了她的人民。在痛苦的指引下，复仇的燃料驱动着她，她必须面对致命的战士和自己的恐惧，以为逝去的人们重新夺回和平。
```

**来源：** [@Elevatestudio3](https://x.com/Elevatestudio3) · [查看原帖](https://x.com/Elevatestudio3/status/2057090370803273904)

---

### 30. 扣篮：狗队对猫队篮球赛

**描述：** 一场高能量的篮球比赛，狗队和猫队对抗，主角接到传球，通过动态多角度镜头运球过人，最后以强力扣篮结束。

<a href="https://x.com/ai_animer/status/2057089104521924777"><img src="https://supabase.cuty.ai/storage/v1/object/public/pub-resource/image/awesome/772857f9a93e-cover.webp" alt="扣篮：狗队对猫队篮球赛" width="640" /></a>

<a href="https://supabase.cuty.ai/storage/v1/object/public/pub-resource/video/awesome/772857f9a93e.mp4"><img src="https://img.shields.io/badge/%E2%96%B6%20%E8%A7%82%E7%9C%8B%E8%A7%86%E9%A2%91-FF0000?style=for-the-badge&logoColor=white" alt="观看视频" /></a>

**提示词：**

```text
一场篮球比赛。[图像 1] 从队友那里接到传球。从中圈开始运球。绕过一个防守者，然后是另一个，最后以扣篮结束。多镜头。多样的摄影工作。镜头大小和角度。有效的照明。球队名称是狗队，对手是猫队。耀眼的体育场灯光。看台上座无虚席。有效的冲击画面。紧迫感和紧张感。
```

**来源：** [@ai_animer](https://x.com/ai_animer) · [查看原帖](https://x.com/ai_animer/status/2057089104521924777)

---

### 31. 北极熊VR：切换镜头揭示

**描述：** 一位手持剑的女性在冰冻的冰面上与一只巨大的北极熊搏斗，随后无缝的切换镜头揭示这是一场VR体验，她在客厅中摘下头盔。

<a href="https://x.com/itsphotogptai/status/2057039315331690930"><img src="https://supabase.cuty.ai/storage/v1/object/public/pub-resource/image/awesome/758e195d461f-cover.webp" alt="北极熊VR：切换镜头揭示" width="640" /></a>

<a href="https://supabase.cuty.ai/storage/v1/object/public/pub-resource/video/awesome/758e195d461f.mp4"><img src="https://img.shields.io/badge/%E2%96%B6%20%E8%A7%82%E7%9C%8B%E8%A7%86%E9%A2%91-FF0000?style=for-the-badge&logoColor=white" alt="观看视频" /></a>

**提示词：**

```text
主题：一位手持剑的女性穿着风化的毛皮和皮革，奋力与一只巨大的北极熊搏斗，采用绝望的双手生存动作。随后同一位女性在家中穿着宽松的室内服装，VR头盔在切换镜头后才出现，并在一个清晰的动作中被摘下。
环境：在强烈的日光下的冰冻荒野，风将雪吹过蓝白色的冰面，然后通过精确的视觉匹配到达一个朴素的居住空间。冬季的刺眼光线和可见的呼吸让位于柔和的杂乱、室内日光和微弱的游戏光辉。
情绪：生动的生存紧张感在不打破物理连续性的情况下转化为扎根的现实。
色彩逻辑：自然主义电影胶卷模拟

时间线：
0:00-0:07：一个不间断的手持镜头，广角镜头逐渐收缩为中景，女性在冰面上后退，而北极熊在飞舞的雪中冲出。相机与跳跃保持在眼平线旁，28mm转为35mm，稍微不稳定且足够接近，使两个身体都显得沉重且可读。北极熊迅速逼近，而她则扎稳脚跟，后仰，并保持刀刃在两者之间。音效：（呼啸的风，靴子磨擦冰面，低沉的动物咆哮，布料拉扯，刀刃切割空气，雪的刮擦）。刺眼的冬日阳光侧面照亮冰面，投射出锐利的蓝色阴影。
0:07-0:11：同样的不间断镜头，没有切换，紧缩为正面特写，北极熊冲入最后几寸，爪子靠近她的肩膀，嘴巴填满画面边缘。在攻击的正中间，一个男人的声音呼喊，Karla...然后更尖锐地，KARLA。她疲惫地回应，随着这个反应，世界进入慢动作。雪花几乎静止，北极熊停在攻击中，只有她以正常速度继续移动，相机围绕她的脸旋转。无聊而非害怕，她放下剑，双手平滑地向太阳穴靠近，做出中断的手势。在冰冻的世界中没有头盔、面罩或设备可见。保持连续直到切换镜头，保持相同的面部大小、手的高度、头的角度、镜头距离和顺时针漂移。音效：（布料拉扯接近撞击，男人的声音呼喊Karla...KARLA，她疲惫的回应，然后拉长的风声渐渐消失）。刺眼的冬日阳光照射着她脸周围减缓的雪。
0:11-0:15：切换镜头。特写到中景。无缝的中间运动过渡，她上升的双手穿过相同的屏幕位置，冰冻的特写变为同样构图和顺时针漂移的家居内部。动作持续不断，现在VR头盔首次清晰地固定在她的眼睛上。她握住两侧，将其完全摘下，镜头转为中景，她将头盔放在额头上，走进一个穿着宽松家居服的小客厅。手持镜头继续旋转，揭示沙发边缘、散落的毯子和寒冷的窗光，随着她的姿势显得轻微的不悦。她转向声音，向上翻白眼，说道：这是什么。
```

**来源：** [@itsphotogptai](https://x.com/itsphotogptai) · [查看原帖](https://x.com/itsphotogptai/status/2057039315331690930)

---

### 32. Summer Club Pogmosa 热带海滩广告

**描述：** 一位棕发女性穿着飘逸的花裙子，在热带海滩场景中享受冰镇的Summer Club Pogmosa罐子，从打开罐子到金色时刻的祝酒。

<a href="https://x.com/aaliya_va/status/2057012397710213407"><img src="https://supabase.cuty.ai/storage/v1/object/public/pub-resource/image/awesome/86efc72ec141-cover.webp" alt="Summer Club Pogmosa 热带海滩广告" width="640" /></a>

<a href="https://supabase.cuty.ai/storage/v1/object/public/pub-resource/video/awesome/86efc72ec141.mp4"><img src="https://img.shields.io/badge/%E2%96%B6%20%E8%A7%82%E7%9C%8B%E8%A7%86%E9%A2%91-FF0000?style=for-the-badge&logoColor=white" alt="观看视频" /></a>

**提示词：**

```text
制作一个15秒的电影级奢华饮品广告，整个场景中都出现同一位女性。

一位美丽的年轻女性，长长的波浪状棕色头发，穿着轻盈的花卉长裙，站在热带海滩上。她手持并饮用一罐冰镇的Summer Club Pogmosa，罐子上有明显的冷凝水珠。明亮的热带阳光，优质的生活方式美学，真实的摄影，自然的动作，奢华饮品广告风格。

场景1（0-2秒）– 到达
宽幅电影镜头。一位女性沿着木质海滩小道走向一片原始的热带海滩，手里提着一个编织的海滩包。棕榈树在微风中轻轻摇曳。镜头跟随她的身后。

场景2（2-4秒）– 发现
中景镜头。她坐在海岸边，打开海滩包，拿出一罐冰镇的Summer Club。冷凝水珠在阳光下闪闪发光。她自然地微笑。
场景3（4-6秒）– 打开与清爽
特写产品镜头。她的手慢慢地打开罐子。清脆的开启声。细小的水珠闪烁。慢动作细节镜头。
场景4（6-8秒）– 第一口
特写肖像。她在看向海洋时，喝了一口清爽的饮品。微风轻轻吹动她的头发和裙子。温暖的阳光照亮她的脸庞。
场景5（8-10秒）– 海滩漫步
全身跟踪镜头。她赤脚沿着海岸线走，手里拿着罐子。海浪在她身旁涌来。裙子在海风中优美地飘动。
场景6（10-12秒）– 夏日祝酒
中景镜头。她微笑着将罐子举向镜头，仿佛在祝酒。海洋和棕榈树在背景中柔和模糊。
场景7（12-15秒）– 日落结尾
宽幅电影日落镜头。女性坐在海滩毯子上，观看太阳在海洋上落下。Summer Club罐子在她身旁。镜头缓慢拉远，展现金色的海滩风景。
视觉风格
超现实商业摄影
奢华饮品广告
热带天堂场景
黄金时段的光线
电影级镜头运动
浅景深
自然肤色
场景之间的平滑过渡
优质品牌美学
高端时尚与生活方式广告
4K HDR质量
24帧每秒的电影效果
柔和的镜头光晕
鲜艳的夏季色彩
结束画面：
冰镇的Summer Club Pogmosa罐子在海滩上，背景是海浪。
文本覆盖：
"Summer Club"
"在任何地方品味夏天"
奢华饮品广告以标志揭示和日落光辉结束。
```

**来源：** [@aaliya_va](https://x.com/aaliya_va) · [查看原帖](https://x.com/aaliya_va/status/2057012397710213407)

---

### 33. 人类 vs AI 机器人：科幻搏斗

**描述：** 一名人类战士在高科技设施中与一台强大的类人AI机器人战斗，交换冲击波拳击，火花四溅的金属碰撞，以及慢动作终结技，呈现大片科幻风格。

<a href="https://x.com/Itswsm105f/status/2056967677994795446"><img src="https://supabase.cuty.ai/storage/v1/object/public/pub-resource/image/awesome/1184c145832b-cover.webp" alt="人类 vs AI 机器人：科幻搏斗" width="640" /></a>

<a href="https://supabase.cuty.ai/storage/v1/object/public/pub-resource/video/awesome/1184c145832b.mp4"><img src="https://img.shields.io/badge/%E2%96%B6%20%E8%A7%82%E7%9C%8B%E8%A7%86%E9%A2%91-FF0000?style=for-the-badge&logoColor=white" alt="观看视频" /></a>

**提示词：**

```text
一名人类战士在高科技设施中与一台强大的类人AI机器人战斗，金属碰撞产生火花，强力拳击引发冲击波，动态镜头角度，慢动作终结技，强烈的灯光闪烁，电影特效，大片科幻战斗场景，超真实，4K
```

**来源：** [@Itswsm105f](https://x.com/Itswsm105f) · [查看原帖](https://x.com/Itswsm105f/status/2056967677994795446)

---


## 📄 许可证

本仓库中的策展、分类、说明和代码采用 [**CC BY 4.0**](https://creativecommons.org/licenses/by/4.0/) 协议。每条提示词的知识产权归原作者所有，本仓库出于教育目的、在署名前提下以合理使用方式收录。

---

## 💜 致谢

站在巨人的肩膀上：

- 🎬 每一位被内联署名的提示词作者 —— 正因为你们愿意公开分享，这个仓库才得以存在。
- 🧠 [ByteDance Seed](https://seed.bytedance.com/) 团队，他们打造了 Seedance 2.0。
- 💚 [Awesome](https://github.com/sindresorhus/awesome) 社区，是这一形式的灵感来源。
