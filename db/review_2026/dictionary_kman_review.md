# Audit & Proposed Fixes for `db/dictionary_kman.csv` (Branch `6.12`)

## Applied Status (2026-12-02, branch `6.12`)

- **Updated active rows**: **299 / 539** active rows in `db/dictionary_kman.csv` (including populating all **109 blank `' '` rows**; `text` column only; header, 33 `deprecated` rows, and all other columns unchanged; 573 lines × 15 columns, LF line endings).
- **Confirmed conventions applied**:
  - **KMAN-1 (Blank rows, critical, translation, numeral & punctuation fixes)**: Populated all **109 blank `' '` rows** (L135, L156–178, L291, L299–300, L306–379, L467, L534–540) using the corrected `km` translations with Arabic numerals (`0–9`); converted the 5 Khmer-digit rows (L96, L98, L139, L403, L454) to Arabic numerals (`0–9`); restored Deborah & Jael on `Barak` (L208), fixed `Hadad` (L301), `daniel2_1..12` (including swapped/split `ម` / `ហា` on L455–456), `Oxyrhynchus`/`P52`, `missionary1..3`, `69weeks`/`jesus_service`/`rome2`, `Song`/`Yuan`, `Lachish`, typo `ប្ប្តី` (L85), stray trailing `។`, ASCII quotes `"` → `«...»`, and translated remaining raw English/Latin terms.
  - **KMAN-2 (Era, circa & verse markers)**: Standardized all era markers to **`មុន គ.ស.`** / **`គ.ស.`** (removing spurious `គ.` on L30, L31, L77, L145), standardized all circa markers to **`ប្រហែល`** (`ប្រហែល` / `ប្រហែលឆ្នាំ`), and localized verse markers `(v5)`..`(v31a)` → `(ខ 5)`..`(ខ 31ក)` (`40b` → `40ខ`).
  - **KMAN-3 (JW Khmer NWT naming)**: Standardized Revelation to **`ការបើកបង្ហាញ`** (L74, L134, L139–141, L464), Bible title to **`គម្ពីរបរិសុទ្ធ—សេចក្ដីបកប្រែពិភពលោកថ្មី`** (L68–69), Judges to **`ពួកចៅហ្វាយ`** (L22, L368), and **`បាប៊ីឡូនដ៏ជាធំ`** (L134), plus `ព្រះយេស៊ូ` (L26) and `1 ថែស្សាឡូនិច` / `1 កូរិនថូស` (L135, L138).
  - **KMAN-4 (`\u200b` ZWSP policy)**: Stripped leading, trailing, and punctuation-adjacent `\u200b` while preserving internal Khmer word-segmentation `\u200b`.
  - **Verification**: 573 lines, 15 columns per row, LF (`\n`) line endings, 3/3 cuneiform parity (`gilgamesh`, `ur3`, `hammurabi`), `Barak` includes Deborah & Jael, 0 blank active rows, 0 Khmer digits (`០–៩`), 0 leading/trailing/punctuation-adjacent `\u200b`, and 0 accidental untranslated English/broken era/circa/verse leftovers.

## Summary of Findings

Out of 539 active translatable rows in [dictionary_kman.csv](../dictionary_kman.csv) (`33` deprecated rows untouched; note that the `chatgpt` reference column contains unrelated Inuktitut hallucinations and is ignored), **0 / 539** are marked `checked=True`. Across the active rows, **291 unique active rows** contain substantive issues (excluding 25 additional rows that contain *only* internal Khmer word-segmentation `\u200b`; **316 rows** if stripping all `\u200b`):

| Issue Category | Affected Active Rows | Examples |
|---|---:|---|
| **1. Blank `' '` rows, critical factual, copy-paste & split-word bugs** | 117 | **109 active rows are literally blank `' '`** (L135, L156–178, L291, L299–300, L306–379, L467, L534–540); `Barak` (L208): **dropped Deborah & Jael**; `Hadad` (L301): copy-paste **`តេម៉ា`** (Tema); `daniel2_1` (L445): leaked `បំផ្លាញ`; `daniel2_2` (L446): **`យេរូសាឡិម`** (dropped *destroys*!); `daniel2_11` (L455) & `daniel2_12` (L456): **swapped & split mid-word `...ម` / `ហា...`** (`មហា`); `oxyrhynchus` (L504) & `p52` (L505): hallucinated **`ផងដែរ។`** ("also.") |
| **2. Severe Google Translate blunders** | 28 | `pdf_title` (L3): `ត្រូវបានមើលឃើញ` ("visualized"); `69weeks` (L15): active **`បានធ្វើបុណ្យជ្រមុជទឹក`** ("baptized [someone]"); `jesus_service` (L25): **`ការបម្រើព្រះយេស៊ូ`** ("serving Jesus"); `missionary1..3` (L35, L37–38): **`ដំណើរផ្សងព្រេង`** ("adventure"!); `rome2` (L41): **`ធីម៉ូថេទី២ បានសរសេរថា ប៉ុលបានប្រហារជីវិត`** ("2 Timothy wrote that Paul executed [someone]"!); `timespan_judges2` (L22): secular `ចៅក្រម`; `event_division_kingdom` (L43): `ផ្នែក` ("part/section"); `buddha` (L75): `Siddhartha` → **`សត្ថាធិប្បាយ`** ("commentary"!); `affliction1` (L101): **`នៅក្នុងការចម្លង`** ("in copying"); `southern-song_c` / `northern-song_c` (L509–510): **`ចម្រៀង`** ("song/music"!) |
| **3. Untranslated English/Latin & proper names** | 37 | L51–56, L62, L64, L71–73, L79 (`Hijrah`, `Mecca`, `Medina`), L83 (`Ishmael`), L85 (`Daniel`), L86, L88, L92, L99 (`Notre-Dame de Paris`), L100 (`Babel`), L105 (`Rosetta`), L108 (`Ptolemy`), L109 (`Pythagoras`), L115 (`Lachish`), L117 (`Gilgamesh and Aga`), L127 (`Wu Zhou`), L132 (`Anglo-American`), L149 (`Dionysius Exiguus... Anno Domini`), L151 (`Ur III`), L153–155, L528, L530 (`Teotihuacan`), L531 (`Abbasid Caliphate`) |
| **4. Era markers, `c.`/circa, verse markers, Arabic numerals & JW NWT consistency** | 69 | **5 active rows** still use Khmer numerals (`០–៩`) in `kman` (L96 `២៤:៣`/`២ធីម៉ូថេ`, L98 `ទី២`, L139 `ទី២`, L403 `ទី២`, L454 `ទី១`); inconsistent BCE/CE (`មុន គ.ស.`, `មុនគ.ស.`, `មុនគ.ស`, `មុនគ.`, `មុនគ`, `មុនគ។`, `នៃគ.ស.`, `B.C.E.`, `AD`) + stray `គ.` on L30, L31, L145; circa `គ.`, `គ។`, `c.`, `c`, `ប្រហែល`; raw `(v5)`–`(v31a)`; JW NWT **`ការបើកបង្ហាញ`** vs traditional **`វិវរណៈ`** (L74, L134, L139–141, L464) |
| **5. Grammar, typos, punctuation & ZWSP (`\u200b`)** | 78 | Typo **`ប្ប្តី`** on L85 (`persia`); 11 rows with stray trailing `។` where English has no period (including single name L232 `ក្លូឌាស។`); ASCII quotes `"` (L70, L106); spaces in verse refs (`9: 25`, `4: 5`); **46 rows** with broken leading/trailing/punctuation-adjacent `\u200b` (out of 103 rows containing `\u200b`, 57 internal-only) |

---

## 1. Blank Rows (`' '`), Critical Factual, Copy-Paste & Split-Word Bugs

### A. 109 Blank Active Rows (`text == ' '`)
Unlike `dictionary_km.csv`, **109 active rows** in `dictionary_kman.csv` contain only a single space `' '` and produce blank labels in the generated PDF:
- **L135** (`peace_security`), **L156–L178** (`life-expectancy` through `sui_dynasty_c`, 23 rows), **L291** (`Korah_Gatam`), **L299–L300** (`Adbeel_Mibsam`, `Dumah_Massa`), **L306–L313** (`Keturah` through `Timna`, 8 rows), **L314** (`life-expectancy2`), **L315–L348** (Ham/Shem genealogies, 34 rows), **L349–L369** (all 20 footnotes + `Judith`, 21 rows), **L370–L379** (Cain's genealogy, 10 rows), **L467** (`430years`), and **L534–L540** (`wulfila` through `lombard_c`, 7 rows).

**Proposed Fix**: Populate all 109 blank rows using the exact same corrected Khmer translations proposed for `dictionary_km.csv`, preserving **Arabic numerals (`0–9`)** (e.g., L135 `«មានសន្តិភាពនិងសន្តិសុខហើយ!» (1 ថែស្សាឡូនិច 5:3 នេះជាលទ្ធភាពមួយ QfR 26/2, 25/11)`, L158 `ការចាប់ផ្ដើមដែលបានគណនានៃប្រតិទិនម៉ាយ៉ា ថ្ងៃទី 11 ខែសីហា ឆ្នាំ 3114 មុន គ.ស.`, L349–L369 footnotes `1)...`–`20)...`, L467 `1943 – 1513 មុន គ.ស.`).

### B. Critical Bugs in Populated Rows

| Line | Key | English | Current `text` | Proposed Fix | Issue |
|---:|---|---|---|---|---|
| 208 | `Barak` | Barak, Deborah, Jael | `\u200bបារ៉ាក់\u200b` | `បារ៉ាក់ ដេបូរ៉ា យ៉ាអែល` | **Dropped Deborah and Jael** + leading/trailing `\u200b` |
| 301 | `Hadad` | Hadad | `តេម៉ា` | `ហាដាដ` | **Copy-paste bug** from L302 `Tema` (`តេម៉ា`); verified on `jw.org/km` (`ហាដាដ`) |
| 445 | `daniel2_1` | King Nebuchadnezzar | `ស្ដេច\u200bនេប៊ូក្នេសា\u200bបំផ្លាញ` | `ស្ដេចនេប៊ូក្នេសា` | **Leaked `បំផ្លាញ`** ("destroys") from L446 |
| 446 | `daniel2_2` | destroys Jerusalem | `យេរូសាឡិម` | `បំផ្លាញក្រុងយេរូសាឡិម` | **Dropped `destroys`** (left only "Jerusalem") |
| 455 | `daniel2_11` | Anglo-American World Power | `ចាប់\u200bផ្ដើម\u200bមាន\u200bម` | `មហាអំណាចពិភពលោកអង់គ្លេស-អាមេរិក` | **Swapped with L456 & split mid-word `ម` / `ហា`** (`មហា`)! |
| 456 | `daniel2_12` | comes into being | `ហា\u200bអំណាច\u200bអង់គ្លេស\u200bអាម៉េរិក` | `ចាប់ផ្ដើមកើតឡើង` | **Swapped with L455 & orphaned `ហា` at start!** |
| 504 | `oxyrhynchus` | Oxyrhynchus Papyri | `អាល់បាណាសា ផងដែរ។` | `សាស្ត្រាស្លឹករឹតអុកស៊ីរីនគូស` | **Hallucinated `ផងដែរ។`** ("also.") for *Papyri*, wrong place `អាល់បាណាសា` |
| 505 | `p52` | Papyrus P52 | `ផងដែរ។ P52` | `សាស្ត្រាស្លឹករឹត P52` | **Hallucinated `ផងដែរ។`** ("also.") for *Papyrus* |

*(Note: Sumerian cuneiform signs on L117 `gilgamesh`, L151 `ur3`, and L152 `hammurabi` match `english` byte-for-byte.)*

---

## 2. Severe Google Translate Blunders

| Line | Key | English | Current `text` | Proposed Fix | Issue |
|---:|---|---|---|---|---|
| 3 | `pdf_title` | 6,000 Years of Human History — A Timeline | `ប្រវត្តិសាស្រ្តមនុស្សជាតិ 6000 ឆ្នាំត្រូវបានមើលឃើញ` | `ប្រវត្តិសាស្ត្រមនុស្សជាតិ 6000 ឆ្នាំ — តារាងពេលវេលា` | Outdated phrasing `ត្រូវបានមើលឃើញ` ("visualized") |
| 4 | `pdf_subject` | Timeline of human history from 4000 B.C.E. to present | `ការកំណត់ពេលវេលារបស់មនុស្ស` | `តារាងពេលវេលានៃប្រវត្តិសាស្ត្រមនុស្សជាតិពីឆ្នាំ 4000 មុន គ.ស. ដល់បច្ចុប្បន្ន` | Truncated ("human timing/scheduling") |
| 15 | `69weeks` | Jesus baptized autumn 29 C.E. | `ព្រះ\u200bយេស៊ូ\u200bបាន\u200bធ្វើ\u200bបុណ្យ\u200bជ្រមុជ\u200bទឹក\u200bនៅ\u200bរដូវ\u200bស្លឹក\u200bឈើ\u200bជ្រុះ ឆ្នាំ 29 គ.ស.` | `ព្រះយេស៊ូបានទទួលបុណ្យជ្រមុជទឹកនៅរដូវស្លឹកឈើជ្រុះ ឆ្នាំ 29 គ.ស.` | **Active voice `បានធ្វើបុណ្យជ្រមុជទឹក`** ("Jesus baptized [someone]") instead of passive `បានទទួលបុណ្យជ្រមុជទឹក` |
| 22 | `timespan_judges2` | Time of the judges | `ពេលវេលារបស់ចៅក្រម` | `សម័យពួកចៅហ្វាយ` | Secular courtroom **`ចៅក្រម`** instead of JW Khmer Bible **`ពួកចៅហ្វាយ`** |
| 25 | `jesus_service` | 3.5 years of Jesus’ service, executed Nisan 14, 33 C.E. | `3.5 ឆ្នាំ\u200bនៃ\u200bការ\u200bបម្រើ\u200bព្រះ\u200bយេស៊ូ ត្រូវ\u200bប្រហារ\u200bជីវិត\u200bថ្ងៃ\u200bទី 14 ខែ\u200bណែសាន ឆ្នាំ 33 គ.ស.` | `កិច្ចបម្រើរបស់ព្រះយេស៊ូរយៈពេល 3.5 ឆ្នាំ ត្រូវបានប្រហារជីវិតនៅថ្ងៃទី 14 ខែណៃសាន ឆ្នាំ 33 គ.ស.` | **`ការបម្រើព្រះយេស៊ូ`** = "serving Jesus" instead of `កិច្ចបម្រើរបស់ព្រះយេស៊ូ` |
| 35 | `missionary1` | First Missionary Journey of Paul, c. 47-48 C.E. with Barnabas and John Mark | `ដំណើរផ្សងព្រេងដំបូងរបស់ប៉ុល គ. 47–48 គ.ស. ជាមួយ\u200bបាណាបាស និង\u200bយ៉ូហាន ម៉ាកុស` | `ដំណើរផ្សព្វផ្សាយសាសនាលើកទី 1 របស់ប៉ុល ប្រហែលឆ្នាំ 47–48 គ.ស. ជាមួយបាណាបាស និងយ៉ូហាន ម៉ាកុស` | **`ដំណើរផ្សងព្រេង`** = **"adventure"**! |
| 37 | `missionary2` | Second Missionary Journey c. 49-52 C.E. with Silas (Silvanus) | `ដំណើរផ្សងព្រេងទីពីរ គ. 49-52 គ.ស. ជាមួយស៊ីឡាស (ស៊ីលវ៉ានុស)` | `ដំណើរផ្សព្វផ្សាយសាសនាលើកទី 2 ប្រហែលឆ្នាំ 49–52 គ.ស. ជាមួយស៊ីឡាស (ស៊ីលវ៉ានុស)` | **`ដំណើរផ្សងព្រេង`** = **"adventure"**! |
| 38 | `missionary3` | Third Missionary Journey c. 52-56 C.E. | `ដំណើរផ្សងព្រេងទីបី គ. 52-56 គ.ស.` | `ដំណើរផ្សព្វផ្សាយសាសនាលើកទី 3 ប្រហែលឆ្នាំ 52–56 គ.ស.` | **`ដំណើរផ្សងព្រេង`** = **"adventure"**! |
| 41 | `rome2` | Paul’s second imprisonment in Rome c. 65 C.E., 2 Timothy written, Paul executed | `ការជាប់គុកលើកទីពីររបស់ប៉ូលនៅទីក្រុងរ៉ូម គ. 65 គ.ស. ធីម៉ូថេទី២ បានសរសេរថា ប៉ុលបានប្រហារជីវិត` | `ការជាប់គុកលើកទី 2 របស់ប៉ុលនៅក្រុងរ៉ូម ប្រហែលឆ្នាំ 65 គ.ស. សំបុត្រធីម៉ូថេទី 2 ត្រូវបានសរសេរ ប៉ុលត្រូវបានប្រហារជីវិត` | **"2 Timothy wrote that Paul executed [someone]"** + Khmer digit `២` in `ធីម៉ូថេទី២` |
| 43 | `event_division_kingdom` | Division of Israel 997 B.C.E. | `ផ្នែកនៃអ៊ីស្រាអែល 997 មុនគ.ស` | `ការបែកបាក់នគរអ៊ីស្រាអែល ឆ្នាំ 997 មុន គ.ស.` | **`ផ្នែក`** = "part/section" + truncated `មុនគ.ស` |
| 58 | `ransom` | Middle of week “sacrifice to cease” Daniel 9:27 | `ពាក់កណ្តាលសប្តាហ៍ «ការលះបង់ដើម្បីឈប់» ដានីយ៉ែល 9:27` | `ពាក់កណ្ដាលសប្ដាហ៍ «ធ្វើឲ្យយញ្ញបូជាឈប់» ដានីយ៉ែល 9:27` | "sacrifice in order to stop" |
| 75 | `buddha` | The Buddha – Siddhartha Gautama c. 563–c. 483 B.C.E. | `ព្រះពុទ្ធ - សត្ថាធិប្បាយ ហ្គោតាម៉ា c.563-c.483 មុន\u200bគ.ស.` | `ព្រះពុទ្ធ – សិទ្ធត្ថ គោតម ប្រហែលឆ្នាំ 563 – ប្រហែលឆ្នាំ 483 មុន គ.ស.` | **`Siddhartha` mangled to `សត្ថាធិប្បាយ`** ("commentary"!) + raw `c.563-c.483` |
| 76 | `buddha2` | Buddha alternatively c. 480-400 B.C.E. | `ព្រះពុទ្ធ\u200bជំនួស គ. 480-400 មុន\u200bគ.ស.` | `ព្រះពុទ្ធ តាមការប៉ាន់ស្មានមួយទៀត ប្រហែលឆ្នាំ 480-400 មុន គ.ស.` | **`ជំនួស`** = "substitute/replace Buddha" |
| 83 | `affliction` | 400-year affliction (Acts 7:6) – Ishmael 1913 B.C.E. | `ការ\u200bធ្វើ\u200bបាប 400 ឆ្នាំ (កិច្ចការ 7:6) – Ishmael 1913 B.C.E.` | `ការធ្វើទុក្ខបុកម្នេញ 400 ឆ្នាំ (កិច្ចការ 7:6) – អ៊ីសម៉ាអែល ឆ្នាំ 1913 មុន គ.ស.` | Ambiguous `ការធ្វើបាប` + raw `Ishmael 1913 B.C.E.` |
| 101 | `affliction1` | 400-year affliction | `400ឆ្នាំ នៅក្នុងការចម្លង` | `ការធ្វើទុក្ខបុកម្នេញ 400 ឆ្នាំ` | **`នៅក្នុងការចម្លង`** = "in copying/transcription"! |
| 129 | `gonghe` | Gonghe Regency 841-828 B.C.E. | `រាជវង្ស ហ្គុនហេ 841-828 មុនគ` | `រាជានុសិទ្ធិគុងហឺ ឆ្នាំ 841-828 មុន គ.ស.` | Mislabels Gonghe Regency as a dynasty (`រាជវង្ស`) + truncated `មុនគ` |
| 133 | `Manetho` | Manetho writes Aegyptiaca | `ម៉ាណេតូ សរសេរ អេហ្ស៊ីប` | `ម៉ាណេថូសរសេរសៀវភៅ Aegyptiaca` | "Manetho writes Egypt" |
| 137 | `sheep_goat` | Earth’s inhabitants are judged, separating sheep and goats (Matthew 25:31-33) | `អ្នក\u200bនៅ\u200bលើ\u200bផែនដី\u200bនឹង\u200bត្រូវ\u200bកាត់\u200bទោស ដោយ\u200bញែក\u200bចៀម និង\u200bពពែ (ម៉ាថាយ 25:31-33)` | `អ្នកនៅលើផែនដីត្រូវបានវិនិច្ឆ័យ ដោយញែកចៀម និងពពែ (ម៉ាថាយ 25:31-33)` | **`កាត់ទោស`** = "condemned/sentenced" instead of JW NWT **`វិនិច្ឆ័យ`** |
| 142 | `world_population` | World population in billions in the last 2000 years | `ចំនួនប្រជាជនពិភពលោករាប់ពាន់លានក្នុងរយៈពេល 2000 ឆ្នាំចុងក្រោយនេះ។` | `ចំនួនប្រជាជនពិភពលោកគិតជាពាន់លាននាក់ក្នុងរយៈពេល 2000 ឆ្នាំចុងក្រោយ` | Missing `គិតជា` + trailing `។` |
| 149 | `Dionysius_Exiguus` | Dionysius Exiguus, inventor of Anno Domini | `Dionysius Exiguus អ្នកបង្កើត Anno Domini` | `ឌីអូនីស៊ីស អ៊ិចស៊ីហ្គូស (Dionysius Exiguus) អ្នកបង្កើត Anno Domini` | Untranslated Latin name (whereas `km` literally translated *Exiguus* as `តិចតួច`) |
| 180 | `timeline_created` | This timeline was created in 2023, the hottest year in human history and the last 125,000 years | `ការកំណត់ពេលវេលានេះត្រូវបានបង្កើតឡើងក្នុងឆ្នាំ 2023 ដែលជាឆ្នាំក្តៅបំផុតក្នុងប្រវត្តិសាស្ត្រមនុស្សជាតិ និង 125,000 ឆ្នាំចុងក្រោយ` | `តារាងពេលវេលានេះត្រូវបានបង្កើតឡើងក្នុងឆ្នាំ 2023 ដែលជាឆ្នាំក្ដៅបំផុតក្នុងប្រវត្តិសាស្ត្រមនុស្សជាតិ និងក្នុងរយៈពេល 125,000 ឆ្នាំចុងក្រោយ` | `ការកំណត់ពេលវេលា` ("scheduling") → `តារាងពេលវេលា` |
| 270 | `Milcah1` | Uz, Buz, Kemuel, | `គឺ\u200bអ៊ូ\u200b, ប៊ូស, \u200bកេមូអែល,` | `អ៊ូស, ប៊ូស, កេមូអែល,` | Stray **`គឺ`** + dropped `-s` (`អ៊ូ` → `អ៊ូស`) + ZWSP/comma spacing |
| 447 | `daniel2_3` | Conquers Babylon | `ច្បាំង\u200bឈ្នះ\u200bបាប៊ីឡូន` | `ដណ្ដើមយកក្រុងបាប៊ីឡូន` | Matches verb sense well; optionally strip internal `\u200b` |
| 451 | `daniel2_7` | conquers Persia | `ច្បាំង\u200bឈ្នះ\u200bពើស៊ី` | `ដណ្ដើមយកពើស៊ី` | Same as L447 |
| 453 | `daniel2_9` | Destroys Jerusalem | `បំផ្លាញ\u200bយេរូសាឡិម` | `បំផ្លាញក្រុងយេរូសាឡិម` | Add `ក្រុង` ("city of") for clarity |
| 508 | `yuan-dynasty_c` | Yuan | `យន់` | `យ័ន` *(or `រាជវង្សយ័ន`)* | `យន់` is non-standard/ambiguous for the Yuan dynasty |
| 509 | `southern-song_c` | Southern Song | `ចម្រៀងភាគខាងត្បូង` | `សុងខាងត្បូង` | **`ចម្រៀង`** = **"song / music"**! |
| 510 | `northern-song_c` | Northern Song | `ចម្រៀងខាងជើង` | `សុងខាងជើង` | **`ចម្រៀង`** = **"song / music"**! |

---

## 3. Untranslated English/Latin & Proper Names

In addition to the 109 blank rows (which include all 20 footnotes L349–369 and `Korah_Gatam`, `Adbeel_Mibsam`, `Girgashite`, `Uzal`, `Diklah_Obal`, `Judith`), **37 populated rows** retain untranslated English/Latin words:

| Line | Key | English | Current `text` | Proposed Fix | Issue |
|---:|---|---|---|---|---|
| 51–56 | `vulgate`..`king_james` | Bible translations | `Vulgate ... Jerome ...`, `... Gutenberg ...`, `... Desiderius Erasmus ... Rotterdam ...`, `... Luther Bible ...`, `... Tyndale ...`, `King James Bible 1611` | `គម្ពីរ Vulgate ...`, `ព្រះគម្ពីរ Gutenberg ...`, `... ព្រះគម្ពីរ King James 1611` | Missing `ព្រះគម្ពីរ` / `គម្ពីរ` classifier |
| 62, 64, 71–73 | `tischendorf`, `septuagint`, `codex_*` | Manuscripts & LXX | `Codex Sinaiticus បានសរសេរ`, `Septuagint LXX បកប្រែ`, `Leningrad Codex បានសរសេរនៅក្នុង Cairo AD 1008` | `សាស្ត្រាស្លឹករឹត Codex Sinaiticus ត្រូវបានសរសេរ`, `គម្ពីរ Septuagint (LXX) ត្រូវបានបកប្រែ`, `សាស្ត្រាស្លឹករឹត Leningrad Codex ត្រូវបានសរសេរនៅក្រុងគែរ ឆ្នាំ 1008 គ.ស.` | Active instead of passive + raw `Cairo AD` |
| 79 | `hijrah` | Hijrah – Journey from Mecca to Medina, July 16, 622 | `Hijrah - ដំណើរ Mecca ទៅ Medina ថ្ងៃទី 16 ខែកក្កដាឆ្នាំ 622` | `ហ៊ីជ្រា – ដំណើរពីមេកាទៅមេឌីណា ថ្ងៃទី 16 ខែកក្កដា ឆ្នាំ 622` | Untranslated `Hijrah`, `Mecca`, `Medina` (already transliterated in `km`) |
| 83 | `affliction` | 400-year affliction (Acts 7:6) – Ishmael 1913 B.C.E. | `ការ\u200bធ្វើ\u200bបាប 400 ឆ្នាំ (កិច្ចការ 7:6) – Ishmael 1913 B.C.E.` | `ការធ្វើទុក្ខបុកម្នេញ 400 ឆ្នាំ (កិច្ចការ 7:6) – អ៊ីសម៉ាអែល ឆ្នាំ 1913 មុន គ.ស.` | Untranslated `Ishmael`, `B.C.E.` |
| 85 | `persia` | ... (husband of Esther, Daniel 11:2) | `... (ប្ប្តីរបស់ អេសធើរ, Daniel 11:2)` | `ស៊ីរូសមហារាជ, កាំប៊ីសេសទី 2, ដារីយូសទី 1 490 មុន គ.ស., ស៊ើកស៊ីសទី 1 480 មុន គ.ស. (ស្វាមីរបស់អេសធើរ, ដានីយ៉ែល 11:2)` | Untranslated `Daniel` + typo `ប្ប្តី` |
| 86, 88, 92 | `king_north`, `king_south`, `king_north2` | Seleucus/Antiochus/Ptolemy/William I | `Seleucus I Nicator (v5) Syria...`, `Ptolemy I..V... Actium 31 B.C.E.`, `... William I ...` | `សេលូគូសទី 1 នីកាទ័រ (ខ 5) ស៊ីរី...`, `តូលេមីទី 1..ទី 5... សមរភូមិអាក់ទីយ៉ូម 31 មុន គ.ស.`, `... វីល្លៀមទី 1 ...` | Untranslated proper names, `Syria`, `Actium`, `(v...)`, `B.C.E.` |
| 99, 100 | `notre-dame`, `babel` | Notre-Dame de Paris / Tower of Babel | `Notre-Dame de Paris បានសាងសង់...`, `ប៉ម Babel ត្រូវបានសាងសង់` | `ណូត្រេ-ដាម ប៉ារីស បានសាងសង់នៅឆ្នាំ 1163-1260`, `ប៉មបាបិលត្រូវបានសាងសង់` | Untranslated `Notre-Dame de Paris`, `Babel` (transliterated in `km`) |
| 105, 108, 109 | `rosetta`, `Ptolemy`, `Pythagoras` | Rosetta / Ptolemy / Pythagoras | `ថ្ម Rosetta 196 មុនគ.`, `Ptolemy c 100 - គ។ 170 គ.ស.`, `Pythagoras គ. 570 – គ. 495 មុនគ` | `ថ្មរ៉ូសេតា 196 មុន គ.ស.`, `តូលេមី ប្រហែល 100 – ប្រហែល 170 គ.ស.`, `ភីថាហ្គោរ៉ាស ប្រហែល 570 – ប្រហែល 495 មុន គ.ស.` | Untranslated proper names (transliterated in `km`) |
| 115 | `lachish_reliefs` | Lachish reliefs c. 681 B.C.E. | `ការធូរស្បើយ Lachish គ. 681 មុនគ.ស.` | `ចម្លាក់លៀនក្រុងឡាគីស ប្រហែល 681 មុន គ.ស.` | **`ការធូរស្បើយ`** ("pain relief") + raw `Lachish` (`km` has `ឡាគីស`) |
| 117, 127, 151 | `gilgamesh`, `wu-zhou`, `ur3` | Gilgamesh / Wu Zhou / Ur III | `Gilgamesh and Aga ...`, `690-705 Wu Zhou`, `រាជវង្ស Ur III ...` | `ហ្គីលហ្គាម៉េស និងអាហ្គា ...`, `690-705 វូចូវ`, `រាជវង្សអ៊ើរទី 3 ...` | Untranslated English names |
| 132 | `Angloamerica2` | The Anglo-American World Power ... | `Anglo-American ត្រូវ\u200bបាន\u200bតំណាង...` | `មហាអំណាចពិភពលោកអង់គ្លេស-អាមេរិកត្រូវបានតំណាងដោយប្រអប់ជើងធ្វើពីដែកលាយដីឥដ្ឋនៅក្នុងទំនាយក្នុងដានីយ៉ែល 2:33, 41-43` | Untranslated `Anglo-American` + missing `មហាអំណាចពិភពលោក` |
| 153–155 | `Al-Khwarizmi`, `al-azhar`, `Ibn-Sina` | al-Khwarizmi / Al-Azhar / Ibn Sina | `al-Khwarizmi សរសេរ Al-Jabr...`, `សាកលវិទ្យាល័យ Al-Azhar...`, `Ibn Sina ឬ Avicenna` | `អាល់-ឃវ៉ារីសមី ...`, `សាកលវិទ្យាល័យអាល់អាហ្សា ...`, `អ៊ីប៊ីនស៊ីណា ឬអាវីសេណា` | Untranslated names (already transliterated in `km`) |
| 185 | `Mahalalel` | Mahalalel (Mahalaleel) | `ម៉ាហាលាល` | `ម៉ាហាឡាលែល` | Truncated spelling (`jw.org/km` uses **`ម៉ាហាឡាលែល`**) |
| 528, 530, 531 | `inca_empire_c`, `Teotihuacan_c`, `Abbasid_c` | Inca Empire / Teotihuacan / Abbasid Caliphate | `អាណាចក្រ Inca`, `Teotihuacan`, `Abbasid Caliphate` | `ចក្រភពអ៊ីនកា`, `តេអូទីហួកាន`, `កាលីហ្វតអាបាស៊ី` | Untranslated English (`km` already transliterates L530–531) |

---

## 4. Era Markers, `c.` / Circa, Verse Markers, Arabic Numerals & JW NWT Consistency

### A. Numeral System Parity (5 Populated Rows with Khmer Digits in `kman`)
`dictionary_kman.csv` intentionally uses **Arabic numerals (`0–9`)** (with `replace_numerals = FALSE` in `db/supported_languages.csv`). **5 active rows** accidentally contain Khmer numerals (`០–៩`) and should be converted to Arabic digits:
- **L96** (`time_of_end`): `(២ធីម៉ូថេ 3:1)` → `(2 ធីម៉ូថេ 3:1)`
- **L98** (`suryavarman2`): `ព្រះបាទសូរ្យវរ្ម័នទី២ ...` → `ព្រះបាទសូរ្យវរ្ម័នទី 2 ...`
- **L139** (`armageddon`): `ពេត្រុសទី២ 3:12` → `ពេត្រុសទី 2 3:12`
- **L403** (`Jeroboam2`): `យេរ៉ូបោម\u200bទី\u200b២` → `យេរ៉ូបោមទី 2`
- **L454** (`daniel2_10`): `អំឡុង\u200bសង្គ្រាម\u200bលោក\u200bលើក\u200bទី\u200b១` → `អំឡុងសង្គ្រាមលោកលើកទី 1`
*(Note also L41 `ធីម៉ូថេទី២` — covered under Section 2!)*

### B. Era Markers (`មុន គ.ស.` / `គ.ស.`)
- `kman` L5 (`BCE`) = `មុន\u200bគ.ស.` and L6 (`CE`) = `គ.ស.`, which establishes the JW Khmer standard **`មុន គ.ស.`** / **`គ.ស.`**.
- Fix raw English/Latin: L73 (`AD 1008` → `1008 គ.ស.`), L78 (`B.C.E.`), L83 (`B.C.E.`), L88 (`B.C.E.`).
- Fix truncated/malformed forms: `មុនគ។` (L14), `មុនគ.` (L20, L45, L105, L129), `មុនគ` (L107, L109–111, L113, L122), `មុនគ.ស` missing period (L43, L106, L120–121, L123, L130, L466), `នៃគ.ស.` (L48), `គ.ស` missing period (L123–125, L468–470).
- Remove spurious `គ.` added where English has NO era marker: L30 (`1914-1918 គ.`), L31 (`1939-1945 គ.`), L145 (`1206 - 1294 គ.`), L77 (`លោក ម៉ូហាំម៉ាត់ គ. 570-632 គ.ស.`).

### C. Circa (`c.`) & Verse Markers (`(v5)`)
- **Circa**: `kman` mixes **`គ.`** (ambiguous with `គ.ស.`), **`គ។`** (L108), raw **`c.`** / **`c`** (L75, L78, L108), and dropped first `c.` (L108). → Standardize to **`ប្រហែល`** (or compact **`ប្រ.`** — see Q2).
- **Verse markers**: L86, L88, L92 keep raw English `(v5)`–`(v31a)` → **`(ខ 5)`**, **`(ខ 10)`**, **`(ខ 11, 12)`**, **`(ខ 28)`**, **`(ខ 30b)`** / **`(ខ 30ខ)`**; L94 `40b` → `40ខ`.

### D. JW Khmer NWT Consistency (Verified on `jw.org/km`)
Identical to `km`:
- **`ការបើកបង្ហាញ` vs. `វិវរណៈ` (Revelation)** on L74, L134, L139, L140, L141, L464 (see Q3).
- **`គម្ពីរបរិសុទ្ធ—សេចក្ដីបកប្រែពិភពលោកថ្មី`** on L68–69; **`ព្រះយេស៊ូ`** (not `ព្រះយេស៊ូវ`) on L26; **`បាប៊ីឡូនដ៏ជាធំ`** on L134; **`១ ថែស្សាឡូនិច`** (or `1 ថែស្សាឡូនិច`) on L138; **`ប្រអប់ជើងធ្វើពីដែកលាយដីឥដ្ឋ`** on L132; **`កូកនៃស្រុកម៉ាកូក`** on L136; **`សម័យពួកចៅហ្វាយ`** on L22.

---

## 5. Grammar, Typos, Punctuation & ZWSP (`\u200b`) Cleanup

1. **Typo**: L85 `persia` has **`ប្ប្តីរបស់`** (doubled `ប្ប`) → `ស្វាមីរបស់` (or `ប្ដីរបស់`).
2. **Stray Khmer Khan `។` where English has no period (11 rows)**:
   - L13 (`120 ឆ្នាំ។`), L20 (`40 ឆ្នាំ។`), L21 (`356 ឆ្នាំ។`), L33 (`110 ឆ្នាំ។`), L34 (`ជាង 85 ឆ្នាំ។`), L68, L69, L132, L142, L232 (`ក្លូឌាស។` → `ក្លូឌីយូស`), L504.
3. **Punctuation & spacing cleanup**:
   - ASCII straight quotes `"` on L70 and L106 → Khmer guillemets `«...»`; remove extra spaces inside guillemets on L74 (`« វិវរណៈ »` → `«វិវរណៈ»`).
   - Stray spaces in verse refs: L24 (`9: 25` → `9:25`), L45 (`4: 5` → `4:5`).
   - Minor spelling/spacing: L19 `age_kings` (`វស្សា` — intentional royal honorific paired with L50 `បានឡើងសោយរាជ្យនៅព្រះជន្ម`, keep!), L97 (`ថ្ងៃចុងក្រោយ` → `គ្រាចុងក្រោយ`), L144, L150, L230–231, L245, L254, L441, L444, L515, L525, L529 (same fixes as `km`).
4. **Zero-Width Space (`\u200b`) audit (103 active rows total)**:
   - **46 rows with clearly broken leading, trailing, or punctuation-adjacent `\u200b`** (e.g., L65 `«\u200bប៉ម`, L104 `\u200bម៉ូអាប់`, L134 `15\u200b-\u200b18`, L181 `អាដាម\u200b`, L182 `សេត\u200b`, L208 `\u200bបារ៉ាក់\u200b`, L220 `\u200bសាឡូម៉ូន\u200b`, L245 `\u200bបេនអាំមី (\u200bអាំម៉ូន)`, L260 `\u200bអេសាវ\u200b/`, L270 `គឺ\u200bអ៊ូ\u200b, ប៊ូស, \u200bកេមូអែល,`, L381 `(\u200bអាប៊ីយ៉ាម\u200b)`, L389 `(\u200bអាសារៀ\u200b)`, L396 `(\u200bម្នាក់\u200bឯង\u200b)`, L402 `(\u200bម្នាក់\u200bឯង\u200b)`, L448 `ទៅ\u200b`, L450 `ក្លា\u200b`, L463 `1914-\u200b1918`, plus L191, L194, L209–211, L215–216, L229, L249–253, L258–259, L265, L267, L269, L276, L278, L283–284, L289–290, L292–293, L296–297, L305). These must always be stripped.
   - **57 rows with internal-only `\u200b`** between Khmer words (25 of which have no other issue: L5, L23, L29, L42, L46–47, L57, L59, L66–67, L80, L82, L103, L386, L395, L401, L449, L452, L457–462, L507). Because `python/6000.py` renders labels via single-line `pdf.cell(...)`, internal `\u200b` is not needed for wrapping—though keeping internal `\u200b` is standard Khmer word-segmentation practice (see Q4).

---

## 6. Questions Before Applying Changes

- **KMAN-1**: Populate all **109 blank `' '` rows** (L135, L156–178, L291, L299–300, L306–379, L467, L534–540) using the corrected `km` translations with **Arabic numerals (`0–9`)**, and apply all unambiguous fixes in Sections 1–3 & 5 (fixing L208 `Barak, Deborah, Jael`, L301 `Hadad`, L445–446 `daniel2_1..2`, L455–456 swapped/split `ម|ហា`, L504–505 `Oxyrhynchus`/`P52`, `missionary1..3`, `69weeks`/`jesus_service`/`rome2`, `Song`, L85 typo `ប្ប្តី`, converting the 5 Khmer-digit rows L96, L98, L139, L403, L454 to Arabic numerals, and translating all remaining English)?
- **KMAN-2**: **Era, circa & verse markers**: Standardize all era markers (`B.C.E.`, `AD`, `នៃគ.ស.`, truncated `មុនគ`/`មុនគ.`/`មុនគ.ស`/`គ.ស`, broken `មុនគ។`, stray `គ.`) to **`មុន គ.ស.`** / **`គ.ស.`** (or unspaced `មុនគ.ស.` / `គ.ស.`), standardize circa (`គ.`, `គ។`, `c.`, `c`, `ប្រហែល`) to **`ប្រហែល`** (or compact **`ប្រ.`**), and localize `(v5)` → **`(ខ 5)`**?
- **KMAN-3**: **JW Khmer NWT naming**: Standardize Revelation from traditional **`វិវរណៈ`** (L74, L134, L139–141, L464) to official JW Khmer NWT **`ការបើកបង្ហាញ`** (verified on `jw.org/km`), and standardize **`គម្ពីរបរិសុទ្ធ—សេចក្ដីបកប្រែពិភពលោកថ្មី`** (L68–69), **`ពួកចៅហ្វាយ`** (Judges, L22 & L368), and **`បាប៊ីឡូនដ៏ជាធំ`** (L134)—or keep traditional `វិវរណៈ`?
- **KMAN-4**: **Zero-Width Space (`\u200b`) policy**: Strip **only** leading/trailing/punctuation-adjacent `\u200b` (46 rows) while preserving internal Khmer word-segmentation `\u200b` (57 internal-only rows), or strip **all** `\u200b` across all 103 affected rows?
