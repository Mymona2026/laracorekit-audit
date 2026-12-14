# تقرير مراجعة الكود (Code Review Report)

**الـ Skill:** `laravel-best-practices` (AsyrafHussin/agent-skills) · كل النتائج من قراءة الكود (لم تُنفَّذ).

| # | Issue | File & Line | Severity | Suggested Solution |
|---|---|---|---|---|
| C1 | دوال الصلاحيات (`canView/canEdit/…`) مكررة 3 مرات (DRY) | `BlogResource.php:87-143`, `UserResource.php:67-115`, `RoleResource.php:64-111` | Medium | Policies (Filament تستخدمها تلقائيًا) أو Trait |
| C2 | صفحة Settings ≈380 سطر تجمع الفورم والتحميل والحفظ والـ Cache (SRP) | `Settings.php` | Medium | فصل منطق الحفظ بـ Service |
| C3 | منطق (تسجيل الخروج/تبديل اللغة) داخل Closures | `Auth/routes/web.php:24`, `CoreServiceProvider.php:58` | Low (أسلوب) | Controllers. **ملاحظة:** لا يمنع `route:cache` (تحقق عملي) |
| C4 | عدم اتساق: `$casts` خاصية بـ Blog ودالة بـ User، ونطاقان لـ Core (`LaraCoreKit\Core`/`Modules\Core`)، وملفا `AdminPanelProvider` | `Blog.php:33`, `composer.json` autoload | Low | توحيد الأسلوب |
| C5 | نصوص إنجليزية بلا ترجمة (عناوين Filament، رسالة الدخول) | `BlogForm.php`, `Login.php:51` | Low | `__()` + ملفات lang — رسالة الدخول **مُصلحة** |

**نقاط إيجابية:** بنية Modules واضحة، `Rate Limit` على الدخول والتسجيل، `sanitizeHtml` لمحتوى المقالات، إعدادات PHPStan/Pint، وملف `phpunit.mysql.xml`.
