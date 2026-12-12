# Стиль кода — JS

## Назначение

Этот файл задаёт правила JavaScript в проекте.
Цель — простой, модульный, читаемый и предсказуемый JS-код как при ручной разработке, так и при разработке с ИИ.

## Стек

- Нативный JavaScript (ES2020+)
- ES modules (`import` / `export`)
- Без jQuery
- Без React / Vue / Angular / Alpine и любых фронтенд-фреймворков
- Без TypeScript
- Без внешних JS-библиотек
- Без сторонних сборщиков и транспиляторов (Webpack, Vite, Babel и т. п.) — сборка только
  собственным `bin/build-assets.php` (раздел «Сборка»)
- Без инлайн-JS в HTML (`onclick`, `onchange` и т. п.)
- Сначала нативные возможности HTML (`<dialog>`, `<details>`, валидация форм), JS — только там, где их не хватает

---

## Структура файлов

Весь JavaScript лежит в:

```
assets/js/
├── main.js              ← точка входа сборки, импортирует и инициализирует все модули
├── modules/
│   ├── modal.js         ← открытие и закрытие модальных окон (<dialog>)
│   ├── tabs.js          ← логика вкладок
│   ├── accordion.js     ← раскрывающиеся блоки, если не подходит <details>
│   ├── form.js          ← общее поведение форм (отправка, ошибки, состояния)
│   ├── form-shield.js   ← свежесть токена защиты от ботов (docs/modules/form-shield.md)
│   ├── upload.js        ← интерфейс загрузки файлов
│   ├── notify.js        ← уведомления / всплывающие сообщения
│   └── ...              ← по одному файлу на функциональность
```

Правила:

- Один файл — одна ответственность
- Один модуль — одна фича или компонент
- Не смешивать несвязанную логику в одном файле
- `main.js` только импортирует и вызывает init-функции — своей логики в нём нет
- Новая функциональность — новый файл модуля

---

## main.js

`main.js` — единственная точка входа. В HTML подключается не он сам, а собранный файл:
`<script type="module" src="<?= e(asset('assets/js/main.js')) ?>"></script>` в `<head>`
(см. `docs/specs/html.md`, «Структура документа»).

```js
import { initNotify } from './modules/notify.js';
import { initModal } from './modules/modal.js';
import { initTabs } from './modules/tabs.js';
import { initAccordion } from './modules/accordion.js';
import { initForms } from './modules/form.js';
import { initUpload } from './modules/upload.js';

document.addEventListener('DOMContentLoaded', () => {
    initNotify();
    initModal();
    initTabs();
    initAccordion();
    initForms();
    initUpload();
});
```

Правила:

- Все init-вызовы — внутри `DOMContentLoaded`
- В `main.js` нет встроенной логики — только импорты и init-вызовы
- Каждый модуль сам проверяет, есть ли его элементы на странице, прежде чем работать

## Сборка (`assets/build/main.js`)

Страницы не грузят `main.js` и его модули по одному: `bin/build-assets.php`
собирает граф импортов от `main.js` в `assets/build/main.js`, каждый модуль —
в своей области видимости, а `asset('assets/js/main.js')` отдаёт его с хэшем
содержимого `?v=`. Билд хранится в git и коммитится вместе с изменением
(`docs/modules/assets-build.md`).

- Модуль попадает в билд, только если его импортирует `main.js` или
  другой импортированный модуль
- Импорты и экспорты — только в формах, которые понимает сборщик, с начала
  строки:
    - `import { a, b as c } from './x.js';` (фигурные скобки на несколько строк — можно), `import './x.js';`
    - `export function`, `export async function`, `export const`, `export class`
    - ленивая загрузка — `import('./path.js')` со строковым литералом, не с переменной;
      файл остаётся отдельным и получает свой `?v=`
- Не поддерживается, сборка падает с указанием файла и строки: `export default`,
  `export { … }`, `export … from`, `import x from`, `import * as`,
  `export let` / `export var`, `import()` с переменной, `import.meta`,
  циклические импорты
- `assets/build/` руками не правится никогда. В dev билд пересобирается при
  открытии страницы; перед коммитом запусти `php bin/build-assets.php`

---

## Структура модуля

Каждый модуль строится по этому образцу:

```js
// modules/modal.js

/**
 * Модальные окна на нативном <dialog>: открытие по data-modal-open, закрытие по data-modal-close.
 * Фокус, Escape и неактивность остальной страницы обеспечивает showModal().
 */

export function initModal() {
    const triggers = document.querySelectorAll('[data-modal-open]');
    if (!triggers.length) return;

    triggers.forEach((trigger) => {
        trigger.addEventListener('click', () => openModal(trigger.dataset.modalOpen));
    });

    document.addEventListener('click', handleCloseClick);
}

function openModal(id) {
    const modal = document.getElementById(id);
    if (!(modal instanceof HTMLDialogElement)) return;

    modal.showModal();
}

function handleCloseClick(event) {
    const closeButton = event.target.closest('[data-modal-close]');
    if (!closeButton) return;

    closeButton.closest('dialog')?.close();
}
```

Правила:

- Каждый модуль экспортирует одну главную функцию `init*`
- Внутренние вспомогательные функции не экспортируются, если не используются в других модулях
  (как `notify()` из `notify.js`)
- В начале модуль защищается от отсутствующих DOM-элементов: `if (!element) return;`
- Каждый модуль самодостаточен — не зависит от глобальных переменных других модулей
- Зависимости между модулями — только через явный `import`

---

## Именование

### Файлы

- `kebab-case` для всех имён файлов: `modal.js`, `file-upload.js`, `price-calculator.js`

### Переменные и функции

- `camelCase` для переменных и функций
- Имя ясно говорит, что хранит переменная или что делает функция
- Никаких случайных сокращений

Хорошо:

```js
const modalTrigger = document.querySelector('[data-modal-open]');
function openModal(id) { ... }
function closeDropdown(dropdown) { ... }
function showFieldError(field, message) { ... }
```

Плохо:

```js
const el = document.querySelector('[data-modal-open]');
function handle(x) { ... }
function run() { ... }
function process() { ... }
```

### Константы

- `UPPER_SNAKE_CASE` для настоящих констант (значений, которые никогда не меняются):

```js
const MAX_FILE_SIZE = 5 * 1024 * 1024; // 5 МБ
const ALLOWED_TYPES = ['image/jpeg', 'image/png', 'image/webp'];
```

### Data-атрибуты как JS-хуки

- Элементы из JS находим по атрибутам `data-*` (основной способ) или по классам с префиксом `js-*`;
  классы оформления как JS-хуки не используем:

```html
<button class="btn btn--primary" type="button" data-modal-open="order-modal">Оформить заказ</button>
```

```js
document.querySelectorAll('[data-modal-open]'); // правильно
document.querySelectorAll('.btn--primary');     // неправильно — класс оформления как JS-хук
```

---

## Функции

Правила:

- Одна функция — одна ответственность
- Функции короткие и сфокусированные
- Ранний возврат вместо глубокой вложенности
- Передавать только нужные аргументы
- Возвращать предсказуемый результат
- По возможности избегать побочных эффектов внутри функций

Хорошо:

```js
function getFieldError(field) {
    return document.getElementById(`${field.id}-error`);
}

function showFieldError(field, message) {
    const error = getFieldError(field);
    if (!error) return;

    error.textContent = message;
    field.setAttribute('aria-invalid', 'true');
}

function clearFieldError(field) {
    const error = getFieldError(field);
    if (!error) return;

    error.textContent = '';
    field.removeAttribute('aria-invalid');
}
```

Плохо:

```js
function handleEverything(event) {
    // 80 строк вперемешку: валидация, DOM, fetch и состояние
}
```

---

## Работа с DOM

Правила:

- Элемент ищем один раз и сохраняем в переменную — не запрашиваем один и тот же элемент повторно
- Перед работой с элементом всегда проверяем, что он существует
- Не меняем DOM внутри циклов, если изменения можно сделать пачкой
- Текст вставляем через `textContent`; `innerHTML` с данными не используем (риск XSS),
  для повторяющейся разметки — `<template>` и `cloneNode`
- Показываем и скрываем элементы атрибутом `hidden` — не инлайн-стилем и не `aria-hidden`

```js
// Нашли один раз, проверили, используем
const form = document.querySelector('[data-form]');
if (!form) return;

// Показать / скрыть
element.hidden = false;
element.hidden = true;

// Визуальное состояние — классом is-*
element.classList.add('is-active');
element.classList.remove('is-active');
element.classList.toggle('is-open', isOpen);
```

Классы состояния:

- Классы состояния, которые переключает JS, — с префиксом `is-*`: `is-active`, `is-open`, `is-loading`, `is-error`
- Классы состояния — только для визуального отображения; логическое состояние хранится в ARIA- или data-атрибутах

---

## Обработка событий

Правила:

- События вешаем через `addEventListener` — никогда через инлайн-атрибуты HTML
- Для динамических и повторяющихся элементов предпочитаем делегирование событий
- Обработчики, которые больше не нужны, всегда снимаем (выпадающие меню, попапы)
- Если обработчик нужно снять — именованная функция, а не анонимная
- Для частых событий (`scroll`, `resize`, `input`) — `{ passive: true }`, где это возможно,
  и ограничение частоты (`requestAnimationFrame` или задержка)

```js
// Делегирование событий — для списков и повторяющихся элементов
list.addEventListener('click', (event) => {
    const item = event.target.closest('[data-item]');
    if (!item) return;

    selectItem(item);
});

// Именованная функция для снимаемого обработчика
function handleDropdownKeydown(event) {
    if (event.key === 'Escape') closeDropdown();
}

document.addEventListener('keydown', handleDropdownKeydown);
// при закрытии меню:
document.removeEventListener('keydown', handleDropdownKeydown);
```

---

## Формы

Поведение форм на клиенте — только улучшение интерфейса.
Настоящая валидация — на сервере, в PHP.

За что отвечает JS в формах:

- Показывать и скрывать ошибки валидации из ответа сервера
- Давать подсказки к полям на лету (не блокируя)
- Управлять состоянием загрузки во время отправки
- Отправлять форму через `fetch`, если нужно; без JS форма отправляется обычным POST

```js
// modules/form.js

import { notify } from './notify.js';

export function initForms() {
    const forms = document.querySelectorAll('[data-form]');
    if (!forms.length) return;

    forms.forEach((form) => {
        form.addEventListener('submit', handleSubmit);
    });
}

async function handleSubmit(event) {
    event.preventDefault();
    const form = event.currentTarget;

    clearFormErrors(form);
    setFormLoading(form, true);

    try {
        const response = await fetch(form.action, {
            method: 'POST',
            headers: { Accept: 'application/json' },
            body: new FormData(form),
        });

        // 422 — ожидаемый ответ с ошибками валидации, остальные не-2xx — сбой
        if (!response.ok && response.status !== 422) {
            throw new Error(`Server error: ${response.status}`);
        }

        const result = await response.json();

        if (!result.success) {
            showFormErrors(form, result.errors);
            return;
        }

        handleFormSuccess(form, result.data);
    } catch (error) {
        console.error('Form submit failed:', error);
        notify('Не удалось отправить форму. Попробуйте ещё раз.', 'error');
    } finally {
        setFormLoading(form, false);
    }
}

function setFormLoading(form, isLoading) {
    const submitButton = form.querySelector('[type="submit"]');
    if (!submitButton) return;

    submitButton.disabled = isLoading;
    submitButton.setAttribute('aria-busy', String(isLoading));
    form.classList.toggle('is-loading', isLoading);
}

function showFormErrors(form, errors = {}) {
    let firstInvalidField = null;

    Object.entries(errors).forEach(([name, message]) => {
        const field = form.elements.namedItem(name);
        if (!(field instanceof HTMLElement)) return;

        showFieldError(field, message);
        firstInvalidField ??= field;
    });

    firstInvalidField?.focus();
}
```

Правила:

- Ошибки показываются рядом с полем (`{id поля}-error`) и на поле ставится `aria-invalid="true"`
- После неудачной отправки фокус переходит на первое поле с ошибкой
- На время отправки кнопка блокируется, повторная отправка невозможна
- Токен CSRF уходит вместе с формой из скрытого поля — `FormData` берёт его сам
- Перед `fetch` публичной формы `handleSubmit` вызывает `await ensureFreshFormToken(form)`
  из `form-shield.js`: на давно открытой странице модуль берёт новый токен и выдерживает паузу
  ([form-shield.md](../modules/form-shield.md)). Поле-ловушку JS не трогает и не очищает
- Тихий отказ приходит как успех (200, `success: true`); если в `data` есть `redirect` —
  переходим по нему, цель аналитики на клиенте не отправляем, её засчитывает страница «Спасибо»

---

## Fetch / асинхронность

Правила:

- Все асинхронные запросы — через `fetch`, без XMLHttpRequest
- Всегда `async/await` — без голых цепочек `.then()`
- `fetch` всегда оборачиваем в `try/catch`
- Перед чтением тела ответа проверяем `response.ok`; единственное исключение — `422` с ошибками валидации
- Всегда обрабатываем состояние загрузки (блокируем кнопку, показываем индикатор)
- Ошибки всегда обрабатываем с видимым пользователю откликом
- Запросы, которые могут устареть (поиск, фильтры), отменяем через `AbortController`

```js
async function fetchJson(url, options = {}) {
    const response = await fetch(url, {
        ...options,
        headers: { Accept: 'application/json', ...options.headers },
    });

    if (!response.ok) {
        throw new Error(`Server error: ${response.status}`);
    }

    return response.json();
}
```

Формат ответа сервера — JSON (см. `docs/specs/php.md`, «JSON-ответы»):

- успех — HTTP 200, `{ "success": true, "data": { ... } }`
- ошибки валидации — HTTP 422, `{ "success": false, "errors": { "поле": "сообщение" } }`
- прочие ошибки — HTTP 4xx/5xx, `{ "success": false, "errors": { "form": "сообщение" } }`

---

## Уведомления / всплывающие сообщения

Сообщения для пользователя (успех, ошибка, информация) идут через центральный модуль notify:

```js
// modules/notify.js

const NOTIFY_TIMEOUT = 5000;

let container = null;

export function initNotify() {
    container = document.createElement('div');
    container.className = 'notify-list';
    container.setAttribute('aria-live', 'polite');
    document.body.append(container);
}

export function notify(message, type = 'info') {
    if (!container) initNotify();

    const toast = document.createElement('p');
    toast.className = `notify notify--${type}`;
    toast.textContent = message;
    container.append(toast);

    setTimeout(() => toast.remove(), NOTIFY_TIMEOUT);
}
```

Правила:

- Все уведомления на странице — через `notify.js`
- У контейнера уведомлений обязателен `aria-live="polite"`; у отдельных сообщений своих live-ролей нет
- Всплывающие сообщения исчезают сами по таймауту
- Ошибки валидации полей показываются у полей, а не уведомлением
- Не используем `alert()`, `confirm()` и `prompt()`

---

## Обработка ошибок

Правила:

- Ошибки никогда не глушим молча — всегда логируем или показываем
- `console.error()` — для неожиданных технических ошибок
- Ошибки для пользователя — через `notify()` или отклик в самой форме
- Не показываем пользователю стек вызовов и внутренние ошибки
- Аккуратно обрабатываем сбои сети (нет интернета, сервер недоступен)

```js
// Так не делать:
try {
    await fetchJson('/api/items');
} catch (error) {
    // молча проигнорировано ← неправильно
}

// Правильно:
try {
    await fetchJson('/api/items');
} catch (error) {
    console.error('Failed to load items:', error);
    notify('Не удалось загрузить данные. Попробуйте ещё раз.', 'error');
}
```

---

## Доступность в JS

Правила:

- Все динамически добавленные интерактивные элементы доступны с клавиатуры
- Модальные окна — только `<dialog>` + `showModal()`: перенос и удержание фокуса, Escape
  и возврат фокуса на кнопку-открыватель браузер делает сам; свою ловушку фокуса не пишем
- Свои раскрывающиеся элементы (меню, аккордеон) закрываются по Escape и возвращают фокус на кнопку
- Изменения состояния отражаем через `aria-expanded`, `aria-selected`, `aria-pressed`, `aria-busy`, `aria-invalid`
- Динамические обновления контента объявляются через области `aria-live`
- Не убираем обводку фокуса из JS
- Анимации из JS учитывают `prefers-reduced-motion`:

```js
const prefersReducedMotion = window.matchMedia('(prefers-reduced-motion: reduce)').matches;

element.scrollIntoView({ behavior: prefersReducedMotion ? 'auto' : 'smooth' });
```

---

## Что мы не используем

- Без jQuery
- Без фронтенд-фреймворков (React, Vue, Alpine и т. п.)
- Без внешних JS-библиотек
- Без TypeScript
- Без сторонних сборщиков и транспиляторов
- Без `eval()` и `new Function()`
- Без `document.write()`
- Без `innerHTML` с данными пользователя или сервера
- Без инлайн-обработчиков событий в HTML
- Без `var` — только `const` и `let`
- Без глобальных переменных — всё внутри модулей
- Без `alert()`, `confirm()`, `prompt()`

---

## Правила для ИИ

ИИ обязан:

- выносить каждую новую функциональность в отдельный файл модуля в `assets/js/modules/`
- экспортировать функцию `init*` из каждого модуля
- импортировать и вызывать все init-функции в `main.js`
- в начале каждой init-функции защищаться от отсутствующих DOM-элементов
- использовать `const` и `let` — никогда `var`
- использовать `async/await` для всех асинхронных операций
- оборачивать вызовы fetch в `try/catch`
- использовать атрибуты `data-*` как JS-хуки — не классы оформления
- синхронизировать ARIA-атрибуты состояния с изменениями состояния в JS
- оборачивать вызовы в `main.js` в `DOMContentLoaded`
- сначала использовать нативные элементы HTML (`<dialog>`, `<details>`), а JS — только для недостающего

ИИ не должен:

- писать логику прямо в `main.js`
- смешивать несколько фич в одном файле модуля
- использовать jQuery, любой JS-фреймворк или внешнюю библиотеку
- использовать инлайн-обработчики событий в HTML
- использовать `var`
- использовать глобальные переменные вне модулей
- использовать `alert()`, `confirm()`, `prompt()`
- молча глушить ошибки
- использовать классы оформления как JS-селекторы для поведения
- переписывать несвязанные модули при реализации новой фичи

---

## Definition of Done

JavaScript готов, когда:

- каждая фича живёт в своём файле модуля в `assets/js/modules/`
- каждый модуль экспортирует функцию `init*`
- все модули импортированы и инициализированы в `main.js` внутри `DOMContentLoaded`
- модули защищены от отсутствующих элементов на страницах, где они не нужны
- везде `const` / `let` — никакого `var`
- нет глобальных переменных и логики вне модулей
- асинхронные операции используют `async/await` с `try/catch`
- ARIA-атрибуты обновляются синхронно с состоянием в JS
- все интерактивные элементы остаются доступны с клавиатуры
- `alert()`, `confirm()`, `prompt()` не используются
- в консоли браузера нет ошибок, сборка `php bin/build-assets.php` проходит без ошибок
- код читаемый, прямолинейный и поддерживается вручную
