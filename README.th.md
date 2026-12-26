# Egg Heist Helper

ตัวช่วย overlay สำหรับโหมด Egg Heist ของ **Aniimo** เขียนด้วย C# (WPF, .NET 9)

![Version](https://img.shields.io/badge/version-1.0.0.1--Preview-blue)
![Platform](https://img.shields.io/badge/platform-Windows_10/11-lightgrey)
![Price](https://img.shields.io/badge/price-Free-brightgreen)

**[English](./README.md) | [Thai](./README.th.md)**

แสดงผัง Lost Sanctum ทั้งหมด รวมถึงห้องที่ยังอยู่ใต้หมอก ทุกจุดที่ไข่ฟักได้ ห้องกุญแจและประตู
ห้อง Limited-Time Challenge และของรางวัล และติดตามตำแหน่งของคุณอยู่ตลอด
เมื่อออกจาก Sanctum จะแสดงแผนที่เกาะ พร้อมทางเข้า Sanctum และจุดลงเรือ Egg Boat ที่เป็นไปได้

> เครื่องมือแฟนเมด ไม่ได้เกี่ยวข้องหรือได้รับการรับรองจาก Pawprint Studio
> ภาพแผนที่ ไอคอน และคำศัพท์ในเกมเป็นของเจ้าของสิทธิ์

## ความต้องการระบบ

- Windows 10 / 11 (x64)
- Aniimo ในโหมด **Borderless** หรือ **Windowed** และปิด HDR

### การติดตั้ง
1. ดาวน์โหลด [Release](https://github.com/natsuki-zuki/EggHeistHelper/releases/latest) ล่าสุด
2. แตกไฟล์ไปยังโฟลเดอร์ที่ต้องการ
3. รัน `EggHeistHelper.exe`

## การใช้งาน

Egg Heist Helper ทำงานอยู่ใน system tray ดับเบิลคลิกไอคอน tray เพื่อเปิด **Settings**
เมนู tray ยังมี **Position mini map…**, **Difficulty**, **New run**, **Open log folder** และ **Exit**

- **Difficulty:** เปิดหน้า party ของ Egg Heist หนึ่งครั้ง ระบบจะอ่านระดับความยากให้อัตโนมัติ
  หรือจะตั้งเองก็ได้
- **Layout:** ตรวจจับจากสีบน minimap และ log ของเกมขณะเดินเข้าไป เปิดแผนที่เต็มเพื่อระบุทันที
- **Full-map overlay:** ขณะเปิดแผนที่ในเกม (M) ให้กดปุ่ม overlay ค้างไว้
  (ค่าเริ่มต้น **Left Ctrl** หรือปุ่มด้านข้างเมาส์ หรือปุ่มบนคอนโทรลเลอร์)
  เพื่อวางผังทั้งหมดให้ตรงกับแผนที่ในเกม
- **On-screen map:** ขณะปิดแผนที่ จะมีแผนที่สดตามคุณอยู่ เลือกได้ระหว่าง corner map,
  minimap กลม, radar, แถบเข็มทิศ หรือแบบโปร่งใส (สไตล์ Diablo) ในโหมดจัดตำแหน่ง
  ลากเพื่อย้าย และดึงมุมเพื่อปรับขนาด กดปุ่ม overlay ค้างขณะปิดแผนที่เพื่อดูแผนที่ซูมใหญ่
- **Markers:** เปิด/ปิดประตู รังไข่ กุญแจ ห้องท้าทาย แท่นบูชา และระดับหีบ
- **Notifications:** ข้อความแจ้งเตือนเล็ก ๆ มุมขวาบนเมื่อพบระดับความยากหรือ Sanctum
- **Live map ในเบราว์เซอร์:** เปิด `http://localhost:47615/` บนเครื่องเดียวกัน
  (หรืออุปกรณ์อื่นในเครือข่ายเดียวกันเมื่ออนุญาต) เพื่อดูแผนที่ทั้งหมด พร้อมซูม เลื่อน fit และ follow
- **Layout browser:** ดูผัง Lost Sanctum ทุกแบบได้ในหน้าต่าง Settings

## ภาษา

แอปรองรับ 13 ภาษาที่เกมมี ได้แก่ English, 简体中文, 繁體中文, 한국어, 日本語,
Tiếng Việt, Русский, Deutsch, Français, Español, Português, Bahasa Indonesia และ ไทย
ค่าเริ่มต้นจะตามภาษาของเกม และตั้งแยกจากเกมได้

## Fair play

- แอป **ดูแค่พิกเซลบนหน้าจอ** เหมือนโปรแกรมจับภาพ ไม่เคยอ่านหรือเขียนหน่วยความจำเกม
  ไม่ inject อะไร และไม่แก้ไฟล์เกม
- อ่าน log ข้อความของเกม (`Player.log`) ได้ เพื่อรู้ทันทีว่าเข้า/ออก Sanctum
  เป็นการอ่านอย่างเดียวและปิดได้
- overlay เป็นแบบคลิกทะลุและไม่แย่งโฟกัสจากเกม

## ไฟล์

การตั้งค่าและ log อยู่ใน `%LocalAppData%\EggHeistHelper` (`settings.json`, `log.txt`)
ใช้ **Open log folder** ในเมนู tray เพื่อเปิดดู
