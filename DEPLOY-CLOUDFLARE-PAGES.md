# Cloudflare Pages

هذا المشروع جاهز الآن للنشر على `Cloudflare Pages`.

## الإعدادات الصحيحة

- Framework preset: `None`
- Build command: اتركه فارغًا
- Build output directory: `.`
- Root directory: `/`

## ما تم تجهيزه داخل المشروع

- `wrangler.toml` لتجهيز النشر على Cloudflare Pages
- `_redirects` لإتاحة روابط نظيفة مثل `/marketplace`
- `_headers` لتحسين بعض رؤوس الأمان والكاش
- `404.html` كصفحة خطأ مخصصة

## أسرع طريقة للنشر

1. ارفع المشروع إلى GitHub.
2. افتح Cloudflare Pages.
3. اختر `Connect to Git`.
4. اربط المستودع.
5. ضع الإعدادات المذكورة أعلاه.
6. اضغط `Save and Deploy`.

## ملاحظات

- الموقع ثابت بالكامل، لذلك لا يحتاج Node.js أو build process.
- الروابط الحالية بصيغة `.html` ستعمل كما هي.
- كذلك الروابط النظيفة مثل `/marketplace` ستعمل عبر `_redirects`.
