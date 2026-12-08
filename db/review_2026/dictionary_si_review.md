# Audit & Proposed Fixes for `db/dictionary_si.csv` (Branch `6.12`)

## Applied Status (2026-12-02, branch `6.12`)

- **Status**: Applied all approved fixes to **`197` active rows** in `db/dictionary_si.csv` (column `text` only; header row, 33 `deprecated` rows, and all non-`text` columns preserved unchanged).
- **Confirmed Conventions Applied**:
  - **All unambiguous fixes**: Restored `event_division_kingdom` (L43), `ottoman_empire_c` (L526), `Barak` with Deborah & Jael (L208), `pdf_subject` (L4), `holy_roman_empire_c` (L144), 10 missing-era rows, duplicated `ශුද්ධ` removal + 2013 NWT title on `new_world_translation2` (L69), 24 Google Translate blunders (`Job`, `Lot`, `Ehud`, `Ham`, `Dumah_Massa`, `Omri`, `southern-song_c`/`northern-song_c`, `vandals_c`, `69weeks`, `jesus_service`, `daniel2_5`, `lachish_letters`/`reliefs`, etc.), untranslated English/Latin items, `-ite` demonyms (L319–L327), footnotes & ZWSP removal (`Edom_fn` L356, `Ishmael_fn` L367), and missing `U+200D` ZWJ Sinhala conjuncts (L23, L146, L174, L238, L442, L525, L532).
  - **SI-1 (Era, Circa & Verse Markers)**: Standardized all era markers (including `BCE` L5 `ක්‍රි.පූ.`, `CE` L6 `ක්‍රි.ව.`, `event_exodus` L42, `63BCE` L461, and all broken `ක්රි.` / `ක් රි.` / `BC` / `CE` / `B.C.E` / `C.E.`) to JW Sinhala `ක්‍රි.පූ.` / `ක්‍රි.ව.`; standardized all mixed circa markers (`c.`, `c`, `සී.`, `ඇ.`, `ක්‍රි.`, omitted L130) to `පමණ`; localized `(v5)`/`(v10)`/etc. on L86, L88, L92 to `(5 පදය)` / `(11, 12 පද)` / etc.
  - **SI-2 (JW Sinhala NWT Names)**: Standardized all flagged biblical names (plus `wilderness` L20 `ඊශ්‍රායෙල්`, `jehoiada` L234 `යෙහෝයාදා`, `Ishmael` L262 `ඉෂ්මායෙල්`) to official JW Sinhala *New World Translation* spellings verified on `jw.org/si`, and applied the recommended NWT phrasing `බ්‍රිතාන්‍ය හා ඇමරිකානු ලෝක අධිරාජ්‍යයයි` on `Angloamerica2` (L132).
  - **SI-3 (Vietnamese Dynasty Labels)**: Transliterated `nguyen_dynasty_c` (L167 → `න්ගුයෙන්`), `le_dynasty_c` (L536 → `ලේ රාජවංශය`), and `revival_le_dynasty_c` (L537 → `ට්‍රින්හ් අධිපතීන් සහ න්ගුයෙන් අධිපතීන්`) into Sinhala script.
  - **SI-4 (Scholarly / Publication References)**: Transliterated `Sîn-lēqi-unninni` on `epic_gilgamesh` (L118 → `(සින්-ලේකි-උන්නින්නි)`) and kept `QfR 26/2, 25/11` on `peace_security` (L135) consistent with `(w20 මැයි)` on `king_north5` (L95).
- **Post-Write Verification**: Verified 573 LF-terminated lines, 15 columns per row, 0 changes to header / `deprecated` rows / non-`text` columns, 3/3 cuneiform parity (`gilgamesh`, `ur3`, `hammurabi`), `Barak` (L208) includes Deborah and Jael, and 0 accidental leftovers (no stray English, `c.`, `(v5)`, broken era markers, `\u200b` ZWSP, or missing-ZWJ conjuncts).

## Summary of Findings

Out of **539 active translatable rows** in [dictionary_si.csv](../dictionary_si.csv) (plus 33 `deprecated` rows left untouched), only **29** are marked `checked=True` (`BCE`, `CE`, `year`, and 26 numeric date-span rows L471–L496) — and even two of those `checked=True` rows (`BCE` L5 and `CE` L6) have serious defects (`ක්රි.පූ.` missing a Sinhala ZWJ ligature and `සී.ඊ.` phoneticizing English "C.E." instead of `ක්‍රි.ව.`). Across the 539 active rows, **192 active rows** are flagged for critical missing-era/truncated entries, severe Google Translate blunders, untranslated English/Latin text, ZWSP characters in footnotes, inconsistent era/circa/verse markers, broken Sinhala conjuncts (missing `U+200D` ZWJ), and secular/English-phonetic biblical names differing from JW Sinhala *New World Translation* (*නව ලොව පරිවර්තනය*) terminology:

| Issue Category | Affected Active Rows | Examples |
|---|---:|---|
| **1. Critical factual, dropped-content, missing-era & template bugs** | 17 | `CE` (L6, `checked=True`): **`සී.ඊ.`** instead of **`ක්‍රි.ව.`**; `event_division_kingdom` (L43): **`997 ක්‍රි.පූ`** dropped *"Division of Israel"*; `Barak` (L208): **dropped Deborah & Jael**; `ottoman_empire_c` (L526): **`අධිරාජ්යයා`** ("Ottoman **Emperor**" instead of "Empire"); `new_world_translation2` (L69): duplicated **`ශුද්ධ ශුද්ධ`**; `pdf_subject` (L4): truncated; `holy_roman_empire_c` (L144): dropped *"known as"*; **10 rows** dropped `B.C.E.`/`C.E.` (`L45–47`, `L59`, `L73–74`, `L81`, `L124–125`, `L158`) |
| **2. Severe Google Translate blunders** | 24 | `Job` (L226): **`රැකියා`** ("employment/jobs"); `Lot` (L244): **`ගොඩක්`** ("a lot/many"); `Ehud` (L206): **`එහෙව්`** ("such"); `Ham` (L315): **`හැම්`** (pork); `Dumah_Massa` (L300): **`මැස්සා`** ("fly" insect → `මස්සා`); `Omri` (L396): **`තනිකම`** ("loneliness" → `තනිව`); `southern-song_c`/`northern-song_c` (L509–510): **`දක්ෂිණ ගීතය`/`උතුරු ගීතය`** ("Southern/Northern Song [music]" → `සොං`); `vandals_c` (L539): **`විනාශ කරන්නන්`** ("destroyers" → `වැන්ඩල්වරු`); `69weeks` (L15): active **`බව්තීස්ම කළේ`** ("Jesus baptized [someone]"); `jesus_service` (L25): **`ක්‍රියාත්මක කරන ලද`** ("implemented" → "executed"); `daniel2_5` (L449): **`යුදෙව්වන්ගෙන්`** ("**from** the Jews to Jerusalem"); `lachish_letters`/`reliefs` (L114–115): `අක්ෂර` ("alphabet") / `සහන` ("disaster relief"); `timespan_judges2` (L22): `විනිසුරුවරුන්ගේ` ("courtroom judges"); `affliction`/`affliction1` (L83, L101): `ආන්දෝලනයක්`/`අපයෝජනය`; `Angloamerica2` (L132): `ඇන්ග්ලෝ-ඇමරිකානුව` (a person) |
| **3. Untranslated English/Latin, footnotes (`*_fn`) & demonyms** | 51 | Untranslated `Ziv` (L14), `Desiderius Erasmus`/`Rotterdam` (L53), `Septuagint LXX` (L64), `Xerxes I` (L85), `Angkor Wat` (L98), `Notre-Dame de Paris` (L99), `The Histories` (L106), `Gilgamesh and Aga` (L117), `Sîn-lēqi-unninni` (L118), `Wu Zhou` (L127), `Gonghe Regency` (L129), `Ur III dynasty` (L151), `Hammurabi` (L152), `Ibn Sina`/`Avicenna` (L155), `Xia`/`Zhou`/`Nguyễn`/`Lê`/`Trịnh` (L160, L167, L511, L516, L536–537), `Aleppo Codex` (L171), `Merovingian`/`Carolingian` (L173), `Oxyrhynchus Papyri` (L504), `Reu`/`Ammon`/`Maacah`/`Zepho`/`Tubal-cain`/`Naamah` (L196, L245, L276, L288, L378–379); raw English `-ite` demonyms (L319–327); **ZWSP `\u200b\u200b`** in `Edom_fn` (L356) & `Ishmael_fn` (L367); footnote demonyms & book names (`ජෝෂුවා` → `යෝෂුවා`, `විනිශ්චයකාරයෝ` → `විනිශ්චයකරුවෝ`, L349–369) |
| **4. Era markers, `c.` / `ඇ.` / `සී.`, verse markers & JW NWT alignment** | 93 | Broken/English era markers (`ක්රි.පූ.`, `ක් රි.පූ`, `ක්රි.ව.`, `BC`, `CE`, `B.C.E`, `C.E.`); mixed circa markers (`c.`, `c`, `සී.`, `ඇ.`, `ක්‍රි.`, dropped `c.` on L130); raw English `(v5)`/`(v10)`/`(21-24)`/`(v28)`/`(v30b)` on L86, L88, L92; **45 rows** with secular/English-phonetic biblical names vs. JW Sinhala NWT (`ආබ්‍රහම්`, `ඊසාක්`, `යෝසෙප්`, `දාවිත්`, `සලමොන්`, `යෝෂුවා`, `රූබෙන්`, `ඉසකාර්`, `සෙබ්‍යූලන්`, `නෆ්තලී`, `ගාද්`, `ආෂෙර්`, `දාන්`, `ඒසව්`, `බසෙමත්`, `මේදාන්`, `මිස්‍රයිම්`, `යෙහෝෂාපාත්`, `යෙරොබොවම්`, `යෙහෝවාහාස්`, `යෙහෝවාෂ්`, `යෙහෝයාකින්`, `යොෂියා`, `යෝනා`, `යෝවෙල්`, `හොෂෙයා`, `මීකා`, `යෙරෙමියා`, `හබක්කුක්`, `දානියෙල්`, `යෙරුසලම`) |
| **5. Script (missing ZWJ conjuncts) & typography** | 7 | Stray space in verse ref `6: 1` (L23); broken Sinhala conjuncts missing `U+200D` ZWJ: `සම්භාව්ය` (L146), `ෆ්රෑන්ක්` (L174), `ඊශ්රායෙල්` (L238), `ග්රීසිය` (L442), `අධිරාජ්යය` (L525), `රාජ්යය` (L532) |

*(Note: Structural checks confirmed 573 LF-terminated lines, 15 columns on every row, 0 NFD-decomposed characters, exact cuneiform parity on `gilgamesh` L117, `ur3` L151, and `hammurabi` L152, and intentional SOV template layout on `became_king` L50 = `' '` + `age_kings` L19 = `'වන වියේදී රජ විය'` which renders cleanly as `",  25 වන වියේදී රජ විය"` in `python/6000.py`.)*

---

## 1. Critical Factual, Dropped-Content, Missing-Era & Template Bugs

| Line | Key | English | Current `text` | Proposed Fix | Issue |
|---:|---|---|---|---|---|
| 4 | `pdf_subject` | Timeline of human history from 4000 B.C.E. to present | `මානව වර්ගයාගේ කාල සටහන` | `ක්‍රි.පූ. 4000 සිට වර්තමානය දක්වා මානව ඉතිහාසයේ කාලරේඛාව` | Truncated; **dropped `from 4000 B.C.E. to present`** |
| 6 | `CE` | C.E. | `සී.ඊ.` | `ක්‍රි.ව.` | `checked=True` bug! Phonetic English `"C.E."` instead of standard Sinhala **`ක්‍රි.ව.`** (affects all auto-generated CE dates) |
| 43 | `event_division_kingdom` | Division of Israel 997 B.C.E. | `997 ක්‍රි.පූ` | `ක්‍රි.පූ. 997 ඊශ්‍රායෙලය බෙදීම` | **Dropped `"Division of Israel"`** completely (+ missing period on `ක්‍රි.පූ.`) |
| 45 | `event_destruction_jerusalem1` | Destruction of Jerusalem 607 B.C.E. by Babylon, 390 years after the division of the kingdom (Ezekiel 4:5) | `607 යෙරුසලම විනාශ කිරීම. බබිලෝනිය විසින්, රාජ්‍යය බෙදීමෙන් වසර 390කට පසුව (එසකියෙල් 4:5)` | `ක්‍රි.පූ. 607 බැබිලෝනිය විසින් යෙරුසලම විනාශ කිරීම, රාජ්‍යය බෙදීමෙන් වසර 390කට පසුව (එසකියෙල් 4:5)` | **Dropped `ක්‍රි.පූ.`** + stray period after `කිරීම.` |
| 46 | `event_temple_rebuilt` | Temple in Jerusalem rebuilt 515 B.C.E. | `515 යෙරුසලමේ දේවමාළිගාව නැවත ගොඩනඟා ඇත.` | `ක්‍රි.පූ. 515 යෙරුසලමේ දේවමාළිගාව නැවත ගොඩනඟන ලදී` | **Dropped `ක්‍රි.පූ.`** |
| 47 | `event_jerusalem_rebuilt` | Jerusalem wall rebuilt 455 B.C.E. | `455 යෙරුසලමේ තාප්පය නැවත ගොඩනඟා ඇත.` | `ක්‍රි.පූ. 455 යෙරුසලමේ පවුර නැවත ගොඩනඟන ලදී` | **Dropped `ක්‍රි.පූ.`** |
| 59 | `cornelius` | Cornelius baptized at the end of 70 weeks (Daniel 9:24) in 36 C.E. | `36 සති 70 අවසානයේදී කොර්නේලියස් බව්තීස්ම විය (දානියෙල් 9:24).` | `ක්‍රි.ව. 36දී සති 70 අවසානයේදී කොර්නේලියස් බව්තීස්ම විය (දානියෙල් 9:24)` | **Dropped `ක්‍රි.ව.`** (bare `36` looks like "36 weeks"!) |
| 69 | `new_world_translation2` | Revised “New World Translation of the Holy Scriptures” released at annual meeting 2013, optimized to be used digitally and online | `සංශෝධිත “ශුද්ධ ශුද්ධ ලියවිල්ලේ නව ලෝක පරිවර්තනය” 2013 වාර්ෂික රැස්වීමේදී නිකුත් කරන ලද, ඩිජිටල් සහ මාර්ගගතව භාවිතා කිරීමට ප්‍රශස්ත කර ඇත` | `සංශෝධිත “ශුද්ධ බයිබලය - නව ලොව පරිවර්තනය” 2013 වාර්ෂික රැස්වීමේදී නිකුත් කරන ලදී, ඩිජිටල් සහ මාර්ගගතව භාවිත කිරීමට ප්‍රශස්ත කර ඇත` | **Duplicated token `ශුද්ධ ශුද්ධ`**; JW Sinhala 2013 NWT title is `ශුද්ධ බයිබලය - නව ලොව පරිවර්තනය` |
| 73 | `leningrad_codex` | Leningrad Codex written in Cairo 1008 C.E. | `1008 කයිරෝ හි ලියා ඇති ලෙනින්ග්‍රෑඩ් කෝඩෙක්ස්` | `ක්‍රි.ව. 1008 කයිරෝහිදී ලියන ලද ලෙනින්ග්‍රෑඩ් කෝඩෙක්ස්` | **Dropped `ක්‍රි.ව.`** |
| 74 | `john` | John writes “Revelation” while exiled on Patmos 96-98 C.E. | `96-98 පැට්මොස්හි පිටුවහල්ව සිටියදී ජෝන් “එළිදරව්ව” ලියයි.` | `ක්‍රි.ව. 96-98 පැට්මොස් දූපතේ පිටුවහල්ව සිටියදී යොහන් “එළිදරව්” පොත ලියයි` | **Dropped `ක්‍රි.ව.`**; `ජෝන්` → NWT `යොහන්`; book name is `එළිදරව්` |
| 81 | `10plagues` | 1513 B.C.E. Egypt receives 10 plagues | `1513 ඊජිප්තුවට වසංගත 10ක් ලැබිණි` | `ක්‍රි.පූ. 1513 ඊජිප්තුවට පීඩා 10 පැමිණියේය` | **Dropped `ක්‍රි.පූ.`**; NWT uses `පීඩා 10` (10 plagues) rather than `වසංගත` (epidemics) |
| 124 | `three-kingdoms` | Three kingdoms 220-280 C.E. | `220-280 රාජධානි තුනක්` | `රාජධානි තුන ක්‍රි.ව. 220-280` | **Dropped `ක්‍රි.ව.`** (also `තුනක්` "some three kingdoms" → `තුන`) |
| 125 | `sixteen-kingdoms` | Sixteen kingdoms 304-439 C.E. | `304-439 රාජධානි දහසය` | `රාජධානි දහසය ක්‍රි.ව. 304-439` | **Dropped `ක්‍රි.ව.`** |
| 144 | `holy_roman_empire_c` | Holy Roman Empire – known as Holy Roman Empire of the German Nation after 1512 | `ශුද්ධ රෝම අධිරාජ්‍යය - 1512 න් පසු ජර්මානු ජාතියේ ශුද්ධ රෝම අධිරාජ්‍යය` | `ශුද්ධ රෝම අධිරාජ්‍යය – 1512න් පසු ජර්මානු ජාතියේ ශුද්ධ රෝම අධිරාජ්‍යය ලෙස හැඳින්විණි` | **Dropped `known as`** (`ලෙස හැඳින්විණි`) |
| 158 | `maya_calendar` | Calculated beginning of Maya calendar August 11, 3114 B.C.E. | `3114 අගෝස්තු 11 මායා දින දර්ශනයේ ආරම්භය ගණනය කරන ලදී.` | `මායා දින දර්ශනයේ ආරම්භය ක්‍රි.පූ. 3114 අගෝස්තු 11 ලෙස ගණනය කර ඇත` | **Dropped `ක්‍රි.පූ.`** |
| 208 | `Barak` | Barak, Deborah, Jael | `බාරාක්` | `බාරාක්, දෙබොරා, යායෙල්` | **Dropped Deborah and Jael** (verified NWT spellings on `jw.org/si`) |
| 526 | `ottoman_empire_c` | Ottoman Empire | `ඔටෝමන් අධිරාජ්යයා` | `ඔටෝමන් අධිරාජ්‍යය` | **`අධිරාජ්යයා`** = **"Ottoman Emperor"** instead of **`අධිරාජ්‍යය`** ("Empire") + missing ZWJ |

---

## 2. Severe Google Translate Blunders

| Line | Key | English | Current `text` | Proposed Fix | Issue |
|---:|---|---|---|---|---|
| 3 | `pdf_title` | 6,000 Years of Human History — A Timeline | `වසර 6000ක මානව ඉතිහාසය දර්ශනය විය` | `මානව ඉතිහාසයේ වසර 6,000ක් — කාලරේඛාවක්` | `දර්ශනය විය` = "appeared / was visualized" (outdated source) instead of "A Timeline" |
| 15 | `69weeks` | Jesus baptized autumn 29 C.E. | `යේසුස් බව්තීස්ම කළේ ක්‍රිස්තු වර්ෂ 29 සරත් සමයයි.` | `ක්‍රි.ව. 29 සරත් සෘතුවේදී යේසුස් බව්තීස්ම විය` | **Active voice `බව්තීස්ම කළේ`** = "Jesus baptized [someone]" instead of passive `බව්තීස්ම විය` |
| 22 | `timespan_judges2` | Time of the judges | `විනිසුරුවරුන්ගේ කාලය` | `විනිශ්චයකරුවන්ගේ කාලය` *(or `විනිශ්චයකාරයන්ගේ කාලය`)* | `විනිසුරුවරුන්` = modern courtroom judges/referees; `jw.org/si` uses `විනිශ්චයකාරයන්ගේ කාලය` / `විනිශ්චයකරුවන්ගේ කාලය` |
| 25 | `jesus_service` | 3.5 years of Jesus’ service, executed Nisan 14, 33 C.E. | `ක්‍රිස්තු වර්ෂ 33, නීසාන් 14 වැනිදා ක්‍රියාත්මක කරන ලද යේසුස්ගේ වසර 3.5ක සේවය.` | `යේසුස්ගේ වසර 3.5ක සේවය, ක්‍රි.ව. 33 නීසාන් 14 වැනිදා මරණයට පත් කරන ලදී` | **`ක්‍රියාත්මක කරන ලද`** = "implemented / carried out" ("Jesus's service was implemented") instead of "executed" |
| 58 | `ransom` | Middle of week “sacrifice to cease” Daniel 9:27 | `සතියේ මැද “නැවතීමට පූජාව” දානියෙල් 9:27` | `සතියේ මැදදී “පූජාව නැවැත්වීම” (දානියෙල් 9:27)` | `නැවතීමට පූජාව` = "a sacrifice in order to stop" (inverted syntax) |
| 82 | `joseph_sold` | Joseph sold as a slave at the age of 17 – Gen 37:2 | `ජෝසප් වයස අවුරුදු 17 දී වහලෙකු ලෙස විකුණුවා - උත්පත්ති 37: 2` | `යෝසෙප් වයස අවුරුදු 17දී වහලෙකු ලෙස විකුණනු ලැබීය – උත්පත්ති 37:2` | Active **`විකුණුවා`** = "Joseph sold [someone]" instead of passive `විකුණනු ලැබීය`; `ජෝසප්` → `යෝසෙප්`; stray space `37: 2` |
| 83 | `affliction` | 400-year affliction (Acts 7:6) – Ishmael 1913 B.C.E. | `අවුරුදු 400 ආන්දෝලනයක් (ක්‍රියා 7:6) - ඉෂ්මායෙල් 1913 ක්‍රි.පූ.` | `වසර 400ක පීඩාව (ක්‍රියා 7:6) – ඉෂ්මායෙල් ක්‍රි.පූ. 1913` | **`ආන්දෝලනයක්`** = "a commotion/agitation"; `jw.org/si` uses **`පීඩාව`** (`වසර 400ක පීඩාව`) |
| 86 | `king_north` | Seleucus I Nicator (v5) Syria to Antiochus III (v10) and Seleucus IV (v18, 19) down to Octavian (v20) and Tiberius (v21-24) | `සෙලියුකස් I නිකේටර් (v5) සිරියාව III වන ඇන්ටියෝකස් (v10) සහ IV වන සෙලියුකස් (v18, 19) සිට ඔක්ටේවියන් (v20) සහ ටයිබීරියස් (21-24) දක්වා පහළට` | `සෙලියුකස් I නිකේටර් (5 පදය), සිරියාවේ සිට III වන ඇන්ටියෝකස් (10 පදය) සහ IV වන සෙලියුකස් (18, 19 පද) හරහා ඔක්ටේවියන් (20 පදය) සහ ටයිබීරියස් (21-24 පද) දක්වා` | Literal `පහළට` ("downward"); disconnected `සිරියාව`; raw `(v5)`/`(v10)`/`(v18, 19)`/`(v20)`; dropped `v` in `(21-24)` |
| 88 | `king_south` | Ptolemy I, II, III, IV (v11, 12), V (v15, 16) to the Battle of Actium 31 B.C.E. | `ටොලමි I, II, III, IV (v11, 12), V (v15, 16) සටනට Actium 31 B.C.E.` | `ටොලමි I, II, III, IV (11, 12 පද), V (15, 16 පද) ක්‍රි.පූ. 31 ඇක්ටියම් සටන දක්වා` | Broken `සටනට Actium` ("to the battle Actium"); untranslated `Actium` & `B.C.E.`; raw `(v11, 12)`/`(v15, 16)` |
| 101 | `affliction1` | 400-year affliction | `වසර 400 ක අපයෝජනය` | `වසර 400ක පීඩාව` | **`අපයෝජනය`** = "abuse/exploitation" instead of NWT **`පීඩාව`** |
| 114 | `lachish_letters` | Lachish letters c. 590 B.C.E. | `ලචිෂ් අක්ෂර c. 590 ක් රි.පූ.` | `ලාකිෂ් ලිපි ක්‍රි.පූ. 590 පමණ` | **`අක්ෂර`** = "alphabet characters" instead of `ලිපි` ("correspondence"); NWT `ලාකිෂ්`; `c.`; broken space `ක් රි.පූ.` |
| 115 | `lachish_reliefs` | Lachish reliefs c. 681 B.C.E. | `ලචිෂ් සහන c. 681 ක් රි.පූ.` | `ලාකිෂ් කැටයම් ක්‍රි.පූ. 681 පමණ` | **`සහන`** = "disaster relief / concessions" instead of `කැටයම්` ("bas-reliefs"); NWT `ලාකිෂ්`; `c.`; broken space `ක් රි.පූ.` |
| 132 | `Angloamerica2` | The Anglo-American World Power is symbolized by the feet of iron mixed with clay in the prophecy in Daniel 2:33, 41-43 | `ඩැනියෙල් 2:33, 41-43 හි අනාවැකියේ ඇන්ග්ලෝ-ඇමරිකානුව සංකේතවත් කරන්නේ මැටි සමඟ යකඩ මිශ්‍ර පාදවලින්` | `දානියෙල් 2:33, 41-43 අනාවැකියේ යකඩ හා මැටි මිශ්‍ර පාදවලින් සංකේතවත් වන්නේ බ්‍රිතාන්‍ය හා ඇමරිකානු ලෝක අධිරාජ්‍යයයි` *(or `ඇන්ග්ලෝ-ඇමරිකානු ලෝක බලය`)* | **`ඇන්ග්ලෝ-ඇමරිකානුව`** = an individual Anglo-American person (dropped "World Power"); `ඩැනියෙල්` → `දානියෙල්` |
| 142 | `world_population` | World population in billions in the last 2000 years | `පසුගිය වසර 2000 තුළ ලෝක ජනගහනය බිලියන ගණනකි` | `පසුගිය වසර 2000 තුළ ලෝක ජනගහනය (බිලියනවලින්)` | `බිලියන ගණනකි` = "is billions" (predicative statement) instead of "in billions" |
| 206 | `Ehud` | Ehud | `එහෙව්` | `ඒහුද්` | **`එහෙව්`** = Sinhala word meaning "such"; `jw.org/si` uses **`ඒහුද්`** |
| 226 | `Job` | Job | `රැකියා` | `යෝබ්` | **`රැකියා`** = "jobs/employment" instead of biblical **`යෝබ්`** |
| 244 | `Lot` | Lot | `ගොඩක්` | `ලොත්` | **`ගොඩක්`** = "a lot / many" instead of biblical **`ලොත්`** |
| 300 | `Dumah_Massa` | Dumah, Massa | `ඩූමා, මැස්සා` | `දූමා, මස්සා` | **`මැස්සා`** = "housefly" (insect); NWT Genesis 25:14 uses **`දූමා, මස්සා`** |
| 315 | `Ham` | Ham | `හැම්` | `හාම්` | **`හැම්`** = cured pork ("ham"); NWT uses **`හාම්`** |
| 396 | `Omri` | Omri (alone) | `ඔම්රි (තනිකම)` | `ඔම්රි (තනිව)` | **`තනිකම`** = "loneliness/solitude" instead of `තනිව` ("alone") |
| 449 | `daniel2_5` | of Jews to Jerusalem | `යුදෙව්වන්ගෙන් ජෙරුසලමට` | `යුදෙව්වන් යෙරුසලමට` | **`යුදෙව්වන්ගෙන්`** = "**from** the Jews to Jerusalem" (inverted ablative case!); `ජෙරුසලම` → `යෙරුසලම` |
| 509 | `southern-song_c` | Southern Song | `දක්ෂිණ ගීතය` | `දකුණු සොං` | **`ගීතය`** = "song (music)" instead of **`සොං`** (Song dynasty) |
| 510 | `northern-song_c` | Northern Song | `උතුරු ගීතය` | `උතුරු සොං` | **`ගීතය`** = "song (music)" instead of **`සොං`** (Song dynasty) |
| 539 | `vandals_c` | Vandals | `විනාශ කරන්නන්` | `වැන්ඩල්වරු` | **`විනාශ කරන්නන්`** = "destroyers / modern vandals" instead of the Germanic tribe **`වැන්ඩල්වරු`** |

---

## 3. Untranslated English/Latin, Footnotes (`*_fn`) & Demonym/Proper-Name Gaps

### A. Standalone Prose, Box Labels & Genealogy Names

| Line | Key | English | Current `text` | Proposed Fix | Issue |
|---:|---|---|---|---|---|
| 14 | `temple1` | Nisan 1513 B.C.E. to Ziv 1034 B.C.E. | `නීසාන් ක්‍රි.පූ. 1513 Ziv 1034 දක්වා ක්‍රි.පූ.` | `ක්‍රි.පූ. 1513 නීසාන් සිට ක්‍රි.පූ. 1034 ෂීව් දක්වා` | Untranslated **`Ziv`** (NWT 1 Kings 6:1 uses `ෂීව්`) + awkward era placement |
| 53 | `erasmus` | Greek text of Christian Greek Scriptures published by Desiderius Erasmus of Rotterdam 1516 | `1516 Rotterdam හි Desiderius Erasmus විසින් ප්‍රකාශයට පත් කරන ලද ක්‍රිස්තියානි ග්‍රීක ශුද්ධ ලියවිලිවල ග්‍රීක පාඨය` | `1516දී රොටර්ඩෑම්හි ඩෙසිඩේරියස් ඉරැස්මස් විසින් ප්‍රකාශයට පත් කරන ලද ක්‍රිස්තියානි ග්‍රීක ශුද්ධ ලියවිලිවල ග්‍රීක පාඨය` | Untranslated **`Rotterdam`** and **`Desiderius Erasmus`** |
| 64 | `septuagint` | Septuagint LXX translated | `Septuagint LXX පරිවර්තනය කර ඇත` | `සෙප්ටුවාජින්ට් (LXX) පරිවර්තනය කෙරිණි` | Untranslated **`Septuagint`** |
| 85 | `persia` | Cyrus the Great, Cambyses II, Darius I 490 B.C.E., Xerxes I 480 B.C.E. (husband of Esther, Daniel 11:2) | `මහා සයිරස්, දෙවන කැම්බිසෙස්, දාරියස් I ක්‍රි.පූ. 490, Xerxes I ක්‍රි.පූ. 480 (එස්තර්ගේ ස්වාමිපුරුෂයා, දානියෙල් 11:2)` | `මහා සයිරස්, දෙවන කැම්බිසෙස්, දාරියස් I (ක්‍රි.පූ. 490), සර්ක්සස් I (ක්‍රි.පූ. 480, එස්තර්ගේ ස්වාමිපුරුෂයා, දානියෙල් 11:2)` | Untranslated **`Xerxes I`** + broken `ක්රි.පූ.` |
| 98 | `suryavarman2` | King Suryavarman II builds Angkor Wat 1113-1150 | `දෙවන සූර්යවර්මන් රජු Angkor Wat 1113-1150 ගොඩනඟයි` | `දෙවන සූර්යවර්මන් රජු 1113-1150දී ඇන්කෝර් වට් ගොඩනඟයි` | Untranslated **`Angkor Wat`** |
| 99 | `notre-dame` | Notre-Dame de Paris built 1163-1260 | `Notre-Dame de Paris 1163-1260 ඉදි කරන ලදී` | `පැරිසියේ නොට්‍රඩෑම් දෙව්මැදුර 1163-1260දී ඉදි කරන ලදී` | Untranslated **`Notre-Dame de Paris`** |
| 106 | `Herodotus` | Herodotus c. 484–425 B.C.E., writes The Histories | `හෙරෝඩෝටස් සී. 484 - ඇ. 425 BC, The Histories ලියයි` | `හෙරෝඩෝටස් ක්‍රි.පූ. 484–425 පමණ, 'ද හිස්ටරීස්' ලියයි` | Untranslated **`The Histories`** + `BC` + mixed `සී.`/`ඇ.` |
| 117 | `gilgamesh` | Gilgamesh and Aga 𒇽𒆥𒄄𒀀𒀝𒂵 | `Gilgamesh and Aga 𒇽𒆥𒄄𒀀𒀝𒂵` | `ගිල්ගමේෂ් සහ අගා 𒇽𒆥𒄄𒀀𒀝𒂵` | Untranslated English **`Gilgamesh and Aga`** (preserve cuneiform) |
| 118 | `epic_gilgamesh` | Epic of Gilgamesh (Sîn-lēqi-unninni) | `ගිල්ගමේෂ්ගේ වීර කාව්‍යය (Sîn-lēqi-unninni)` | `ගිල්ගමේෂ්ගේ වීර කාව්‍යය (සින්-ලේකි-උන්නින්නි)` *(or keep Latin in parentheses — see SI-4)* | Untranslated Akkadian name **`Sîn-lēqi-unninni`** |
| 127 | `wu-zhou` | 690-705 Wu Zhou | `690-705 Wu Zhou` | `690-705 වූ ෂෝ` | Untranslated **`Wu Zhou`** |
| 129 | `gonghe` | Gonghe Regency 841-828 B.C.E. | `Gonghe Regency 841-828 BC` | `ගොංහේ රීජන්සි ක්‍රි.පූ. 841-828` | Untranslated **`Gonghe Regency`** and **`BC`** |
| 151 | `ur3` | Ur III Dynasty 𒋀𒀕𒆠 | `Ur III dynasty 𒋀𒀕𒆠` | `තෙවන උර් රාජවංශය 𒋀𒀕𒆠` | Untranslated **`Ur III dynasty`** (preserve cuneiform) |
| 152 | `hammurabi` | Hammurabi 𒄩𒄠𒈬𒊏𒁉 | `Hammurabi 𒄩𒄠𒈬𒊏𒁉` | `හම්මුරාබි 𒄩𒄠𒈬𒊏𒁉` | Untranslated **`Hammurabi`** (preserve cuneiform) |
| 155 | `Ibn-Sina` | Ibn Sina or Avicenna | `Ibn Sina හෝ Avicenna` | `ඉබ්න් සීනා හෙවත් ඇවිසෙනා` | Untranslated **`Ibn Sina`** and **`Avicenna`** |
| 160 | `xia-dynasty2_c` | Xia dynasty in China | `චීනයේ Xia රාජවංශය` | `චීනයේ ෂියා රාජවංශය` | Untranslated **`Xia`** |
| 167 | `nguyen_dynasty_c` | Nguyễn | `Nguyễn` | `න්ගුයෙන්` | Untranslated Vietnamese **`Nguyễn`** (box label — see SI-3) |
| 171 | `aleppo_codex` | Aleppo Codex c. 920 | `Aleppo Codex c. 920` | `ඇලෙප්පෝ කෝඩෙක්ස් 920 පමණ` | Untranslated **`Aleppo Codex`** and **`c.`** |
| 173 | `francia` | c. 481/509 – 843, Merovingian until 751, then Carolingian | `c. 481/509 - 843, 751 දක්වා Merovingian, පසුව Carolingian` | `481/509 – 843 පමණ, 751 දක්වා මෙරොවින්ජියන්, පසුව කැරොලින්ජියන්` | Untranslated **`c.`**, **`Merovingian`**, **`Carolingian`** |
| 196 | `Reu` | Reu | `Reu` | `රෙයු` | Untranslated English (verified `රෙයු` on `jw.org/si`) |
| 245 | `Ammon` | Ben-ammi (Ammon) | `බෙන්-අම්මි (Ammon)` | `බෙන්-අම්මි (අම්මොන්)` | Untranslated **`(Ammon)`** |
| 276 | `Maacah` | Maacah | `Maacah` | `මයකා` | Untranslated English (verified `මයකා` on `jw.org/si`) |
| 288 | `Zepho` | Zepho | `Zepho` | `ෂෙපෝ` | Untranslated English (verified `ෂෙපෝ` on `jw.org/si` Gen 36:11) |
| 378 | `Tubal-cain` | Tubal-cain | `Tubal-cain` | `තූබල්-කායින්` | Untranslated English (verified `තූබල්-කායින්` on `jw.org/si` Gen 4:22) |
| 379 | `Naamah` | Naamah | `Naamah` | `නයමා` *(or `නාමා`)* | Untranslated English (`jw.org/si` uses `නයමා` in Gen 4:22) |
| 504 | `oxyrhynchus` | Oxyrhynchus Papyri | `Oxyrhynchus Papyri` | `ඔක්සිරින්කස් පැපිරස්` | Untranslated **`Oxyrhynchus Papyri`** |
| 511 | `western-xia_c` | Western Xia | `බටහිර Xia` | `බටහිර ෂියා` | Untranslated **`Xia`** (matches L160) |
| 516 | `western-zhou_c` | Western Zhou | `බටහිර Zhou` | `බටහිර ෂෝ` | Untranslated **`Zhou`** (matches L517 `නැගෙනහිර ෂෝ`) |
| 536 | `le_dynasty_c` | Lê dynasty | `Lê රාජවංශය` | `ලේ රාජවංශය` | Untranslated Vietnamese **`Lê`** (see SI-3) |
| 537 | `revival_le_dynasty_c` | Trịnh lords and Nguyễn lords | `Trịnh අධිපතීන් සහ Nguyễn අධිපතීන්` | `ට්‍රින්හ් අධිපතීන් සහ න්ගුයෙන් අධිපතීන්` | Untranslated **`Trịnh`** and **`Nguyễn`** (see SI-3) |

### B. Raw English `-ite` Demonyms (L319–L327)

Nine Canaanite tribal names in L319–L327 are either left completely in English or mechanically transliterated with English `-ite` (`-යිට්`/`-ට්`) instead of Sinhala `-වරු` (`jw.org/si` uses `හිවීවරු`, `ගිර්ගාෂිවරු`, `ජෙබුසිවරු`, `හිත්තීවරු`, `අර්වද්වරු`):

| Line | Key | English | Current `text` | Proposed Fix | Issue |
|---:|---|---|---|---|---|
| 319 | `Jebusite` | Jebusite | `ජෙබුසයිට්` | `ජෙබුසිවරු` *(or `යෙබූසිවරු`)* | English `-ite` suffix (`-සයිට්`) |
| 320 | `Amorite` | Amorite | `අමෝරයිට්` | `අමෝරියවරු` *(matching L368 `අමෝරිවරු`)* | English `-ite` suffix |
| 321 | `Girgashite` | Girgashite | `Girgashite` | `ගිර්ගාෂිවරු` | Untranslated English |
| 322 | `Hivite` | Hivite | `Hivite` | `හිවීවරු` | Untranslated English |
| 323 | `Arkite` | Arkite | `ආර්කයිට්` | `අර්කිවරු` | English `-ite` suffix |
| 324 | `Sinite` | Sinite | `සයිනයිට්` | `සීනිවරු` | English `-ite` suffix |
| 325 | `Arvadite` | Arvadite | `Arvadite` | `අර්වද්වරු` | Untranslated English |
| 326 | `Zemarite` | Zemarite | `සෙමරයිට්` | `ශෙමාරිවරු` | English `-ite` suffix |
| 327 | `Hamathite` | Hamathite | `හමාතීට්` | `හමාතිවරු` | English `-ite` suffix |

### C. Footnotes Cluster (L349–L369)

Two footnotes contain **zero-width spaces (`\u200b\u200b`)**, several use raw English `-ite`/`-ian` suffixes (`එලමයිට්`, `කුෂයිට්`, `හිත්තයිට්`, `හිවීට්ස්`, `ඇරමියන්`, `ලිඩියන්`), and four use non-NWT Bible book names (`ජෝෂුවා` instead of **`යෝෂුවා`**, `විනිශ්චයකාරයෝ` instead of **`විනිශ්චයකරුවෝ`**):

| Line | Key | Current `text` | Proposed Fix | Issues |
|---:|---|---|---|---|
| 349 | `Ham_fn` | `1) ඊජිප්තුවරුන්: ගීතාවලිය 105:23` | `1) ඊජිප්තුවරු: ගීතාවලිය 105:23` | Nominative plural `-වරු` consistency with L356/367/368 |
| 350 | `Canaan_fn` | `2) කානානිවරුන්: ජෝෂුවා 13:3` | `2) කානානිවරු: යෝෂුවා 13:3` | Non-NWT `ජෝෂුවා` → **`යෝෂුවා`** |
| 351 | `Aram_fn` | `3) ඇරමියන්: හොෂෙයා 12:12` | `3) අරමියවරු: හොෂෙයා 12:12` | English `-ian` transliteration `ඇරමියන්` |
| 352 | `Elam_fn` | `4) එලමයිට්: එස්රා 4:9` | `4) ඒලාම්වරු: එස්රා 4:9` | English `-ite` transliteration `එලමයිට්` |
| 355 | `Cush_fn` | `7) ඉතියෝපියානු [කුෂයිට්]: 2 රාජාවලිය 19:9` | `7) ඉතියෝපියානුවෝ [කූෂ්වරු]: 2 රාජාවලිය 19:9` | Singular adjective `ඉතියෝපියානු` + English `-ite` `කුෂයිට්` |
| 356 | `Edom_fn` | `8) ඒදොම්වරු: \u200b\u200bගණන් කථාව 20:14-17` | `8) ඒදොම්වරු: ගණන් කථාව 20:14-17` | **2 invisible ZWSP (`U+200B`)** before `ගණන්` |
| 358 | `Ammon_fn` | `10) අම්මොන්වරුන්: ජෝෂුවා 12:2` | `10) අම්මොන්වරු: යෝෂුවා 12:2` | Non-NWT `ජෝෂුවා` → **`යෝෂුවා`** |
| 363 | `Heth_fn` | `15) හිත්තයිට්: උත්පත්ති 15:20` | `15) හිත්තීවරු: උත්පත්ති 15:20` | English `-ite` transliteration `හිත්තයිට්` |
| 364 | `Jebusite_fn` | `16) ජෙබුසයිට්: ජෝෂුවා 15:63` | `16) ජෙබුසිවරු: යෝෂුවා 15:63` | English `-ite` `ජෙබුසයිට්` + `ජෝෂුවා` → **`යෝෂුවා`** |
| 366 | `Lud_fn` | `17) ලිඩියන්: 1 ලේකම් 1:17` | `17) ලිදියවරු: 1 ලේකම් 1:17` | English `-ian` transliteration `ලිඩියන්` |
| 367 | `Ishmael_fn` | `18) ඉෂ්මායෙල්වරු: \u200b\u200bඋත්පත්ති 37:27` | `18) ඉෂ්මායෙල්වරු: උත්පත්ති 37:27` | **2 invisible ZWSP (`U+200B`)** before `උත්පත්ති` |
| 368 | `Amorite_fn` | `19) අමෝරිවරු: විනිශ්චයකාරයෝ 6:10` | `19) අමෝරිවරු: විනිශ්චයකරුවෝ 6:10` | NWT Sinhala book title is **`විනිශ්චයකරුවෝ`** |
| 369 | `Hivite_fn` | `20) හිවීට්ස් [ගිබියොන්]: ජෝෂුවා 9:3, 7` | `20) හිවීවරු [ගිබියොන්]: යෝෂුවා 9:3, 7` | English `-ites` `හිවීට්ස්` + `ජෝෂුවා` → **`යෝෂුවා`** |

*(Note: L353 `Asshur_fn`, L354 `Casluh_fn`, L357 `Moab_fn`, L359 `Midian_fn`, L360 `Amalek_fn`, L361 `Teman_fn`, L362 `Sidon_fn` are structurally valid, using `-වරුන්:` and NWT book names.)*

---

## 4. Era Markers, Circa (`c.` / `ඇ.` / `සී.`), Verse Markers & JW Sinhala NWT Consistency

### A. Era Markers (`ක්‍රි.පූ.` / `ක්‍රි.ව.`)

JW Sinhala (`jw.org/si`) consistently uses **`ක්‍රි.පූ.`** (B.C.E.) and **`ක්‍රි.ව.`** (C.E.), always with the Sinhala ZWJ conjunct `ක්\u200dරි` (`ක්‍රි`). Currently the CSV has widespread broken `ක්රි.` (missing `U+200D`), broken spaces `ක් රි.`, missing final periods (`ක්‍රි.පූ` / `ක්රි.ව`), and raw English `BC`/`CE`/`B.C.E`/`C.E.`:

- **Broken conjunct `ක්රි.පූ.` / `ක්රි.ව.` (missing `U+200D` ZWJ) or space `ක් රි.පූ`**:
  - `L5 BCE` (`checked=True`): `ක්රි.පූ.` → **`ක්‍රි.පූ.`**
  - `L30 ww1`: `1914-1918 ක්රි.ව.` → `1914-1918 ක්‍රි.ව.` *(or omit `ක්‍රි.ව.` to match English)*
  - `L80 moses_escape`: `1553 ක්රි.පූ.` → **`ක්‍රි.පූ. 1553`**
  - `L113 Cicero`: `106-43 ක්රි.පූ` → **`ක්‍රි.පූ. 106-43`**
  - `L122 qin-dynasty`: `ක්වින් 221-207 ක්රි.පූ` → **`ක්වින් ක්‍රි.පූ. 221-207`**
  - `L457–460` (`607BCE`, `539BCE`, `537BCE`, `331BCE`): `... ක්රි.පූ.` → **`ක්‍රි.පූ. ...`** (or `... ක්‍රි.පූ.`)
  - `L462–463` (`70CE`, `1914CE`): `... ක්රි.ව.` → **`ක්‍රි.ව. ...`**
  - `L466 eastern-zhou`: `770-256 ක් රි.පූ` → **`ක්‍රි.පූ. 770-256`** (space inside `ක් රි` + missing period!)
  - `L468–470` (`eastern-han`, `northern-dynasties`, `southern-dynasties`): `... ක්රි.ව` → **`ක්‍රි.ව. ...`**
- **Raw English `BC` / `CE` / `B.C.E.` / `C.E.`**:
  - `L31 ww2`: `1939-1945 C.E.` → `1939-1945` *(or `ක්‍රි.ව. 1939-1945`)*
  - `L48 event_destruction_jerusalem2`: `70 CE` → **`ක්‍රි.ව. 70`**
  - `L107 Aristotle`: `384 - 322 BC` → **`ක්‍රි.පූ. 384–322`**
  - `L123 western-han`: `207 BC - 9 CE` → **`ක්‍රි.පූ. 207 – ක්‍රි.ව. 9`**
  - `L162 joseph_jacob_reunited`: `1728 BC.` + `ජෝසප්` → **`ක්‍රි.පූ. 1728`** + NWT **`යෝසෙප්`**

### B. Circa (`c.` / `ඇ.` / `සී.`) & Verse (`(v5)`) Standardization

The file currently mixes **5 incompatible circa representations** — raw English `c.` / `c`, phonetic `සී.` ("c."), `ඇ.` (abbreviation of *ඇස්තමේන්තු* / *ආසන්න*), garbled `ක්‍රි.` (on `L40`–`L41`), and outright omission (`L130`):

- **Garbled `ක්‍රි.` for `c.`**:
  - `L40 rome1`: `පාවුල්ගේ පළමු සිරගත කිරීම රෝමයේ ක්‍රි. 59-61 ක්රි.ව.` → `රෝමයේ පාවුල්ගේ පළමු සිරගත කිරීම ක්‍රි.ව. 59-61 පමණ`
  - `L41 rome2`: `පාවුල්ගේ දෙවන සිරගත කිරීම රෝමයේ ක්‍රි. ක්‍රි.ව. 65, 2 තිමෝති ලිව්වා, පාවුල්ව මරලා දැම්මා` → `රෝමයේ පාවුල්ගේ දෙවන සිරගත කිරීම ක්‍රි.ව. 65 පමණ, 2 තිමෝති ලියන ලදී, පාවුල්ව මරා දමන ලදී` *(fixes garbled `ක්‍රි. ක්‍රි.ව.` and colloquial `ලිව්වා, මරලා දැම්මා`)*
- **Missing `ක්‍රි.ව.` / circa `c.` / mixed `ඇ.`/`සී.`/`c.`**:
  - `L35 missionary1`: `ඇ. 47-48` (missing `ක්‍රි.ව.`; `පෝල්` → `පාවුල්`; `ජෝන් මාක්` → `යොහන් මාක්`)
  - `L36 circumcision`: `c. 49 ක්රි.ව.`
  - `L37 missionary2`: `ඇ. 49-52` (missing `ක්‍රි.ව.`)
  - `L38 missionary3`: `ඇ. 52-56 ක්රි.ව.`
  - `L39 caesarea`: `ඇ. 56-58 ක්රි.ව.`
  - `L51 vulgate`: `c. 405 ක්රි.ව.`
  - `L75 buddha`: `c.563-c.483 B.C.E` (both raw `c.` and `B.C.E`)
  - `L76 buddha2`: `c. 480-400 ක්‍රි.පූ.`
  - `L77 mohammed`: `සී. 570-632 ක්රි.ව.`
  - `L78 confucius`: `c.551-c.479 B.C.E.`
  - `L108 Ptolemy`: `c 100 – c. 170 ක්රි.ව.`
  - `L109 Pythagoras`: `c. 570 - ඇ. 495 ක්රි.පූ`
  - `L110 Plato`: `සී. 427 - ඇ. 348 ක්රි.පූ`
  - `L111 Socrates`: `සී. 470 - ඇ. 399 ක්රි.පූ`
  - `L112 Josephus`: `සී. 37 - ඇ. 100 ක්රි.ව.`
  - `L116 mesha_stele`: `c. 840 ක්රි.පූ.`
  - `L120 shang-dynasty`: `c. 1600-1046 ක්රි.පූ`
  - `L121 western-zhou`: `c. 1046-771 ක්රි.පූ`
  - `L130 Ashoka`: `අශෝක (ක්‍රි.පූ. 304-232)` — **dropped `c.`** (`පමණ`)
  - `L148 Teotihuacan`: `c. 200 ක්රි.ව.`
  - `L159 xia-dynasty2`: `c. 2070 - ඇ. 1600 BC`
  - `L166 argenteus`: `කෝඩෙක්ස් ආර්ජන්ටියුස් c. 505`
- **Recommended**: Standardize all circa markers to natural Sinhala **`පමණ`** after the year/range (e.g., `ක්‍රි.පූ. 563–483 පමණ`, `ක්‍රි.ව. 405 පමණ`), or compact **`ආ.`** (*ආසන්න*) in tight timeline boxes (see **SI-1**).
- **Verse markers** (`L92 king_north2`, plus `L86`/`L88` in Sec 2): Replace raw English `(v28)`, `(v29)`, `(v30b)`, `(v31a)` with **`(28 පදය)`**, **`(29 පදය)`**, **`(30b පදය)`**, **`(31a පදය)`** (or compact `(ප. 28)`). *(Note: L95 `king_north5` `(w20 මැයි)` correctly avoided the "May 20" calendar trap!)*

### C. Secular/English-Phonetic Names vs. JW Sinhala NWT (`නව ලොව පරිවර්තනය`)

Verified on `jw.org/si`, **48 active rows** (45 additional rows beyond L74, L82, L83, L132, L162, L206, L208, L226, L244, L300, L315, L350/358/364/368/369, L449 already listed above) use secular/English-phonetic spellings instead of the official Sinhala NWT spellings:

| Lines | Key(s) | Current `text` | JW Sinhala NWT (`jw.org/si`) |
|---:|---|---|---|
| 94, 164, 165, 432 | `king_north4`, `king_north_light_c`, `daniel2_iron_c`, `Daniel` | `ඩැනියෙල්` | **`දානියෙල්`** (already used on L24, L29, L58–59, L84–85, L163, L435–439!) |
| 184 | `Kenan` | `කෙනන්` | **`කේනාන් (කයිනාන්)`** (also dropped `(Cainan)`) |
| 186 | `Jared` | `ජැරඩ්` | **`යෙරෙද්`** |
| 200 | `Abraham` | `ඒබ්‍රහම්` | **`ආබ්‍රහම්`** |
| 201 | `Isaac` | `අයිසැක්` | **`ඊසාක්`** |
| 203 | `Joseph` | `ජෝසප්` | **`යෝසෙප්`** |
| 219 | `David` | `ඩේවිඩ්` | **`දාවිත්`** |
| 220 | `Solomon` | `සොලමන්` | **`සලමොන්`** |
| 228 | `joshua2` | `ජෝෂුවා` | **`යෝෂුවා`** |
| 253 | `Reuben` | `රූබන්` | **`රූබෙන්`** |
| 257 | `Issachar` | `ඉසාචාර්` | **`ඉසකාර්`** |
| 258 | `Zebulun` | `සෙබුලන්` | **`සෙබ්‍යූලන්`** |
| 260 | `Esau` | `එසවු/` | **`ඒසව්/`** |
| 264 | `Ephraim` | `සහ එෆ්රායිම්)` | **`සහ එප්‍රායිම්)`** |
| 266 | `Dan` | `ඩෑන්` | **`දාන්`** |
| 267 | `Naphtali` | `නැප්තලි` | **`නෆ්තලී`** |
| 268 | `Gad` | `ගාඩ්` | **`ගාද්`** |
| 269 | `Asher` | `අෂර්` | **`ආෂෙර්`** |
| 278 | `Basemath` | `බේස්මත්` | **`බසෙමත්`** |
| 309 | `Medan` | `මෙඩන්` | **`මේදාන්`** |
| 330 | `Mizraim` | `මිස්රායිම්` | **`මිස්‍රයිම්`** |
| 365 | `Judith` | `ජුඩිත්?` | **`යුදිත්?`** |
| 377 | `Zillah` | `සිල්ලාව` | **`ෂිල්ලා`** |
| 383 | `Jehoshaphat` | `ජෙහෝෂාපාට්` | **`යෙහෝෂාපාත්`** |
| 384, 398 | `Jehoram2`, `Jehoram` | `ජෙහෝරාම්` | **`යෙහෝරාම්`** |
| 390, 403 | `Jeroboam`, `Jeroboam2` | `ජෙරොබෝවම්`, `ජෙරොබෝවම් II` | **`යෙරොබොවම්`**, **`යෙරොබොවම් II`** |
| 399 | `Jehu` | `ජේහු` | **`යෙහූ`** |
| 400, 415 | `Jehoahaz2`, `Jehoahaz` | `ජෙයෝහාස්`, `ජෙහෝහාස්` | **`යෙහෝවාහාස්`** |
| 401, 402 | `JehoahazJehoash`, `Jehoash2` | `ජෙයෝහාස් සහ යෝවාෂ්`, `යෝවාෂ් (තනිවම)` | **`යෙහෝවාහාස් සහ යෙහෝවාෂ්`**, **`යෙහෝවාෂ් (තනිව)`** *(aligning with L387 `යෙහෝවාෂ්`)* |
| 406 | `Jonah` | `ජෝනා` | **`යෝනා`** |
| 408 | `Joel` | `ජොයෙල්` | **`යෝවෙල්`** |
| 414 | `Josiah` | `ජොෂියා` | **`යොෂියා`** |
| 416 | `Jehoiakim` | `ජෙහෝයාකිම්` | **`යෙහෝයාකිම්`** |
| 417 | `Jehoiachin` | `ජෙහෝයාචින්` | **`යෙහෝයාකින්`** |
| 420 | `Shallum` | `ෂැලුම්` | **`ෂල්ලුම්`** |
| 425 | `Hosea` | `හොසියා` | **`හොෂෙයා`** *(matching L351 & L424)* |
| 427 | `Micah` | `මයිකා` | **`මීකා`** |
| 430 | `Jeremiah` | `ජෙරමියා` | **`යෙරෙමියා`** *(matching L27)* |
| 431 | `Habakkuk` | `හබකුක්` | **`හබක්කුක්`** |
| 446, 453 | `daniel2_2`, `daniel2_9` | `ජෙරුසලම විනාශ කරයි` | **`යෙරුසලම විනාශ කරයි`** *(matching L45–47)* |

---

## 5. Script (Broken Sinhala Conjuncts Missing ZWJ) & Typography

In Sinhala Unicode, consonant clusters with *rakaransaya* (`්‍ර`) or *yansaya* (`්‍ය`) require a Zero-Width Joiner (`U+200D`) immediately after the virama (`\u0dca`). Without `U+200D`, sequences like `්ර` or `්ය` render as broken unjoined glyphs. In addition to the `ක්රි.` era markers in Section 4A, 6 other rows lack `U+200D` (note that `එස්රා`, `නිම්රොද්`, `ඔම්රි`, `සිම්රි`, `එක්රැස්`, `හිජ්රා` correctly omit `U+200D` because they are non-conjunct consonant sequences):

| Line | Key | Current `text` | Proposed Fix | Issue |
|---:|---|---|---|---|
| 23 | `temple2` | `දේවමාළිගාව ඉදිකරන තෙක් අවුරුදු 479 - 1 රාජාවලිය 6: 1` | `දේවමාළිගාව ඉදිකරන තෙක් අවුරුදු 479 – 1 රාජාවලිය 6:1` | Stray space in verse ref **`6: 1`** |
| 146 | `maya_classic_c` | `මායා ශිෂ්ටාචාරය - සම්භාව්ය යුගය` | `මායා ශිෂ්ටාචාරය – සම්භාව්‍ය යුගය` | Missing `U+200D` ZWJ in **`සම්භාව්ය`** → **`සම්භාව්‍ය`** |
| 174 | `francia_c` | `ෆ්රෑන්ක් රාජධානිය` | `ෆ්‍රෑන්ක් රාජධානිය` | Missing `U+200D` ZWJ in **`ෆ්රෑන්ක්`** → **`ෆ්‍රෑන්ක්`** |
| 238 | `Israel` | `ඊශ්රායෙල්` | `ඊශ්‍රායෙල්` | Missing `U+200D` ZWJ in **`ඊශ්රායෙල්`** → **`ඊශ්‍රායෙල්`** |
| 442 | `Greece_c` | `ග්රීසිය` | `ග්‍රීසිය` | Missing `U+200D` ZWJ in **`ග්රීසිය`** → **`ග්‍රීසිය`** |
| 525 | `byzantine_empire_c` | `බයිසැන්තියානු අධිරාජ්යය` | `බයිසැන්තියානු අධිරාජ්‍යය` | Missing `U+200D` ZWJ in **`අධිරාජ්යය`** → **`අධිරාජ්‍යය`** |
| 532 | `Mamluk_c` | `මාම්ලුක් සුල්තාන් රාජ්යය` | `මාම්ලුක් සුල්තාන් රාජ්‍යය` | Missing `U+200D` ZWJ in **`රාජ්යය`** → **`රාජ්‍යය`** |

---

## 6. Questions Before Applying Changes

- **SI-1**: **Era & Circa Conventions**: Confirm replacing `CE` (`සී.ඊ.` on L6) and all raw/broken era markers (`ක්රි.පූ.`, `ක් රි.පූ`, `ක්රි.ව.`, `BC`, `CE`, `B.C.E`, `C.E.`) with JW Sinhala standard **`ක්‍රි.පූ.`** / **`ක්‍රි.ව.`** (placed before the year in prose, e.g. `ක්‍රි.පූ. 1513`), and standardizing all mixed circa markers (`c.`, `c`, `සී.`, `ඇ.`, `ක්‍රි.`) to Sinhala **`පමණ`** (or compact **`ආ.`** in tight timeline boxes) and verse markers `(v5)` to **`(5 පදය)`** (or compact **`(ප. 5)`**)?
- **SI-2**: **JW Sinhala NWT Name Standardization**: Should we standardize all 48+ secular/English-phonetic biblical names (`ඒබ්‍රහම්` → `ආබ්‍රහම්`, `අයිසැක්` → `ඊසාක්`, `ජෝසප්` → `යෝසෙප්`, `ඩේවිඩ්` → `දාවිත්`, `සොලමන්` → `සලමොන්`, `ජෝෂුවා` → `යෝෂුවා`, `ඩැනියෙල්` → `දානියෙල්`, `ජෙරුසලම` → `යෙරුසලම`, `ජෙහෝ-` → `යෙහෝ-`, etc.) to the official JW Sinhala *New World Translation* spellings verified on `jw.org/si`, as well as changing L132 `Angloamerica2` to `බ්‍රිතාන්‍ය හා ඇමරිකානු ලෝක අධිරාජ්‍යය` (matching `jw.org/si`) or keeping `ඇන්ග්ලෝ-ඇමරිකානු ලෝක බලය` (matching L90/L455)?
- **SI-3**: **Vietnamese Dynasty Labels (`Nguyễn`, `Lê`, `Trịnh`)**: In `L167` (`Nguyễn`), `L536` (`Lê රාජවංශය`), and `L537` (`Trịnh අධිපතීන් සහ Nguyễn අධිපතීන්`), should we transliterate into Sinhala script (`න්ගුයෙන්`, `ලේ රාජවංශය`, `ට්‍රින්හ් අධිපතීන් සහ න්ගුයෙන් අධිපතීන්`) or keep the Latin Vietnamese names with diacritics?
- **SI-4**: **Scholarly / Foreign Proper Names (`Sîn-lēqi-unninni`, `QfR`, `Oxyrhynchus Papyri`)**: For `L118` (`epic_gilgamesh`), should we transliterate `(Sîn-lēqi-unninni)` into Sinhala (`(සින්-ලේකි-උන්නින්නි)`) or keep the Akkadian Latin spelling in parentheses? And for `L135` (`peace_security`), should `QfR 26/2, 25/11` remain as `QfR` or be localized?
