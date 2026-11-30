# دليل ربط المنظومة مع Supabase والنشر المباشر التلقائي من GitHub

تم إزالة ملفات **Coolify / Docker** وتجهيز المنظومة للعمل مباشرةً مع **Supabase** كقاعدة بيانات مركزية (قراءة وكتابة ومزامنة لحظية Realtime) مع النشر التلقائي الفوري عند كل تحديث يُرفع على **GitHub**.

---

## الخطوة ١: ربط قاعدة بيانات Supabase
1. افتح لوحة تحكم **Supabase**: [https://supabase.com/dashboard](https://supabase.com/dashboard)
2. افتح مشروعك ← **SQL Editor** ← نفّذ ملفات المجلد `supabase/migrations/` بالترتيب الزمني، وأهمها:
   - `20261127_system_users_rbac.sql` (المستخدمون والصلاحيات وكلمات المرور)
   - `20261127_hr_personnel_full_schema.sql` و `20261128_hr_full_extensions_and_archive.sql` (جداول الموارد البشرية والأرشيف)
   - `20261128_enable_supabase_realtime.sql` (تفعيل المزامنة اللحظية Realtime)
3. من **Project Settings → API** انسخ القيم التالية:
   - `Project URL`
   - `anon / public key`
   - `service_role key` *(سري للخادم فقط)*

---

## الخطوة ٢: تفعيل النشر المباشر التلقائي مع GitHub (عبر Vercel — الموصى به لـ Next.js)
> يدعم المشروع أيضاً النشر التلقائي بنفس الطريقة على **Netlify** (`netlify.toml`) أو **Render** (`render.yaml`)، وتم ضبط إصدار **Node.js 22** تلقائياً في الإعدادات.

1. ارفع الكود على مستودعك في **GitHub** (فرع `main`).
2. ادخل إلى [https://vercel.com/new](https://vercel.com/new) ← اختر **Import Git Repository** واختر مستودع المشروع.
3. أضف متغيرات البيئة (**Environment Variables**) في إعدادات المشروع:
   - `SUPABASE_URL` = رابط مشروع Supabase
   - `SUPABASE_SERVICE_ROLE_KEY` = مفتاح `service_role`
   - `NEXT_PUBLIC_SUPABASE_URL` = نفس رابط مشروع Supabase
   - `NEXT_PUBLIC_SUPABASE_ANON_KEY` = المفتاح العام `anon`
   - `AUTH_SECRET` = نص عشوائي طويل (32 حرفاً على الأقل)
   - `ADMIN_BOOTSTRAP_PASSWORD` و `FACTORY_RESET_PASSWORD`
4. تأكد من تفعيل **Auto-Deploy / Git Integration** في إعدادات المشروع (**Settings → Git ← Production Branch: `main`**) — وهو مفعّل تلقائياً بمجرد ربط المستودع.
5. اضغط **Deploy**؛ وبعد صدور الرابط انسخه في `APP_URL` مع إعادة نشر واحدة.
6. للتحقق من نجاح الاتصال بـ Supabase افتح المسار `/api/health` لتظهر القيمة `"supabaseConfigured": true`.

---

## الخطوة ٣: كيف يتم التحديث المباشر لاحقاً؟
بمجرد ربط المستودع، عند رفع أي تعديل جديد على GitHub (`git push origin main`):
- يتحقق **GitHub Actions** (`.github/workflows/ci.yml`) من سلامة الكود والبناء تلقائياً.
- تسحب منصة النشر التحديث مباشرةً وتنشر النسخة الجديدة على نفس الرابط خلال دقيقة واحدة دون أي تدخل يدوي.
