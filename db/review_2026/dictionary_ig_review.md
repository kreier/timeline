# Audit & Proposed Fixes for `db/dictionary_ig.csv` (Branch `6.12`)

## Applied Status (2026-12-02, branch `6.12`)

- **Updated rows:** **312** active rows in `db/dictionary_ig.csv` (strictly column `text`; header, 33 `deprecated` rows, and all non-`text` columns preserved unchanged).
- **Confirmed conventions applied:**
  - **IG-1 (Era markers — user override):** Standardized all active era markers across the entire file—including `L5` (`T.O.N.K.`), `L6` (`O.N.K.`), `L457–L463` (already `T.O.N.K.`/`O.N.K.`), and all prose/span rows—to **`T.O.N.K.`** and **`O.N.K.`** per JW Igbo NWT Appendix B (`jw.org/ig`), removing stray `O.A.` on `L30`, `L31`, `L77`, and `L145`.
  - **IG-2 (Circa & verse markers):** Standardized all 23 raw `c.`/`c` markers to **`ihe dị ka`** and verse markers in `L86`, `L88`, `L92` to **`(ama. ...)`**.
  - **IG-3 (Biblical proper names & footnotes):** Updated all unadapted/partially adapted biblical proper-name and footnote rows in `L184–L434` (including `L208` `Berak, Debọra, Jel`, `L282` `Shama`, `L315` `Ham`, `L333` `Ashọ`, `L346` `Shiba, Ofa`, `L351` `Aram_fn`, `L420` `Shalọm`, and `L353–L369`) to JW Igbo NWT spellings, and fixed `L452` (`Ndi` → `Ndị`). Kept `checked=True` `L182`, `L187`, `L195` untouched.
  - **IG-4 (Titles & compact labels):** Applied the review's recommendations for `L65` (`watchtower`), `L67` (`gilead_school`), `L70` (`cold_war` → `“Agha Oyi”`), and `L95` (`king_north5` → `(w20 Mee)`).
- **Verification:** Passed (573 lines, 15 columns per row, LF line endings, 0 ZWSP/non-NFC, 3/3 cuneiform parity on `gilgamesh`/`ur3`/`hammurabi`, `Barak` `L208` includes Deborah & Jael, 0 stray `T.O.A.`/`O.A.`/`BC`/`c.`/`(v)` leftovers on active rows).

## Summary of Findings

Out of 539 active translatable rows in [dictionary_ig.csv](../dictionary_ig.csv) (572 total data rows; 33 `deprecated`), **78** are marked `checked=True` (including `L2`, `L5`, `L181–L203` Genesis patriarchs, `L435–L463` Daniel 2 diagram/dates, and `L471–L496` numeric empire/dynasty spans).

Mechanical & structural verification across all 539 active rows confirmed:
- **File & Unicode integrity:** LF line endings, 15 columns on every row, **0** zero-width spaces (`\u200b`/`\ufeff`/`\u200c`/`\u200d`), **0** non-NFC decomposed strings, and **0** cross-script homoglyphs.
- **Cuneiform parity:** All three Sumerian cuneiform entries (`gilgamesh` L117, `ur3` L151, `hammurabi` L152) match `english` byte-for-byte.
- **Intentional layout choices preserved:**
  - `became_king` (L50 `ghọrọ eze mgbe ọ dị afọ`) + empty `age_kings` (L19 `' '`) works intentionally with `python/6000.py` (`ghọrọ eze mgbe ọ dị afọ 25`).
  - `daniel2_4`–`daniel2_5` (L448–L449, `checked=True`) and `daniel2_10`–`daniel2_12` (L454–L456, `checked=True`) intentionally reorder clauses across adjacent diagram lines in Igbo (`Briten na Amerịka / chịwara ụwa malite / n’oge Agha Ụwa nke Mbụ`).

Across the remaining unchecked rows (plus consistency items on `checked=True` `L5`, `L452`, `L457–L463`), **307 active rows** are flagged (**163** prose, historical, footnote, and era/circa/verse rows + **144** standalone biblical proper-name rows in L184–L434):

| Issue Category | Flagged Active Rows | Key Examples |
|---|---:|---|
| **1. Critical factual, dropped-content, copy-paste & German-spelling bugs** | 13 | `millennium` (L140): **`otu narị afọ`** (100 years — 10× off!) instead of **`otu puku afọ`** (1,000 years); `Ham` (L315): **`apata ụkwụ ezi`** ("pork leg/pig thigh"); `Asshur` (L333): **`Asụsụ`** ("language"); `Aram_fn` (L351): **`Ndị Ara`** ("mad people / lunatics"); `Sheba_Ophir` (L346): **`Ofia`** ("bush/forest"); `Barak` (L208): **dropped Deborah & Jael**; `wulfila` (L534): dropped `Wulfila`; `tran_dynasty_c` (L535): dropped `Trần`; `vandals_c` (L539): **`Ndị na-emebi ihe`** ("destroyers"); `Shammah` (L282) & `Shallum` (L420): German `Sch-` spelling |
| **2. Severe Google Translate blunders** | 27 | `king_south_light_c` (L163): **`Southern Ngbandi`** (hallucinated Congolese ethnic group!); `69weeks` (L15) & `cornelius` (L59): active **`mere baptizim`** instead of passive **`e mere ... baptizim`**; `rome2` (L41): **`2 Timoti dere, Pọl gburu`** ("2 Timothy wrote, Paul killed"!); `jesus_service` (L25) & `joseph_sold` (L82): active **`gburu`** / **`Josef rere`**; `sheep_goat` (L137): **`Ekpere`** ("Prayer" — missing space in `E kpere`); `columbus` (L60): **`tupu Columbia`** ("before Colombia"); `maya_classic_c` (L146): **`oge kpochapụwo`**; `Teotihuacan` (L148): active `pyramid na-ewu`; `maya_calendar` (L158): imperative `Gbakọọ`; `new_world_translation1` (L68): stutter typo **`eweghachighachiri`** |
| **3. Untranslated English prose, titles, dynasties & labels** | 43 | `king_north3` (L93): raw **`North`**; `affliction`/`affliction1` (L83, L101): **`infliction`**; `temple1` (L14): **`to`**; `king_south2` (L90), `king_north2` (L92), `king_north4` (L94), `king_north5` (L95): raw `Anglo-American World Power`, `Germany na Emperor William I`, `Soviet Union`, `Russia`, `(w20 May)`; `new_world_translation2` (L69), `watchtower` (L65), `king_james` (L56), `Athaliah` (L386), `oxyrhynchus` (L504), and 14 Chinese/Islamic/Vietnamese dynasty labels (L506–L540) |
| **4. Era markers, `c.` / `(v5)`, footnotes & JW Igbo NWT consistency** | 200 | **48** era/circa/verse rows: mixed `T.O.A.`/`O.A.`, `OA`/`TOA`, bogus `T.O.E` (L75, L81), raw `BC`/`BCE`/`AD`, `B.C.E.`/`C.E.` (`L5` `checked=True`, `L6`), `T.O.N.K.`/`O.N.K.` (`L457–L463` `checked=True`), hallucinated `O.A.` on WW1/WW2 (L30–L31), raw `c.`/`c ` across 23 rows, raw `(v5)`/`(v11, 12)`/`(v28)` in L86, L88, L92; **8** footnotes (L353–L369); **144** biblical proper names in L184–L434 left in raw English (`128`) or partially adapted (`16`) |
| **5. Grammar, word order, spelling, capitalization & typography** | 24 | Inverted Igbo numeral order `479 afọ`/`110 afọ`/`400 afọ`/`75 afọ`/`430 afọ` (L23, L33, L83, L101, L156, L157); inverted noun-modifier order `Inca alaeze ukwu`/`Seljuk alaeze` (L528, L538); missing `site n'aka` (L44, L48); `Maggọg` → **`Megọg`** (L136); `Ndi` → **`Ndị`** (L452 `checked=True`); stray colon spaces (`4: 5`, `24: 3`, `3: 1` in L45, L96); missing space `OnyeUkwu` (L84); `rue` → `ruo` (L173) |

---

## 1. Critical Factual, Dropped-Content, Copy-Paste & German-Spelling Bugs

| Line | Key | English | Current `text` | Proposed Fix | Issue |
|---:|---|---|---|---|---|
| 4 | `pdf_subject` | Timeline of human history from 4000 B.C.E. to present | `Oge nke ihe a kpọrọ mmadụ` | `Usoro oge nke akụkọ ihe mere eme mmadụ site na 4000 T.O.A. ruo ugbu a` | **Truncated:** dropped "Timeline", "history", and "from 4000 B.C.E. to present" |
| 140 | `millennium` | God’s Kingdom begins its 1000-year reign (Revelation 5:9, 10; 20:4, 6) | `Alaeze Chineke malitere ịchị otu narị afọ ya (Mkpughe 5:9, 10; 20:4, 6)` | `Alaeze Chineke malitere ọchịchị otu puku afọ ya (Mkpughe 5:9, 10; 20:4, 6)` | **10× numeric error:** `otu narị afọ` = **100 years** instead of JW Igbo NWT **`otu puku afọ`** (1,000 years, Mkpughe 20:4) |
| 144 | `holy_roman_empire_c` | Holy Roman Empire – known as Holy Roman Empire of the German Nation after 1512 | `Alaeze Ukwu Rom dị nsọ - mgbe Alaeze Ukwu Rom dị nsọ nke 1512 nke Mba Germany gasịrị` | `Alaeze Ukwu Rom Dị Nsọ – nke a maara dị ka Alaeze Ukwu Rom Dị Nsọ nke Mba Jamanị mgbe 1512 gasịrị` | **Dropped "known as":** garbled clause ("after Holy Roman Empire of 1512...") |
| 208 | `Barak` | Barak, Deborah, Jael | `Barak` | `Berak, Debọra, Jel` | **Dropped Deborah & Jael;** JW Igbo NWT (Ndị Ikpe 4–5) uses `Berak, Debọra, Jel` |
| 282 | `Shammah` | Shammah | `Schammah` | `Shama` | German `Sch-` spelling left in instead of Igbo NWT `Shama` |
| 315 | `Ham` | Ham | `apata ụkwụ ezi` | `Ham` | **Ham homonym trap:** translated as "pork leg / pig thigh" (`jw.org/ig` uses **`Ham`**) |
| 333 | `Asshur` | Asshur | `Asụsụ` | `Ashọ` | **Homonym/phonetic trap:** `Asụsụ` = "language"! JW Igbo NWT uses **`Ashọ`** |
| 346 | `Sheba_Ophir` | Sheba, Ophir | `Sheba, Ofia` | `Shiba, Ofa` | `Ofia` (`Ọhịa`) = "forest/bush"; JW Igbo NWT uses **`Ofa`** (and **`Shiba`**) |
| 351 | `Aram_fn` | 3) Arameans: Hosea 12:12 | `3) Ndị Ara: Hosea 12:12` | `3) Ndị Aram: Hosia 12:12` | **`Ndị Ara`** = "mad people / lunatics"! Plus English `Hosea` → **`Hosia`** |
| 420 | `Shallum` | Shallum | `Schallum` | `Shalọm` | German `Sch-` spelling left in instead of Igbo NWT `Shalọm` |
| 534 | `wulfila` | Wulfila Bible | `Akwụkwọ Nsọ` | `Baịbụl Wulfila` | **Dropped `Wulfila`:** reads only "Holy Bible" |
| 535 | `tran_dynasty_c` | Trần dynasty | `Ọchịchị ndị eze` | `Ọchịchị eze Trần` | **Dropped `Trần`:** reads generically "rule of kings" |
| 539 | `vandals_c` | Vandals | `Ndị na-emebi ihe` | `Ndị Vandal` | **Vandals trap:** translated as modern "destroyers / people who ruin things" instead of the Germanic tribe |

---

## 2. Severe Google Translate Blunders

| Line | Key | English | Current `text` | Proposed Fix | Issue |
|---:|---|---|---|---|---|
| 3 | `pdf_title` | 6,000 Years of Human History — A Timeline | `Afọ 6000 akụkọ ihe mere eme mmadụ na-ahụ anya` | `Afọ 6,000 nke Akụkọ Ihe Mere Eme Mmadụ — Usoro Oge` | **`na-ahụ anya`** = "visible" (from old source *"visualized"*) instead of `Usoro Oge` ("A Timeline") |
| 15 | `69weeks` | Jesus baptized autumn 29 C.E. | `Jizọs mere baptizim n'oge mgbụsị akwụkwọ 29 O.A.` | `E mere Jizọs baptizim n'oge mgbụsị akwụkwọ 29 O.A.` | **Active voice `mere baptizim`** = "Jesus baptized [someone]"; `jw.org/ig` uses impersonal passive **`E mere Jizọs baptizim`** |
| 23 | `temple2` | 479 years until the temple construction – 1 Kings 6:1 | `479 afọ ruo mgbe ụlọ nsọ na-ewu - 1 Ndị Eze 6:1` | `Afọ 479 ruo mgbe e wuru ụlọ nsọ – 1 Ndị Eze 6:1` | Active **`ụlọ nsọ na-ewu`** ("the temple is building") + inverted `479 afọ` |
| 25 | `jesus_service` | 3.5 years of Jesus’ service, executed Nisan 14, 33 C.E. | `Afọ 3.5 nke ozi Jizọs, gburu Nisan 14th, 33 O.A.` | `Afọ 3.5 nke ozi Jizọs, e gburu ya na Naịsan 14, 33 O.A.` | Active **`gburu`** ("killed Nisan 14th") missing passive `e gburu ya` + untranslated `14th` |
| 28 | `exile2` | Exile | `a chụgara n'agha` | `Mkpọrọ n'ala ọzọ` *(or `Nchụpụ`)* | Lowercase verb phrase `"driven away in war"` instead of noun heading |
| 40 | `rome1` | Paul’s first imprisonment in Rome c. 59-61 C.E. | `A tụọ Pọl mkpọrọ mbụ na Rom 59-61 O.A.` | `Mkpọrọ mbụ Pọl nọrọ na Rom ihe dị ka 59-61 O.A.` *(or `A tụrụ Pọl...`)* | Subjunctive **`A tụọ`** ("Let Paul be imprisoned") + dropped `c.` |
| 41 | `rome2` | Paul’s second imprisonment in Rome c. 65 C.E., 2 Timothy written, Paul executed | `Mkpọrọ nke abụọ Pọl na Rom 65 OA, 2 Timoti dere, Pọl gburu` | `Mkpọrọ nke abụọ Pọl nọrọ na Rom ihe dị ka 65 O.A., e dere 2 Timoti, e gburu Pọl` | **Double voice inversion:** **`2 Timoti dere, Pọl gburu`** = "2 Timothy wrote, Paul killed"! Also dropped `c.` & dots in `OA` |
| 51 | `vulgate` | Vulgate completed by Jerome (Latin translation of the Bible) c. 405 C.E. | `Vulgate dechara site Jerome (Latin translation of the Bible) c. 405 O.A.` | `Jerom dechara Vulgate (nsụgharị Baịbụl n'asụsụ Latịn) ihe dị ka 405 O.A.` | Missing passive + untranslated **`(Latin translation of the Bible)`** + `c.` |
| 53 | `erasmus` | Greek text of Christian Greek Scriptures published by Desiderius Erasmus of Rotterdam 1516 | `Ihe odide Grik nke Akwụkwọ Nsọ Grik nke Ndị Kraịst bipụtara Desiderius Erasmus nke Rotterdam 1516` | `Desiderius Erasmus nke Rotterdam bipụtara ederede Grik nke Akwụkwọ Nsọ Grik nke Ndị Kraịst na 1516` | **Subject/object inversion:** reads as if the Greek text published Erasmus |
| 55 | `tyndale` | English Bible translation by Tyndale 1536 | `Nsụgharị Baịbụl Bekee nke Tyndale 1536 sụgharịrị` | `Nsụgharị Baịbụl Bekee nke Tyndale 1536` | Redundant `Nsụgharị ... sụgharịrị` ("Translation ... translated") |
| 59 | `cornelius` | Cornelius baptized at the end of 70 weeks (Daniel 9:24) in 36 C.E. | `Kọnịliọs mere baptizim ná ngwụsị izu 70 (Daniel 9:24) na 36 O.A.` | `E mere Kọnịliọs baptizim ná ngwụsị izu 70 (Daniel 9:24) na 36 O.A.` | **Active voice `mere baptizim`** = "Cornelius baptized [others]"; `jw.org/ig` uses **`E mere Kọnịliọs baptizim`** |
| 60 | `columbus` | End of the pre-Columbian period in the Americas 1492 | `Oge njedebe nke oge tupu Columbia na America 1492` | `Ọgwụgwụ nke oge tupu Columbus abịa n'Amerịka 1492` | **`tupu Columbia`** = "before Colombia" (the country) |
| 68 | `new_world_translation1` | “New World Translation of the Holy Scriptures” released in Manchester, England on June 18, 1960, reintroduces the name Jehovah in many parts of the Bible | `“Nsụgharị Ụwa Ọhụrụ nke Akwụkwọ Nsọ” e wepụtara na Manchester, England na June 18, 1960, eweghachighachiri aha Jehova n’ọtụtụ akụkụ nke Bible` | `“Nsụgharị Ụwa Ọhụrụ nke Akwụkwọ Nsọ” e wepụtara na Manchester, England na Juun 18, 1960, weghachiri aha Jehova n’ọtụtụ akụkụ Baịbụl` | Reduplicated stutter typo **`eweghachighachiri`** (`weghachiri`), plus English `June` / `Bible` |
| 70 | `cold_war` | Geopolitical situation labeled “Cold War” 1945-1991 | `Ọnọdụ geopolitical kpọrọ "Agha Nzuzo" 1945-1991` | `Ọnọdụ ndọrọ ndọrọ ọchịchị mba ụwa a kpọrọ “Agha Oyi” 1945-1991` *(or `“Agha Nzuzo”`)* | Untranslated `geopolitical` + `"Agha Nzuzo"` literally means "Secret War" rather than "Cold War" (`Agha Oyi`) |
| 71 | `codex_sinaiticus` | Codex Sinaiticus written | `Codex Sinaiticus dere` | `E dere Codex Sinaiticus` | Active **`dere`** ("Codex Sinaiticus wrote") instead of passive `E dere` |
| 72 | `codex_vaticanus` | Codex Vaticanus written | `Codex Vaticanus dere` | `E dere Codex Vaticanus` | Same active-voice error as L71 |
| 82 | `joseph_sold` | Joseph sold as a slave at the age of 17 – Gen 37:2 | `Josef rere dị ka ohu mgbe ọ dị afọ 17 - Gen 37:2` | `E rere Josef dị ka ohu mgbe ọ dị afọ 17 – Jen 37:2` | **Active voice `Josef rere`** = "Joseph sold [someone] as a slave" + English `Gen` |
| 115 | `lachish_reliefs` | Lachish reliefs c. 681 B.C.E. | `Lachish reliefs c. 681 T.O.A.` | `Ihe a tụrụ atụ nke Lekish ihe dị ka 681 T.O.A.` | Untranslated `Lachish reliefs` + `c.` (`jw.org/ig` spells Lachish **`Lekish`** / `Lakis`) |
| 132 | `Angloamerica2` | The Anglo-American World Power is symbolized by the feet of iron mixed with clay in the prophecy in Daniel 2:33, 41-43 | `Anglo-American na-anọchi anya ụkwụ ígwè gwakọtara ụrọ na amụma dị na Daniel 2:33, 41-43` | `E ji ụkwụ ígwè a gwakọtara ụrọ nọchite anya Ike Ọchịchị Ụwa nke Briten na Amerịka n'amụma dị na Daniel 2:33, 41-43` | Dropped **`World Power`** + inverted voice (`na-anọchi anya` = "symbolizes" instead of "is symbolized by") |
| 137 | `sheep_goat` | Earth’s inhabitants are judged, separating sheep and goats (Matthew 25:31-33) | `Ekpere ndị bi n’ụwa ikpe, na-ekewa atụrụ na ewu (Matiu 25:31-33)` | `E kpere ndị bi n’ụwa ikpe, na-ekewa atụrụ na ewu (Matiu 25:31-33)` *(or `A ga-ekpe...`)* | Missing space turns **`E kpere ... ikpe`** ("were judged") into **`Ekpere`** ("Prayer")! |
| 146 | `maya_classic_c` | Maya civilization – Classic period | `Mmepeanya Maya - oge kpochapụwo` | `Mmepeanya Maya – oge Klasik` *(or `oge ochie kachasị mma`)* | **`kpochapụwo`** is a GT mistranslation of "Classic" (literally "wiped out" / literary classic) |
| 148 | `Teotihuacan` | Largest city in the Americas, pyramids built c. 200 C.E. | `Obodo kasị ukwuu n'Amerịka, pyramid na-ewu ihe dị ka afọ 200 O.A.` | `Obodo kasị ukwuu n'Amerịka, e wuru pyramid ihe dị ka 200 O.A.` | Active **`pyramid na-ewu`** ("pyramids are building") instead of passive `e wuru pyramid` |
| 158 | `maya_calendar` | Calculated beginning of Maya calendar August 11, 3114 B.C.E. | `Gbakọọ mmalite nke kalenda Maya August 11, 3114 T.O.A.` | `Mmalite kalenda Maya a gbakọrọ na Ọgọst 11, 3114 T.O.A.` | Imperative **`Gbakọọ`** ("Calculate!") instead of passive participle `a gbakọrọ` + English `August` |
| 163 | `king_south_light_c` | King of the South from Daniel 11 | `Southern Ngbandi - Daniel 11` | `Eze Ndịda – Daniel 11` *(or `Eze Ndịda site na Daniel 11`)* | **Severe hallucination:** **`Ngbandi`** is an unrelated Congolese ethnic group/language! |
| 165 | `daniel2_iron_c` | Iron legs from Daniel 2 | `Iron ụkwụ si Daniel 2` | `Ụkwụ ígwè site na Daniel 2` | Untranslated `Iron` + reversed English modifier order (`Iron ụkwụ`) |
| 503 | `nicaea1` | First Council of Nicaea | `Mbụ Council nke Nicaea` | `Nzukọ Mbụ nke Nicaea` | Untranslated `Council` + broken word order (`Mbụ` before noun) |
| 537 | `revival_le_dynasty_c` | Trịnh lords and Nguyễn lords | `Trinh lords na Nguyễn nwe` | `Ndị ọchịchị Trịnh na ndị ọchịchị Nguyễn` | `lords` untranslated; second `lords` mistranslated as verb **`nwe`** ("own/possess") |

---

## 3. Untranslated English Prose, Titles, Dynasties & Labels

43 active rows leave English words, titles, or dynasty labels untranslated (excluding items already listed in Sections 1–2):

| Line | Key | English | Current `text` | Proposed Fix |
|---:|---|---|---|---|
| 14 | `temple1` | Nisan 1513 B.C.E. to Ziv 1034 B.C.E. | `Nisan 1513 T.O.A. to Ziv 1034 T.O.A.` | `Nisan 1513 T.O.A. ruo Ziv 1034 T.O.A.` |
| 54 | `luther` | Luther Bible translation in September 1522 | `Nsụgharị Baịbụl Luther na September 1522` | `Nsụgharị Baịbụl Luther na Septemba 1522` |
| 56 | `king_james` | King James Bible 1611 | `King James Bible 1611` | `Baịbụl King James 1611` |
| 61 | `declaration_independence` | Declaration of Independence of 13 colonies in America 1776 | `Nkwupụta nke nnwere onwe nke 13 colonies na America 1776` | `Nkwupụta nnwere onwe nke mba 13 nọ n'okpuru ọchịchị n'Amerịka 1776` |
| 65 | `watchtower` | First issue of “Zion’s Watch Tower and Herald of Christ’s Presence” published in 1879 | `E bipụtara mbipụta mbụ nke "Zion's Watch Tower and Herald of Christ's Presence" na 1879` | `E bipụtara mbipụta mbụ nke “Ụlọ Nche Zayọn na Onye Na-ekwupụta Ọnụnọ Kraịst” na 1879` *(or retain English title in quotes)* |
| 69 | `new_world_translation2` | Revised “New World Translation of the Holy Scriptures” released at annual meeting 2013, optimized to be used digitally and online | `Revised "New World Translation of the Holy Scriptures" wepụtara na nzukọ kwa afọ 2013, kachasị mma iji mee ihe na dijitalụ na ntanetị` | `E wepụtara “Baịbụl Nsọ—Nsụgharị Ụwa Ọhụrụ” e degharịrị edegharị na nzukọ kwa afọ 2013, nke e mere ka ọ dị mfe iji na kọmputa na n'ịntanetị` |
| 76 | `buddha2` | Buddha alternatively c. 480-400 B.C.E. | `Buddha alternatively c. 480-400 T.O.A.` | `Buddha n'ụzọ ọzọ ihe dị ka 480-400 T.O.A.` |
| 79 | `hijrah` | Hijrah – Journey from Mecca to Medina, July 16, 622 | `Hijrah - Njem Mecca ka Medina 16 July 622` | `Hijrah – Njem site na Mecca gaa Medina, Julaị 16, 622` |
| 83 | `affliction` | 400-year affliction (Acts 7:6) – Ishmael 1913 B.C.E. | `400 afọ infliction (Ọrụ 7:6) - Ishmael 1913 T.O.A` | `Mmekpa ahụ́ nke afọ 400 (Ọrụ 7:6) – Ishmel 1913 T.O.A.` |
| 90 | `king_south2` | British Empire 1870, Anglo-American World Power since 1914 | `Alaeze Ukwu Britain 1870, Anglo-American World Power kemgbe 1914` | `Alaeze Ukwu Briten 1870, Ike Ọchịchị Ụwa nke Briten na Amerịka kemgbe 1914` |
| 92 | `king_north2` | Germany with Emperor William I 1871 (v28), 1914 (v29), 1935 (v30b), 1939 (v31a) | `Germany na Emperor William I 1871 (v28), 1914 (v29), 1935 (v30b), 1939 (v31a)` | `Jamanị ya na Eze Ukwu William Mbụ 1871 (ama. 28), 1914 (ama. 29), 1935 (ama. 30b), 1939 (ama. 31a)` |
| 93 | `king_north3` | North | `North` | `Ugwu` |
| 94 | `king_north4` | Soviet Union 1945-1991 (Daniel 11:32-39, 40b, 41) | `Soviet Union 1945-1991 (Daniel 11:32-39, 40b, 41)` | `Sọviet Yuniọn 1945-1991 (Daniel 11:32-39, 40b, 41)` |
| 95 | `king_north5` | Russia since 2017 (w20 May) | `Russia kemgbe 2017 (w20 May)` | `Rọshịa kemgbe 2017 (w20 Mee)` |
| 101 | `affliction1` | 400-year affliction | `400 afọ infliction` | `Mmekpa ahụ́ nke afọ 400` |
| 106 | `Herodotus` | Herodotus c. 484–425 B.C.E., writes The Histories | `Herodotus c. 484 - c. 425 BC, na-ede The Histories` | `Herodotus ihe dị ka 484 – 425 T.O.A., dere Akụkọ Ihe Mere Eme` |
| 119 | `gregorian` | Gregorian calendar 1582 | `Gregorian calender 1582` | `Kalenda Gregorian 1582` |
| 147 | `maya_postclassic_c` | Maya civilization – Postclassic period | `Mmepeanya Maya - oge postclassic` | `Mmepeanya Maya – oge Postclassic` *(or `oge sochiri oge ochie`)* |
| 159 | `xia-dynasty2` | c. 2070 – c. 1600 B.C.E.; era first alluded to during the Western Zhou period | `c. 2070 - c. 1600 BC, mbụ kwuru n'oge Western Zhou oge` | `ihe dị ka 2070 – ihe dị ka 1600 T.O.A.; e bu ụzọ kwuo maka ya n'oge Ọdịda Anyanwụ Zhou` |
| 160 | `xia-dynasty2_c` | Xia dynasty in China | `Xia Dynasty na China` | `Ọchịchị eze Xia na China` |
| 161 | `tres_zapotes` | September 3rd, 32 B.C.E. | `Septemba 3rd, 32 T.O.A.` | `Septemba 3, 32 T.O.A.` |
| 172 | `vandals` | Kingdom of the Vandals and Alans 435 – 534 | `Alaeze nke Vandals na Alans 435 – 534` | `Alaeze nke ndị Vandal na ndị Alan 435 – 534` |
| 173 | `francia` | c. 481/509 – 843, Merovingian until 751, then Carolingian | `c. 481/509 – 843, Merovingian rue 751, emesia Carolingian.` | `ihe dị ka 481/509 – 843, Merovingian ruo 751, emesia Carolingian` *(also typo `rue` → `ruo`, stray `.`)* |
| 179 | `tribulation` | The Great Tribulation (Mark 13:19; Daniel 12:1; Matt 24:21, 22) | `Oké Mkpagbu ahụ (Mak 13:19; Daniel 12:1; Matt 24:21, 22)` | `Oké Mkpagbu ahụ (Mak 13:19; Daniel 12:1; Mat 24:21, 22)` |
| 386 | `Athaliah` | Queen Athaliah | `Queen Athaliah` | `Eze Nwaanyị Atalaya` |
| 504 | `oxyrhynchus` | Oxyrhynchus Papyri | `Oxyrhynchus Papyri` | `Akwụkwọ Papyrus Oxyrhynchus` |
| 506 | `qing-dynasty_c` | Qing dynasty | `Qing dynasty` | `Ọchịchị eze Qing` |
| 507 | `ming-dynasty_c` | Ming dynasty in imperial China | `Ming dynasty na alaeze ukwu China` | `Ọchịchị eze Ming na China oge ochie` |
| 509 | `southern-song_c` | Southern Song | `Southern Song` | `Ndịda Song` |
| 510 | `northern-song_c` | Northern Song | `Northern Song` | `Ugwu Song` |
| 511 | `western-xia_c` | Western Xia | `Western Xia` | `Ọdịda Anyanwụ Xia` |
| 515 | `shang-dynasty_c` | Shang dynasty | `Shang Dynasty` | `Ọchịchị eze Shang` |
| 516 | `western-zhou_c` | Western Zhou | `Western Zhou` | `Ọdịda Anyanwụ Zhou` |
| 517 | `eastern-zhou_c` | Eastern Zhou | `Eastern Zhou` | `Ọwụwa Anyanwụ Zhou` |
| 518 | `western-han_c` | Western Han | `Western Han` | `Ọdịda Anyanwụ Han` |
| 519 | `eastern-han_c` | Eastern Han | `Eastern Han` | `Ọwụwa Anyanwụ Han` |
| 522 | `northern-dynasties_c` | Northern dynasties | `Northern Dynasties` | `Ọchịchị eze ndị dị n'Ugwu` |
| 523 | `southern-dynasties_c` | Southern dynasties | `Southern Dynasties` | `Ọchịchị eze ndị dị na Ndịda` |
| 524 | `tang-dynasty2_c` | Tang dynasty | `Tang Dynasty` | `Ọchịchị eze Tang` |
| 531 | `Abbasid_c` | Abbasid Caliphate | `Abbasid Caliphate` | `Ọchịchị Caliphate Abbasid` |
| 532 | `Mamluk_c` | Mamluk Sultanate | `Mamluk Sultanate` | `Ọchịchị Sultanate Mamluk` |
| 536 | `le_dynasty_c` | Lê dynasty | `Lê usoro eze` | `Ọchịchị eze Lê` |
| 540 | `lombard_c` | Lombard Kingdom | `Obodo Lombard` | `Alaeze Lombard` |

---

## 4. Era Markers, Circa / Verse Markers, Footnotes & JW Igbo NWT Consistency

### A. Era Markers (`T.O.A.`/`O.A.` vs. `T.O.N.K.`/`O.N.K.`), Circa (`c.`) & Verse (`(v5)`) — 48 rows

Verification on `jw.org/ig` shows **both** era conventions in Igbo JW publications:
- **`T.O.A.` / `O.A.`** (*Tupu Oge A* / *Oge A*, equivalent to `B.C.E.` / `C.E.`): used in current `jw.org/ig` articles (e.g., `29 O.A.`, `33 O.A.`, `36 O.A.`, `1913 T.O.A.`, `1513 T.O.A.`) and in the majority of unchecked rows in this file.
- **`T.O.N.K.` / `O.N.K.`** (*Tupu Oge Ndị Kraịst* / *Oge Ndị Kraịst*): used in older Igbo JW literature and on `checked=True` rows **L457–L463** (`607 T.O.N.K.` .. `1914-1918 O.N.K.`).
- Meanwhile, **L5** (`BCE`, `checked=True`) is left in English **`B.C.E.`** and **L6** (`CE`) in English **`C.E.`**.

Excluding rows already listed in Sections 1–3, **48** rows have era, circa, or verse-marker defects:

1. **Axis era labels (`L5`, `L6`) & `checked=True` `T.O.N.K.`/`O.N.K.` block (`L457–L463`) — 9 rows:**
   - L5 (`BCE`, `checked=True`): `B.C.E.` → `T.O.A.` (or `T.O.N.K.`)
   - L6 (`CE`): `C.E.` → `O.A.` (or `O.N.K.`)
   - L457–L463 (`607BCE`..`1914CE`, `checked=True`): `607 T.O.N.K.` .. `1914-1918 O.N.K.` — decide whether to align with `T.O.A.` / `O.A.` (see **IG-1**).
2. **English / malformed / missing-dot era markers — 21 rows:**
   - Bogus `T.O.E` (typo for `T.O.A.`): **L75** (`buddha`: `c.563-c.483 T.O.E`), **L81** (`10plagues`: `1513 T.O.E`).
   - English `BCE` / `BC` / `AD`: **L43** (`997 BCE`), **L73** (`AD 1008`), **L107** (`Aristotle`: `322 BC`), **L109** (`Pythagoras`: `495 BC`), **L110** (`Plato`: `348 BC`), **L111** (`Socrates`: `399 BC`), **L113** (`Cicero`: `43 BC`), **L120** (`shang-dynasty`: `1046 BC`), **L121** (`western-zhou`: `771 BC`), **L122** (`qin-dynasty`: `207 BC`), **L123** (`western-han`: `207 BC - 9 OA`), **L129** (`gonghe`: `828 BC`), **L130** (`Ashoka`: `304-232 BC`), **L466** (`eastern-zhou`: `770-256 BC`).
   - Missing periods `OA` / `TOA`: **L35** (`47-48 OA`), **L57** (`29 OA`), **L85** (`490 TOA`, `480 TOA`), **L124** (`220-280 OA`), **L125** (`304-439 OA`), **L468** (`25-220 OA`), **L469** (`368-581 OA`), **L470** (`420-589 OA`). *(Note: also in L37, L41, L123 already listed above.)*
3. **Unnecessary `O.A.` added where English has no era marker — 4 rows:**
   - **L30** (`ww1`: `1914–1918 O.A.`), **L31** (`ww2`: `1939–1945 O.A.`), **L77** (`mohammed`: `c. 570-632 O.A.`), **L145** (`mongol_empire`: `1206 - 1294 O.A.`). *(Modern wars WW1/WW2 do not need `O.A.`.)*
4. **Raw English circa `c.` / `c` — 9 additional rows** *(plus 14 already in Sec 2/3/4A.2: L51, L75, L76, L77, L106, L109, L110, L111, L115, L120, L121, L130, L159, L173 — 23 total)*:
   - **L37** (`missionary2`: `c. 49-52 OA`), **L38** (`missionary3`: `c. 52-56 O.A.`), **L39** (`caesarea`: `c. 56-58 O.A.`), **L78** (`confucius`: `c.551-c.479 T.O.A.`), **L108** (`Ptolemy`: `c 100 - ihe dị ka 170 O.A.`, mixed bare `c` and `ihe dị ka`), **L112** (`Josephus`: `c. 37 - ihe dị ka 100 O.A.`, mixed `c.` and `ihe dị ka`), **L114** (`lachish_letters`: `Akwụkwọ ozi Lachish c. 590 T.O.A.` — also `Lachish` → `Lekish`), **L166** (`argenteus`: `Codex Argenteus c. 505`), **L171** (`aleppo_codex`: `Codex Aleppo c. 920`).
   - Recommend standardizing all `c.`/`c` to Igbo **`ihe dị ka`** (or compact `d.k.` in tight boxes — see **IG-2**).
5. **Raw English verse markers `(v5)` etc. — 2 additional rows** *(plus L92 in Sec 3)*:
   - **L86** (`king_north`): `(v5)`, `(v10)`, `(v18, 19)`, `(v20)`, `(v21-24)` → **`(ama. 5)`**, **`(ama. 10)`**, etc. *(or `(amaokwu 5)`)*.
   - **L88** (`king_south`): `(v11, 12)`, `(v15, 16)` → **`(ama. 11, 12)`**, **`(ama. 15, 16)`** *(also `Ptolemy` → `Ptolọmi` / `Tọlemi` or keep)*.

### B. Footnotes (`*_fn`, L349–L369) — 8 rows *(excluding `Aram_fn` L351 in Sec 1)*

| Line | Key | Current `text` | Proposed Fix | Issue |
|---:|---|---|---|---|
| 353 | `Asshur_fn` | `5) Ndị Asiria: Ezikiel 27:23` | `5) Ndị Asịrịa: Ezikiel 27:23` | Missing underdots in `Asịrịa` (JW Igbo NWT) |
| 355 | `Cush_fn` | `7) Etiopia [Ndị Kush]: 2 Ndị Eze 19:9` | `7) Ndị Etiopia [Ndị Kọsh]: 2 Ndị Eze 19:9` | Missing `Ndị` plural prefix; `Kush` → Igbo NWT `Kọsh` |
| 358 | `Ammon_fn` | `10) Ụmụ Amọn: Jọshụa 12:2` | `10) Ndị Amọn: Jọshụa 12:2` | `Ụmụ Amọn` ("children of Ammon") vs consistent `Ndị Amọn` (Ammonites) |
| 360 | `Amalek_fn` | `12) Ndị Amalek: 1 Samuel 15:2` | `12) Ndị Amalek: 1 Samụel 15:2` | Missing underdot in `Samụel` (JW Igbo NWT) |
| 361 | `Teman_fn` | `13) Ndị Teman: Job 42:7` | `13) Ndị Timan: Job 42:7` | `Teman` vs Igbo NWT `Timan` |
| 365 | `Judith` | `Judith?` | `Judit?` | English `-th` spelling |
| 366 | `Lud_fn` | `17) Ndị Lidia: 1 Ihe E Mere 1:17` | `17) Ndị Lọd: 1 Ihe E Mere 1:17` *(or keep `Ndị Lidia`)* | `Ndị Lidia` (Lydians, matching English) vs `Ndị Lọd` (Lud) |
| 369 | `Hivite_fn` | `20) Ndị Hivaị [Gibiọn]: Jọshụa 9:3, 7` | `20) Ndị Haịv [Gibịọn]: Jọshụa 9:3, 7` | `Ndị Hivaị` / `Gibiọn` vs `Ndị Haịv` / `Gibịọn` |

### C. Biblical Proper Names in L184–L434 — 144 rows

While L181–L203 (`checked=True`, Genesis patriarchs) consistently use Igbo NWT spellings (`Inọsh`, `Jered`, `Ịnọk`, `Metusela`, `Lemek`, `Noa`, `Apakshad`, `Shila`, `Iba`, `Pileg`, `Riu`, `Sirọg`, `Nehọ`, `Tira`, `Ebreham`, `Aịzik`, `Jekọb`, `Josef`), **144** unchecked rows in L184–L434 are either partially adapted (**16** rows) or left completely in raw English spelling (**128** rows):

1. **Partially adapted / misspelled names (16 rows):**
   - **L184** `Kenan`: `Kaịnan` (dropped `Kenan`; English `Kenan (Cainan)` → `Kinan (Kenan)`)
   - **L185** `Mahalalel`: `Mahalalel` (dropped `(Mahalaleel)`)
   - **L224** `Nehemiah`: `Nehemaịa` (`jw.org/ig` uses **`Nehemaya`**)
   - **L236** `Zerubbabel`: `Zerubbabel (Luk 3:27)` → `Zerụbabel (Luk 3:27)`
   - **L245** `Ammon`: `Ben-ammi (Amọn)` → `Ben-amaị (Amọn)`
   - **L264** `Ephraim`: `na Ephraim)` → `na Ifrem)` (`jw.org/ig` uses **`Ifrem`**)
   - **L291** `Korah_Gatam`: `Kora, Gatam` → `Kora, Getam`
   - **L326** `Zemarite`: `Zemarit` (truncated English) → `Onye Zema`
   - **L327** `Hamathite`: `ndi Hamathite` (missing underdot + plural `ndị` + English) → `Onye Hemat`
   - **L328** `Cush`: `Kush` → `Kọsh`
   - **L340** `Hazarmaveth`: `Hazarmaret` (typo `r` for `v`) → `Hazamevet`
   - **L379** `Naamah`: `Neamah` → `Naama` *(or `Neama`, `jw.org/ig` Gen 4:22 uses `Naama`)*
   - **L389** `Uzziah`: `Uzziah (Azaraia)` → `Ụzaya (Azaraya)`
   - **L400** `Jehoahaz2`: `Jeoahaz` (missing `h` from old misspelled key) → `Jehoahaz`
   - **L401** `JehoahazJehoash`: `Jeoahaz na Jehoash` → `Jehoahaz na Jehoash`
   - **L431** `Habakkuk`: `Habakuk` → `Habakọk` (`jw.org/ig` uses **`Habakọk`**)
2. **Raw English biblical proper names (128 rows in L205–L434):**
   - **Judges & OT figures (L205–L235):** `Othniel` (`Ọtniel`), `Ehud` (`Ihọd`), `Shamgar` (`Shamga`), `Gideon` (`Gidiọn`), `Jair` (`Jea`), `Elon` (`Ilọn`), `Abdon` (`Abdọn`), `Samson` (`Samsịn`), `Samuel` (`Samụel`), `David` (`Devid`), `Solomon` (`Sọlọmọn`), `Ruth` (`Rut`), `Esther` (`Esta`), `Joshua` (`Jọshụa`), `Caleb` (`Keleb`), `Augustus` (`Ọgọstọs`), `Tiberius` (`Taịbiriọs`), `Claudius` (`Klọdiọs`), `Persia` (`Peshịa`), `Jehoiada` (`Jehoyada`), `Haggai` (`Hagaị`).
   - **Patriarchs, wives & tribes (L237–L269):** `Jacob/` (`Jekọb/`), `Israel` (`Izrel`), `Sarah` (`Sera`), `Hagar` (`Hega`), `Haran` (`Heran`), `Reumah` (`Riuma`), `Milcah` (`Milka`), `Lot` (`Lọt`), `Bethuel` (`Betuel`), `Rebekah` (`Rebeka`), `Laban` (`Leban`), `Leah` (`Lia`), `Rachel` (`Rechel`), `Bilhah` (`Bilha`), `Zilpah` (`Zilpa`), `Reuben` (`Ruben`), `Simeon` (`Simiọn`), `Levi` (`Livaị`), `Issachar` (`Isaka`), `Zebulun` (`Zebụlọn`), `Dinah` (`Daịna`), `Edom` (`Idọm`), `Ishmael` (`Ishmel`), `Naphtali` (`Naftalaị`), `Asher` (`Asha`).
   - **Genesis 10, 11, 22, 25, 36 & Cain's line (L270–L377):** `Uz, Buz, Kemuel,` (`Ọz, Bọz, Kemuel,`), `Chesed, Hazo,` (`Kesed, Hezo,`), `Pildash, Jidlaph` (`Pildash, Jidlaf`), `Tebah` (`Tiba`), `Gaham` (`Geham`), `Tahash` (`Tehash`), `Maacah` (`Meaka`), `Mahalath/` (`Mahalat/`), `Basemath` (`Basemat`), `Reuel` (`Riuel`), `Nahath` (`Nehat`), `Zerah` (`Zira`), `Mizzah` (`Miza`), `Adah` (`Eda`), `Eliphaz` (`Elịfaz`), `Teman` (`Timan`), `Omar` (`Oma`), `Zepho` (`Zifo`), `Kenaz` (`Kinaz`), `Korah` (`Kora`), `Oholibamah` (`Oholibama`), `Jeush` (`Jiọsh`), `Jalam` (`Jelam`), `Nebaioth` (`Nebeyọt`), `Kedar` (`Kida`), `Adbeel, Mibsam` (`Adbiel, Mibsam`), `Hadad` (`Hedad`), `Tema` (`Tima`), `Jetur` (`Jitọ`), `Naphish` (`Nefish`), `Kedemah` (`Kidema`), `Keturah` (`Kitura`), `Jokshan` (`Jọkshan`), `Medan` (`Midan`), `Shuah` (`Shụa`), `Heth` (`Het`), `Jebusite` (`Onye Jebus`), `Amorite` (`Onye Amọraịt`), `Girgashite` (`Onye Gịgash`), `Hivite` (`Onye Haịv`), `Arkite` (`Onye Ak`), `Sinite` (`Onye Saịn`), `Arvadite` (`Onye Avad`), `Nimrod` (`Nimrọd`), `Mizraim` (`Mizrem`), `Casluh` (`Kaslọ`), `Lud` (`Lọd`), `Aram` (`Eram`), `Sheleph` (`Shilef`), `Jerah` (`Jira`), `Uzal` (`Ọzal`), `Diklah, Obal` (`Dikla, Obal`), `Abimael` (`Abimel`), `Havilah` (`Havila`), `Irad` (`Aịrad`), `Mehujael` (`Mehujel`), `Methushael` (`Metushel`), `Zillah` (`Zila`).
   - **Kings & Prophets (L380–L434):** `Rehoboam` (`Rihoboam`), `Abijah (Abijam)` (`Abịja (Abịjam)`), `Asa` (`Esa`), `Jehoshaphat` (`Jehọshafat`), `Ahaziah` (`Ahazaya`), `Amaziah` (`Amazaya`), `Nadab` (`Nedab`), `Baasha` (`Basha`), `Elah` (`Ila`), `Zimri` (`Zimraị`), `Elisha` (`Ịlaịsha`), `Amos` (`Emọs`), `Joel` (`Jowel`), `Jotham` (`Jotam`), `Ahaz` (`Ehaz`), `Hezekiah` (`Hezekaya`), `Amon` (`Emọn`), `Jehoiakim` (`Jehoyakim`), `Jehoiachin` (`Jehoyakin`), `Pekahiah` (`Pekahaya`), `Pekah` (`Pika`), `Hoshea` (`Hoshịa`), `Hosea` (`Hosia`), `Nahum` (`Nehọm`), `Obadiah` (`Obadaya`).

*(Note: Checked `L182 Seth` is kept as `Seth` vs Igbo NWT `Set` unless approved to update `checked=True` rows; `L187 Ịnọk` and `L195 Pileg` are `checked=True` and should remain untouched.)*

---

## 5. Grammar, Word Order, Spelling, Capitalization & Typography

24 additional active rows have Igbo grammar, word-order, spelling, or typography defects:

| Line | Key | Current `text` | Proposed Fix | Issue |
|---:|---|---|---|---|
| 20 | `wilderness` | `Israel nọ n'ọhịa 1513 ruo 1473 T.O.A. - afọ 40` | `Izrel nọ n'ọzara 1513 ruo 1473 T.O.A. – afọ 40` | English `Israel` → **`Izrel`**; `ọhịa` ("bush") → biblical `ọzara` ("wilderness") |
| 27 | `exile` | `607 ruo 537 T.O.A. - afọ 70 (Jeremaịa 25:11)` | `607 ruo 537 T.O.A. – afọ 70 (Jeremaya 25:11)` | Align `Jeremaịa` with `jw.org/ig` & L430 **`Jeremaya`** |
| 33 | `joshua` | `110 afọ` | `Afọ 110` | Inverted Igbo numeral order (`afọ` precedes number) |
| 42 | `event_exodus` | `Ọpụpụ site n'Ijipt na Nisan 14th, 1513 T.O.A.` | `Ọpụpụ site n'Ijipt na Naịsan 14, 1513 T.O.A.` | Untranslated English ordinal `14th` |
| 44 | `event_destruction_samaria` | `Mbibi nke Sameria 740 T.O.A. nke Asiria` | `Mbibi nke Sameria na 740 T.O.A. site n'aka Asịrịa` | Missing **`site n'aka`** ("by") + `Asịrịa` |
| 45 | `event_destruction_jerusalem1` | `Mbibi nke Jerusalem 607 T.O.A. site na Babilọn, afọ 390 mgbe nkewa nke alaeze ahụ gasịrị (Ezikiel 4: 5)` | `Mbibi nke Jeruselem 607 T.O.A. site n'aka Babilọn, afọ 390 mgbe nkewa nke alaeze ahụ gasịrị (Ezikiel 4:5)` | Stray space **`4: 5`** + `Jerusalem` → **`Jeruselem`** |
| 48 | `event_destruction_jerusalem2` | `Mbibi nke Jerusalem 70 O.A. site rome n'okpuru Titus` | `Mbibi nke Jeruselem 70 O.A. site n'aka Rom n'okpuru Taịtọs` | Lowercase **`rome`**, missing `n'aka`, `Jerusalem` → `Jeruselem` |
| 67 | `gilead_school` | `Ụlọ Akwụkwọ Gilied malitere na Mọnde, Febụwarị 1, 1943` | `Ụlọ Akwụkwọ Baịbụl Watchtower nke Gilied malitere na Mọnde, Febụwarị 1, 1943` *(or keep compact)* | Dropped `"Watchtower Bible"` |
| 74 | `john` | `Jọn dere "mkpughe" mgbe a chụgara ya n'agha na Patmọs 96-98 O.A.` | `Jọn dere “Mkpughe” mgbe a chụgara ya n'àgwàetiti Patmọs 96-98 O.A.` | Lowercase `"mkpughe"` → **`“Mkpughe”`**; `n'agha` ("in war") → `n'àgwàetiti` ("on the island") |
| 84 | `Alexander` | `Alexander OnyeUkwu (Daniel 11:3)` | `Alegzanda Onye Ukwu (Daniel 11:3)` | Missing space in `OnyeUkwu`; match L450 `Alegzanda Onye Ukwu` |
| 96 | `time_of_end` | `Ọnụnọ nke Kraịst, Mmechi nke usoro ihe (Matiu 24: 3), ụbọchị ikpeazụ (2 Timoti 3: 1)` | `Ọnụnọ nke Kraịst, Mmechi nke usoro ihe (Matiu 24:3), ụbọchị ikpeazụ (2 Timoti 3:1)` | Stray spaces after colons **`24: 3`**, **`3: 1`** |
| 105 | `rosetta` | `Rosetta nkume 196 T.O.A.` | `Nkume Rosetta 196 T.O.A.` | Inverted Igbo noun-modifier order (`Nkume` first) |
| 116 | `mesha_stele` | `Mesha Stele (nkume Moab) ihe dị ka 840 T.O.A.` | `Nkume Mesha (nkume Moab) ihe dị ka 840 T.O.A.` | Untranslated `Stele` |
| 118 | `epic_gilgamesh` | `Epic nke Gilgamesh (Sîn-lēqi-unninni)` | `Akụkọ dike nke Gilgamesh (Sîn-lēqi-unninni)` | Untranslated `Epic` |
| 136 | `gog_of_magog` | `Mwakpo Gọg nke Maggọg (Ezikiel 38:1, 2, 9-12, 18-23)` | `Mwakpo nke Gọg nke Megọg (Ezikiel 38:1, 2, 9-12, 18-23)` | Typo **`Maggọg`** (`gg` + `a`) → JW Igbo NWT **`Megọg`** |
| 156 | `life-expectancy` | `Ogologo ndụ 75 afọ` | `Ogologo ndụ afọ 75` | Inverted `75 afọ` → `afọ 75` |
| 157 | `430years_c` | `430 afọ: Ọpụpụ 12:41, Ndị Galeshia 3:17` | `Afọ 430: Ọpụpụ 12:41, Ndị Galeshia 3:17` | Inverted `430 afọ` → `Afọ 430` |
| 164 | `king_north_light_c` | `Eze Ugwu Daniel 11` | `Eze Ugwu – Daniel 11` *(or `site na Daniel 11`)* | Missing separator/preposition |
| 175 | `100_years_war` | `Agha narị afọ 1337 - 1453` | `Agha Otu Narị Afọ 1337 – 1453` | Missing `Otu` ("One Hundred") |
| 452 | `daniel2_8` *(checked=True)* | `Ndi Rom chịwara Izrel` | `Ndị Rom chịwara Izrel` | Missing underdot on `Ndi` → **`Ndị`** |
| 500 | `Galba-Otho-Vitellius` | `Galba, Otho na Vitellius (Afọ nke Eze Ukwu Anọ)` | `Galba, Otho na Vitellius (Afọ nke Ndị Eze Ukwu Anọ)` | Missing plural marker `Ndị` before `Eze Ukwu Anọ` |
| 528 | `inca_empire_c` | `Inca alaeze ukwu` | `Alaeze Ukwu Inca` | Inverted Igbo noun-modifier order (cf. L525 `Alaeze Ukwu Byzantine`) |
| 529 | `gupta_empire_c` | `Alaeze Gupta` | `Alaeze Ukwu Gupta` | Consistent `Alaeze Ukwu` for "Empire" |
| 538 | `seljuk_empire_c` | `Seljuk alaeze` | `Alaeze Ukwu Seljuk` | Inverted Igbo noun-modifier order |

---

## 6. Questions Before Applying Changes

- **IG-1 (Era convention — `T.O.A.`/`O.A.` vs. `T.O.N.K.`/`O.N.K.`):** Current `jw.org/ig` publications and most unchecked rows use **`T.O.A.` / `O.A.`** (*Tupu Oge A* / *Oge A* = B.C.E. / C.E.), whereas `checked=True` rows L457–L463 use older **`T.O.N.K.` / `O.N.K.`** (*Tupu Oge Ndị Kraịst* / *Oge Ndị Kraịst*), and `L5` (`checked=True`) / `L6` still have English `B.C.E.` / `C.E.`. Should we standardize all era markers across the entire file (including L5–L6 and L457–L463) to **`T.O.A.` / `O.A.`**, or keep L457–L463 as `T.O.N.K.` / `O.N.K.`?
- **IG-2 (Circa `c.` & verse `(v5)` markers):** Should all raw English `c.`/`c` circa markers (23 rows) be standardized to **`ihe dị ka`** (or a compact abbreviation like **`d.k.`** in tight boxes), and verse markers `(v5)` in L86, L88, L92 to **`(ama. 5)`** (standard Igbo `amaokwu`)?
- **IG-3 (144 biblical proper names in L184–L434):** Should we update all 128 raw English names and 16 partially adapted names in L184–L434 to official JW Igbo NWT spellings (matching `checked=True` L181–L203), and also fix the missing underdot on `checked=True` L452 (`Ndi` → `Ndị`)?
- **IG-4 (Foreign titles & compact boxes):** For `watchtower` (L65), `gilead_school` (L67), `cold_war` (L70 `Agha Oyi` vs. `Agha Nzuzo`), and `w20 May` (L95 `w20 Mee`), do you prefer full Igbo translation or keeping compact/English publication titles where space is tight?
