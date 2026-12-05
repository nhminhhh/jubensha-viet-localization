# Print Layout, Props & Audio/BGM Production

Lessons distilled from producing the 284 MB print package and 696 MB BGM/SFX suite for *Gió mùa thổi qua biển Cam*.

---

## 1. Print Book & Cover Design (`DESIGN_PHILOSOPHY.md`)

### Covers (300 DPI Full-Bleed A4)
- **Character Books (`01`–`06`):** Full-bleed character portrait on the front cover with character quote, angled title, character name, and band role. Back cover uses a softly blurred version of the portrait with a signature quote and minimalist staff-line motif.
- **No QR Codes on Printed Covers:** Keep printed book covers clean and faithful to the original art; distribute the companion app QR code via DM projection or a separate table card.
- **DM Book (`00`) & NPC Book (`07`):** Use dedicated thematic cover art (e.g., sunset beach duo for DM; warm textured paper aesthetic for NPCs).

### Interior DOCX Typography & Structure
- **No Redundant Internal Title Page:** Start directly at the Prologue/Intro (`Khúc Dạo Đầu`).
- **Chapter Divider Pages:** Give each major act (`Khúc Dạo Đầu`, `Đoạn Chính 1–2`, `Điệp Khúc 1–2`, `Bridge`, `Khúc Vĩ Thanh`, `Màn Diễn Lại`, `Hạ Màn`, `Tuyến IF`) a dedicated divider page with large title, epigraph, and page break.
- **Header & Footer Isolation:** Running header shows script & character name; footer shows centered `- N -` page numbers. Unlink headers/footers from the front/back cover sections (`different_first_page` / section breaks).

### Mini-Theater Handouts (`Tieu_Kich_Truong/`)
- Produce individual 4-page A4 handouts per character (on warm paper background) **plus** one combined print PDF.
- In each character's handout, format **that character's own lines and action cues in bold + underline** so players catch their cues instantaneously during live performance.

### Clue Cards & Props (`[In An] The Manh Moi & Dao Cu/`)
- Export individual front/back 300 DPI PNGs, A4 imposed sheets (`*_GhepInAn_A4.png`), and a single combined `Tron_Bo_The_Manh_Moi_GhepInAn_A4.pdf` for print shops.
- Localize text inside visual props (blackboard, star certificates, double-sided prism cards, 4-piece puzzle art, CP notebooks) while keeping original 300 DPI source art intact.

---

## 2. BGM & Sound Effects (`[BGM & Am Thanh]/`)

- **Separate Ambient Loops from One-Shot Cues:**
  - Ambient BGM per act/scene: pre-render seamless **10–20 minute loops** (`_Loop15p.mp3`, `_Loop20p.mp3`) so the DM never scrambles when a song ends mid-discussion.
  - Dramatic SFX & Radio cues: keep exact-length one-shots (`03_..._TrongVaBass.mp3`, `21_..._ChuyenCanh_AmThanh1.mp3`, `34_..._BuiVanTuVong.mp3`, `37_..._AmThanhKetThuc.mp3`).
- **Multiple Playback Redundancy:**
  1. Companion App Web Audio / MP3 player.
  2. Offline standalone HTML player (`00_TRINH_PHAT_BGM_CHAY_NGAY.html`).
  3. Ordered `.m3u8` playlist (`00_Playlist_ThuTu_ChayBan.m3u8`).
  4. `00_Bang_CueSheet_Playlist_BGM_DM.md/.docx` mapping every Act → Track → Trigger Cue.
