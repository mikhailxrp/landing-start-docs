---
name: seo
description: "Шаг 7 пути проекта: довести SEO по docs/specs/seo.md — title/description/canonical/Open Graph/JSON-LD на всех публичных страницах, картинка превью 1200×630 из шаблона, robots.txt, sitemap.xml, llms.txt и llms-full.txt из приложения, закрытие админки от индексации, иконки веб-приложения. Запускай по команде /seo ($seo) после /admin (или /landing, если админки нет)."
---

# /seo — SEO, превью ссылок, файлы для поисковиков и ИИ

Шаг 7 из [docs/workflow.md](../../../docs/workflow.md). Результат — каждая публичная
страница проходит DoD `docs/specs/seo.md`, приложение отдаёт `robots.txt`, `sitemap.xml`,
`llms.txt`, `llms-full.txt`, у сайта есть превью ссылки и иконки.

## Что читать

- `AGENTS.md`, `docs/workflow.md` («Как агент проходит шаг»), статус шагов 1–6
- `docs/specs/seo.md` — главное для этого шага
- `docs/design/og-image/README.md` и `og-image.html`, `docs/modules/web-app.md`
- `docs/product/product.md` (факты для JSON-LD), `docs/product/landing-content.md` (title,
  description, первый экран), `docs/design/direction.md` (цвета и шрифты превью)
- `config/routes.php`, layout публичных страниц

## Порядок

Каждый пункт — отдельная часть с проверкой; между частями можно коммитить.

1. **Список публичных страниц.** Все маршруты для людей — с `'public' => true`;
   служебные («спасибо», ошибки) — с `noindex` страницы; `/admin` — нет в списке.
2. **`<head>`.** Убрать заглушки `TODO /seo`: title, description, canonical, Open Graph,
   `twitter:card` у каждой публичной страницы. JSON-LD — точный тип schema.org,
   данные из `product.md` и из тех же записей БД, что на странице, через `jsonLd()`.
3. **Картинка превью.** Заполнить `og-image.html` текстами первого экрана, цветами
   и шрифтами из `direction.md`; написать `bin/build-og-image.php` по README; собрать
   `assets/img/og-image.jpg`. Если у записей есть свои страницы с фото — пресет `og`.
4. **Файлы для поисковиков и ИИ.** `app/services/seo-files.php` и маршруты `/robots.txt`,
   `/sitemap.xml`, `/llms.txt`, `/llms-full.txt` по таблице в `seo.md`, с учётом `noindex`.
   Описание — `docs/modules/seo-files.md`, строка в таблице «Модули» `AGENTS.md`.
5. **Админка закрыта.** Проверить все способы из `seo.md`, «Админка — всегда».
6. **Веб-приложение.** Знак проекта вместо заглушки, PNG-иконки, манифест — по `web-app.md`.
7. **Факты.** Пройти страницу как ИИ-агент: адрес, часы, цены, ответы FAQ — текстом в HTML,
   H2 отвечают на вопросы, у секций есть `id`.

## Конец шага

1. Пройди DoD шага 7 в `docs/workflow.md` и DoD `seo.md`.
2. Ответ — в формате `AGENTS.md`. В «Что проверить вручную»: открыть четыре адреса файлов;
   `og-image.jpg` глазами; JSON-LD главной — в [validator.schema.org](https://validator.schema.org);
   заголовки ответа `/admin/login` в DevTools → Network; добавить сайт на экран «Домой»
   с телефона (локально — по IP в той же сети).
3. Отдельным абзацем: **«SEO готово? Если да — отмечу шаг 7 в статусе, следующая команда —
   `/deploy`: сборка `dist/`, проверка и выгрузка на хостинг.»**
4. Следующий шаг сам не начинай. После подтверждения — обнови «Статус проекта», предложи
   коммит, назови команду.
