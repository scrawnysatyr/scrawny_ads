# Scrawny Ads Filterlist (`filter.txt`)

รายการตัวกรอง (Custom Filterlist) สำหรับ **uBlock Origin**, **AdGuard** และ **Brave Shields** ที่อัปเดตอัตโนมัติ

> [!NOTE]
> **เน้นบล็อกแบนเนอร์รูปรกๆ ที่ไม่ใช่โฆษณาปกติ** — เช่น แบนเนอร์เว็บพนัน, ป้ายลอยติดขอบจอ (Sticky / Floating Banner), ภาพแบนเนอร์ที่ครอบลิงก์ออกนอกเว็บ และลิงก์ย่อ/Redirect รกตาบนเว็บอ่านการ์ตูน มังงะ อนิเมะ และดูหนัง (ละเว้นลิงก์ Social Media ทั่วไป)

---

## Raw Filterlist URL

คัดลอกลิงก์ด้านล่างนี้ไปใส่ใน Adblocker ของคุณ:

```text
https://raw.githubusercontent.com/scrawnysatyr/scrawny_ads/main/filter.txt
```

---

## วิธีติดตั้งใช้งาน

### 1. uBlock Origin (แนะนำ)
1. คลิกไอคอน **uBlock Origin** → รูปฟันเฟือง (**Open the dashboard**)
2. ไปที่แท็บ **Filter lists**
3. เลื่อนลงมาที่หัวข้อ **Custom** → ติ๊ก **Import...**
4. วางลิงก์ Raw:
   ```text
   https://raw.githubusercontent.com/scrawnysatyr/scrawny_ads/main/filter.txt
   ```
5. กด **Apply changes** ด้านบน

### 2. AdGuard (Extension / Windows / Android)
1. เปิด **AdGuard Settings** → **Filters** → **Custom**
2. คลิก **Add custom filter**
3. วางลิงก์ Raw:
   ```text
   https://raw.githubusercontent.com/scrawnysatyr/scrawny_ads/main/filter.txt
   ```
4. ตั้งชื่อ เช่น `Scrawny Ads` แล้วกด **Next / Add**

### 3. Brave Browser (Brave Shields)
1. เปิด `brave://settings/shields/filters`
2. เลื่อนลงมาที่ **Add custom filter lists**
3. วางลิงก์ Raw:
   ```text
   https://raw.githubusercontent.com/scrawnysatyr/scrawny_ads/main/filter.txt
   ```
4. กด **Add**

### 4. Adblock Plus (ABP)
1. เปิด **Adblock Plus Settings** → **Advanced**
2. ในหัวข้อ **Filter lists** → คลิก **Add a new filter list**
3. วางลิงก์ Raw แล้วกด **Add a filter list**

---

## แนะนำการใช้งาน
- แนะนำให้ใช้**ควบคู่กับตัวกรองโฆษณามาตรฐาน** (เช่น EasyList / AdGuard Base) เพราะลิสต์นี้เน้นจัดการ**แบนเนอร์รูปรกๆ ป้ายลอย และลิงก์ครอบโฆษณา**ที่ตัวกรองปกติมักไม่ครอบคลุม
- ไฟล์ `filter.txt` ถูกสร้างและอัปเดตอัตโนมัติผ่าน GitHub Actions
