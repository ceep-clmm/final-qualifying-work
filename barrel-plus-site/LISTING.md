

# ПРИЛОЖЕНИЕ. Листинг программного кода

**Проект:** корпоративный сайт ООО «Баррель Плюс»  
**Технологии:** HTML5, CSS3, JavaScript (ES6+), без CMS и фреймворков  
**Назначение:** торговля нефтепродуктами и ГСМ (Калининградская область)

---

## 1. Структура проекта

```
barrel-plus-site/
├── index.html              — главная
├── about.html              — о компании
├── catalog.html            — каталог
├── product.html            — карточка товара (?id=)
├── services.html           — услуги
├── calculator.html         — калькулятор доставки
├── news.html               — новости
├── news-single.html        — статья (?id=)
├── contacts.html           — контакты и форма
├── privacy.html            — политика конфиденциальности
├── search.html             — поиск
├── 404.html                — страница ошибки
├── css/style.css           — стили (единый файл)
├── js/main.js              — логика (единый файл)
└── images/                 — графика (*.jpg, placeholder.svg)
```

---

## 2. Общий фрагмент разметки (шапка, подвал)

Используется на всех страницах (вариации `data-page` на `<body>`).

```html
<header class="site-header">
  <div class="container header-inner">
    <a href="index.html" class="logo">БАРРЕЛЬ <span>ПЛЮС</span></a>
    <button type="button" class="nav-toggle" aria-expanded="false">…</button>
    <nav class="main-nav">
      <ul>
        <li><a href="index.html">Главная</a></li>
        <li><a href="about.html">О компании</a></li>
        <li><a href="catalog.html">Каталог</a></li>
        <!-- … услуги, калькулятор, новости, контакты … -->
      </ul>
    </nav>
    <form class="header-search" data-search-form action="search.html">
      <input type="search" name="q" placeholder="Поиск по сайту">
      <button type="submit" class="btn btn-primary btn-sm">Найти</button>
    </form>
  </div>
</header>

<footer class="site-footer">
  <div class="container footer-inner">
    <p class="footer-copy" data-company-legal-footer></p>
  </div>
</footer>
<script src="js/main.js"></script>
```

*Примечание: на внутренних страницах добавляется `<nav class="breadcrumbs" data-breadcrumbs>`, заполняемый скриптом.*

---

## 3. Листинг: index.html (главная, фрагмент)

```html
<!DOCTYPE html>
<html lang="ru">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Баррель Плюс — поставка нефтепродуктов и ГСМ</title>
  <link href="https://fonts.googleapis.com/css2?family=Roboto:wght@400;700&display=swap" rel="stylesheet">
  <link rel="stylesheet" href="css/style.css">
</head>
<body data-page="home">
  <!-- шапка — см. раздел 2 -->

  <main>
    <section class="hero">
      <div class="container">
        <h1>Нефтепродукты и ГСМ в Калининградской области</h1>
        <p>ООО «Баррель Плюс» — дизель, бензин, моторные масла…</p>
        <a href="catalog.html" class="btn btn-primary">Каталог продукции</a>
        <a href="calculator.html" class="btn btn-outline">Рассчитать доставку</a>
      </div>
    </section>

    <section class="section section--alt">
      <h2 class="section-title">Актуальные цены</h2>
      <p data-price-region-note></p>
      <div class="prices-grid" id="prices-grid"></div>   <!-- 3 товара из JS -->
    </section>

    <section class="section">
      <h2 class="section-title">Новости и акции</h2>
      <div class="news-grid" id="news-grid-home"></div>          <!-- 3 новости из JS -->
    </section>
  </main>

  <!-- подвал, модальное окно заявки data-feedback-form -->
</body>
</html>
```

---

## 4. Листинг: catalog.html (фрагмент)

```html
<body data-page="catalog">
  <nav class="breadcrumbs" data-breadcrumbs></nav>
  <h1 class="page-title">Каталог продукции</h1>

  <div class="catalog-toolbar">
    <button class="filter-btn is-active" data-catalog-filter="all">Все</button>
    <button data-catalog-filter="diesel">Дизель</button>
    <button data-catalog-filter="gasoline">Бензин</button>
    <button data-catalog-filter="oils">Масла</button>
    <input type="search" id="catalog-search" placeholder="Поиск по названию…">
  </div>

  <div class="products-grid" id="catalog-grid"></div>  <!-- рендер из PRODUCTS -->
</body>
```

---

## 5. Листинг: product.html, calculator.html, contacts.html (фрагменты)

**product.html** — контейнер для динамической загрузки:

```html
<body data-page="product">
  <nav data-breadcrumbs></nav>
  <div id="product-detail" class="section"></div>
</body>
```

**calculator.html** — формула в `main.js`: `(объём × цена) + (км × 50)`; 1 т = 1200 л.

```html
<form id="delivery-calculator">
  <select id="calc-fuel"></select>
  <input type="number" id="calc-volume" value="1000">
  <select id="calc-unit"><option value="liters">Литры</option><option value="tons">Тонны</option></select>
  <input type="number" id="calc-distance" value="100">
  <button type="submit">Рассчитать</button>
</form>
<aside id="calc-results" hidden>
  <dd id="calc-base"></dd>
  <dd id="calc-delivery"></dd>
  <dd id="calc-total"></dd>
</aside>
```

**contacts.html** — форма с валидацией:

```html
<form id="contacts-form" data-feedback-form>
  <input name="name" required>
  <input name="phone" type="tel" required>      <!-- маска +7 (___) ___-__-__ -->
  <input name="email" type="email" required>
  <textarea name="message" required></textarea>
  <input type="checkbox" name="consent" required>
</form>
```

**Остальные страницы** (`about.html`, `services.html`, `news.html`, `news-single.html`, `privacy.html`, `search.html`, `404.html`) — тот же каркас (шапка, крошки, `main`, подвал); контент статический или подгружается по `?id=` / `?q=`.

---

## 6. Листинг: css/style.css (сокращённо)

```css
/* Цвета по ТЗ */
:root {
  --bg: #ffffff;
  --header-footer: #1a2a4a;
  --text: #333333;
  --text-muted: #666666;
  --accent: #f5a623;
  --promo-bg: #fff4e6;
  --border: #eeeeee;
  --font: "Roboto", system-ui, sans-serif;
}

body { font-family: var(--font); display: flex; flex-direction: column; min-height: 100vh; }

/* Шапка и подвал */
.site-header { background: var(--header-footer); color: #fff; position: sticky; top: 0; }
.site-footer { background: var(--header-footer); color: #fff; margin-top: auto; }

/* Кнопки */
.btn-primary { background: var(--accent); color: var(--text); }
.btn-outline { border: 2px solid var(--header-footer); }

/* Сетки (Flexbox / Grid) */
.advantages-grid,
.prices-grid,
.products-grid,
.news-grid { display: grid; gap: 1.5rem; grid-template-columns: repeat(auto-fill, minmax(280px, 1fr)); }

.product-card, .news-card { border: 1px solid var(--border); border-radius: 6px; }
.news-card--promo { background: var(--promo-bg); }

/* Формы, калькулятор, таблица характеристик */
.form-group input:focus { border-color: var(--accent); }
.calculator-layout { display: grid; grid-template-columns: 1fr 1fr; gap: 2rem; }

/* Модальное окно и уведомление */
.modal[hidden] { display: none; }
.toast.is-visible { opacity: 1; }

/* Адаптив: бургер-меню < 768px */
@media (max-width: 768px) {
  .nav-toggle { display: flex; }
  .main-nav { display: none; position: absolute; }
  .main-nav.is-open { display: block; }
  .calculator-layout, .product-detail__grid, .contacts-grid { grid-template-columns: 1fr; }
}

/* … прочие правила: hero, breadcrumbs, spec-table, error-page, about-layout … */
```

*Полный файл: ~1080 строк; в отчёт включены ключевые блоки.*

---

## 7. Листинг: js/main.js (сокращённо)

### 7.1. Константы и данные

```javascript
(function () {
  "use strict";

  const LITERS_PER_TON = 1200;
  const DELIVERY_RATE_PER_KM = 50;

  const COMPANY = {
    shortName: "ООО «Баррель Плюс»",
    fullName: "Общество с ограниченной ответственностью «Баррель Плюс»",
    address: "236029, Калининградская обл., г. Калининград, ул. Дзержинского, д. 242, литер П, офис 1",
    director: "Сергутин Сергей Алексеевич",
    founder: "Сергутина Светлана Николаевна",
    inn: "3906408059", ogrn: "1213900013645", kpp: "390601001",
    registered: "29.10.2021",
    priceRegionNote: "Ориентировочные оптовые цены для Калининградской области, май 2026",
    email: "info@barrel-plus.ru"
  };

  const PRODUCTS = [
    { id: 1, name: "ДТ летнее", category: "diesel", pricePerLiter: 57.5, gost: "ГОСТ 32511-2013", image: "images/product-dt-summer.jpg", /* … */ },
    { id: 2, name: "ДТ зимнее", category: "diesel", pricePerLiter: 60.83, /* … */ },
    { id: 3, name: "Бензин АИ-92", category: "gasoline", pricePerLiter: 46.5, /* … */ },
    { id: 4, name: "Бензин АИ-95", category: "gasoline", pricePerLiter: 51.2, /* … */ },
    { id: 5, name: "Масло моторное 15W-40", category: "oils", pricePerLiter: 248.0, /* … */ },
    { id: 6, name: "ДТ межсезонное", category: "diesel", pricePerLiter: 58.9, /* … */ }
  ];

  const NEWS = [ /* 4 записи: id, title, date, excerpt, image, content, promo */ ];
  const SITE_PAGES = [ /* страницы для поиска */ ];
```

### 7.2. Инициализация

```javascript
  document.addEventListener("DOMContentLoaded", function () {
    initHeader();        // бургер-меню, активный пункт, поиск → search.html?q=
    initCompanyInfo();   // подстановка реквизитов [data-company-*]
    initBreadcrumbs();
    initModal();         // заявка, bindFeedbackForm
    initHome();          // виджет цен (3), новости (3)
    initCatalog();       // фильтр категорий + поиск по названию
    initProductPage();   // product.html?id=
    initCalculator();
    initNewsList();
    initNewsSingle();    // news-single.html?id=
    initSearchPage();
    initContacts();
  });
```

### 7.3. Каталог (фильтрация)

```javascript
  function initCatalog() {
    function applyFilters() {
      const cat = document.querySelector("[data-catalog-filter].is-active")
        .getAttribute("data-catalog-filter");
      const q = document.getElementById("catalog-search").value.trim().toLowerCase();
      const filtered = PRODUCTS.filter(function (p) {
        return (cat === "all" || p.category === cat) &&
               (!q || p.name.toLowerCase().includes(q));
      });
      render(filtered);
    }
    /* render → productCardHtml; кнопки «Заявка» → openRequestModal */
  }
```

### 7.4. Калькулятор доставки

```javascript
  function initCalculator() {
    form.addEventListener("submit", function (e) {
      e.preventDefault();
      const price = getProductById(fuelSelect.value).pricePerLiter;
      let volume = parseFloat(calcVolume.value) || 0;
      if (calcUnit.value === "tons") volume *= LITERS_PER_TON;
      const distance = parseFloat(calcDistance.value) || 0;

      const baseCost = volume * price;
      const deliveryCost = distance * DELIVERY_RATE_PER_KM;
      const total = baseCost + deliveryCost;

      calcBase.textContent = formatMoney(baseCost);
      calcDelivery.textContent = formatMoney(deliveryCost);
      calcTotal.textContent = formatMoney(total);
      calcResults.hidden = false;
    });
  }
```

### 7.5. Валидация формы и маска телефона

```javascript
  function formatPhoneInput(input) { /* +7 (XXX) XXX-XX-XX */ }
  function isValidPhone(v) { return /^\+7 \(\d{3}\) \d{3}-\d{2}-\d{2}$/.test(v); }

  function bindFeedbackForm(form, onSuccess) {
    form.addEventListener("submit", function (e) {
      e.preventDefault();
      /* проверка ФИО, телефона, email, сообщения, consent */
      if (!valid) return;
      showToast("Заявка отправлена! Менеджер свяжется с вами в течение 30 минут.");
      if (onSuccess) onSuccess();
    });
  }
```

### 7.6. Поиск и карточка товара

```javascript
  function initProductPage() {
    const id = new URLSearchParams(location.search).get("id") || "1";
    const p = getProductById(id);
    /* генерация HTML: фото, цена, плотность, цетан/октан, ГОСТ, кнопка заявки */
  }

  function initSearchPage() {
    const q = new URLSearchParams(location.search).get("q").trim().toLowerCase();
    /* поиск по PRODUCTS, NEWS, SITE_PAGES → #search-results */
  }
```

*Полный файл `main.js`: ~916 строк.*

---

## 8. Реализованный функционал (краткая сводка для отчёта)


| Модуль          | Реализация                                                |
| --------------- | --------------------------------------------------------- |
| Каталог         | 6 товаров, фильтр diesel/gasoline/oils, поиск по названию |
| Карточка товара | `product.html?id=`, таблица характеристик, заявка         |
| Калькулятор     | объём (л/т), расстояние, разбивка база + доставка + итого |
| Формы           | маска телефона, валидация, toast, модальное окно          |
| Главная         | 3 цены, 3 новости, блок преимуществ                       |
| Навигация       | хлебные крошки, бургер <768px, поиск по сайту             |
| Данные          | массивы `PRODUCTS`, `NEWS`, `COMPANY` в `main.js`         |
| Адаптив         | 320px–2560px, CSS Grid/Flexbox                            |
| Стили           | один `style.css`, шрифт Roboto (Google Fonts)             |


---

## 9. Запуск

Открыть `index.html` в браузере или через локальный сервер (Live Server, `npx serve .`). Требуется доступ к Google Fonts.

---

*Документ сформирован автоматически для включения в пояснительную записку / отчёт по практике. Полные исходные файлы — в каталоге проекта `barrel-plus-site`.*