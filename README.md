# استوديو الفحص الحراري للمسيّرات | Drone Thermal Inspection Studio

**المبرمج مرتضى / Programmer Mortada**

- ▶️ المعاينة الحية / Live preview: https://murtaza-omr.github.io/drone-thermal-inspection-studio/
- 📦 المستودع / Repository: https://github.com/Murtaza-omr/drone-thermal-inspection-studio

## الوصف (عربي)

أداة حقيقية لتحليل مصفوفات الحرارة الراديومترية من كاميرات FLIR الحرارية على المسيّرات — مثل منصات فحص الألواح الشمسية والأسطح وخطوط الكهرباء المنتشرة في أمريكا وأوروبا ونادرة في الشرق الأوسط. حمّل أو الصق مصفوفة CSV (قيمة °C لكل بكسل كما تُصدَّر من FLIR Tools أو DJI Thermal Analysis) وستحصل فوراً على:

- **لوحة تحكم حية بارزة**: أعلى/أدنى حرارة، الوسيط، المتوسط، ΔT (الأعلى − الوسيط)، عدد ونسبة الخلايا الساخنة والباردة، عدد التجميعات، درجة انتظام الحرارة، p5/p95، الانحراف المعياري، أعلى تدرّج بين خليتين متجاورتين — كلها محسوبة فعلياً من بياناتك.
- **حكم خطورة استدلالي شفاف** على نطاقات ΔT (أقل من 5 طبيعي، 5–10 مراقبة، 10–20 مرتفع، 20–30 عالٍ، 30+ حرج) — فرز أولي، وليس شهادة فحص معتمدة.
- **خريطة حرارية تفاعلية** (لوحات Iron/Rainbow/Gray) بفحص لمسي/مؤشر يعرض حرارة الخلية وفرقها عن الوسيط، مع تحديد البقع الساخنة بإطار أبيض ومقياس ألوان.
- **Histogram** لتوزيع الحرارة ورسوم متوسطات الصفوف والأعمدة.
- **تجميعات بقع ساخنة** (مكونات متصلة 4-connectivity): الحجم، القمة، المتوسط، مركز الثقل.
- **تصحيح انبعاثية فيزيائي حقيقي**: `T_corr = ((T_meas⁴ − (1−ε)·T_refl⁴)/ε)^¼` بالكلفن، مع منزلق ε وحرارة انعكاس.
- عتبة بقعة ساخنة قابلة للضبط (الافتراضي الوسيط +10°)، تبديل °C/°F، تصدير البقع الساخنة CSV وتقرير JSON كامل والخريطة PNG، سجل أحداث، وحفظ آخر بيانات وإعدادات في متصفحك.
- **مساعد صابونة AI** داخل الصفحة يجيب عن أسئلة المشروع وبياناتك الحالية محلياً، والأسئلة العامة عبر خدمة صابونة.
- واجهة ثنائية اللغة عربي RTL / إنجليزي LTR كاملة.

العيّنة المدمجة (مصفوفة ألواح شمسية ببقع ساخنة) **اصطناعية مولّدة رياضياً للتجربة فقط** وموسومة بوضوح داخل الواجهة — ليست قياساً حقيقياً. بياناتك تُعالج على جهازك فقط ولا تُرفع لأي خادم (الأسئلة العامة لصابونة فقط تُرسل لخدمتها، دون بيانات المصفوفة).

## طريقة الاستخدام خطوة بخطوة (عربي)

1. افتح رابط المعاينة أعلاه — سترى لوحة التحكم تعمل على العيّنة الاصطناعية الموسومة.
2. من برنامج كاميرتك الحرارية (FLIR Tools / DJI Thermal Analysis) صدّر مصفوفة الحرارة كـ CSV: كل صف = صف بكسلات، والقيم بدرجات °C مفصولة بفواصل.
3. الصق المصفوفة في قسم «بيانات الحرارة الراديومترية» واضغط «تحليل الملصق»، أو ارفع ملف CSV مباشرة. الحد الأقصى 512×512 وبما لا يتجاوز 262,144 خلية؛ الصفوف غير المتساوية أو الخلايا غير الرقمية تُرفض برسالة واضحة دون تحميل جزئي.
4. راقب لوحة التحكم وحكم الخطورة، ومرّر/المس الخريطة الحرارية لفحص أي خلية.
5. اضبط عتبة البقعة الساخنة فوق الوسيط (الافتراضي +10°) ولوحة الألوان، وفعّل تصحيح الانبعاثية إن لم تكن كاميرتك قد صحّحت عند التصدير (اضبط ε وحرارة الانعكاس حسب السطح).
6. راجع جدول التجميعات: التجميع الأكبر/الأعلى قمة أولوية فحص ميداني.
7. صدّر البقع الساخنة CSV أو التقرير JSON أو الخريطة PNG لتوثيق الفحص.
8. اسأل صابونة AI (الكرة الحمراء) عن بياناتك الحالية أو أي سؤال.

## Description (English)

A real tool for analyzing radiometric temperature matrices from FLIR thermal cameras on drones — like the solar-panel, roof, and power-line inspection platforms common in the US and Europe and rare in the Middle East. Upload or paste a CSV matrix (°C per pixel, as exported by FLIR Tools or DJI Thermal Analysis) and you instantly get:

- **A prominent live dashboard**: max/min temperature, median, mean, ΔT (max − median), hotspot and cold-spot cell counts and share, cluster count, thermal uniformity score, p5/p95, standard deviation, max adjacent-cell gradient — all truly computed from your data.
- **A transparent heuristic severity verdict** on ΔT bands (under 5 normal, 5–10 watch, 10–20 elevated, 20–30 high, 30+ critical) — first-pass triage, not a certified inspection.
- **An interactive heatmap** (Iron/Rainbow/Gray palettes) with hover/touch probe showing cell temperature and Δ vs median, white hotspot outlines, and a color-scale legend.
- **A temperature histogram** plus row-mean and column-mean profile charts.
- **Hotspot clusters** (4-connectivity connected components): size, peak, mean, centroid.
- **Real physics emissivity correction**: `T_corr = ((T_meas⁴ − (1−ε)·T_refl⁴)/ε)^¼` in Kelvin, with ε and reflected-temperature controls.
- Adjustable hotspot threshold (default median +10°), °C/°F toggle, hotspots CSV / full JSON report / heatmap PNG export, event log, and last dataset/settings saved in your browser.
- **Sabouna AI assistant** in the page answering project and current-data questions locally, general questions via the Sabouna service.
- Full bilingual Arabic RTL / English LTR interface.

The built-in sample (solar-panel matrix with hotspots) is **mathematically generated synthetic data for trying the tool only**, clearly labeled in the UI — not a real measurement. Your data is processed only on your device and never uploaded (only general Sabouna questions go to its service, without matrix data).

## How to use, step by step (English)

1. Open the live preview link above — the dashboard runs on the labeled synthetic sample.
2. From your thermal camera software (FLIR Tools / DJI Thermal Analysis), export the temperature matrix as CSV: each row = a pixel row, values in °C separated by commas.
3. Paste the matrix in the "Radiometric temperature data" section and press "Analyze pasted data", or upload the CSV file directly. Maximum 512×512 and at most 262,144 cells; ragged rows or non-numeric cells are rejected with a clear message and no partial load.
4. Watch the dashboard and severity verdict, and hover/touch the heatmap to probe any cell.
5. Tune the hotspot threshold above the median (default +10°) and the palette, and enable emissivity correction if your camera did not already correct on export (set ε and reflected temperature for your surface).
6. Review the clusters table: the largest/highest-peak cluster is your field-inspection priority.
7. Export hotspots CSV, the JSON report, or the heatmap PNG to document the inspection.
8. Ask Sabouna AI (the red ball) about your current data or anything else.

## الاعتماد والتواصل / Credit & Contact

- **المبرمج مرتضى / Programmer Mortada** — مشروع حقيقي من برنامج 10 مشاريع يومياً / a real project from the 10-projects-a-day program.
- Instagram: [@hd34](https://instagram.com/hd34)
- Phone: [+17633422732](tel:+17633422732) · [+447576061496](tel:+447576061496)
