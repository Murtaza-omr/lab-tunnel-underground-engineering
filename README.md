# LAB 65 — Tunnel & Underground Engineering Lab
# مختبر هندسة الأنفاق والمنشآت تحت الأرض

**المطور مرتضى / Developer Mortada · Developer: MURTAZA**
MURTAZA ENGINEERING & TECHNOLOGY LABS

Preview / المعاينة: https://murtaza-omr.github.io/lab-tunnel-underground-engineering/
Repository / المستودع: https://github.com/Murtaza-omr/lab-tunnel-underground-engineering
Unified labs platform / المنصة الموحدة: https://murtaza-omr.github.io/murtaza-engineering-labs/
Mortada Platform / منصة المطور مرتضى: https://murtaza-omr.github.io/

## English

Interactive educational university lab, computed entirely in your browser (single `index.html`, no external libraries):

1. **Cover pressure & in-situ stress** — σv=γH at crown/axis, σh=K0·σv (K0 on total stress in this simplified model), hydrostatic pore pressure, effective stresses, cover ratio C/D. Labelled simplified: no arching, layering or tectonic stress.
2. **Rock-mass classification** — Barton Q=(RQD_nom/Jn)(Jr/Ja)(Jw/SRF) with all six parameters editable in range and Barton's labelled nominal RQD=10 when RQD≤10, plus RMR as the sum of its six editable integer component ratings, each with its class description.
3. **TBM excavation** — thrust F=p·A, torque T=k·D³ (k is a labelled empirical input), shaft power P=2πNT/60, advance_day=pen·N·60/1000×(util/100)×hoursDay, muck volume with bulking, specific energy while cutting.
4. **Segmental lining (simplified, labelled)** — Terzaghi loosening (α·D, α empirical input) or full overburden pressure, thin-ring hoop stress σ=pR/t, labelled ovalisation bending check M=βpR², educational factor fck/σmax.
5. **Peck surface settlement** — Gaussian trough Smax=(VL/100)·A/(√(2π)·i) with A=πD²/4 from D and VL a percentage of A, i=K·z0 (K empirical input), settlement at an offset, maximum slope, trough volume, plausibility warnings.
6. **Goodman groundwater inflow** — Q=2πkH/ln(2H/r) per metre and total (H>r required, away from the ln singularity), with explicit limit warnings (homogeneous isotropic steady flow; extremely k-sensitive).
7. **Tunnel ventilation (simplified, labelled)** — fresh air from labelled per-worker and diesel-dilution input rates, air velocity, Atkinson loss p=R·Q², fan power.
8. **Strict convergence CSV** — exact header `time_days,convergence_mm` (BOM stripped), strictly increasing time with a minimum 0.001-day span, size/row caps enforced before processing, editing re-analyses at once, malformed rows rejected with line numbers, normalised OLS regression with R² (— for constant data) and recent convergence rate. The built-in sample is synthetic and labelled in the UI and in exports.

Live dashboard with 14 KPIs, real computed canvas charts in every section, event log, CSV/JSON export (formula-injection guarded, data origin labelled), full Arabic RTL / English LTR toggle, and the Sabouna AI assistant (red ball, eyes follow your pointer, local answers from live data; general questions go to the Sabouna service — no API key ever, no local chat history kept or sent).

**Educational only:** not tunnel design, not a safety assessment, not code compliance, not a substitute for a licensed engineer. Simplified models are labelled in-page and in `docs/MODEL_NOTES.md`.

### How to use
1. Open the preview link; start at the live dashboard (14 KPIs).
2. Change cover, diameter and K0 in section 1, then Q/RMR parameters in section 2.
3. Try face pressure and penetration in section 3; compare both lining pressure models in section 4.
4. Work through Peck settlement, Goodman inflow and ventilation — each empirical coefficient is a visible labelled input.
5. Paste your convergence readings in section 8 and press Analyse CSV, or keep the labelled synthetic sample; export CSV/JSON from the dashboard.
6. Ask Sabouna AI (red ball) about any KPI or section.

### Contact
Instagram [@hd34](https://instagram.com/hd34) · [+17633422732](tel:+17633422732) · [+447576061496](tel:+447576061496)

## العربية

مختبر جامعي تعليمي تفاعلي يُحسب بالكامل في متصفحك (ملف `index.html` واحد، بلا مكتبات خارجية):

١. **ضغط الغطاء والإجهاد الموقعي** — ‏σv=γH عند التاج والمحور، σh=K0·σv (K0 على الإجهاد الكلي في هذا النموذج المبسّط)، ضغط ماء مسامي هيدروستاتيكي، إجهادات فعالة، نسبة غطاء C/D. مبسّط موسوم: بلا تقوّس ولا طبقات ولا إجهاد تكتوني.
٢. **تصنيف الكتلة الصخرية** — ‏Q لبارتون بمعاملاته الستة قابلة للتحرير ضمن نطاقاتها مع RQD الاسمي الموسوم 10 عند RQD≤10، وRMR بجمع تقييمات مكوّناته الستة الصحيحة القابلة للتحرير، مع وصف فئة كل منهما.
٣. **حفر TBM** — دفع F=p·A، عزم T=k·D³ ‏(k مدخل تجريبي موسوم)، قدرة P=2πNT/60، تقدّم يومي pen·N·60/1000×(util/100)×hoursDay، حجم مخلفات بالانتفاخ، طاقة نوعية أثناء القطع.
٤. **البطانة القطاعية (مبسّط موسوم)** — ارتخاء Terzaghi ‏(α·D، ‏α مدخل تجريبي) أو حمل غطاء كامل، إجهاد طوقي σ=pR/t، فحص انحناء بيضوية موسوم M=βpR²، عامل تعليمي fck/σmax.
٥. **هبوط Peck السطحي** — حوض غاوسي Smax=(VL/100)·A/(√(2π)·i) مع A=πD²/4 من D وVL نسبة مئوية منها، ‏i=K·z0 ‏(K مدخل تجريبي)، هبوط عند إزاحة، أقصى ميل، حجم الحوض، تحذيرات معقولية.
٦. **تدفق Goodman للمياه الجوفية** — ‏Q=2πkH/ln(2H/r) لكل متر وإجمالياً (يُشترط H>r بعيداً عن تفرد اللوغاريتم)، مع تحذيرات حدود صريحة (تدفق ثابت متجانس متساوي النفاذية؛ حساسية شديدة لـk).
٧. **تهوية النفق (مبسّط موسوم)** — هواء نقي من معدلات مدخلة موسومة للعمال وتخفيف الديزل، سرعة هواء، فقد Atkinson ‏p=R·Q²، قدرة مروحة.
٨. **CSV تقارب صارم** — رأس دقيق `time_days,convergence_mm` (تجريد BOM)، زمن متزايد صارماً بمدى لا يقل عن ٠٫٠٠١ يوم، حدود حجم/صفوف قبل المعالجة، تحرير يعيد التحليل فوراً، رفض الصفوف المشوّهة بأرقام أسطرها، انحدار مربعات صغرى مُطبّع مع R² (— للبيانات الثابتة) ومعدل تقارب أخير. العيّنة المدمجة اصطناعية وموسومة في الواجهة والتصدير.

لوحة تحكم حية بـ١٤ مؤشراً، رسوم canvas محسوبة حقيقية في كل قسم، سجل أحداث، تصدير CSV/JSON (محروس من حقن الصيغ، ومصدر البيانات موسوم)، مبدّل عربي RTL / إنجليزي LTR كامل، ومساعدة صابونة AI (كرة حمراء، عيون تتبع مؤشرك، إجابات محلية من البيانات الحية؛ الأسئلة العامة عبر خدمة صابونة — بلا مفتاح API أبداً، ولا يُحتفظ بتاريخ محادثة محلي ولا يُرسل).

**تعليمي فقط:** ليس تصميم نفق، ولا تقييم سلامة، ولا مطابقة كود، ولا بديل مهندس مرخّص. النماذج المبسّطة موسومة داخل الصفحة وفي `docs/MODEL_NOTES.md`.

### طريقة الاستخدام
١. افتح رابط المعاينة وابدأ بلوحة التحكم الحية (١٤ مؤشراً).
٢. عدّل الغطاء والقطر وK0 في القسم ١، ثم معاملات Q/RMR في القسم ٢.
٣. جرّب ضغط الوجه والاختراق في القسم ٣؛ وقارن نموذجَي ضغط البطانة في القسم ٤.
٤. مرّ على هبوط Peck وتدفق Goodman والتهوية — كل معامل تجريبي مدخل ظاهر موسوم.
٥. الصق قياسات تقاربك في القسم ٨ واضغط «حلّل CSV»، أو أبقِ العيّنة الاصطناعية الموسومة؛ وصدّر CSV/JSON من اللوحة.
٦. اسأل صابونة AI (الكرة الحمراء) عن أي مؤشر أو قسم.

### التواصل
إنستغرام [@hd34](https://instagram.com/hd34) · [+17633422732](tel:+17633422732) · [+447576061496](tel:+447576061496)

## Licence / الترخيص
MIT — see `LICENSE`. Citation: `CITATION.cff`.
