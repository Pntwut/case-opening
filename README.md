# 🎰 Case Opening Overlay

ระบบเปิดกล่องสุ่มของรางวัล สำหรับ TikTok Live / OBS / Tikfinity

## ไฟล์
- `index.html` — หน้า Admin จัดการของรางวัลและ rarity
- `overlay.html` — หน้า Overlay สำหรับใช้ใน OBS/Tikfinity (พื้นหลังโปร่งใส)

## วิธีใช้งาน

### 1. อัปโหลดขึ้น GitHub Pages
1. สร้าง Repository ใหม่ใน GitHub
2. อัปโหลดไฟล์ `index.html` และ `overlay.html`
3. ไปที่ Settings → Pages → เลือก Branch: main
4. GitHub จะให้ URL เช่น `https://username.github.io/repo-name/`

### 2. จัดการของรางวัล
เปิด `index.html` (หรือ URL หลัก) แล้ว:
- เพิ่ม/ลบ/แก้ไขของรางวัล
- อัปโหลดรูปภาพ
- กำหนดสีกรอบ rarity
- กด **บันทึก**

### 3. ใช้ใน OBS / Tikfinity
เพิ่ม **Browser Source** แล้วใส่ URL:
```
https://username.github.io/repo-name/overlay.html
```
ติ๊ก ✅ **Allow transparency** เพื่อพื้นหลังโปร่งใส

## หมายเหตุ
- ข้อมูลเก็บใน `localStorage` ของเบราว์เซอร์นั้น
- Admin และ Overlay ต้องเปิดในเบราว์เซอร์เดียวกัน (ไม่ใช่คนละเครื่อง)
- ถ้าต้องการ sync ข้ามเครื่อง แนะนำให้แก้โค้ดตรง ITEMS ใน overlay.html โดยตรง
