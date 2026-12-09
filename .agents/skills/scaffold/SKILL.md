---
name: scaffold
description: "Шаг 4 пути проекта: собрать рабочий каркас PHP-проекта по docs/specs — фронт-контроллер, роутер, PDO/SQLite и миграции, хелперы e()/asset()/postText(), конфиг, .htaccess, сборку ассетов, токены vars.css, layout с полным <head>, шапку и подвал. Запускай по команде /scaffold ($scaffold) после /design."
---

# /scaffold — каркас проекта

Шаг 4 из [docs/workflow.md](../../../docs/workflow.md). Результат — сайт открывается
локально: пустая главная с шапкой, подвалом и правильным `<head>`, база создаётся миграциями.
Блоков лендинга и админки на этом шаге нет.

## Что читать

- `AGENTS.md`, `docs/workflow.md` («Как агент проходит шаг»), статус шагов 1–3
- `docs/specs/php.md` — структура, слои, безопасность, конфигурация
- `docs/specs/html.md`, `docs/specs/css.md`, `docs/specs/css-component-vars.md`,
  `docs/specs/theming.md`, `docs/specs/js.md` — включая разделы «Сборка»
- `docs/specs/seo.md` — `<head>`, `config/app.php`, публичные маршруты
- `docs/specs/deploy.md` — `.htaccess`, кеширование, что где живёт
- `docs/design/direction.md` — значения токенов
- `docs/product/product.md` — разделы «Админка» и «Части системы» (какие таблицы понадобятся)

## Части шага

Каркас затрагивает несколько подсистем, поэтому делается **тремя частями**. После каждой —
короткий отчёт, что сделано и как проверить, и вопрос «продолжаем?». Между частями
предложи коммит.

### 4.1. Ядро PHP

- `index.php` — фронт-контроллер; `app/core/` — запуск, роутер, PDO-подключение
  (`ERRMODE_EXCEPTION`, `FETCH_ASSOC`, без эмуляции), рендер `.tpl`.
- `config/app.php` (`site_url`, `noindex => true`, `env => 'dev'`, путь к БД),
  `config/local.php` в `.gitignore`, `config/routes.php` с пометкой `'public' => true`.
- Хелперы: `e()`, `asset()`, `postText()`, JSON-ответ, CSRF-токен, `jsonLd()`
  (`docs/specs/seo.md`); централизованные заголовки `Cache-Control` (`docs/specs/php.md`).
- Миграции: `database/migrations/001-init.sql`, `schema_migrations`, `bin/migrate.php`;
  первые таблицы — только те, что нужны уже сейчас. `docs/app/database-schema.md`.
- `deploy/.htaccess`, `deploy/uploads/.htaccess`, `deploy/data/.htaccess` по `deploy.md`.
- Локальный запуск: `php -S localhost:8090 index.php` (роутер-скрипт отдаёт существующие
  файлы как есть) — в `.claude/launch.json` и в `README.md` проекта.
- `.gitignore`: `data/*.sqlite`, `uploads/*` (кроме `.htaccess`), `config/local.php`,
  `dist/`, `site-dist-*.zip`.
- Страница 404 через layout.

### 4.2. Стили, скрипты и сборка ассетов

- `bin/build-assets.php` по разделам «Сборка» `css.md` и `js.md`; точки входа: `main.css`,
  `main.js` и (если по брифу нужна админка) `admin.css`, `admin.js`. Описание —
  `docs/modules/assets-build.md`, строка в таблице «Модули» `AGENTS.md`.
- `assets/css/base/vars.css` — токены из `direction.md`; шрифты — `assets/fonts/` +
  `@font-face`; `reset.css`, `base.css`; блоки `container`, `btn`, `section`, `skip-link`,
  `notify`; утилита `sr-only`.
- `assets/js/main.js` + `modules/notify.js`.

### 4.3. Layout и `<head>`

- `templates/layouts/` — layout публичных страниц: полный `<head>` по `seo.md`
  (title и description главной — из `landing-content.md`; OG, JSON-LD — данными-заглушками,
  помеченными `TODO /seo`), skip-link, шапка и подвал по `landing-content.md`.
- Главная по маршруту `/` — шапка, пустой `<main>`, подвал.
- `manifest.webmanifest` и знак-заглушка `assets/icons/favicon.svg` (`docs/modules/web-app.md`);
  PNG-иконки и картинка превью — на шаге `/seo`.

## Конец шага

1. Пройди DoD шага 4 в `docs/workflow.md` и DoD затронутых спек.
2. Ответ — в формате `AGENTS.md`. В «Что проверить вручную»: команда запуска и адрес;
   главная открывается без ошибок в консоли и 404; `php bin/migrate.php` создаёт базу;
   `/config/app.php` и `/data/` не открываются (если локально учитывается `.htaccess`) —
   иначе проверить на шаге `/deploy`.
3. Отдельным абзацем: **«Каркас готов? Если да — отмечу шаг 4 в статусе, следующая команда —
   `/landing <первый блок>`: вёрстка первого экрана.»**
4. Следующий шаг сам не начинай. После подтверждения — обнови «Статус проекта», предложи
   коммит, назови команду.
