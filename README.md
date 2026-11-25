# PLC FX3 Series Command Reference

คู่มือสรุปคำสั่ง PLC Mitsubishi FX3S / FX3G / FX3GC / FX3U / FX3UC (JY997D16601R) ภาษาไทย  
ใช้งานเป็นเว็บแอป (PWA) ติดตั้งลงมือถือ/คอมได้ และใช้ออฟไลน์ได้หลังเปิดครั้งแรก

## วิธีอัปขึ้น GitHub Pages
1. สร้าง repository ใหม่ (เช่น `plc-fx3-reference`) แล้วอัปโหลดไฟล์ทั้งหมดในโฟลเดอร์นี้ (รวมโฟลเดอร์ `.github`)
2. ไปที่ **Settings → Pages → Build and deployment → Source** เลือก **GitHub Actions**
3. push ขึ้นสาขา `main` ระบบจะ deploy ให้เอง ใช้เวลาประมาณ 1 นาที
4. เปิด `https://<ชื่อผู้ใช้>.github.io/plc-fx3-reference/`

(ถ้าไม่ต้องการใช้ Actions: Source เลือก **Deploy from a branch** → `main` / `(root)` ก็ได้ ไฟล์ `.github` จะถูกเมินไป)

## ติดตั้งเป็นเว็บแอป
- **Android / Chrome / Edge:** เมนู ⋮ → *ติดตั้งแอป* / *Add to Home screen*
- **iPhone (Safari):** ปุ่มแชร์ → *เพิ่มไปยังหน้าจอโฮม*

> ต้องเปิดผ่าน `https://` (GitHub Pages รองรับ) การดับเบิลคลิกเปิดไฟล์จากเครื่อง (`file://`) จะติดตั้งไม่ได้

## อัปเดตเวอร์ชัน
แก้ไฟล์แล้วเปลี่ยนค่า `VERSION` ใน `sw.js` (เช่น `plc-fx3-v2`) เพื่อให้เครื่องที่ติดตั้งไว้โหลดไฟล์ใหม่

## โครงสร้างไฟล์
```
index.html            หน้าเว็บทั้งหมด
manifest.webmanifest  ข้อมูลแอป (ชื่อ ไอคอน สี)
sw.js                 Service Worker (ออฟไลน์)
icons/                ไอคอน 192 / 512 / maskable / iOS
.github/workflows/    deploy อัตโนมัติ
```
