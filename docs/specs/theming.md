# Тематизация компонентов

## Принцип

Компонент не знает о теме. Он использует CSS-переменные (токены), а тема управляет значениями этих токенов через каскад — добавляя класс `.dark-mode` на нужный контейнер.

Переключение темы — это не смена класса на компоненте, а смена контекста вокруг него.

---

## Как это работает

### 1. Компонент использует только токены

```css
/* blocks/logo.css */
.logo {
    color: var(--logo-color);
}
```

Никаких хардкоженных цветов. Никаких `.logo--dark` или `.logo--light`.

---

### 2. Токены определяются на двух уровнях

Оба уровня — в `assets/css/base/vars.css`, в именованном блоке компонента
(формат — `docs/specs/css-component-vars.md`).

**Светлая тема** — в `:root`:
```css
:root {
    --logo-color: var(--color-text-primary);
}
```

**Тёмная тема** — в `.dark-mode`:
```css
.dark-mode {
    --logo-color: var(--color-text-inverse);
}
```

Когда класс `.dark-mode` появляется на любом предке компонента, CSS-переменные переопределяются и каскадируются вниз — все вложенные компоненты автоматически получают тёмные значения.

Базовые токены темы задают и фон с цветом текста, и схему для нативных элементов
(полос прокрутки, полей форм):

```css
:root {
    color-scheme: light;
}

.dark-mode {
    color-scheme: dark;
}
```

---

### 3. Переключение темы на уровне страницы

`dark-mode` добавляется на `<body>` — это меняет тему всей страницы:

```js
document.body.classList.toggle('dark-mode', isDark);
```

- Логика переключения — отдельный модуль `assets/js/modules/theme-toggle.js` (см. `docs/specs/js.md`)
- Кнопка переключения — `<button type="button" aria-pressed="true|false">` с понятной подписью
- Если выбор пользователя нужно запоминать — в `localStorage`; без сохранённого выбора тема
  берётся из `prefers-color-scheme`

---

### 4. Нет модификаторов темы на компоненте

Запрещено:
```html
<a class="logo logo--dark" href="/">Название сайта</a>
<article class="card card-dark">...</article>
```

Правильно:
```html
<a class="logo" href="/">Название сайта</a>
<article class="card">...</article>
```

Класс компонента один. Тема определяется контекстом, а не классом на самом элементе.

---

## Тёмная зона внутри светлой страницы

Чтобы отдельная секция была тёмной при светлой теме страницы, на контейнер секции
добавляется тот же класс `.dark-mode`. Всё внутри получает тёмные токены через каскад:

```html
<section class="cta dark-mode" aria-labelledby="cta-title">
    <h2 class="cta__title" id="cta-title">Заголовок</h2>
    <a class="btn btn--primary" href="#order">Целевое действие</a>
</section>
```

```css
/* sections/cta.css */
.cta {
    background-color: var(--color-bg-page);
    color: var(--color-text-primary);
}
```

- `.cta` берёт фон и цвет текста из базовых токенов — внутри `.dark-mode` они уже тёмные
- Своих переменных темы и «сырых» цветов в файле секции нет
- Компоненты внутри не меняются — меняется только контекст

---

## Итог: полная цепочка на примере `.logo`

```
vars.css:
  :root       { --logo-color: var(--color-text-primary); }   ← светлая тема
  .dark-mode  { --logo-color: var(--color-text-inverse); }   ← тёмная тема

blocks/logo.css:
  .logo { color: var(--logo-color); }                        ← только потребляет токен

разметка:
  <a class="logo" href="/">Название сайта</a>                ← одна и та же в обеих темах
  <body class="dark-mode"> или <section class="… dark-mode"> ← переключатель
```

Компонент — один. Токены — два набора. Переключатель — класс `.dark-mode` на контейнере.
