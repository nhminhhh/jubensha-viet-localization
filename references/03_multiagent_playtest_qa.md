# Full-Run Multi-Agent Playtest QA Methodology

A Jubensha localization is not production-ready until it survives a complete live playthrough. This protocol reproduces the 9-agent QA methodology used on *Gió mùa thổi qua biển Cam*.

---

## 1. Agent Topology & Strict Isolation

Spawn independent agents matching the exact table cast:
- **1 DM Agent:** Holds `00_So_Tay_Quan_Tro_DM.md`, `00_Bang_CueSheet_Playlist_BGM_DM.md`, and operates the DM Web Console (`/dm`).
- **N NPC Agents** (e.g., Teacher Lâm Viện, Student Nghê Ny Kiều): Hold `07_So_Tay_Dien_Xuat_NPC.md` (only their own scenes).
- **M Player Agents** (e.g., 6 characters): Each agent is assigned one character (`01`–`06`) and **strictly isolated**:
  - Only receives their own character script **up to the current act** (never future acts, never other characters' scripts).
  - Interacts with the live Companion App via `/api/state?role=player&charId=...` and player POST endpoints.

---

## 2. Playtest Execution Protocol (Act 0 → Final Act)

1. **Act-by-Act Pacing:**
   - DM agent sets `currentAct`, pushes batches, triggers audio cues, and delivers narration.
   - Player agents read their current-act slice, inspect their filtered `/api/state` payload, submit likes/comments/radio messages/lyrics/rhythm inputs, and roleplay dialogue.
2. **Active Bug Hunting During Play:**
   - **API Leak Check:** Inspect every `GET /api/state?role=player&charId=...` response at Act 0, Act 1, Act 4, etc. Flag any leaked future posts, locked memories, `bandName`, `dmLogs`, or `fromChar` on anonymous radio.
   - **Continuity Check:** Flag any moment where a player's script contradicts another player's script, the DM book, the clue cards, or the App's memories/posts.
   - **Language & Tone Check:** Flag awkward translations, wrong pronouns, or immersion-breaking typos spoken aloud during roleplay.
   - **Mini-Game & Cue Check:** Verify rhythm entry order, lyric chip word limits, and audio cue IDs firing cleanly.

---

## 3. Outputs & Post-Playtest Sync Pipeline

Produce two artifacts in the project root:
1. **`nhat_ky_choi_thu_full.md`:** Complete verbatim transcript of all narration, inner monologues, dialogue, mini-games, radio messages, and App interactions.
2. **`bao_cao_loi_va_cai_thien.md`:** Categorized bug & resolution report:
   - **Section I:** Playtest outcomes & creative artifacts (band name, collective song, scores, ending choice).
   - **Section II:** Companion App bugs & exact file/function fixes (`server.js`, `gameData.js`, `app.js`, `audio.js`, `package.json`).
   - **Section III:** Script & Handbook bugs by file & line number (`00`–`08`), plus confirmation of `.docx` & `.zip` resync.

### Mandatory Resync After Fixes
1. Apply all text fixes to canonical Markdown (`00`..`08`).
2. Regenerate/update all `.docx` files while preserving cover art, chapter dividers, and headers/footers.
3. Re-export combined PDFs if any page count/text changed, and rebuild `[Tron_Bo_In_An]_<Project>.zip`.
4. Verify MD5 hashes across deliverables and delete obsolete drafts or duplicate folders.
