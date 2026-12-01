<div align="center">

<a href="https://github.com/Sectionpliroller90/valorant-fps-booster/releases/latest">
  <img src="assets/banner.svg" width="100%" alt="أداة رفع FPS في Valorant — يرفع FPS Booster for Valorant متوسط FPS من 312 إلى 388 بالإعدادات المحسّنة">
</a>

<h1 dir="rtl">Valorant FPS Booster — أداة مجانية لرفع FPS وتحسين إعدادات Valorant</h1>

<p dir="rtl">
<b>FPS Booster for Valorant</b> أداة مجانية ومفتوحة المصدر لرفع FPS في Valorant على Windows 10 و11، تطبّق <b>أفضل إعدادات Valorant لرفع FPS</b>، وتضبط بعض خيارات Windows، وتساعدك على <b>حل مشكلة نزول الفريمات والتقطيع (stuttering) وتأخير الاستجابة (input lag)</b>.<br>
كل تغيير يظهر في قائمة، ويُقاس بأداة قياس أداء (benchmark) مدمجة، ويمكن التراجع عنه بنقرة واحدة. ولا تلمس عملية اللعبة أبدًا.
</p>

<p>
<a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-2c2c31?style=flat-square&labelColor=141417" alt="رخصة MIT"></a>
<img src="https://img.shields.io/badge/platform-Windows%2010%20%7C%2011-2c2c31?style=flat-square&labelColor=141417" alt="Windows 10 وWindows 11">
</p>

<p>
</p>

<p>
<a href="README.md">English</a> · <a href="README.es.md">Español</a> · <b>العربية</b> · <a href="README.hi.md">हिन्दी</a> · <a href="README.zh-CN.md">简体中文</a> · <a href="README.th.md">ไทย</a> &nbsp;|&nbsp;
<a href="https://github.com/Sectionpliroller90/valorant-fps-booster/releases/latest">الإصدارات</a> ·
<a href="#features">الميزات</a> ·
<a href="#download-and-install">التثبيت</a> ·
<a href="#comparison">المقارنة</a> ·
<a href="#anti-cheat-and-vanguard">مكافحة الغش</a> ·
<a href="#faq">الأسئلة الشائعة</a>
</p>

<img src="assets/gifs/valorant-fps-boost-demo.gif" width="92%" alt="عرض توضيحي لرفع FPS في Valorant: النقر على Optimize يطبّق 14 إعدادًا ويرتفع متوسط FPS من 312 إلى 388">

</div>

<div dir="rtl">

---

<a id="at-a-glance"></a>
## نظرة سريعة

| **ما هو** | تطبيق لـ Windows يكتب أفضل إعدادات Valorant لرفع FPS، ويضبط بعض خيارات Windows، ويقيس النتيجة بأداة benchmark مدمجة |
|---|---|
| **السعر** | مجاني. بلا إعلانات، وبلا حساب، وبلا نسخة مدفوعة، وبلا أي قياس عن بُعد (telemetry) |
| **الرخصة** | MIT (مفتوح المصدر) |
| **المنصات** | Windows 10 (22H2) وWindows 11، نظام 64 بت · Valorant مثبّت عبر Riot Client · بطاقات رسومات NVIDIA وAMD وIntel |
| **الميزات الرئيسية** | تحسين بنقرة واحدة مع ملفات التعريف Competitive وBalanced وCustom · 14 تعديلًا، لكل منها قيمته القديمة والجديدة · benchmark مدته 60 ثانية (متوسط FPS، و1% low، وزمن استجابة الجهاز، وعدد التقطيعات) · نقاط استعادة |
| **ما يغيّره / ما لا يلمسه أبدًا** | يغيّر فقط `GameUserSettings.ini` وخيارات تشغيل اللعبة (launch options) وإعدادات Windows. لا يحقن أي شيفرة أبدًا، ولا يقرأ ذاكرة اللعبة ولا يكتب فيها، ولا يعترض واجهات برمجة الرسومات (graphics APIs)، ولا يعرض أي طبقة متراكبة (overlay) داخل اللعبة، ولا يعدّل ملفات اللعبة ولا Vanguard |
| **مكافحة الغش** | كل ما يفعله يمكنك فعله بنفسك يدويًا من قائمة اللعبة ومن إعدادات Windows، ولا يفعل شيئًا أثناء اللعب. لا تستطيع أي أداة من طرف ثالث أن تَعِد بأي شيء نيابةً عن Riot Games، وهذه الأداة لا تَعِد بذلك |
| **بديل عن** | أدلة الإعدادات اليدوية على YouTube / Reddit، وRazer Cortex، وHone، و«معززات FPS» المدفوعة |
| **الإصدار** | 1.0.0 |

<a id="table-of-contents"></a>
## المحتويات

- [ماذا يفعل](#what-it-does)
- [الميزات](#features)
- [لقطات الشاشة](#screenshots)
- [التنزيل والتثبيت](#download-and-install)
- [البدء السريع](#quick-start)
- [المقارنة](#comparison)
- [حالات الاستخدام](#use-cases)
- [مكافحة الغش وVanguard](#anti-cheat-and-vanguard)
- [الاستعادة والنسخ الاحتياطي](#restore-and-backup)
- [الأسئلة الشائعة](#faq)
- [خارطة الطريق](#roadmap)
- [التقنيات المستخدمة](#built-with)
- [المساهمة](#contributing)
- [الرخصة وإخلاء المسؤولية](#license-and-disclaimer)

<a id="what-it-does"></a>
## ماذا يفعل

يقوم FPS Booster for Valorant بالأشياء نفسها التي ينصحك بها أي دليل إعدادات جيد، لكن في مكان واحد ومع إمكانية الرجوع:

- **يكتب أفضل إعدادات Valorant لرفع FPS** في ملف `GameUserSettings.ini` الخاص باللعبة نفسها: جودة منخفضة للخامات والتفاصيل، وإيقاف المؤثرات، وNVIDIA Reflex على وضع On + Boost، وحدّ أقصى للفريمات، ووضع ملء الشاشة، وraw input buffer.
- **يضبط بعض خيارات Windows** المهمة للألعاب: خطة الطاقة، وجدولة GPU المسرّعة بالأجهزة، ووضع اللعب (Game Mode)، وتفضيل GPU لكل تطبيق، والتسجيل في الخلفية. وتعود هذه الخيارات إلى حالتها السابقة عند إغلاق اللعبة.
- **يقيس النتيجة** باختبار benchmark مدته 60 ثانية: متوسط FPS، و1% low، وزمن استجابة الجهاز، والتقطيعات، قبل التحسين وبعده.
- **يحتفظ بنقطة استعادة** قبل كل تغيير، لتتمكن من العودة إلى إعداداتك الأصلية في أي وقت.

على جهاز الاختبار (RTX 4060 · Ryzen 5 7600 · شاشة 240 Hz، ملف التعريف Competitive):

| | الإعدادات الافتراضية | بعد التحسين |
|---|---:|---:|
| متوسط FPS | 312 | **388** |
| FPS عند 1% low | 171 | **236** |
| زمن استجابة الجهاز | 9.8 ms | **6.3 ms** |
| التقطيعات خلال 60 ثانية | 14 | **0** |

ستختلف أرقامك. شغّل الـ benchmark قبل التحسين وبعده لترى تأثيره على جهازك.

الأداة مجانية، وبلا إعلانات، ولا تحتاج إلى حساب، ولا ترسل أي شيء إلى أي مكان.

<a id="features"></a>
## الميزات

<table>
<tr>
<td width="50%"><img src="assets/screenshots/optimize-valorant-fps-boost.png" width="100%" alt="الشاشة الرئيسية لأداة رفع FPS في Valorant مع متوسط FPS و1% low وزمن استجابة الجهاز وقائمة التحسينات"></td>
<td width="50%">

### تحسين بنقرة واحدة

اختر ملف تعريف واضغط **Optimize**. يعرض التطبيق كل خيار سيغيّره، ثم يطبّق التغييرات ويضع أرقام ما قبل التحسين وما بعده جنبًا إلى جنب: متوسط FPS، و1% low، وزمن استجابة الجهاز، والتقطيعات. يعرض الرسم البياني اختبار الإعدادات الافتراضية باللون الرمادي والاختبار بعد التحسين بالألوان.

</td>
</tr>
<tr>
<td width="50%">

### Benchmark مع 1% low وزمن استجابة الجهاز

متوسط FPS يُخفي الهبوط الذي تشعر به فعلًا. يسجّل الـ benchmark ستين ثانية من جولة في ميدان التدريب (Range) أو في Deathmatch باستخدام PresentMon، ويعرض **FPS عند 1% low وزمن استجابة الجهاز والتقطيعات** بجانب المتوسط. يُحفظ كل اختبار في سجلّ، لتقارن بين الإعدادات الافتراضية وBalanced وCompetitive على جهازك أنت.

</td>
<td width="50%"><img src="assets/gifs/valorant-benchmark.gif" width="100%" alt="اختبار benchmark لـ FPS في Valorant يسجّل جولة مدتها 60 ثانية، يُرسم فيها مخطط FPS ثم يُضاف الاختبار إلى السجل"></td>
</tr>
<tr>
<td width="50%"><img src="assets/screenshots/tweaks-valorant-best-settings.png" width="100%" alt="القائمة الكاملة لأفضل إعدادات Valorant وخيارات Windows مع مفاتيح تشغيل وإيقاف، وتظهر القيمة القديمة والجديدة لكل منها"></td>
<td width="50%">

### كل تعديل مشروح

يعرض تبويب Tweaks الخيارات الأربعة عشر كلها في ثلاث مجموعات: داخل اللعبة، وWindows، والشبكة. يشرح كل خيار ما يفعله ويعرض قيمته القديمة والجديدة، مثل *Medium, MSAA 4x → Low, MSAA 2x*. أوقف أي خيار لا تريده، وسيُطبَّق الباقي كالمعتاد.

</td>
</tr>
<tr>
<td width="50%">

### ملفات التعريف: Competitive وBalanced وCustom

يستهدف **Competitive** أعلى معدل فريمات وأقل تأخير في الاستجابة. ويُبقي **Balanced** الخامات ومانع التعرّج (anti-aliasing) أعلى بدرجة واحدة، ولا يغيّر في Windows إلا القليل. أما **Custom** فهو مزيجك الخاص. ويعرض كل ملف تعريف الأرقام التي حققها على جهازك.

</td>
<td width="50%"><img src="assets/screenshots/profiles-competitive-balanced.png" width="100%" alt="ملفات تعريف إعدادات Valorant: Competitive وBalanced وCustom مع مقارنة FPS و1% low وزمن الاستجابة"></td>
</tr>
<tr>
<td width="50%"><img src="assets/gifs/restore-valorant-settings.gif" width="100%" alt="استعادة إعدادات Valorant من نقطة استعادة، وكل قيمة تعود إلى أصلها"></td>
<td width="50%">

### نقاط الاستعادة

تُنشأ نقطة استعادة قبل كل تغيير، وهي تحتفظ بنسخة كاملة من `GameUserSettings.ini` وبقيم Windows التي تغيّرت. اختر نقطة، وراجع قائمة ما سيعود إلى حالته السابقة، ثم اضغط **Restore this point**. وتبقى إعداداتك الأصلية محفوظة إلى أن تحذفها بنفسك.

</td>
</tr>
<tr>
<td width="50%">

### آمن بحكم التصميم

لا يغيّر التطبيق إلا ملف إعدادات اللعبة وخيارات تشغيل اللعبة وإعدادات Windows. لا يحقن أي شيء، ولا يقرأ ذاكرة اللعبة ولا يكتب فيها، ولا يعدّل ملفات اللعبة ولا Vanguard. راجع قسم [مكافحة الغش وVanguard](#anti-cheat-and-vanguard).

</td>
<td width="50%"><img src="assets/screenshots/settings-vanguard-safe.png" width="100%" alt="إعدادات FPS Booster تعرض مسار ملف إعدادات Valorant وما لا يفعله التطبيق أبدًا"></td>
</tr>
</table>

<a id="screenshots"></a>
## لقطات الشاشة

<table>
<tr>
<td><img src="assets/screenshots/optimize-valorant-fps-boost.png" width="100%" alt="شاشة Optimize في أداة رفع FPS لـ Valorant"></td>
<td><img src="assets/screenshots/benchmark-valorant-fps.png" width="100%" alt="اختبار benchmark لـ FPS في Valorant مع سجل الاختبارات"></td>
</tr>
<tr>
<td><img src="assets/screenshots/tweaks-valorant-best-settings.png" width="100%" alt="قائمة أفضل إعدادات Valorant مع مفاتيح التشغيل والإيقاف"></td>
<td><img src="assets/screenshots/profiles-competitive-balanced.png" width="100%" alt="ملفات التعريف Competitive وBalanced وCustom"></td>
</tr>
<tr>
<td><img src="assets/screenshots/restore-points-backup.png" width="100%" alt="نقاط استعادة إعدادات Valorant"></td>
<td><img src="assets/screenshots/settings-vanguard-safe.png" width="100%" alt="إعدادات التطبيق وموقع ملف الإعدادات"></td>
</tr>
</table>

<a id="download-and-install"></a>
## التنزيل والتثبيت

| الحزمة | الملف | ملاحظات |
|---|---|---|
| المثبّت | [`FPS-Booster-for-Valorant-Setup-1.0.0-x64.exe`](https://github.com/Sectionpliroller90/valorant-fps-booster/releases/latest/download/FPS-Booster-for-Valorant-Setup-1.0.0-x64.exe) | الخيار الموصى به. موقّع رقميًا، مع تحديث تلقائي. |
| نسخة محمولة | [`FPS-Booster-for-Valorant-1.0.0-portable-x64.zip`](https://github.com/Sectionpliroller90/valorant-fps-booster/releases/latest/download/FPS-Booster-for-Valorant-1.0.0-portable-x64.zip) | فُكّ الضغط وشغّل. تُحفظ الإعدادات بجانب ملف exe. |
| winget | `winget install Sectionpliroller90.FPSBoosterForValorant` | بعد قبول الحزمة. |
| Scoop | `scoop install valorant-fps-booster` | في Extras bucket، بعد قبول الحزمة. |

يتضمن كل إصدار ملف `SHA256SUMS.txt`. نزّل فقط من [GitHub Releases](https://github.com/Sectionpliroller90/valorant-fps-booster/releases).

**متطلبات النظام:** Windows 10 (22H2) أو Windows 11، نظام 64 بت · Valorant مثبّت عبر Riot Client · نحو 60 MB من مساحة القرص. تحتاج خيارات NVIDIA Reflex إلى بطاقة رسومات NVIDIA، وعلى بطاقات AMD وIntel يتم تخطي هذه الخيارات.

<a id="quick-start"></a>
## البدء السريع

1. **أغلق Valorant** وافتح FPS Booster for Valorant. سيعثر على اللعبة وعلى ملف الإعدادات تلقائيًا.
2. اختياري: من تبويب **Benchmark**، سجّل اختبارًا بالإعدادات الافتراضية (60 ثانية في ميدان التدريب Range).
3. اختر **Competitive** أو **Balanced** واضغط **Optimize**. ثم شغّل الـ benchmark مرة أخرى للمقارنة.

غيّرت رأيك؟ يعيد لك زر **Restore** الإعدادات التي كانت لديك من قبل.

<a id="comparison"></a>
## المقارنة

كيف يُقارَن FPS Booster for Valorant بالطرق المعتادة لرفع FPS في Valorant. المعلومات عن المنتجات الأخرى صحيحة حتى الإصدار v1.0.0 وتستند إلى صفحاتها العامة، ونرحّب بالتصحيحات عبر [issue](https://github.com/Sectionpliroller90/valorant-fps-booster/issues).

| | FPS Booster for Valorant | أدلة YouTube / Reddit اليدوية | «معززات FPS» العامة المدفوعة | Razer Cortex | Hone |
|---|---|---|---|---|---|
| السعر | مجاني | مجاني | اشتراك في الغالب | مجاني | نسخة مجانية وخطة مدفوعة |
| مفتوح المصدر | نعم (MIT) | لا ينطبق | لا في الغالب | لا | لا |
| يتطلب حسابًا | لا | لا | في الغالب | Razer ID لبعض الميزات | نعم |
| إعدادات Valorant داخل اللعبة | نعم، تُكتب في ملف إعدادات اللعبة | نعم، يدويًا | نادرًا | لا، معزز عام للألعاب | بعض الخيارات الخاصة بكل لعبة |
| خيارات Windows | 6، مدرجة واحدًا تلو الآخر | حسب الدليل | كثيرة، وغالبًا تعديلات في السجل (registry) | نعم، أثناء تشغيل لعبة | نعم، كثيرة |
| يعرض القيمة القديمة والجديدة | نعم | تدوّن الملاحظات بنفسك | نادرًا | جزئيًا | جزئيًا |
| استعادة الإعدادات الأصلية | نعم، نقاط استعادة | يدويًا | يختلف | يتراجع عند إغلاق اللعبة | يختلف |
| Benchmark مدمج مع 1% low وزمن الاستجابة | نعم | أدوات منفصلة | يختلف | عدّاد FPS | يختلف |
| التعامل مع تحديثات اللعبة | يعيد فحص الإعدادات بعد التحديثات | تصبح الأدلة قديمة | يختلف | لا ينطبق | يختلف |

باختصار: إذا كنت تريد **أداة مجانية لرفع FPS في Valorant** لا تفعل إلا ما يفعله دليل يدوي دقيق، وتعرض كل تغيير وتتيح لك التراجع عنه، فهذا التطبيق مصمَّم لذلك. وإذا كنت تريد معززًا عامًا لألعاب كثيرة، فقد يناسبك Razer Cortex أو Hone أكثر.

<a id="use-cases"></a>
## حالات الاستخدام

### رفع FPS في Valorant على جهاز متوسط المواصفات
ملف التعريف Competitive ثم اختبار benchmark. على جهاز الاختبار ارتفع المتوسط من 312 إلى 388 FPS، وارتفع 1% low من 171 إلى 236.

### حل مشكلة نزول الفريمات في Valorant
الهبوط المفاجئ يأتي عادةً من المؤثرات، أو تطبيقات الخلفية، أو توفير الطاقة في Windows، أو تقطيع الـ shaders بعد تحديث اللعبة. يوقف التطبيق المؤثرات الثقيلة، ويفعّل خطة الطاقة فقط أثناء تشغيل اللعبة، ويمكنه إيقاف تطبيقات الخلفية مؤقتًا. ويعدّ الـ benchmark التقطيعات، لترى هل اختفى الهبوط فعلًا.

### حل مشكلة التقطيع (stuttering) في Valorant
التقطيع مرتبط بأزمنة الإطارات (frame times) وليس بالمتوسط. يساعد تحديد سقف للفريمات أقل قليلًا من متوسطك دون سقف، ووضع ملء الشاشة الحصري، وجدولة GPU المسرّعة بالأجهزة، على جعل تتابع الإطارات أكثر ثباتًا. راقب 1% low وعدد التقطيعات في الـ benchmark، لا المتوسط وحده.

### زيادة FPS في Valorant على جهاز ضعيف
يعتمد Valorant على المعالج (CPU) في المقام الأول. على المعالجات القديمة وأجهزة اللابتوب، يحرّر ملف التعريف Competitive مع خيار *Pause background apps* أكبر قدر من الموارد. وصِل اللابتوب بالشاحن: خطة الطاقة لا تفيد عند العمل على البطارية.

### تأخير الاستجابة (input lag) في Valorant
يخفّض NVIDIA Reflex على وضع On + Boost، وraw input buffer، ووضع ملء الشاشة، وسقف فريمات معقول، زمن استجابة الجهاز. على جهاز الاختبار انخفض زمن الاستجابة من 9.8 ms إلى 6.3 ms.

### أفضل إعدادات Valorant للعب التنافسي
استخدم ملف التعريف Competitive نقطةَ انطلاق، ثم بدّل تعديلات منفردة من تبويب Tweaks إذا كنت تفضّل صورة أوضح. يعرض كل خيار قيمته القديمة والجديدة.

<a id="anti-cheat-and-vanguard"></a>
## مكافحة الغش وVanguard

يستخدم Valorant نظام Riot Vanguard. وقد صُمّم FPS Booster for Valorant بحيث لا يفعل أي شيء يستدعي أن يتفحّصه Vanguard:

- **لا يغيّر إلا** ملف إعدادات اللعبة (`GameUserSettings.ini`) وخيارات تشغيل اللعبة وإعدادات Windows.
- **لا** يحقن أي شيفرة، ولا يقرأ ذاكرة اللعبة ولا يكتب فيها، ولا يعترض واجهات برمجة الرسومات، ولا يعرض طبقة متراكبة (overlay) داخل اللعبة، ولا يعدّل ملفات اللعبة ولا Vanguard.
- يكتب الإعدادات **قبل** بدء اللعبة. وأثناء اللعب لا يفعل باللعبة أي شيء.
- يقرأ الـ benchmark أزمنة الإطارات عبر PresentMon، الذي يعتمد على تتبّع أحداث Windows (event tracing)، بالطريقة نفسها التي تعمل بها كثير من عدّادات FPS الشائعة.

كل ما يفعله يمكنك فعله بنفسك من قائمة اللعبة ومن إعدادات Windows. ومع ذلك، لا تستطيع أي أداة من طرف ثالث أن تَعِد بأي شيء نيابةً عن Riot Games. راجع [الأسئلة الشائعة](#faq) للإجابة الصريحة عن موضوع الحظر.

<a id="restore-and-backup"></a>
## الاستعادة والنسخ الاحتياطي

- **نقطة استعادة قبل كل تغيير.** تحتوي على نسخة كاملة من `GameUserSettings.ini` وعلى القيمة السابقة لكل خيار من خيارات Windows تغيّر.
- **تُحفظ الإعدادات الأصلية** منذ أول تشغيل إلى أن تحذفها بنفسك.
- يعيدك زر **Restore** في تبويب Optimize خطوة واحدة إلى الوراء، ويتيح لك تبويب Restore اختيار أي نقطة ويعرض بالضبط القيم التي ستعود إلى حالتها السابقة.
- **تعود خيارات Windows إلى حالتها السابقة** تلقائيًا عند إغلاق Valorant (يمكن إيقاف ذلك من الإعدادات). أما جدولة GPU المسرّعة بالأجهزة فتحتاج إلى إعادة تشغيل الجهاز لتفعيلها أو إيقافها.
- تُحفظ نقاط الاستعادة في `%LOCALAPPDATA%\FPS Booster for Valorant\restore`، ويمكنك تصدير أي منها كملف.

ملف الإعدادات الخاص باللعبة نفسها موجود في:

```
%LOCALAPPDATA%\VALORANT\Saved\Config\<id>\Windows\GameUserSettings.ini
```

`<id>` مجلد خاص بكل حساب Riot. يعثر عليه التطبيق تلقائيًا، ويسألك إذا وُجد أكثر من مجلد.

<a id="faq"></a>
## الأسئلة الشائعة

<details>
<summary><b>هل أداة رفع FPS هذه لـ Valorant مجانية فعلًا؟</b></summary>

نعم. هي مجانية ومفتوحة المصدر بموجب رخصة MIT. بلا إعلانات، وبلا حساب، وبلا نسخة مدفوعة، وبلا أي قياس عن بُعد (telemetry).
</details>

<details>
<summary><b>هل يمكن أن أتعرض للحظر بسبب استخدام أداة لرفع FPS في Valorant؟</b></summary>

لا نتوقع أن يتسبب استخدامها في حظرك، لكن لا تستطيع أي أداة أن تَعِد بأي شيء نيابةً عن Riot Games أو Vanguard، ونحن أيضًا لا نَعِد بذلك. لا يفعل التطبيق إلا ما يمكنك فعله يدويًا: يغيّر ملف إعدادات اللعبة وخيارات التشغيل وإعدادات Windows. ولا شيء فيه يلمس عملية اللعبة: لا حقن، ولا وصول إلى الذاكرة، ولا تعديل للملفات، ولا طبقة متراكبة (overlay). احذر من أي أداة تدّعي أنها «100% ban-proof».
</details>

<details>
<summary><b>كيف أحل مشكلة نزول الفريمات والتقطيع في Valorant؟</b></summary>

أوقف المؤثرات الثقيلة (bloom وdistortion والظلال)، وحدّد سقفًا للفريمات أقل قليلًا من متوسطك دون سقف، واستخدم وضع ملء الشاشة، وفعّل جدولة GPU المسرّعة بالأجهزة، وامنع تطبيقات الخلفية من التحديث أثناء اللعب. ملف التعريف Competitive يفعل كل ذلك. ثم راجع 1% low وعدد التقطيعات في الـ benchmark.
</details>

<details>
<summary><b>ما هي أفضل إعدادات Valorant لرفع FPS؟</b></summary>

جودة الخامات (Material) والقوام (Texture) والتفاصيل على Low، وMSAA 2x أو إيقافه، وإيقاف bloom وdistortion والتظليل الطرفي (vignette) والظلال، وNVIDIA Reflex على وضع On + Boost، ووضع ملء الشاشة مع إيقاف V-Sync، وتفعيل raw input buffer، وسقف للفريمات. يعرض تبويب Tweaks كل واحد من هذه الإعدادات مع قيمته القديمة والجديدة.
</details>

<details>
<summary><b>هل يفيد على جهاز ضعيف أو لابتوب؟</b></summary>

نعم في الغالب، لأن Valorant يعتمد على المعالج (CPU)، والتطبيق يخفّف العبء عن اللعبة وعن Windows معًا. يعتمد مقدار التحسن على عتادك، لذا شغّل الـ benchmark قبل التحسين وبعده. ويُفضَّل أن يكون اللابتوب موصولًا بالشاحن.
</details>

<details>
<summary><b>هل يقلل تأخير الاستجابة (input lag) في Valorant؟</b></summary>

نعم، وذلك أساسًا عبر NVIDIA Reflex على وضع On + Boost، وraw input buffer، ووضع ملء الشاشة، وسقف الفريمات. يعرض الـ benchmark زمن استجابة الجهاز لتتحقق بنفسك. على جهاز الاختبار انخفض من 9.8 ms إلى 6.3 ms.
</details>

<details>
<summary><b>كيف أتراجع عن كل شيء؟</b></summary>

اضغط **Restore** في تبويب Optimize، أو افتح تبويب Restore واختر **Original settings**. كما يعرض عليك التطبيق عند إلغاء تثبيته استعادة إعداداتك الأصلية.
</details>

<details>
<summary><b>هل يعمل مع بطاقات رسومات AMD أو Intel؟</b></summary>

نعم. يتم تخطي خيارات NVIDIA Reflex على بطاقات AMD وIntel، وكل ما عدا ذلك يعمل بالطريقة نفسها. ولا يغيّر التطبيق إعدادات تعريف بطاقة الرسومات (driver).
</details>

<details>
<summary><b>هل يُلغي تحديثُ Valorant الإعدادات؟</b></summary>

أحيانًا: قد يعيد أحد التحديثات ضبط بعض الخيارات. عند تفعيل *Re-apply after game updates*، يفحص التطبيق ملف الإعدادات بعد التحديث، ويعيد إعداداتك، ويخبرك بالخيارات التي أُعيد ضبطها.
</details>

<details>
<summary><b>هل يعمل أثناء اللعب؟</b></summary>

لا. تُكتب الإعدادات قبل بدء اللعبة. وأثناء تشغيل Valorant، لا يفعل التطبيق سوى انتظار إغلاقها ليعيد خيارات Windows إلى حالتها السابقة.
</details>

<a id="roadmap"></a>
## خارطة الطريق

- [x] ملفات التعريف Competitive وBalanced وCustom
- [x] Benchmark مع 1% low وزمن استجابة الجهاز والتقطيعات
- [x] نقاط استعادة مع نسخة احتياطية كاملة من الإعدادات
- [ ] ملفات تعريف منفصلة لكل حساب عند استخدام عدة حسابات Riot
- [ ] تصدير ملف تعريف ومشاركته كملف
- [ ] لغات إضافية (نرحّب بالمساعدة، راجع [CONTRIBUTING.md](CONTRIBUTING.md))

<a id="built-with"></a>
## التقنيات المستخدمة

![Tauri](https://img.shields.io/badge/Tauri-2-2c2c31?style=flat-square&labelColor=141417)
![Rust](https://img.shields.io/badge/Rust-stable-2c2c31?style=flat-square&labelColor=141417)
![TypeScript](https://img.shields.io/badge/TypeScript-5-2c2c31?style=flat-square&labelColor=141417)
![PresentMon](https://img.shields.io/badge/PresentMon-frame%20times-2c2c31?style=flat-square&labelColor=141417)

<a id="contributing"></a>
## المساهمة

نرحّب ببلاغات الأخطاء والترجمات وطلبات السحب (pull requests). ابدأ بملف [CONTRIBUTING.md](CONTRIBUTING.md) وبقائمة [good first issues](https://github.com/Sectionpliroller90/valorant-fps-booster/labels/good%20first%20issue). لمشكلات الأمان: راجع [SECURITY.md](SECURITY.md).

[![مخطط تاريخ النجوم](https://api.star-history.com/svg?repos=Sectionpliroller90/valorant-fps-booster&type=Date&theme=dark)](https://star-history.com/#Sectionpliroller90/valorant-fps-booster&Date)

<a href="https://github.com/Sectionpliroller90/valorant-fps-booster/graphs/contributors"><img src="https://contrib.rocks/image?repo=Sectionpliroller90/valorant-fps-booster" alt="المساهمون في FPS Booster for Valorant"></a>

<a id="license-and-disclaimer"></a>
## الرخصة وإخلاء المسؤولية

[MIT](LICENSE). الاستخدام على مسؤوليتك الخاصة، ويمكن التراجع عن كل تغيير عبر نقطة استعادة.

أرقام FPS في هذا الملف قيست على جهاز واحد (RTX 4060 · Ryzen 5 7600 · 240 Hz)، وهي مثال وليست وعدًا.

**Not affiliated with or endorsed by Riot Games. Valorant is a trademark of Riot Games, Inc.**

**هذه الأداة غير تابعة لـ Riot Games وغير معتمدة منها. Valorant علامة تجارية مملوكة لشركة Riot Games, Inc.**

---

<div align="center">

إذا ساعدك FPS Booster for Valorant، فامنح المستودع نجمة ليتمكن لاعبون آخرون من العثور عليه.

<sub>كلمات مفتاحية: رفع الفريمات في فالورانت · زيادة FPS في Valorant · أفضل إعدادات فالورانت · حل مشكلة نزول الفريمات في فالورانت · حل التقطيع في فالورانت · تشغيل فالورانت على جهاز ضعيف · تقليل input lag في فالورانت · valorant fps booster مجاني</sub>

</div>

</div>
