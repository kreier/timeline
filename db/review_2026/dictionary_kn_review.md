# Audit & Proposed Fixes for `db/dictionary_kn.csv` (Branch `6.12`)

## Applied Status (2026-12-08, branch `6.12`)

- **Updated rows:** **509 / 539** active rows in column 1 (`text`) of `db/dictionary_kn.csv` updated from audited `claude` (`col 12`) with all approved overrides from Sections 1–5 (30 valid active rows preserved as-is: `L2 version`, intentional SOV layout `L19 age_kings` + `L50 became_king`, `L126 tang-dynasty2`, and the 26 `checked=True` numeric ranges `L471–L496`; all 33 `deprecated` rows and all non-`text` columns left untouched).
- **Confirmed conventions applied:**
  - **KN-1 (Base & overrides):** Populated all 509 untranslated/stale `text` rows from `claude` (`col 12`) while preserving SOV `L19`/`L50`, keeping `L208 Barak` (`ಬಾರಾಕ, ದೆಬೋರಳು, ಯಾಯೇಲ`) and `3/3` Sumerian cuneiform parity (`L117`, `L151`, `L152`), fixing `L448`/`L449` duplicated Daniel 2 clause (`ಕೋರೆಷನು ಮರಳಲು ಅಪ್ಪಣೆ ನೀಡಿದನು` / `ಯೆಹೂದ್ಯರು ಯೆರೂಸಲೇಮಿಗೆ`), disambiguating `L424 Hoshea` (`ಹೋಷೇಯ`) vs. `L425 Hosea` (`ಹೋಶೇಯ`), and applying all Section 1–5 factual, transliteration, footnote (`L349–L369`), NWT 2020 (`ನ್ಯಾಯಸ್ಥಾಪಕರು`, `2 ತಿಮೊತಿ`, `ಪವಿತ್ರ ಬೈಬಲ್—ಹೊಸ ಲೋಕ ಭಾಷಾಂತರ`, `ಕೋರೆಷ`, `ಮೇದ್ಯ-ಪರ್ಷಿಯ`, `ಚಿದ್ಕೀಯ`, `ಅರ್ಮಗೆದೋನ್`, `ಮಹಾ ಸಮೂಹ`, `ಸಿಲೋವ`, `ಎಜ್ರ`, `ಯೆಹೂದಿತ?`, `ಕೆಟೂರ`, `ಜಿಮ್ರಾನ್`, `ಯೊಕ್ಷಾನ್`, `ಮೆದಾನ್`, `ಮಿದ್ಯಾನ್`, `ಇಷ್ಬಾಕ್`, `ಶೂಹ`), quote (`“...”`), and sandhi fixes.
  - **KN-2 (Era markers):** Standardized all 77 dated rows from `ಪೂ.ಸಾ.ಯು.` / `ಸಾ.ಯು.` to JW Kannada neutral **`ಸಾ.ಶ.ಪೂ.` / `ಸಾ.ಶ.`** with 0 spurious era markers.
  - **KN-3 (ASCII digits):** Kept **ASCII digits (`0–9`)** across all active rows (`L2='6.12'`, `L505='ಪ್ಯಾಪಿರಸ್ P52'`).
  - **KN-4 (Markers & abbreviations):** Preserved **`ಸು.`** for circa (29 rows), standardized Daniel 11 verse markers to **`(ವ. 5)`** style (keeping lowercase ASCII `30b`/`31a`/`40b`), kept **`(w20 ಮೇ)`** (fixing `ರಷ್ಯಾ` on `L95`), and kept **`QfR`** (`L135` with typographic `“...”`).
- **Post-edit verification:** Passed (`573` LF lines, `15` columns/row, `0` edits to header/`deprecated`/non-`text` columns, `3/3` cuneiform parity, `L208 Barak` complete, `0` ZWSP/NFD/Kannada digits, `0` unintended blank active rows).

## Summary of Findings

Out of **539** active translatable rows in [dictionary_kn.csv](../dictionary_kn.csv) (plus 33 `deprecated` rows), only **26 / 539** are marked `checked=True` — all 26 are purely numeric timespan ranges (`L471–L496`). In column 1 (`text`), **only 30 active rows** are currently valid as-is (`L2 version`, `L19 age_kings`, `L50 became_king` intentional empty SOV split, `L126 tang-dynasty2`, and the 26 `checked=True` numeric ranges `L471–L496`).

The remaining **509 / 539 active rows** in `text` are still **untranslated raw English** (`455` identical to current `english` — `483` total matching `english` including 28 numeric-only rows — plus `54` pre-sync raw English strings left over from before the `dictionary_reference.csv` sync, such as `L282 Schammah`, `L400 Jeoahaz`, `L401 Jeoahaz and Jehoash`, `L420 Schallum`, `L431 Habakuk`, and `L83`/`L101 400 year infliction`).

### Base-Column Evaluation (`claude` vs. `gemini` vs. `google` / `chatgpt`)

| Column | Populated (Active) | Mechanical / Integrity Issues | Verdict |
|---|---:|---|---|
| **`claude` (col 12)** | 511 / 539 | **0** cross-script homoglyphs, **0** NFD, **0** ZWSP/ZWNJ/ZWJ, **0** dropped digits, **3/3** exact cuneiform signs, accurate JW NWT books (`ಅರಣ್ಯಕಾಂಡ`, `ಅಪೊಸ್ತಲರ ಕಾರ್ಯಗಳು`, `1 ಥೆಸಲೊನೀಕ`) & names (`ಬಾರಾಕ, ದೆಬೋರಳು, ಯಾಯೇಲ`, `ಯರೊಬ್ಬಾಮ`, `ರೆಹಬ್ಬಾಮ`, `ಅಹಜ್ಯ`, `ಲೋತ`); 1 duplicate (`ಹೋಷೇಯ` on L424–425) & non-`jw.org` era labels `ಪೂ.ಸಾ.ಯು.`/`ಸಾ.ಯು.` (77 rows) | **Recommended base** (with targeted overrides below) |
| **`gemini` (col 11)** | 511 / 539 | **5 cross-script homoglyph corruptions** (Tamil in L165 `ಇரும்பின்` & L508 `ಯುவான்`, Hebrew in L232 `ಕ್לאೂದ್ಯನು`, Malayalam in L270 `ഊಚ್`, Gurmukhi in L375 `ಯಾಬಾಲನು`), **dropped `1513` → `15`** (L14), **hallucinated Bible book** `ಅಮಾನ್ಯ ಕೃತ್ಯಗಳು` ("invalid deeds", L80), **wrong person** `ಅಹಲ್ಯನ` (Ahalya for Ahaziah, L385), **raw English** (L15 `Baptism`, L153 `izmi`, L397 `Ahab`), garbled `ಯಾಳಳೂ` (L208), broken vowel stacks (`ಅಂಕಾೋರ್`, `ರೇೂವನು`), 14 `\u200c`, secular `ಕ್ರಿ.ಪೂ.`/`ಕ್ರಿ.ಶ.` | Rejected as base (cherry-pick select JW spellings only, e.g. `ಚಿದ್ಕೀಯ`, `ನ್ಯಾಯಸ್ಥಾಪಕರು`, `ಮೃತ ಸಮುದ್ರದ ಸುರುಳಿಗಳು`, `ಜಿಮ್ರಾನ್`) |
| **`google` (col 9)** | 174 / 539 | Partial coverage; missing cuneiform (L117, L151, L152); literal English traps (`ನ್ಯಾಯಾಧೀಶರ ಸಮಯ`, `ಲಾಚಿಶ್ ಪರಿಹಾರಗಳು`, `ಬಹಿರಂಗ`, `ಕಾಯಿದೆಗಳು`) | Rejected |
| **`chatgpt` (col 10)** | 124 / 539 | Partial coverage; Bengali homoglyph `স` in `সু.ಕ್ರಿ.ಪೂ.` (L75, L78) | Rejected |

**Recommendation:** Populate all **509** raw-English active rows in `text` from **`claude` (`col 12`)** in one pass, while **preserving `L19`/`L50` intact** and applying the **targeted overrides** itemized below (~140 rows within the `claude` base have era, NWT, factual, transliteration, or orthography adjustments):

| Issue Category | Affected Active Rows | Summary of Findings & Overrides on `claude` Base |
|---|---:|---|
| **1. Critical factual, copy-paste, dropped-content & layout bugs** | 12 overrides *(+509 raw English `text`)* | Preserve SOV `L19` (`ನೇ ವಯಸ್ಸಿನಲ್ಲಿ ರಾಜನಾದನು`) + `L50` (` `); fix `L76` (`ಬೌದ್ಧ`→`ಬುದ್ಧ`), `L132` (dropped `ವಿಶ್ವಶಕ್ತಿ`), `L424`/`L425` (duplicate `ಹೋಷೇಯ`), `L307` (`ಝಿಮ್ರ`→`ಜಿಮ್ರಾನ್`), `L355` (singular `ಎತ್ಯೋಪ್ಯ`), `L366` (`ಲ್ಯಾಡಿಯರು`), `L14` (missing `ವರೆಗೆ`), `L122`/`L506` (`ಕಿನ್`/`ಕಿಂಗ್`→`ಚಿನ್`/`ಚಿಂಗ್`), `L507` (dropped `ಸಾಮ್ರಾಜ್ಯಶಾಹಿ`) |
| **2. Severe MT & transliteration blunders** | 10 overrides | `L63` English transliteration `ಡೆಡ್ ಸೀ ಸ್ಕ್ರೋಲ್ಗಳು` → `ಮೃತ ಸಮುದ್ರದ ಸುರುಳಿಗಳು`; `L28`/`L74` `ಗಡಿಪಾರು` → `ದೇಶಭ್ರಷ್ಟತೆ`; `L99` `ಪಾರಿ` → `ಪ್ಯಾರಿಸ್`; `L116` `ಸ್ಟೀಲ್` → `ಸ್ತಂಭಶಾಸನ`; `L146–147` `ಕ್ಲಾಸಿಕ್`/`ಪೋಸ್ಟ್ಕ್ಲಾಸಿಕ್` → `ಶಾಸ್ತ್ರೀಯ`/`ಶಾಸ್ತ್ರೀಯೋತ್ತರ`; `L172`/`L174` `ಅಲಾನ್ಸ್ರ`/`ಫ್ರಾಂಕ್ಸ್ರ`; `L73`/`L154` `ಕ್ಯಾರೊ`/`ಕೈರೊ` → `ಕೈರೋ` |
| **3. Untranslated English, footnotes (`*_fn`) & foreign proper names** | 509 `text` *(+7 base overrides)* | Populate all 509 raw-English active rows in `text` from audited `claude`; fix footnotes `L355`, `L365` (`ಯೂದಿತ?`→`ಯೆಹೂದಿತ?`), `L366`, `L368`; verify `(w20 ಮೇ)` (L95), `(ವ30b)`/`(ವ31a)` (L92), `ಹಿಜ್ರ`→`ಹಿಜ್ರತ್`/`ಹಿಜ್ರಾ` (L79) |
| **4. Era markers, circa/verse markers & JW Kannada NWT consistency** | ~95 overrides | Standardize **77** `ಪೂ.ಸಾ.ಯು.`/`ಸಾ.ಯು.` rows to verified `jw.org/kn` **`ಸಾ.ಶ.ಪೂ.`/`ಸಾ.ಶ.`** (or `ಕ್ರಿ.ಪೂ.`/`ಕ್ರಿ.ಶ.`); add period on `(ವ5)` → **`(ವ. 5)`** (3 rows); align NWT 2020 book/person names (`ನ್ಯಾಯಸ್ಥಾಪಕರು`, `2 ತಿಮೊತಿ`, `ಕೋರೆಷ`, `ಮೇದ್ಯ-ಪರ್ಷಿಯ`, `ಚಿದ್ಕೀಯ`, `ಅರ್ಮಗೆದೋನ್`, `ಎಜ್ರ`, `ಕೆಟೂರ`, `ಜಿಮ್ರಾನ್`, `ಶೂಹ`, `ಇಷ್ಬಾಕ್`) |
| **5. Grammar, orthography, case-suffix sandhi & typography** | ~35 overrides | Replace 20 awkward halant-conjunct loanword suffixes (`ಈಜಿಪ್ಟ್ನಿಂದ`→`ಈಜಿಪ್ಟಿನಿಂದ`, `ರೋಮ್ನಲ್ಲಿ`→`ರೋಮಿನಲ್ಲಿ`, `ಬಾಬೆಲ್ನಿಂದ`→`ಬಾಬೆಲಿನಿಂದ`, `ವಾಚ್ಟವರ್`→`ವಾಚ್‌ಟವರ್`); convert 7 straight `"..."` → `“...”`; normalize `ಅಮೇರಿಕ` → `ಅಮೆರಿಕ` (8 rows), `ಕ್ಸಿಯ` → `ಷಿಯಾ`/`ಕ್ಸಿಯಾ`, `ಚೀನ` → `ಚೀನಾ`; keep ASCII `0–9` |

---

## 1. Critical Factual, Copy-Paste, Dropped-Content & Layout Bugs

### A. Intentional SOV Layout Guard (Must Preserve!)
`python/6000.py` (L516) and `python/reportlab_6000.py` (L526) format royal accession age as `became_king + " {age} " + age_kings`. Existing `text` already implements Kannada SOV order cleanly:
- **L19 `age_kings`**: Current `text` = `'ನೇ ವಯಸ್ಸಿನಲ್ಲಿ ರಾಜನಾದನು'` (`claude` is `' '`). **Keep existing `text`!**
- **L50 `became_king`**: Current `text` = `' '` (`claude` is `'ವಯಸ್ಸಿಗೆ ಅರಸನಾದನು'`). **Keep existing `text` = `' '`!**

### B. Critical Overrides Needed on `claude` (`col 12`)
All remaining rows in `text` (except `L2`, `L126`, and `L471–L496`) are currently raw English (including pre-sync `L282 Schammah`, `L400 Jeoahaz`, `L401 Jeoahaz and Jehoash`, `L420 Schallum`, `L431 Habakuk`). Populating from `claude` fixes those, provided the following critical defects in `claude` itself are overridden:

| Line | Key | English | `claude` (`col 12`) | Proposed Fix (with Era TBD per Q2) | Issue |
|---:|---|---|---|---|---|
| 14 | `temple1` | Nisan 1513 B.C.E. to Ziv 1034 B.C.E. | `ನೀಸಾನ್ 1513 ಪೂ.ಸಾ.ಯು. ರಿಂದ ಝಿವ್ 1034 ಪೂ.ಸಾ.ಯು.` | `ನೀಸಾನ್ 1513 ಸಾ.ಶ.ಪೂ. ರಿಂದ ಝಿವ್ 1034 ಸಾ.ಶ.ಪೂ. ವರೆಗೆ` | Missing closing postposition `ವರೆಗೆ` ("to/until"); *(note `gemini` dropped `1513` → `15`!)* |
| 76 | `buddha2` | Buddha alternatively c. 480-400 B.C.E. | `ಬೌದ್ಧ ಪರ್ಯಾಯವಾಗಿ ಸು. 480-400 ಪೂ.ಸಾ.ಯು.` | `ಬುದ್ಧ ಪರ್ಯಾಯವಾಗಿ ಸು. 480-400 ಸಾ.ಶ.ಪೂ.` | **`ಬೌದ್ಧ`** means "Buddhist" (adjective/follower), not **`ಬುದ್ಧ`** ("the Buddha") |
| 122 | `qin-dynasty` | Qin 221-207 B.C.E. | `ಕಿನ್ 221-207 ಪೂ.ಸಾ.ಯು.` | `ಚಿನ್ 221-207 ಸಾ.ಶ.ಪೂ.` | `Qin` in Kannada is **`ಚಿನ್`** (matches `gemini`/`gpt`), not `ಕಿನ್` |
| 132 | `Angloamerica2` | The Anglo-American World Power is symbolized by the feet of iron mixed with clay in the prophecy in Daniel 2:33, 41-43 | `ಆಂಗ್ಲೋ-ಅಮೇರಿಕ ದಾನಿಯೇಲ 2:33, 41-43ರಲ್ಲಿ ಮಣ್ಣಿನೊಂದಿಗೆ ಮಿಶ್ರಿತ ಕಬ್ಬಿಣದ ಪಾದಗಳ ಸಂಕೇತದಿಂದ ಪ್ರತಿನಿಧಿಸಲ್ಪಡುತ್ತದೆ` | `ದಾನಿಯೇಲ 2:33, 41-43ರ ಪ್ರವಾದನೆಯಲ್ಲಿ ಆಂಗ್ಲೋ-ಅಮೆರಿಕನ್ ವಿಶ್ವಶಕ್ತಿಯು ಜೇಡಿಮಣ್ಣಿನೊಂದಿಗೆ ಬೆರೆತ ಕಬ್ಬಿಣದ ಪಾದಗಳಿಂದ ಸೂಚಿಸಲ್ಪಟ್ಟಿದೆ` | Dropped **"World Power"** (`ವಿಶ್ವಶಕ್ತಿ`) and `"in the prophecy"`; `jw.org/kn` uses **`ಆಂಗ್ಲೋ-ಅಮೆರಿಕನ್ ವಿಶ್ವಶಕ್ತಿ`** |
| 307 | `Zimran` | Zimran | `ಝಿಮ್ರ` | `ಜಿಮ್ರಾನ್` | Truncated final `-ನ್`; `jw.org/kn` (`1 ಪೂರ್ವಕಾಲವೃತ್ತಾಂತ 1:32`) uses **`ಜಿಮ್ರಾನ್`** |
| 355 | `Cush_fn` | 7) Ethiopians [Cushites]: 2 Kings 19:9 | `7) ಎತ್ಯೋಪ್ಯ [ಕೂಷ್ಯ]: 2 ಅರಸುಗಳು 19:9` | `7) ಇಥಿಯೋಪ್ಯರು [ಕೂಷ್ಯರು]: 2 ಅರಸುಗಳು 19:9` | Singular `ಎತ್ಯೋಪ್ಯ [ಕೂಷ್ಯ]` instead of plural `-ರು`; inconsistent with all other footnotes `L349–369` |
| 366 | `Lud_fn` | 17) Lydians: 1 Chronicles 1:17 | `17) ಲ್ಯಾಡಿಯರು: 1 ಪೂರ್ವಕಾಲವೃತ್ತಾಂತ 1:17` | `17) ಲಿಡಿಯರು: 1 ಪೂರ್ವಕಾಲವೃತ್ತಾಂತ 1:17` *(or `ಲೂದ್ಯರು` / `ಲೀದ್ಯದವರು`)* | Garbled spelling **`ಲ್ಯಾಡಿಯರು`** |
| 424 | `Hoshea` | Hoshea | `ಹೋಷೇಯ` | `ಹೋಷೇಯ (ರಾಜ)` *(or `ಹೋಷೇಯ` if L425 uses `ಹೋಶೇಯ`)* | **Duplicate value** across distinct keys `Hoshea` (L424) and `Hosea` (L425) |
| 425 | `Hosea` | Hosea | `ಹೋಷೇಯ` | `ಹೋಶೇಯ` *(or `ಹೋಷೇಯ` — see KN-4)* | `jw.org/kn` uses both `ಹೋಷೇಯ` and `ಹೋಶೇಯ`; disambiguate L424 vs. L425 |
| 506 | `qing-dynasty_c` | Qing dynasty | `ಕಿಂಗ್ ರಾಜವಂಶ` | `ಚಿಂಗ್ ರಾಜವಂಶ` | **`ಕಿಂಗ್`** collides with English "King"; standard Kannada is **`ಚಿಂಗ್ ರಾಜವಂಶ`** (`gemini`) |
| 507 | `ming-dynasty_c` | Ming dynasty in imperial China | `ಚೀನಾದ ಮಿಂಗ್ ರಾಜವಂಶ` | `ಸಾಮ್ರಾಜ್ಯಶಾಹಿ ಚೀನಾದ ಮಿಂಗ್ ರಾಜವಂಶ` | Dropped **"imperial"** (`gemini` preserved it) |

### C. Verification of Cuneiform & Known High-Risk Rows in `claude`
- **Sumerian cuneiform (`L117`, `L151`, `L152`)**: All 3 rows in `claude` preserve the exact cuneiform Unicode sequences byte-for-byte (`𒇽𒆥𒄄𒀀𒀝𒂵`, `𒋀𒀕𒆠`, `𒄩𒄠𒈬𒊏𒁉`).
- **`Barak` (`L208`)**: `claude` preserves all three names (`ಬಾರಾಕ, ದೆಬೋರಳು, ಯಾಯೇಲ`), unlike `gemini` which garbled Jael to `ಯಾಳಳೂ`.
- **Homonym traps (`Ham`, `Lot`, `Job`, `Dan`, `Medan`, `Levi`, `Basemath`, `Mahalath`, `Lombard`, `Oxyrhynchus`, `Lachish`, `Vandals`, `pre-Columbian`, `69weeks`, `cornelius`, `jesus_service`, `gog_of_magog`, `400-year affliction`)**: `claude` translates all of these accurately without Google Translate word-sense errors (e.g., `L15` passive `ದೀಕ್ಷಾಸ್ನಾನ ಪಡೆದರು`, `L83`/`L101` `400 ವರ್ಷಗಳ ಸಂಕಟ` rather than `text` `infliction`, `L114–115` `ಲಾಕಿಷ್ ಪತ್ರಗಳು` / `ಲಾಕಿಷ್ ಶಿಲ್ಪಗಳು`, `L540` `ಲಂಬಾರ್ಡ್ ರಾಜ್ಯ`).

---

## 2. Severe MT & Semantic/Transliteration Blunders

| Line | Key | English | `claude` (`col 12`) | Proposed Fix | Issue |
|---:|---|---|---|---|---|
| 28 | `exile2` | Exile | `ಗಡಿಪಾರು` | `ದೇಶಭ್ರಷ್ಟತೆ` *(or `ಬಂದಿವಾಸ`)* | `ಗಡಿಪಾರು` means individual deportation; `wol.jw.org/kn` uses **`ದೇಶಭ್ರಷ್ಟತೆ`** / **`ಬಂದಿವಾಸ`** for the Babylonian Exile |
| 63 | `dead_sea_scrolls` | Dead Sea Scrolls written | `ಡೆಡ್ ಸೀ ಸ್ಕ್ರೋಲ್ಗಳು ಬರೆಯಲ್ಪಟ್ಟವು` | `ಮೃತ ಸಮುದ್ರದ ಸುರುಳಿಗಳು ಬರೆಯಲ್ಪಟ್ಟವು` | Raw English phonetic transliteration instead of verified `jw.org/kn` **`ಮೃತ ಸಮುದ್ರದ ಸುರುಳಿಗಳು`** (`gemini`) |
| 73 | `leningrad_codex` | Leningrad Codex written in Cairo 1008 C.E. | `ಲೆನಿನ್ಗ್ರಾಡ್ ಕೋಡೆಕ್ಸ್ ಕ್ಯಾರೊದಲ್ಲಿ 1008 ಸಾ.ಯು.ದಲ್ಲಿ ಬರೆಯಲ್ಪಟ್ಟಿತು` | `ಲೆನಿನ್‌ಗ್ರಾಡ್ ಕೋಡೆಕ್ಸ್ ಕೈರೋದಲ್ಲಿ 1008 ಸಾ.ಶ.ದಲ್ಲಿ ಬರೆಯಲ್ಪಟ್ಟಿತು` | Non-standard **`ಕ್ಯಾರೊ`** for Cairo (and `L154` has `ಕೈರೊ`) → standard Kannada **`ಕೈರೋ`** |
| 99 | `notre-dame` | Notre-Dame de Paris built 1163-1260 | `ನೊತ್ರ-ದಾಮ್ ದ ಪಾರಿ 1163-1260ರಲ್ಲಿ ನಿರ್ಮಿಸಲ್ಪಟ್ಟಿತು` | `ನೋಟ್ರ್-ಡಾಮ್ ಡಿ ಪ್ಯಾರಿಸ್ 1163-1260ರಲ್ಲಿ ನಿರ್ಮಿಸಲ್ಪಟ್ಟಿತು` | Phonetic `ಪಾರಿ` (silent French *-s*) is unrecognizable in Kannada; use **`ಪ್ಯಾರಿಸ್`** |
| 116 | `mesha_stele` | Mesha Stele (Moabite stone) c. 840 B.C.E. | `ಮೇಷ ಸ್ಟೀಲ್ (ಮೋವಾಬ್ ಕಲ್ಲು) ಸು. 840 ಪೂ.ಸಾ.ಯು.` | `ಮೇಷಾ ಸ್ತಂಭಶಾಸನ (ಮೋವಾಬಿನ ಕಲ್ಲು) ಸು. 840 ಸಾ.ಶ.ಪೂ.` | `ಸ್ಟೀಲ್` collides with English "steel/steal"; `ಸ್ತಂಭಶಾಸನ` (`gemini`) clearly means stele |
| 146 | `maya_classic_c` | Maya civilization – Classic period | `ಮಾಯಾ ನಾಗರಿಕತೆ – ಕ್ಲಾಸಿಕ್ ಅವಧಿ` | `ಮಾಯಾ ನಾಗರಿಕತೆ – ಶಾಸ್ತ್ರೀಯ ಅವಧಿ` | English loanword `ಕ್ಲಾಸಿಕ್` instead of standard Kannada **`ಶಾಸ್ತ್ರೀಯ ಅವಧಿ`** |
| 147 | `maya_postclassic_c` | Maya civilization – Postclassic period | `ಮಾಯಾ ನಾಗರಿಕತೆ – ಪೋಸ್ಟ್ಕ್ಲಾಸಿಕ್ ಅವಧಿ` | `ಮಾಯಾ ನಾಗರಿಕತೆ – ಕ್ಲಾಸಿಕ್ ನಂತರದ ಅವಧಿ` *(or `ಶಾಸ್ತ್ರೀಯೋತ್ತರ ಅವಧಿ`)* | Awkward English transliteration `ಪೋಸ್ಟ್ಕ್ಲಾಸಿಕ್` (unnatural `ಟ್ಕ್ಲ` conjunct) |
| 172 | `vandals` | Kingdom of the Vandals and Alans 435 – 534 | `ವ್ಯಾಂಡಲ್ಸ್ ಮತ್ತು ಅಲಾನ್ಸ್ರ ರಾಜ್ಯ 435 – 534` | `ವ್ಯಾಂಡಲರು ಮತ್ತು ಅಲಾನರ ರಾಜ್ಯ 435 – 534` | English plural `-s` fused directly with Kannada genitive `-ರ` (`ಅಲಾನ್ಸ್ರ`), creating an awkward `ನ್ಸ್ರ` cluster |
| 174 | `francia_c` | Kingdom of the Franks | `ಫ್ರಾಂಕ್ಸ್ರ ರಾಜ್ಯ` | `ಫ್ರಾಂಕರ ರಾಜ್ಯ` | Same English `-s` + Kannada `-ರ` fusion (`ಫ್ರಾಂಕ್ಸ್ರ`) |

---

## 3. Untranslated English, Footnotes (`*_fn`) & Foreign Proper Names

### A. 509 Untranslated Raw English Rows in `text`
Currently, **509 of 539 active rows** in `text` (`L3–L18`, `L20–L49`, `L51–L125`, `L127–L470`, `L497–L540`) contain raw English (455 matching current `english` + 54 pre-sync English strings). All 509 will be translated in one pass by adopting the audited `claude` column with the overrides in this report.

### B. Remaining Foreign Terms, Citations & Footnote Overrides in `claude`
Inside `claude`, only 8 rows contain 2+ ASCII letters — all legitimate acronyms/numerals (`L64 LXX`, `L85`/`L86`/`L88`/`L98`/`L151`/`L403` Roman numerals `I–IV`, `L135 QfR`, `L505 P52`), plus lowercase verse subdivisions `(ವ30b)`, `(ವ31a)` in `L92` and Watchtower reference `(w20 ಮೇ)` in `L95`. Specific overrides needed:

| Line | Key | English | `claude` (`col 12`) | Proposed Fix | Issue |
|---:|---|---|---|---|---|
| 79 | `hijrah` | Hijrah – Journey from Mecca to Medina, July 16, 622 | `ಹಿಜ್ರ - ಮೆಕ್ಕಾದಿಂದ ಮದೀನಾಗೆ ಪ್ರಯಾಣ ಜುಲೈ 16, 622` | `ಹಿಜ್ರತ್ – ಮೆಕ್ಕಾದಿಂದ ಮದೀನಾಗೆ ಪ್ರಯಾಣ, ಜುಲೈ 16, 622` *(or `ಹಿಜ್ರಾ`)* | Standard Kannada spelling is `ಹಿಜ್ರಾ` or `ಹಿಜ್ರತ್`, and en-dash `–` |
| 95 | `king_north5` | Russia since 2017 (w20 May) | `2017ರಿಂದ ರಷ್ಯ (w20 ಮೇ)` | `2017ರಿಂದ ರಷ್ಯಾ (w20 ಮೇ)` | Missing long vowel on `ರಷ್ಯಾ`; confirm keeping `(w20 ಮೇ)` vs. `(w20 May)` |
| 365 | `Judith` | Judith? | `ಯೂದಿತ?` | `ಯೆಹೂದಿತ?` | `jw.org/kn` Genesis 26:34 uses **`ಯೆಹೂದಿತ`** |
| 368 | `Amorite_fn` | 19) Amorites: Judges 6:10 | `19) ಅಮೋರ್ಯರು: ನ್ಯಾಯಾಧಿಪತಿಗಳು 6:10` | `19) ಅಮೋರ್ಯರು: ನ್ಯಾಯಸ್ಥಾಪಕರು 6:10` | Verified JW Kannada NWT 2020 book name is **`ನ್ಯಾಯಸ್ಥಾಪಕರು`** (`gemini`) |
| 539 | `vandals_c` | Vandals | `ವ್ಯಾಂಡಲ್ಸ್` | `ವ್ಯಾಂಡಲರು` *(or `ವ್ಯಾಂಡಲ್ಸ್`)* | Kannada plural `-ರು` matches L172 `ವ್ಯಾಂಡಲರು` (if preferred over English `-s`) |

---

## 4. Era Markers, Circa/Verse Markers & JW Kannada NWT Consistency

### A. Era Markers (`ಪೂ.ಸಾ.ಯು.`/`ಸಾ.ಯು.` vs. `ಸಾ.ಶ.ಪೂ.`/`ಸಾ.ಶ.` vs. `ಕ್ರಿ.ಪೂ.`/`ಕ್ರಿ.ಶ.`)
- `claude` uses **`ಪೂ.ಸಾ.ಯು.`** (for B.C.E.) and **`ಸಾ.ಯು.`** (for C.E.) across **77 active rows** (`L4–L6`, `L13–L15`, `L20–L21`, `L25–L27`, `L29`, `L35–L49`, `L51`, `L57`, `L59`, `L73–L76`, `L78`, `L80–L81`, `L83`, `L85`, `L88`, `L105–L116`, `L120–L125`, `L129–L130`, `L148`, `L158–L159`, `L161–L162`, `L457–L463`, `L466–L470`).
- Verification via `search_web` on `jw.org/kn` and `wol.jw.org/kn` shows **`ಪೂ.ಸಾ.ಯು.` / `ಸಾ.ಯು.` are NOT used in JW Kannada publications**. Instead, `jw.org/kn` uses:
  - **`ಸಾ.ಶ.ಪೂ.`** (*ಸಾಮಾನ್ಯ ಶಕ ಪೂರ್ವ*, neutral B.C.E.) and **`ಸಾ.ಶ.`** (*ಸಾಮಾನ್ಯ ಶಕ*, neutral C.E.) in chronological/neutral JW articles and references, alongside
  - **`ಕ್ರಿ.ಪೂ.`** (*ಕ್ರಿಸ್ತಪೂರ್ವ*, B.C.) and **`ಕ್ರಿ.ಶ.`** (*ಕ್ರಿಸ್ತ ಶಕ*, A.D.) in many general articles (`gemini` uses `ಕ್ರಿ.ಪೂ.`/`ಕ್ರಿ.ಶ.`).
- **Recommendation:** Replace all 77 `ಪೂ.ಸಾ.ಯು.`/`ಸಾ.ಯು.` occurrences with **`ಸಾ.ಶ.ಪೂ.` / `ಸಾ.ಶ.`** (neutral JW Kannada equivalent of `B.C.E.`/`C.E.`), unless the user prefers traditional `ಕ್ರಿ.ಪೂ.`/`ಕ್ರಿ.ಶ.` (**Question KN-2**). *(Also check grammatical case suffixes on `ಸಾ.ಶ.ಪೂ.`/`ಸಾ.ಶ.` in L4, L15, L26, L41, L44–48, L57, L59, L73–74, L148 — e.g., `4000 ಸಾ.ಶ.ಪೂ.ದಿಂದ`, `33 ಸಾ.ಶ.` / `ಕ್ರಿ.ಶ. 33`.)*

### B. Circa (`ಸು.`) & Verse (`(ವ5)` → `(ವ. 5)`) Markers
- **Circa (`c.`):** `claude` consistently uses **`ಸು.`** across all **29** circa instances (`L35–L41`, `L51`, `L75–L78`, `L106`, `L108–L112`, `L114–L116`, `L120–L121`, `L130`, `L148`, `L159`, `L166`, `L171`, `L173`). No mixed variants!
- **Verse markers (`L86`, `L88`, `L92`):** `claude` uses `(ವ5)`, `(ವ10)`, `(ವ11, 12)`, `(ವ15, 16)`, `(ವ18, 19)`, `(ವ20)`, `(ವ21-24)`, `(ವ28)`, `(ವ29)`, `(ವ30b)`, `(ವ31a)`. Standardizing to **`(ವ. 5)`**, **`(ವ. 10)`**, **`(ವ. 30b)`**, **`(ವ. 31a)`** (adding the period and space after `ವ` while keeping lowercase ASCII `b`/`a` intact) matches standard Kannada abbreviation style (`gemini` used `(ವ. 5)`).

### C. JW Kannada NWT 2020 Alignment (`jw.org/kn` Verified)
The complete Kannada *New World Translation of the Holy Scriptures* (**ಪವಿತ್ರ ಬೈಬಲ್—ಹೊಸ ಲೋಕ ಭಾಷಾಂತರ**) was released October 25, 2020 (following the 2009 Christian Greek Scriptures *ನೂತನ ಲೋಕ ಭಾಷಾಂತರ*). `claude` already gets most NWT 2020 book and person names right (`ಅರಣ್ಯಕಾಂಡ`, `ಅಪೊಸ್ತಲರ ಕಾರ್ಯಗಳು`, `1 ಥೆಸಲೊನೀಕ`, `ಕೊರ್ನೇಲ್ಯ`, `ಈಜಿಪ್ಟ್`, `ಯರೊಬ್ಬಾಮ`, `ರೆಹಬ್ಬಾಮ`, `ಅಹಜ್ಯ`, `ಲೋತ`, `ಹಬಕ್ಕೂಕ`, `ಜೆಕರ್ಯ`, `ಪ್ರಕಟನೆ`). The following specific items in `claude` diverge from verified `jw.org/kn` NWT 2020 usage:

| Line(s) | Key(s) | `claude` (`col 12`) | Verified `jw.org/kn` NWT 2020 | Notes |
|---|---|---|---|---|
| 22, 368 | `timespan_judges2`, `Amorite_fn` | `ನ್ಯಾಯಾಧಿಪತಿಗಳ ಕಾಲ`, `ನ್ಯಾಯಾಧಿಪತಿಗಳು` | **`ನ್ಯಾಯಸ್ಥಾಪಕರ ಕಾಲ`**, **`ನ್ಯಾಯಸ್ಥಾಪಕರು`** | Official NWT 2020 book title is **`ನ್ಯಾಯಸ್ಥಾಪಕರು`** |
| 41 | `rome2` | `2 ತಿಮೊಥೆಯ` | **`2 ತಿಮೊತಿ`** *(also `ತಿಮೊಥೆಯ` in older JW stories)* | See **Question KN-3** |
| 68–69 | `new_world_translation1`, `2` | `ಪವಿತ್ರ ಶಾಸ್ತ್ರಗಳ ನೂತನ ಲೋಕ ಭಾಷಾಂತರ` | **`ಪವಿತ್ರ ಬೈಬಲ್—ಹೊಸ ಲೋಕ ಭಾಷಾಂತರ`** *(2020)* / `ನೂತನ ಲೋಕ ಭಾಷಾಂತರ` *(2009)* | Since L68–69 describe the 1960 & 2013 English releases, either current official Kannada title `ಪವಿತ್ರ ಬೈಬಲ್—ಹೊಸ ಲೋಕ ಭಾಷಾಂತರ` or `ಪವಿತ್ರ ಶಾಸ್ತ್ರಗಳ ನೂತನ ಲೋಕ ಭಾಷಾಂತರ` is understandable — clarify in **KN-3** |
| 85, 448 | `persia`, `daniel2_4` | `ಸೈರಸ್ ದಿ ಗ್ರೇಟ್`, `ಸೈರಸ` | **`ಮಹಾ ಕೋರೆಷ`**, **`ಕೋರೆಷ`** | `jw.org/kn` consistently uses **`ಕೋರೆಷ`** (`gemini` uses `ಕೋರೆಷನು`) |
| 139, 141 | `armageddon`, `great_crowd` | `ಆರ್ಮಗೆಡ್ಡೊನ್`, `ಮಹಾ ಜನಸಮೂಹ` | **`ಅರ್ಮಗೆದೋನ್`**, **`ಮಹಾ ಸಮೂಹ`** *(or `ದೊಡ್ಡ ಸಮೂಹ`)* | Matches `jw.org/kn` NWT Revelation 7:9 & 16:16 |
| 131 | `siloam-tunnel` | `ಸಿಲೋಮ್` | **`ಸಿಲೋವ`** *(secular Kannada: `ಸಿಲೋಮ್`)* | `jw.org/kn` uses `ಸಿಲೋವ` for Siloam |
| 223, 352 | `Ezra`, `Elam_fn` | `ಎಝ್ರ` | **`ಎಜ್ರ`** | Verified on `jw.org/kn` book list |
| 306, 308–312 | `Keturah`, `Jokshan`, `Medan`, `Midian`, `Ishbak`, `Shuah` | `ಕೆತೂರ`, `ಯೊಕ್ಷಾನ`, `ಮೆದಾನ`, `ಮಿದ್ಯಾನ`, `ಯಿಷ್ಬಾಕ`, `ಷೂಹ` | **`ಕೆಟೂರ`**, **`ಯೊಕ್ಷಾನ್`**, **`ಮೆದಾನ್`**, **`ಮಿದ್ಯಾನ್`**, **`ಇಷ್ಬಾಕ್`**, **`ಶೂಹ`** | Verified verbatim in `1 ಪೂರ್ವಕಾಲವೃತ್ತಾಂತ 1:32` on `jw.org/kn` (alongside L307 **`ಜಿಮ್ರಾನ್`**) |
| 418 | `Zedekiah` | `ಝೆದೆಕೀಯ` | **`ಚಿದ್ಕೀಯ`** | Verified on `jw.org/kn` (`gemini` uses `ಚಿದ್ಕೀಯ`) |
| 441 | `Medopersia_c` | `ಮೇದೊ-ಪರ್ಷಿಯ` | **`ಮೇದ್ಯ-ಪರ್ಷಿಯ`** *(or `ಮೇದ್ಯ-ಪರ್ಶಿಯ`)* | Verified on `jw.org/kn` Daniel 2 articles |

---

## 5. Grammar, Orthography, Case-Suffix Sandhi & Typography

1. **Awkward halant-conjunct suffixing & loanword compounds (20 rows in `claude`):**
   In Kannada, attaching consonant-initial suffixes (`-ನಲ್ಲಿ`, `-ನಿಂದ`, `-ನ`) directly to halant-final loanwords without a linking vowel (or ZWNJ `\u200c`) produces stacked consonant conjuncts (`ಟ್ನ`, `ಮ್ನ`, `ಲ್ನ`, `ನ್ಲ`, `ಚ್ಟ`) that render poorly in PDF/ReportLab shaping. Using natural Kannada epenthetic vowel linking (and `\u200c` only where standard on `jw.org/kn` like `ವಾಚ್‌ಟವರ್` / `ಆನ್‌ಲೈನ್`, or hyphen/space) keeps the file clean and readable:
   - `L32`: `ಯುರೋಪ್ನಲ್ಲಿ` → **`ಯುರೋಪಿನಲ್ಲಿ`**
   - `L40`, `L41`, `L48`: `ರೋಮ್ನಲ್ಲಿ` / `ರೋಮ್ನಿಂದ` → **`ರೋಮಿನಲ್ಲಿ`** / **`ರೋಮಿನಿಂದ`**
   - `L42`, `L80`: `ಈಜಿಪ್ಟ್ನಿಂದ` → **`ಈಜಿಪ್ಟಿನಿಂದ`**
   - `L43`, `L452`: `ಇಸ್ರಾಯೇಲ್ನ` → **`ಇಸ್ರಾಯೇಲಿನ`**
   - `L45`: `ಬಾಬೆಲ್ನಿಂದ` → **`ಬಾಬೆಲಿನಿಂದ`**
   - `L52`: `ಗುಟೆನ್ಬರ್ಗ್` → **`ಗುಟೆನ್‌ಬರ್ಗ್`** *(or `ಗುಟೆನ್‌ಬರ್ಗ್` / `ಗುಟೆನ್ಬರ್ಗ್`)*
   - `L53`: `ರಾಟರ್ಡ್ಯಾಮ್ನ ... ಎರಾಸ್ಮಸ್ನಿಂದ` → **`ರಾಟರ್‌ಡ್ಯಾಮಿನ ... ಎರಾಸ್ಮಸನಿಂದ`**
   - `L55`: `ಟಿಂಡೇಲ್ನಿಂದ` → **`ಟಿಂಡೇಲನಿಂದ`**
   - `L66`: `ಕೊಲಂಬಸ್ನಲ್ಲಿ` → **`ಕೊಲಂಬಸಿನಲ್ಲಿ`** *(or `ಕೊಲಂಬಸ್‌ನಲ್ಲಿ`)*
   - `L67`: `ವಾಚ್ಟವರ್` → **`ವಾಚ್‌ಟವರ್`** (`jw.org/kn` standard)
   - `L68`: `ಇಂಗ್ಲೆಂಡ್ನ ಮ್ಯಾಂಚೆಸ್ಟರ್ನಲ್ಲಿ ... ಬೈಬಲ್ನ` → **`ಇಂಗ್ಲೆಂಡಿನ ಮ್ಯಾಂಚೆಸ್ಟರ್‌ನಲ್ಲಿ ... ಬೈಬಲಿನ`**
   - `L69`: `ಆನ್ಲೈನ್` → **`ಆನ್‌ಲೈನ್`** (`jw.org/kn` standard)
   - `L141`: `ಆರ್ಮಗೆಡ್ಡೊನ್ನಿಂದ` → **`ಅರ್ಮಗೆದೋನಿನಿಂದ`**
   - `L168`: `ಜಪಾನ್ನಲ್ಲಿ` → **`ಜಪಾನಿನಲ್ಲಿ`**
   - `L172`, `L174`, `L147`: fixed in Section 2 above.
2. **Straight ASCII quotation marks (7 rows in `claude`):** `L58`, `L65`, `L68`, `L69`, `L70`, `L74`, `L135` use straight `"..."` → replace with typographic **`“...”`** (matching `english`, `gemini`, and `jw.org/kn` `“ಶಾಂತಿ ಮತ್ತು ಭದ್ರತೆ!”`).
3. **Inconsistent spelling of America / China / Xia / Athaliah:**
   - `ಅಮೇರಿಕ` → **`ಅಮೆರಿಕ`** across 8 rows (`L60`, `L61`, `L90`, `L132`, `L148`, `L170`, `L444`, `L455`), matching `jw.org/kn` (`ಆಂಗ್ಲೋ-ಅಮೆರಿಕನ್`).
   - `L511 western-xia_c`: `ಪಶ್ಚಿಮ ಕ್ಸಿಯ` vs. `L160` `ಕ್ಸಿಯಾ` → standardize to **`ಪಶ್ಚಿಮ ಷಿಯಾ`** (or **`ಪಶ್ಚಿಮ ಕ್ಸಿಯಾ`**).
   - `L520–521 three-kingdoms_c` / `sixteen-kingdoms_c`: `ಚೀನ` → **`ಚೀನಾ`** (matching `L507`).
   - `L386 Athaliah`: `ರಾಣಿ ಅತಲ್ಯ` → `ರಾಣಿ ಅಥಲ್ಯ` / `ಅತಲ್ಯ ರಾಣಿ`.
4. **Numerals:** Keep **ASCII `0–9`** across all rows (matches `python/6000.py`, all 26 `checked=True` rows `L471–L496`, `claude`, `gemini`, and modern `jw.org/kn`).
5. **Consecutive token check:** The 3 regex hits in `claude` (`L144` `ರಾಷ್ಟ್ರದ ... ಸಾಮ್ರಾಜ್ಯ`, `L172` `ಅಲಾನ್ಸ್ರ`, `L174` `ಫ್ರಾಂಕ್ಸ್ರ`) were caused by `-ರ` suffix splitting on `ಅಲಾನ್ಸ್ರ`/`ಫ್ರಾಂಕ್ಸ್ರ` (fixed in Section 2) and valid `L144` phrasing. Zero actual duplicated words!

---

## 6. Questions Before Applying Changes

1. **KN-1 (Base population & overrides):** Approve populating all **509** untranslated raw-English active rows in `text` from **`claude` (`col 12`)** while **preserving the existing SOV layout** (`L19 age_kings = 'ನೇ ವಯಸ್ಸಿನಲ್ಲಿ ರಾಜನಾದನು'` and `L50 became_king = ' '`) and applying all unambiguous factual, transliteration, footnote, and orthography fixes in Sections 1–3 & 5?
2. **KN-2 (Era markers — `77` rows):** Replace `claude`'s non-JW `ಪೂ.ಸಾ.ಯು.` / `ಸಾ.ಯು.` with `jw.org/kn` neutral **`ಸಾ.ಶ.ಪೂ.` / `ಸಾ.ಶ.`** (recommended for `B.C.E.`/`C.E.`), or use traditional **`ಕ್ರಿ.ಪೂ.` / `ಕ್ರಿ.ಶ.`** (also seen on `jw.org/kn` and in `gemini`)?
3. **KN-3 (JW Kannada NWT 2020 names & citations):** Adopt verified `jw.org/kn` 2020 NWT forms throughout (`ನ್ಯಾಯಸ್ಥಾಪಕರು` for Judges on L22/L368, `ಕೋರೆಷ` for Cyrus on L85/L448, `ಮೇದ್ಯ-ಪರ್ಷಿಯ` on L441, `ಚಿದ್ಕೀಯ` on L418, `ಅರ್ಮಗೆದೋನ್`/`ಮಹಾ ಸಮೂಹ` on L139/L141, `ಎಜ್ರ`/`ಯೆಹೂದಿತ`/`ಜಿಮ್ರಾನ್`/`ಕೆಟೂರ`/`ಶೂಹ`/`ಇಷ್ಬಾಕ್`), and confirm **`2 ತಿಮೊತಿ`** (NWT 2020) vs. `2 ತಿಮೊಥೆಯ` (L41), **`ಪವಿತ್ರ ಬೈಬಲ್—ಹೊಸ ಲೋಕ ಭಾಷಾಂತರ`** vs. `ನೂತನ ಲೋಕ ಭಾಷಾಂತರ` (L68–L69), and **`(w20 ಮೇ)`** vs. `(w20 May)` (L95)?
4. **KN-4 (Verse markers & `Hoshea`/`Hosea` disambiguation):** Standardize `(ವ5)` → **`(ವ. 5)`** (with period and space, keeping `30b`/`31a` ASCII) on L86, L88, L92, and disambiguate duplicate `ಹೋಷೇಯ` on **L424 `Hoshea`** vs. **L425 `Hosea`** (e.g., `ಹೋಷೇಯ (ರಾಜ)` vs. `ಹೋಶೇಯ`)?
