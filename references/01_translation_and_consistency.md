# Translation, Cultural Adaptation & Cross-Document Consistency

Lessons distilled from localizing *Gió mùa thổi qua biển Cam* (*季风吹过橘色的海*) across 1 DM book, 6 character scripts, 1 NPC handbook, clue cards, and companion app data.

---

## 1. Cultural & Platform Localization Matrix

Replace Chinese-specific platforms and daily-life terms with natural Vietnamese equivalents that fit the story's era (~2012 childhood/middle school → ~2018–2023 high school & adulthood):

| Source (CN) | Vietnamese Equivalent | Notes |
| :--- | :--- | :--- |
| Weibo (微博) / Hot Search | Facebook (Confessions trường học, Hội hóng biến Showbiz) & Top Trending | Keep social-media drama tone natural to Vietnamese youth. |
| WeChat / Moments / Transfer | Messenger / Nhật ký Facebook / Zalo & ZaloPay | Use ZaloPay for money transfers and parent groups. |
| QQ (2012 childhood era) | Yahoo! Messenger | Evokes authentic 2012 nostalgia for Vietnamese 9x/early-2000s players. |
| Mini-app WeChat | Web App ("Biển Cam OS") via QR code | Browser-based, zero install required on iOS/Android. |
| High school class `高一(1)班` | `Lớp 10(1)` / `Lớp 10(2)` | Never leave literal `lớp 1` / `lớp 2`! |
| Currency (RMB `万`) | VND (`triệu`, `tỷ`) | Pick a consistent conversion scale and audit all sums. |
| Regional cuisine (`江南菜`, etc.) | `món miền Nam thanh đạm` (or neutral local dishes) | Remove leftover Chinese regional labels (`ẩm thực Giang Nam`). |
| Band / Song references | Keep iconic titles or localize consistently | e.g., `Ban nhạc New Pants` (not mistranslated `Ban nhạc Ngọt`) for *《Không Có Lý Tưởng》*. |

### Handling Untranslatable Wordplay / Stroke Puzzles
When a clue depends on Chinese characters (e.g., *Bùi Vãn* `裴晚` having **25 strokes** = "Số Hai Mươi Lăm"), **do not** erase the puzzle. Keep the Vietnamese name and add a brief, non-intrusive parenthetical explanation: `25 nét bút (theo chữ Hán 裴晚)`.

---

## 2. Eliminating Machine-Translation & Raw-OCR Artifacts

Run a dedicated grep/review pass for these recurring failure modes:

- **Sino-Vietnamese / Calque phrases:**
  - `khẩu dục` → natural Vietnamese phrasing for appetite/craving
  - `ác hóa` → `diễn tiến xấu đi` / `chuyển biến xấu`
  - `thời hạn hữu lực` → `thời hạn hiệu lực`
  - `hữu kinh vô hiểm` / `thu hồi khẩn cấp` → natural narrative phrasing
  - `công an` / `tổ quốc` / `học viện` overused in casual teen dialogue → natural teen register
- **Duplicate words from segmented translation:** `in sâu đậm sâu`, `trêu chọc trêu ngươi`, `không hề nhỏ không hề nhỏ`, `tiền thưởng giải thưởng`, `khom lưng còng lưng`.
- **Vietnamese spelling traps:** `giầy vò` → `dày vò`; `gảy gót` → `gảy gõ`; `nhánh tỏi` → `nhánh tỏi lá`.
- **Markdown/OCR formatting leaks:** `#### # ... #`, stray `#####`, `*****` instead of `---`, missing act headings (e.g., missing `# ĐIỆP KHÚC · 2 (CHORUS 2)`), inconsistent final act titles (`# TUYẾN IF — HẸN GẶP LẠI`).

---

## 3. Cross-Document Consistency Audit

A Jubensha script is a distributed database across 8+ books. Always audit these 6 axes across **all** books + companion app data simultaneously:

1. **Timeline & Time-of-Day:**
   - If an event happens after `7h30 tối`, narration must say *"Màn đêm dần buông xuống"*, never *"Hoàng hôn"*.
   - If an event is in late September, use *"Đêm khuya cuối thu"*, not *"Đêm mùa đông"*.
   - Keep elapsed durations identical everywhere (e.g., *"Hơn ba năm kể từ ngày chia tay tốt nghiệp"*, not *"Bốn năm"* in one book and *"bảy năm"* in another).
   - Never link a summer exam-day debt (`1,5 tỷ`) to a December birthday (`"đúng dịp sinh nhật cậu"`).
2. **Financial & Score Math:**
   - Check every shared loan, savings book, and allowance: e.g., if `300 triệu` copyright money is untouched for Trầm Hựu, personal pocket money must be stated separately (`chưa đầy 90 triệu`), and `110 triệu` vs `120 triệu` must match across books.
   - Distinguish separate passbooks clearly (e.g., `15 triệu` old passbook from 20 years ago vs `300 triệu` locked-drawer passbook).
3. **Family Trees & Relationships:**
   - Verify exact lineage across DM book and character books (e.g., Trầm Hựu & Hạ Thiền: *anh trai bà ngoại Trầm Hựu là ông nội Hạ Thiền* — cousins, not sibling parents).
4. **Scene Presence & Continuity:**
   - If Character A left at line 407, Character A **cannot** appear in Character B's narration at line 415.
   - Check clue-prop continuity: if a scar is referenced at line 371, ensure the cause (e.g., razor blade on arm) was planted at line 136.
5. **Hospital, Venue & Clue-Card Names:**
   - Standardize proper nouns globally (e.g., always `Bệnh viện Đa khoa Cầm Đảo, khu điều trị nội trú khoa Ung bướu`, `Bảo tàng Ước Nguyện`, `Being Broken - Nobody Likes You Pat`).
6. **Spoiler Hygiene:**
   - Never reveal a secret sibling relationship early in another character's narration (`em gái Chu Chu` → `bạn nữ Chu Chu`).
   - Never place the outcome of a player/group decision *before* the decision prompt in the DM or character script.
