# تقرير قاعدة البيانات (Database Report)

**الـ Skill:** `laravel-database-optimization` (AsyrafHussin/agent-skills) · القاعدة: SQLite

| # | Issue | File & Line | Severity | Suggested Solution | الحالة |
|---|---|---|---|---|---|
| D1 | بحث/تصنيف بـ `LIKE` و`json_extract` على أعمدة JSON بلا Index | `BlogList.php:38-43` | Medium | جدول categories أو Generated column + Index | مفتوح |
| D2 | `select *` يجلب `content` الكبير والكرت لا يعرضه | `BlogList.php:34-47` | Medium | `->select([...])` | ✅ **مُصلح** |
| D3 | صفحة الإعدادات: ≈26 قراءة Cache لـ ≈14 مفتاح، وكل قراءة استعلام (`CACHE_STORE=database`) | `Settings.php:51-70, :348-355` | Medium | `pluck('value','key')` أو مفتاح Cache واحد | ⚪ من الكود، لم أقِسه |
| D4 | لا Index مركّب لـ `published()` | `Blog.php:52`, migration `create_blogs_table.php` | Low | `index(['status','published_at'])` | مفتوح |
| D5 | Index مكرر على `settings.key` (`unique()` + `index()`) | migration `create_settings_table.php` | Low | حذف `->index('key')` | مفتوح |
| D6 | تحميل `author` للمقالات المرتبطة والكرت لا يعرضه | `BlogDetail.php:31` | Low | حذف `with(['author'])` | مفتوح |
| D7 | 3 استعلامات `count()` بلوحة الأدمن | `OverviewStats.php:19-25` | Low | `groupBy('status')` | مفتوح |
| D8 | احتمال N+1 بقائمة المدونة | `BlogList.php:45` | — | — | ❌ **False Positive**: log فيه `select * from "users" where "users"."id" in (1)` فقط |

## الأدلة
- قبل Fix 2: `select * from "blogs" … limit 9`. بعده: `select "id","author_id","slug","title","excerpt","category","published_at" from "blogs" … limit 9`.
- الفهارس الموجودة: `status`, `featured`, `published_at` (منفصلة) بجدول `blogs`.
- حدود: لم أستخدم `EXPLAIN`، وبيانات الاختبار 30 صف فقط، فأثر الفهارس لن يظهر بالأرقام.
