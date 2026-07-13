# Alice Android Landing — Design Tokens

Источник правды для текущей вариации (node `1426:83130`) в `index.html`.
Файл фиксирует цветовые и типографические токены, отступы, сетку и анимации.

## 1) Цветовые токены

- `--bg`: `#302b31`
- `--surface`: `#ffffff`
- `--text`: `rgba(48, 43, 49, 0.9)`
- `--text-secondary`: `rgba(48, 43, 49, 0.72)`
- `--text-tertiary`: `rgba(48, 43, 49, 0.48)`
- `--accent`: `#7a55ff`
- `--accent-hover`: `#6d4eeb`
- `--accent-active`: `#5e41d1`
- `--stroke-soft`: `rgba(122, 85, 255, 0.24)`
- `--stroke-accent`: `rgba(255, 255, 255, 0.24)`

### Состояния оглавления

- `default`: `rgba(255, 255, 255, 0.64)`
- `hover`: `rgba(255, 255, 255, 0.9)`
- `pressed`: `rgba(255, 255, 255, 0.74)`
- `active (scroll state)`: `rgba(255, 255, 255, 0.9)`

### Индикатор (фиолетовая точка)

- Fill: `#7a55ff`
- Stroke: `rgba(255, 255, 255, 0.24)`
- Size: `8px`
- Border: `0.8px`
- Radius: `999px`

## 2) Типографика

## Font-face

- `YS Compact Upright` (`YS-Compact-Upright-VF.ttf`), `100..900`, normal
- `YS Compressed` (`YSCompressed-Bold.ttf`), `700`, normal

## Основные текстовые стили

- Hero date: `15px / 20px`, `font-weight: 450`, color `--text-tertiary`
- Hero H1: `56px / 50px`, `YS Compressed`, `font-feature-settings: "ss01" 1`
- Hero body: `19px / 30px`, color `--text`
- TOC item: `17px / 22px`, `font-weight: 450`, color by state
- Primary button (`.btn`): `21px / 24px`, `font-weight: 450`
- Sidebar CTA (`.toc-cta`): `17px / 22px`, `font-weight: 450`
- Content H2 (`.block-copy h2`): `38px / 40px`, `YS Compressed`
- Content paragraph (`.block-copy p`): `19px / ~30px` (`line-height: 1.58`)

## 3) Радиусы и геометрия

- `--radius-xl`: `32px`
- `--radius-l`: `28px`
- Button radius (`.btn`): `28px`
- Sidebar CTA radius (`.toc-cta`): `24px`
- Close button radius: `20px`

## 4) Layout и отступы

## Глобальные layout-токены

- `--layout-left`: `16px`
- `--layout-top`: `32px`
- `--layout-bottom`: `16px`
- `--sidebar-frame-width`: `257px`
- `--sidebar-list-width`: `225px`
- `--layout-content-y`: `2px`
- `--layout-content-width`: `1179px`
- `--layout-content-gap`: `2px`
- `--layout-col-left`: `520px`
- `--layout-col-right`: `483px`
- `--layout-col-gap`: `72px`
- `--layout-section-top-padding`: `80px`

## Sidebar

- Logo block: `186px x 56px`, `margin-top: 16px`
- TOC item padding: `8px 12px`
- CTA height: `52px` (min)
- Sidebar background frame: `241px` wide (`#302b31`)

## Hero

- Top padding: `8px`
- Vertical gap in section: `64px`
- Copy width: `697px`
- Copy internal gap: `32px`

## Card Sections (вариация 1426)

- Base section card: `1179px` width, `624px` min-height, `border-radius: 34px`, `padding: 52px`
- First section (`assistant`) height: `684px`
- Columns inside card: `520 / 483`, gap `72`
- Text column top padding: `80px`

## Сетка (Layout Grid в Figma)

- Count: `24`
- Type: `Stretch`
- Width: `Auto`
- Margin: `16`
- Gutter: `12`
- Overlay color: `#FF0000` @ `10%` (только визуальный grid-overlay в макете)

## 5) Анимации и интеракции

## Базовые кривые

- `--ease-strong`: `cubic-bezier(0.16, 1, 0.3, 1)`
- `--btn-ease`: `cubic-bezier(0.5, 0, 0.25, 1)`

## Кнопки (`.btn`, `.toc-cta`)

- `transform-origin: center center`
- default: `scale(1)`
- hover: `scale(0.98)`, `duration: 0.3s`, easing `--btn-ease`
- pressed: `scale(0.92)`, `duration: 0.1s`, easing `--btn-ease`

## Оглавление (`.toc-item`)

- color transition: `160ms linear`
- без заливки в `hover/active/focus`

## Индикатор оглавления (dot)

- Motion: `requestAnimationFrame`, easing `easeOutCubic`, траектория по квадратичной кривой (не по прямой)
- Duration: динамическая, `min 280ms`, `max 520ms`, формула: `distance * 1.6`
- Arc lift (подъем дуги вверх): `0px` при `distance < 12`, иначе `clamp(8px..26px, distance * 0.18)`
- Reduce motion: мгновенный переход (без анимации)
- Gap до последнего символа пункта: `4px`
- Вертикальная коррекция при выравнивании к пункту: `+1px`
- Вертикальная коррекция для home-позиции: `+6px`

## 6) Примечание по использованию

Любые новые правки в `index.html` должны обновлять этот файл, чтобы токены и фактическая верстка не расходились.
