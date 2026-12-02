# CAISSECAFE - Setup Windows (.exe)

1. أنشئ مستودع GitHub وارفع إليه كل ملفات هذا المجلد (مع `.github/workflows/build.yml`).
2. تبويب **Actions** ← **Build Windows Setup** ← انتظر الانتهاء (2 إلى 4 دقائق).
3. افتح التشغيل المنتهي ← **Artifacts** ← حمّل **CAISSECAFE-Setup** (zip) ← بداخله: `CAISSECAFE-Setup-1.0.0.exe`.

لإعادة البناء: Actions ← Build Windows Setup ← Run workflow.

## إضافة أكواد تفعيل جديدة
1. ولّد أكواد التفعيل وانسخ بصماتها (SHA-256).
2. في GitHub افتح `app/index.html` ← أيقونة القلم ← ابحث عن `const VALID = [` والصق البصمات (مع فاصلة بين كل بصمة).
3. اضغط **Commit changes** ← يبدأ البناء تلقائياً ← حمّل Setup جديداً.

> غيّر البصمات الافتراضية قبل البيع، فأكوادها معروفة.

## ملاحظات
- البيانات تُحفظ على جهاز العميل. للنسخ الاحتياطي: Réglages ← Exporter JSON.
- يحمّل البناء مكتبات Tailwind وhtml2pdf داخل التطبيق، فيعمل بدون إنترنت (الخط الخاص فقط يحتاج إنترنت وإلا يُستبدل بخط النظام).
