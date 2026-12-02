# Essential reading plan

Indoor RF Robot Tracking System

اقرأ المقاطع الأساسية بالترتيب. عند تكرار دليل سبق أن قرأته، ارجع إلى الملاحظة الخاصة بالفقرة الجديدة فقط. روابط الصفحات تفتح النسخ المظللة.

## Paragraph 1 · Background and importance

بيّن لماذا يحتاج الروبوت الداخلي إلى معلومات مكانية أثناء تشغيله.

**Read first**

- [P01-E001](02_Highlighted_Papers/P01_Huang_2023_Highlighted.pdf#page=1) • PDF p. 1 • §1 Introduction — أمثلة على استخدام الروبوتات داخل المباني، ولماذا يعد تقدير موقعها أساساً للملاحة.

**Optional context**

[P09-E001](02_Highlighted_Papers/P09_Deshmukh_2025_Highlighted.pdf#page=1) • PDF p. 1 • Abstract

## Paragraph 2 · Indoor localization challenges and GPS limitations

برّر استخدام حل محلي داخل المباني.

**Read first**

- [P01-E002](02_Highlighted_Papers/P01_Huang_2023_Highlighted.pdf#page=1) • PDF p. 1 • §1 Introduction — استخدم وصف ضعف الإشارة وتعدد المسارات لتبرير الحاجة إلى بديل داخل المبنى.

**Optional context**

[P09-E001](02_Highlighted_Papers/P09_Deshmukh_2025_Highlighted.pdf#page=1) • PDF p. 1 • Abstract

## Paragraph 3 · RF based localization

عرّف دور الروبوت المرسل والمستقبلات الثابتة وما يمكن قياسه.

**Read first**

- [P02-E001](02_Highlighted_Papers/P02_Zafari_2019_Highlighted.pdf#page=2) • PDF p. 2 • §I Introduction, monitor-based localization — يوضح لماذا يمكن تقدير الموقع على جانب البنية الثابتة.
- [P01-E003](02_Highlighted_Papers/P01_Huang_2023_Highlighted.pdf#page=11) • PDF p. 11 • §2.2.1 RF technology positioning algorithms • Inspect Fig. 3, panels a–d — اقرأ الشكل لفهم الفرق بين نوع القياس وبين التقنية الراديوية.

**Optional context**

[P01-E004](02_Highlighted_Papers/P01_Huang_2023_Highlighted.pdf#page=2) • PDF p. 2 • §1 Introduction · [P01-E013](02_Highlighted_Papers/P01_Huang_2023_Highlighted.pdf#page=12) • PDF p. 12 • §2.2.1 RF technology positioning algorithms · [P12-E001](02_Highlighted_Papers/P12_Rocamora_2020_Highlighted.pdf#page=2) • PDF p. 2 • §2 IPS based on CSI Fingerprinting · [P12-E004](02_Highlighted_Papers/P12_Rocamora_2020_Highlighted.pdf#page=2) • PDF p. 2 • §2 IPS based on CSI Fingerprinting

## Paragraph 4 · Communication systems perspective

اربط المرسل والقناة والمستقبل بالقياس ثم بتقدير الموضع.

**Read first**

- [P01-E016](02_Highlighted_Papers/P01_Huang_2023_Highlighted.pdf#page=12) • PDF p. 12 • §2.2.1 RF technology positioning algorithms • Inspect Fig. 3b; P01-E005 — ابدأ بمقارنة أزمنة الوصول إلى مستقبلات معلومة، ثم لاحظ كيف يحدّد تقاطع المنحنيات الموقع. أكمل الجملة في الصفحة 13 لمعرفة الساعات التي يجب مزامنتها.
- [P01-E005](02_Highlighted_Papers/P01_Huang_2023_Highlighted.pdf#page=13) • PDF p. 13 • §2.2.1 RF technology positioning algorithms • Inspect Read with P01-E016 — اربط توزيع الساعات في المستقبلات بطريقة فرق أوقات الوصول، واقرأ بداية الجملة في الصفحة السابقة.
- [P02-E003](02_Highlighted_Papers/P02_Zafari_2019_Highlighted.pdf#page=6) • PDF p. 6 • §II-G Return Time of Flight — يفسر كيف تقل الحاجة إلى ساعة مشتركة باستخدام زمن الذهاب والإياب.
- [P03-E005](02_Highlighted_Papers/P03_Gezici_2005_Highlighted.pdf#page=5) • PDF p. 5 • Positioning Techniques for UWB Systems / Time-Based Approaches • Inspect Read with P03-E004 and Eq. (2) — هذه بداية فرضيات الحد النظري في العمود الأيسر؛ اقرأ استمرارها في العمود الأيمن.
- [P03-E004](02_Highlighted_Papers/P03_Gezici_2005_Highlighted.pdf#page=5) • PDF p. 5 • Positioning Techniques for UWB Systems / Time-Based Approaches • Inspect Eq. (2); common-clock and single-path setup begins at the bottom of the left column on the same page — اقرأ هذه الفرضيات بجانب المعادلة والنتيجة، فالحد لا يصف كل قناة داخلية.
- [P03-E001](02_Highlighted_Papers/P03_Gezici_2005_Highlighted.pdf#page=5) • PDF p. 5 • Positioning Techniques for UWB Systems / Time-Based Approaches • Inspect Eqs. (2)–(3) — اقرأ افتراضات القناة والساعة قبل الاستشهاد بالحد النظري؛ زيادة عرض الحزمة أو SNR تخفض الحد في هذا النموذج.

**Optional context**

[P02-E002](02_Highlighted_Papers/P02_Zafari_2019_Highlighted.pdf#page=5) • PDF p. 5 • §II-E Time of Flight · [P01-E015](02_Highlighted_Papers/P01_Huang_2023_Highlighted.pdf#page=12) • PDF p. 12 • §2.2.1 RF technology positioning algorithms · [P01-E017](02_Highlighted_Papers/P01_Huang_2023_Highlighted.pdf#page=13) • PDF p. 13 • §2.2.1 RF technology positioning algorithms · [P04-E002](02_Highlighted_Papers/P04_ITU-R_2025_Highlighted.pdf#page=8) • PDF p. 8 • §3.1 Site-general models · [P08-E001](02_Highlighted_Papers/P08_Sartayeva_2023_Highlighted.pdf#page=7) • PDF p. 7 • §3 A Systematic Survey Framework

## Paragraph 5 · Indoor RF propagation challenges

بيّن كيف تتحول خصائص القناة إلى انحياز أو تذبذب في القياسات.

**Read first**

- [P04-E001](02_Highlighted_Papers/P04_ITU-R_2025_Highlighted.pdf#page=7) • PDF p. 7 • §2 Propagation impairments and measures of quality • Inspect Table 1 — اربط الجدران والأجسام المتحركة وتعدد المسارات بتغير القياسات.
- [P03-E002](02_Highlighted_Papers/P03_Gezici_2005_Highlighted.pdf#page=6) • PDF p. 6 • Time-Based UWB Positioning and Main Sources of Error / NLOS Propagation — يفسر لماذا قد تبدو المسافة أطول من المسافة الهندسية عند حجب المسار المباشر.

**Optional context**

[P04-E003](02_Highlighted_Papers/P04_ITU-R_2025_Highlighted.pdf#page=25) • PDF p. 25 • §9 Effect of movement of objects in the room · [P05-E001](02_Highlighted_Papers/P05_Yu_2009_Highlighted.pdf#page=1) • PDF p. 1 • §I Introduction · [P05-E002](02_Highlighted_Papers/P05_Yu_2009_Highlighted.pdf#page=9) • PDF p. 9 • §V-B Performance of the TOA- and RSS-Based Method · [P05-E003](02_Highlighted_Papers/P05_Yu_2009_Highlighted.pdf#page=10) • PDF p. 10 • §V-B Performance of the TOA- and RSS-Based Method · [P01-E020](02_Highlighted_Papers/P01_Huang_2023_Highlighted.pdf#page=13) • PDF p. 13 • §2.2.2 Wi-Fi · [P09-E003](02_Highlighted_Papers/P09_Deshmukh_2025_Highlighted.pdf#page=27) • PDF p. 27 • §5.1 Signal interference and multipath effects

## Paragraph 6 · Previous research and experimental findings

قارن الأنظمة ضمن شروطها واستخدم الأرقام التي يمكن تفسيرها.

**Read first**

- [P06-E001](02_Highlighted_Papers/P06_Khoshrangbaf_2025_Highlighted.pdf#page=6) • PDF p. 6 • §4 Accuracy Evaluation • Inspect Fig. 1a and Table 1 — اقرأ مخطط الموقع لمعرفة حدود المقارنة التجريبية.
- [P06-E002](02_Highlighted_Papers/P06_Khoshrangbaf_2025_Highlighted.pdf#page=7) • PDF p. 7 • §4.1 Setup for BLE and WiFi Experiments • Inspect Figs. 2a and 3a — اربط عدد المستقبلات بطريقة قياس RSSI في الصفحة التالية.
- [P06-E004](02_Highlighted_Papers/P06_Khoshrangbaf_2025_Highlighted.pdf#page=8) • PDF p. 8 • §4.2 Setup for UWB Experiments • Inspect Fig. 3b; §4, PDF 6 — اقرأ وصف UWB قبل مقارنة المتوسطات بين الأنظمة.
- [P06-E005](02_Highlighted_Papers/P06_Khoshrangbaf_2025_Highlighted.pdf#page=11) • PDF p. 11 • §6 Discussion and Comparison • Inspect Definition above Fig. 9 — المتوسط ليس RMSE ولا أقصى خطأ؛ هذه الفقرة تعرف المقياس قبل مقارنة الأرقام.
- [P06-E006](02_Highlighted_Papers/P06_Khoshrangbaf_2025_Highlighted.pdf#page=11) • PDF p. 11 • §6 Discussion and Comparison • Inspect Fig. 9b and P06-E001–E005 — استخدم المتوسطات بعد قراءة المقياس وتهيئة الأنظمة، مع تحديد أن الروبوت متحرك.
- [P07-E001](02_Highlighted_Papers/P07_Zhou_2024_Highlighted.pdf#page=1) • PDF p. 1 • Abstract • Inspect Fig. 1, PDF 2 — تقليل عدد المراسي هنا يحتاج معلومات حركة وقيوداً إضافية.
- [P06-E007](02_Highlighted_Papers/P06_Khoshrangbaf_2025_Highlighted.pdf#page=9) • PDF p. 9 • §5 Results, mobile robot trajectories • Inspect Fig. 6c; compare P06-E002 and P06-E006 — حدد عدد المراسي عند قراءة مسار الروبوت المتحرك ومقارنته بتهيئة Wi-Fi وBLE.

**Optional context**

[P07-E002](02_Highlighted_Papers/P07_Zhou_2024_Highlighted.pdf#page=6) • PDF p. 6 • §IV-A Devices and Experimental Setup · [P07-E003](02_Highlighted_Papers/P07_Zhou_2024_Highlighted.pdf#page=8) • PDF p. 8 • §IV-B Results and Discussions / Analysis of Positioning Accuracy · [P01-E008](02_Highlighted_Papers/P01_Huang_2023_Highlighted.pdf#page=5) • PDF p. 5 • §2.1.1 IMU · [P01-E019](02_Highlighted_Papers/P01_Huang_2023_Highlighted.pdf#page=16) • PDF p. 16 • §2.3 Comparison of 12 indoor positioning technologies

## Paragraph 7 · Real time tracking and monitoring

افصل تقدير إحداثية عن متابعة المسار وعرضه في الوقت المناسب.

**Read first**

- [P08-E002](02_Highlighted_Papers/P08_Sartayeva_2023_Highlighted.pdf#page=39) • PDF p. 39 • §9.2 Tracking — فرّق بين إحداثية واحدة وسلسلة إحداثيات متتابعة وحديثة.
- [P06-E003](02_Highlighted_Papers/P06_Khoshrangbaf_2025_Highlighted.pdf#page=8) • PDF p. 8 • §4.1 Setup for BLE and WiFi Experiments • Inspect Fig. 3a; web application introduced on PDF 7 — هذا مثال قريب من بنية مشروعنا: مستقبلات ثابتة ثم خادم وتقدير للموقع.
- [P09-E002](02_Highlighted_Papers/P09_Deshmukh_2025_Highlighted.pdf#page=4) • PDF p. 4 • §2 Performance metrics and benchmarking in IPS • Inspect Table I, PDF 5 — استخدم التعريف لتمييز زمن التقدير عن الزمن حتى إظهار الموقع على الخريطة.

**Optional context**

[P02-E004](02_Highlighted_Papers/P02_Zafari_2019_Highlighted.pdf#page=15) • PDF p. 15 • §V-F Latency · [P01-E009](02_Highlighted_Papers/P01_Huang_2023_Highlighted.pdf#page=12) • PDF p. 12 • §2.2.1 RF technology positioning algorithms · [P01-E010](02_Highlighted_Papers/P01_Huang_2023_Highlighted.pdf#page=18) • PDF p. 18 • §3.3 Innovative Methods

## Paragraph 8 · Project motivation and overview

اربط المفاضلات البحثية بنطاق مشروعنا المقترح.

**Read first**

- [P01-E019](02_Highlighted_Papers/P01_Huang_2023_Highlighted.pdf#page=16) • PDF p. 16 • §2.3 Comparison of 12 indoor positioning technologies • Inspect Table 2 and its note — اقرأ صفوف Wi-Fi وBLE وUWB مع الحاشية قبل تفسير القيم أو مقارنة الكلفة.
- [P06-E003](02_Highlighted_Papers/P06_Khoshrangbaf_2025_Highlighted.pdf#page=8) • PDF p. 8 • §4.1 Setup for BLE and WiFi Experiments — سبق في الخطة، أعد استخدامه.

**Optional context**

[P01-E011](02_Highlighted_Papers/P01_Huang_2023_Highlighted.pdf#page=2) • PDF p. 2 • §1 Introduction · [P08-E001](02_Highlighted_Papers/P08_Sartayeva_2023_Highlighted.pdf#page=7) • PDF p. 7 • §3 A Systematic Survey Framework · [P01-E004](02_Highlighted_Papers/P01_Huang_2023_Highlighted.pdf#page=2) • PDF p. 2 • §1 Introduction

## Problem statement

عرّف المشكلة كتقدير ومراقبة متسلسلين تحت ظروف داخلية متغيرة.

**Read first**

- [P10-E002](02_Highlighted_Papers/P10_VanHaute_2015_Highlighted.pdf#page=7) • PDF p. 7 • Experimental Validation / Comparison Between Multiple Solutions • Inspect Table 2, TWIST testbed — اشرح لماذا تحتاج مقارنة الأنظمة إلى نقاط اختبار مشتركة وأكثر من مقياس.
- [P04-E001](02_Highlighted_Papers/P04_ITU-R_2025_Highlighted.pdf#page=7) • PDF p. 7 • §2 Propagation impairments and measures of quality — سبق في الخطة، أعد استخدامه.
- [P08-E002](02_Highlighted_Papers/P08_Sartayeva_2023_Highlighted.pdf#page=39) • PDF p. 39 • §9.2 Tracking — سبق في الخطة، أعد استخدامه.

**Optional context**

[P10-E001](02_Highlighted_Papers/P10_VanHaute_2015_Highlighted.pdf#page=5) • PDF p. 5 • Integration of EBP in Wireless Experimentation Facilities · [P04-E004](02_Highlighted_Papers/P04_ITU-R_2025_Highlighted.pdf#page=25) • PDF p. 25 • §7 Effect of transmitter and receiver siting · [P01-E012](02_Highlighted_Papers/P01_Huang_2023_Highlighted.pdf#page=20) • PDF p. 20 • §3.5 Paper Citations
