# Audit & Proposed Fixes for `db/dictionary_te.csv` (Branch `6.12`)

## Applied Status (2026-12-08, branch `6.12`)

- **Updated rows:** **509** active rows in `db/dictionary_te.csv` (`text` column only; header row, 33 `deprecated` rows, 26 `checked=True` numeric rows `L471–L496`, `L2 version`, `L126 tang-dynasty2`, and SOV layout rows `L19 age_kings` / `L50 became_king` preserved untouched).
- **Base & targeted overrides (TE-1):** Populated all 509 untranslated/stale active rows from audited `claude` (`col 12`) plus **63** targeted overrides covering Sections 1–5 (`L4`, `L14`, `L25`, `L30–31`, `L42`, `L45`, `L49`, `L51`, `L68–69`, `L76`, `L80–81`, `L84–85`, `L90`, `L96`, `L127`, `L131–132`, `L134–135`, `L138–139`, `L141–142`, `L157`, `L160`, `L162`, `L177`, `L180`, `L182`, `L184`, `L224`, `L239`, `L314`, `L330`, `L332`, `L349`, `L354`, `L366`, `L377`, `L380`, `L386`, `L411`, `L413`, `L418`, `L424–425`, `L429`, `L440–441`, `L445`, `L447–448`, `L450`, `L454–456`, `L507`, `L520–521`).
- **Confirmed conventions:**
  - **Era markers (TE-2):** Standardized JW Telugu NWT markers **`సా.శ.పూ.`** / **`సా.శ.`** across all era-marked rows; fixed `L4 pdf_subject` (`4000 B.C.E.` → `సా.శ.పూ. 4000`), stripped spurious `సా.శ.` on `L90`, `L126–127`, `L177`, and retained `సా.శ.` on pre-1000 `c.` historical entries (`L166`, `L171`, `L173`).
  - **Digits & grouping (TE-3):** Kept **ASCII digits (`0–9`)** across all active Telugu rows (including `L2 version` = `6.12`, `L505 p52` = `P52`, and `L180` `125,000` grouping).
  - **NWT & localization (TE-4):** Applied `సుమారు` for `c.`, compact `(వ. ...)` for Daniel 11 verse refs, `(w20 మే)` on `L95`, `పాఠకుల ప్రశ్నలు` for `QfR` on `L135`, and uniform revised JW Telugu NWT book-name forms and biblical proper names (`ఐగుప్తు`/`ఐగుప్తీయులు`, `బబులోను`, `మాదీయ-పారసీక`, `కొత్త లోక అనువాదం`, `హార్‌మెగిద్దోను`, `సిద్కియా`, `సిల్లా`, `ఆమోను`, `కీర్తనలు`, `1 దినవృత్తాంతాలు`, epistle `-కు`).
- **Verification:** Passed all integrity checks (`573` lines, `15` columns, LF line endings, byte-identical header / `deprecated` rows / non-text columns, `3/3` cuneiform parity on `L117`/`L151`/`L152`, `Barak` `L208` restoring Deborah & Jael, zero unintended blanks, zero ZWSP/BOM, zero foreign-script characters).

## Summary of Findings

Out of **539 active translatable rows** in [dictionary_te.csv](../dictionary_te.csv) (plus 33 `deprecated` rows, untouched), only **26 rows** are marked `checked=True` (L471–L496, all pure numeric year ranges such as `804 – 1431` and `1636-1912`). Of the remaining **513 unchecked active rows**:
- **2 rows** (`L19 age_kings` = `సంవత్సరాల వయసులో రాజు అయ్యాడు` and `L50 became_king` = `' '`) already implement the intentional Telugu SOV layout split and must be preserved untouched.
- **2 rows** (`L2 version` = `6.12` and `L126 tang-dynasty2` = `618-690, 705-907`) are pure numeric/year strings matching `english`.
- **509 active rows** in `text` (`455` identical to `english` + `54` pre-sync English strings such as `BCE`/`BC`/`AD`, `Schammah`, `Schallum`, `Jeoahaz`, `Habakuk`, `400 year infliction`, `c.563-c.483`, `Inca empire`, `Seljuk empire`) still contain **raw untranslated English**.

### Recommended Population Base: `claude` (`col 12`) + Targeted Overrides
Inspecting the existing machine/LLM translation columns (`google` col 9: 174 rows; `chatgpt` col 10: 124 rows; `gemini` col 11: 511 rows; `claude` col 12: 511 rows; `deepl` col 13: 174 rows):
- **`google` (`col 9`) is unsuitable:** covers only 174/539 active rows, drops all 3 cuneiform sequences (`L117`, `L151`, `L152`), leaves `BCE`/`CE`/`BC`/`AD`/`c.`/`(v5)`/`QfR` untranslated in 68 rows, and commits severe MT blunders (`7 సార్లు` = "7 times [count]" on `7 times`, `400 సంవత్సరాల నేరం` = "400 years of crime" on `affliction`, `లాచిష్ అక్షరాలు` = "Lachish alphabet characters", `న్యాయమూర్తుల సమయం` = "court judges' time").
- **`gemini` (`col 11`) has critical script corruptions:** covers 511/539 rows and gets several JW Telugu NWT terms right (`ఐగుప్తు`, `బబులోను`, `హార్మెగిద్దోను`, `గొప్ప సమూహం`, `సిద్కియా`, `ఆమోను`, `సిల్లా`, `క్రీస్తు ప్రత్యక్షత, ఈ వ్యవస్థ ముగింపు`), **but** injects **cross-script character corruptions** in 3 biblical names (Hebrew `ע` U+05E2 in `L196 Reu`; Thai `า`/`น` in `L337 Joktan`; Tamil `ா`/`வ` in `L340 Hazarmaveth`), drops cuneiform on `L117 gilgamesh`, drops `1000` on `L140 millennium`, mixes **4 BCE markers** (`క్రీస్తుపూర్వం`, `క్రీ.పూ.`, `సా.శ.పూ.`, `సా.పూ.`) and **2 CE markers** (`క్రీస్తుశకం`, `సా.శ.`), leaves English parentheticals (`Dead Sea Scrolls`, `Anno Domini`, `Aegyptiaca`, `QfR`), and strips chart punctuation (`/`, `(`, `)`, `,`) on `L237`, `L260`, `L263–264`, `L270–271`, `L277`.
- **`claude` (`col 12`) is the cleanest base:** covers all 511 translatable non-empty rows, has **zero** cross-script corruptions, **zero** ZWSP/NFD defects, preserves **3/3** Sumerian cuneiform sequences (`L117`, `L151`, `L152`), preserves genealogy punctuation (`/`, `(`, `)`, `,`), and uses official JW Telugu **`సా.శ.పూ.`** / **`సా.శ.`** and compact **`(వ. 5)`** consistently.

Applying `claude` (`col 12`) to the 509 untranslated active rows (while **preserving** `L19` + `L50` SOV layout and `L2`/`L126` numeric parity) and overriding the audited defects below will populate `text` cleanly in one pass:

| Issue Category | Flagged Rows (`text`) | Base Overrides Needed (`claude`) | Examples |
|---|---:|---:|---|
| **1. Critical factual, copy-paste, dropped-content & cuneiform bugs** | 509 *(all untranslated)* | 9 | `temple1` (L14): `claude` hallucinated `1` (`నీసాను 1`); `world_population` (L142): **`కోట్లల్లో`** ("in crores" = 10M, not **billions** `బిలియన్లలో`!); `Hoshea`/`Hosea` (L424–425): duplicate `హోషేయ`; `daniel2_4`/`daniel2_5` (L448–449): duplicated `యూదులు యెరూషలేముకు`; `Amon` (L413): `అమ్మోను` collides with `Ammon`; `Casluh_fn` (L354): typo `పలిష్తీయులు` (`ఫిలిష్తీయులు`); `gemini` cross-script corruptions (`L196`, `L337`, `L340`) & dropped cuneiform (`L117`) avoided by using `claude` |
| **2. Severe MT blunders & voice/meaning inversions** | — | 7 | `jesus_service` (L25): `యేసు సేవలో 3.5 సంవత్సరాలు` ("in service to Jesus") → `యేసు పరిచర్య`; `Zillah` (L377): `జిల్లా` ("district"!) → JW NWT **`సిల్లా`**; `Angloamerica2` (L132) & `daniel2_11` (L455): missing/inconsistent **`ఆంగ్లో-అమెరికన్ ప్రపంచాధిపత్యం`**; `daniel2_6` (L450) & `Alexander` (L84): `అలెగ్జాండర్ మహారాజు` ("Emperor") → **`మహా అలెగ్జాండర్`** / `అలెగ్జాండర్ ది గ్రేట్`; `buddha2` (L76): literal `ప్రత్యామ్నాయంగా` |
| **3. Untranslated English, footnotes (`*_fn`), genealogies & proper names** | 509 *(raw English in `text`)* | 17 | Raw English `4000 B.C.E.` in `claude` `L4 pdf_subject`; `L19` vs `L50` SOV layout collision in `claude`; secular `ఈజిప్టు`/`ఈజిప్షియన్లు` (`L42`, `L80`, `L81`, `L162`, `L349`) → JW NWT **`ఐగుప్తు`/`ఐగుప్తీయులు`**; `బాబిలోను` (`L45`, `L134`, `L440`, `L447`) → **`బబులోను`**; `మేదో-పర్షియా` (`L441`) → **`మాదీయ-పారసీక`**; `లిదీయులు` (`L366`) → **`లూదీయులు`** |
| **4. Era / circa / verse markers & JW Telugu NWT consistency** | — | ~29 | Spurious `సా.శ.` added by `claude` where English has no `C.E.` (`L90`, `L126`, `L127`, `L177`); JW NWT terms verified on `jw.org/te`: `నూతన లోక అనువాదం` → **`కొత్త లోక అనువాదం`** (`L68–69`), `క్రీస్తు సన్నిధి, యుగ సమాప్తి` → **`క్రీస్తు ప్రత్యక్షత, ఈ వ్యవస్థ ముగింపు`** (`L96`), `జాతుల కాలం` → **`అన్యజనుల కాలాలు`** (`L49`), `అర్మగెద్దోను` → **`హార్‌మెగిద్దోను`** (`L139`, `L141`), `గొప్ప జనసమూహం` → **`గొప్ప సమూహం`** (`L141`), `జెద్కీయా` → **`సిద్కియా`** (`L418`), `సారా` → **`శారా`** (`L239`), `సేతు` → **`షేతు`** (`L182`), `కేనాను` → **`కైనాను`** (`L184`), `యాఫేతు` → **`యాపెతు`** (`L332`), `మిజ్రాయిము` → **`మిస్రయిము`** (`L330`), `నెహెమియా` → **`నెహెమ్యా`** (`L224`), `దారయావేషు`/`అహష్వేరోషు` (`L85`), epistle `-కు` dative (`L135`, `L138`, `L157`) |
| **5. Grammar, typography & script cleanup** | — | ~12 | Literary `చీనా` → standard **`చైనా`** (`L160`, `L507`, `L520`, `L521`); `L51 vulgate` missing parentheses; `L142` / `L180` comma grouping (`125,000` ASCII); `L445`/`L386` Telugu title-noun order (`నెబుకద్నెజరు రాజు`, `అతల్యా రాణి`); `L454` `ప్రథమ` → `మొదటి` (align with `L30`); optional ZWNJ (`\u200c`) after halant in foreign loanwords |

*(Note: All **509** non-numeric/non-layout active rows in `text` are flagged because they are currently raw English; the ~74 overrides listed in Sections 1–5 are the adjustments required on top of the `claude` column.)*

---

## 1. Critical Factual, Copy-Paste, Dropped-Content & Cuneiform Bugs

### A. Current `text` Column & Base-Column Defects

| Line | Key | English | `claude` (base) / `gemini` | Proposed Fix (for `text`) | Issue |
|---:|---|---|---|---|---|
| 14 | `temple1` | Nisan 1513 B.C.E. to Ziv 1034 B.C.E. | `CLA`: `సా.శ.పూ. 1513 నీసాను 1 నుండి సా.శ.పూ. 1034 జివ్ వరకు` | `సా.శ.పూ. 1513 నీసాను నుండి సా.శ.పూ. 1034 జీవు వరకు` | **`claude` hallucinated day `1`** (`నీసాను 1`); also JW Telugu uses `జీవు` |
| 117 | `gilgamesh` | Gilgamesh and Aga 𒇽𒆥𒄄𒀀𒀝𒂵 | `CLA`: `గిల్గమేష్ మరియు అగా 𒇽𒆥𒄄𒀀𒀝𒂵` / `GEM`: `గిల్గమేష్ మరియు అగా` | `గిల్గమేష్ మరియు అగా 𒇽𒆥𒄄𒀀𒀝𒂵` | `gemini` (and `google`) **dropped all 5 cuneiform signs**; `claude` preserves 3/3 (`L117`, `L151`, `L152`) |
| 142 | `world_population` | World population in billions in the last 2000 years | `CLA`: `చివరి 2000 సంవత్సరాలలో కోట్లల్లో ప్రపంచ జనాభా` | `గత 2000 సంవత్సరాలలో బిలియన్లలో ప్రపంచ జనాభా` | **`claude` translated "billions" as `కోట్లల్లో` ("in crores" = 10 millions!)** — off by 100×! |
| 196 | `Reu` | Reu | `CLA`: `రెయూ` / `GEM`: `రעూ` | `రెయూ` | **`gemini` injected Hebrew letter Ayin (`ע`, U+05E2)** inside Telugu word! |
| 337 | `Joktan` | Joktan | `CLA`: `యొక్తాను` / `GEM`: `యొక్తานు` | `యొక్తాను` | **`gemini` injected Thai characters (`า` U+0E32, `น` U+0E19)** inside Telugu word! |
| 340 | `Hazarmaveth` | Hazarmaveth | `CLA`: `హజర్మావెతు` / `GEM`: `హజర్మாவెతు` | `హజర్మావెతు` | **`gemini` injected Tamil characters (`ா` U+0BBE, `வ` U+0BB5)** inside Telugu word! |
| 354 | `Casluh_fn` | 6) Philistines: 1 Chronicles 1:12 | `CLA`: `6) పలిష్తీయులు: 1 దినవృత్తాంతములు 1:12` | `6) ఫిలిష్తీయులు: 1 దినవృత్తాంతాలు 1:12` | **`claude` typo `పలిష్తీయులు`** (unaspirated `ప`); JW Telugu NWT (`1 దినవృత్తాంతాలు 1:12`) is **`ఫిలిష్తీయులు`** |
| 413 | `Amon` | Amon | `CLA`: `అమ్మోను` / `GEM`: `ఆమోను` | `ఆమోను` | **`claude` wrote `అమ్మోను`**, colliding with `Ammon` (`L245`, `L358`); Judah's king is **`ఆమోను`** |
| 424–425 | `Hoshea` / `Hosea` | Hoshea (L424) / Hosea (L425) | `CLA`: `హోషేయ` / `హోషేయ` | L424: `హోషేయ` (or `హోషేయ రాజు`); L425: `హోషేయ ప్రవక్త` | **Duplicate value** in `claude` across distinct English keys (note: in Telugu NWT both names spell `హోషేయ`; `gemini` disambiguates L425 as `హోషేయ ప్రవక్త`) |
| 448–449 | `daniel2_4` / `daniel2_5` | Cyrus decrees return (L448) / of Jews to Jerusalem (L449) | `CLA`: `కోరెషు యూదులు యెరూషలేముకు తిరిగి వెళ్ళవచ్చని శాసనం వేస్తాడు` / `యూదులు యెరూషలేముకు` | L448: `కోరెషు తిరిగి వెళ్లమని ఆజ్ఞ ఇస్తాడు` / L449: `యూదులు యెరూషలేముకు` | **`claude` duplicated `యూదులు యెరూషలేముకు`** into L448, causing repeated text across the two consecutive Daniel 2 chart lines |

*(Also note: `google` col 9 drops all 3 cuneiform sequences on `L117`, `L151`, `L152`, and `gemini` drops `1000` on `L140 millennium` and omits chart punctuation on `L237 Jacob/`, `L260 Esau/`, `L263–264 (Manasseh ... and Ephraim)`, `L270–271`, `L277 Mahalath/`.)*

---

## 2. Severe Machine-Translation Blunders & Base-Column Overrides

| Line | Key | English | `claude` (base) / `google` | Proposed Fix (for `text`) | Issue |
|---:|---|---|---|---|---|
| 25 | `jesus_service` | 3.5 years of Jesus’ service, executed Nisan 14, 33 C.E. | `CLA`: `యేసు సేవలో 3.5 సంవత్సరాలు, సా.శ. 33 నీసాను 14న మరణశిక్ష అమలు` | `యేసు పరిచర్య 3.5 సంవత్సరాలు, సా.శ. 33 నీసాను 14న మరణశిక్ష` | **`యేసు సేవలో`** reads as "in service to Jesus"; JW Telugu uses **`యేసు పరిచర్య`** |
| 76 | `buddha2` | Buddha alternatively c. 480-400 B.C.E. | `CLA`: `బుద్ధుడు ప్రత్యామ్నాయంగా సా.శ.పూ. సుమారు 480-400` | `బుద్ధుడు, మరో అంచనా ప్రకారం సా.శ.పూ. సుమారు 480-400` | Literal MT **`ప్రత్యామ్నాయంగా`** ("taking turns / as an alternative") |
| 84 | `Alexander` | Alexander the Great (Daniel 11:3) | `CLA`: `అలెగ్జాండర్ మహారాజు (దానియేలు 11:3)` | `మహా అలెగ్జాండర్ (దానియేలు 11:3)` *(or `అలెగ్జాండర్ ది గ్రేట్`)* | `మహారాజు` means "Emperor/Great King", whereas `jw.org/te` uses **`మహా అలెగ్జాండర్`** / **`అలెగ్జాండర్ ది గ్రేట్`** |
| 132 | `Angloamerica2` | The Anglo-American World Power is symbolized by the feet of iron mixed with clay in the prophecy in Daniel 2:33, 41-43 | `CLA`: `ఆంగ్లో-అమెరికా దానియేలు 2:33, 41-43లోని ప్రవచనంలో ఇనుముతో కలిసిన మట్టి కాళ్ళద్వారా సూచించబడింది` | `దానియేలు 2:33, 41-43 ప్రవచనంలో ఇనుము, మట్టి కలిసిన పాదాలు ఆంగ్లో-అమెరికన్ ప్రపంచాధిపత్యానికి సూచన` | `claude` dropped **`World Power`** and said `కాళ్ళు` ("legs") instead of `పాదాలు` ("feet")! Verified on `jw.org/te`: **`ఆంగ్లో-అమెరికన్ ప్రపంచాధిపత్యం`** |
| 377 | `Zillah` | Zillah | `CLA`: `జిల్లా` | `సిల్లా` | **Severe blunder:** `జిల్లా` in Telugu means **"administrative district"**! Verified in JW Telugu NWT (Genesis 4:19–23): **`సిల్లా`** |
| 450 | `daniel2_6` | Alexander the Great | `CLA`: `అలెగ్జాండర్ మహారాజు` | `మహా అలెగ్జాండర్` *(or `అలెగ్జాండర్ ది గ్రేట్`)* | Consistent with L84 |
| 455 | `daniel2_11` | Anglo-American World Power | `CLA`: `ఆంగ్లో-అమెరికన్ ప్రపంచ శక్తి` | `ఆంగ్లో-అమెరికన్ ప్రపంచాధిపత్యం` | Verified exact JW Telugu NWT Daniel 2 term on `jw.org/te` |

*(For completeness, note that `google` col 9 also hits the classic `README.md` traps on `L22 timespan_judges2` [`న్యాయమూర్తుల సమయం` = court judges], `L29 7times2` [`7 సార్లు` = 7 occurrences], `L83`/`L101 affliction` [`నేరం`/`అపరాధం` = crime!], `L114 lachish_letters` [`లాచిష్ అక్షరాలు` = alphabet characters!], and `L81 10plagues` [`తెగుళ్లను అందుకుంది` = received plagues as a gift] — all avoided by using `claude`.)*

---

## 3. Untranslated English, Footnotes (`*_fn`), Genealogies & Proper Names

### A. Layout Rows & Untranslated English in `text` and `claude`

- **All 509 non-numeric, non-layout active rows** in `db/dictionary_te.csv` (`text` column) are currently raw English (including the 54 pre-sync English strings such as `L282 Schammah`, `L400 Jeoahaz`, `L401 Jeoahaz and Jehoash`, `L420 Schallum`, `L431 Habakuk`, `L83`/`L101 400 year infliction`, `L528 Inca empire`, `L538 Seljuk empire`, and `BC`/`BCE`/`CE`/`AD` variants).
- **Intentional Telugu SOV layout (`L19` + `L50`):** `text` already has the exact split:
  - `L19 age_kings`: `సంవత్సరాల వయసులో రాజు అయ్యాడు` (`english` = `' '`)
  - `L50 became_king`: `' '` (`english` = `becomes king at age`)
  - **CRITICAL:** `claude` left `L19` blank and translated `L50` as `వయసులో రాజు అవుతాడు`. When populating `text` from `claude`, **keep existing `text` on `L19` and `L50` untouched** (matching `gemini`).
- **Untranslated English in `claude`:**
  - `L4 pdf_subject`: `4000 B.C.E. నుండి నేటి వరకు మానవ చరిత్ర కాలపట్టిక` → **`సా.శ.పూ. 4000 నుండి నేటి వరకు మానవ చరిత్ర కాలపట్టిక`** (left `B.C.E.` in English!).
  - `L64 septuagint` (`LXX`), `L95 king_north5` (`w20 మే`), `L505 p52` (`P52`), and Roman numerals (`I`, `II`, `III`, `IV`, `V`) are intentional notation; keep as-is (see Q4 on `w20 మే` vs `కా20 మే`).

### B. Secular vs. JW Telugu NWT Proper Names & Footnotes (`L349–L369`)

Verified directly against `jw.org/te` (*కొత్త లోక అనువాదం* / New World Translation):
- **`Egypt` / `Egyptians`**: JW Telugu NWT uses **`ఐగుప్తు`** / **`ఐగుప్తీయులు`** (used by `gemini`), whereas `claude` used secular `ఈజిప్టు` / `ఈజిప్షియన్లు` on `L42`, `L80`, `L81`, `L162`, `L349` (note: `L162` has `ఈజిప్టులో` in both `claude` and `gemini`).
- **`Babylon`**: JW Telugu NWT uses **`బబులోను`** (used by `gemini`), whereas `claude` used English-influenced `బాబిలోను` on `L45`, `L134`, `L440`, `L447`.
- **`Medo-Persia`**: `jw.org/te` Daniel 2 chart uses **`మాదీయ-పారసీక`** (`L441 Medopersia_c`), not `claude`'s `మేదో-పర్షియా`.
- **Footnotes cluster (`L349–L369`)**:
  - `claude` translated all 20 footnotes cleanly with no stray spaces in verse refs (`13:3`), **except**:
    - `L349 Ham_fn`: `1) ఈజిప్షియన్లు: కీర్తన 105:23` → **`1) ఐగుప్తీయులు: కీర్తనలు 105:23`** (JW NWT `ఐగుప్తీయులు` + book name `కీర్తనలు`).
    - `L354 Casluh_fn`: `6) పలిష్తీయులు: 1 దినవృత్తాంతములు 1:12` → **`6) ఫిలిష్తీయులు: 1 దినవృత్తాంతాలు 1:12`** (typo `పలిష్తీయులు` fixed; verified NWT `1 దినవృత్తాంతాలు`).
    - `L355 Cush_fn`: `7) ఇతియోపియన్లు [కూషీయులు]: 2 రాజులు 19:9` — verified on `jw.org/te` (`ఇతియోపియా` / `కూషు`); keep as-is!
    - `L366 Lud_fn`: `17) లిదీయులు: 1 దినవృత్తాంతములు 1:17` → **`17) లూదీయులు: 1 దినవృత్తాంతాలు 1:17`** (verified in JW Telugu NWT Jeremiah 46:9: **`లూదీయులు`**).
    - Book-name ending consistency in `L354`, `L356`, `L357`, `L359`, `L363`, `L366`, `L367`: `claude` mixes `-ము` (`దినవృత్తాంతములు`) and `-ం` (`ఆదికాండం`, `సంఖ్యాకాండం`, `ద్వితీయోపదేశకాండం`); revised `jw.org/te` NWT uses `-ం` / `-లు` (`ఆదికాండం`, `నిర్గమకాండం`, `సంఖ్యాకాండం`, `ద్వితీయోపదేశకాండం`, `1 దినవృత్తాంతాలు`), whereas older NWT/citations also use `-ము` (`కీర్తనలు` plural in L349 vs `కీర్తన` in L314). See **TE-4**.

---

## 4. Era / Circa / Verse Markers & JW Telugu NWT Consistency

### A. Era Markers (`సా.శ.పూ.` / `సా.శ.`)
Verified on `jw.org/te` (*కొత్త లోక అనువాదం* & Daniel 2 study articles): official JW Telugu era abbreviations are **`సా.శ.పూ.`** (సాధారణ శకానికి పూర్వం = B.C.E.) and **`సా.శ.`** (సాధారణ శకం = C.E.) — NOT secular `క్రీ.పూ.` / `క్రీ.శ.`.
- `claude` already uses **`సా.శ.పూ.`** / **`సా.శ.`** consistently across the file (`L5`, `L6`, `L13–15`, `L20–21`, `L25–27`, `L29`, `L35–49`, `L57`, `L59`, `L73–76`, `L78`, `L80–83`, `L85`, `L88`, `L105–116`, `L120–125`, `L129–130`, `L158–159`, `L161–162`, `L457–470`).
- **Fixes needed on `claude`'s era markers:**
  - `L4 pdf_subject`: `4000 B.C.E.` → **`సా.శ.పూ. 4000`**.
  - **Spurious `సా.శ.` added where `english` has no `C.E.`:** `L90 king_south2` (`సా.శ. 1914` → `1914`), `L126 tang-dynasty2` (`సా.శ. 618-690, 705-907` → keep `618-690, 705-907` matching pure-number `text`/`L471–496`), `L127 wu-zhou` (`సా.శ. 690-705 వు ఝో` → `690-705 వు ఝో`), `L177 sui_dynasty` (`సా.శ. 581-618 సుయ్ రాజవంశం` → `581-618 సుయ్ రాజవంశం`). *(Keep `సా.శ.` on `L166` `c. 505`, `L171` `c. 920`, `L173` `c. 481/509 – 843` if desired for clarity, or omit to match `english` — see **TE-3**.)*

### B. Circa (`సుమారు`), Verse (`వ.`), & Watchtower (`w20 మే`) Markers
- **Circa `c.`**: `claude` consistently translates `c.` as **`సుమారు`** (`L35–41`, `L51`, `L75–78`, `L106`, `L108–112`, `L114–116`, `L120–121`, `L130`, `L148`, `L159`, `L166`, `L171`, `L173`). Clean and idiomatic!
- **Verse `(v5)`, `(v11, 12)`, `(v28)`, `(v30b)`** (`L86`, `L88`, `L92`): `claude` consistently uses compact **`(వ. 5)`**, **`(వ. 10)`**, **`(వ. 18, 19)`**, **`(వ. 28)`**, **`(వ. 30బి)`**, **`(వ. 31ఎ)`** — far more compact than `gemini`'s `(వచనం 5)` and clean for timeline boxes.
- **Watchtower citation `(w20 May)`** (`L95`): `claude` (and `gemini`/`google`) uses **`(w20 మే)`** (preserving JW publication code `w20`).

### C. JW Telugu NWT Theological Terms & Biblical Proper Names (`jw.org/te` Verified)

| Line | Key | `claude` (base) | Verified JW Telugu NWT (`jw.org/te`) | Notes |
|---:|---|---|---|---|
| 49 | `event_1914` | `జాతుల కాలం ముగింపు` | **`అన్యజనుల కాలాల సమాప్తి`** | Luke 21:24 in JW Telugu NWT |
| 68–69 | `new_world_translation1`/`2` | `నూతన లోక అనువాదం` | **`కొత్త లోక అనువాదం`** | Official JW Telugu NWT title (`jw.org/te`) |
| 85 | `persia` | `దారయావేషు I ... అహష్వేరోషు I` | **`దర్యావేషు I ... అహష్వేరోషు I`** | `jw.org/te` uses `దర్యావేషు` (not `దారయావేషు`); `అహష్వేరోషు` is the biblical name in Esther |
| 96 | `time_of_end` | `క్రీస్తు సన్నిధి, యుగ సమాప్తి` | **`క్రీస్తు ప్రత్యక్షత, ఈ వ్యవస్థ ముగింపు`** | Exact Matthew 24:3 wording in Telugu NWT (`jw.org/te`) |
| 135 | `peace_security` | `"సమాధానం మరియు భద్రత!" (1 థెస్సలొనీకయులు 5:3... పాఠకుల ప్రశ్నలు 26/2, 25/11)` | **`“శాంతి, భద్రతలు!”`** *(or older `సమాధానమును భద్రమును`)* + `1 థెస్సలొనీకయులకు 5:3` | Revised NWT/articles on `jw.org/te`; `పాఠకుల ప్రశ్నలు` accurately translates `QfR` |
| 138, 157 | `anointed`, `430years_c` | `1 కొరింథీయులు`, `1 థెస్సలొనీకయులు`, `గలతీయులు` | **`1 కొరింథీయులకు`**, **`1 థెస్సలొనీకయులకు`**, **`గలతీయులకు`** | Standard Telugu epistle dative `-కు` in scripture references |
| 139, 141 | `armageddon`, `great_crowd` | `అర్మగెద్దోను` / `గొప్ప జనసమూహం` | **`హార్‌మెగిద్దోను`** / **`గొప్ప సమూహం`** | Verified on `jw.org/te` (Revelation 7:9; 16:16) |
| 182 | `Seth` | `సేతు` | **`షేతు`** | Verified in Genesis 4:25 / 5:3 on `jw.org/te` |
| 184 | `Kenan` | `కేనాను (కయీనాను)` | **`కైనాను (కేయినాను)`** | Verified on `jw.org/te` (`కైనాను` / `కేయినాను`) |
| 224 | `Nehemiah` | `నెహెమియా` | **`నెహెమ్యా`** | Verified on `jw.org/te` |
| 239 | `Sarah` | `సారా` | **`శారా`** | Verified on `jw.org/te` |
| 330 | `Mizraim` | `మిజ్రాయిము` | **`మిస్రయిము`** | Verified in 1 Chronicles 1:11 on `jw.org/te` |
| 332 | `Japheth` | `యాఫేతు` | **`యాపెతు`** | Verified in 1 Chronicles 1:4 on `jw.org/te` |
| 380 | `Rehoboam` | `రెహొబాము` | **`రెహబాము`** | Verified on `jw.org/te` |
| 411 | `Hezekiah` | `హిజ్కీయా` | **`హిజ్కియా`** | Verified on `jw.org/te` |
| 418 | `Zedekiah` | `జెద్కీయా` | **`సిద్కియా`** | Verified in 2 Kings 24:18 / Jeremiah 37:1 on `jw.org/te` |
| 429 | `Nahum` | `నాహూము` | **`నహూము`** | Verified on `jw.org/te` |

*(Note: `Shammah` [L282 `షమ్మా`], `Mahalath` [L277 `మహలతు/`], `Shallum` [L420 `షల్లూము`], `Jehoahaz` [L400, L415 `యెహోయాహాజు`], `Jehoash` [L387, L401–402 `యెహోయాషు`], `Habakkuk` [L431 `హబక్కూకు`], `Basemath` [L278 `బాశెమతు`], `Barak, Deborah, Jael` [L208 `బారాకు, దెబోరా, యాయేలు`], `Lot` [L244 `లోతు`], `Ham` [L315 `హాము`], `Job` [L226 `యోబు`], `Dan` [L266 `దాను`], `Medan` [L309 `మేదాను`], `Levi` [L255 `లేవి`], `Lachish` [L114–115 `లాకీషు`] are all accurate in `claude`.)*

---

## 5. Grammar, Capitalization, Typography & Script Cleanup

| Line | Key | `claude` (base) | Proposed Fix | Issue |
|---:|---|---|---|---|
| 51 | `vulgate` | `యెరోనీముచే లాటిన్ బైబిలు అనువాదం వల్గాటా సా.శ. సుమారు 405లో పూర్తి అయింది` | `జెరోమ్ (యెరోనీము) పూర్తి చేసిన వల్గేట్ (బైబిలు లాటిన్ అనువాదం) సుమారు సా.శ. 405` | Restore parentheses from `english` |
| 160, 507, 520, 521 | `xia-dynasty2_c`, `ming-dynasty_c`, `three-kingdoms_c`, `sixteen-kingdoms_c` | `చీనాలో ...` / `చీనా` | **`చైనాలో ...`** / **`చైనా`** | Literary `చీనా` → standard modern Telugu **`చైనా`** |
| 180 | `timeline_created` | `ఈ కాలపట్టిక 2023లో సృష్టించబడింది, మానవ చరిత్రలో మరియు చివరి 125,000 సంవత్సరాలలో అత్యంత వేడిమైన సంవత్సరం` | `ఈ కాలపట్టిక 2023లో రూపొందించబడింది, ఇది మానవ చరిత్రలో మరియు గత 125,000 సంవత్సరాలలో అత్యంత వేడి సంవత్సరం` | Smoother Telugu (`రూపొందించబడింది`, `గత`), keep international `125,000` (not `gemini`'s Indian grouping `1,25,000`) |
| 386 | `Athaliah` | `రాణి అతల్యా` | `అతల్యా రాణి` | Standard Telugu title-after-name order (verified on `jw.org/te`) |
| 445 | `daniel2_1` | `రాజు నెబుకద్నెజరు` | `నెబుకద్నెజరు రాజు` | Standard Telugu title-after-name order |
| 454 | `daniel2_10` | `ప్రథమ ప్రపంచ యుద్ధ సమయంలో,` | `మొదటి ప్రపంచ యుద్ధ సమయంలో,` | Consistency with `L30 ww1` (`మొదటి ప్రపంచ యుద్ధం` in `gemini`) |
| 456 | `daniel2_12` | `అస్తిత్వంలోకి వస్తుంది` | `ఉనికిలోకి వస్తుంది` | Natural JW Telugu phrasing (`ఉనికిలోకి రావడం`) |
| — | ZWNJ (`\u200c`) | *(0 in `claude`, 7 in `gemini`, 13 in `google`)* | *(Optional)* | Telugu `్` + `\u200c` prevents unnatural consonant conjuncts in foreign loanwords (`గుటెన్‌బర్గ్`, `ఆన్‌లైన్`, `హార్‌మెగిద్దోను`); valid Telugu script orthography |

---

## Questions Before Applying Changes

1. **TE-1 — Populate `text` from `claude` (`col 12`) + all audited overrides?** Confirm populating the **509** raw-English active rows in `text` using `claude` (`col 12`) as the base, applying all factual, MT, NWT, and grammar overrides in Sections 1–5, while preserving existing `L19`/`L50` SOV layout (`సంవత్సరాల వయసులో రాజు అయ్యాడు` / `' '`) and `L2`/`L126`/`L471–496` numeric rows untouched?
2. **TE-2 — Numerals & grouping (`0–9` vs Telugu `౦–౯`; `125,000` vs `1,25,000`)**: Keep standard ASCII digits (`0–9`) and international `125,000` grouping (as used across all 539 rows of `claude` and `jw.org/te` modern publications), rather than converting to Telugu digits (`౦–౯`) or Indian lakh grouping (`1,25,000`)?
3. **TE-3 — Unmarked early C.E. dates (`L90`, `L126–127`, `L166`, `L171`, `L173`, `L177`)**: `claude` added `సా.శ.` to `L90` (`1914`), `L126–127` (`618-690`, `690-705`), `L166` (`c. 505`), `L171` (`c. 920`), `L173` (`c. 481/509 – 843`), and `L177` (`581-618`) where `english` omits `C.E.`. Should we strip `సా.శ.` from all of them to match `english` strictly, or retain `సా.శ.` only on the pre-1000 `c.` historical entries (`L166`, `L171`, `L173`)?
4. **TE-4 — JW Telugu NWT edition & Watchtower code (`L68–69`, `L95`, `L135`, `L349–369`)**:
   - Use revised `jw.org/te` NWT book-name forms (`ఆదికాండం`, `నిర్గమకాండం`, `సంఖ్యాకాండం`, `ద్వితీయోపదేశకాండం`, `1 దినవృత్తాంతాలు`, `కీర్తనలు`, `1 థెస్సలొనీకయులకు`, `1 కొరింథీయులకు`, `గలతీయులకు`) uniformly across all scripture refs?
   - Keep `(w20 మే)` in `L95` (matching `claude`/`gemini`/`google`) and `“శాంతి, భద్రతలు!”` in `L135` (revised Telugu NWT)?
