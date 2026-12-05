---
name: jubensha-viet-localization
description: >-
  End-to-end workflow for localizing, culturally adapting, building a companion web app for,
  multi-agent playtesting, and print/audio packaging Chinese Jubensha (murder mystery / kịch bản sát nhân)
  projects into Vietnamese. Use when translating or adapting a Jubensha/LARP script, building an
  anti-spoiler companion web app, running multi-agent playtests, or preparing print-ready DOCX/PDF/BGM packages.
---

# Jubensha Vietnamese Localization & Production

A battle-tested, 7-phase production runbook distilled from the full Vietnamese localization of *Gió mùa thổi qua biển Cam* (*季风吹过橘色的海* — 1 DM book, 6 character scripts, 1 NPC handbook, companion web app **Biển Cam OS**, BGM/SFX suite, print cards/props, and a 9-agent live playtest).

## Core Principles

1. **Single Source of Truth (SSOT):** Maintain clean Markdown (`00`..`08`) as the canonical text source. Generate/sync `.docx`, `.pdf`, and companion app `gameData.js` from SSOT—never edit print copies in isolation.
2. **Backend-Enforced Anti-Spoiler:** Never trust the client UI to hide future acts, other players' secrets, or anonymous messages. Filter every API/SSE payload on the server by `role`, `charId`, `currentAct`, and `pushedBatches`.
3. **Cultural Equivalence over Literal Translation:** Replace Chinese-specific digital ecosystems, school systems, currencies, and idioms with natural Vietnamese equivalents—except when a puzzle depends on the original (e.g., Chinese character stroke counts), where you keep the clue and add a concise parenthetical note.
4. **Full-Run Multi-Agent Playtest Before Print:** Run an isolated multi-agent live playtest (DM + NPCs + Players) across all acts while operating the companion app to catch timeline contradictions, math errors, premature spoilers, and audio/API desyncs before locking print files.

---

## Workflow Overview

### Phase 1: OCR Extraction & Canonical Markdown Setup
1. Extract raw text from source PDFs/images into per-book Markdown files.
2. Establish numbered canonical files in one directory (e.g., `00_So_Tay_Quan_Tro_DM.md`, `01`–`06` character scripts, `07_So_Tay_Dien_Xuat_NPC.md`, `08_Bai_Trac_Nghiem_Chon_Vai.md`).
3. Strip raw OCR artifacts immediately: broken headings (`#### # ... #`, stray `#####`), `*****` dividers, and encoding glitches.

### Phase 2: Localization, Cultural Adaptation & Consistency Audit
Follow the detailed checklist in [Translation & Consistency Guide](./references/01_translation_and_consistency.md):
- **Platform & Era Mapping:** Map Weibo → Facebook Confessions/Showbiz, WeChat/Alipay → Messenger/Zalo/ZaloPay, QQ (2012 era) → Yahoo! Messenger, Mini-app → Mobile-first Web App.
- **Cross-Document Consistency Pass:** Audit all 8+ books together for:
  - **Timeline & Seasonality:** Exact dates, school grades (`lớp 10(1)`), elapsed years (`hơn ba năm`), and weather/time-of-day matching (`7h30 tối` → night, not sunset).
  - **Financial & Point Math:** Verify converted VND amounts add up across character books, DM book, and clue cards.
  - **Scene Presence & Pronouns:** Verify who already left a scene before mentioning them; keep character pronouns (`tôi – cậu`, `anh – em`, `Ba`) consistent.
  - **Spoiler Placement:** Move any post-decision reveal (e.g., bail/investigation outcome) strictly *after* the player decision prompt.

### Phase 3: Companion Web App & Anti-Spoiler Architecture
Follow [Companion App & Anti-Spoiler Guide](./references/02_companion_app_and_antispoiler.md):
- **Network & Offline Readiness:** Bind `0.0.0.0:<port>`, auto-detect LAN IP, support public tunnel URL, and embed a pure-JS offline QR generator (ISO/IEC 18004) + Web Audio API fallback cues.
- **Real-Time Sync & Seat Locking:** Use SSE (`/api/stream`) for instant act/batch/audio sync, `deviceId` in `localStorage` with `409 Conflict` seat protection, and a DM **Release Seat** control.
- **Strict Payload Filtering (`getFilteredPayload`):** Strip `dmLogs`, `dmCue`, `QUIZ_QUESTIONS` (after role claim), unpushed `MILESTONE_POSTS`, locked `ARCHIVED_MEMORIES`, other players' private data, and `fromChar`/`fromName` on anonymous radio messages.
- **QA Sandbox:** Build a `/sandbox` view displaying DM + all player phones side-by-side for rapid verification.

### Phase 4: Audio, BGM & Cue-Sheet Production
Follow [Print & Audio Production Guide](./references/04_print_and_audio_production.md):
- Unify every Audio Cue ID across `gameData.js`, `app.js`, `audio.js`, and `server.js`.
- Separate **looped ambient BGM** (10–20 min loops per act) from **one-shot SFX/voice cues** (instrument checks, scene transitions, dramatic stings).
- Neutralize audio cue captions so players peeking at a screen never get spoiled.
- Provide both a `00_Bang_CueSheet_Playlist_BGM_DM.md/.docx` and an offline HTML/M3U8 player.

### Phase 5: Print Layout, Covers & Props
Follow [Print & Audio Production Guide](./references/04_print_and_audio_production.md):
- **Covers (300 DPI Full-Bleed A4):** Use character portrait art cleanly; keep web-app QR codes *off* printed book covers.
- **Book Interior:** Start directly at Act 0/Intro (no redundant text cover inside `.docx`), use dedicated chapter divider pages, and unlink headers/footers from cover sections.
- **Mini-Theater Scripts (`Tieu_Kich_Truong/`):** Print separate 4-page handouts per character with that character's own lines and stage cues **bolded and underlined**.

### Phase 6: Full-Run Multi-Agent Playtest & Bug-Fix Loop
Follow [Multi-Agent Playtest QA Guide](./references/03_multiagent_playtest_qa.md):
1. Spawn independent agents: **1 DM + N NPCs + M Players**.
2. Enforce **act-by-act script isolation**—player agents only receive their own current-act slice.
3. Have agents play through **all acts (0 → Final)** while interacting with the live Companion App APIs/UI.
4. Record a verbatim session log and compile a structured `bao_cao_loi_va_cai_thien.md` covering App bugs, Script/DM bugs, and Audio/Prop mismatches.
5. Fix all bugs in SSOT Markdown + App code, then run a final verification pass.

### Phase 7: Synchronization, Deduplication & Final Packaging
1. Sync updated SSOT Markdown (`00`..`08`) into all print `.docx` files while preserving cover art and typography.
2. Consolidate into a single `[Tron_Bo_In_An]_<Project_Name>/` folder and `.zip` archive.
3. **Purge obsolete drafts & duplicates:** Remove raw OCR intermediates, early draft scripts, stale Word lock files (`~$*`), and duplicate `.docx`/`.pdf` folders (verify with `md5` before deleting).

---

## Quick Verification Checklist

- [ ] Zero raw OCR artifacts (`#####`, `update_part*.py` leftovers) or `~$*` lock files in deliverables.
- [ ] All Audio Cue IDs match 1-to-1 across `gameData.js`, `audio.js`, `app.js`, `server.js`, and the DM Cue Sheet.
- [ ] `GET /api/state?role=player&charId=...` leaks zero future posts, locked memories, `dmLogs`, or anonymous sender identities.
- [ ] Multi-agent full-run playtest completed with all discovered contradictions fixed and synced to `.docx` + `.zip`.
