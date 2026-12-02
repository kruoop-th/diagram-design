---
name: diagram-design
description: สกิลสำหรับ AI Agent ออกแบบและวาดไดอะแกรมระดับงานบรรณาธิการ (Editorial Diagram) 54 รูปแบบเป็นไฟล์ HTML + SVG เดียวจบ — เวอร์ชัน Fork อัปเกรดความแม่นภาษาไทย (ฟอนต์ Noto Sans/Serif Thai ในเทมเพลต, กติกาคำนวณความกว้างและกันวรรณยุกต์โดนตัด, และตารางจับคู่คำสั่งภาษาไทยครบ 54 แบบ) โดยทีม BoomBigNose / Kruoop จากต้นทาง cathrynlavery/diagram-design
---

# Diagram Design — เวอร์ชันอัปเกรดความแม่นภาษาไทย (Kruoop TH Fork)

สกิลสำหรับ AI Coding Agent ที่เปลี่ยนคำสั่งภาษาไทยให้กลายเป็นไดอะแกรมสวยสะอาดตาระดับงานบรรณาธิการ (**Editorial Diagrams**) รองรับถึง **54 รูปแบบ** ออกมาเป็นไฟล์เดียวจบ (`HTML + inline SVG`) ไม่มีเงาเลอะเทอะ ไม่มีเลย์เอาต์แข็ง ๆ แบบ Mermaid

> **เครดิตต้นทาง (Upstream Attribution):**
> พัฒนาต้นทางโดย **Cathryn Lavery (LittleMight)** ที่ [cathrynlavery/diagram-design](https://github.com/cathrynlavery/diagram-design) · สัญญาอนุญาต **MIT License**
> เวอร์ชันนี้เป็น **Thai-Enhanced Fork** โดยทีม **BoomBigNose / Kruoop** ([kruoop.com/skills](https://kruoop.com/skills)) ที่ [kruoop-th/diagram-design](https://github.com/kruoop-th/diagram-design)

---

## สิ่งที่อัปเกรดเพิ่มเติมในเวอร์ชันภาษาไทยนี้

ต้นฉบับรองรับเฉพาะภาษาอังกฤษ เกาหลี จีนตัวเต็ม และซีริลลิก เมื่อสั่งวาดภาษาไทยมักเจอปัญหาฟอนต์เพี้ยน สระ/วรรณยุกต์โดนตัด หรือกล่องข้อความล้น เวอร์ชัน Fork นี้จึงอัปเกรดระดับโครงสร้างสกิลและเทมเพลตให้แม่นภาษาไทยมากขึ้น:

1. **ฝังฟอนต์ไทยในเทมเพลตหลักทั้ง 4 ชุด** (`template.html`, `template-dark.html`, `template-full.html`, `template-motion.html`) — เพิ่ม `Noto Sans Thai` และ `Noto Serif Thai` ใน Google Fonts และ CSS stack พร้อมใช้งานทันทีทั้งโหมดสว่าง โหมดมืด และโหมดแอนิเมชัน
2. **กติกา Typography ภาษาไทยโดยเฉพาะ** (`skills/diagram-design/references/style-guide.md#thai-labels`) — กำหนดขนาดขั้นต่ำ `12px`, ปิด `letter-spacing` ที่ทำให้สระ/วรรณยุกต์ลอยหลุด, คำนวณความกว้างอักขระไทยโดยไม่นับสระบน-ล่าง/วรรณยุกต์ซ้อน (`Mn` = 0em), และเพิ่มความสูงกล่อง/mask อย่างน้อย `20px` กันวรรณยุกต์ซ้อนโดนตัด
3. **คู่มือเข้าใจคำสั่งภาษาไทยครบ 54 รูปแบบ** (`skills/diagram-design/references/thai-guide.md`) — ตารางจับคู่คำสั่งภาษาไทยที่คนใช้จริง (เช่น *"แผนผังระบบ"*, *"ฟันเนลการขาย"*, *"เส้นทางลูกค้า"*, *"เมทริกซ์ 2x2"*, *"หน้าบ้าน vs หลังบ้าน"*) เข้ากับชนิดไดอะแกรมที่แม่นยำ พร้อมกติกาใช้คำทับศัพท์เทคนิคไทย–อังกฤษอย่างเป็นธรรมชาติและตัดบรรทัดตรงขอบคำ

---

## จุดเด่นของสกิลนี้

- **รองรับ 54 รูปแบบไดอะแกรม** — Architecture, Architecture Delta, Flowchart, Sequence, State Machine, ER / Database Schema, Quadrant, Pyramid/Funnel, Sankey, Radar, Timeline, Gantt, Swimlane, Service Blueprint, User Journey, Fishbone, Wardley Map, Procedure Chart ฯลฯ
- **ดีไซน์สะอาดระดับนิตยสาร** — ยึดกริด 4px เส้นบาง 1px ไม่มีเงา ใช้สีเน้น (`accent`) เฉพาะจุดโฟกัส 1–2 จุด
- **ดูดสีและฟอนต์จากเว็บแบรนด์ได้ทันที** — บอก URL เว็บไซต์ ระบบจะปรับพาเลตต์สีให้ตรงแบรนด์ทุกไดอะแกรมต่อจากนั้น
- **นำเข้าไฟล์เดิมมาวาดใหม่ได้** — รองรับ **Mermaid, draw.io, Excalidraw และ PlantUML**
- **ส่งออกได้หลายฟอร์แมต** — ได้ไฟล์ `.html` ดับเบิลคลิกเปิดดูได้ทันที และส่งออกเป็น **SVG, PNG หรือ PDF** ได้
- **ฟรี 100% ไม่ต้องใช้ API Key เพิ่ม** — ใช้ร่วมกับ AI Agent ที่คุณใช้อยู่ได้เลย

---

## รองรับ AI Agent ใดบ้าง

ใช้งานได้กับทุกเครื่องมือที่รองรับมาตรฐาน **Agent Skills** ได้แก่ **Claude Code**, **Claude Desktop**, **Cursor**, **Codex**, **GitHub Copilot**, **Gemini CLI**, **Cline**, **Windsurf**, **Qoder**, **Factory Droid**, **Pi** และ **Amp**

---

## วิธีติดตั้ง

### 1. ติดตั้งผ่าน `skills` CLI (แนะนำ — ได้เวอร์ชันอัปเกรดภาษาไทยทันที)

```bash
npx skills add kruoop-th/diagram-design
```

*(หรือติดตั้งจากคลังต้นทางภาษาอังกฤษ: `npx skills add cathrynlavery/diagram-design`)*

### 2. ติดตั้งบน Claude Code (Plugin Marketplace)

```text
/plugin marketplace add kruoop-th/diagram-design
/plugin install diagram-design@diagram-design
```

### 3. ติดตั้งบน Codex / GitHub Copilot

```bash
codex plugin marketplace add kruoop-th/diagram-design
codex plugin add diagram-design@diagram-design
```

### 4. ติดตั้งบน Claude Desktop

สร้างไฟล์ ZIP สำหรับอัปโหลดที่ **Customize → Skills → Upload a skill**:

```bash
python3 scripts/build-claude-skill-zip.py
```

จะได้ไฟล์ `dist/diagram-design-claude-skill.zip` พร้อมอัปโหลดทันที

---

## ตัวอย่างคำสั่งใช้งานภาษาไทย

- *"ช่วยวาดแผนผังระบบ AI Chatbot ตอบแชทลูกค้า มี LINE OA, Webhook, AI Agent, ฐานข้อมูลสินค้า และระบบแจ้งเตือนแอดมิน ขอโทนสะอาดอ่านง่าย"*
- *"ทำ Quadrant 2x2 จัดลำดับโปรเจกต์ไตรมาสนี้ แยกแกน Impact กับ Effort"*
- *"วาด Service Blueprint ขั้นตอนลูกค้าซื้อคอร์สออนไลน์ แยกหน้าบ้านกับระบบหลังบ้าน"*
- *"Onboard diagram-design ให้เข้ากับเว็บ https://yourbrand.com แล้ววาดแผนผังภาพรวมบริการของเราเป็นภาษาไทย"*
- *"เอาโค้ด Mermaid นี้มาวาดใหม่ด้วย diagram-design เป็นภาษาไทยให้สวยระดับนิตยสาร"*

---

## ข้อควรทราบ

- คุณภาพการจัดวางขึ้นอยู่กับโมเดล AI ที่ใช้งาน และคำสั่งเดิมอาจจัดวางต่างกันเล็กน้อยในแต่ละรอบ
- อ่านคู่มือสกิลหลักได้ที่ [skills/diagram-design/SKILL.md](./skills/diagram-design/SKILL.md), กติกาฟอนต์ไทยที่ [skills/diagram-design/references/style-guide.md](./skills/diagram-design/references/style-guide.md#thai-labels) และคู่มือจับคู่คำสั่งภาษาไทยที่ [skills/diagram-design/references/thai-guide.md](./skills/diagram-design/references/thai-guide.md)
