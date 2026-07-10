---
title: "DESIGN — Alice Expressive"
type: canon
domain: foundations
created: 2026-04-21
updated: 2026-05-04
status: active
tags: [design-tokens, visual-system, theme, expressive]
related:
  - "[[Visual System]]"
  - "[[DESIGN]]"
  - "[[Web UI Design Rules]]"
  - "[[Landing Generator Playbook]]"
version: alpha
name: Alice Expressive
description: |
  Экспрессивная тема Алисы для лончей, агентов, voice mode и бренд-кампаний.
  Тёмный hero (midnight), фиолетовый alice-акцент, спокойная типографика.
  Тот же фундамент что Alice Neutral, но выразительнее: тёмный hero,
  фиолетовый допустимо занимает до 15% экрана.
colors:
  primary: "#302B31"
  secondary: "#656B77"
  tertiary: "#7A55FF"
  accent-blue: "#5286FF"
  neutral: "#DDE5EE"
  surface: "#FFFFFF"
  on-surface: "#302B31"
  on-primary: "#FFFFFF"
  on-tertiary: "#FFFFFF"
  muted: "#656B77"
  border: "#3D3840"
  error: "#F8604A"
  success: "#1A7A2E"
typography:
  display-lg:
    fontFamily: "YS Text Compact, Inter, system-ui, sans-serif"
    fontSize: 3.5rem
    fontWeight: 700
    lineHeight: 1.1
    letterSpacing: "-0.02em"
  display-md:
    fontFamily: "YS Text Compact, Inter, system-ui, sans-serif"
    fontSize: 2.75rem
    fontWeight: 700
    lineHeight: 1.12
    letterSpacing: "-0.02em"
  headline-lg:
    fontFamily: "YS Text Compact, Inter, system-ui, sans-serif"
    fontSize: 2rem
    fontWeight: 700
    lineHeight: 1.15
    letterSpacing: "-0.015em"
  headline-md:
    fontFamily: "YS Text Compact, Inter, system-ui, sans-serif"
    fontSize: 1.5rem
    fontWeight: 700
    lineHeight: 1.2
    letterSpacing: "-0.01em"
  headline-sm:
    fontFamily: "YS Text Compact, Inter, system-ui, sans-serif"
    fontSize: 1.25rem
    fontWeight: 600
    lineHeight: 1.25
    letterSpacing: "-0.01em"
  body-lg:
    fontFamily: "YS Text Compact, Inter, system-ui, sans-serif"
    fontSize: 1.25rem
    fontWeight: 450
    lineHeight: 1.4
  body-md:
    fontFamily: "YS Text Compact, Inter, system-ui, sans-serif"
    fontSize: 1.0625rem
    fontWeight: 450
    lineHeight: 1.29
  body-sm:
    fontFamily: "YS Text Compact, Inter, system-ui, sans-serif"
    fontSize: 0.9375rem
    fontWeight: 450
    lineHeight: 1.33
  label-lg:
    fontFamily: "YS Text Compact, Inter, system-ui, sans-serif"
    fontSize: 1.1875rem
    fontWeight: 450
    lineHeight: 1.16
  label-md:
    fontFamily: "YS Text Compact, Inter, system-ui, sans-serif"
    fontSize: 1.0625rem
    fontWeight: 450
    lineHeight: 1.18
  label-caps:
    fontFamily: "YS Text Compact, Inter, system-ui, sans-serif"
    fontSize: 0.75rem
    fontWeight: 500
    lineHeight: 1.2
    letterSpacing: "0.08em"
rounded:
  none: 0px
  sm: 8px
  md: 16px
  lg: 32px
  xl: 40px
  full: 9999px
spacing:
  xxs: 4px
  xs: 8px
  sm: 12px
  md: 16px
  lg: 24px
  xl: 32px
  xxl: 48px
  block-sm: 96px
  block-md: 144px
  block-lg: 200px
  gutter: 24px
  margin-mobile: 16px
  margin-tablet: 32px
  margin-desktop: 48px
  max-content: 1280px
components:
  button-primary:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.on-primary}"
    rounded: "{rounded.full}"
    padding: "16px 32px"
    height: 52px
    typography: "{typography.label-md}"
  button-primary-hover:
    backgroundColor: "#3D3840"
    textColor: "{colors.on-primary}"
    rounded: "{rounded.full}"
    padding: "16px 32px"
    height: 52px
  button-primary-active:
    backgroundColor: "#2A252B"
    textColor: "{colors.on-primary}"
    rounded: "{rounded.full}"
    padding: "16px 32px"
    height: 52px
  button-accent:
    backgroundColor: "{colors.tertiary}"
    textColor: "{colors.on-tertiary}"
    rounded: "{rounded.full}"
    padding: "16px 32px"
    height: 52px
    typography: "{typography.label-md}"
  button-accent-hover:
    backgroundColor: "#6845E0"
    textColor: "{colors.on-tertiary}"
    rounded: "{rounded.full}"
    padding: "16px 32px"
    height: 52px
  button-accent-active:
    backgroundColor: "#5C3BC8"
    textColor: "{colors.on-tertiary}"
    rounded: "{rounded.full}"
    padding: "16px 32px"
    height: 52px
  button-secondary:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.primary}"
    rounded: "{rounded.full}"
    padding: "16px 32px"
    height: 52px
    typography: "{typography.label-md}"
  button-secondary-hover:
    backgroundColor: "{colors.neutral}"
    textColor: "{colors.primary}"
    rounded: "{rounded.full}"
    padding: "16px 32px"
    height: 52px
  button-ghost:
    backgroundColor: "transparent"
    textColor: "{colors.on-primary}"
    rounded: "{rounded.full}"
    padding: "16px 32px"
    height: 52px
    typography: "{typography.label-md}"
  badge:
    backgroundColor: "{colors.neutral}"
    textColor: "{colors.primary}"
    rounded: "{rounded.full}"
    padding: "4px 12px"
    typography: "{typography.label-caps}"
  chip:
    backgroundColor: "{colors.neutral}"
    textColor: "{colors.primary}"
    rounded: "{rounded.full}"
    padding: "6px 16px"
    typography: "{typography.body-sm}"
  card:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.on-surface}"
    rounded: "{rounded.lg}"
    padding: "clamp(28px, 4vw, 48px)"
  card-inverted:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.on-primary}"
    rounded: "{rounded.lg}"
    padding: "clamp(28px, 4vw, 48px)"
  card-accent:
    backgroundColor: "{colors.tertiary}"
    textColor: "{colors.on-tertiary}"
    rounded: "{rounded.lg}"
    padding: "clamp(28px, 4vw, 48px)"
  input:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.on-surface}"
    rounded: "{rounded.md}"
    padding: "14px 16px"
    height: 48px
    typography: "{typography.body-md}"
  hero:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.on-primary}"
    rounded: "{rounded.xl}"
    padding: "clamp(48px, 7vw, 96px) clamp(28px, 4vw, 56px)"
  hero-light:
    backgroundColor: "{colors.neutral}"
    textColor: "{colors.on-surface}"
    rounded: "{rounded.xl}"
    padding: "clamp(48px, 7vw, 96px) clamp(28px, 4vw, 56px)"
  feature-tile:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.on-surface}"
    rounded: "{rounded.lg}"
    padding: "clamp(28px, 3vw, 40px)"
    typography: "{typography.body-md}"
  stat-tile:
    backgroundColor: "{colors.tertiary}"
    textColor: "{colors.on-tertiary}"
    rounded: "{rounded.lg}"
    padding: "clamp(28px, 3vw, 40px)"
    typography: "{typography.headline-md}"
  quote:
    backgroundColor: "{colors.neutral}"
    textColor: "{colors.on-surface}"
    rounded: "{rounded.xl}"
    padding: "clamp(40px, 5vw, 64px)"
  footer:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.on-primary}"
    rounded: "{rounded.none}"
    padding: "64px 0"
  section-dark:
    backgroundColor: "{colors.secondary}"
    textColor: "{colors.on-primary}"
    rounded: "{rounded.lg}"
    padding: "clamp(48px, 7vw, 80px)"
  speech-bubble:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.on-surface}"
    rounded: "{rounded.lg}"
    padding: "12px 20px"
    typography: "{typography.body-md}"
  text-secondary:
    textColor: "{colors.secondary}"
  text-muted:
    textColor: "{colors.muted}"
  text-accent:
    textColor: "{colors.accent-blue}"
  alert-error:
    backgroundColor: "{colors.error}"
    textColor: "{colors.primary}"
    rounded: "{rounded.sm}"
    padding: "12px 16px"
    typography: "{typography.body-sm}"
  alert-success:
    backgroundColor: "{colors.success}"
    textColor: "{colors.on-primary}"
    rounded: "{rounded.sm}"
    padding: "12px 16px"
    typography: "{typography.body-sm}"
  divider:
    backgroundColor: "{colors.border}"
    height: 1px
---

# Alice Expressive — Design System

## Overview

**Уверенная, контрастная, фиолетовая.** Экспрессивная тема для лончей устройств, агентов, voice mode и бренд-кампаний. Тёмный hero (midnight #302B31), крупная спокойная типографика (YS Text Compact), фиолетовый акцент (#7A55FF) допустимо занимает до 15% экрана.

Фундамент — тот же, что Alice Neutral: шрифтовой стек (YS Text Compact variable), цветовая палитра, компоненты. Отличие — в контрасте и масштабе:

- Display крупнее (до 3.5rem против 3rem в Neutral).
- Hero — тёмный по умолчанию (midnight), CTA — фиолетовый pill.
- Stat-tiles — фиолетовые (в Neutral — белые).
- Вертикальный ритм шире (block-lg 200px против 160px).

## Colors

Палитра идентична Neutral. Отличие — в использовании:

- **Primary (#302B31):** Midnight. В Expressive — фон hero и футера.
- **Tertiary (#7A55FF):** Alice purple. В Expressive — CTA, stat-tiles, card-accent.
- **Accent-blue (#5286FF):** Вторичный акцент. Ссылки, иконки, selected-состояния.
- **Border (#3D3840):** Тёмный border для midnight-поверхностей (в Neutral — светлый #C8CFD9).

**Правила:**

- Hero — тёмный (midnight). CTA — фиолетовый pill.
- Чередуй тёмные и светлые секции: hero → светлая → фиолетовая → CTA-блок → footer.
- Фиолетовый текст на фиолетовом фоне запрещён.

## Typography

Та же система, что Neutral (YS Text Compact variable), но display крупнее:

- `display-lg` — 3.5rem (56px). Hero-манифест. На десктопе масштабируется через `clamp()`.
- `display-md` — 2.75rem (44px). Крупные секции.
- Все заголовки — sentence case, YS Text Compact, bold (700).
- Body — YS Text Compact, weight 450. В Expressive body-lg чуть крупнее (1.25rem).

## Layout

Сетка та же. Max-content 1280px (шире Neutral на 80px). Вертикальный ритм шире: block-sm 96px, block-md 144px, block-lg 200px.

## Elevation & Depth

Глубина через контраст тёмного и светлого:

- Hero — midnight, окружён neutral.
- Stat-tiles — фиолетовые, контрастны ко всему.
- Футер — midnight.
- Карточки — белые на neutral.

## Shapes

- `lg 32px` — карточки, как в Neutral.
- `xl 40px` — hero и крупные медиа-блоки (шире, чем Neutral).
- `full 9999px` — pill-кнопки.

## Components

Отличия от Neutral:

- **button-primary** — тёмный midnight pill. Для «подробнее», информационных действий.
- **button-accent** — фиолетовый pill. Главный CTA: «попробовать», «скачать». Padding 20px.
- **hero** — midnight по умолчанию. `hero-light` для светлых секций.
- **stat-tile** — фиолетовый (в Neutral — белый).
- **card-accent** — фиолетовый с белым текстом.
- **section-dark** — графитовый фон для тематических секций (напр. «технологии»).
- **speech-bubble** — белый пузырь для «голоса» Алисы.

## Elevation & Depth

Глубина через контраст тёмного и светлого + многослойные тени:

- Hero — midnight (#302B31), окружён neutral.
- Карточки — белые, 3-слойная тень: `0 1px 3px rgba(0,0,0,0.04), 0 4px 16px rgba(0,0,0,0.03), 0 12px 32px rgba(0,0,0,0.02)`.
- Stat-tiles — фиолетовые, контрастны ко всему.
- Футер — midnight.
- Никогда одну грубую тень. Никогда чёрный в shadow.

## Do's and Don'ts

**Do**

- Sentence case на заголовках. Никогда uppercase (кроме `label-caps` eyebrow).
- Тёмный hero (midnight) + фиолетовая pill CTA = hero Expressive.
- Чередуй светлые и тёмные секции: hero → светлая → фиолетовая → CTA → footer.
- 3-слойные тени на карточках (те же что в Neutral).
- Sticky navbar полностью прозрачный (без blur и подложки). Буквенная часть логотипа: `fill: #302B31` на светлом фоне, `fill: #fff` на тёмном; символ (первый path SVG) всегда `fill: var(--c-tertiary)`. Переключение через `navbar--on-dark` класс + JS-детекция пересечения с `.tone-dark, .section-dark`. Transition: `fill .3s ease`.
- Кнопки: min-height 52px, pill (rounded full), padding `16px 32px`.
- `:focus-visible` — outline 2px solid tertiary (на тёмном фоне — on-primary), offset 2px.
- `@media (prefers-reduced-motion: reduce)` — убирать все анимации.
- CTA-блок на тёмном hero — card-inverted (не card-accent на фиолетовом).
- Асимметричные сетки (bento, 2-column zig-zag) вместо одинаковых карточек в ряд.
- Scroll-entry анимации: `translateY(24px)` + `opacity:0` → visible, 600ms, spring easing `cubic-bezier(0.16, 1, 0.3, 1)`.
- Staggered reveals: cascade delay 80ms на дочерних элементах (step-cards, stat-tiles).
- Eyebrow `label-caps` перед заголовками секций — используй для hero и ключевых блоков.
- Щедрый whitespace между секциями (block-sm minimum = 96px).
- `max-width: 65ch` на body-тексте, `max-width: 22ch` на hero headline.
- Card hover: `translateY(-2px)` + усиленная тень для физического "подъёма".

**Don't**

- Не ставь фиолетовый на фиолетовом.
- Не используй uppercase на заголовках (только label-caps).
- Не используй generic AI glow, радиальные градиенты, «светящиеся сферы».
- Не используй одну грубую тень.
- Не изобретай новые компоненты — используй определённые выше.
- Не используй inline-стили для свойств, определённых в компонентах — используй comp-классы.
- Не ставь 3+ одинаковых карточки в ряд без вариации размеров — используй bento или асимметрию.
- Не используй `#000000` — всегда off-black (наш primary #302B31 подходит).
- Не используй centered hero для brand-campaign — split или left-aligned.
- Не монтируй все элементы статически — используй scroll-reveal на секциях (кроме hero).
- Не используй одинаковый padding на всех карточках — варьируй по контенту и значимости.
