# 🇹🇭 MediKeep Thai Translation (ภาษาไทย)

> ชุดแปลภาษาไทยสำหรับ MediKeep - ระบบจัดการบันทึกสุขภาพส่วนบุคคล

[![MediKeep Version](https://img.shields.io/badge/MediKeep-1.0+-blue)](https://github.com/afairgiant/MediKeep)
[![Translation Status](https://img.shields.io/badge/Translation-100%25-brightgreen)]()
[![License](https://img.shields.io/badge/License-MIT-green)](LICENSE)

---

## 📋 ภาพรวม

ชุดแปลภาษาไทยนี้ครอบคลุมทุกส่วนของ MediKeep รวมถึง:

| ไฟล์ | คำอธิบาย | สถานะ |
|-------|-----------|--------|
| `common.json` | ข้อความทั่วไป, ปุ่ม, ป้ายกำกับ | ✅ เสร็จสมบูรณ์ |
| `navigation.json` | เมนูนำทาง, แดชบอร์ด | ✅ เสร็จสมบูรณ์ |
| `medical.json` | บันทึกการแพทย์ทั้งหมด | ✅ เสร็จสมบูรณ์ |
| `errors.json` | ข้อความข้อผิดพลาด | ✅ เสร็จสมบูรณ์ |
| `notifications.json` | การตั้งค่าการแจ้งเตือน | ✅ เสร็จสมบูรณ์ |
| `admin.json` | ส่วนผู้ดูแลระบบ | ✅ เสร็จสมบูรณ์ |
| `reportPdf.json` | รายงาน PDF | ✅ เสร็จสมบูรณ์ |

---

## 🚀 วิธีติดตั้ง

### ขั้นตอนที่ 1: คัดลอกไฟล์แปล

```bash
# คัดลอกโฟลเดอร์ th ไปยัง locales ของ MediKeep
cp -r locales/th /path-to-medikeep/frontend/public/locales/
```

### ขั้นตอนที่ 2: เพิ่ม Thai ใน Language Detector

แก้ไขไฟล์ `frontend/src/i18n/config.ts`:

```typescript
// เพิ่ม 'th' ใน supportedLanguages ถ้ามี
const supportedLanguages = ['en', 'de', 'es', 'fr', 'it', 'nl', 'pl', 'pt', 'ru', 'sv', 'th'];
```

### ขั้นตอนที่ 3: รีสตาร์ท MediKeep

```bash
docker restart medikeep
```

---

## 📁 โครงสร้างไฟล์

```
medikeep-thai/
├── README.md                 ← ไฟล์นี้
├── LICENSE                  ← MIT License
└── locales/
    └── th/
        ├── common.json       ← ข้อความทั่วไป
        ├── navigation.json   ← เมนูนำทาง
        ├── medical.json      ← บันทึกการแพทย์
        ├── errors.json       ← ข้อผิดพลาด
        ├── notifications.json ← การแจ้งเตือน
        ├── admin.json        ← ผู้ดูแล
        └── reportPdf.json   ← รายงาน PDF
```

---

## 🔧 การใช้งาน

### การตั้งค่าภาษาเริ่มต้น

สำหรับผู้ใช้ MediKeep โดยตรง:

1. เข้า Settings → Language
2. เลือก "ภาษาไทย" หรือ "Thai"
3. ระบบจะแสดงทุกอินเทอร์เฟซเป็นภาษาไทย

### สำหรับนักพัฒนา

หลังจากติดตั้งแล้ว คุณสามารถใช้งานได้ทันที:

```typescript
import { useTranslation } from 'react-i18next';

function MyComponent() {
  const { t, i18n } = useTranslation();
  
  // เปลี่ยนเป็นภาษาไทย
  i18n.changeLanguage('th');
  
  return <div>{t('buttons.save')}</div>; // แสดง "บันทึก"
}
```

---

## 📊 คำอธิบายภาษา

| ภาษา | รหัส | สถานะ |
|------|------|--------|
| English | `en` | ภาษาหลัก |
| Deutsch | `de` | มีอยู่ |
| Español | `es` | มีอยู่ |
| Français | `fr` | มีอยู่ |
| Italiano | `it` | มีอยู่ |
| Nederlands | `nl` | มีอยู่ |
| Polski | `pl` | มีอยู่ |
| Português | `pt` | มีอยู่ |
| Русский | `ru` | มีอยู่ |
| Svenska | `sv` | มีอยู่ |
| **ภาษาไทย** | `th` | ✅ มีใหม่! |

---

## 🙏 ข้อแนะนำ

- การแปลนี้ทำขึ้นเพื่อให้คนไทยใช้งาน MediKeep ได้ง่ายขึ้น
- คำศัพท์ทางการแพทย์ถูกแปลตามศัพท์บัญญัติทางการแพทย์ไทย
- หากพบข้อผิดพลาดหรือต้องการปรับปรุง กรุณาเปิด Issue

---

## 📜 สัญญาอนุญาต

แปลนี้อยู่ภายใต้ MIT License

---

## 🔗 ลิงก์ที่เกี่ยวข้อง

- [MediKeep Official](https://github.com/afairgiant/MediKeep)
- [MediKeep Wiki](https://github.com/afairgiant/MediKeep/wiki)
- [OpenClaw](https://github.com/openclaw/openclaw)

---

**แปลโดย:** มิว (Mew) - OpenClaw Assistant  
**สำหรับ:** โจ้ พัฒนากร  
**วันที่แปล:** 2 เมษายน 2569

---

*🇹🇭 Translation by Mew (OpenClaw Assistant) for Joe Phattanan*
