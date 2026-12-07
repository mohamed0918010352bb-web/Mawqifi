# Mawqifi APK (Capacitor)
## أسهل طريقة بدون تثبيت أي برنامج (GitHub)
1. أنشئ حساباً مجانياً على github.com ثم مستودعاً جديداً (New repository).
2. ارفع كل محتويات هذا المجلد (بما فيه المجلد المخفي .github) إلى المستودع.
3. افتح تبويب Actions ثم Build APK ثم Run workflow. بعد 5-10 دقائق افتح التشغيل المكتمل ونزّل Mawqifi-APK.
4. فك الضغط وانقل app-debug.apk إلى الهاتف وثبّته (اسمح بالتثبيت من مصدر غير معروف).
## على جهازك (Node 20 + JDK 17 + Android Studio)
npm install && npx cap add android && npx cap sync android && npx cap open android  (ثم Build > Build APK)
أضف CAMERA وACCESS_FINE_LOCATION في AndroidManifest.xml.
## ملاحظات
- قراءة الصور بالذكاء الاصطناعي لا تعمل خارج claude.ai (تحتاج خادماً)؛ الإدخال اليدوي يعمل.
- نسخة debug للتجربة فقط؛ للنشر في Google Play يلزم توقيع release.
