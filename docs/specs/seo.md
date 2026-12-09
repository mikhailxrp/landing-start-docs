# SEO, превью ссылок и файлы для поисковиков и ИИ-агентов

Цель — чтобы поисковики и ИИ-агенты (ChatGPT, Claude, Perplexity, Алиса, Google AI)
правильно понимали, что это за бизнес, цитировали точные факты (адрес, часы, цены),
а служебные страницы и админка в поиск не попадали.

Основная работа — шаг `/seo` ([docs/workflow.md](../workflow.md)), но `<head>` закладывается
уже на шаге `/scaffold`, а проверка перед публикацией — в сборке `dist/`
([deploy.md](deploy.md)).

## Настройки — `config/app.php`

```php
'site_url' => 'https://example.ru', // без слэша и пути в конце; пусто — домена ещё нет
'noindex'  => true,                 // весь сайт закрыт от поиска (тестовый адрес, нет домена)
'env'      => 'dev',                // dev | prod
```

Значения для сервера — в `config/local.php` на сервере (не в git и не в `dist/`), он
переопределяет `config/app.php`.

## Публичная страница или служебная

| Страница | Индексируется | В `sitemap.xml` и `llms.txt` |
|----------|---------------|------------------------------|
| Лендинг, политика конфиденциальности, другие страницы для людей | Да (если не включён `noindex` сайта) | Да |
| «Спасибо за заявку», результаты поиска, страницы ошибок | Нет — `noindex` страницы | Нет |
| Всё под `/admin`, включая вход | Нет — никогда | Нет |
| JSON-обработчики форм | Нет (`X-Robots-Tag`) | Нет |

Список публичных страниц — **один** на проект: маршруты в `config/routes.php` с пометкой
`'public' => true` (плюс записи из БД, если у них есть свои страницы). Из него строятся
`sitemap.xml`, `llms.txt` и SEO-проверка сборки. Новая публичная страница без этой пометки —
ошибка.

## `<head>` публичной страницы

Layout выводит `<head>` из данных, которые готовит контроллер; адреса — абсолютные
от `site_url` (если он пуст — относительные, `canonical` и `og:url` не выводятся).
Все значения — через `e()`.

```html
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1">
    <title>Кофе с собой за 3 минуты — Название</title>
    <meta name="description" content="…">
    <link rel="canonical" href="https://example.ru/">
    <!-- только если страница или весь сайт закрыты: -->
    <meta name="robots" content="noindex, nofollow">

    <meta property="og:type" content="website">
    <meta property="og:site_name" content="Название">
    <meta property="og:locale" content="ru_RU">
    <meta property="og:title" content="…">
    <meta property="og:description" content="…">
    <meta property="og:url" content="https://example.ru/">
    <meta property="og:image" content="https://example.ru/assets/img/og-image.jpg">
    <meta property="og:image:width" content="1200">
    <meta property="og:image:height" content="630">
    <meta property="og:image:alt" content="…">
    <meta name="twitter:card" content="summary_large_image">

    <link rel="icon" href="/assets/icons/favicon.svg" type="image/svg+xml">
    <link rel="apple-touch-icon" href="/assets/icons/apple-touch-icon.png">
    <link rel="manifest" href="/manifest.webmanifest">
    <meta name="theme-color" content="#…">

    <link rel="stylesheet" href="<?= e(asset('assets/css/main.css')) ?>">
    <script type="module" src="<?= e(asset('assets/js/main.js')) ?>"></script>

    <script type="application/ld+json"><?= jsonLd($structuredData) ?></script>
</head>
```

Правила:

- `<title>` до 70 символов, уникальный: «Что — Название». Description 50–160 символов: факт + выгода.
  Тексты главной — из `landing-content.md`, раздел «Title и description главной».
- Ровно один `<h1>`, у всех `<img>` есть `alt`.
- **`og:image` — JPG или PNG 1200×630.** Для всех страниц по умолчанию —
  `assets/img/og-image.jpg` из шаблона [docs/design/og-image/](../design/og-image/README.md).
  У записи со своей страницей и фото — пресет `og` сервиса изображений
  ([docs/design/images.md](../design/images.md)).
- Веб-приложение (иконки, манифест, `theme-color`) — [docs/modules/web-app.md](../modules/web-app.md).
- Факты в мета-тегах и превью совпадают с текстом страницы. Поменялись оффер, цена или часы
  на первом экране — поправь шаблон превью и пересобери картинку.

## JSON-LD (schema.org)

- Тип — самый точный из schema.org под бизнес: `LocalBusiness` и его подтипы
  (`CafeOrCoffeeShop`, `Restaurant`, `Store`…), `Organization`, `Product`, `Service`, `Event`;
  для блока вопросов — дополнительно `FAQPage`.
- Для местного бизнеса: название, адрес, телефон, часы (`openingHoursSpecification`),
  цены или `priceRange`, карта (`hasMap`), `sameAs` (соцсети, карточки на картах).
- **Данные — из того же источника, что и текст страницы.** Если контакты, часы или цены
  правятся в админке, JSON-LD собирается из тех же записей БД функцией-хелпером, а не пишется
  в шаблоне руками. Тогда после сохранения в админке страница и JSON-LD не расходятся.
- Массив кодируется хелпером `jsonLd()`:
  `json_encode($data, JSON_UNESCAPED_UNICODE | JSON_UNESCAPED_SLASHES | JSON_HEX_TAG | JSON_THROW_ON_ERROR)`.
  `JSON_HEX_TAG` обязателен: без него `</script>` в данных из админки ломает страницу
  (и это XSS). `e()` к JSON-LD не применяется.
- JSON-LD — это данные, а не скрипт: правило «без inline-JS» на него не распространяется.
- Факты — только из `product.md` и БД, ничего не выдумывать.

## Закрытие от индексации

### Весь сайт — `noindex` в конфиге

Для тестового адреса или пока нет домена. Включён `'noindex' => true`:

- на каждой странице — `<meta name="robots" content="noindex, nofollow">`;
- каждый ответ — с заголовком `X-Robots-Tag: noindex, nofollow`;
- `/robots.txt` отдаёт `Disallow: /`;
- `/sitemap.xml`, `/llms.txt`, `/llms-full.txt` отдают 404.

Перед боевым запуском — указать `site_url`, выключить `noindex` в `config/local.php`
на сервере. Сборка `dist/` и страница входа в админку показывают предупреждение,
пока `noindex` включён.

### Админка — всегда

Независимо от настройки `noindex` все ответы под `/admin` (страница входа тоже):

- заголовок `X-Robots-Tag: noindex, nofollow` — ставится одной функцией в начале обработки
  админских маршрутов, а не в каждом контроллере;
- `<meta name="robots" content="noindex, nofollow">` в layout админки;
- `Cache-Control: no-store` (см. [deploy.md](deploy.md), «Кеширование»);
- `Disallow: /admin/` в `robots.txt`;
- нет ссылок на админку с публичных страниц, нет в `sitemap.xml` и `llms.txt`.

`robots.txt` — просьба, а не защита: настоящая защита админки — вход ([admin.md](admin.md)).

## Файлы для поисковиков и ИИ-агентов

Отдаются **приложением** по маршрутам, а не лежат статичными файлами: контент правится
в админке, и статичный файл, собранный перед выгрузкой, устареет после первого же
сохранения. Генерация — сервис `app/services/seo-files.php`, источник — список публичных
страниц и те же записи БД, что выводятся на страницах.

| Адрес | Что внутри |
|-------|------------|
| `/robots.txt` | `User-agent: *`, `Allow: /`, `Disallow: /admin/`, `Sitemap: {site_url}/sitemap.xml`, комментарий со ссылкой на `llms.txt`. ИИ-краулеры (GPTBot, ClaudeBot, PerplexityBot, Google-Extended) подпадают под `*`, отдельные правила не нужны. При `noindex` — `Disallow: /` |
| `/sitemap.xml` | Все публичные страницы; `lastmod` — дата последнего изменения данных страницы (из БД или файла шаблона) |
| `/llms.txt` | Стандарт [llmstxt.org](https://llmstxt.org): `# название`, `> описание`, список страниц и разделов (`<section id>` с `<h2>`) со ссылками, ссылки на `llms-full.txt` и `sitemap.xml` |
| `/llms-full.txt` | Текст публичных страниц в Markdown: заголовки, абзацы, списки, цены, контакты; ссылки — абсолютные. Без скрытого (`hidden`, `aria-hidden`), без кнопок, форм и картинок |

- Ответы — `text/plain; charset=utf-8` (`robots.txt`, `llms*.txt`) и `application/xml`
  (`sitemap.xml`), кеш — `Cache-Control: public, max-age=3600`.
- `llms-full.txt` строится из отрендеренного HTML публичных страниц (`<main>` и `<footer>`),
  а не из отдельной копии текстов, чтобы не расходиться со страницами.
- **Перед публикацией** сборка `dist/` запрашивает все четыре адреса у локальной копии
  и проверяет их ([deploy.md](deploy.md), «Проверки сборки»): файлы непустые, в них нет
  `/admin`, адреса — на `site_url`.
- Свой `robots.txt` статичным файлом в корень не кладём: `.htaccess` отдаст файл вместо
  маршрута, и `noindex` перестанет работать.

## Что ещё помогает (вне кода)

- **Факты текстом, а не картинкой:** адрес, часы, цены, ответы FAQ — в HTML. То, что
  нарисовано или появляется только после JS, агенты не видят.
- **Заголовки по смыслу:** `<h2>` отвечает на вопрос человека («Доставка за 2 часа
  по городу — от 300 ₽»), а не «Доставка». Они же — оглавление в `llms.txt`.
- **У каждой `<section>` — `id`:** на разделы можно сослаться (`/#menu`).
- **Яндекс Вебмастер и Google Search Console:** подтвердить сайт (файл подтверждения —
  в `deploy/`, мета-тег — в `config/app.php`), отправить `sitemap.xml`.
- **Яндекс Бизнес и Google Business Profile:** карточка с тем же названием, адресом
  и часами, что на сайте и в JSON-LD.
- **Скорость:** один CSS и один JS со сборки, WebP с `@2x`, `loading="lazy"`, предзагрузка
  основного шрифта. Проверка — PageSpeed Insights после выгрузки.

## Definition of Done

- [ ] У каждой публичной страницы — `<title>`, description, `canonical`, Open Graph
      с `og:image` 1200×630 JPG/PNG, `twitter:card`, JSON-LD; один `<h1>`; `alt` у картинок
- [ ] Все публичные страницы отмечены `'public' => true` и есть в `/sitemap.xml` и `/llms.txt`
- [ ] Служебные страницы — с `noindex` страницы и не в `sitemap.xml`
- [ ] Ответы `/admin` (включая вход) — с `X-Robots-Tag: noindex, nofollow` и `no-store`
- [ ] `robots.txt` закрывает `/admin/`; при `noindex` сайта — `Disallow: /`
- [ ] JSON-LD валиден ([validator.schema.org](https://validator.schema.org)), факты в нём
      совпадают с текстом страницы и берутся из того же источника
- [ ] Данные из админки в JSON-LD кодируются с `JSON_HEX_TAG`
- [ ] Превью ссылки проверено (отправить ссылку себе в Telegram)
- [ ] `llms-full.txt` читается без мусора: нет меню-дублей, кнопок, скрытого текста
