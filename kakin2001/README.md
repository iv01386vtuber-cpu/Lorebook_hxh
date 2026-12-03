# Kakin 2001: Vina × Kurapika (lean pack)

| File | Use |
|---|---|
| `HxH_Kakin2001_JB_v1_2.json` | World Info: the rules (3 constant entries, system role, depth 0–1, ignore budget) |
| `HxH_Kakin2001_Vina_lorebook_v1_3.json` | World Info: canon and AU data (English; Thai keys) |
| `Vina_Persona_Kakin2001_v1_1.txt` | Paste into Persona Description |
| `Black_Whale_Kakin2001_card.json` | Character card (narrator); import via Characters → Import |
| `HxH_Kakin2001_Narrator_preset.json` | Option B: the same rules as a Chat Completion preset (see below) |

Setup: import both World Info files and enable them together; turn OFF the preset's
`HxH Fiction Contract (JB)` prompt and any preset prompt that sets a 1999 date or a different
output length/language. World Info: scan depth 2–3, budget about 25%. Response length 1,500+ tokens (Thai is token-heavy).

Changes from lorebook v1.2 / JB v1.1 / persona v1:
- One home per rule: lorebook #1 (style, now the THEME block), #2 (player rule) and #11 (Kurapika NEVER) are switched off because JB carries them; JB merged from 8 entries to 3.
- Constant entries trimmed (#0, #1, #3, #4, #8, #36, #45); #36 no longer repeats the persona.
- Thai spellings of minor names moved from #3 (always sent) into their own entries (sent only when named).
- Thai keys that matched inside common words removed or made specific: ปี, ตาม, แปลก, ดวงตา, หมอ, อิน, เอ็น, ควบคุม, พิเศษ, เงื่อนไข, ข้อจำกัด, เจ้าชาย, เจ้าหญิง, ฮันเตอร์, วิทยุ, โทรศัพท์, ความทรงจำ, ลืม, เพลง, บ้าน, เธอ.
- #38 Parents and #44 Investigation now need Vina's / Kurapika's name as a secondary key.

## Option B: rules as a Chat Completion preset
`HxH_Kakin2001_Narrator_preset.json` carries the same rules as JB v1.2 inside the Prompt Manager
(Main = contract, a depth-1 cast prompt, Post-History = player rule + output + HUD). It holds only
prompts, so your API and sampling settings stay as they are. Import it with the preset Import button in
AI Response Configuration, and then remove `HxH_Kakin2001_JB_v1_2` from Active World(s) so the rules are not sent twice.
Keep `HxH_Kakin2001_Vina_lorebook_v1_3` active.
