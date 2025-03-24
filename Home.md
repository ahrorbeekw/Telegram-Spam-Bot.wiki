Welcome to the Telegram-Spam-Bot wiki!
**⚠️ Disclaimer**
* This bot is for educational purposes only. Misuse of this script to spam or harass users may violate Telegram's terms of service. Use it responsibly.

**Features**
* Sends a message repeatedly in an infinite loop.

* Uses time.sleep(0.001) to control message frequency.

**Requirements**
* Python 3.8+

* Telegram Bot Token

* The following Python library:

* > pyTelegramBotAPI (telebot)

**Installation**
1. Clone this repository:

`git clone https://github.com/yourusername/telegram-spam-bot.git`
`cd telegram-spam-bot`
2. Install the required dependency:

`pip install pyTelegramBotAPI`
`Set up your bot token:`

Get your bot token from [[BotFather](https://t.me/BotFather)]

Replace "API_TOKENNI_KIRITING" in bot.py with your actual bot token.

**Usage**
Run the bot using:

python bot.py
After starting, the bot will send the message "Cheksizlik⚠️" repeatedly to the user who types /start.

Notes
The script runs indefinitely once started.

The time.sleep(0.001) delay prevents the bot from sending messages too quickly, reducing the risk of being rate-limited by Telegram.

Misuse of this bot can get your bot banned by Telegram. Use with caution.

License
This project is licensed under the MIT License.

Agar o‘zgartirish yoki qo‘shimcha kerak bo‘lsa, ayting! 😊