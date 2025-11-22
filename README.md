# Olga Bot

## 🇷🇺 Описание (RU)

**Olga Bot** — простой Discord-бот с капчей для верификации новых участников сервера.  
Когда пользователь заходит на сервер, ему нужно пройти капчу, чтобы получить доступ ко всем каналам.

### ✨ Как работает
1. Пользователь заходит на сервер.
2. Бот ограничивает доступ (например, через роль/права по умолчанию).
3. Пользователь пишет боту в личные сообщения команду **`o!c`**.
4. Бот отправляет капчу.
5. Если капча введена правильно — бот выдаёт роль/доступ.
6. Если капча введена неправильно — пользователь будет **кикнут** с сервера.
7. Если пользователь **3 раза был кикнут** и **3 раза подряд ввёл капчу неправильно** — он будет **забанен**.

### ⚠️ Важное замечание про discord.js

Бот написан под старую версию discord.js.
Под новые версии библиотеки код может потребовать переписывания.

## 🇬🇧 Description (EN)

Olga Bot is a simple Discord captcha-verification bot.
When a user joins the server, they must pass a captcha to unlock access to all channels.

### ✨ How it works

1. A user joins the server.
2. The bot limits access (usually via default roles/permissions).
3. The user sends the bot a DM command o!c.
4. The bot sends a captcha challenge.
5. If the captcha is correct — the bot grants a role / full access.
6. If the captcha is wrong — the user gets kicked from the server.
7. If the user gets kicked 3 times and enters captcha wrongly 3 times — they are banned.

### ⚠️ discord.js version note

This bot was built for an old version of discord.js.
On modern versions, the code will likely require refactoring.
