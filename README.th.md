<div align="center">

<a href="https://github.com/Sectionpliroller90/valorant-fps-booster/releases/latest">
  <img src="assets/banner.svg" width="100%" alt="โปรแกรมเพิ่ม FPS ใน Valorant — FPS Booster for Valorant เพิ่ม FPS เฉลี่ยจาก 312 เป็น 388 ด้วยการตั้งค่าที่ปรับแต่งแล้ว">
</a>

<h1>Valorant FPS Booster — โปรแกรมฟรีสำหรับเพิ่ม FPS และปรับตั้งค่า Valorant</h1>

<p>
<b>FPS Booster for Valorant</b> คือโปรแกรมเพิ่ม FPS ใน Valorant สำหรับ Windows 10 และ 11 ที่ใช้ได้ฟรีและเป็นโอเพนซอร์ส โปรแกรมจะปรับ<b>การตั้งค่า Valorant ให้ได้ FPS ดีที่สุด</b> ปรับตัวเลือกของ Windows อีกไม่กี่รายการ และช่วย<b>แก้ปัญหา FPS ตก อาการกระตุก และ input lag</b><br>
ทุกการเปลี่ยนแปลงจะแสดงเป็นรายการให้เห็น วัดผลได้ด้วย benchmark ในตัว และย้อนกลับได้ในคลิกเดียว โปรแกรมไม่แตะต้องโปรเซสของเกมเลย
</p>

<p>
<a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-2c2c31?style=flat-square&labelColor=141417" alt="สัญญาอนุญาต MIT"></a>
<img src="https://img.shields.io/badge/platform-Windows%2010%20%7C%2011-2c2c31?style=flat-square&labelColor=141417" alt="Windows 10 และ Windows 11">
</p>

<p>
</p>

<p>
<a href="README.md">English</a> · <a href="README.es.md">Español</a> · <a href="README.ar.md">العربية</a> · <a href="README.hi.md">हिन्दी</a> · <a href="README.zh-CN.md">简体中文</a> · <b>ไทย</b> &nbsp;|&nbsp;
<a href="https://github.com/Sectionpliroller90/valorant-fps-booster/releases/latest">เวอร์ชันล่าสุด</a> ·
<a href="#features">ฟีเจอร์</a> ·
<a href="#download-and-install">ติดตั้ง</a> ·
<a href="#comparison">เปรียบเทียบ</a> ·
<a href="#anti-cheat-and-vanguard">Anti-cheat</a> ·
<a href="#faq">คำถามที่พบบ่อย</a>
</p>

<img src="assets/gifs/valorant-fps-boost-demo.gif" width="92%" alt="ตัวอย่างการเพิ่ม FPS ใน Valorant: กด Optimize แล้วโปรแกรมปรับการตั้งค่า 14 รายการ จากนั้น FPS เฉลี่ยเพิ่มจาก 312 เป็น 388">

</div>

---

<a id="at-a-glance"></a>
## ภาพรวม

| **คืออะไร** | แอป Windows ที่เขียนการตั้งค่า Valorant ที่ให้ FPS ดีที่สุด ปรับตัวเลือกของ Windows ไม่กี่รายการ และวัดผลด้วย benchmark ในตัว |
|---|---|
| **ราคา** | ฟรี ไม่มีโฆษณา ไม่ต้องสมัครบัญชี ไม่มีเวอร์ชันเสียเงิน ไม่เก็บข้อมูลการใช้งาน (telemetry) |
| **สัญญาอนุญาต** | MIT (โอเพนซอร์ส) |
| **แพลตฟอร์ม** | Windows 10 (22H2) และ Windows 11 แบบ 64-bit · Valorant ที่ติดตั้งผ่าน Riot Client · GPU ของ NVIDIA, AMD และ Intel |
| **ฟีเจอร์หลัก** | ปรับแต่งในคลิกเดียวด้วยโปรไฟล์ Competitive, Balanced และ Custom · การปรับแต่ง 14 รายการ แต่ละรายการแสดงค่าเดิมและค่าใหม่ · benchmark 60 วินาที (FPS เฉลี่ย, 1% low, PC latency, จำนวนครั้งที่กระตุก) · จุดคืนค่า |
| **สิ่งที่เปลี่ยน / สิ่งที่ไม่แตะต้องเลย** | เปลี่ยนเฉพาะ `GameUserSettings.ini`, launch options ของเกม และการตั้งค่าของ Windows ไม่ inject โค้ด ไม่อ่านหรือเขียนหน่วยความจำของเกม ไม่ hook graphics API ไม่แสดง overlay ในเกม และไม่แก้ไขไฟล์เกมหรือ Vanguard |
| **Anti-cheat** | ทุกอย่างที่โปรแกรมทำ คุณทำเองได้ในเมนูของเกมและใน Settings ของ Windows และโปรแกรมไม่ทำอะไรเลยระหว่างที่คุณเล่น ไม่มีเครื่องมือ third-party ตัวไหนรับปากอะไรแทน Riot Games ได้ และโปรแกรมนี้ก็ไม่รับปากเช่นกัน |
| **เป็นทางเลือกแทน** | ไกด์ตั้งค่าบน YouTube / Reddit ที่ต้องทำตามเอง, Razer Cortex, Hone, "FPS booster" แบบเสียเงิน |
| **เวอร์ชัน** | 1.0.0 |

<a id="table-of-contents"></a>
## สารบัญ

- [โปรแกรมนี้ทำอะไร](#what-it-does)
- [ฟีเจอร์](#features)
- [ภาพหน้าจอ](#screenshots)
- [ดาวน์โหลดและติดตั้ง](#download-and-install)
- [เริ่มต้นใช้งานอย่างรวดเร็ว](#quick-start)
- [เปรียบเทียบ](#comparison)
- [ตัวอย่างการใช้งาน](#use-cases)
- [Anti-cheat และ Vanguard](#anti-cheat-and-vanguard)
- [การคืนค่าและการสำรองข้อมูล](#restore-and-backup)
- [คำถามที่พบบ่อย](#faq)
- [แผนการพัฒนา](#roadmap)
- [พัฒนาด้วย](#built-with)
- [ร่วมพัฒนา](#contributing)
- [สัญญาอนุญาตและข้อจำกัดความรับผิดชอบ](#license-and-disclaimer)

<a id="what-it-does"></a>
## โปรแกรมนี้ทำอะไร

FPS Booster for Valorant ทำสิ่งเดียวกับที่ไกด์ตั้งค่าดี ๆ แนะนำให้ทำ แต่รวมไว้ในที่เดียวและย้อนกลับได้เสมอ:

- **เขียนการตั้งค่า Valorant ที่ให้ FPS ดีที่สุด**ลงในไฟล์ `GameUserSettings.ini` ของเกมเอง: ปรับ material และ detail เป็น Low ปิดเอฟเฟกต์ เปิด NVIDIA Reflex On + Boost ล็อก FPS ใช้โหมด fullscreen และเปิด Raw Input Buffer
- **ปรับตัวเลือกของ Windows ไม่กี่รายการ**ที่มีผลกับการเล่นเกม: แผนการใช้พลังงาน (power plan), hardware GPU scheduling, Game Mode, การกำหนด GPU รายแอป และการบันทึกเบื้องหลัง (background recording) ค่าเหล่านี้จะกลับเป็นค่าเดิมเมื่อปิดเกม
- **วัดผลลัพธ์**ด้วย benchmark 60 วินาที: FPS เฉลี่ย, 1% low, PC latency และจำนวนครั้งที่กระตุก ทั้งก่อนและหลังปรับ
- **สร้างจุดคืนค่า (restore point)** ก่อนการเปลี่ยนแปลงทุกครั้ง คุณจึงกลับไปใช้การตั้งค่าดั้งเดิมได้ทุกเมื่อ

บนเครื่องทดสอบ (RTX 4060 · Ryzen 5 7600 · จอ 240 Hz, โปรไฟล์ Competitive):

| | การตั้งค่าเดิม | หลังปรับแต่ง |
|---|---:|---:|
| FPS เฉลี่ย | 312 | **388** |
| FPS 1% low | 171 | **236** |
| PC latency | 9.8 ms | **6.3 ms** |
| จำนวนครั้งที่กระตุกใน 60 วินาที | 14 | **0** |

ตัวเลขบนเครื่องของคุณจะต่างออกไป ลองรัน benchmark ทั้งก่อนและหลังปรับ เพื่อดูว่าบนเครื่องของคุณได้ผลแค่ไหน

โปรแกรมนี้ฟรี ไม่มีโฆษณา ไม่ต้องสมัครบัญชี และไม่ส่งข้อมูลใด ๆ ออกไปที่ไหนเลย

<a id="features"></a>
## ฟีเจอร์

<table>
<tr>
<td width="50%"><img src="assets/screenshots/optimize-valorant-fps-boost.png" width="100%" alt="หน้าหลักของโปรแกรมเพิ่ม FPS ใน Valorant แสดง FPS เฉลี่ย, 1% low, PC latency และรายการปรับแต่ง"></td>
<td width="50%">

### ปรับแต่งในคลิกเดียว

เลือกโปรไฟล์แล้วกด **Optimize** โปรแกรมจะแสดงทุกตัวเลือกที่กำลังจะเปลี่ยน ปรับค่าให้ แล้วแสดงตัวเลขก่อนและหลังเทียบกัน: FPS เฉลี่ย, 1% low, PC latency และจำนวนครั้งที่กระตุก ในกราฟ รอบที่ใช้การตั้งค่าเดิมจะเป็นสีเทา ส่วนรอบหลังปรับแต่งจะแสดงเป็นเส้นสี

</td>
</tr>
<tr>
<td width="50%">

### Benchmark ที่วัด 1% low และ PC latency

ค่า FPS เฉลี่ยไม่ได้สะท้อนจังหวะเฟรมตกที่คุณรู้สึกได้จริง benchmark ของโปรแกรมจึงบันทึกการเล่น 60 วินาทีใน Range หรือ Deathmatch ด้วย PresentMon แล้วรายงาน **FPS 1% low, PC latency และจำนวนครั้งที่กระตุก** คู่กับค่าเฉลี่ย ทุกรอบที่วัดจะถูกเก็บไว้ในประวัติ คุณจึงเทียบการตั้งค่าเดิม, Balanced และ Competitive บนเครื่องของคุณเองได้

</td>
<td width="50%"><img src="assets/gifs/valorant-benchmark.gif" width="100%" alt="Benchmark FPS ของ Valorant กำลังบันทึกรอบ 60 วินาที กราฟ FPS ค่อย ๆ ถูกวาดขึ้น แล้วรอบนั้นถูกเพิ่มลงในประวัติ"></td>
</tr>
<tr>
<td width="50%"><img src="assets/screenshots/tweaks-valorant-best-settings.png" width="100%" alt="รายการการตั้งค่า Valorant ที่ดีที่สุดและตัวเลือกของ Windows ทั้งหมด พร้อมสวิตช์เปิด/ปิด แสดงค่าเดิมและค่าใหม่ของแต่ละรายการ"></td>
<td width="50%">

### อธิบายการปรับแต่งทุกรายการ

แท็บ Tweaks แสดงตัวเลือกทั้ง 14 รายการ แบ่งเป็นสามกลุ่ม: ในเกม, Windows และเครือข่าย แต่ละรายการบอกว่าทำอะไร และแสดงค่าเดิมกับค่าใหม่ เช่น *Medium, MSAA 4x → Low, MSAA 2x* รายการไหนไม่ต้องการก็ปิดได้ ส่วนรายการที่เหลือยังถูกปรับตามปกติ

</td>
</tr>
<tr>
<td width="50%">

### โปรไฟล์: Competitive, Balanced, Custom

**Competitive** เน้นเฟรมเรตสูงสุดและ input lag ต่ำสุด **Balanced** คง texture และ anti-aliasing ไว้สูงกว่าหนึ่งระดับ และแทบไม่ยุ่งกับ Windows ส่วน **Custom** คือชุดที่คุณผสมเอง แต่ละโปรไฟล์จะแสดงตัวเลขที่ทำได้บนเครื่องของคุณ

</td>
<td width="50%"><img src="assets/screenshots/profiles-competitive-balanced.png" width="100%" alt="เปรียบเทียบโปรไฟล์การตั้งค่า Valorant แบบ Competitive, Balanced และ Custom ด้วย FPS, 1% low และ latency"></td>
</tr>
<tr>
<td width="50%"><img src="assets/gifs/restore-valorant-settings.gif" width="100%" alt="การคืนค่าการตั้งค่า Valorant จากจุดคืนค่า แต่ละค่าเปลี่ยนกลับไปเป็นค่าเดิม"></td>
<td width="50%">

### จุดคืนค่า

โปรแกรมสร้างจุดคืนค่าก่อนการเปลี่ยนแปลงทุกครั้ง โดยเก็บสำเนา `GameUserSettings.ini` ทั้งไฟล์ และค่าของ Windows ที่ถูกเปลี่ยน เลือกจุดที่ต้องการ ตรวจดูรายการค่าที่จะถูกเปลี่ยนกลับ แล้วกด **Restore this point** การตั้งค่าดั้งเดิมของคุณจะถูกเก็บไว้จนกว่าคุณจะลบเอง

</td>
</tr>
<tr>
<td width="50%">

### ออกแบบโดยคำนึงถึงความปลอดภัย

โปรแกรมเปลี่ยนเฉพาะไฟล์ตั้งค่าของเกม, launch options ของเกม และการตั้งค่าของ Windows เท่านั้น ไม่ inject อะไรเข้าเกม ไม่อ่านหรือเขียนหน่วยความจำของเกม และไม่แก้ไขไฟล์เกมหรือ Vanguard ดูรายละเอียดที่ [Anti-cheat และ Vanguard](#anti-cheat-and-vanguard)

</td>
<td width="50%"><img src="assets/screenshots/settings-vanguard-safe.png" width="100%" alt="หน้าการตั้งค่าของ FPS Booster แสดงตำแหน่งไฟล์ config ของ Valorant และสิ่งที่โปรแกรมไม่ทำเด็ดขาด"></td>
</tr>
</table>

<a id="screenshots"></a>
## ภาพหน้าจอ

<table>
<tr>
<td><img src="assets/screenshots/optimize-valorant-fps-boost.png" width="100%" alt="หน้า Optimize ของโปรแกรมเพิ่ม FPS ใน Valorant"></td>
<td><img src="assets/screenshots/benchmark-valorant-fps.png" width="100%" alt="Benchmark FPS ของ Valorant พร้อมประวัติการวัด"></td>
</tr>
<tr>
<td><img src="assets/screenshots/tweaks-valorant-best-settings.png" width="100%" alt="รายการการตั้งค่า Valorant ที่ดีที่สุดพร้อมสวิตช์เปิด/ปิด"></td>
<td><img src="assets/screenshots/profiles-competitive-balanced.png" width="100%" alt="โปรไฟล์ Competitive, Balanced และ Custom"></td>
</tr>
<tr>
<td><img src="assets/screenshots/restore-points-backup.png" width="100%" alt="จุดคืนค่าสำหรับการตั้งค่า Valorant"></td>
<td><img src="assets/screenshots/settings-vanguard-safe.png" width="100%" alt="การตั้งค่าของโปรแกรมและตำแหน่งไฟล์ config"></td>
</tr>
</table>

<a id="download-and-install"></a>
## ดาวน์โหลดและติดตั้ง

| แพ็กเกจ | ไฟล์ | หมายเหตุ |
|---|---|---|
| ตัวติดตั้ง | [`FPS-Booster-for-Valorant-Setup-1.0.0-x64.exe`](https://github.com/Sectionpliroller90/valorant-fps-booster/releases/latest/download/FPS-Booster-for-Valorant-Setup-1.0.0-x64.exe) | แนะนำ มีลายเซ็นดิจิทัลและอัปเดตอัตโนมัติ |
| Portable | [`FPS-Booster-for-Valorant-1.0.0-portable-x64.zip`](https://github.com/Sectionpliroller90/valorant-fps-booster/releases/latest/download/FPS-Booster-for-Valorant-1.0.0-portable-x64.zip) | แตกไฟล์แล้วเปิดใช้ได้เลย การตั้งค่าเก็บไว้ข้างไฟล์ exe |
| winget | `winget install Sectionpliroller90.FPSBoosterForValorant` | ใช้ได้หลังแพ็กเกจได้รับการอนุมัติ |
| Scoop | `scoop install valorant-fps-booster` | Extras bucket ใช้ได้หลังแพ็กเกจได้รับการอนุมัติ |

ทุก release มีไฟล์ `SHA256SUMS.txt` มาด้วย ดาวน์โหลดจาก [GitHub Releases](https://github.com/Sectionpliroller90/valorant-fps-booster/releases) เท่านั้น

**ความต้องการของระบบ:** Windows 10 (22H2) หรือ Windows 11 แบบ 64-bit · Valorant ที่ติดตั้งผ่าน Riot Client · พื้นที่ดิสก์ประมาณ 60 MB ตัวเลือก NVIDIA Reflex ต้องใช้ GPU ของ NVIDIA ส่วนบน GPU ของ AMD และ Intel โปรแกรมจะข้ามตัวเลือกเหล่านี้ไป

<a id="quick-start"></a>
## เริ่มต้นใช้งานอย่างรวดเร็ว

1. **ปิด Valorant** แล้วเปิด FPS Booster for Valorant โปรแกรมจะหาตัวเกมและไฟล์ config ให้เอง
2. ไม่บังคับ: ที่แท็บ **Benchmark** ให้บันทึกผลของการตั้งค่าเดิมไว้ก่อนหนึ่งรอบ (60 วินาทีใน Range)
3. เลือก **Competitive** หรือ **Balanced** แล้วกด **Optimize** จากนั้นรัน benchmark อีกรอบเพื่อเปรียบเทียบ

เปลี่ยนใจ? กด **Restore** เพื่อกลับไปใช้การตั้งค่าที่มีอยู่ก่อนปรับ

<a id="comparison"></a>
## เปรียบเทียบ

FPS Booster for Valorant ต่างจากวิธีเพิ่ม FPS ใน Valorant ที่นิยมใช้กันอย่างไร ข้อมูลของผลิตภัณฑ์อื่นเป็นข้อมูล ณ v1.0.0 และอ้างอิงจากหน้าเว็บสาธารณะของผลิตภัณฑ์นั้น ๆ หากพบข้อมูลผิดพลาด แจ้งแก้ไขได้ผ่าน [issue](https://github.com/Sectionpliroller90/valorant-fps-booster/issues)

| | FPS Booster for Valorant | ไกด์บน YouTube / Reddit ที่ทำตามเอง | "FPS booster" เสียเงินทั่วไป | Razer Cortex | Hone |
|---|---|---|---|---|---|
| ราคา | ฟรี | ฟรี | ส่วนใหญ่เป็นแบบสมัครสมาชิก | ฟรี | มีแบบฟรีและแพ็กเกจเสียเงิน |
| โอเพนซอร์ส | ใช่ (MIT) | ไม่เกี่ยวข้อง | ส่วนใหญ่ไม่ใช่ | ไม่ใช่ | ไม่ใช่ |
| ต้องมีบัญชี | ไม่ต้อง | ไม่ต้อง | ส่วนใหญ่ต้องมี | บางฟีเจอร์ต้องใช้ Razer ID | ต้องมี |
| การตั้งค่าในเกม Valorant | มี เขียนลงไฟล์ config ของเกม | มี ต้องปรับเอง | ไม่ค่อยมี | ไม่มี เป็น game booster ทั่วไป | มีตัวเลือกเฉพาะเกมบางส่วน |
| ตัวเลือกของ Windows | 6 รายการ แสดงทีละรายการ | แล้วแต่ไกด์ | มีเยอะ มักเป็นการแก้ registry | มี ขณะที่เกมรันอยู่ | มี จำนวนมาก |
| แสดงค่าเดิมและค่าใหม่ | แสดง | ต้องจดเอง | ไม่ค่อยมี | บางส่วน | บางส่วน |
| คืนค่ากลับเป็นการตั้งค่าดั้งเดิม | ได้ ด้วยจุดคืนค่า | ต้องทำเอง | แล้วแต่โปรแกรม | คืนค่าเมื่อปิดเกม | แล้วแต่กรณี |
| Benchmark ในตัวที่วัด 1% low และ latency | มี | ต้องใช้เครื่องมือแยกต่างหาก | แล้วแต่โปรแกรม | ตัวนับ FPS | แล้วแต่กรณี |
| หลังเกมออกแพตช์ | ตรวจการตั้งค่าซ้ำหลังอัปเดต | ไกด์ล้าสมัยได้ | แล้วแต่โปรแกรม | ไม่เกี่ยวข้อง | แล้วแต่กรณี |

สรุปสั้น ๆ: ถ้าคุณอยากได้**โปรแกรมเพิ่ม FPS ใน Valorant แบบฟรี**ที่ทำเฉพาะสิ่งที่ไกด์ดี ๆ แนะนำให้ทำเอง แสดงทุกการเปลี่ยนแปลง และย้อนกลับได้ โปรแกรมนี้สร้างมาเพื่อสิ่งนั้น แต่ถ้าคุณอยากได้ booster ทั่วไปที่ใช้ได้กับหลายเกม ตัวเลือกอย่าง Razer Cortex หรือ Hone อาจเหมาะกับคุณมากกว่า

<a id="use-cases"></a>
## ตัวอย่างการใช้งาน

### เพิ่ม FPS ใน Valorant บนคอมสเปคกลาง
ใช้โปรไฟล์ Competitive แล้วรัน benchmark ผลบนเครื่องทดสอบคือ FPS เฉลี่ยเพิ่มจาก 312 เป็น 388 และ 1% low เพิ่มจาก 171 เป็น 236

### แก้ FPS ตกใน Valorant
อาการเฟรมตกวูบมักมาจากเอฟเฟกต์ แอปที่รันอยู่เบื้องหลัง โหมดประหยัดพลังงานของ Windows หรืออาการกระตุกจาก shader หลังแพตช์ โปรแกรมจะปิดเอฟเฟกต์ที่กินทรัพยากรเครื่อง ตั้ง power plan เฉพาะตอนที่เกมรันอยู่ และหยุดแอปเบื้องหลังชั่วคราวได้ ส่วน benchmark จะนับจำนวนครั้งที่กระตุกให้ คุณจึงเห็นได้ว่าอาการเฟรมตกหายไปหรือยัง

### แก้อาการกระตุกใน Valorant
อาการกระตุกเป็นเรื่องของ frame time ไม่ใช่ค่าเฉลี่ย การล็อก FPS ให้ต่ำกว่าค่าเฉลี่ยตอนไม่ล็อก การใช้ exclusive fullscreen และ hardware GPU scheduling ช่วยให้จังหวะการแสดงเฟรม (frame pacing) นิ่งขึ้น ใน benchmark ให้ดู 1% low และจำนวนครั้งที่กระตุกด้วย ไม่ใช่ดูแค่ค่าเฉลี่ย

### เพิ่ม FPS ใน Valorant บนคอมสเปคต่ำ
Valorant เป็นเกมที่กิน CPU เป็นหลัก บน CPU รุ่นเก่าและโน้ตบุ๊ก โปรไฟล์ Competitive คู่กับ *Pause background apps* จะคืนทรัพยากรให้เครื่องได้มากที่สุด อย่าลืมเสียบสายชาร์จโน้ตบุ๊กไว้ด้วย เพราะตอนใช้แบตเตอรี่ power plan ช่วยอะไรไม่ได้

### Input lag ใน Valorant
NVIDIA Reflex On + Boost, Raw Input Buffer, โหมด fullscreen และการล็อก FPS ที่เหมาะสม ช่วยลด PC latency ได้ โดยบนเครื่องทดสอบ ค่า latency ลดจาก 9.8 ms เหลือ 6.3 ms

### การตั้งค่า Valorant ที่ดีที่สุดสำหรับสายแข่งขัน
ใช้โปรไฟล์ Competitive เป็นจุดเริ่มต้น แล้วค่อยเปิด/ปิดการปรับแต่งทีละรายการในแท็บ Tweaks ถ้าคุณอยากได้ภาพที่คมขึ้น ทุกตัวเลือกแสดงทั้งค่าเดิมและค่าใหม่

<a id="anti-cheat-and-vanguard"></a>
## Anti-cheat และ Vanguard

Valorant ใช้ Riot Vanguard เป็นระบบกันโกง (anti-cheat) ส่วน FPS Booster for Valorant ถูกออกแบบมาให้ไม่ทำอะไรที่ Vanguard ต้องเข้ามาตรวจ:

- โปรแกรม**เปลี่ยนเฉพาะ**ไฟล์ตั้งค่าของเกม (`GameUserSettings.ini`), launch options ของเกม และการตั้งค่าของ Windows
- โปรแกรม**ไม่** inject โค้ด ไม่อ่านหรือเขียนหน่วยความจำของเกม ไม่ hook graphics API ไม่แสดง overlay ในเกม และไม่แก้ไขไฟล์เกมหรือ Vanguard
- โปรแกรมเขียนการตั้งค่า**ก่อน**เกมเริ่ม ระหว่างที่คุณเล่น โปรแกรมไม่ทำอะไรกับเกมเลย
- Benchmark อ่าน frame time ผ่าน PresentMon ซึ่งใช้ระบบ event tracing ของ Windows แบบเดียวกับตัวนับ FPS ที่ใช้กันทั่วไปหลายตัว

ทุกอย่างที่โปรแกรมทำ คุณทำเองได้ในเมนูของเกมและใน Settings ของ Windows อย่างไรก็ตาม ไม่มีเครื่องมือ third-party ตัวไหนรับปากอะไรแทน Riot Games ได้ อ่านคำตอบแบบตรงไปตรงมาเรื่องการโดนแบนได้ที่ [คำถามที่พบบ่อย](#faq)

<a id="restore-and-backup"></a>
## การคืนค่าและการสำรองข้อมูล

- **มีจุดคืนค่าก่อนการเปลี่ยนแปลงทุกครั้ง** ในนั้นมีสำเนา `GameUserSettings.ini` ทั้งไฟล์ และค่าเดิมของตัวเลือก Windows ทุกรายการที่ถูกเปลี่ยน
- **การตั้งค่าดั้งเดิมถูกเก็บไว้**ตั้งแต่การใช้งานครั้งแรก จนกว่าคุณจะลบเอง
- ปุ่ม **Restore** ในแท็บ Optimize จะย้อนกลับไปหนึ่งขั้น ส่วนแท็บ Restore ให้คุณเลือกจุดคืนค่าจุดไหนก็ได้ และแสดงให้เห็นชัดเจนว่าค่าไหนจะถูกเปลี่ยนกลับบ้าง
- **ตัวเลือกของ Windows กลับเป็นค่าเดิม**โดยอัตโนมัติเมื่อปิด Valorant (ปิดฟีเจอร์นี้ได้ใน Settings) ส่วน hardware GPU scheduling ต้องรีสตาร์ตเครื่องก่อนจึงจะมีผล ไม่ว่าจะเปิดหรือปิด
- จุดคืนค่าถูกเก็บไว้ที่ `%LOCALAPPDATA%\FPS Booster for Valorant\restore` และ export ออกมาเป็นไฟล์ได้

ไฟล์ config ของเกมอยู่ที่:

```
%LOCALAPPDATA%\VALORANT\Saved\Config\<id>\Windows\GameUserSettings.ini
```

`<id>` คือโฟลเดอร์ของแต่ละบัญชี Riot โปรแกรมจะหาให้อัตโนมัติ และจะถามคุณถ้ามีมากกว่าหนึ่งบัญชี

<a id="faq"></a>
## คำถามที่พบบ่อย

<details>
<summary><b>โปรแกรมเพิ่ม FPS ใน Valorant ตัวนี้ฟรีจริงไหม?</b></summary>

ฟรีจริง โปรแกรมนี้ฟรีและเป็นโอเพนซอร์สภายใต้สัญญาอนุญาต MIT ไม่มีโฆษณา ไม่ต้องสมัครบัญชี ไม่มีเวอร์ชันเสียเงิน และไม่เก็บข้อมูลการใช้งาน (telemetry)
</details>

<details>
<summary><b>ใช้โปรแกรมเพิ่ม FPS ใน Valorant แล้วจะโดนแบนไหม?</b></summary>

เราไม่คิดว่าโปรแกรมนี้จะทำให้คุณโดนแบน แต่ไม่มีเครื่องมือไหนรับปากอะไรแทน Riot Games หรือ Vanguard ได้ และเราก็ไม่รับปากเช่นกัน โปรแกรมทำเฉพาะสิ่งที่คุณทำเองได้ คือเปลี่ยนไฟล์ตั้งค่าของเกม, launch options และการตั้งค่าของ Windows ไม่มีอะไรแตะต้องโปรเซสของเกม: ไม่มีการ inject ไม่เข้าถึงหน่วยความจำ ไม่ดัดแปลงไฟล์เกม และไม่มี overlay ขอให้ระวังเครื่องมือใดก็ตามที่อ้างว่า "ไม่โดนแบน 100%"
</details>

<details>
<summary><b>แก้ FPS ตกและอาการกระตุกใน Valorant ยังไง?</b></summary>

ปิดเอฟเฟกต์ที่กินทรัพยากรเครื่อง (bloom, distortion, เงา) ล็อก FPS ให้ต่ำกว่าค่าเฉลี่ยตอนไม่ล็อกเล็กน้อย ใช้โหมด fullscreen เปิด hardware GPU scheduling และอย่าให้แอปเบื้องหลังอัปเดตระหว่างที่คุณเล่น โปรไฟล์ Competitive ทำทั้งหมดนี้ให้ จากนั้นดู 1% low และจำนวนครั้งที่กระตุกใน benchmark
</details>

<details>
<summary><b>การตั้งค่า Valorant แบบไหนให้ FPS ดีที่สุด?</b></summary>

ปรับ Material, Texture และ Detail Quality เป็น Low ใช้ MSAA 2x หรือปิดไปเลย ปิด bloom, distortion, vignette และเงา เปิด NVIDIA Reflex On + Boost ใช้ fullscreen โดยปิด V-Sync เปิด Raw Input Buffer และล็อก FPS โดยแท็บ Tweaks จะแสดงแต่ละรายการพร้อมค่าเดิมและค่าใหม่
</details>

<details>
<summary><b>ช่วยได้ไหมบนคอมสเปคต่ำหรือโน้ตบุ๊ก?</b></summary>

ส่วนใหญ่ช่วยได้ เพราะ Valorant กิน CPU เป็นหลัก และโปรแกรมช่วยลดภาระทั้งของเกมและของ Windows จะได้เพิ่มแค่ไหนขึ้นอยู่กับฮาร์ดแวร์ของคุณ จึงควรรัน benchmark ทั้งก่อนและหลัง ถ้าเป็นโน้ตบุ๊กควรเสียบสายชาร์จไว้
</details>

<details>
<summary><b>ช่วยลด input lag ใน Valorant ได้ไหม?</b></summary>

ได้ โดยหลัก ๆ มาจาก NVIDIA Reflex On + Boost, Raw Input Buffer, โหมด fullscreen และการล็อก FPS ส่วน benchmark จะแสดงค่า PC latency ให้คุณตรวจดูเองได้ บนเครื่องทดสอบค่านี้ลดจาก 9.8 ms เหลือ 6.3 ms
</details>

<details>
<summary><b>จะย้อนกลับทุกอย่างได้ยังไง?</b></summary>

กด **Restore** ในแท็บ Optimize หรือเปิดแท็บ Restore แล้วเลือก **Original settings** นอกจากนี้ ตอนถอนการติดตั้ง โปรแกรมก็จะถามด้วยว่าต้องการคืนค่าการตั้งค่าดั้งเดิมหรือไม่
</details>

<details>
<summary><b>ใช้กับการ์ดจอ AMD หรือ Intel ได้ไหม?</b></summary>

ได้ บน GPU ของ AMD และ Intel โปรแกรมจะข้ามตัวเลือก NVIDIA Reflex ไป ส่วนอย่างอื่นทำงานเหมือนกันทั้งหมด โปรแกรมไม่เปลี่ยนการตั้งค่าของไดรเวอร์การ์ดจอ
</details>

<details>
<summary><b>อัปเดต Valorant แล้วการตั้งค่าจะหายไหม?</b></summary>

เป็นไปได้ในบางครั้ง เพราะแพตช์อาจรีเซ็ตตัวเลือกบางรายการ ถ้าเปิด *Re-apply after game updates* ไว้ โปรแกรมจะตรวจไฟล์ config หลังอัปเดต ใส่การตั้งค่าของคุณกลับคืน และบอกว่ารายการไหนถูกรีเซ็ตไปบ้าง
</details>

<details>
<summary><b>โปรแกรมทำงานระหว่างที่เล่นเกมไหม?</b></summary>

ไม่ทำงาน การตั้งค่าถูกเขียนก่อนเกมเริ่ม ระหว่างที่ Valorant รันอยู่ โปรแกรมแค่รอให้เกมปิด เพื่อเปลี่ยนตัวเลือกของ Windows กลับเป็นค่าเดิม
</details>

<a id="roadmap"></a>
## แผนการพัฒนา

- [x] โปรไฟล์ Competitive, Balanced และ Custom
- [x] Benchmark ที่วัด 1% low, PC latency และจำนวนครั้งที่กระตุก
- [x] จุดคืนค่าที่สำรอง config ทั้งไฟล์
- [ ] โปรไฟล์แยกตามบัญชี สำหรับผู้ที่มีหลายบัญชี Riot
- [ ] Export และแชร์โปรไฟล์เป็นไฟล์
- [ ] ภาษาเพิ่มเติม (ยินดีรับความช่วยเหลือ ดู [CONTRIBUTING.md](CONTRIBUTING.md))

<a id="built-with"></a>
## พัฒนาด้วย

![Tauri](https://img.shields.io/badge/Tauri-2-2c2c31?style=flat-square&labelColor=141417)
![Rust](https://img.shields.io/badge/Rust-stable-2c2c31?style=flat-square&labelColor=141417)
![TypeScript](https://img.shields.io/badge/TypeScript-5-2c2c31?style=flat-square&labelColor=141417)
![PresentMon](https://img.shields.io/badge/PresentMon-frame%20times-2c2c31?style=flat-square&labelColor=141417)

<a id="contributing"></a>
## ร่วมพัฒนา

ยินดีรับรายงานบั๊ก งานแปล และ pull request เริ่มได้จาก [CONTRIBUTING.md](CONTRIBUTING.md) และ [good first issues](https://github.com/Sectionpliroller90/valorant-fps-booster/labels/good%20first%20issue) ส่วนปัญหาด้านความปลอดภัย ดูที่ [SECURITY.md](SECURITY.md)

[![กราฟประวัติจำนวนดาว](https://api.star-history.com/svg?repos=Sectionpliroller90/valorant-fps-booster&type=Date&theme=dark)](https://star-history.com/#Sectionpliroller90/valorant-fps-booster&Date)

<a href="https://github.com/Sectionpliroller90/valorant-fps-booster/graphs/contributors"><img src="https://contrib.rocks/image?repo=Sectionpliroller90/valorant-fps-booster" alt="ผู้ร่วมพัฒนา FPS Booster for Valorant"></a>

<a id="license-and-disclaimer"></a>
## สัญญาอนุญาตและข้อจำกัดความรับผิดชอบ

[MIT](LICENSE) ผู้ใช้ต้องรับความเสี่ยงในการใช้งานเอง ทุกการเปลี่ยนแปลงย้อนกลับได้ด้วยจุดคืนค่า

ตัวเลข FPS ใน README นี้วัดจากคอมเครื่องเดียว (RTX 4060 · Ryzen 5 7600 · 240 Hz) เป็นเพียงตัวอย่าง ไม่ใช่คำรับประกัน

**Not affiliated with or endorsed by Riot Games. Valorant is a trademark of Riot Games, Inc.**

**โปรเจกต์นี้ไม่มีส่วนเกี่ยวข้องกับ Riot Games และไม่ได้รับการรับรองจาก Riot Games ทั้งนี้ Valorant เป็นเครื่องหมายการค้าของ Riot Games, Inc.**

---

<div align="center">

ถ้า FPS Booster for Valorant ช่วยคุณได้ ฝากกดดาว (Star) ให้ repo นี้ด้วย เพื่อให้ผู้เล่นคนอื่นหาเจอ

<sub>คีย์เวิร์ด: เพิ่ม FPS Valorant · แก้ FPS ตก Valorant · Valorant เฟรมตก · ตั้งค่า Valorant ให้ลื่น · แก้กระตุก Valorant · แก้แลค Valorant · เพิ่ม FPS Valorant คอมสเปคต่ำ · ลด input lag Valorant · โปรแกรมฟรีเพิ่ม FPS Valorant · valorant fps booster free</sub>

</div>
