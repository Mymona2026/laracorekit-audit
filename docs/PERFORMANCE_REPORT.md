# تقرير الأداء (Performance Report)

**الـ Skills:** `laravel-performance` (hadyfayed/laravel-agent) + `laravel-performance-caching` (noartem/skills). لم يُسمح لهما بتعديل الكود أو تثبيت حزم أثناء الفحص (قراءة فقط).
**ملاحظة خارج المصادر المقترحة:** الـ Skills ليست من القائمة التي ذكرها الدكتور؛ اخترتهما لأنهما الأقرب لمتطلبات Caching والموارد.

## 1. القياس (صفحة `/blog`، 30 مقال، SQLite)
القياس داخل `php artisan tinker` عبر `Kernel->handle()` (3 مرات، الأولى تسخين). **هذا ليس قياس HTTP حقيقي**، وذاكرة tinker نفسها (~57 MB) داخلة بالرقم، فالمقارنة قبل/بعد فقط.

| المقياس | القيمة | هدف الـ Skill |
|---|---|---|
| الاستعلامات | 6 (7 في أول طلب) | أقل من 10 ✅ |
| الوقت (دافئ) | 9–14 ms (أول طلب 172 ms) | أقل من 200 ms ✅ (داخل tinker) |
| الذاكرة | ≈ 57.6 MB | أقل من 128 MB ✅ |

استعلامات `/blog` (من `DB::getQueryLog`): sessions، count، select blogs (limit 9)، users (in)، cache، insert/update sessions. ظهر استعلام `select "category"` في أول طلب فقط (الـ Cache يعمل).

## 2. النتائج
| # | Issue | File & Line | Severity | Suggested Solution | الحالة |
|---|---|---|---|---|---|
| P1 | Closures تمنع `route:cache` | `Auth/routes/web.php:24-30`, `CoreServiceProvider.php:58` | — | — | ❌ **False Positive** (الأمر نجح) |
| P2 | Cache التصنيفات ساعة بلا إبطال عند تعديل المقالات، ويحمّل كل الصفوف | `BlogList.php:49-59` | Medium | إبطال بالـ Model events + استعلام مباشر | مفتوح (من الكود) |
| P3 | Session/Cache/Queue على `database` = استعلامات إضافية لكل طلب | `.env.example` | Low | Redis أو file بالإنتاج | ✅ مؤكد من الـ query log |
| P4 | بحث `LIKE %…%` على JSON = full scan (يوجد debounce 300ms) | `BlogList.php:36-41` | Low | FULLTEXT/Scout عند كبر البيانات | مفتوح |
| P5 | جلب `content` الكبير بقائمة المدونة (`select *`) | `BlogList.php:34-47` | Medium | `->select([...])` | ✅ **مُصلح** (Fix 2) |

## 3. أثر Fix 2 (على محتوى 108 KB لكل مقال)
| | قبل | بعد |
|---|---|---|
| الاستعلامات | 6 | 6 |
| الوقت (دافئ) | 16–22 ms | 15–22 ms |
| الذاكرة | 58.53–58.55 MB | 57.55–57.57 MB |

التوفير ≈ **1 MB** للصفحة (≈ 1.7%)، ولا فرق في الوقت. دليل مباشر: استعلام SQL صار `select "id","author_id","slug","title","excerpt","category","published_at" …` بدل `select *`.
