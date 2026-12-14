# تقرير الاختبارات (Testing Report)

**الـ Skill:** `laravel-testing` (AsyrafHussin/agent-skills) — مخصص لكتابة الاختبارات، فاستخدمته كمرجع لتقييم الموجود دون كتابة اختبارات بمرحلة الفحص.

## 1. الوضع الحالي
| | قبل الإصلاحات | بعد الإصلاحات |
|---|---|---|
| `php artisan test` | 1 passed، **26 deprecated** (121 assertions) | **27 passed** (121 assertions) |

سبب الـ deprecated: الثابت `PDO::MYSQL_ATTR_SSL_CA` متقادم بـ PHP 8.5 (مثبّت عندي 8.5.12) بملف `config/database.php` (سطرا 61 و81). أُصلح بـ commit `192e531`.

## 2. النتائج
| # | Issue | File & Line | Severity | Suggested Solution | الحالة |
|---|---|---|---|---|---|
| T1 | لا اختبار لإنشاء مقال عبر فورم Filament؛ الاختبارات تستخدم `Blog::create()` مباشرة فتتخطى الفورم، ولهذا لم تكشف خطأ `user_id` | `PackageSecurityTest.php:144, :179` | High (ثغرة تغطية) | `Livewire::test(CreateBlog::class)->fillForm(...)->call('create')` | مفتوح (والدليل أن الخطأ نجا من 19 اختبارًا) |
| T2 | لا اختبارات للبحث والتصنيف، رفع الصورة، حفظ الإعدادات، تسجيل الخروج، تبديل اللغة | `tests/Feature` | Medium | Feature tests لكل واحد | مفتوح |
| T3 | حالات حدّية: تصنيف غير JSON يسبب خطأ بصفحة المقال، ونص بحث فيه `%` أو `_` | `BlogDetail.php:30`, `BlogList.php:38` | Low | Edge-case tests | مفتوح |
| T4 | اختباران قالبيان (`assertTrue(true)`) | `tests/Unit/ExampleTest.php:12` | Low | حذف أو استبدال | مفتوح |
| T5 | 26 اختبارًا بحالة deprecated على PHP 8.5 | `config/database.php:61, :81` | Low/Medium | `Pdo\Mysql::ATTR_SSL_CA` بشرط الإصدار | ✅ **مُصلح** |

## 3. ما هو موجود
19 اختبارًا أمنيًا بـ `PackageSecurityTest` (الدخول وRate-limit، الصلاحيات، تعقيم HTML، إعادة كلمة المرور، رفع الصور…) + اختبارات الوحدات والـ Starter. إعدادات PHPStan وPint جاهزة.

## 4. حدود
لم أكتب اختبارات جديدة (لم تكن ضمن الإصلاحات الخمسة)، ولم أقِس Coverage.
