# Audit & Proposed Fixes for `db/dictionary_th.csv` (Branch `6.12`)

## Applied Status (2026-12-08, branch `6.12`)

- **Status:** Applied to `db/dictionary_th.csv` (column 1 `text` on active rows only; header, 33 `deprecated` rows, and all non-`text` columns preserved unchanged).
- **Updated rows:** **219** unique active rows updated (out of 539 active / 572 data rows; 573 CSV lines total).
- **Confirmed conventions applied:**
  - **TH-1:** Applied all Sections 1–5 fixes (`L208 Barak` restoring Deborah & Jael, GT blunders/homonyms, active/passive voice fixes, untranslated terms & footnotes `L352–L366`, JW Thai NWT biblical & book names including `L186 Jared` → `ยาเรด` and `L355` → `2 พงศ์กษัตริย์`) and stripped all `\u200b` ZWSP characters across 15 active rows (`L15`, `L45`, `L183`, `L445–L456`).
  - **TH-2:** Standardized all era markers to JW Thai NWT **`ก่อน ค.ศ.`** / **`ค.ศ.`** (replacing all `ก่อน ส.ศ.`/`ส.ศ.`, verbose `ปีก่อนคริสตกาล`/`คริสตศักราช`, mixed-era collisions, Buddhist Era `พ.ศ.` conversions on `L61`/`L70`/`L90`/`L94`, and adding the missing final period on `L459`).
  - **TH-3:** Preserved ASCII digits (`0–9`) across all active Thai rows (`L2 version = 6.12`, `L505 p52 = ปาปิรุส P52`).
  - **TH-4:** Normalized all 22 `ค.`/`ซี.` circa markers to **`ประมาณ`**, localized Daniel 11 verse markers (`L86`, `L92`) to **`(ข้อ ...)`**, standardized `L95` Watchtower citation to **`(ห20 พ.ค.)`**, and standardized direction labels (`L89`, `L91`) to **`กษัตริย์แห่งทิศใต้`**.

## Summary of Findings

Out of **539** active translatable rows in [dictionary_th.csv](../dictionary_th.csv) (plus 33 `deprecated` rows, 572 data rows total), **56** are marked `checked=True` (mainly `L5–L6` era abbreviations, `L175`/`L177–L178`/`L538`/`L540`, `L183`/`L186–L188`, `L445–L463` Daniel 2 Appendix B9 entries, and `L471–L496` numeric date spans).

Across all 539 active rows, **221 active rows** are flagged for fixes (including 15 `checked=True` rows: 13 with `\u200b` zero-width spaces, `L459` missing final period on `ค.ศ.`, and `L186` `จาเร็ด` vs. NWT `ยาเรด`):

- **Zero non-NFC** strings and **zero blank** active rows (`L19 age_kings = 'พรรษา'` is an intentional Thai royal-age classifier pairing with `L50 became_king` in `python/6000.py`).
- **ASCII numerals** (`0–9`) are used consistently throughout (no Thai numerals `๐–๙`), **except 4 rows (`L61`, `L70`, `L90`, `L94`)** where Google Translate converted C.E. years to **Buddhist Era (`พ.ศ.`)** (`2319`, `2488-2534`, `2413`, `2457` for `1776`, `1945-1991`, `1870`, `1914`), breaking timeline chronology.
- **Sumerian cuneiform signs** in `L117` (`gilgamesh`), `L151` (`ur3`), and `L152` (`hammurabi`) match `english` byte-for-byte, though their English titles remain untranslated.

| Issue Category | Affected Active Rows | Examples |
|---|---:|---|
| **1. Critical factual, dropped-content, Buddhist-Era & flipped-era bugs** | 8 | `exile` (L27): **dropped `ก่อน`**, flipping `607 to 537 B.C.E.` → `607 ถึง 537 คริสตศักราช` (C.E.!); `L61`/`L70`/`L90`/`L94`: **converted C.E. years to Buddhist Era `พ.ศ.`** (`พ.ศ. 2457` instead of `1914`!); `Barak` (L208): **dropped Deborah & Jael**; `pdf_subject` (L4): **dropped `4000 B.C.E. to present`**; `holy_roman_empire_c` (L144): **dropped `known as`** |
| **2. Severe Google Translate blunders** | 29 | `69weeks` (L15): **`ทรงให้บัพติศมา`** (active = "baptized someone"); `jesus_service` (L25): **`รับใช้พระเยซู`** ("serving Jesus"); `69weeks3` (L57): **`เริ่มรับใช้พระองค์`** ("serving himself"); `vulgate` (L51): **`ภูมิฐาน`** ("dignified"!); `event_division_kingdom` (L43): **`กองอิสราเอล`** ("troop/pile of Israel"); `tang-dynasty1_c` (L128): **`กลิ่นฉุน`** ("pungent smell" for *Tang*); `southern-song_c`/`northern-song_c` (L509–L510): **`เพลงใต้`/`เพลงภาคเหนือ`** ("southern/northern song/music"); `Job` (L226): **`งาน`** ("work"); `Lot` (L244): **`มาก`** ("a lot"); `Levi` (L255): **`ลีวายส์`** ("Levi's jeans"); `Tema` (L302): **`ธีม`** ("theme"); `Sinite` (L324): **`จริงใจ`** ("sincere"); `Amon` (L413): **`อมร`** ("immortal"); `Reu` (L196): **`รอย`** ("footprint/Roy"); `Manetho` (L133): **`Aอียิปต์ิกา`**; `vandals`/`vandals_c` (L172, L539): **`ป่าเถื่อน`** ("savages"); `black_death` (L176): **`มรณะสีดำ`** → `กาฬโรค`; `world_population` (L142): **`หลายพันล้านคน`** ("many billions"); `king_north5` (L95): `(ห 20 พฤษภาคม)` |
| **3. Untranslated English/Latin/Vietnamese, footnotes (`*_fn`) & proper names** | 33 | Untranslated English/Latin/Vietnamese in `L14` (`Ziv`), `L41` (`CE`), `L53`, `L55`, `L62`, `L72`, `L73`, `L86` (almost whole row), `L88` (`II, III, IV, V`), `L92` (`(v28)`..`(v31a)`), `L106` (`The History`), `L114` (`ตัวอักษร Lachish`), `L116`–`L118`, `L151`–`L154`, `L173`, `L378` (`Tubal-cain`), `L504` (`Oxyrhynchus Papyri`), `L534` (`Wulfila`), `L535`/`L537` (`Trần`/`Trịnh`/`Nguyễn`); footnotes `L352`, `L353`, `L355` (`2 กษัตริย์` + `คูชิต์`), `L357`, `L358`, `L366`; typos `L501` (`เวสป้าเซียน`), `L527` (`เจงกี๊สข่าน`) |
| **4. Era markers, `ค.`/`ซี.` circa, verse markers & JW Thai NWT naming** | 102 | Mixed `ก่อน ส.ศ.`/`ส.ศ.` (32 rows), `ก่อน ค.ศ.`/`ค.ศ.` (30 rows), verbose `ปีก่อนคริสตกาล`/`ก่อนคริสตศักราช`/`คริสตศักราช` (34 rows), **4 rows mixing two era markers on the same line** (`L35`, `L36`, `L40`, `L78`), and `ค.ศ.` + `ก่อนคริสตกาล` (`L159`, `L161`); `L459` missing final period `ก่อน ค.ศ`; 22 rows with broken `ค.`/`ซี.` for circa `c.`; ~50 biblical/book names diverging from verified `jw.org/th` NWT (`นิสาน`/`ศิฟ`, `อิสอัค`, `โยเซฟ`, `ดาวิด`, `ซาโลมอน`, `โยชูวา`, `ชัมการ์`, `กิเดโอน`, `ยาอีร์`, `เยฟธาห์`, `ดาน`, `โลท`, `ชัลลุม`, `อมรี`, `เยโฮอาหาส`, `ฮักกัย`, `มีคาห์`, `เศฟันยาห์`, `ดาเนียล`, `ชาว...` Canaanite demonyms) |
| **5. Grammar, voice, phrasing, Thai script cleanup & ZWSP removal** | 49 | **15 rows with `\u200b` ZWSP** (`L15`, `L45`, `L183`, `L445–L456`); active/passive inversions in `L63`, `L71`, `L82`; dropped `released` in `L68`; `time_of_end` (`L96` `การปรากฏ` → `การประทับอยู่`) & `time_of_end2` (`L97` `วันสุดท้าย` → `สมัยสุดท้าย`); `OmriTibni` (`L395` `อยู่ด้วยกัน` = "lived together"); `L500` (`ปีที่สี่จักรพรรดิ` = "4th Emperor" instead of "Four Emperors"); `L503` (`สภาแห่งแรกของไนเซีย` → `การสังคายนาไนเซียครั้งที่ 1`); Thai transliteration & hyphenation polish |

---

## 1. Critical Factual, Dropped-Content, Buddhist-Era & Flipped-Era Bugs

| Line | Key | English | Current `text` | Proposed Fix | Issue |
|---:|---|---|---|---|---|
| 4 | `pdf_subject` | Timeline of human history from 4000 B.C.E. to present | `เส้นเวลาของมนุษยชาติ` | `เส้นเวลาประวัติศาสตร์มนุษยชาติตั้งแต่ 4000 ก่อน ค.ศ. ถึงปัจจุบัน` | **Dropped date span** (`from 4000 B.C.E. to present`) |
| 27 | `exile` | 607 to 537 B.C.E. – 70 years (Jeremiah 25:11) | `607 ถึง 537 คริสตศักราช – 70 ปี (เยเรมีย์ 25:11)` | `607 ถึง 537 ก่อน ค.ศ. – 70 ปี (เยเรมีย์ 25:11)` | **Flipped B.C.E. → C.E.** (dropped `ก่อน`, making the Babylonian exile `607–537 C.E.`!) |
| 61 | `declaration_independence` | Declaration of Independence of 13 colonies in America 1776 | `ประกาศอิสรภาพของ 13 อาณานิคมในอเมริกา พ.ศ. 2319` | `คำประกาศอิสรภาพของ 13 อาณานิคมในอเมริกา ค.ศ. 1776` | **Converted 1776 C.E. to Buddhist Era `พ.ศ. 2319`** |
| 70 | `cold_war` | Geopolitical situation labeled “Cold War” 1945-1991 | `สถานการณ์ทางภูมิรัฐศาสตร์ที่เรียกว่า “สงครามเย็น” พ.ศ. 2488-2534` | `สถานการณ์ทางภูมิรัฐศาสตร์ที่เรียกว่า “สงครามเย็น” ค.ศ. 1945-1991` | **Converted 1945–1991 C.E. to Buddhist Era `พ.ศ. 2488-2534`** |
| 90 | `king_south2` | British Empire 1870, Anglo-American World Power since 1914 | `จักรวรรดิอังกฤษ พ.ศ. 2413 มหาอำนาจแองโกล-อเมริกัน ตั้งแต่ปี พ.ศ. 2457` | `จักรวรรดิอังกฤษ ค.ศ. 1870 มหาอำนาจโลกอังกฤษ-อเมริกา ตั้งแต่ ค.ศ. 1914` | **Converted 1870 & 1914 C.E. to Buddhist Era `พ.ศ. 2413` & `พ.ศ. 2457`** (breaks 1914 timeline anchor) |
| 94 | `king_north4` | Soviet Union 1945-1991 (Daniel 11:32-39, 40b, 41) | `สหภาพโซเวียต พ.ศ. 2488-2534 (ดาเนียล 11:32-39, 40ข, 41)` | `สหภาพโซเวียต ค.ศ. 1945-1991 (ดาเนียล 11:32-39, 40ข, 41)` | **Converted 1945–1991 C.E. to Buddhist Era `พ.ศ. 2488-2534`** |
| 144 | `holy_roman_empire_c` | Holy Roman Empire – known as Holy Roman Empire of the German Nation after 1512 | `จักรวรรดิโรมันอันศักดิ์สิทธิ์ – หลังปี ค.ศ. 1512 จักรวรรดิโรมันอันศักดิ์สิทธิ์ของชาติเยอรมัน` | `จักรวรรดิโรมันอันศักดิ์สิทธิ์ – เป็นที่รู้จักในชื่อจักรวรรดิโรมันอันศักดิ์สิทธิ์แห่งชาติเยอรมันหลัง ค.ศ. 1512` | **Dropped `"known as"`** (`เป็นที่รู้จักในชื่อ`) |
| 208 | `Barak` | Barak, Deborah, Jael | `บารัค` | `บาราค, เดโบราห์, ยาเอล` | **Dropped Deborah and Jael** (also NWT spelling is `บาราค`, verified on `jw.org/th`) |

---

## 2. Severe Google Translate Blunders

| Line | Key | English | Current `text` | Proposed Fix | Issue |
|---:|---|---|---|---|---|
| 3 | `pdf_title` | 6,000 Years of Human History — A Timeline | `ประวัติศาสตร์ของมนุษย์ 6,000 ปีถูกมองเห็น` | `6,000 ปีแห่งประวัติศาสตร์มนุษยชาติ — เส้นเวลา` | Literal `"is seen/visualized"` (`ถูกมองเห็น`) instead of `— เส้นเวลา` |
| 15 | `69weeks` | Jesus baptized autumn 29 C.E. | `พระ​เยซู​ทรง​ให้​บัพติศมา​ใน​ฤดู​ใบ​ไม้​ร่วง ส.ศ. 29` | `พระเยซูทรงรับบัพติศมาในฤดูใบไม้ร่วง ค.ศ. 29` | **Active voice `ทรงให้บัพติศมา`** = Jesus baptized [someone], instead of passive `ทรงรับบัพติศมา` (+ 9 ZWSPs) |
| 22 | `timespan_judges2` | Time of the judges | `เวลาของผู้พิพากษา` | `สมัยของผู้วินิจฉัย` | Secular `"time/hour of courtroom judges"` (`ผู้พิพากษา`) instead of biblical `สมัยของผู้วินิจฉัย` |
| 25 | `jesus_service` | 3.5 years of Jesus’ service, executed Nisan 14, 33 C.E. | `รับใช้พระเยซู 3.5 ปี ถูกประหารในวันที่ 14 ไนซาน ส.ศ. 33` | `งานรับใช้ของพระเยซู 3.5 ปี ถูกประหารชีวิตวันที่ 14 นิสาน ค.ศ. 33` | **`รับใช้พระเยซู`** = "serving Jesus" instead of `งานรับใช้ของพระเยซู`; `ไนซาน` → NWT `นิสาน` |
| 43 | `event_division_kingdom` | Division of Israel 997 B.C.E. | `กองอิสราเอล 997 ปีก่อนคริสตศักราช` | `การแบ่งแยกอาณาจักรอิสราเอล 997 ก่อน ค.ศ.` | **`กองอิสราเอล`** = "Israel troop/brigade/pile" instead of "division of the kingdom" |
| 51 | `vulgate` | Vulgate completed by Jerome (Latin translation of the Bible) c. 405 C.E. | `ภูมิฐานเสร็จสมบูรณ์โดยเจอโรม (พระคัมภีร์แปลภาษาละติน) ค. ส.ศ. 405` | `คัมภีร์วัลเกตแปลเสร็จสมบูรณ์โดยเจอโรม (พระคัมภีร์ฉบับภาษาละติน) ประมาณ ค.ศ. 405` | **`ภูมิฐาน`** = "dignified/stately" (garbled *Vulgate*); broken `ค. ส.ศ.` |
| 57 | `69weeks3` | Jesus starts his service 29 C.E. (Luke 3:1, 21) | `พระเยซูทรงเริ่มรับใช้พระองค์ ส.ศ. 29 (ลูกา 3:1, 21)` | `พระเยซูเริ่มงานรับใช้ ค.ศ. 29 (ลูกา 3:1, 21)` | **`เริ่มรับใช้พระองค์`** = "began serving himself" instead of `เริ่มงานรับใช้` |
| 58 | `ransom` | Middle of week “sacrifice to cease” Daniel 9:27 | `กลางสัปดาห์ “เครื่องบูชาเพื่อยุติ” ดาเนียล 9:27` | `กลางสัปดาห์ “การถวายเครื่องบูชาต้องหยุดลง” ดาเนียล 9:27` | **`เพื่อยุติ`** = "sacrifice in order to cease" instead of "sacrifice to cease" |
| 95 | `king_north5` | Russia since 2017 (w20 May) | `รัสเซียตั้งแต่ปี 2017 (ห 20 พฤษภาคม)` | `รัสเซียตั้งแต่ ค.ศ. 2017 (ห20 พ.ค.)` | Space in `(ห 20 พฤษภาคม)` reads like day "20 May"; official JW Thai Watchtower citation is `ห20 พ.ค.` |
| 115 | `lachish_reliefs` | Lachish reliefs c. 681 B.C.E. | `ภาพนูนต่ำนูนสูงค. ปี 681 ก่อน ส.ศ.` | `ภาพสลักนูนลาคิช ประมาณ 681 ก่อน ค.ศ.` | **Dropped `Lachish`** (just says "bas-reliefs and high-reliefs"); broken `ค.` |
| 128 | `tang-dynasty1_c` | Tang | `กลิ่นฉุน` | `ถัง` *(or `ราชวงศ์ถัง`)* | **"Pungent/tangy smell"** (`กลิ่นฉุน`) for Tang dynasty! |
| 129 | `gonghe` | Gonghe Regency 841-828 B.C.E. | `แคว้นกงเหอ 841-828 ปีก่อนคริสตกาล` | `ผู้สำเร็จราชการกงเหอ 841-828 ก่อน ค.ศ.` *(or `ยุคกงเหอ`)* | `แคว้น` = "province/state" instead of `Regency` |
| 132 | `Angloamerica2` | The Anglo-American World Power is symbolized by the feet of iron mixed with clay in the prophecy in Daniel 2:33, 41-43 | `แองโกล-อเมริกันเป็นสัญลักษณ์ของเท้าเหล็กผสมกับดินเหนียวในคำพยากรณ์ในดาเนียล 2:33, 41-43` | `มหาอำนาจโลกอังกฤษ-อเมริกาเป็นสัญลักษณ์ของเท้าเหล็กผสมกับดินเหนียวในคำพยากรณ์ในดาเนียล 2:33, 41-43` | Dropped `World Power` (`มหาอำนาจโลก`); align `อังกฤษ-อเมริกา` with `L455` (`jw.org/th`) |
| 133 | `Manetho` | Manetho writes Aegyptiaca | `มาเนโทเขียนเรื่อง Aอียิปต์ิกา` | `มาเนโทเขียนเรื่องอียิปติกา` | **Corrupted hybrid `Aอียิปต์ิกา`** (English `A` + Thai `อียิปต์` + `ิกา`) |
| 142 | `world_population` | World population in billions in the last 2000 years | `ประชากรโลกหลายพันล้านคนในช่วง 2000 ปีที่ผ่านมา` | `ประชากรโลก (หน่วยพันล้านคน) ในช่วง 2,000 ปีที่ผ่านมา` | **`หลายพันล้านคน`** = "many billions of people" instead of chart unit "in billions" |
| 150 | `Umayyad_c` | Umayyad | `เมยยาด` | `อุมัยยะฮ์` *(or `อุมัยยัด`)* | Truncated initial syllable (`U-` dropped!) |
| 172 | `vandals` | Kingdom of the Vandals and Alans 435 – 534 | `อาณาจักรแห่งป่าเถื่อนและอลันส์ ค.ศ. 435 – 534` | `อาณาจักรแวนดัลและอลัน ค.ศ. 435 – 534` | **`ป่าเถื่อน`** = "savages/barbarians" instead of the Germanic tribe `แวนดัล` |
| 176 | `black_death` | Black Death 1346-1353 | `มรณะสีดำ ค.ศ. 1346-1353` | `กาฬโรค ค.ศ. 1346-1353` | Literal calque `มรณะสีดำ` instead of standard Thai **`กาฬโรค`** |
| 196 | `Reu` | Reu | `รอย` | `เรอู` | **"Footprint / trace / Roy"** instead of biblical `เรอู` |
| 226 | `Job` | Job | `งาน` | `โยบ` | **"Work / employment"** instead of biblical `โยบ` |
| 244 | `Lot` | Lot | `มาก` | `โลท` | **"A lot / many"** instead of biblical `โลท` |
| 255 | `Levi` | Levi | `ลีวายส์` | `เลวี` | **"Levi's (jeans brand)"** instead of biblical `เลวี` |
| 277 | `Mahalath` | Mahalath/ | `มหาลัท/` | `มาหะลัท/` | Read `Maha-` as Sanskrit/Thai `มหา` ("great"); JW Thai NWT uses `มาหะลัท` |
| 302 | `Tema` | Tema | `ธีม` | `เทมา` | **"Theme"** instead of biblical `เทมา` |
| 324 | `Sinite` | Sinite | `จริงใจ` | `ชาวซีนี` | **"Sincere"** instead of biblical `ชาวซีนี` |
| 413 | `Amon` | Amon | `อมร` | `อาโมน` | **"Immortal / Amara"** instead of King `อาโมน` (`jw.org/th`) |
| 509 | `southern-song_c` | Southern Song | `เพลงใต้` | `ซ่งใต้` | **"Southern music/song"** (`เพลง`) instead of Song dynasty `ซ่งใต้` |
| 510 | `northern-song_c` | Northern Song | `เพลงภาคเหนือ` | `ซ่งเหนือ` | **"Northern music/song"** (`เพลง`) instead of Song dynasty `ซ่งเหนือ` |
| 539 | `vandals_c` | Vandals | `พวกป่าเถื่อน` | `ชาวแวนดัล` *(or `แวนดัล`)* | **"Savages / barbarians"** instead of `แวนดัล` |

---

## 3. Untranslated English/Latin/Vietnamese, Footnotes (`*_fn`) & Proper Names

### A. Untranslated Foreign Terms & Proper Name Typos

| Line | Key | English | Current `text` | Proposed Fix | Issue |
|---:|---|---|---|---|---|
| 14 | `temple1` | Nisan 1513 B.C.E. to Ziv 1034 B.C.E. | `ไนซาน 1513 ก่อน ส.ศ. ถึง Ziv 1034 ก่อนคริสตศักราช` | `นิสาน 1513 ก่อน ค.ศ. ถึง ศิฟ 1034 ก่อน ค.ศ.` | Untranslated English `Ziv` → NWT `ศิฟ` (1 พกษ. 6:1); `ไนซาน` → `นิสาน`; mixed eras |
| 41 | `rome2` | Paul’s second imprisonment in Rome c. 65 C.E., 2 Timothy written, Paul executed | `การจำคุกครั้งที่สองของเปาโลในกรุงโรมค. 65 CE, 2 ทิโมธีเขียน, เปาโลถูกประหารชีวิต` | `เปาโลถูกจำคุกครั้งที่สองในกรุงโรม ประมาณ ค.ศ. 65 เขียน 2 ทิโมธี เปาโลถูกประหารชีวิต` | Untranslated `CE` + broken `ค.` + awkward `2 ทิโมธีเขียน` ("2 Timothy wrote") |
| 53 | `erasmus` | Greek text of Christian Greek Scriptures published by Desiderius Erasmus of Rotterdam 1516 | `ข้อความภาษากรีกของพระคัมภีร์คริสเตียนภาคภาษากรีก จัดพิมพ์โดย Desiderius Erasmus แห่งเมืองรอตเตอร์ดัม ปี 1516` | `ข้อความภาษากรีกของพระคัมภีร์คริสเตียนภาคภาษากรีก จัดพิมพ์โดยเดสิเดริอุส อีราสมุส แห่งรอตเตอร์ดัม ค.ศ. 1516` | Untranslated Latin/English `Desiderius Erasmus` |
| 55 | `tyndale` | English Bible translation by Tyndale 1536 | `แปลพระคัมภีร์ภาษาอังกฤษโดย Tyndale 1536` | `การแปลพระคัมภีร์ภาษาอังกฤษโดยทินเดล ค.ศ. 1536` | Untranslated `Tyndale` |
| 62 | `tischendorf` | Tischendorf discovers the Codex Sinaiticus from the 4th century in 1844 | `Tischendorf ค้นพบ Codex Sinaiticus จากศตวรรษที่ 4 ในปี 1844` | `ทิชเชนดอร์ฟค้นพบโคเด็กซ์ไซไนติคัสจากศตวรรษที่ 4 ใน ค.ศ. 1844` | Untranslated `Tischendorf`, `Codex Sinaiticus` (compare `L71` `โคเด็กซ์ ไซไนติคัส`) |
| 72 | `codex_vaticanus` | Codex Vaticanus written | `เขียน Codex Vaticanus` | `โคเด็กซ์วาติกานัสถูกเขียนขึ้น` | Untranslated `Codex Vaticanus` + active voice (`เขียน`) |
| 73 | `leningrad_codex` | Leningrad Codex written in Cairo 1008 C.E. | `Leningrad Codex เขียนในไคโร AD 1008` | `โคเด็กซ์เลนินกราดเขียนในไคโร ค.ศ. 1008` | Untranslated `Leningrad Codex` + `AD` |
| 86 | `king_north` | Seleucus I Nicator (v5) Syria to Antiochus III (v10) and Seleucus IV (v18, 19) down to Octavian (v20) and Tiberius (v21-24) | `Seleucus I Nicator (v5) ซีเรียถึง Antiochus III (v10) และ Seleucus IV (v18, 19) ลงไปถึง Octavian (v20) และ Tiberius (v21-24)` | `เซเลวคัสที่ 1 นิคาเตอร์ (ข้อ 5) ซีเรียถึงแอนทิโอคัสที่ 3 (ข้อ 10) และเซเลวคัสที่ 4 (ข้อ 18, 19) ลงมาถึงออกตาเวียน (ข้อ 20) และทิเบเรียส (ข้อ 21-24)` | Almost all names and verse markers `(v5)`..`(v21-24)` left in English |
| 88 | `king_south` | Ptolemy I, II, III, IV (v11, 12), V (v15, 16) to the Battle of Actium 31 B.C.E. | `ปโตเลมีที่ 1, II, III, IV (ข้อ 11, 12), V (ข้อ 15, 16) ถึงการรบที่อักทิอุม 31 ก่อนคริสตศักราช` | `ปโตเลมีที่ 1, 2, 3, 4 (ข้อ 11, 12), 5 (ข้อ 15, 16) จนถึงยุทธการแอคเทียม 31 ก่อน ค.ศ.` | Mixed Arabic `1` with Roman `II, III, IV, V`; `อักทิอุม` → `แอคเทียม` |
| 92 | `king_north2` | Germany with Emperor William I 1871 (v28), 1914 (v29), 1935 (v30b), 1939 (v31a) | `เยอรมนีกับจักรพรรดิวิลเลียมที่ 1 1871 (v28), 1914 (v29), 1935 (v30b), 1939 (v31a)` | `เยอรมนีกับจักรพรรดิวิลเฮล์มที่ 1 ค.ศ. 1871 (ข้อ 28), 1914 (ข้อ 29), 1935 (ข้อ 30ข), 1939 (ข้อ 31ก)` | Untranslated `(v28)`, `(v29)`, `(v30b)`, `(v31a)` (compare `L94` `40ข`) |
| 106 | `Herodotus` | Herodotus c. 484–425 B.C.E., writes The Histories | `เฮโรโดตุส ค. 484 – ค. 425 ปีก่อนคริสตกาล เขียน The History` | `เฮโรโดตุส ประมาณ 484 – 425 ก่อน ค.ศ. เขียนประวัติศาสตร์ (The Histories)` | Untranslated & wrong title `The History` + broken `ค.` + `ปีก่อนคริสตกาล` |
| 114 | `lachish_letters` | Lachish letters c. 590 B.C.E. | `ตัวอักษร Lachish ค. ปี 590 ก่อน ส.ศ.` | `จดหมายลาคิช ประมาณ 590 ก่อน ค.ศ.` | `ตัวอักษร` = "alphabet characters" + untranslated `Lachish` + broken `ค.` |
| 116 | `mesha_stele` | Mesha Stele (Moabite stone) c. 840 B.C.E. | `Mesha Stele (หินโมอับ) ค. 840 ก่อน ส.ศ.` | `ศิลาเมชา (ศิลาโมอับ) ประมาณ 840 ก่อน ค.ศ.` | Untranslated `Mesha Stele` + broken `ค.` |
| 117 | `gilgamesh` | Gilgamesh and Aga 𒇽𒆥𒄄𒀀𒀝𒂵 | `Gilgamesh and Aga 𒇽𒆥𒄄𒀀𒀝𒂵` | `กิลกาเมชและอากา 𒇽𒆥𒄄𒀀𒀝𒂵` | Untranslated English title (preserve cuneiform signs!) |
| 118 | `epic_gilgamesh` | Epic of Gilgamesh (Sîn-lēqi-unninni) | `มหากาพย์แห่งกิลกาเมช (Sîn-lēqi-unninni)` | `มหากาพย์กิลกาเมช (ซิน-เลคิ-อุนนินนิ)` | Untranslated Akkadian name `Sîn-lēqi-unninni` |
| 151 | `ur3` | Ur III Dynasty 𒋀𒀕𒆠 | `Ur III dynasty 𒋀𒀕𒆠` | `ราชวงศ์อูร์ที่ 3 𒋀𒀕𒆠` | Untranslated English title (preserve cuneiform signs!) |
| 152 | `hammurabi` | Hammurabi 𒄩𒄠𒈬𒊏𒁉 | `Hammurabi 𒄩𒄠𒈬𒊏𒁉` | `ฮัมมูราบี 𒄩𒄠𒈬𒊏𒁉` | Untranslated English name (preserve cuneiform signs!) |
| 153 | `Al-Khwarizmi` | al-Khwarizmi writes Al-Jabr (Algebra) | `al-Khwarizmi เขียน Al-Jabr (พีชคณิต)` | `อัล-คอวาริซมี เขียนอัล-ญับร์ (พีชคณิต)` | Untranslated `al-Khwarizmi` and `Al-Jabr` |
| 154 | `al-azhar` | Al-Azhar University established in Cairo | `มหาวิทยาลัย Al-Azhar ก่อตั้งขึ้นในกรุงไคโร` | `มหาวิทยาลัยอัล-อัซฮาร์ก่อตั้งขึ้นในกรุงไคโร` | Untranslated `Al-Azhar` |
| 173 | `francia` | c. 481/509 – 843, Merovingian until 751, then Carolingian | `ค. 481/509 – 843 C.E., Merovingian จนถึง 751 จากนั้น Carolingian` | `ประมาณ ค.ศ. 481/509 – 843, เมโรแว็งเฌียงจนถึง ค.ศ. 751 จากนั้นการอแล็งเฌียง` | Untranslated `C.E.`, `Merovingian`, `Carolingian` + broken `ค.` |
| 378 | `Tubal-cain` | Tubal-cain | `Tubal-cain` | `ทูบัลคาอิน` | Untranslated English! Verified `ทูบัลคาอิน` on `jw.org/th` (Gen 4:22) |
| 501 | `Vespasian` | Vespasian | `เวสป้าเซียน` | `เวสปาเซียน` | Errant Thai tone mark (`ป้า` like Vespa scooter) |
| 504 | `oxyrhynchus` | Oxyrhynchus Papyri | `Oxyrhynchus Papyri` | `ปาปิรุสออกซีรินคัส` | Untranslated English! |
| 527 | `Genghis` | Genghis Khan | `เจงกี๊สข่าน` | `เจงกิสข่าน` | Nonstandard Thai tone mark (`กี๊ส` → `กิส`) |
| 534 | `wulfila` | Wulfila Bible | `พระคัมภีร์ Wulfila` | `พระคัมภีร์วุลฟิลา` | Untranslated `Wulfila` |
| 535 | `tran_dynasty_c` | Trần dynasty | `ราชวงศ์ Trần` | `ราชวงศ์เจิ่น` | Untranslated Vietnamese `Trần` (compare `L536 ราชวงศ์เล`) |
| 537 | `revival_le_dynasty_c` | Trịnh lords and Nguyễn lords | `ขุนนาง Trịnh และขุนนาง Nguyễn` | `ขุนนางตรินห์และขุนนางเหงียน` | Untranslated Vietnamese `Trịnh` and `Nguyễn` (compare `L167 เหงียน`) |

### B. Footnotes Cluster (`*_fn`, L349–L369)

Most of `L349–L369` are already well-formatted (`ชาว...: <Thai NWT book> <ch>:<v>`), except 6 rows with missing `ชาว` (leaving country/person names instead of demonyms), English `-ite` transliterations, or an incorrect Bible book name:

| Line | Key | Current `text` | Proposed Fix | Issue |
|---:|---|---|---|---|
| 352 | `Elam_fn` | `4) เอลาไมต์: เอสรา 4:9` | `4) ชาวเอลาม: เอสรา 4:9` | English `-ite` suffix `เอลาไมต์` → `ชาวเอลาม` |
| 353 | `Asshur_fn` | `5) อัสซีเรีย: เอเสเคียล 27:23` | `5) ชาวอัสซีเรีย: เอเสเคียล 27:23` | Missing `ชาว` |
| 355 | `Cush_fn` | `7) ชาวเอธิโอเปีย [คูชิต์]: 2 กษัตริย์ 19:9` | `7) ชาวเอธิโอเปีย [ชาวคูช]: 2 พงศ์กษัตริย์ 19:9` | Wrong NWT book **`2 กษัตริย์`** → **`2 พงศ์กษัตริย์`** (matches `L23`); English `-ite` `คูชิต์` → `ชาวคูช` |
| 357 | `Moab_fn` | `9) โมอับ: เฉลยธรรมบัญญัติ 23:3, 4` | `9) ชาวโมอับ: เฉลยธรรมบัญญัติ 23:3, 4` | Missing `ชาว` |
| 358 | `Ammon_fn` | `10) คนอัมโมน: โยชูวา 12:2` | `10) ชาวอัมโมน: โยชูวา 12:2` | `คนอัมโมน` inconsistent with `ชาว...` in 14 other footnotes |
| 366 | `Lud_fn` | `17) ลิเดีย: 1 พงศาวดาร 1:17` | `17) ชาวลีเดีย: 1 พงศาวดาร 1:17` | Missing `ชาว` + `ลิเดีย` → `ลีเดีย` |

---

## 4. Era Markers, Circa (`ค.`/`ซี.`), Verse Markers & JW Thai NWT Consistency

### A. Era Markers (`ก่อน ค.ศ.` / `ค.ศ.` vs. `ก่อน ส.ศ.` / `ส.ศ.` vs. Secular)

Verified on `jw.org/th` (*ฉบับแปลโลกใหม่*, Appendix B9 *มหาอำนาจโลกในคำพยากรณ์ของดาเนียล*):
- Current JW Thai Study Bible / Appendix B9 uses **`ก่อน ค.ศ.`** and **`ค.ศ.`** — matching `checked=True` `L5 BCE = ก่อน ค.ศ.`, `L6 CE = ค.ศ.`, and `L457–L463` (`ปี 607 ก่อน ค.ศ.` .. `ค.ศ. 1914-1918`). *(Note: `L459 537BCE` (`checked=True`) has a missing final period: `ปี 537 ก่อน ค.ศ` → **`ปี 537 ก่อน ค.ศ.`**.)*
- Older JW Thai publications sometimes used **`ก่อน ส.ศ.`** / **`ส.ศ.`** (สากลศักราช = Common Era), which currently appears in **32** unchecked rows (`L13–L15`, `L20–L21`, `L25–L26`, `L29`, `L35–L40`, `L42`, `L45`, `L48–L49`, `L51`, `L57`, `L59`, `L74`, `L77–L78`, `L80`, `L108`, `L112`, `L114–L116`, `L123`, `L148`).
- **4 rows** even collide **both** systems on the same line:
  - `L35 missionary1`: `ประมาณปี ค.ศ. ส.ศ. 47-48` → `ประมาณ ค.ศ. 47-48`
  - `L36 circumcision`: `ประมาณ ค.ศ. ส.ศ. 49` → `ประมาณ ค.ศ. 49`
  - `L40 rome1`: `ประมาณค.ศ. ส.ศ. 59-61` → `ประมาณ ค.ศ. 59-61`
  - `L78 confucius`: `ประมาณคริสตศักราช 551-479 ก่อน ส.ศ.` → `ประมาณ 551-479 ก่อน ค.ศ.`
- **2 rows** combine `ค.ศ.` (C.E.) with `ก่อนคริสตกาล` (B.C.E.) on the same number:
  - `L159 xia-dynasty2`: `ประมาณ ค.ศ. 2070 – ประมาณ ค.ศ. 1600 ก่อนคริสตกาล` → `ประมาณ 2070 – ประมาณ 1600 ก่อน ค.ศ.`
  - `L161 tres_zapotes`: `วันที่ 3 กันยายน ค.ศ. 32 ก่อนคริสตกาล` → `วันที่ 3 กันยายน 32 ก่อน ค.ศ.`
- **34 rows** use verbose/secular `ปีก่อนคริสตกาล`, `ก่อนคริสตศักราช`, or `คริสตศักราช` (`L14`, `L27`, `L43–L44`, `L46–L47`, `L75–L76`, `L78`, `L81`, `L83`, `L85`, `L88`, `L105–L107`, `L109–L111`, `L113`, `L120–L124`, `L129–L130`, `L158–L159`, `L161–L162`, `L466–L468`). Notice `L123 western-han` has `207 ปีก่อนคริสตกาล – 9 ส.ศ` (missing final period on `ส.ศ.` and mixed era!).

### B. Broken Circa (`ค.` / `ซี.`) & Direction Labels

- **22 rows** mechanically transliterate Latin `c.` (circa) as **`ค.`** or **`ซี.`** (`L37`, `L38`, `L39`, `L41`, `L51`, `L76`, `L77`, `L106`, `L108`, `L109`, `L110`, `L111`, `L112`, `L114`, `L115`, `L116`, `L120`, `L121`, `L148`, `L166`, `L171`, `L173`), e.g., `ค. ส.ศ. 49-52`, `โมฮัมเหม็ดซี. ส.ศ. 570-632`, `ปิรามิดสร้างค. ส.ศ. 200`, `ค. 484 – ค. 425`. Standardize all 22 to **`ประมาณ`** (already used in `L35`, `L36`, `L40`, `L75`, `L78`, `L130`, `L159`).
- **Direction consistency** (`King of the North/South`): `L87` and `L164` use `กษัตริย์แห่งทิศเหนือ`, and `L163` uses `กษัตริย์แห่งทิศใต้`, whereas `L89` & `L91` (`king_south1`, `king_south3`) use `กษัตริย์แห่งแดนใต้`. Standardizing `L89`, `L91` → **`กษัตริย์แห่งทิศใต้`** aligns all four boxes.

### C. JW Thai NWT Biblical Proper Names & Book Names (Verified on `jw.org/th`)

Comparing `dictionary_th.csv` against `jw.org/th` (*ฉบับแปลโลกใหม่*), ~45 unchecked rows (plus `L186` `checked=True`) use secular English/Protestant phonetics rather than JW Thai NWT spellings:

| Line(s) | Key(s) | Current `text` | Verified JW Thai NWT (`jw.org/th`) |
|---:|---|---|---|
| 25, 42 | `jesus_service`, `event_exodus` | `ไนซาน` | **`นิสาน`** (also `L14`) |
| 74 | `john` | `โยฮัน` | **`ยอห์น`** (matches `L35 ยอห์น มาระโก`) |
| 102 | `Lots_wife` | `ภรรยาของโลต` | **`ภรรยาของโลท`** (matches `L103 ธิดาของโลท`) |
| 184 | `Kenan` | `คีนัน` | **`เคนัน (ไคนัน)`** (dropped parenthetical `(Cainan)`) |
| 185 | `Mahalalel` | `มาฮาลาเลล` | `มาฮาลาเลล (มาหะลาเลล)` (dropped parenthetical `(Mahalaleel)`) |
| 186 | `Jared` (`checked=True`) | `จาเร็ด` | **`ยาเรด`** (Genesis 5:15 on `jw.org/th`) |
| 201 | `Isaac` | `ไอแซค` | **`อิสอัค`** |
| 203 | `Joseph` | `โจเซฟ` | **`โยเซฟ`** (matches `L82`, `L162`) |
| 207 | `Shamgar` | `แชมการ์` | **`ชัมการ์`** |
| 209 | `Gideon` | `กิเดี้ยน` | **`กิเดโอน`** |
| 211 | `Jair` | `จาร์` | **`ยาอีร์`** |
| 212 | `Jephthah` | `เจฟธาห์` | **`เยฟธาห์`** |
| 219 | `David` | `เดวิด` | **`ดาวิด`** |
| 220 | `Solomon` | `โซโลมอน` | **`ซาโลมอน`** |
| 228 | `joshua2` | `โจชัว` | **`โยชูวา`** (matches `L350`, `L358`, `L364`, `L369`) |
| 235 | `Haggai` | `ฮักไก` | **`ฮักกัย`** |
| 237 | `Jacob2` | `เจคอบ/` | **`ยาโคบ/`** (matches `L202`, `L162`) |
| 243 | `Milcah` | `มิลก้า` | **`มิลคาห์`** |
| 247 | `Rebekah` | `รีเบคก้า` | **`เรเบคาห์`** |
| 266 | `Dan` | `แดน` | **`ดาน`** |
| 271 | `Milcah2` | `เชส, ฮาโซ,` | **`เคเสด, ฮาโซ,`** (Gen 22:22 on `jw.org/th`) |
| 272 | `Milcah3` | `พิลดาช, จิดลาฟ` | **`ปิลดาช, ยิดลาฟ`** (Gen 22:22 on `jw.org/th`) |
| 278 | `Basemath` | `เบสแมท` | **`บาเสมัท`** (Gen 36:3 on `jw.org/th`) |
| 315 | `Ham` | `แฮม` | **`ฮาม`** |
| 319–323, 325–327 | Canaanite demonyms | `เจบูไซต์`, `อามอไรต์`, `เกอร์กาไชต์`, `ไฮไวต์`, `อาร์ไคต์`, `อาร์วาไดท์`, `ซีมาริต`, `ฮามาไทต์` | **`ชาวเยบุส`**, **`ชาวอาโมไรต์`**, **`ชาวเกอร์กาศ`**, **`ชาวฮีไวต์`**, **`ชาวอารกี`**, **`ชาวอาร์วัด`**, **`ชาวเซมารี`**, **`ชาวฮามัท`** (matching `L364`, `L368`, `L369`) |
| 332 | `Japheth` | `เจเฟธ` | **`ยาเฟท`** |
| 336 | `Elam` | `อีแลม` | **`เอลาม`** |
| 340 | `Hazarmaveth` | `ฮาซาร์มาเร็ธ` | **`ฮาซาร์มาเวท`** (misread `v` as `ร`) |
| 377 | `Zillah` | `ซิลลาห์` | **`ศิลลาห์`** (Gen 4:22 on `jw.org/th`) |
| 381 | `Abijah` | `อาบียาห์ (อาบีญาม)` | **`อาบียาห์ (อาบียัม)`** (1 Kings 15 on `jw.org/th`) |
| 396 | `Omri` | `โอมริ (คนเดียว)` | **`อมรี (คนเดียว)`** (matches `L395` & `jw.org/th`) |
| 400 | `Jehoahaz2` | `เจโออาฮาส` | **`เยโฮอาหาส`** (matches `L401`, `L415`) |
| 408 | `Joel` | `โจเอล` | **`โยเอล`** |
| 409 | `Jotham` | `โจแธม` | **`โยทาม`** |
| 414 | `Josiah` | `โจสิยาห์` | **`โยสิยาห์`** |
| 420 | `Shallum` | `ชัลลัม` | **`ชัลลุม`** |
| 424 | `Hoshea` | `โฮเชีย` | **`โฮเชยา`** (2 Kings 17:1 on `jw.org/th`) |
| 427 | `Micah` | `ไมก้า` | **`มีคาห์`** |
| 428 | `Zephaniah` | `เซฟาเนีย` | **`เศฟันยาห์`** |
| 432 | `Daniel` | `แดเนียล` | **`ดาเนียล`** (matches all 17 Daniel references in the file!) |

---

## 5. Grammar, Voice, Phrasing, Thai Script Cleanup & ZWSP Removal

### A. Zero-Width Spaces (`\u200b` — 15 Active Rows)
15 active rows contain U+200B (`\u200b`) copied from `jw.org/th` HTML word-break markup (including trailing/leading ZWSPs on `L183`, `L450`, `L451`, `L456`), while all other 524 active rows contain zero `\u200b`:
- **Unchecked**: `L15` (`69weeks`, 9×), `L45` (`event_destruction_jerusalem1`, 3×)
- **`checked=True`**: `L183` (`Enosh`, 1× trailing), `L445–L456` (`daniel2_1`..`daniel2_12`, 1–4× each)
- **Proposed**: Strip all `\u200b` across these 15 rows (while fixing `L15` active voice and `L45` `ก่อน ส.ศ.` → `ก่อน ค.ศ.`).

### B. Grammar, Active/Passive Voice & Phrasing Cleanup

| Line | Key | Current `text` | Proposed Fix | Issue |
|---:|---|---|---|---|
| 28 | `exile2` | `เนรเทศ` | `การเนรเทศ` *(or `การเป็นเชลย`)* | Bare verb `เนรเทศ` instead of noun |
| 30 | `ww1` | `สงครามโลกครั้งที่หนึ่ง – ค.ศ. 1914–1918` | `สงครามโลกครั้งที่ 1 – ค.ศ. 1914–1918` | Consistency with `L454` `สงครามโลกครั้งที่ 1` |
| 31 | `ww2` | `สงครามโลกครั้งที่สอง – ค.ศ. 1939–1945` | `สงครามโลกครั้งที่ 2 – ค.ศ. 1939–1945` | Consistency with `L30` |
| 63 | `dead_sea_scrolls` | `เขียนม้วนหนังสือทะเลเดดซี` | `ม้วนหนังสือทะเลเดดซีถูกเขียนขึ้น` | Active voice ("wrote the Dead Sea Scrolls") → passive |
| 64 | `septuagint` | `พระคัมภีร์ไบเบิลฉบับ LXX แปลแล้ว` | `การแปลพระคัมภีร์ฉบับเซปตัวจินต์ (LXX)` *(or `พระคัมภีร์ฉบับ LXX ถูกแปล`)* | Awkward `"Bible LXX translated already"` |
| 67 | `gilead_school` | `โรงเรียนว็อชเทาเวอร์ไบเบิลแห่งกิเลียดเริ่มเมื่อวันจันทร์ที่ 1 กุมภาพันธ์ 1943` | `โรงเรียนพระคัมภีร์กิเลียดของวอชเทาเวอร์เริ่มเปิดสอนวันจันทร์ที่ 1 กุมภาพันธ์ ค.ศ. 1943` | Missing `ค.ศ.`; stiff word order |
| 68 | `new_world_translation1` | `“พระคัมภีร์บริสุทธิ์ฉบับแปลโลกใหม่” ที่เมืองแมนเชสเตอร์ ประเทศอังกฤษ เมื่อวันที่ 18 มิถุนายน 1960 ได้มีการนำพระนามยะโฮวาขึ้นใหม่ในหลายส่วนของพระคัมภีร์` | `“พระคัมภีร์บริสุทธิ์ฉบับแปลโลกใหม่” ออกที่เมืองแมนเชสเตอร์ ประเทศอังกฤษ วันที่ 18 มิถุนายน ค.ศ. 1960 โดยนำพระนามพระยะโฮวากลับมาใช้อีกครั้งในหลายส่วนของพระคัมภีร์` | **Dropped `released`**; `ขึ้นใหม่` → `กลับมาใช้อีกครั้ง`; missing `ค.ศ.` |
| 71 | `codex_sinaiticus` | `เขียนโคเด็กซ์ ไซไนติคัส` | `โคเด็กซ์ไซไนติคัสถูกเขียนขึ้น` | Active voice → passive |
| 79 | `hijrah` | `ฮิจเราะห์ - เดินทางเมกกะสู่เมดินา 16 กรกฎาคม 622` | `ฮิจเราะห์ – การเดินทางจากเมกกะสู่มะดีนะฮ์ 16 กรกฎาคม ค.ศ. 622` | Missing `จาก` & `ค.ศ.` |
| 82 | `joseph_sold` | `โยเซฟขายไปเป็นทาสเมื่ออายุ 17 ปี - ปฐมกาล 37:2` | `โยเซฟถูกขายไปเป็นทาสเมื่ออายุ 17 ปี – ปฐมกาล 37:2` | **Active voice** (`ขาย` = "Joseph sold [someone]") → `ถูกขาย` |
| 96 | `time_of_end` | `การปรากฏของพระคริสต์ การสิ้นสุดของระบบ (มัทธิว 24:3) วาระสุดท้าย (2 ทิโมธี 3:1)` | `การประทับอยู่ของพระคริสต์ อวสานของระบบนี้ (มัทธิว 24:3) สมัยสุดท้าย (2 ทิโมธี 3:1)` | NWT Matt 24:3 uses `การประทับอยู่` (Presence), not `การปรากฏ` |
| 97 | `time_of_end2` | `วันสุดท้าย` | `สมัยสุดท้าย` *(or `วาระสุดท้าย`)* | Singular `"Last day"` instead of plural `"Last days"` |
| 100 | `babel` | `หอคอยแห่งบาเบลที่สร้างขึ้น` | `หอบาเบลถูกสร้างขึ้น` | Fragment (`ที่สร้างขึ้น`) → clause |
| 143 | `khmer_empire_c` | `จักรวรรดิเขมร-สมัยอังกอร์` | `จักรวรรดิเขมร – สมัยนครวัด` *(or `– สมัยอังกอร์`)* | Missing spaces around hyphen |
| 165 | `daniel2_iron_c` | `ขาเหล็กจากดาเนียล บทที่ 2` | `ขาเหล็กจากดาเนียล 2` | Compact consistency with `L163` (`ดาเนียล 11`) & `L164` |
| 174 | `francia_c` | `Kingdom of the Franks` / `อาณาจักรแห่งแฟรงค์` | `อาณาจักรแฟรงก์` | Stiff `แห่ง` + standard Thai spelling `แฟรงก์` |
| 180 | `timeline_created` | `ไทม์ไลน์นี้สร้างขึ้นในปี 2023 ปีที่ร้อนที่สุดในประวัติศาสตร์ของมนุษย์และรอบ 125,000 ปีที่ผ่านมา` | `เส้นเวลานี้สร้างขึ้นในปี ค.ศ. 2023 ปีที่ร้อนที่สุดในประวัติศาสตร์มนุษย์และในรอบ 125,000 ปีที่ผ่านมา` | Consistency with `L4 เส้นเวลา` + missing `ใน` & `ค.ศ.` |
| 223 | `Ezra` | `เอซรา` | `เอสรา` | Consistency with `L352 เอสรา` and `jw.org/th` |
| 294–295 | `Jeush`, `Jalam` | `เจอช`, `จาลัม` | `เยอูช`, `ยาลาม` | English `J-` vs Hebrew/NWT `ย-` (`jw.org/th`) |
| 308, 337 | `Jokshan`, `Joktan` | `โจกชัน`, `จกทัน` | `โยกชาน`, `โยคทาน` | English `J-` vs Hebrew/NWT `ย-` |
| 330–331, 333 | `Mizraim`, `Casluh`, `Asshur` | `มิซไรม์`, `คาสลูห์`, `อัสชูร` | `มิสราอิม`, `คัสลูห์`, `อัสชูร์` | NWT Thai phonetics (`อัสชูร` missing `์`) |
| 365 | `Judith` | `จูดิธ?` | `ยูดิธ?` | Hebrew/NWT `ย-` |
| 395 | `OmriTibni` | `อมรีและทิบนีอยู่ด้วยกัน` | `อมรีและทิบนีร่วมกัน` *(or `ครองราชย์ร่วมกัน`)* | `อยู่ด้วยกัน` = "lived together" (colloquial domestic phrasing!) |
| 500 | `Galba-Otho-Vitellius` | `กัลบา โอโท และวิเทลลิอุส (ปีที่สี่จักรพรรดิ)` | `กัลบา โอโท และวิเทลลิอุส (ปีแห่งสี่จักรพรรดิ)` | `ปีที่สี่จักรพรรดิ` = "the 4th emperor year" instead of "Year of the Four Emperors" |
| 503 | `nicaea1` | `สภาแห่งแรกของไนเซีย` | `การสังคายนาไนเซียครั้งที่ 1` | `สภา` = "parliament/council" instead of Thai church-history `สังคายนา` |
| 505 | `p52` | `พาไพรัส P52` | `ปาปิรุส P52` | Consistency with `L504` (`ปาปิรุส`) |
| 512, 514 | `Copernicus`, `Newton` | `นิโคเลาส์ โคเปอร์นิคัส`, `ไอแซกนิวตัน` | `นิโคลัส โคเปอร์นิคัส`, `ไอแซก นิวตัน` | Missing space in `ไอแซก นิวตัน`; standard Thai `นิโคลัส` |
| 522–523 | `northern-dynasties_c`, `southern-dynasties_c` | `ราชวงศ์เหนือ`, `ราชวงศ์ใต้` | `ราชวงศ์ทางเหนือ`, `ราชวงศ์ทางใต้` | Standard Thai historiography |
| 531–532 | `Abbasid_c`, `Mamluk_c` | `อับบาซิด คอลีฟะห์`, `สุลต่านมัมลุค` | `รัฐเคาะลีฟะฮ์อับบาซียะฮ์`, `รัฐสุลต่านมัมลูก` | Royal Institute Thai spelling (`รัฐเคาะลีฟะฮ์` / `รัฐสุลต่าน`) |

---

## Questions Before Applying Changes

1. **TH-1 (Era markers — `ก่อน ค.ศ.` / `ค.ศ.` vs. `ก่อน ส.ศ.` / `ส.ศ.` and Buddhist Era `พ.ศ.`)**: Standardize all active era markers — including the 32 `ส.ศ.` rows, 34 verbose `ปีก่อนคริสตกาล`/`คริสตศักราช` rows, 4 mixed `ค.ศ. ส.ศ.`/`ก่อน ส.ศ.` collisions (`L35`, `L36`, `L40`, `L78`), `L159`/`L161`, and the 4 Buddhist Era `พ.ศ.` rows (`L61`, `L70`, `L90`, `L94`) — to **`ก่อน ค.ศ.`** / **`ค.ศ.`** (matching `L5`, `L6`, and verified `jw.org/th` Appendix B9 `L457–L463`), plus add the missing period on `L459` (`ปี 537 ก่อน ค.ศ` → `ปี 537 ก่อน ค.ศ.`)?
2. **TH-2 (Circa `ค.`/`ซี.`, verse `(v5)`, and Watchtower `(w20 May)` markers)**: Replace all 22 broken `ค.`/`ซี.` circa markers with **`ประมาณ`**, translate English `(v5)`/`(v28)`/`(v30b)` in `L86` and `L92` to **`(ข้อ 5)`** / **`(ข้อ 30ข)`** (matching `L88`, `L94`), and standardize `L95` `(ห 20 พฤษภาคม)` to official JW Thai Watchtower citation **`(ห20 พ.ค.)`**?
3. **TH-3 (ZWSP `\u200b` cleanup on 15 rows)**: Strip all `\u200b` characters copied from `jw.org/th` HTML in `L15`, `L45`, `L183` (`checked=True`), and `L445–L456` (`checked=True`) so all 539 active rows are uniformly ZWSP-free?
4. **TH-4 (JW Thai NWT proper & book names)**: Align all biblical/book names with verified `jw.org/th` (*ฉบับแปลโลกใหม่*) spellings — including `L186` `Jared` (`checked=True`: `จาเร็ด` → **`ยาเรด`**), `L355` `2 กษัตริย์` → **`2 พงศ์กษัตริย์`**, `L235`/`L427`/`L428` (`ฮักไก`/`ไมก้า`/`เซฟาเนีย` → **`ฮักกัย`/`มีคาห์`/`เศฟันยาห์`**), `L14`/`L25`/`L42` (`ไนซาน`/`Ziv` → **`นิสาน`/`ศิฟ`**), and secular phonetics (`ไอแซค` → **`อิสอัค`**, `โจเซฟ` → **`โยเซฟ`**, `เดวิด` → **`ดาวิด`**, `โซโลมอน` → **`ซาโลมอน`**, `โจชัว` → **`โยชูวา`**, `โลต` → **`โลท`**, `ชัลลัม` → **`ชัลลุม`**, `โอมริ` → **`อมรี`**, `เจโออาฮาส` → **`เยโฮอาหาส`**, `แดเนียล` → **`ดาเนียล`**, etc.)?
