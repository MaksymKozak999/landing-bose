<<<<<<< HEAD
# Bose — Adaptive Audio Landing Page

Адаптивний лендінг преміальної аудіотехніки **Bose**, реалізований на компонентній архітектурі з використанням **Vite**, **Vituum**, **Pug** та модульного **SCSS** за методологією **БЕМ**.
=======
# Bose – адаптивний лендінг за макетом Figma

Лабораторна робота №10, **варіант 3: Bose, методологія BEM + `@layer`**.
>>>>>>> 13fe495 (docs: update README)

- Макет: [Figma – BOSE New Version, сторінка `v2 Bose`](https://www.figma.com/design/xIVUXiPZ3hdpEFiIC0qbTL/BOSE-New-Version?node-id=6703-88&p=f&t=tAUceb5DWq1YiU9g-0)
- Демо: https://maksymkozak999.github.io/landing-bose/

Основа – збірка з лабораторної №9: Vite + Vituum, Pug, SCSS, PostCSS (Autoprefixer + Browserslist), Prettier, Stylelint, husky і lint-staged. JavaScript на сторінці немає: власних скриптів у `dist/index.html` немає, підключено лише CSS. Фреймворки й UI-бібліотеки не використовувались.

<<<<<<< HEAD
- **Збірка:** [Vite](https://vitejs.dev/) + [Vituum](https://vituum.dev/)
- **Шаблонізатор:** [Pug](https://pugjs.org/) (layouts, includes, mixins, дані у вигляді масивів об'єктів)
- **Стилі:** [Sass / SCSS](https://sass-lang.com/) (`@use` / `@forward`, дизайн-токени, міксіни, mobile-first)
- **Якість коду:** [Stylelint](https://stylelint.io/) (`stylelint-config-standard-scss`), [Prettier](https://prettier.io/), [Husky](https://typicode.github.io/husky/) + `lint-staged`
- **Графіка та медіа:** інлайн SVG-спрайт та адаптивні зображення у форматах **AVIF**, **WebP** і **JPG** (`<picture>`)
=======
## Команди
>>>>>>> 13fe495 (docs: update README)

Потрібні Node.js 20 або новіший і npm.

```bash
npm install        # встановити залежності (і git-хук через husky)
npm run dev        # dev-сервер на http://localhost:5173/
npm run build      # продакшн-збірка в dist/ (base /landing-bose/ для GitHub Pages)
npm run preview    # переглянути зібрану версію: http://localhost:4173/landing-bose/
npm run format     # відформатувати код Prettier
npm run lint       # Stylelint для SCSS + перевірка форматування Prettier
```

`npm run lint` складається з `npm run lint:styles` (Stylelint) і `npm run lint:format` (`prettier --check`), їх можна запускати окремо.

## Структура проєкту

```
landing-bose/
├── .github/workflows/deploy.yml   # збірка й публікація на GitHub Pages
├── .husky/pre-commit              # npx lint-staged перед кожним комітом
├── docs/                          # скриншоти для звіту
├── public/images/                 # логотип, іконка «звукова хвиля», фото (AVIF, WebP, JPG)
└── src/
    ├── components/                # header (разом із меню)
    │   └── sections/              # hero, recommended, categories, benefits, contacts, banner
    ├── data/data.pug              # вміст – масиви об'єктів (each у шаблонах)
    ├── includes/                  # head, SVG-спрайт
    ├── layouts/main.pug           # базовий макет сторінки
    ├── mixins/                    # picture, icon, product-card
    ├── pages/index.pug
    └── styles/                    # див. «Архітектура стилів»
```

## Аналіз макета і ресурси

Значення взято з Figma (Dev Mode / Inspect, фрейми `Grid` / `Info`, `Buttons & inputs`, `Header Hovers`, `Image logic`).

**Дизайн-токени** (`src/styles/abstracts/_variables.scss`, у CSS – custom properties на `:root` у шарі `base`):

| Група       | Значення                                                                                                                                                |
| ----------- | ------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Кольори     | текст `#292929`, фон `#fff`, поле `#f8f8fa`, плейсхолдер `#7e7e83`, рамка hover `#d5d7de`, кнопка pressed `#111`, фон меню `#e8eff9`, помилка `#d93025` |
| Шрифт       | Inter (Google Fonts, `display=swap`): 400, 700 і 700 italic – лише ці накреслення                                                                       |
| Заголовки   | hero – 700 italic 32 / 40 / 48 px, секції – 700 32 / 40 / 48 px, `line-height: 1`, `letter-spacing: -1.5px`                                             |
| Текст       | 16px / 1.4; абзац «Why buy direct» 16px / 1.68; підписи контактів і поля 14px; меню 22px uppercase, `letter-spacing: 2px`; телефон 12px, 2px            |
| Радіуси     | кнопки та поля `40px`, textarea `16px`                                                                                                                  |
| Розміри     | кнопка 56px, поле 48px, textarea 148px, іконки 24px, hero 568 / 840 / 720px, банер 200 / 400 / 460px                                                    |
| Брейкпоінти | `tablet` 744px, `desktop` 1260px (mobile first, лише через міксин `mq()`)                                                                               |

**Ресурси:**

- логотип – `public/images/Logo.svg`; іконки телефону й хрестика та «звукова хвиля» – SVG, зібрані в спрайт `src/includes/sprite.pug` (`<use>`, колір через `currentColor`);
- бургер-hover – не окремий файл: бургер зроблено з трьох ліній, на `:hover` / `:focus-visible` верхня й нижня лінії коротшають (`width: 16px` і `12px`);
- фото (hero, картки, галерея, банер) – оригінали з Figma у форматах AVIF, WebP і JPG; підключаються через `<picture>` (міксин `picture`);
- шрифт – той самий, що в макеті, з `preconnect` і `display=swap`.

Службові назви шарів у макеті не верстались – використано текст, видимий на макеті. Курсор миші з макета лише показує стан hover.

## Декомпозиція на BEM-блоки

```
body
├── header.header                         логотип, телефон, бургер
│   └── .menu                             оверлей меню (Menu 320 / 744 / 1260)
├── main
│   ├── section.hero                      фото, «звукова хвиля», h1
│   ├── section.recommended               section-title + 3 × product-card
│   ├── section.categories                section-title + 3 × category + button
│   ├── section.benefits                  «Why buy direct from Bose»
│   └── section.contacts                  section-title + форма (field × 3, button) + контактна інформація
└── footer.banner                         повноширинний банер
```

Блоки (`src/styles/components/`, один блок – один partial): `header`, `menu`, `hero`, `section-title`, `product-card`, `recommended`, `category` (разом із секцією `categories`), `button`, `field`, `benefits`, `contacts`, `banner`.

Однакові за виглядом елементи – один блок з модифікаторами: `section-title` (усі заголовки секцій, модифікатор `--left` для «Why buy direct»), `product-card` (три картки з масиву `siteData.recommended`), `category` (три рядки галереї з модифікаторами `category--wide-left` / `category--wide-right`), `button` («View all» і «Send»), `field` (input і textarea через `field__input--textarea`).

Блок не задає собі зовнішніх відступів і позиції в сітці, це робить батьківський блок через **мікс**:

```pug
h2.section-title.recommended__title Recommended
+productCard(item).recommended__item
a.button.categories__button(href='#contacts') View all
```

## Архітектура стилів (BEM + `@layer`)

```
src/styles/
├── abstracts/    # змінні, міксини (mq, focus-ring), порядок шарів – CSS не генерують
├── reset/        # → @layer reset        box-sizing, скидання відступів, img, посилання, форми
├── base/         # → @layer base         custom properties, body, типографіка
├── layout/       # → @layer layout       .container, .grid (модульна сітка), .section
├── components/   # → @layer components   BEM-блоки: один блок – один partial
├── utilities/    # → @layer utilities    .visually-hidden
└── main.scss
```

- **Порядок шарів** оголошено один раз у `abstracts/_layers.scss`: `@layer reset, base, layout, components, utilities;`. Sass вимагає, щоб `@use` стояли першими, тому оголошення винесене в partial, який `main.scss` підключає першим, і воно потрапляє на початок скомпільованого CSS.
- **Кожен partial обгортає свої правила** у відповідний `@layer`, стилів поза шарами немає.
- **Пріоритет визначає порядок шарів, а не специфічність.** Приклад зі сторінки: `.visually-hidden` (шар `utilities`) ховає підписи полів форми, і це спрацьовує незалежно від специфічності селекторів у `components`, бо `utilities` оголошено останнім. Стилі поза шарами мали б вищий пріоритет за будь-який шар, тому їх у проєкті немає.
- **Іменування** – BEM: `block`, `block__element`, `block--modifier`, `block__element--modifier`, без префіксів. Stylelint (`stylelint-config-standard-scss`) додатково перевіряє: `selector-class-pattern` під BEM, `selector-max-id: 0`, `declaration-no-important`, `max-nesting-depth: 3`.
- **Mobile first.** Брейкпоінти задаються лише через міксин `mq(tablet)` / `mq(desktop)`.
- **Browserslist:** останні 2 версії Chrome, Firefox, Edge, Safari і iOS. Перевірено `npx browserslist` та [Can I use](https://caniuse.com/css-cascade-layers) – каскадні шари, `:has()` і `:user-invalid` у них підтримуються.

## Модульна сітка

<<<<<<< HEAD
```text
landing-bose/
├─ public/
│  └─ images/                # оптимізовані зображення (AVIF, WebP, JPG)
├─ src/
│  ├─ assets/
│  │  └─ fonts/              # локальні шрифти
│  ├─ components/
│  │  ├─ sections/           # секції лендінгу
│  │  └─ header.pug          # шапка сайту та меню
│  ├─ data/
│  │  └─ data.pug            # структуровані дані (навігація, товари, характеристики)
│  ├─ includes/
│  │  ├─ head.pug            # секція <head> та мета-теги
│  │  └─ sprite.pug          # SVG-спрайт іконок
│  ├─ layouts/
│  │  └─ main.pug            # базовий шаблон сторінки
│  ├─ mixins/
│  │  ├─ icon.pug            # міксін SVG-іконок зі спрайту
│  │  ├─ picture.pug         # міксін адаптивних зображень (AVIF / WebP / JPG)
│  │  └─ product-card.pug    # міксін картки товару
│  ├─ pages/
│  │  └─ index.pug           # головна сторінка лендінгу
│  └─ styles/
│     ├─ abstracts/          # змінні, функції та міксіни
│     ├─ base/               # базові стилі та типографіка
│     ├─ components/         # ізольовані БЕМ-блоки компонентів і секцій
│     ├─ layout/             # сітка та контейнер
│     ├─ reset/              # скидання стандартних стилів браузера
│     ├─ utilities/          # допоміжні класи
│     └─ main.scss           # єдина точка входу стилів
├─ .prettierrc               # налаштування Prettier
├─ .stylelintrc.json         # правила Stylelint та БЕМ
├─ package.json              # залежності та npm-скрипти
└─ vite.config.js            # конфігурація Vite + Vituum
```
=======
| Ширина | Колонки | Gutter | Поля                      |
| ------ | ------- | ------ | ------------------------- |
| 320    | 2       | 20px   | 20px                      |
| 744    | 6       | 24px   | 72px                      |
| 1260   | 12      | 24px   | 120px (контент до 1020px) |
>>>>>>> 13fe495 (docs: update README)

- Сітка – об'єкт `.grid` (CSS Grid) у шарі `layout`: `repeat(2, 1fr)` → `repeat(6, 1fr)` → `repeat(12, 1fr)`, `column-gap` 20 / 24 / 24px. Бічні поля й обмеження ширини задає `.container`: `padding-inline` 20 / 72 / 120px, на 1260 – `max-width: 1260px` і центрування.
- Елементи стоять по колонках (`grid-column`). Картки Recommended: на всю ширину → `2 / 6` на 744 (зміщення на 1 колонку) → `span 4` на 1260. Кнопка «View all»: `1 / -1` → `2 / 6` → `5 / 9`. «Why buy direct»: `1 / 4` + `4 / 7` на 744, `1 / 6` + `6 / 11` на 1260. Форма й контактна інформація: `1 / 4` + `4 / 7` на 744, `1 / 6` + `8 / 11` на 1260.
- Галерея категорій асиметрична: на мобільному 1 + 1 колонка, на 744 – 4 + 2, на 1260 – 8 + 4 / 4 + 8. Рядки чергуються модифікаторами `category--wide-left` і `category--wide-right`.
- Hero і нижній банер – поза `.container`, на всю ширину viewport; понад 1260px контент центрується, фото тягнуться.

## Верстка

- **Кадрування зображень.** Hero, банер і фото галереї – `<picture>` з `object-fit: cover` і `object-position` (для hero: `62% center` на мобільному, `54% center` на планшеті, `center` на десктопі). Картки товарів – `object-fit: contain`.
- **Меню без JavaScript:** прихований `<input type="checkbox" id="menu-toggle">` і `<label>`. Відкриття – `.menu-toggle:checked ~ .menu`, на відкритому меню блокується прокручування сторінки (`body:has(.menu-toggle:checked)`). Бургер і хрестик – `label` з візуально прихованим текстом («Open menu» / «Close menu»), чекбокс має `aria-label`, а фокус із клавіатури підсвічується на бургері й хрестику (`:has(.menu-toggle:focus-visible)`).
- **Стани:** номер телефону з'являється біля іконки на hover / фокусі (десктоп), hover бургера, кнопка default / hover / `:active`, поля default / hover / `:focus` / помилка (`:user-invalid`), `:focus-visible` для посилань і кнопок (міксин `focus-ring`).
- **Форма контактів:** `label` для кожного поля (візуально приховані), `type`, `name`, `autocomplete`, `required`; надсилання не налаштоване (`action="#contacts"`).
- **Контакти:** телефон і email – посилання `tel:` / `mailto:` у меню й у блоці контактів.
- **Семантика:** один `h1`, `header` / `nav` / `main` / `section` / `footer`, списки для навігації й переваг, `lang`, `title`, `meta description`.
- **Продуктивність:** hero – `fetchpriority="high"` без lazy, решта зображень – `loading="lazy"` і `decoding="async"`, у всіх є `width` / `height`, формати AVIF / WebP / JPG; шрифт – лише потрібні накреслення, `preconnect`, `display=swap`.

## Pixel perfect

Скриншоти сторінки з накладеним макетом Figma (PerfectPixel) на ширинах 320, 744 і 1260. Відхилення метрик – не більше 5px.

| 320                                | 744                                | 1260                                 |
| ---------------------------------- | ---------------------------------- | ------------------------------------ |
| ![320](docs/pixel-perfect-320.png) | ![744](docs/pixel-perfect-744.png) | ![1260](docs/pixel-perfect-1260.png) |

## Якість

Перевірка опублікованої сторінки 26.11.2026.

**W3C Validator:** 0 помилок і 0 попереджень.

| PageSpeed Insights | Performance | Accessibility | Best Practices | SEO |
| ------------------ | ----------- | ------------- | -------------- | --- |
| Mobile             | 95          | 92            | 100            | 100 |
| Desktop            | 100         | 92            | 100            | 100 |

Усі чотири показники в зеленій зоні (90–100) для Mobile і Desktop.

![W3C Validator](docs/w3c-validator.png)

![PageSpeed Insights – Mobile](docs/pagespeed-mobile.png)

![PageSpeed Insights – Desktop](docs/pagespeed-desktop.png)

## Публікація

Сайт публікується на GitHub Pages через GitHub Actions (`.github/workflows/deploy.yml`) при кожному пуші в гілку `main`: `npm ci` → `npm run build` → деплой `dist/`. У `vite.config.js` `base: '/landing-bose/'` застосовується лише під час `build`, тому `npm run dev` працює з кореня.

Перед кожним комітом husky запускає lint-staged: Stylelint і Prettier для SCSS, Prettier для Pug, JS, JSON і Markdown. Історія комітів відображає хід роботи, повідомлення – за [Conventional Commits](https://www.conventionalcommits.org/uk/v1.0.0/).
