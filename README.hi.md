<div align="center">

<a href="https://github.com/Sectionpliroller90/valorant-fps-booster/releases/latest">
  <img src="assets/banner.svg" width="100%" alt="Valorant FPS booster — FPS Booster for Valorant ऑप्टिमाइज़्ड settings के साथ average FPS को 312 से 388 तक बढ़ाता है">
</a>

<h1>Valorant FPS Booster — Valorant के लिए फ्री FPS boost और settings optimizer</h1>

<p>
<b>FPS Booster for Valorant</b> Windows 10 और 11 के लिए एक फ्री, ओपन-सोर्स Valorant FPS booster है, जो <b>FPS के लिए Valorant की best settings</b> लगाता है, Windows के कुछ ऑप्शन ट्यून करता है और <b>FPS drops, stuttering और input lag ठीक करने</b> में मदद करता है।<br>
हर बदलाव की लिस्ट दिखती है, उसे बिल्ट-इन benchmark से मापा जाता है और एक क्लिक में वापस किया जा सकता है। यह गेम के process को कभी नहीं छूता।
</p>

<p>
<a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-2c2c31?style=flat-square&labelColor=141417" alt="MIT लाइसेंस"></a>
<img src="https://img.shields.io/badge/platform-Windows%2010%20%7C%2011-2c2c31?style=flat-square&labelColor=141417" alt="Windows 10 और Windows 11">
</p>

<p>
</p>

<p>
<a href="README.md">English</a> · <a href="README.es.md">Español</a> · <a href="README.ar.md">العربية</a> · <b>हिन्दी</b> · <a href="README.zh-CN.md">简体中文</a> · <a href="README.th.md">ไทย</a> &nbsp;|&nbsp;
<a href="https://github.com/Sectionpliroller90/valorant-fps-booster/releases/latest">Releases</a> ·
<a href="#features">फ़ीचर्स</a> ·
<a href="#download-and-install">इंस्टॉल</a> ·
<a href="#comparison">तुलना</a> ·
<a href="#anti-cheat-and-vanguard">एंटी-चीट</a> ·
<a href="#faq">सवाल-जवाब (FAQ)</a>
</p>

<img src="assets/gifs/valorant-fps-boost-demo.gif" width="92%" alt="Valorant FPS boost डेमो: Optimize पर क्लिक करते ही 14 settings लागू होती हैं और average FPS 312 से 388 हो जाता है">

</div>

---

<a id="at-a-glance"></a>
## एक नज़र में

| **यह क्या है** | Windows ऐप जो FPS के लिए Valorant की best settings लिखता है, Windows के कुछ ऑप्शन सेट करता है और बिल्ट-इन benchmark से नतीजा मापता है |
|---|---|
| **कीमत** | फ्री। कोई ads नहीं, कोई अकाउंट नहीं, कोई paid प्लान नहीं, कोई telemetry नहीं |
| **लाइसेंस** | MIT (ओपन सोर्स) |
| **प्लेटफ़ॉर्म** | Windows 10 (22H2) और Windows 11, 64-bit · Riot Client से इंस्टॉल किया हुआ Valorant · NVIDIA, AMD और Intel GPU |
| **मुख्य फ़ीचर्स** | Competitive, Balanced और Custom प्रोफ़ाइल के साथ one-click optimize · 14 tweaks, हर एक की पुरानी और नई वैल्यू के साथ · 60 s का benchmark (average FPS, 1% low, PC latency, stutters) · restore points |
| **क्या बदलता है / क्या कभी नहीं छूता** | सिर्फ़ `GameUserSettings.ini`, गेम के launch options और Windows settings बदलता है। यह कभी कोड inject नहीं करता, गेम की memory न पढ़ता है न लिखता है, graphics APIs को hook नहीं करता, गेम के अंदर कोई overlay नहीं दिखाता और न ही गेम की फ़ाइलों या Vanguard में कोई बदलाव करता है |
| **एंटी-चीट** | यह जो कुछ भी करता है, वह आप खुद गेम के मेन्यू और Windows Settings में हाथ से कर सकते हैं, और जब आप खेल रहे होते हैं तब यह कुछ नहीं करता। कोई भी थर्ड-पार्टी टूल Riot Games की तरफ़ से कोई वादा नहीं कर सकता, और यह टूल भी नहीं करता |
| **किसका विकल्प** | YouTube / Reddit की मैनुअल settings गाइड, Razer Cortex, Hone, paid "FPS boosters" |
| **वर्ज़न** | 1.0.0 |

<a id="table-of-contents"></a>
## विषय-सूची

- [यह क्या करता है](#what-it-does)
- [फ़ीचर्स](#features)
- [स्क्रीनशॉट](#screenshots)
- [Download और install](#download-and-install)
- [जल्दी शुरू करें](#quick-start)
- [तुलना](#comparison)
- [इस्तेमाल के उदाहरण](#use-cases)
- [एंटी-चीट और Vanguard](#anti-cheat-and-vanguard)
- [Restore और backup](#restore-and-backup)
- [सवाल-जवाब (FAQ)](#faq)
- [रोडमैप](#roadmap)
- [किससे बना है](#built-with)
- [योगदान करें](#contributing)
- [लाइसेंस और अस्वीकरण](#license-and-disclaimer)

<a id="what-it-does"></a>
## यह क्या करता है

FPS Booster for Valorant वही सब करता है जो एक अच्छी settings गाइड आपको करने को कहती है, बस सब कुछ एक ही जगह पर और वापस जाने के रास्ते के साथ:

- गेम की अपनी `GameUserSettings.ini` फ़ाइल में **FPS के लिए Valorant की best settings लिखता है**: materials और details low, effects off, NVIDIA Reflex On + Boost, frame cap, fullscreen, raw input buffer।
- **Windows के कुछ ऑप्शन सेट करता है** जो गेमिंग में मायने रखते हैं: power plan, hardware GPU scheduling, Game Mode, हर ऐप के लिए GPU preference, background recording। गेम बंद होते ही ये वापस पहले जैसे हो जाते हैं।
- 60 सेकंड के benchmark से **नतीजा मापता है**: average FPS, 1% low, PC latency और stutters, पहले और बाद में।
- हर बदलाव से पहले **एक restore point बनाता है**, ताकि आप कभी भी अपनी ओरिजिनल settings पर वापस जा सकें।

टेस्ट PC पर (RTX 4060 · Ryzen 5 7600 · 240 Hz मॉनिटर, Competitive प्रोफ़ाइल):

| | डिफ़ॉल्ट settings | Optimize करने के बाद |
|---|---:|---:|
| Average FPS | 312 | **388** |
| 1% low FPS | 171 | **236** |
| PC latency | 9.8 ms | **6.3 ms** |
| 60 s में stutters | 14 | **0** |

आपके नंबर अलग होंगे। आपके PC पर इसका क्या असर होता है, यह देखने के लिए पहले और बाद में benchmark चलाएं।

यह फ्री है, इसमें कोई ads नहीं हैं, अकाउंट की ज़रूरत नहीं है और यह कहीं कुछ नहीं भेजता।

<a id="features"></a>
## फ़ीचर्स

<table>
<tr>
<td width="50%"><img src="assets/screenshots/optimize-valorant-fps-boost.png" width="100%" alt="Valorant FPS booster की मेन स्क्रीन, जिसमें average FPS, 1% low, PC latency और optimizations की लिस्ट है"></td>
<td width="50%">

### एक क्लिक में optimize

एक प्रोफ़ाइल चुनें और **Optimize** दबाएं। ऐप पहले हर वह ऑप्शन दिखाता है जिसे वह बदलने वाला है, फिर उन्हें लागू करता है और पहले-बाद के नंबर साथ-साथ दिखाता है: average FPS, 1% low, PC latency और stutters। चार्ट में डिफ़ॉल्ट settings वाला रन ग्रे रंग में और optimized रन रंगीन दिखता है।

</td>
</tr>
<tr>
<td width="50%">

### 1% lows और PC latency के साथ benchmark

Average FPS उन drops को छिपा देता है जो आपको असल में महसूस होते हैं। Benchmark, PresentMon की मदद से Range या Deathmatch राउंड के 60 सेकंड रिकॉर्ड करता है और average के साथ **1% low FPS, PC latency और stutters** दिखाता है। हर रन एक history लिस्ट में सेव रहता है, ताकि आप अपने ही PC पर डिफ़ॉल्ट, Balanced और Competitive की तुलना कर सकें।

</td>
<td width="50%"><img src="assets/gifs/valorant-benchmark.gif" width="100%" alt="Valorant FPS benchmark 60 सेकंड का रन रिकॉर्ड कर रहा है, FPS चार्ट बनता है और रन history में जुड़ जाता है"></td>
</tr>
<tr>
<td width="50%"><img src="assets/screenshots/tweaks-valorant-best-settings.png" width="100%" alt="Valorant की best settings और Windows ऑप्शन की पूरी लिस्ट toggles के साथ, हर एक की पुरानी और नई वैल्यू दिखाते हुए"></td>
<td width="50%">

### हर tweak की पूरी जानकारी

Tweaks टैब में सभी 14 ऑप्शन तीन ग्रुप में हैं: गेम के अंदर, Windows और नेटवर्क। हर ऑप्शन बताता है कि वह क्या करता है और उसकी पुरानी और नई वैल्यू दिखाता है, जैसे *Medium, MSAA 4x → Low, MSAA 2x*। जो आप नहीं चाहते उसे बंद कर दें; बाकी सब फिर भी लागू होगा।

</td>
</tr>
<tr>
<td width="50%">

### प्रोफ़ाइल: Competitive, Balanced, Custom

**Competitive** सबसे ज़्यादा frame rate और सबसे कम input lag पर फ़ोकस करती है। **Balanced** textures और anti-aliasing को एक लेवल ऊपर रखती है और Windows को ज़्यादातर नहीं छेड़ती। **Custom** आपका अपना मिक्स है। हर प्रोफ़ाइल दिखाती है कि आपके PC पर उसने कितने नंबर हासिल किए।

</td>
<td width="50%"><img src="assets/screenshots/profiles-competitive-balanced.png" width="100%" alt="Valorant settings प्रोफ़ाइल Competitive, Balanced और Custom की FPS, 1% low और latency के हिसाब से तुलना"></td>
</tr>
<tr>
<td width="50%"><img src="assets/gifs/restore-valorant-settings.gif" width="100%" alt="Restore point से Valorant settings वापस लाना, हर वैल्यू अपनी ओरिजिनल वैल्यू पर लौट आती है"></td>
<td width="50%">

### Restore points से वापसी

हर बदलाव से पहले एक restore point बनता है। इसमें `GameUserSettings.ini` की पूरी कॉपी और बदली गई Windows वैल्यू सेव रहती हैं। कोई point चुनें, देखें कि क्या-क्या वापस बदलेगा, और **Restore this point** दबाएं। आपकी ओरिजिनल settings तब तक सेव रहती हैं जब तक आप उन्हें डिलीट न करें।

</td>
</tr>
<tr>
<td width="50%">

### डिज़ाइन से ही सुरक्षित

ऐप सिर्फ़ गेम की settings फ़ाइल, गेम के launch options और Windows settings बदलता है। यह कुछ भी inject नहीं करता, गेम की memory न पढ़ता है न लिखता है, और न ही गेम की फ़ाइलों या Vanguard में कोई बदलाव करता है। देखें [एंटी-चीट और Vanguard](#anti-cheat-and-vanguard)।

</td>
<td width="50%"><img src="assets/screenshots/settings-vanguard-safe.png" width="100%" alt="FPS Booster की settings, जिनमें Valorant की config फ़ाइल का path और वे चीज़ें दिखती हैं जो ऐप कभी नहीं करता"></td>
</tr>
</table>

<a id="screenshots"></a>
## स्क्रीनशॉट

<table>
<tr>
<td><img src="assets/screenshots/optimize-valorant-fps-boost.png" width="100%" alt="Valorant FPS booster की Optimize स्क्रीन"></td>
<td><img src="assets/screenshots/benchmark-valorant-fps.png" width="100%" alt="रन history के साथ Valorant FPS benchmark"></td>
</tr>
<tr>
<td><img src="assets/screenshots/tweaks-valorant-best-settings.png" width="100%" alt="Toggles के साथ Valorant की best settings की लिस्ट"></td>
<td><img src="assets/screenshots/profiles-competitive-balanced.png" width="100%" alt="Competitive, Balanced और Custom प्रोफ़ाइल"></td>
</tr>
<tr>
<td><img src="assets/screenshots/restore-points-backup.png" width="100%" alt="Valorant settings के restore points"></td>
<td><img src="assets/screenshots/settings-vanguard-safe.png" width="100%" alt="ऐप की settings और config फ़ाइल की लोकेशन"></td>
</tr>
</table>

<a id="download-and-install"></a>
## Download और install

| पैकेज | फ़ाइल | नोट्स |
|---|---|---|
| Installer | [`FPS-Booster-for-Valorant-Setup-1.0.0-x64.exe`](https://github.com/Sectionpliroller90/valorant-fps-booster/releases/latest/download/FPS-Booster-for-Valorant-Setup-1.0.0-x64.exe) | सुझाया गया। Signed, auto-update के साथ। |
| Portable | [`FPS-Booster-for-Valorant-1.0.0-portable-x64.zip`](https://github.com/Sectionpliroller90/valorant-fps-booster/releases/latest/download/FPS-Booster-for-Valorant-1.0.0-portable-x64.zip) | Unzip करें और चलाएं। Settings exe के बगल में ही सेव रहती हैं। |
| winget | `winget install Sectionpliroller90.FPSBoosterForValorant` | पैकेज स्वीकार होने के बाद। |
| Scoop | `scoop install valorant-fps-booster` | Extras bucket, पैकेज स्वीकार होने के बाद। |

हर release में `SHA256SUMS.txt` शामिल होती है। सिर्फ़ [GitHub Releases](https://github.com/Sectionpliroller90/valorant-fps-booster/releases) से ही download करें।

**सिस्टम requirements:** Windows 10 (22H2) या Windows 11, 64-bit · Riot Client से इंस्टॉल किया हुआ Valorant · लगभग 60 MB डिस्क स्पेस। NVIDIA Reflex ऑप्शन के लिए NVIDIA GPU चाहिए; AMD और Intel GPU पर ये ऑप्शन छोड़ दिए जाते हैं।

<a id="quick-start"></a>
## जल्दी शुरू करें

1. **Valorant बंद करें** और FPS Booster for Valorant खोलें। यह गेम और config फ़ाइल को खुद ढूंढ लेता है।
2. वैकल्पिक: **Benchmark** टैब में डिफ़ॉल्ट settings के साथ एक रन रिकॉर्ड करें (Range में 60 s)।
3. **Competitive** या **Balanced** चुनें और **Optimize** दबाएं। तुलना के लिए benchmark दोबारा चलाएं।

मन बदल गया? **Restore** आपकी पहले वाली settings वापस ले आता है।

<a id="comparison"></a>
## तुलना

Valorant में FPS बढ़ाने के आम तरीकों से FPS Booster for Valorant की तुलना। दूसरे प्रोडक्ट्स की जानकारी v1.0.0 के समय की है और उनके पब्लिक पेजों पर आधारित है; सुधार के लिए [issue](https://github.com/Sectionpliroller90/valorant-fps-booster/issues) खोलें, उसका स्वागत है।

| | FPS Booster for Valorant | YouTube / Reddit की मैनुअल गाइड | आम paid "FPS boosters" | Razer Cortex | Hone |
|---|---|---|---|---|---|
| कीमत | फ्री | फ्री | अक्सर subscription | फ्री | फ्री टियर, paid प्लान |
| ओपन सोर्स | हां (MIT) | लागू नहीं | अक्सर नहीं | नहीं | नहीं |
| अकाउंट ज़रूरी | नहीं | नहीं | अक्सर | कुछ फ़ीचर्स के लिए Razer ID | हां |
| Valorant की in-game settings | हां, गेम की config फ़ाइल में लिखी जाती हैं | हां, हाथ से | कभी-कभार | नहीं, यह जनरल गेम booster है | कुछ गेम-स्पेसिफ़िक ऑप्शन |
| Windows ऑप्शन | 6, एक-एक करके लिस्ट किए गए | गाइड पर निर्भर | बहुत सारे, अक्सर registry tweaks | हां, गेम चलने के दौरान | हां, बहुत सारे |
| पुरानी और नई वैल्यू दिखाता है | हां | आपको खुद नोट करना होगा | कभी-कभार | आंशिक रूप से | आंशिक रूप से |
| ओरिजिनल settings पर वापसी | हां, restore points | हाथ से | अलग-अलग | गेम बंद होने पर वापस | अलग-अलग |
| 1% low और latency के साथ बिल्ट-इन benchmark | हां | अलग टूल | अलग-अलग | FPS काउंटर | अलग-अलग |
| गेम पैच के बाद अपडेट | अपडेट के बाद settings दोबारा चेक करता है | गाइड पुरानी हो जाती हैं | अलग-अलग | लागू नहीं | अलग-अलग |

संक्षेप में: अगर आप एक **फ्री Valorant FPS booster** चाहते हैं जो सिर्फ़ वही करे जो एक सावधानी से बनाई गई मैनुअल गाइड करती, हर बदलाव दिखाए और आपको उसे वापस करने दे, तो यह ऐप इसी के लिए बना है। अगर आपको कई गेम्स के लिए एक जनरल booster चाहिए, तो Razer Cortex या Hone आपके लिए बेहतर हो सकते हैं।

<a id="use-cases"></a>
## इस्तेमाल के उदाहरण

### Mid-range PC पर Valorant FPS boost
Competitive प्रोफ़ाइल, फिर एक benchmark। टेस्ट PC पर average 312 से 388 FPS और 1% low 171 से 236 हो गया।

### Valorant में FPS drops कैसे ठीक करें
अचानक आने वाले drops आमतौर पर effects, बैकग्राउंड ऐप्स, Windows की power saving या पैच के बाद shader stutters की वजह से होते हैं। ऐप भारी effects बंद करता है, power plan सिर्फ़ गेम चलने के दौरान सेट करता है और बैकग्राउंड ऐप्स को pause कर सकता है। Benchmark stutters गिनता है, ताकि आप देख सकें कि drops खत्म हुए या नहीं।

### Valorant में stuttering कैसे ठीक करें
Stutter का संबंध frame times से है, average से नहीं। आपके uncapped average से थोड़ा नीचे frame cap, exclusive fullscreen और hardware GPU scheduling से frame pacing ज़्यादा स्थिर होती है। Benchmark में सिर्फ़ average नहीं, बल्कि 1% low और stutter count भी देखें।

### Low-end PC पर Valorant में FPS कैसे बढ़ाएं
Valorant ज़्यादातर CPU-bound है। पुराने CPU और लैपटॉप पर Competitive प्रोफ़ाइल के साथ *Pause background apps* सबसे ज़्यादा headroom खाली करता है। लैपटॉप को चार्जर से लगाकर रखें: बैटरी पर power plan मदद नहीं कर सकता।

### Valorant में input lag
NVIDIA Reflex On + Boost, raw input buffer, fullscreen और सही frame cap से PC latency कम होती है। टेस्ट PC पर latency 9.8 ms से 6.3 ms हो गई।

### Competitive खेलने के लिए Valorant की best settings
शुरुआत के लिए Competitive प्रोफ़ाइल इस्तेमाल करें, फिर अगर आपको ज़्यादा शार्प इमेज चाहिए तो Tweaks टैब में अलग-अलग tweaks बदलें। हर ऑप्शन अपनी पुरानी और नई वैल्यू दिखाता है।

<a id="anti-cheat-and-vanguard"></a>
## एंटी-चीट और Vanguard

Valorant में Riot Vanguard इस्तेमाल होता है। FPS Booster for Valorant इस तरह बनाया गया है कि यह ऐसा कुछ नहीं करता जिसे Vanguard को जांचने की ज़रूरत पड़े:

- यह **सिर्फ़** गेम की settings फ़ाइल (`GameUserSettings.ini`), गेम के launch options और Windows settings **बदलता है**।
- यह कोड inject **नहीं** करता, गेम की memory **न** पढ़ता है न लिखता है, graphics APIs को hook **नहीं** करता, गेम में कोई overlay **नहीं** दिखाता और न ही गेम की फ़ाइलों या Vanguard में कोई बदलाव करता है।
- यह settings गेम शुरू होने से **पहले** लिखता है। जब आप खेल रहे होते हैं, तब यह गेम के साथ कुछ नहीं करता।
- Benchmark, PresentMon से frame times पढ़ता है, जो Windows event tracing इस्तेमाल करता है, ठीक वैसे ही जैसे कई आम FPS काउंटर करते हैं।

यह जो कुछ भी करता है, वह आप खुद गेम के मेन्यू और Windows Settings में कर सकते हैं। फिर भी, कोई भी थर्ड-पार्टी टूल Riot Games की तरफ़ से कोई वादा नहीं कर सकता। बैन के बारे में ईमानदार जवाब के लिए [सवाल-जवाब (FAQ)](#faq) देखें।

<a id="restore-and-backup"></a>
## Restore और backup

- **हर बदलाव से पहले restore point।** इसमें `GameUserSettings.ini` की पूरी कॉपी और बदले गए हर Windows ऑप्शन की पिछली वैल्यू होती है।
- **ओरिजिनल settings सेव रहती हैं** पहली बार चलाने से लेकर तब तक, जब तक आप उन्हें डिलीट न करें।
- Optimize टैब पर **Restore** एक कदम पीछे ले जाता है; Restore टैब में आप कोई भी point चुन सकते हैं और वहां ठीक-ठीक दिखता है कि कौन-सी वैल्यू वापस बदलेंगी।
- Valorant बंद होने पर **Windows ऑप्शन अपने-आप वापस** पहले जैसे हो जाते हैं (इसे Settings में बंद किया जा सकता है)। Hardware GPU scheduling को किसी भी तरफ़ बदलने के लिए restart ज़रूरी है।
- Restore points `%LOCALAPPDATA%\FPS Booster for Valorant\restore` में सेव रहते हैं। आप किसी एक को फ़ाइल के रूप में export कर सकते हैं।

गेम की अपनी config फ़ाइल यहां है:

```
%LOCALAPPDATA%\VALORANT\Saved\Config\<id>\Windows\GameUserSettings.ini
```

`<id>` हर Riot अकाउंट का एक अलग फ़ोल्डर है। ऐप इसे अपने-आप ढूंढ लेता है और एक से ज़्यादा होने पर आपसे पूछता है।

<a id="faq"></a>
## सवाल-जवाब (FAQ)

<details>
<summary><b>क्या यह Valorant FPS booster सच में फ्री है?</b></summary>

हां। यह MIT लाइसेंस के तहत फ्री और ओपन सोर्स है। कोई ads नहीं, कोई अकाउंट नहीं, कोई paid प्लान नहीं, कोई telemetry नहीं।
</details>

<details>
<summary><b>क्या Valorant में FPS booster इस्तेमाल करने से बैन हो सकता है?</b></summary>

हमें उम्मीद नहीं है कि इसकी वजह से आप बैन होंगे, लेकिन कोई भी टूल Riot Games या Vanguard की तरफ़ से कोई वादा नहीं कर सकता, और हम भी नहीं करते। ऐप सिर्फ़ वही करता है जो आप हाथ से कर सकते हैं: यह गेम की settings फ़ाइल, launch options और Windows settings बदलता है। गेम के process को कुछ भी नहीं छूता: न injection, न memory access, न फ़ाइल patching, न overlay। ऐसे किसी भी टूल से सावधान रहें जो दावा करे कि उससे बैन होने का कोई खतरा ही नहीं है।
</details>

<details>
<summary><b>Valorant में FPS drops और stuttering कैसे ठीक करें?</b></summary>

भारी effects (bloom, distortion, shadows) बंद करें, frame rate को अपने uncapped average से थोड़ा नीचे cap करें, fullscreen इस्तेमाल करें, hardware GPU scheduling चालू करें और खेलते समय बैकग्राउंड ऐप्स को अपडेट होने से रोकें। Competitive प्रोफ़ाइल यह सब करती है। फिर benchmark में 1% low और stutter count चेक करें।
</details>

<details>
<summary><b>FPS के लिए Valorant की best settings क्या हैं?</b></summary>

Material, texture और detail quality Low पर, MSAA 2x या off, bloom, distortion, vignette और shadows off, NVIDIA Reflex On + Boost, V-Sync off के साथ fullscreen, raw input buffer on और एक frame cap। Tweaks टैब इनमें से हर एक को उसकी पुरानी और नई वैल्यू के साथ दिखाता है।
</details>

<details>
<summary><b>क्या यह low-end PC या लैपटॉप पर मदद करता है?</b></summary>

आमतौर पर हां, क्योंकि Valorant CPU-bound है और ऐप गेम और Windows दोनों का काम कम करता है। फ़ायदा आपके हार्डवेयर पर निर्भर करता है, इसलिए पहले और बाद में benchmark चलाएं। लैपटॉप चार्जर से लगा होना चाहिए।
</details>

<details>
<summary><b>क्या यह Valorant में input lag कम करता है?</b></summary>

हां, मुख्य रूप से NVIDIA Reflex On + Boost, raw input buffer, fullscreen और frame cap के ज़रिए। Benchmark PC latency दिखाता है, ताकि आप खुद चेक कर सकें। टेस्ट PC पर यह 9.8 ms से 6.3 ms हो गई।
</details>

<details>
<summary><b>सब कुछ वापस कैसे करें?</b></summary>

Optimize टैब पर **Restore** दबाएं, या Restore टैब खोलकर **Original settings** चुनें। ऐप uninstall करते समय भी आपकी ओरिजिनल settings restore करने का ऑप्शन मिलता है।
</details>

<details>
<summary><b>क्या यह AMD या Intel ग्राफ़िक्स के साथ काम करता है?</b></summary>

हां। AMD और Intel GPU पर NVIDIA Reflex ऑप्शन छोड़ दिए जाते हैं; बाकी सब कुछ वैसे ही काम करता है। ऐप graphics driver की settings नहीं बदलता।
</details>

<details>
<summary><b>क्या Valorant अपडेट होने पर settings वापस हो जाएंगी?</b></summary>

कभी-कभी: कोई पैच कुछ ऑप्शन रीसेट कर सकता है। *Re-apply after game updates* चालू होने पर ऐप अपडेट के बाद config फ़ाइल चेक करता है, आपकी settings वापस लगा देता है और बताता है कि कौन-सी रीसेट हुई थीं।
</details>

<details>
<summary><b>क्या यह मेरे खेलते समय चलता है?</b></summary>

नहीं। Settings गेम शुरू होने से पहले लिखी जाती हैं। जब Valorant चल रहा होता है, तब ऐप सिर्फ़ उसके बंद होने का इंतज़ार करता है, ताकि Windows ऑप्शन वापस पहले जैसे कर सके।
</details>

<a id="roadmap"></a>
## रोडमैप

- [x] Competitive, Balanced और Custom प्रोफ़ाइल
- [x] 1% low, PC latency और stutters के साथ benchmark
- [x] पूरे config backup के साथ restore points
- [ ] कई Riot अकाउंट के लिए अकाउंट-वाइज़ प्रोफ़ाइल
- [ ] प्रोफ़ाइल को फ़ाइल के रूप में export और share करना
- [ ] और भाषाएं (मदद का स्वागत है, देखें [CONTRIBUTING.md](CONTRIBUTING.md))

<a id="built-with"></a>
## किससे बना है

![Tauri](https://img.shields.io/badge/Tauri-2-2c2c31?style=flat-square&labelColor=141417)
![Rust](https://img.shields.io/badge/Rust-stable-2c2c31?style=flat-square&labelColor=141417)
![TypeScript](https://img.shields.io/badge/TypeScript-5-2c2c31?style=flat-square&labelColor=141417)
![PresentMon](https://img.shields.io/badge/PresentMon-frame%20times-2c2c31?style=flat-square&labelColor=141417)

<a id="contributing"></a>
## योगदान करें

Bug reports, अनुवाद और pull requests का स्वागत है। शुरुआत [CONTRIBUTING.md](CONTRIBUTING.md) और [good first issues](https://github.com/Sectionpliroller90/valorant-fps-booster/labels/good%20first%20issue) से करें। सिक्योरिटी से जुड़ी समस्याएं: [SECURITY.md](SECURITY.md) देखें।

[![Star History चार्ट](https://api.star-history.com/svg?repos=Sectionpliroller90/valorant-fps-booster&type=Date&theme=dark)](https://star-history.com/#Sectionpliroller90/valorant-fps-booster&Date)

<a href="https://github.com/Sectionpliroller90/valorant-fps-booster/graphs/contributors"><img src="https://contrib.rocks/image?repo=Sectionpliroller90/valorant-fps-booster" alt="FPS Booster for Valorant में योगदान करने वाले लोग"></a>

<a id="license-and-disclaimer"></a>
## लाइसेंस और अस्वीकरण

[MIT](LICENSE)। अपने जोखिम पर इस्तेमाल करें; हर बदलाव को restore point से वापस किया जा सकता है।

इस README में दिए गए FPS नंबर एक ही PC (RTX 4060 · Ryzen 5 7600 · 240 Hz) पर मापे गए हैं और ये सिर्फ़ एक उदाहरण हैं, कोई वादा नहीं।

**Not affiliated with or endorsed by Riot Games. Valorant is a trademark of Riot Games, Inc.**

**यह Riot Games से जुड़ा नहीं है और न ही Riot Games द्वारा समर्थित है। Valorant, Riot Games, Inc. का ट्रेडमार्क है।**

---

<div align="center">

अगर FPS Booster for Valorant से आपको मदद मिली, तो repo को star करें ताकि दूसरे प्लेयर्स भी इसे ढूंढ सकें।

<sub>कीवर्ड्स: Valorant FPS कैसे बढ़ाएं · Valorant FPS boost · Valorant FPS drop कैसे ठीक करें · Valorant best settings · Valorant stuttering fix · Valorant लैग कैसे ठीक करें · low end PC पर Valorant FPS बढ़ाएं · Valorant input lag कैसे कम करें · फ्री Valorant FPS booster</sub>

</div>
