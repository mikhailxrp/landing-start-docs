# CSS-переменные компонентов — как описывать цвета

## Зачем

CSS-переменные наследуются по дереву DOM. Если переменная объявлена прямо на элементе (`.component { --var: value }`), она побеждает унаследованное значение от предка. Из-за этого переопределение на контейнере (`.parent { --var: other }`) не сработает — компонент подавит его своим собственным объявлением.

Чтобы контейнеры могли управлять внешним видом дочерних компонентов, переменные объявляются в `:root`. Тогда любой предок может переопределить значение, а компонент получит его через наследование.

---

## Правило: три уровня

```
:root              ← дефолтные значения всех переменных компонента (vars.css)
.component         ← только использует переменные, не объявляет их (файл компонента)
.context           ← переопределяет нужные переменные для своего контекста (файл контекста)
```

---

## Два слоя переменных

1. **Базовые токены** — палитра и общие значения: `--color-text-primary`, `--color-bg-secondary`,
   `--color-text-inverse`, `--space-4`, `--radius-lg`. Только в них живут «сырые» значения (hex, rgb, px).
2. **Переменные компонентов** — `--btn-ghost-bg`, `--card-bg`. Их значения ссылаются на базовые токены.

И дефолты компонентов, и контекстные переопределения используют только базовые токены —
«сырых» значений вне базовых токенов нет.

---

## Пример: кнопка `.btn--ghost`

### 1. Дефолты в `:root`

```css
/* vars.css */
:root {
    --btn-ghost-color:              var(--color-text-primary);
    --btn-ghost-bg:                 transparent;
    --btn-ghost-border-color:       transparent;
    --btn-ghost-hover-color:        var(--color-text-primary);
    --btn-ghost-hover-bg:           var(--color-bg-secondary);
    --btn-ghost-hover-border-color: transparent;
    --btn-ghost-active-bg:          var(--color-bg-tertiary);
}
```

### 2. Компонент только читает переменные

```css
/* blocks/btn.css */
.btn--ghost {
    background-color: var(--btn-ghost-bg);
    color: var(--btn-ghost-color);
    border-color: var(--btn-ghost-border-color);
}

.btn--ghost:hover {
    background-color: var(--btn-ghost-hover-bg);
    color: var(--btn-ghost-hover-color);
    border-color: var(--btn-ghost-hover-border-color);
}

.btn--ghost:active {
    background-color: var(--btn-ghost-active-bg);
}
```

### 3. Контекстное переопределение

Секция `.hero` с тёмным фоном переопределяет переменные кнопки в своём файле:

```css
/* sections/hero.css */
.hero {
    --btn-ghost-color:              var(--color-text-inverse-muted);
    --btn-ghost-border-color:       var(--color-border-inverse);
    --btn-ghost-hover-color:        var(--color-text-inverse);
    --btn-ghost-hover-bg:           var(--color-bg-inverse-hover);
    --btn-ghost-hover-border-color: var(--color-border-inverse-strong);
    --btn-ghost-active-bg:          var(--color-bg-inverse-active);
}
```

Кнопка `<a class="btn btn--ghost">` внутри `.hero` автоматически получает светлые цвета — разметка не меняется.

---

## Именование переменных

```
--{компонент}-{свойство}
--{компонент}-{состояние}-{свойство}
--{компонент}-{элемент}-{свойство}
```

- `{компонент}` — имя CSS-класса компонента без точки; модификатор входит в имя: `.btn--ghost` → `btn-ghost`
- `{элемент}` — имя BEM-элемента: `.card__desc` → `card-desc`
- `{состояние}` — `hover`, `active`, `focus`, `disabled`; базовое состояние без суффикса
- `{свойство}` — одно из фиксированного набора:

| Свойство | CSS-свойство |
|----------|--------------|
| `color` | `color` |
| `bg` | `background-color` |
| `border-color` | `border-color` |
| `shadow` | `box-shadow` |

**Примеры:**
- `--btn-ghost-color` — цвет текста кнопки ghost в базовом состоянии
- `--btn-ghost-hover-bg` — фон кнопки ghost при наведении
- `--btn-primary-active-border-color` — цвет рамки кнопки primary при нажатии
- `--card-desc-color` — цвет описания в карточке (`.card__desc`)

---

## Пример: компонент `.card`

```css
/* vars.css */

/* --------------------------------------------------------------------------
   card
-------------------------------------------------------------------------- */
:root {
    --card-bg:           var(--color-bg-primary);
    --card-border-color: var(--color-border);
    --card-color:        var(--color-text-primary);
    --card-desc-color:   var(--color-text-muted);
}

.dark-mode {
    --card-bg:           var(--color-bg-elevated);
    --card-border-color: transparent;
}
```

```css
/* blocks/card.css */
.card {
    background-color: var(--card-bg);
    border: 1px solid var(--card-border-color);
    color: var(--card-color);
}

.card__desc {
    color: var(--card-desc-color);
}
```

---

## Где хранятся переменные

- Базовые токены и **дефолты** переменных всех компонентов, а также их **тёмные значения** —
  только в `assets/css/base/vars.css`, каждый компонент отдельным именованным блоком
- **Контекстные переопределения** (`.hero`, `.site-footer` и т. п.) — в файле самого контекста
  (`sections/hero.css`), на селекторе контекста
- В файле компонента переменные только читаются

### Структура блока в `vars.css`

```css
/* --------------------------------------------------------------------------
   {имя компонента}
-------------------------------------------------------------------------- */
:root {
    --{компонент}-{свойство}: {значение};
}

.dark-mode {
    --{компонент}-{свойство}: {тёмное значение};
}
```

**Пример — логотип:**

```css
/* --------------------------------------------------------------------------
   logo
-------------------------------------------------------------------------- */
:root {
    --logo-color: var(--color-text-primary);
}

.dark-mode {
    --logo-color: var(--color-text-inverse);
}
```

---

## Dark mode

Тот же механизм — переопределение на уровне контейнера темы. Тёмные значения объявляются
на самом `.dark-mode`, в блоке компонента в `vars.css`, а не на селекторе компонента внутри темы
(подробно — `docs/specs/theming.md`):

```css
/* vars.css */

/* --------------------------------------------------------------------------
   btn
-------------------------------------------------------------------------- */
:root {
    --btn-primary-color: var(--color-text-inverse);
    --btn-primary-bg:    var(--color-accent);
}

.dark-mode {
    --btn-primary-color: var(--color-text-primary);
    --btn-primary-bg:    var(--color-accent-light);
}
```

Запрещено — так тема «лезет внутрь» компонента и объявляет переменные на его элементе:

```css
.dark-mode .btn--primary {
    --btn-primary-color: var(--color-text-primary);
}
```

---

## Правила

1. **Дефолты — только в `:root` в `vars.css`.** Компонент никогда не объявляет свои переменные в своём селекторе.
2. **Компонент только читает.** Все `var(--btn-*)` — только в значениях свойств (`color:`, `background-color:`, `border-color:`), не в объявлениях переменных.
3. **Контекст переопределяет на своём уровне.** `.hero`, `.site-footer`, `.dark-mode` и т. п. переопределяют переменные на своём селекторе и не лезут внутрь компонента.
4. **Покрывать все состояния.** Для интерактивного компонента — переменные для базового состояния, hover, active и focus, если оно отличается.
5. **Значения — только через базовые токены.** «Сырые» цвета живут только в базовых токенах `vars.css`.
6. **Имена — по фиксированной схеме.** Свойства — только `color`, `bg`, `border-color`, `shadow`.
