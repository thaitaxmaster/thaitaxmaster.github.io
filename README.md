# Thai Tax Master — เว็บไซต์

เว็บไซต์ของแอป **Thai Tax Master** (แอปคำนวณภาษีเงินได้บุคคลธรรมดาไทย สำหรับ Android) ให้บริการผ่าน GitHub Pages

- หน้าแรก: https://thaitaxmaster.github.io/
- นโยบายความเป็นส่วนตัว: https://thaitaxmaster.github.io/privacy-policy.html
  (URL นี้ใช้ในหน้า Google Play — **ห้ามเปลี่ยนชื่อไฟล์**)

> Thai Tax Master เป็นแอปของนักพัฒนาอิสระ ไม่ใช่แอปหรือเว็บไซต์ของกรมสรรพากรหรือหน่วยงานรัฐ
> ผลการคำนวณเป็นการประมาณการ — ยื่นแบบจริงที่ efiling.rd.go.th

## โครงสร้าง

| ไฟล์ | คำอธิบาย |
|---|---|
| `index.html` | หน้าแรก: จุดเด่น, 4 ขั้นตามแบบ ภ.ง.ด.90/91, แบบฉบับจำลอง, ยื่นจริง & ชำระ, ฟีเจอร์, ความเป็นส่วนตัว, ราคา, ร่วมทดสอบ, คำถามพบบ่อย |
| `privacy-policy.html` | นโยบายความเป็นส่วนตัว — **เนื้อหาต้องตรงกับหน้า "นโยบายความเป็นส่วนตัว" ในแอป** (`lib/screens/privacy_policy_screen.dart`) และวันที่อัปเดตต้องตรงกัน |
| `404.html` | หน้าไม่พบ (ใช้ path จาก root เพราะ GitHub Pages ใช้กับทุก path) |
| `assets/css/site.css` | สไตล์ทั้งหมด (สีตามแอป, โหมดมืดตาม `prefers-color-scheme`, มือถือถึง 320px) |
| `assets/fonts/` | Noto Sans Thai 400–800 (WOFF) ฝังในเว็บ ไม่โหลดจาก Google Fonts — สัญญาอนุญาต SIL OFL (`OFL.txt`) |
| `assets/img/` | ไอคอนแอป, favicon, ภาพแชร์ลิงก์ `og-image.png` (1200×630) |
| `assets/img/screens/` | ภาพหน้าจอแอปจริง (WebP 600×1298) |
| `robots.txt`, `sitemap.xml` | สำหรับเครื่องมือค้นหา |

ไม่มีขั้นตอน build — แก้ไฟล์แล้ว push เข้า `main` ได้เลย (GitHub Pages deploy เอง)

## หลักการ

- ไม่มีคุกกี้ ไม่มีสคริปต์ติดตาม ไม่มีโฆษณา ไม่โหลดไฟล์จากเว็บอื่น
- ไม่ใช้ตรา/โลโก้กรมสรรพากร และไม่ทำหน้าที่ดูเหมือนระบบยื่นภาษีจริง
- ตัวเลขภาษี/เพดานลดหย่อนบนเว็บต้องตรงกับแอปรุ่นล่าสุด

## สร้างภาพหน้าจอใหม่ (ใน repo ของแอป)

```
WEB_OUT=<โฟลเดอร์> flutter test tool/render_play_store_test.dart --plain-name "เว็บ:"
```

ได้ PNG 780×1688 (สว่าง/มืด) → แปลงเป็น WebP กว้าง 600 แล้ววางใน `assets/img/screens/`

## ติดต่อ

thaitaxmaster.app@gmail.com
