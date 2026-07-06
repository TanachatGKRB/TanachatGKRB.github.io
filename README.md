# Maron Jewelry ZORT Picking List Generator

เว็บแอป HTML สำหรับอัปโหลดไฟล์ Excel/CSV จาก ZORT แล้วสร้าง Picking List สำหรับ Maron Jewelry

## Features

- อ่านไฟล์ `.xlsx`, `.xls`, `.csv`, `.tsv`
- ดึงเฉพาะคอลัมน์ `รายการ`, `ช่องทางการขาย`, `รหัสสินค้า`, `จำนวน`, `หมวดหมู่`, `ชื่อ Tag`
- รับเฉพาะ Marketplace:
  - MARON Shopee
  - MARON Lazada
  - TIKTOK
  - Facebook
  - LINE
- ไม่ดึงหมวดหมู่ `อุปกรณ์การขาย` และ `ค่าบริการ`
- รวมทุกออเดอร์เป็น Picking List เดียวโดยจัดกลุ่มตาม SKU
- แยก Packing Summary ตาม Marketplace
- แสดง TaxInvoice Orders จากคอลัมน์ Tag
- Export Picking/Packing เป็น CSV

## Usage

เปิด `index.html` ใน browser แล้วอัปโหลดไฟล์จาก ZORT ได้ทันที

> หมายเหตุ: การอ่านไฟล์ Excel ใช้ SheetJS ผ่าน CDN จึงควรมีอินเทอร์เน็ตตอนเปิดใช้งาน
