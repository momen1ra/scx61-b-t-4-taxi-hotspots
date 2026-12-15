# 🌐 دليل الموقع والملفات — كل حاجة بتاع إيه

> **الملف ده إيه؟** دليلك أنت (وساعات الفريق) — بيوصف كل ملف في الريبو،
> وبيشرح الويب سايت بتاعنا: فين، عامل إيه، وإزاي تغيّره.

---

## 1️⃣ الويب سايت بتاعنا

### 🔗 الرابط
```
https://momen1ra.github.io/scx61-b-t-4-taxi-hotspots/
```
- **مجاني ودائم** — مستضاف على GitHub Pages (بيسحب من مجلد `docs/` تلقائيًا)
- **بيبان لأي حد** من غير ما يفتح جيت هاب — تحطه في العرض بكرة وفي الـLinkedIn
- **الملف المصدر:** `docs/index.html` (صفحة واحدة — HTML + CSS، مفيش أي حاجة تانية)

### 📄 أقسام الصفحة (بالترتيب)

| # | القسم | بيقول إيه |
|---|---|---|
| 1 | Hero | العنوان + وصف المشكلة + أزرار (GitHub · Slides · Failure log · v1.0) |
| 2 | Results at a glance | أرقام سريعة: PASS · 9.27M رحلة · 18 تشغيل |
| 3 | Hotspot map | خريطة الـ24 ساعة (الدليل الرئيسي بتاع المشروع) |
| 4 | Benchmark | جدول الأرقام + speedup.png + architecture.png + تفسير "ليه 4 workers أبطأ" |
| 5 | **Live demo (تفاعلي)** | تيرمنال على الموقع بتدوس فيه — Start cluster · Run job · Test · Benchmarks · Hotspot map (خرج حقيقي) |
| 6 | Watch it run | لقطة التيرمنال الحقيقية + شرح الـ3 خطوات (serial → spark → PASS) |
| 7 | Run it in one command | أوامر التشغيل الجاهزة للنسخ |
| 8 | Bugs we hit | 3 أخطاء من FAILURE_LOG (FileNotFound · Schema · 4 workers أبطأ) |
| 9 | Deliverables | checklist المقرر: إيه اللي في الريبو ومكتمل |
| 10 | Team B-T-4 | الأعضاء الخمسة بروفايلاتهم |
| 11 | Footer | بيانات المقرر + رخصة الداتا |

> **وسوم المشاركة (OG):** الصفحة فيها `og:title` و`og:description` و`og:image`
> — يعني أول ما تحط اللينك في فيسبوك/لينكدإن **هيطلع بعنوان وصورة الخريطة** تلقائيًا.

### ✏️ إزاي أعدّل فيه (قولي وأنا أعمله، أو أنت لو عايز):

1. افتح `docs/index.html` بأي محرر نصوص
2. عدّل النص اللي عايزه (الأرقام انتبه: **لو غيّرت القياسات لازم تتغير هنا كمان**)
3. ارفعه:
   ```bash
   git add docs/index.html
   git commit -m "Update landing page"
   git push
   ```
4. **الموقع بيتupdate لوحده في ~1 دقيقة** (GitHub Pages بي rebuild تلقائي)

> ⚠️ **الأرقام في الموقع لازم تطابق README §7 و results.csv** — المندوبة ممكن تقارن.

---

## 2️⃣ خريطة الملفات — كل ملف بتاع إيه

### 📁 الجذر (أول ما تفتح الريبو)

| الملف | بتاع إيه |
|---|---|
| `README.md` | **أهم ملف** — 12 قسم: المشكلة، التشغيل، الأرقام، القياسات. أول حاجة المندوبة بتشوفها |
| `TASKS.md` | مهام الفريق + جدول النسب + قسم ✍️ اللي كل عضو كتب فيه جملته |
| `CONTRIBUTIONS.md` | **مطلوب في المقرر**: جدول — مين ماسك إيه + النسب (20%×5) |
| `Makefile` | الأوامر المختصرة: `make run` / `make bench` / `make test` |
| `docker-compose.yml` | تعريف الكلاستر: master + 4 workers + job |
| `Dockerfile` | صورة الدوكر اللي بتشتغل فيها كل حاجة (Spark 3.5.6) |
| `run.sh` | **سكربت التشغيل الكامل**: serial → distributed → اختبار الصحة (اللي شغّلناه قدامك) |
| `requirements.txt` | مكتبات بايثون المطلوبة |

### 📁 `src/` — الكود

| الملف | بتاع إيه |
|---|---|
| `src/serial/hotspots.py` | **الـbaseline**: حساب الـhotspots بـpandas على جهاز واحد (المرجع) |
| `src/distributed/hotspots.py` | **كود Spark الموزّع**: الـgroupBy اللي بيعمل shuffle (الجزء بتاع أحمد) |
| `src/build_sample.py` | بيبني العيّنة الصغيرة من الداتا الكبيرة |

### 📁 `tests/`

| الملف | بتاع إيه |
|---|---|
| `tests/test_correctness.py` | **بيطبع PASS/FAIL** — بقارن نتيجة الاتنين سطر بسطر (245,918 = 245,918) |

### 📁 `benchmarks/` — القياسات

| الملف | بتاع إيه |
|---|---|
| `benchmarks/run_benchmarks.sh` | **الهارنس الرسمي**: 1/2/4 workers × 3 تكرارات × شهر/3 شهور = 18 تشغيل |
| `benchmarks/results.csv` | **كل التوقيتات الخام** (الأرقام الأصلية لكل الأماكن التانية) |
| `benchmarks/plot_speedup.py` | بيولّد `docs/speedup.png` من results.csv |
| `benchmarks/plot_hotspot_map.py` | بيولّد خريطة الـ24 ساعة من `out/full_3m.csv` |
| `benchmarks/out/` | ناتج التشغيل (مش مرفوع — في .gitignore) |

### 📁 `docs/` — التوثيق والموقع

| الملف | بتاع إيه |
|---|---|
| `docs/index.html` | **🔑 الويب سايت** (اللي فوق) |
| `docs/WEBSITE.md` | **الملف ده** — دليلك للكل |
| `docs/slides.pdf` | **الـslides الرسمية** (10 شرائح) — بتتولّد من `make_slides.py` |
| `docs/demo.mp4` | **📹 فيديو الديمو** (3:19 دقيقة، تسجيل شاشة حقيقي، من غير صوت) — مرتبط في README §3 |
| `docs/make_slides.py` | كود توليد الـslides (لو عدّلت الأرقام، شغّله يحدّثها) |
| `docs/speedup.png` | رسم الـspeedup (مطلوب في المقرر) |
| `docs/hotspots_per_hour.png` | **خريطة الـhotspots لكل ساعة** (proof المقرر) |
| `docs/architecture.png` | رسم بنية الكلاستر |
| `docs/make_architecture.py` | كود توليد الرسم ده |
| `docs/FAILURE_LOG.md` | **6 حوادث حقيقية** (B1–B6) + قسم استخدام الذكاء الاصطناعي |
| `docs/screenshots/terminal.png` | لقطة التيرمنال (اللي في الويب سايت + الـslides) |
| `docs/make_terminal_shot.py` | كود عمل اللقطة دي |
| `docs/spec/` | ملفات المقرر الأصلية (مش مرفوعة — في .gitignore) |

### 📁 `data/` — الداتا

| الملف | بتاع إيه |
|---|---|
| `data/README.md` | فين تحمّل الداتا + الحجم + الرخصة (مطلوب في المقرر) |
| `data/download.sh` | سكربت تحميل بيانات TLC (مكتملة — **ممنوع** تحط الداتا نفسها في الريبو) |
| `data/sample/yellow_sample.parquet` | **عيّنة 1.7MB** (< 5MB ✅) عشان الديمو يشتغل بسرعة |
| `data/sample/zone_centroids.csv` | إحداثيات 263 منطقة في نيويورك (بيحوّل الإحداثيات لخريطة) |

---

## 3️⃣ خريطة سريعة — "لو عايز أعرف مين بيكتب فين"

```
عايز تفهم المشكلة؟          → README.md
عايز تشغّل المشروع؟         → run.sh  أو  make run
عايز الأرقام؟               → benchmarks/results.csv  ← المصدر الأول
عايز تغيّر رقم في السلايدز؟ → docs/make_slides.py ثم شغّله
عايز تغيّر الموقع؟          → docs/index.html
عايز تشرح bug حصل؟         → docs/FAILURE_LOG.md
عايز مين عمل إيه؟           → CONTRIBUTIONS.md  +  TASKS.md
عايز تغيّر القياسات نفسها؟  → benchmarks/run_benchmarks.sh (انتبه: أرقام رسمية)
```

---

## 4️⃣ سجل التعديلات (آخر ما اتعمل)

| التاريخ | إيه اللي اتعمل | فين |
|---|---|---|
| 15/12 | إنشاء الويب سايت + تفعيل GitHub Pages | `docs/index.html` |
| 15/12 | إضافة قسم "Watch it run" باللقطة الحقيقية | `docs/index.html` |
| 15/12 | إضافة قسم "Bugs we hit" + قسم "Deliverables" + وسوم مشاركة (OG) | `docs/index.html` |
| 15/12 | ربط لينك الموقع في أول README | `README.md` |
| 15/12 | كتابة الدليل ده | `docs/WEBSITE.md` |
| 15/12 | تصوير فيديو الديمو (3:19) وربطه في README §3 + تحديث الموقع | `docs/demo.mp4` |
| 15/12 | إضافة قسم Live demo التفاعلي (تيرمنال بيشتغل في المتصفح) | `docs/index.html` |

---

## 5️⃣ أوامر نسخة سريعة (للموقع)

```bash
# من مجلد الريبو على جيت هاب (أو قولي أعملها):
git add docs/index.html docs/WEBSITE.md
git commit -m "Add landing page and file guide"
git push
# → الموقع بيتحدث لوحده في ~1 دقيقة
```

**رابط الموقع:** https://momen1ra.github.io/scx61-b-t-4-taxi-hotspots/
**رابط الريبو:** https://github.com/momen1ra/scx61-b-t-4-taxi-hotspots
