---
name: up-reg
description: Use when helping with University of Phayao (มหาวิทยาลัยพะเยา) registration system tasks. Retrieves schedules, registration, academic calendar, exam info, and related university services.
version: 1.0.0
author: Hermes Agent
license: MIT
platforms: [windows, linux, macos]
metadata:
  hermes:
    tags: [university, registration, education, thailand, up]
    related_skills: [maps]
---

# University of Phayao Registration System (ระบบลงทะเบียน มอพะเยา)

## Overview

This skill provides quick access to the University of Phayao's educational service system at https://reg.up.ac.th/ - a comprehensive portal for students and staff to manage academic tasks.

**Base URL:** https://reg.up.ac.th

## When to Use

- Student asks about course registration (ลงทะเบียนเรียน)
- Checking class schedules (ตารางเรียน/ตารางสอบ)
- Academic calendar inquiries (ปฏิทินการศึกษา)
- Exam information (ข้อมูลการสอบ)
- Fee payment (ค่าธรรมเนียม)
- Dormitory information (หอพัก)
- Finding classrooms (ห้องเรียน)
- University contact information
- Related UP services (admission, coop, thesis, etc.)

## Quick Reference: Main Service URLs

### Registration & Classes

| Service | URL | Description |
|---------|-----|-------------|
| ลงทะเบียนเรียน | https://reg.up.ac.th/app/registration | ระบบลงทะเบียนหลัก |
| ข้อมูลวิชาเรียน | https://reg.up.ac.th/app/class_info | ค้นหาข้อมูลรายวิชา |
| ห้องเรียน | https://reg.up.ac.th/app/class_room | ค้นหาห้องเรียน/อาคาร |
| ตารางสอน | https://reg.up.ac.th/app/class_time_instructor | ตารางสอนอาจารย์ |

### Announcements

| Service | URL | Description |
|---------|-----|-------------|
| ปฏิทินการศึกษา | https://reg.up.ac.th/announce/calendaracademic | วันเปิด-ปิดภาคเรียน |
| ตารางเรียน | https://reg.up.ac.th/announce/classschedule | ตารางเรียนทั้งหมด |
| ข้อมูลสอบ | https://reg.up.ac.th/announce/exam | ข้อมูลการสอบ |
| ตารางสอบ | https://reg.up.ac.th/announce/examschedule | ตารางสอบ |
| ค่าธรรมเนียม | https://reg.up.ac.th/announce/fee | ค่าธรรมเนียมการศึกษา |

### Other Services

| Service | URL | Description |
|---------|-----|-------------|
| หอพัก | https://reg.up.ac.th/app/dormitory | ข้อมูลหอพักนักศึกษา |
| ศูนย์ช่วยเหลือ | https://reg.up.ac.th/app/helpdesk | แจ้งปัญหา/ขอความช่วยเหลือ |
| ติดต่อเรา | https://reg.up.ac.th/contact | ข้อมูลติดต่อ |
| FAQ | https://reg.up.ac.th/faq | คำถามที่พบบ่อย |

### Manuals & Documents

| Service | URL | Description |
|---------|-----|-------------|
| คู่มือระบบ | https://reg.up.ac.th/content/all/manual-system | คู่มือการใช้งานระบบ |
| คู่มือบริการ | https://reg.up.ac.th/content/all/manual-service | คู่มือบริการต่างๆ |

### Related UP Services (External)

| Service | URL | Description |
|---------|-----|-------------|
| ระบบรับสมัคร | https://admission.up.ac.th | รับสมัครนักศึกษาใหม่ |
| สหกิจศึกษา | https://coop.up.ac.th | ฝึกงานในสถานประกอบการ |
| ฝ่ายวิชาการ | https://does.up.ac.th | ข้อมูลหลักสูตร/อาจารย์ |
| บัณฑิตวิทยาลัย | https://grad.up.ac.th | ระบบบัณฑิตวิทยาลัย |
| วิทยานิพนธ์ | https://ithesis.up.ac.th | ยืนยันความถูกต้องวิทยานิพนธ์ |
| ประกันคุณภาพ | https://qa.up.ac.th | ระบบประกันคุณภาพ |
| มคอ. | https://tqf.up.ac.th | มาตรฐานการศึกษา/มคอ.3,5,7 |
| เว็บมหาวิทยาลัย | https://up.ac.th | เว็บหลัก ม.พะเยา |
| เว็บหลัก | https://www.up.ac.th | เว็บหลัก (สำรอง) |

## Common User Scenarios

### 1. ลงทะเบียนเรียน (Course Registration)
```
1. เปิด https://reg.up.ac.th/app/registration
2. Login ด้วย Student ID และ Password
3. เลือกภาคการศึกษาที่ต้องการ
4. ค้นหารายวิชาที่ต้องการลง
5. เพิ่มรายวิชาลงตะกร้า
6. ยืนยันการลงทะเบียน
```

### 2. ตรวจสอบตารางเรียน (Check Class Schedule)
```
1. เปิด https://reg.up.ac.th/announce/classschedule
2. เลือกภาคการศึกษา
3. เลือกคณะ/สาขา
4. ดาวน์โหลดหรือดูออนไลน์
```

### 3. ดูปฏิทินการศึกษา (Academic Calendar)
```
1. เปิด https://reg.up.ac.th/announce/calendaracademic
2. ดูวันเปิด-ปิดภาคเรียน
3. ดูวันลงทะเบียน
4. ดูวันสอบ midterm/final
```

### 4. ขอความช่วยเหลือ (Helpdesk)
```
1. เปิด https://reg.up.ac.th/app/helpdesk
2. Login ด้วย Account Office 365
3. เลือกประเภทปัญหา
4. กรอกรายละเอียดปัญหา
5. ส่งคำขอและติดตามสถานะ
```

## Important Notes

1. **Login Required** - Most services require student/staff login
2. **Browser Compatibility** - แนะนำใช้ Chrome, Firefox, หรือ Edge
3. **Office 365 Account** - ใช้ account ของมหาวิทยาลัย (@up.ac.th)
4. **Registration Period** - ระวังวันเปิด-ปิดระบบลงทะเบียน
5. **Payment Deadline** - ตรวจสอบกำหนดชำระค่าธรรมเนียม

## Fetching Information via Browser

Some content on reg.up.ac.th is loaded dynamically via JavaScript. Use browser navigation to access:

```bash
# เปิดด้วย browser tool
browser_navigate("https://reg.up.ac.th/announce/calendaracademic")
```

## Common Issues & Solutions

| ปัญหา | วิธีแก้ |
|-------|--------|
| Login ไม่ได้ | ใช้ Office 365 account (@up.ac.th) |
| ลงทะเบียนไม่ได้ | ตรวจสอบวันเปิดระบบ |
| ลืม Password | ติดต่อ Helpdesk หรือ IT |
| ห้องเรียนเต็ม | ติดต่ออาจารย์ผู้สอน |

## Quick Commands for Hermes

When user asks about UP registration, respond with relevant URL:

- "ลงทะเบียนเรียน" → https://reg.up.ac.th/app/registration
- "ตารางเรียน" → https://reg.up.ac.th/announce/classschedule
- "ตารางสอบ" → https://reg.up.ac.th/announce/examschedule
- "ปฏิทิน" → https://reg.up.ac.th/announce/calendaracademic
- "ค่าธรรมเนียม" → https://reg.up.ac.th/announce/fee
- "หอพัก" → https://reg.up.ac.th/app/dormitory
- "ติดต่อ" → https://reg.up.ac.th/contact

## Verification Checklist

- [ ] Confirm user is affiliated with University of Phayao
- [ ] Identify specific service needed
- [ ] Provide correct URL
- [ ] Mention if login is required
- [ ] Include relevant deadlines if known