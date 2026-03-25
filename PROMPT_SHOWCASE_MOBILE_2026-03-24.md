# Prompt Showcase: Mobile Chatbot Excellence (2026-03-24)

## Project Understanding (ก่อนลงลึกเทคนิค)
Repository นี้มีเป้าหมายเป็นคลังรวม **System Prompt คุณภาพสูง** ที่ช่วยให้ AI เข้าใจโจทย์ได้ตรง, สื่อสารชัด, และนำไปปฏิบัติได้จริงในหลายบริบทผู้ใช้.

โครงสร้างหลัก:
- `core-frameworks/` = หลักคิด/มาตรฐาน
- `role-based-prompts/` = prompt ใช้งานจริง
- `sets/` = ชุด prompt ที่หยิบใช้ได้ทันที
- `xml-templates/` = รูปแบบ metadata เพื่อแยกข้อมูลกับคำสั่งให้ชัด

## เทคนิคการเขียน Prompt ที่ "ใช้งานบนมือถือ" ได้ดี
1. **Understanding First**: สรุปภาพรวมก่อน (TL;DR) แล้วค่อยลงวิธีทำ
2. **Progressive Depth**: ระดับพื้นฐาน -> ระดับเทคนิค
3. **High Scanability**: ย่อหน้า 1-3 บรรทัด, bullet ชัด, มีหัวข้อ
4. **Evidence + Decision**: มีเหตุผลรองรับและทางเลือกพร้อม tradeoff
5. **Action Closure**: ปิดท้ายด้วย next step ที่ทำได้ทันที

## Added Result Links
- [Universal Mobile Chatbot (Explanation-First)](role-based-prompts/Universal%20Mobile%20Chatbot%20(%20Explanation-First%20).md)
- [Universal Mobile Chatbot (Precision Evidence Mode)](role-based-prompts/Universal%20Mobile%20Chatbot%20(%20Precision%20Evidence%20Mode%20).md)
- [Universal Mobile Chatbot Set](sets/SET_Universal_Mobile_Chatbot.md)

## Outcome Expectation
เมื่อใช้ prompt ชุดนี้ ผู้ใช้จะเห็นคำตอบที่:
- เข้าใจง่ายก่อน (แม้ไม่ใช่สายเทคนิค)
- แม่นยำขึ้นเมื่อถามเชิงลึก
- เทียบผลข้ามโมเดลได้ง่ายเพราะโครงตอบคงที่
