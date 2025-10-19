# PHP Web Site — современный адаптивный лендинг для бизнеса

Готовый к развёртыванию проект корпоративного сайта/лендинга на PHP (без фреймворков) с аккуратной вёрсткой, анимациями и готовыми формами (заявка, контакты, подписка на рассылку). Проект легко развернуть на любом хостинге с поддержкой PHP.

## Ключевые преимущества

- Адаптивный дизайн: корректно выглядит на мобильных, планшетах и десктопах
- Быстрая загрузка: лёгкие стили и оптимизированные скрипты
- Готовые формы: «Заказать просчёт», «Контакты», «Подписка» с валидацией на фронтенде
- Современные эффекты: анимации, всплывающие окна, карусели, фильтрация портфолио
- SEO-основа: структура, теги из `assets/includes/seo.php`, карта сайта `sitemap.php`
- Чистая структура проекта: легко ориентироваться и дорабатывать

## Разделы сайта

- Главная: `index.php`
- Услуги: `services.php`
- Портфолио: `portfolio.php`
- О компании: `about.php`
- Контакты и формы: `contacts.php`, `get-quote.php`, `quote-form.php`, `contacts-form.php`, `newsletter-form.php`
- Политика конфиденциальности: `privacy-policy.php`
- Карта сайта: `sitemap.php`

## Технологии и плагины

- Стек: PHP 7+/8+, HTML5, CSS3, JavaScript (jQuery)
- UI/UX: Bootstrap, Animate.css, Swiper
- Вспомогательные: Isotope (фильтрация), Magnific Popup (модальные окна), Headroom, MetisMenu
- Валидация форм: jQuery Validate + кастомные скрипты

Файлы стилей и скриптов находятся в `assets/` (см. `assets/css`, `assets/js`, `assets/plugins`). Общие include-компоненты — в `assets/includes/` (`head.php`, `header.php`, `footer.php`, `seo.php`, и др.).

## Быстрый старт локально

1) Установите любой локальный веб‑сервер с PHP:
- XAMPP, WAMP, MAMP или Laragon

2) Скопируйте проект в корневую папку веб‑сервера:
- Windows (XAMPP): поместите папку в `C:/xampp/htdocs/`
- Laragon: в `C:/laragon/www/`

3) Откройте в браузере:
- http://localhost/Pack2Net-main (или имя папки проекта)

Проект не требует базы данных и сторонних зависимостей — страницы работают «из коробки». При необходимости вы можете подключить серверную обработку форм (см. ниже).

## Формы и обработка заявок

Во фронтенде формы валидируются через `assets/plugins/jquery-validate/` и кастомные скрипты:
- `assets/js/validate-contact.js`
- `assets/js/validate-quote.js`
- `assets/js/validate-newsletter.js`

Серверная обработка (отправка email, запись в CRM/Bot/API) по умолчанию упрощена. Вы можете:
- Добавить обработчик в соответствующие `*.php` (например, `contacts-form.php`) и отправлять письма через `mail()` или SMTP (PHPMailer)
- Интегрировать с внешним API (SendGrid/Mailgun/Telegram Bot/CRM)

Рекомендации по защите форм:
- reCAPTCHA v3/v2
- CSRF‑токены
- Серверная валидация и анти‑спам фильтры

## SEO и производительность

- Мета‑теги и структура из `assets/includes/seo.php`
- Карта сайта: `sitemap.php`
- Open Graph / Twitter Card: легко добавить в `seo.php`
- Минифицированные плагины, возможность lazy‑loading изображений

## Развёртывание на продакшн

- Загрузите файлы на хостинг с поддержкой PHP (7.4+ рекомендуется)
- Проверьте корректность `include`‑путей в `assets/includes/*.php`
- Настройте обработчики форм (SMTP/почта/API)
- Подключите домен и SSL

## Структура проекта (сокращённо)

- Корень: `index.php`, `about.php`, `services.php`, `portfolio.php`, `contacts.php`, `get-quote.php`, `privacy-policy.php`, `sitemap.php`
- Формы: `quote-form.php`, `contacts-form.php`, `newsletter-form.php`
- Ассеты: `assets/css/style.css`, `assets/js/*.js`, `assets/plugins/*`
- Включаемые блоки: `assets/includes/head.php`, `header.php`, `footer.php`, `preloader.php`, `scripts.php`, `seo.php`

## Как запустить из исходников (Git)

```pwsh
# Клонировать
git clone https://github.com/InnoScripts2/PHP-Web-site.git
cd PHP-Web-site

# Запустить локально через встроенный веб‑сервер PHP (опционально)
php -S localhost:8000
# Перейдите на http://localhost:8000
```

## Дорожная карта (идеи улучшений)

- Подключить отправку писем через SMTP (PHPMailer)
- Добавить reCAPTCHA и CSRF‑защиту
- Включить сборку ассетов (Vite/Gulp) и авто‑минификацию
- Добавить линтеры (ESLint/Stylelint)
- Настроить CI (GitHub Actions) для проверок перед деплоем

## Поддержка и вопросы

Открывайте Issue в репозитории или создайте Pull Request с улучшениями. Будем рады вашему вкладу!

## Лицензия

Лицензия проекта не указана. Уточните условия использования перед публикацией в публичный доступ.
