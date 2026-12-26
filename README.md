# chengbuwan-ui

给 AI 用的 UI 设计总纲。做网页、落地页、博客、面板、下载页之前先读它，定页面类型和审美，再动手写代码。一句话：克制打底，完成度收尾。页面是示范，不是说明书。

## 四种设计语言，不许混（v1.1.0）

| 页面 | 语言 | 长什么样 |
| --- | --- | --- |
| 产品页 / 落地页 / 下载页 | Apple 味 | 超大标题、极致留白、产品视觉占主导、灰阶加一个彩色、一屏一句话 |
| 文章页 / 博客 / 说明页 | 暖纸编辑风 | 暖纸底 `#faf6ef`、左对齐衬线大标题、发丝线、编号列表、钢蓝 `#2f5d8a` |
| 面板 / 后台 / 控制台 | MNBT 简单上手 + 珍珠玻璃 | 布局一眼懂、操作路径短、液态玻璃只用在控件上 |
| 官网 / 门户首页 | 粉彩柔光门户 | 暖桃粉→淡紫柔光底、倾斜漂浮功能卡、超大品牌字+橙句号、粉彩胶囊入口、液态玻璃可拖动滑动；克制不等于单调 |

混搭是常见死法：产品页套暖纸衬线会显得小气，文章页套居中大标题就是模板感。类型定错，后面全错。

## AI 味黑名单

出现任意两项，按 AI 套餐处理，直接重做：

- 极光渐变光晕背景、渐变标题字
- 胶囊徽章加卖点 chips 一排
- 六张 spotlight 卡片阵列
- 流光边框玻璃按钮、玻璃拟态面板堆叠
- 倾斜的手机框、3D 透视截图
- 全页元素排队 fade-up
- emoji 当 UI 图标或装饰（UI 内零 emoji）
- 「赋能 / 极致 / 沉浸式 / 重新定义」式文案
- 解释腔：把理念和原理写满页面

判断标准很简单：关掉所有动画截静态图，还高级，就是对的；关掉动画只剩空，就是特效在盖没内容。

## 怎么装

Muse：把 `chengbuwan-ui/` 目录放进 `~/workspace/custom-skills/`，或 `~/.muse/skills/`。Release 里的 `chengbuwan-ui.zip` 解压出来就是这个目录。

```bash
unzip chengbuwan-ui.zip -d ~/workspace/custom-skills/
```

其他 AI 工具：没有 skill 机制也没关系，把 [SKILL.md](SKILL.md) 全文作为规则或提示词喂进去，效果一样。`references/` 里的工艺原文按需再喂。

## 演示页

[demo.html](demo.html) 是单文件演示，38KB，无外部依赖，下载后浏览器直接打开。v1.1.0 起是门户首页演示：粉彩柔光、漂浮功能卡、粉彩胶囊入口、液态玻璃 Dock 可拖动滑动（跟手拉伸、松手弹性吸附），同款骨架已上线 www.chengbuwan.com。

## 工艺来源

细节数值来自拾物集 SHIWU，一个已上线的个人售卖器物站，取自真实代码，不是示意值：1%–3% 微对比色阶、hairline 分隔、双层柔影、嵌套圆角相减、暗色字重降一档、数字 tabular-nums 防抖、孤字保护。原文在 [references/shiwu-ui-prompt.md](references/shiwu-ui-prompt.md)，可直接粘贴给 AI 复刻。

SKILL.md 里还有液态玻璃规范与降级、Via 窄屏三档验收（320 / 360 / 390px）、旧 WebView 适配、文案纪律。

## 许可证

MITNC-1.0（MIT + NO CLAUDE），见 [LICENSE](LICENSE)。任何人可按 MIT 条款使用、修改、分发、商用，唯独 Anthropic 及其关联方、Claude 相关产品与爬虫、内部研究模型除外。

---

# chengbuwan-ui (English)

A UI design rulebook for AI agents. Read it before building any web page, landing page, blog, dashboard, or download page: pick the page type and the aesthetic first, then write code. In one line: restraint as the base, completeness as the finish. A page is a demonstration, not a manual.

## Four design languages, never mixed (v1.1.0)

| Page | Language | What it looks like |
| --- | --- | --- |
| Product / landing / download | Apple-style | Oversized headlines, extreme whitespace, product visual in charge, grayscale plus one accent color, one sentence per screen |
| Article / blog / docs | Warm-paper editorial | Warm paper `#faf6ef`, left-aligned serif headlines, hairlines, numbered lists, steel blue `#2f5d8a` |
| Dashboard / admin / console | MNBT simplicity + pearl glass | Layout readable at a glance, short action paths, liquid glass on controls only |
| Official site / portal home | Pastel-glow portal | Warm peach-to-lavender glow, tilted floating feature cards, oversized brand type with an orange full stop, pastel capsule entries, draggable liquid-glass controls; restraint is not monotony |

Mixing them is the usual failure: warm-paper serif on a product page reads small; centered hero type on an article reads like a template. Get the type wrong and everything after it is wrong.

## The AI-slop blacklist

Any two of these on one page means redo it:

- Aurora gradient glows, gradient headline text
- Pill badges plus a row of selling-point chips
- Six spotlight cards in a grid
- Animated conic-gradient glass buttons, glass-on-glass panels
- Tilted phone frames, 3D-perspective screenshots
- Every element fading up in a queue
- Emoji as UI icons or decoration (zero emoji in UI)
- Marketing filler copy
- Explanation voice: pages full of rationale instead of content

The test is simple: turn off all animation and screenshot it. Still looks premium, it is right. Nothing left but emptiness, effects were covering for missing content.

## Install

Muse: put the `chengbuwan-ui/` folder in `~/workspace/custom-skills/` or `~/.muse/skills/`. The `chengbuwan-ui.zip` in Releases unpacks to exactly that folder.

```bash
unzip chengbuwan-ui.zip -d ~/workspace/custom-skills/
```

Other AI tools: no skill mechanism needed. Feed the full text of [SKILL.md](SKILL.md) as rules or a prompt; it works the same. Feed `references/` only when you need the craft details.

## Demo

[demo.html](demo.html) is a single-file demo, 38KB, no external dependencies. Since v1.1.0 it is the portal-home demo: pastel glow, floating feature cards, pastel capsule entries, and a draggable liquid-glass dock (follows your finger, stretches, springs into place). The same skeleton runs live at www.chengbuwan.com.

## Where the craft numbers come from

The detail values come from SHIWU, a live personal storefront for handmade goods, measured from real code rather than invented: 1%–3% micro-contrast surface steps, hairline separators, two-layer soft shadows, nested corner radii, dark-mode font weights one step lighter, tabular-nums against layout jitter, orphan-character protection. The original prompt is in [references/shiwu-ui-prompt.md](references/shiwu-ui-prompt.md), ready to paste into an AI.

SKILL.md also covers liquid-glass rules and fallbacks, narrow-screen checks at 320 / 360 / 390px, legacy WebView support, and copy discipline.

## License

MITNC-1.0 (MIT + NO CLAUDE). See [LICENSE](LICENSE). MIT-style rights for everyone except Anthropic, its affiliates, Claude products/crawlers, and its internal research models.
