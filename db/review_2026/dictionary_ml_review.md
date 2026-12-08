# Audit & Proposed Fixes for `db/dictionary_ml.csv` (Branch `6.12`)

## Applied Status (2026-12-08, branch `6.12`)

- **Updated active `text` (`row[1]`) rows:** **509** out of 539 active rows (preserving **30** already-valid rows: `L2` `6.12`, `L19` `വയസ്സിൽ രാജാവായി`, `L50` `' '`, `L126` `618-690, 705-907`, and `L471–L496` 26 numeric spans; header row, all 33 `deprecated` rows, and all non-text columns `c != 1` left byte-for-byte untouched).
- **Confirmed conventions applied:**
  - **ML-1 (Base & Overrides):** Populated from audited `claude` (`col 12`) with all verified Section 1–5 overrides (`L19`/`L50` SOV layout preserved, 3 Kannada cross-script characters fixed on `L73`/`L86`/`L450`, `L85` `സെർക്സസ് I`, `L424` `ഹോശേ` vs. `L425` `ഹോശേയ`, `L11` `–`, `L208` `Barak` preserving `ബാരാക്, ദെബോരാ, യായേൽ`, `3/3` Sumerian cuneiform parity on `L117`/`L151`/`L152`, footnotes `L349–L369` fixed, `L505` ASCII `P52`, typographic quotes `“...”`, zero ZWSP/BOM).
  - **ML-2 (Era Markers):** All 77 dated/era rows standardized to JW Malayalam NWT **`പൊ.യു.മു.`** / **`പൊ.യു.`**.
  - **ML-3 (Numerals):** ASCII digits **`0–9`** retained across all active rows (`L2` `'6.12'`, `L505` `'P52'`).
  - **ML-4 (Circa, Verse Markers, NWT Terminology & References):** Full JW NWT **`ഏകദേശം`** retained across all 29 circa rows (normalized to single `ഏകദേശം` on `L106`), Daniel 11 verse markers compactly localized to **`(വാ. ...)`** (`L86`, `L88`, `L92`), `(w20 മേയ്)` (`L95`) and `QfR 26/2, 25/11` (`L135`) localized/preserved, NWT book titles (`പുതിയ ലോക ഭാഷാന്തരം`, `വെളിപാട്`, `ഉൽപത്തി`, `യെഹെസ്കേൽ`, `സെഖര്യാവു`, `2 തിമൊഥെയൊസ്`) and terms (`മിശിഹാ`, `യോസേഫ്`, `കോരേഷ്`, `മാഗോഗിലെ ഗോഗ്`, `ചെമ്മരിയാടുകളും കോലാടുകളും`, `ഒരു മഹാപുരുഷാരം`, `വ്യവസ്ഥിതിയുടെ അവസാനം`, `വടക്കേ രാജാവ്`/`തെക്കേ രാജാവ്`, modern digital `ഇസ്രായേൽ`/`ഇസ്ഹാക്ക്`) applied.
- **Post-write integrity verification:** Passed (`573` lines, `15` columns, LF `\n` line endings, `0` edits to header/deprecated/non-text columns, `3/3` cuneiform parity, `L208 Barak` intact, `0` unintended blank active rows, `0` ZWSP/BOM).

## Summary of Findings

Out of **539 active translatable rows** in [dictionary_ml.csv](../dictionary_ml.csv) (572 data rows total; 33 `deprecated`; 15 columns; LF line endings), **`0 / 539`** are marked `checked=True`. Across the active `text` column (`row[1]`):
- **1** active row contains Malayalam (`L19 age_kings`: `വയസ്സിൽ രാജാവായി`), intentionally paired with blank `L50 became_king` (`' '`) for Malayalam SOV word order in `python/reportlab_6000.py` (`", " + became_king + f" {age} " + age_kings`).
- **28** active rows are pure numeric / version strings (`L2 version`: `6.12`, `L126 tang-dynasty2`: `618-690, 705-907`, and `L471–L496`: 26 date ranges).
- **509** active rows in `text` remain **untranslated raw or stale English** (`455` matching current `english` + `54` pre-sync `english` variants predating the Batch 1 `6.12` reference sync, such as `Schammah` `L282`, `Jeoahaz` `L400`, `Jeoahaz and Jehoash` `L401`, `Schallum` `L420`, `Habakuk` `L431`, `400 year infliction` `L83`/`L101`, `pyramids build` `L148`, and old `BC`/`BCE`/`CE`/`AD` era markers).

### Base Column Assessment (`claude` vs. `gemini` vs. `google` / `chatgpt` / `deepl`)

All non-empty machine/LLM candidate columns were audited across all 539 active rows (`claude` `col 12`: 511 non-empty, `gemini` `col 11`: 511, `google` `col 9`: 174, `chatgpt` `col 10`: 174, `deepl` `col 13`: 174):
- **Recommended Base Column: `claude` (`col 12`)** — It is dramatically cleaner than `gemini` and `google`:
  - **100% Malayalam coverage on all 510 translatable rows** (the 28 empty rows in `claude` are `L2` `6.12`, `L19` already in `text`, and `L471–L496` pure numeric spans; `L126` is pure numeric). By contrast, `gemini` has **38 cross-script/untranslated rows** (22 full rows in **Tamil** script on `L260–L276`, `L279–L283`, mixed Tamil on `L132` & `L395`, **Telugu** on `L248` & `L65`, **Gujarati** on `L65`, **Gurmukhi** on `L236`, **Hebrew + Devanagari** on `L322` & `L388`, **Kannada** in `L24`/`L29`/`L432`/`L435–439`, NFD decomposed `ൊ` on `L76`, and raw lowercase English `mahalath/`/`basemath` on `L277–L278`) plus severe factual hallucinations (`L503` `First Council of Nicaea` → `ഒട്ടോമൻ നൈസീഷ്യൻ സൂനഹദോസ്` = "Ottoman Nicene Council", `L175` `നൂറ്റാണ്ടു യുദ്ധം`, `L41` `2 തിക്കൊദ്യൊസ്`, `L72` `കൊഡെക്സ് വടിക്കാൻ`, `L63` `ചാവടൽ`, `L369` `ഗിൽബെയോൻ`).
  - **Preserves all 3/3 Sumerian cuneiform sequences** (`L117`, `L151`, `L152`), whereas `google` drops all 3.
  - **Zero ZWSP (`\u200b`), BOM (`\ufeff`), ZWNJ (`\u200c`), or NFD decomposed characters** (`google` has 5 ZWNJ rows; `gemini` has 1 ZWNJ and 1 NFD row). *(Note: modern Malayalam chillus in all columns use atomic Unicode 5.1+ codepoints `\u0d7a–\u0d7f`, so ZWJ `\u200d` count is 0.)*
  - **100% numeric & era parity** across all 77 dated rows (except `L62` spelling `4th` in words as `നാലാം`) and avoids the classic `google` traps (`L22` `ജഡ്ജിമാരുടെ സമയം`, `L29` `7 തവണ`, `L83`/`L101` `അധിനിവേശം`, `L89`/`L91` `ദക്ഷിണേന്ത്യയിലെ രാജാവ്` = "King of South India", `L97` `കഴിഞ്ഞ ദിവസങ്ങൾ`, `L114` `ലാച്ചിഷ് അക്ഷരങ്ങൾ`, `L137` active voice, `L25` dropped `33`, `L46`/`L47`/`L48` dropped `B.C.E.`/`C.E.`).
- **Required Overrides on Top of `claude` (`col 12`):** `claude` must **not** be copied verbatim—it requires targeted overrides before populating `text`:
  1. **Preserve SOV layout (`L19`/`L50`)** (`claude` leaves `L19` empty and fills `L50`, which would render backwards!).
  2. **Fix 3 Kannada cross-script characters** embedded in `claude` (`L73`, `L86`, `L450`).
  3. **Fix severe LLM errors/calques:** `L85` garbled **`സ്ഥഹ I`** (for Xerxes I), `L424`/`L425` duplicate **`ഹോശേ`** (conflating King Hoshea `ഹോശേ` and Prophet Hosea `ഹോശേയ`), `L11` `to` (`മുതൽ`), `L84`/`L450`/`L85` transliterated `ദി ഗ്രേറ്റ്`, `L106` transliterated `ദ`, `L117` transliterated `ആൻഡ്`, `L132` missing `ലോകശക്തി`, `L138` `ശേഖരണം`, and `L256` `യൂദ` → `യഹൂദാ`.
  4. **Apply verified `jw.org/ml` NWT terminology & book names:** official era markers (`പൊ.യു.മു.`/`പൊ.യു.` vs. `ബി.സി.ഇ.`/`സി.ഇ.`), Bible title (`പുതിയ ലോക ഭാഷാന്തരം` replacing `പുതിയ ലോക പരിഭാഷ`), book names (`ഉൽപത്തി`, `വെളിപാട്`, `യെഹെസ്കേൽ`, `ഹോശേയ`, `സെഖര്യാവു`, `2 തിമൊഥെയൊസ്`), and theological terms (`മിശിഹാ`, `യോസേഫ്`, `കോരേഷ്`, `മാഗോഗിലെ ഗോഗ്`, `ചെമ്മരിയാടുകളും കോലാടുകളും`, `ഒരു മഹാപുരുഷാരം`, `വ്യവസ്ഥിതിയുടെ അവസാനം`, `വടക്കേ രാജാവ്`/`തെക്കേ രാജാവ്`).

| Issue Category | Flagged Active Rows | Examples |
|---|---:|---|
| **1. Critical: Untranslated `text`, SOV layout, Kannada homoglyphs, duplicates & `claude` hallucinations** | 509 in `text` *(incl. 54 stale EN; 7 critical `claude` fixes)* | `text` has **509** untranslated English rows; `claude` reverses `L19`/`L50` SOV slots; embeds Kannada chars in `L73` (`ಡ`/`್`), `L86` (`ಯ`/`ಿ`), `L450` (`ೇ`); garbles Xerxes I as **`സ്ഥഹ I`** (`L85`); duplicates **`ഹോശേ`** across `L424 Hoshea` & `L425 Hosea`; cuneiform 3/3 intact in `claude`/`gemini` (0/3 in `google`) |
| **2. Severe MT / LLM blunders & English calques in `claude`** | 14 | `L11` `to` (`മുതൽ` without `വരെ` → `–`); `L84`/`L450`/`L85` raw `ദി ഗ്രേറ്റ്`; `L106` raw `ദ`; `L117` raw `ആൻഡ്`; `L132` missing `ലോകശക്തി`; `L136` `ഗോഗ് ഓഫ് മാഗോഗ്`; `L137` `ആടുകളും` → `ചെമ്മരിയാടുകളും`; `L138` `ശേഖരണം`; `L141` `വലിയ ജനക്കൂട്ടം` → `മഹാപുരുഷാരം`; `L67` `സ്കൂൾ ഓഫ് ഗിലെയദ്`; `L68–69` `പുതിയ ലോക പരിഭാഷ` → `പുതിയ ലോക ഭാഷാന്തരം`; `L96` `കാര്യ-ക്രമത്തിന്റെ പരിസമാപ്തി` |
| **3. Untranslated entries, footnotes (`*_fn`), Bible books & proper names** | 509 *(text)* / ~30 *(base)* | `L256` `യൂദ` (Jude) → **`യഹൂദാ`** (Judah); `L82`/`L162`/`L203` secular `ജോസഫ്` → NWT **`യോസേഫ്`**; `L85`/`L448` `സൈറസ്`/`കോരേശ്` → **`കോരേഷ്`**; footnotes `L349–L369` & prophets `L419–L434` (`ഉൽപ്പത്തി` → `ഉൽപത്തി`, `യഹസ്കേൽ` → `യെഹെസ്കേൽ`, `സെഖർയ്യ` → `സെഖര്യാവു`) |
| **4. Era markers, circa (`ഏകദേശം`), verse markers & JW NWT consistency** | ~115 | `claude` mixes `ബി.സി.ഇ.` (35), `സി.ഇ.` (28), `ബി.സി.` (14 rows), and `ക്രി.വ.` (`L73`) vs. official JW Malayalam **`പൊ.യു.മു.`** / **`പൊ.യു.`**; `ഏകദേശം` (29 rows) vs. compact `ഏക.`/`സു.`; `(5-ാം വചനം)` (`L86`/`L88`/`L92`) vs. `(വാ. 5)`; `(w20 മേയ്)` (`L95`) intact |
| **5. Grammar, orthography, numerals & typography** | ~18 | `L36` `പരിഛേദന` → `പരിച്ഛേദന`; `L69` `പരിഷ്ക്കരിച്ച` → `പരിഷ്കരിച്ച`; `L24`/`L29` `മശിഹ` → `മിശിഹാ`; `L161` `സെപ്തംബർ` → `സെപ്റ്റംബർ`; `L396`/`L402` `(ഒറ്റക്ക്)` → `(ഒറ്റയ്ക്ക്)`/`(മാത്രം)`; `L98`/`L386`/`L445` SOV title placement; `L504` `ഓക്സൈറിഞ്ചസ് പാപ്പൈറൈ` → `ഓക്സിറിഞ്ചസ് പാപ്പിറസ്`; straight `"..."` → `“...”`; ASCII `0–9` numerals (`൦–൯` = 0 across all cols) |

*(Total active rows flagged in `text` for population/update: **509**; total active rows already valid as-is: **30**, comprising `L19` Malayalam `വയസ്സിൽ രാജാവായി`, `L50` intentional blank `' '`, `L2` `6.12`, `L126` `618-690, 705-907`, and `L471–L496` 26 numeric spans.)*

---

## 1. Critical Factual, Copy-Paste, SOV Layout, Cross-Script & Cuneiform Bugs

### A. Candidate Base Defects & Critical Overrides (`claude` `col 12`)

| Line | Key | English | Issue in `claude` (or `gemini`/`google`) | Proposed Target (`text`) | Issue |
|---:|---|---|---|---|---|
| 19 | `age_kings` | `' '` | `claude`: `''` (empty); `text` & `gemini`: `വയസ്സിൽ രാജാവായി` | `വയസ്സിൽ രാജാവായി` *(keep existing `text`!)* | `python/reportlab_6000.py` L526 formats `", " + became_king + f" {age} " + age_kings`; overwriting from `claude` breaks SOV rendering! |
| 50 | `became_king` | `becomes king at age` | `claude`: `വയസ്സിൽ രാജാവാകുന്നു`; `text` & `gemini`: `' '` | `' '` *(keep existing `text`!)* | Intentional blank SOV slot paired with `L19` |
| 73 | `leningrad_codex` | `Leningrad Codex written in Cairo 1008 C.E.` | `claude`: `ലെനിൻഗ്രാಡ್ കോഡക്സ് 1008 ക്രി.വ. കൈറോയിൽ എഴുതപ്പെട്ടു` | `ലെനിൻഗ്രാഡ് കോഡക്സ് 1008 പൊ.യു.-ൽ കൈറോയിൽ എഴുതപ്പെട്ടു` | **Kannada `ಡ` + `್` (`\u0ca1\u0ccd`)** in `കോഡക്സ്` (`കോഡക്സ്` → replace with Malayalam `ഡ` + `്`); also `ക്രി.വ.` → standard era marker |
| 85 | `persia` | `Cyrus the Great, Cambyses II, Darius I 490 B.C.E., Xerxes I 480 B.C.E. (husband of Esther, Daniel 11:2)` | `claude`: `സൈറസ് ദി ഗ്രേറ്റ്, കാംബിസസ് II, ദാര്യാവേശ് I 490 ബി.സി.ഇ., സ്ഥഹ I 480 ബി.സി.ഇ. (എസ്ഥേറിന്റെ ഭർത്താവ്, ദാനിയേൽ 11:2)` | `മഹാനായ കോരേഷ്, കാംബിസസ് II, ദാര്യാവേശ് I 490 പൊ.യു.മു., സെർക്സസ് I 480 പൊ.യു.മു. (എസ്ഥേറിന്റെ ഭർത്താവ്, ദാനിയേൽ 11:2)` | **Garbled `സ്ഥഹ I`** for `Xerxes I` + raw English calque `ദി ഗ്രേറ്റ്` + secular `സൈറസ്` (`കോരേഷ്` in JW NWT) |
| 86 | `king_north` | `Seleucus I Nicator (v5) Syria to Antiochus III (v10) and Seleucus IV (v18, 19) down to Octavian (v20) and Tiberius (v21-24)` | `claude`: `സെലൂക്കസ് I നിക്കേറ്റർ (5-ാം വചനം) സിറിയ മുതൽ ...` | `സെലൂക്കസ് I നിക്കേറ്റർ (വാ. 5) സിറിയ മുതൽ അന്ത്യോക്കസ് III (വാ. 10), സെലൂക്കസ് IV (വാ. 18, 19), ഒക്ടേവിയൻ (വാ. 20), ടൈബേരിയസ് (വാ. 21-24) വരെ` | **Kannada `ಯ` + `ಿ` (`\u0caf\u0cbf`)** in `സിറിയ` → replace with Malayalam `യ` + `ി` (`സിറിയ`); see ML-3 for verse marker format |
| 424 | `Hoshea` | `Hoshea` | `claude`: `ഹോശേ` *(identical to L425!)* | `ഹോശേ` | King of Israel (2 Kings 15:30; 17:1) — verified `ഹോശേ` on `jw.org/ml` |
| 425 | `Hosea` | `Hosea` | `claude`: `ഹോശേ` *(duplicate of L424!)* | `ഹോശേയ` | Prophet/Book Hosea — verified `ഹോശേയ` on `jw.org/ml`; disambiguates `L424` vs `L425` |
| 450 | `daniel2_6` | `Alexander the Great` | `claude`: `അലക്സാണ്ടർ ദി ഗ്രേറ്റ്` | `മഹാനായ അലക്സാണ്ടർ` | **Kannada `ೇ` (`\u0cc7`)** in `ഗ്രേറ്റ്` + raw English calque `ദി ഗ്രേറ്റ്` |

### B. Sumerian Cuneiform Parity (`L117`, `L151`, `L152`)
- **`L117 gilgamesh`**, **`L151 ur3`**, **`L152 hammurabi`**: Both `claude` and `gemini` preserve all Sumerian cuneiform sequences byte-for-byte (`𒇽𒆥𒄄𒀀𒀝𒂵`, `𒋀𒀕𒆠`, `𒄩𒄠𒈬𒊏𒁉`). *(Do not use `google`, which strips all 3.)*
- On **`L117`**, `claude` translates `and` via English transliteration (`ഗിൽഗമേഷ് ആൻഡ് അഗ 𒇽𒆥𒄄𒀀𒀝𒂵`) → fix to **`ഗിൽഗമേഷും അഗയും 𒇽𒆥𒄄𒀀𒀝𒂵`**.

*(Note on `L446 daniel2_2` `destroys Jerusalem` and `L453 daniel2_9` `Destroys Jerusalem`: both render `യെരൂശലേം നശിപ്പിക്കുന്നു` in `claude` and `gemini`. Because Malayalam has no uppercase/lowercase distinction, this duplicate matches the English distinction `d` vs. `D` and is intentional.)*

---

## 2. Severe Machine-Translation Blunders & English Calques in `claude` Base

*(Plus comparison notes on `google` / `gemini` traps avoided by selecting `claude`.)*

| Line | Key | English | `claude` Base | Proposed Target (`text`) | Issue |
|---:|---|---|---|---|---|
| 11 | `to` | `to` | `മുതൽ` | `–` *(or `വരെ`)* | Used in `{born} {dict['to']} {died} {dict['BCE']}` (`python/reportlab_6000.py` L408); `മുതൽ` ("from") leaves `4026 മുതൽ 3096` missing closing `വരെ` ("until/to"), and `വരെ` between years reads "until". En-dash `–` (`4026 – 3096 പൊ.യു.മു.`, matching `ja`/`ko` `～`) is natural in Malayalam |
| 67 | `gilead_school` | `Watchtower Bible School of Gilead begins on Monday, February 1, 1943` | `1943 ഫെബ്രുവരി 1 തിങ്കളാഴ്ച വാച്ച്ടവർ ബൈബിൾ സ്കൂൾ ഓഫ് ഗിലെയദ് ആരംഭിക്കുന്നു` | `1943 ഫെബ്രുവരി 1 തിങ്കളാഴ്ച ഗിലെയാദ് വാച്ച്ടവർ ബൈബിൾ സ്കൂൾ ആരംഭിക്കുന്നു` | Untranslated English `"School of"` (`സ്കൂൾ ഓഫ് ഗിലെയദ്`) |
| 68 | `new_world_translation1` | `“New World Translation of the Holy Scriptures” released in Manchester, England on June 18, 1960, reintroduces the name Jehovah in many parts of the Bible` | `1960 ജൂൺ 18-ന് ഇംഗ്ലണ്ടിലെ മാഞ്ചസ്റ്ററിൽ "വിശുദ്ധ തിരുവെഴുത്തുകളുടെ പുതിയ ലോക പരിഭാഷ" പ്രകാശനം ചെയ്യപ്പെട്ടു, ബൈബിളിന്റെ പല ഭാഗങ്ങളിലും യഹോവ എന്ന നാമം പുനഃസ്ഥാപിക്കുന്നു` | `1960 ജൂൺ 18-ന് ഇംഗ്ലണ്ടിലെ മാഞ്ചസ്റ്ററിൽ “വിശുദ്ധ തിരുവെഴുത്തുകളുടെ പുതിയ ലോക ഭാഷാന്തരം” പ്രകാശനം ചെയ്യപ്പെട്ടു, ബൈബിളിന്റെ പല ഭാഗങ്ങളിലും യഹോവ എന്ന നാമം പുനഃസ്ഥാപിക്കുന്നു` | Official `jw.org/ml` NWT title is **`പുതിയ ലോക ഭാഷാന്തരം`** (`google` L69 uses it; `claude`/`gemini` used `പരിഭാഷ`); also straight quotes → `“...”` |
| 69 | `new_world_translation2` | `Revised “New World Translation of the Holy Scriptures” released at annual meeting 2013, optimized to be used digitally and online` | `2013 വാർഷിക യോഗത്തിൽ പരിഷ്ക്കരിച്ച "വിശുദ്ധ തിരുവെഴുത്തുകളുടെ പുതിയ ലോക പരിഭാഷ" പ്രകാശനം ചെയ്യപ്പെട്ടു, ഡിജിറ്റൽ ആയും ഓൺലൈനിലും ഉപയോഗിക്കാൻ അനുകൂലമാക്കി` | `2013 വാർഷിക യോഗത്തിൽ പരിഷ്കരിച്ച “വിശുദ്ധ തിരുവെഴുത്തുകളുടെ പുതിയ ലോക ഭാഷാന്തരം” പ്രകാശനം ചെയ്യപ്പെട്ടു, ഡിജിറ്റലായും ഓൺലൈനിലും ഉപയോഗിക്കാൻ അനുയോജ്യമാക്കി` | `പുതിയ ലോക പരിഭാഷ` → **`പുതിയ ലോക ഭാഷാന്തരം`**; typo `പരിഷ്ക്കരിച്ച` → `പരിഷ്കരിച്ച`; `ഡിജിറ്റൽ ആയും` → `ഡിജിറ്റലായും` |
| 84 | `Alexander` | `Alexander the Great (Daniel 11:3)` | `അലക്സാണ്ടർ ദി ഗ്രേറ്റ് (ദാനിയേൽ 11:3)` | `മഹാനായ അലക്സാണ്ടർ (ദാനിയേൽ 11:3)` | English calque `ദി ഗ്രേറ്റ്` → **`മഹാനായ അലക്സാണ്ടർ`** |
| 96 | `time_of_end` | `Presence of Christ, Conclusion of the system of things (Matthew 24:3), the last days (2 Timothy 3:1)` | `ക്രിസ്തുവിന്റെ സാന്നിധ്യം, കാര്യ-ക്രമത്തിന്റെ പരിസമാപ്തി (മത്തായി 24:3), അന്ത്യദിനങ്ങൾ (2 തിമൊഥെയോസ് 3:1)` | `ക്രിസ്തുവിന്റെ സാന്നിധ്യം, വ്യവസ്ഥിതിയുടെ അവസാനം (മത്തായി 24:3), അന്ത്യനാളുകൾ (2 തിമൊഥെയൊസ് 3:1)` | Non-NWT calque `കാര്യ-ക്രമത്തിന്റെ പരിസമാപ്തി`; verified `jw.org/ml` uses **`വ്യവസ്ഥിതിയുടെ അവസാനം`** (Matthew 24:3) and `അന്ത്യനാളുകൾ`/`അന്ത്യകാലം` |
| 106 | `Herodotus` | `Herodotus c. 484–425 B.C.E., writes The Histories` | `ഹെറോഡോട്ടസ് ഏകദേശം 484 – ഏകദേശം 425 ബി.സി., ദ ഹിസ്റ്ററീസ് എഴുതി` | `ഹെറോഡോട്ടസ് ഏകദേശം 484–425 പൊ.യു.മു., ‘ദി ഹിസ്റ്ററീസ്’ എഴുതി` *(or `‘ചരിത്രങ്ങൾ’`)* | Transliterated English article `ദ` (`The`); also note `english` updated to `484–425` (single `c.`) and `ബി.സി.` → `പൊ.യു.മു.` |
| 117 | `gilgamesh` | `Gilgamesh and Aga 𒇽𒆥𒄄𒀀𒀝𒂵` | `ഗിൽഗമേഷ് ആൻഡ് അഗ 𒇽𒆥𒄄𒀀𒀝𒂵` | `ഗിൽഗമേഷും അഗയും 𒇽𒆥𒄄𒀀𒀝𒂵` | Transliterated English conjunction `ആൻഡ്` ("and") |
| 132 | `Angloamerica2` | `The Anglo-American World Power is symbolized by the feet of iron mixed with clay in the prophecy in Daniel 2:33, 41-43` | `ആംഗ്ലോ-അമേരിക്ക ദാനിയേൽ 2:33, 41-43 പ്രവചനത്തിലെ ഇരുമ്പും കളിമണ്ണും ചേർന്ന കാലടികളാൽ പ്രതീകപ്പെടുത്തപ്പെടുന്നു` | `ദാനിയേൽ 2:33, 41-43 പ്രവചനത്തിലെ ഇരുമ്പും കളിമണ്ണും കലർന്ന പാദങ്ങളാൽ ആംഗ്ലോ-അമേരിക്കൻ ലോകശക്തിയെ ചിത്രീകരിച്ചിരിക്കുന്നു` | Missing **`ലോകശക്തി`** ("World Power" from updated `english`); clunky passive `പ്രതീകപ്പെടുത്തപ്പെടുന്നു` |
| 136 | `gog_of_magog` | `Attack of Gog of Magog (Ezekiel 38:1, 2, 9-12, 18-23)` | `ഗോഗ് ഓഫ് മാഗോഗിന്റെ ആക്രമണം (യഹസ്കേൽ 38:1, 2, 9-12, 18-23)` | `മാഗോഗിലെ ഗോഗിന്റെ ആക്രമണം (യെഹെസ്കേൽ 38:1, 2, 9-12, 18-23)` | Transliterated English `"Gog of Magog"`; verified `jw.org/ml` uses **`മാഗോഗിലെ ഗോഗ്`** + **`യെഹെസ്കേൽ`** |
| 137 | `sheep_goat` | `Earth’s inhabitants are judged, separating sheep and goats (Matthew 25:31-33)` | `ഭൂമിയിലെ നിവാസികൾ വിധിക്കപ്പെടുന്നു, ആടുകളും കോലാടുകളും വേർതിരിക്കപ്പെടുന്നു (മത്തായി 25:31-33)` | `ഭൂമിയിലെ നിവാസികൾ വിധിക്കപ്പെടുന്നു, ചെമ്മരിയാടുകളെയും കോലാടുകളെയും വേർതിരിക്കുന്നു (മത്തായി 25:31-33)` | Generic `ആടുകൾ` instead of NWT Matthew 25:32 **`ചെമ്മരിയാടുകൾ`** (verified on `jw.org/ml`) |
| 138 | `anointed` | `Gathering of Kingdom rulers (Matthew 24:31; 1 Corinthians 15:50-53; 1 Thessalonians 4:15-17)` | `രാജ്യ ഭരണകർത്താക്കളുടെ ശേഖരണം (മത്തായി 24:31; 1 കൊരിന്ത്യർ 15:50-53; 1 തെസ്സലൊനീക്യർ 4:15-17)` | `രാജ്യഭരണാധികാരികളുടെ കൂട്ടിച്ചേർക്കൽ (മത്തായി 24:31; 1 കൊരിന്ത്യർ 15:50-53; 1 തെസ്സലൊനീക്യർ 4:15-17)` | `ശേഖരണം` means collecting objects/donations, not gathering persons (`കൂട്ടിച്ചേർക്കൽ` / `ഒത്തുചേരൽ`) |
| 141 | `great_crowd` | `A great crowd survives Armageddon (Revelation 7:9, 14; Psalm 37:9-11)` | `ഒരു വലിയ ജനക്കൂട്ടം അർമ്മഗെദോനിൽ നിന്ന് രക്ഷപ്പെടുന്നു (വെളിപ്പാട് 7:9, 14; സങ്കീർത്തനം 37:9-11)` | `ഒരു മഹാപുരുഷാരം അർമ്മഗെദ്ദോനെ അതിജീവിക്കുന്നു (വെളിപാട് 7:9, 14; സങ്കീർത്തനം 37:9-11)` | Generic `വലിയ ജനക്കൂട്ടം` instead of NWT Revelation 7:9 **`മഹാപുരുഷാരം`**; `അർമ്മഗെദ്ദോൻ` (matching `L139` & `jw.org/ml`); `വെളിപ്പാട്` → **`വെളിപാട്`** |
| 532 | `Mamluk_c` | `Mamluk Sultanate` | `മംലൂക്ക് സുൽത്താനത്ത്` | `മംലൂക്ക് സുൽത്താനേറ്റ്` | Non-standard Malayalam spelling `സുൽത്താനത്ത്` → `സുൽത്താനേറ്റ്` |

---

## 3. Untranslated English in `text`, Footnotes (`*_fn`) & Proper Names

### A. Status of `text` & Non-NWT Proper Names in `claude`
- **509 active rows** in `text` must be populated from the audited `claude` base (leaving `L2`, `L19`, `L50`, `L126`, `L471–L496` untouched).
- In `claude`, **all 510 translatable rows** are in Malayalam (zero raw English entries left), **except** the following proper-name / biblical-name mismatches that conflict with JW Malayalam NWT (`jw.org/ml`):

| Line | Key | English | `claude` Base | Proposed Target (`text`) | Issue |
|---:|---|---|---|---|---|
| 82 | `joseph_sold` | `Joseph sold as a slave at the age of 17 – Gen 37:2` | `ജോസഫ് 17 വയസ്സിൽ അടിമയായി വിൽക്കപ്പെട്ടു – ഉൽപ്പത്തി 37:2` | `യോസേഫ് 17 വയസ്സിൽ അടിമയായി വിൽക്കപ്പെട്ടു – ഉൽപത്തി 37:2` | Secular English `ജോസഫ്` → NWT **`യോസേഫ്`**; `ഉൽപ്പത്തി` → **`ഉൽപത്തി`** |
| 162 | `joseph_jacob_reunited` | `Joseph and Jacob reunited in Egypt – 1728 B.C.E. (Gen 45:11; 47:9)` | `1728 ബി.സി.ഇ.-ൽ ജോസഫും യാക്കോബും ഈജിപ്തിൽ പുനഃസമ്മേളനം – (ഉൽപ്പത്തി 45:11; 47:9)` | `1728 പൊ.യു.മു.-ൽ യോസേഫും യാക്കോബും ഈജിപ്തിൽ പുനഃസംഗമിച്ചു (ഉൽപത്തി 45:11; 47:9)` | Secular `ജോസഫ്` → **`യോസേഫ്`**; stray `–` before `(`; `ഉൽപ്പത്തി` → `ഉൽപത്തി` |
| 203 | `Joseph` | `Joseph` | `ജോസഫ്` | `യോസേഫ്` | Same as `L82` / `L162` |
| 256 | `Judah` | `Judah` | `യൂദ` | `യഹൂദാ` | `യൂദ` is NT *Jude*, not OT patriarch/tribe **`യഹൂദാ`** |
| 383 | `Jehoshaphat` | `Jehoshaphat` | `യഹോശാഫാത്ത്` | `യഹോശാഫാത്ത്` *(or `യെഹോശാഫാത്ത്`)* | Verified `യഹോശാഫാത്ത്` on `jw.org/ml` (2 Chronicles 17:1) |
| 418 | `Zedekiah` | `Zedekiah` | `സിദെക്കീയ` | `സിദെക്കീയാവ്` | Verified `സിദെക്കീയാവ്` on `jw.org/ml` (alongside `സിദെക്കീയാ`) |
| 419 | `Zechariah` | `Zechariah` | `സെഖർയ്യ` | `സെഖര്യാവു` *(or `സെഖര്യാവ്`)* | Verified `സെഖര്യാവു` on `jw.org/ml` |
| 434 | `Obadiah` | `Obadiah` | `ഓബദ്യ` | `ഓബദ്യാവ്` | Verified `ഓബദ്യാവ്` on `jw.org/ml` |
| 448 | `daniel2_4` | `Cyrus decrees return` | `കോരേശ് മടങ്ങിപ്പോകാൻ ഉത്തരവ് പുറപ്പെടുവിക്കുന്നു` | `കോരേഷ് മടങ്ങിപ്പോകാൻ ഉത്തരവ് പുറപ്പെടുവിക്കുന്നു` | Verified **`കോരേഷ്`** (retroflex `ഷ`) on `jw.org/ml` |
| 497 | `Julius` | `Julius` | `ജൂലിയസ്` | `ജൂലിയസ്` | Clean |
| 504 | `oxyrhynchus` | `Oxyrhynchus Papyri` | `ഓക്സൈറിഞ്ചസ് പാപ്പൈറൈ` | `ഓക്സിറിഞ്ചസ് പാപ്പിറസ്` | Standard Malayalam spelling (`ഓക്സിറിഞ്ചസ്`, matching `L505` `പാപ്പിറസ്`) |
| 505 | `p52` | `Papyrus P52` | `പാപ്പൈറസ് P52` | `പാപ്പിറസ് P52` | Standardize `പാപ്പൈറസ്` → `പാപ്പിറസ്` (keep ASCII `P52`) |

### B. Footnotes Cluster (`L349–L369`) in `claude` Base
`claude` translates all 20 footnote demonyms and book names cleanly (zero English words left, zero stray colons/spaces), needing only JW Malayalam NWT book-name alignment on 6 rows:
- **`L351 Aram_fn`**: `3) അരാമ്യർ: ഹോശേ 12:12` → **`3) അരാമ്യർ: ഹോശേയ 12:12`** (Prophet/Book is `ഹോശേയ`, distinct from King `ഹോശേ`).
- **`L353 Asshur_fn`**: `5) അസ്സൂര്യർ: യഹസ്കേൽ 27:23` → **`5) അസ്സൂര്യർ: യഹെസ്കേൽ 27:23`** (or **`യെഹെസ്കേൽ`**; also `L45`, `L136`, `L433`).
- **`L362 Sidon_fn`**: `14) സീദോന്യർ: സെഖർയ്യ 9:2` → **`14) സീദോന്യർ: സെഖര്യാവു 9:2`** (`jw.org/ml` book name).
- **`L363 Heth_fn`**: `15) ഹിത്ത്യർ: ഉൽപ്പത്തി 15:20` → **`15) ഹിത്യർ: ഉൽപത്തി 15:20`** (`jw.org/ml` uses `ഉൽപത്തി`).
- **`L367 Ishmael_fn`**: `18) ഇശ്മായേല്യർ: ഉൽപ്പത്തി 37:27` → **`18) ഇശ്മായേല്യർ: ഉൽപത്തി 37:27`**.
- *(Note: `L355 Cush_fn` `7) എഥ്യോപ്യക്കാർ [കൂശ്യർ]: 2 രാജാക്കന്മാർ 19:9` has `എഥ്യോപ്യക്കാർ` → `എത്യോപ്യക്കാർ` is more standard Malayalam orthography.)*

---

## 4. Era Markers, Circa (`ഏകദേശം`), Verse Markers & JW Malayalam NWT Consistency

### A. Era Markers (`പൊ.യു.മു.` / `പൊ.യു.` vs. `ബി.സി.ഇ.` / `സി.ഇ.`)
- Verified on **`jw.org/ml`** (NWT Study Bible & historical articles): the official JW Malayalam era abbreviations are **`പൊ.യു.മു.`** (*പൊതുയുഗത്തിന് മുമ്പ്* = B.C.E.) and **`പൊ.യു.`** (*പൊതുയുഗം* = C.E.), typically placed before the year (e.g., `പൊ.യു.മു. 607`, `പൊ.യു. 70`) or in `L5`/`L6` standalone markers.
- In **`claude`** (`77` dated rows total):
  - **35 rows** use **`ബി.സി.ഇ.`** (`L5` + 34 rows)
  - **28 rows** use **`സി.ഇ.`** (`L6` + 27 rows, including `L123` which mixes `ബി.സി.` and `സി.ഇ.`)
  - **14 rows** use secular **`ബി.സി.`** (`L106`, `L107`, `L109`, `L110`, `L111`, `L113`, `L120`, `L121`, `L122`, `L123`, `L129`, `L130`, `L159`, `L466` — inherited from pre-sync `BC` in English)
  - **1 row** (`L73 leningrad_codex`) uses **`ക്രി.വ.`** (inherited from pre-sync `AD 1008`)
- **Recommendation (see ML-2):** Standardize all 77 era rows (including `L5 BCE` and `L6 CE`, and replacing all 14 `ബി.സി.` + 1 `ക്രി.വ.`) either to official `jw.org/ml` **`പൊ.യു.മു.`** / **`പൊ.യു.`** or uniformly to **`ബി.സി.ഇ.`** / **`സി.ഇ.`**.

### B. Circa (`ഏകദേശം`) & Verse Markers (`(5-ാം വചനം)`)
- **Circa (29 rows: `L35–41`, `L51`, `L75–78`, `L106`, `L108–112`, `L114–116`, `L120–121`, `L130`, `L148`, `L159`, `L166`, `L171`, `L173`):** `claude` uses **`ഏകദേശം`** consistently on all 29 rows, matching `jw.org/ml` (e.g., `പൊ.യു.മു. ഏകദേശം 1450`). In tight timeline boxes, compact **`ഏക.`** or **`സു.`** (*സുമാർ*, seen in `gemini` `L35–41`) is a shorter option (see ML-3). Note also `L106` (`Herodotus`) in `english` was simplified to `c. 484–425 B.C.E.` (one `c.`), whereas `claude` keeps two `ഏകദേശം`.
- **Verse markers (`L86`, `L88`, `L92`):** `claude` localizes all `(v5)` / `(v11, 12)` / `(v28)` / `(v30b)` markers cleanly as **`(5-ാം വചനം)`**, **`(18, 19 വചനങ്ങൾ)`**, **`(30b വചനം)`**. A more compact box option is **`(വാ. 5)`** / **`(വ. 5)`** (see ML-3).
- **Watchtower ref (`L95 king_north5`):** `claude` renders `2017 മുതൽ റഷ്യ (w20 മേയ്)` cleanly (did **not** misread `(w20 May)` as May 20th).

### C. JW Malayalam NWT Book Names & Key Terms
Verified on `jw.org/ml` (*വിശുദ്ധ തിരുവെഴുത്തുകൾ—പുതിയ ലോക ഭാഷാന്തരം*):
- **Book titles:**
  - `വെളിപ്പാട്` (`L74`, `L134`, `L139–141`, `L464`) → official NWT title **`വെളിപാട്`**
  - `ഉൽപ്പത്തി` (`L82`, `L162`, `L363`, `L367`) → modern NWT **`ഉൽപത്തി`**
  - `യഹസ്കേൽ` (`L45`, `L136`, `L353`, `L433`) → NWT **`യെഹെസ്കേൽ`** (or `യഹെസ്കേൽ`)
  - `ഹോശേ` (`L351`, `L425`) → NWT **`ഹോശേയ`** (keeping `L424` King Hoshea = **`ഹോശേ`**)
  - `സെഖർയ്യ` (`L362`, `L419`) → NWT **`സെഖര്യാവു`**
  - `2 തിമൊഥെയോസ്` (`L41`, `L96`) → NWT **`2 തിമൊഥെയൊസ്`** (or keep `തിമൊഥെയോസ്`)
- **Daniel 11 / Daniel 2 titles (`L87`, `L89`, `L91`, `L163`, `L164`):** `claude` uses generic `വടക്കൻ രാജാവ്` / `തെക്കൻ രാജാവ്`; `jw.org/ml` NWT & May 2020 Watchtower use **`വടക്കേ രാജാവ്`** / **`തെക്കേ രാജാവ്`** (or `വടക്കുദിക്കിലെ രാജാവ്` / `തെക്കുദിക്കിലെ രാജാവ്`, as in `gemini`).
- **Digital vs. older NWT orthography (`യി-` vs `ഇ-`):** `jw.org/ml` notes that older print NWT editions used **`യിസ്രായേൽ`** / **`യിസ്ഹാക്ക്`**, while newer digital `jw.org/ml` publications predominantly use **`ഇസ്രായേൽ`** / **`ഇസ്ഹാക്ക്`** (see ML-4; `claude` uses `ഇസ്രായേൽ` on `L20`, `L43`, `L238` and `യിസ്ഹാക്ക്` on `L201`).

---

## 5. Grammar, Orthography, Numerals & Typography

| Line | Key | `claude` Base | Proposed Fix | Issue |
|---:|---|---|---|---|
| 24 | `69weeks2` | `മശിഹയ്ക്കായി 69 ആഴ്ചകൾ – ദാനിയേൽ 9:25` | `മിശിഹായ്ക്കായി 69 ആഴ്ചകൾ – ദാനിയേൽ 9:25` | NWT spelling is **`മിശിഹാ`** (not `മശിഹ`) |
| 29 | `7times2` | `7 കാലങ്ങൾ – 1914 സി.ഇ.-ൽ മശിഹായിക രാജ്യത്തിലേക്ക് 2520 വർഷങ്ങൾ (ദാനിയേൽ 4:23)` | `7 കാലങ്ങൾ – പൊ.യു. 1914-ൽ മിശിഹൈക രാജ്യത്തിലേക്ക് 2520 വർഷങ്ങൾ (ദാനിയേൽ 4:23)` | Spelling **`മിശിഹൈക`** (`മശിഹായിക` lacks initial `ി`) |
| 36 | `circumcision` | `അന്ത്യോക്യയിലെ പരിഛേദന പ്രശ്നം, ...` | `അന്ത്യോക്യയിലെ പരിച്ഛേദന പ്രശ്നം, ...` | Missing conjunct `ച്ഛ` (`പരിഛേദന` → **`പരിച്ഛേദന`**) |
| 54, 161 | `luther`, `tres_zapotes` | `സെപ്തംബർ` | `സെപ്റ്റംബർ` | Standard Malayalam spelling (`സെപ്റ്റംബർ`, matching `gemini` `L161`) |
| 58, 65, 68, 69, 74, 135 | *quoted strings* | Straight `"..."` | Typographic `“...”` | Match `english` and `gemini` typographic quotation marks |
| 62 | `tischendorf` | `1844-ൽ ടിഷൻഡോർഫ് നാലാം നൂറ്റാണ്ടിലെ കോഡക്സ് സൈനൈറ്റിക്കസ് കണ്ടെത്തി` | `1844-ൽ ടിഷൻഡോർഫ് 4-ാം നൂറ്റാണ്ടിലെ കോഡക്സ് സൈനൈറ്റിക്കസ് കണ്ടെത്തി` *(optional)* | Numeric parity (`നാലാം` = 4th in words vs. `4-ാം`) |
| 98 | `suryavarman2` | `രാജാവ് സൂര്യവർമ്മൻ II 1113-1150 ൽ ആംഗ്കോർ വാട്ട് നിർമ്മിക്കുന്നു` | `സൂര്യവർമ്മൻ II രാജാവ് 1113-1150-ൽ ആംഗ്കോർ വാട്ട് നിർമ്മിക്കുന്നു` | SOV title order (`രാജാവ്` follows name) + hyphenated locative `-ൽ` |
| 135 | `peace_security` | `"സമാധാനവും സുരക്ഷിതത്വവും!" (1 തെസ്സലൊനീക്യർ 5:3, ഇത് ഒരു സാദ്ധ്യതയാണ്, QfR 26/2, 25/11)` | `“സമാധാനവും സുരക്ഷിതത്വവും!” (1 തെസ്സലൊനീക്യർ 5:3, ഇത് ഒരു സാധ്യതയാണ്, QfR 26/2, 25/11)` | Modern Malayalam orthography `സാധ്യതയാണ്` (instead of `സാദ്ധ്യതയാണ്`) |
| 355 | `Cush_fn` | `7) എഥ്യോപ്യക്കാർ [കൂശ്യർ]: 2 രാജാക്കന്മാർ 19:9` | `7) എത്യോപ്യക്കാർ [കൂശ്യർ]: 2 രാജാക്കന്മാർ 19:9` | Standard Malayalam **`എത്യോപ്യക്കാർ`** |
| 386 | `Athaliah` | `രാജ്ഞി അഥല്യ` | `അഥല്യാ രാജ്ഞി` | SOV title order (`അഥല്യാ രാജ്ഞി`) |
| 396, 402 | `Omri`, `Jehoash2` | `ഒമ്രി (ഒറ്റക്ക്)` / `യഹോആശ് (ഒറ്റക്ക്)` | `ഒമ്രി (ഒറ്റയ്ക്ക്)` / `യഹോവാശ് (മാത്രം)` | Spelling `ഒറ്റക്ക്` → **`ഒറ്റയ്ക്ക്`** (or `(മാത്രം)` for box brevity) |
| 445 | `daniel2_1` | `രാജാവ് നെബൂഖദ്നേസർ` | `നെബൂഖദ്‌നേസർ രാജാവ്` | SOV title order (`നെബൂഖദ്‌നേസർ രാജാവ്`, verified on `jw.org/ml`) |
| 512 | `Copernicus` | `നിക്കോളാസ് കോപ്പർനിക്കസ്` | `നിക്കോളസ് കോപ്പർനിക്കസ്` | Standard Malayalam transliteration `നിക്കോളസ്` |
| *Numerals* | *all rows* | ASCII `0–9` | Keep ASCII `0–9` | Malayalam native digits (`൦–൯`, `U+0D66–U+0D6F`) do not appear anywhere in `db/dictionary_ml.csv`; ASCII `0–9` is standard in modern Malayalam & `jw.org/ml` |

---

## Questions Before Applying Changes

1. **ML-1 (Base Population & Critical Overrides):** Populate all **509** untranslated/stale English active rows in `text` from **`claude` (`col 12`)**—while preserving existing `text` on `L19` (`വയസ്സിൽ രാജാവായി`), `L50` (`' '`), `L2` (`6.12`), `L126`, and `L471–L496`—and apply all unambiguous fixes (the 3 Kannada character fixes on `L73`/`L86`/`L450`, `L85` `സ്ഥഹ I` → `സെർക്സസ് I`, `L424` `ഹോശേ` vs. `L425` `ഹോശേയ`, `L11` `to` → `–`, removing English calques `ദി ഗ്രേറ്റ്`/`ദ`/`ആൻഡ്`/`ഓഫ്`, `L132` `ലോകശക്തി`, `L138`, `L256` `യഹൂദാ`, typography/orthography fixes, ASCII `0–9`, and 3/3 Sumerian cuneiform)?
2. **ML-2 (Era Markers — `പൊ.യു.മു.` / `പൊ.യു.` vs. `ബി.സി.ഇ.` / `സി.ഇ.`):** Standardize all **77** era rows (including `L5 BCE` and `L6 CE`, and replacing `claude`'s 14 `ബി.സി.` and 1 `ക്രി.വ.`) to official `jw.org/ml` NWT abbreviations **`പൊ.യു.മു.`** / **`പൊ.യു.`**, or standardize to **`ബി.സി.ഇ.`** / **`സി.ഇ.`**?
3. **ML-3 (Circa & Verse Markers):** Keep `claude`'s full **`ഏകദേശം`** on the 29 circa rows (matching `jw.org/ml`), or compact to **`ഏക.`** / **`സു.`**; and keep **`(5-ാം വചനം)`** / **`(18, 19 വചനങ്ങൾ)`** on `L86`, `L88`, `L92` or compact to **`(വാ. 5)`**?
4. **ML-4 (JW Malayalam NWT Terminology & Orthography):** Apply all verified `jw.org/ml` NWT book/term overrides (`പുതിയ ലോക ഭാഷാന്തരം`, `വെളിപാട്`, `ഉൽപത്തി`, `യെഹെസ്കേൽ`, `സെഖര്യാവു`, `യോസേഫ്`, `കോരേഷ്`, `മാഗോഗിലെ ഗോഗ്`, `ചെമ്മരിയാടുകളും കോലാടുകളും`, `ഒരു മഹാപുരുഷാരം`, `വ്യവസ്ഥിതിയുടെ അവസാനം`, `വടക്കേ രാജാവ്`/`തെക്കേ രാജാവ്`), and for `Israel`/`Isaac` (`L20`, `L43`, `L201`, `L238`) prefer modern digital `jw.org/ml` **`ഇസ്രായേൽ` / `ഇസ്ഹാക്ക്`** or older print NWT **`യിസ്രായേൽ` / `യിസ്ഹാക്ക്`**?
