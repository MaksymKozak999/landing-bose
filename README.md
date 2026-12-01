# Bose — Adaptive Audio Landing Page

Адаптивний лендінг преміальної аудіотехніки **Bose**, реалізований на компонентній архітектурі з використанням **Vite**, **Vituum**, **Pug** та модульного **SCSS** за методологією **БЕМ**.

---

## 🛠️ Технологічний стек

- **Збірка:** [Vite](https://vitejs.dev/) + [Vituum](https://vituum.dev/)
- **Шаблонізатор:** [Pug](https://pugjs.org/) (layouts, includes, mixins, дані у вигляді масивів об'єктів)
- **Стилі:** [Sass / SCSS](https://sass-lang.com/) (`@use` / `@forward`, дизайн-токени, міксіни, mobile-first)
- **Якість коду:** [Stylelint](https://stylelint.io/) (`stylelint-config-standard-scss`), [Prettier](https://prettier.io/), [Husky](https://typicode.github.io/husky/) + `lint-staged`
- **Графіка та медіа:** інлайн SVG-спрайт та адаптивні зображення у форматах **AVIF**, **WebP** і **JPG** (`<picture>`)

---

## 📋 Вимоги до середовища

Для роботи з проєктом потрібен **Node.js** (версії 20 або новішої) та **npm**.

```bash
node -v
npm -v
```

---

## 🚀 Встановлення та запуск

### 1. Встановлення залежностей

```bash
npm install
```

### 2. Запуск сервера розробки

```bash
npm run dev
```

Після запуску сайт буде доступний за локальною адресою (зазвичай `http://localhost:5173/`).

### 3. Перевірка якості коду та форматування

```bash
npm run lint        # перевірка SCSS через Stylelint та форматування через Prettier
npm run lint:styles # перевірка лише SCSS-файлів
npm run format      # автоматичне форматування коду через Prettier
```

### 4. Продакшн-збірка та попередній перегляд

```bash
npm run build       # збірка оптимізованого проєкту в директорію dist/
npm run preview     # локальний перегляд зібраної версії з dist/
```

---

## 🧩 Архітектура проєкту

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

---

## 📸 Перевірка Pixel Perfect

| Desktop | Tablet | Mobile |
| :---: | :---: | :---: |
| <img alt="Desktop Pixel Perfect" src="https://github.com/user-attachments/assets/013636a6-6858-4e08-812a-23f508ecf4c7" /> | <img alt="Tablet Pixel Perfect" src="https://github.com/user-attachments/assets/99c34e2d-f550-4605-9c2e-8056f21d6090" /> | <img alt="Mobile Pixel Perfect" src="https://github.com/user-attachments/assets/44ebca98-b944-4025-930c-a015b2b326cf" /> |
