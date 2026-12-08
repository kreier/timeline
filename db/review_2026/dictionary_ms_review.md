# Audit & Proposed Fixes for db/dictionary_ms.csv (Branch 6.12)

## Applied Status (2026-12-08, branch `6.12`)

- **Updated rows**: **230** active rows in `db/dictionary_ms.csv` (column `text` only; 231 reviewed entries including `L48` `event_destruction_jerusalem2` `70 C.E.` → `70 M` per MS-2, with `L369` `Hivite_fn` already matching `20) Orang Hewi [Gibeon]: Yosua 9:3, 7`).
- **Confirmed conventions applied**:
  - **MS-1**: Applied all unambiguous Sections 1–3 & 5 fixes (restored `L208` `Barak, Debora, Yael`, fixed `L41` `Paulus dihukum mati`, `L137` `biri-biri daripada kambing`, `L141` `kumpulan besar`, `L83`/`L101` `penindasan`, `L244` `Lot`, `L509–L510` `Song Selatan`/`Song Utara`, `L537` `Pembesar Trịnh dan pembesar Nguyễn`, footnotes `L350–L368`, and `L403` `Yerobeam II`).
  - **MS-2**: Standardized all era markers to periodless **`SM`** / **`M`** (including `L48` `70 M`), and stripped spurious `C.E.` from `ww1` (`L30`), `ww2` (`L31`), `mohammed` (`L77`), and `mongol_empire` (`L145`).
  - **MS-3**: Preserved **ASCII digits (`0–9`)** across all rows (including `L2` `6.12` and `L505` `Papirus P52`).
  - **MS-4**: Localized circa markers to **`kira-kira`**, Daniel 11 verse markers to **`(ay. ...)`**, `W20 Mei` to **`(w20.05)`**, and JW Malay NWT terms (`Bible`, `Kitab Suci Terjemahan Dunia Baharu`, `Kodeks`); `L135` (`peace_security` with `QfR 26/2, 25/11`) was not flagged in the review and was kept unchanged.
- **Verification**: Confirmed 573 LF lines, 15 columns per row, byte-for-byte preservation of header, all 33 `deprecated` rows, and all non-`text` columns (`c != 1`), 3/3 Sumerian cuneiform parity (`gilgamesh`, `ur3`, `hammurabi`), `Barak` restoring Debora & Yael, zero blank active rows, zero ZWSP/BOM, NFC normalization, and ASCII digits only.

## Summary of Findings

Out of **539 active translatable rows** (plus 33 `deprecated` rows, 573 LF lines total, 15 columns) in [dictionary_ms.csv](../dictionary_ms.csv), **192** are marked `checked=True` (mainly era anchors `SM`/`M`, Daniel 2 chart boxes, judges/kings/prophets, and Genesis 10 names) and **186** currently have `text == english` (including 26 pure numeric date ranges, valid shared names like `Adam`/`Daniel`/`Meiji`, and dozens of untranslated English entries).

Automated structural and Unicode checks found **0** blank active rows, **0** ZWSP/BOM/ZWNJ/ZWJ artifacts, **0** non-NFC strings, **0** cross-script homoglyphs, **0** duplicated consecutive tokens, and **3/3** intact Sumerian cuneiform entries (`gilgamesh` L117, `ur3` L151, `hammurabi` L152). Intentional layout splits are preserved cleanly: `age_kings` (L19 `tahun` with blank `english` paired with `became_king` L50 `menjadi raja pada usia`) and two-line Daniel 2 chart splits (`L448–449` `Kores memerintahkan orang` / `Yahudi kembali ke Yerusalem`; `L455–456` `Kuasa Dunia Inggeris dan` / `Amerika muncul`).

Across the remaining unchecked rows (plus one `checked=True` punctuation slip at L403 `Yerobeam II:`), **231 active rows** require fixes:

| Issue Category | Flagged Active Rows | Examples |
|---|---:|---|
| **1. Critical factual, dropped-content, copy-paste & legacy-key bugs** | 12 | `rome2` (L41): **`Paul Dihidupkan`** ("Paul brought to life" instead of executed!); `sheep_goat` (L137): **`kambing dan kambing`** ("goats and goats"!); `Barak` (L208): **dropped Debora & Yael**; `affliction1` (L101): **dropped `affliction`**; `great_crowd` (L141): `Orang ramai` (dropped "great"); `pdf_subject` (L4): truncated; `ww1`/`ww2`/`mohammed`/`mongol_empire` (L30–31, L77, L145): hallucinated `C.E.`; `Schammah` (L282): German `Sch-`; `revival_le_dynasty_c` (L537): stale `Dinasti Lê Revival` |
| **2. Severe Google Translate blunders & homonym traps** | 30 | `Lot` (L244): **`Banyak`** ("a lot"!); `southern-song_c`/`northern-song_c` (L509–510): **`Lagu Selatan`/`Lagu Utara`** ("music song"!); `Ashoka` (L130): **`ms 304-232 SM`** (`c.` → *muka surat* "page"!); `affliction` (L83): **`penghapusan`** ("annihilation" instead of `penindasan`); `69weeks3` (L57): **`perkhidmatannya ke -29`** ("29th service"!); `jesus_service` (L25): `dilaksanakan` ("implemented"); `Teotihuacan` (L148): active **`piramid membina`**; `event_division_kingdom` (L43): `Bahagian Israel`; `Mamluk_c` (L532): `Mamluk Kesultanan`; `new_world_translation1`/`2` (L68–69): Indonesian `Terjemahan Dunia Baru` & broken syntax |
| **3. Untranslated English, footnotes (`*_fn`), & proper names** | 122 | 42 standalone/historical/dynasty rows (`Deluge` L12, `Journey` L79, `Battle Actium` L88, `Moabite Stone` L116, `Gonghe Regency` L129, `Babylon the Great` L134, `Tempoh Postclassic` L147, `Western Zhou` L516, `Imperial China` L507); **61** untranslated/mismatched biblical names in L184–L379 (`Joshua`, `Caleb`, `Sarah`, `Rebekah`, `Rachel`, `Leah`, `Levi`, `Abel`, `Cainan`/`Mahalaleel`, `ZERAH`, `Jetur`); **19** footnotes in L350–L369 mixing English demonyms/books (`Arameans`, `Joshua`, `19) Hakim`) |
| **4. Era markers (`SM`/`M`), circa/verse markers & JW NWT consistency** | 38 | Mixed `B.C.E.`/`BCE`/`B.C.E`/`C.E.`/`CE`/`AD` vs. JW Malay `SM`/`M` (L85 mixes `490 BCE` & `480 SM`; L123 mixes `207 SM` & `9 CE`); raw `c.`/`C.`/`C` across 24+ rows; English `(v5)`/`(V5)`/`(W20 Mei)`; `Matt`/`Gen` vs. `Mat`/`Kej`; `king_south2` (L90) `Anglo-Amerika` vs. L444/L455 `Inggeris dan Amerika` |
| **5. Grammar, capitalization, hyphen spacing & typography** | 29 | **`checked=True` L403 `Yerobeam II:`** (stray colon); stray spaces before hyphens (`ke -4`, `Saksi -Saksi`, `Hari -hari`, `Bangsa -bangsa`, `berbilion -bilion`); stray spaces in verse refs (`12: 9`, `7: 6`, `11: 32-39`); spatial `ke` for date span (L11, L14, L24, L29); `timeline_created` (L180 `125,000 tahun yang lalu` = "ago" instead of "last"); lowercase/title-case slips |

---

## 1. Critical Factual, Dropped-Content, Copy-Paste & Legacy-Key Bugs

All 3 Sumerian cuneiform entries (`L117` `gilgamesh`, `L151` `ur3`, `L152` `hammurabi`) preserve their cuneiform signs byte-for-byte (though `L151` needs capitalization `Dinasti Ur III`). The 12 critical active rows below contain factual inversions, dropped content, hallucinated eras, German carryover, or stale pre-sync translations:

| Line | Key | English | Current `text` | Proposed Fix | Issue |
|---:|---|---|---|---|---|
| 4 | `pdf_subject` | Timeline of human history from 4000 B.C.E. to present | `Garis masa manusia` | `Garis masa sejarah manusia dari 4000 SM hingga kini` | Truncated (dropped `sejarah` and `4000 SM hingga kini`) |
| 30 | `ww1` | World War I – 1914–1918 | `Perang Dunia I - 1914-1918 C.E.` | `Perang Dunia I – 1914–1918` | Hallucinated `C.E.` not present in English source |
| 31 | `ww2` | World War II – 1939–1945 | `Perang Dunia II - 1939-1945 C.E.` | `Perang Dunia II – 1939–1945` | Hallucinated `C.E.` not present in English source |
| 41 | `rome2` | Paul’s second imprisonment in Rome c. 65 C.E., 2 Timothy written, Paul executed | `Penjara kedua Paul di Rom c. 65 CE, 2 Timothy Ditulis, Paul Dihidupkan` | `Pemenjaraan kedua Paulus di Rom kira-kira 65 M, 2 Timotius ditulis, Paulus dihukum mati` | **Factual inversion:** `Paul Dihidupkan` = **"Paul was brought to life / revived"** instead of `dihukum mati` ("executed"); also `Paul` → `Paulus`, `2 Timothy` → `2 Timotius`, `CE` → `M` |
| 77 | `mohammed` | Mohammed c. 570-632 | `Mohammed c. 570-632 C.E.` | `Muhammad kira-kira 570-632` | Hallucinated `C.E.` not in English; standard Malay spelling is `Muhammad` |
| 101 | `affliction1` | 400-year affliction | `400 tahun` | `Penindasan 400 tahun` | **Dropped `affliction`** (left only `400 tahun`) |
| 137 | `sheep_goat` | Earth’s inhabitants are judged, separating sheep and goats (Matthew 25:31-33) | `Penduduk bumi dihakimi, memisahkan kambing dan kambing (Matius 25: 31-33)` | `Penduduk bumi dihakimi, memisahkan biri-biri daripada kambing (Matius 25:31-33)` | **Factual blunder:** **"separating goats and goats"**! JW Malay NWT (Matius 25:32) uses **`biri-biri daripada kambing`** |
| 141 | `great_crowd` | A great crowd survives Armageddon (Revelation 7:9, 14; Psalm 37:9-11) | `Orang ramai yang bertahan Armageddon (Wahyu 7: 9, 14; Mazmur 37: 9-11)` | `Kumpulan besar yang terselamat daripada Armagedon (Wahyu 7:9, 14; Mazmur 37:9-11)` | **Dropped `"great"`** (`Orang ramai` = general crowd/public); JW Malay NWT (Wahyu 7:9) uses **`kumpulan besar`** and **`Armagedon`** |
| 145 | `mongol_empire` | Mongol Empire 1206 – 1294 | `Mongol Empire 1206 - 1294 C.E.` | `Empayar Mongol 1206 – 1294` | Hallucinated `C.E.` not in English + untranslated `Mongol Empire` |
| 208 | `Barak` | Barak, Deborah, Jael | `Barak` | `Barak, Debora, Yael` | **Dropped Deborah and Jael** (verified on `jw.org/ms` Hakim-Hakim 4–5: `Debora`, `Yael`) |
| 282 | `Schammah` | Shammah | `Schammah` | `Syama` *(or `Syamah`)* | German `Sch-` carryover from earlier English source; JW Malay NWT (Kejadian 36:13, 17) uses **`Syamah`** / **`Syama`** |
| 537 | `revival_le_dynasty_c` | Trịnh lords and Nguyễn lords | `Dinasti Lê Revival` | `Pembesar Trịnh dan pembesar Nguyễn` | **Stale pre-sync label:** translates legacy `Revival Lê dynasty` instead of updated English `Trịnh lords and Nguyễn lords` |

---

## 2. Severe Google Translate Blunders & Homonym Traps

| Line | Key | English | Current `text` | Proposed Fix | Issue |
|---:|---|---|---|---|---|
| 3 | `pdf_title` | 6,000 Years of Human History — A Timeline | `6000 tahun Sejarah Manusia Divisualisasikan` | `6,000 Tahun Sejarah Manusia — Garis Masa` | Outdated pre-6.12 phrasing (`Divisualisasikan`); missing comma in `6,000` |
| 20 | `wilderness` | Israel in the wilderness 1513 to 1473 B.C.E. – 40 years | `Israel di Wilderness 1513 hingga 1473 B.C.E. - 40 tahun` | `Israel di padang belantara 1513 hingga 1473 SM – 40 tahun` | Untranslated `Wilderness` → JW Malay `padang belantara` |
| 22 | `timespan_judges2` | Time of the judges | `Masa hakim` | `Zaman hakim-hakim` | Singular `hakim` ("judge's time") instead of plural `Zaman hakim-hakim` |
| 23 | `temple2` | 479 years until the temple construction – 1 Kings 6:1 | `479 tahun sehingga pembinaan kuil - 1 Raja 6: 1` | `479 tahun sehingga pembinaan Bait Suci – 1 Raja-Raja 6:1` | `kuil` = Hindu/non-biblical temple in Malay (JW Malay uses `Bait Suci` / `Rumah Yehuwa`); `1 Raja` → JW Malay `1 Raja-Raja`; stray space `6: 1` |
| 25 | `jesus_service` | 3.5 years of Jesus’ service, executed Nisan 14, 33 C.E. | `3.5 tahun perkhidmatan Yesus, yang dilaksanakan Nisan ke -14, 33 C.E.` | `3.5 tahun khidmat Yesus, dihukum mati pada 14 Nisan 33 M` | `yang dilaksanakan` = "which were carried out/implemented" (agreeing with *3.5 years*); `Nisan ke -14` → `14 Nisan` |
| 43 | `event_division_kingdom` | Division of Israel 997 B.C.E. | `Bahagian Israel 997 BCE` | `Pembahagian Israel 997 SM` | `Bahagian` = "part/section" instead of `Pembahagian` ("division/split") |
| 45 | `event_destruction_jerusalem1` | Destruction of Jerusalem 607 B.C.E. by Babylon, 390 years after the division of the kingdom (Ezekiel 4:5) | `Pemusnahan Yerusalem 607 B.C.E. oleh Babylon, 390 tahun selepas Bahagian Kerajaan (Yehezkiel 4: 5)` | `Pemusnahan Yerusalem 607 SM oleh Babilon, 390 tahun selepas pembahagian kerajaan (Yehezkiel 4:5)` | Same `Bahagian` → `pembahagian`; `Babylon` → `Babilon` (matching L440); `B.C.E.` → `SM`; stray space `4: 5` |
| 46 | `event_temple_rebuilt` | Temple in Jerusalem rebuilt 515 B.C.E. | `Kuil di Yerusalem dibina semula 515 B.C.E.` | `Bait Suci di Yerusalem dibina semula 515 SM` | `Kuil` → `Bait Suci`; `B.C.E.` → `SM` |
| 47 | `event_jerusalem_rebuilt` | Jerusalem wall rebuilt 455 B.C.E. | `Wall Yerusalem dibina semula 455 B.C.E.` | `Tembok Yerusalem dibina semula 455 SM` | Untranslated `Wall` → `Tembok`; `B.C.E.` → `SM` |
| 49 | `event_1914` | End of the time of the nations (Luke 21:24), God’s Kingdom starts to rule in heaven 1914 C.E. | `Akhir Masa Bangsa -bangsa (Lukas 21:24), kerajaan Tuhan mula memerintah di syurga 1914 C.E.` | `Akhir zaman bangsa-bangsa (Lukas 21:24), Kerajaan Tuhan mula memerintah di syurga 1914 M` | Stray space `Bangsa -bangsa`, lowercase `kerajaan`, `C.E.` → `M` |
| 57 | `69weeks3` | Jesus starts his service 29 C.E. (Luke 3:1, 21) | `Yesus memulakan perkhidmatannya ke -29 CE (Lukas 3: 1, 21)` | `Yesus memulakan khidmatnya pada 29 M (Lukas 3:1, 21)` | **`ke -29` turns the year 29 C.E. into an ordinal ("his 29th service"!)**; stray space `3: 1` |
| 58 | `ransom` | Middle of week “sacrifice to cease” Daniel 9:27 | `Pertengahan minggu "pengorbanan untuk berhenti" Daniel 9:27` | `Pertengahan minggu “korban dihentikan” Daniel 9:27` | Literal MT `"untuk berhenti"` ("for stopping") instead of passive `korban dihentikan` |
| 59 | `cornelius` | Cornelius baptized at the end of 70 weeks (Daniel 9:24) in 36 C.E. | `Cornelius dibaptis pada akhir 70 minggu (Daniel 9:24) dalam 36 C.E.` | `Kornelius dibaptis pada akhir 70 minggu (Daniel 9:24) pada 36 M` | Spatial `dalam 36 C.E.` ("inside 36 C.E.") instead of temporal `pada 36 M`; `Cornelius` → `Kornelius` |
| 65 | `watchtower` | First issue of “Zion’s Watch Tower and Herald of Christ’s Presence” published in 1879 | `Isu pertama "Menara Watch Zion dan Herald kehadiran Kristus" diterbitkan pada tahun 1879` | `Terbitan pertama “Zion’s Watch Tower and Herald of Christ’s Presence” diterbitkan pada 1879` *(or `“Menara Pengawal Zion dan Pemberita Kehadiran Kristus”`)* | `Isu` = "issue/problem" in Malay (`Terbitan` = publication issue); garbled half-English title `Menara Watch Zion dan Herald kehadiran Kristus` |
| 66 | `jehovahs_witnesses` | The Bible Students adopt a new name – Jehovah’s Witnesses (Isaiah 43:10, 12) in Columbus, Ohio, 1931 | `Pelajar Alkitab mengamalkan nama baru - Saksi -Saksi Yehuwa (Yesaya 43:10, 12) di Columbus, Ohio, 1931` | `Pelajar-Pelajar Bible mengambil nama baharu – Saksi-Saksi Yehuwa (Yesaya 43:10, 12) di Columbus, Ohio, 1931` | `mengamalkan` = "practice/observe" instead of `mengambil`/`menerima`; Indonesian `Alkitab`/`baru` vs. JW Malay `Bible`/`baharu`; stray hyphen space `Saksi -Saksi` |
| 68 | `new_world_translation1` | “New World Translation of the Holy Scriptures” released in Manchester, England on June 18, 1960, reintroduces the name Jehovah in many parts of the Bible | `Terjemahan Dunia Baru Kitab Suci yang dikeluarkan di Manchester, England pada 18 Jun 1960, memperkenalkan nama Yehuwa di banyak bahagian Alkitab` | `“Kitab Suci Terjemahan Dunia Baharu” dikeluarkan di Manchester, England pada 18 Jun 1960, memperkenalkan semula nama Yehuwa di banyak bahagian Bible` | Indonesian title (`Terjemahan Dunia Baru Kitab Suci`, missing quotes) instead of JW Malay **`Kitab Suci Terjemahan Dunia Baharu`**; dropped `semula` ("re-"); `Alkitab` → `Bible` |
| 69 | `new_world_translation2` | Revised “New World Translation of the Holy Scriptures” released at annual meeting 2013, optimized to be used digitally and online | `Disemak semula "Terjemahan Dunia Baru Kitab Suci" yang dikeluarkan pada Mesyuarat Tahunan 2013, dioptimumkan untuk digunakan secara digital dan dalam talian` | `Edisi semakan “Kitab Suci Terjemahan Dunia Baharu” dikeluarkan pada mesyuarat tahunan 2013, dioptimumkan untuk kegunaan digital dan dalam talian` | Broken syntax starting with passive verb `Disemak semula "..."`; Indonesian `Terjemahan Dunia Baru` → JW Malay `Kitab Suci Terjemahan Dunia Baharu` |
| 74 | `john` | John writes “Revelation” while exiled on Patmos 96-98 C.E. | `John menulis "Wahyu" semasa diasingkan pada Patmos 96-98 C.E.` | `Yohanes menulis “Wahyu” semasa dibuang negeri ke Patmos 96-98 M` *(or `diasingkan di Patmos`)* | `pada Patmos` (temporal preposition) instead of `di Patmos`/`ke Patmos`; English `John` → `Yohanes` |
| 83 | `affliction` | 400-year affliction (Acts 7:6) – Ishmael 1913 B.C.E. | `400 tahun penghapusan (Kisah 7: 6) - Ishmael 1913 B.C.E` | `Penindasan 400 tahun (Kisah 7:6) – Ismael 1913 SM` | **`penghapusan` = "annihilation / deletion"**! JW Malay NWT (Kisah 7:6) uses `ditindas selama 400 tahun` (`penindasan`); `Ishmael` → `Ismael`; stray space `7: 6` |
| 96 | `time_of_end` | Presence of Christ, Conclusion of the system of things (Matthew 24:3), the last days (2 Timothy 3:1) | `Kehadiran Kristus, Kesimpulan Sistem Perkara (Matius 24: 3), Hari -hari Terakhir (2 Timotius 3: 1)` | `Kehadiran Kristus, penutup sistem dunia (Matius 24:3), hari-hari terakhir (2 Timotius 3:1)` | `Kesimpulan Sistem Perkara` = "conclusion/summary of a matter"; JW Malay Matius 24:3 uses **`penghujung/penutup sistem dunia`**; stray spaces `Hari -hari`, `24: 3`, `3: 1` |
| 130 | `Ashoka` | Ashoka (c. 304-232 B.C.E.) promotes Buddhism | `Ashoka (ms 304-232 SM) menggalakkan Buddhisme` | `Ashoka (kira-kira 304-232 SM) menggalakkan Buddhisme` | **Mistranslated `c.` as `ms`** (*muka surat* = "page" / millisecond!) |
| 132 | `Angloamerica2` | The Anglo-American World Power is symbolized by the feet of iron mixed with clay in the prophecy in Daniel 2:33, 41-43 | `Anglo-Amerika dilambangkan oleh kaki besi bercampur dengan tanah liat dalam nubuatan di Daniel 2:33, 41-43` | `Kuasa Dunia Inggeris dan Amerika dilambangkan oleh kaki besi bercampur tanah liat dalam nubuat di Daniel 2:33, 41-43` | Dropped `Kuasa Dunia` (`World Power`); align with `checked=True` L444/L455 (`Inggeris dan Amerika`) or `Anglo-Amerika` |
| 136 | `gog_of_magog` | Attack of Gog of Magog (Ezekiel 38:1, 2, 9-12, 18-23) | `Serangan Gog of Magog (Yehezkiel 38: 1, 2, 9-12, 18-23)` | `Serangan Gog dari Magog (Yehezkiel 38:1, 2, 9-12, 18-23)` | Untranslated `of` → `dari` (`Gog dari Magog` verified on `jw.org/ms`); stray space `38: 1` |
| 140 | `millennium` | God’s Kingdom begins its 1000-year reign (Revelation 5:9, 10; 20:4, 6) | `Kerajaan Tuhan memulakan pemerintahannya selama 1000 tahun (Wahyu 5: 9, 10; 20: 4, 6)` | `Kerajaan Tuhan memulakan pemerintahan 1,000 tahun (Wahyu 5:9, 10; 20:4, 6)` | Wordy MT `selama 1000 tahun` + stray spaces `5: 9`, `20: 4` |
| 148 | `Teotihuacan` | Largest city in the Americas, pyramids built c. 200 C.E. | `Bandar terbesar di Amerika, piramid membina c. 200 C.E.` | `Bandar terbesar di benua Amerika, piramid dibina kira-kira 200 M` | **Active voice `piramid membina`** = "the pyramids build" instead of passive `dibina` |
| 158 | `maya_calendar` | Calculated beginning of Maya calendar August 11, 3114 B.C.E. | `Dikira permulaan kalendar Maya 11 Ogos, 3114 B.C.E.` | `Permulaan kalendar Maya yang dikira pada 11 Ogos 3114 SM` | Literal English-order calque `Dikira permulaan`; `B.C.E.` → `SM` |
| 244 | `Lot` | Lot | `Banyak` | `Lot` | **Classic homonym trap:** `"lot"` read as `"a lot"` (*banyak*) instead of biblical proper name `Lot`! |
| 509 | `southern-song_c` | Southern Song | `Lagu Selatan` | `Song Selatan` | **Homonym trap:** `"Song"` translated as musical song (*lagu*) instead of the Chinese Song dynasty! |
| 510 | `northern-song_c` | Northern Song | `Lagu Utara` | `Song Utara` | Same homonym trap (`Lagu Utara` → `Song Utara`) |
| 532 | `Mamluk_c` | Mamluk Sultanate | `Mamluk Kesultanan` | `Kesultanan Mamluk` | Inverted English word order (Malay head-initial noun phrase is `Kesultanan Mamluk`) |

---

## 3. Untranslated English, Footnotes (`*_fn`) & Proper Names

### A. Standalone Entries, Historical Figures, Empires & Dynasties (42 rows)

| Line | Key | English | Current `text` | Proposed Fix | Issue |
|---:|---|---|---|---|---|
| 12 | `Deluge` | Deluge | `Deluge` | `Air Bah` *(or `Banjir Besar`)* | Untranslated English (`Air Bah` verified on `jw.org/ms`) |
| 51 | `vulgate` | Vulgate completed by Jerome (Latin translation of the Bible) c. 405 C.E. | `Vulgate disiapkan oleh Jerome (Terjemahan Latin Alkitab) c. 405 C.E.` | `Vulgata disiapkan oleh Jerome (terjemahan Bible bahasa Latin) kira-kira 405 M` | `Vulgate` → `Vulgata`, `Alkitab` → `Bible`, `c.` & `C.E.` |
| 53 | `erasmus` | Greek text of Christian Greek Scriptures published by Desiderius Erasmus of Rotterdam 1516 | `Teks Yunani Kitab Suci Yunani Kristian yang diterbitkan oleh Desiderius Erasmus dari Rotterdam 1516` | `Teks Yunani Kitab-Kitab Yunani Kristian diterbitkan oleh Desiderius Erasmus dari Rotterdam 1516` | Unnecessary `yang` makes it a sentence fragment; JW Malay uses `Kitab-Kitab Yunani Kristian` |
| 54 | `luther` | Luther Bible translation in September 1522 | `Terjemahan Alkitab Luther pada bulan September 1522` | `Terjemahan Bible Luther pada September 1522` | `Alkitab` → `Bible` (see MS-4) |
| 55 | `tyndale` | English Bible translation by Tyndale 1536 | `Terjemahan Alkitab Inggeris oleh Tyndale 1536` | `Terjemahan Bible bahasa Inggeris oleh Tyndale 1536` | `Alkitab` → `Bible`, `Inggeris` → `bahasa Inggeris` |
| 56 | `king_james` | King James Bible 1611 | `King James Bible 1611` | `Bible King James 1611` | Untranslated English word order |
| 64 | `septuagint` | Septuagint LXX translated | `Septuagint LXX diterjemahkan` | `Septuaginta LXX diterjemahkan` | English `Septuagint` → Malay `Septuaginta` |
| 67 | `gilead_school` | Watchtower Bible School of Gilead begins on Monday, February 1, 1943 | `Watchtower Bible School of Gilead bermula pada hari Isnin, 1 Februari 1943` | `Sekolah Bible Gilead Menara Pengawal bermula pada hari Isnin, 1 Februari 1943` | Untranslated `Watchtower Bible School of Gilead` |
| 73 | `leningrad_codex` | Leningrad Codex written in Cairo 1008 C.E. | `Leningrad Codex Ditulis di Kaherah AD 1008` | `Kodeks Leningrad ditulis di Kaherah 1008 M` | Untranslated `Leningrad Codex`, title-case `Ditulis`, secular `AD` |
| 79 | `hijrah` | Hijrah – Journey from Mecca to Medina, July 16, 622 | `Hijrah - Journey Mekah ke Medina 16 Julai 622` | `Hijrah – Perjalanan dari Makkah ke Madinah, 16 Julai 622` | Untranslated `Journey`, English `Medina`, `Mekah` → `Makkah` |
| 84 | `Alexander` | Alexander the Great (Daniel 11:3) | `Alexander the Great (Daniel 11: 3)` | `Iskandar Agung (Daniel 11:3)` | Untranslated English; matches `checked=True` L450 `Iskandar Agung`! Stray space `11: 3` |
| 85 | `persia` | Cyrus the Great, Cambyses II, Darius I 490 B.C.E., Xerxes I 480 B.C.E. (husband of Esther, Daniel 11:2) | `Cyrus the Great, Cambyses II, Darius I 490 BCE, Xerxes I 480 SM (suami Esther, Daniel 11: 2)` | `Kores Agung, Kambises II, Darius I 490 SM, Xerxes I 480 SM (suami Ester, Daniel 11:2)` | Untranslated `Cyrus the Great`, `Esther` (`checked=True` L448 `Kores`, L225 `Ester`); mixed `BCE`/`SM`; stray space `11: 2` |
| 86 | `king_north` | Seleucus I Nicator (v5) Syria to Antiochus III (v10) and Seleucus IV (v18, 19) down to Octavian (v20) and Tiberius (v21-24) | `Seleucus I Nicator (V5) Syria ke Antiochus III (V10) dan Seleucus IV (V18, 19) ke Octavian (V20) dan Tiberius (v21-24)` | `Seleukus I Nikator (ay. 5) Syria hingga Antiokhus III (ay. 10) dan Seleukus IV (ay. 18, 19) hingga Oktavianus (ay. 20) dan Tiberius (ay. 21-24)` | Mixed `(V5)`/`(v21-24)`, spatial `ke` → `hingga`, Latin spellings |
| 88 | `king_south` | Ptolemy I, II, III, IV (v11, 12), V (v15, 16) to the Battle of Actium 31 B.C.E. | `Ptolemy I, II, III, IV (v11, 12), v (v15, 16) kepada Battle Actium 31 B.C.E.` | `Ptolemeus I, II, III, IV (ay. 11, 12), V (ay. 15, 16) hingga Pertempuran Actium 31 SM` | Untranslated `Battle Actium`, lowercase `v`, `kepada`, `(v11, 12)`, `B.C.E.` |
| 105 | `rosetta` | Rosetta stone 196 B.C.E. | `Rosetta Stone 196 B.C.E.` | `Batu Rosetta 196 SM` | Untranslated `Rosetta Stone` + `B.C.E.` |
| 106 | `Herodotus` | Herodotus c. 484–425 B.C.E., writes The Histories | `Herodotus c. 484 - c. 425 SM, menulis sejarah` | `Herodotus kira-kira 484 – 425 SM, menulis Sejarah` | Lowercase `sejarah` (book title *The Histories*) + `c.` |
| 114 | `lachish_letters` | Lachish letters c. 590 B.C.E. | `Surat Lachish c. 590 B.C.E.` | `Surat-surat Lakhis kira-kira 590 SM` | JW Malay (2 Raja-Raja 18:14) uses **`Lakhis`**; `c.` & `B.C.E.` |
| 115 | `lachish_reliefs` | Lachish reliefs c. 681 B.C.E. | `Relief Lachish c. 681 B.C.E.` | `Relief Lakhis kira-kira 681 SM` | Same as L114 (`Lakhis`) |
| 116 | `mesha_stele` | Mesha Stele (Moabite stone) c. 840 B.C.E. | `Mesha Stele (Moabite Stone) c. 840 B.C.E.` | `Stele Mesha (Batu Moab) kira-kira 840 SM` | Untranslated `Moabite Stone` + `c.` & `B.C.E.` |
| 118 | `epic_gilgamesh` | Epic of Gilgamesh (Sîn-lēqi-unninni) | `Epic of Gilgamesh (Sîn-lēqi-unninni)` | `Epik Gilgamesh (Sîn-lēqi-unninni)` | Untranslated `Epic of` |
| 129 | `gonghe` | Gonghe Regency 841-828 B.C.E. | `Gonghe Regency 841-828 SM` | `Pemerintahan Gonghe 841-828 SM` *(or `Pemangku Raja Gonghe 841-828 SM`)* | Untranslated `Regency` |
| 131 | `siloam-tunnel` | Hezekiah extends Siloam tunnel | `Hezekiah memanjangkan terowong siloam` | `Hizkia memanjangkan Terowong Siloam` | English `Hezekiah` (L411 `checked=True` uses `Hizkia`) + lowercase `siloam` |
| 134 | `destruction_babylon` | Destruction of Babylon the Great (Revelation 17:3, 15-18; 18:9, 10) | `Pemusnahan Babylon the Great (Wahyu 17: 3, 15-18; 18: 9, 10)` | `Pemusnahan Babilon Besar (Wahyu 17:3, 15-18; 18:9, 10)` | Untranslated `Babylon the Great` (`Babilon Besar` verified on `jw.org/ms`) + stray spaces |
| 139 | `armageddon` | Battle of Armageddon (Revelation 16:14, 16; Isaiah 13:9; 2 Peter 3:12) | `Pertempuran Armageddon (Wahyu 16:14, 16; Yesaya 13: 9; 2 Petrus 3:12)` | `Perang Armagedon (Wahyu 16:14, 16; Yesaya 13:9; 2 Petrus 3:12)` | JW Malay uses `Armagedon` (one `d`) + stray space `13: 9` |
| 143 | `khmer_empire_c` | Khmer Empire - Angkor period | `Khmer Empire - Tempoh Angkor` | `Empayar Khmer – Zaman Angkor` | Untranslated `Khmer Empire`; `Tempoh` → `Zaman` |
| 146 | `maya_classic_c` | Maya civilization – Classic period | `Tamadun Maya - Tempoh Klasik` | `Tamadun Maya – Zaman Klasik` | `Tempoh` ("duration") → `Zaman` ("period/era") |
| 147 | `maya_postclassic_c` | Maya civilization – Postclassic period | `Tamadun Maya - Tempoh Postclassic` | `Tamadun Maya – Zaman Pasca-Klasik` | Untranslated `Postclassic`; `Tempoh` → `Zaman` |
| 150 | `Umayyad_c` | Umayyad | `Umayyad` | `Bani Umayyah` *(or `Umayyah`)* | Standard Malay historical name |
| 162 | `joseph_jacob_reunited` | Joseph and Jacob reunited in Egypt – 1728 B.C.E. (Gen 45:11; 47:9) | `Joseph dan Jacob bersatu semula di Mesir - 1728 B.C.E. (Kej 45:11; 47: 9)` | `Yusuf dan Yakub bersatu semula di Mesir – 1728 SM (Kej 45:11; 47:9)` | English `Joseph`/`Jacob` instead of `checked=True` L203 `Yusuf` / L202 `Yakub`; `B.C.E.` → `SM`; stray space `47: 9` |
| 166 | `argenteus` | Codex Argenteus c. 505 | `Codex argenteus c. 505` | `Kodeks Argenteus kira-kira 505` | Lowercase `argenteus`, `Codex`, `c.` |
| 168 | `edo_c` | Edo period in Japan | `Tempoh Edo di Jepun` | `Zaman Edo di Jepun` | `Tempoh` → `Zaman` |
| 171 | `aleppo_codex` | Aleppo Codex c. 920 | `Aleppo Codex c. 920` | `Kodeks Aleppo kira-kira 920` | Untranslated English word order + `c.` |
| 173 | `francia` | c. 481/509 – 843, Merovingian until 751, then Carolingian | `c. 481/509 – 843, Merovingian hingga 751, kemudian Carolingian` | `kira-kira 481/509 – 843, Merovingian hingga 751, kemudian Carolingian` | `c.` untranslated (see MS-3) |
| 176 | `black_death` | Black Death 1346-1353 | `Black death 1346-1353` | `Maut Hitam 1346-1353` | Untranslated English + lowercase `death` |
| 500 | `Galba-Otho-Vitellius` | Galba, Otho and Vitellius (Year of the Four Emperors) | `Galba, Otho dan Vitellius (Tahun Empat Kaisar)` | `Galba, Otho dan Vitellius (Tahun Empat Maharaja)` | Indonesian `Kaisar` → Malay `Maharaja` |
| 503 | `nicaea1` | First Council of Nicaea | `Majlis Pertama Nicaea` | `Majlis Nicaea Pertama` | Awkward word order (`Majlis Pertama Nicaea` → `Majlis Nicaea Pertama`) |
| 504 | `oxyrhynchus` | Oxyrhynchus Papyri | `Oxyrhynchus papyri` | `Papirus Oxyrhynchus` | Untranslated English word order & `papyri` |
| 505 | `p52` | Papyrus P52 | `Papyrus P52` | `Papirus P52` | Untranslated `Papyrus` |
| 507 | `ming-dynasty_c` | Ming dynasty in imperial China | `Dinasti Ming di Imperial China` | `Dinasti Ming di China empayar` *(or `Dinasti Ming di Empayar China`)* | Untranslated `Imperial` |
| 516 | `western-zhou_c` | Western Zhou | `Western Zhou` | `Zhou Barat` | Untranslated English (inconsistent with L517 `Zhou Timur`, L518 `Han Barat`, L511 `Xia Barat`) |
| 531 | `Abbasid_c` | Abbasid Caliphate | `Khalifah Abbasid` | `Khilafah Abbasiyah` *(or `Kekhalifahan Abbasiyah`)* | `Khalifah` = the person (Caliph), not the Caliphate; standard Malay `Abbasiyah` |
| 534 | `wulfila` | Wulfila Bible | `Wulfila Bible` | `Bible Wulfila` | Untranslated English word order |

### B. Biblical Proper Names & Genealogies (L184–L379 — 61 rows)

While the `checked=True` rows in L181–L227 and L315–L434 are consistently localized into Malay NWT forms (`Yakub`, `Yusuf`, `Yafet`, `Yared`, `Hizkia`, `Manasye`, `Zakharia`), **61 unchecked rows** in L184–L379 remain in raw English or mixed spelling:

| Lines | Keys | Current `text` | Proposed Malay / JW NWT Fix |
|---|---|---|--- |
| 184, 185 | `Kenan`, `Mahalalel` | `Kenan`, `Mahalaleel` | `Kenan (Kainan)`, `Mahalalel (Mahalaleel)` *(dropped parentheticals from English)* |
| 228, 229 | `joshua2`, `caleb2` | `Joshua`, `Caleb` | `Yosua`, `Kaleb` *(verified on `jw.org/ms`)* |
| 232 | `Claudius` | `Claudius` | `Klaudius` *(verified on `jw.org/ms`)* |
| 234, 235, 236 | `jehoiada`, `Haggai`, `Zerubbabel` | `Jehoiada`, `Haggai`, `Zerubbabel (Lukas 3:27)` | `Yoyada`, `Hagai`, `Zerubabel (Lukas 3:27)` *(verified on `jw.org/ms`)* |
| 237, 239, 242, 243 | `Jacob2`, `Sarah`, `Reumah`, `Milcah` | `Jacob/`, `Sarah`, `Reumah`, `Milcah` | `Yakub/`, `Sara`, `Reuma`, `Milka` *(align `Jacob2` with L202 `Yakub`)* |
| 245, 246, 247, 249, 250, 251, 252 | `Ammon`..`Zilpah` | `Ben-Ammi (Ammon)`, `Bethuel`, `Rebekah`, `Leah`, `Rachel`, `Bilhah`, `Zilpah` | `Ben-Ami (Amon)`, `Betuel`, `Ribka`, `Lea`, `Rahel`, `Bilha`, `Zilpa` *(verified on `jw.org/ms`)* |
| 253, 255, 257, 258, 259, 262, 263, 265, 267, 269 | `Reuben`..`Asher` | `Reuben`, `Levi`, `Issachar`, `Zebulun`, `Dinah`, `Ishmael`, `(Manasseh`, `Benjamin`, `Naphtali`, `Asher` | `Ruben`, `Lewi`, `Isakhar`, `Zebulon`, `Dina`, `Ismael`, `(Manasye`, `Benyamin`, `Naftali`, `Asyer` *(align `(Manasseh` with L412 `Manasye`)* |
| 271, 272, 275, 276, 278 | `Milcah2`, `Milcah3`, `Tahash`, `Maacah`, `Basemath` | `Chesed, hazo,`, `Pildash, Jidlaph`, `Tahash`, `Maacah`, `Basemath` | `Kesed, Hazo,`, `Pildas, Yidlaf`, `Tahas`, `Maakha`, `Basemat` *(fixes lowercase `hazo`; verified Kejadian 22:21 & 36:17 on `jw.org/ms`)* |
| 280, 281, 283, 284, 285, 288 | `Nahath`..`Zepho` | `Nahath`, `ZERAH`, `Mizzah`, `Adah`, `Eliphaz`, `Zepho` | `Nahat`, `Zerah`, `Miza`, `Ada`, `Elifas`, `Zefo` *(fixes ALL-CAPS `ZERAH`)* |
| 293, 294, 296, 298, 300, 303, 304, 305, 306, 308, 311, 312 | `Oholibamah`..`Shuah` | `Oholibamah`, `Jeush`, `Nebaioth`, `Mishma`, `Dumah, Massa`, `Jetur`, `Naphish`, `Kedemah`, `Keturah`, `Jokshan`, `Ishbak`, `Shuah` | `Oholibama`, `Yeus`, `Nebayot`, `Misyma` *(or `Misma`)*, `Duma, Masa`, `Yetur`, `Nafis`, `Kedema`, `Ketura`, `Yoksan`, `Isybak`, `Syuah` *(verified Kejadian 25:14–15 on `jw.org/ms`)* |
| 365 | `Judith` | `Judith?` | `Yudit?` |
| 371, 373, 374, 375, 376, 377, 378, 379 | `Abel`..`Naamah` | `Abel`, `Mehujael`, `Methushael`, `Jabal`, `Jubal`, `Zillah`, `Tubal-cain`, `Naamah` | `Habel`, `Mehuyael`, `Metusael`, `Yabal`, `Yubal`, `Zila`, `Tubal-kain`, `Naama` *(verified Kejadian 4:20–22 on `jw.org/ms`)* |

### C. Footnotes Cluster (`*_fn`, L350–L369 — 19 rows)

Only `L349` (`1) Orang Mesir: Mazmur 105:23`) is clean. The remaining 19 footnotes mix raw English demonyms (`Arameans`, `Elamites`, `Moabites`, `Sidonians`, `Hittites`, `Lydians`, `Cushite`), Indonesian `-it` suffixes (`Edomit`, `Ammonit`, `Amalekit`, `Temanit`, `Jebusit`, `Amorit`), English book names (`Joshua`), and incomplete book titles (`2 Raja`, `Hakim`). In JW Malay (`jw.org/ms`), demonyms use **`Orang <Name>`**, `Joshua` is **`Yosua`**, `2 Kings` is **`2 Raja-Raja`**, and `Judges` is **`Hakim-Hakim`**:

| Line | Key | Current `text` | Proposed Fix | Issues |
|---:|---|---|---|---|
| 350 | `Canaan_fn` | `2) Kanaan: Joshua 13:3` | `2) Orang Kanaan: Yosua 13:3` | Missing `Orang`; English `Joshua` |
| 351 | `Aram_fn` | `3) Arameans: Hosea 12:12` | `3) Orang Aram: Hosea 12:12` | English `Arameans` |
| 352 | `Elam_fn` | `4) Elamites: Ezra 4:9` | `4) Orang Elam: Ezra 4:9` | English `Elamites` |
| 353 | `Asshur_fn` | `5) Asyur: Yehezkiel 27:23` | `5) Orang Asyur: Yehezkiel 27:23` | Missing `Orang` |
| 354 | `Casluh_fn` | `6) Filistin: 1 Tawarikh 1:12` | `6) Orang Filistin: 1 Tawarikh 1:12` | Missing `Orang` |
| 355 | `Cush_fn` | `7) Ethiopia [Cushite]: 2 Raja 19:9` | `7) Orang Etiopia [Kus]: 2 Raja-Raja 19:9` | Missing `Orang`, English `Cushite` (L328 uses `Kus`), `2 Raja` → `2 Raja-Raja` |
| 356 | `Edom_fn` | `8) Edomit: Bilangan 20:14-17` | `8) Orang Edom: Bilangan 20:14-17` | Indonesian `Edomit` → `Orang Edom` |
| 357 | `Moab_fn` | `9) Moabites: Ulangan 23:3, 4` | `9) Orang Moab: Ulangan 23:3, 4` | English `Moabites` |
| 358 | `Ammon_fn` | `10) Ammonit: Joshua 12:2` | `10) Orang Amon: Yosua 12:2` | `Ammonit` + English `Joshua` |
| 359 | `Midian_fn` | `11) Midian: Bilangan 31:2, 3` | `11) Orang Midian: Bilangan 31:2, 3` | Missing `Orang` |
| 360 | `Amalek_fn` | `12) Amalekit: 1 Samuel 15:2` | `12) Orang Amalek: 1 Samuel 15:2` | `Amalekit` → `Orang Amalek` |
| 361 | `Teman_fn` | `13) Temanit: Ayub 42:7` | `13) Orang Teman: Ayub 42:7` | `Temanit` → `Orang Teman` |
| 362 | `Sidon_fn` | `14) Sidonians: Zakharia 9:2` | `14) Orang Sidon: Zakharia 9:2` | English `Sidonians` |
| 363 | `Heth_fn` | `15) Hittites: Kejadian 15:20` | `15) Orang Het: Kejadian 15:20` | English `Hittites` |
| 364 | `Jebusite_fn` | `16) Jebusit: Joshua 15:63` | `16) Orang Yebus: Yosua 15:63` | `Jebusit` + English `Joshua` |
| 366 | `Lud_fn` | `17) Lydians: 1 Tawarikh 1:17` | `17) Orang Lidia: 1 Tawarikh 1:17` | English `Lydians` |
| 367 | `Ishmael_fn` | `18) Ismael: Kejadian 37:27` | `18) Orang Ismael: Kejadian 37:27` | Missing `Orang` |
| 368 | `Amorite_fn` | `19) Amorit: Hakim 6:10` | `19) Orang Amori: Hakim-Hakim 6:10` | `Amorit` + incomplete `Hakim` → JW Malay `Hakim-Hakim` |
| 369 | `Hivite_fn` | `20) Orang Hewi [Gibeon]: Joshua 9:3, 7` | `20) Orang Hewi [Gibeon]: Yosua 9:3, 7` | English `Joshua` → `Yosua` |

---

## 4. Era Markers, Circa/Verse Abbreviations & JW Malay NWT Consistency

### A. Era Markers (`SM` / `M` vs. `S.M.` / `M.`)
Lines L5–L6 (`BCE = SM`, `CE = M`) and the Daniel 2 era boxes L457–L463 (`607 SM`, `539 SM`, `537 SM`, `331 SM`, `63 SM`, `70 M`, `1914-1918 M`, all `checked=True`) establish **`SM`** and **`M`** without periods (which also appear on `jw.org/ms`, alongside occasional `S.M.` / `M.`). Meanwhile, **38 additional unchecked rows** (beyond rows already listed in Sections 1–3) plus several rows in Sections 1–3 still carry raw English `B.C.E.` / `BCE` / `B.C.E` / `C.E.` / `CE` / `AD`, or mix systems within the same line (`L85`: `490 BCE ... 480 SM`; `L123`: `207 SM - 9 CE`):
- **`B.C.E.` / `BCE` → `SM`**: L13 (`1593 hingga 1473 SM – 120 tahun`), L21 (`1473 hingga 1117 SM – 356 tahun`), L26 (`Yesus lahir 2 SM`), L27 (`607 hingga 537 SM – 70 tahun (Yeremia 25:11)`), L42 (`Keluaran dari Mesir pada 14 Nisan, 1513 SM`), L44 (`Pemusnahan Samaria 740 SM oleh Asyur`), L81 (`1513 SM Mesir menerima 10 malapetaka` — missing period on `B.C.E`), L120–L121 (`kira-kira 1600-1046 SM`, `kira-kira 1046-771 SM`), L123 (`207 SM – 9 M`), L159 (`kira-kira 2070 – kira-kira 1600 SM; era pertama kali disebut semasa zaman Zhou Barat`), L467 (`1943 – 1513 SM`).
- **`C.E.` / `CE` → `M`**: L15 (`Yesus dibaptis pada musim luruh 29 M`), L35–L40 (Paul's journeys & imprisonments: `47-48 M`, `49 M`, `49-52 M`, `52-56 M`, `56-58 M`, `59-61 M`), L108 (`Ptolemy kira-kira 100 – kira-kira 170 M`), L112 (`Josephus kira-kira 37 – kira-kira 100 M`), L124 (`Tiga Kerajaan 220-280 M`), L125 (`Enam Belas Kerajaan 304-439 M`), L468–L470 (`25-220 M`, `368-581 M`, `420-589 M`).
- **Additional Section 4 items**:
  - `L75` (`buddha`): `Buddha-Siddhartha Gautama c.563-c.483 B.C.E` → `Buddha – Siddhartha Gautama kira-kira 563 – kira-kira 483 SM` (missing spaces around `–` & after `c.`, missing period on `B.C.E`).
  - `L76` (`buddha2`): `Buddha secara alternatif c. 480-400 B.C.E.` → `Buddha, menurut tarikh alternatif, kira-kira 480-400 SM` (or `Buddha secara alternatif kira-kira 480-400 SM`).
  - `L78` (`confucius`): `Confucius C.551-C.479 B.C.E.` → `Konfusius kira-kira 551 – kira-kira 479 SM` (uppercase `C.` without space).
  - `L82` (`joseph_sold`): `Yusuf dijual sebagai hamba pada usia 17 tahun - Gen 37: 2` → `Yusuf dijual sebagai hamba pada usia 17 tahun – Kej 37:2` (English `Gen` → `Kej` matching L162, plus stray space `37: 2`).
  - `L90` (`king_south2`): `Empayar British 1870, kuasa dunia Anglo-Amerika sejak tahun 1914` → `Empayar British 1870, Kuasa Dunia Inggeris dan Amerika sejak 1914` (lowercase `kuasa dunia`; align with `checked=True` L444/L455 `Inggeris dan Amerika` if desired).
  - `L92` (`king_north2`): `Jerman dengan Maharaja William I 1871 (v28), 1914 (v29), 1935 (v30b), 1939 (v31a)` → `Jerman dengan Maharaja William I 1871 (ay. 28), 1914 (ay. 29), 1935 (ay. 30b), 1939 (ay. 31a)`.
  - `L95` (`king_north5`): `Rusia sejak 2017 (W20 Mei)` → `Rusia sejak 2017 (w20.05)` *(or `(w20 Mei)` — uppercase `W20` is non-standard)*.
  - `L109` (`Pythagoras`), `L110` (`Plato`), `L111` (`Socrates`): `c.` → `kira-kira` (or compact `s.`/`k.k.`).
  - `L179` (`tribulation`): `Kesengsaraan Besar (Markus 13:19; Daniel 12: 1; Matt 24:21, 22)` → `Kesengsaraan Besar (Markus 13:19; Daniel 12:1; Mat 24:21, 22)` (English `Matt` → `Mat`/`Matius`, stray space `12: 1`).

### B. Circa (`c.`) & Verse (`(v5)`) Standardization
- **Circa (`c.`)** currently appears as raw `c.` (24+ rows), bare `C` (`L108 C 100`), `C.551` (`L78`), `c.563` (`L75`), and hallucinated `ms` (`L130`). Standard Malay uses **`kira-kira`** (confirmed on `jw.org/ms`, and used in `claude`), while compact alternatives are **`s.`** (*sekitar*) or **`k.k.`** (used in `gemini`, though `K.K.` in JW field service also means *Kunjungan Kembali*). See **MS-3**.
- **Verse abbreviations** `(V5)`, `(v11, 12)`, `(v28)` in L86, L88, L92 should be localized to **`(ay. 5)`**, **`(ay. 11, 12)`**, **`(ay. 28)`** (Malay *ayat*).

---

## 5. Grammar, Capitalization, Hyphen Spacing & Typography

| Line | Key | Current `text` | Proposed Fix | Issue |
|---:|---|---|---|---|
| 11 | `to` | `ke` | `hingga` | Spatial `ke` ("to [a place]") instead of range `hingga` ("to [a date]", matching L13–L14, L20–L21, L27) |
| 14 | `temple1` | `Nisan 1513 B.C.E. kepada ZIV 1034 B.C.E.` | `Nisan 1513 SM hingga Ziv 1034 SM` | `kepada` ("to [a person]") → `hingga`; ALL-CAPS `ZIV` → `Ziv`; `B.C.E.` → `SM` |
| 24 | `69weeks2` | `69 minggu ke Mesias - Daniel 9:25` | `69 minggu hingga Mesias – Daniel 9:25` | Spatial `ke` → `hingga` |
| 29 | `7times2` | `7 kali - 2520 tahun ke Kerajaan Mesianik 1914 C.E. (Daniel 4:23)` | `7 masa – 2,520 tahun hingga Kerajaan Mesias 1914 M (Daniel 4:23)` | `7 kali` = "7 times [frequency/multiplication]" instead of `7 masa` (JW Malay Daniel 4:23); `ke` → `hingga` |
| 34 | `caleb` | `Lebih dari 85 tahun` | `lebih daripada 85 tahun` | Capitalized `Lebih` (ENG: `more than 85 years`) + `dari` → `daripada` |
| 60 | `columbus` | `Hujung Tempoh Pra-Kolumbus di Amerika 1492` | `Akhir zaman pra-Columbus di Amerika 1492` | Unidiomatic `Hujung Tempoh` + title-case |
| 61 | `declaration_independence` | `Pengisytiharan Kemerdekaan 13 Koloni di Amerika 1776` | `Pengisytiharan Kemerdekaan 13 koloni di Amerika 1776` | Title-case `Koloni` → `koloni` |
| 62 | `tischendorf` | `Tischendorf menemui Codex Sinaiticus dari abad ke -4 pada tahun 1844` | `Tischendorf menemui Kodeks Sinaiticus dari abad ke-4 pada 1844` | Stray space before hyphen `ke -4` → `ke-4` |
| 71 | `codex_sinaiticus` | `Codex Sinaiticus ditulis` | `Kodeks Sinaiticus ditulis` | Malay spelling `Kodeks` (see MS-4) |
| 72 | `codex_vaticanus` | `Codex vaticanus ditulis` | `Kodeks Vaticanus ditulis` | Lowercase `vaticanus` → `Vaticanus`; `Codex` → `Kodeks` |
| 80 | `moses_escape` | `1553 B.C.E. Musa harus melarikan diri dari Mesir - Keluaran 2:15, Kisah 7:23` | `1553 SM Musa terpaksa melarikan diri dari Mesir – Keluaran 2:15, Kisah 7:23` | `harus` ("ought to") → `terpaksa` ("had to"); `B.C.E.` → `SM` |
| 94 | `king_north4` | `Kesatuan Soviet 1945-1991 (Daniel 11: 32-39, 40b, 41)` | `Kesatuan Soviet 1945-1991 (Daniel 11:32-39, 40b, 41)` | Stray space `11: 32-39` |
| 97 | `time_of_end2` | `Hari -hari terakhir` | `Hari-hari terakhir` | Stray space before hyphen `Hari -hari` |
| 98 | `suryavarman2` | `Raja Suryavarman II Membina Angkor Wat 1113-1150` | `Raja Suryavarman II membina Angkor Wat 1113-1150` | Title-case verb `Membina` → `membina` |
| 99 | `notre-dame` | `Notre-Dame de Paris Dibina 1163-1260` | `Notre-Dame de Paris dibina 1163-1260` | Title-case `Dibina` → `dibina` |
| 100 | `babel` | `Menara Babel Dibina` | `Menara Babel dibina` | Title-case `Dibina` → `dibina` |
| 103 | `Lots_daughters` | `Anak perempuan lot` | `Anak-anak perempuan Lot` | Lowercase `lot` → `Lot` + plural `Anak-anak` |
| 138 | `anointed` | `Pengumpulan Penguasa Kerajaan (Matius 24:31; 1 Korintus 15: 50-53; 1 Tesalonika 4: 15-17)` | `Pengumpulan penguasa Kerajaan (Matius 24:31; 1 Korintus 15:50-53; 1 Tesalonika 4:15-17)` | Title-case `Penguasa` + stray spaces `15: 50-53`, `4: 15-17` |
| 142 | `world_population` | `Penduduk dunia dalam berbilion -bilion dalam 2000 tahun yang lalu` | `Penduduk dunia dalam bilion sepanjang 2,000 tahun yang lalu` | Stray space `berbilion -bilion` + awkward `dalam berbilion-bilion` |
| 144 | `holy_roman_empire_c` | `Empayar Rom Suci - yang dikenali sebagai Empayar Rom Suci Negara Jerman selepas 1512` | `Empayar Rom Suci – dikenali sebagai Empayar Rom Suci Bangsa Jerman selepas 1512` | Redundant `yang` + `Negara Jerman` ("Country of Germany") → `Bangsa Jerman` ("German Nation") |
| 151 | `ur3` | `Dinasti ur III 𒋀𒀕𒆠` | `Dinasti Ur III 𒋀𒀕𒆠` | Lowercase `ur` → `Ur` (cuneiform signs intact) |
| 153 | `Al-Khwarizmi` | `al-khwarizmi menulis al-jabr (algebra)` | `al-Khwarizmi menulis Al-Jabr (Algebra)` | All-lowercase proper nouns `al-khwarizmi`, `al-jabr`, `algebra` |
| 161 | `tres_zapotes` | `September 3, 32 B.C.E.` | `3 September 32 SM` | English month-day order → Malay `3 September`; `B.C.E.` → `SM` |
| 180 | `timeline_created` | `Garis masa ini dicipta pada tahun 2023, tahun terpanas dalam sejarah manusia dan 125,000 tahun yang lalu` | `Garis masa ini dicipta pada tahun 2023, tahun terpanas dalam sejarah manusia dan 125,000 tahun terakhir` | `125,000 tahun yang lalu` = "125,000 years ago" instead of `"the last 125,000 years"` (`125,000 tahun terakhir`) |
| 403 | `Jeroboam2` | `Yerobeam II:` | `Yerobeam II` | **Stray trailing colon `:`** (currently marked `checked=True`!) |
| 464 | `7times` | `Wahyu 12: 9` | `Wahyu 12:9` | Stray space `12: 9` |
| 465 | `affliction2` | `Kisah 7: 6` | `Kisah 7:6` | Stray space `7: 6` |
| 535 | `tran_dynasty_c` | `Dinasti trần` | `Dinasti Trần` | Lowercase `trần` → `Trần` |
| 538 | `seljuk_empire_c` | `empayar Seljuk` | `Empayar Seljuk` | Lowercase `empayar` → `Empayar` |

*(Optional `checked=True` note: `L395` `OmriTibni` currently reads `Omri dan Tibni` for `Omri and Tibni together`, omitting `bersama-sama`; left unflagged in case it was shortened intentionally for box width, alongside `L319–L327` compact Canaanite clan labels without `Orang`.)*

---

## Questions Before Applying Changes

1. **MS-1**: Apply all unambiguous factual, Google Translate, dropped-content, footnote, proper-name, and typography fixes in Sections 1–3 & 5 (including `Barak, Debora, Yael` on L208, `biri-biri daripada kambing` on L137, `Paulus dihukum mati` on L41, `Lot` on L244, `Song Selatan`/`Song Utara` on L509–510, `penindasan` on L83/L101, `Syama` on L282, `Pembesar Trịnh dan pembesar Nguyễn` on L537, and removing the stray colon on `checked=True` L403 `Yerobeam II:`)?
2. **MS-2**: **Era markers (`SM` / `M` vs. `S.M.` / `M.`)**: Standardize all remaining English/secular era markers (`B.C.E.`, `BCE`, `C.E.`, `CE`, `AD`) to periodless **`SM`** and **`M`** (matching `checked=True` L5–L6, L457–L463, and `jw.org/ms`), or **`S.M.` / `M.`** (also seen on some `jw.org/ms` pages)?
3. **MS-3**: **Circa (`c.`) and verse/Watchtower abbreviations**: Standardize all circa markers (`c.`, `C.`, `C`, `ms`) to **`kira-kira`** (standard Malay on `jw.org/ms`) or compact **`s.`** (*sekitar*) for tight timeline boxes, and standardize verse/Watchtower markers `(v5)`/`(V5)` → **`(ay. 5)`** and `(W20 Mei)` → **`(w20.05)`** (or `(w20 Mei)`)?
4. **MS-4**: **JW Malay NWT vs. Indonesian/general terms (`Bible` vs. `Alkitab`, `Kodeks` vs. `Codex`)**: Standardize L51, L54–56, L66, L68–69, L534 from `Alkitab` / `Terjemahan Dunia Baru` to official JW Malay **`Bible`** and **`Kitab Suci Terjemahan Dunia Baharu`** (verified on `jw.org/ms`), and standardize `Codex` (L62, L71–73, L166, L171) to **`Kodeks`**?
