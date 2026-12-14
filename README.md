# STARFIX «Колесо баланса» — кейс

> Коммерческий проект для заказчика. **Исходный код и контент закрыты**; здесь — описание задачи,
> архитектуры и моей роли.

Мобильное веб-приложение (PWA) для онлайн-школы энергопрактик **STARFIX** (бренд «Living Light»).
Человек проходит квиз, видит своё «колесо баланса» из 8 сфер жизни, выбирает слабую сферу и получает
персональный маршрут из практик и материалов школы — бесплатных и платных.

*A mobile PWA for an online wellbeing school: a self-assessment quiz draws a "wheel of balance" across eight life areas and builds a personal step-by-step route of free practices and paid materials. Closed-source commercial project; this repository is a case study only.*

### Technical SEO in this project

The app itself is a single-page app with `#/` routes that search engines cannot index, so I added
server-rendered landing pages for search, ads and social traffic:

- **Server-side HTML** for the main landing and one page per life area (`/koleso-balansa`, `/sfery/<area>`),
  no JavaScript needed to read them; copy is edited by the client in the admin panel.
- **Per-page meta:** `<title>` (separate SEO title), meta description, `rel="canonical"`,
  Open Graph and Twitter cards with a generated 1200×630 share image.
- **Index control:** unfinished pages return 404 and stay out of the sitemap; admin previews are served
  with `noindex` and `no-store`.
- **Dynamic `sitemap.xml`** with `lastmod` built from the database; `robots.txt` closes service API routes.
- **Speed and caching:** edge caching of rendered pages, long-lived immutable caching of fonts,
  a real 404 page with the correct status code.

## Путь пользователя

```
Вход (Telegram / Google / Яндекс ID)
  → общий квиз → колесо баланса по 8 сферам
  → выбор сферы из самых слабых → углублённый квиз по сфере
  → выбор формата: самостоятельно / группа / индивидуально
  → маршрут из ступеней: практики, материалы, продукты
  → прохождение → повторный квиз → обновлённое колесо
```

## Что сделано

- **Клиент:** PWA на чистом JavaScript (ES-модули) без фреймворка, работает и как **Telegram Mini App**.
- **Вход:** Google через Firebase Auth; Telegram (через бота и проверку подписи) и Яндекс ID — через свой сервер
  и custom token Firebase.
- **Оплата:** платёжная площадка с вебхуками, заказы, выдача доступа к платным материалам только сервером,
  возвраты; запасной платёжный адаптер.
- **Безопасность данных:** правила Firestore, при которых клиент не может сам выдать себе доступ к платному;
  ссылки на платные записи отделены от публичных карточек материалов.
- **Админка:** весь контент (вопросы, сферы, маршруты, продукты, аффирмации) редактирует заказчик без разработчика;
  режим «Предпросмотр» прячет от пользователей неготовое.
- **Технический SEO:** посадочные страницы с серверной сборкой HTML (приложение на `#/`-адресах поисковики не видят),
  title, description, canonical, Open Graph, `noindex` для черновиков, динамическая карта сайта с `lastmod`,
  robots.txt, кэширование на CDN.
- **Напоминания** в Telegram по расписанию.
- **Инфраструктура:** Cloudflare Pages + Functions; подготовлен переезд на свой сервер
  (Node, Docker, Caddy с HTTPS) без дублирования кода.
- **Тесты:** проверка правил Firestore и сценариев на эмуляторе.

## Стек

JavaScript (ES-модули), PWA, Telegram Mini Apps, Firebase Auth / Firestore / Storage, Cloudflare Pages Functions,
Node.js, Docker, Caddy.

## Масштаб и сроки

~14 500 строк кода, 19 версий за первые 10 дней разработки (декабрь 2026), запуск запланирован на январь 2027.

## Моя роль

Разработка полного цикла вместе с ИИ-ассистентом (Claude): архитектура, клиент, сервер, интеграции оплаты
и входа, правила безопасности, документация. Дизайнера в проекте нет — интерфейс сделан по ТЗ заказчика.

---

Права на продукт, контент и бренд принадлежат заказчику. Код по запросу не предоставляется.
