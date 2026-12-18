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
| `index.html` | หน้าแรก: จุดเด่น, 4 ขั้นตามแบบ ภ.ง.ด.90/91, แบบฉบับจำลอง 90/91/94, ยื่นจริง & ชำระ, ภ.ง.ด.94 ภาษีครึ่งปี, คู่มือภาษีมือใหม่, ฟีเจอร์, ความเป็นส่วนตัว, ราคา, ร่วมทดสอบ, คำถามพบบ่อย |
| `guide.html` | คู่มือภาษีมือใหม่ 10 บท + วิธีใช้แอปทีละขั้น + คำศัพท์ — **เนื้อหาตรงกับ "คู่มือภาษีมือใหม่" ในแอป** (`lib/screens/tax_guide_screen.dart`) ตัวเลขตามกฎปีภาษี 2569 (เปลี่ยนปีเมื่อเข้าฤดูยื่นปีถัดไป: กำหนดยื่น, ประกันสังคม, Thai ESG, มาตรการพิเศษ, ตัวอย่างบทที่ 4/6) |
| `privacy-policy.html` | นโยบายความเป็นส่วนตัว — **เนื้อหาต้องตรงกับหน้า "นโยบายความเป็นส่วนตัว" ในแอป** (`lib/screens/privacy_policy_screen.dart`) และวันที่อัปเดตต้องตรงกัน |
| `404.html` | หน้าไม่พบ (ใช้ path จาก root เพราะ GitHub Pages ใช้กับทุก path) |
| `assets/css/site.css` | สไตล์ทั้งหมด (สีตามแอป, โหมดมืดตาม `prefers-color-scheme`, มือถือถึง 320px) |
| `assets/fonts/` | Noto Sans Thai 400–800 (WOFF) ฝังในเว็บ ไม่โหลดจาก Google Fonts — สัญญาอนุญาต SIL OFL (`OFL.txt`) |
| `assets/img/` | ไอคอนแอป (โลโก้ T + เครื่องหมายถูก), favicon, `mark.png` (สัญลักษณ์พื้นโปร่งใสบนการ์ดร่วมทดสอบ), ภาพแชร์ลิงก์ `og-image.png` (1200×630) — โลโก้ทำจากงานที่มนุษย์ออกแบบ (ไม่ใช้ AI สร้างภาพ): ตัว T = ฟอนต์ Noto Sans Thai (OFL), เครื่องหมายถูก = Material Icons "check" ดัดแปลง (CC BY 4.0 → **ต้องคงบรรทัดเครดิต `.footer-credit` ท้ายหน้า index/guide/privacy-policy**) |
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
(ภาพคู่มือ/ภ.ง.ด.94 มีลูกศร → ต้องใส่ `TTM_FONT_DIR=<ฟอนต์ที่เติมลูกศร>` ด้วย — ดู CLAUDE.md ของแอป)

| ไฟล์ WebP | จากเทสต์ |
|---|---|
| `dashboard.webp` / `dashboard-dark.webp` | เว็บ: ภาพรวม (สว่าง/มืด) |
| `calculator.webp` | เว็บ: หน้าคำนวณ |
| `form.webp` / `filing.webp` | เว็บ: แบบ ภ.ง.ด.90 / ยื่นจริง & ชำระ |
| `guide.webp` / `guide-calc.webp` | เว็บ: คู่มือภาษีมือใหม่ (เช็กเร็ว) / คู่มือ บทที่ 4 |
| `pnd94.webp` | เว็บ: ภ.ง.ด.94 ภาษีครึ่งปี (แบบจำลอง) |

## สร้างไอคอน/ภาพแชร์ลิงก์ใหม่ (ใน repo ของแอป)

ไอคอนทุกขนาดวาดจากโค้ดโลโก้เดียวกับในแอป (`lib/widgets/app_logo.dart`):

```
SITE_OUT=<โฟลเดอร์> flutter test tool/render_logo_test.dart --plain-name "website icons"
```

- คัดลอก `favicon-48.png`, `icon-96/192/512.png`, `mark.png` ไป `assets/img/`
- `apple-touch-icon.png` แปลงเป็น RGB (ไม่มีความโปร่งใส) ก่อนวาง
- `favicon.ico` = รวม `favicon-16/32/48.png` (Pillow: `save(..., sizes=[(16,16),(32,32),(48,48)], append_images=[...])`)

ภาพแชร์ลิงก์ `og-image.png` ทำจาก `tool/og_image.html` (ใช้ไอคอน/ภาพหน้าจอจาก repo นี้) ถ่ายด้วย Chrome แบบ headless
ขนาด 1200×630 แล้วบันทึกเป็น PNG RGB — สร้างภาพหน้าจอใหม่ก่อนถ้าหน้าตาแอปเปลี่ยน

## ติดต่อ

thaitaxmaster.app@gmail.com
