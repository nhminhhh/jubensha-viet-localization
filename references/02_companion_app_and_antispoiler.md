# Companion Web App Architecture & Anti-Spoiler Security

Lessons distilled from building **Biển Cam OS** (Node.js/Express + SSE + Vanilla JS mobile-first frontend) to replace a Chinese WeChat Mini-App.

---

## 1. Network, QR & Offline Resilience

Venues often have flaky Wi-Fi or players on 4G. Design for zero external runtime dependencies:

- **Server Binding:** Bind `0.0.0.0:<port>`, auto-detect the host's Wi-Fi LAN IP for local play, and allow the DM to input a **Public Origin / Cloudflare Tunnel URL** for 4G players.
- **Pure-JS Offline QR Code (`qr.js`):** Implement ISO/IEC 18004 QR generation (SVG, ECC-M) in pure JS so the DM can project `/play?pin=<PIN>` even without internet access.
- **Offline Audio Fallback:** Implement Web Audio API synthesis for all SFX/cues as a built-in fallback, while allowing the DM to trigger real `.mp3` files.

---

## 2. Real-Time Sync & Seat Management

- **SSE (`/api/stream`):** Push `currentAct`, `pushedBatches`, `bandName`, `likes`, `comments`, `radioMessages`, and `audioCues` in real time to all connected phones.
- **Seat Claiming & Conflict Handling:**
  - Persist a `deviceId` in `localStorage` on each phone.
  - Return HTTP `409 Conflict` if another device already holds that character seat, with an explicit **"Take over seat"** confirmation for device switches.
  - Provide both a player **🔄 Đổi vai** (`/api/player/release`) button and a DM **Release Seat** control.
- **Mobile-First + QA Sandbox:**
  - Use `@media (max-width: 560px)` for edge-to-edge native-feeling phone UI on real devices.
  - Provide a `/sandbox` route rendering the DM console alongside all 6 player phones in one viewport for rapid QA.

---

## 3. Backend Anti-Spoiler Filtering (`getFilteredPayload`)

**Critical Rule:** Never return raw global state to `role=player`. Filter everything on the server before serialization:

| Data Field | DM (`role=dm`) | Player (`role=player&charId=...`) |
| :--- | :--- | :--- |
| `MILESTONE_POSTS` | All | Only posts whose batch is in `state.pushedBatches` |
| `ARCHIVED_MEMORIES` | All | Only memories belonging to `charId` whose `unlockAct <= currentAct` |
| `QUIZ_QUESTIONS` | All | Hidden once `charId` is claimed (prevents peeking at role-quiz clues) |
| `CHARACTERS` | All | Only public/own fields; hide other characters' secret roles & props |
| `state.bandName` | Always | Hidden (`null`) until `band_founded` milestone is pushed |
| `state.radioMessages` | All + `fromChar`/`fromName` | Strip `fromChar` & `fromName`; keep only `isMine: boolean` |
| `state.likes` / `comments` | All | Filter strictly by currently visible `postId`s |
| `state.lyrics` | All | Own lyric only until shared/revealed |
| `state.dmLogs` / `dmCue` | Full | Stripped completely |
| `state.claimedDevices` | Full | Stripped (expose only occupied seat booleans in lobby) |

---

## 4. API & Audio Cue Synchronization Pitfalls

1. **Audio Cue ID Drift:** Maintain one canonical list of Cue IDs shared across `gameData.js`, `audio.js`, `app.js`, and `server.js` (e.g., `rhythm_glory`, `ending_audio`, `bgm_opening`, `quiz_trap`, `radio_star_poem`, `bgm_encore`). Have the server auto-lookup `AUDIO_CUES` metadata when `label`/`caption` is omitted.
2. **Neutralize Cue Captions:** Keep `caption` text spoiler-free (never name culprits or ending twists in an audio player label).
3. **Verify TTS Scripts:** If a cue uses TTS or voiceover (e.g., grandmother's lullaby message), verify the spoken text matches the DM & character scripts word-for-word.
4. **Flexible Payload Keys & Validation:**
   - Accept common alias keys on player endpoints (`comment`/`text`/`content` on `/api/player/react`; `toName`/`to` on `/api/player/radio`) and reject empty comments with HTTP `400`.
   - Log all state transitions (`set_act`, `rhythm-score`) to `dmLogs` for post-game audit.
   - Include a DM **Reset Nhịp** (`reset_rhythm`) action for re-runs.
