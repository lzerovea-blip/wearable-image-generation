# 健康年龄配色 Demo

2026 年 12 月 1 日制作。三组静态图采用同一版式和示例读数，分别用于比较银杏青、夜间靛紫和晨光琥珀在手机详情页及圆表摘要页上的效果。每组目录中的 `final.png` 是带色卡的双端对照图，`手机.png` 和 `圆表.png` 是单端导出。

## 原型与数据

数据来自 11 月 28 日的 [运动健康洞察与手表健康年龄](../20261128-洞察与健康年龄/运动健康洞察与手表健康年龄.html)。参考了同日的 [双端预览](../20261128-苹果风格健康洞察/健康年龄双端预览.jpg)。本次将原型中的本周评估和历史年龄差放在同一张手机详情图。数据日期跟随原型。健康年龄 32.5 岁，实际年龄 31.7 岁，两者相差 +0.8 岁。完整度 67% 只用于对应的进度条或圆环。12 周前至本周的 13 个周界点取自底稿的 `past` 数组，依次为 1.40、1.32、1.38、1.19、1.25、1.12、1.04、1.10、0.95、0.90、0.94、0.85、0.80 岁。年龄差缩小 0.6 岁。

## 工具与制作

临时检出 [UI UX Pro Max 免费版](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill/tree/8dcc92c1970fa40d204dcdcce42bda9862371501)，在本地用其 `scripts/search.py` 运行 `health tracking mobile dashboard --design-system`。配色专项查询 `healthcare medical teal`、`sleep tracker dark` 和 `habit tracker amber` 分别命中 Medical Clinic / Healthcare App、Sleep Tracker、Habit Tracker。图表查询 `trend over time` 命中 Line Chart。保留三种配色色相，为手机与圆表分别调整背景、字色和曲线亮度。字体采用项目内的 HarmonyOS Sans SC Regular、Medium、Bold。

ImageGen 生成银杏、丝带和晨光三幅无字配图。图内的文本、数字、进度与趋势图在本地使用实际字库、示例数组和浏览器排版导出。独立圆表使用项目脚本 `scripts/mask_round_screen_alpha.py --mode inscribed-circle` 裁出透明圆形。双端对照图为 1516 × 1500，手机为 720 × 1220，圆表为 466 × 466。

## 静态验收

对照项目 [手机规范](../../references/phone-health-app-design-constraints.md) 和 [穿戴规范](../../references/wearable-ux-guidelines.md)，以手机 360 vp 宽、圆表直径 233 vp 进行浏览器排版检查。在浏览器读取已用字体，抽检中文标题、年龄数字和脚注均命中 HarmonyOS Sans SC。手机业务文字最小 12 vp，圆表最小 13 vp。逐个检测腕上文字边界，矩形顶点到圆弧的最小距离约 19 vp，并检查左右 26 vp、顶部 20 vp、底部 6 vp 的内边距。三张腕上 PNG 四角 alpha 值均为 0，中心为 255。验收覆盖静态出图。

| 方案 | 手机文字最低对比度 | 圆表文字最低对比度 | 手机曲线与卡片对比度 |
|---|---:|---:|---:|
| 银杏青 | 5.47∶1 | 10.92∶1 | 5.01∶1 |
| 夜间靛紫 | 9.18∶1 | 9.63∶1 | 7.39∶1 |
| 晨光琥珀 | 5.95∶1 | 10.38∶1 | 5.14∶1 |

三组图均已目视核对。界面用语包括健康年龄、本周评估、实际年龄、比实际年龄大 0.8 岁、数据完整度、年龄差趋势、过去 12 周、健康年龄与实际年龄之差（岁）、12 周前、6 周前、本周、过去 12 周，年龄差缩小了 0.6 岁、本页展示示例评估数据。方案标题、日期、设备标签、色名和色号一并核对。

## 配图生成提示词

### teal

Generative visual component for a premium health-age mobile app, a SQUARE nearly edge-to-edge cyanotype botanical print of a SINGLE sculptural ginkgo fan leaf with long slender stem curling downward-left. Created with finely engraved, widely spaced parallel fanning linework and a few soft solid tonal masses like a specimen plate; scientific editorial illustration, distinctive soft double lobes, fresh and quietly expressive. Deep petrol teal ink #12676C and a second turquoise wash #57BFAF on uniformly light mist-mint paper #E1F4EF. One isolated centered subject filling 80% of frame, delicate paper texture only within ink, paper background is flat and homogeneous to the very edges, ample clear margin, no border, no printed labels, no stamps, absolutely no text, letters, digits, logos, badges, page mockup, or shadows. Orthographic, crisp, masterful graphic art. All UI data typography will be added separately with real HarmonyOS Sans.

### violet

SQUARE hero image component for a modern dark-mode wearable health age report. On a perfectly uniform solid night indigo #191D38 background, a single sculptural open loop of soft violet and periwinkle filament, composed of dozens of individually readable hairline parallel lines. Like an elegant oscillograph or swept silk ribbon curling into one asymmetric open torus with a twist, conveying biological rhythms. A crisp refined editorial generative artwork with a clearly defined organic silhouette, dimensionality through overlapping linework ONLY. Use flat lilac #B7AEFF, periwinkle #8586F2 and dusty blue, NO neon, glow, lens flare, stars, glass, framing or heavy gradients. Isolated subject centered, thoughtfully cropped nowhere, open space at outer 10%, full bleed dark solid edges, elegant and restrained. No words, letters, digits, diagram markings, axes, watermarks, cards, page mockups or typography whatsoever; designed for subsequent UI typesetting in HarmonyOS Sans.

### amber

A SQUARE gouache and block-print editorial illustration for a warm, refined daily health report. A small sunrise rendered as an amber disk emerging over three gently rolling ochre and umber hills, fields marked by a handful of curved parallel contour cuts. Make the abstract landscape an isolated, softly irregular oval vignette floating like a woodblock printed seal, all on uniform cream #F9EED6. Sunrise framed by the lines of the land; striking composition graphic enough to read at thumbnail scale, warm marigold #E8A533, apricot and dark auburn #9A5421. Japanese-modern printmaking on tinted untextured stock, sparse and uplifting. Not photoreal, no frame, no metallic textures, no borders, no human figures, no shadows. Keep solid cream margin all around, no letters, digits, symbols, characters, logos, or labels of any kind; this is a single health age interface illustration before typesetting in HarmonyOS Sans.
