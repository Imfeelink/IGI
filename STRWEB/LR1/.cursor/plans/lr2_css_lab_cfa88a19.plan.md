---
name: LR2 CSS Lab
overview: "На базе HTML/Django ЛР1 (РиэлтПрайм, вариант 13) сверстать собственные CSS по лекциям 4–6: селекторы → текст/шрифты/таблицы → display/flex/grid/анимация/медиазапросы. Bootstrap убрать, чтобы на сдаче показывать свои flex/grid/position."
todos:
  - id: remove-bootstrap-base
    content: Убрать Bootstrap из base.html, подключить Google Fonts и свою сетку header/nav/aside/main/footer
    status: completed
  - id: css-lecture-order
    content: "Написать static/css/style.css по порядку лекций 4–6: селекторы, текст/таблицы/цвет, display/position/flex, grid/transform/animation/media"
    status: completed
  - id: pages-defense-hooks
    content: Разметить about (сертификат, кавычки, буквица), news (ellipsis, columns), contacts (flex-wrap), home (grid); убрать bootstrap-классы с этих страниц
    status: completed
  - id: verify-questions
    content: Проверить все 27 пунктов из вопросы лаба 2.txt на живых страницах
    status: completed
isProject: false
---

# План: ЛР2 CSS на базе ЛР1 (вариант 13)

Исходник — текущий сайт ЛР1. Задание ЛР2 и презентации идут в одном порядке (селекторы/псевдоклассы → оформление текста и блоков → раскладка и анимация). Файл вопросов [`вопросы лаба 2.txt`](вопросы%20лаба%202.txt) задаёт, **где именно** преподаватель будет тыкать.

**Решение по Bootstrap:** CDN Bootstrap из [`templates/base.html`](templates/base.html) **убираем**. В ЛР5 прямо сказано, что в этом семестре нужны свои стили; вопросы про grid, flex-wrap, position не закрываются классами `col-md-*`. Классы Bootstrap в шаблонах заменяются своими. JS карусели на главной заменяется простой CSS-раскладкой баннеров (карусель Bootstrap иначе сломается).

Цветовая база варианта 13 (риэлтерское агентство, уже в favicon): тёмно-синий `#1a365d` + золото `#f6e05e` + светлый фон. Если в таблице вариантов PDF указаны другие цвета/шрифт — при реализации берём строку **№13** из [`LR2 СТРВП 2024 главное.pdf`](LR2%20СТРВП%202024%20главное.pdf) как приоритет.

На сайте **не** пишем «здесь псевдоэлемент» — только обычный контент. Структура CSS — по темам лекций, чтобы на сдаче быстро найти правило.

```mermaid
flowchart TB
  lec4[Лекция 4 селекторы псевдо]
  lec5[Лекция 5 шрифт текст таблица бокс цвет]
  lec6a[Лекция 6a display position float flex]
  lec6b[Лекция 6b grid transform animation media]
  css[static/css/style.css]
  lec4 --> css
  lec5 --> css
  lec6a --> css
  lec6b --> css
  about[about сертификат кавычки]
  news[news колонки многоточие]
  contacts[contacts flex-wrap]
  home[home grid баннеры]
  css --> about
  css --> news
  css --> contacts
  css --> home
```

---

## 1. Подключение стилей и шрифта

В [`templates/base.html`](templates/base.html):
- убрать Bootstrap CSS/JS;
- подключить внешний шрифт (Google Fonts, например `Source Serif 4` + системный запас) через `<link>`;
- `font-family: "Source Serif 4", "Times New Roman", serif` — на сдаче: несколько семейств на случай, если первый шрифт не загрузится;
- своя сетка страницы: `header` / горизонтальный `nav` / `aside` / `main` / `footer` на CSS Grid/Flex, без `container`/`col-lg-*`.

[`static/css/style.css`](static/css/style.css) — один файл, секции в порядке презентаций.

---

## 2. Лекция 4 — селекторы, псевдоклассы, псевдоэлементы

В CSS покрыть виды селекторов с лекции: тип, класс, id, потомок, дочерний, соседние `+`/`~`, атрибут `[href^="tel:"]`, группировка, `:nth-child`, `:hover`/`:focus`/`:active` у ссылок и кнопок, `:first-child`.

Псевдоэлементы (вопросы 2–4, 9, 23):
- `q { quotes: "«" "»" "„" "“"; }` + `q:lang(en) { quotes: "“" "”"; }` и у английской цитаты на «О компании» оставить `lang="en"` — **кавычки от языка**;
- `article p:first-of-type::first-letter` — **первая буква** (буквица);
- `::selection` — цвет выделения текста;
- абзац с `text-transform: capitalize` — **каждое слово с заглавной**;
- заголовок/подпись сертификата — `font-variant: small-caps`.

---

## 3. Лекция 5 — единицы, шрифт, текст, списки, таблицы, бокс, цвет, фон, курсор

Разместить так, чтобы совпало с вопросами:

| Вопрос | Где в проекте |
|---|---|
| Внешний шрифт + fallback | `base.html` + `body { font-family }` |
| Интервал текста | абзац «О нас»: `letter-spacing`, `word-spacing`, `line-height` |
| Курсор | ссылки `cursor: pointer`, лого/баннер свой `cursor` (например `zoom-in`) |
| Многоточие в новостях | [`templates/core/news_list.html`](templates/core/news_list.html): `-webkit-line-clamp` / `text-overflow: ellipsis; overflow: hidden` |
| `column-count` | текст краткого описания новости или [`news_detail.html`](templates/core/news_detail.html): `column-count: 2` |
| `border-collapse` | таблица сертификата в [`about.html`](templates/core/about.html) |
| Границы сертификата + `z-index` | рамка `border`, декоративный слой/печать `position` + `z-index` |
| `overflow: hidden` | блок сертификата или карточка новости, чтобы обрезка была видна |
| Градиенты | фон шапки (`linear-gradient`) и плашка сертификата (`radial-gradient`) — оба типа |
| Списки | маркеры/нумерация истории на «О компании» через `list-style` |

Единицы с лекции: `px`, `em`/`rem`, `%`, `vh` — в разных правилах, не только px.

---

## 4. Лекция 6a — display, position, float, flex

**Display (вопросы 21, 24):**
- пункты горизонтального меню: `display: inline-block` (в строку);
- один служебный/мобильный кусок — `display: none` (например узкий сайдбар на мобилке уже скрывается медиазапросом).

**Position (вопрос 11) — все пять на сайте, чтобы ткнуть пальцем:**
- `static` — обычный абзац;
- `relative` — карточка сертификата (якорь для абсолютного потомка);
- `absolute` — «печать»/бейдж на сертификате (относительно `relative`-предка);
- `fixed` — кнопка «Корзина» или тонкая панель относительно **окна**;
- `sticky` — шапка меню при прокрутке.

**Float/clear (вопрос 17):** логотип на «О компании» или партнёры: `float: left` + соседний текст, контейнер `overflow`/`clear`.

**Flex (вопросы 20):** [`templates/core/contacts.html`](templates/core/contacts.html) — сетка сотрудников `display: flex; flex-wrap: wrap; gap: …` (перенос на новую строку за счёт `flex-wrap`, не Bootstrap).

---

## 5. Лекция 6b — grid, transform, animation, media

**Grid (вопрос 10):** каталог на [`templates/core/home.html`](templates/core/home.html) (и/или список объектов): `display: grid; grid-template-columns: repeat(auto-fit, minmax(240px, 1fr));` — перенос на новую строку при сужении.

**Transform (вопросы 12, 25, 26):** hover карточек: `scale`, `translateX`/`translateY`, `skew` (хотя бы по одному месту); `transform-origin` задать явно (например `center top`). Анимация сертификата: сдвиг через `left` **или** `translate` — на сдаче объяснить разницу: `left` двигает в потоке/позиционировании, `translate` — визуальный сдвиг без пересчёта соседей.

**Transition vs animation (вопрос 13):**
- `transition` — hover ссылок/кнопок;
- `@keyframes` — **анимация сертификата** (вопрос 1): лёгкое появление/покачивание рамки.

**Медиазапросы (вопрос 6):** минимум три: узкий (`max-width: 600px` — одна колонка, скрыть вертикальное меню), средний, широкий. Не дублировать `picture` с главной — это ЛР1; здесь именно `@media` для сетки/шрифта/отступов.

---

## 6. Правки HTML (минимум, без «учебных» подписей)

- [`templates/base.html`](templates/base.html) — своя оболочка, шрифт, `fixed`/sticky, классы `site-header`, `site-nav`, `layout`, `sidebar`.
- [`templates/core/about.html`](templates/core/about.html) — обёртка `.certificate` вокруг таблицы (анимация, border, z-index, печать `::after` или отдельный span).
- [`templates/core/news_list.html`](templates/core/news_list.html) / detail — классы для ellipsis и колонок.
- [`templates/core/contacts.html`](templates/core/contacts.html) — `.contacts-grid` на flex.
- [`templates/core/home.html`](templates/core/home.html) — `.catalog-grid` на grid; карусель Bootstrap заменить списком баннеров.
- С ключевых страниц снять `col-md-*`, `btn`, `d-flex` и т.п., заменить своими кнопками/карточками, чтобы оформление шло из CSS.

Инлайн `style="..."` на картинках по возможности убрать в CSS (`object-fit`).

---

## 7. Карта «вопрос → куда ткнуть на сдаче»

1. Анимация сертификата — `about`, `@keyframes`  
2. Кавычки от языка — `q` + `quotes` / `:lang`  
3. Первая буква — `::first-letter`  
4. `::selection`  
5. Google Fonts в `base` + fallback в `font-family`  
6. `@media` в конце `style.css`  
7. `cursor` на ссылке/лого  
8. `letter-spacing`/`word-spacing` в абзаце «О нас»  
9. `text-transform: capitalize`  
10. Grid каталога + `auto-fit`/`minmax`  
11. Пять `position` (шапка sticky, корзина fixed, сертификат relative/absolute)  
12–13. Transform + transition vs animation  
14. Border сертификата + z-index печати  
15. `overflow: hidden`  
16. Ellipsis в списке новостей  
17. Float/clear у логотипа  
18. `border-collapse` таблица  
19. linear + radial gradient  
20. Flex контакты + `flex-wrap`  
21. Меню `inline-block`  
22. `line-height` в тексте  
23. `small-caps`  
24. `display: none` в медиазапросе  
25–26. `transform-origin` и функции  
27. `column-count` в новости  

---

## 8. Порядок работ

1. Новый каркас `base.html` без Bootstrap + шрифт.  
2. Написать `style.css` секциями 4 → 5 → 6a → 6b.  
3. Точечно разметить about / news / contacts / home.  
4. Пройти чеклист вопросов 1–27 по живым страницам (сужение окна для grid/flex/media и анимация сертификата).
