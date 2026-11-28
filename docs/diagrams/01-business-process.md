# 01 — Business process (As-Is / To-Be)

Notice Desk คือเดโมกระดานประกาศที่ทำงานในเบราว์เซอร์: ผู้เยี่ยมชมเขียนประกาศ (Draft, Scheduled, Published) ค้นหา กรอง คัดลอก และลบ โดยข้อมูลเก็บใน localStorage เริ่มจากตัวอย่าง 3 รายการ สถานะเป็นเพียงป้ายกำกับ ไม่มีการตั้งเวลาหรือส่งจริง และ `/api/mcp` อ่านได้เฉพาะตัวอย่าง

Last reviewed: 2026-11-28 · commit `cb9e477`

## As-Is (จากโค้ดวันนี้)

```mermaid
flowchart LR
  PUSH["push to main"] --> CI["CI: shared Node workflow + security scan"]
  PUSH -. "no auto deploy: Git link names old repo [ต้องยืนยัน]" .-> VERCEL["Vercel project"]
  OWNER["owner runs Vercel CLI deploy, separate from CI"] --> VERCEL
  VERCEL --> SITE["live site"]
  SITE -. "live lags main until Git relink, 1bdb723 on 2026-10-23 [ต้องยืนยัน]" .-> PAGE["app/page.tsx client page, as in main"]
  PAGE --> LOAD{"localStorage announcements-v2 readable and valid?"}
  LOAD -->|"no, bad JSON or blocked"| SEED["3 sample notices"]
  LOAD -->|yes| LIST["saved notices via parseNotices, bad entries dropped"]
  SEED --> VIEW["search and state filter: filterNotices"]
  LIST --> VIEW
  VIEW --> ADD{"compose: headline and body filled?"}
  ADD -->|no| NOOP["list unchanged, nothing written"]
  ADD -->|yes| ADDN["addNotice: new notice first, empty desk becomes General, date only if Published"]
  ADDN --> WRITE["save board to localStorage"]
  VIEW --> RM["Remove, toast with Undo"]
  RM --> DEL["remove: latest saved board minus this notice"]
  DEL --> WRITE
  DEL --> UNDO["Undo in toast: restoreNotice puts it back before its old neighbour"]
  UNDO --> WRITE
  VIEW --> COPY["Copy as text via clipboard"]
  COPY -->|"clipboard unavailable"| CPMSG["message: copy not available"]
  WRITE --> TABS["storage event refreshes other tabs"]
  WRITE -->|"storage blocked or full"| MEM["kept in memory for this visit only"]
  SRV["server request error: instrumentation onRequestError"] -. "only if DSN set, same scrub" .-> SENTRY
  PAGE -. "error, only if NEXT_PUBLIC_SENTRY_DSN set" .-> SENTRY["Sentry, errors only: beforeSend drops request, user, breadcrumbs, extra, stack vars and URL queries"]
  MCPCALL["MCP client POST /api/mcp"] --> MCP{"method"}
  MCP -->|"initialize"| INIT["protocol info only"]
  MCP -->|"tools/list"| SCHEMA["tool schemas only"]
  MCP -->|"tools/call list_notices or get_notice"| TOOLS["reads the 3 samples"]
  MCP -->|"unknown tool or status, unknown method, bad JSON"| RPCERR["JSON-RPC error, HTTP 400"]
```

Sources: `app/page.tsx`, `lib/announcements.ts`, `lib/use-stored-state.ts`, `app/api/mcp/route.ts`, `lib/sentry.ts`, `PRODUCT.md`

ข้อเท็จจริงสำคัญจากโค้ด:

- สถานะ Draft/Scheduled/Published เป็นป้ายกำกับ: ไม่มีการตั้งเวลา เผยแพร่ หรืออีเมล (`PRODUCT.md`)
- เปิดหลายแท็บพร้อมกันอาจเสียการบันทึกหนึ่งครั้ง และ Undo อาจวางผิดตำแหน่ง: บันทึกเป็น known limit แล้ว ระบุว่า app frozen ไม่แก้ (`PRODUCT.md` §Known limits)
- ข้อยกเว้นของ "อยู่ในเบราว์เซอร์เท่านั้น": ถ้าตั้ง `NEXT_PUBLIC_SENTRY_DSN` รายงานข้อผิดพลาดที่ผ่าน `scrubEvent` ใน `lib/sentry.ts` จะถูกส่งไป Sentry; ไม่ส่ง tracing หรือ replay

## To-Be

ไม่มี To-Be ที่เขียนไว้ สำหรับกระบวนการของแอป (`PRODUCT.md` ระบุเฉพาะสิ่งที่ไม่ทำ และเป้าหมาย deploy ผ่าน Vercel Git ซึ่งอยู่ในตาราง Gap)

## Gap

| ID | As-Is → To-Be | Status | Owner | Evidence |
|---|---|---|---|---|
| G1 | push ไป main ไม่ deploy (Vercel link ชี้ repo เดิม deploy ด้วย CLI) → Vercel Git เชื่อม repo นี้ push แล้ว deploy | decide | owner | `PRODUCT.md` §Live URL and deploy state (owner action D9, เขียนไว้ 2026-10-23) |
| G2 | ไม่มี To-Be ของกระบวนการ (ฟีเจอร์ใหม่ เช่น เก็บข้อมูลฝั่ง server) → owner กำหนดหรือยืนยันว่าคงเป็นเดโมในเบราว์เซอร์ | decide | owner | ไม่มีใน `PRODUCT.md` ส่วน What does not work |

## Open questions

- สถานะ Vercel Git link ปัจจุบัน [ต้องยืนยัน]: `PRODUCT.md` เขียนไว้ 2026-10-23 ว่า push ไป main ไม่ deploy; ตรวจที่ Vercel ก่อนเชื่อว่ายังเป็นจริง
- ข้อจำกัดข้ามแท็บที่บันทึกไว้ใน `PRODUCT.md` §Known limits ยังไม่มี To-Be ว่าจะแก้หรือไม่
