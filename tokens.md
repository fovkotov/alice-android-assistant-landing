# Alice Android Landing — Design Tokens (index-previous)

Источник:  
`https://fovkotov.github.io/alice-android-assistant-landing/index-previous.html`  
файл: `index-previous.html`

Светлая вариация: белый фон, тёмный TOC, без card-обёрток секций, без кнопки «в чат».

---

## 1) CSS variables (`:root`)

| Token | Value |
| --- | --- |
| `--bg` | `#ffffff` |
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
| `--sidebar-frame-width` | `241px` |
| `--sidebar-list-width` | `209px` |
| `--layout-content-y` | `24px` |
| `--layout-content-width` | `1053px` |
| `--layout-content-gap` | `120px` |
| `--layout-col-left` | `520px` |
| `--layout-col-right` | `461px` |
| `--layout-col-gap` | `72px` |
| `--layout-section-top-padding` | `72px` |

---

## 2) Hardcoded colors

| Role | Value | Where |
| --- | --- | --- |
| Page background | `#ffffff` via `--bg` | `body` |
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
| Logo | `logo-container.svg` (light) | `.toc-brand-logo` |

Нет тёмного `.page::before` сайдбара (в отличие от актуального `index.html`).

---

## 3) TOC states (desktop sidebar)

| State | Color | Motion |
| --- | --- | --- |
| default | `var(--text)` → `rgba(48, 43, 49, 0.9)` | — |
| hover | `var(--text-tertiary)` → `rgba(48, 43, 49, 0.48)` | `color 160ms linear` |
| pressed (`:active`) | `rgba(48, 43, 49, 0.64)` | same transition |
| active (scroll) | `var(--text)` | class `.is-active` |
| focus-visible | outline none, no fill | — |

TOC item width: `225px` (шире list-токена `209px`).  
TOC CTA «в чат» — **удалена**.

---

## 4) Dot indicator

| Prop | Value |
| --- | --- |
| Size | `8 × 8` |
| Radius | `999px` |
| Fill | `var(--accent)` → `#7a55ff` |
| Stroke | `0.8px solid var(--stroke-accent)` |
| Home transform seed | `translate(296px, 23px)` |
| Home anchor | `top: 21px; left: 296px` |
| Visibility | всегда видна (нет opacity reveal/hide) |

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
| TOC item | `17 / 22` | 450 | by state (dark) |
| Button `.btn` | `21 / 24` | 450 | `#fff` |
| Block H2 | `38 / 40` | Compressed | `#4b4750` |
| Block p | `17–19 / 1.58` | 450 | `--text` |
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
| Auth input | `20px` |
| Auth submit | `24px` |
| Close button | `20px` (`44 × 44`) |
| Dot | `999px` |

Секции `.split` / `.smarter` **без** card (`border-radius: 34px`, padding `52px`, white plate) — в отличие от актуального `index.html`.

---

## 7) Layout

| Token / use | Value |
| --- | --- |
| Sidebar list | `209px` |
| Sidebar frame | `241px` |
| Logo | `186 × 56`, `margin-top: 22px` |
| TOC height | `382px` |
| TOC item pad | `8px 12px` |
| Content width | `1053px` |
| Content gap | `120px` |
| Content bottom margin | `80px` |
| Content top pad | `24px` |
| Columns | `520 / 461`, gap `72` |
| Section text top pad | `72px` |
| Block-copy internal gap | `40px` (wrapper), `22px` (title+body) |
| Hero copy width | `697px` |
| Hero section gap | `64px` |
| Hero top pad | `8px` |
| Button min-height | `62px` |
| Button pad | `18px 22px 20px` |
| Persona min-height | `680px` (mobile ≤1365: `540px`) |

### Mobile (`max-width: 1365px`)

- Content max-width `375px`, gap `99px`
- TOC sticky → relative; dot/home/items/footer hidden
- Logo shrink `114.124 × 22`
- Content pad-top `70px`, inline `24px`

---

## 8) Motion principles — states

### Curves

| Name | Value | Use |
| --- | --- | --- |
| `--ease-strong` | `cubic-bezier(0.16, 1, 0.3, 1)` | accordion icon |
| `--btn-ease` | `cubic-bezier(0.5, 0, 0.25, 1)` | button hover/press |
| `easeOutCubic` | `1 - (1 - t)^3` | TOC dot path |
| linear | — | TOC color |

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
| default → hover | text → tertiary | `160ms linear` |
| pressed | `rgba(48,43,49,0.64)` | same |
| active | back to `--text` | class toggle |

No background fill on hover/active/focus.

### Dot motion states

| State | Behavior |
| --- | --- |
| home | visible, at `296, 23` (logo side) |
| travel | quadratic Bezier arc via rAF |
| settle | snap to target, cancel previous rAF |

**Travel math** (как в актуальном, без reveal delay)

- Path: `B(t) = (1-t)² P0 + 2(1-t)t C + t² P1`
- Control `C.x = midX`, `C.y = min(y0,y1) - arcLift`
- `arcLift = 0` if `distance < 12`, else `clamp(8…26, distance * 0.18)`
- `duration = clamp(280…520, distance * 1.6)`
- Align to label tail: `+4px` after last glyph, `yOffset +1`
- Align to non-home: `yOffset +6`
- Home anchor: `yOffset 0`

Нет fade reveal / hide и нет `revealTimer 220ms` (точка не прячется на hero).

### Accordion

| State | Motion |
| --- | --- |
| icon closed → open | `rotate(0 → 45deg)`, `260ms --ease-strong` |

### Canon motion principles (Web UI Design Rules)

1. **User actions < 300ms** — hover/press 100–300ms; TOC color 160ms.
2. **Ease-out on enter** — settle uses `easeOutCubic`.
3. **One focus of motion** — только TOC-dot едет по дуге.
4. **Press feedback via scale** — `0.98` hover / `0.92` press.
5. **prefers-reduced-motion** — durations → `0.01ms`, scroll `auto`, dot без дуги.
6. **Staging** — один фокус за раз (dot), без параллельных декоративных анимаций секций.

---

## 9) Skills / rules

| Skill / rule | Path | Что взяли |
| --- | --- | --- |
| Landing Generator | `.cursor/rules/landing-generator.mdc` | pipeline, токены, self-check |
| Web UI Design Rules | `00_core_vault/.../Web UI Design Rules.md` | duration, easing, staging, scale, reduced-motion |
| Visual System | `00_core_vault/.../Visual System.md` | темы, state naming |
| DESIGN (Neutral) | `00_core_vault/.../DESIGN.md` | structural + button states |
| DESIGN Expressive | `00_core_vault/.../DESIGN-expressive.md` | expressive notes |
| Editorial Canon | via text-review / AGENTS | TOV, инфинитив CTA |
| Landing Archetypes | via landing-generator | IA skeletons |
| Storytelling for Landings | via storytelling-from-positioning | hero → scenario → CTA |
| Text Review | `.cursor/rules/text-review.mdc` | headlines/CTA |
| AGENTS.md | repo root | landing = scenario 4 |

---

## 10) Diff vs актуальный `index.html`

| | `index-previous` (этот файл) | `index.html` (актуальный) |
| --- | --- | --- |
| BG | `#ffffff` | `#302b31` |
| TOC color | тёмный | белый 64/90/74% |
| Sidebar plane | нет | `241px` `#302b31` |
| Content width / gap | `1053` / `120` | `1179` / `2` |
| Col right | `461` | `483` |
| Section pad top | `72` | `80` |
| Cards | нет | white cards `34px` / `52px` pad |
| Dot | всегда visible @ `296,23` | hide/reveal + logo sync |
| Logo | `logo-container.svg` | `logo-container-dark.svg` |

---

## 11) Sync note

- Previous Pages: `https://fovkotov.github.io/alice-android-assistant-landing/index-previous.html`
- Current Pages: `https://fovkotov.github.io/alice-android-assistant-landing/`
- Правки `index-previous.html` → обновлять этот файл.
