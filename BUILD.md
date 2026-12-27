# BUILD — إصدار جديد

كل إصدار جديد لازم يطلع معاه نسختين من نفس الـAPK:

1. `AC1200RouterMaster-<version>-universal.apk` — اسم الإصدار.
2. `AC1200RouterMaster-latest.apk` — اسم ثابت، نفس الملف بالظبط (نفس الحجم ونفس SHA-256).

الاسم الثابت هو اللي بتستخدمه كل الروابط المنشورة (وصف الفيديو والمقالة)، عشان الرابط يفضل شغال مهما نزل إصدار جديد:

https://github.com/telecomatta15/ac1200-router-master/releases/latest/download/AC1200RouterMaster-latest.apk

## إزاي بيحصل

workflow اسمه `latest-alias` (`.github/workflows/latest-alias.yml`) بياخد أحدث APK في آخر إصدار ويرفع منه نسخة باسم `AC1200RouterMaster-latest.apk`. بيشتغل أوتوماتيك بعد ما `attach-apk` يخلص، ولو احتجت تشغله بإيدك: تبويب Actions ← latest-alias ← Run workflow.

## تشيك بعد كل إصدار

- الاتنين موجودين في صفحة الإصدارات.
- `sha256sum` للاتنين واحد.
- الرابط الثابت فوق بيرجع 200.

## English

Every release must publish the APK twice: the versioned file (`AC1200RouterMaster-<version>-universal.apk`) and a fixed-name copy (`AC1200RouterMaster-latest.apk`) with identical bytes. All public links use the fixed name, so `releases/latest/download/AC1200RouterMaster-latest.apk` always serves the newest build. The `latest-alias` workflow does the copy.
