# Audit & Proposed Fixes for `db/dictionary_id.csv` (Branch `6.12`)

## Applied Status (2026-12-08, branch `6.12`)

- **Updated rows:** **190** active `Indonesian` (`text`) cells updated in [dictionary_id.csv](../dictionary_id.csv) (573 total lines: 1 header + 539 active + 33 `deprecated` rows untouched; all non-`text` columns byte-for-byte unchanged).
- **Confirmed conventions applied:**
  - **ID-1:** Applied all Sections 1–5 fixes (including `L6 CE` → `M`, restored Scripture refs/clauses on `L49`, `L66`, `L68–69`, `L208 Barak` → `Barak, Debora, Yael`, `L183 Enosh` → `Enos`, `L207 Shamgar` → `Samgar`, `L348 Jobab` → `Yobab`, `L423 Pekah` → `Pekah`, `L165 daniel2_iron_c` → `Tungkai besi dari Daniel 2`, `L448`+`L449` `Kores mengeluarkan dekret agar` / `orang Yahudi kembali ke Yerusalem`, all Google Translate homonym/voice fixes, NWT biblical names, `Orang ...` footnotes L351–368, `Kodeks`, `Tiongkok`, `Kekaisaran Inka`, and `Dinasti Trần`/`Lê`).
  - **ID-2:** Standardized all era markers to periodless JW Indonesian **`SM`** / **`M`** and stripped spurious `M.` from `ww1` (`L30`), `ww2` (`L31`), and `mohammed` (`L77`).
  - **ID-3:** Preserved **ASCII digits (`0–9`)** across all rows (including `L2 version = '6.12'` and `L505 p52 = 'Papirus P52'`).
  - **ID-4:** Standardized all circa markers to compact **`skt.`** (restoring missing second `skt.` on `L75 buddha` and `L78 confucius`), converted Daniel 11 verse markers on `L88`/`L92` to **`(ayat ...)`**, expanded `2Tim`/`Mat` on `L96`/`L179`, adopted JW Indonesian NWT wording (`Perjalanan Utusan Injil`, `Kuasa Dunia Anglo-Amerika`, `Penutup sistem ini`, `Harmagedon`, `Raja Selatan`/`Raja Utara`), preserved localized `(w20 Mei)` on `L95`, and localized `L135 peace_security` (`“Damai dan aman!” ... Pertanyaan Pembaca 26/2, 25/11`).
- **Verification:** Passed all integrity checks (`573` lines, `15` columns, LF `\n` endings, `0` edits to header/`deprecated`/non-`text` columns, `3/3` cuneiform parity on `L117`/`L151`/`L152`, `0` blank active rows, `0` ZWSP/BOM/non-NFC characters).

## Summary of Findings

Out of **539** active translatable rows in [dictionary_id.csv](../dictionary_id.csv) (plus 33 `deprecated` rows), **38** are marked `checked=True` (basic time units `L7–L11`, `L16–L19`, `L50`, `L5 BCE='SM'`, `L6 CE='C.E.'`, and 26 pure numeric empire/dynasty date spans `L471–L496`). A full read-only audit of all 539 active rows found **0** blank active rows, **0** invisible Unicode characters (`\u200b`/`\ufeff`/`\u200c`/`\u200d`), **0** non-NFC decomposed strings, and **3/3** intact Sumerian cuneiform rows (`L117`, `L151`, `L152`). However, **168 active rows** still match English verbatim (including `L6 CE = 'C.E.'` even though `checked=True`), and **189 active rows** exhibit dropped clauses/references, wrong biblical persons, severe Google Translate homonym traps, untranslated English/German-spelled proper names, broken footnotes, mixed `SM`/`SM.`/`M`/`M.`/`C.E.` era markers, mixed `c.`/`C.`/`skt.`/`sekitar.` circa markers, and JW Indonesian NWT (*Kitab Suci Terjemahan Dunia Baru*) terminology mismatches:

| Issue Category | Affected Active Rows | Examples |
|---|---:|---|
| **1. Critical factual, dropped-content & wrong-person bugs** | 11 | `CE` (L6, `checked=True`): **`C.E.`** untranslated (should be `M`); `event_1914` (L49): **dropped `(Lukas 21:24)`**; `jehovahs_witnesses` (L66): **dropped `(Yesaya 43:10, 12)`**; `new_world_translation1`/`2` (L68, L69): **dropped second clauses** + English title; `Enosh` (L183): **`Henokh`** (wrong patriarch, duplicates L187 `Enoch`); `Shamgar` (L207): **`Dukuh`** ("hamlet/village" → `Samgar`); `Barak` (L208): **dropped Debora, Yael**; `Jobab` (L348): **`Ayub`** ("Job" → `Yobab`); `Pekah` (L423): **`Zakat`** ("Islamic alms" → `Pekah`); `daniel2_iron_c` (L165): **`Kaki besi`** ("iron feet" → `Tungkai besi`) |
| **2. Severe Google Translate blunders & homonym traps** | 23 | `69weeks` (L15): **`Yesus membaptis`** (active voice = "Jesus baptized [someone]" → `Yesus dibaptis`); `timespan_judges2` (L22): **`Waktu para juri`** ("competition judges" → `Zaman para hakim`); `Basemath` (L278): **`Dasar·matematika`** (`Base` + `math`! → `Basemat`); `Milcah2` (L271): **`Catur, Hazo,`** (`Chesed` → "chess" → `Kesed, Hazo,`); `Job` (L226): **`Pekerjaan`** ("work" → `Ayub`); `Lot` (L244): **`Banyak`** ("a lot" → `Lot`); `Hazarmaveth` (L340): **`bahayamareth`** (`hazard` → `bahaya` → `Hazarmawet`); `northern-song_c` (L510): **`Lagu Utara`** ("North music" → `Song Utara`); `vandals_c` (L539): **`pengacau`** ("troublemakers" → `Vandal`); `gonghe` (L129): **`Kabupaten Gonghe`** ("Gonghe County" → `Perwalian Gonghe`); `daniel2_8` (L452): **`Aturan atas Israel`** ("regulations" → `Memerintah atas Israel`); `revival_le_dynasty_c` (L537): **`Tuan Trịnh dan Tuan Nguyễn`** ("Mister" → `Penguasa...`) |
| **3. Untranslated English/German names, genealogies & footnotes (`*_fn`)** | 82 | 67 untranslated/non-NWT biblical & historical names across Genesis/Judges/Kings/Prophets & `francia` (`Merovingian`/`Carolingian`), e.g. `Seth`, `Jared`, `Arpachshad`, `Isak`, `Solomo`, `Caleb`, `Sarah`, `Milcah`, `Rachel`, `Levi`, `Dinah`, `Benjamin`, `Schammah`, `Schallum`, `Pekahiah`, `Hoshea`, `Joel`, `Vespasian`, `Arkite`, `Arvadite`, `sinit`, `Zemarit`, `Casluh`, `Sheleph`; plus 15 footnotes (L351–L368) mixing `Bangsa`/`Kaum`/`Orang`/bare names, lowercase `orang Yebus`, untranslated `Judith?`, and truncated `Hakim 6:10` |
| **4. Era markers, `c.`/`skt.`/`sekitar`, verse `(v...)` & JW NWT terms** | 52 | Mixed `SM` vs `SM.` (`L26`, `L42`, `L46`, `L47`, `L88`, `L158`, `L161`, `L162`, `L460–461`), `M` vs `M.` (`L25`, `L36`, `L38–40`, `L51`, `L59`, `L77`, `L108`, `L148`, `L462–463`), and spurious `M.` on `ww1`/`ww2` (`L30–31`); mixed `c.`/`C.`/`skt.`/`sekitar.`/`sekitar`/`sekitar tahun` across 24 rows; untranslated `(v11, 12)`/`(v28)` in `L88`, `L92`; `2Tim 3:1` (L96) & `Mat` (L179); JW NWT terms (`Kuasa Dunia Anglo-Amerika`, `Raja Utara`/`Raja Selatan`, `Perjalanan Utusan Injil`, `Penutup sistem ini`, `Harmagedon`) |
| **5. Grammar, capitalization, diacritics & typography** | 21 | Lowercase starts (`L60`, `L61`, `L100`, `L528`, `L538`), mixed `Codex`/`Kodeks` (`L62`, `L71`, `L72` vs `L73`, `L166`, `L171`), `Mekkah` → `Mekah` (L79), `Sîn-lēqi-unninni` (ok) vs missing Vietnamese diacritics (`Dinasti Tran`/`Dinasti Le` L535–536 vs L167 `Nguyễn`), `Cina` → `Tiongkok` (L520–521), `Konsili Nicea` → `Nikea` (L503), `Kerajaan Lombardia` → `Lombard` (L540) |

---

## 1. Critical Factual, Dropped-Content & Wrong-Person Bugs

| Line | Key | English | Current `text` | Proposed Fix | Issue |
|---:|---|---|---|---|---|
| 6 | `CE` | `C.E.` | `C.E.` *(chk=True)* | `M` | **Untranslated English `C.E.`** despite `checked=True`; JW Indonesian NWT (`jw.org/id`) uses **`M`** (*Masehi*) |
| 49 | `event_1914` | `End of the time of the nations (Luke 21:24), God’s Kingdom starts to rule in heaven 1914 C.E.` | `Akhir zaman bangsa-bangsa, kerajaan Allah mulai memerintah di surga 1914 M. ` | `Akhir zaman bangsa-bangsa (Lukas 21:24), Kerajaan Allah mulai memerintah di surga 1914 M` | **Dropped `(Lukas 21:24)`**, lowercase `kerajaan`, trailing space & period on `M.` |
| 66 | `jehovahs_witnesses` | `The Bible Students adopt a new name – Jehovah’s Witnesses (Isaiah 43:10, 12) in Columbus, Ohio, 1931` | `Siswa-Siswa Alkitab mengadopsi nama baru – Saksi-Saksi Yehuwa. Di Columbus, Ohio, 1931` | `Siswa-Siswa Alkitab mengadopsi nama baru – Saksi-Saksi Yehuwa (Yesaya 43:10, 12) di Columbus, Ohio, 1931` | **Dropped `(Yesaya 43:10, 12)`** and split sentence with stray period before `Di` |
| 68 | `new_world_translation1` | `“New World Translation of the Holy Scriptures” released in Manchester, England on June 18, 1960, reintroduces the name Jehovah in many parts of the Bible` | `"New World Translation of the Holy Scriptures" dirilis di Manchester, Inggris pada tanggal 18 Juni 1960` | `"Kitab Suci Terjemahan Dunia Baru" dirilis di Manchester, Inggris pada 18 Juni 1960, memperkenalkan kembali nama Yehuwa di banyak bagian Alkitab` | **Dropped entire second clause** + untranslated title (JW Indonesian NWT title verified on `jw.org/id`) |
| 69 | `new_world_translation2` | `Revised “New World Translation of the Holy Scriptures” released at annual meeting 2013, optimized to be used digitally and online` | `Revisi "New World Translation of the Holy Scriptures" dirilis pada pertemuan tahunan 2013` | `Revisi "Kitab Suci Terjemahan Dunia Baru" dirilis pada pertemuan tahunan 2013, dioptimalkan untuk digunakan secara digital dan daring` | **Dropped entire second clause** + untranslated title |
| 165 | `daniel2_iron_c` | `Iron legs from Daniel 2` | `Kaki besi dari Daniel 2` | `Tungkai besi dari Daniel 2` | **Anatomical error:** `kaki` = "feet" (used in L132 `kaki besi` for Daniel 2:33 `feet of iron`); JW Indonesian NWT Daniel 2:33 uses **`tungkai`** ("legs") |
| 183 | `Enosh` | `Enosh` | `Henokh` | `Enos` | **Wrong patriarch:** duplicated L187 `Enoch` (`Henokh`); JW Indonesian NWT Genesis 5:6 uses **`Enos`** |
| 207 | `Shamgar` | `Shamgar` | `Dukuh` | `Samgar` | **Hallucination:** `Dukuh` = "hamlet/village"; JW Indonesian NWT Judges 3:31 uses **`Samgar`** |
| 208 | `Barak` | `Barak, Deborah, Jael` | `Barak` | `Barak, Debora, Yael` | **Dropped Deborah and Jael** (verified `Debora`, `Yael` on `jw.org/id`) |
| 348 | `Jobab` | `Jobab` | `Ayub` | `Yobab` | **Wrong biblical person:** `Ayub` = `Job`; Genesis 10:29 son of Joktan in JW Indonesian NWT is **`Yobab`** |
| 423 | `Pekah` | `Pekah` | `Zakat` | `Pekah` | **Hallucination:** `Zakat` = Islamic alms/tithe; JW Indonesian NWT 2 Kings 15:27 uses **`Pekah`** |

---

## 2. Severe Google Translate Blunders & Homonym Traps

| Line | Key | English | Current `text` | Proposed Fix | Issue |
|---:|---|---|---|---|---|
| 3 | `pdf_title` | `6,000 Years of Human History — A Timeline` | `6000 tahun sejarah manusia divisualisasikan` | `6.000 Tahun Sejarah Manusia — Garis Waktu` | Old source phrasing (`divisualisasikan`), missing Indonesian thousand dot (`6.000`) |
| 4 | `pdf_subject` | `Timeline of human history from 4000 B.C.E. to present` | `Garis waktu umat manusia` | `Garis waktu sejarah manusia dari 4000 SM hingga sekarang` | Truncated (missing `sejarah` and entire `4000 SM` to present span) |
| 12 | `Deluge` | `Deluge` | `Banjir` | `Air Bah` | Generic "flood" instead of biblical **`Air Bah`** (NWT Genesis 6–9) |
| 15 | `69weeks` | `Jesus baptized autumn 29 C.E.` | `Yesus membaptis pada musim gugur 29 M.` | `Yesus dibaptis pada musim gugur 29 M` | **Active voice `membaptis`** ("Jesus baptized [someone]") instead of passive **`dibaptis`** |
| 22 | `timespan_judges2` | `Time of the judges` | `Waktu para juri` | `Zaman para hakim` | **`para juri`** = competition/talent-show judges instead of biblical `para hakim` |
| 28 | `exile2` | `Exile` | `pengasingan` | `Pembuangan` | Lowercase generic "banishment" instead of biblical **`Pembuangan`** |
| 29 | `7times2` | `7 times – 2520 years to the Messianic Kingdom 1914 C.E. (Daniel 4:23)` | `7 kali – 2520 tahun menuju Kerajaan Mesianik 1914 M (Daniel 4:23)` | `7 masa – 2.520 tahun menuju Kerajaan Mesias 1914 M (Daniel 4:23)` | **`7 kali`** ("7 times/multiplications") instead of JW NWT Daniel 4:23 **`7 masa`** |
| 58 | `ransom` | `Middle of week “sacrifice to cease” Daniel 9:27` | `tengah minggu "korban untuk berhenti" Daniel 9:27` | `Pertengahan minggu "korban dihentikan" Daniel 9:27` | Lowercase start + literal MT `"korban untuk berhenti"` ("sacrifice to stop itself") |
| 74 | `john` | `John writes “Revelation” while exiled on Patmos 96-98 C.E.` | `Yohanes menulis "wahyu" ketika diasingkan di Patmos 96-98 M.` | `Yohanes menulis "Wahyu" ketika diasingkan di Patmos 96-98 M` | Lowercase generic `"wahyu"` instead of Bible book **`"Wahyu"`** (cf. L134, L139–141, L464) |
| 76 | `buddha2` | `Buddha alternatively c. 480-400 B.C.E.` | `Buddha sebagai alternatif, sekitar 480-400 SM.` | `Buddha, menurut perkiraan lain, skt. 480-400 SM` | Awkward calque `sebagai alternatif` ("as an option") + trailing period on `SM.` |
| 129 | `gonghe` | `Gonghe Regency 841-828 B.C.E.` | `Kabupaten Gonghe 841-828 SM` | `Perwalian Gonghe 841-828 SM` | **`Kabupaten`** = modern Indonesian regency/district instead of historical **`Perwalian`** |
| 142 | `world_population` | `World population in billions in the last 2000 years` | `Populasi dunia mencapai miliaran dalam 2000 tahun terakhir` | `Populasi dunia dalam miliaran selama 2.000 tahun terakhir` | **`mencapai miliaran`** ("reached billions") misreads chart Y-axis unit label `in billions` |
| 158 | `maya_calendar` | `Calculated beginning of Maya calendar August 11, 3114 B.C.E.` | `Dihitung awal kalender Maya 11 Agustus 3114 SM.` | `Perhitungan awal kalender Maya 11 Agustus 3114 SM` | Awkward calque `Dihitung awal...` + trailing period on `SM.` |
| 226 | `Job` | `Job` | `Pekerjaan` | `Ayub` | **Homonym trap:** `"work/employment"` instead of **`Ayub`** |
| 244 | `Lot` | `Lot` | `Banyak` | `Lot` | **Homonym trap:** `"many/a lot"` instead of **`Lot`** |
| 271 | `Milcah2` | `Chesed, Hazo,` | `Catur, Hazo,` | `Kesed, Hazo,` | **Homonym trap:** `Chesed` read as `"Chess"` (`Catur`)! NWT Genesis 22:22: **`Kesed, Hazo,`** |
| 278 | `Basemath` | `Basemath` | `Dasar·matematika` | `Basemat` | **Compound split trap:** `Base`+`math` → `"basic mathematics"`; NWT Genesis 36:3: **`Basemat`** |
| 340 | `Hazarmaveth` | `Hazarmaveth` | `bahayamareth` | `Hazarmawet` | **Garbled MT:** `hazard` → `bahaya` + lowercase; NWT Genesis 10:26: **`Hazarmawet`** |
| 448 | `daniel2_4` | `Cyrus decrees return` | `Dekrit Cyrus kembali` | `Kores mengeluarkan dekret agar` | Broken syntax ("Cyrus's decree returns"); connects to L449 (`orang Yahudi kembali ke Yerusalem`) |
| 452 | `daniel2_8` | `Rules over Israel` | `Aturan atas Israel` | `Memerintah atas Israel` | **Homonym trap:** noun `Aturan` ("regulations") instead of verb **`Memerintah`** |
| 510 | `northern-song_c` | `Northern Song` | `Lagu Utara` | `Song Utara` | **Homonym trap:** `"Song"` → music (`Lagu Utara`), mismatching L509 `Song Selatan` |
| 537 | `revival_le_dynasty_c` | `Trịnh lords and Nguyễn lords` | `Tuan Trịnh dan Tuan Nguyễn` | `Penguasa Trịnh dan Penguasa Nguyễn` | **`Tuan`** ("Mister/Sir") instead of historical `Penguasa` (or `Dinasti`) |
| 539 | `vandals_c` | `Vandals` | `pengacau` | `Vandal` | **Homonym trap:** modern `"troublemakers"` instead of Germanic tribe **`Vandal`** (cf. L172) |

---

## 3. Untranslated English/German Names, Genealogies & Footnotes (`*_fn`)

### A. Untranslated / Non-NWT Proper Names (67 rows)

Verified directly against JW Indonesian *Kitab Suci Terjemahan Dunia Baru* (`jw.org/id`) in Genesis 4, 5, 10, 11, 22, 25, 26, 28, 29, 30, 35, 36, 46, Judges, and 1–2 Kings:

| Line | Key | English | Current `text` | Proposed Fix (JW NWT) | Note |
|---:|---|---|---|---|---|
| 173 | `francia` | `c. 481/509 – 843, Merovingian until 751, then Carolingian` | `C. 481/509 – 843, Merovingian sampai 751, kemudian Carolingian` | `skt. 481/509 – 843, Merovingia hingga 751, kemudian Karolingia` | `C.` + English `-ian` forms |
| 182 | `Seth` | `Seth` | `Seth` | `Set` | Untranslated English |
| 184 | `Kenan` | `Kenan (Cainan)` | `Kenan` | `Kenan (Kainan)` | Dropped `(Kainan)` (Luke 3:37) |
| 186 | `Jared` | `Jared` | `Jared` | `Yared` | Untranslated English |
| 192 | `Arpachshad` | `Arpachshad` | `Arpachshad` | `Arpakhsyad` | Untranslated English (`Arpakhsyad` NWT / `Arpakhsad` TB) |
| 193 | `Shelah` | `Shelah` | `Syelah` | `Syela` | JW NWT Genesis 11:12 uses `Syela` (also `Syelah`) |
| 201 | `Isaac` | `Isaac` | `Isak` | `Ishak` | Missing `h` (`Ishak` in NWT/KBBI) |
| 211 | `Jair` | `Jair` | `Jair` | `Yair` | Untranslated English |
| 220 | `Solomon` | `Solomon` | `Solomo` | `Salomo` | Typo/blend `Solomo` → `Salomo` |
| 229 | `caleb2` | `Caleb` | `Caleb` | `Kaleb` | Untranslated English |
| 232 | `Claudius` | `Claudius` | `Claudius` | `Klaudius` | Untranslated Latin/English (`Klaudius` on `jw.org/id`) |
| 239 | `Sarah` | `Sarah` | `Sarah` | `Sara` | English `-h` |
| 243 | `Milcah` | `Milcah` | `Milcah` | `Milka` | Untranslated English |
| 245 | `Ammon` | `Ben-ammi (Ammon)` | `Ben-ammi (Amon)` | `Ben-ami (Amon)` | Indonesian NWT uses single `m` (`Ben-ami`) |
| 250 | `Rachel` | `Rachel` | `Rachel` | `Rakhel` | Untranslated English |
| 252 | `Zilpah` | `Zilpah` | `Zilpah` | `Zilpa` | English `-h` |
| 255 | `Levi` | `Levi` | `Levi` | `Lewi` | Untranslated English |
| 259 | `Dinah` | `Dinah` | `Dinah` | `Dina` | Untranslated English |
| 265 | `Benjamin` | `Benjamin` | `Benjamin` | `Benyamin` | Untranslated English |
| 270 | `Milcah1` | `Uz, Buz, Kemuel,` | `Uz, Buz, Kemuel,` | `Us, Bus, Kemuel,` | Indonesian `s` (`Us, Bus, Kemuel,`) |
| 272 | `Milcah3` | `Pildash, Jidlaph` | `Pildash, Jidlaph` | `Pildas, Yidlaf` | NWT Genesis 22:22 (`Pildas, Yidlaf` / `Jidlaf`) |
| 275 | `Tahash` | `Tahash` | `Tahash` | `Tahas` | English `-sh` |
| 276 | `Maacah` | `Maacah` | `Maacah` | `Maakha` | Untranslated English |
| 277 | `Mahalath` | `Mahalath/` | `Mahalath/` | `Mahalat/` | Untranslated English (`Mahalat` NWT Gen 28:9) |
| 280 | `Nahath` | `Nahath` | `Nahath` | `Nahat` | Untranslated English |
| 282 | `Shammah` | `Shammah` | `Schammah` | `Syamah` | German `Sch-` spelling; NWT Gen 36:13 uses `Syamah` |
| 283 | `Mizzah` | `Mizzah` | `Mizzah` | `Miza` | Untranslated English |
| 284 | `Adah` | `Adah` | `Adah` | `Ada` | Untranslated English |
| 288 | `Zepho` | `Zepho` | `Zepho` | `Zefo` | Untranslated English |
| 289 | `Kenaz` | `Kenaz` | `Kenaz` | `Kenas` | Untranslated English |
| 293 | `Oholibamah` | `Oholibamah` | `Oholibamah` | `Oholibama` | Untranslated English |
| 294 | `Jeush` | `Jeush` | `Jeush` | `Yeus` | Untranslated English |
| 295 | `Jalam` | `Jalam` | `Jalam` | `Yalam` | Untranslated English |
| 296 | `Nebaioth` | `Nebaioth` | `Nebaiot` | `Nebayot` | NWT Gen 25:13 uses `Nebayot` |
| 298 | `Mishma` | `Mishma` | `Mishma` | `Misma` | Untranslated English |
| 300 | `Dumah_Massa` | `Dumah, Massa` | `Dumah, Massa` | `Duma, Masa` | Untranslated English (`Duma, Masa` NWT Gen 25:14) |
| 303 | `Jetur` | `Jetur` | `Jetur` | `Yetur` | Untranslated English |
| 305 | `Kedemah` | `Kedemah` | `Kedemah` | `Kedema` | Untranslated English |
| 308 | `Jokshan` | `Jokshan` | `Jokshan` | `Yoksyan` | Untranslated English (`Yoksyan` NWT Gen 25:2) |
| 311 | `Ishbak` | `Ishbak` | `ishbak` | `Isbak` | Lowercase + English `sh` (`Isbak` NWT Gen 25:2) |
| 312 | `Shuah` | `Shuah` | `Shuah` | `Syuah` | Untranslated English |
| 321 | `Girgashite` | `Girgashite` | `orang Girgashi` | `orang Girgasyi` | NWT Gen 10:16 uses `orang Girgasyi` |
| 323 | `Arkite` | `Arkite` | `Arkite` | `orang Arki` | Untranslated English (NWT Gen 10:17 `orang Arki`) |
| 324 | `Sinite` | `Sinite` | `sinit` | `orang Sinit` | Lowercase/incomplete (NWT Gen 10:17 `orang Sinit`) |
| 325 | `Arvadite` | `Arvadite` | `Arvadite` | `orang Arwad` | Untranslated English (NWT Gen 10:18 `orang Arwad`) |
| 326 | `Zemarite` | `Zemarite` | `Zemarit` | `orang Zemar` | English `-t` (NWT Gen 10:18 `orang Zemar`) |
| 331 | `Casluh` | `Casluh` | `Casluh` | `Kasluhim` *(or `Kasluh`)* | Untranslated English (NWT Gen 10:14 `Kasluhim`) |
| 339 | `Sheleph` | `Sheleph` | `Sheleph` | `Syelef` | Untranslated English (NWT Gen 10:26 `Syelef`) |
| 341 | `Jerah` | `Jerah` | `Jerah` | `Yerah` | Untranslated English |
| 344 | `Diklah_Obal` | `Diklah, Obal` | `Diklah, Obal` | `Dikla, Obal` | Untranslated English (NWT Gen 10:27–28 `Dikla, Obal`) |
| 346 | `Sheba_Ophir` | `Sheba, Ophir` | `Sheba, Ofir` | `Syeba, Ofir` | NWT Gen 10:28 uses `Syeba, Ofir` |
| 347 | `Havilah` | `Havilah` | `Havilah` | `Hawila` | Untranslated English (NWT Gen 10:29 `Hawila`) |
| 373 | `Mehujael` | `Mehujael` | `Mehujael` | `Mehuyael` | Untranslated English (NWT Gen 4:18 `Mehuyael`) |
| 374 | `Methushael` | `Methushael` | `Metushael` | `Metusyael` | NWT Gen 4:18 uses `Metusyael` |
| 375 | `Jabal` | `Jabal` | `Jabal` | `Yabal` | Untranslated English |
| 376 | `Jubal` | `Jubal` | `Jubal` | `Yubal` | Untranslated English |
| 377 | `Zillah` | `Zillah` | `Zilah` | `Zila` | NWT Gen 4:19 uses `Zila` |
| 379 | `Naamah` | `Naamah` | `Naamah` | `Naama` | Untranslated English |
| 386 | `Athaliah` | `Queen Athaliah` | `Ratu Athaliah` | `Ratu Atalia` | English spelling (NWT 2 Kings 11 `Atalia`) |
| 389 | `Uzziah` | `Uzziah (Azariah)` | `Uzia (Azarya)` | `Uzia (Azaria)` | Indonesian NWT uses `Azaria` |
| 400 | `Jehoahaz2` | `Jehoahaz` | `Yeoahas` | `Yehoahas` *(or `Yoahas`)* | Non-standard blend `Yeoahas`; NWT 2 Kings 13 uses `Yehoahas` (cf. L415 `Yoahas`) |
| 401 | `JehoahazJehoash` | `Jehoahaz and Jehoash` | `Yeoahas dan Yoas` | `Yehoahas dan Yoas` *(or `Yoahas dan Yoas`)* | Consistency with L400 |
| 408 | `Joel` | `Joel` | `Joel` | `Yoel` | Untranslated English |
| 420 | `Shallum` | `Shallum` | `Schallum` | `Salum` | German `Sch-` spelling; NWT 2 Kings 15:10 uses `Salum` |
| 422 | `Pekahiah` | `Pekahiah` | `Pekahiah` | `Pekahya` | Untranslated English (NWT 2 Kings 15:22 `Pekahya`) |
| 424 | `Hoshea` | `Hoshea` | `Hoshea` | `Hosyea` | Untranslated English (NWT 2 Kings 17 `Hosyea`, distinct from L425 `Hosea`) |
| 501 | `Vespasian` | `Vespasian` | `Vespasian` | `Vespasianus` | Untranslated English |

### B. Footnotes Cluster (L349–L369 — 15 rows flagged, incl. L365)

The footnotes mix **`Orang ...`** (L349, L350, L354, L360, L362, L368, L369), **`Bangsa ...`** (L352, L356–359, L363), **`Kaum ...`** (L367), **bare country/ancestor names** (L351, L353, L355, L361, L366), lowercase `orang` (L364), truncated book name `Hakim` (L368), and untranslated `Judith?` (L365):

| Line | Key | Current `text` | Proposed Fix | Issues |
|---:|---|---|---|---|
| 351 | `Aram_fn` | `3) Aram: Hosea 12:12` | `3) Orang Aram: Hosea 12:12` | Missing `Orang` (demonym) |
| 352 | `Elam_fn` | `4) Bangsa Elam: Ezra 4:9` | `4) Orang Elam: Ezra 4:9` | Standardize `Bangsa` → `Orang` |
| 353 | `Asshur_fn` | `5) Asiria: Yehezkiel 27:23` | `5) Orang Asyur: Yehezkiel 27:23` *(or `Orang Asiria`)* | Missing `Orang`; align with L44/L333 `Asyur` |
| 355 | `Cush_fn` | `7) Etiopia [orang Kus]: 2 Raja-raja 19:9` | `7) Orang Etiopia [orang Kus]: 2 Raja-Raja 19:9` | Missing `Orang`; NWT capitalization `2 Raja-Raja` |
| 356 | `Edom_fn` | `8) Bangsa Edom: Bilangan 20:14-17` | `8) Orang Edom: Bilangan 20:14-17` | Standardize `Bangsa` → `Orang` |
| 357 | `Moab_fn` | `9) Bangsa Moab: Ulangan 23:3, 4` | `9) Orang Moab: Ulangan 23:3, 4` | Standardize `Bangsa` → `Orang` |
| 358 | `Ammon_fn` | `10) Bangsa Amon: Yosua 12:2` | `10) Orang Amon: Yosua 12:2` | Standardize `Bangsa` → `Orang` |
| 359 | `Midian_fn` | `11) Bangsa Midian: Bilangan 31:2, 3` | `11) Orang Midian: Bilangan 31:2, 3` | Standardize `Bangsa` → `Orang` |
| 361 | `Teman_fn` | `13) Teman: Ayub 42:7` | `13) Orang Teman: Ayub 42:7` | Missing `Orang` |
| 363 | `Heth_fn` | `15) Bangsa Het: Kejadian 15:20` | `15) Orang Het: Kejadian 15:20` | Standardize `Bangsa` → `Orang` |
| 364 | `Jebusite_fn` | `16) orang Yebus: Yosua 15:63` | `16) Orang Yebus: Yosua 15:63` | Lowercase `orang` |
| 365 | `Judith` | `Judith?` | `Yudit?` | Untranslated English (NWT Genesis 26:34 `Yudit`) |
| 366 | `Lud_fn` | `17) Lydia: 1 Tawarikh 1:17` | `17) Orang Lidia: 1 Tawarikh 1:17` | Bare region name `Lydia` → `Orang Lidia` |
| 367 | `Ishmael_fn` | `18) Kaum Ismael: Kejadian 37:27` | `18) Orang Ismael: Kejadian 37:27` | Standardize `Kaum` → `Orang` |
| 368 | `Amorite_fn` | `19) Orang Amori: Hakim 6:10` | `19) Orang Amori: Hakim-Hakim 6:10` | Truncated book name `Hakim` → JW NWT **`Hakim-Hakim`** |

---

## 4. Era Markers, `c.` / `skt.` / `sekitar`, Verse `(v...)` & JW NWT Consistency

### A. Era Markers (`SM` / `M`)
Verified on `jw.org/id` (*Terjemahan Dunia Baru*, Daniel 2, Appendix B): JW Indonesian uses **`SM`** (*Sebelum Masehi*) and **`M`** (*Masehi*) **without periods** (matching `L5 BCE='SM'`, `L13–14`, `L20–21`, `L27`, `L43–45`, `L48`, `L57`, `L73`, `L75`, `L78`, `L80–83`, `L457–459`, `L466–470`). However:
- **Trailing periods on `SM.` / `M.` (19 rows in Sec. 4, plus L15/L49/L74/L76 in Sec. 1–2):** `L25`, `L26`, `L36`, `L38`, `L39`, `L40`, `L42`, `L46`, `L47`, `L51`, `L59`, `L88`, `L108`, `L148`, `L158` (Sec. 2), `L161`, `L162`, `L460`, `L461`, `L462`, `L463` use **`SM.`** or **`M.`** with a period.
- **Spurious `M.` added where English has no `C.E.` (3 rows):**
  - `L30 ww1`: `Perang Dunia I – 1914–1918 M.` → `Perang Dunia I – 1914–1918`
  - `L31 ww2`: `Perang Dunia II – 1939–1945 M.` → `Perang Dunia II – 1939–1945`
  - `L77 mohammed`: `Muhammad sekitar tahun 570-632 M.` → `Muhammad skt. 570-632` (or keep `M` if desired, without period)

### B. Circa (`c.` / `C.` / `skt.` / `sekitar`) & Verse Markers (`(v...)`)
The file mixes **6** circa forms:
- Raw English/uppercase `c.` / `C.`: `L106 Herodotus` (`c.`), `L130 Ashoka` (`c.`), `L148 Teotihuacan` (`c.`), `L159 xia-dynasty2` (`C. 2070 – sekitar. 1600`, bogus period on `sekitar.`!), `L166 argenteus` (`c.`), `L171 aleppo_codex` (`c.`), `L173 francia` (`C.`)
- Compact Indonesian `skt.`: `L109 Pythagoras` (`skt. 570 – skt. 495 SM`)
- Long `sekitar` / `sekitar tahun`: `L35–41`, `L51`, `L75–78`, `L108`, `L110–112`, `L114–116`, `L120–121`
  - *(Note: `L75 buddha` and `L78 confucius` also dropped the second `c.` in `c. 563–c. 483` / `c. 551–c. 479`.)*
- **Recommendation (see Q2):** Standardize all `c.`/`C.`/`sekitar.` defects (and optionally all `sekitar`/`sekitar tahun`) to **`skt.`** (compact, fits tight boxes) or **`sekitar`**.
- **Verse markers:**
  - `L86 king_north` uses `(ayat 5)`, `(ayat 10)`, `(ayat 18, 19)`, `(ayat 20)`, `(ayat 21-24)`.
  - `L88 king_south` still has raw English **`(v11, 12)`**, **`(v15, 16)`** → **`(ayat 11, 12)`**, **`(ayat 15, 16)`** (or compact `(ay. 11, 12)`).
  - `L92 king_north2` still has raw English **`(v28)`**, **`(v29)`**, **`(v30b)`**, **`(v31a)`** → **`(ayat 28)`**, **`(ayat 29)`**, **`(ayat 30b)`**, **`(ayat 31a)`**.
- **Book abbreviations & spacing:**
  - `L96 time_of_end`: `2Tim 3:1` (missing space) → `2 Timotius 3:1`
  - `L179 tribulation`: `Mat 24:21, 22` → `Matius 24:21, 22` (all other Gospel refs in the file write out `Matius`/`Markus`/`Lukas`)

### C. JW Indonesian NWT Terminology (`jw.org/id`)
- **L35 / L37 / L38 (`missionary1–3`)**: Mixes `Perjalanan Penginjilan` (L35) and `Perjalanan Misionaris` (L37–38). Official JW Indonesian publications use **`Perjalanan Utusan Injil`** (*Pertama*, *Kedua*, *Ketiga*).
- **L85 `persia`**: `Koresh Agung, Cambyses II, Darius I 490 SM, Xerxes I 480 SM` — `jw.org/id` uses **`Kores Agung`** (or `Koresh`), **`Kambises II`**.
- **L90 / L132 / L455 (`king_south2`, `Angloamerica2`, `daniel2_11`)**: Use `Kekuatan Dunia Anglo-Amerika` (L90, L455) or bare `Anglo-Amerika` (L132 — dropped `World Power`!), whereas JW Indonesian Watchtower / NWT uses **`Kuasa Dunia Anglo-Amerika`** (also fix `dalam nubuat dalam Daniel` → `dalam nubuat di Daniel` on L132).
- **L96 `time_of_end`**: `Kesimpulan dari sistem segala sesuatu (Matius 24:3)` is literal MT; JW Indonesian NWT Matthew 24:3 uses **`penutup sistem ini`** (or **`Penutup zaman`**).
- **L139 `armageddon`**: `Pertempuran Armageddon` (English `dd`); JW Indonesian NWT uses **`Harmagedon`** (cf. L141 `Armagedon`).
- **L163 `king_south_light_c` & L164 `king_north_light_c`**: Use `Raja Negeri Selatan` / `Raja Negeri Utara`, whereas L87/L89/L91 and `jw.org/id` use **`Raja Selatan`** / **`Raja Utara`**.

---

## 5. Grammar, Capitalization, Diacritics & Typography (21 rows)

| Line | Key | Current `text` | Proposed Fix | Issue |
|---:|---|---|---|---|
| 60 | `columbus` | `akhir periode pra-Columbus di Amerika 1492` | `Akhir periode pra-Columbus di Amerika 1492` | Lowercase start |
| 61 | `declaration_independence` | `deklarasi kemerdekaan 13 koloni di Amerika 1776` | `Deklarasi kemerdekaan 13 koloni di Amerika 1776` | Lowercase start |
| 62 | `tischendorf` | `Tischendorf menemukan Codex Sinaiticus dari abad ke-4 pada tahun 1844` | `Tischendorf menemukan Kodeks Sinaiticus dari abad ke-4 pada tahun 1844` | Mixes `Codex` (L62, L71–72) with `Kodeks` (L73, L166, L171) |
| 71 | `codex_sinaiticus` | `Codex Sinaiticus ditulis` | `Kodeks Sinaiticus ditulis` | Same `Codex`/`Kodeks` consistency |
| 72 | `codex_vaticanus` | `Codex Vaticanus ditulis` | `Kodeks Vaticanus ditulis` | Same `Codex`/`Kodeks` consistency |
| 79 | `hijrah` | `Hijrah - Perjalanan Mekkah ke Madinah 16 Juli 622` | `Hijrah – Perjalanan dari Mekah ke Madinah, 16 Juli 622` | KBBI spelling is **`Mekah`** (single `k`); missing `dari` |
| 100 | `babel` | `menara Babel dibangun` | `Menara Babel dibangun` | Lowercase start |
| 124 | `three-kingdoms` | `Tiga kerajaan 220-280 M` | `Tiga Kerajaan 220-280 M` | Proper historical period capitalization |
| 125 | `sixteen-kingdoms` | `Enam belas kerajaan 304-439 M` | `Enam Belas Kerajaan 304-439 M` | Proper historical period capitalization |
| 146 | `maya_classic_c` | `Peradaban Maya – Periode klasik` | `Peradaban Maya – Periode Klasik` | Capitalize period name |
| 147 | `maya_postclassic_c` | `Peradaban Maya – Periode pascaklasik` | `Peradaban Maya – Periode Pascaklasik` | Capitalize period name |
| 174 | `francia_c` | `Kerajaan Frank` | `Kerajaan Franka` | Standard Indonesian `Kerajaan Franka` |
| 176 | `black_death` | `Kematian Hitam 1346-1353` | `Wabah Hitam 1346-1353` | Idiomatic Indonesian `Wabah Hitam` (over literal `Kematian Hitam`) |
| 503 | `nicaea1` | `Konsili Nicea Pertama` | `Konsili Nikea Pertama` | Standard Indonesian spelling **`Nikea`** |
| 520 | `three-kingdoms_c` | `Cina` | `Tiongkok` | Consistency with L160/L507 (`Tiongkok`) and official Indonesian usage (Keppres 12/2014) |
| 521 | `sixteen-kingdoms_c` | `Cina` | `Tiongkok` | Same as L520 |
| 528 | `inca_empire_c` | `kerajaan Inca` | `Kekaisaran Inka` *(or `Kekaisaran Inca`)* | Lowercase start + `kerajaan` → `Kekaisaran` (Empire, matching L525/526/529) |
| 535 | `tran_dynasty_c` | `Dinasti Tran` | `Dinasti Trần` | Missing Vietnamese diacritics (L167 already preserves `Nguyễn`) |
| 536 | `le_dynasty_c` | `Dinasti Le` | `Dinasti Lê` | Missing Vietnamese diacritics (matching L167) |
| 538 | `seljuk_empire_c` | `kerajaan Seljuk` | `Kekaisaran Seljuk` | Lowercase start + `kerajaan` → `Kekaisaran` (Empire) |
| 540 | `lombard_c` | `Kerajaan Lombardia` | `Kerajaan Lombard` | Consistency with L172 (`Vandal`) and standard `Kerajaan Lombard` |

---

## Questions Before Applying Changes

- **ID-1:** **Apply all unambiguous factual, MT, footnote, and NWT name fixes?** (Sections 1–3 & 5: fixing `L6 CE` → `M`, restoring dropped Scripture refs/clauses on `L49`, `L66`, `L68–69`, fixing `Enosh` → `Enos`, `Shamgar` → `Samgar`, `Barak, Debora, Yael`, `Jobab` → `Yobab`, `Pekah` → `Pekah`, `daniel2_iron_c` → `Tungkai besi`, passive `dibaptis`, `Zaman para hakim`, `Basemat`, `Kesed`, `Ayub`, `Lot`, `Hazarmawet`, `Song Utara`, `Vandal`, `Perwalian Gonghe`, `Memerintah atas Israel`, NWT Genesis/Kings spellings, and `Orang ...` footnote consistency.)
- **ID-2:** **Era and circa standardization:** Should we standardize all era markers to period-less JW Indonesian **`SM`** / **`M`** (removing periods on `SM.`/`M.` across 23 rows and dropping the spurious `M.` on `ww1`/`ww2` L30–31), and standardize all circa markers (`c.`, `C.`, `sekitar.`, `sekitar`, `sekitar tahun`) to compact **`skt.`** (already used on L109) or full **`sekitar`**? Also convert `(v11, 12)`/`(v28)` in L88/L92 to **`(ayat ...)`** (matching L86) or compact **`(ay. ...)`**?
- **ID-3:** **JW Indonesian NWT phrasing preferences:** Adopt official `jw.org/id` wording for `Perjalanan Utusan Injil` (L35–38, replacing `Penginjilan`/`Misionaris`), `Kuasa Dunia Anglo-Amerika` (L90, L132, L455), `penutup sistem ini` (L96, Matthew 24:3), and `Harmagedon` (L139, L141) vs. keeping `Armagedon`?
- **ID-4:** **Exonyms & historical style choices:** Use **`Tiongkok`** on L520–521 (matching L160, L507 and official Indonesian usage), **`Kodeks`** consistently on L62/L71–72 (matching L73/L166/L171), and Vietnamese diacritics **`Dinasti Trần`** / **`Dinasti Lê`** on L535–536 (matching L167 `Nguyễn`)?
