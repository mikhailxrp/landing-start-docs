# Публикация проекта (`dist/`)

Как проект — лендинг, другие публичные страницы и админка — готовится к выгрузке
и выкладывается на хостинг. Шаг `/deploy` в [docs/workflow.md](../workflow.md).

Главное правило: на хостинг уходит только содержимое `dist/`, никогда не корень проекта
(там `docs/`, исходники CSS/JS, `.git`, локальная БД и конфиг разработчика). А база
и загруженные файлы на сервере сборкой **никогда не перезаписываются**.

## Что где живёт

| Что | Локально | На сервере | Как попадает на сервер |
|-----|----------|------------|------------------------|
| Код: `index.php`, `app/`, `templates/`, `config/app.php`, `config/routes.php`, `config/images.php` | Исходники | Копия | Сборкой `dist/` при каждой выгрузке |
| Собранные CSS и JS (`assets/build/`) | Билд в git | Копия | Сборкой |
| Статичная графика, иконки, шрифты, манифест | `assets/`, корень | Только используемые | Сборкой с отбором (ниже) |
| Файлы корня хостинга: `.htaccess`, файлы подтверждения поисковиков | `deploy/` | Корень сайта | Сборкой, как есть |
| Миграции БД | `database/migrations/` | Копия | Сборкой; применяются на сервере |
| Настройки сервера (`site_url`, `noindex`, `env`, почта, токены) | `config/local.php` разработчика | Свой `config/local.php` | Создаётся на сервере руками один раз; не в git и не в `dist/` |
| База SQLite | `data/*.sqlite` | Своя | Только при первой публикации — по решению пользователя (ниже) |
| Загруженные картинки | `uploads/` | Свои | Только при первой публикации — вместе с базой |
| `docs/`, `bin/`, `.agents/`, `.claude/`, исходные `assets/css/`, `assets/js/` | Есть | Нет | Никогда |

Если в `config/local.php` есть пароли или токены — он в `.gitignore`; в чате и в коммитах
их не показывать.

## Команда

```bash
php bin/build-dist.php
```

Скрипт пишет агент на шаге `/deploy` по этому файлу (шаблон даёт только правила). Каждый
запуск удаляет `dist/` и собирает заново; руками в `dist/` ничего не правится, `dist/`
не хранится в git.

## Что делает сборка

1. **Ассеты.** Запускает `bin/build-assets.php` и останавливается при ошибке.
2. **Код.** Копирует по белому списку: `index.php`, `app/`, `templates/`, `config/`
   (кроме `local.php`), `database/migrations/`, `manifest.webmanifest`, `assets/build/`.
   Всё, чего нет в списке, в `dist/` не попадает.
3. **Отбор графики.** Из `assets/img/`, `assets/icons/`, `assets/fonts/` копируются **только**
   файлы, на которые есть ссылка:
   - в шаблонах `.tpl` (`src`, `srcset`, `href`, `poster`, `content`, `data-src`, `data-srcset`);
   - в собранном CSS (`url()`), в собранном JS (строки `'/assets/…'`);
   - в `manifest.webmanifest` и в скопированных SVG (`href`, `url()`);
   - в PHP-коде `app/` и `config/` (строки `'/assets/…'` — например, заглушка для пустого фото
     или `og-image.jpg` по умолчанию).

   Неиспользуемые картинки, исходники генерации, варианты иконок в `dist/` не попадают.
   Загруженные через админку картинки (`uploads/`) сборка не трогает.
4. **Корень хостинга.** Всё из `deploy/` — в корень `dist/` как есть (`.htaccess`,
   `uploads/.htaccess`, `data/.htaccess`, файлы подтверждения Яндекс Вебмастера / Google
   Search Console). Статичные `robots.txt`, `sitemap.xml`, `llms*.txt` сюда не кладутся —
   их отдаёт приложение ([seo.md](seo.md)).
5. **Проверки сборки** (ниже). Ошибка — сборка останавливается, неполный `dist/` не выгружается.
6. **Итог.** Список файлов, размер, состояние `noindex` и `site_url`, предупреждения SEO.

### Проверки сборки

Сборка поднимает копию из `dist/` встроенным сервером (`php -S` на свободном порту,
`env=prod`, локальная БД) и проверяет её как посетитель:

- **Ссылки на файлы.** Ссылка на несуществующий локальный файл — ошибка с указанием файла,
  откуда она идёт.
- **SEO-минимум** каждой публичной страницы из списка в `config/routes.php` — по DoD
  [seo.md](seo.md): title, description, один `<h1>`, `alt`, Open Graph, `og:image` 1200×630,
  валидный JSON-LD. Замечания — предупреждения; выкладывать с ними можно только осознанно.
- **Файлы для поисковиков.** `/robots.txt`, `/sitemap.xml`, `/llms.txt`, `/llms-full.txt`
  отвечают 200, непустые, без `/admin`, адреса — на `site_url`. При `noindex` — `robots.txt`
  с `Disallow: /`, остальные — 404, и в конце крупное предупреждение «сборка предварительная».
- **Админка закрыта.** `/admin` и `/admin/login` отвечают с `X-Robots-Tag: noindex` и
  `Cache-Control: no-store`; без входа админка не открывается (редирект на вход).
- **Служебное закрыто.** `/app/`, `/config/`, `/templates/`, `/data/`, `/database/`, файлы
  `.tpl` и `.sqlite` отвечают 403 или 404 (проверяется, если сервер учитывает `.htaccess`;
  иначе — пунктом в чек-листе после выгрузки).
- **Режим prod.** `display_errors` выключен, ассеты не пересобираются на лету, нет
  отладочного вывода.

## Кеширование

Цель — после выгрузки посетители сразу видят новую версию, а админка никогда
не показывает устаревшие данные.

| Что | `Cache-Control` | Кто ставит | Почему |
|-----|-----------------|------------|--------|
| Публичные страницы (HTML из PHP) | `no-cache` | Рендер в PHP | Браузер сверяется с сервером — новые `?v=` и правки из админки видны сразу |
| Админка и JSON-ответы форм | `no-store` | PHP | Личные данные и формы не кешируются нигде |
| `robots.txt`, `sitemap.xml`, `llms*.txt` | `public, max-age=3600` | PHP | Меняются после правок в админке, час задержки допустим |
| CSS, JS из `assets/build/` | `public, max-age=86400` | `.htaccess` | Ссылка с `?v=` (хэш содержимого) меняется при каждом изменении |
| Статичные картинки, иконки, шрифты | `public, max-age=86400, must-revalidate` | `.htaccess` | Без `?v=`: заменённый файл с тем же именем обновится максимум через сутки |
| Загруженные картинки `uploads/` | `public, max-age=2592000` (30 дней) | `.htaccess` | Новое содержимое — новое имя файла ([images.md](../design/images.md)) |

Чтобы заменить статичную картинку и показать её всем сразу — сохрани под новым именем.

## `.htaccess` (Apache)

`deploy/.htaccess` — в корень сайта. Блоки обёрнуты в `<IfModule>`, чтобы без модуля сайт
не падал. Обязательное содержимое:

```apache
AddDefaultCharset UTF-8
Options -Indexes

<IfModule mod_rewrite.c>
    RewriteEngine On
    # Служебные папки и файлы закрыты
    RewriteRule ^(app|config|templates|data|database|bin|docs|deploy)(/|$) - [F,L]
    RewriteRule \.(tpl|sqlite|sqlite3|db|md|log)$ - [F,L]
    RewriteRule (^|/)\.(?!well-known/) - [F,L]
    # Существующие файлы (assets, uploads, manifest) — как есть, остальное — в index.php
    RewriteCond %{REQUEST_FILENAME} -f
    RewriteRule ^ - [L]
    RewriteRule ^ index.php [QSA,L]
</IfModule>
```

Дальше в том же файле — типы, сжатие и кеш статики по таблице выше:

```apache
<IfModule mod_mime.c>
    AddType image/webp .webp
    AddType image/avif .avif
    AddType image/svg+xml .svg
    AddType font/woff2 .woff2
    AddType text/javascript .js
    AddType application/manifest+json .webmanifest
</IfModule>

<IfModule mod_deflate.c>
    AddOutputFilterByType DEFLATE text/html text/css text/javascript application/javascript application/json image/svg+xml text/plain text/xml application/xml
</IfModule>

# Долгий кеш хостинга по умолчанию выключаем — правила ниже
<IfModule mod_expires.c>
    ExpiresActive Off
</IfModule>

<IfModule mod_headers.c>
    # Суффикс -gzip в ETag ломает ревалидацию (304) со сжатием
    RequestHeader edit "If-None-Match" "^\"(.*)-gzip\"$" "\"$1\""
    Header edit "ETag" "^\"(.*)-gzip\"$" "\"$1\""

    <FilesMatch "\.(css|js)$">
        Header set Cache-Control "public, max-age=86400"
    </FilesMatch>
    <FilesMatch "\.(webp|avif|png|jpe?g|gif|svg|ico|woff2?|webmanifest)$">
        Header set Cache-Control "public, max-age=86400, must-revalidate"
    </FilesMatch>
</IfModule>
```

Для загрузок долгий кеш (`max-age=2592000`) ставит `deploy/uploads/.htaccess`, заголовки
HTML и админки — PHP.

`deploy/uploads/.htaccess` — в папке загрузок PHP не исполняется:

```apache
<IfModule mod_php.c>
    php_flag engine off
</IfModule>
RemoveHandler .php .phtml .phar
RemoveType .php .phtml .phar
<FilesMatch "\.(php|phtml|phar)$">
    Require all denied
</FilesMatch>
<IfModule mod_headers.c>
    <FilesMatch "\.(webp|jpe?g|png)$">
        Header set Cache-Control "public, max-age=2592000"
    </FilesMatch>
</IfModule>
```

`deploy/data/.htaccess` — `Require all denied`; база по возможности лежит вне веб-корня,
тогда путь к ней — в `config/local.php`.

На nginx эти правила переносятся в конфиг сервера отдельно (фронт-контроллер,
`deny` для служебных папок, запрет PHP в `uploads/`, заголовки кеша).

## Режим `noindex` и адрес сайта

Правила — [seo.md](seo.md), «Закрытие от индексации». Для публикации важно:

- **Нет домена или тестовый адрес** → на сервере `'noindex' => true`. Сайт работает,
  но закрыт от поиска.
- **Боевой запуск** → на сервере `'site_url' => 'https://…'`, `'noindex' => false`.
  Иначе сайт не попадёт в поиск, а `canonical` и превью будут вести не туда.
- Админка закрыта от индексации в любом режиме.

## База данных и загрузки

### Первая публикация

Два варианта, выбирает пользователь:

- **Чистая база.** На сервере применяются миграции (`php bin/migrate.php` по SSH или
  автоматически при первом запросе, как описано в `docs/app/database-schema.md`),
  администратор создаётся командой `php bin/create-admin.php` или из подготовленной базы.
  Контент заполняется в админке на сервере.
- **Подготовленная база.** Контент заполнен локально: `data/*.sqlite` и `uploads/` выгружаются
  **один раз** вместе с первой выгрузкой `dist/`. Перед этим — удалить тестовые заявки
  и тестовых пользователей, сменить пароль администратора.

### Обновление

- `dist/` выгружается поверх кода. `data/` и `uploads/` на сервере не трогаем.
- Если в выгрузке есть новые миграции — **сначала скачать копию базы с сервера**, затем
  выгрузить код, затем применить миграции. Миграции только добавляют (таблицы, колонки,
  индексы); удаление и переименование — отдельной задачей с решением пользователя.
- Резервная копия базы и `uploads/` — перед каждым обновлением с миграциями и регулярно
  (как часто — в брифе, раздел «Хостинг»).

## Архив для выгрузки

Если хостинг принимает архив, содержимое `dist/` упаковывается в
`site-dist-ГГГГ-ММ-ДД.zip` в корне проекта — со скрытыми `.htaccess`, без `.DS_Store`:

```bash
cd dist && zip -qr -X ../site-dist-$(date +%F).zip . -x '.DS_Store' '*/.DS_Store'
```

Архив распаковывается **в корень сайта** (`public_html`, `www`), а не в подпапку.
Архивы не хранятся в git (`.gitignore`).

## Как публиковать

1. На сервере: PHP 8+ с PDO SQLite и GD; `config/local.php` с `site_url`, `noindex`,
   `env => 'prod'` и своим `form_shield.secret` (новый, не локальный —
   [form-shield.md](../modules/form-shield.md)); папки `data/`, `data/logs/` и `uploads/`
   доступны PHP на запись.
2. Локально: `php bin/build-dist.php` — без ошибок; предупреждения разобраны.
3. Открыть копию из `dist/` локально: главная, все блоки, формы, вход в админку,
   сохранение в админке; в консоли нет ошибок и 404.
4. Если есть миграции — скачать копию базы с сервера.
5. Выгрузить **содержимое** `dist/` (вместе со скрытыми `.htaccess`) в корень сайта.
   Первая публикация — плюс база и `uploads/`, если выбран вариант «подготовленная база».
6. Применить миграции, если есть.
7. Проверить на сервере:
   - главная открывается, CSS и JS идут с `?v=`, в Network нужный `Cache-Control`;
   - заявка с формы доходит до админки и до уведомления;
   - защита форм в режиме `block`: POST на адрес формы без токена (`curl`, п. 3 «Как проверить
     локально» в [form-shield.md](../modules/form-shield.md)) получает тихий отказ и не создаёт заявку;
     `/data/logs/form-shield.log` — 403/404;
   - `/admin` без входа не открывается, в ответе `X-Robots-Tag: noindex`;
   - `/config/app.php`, `/data/`, `/templates/` — 403/404;
   - `/robots.txt`, `/sitemap.xml`, `/llms.txt` — с боевым доменом (или `Disallow: /`
     при `noindex`).
8. Боевой запуск: добавить `sitemap.xml` в Яндекс Вебмастер и Google Search Console;
   превью ссылки — отправить её себе в Telegram; JSON-LD —
   [validator.schema.org](https://validator.schema.org) и
   [Rich Results Test](https://search.google.com/test/rich-results); скорость — PageSpeed Insights.

## Definition of Done

- [ ] `php bin/build-dist.php` проходит без ошибок, предупреждения разобраны
- [ ] В `dist/` нет `docs/`, `bin/`, исходных CSS/JS, `config/local.php`, `data/`, `uploads/`
      (кроме `.htaccess`) и неиспользуемой графики
- [ ] Подключения CSS и JS содержат `?v=`
- [ ] Копия из `dist/` работает локально: страницы, формы, вход и сохранение в админке
- [ ] `.htaccess` в корне, в `uploads/` и `data/` на месте; служебные пути закрыты
- [ ] Админка закрыта входом и от индексации ([seo.md](seo.md))
- [ ] `robots.txt`, `sitemap.xml`, `llms.txt`, `llms-full.txt` отдаются с боевым доменом
      (или сайт осознанно закрыт `noindex`)
- [ ] База и загрузки на сервере не перезаписаны; перед миграциями сделана копия базы
- [ ] На сервере задан свой `form_shield.secret`, режим защиты форм — `block`, тихий отказ
      проверен запросом без токена
- [ ] Чек-лист «Как публиковать», п. 7–8, пройден на сервере
