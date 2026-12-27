# Максим Архипов — Senior Frontend / Fullstack Developer

Vue.js (2/3), Nuxt.js, React и Next.js на фронте, Laravel и Python на бэке. 6 лет коммерческого опыта. Не ограничиваюсь фронтендом: закрываю задачи бэкенда, проектирую архитектуру, настраиваю инфраструктуру и довожу до продакшена.

Работаю с ИИ-агентами (Claude Code, Codex, OpenCode, Cursor): агенты подхватывают контекст проекта через BraindVault, вносят правки в код, прогоняют сборку и тесты. Задачи ставлю, результат проверяю и довожу до релиза сам.

Большинство продакшен-проектов под NDA. Архитектурные решения и типы задач отражены ниже.

---

## Стек

**Frontend**

![Vue.js](https://img.shields.io/badge/-Vue%203-42b883?style=flat-square&logo=vue.js&logoColor=white)
![Nuxt.js](https://img.shields.io/badge/-Nuxt.js-00dc82?style=flat-square&logo=nuxt.js&logoColor=white)
![React](https://img.shields.io/badge/-React-61dafb?style=flat-square&logo=react&logoColor=black)
![Next.js](https://img.shields.io/badge/-Next.js-000000?style=flat-square&logo=next.js&logoColor=white)
![TypeScript](https://img.shields.io/badge/-TypeScript-3178c6?style=flat-square&logo=typescript&logoColor=white)
![Pinia](https://img.shields.io/badge/-Pinia-ffd859?style=flat-square&logo=vue.js&logoColor=black)
![Vite](https://img.shields.io/badge/-Vite-646cff?style=flat-square&logo=vite&logoColor=white)
![SCSS](https://img.shields.io/badge/-SCSS%2FBEM-cc6699?style=flat-square&logo=sass&logoColor=white)
![GSAP](https://img.shields.io/badge/-GSAP-88ce02?style=flat-square&logo=greensock&logoColor=black)

**Backend**

![Laravel](https://img.shields.io/badge/-Laravel-ff2d20?style=flat-square&logo=laravel&logoColor=white)
![Python](https://img.shields.io/badge/-Python-3776ab?style=flat-square&logo=python&logoColor=white)
![Node.js](https://img.shields.io/badge/-Node.js-339933?style=flat-square&logo=node.js&logoColor=white)
![REST API](https://img.shields.io/badge/-REST%20API-333333?style=flat-square)

**Real-time**

![WebRTC](https://img.shields.io/badge/-WebRTC-333333?style=flat-square&logo=webrtc&logoColor=white)
![WebSocket](https://img.shields.io/badge/-WebSocket-333333?style=flat-square)

**AI и инструменты**

![Claude Code](https://img.shields.io/badge/-Claude%20Code-d97757?style=flat-square&logo=anthropic&logoColor=white)
![Codex](https://img.shields.io/badge/-Codex-000000?style=flat-square&logo=openai&logoColor=white)
![Git](https://img.shields.io/badge/-Git-f05032?style=flat-square&logo=git&logoColor=white)
![Webpack](https://img.shields.io/badge/-Webpack-8dd6f9?style=flat-square&logo=webpack&logoColor=black)
![Docker](https://img.shields.io/badge/-Docker-2496ed?style=flat-square&logo=docker&logoColor=white)
![Figma](https://img.shields.io/badge/-Figma-f24e1e?style=flat-square&logo=figma&logoColor=white)

---

## Что сделано в продакшене

**ERP и enterprise (NDA)**

- Спроектировал архитектуру ERP/ORM-системы с нуля, модули и инфраструктуру frontend-части (Vue 3, TypeScript, Pinia). Единственный frontend-разработчик на проекте.
- Кастомный drag-and-drop дашборд на grid-stack.js: пользователь собирает сетку виджетов под себя.
- Авторизация и роли: ограничения на уровне маршрутов, компонентов и API-запросов.
- Чат на WebSocket и AI-виджет: LLM API, стриминг ответов, встроен в интерфейс.
- Большие таблицы: виртуализация, импорт и экспорт, тысячи строк без деградации UI.
- i18n с нуля и работа по внутренним enterprise-стандартам заказчика.

**Real-time, медиа и AI**

- Платформа видеоинтервью на WebRTC (аналог Zoom/Google Meet): P2P видео, управление сессиями, fallback-сценарии.
- Интеграция AI-аватаров через внешнее API, фича стала частью основного продукта.
- Платформа вебинаров: видеостриминг, чат, реакции и синхронизация сессии через WebSocket.
- Chrome Extension для интеграции продукта с внешней платформой.
- Одновременная поддержка 8+ репозиториев без регрессий между проектами.

**E-commerce, B2B и промо на Nuxt / Vue / Bitrix**

- Каталог и карточка товара на Nuxt 3: фильтры, сортировка, пагинация, аналоги, рекомендации, SEO, аналитика. Перенос с Bitrix-монолита.
- Корзина и оформление заказа: получатели, даты отгрузки из бэкенда, согласия, предупреждения, CSAT-опросы, мобильная панель чекаута.
- B2B-кабинет и оплата: счёт, статусы оплаты, ссылка платёжного провайдера, таймер, состав заказа при изменении корзины.
- Личный кабинет: список заказов и детальная заказа.
- B2B/B2C на Nuxt 2: локализация через словарь бэкенда, правки чекаута.
- Nuxt 4 + Bitrix: интеграция с API и авторизацией, главная, каталог, корзина, чекаут, личный кабинет, контакты с картой, SEO-блоки.
- Промо-сайты и лендинги на Bitrix/PHP и Tailwind: новая главная, конструктор блоков, Яндекс.Карты, опросники, попапы.
- Интерактивная 3D-панорама товара, история бонусов, пиксели и виджеты оплаты, налоговый вычет, отзывы, рассрочка, PDF-кнопка аксессуаров в карточке товара.
- Сервис бронирования отелей на Nuxt.js + TypeScript: SSR, адаптивный UX, интеграция с API.
- Агрегатор ломбардов швейцарских часов: фильтрация через API, debounce, состояние поиска в query-параметрах URL.
- Интернет-магазин mds-shop.ru с нуля: вёрстка, клиентская логика, интеграция с Bitrix24, админка. Поддержка ams-medical.ru, фирменные логотипы в Figma, сопровождение VPS.

**Frontend-архитектура и качество**

- Миграции Vue 2 → Vue 3 (Options API → Composition API, Vuex → Pinia) и React → Vue (компоненты, хуки, состояние, роутинг).
- Интерактивные 3D-планы жилых комплексов: SVG, Canvas API, координаты, анимации, состояния объектов.
- Дизайн-система с нуля: компонентная библиотека, токены, документация.
- Оптимизация производительности: lazy loading, code splitting, виртуализация списков, Chrome DevTools, Lighthouse.
- Переписал конфиги Webpack и Vite, сократил время cold build.
- Unit-тесты на Jest и Vitest, покрытие критической бизнес-логики и компонентов.
- Доступность (a11y): семантическая разметка, aria-атрибуты, навигация с клавиатуры.
- CI/CD пайплайны, code review, планирование спринтов в Jira.

**HTML-вёрстка email**

- Больше тысячи писем для рассылок: табличная вёрстка, инлайн-стили, адаптив, тёмная тема.
- Учитываю нюансы Outlook (включая мобильный), Gmail, Яндекс.Почты и OWA.
- Разметка SAP Marketing Cloud, чтобы клиент редактировал блоки в своём редакторе.
- Картинки в S3; собрал библиотеку шапок, подвалов и блоков с каркасом письма.

> Весь продакшен-код под NDA. Портфолио с кейсами — по ссылке ниже.

---

## Опыт работы

- **Braind** (2026 — сейчас) — Senior Frontend Developer. Клиентские проекты на Nuxt 2/3/4, Vue 3 и Bitrix: e-commerce, B2B-порталы, промо-сайты.
- **Аккорд Диджитал** (2022 — сейчас) — Ведущий Frontend-разработчик. Vue 2/3, Nuxt, WebRTC, AI-аватары, Chrome Extension, HTML-письма.
- **Крупная технологическая компания (NDA)** (2025 — 2026) — Ведущий Frontend-разработчик. ERP-система с нуля на Vue 3 и TypeScript.
- **7 ветров** (2021 — 2022) — Frontend-разработчик. Сервис бронирования, агрегатор ломбардов, платформа вебинаров.
- **МДС-Трейд** (2020 — 2021) — Web-разработчик. Интернет-магазин mds-shop.ru, лендинг ams-medical.ru.

---

## Связь

[![Telegram](https://img.shields.io/badge/-@relative01-2CA5E0?style=flat-square&logo=telegram&logoColor=white)](https://t.me/relative01)
[![Portfolio](https://img.shields.io/badge/-Портфолио-000000?style=flat-square&logo=netlify&logoColor=white)](https://arkhipovmaxxxsite.netlify.app)
[![Email](https://img.shields.io/badge/-max1m.ar@yandex.ru-red?style=flat-square&logo=yandex&logoColor=white)](mailto:max1m.ar@yandex.ru)
