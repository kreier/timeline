# Audit & Proposed Fixes for `db/dictionary_ta.csv` (Branch `6.12`)

## Applied Status (2026-12-08, branch `6.12`)

- **Updated rows:** **509** active unchecked rows in column 1 (`text`) of [dictionary_ta.csv](../dictionary_ta.csv) populated from audited `gemini` (`col 11`) plus all verified overrides from Sections 1–5 (**146** rows adjusted relative to raw `gemini`, **363** used verbatim).
- **Preserved unchanged:** Header row, all **33** `deprecated` rows, all columns `c != 1`, all **26** `checked=True` numeric rows (`L471–L496`), and the **4** already-clean active rows (`L2` `'6.12'`, `L19` `'வயதில் அரசனானார்'`, `L50` `' '` SOV split, `L126` `'618-690, 705-907'`).
- **Confirmed conventions applied:**
  - **TA-1:** Composite anchored on `gemini` (`col 11`) with all Section 1–5 overrides applied (`L208 Barak` includes `பாராக், தெபொராள், யாகேல்`, `3/3` cuneiform parity on `L117`/`L151`/`L152`, `L424`/`L425` `Hoshea`/`Hosea` unswapped, `L323 Arkite` fixed, `L53` `வேதாகமம்`, `L101` `துன்பம்`, `L132` `உலக வல்லரசை`, `L448` `கோரேஸ்`, footnotes `L349–L369` verified, Catholic `விவிலியம்` → `பைபிள்`, `39` trailing periods stripped, typographic quotes `“...”` applied on `L68–70`, `L74`, `L135`, redundant `வம்சம்` removed on `L510–511`, `L516–519`).
  - **TA-2:** Era markers standardized to JW Tamil NWT **`பொ.ச.மு.` / `பொ.ச.`** across all dated rows (including `L5`/`L6` and Daniel 2 `L457–463`), with spurious era markers not in English stripped (`L77`, `L166`, `L171`); international grouping `125,000` kept on `L180`.
  - **TA-3:** ASCII digits **`0–9`** retained across all active Tamil rows (keeping `L2='6.12'` and `L505='P52'` ASCII).
  - **TA-4:** Circa (`சுமார்`, restored on `L148`), compact Daniel 11 verse markers (`(வ. 5)` etc., `30ஆ`/`31அ`/`40ஆ`), `(w20 மே)` (`L95`), `வாசகர் கேள்விகள்` (`L135`), and revised Tamil NWT `இந்தச் சகாப்தத்தின் கடைசிக் கட்டம்` (`L96`) normalized, with redundant parenthetical English/Latin tags stripped on `L127–129`, `L133`, `L149–150`.
- **Verification:** Passed post-write checks (`573` lines, `15` columns/row, LF line endings, byte-identical header/deprecated/non-text columns, `3/3` cuneiform parity, `L208 Barak` verified, zero unintended blanks, zero ZWSP/ZWNJ/ZWJ, NFC normalized, ASCII numerals only).

## Summary of Findings

Out of **539 active translatable rows** (572 data rows total, 33 `deprecated`, LF line endings, 15 columns) in [dictionary_ta.csv](../dictionary_ta.csv), **26** are marked `checked=True` (`L471–L496`, pure numeric date ranges). Across the remaining **513 unchecked active rows** in column 1 (`text`):
- **4 rows are already clean and should be preserved as-is:**
  - `L2` (`version`): `'6.12'` (non-translatable version identifier)
  - `L19` (`age_kings`): `'வயதில் அரசனானார்'` (the **only** Tamil string currently in `text`; intentional SOV suffix)
  - `L50` (`became_king`): `' '` (intentionally blank SOV layout split paired with `L19` — `python/6000.py:516` builds `", " + became_king + f" {age} " + age_kings`, yielding `, 35 வயதில் அரசனானார்`)
  - `L126` (`tang-dynasty2`): `'618-690, 705-907'` (pure numeric date range)
- **509 active rows in `text` are still raw English** (`455` matching current `english` + `54` stale pre-sync English strings such as `Schammah` `L282`, `Schallum` `L420`, `Jeoahaz` `L400`, `Habakuk` `L431`, `infliction` `L83`/`L101`, and `BC`/`CE`/`AD` eras).

### Base-Column Recommendation (`gemini` `col 11` vs. `claude` `col 12` vs. `google` `col 9`)

| Column | Populated (of 539) | Strengths | Defects Requiring Override |
|---|---:|---|---|
| **`google` (`col 9`)** | 172 | Has NWT `சவக்கடல் சுருள்கள்` (`L63`), `பனிப்போர்` (`L70`), `பெரும் உபத்திரவம்` (`L179`) | Missing 367 rows; literal MT traps (`L11 to` → `செய்ய` "to do"; `L22` → `நீதிபதிகளின் நேரம்`; `L115 lachish_reliefs` → `நிவாரணங்கள்` "disaster relief"; `L172 vandals` → `வண்டல்கள்` "sediment"; `L83/101` → `அவமானம்` "insult"; `L152` corrupted cuneiform `💈`); mixes `B.C.E.`/`C.E.`/`கி.மு.` |
| **`claude` (`col 12`)** | 511 | Preserves all 3 cuneiform signs (`L117`, `L151`, `L152`), `(w20 May)` (`L95`), `c.` (`L148`), slashes/parens (`L237`, `L260`, `L263–264`, `L277`), NWT verse subdivisions (`30ஆ`/`31அ`/`40ஆ`), `வாசகர் கேள்விகள்` (`L135`), `பனிப்போர்` (`L70`), `பைபிள்` (7 rows), no stray trailing `.` | **Breaks SOV layout** (`L50 became_king` = `வயதில் ராஜாவாகிறார்`); **100% non-JW era markers** (`பொ.யு.மு.`/`பொ.யு.` on 76 rows + `கி.பி.` on `L73`); severe MT blunders (`L115 லாகீஷ் நிவாரணங்கள்` = disaster relief; `L172/539 வண்டல்கள்` = silt/sediment; `L53` duplicated `கிரேக்க`; `L134 பாபிலோன் மகாவேசி`; `L179 மகாவிபத்து`; `L63 இறந்த கடல்`; `L424/425` collapsed `Hoshea`/`Hosea` to `ஓசேயா`); Protestant/English names (`தேவனுடைய இராஜ்யம்`, `வேதாகமம்`, `வெளிப்படுத்தல்`, `இஸ்ரேல்`, `இஷ்மவேல்`, `சாம்சன்`, `தெபோரா`, `யாயேல்`, `சைரஸ்`, `தாரியஸ்`, `செர்ஷேஸ்`, `வடக்கின்/தெற்கின் ராஜா`, `ஒரு பெரிய கூட்டம்`, `சாரா`/`ரெபேக்கா`/`லேயா`/`ரெகொபோவாம்`/`யெரொபோவாம்`/`ஒம்ரி`); omits Tamil *sandhi* (*otru*) |
| **`gemini` (`col 11`) — RECOMMENDED BASE** | **511** | **Authentic JW Tamil NWT names & phrases** (`இஸ்ரவேல்`, `இஸ்மவேல்`, `மகா பாபிலோன்`, `திரள் கூட்டத்தினர்`, `வடதிசை/தென்திசை ராஜா`, `கடவுளுடைய ராஜ்யம்`, `வெளிப்படுத்துதல்`, `பாராக், தெபொராள், யாகேல்`, `சிம்சோன்`, `கோரேஸ்`, `தரியு`, `அகாஸ்வேரு`, `ரெகொபெயாம்`, `யெரொபெயாம்`, `உம்ரி`, `எபூசியர்`, `சாராள்`, `ரெபெக்காள்`, `லேயாள்`, `ஆதாள்`, `சில்லாள்`, `நாமாள்`, `பேலேகு`, `தேராகு`, `1 ராஜாக்கள்`); **preserves SOV `L19`/`L50` split** (`L50` blank); natural Tamil *sandhi*; avoids `நிவாரணங்கள்` & `வண்டல்கள்` | **143 unique rows need overrides** (366 `gemini` rows usable verbatim): 2 cuneiform drops/corruptions (`L117`, `L152`), 1 dropped `(w20 May)` (`L95`), 1 dropped `c.` (`L148`), 5 dropped slashes/parens (`L237`, `L260`, `L263–264`, `L277`), swapped `Hoshea`/`Hosea` (`L424–425`), copy-paste `L323 Arkite`, 62 secular `கி.மு.`/`கி.பி.` era rows (`→ பொ.ச.மு.`/`பொ.ச.`), Catholic `விவிலியம்` (`→ பைபிள்`), non-NWT terms on `L49`/`L63`/`L68–69`/`L96`/`L137`/`L179`, `30பி`/`31ஏ`/`40பி` (`→ 30ஆ`/`31அ`/`40ஆ`), 7 parenthetical English tags (`L127–129`, `L133`, `L135`, `L149–150`), redundant `வம்சம்` on 6 dynasty labels, and 39 trailing periods |

**Recommendation:** Populate the **509 raw English active rows** of `text` from a **composite anchored on `gemini` (`col 11`)** with the **143 verified overrides** listed below (drawing structural preservations like cuneiform, `(w20 May)`, `வாசகர் கேள்விகள்`, `பனிப்போர்`, `பைபிள்`, and `30ஆ`/`31அ`/`40ஆ` from `claude`/`google` and `jw.org/ta`).

### Override Breakdown on Top of `gemini` (`col 11`)

| Issue Category | Affected Rows (on `gemini` base) | Summary & Examples |
|---|---:|---|
| **1. Critical factual, copy-paste, dropped-content & cuneiform bugs** | 12 | `L117 gilgamesh` (dropped Sumerian cuneiform); `L152 hammurabi` (corrupted `𒁉` → Tamil `பீ`); `L95 king_north5` (dropped `(w20 May)`); `L148 Teotihuacan` (dropped `c.`); `L424–425 Hoshea/Hosea` (swapped `ஓசியா` ↔ `ஓசேயா`); `L323 Arkite` (copied `அருவாசியன்` instead of `அர்கீயர்`); `L237`, `L260`, `L263–264`, `L277` (dropped `/` and `(` `)`). Plus avoid `claude` traps on `L50`, `L115`, `L172`, `L539`, `L53`. |
| **2. Non-JW / Catholic / literal wording in `gemini`** | 15 | Catholic `விவிலியம்` → `பைபிள்` (`L51–52`, `L54–56`, `L68–69`, `L534`) and `பரிசுத்த பைபிள்` (`L68–69`); `L96 time_of_end` (`வருகை, உலக முடிவு` → NWT `பிரசன்னம், இந்தச் சகாப்தத்தின் கடைசிக் கட்டம்` / `காரிய ஒழுங்குமுறையின் முடிவு`); `L179 tribulation` (`உபத்திரவகாலம்` → NWT `மிகுந்த உபத்திரவம்`); `L137 sheep_goat` (`ஆடுகளையும்` → NWT `செம்மறியாடுகளையும்`); `L49 event_1914` (`புறஜாதிகளின்` / `அரசாங்கம்` → NWT `தேசங்களின்` / `கடவுளுடைய ராஜ்யம்`); `L63` (`சாக்கடல்` → `சவக்கடல்`); `L70` (`குளிர் போர்` → `பனிப்போர்`); `L135` (`QfR` → `வாசகர் கேள்விகள்`). |
| **3. Untranslated English/Latin, verse subdivisions & NWT proper names** | 39 | Parenthetical English on `L127–129`, `L133`, `L149–150` and `L505` (`பி52` → `P52`); transliterated `30பி`/`31ஏ`/`40பி` → NWT `30ஆ`/`31அ`/`40ஆ` (`L92`, `L94`); compact `வசனம்` vs `வ.` (`L86`, `L88`, `L92`); NWT Genesis/Judges/Kings spellings (`L196 ரெகூ`, `L207 சம்கார்`, `L212 யெப்தா`, `L234 யோயதா/யோய்தா`, `L282 சமா`, `L313 திம்ணா`, `L322 ஏவியர்`, `L324–327`, `L333 அஷூர்`, `L335 அராம்`, `L340 ஹசர்மாவெத்`, `L345 அபிமாவேல்`, `L355 2 ராஜாக்கள்`, `L369 ஏவியர்`, `L372–374`, `L378 தூபால்-காயீன்`, `L421 மெனாகேம்`, `L423 பெக்கா`, etc.). |
| **4. Era markers (`கி.மு.`/`கி.பி.`/`பொ.யு.` → `பொ.ச.மு.`/`பொ.ச.`)** | 62 | `gemini` mixes 62 secular `கி.மு.`/`கிமு`/`கி.பி.`/`கிபி` rows with 18 `பொ.ச.மு.`/`பொ.ச.` rows (and `L5`/`L6` list secular parentheticals `(கிமு)`/`(கிபி)`); `claude` uses non-JW `பொ.யு.மு.`/`பொ.யு.` on 76 rows. Official `jw.org/ta` uses **`பொ.ச.மு.`** / **`பொ.ச.`**. |
| **5. Grammar, typography & Unicode/script checks** | 46 | **0** ZWSP/ZWJ/ZWNJ, **0** NFD decomposed strings, **0** cross-script homoglyphs, **0** consecutive duplicate tokens, and ASCII `0–9` numerals throughout. Clean up **39** extra trailing periods (`L44–L49`, `L51–L83`), ASCII quotes on `L135` (`"..."` → `“...”`), and redundant `வம்சம்` on 6 Chinese dynasty box labels (`L510–511`, `L516–519`). |

*(Total unique override rows on top of `gemini` = **143**; total raw English rows to populate in `text` = **509**.)*

---

## 1. Critical Factual, Copy-Paste, Dropped-Content & Cuneiform Bugs

### A. Defects in `gemini` (`col 11`) to Override

| Line | Key | English | Current `gemini` (`col 11`) | Proposed Fix for `text` | Issue |
|---:|---|---|---|---|---|
| 95 | `king_north5` | Russia since 2017 (w20 May) | `ரஷ்யா (2017 முதல்)` | `2017 முதல் ரஷ்யா (w20 மே)` | **Dropped Watchtower citation `(w20 May)`** (`claude` preserved `(w20 மே)`) |
| 117 | `gilgamesh` | Gilgamesh and Aga 𒇽𒆥𒄄𒀀𒀝𒂵 | `கில்காமேஷ் மற்றும் ஆகா` | `கில்காமேஷ் மற்றும் ஆகா 𒇽𒆥𒄄𒀀𒀝𒂵` | **Dropped Sumerian cuneiform signs** (`claude` preserved `𒇽𒆥𒄄𒀀𒀝𒂵` byte-for-byte) |
| 148 | `Teotihuacan` | Largest city in the Americas, pyramids built c. 200 C.E. | `அமெரிக்காவின் மிகப்பெரிய நகரம், பிரமிடுகள் கி.பி. 200-ல் கட்டப்பட்டன` | `அமெரிக்காவின் மிகப்பெரிய நகரம், பிரமிடுகள் சுமார் பொ.ச. 200-ல் கட்டப்பட்டன` | **Dropped `c.` (`சுமார்`)** + secular `கி.பி.` |
| 152 | `hammurabi` | Hammurabi 𒄩𒄠𒈬𒊏𒁉 | `ஹமுராபி 𒄩𒄠𒈬𒊏பீ` | `ஹம்முராபி 𒄩𒄠𒈬𒊏𒁉` | **Corrupted last cuneiform sign `𒁉` into Tamil `பீ`** (`claude` preserved `𒄩𒄠𒈬𒊏𒁉`) |
| 237 | `Jacob2` | Jacob/ | `யாக்கோபு` | `யாக்கோபு/` | Dropped trailing `/` distinguishing parallel branch label from `L202` |
| 260 | `Esau` | Esau/ | `ஏசாவ்` | `ஏசா/` | Dropped trailing `/` + `ஏசா` is standard Tamil NWT (`ஏசாவ்` is archaic) |
| 263 | `Manasseh2` | (Manasseh | `மனாசே` | `(மனாசே` | Dropped opening `(` pairing with `L264` (duplicate of `L412`) |
| 264 | `Ephraim` | and Ephraim) | `மற்றும் எப்ராயீம்` | `மற்றும் எப்பிராயீம்)` | Dropped closing `)` + NWT spelling `எப்பிராயீம்` |
| 277 | `Mahalath` | Mahalath/ | `மகாலாத்` | `மகலாத்/` | Dropped trailing `/` + NWT Gen 28:9 spelling **`மகலாத்`** |
| 323 | `Arkite` | Arkite | `அருவாசியன்` | `அர்கீயர்` *(or `அர்கீயன்`)* | **Copy-paste / hallucination from `Arvadite` (`L325`)**; `jw.org/ta` Gen 10:17 uses **`அர்கீயர்கள்`** (`claude`: `அர்கி`) |
| 424 | `Hoshea` | Hoshea | `ஓசியா` | `ஓசேயா` | **Swapped with `L425 Hosea`!** Verified on `jw.org/ta`: Israel's last king *Hoshea* = **`ஓசேயா`** |
| 425 | `Hosea` | Hosea | `ஓசேயா` | `ஓசியா` | **Swapped with `L424 Hoshea`!** Verified on `jw.org/ta`: prophet/book *Hosea* = **`ஓசியா`** |

### B. Severe Traps in Other Columns (`claude` / `google` / `deepl`) to Avoid
- **`L19` / `L50` SOV split (`age_kings` / `became_king`)**: Keep `L19` = `'வயதில் அரசனானார்'` and `L50` = `' '`. Using `claude` (`வயதில் ராஜாவாகிறார்`), `google` (`வயதில் அரசனாகிறான்`), or `deepl` (`வயதில் மன்னராகிறார்`) on `L50` would break `python/6000.py:516` and duplicate `வயதில்`.
- **`L115 lachish_reliefs`**: `google` (`லாச்சிஷ் நிவாரணங்கள்`) and `claude` (`லாகீஷ் நிவாரணங்கள்`) both mistranslated archaeological *reliefs* as **`நிவாரணங்கள்`** ("disaster relief / financial aid")! Keep `gemini`'s **`லாகீஸ் புடைப்புச் சிற்பங்கள்`**.
- **`L172 vandals` / `L539 vandals_c`**: `google` and `claude` both translated the Germanic *Vandals* as **`வண்டல்கள்`** — which means **"sediment / silt / dregs"** in Tamil! Keep `gemini`'s **`வாண்டல்ஸ்`** (`L172`) / **`வாண்டல்கள்`** (`L539`).
- **`L11 to`**: `google` translated `to` as **`செய்ய`** ("to do") and `deepl` as **`என்று`** ("that"). Keep `gemini`'s **`வரை`**.
- **`L15 69weeks`**: `deepl` inverted passive `Jesus baptized` into active **`ஞானஸ்நானம் கொடுத்தார்`** ("Christ baptized [others]"). Keep `gemini`'s passive **`ஞானஸ்நானம் பெற்றார்`**.
- **`L22 timespan_judges2`**: `google` translated `Time of the judges` as **`நீதிபதிகளின் நேரம்`** ("courtroom judges' time") and `deepl` as `நடுவர்களின் காலம்` ("referees"). Keep `gemini`'s **`நியாயாதிபதிகளின் காலம்`**.
- **`L53 erasmus`**: `claude` duplicated `கிரேக்க` (`கிரேக்க கிறிஸ்தவ கிரேக்க வேதாகமம்`). Keep `gemini` (with `வேத ஆகமங்கள்` → `வேதாகமம்` or `பைபிள்`).
- **`L83 affliction` / `L101 affliction1`**: `google` mistranslated `affliction` as **`அவமானம்`** ("disgrace/insult"). Use **`துன்பம்`** (or `உபத்திரவம்`).

---

## 2. Severe Translation Blunders & Non-NWT Terminology in `gemini`

Verified directly against `jw.org/ta` (*பரிசுத்த பைபிள் — புதிய உலக மொழிபெயர்ப்பு*):

| Line | Key | English | Current `gemini` (`col 11`) | Proposed Fix for `text` | Issue |
|---:|---|---|---|---|---|
| 49 | `event_1914` | End of the time of the nations (Luke 21:24), God’s Kingdom starts to rule in heaven 1914 C.E. | `புறஜாதிகளின் காலம் முடிந்தது (லூக்கா 21:24), கடவுளின் அரசாங்கம் பரலோகத்தில் ஆட்சி செய்யத் தொடங்கியது கி.பி. 1914.` | `தேசங்களின் காலம் முடிந்தது (லூக்கா 21:24), கடவுளுடைய ராஜ்யம் பரலோகத்தில் ஆட்சி செய்யத் தொடங்கியது பொ.ச. 1914` | NWT uses **`தேசங்களின்`** (not `புறஜாதிகளின்`) and **`கடவுளுடைய ராஜ்யம்`** (not `கடவுளின் அரசாங்கம்`) |
| 51 | `vulgate` | Vulgate completed by Jerome (Latin translation of the Bible) c. 405 C.E. | `ஜெரோம் எழுதிய வல்கேட் (விவிலியத்தின் லத்தீன் மொழிபெயர்ப்பு) சுமார் கி.பி. 405.` | `ஜெரோம் முடித்த வல்கேட் (பைபிளின் லத்தீன் மொழிபெயர்ப்பு) சுமார் பொ.ச. 405` | Catholic `விவிலியம்` → JW **`பைபிள்`**; `எழுதிய` ("written by") → `முடித்த` ("completed by") |
| 52 | `gutenberg` | Gutenberg Bible printed 1455 | `கூட்டன்பெர்க் விவிலியம் அச்சிடப்பட்டது 1455.` | `குட்டன்பெர்க் பைபிள் அச்சிடப்பட்டது 1455` | Catholic `விவிலியம்` → **`பைபிள்`** |
| 54 | `luther` | Luther Bible translation in September 1522 | `லூதரின் விவிலிய மொழிபெயர்ப்பு செப்டம்பர் 1522.` | `லூதரின் பைபிள் மொழிபெயர்ப்பு செப்டம்பர் 1522` | Catholic `விவிலிய` → **`பைபிள்`** |
| 55 | `tyndale` | English Bible translation by Tyndale 1536 | `டின்டேல் செய்த ஆங்கில விவிலிய மொழிபெயர்ப்பு 1536.` | `டின்டேல் செய்த ஆங்கில பைபிள் மொழிபெயர்ப்பு 1536` | Catholic `விவிலிய` → **`பைபிள்`** |
| 56 | `king_james` | King James Bible 1611 | `கிங் ஜேம்ஸ் விவிலியம் 1611.` | `கிங் ஜேம்ஸ் பைபிள் 1611` | Catholic `விவிலியம்` → **`பைபிள்`** |
| 63 | `dead_sea_scrolls` | Dead Sea Scrolls written | `சாக்கடல் சுருள்கள் எழுதப்பட்டன.` | `சவக்கடல் சுருள்கள் எழுதப்பட்டன` | `jw.org/ta` consistently uses **`சவக்கடல் சுருள்கள்`** (not `சாக்கடல்`) |
| 68 | `new_world_translation1` | “New World Translation of the Holy Scriptures” released in Manchester, England on June 18, 1960, reintroduces the name Jehovah in many parts of the Bible | `புதிய உலக மொழிபெயர்ப்பு விவிலியம் மான்செஸ்டர், இங்கிலாந்தில் ஜூன் 18, 1960 அன்று வெளியிடப்பட்டது, இது யெகோவா என்ற பெயரை விவிலியத்தின் பல இடங்களில் மீண்டும் சேர்த்தது.` | `“புதிய உலக மொழிபெயர்ப்பு பரிசுத்த பைபிள்” ஜூன் 18, 1960 அன்று இங்கிலாந்தின் மான்செஸ்டரில் வெளியிடப்பட்டது, இது பைபிளின் பல பகுதிகளில் யெகோவா என்ற பெயரை மீண்டும் அறிமுகப்படுத்துகிறது` | Official Tamil NWT title on `jw.org/ta` is **`பரிசுத்த பைபிள்—புதிய உலக மொழிபெயர்ப்பு`** (not `விவிலியம்`) |
| 69 | `new_world_translation2` | Revised “New World Translation of the Holy Scriptures” released at annual meeting 2013, optimized to be used digitally and online | `திருத்தப்பட்ட புதிய உலக மொழிபெயர்ப்பு விவிலியம் 2013 வருடாந்திர கூட்டத்தில் வெளியிடப்பட்டது, இது டிஜிட்டல் மற்றும் ஆன்லைன் பயன்பாட்டிற்கு உகந்ததாக மாற்றப்பட்டது.` | `திருத்தப்பட்ட “புதிய உலக மொழிபெயர்ப்பு பரிசுத்த பைபிள்” 2013 வருடாந்திர கூட்டத்தில் வெளியிடப்பட்டது, டிஜிட்டல் மற்றும் ஆன்லைன் பயன்பாட்டிற்கு உகந்ததாக்கப்பட்டது` | Same as `L68` (`விவிலியம்` → `பரிசுத்த பைபிள்`) |
| 70 | `cold_war` | Geopolitical situation labeled “Cold War” 1945-1991 | `குளிர் போர் என்று அழைக்கப்பட்ட புவிசார் அரசியல் சூழல் 1945-1991.` | `“பனிப்போர்” என்று அழைக்கப்பட்ட புவிசார் அரசியல் சூழல் 1945-1991` | Literal `குளிர் போர்` ("chilly war") → standard Tamil **`பனிப்போர்`** (as in `google` & `claude`) |
| 96 | `time_of_end` | Presence of Christ, Conclusion of the system of things (Matthew 24:3), the last days (2 Timothy 3:1) | `கிறிஸ்துவின் வருகை, உலக முடிவு (மத்தேயு 24:3), கடைசி நாட்கள் (2 தீமோத்தேயு 3:1)` | `கிறிஸ்துவின் பிரசன்னம், இந்தச் சகாப்தத்தின் கடைசிக் கட்டம் (மத்தேயு 24:3), கடைசி நாட்கள் (2 தீமோத்தேயு 3:1)` *(or older NWT `காரிய ஒழுங்குமுறையின் முடிவு`)* | Non-NWT `வருகை, உலக முடிவு` ("coming, end of the world"); `jw.org/ta` Matt 24:3 uses **`பிரசன்னம்`** + **`இந்தச் சகாப்தத்தின் கடைசிக் கட்டம்`** (older NWT: `காரிய ஒழுங்குமுறையின் முடிவு`) |
| 135 | `peace_security` | “Peace and security!” (1 Thessalonians 5:3, this is one possibility, QfR 26/2, 25/11) | `"சமாதானமும் பாதுகாப்பும்!" (1 தெசலோனிக்கேயர் 5:3, இது ஒரு சாத்தியம், QfR 26/2, 25/11)` | `“சமாதானமும் பாதுகாப்பும்!” (1 தெசலோனிக்கேயர் 5:3, இது ஒரு சாத்தியம், வாசகர் கேள்விகள் 26/2, 25/11)` | Raw English `QfR` → JW Tamil **`வாசகர் கேள்விகள்`** (as in `claude`) + typographic quotes `“...”` |
| 137 | `sheep_goat` | Earth’s inhabitants are judged, separating sheep and goats (Matthew 25:31-33) | `பூமியில் வசிப்பவர்கள் நியாயந்தீர்க்கப்பட்டு, ஆடுகளும் வெள்ளாடுகளும் பிரிக்கப்படுதல் (மத்தேயு 25:31-33)` | `பூமியில் வசிப்பவர்கள் நியாயந்தீர்க்கப்பட்டு, செம்மறியாடுகளும் வெள்ளாடுகளும் பிரிக்கப்படுதல் (மத்தேயு 25:31-33)` | `jw.org/ta` Matt 25:32 uses **`செம்மறியாடுகள்`** (not generic `ஆடுகள்`) |
| 179 | `tribulation` | The Great Tribulation (Mark 13:19; Daniel 12:1; Matt 24:21, 22) | `உபத்திரவகாலம் (மாற்கு 13:19; தானியேல் 12:1; மத்தேயு 24:21, 22)` | `மிகுந்த உபத்திரவம் (மாற்கு 13:19; தானியேல் 12:1; மத்தேயு 24:21, 22)` | Dropped *Great*; `jw.org/ta` Matt 24:21 uses **`மிகுந்த உபத்திரவம்`** |
| 534 | `wulfila` | Wulfila Bible | `வுல்ஃபிலா விவிலியம்` | `வுல்ஃபிலா பைபிள்` | Catholic `விவிலியம்` → **`பைபிள்`** |

*(Also check `L132 Angloamerica2`: `ஆங்கிலோ-அமெரிக்க வல்லரசை` → add `உலக` → `ஆங்கிலோ-அமெரிக்க உலக வல்லரசை` to match `The Anglo-American World Power`.)*

---

## 3. Untranslated English/Latin, Footnotes (`*_fn`) & Proper Names

### A. Untranslated English/Latin Tags & Verse Subdivisions in `gemini`

| Line | Key | English | Current `gemini` (`col 11`) | Proposed Fix for `text` | Issue |
|---:|---|---|---|---|---|
| 86 | `king_north` | Seleucus I Nicator (v5) Syria to Antiochus III (v10) and Seleucus IV (v18, 19) down to Octavian (v20) and Tiberius (v21-24) | `செலூக்கஸ் I நிக்கேத்தர் (வசனம் 5), சிரியாவின் அந்தியோகு III (வசனம் 10) மற்றும் செலூக்கஸ் IV (வசனம் 18, 19) முதல் ஆக்டேவியன் (வசனம் 20) மற்றும் திபேரியு (வசனம் 21-24) வரை` | Compact option: `(வ. 5)` ... `(வ. 21-24)` *(see Q3)* | Verbose `(வசனம் 5)` vs compact `(வ. 5)` |
| 88 | `king_south` | Ptolemy I, II, III, IV (v11, 12), V (v15, 16) to the Battle of Actium 31 B.C.E. | `தாலமி I, II, III, IV (வசனம் 11, 12), V (வசனம் 15, 16) முதல் ஆக்டியம் போர் (பொ.ச.மு. 31) வரை` | Compact option: `(வ. 11, 12)`, `(வ. 15, 16)` *(see Q3)* | Verbose `(வசனம் ...)` vs compact `(வ. ...)` |
| 92 | `king_north2` | Germany with Emperor William I 1871 (v28), 1914 (v29), 1935 (v30b), 1939 (v31a) | `ஜெர்மனி, பேரரசர் முதலாம் வில்லியமுடன் (1871) (வசனம் 28), 1914 (வசனம் 29), 1935 (வசனம் 30பி), 1939 (வசனம் 31ஏ)` | `ஜெர்மனி, பேரரசர் முதலாம் வில்லியமுடன் (1871) (வ. 28), 1914 (வ. 29), 1935 (வ. 30ஆ), 1939 (வ. 31அ)` | Transliterated English letters `30பி`/`31ஏ`; `jw.org/ta` Watchtower uses Tamil vowels **`30ஆ`** / **`31அ`** |
| 94 | `king_north4` | Soviet Union 1945-1991 (Daniel 11:32-39, 40b, 41) | `சோவியத் யூனியன் (1945-1991) (தானியேல் 11:32-39, 40பி, 41)` | `சோவியத் யூனியன் (1945-1991) (தானியேல் 11:32-39, 40ஆ, 41)` | Transliterated `40பி` → `jw.org/ta` **`40ஆ`** |
| 127 | `wu-zhou` | 690-705 Wu Zhou | `690-705 வூ சோ (Wu Zhou)` | `690-705 வூ சோ` | Remove redundant parenthetical English `(Wu Zhou)` |
| 128 | `tang-dynasty1_c` | Tang | `டாங் (Tang)` | `டாங்` *(or `தாங்`)* | Remove redundant `(Tang)` |
| 129 | `gonghe` | Gonghe Regency 841-828 B.C.E. | `கோங்கே ரீஜென்சி (Gonghe Regency) கி.மு. 841-828` | `கோங்கே அரசப் பிரதிநிதித்துவ ஆட்சி பொ.ச.மு. 841-828` *(or `கோங்கே ரீஜென்சி பொ.ச.மு. 841-828`)* | Remove `(Gonghe Regency)` + `கி.மு.` → `பொ.ச.மு.` |
| 133 | `Manetho` | Manetho writes Aegyptiaca | `மனேத்தோ எகிப்தியாக்கா (Aegyptiaca) என்ற நூலை எழுதுகிறார்` | `மனேத்தோ எகிப்தியாக்கா என்ற நூலை எழுதுகிறார்` | Remove redundant `(Aegyptiaca)` (or keep if scholarly Latin preferred — see Q4) |
| 149 | `Dionysius_Exiguus` | Dionysius Exiguus, inventor of Anno Domini | `அன்னு டொமினி (Anno Domini)-ஐ உருவாக்கிய டயனிசியஸ் எக்ஸிகுவஸ்` | `அன்னோ டொமினி முறையை உருவாக்கிய டயனிசியஸ் எக்ஸிகுவஸ்` | Remove `(Anno Domini)` + fix `அன்னு` → `அன்னோ` |
| 150 | `Umayyad_c` | Umayyad | `உமையாத் (Umayyad)` | `உமையாத்` | Remove redundant `(Umayyad)` |
| 505 | `p52` | Papyrus P52 | `பாப்பிரஸ் பி52` | `பாப்பிரஸ் P52` | Preserve manuscript siglum `P52` (as in `claude` and Batch 1–3 dictionaries) |

*(Note: `L64` retains standard scholarly `(LXX)` and Roman numerals `I–V` on `L85`, `L86`, `L88`, `L98`, `L151`, `L403` match convention.)*

### B. Biblical Proper Names & Footnotes (`L181–L434`) Verified Against `jw.org/ta`

`gemini` already matches JW Tamil NWT on most names (`பாராக், தெபொராள், யாகேல்`, `சிம்சோன்`, `ரெகொபெயாம்`, `யெரொபெயாம்`, `உம்ரி`, `கோரேஸ்`, `தரியு`, `அகாஸ்வேரு`, `சாராள்`, `ரெபெக்காள்`, `லேயாள்`, `ஆதாள்`, `சில்லாள்`, `நாமாள்`, `பேலேகு`, `தேராகு`, `அகசியா`, `யோவாசு`). Override the remaining mismatches where `jw.org/ta` NWT differs:

| Line | Key | English | Current `gemini` (`col 11`) | Verified `jw.org/ta` NWT / Proposed Fix | Notes |
|---:|---|---|---|---|---|
| 196 | `Reu` | Reu | `ராகூ` | **`ரெகூ`** | Verified `jw.org/ta` Gen 11:18–21 (`ரெகூ`) |
| 207 | `Shamgar` | Shamgar | `சாம்கார்` | **`சம்கார்`** | Verified `jw.org/ta` Judges 3:31 (`சம்கார்`) |
| 212 | `Jephthah` | Jephthah | `எப்தா` | **`யெப்தா`** | Verified `jw.org/ta` Judges 11 (`யெப்தா`) |
| 234 | `jehoiada` | Jehoiada | `யோயதா` | **`யோய்தா`** | Verified `jw.org/ta` 2 Kings 11 (`யோய்தா`) |
| 282 | `Shammah` | Shammah | `ஷம்மா` | **`சமா`** | Verified `jw.org/ta` Gen 36:13 (`சமா`) |
| 292 | `Amalek` | Amalek | `அமலேக்கு` | **`அமலேக்`** | Verified `jw.org/ta` Gen 36:12, 16 (`அமலேக்`) |
| 293 | `Oholibamah` | Oholibamah | `அகாலிபாமாள்` | **`அகோலிபாமாள்`** | Verified `jw.org/ta` Gen 36:2, 5 (`அகோலிபாமாள்`) |
| 294 | `Jeush` | Jeush | `யேயூஷ்` | **`எயூஷ்`** | Verified `jw.org/ta` Gen 36:5 (`எயூஷ்`) |
| 295 | `Jalam` | Jalam | `யாலோம்` | **`யாலாம்`** | Verified `jw.org/ta` Gen 36:5 (`யாலாம்`) |
| 313 | `Timna` | Timna | `திம்னா` | **`திம்ணா`** | Verified `jw.org/ta` Gen 36:12 (`திம்ணா`) |
| 322 | `Hivite` | Hivite | `ஏவியன்` | **`ஏவியர்`** *(or `ஏவியன்`)* | `jw.org/ta` Gen 10:17 uses `ஏவியர்கள்` |
| 324 | `Sinite` | Sinite | `சீனியர்` | **`சீநியர்`** | `jw.org/ta` Gen 10:17 (`சீநியர்கள்`) |
| 325 | `Arvadite` | Arvadite | `அருவாத்தியர்` | **`அர்வாதியர்`** | `jw.org/ta` Gen 10:18 (`அர்வாதியர்கள்`) |
| 326 | `Zemarite` | Zemarite | `சேமாரியர்` | **`செமாரியர்`** | `jw.org/ta` Gen 10:18 (`செமாரியர்கள்`) |
| 327 | `Hamathite` | Hamathite | `ஆமாத்தியர்` | **`காமாத்தியர்`** | `jw.org/ta` Gen 10:18 (`காமாத்தியர்கள்`) |
| 333 | `Asshur` | Asshur | `அசூர்` | **`அஷூர்`** | `jw.org/ta` Gen 10:22 (`அஷூர்`) |
| 335 | `Aram` | Aram | `ஆராம்` | **`அராம்`** | `jw.org/ta` Gen 10:22 (`அராம்`) |
| 338 | `Almodad` | Almodad | `அல்மோதாத்` | `எல்மோதாத்` *(or `அல்மோதாத்`)* | `jw.org/ta` Gen 10:26 uses `எல்மோதாத்` |
| 340 | `Hazarmaveth` | Hazarmaveth | `ஆட்சார்மாவேத்` | **`ஹசர்மாவெத்`** | `jw.org/ta` Gen 10:26 (`ஹசர்மாவெத்`) |
| 345 | `Abimael` | Abimael | `அபியாவேல்` | **`அபிமாவேல்`** | Typo in `gemini` (dropped `ம`); `jw.org/ta` Gen 10:26 (`அபிமாவேல்`) |
| 355 | `Cush_fn` | 7) Ethiopians [Cushites]: 2 Kings 19:9 | `7) எத்தியோப்பியர் [கூஷியர்]: 2 இராஜாக்கள் 19:9` | `7) எத்தியோப்பியர் [கூஷியர்]: 2 ராஜாக்கள் 19:9` | `jw.org/ta` NWT book title is **`2 ராஜாக்கள்`** (matching `gemini` `L23 1 ராஜாக்கள்`) |
| 369 | `Hivite_fn` | 20) Hivites [Gibeon]: Joshua 9:3, 7 | `20) இவ்வியர் [கிபியோன்]: யோசுவா 9:3, 7` | `20) ஏவியர் [கிபியோன்]: யோசுவா 9:3, 7` | Consistent with `L322` and `jw.org/ta` **`ஏவியர்கள்`** |
| 372 | `Irad` | Irad | `ஈராது` | **`ஈராத்`** | Verified `jw.org/ta` Gen 4:18 (`ஈராத்`) |
| 373 | `Mehujael` | Mehujael | `மெகுயாவேல்` | **`மெகுயவேல்`** | Verified `jw.org/ta` Gen 4:18 (`மெகுயவேல்`) |
| 374 | `Methushael` | Methushael | `மெத்துசாயேல்` | **`மெத்தூசவேல்`** | Verified `jw.org/ta` Gen 4:18 (`மெத்தூசவேல்`) |
| 378 | `Tubal-cain` | Tubal-cain | `தூபால் காயீன்` | **`தூபால்-காயீன்`** | Verified `jw.org/ta` Gen 4:22 (hyphenated) |
| 421 | `Menahem` | Menahem | `மெனாஹேம்` | **`மெனாகேம்`** | Verified `jw.org/ta` 2 Kings 15 (`மெனாகேம்`) |
| 423 | `Pekah` | Pekah | `பெகா` | **`பெக்கா`** | Verified `jw.org/ta` 2 Kings 15 (`பெக்கா`) |

*(Note: `L185` `மகலலெயேல்` vs `jw.org/ta` Gen 5:12 `மகலாலெயேல்`, and `L349–369` `-ர்` vs `-ர்கள்` plural demonyms are valid Tamil variants; also `L23` uses `1 ராஜாக்கள்` while `L355` should align to `2 ராஜாக்கள்`.)*

---

## 4. Era Markers, Circa/Verse Markers & JW Tamil NWT Consistency

### A. Era Markers (`பொ.ச.மு.` / `பொ.ச.`)
Verified on `jw.org/ta` (including Daniel 2 & timeline publications): JW Tamil NWT consistently uses **`பொ.ச.மு.`** (B.C.E. — *பொது சகாப்தத்திற்கு முன்*) and **`பொ.ச.`** (C.E. — *பொது சகாப்தம்*), **not** secular `கி.மு.`/`கி.பி.` (Christian-era BC/AD) and **not** `பொ.யு.மு.`/`பொ.யு.` (used by `claude`).
- In `gemini` (`col 11`), **18 rows** already use `பொ.ச.மு.` / `பொ.ச.` (`L85`, `L88`, `L105–116`, `L120–123`), while **62 rows** still use secular `கி.மு.` / `கிமு` / `கி.பி.` / `கிபி`:
  - `L4`, `L5` (`பொதுக்காலத்திற்கு முன்பு (கிமு)` → `பொ.ச.மு.`), `L6` (`பொதுக்காலம் (கிபி)` → `பொ.ச.`), `L13–15`, `L20–21`, `L25–27`, `L29`, `L35–49`, `L51`, `L57`, `L59`, `L73–78`, `L80–81`, `L83`, `L124–125`, `L129–130`, `L148`, `L158–159`, `L161–162`, `L166`, `L171`, `L457–463` (Daniel 2 chart dates!), `L466–470`.
  - *(Note: `L77`, `L166`, `L171` have no `C.E.` in `english`; keeping `பொ.ச.` or omitting it to match `english` are both fine — omitting on `L77`/`L166`/`L171` maintains strict source parity.)*

### B. Circa (`சுமார்`), Verse Markers & Citations
- **Circa `c.`**: `gemini` uses **`சுமார்`** consistently across all `c.` rows (except `L148`, where `சுமார்` was dropped and should be restored). Note that on `L106–116`, `L122`, `gemini` wrapped dates in parentheses `(பொ.ச.மு. ...)`; removing extra outer parens or keeping consistent formatting across `L105–123` is recommended.
- **Verse markers (`L86`, `L88`, `L92`)**: `gemini` spells out `(வசனம் 5)` while `claude` uses compact `(வ.5)`. Using compact **`(வ. 5)`**, **`(வ. 10)`**, **`(வ. 30ஆ)`**, **`(வ. 31அ)`** saves horizontal space in tight timeline boxes and matches the `(v. 5)` convention of Batch 1–3.
- **Watchtower citation (`L95`)**: Restore `(w20 மே)` (dropped by `gemini`).

---

## 5. Grammar, Capitalization, Typography & Script Cleanup

Automated Unicode & structural scan across `gemini` (`col 11`) and `claude` (`col 12`) confirms:
- **0** ZWSP (`\u200b`, `\ufeff`), ZWJ (`\u200d`), or ZWNJ (`\u200c`) characters.
- **0** NFD decomposed strings (`unicodedata.normalize('NFC', s) == s` for all 539 rows).
- **0** cross-script homoglyphs and **0** consecutive duplicate tokens.
- **Numerals**: All columns use ASCII digits `0–9` (no native Tamil digits `௦–௯`), matching modern Tamil technical/print usage. On `L180`, `gemini` uses international `125,000` (matching `english`), whereas `claude` uses Indian grouping `1,25,000` (see Q2).

Cleanup items on top of `gemini` (`col 11`):
1. **Strip 39 extra trailing periods** added by `gemini` on `L44–L49`, `L51–L58`, `L59`, `L60–L72`, `L73`, `L74–L83` (none of which end with sentence periods in `english` or `claude`).
2. **Typographic quotation marks**: Convert straight `"..."` on `L135` (`peace_security`) to `“...”`, and add `“...”` on `L68`, `L69`, `L70`, `L74` where `english` quotes book/event titles.
3. **Remove redundant `வம்சம்` ("dynasty")** on 6 compact box labels where `english` omits "dynasty": `L510` (`வடக்கு சாங்`), `L511` (`மேற்கு சியா`), `L516` (`மேற்கு சோ`), `L517` (`கிழக்கு சோ`), `L518` (`மேற்கு ஹான்`), `L519` (`கிழக்கு ஹான்`) — matching `L508` (`யுவான்`) and `L509` (`தெற்கு சாங்`).
4. **Daniel 2 box split (`L448–L449`)**: `english` splits `Cyrus decrees return` / `of Jews to Jerusalem`. `gemini` wrote `கோரேசு ராஜா கட்டளையிடுகிறார்` / `யூதர்கள் எருசலேமுக்குத் திரும்புகிறார்கள்` (cleanly readable across two stacked lines; align `கோரேசு` → `கோரேஸ்` to match `L85`).

---

## 6. Questions Before Applying Changes

- **TA-1 (Base column & full population)**: Approve populating all **509 raw English active rows** of `text` from **`gemini` (`col 11`)** combined with the **143 verified overrides** in Sections 1–5 (preserving `L2` `'6.12'`, `L19` `'வயதில் அரசனானார்'`, `L50` `' '` SOV split, `L126`, and all 26 `checked=True` rows `L471–L496`)?
- **TA-2 (Era markers & number grouping)**: Standardize all era markers (including `L5`/`L6` and Daniel 2 `L457–463`) to official JW Tamil NWT **`பொ.ச.மு.`** / **`பொ.ச.`** (instead of `கி.மு.`/`கி.பி.` or `பொ.யு.மு.`/`பொ.யு.`), and keep international `125,000` (vs. Indian `1,25,000`) on `L180`?
- **TA-3 (Verse markers & `time_of_end` NWT wording)**: Use compact **`(வ. 5)`**, **`(வ. 30ஆ)`**, **`(வ. 31அ)`** (instead of verbose `(வசனம் 5)` / `30பி`) on `L86`/`L88`/`L92`, and use revised Tamil NWT **`இந்தச் சகாப்தத்தின் கடைசிக் கட்டம்`** (or older NWT `காரிய ஒழுங்குமுறையின் முடிவு`) on `L96`?
- **TA-4 (Parenthetical Latin/English & `L349–369` plural suffix)**: Strip redundant English/Latin parentheticals on `L127–129`, `L133`, `L149–150` (while keeping `(LXX)` on `L64` and `P52` on `L505`), and keep concise `-ர்` (`எகிப்தியர்`, `கானானியர்`, ...) vs. `-ர்கள்` on footnotes `L349–369`?
