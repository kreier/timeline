# Audit & Proposed Fixes for `db/dictionary_km.csv` (Branch `6.12`)

## Applied Status (2026-12-02, branch `6.12`)

- **Updated active rows**: **265 / 539** active rows in `db/dictionary_km.csv` (`text` column only; header, 33 `deprecated` rows, and all other columns unchanged; 573 lines × 15 columns, LF line endings).
- **Confirmed conventions applied**:
  - **KM-1 (Critical, translation, numeral & punctuation fixes)**: Fixed merged/corrupted numbers (`temple2` `១៦:១` → `១ ៦:១`, `king_north4` `១៩៩១១` → `១៩៩១`, `maya_calendar` `MAMA`/`31114` → `ម៉ាយ៉ា`/`៣១១៤`), restored Deborah & Jael on `Barak` (L208), fixed `Hadad` (L301), `Cush` → `គូស` (L328), `Oxyrhynchus`/`P52`, `daniel2_1..12`, `missionary1..3`, `69weeks`/`jesus_service`/`rome2`, `Song`/`Xia`/`Yuan`, `Lachish`, stray coeng `្` on L59/L61, misused `ៈ` on L360–364, stray trailing `។`, ASCII quotes `"` → `«...»`, converted all 42 Arabic-digit rows to Khmer numerals (`០–៩`, keeping `6.12` on L2 `version`), and translated raw English/footnotes.
  - **KM-2 (Era, circa & verse markers)**: Standardized all era markers to **`មុន គ.ស.`** / **`គ.ស.`** (removing spurious `គ.` on L30, L31, L77, L145), standardized all circa markers to **`ប្រហែល`** (`ប្រហែល` / `ប្រហែលឆ្នាំ`), and localized verse markers `(v5)`..`(v31a)` → `(ខ ៥)`..`(ខ ៣១ក)` (`40b` → `៤០ខ`).
  - **KM-3 (JW Khmer NWT naming)**: Standardized Revelation to **`ការបើកបង្ហាញ`** (L74, L134, L139–141, L464), Bible title to **`គម្ពីរបរិសុទ្ធ—សេចក្ដីបកប្រែពិភពលោកថ្មី`** (L68–69), Judges to **`ពួកចៅហ្វាយ`** (L22, L368), and **`បាប៊ីឡូនដ៏ជាធំ`** (L134), plus `ព្រះយេស៊ូ` (L26) and `១ ថែស្សាឡូនិច` / `១ កូរិនថូស` (L135, L138).
  - **KM-4 (`\u200b` ZWSP policy)**: Stripped leading, trailing, and punctuation-adjacent `\u200b` while preserving internal Khmer word-segmentation `\u200b`.
  - **Verification**: 573 lines, 15 columns per row, LF (`\n`) line endings, 3/3 cuneiform parity (`gilgamesh`, `ur3`, `hammurabi`), `Barak` includes Deborah & Jael, 0 Arabic digits outside L2 (`6.12`), 0 leading/trailing/punctuation-adjacent `\u200b`, and 0 accidental untranslated English/broken era/circa/verse leftovers.

## Summary of Findings

Out of 539 active translatable rows in [dictionary_km.csv](../dictionary_km.csv) (`33` deprecated rows untouched), **0 / 539** are marked `checked=True`. Across the active rows, **258 unique active rows** contain substantive issues (excluding 26 additional rows that contain *only* internal Khmer word-segmentation `\u200b`; **284 rows** if stripping all `\u200b`):

| Issue Category | Affected Active Rows | Examples |
|---|---:|---|
| **1. Critical factual, copy-paste, dropped-content & numeral corruption** | 9 | `temple2` (L23): **`១៦:១`** ("16:1" merged from `១` + `៦:១` = 1 Kings 6:1); `king_north4` (L94): **`១៩៩១១`** (19911 instead of 1991); `maya_calendar` (L158): **`MAMA`** + **`31114`**; `Barak` (L208): **dropped Deborah & Jael**; `Hadad` (L301): copy-paste **`តេម៉ា`** (Tema); `daniel2_1` (L445): leaked `បំផ្លាញ` from L446; `daniel2_2` (L446): "fall of Jerusalem" (missing "destroys"); `oxyrhynchus` (L504) & `p52` (L505): hallucinated **`ផងដែរ។`** ("also.") for *Papyri* / *Papyrus* |
| **2. Severe Google Translate blunders** | 34 | `69weeks` (L15): active **`បានធ្វើបុណ្យជ្រមុជទឹក`** ("baptized [someone]"); `jesus_service` (L25): **`ការបម្រើព្រះយេស៊ូ`** ("serving Jesus"); `missionary1..3` (L35, L37–38): **`ដំណើរផ្សងព្រេង`** ("adventure"!); `rome2` (L41): **`ធីម៉ូថេទី២ បានសរសេរថា ប៉ុលបានប្រហារជីវិត`** ("2 Timothy wrote that Paul executed [someone]"!); `timespan_judges2` (L22): secular `ចៅក្រម` instead of `ពួកចៅហ្វាយ`; `event_division_kingdom` (L43): `ផ្នែក` ("part/section"); `buddha` (L75): `Siddhartha` → **`សត្ថាធិប្បាយ`** ("commentary"!); `affliction1` (L101): **`នៅក្នុងការចម្លង`** ("in copying"); `Timna` (L313): **`តាចា`**; `Cush` (L328): **`គុជ`** ("pearl"!); `southern-song_c` / `northern-song_c` (L509–510): **`ចម្រៀង`** ("song/music"!); `xia-dynasty2_c` (L160): **`ស៊ីស៊ី`** ("Sisi"!) |
| **3. Untranslated English/Latin, footnotes (`*_fn`), & proper names** | 62 | `BCE`/`CE` (L5–6): raw **`B.C.E.`/`C.E.`**; L51–56, L62, L64, L71–73, L85–86, L88, L92, L117–118, L127, L151–153, L166, L168, L171–174, L528, L534, L538, L540 with untranslated English/Latin terms (`Vulgate`, `Codex`, `Luther Bible`, `Seleucus... Syria`, `Wu Zhou`, `Vandals`, `Lombard`, etc.); `Korah_Gatam` (L291), `Adbeel_Mibsam` (L299), `Girgashite` (L321), `Uzal` (L343), `Diklah_Obal` (L344), `Judith` (L365) completely untranslated; `Cush_fn` (L355) has `7) ... [Cushite]: 2 Kings 19:9`; several `*_fn` rows drop demonym `ជនជាតិ` |
| **4. Era markers, `c.`/circa, verse markers, Khmer numerals & JW NWT consistency** | 113 | **42 active rows** still use Arabic digits (`0-9`) in `km` (L156–165, L170, L172–173, L176, L314, L355, L467, L471–496); 8 inconsistent BCE variants (`មុន គ.ស.`, `មុនគ.ស.`, `មុនគ.ស`, `មុនគ.`, `មុនគ`, `មុនគ។`, `មុនគ។ ស។`, `B.C.E.`); stray `គ.` on L30, L31, L145 & `AD` on L73; circa `គ.` (ambiguous with `គ.ស.`), broken `គ។`, raw `c.`, dropped `c.` (L108); raw `(v5)`–`(v31a)` & `(w20 May)`; JW NWT **`ការបើកបង្ហាញ`** vs traditional **`វិវរណៈ`** (L74, L134, L139–141, L464) and **`សេចក្ដីបកប្រែពិភពលោកថ្មី`** (L68–69) |
| **5. Grammar, stray coeng `្`, misused `ៈ`, punctuation & ZWSP (`\u200b`)** | 93 | Stray coeng `្` (`U+17D2`) attached to digits on L59 (`៣៦្`) & L61 (`១៣្`); *yukaleapintu* `ៈ` misused as colon on L360–364 instead of `៖`; 14 rows with stray trailing `។` where English has no period (including single names L232, L306, L312, L375–376); ASCII quotes `"` (L70, L106); `--` (L21); spaces in verse refs (`៩: ២៥`, `៤: ៥`, `៤៧: ៩`); **50 rows** with broken leading/trailing/punctuation-adjacent `\u200b` (out of 111 rows containing `\u200b`, 61 internal-only) |

---

## 1. Critical Factual, Copy-Paste, Dropped-Content & Numeral-Corruption Bugs

| Line | Key | English | Current `text` | Proposed Fix | Issue |
|---:|---|---|---|---|---|
| 23 | `temple2` | 479 years until the temple construction – 1 Kings 6:1 | `៤៧៩ ឆ្នាំ\u200bរហូត\u200bដល់\u200bការ\u200bសាងសង់\u200bព្រះវិហារ\u200bបរិសុទ្ធ — ពង្សាវតារក្សត្រ\u200bទី ១៦:១` | `៤៧៩ ឆ្នាំរហូតដល់ការសាងសង់វិហារ – ពង្សាវតារក្សត្រទី១ ៦:១` *(or `១ ពង្សាវតារក្សត្រ ៦:១`)* | **Merged `១` + `៦:១` into `១៦:១`** ("16:1" instead of 1 Kings 6:1!) |
| 94 | `king_north4` | Soviet Union 1945-1991 (Daniel 11:32-39, 40b, 41) | `សហភាពសូវៀត ១៩៤៥-១៩៩១១ (ដានីយ៉ែល ១១:៣២-៣៩, ៤០b, ៤១)` | `សហភាពសូវៀត ១៩៤៥-១៩៩១ (ដានីយ៉ែល ១១:៣២-៣៩, ៤០ខ, ៤១)` | **Corrupted year `១៩៩១១`** ("19911" instead of `១៩៩១`) + Latin `b` |
| 158 | `maya_calendar` | Calculated beginning of Maya calendar August 11, 3114 B.C.E. | `គណនាការចាប់ផ្តើមនៃប្រតិទិន MAMA ថ្ងៃទី 11 ខែសីហាឆ្នាំ 31114 B.C.E.` | `ការចាប់ផ្ដើមដែលបានគណនានៃប្រតិទិនម៉ាយ៉ា ថ្ងៃទី ១១ ខែសីហា ឆ្នាំ ៣១១៤ មុន គ.ស.` | **`MAMA`** instead of `ម៉ាយ៉ា` + **corrupted year `31114`** (31,114 instead of 3,114) + Arabic digits + `B.C.E.` |
| 208 | `Barak` | Barak, Deborah, Jael | `\u200bបារ៉ាក់\u200b` | `បារ៉ាក់ ដេបូរ៉ា យ៉ាអែល` | **Dropped Deborah and Jael** + leading/trailing `\u200b` (verified on `jw.org/km`: `បារ៉ាក់ ដេបូរ៉ា និងយ៉ាអែល`) |
| 301 | `Hadad` | Hadad | `តេម៉ា` | `ហាដាដ` | **Copy-paste bug** from L302 `Tema` (`តេម៉ា`); verified on `jw.org/km` (`ហាដាដ`) |
| 445 | `daniel2_1` | King Nebuchadnezzar | `ស្ដេច\u200bនេប៊ូក្នេសា\u200bបំផ្លាញ` | `ស្ដេចនេប៊ូក្នេសា` | **Leaked `បំផ្លាញ`** ("destroys") from L446 |
| 446 | `daniel2_2` | destroys Jerusalem | `ការធ្លាក់ចុះនៃយេរូសាឡិម` | `បំផ្លាញក្រុងយេរូសាឡិម` | Translated as noun "fall of Jerusalem" (also duplicated identically on L453 `Destroys Jerusalem`) |
| 504 | `oxyrhynchus` | Oxyrhynchus Papyri | `អាល់បាណាសា ផងដែរ។` | `សាស្ត្រាស្លឹករឹតអុកស៊ីរីនគូស` | **Hallucinated `ផងដែរ។`** ("also.") for *Papyri*, and `អាល់បាណាសា` (modern Al-Bahnasa) instead of Oxyrhynchus |
| 505 | `p52` | Papyrus P52 | `ផងដែរ។ P៥២` | `សាស្ត្រាស្លឹករឹត P៥២` | **Hallucinated `ផងដែរ។`** ("also.") for *Papyrus* |

*(Note: Sumerian cuneiform signs on L117 `gilgamesh` `𒇽𒆥𒄄𒀀𒀝𒂵`, L151 `ur3` `𒋀𒀕𒆠`, and L152 `hammurabi` `𒄩𒄠𒈬𒊏𒁉` match `english` byte-for-byte.)*

---

## 2. Severe Google Translate Blunders

| Line | Key | English | Current `text` | Proposed Fix | Issue |
|---:|---|---|---|---|---|
| 3 | `pdf_title` | 6,000 Years of Human History — A Timeline | `ប្រវត្តិសាស្ត្រមនុស្សជាតិ អំឡុងពេល ៦០០០ឆ្នាំ` | `ប្រវត្តិសាស្ត្រមនុស្សជាតិ ៦០០០ ឆ្នាំ — តារាងពេលវេលា` | Drops `— A Timeline` ("human history during 6000 years") |
| 4 | `pdf_subject` | Timeline of human history from 4000 B.C.E. to present | `ការកំណត់ពេលវេលារបស់មនុស្ស` | `តារាងពេលវេលានៃប្រវត្តិសាស្ត្រមនុស្សជាតិពីឆ្នាំ ៤០០០ មុន គ.ស. ដល់បច្ចុប្បន្ន` | Truncated ("human timing/scheduling") — drops `history from 4000 B.C.E. to present` |
| 15 | `69weeks` | Jesus baptized autumn 29 C.E. | `ព្រះ\u200bយេស៊ូ\u200bបាន\u200bធ្វើ\u200bបុណ្យ\u200bជ្រមុជ\u200bទឹក\u200bនៅ\u200bរដូវ\u200bស្លឹក\u200bឈើ\u200bជ្រុះ ឆ្នាំ ២៩ គ.ស.` | `ព្រះយេស៊ូបានទទួលបុណ្យជ្រមុជទឹកនៅរដូវស្លឹកឈើជ្រុះ ឆ្នាំ ២៩ គ.ស.` | **Active voice `បានធ្វើបុណ្យជ្រមុជទឹក`** ("Jesus baptized [someone]") instead of passive `បានទទួលបុណ្យជ្រមុជទឹក` (cf. L59) |
| 22 | `timespan_judges2` | Time of the judges | `ចន្លោះពេលវេលានៃចៅក្រម` | `សម័យពួកចៅហ្វាយ` | Secular courtroom **`ចៅក្រម`** ("magistrate/judge") instead of JW Khmer Bible **`ពួកចៅហ្វាយ`**; awkward `ចន្លោះពេលវេលា` ("time interval") |
| 25 | `jesus_service` | 3.5 years of Jesus’ service, executed Nisan 14, 33 C.E. | `៣.៥ ឆ្នាំ\u200bនៃ\u200bការ\u200bបម្រើ\u200bព្រះ\u200bយេស៊ូ ត្រូវ\u200bប្រហារ\u200bជីវិត\u200bថ្ងៃ\u200bទី ១៤ ខែ\u200bណែសាន ឆ្នាំ ៣៣ គ.ស.` | `កិច្ចបម្រើរបស់ព្រះយេស៊ូរយៈពេល ៣,៥ ឆ្នាំ ត្រូវបានប្រហារជីវិតនៅថ្ងៃទី ១៤ ខែណៃសាន ឆ្នាំ ៣៣ គ.ស.` | **`ការបម្រើព្រះយេស៊ូ`** = "serving Jesus" instead of `កិច្ចបម្រើរបស់ព្រះយេស៊ូ` ("Jesus' ministry") |
| 35 | `missionary1` | First Missionary Journey of Paul, c. 47-48 C.E. with Barnabas and John Mark | `ដំណើរផ្សងព្រេងដំបូងរបស់ប៉ុល គ. ៤៧–៤៨ គ.ស. ជាមួយ\u200bបាណាបាស និង\u200bយ៉ូហាន ម៉ាកុស` | `ដំណើរផ្សព្វផ្សាយសាសនាលើកទី ១ របស់ប៉ុល ប្រហែលឆ្នាំ ៤៧–៤៨ គ.ស. ជាមួយបាណាបាស និងយ៉ូហាន ម៉ាកុស` | **`ដំណើរផ្សងព្រេង`** = **"adventure"**! |
| 37 | `missionary2` | Second Missionary Journey c. 49-52 C.E. with Silas (Silvanus) | `ដំណើរផ្សងព្រេងទីពីរ គ. ៤៩-៥២ គ.ស. ជាមួយស៊ីឡាស (ស៊ីលវ៉ានុស)` | `ដំណើរផ្សព្វផ្សាយសាសនាលើកទី ២ ប្រហែលឆ្នាំ ៤៩–៥២ គ.ស. ជាមួយស៊ីឡាស (ស៊ីលវ៉ានុស)` | **`ដំណើរផ្សងព្រេង`** = **"adventure"**! |
| 38 | `missionary3` | Third Missionary Journey c. 52-56 C.E. | `ដំណើរផ្សងព្រេងទីបី គ. ៥២-៥៦ គ.ស.` | `ដំណើរផ្សព្វផ្សាយសាសនាលើកទី ៣ ប្រហែលឆ្នាំ ៥២–៥៦ គ.ស.` | **`ដំណើរផ្សងព្រេង`** = **"adventure"**! |
| 41 | `rome2` | Paul’s second imprisonment in Rome c. 65 C.E., 2 Timothy written, Paul executed | `ការជាប់គុកលើកទីពីររបស់ប៉ូលនៅទីក្រុងរ៉ូម គ. ៦៥ គ.ស. ធីម៉ូថេទី២ បានសរសេរថា ប៉ុលបានប្រហារជីវិត` | `ការជាប់គុកលើកទី ២ របស់ប៉ុលនៅក្រុងរ៉ូម ប្រហែលឆ្នាំ ៦៥ គ.ស. សំបុត្រធីម៉ូថេទី២ ត្រូវបានសរសេរ ប៉ុលត្រូវបានប្រហារជីវិត` | **Mistranslated as "2 Timothy wrote that Paul executed [someone]"**! |
| 43 | `event_division_kingdom` | Division of Israel 997 B.C.E. | `ផ្នែកនៃអ៊ីស្រាអែល ៩៩៧ មុនគ.ស` | `ការបែកបាក់នគរអ៊ីស្រាអែល ឆ្នាំ ៩៩៧ មុន គ.ស.` | **`ផ្នែក`** = "part/section" instead of `ការបែកបាក់` ("division/split", cf. L45) + truncated `មុនគ.ស` |
| 58 | `ransom` | Middle of week “sacrifice to cease” Daniel 9:27 | `ពាក់កណ្តាលសប្តាហ៍ «ការលះបង់ដើម្បីឈប់» ដានីយ៉ែល ៩:២៧` | `ពាក់កណ្ដាលសប្ដាហ៍ «ធ្វើឲ្យយញ្ញបូជាឈប់» ដានីយ៉ែល ៩:២៧` | `ការលះបង់ដើម្បីឈប់` = "giving up in order to stop" instead of "sacrifice to cease" |
| 75 | `buddha` | The Buddha – Siddhartha Gautama c. 563–c. 483 B.C.E. | `ព្រះពុទ្ធ - សត្ថាធិប្បាយ ហ្គោតាម៉ា ៥៦៣ - ៤៨៣ មុន\u200bគ.ស.` | `ព្រះពុទ្ធ – សិទ្ធត្ថ គោតម ប្រហែលឆ្នាំ ៥៦៣ – ប្រហែលឆ្នាំ ៤៨៣ មុន គ.ស.` | **`Siddhartha` mangled to `សត្ថាធិប្បាយ`** ("commentary/explanation"!) + dropped both `c.` |
| 76 | `buddha2` | Buddha alternatively c. 480-400 B.C.E. | `ព្រះពុទ្ធ\u200bជំនួស គ. ៤៨០-៤០០ មុន\u200bគ.ស.` | `ព្រះពុទ្ធ តាមការប៉ាន់ស្មានមួយទៀត ប្រហែលឆ្នាំ ៤៨០-៤០០ មុន គ.ស.` | **`ជំនួស`** = "substitute/replace Buddha" (misreading *alternatively*) |
| 83 | `affliction` | 400-year affliction (Acts 7:6) – Ishmael 1913 B.C.E. | `ការ\u200bធ្វើ\u200bបាប ៤០០ ឆ្នាំ (កិច្ចការ ៧:៦) – អ៊ីសម៉ាអែល ១៩១៣ មុន\u200bគ.ស.` | `ការធ្វើទុក្ខបុកម្នេញ ៤០០ ឆ្នាំ (កិច្ចការ ៧:៦) – អ៊ីសម៉ាអែល ឆ្នាំ ១៩១៣ មុន គ.ស.` | `ការធ្វើបាប` is ambiguous ("doing evil / mistreating") vs NWT `ការធ្វើទុក្ខបុកម្នេញ` / `ការសង្កត់សង្កិន` |
| 101 | `affliction1` | 400-year affliction | `៤០០ឆ្នាំ នៅក្នុងការចម្លង` | `ការធ្វើទុក្ខបុកម្នេញ ៤០០ ឆ្នាំ` | **`នៅក្នុងការចម្លង`** = "in copying/transcription"! |
| 129 | `gonghe` | Gonghe Regency 841-828 B.C.E. | `រាជវង្សហ្គុនហេ ៨៤១-៨២៨ មុនគ.ស` | `រាជានុសិទ្ធិគុងហឺ ឆ្នាំ ៨៤១-៨២៨ មុន គ.ស.` | Calls the Gonghe Regency a "dynasty" (`រាជវង្ស`) + truncated `មុនគ.ស` |
| 133 | `Manetho` | Manetho writes Aegyptiaca | `ម៉ាណេតូ សរសេរ អេហ្ស៊ីប` | `ម៉ាណេថូសរសេរសៀវភៅ Aegyptiaca` | "Manetho writes Egypt" — drops book title *Aegyptiaca* |
| 137 | `sheep_goat` | Earth’s inhabitants are judged, separating sheep and goats (Matthew 25:31-33) | `អ្នក\u200bនៅ\u200bលើ\u200bផែនដី\u200bនឹង\u200bត្រូវ\u200bកាត់\u200bទោស ដោយ\u200bញែក\u200bចៀម និង\u200bពពែ (ម៉ាថាយ ២៥:៣១-៣៣)` | `អ្នកនៅលើផែនដីត្រូវបានវិនិច្ឆ័យ ដោយញែកចៀម និងពពែ (ម៉ាថាយ ២៥:៣១-៣៣)` | **`កាត់ទោស`** = "condemned/sentenced" instead of JW NWT **`វិនិច្ឆ័យ`** ("judged") |
| 142 | `world_population` | World population in billions in the last 2000 years | `ចំនួនប្រជាជនពិភពលោករាប់ពាន់លានក្នុងរយៈពេល ២០០០ ឆ្នាំចុងក្រោយនេះ។` | `ចំនួនប្រជាជនពិភពលោកគិតជាពាន់លាននាក់ក្នុងរយៈពេល ២០០០ ឆ្នាំចុងក្រោយ` | Missing `គិតជា` ("in billions" as graph unit) + trailing `។` |
| 149 | `Dionysius_Exiguus` | Dionysius Exiguus, inventor of Anno Domini | `ឌីអូនីស៊ីស តិចតួច អ្នកបង្កើត អាណូ ដូមីនី` | `ឌីអូនីស៊ីស អ៊ិចស៊ីហ្គូស (Dionysius Exiguus) អ្នកបង្កើត Anno Domini` | Literally translated Latin epithet *Exiguus* as **`តិចតួច`** ("a little bit/tiny")! |
| 159 | `xia-dynasty2` | c. 2070 – c. 1600 B.C.E.; era first alluded to during the Western Zhou period | `គ។ 2070 - គ។ 1600 មុនគ។ ស។ សម័យដំបូងត្រូវបានសំដៅក្នុងកំឡុងពេលចូវខាងលិច` | `ប្រហែល ២០៧០ – ប្រហែល ១៦០០ មុន គ.ស.; សម័យកាលនេះត្រូវបានលើកឡើងដំបូងក្នុងសម័យចូវខាងលិច` | "first era referred to" instead of "era first alluded to"; broken `គ។`, `មុនគ។ ស។`, Arabic digits |
| 160 | `xia-dynasty2_c` | Xia dynasty in China | `រាជវង្សស៊ីស៊ីនៅប្រទេសចិន` | `រាជវង្សសៀនៅប្រទេសចិន` | **`ស៊ីស៊ី`** ("Sisi"!) instead of **`សៀ`** (cf. L511 `សៀខាងលិច`) |
| 176 | `black_death` | Black Death 1346-1353 | `ការស្លាប់ខ្មៅ 1346-1353` | `មរណភាពខ្មៅ ១៣៤៦-១៣៥៣` | Literal `ការស្លាប់ខ្មៅ` + Arabic digits |
| 180 | `timeline_created` | This timeline was created in 2023, the hottest year in human history and the last 125,000 years | `ចន្លោះពេលវេលានេះត្រូវបានបង្កើតឡើងក្នុងឆ្នាំ២០២៣ ដែលជាឆ្នាំដែលមានអាកាសធាតុក្តៅបំផុតក្នុងប្រវត្តិសាស្ត្រមនុស្សជាតិ តាំងពី១២៥ ០០០ឆ្នាំមុន` | `តារាងពេលវេលានេះត្រូវបានបង្កើតឡើងក្នុងឆ្នាំ ២០២៣ ដែលជាឆ្នាំក្ដៅបំផុតក្នុងប្រវត្តិសាស្ត្រមនុស្សជាតិ និងក្នុងរយៈពេល ១២៥ ០០០ ឆ្នាំចុងក្រោយ` | Changed "and the last 125,000 years" to "since 125,000 years ago" |
| 270 | `Milcah1` | Uz, Buz, Kemuel, | `គឺ\u200bអ៊ូ\u200b, ប៊ូស, \u200bកេមូអែល,` | `អ៊ូស, ប៊ូស, កេមូអែល,` | Inserted stray **`គឺ`** ("that is") + dropped `-s` from `Uz` (`អ៊ូ` → `អ៊ូស`) + ZWSP/comma spacing |
| 313 | `Timna` | Timna | `តាចា` | `ធីមណា` | Garbled **`តាចា`** ("Tacha"!) instead of `ធីមណា` (verified on `jw.org/km`) |
| 328 | `Cush` | Cush | `គុជ` | `គូស` | **`គុជ`** means **"pearl"**! Official JW Khmer NWT (Genesis 10:6; 1 Chr 1:8) uses **`គូស`** |
| 447 | `daniel2_3` | Conquers Babylon | `ការត្រួតត្រានៃបាប៉ីឡូន` | `ដណ្ដើមយកក្រុងបាប៊ីឡូន` | Noun "rule of Babylon" instead of verb phrase "Conquers Babylon" (also inconsistent `បាប៉ីឡូន` vs L440 `បាប៊ីឡូន`) |
| 451 | `daniel2_7` | conquers Persia | `ការត្រួតត្រានៃពើស៉ី` | `ដណ្ដើមយកពើស៊ី` | Noun "rule of Persia" instead of "conquers Persia" |
| 453 | `daniel2_9` | Destroys Jerusalem | `ការធ្លាក់ចុះនៃយេរូសាឡិម` | `បំផ្លាញក្រុងយេរូសាឡិម` | Same noun mistranslation as L446 |
| 456 | `daniel2_12` | comes into being | `ចាប់ផ្តើមកាន់កាប់` | `ចាប់ផ្ដើមកើតឡើង` *(or `កើតឡើង`)* | **`កាន់កាប់`** = "starts to occupy/possess" instead of "comes into being" |
| 508 | `yuan-dynasty_c` | Yuan | `យន់` | `យ័ន` *(or `រាជវង្សយ័ន`)* | `យន់` is non-standard/ambiguous for the Yuan dynasty (`យ័ន`) |
| 509 | `southern-song_c` | Southern Song | `ចម្រៀងភាគខាងត្បូង` | `សុងខាងត្បូង` | **`ចម្រៀង`** = **"song / music"**! |
| 510 | `northern-song_c` | Northern Song | `ចម្រៀងខាងជើង` | `សុងខាងជើង` | **`ចម្រៀង`** = **"song / music"**! |

---

## 3. Untranslated English/Latin, Footnotes (`*_fn`) & Proper Names

### A. Standalone Entries, Historical Terms & Genealogies

| Line | Key | English | Current `text` | Proposed Fix | Issue |
|---:|---|---|---|---|---|
| 5 | `BCE` | B.C.E. | `B.C.E.` | `មុន គ.ស.` | Untranslated English! (`kman` already has `មុន\u200bគ.ស.`) |
| 6 | `CE` | C.E. | `C.E.` | `គ.ស.` | Untranslated English! (`kman` already has `គ.ស.`) |
| 51 | `vulgate` | Vulgate completed by Jerome (Latin translation of the Bible) c. 405 C.E. | `Vulgate បានបញ្ចប់ដោយ Jerome (ការបកប្រែជាឡាតាំងនៃព្រះគម្ពីរ) គ. ៤០៥ គ.ស.` | `គម្ពីរ Vulgate បញ្ចប់ដោយ Jerome (ការបកប្រែព្រះគម្ពីរជាភាសាឡាតាំង) ប្រហែល ៤០៥ គ.ស.` | Bare `Vulgate` without classifier + `គ.` → `ប្រហែល` |
| 52 | `gutenberg` | Gutenberg Bible printed 1455 | `សៀវភៅ Gutenberg បោះពុម្ពឆ្នាំ ១៤៥៥` | `ព្រះគម្ពីរ Gutenberg បោះពុម្ពឆ្នាំ ១៤៥៥` | `សៀវភៅ` ("book") instead of `ព្រះគម្ពីរ` ("Bible") |
| 53 | `erasmus` | Greek text of Christian Greek Scriptures published by Desiderius Erasmus of Rotterdam 1516 | `អត្ថបទជាភាសាក្រិចនៃបទគម្ពីរភាសាក្រិចរបស់គ្រិស្តបរិស័ទ បោះពុម្ពដោយ Desiderius Erasmus នៃទីក្រុង Rotterdam ឆ្នាំ ១៥១៦` | `អត្ថបទភាសាក្រិកនៃបទគម្ពីរគ្រិស្តសាសនាជាភាសាក្រិក បោះពុម្ពដោយ Desiderius Erasmus នៃក្រុង Rotterdam ឆ្នាំ ១៥១៦` | Awkward `របស់គ្រិស្តបរិស័ទ`; optional transliteration of `Desiderius Erasmus` / `Rotterdam` |
| 54–56 | `luther`, `tyndale`, `king_james` | Luther Bible / Tyndale / King James Bible | `... Luther Bible ...` / `... Tyndale ...` / `King James Bible ១៦១១` | `ការបកប្រែព្រះគម្ពីរ Luther ...` / `... ព្រះគម្ពីរ King James ១៦១១` | Untranslated `Bible` in L54 & L56 (L55 already uses `ព្រះគម្ពីរ`) |
| 62, 64, 71–73 | `tischendorf`, `septuagint`, `codex_*` | Codex Sinaiticus / Vaticanus / Leningrad Codex / Septuagint LXX | `Codex Sinaiticus បានសរសេរ`, `Septuagint LXX បកប្រែ`, `Leningrad Codex បានសរសេរនៅក្នុង Cairo AD ១០០៨` | `សាស្ត្រាស្លឹករឹត Codex Sinaiticus ត្រូវបានសរសេរ`, `គម្ពីរ Septuagint (LXX) ត្រូវបានបកប្រែ`, `សាស្ត្រាស្លឹករឹត Leningrad Codex ត្រូវបានសរសេរនៅក្រុងគែរ ឆ្នាំ ១០០៨ គ.ស.` | Active instead of passive (`បានសរសេរ`/`បកប្រែ`); untranslated `Cairo`, `AD` on L73; missing classifier `សាស្ត្រាស្លឹករឹត`/`គម្ពីរ` |
| 68 | `new_world_translation1` | ... Manchester, England ... | `... ក្រុង Manchester ...` | `... ក្រុងម៉ាន់ឆេស្ទើរ ...` *(or keep `Manchester`)* | Optional Khmer transliteration |
| 85 | `persia` | Cyrus the Great, Cambyses II, Darius I ... | `ស៊ីរូសដ៏អស្ចារ្យ, ខេមប៊ីស៊ូសII, ដាយរូស I ៤៩០ មុន\u200bគ.ស., សេកសេស I ៤៨០ មុន\u200bគ.ស. ...` | `ស៊ីរូសមហារាជ, កាំប៊ីសេសទី ២, ដារីយូសទី ១ ៤៩០ មុន គ.ស., ស៊ើកស៊ីសទី ១ ៤៨០ មុន គ.ស. (ស្វាមីរបស់អេសធើរ, ដានីយ៉ែល ១១:២)` | Missing space `ខេមប៊ីស៊ូសII`; Roman `I`/`II` mixed in `km` |
| 86 | `king_north` | Seleucus I Nicator (v5) Syria to Antiochus III (v10)... | `Seleucus I Nicator (v៥) Syria ទៅ Antiochus III (v១០) និង Seleucus IV (v១៨, ១៩) ចុះទៅ Octavian (v២០) និង Tiberius (v២១-២៤)` | `សេលូគូសទី ១ នីកាទ័រ (ខ ៥) ស៊ីរី ដល់ អាន់ទីយ៉ូគូសទី ៣ (ខ ១០) និង សេលូគូសទី ៤ (ខ ១៨, ១៩) រហូតដល់ អុកតាវៀន (ខ ២០) និង ទីបេរីយូស (ខ ២១-២៤)` | All proper names + `Syria` left in English + `(v...)` |
| 88 | `king_south` | Ptolemy I, II, III, IV (v11, 12), V (v15, 16) to the Battle of Actium 31 B.C.E. | `Ptolemy I, II, III, IV (v១១, ១២), V (v១៥, ១៦) ទៅកាន់សមរភូមិ Actium ៣១ មុន\u200bគ.ស.` | `តូលេមីទី ១, ទី ២, ទី ៣, ទី ៤ (ខ ១១, ១២), ទី ៥ (ខ ១៥, ១៦) រហូតដល់សមរភូមិអាក់ទីយ៉ូម ៣១ មុន គ.ស.` | English `Ptolemy I..V`, `Actium`, `(v...)`; `ទៅកាន់` ("going to") → `រហូតដល់` ("until/down to") |
| 92 | `king_north2` | Germany with Emperor William I ... | `ប្រទេសអាល្លឺម៉ង់ជាមួយអធិរាជ William ១ ...` | `អាល្លឺម៉ង់ ជាមួយអធិរាជវីល្លៀមទី ១ ...` | Untranslated `William` + `១` missing `ទី` |
| 114 | `lachish_letters` | Lachish letters c. 590 B.C.E. | `អក្សរឡាចស៊ីស គ. ៥៩០ មុនគ.ស.` | `សំបុត្រឡាគីស ប្រហែល ៥៩០ មុន គ.ស.` | **`អក្សរ`** = "alphabet letters/characters" instead of `សំបុត្រ` ("letters"); bad transliteration `ឡាចស៊ីស` vs NWT `ឡាគីស` |
| 115 | `lachish_reliefs` | Lachish reliefs c. 681 B.C.E. | `ការធូរស្បើយ ក្រុងឡាគីស គ. ៦៨១ មុនគ.ស.` | `ចម្លាក់លៀនក្រុងឡាគីស ប្រហែល ៦៨១ មុន គ.ស.` | **`ការធូរស្បើយ`** = "pain/stress relief" instead of `ចម្លាក់លៀន` ("bas-relief carvings")! |
| 117 | `gilgamesh` | Gilgamesh and Aga 𒇽𒆥𒄄𒀀𒀝𒂵 | `Gilgamesh and Aga 𒇽𒆥𒄄𒀀𒀝𒂵` | `ហ្គីលហ្គាម៉េស និងអាហ្គា 𒇽𒆥𒄄𒀀𒀝𒂵` | Untranslated `Gilgamesh and Aga` |
| 127 | `wu-zhou` | 690-705 Wu Zhou | `៦៩០-៧០៥ Wu Zhou` | `៦៩០-៧០៥ វូចូវ` *(or `អ៊ូចូវ`)* | Untranslated `Wu Zhou` |
| 151 | `ur3` | Ur III Dynasty 𒋀𒀕𒆠 | `Ur III dynasty 𒋀𒀕𒆠` | `រាជវង្សអ៊ើរទី ៣ 𒋀𒀕𒆠` | Untranslated `Ur III dynasty` |
| 152 | `hammurabi` | Hammurabi 𒄩𒄠𒈬𒊏𒁉 | `Hammurabi 𒄩𒄠𒈬𒊏𒁉` | `ហាំមូរ៉ាប៊ី 𒄩𒄠𒈬𒊏𒁉` | Untranslated `Hammurabi` |
| 153 | `Al-Khwarizmi` | al-Khwarizmi writes Al-Jabr (Algebra) | `អាល់-ឃវ៉ារីសមី សរសេរ Al-Jabr (ពិជគណិត)` | `អាល់-ឃវ៉ារីសមី សរសេរសៀវភៅ អាល់-ចាប្រ៍ (ពិជគណិត)` | Optional transliteration of `Al-Jabr` |
| 166, 171 | `argenteus`, `aleppo_codex` | Codex Argenteus / Aleppo Codex | `Codex Argenteus គ. ៥០៥`, `អាឡិបប៉ូ Codex គ. ៩២០` | `សាស្ត្រាស្លឹករឹត Codex Argenteus ប្រហែល ៥០៥`, `សាស្ត្រាស្លឹករឹតអាឡិបប៉ូ ប្រហែល ៩២០` | Untranslated `Codex` + `គ.` |
| 168, 172–174 | `edo_c`, `vandals`, `francia`, `francia_c` | Edo / Vandals and Alans / Merovingian... Carolingian / Franks | `សម័យ Edo...`, `ព្រះរាជាណាចក្រ Vandals និង Alans 435 - 534`, `គ. 481/509 – 843 Merovingian... Carolingian`, `ព្រះរាជាណាចក្រ Franks` | `សម័យអេដូនៅជប៉ុន`, `អាណាចក្រវ៉ាន់ដាល់ និងអាឡាន់ ៤៣៥–៥៣៤`, `ប្រហែល ៤៨១/៥០៩–៨៤៣ មេរ៉ូវីងហ្គៀន រហូតដល់ ៧៥១ បន្ទាប់មកការ៉ូឡាំងហ្គៀន`, `អាណាចក្រហ្វ្រង់` | Untranslated English tribe/era names + Arabic digits |
| 185 | `Mahalalel` | Mahalalel (Mahalaleel) | `ម៉ាហាលាល\u200b` | `ម៉ាហាឡាលែល` | Truncated spelling; `jw.org/km` uses **`ម៉ាហាឡាលែល`** |
| 291 | `Korah_Gatam` | Korah, Gatam | `Korah, Gatam` | `កូរ៉ា, កាថាំ` | Untranslated English! (L290 already has `កូរ៉ា`) |
| 299 | `Adbeel_Mibsam` | Adbeel, Mibsam | `Adbeel, Mibsam` | `អាដបេអែល, មីបសាំ` | Untranslated English! |
| 321 | `Girgashite` | Girgashite | `Girgashite` | `កឺកាស៊ី` *(or `គើកាស៊ី`)* | Untranslated English! `jw.org/km` (1 Chr 1:14) uses `កឺកាស៊ី` |
| 343 | `Uzal` | Uzal | `Uzal` | `អ៊ូសាល់` | Untranslated English! |
| 344 | `Diklah_Obal` | Diklah, Obal | `Diklah, Obal` | `ឌីកឡា, អូបាល់` | Untranslated English! |
| 528, 534, 538, 540 | `inca_empire_c`, `wulfila`, `seljuk_empire_c`, `lombard_c` | Inca Empire / Wulfila Bible / Seljuk Empire / Lombard Kingdom | `អាណាចក្រ Inca`, `ព្រះគម្ពីរ Wulfila`, `អាណាចក្រ Seljuk`, `ព្រះរាជាណាចក្រ Lombard` | `ចក្រភពអ៊ីនកា`, `ព្រះគម្ពីរវូលហ្វីឡា`, `ចក្រភពសេលជុក`, `ព្រះរាជាណាចក្រឡុមបាដ` | Untranslated `Inca`, `Wulfila`, `Seljuk`, `Lombard` |

### B. Footnotes Cluster (L349–L369)

Several footnotes omit `ជនជាតិ` ("people/nation of" for `-ites`/`-ians`), use *yukaleapintu* `ៈ` instead of Khmer colon `៖` (L360–364), or leave English untranslated (L355, L365):

| Line | Key | Current `text` | Proposed Fix | Issues |
|---:|---|---|---|---|
| 349 | `Ham_fn` | `១) ជនជាតិអេស៊ីប៖ ទំនុកតម្កើង ១០៥:២៣` | *(OK; optional consistency with L314)* | — |
| 350 | `Canaan_fn` | `២) ជន\u200bជាតិ\u200bកាណាន៖ យ៉ូស្វេ ១៣:៣` | `២) ជនជាតិកាណាន៖ យ៉ូស្វេ ១៣:៣` | Internal `\u200b` (see Q4) |
| 351 | `Aram_fn` | `៣) ជន\u200bជាតិ\u200bអារ៉ាម៖ ហូសេ ១២:១២` | `៣) ជនជាតិអារ៉ាម៖ ហូសេ ១២:១២` | Internal `\u200b` |
| 352 | `Elam_fn` | `៤) អេឡាម៖ អែសរ៉ា ៤:៩` | `៤) ជនជាតិអេឡាម៖ អែសរ៉ា ៤:៩` | Missing `ជនជាតិ` ("Elamites") |
| 353 | `Asshur_fn` | `៥) អាសស៊ើរ៖ អេសេគាល ២៧:២៣` | `៥) ជនជាតិអាសស៊ើរ៖ អេសេគាល ២៧:២៣` | Missing `ជនជាតិ` ("Assyrians") |
| 354 | `Casluh_fn` | `៦) ភីលីស្ទីន៖ ១ របាក្សត្រ ១:១២` | `៦) ជនជាតិភីលីស្ទីន៖ ១ របាក្សត្រ ១:១២` *(or NWT `ប្រវត្តិហេតុទី១`)* | Missing `ជនជាតិ`; note `របាក្សត្រ` vs NWT `ប្រវត្តិហេតុ` |
| 355 | `Cush_fn` | `7) អេត្យូពី [Cushite]: 2 Kings 19:9` | `៧) ជនជាតិអេត្យូពី [គូស]៖ ពង្សាវតារក្សត្រទី២ ១៩:៩` | **Arabic `7)`, untranslated `[Cushite]` & `2 Kings 19:9`, ASCII `:`** |
| 356 | `Edom_fn` | `៨) ជន\u200bជាតិ\u200bអេដុម៖ ជនគណនា ២០:១៤\u200b-\u200b១៧` | `៨) ជនជាតិអេដុម៖ ជនគណនា ២០:១៤-១៧` | `\u200b` flanking hyphen |
| 357 | `Moab_fn` | `៩) ជន\u200bជាតិ\u200bម៉ូអាប់៖ ចោទិយកថា ២៣:៣, ៤` | `៩) ជនជាតិម៉ូអាប់៖ ចោទិយកថា ២៣:៣, ៤` | Internal `\u200b` |
| 358 | `Ammon_fn` | `១០) អាំម៉ូន៖ យ៉ូស្វេ ១២:២` | `១០) ជនជាតិអាំម៉ូន៖ យ៉ូស្វេ ១២:២` | Missing `ជនជាតិ` |
| 359 | `Midian_fn` | `១១) សាសន៍\u200bម៉ាឌាន៖ ជនគណនា ៣១:២, ៣` | `១១) សាសន៍ម៉ាឌាន៖ ជនគណនា ៣១:២, ៣` | `សាសន៍` vs `ជនជាតិ` consistency |
| 360 | `Amalek_fn` | `១២) ជន\u200bជាតិ\u200bអាម៉ាលេកៈ ១សាំយូអែល ១៥:២` | `១២) ជនជាតិអាម៉ាលេក៖ ១ សាំយូអែល ១៥:២` | **Misused `ៈ` (*yukaleapintu*) instead of `៖`** |
| 361 | `Teman_fn` | `១៣) ពួក\u200bថេម៉ានៈ យ៉ូប ៤២:៧` | `១៣) ជនជាតិថេម៉ាន៖ យ៉ូប ៤២:៧` | **Misused `ៈ` instead of `៖`** |
| 362 | `Sidon_fn` | `១៤) ស៊ីដូនៈ សាការី ៩:២` | `១៤) ជនជាតិស៊ីដូន៖ សាការី ៩:២` | **Misused `ៈ` instead of `៖`** + missing `ជនជាតិ` |
| 363 | `Heth_fn` | `១៥) ជន\u200bជាតិ\u200bហេតៈ លោកុប្បត្តិ ១៥:២០` | `១៥) ជនជាតិហេត៖ លោកុប្បត្តិ ១៥:២០` | **Misused `ៈ` instead of `៖`** |
| 364 | `Jebusite_fn` | `១៦) យេប៊ូសៈ យ៉ូស្វេ ១៥:៦៣` | `១៦) ជនជាតិយេប៊ូស៖ យ៉ូស្វេ ១៥:៦៣` | **Misused `ៈ` instead of `៖`** + missing `ជនជាតិ` |
| 365 | `Judith` | `Judith?` | `យូឌីត?` *(or `យូឌីថ?`)* | Untranslated English! |
| 366 | `Lud_fn` | `១៧) លីឌាន៖ ១ របាក្សត្រ ១:១៧` | `១៧) ជនជាតិលីឌា៖ ១ របាក្សត្រ ១:១៧` | English `-an` suffix `លីឌាន`, missing `ជនជាតិ` |
| 367 | `Ishmael_fn` | `១៨) អ៊ីសម៉ាអែល៖ លោកុប្បត្តិ ៣៧:២៧` | `១៨) ជនជាតិអ៊ីសម៉ាអែល៖ លោកុប្បត្តិ ៣៧:២៧` | Missing `ជនជាតិ` |
| 368 | `Amorite_fn` | `១៩) អាម៉ូរី៖ ចៅហ្វាយ ៦:១០` | `១៩) ជនជាតិអាម៉ូរី៖ ពួកចៅហ្វាយ ៦:១០` | Missing `ជនជាតិ` + missing `ពួក` in `ពួកចៅហ្វាយ` |
| 369 | `Hivite_fn` | `២០) សាសន៍\u200bហ៊ីវី [គីបៀន]៖ យ៉ូស្វេ ៩:៣, ៧` | `២០) ជនជាតិហេវី [គីបៀន]៖ យ៉ូស្វេ ៩:៣, ៧` | `ហេវី` matches `jw.org/km` (1 Chr 1:15) |

---

## 4. Era Markers, `c.` / Circa, Verse Markers, Khmer Numerals & JW NWT Consistency

### A. Numeral System Parity (42 Active Rows with Arabic Digits in `km`)
`dictionary_km.csv` uses Khmer numerals (`០១២៣៤៥៦៧៨៩`), and `6000.py` prints CSV strings verbatim without converting embedded digits. **42 active rows** still contain Arabic numerals (`0–9`, excluding L2 `6.12`):
- **L156–L165, L170, L172–L173, L176** (14 rows): e.g., `75` → `៧៥`, `430... 12:41... 3:17` → `៤៣០... ១២:៤១... ៣:១៧`, `2070 - 1600` → `២០៧០–១៦០០`, `1728... 45:11; 47:9` → `១៧២៨... ៤៥:១១; ៤៧:៩`, `1861-1865` → `១៨៦១-១៨៦៥`, `435-534` → `៤៣៥-៥៣៤`, `481/509 – 843... 751` → `៤៨១/៥០៩–៨៤៣... ៧៥១`, `1346-1353` → `១៣៤៦-១៣៥៣`.
- **L314** (`life-expectancy2`): `(ទំនុកដំកើង 90:10)` → `(ទំនុកតម្កើង ៩០:១០)`.
- **L355** (`Cush_fn`): `7) ... 2 Kings 19:9` → `៧) ... ១៩:៩`.
- **L467** (`430years`): `ឆ្នាំ 1943 - 1513 B.C.E.` → `១៩៤៣ – ១៥១៣ មុន គ.ស.`.
- **L471–L496** (26 pure year-range rows: `804 – 1431` through `1868 – 1912`) → convert all 26 ranges to Khmer numerals (`៨០៤ – ១៤៣១` through `១៨៦៨ – ១៩១២`), matching L126 (`៦១៨-៦៩០, ៧០៥-៩០៧`).

### B. Era Markers (`មុន គ.ស.` / `គ.ស.`)
Standard JW Khmer usage on `jw.org/km` uses **`មុន គ.ស.`** (or unspaced `មុនគ.ស.`) and **`គ.ស.`**. Currently `km` mixes 8 broken/inconsistent forms:
- **Raw English**: L5 (`B.C.E.`), L6 (`C.E.`), L158 (`B.C.E.`), L161 (`b.c.e.`), L162 (`B.C.E.`), L467 (`B.C.E.`).
- **Secular `AD`**: L73 (`Cairo AD ១០០៨` → `១០០៨ គ.ស.`).
- **Truncated / malformed BCE**: `មុនគ។` (L14), `មុនគ។ ស។` (L159), `មុនគ.` (L20, L45, L105), `មុនគ` (L107, L109–111, L113, L122), `មុនគ.ស` missing period (L43, L106, L120–121, L123, L129–130, L466), `នៃគ.ស.` (L48), `គ.ស` missing period (L123–125, L468–470).
- **Spurious `គ.` added where English has NO era marker**: L30 (`១៩១៤-១៩១៨ គ.`), L31 (`១៩៣៩-១៩៤៥ គ.`), L145 (`១២០៦ - ១២៩៤ គ.`), L77 (`លោក ម៉ូហាំម៉ាត់ គ. ៥៧០-៦៣២ គ.ស.`).

### C. Circa (`c.`) & Verse Markers (`(v5)`)
- **Circa**: `km` uses **`គ.`** (ambiguous with `គ.ស.` — L35–41, L51, L76–77, L106, L109–112, L114–116, L120–121, L148, L166, L171, L173), Khmer khan **`គ។`** (L108, L159), raw **`c.`** (L78 `c.៥៥១-c.៤៧៩`), dropped first `c.` (L75, L108), and **`ប្រហែល`** (L130). → Recommend standardizing all circa markers to **`ប្រហែល`** (used on `jw.org/km`) or compact **`ប្រ.`** (see Q2).
- **Verse markers & Watchtower ref**: L86, L88, L92 keep raw English `(v៥)`, `(v១០)`, `(v១១, ១២)`, `(v១៨, ១៩)`, `(v២៨)`, `(v៣០b)`, `(v៣១a)` → **`(ខ ៥)`**, **`(ខ ១០)`**, **`(ខ ១១, ១២)`**, **`(ខ ៣០ខ)`**, **`(ខ ៣១ក)`**; L94 `៤០b` → `៤០ខ`; L95 `(w២០ ឧសភា)` (kept as citation code, or note `w20` Arabic).

### D. JW Khmer NWT Consistency (Verified on `jw.org/km`)
- **`ការបើកបង្ហាញ` vs. `វិវរណៈ` (Revelation)**: Official JW Khmer *សេចក្ដីបកប្រែពិភពលោកថ្មី* titles Revelation **`ការបើកបង្ហាញ`** (`jw.org/km/បណ្ណាល័យ/គម្ពីរ/គម្ពីរតាមអ៊ីនធឺណិត/ការបើកបង្ហាញ/១/`), whereas traditional Khmer Bibles use **`វិវរណៈ`** (currently L74, L134, L139, L140, L141, L464). → See Q3.
- **Bible title (L68–69)**: Official JW Khmer title is **`គម្ពីរបរិសុទ្ធ—សេចក្ដីបកប្រែពិភពលោកថ្មី`** (currently `ការបកប្រែពិភពលោកថ្មីនៃបទគម្ពីរបរិសុទ្ធ`).
- **Key NWT phrasings verified on `jw.org/km`**:
  - L26 `jesus_life`: `ព្រះយេស៊ូវ` → **`ព្រះយេស៊ូ`** (matching L15, L25, L57).
  - L132 `Angloamerica2`: `ជើងដែកលាយនឹងដីឥដ្ឋ` → **`ប្រអប់ជើងធ្វើពីដែកលាយដីឥដ្ឋ`** (NWT Daniel 2:33) + add `មហាអំណាចពិភពលោក`.
  - L134 `destruction_babylon`: `បាប៊ីឡូនដ៏អស្ចារ្យ` → **`បាប៊ីឡូនដ៏ជាធំ`** (JW NWT).
  - L135 `peace_security`: `“សន្តិភាព និងសន្តិសុខ!” (ថែស្សាឡូនីចទី១ ៥:៣...)` → **`«មានសន្តិភាពនិងសន្តិសុខហើយ!» (១ ថែស្សាឡូនិច ៥:៣...)`** (NWT 1 Thess 5:3).
  - L136 `gog_of_magog`: `កុក` → **`កូកនៃស្រុកម៉ាកូក`** (`jw.org/km` uses `កូក` / `កុក`).
  - L138 `anointed`: `ថែស្សាឡូនីចទី១` → **`១ ថែស្សាឡូនិច`** (and `១ កូរិនថូស` for consistency).
  - L179 `tribulation`: `ទុក្ខវេទនាជាខ្លាំង` (matches `jw.org/km`).

---

## 5. Grammar, Stray Coeng `្`, Misused `ៈ`, Punctuation & ZWSP (`\u200b`) Cleanup

1. **Stray Khmer Coeng `្` (`U+17D2`) attached to digits (2 rows)**:
   - L59 `cornelius`: `៣៦្ គ.ស.` → `៣៦ គ.ស.`
   - L61 `declaration_independence`: `១៣្ នៅអាមេរិក` → `១៣ នៅអាមេរិក`
2. **Stray Khmer Khan `។` where English has no period (14 rows)**:
   - Single proper names: L232 `ក្លូឌាស។` → `ក្លូឌីយូស`, L306 `\u200bកេទូរ៉ា។` → `កេទូរ៉ា`, L312 `\u200bស៊ូអាក។` → `ស៊ូអា`, L375 `ចាបាល។` → `ចាបាល` (`យ៉ាបាល់`), L376 `ជូបល។` → `ជូបល` (`យូបាល់`).
   - Short labels/prose: L13 (`១២០ ឆ្នាំ។`), L20 (`៤០ ឆ្នាំ។`), L33 (`១១០ ឆ្នាំ។`), L34 (`ជាង ៨៥ ឆ្នាំ។`), L68, L69, L132, L142, L504.
3. **Punctuation & spacing cleanup**:
   - Double hyphen `--` on L21 (`៣៥៦ឆ្នាំ` missing space too) → `– ៣៥៦ ឆ្នាំ`.
   - ASCII straight quotes `"` on L70 (`"សង្គ្រាមត្រជាក់"`) and L106 (`"ប្រវត្តិសាស្ត្រ"`) → Khmer guillemets `«...»`; remove extra spaces inside guillemets on L74 (`« វិវរណៈ »` → `«វិវរណៈ»`).
   - Stray spaces in verse refs: L24 (`៩: ២៥` → `៩:២៥`), L45 (`៤: ៥` → `៤:៥`), L162 (`47: 9` → `៤៧:៩`).
   - Minor spelling/spacing: L19 `age_kings` (`វស្សា` — intentional royal honorific paired with L50 `បានឡើងសោយរាជ្យនៅព្រះជន្ម`, keep!), L97 (`ថ្ងៃចុងក្រោយ` → `គ្រាចុងក្រោយ`), L144 (missing verb in second clause), L150 (`អ៊ូម៉ាយ៉ាត` → `អ៊ូម៉ាយ៉ាដ`), L230 (`អូគូស` → `អូហ្គូស្តូស`), L231 (`ទីប៊ែរ` → `ទីបេរីយូស`), L245 (`បេនអាំមី` → `បេន-អាំមី`), L254 (`ស៊ីម្មាន` → `ស៊ីម៉ូន`/`ស៊ីម្មាន`), L441 (`មេឌីពើស៊ី` → `មេឌី-ពើស៊ី`), L444 (`អង់គ្លេសអាម៉េរិក` → `អង់គ្លេស-អាមេរិក`), L455 (`អាម៉េរិច` → `មហាអំណាចពិភពលោកអង់គ្លេស-អាមេរិក`), L515 (`រាជវង្ស ស៊ាង` → `រាជវង្សសាង`), L525 (`ចក្រភព ប៊ីហ្សីនទីន` → `ចក្រភពប៊ីហ្សង់ទីន`), L529 (`ចក្រភព ហ្គូតា` → `ចក្រភពហ្គុបតា`).
4. **Zero-Width Space (`\u200b`) audit (111 active rows total)**:
   - **50 rows with clearly broken leading, trailing, or punctuation-adjacent `\u200b`** (e.g., L65 `«\u200bប៉ម`, L104 `\u200bម៉ូអាប់`, L134 `១៥\u200b-\u200b១៨`, L141 `៣៧:៩\u200b-\u200b១១`, L181 `អាដាម\u200b`, L208 `\u200bបារ៉ាក់\u200b`, L245 `\u200bបេនអាំមី (\u200bអាំម៉ូន)`, L260 `\u200bអេសាវ\u200b/`, L270 `គឺ\u200bអ៊ូ\u200b, ប៊ូស, \u200bកេមូអែល,`, L356 `២០:១៤\u200b-\u200b១៧`, L381 `(\u200bអាប៊ីយ៉ាម\u200b)`, L389 `(\u200bអាសារៀ\u200b)`, L396 `(\u200bម្នាក់\u200bឯង\u200b)`, L402 `(\u200bម្នាក់\u200bឯង\u200b)`, L435 `៣៦\u200b-\u200b៣៨`, L439 `៤១\u200b-\u200b៤៣`, L448 `ទៅ\u200b`, L450 `ក្លា\u200b`, plus L185, L191, L194, L209–211, L215–216, L229, L249–253, L258–259, L265, L267, L269, L276, L278, L283–284, L289–290, L292–293, L296–297, L305–306, L312). These must always be stripped.
   - **61 rows with internal-only `\u200b`** between Khmer words (26 of which have no other issue: L29, L42, L46–47, L57, L66–67, L80, L82, L96, L103, L386, L395, L401, L403, L449, L452, L454, L457–463, L507). Because `python/6000.py` draws labels with single-line `pdf.cell(...)` rather than `multi_cell`, internal `\u200b` is not required for PDF line-wrapping—though keeping internal `\u200b` is standard Khmer word-segmentation practice (see Q4).

---

## 6. Questions Before Applying Changes

- **KM-1**: Apply all unambiguous fixes in Sections 1–3 & 5 (fixing `១៦:១` → `១ ៦:១` on L23, `១៩៩១១` → `១៩៩១` on L94, `MAMA`/`31114` on L158, restoring Deborah & Jael on L208, `Hadad` → `ហាដាដ` on L301, `Cush` → `គូស` on L328, `Oxyrhynchus`/`P52`, `daniel2_1..12`, `missionary1..3`, `69weeks`/`jesus_service`/`rome2`, `Song`/`Xia`, `Lachish`, stray coeng `្` on L59/L61, misused `ៈ` on L360–364, converting all 42 Arabic-digit rows to Khmer numerals, and translating raw English/footnotes)?
- **KM-2**: **Era, circa & verse markers**: Standardize all era markers (`B.C.E.`, `C.E.`, `AD`, `នៃគ.ស.`, truncated `មុនគ`/`មុនគ.`/`មុនគ.ស`/`គ.ស`, broken `មុនគ។`, stray `គ.`) to **`មុន គ.ស.`** / **`គ.ស.`** (or unspaced `មុនគ.ស.` / `គ.ស.`), standardize circa (`គ.`, `គ។`, `c.`, `ប្រហែល`) to **`ប្រហែល`** (or compact **`ប្រ.`**), and localize `(v5)` → **`(ខ ៥)`**?
- **KM-3**: **JW Khmer NWT naming**: Standardize Revelation from traditional **`វិវរណៈ`** (L74, L134, L139–141, L464) to official JW Khmer NWT **`ការបើកបង្ហាញ`** (verified on `jw.org/km`), and standardize **`គម្ពីរបរិសុទ្ធ—សេចក្ដីបកប្រែពិភពលោកថ្មី`** (L68–69), **`ពួកចៅហ្វាយ`** (Judges, L22 & L368), and **`បាប៊ីឡូនដ៏ជាធំ`** (L134)—or keep traditional `វិវរណៈ`?
- **KM-4**: **Zero-Width Space (`\u200b`) policy**: Strip **only** leading/trailing/punctuation-adjacent `\u200b` (50 rows) while preserving internal Khmer word-segmentation `\u200b` (61 internal-only rows), or strip **all** `\u200b` across all 111 affected rows?
