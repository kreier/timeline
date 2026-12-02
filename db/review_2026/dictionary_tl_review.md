# Audit & Proposed Fixes for `db/dictionary_tl.csv` (Branch `6.12`)

## Applied Status (2026-12-02, branch `6.12`)

- **Updated rows:** **152** active rows in `db/dictionary_tl.csv` (column 1 `text` only; header row, 33 `deprecated` rows, 33 `checked=True` rows, and all non-`text` columns preserved byte-for-byte unchanged).
- **Confirmed conventions applied:**
  - **TL-1:** Applied all unambiguous fixes across Sections 1–3 & 5 (restored dropped `B.C.E.` on L46–47, `Debora, Jael` on L208, `sa langit` on L49, `taon` on L140, date span on L4, `Lunes` on L67, `kasaysayan ng tao` on L180; fixed `Jeroboam` on L390, `Mga Dinastiya sa Timog` on L523, `Sama` on L282, `Jehoahaz` on L400, `(Manases` on L263; fixed voice/meaning inversions on `cornelius`, `Angloamerica2`, `erasmus`, `7times2`, `buddha2`, `lachish_letters`, `lachish_reliefs`, `world_population`, `Teotihuacan`, `missionary1`–`3`; translated English entries/footnotes and fixed grammar/typos including trailing space on L159).
  - **TL-2:** Standardized all `BC`/`BCE`/`CE`/`AD` variants and unpunctuated `B.C.E`/`C.E` (28 rows) to official JW Tagalog **`B.C.E.`** / **`C.E.`**.
  - **TL-3:** Localized all circa markers (`c.`, `c.563`, `c 100`) to **`mga`** (29 rows, including L36) and localized verse markers on L86, L88, L92 from `(v...)` to **`(tal. ...)`**.
  - **TL-4:** Standardized all Canaanite tribes (L320–327), footnotes (L350–369), and biblical names/books to verified JW Tagalog *Bagong Sanlibutang Salin* (`Jose`, `Moises`, `Josue`, `Atalia`, `Jeremias`, `Lakis`, `Gabaon`, `Mahalalel`, `Jera`, `Apocalipsis` on L134, `Hoshea` on L424, `Ester` on L85 and L225).
- **Post-edit verification:** Passed — 573 lines, 15 columns on every row, LF (`\n`) line endings, 0 edits to deprecated rows or columns `c != 1`, 3/3 Sumerian cuneiform parity (`gilgamesh`, `ur3`, `hammurabi`), `Barak` (L208) includes `Debora, Jael`, and 0 accidental leftovers (`BC`/`BCE`/`CE`/`AD`, `c.`, `(v...)`, broken era markers, or ZWSP).

---

## Summary of Findings

Out of 539 active translatable rows in [dictionary_tl.csv](../dictionary_tl.csv), only **33** are marked `checked=True` (mostly bare era/time-unit labels and empire date spans). Automated structural/Unicode checks confirm clean LF line endings, zero ZWSP/invisible characters, zero NFD decomposition issues, and exact Sumerian cuneiform parity on `gilgamesh` (L117), `ur3` (L151), and `hammurabi` (L152), as well as intact intentional multi-line splits on `daniel2_1`–`daniel2_12` (L445–456). Across the remaining 506 unchecked rows, **144 active rows** contain dropped content, factual/copy-paste errors, severe Google Translate inversions, untranslated English prose/footnotes, inconsistent `BC`/`CE`/`AD` markers, and JW Tagalog NWT (*Bagong Sanlibutang Salin*) mismatches:

| Issue Category | Affected Active Rows | Examples |
|---|---:|---|
| **1. Critical factual, dropped-content & missing-era bugs** | 15 | `Barak` (L208): **dropped Debora & Jael**; `Jeroboam` (L390): copy-pasted **`Jeroboam II`**; `southern-dynasties_c` (L523): **`Kanlurang Dinastiya`** ("Western" instead of "Southern"!); `event_temple_rebuilt` (L46) & `event_jerusalem_rebuilt` (L47): **dropped `B.C.E.`**; `millennium` (L140): **dropped `taon`** ("1000 reigns"); `event_1914` (L49): **dropped `sa langit`** ("in heaven"); `pdf_subject` (L4): **truncated** date span; `gilead_school` (L67): **dropped `Lunes`**; `circumcision` (L36): **dropped `c.`**; `timeline_created` (L180): **dropped `sa kasaysayan ng tao`** + `panahon`; `Manasseh2` (L263): truncated `(Manasse`; `Shammah` (L282): German **`Schammah`**; `Jehoahaz2` (L400): **`Jeoahaz`**; `Mahalalel` (L185): `Mahalaleel` |
| **2. Severe Google Translate blunders & voice inversions** | 17 | `cornelius` (L59): **`Nagbautismo si Cornelio`** (active voice = "Cornelius baptized [others]"); `Angloamerica2` (L132): dropped `Kapangyarihang Pandaigdig` + **active voice `sumasagisag sa`** ("symbolizes the feet"); `erasmus` (L53): **`Griegong salin`** ("Greek translation" instead of "Greek text"); `7times2` (L29): **`7 beses`** ("7 repetitions" instead of `7 panahon`); `buddha2` (L76): **`bilang kahalili`** ("as a successor"); `lachish_letters` (L114): **`Mga titik`** ("alphabet characters"); `world_population` (L142): **`Bilyon-bilyon ang populasyon...`**; `Teotihuacan` (L148): **`pyramids build`**; `missionary1`–`3` (L35, L37–38): **dropped `Misyonero`**; `Jerah` (L341): stray `si Jerah`; `jesus_service` (L25): `niJesus` |
| **3. Untranslated English, footnotes (`*_fn`), & biblical proper names** | 49 | `exile2` (L28), `king_south2` (L90), `king_north2` (L92), `american_civil_war` (L170), `tres_zapotes` (L161 `Septembre 3rd`), `oxyrhynchus` (L504), `Abbasid_c` (L531), `wulfila` (L534), `vandals_c` (L539); 8 Canaanite tribes (`Amorite`–`Hamathite`, L320–327) vs. NWT Genesis 10:16–18; 12 footnotes (L350–369) with English **`Joshua`**, **`Arameans`**, **`Assyrian`**, **`Hittite`**, **`Lydian`**, **`Amorite`**, **`Gibeon`**; `Joseph`/`Moses`/`Joshua`/`Athaliah`/`Jeremiah` |
| **4. Era markers, `c.`/verse markers & JW Tagalog NWT consistency** | 32 | 24 rows using `BC`/`CE`/`BCE`/`AD` instead of JW **`B.C.E.`/`C.E.`**; 4 rows missing final period (`B.C.E`/`C.E` on L37, L75, L81, L83); malformed `c.563`/`c.551`/`c 100` (L75, L78, L108); raw `(v5)`–`(v31a)` (L86, L88, L92); `Apo` (L134) vs. `Apocalipsis`; `Matt` (L179); `Hosea` for king `Hoshea` (L424) |
| **5. Grammar, spelling, word order & typography** | 31 | `Pagkabilango` (L39), `nong` (L74), `pagaalay` (L58), `Augosto` (L158), `Egypto` (L162 + missing `)`), `Xia dinastiya` (L160) & `Lê dinastiya` (L536), `Imperyo ng inca` (L528), `Timog na Song` (L509), `ulat ni Daniel` (L163–165), stray hyphens `-1455` (L52), `30 - Taong` (L32), `Exo.2:15` (L80), trailing space (L159), missing hyphens `Al-Khwarizmi` / `Al-Ghazali` |

---

## 1. Critical Factual, Dropped-Content & Missing-Era Bugs

| Line | Key | English | Current `text` | Proposed Fix | Issue |
|---:|---|---|---|---|---|
| 4 | `pdf_subject` | Timeline of human history from 4000 B.C.E. to present | `Timeline ng sangkatauhan` | `Timeline ng kasaysayan ng tao mula 4000 B.C.E. hanggang sa kasalukuyan` | **Truncated**: dropped `from 4000 B.C.E. to present` |
| 36 | `circumcision` | Circumcision issue at Antioch, conference in Jerusalem c. 49 C.E. | `Isyo ng pagtutuli sa Antioquia, kumperensya sa Jerusalem 49 C.E.` | `Isyu ng pagtutuli sa Antioquia, kumperensya sa Jerusalem c. 49 C.E.` | **Dropped `c.`** before `49 C.E.` + typo `Isyo` → `Isyu` |
| 46 | `event_temple_rebuilt` | Temple in Jerusalem rebuilt 515 B.C.E. | `Muling tinayo ang templo sa Jerusalem - 515` | `Muling itinayo ang templo sa Jerusalem noong 515 B.C.E.` | **Dropped `B.C.E.`** |
| 47 | `event_jerusalem_rebuilt` | Jerusalem wall rebuilt 455 B.C.E. | `Muling tinayo ang pader ng Jerusalem - 455` | `Muling itinayo ang pader ng Jerusalem noong 455 B.C.E.` | **Dropped `B.C.E.`** |
| 49 | `event_1914` | End of the time of the nations (Luke 21:24), God’s Kingdom starts to rule in heaven 1914 C.E. | `Katapusan ng panahon ng mga bansa (Lucas 21:24), kaharian ng Diyos nagsimulang mamahala -1914 C.E.` | `Katapusan ng panahon ng mga bansa (Lucas 21:24), nagsimulang mamahala sa langit ang Kaharian ng Diyos noong 1914 C.E.` | **Dropped `in heaven` (`sa langit`)** + lowercase `kaharian` + stray `-1914` |
| 67 | `gilead_school` | Watchtower Bible School of Gilead begins on Monday, February 1, 1943 | `Ang Watchtower Bible School of Gilead ay nagsimula , Pebrero 1, 1943` | `Nagsimula ang Watchtower Bible School of Gilead noong Lunes, Pebrero 1, 1943` | **Dropped `Monday` (`Lunes`)** + stray space before comma |
| 140 | `millennium` | God’s Kingdom begins its 1000-year reign (Revelation 5:9, 10; 20:4, 6) | `Simula ng 1000 na paghahari ng Kaharian ng Diyos (Apocalipsis 5:9, 10; 20:4, 6)` | `Sisimulan ng Kaharian ng Diyos ang 1,000-taóng paghahari nito (Apocalipsis 5:9, 10; 20:4, 6)` | **Dropped `taon` ("year")**, turning "1000-year reign" into "1000 reigns" |
| 180 | `timeline_created` | This timeline was created in 2023, the hottest year in human history and the last 125,000 years | `Itong timeline ay ginawa - 2023, pinakamainit na taon sa nakalipas 125,000 na panahon` | `Ang timeline na ito ay ginawa noong 2023, ang pinakamainit na taon sa kasaysayan ng tao at sa nakalipas na 125,000 taon` | **Dropped `in human history`** + mistranslated `years` as `panahon` ("seasons/eras") |
| 185 | `Mahalalel` | Mahalalel (Mahalaleel) | `Mahalaleel` | `Mahalalel` *(or `Mahalalel (Mahalaleel)`)* | Dropped primary NWT form **`Mahalalel`** (verified in Tagalog NWT Genesis 5:12–17) |
| 208 | `Barak` | Barak, Deborah, Jael | `Barak` | `Barak, Debora, Jael` | **Dropped Debora and Jael** |
| 263 | `Manasseh2` | (Manasseh | `(Manasse` | `(Manases` | **Truncated name** (`(Manasse`); align with L412 `Manases` and L264 `at Efraim)` |
| 282 | `Shammah` | Shammah | `Schammah` | `Sama` | German `Sch-` spelling left in; Tagalog NWT Genesis 36:13 uses **`Sama`** (`Samá` in older orthography; 1 Chron 1:37 `Shamah`) |
| 390 | `Jeroboam` | Jeroboam | `Jeroboam II` | `Jeroboam` | **Factual/copy-paste bug**: Jeroboam I labeled `Jeroboam II` (duplicating L403) |
| 400 | `Jehoahaz2` | Jehoahaz | `Jeoahaz` | `Jehoahaz` | Misspelled `Jeoahaz` (missing `h`); L401, L415, and Tagalog NWT 2 Kings 10:35 use **`Jehoahaz`** |
| 523 | `southern-dynasties_c` | Southern dynasties | `Kanlurang Dinastiya` | `Mga Dinastiya sa Timog` *(or `Katimugang mga Dinastiya`)* | **Wrong cardinal direction**: `Kanlurang` = **Western** instead of **Southern** (`Timog`)! |

---

## 2. Severe Google Translate Blunders & Voice Inversions

| Line | Key | English | Current `text` | Proposed Fix | Issue |
|---:|---|---|---|---|---|
| 3 | `pdf_title` | 6,000 Years of Human History — A Timeline | `6000 taon na paglalarawan na kasaysayan ng tao` | `6,000 Taon ng Kasaysayan ng Tao — Isang Timeline` | Broken MT (`paglalarawan na kasaysayan` = "illustration that is history"), missing `6,000` comma and `— Isang Timeline` |
| 25 | `jesus_service` | 3.5 years of Jesus’ service, executed Nisan 14, 33 C.E. | `3.5 taon na ministeryo niJesus, pinatay - Nisan 14, 33 C.E.` | `3.5 taon ng ministeryo ni Jesus, pinatay noong Nisan 14, 33 C.E.` | Missing space `niJesus` + choppy `-` |
| 29 | `7times2` | 7 times – 2520 years to the Messianic Kingdom 1914 C.E. (Daniel 4:23) | `7 beses – 2520 taon hanggang sa Mesiyanikong Kaharian 1914 C.E. (Daniel 4:23)` | `7 panahon – 2,520 taon hanggang sa Mesiyanikong Kaharian 1914 C.E. (Daniel 4:23)` | **`7 beses`** = "7 repetitions/occasions" instead of JW NWT Daniel 4:23 **`7 panahon`** ("7 periods") |
| 35 | `missionary1` | First Missionary Journey of Paul, c. 47-48 C.E. with Barnabas and John Mark | `Unang Paglalakbay ni Pablo, c. 47-48 C.E. kasama sina Bernabe at Juan Marcos` | `Unang Paglalakbay Bilang Misyonero ni Pablo, c. 47-48 C.E. kasama sina Bernabe at Juan Marcos` | **Dropped `Missionary`** |
| 37 | `missionary2` | Second Missionary Journey c. 49-52 C.E. with Silas (Silvanus) | `Ikalawang Paglalakbay ni Pablo c. 49-52 C.E kasama si Silas (Silvanus)` | `Ikalawang Paglalakbay Bilang Misyonero c. 49-52 C.E. kasama si Silas (Silvano)` | **Dropped `Missionary`** + added `ni Pablo` + missing `.` on `C.E.` |
| 38 | `missionary3` | Third Missionary Journey c. 52-56 C.E. | `Ikatlong Paglalakbay ni Pablo c. 52-56 C.E.` | `Ikatlong Paglalakbay Bilang Misyonero c. 52-56 C.E.` | **Dropped `Missionary`** + added `ni Pablo` |
| 53 | `erasmus` | Greek text of Christian Greek Scriptures published by Desiderius Erasmus of Rotterdam 1516 | `Griegong salin ng Kristiyanong Griegong Kasulatan inilathala ni Desiderius Erasmus ng Rotterdam 1516` | `Tekstong Griego ng Kristiyanong Griegong Kasulatan na inilathala ni Desiderius Erasmus ng Rotterdam noong 1516` | **`Griegong salin`** = "Greek translation" instead of **`Tekstong Griego`** ("Greek text")! |
| 59 | `cornelius` | Cornelius baptized at the end of 70 weeks (Daniel 9:24) in 36 C.E. | `Nagbautismo si Cornelio sa pagtatapos ng 70 linggo (Daniel 9:24) noong 36 C.E.` | `Nabautismuhan si Cornelio sa katapusan ng 70 linggo (Daniel 9:24) noong 36 C.E.` | **Active voice `Nagbautismo`** = "Cornelius baptized [others]" instead of passive `Nabautismuhan` |
| 76 | `buddha2` | Buddha alternatively c. 480-400 B.C.E. | `Buddha bilang kahalili c. 480-400 B.C.E.` | `Buddha, sa ibang pagtaya, c. 480-400 B.C.E.` | Literal MT **`bilang kahalili`** = "as a successor/substitute"! |
| 104 | `Moab` | Moab (older daughter) | `Moab (nakatandang anak )` | `Moab (nakatatandang anak na babae)` | Typo `nakatandang`, dropped `na babae`, stray space before `)` |
| 106 | `Herodotus` | Herodotus c. 484–425 B.C.E., writes The Histories | `Herodotus c. 484 – c. 425 BC, isinulat ang The History` | `Herodotus c. 484–425 B.C.E., isinulat ang The Histories` | Altered title `The Histories` → `The History` + `BC` + extra `c.` |
| 114 | `lachish_letters` | Lachish letters c. 590 B.C.E. | `Mga titik ng Lachish c. 590 B.C.E.` | `Mga liham sa Lakis c. 590 B.C.E.` | **`Mga titik`** = "alphabet letters" instead of **`Mga liham`**; Tagalog NWT uses **`Lakis`** |
| 115 | `lachish_reliefs` | Lachish reliefs c. 681 B.C.E. | `Mga relief ng Lachish c. 681 B.C.E.` | `Mga ukit sa Lakis c. 681 B.C.E.` *(or `Mga relief sa Lakis c. 681 B.C.E.`)* | Untranslated `relief` + `Lachish` → **`Lakis`** |
| 132 | `Angloamerica2` | The Anglo-American World Power is symbolized by the feet of iron mixed with clay in the prophecy in Daniel 2:33, 41-43 | `Ang Anglo-Amerikano ay sumasagisag sa paa na bakal na hinaluan ng putik sa hula sa Daniel 2:33, 41-43` | `Ang Kapangyarihang Pandaigdig na Anglo-Amerikano ay sinasagisagan ng mga paang bakal na hinaluan ng luwad sa hula sa Daniel 2:33, 41-43` | **Double blunder**: dropped `Kapangyarihang Pandaigdig` + **active voice `sumasagisag sa`** ("symbolizes") instead of passive **`sinasagisagan ng`** |
| 142 | `world_population` | World population in billions in the last 2000 years | `Bilyon-bilyon ang populasyon ng mundo sa nakalipas na 2000 taon` | `Populasyon ng mundo sa bilyon sa nakalipas na 2,000 taon` | Mistranslated chart title as assertion ("world's population is billions and billions") |
| 148 | `Teotihuacan` | Largest city in the Americas, pyramids built c. 200 C.E. | `Pinakamalaking lungsod sa Americas, pyramids build c. 200 C.E.` | `Pinakamalaking lungsod sa Amerika, itinayo ang mga piramide c. 200 C.E.` | Garbled English **`pyramids build`** + untranslated `Americas` |
| 341 | `Jerah` | Jerah | `si Jerah` | `Jera` *(or `Jerah`)* | Stray Tagalog personal marker **`si`** in standalone genealogy box; Tagalog NWT Genesis 10:26 uses **`Jera`** |

---

## 3. Untranslated English, Footnotes (`*_fn`), Proper Names & Canaanite Tribes

### A. Standalone Entries & Historical Figures (17 rows)

| Line | Key | English | Current `text` | Proposed Fix | Issue |
|---:|---|---|---|---|---|
| 28 | `exile2` | Exile | `Exile` | `Pagkatapon` *(or `Pagkabihag`)* | Untranslated English |
| 56 | `king_james` | King James Bible 1611 | `King James Bible 1611` | `Bibliyang King James 1611` | Untranslated `Bible` (cf. L54–55) |
| 60 | `columbus` | End of the pre-Columbian period in the Americas 1492 | `Pagtatapos ng pre-columbian period sa Americas 1492` | `Pagtatapos ng panahon bago si Columbus sa Amerika 1492` | Untranslated `pre-columbian period` & `Americas` |
| 61 | `declaration_independence` | Declaration of Independence of 13 colonies in America 1776 | `Deklarasyon ng kalayaan ng 13 kolonya sa America 1776` | `Deklarasyon ng Kalayaan ng 13 kolonya sa Amerika 1776` | Untranslated `America` |
| 70 | `cold_war` | Geopolitical situation labeled “Cold War” 1945-1991 | `Geopolitikal na sitwasyon - "Cold War" 1945-1991` | `Heopolitikal na sitwasyong tinawag na “Cold War” 1945-1991` | Dropped `labeled` + choppy `-` |
| 90 | `king_south2` | British Empire 1870, Anglo-American World Power since 1914 | `British empire 1870, Anglo-American World Power mula noong 1914` | `Imperyo ng Britanya 1870, Kapangyarihang Pandaigdig na Anglo-Amerikano mula noong 1914` | Untranslated English phrases + lowercase `empire` |
| 92 | `king_north2` | Germany with Emperor William I 1871 (v28), 1914 (v29), 1935 (v30b), 1939 (v31a) | `Germany kasama si Emperor William I 1871 (v28), 1914 (v29), 1935 (v30b), 1939 (v31a)` | `Alemanya kasama si Emperador William I 1871 (v28), 1914 (v29), 1935 (v30b), 1939 (v31a)` | Untranslated `Germany`, `Emperor` (see Q3 for `(v28)`) |
| 95 | `king_north5` | Russia since 2017 (w20 May) | `Russia mula noong 2017 (w20 May)` | `Russia mula noong 2017 (w20 Mayo)` | Untranslated `May` → `Mayo` |
| 105 | `rosetta` | Rosetta stone 196 B.C.E. | `Rosetta stone 196 B.C.E.` | `Batong Rosetta 196 B.C.E.` | Untranslated `stone` |
| 129 | `gonghe` | Gonghe Regency 841-828 B.C.E. | `Gonghe Regency 841-828 BC` | `Rehensiyang Gonghe 841-828 B.C.E.` | Untranslated `Regency` + `BC` |
| 147 | `maya_postclassic_c` | Maya civilization – Postclassic period | `Kabihasnang Maya – postclassic period` | `Kabihasnang Maya – panahong postklasiko` | Untranslated `postclassic period` |
| 151 | `ur3` | Ur III Dynasty 𒋀𒀕𒆠 | `Ur III Dynasty 𒋀𒀕𒆠` | `Dinastiyang Ur III 𒋀𒀕𒆠` | Untranslated `Dynasty` (cuneiform preserved byte-for-byte) |
| 154 | `al-azhar` | Al-Azhar University established in Cairo | `Ang Al Azhar University ay itinatag sa Cairo` | `Itinatag ang Unibersidad ng Al-Azhar sa Cairo` | Untranslated `University` + missing hyphen `Al-Azhar` |
| 161 | `tres_zapotes` | September 3rd, 32 B.C.E. | `Septembre 3rd, 32 B.C.E.` | `Setyembre 3, 32 B.C.E.` | Untranslated English `3rd` + Spanish/French typo `Septembre` |
| 168 | `edo_c` | Edo period in Japan | `Panahon ng Edo sa Japan` | `Panahon ng Edo sa Hapon` *(or keep `Japan`)* | English `Japan` (optional localization to `Hapon`) |
| 170 | `american_civil_war` | American Civil War 1861-1865 | `American Civil War 1861-1865` | `Digmaang Sibil ng Amerika 1861-1865` | Untranslated English |
| 176 | `black_death` | Black Death 1346-1353 | `Black death 1346-1353` | `Itim na Kamatayan 1346-1353` *(or `Black Death 1346-1353`)* | Untranslated + lowercase `death` |
| 504 | `oxyrhynchus` | Oxyrhynchus Papyri | `Oxyrhynchus Papyri` | `Mga Papiro ng Oxyrhynchus` | Untranslated `Papyri` |
| 505 | `p52` | Papyrus P52 | `Papyrus P52` | `Papiro P52` | Untranslated `Papyrus` |
| 525 | `byzantine_empire_c` | Byzantine Empire | `Imperyong Byzantine` | `Imperyong Bizantino` | Mixed Tagalog/English `Byzantine` |
| 531 | `Abbasid_c` | Abbasid Caliphate | `Abbasid Caliphate` | `Kalipatong Abbasid` | Untranslated `Caliphate` (cf. L532 `Sultanato ng Mamluk`) |
| 534 | `wulfila` | Wulfila Bible | `Wulfila Bible` | `Bibliyang Wulfila` | Untranslated `Bible` (cf. L52 `Bibliyang Gutenberg`) |
| 539 | `vandals_c` | Vandals | `Vandals` | `Mga Vandal` | Untranslated English plural (cf. L172 `Kaharian ng mga Vandal at Alan`) |
| 540 | `lombard_c` | Lombard Kingdom | `Kaharian ng Lombard` | `Kaharian ng mga Lombard` | Missing `mga` (cf. L172/L174) |

*(Note: L63 `Isinulat ang Dead Sea Scrolls` uses the widely accepted form `Dead Sea Scrolls` seen on `jw.org/tl`, so it is kept as-is unless `Mga Balumbon sa Dagat na Patay` is preferred.)*

### B. Biblical Names & Canaanite Tribes (L203–L430, 13 rows)

Verified against the official Tagalog *Bagong Sanlibutang Salin* on `jw.org/tl` (especially Genesis 10:16–18 and 2 Kings 11:1):

| Line | Key | English | Current `text` | Proposed Fix | JW Tagalog NWT Basis |
|---:|---|---|---|---|---|
| 203 | `Joseph` | Joseph | `Joseph` | `Jose` | Already `Jose` at L82 & L162; Gen 37:2 / 45:11 uses **`Jose`** |
| 227 | `moses3` | Moses | `Moses` | `Moises` | Already `Moises` at L80 & L204 |
| 228 | `joshua2` | Joshua | `Joshua` | `Josue` | Already `Josue` at L369; NWT book/person is **`Josue`** |
| 320 | `Amorite` | Amorite | `Amorite` | `Amorreo` | Gen 10:16 NWT (`mga Amorreo`) |
| 321 | `Girgashite` | Girgashite | `Girgashite` | `Girgasita` | Gen 10:16 NWT (`mga Girgasita`) |
| 322 | `Hivite` | Hivite | `Hivite` | `Hivita` | Gen 10:17 NWT (`mga Hivita`; matches L369) |
| 323 | `Arkite` | Arkite | `Arkite` | `Arkeo` | Gen 10:17 NWT (`mga Arkeo`) |
| 324 | `Sinite` | Sinite | `Sinite` | `Sinita` | Gen 10:17 NWT (`mga Sinita`) |
| 325 | `Arvadite` | Arvadite | `Arvadite` | `Arvadita` | Gen 10:18 NWT (`Arvadita`) |
| 326 | `Zemarite` | Zemarite | `Zemarite` | `Zemarita` | Gen 10:18 NWT (`Zemarita`) |
| 327 | `Hamathite` | Hamathite | `Hamatite` | `Hamateo` | Gen 10:18 NWT (`Hamateo`) |
| 386 | `Athaliah` | Queen Athaliah | `Reyna Athalia` | `Reyna Atalia` | 2 Kings 11:1 NWT uses **`Atalia`** |
| 430 | `Jeremiah` | Jeremiah | `Jeremiah` | `Jeremias` | Already `Jeremias` at L27; NWT book is **`Jeremias`** |

### C. Footnotes Cluster (L349–L369, 12 rows)

Several footnotes retain English demonyms/book names (`Joshua`, `Arameans`, `Assyrian`, `Hittite`, `Lydian`, `Amorite`, `Gibeon`) or drop the plural marker `Mga`:

| Line | Key | Current `text` | Proposed Fix | Issues |
|---:|---|---|---|---|
| 350 | `Canaan_fn` | `2) mga Canaanita: Joshua 13:3` | `2) Mga Canaanita: Josue 13:3` *(or `Mga Cananeo`)* | Lowercase `mga` + English `Joshua` |
| 351 | `Aram_fn` | `3) Arameans: Oseas 12:12` | `3) Mga Arameano: Oseas 12:12` | Untranslated `Arameans` + missing `Mga` |
| 353 | `Asshur_fn` | `5) Mga Assyrian: Ezekiel 27:23` | `5) Mga Asiryano: Ezekiel 27:23` | Untranslated `Assyrian` |
| 355 | `Cush_fn` | `7) Etiope [Cusita]: 2 Hari 19:9` | `7) Mga Etiope [Cusita]: 2 Hari 19:9` | Missing `Mga` (cf. L349–354, L356–369) |
| 358 | `Ammon_fn` | `10) Mga Ammonita: Joshua 12:2` | `10) Mga Ammonita: Josue 12:2` | English `Joshua` |
| 361 | `Teman_fn` | `13) Temanita: Job 42:7` | `13) Mga Temanita: Job 42:7` | Missing `Mga` |
| 363 | `Heth_fn` | `15) Mga Hittite: Genesis 15:20` | `15) Mga Hitita: Genesis 15:20` | English `Hittite`; NWT Gen 15:20 uses **`Mga Hitita`** |
| 364 | `Jebusite_fn` | `16) Mga Jebusita: Joshua 15:63` | `16) Mga Jebuseo: Josue 15:63` | English `Joshua` + align with L319 / NWT Gen 10:16 **`Jebuseo`** |
| 366 | `Lud_fn` | `17) Mga Lydian: 1 Cronica 1:17` | `17) Mga Lidio: 1 Cronica 1:17` *(or `Mga Lydiano`)* | English `Lydian` |
| 367 | `Ishmael_fn` | `18) Ismaelita: Genesis 37:27` | `18) Mga Ismaelita: Genesis 37:27` | Missing `Mga` |
| 368 | `Amorite_fn` | `19) Mga Amorite: Hukom 6:10` | `19) Mga Amoreo: Hukom 6:10` | English `Amorite`; NWT Judg 6:10 uses **`Mga Amoreo`** |
| 369 | `Hivite_fn` | `20) Mga Hivita [Gibeon]: Josue 9:3, 7` | `20) Mga Hivita [Gabaon]: Josue 9:3, 7` | English `Gibeon`; NWT Josue 9:3 uses **`Gabaon`** |

---

## 4. Era Markers, `c.` / Verse Markers & JW Tagalog NWT Consistency

### A. Era Markers (`B.C.E.` / `C.E.`)
Verified on `jw.org/tl`: JW Tagalog publications use **`B.C.E.`** and **`C.E.`** (already set at L5–L6). However, **24 rows** still use secular/unpunctuated `BC`, `CE`, `BCE`, or `AD`, and **4 rows** drop the trailing period:
- **`CE` / `BCE` / `BC` / `AD` → `C.E.` / `B.C.E.` (24 rows):**
  - L41 `rome2` (`65 CE` → `65 C.E.`)
  - L43 `event_division_kingdom` (`997 BCE` → `997 B.C.E.`)
  - L57 `69weeks3` (`29 CE` → `29 C.E.`)
  - L73 `leningrad_codex` (`AD 1008` → `1008 C.E.`)
  - L85 `persia` (`490 BCE`, `480 BCE` → `490 B.C.E.`, `480 B.C.E.`)
  - L106–107, L109–111, L113 (`Herodotus`, `Aristotle`, `Pythagoras`, `Plato`, `Socrates`, `Cicero`: `BC` → `B.C.E.`)
  - L120–125, L129–130, L159 (`shang-dynasty`, `western-zhou`, `qin-dynasty`, `western-han`, `three-kingdoms`, `sixteen-kingdoms`, `gonghe`, `Ashoka`, `xia-dynasty2`: `BC`/`CE` → `B.C.E.`/`C.E.`)
  - L466, L468–470 (`eastern-zhou`, `eastern-han`, `northern-dynasties`, `southern-dynasties`: `BC`/`CE` → `B.C.E.`/`C.E.`)
- **Missing period on `B.C.E` / `C.E` (4 rows):** L37 (`C.E`), L75 (`B.C.E`), L81 (`B.C.E`), L83 (`B.C.E`).

### B. Circa (`c.`) & Verse (`(v5)`) Markers
- **Malformed `c.` spacing/punctuation (3 rows):** L75 `buddha` (`c.563-c.483` → `c. 563–c. 483`), L78 `confucius` (`c.551-c.479` → `c. 551–c. 479`), L108 `Ptolemy` (`c 100` → `c. 100`). (See Q3 on keeping `c.` vs. `mga`.)
- **Verse markers (3 rows):** L86 `king_north`, L88 `king_south`, L92 `king_north2` leave English `(v5)`, `(v10)`, `(v11, 12)`, `(v15, 16)`, `(v18, 19)`, `(v20)`, `(v21-24)`, `(v28)`, `(v29)`, `(v30b)`, `(v31a)`. (See Q3 on keeping `(v5)` vs. `(t. 5)` / `(tal. 5)`.)

### C. JW Tagalog NWT Book & Name Consistency (3 rows)
- **L134 `destruction_babylon`**: Uses abbreviated `(Apo 17:3, 15-18; 18:9, 10)` while L139, L140, L141, and L464 spell out **`Apocalipsis`** (verified official JW Tagalog NWT title). Recommend `Apocalipsis 17:3, 15-18; 18:9, 10`.
- **L179 `tribulation`**: `(Mar 13:19; Dan 12:1; Matt 24:21, 22)` — untranslated English abbreviation **`Matt`** (and `Mar`/`Dan`); standardize to `(Marcos 13:19; Daniel 12:1; Mateo 24:21, 22)`.
- **L424 `Hoshea`**: Currently `Hosea`, which conflates the Israelite king **Hoshea** (2 Kings 17:1 on `jw.org/tl`) with the prophet Hosea (L425 `Oseas`). Recommend **`Hoshea`**.

---

## 5. Grammar, Spelling, Word Order & Typography

| Line | Key | Current `text` | Proposed Fix | Issue |
|---:|---|---|---|---|
| 32 | `30_year_war` | `30 - Taong Digmaan sa Europa 1618-1648` | `Digmaang Tatlumpung Taon sa Europa 1618-1648` | Awkward spacing `30 - Taong` |
| 34 | `caleb` | `higit 85 na taon` | `higit sa 85 taon` *(or `mahigit 85 taon`)* | Missing `sa` |
| 39 | `caesarea` | `Pagkabilango ni Pablo sa Caesarea c. 56-58 C.E.` | `Pagkabilanggo ni Pablo sa Cesarea c. 56-58 C.E.` | Typo `Pagkabilango` (`-ngg-`, cf. L40–41) |
| 48 | `event_destruction_jerusalem2` | `Pagkawasak ng Jerusalem 70 C.E.- Roma (kay Titus)` | `Pagkawasak ng Jerusalem 70 C.E. ng Roma sa ilalim ni Titus` | Choppy `70 C.E.- Roma (kay Titus)` |
| 51 | `vulgate` | `Natapos ni Jerome ang Vulgate (salin sa Latin ng bibliya) c. 405 C.E.` | `Natapos ni Jerome ang Vulgate (salin sa Latin ng Bibliya) c. 405 C.E.` | Lowercase `bibliya` → `Bibliya` |
| 52 | `gutenberg` | `Ang Bibliyang Gutenberg ay inilimbag -1455` | `Ang Bibliyang Gutenberg ay inilimbag noong 1455` | Stray `-1455` |
| 58 | `ransom` | `Kalagitnaan ng linggo "patitigilin ang pagaalay" Dan 9:27` | `Kalagitnaan ng linggo “patitigilin ang pag-aalay” Daniel 9:27` *(or NWT `hain`)* | Missing hyphen `pagaalay`; straight quotes; `Dan` |
| 66 | `jehovahs_witnesses` | `Estudyante ng Bibliya may bagong pangalan - Mga Saksi ni Jehova (Isaias 43:10, 12) sa Columbus, Ohio, 1931` | `Tinanggap ng mga Estudyante ng Bibliya ang bagong pangalan – Mga Saksi ni Jehova (Isaias 43:10, 12) sa Columbus, Ohio, 1931` | Telegraphic MT missing verb |
| 68 | `new_world_translation1` | `“New World Translation of the Holy Scriptures” na inilabas sa Manchester, England - Hunyo 18, 1960, ay binalik ang pangalang Jehova sa maraming bahagi ng Bibliya` | `“Bagong Sanlibutang Salin ng Banal na Kasulatan” na inilabas sa Manchester, England noong Hunyo 18, 1960, ay ibinalik ang pangalang Jehova sa maraming bahagi ng Bibliya` | English book title (cf. L69), `- Hunyo`, `binalik` → `ibinalik` |
| 74 | `john` | `Isinulat ni Juan ang “Apocalipsis” nong ipinatapon sa Patmos 96-98 C.E.` | `Isinulat ni Juan ang “Apocalipsis” noong ipinatapon sa Patmos 96-98 C.E.` | Colloquial/typo `nong` → `noong` |
| 79 | `hijrah` | `Hijrah - Paglakbay sa Mecca - Medina 16 Hulyo 622` | `Hijrah – Paglalakbay mula Mecca patungong Medina, 16 Hulyo 622` | `Paglakbay` → `Paglalakbay`; `sa` → `mula ... patungong` |
| 80 | `moses_escape` | `1553 B.C.E. Kailangang makatakas si Moises sa Ehipto - Exo.2:15, Gawa 7:23` | `1553 B.C.E. Kailangang makatakas si Moises sa Ehipto – Exodo 2:15, Gawa 7:23` | Missing space in `Exo.2:15` |
| 96 | `time_of_end` | `Presensya ni Kristo, Konklusyon ng sistema ng mga bagay (Mateo 24:3), ang mga huling araw (2 Timoteo 3:1)` | `Presensiya ni Kristo, Katapusan ng sistema ng mga bagay (Mateo 24:3), ang mga huling araw (2 Timoteo 3:1)` | `Konklusyon` → `Katapusan` |
| 97 | `time_of_end2` | `Mga huling Araw` | `Mga huling araw` | Inconsistent capitalization `Araw` |
| 119 | `gregorian` | `Kalendaryo na Gregorian 1582` | `Kalendaryong Gregorian 1582` | Missing `-ng` linker |
| 141 | `great_crowd` | `Isang malaking pulutong ang makaligtas sa Armagedon (Apocalipsis 7:9, 14; Awit 37:9-11)` | `Isang malaking pulutong ang makaliligtas sa Armagedon (Apocalipsis 7:9, 14; Awit 37:9-11)` | Future aspect `makaligtas` → `makaliligtas` |
| 144 | `holy_roman_empire_c` | `Banal na Imperyong Romano – Kinilalang Banal na Imperyong Romano ng Bansang Aleman noong 1512` | `Banal na Imperyong Romano – kilala bilang Banal na Imperyong Romano ng Bansang Aleman pagkatapos ng 1512` | `after 1512` translated as `noong 1512` ("in 1512") |
| 146 | `maya_classic_c` | `Kabihasnang Maya – klasikong panahon` | `Kabihasnang Maya – Klasikong panahon` | Lowercase `klasikong` |
| 153 | `Al-Khwarizmi` | `Isinulat ni al Khwarizmi ang Al Jabr (Algebra)` | `Isinulat ni al-Khwarizmi ang Al-Jabr (Algebra)` | Missing hyphens |
| 158 | `maya_calendar` | `Kinalkula na pasimula ng Kalendaryo Maya Augosto 11, 3114 B.C.E.` | `Kinalkula na simula ng Kalendaryong Maya, Agosto 11, 3114 B.C.E.` | Typo `Augosto` → `Agosto` + `Kalendaryong` |
| 160 | `xia-dynasty2_c` | `Xia dinastiya ng Tsina` | `Dinastiyang Xia sa Tsina` | Inverted word order (cf. L177, L506, L515) |
| 162 | `joseph_jacob_reunited` | `Jose at Jacob nagpisan muli sa Egypto – 1728 B.C.E. (Gen 45:11; 47:9` | `Muling nagkita sina Jose at Jacob sa Ehipto – 1728 B.C.E. (Gen 45:11; 47:9)` | **Missing closing `)`** + `Egypto` → `Ehipto` + `nagpisan` |
| 163 | `king_south_light_c` | `Hari ng Timog ulat ni Daniel 11` | `Hari ng Timog mula sa Daniel 11` | `ulat ni Daniel` = "report by Daniel" instead of `from` |
| 164 | `king_north_light_c` | `Hari ng Hilaga ulat ni Daniel 11` | `Hari ng Hilaga mula sa Daniel 11` | Same as L163 |
| 165 | `daniel2_iron_c` | `Bakal na binti ulat ni Daniel 2` | `Mga binting bakal mula sa Daniel 2` | Same as L163 |
| 291 | `Korah_Gatam` | `Korah, Gatam` | `Kora, Gatam` | Align `Korah` with L290 `Kora` (Gen 36:11, 16) |
| 509 | `southern-song_c` | `Timog na Song` | `Katimugang Song` *(or `Timog Song`)* | Unnatural `na` linker (cf. L510 `Hilagang Song`) |
| 522 | `northern-dynasties_c` | `Hilagang Dinastiya` | `Mga Dinastiya sa Hilaga` *(or `Hilagang mga Dinastiya`)* | Singular for plural `Northern dynasties` |
| 528 | `inca_empire_c` | `Imperyo ng inca` | `Imperyong Inca` | Lowercase `inca` |
| 533 | `Al-Ghazali` | `Al Ghazali` | `Al-Ghazali` | Missing hyphen |
| 536 | `le_dynasty_c` | `Lê dinastiya` | `Dinastiyang Lê` | Inverted word order (cf. L535 `Dinastiyang Trần`) |

*(Plus trailing whitespace removal on L159 `xia-dynasty2`, and leaving L19 `age_kings` `' '` untouched as an intentional layout spacer.)*

---

## Questions Before Applying Changes

- **TL-1**: Apply all unambiguous fixes in Sections 1–3 & 5 (restoring dropped `B.C.E.` on L46–47, `Debora, Jael` on L208, `sa langit` on L49, `taon` on L140, `c.` on L36, date span on L4, `Lunes` on L67, and `kasaysayan ng tao` on L180; fixing `Jeroboam II` → `Jeroboam` on L390, `Kanlurang Dinastiya` → `Mga Dinastiya sa Timog` on L523, `Schammah` → `Sama` on L282, `Jeoahaz` → `Jehoahaz` on L400, `(Manasse` → `(Manases` on L263; fixing active/meaning inversions on `cornelius`, `Angloamerica2`, `erasmus`, `7times2`, `buddha2`, `lachish_letters`, `world_population`, `Teotihuacan`, `missionary1`–`3`; translating English entries/footnotes and cleaning grammar/typos)?
- **TL-2**: Standardize all `BC`/`BCE`/`CE`/`AD` variants and unpunctuated `B.C.E`/`C.E` (28 rows total) to official JW Tagalog **`B.C.E.`** / **`C.E.`**?
- **TL-3**: For circa and verse abbreviations, keep compact **`c.`** (fixing `c.563`/`c 100`) or localize to **`mga`**; and on L86, L88, L92, keep **`(v5)`** or localize to **`(t. 5)`** / **`(tal. 5)`**?
- **TL-4**: Standardize all Canaanite tribes (L320–327), footnotes (L350–369), and biblical names (`Jose`, `Moises`, `Josue`, `Atalia`, `Jeremias`, `Lakis`, `Gabaon`, `Mahalalel`, `Jera`) to verified JW Tagalog *Bagong Sanlibutang Salin* spellings, and also update **`L134` `Apo`** → **`Apocalipsis`**, **`L424` `Hosea`** → **`Hoshea`**, and **`L225` `Esther`** → **`Ester`** (or keep `Esther`)?
