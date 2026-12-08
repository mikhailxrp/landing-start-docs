---
name: semantic-html-css-bem
description: "Write or refactor page markup and styles with semantic HTML5, plain modern CSS and strict BEM: new sections and blocks, .tpl templates, responsive layout, accessible forms, converting div soup to semantic BEM. Use for any вёрстка task in this project, together with docs/specs/html.md and docs/specs/css.md."
---

> **Применение в этом проекте.** Скилл подчинён `AGENTS.md` и спекам в `docs/`: при расхождении
> побеждают они. Стек фиксирован: PHP + шаблоны `.tpl`, чистый CSS (BEM, `@import`, переменные из
> `assets/css/base/vars.css`), нативный JS (ES modules) без библиотек. Примеры на Tailwind/React/GSAP/
> Framer Motion переводи в эти средства, а не подключай пакеты. Палитру, шрифты и геометрию бери из
> `docs/design/direction.md`, а не из скилла. Факты, цифры, отзывы и имена не выдумывай — только из
> `docs/product/product.md` или от пользователя. Анимации — только `transform`/`opacity` и с учётом
> `prefers-reduced-motion`.
>
> Дополнительно: брейкпоинты, порядок импорта, именование переменных и состояния `is-*` —
> строго по `docs/specs/css.md` и `docs/specs/css-component-vars.md`. Пункт «Output Contract»
> не заменяет формат ответа из `AGENTS.md`.

# Semantic HTML + Modern CSS + BEM

## Overview

Create production-ready static markup with semantic HTML5 and modern CSS. Keep class naming strictly in BEM format and maintain clear separation between structure, content, and presentation.

## Workflow

1. Define page landmarks and document outline before writing classes.
2. Build semantic HTML structure first (`header`, `main`, `section`, `article`, `nav`, `aside`, `footer`).
3. Identify reusable UI blocks and assign BEM names.
4. Add CSS architecture (tokens, base, layout, blocks, utilities when justified).
5. Apply responsive behavior with modern CSS primitives.
6. Validate accessibility and naming consistency.

## Semantic HTML Rules

- Use one clear `h1` per page and maintain heading hierarchy.
- Prefer semantic elements over generic `div` wrappers.
- Use `button` for actions and `a` for navigation.
- Add meaningful labels to all form controls.
- Use lists (`ul`/`ol`) for grouped repeated items.
- Use `figure`/`figcaption` when media has a caption.
- Keep DOM shallow and avoid unnecessary wrappers.

## BEM Naming Rules

- Use format: `block`, `block__element`, `block--modifier`.
- Keep blocks independent; never style one block via another block's element selector.
- Do not chain elements (`block__el1__el2` is invalid).
- Use modifiers for state/variant, not separate ad-hoc class families.
- Name by meaning, not visual appearance (`card__title`, not `card__big-text`).

## Modern CSS Rules

- Define design tokens in `:root` custom properties.
- Use `clamp()` for fluid typography and spacing where appropriate.
- Use `min()`, `max()`, `minmax()`, `repeat()` in layout systems.
- Prefer Grid for two-dimensional layout and Flexbox for one-dimensional alignment.
- Use logical properties (`margin-inline`, `padding-block`) when practical.
- Keep selectors low-specificity and predictable.
- Avoid ID selectors for styling.
- Respect `prefers-reduced-motion` for non-essential animation.

## Accessibility Baseline

- Ensure keyboard access to all interactive controls.
- Preserve visible focus styles (`:focus-visible`).
- Keep sufficient color contrast.
- Provide `alt` text for informative images; empty `alt` for decorative images.
- Add `aria-*` only when native semantics cannot express intent.

## Output Contract

When implementing or refactoring markup:

1. Provide clean HTML and CSS with strict BEM naming.
2. Keep JS-free unless explicitly requested.
3. Include a short note with:
- block list
- modifier list
- accessibility decisions
- responsive strategy

## Quick Self-Check

- Semantic landmarks present and valid.
- No non-BEM class names.
- No style leakage between blocks.
- Responsive layout works without breakpoint hacks.
- Focus states and form labels are present.
