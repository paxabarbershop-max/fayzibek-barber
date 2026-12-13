# Fayzibek Barber — сайт-визитка

Премиальный адаптивный сайт барбера в Самарканде: услуги, цены, портфолио, обучение, форма записи и Telegram через Cloudflare Worker.

## Фотографии

Добавь фотографии в точные пути:
- `assets/images/fayzibek.jpg` — портрет мастера (вертикальный кадр).
- `assets/images/work-1.jpg` ... `assets/images/work-4.jpg` — четыре работы.

Портрет кадрируется сверху по центру, работы — с заполнением блока. Пока фотографий нет, отображаются подсказки с именами файлов.

## Настройка Telegram-заявок

1. В @BotFather отзови токен, который ранее отправлял в переписке, командой `/revoke`, и получи новый. Считай старый токен скомпрометированным.
2. Напиши своему боту `/start` и получи chat ID.
3. Создай Cloudflare Worker и вставь код из `cloudflare-worker/worker.js`.
4. В Worker → Settings → Variables and Secrets добавь Secrets `TELEGRAM_BOT_TOKEN` и `TELEGRAM_CHAT_ID`.
5. Добавь переменную `ALLOWED_ORIGIN` = `https://paxabarbershop-max.github.io` (без завершающего слеша; для своего домена укажи его).
6. Опубликуй Worker. Скопируй URL в поле `workerUrl` файла `config.js`.
7. Отправь тестовую заявку с опубликованного сайта.

**Важно:** никогда не помещай токен в HTML/JS, GitHub, скриншоты или сообщения. Если Worker ещё не настроен, форма предложит отправить заявку вручную через Telegram.

## Публикация через GitHub Pages

1. Открой репозиторий → Settings → Pages.
2. В Build and deployment выбери Deploy from a branch.
3. Branch: `main`, folder: `/(root)` → Save.
4. Адрес сайта: https://paxabarbershop-max.github.io/fayzibek-barber/

## Контакты и цены

- Fayzibek Barber · Самарканд, Узбекистан
- Опыт: 4 года · ежедневно 10:00–22:00
- Instagram: https://instagram.com/fayzibek_barber

| Услуга | Цена |
|---|---:|
| Стрижка | от 100 000 сум |
| Биозавивка | от 300 000 сум |
| Сложное окрашивание | от 500 000 сум |
| Образ жениха | от 600 000 сум |
