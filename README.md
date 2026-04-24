# 📺 Meme Videos & Images Downloader (No Watermark)
**بوت تيليجرام احترافي لتحميل الفيديوهات والصور من مختلف المنصات بدون علامة مائية.**

![Python](https://img.shields.io/badge/Python-3.10+-blue?style=for-the-badge&logo=python)
![Telegram](https://img.shields.io/badge/Telegram-Bot-blue?style=for-the-badge&logo=telegram)
![License](https://img.shields.io/badge/License-MIT-green?style=for-the-badge)

## 📖 عن المشروع
هذا المشروع هو بوت تيليجرام متطور تم بناؤه بلغة **Python**، يهدف إلى تسهيل تحميل المحتوى المرئي (فيديوهات وصور) من منصات التواصل الاجتماعي المشهورة بجودة عالية **وبدون العلامة المائية** الأصلية للتطبيقات. تم التركيز في هذا المشروع على كتابة كود نظيف، فعال، وقابل للتطوير.

## ✨ المميزات الاحترافية
* 🚫 **بدون علامة مائية:** تحميل تلقائي للمحتوى من TikTok و Instagram بدون شعارات.
* 🔍 **الاستخراج الذكي للروابط (Smart Regex):** القدرة على صيد الرابط من داخل نصوص طويلة أو رسائل المشاركة المعقدة.
* ⚡ **معالجة غير متزامنة (Asyncio):** البوت لا يتوقف عن العمل عند تحميل ملفات كبيرة، بل يمكنه معالجة عدة طلبات في وقت واحد.
* 🛠️ **دعم منصات متعددة:** يدعم (TikTok, Instagram, YouTube, X).
* 📝 **ردود فعل تفاعلية:** نظام تنبيهات للمستخدم يوضح حالة التحميل (Processing) والرفع (Uploading).

## 🛠️ التقنيات المستخدمة
* **Python 3.10+**
* **python-telegram-bot:** لإدارة واجهة البوت.
* **yt-dlp:** المحرك الأساسي لتحميل ومعالجة الوسائط وتخطي القيود.
* **Regex (re):** لتنقية الروابط واستخراجها من الرسائل.
* **nest_asyncio:** لضمان عمل البوت بسلاسة في بيئات مثل Google Colab.

## 🚀 طريقة التشغيل
1. قم بتحميل الملفات:
   ```bash
   git clone [https://github.com/your-username/Meme-Downloader-Bot.git](https://github.com/your-username/Meme-Downloader-Bot.git)

2. تثبيت المكتبات اللازمة:
   ```bash
   pip install python-telegram-bot yt-dlp nest_asyncio

3.ضع التوكن الخاص بك في متغير TOKEN داخل الكود.

4. ابدأ تشغيل البوت:
   ```bash
   python bot.py

