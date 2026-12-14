# تقرير الأمان (Security Report)

**المشروع:** LaraCoreKit (Laravel 13.x + Filament 5 + Livewire 4) · **الحالة الأصلية:** commit `d7a2d7b` (Baseline before audit)
**الـ Skill المستخدم:** `laravel-owasp-security` (AsyrafHussin/agent-skills) · **الأداة:** Claude (محادثة) + فحص يدوي على جهازي

## 1. طريقة الفحص وحدودها
- قرأت `SKILL.md` وملفات القواعد قبل التشغيل؛ الـ Skill كله Markdown ولا يحتوي Scripts.
- الفحص كان **قراءة ثابتة للكود (static)** بدون تعديل أي ملف وبدون كتابة اختبارات (الـ Skill يقترح كتابة Pest tests، فمنعتها حسب شرط Task 3).
- الـ Skill مبني على Laravel + React/Inertia؛ المشروع Livewire/Filament، فنتائج React (R1–R6) = غير منطبقة.
- `composer audit` شُغّل على جهازي (نتيجة فعلية)، ولم يتم أي اختبار على سيرفر حقيقي.

## 2. جدول الفحص (Task 3)
| # | Issue | File & Line | Severity | Suggested Solution | التحقق |
|---|---|---|---|---|---|
| S1 | 81 ثغرة معروفة في 22 مكتبة (4 High) | `composer.lock` | High | `composer update` ثم إعادة `composer audit` | ✅ منفّذ (`audit-before.txt`) |
| S2 | حقل الكاتب `user_id` والعمود `author_id` (الـ migration غيّر الاسم) فيفشل إنشاء أي مقال | `BlogForm.php:112`, `BlogInfolist.php:16`, migration `add_category_to_blogs_table.php:16` | High (وظيفي) | تغيير الاسم إلى `author_id` | ✅ خطأ ظهر فعليًا |
| S3 | صورة المقال تُرفع ولا تُربط بـ Media Library (حقل `featured_image` غير موجود بالجدول) | `BlogForm.php:143-150`, `Blog.php:55-61`, `blog-detail.blade.php:5` | Medium | `SpatieMediaLibraryFileUpload` | 🟡 من الكود فقط (بحث grep) |
| S4 | `/register` يكشف أن الإيميل مسجّل (`unique:users`) | `Register.php:38` | Low | رسالة عامة أو تحقق مخفي | ✅ ظهرت الرسالة فعليًا |
| S5 | رسالة فشل الدخول إنجليزية ثابتة | `Login.php:51` | Low (Localization) | `__()` + ملف ترجمة | ✅ |
| S6 | الصلاحيات: `hasRole([...])` في مكان و`can()` في مكان آخر | `PermissionResource.php:64-80` مقابل `RoleResource.php:64-80` | Low | توحيد الأسلوب | ⚪ لم يُتحقق منه |
| S7 | `edit-blog` بدون تحقق من صاحب المقال | `BlogResource.php:103-106` | Low | Policy بشرط الملكية (قرار تصميم) | ⚪ لم يُتحقق منه |
| S8 | `->image()` قد يقبل SVG (XSS مخزّن محتمل) | `BlogForm.php:143`, `Settings.php:131-146` | Needs validation | تحديد jpg/png/webp. ملاحظة: يوجد اختبار `settings upload rejects executable and oversized images` | ⚪ لم يُتحقق منه |
| S9 | `APP_DEBUG=true` و`LOG_LEVEL=debug` بملف المثال | `.env.example` | Hardening | `false` في الإنتاج | ✅ (grep) |
| S10 | لا Security Headers: غابت `X-Frame-Options` و`X-Content-Type-Options` و`Content-Security-Policy` و`Referrer-Policy` | `bootstrap/app.php:14-19` | Hardening | Middleware للـ headers | ✅ `curl.exe -I http://127.0.0.1:8000/` (سيرفر `artisan serve` محلي؛ بالإنتاج قد يضيفها Nginx/Apache) |
| S10b | ترويسة `X-Powered-By: PHP/8.5.12` تكشف نسخة PHP | إعداد PHP/السيرفر (`expose_php`) | Low | `expose_php=Off` أو حذفها بالسيرفر | ✅ نفس الأمر |
| S11 | تسجيل مفتوح بدون تحقق من الإيميل | `User.php:5`, `laracorekit.php:9` | Hardening | تفعيل `MustVerifyEmail` | ⚪ |
| S12 | `SESSION_SECURE_COOKIE` فارغ و`SESSION_ENCRYPT=false` | `config/session.php:172, :50` | Hardening | تفعيلها في الإنتاج | ⚪ |
| S13 | سياسة كلمة المرور 8 أحرف فقط | `Register.php:39`, `UserForm.php:48` | Hardening | `Password::min(12)->mixedCase()` | ⚪ |

## 3. التحقق اليدوي (Task 4)
| الفحص | النتيجة | الدليل |
|---|---|---|
| S2 `user_id` | ✅ مؤكد | الكود + الخطأ `NOT NULL constraint failed: blogs.author_id` |
| S3 الصورة | ✅ مؤكد (من الكود) | لا يوجد `addMedia`/`SpatieMediaLibraryFileUpload` بالمشروع؛ لم تُجرَّب عمليًا |
| S4 `/register` | ✅ مؤكد | رسالة "The email has already been taken" |
| `/forgot-password` يكشف الإيميل | ❌ False Positive | الرسالة عامة: "If an account exists…" + الاختبار `reset link response does not disclose account existence` يمرّ |
| `route:cache` يفشل بسبب Closures | ❌ False Positive | الأمر نجح: "Routes cached successfully" |
| S1 الثغرات | ✅ مؤكد | `composer audit`: 81 |
| S10 Security Headers | ✅ مؤكد | `curl.exe -I`: الـ 4 headers غايبة، و`X-Powered-By` ظاهر. (ملاحظة: كوكي الجلسة فيه `httponly` و`samesite=lax`، وبدون `Secure` لأن السيرفر `http` محلي) |

## 4. نتائج مبالغ فيها / False Positives (من مراجعة الكود)
- `{!! !!}` في `blog-detail.blade.php:70`: المحتوى يمر بـ `sanitizeHtml()` (واختبار `public post html is sanitized` يمر)، والـ JSON-LD (سطر 23) يستخدم `JSON_HEX_*`.
- "SQL Injection" في `"title->{$locale}"` (`BlogList.php:38-43`): الـ `$locale` مفلتر بقائمة بيضاء (`SetLocale.php:22`) ونص البحث Bound.
- Mass Assignment: `User::$fillable` لا يحتوي roles/verified؛ و`author_id` موجود بـ `$fillable` في `Blog` (فمشكلة S2 **ليست** Mass Assignment).
- CSRF وRate-limit للدخول: موجودان (اختبار `login blocks valid credentials after repeated failures`).

> ملاحظة: هذه الأربعة مبنية على قراءة الكود + الاختبارات الجاهزة، وليست اختبار اختراق فعلي.

## 5. ترتيب الأولويات
1. **S1** ثغرات المكتبات (High، مُصلح)
2. **S2** تعطل إنشاء المقالات (High وظيفي، مُصلح)
3. **S3** الصورة (Medium، مفتوح)
4. **S9–S13** Hardening للإنتاج (مفتوح)
5. **S4, S6, S7, S8** (Low/Needs validation، مفتوح)

## 6. الحالة بعد الإصلاح
| البند | بعد الإصلاح |
|---|---|
| S1 | ✅ `composer audit`: **0** (`audit-after.txt`) |
| S2 | ✅ إنشاء مقال بدون خطأ (تجربة يدوية) |
| S5 | ✅ `__()` + ترجمة عربية |
| باقي البنود | مفتوحة (لم تكن ضمن الإصلاحات الخمسة) |
