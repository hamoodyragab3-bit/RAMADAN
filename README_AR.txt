ملفات تطبيق المواظبة على الطاعة (PWA):
- index.html: صفحة التطبيق مدمج بها ربط manifest.json وتسجيل Service Worker.
- manifest.json: إعدادات التثبيت والاسم والأيقونات والاتجاه العربي (RTL).
- sw.js: ملف Service Worker لتخزين ملفات الواجهة محليًا.
- icon-192.png و icon-512.png: أيقونات التطبيق بالصورة المختارة.

ارفع جميع الملفات في نفس المجلد على استضافة HTTPS (مثل Firebase Hosting أو Netlify أو GitHub Pages) ثم افتح الرابط على هاتفك وثبّت التطبيق.
