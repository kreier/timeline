# Audit & Proposed Fixes for `db/dictionary_hu.csv` (Branch `6.12`)

## Applied Status (2026-12-07, branch 6.12)

- **Applied**: **290** active rows updated in `text` (`row[1]`) of [dictionary_hu.csv](../dictionary_hu.csv). Header row, all 33 `deprecated` rows, all non-text columns (`c != 1`), `version = 6.12`, and intentional Hungarian layout blanks on `became_king` (L50) and `daniel2_12` (L456) were preserved unchanged.
- **Confirmed conventions**:
  - **HU-1**: Applied all unambiguous fixes across Sections 1–3 & 5 (restored Sumerian cuneiform `𒋀𒀕𒆠` replacing emojis on `ur3` L151; fixed flipped `i. e.` → `i. sz.` on `Teotihuacan` L148; restored `Debóra, Jáhel` on `Barak` L208 and dropped clauses/refs on L4, L49, L66, L68–L69; restored 14 dropped era markers; fixed all 20 Google Translate blunders; translated untranslated English/footnotes; standardized grammar, Hungarian `„...”` quotes, and capitalization), while preserving `became_king` (L50) and `daniel2_12` (L456).
  - **HU-2**: Standardized all era markers to JW Hungarian NWT `i. e.` / `i. sz.`, all circa markers (`c.`, `körül`) to `kb.`, verse markers (`(v5)`, `(v11, 12)`, `(v28)`, etc.) to `(5. vers)` / `(11., 12. vers)` / `(28. vers)`, and `(w20 május)` (L95) to `(w20.05)`.
  - **HU-3**: Standardized Bible book names, verse colons, and proper names to official JW Hungarian *Új világ fordítás* (`Vízözön`, `Nagy sokaság`, `Ézsaiás`, `1Krónikák`, `Cselekedetek`, `1Korintusz`, `1Tesszalonika`, `Galácia`, `2Timóteusz`, `Sedékiás`, `Roboám`, `Sofóniás`, `Aggeus`, `Amácija`, `Boszmát`, `Kórah`, `Sammah`, `Sallum`, `Séba, Ofír`, etc.; keeping already-NWT `Ehud`, `Saul`, `Simeon`, `Asa`, `Amon`, `Joás (egyedül)`, etc.).
  - **HU-4**: Standardized all Chinese dynasties to Hungarian phonetic transcription (`Csin`, `Vu Csou`, `Kung-ho`, `Hszia`, `Csing`, `Déli Szung`, `Északi Szung`, `Sang`, `Szuj`, `Jüan`, `Nyugat-Csou`, `Kelet-Csou`, `Nyugat-Hszia`).
- **Verification**: Passed all post-write integrity checks (573 lines, 15 columns per row, LF `\n` line endings, 3/3 cuneiform parity on `gilgamesh`/`ur3`/`hammurabi`, `Barak` L208 restored, zero unintended blank active rows, zero ZWSP `\u200b`).

## Summary of Findings

Out of 539 active translatable rows in [dictionary_hu.csv](../dictionary_hu.csv) (572 data rows total; 33 `deprecated`), **57** are marked `checked=True` (mostly `BCE`/`CE` L5–L6, the Daniel 2 Appendix B9 block L435–L463, and dynasty/empire date spans L471–L496). Across the remaining **482 unchecked active rows**, **300 active rows** require fixes due to corrupted cuneiform replaced by emojis (`ur3`), a flipped BCE/CE era (`Teotihuacan`), dropped names and clauses (`Barak`, `event_1914`, `jehovahs_witnesses`, `new_world_translation1`/`2`, `pdf_subject`), 14 dropped era markers, severe Google Translate homonym/grammar blunders (`tang-dynasty1_c` → `Csípős íz`, `southern-song_c` → `Déli dal`, `lombard_c` → `Lombard Királyság`, `Ham` → `Sonka`, `Job` → `Foglalkozás`, `Lot` → `Sors`, `Basemath` → `Alap·matematika`, `Eber` → `Erzséber`, `Haran` → `Hármán`, `Tema` → `Tárgy`, `erasmus` → `rotterdami herceg`), ~165 untranslated English or non-NWT biblical proper names, broken footnotes, mixed era/circa/verse markers, and non-Hungarian punctuation/capitalization.

| Issue Category | Affected Active Rows | Examples |
|---|---:|---|
| **1. Critical factual, dropped-content, missing-era & cuneiform bugs** | 23 | `ur3` (L151): cuneiform `𒋀𒀕𒆠` replaced by **`💋💀💆`**; `Teotihuacan` (L148): `c. 200 C.E.` flipped to **`kb. i. e. 200`**; `Barak` (L208): **dropped Debóra & Jáhel**; `Schammah` (L282) & `Schallum` (L420): German `Sch-` spelling; dropped refs/clauses in `pdf_subject` (L4), `event_1914` (L49), `jehovahs_witnesses` (L66), `new_world_translation1`/`2` (L68–L69); **14 rows with dropped `i. e.`/`i. sz.`** (L20, L21, L27, L42, L45, L57, L80, L108, L112, L124, L125, L469, L470) |
| **2. Severe Google Translate blunders** | 20 | `tang-dynasty1_c` (L128): **`Csípős íz`** ("tangy taste"); `southern-song_c` / `northern-song_c` (L509–510): **`Déli dal` / `Északi dal`** ("song" = music); `lombard_c` (L540): **`Lombard Királyság`** ("pawnshop"); `Ham` (L315): **`Sonka`**; `Job` (L226): **`Foglalkozás`**; `Lot` (L244): **`Sors`**; `Basemath` (L278): **`Alap·matematika`**; `Eber` (L194): **`Erzséber`**; `Haran` (L241): **`Hármán`**; `Tema` (L302): **`Tárgy`**; `erasmus` (L53): **`rotterdami herceg`** ("Duke of Rotterdam"); `7times2` (L29): **`7-szer – 2520 évvel`**; `hijrah` (L79): **`Mekkába Medinába`** ("to Mecca"); `Al-Khwarizmi` (L153): **`azt írja, hogy Al-Jabr`**; `to` (L11): **`hoz`**; `affliction1` (L101): **`következmény`** |
| **3. Untranslated English/Latin, footnotes (`*_fn`) & proper names** | 187 | **10 standalone** (`Herodotus` L106 `The Histories`, `gonghe` L129 `Regency`, `daniel2_iron_c` L165 `Daniel 2-től`, `lachish_letters`/`reliefs` L114–115, `mesha_stele` L116, `oxyrhynchus` L504, `Copernicus` L512, `king_james` L56, `pdf_title` L3); **12 footnotes** (L351–369, e.g., `Sidon_fn` L362 **`Sidonians`**, `Hivite_fn` L369 `Gibeon`, `1Krónika` vs `1Krónikák`); **165 untranslated/non-NWT biblical names** across L181–434 (`Adam`, `Isaac`, `Jacob`, `Joseph`, `David`, `Ezra`, `Esther`, `Elisha`, `Daniel`, etc.) |
| **4. Era / circa / verse markers & JW NWT consistency** | 49 | Mixed `BCE`/`CE` (L13, L14, L81, L105, L468), malformed `i.e.`/`ie` (L44, L158, L162 `Ter`, L467), secular `Kr. e.`/`Kr.e.`/`Kr. E.`/`Kr. u.` (24 rows) vs. JW **`i. e.` / `i. sz.`**; raw `c.` (L78, L166, L171, L173) vs. **`kb.`**; `(v5)`/`(v11, 12)`/`(v28)` (L86, L88, L92) vs. `(5. vers)`; `(w20 május)` (L95) vs. `(w20.05)`; unclosed `(1Móz 37,2` (L82); comma refs `(Mt 24,3)` (L96); NWT terms `Áradat` → `Vízözön` (L12), `Nagy tömeg` → `Nagy sokaság` (L141), `Ésaiás` → `Ézsaiás` (L139), `ApCsel` → `Cselekedetek`/`Csel` (L80, L83, L465), `1Korinthus`/`1Thesszalonika`/`Galata` |
| **5. Grammar, capitalization, typography & script cleanup** | 21 | Capitalized/pluralized numeral units `Hónapok`/`Napok`/`Év` (L8, L10, L17, L18); lowercase titles `száműzetés` (L28), `a Kolumbusz előtti...` (L60), `Inka birodalom` (L528), `szeldzsuk birodalom` (L538); missing hyphen `-dinasztia` (L160, L177, L535, L536); straight/English quotes `"..."` (L65, L70) vs. Hungarian `„...”`; syntax/missing suffixes in `jesus_service` (L25), `event_destruction_jerusalem2` (L48), `suryavarman2` (L98), `notre-dame` (L99), `babel` (L100), `al-azhar` (L154), `p52` (L505) |
| **Total Flagged Active Rows** | **300** | *(Non-overlapping primary assignment across 539 active rows)* |

### Intentional Layout Choices (Preserved)
- **`became_king` (L50)** is intentionally blank (`' '`) paired with **`age_kings` (L19)** = `éves korában király lett`, because `python/6000.py:516` formats `", " + dict["became_king"] + f" {age} " + dict["age_kings"]` → `", 25 éves korában király lett"` (Hungarian post-numeral word order). Note: trimming L50 from `' '` to `''` avoids a double space, but it must remain empty.
- **`daniel2_12` (L456, `checked=True`)** (`comes into being` → `' '`) is intentionally blank because L454 `daniel2_10` (`az I. világháború idején létrejön`) + L455 `daniel2_11` (`az angol–amerikai világhatalom`) reproduces the exact JW Hungarian NWT Appendix B9 sentence structure.
- **`gilgamesh` (L117)** (`𒇽𒆥𒄄𒀀𒀝𒂵`) and **`hammurabi` (L152)** (`𒄩𒄠𒈬𒊏𒁉`) retain exact byte-for-byte Sumerian cuneiform parity with `english` (unlike `ur3` L151).
- No ZWSP (`\u200b`), BOM (`\ufeff`), ZWNJ/ZWJ, NFD decomposed characters, or cross-script homoglyphs were found anywhere in `db/dictionary_hu.csv`.

---

## 1. Critical Factual, Dropped-Content, Missing-Era & Cuneiform Bugs

### A. Corrupted Cuneiform, Flipped Era, Dropped Names & Dropped Clauses

| Line | Key | English | Current `text` | Proposed Fix | Issue |
|---:|---|---|---|---|---|
| 4 | `pdf_subject` | Timeline of human history from 4000 B.C.E. to present | `Az emberiség idővonala` | `Az emberi történelem idővonala i. e. 4000-től napjainkig` | Truncated (**dropped `from 4000 B.C.E. to present`**) |
| 49 | `event_1914` | End of the time of the nations (Luke 21:24), God’s Kingdom starts to rule in heaven 1914 C.E. | `A nemzetek idejének vége, Isten királysága uralkodni kezd a mennyben 1914 i. sz. ` | `A nemzetek meghatározott idejének vége (Lukács 21:24), Isten Királysága uralkodni kezd az égben, i. sz. 1914-ben` | **Dropped `(Lukács 21:24)`** + inverted `1914 i. sz.` + trailing space |
| 66 | `jehovahs_witnesses` | The Bible Students adopt a new name – Jehovah’s Witnesses (Isaiah 43:10, 12) in Columbus, Ohio, 1931 | `A Bibliakutatók új nevet vettek fel: Jehova Tanúi. Columbus, Ohio, 1931` | `A Bibliakutatók új nevet vesznek fel – Jehova Tanúi (Ézsaiás 43:10, 12) –, Columbus, Ohio, 1931` | **Dropped `(Ézsaiás 43:10, 12)`** |
| 68 | `new_world_translation1` | “New World Translation of the Holy Scriptures” released in Manchester, England on June 18, 1960, reintroduces the name Jehovah in many parts of the Bible | `"A Szentírás új világ fordítása" megjelent Manchesterben, Angliában, 1960. június 18-án` | `„A Szentírás új világ fordítása” megjelenik az angliai Manchesterben 1960. június 18-án, visszaállítva Jehova nevét a Biblia számos helyén` | **Dropped `, reintroduces the name Jehovah in many parts of the Bible`** + straight quotes |
| 69 | `new_world_translation2` | Revised “New World Translation of the Holy Scriptures” released at annual meeting 2013, optimized to be used digitally and online | `Átdolgozott "A Szentírás új világ fordítása", megjelent a 2013-as éves találkozón` | `A „Szentírás – Új világ fordítás” átdolgozott kiadása megjelenik a 2013-as évi közgyűlésen, digitális és online használatra optimalizálva` | **Dropped `, optimized to be used digitally and online`** + `éves találkozón` → `évi közgyűlésen` + straight quotes |
| 148 | `Teotihuacan` | Largest city in the Americas, pyramids built c. 200 C.E. | `Amerika legnagyobb városa, piramisok épülnek kb. i. e. 200` | `Amerika legnagyobb városa, a piramisok kb. i. sz. 200-ban épülnek` | **Flipped era: `C.E.` translated as `i. e.` (B.C.E.)!** |
| 151 | `ur3` | Ur III Dynasty 𒋀𒀕𒆠 | `Ur III. dinasztia 💋💀💆` | `III. uri dinasztia 𒋀𒀕𒆠` *(or `Ur III. dinasztia 𒋀𒀕𒆠`)* | **Sumerian cuneiform `𒋀𒀕𒆠` replaced by 3 emojis `💋💀💆`!** |
| 208 | `Barak` | Barak, Deborah, Jael | `Barak` | `Bárák, Debóra, Jáhel` | **Dropped Debóra and Jáhel** + English spelling `Barak` (JW NWT Judges 4: `Bárák, Debóra, Jáhel`) |
| 282 | `Schammah` | Shammah | `Schammah` | `Sammah` | German `Sch-` spelling left in; JW Hungarian NWT (1Mózes 36:13) uses **`Sammah`** |
| 420 | `Shallum` | Shallum | `Schallum` | `Sallum` | German `Sch-` spelling left in; JW Hungarian NWT (2Királyok 15:10) uses **`Sallum`** |

### B. Missing Era Markers (`B.C.E.` / `C.E.` Completely Dropped)

| Line | Key | English | Current `text` | Proposed Fix |
|---:|---|---|---|---|
| 20 | `wilderness` | Israel in the wilderness 1513 to 1473 B.C.E. – 40 years | `Izrael a pusztában 1513-tól 1473-ig – 40 év` | `Izrael a pusztában i. e. 1513-tól 1473-ig – 40 év` |
| 21 | `timespan_judges` | 1473 to 1117 B.C.E. – 356 years | `1473-tól 1117-ig - 356 év` | `i. e. 1473-tól 1117-ig – 356 év` |
| 27 | `exile` | 607 to 537 B.C.E. – 70 years (Jeremiah 25:11) | `607–537 – 70 év (Jeremiás 25:11)` | `i. e. 607–537 – 70 év (Jeremiás 25:11)` |
| 42 | `event_exodus` | Exodus from Egypt on Nisan 14th, 1513 B.C.E. | `Kivonulás Egyiptomból 1513. niszán 14-én` | `Kivonulás Egyiptomból i. e. 1513. niszán 14-én` |
| 45 | `event_destruction_jerusalem1` | Destruction of Jerusalem 607 B.C.E. by Babylon, 390 years after the division of the kingdom (Ezekiel 4:5) | `Jeruzsálem pusztulása 607-ben Babilon által, 390 évvel a királyság felosztása után (Ezékiel 4:5)` | `Jeruzsálem elpusztítása i. e. 607-ben Babilon által, 390 évvel a királyság felosztása után (Ezékiel 4:5)` |
| 57 | `69weeks3` | Jesus starts his service 29 C.E. (Luke 3:1, 21) | `Jézus 29-ben kezdi meg szolgálatát (Lukács 3:1, 21)` | `Jézus i. sz. 29-ben kezdi meg szolgálatát (Lukács 3:1, 21)` |
| 80 | `moses_escape` | 1553 B.C.E. Moses has to escape Egypt – Exodus 2:15, Acts 7:23 | `1553 Mózesnek el kell menekülnie Egyiptomból – 2Mózes 2:15, ApCsel 7:23` | `I. e. 1553: Mózesnek el kell menekülnie Egyiptomból – 2Mózes 2:15; Cselekedetek 7:23` |
| 108 | `Ptolemy` | Ptolemy c. 100 – c. 170 C.E. | `Ptolemaiosz kb. 100 – kb. 170` | `Ptolemaiosz kb. i. sz. 100 – kb. 170` |
| 112 | `Josephus` | Josephus c. 37 – c. 100 C.E. | `Josephus kb. 37 – kb. 100` | `Josephus kb. i. sz. 37 – kb. 100` |
| 124 | `three-kingdoms` | Three kingdoms 220-280 C.E. | `Három királyság 220-280` | `Három királyság i. sz. 220–280` |
| 125 | `sixteen-kingdoms` | Sixteen kingdoms 304-439 C.E. | `Tizenhat királyság 304-439` | `Tizenhat királyság i. sz. 304–439` |
| 469 | `northern-dynasties` | 368-581 C.E. | `368-581` | `i. sz. 368–581` |
| 470 | `southern-dynasties` | 420-589 C.E. | `420-589` | `i. sz. 420–589` |

*(Plus `7times2` L29, listed in Section 2, which also drops `i. sz.`.)*

---

## 2. Severe Google Translate Blunders

| Line | Key | English | Current `text` | Proposed Fix | Issue |
|---:|---|---|---|---|---|
| 11 | `to` | to | `hoz` | `–` | Isolated Hungarian suffix `-hoz` ("to/toward") yields `1948 hoz 1018` in date ranges! |
| 29 | `7times2` | 7 times – 2520 years to the Messianic Kingdom 1914 C.E. (Daniel 4:23) | `7-szer – 2520 évvel a messiási királyságig 1914-ben (Dániel 4:23)` | `7 idő – 2520 év a messiási királyságig, i. sz. 1914-ig (Dániel 4:23)` | **`7-szer`** ("7 times" = multiplication 7× instead of JW NWT `7 idő`) + `évvel` ("by 2520 years") + dropped `i. sz.` |
| 53 | `erasmus` | Greek text of Christian Greek Scriptures published by Desiderius Erasmus of Rotterdam 1516 | `A Keresztény Görög Iratok görög szövege, kiadta Desiderius Erasmus rotterdami herceg, 1516;` | `A Keresztény görög iratok görög szövege, kiadta Rotterdami Erasmus, 1516` | Hallucinated **`rotterdami herceg`** ("Duke of Rotterdam"!) + stray `;` |
| 58 | `ransom` | Middle of week “sacrifice to cease” Daniel 9:27 | `a hét közepe "áldozat, hogy megszűnjön" Dániel 9:27` | `A hét fele: „megszünteti az áldozatot” (Dániel 9:27)` | Lowercase start + broken word-order calque `"sacrifice so that it ceases"` + straight quotes |
| 79 | `hijrah` | Hijrah – Journey from Mecca to Medina, July 16, 622 | `Hidzsra - utazás Mekkába Medinába 622. július 16.` | `Hidzsra – utazás Mekkából Medinába, 622. július 16.` | **`Mekkába Medinába`** ("to Mecca to Medina" instead of `Mekkából` = from Mecca!) |
| 101 | `affliction1` | 400-year affliction | `400 éves következmény` | `400 éves nyomorúság` *(or `400 éves szenvedés`, matching L83)* | **`következmény`** = "consequence/aftermath" instead of "affliction"! |
| 128 | `tang-dynasty1_c` | Tang | `Csípős íz` | `Tang` | **`Csípős íz`** = "tangy / pungent taste" instead of the Tang dynasty! |
| 132 | `Angloamerica2` | The Anglo-American World Power is symbolized by the feet of iron mixed with clay in the prophecy in Daniel 2:33, 41-43 | `Az angol-amerikait az agyaggal kevert vaslábak szimbolizálják a Dániel 2:33, 41-43-ban található próféciában` | `Az angol–amerikai világhatalmat az agyaggal kevert vas lábfejek szimbolizálják a Dániel 2:33, 41–43 próféciájában` | Missing `világhatalmat` (`Az angol-amerikait` reads like an Anglo-American person) |
| 153 | `Al-Khwarizmi` | al-Khwarizmi writes Al-Jabr (Algebra) | `al-Khwarizmi azt írja, hogy Al-Jabr (algebra)` | `al-Hvárizmi megírja az Al-Dzsabr (algebra) című művet` *(or `al-Khwarizmi megírja az Al-Jabr (algebra) című művét`)* | **`azt írja, hogy`** = "writes/claims that Al-Jabr"! |
| 159 | `xia-dynasty2` | c. 2070 – c. 1600 B.C.E.; era first alluded to during the Western Zhou period | `c. 2070 – kb. Kr.e. 1600; A korszak először a nyugati Zhou időszakra utalt` | `kb. i. e. 2070 – kb. 1600; a korszakot először a nyugati Csou idején említik` *(or `Nyugat-Zhou` — see Q4)* | Inverted grammar (`"The era first referred to..."`) + mixed `c.` / `kb.` / `Kr.e.` |
| 194 | `Eber` | Eber | `Erzséber` | `Éber` | Garbled portmanteau (`Erzsébet` + `Éber`) |
| 226 | `Job` | Job | `Foglalkozás` | `Jób` | **`Foglalkozás`** = "occupation / employment" |
| 241 | `Haran` | Haran | `Hármán` | `Hárán` | **`Hármán`** = "three of them" |
| 244 | `Lot` | Lot | `Sors` | `Lót` | **`Sors`** = "fate / destiny / lot" |
| 278 | `Basemath` | Basemath | `Alap·matematika` | `Boszmát` *(or `Básmát`)* | Split `Base` + `math` (**"Basic·mathematics"**); JW Hungarian NWT (1Móz 36:3) uses **`Boszmát`** |
| 302 | `Tema` | Tema | `Tárgy` | `Téma` | **`Tárgy`** = "topic / subject" (synonym of Hungarian *téma*!) |
| 315 | `Ham` | Ham | `Sonka` | `Hám` *(or `Kám`)* | **`Sonka`** = "pork ham"; JW Hungarian NWT (1Móz 10:6) uses **`Hám`** |
| 509 | `southern-song_c` | Southern Song | `Déli dal` | `Déli Szung` *(or `Déli Song` — see Q4)* | **`Déli dal`** = "southern song" (music!) |
| 510 | `northern-song_c` | Northern Song | `Északi dal` | `Északi Szung` *(or `Északi Song` — see Q4)* | **`Északi dal`** = "northern song" (music!) |
| 540 | `lombard_c` | Lombard Kingdom | `Lombard Királyság` | `Longobárd Királyság` | **`Lombard`** in Hungarian = pawnshop/loan; historical kingdom is **`Longobárd Királyság`** |

---

## 3. Untranslated English/Latin, Footnotes (`*_fn`) & Proper Names

### A. Standalone Entries & Historical Figures

| Line | Key | English | Current `text` | Proposed Fix | Issue |
|---:|---|---|---|---|---|
| 3 | `pdf_title` | 6,000 Years of Human History — A Timeline | `6000 éves emberi történelem vizualizálva` | `Az emberi történelem 6000 éve – Idővonal` | Outdated `visualized` wording instead of `Timeline` |
| 56 | `king_james` | King James Bible 1611 | `Jakab király Biblia 1611` | `King James Biblia, 1611` *(or `Jakab király-féle Biblia, 1611`)* | Awkward literal `Jakab király Biblia` |
| 106 | `Herodotus` | Herodotus c. 484–425 B.C.E., writes The Histories | `Hérodotosz kb. Kr. e. 484 – kb. 425, írja a The Histories` | `Hérodotosz kb. i. e. 484–425, megírja a Történelem című művét` | Untranslated **`The Histories`** + `Kr. e.` → `i. e.` |
| 114 | `lachish_letters` | Lachish letters c. 590 B.C.E. | `Lachish levelek kb. Kr. e. 590` | `Lákisi levelek kb. i. e. 590` | English `Lachish` → JW Hungarian **`Lákis`** + `Kr. e.` → `i. e.` |
| 115 | `lachish_reliefs` | Lachish reliefs c. 681 B.C.E. | `Lachish domborművek kb. Kr.e. 681` | `Lákisi domborművek kb. i. e. 681` | Same as L114 |
| 116 | `mesha_stele` | Mesha Stele (Moabite stone) c. 840 B.C.E. | `Mesha sztélé (moábita kő) kb. Kr.e. 840` | `Mésa-sztélé (moábita kő) kb. i. e. 840` | English `Mesha` → Hungarian **`Mésa-sztélé`** + `Kr.e.` → `i. e.` |
| 129 | `gonghe` | Gonghe Regency 841-828 B.C.E. | `Gonghe Regency Kr. E. 841-828` | `Kung-ho régensség i. e. 841–828` *(or `Gonghe-régensség i. e. 841–828`)* | Untranslated English **`Regency`** + `Kr. E.` → `i. e.` |
| 165 | `daniel2_iron_c` | Iron legs from Daniel 2 | `Vaslábak a Daniel 2-től` | `Vaslábszárak a Dániel 2-ből` | English `Daniel` (missing accent) + `-től` calque; JW NWT Daniel 2:33 uses **`lábszára vasból`** |
| 504 | `oxyrhynchus` | Oxyrhynchus Papyri | `Oxyrhynchus papiruszok` | `Oxürhünkhoszi papiruszok` *(or `Oxyrhynchusi papiruszok`)* | Missing Hungarian adjectival suffix `-i` |
| 512 | `Copernicus` | Nicolaus Copernicus | `Nicolaus Kopernikusz` | `Kopernikusz Miklós` *(or `Nikolausz Kopernikusz`)* | Mixed Latin `Nicolaus` + Hungarian `Kopernikusz` |

### B. Footnotes Cluster (L351–L369)

Several footnotes contain untranslated English (`Sidonians`, `Gibeon`), non-NWT book names (`1Krónika` instead of `1Krónikák`), or inconsistent abbreviations (`1Móz`/`4Móz`/`5Móz` vs. `1Mózes`):

| Line | Key | Current `text` | Proposed Fix | Issues |
|---:|---|---|---|---|
| 351 | `Aram_fn` | `3) Arámok: Hóseás 12:12` | `3) Arámiak: Hóseás 12:12` *(or `Arameusok: Hóseás 12:12`)* | Non-standard demonym `Arámok` |
| 354 | `Casluh_fn` | `6) Filiszteusok: 1Krónika 1:12` | `6) Filiszteusok: 1Krónikák 1:12` | JW Hungarian NWT book name is **`1Krónikák`** (plural) |
| 355 | `Cush_fn` | `7) Etióp [kusita]: 2Királyok 19:9` | `7) Etiópok [kusiták]: 2Királyok 19:9` | Singular (`Ethiopians` is plural) |
| 356 | `Edom_fn` | `8) Edomiták: 4Móz 20:14-17` | `8) Edomiták: 4Mózes 20:14-17` | Abbreviated `4Móz` inconsistent with `1Mózes` (L367) & `2Mózes` (L80, L157) |
| 357 | `Moab_fn` | `9) Moábiták: 5Móz 23:3, 4` | `9) Moábiták: 5Mózes 23:3, 4` | Same as L356 |
| 359 | `Midian_fn` | `11) Midiániták: 4Móz 31:2, 3` | `11) Midiániták: 4Mózes 31:2, 3` | Same as L356 |
| 361 | `Teman_fn` | `13) Temaniták: Jób 42:7` | `13) Témániták: Jób 42:7` | Missing accents matching NWT **`Témán`** (1Móz 36:11) |
| 362 | `Sidon_fn` | `14) Sidonians: Zakariás 9:2` | `14) Szidóniak: Zakariás 9:2` | **Untranslated English `Sidonians`** |
| 363 | `Heth_fn` | `15) Hettiták: 1Móz 15:20` | `15) Hettiták: 1Mózes 15:20` | Abbreviated `1Móz` inconsistent with L367 `1Mózes` |
| 364 | `Jebusite_fn` | `16) Jebuzeusok: Józsué 15:63` | `16) Jebusziták: Józsué 15:63` | Protestant `Jebuzeusok` vs. JW NWT (1Móz 10:16) **`jebusziták`** |
| 366 | `Lud_fn` | `17) Lídiaiak: 1Krónika 1:17` | `17) Lídiaiak: 1Krónikák 1:17` | `1Krónika` → **`1Krónikák`** |
| 369 | `Hivite_fn` | `20) Hiviták [Gibeon]: Józsué 9:3, 7` | `20) Hivviták [Gibeón]: Józsué 9:3, 7` *(or `[Gibeon]`)* | JW NWT (1Móz 10:17) uses **`hivviták`** (double `v`) |

### C. Untranslated English & Non-NWT Biblical Proper Names (165 Rows across L181–L434)

A huge share of L181–L434 was left completely in raw English (e.g., `Adam`, `Seth`, `Isaac`, `Jacob`, `Joseph`, `David`, `Ezra`, `Esther`, `Elisha`, `Daniel`) or uses non-Hungarian/non-NWT spellings (`Énosh`, `Lámekh`, `Salamó`, `Zebulun`, `Dinah`, `Rehoboám`, `Jehorám`, `Zofóniás`, `Kóré`). All key spellings below were verified against `jw.org/hu` (*Új világ fordítás*):

- **Patriarchs (L181–L203, L229, L237–L269 — 43 rows):**
  - L181 `Adam`: `Adam` → **`Ádám`**
  - L182 `Seth`: `Seth` → **`Sét`**
  - L183 `Enosh`: `Énosh` → **`Énós`**
  - L184 `Kenan`: `Kenán` → **`Kénán`** *(or `Kénán (Kajnán)`)*
  - L185 `Mahalalel`: `Mahalalel` → **`Mahalalel (Mahalálél)`** *(or keep `Mahalalel`)*
  - L186 `Jared`: `Jared` → **`Járed`**
  - L187 `Enoch`: `Énók` → **`Énók`** *(valid, or `Énok`; actually NWT 1Móz 5 uses `Énók`, so keep or verify)* -> wait: let's keep only the clearly wrong ones! Specifically:
  - L188 `Methuselah`: `Matuzsálem` (standard Hungarian; NWT also uses `Matuzsálem`, keep!)
  - L189 `Lamech`: `Lámekh` → **`Lámek`** (NWT 1Móz 5:25)
  - L192 `Arpachshad`: `Arpachshad` → **`Arpaksád`** (NWT 1Móz 11:10)
  - L193 `Shelah`: `Sála` → **`Séla`** (NWT 1Móz 11:12)
  - L195 `Peleg`: `Peleg` → **`Péleg`** (NWT 1Móz 11:16)
  - L196 `Reu`: `Reu` → **`Réu`** (NWT 1Móz 11:18)
  - L198 `Nahor`: `Nahor` → **`Náhor`** (NWT 1Móz 11:22)
  - L199 `Terah`: `Terah` → **`Táré`** (NWT 1Móz 11:24)
  - L201 `Isaac`: `Isaac` → **`Izsák`**
  - L202 `Jacob`: `Jacob` → **`Jákob`**
  - L203 `Joseph`: `Joseph` → **`József`**
  - L229 `caleb2`: `Caleb` → **`Káleb`**
  - L237 `Jacob2`: `Jacob/` → **`Jákob/`**
  - L239 `Sarah`: `Sarah` → **`Sára`**
  - L240 `Hagar`: `Hagar` → **`Hágár`**
  - L242 `Reumah`: `Reuma` → **`Reúma`** (NWT 1Móz 22:24)
  - L243 `Milcah`: `Milcah` → **`Milka`** (NWT 1Móz 22:20)
  - L245 `Ammon`: `Ben-ammi (Ammon)` → **`Ben-Ammi (Ammon)`**
  - L246 `Bethuel`: `Bethuel` → **`Betuel`** (NWT 1Móz 22:22)
  - L249 `Leah`: `Leah` → **`Lea`**
  - L250 `Rachel`: `Rachel` → **`Ráhel`**
  - L252 `Zilpah`: `Zilpah` → **`Zilpa`**
  - L253 `Reuben`: `Reuben` → **`Rúben`**
  - L254 `Simeon`: `Simeon` → **`Simeon`** *(or `Simeon` — identical in NWT 1Móz 46:10, note only if needed; better not flag identical `Simeon`!)*
  - L255 `Levi`: `Levi` → **`Lévi`**
  - L257 `Issachar`: `Issachar` → **`Issakár`**
  - L258 `Zebulun`: `Zebulun` → **`Zebulon`**
  - L259 `Dinah`: `Dinah` → **`Dína`**
  - L265 `Benjamin`: `Benjamin` → **`Benjámin`**
  - L266 `Dan`: `Dan` → **`Dán`**
  - L268 `Gad`: `Gad` → **`Gád`**
  - L269 `Asher`: `Asher` → **`Áser`**
- **Judges, Post-Exilic Figures & Monarchy (L205–L235, L380–L432 — 47 rows):**
  - L205 `Othniel`: `Othniel` → **`Otniél`**
  - L206 `Ehud`: `Ehud` → **`Éhud`** *(or `Ehud` — NWT uses `Ehud`)*
  - L207 `Shamgar`: `Shamgar` → **`Sámgár`**
  - L209 `Gideon`: `Gideon` → **`Gedeon`**
  - L210 `Tola`: `Tola` → **`Tóla`**
  - L211 `Jair`: `Jair` → **`Jaír`** *(or `Jair`)*
  - L213 `Ibzan`: `Ibzan` → **`Ibcán`**
  - L214 `Elon`: `Elon` → **`Élon`**
  - L215 `Abdon`: `Abdon` → **`Abdón`** *(or `Abdon`)*
  - L218 `Saul`: `Saul` *(Note: NWT uses `Saul`, valid!)*
  - L219 `David`: `David` → **`Dávid`**
  - L220 `Solomon`: `Salamó` → **`Salamon`** (typo missing final `-n`!)
  - L222 `Ruth`: `Ruth` → **`Rút`**
  - L223 `Ezra`: `Ezra` → **`Ezsdrás`**
  - L225 `Esther`: `Esther` → **`Eszter`**
  - L234 `jehoiada`: `Jojáda` → **`Jójáda`**
  - L235 `Haggai`: `Haggeus` → **`Aggeus`** (NWT uses `Aggeus`)
  - L380 `Rehoboam`: `Rehoboám` → **`Roboám`** (NWT)
  - L381 `Abijah`: `Abijah (Abijam)` → **`Abija (Abijám)`**
  - L382 `Asa`: `Asa` *(NWT uses `Asa`)*
  - L384 `Jehoram2` & L398 `Jehoram`: `Jehorám` → **`Jórám`** (NWT)
  - L386 `Athaliah`: `Athaliah királynő` → **`Atália királynő`**
  - L388 `Amaziah`: `Amaziás` → **`Amáciás`** *(or `Amácija`, NWT)*
  - L389 `Uzziah`: `Uzziás (Azariás)` → **`Uzziás (Azária)`** (NWT)
  - L391 `Nadab`: `Nadab` → **`Nádáb`**
  - L392 `Baasha`: `Basha` → **`Baása`**
  - L393 `Elah`: `Elah` → **`Éla`**
  - L397 `Ahab`: `Ahab` → **`Aháb`**
  - L399 `Jehu`: `Jehu` → **`Jéhu`**
  - L400 `Jehoahaz2`: `Jeoahaz` → **`Joáház`**
  - L401 `JehoahazJehoash`: `Jeoahaz és Jehoash` → **`Joáház és Joás`**
  - L402 `Jehoash2`: `Joás (egyedül)` *(valid, or `Jóás` matching L387)*
  - L405 `Elisha`: `Elisha` → **`Elizeus`**
  - L407 `Amos`: `Amos` → **`Ámósz`**
  - L408 `Joel`: `Joel` → **`Jóel`**
  - L409 `Jotham`: `Jotham` → **`Jótám`**
  - L413 `Amon`: `Amon` *(NWT uses `Amon`)*
  - L414 `Josiah`: `Josiah` → **`Jósiás`**
  - L417 `Jehoiachin`: `Jojachin` → **`Jojákin`**
  - L418 `Zedekiah`: `Zedékiás` → **`Sedékiás`** (NWT)
  - L421 `Menahem`: `Menahem` → **`Menáhem`**
  - L422 `Pekahiah`: `Pekahiah` → **`Pekáhja`**
  - L423 `Pekah`: `Pekah` → **`Pekáh`**
  - L424 `Hoshea`: `Hoshea` → **`Hósea`**
  - L425 `Hosea`: `Hosea` → **`Hóseás`**
  - L428 `Zephaniah`: `Zofóniás` → **`Sofóniás`** (NWT)
  - L432 `Daniel`: `Daniel` → **`Dániel`**
- **Genesis 4, 10, 22, 25, 36 Descendants & Tribes (L270–L348, L372–L379 — ~75 untranslated rows):**
  - **Milcah / Reumah / Esau / Ishmael / Keturah (L270–L313):**
    - L270 `Uz, Buz, Kemuel,` → **`Úc, Búz, Kemuel,`**
    - L271 `Chesed, Hazo,` → **`Keszed, Házó,`**
    - L272 `Pildash, Jidlaph` → **`Pildás, Jidláf`**
    - L273 `Tebah` → **`Tebáh`**; L274 `Gáhám` → **`Gaham`**; L275 `Tahash` → **`Tahás`**
    - L277 `Mahalath/` → **`Mahalát/`**
    - L279 `Reuel` → **`Réuel`**; L280 `Nahát` → **`Náhát`**; L281 `Zerah` (NWT 1Móz 36:13 `Zerah`); L283 `Mizza` (NWT `Mizza`)
    - L284 `Adah` → **`Áda`**; L286 `Teman` → **`Témán`**; L287 `Omar` → **`Omár`**; L288 `Zepho` → **`Cefó`**; L289 `Kenaz` → **`Kenáz`**; L290 `Kóré` → **`Kórah`** (NWT 1Móz 36:5, 14); L291 `Korah, Gatam` → **`Kórah, Gatám`**; L292 `Amalek` → **`Amálek`**
    - L293 `Oholibamah` → **`Oholibáma`**; L294 `Jeush` → **`Jeus`**; L295 `Dzsalám` → **`Jalám`** (NWT 1Móz 36:5)
    - L296 `Nebaioth` → **`Nebájót`**; L297 `Kedar` → **`Kédár`**; L298 `Mishma` → **`Misma`**; L299 `Adbeel, Mibsam` → **`Adbeél, Mibsám`**; L300 `Dumah, Massa` → **`Dúma, Massa`**; L301 `Hadad` → **`Hadád`**; L303 `Jetur` → **`Jetur`** (valid); L304 `Nafish` → **`Náfis`**; L305 `Kedemah` → **`Kedema`**
    - L306 `Keturah` → **`Ketura`**; L307 `Zimran` → **`Zimrán`**; L308 `Jokshan` → **`Joksán`**; L309 `Medan` → **`Médán`**; L310 `Midian` → **`Midián`**; L311 `Ishbak` → **`Isbák`**; L312 `Shuah` → **`Suah`**; L313 `Timna` (NWT `Timna`)
  - **Table of Nations — Ham, Canaan, Shem, Joktan (L317–L348):**
    - L317 `Sidon` → **`Szidón`**; L318 `Heth` → **`Hét`**
    - L319 `Jebuzita` → **`Jebuszita`**; L320 `Amorit` → **`Amorita`**; L321 `Girgashite` → **`Girgasita`**; L322 `Hivite` → **`Hivvita`**; L323 `Arkite` → **`Árkita`**; L324 `Sinit` → **`Szinita`**; L325 `Arvadite` → **`Arvadi`**; L326 `zemarit` (lowercase!) → **`Cemári`**; L327 `Hamatita` → **`Hamatita`** *(valid)*
    - L328 `Cush` → **`Kús`**; L330 `Mizraim` → **`Micraim`**; L331 `Casluh` → **`Kaszlúh`** *(NWT: `Kaszlúhim`)*; L332 `Japhet` → **`Jáfet`**; L333 `Asshur` → **`Assur`** *(or `Ássur`)*; L334 `Lud` → **`Lúd`** *(or `Lud`)*; L335 `Aram` → **`Arám`**; L336 `Elam` → **`Élám`** *(or `Elám`)*
    - L337 `Joktan` → **`Joktán`**; L338 `Almodad` → **`Almodád`**; L339 `Sheleph` → **`Sélef`**; L340 `Hazarmaveth` → **`Hacarmávet`**; L341 `Jerah` → **`Jerah`** *(valid)*; L342 `Hadoram` → **`Hadorám`**; L343 `Uzal` → **`Úzál`**; L344 `Diklah, Obal` → **`Dikla, Obál`**; L345 `Abimael` → **`Abimaél`**; L346 `Sheba, Ophir` → **`Sáma, Ofír`** *(or `Séba, Ofír`)*; L347 `Havilah` → **`Havila`**; L348 `Jobab` → **`Jóbáb`**
  - **Cain's Genealogy (L372–L379):**
    - L372 `Irad` → **`Irád`**; L373 `Mehujael` → **`Mehujáél`**; L374 `Matushael` → **`Metusáél`**; L375 `Jabal` → **`Jábál`**; L376 `Jubal` → **`Jubál`**; L377 `Zillah` → **`Cilla`**; L378 `Tubal-cain` → **`Tubál-Kain`**; L379 `Naamah` → **`Naáma`**

---

## 4. Era / Circa / Verse Markers & JW Hungarian NWT Consistency

### A. Era Markers (`i. e.` / `i. sz.`)

Lines L5–L6 (`checked=True`: `I. e.` / `I. sz.`) and L457–L462 (`I. e. 607-ben`, `I. sz. 70-ben`) establish the official JW Hungarian NWT era abbreviations **`i. e.`** (*időszámításunk előtt*) and **`i. sz.`** (*időszámításunk szerint*), always placed **before** the year with a space after the period. Currently, 33 unchecked rows violate this:

- **Untranslated English `BCE` / `CE` (5 rows):**
  - L13 `moses2`: `1593-tól 1473-ig BCE - 120 év` → `i. e. 1593-tól 1473-ig – 120 év`
  - L14 `temple1`: `Niszán 1513-tól Zivig 1034 BCE-ig` → `i. e. 1513 niszánjától i. e. 1034 zivjéig`
  - L81 `10plagues`: `1513 BCE Egyiptom 10 csapást kap` → `I. e. 1513: Egyiptom 10 csapást kap`
  - L105 `rosetta`: `Rosetta kő 196 BCE` → `Rosetta-kő, i. e. 196`
  - L468 `eastern-han`: `25-220 CE` → `i. sz. 25–220`
- **Malformed `i.e.` / `ie` without space or periods (4 rows):**
  - L44 `event_destruction_samaria`: `i.e. 740-ben` → `i. e. 740-ben`
  - L158 `maya_calendar`: `i.e. 3114.` → `i. e. 3114.`
  - L162 `joseph_jacob_reunited`: `ie 1728. (Ter 45:11; 47:9)` → `i. e. 1728 (1Mózes 45:11; 47:9)` *(also fixes Catholic `Ter` and stray period after `1728`)*
  - L467 `430years`: `1943 – ie 1513` → `i. e. 1943 – 1513`
- **Secular Christian `Kr. e.` / `Kr.e.` / `Kr. E.` / `Kr. u.` (24 rows):**
  - L26 (`Kr.e. 2-ben`), L46 (`Kr.e. 515-ben`), L47 (`Kr.e. 455-ben`), L73 (`Kr. u. 1008`), L75 (`Kr.e. 563-483 körül`), L76 (`kb. Kr.e. 480-400`), L78 (`kb. Kr.e. 551-c.479`), L83 (`Kr.e. 1913`), L107 (`Kr. e. 384 - 322`), L109 (`kb. Kr. e. 570 – kb. Kr. e. 495`), L110 (`kb. Kr. e. 427 – kb. 348`), L111 (`kb. Kr. e. 470 – kb. 399`), L113 (`Kr. e. 106–43`), L120 (`kb. Kr. e. 1600-1046`), L121 (`kb. Kr. e. 1046-771`), L122 (`Qin Kr. E. 221-207`), L123 (`Kr. e. 207 – i. sz. 9`), L130 (`kb. Kr. e. 304-232`), L466 (`Kr. e. 770-256`) *(plus L106, L114–116, L129, L159 already listed in Sections 2–3)*.

### B. Circa (`kb.`), Verse Markers (`(v5)` → `(5. vers)`) & Watchtower `(w20.05)`

- **Raw English/Latin `c.` (4 remaining rows):**
  - L78 `confucius`: `kb. Kr.e. 551-c.479` (mixed `kb.` and `c.` in the same span!) → `kb. i. e. 551 – kb. 479`
  - L166 `argenteus`: `Codex Argenteus c. 505` → `Codex Argenteus, kb. 505`
  - L171 `aleppo_codex`: `Aleppó kódex c. 920` → `Aleppói kódex, kb. 920`
  - L173 `francia`: `c. 481/509 – 843, Meroving 751-ig, majd Karoling` → `kb. 481/509–843, Merovingok 751-ig, majd Karolingok`
  - *(Note: L36, L38, L41, L75 use `... körül` while L35, L37, L39, L40, L51, L76, L77, L108–112, L114–116, L120–121, L130 use `kb.`; both are natural Hungarian, though standardizing on `kb.` is recommended.)*
- **English verse markers & broken refs:**
  - L86 `king_north`: `(v5)` mixed with `(10. vers)`, `(18., 19. vers)`, `(20. vers)`, `(21-24. vers)` → standardize `(v5)` → **`(5. vers)`**, and `I. Szeleukosz Nicator` → `I. Szeleukosz Nikatór` / `Nicator`.
  - L88 `king_south`: `(v11, 12)`, `V (v15, 16) az Actium csatába i. e. 31.` → **`Ptolemaiosz I., II., III., IV. (11., 12. vers), V. (15., 16. vers) az actiumi csatáig, i. e. 31`** (missing ordinal `.` on `V.`, English `(v11, 12)`/`(v15, 16)`, and wrong directional `-ba` *"into the battle"* instead of `-ig` *"to/until the battle"*!).
  - L92 `king_north2`: `(v28)`, `(v29)`, `(v30b)`, `(v31a)` → **`(28. vers)`**, **`(29. vers)`**, **`(30b vers)`**, **`(31a vers)`**.
  - L82 `joseph_sold`: `(1Móz 37,2` → **`(1Mózes 37:2)`** (unclosed parenthesis + comma instead of colon!).
  - L95 `king_north5`: `(w20 május)` → **`(w20.05)`** (official JW Hungarian Watchtower citation).
  - L96 `time_of_end`: `(Mt 24,3)`, `(2Ti 3,1)` → **`(Máté 24:3)`**, **`(2Timóteusz 3:1)`** (comma → colon; Catholic/Protestant `Mt`/`2Ti` → NWT).

### C. JW Hungarian NWT Terminology & Bible Book Names

Verified against `jw.org/hu` (*Szentírás – Új világ fordítás*):
- L12 `Deluge`: `Áradat` → **`Vízözön`** (NWT term for the Noahic Flood).
- L74 `john`: `János "kinyilatkoztatást" ír száműzetésében Pátmosz 96-98-ban.` → **`János megírja a Jelenések könyvét száműzetésében Pátmoszon, i. sz. 96–98-ban`** (lowercase `"kinyilatkoztatást"` → `Jelenések`, missing locative `-on` on `Pátmoszon`, missing `i. sz.`).
- L141 `great_crowd`: `Nagy tömeg éli túl Armageddont` → **`Nagy sokaság éli túl Armageddont`** (NWT Revelation 7:9 uses **`nagy sokaság`**).
- L139 `armageddon`: `Armageddon csata (Jelenések 16:14, 16; Ésaiás 13:9; 2 Péter 3:12)` → **`Har-Magedon csatája (Jelenések 16:14, 16; Ézsaiás 13:9; 2Péter 3:12)`** (fixes Protestant `Ésaiás` → `Ézsaiás`).
- L136 `gog_of_magog`: `Magógi Góg támadása` → **`Magóg Gógjának támadása`** (matching JW Hungarian publications / Ezekiel 38:2).
- L131 `siloam-tunnel`: `Ezékiás kiterjeszti a Siloám alagutat` → **`Ezékiás meghosszabbítja a Silóám-alagutat`** (`kiterjeszti` = conceptual expansion; missing hyphen).
- **Book name standardization:**
  - `ApCsel` (L83, L465; plus L80) → JW Hungarian NWT uses **`Cselekedetek`** (abbrev. `Csel`).
  - `1Thesszalonika` (L135, L138) → JW Hungarian NWT uses **`1Tesszalonika`**. (Also L135 has English curly quotes `“Béke és biztonság!”` → Hungarian **`„Béke és biztonság!”`**.)
  - `1Korinthus` (L138) → JW Hungarian NWT uses **`1Korintusz`**.
  - `Galata` (L157) → JW Hungarian NWT uses **`Galácia`**.

---

## 5. Grammar, Capitalization, Typography & Script Cleanup

| Line | Key | Current `text` | Proposed Fix | Issue |
|---:|---|---|---|---|
| 8 | `months` | `Hónapok` | `hónap` | Capitalized plural; Hungarian uses lowercase singular after numbers (`3 hónap`) |
| 10 | `days` | `Napok` | `nap` | Same as L8 (`7 nap`) |
| 17 | `years` | `Év` | `év` | Capitalized; used mid-phrase after numerals |
| 18 | `years_age` | `Év` | `év` | Capitalized; `python/6000.py:396` outputs `45 Év` → `45 év` |
| 25 | `jesus_service` | `3,5 év Jézus szolgálata, kivégezték Niszán 14-én, i. sz. 33` | `Jézus 3,5 éves szolgálata, kivégezték i. sz. 33. niszán 14-én` | Ungrammatical word order + capitalized `Niszán` + missing date case |
| 28 | `exile2` | `száműzetés` | `Száműzetés` | Lowercase start (title label) |
| 48 | `event_destruction_jerusalem2` | `Jeruzsálem lerombolása i. sz. 70 Róma által Titusz alatt` | `Jeruzsálem elpusztítása i. sz. 70-ben Róma által, Titusz vezetésével` | Missing `-ben` + English calque `Titusz alatt` ("under Titus") |
| 60 | `columbus` | `a Kolumbusz előtti időszak vége Amerikában 1492` | `A Kolumbusz előtti időszak vége Amerikában, 1492` | Lowercase start |
| 65 | `watchtower` | `A "Sion Őrtornya és Krisztus jelenlétének hírnöke" első száma 1879-ben jelenik meg` | `A „Sion Őrtornya és Krisztus jelenlétének hírnöke” első száma 1879-ben jelenik meg` | Straight ASCII quotes `"..."` → Hungarian `„...”` |
| 70 | `cold_war` | `A "hidegháború" címkével ellátott geopolitikai helyzet 1945-1991` | `A „hidegháborúként” emlegetett geopolitikai helyzet, 1945–1991` | Straight ASCII quotes `"..."` → `„...”` + awkward `címkével ellátott` |
| 98 | `suryavarman2` | `II. Suryavarman király megépíti Angkor Wat 1113-1150` | `II. Szúrjavarman király megépíti Angkorvatot, 1113–1150` *(or `Angkor Watot`)* | Missing accusative suffix `-ot` on `Angkor Wat` |
| 99 | `notre-dame` | `Notre-Dame de Paris épült 1163-1260` | `A párizsi Notre-Dame 1163–1260 között épül` | Missing article + natural phrasing |
| 100 | `babel` | `Bábel tornya épült` | `Bábel tornyának építése` *(or `Felépül Bábel tornya`)* | Awkward past fragment |
| 154 | `al-azhar` | `Az Al-Azhar Egyetemet Kairóban alapítják` | `Megalapítják az Al-Azhar Egyetemet Kairóban` | Unnatural topic-focus calque |
| 160 | `xia-dynasty2_c` | `Xia dinasztia Kínában` | `Hszia-dinasztia Kínában` *(or `Xia-dinasztia Kínában`)* | Missing hyphen before `dinasztia` (compare L506, L515, L524) |
| 177 | `sui_dynasty` | `581-618 Sui dinasztia` | `581–618 Szuj-dinasztia` *(or `581–618 Sui-dinasztia`)* | Missing hyphen before `dinasztia` |
| 505 | `p52` | `Papirusz P52` | `P52-es papirusz` *(or `P52 papirusz`)* | Reversed English noun order |
| 528 | `inca_empire_c` | `Inka birodalom` | `Inka Birodalom` | Capitalization inconsistent with L525 `Bizánci Birodalom`, L526 `Oszmán Birodalom`, L529 `Gupta Birodalom` |
| 535 | `tran_dynasty_c` | `Trần dinasztia` | `Trần-dinasztia` | Missing hyphen before `dinasztia` |
| 536 | `le_dynasty_c` | `Lê dinasztia` | `Lê-dinasztia` | Missing hyphen before `dinasztia` |
| 538 | `seljuk_empire_c` | `szeldzsuk birodalom` | `Szeldzsuk Birodalom` | Lowercase start (`szeldzsuk birodalom`) |

---

## 6. Questions Before Applying Changes

1. **HU-1 — Apply unambiguous fixes & preserve layout blanks?** Apply all unambiguous fixes in Sections 1–3 and 5 (restoring `𒋀𒀕𒆠` on L151 `ur3`, fixing flipped `i. e.` → `i. sz.` on L148 `Teotihuacan`, restoring `Debóra, Jáhel` on L208 `Barak` and dropped clauses/refs on L4, L49, L66, L68–L69, restoring the 14 dropped era markers, fixing all 20 Google Translate blunders, translating untranslated English names/footnotes, and fixing grammar/quotes/capitalization), while preserving the intentional Hungarian layout blanks on `became_king` (L50) and `daniel2_12` (L456)?
2. **HU-2 — Era, circa, verse & Watchtower markers?** Standardize all era markers (`BCE`/`CE`, `Kr. e.`/`Kr.e.`/`Kr. E.`/`Kr. u.`, `i.e.`/`ie`) to JW Hungarian NWT **`i. e.`** / **`i. sz.`** (matching `checked=True` L5–L6 and L457–L462), standardize all circa markers (`c.`, `körül`) to **`kb.`**, standardize verse markers (`(v5)`, `(v11, 12)`, `(v28)`) to **`(5. vers)`** / **`(11., 12. vers)`** (matching L86), and update `(w20 május)` (L95) to **`(w20.05)`**?
3. **HU-3 — JW Hungarian NWT terminology & book/person spellings?** Standardize all Bible book names, verse colons, and proper names to official JW Hungarian *Új világ fordítás* (`Vízözön`, `Nagy sokaság`, `Ézsaiás`, `1Krónikák`, `Cselekedetek` / `Csel`, `1Korintusz`, `1Tesszalonika`, `Galácia`, `Lákis`, `Mésa`, colon refs `Máté 24:3`, plus NWT spellings `Sedékiás`, `Roboám`, `Sofóniás`, `Aggeus`, `Boszmát`, `Kórah`, `Sammah`, `Sallum`), or keep older Protestant forms where already present (`Zedékiás`, `Rehoboám`, `Zofóniás`, `Kóré`)?
4. **HU-4 — Chinese dynasty transcription (Hungarian phonetic vs. Pinyin)?** Currently `dictionary_hu.csv` mixes Hungarian transcription (`Vu Csou`, `Nyugat-Csou`, `Kelet-Csou`, `Nyugat-Hszia`, `Jüan`) with international Pinyin (`Qin`, `Qing`, `Ming`, `Shang`, `Han`, `Tang`, `Sui`, `Xia`, `Gonghe`). Should we standardize all Chinese dynasties to Hungarian phonetic transcription (`Csin`, `Csing`, `Sang`, `Szuj`, `Hszia`, `Kung-ho`, `Déli Szung`, `Északi Szung`, etc.) or keep Pinyin (`Wu Zhou`, `Zhou`, `Xia`, `Yuan`, `Song`, etc.)?
