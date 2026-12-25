# 拾物集 SHIWU · UI 复刻提示词（可直接粘贴给 AI）

> 用法：把下面「提示词正文」整段复制给 AI，替换掉 `{{商品数据}}` 等占位即可。这套提示词来自一个已上线的个人售卖器物站（3 页：商品展示 / 商品详情 / 购物袋），所有数值都取自真实代码，不是示意值。

---

## 提示词正文

你是一名前端 UI 设计师 + 前端工程师。请为一个**个人售卖器物 / 手作小物**的网站，设计并实现一套可直接运行的前端页面（HTML + CSS + 原生 JS，无框架、无构建步骤），包含三个页面：`index.html`（商品展示）、`product.html`（商品详情）、`cart.html`（购物袋），共用 `assets/style.css`、`assets/data.js`、`assets/app.js`。

视觉参考 https://www.ciyundata.com/ 的**版式语言**：思源黑体系字族、单一实色强调、浅灰底、1px 极细边界、大留白 + 字重对比。**只借它的排版气质，不要照抄它的浅蓝渐变 banner。**

### 一、整体视觉风格与设计语言

- 关键词：**克制的科技感、纸面感、编辑排版感**。像一份排版精良的产品目录，而不是电商大促页。
- 层次**只靠 1%–3% 的微对比色阶**区分，不靠边框、不靠阴影堆叠、不靠渐变。
- 全站**禁止**：蓝紫渐变、`backdrop-filter` 毛玻璃、纯黑 `#000`、粗黑边框（≥2px 实线）、大面积彩色块、发光霓虹。
- 允许的"科技感"手段只有三种：极细网格底纹（64px 网格 + 径向遮罩淡出）、角标 tick 细线（14px 的 L 形 1px 角线）、单色强调点（5–7px 圆点 + 呼吸光环）。
- 所有分隔线一律 `1px solid var(--hair)` 或 `box-shadow: inset 0 0 0 1px var(--hair)`，**不用 `border` 画卡片边框**（避免圆角处出现双线）。
- 阴影是"双层叠加、柔而不脏"：一层 1–3px 的贴地影 + 一层大范围负扩散的悬浮影，见下方令牌。

### 二、字体与字号层级

**字族**
```css
font-family: "Noto Sans SC","Source Han Sans SC","PingFang SC","HarmonyOS Sans SC","Microsoft YaHei",system-ui,sans-serif;
/* 数字与拉丁：Montserrat（300..700 可变字重） */
```
通过 Google Fonts 引入 `Montserrat:wght@300..700` 与 `Noto Sans SC:wght@300..700`。

**正文基准**：`15px / line-height 1.72 / letter-spacing .01em`，`-webkit-font-smoothing: antialiased`。

**层级表**（字号用 `clamp()` 做流体缩放，不要写死断点跳变）

| 角色 | 字号 | 行高 | 字距 | 字重 |
|---|---|---|---|---|
| Display 主标题 | `clamp(34px,5.2vw,62px)` | 1.14 | -.028em | `--w-strong` |
| H2 区块标题 | `clamp(23px,2.6vw,32px)` | 1.28 | -.02em | `--w-semi` |
| H3 | 17px | 1.4 | -.01em | `--w-semi` |
| 详情页 H1 | `clamp(26px,3vw,38px)` | 1.24 | -.026em | `--w-strong` |
| Lede 导语 | `clamp(14px,1.15vw,16px)` | 1.85 | — | `--w-body`，色 `--ink-3` |
| 卡片名 | 14px | 1.45 | -.005em | `--w-med` |
| 正文小字 | 12.5–13.5px | 1.85–1.9 | — | `--w-body` |
| Eyebrow 眉标 | 11px | — | **.22em** | `--w-med`，大写 |
| 极小注脚 | 10.5–11.5px | — | .04–.06em | `--w-body`，色 `--ink-4` |
| 价格（大） | 32px | — | -.03em | `--w-semi`，Montserrat |
| 价格（卡） | 15px | — | — | `--w-semi`，Montserrat |
| 统计数字 | 23px | — | -.02em | `--w-semi`，Montserrat |

**硬性要求**
- 所有数字（价格、数量、计时器、评分、统计）必须 `font-variant-numeric: tabular-nums; font-feature-settings:"tnum" 1,"lnum" 1;` 并切到 Montserrat。
- 行内小图标：`width:1em;height:1em;vertical-align:-0.125em`（**下移 1/8 字高**），`stroke:currentColor;fill:none;stroke-width:1.7;stroke-linecap:round;stroke-linejoin:round`。这是让图标与中文视觉中心对齐的关键，不要用 `vertical-align: middle`。
- 中文标点挤压、孤字保护见「四、排版防抖动」。

### 三、配色与色阶（含暗色模式）

**亮色令牌**
```css
:root{
  color-scheme: light;
  /* 墨色：最深 #12161c，全程无纯黑 */
  --ink-1:#12161c; --ink-2:#39434f; --ink-3:#6a7480; --ink-4:#98a1ac;
  /* 表面色阶：相邻层仅差 1.8%–2.6% */
  --surface-0:#f5f6f8;  /* 页面底 */
  --surface-1:#fafbfc;  /* 卡片   +2.0% */
  --surface-2:#ffffff;  /* 抬升层 +1.8% */
  --surface-3:#f0f2f5;  /* 凹陷层 -2.4% */
  --surface-4:#e9ecf1;  /* 深凹陷 -2.6% */
  /* 分隔：1px 半透明，三档递进 */
  --hair:rgba(18,22,28,.07); --hair-2:rgba(18,22,28,.11); --hair-3:rgba(18,22,28,.16);
  /* 强调：单色实色，无渐变 */
  --accent:#0b52d8; --accent-soft:#e8eefa; --accent-ink:#0a3fa6; --warm:#a8703c;
  /* 字重档位（亮色基准） */
  --w-body:400; --w-med:500; --w-semi:600; --w-strong:700;
  /* 阴影：双层叠加 */
  --sh-1:0 1px 2px rgba(18,22,28,.04), 0 6px 16px -12px rgba(18,22,28,.16);
  --sh-2:0 2px 4px rgba(18,22,28,.04), 0 18px 40px -24px rgba(18,22,28,.28);
  --sh-3:0 3px 6px rgba(18,22,28,.05), 0 32px 64px -28px rgba(18,22,28,.34);
  /* 缓动 */
  --ease:cubic-bezier(.22,1,.36,1);
  --ease-soft:cubic-bezier(.4,0,.2,1);
  --ease-pop:cubic-bezier(.34,1.72,.46,1); /* Q 弹专用 */
  --head-h:66px;
}
```

**暗色令牌**（挂在 `:root[data-theme="dark"]`，用 `data-theme` 属性而非 class，方便 JS 切换）
```css
:root[data-theme="dark"]{
  color-scheme: dark;
  --ink-1:#e8ebf0; --ink-2:#c2c8d2; --ink-3:#8d96a3; --ink-4:#6a7380;
  --surface-0:#11141a; --surface-1:#151a21; /* +2.1% */
  --surface-2:#1a1f27; /* +2.0% */ --surface-3:#0d1015; /* -2.4% */ --surface-4:#090b0f;
  --hair:rgba(232,235,240,.08); --hair-2:rgba(232,235,240,.12); --hair-3:rgba(232,235,240,.18);
  --accent:#6e9bf5; --accent-soft:#1a2537; --accent-ink:#a8c2fb;
  /* 关键：字重整体下调一档，抵消黑底白字的光晕膨胀 */
  --w-body:350; --w-med:440; --w-semi:540; --w-strong:620;
  --sh-1:0 1px 2px rgba(0,0,0,.30), 0 8px 20px -14px rgba(0,0,0,.60);
  --sh-2:0 2px 6px rgba(0,0,0,.34), 0 22px 46px -26px rgba(0,0,0,.72);
  --sh-3:0 3px 8px rgba(0,0,0,.38), 0 38px 70px -30px rgba(0,0,0,.80);
}
```

**暗色模式三条铁律**
1. 字重必须降一档（400→350 / 500→440 / 600→540 / 700→620），否则黑底白字会"发胖"刺眼。
2. 切换时给 `font-weight` 一个 0.5s 过渡：切换瞬间给 `body` 加 `.weight-shift`，规则 `body.weight-shift, body.weight-shift *{transition:font-weight .5s var(--ease-soft) !important}`，520ms 后移除。让"变细"被感知成舒缓而不是闪跳。
3. 暗色下主按钮文字要反过来用深色（`#0d1220`），因为 `--accent` 变亮了；亮色下主按钮文字用 `#fbfcff`。

**强调色使用纪律**：`--accent` 只出现在 5 处 —— 主按钮、选中态/激活态、数字角标、焦点环、toast 进度条。其余一律用墨色与表面色阶。**不要**给标题上色、不要给卡片加彩色底。

**输入框聚焦（规范 1 的核心）**：不用亮线，用"加深双环 + 温润咬合"
```css
.search:focus-within{
  background:var(--surface-2);
  box-shadow:
    inset 0 0 0 1px var(--hair-2),                                  /* 内环加深 */
    0 0 0 3px color-mix(in srgb, var(--accent) 10%, transparent),   /* 外环极淡 */
    0 10px 22px -18px rgba(18,22,28,.5);                            /* 咬合投影 */
}
```
`select:focus`、`input:focus` 同理。`focus-visible` 用 `0 0 0 2px var(--surface-0), 0 0 0 4px var(--accent-soft), inset 0 0 0 1px var(--accent)`。

### 四、间距、圆角、边框规范

**圆角阶梯**：`--r-xs:8px; --r-sm:12px; --r-md:16px; --r-lg:22px; --r-xl:30px;`
- 按钮 12px（小按钮 10px，大按钮 13px）；输入框/搜索框 11px；chip 10px；卡片 22px；大容器/图集 30px；缩略图 12px；头像 50%。
- **嵌套圆角要减**：卡片内图片 `border-radius: calc(var(--r-lg) - 8px)`，图集内框 `calc(var(--r-xl) - 10px)`，避免内外圆角不平行。

**间距**
- 容器：`max-width:1260px`，左右 `padding: clamp(18px,4vw,52px)`（令牌 `--gutter`）。
- 区块：`.section{padding: clamp(52px,7vw,96px) 0}`，紧凑版 `clamp(30px,4vw,52px)`。
- 网格间距：`clamp(14px,1.6vw,22px)`；卡片内边距 10px；卡片文字区 `13px 5px 6px`。
- 顶栏高 66px（≤720px 降为 60px），sticky 定位；详情页图集与购物袋摘要用 `position:sticky; top: calc(var(--head-h) + 20px)`。
- 节奏原则：**大留白 + 小字号 + 强字重对比**。宁可空，不要挤。

**边框**：全站 0 条 `border` 卡片框。分隔用 `border-top/bottom: 1px solid var(--hair)` 或 `inset` 阴影。唯一例外是顶栏底边与页脚顶边。

### 五、关键动效

**1. 流式打字 · 水墨晕染（规范 3）**
每个字符包成独立 `<span class="ch">`，先急速高斯模糊再对焦清晰，相邻字错开 38ms：
```css
.stream .ch{
  display:inline-block; opacity:0; filter:blur(9px);
  transform:translateY(.12em) scale(.985);
  animation:inkIn 520ms var(--ease) forwards;
  animation-delay:calc(var(--i,0) * 38ms);
  will-change:filter,opacity,transform;
}
@keyframes inkIn{
  0%{opacity:0;filter:blur(9px);transform:translateY(.12em) scale(.985)}
  42%{opacity:.72;filter:blur(3.4px)}
  100%{opacity:1;filter:blur(0);transform:translateY(0) scale(1)}
}
```
- 空格用 `.ch--space{width:.34em}` 占位，否则空格会塌掉。
- 光标 `.caret`：2px 宽、`height:1em`、`vertical-align:-0.14em`、`steps(1)` 闪烁。
- JS 侧：`Array.from(text)` 拆字（**必须用 `Array.from` 而不是 `split('')`**，否则 emoji 与代理对会被拆坏），逐个设 `style.setProperty('--i', i)`；动画总时长 `chars.length * speed + 620` 后**解除 span 包裹、还原纯文本**，再跑一次孤字保护（否则 span 会干扰 `text-wrap` 与文本选择）。
- 多个流式块之间用 `idx * 90ms` 错开，形成段落节奏。
- `prefers-reduced-motion` 下直接 `opacity:1; filter:none; transform:none`。

**2. 拖拽入袋（规范 5 · 雷厉风行）**
- 用 Pointer Events（`pointerdown/move/up`），不用 HTML5 drag API。
- 位移阈值 4px 才起拖，避免误触。
- 跟随块 `.drag-ghost`：`position:fixed; left:0; top:0; transition:none !important; will-change:transform;`，移动时**直接写 `transform: translate3d(x,y,0)`**，不做任何缓动/弹簧 —— 1px 跟手。
- 源卡片加 `.is-dragging-src{opacity:.32}`。
- 命中停靠区 `.dock.is-over`：`background:var(--accent-soft)` + 外扩 4px 的淡环 + `translateY(-2px)`，**120ms 内完成吸附**，不晃动、不回弹。
- 松手后 ghost 才允许 `opacity .18s` 淡出并 `remove()`。

**3. Q 弹反馈（规范 5）**
点赞、复制成功、加购成功用 `--ease-pop`：
```css
.pop{animation:pop 420ms var(--ease-pop)}
@keyframes pop{
  0%{transform:scale(1)}
  32%{transform:scale(1.26) rotate(-4deg)}
  62%{transform:scale(.966) rotate(1deg)}
  100%{transform:scale(1) rotate(0)}
}
```
重放动画前要 `classList.remove('pop'); void el.offsetWidth; classList.add('pop')` 强制重排。

**4. Toast（规范 5 · 2.5 秒自动消失）**
- 底部居中固定，`pointer-events:none`，`z-index:500`。
- 入场 `toastIn .28s var(--ease-pop)`（`translateY(9px) scale(.96)` → 归位）。
- 底部 2px 进度条 `animation: drain 2500ms linear forwards`（`scaleX(1)→scaleX(0)`），**视觉上把"还剩多久"说清楚**。
- `setTimeout(2500)` 后加 `.is-out`（`toastOut .26s`），280ms 后 `remove()` —— 不占界面空间。
- 鼠标悬停暂停计时（`mouseenter` 清定时器，`mouseleave` 900ms 后继续）。

**5. 其他微动效**
- 卡片 hover：`translateY(-3px)` + 背景升到 `--surface-2` + 阴影升到 `--sh-2`，图片 `scale(1.055)` 用 `.9s var(--ease)`。
- 导航下划线：`::after` 1px 线，`scaleX(0)→1`，`transform-origin:left`，`.34s var(--ease)`。
- 进场：`[data-reveal]{opacity:0;transform:translateY(14px)}` → `.in` 归位，`.7s var(--ease)`，用 IntersectionObserver 触发。
- 跑马灯：`translate3d(0)→translate3d(-50%)`，34s linear infinite，hover 暂停。
- 折叠面板：`details/summary`，图标 `rotate(45deg)` 表示展开。
- 全局 `prefers-reduced-motion: reduce` 兜底：所有动画/过渡压到 `.001ms`。

### 六、排版防抖动（规范 4）

1. **等宽数字**：见「二」。所有会跳动的数字容器再加锁宽：
   - 通用 `.num-lock{display:inline-block;min-width:2ch;text-align:right}`，三位数 `.num-lock--3{min-width:3ch}`。
   - 思考计时器：秒位 `min-width:1.35em`，毫秒位 `min-width:2.1em`，`text-align:right`。
   - 购物袋角标 `min-width:19px`，点赞数 `min-width:1.2em`。
2. **思考框自适应撑开**：用 `grid-template-rows: 0fr → 1fr`，**不要用 JS 算高度、不要用 `max-height` 猜值**：
```css
.think__body{display:grid;grid-template-rows:0fr;transition:grid-template-rows .52s var(--ease)}
.think[data-open="true"] .think__body{grid-template-rows:1fr}
.think__inner{overflow:hidden;min-height:0}
```
3. **孤字保护（三层）**：
   - `body{text-wrap:pretty}`，`h1,h2,h3,h4,.lede{text-wrap:balance}`。
   - JS 兜底：对 `h1,h2,h3,h4,p,.card__name,.rev__text,.lede` 的**最后一个文本节点**，用正则 `/^(.*[\s\u00a0])(\S{1,2})$/` 把末 1–2 个字符包进 `<span class="nb">{white-space:nowrap}</span>`，让最后两字一起换行，杜绝单字成行。
   - 跳过含 `.stream / img / svg / br / input / button / a` 的元素；用 `dataset.nbDone` 防重复处理；文本长度 < 5 不处理。
4. 数字滚动（countUp）用 `requestAnimationFrame` + `easeOutCubic`，配合等宽数字，全程不抖。

### 七、页面结构与组件清单

**共用**
- 顶栏 `.head`（sticky）：品牌（中文名 + 大写英文小字 + 5px 强调圆点）、导航（3 项，`aria-current="page"`）、搜索框、主题切换按钮、购物袋 pill（图标 + 数量角标）。滚动后加 `.is-scrolled` 加深底边与投影。
- 页脚 `.foot`：4 列（品牌说明 1.6fr / 两列链接 / 订阅或说明 1.2fr），底部一行版权 + 演示声明。
- 全局：`#toast-zone`、`#dock`（拖拽停靠区，仅首页）、`[data-reveal]` 进场。

**index.html（商品展示）**
1. Hero：左文案（eyebrow → 流式主标题 → lede → 两个按钮 → 3 个统计数字），右展示卡（大图 + 角标 tick + 悬浮 chip 带呼吸点）。背景 64px 极细网格 + 径向遮罩。
2. 跑马灯条：4–6 条短句，`b` 强调数字。
3. 筛选栏：分类 chip（带数量，`aria-selected`）+ 排序 `select`。
4. 商品网格：4 列（1080→3 列，720→2 列，400→1 列）。卡片 = 图（1:1，hover 放大）+ 角标 + 右下角快捷加购按钮（hover 才出现）+ 名称/副标题/价格 + 底部评分与"加入"。
5. 三条承诺：3 列卡片，带 `01/02/03` 编号。
6. 工坊区：左文右引语（2 条 quote，一深一浅底），带 3 个 meta 数字。
7. 页脚。

**product.html（商品详情）**
1. 面包屑。
2. 两栏：左图集（sticky，主图 + 4 张缩略图，`aria-selected` 选中环，hover 放大镜裁切层），右信息（eyebrow → H1 → 副标题 → 价格行含划线价与"省 ¥x"标签 → 评分行 → 颜色/容量 swatch → 数量步进器 → 主/次按钮 → 三条保障 → 折叠面板：规格参数 / 已知不足 / 保养）。
3. 思考框 `.think`：头部（呼吸点 + 标题 + 等宽计时器），body 用 0fr→1fr 撑开，内含 3–4 条步骤（`01/02/03` 编号，当前步高亮）。
4. 评价区：3 列卡片（头像首字 + 昵称 + 时间 + 正文 + 底部点赞/复制），点赞走 Q 弹，复制走 toast。
5. 相关推荐：4 列网格（复用卡片）。
6. 页脚。

**cart.html（购物袋）**
1. 两栏 `1.55fr / .85fr`：左列表（表头 + 行：84px 图 / 名称+规格 / 单价 / 步进器 / 删除），右摘要（sticky：小计、运费、会员折扣、合计 26px、说明条、结算按钮）。
2. 空态：56px 圆角图标块 + 标题 + 说明 + 回首页按钮。
3. 页脚。

**组件清单（可复用类名）**：`.btn`（`--primary/--ghost/--sm/--block`）、`.icon-btn`、`.chip`、`.swatch`、`.qty`、`.card`、`.panel`（details）、`.think`、`.rev`、`.toast`、`.dock`、`.drag-ghost`、`.num`、`.num-lock`、`.nb`、`.ico`、`.eyebrow`、`.display`、`.h2`、`.h3`、`.lede`、`.muted`、`.tiny`、`.rule`。

### 八、响应式断点

| 断点 | 处理 |
|---|---|
| `≤1080px` | 商品网格 4→3 列；Hero 两栏→单栏（gap 34px，展示卡限宽 460px）；详情两栏→单栏，图集取消 sticky；评价 3→2 列；购物袋两栏→单栏，摘要取消 sticky；页脚 4→2 列；网格底纹透明度降到 .5 |
| `≤820px` | 隐藏主导航；搜索框 `flex:1; max-width:180px` |
| `≤720px` | `--head-h:60px`；网格 3→2 列，gap 11px，卡片 padding 8px、圆角 16px；评价 1 列；保障 1 列；购物袋行改为 3 列网格（图 64px，价格换行到第 2 列，步进器第 2 行，删除第 1 行第 3 列）；页脚 2 列；悬浮 chip 归位到 `left:0`；主按钮 `flex:1 1 100%`；toast 区 `bottom:84px; width:calc(100% - 28px)`；Display 降到 `clamp(30px,8vw,44px)` |
| `≤620px` | **隐藏搜索框**；购物袋 pill 只留图标与角标（隐藏文字），`gap:6px; padding:0 11px`；顶栏 gap 10px |
| `≤400px` | 商品网格 1 列 |

**断点顺序必须从大到小写**（1080 → 820 → 720 → 620 → 400），否则后面的规则会被前面的覆盖。**注意 620 与 720 的先后**：620 的规则要写在 720 之后才能生效。

### 九、实现时踩过的坑（务必避开）

1. **移动端顶栏搜索框被压扁**：`width:min(240px,30vw)` 在 390px 下只剩 53px，输入框几乎不可用。解法：≤620px 直接 `display:none`，把空间让给品牌与购物袋。
2. **相关推荐区行内 4 列覆盖响应式**：给 `.grid--rel` 写了 `grid-template-columns:repeat(4,1fr)` 却没配媒体查询，导致 390px 下横向溢出 46px。**任何自定义网格都必须自带全套断点**，或直接复用 `.grid`。
3. **`split('')` 拆字会拆坏 emoji / 生僻字**：必须 `Array.from(text)`。
4. **流式 span 会干扰 `text-wrap` 与文本选择**：动画结束后必须还原 `textContent` 并重跑孤字保护。
5. **`border` 画圆角卡片会出现双线**：一律用 `box-shadow: inset 0 0 0 1px var(--hair)`。
6. **暗色下主按钮文字对比度反转**：`--accent` 变亮后，白字会糊，要改成深色字。
7. **`font-weight` 过渡需要 `!important`**：否则会被各组件自己的 `transition` 覆盖，切换时字重会"跳"。
8. **`grid-template-rows: 0fr` 的折叠必须给内层 `min-height:0; overflow:hidden`**，否则撑不开也收不回。
9. **拖拽 ghost 若带 transition 会"拖泥带水"**：必须 `transition:none !important`，松手后才允许淡出。
10. **toast 定时器要能被 hover 取消**，否则用户还没读完就消失。
11. **`prefers-reduced-motion` 必须兜底**，否则前庭敏感用户会不适。
12. **`color-mix()` 用于淡环**（`color-mix(in srgb, var(--accent) 10%, transparent)`），比写死 rgba 更能跟随主题切换。

### 十、必须遵守的约束（交付前自查）

- [ ] 相邻表面色阶差 1%–3%，全站无 `#000`、无蓝紫渐变、无 `backdrop-filter`、无 ≥2px 实线边框。
- [ ] 暗色模式字重整体降一档，且切换有 0.5s 过渡。
- [ ] 流式动画逐字错峰（38ms），模糊 9px→0，行内图标 `vertical-align:-0.125em`。
- [ ] 所有数字等宽 + 锁宽；思考框用 0fr→1fr；有孤字保护（CSS + JS 双保险）。
- [ ] 拖拽零延迟（`transition:none` + 直接写 transform）；点赞/复制 Q 弹；toast 2.5s 自动消失并 `remove()`。
- [ ] 输入框聚焦是双环阴影，不是亮线。
- [ ] 三页共用一套令牌与组件，无重复样式。
- [ ] 375 / 390 / 768 / 1440 四个宽度下无横向溢出、无文字截断、无 JS 报错。
- [ ] 若含"提交订单"等未接后端的按钮，必须在页面上明确标注为演示，不得假装成功。

### 十一、内容与数据

- 商品数据集中在 `assets/data.js` 的 `window.SHOP.products`（8 件），字段：`id / name / sub / price / was / cat / badge / rating / reviews / img / colors / caps / specs / flaws / care`。**页面不写死商品信息**，全部从数据渲染，方便替换成真实货品。
- 购物袋存 `localStorage`（key 自定），结构 `[{key,id,qty,opt,extra}]`；`key` 由 `id + 规格` 拼成，保证同款不同规格分行。
- 文案语气：克制、具体、不喊口号。避免"爆款""限时抢购"这类词。
- 图片：1:1 方图，`object-fit:cover`，`loading="lazy"`（首屏主图除外）。

---

## 附：最小可用骨架（可直接起手）

```html
<!doctype html>
<html lang="zh-CN" data-theme="light">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width,initial-scale=1">
  <meta name="theme-color" content="#f5f6f8">
  <title>拾物集 SHIWU</title>
  <link rel="stylesheet" href="assets/style.css">
</head>
<body>
  <header class="head"><div class="head__in">…</div></header>
  <main>
    <section class="section"><div class="wrap">…</div></section>
  </main>
  <footer class="foot">…</footer>
  <div class="toast-zone" id="toast-zone"></div>
  <script src="assets/data.js"></script>
  <script src="assets/app.js"></script>
</body>
</html>
```

```js
// 主题切换（含字重过渡）
function applyTheme(t){
  document.documentElement.setAttribute('data-theme', t);
  document.querySelector('meta[name="theme-color"]')
    .setAttribute('content', t === 'dark' ? '#11141a' : '#f5f6f8');
}
// 切换时：root.classList.add('weight-shift'); setTimeout(()=>root.classList.remove('weight-shift'), 520);
```
