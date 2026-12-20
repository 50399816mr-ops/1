# نظام إدارة المخازن والمبيعات والموردين - Master-Leader

تم تجهيز هذه الحزمة لرفعها مباشرة إلى مستودع GitHub وبناء نسخة **Windows Portable (.exe)** تلقائياً عبر **GitHub Actions**.

## ملاحظة مهمة بخصوص `xlsx.full.min.js`
ملف `index.html` يشير إلى `xlsx.full.min.js` محلياً مع احتياط CDN. إذا كنت تبني في بيئة معزولة بالكامل عن الإنترنت، ضع نسخة `xlsx.full.min.js` بجانب `index.html` قبل الرفع.

## خطوات التشغيل
1. ارفع جميع الملفات (بما فيها مجلد `.github/workflows/main.yml`) إلى جذر المستودع.
2. افتح تبويب **Actions** في GitHub، ثم شغّل الـ Workflow أو انتظر اكتماله.
3. حمّل `MasterLeaderInventory-Portable-1.0.0.exe` من قسم **Artifacts**.
