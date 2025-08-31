# 📊 Monetag Telegram Bot

A simple Telegram bot to check **Monetag statistics** (Today, Yesterday, Weekly, etc.).  
Built with **python-telegram-bot** and deployed on **Render** using Webhook. 🚀  

---

## ⚡ Features
- 🔑 Login with your **Monetag API Token**
- 📊 Today’s Stats
- 📅 Yesterday’s Stats
- 📈 Weekly Stats (extendable)
- 🗓 Yearly Stats (extendable)
- 🚪 Logout option

---

## 📂 Project Structure
```
monetag-bot_ok/
│── bot.py
│── requirements.txt
│── README.md
```

---

## 🔧 Setup (Local)

1. Clone the repo:
   ```bash
   git clone https://github.com/<your-username>/monetag-bot.git
   cd monetag-bot
   ```

2. Create a virtual environment and install requirements:
   ```bash
   python -m venv venv
   source venv/bin/activate   # On Linux/Mac
   venv\Scripts\activate      # On Windows

   pip install -r requirements.txt
   ```

3. Set environment variables:
   ```bash
   export BOT_TOKEN=<your-telegram-bot-token>
   export RENDER_EXTERNAL_URL=http://localhost:10000   # For local test
   ```

4. Run the bot:
   ```bash
   python bot.py
   ```

---

## 🚀 Deploy on Render

1. Push code to GitHub.
2. Go to [Render](https://render.com/) → **New Web Service**.
3. Connect your GitHub repo.
4. Set runtime:
   - **Build Command**:  
     ```bash
     pip install -r requirements.txt
     ```
   - **Start Command**:  
     ```bash
     python bot.py
     ```

5. Add **Environment Variables** in Render dashboard:
   - `BOT_TOKEN = <your-telegram-bot-token>`
   - `RENDER_EXTERNAL_URL = https://<your-app-name>.onrender.com`

6. Deploy 🚀

---

## 📝 Notes
- This bot uses **Webhook mode** (not polling), so it works perfectly on Render.
- Every time you restart the service, the bot starts fresh (no persistence).
- Make sure your Telegram Bot is created with [@BotFather](https://t.me/botfather) and you copied the correct token.

---

💡 Now just go to Telegram → start your bot → send `/start` → and enjoy your Monetag stats! 🎉
