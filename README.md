# HTML Mark

> **Click-to-annotate overlay for HTML prototypes.** Drop coral-gradient pins on any element, write feedback inline, copy as Markdown / Plain / JSON.

![status](https://img.shields.io/badge/status-stable-success) ![type](https://img.shields.io/badge/type-skill-blue) ![style](https://img.shields.io/badge/style-glassmorphism-orange)

---

## What it does

Design review usually goes one of two ways:
1. **Screenshots + numbered red circles in Figma** — slow, fragmented, hard to ship.
2. **"On the third card from the left, the price font is too small…"** — verbose, lossy, easy to miss.

HTML Mark collapses both into a single workflow:

> **Click → write what's wrong → press Enter → copy to clipboard → paste into Notion / Linear / Lark.**

The output is structured Markdown you can drop straight into any review tool.

```markdown
**1.** Change "95+" to "92"
   <sub>div.metric-num · "95+" · `div.metric-num`</sub>

**2.** This label should be red as a warning state
   <sub>div.metric-label · "飞轮数据回流" · `div.metric-label`</sub>
```

---

## How to use

### In Claude Code (recommended)

Once installed, just ask:

```
给这个 HTML 加上 html-mark
```

or in English:

```
Add mark mode to /path/to/prototype.html
```

Claude will inject the runtime as a `<script>` block before `</body>`, leaving the HTML self-contained.

### Manual install

```bash
# Inline copy into an HTML file (recommended for prototypes you'll email)
cat ~/.claude/skills/html-mark/html-mark.js
# then paste it inside <script>…</script> before </body>

# Or reference as external script (recommended for multi-page projects)
<script src="./html-mark.js"></script>
```

### Bookmarklet (any web page)

Generate a self-contained bookmarklet that works on any URL:

```bash
echo "javascript:$(python3 -c "
import urllib.parse
js = open('$HOME/.claude/skills/html-mark/html-mark.js').read()
print(urllib.parse.quote(js, safe=''))
")"
```

Save the output as a browser bookmark — click it on any page to enter mark mode.

---

## Keyboard shortcuts

| Key | Action |
|---|---|
| `M` | Toggle mark mode |
| `Esc` | Exit mark mode / close note popup |
| `Backspace` | Delete last pin (when not typing) |
| `Enter` | Save note |
| `Shift+Enter` | New line in note |

---

## Visual style

- **Toggle**: dark glass pill (top-right). ON state shows a glowing coral-gradient dot + honey-colored text.
- **Pin**: 22px coral-gradient orb (`#ff8d6b → #ffaf7a → #ffc890`) with white border + soft glow. Wears a coral dot once it has a note.
- **Note popup**: real glassmorphism (`backdrop-filter: blur(24px) saturate(160%)`) with a gradient highlight line on top. Drops in next to the pin.
- **Panel**: glass with gradient top accent, draggable, collapsible to a single-row badge.
- **Toast**: dark glass capsule, bottom center, fades after 2s.

All UI uses `.mm-*` class prefixes — guaranteed not to collide with your target page's CSS.

---

## Custom labels

Pin labels are inferred from `id` / `aria-label` / button text / heading level. For semantically unclear elements (e.g. a generic `<div>` representing a card), add:

```html
<div class="card" data-mm-label="Plan card: Mini">…</div>
```

The pin label will use `data-mm-label` verbatim, making the copied output much easier to read.

---

## Export formats

In the panel footer, pick the export format that fits your downstream tool:

| Format | Best for |
|---|---|
| **Markdown** (default) | Notion, Linear, GitHub issues, Lark docs |
| **Plain** | Slack / chat, quick text dumps |
| **JSON** | Hand-off to developers, programmatic processing |

---

## Why glassmorphism?

The skill is invoked across many target pages — light, dark, neutral, brand-heavy. A neutral chrome would either disappear on busy pages or feel out of place on premium designs. Glass with a warm coral accent:

- Stays legible on any background (the blur + saturate carries enough contrast)
- Feels native to high-end product UIs (Vision Pro / Stripe / Linear vocabulary)
- Coral palette is warm but professional — won't clash with brand colors

If you prefer a different accent palette, fork and swap the `linear-gradient(135deg, #ff8d6b 0%, #ffaf7a 55%, #ffc890 100%)` value across the CSS — it's the only color token used for accents.

---

## Files

```
html-mark/
├── SKILL.md           # ClawHub metadata + invocation guide
├── README.md          # This file
├── html-mark.js       # Self-contained runtime (~600 lines, single file)
├── examples/
│   ├── basic.md       # Scenario A: inject into one HTML
│   └── advanced.md    # Scenario C: build a bookmarklet
└── tests/
    └── test.md        # Manual smoke test checklist
```

---

## Versions

- **1.0.0** (2026-05-18) — Glass + coral redesign with inline note popups, keyboard shortcuts, draggable panel, MD/Plain/JSON export. First public release on ClawHub.

---

## License

MIT. Take it, fork it, ship it.
