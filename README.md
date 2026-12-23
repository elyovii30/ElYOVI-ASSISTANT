# YOVII ONE

مساعد شخصي (مهام، ملاحظات، ذاكرة، محادثة) — Created by Mostafa Essam.

## الملفات
- `index.html` — التطبيق (GitHub Pages)
- `manifest.json` و `sw.js` و `icon-*.png` — علشان يتثبت كتطبيق
- `worker.js` — السيرفر (Cloudflare Worker)

## تشغيل التطبيق على GitHub Pages
1. ارفع الملفات في repository جديد (الملفات نفسها، مش الـ zip).
2. Settings ثم Pages ثم Deploy from a branch ثم `main` و `/ (root)` ثم Save.
3. افتح الرابط اللي هيظهرلك.

## ربط السيرفر
1. اعمل مفتاح من https://aistudio.google.com/apikey
2. في Cloudflare اعمل Worker، والصق `worker.js` واعمل Deploy.
3. ضيف Secrets: `GEMINI_API_KEY` و `APP_PASSWORD` (12 حرف على الأقل).
4. في إعدادات التطبيق اكتب رابط الـ Worker وكلمة السر. الربط بيتفعل لوحده.

**مهم:** ماتكتبش المفتاح أو كلمة السر جوه أي ملف على GitHub.
