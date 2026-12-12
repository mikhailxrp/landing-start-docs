# Стиль кода — HTML

## Назначение

Этот файл задаёт правила HTML в проекте.
Цель — семантичная, доступная, читаемая и единообразная разметка, кто бы её ни писал: человек вручную или ИИ.

## Стек

- Только HTML5
- Семантическая разметка обязательна: каждый элемент выбирается по смыслу контента
- ARIA-атрибуты — только там, где нативной семантики не хватает
- Никаких HTML-фреймворков и библиотек компонентов
- Никаких inline-стилей
- Никакого inline JavaScript (обработчиков событий в атрибутах)
- Никаких устаревших тегов (`<font>`, `<center>`, `<marquee>` и т. п.)
- `<b>` и `<i>` не используем: для смысла — `<strong>` и `<em>`, для оформления — CSS-класс

---

## Структура документа

Каждая страница — шаблон `.tpl` — начинается с правильного объявления и набора meta.
Стили и скрипты подключаются только собранными файлами через `asset()`, вывод экранируется
хелпером `e()` (см. `docs/specs/php.md`, «Шаблоны и рендеринг»):

```html
<!DOCTYPE html>
<html lang="ru">
    <head>
        <meta charset="UTF-8">
        <meta name="viewport" content="width=device-width, initial-scale=1">
        <meta name="description" content="<?= e($pageDescription) ?>">
        <title><?= e($pageTitle) ?></title>
        <link rel="stylesheet" href="<?= e(asset('assets/css/main.css')) ?>">
        <script type="module" src="<?= e(asset('assets/js/main.js')) ?>"></script>
    </head>
    <body>
        ...
    </body>
</html>
```

Правила:

- Атрибут `lang` на `<html>` обязателен и всегда совпадает с языком контента
- `charset` — только `UTF-8`, первым элементом `<head>`
- meta `viewport` обязателен на каждой странице; масштабирование не запрещаем (`user-scalable=no`, `maximum-scale` не используем)
- meta `description` обязателен на каждой странице
- `<title>` уникален для каждой страницы и описывает её: «Страница — Сайт»
- CSS подключается в `<head>` через `asset('assets/css/main.css')`
- JS подключается в `<head>` через `asset('assets/js/main.js')` с `type="module"`: такой скрипт
  выполняется отложенно, после разбора документа, поэтому `defer` не нужен
- Пути к `assets/build/` и исходным `main.css` / `main.js` в разметке напрямую не пишем
- Публичные страницы дополнительно выводят `canonical`, Open Graph, JSON-LD, фавиконку,
  манифест веб-приложения и при необходимости `noindex` — полный `<head>` и правила
  в [seo.md](seo.md). Страницы админки — `noindex` всегда, без манифеста ([admin.md](admin.md))

---

## Семантическая структура

Семантические элементы HTML5 описывают смысл контента, а не его внешний вид.
`<div>` и `<span>` — только обёртки для раскладки и оформления, когда подходящего
семантического элемента нет.

### Каркас страницы

```html
<body>
    <a class="skip-link" href="#main">Перейти к основному содержимому</a>

    <header class="site-header">
        <a class="logo" href="/">Название сайта</a>
        <nav class="site-nav" aria-label="Основная навигация">
            <ul class="site-nav__list">
                <li class="site-nav__item"><a class="site-nav__link" href="#about">О нас</a></li>
                <li class="site-nav__item"><a class="site-nav__link" href="#contacts">Контакты</a></li>
            </ul>
        </nav>
    </header>

    <main id="main">
        <section class="hero" aria-labelledby="hero-title">
            <h1 class="hero__title" id="hero-title">Главная тема страницы</h1>
            <p class="hero__lead">Короткое пояснение оффера.</p>
            <a class="btn btn--primary" href="#order">Целевое действие</a>
        </section>

        <section class="features" id="about" aria-labelledby="features-title">
            <h2 class="features__title" id="features-title">Заголовок раздела</h2>
            <ul class="features__list">
                <li class="features__item">
                    <article class="card">
                        <h3 class="card__title">Заголовок карточки</h3>
                        <p class="card__text">Текст карточки.</p>
                    </article>
                </li>
            </ul>
        </section>
    </main>

    <footer class="site-footer">
        <address class="site-footer__contacts">
            <a href="tel:+70000000000">+7 000 000-00-00</a>
        </address>
        <p class="site-footer__copy"><small>© Название сайта</small></p>
    </footer>
</body>
```

Правила:

- Первый фокусируемый элемент страницы — ссылка «Перейти к основному содержимому» на `#main`
- Один `<header>`, один `<main>` и один `<footer>` верхнего уровня на страницу
- `<header>` и `<footer>` могут стоять и внутри `<article>` и `<section>` — тогда это шапка и подвал раздела
- `<section>` — тематический раздел; у него обязательно есть заголовок, и раздел связан с ним через `aria-labelledby`
- `<article>` — контент, который имеет смысл сам по себе: карточка, отзыв, запись, комментарий
- `<nav>` — только для блоков навигации; ссылки внутри — списком `<ul>`
- `<aside>` — для контента, связанного с основным, но отделённого от него
- Однотипные элементы (карточки, шаги, тарифы, отзывы) — списком `<ul>` / `<ol>`; если порядок важен — `<ol>`

### Заголовки

- Заголовки идут в логическом порядке: `<h1>` → `<h2>` → `<h3>` и т. д.
- Уровни заголовков не пропускаем
- Один `<h1>` на страницу — главная тема страницы
- Заголовки не используем ради оформления — для этого есть CSS-классы
- Текст, который выглядит как заголовок, но не открывает раздел (подзаголовок, надзаголовок), — `<p>` с классом

### Текстовый контент

| Элемент | Когда использовать |
|---------|--------------------|
| `<p>` | Абзац текста |
| `<ul>` / `<ol>` + `<li>` | Список без порядка / с порядком |
| `<dl>` + `<dt>` / `<dd>` | Пары «термин — описание», «вопрос — ответ», характеристики |
| `<blockquote>` + `<cite>` | Цитата из внешнего источника и её источник |
| `<figure>` + `<figcaption>` | Иллюстрация, схема или цитата с подписью |
| `<time datetime="…">` | Дата и время в машиночитаемом формате |
| `<address>` | Контактная информация автора или владельца страницы |
| `<strong>` | Важный текст |
| `<em>` | Смысловое ударение |
| `<small>` | Примечания, юридический текст, копирайт |
| `<code>` / `<pre>` | Код в строке / блок кода |
| `<abbr title="…">` | Аббревиатура с расшифровкой |
| `<details>` + `<summary>` | Раскрывающийся блок без JS (FAQ, подробности) |

```html
<figure class="review">
    <blockquote class="review__quote">
        <p>Текст отзыва.</p>
    </blockquote>
    <figcaption class="review__author">
        Имя клиента, <cite>источник</cite>,
        <time datetime="2026-01-15">15 января 2026</time>
    </figcaption>
</figure>
```

---

## Формы

### Структура

```html
<form class="form" action="/contact" method="post" novalidate data-form>
    <input type="hidden" name="csrf_token" value="<?= e($csrfToken) ?>">

    <fieldset class="form__group">
        <legend class="form__legend">Контактные данные</legend>

        <div class="form__field">
            <label class="form__label" for="email">Email</label>
            <input
                class="form__input"
                type="email"
                id="email"
                name="email"
                autocomplete="email"
                required
                aria-describedby="email-hint email-error"
            >
            <p class="form__hint" id="email-hint">Пришлём ответ на этот адрес.</p>
            <p class="form__error" id="email-error" aria-live="polite"></p>
        </div>
    </fieldset>

    <button class="btn btn--primary" type="submit">Отправить</button>
</form>
```

Правила:

- У каждого `<input>`, `<select>`, `<textarea>` есть парный `<label>` через `for` + `id`
- placeholder никогда не заменяет `<label>`
- Атрибут `autocomplete` указывается везде, где он применим (`name`, `email`, `tel` и т. д.)
- Связанные поля группируются в `<fieldset>` с `<legend>`
- Подсказка и ошибка связываются с полем через `aria-describedby`; id ошибки — `{id поля}-error`
- Контейнер ошибки — с `aria-live="polite"`, чтобы скринридер объявил появившийся текст
- Поле с ошибкой получает `aria-invalid="true"`, после исправления атрибут снимается
- У каждой кнопки явно указан `type`: `submit` для отправки, `button` для остальных действий
- `novalidate` на `<form>` — когда сообщения об ошибках выводятся вручную (сервер всё равно проверяет данные)
- У всех обязательных полей есть атрибут `required`
- Каждая форма с `method="post"` содержит скрытое поле с CSRF-токеном
- Каждая публичная POST-форма подключает `templates/components/form-shield.tpl` — поле-ловушку
  и токен защиты от ботов ([form-shield.md](../modules/form-shield.md)). Ловушка — единственное
  исключение из правил доступности форм: на её обёртке `aria-hidden="true"`, у поля `tabindex="-1"`
  и `autocomplete="off"`, спрятана CSS-модификатором `.form__field--aux`. Своих скрытых полей
  против ботов в формах не делаем

### Типы полей

Каждому полю — правильный `type`:

- `type="email"` — email
- `type="password"` — пароли
- `type="tel"` — номера телефонов
- `type="number"` — числа, с которыми считают (количество); номера, коды и индексы — `type="text"` с `inputmode="numeric"`
- `type="url"` — URL
- `type="search"` — поля поиска
- `type="date"` — даты
- `type="file"` — загрузка файлов, с атрибутом `accept`
- `type="checkbox"` / `type="radio"` — выбор вариантов; группа радиокнопок — в `<fieldset>` с `<legend>`

---

## Изображения

```html
<!-- Статичное изображение ниже первого экрана: WebP 1x + @2x для retina -->
<img
    src="/assets/img/about/roastery.webp"
    srcset="/assets/img/about/roastery.webp 1x, /assets/img/about/roastery@2x.webp 2x"
    alt="Что изображено и зачем это здесь"
    width="800"
    height="600"
    loading="lazy"
    decoding="async"
>

<!-- Декоративное изображение — только пустой alt -->
<img src="/assets/img/divider.svg" alt="" width="120" height="8">

<!-- Главное изображение первого экрана: без lazy, с высоким приоритетом -->
<img
    src="/assets/img/hero.webp"
    srcset="/assets/img/hero.webp 1x, /assets/img/hero@2x.webp 2x"
    alt="Описание изображения"
    width="720"
    height="540"
    fetchpriority="high"
>

<!-- Декоративная SVG-иконка из спрайта -->
<svg class="icon" aria-hidden="true" focusable="false" width="24" height="24">
    <use href="/assets/icons/sprite.svg#icon-name"></use>
</svg>
```

Правила:

- `alt` обязателен на каждом `<img>`; пустой `alt=""` — только для декоративных изображений, без ARIA-ролей
- Атрибуты `width` и `height` обязательны, чтобы не было сдвига макета (CLS)
- `loading="lazy"` — для изображений ниже первого экрана
- Главное изображение первого экрана не лениво грузится: без `loading="lazy"`, с `fetchpriority="high"`
- Статичная растровая графика — WebP, всегда с retina: `src` на 1x + `srcset="name.webp 1x, name@2x.webp 2x"`;
  `width`/`height` — размер 1x. Реестр и брифы картинок — [docs/design/images.md](../design/images.md)
- `<picture>` — только для арт-дирекшна (другой кадр на мобильных), не для запасного формата:
  WebP поддерживают все актуальные браузеры
- Превью ссылки `og:image` — JPG 1200×630 ([seo.md](seo.md))
- Загруженные изображения выводятся только через `templates/components/responsive-image.tpl`:
  WebP-версии 1x/2x в `srcset` с дескрипторами ширины (`400w, 800w`) и `sizes`,
  без запасного варианта в `<picture>` (см. `docs/modules/images.md`)
- У декоративных inline SVG-иконок обязательны `aria-hidden="true"` и `focusable="false"`
- Если SVG несёт смысл — `role="img"` и `<title>` внутри SVG или видимый / `sr-only` текст рядом
- Иконка внутри кнопки или ссылки без видимого текста — декоративная, а подпись даёт `aria-label` на кнопке или ссылке

---

## Доступность (a11y)

### Основные принципы

- Все интерактивные элементы доступны с клавиатуры (Tab, Enter, Space, Escape, стрелки)
- У всех интерактивных элементов есть видимое состояние фокуса
- Цвет — не единственный способ передать информацию
- Контраст текста — не ниже WCAG 2.1 AA (4.5:1 для обычного текста, 3:1 для крупного и для элементов интерфейса)
- Обводку фокуса не убираем, не дав взамен своей видимой
- Размер зоны нажатия интерактивного элемента — не меньше 24×24 px

### Управление фокусом

- Значения `tabindex` больше `0` не используем
- `tabindex="0"` — делает элемент фокусируемым в естественном порядке DOM (применять экономно)
- `tabindex="-1"` — убирает из порядка табуляции, но оставляет программный фокус
- Модальное окно удерживает фокус, пока открыто, и при закрытии возвращает его на элемент,
  который его открыл (нативный `<dialog>` с `showModal()` делает это сам)

### Скрытый контент

```html
<!-- Скрыто от всех -->
<div hidden>...</div>

<!-- Визуально скрыто, но доступно скринридерам -->
<span class="sr-only">Дополнительный контекст для скринридера</span>

<!-- Видно на экране, скрыто от скринридеров (декор) -->
<span aria-hidden="true">★★★★☆</span>
<span class="sr-only">Оценка: 4 из 5</span>
```

Для визуально скрытого контента в CSS определён утилитарный класс `sr-only`
(`assets/css/utils/`).

---

## ARIA

### Когда нужна ARIA

ARIA — только когда нативной семантики HTML не хватает.
Нативные элементы всегда предпочтительнее ARIA-ролей.

> Правило: лучше без ARIA, чем с неправильной ARIA.

### ARIA-роли

Роли — только когда роль элемента по умолчанию неверна или отсутствует:

```html
<!-- Правильно: нативная кнопка -->
<button type="button">Показать ещё</button>

<!-- Неправильно: div вместо кнопки -->
<div role="button" tabindex="0">Показать ещё</div>
```

Роли, которые нужны чаще всего:

- `role="status"` — несрочное динамическое сообщение
- `role="alert"` — срочное сообщение, которое прерывает скринридер (только для критичных ошибок)
- `role="tablist"`, `role="tab"`, `role="tabpanel"` — вкладки (нативного аналога нет)
- `role="img"` — SVG или набор элементов, который передаёт смысл как изображение

Не дублируем ролями нативную семантику: `<nav>`, `<main>`, `<header>`, `<footer>`,
`<dialog>`, `<button>` уже имеют свои роли.

### ARIA-состояния и свойства

| Атрибут | Назначение |
|---------|------------|
| `aria-expanded="true\|false"` | Раскрываемый блок открыт или закрыт |
| `aria-selected="true\|false"` | Выбранная вкладка |
| `aria-pressed="true\|false"` | Кнопка-переключатель |
| `aria-checked="true\|false"` | Состояние своего переключателя (если нельзя нативный checkbox) |
| `aria-current="page\|step\|true"` | Текущий элемент в наборе (меню, шаги, пагинация) |
| `aria-invalid="true"` | Поле с ошибкой |
| `aria-busy="true"` | Область или кнопка в состоянии загрузки |
| `aria-hidden="true"` | Скрыть декоративный элемент из дерева доступности |
| `aria-label` | Доступное имя, когда видимой подписи нет |
| `aria-labelledby` | Ссылка на видимый элемент, который подписывает этот |
| `aria-describedby` | Ссылка на элемент с описанием (подсказка, ошибка) |
| `aria-controls` | Ссылка на элемент, которым управляет этот |
| `aria-live="polite"` | Объявлять изменения содержимого, не прерывая пользователя |

Правила:

- `aria-label` не дублирует видимый текст — если подпись видна, используем `aria-labelledby`
- Не добавляем `aria-label` на `<div>` или `<span>` без роли
- Не ставим `aria-hidden="true"` на фокусируемые элементы и на их предков
- Ссылке, которая ведёт на другую страницу или якорь, `role="button"` не нужен — это ссылка;
  для действия на странице используем `<button>`

### Навигация и ориентиры

На каждой странице чётко заданы ориентиры для навигации скринридером:

- Один `<header>` верхнего уровня
- Один `<main>`
- Один `<footer>` верхнего уровня
- Если блоков `<nav>` больше одного, у каждого уникальная подпись:
    ```html
    <nav aria-label="Основная навигация">...</nav>
    <nav aria-label="Навигация в подвале">...</nav>
    ```
- Текущий пункт меню отмечается `aria-current="page"` (для якорного меню лендинга — `aria-current="true"`)

---

## Интерактивные компоненты

### Кнопки и ссылки

- `<button>` — запускает действие (отправить форму, открыть модальное окно, переключить состояние)
- `<a href="...">` — переход по URL или якорю
- `<a>` без `href` для действий не используем — нужен `<button>`
- `<div>` и `<span>` интерактивными не делаем

### Модальные окна / диалоги

Только нативный `<dialog>`, открытый через `showModal()`: браузер сам делает остальную
страницу неактивной, удерживает фокус, закрывает окно по Escape и возвращает фокус
на элемент, который его открыл.

```html
<button class="btn btn--primary" type="button" data-modal-open="order-modal">
    Оформить заказ
</button>

<dialog class="modal" id="order-modal" aria-labelledby="order-modal-title">
    <h2 class="modal__title" id="order-modal-title">Оформление заказа</h2>
    <p class="modal__text">Содержимое окна.</p>
    <button class="modal__close" type="button" aria-label="Закрыть окно" data-modal-close>
        <svg class="icon" aria-hidden="true" focusable="false" width="24" height="24">
            <use href="/assets/icons/sprite.svg#icon-close"></use>
        </svg>
    </button>
</dialog>
```

Правила:

- Только `<dialog>` + `showModal()`; `role="dialog"` и `aria-modal` вручную не ставим
- `aria-labelledby` указывает на заголовок диалога
- У кнопки закрытия понятный `aria-label`, если в ней нет видимого текста

### Вкладки

```html
<div class="tabs" data-tabs>
    <div class="tabs__list" role="tablist" aria-label="Способы доставки">
        <button class="tabs__tab" type="button" role="tab" id="tab-courier"
            aria-selected="true" aria-controls="panel-courier">Курьер</button>
        <button class="tabs__tab" type="button" role="tab" id="tab-pickup"
            aria-selected="false" aria-controls="panel-pickup" tabindex="-1">Самовывоз</button>
    </div>
    <div class="tabs__panel" role="tabpanel" id="panel-courier" aria-labelledby="tab-courier" tabindex="0">...</div>
    <div class="tabs__panel" role="tabpanel" id="panel-pickup" aria-labelledby="tab-pickup" tabindex="0" hidden>...</div>
</div>
```

- Активная вкладка — `aria-selected="true"`, остальные — `tabindex="-1"`
- Между вкладками переключаемся стрелками, Home и End

### Раскрывающийся блок (аккордеон, FAQ)

По умолчанию — нативные `<details>` и `<summary>`, без JS:

```html
<details class="faq__item">
    <summary class="faq__question">Сколько стоит доставка?</summary>
    <div class="faq__answer">
        <p>Ответ на вопрос.</p>
    </div>
</details>
```

Кнопка с `aria-expanded` — только если `<details>` не подходит (например, нужна анимация высоты):

```html
<h3 class="accordion__heading">
    <button class="accordion__trigger" type="button" aria-expanded="false"
        aria-controls="accordion-panel-1" data-accordion-trigger>Заголовок</button>
</h3>
<div class="accordion__panel" id="accordion-panel-1" hidden>Содержимое</div>
```

---

## Ссылки

Правила:

- Текст ссылки описывает, куда она ведёт — никаких одиноких «нажмите здесь» или «подробнее»
- Если визуально нужен общий текст, добавляем скрытый контекст:
    ```html
    <a href="/menu/espresso">
        Подробнее <span class="sr-only">об эспрессо</span>
    </a>
    ```
- Внешние ссылки сообщают, что откроются в новой вкладке:
    ```html
    <a href="https://example.com" target="_blank" rel="noopener noreferrer">
        Сайт партнёра <span class="sr-only">(откроется в новой вкладке)</span>
    </a>
    ```
- `target="_blank"` — всегда в паре с `rel="noopener noreferrer"`
- Телефоны и почта — ссылками `tel:` и `mailto:`

---

## Таблицы

`<table>` — только для табличных данных, никогда для вёрстки.

```html
<table class="price-table">
    <caption>Цены на напитки</caption>
    <thead>
        <tr>
            <th scope="col">Напиток</th>
            <th scope="col">Цена</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <th scope="row">Эспрессо</th>
            <td>150 ₽</td>
        </tr>
    </tbody>
</table>
```

Правила:

- `<caption>` обязателен — описывает назначение таблицы
- `<thead>` и `<tbody>` обязательны
- Ячейки заголовков — `<th>` со `scope="col"` или `scope="row"`
- В сложных таблицах ячейки связываются атрибутами `id` + `headers`
- Широкая таблица на мобильных прокручивается внутри обёртки, а не ломает страницу

---

## Именование и атрибуты

### Классы

- Именование по BEM, согласованно с правилами CSS
- Классы описывают смысл, а не внешний вид
- Никаких случайных сокращений

### ID

- ID уникальны в пределах страницы
- ID нужны для: подписей (`for`/`id`), ссылок ARIA, якорных ссылок, целей `data-*`-хуков (`data-modal-open="order-modal"`)
- ID не используем для стилей

### Data-атрибуты

- `data-*` — для JS-хуков и передачи параметров в JS
- `data-*` не используем как триггеры стилей — для этого классы

### JS-хуки

- Элементы для JavaScript находим по атрибутам `data-*` (основной способ) или по классам с префиксом `js-*`
- JS-поведение никогда не вешаем на классы оформления
    ```html
    <!-- Правильно -->
    <button class="btn btn--primary" type="button" data-modal-open="order-modal">
        Оформить заказ
    </button>
    ```

---

## Производительность

- `loading="lazy"` — для изображений и iframe ниже первого экрана
- `<link rel="preload">` — для критичных ресурсов первого экрана (основной шрифт), если нужно
- Без огромных DOM-деревьев — вложенность в разумных пределах
- Не выводим невидимую или дублирующую разметку ради вёрстки
- `<template>` — для повторяющихся структур, которые рендерит JS

---

## Правила для ИИ

ИИ обязан:

- верстать семантически: выбирать элемент по смыслу контента, а не по виду
- использовать `<div>` и `<span>` только там, где нет подходящего семантического элемента
- добавлять `alt` ко всем изображениям (пустой `alt=""` — только для декоративных)
- использовать ARIA-атрибуты, когда нативной семантики недостаточно
- делать формы доступными: парные подписи, сообщения об ошибках через `aria-describedby`
- использовать `aria-label` / `aria-labelledby`, когда видимой подписи нет
- сохранять доступность всех интерактивных элементов с клавиатуры
- использовать `<button>` для действий и `<a href>` для навигации
- задавать `width` и `height` у элементов `<img>`
- добавлять атрибут `lang` к `<html>`

ИИ запрещено:

- делать `<div>` или `<span>` интерактивными элементами
- ставить `aria-hidden="true"` на фокусируемые элементы
- пропускать уровни заголовков
- использовать placeholder вместо подписи
- использовать `<table>` для вёрстки
- добавлять `role="button"` ссылкам
- использовать значения `tabindex` больше 0
- использовать `target="_blank"` без `rel="noopener noreferrer"`
- добавлять лишнюю ARIA, которая дублирует нативную семантику
- писать неверный или бессмысленный текст `alt`
- использовать устаревшие HTML-теги, `<b>` и `<i>`

---

## Definition of Done

HTML готов, когда:

- структура документа валидна и начинается с `<!DOCTYPE html>`
- есть `lang`, `charset`, `viewport` и `description`
- CSS и JS подключены через `asset()`
- иерархия заголовков логична и последовательна
- все семантические теги использованы по назначению, `<div>`/`<span>` — только для раскладки
- у всех изображений есть `alt` и атрибуты размеров
- у всех полей формы есть парные `<label>`, у POST-форм — CSRF-токен, у публичных — `form-shield.tpl`
- ARIA там, где нужна, использована правильно
- все интерактивные элементы доступны с клавиатуры
- нет таблиц для вёрстки
- у ссылок понятный текст
- внешние ссылки используют `rel="noopener noreferrer"`
- разметка проходит валидацию W3C HTML
- разметка проходит базовую проверку доступности (axe, WAVE или аналог)
