# التشريعات المصرية – نظام الإدارة والتحليل (Django + PostgreSQL)

## التشغيل
```bash
python -m venv venv && source venv/bin/activate
pip install -r requirements.txt
createdb egl   # أو أنشئ قاعدة PostgreSQL وفق .env.example
export $(grep -v '^#' .env.example | xargs)   # عدّل القيم أولًا
python manage.py makemigrations legislation
python manage.py migrate
python manage.py seed          # مستخدمون تجريبيون + 12 تشريعًا (بيانات توضيحية)
python manage.py runserver
```
الدخول: `admin` / `reviewer` / `entry` / `researcher` – كلمة المرور من `SEED_PASSWORD` (الافتراضي `ChangeMe#2026`). **غيّرها فورًا.**

## الأدوار
- **مدير النظام:** المستخدمون والإعدادات وسجل العمليات، بلا تعديل تشريعات (حتى في /admin).
- **المراجع القانوني:** إضافة وتعديل وحذف ونشر مباشر، واعتماد/رفض اقتراحات المدخلين، وإضافة العلاقات.
- **مدخل البيانات:** اقتراح إضافة/تعديل يظهر للنشر بعد الاعتماد.
- **الباحث القانوني:** بحث وتحليل ومقارنة وتقارير.

## ملاحظات
- البحث: PostgreSQL Full-Text (config `simple` + فهرس GIN) مع أنماط `131 لسنة 1948` و`مادة 5`.
- PDF بالعربية يحتاج خطًا يدعم العربية: اضبط `ARABIC_FONT_PATH`.
- النسخ الاحتياطي: `pg_dump -Fc egl > backup_$(date +%F).dump` عبر cron يوميًا.
- الإنتاج: `DJANGO_DEBUG=0` وHTTPS وSECRET_KEY قوي، وشغّل `collectstatic` مع gunicorn خلف Nginx.
- البيانات المبدئية تجريبية: أدخل النصوص من مصادر موثوقة (الجريدة الرسمية/بوابة التشريعات) مع المصدر وتاريخ التحديث.
