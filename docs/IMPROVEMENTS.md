# التحسينات (Improvements) — قبل / بعد

**المشروع:** LaraCoreKit · **البيئة:** Windows، PHP 8.5.12، Laravel 13.46، SQLite · **الأساس:** commit `d7a2d7b`

## 1. الإصلاحات الخمسة
| # | المشكلة | الإصلاح | Commit | قبل | بعد |
|---|---|---|---|---|---|
| 1 | إنشاء مقال يفشل: `NOT NULL constraint failed: blogs.author_id` | `Select::make('user_id')` → `'author_id'`، و`TextEntry` → `author.name` | `2fb9274` | خطأ عند Create | المقال يُحفظ بدون خطأ |
| 2 | قائمة المدونة تجلب `content` الكامل | `->select([...])` بأعمدة الكرت فقط | `a3fc69d` | 58.53–58.55 MB | 57.55–57.57 MB (≈ −1 MB) |
| 3 | 81 ثغرة بالمكتبات | `composer update` (+ نشر أصول Filament) | `9a02a93`, `199bcf1` | **81** ثغرة / 22 مكتبة | **0** |
| 4 | 26 اختبارًا deprecated على PHP 8.5 | `Pdo\Mysql::ATTR_SSL_CA` بشرط الإصدار | `192e531` | 1 passed + 26 deprecated | **27 passed** |
| 5 | رسالة فشل الدخول إنجليزية ثابتة | `__()` + ترجمة عربية بـ `lang/ar.json` | `c01a63e` | نص ثابت | مترجمة |

### أرقام Fix 3
| الحزمة | قبل | بعد |
|---|---|---|
| laravel/framework | 13.37.0 | 13.46.0 |
| filament/filament | 5.10.2 | 5.12.6 |
| livewire/livewire | 4.4.7 | 4.4.13 |
| symfony/* | 7.4.x | 8.2.x (إصدار رئيسي جديد؛ 27 اختبارًا ما زالت ناجحة) |

الأدلة: `docs/evidence/audit-before.txt` و`audit-after.txt`.

## 2. القياس وحدوده
- `/blog` (30 مقال): الاستعلامات 6 قبل وبعد، والوقت 9–22 ms بلا فرق يُعتد به.
- القياس بـ `tinker` وليس HTTP حقيقي، ورقم الذاكرة يتضمن ذاكرة tinker، فهو للمقارنة فقط.
- **لا أدّعي تحسّنًا في Response Time.** الأثر الوحيد المقيس بالأداء ≈ 1 MB ذاكرة على بيانات اختبار كبّرتها (108 KB للمقال).
- تثبيت Composer فشل بـ `Permission denied` على ويندوز وانحل بـ `COMPOSER_MAX_PARALLEL_HTTP=1` (ملاحظة بيئة).

## 3. إعادة الفحص بعد الإصلاح
أعدت مطابقة نتائج الـ Skills مع الكود الجديد (قراءة ثابتة + `composer audit` + `php artisan test` على جهازي):

| النتيجة | بعد الإصلاح |
|---|---|
| S1 ثغرات المكتبات | ✅ انحلّت (0) |
| S2 `user_id` | ✅ انحلّت |
| S5 رسالة الدخول | ✅ انحلّت |
| D2/P5 `select *` | ✅ انحلّت (دليل SQL) |
| T5 deprecated | ✅ انحلّت (27 passed) |
| S3 الصورة، S4، S6–S13، D1/D3–D7، P2–P4، C1–C5، T1–T4 | مفتوحة (خارج الإصلاحات الخمسة) |

الـ diff بين النسخة الأصلية والمحدّثة يطابق الـ commits الخمسة فقط (لا تعديلات غير مرتبطة).

## 4. التحقق اليدوي المتبقي (أكمليه قبل التسليم)
- [ ] `/login` بالعربية بكلمة مرور خاطئة تعرض الرسالة العربية (لقطة)
- [ ] `/admin` تفتح بعد تحديث المكتبات
- [ ] `/admin/blogs/create` تحفظ مقالًا Published بدون صورة، ويظهر في `/blog`
- [ ] `curl.exe -I http://127.0.0.1:8000/` لفحص الـ Security Headers (S10)

## 5. ملاحظات منهجية
- استخدمت Claude بالمحادثة (الخطة المجانية لا تشمل Claude Code)؛ الـ Skills (6) مأخوذة من مستودعات جاهزة وفي `.claude/skills/` بعد قراءة `SKILL.md` والتأكد أنها بلا Scripts.
- المصادر: AsyrafHussin/agent-skills (4)، hadyfayed/laravel-agent (`laravel-performance`)، noartem/skills (`laravel-performance-caching`).
- توقّعات أخطأت بها وصحّحتها بالتحقق: `route:cache` (توقعت فشله فنجح)، وسبب `author_id` (ظننته Mass Assignment فكان اسم حقل).
