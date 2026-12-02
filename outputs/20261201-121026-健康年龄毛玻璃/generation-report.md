# 健康年龄毛玻璃对比

2026 年 12 月 1 日。健康年龄示例为 32.5 岁，实际年龄为 31.7 岁，数据完整度为 67%。沿用 [上一轮靛紫原型](../20261201-120220-健康年龄配色/夜间靛紫/final.png) 的示例与过去 12 周年龄差曲线。中文和数字使用项目内的 HarmonyOS Sans SC。手机主卡尝试三种玻璃材质，互动页中的圆表摘要复用上一轮透明 PNG。

## 文件

- [离线材质 Demo](健康年龄毛玻璃.html) 支持三档切换、拖动或用方向键移动底图。
- [三版对照图](final.png) 为 2388 × 1532 PNG。
- [清透细框](清透细框.png)、[柔雾玻璃](柔雾玻璃.png)、[厚磨砂](厚磨砂.png) 均为 720 × 1208 PNG。

## 材质与制作

在 UI UX Pro Max 免费版提交 `8dcc92c` 上执行 `python3 scripts/search.py glassmorphism --domain style -n 1`，命中激活的 Glassmorphism 条目。中、高档采用条目的 10–20 px 模糊范围。清透版将模糊减到 1 px，以便对照裸眼可见的细线。三版边框宽度均为 1 px。文字背后有相同的靛色遮罩。

| 版本 | 背景模糊 | 白色底层不透明度 | 浅色描边不透明度 | 玻璃卡文字最低对比度，三处位置抽测 |
|---|---:|---:|---:|---:|
| 清透细框 | 1 px | 8% | 42% | 5.40∶1 |
| 柔雾玻璃 | 12 px | 15% | 28% | 5.81∶1 |
| 厚磨砂 | 20 px | 25% | 20% | 5.28∶1 |

背景由 ImageGen 生成，原图 1536 × 1024。导出后的 WebP、字库子集、圆表图、曲线数据和样式均内嵌在 HTML。玻璃层使用浏览器实际的 backdrop-filter，数据放在其前景。圆表遵循[穿戴规范](../../references/wearable-ux-guidelines.md)，手机排版遵循[手机规范](../../references/phone-health-app-design-constraints.md)。

## 验证

在离线桌面 Chrome 逐档确认滤镜参数、背景移动与键盘操作；在 320、390、768 CSS px 视口检查横向溢出。检查数字、说明、图表标题、脚注的实际字库均为 HarmonyOS Sans SC。将文字临时隐藏后，对照真实渲染的底色，在默认位置和左右端点各取一张截图，按各文字矩形内最亮像素计算白字对比度。首轮的亮纹降低了局部对比度，加入统一遮罩后完成表中复测。目视核对三版数字、单位、日期、数据完整度、趋势标题、坐标、年龄差缩小 0.6 岁以及示例数据脚注。验证环境为浏览器。

## 主视觉提示词

Generate a polished single background artwork for the hero zone of a dark wearable health app. Wide landscape 3:2, full bleed. Macro generative graphic sculpture from ultrafine parallel etched periwinkle lines following a folded crescent ribbon, on a very dark muted midnight indigo base #11152B. The ribbon folds in two broad crossing waves and a loop, rising from lower left to mid-right and curling downward at right edge; it spills beyond the edges of the artboard. Make it occupy the central and right 70% of the frame. The band has a solid saturated ultramarine / blue-violet underside and a wide desaturated mauve periwinkle face; half of the surface consists of clearly separated bright lavender contour stripes alternating with dark lines, making it possible to see a frosted pane blur those lines. One modest but distinct cool sky blue band. Deep indigo low-detail negative space at the upper left. Want broad zones of color that stay legible when blurred and crisp parallel stripes that read cleanly when not blurred. Modern scientific instrument typography-free key visual. No dots, neon, starfield, particles, shadows of objects, bloom, rainbow, type, logos, numerals, UI windows, diagram axes, glass panes or cards. Actual data, Chinese HarmonyOS typography and the glass material are separate engineering layers.
