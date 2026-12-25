# Ayandeh.ai OS — Complete Modules & Architecture Guide

This document details every module inside the **Ayandeh.ai** platform and how they connect together into a zero-friction AI learning & collaboration operating system.

---

## 1. Dot-Matrix Windows 11 Desktop Shell
- **100% Authentic Windows UX:** Bottom-docked `48px` taskbar, centered Start Menu with live search and top ranked members, multi-window chrome (`Minimize / Maximize-Restore / Close`), maximize-hover Snap Layouts (`50/50`, `65/35`, 3-column, quad), 8-edge resizing, GPU-accelerated `translate3d` dragging, and desktop marquee selection.
- **Minimalist Design System:** Dual **Dark Matte** (`#0B0B0D`–`#222227`) and **Light Architectural** (`#F5F5F3`–`#FFFFFF`) surfaces, `1px` hairlines, pure CSS dot-matrix wallpaper, controlled `#D71921` Nothing-inspired focus/live accents, and a bespoke pixel-snapped `1.5px` SVG icon pack.
- **Full Bilingual Engine:** Instant 1-click switching between **Persian (RTL, `Vazirmatn` + true Jalali calendar)** and **English (LTR, `Inter` + Gregorian calendar)**, paired with `Doto` dot-matrix display numerals and `JetBrains Mono` technical readouts.

---

## 2. Academy Hub, Ticket Commerce & 5-Tab Course Studio
- **Auto-Filled Enrollment Wizard:** Clicking any published course pre-fills the student's name, email, phone, and Telegram straight from their account profile.
- **Real-Time Ticket Discounts (`0%–100%`):** Supports global or course-specific voucher codes with usage caps and expiry checks. Any `100%` scholarship ticket automatically bypasses payment and activates enrollment immediately.
- **Card-to-Card Receipt Workflow:** Displays formatted bank card digits (1-click copy), card holder, bank name, IBAN, and final discounted tuition alongside a drag-and-drop receipt screenshot uploader.
- **5-Tab Instructor & Mentor Studio:**
  1. **Enrollments & Receipts:** Lightbox receipt preview, 1-click Approve/Reject, and Dedicated Mentor assignment per student.
  2. **Files & Videos:** Upload PDFs, decks, videos, or Aparat links directly into a course — automatically synced to every enrolled student's Desktop Folders.
  3. **Assignments & Grading:** Publish homework with attachments, collect student file/text submissions, grade with feedback, and award leaderboard bonus points.
  4. **Teamwork Groups:** Form cohort project teams with assigned mentors — automatically creating dedicated real-time Team Chat channels.
  5. **Tickets, Schedule & Card Settings:** Configure session timetables (synced to Google Meet), bank card overrides, and discount codes.

---

## 3. Real-Time Mail & Collaboration Hub (`/ws/chat`)
- **Categorized 3-Pane Workspace:** Automatically organizes channels into **Course Groups**, **Teamwork Groups**, and **Instructor & Dedicated Mentor Direct Chats**.
- **Built for Active Teamwork:** Bounded per-socket WebSocket queues prevent slow connections from stalling the room; supports typing indicators, live unread badges on the desktop/taskbar, inline image/diagram attachments, downloadable files, and a collapsible right-hand **Shared Files, Tasks & Members** drawer.

---

## 4. Adaptive Live Classroom Studio (`Google Meet / Skyroom`)
- **High-Concurrency Classroom Architecture:** Non-blocking broadcast hub, single-direction pull WebRTC signaling (zero offer glare), adaptive resolution scaling based on audience size, true audio-only Low-Data mode, synchronized multi-user whiteboard with delta undo, speaking permission requests, and full Dark/Light theming.

---

## 5. Gamified Leaderboard & Master Admin Control Panel
- **This PC Leaderboard:** Live O(log N) ranked podium and searchable member directory with **emerald `#10B981` rings** highlighting active Mentors, clicking through to complete member CVs, skills, education, experience, achievements, and points history.
- **Master Admin Console:** Full platform KPIs, member/mentor role controls, points awarding with audit log, 4-folder RBAC (`My Courses`, `Projects`, `Teamwork`, `Research Lab`), and global payment card & ticket management.

---

## 6. 3D Obsidian Neural Atelier (`/resume`)
- **Five Interactive Architectural Biomes:**
  - **Gate I — Foundation & Core Skills:** Heroic Standing Flag-Bearer Monument (`AYANDEH.AI` GPU billowing banner) & 4 towering 3D skill shrines.
  - **Gate II — Neo-Persepolis Heritage & Education:** Fluted basalt-gold colonnades & Cyrus Astrolabe spire.
  - **Gate III — Quantum Research & Work Experience:** Monolith research towers & neural brain-lattice centerpiece.
  - **Gate IV — AI Foundry & Flagship Projects:** Cyber-industrial citadels showcasing applied AI builds.
  - **Gate V — Midnight Persian Cyber-Garden:** Reflecting pools & Hasht-Behesht sanctuary with live English/Persian calligraphy switching.
- **Performance Engineering:** Static geometry batching, biome frustum/visibility culling, GPU vertex wave shaders, half-resolution selective bloom, and `Ultra / High / Performance` live quality tiers (`86–149` draw calls).
