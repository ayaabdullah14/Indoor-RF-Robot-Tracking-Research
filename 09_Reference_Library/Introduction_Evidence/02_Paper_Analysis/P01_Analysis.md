# P01 analysis

**Project** Indoor RF Robot Tracking System  
**Paper** Jiahao Huang, Steffen Junginger, Hui Liu, and Kerstin Thurow. “Indoor Positioning Systems of Mobile Robots: A Review.” *Robotics* 12, article 47, 2023. DOI `10.3390/robotics12020047`.  
**Review status** Pending  
**Source** [P01_Huang_2023.pdf](../01_Research_Papers/P01_Huang_2023.pdf)  
**Evidence file** [P01_Evidence.json](../03_Extracted_Evidence/P01_Evidence.json)

## Objective and scope

Huang et al. review how mobile robots estimate their position indoors. They describe the measurement principles, algorithms, applications, and trade-offs of 12 technologies. They group them into five RF technologies (Wi-Fi, Bluetooth, ZigBee, RFID, and UWB) and seven non-RF technologies (IMU, visible light communication, infrared, ultrasonic, geomagnetic, LiDAR, and computer vision). They also examine the literature for common methods, emerging directions, and evaluation practices. [Abstract and §1](../01_Research_Papers/P01_Huang_2023.pdf#page=1) · [§2 overview](../01_Research_Papers/P01_Huang_2023.pdf#page=3)

Section 1 reports searching titles, abstracts, and keywords, screening 495 records, retaining 258 after removing uncited papers, and narrowing to 147. The listed inclusion criteria focus on mobile robots and indoor positioning, exclude review and survey papers, and restrict the sample to English-language papers. The abstract gives **2019–2021**, while §1 gives **2019–2022**. The exact search period is therefore ambiguous. [Abstract](../01_Research_Papers/P01_Huang_2023.pdf#page=1) · [§1 screening](../01_Research_Papers/P01_Huang_2023.pdf#page=3)

## Structure and reading map

PDF page numbers count from the article’s first page. The first page has no printed page number. Pages 2–28 carry headers of the form “n of 28.” The article number 47 is part of the bibliographic citation.

| Location | Focus for this project |
|---|---|
| [Abstract and §1, PDF pp. 1–3](../01_Research_Papers/P01_Huang_2023.pdf#page=1) | Read the first two paragraphs for application context and indoor GNSS limitations. The RF paragraph on p. 2 describes a robot transmitter and receivers at known locations. The search and screening criteria appear on p. 3. |
| [§2.1, PDF pp. 3–11](../01_Research_Papers/P01_Huang_2023.pdf#page=3) | Non-RF methods and combinations provide comparison context. [Figure 1](../01_Research_Papers/P01_Huang_2023.pdf#page=4) illustrates IMU dead reckoning. [Table 1](../01_Research_Papers/P01_Huang_2023.pdf#page=5) includes the cited UWB–IMU examples. [Figure 2](../01_Research_Papers/P01_Huang_2023.pdf#page=10) maps the visual SLAM workflow. |
| [§§2.2–2.2.1, PDF pp. 11–13](../01_Research_Papers/P01_Huang_2023.pdf#page=11) | Figure 3 illustrates TOA, TDOA, AOA, and RSSI. The following paragraphs discuss RSSI ranging, fingerprinting and its calibration needs, channel state information, timing synchronization, and multipath and NLOS. |
| [§§2.2.2–2.2.6, PDF pp. 13–15](../01_Research_Papers/P01_Huang_2023.pdf#page=13) | The Wi-Fi subsection discusses signal fluctuations and the effort needed to build fingerprints. The later subsections address Bluetooth, ZigBee, RFID, and UWB. The final UWB paragraph discusses anchor arrangement. |
| [§2.3 and Table 2, PDF p. 16](../01_Research_Papers/P01_Huang_2023.pdf#page=16) | Technology comparison across accuracy, hardware and computation costs, advantages, and disadvantages. The note explains how to interpret the reported accuracy and cost entries. |
| [§§3.1–3.3 and Figure 4, PDF pp. 16–19](../01_Research_Papers/P01_Huang_2023.pdf#page=16) | Figure 4 shows title-word frequency on p. 17. The surrounding text covers SLAM, sensor fusion and filters, and emerging methods. The cloud-computing paragraph on p. 18 discusses the network constraint. |
| [§§3.4–3.5, Figure 5, and Table 3, PDF pp. 19–20](../01_Research_Papers/P01_Huang_2023.pdf#page=19) | Figure 5 shows method counts in the selected sample. Table 3 shows citation frequencies. The opening paragraph of §3.5 discusses the specificity of indoor operating environments. |
| [§4 and back matter, PDF pp. 20–28](../01_Research_Papers/P01_Huang_2023.pdf#page=20) | Conclusions cover comparative trade-offs, fusion, and validation through simulation and real-world tests. The bibliography begins on p. 21 and is the lookup point for the studies cited by the review. |

## Main findings

- **Vision, LiDAR, and SLAM were prominent in the selected literature.** The authors report 55 papers using computer vision, 44 using LiDAR, and 68 using SLAM-based positioning. Among the named RF technologies, UWB appeared most often, with 13 papers, followed by Wi-Fi with 8 and RFID with 6. Figure 4 is a word-frequency visualization and Figure 5 counts papers by method. [§3.1](../01_Research_Papers/P01_Huang_2023.pdf#page=16) · [Figure 4](../01_Research_Papers/P01_Huang_2023.pdf#page=17) · [§3.4 and Figure 5](../01_Research_Papers/P01_Huang_2023.pdf#page=19)
- **Accuracy comes with deployment and processing trade-offs.** The authors describe UWB as promising for fine positioning, with hardware cost as a constraint, and describe Wi-Fi as relatively easy to deploy where infrastructure exists. Table 2 draws its accuracy figures from individual references and explicitly treats its cost ratings as approximate. The studies use different setups, so the table is unsuitable for a numerical ranking or as a source of prototype acceptance thresholds. [§2.3 and Table 2](../01_Research_Papers/P01_Huang_2023.pdf#page=16) · [§3.4](../01_Research_Papers/P01_Huang_2023.pdf#page=19)
- **Sensor fusion is a recurring approach.** The review describes combining sensors to compensate for limitations such as error accumulation in inertial positioning and identifies EKF and related Kalman variants as common methods. Section 3.2 mentions 29 fusion papers in one count and 31 papers using multiple sensors in another. It does not reconcile the denominators. [§3.2](../01_Research_Papers/P01_Huang_2023.pdf#page=17) · [§4](../01_Research_Papers/P01_Huang_2023.pdf#page=21)
- **Evaluation is specific to the intended environment.** The authors discuss simulation, real-environment testing, and public datasets, and favor combining simulation with tests under real conditions. This is advice from the review. Its performance examples are drawn from cited studies. [§3.3](../01_Research_Papers/P01_Huang_2023.pdf#page=18) · [§§3.5 and 4](../01_Research_Papers/P01_Huang_2023.pdf#page=20)

## Evidence boundaries for this project

P01 supports the case for indoor alternatives to GNSS, the role of RF signal measurements, expected indoor channel impairments, and the need to evaluate localization in the intended environment. The review’s server-side fingerprinting example and its discussion of off-board processing give context for a networked estimator. The accuracy of our trajectory, the freshness of browser updates, and end-to-end display latency remain project measurements to establish. [§2.2.1](../01_Research_Papers/P01_Huang_2023.pdf#page=12) · [§3.3](../01_Research_Papers/P01_Huang_2023.pdf#page=18)

For the timing discussion, use the qualitative clock requirements described across pp. 12–13. The printed TDOA equation (5) divides a time difference by a frequency difference and labels the result after multiplication by signal speed as a distance. With the quantities defined there, the dimensions do not reduce to distance. The Bluetooth simulation attributed to Mankotia et al. also needs a primary-source check. Its cited entry [143] is listed under Parhi in P01’s bibliography. [§2.2.1 and equation (5)](../01_Research_Papers/P01_Huang_2023.pdf#page=13) · [§2.2.3](../01_Research_Papers/P01_Huang_2023.pdf#page=14) · [Reference 143](../01_Research_Papers/P01_Huang_2023.pdf#page=27)

## Evidence for review

Each excerpt is a short transcription from the cited page. PDF line wrapping and typographic ligatures are normalized. References in square brackets use the paper’s own bibliography numbering.

### Background and Importance

#### P01-E001 — Indoor robot tasks and the need for positioning

**Location** §1 Introduction. Opening paragraph, beginning “With the continuous innovation of sensor technology” [PDF p. 1, printed page unnumbered](../01_Research_Papers/P01_Huang_2023.pdf#page=1)

> They can replace manual tasks such as the transportation of goods, monitoring patrols, dangerous operations, and repetitive labor.

**Arabic explanation**

توضح المراجعة أن الروبوتات المتنقلة تُستخدم داخل المباني لتنفيذ مهام مثل نقل البضائع والدوريات والأعمال الخطرة أو المتكررة. وفي الفقرة نفسها يربط المؤلفون تقدير موقع الروبوت وقدرته على التنقل بإنجاز هذه المهام.

**Academic paraphrase** Huang et al. describe material transport, patrols, and hazardous or repetitive work as applications of indoor mobile robots and identify position estimation as a prerequisite for navigation.

**Project relevance** Establishes the application context for observing robot movement and tracking progress during indoor tasks.

**Suggested section** Introduction ¶1, indoor robot applications and why location information matters

**Limitations and assumptions** The review gives examples of use. This passage provides no usage statistics, required accuracy, or measured benefit from remote monitoring.

**Evidence type** Review background  
**Review status** Pending

### Indoor Localization Challenges

#### P01-E002 — Why indoor positioning needs alternatives to GNSS

**Location** §1 Introduction. Second paragraph, beginning “The positioning problem in the outdoor environment” [PDF p. 1, printed page unnumbered](../01_Research_Papers/P01_Huang_2023.pdf#page=1)

> signal attenuation, multipath, and non-visual distance problems

**Arabic explanation**

تربط المراجعة صعوبة الاعتماد على أنظمة الملاحة العالمية بالأقمار الصناعية داخل المباني بضعف الإشارة وتعدد مساراتها ومشكلات حجب مسار الرؤية المباشر. وهذا يفسّر الحاجة إلى وسائل تموضع مناسبة للداخل.

**Academic paraphrase** Huang et al. identify attenuation, multipath, and obstructed signal paths as reasons satellite-based positioning can be unreliable inside buildings.

**Project relevance** Motivates positioning with local infrastructure in buildings where satellite reception is inadequate for the robot’s tasks.

**Suggested section** Introduction ¶2, indoor GNSS limitations and the need for alternatives

**Limitations and assumptions** This is a qualitative account of typical indoor conditions. The paper gives no measurements of GNSS availability in the proposed site. The original wording “non-visual distance” is interpreted here as obstruction of a direct path.

**Evidence type** Review background  
**Review status** Pending

### RF-Based Localization

#### P01-E003 — RF positioning measurements

**Location** §2.2.1 Radio Frequency Technology Positioning Algorithms. Opening paragraph and Figure 3, panels (a) through (d) [PDF p. 11, printed 11 of 28](../01_Research_Papers/P01_Huang_2023.pdf#page=11)

> RSSI, TOA, TDOA, and AOA

**Arabic explanation**

يعرض الشكل 3 أربع طرق تعتمد على خصائص مختلفة للإشارة: وقت الوصول، وفرق أوقات الوصول، وزاوية الوصول، ومؤشر قوة الإشارة المستقبلة. هذه القياسات تُستخدم لتقدير الموقع، ويمكن ربطها بتقنيات راديوية مختلفة بحسب إمكانات العتاد.

**Academic paraphrase** Huang et al. illustrate four RF localization approaches that use received signal strength, time of arrival, time difference of arrival, or angle of arrival to infer position.

**Project relevance** Separates the choice of measurement from the choice of radio technology and gives the introduction a vocabulary for describing each.

**Suggested section** Introduction ¶2–3, RF alternatives and positioning measurements

**Limitations and assumptions** Figure 3 is schematic. It provides no performance data and does not establish that every radio platform exposes all four measurements.

**Evidence type** Conceptual description and figure  
**Review status** Pending

### Communication Systems Perspective

#### P01-E004 — Position estimation from a robot transmitter and known receiver positions

**Location** §1 Introduction. RF paragraph, beginning “Radio frequency (RF) technology based on indoor positioning systems” [PDF p. 2, printed 2 of 28](../01_Research_Papers/P01_Huang_2023.pdf#page=2)

> convert signal characteristics into distances and angles

**Arabic explanation**

تصف المراجعة ترتيباً يحمل فيه الروبوت المرسل وتكون مواقع المستقبلات معروفة. تستخدم طرق القياس الهندسية خصائص الإشارة لتقدير مسافات أو زوايا، ثم تستنتج موقع الروبوت بالاستناد إلى هندسة توزيع المستقبلات.

**Academic paraphrase** The review describes an RF arrangement in which signal-derived ranges or angles and known receiver locations support estimation of the location of a transmitter carried by the robot.

**Project relevance** Directly supports the project's proposed signal path from robot transmitter through the indoor channel to fixed receivers and a position estimator.

**Suggested section** Introduction ¶3, communications signal path and spatial estimation

**Limitations and assumptions** This is a general architecture. Range and angle are examples of geometric observables, while fingerprinting can match measurements directly. A single tag position or successive displacement estimates do not establish chassis orientation.

**Evidence type** Conceptual description  
**Review status** Pending

#### P01-E005 — Clock synchronization depends on the timing method

**Location** §2.2.1 Radio Frequency Technology Positioning Algorithms. First paragraph continuing the TDOA discussion from PDF page 12 [PDF p. 13, printed 13 of 28](../01_Research_Papers/P01_Huang_2023.pdf#page=13)

> it only requires time synchronization between APs.

**Arabic explanation**

في طريقة فرق أوقات الوصول التي تصفها المراجعة، تُقارن أزمنة وصول الإشارة إلى نقاط وصول مختلفة، ولذلك يلزم تزامن ساعات هذه النقاط. وفي طريقة وقت الوصول أحادية الاتجاه الواردة قبلها، يلزم معرفة وقت الإرسال على أساس زمني متوافق مع وقت الاستقبال.

**Academic paraphrase** For the receiver-based TDOA arrangement described by Huang et al., access points must share a time reference, whereas the one-way TOA formulation described in the same subsection depends on compatible transmitter and receiver timestamps.

**Project relevance** Shows why the selected timing observable affects the clock architecture of the fixed receivers.

**Suggested section** Introduction ¶4, timing measurements and synchronization

**Limitations and assumptions** The comparison applies to the architectures described. It gives no synchronization tolerance, hardware requirement, or delay budget for the project. Two-way ranging and alternative synchronization schemes are outside this comparison.

**Evidence type** Conceptual description  
**Review status** Pending

**Supporting location** §2.2.1 Radio Frequency Technology Positioning Algorithms. TOA paragraph and equation (4). The TDOA paragraph begins near the bottom of the same page. [PDF p. 12, printed 12 of 28](../01_Research_Papers/P01_Huang_2023.pdf#page=12)

### Indoor RF Propagation Challenges

#### P01-E006 — Multipath and obstructed paths affect RF measurements

**Location** §2.2.1 Radio Frequency Technology Positioning Algorithms. Paragraph beginning “The positioning methods not based on RSSI mainly include” [PDF p. 12, printed 12 of 28](../01_Research_Papers/P01_Huang_2023.pdf#page=12)

> multipath and non-line-of-sight (NLOS) problems of the signal.

**Arabic explanation**

قد تصل الإشارة إلى المستقبل عبر مسارات متعددة بسبب الانعكاسات، وقد يُحجب المسار المباشر بين المرسل والمستقبل. توضّح المراجعة أن هذه الظروف تؤثر في طرق التموضع الراديوية المعتمدة على الزمن أو الزاوية، كما تناقش تلاشي الإشارة متعدد المسارات في سياق القياس بقوة الإشارة.

**Academic paraphrase** The review identifies multipath and non-line-of-sight propagation as sources of difficulty for TOA, TDOA, and AOA localization and separately identifies multipath fading as a problem for RSSI-based positioning.

**Project relevance** Connects indoor channel conditions to uncertainty in the measurements used to estimate the robot’s location.

**Suggested section** Introduction ¶5, indoor RF propagation and measurement uncertainty

**Limitations and assumptions** The conclusion is qualitative. The direction and magnitude of error depend on the observable, channel, receiver geometry, and algorithm. The paper provides no measurements for the planned site.

**Evidence type** Review synthesis  
**Review status** Pending

**Supporting location** §2.2.1 Radio Frequency Technology Positioning Algorithms. Preceding paragraph beginning “CSI (Channel State Information) is an upgraded version based on RSSI” [PDF p. 12, printed 12 of 28](../01_Research_Papers/P01_Huang_2023.pdf#page=12)

### Previous Research

#### P01-E007 — UWB in the review’s mobile-robot sample

**Location** §3.4 Types of Papers. First two paragraphs and Figure 5 [PDF p. 19, printed 19 of 28](../01_Research_Papers/P01_Huang_2023.pdf#page=19)

> in the field of radio, the UWB is the most used method

**Arabic explanation**

ضمن عينة الدراسات التي اختارتها المراجعة، ظهر النطاق فائق الاتساع في 13 دراسة، مقابل 8 لشبكات واي فاي و6 لتحديد الهوية بالترددات الراديوية. هذه الأعداد تصف حضور التقنيات في العينة.

**Academic paraphrase** In Huang et al.’s selected corpus, UWB appeared in 13 papers, compared with eight for Wi-Fi and six for RFID, making UWB the most represented named RF method in that sample.

**Project relevance** Places UWB and Wi-Fi in prior mobile-robot research while leaving technology selection to the project's requirements and tests.

**Suggested section** Introduction ¶6, prior RF localization research on mobile robots

**Limitations and assumptions** These are descriptive, potentially overlapping counts from a screened corpus. They provide no head-to-head comparison of accuracy, current adoption, or cost. The paper gives conflicting search dates.

**Evidence type** Descriptive corpus finding  
**Review status** Pending

#### P01-E008 — A reported UWB and inertial-sensor fusion result

**Location** §2.1.1 Inertial Measurement Unit. Table 1, row [31], Error Accuracy column [PDF p. 5, printed 5 of 28](../01_Research_Papers/P01_Huang_2023.pdf#page=5)

> RMSE: UWB = 0.8038 m, UWB + IMU = 0.1440 m

**Arabic explanation**

ينقل الجدول نتيجة عن الدراسة رقم 31 في قائمة مراجع المراجعة. بلغ الجذر التربيعي لمتوسط مربع الخطأ 0.8038 متر عند استخدام النطاق فائق الاتساع وحده، و0.1440 متر عند دمجه مع وحدة القياس بالقصور الذاتي في التهيئة المذكورة.

**Academic paraphrase** Huang et al.’s Table 1 reports an RMSE of 0.8038 m for UWB alone and 0.1440 m for UWB combined with an IMU using a Sage–Husa fuzzy adaptive filter in one cited study.

**Project relevance** Provides a prior example of how the estimator and its sensor inputs can influence reported positioning error. Relevant if sensor fusion enters the project scope.

**Suggested section** Introduction ¶6, prior research on localization and optional sensor fusion

**Limitations and assumptions** This is a secondary report for one configuration. The table does not give enough test detail to transfer the result to our deployment. Verify the primary paper before citing this as a direct experimental result.

**Evidence type** Secondary quantitative result  
**Review status** Pending

**Supporting location** References. Reference [31], Liu et al. (2019), as listed by Huang et al. [PDF p. 22, printed 22 of 28](../01_Research_Papers/P01_Huang_2023.pdf#page=22)

### Real-Time Tracking and Monitoring

#### P01-E009 — Server-side position estimation from online RF measurements

**Location** §2.2.1 Radio Frequency Technology Positioning Algorithms. Fingerprint-positioning paragraph, online localization stage [PDF p. 12, printed 12 of 28](../01_Research_Papers/P01_Huang_2023.pdf#page=12)

> transmits this information to the server to match with the established database

**Arabic explanation**

يصف المؤلفون آلية ترسل فيها وحدة الاستقبال على الروبوت قياسات قوة الإشارة ومعرّفات نقاط الوصول إلى خادم. يطابق الخادم القياسات مع قاعدة بصمات جُمعت مسبقاً لتقدير الموقع.

**Academic paraphrase** In the online stage of the fingerprinting workflow reviewed by Huang et al., received signal strengths and access-point identifiers are sent to a server and compared with a previously constructed database to estimate position.

**Project relevance** Provides an example of separating measurement collection from server-side estimation, a useful distinction for the project’s tracking data flow.

**Suggested section** Introduction ¶7, acquisition and processing for monitoring

**Limitations and assumptions** The example places the receiver on the robot and assumes an offline fingerprint survey. The project proposes fixed receivers. The passage does not report trajectory reconstruction, an operator interface, or display latency.

**Evidence type** Conceptual workflow  
**Review status** Pending

#### P01-E010 — Network transmission can constrain off-board localization

**Location** §3.3 Innovative Methods. Cloud-computing paragraph beginning “Four papers used cloud computing” [PDF p. 18, printed 18 of 28](../01_Research_Papers/P01_Huang_2023.pdf#page=18)

> the effect of cloud computing is limited by the transmission efficiency of the network.

**Arabic explanation**

تشير المراجعة إلى أن نقل الحسابات من الروبوت إلى خادم قد يخفف العبء عن معالج الروبوت، لكن الاستفادة من ذلك تعتمد على كفاءة نقل البيانات عبر الشبكة. ومن منظور المشروع، يمكن أن يؤثر النقل في حداثة الموقع المعروض للمراقب.

**Academic paraphrase** Huang et al. discuss off-board processing for computationally intensive localization and mapping and identify network transmission performance as a constraint on its effectiveness.

**Project relevance** Motivates treating measurement-to-display latency as a project metric distinct from spatial error.

**Suggested section** Introduction ¶7, update timeliness and network delay

**Limitations and assumptions** The review discusses offloaded localization and mapping qualitatively. Its implication for browser display is a project inference. The cited paragraph supplies no measured end-to-end latency, update rate, or interface validation.

**Evidence type** Review observation with a project inference  
**Review status** Pending

### Project Motivation

#### P01-E011 — Trade-offs motivate a deployment-specific design

**Location** §1 Introduction. Final paragraph on the page, beginning “The angles of evaluating an indoor positioning system are” [PDF p. 2, printed 2 of 28](../01_Research_Papers/P01_Huang_2023.pdf#page=2)

> Choosing a suitable indoor positioning system also requires a trade-off between multiple angles.

**Arabic explanation**

ترى المراجعة أن اختيار نظام التموضع يتطلب الموازنة بين الدقة والكلفة والمتانة والحاجة إلى تعديل تجهيزات الموقع. وتعرض المقارنة في الجدول 2 أمثلة على اختلاف هذه المفاضلات بين التقنيات.

**Academic paraphrase** Huang et al. characterize indoor positioning system selection as a trade-off among accuracy, cost, robustness, and the extent of facility modification.

**Project relevance** Motivates evaluating an RF tracking system against the intended building and resources before committing to a technology or claiming a target accuracy.

**Suggested section** Introduction ¶8, project motivation and design constraints

**Limitations and assumptions** Table 2 reports selected high-accuracy results from different implementations, and it labels its cost comparison approximate. Neither establishes the cost or performance of the project.

**Evidence type** Review synthesis  
**Review status** Pending

**Supporting location** §2.3 Comparison of 12 Indoor Positioning Technologies for Mobile Robots. Table 2, Wi-Fi and UWB rows and the note beneath the table [PDF p. 16, printed 16 of 28](../01_Research_Papers/P01_Huang_2023.pdf#page=16)

### Problem Statement

#### P01-E012 — Localization performance depends on the deployment environment

**Location** §3.5 Paper Citations. Opening paragraph, discussion of differing environments and needs following the Table 3 callout [PDF p. 20, printed 20 of 28](../01_Research_Papers/P01_Huang_2023.pdf#page=20)

> the new methods proposed in the researchers’ published papers are suitable for specific environments.

**Arabic explanation**

يخلص المؤلفون إلى أن تنوع البيئات الداخلية واختلاف متطلبات العمل يحدّان من قابلية تعميم الحلول المنشورة. لذلك ينبغي التحقق من أداء نظام التتبع في البيئة التي سيعمل فيها الروبوت وأثناء حركته.

**Academic paraphrase** Huang et al. characterize many of the reviewed localization methods as tailored to particular working environments and application requirements.

**Project relevance** Supports defining the problem around dependable position updates in the target indoor environment. Accuracy and update timeliness should be assessed while the robot moves.

**Suggested section** Problem Statement, deployment conditions and performance to be established

**Limitations and assumptions** This is the reviewers’ interpretation of the selected literature. The use of moving-robot tests and timeliness measures is a project implication. It provides neither a numerical threshold nor a quantified failure rate.

**Evidence type** Review interpretation with a project implication  
**Review status** Pending

**Supporting location** §4 Conclusions. Second paragraph, on testing in simulation and the real environment [PDF p. 21, printed 21 of 28](../01_Research_Papers/P01_Huang_2023.pdf#page=21)
