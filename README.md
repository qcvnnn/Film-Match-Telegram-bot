# Film Match

Telegram-бот для совместного выбора фильма. Два пользователя присоединяются к комнате, оценивают фильмы и получают уведомление, когда их предпочтения совпадают.

**Стек:** Python, pyTelegramBotAPI, SQLAlchemy, SQLite, python-dotenv.

## Сценарий

1. Первый пользователь отправляет `/start` и создаёт комнату.
2. Второй присоединяется по коду комнаты.
3. Оба получают карточки фильмов и голосуют «нравится» или «не нравится».
4. При совпадении бот отправляет название фильма и ссылку на Кинопоиск.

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

## Структура

- [main.py](main.py) — команды, комнаты, голосование и уведомления.
- [database/models](database/models) — пользователи, комнаты, фильмы и голоса.
- [database/database.py](database/database.py) — подключение SQLite и сессия SQLAlchemy.
- [Презентация](docs/FilmMatch.pptx) — материалы учебного проекта.
