# Alice Android Landing — Design Tokens (current)

Источник: запушенный актуальный ленд  
`https://fovkotov.github.io/alice-android-assistant-landing/`  
файл: `index.html` (коммит с убранной кнопкой «в чат»).

Вторая версия: `/index-previous.html` — светлый сайдбар, те же motion/button-токены, другая палитра TOC.

---

## 1) CSS variables (`:root`)

| Token | Value |
| --- | --- |
| `--bg` | `#302b31` |
| `--text` | `rgba(48, 43, 49, 0.9)` |
| `--text-secondary` | `rgba(48, 43, 49, 0.72)` |
| `--text-tertiary` | `rgba(48, 43, 49, 0.48)` |
| `--accent` | `#7a55ff` |
| `--accent-hover` | `#6d4eeb` |
| `--accent-active` | `#5e41d1` |
| `--surface` | `#ffffff` |
| `--stroke-soft` | `rgba(122, 85, 255, 0.24)` |
| `--stroke-accent` | `rgba(255, 255, 255, 0.24)` |
| `--radius-xl` | `32px` |
| `--radius-l` | `28px` |
| `--ease-strong` | `cubic-bezier(0.16, 1, 0.3, 1)` |
| `--btn-ease` | `cubic-bezier(0.5, 0, 0.25, 1)` |
| `--layout-left` | `16px` |
| `--layout-top` | `32px` |
| `--layout-bottom` | `16px` |
| `--sidebar-frame-width` | `257px` |
| `--sidebar-list-width` | `225px` |
| `--layout-content-y` | `2px` |
| `--layout-content-width` | `1179px` |
| `--layout-content-gap` | `2px` |
| `--layout-col-left` | `520px` |
| `--layout-col-right` | `483px` |
| `--layout-col-gap` | `72px` |
| `--layout-section-top-padding` | `80px` |

---

## 2) Hardcoded colors (не в `:root`, но на ленде)

| Role | Value | Where |
| --- | --- | --- |
| Page / sidebar plane | `#302b31` | `body`, `.page::before` |
| Content cards | `#ffffff` | `.split`, `.smarter` |
| Auth overlay | `#fff` | `.auth-overlay` |
| Auth / hero title | `#302b31` | `.auth-title`, `.hero h1` |
| Section H2 | `#4b4750` | `.block-copy h2`, `.smarter-title`, `.persona h2` |
| Note text | `rgba(48, 43, 49, 0.38)` | `.block-copy .note` |
| Accordion surface | `rgba(48, 43, 49, 0.04)` | `.accordion-item` |
| Accordion body | `rgba(48, 43, 49, 0.64)` | `.accordion-content` |
| Accordion icon | `#2d8cff` | `.accordion-icon` |
| Close btn bg | `#fff` | `.close-btn` |
| Close btn border | `rgba(48, 43, 49, 0.12)` | `.close-btn` |
| Close btn icon | `rgba(48, 43, 49, 0.85)` | `.close-btn` |
| Close btn shadow | `0 8px 16px rgba(0, 0, 0, 0.06)` | `.close-btn` |
| Auth input border | `rgba(48, 43, 49, 0.2)` | `.auth-input` |
| Auth focus ring | `0 0 0 3px rgba(122, 85, 255, 0.14)` | `.auth-input:focus-visible` |
| Auth error | `#cf3b3b` | `.auth-error` |
| Button text | `#fff` | `.btn` |

---

## 3) TOC states (desktop sidebar)

| State | Color | Motion |
| --- | --- | --- |
| default | `rgba(255, 255, 255, 0.64)` | — |
| hover | `rgba(255, 255, 255, 0.9)` | `color 160ms linear` |
| pressed (`:active`) | `rgba(255, 255, 255, 0.74)` | same transition |
| active (scroll) | `rgba(255, 255, 255, 0.9)` | class `.is-active` |
| focus-visible | outline none, no fill | — |

Sidebar frame width (visual plane): `241px`, color `#302b31`.  
TOC CTA «в чат» на текущем ленде **удалена**.

---

## 4) Dot indicator

| Prop | Value |
| --- | --- |
| Size | `8 × 8` |
| Radius | `999px` |
| Fill | `var(--accent)` → `#7a55ff` |
| Stroke | `0.8px solid var(--stroke-accent)` |
| Home transform seed | `translate(172px, 14px)` |
| Reveal | `opacity 0 → 1`, `220ms var(--ease-strong)` |
| Hide (hero/home) | `opacity: 0` |
| First move delay after reveal | `220ms` |

---

## 5) Typography

### Fonts

- `YS Compact Upright` — `YS-Compact-Upright-VF.ttf`, weight `100–900`
- `YS Compressed` — `YSCompressed-Bold.ttf`, weight `700`
- Body fallback: `Inter, system-ui, -apple-system, Segoe UI, sans-serif`
- Display feature: `font-feature-settings: "ss01" 1` on compressed titles

### Text styles

| Style | Size / LH | Weight | Color |
| --- | --- | --- | --- |
| Hero date | `15 / 20` | 450 | `--text-tertiary` |
| Hero H1 | `56 / 50` | Compressed | `#302b31` |
| Hero body | `19 / 30` | 450 | `--text` |
| TOC item | `17 / 22` | 450 | by state |
| Button `.btn` | `21 / 24` | 450 | `#fff` |
| Block H2 | `38 / 40` | Compressed | `#4b4750` |
| Block p | `19 / 30` | 450 | `--text` |
| Note | `15–17 / 1.4` | 450 | `rgba(48,43,49,0.38)` |
| Accordion trigger | `19–21 / 1.26` | 450 | `--text` |
| Accordion content | `17–19 / 1.42` | 450 | `rgba(48,43,49,0.64)` |
| Auth title | `44 / 42` | Compressed | `#302b31` |
| Auth caption | `17 / 22` | 450 | `rgba(48,43,49,0.72)` |

---

## 6) Radii & geometry

| Token / use | Value |
| --- | --- |
| `--radius-xl` | `32px` (accordion item) |
| `--radius-l` | `28px` (primary `.btn`) |
| Section card | `34px` |
| Auth input | `20px` |
| Auth submit | `24px` |
| Close button | `20px` (`44 × 44`) |
| Dot | `999px` |

---

## 7) Layout

| Token / use | Value |
| --- | --- |
| Sidebar list | `225px` |
| Sidebar frame (CSS var) | `257px` |
| Visual left plane | `241px` |
| Logo | `186 × 56`, `margin-top: 16px` |
| TOC item pad | `8px 12px` |
| Content width | `1179px` |
| Content gap | `2px` |
| Card padding | `52px` |
| Card min-height | `624px` (`#assistant` → `684px`) |
| Columns | `520 / 483`, gap `72` |
| Section text top pad | `80px` |
| Hero copy width | `697px` |
| Hero section gap | `64px` |
| Hero top pad | `8px` |
| Button min-height | `62px` |
| Button pad | `18px 22px 20px` |

### Figma layout grid (from design sync)

- Count `24`, Stretch, Margin `16`, Gutter `12`

---

## 8) Motion principles — states

### Curves (from landing)

| Name | Value | Use |
| --- | --- | --- |
| `--ease-strong` | `cubic-bezier(0.16, 1, 0.3, 1)` | reveal, accordion icon |
| `--btn-ease` | `cubic-bezier(0.5, 0, 0.25, 1)` | button hover/press |
| `easeOutCubic` | `1 - (1 - t)^3` | TOC dot path |
| linear | — | TOC color only |

### Button states (`.btn`)

| State | Transform | Duration | Easing |
| --- | --- | --- | --- |
| default | `scale(1)` | — | — |
| hover | `scale(0.98)` | `300ms` | `--btn-ease` |
| pressed | `scale(0.92)` | `100ms` | `--btn-ease` |

`transform-origin: center center`, `will-change: transform`.

### TOC item states

| State | Color | Duration |
| --- | --- | --- |
| default → hover/active | color only | `160ms linear` |
| pressed | dimmer white | same |

No background fill on hover/active/focus.

### Dot motion states

| State | Behavior |
| --- | --- |
| hidden (home/hero) | `opacity: 0`, snapped to logo anchor |
| reveal | fade-in `220ms --ease-strong` |
| travel | quadratic Bezier arc via rAF |
| settle | snap to target, cancel previous rAF |

**Travel math**

- Path: `B(t) = (1-t)² P0 + 2(1-t)t C + t² P1`
- Control `C.x = midX`, `C.y = min(y0,y1) - arcLift`
- `arcLift = 0` if `distance < 12`, else `clamp(8…26, distance * 0.18)`
- `duration = clamp(280…520, distance * 1.6)`
- Align to label tail: `+4px` after last glyph, `yOffset +1`
- Align to non-home target (no label): `yOffset +6`
- Home anchor: `yOffset 0`

### Accordion

| State | Motion |
| --- | --- |
| icon closed → open | `rotate(0 → 45deg)`, `260ms --ease-strong` |

### Canon motion principles (Web UI Design Rules) applied here

1. **User actions < 300ms** — hover/press 100–300ms; TOC color 160ms.
2. **Ease-out on enter** — reveal / settle uses ease-out family (`--ease-strong`, `easeOutCubic`).
3. **One focus of motion** — only the TOC dot travels; content cards don’t animate on scroll.
4. **Press feedback via scale** — button shrinks on hover/press (landing uses `0.98 / 0.92`, slightly stronger than canon `0.97–0.98` for press).
5. **prefers-reduced-motion** — all durations → `0.01ms`, scroll `auto`, dot jumps without arc.
6. **Staging** — first reveal fades, then after `220ms` starts arc travel (not simultaneous).

---

## 9) Skills / rules прочитанные для этого ленда

Из ACIO / Cursor rules, на которые опирались при сборке и правках:

| Skill / rule | Path | Что взяли |
| --- | --- | --- |
| Landing Generator | `.cursor/rules/landing-generator.mdc` | pipeline brief→story→render, запрет ручного HTML для канон-лендов, токены из DESIGN, self-check |
| Web UI Design Rules | `00_core_vault/01_FOUNDATIONS/Visual_System/Web UI Design Rules.md` | duration <300ms, ease-out/in, staging, active scale, reduced-motion |
| Visual System | `00_core_vault/01_FOUNDATIONS/Visual_System/Visual System.md` | две темы, state naming `<name>-<state>` |
| DESIGN (Neutral) | `00_core_vault/01_FOUNDATIONS/Visual_System/DESIGN.md` | structural tokens, button hover/active patterns |
| DESIGN Expressive | `00_core_vault/01_FOUNDATIONS/Visual_System/DESIGN-expressive.md` | expressive palette / navbar tone notes |
| Editorial Canon | via text-review / AGENTS | TOV, инфинитив в CTA, ёлочки |
| Landing Archetypes | via landing-generator | agent/voice/device skeletons |
| Storytelling for Landings | via storytelling-from-positioning | hero → scenario → proof → CTA |
| Text Review | `.cursor/rules/text-review.mdc` | copy rules for headlines/CTA |
| AGENTS.md | repo root | ingest/query/creative workflows; landing = scenario 4 |

Примечание: этот конкретный digest-ленд — hand-crafted HTML (не через `render.py`), но токены и motion выровнены под канон выше.

---

## 10) Sync note

- Актуальный Pages: `https://fovkotov.github.io/alice-android-assistant-landing/`
- Previous: `https://fovkotov.github.io/alice-android-assistant-landing/index-previous.html`
- Любая правка `index.html` → обновлять этот файл.
