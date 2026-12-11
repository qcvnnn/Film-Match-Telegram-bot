# Film Match

Telegram-бот для совместного выбора фильма. Два пользователя голосуют в общей комнате, а бот сообщает о совпадении. Данные хранятся в SQLite через SQLAlchemy.

## Запуск

Создайте собственного Telegram-бота и получите токен. Команды для PowerShell:

```powershell
git clone https://github.com/qcvnnn/Film-Match-Telegram-bot.git
cd Film-Match-Telegram-bot
python -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
Copy-Item .env.example .env
# Запишите токен своего бота в BOT_TOKEN внутри .env.
python main.py
```

Запускайте из корня проекта: SQLite использует относительный путь `database.db`. Для выбора фильмов нужен заполненный каталог в таблице фильмов; отдельного импортера в этой версии нет.
