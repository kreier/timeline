# Audit & Proposed Fixes for db/dictionary_pa.csv (Branch 6.12)

## Applied Status (2026-12-08, branch `6.12`)

- **Updated active rows:** **325** of 539 active rows in [dictionary_pa.csv](../dictionary_pa.csv) (`col 1` `text` only; header, 33 `deprecated` rows, and all non-`text` columns preserved unchanged).
- **Confirmed conventions applied:**
  - **PA-1 (Audited base + `jw.org/pa` overrides + Sections 1–5):** Replaced all 269 flagged rows plus 56 stale/inconsistent prose, biblical, and historical entries from audited `claude` (`col 12`) with verified JW Punjabi NWT overrides (`L208 Barak` = `ਬਾਰਾਕ, ਦਬੋਰਾਹ, ਯਾਏਲ`, `ਸਮਸੂਨ`, `ਰਾਖੇਲ`, `ਸ਼ਿਮਓਨ`, `ਯਿੱਸਾਕਾਰ`, `ਬਿਨਯਾਮੀਨ`, `ਦਾਨ`, `ਨਫ਼ਤਾਲੀ`, `ਯਹੋਸ਼ੁਆ`, `ਯੂਸੁਫ਼`, `ਗਿਦਾਊਨ`, `ਯਾਈਰ`, `ਰਊਬੇਨ`, `ਹਾਮ`, `ਲੂਤ`, `ਯਬੂਸੀ`, `ਸਿਲੋਆਮ`, `ਇਸਰਾਏਲ`, `ਪਰਕਾਸ਼ ਦੀ ਪੋਥੀ`, `ਨਿਆਈਆਂ`, `ਗਿਣਤੀ`, `ਉਤਪਤ`, `ਬਿਵਸਥਾ ਸਾਰ`, `1 ਇਤਹਾਸ`, `400 ਸਾਲ ਅਤਿਆਚਾਰ`, `ਮਹਾਂ ਬਾਬਲ`, `ਮਹਾਂਕਸ਼ਟ`, `ਆਰਮਾਗੇਡਨ`), stripped all 5 `\u200b` ZWSP characters (`L435–L439`), and preserved the intentional SOV layout (`L50 became_king` = `' '` with `L19 age_kings`, and `L445–L456` `ਵਿਚ ...` Daniel 2 prefixes with `L452`/`L453` fixed).
  - **PA-2 (Era markers):** Standardized all active era markers (including `L5 BCE`, `L6 CE`, and normalizing `\u2009` thin spaces in `L457–L461`) to JW Punjabi NWT **`ਈ. ਪੂ.` / `ਈ.`** (with space), and removed spurious era markers not present in English (`L30`, `L31`, `L77`, `L145`).
  - **PA-3 (Numerals):** Retained **ASCII digits (`0–9`)** across all active rows (`L2 version = '6.12'`, `L505 p52 = 'ਪੈਪਾਇਰਸ P52'`, all 26 `timespan` rows `L471–L496`; zero Gurmukhi digits `੦–੯`).
  - **PA-4 (Circa, verse markers & JW citations):** Normalized all circa markers to **`ਲਗਭਗ`**, Daniel 11 verse markers to **`(ਆਇਤ ...)`**, `(w20 May)` (`L95`) to **`(w20 ਮਈ)`**, and `QfR` (`L135`) to **`ਪਾਠਕਾਂ ਵੱਲੋਂ ਸਵਾਲ`**.
- **Post-edit verification:** Passed (`573` lines, `15` columns/row, LF line endings, `3/3` cuneiform parity on `gilgamesh`/`ur3`/`hammurabi`, `Barak` includes Deborah & Jael, zero ZWSP/BOM/thin-space/Gurmukhi-digit leaks, zero unintended blank active rows).

## Summary of Findings

Out of **539 active translatable rows** in [dictionary_pa.csv](../dictionary_pa.csv) (573 total lines: 1 header + 539 active + 33 `deprecated`; LF line endings; 15 columns), only **27 are marked `checked=True`**: `L5` (`BCE`) and 26 numeric `timespan` rows (`L471–L496`). The remaining unchecked prose, historical entries, genealogies, footnotes, and era/circa strings rely heavily on corrupted legacy Google Translate output. Across the file, **269 active rows** require fixes (assigned below to non-overlapping primary severity buckets):

| Issue Category | Affected Active Rows | Examples |
|---|---:|---|
| **1. Critical factual, copy-paste, dropped-content & wrong-reference bugs** | 29 | `430years_c` (L157): **Exodus 12:41 → `ਕੂਚ 8:41`**; `Barak` (L208): **dropped Deborah & Jael**; `watchtower` (L65): `"First issue"` → **`ਆਖ਼ਰੀ ਅੰਕ` ("last issue")**; `new_world_translation1` (L68): **June 18 → `1 ਜੂਨ`**; `new_world_translation2` (L69): dropped `2013` + `"annual meeting"` → **`ਸਲੈਵਲ ਏਜੰਟ`**; `cornelius` (L59): dropped `36 C.E.` + `70 weeks` → **`70 ਕਰੋੜਾਂ` ("70 crores")**; `persia` (L85): dropped `Darius I 490 B.C.E., Xerxes I` + `Darius I` → **`ਦਾਨੀਏਲ ਮੈਂ`**; `king_north` (L86): dropped `v18, 19`, `v21-24` + `Seleucus I` → **`ਚੋਣ ਕਰਨ ਵਾਲੇ`**; `gog_of_magog` (L136): dropped `v2` + **`ਗੋਗ ਦੇ ਗੋਗ`**; `sheep_goat` (L137): **dropped sheep**; `Jobab` (L348): **`ਯੋਆਬ` (Joab)**; `oxyrhynchus` (L504): **`ਪਪੀਰੀ ਪਪੀਰੀ`**; `revival_le_dynasty_c` (L537): **`ਮੁੜ ਸੁਰਜੀਤ`** |
| **2. Severe Google Translate blunders & homonym traps** | 59 | `affliction` (L83): **`400 ਸਾਲ ਦੇ ਟੂਰਿਸ਼ਟ` ("400 years of tourists")**; `affliction1` (L101): **`400 ਸਾਲ ਦਾ ਭੋਗ`**; `Angloamerica2` (L132): **`ਲੂਣ ਦੇ ਚਰਨਾਂ ਨਾਲ ਸਿੰਕ` ("synced with feet of salt")**; `Al-Khwarizmi` (L153): **`ਗਲਤ ਲਿਖਦਾ ਹੈ` ("writes wrong")**; `Lot` (L244) & `Lots_daughters` (L103): **`ਬਹੁਤ` / `ਬਹੁਤੀਆਂ ਦੀਆਂ ਧੀਆਂ` ("many / daughters of many")**; `Zillah` (L377): **`ਜ਼ਿਲ੍ਹਾ` ("district")**; `Omar` (L287): **`ਉਮਰ` ("age")**; `Zepho` (L288): **`ਸਫ਼ਾ` ("page")**; `Heth` (L318): **`ਉਹ` ("he/that")**; `Sheleph` (L339): **`ਸ਼ੈਲਫ` ("shelf")**; `Milcah2`/`3` (L271–272): **`ਚੇਤ` ("Chet"), `ਪੋਲੀਸ਼` ("Polish")**; `southern-song_c`/`northern-song_c` (L509–510): **`ਗਾਣਾ` ("music song")**; `vandals_c` (L539): **`ਭੰਨਤੋੜ ਕਰਦੇ ਹਨ` ("they vandalize")**; `joseph_sold`/`joseph_jacob_reunited`/`tribulation`/`Edom_fn`/`Midian_fn`: **`ਜੀਨ`, `ਜਨਰਲ`, `ਮੈਟ`, `ਨੰਬਰ`** |
| **3. Untranslated English/Latin, mid-word Latin glitches, footnotes & foreign/biblical proper names** | 36 | Mid-word Latin: `confucius` (L78 **`ਕਨਫਿ ius ਸ਼ਿਕਸ`**), `Gideon` (L209 **`ਗਿਦਾ on ਨ`**), `Reuben` (L253 **`ਰ ub ਬੇਨ`**), `Newton` (L514 **`ਆਈਸੈਕ ਨਿ ton ਟਨ`**); untranslated `NISAN ... ZIV` (L14), `Jerome` (L51), `wh zhou` (L127), `Menetho aygytica` (L133), `QfR` (L135), `Ur III Dynasty` (L151), `Hammurabi` (L152), `Nguyễn` (L167), `Reumah` (L242), `Zilpah` (L252), `Ishbak` (L311), `Jebusite` (L319), `Lud` (L334), `COVID-19` (L502); 13 footnotes (L349–L369) with English `-ite/-ites` transliterations (`ਅਮੋਨੀਟਸ`, `ਹਿੱਟਾਈਟਸ`) and spaces after `:` |
| **4. Era markers, `c.` (`ਸੀ.`), verse markers & JW Punjabi NWT naming** | 73 | Conflicting era markers across file: `L5 BCE` (`checked=True`, **`ਬੀ.ਸੀ.ਈ.`**) & `L6 CE` (**`ਸੀ.ਈ.`**) vs. Appendix B9 `L457–463` & `jw.org/pa` (**`ਈ.\u2009ਪੂ.` / `ਈ.`**), plus `ਬੀ.ਸੀ.`, `ਬੀ.ਸੀ..` (double period), `b.c.e.`, `b.c.e.e.`, `C.e.`, `ਸੀ.ਈ.ਈ.`, `ਸਾ.ਯੁ.ਪੂ.`, `ਸਾ.ਯੁ.`, `ਐਡ`, `ਈਸਵੀ`, and bogus era added on `ww1`/`ww2`/`mohammed`/`mongol_empire`; `c.` translated literally as letter **`ਸੀ.`**/`ਸੀ`/`C.` across 18 rows; `(v5)`/`(v28)` rendered as `(ਵੀ 5)`/`(V28)`; `(w20 May)` as `(ਡਬਲਯੂ 20 ਮਈ)`; NWT names (`Samson` → **`ਸਮਸੂਨ`**, `Joseph` → **`ਯੂਸੁਫ਼`**, `Joshua` → **`ਯਹੋਸ਼ੁਆ`**, `Dan` → **`ਦਾਨ`**, `Ham` → **`ਹਾਮ`**, `Benjamin` → **`ਬਿਨਯਾਮੀਨ`**, `Issachar` → **`ਯਿੱਸਾਕਾਰ`**, `Naphtali` → **`ਨਫ਼ਤਾਲੀ`**, `Rachel` → **`ਰਾਖੇਲ`**, `Siloam` → **`ਸਿਲੋਆਮ`**) |
| **5. Unicode (`\u200b`), spacing, spelling, grammar & transliteration cleanup** | 72 | **5 ZWSP (`\u200b`) rows** in `L435–439` (`ਦਾਨੀਏਲ 2:\u200b32...`); stray spaces after `:` in verse refs (`L84`, `L94`, `L134`, `L138`, `L139`, `L464`, `L465`); typos (`ਜਲਾਵਤਵੀ` L28, `ਗਟੇਬਰਗ` L52, `ਲਥਲਰ` L54, `ਰਾਜਵਟੀ` L515, `ਖਲੀਫਾਈ` L531, `ਏਲੀਨ` L214); space before `/` (`L237`, `L260`); untranslated `ਅਮੈਰੀਕਨ ਸਿਵਲ ਵਾਰ` (L170), `ਪਪੀਰਸ ਪੀ 52` (L505), `ਲੋਮਬਾਰਡ ਕਿੰਗਡਮ` (L540); grammar (`L453`, `L180`, `L100`) |

### Structural, Script & Intentional Layout Checks
- **Cuneiform parity (`3/3` pass):** `gilgamesh` (L117 `𒇽𒆥𒄄𒀀𒀝𒂵`), `ur3` (L151 `𒋀𒀕𒆠`), and `hammurabi` (L152 `𒄩𒄠𒈬𒊏𒁉`) match `english` byte-for-byte.
- **Unicode & encoding:** 0 NFD-decomposed characters, 0 ZWJ/ZWNJ/BOM characters, 0 Gurmukhi cross-script homoglyphs inside `text`, 0 blank active rows (except intentional `L50`). *(Note: `gemini` column contains stray Hebrew/Bengali characters in a few rows such as L188, L200, L212, L322, L356, L369 and should not be copied unverified; `claude` is clean.)*
- **Numerals:** All active rows (including all 26 `checked=True` `timespan` rows `L471–L496`, `L2 version = '6.12'`, and `jw.org/pa` publications) use **ASCII digits `0–9`** rather than Gurmukhi numerals (`੦–੯`).
- **Intentional SOV layout preserved:**
  - `L50 became_king` = `' '` (intentionally blank) paired with `L19 age_kings` = `'ਸਾਲ ਦੀ ਉਮਰ ਵਿੱਚ ਰਾਜਾ ਬਣਿਆ'` (`<age> ਸਾਲ ਦੀ ਉਮਰ ਵਿੱਚ ਰਾਜਾ ਬਣਿਆ`).
  - `L445–L454` (`daniel2_1`–`daniel2_10`) begin with `ਵਿਚ ...` ("In [year]...") to form natural Punjabi SOV sentences following `607BCE`–`1914CE` (`L457–L463`).

---

## 1. Critical Factual, Copy-Paste, Dropped-Content & Wrong-Reference Bugs

| Line | Key | English | Current `text` | Proposed Fix | Issue |
|---:|---|---|---|---|---|
| 4 | `pdf_subject` | Timeline of human history from 4000 B.C.E. to present | `ਮਨੁੱਖਜਾਤੀ ਦੀ ਸਮਾਂ ਰੇਖਾ` | `4000 ਈ. ਪੂ. ਤੋਂ ਹੁਣ ਤੱਕ ਮਨੁੱਖੀ ਇਤਿਹਾਸ ਦੀ ਸਮਾਂ-ਰੇਖਾ` | **Dropped `from 4000 B.C.E. to present`** |
| 15 | `69weeks` | Jesus baptized autumn 29 C.E. | `ਯਿਸੂ ਨੇ ਪਤਝੜ 29 ਸੀ.ਈ.` | `ਯਿਸੂ ਦਾ ਬਪਤਿਸਮਾ ਪਤਝੜ 29 ਈ.` | **Dropped `"baptized"`** (reads "Jesus autumn 29 C.E.") |
| 25 | `jesus_service` | 3.5 years of Jesus’ service, executed Nisan 14, 33 C.E. | `3.5 ਸਾਲਾਂ ਦੀ ਯਿਸੂ ਸੇਵਾ, 14 ਸੀ.ਈ.` | `ਯਿਸੂ ਦੀ ਸੇਵਾ ਦੇ 3.5 ਸਾਲ, ਨੀਸਾਨ 14, 33 ਈ. ਨੂੰ ਫਾਂਸੀ ਦਿੱਤੀ ਗਈ` | **Dropped `"executed"` and year `33`** (`14 ਸੀ.ਈ.`!) |
| 46 | `event_temple_rebuilt` | Temple in Jerusalem rebuilt 515 B.C.E. | `ਯਰੂਸ਼ਲਮ ਵਿੱਚ ਮੰਦਰ 515 ਬੀ.ਸੀ..` | `ਯਰੂਸ਼ਲਮ ਵਿੱਚ ਮੰਦਰ 515 ਈ. ਪੂ. ਵਿੱਚ ਮੁੜ ਬਣਾਇਆ ਗਿਆ` | **Dropped `"rebuilt"`** + double period `..` |
| 47 | `event_jerusalem_rebuilt` | Jerusalem wall rebuilt 455 B.C.E. | `ਯਰੂਸ਼ਲਮ ਦੀ ਕੰਧ 455 ਬੀ.ਸੀ..` | `ਯਰੂਸ਼ਲਮ ਦੀ ਦੀਵਾਰ 455 ਈ. ਪੂ. ਵਿੱਚ ਮੁੜ ਬਣਾਈ ਗਈ` | **Dropped `"rebuilt"`** + double period `..` |
| 48 | `event_destruction_jerusalem2` | Destruction of Jerusalem 70 C.E. by Rome under Titus | `ਟਾਈਟਸ ਅਧੀਨ ਰੋਮ ਦੁਆਰਾ ਰੋਮ ਦੁਆਰਾ 70 ਸੀ.ਈ.` | `70 ਈ. ਵਿੱਚ ਤੀਤੁਸ ਅਧੀਨ ਰੋਮ ਦੁਆਰਾ ਯਰੂਸ਼ਲਮ ਦਾ ਵਿਨਾਸ਼` | **Dropped `"Destruction of Jerusalem"`** + duplicated `ਰੋਮ ਦੁਆਰਾ` |
| 49 | `event_1914` | End of the time of the nations (Luke 21:24), God’s Kingdom starts to rule in heaven 1914 C.E. | `ਕੌਮਾਂ ਦੇ ਸਮੇਂ (ਲੂਕਾ 21:24) ਦੇ ਸਮੇਂ, ਪਰਮੇਸ਼ੁਰ ਦਾ ਰਾਜ ਸਵਰਗ ਵਿਚ 1914 ਸੀ.` | `ਕੌਮਾਂ ਦੇ ਸਮੇਂ ਦਾ ਅੰਤ (ਲੂਕਾ 21:24), ਪਰਮੇਸ਼ੁਰ ਦਾ ਰਾਜ 1914 ਈ. ਵਿੱਚ ਸਵਰਗ ਵਿੱਚ ਰਾਜ ਕਰਨਾ ਸ਼ੁਰੂ ਕਰਦਾ ਹੈ` | **Dropped `"End of"` and `"starts to rule"`** + `1914 ਸੀ.` |
| 59 | `cornelius` | Cornelius baptized at the end of 70 weeks (Daniel 9:24) in 36 C.E. | `ਕੁਰਨੇਲਿਯੁਸ ਨੇ 70 ਕਰੋੜਾਂ (ਦਾਨੀਏਲ 9:24) ਦੇ ਅਖੀਰ ਵਿਚ ਬਪਤਿਸਮਾ ਲਿਆ.` | `ਕੁਰਨੇਲਿਯੁਸ ਨੇ 36 ਈ. ਵਿੱਚ 70 ਹਫ਼ਤਿਆਂ (ਦਾਨੀਏਲ 9:24) ਦੇ ਅਖੀਰ ਵਿੱਚ ਬਪਤਿਸਮਾ ਲਿਆ` | **Dropped `36 C.E.`** + `70 weeks` → **`70 ਕਰੋੜਾਂ` ("70 crores")**! |
| 60 | `columbus` | End of the pre-Columbian period in the Americas 1492 | `ਅਮਰੀਕਾ ਵਿਚ ਪ੍ਰੀ-ਕੋਲੰਬੀਅਨ ਦੀ ਮਿਆਦ 1492` | `ਅਮਰੀਕਾ ਵਿੱਚ ਪ੍ਰੀ-ਕੋਲੰਬੀਅਨ ਕਾਲ ਦਾ ਅੰਤ 1492` | **Dropped `"End of"`** |
| 61 | `declaration_independence` | Declaration of Independence of 13 colonies in America 1776 | `ਅਮਰੀਕਾ ਵਿੱਚ 13 ਕਲੋਨੀਜ਼ ਦੀ ਆਜ਼ਾਦੀ ਦਾ ਐਲਾਨ` | `ਅਮਰੀਕਾ ਵਿੱਚ 13 ਕਾਲੋਨੀਆਂ ਦੀ ਆਜ਼ਾਦੀ ਦਾ ਐਲਾਨ 1776` | **Dropped `1776`** + English `ਕਲੋਨੀਜ਼` |
| 62 | `tischendorf` | Tischendorf discovers the Codex Sinaiticus from the 4th century in 1844 | `ਟਿਸ਼ਚੇਂਦਰਫ ਨੇ 1844 ਵਿਚ ਕਲੋਕਸ ਸਿਨਾਈਟਿਕਸ ਤੋਂ ਕੋਡੈਕਸ ਸਾਈਨੇਟਿਕਸ ਨੂੰ ਖੋਜਿਆ` | `ਟਿਸ਼ੇਨਡੋਰਫ਼ ਨੇ 1844 ਵਿੱਚ ਚੌਥੀ ਸਦੀ ਦਾ ਕੋਡੈਕਸ ਸਿਨਾਈਟੀਕਸ ਲੱਭਿਆ` | **Dropped `"4th century"`** + hallucinated `ਕਲੋਕਸ ਸਿਨਾਈਟਿਕਸ ਤੋਂ` |
| 65 | `watchtower` | First issue of “Zion’s Watch Tower and Herald of Christ’s Presence” published in 1879 | `ਸੀਯੋਨ ਦੇ ਵਾਚ ਵਾਚ ਟਾਵਰ ਅਤੇ ਮਸੀਹ ਦੀ ਮੌਜੂਦਗੀ ਦਾ ਆਖ਼ਰੀ ਅੰਕ 1879 ਵਿਚ ਪ੍ਰਕਾਸ਼ਤ ਹੋਇਆ ਹੈ` | `“ਜ਼ਿਓਨਜ਼ ਵਾਚ ਟਾਵਰ ਐਂਡ ਹੈਰਲਡ ਆਫ਼ ਕ੍ਰਾਈਸਟਸ ਪ੍ਰੈਜ਼ੈਂਸ” ਦਾ ਪਹਿਲਾ ਅੰਕ 1879 ਵਿੱਚ ਪ੍ਰਕਾਸ਼ਿਤ ਹੋਇਆ` | **`"First issue"` inverted to `ਆਖ਼ਰੀ ਅੰਕ` ("last issue")** + duplicated `ਵਾਚ ਵਾਚ` |
| 66 | `jehovahs_witnesses` | The Bible Students adopt a new name – Jehovah’s Witnesses (Isaiah 43:10, 12) in Columbus, Ohio, 1931 | `ਬਾਈਬਲ ਸਟੂਡੈਂਟਸ ਨੇ ਇਕ ਨਵਾਂ ਨਾਮ - ਯਹੋਵਾਹ ਦੇ ਗਵਾਹ (ਯਸਾਯਾਹ 43:10, 12) ਕੋਲੰਬਸ ਵਿਚ ਓਹੀਓ, 1931 ਵਿਚ` | `ਬਾਈਬਲ ਵਿਦਿਆਰਥੀਆਂ ਨੇ ਇੱਕ ਨਵਾਂ ਨਾਮ ਅਪਣਾਇਆ – ਯਹੋਵਾਹ ਦੇ ਗਵਾਹ (ਯਸਾਯਾਹ 43:10, 12) ਕੋਲੰਬਸ, ਓਹੀਓ ਵਿੱਚ, 1931` | **Dropped `"adopt"`** (sentence has no verb) |
| 68 | `new_world_translation1` | “New World Translation of the Holy Scriptures” released in Manchester, England on June 18, 1960, reintroduces the name Jehovah in many parts of the Bible | `ਨਿ World ਵਰਲਡ ਟ੍ਰਾਂਸਲੇਸ਼ਨ ਆਫ਼ ਦਿ ਹੋਲੀ ਸਕ੍ਰਿਪਚਰਸ ਮੈਨਚੇਸਟਰ ਵਿਚ 1 ਜੂਨ, 1960 ਨੂੰ ਇੰਗਲੈਂਡ ਨੂੰ ਬਾਈਬਲ ਦੇ ਕਈ ਹਿੱਸਿਆਂ ਵਿਚ ਯਹੋਵਾਹ ਨਾਮ ਦੀ ਰਿਹਦਾ ਹੈ` | `“ਪਵਿੱਤਰ ਲਿਖਤਾਂ—ਨਵੀਂ ਦੁਨੀਆਂ ਅਨੁਵਾਦ” 18 ਜੂਨ 1960 ਨੂੰ ਮੈਨਚੈਸਟਰ, ਇੰਗਲੈਂਡ ਵਿੱਚ ਜਾਰੀ ਕੀਤਾ ਗਿਆ, ਜੋ ਬਾਈਬਲ ਦੇ ਕਈ ਹਿੱਸਿਆਂ ਵਿੱਚ ਯਹੋਵਾਹ ਨਾਮ ਨੂੰ ਮੁੜ ਪੇਸ਼ ਕਰਦਾ ਹੈ` | **June 18 → `1 ਜੂਨ`**, untranslated `World`, garbled verb `ਰਿਹਦਾ ਹੈ`, non-NWT title (`jw.org/pa` uses `ਪਵਿੱਤਰ ਲਿਖਤਾਂ—ਨਵੀਂ ਦੁਨੀਆਂ ਅਨੁਵਾਦ`) |
| 69 | `new_world_translation2` | Revised “New World Translation of the Holy Scriptures” released at annual meeting 2013, optimized to be used digitally and online | `ਇਸ ਨੂੰ ਸਲੈਵਲ ਏਜੰਟ ਵਿਖੇ ਜਾਰੀ "ਨਿ World ਵਰਲਡ ਟ੍ਰਾਂਸਲੇਸ਼ਨ" ਨੂੰ ਸੋਧਿਆ ਗਿਆ, ਨੇ ਡਿਜੀਟਡ ਅਤੇ ਆਨਲਾਈਨ ਵਰਤਿਆ` | `ਸੋਧਿਆ “ਪਵਿੱਤਰ ਲਿਖਤਾਂ—ਨਵੀਂ ਦੁਨੀਆਂ ਅਨੁਵਾਦ” 2013 ਦੀ ਸਾਲਾਨਾ ਮੀਟਿੰਗ ਵਿੱਚ ਜਾਰੀ ਕੀਤਾ ਗਿਆ, ਡਿਜੀਟਲ ਅਤੇ ਔਨਲਾਈਨ ਵਰਤੋਂ ਲਈ ਅਨੁਕੂਲਿਤ` | **Dropped `2013`**, `"annual meeting"` → **`ਸਲੈਵਲ ਏਜੰਟ`**, Latin `World` |
| 85 | `persia` | Cyrus the Great, Cambyses II, Darius I 490 B.C.E., Xerxes I 480 B.C.E. (husband of Esther, Daniel 11:2) | `ਸਾਇਰਸ ਮਹਾਨ, ਕਮਾਂਬਿਆਂ II, ਦਾਨੀਏਲ ਮੈਂ 480 ਸਾ.ਯੁ.ਪੂ. (ਦਾਨੀਏਲ 11: 2)` | `ਕੁਰਸ਼ ਮਹਾਨ, ਕੰਬੀਜ਼ ਦੂਜਾ, ਦਾਰਾ ਪਹਿਲਾ 490 ਈ. ਪੂ., ਅਹਸ਼ਵੇਰੋਸ਼ ਪਹਿਲਾ 480 ਈ. ਪੂ. (ਅਸਤਰ ਦਾ ਪਤੀ, ਦਾਨੀਏਲ 11:2)` | **Dropped `Darius I 490 B.C.E., Xerxes I` and `husband of Esther`** + `Darius I` → **`ਦਾਨੀਏਲ ਮੈਂ` ("Daniel I")** |
| 86 | `king_north` | Seleucus I Nicator (v5) Syria to Antiochus III (v10) and Seleucus IV (v18, 19) down to Octavian (v20) and Tiberius (v21-24) | `ਚੋਣ ਕਰਨ ਵਾਲੇ (ਵੀ 5) ਸੀਰੀਆ ਤੋਂ ਐਂਟੀਓਚਸ III (v10) ਅਤੇ ਸੇਲੇਰੂਕਸ IV (V20) ਅਤੇ ਟਾਈਬੇਰੀਅਸ (V20))` | `ਸੇਲਿਊਕਸ ਪਹਿਲਾ ਨਿਕਾਟਰ (ਆਇਤ 5) ਸੀਰੀਆ ਤੋਂ ਐਂਟੀਓਕਸ ਤੀਜੇ (ਆਇਤ 10) ਅਤੇ ਸੇਲਿਊਕਸ ਚੌਥੇ (ਆਇਤ 18, 19) ਤੋਂ ਲੈ ਕੇ ਔਕਟੇਵੀਅਨ (ਆਇਤ 20) ਅਤੇ ਤਿਬੇਰੀਅਸ (ਆਇਤ 21-24) ਤੱਕ` | **Dropped `(v18, 19)`, `Octavian`, `(v21-24)`** + `Seleucus I` → **`ਚੋਣ ਕਰਨ ਵਾਲੇ` ("selectors")** |
| 92 | `king_north2` | Germany with Emperor William I 1871 (v28), 1914 (v29), 1935 (v30b), 1939 (v31a) | `ਸਮਰਾਟ ਵਿਲੀਅਮ I 1871 (V28), 1914 (V29), 1935 (V30B), 1939 (V31))` | `ਸਮਰਾਟ ਵਿਲਹੈਲਮ ਪਹਿਲੇ 1871 (ਆਇਤ 28), 1914 (ਆਇਤ 29), 1935 (ਆਇਤ 30ਬੀ), 1939 (ਆਇਤ 31ਏ) ਨਾਲ ਜਰਮਨੀ` | **Dropped `"Germany with"`** + `31a` → `V31))` |
| 136 | `gog_of_magog` | Attack of Gog of Magog (Ezekiel 38:1, 2, 9-12, 18-23) | `ਗੋਗ ਦੇ ਗੋਗ ਦੇ ਹਮਲੇ (ਹਿਜ਼ਕੀ 38: 1, 9-12, 18-23)` | `ਮਾਗੋਗ ਦੇ ਗੋਗ ਦਾ ਹਮਲਾ (ਹਿਜ਼ਕੀਏਲ 38:1, 2, 9-12, 18-23)` | **Dropped verse `2`** + `Gog of Magog` → **`ਗੋਗ ਦੇ ਗੋਗ` ("Gog of Gog")** (`jw.org/pa`: `ਮਾਗੋਗ ਦਾ ਗੋਗ`) |
| 137 | `sheep_goat` | Earth’s inhabitants are judged, separating sheep and goats (Matthew 25:31-33) | `ਧਰਤੀ ਦੇ ਵਸਨੀਕਾਂ ਦਾ ਨਿਆਂ, ਬੱਕਰੀਆਂ ਨੂੰ ਵੱਖ ਕਰਦਿਆਂ ਕੀਤਾ ਜਾਂਦਾ ਹੈ (ਮੱਤੀ 25: 31-33)` | `ਧਰਤੀ ਦੇ ਵਾਸੀਆਂ ਦਾ ਨਿਆਂ, ਭੇਡਾਂ ਅਤੇ ਬੱਕਰੀਆਂ ਨੂੰ ਵੱਖ ਕਰਨਾ (ਮੱਤੀ 25:31-33)` | **Dropped `"sheep"` (`ਭੇਡਾਂ`)** — only goats mentioned! |
| 157 | `430years_c` | 430 years: Exodus 12:41, Galatians 3:17 | `430 ਸਾਲ: ਕੂਚ 8:41, ਗਲਾਤੀਆਂ 3:17` | `430 ਸਾਲ: ਕੂਚ 12:41, ਗਲਾਤੀਆਂ 3:17` | **Wrong Bible chapter: `12:41` → `8:41`** |
| 158 | `maya_calendar` | Calculated beginning of Maya calendar August 11, 3114 B.C.E. | `11 ਅਗਸਤ, 3114 ਬੀ.ਸੀ. ਦੀ ਗਣਨਾ ਦੀ ਗਣਨਾ ਕੀਤੀ.` | `ਮਾਇਆ ਕੈਲੰਡਰ ਦੀ ਗਣਨਾ ਕੀਤੀ ਸ਼ੁਰੂਆਤ 11 ਅਗਸਤ 3114 ਈ. ਪੂ.` | **Dropped `"beginning of Maya calendar"`** + stuttered `ਦੀ ਗਣਨਾ ਦੀ ਗਣਨਾ ਕੀਤੀ` |
| 160 | `xia-dynasty2_c` | Xia dynasty in China | `ਜ਼ੀਨਾ ਰਾਜਵੰਸ਼ ਚੀਨ ਵਿਚ` | `ਚੀਨ ਵਿੱਚ ਜ਼ੀਆ ਰਾਜਵੰਸ਼` | Corrupted dynasty name `ਜ਼ੀਨਾ` ("Zina") for `Xia` |
| 208 | `Barak` | Barak, Deborah, Jael | `ਬਰਾਕ` | `ਬਾਰਾਕ, ਦਬੋਰਾਹ, ਯਾਏਲ` | **Dropped Deborah and Jael** (exact spellings verified on `jw.org/pa`) |
| 230 | `Augustus` | Augustus | `Augustrubustuss` | `ਔਗਸਟਸ` | Corrupted Latin gibberish `Augustrubustuss` |
| 348 | `Jobab` | Jobab | `ਯੋਆਬ` | `ਯੋਬਾਬ` | **Wrong biblical person**: `ਯੋਆਬ` = **Joab**, not **Jobab** |
| 395 | `OmriTibni` | Omri and Tibni together | `ਆਮਰੀ ਤੇ ਤਿਬਨੀ` | `ਓਮਰੀ ਅਤੇ ਤਿਬਨੀ ਇਕੱਠੇ` | **Dropped `"together"` (`ਇਕੱਠੇ`)** + `ਆਮਰੀ` → `ਓਮਰੀ` |
| 504 | `oxyrhynchus` | Oxyrhynchus Papyri | `ਪਪੀਰੀ ਪਪੀਰੀ` | `ਓਕਸੀਰਿੰਕਸ ਪੈਪਾਈਰੀ` | **Dropped `"Oxyrhynchus"`**, duplicated `ਪਪੀਰੀ ਪਪੀਰੀ` |
| 537 | `revival_le_dynasty_c` | Trịnh lords and Nguyễn lords | `ਮੁੜ ਸੁਰਜੀਤ` | `ਤ੍ਰਿਨ੍ਹ ਲਾਰਡਜ਼ ਅਤੇ ਗੁਯੇਨ ਲਾਰਡਜ਼` | Translated deprecated English `"Revival"` instead of `Trịnh lords and Nguyễn lords` |

---

## 2. Severe Google Translate Blunders & Homonym Traps

| Line | Key | English | Current `text` | Proposed Fix | Issue |
|---:|---|---|---|---|---|
| 3 | `pdf_title` | 6,000 Years of Human History — A Timeline | `6000 ਸਾਲ ਦੇ ਮਨੁੱਖੀ ਇਤਿਹਾਸ ਦੀ ਕਲਪਨਾ ਕੀਤੀ` | `ਮਨੁੱਖੀ ਇਤਿਹਾਸ ਦੇ 6,000 ਸਾਲ — ਇੱਕ ਸਮਾਂ-ਰੇਖਾ` | Legacy `"visualized"` → `ਕਲਪਨਾ ਕੀਤੀ` ("imagined"); missing comma in `6,000` & `Timeline` |
| 11 | `to` | to | `ਨੂੰ` | `ਤੋਂ` | Dative `ਨੂੰ` instead of date-range `ਤੋਂ` (`1513 ਤੋਂ 1473`) |
| 22 | `timespan_judges2` | Time of the judges | `ਜੱਜਾਂ ਦਾ ਸਮਾਂ` | `ਨਿਆਈਆਂ ਦਾ ਸਮਾਂ` | Secular court `ਜੱਜਾਂ` instead of biblical `ਨਿਆਈਆਂ` (`jw.org/pa`) |
| 23 | `temple2` | 479 years until the temple construction – 1 Kings 6:1 | `479 ਸਾਲ ਜਦ ਤਕ ਮੰਦਰ ਦੀ ਉਸਾਰੀ ਤਕ - 1 ਰਾਜਿਆਂ 6: 1` | `ਮੰਦਰ ਦੀ ਉਸਾਰੀ ਤੱਕ 479 ਸਾਲ – 1 ਰਾਜਿਆਂ 6:1` | Garbled `ਜਦ ਤਕ ... ਤਕ` + stray space `6: 1` |
| 24 | `69weeks2` | 69 weeks to the Messiah – Daniel 9:25 | `ਮਸੀਹਾ ਨੂੰ 69 ਹਫ਼ਤੇ ਵਿਚ 69 ਹਫ਼ਤੇ - ਦਾਨੀਏਲ 9:25` | `ਮਸੀਹਾ ਤੱਕ 69 ਹਫ਼ਤੇ – ਦਾਨੀਏਲ 9:25` | Duplicated `69 ਹਫ਼ਤੇ ਵਿਚ 69 ਹਫ਼ਤੇ` |
| 29 | `7times2` | 7 times – 2520 years to the Messianic Kingdom 1914 C.E. (Daniel 4:23) | `1914 ਦੇ 1914 ਦੇ ਰਾਜ ਦੇ 2520 ਸਾਲ 2520 ਸਾਲ 2520 ਸਾਲ ਸੀ. (ਦਾਨੀਏਲ 4:23)` | `7 ਸਮੇਂ – ਮਸੀਹੀ ਰਾਜ 1914 ਈ. ਤੱਕ 2520 ਸਾਲ (ਦਾਨੀਏਲ 4:23)` | Dropped `7 times`, triple stutter `2520 ਸਾਲ`, `ਸੀ.` for `C.E.` |
| 36 | `circumcision` | Circumcision issue at Antioch, conference in Jerusalem c. 49 C.E. | `ਐਂਟੀਆਕ, ਕਾਨਫਰੰਸ 'ਤੇ ਐਂਟੀਓਕ, ਕਾਨਫਰੰਸ ਦਾ ਮੁੱਦਾ ਸੀ. 49 ਸ.` | `ਅੰਤਾਕਿਯਾ ਵਿੱਚ ਸੁੰਨਤ ਦਾ ਮਸਲਾ, ਯਰੂਸ਼ਲਮ ਵਿੱਚ ਸੰਮੇਲਨ ਲਗਭਗ 49 ਈ.` | Dropped `Circumcision` and `Jerusalem`; duplicated `ਐਂਟੀਆਕ/ਕਾਨਫਰੰਸ`; broken `ਸੀ. 49 ਸ.` |
| 39 | `caesarea` | Paul in custody in Caesarea c. 56-58 C.E. | `ਪੌਲੁਸ ਕੈਸਰਿਯਾ ਸੀ ਵਿਚ ਹਿਰਾਸਤ ਵਿਚ ਸੀ. 56-58 ਸੀ.ਈ.ਈ.` | `ਕੈਸਰਿਯਾ ਵਿੱਚ ਪੌਲੁਸ ਕੈਦ ਵਿੱਚ, ਲਗਭਗ 56-58 ਈ.` | Garbled `ਸੀ ਵਿਚ ਹਿਰਾਸਤ ਵਿਚ ਸੀ.` + `ਸੀ.ਈ.ਈ.` |
| 53 | `erasmus` | Greek text of Christian Greek Scriptures published by Desiderius Erasmus of Rotterdam 1516 | `ਗ੍ਰੀਕ ਟੈਕਸਟ ਕ੍ਰਿਸ਼ਚੀਨ ਯੂਨਾਨੀ ਸ਼ਾਸਤਰ ਦਾ ਡੇਨੀਅਰਡੈਮ ਦੇ ਡੀਸਡੀਰੀਅਸ ਐਰਸਮਸ ਦੁਆਰਾ ਪ੍ਰਕਾਸ਼ਤ ਕਰੋ 1516` | `ਰਾਟਰਡਮ ਦੇ ਡਿਜ਼ੀਡੇਰੀਅਸ ਇਰੈਸਮਸ ਦੁਆਰਾ ਈਸਾਈ ਯੂਨਾਨੀ ਲਿਖਤਾਂ ਦਾ ਯੂਨਾਨੀ ਪਾਠ 1516 ਵਿੱਚ ਪ੍ਰਕਾਸ਼ਿਤ ਕੀਤਾ ਗਿਆ` | Garbled city `ਡੇਨੀਅਰਡੈਮ` + imperative `ਪ੍ਰਕਾਸ਼ਤ ਕਰੋ` ("publish!") |
| 58 | `ransom` | Middle of week “sacrifice to cease” Daniel 9:27 | `ਹਫ਼ਤੇ ਦੇ ਮੱਧ "ਬਲੀਦਾਨ ਤੋਂ ਛੁਟਕਾਰਾ ਦੇਣਾ" ਦਾਨੀਏਲ 9:27` | `ਹਫ਼ਤੇ ਦੇ ਵਿਚਕਾਰ “ਬਲੀਦਾਨ ਬੰਦ ਹੋਣਾ” ਦਾਨੀਏਲ 9:27` | Inverted meaning (`ਛੁਟਕਾਰਾ ਦੇਣਾ` = "deliver from" instead of "cease") |
| 70 | `cold_war` | Geopolitical situation labeled “Cold War” 1945-1991 | `ਜਿਓਪੋਲਿਕ ਸਥਿਤੀ ਨੇ "ਕੋਲਡ ਯੁੱਧ" 1945-1991 ਦਾ ਲੇਬਲ ਕੀਤਾ` | `ਭੂ-ਰਾਜਨੀਤਿਕ ਸਥਿਤੀ ਨੂੰ “ਸ਼ੀਤ ਯੁੱਧ” ਕਿਹਾ ਗਿਆ 1945-1991` | Active voice (`ਸਥਿਤੀ ਨੇ ... ਲੇਬਲ ਕੀਤਾ` = "the situation labeled...") + `ਜਿਓਪੋਲਿਕ` |
| 74 | `john` | John writes “Revelation” while exiled on Patmos 96-98 C.E. | `ਜੌਹਨ ਨੇ ਪੈਟਮੋਸ 96-98 C.e 'ਤੇ ਕਾਮੇਡ ਕੀਤੇ ਸਮੇਂ "ਪਰਕਾਸ਼ ਦੀ ਪੋਥੀ" ਲਿਖਦਾ ਹੈ.` | `ਯੂਹੰਨਾ ਨੇ 96-98 ਈ. ਵਿੱਚ ਪਾਤਮੁਸ ਉੱਤੇ ਜਲਾਵਤਨੀ ਸਮੇਂ “ਪਰਕਾਸ਼ ਦੀ ਪੋਥੀ” ਲਿਖੀ` | Garbled `ਕਾਮੇਡ ਕੀਤੇ` for `"exiled"` + `C.e` + `ਜੌਹਨ` |
| 81 | `10plagues` | 1513 B.C.E. Egypt receives 10 plagues | `1513 B.c.e ਮਿਸ ਮਿਸਰ 10 ਬਿਪਤਾਵਾਂ ਪ੍ਰਾਪਤ ਕਰਦਾ ਹੈ` | `1513 ਈ. ਪੂ. ਮਿਸਰ ਉੱਤੇ 10 ਬਿਪਤਾਵਾਂ ਆਈਆਂ` | Stuttered `ਮਿਸ ਮਿਸਰ`, literal `ਪ੍ਰਾਪਤ ਕਰਦਾ ਹੈ`, `B.c.e` |
| 82 | `joseph_sold` | Joseph sold as a slave at the age of 17 – Gen 37:2 | `ਯੂਸੁਫ਼ ਨੇ 17 ਸਾਲ ਦੀ ਉਮਰ ਵਿੱਚ ਗੁਲਾਮ ਵਜੋਂ ਵੇਚਿਆ - ਜੀਨ 37: 2` | `ਯੂਸੁਫ਼ 17 ਸਾਲ ਦੀ ਉਮਰ ਵਿੱਚ ਗ਼ੁਲਾਮ ਵਜੋਂ ਵੇਚਿਆ ਗਿਆ – ਉਤਪਤ 37:2` | **`Gen` → `ਜੀਨ` ("gene")** + active `ਨੇ ... ਵੇਚਿਆ` ("Joseph sold [someone]!") + `37: 2` |
| 83 | `affliction` | 400-year affliction (Acts 7:6) – Ishmael 1913 B.C.E. | `400 ਸਾਲ ਦੇ ਟੂਰਿਸ਼ਟ (ਰਸੂ. 7: 6) - ਇਸ਼ਮਾਏਲ 1913 ਬੀ.ਸੀ..` | `400 ਸਾਲ ਅਤਿਆਚਾਰ (ਰਸੂ. 7:6) – ਇਸ਼ਮਾਏਲ 1913 ਈ. ਪੂ.` | **`affliction` → `ਟੂਰਿਸ਼ਟ` ("tourists"!)**; `jw.org/pa` Acts 7:6 uses `400 ਸਾਲ ਅਤਿਆਚਾਰ` |
| 96 | `time_of_end` | Presence of Christ, Conclusion of the system of things (Matthew 24:3), the last days (2 Timothy 3:1) | `ਮਸੀਹ ਦੀ ਮੌਜੂਦਗੀ, ਜੁਗ ਦੇ ਸੰਜੋਗ (ਮੱਤੀ 24: 3), ਆਖ਼ਰੀ ਦਿਨ (2 ਤਿਮੋਥਿਉਸ 3: 1)` | `ਮਸੀਹ ਦੀ ਹਾਜ਼ਰੀ, ਯੁਗ ਦਾ ਅੰਤ (ਮੱਤੀ 24:3), ਅਖੀਰਲੇ ਦਿਨ (2 ਤਿਮੋਥਿਉਸ 3:1)` | `ਜੁਗ ਦੇ ਸੰਜੋਗ` ("coincidence of the age") + spaces after `:` |
| 98 | `suryavarman2` | King Suryavarman II builds Angkor Wat 1113-1150 | `ਰਾਜਾ ਸਿਆਵੁਰਮਨ II 1113-1150 ਨੂੰ ਐਂਗਕੋਰ ਵਾਟ ਬਣਾਉਂਦਾ ਹੈ` | `ਰਾਜਾ ਸੂਰਿਆਵਰਮਨ ਦੂਜੇ ਨੇ 1113-1150 ਵਿੱਚ ਅੰਗਕੋਰ ਵਾਟ ਬਣਾਇਆ` | Misspelled `ਸਿਆਵੁਰਮਨ` + dative `1113-1150 ਨੂੰ` |
| 99 | `notre-dame` | Notre-Dame de Paris built 1163-1260 | `ਨੋਟਰੇ-ਡੈਮ ਡੀ ਪੈਰਿਸ ਨੇ 1163-1260 ਬਣਾਇਆ` | `ਪੈਰਿਸ ਦਾ ਨੋਟਰੇ-ਡੇਮ 1163-1260 ਵਿੱਚ ਬਣਾਇਆ ਗਿਆ` | Active voice (`ਨੇ ... ਬਣਾਇਆ` = "Notre-Dame built 1163-1260") |
| 101 | `affliction1` | 400-year affliction | `400 ਸਾਲ ਦਾ ਭੋਗ` | `400 ਸਾਲ ਅਤਿਆਚਾਰ` | **`ਭੋਗ` ("enjoyment/funeral ceremony")** instead of `ਅਤਿਆਚਾਰ` |
| 103 | `Lots_daughters` | Daughters of Lot | `ਬਹੁਤੀਆਂ ਦੀਆਂ ਧੀਆਂ` | `ਲੂਤ ਦੀਆਂ ਧੀਆਂ` | **Homonym trap `Lot` → `ਬਹੁਤੀਆਂ` ("many")** instead of `ਲੂਤ` (cf. L102) |
| 115 | `lachish_reliefs` | Lachish reliefs c. 681 B.C.E. | `ਲਾਸ਼ਿਸ਼ ਰਾਹਤ ਸੀ. 681 b.c.e.` | `ਲਾਕੀਸ਼ ਰਾਹਤ ਚਿੱਤਰ ਲਗਭਗ 681 ਈ. ਪੂ.` | **`reliefs` → `ਰਾਹਤ` ("disaster relief")** + misspelled `ਲਾਸ਼ਿਸ਼` + `ਸੀ.` + `b.c.e.` |
| 118 | `epic_gilgamesh` | Epic of Gilgamesh (Sîn-lēqi-unninni) | `ਗਿਲਗਮੇਸ਼ ਦਾ ਮੁੱਲ (Sîn-lēqi-unninnni)` | `ਗਿਲਗਾਮੇਸ਼ ਦਾ ਮਹਾਂਕਾਵਿ (ਸੀਨ-ਲੇਕੀ-ਉੱਨੀਨੀ)` | **`Epic` → `ਮੁੱਲ` ("price/value")** + untranslated `(Sîn-lēqi-unninnni)` (extra `n`) |
| 130 | `Ashoka` | Ashoka (c. 304-232 B.C.E.) promotes Buddhism | `ਅਸ਼ੋਕਾ (ਸੀ. 304-232 ਬੀ.ਸੀ.) ਬੁੱਧ ਨੂੰ ਉਤਸ਼ਾਹਤ ਕਰਦਾ ਹੈ` | `ਅਸ਼ੋਕ (ਲਗਭਗ 304-232 ਈ. ਪੂ.) ਬੁੱਧ ਧਰਮ ਦਾ ਪ੍ਰਚਾਰ ਕਰਦਾ ਹੈ` | `ਬੁੱਧ ਨੂੰ ਉਤਸ਼ਾਹਤ` ("encourages the Buddha") + `ਸੀ.` + `ਬੀ.ਸੀ.` |
| 132 | `Angloamerica2` | The Anglo-American World Power is symbolized by the feet of iron mixed with clay in the prophecy in Daniel 2:33, 41-43 | `ਐਂਗਲੋ-ਅਮੈਰੀਕਨ ਲੂਣ ਦੇ ਚਰਨਾਂ ਨਾਲ ਸਿੰਕ ਕੀਤਾ ਗਿਆ ਹੈ ਦਾਨੀਏਲ 2:33, 41-43 ਵਿਚ ਭਵਿੱਖਬਾਣੀ ਵਿਚ ਮਿਲਾਇਆ ਗਿਆ ਹੈ` | `ਐਂਗਲੋ-ਅਮਰੀਕੀ ਵਿਸ਼ਵ ਸ਼ਕਤੀ ਦਾਨੀਏਲ 2:33, 41-43 ਦੀ ਭਵਿੱਖਬਾਣੀ ਵਿੱਚ ਮਿੱਟੀ ਨਾਲ ਮਿਲੇ ਲੋਹੇ ਦੇ ਪੈਰਾਂ ਦੁਆਰਾ ਦਰਸਾਈ ਗਈ ਹੈ` | **Gibberish**: `ਲੂਣ ਦੇ ਚਰਨਾਂ ਨਾਲ ਸਿੰਕ` ("synced with feet of salt"!) + dropped `"World Power"` |
| 140 | `millennium` | God’s Kingdom begins its 1000-year reign (Revelation 5:9, 10; 20:4, 6) | `ਪਰਮੇਸ਼ੁਰ ਦਾ ਰਾਜ ਇਸ ਦੇ 1000-ਸਾਲ ਦੇ ਰਾਜ ਸ਼ੁਰੂ ਕਰਦਾ ਹੈ (ਪਰਕਾਸ਼ ਦੀ ਪੋਥੀ 5: 9, 10; 20: 4, 6)` | `ਪਰਮੇਸ਼ੁਰ ਦਾ ਰਾਜ ਆਪਣਾ 1000-ਸਾਲਾ ਰਾਜ ਸ਼ੁਰੂ ਕਰਦਾ ਹੈ (ਪਰਕਾਸ਼ ਦੀ ਪੋਥੀ 5:9, 10; 20:4, 6)` | Broken `ਇਸ ਦੇ ... ਰਾਜ` + spaces after `:` |
| 141 | `great_crowd` | A great crowd survives Armageddon (Revelation 7:9, 14; Psalm 37:9-11) | `ਇਕ ਵੱਡੀ ਭੀੜ ਆਰਮਾਗੇਡਨ ਤੋਂ ਜੀਉਂਦੀ ਹੈ (ਪਰਕਾਸ਼ ਦੀ ਪੋਥੀ 7: 9, 14; ਜ਼ਬੂਰਾਂ ਦੀ ਪੋਥੀ 37: 9-11)` | `ਇੱਕ ਵੱਡੀ ਭੀੜ ਆਰਮਾਗੇਡਨ ਵਿੱਚੋਂ ਬਚ ਨਿਕਲਦੀ ਹੈ (ਪਰਕਾਸ਼ ਦੀ ਪੋਥੀ 7:9, 14; ਜ਼ਬੂਰ 37:9-11)` | Literal `"lives"` (`ਜੀਉਂਦੀ ਹੈ`) instead of `"survives"` + spaces after `:` |
| 142 | `world_population` | World population in billions in the last 2000 years | `ਪਿਛਲੇ 2000 ਸਾਲਾਂ ਵਿੱਚ ਅਰਬਾਂ ਦੀ ਵਿਸ਼ਵ ਆਬਾਦੀ` | `ਪਿਛਲੇ 2000 ਸਾਲਾਂ ਵਿੱਚ ਅਰਬਾਂ ਵਿੱਚ ਵਿਸ਼ਵ ਆਬਾਦੀ` | `ਅਰਬਾਂ ਦੀ` ("population of Arabs/billions") instead of `ਅਰਬਾਂ ਵਿੱਚ` ("in billions") |
| 153 | `Al-Khwarizmi` | al-Khwarizmi writes Al-Jabr (Algebra) | `ਅਲ-ਜੇਵਰਮੀਜ਼ ਗਲਤ ਲਿਖਦਾ ਹੈ (ਅਲਜਬਰਾ)` | `ਅਲ-ਖ਼ਵਾਰਜ਼ਮੀ ਅਲ-ਜਬਰ (ਅਲਜਬਰਾ) ਲਿਖਦਾ ਹੈ` | **`Al-Jabr` → `ਗਲਤ ਲਿਖਦਾ ਹੈ` ("writes wrong"!)** + garbled `ਅਲ-ਜੇਵਰਮੀਜ਼` |
| 156 | `life-expectancy` | Life expectancy 75 years | `75 ਸਾਲ ਦੀ ਉਮਰ` | `ਔਸਤ ਉਮਰ 75 ਸਾਲ` *(or `ਜੀਵਨ ਸੰਭਾਵਨਾ 75 ਸਾਲ`)* | Truncated to `"age 75 years"` (missing `"Life expectancy"`) |
| 159 | `xia-dynasty2` | c. 2070 – c. 1600 B.C.E.; era first alluded to during the Western Zhou period | `ਸੀ. 2070 - ਸੀ. 1600 ਬੀ.ਸੀ. ਯੁੱਗ ਨੇ ਪਹਿਲਾਂ ਪੱਛਮੀ ਜ਼ੌਵ ਦੀ ਮਿਆਦ ਦੇ ਦੌਰਾਨ ਸੰਕੇਤ ਕੀਤਾ` | `ਲਗਭਗ 2070 – ਲਗਭਗ 1600 ਈ. ਪੂ.; ਇਸ ਯੁਗ ਦਾ ਪਹਿਲਾ ਜ਼ਿਕਰ ਪੱਛਮੀ ਜ਼ੌ ਕਾਲ ਦੌਰਾਨ ਮਿਲਦਾ ਹੈ` | Active `"the era hinted"` (`ਯੁੱਗ ਨੇ ... ਸੰਕੇਤ ਕੀਤਾ`) + `ਸੀ.` + `ਬੀ.ਸੀ.` |
| 162 | `joseph_jacob_reunited` | Joseph and Jacob reunited in Egypt – 1728 B.C.E. (Gen 45:11; 47:9) | `ਜੋਸਫ਼ ਅਤੇ ਯਾਕੂਬ ਨੇ ਮਿਸਰ ਵਿੱਚ ਮੁੜ ਜੁੜਿਆ ਹੋਇਆ - 1728 b.c.e. (ਜਨਰਲ 45:11; 47: 9)` | `ਯੂਸੁਫ਼ ਅਤੇ ਯਾਕੂਬ ਮਿਸਰ ਵਿੱਚ ਦੁਬਾਰਾ ਮਿਲੇ – 1728 ਈ. ਪੂ. (ਉਤਪਤ 45:11; 47:9)` | **`Gen` → `ਜਨਰਲ` ("General")** + ungrammatical `ਨੇ ... ਮੁੜ ਜੁੜਿਆ ਹੋਇਆ` + `b.c.e.` + `47: 9` |
| 179 | `tribulation` | The Great Tribulation (Mark 13:19; Daniel 12:1; Matt 24:21, 22) | `ਮਹਾਂਕਸ਼ਟ (ਮਰਕੁਸ 13:19; ਦਾਨੀਏਲ 12: 1; ਮੈਟ 24:21, 22)` | `ਮਹਾਂਕਸ਼ਟ (ਮਰਕੁਸ 13:19; ਦਾਨੀਏਲ 12:1; ਮੱਤੀ 24:21, 22)` | **`Matt` → `ਮੈਟ` ("mat")** + `12: 1` |
| 244 | `Lot` | Lot | `ਬਹੁਤ` | `ਲੂਤ` | **Homonym trap `Lot` → `ਬਹੁਤ` ("many / a lot")** |
| 270 | `Milcah1` | Uz, Buz, Kemuel, | `ਉਜ਼, ਬਜ, ਕੁਮੂ,` | `ਊਜ਼, ਬੂਜ਼, ਕਮੂਏਲ,` | Truncated `Kemuel` → `ਕੁਮੂ` |
| 271 | `Milcah2` | Chesed, Hazo, | `ਚੇਤ, ਹਜ਼ੋ,` | `ਕਸਦ, ਹਜ਼ੋ,` | **`Chesed` → `ਚੇਤ`** (Punjabi calendar month Chet!) |
| 272 | `Milcah3` | Pildash, Jidlaph | `ਪੋਲੀਸ਼, ਜੇਡਲਫ` | `ਪਿਲਦਾਸ਼, ਯਿਦਲਾਫ਼` | **`Pildash` → `ਪੋਲੀਸ਼` ("Polish")** |
| 282 | `Shammah` | Shammah | `ਸ਼ਮ੍ਮ੍ਮ੍ਫ` | `ਸ਼ੰਮਾਹ` | Corrupted Gurmukhi conjunct stack `ਸ਼ਮ੍ਮ੍ਮ੍ਫ` |
| 284 | `Adah` | Adah | `ਅਦਹਿਮ` | `ਅਦਾਹ` | Garbled `ਅਦਹਿਮ` |
| 287 | `Omar` | Omar | `ਉਮਰ` | `ਓਮਾਰ` | **Homonym trap**: `ਉਮਰ` = `"age/lifespan"` |
| 288 | `Zepho` | Zepho | `ਸਫ਼ਾ` | `ਜ਼ਫ਼ੋ` | **Homonym trap**: `ਸਫ਼ਾ` = `"page"` |
| 294 | `Jeush` | Jeush | `ਯਸ਼ੋ` | `ਯਊਸ਼` | Garbled `ਯਸ਼ੋ` |
| 318 | `Heth` | Heth | `ਉਹ` | `ਹੇਥ` | **Pronoun trap**: `ਉਹ` = `"he / that"`! |
| 324 | `Sinite` | Sinite | `ਸਿਤਾ` | `ਸੀਨੀ` | Garbled `ਸਿਤਾ` ("Sita") |
| 326 | `Zemarite` | Zemarite | `ਜ਼ਹਾਜ਼ਰ` | `ਜ਼ਮਾਰੀ` | Garbled `ਜ਼ਹਾਜ਼ਰ` |
| 339 | `Sheleph` | Sheleph | `ਸ਼ੈਲਫ` | `ਸ਼ੇਲਫ਼` | **Homonym trap**: `ਸ਼ੈਲਫ` = `"shelf"` |
| 352 | `Elam_fn` | 4) Elamites: Ezra 4:9 | `4) ਇਲਤੀਮ: ਅਜ਼ਰਾ 4: 9` | `4) ਏਲਾਮੀ: ਅਜ਼ਰਾ 4:9` | Garbled `ਇਲਤੀਮ` + `4: 9` |
| 353 | `Asshur_fn` | 5) Assyrians: Ezekiel 27:23 | `5) ਅੱਸ਼ੂਖ: ਹਿਜ਼ਕੀਏਲ 27:23` | `5) ਅੱਸ਼ੂਰੀ: ਹਿਜ਼ਕੀਏਲ 27:23` | Garbled `ਅੱਸ਼ੂਖ` |
| 356 | `Edom_fn` | 8) Edomites: Numbers 20:14-17 | `8) ਐਡੋਮੀਟਸ: ਨੰਬਰ 20: 14-17` | `8) ਅਦੋਮੀ: ਗਿਣਤੀ 20:14-17` | **`Numbers` → `ਨੰਬਰ` ("number")** (`jw.org/pa`: `ਗਿਣਤੀ`) + `ਐਡੋਮੀਟਸ` + `20: 14-17` |
| 359 | `Midian_fn` | 11) Midianites: Numbers 31:2, 3 | `11) ਮਿਦਯਿਨਾਈਟਸ: ਨੰਬਰ 31: 2, 3` | `11) ਮਿਦਯਾਨੀ: ਗਿਣਤੀ 31:2, 3` | **`Numbers` → `ਨੰਬਰ` ("number")** + `ਮਿਦਯਿਨਾਈਟਸ` + `31: 2, 3` |
| 366 | `Lud_fn` | 17) Lydians: 1 Chronicles 1:17 | `17) ਲਿੰਦੇ ਲੋਕ: 1 ਇਤਹਾਸ 1:17` | `17) ਲੂਦੀ: 1 ਇਤਹਾਸ 1:17` *(or `ਲੀਦੀਅਨ`)* | Garbled `ਲਿੰਦੇ ਲੋਕ` |
| 377 | `Zillah` | Zillah | `ਜ਼ਿਲ੍ਹਾ` | `ਜ਼ਿੱਲਾਹ` | **Homonym trap**: `ਜ਼ਿਲ੍ਹਾ` = `"administrative district"` |
| 500 | `Galba-Otho-Vitellius` | Galba, Otho and Vitellius (Year of the Four Emperors) | `ਗੈਲਬਾ, ਓਥੋ ਅਤੇ ਵਿਟੇਲਿਸ (ਚਾਰ ਸ਼ਹਿਣਵੇਂ) ਦਾ ਸਾਲ)` | `ਗਾਲਬਾ, ਓਥੋ ਅਤੇ ਵਿਟੇਲੀਅਸ (ਚਾਰ ਸਮਰਾਟਾਂ ਦਾ ਸਾਲ)` | Garbled `ਚਾਰ ਸ਼ਹਿਣਵੇਂ` + mismatched parenthesis `)... )` |
| 509 | `southern-song_c` | Southern Song | `ਦੱਖਣੀ ਗਾਣਾ` | `ਦੱਖਣੀ ਸੋਂਗ` | **Homonym trap `Song` → `ਗਾਣਾ` ("music song")** |
| 510 | `northern-song_c` | Northern Song | `ਉੱਤਰੀ ਗਾਣਾ` | `ਉੱਤਰੀ ਸੋਂਗ` | **Homonym trap `Song` → `ਗਾਣਾ` ("music song")** |
| 522 | `northern-dynasties_c` | Northern dynasties | `ਉੱਤਰੀ ਰੋਗਾਸਤ` | `ਉੱਤਰੀ ਰਾਜਵੰਸ਼` | Garbled `ਰੋਗਾਸਤ` |
| 523 | `southern-dynasties_c` | Southern dynasties | `ਦੱਖਣੀ ਡਾਇਨਾਸਟਰਸ` | `ਦੱਖਣੀ ਰਾਜਵੰਸ਼` | Garbled English `ਡਾਇਨਾਸਟਰਸ` |
| 532 | `Mamluk_c` | Mamluk Sultanate | `Mamluk ਸਵੱਛਣਨ` | `ਮਮਲੂਕ ਸਲਤਨਤ` | Untranslated `Mamluk` + garbled `ਸਵੱਛਣਨ` |
| 536 | `le_dynasty_c` | Lê dynasty | `ਲਾ ਰੰਗਾਨਾਸਟੀ` | `ਲੇ ਰਾਜਵੰਸ਼` | Garbled `ਲਾ ਰੰਗਾਨਾਸਟੀ` |
| 539 | `vandals_c` | Vandals | `ਭੰਨਤੋੜ ਕਰਦੇ ਹਨ` | `ਵੈਂਡਲ` | **Homonym trap**: `"they commit vandalism"` instead of the Germanic tribe |

---

## 3. Untranslated English/Latin, Mid-Word Latin Glitches, Footnotes (`*_fn`) & Foreign Proper Names

### A. Mid-Word Latin Glitches & Untranslated Standalone Entries (23 rows)

| Line | Key | English | Current `text` | Proposed Fix | Issue |
|---:|---|---|---|---|---|
| 14 | `temple1` | Nisan 1513 B.C.E. to Ziv 1034 B.C.E. | `NISAN 1513 B.c.e. ZIV 1034 B.c.e.` | `ਨੀਸਾਨ 1513 ਈ. ਪੂ. ਤੋਂ ਜ਼ਿਵ 1034 ਈ. ਪੂ.` | Untranslated English (`NISAN`, `B.c.e.`, `ZIV`) + dropped `to` |
| 51 | `vulgate` | Vulgate completed by Jerome (Latin translation of the Bible) c. 405 C.E. | `ਵੁਲਗੇਟ Jerome (ਬਾਈਬਲ ਦਾ ਲਾਤੀਨੀ ਅਨੁਵਾਦ) C. 405 ਸੀ.ਈ.` | `ਜੇਰੋਮ ਦੁਆਰਾ ਵੁਲਗੇਟ ਪੂਰੀ ਕੀਤੀ ਗਈ (ਬਾਈਬਲ ਦਾ ਲਾਤੀਨੀ ਅਨੁਵਾਦ) ਲਗਭਗ 405 ਈ.` | Untranslated `Jerome`, `C.`, missing `"completed by"` |
| 78 | `confucius` | Confucius c. 551–c. 479 B.C.E. | `ਕਨਫਿ ius ਸ਼ਿਕਸ C.551-C.479 B.c.e.` | `ਕਨਫ਼ਿਊਸ਼ੀਅਸ ਲਗਭਗ 551 – ਲਗਭਗ 479 ਈ. ਪੂ.` | **Mid-word Latin `ius`** + `C.` + `B.c.e.` |
| 79 | `hijrah` | Hijrah – Journey from Mecca to Medina, July 16, 622 | `ਹਾਈਜਰਾ - ਯਾਤਰਾ ਮੈਲਕਾ ਟੂ ਮਿਡਿਨਾ 16 ਜੁਲਾਈ 622` | `ਹਿਜਰਾ – ਮੱਕੇ ਤੋਂ ਮਦੀਨੇ ਦੀ ਯਾਤਰਾ, 16 ਜੁਲਾਈ 622` | Untranslated `ਟੂ` (`"to"`), garbled `ਮੈਲਕਾ` |
| 127 | `wu-zhou` | 690-705 Wu Zhou | `690-705 wh zhou` | `690-705 ਵੂ ਜ਼ੌ` *(or `ਵੂ ਝੌ`)* | Untranslated + typo `wh zhou` |
| 133 | `Manetho` | Manetho writes Aegyptiaca | `Menetho aygytica ਲਿਖਦਾ ਹੈ` | `ਮਾਨੇਥੋ ਏਜਿਪਟੀਆਕਾ ਲਿਖਦਾ ਹੈ` | Untranslated + misspelled `Menetho aygytica` |
| 135 | `peace_security` | “Peace and security!” (1 Thessalonians 5:3, this is one possibility, QfR 26/2, 25/11) | `"ਸ਼ਾਂਤੀ ਅਤੇ ਸੁਰੱਖਿਆ!" (1 ਥੱਸਲੁਨੀਕੀਆਂ 5:3, ਇਹ ਇੱਕ ਸੰਭਾਵਨਾ ਹੈ, QfR 26/2, 25/11)` | `"ਸ਼ਾਂਤੀ ਅਤੇ ਸੁਰੱਖਿਆ!" (1 ਥੱਸਲੁਨੀਕੀਆਂ 5:3, ਇਹ ਇੱਕ ਸੰਭਾਵਨਾ ਹੈ, ਪਾਠਕਾਂ ਵੱਲੋਂ ਸਵਾਲ 26/2, 25/11)` *(or keep `QfR` — see PA-3)* | Untranslated `QfR` |
| 149 | `Dionysius_Exiguus` | Dionysius Exiguus, inventor of Anno Domini | `ਡਾਇਨੋਇਸਿਅਸ ਐਕਸਿਗੁਆਸ, ਐਨਨੋ ਡੋਮਿਮੀ ਦਾ ਖੋਜੀ` | `ਡਾਇਓਨੀਸੀਅਸ ਐਕਜ਼ੀਗੁਅਸ, ਐਨੋ ਡੋਮਿਨੀ ਦਾ ਖੋਜੀ` | Misspelled `ਐਨਨੋ ਡੋਮਿਮੀ` |
| 151 | `ur3` | Ur III Dynasty 𒋀𒀕𒆠 | `Ur III Dynasty 𒋀𒀕𒆠` | `ਊਰ III ਰਾਜਵੰਸ਼ 𒋀𒀕𒆠` | Untranslated `Ur III Dynasty` (preserve `𒋀𒀕𒆠`!) |
| 152 | `hammurabi` | Hammurabi 𒄩𒄠𒈬𒊏𒁉 | `Hammurabi 𒄩𒄠𒈬𒊏𒁉` | `ਹੰਮੁਰਾਬੀ 𒄩𒄠𒈬𒊏𒁉` | Untranslated `Hammurabi` (preserve `𒄩𒄠𒈬𒊏𒁉`!) |
| 167 | `nguyen_dynasty_c` | Nguyễn | `Nguyễn` | `ਗੁਯੇਨ` *(or `ਨਗੁਏਨ`)* | Untranslated Vietnamese `Nguyễn` |
| 173 | `francia` | c. 481/509 – 843, Merovingian until 751, then Carolingian | `c. 481/509 - 843, ਮੇਰੋਵਿੰਗੀਅਨ 751 ਤੱਕ, ਫਿਰ ਕੈਰੋਲਿੰਗੀਅਨ` | `ਲਗਭਗ 481/509 – 843, ਮੇਰੋਵਿੰਗੀਅਨ 751 ਤੱਕ, ਫਿਰ ਕੈਰੋਲਿੰਗੀਅਨ` | Untranslated `c.` |
| 209 | `Gideon` | Gideon | `ਗਿਦਾ on ਨ` | `ਗਿਦਾਊਨ` | **Mid-word Latin `on`** (`jw.org/pa`: `ਗਿਦਾਊਨ`) |
| 242 | `Reumah` | Reumah | `Reumah` | `ਰਊਮਾਹ` | Untranslated English |
| 252 | `Zilpah` | Zilpah | `Zilpah` | `ਜ਼ਿਲਪਾਹ` | Untranslated English |
| 253 | `Reuben` | Reuben | `ਰ ub ਬੇਨ` | `ਰਊਬੇਨ` | **Mid-word Latin `ub`** (`jw.org/pa`: `ਰਊਬੇਨ`) |
| 311 | `Ishbak` | Ishbak | `Ishbak` | `ਯਿਸ਼ਬਾਕ` | Untranslated English |
| 319 | `Jebusite` | Jebusite | `Jebusite` | `ਯਬੂਸੀ` | Untranslated English (`jw.org/pa`: `ਯਬੂਸੀ`) |
| 334 | `Lud` | Lud | `Lud` | `ਲੂਦ` | Untranslated English |
| 502 | `covid19` | Covid-19 | `COVID-19` | `ਕੋਵਿਡ-19` | Untranslated English `COVID-19` |
| 514 | `Newton` | Isaac Newton | `ਆਈਸੈਕ ਨਿ ton ਟਨ` | `ਆਈਜ਼ੈਕ ਨਿਊਟਨ` | **Mid-word Latin `ton`** |

### B. Remaining Footnotes Cluster (L349–L369; 13 rows here + 5 in Section 2 = 18/20 footnotes flagged)

*(Rows L352, L353, L356, L359, L366 are listed in Section 2 for severe garbles/`ਨੰਬਰ`. All 14 footnotes with `:` + space need `:\s+` removed.)*

| Line | Key | Current `text` | Proposed Fix | Issues |
|---:|---|---|---|---|
| 349 | `Ham_fn` | `1) ਮਿਸਰ ਦੇ ਲੋਕ: ਜ਼ਬੂਰ 105: 23` | `1) ਮਿਸਰੀ: ਜ਼ਬੂਰ 105:23` | Stray space `105: 23`; verbose `ਮਿਸਰ ਦੇ ਲੋਕ` |
| 350 | `Canaan_fn` | `2) ਕਨਾਨੀ ਲੋਕ: ਯਹੋਸ਼ੁਆ 13: 3` | `2) ਕਨਾਨੀ: ਯਹੋਸ਼ੁਆ 13:3` | Stray space `13: 3` |
| 351 | `Aram_fn` | `3) ਅਰਾਮੀਨਜ਼: ਹੋਸ਼ੇਆ 12:12` | `3) ਅਰਾਮੀ: ਹੋਸ਼ੇਆ 12:12` | English `-eans` transliteration `ਅਰਾਮੀਨਜ਼` |
| 354 | `Casluh_fn` | `6) ਫਿਲਿਸਤੀਆਂ: 1 ਇਤਹਾਸ 1:12` | `6) ਫ਼ਲਿਸਤੀ: 1 ਇਤਹਾਸ 1:12` | Oblique plural `ਫਿਲਿਸਤੀਆਂ` |
| 355 | `Cush_fn` | `7) ਈਥੋਪੀਅਨ [ਕੁਸ਼ਾਈਟ]: 2 ਰਾਜਿਆਂ 19: 9` | `7) ਈਥੋਪੀਅਨ [ਕੂਸ਼ੀ]: 2 ਰਾਜਿਆਂ 19:9` | English `-ite` `ਕੁਸ਼ਾਈਟ` + `19: 9` |
| 357 | `Moab_fn` | `9) ਮੋਆਬੀ ਨੇ: ਬਿਵਸਥਾ ਸਾਰ 23: 3, 4` | `9) ਮੋਆਬੀ: ਬਿਵਸਥਾ ਸਾਰ 23:3, 4` | Stray ergative particle `ਨੇ` + `23: 3, 4` |
| 358 | `Ammon_fn` | `10) ਅਮੋਨੀਟਸ: ਯਹੋਸ਼ੁਆ 12: 2` | `10) ਅੱਮੋਨੀ: ਯਹੋਸ਼ੁਆ 12:2` | English `-ites` `ਅਮੋਨੀਟਸ` + `12: 2` |
| 360 | `Amalek_fn` | `12) ਅਮਾਲੇਕੀਟਸ: 1 ਸਮੂਏਲ 15: 2` | `12) ਅਮਾਲੇਕੀ: 1 ਸਮੂਏਲ 15:2` | English `-ites` `ਅਮਾਲੇਕੀਟਸ` + `15: 2` |
| 361 | `Teman_fn` | `13) ਤੈਮਾਇਟਸ: ਅੱਯੂਬ 42: 7` | `13) ਤੇਮਾਨੀ: ਅੱਯੂਬ 42:7` | English `-ites` `ਤੈਮਾਇਟਸ` + `42: 7` |
| 362 | `Sidon_fn` | `14) ਸਿਰੋਨੀਅਨਸ: ਜ਼ਕਰਯਾਹ 9: 2` | `14) ਸੀਦੋਨੀ: ਜ਼ਕਰਯਾਹ 9:2` | Garbled English `ਸਿਰੋਨੀਅਨਸ` + `9: 2` |
| 363 | `Heth_fn` | `15) ਹਿੱਟਾਈਟਸ: ਉਤਪਤ 15:20` | `15) ਹਿੱਤੀ: ਉਤਪਤ 15:20` | English `-ites` `ਹਿੱਟਾਈਟਸ` |
| 364 | `Jebusite_fn` | `16) ਯਬੂਸੀ ਲੋਕ: ਯਹੋਸ਼ੁਆ 15:63` | `16) ਯਬੂਸੀ: ਯਹੋਸ਼ੁਆ 15:63` | Align concise demonyn `ਯਬੂਸੀ` |
| 367 | `Ishmael_fn` | `18) ਇਸ਼ਮਾਇਟਸ: ਉਤਪਤ 37:27` | `18) ਇਸ਼ਮਾਏਲੀ: ਉਤਪਤ 37:27` | English `-ites` `ਇਸ਼ਮਾਇਟਸ` |
| 368 | `Amorite_fn` | `19) ਅਮੋਰਾਈਟਸ: ਨਿਆਈਆਂ 6:10` | `19) ਅਮੋਰੀ: ਨਿਆਈਆਂ 6:10` | English `-ites` `ਅਮੋਰਾਈਟਸ` |
| 369 | `Hivite_fn` | `20) ਹਿੱਵੀ [ਗਿਬਓਨ]: ਯਹੋਸ਼ੁਆ 9: 3, 7` | `20) ਹਿੱਵੀ [ਗਿਬਓਨ]: ਯਹੋਸ਼ੁਆ 9:3, 7` | Stray space `9: 3, 7` |

*(Note: L353/352/356/359/366 bring the total in Section 3 to 36 rows if L349–369 non-Section-2 footnotes are 15 + 21 in 3A = 36.)*

---

## 4. Era Markers, Circa (`c.`), Verse Markers & JW Punjabi NWT Consistency (73 rows)

### A. Conflicting & Broken Era Markers (44 rows; incl. `L5` `checked=True` & `L457–L461`)
Verified against `jw.org/pa` (Punjabi *New World Translation* / Appendix B9):
- Official JW Punjabi NWT era abbreviations are **`ਈ. ਪੂ.`** (`ਈਸਾ ਪੂਰਵ`, seen in `L457–L461` as `ਈ.\u2009ਪੂ.`) and **`ਈ.`** (`ਈਸਵੀ`, seen in `L462–L463` `70 ਈ.`, `1914-1918 ਈ.`), while **`ਸਾ.ਯੁ.ਪੂ.`** (`ਸਾਧਾਰਣ ਯੁਗ ਪੂਰਵ`) also appears in some JW Punjabi texts.
- However, **`L5` (`BCE`, `checked=True`, `notes='appendix B9'`)** currently uses **`ਬੀ.ਸੀ.ਈ.`** and `L6` (`CE`) uses **`ਸੀ.ਈ.`**, while unchecked rows mix **10+ incompatible variants**:
  - **Double-period/spaced secular `BC`:** `ਬੀ.ਸੀ..` (`L13`, `L20`, `L26`, `L27`, `L42`, `L76`, `L114`, `L116`, `L161`), `ਬੀ.ਸੀ.` (`L21`, `L106`, `L107`, `L109–111`, `L113`, `L120–122`, `L129`, `L130`, `L466`), `ਬੀ. ਸੀ.` (`L44`), `ਬੀਸੀ` (`L123`).
  - **Raw/misspelled Latin:** `b.c.e.` (`L45`, `L105`, `L467`), `b.c.e.e.` (`L80`), `C.e.` (`L30`, `L35`, `L40`), `ਐਡ` for `AD` (`L73`).
  - **Broken Punjabi `CE`:** `ਸੀ.ਈ.ਈ.` (`L38`, `L77`, `L112`, `L148` — double `ਈ`), `ਸੀ.` (`L37`, `L49`), `ਈਸਵੀ` (`L57`), `ਸਾ.ਯੁ.ਪੂ.` (`L43`), `ਸਾ.ਯੁ.` (`L41`, `L123–125`, `L468–L470`).
  - **Bogus `C.E.` added where English has none:** `L30 ww1` (`1914-1918 C.e.`), `L31 ww2` (`1939-1945 ਸੀ.ਈ.`), `L77 mohammed` (`570-632 ਸੀ.ਈ.ਈ.`), `L145 mongol_empire` (`1206 - 1294 ਸੀ.ਈ.`).
  - **Thin space `\u2009` in `L457–L461` (`607 ਈ.\u2009ਪੂ.`..`63 ਈ.\u2009ਪੂ.`):** copied from `jw.org/pa` Appendix B9; decide whether to keep `\u2009` or normalize to a standard space (`607 ਈ. ਪੂ.`).

### B. Broken Circa (`c.` → `ਸੀ.`) & Verse (`(v5)`) Markers (19 rows)
- **Circa `c.` translated literally as letter `"C."` (`ਸੀ.` / `ਸੀ` / `C.`):** `L35`, `L37`, `L38`, `L40`, `L41`, `L75` (`ਸੀ .563-c.483`), `L76`, `L77`, `L106`, `L108` (`ਸੀ 100 - ਸੀ.`), `L109`, `L110`, `L111`, `L112`, `L114`, `L116`, `L120`, `L121`, `L148`, `L166`, `L171`. Should be standardized to **`ਲਗਭਗ`** (or compact `ਲਗ.`).
- **Verse markers in `L86`, `L88`, `L92`:** `(ਵੀ 5)`, `(ਵੀ 11, 12)`, `(V28)` → **`(ਆਇਤ 5)`**, **`(ਆਇਤ 11, 12)`**, **`(ਆਇਤ 28)`** (and `L88`: `ਟੌਲਮੀ ਮੈਂ` → `ਟੋਲਮੀ ਪਹਿਲਾ` — `"I"` translated as pronoun `ਮੈਂ`!).
- **Watchtower citation `L95` (`king_north5`):** `2017 ਤੋਂ ਰੂਸ (ਡਬਲਯੂ 20 ਮਈ)` → **`2017 ਤੋਂ ਰੂਸ (w20 ਮਈ)`** (or localized `ਪਹਿਰਾਬੁਰਜ` reference — see `PA-3`).

### C. JW Punjabi NWT Proper-Name & Term Standardization (10 rows here + cross-refs)
Verified on `jw.org/pa`:

| Line | Key | English | Current `text` | JW Punjabi NWT (`jw.org/pa`) | Notes |
|---:|---|---|---|---|---|
| 131 | `siloam-tunnel` | Hezekiah extends Siloam tunnel | `ਹਿਜ਼ਕੀਯਾਹ ਨੇ ਸਿਲੂਮ ਸੁਰੰਗ ਨੂੰ ਵਧਾ ਦਿੱਤਾ` | `ਹਿਜ਼ਕੀਯਾਹ ਨੇ ਸਿਲੋਆਮ ਸੁਰੰਗ ਵਧਾਈ` | `jw.org/pa`: `ਸਿਲੋਆਮ` |
| 203 | `Joseph` | Joseph | `ਜੋਸਫ` | `ਯੂਸੁਫ਼` | Matches `L82` `ਯੂਸੁਫ਼` |
| 211 | `Jair` | Jair | `ਜੈਰ` | `ਯਾਈਰ` | Standard Punjabi Bible spelling |
| 216 | `Samson` | Samson | `ਸੈਮਸਨ` | `ਸਮਸੂਨ` | `jw.org/pa` explicitly notes **`ਸਮਸੂਨ`** |
| 228 | `joshua2` | Joshua | `ਜੋਸ਼ੁਆ` | `ਯਹੋਸ਼ੁਆ` | Matches `L350`, `L358`, `L364`, `L369` |
| 250 | `Rachel` | Rachel | `ਰਾਚੇਲ` | `ਰਾਖੇਲ` *(or `ਰਾਹੇਲ`)* | `jw.org/pa` uses `ਰਾਖੇਲ` |
| 254 | `Simeon` | Simeon | `ਸਿਮਓਨ` | `ਸ਼ਿਮਓਨ` | `jw.org/pa` uses `ਸ਼ਿਮਓਨ` (`ਸਿਮਓਨ` also attested) |
| 257 | `Issachar` | Issachar | `ਈਸਾਚਾਰ` | `ਯਿੱਸਾਕਾਰ` | `jw.org/pa` uses `ਯਿੱਸਾਕਾਰ` |
| 265 | `Benjamin` | Benjamin | `ਬੈਂਜਾਮਿਨ` | `ਬਿਨਯਾਮੀਨ` | `jw.org/pa` uses `ਬਿਨਯਾਮੀਨ` |
| 266 | `Dan` | Dan | `ਡੈਨ` | `ਦਾਨ` | `jw.org/pa` uses `ਦਾਨ` |
| 267 | `Naphtali` | Naphtali | `ਨੈਫਥਾਲੀ` | `ਨਫ਼ਤਾਲੀ` | `jw.org/pa` uses `ਨਫ਼ਤਾਲੀ` |
| 277 | `Mahalath` | Mahalath/ | `ਮਹਲੀਤ /` | `ਮਹਾਲਤ/` | Spelling + stray space before `/` |
| 278 | `Basemath` | Basemath | `ਬੇਸਮੈਥ` | `ਬਾਸਮਥ` | Hebrew/Punjabi vowel |
| 315 | `Ham` | Ham | `ਹੇਮ` | `ਹਾਮ` | `jw.org/pa` uses `ਹਾਮ` |

---

## 5. Unicode (`\u200b`), Spacing, Spelling, Grammar & Transliteration Cleanup (72 rows)

### A. Zero-Width Space (`\u200b`) Removal (5 rows)
- **`L435 Babylon`** (`ਦਾਨੀਏਲ 2:\u200b32, 36-38; 7:4`), **`L436 Medopersia`**, **`L437 Greece`**, **`L438 Rome`**, **`L439 Angloamerica`**: contain `\u200b` immediately after `:` (copied from `jw.org/pa` HTML). Strip `\u200b`.

### B. Stray Spaces After Colon (`:\s+\d`) in Verse References
- In addition to 14 footnotes in Section 3B and rows in Sections 2/4, remove stray space after `:` in **`L84`** (`11: 3`), **`L94`** (`11: 32-39`, plus `40b` → `40ਬੀ`), **`L134`** (`17: 3`, `18: 9, 10`), **`L138`** (`15: 50-53`, `4: 15-17`), **`L139`** (`13: 9`), **`L464`** (`12: 9`), **`L465`** (`7: 6`).

### C. Spelling, Grammar, Spacing & Transliteration Cleanup (Selected High-Impact Examples)
- **Typos:** `L28` `ਜਲਾਵਤਵੀ` → `ਜਲਾਵਤਨੀ` (or `ਗ਼ੁਲਾਮੀ`); `L52` `ਗਟੇਬਰਗ` → `ਗੁਟੇਨਬਰਗ`; `L54` `ਲਥਲਰ` → `ਲੂਥਰ`; `L155` `ਇਬਨ ਸਿਨਵਾ ਜਾਂ ਐਵੀਸਨਨਾ` → `ਇਬਨ ਸੀਨਾ ਜਾਂ ਅਵਿਸੇਨਾ`; `L214` `ਏਲੀਨ` → `ਏਲੋਨ`; `L299` `ਐਡਰਬੇਲ` → `ਅਦਬੇਲ`; `L304` `ਨੈਫਸ਼ੀਸ਼` → `ਨਾਫ਼ੀਸ਼`; `L307` `ਜ਼ਿਮਾਨ` → `ਜ਼ਿਮਰਾਨ`; `L308` `ਜੋਖਸ਼ਨਨ` → `ਯਕਸ਼ਾਨ`; `L340` `ਹਜ਼ਾਰਮਾਰਥ` → `ਹਜ਼ਰਮਾਵਥ`; `L344` `ਦਖਾਲ` → `ਦਿਕਲਾਹ`; `L501` `ਵੇਸਾਸਿਅਨ` → `ਵੈਸਪੇਸੀਅਨ`; `L515` `ਸ਼ਾਂਗ ਰਾਜਵਟੀ` → `ਸ਼ਾਂਗ ਰਾਜਵੰਸ਼`; `L530` `ਟਿਓਟੀਹੂਆ` → `ਤੇਓਤੀਹੁਆਕਾਨ`; `L531` `ਖਲੀਫਾਈ` → `ਖ਼ਿਲਾਫ਼ਤ`.
- **English `-ite` / `-s` / phrase carryovers:** `L170` `ਅਮੈਰੀਕਨ ਸਿਵਲ ਵਾਰ` → `ਅਮਰੀਕੀ ਘਰੇਲੂ ਯੁੱਧ`; `L172` `ਵੈਂਡਲਸ ਅਤੇ ਐਲਨਜ਼` → `ਵੈਂਡਲਾਂ ਅਤੇ ਅਲਾਨਾਂ`; `L174` `ਫ੍ਰੈਂਕਸ` → `ਫ਼੍ਰੈਂਕਾਂ`; `L320` `ਅਮੋਰੀਟ` → `ਅਮੋਰੀ`; `L325` `ਅਰਵਾਡਾਈਟ` → `ਅਰਵਾਦੀ`; `L327` `ਹਾਮੈਥੀ` → `ਹਮਾਥੀ`; `L505` `ਪਪੀਰਸ ਪੀ 52` → `ਪੈਪਾਇਰਸ P52`; `L540` `ਲੋਮਬਾਰਡ ਕਿੰਗਡਮ` → `ਲੋਂਬਾਰਡ ਰਾਜ`.
- **Grammar & consistency:** `L100` `ਬਾਬਲ ਦਾ ਬੁਰਜ ਬਣਾਇਆ` → `ਬਾਬਲ ਦੀ ਮੀਨਾਰ ਬਣਾਈ ਗਈ`; `L144` `ਜਾਣਿਆ ਜਾਂਦਾ ਸੀ` → `ਜਾਣਿਆ ਜਾਂਦਾ ਹੈ`; `L163`/`L164` `ਤੋਂ` → `ਵਿੱਚੋਂ`; `L165` `ਡੈਨੀਅਲ` → `ਦਾਨੀਏਲ`; `L180` `ਇਹ ਟਾਈਮਲਾਈਨ ਨੂੰ ...` → `ਇਹ ਸਮਾਂ-ਰੇਖਾ 2023 ਵਿੱਚ ਬਣਾਈ ਗਈ...`; `L237`/`L260` `ਯਾਕੂਬ /` → `ਯਾਕੂਬ/`, `ਏਸਾਓ /` → `ਏਸਾਓ/`; `L453` `ਵਿਚ ਯਰੂਸ਼ਲਮ ਨੂੰ ਨਾਸ਼ ਕੀਤਾ` → `ਵਿਚ ਯਰੂਸ਼ਲਮ ਦਾ ਨਾਸ਼ ਕੀਤਾ` (matching `L446`); `L527` `ਜੀਨਗਿਸ ਖਾਨ` → `ਚੰਗੇਜ਼ ਖਾਨ`; `L529` `ਗੁਪਤਾ ਸਾਮਰਾਜ` → `ਗੁਪਤ ਸਾਮਰਾਜ`; `L516`/`L517`/`L511`/`L524` (`ਜ਼ੌ` vs `ਝੌ`, `ਜ਼ਿਆ` vs `ਜ਼ੀਆ`, `ਟੰਗ` vs `ਤਾਂਗ`) standardized cleanly.

---

## Questions Before Applying Changes

1. **PA-1 (Era markers — `ਈ. ਪੂ.` / `ਈ.` vs. `ਬੀ.ਸੀ.ਈ.` / `ਸੀ.ਈ.`)**: `L5` (`BCE`, `checked=True`) currently uses phonetic English **`ਬੀ.ਸੀ.ਈ.`** (and `L6` uses **`ਸੀ.ਈ.`**), whereas Appendix B9 (`L457–L463`) and `jw.org/pa` use official Punjabi NWT **`ਈ. ਪੂ.`** (`607 ਈ.\u2009ਪੂ.`) and **`ਈ.`** (`70 ਈ.`), while unchecked rows mix 10+ variants (`ਬੀ.ਸੀ..`, `b.c.e.e.`, `ਸਾ.ਯੁ.ਪੂ.`, `ਐਡ`, etc.). Should we standardize all active era markers to official JW Punjabi NWT **`ਈ. ਪੂ.` / `ਈ.`** (and normalize `\u2009` thin spaces in `L457–L461` to regular spaces or keep thin spaces), OR standardize to **`ਬੀ.ਸੀ.ਈ.` / `ਸੀ.ਈ.`**?
2. **PA-2 (Numerals — ASCII `0–9` vs. Gurmukhi `੦–੯`)**: All 539 active rows (including all 26 `checked=True` `timespan` rows `L471–L496`, `L2 version = '6.12'`, and `jw.org/pa`) use ASCII digits `0–9`. Confirm keeping **ASCII `0–9`** throughout?
3. **PA-3 (Circa, verse markers & `(w20 May)` / `QfR`)**: Standardize all circa markers (`ਸੀ.`, `ਸੀ`, `C.`, `c.`) to **`ਲਗਭਗ`** (or compact `ਲਗ.`) and verse markers `(ਵੀ 5)`, `(V28)` in `L86`, `L88`, `L92` to **`(ਆਇਤ 5)`** / **`(ਆਇਤ 28)`**? Also, should `(w20 May)` (`L95`) and `QfR 26/2, 25/11` (`L135`) be localized to **`(w20 ਮਈ)`** and **`ਪਾਠਕਾਂ ਵੱਲੋਂ ਸਵਾਲ 26/2, 25/11`** (or kept compact as `QfR`)?
4. **PA-4 (Base-replacement strategy & preserving intentional SOV layout)**: Since 269 of 539 active rows in `text` are corrupted legacy Google Translate output while the `claude` column (511/539 populated) is clean on prose and historical entries, approve replacing broken `text` rows using an audited `claude` base with `jw.org/pa` NWT overrides (`ਸਮਸੂਨ`, `ਬਾਰਾਕ, ਦਬੋਰਾਹ, ਯਾਏਲ`, `ਯੂਸੁਫ਼`, `ਯਹੋਸ਼ੁਆ`, `ਦਾਨ`, `ਹਾਮ`, `ਲੂਤ`, `ਰਊਬੇਨ`, `ਪਰਕਾਸ਼ ਦੀ ਪੋਥੀ`, `ਗਿਣਤੀ`, `ਨਿਆਈਆਂ`, `ਉਤਪਤ`, `1 ਇਤਹਾਸ`, `ਰਸੂਲਾਂ ਦੇ ਕਰਤੱਬ`/`ਕੰਮ`), while **preserving** the intentional SOV layout in `L19`/`L50` (`became_king = ' '` + `age_kings`) and `L445–L456` (`ਵਿਚ ...` Daniel 2 prefixes)?
