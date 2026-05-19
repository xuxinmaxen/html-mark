---
name: html-mark
version: 1.0.0
title: HTML Mark — Click-to-annotate overlay for HTML prototypes
description: Drop coral-gradient pins on any HTML page, write feedback in an inline glass note popup, copy out as Markdown / Plain / JSON for design review. Glass-morphism aesthetic, keyboard-friendly, self-contained single file.
author: xuxinmaxen
type: agent
category: productivity
invocation: /html-mark
tags:
  - design-review
  - annotation
  - html-prototype
  - glass-morphism
  - frontend-tooling
difficulty: beginner
claude_version: ">=2.0.0"
permissions:
  - read
  - write
examples:
  - input: "给这个 HTML 加上 html-mark 标注功能"
    output: "Inject html-mark.js as a <script> block before </body>. A glass toggle appears top-right; clicking any element drops a coral pin and opens an inline note popup."
  - input: "Generate a html-mark bookmarklet I can use on any web page"
    output: "Returns a base64-encoded self-contained bookmarklet (no external host required) that loads the full html-mark runtime into any page."
---

# HTML Mark — click-to-annotate overlay

## When to invoke

任何下面情况触发：
- 用户要给一个 HTML 原型（design mockup、Figma export、static prototype）加"标注/打点"能力
- 用户说"加 mark mode"、"评审打点"、"click annotate"、"annotation pins"
- 用户要做 review 流程：在原型上点点点 → 写下评审意见 → 复制 Markdown → 发给 PM/设计/开发
- 用户想要一个 bookmarklet，能在任意网页上打点

## 这个 skill 提供什么

一个 single-file 自包含脚本（`html-mark.js`），注入后会：
- 在页面右上角放一个**深色玻璃胶囊** toggle（`● Mark` / `● Marking`），ON 时灰 dot → 珊瑚渐变发光 dot + 蜜色文字
- 开启后，光标变 crosshair，点击任意元素 → 落一个 22px **珊瑚渐变球**（`#ff8d6b → #ffaf7a → #ffc890`），带 scale 弹入动画
- **落 pin 后立即在旁边弹一个玻璃 note popup**，textarea 输入"这里要改什么"（Enter 保存 / Esc 取消 / 点外面自动保存）。这是和评审场景的核心连接点
- 右下角浮一个 Annotations 玻璃面板（可拖拽、可折叠成单行徽章），列出所有 pin 的 note + 元素标签
- Hover panel item → 对应 pin 放大 + 目标元素加珊瑚 outline，便于对照
- 点击 panel item / 点 pin 都能重新打开 note popup 编辑
- "Copy all" 支持 **Markdown / Plain / JSON** 三种格式，把 note 当主体、元素描述作 meta：
  ```markdown
  **1.** 这里文案需要更短，不超过 8 个字
     <sub>Button · "Get Started Free" · `button.btn-primary`</sub>
  ```
- 键盘交互：`M` toggle、`Esc` 退出 / 关 popup、`Backspace` 删除最后一个 pin、`Enter` 保存 note、`Shift+Enter` 换行
- 单 pin 右上角珊瑚小圆点 = 已有备注；面板右上 `−` 折叠、`Clear` 清空、单 item hover 出 `×` 单删
- 有备注的 list item 左侧有珊瑚渐变色条作为视觉锚点

**视觉风格**：深色玻璃 toggle + 半透明白玻璃面板 + 珊瑚→桃→蜜的暖色渐变 accent。整体走 glassmorphism 高质感路线，与目标页面叠加时既醒目又不抢戏（特别适合品牌站、设计稿、米白 / 暖色调系页面）。

## 怎么用（按场景）

### 场景 A：单个 HTML 文件原型（最常见）

**默认动作：把整个脚本内联到目标 HTML 的 `</body>` 前**（保持 HTML 自包含，便于发给同事）。

```bash
cat ~/.claude/skills/html-mark/html-mark.js
```

然后用 Edit 把整个脚本包在 `<script>...</script>` 标签里，插入到目标 HTML 的 `</body>` 前。**不要做任何裁剪**——脚本已经全自包含（CSS 也在里面，DOM 自己注入，`.mm-*` 前缀隔离）。

### 场景 B：多个 HTML 共用 / 项目里已有 JS 资源管理

把 `html-mark.js` 拷到项目根目录或 assets 目录，在 HTML 里加：
```html
<script src="./html-mark.js"></script>
```
脚本会自动初始化。

### 场景 C：任意网页 / 没有源代码权限（bookmarklet）

如果用户说"我想在线上页面打点"，生成一个 base64 自包含 bookmarklet：

```bash
echo "javascript:$(python3 -c "
import urllib.parse
js = open('$HOME/.claude/skills/html-mark/html-mark.js').read()
print(urllib.parse.quote(js, safe=''))
")"
```

也可托管到 GitHub Pages / gist / Vercel，然后用引用版：
```javascript
javascript:(function(){if(window.__markModeLoaded)return;var s=document.createElement('script');s.src='https://YOUR_HOST/html-mark.js';document.head.appendChild(s);})();
```

## 可选：自定义 pin 标签

如果用户的 HTML 有无 id 无 class 的语义不明元素（比如 `.card` 里嵌一堆 div），让用户在该元素加 `data-mm-label="My Section"` 属性，pin 就会用这个 label。skill 已支持，不用改脚本。

## 不要做什么

- ❌ 不要重写脚本内容——已经在 `html-mark.js` 里调试好了，直接用
- ❌ 不要拆分 CSS 出来——脚本自己注入 `<style>`，已经全包了
- ❌ 不要把 toggle 按钮硬编码到目标 HTML 的菜单栏里——脚本自己以 `position: fixed` 浮动添加
- ❌ 不要试图把 panel 改成"side drawer"或换位置（除非用户明确要求）——右下浮窗已经是验证过的最佳位置

## 调用后的验证

让用户打开 HTML，确认：
1. 右上角看到深色玻璃胶囊 `● Mark`（灰 dot）
2. 点 toggle 或按 `M` → 变 `● Marking`（dot 是发光的珊瑚渐变，文字是蜜色），光标变 crosshair，右下角玻璃面板出现
3. 在页面任意位置点击 → 落一个珊瑚渐变 pin（带 scale 弹入），**同时旁边弹出玻璃 note popup**（textarea + 提示 `↵ save · ⇧↵ newline · Esc close`）
4. 输入备注 → 按 Enter → popup 关闭，pin 右上角出现珊瑚小光点（已有备注标识）
5. Hover panel 的某个 item → 对应 pin 放大、目标元素加珊瑚色 outline
6. Copy all（默认 Markdown）→ 弹深色玻璃 toast `✓ N annotations copied as MD`，剪贴板里是带 note 的 Markdown
7. 按 `Esc` 退出 mark mode；按 `Backspace`（mark mode 开启时）删除最后一个 pin
8. 拖拽 panel 顶部 → panel 跟随移动；点右上 `−` → 折叠成单行徽章

## 历史最佳实践

- **2026-05-17**: 第一次给 Deeplumen Shopify App 原型加 mark mode，让产品和顾问的 review 反馈从"截图 + 文字描述"变成"点点点 → 一键复制"，沟通效率提升明显。
- **2026-05-18 (大改版)**: 最大的体验断层是「pin 只记录 DOM 描述、没法写评审意见」——升级为**落 pin 立即弹 note popup**，把"我对这里有什么意见"作为一等公民。加键盘交互（M/Esc/Backspace/Enter）、panel 可拖拽可折叠、hover 高亮目标元素、Markdown/Plain/JSON 三种导出。
- **2026-05-18 (视觉升级)**: 风格从"编辑式克制"换成 **glassmorphism + 珊瑚渐变**。Toggle 反相成深色玻璃保证存在感，pin 改为珊瑚→桃→蜜的渐变光球，note popup / panel 用真毛玻璃（`backdrop-filter: blur + saturate`）。加 pin 弹入和 popup 缩放微动效。
- 一致性：所有 html-mark UI 都用 `.mm-*` 前缀的 class 名，不会和目标 HTML 已有 class 冲突。
