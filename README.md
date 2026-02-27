# Netwell Info Bot

A Telegram bot for Netwell — an interactive guide to the company and its solution portfolio.

## Description

The bot provides employees and partners with information on:

- The company's product portfolio
- Vendors and their solutions
- Technical support across various areas
- Marketing opportunities
- Responsible managers and their contacts

Includes a built-in admin panel for managing users, statistics, and content.

## Requirements

- Python 3.8+
- SQLite
- Telegram Bot Token

## Installation
```bash
# Clone the repository or extract the archive
cd netwell_bot

# Create a virtual environment
python -m venv venv

# Activate the virtual environment
# Windows:
venv\Scripts\activate
# Linux/Mac:
source venv/bin/activate

# Install dependencies
pip install -r requirements.txt
```

## Configuration

Create a `.env` file in the project root with the following parameters:
```env
BOT_TOKEN=1234567890:ABCdefGHIjklMNOpqrsTUVwxyz
DB_URL=sqlite:///YOUR_NAME.db
ADMIN_IDS=123456789
TABLE_DIRECTIONS_SHEET_ID=https://docs.google.com/spreadsheets/d/YOUR_SHEET_ID -> you have to write here only your sheet id
TABLE_VENDORS_SHEET_ID=https://docs.google.com/spreadsheets/d/YOUR_SHEET_ID  -> you have to write here only your sheet id
LOGOS_URL=https://drive.google.com/drive/folders/YOUR_FOLDER_ID 
PRODUCT_PORTFOLIO_URL=https://drive.google.com/file/d/YOUR_FILE_ID 
```

### Parameter Reference

| Parameter | Description | How to obtain |
|---|---|---|
| `BOT_TOKEN` | Your Telegram bot token | Create a bot via @BotFather and copy the token |
| `DB_URL` | Path to the SQLite database | Keep the default or specify a custom path |
| `ADMIN_IDS` | Comma-separated administrator IDs | Message @userinfobot to find your Telegram ID |
| `TABLE_DIRECTIONS_SHEET_ID` | Google Sheet ID for directions | Create a spreadsheet and insert the Sheet ID only |
| `TABLE_VENDORS_SHEET_ID` | Google Sheet ID for vendors | Create a spreadsheet and insert the Sheet ID only |
| `LOGOS_URL` | Link to the logos folder | Upload logos to Google Drive and paste the link |
| `PRODUCT_PORTFOLIO_URL` | Link to the product portfolio PDF | Upload the PDF to Google Drive and paste the link |

### Example Configuration
```env
BOT_TOKEN=56789012:AAHdqTcvCH1vGWJxfSeofSAs0K5PALDsaw
DB_URL=sqlite:///netwell_bot.db
ADMIN_IDS=123456789,987654321
TABLE_DIRECTIONS_SHEET_ID=1a2b3c4d5e6f7g8h
TABLE_VENDORS_SHEET_ID=9i8h7g6f5e4d
LOGOS_URL=https://drive.google.com/drive/folders/1BxYz2CwDvEu3FgGh4HiIj5JkKl6LmMn7
PRODUCT_PORTFOLIO_URL=https://drive.google.com/file/d/1NoOpPqQrRsStTuUvVwWxXyYzZaAbBcCd
```

## Running
```bash
docker-compose up -d --build # on some macOS versions: docker compose up -d --build
```

## Database

The bot automatically creates a SQLite database with the following tables:

- `users` — user data and profiles
- `vendors` — vendor company cards for name-based search
- `vendors_directions` — vendor company cards for direction-based search
- `user_logs` — user action logs

## Support

For questions regarding the bot, contact morozovvsevolod24@gmail.com.

## License

Proprietary — for internal use by Netwell only.
