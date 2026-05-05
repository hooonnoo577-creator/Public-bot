# Telegram Bot Deployment Guide

## 1. التجهيز
- تأكد من وجود جميع ملفات الكود في المجلد (bot.py, database.py, config.py, etc.)
- تأكد من وجود ملف `requirements.txt` و `Procfile`.

## 2. النشر (Deployment)
1. ارفع جميع الملفات إلى مستودع (Repository) خاص على [GitHub](https://github.com).
2. سجل دخولك في [Railway](https://railway.app).
3. اختر **New Project** -> **Deploy from GitHub repo**.
4. اختر المستودع الخاص بك.

## 3. إعدادات المتغيرات (Environment Variables)
في إعدادات المشروع داخل Railway، اذهب إلى تبويب **Variables** وأضف:
- `TELEGRAM_BOT_TOKEN`: (توكن البوت من BotFather)
- `ADMIN_ID`: (معرفك الرقمي)
- `PYROGRAM_API_ID`: (رقم الـ API)
- `PYROGRAM_API_HASH`: (هاش الـ API)
- `MONGO_URL`: (رابط قاعدة بيانات MongoDB)
