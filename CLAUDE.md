# CLAUDE.md: วิชาตู้อบทารก (Infant Incubator)

ก่อนเริ่มงานทุกครั้ง อ่าน `STANDARDS.md` (มาตรฐานกลางของศูนย์ฯ) แล้วอ่าน `MEMORY.md` (สิ่งที่เจ้าของงานเคยสั่งแก้ในวิชานี้)
เมื่อเจ้าของงานสั่งแก้หรือตัดสินใจเรื่องใหม่ ให้จดลง `MEMORY.md` ถ้ากฎนั้นใช้กับทุกวิชา ให้เสนอย้ายเข้า `STANDARDS.md` ที่ medtechcenter
ระบบทั้งหมดดูได้ที่ `HANDOFF.md` ใน stdsk99/medtechcenter

## ⚠️ repo นี้มี Code.gs ต้นฉบับ 1 ใน 2 ชุด

`apps-script/Code.gs` ต้องเหมือนกับ `stdsk99/oxygen-concentrator/apps-script/Code.gs` ทุกตัวอักษร
ก่อนแก้ให้เทียบสองชุดก่อน แก้แล้วต้องอัปเดตทั้งสองที่ และห้ามสองแชทแก้พร้อมกัน

## วิชาใน repo นี้

| ที่อยู่ | วิชา | รหัสแอป | store | เลขที่ |
|---|---|---|---|---|
| `/` | วิชาช่าง: ซ่อมและบำรุงรักษาตู้อบทารก | `incubator` | `iit` | `IIT-` |
| `/clinical/` | วิชาคลินิก: การใช้ตู้อบทารกอย่างปลอดภัย | `incubator-clin` | `iic` | `IIC-` |
| `/3d/` | หน้า 3 มิติ | – | – | – |

## ขอบเขตเนื้อหา

- อ้างอิงหลักการของตู้อบลมร้อนหมุนเวียนตระกูล GE Giraffe Incubator · เน้นงานซ่อมและบำรุงรักษา
- ทดสอบประสิทธิภาพอุณหภูมิตาม IEC 60601-2-19 และความปลอดภัยไฟฟ้าตาม IEC 62353
- วิชาคลินิก: การรักษาอุณหภูมิกายของทารก โหมด Air/Skin ความชื้น O₂ alarm ไฟดับ การควบคุมการติดเชื้อ

## ไฟล์สำคัญ

- `data/` เนื้อหาวิชาช่าง · `clinical/data/` เนื้อหาวิชาคลินิก · `apps-script/Code.gs` หลังบ้าน (ชุดที่ 1)

## Token Efficiency & Development Rules

1. Search before reading. Use grep or targeted inspection instead of reading entire files.
2. For large or unfamiliar parts of the repo, delegate exploration to a subagent and return a concise summary.
3. Show diffs instead of repeating entire files.
4. Reuse established project decisions. Never ask for information already provided.
5. When switching tasks, suggest /compact or /clear.
6. Keep responses concise by default. Expand only when requested.
7. Never modify unrelated files or refactor outside the requested scope.
8. Before editing, inspect the existing implementation and reuse existing functions, APIs and data structures.
9. After editing, run relevant tests and report actual results. If no tests exist, say so and describe how to verify manually. Never claim success without checking.
10. For database or data-file changes, inspect the existing schema first. Never create duplicate tables, columns or fields.
11. Never overwrite data or run destructive operations without explicit approval. Show the command and a backup step first.
12. Discuss the plan first. Start implementing only after I reply "ทำได้".
    After "ทำได้", work on a new branch, open a Pull Request, and merge it yourself once checks pass. Then report what changed.
    Exception: a change to apps-script/Code.gs must be applied to both infant-incubator-trainer and oxygen-concentrator, and both PRs merged together.
13. Reply in Thai.
