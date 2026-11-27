# 01 — Business process (As-Is / To-Be)

popular-pages คือกระดานเส้นทางยอดนิยมที่ใช้ตัวเลขตัวอย่างสี่เส้นทางของ portfolio ในสามหน้าต่าง (24H/7D/30D) ผู้ใช้คือผู้เยี่ยมชม portfolio ไม่มีการเก็บ page view จริง ไม่มี storage

Last reviewed: 2026-11-28 · commit `a3b11fa`

## As-Is (จากโค้ดวันนี้)

```mermaid
flowchart LR
  V["Visitor opens the board: starts on 7D"] --> SAM["SAMPLES[range] from lib/popular-pages.ts, hard-coded"]
  V -.->|"optional"| WIN["switch window 24H, 7D or 30D"] -.-> SAM
  SAM --> RANK["rankRoutes: busiest first"]
  RANK --> SUM["total visits, top route, its share, bar widths"]
  SUM --> VIEW["board shows movement per route; Selected page (top route at first) shows status"]
  VIEW -.->|"pick a row"| PICK["Selected page updates to that route"]
  AG["Caller POST /api/mcp"] --> MCP["JSON-RPC: get_board, get_route over the same sample, sample true"]
  MCP -->|"unknown tool or method"| ERR["JSON-RPC error"]
  ERRS["Browser or server error"] --> SEN["Sentry, errors only, only when NEXT_PUBLIC_SENTRY_DSN is set"]
  DEV["Push to main"] --> CI["CI: shared ci-node + security workflows"]
  OWN["Owner runs Vercel CLI deploy; Git link names the old repo, so a push does not deploy [ต้องยืนยัน: state from PRODUCT.md]"] --> LIVE["Live site, can lag main"]
```

Sources: `components/popular-board.tsx`, `lib/popular-pages.ts`, `app/api/mcp/route.ts`, `lib/sentry.ts`, `next.config.ts`, `.github/workflows/ci.yml`, `README.md`, `PRODUCT.md`

ข้อเท็จจริงจากโค้ด: เฉพาะข้อมูลตัวอย่างต้นทาง (`SAMPLES`) ที่เขียนตายตัวในโค้ด ส่วนยอดรวม สัดส่วน และความกว้างแท่งคำนวณจากชุดนั้นเมื่อเปลี่ยนช่วงเวลา ไม่มีการเก็บ page view; `/more-projects` เป็น 308 ไป `https://bookchaowalit.com/`

## To-Be (PRODUCT.md §Live URL and deploy state)

```mermaid
flowchart LR
  DEV["Push to main"] --> CI["CI: shared ci-node + security workflows"]
  DEV --> VG["Vercel Git deploy on push to main"] --> LIVE["Live site"]
```

ส่วนกระบวนการของแอป (หน้าเว็บและ `/api/mcp`): ไม่มี To-Be ที่เขียนไว้

Sources: `PRODUCT.md`

## Gap

| ID | As-Is → To-Be | Status | Owner | Evidence |
|---|---|---|---|---|
| G1 | Vercel deploy ด้วย CLI เท่านั้น (Git link ชี้ repo เก่า) ทำให้ push ไป main ไม่ deploy และ live ช้ากว่า main → Vercel Git deploy ทุกครั้งที่ push ไป main | blocked | owner | `PRODUCT.md` §Live URL and deploy state (owner action D9) |
| G2 | ไม่มี To-Be ของกระบวนการแอป (เช่น ต่อแหล่ง analytics จริง) → owner กำหนดหรือยืนยันว่าคงเป็นตัวอย่าง | decide | owner | `PRODUCT.md` §What does not work |

## Open questions

- สถานะ deploy ตรวจจาก `PRODUCT.md` (2026-10-23) ไม่ได้ตรวจกับ Vercel [ต้องยืนยัน]
