# Thai Editorial & Intent Guide (คู่มือความแม่นภาษาไทยสำหรับ Diagram Design)

Load this reference whenever the user writes in Thai or asks for Thai labels. It pairs with [`style-guide.md#thai-labels`](style-guide.md#thai-labels) so diagrams understand Thai intent accurately, sound natural to Thai readers, and render without clipped tone marks or broken line wraps.

---

## 1. Thai Intent → Visual Type Router (จับคู่คำสั่งภาษาไทยกับ 54 รูปแบบ)

When a user asks in Thai without naming an English diagram type, map their intent directly to the right visual type:

| คำสั่ง / เจตนาภาษาไทยที่พบบ่อย | Visual Type ที่ควรเลือก | หมายเหตุการใช้งาน |
|---|---|---|
| แผนผังระบบ / โครงสร้างระบบ / สถาปัตยกรรมแอป / สถาปัตยกรรม AI Agent | **Architecture** | แสดงองค์ประกอบหลักและเส้นเชื่อม (ไม่เกิน 9 โหนด) |
| เปรียบเทียบระบบก่อน–หลัง / แผนย้ายระบบ / อัปเกรดสถาปัตยกรรม | **Architecture delta** | แสดง Before / After พร้อมตาราง Changes |
| โฟลว์ชาร์ต / ผังงาน / เงื่อนไขตัดสินใจ / ขั้นตอนมีทางแยก | **Flowchart** | ใช้ป้ายเส้นเป็นคำไทยสั้น เช่น `ผ่าน` / `ไม่ผ่าน` |
| ขั้นตอน 1–2–3 / วิธีใช้งานทีละขั้น / คู่มือสรุปสั้น | **Steps** | เหมาะกับขั้นตอนเรียงลำดับที่ไม่มีทางแยกซับซ้อน |
| ลำดับการคุยกันระหว่างระบบ / ขั้นตอนเรียก API / ล็อกอิน Auth / Webhook | **Sequence** | แสดงเส้นเวลาและการส่งข้อมูลไป-กลับระหว่างตัวละคร |
| สถานะออเดอร์ / สถานะงาน / วงจรชีวิต (รอดำเนินการ → กำลังทำ → เสร็จ) | **State machine** | ใช้เมื่อมีสถานะและเงื่อนไขเปลี่ยนสถานะชัดเจน |
| แบ่งหน้าที่ตามทีม / งานข้ามแผนก / ใครรับไม้ต่อจากใคร | **Swimlane** | แยกเลนตามแผนกหรือบทบาท เช่น ลูกค้า / เซลส์ / ระบบ |
| เส้นทางลูกค้า / ประสบการณ์ผู้ใช้ / จุดเจ็บปวดลูกค้า | **User journey** | แสดงขั้นตอน + ความรู้สึก/pain point |
| หน้าบ้าน vs หลังบ้าน / บริการลูกค้ากับระบบหลังร้าน | **Service blueprint** | มีเส้นแบ่ง Line of Visibility ระหว่างหน้าบ้านกับหลังบ้าน |
| ฟันเนลการขาย / กรวยคอนเวอร์ชัน / ลำดับชั้นความสำคัญ | **Pyramid / funnel** | แสดงอัตราการลดหลั่นหรือโครงสร้างพีระมิด |
| เมทริกซ์ 2x2 / จัดลำดับความสำคัญ / Impact vs Effort / วางตำแหน่งแบรนด์ | **Quadrant** | แกน X/Y ชัดเจน ป้ายมุมทั้ง 4 ช่องกระชับ |
| เรดาร์ชาร์ต / เปรียบเทียบคะแนนหลายมิติ | **Radar / Spider** | เปรียบเทียบ 2–3 ตัวเลือกใน 3–5 เกณฑ์ |
| ไทม์ไลน์ / โรดแมป / แผนงานรายเดือน / ประวัติเหตุการณ์ | **Timeline** | เหมาะกับหมุดหมายตามเวลา |
| แผนงานโครงการ / ตารางเวลาโปรเจกต์ที่มีช่วงทับซ้อน | **Gantt** | เหมาะกับงานหลายเฟสที่มีระยะเวลาเริ่ม–จบ |
| ผังองค์กร / โครงสร้างทีม / การส่งต่องานของทีม AI Agent | **Org chart** | แสดงลำดับการบังคับบัญชาหรือการกระจายงาน |
| แผนผังก้างปลา / วิเคราะห์สาเหตุรากเหง้า (Root Cause) | **Fishbone** | จัดกลุ่มสาเหตุของปัญหาหลัก |
| ผังฐานข้อมูล / โครงสร้างตาราง SQL / ความสัมพันธ์ข้อมูล | **ER / data model** หรือ **Database schema** | คงชื่อคอลัมน์/ชนิดข้อมูลเป็นภาษาอังกฤษ `Geist Mono` |
| กระแสข้อมูล / ไปป์ไลน์ข้อมูล / ใครดึงข้อมูลไปใช้ต่อ | **Data flow** หรือ **Sankey** | ใช้ Sankey เมื่อต้องการสื่อสัดส่วนปริมาณที่แตก/รวม |
| วงจรการเติบโต / ฟลายวีล / ลูปป้อนกลับ | **Loop** | เหมาะกับวงจรที่ขั้นสุดท้ายกลับมาเสริมขั้นแรก |
| เอกสารและขั้นตอนราชการ / งานเอกสารหลายฝ่าย | **Procedure chart** | เหมาะกับขั้นตอนที่เน้นผู้รับผิดชอบและเอกสาร |
| โครงสร้างชั้นเทคโนโลยี / Tech Stack แบ่งเป็นเลเยอร์ | **Layer stack** | แสดงชั้นบนลงล่าง เช่น UI → API → Data → Infra |
| งานค้าง / บอร์ดคัมบัง / จุดคอขวดของทีม | **Kanban** | แสดงคอลัมน์สถานะพร้อม WIP limit |

---

## 2. Thai Copywriting & Terminology Rules (กติกาภาษาไทยในไดอะแกรม)

1. **Natural Thai–English hybrid (ไทย-อังกฤษที่เป็นธรรมชาติ):**
   - Keep widely used tech/business terms in English: `API`, `Webhook`, `Database`, `Cache`, `RAG`, `LLM`, `CRM`, `Payment Gateway`, `OAuth`, `JWT`, `CDN`, `Dashboard`.
   - Use natural Thai for actions, roles, and outcomes: `รับคำขอ`, `ตรวจสิทธิ์`, `ดึงข้อมูล`, `ส่งแจ้งเตือน`, `หน้าบ้านลูกค้า`, `ทีมซัพพอร์ต`.
   - Avoid stiff literal translations (e.g., use `ตรวจสอบสิทธิ์` or `Auth Service` instead of `บริการรับรองความถูกต้องของตัวตน`).
2. **Concise node labels (กระชับ อ่านจบในแวบเดียว):**
   - Node title: **2–4 Thai words** (max ~18–22 base characters) so it fits cleanly at `12px–13px` without crowding.
   - Move technical details (endpoints, ports, model names, latency) to the Latin `Geist Mono` sublabel underneath.
3. **Thai word-boundary wrapping (ตัดบรรทัดตรงขอบคำเท่านั้น):**
   - Thai has no spaces between words. When splitting a long Thai label into two `<tspan>` lines, break ONLY between complete Thai words/phrases (e.g., `ระบบตรวจจับ` / `ข้อความซ้ำ`, NEVER `ระบบตรวจ` / `จับข้อความซ้ำ`).
4. **Respond & confirm in Thai:**
   - When the user prompts in Thai, state the pre-draw plan (chosen visual type, size preset, key nodes, and assumptions) in concise, natural Thai.
   - Keep the HTML `<html lang="th">` attribute when the diagram title and labels are primarily Thai.

---

## 3. Thai Prompt Templates (ตัวอย่างคำสั่งภาษาไทยพร้อมใช้)

- **สถาปัตยกรรมระบบ:** *"ช่วยวาดแผนผังระบบ AI Chatbot ตอบแชทลูกค้า มี LINE OA, Webhook, AI Agent, ฐานข้อมูลสินค้า และระบบแจ้งเตือนแอดมิน ขอโทนสะอาดอ่านง่าย"*
- **เปรียบเทียบก่อน–หลัง:** *"วาดแผนผังเปรียบเทียบก่อน–หลังการย้ายระบบ จาก Monolith เป็น Microservices + Redis Cache แสดงจุดที่เปลี่ยนชัดเจน"*
- **เมทริกซ์จัดลำดับ:** *"ทำ Quadrant 2x2 จัดลำดับโปรเจกต์ไตรมาสนี้ แยกแกน Impact กับ Effort ใส่ 6 โปรเจกต์"*
- **เส้นทางลูกค้า + หลังบ้าน:** *"วาด Service Blueprint ขั้นตอนลูกค้าซื้อคอร์สออนไลน์ ตั้งแต่เห็นโพสต์ ทักแชท โอนเงิน จนเข้าห้องเรียน แยกหน้าบ้านกับระบบหลังบ้าน"*
- **ดึงสีแบรนด์:** *"Onboard diagram-design ให้เข้ากับเว็บ https://yourbrand.com แล้ววาดแผนผังภาพรวมบริการของเราเป็นภาษาไทย"*
- **วาดใหม่จาก Mermaid:** *"เอาโค้ด Mermaid นี้มาวาดใหม่ด้วย diagram-design เป็นภาษาไทยให้สวยระดับนิตยสารหน่อย"*
