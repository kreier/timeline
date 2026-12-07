# Audit & Proposed Fixes for `db/dictionary_sw.csv` (Branch `6.12`)

## Applied Status (2026-12-07, branch 6.12)

- **Applied:** **356** active rows updated in column `text` (`row[1]`) of [dictionary_sw.csv](../dictionary_sw.csv); header, 33 `deprecated` rows, 26 `checked=True` numeric timespans (`L471–L496`), `L2 version` (`6.12`), `L19 age_kings` (`' '`), and all non-`text` columns preserved unchanged.
- **Confirmed decisions applied:**
  - **SW-1:** Applied all unambiguous fixes across Sections 1–3 & 5 (restored `Debora, Yaeli` on `L208 Barak`, full `L4 pdf_subject`, removed duplicate `Kutoka kutoka` on `L42`, fixed `Job`/`Lot`/`Song`/`Vandals` homonyms, `Shammah`/`Shallum`/`Jehoahaz`/`Habakkuk`/`Socrates` corruptions, voice/syntax blunders on `L15`/`L43`/`L45`/`L68`/`L82`/`L83`/`L99`/`L101`/`L115`/`L148`/`L448`/`L452`, untranslated English prose/names, `L355`/`L365` footnotes, and grammar/capitalization/typography cleanup).
  - **SW-2:** Standardized all 80 era rows (including `checked=True` `L5 BCE`) to official JW Swahili NWT **`K.W.K.`** / **`W.K.`** and stripped stray `C.E.` from `L30`, `L31`, and `L145`.
  - **SW-3:** Standardized all 29 circa markers (`c.`, `C `) to Swahili **`k.`**, localized `(V5)–(V31A)` in `L86`, `L88`, `L92` to `(m. 5)`–`(m. 31a)`, closed stray colon spaces in Scripture citations, and normalized `(W20 Mei)` (`L95`) to `(w20 Mei)`.
  - **SW-4:** Standardized biblical names and terms across `L181–L434` and prose to current revised JW Swahili NWT (`Noa`, `Abeli`, `Babiloni`, `Babiloni Mkubwa`, `Nebukadneza`, `Har–Magedoni`, `Gharika`, `Serikali Kuu ya Ulimwengu ya Uingereza na Marekani`, `Biblia`, `Yeremia`).
- **Verification:** Passed — 573 lines (1 header + 572 data rows), 15 columns per row, LF line endings, 3/3 cuneiform parity (`gilgamesh`, `ur3`, `hammurabi`), `Barak` (`L208`) restored, zero unintended blank active rows, and zero invisible/non-NFC characters.

## Summary of Findings

Out of **539** active translatable rows in [dictionary_sw.csv](../dictionary_sw.csv) (572 data rows total; 33 `deprecated`), **27** are marked `checked=True` (`L5 BCE` plus 26 numeric empire/dynasty date spans `L471–L496`). Across the remaining 512 unchecked rows (plus `L5 BCE` which uses English `B.C.E.` instead of JW Swahili `K.W.K.`), **358 active rows** require fixes for dropped content, Google Translate homonym/voice blunders, spelling corruptions carried over from old keys, untranslated English biblical names and prose, broken era/circa/verse markers, stray colon spaces in Scripture citations, and JW Swahili NWT (*Biblia Takatifu—Tafsiri ya Ulimwengu Mpya*, `jw.org/sw`) consistency:

| Issue Category | Affected Active Rows | Examples |
|---|---:|---|
| **1. Critical factual, dropped-content, homonym & spelling-corruption bugs** | 17 | `Barak` (L208): **dropped Deborah and Jael**; `pdf_subject` (L4): **truncated** (dropped `4000 B.C.E. to present`); `event_exodus` (L42): duplicated token **`Kutoka kutoka`**; `Job` (L226): **`Kazi`** ("employment"); `Lot` (L244) & `Lots_daughters` (L103): **`Mengi`** ("many") & **`Binti za kura`** ("daughters of voting"); `southern-song_c`/`northern-song_c` (L509–510): **`Wimbo wa Kusini/Kaskazini`** ("song/music"); `vandals_c` (L539): **`Waharibifu`** ("destroyers"); `Kenan` (L184) & `Mahalalel` (L185): dropped parenthetical `(Cainan)` / `(Mahalaleel)`; `Socrates` (L111): typo **`Socates`**; `Shammah` (L282), `Shallum` (L420), `Jehoahaz2`/`JehoahazJehoash` (L400–401), `Habakkuk` (L431): **`Schammah`**, **`Schallum`**, **`Jeoahaz`**, **`Habakuk`** |
| **2. Severe Google Translate blunders** | 36 | `69weeks` (L15): active **`alibatiza`** ("Jesus baptized"); `joseph_sold` (L82): active **`aliuza`** ("Joseph sold"); `notre-dame` (L99): animate active **`aliunda`**; `Teotihuacan` (L148): active **`huunda`**; `timespan_judges2` (L22): **`majaji`** (courtroom judges); `event_division_kingdom` (L43) & L45: **`Idara`** ("government department"); `watchtower` (L65): **`Mnara wa Watch wa Sayuni na Herald`**; `new_world_translation1` (L68): **`inachukua`** ("takes" instead of "reintroduces"); `affliction`/`affliction1` (L83, L101): **`Unyogovu`** ("clinical depression") / **`Ugumu`**; `lachish_reliefs` (L115): **`Misaada ya lachish`** ("humanitarian aid"); `king_south` (L88): **`Actium ya Vita`**; `daniel2_4` (L448): **`Amri ya Cyrus inarudi`** ("Cyrus's decree returns"); `daniel2_8` (L452): noun **`Sheria juu ya Israeli`**; `timeline_created` (L180): **`Mda huu wa muda`** |
| **3. Untranslated English/Latin, footnotes & proper names** | 211 | 59 prose/historical/empire entries with untranslated English/Latin (`Paul`, `John Mark`, `Gutenberg Bible`, `King James Bible`, `Cairo`, `Vandals`, `Alans`, `Franks`, `Imperial China`, `Western Xia`, `Western Han`, `Mamluk Sultanate`, `Nicolaus Copernicus`, `Isaac Newton`, `Oxyrhynchus papyri`, `QfR`, `Daniel`, `Matt`); 2 footnote-block items (L355 singular `Mwethiopia [Mkushi]`, L365 `Judith?` — remaining 19 footnotes L349–L369 are already clean); 150 untranslated or non-NWT biblical proper names in L181–L434 (`Adam`, `Jacob`, `Joseph`, `David`, `Esther`, `Joshua`, `Girgashite`, `Hivite`, `Arkite`, `Sinite`, `Arvadite`, `Zemarite`, `TEMAN`, `ZEPHO`, `AMOS`, etc.) |
| **4. Era / circa / verse markers & JW NWT consistency** | 72 | Additional rows whose primary issue is era/circa/verse spacing or JW NWT terminology (across the entire file: **80** era rows mixing `B.C.E.`, `b.c.e.`, `B.C.E`, `C.E.`, `CE`, `KK`, `KWK`, `BC`, `AD` + stray `C.E.` added on L30, L31, L145 vs. JW Swahili **`K.W.K.`** / **`W.K.`**; **29** circa rows using raw `c.`/`C `; **26** verse-ref rows with stray colon spaces like `6: 1`, `4: 5`, `7: 4`; plus NWT terms `Noa`, `Abeli`, `Gharika`, `Babiloni Mkubwa`, `Nebukadneza`) |
| **5. Grammar, capitalization, typography & script cleanup** | 22 | Non-standard `Bibilia` → `Biblia` (L54–55); date-range connector `to` → `hadi` (L11); `koloni 13` → `makoloni 13` (L61); `Vita vya Miaka Mia` → `Mia Moja` (L175); `Milki` vs. `Dola` in L144; `ASA` → `Asa` (L382); capitalization in L58, L71, L97, L100, L177, L500, L503, L522, L523; word order `Zhou Magharibi` (L516) |

### Structural, Unicode & Layout Verification
- **CSV integrity:** 572 data rows (539 active, 33 `deprecated`), 15 columns on every row, LF line endings.
- **Unicode cleanliness:** Zero ZWSP/BOM/ZWNJ/ZWJ (`\u200b`, `\ufeff`, `\u200c`, `\u200d`), zero NFD decomposed characters, and zero cross-script homoglyphs.
- **Sumerian cuneiform parity:** Byte-for-byte match with `english` on L117 `gilgamesh` (`𒇽𒆥𒄄𒀀𒀝𒂵`), L151 `ur3` (`𒋀𒀕𒆠`), and L152 `hammurabi` (`𒄩𒄠𒈬𒊏𒁉`).
- **Intentional layout choice preserved:** L19 `age_kings` is intentionally `' '` (single space) because L50 `became_king` is `'akawa mfalme akiwa na umri wa miaka'`, placing `miaka` before the age numeral (`...umri wa miaka 35`). Do **not** populate L19.

---

## 1. Critical Factual, Dropped-Content, Homonym & Spelling-Corruption Bugs

| Line | Key | English | Current `text` | Proposed Fix | Issue |
|---:|---|---|---|---|---|
| 4 | `pdf_subject` | Timeline of human history from 4000 B.C.E. to present | `Ratiba ya wanadamu` | `Mfuatano wa matukio ya historia ya wanadamu kutoka 4000 K.W.K. hadi sasa` | **Truncated** — dropped "history" and date span `from 4000 B.C.E. to present` |
| 42 | `event_exodus` | Exodus from Egypt on Nisan 14th, 1513 B.C.E. | `Kutoka kutoka Misri mnamo Nisan 14, 1513 B.C.E.` | `Kutoka Misri mnamo Nisani 14, 1513 K.W.K.` | **Duplicated consecutive token `Kutoka kutoka`** (`Kutoka` + `kutoka`); `Nisan` → `Nisani`; `B.C.E.` → `K.W.K.` |
| 103 | `Lots_daughters` | Daughters of Lot | `Binti za kura` | `Binti za Loti` | **Homonym blunder:** `kura` = "voting / casting lots" instead of **`Loti`** |
| 111 | `Socrates` | Socrates c. 470 – c. 399 B.C.E. | `Socates c. 470 - c. 399 KK` | `Sokratesi k. 470 – k. 399 K.W.K.` *(or `Socrates k. ...`)* | **Typo `Socates`** (dropped `r`) + `c.`/`KK` |
| 184 | `Kenan` | Kenan (Cainan) | `Kenan` | `Kenani (Kainani)` | **Dropped `(Cainan)`** + missing `-i` (NWT 1 Chr 1:2 `Kenani`) |
| 185 | `Mahalalel` | Mahalalel (Mahalaleel) | `Mahalalel` | `Mahalaleli (Mahalaleeli)` | **Dropped `(Mahalaleel)`** + missing `-i` (NWT 1 Chr 1:2 `Mahalaleli`) |
| 208 | `Barak` | Barak, Deborah, Jael | `Barak` | `Baraki, Debora, Yaeli` | **Dropped Deborah and Jael**; JW Swahili NWT uses **`Baraki, Debora, Yaeli`** |
| 226 | `Job` | Job | `Kazi` | `Ayubu` | **Homonym blunder:** `Kazi` = "work / employment" instead of **`Ayubu`** |
| 244 | `Lot` | Lot | `Mengi` | `Loti` | **Homonym blunder:** `Mengi` = "many / a lot" instead of **`Loti`** |
| 282 | `Shammah` | Shammah | `Schammah` | `Shamma` | German `Sch-` spelling from old key; JW Swahili NWT (Mwanzo 36:13) uses **`Shamma`** |
| 400 | `Jehoahaz2` | Jehoahaz | `Jeoahaz` | `Yehoahazi` | Missing `h` carried over from old key `Jeoahaz`; NWT uses **`Yehoahazi`** |
| 401 | `JehoahazJehoash` | Jehoahaz and Jehoash | `Jeoahaz na Yehoash` | `Yehoahazi na Yehoashi` | Same missing `h` + missing `-i` on `Yehoashi` |
| 420 | `Shallum` | Shallum | `Schallum` | `Shalumu` | German `Sch-` spelling from old key `Schallum`; NWT uses **`Shalumu`** |
| 431 | `Habakkuk` | Habakkuk | `Habakuk` | `Habakuki` | Missing `k` from old key `Habakuk`; JW Swahili NWT uses **`Habakuki`** |
| 509 | `southern-song_c` | Southern Song | `Wimbo wa Kusini` | `Nasaba ya Song ya Kusini` *(or `Song ya Kusini`)* | **Homonym blunder:** `Wimbo` = "music/song" instead of the Song dynasty |
| 510 | `northern-song_c` | Northern Song | `Wimbo wa Kaskazini` | `Nasaba ya Song ya Kaskazini` *(or `Song ya Kaskazini`)* | **Homonym blunder:** `Wimbo` = "music/song" instead of the Song dynasty |
| 539 | `vandals_c` | Vandals | `Waharibifu` | `Wavandali` | **Homonym blunder:** `Waharibifu` = "destroyers / modern vandals" instead of the Germanic tribe |

---

## 2. Severe Google Translate Blunders

| Line | Key | English | Current `text` | Proposed Fix | Issue |
|---:|---|---|---|---|---|
| 3 | `pdf_title` | 6,000 Years of Human History — A Timeline | `Miaka 6000 Historia ya Binadamu ilionekana` | `Miaka 6,000 ya Historia ya Wanadamu — Mfuatano wa Matukio` | **`ilionekana`** ("appeared / was seen") mistranslates legacy `visualized`; missing `ya` |
| 15 | `69weeks` | Jesus baptized autumn 29 C.E. | `Yesu alibatiza vuli 29 C.E.` | `Yesu alibatizwa vuli 29 W.K.` | **Active voice `alibatiza`** ("Jesus baptized [someone]") instead of passive **`alibatizwa`** |
| 22 | `timespan_judges2` | Time of the judges | `Wakati wa majaji` | `Wakati wa waamuzi` | **`majaji`** = courtroom judges instead of biblical **`waamuzi`** (NWT *Waamuzi*) |
| 28 | `exile2` | Exile | `Uhamishaji` | `Uhamisho` | `Uhamishaji` = act of deporting/transferring; standard noun for the Exile is **`Uhamisho`** |
| 37 | `missionary2` | Second Missionary Journey c. 49-52 C.E. with Silas (Silvanus) | `Safari ya Pili ya Wamishonari c. 49-52 C.E na Silas (Silvanus)` | `Safari ya Pili ya Umishonari k. 49–52 W.K. pamoja na Sila (Silvano)` | `Wamishonari` ("of missionaries") vs. `Umishonari` (L35); English `Silas (Silvanus)` + `c.` + periodless `C.E` |
| 38 | `missionary3` | Third Missionary Journey c. 52-56 C.E. | `Safari ya Tatu ya Wamishonari c. 52-56 C.E.` | `Safari ya Tatu ya Umishonari k. 52–56 W.K.` | Same `Wamishonari` → `Umishonari` + `c.`/`C.E.` |
| 39 | `caesarea` | Paul in custody in Caesarea c. 56-58 C.E. | `Paulo aliyefungwa katika Kaisaria c. 56-58 C.E.` | `Paulo kifungoni huko Kaisaria k. 56–58 W.K.` | Relative clause fragment (`Paulo aliyefungwa` = "Paul who was imprisoned") + `katika` instead of `huko` |
| 43 | `event_division_kingdom` | Division of Israel 997 B.C.E. | `Idara ya Israeli 997 KWK` | `Mgawanyiko wa Israeli 997 K.W.K.` | **`Idara`** = government department/ministry instead of **`Mgawanyiko`**; `KWK` missing periods |
| 45 | `event_destruction_jerusalem1` | Destruction of Jerusalem 607 B.C.E. by Babylon, 390 years after the division of the kingdom (Ezekiel 4:5) | `Uharibifu wa Yerusalemu 607 B.C.E. na Babeli, miaka 390 baada ya Idara ya Ufalme (Ezekieli 4: 5)` | `Uharibifu wa Yerusalemu 607 K.W.K. na Babiloni, miaka 390 baada ya mgawanyiko wa ufalme (Ezekieli 4:5)` | Same **`Idara ya Ufalme`** ("Department of the Kingdom"); `B.C.E.`, `Babeli`, `4: 5` |
| 53 | `erasmus` | Greek text of Christian Greek Scriptures published by Desiderius Erasmus of Rotterdam 1516 | `Nakala ya Uigiriki ya Maandiko ya Uigiriki ya Kikristo iliyochapishwa na Desiderius Erasmus wa Rotterdam 1516` | `Maandishi ya Kigiriki ya Maandiko ya Kigiriki ya Kikristo yaliyochapishwa na Desiderius Erasmus wa Rotterdam 1516` | **`Uigiriki`** = "Greece" (the country) instead of **`Kigiriki`** (the language); `Nakala` ("copy") → `Maandishi` |
| 63 | `dead_sea_scrolls` | Dead Sea Scrolls written | `Kitabu cha Bahari ya Wafu Imeandikwa` | `Hati za Bahari ya Chumvi ziliandikwa` *(or `Vitabu vya Kukunjwa vya Bahari ya Chumvi viliandikwa`)* | Singular **`Kitabu`** ("Book") + wrong concord `Imeandikwa` + literal `Bahari ya Wafu` ("Dead Sea" in Swahili is *Bahari ya Chumvi*) |
| 65 | `watchtower` | First issue of “Zion’s Watch Tower and Herald of Christ’s Presence” published in 1879 | `Toleo la kwanza la "Mnara wa Watch wa Sayuni na Herald ya uwepo wa Kristo" limechapishwa mnamo 1879` | `Toleo la kwanza la "Mnara wa Mlinzi wa Sayuni na Mtangazaji wa Kuwapo kwa Kristo" lilichapishwa mnamo 1879` | Garbled half-translation **`Mnara wa Watch ... na Herald`** |
| 68 | `new_world_translation1` | “New World Translation of the Holy Scriptures” released in Manchester, England on June 18, 1960, reintroduces the name Jehovah in many parts of the Bible | `Tafsiri ya Ulimwengu Mpya wa Maandiko Matakatifu iliyotolewa huko Manchester, England mnamo Juni 18, 1960, inachukua jina la Yehova katika sehemu nyingi za Bibilia` | `"Tafsiri ya Ulimwengu Mpya ya Maandiko Matakatifu" iliyotolewa huko Manchester, Uingereza mnamo Juni 18, 1960, inarudisha jina la Yehova katika sehemu nyingi za Biblia` | **`inachukua`** = "takes" (opposite of "reintroduces" → **`inarudisha`**); `wa` → `ya`; `England` → `Uingereza`; `Bibilia` → `Biblia` |
| 70 | `cold_war` | Geopolitical situation labeled “Cold War” 1945-1991 | `Hali ya jiografia inayoitwa "Vita Baridi" 1945-1991` | `Hali ya kisiasa ulimwenguni iliyoitwa "Vita Baridi" 1945–1991` | **`jiografia`** = "geography" instead of geopolitics |
| 76 | `buddha2` | Buddha alternatively c. 480-400 B.C.E. | `Buddha Vinginevyo c. 480-400 B.C.E.` | `Buddha, au k. 480–400 K.W.K.` | Capitalized literal `Vinginevyo` ("otherwise") + `c.` + `B.C.E.` |
| 82 | `joseph_sold` | Joseph sold as a slave at the age of 17 – Gen 37:2 | `Joseph aliuza kama mtumwa akiwa na umri wa miaka 17 - Mwa 37: 2` | `Yosefu aliuzwa kuwa mtumwa akiwa na umri wa miaka 17 – Mwa 37:2` | **Active voice `aliuza`** ("Joseph sold [someone]") instead of passive **`aliuzwa`**; English `Joseph`; `37: 2` |
| 83 | `affliction` | 400-year affliction (Acts 7:6) – Ishmael 1913 B.C.E. | `Unyogovu wa miaka 400 (Matendo 7: 6) - Ishmaeli 1913 B.C.E` | `Mateso ya miaka 400 (Matendo 7:6) – Ishmaeli 1913 K.W.K.` | **`Unyogovu`** = clinical "depression" instead of **`Mateso`**; `7: 6`; `B.C.E` missing period |
| 86 | `king_north` | Seleucus I Nicator (v5) Syria to Antiochus III (v10) and Seleucus IV (v18, 19) down to Octavian (v20) and Tiberius (v21-24) | `Seleucus I Nicator (V5) Syria hadi Antiochus III (V10) na Seleucus IV (V18, 19) hadi Octavian (V20) na Tiberius (V21-24)` | `Seleuko I Nikatori (m. 5), kutoka Siria hadi Antioko III (m. 10) na Seleuko IV (m. 18, 19) hadi Oktaviano (m. 20) na Tiberio (m. 21-24)` | Uppercase `(V5)` etc. instead of `(m. 5)` / `(mst. 5)`; missing `kutoka` before Syria |
| 88 | `king_south` | Ptolemy I, II, III, IV (v11, 12), V (v15, 16) to the Battle of Actium 31 B.C.E. | `Ptolemy I, II, III, IV (V11, 12), V (V15, 16) kwa Actium ya Vita 31 B.C.E.` | `Ptolemaio I, II, III, IV (m. 11, 12), V (m. 15, 16) hadi Vita vya Actium 31 K.W.K.` | **Inverted `Actium ya Vita`** ("Actium of Battle"); `kwa` instead of `hadi`; uppercase `(V11, 12)` |
| 90 | `king_south2` | British Empire 1870, Anglo-American World Power since 1914 | `Dola ya Uingereza 1870, Anglo-American Nguvu ya Ulimwenguni tangu 1914` | `Milki ya Uingereza 1870, Serikali Kuu ya Ulimwengu ya Uingereza na Marekani tangu 1914` | English word order + untranslated `Anglo-American` (official JW Swahili: **`Serikali Kuu ya Ulimwengu ya Uingereza na Marekani`**) |
| 95 | `king_north5` | Russia since 2017 (w20 May) | `Urusi tangu 2017 (W20 Mei)` | `Urusi tangu 2017 (w20 Mei)` | Uppercase `W20` → JW Swahili citation **`(w20 Mei)`** |
| 99 | `notre-dame` | Notre-Dame de Paris built 1163-1260 | `Notre-Dame de Paris aliunda 1163-1260` | `Notre-Dame de Paris ilijengwa 1163–1260` | **Active + animate concord `aliunda`** ("created/built [something]") instead of passive **`ilijengwa`** |
| 101 | `affliction1` | 400-year affliction | `Ugumu wa miaka 400` | `Mateso ya miaka 400` | `Ugumu` ("hardness/difficulty") inconsistent with L83; JW Swahili Acts 7:6 uses **`mateso`** |
| 115 | `lachish_reliefs` | Lachish reliefs c. 681 B.C.E. | `Misaada ya lachish c. 681 B.C.E.` | `Michongo ya ukutani ya Lakishi k. 681 K.W.K.` | **`Misaada`** = "humanitarian aid / relief" instead of bas-relief carvings; lowercase `lachish` |
| 132 | `Angloamerica2` | The Anglo-American World Power is symbolized by the feet of iron mixed with clay in the prophecy in Daniel 2:33, 41-43 | `Anglo-American inaonyeshwa na miguu ya chuma iliyochanganywa na udongo katika unabii katika Danieli 2:33, 41-43` | `Serikali Kuu ya Ulimwengu ya Uingereza na Marekani inafananishwa na nyayo za chuma kilichochanganyika na udongo katika unabii wa Danieli 2:33, 41-43` | Dropped `World Power` + untranslated `Anglo-American`; `katika ... katika` repetition |
| 136 | `gog_of_magog` | Attack of Gog of Magog (Ezekiel 38:1, 2, 9-12, 18-23) | `Shambulio la GOG ya Magog (Ezekieli 38: 1, 2, 9-12, 18-23)` | `Shambulio la Gogu wa Magogu (Ezekieli 38:1, 2, 9-12, 18-23)` | All-caps **`GOG`**, wrong concord `ya` (`wa`), English `Magog` (NWT **`Gogu wa Magogu`**), stray space `38: 1` |
| 146 | `maya_classic_c` | Maya civilization – Classic period | `Ustaarabu wa Maya - Kipindi cha kawaida` | `Ustaarabu wa Maya – Kipindi cha Kiklasiki` | **`Kipindi cha kawaida`** = "ordinary/normal period" instead of "Classic period" |
| 148 | `Teotihuacan` | Largest city in the Americas, pyramids built c. 200 C.E. | `Mji mkubwa zaidi katika Amerika, piramidi huunda c. 200 C.E.` | `Mji mkubwa zaidi katika Amerika, piramidi zilijengwa k. 200 W.K.` | **Active `huunda`** ("pyramids build/create") instead of passive **`zilijengwa`** |
| 159 | `xia-dynasty2` | c. 2070 – c. 1600 B.C.E.; era first alluded to during the Western Zhou period | `c. 2070 - c. 1600 KK; ERA ilitaja kwanza wakati wa kipindi cha magharibi cha Zhou` | `k. 2070 – k. 1600 K.W.K.; enzi iliyotajwa kwa mara ya kwanza wakati wa kipindi cha Zhou ya Magharibi` | Untranslated all-caps **`ERA`** + active `ilitaja` + inverted `kipindi cha magharibi cha Zhou` |
| 180 | `timeline_created` | This timeline was created in 2023, the hottest year in human history and the last 125,000 years | `Mda huu wa muda umeundwa mnamo 2023, mwaka wa moto zaidi katika historia ya wanadamu na miaka 125,000 iliyopita` | `Mfuatano huu wa matukio uliundwa mnamo 2023, mwaka wenye joto zaidi katika historia ya wanadamu na katika miaka 125,000 iliyopita` | Typo **`Mda`** + pleonasm **`Mda huu wa muda`** ("this time of time"); `mwaka wa moto` ("year of fire") → `mwaka wenye joto` |
| 448 | `daniel2_4` | Cyrus decrees return | `Amri ya Cyrus inarudi` | `Koreshi atoa amri ya kurudi` | **Misparsed syntax:** literally "Cyrus's decree returns"! Also NWT uses **`Koreshi`** |
| 451 | `daniel2_7` | conquers Persia | `Inashinda Uajemi` | `anashinda Uajemi` | Inanimate class-9 concord `Inashinda` following `Alexander Mkuu` (L450); lowercase start matches EN |
| 452 | `daniel2_8` | Rules over Israel | `Sheria juu ya Israeli` | `Anatawala Israeli` | **`Sheria`** = noun "laws/rules" instead of verb **`Anatawala`** |
| 455 | `daniel2_11` | Anglo-American World Power | `Nguvu ya Ulimwenguni ya Anglo-Amerika` | `Serikali Kuu ya Ulimwengu ya Uingereza na Marekani` | Literal MT; official JW Swahili term verified on `jw.org/sw` |
| 456 | `daniel2_12` | comes into being | `huja kuwa` | `inatokea` *(or `inaanza kutawala`)* | Literal calque of English "comes into being" |
| 537 | `revival_le_dynasty_c` | Trịnh lords and Nguyễn lords | `Trịnh mabwana na mabwana Nguyễn` | `Mabwana wa Trịnh na mabwana wa Nguyễn` | English pre-nominal order `Trịnh mabwana` |

---

## 3. Untranslated English/Latin, Footnotes & Proper Names

### A. Standalone Prose, Historical & Empire Entries (59 rows)

| Line | Key | English | Current `text` | Proposed Fix | Issue |
|---:|---|---|---|---|---|
| 35 | `missionary1` | First Missionary Journey of Paul, c. 47-48 C.E. with Barnabas and John Mark | `Safari ya kwanza ya umishonari ya Paul, c. 47-48 C.E. na Barnaba na John Mark` | `Safari ya kwanza ya umishonari ya Paulo, k. 47–48 W.K. pamoja na Barnaba na Yohana Marko` | English `Paul`, `John Mark`, `c.`, `C.E.` |
| 40 | `rome1` | Paul’s first imprisonment in Rome c. 59-61 C.E. | `Kufungwa kwa kwanza kwa Paul huko Roma c. 59-61 C.E.` | `Kifungo cha kwanza cha Paulo huko Roma k. 59–61 W.K.` | English `Paul`, `c.`, `C.E.` |
| 41 | `rome2` | Paul’s second imprisonment in Rome c. 65 C.E., 2 Timothy written, Paul executed | `Kufungwa kwa pili kwa Paul huko Roma c. 65 CE, 2 Timothy Imeandikwa, Paul aliuawa` | `Kifungo cha pili cha Paulo huko Roma k. 65 W.K., 2 Timotheo iliandikwa, Paulo aliuawa` | English `Paul`, `2 Timothy`, periodless `CE`, capitalized `Imeandikwa` |
| 48 | `event_destruction_jerusalem2` | Destruction of Jerusalem 70 C.E. by Rome under Titus | `Uharibifu wa Yerusalemu 70 C.E. na Roma chini ya Titus` | `Uharibifu wa Yerusalemu 70 W.K. na Roma chini ya Tito` | English `Titus` → `Tito`, `C.E.` → `W.K.` |
| 51 | `vulgate` | Vulgate completed by Jerome (Latin translation of the Bible) c. 405 C.E. | `Vulgate iliyokamilishwa na Jerome (Tafsiri ya Kilatini ya Bibilia) c. 405 C.E.` | `Vulgate ilikamilishwa na Jerome (tafsiri ya Kilatini ya Biblia) k. 405 W.K.` | Non-standard `Bibilia`, `c.`, `C.E.`, participle fragment |
| 52 | `gutenberg` | Gutenberg Bible printed 1455 | `Gutenberg Bible iliyochapishwa 1455` | `Biblia ya Gutenberg ilichapishwa 1455` | Untranslated `Bible` + word order |
| 56 | `king_james` | King James Bible 1611 | `King James Bible 1611` | `Biblia ya King James 1611` | Untranslated `Bible` |
| 59 | `cornelius` | Cornelius baptized at the end of 70 weeks (Daniel 9:24) in 36 C.E. | `Cornelius alibatizwa mwishoni mwa wiki 70 (Danieli 9:24) mnamo 36 C.E.` | `Kornelio alibatizwa mwishoni mwa majuma 70 (Danieli 9:24) mnamo 36 W.K.` | English `Cornelius` (NWT **`Kornelio`**), `C.E.` → `W.K.` |
| 60 | `columbus` | End of the pre-Columbian period in the Americas 1492 | `Mwisho wa kipindi cha kabla ya Columbian katika Amerika 1492` | `Mwisho wa kipindi cha kabla ya Kolumbasi katika Amerika 1492` | Untranslated `Columbian` |
| 67 | `gilead_school` | Watchtower Bible School of Gilead begins on Monday, February 1, 1943 | `Shule ya Watchtower Bible ya Gileadi inaanza Jumatatu, Februari 1, 1943` | `Shule ya Biblia ya Gileadi ya Watchtower inaanza Jumatatu, Februari 1, 1943` | Untranslated `Watchtower Bible` |
| 73 | `leningrad_codex` | Leningrad Codex written in Cairo 1008 C.E. | `Leningrad Codex iliyoandikwa katika Cairo AD 1008` | `Kodeksi ya Leningrad iliandikwa huko Kairo 1008 W.K.` | English `Leningrad Codex`, `Cairo`, secular `AD` |
| 74 | `john` | John writes “Revelation” while exiled on Patmos 96-98 C.E. | `John anaandika "Ufunuo" wakati alihamishwa kwenye Patmos 96-98 C.E.` | `Yohana anaandika "Ufunuo" akiwa uhamishoni katika kisiwa cha Patmo 96–98 W.K.` | English `John`, `Patmos` (NWT **`Yohana`**, **`Patmo`**), `C.E.` |
| 79 | `hijrah` | Hijrah – Journey from Mecca to Medina, July 16, 622 | `Hijrah - Safari ya Mecca kwenda Madina 16 Julai 622` | `Hijra – Safari ya Makka kwenda Madina, Julai 16, 622` | English `Hijrah`, `Mecca` |
| 84 | `Alexander` | Alexander the Great (Daniel 11:3) | `Alexander the Great (Daniel 11: 3)` | `Aleksanda Mkuu (Danieli 11:3)` | Untranslated `the Great`, `Daniel`, stray space `11: 3` |
| 85 | `persia` | Cyrus the Great, Cambyses II, Darius I 490 B.C.E., Xerxes I 480 B.C.E. (husband of Esther, Daniel 11:2) | `Cyrus the Great, Cambyses II, Darius I 490 KWK, Xerxes I 480 KWK (mume wa Esther, Daniel 11: 2)` | `Koreshi Mkuu, Kambisi II, Dario I 490 K.W.K., Kserksesi I 480 K.W.K. (mume wa Esta, Danieli 11:2)` | Untranslated `Cyrus the Great`, `Esther`, `Daniel`, `KWK`, `11: 2` |
| 94 | `king_north4` | Soviet Union 1945-1991 (Daniel 11:32-39, 40b, 41) | `Umoja wa Soviet 1945-1991 (Daniel 11: 32-39, 40b, 41)` | `Muungano wa Sovieti 1945–1991 (Danieli 11:32-39, 40b, 41)` | English `Daniel`, stray space `11: 32-39` |
| 106–110, 112 | `Herodotus`, `Aristotle`, `Ptolemy`, `Pythagoras`, `Plato`, `Josephus` | *Classical writers & historians* | `Herodotus c. 484 - c. 425 KK...` / `Ptolemy C 100 - c. 170 C.E.` / etc. | `Herodoto k. 484 – k. 425 K.W.K., anaandika Historia` / `Aristotele 384 – 322 K.W.K.` / `Ptolemaio k. 100 – k. 170 W.K.` / `Pithagoras k. 570 – k. 495 K.W.K.` / `Plato k. 427 – k. 348 K.W.K.` / `Yosefo k. 37 – k. 100 W.K.` | Untranslated English names + `c.`/`C ` + `KK`/`C.E.` *(optional: keep Latin/English spellings or Swahilize)* |
| 114 | `lachish_letters` | Lachish letters c. 590 B.C.E. | `Barua za Lachish c. 590 B.C.E.` | `Barua za Lakishi k. 590 K.W.K.` | NWT spelling **`Lakishi`** + `c.` + `B.C.E.` |
| 116 | `mesha_stele` | Mesha Stele (Moabite stone) c. 840 B.C.E. | `Mesha Stele (Jiwe la Moabite) c. 840 B.C.E.` | `Jiwe la Mesha (Jiwe la Wamoabu) k. 840 K.W.K.` | English `Stele`, `Moabite`, `c.`, `B.C.E.` |
| 118 | `epic_gilgamesh` | Epic of Gilgamesh (Sîn-lēqi-unninni) | `Epic ya Gilgamesh (Sîn-lēqi-unninni)` | `Utendi wa Gilgamesh (Sîn-lēqi-unninni)` | Untranslated `Epic` |
| 129 | `gonghe` | Gonghe Regency 841-828 B.C.E. | `Gonghe Regency 841-828 KK` | `Utawala wa Gonghe 841–828 K.W.K.` | Untranslated `Regency` + `KK` |
| 130 | `Ashoka` | Ashoka (c. 304-232 B.C.E.) promotes Buddhism | `Ashoka (c. 304-232 KK) inakuza Ubuddha` | `Ashoka (k. 304–232 K.W.K.) anaeneza Ubudha` | Animate concord `inakuza` → `anaeneza`, `c.`, `KK` |
| 131 | `siloam-tunnel` | Hezekiah extends Siloam tunnel | `Hezekia hupanua handaki ya Siloam` | `Hezekia aongeza handaki la Siloamu` *(or `hupanua handaki la Siloamu`)* | Class-5 concord `handaki la` + NWT `Siloamu` |
| 133 | `Manetho` | Manetho writes Aegyptiaca | `Manetho anaandika aegyptiaca` | `Manetho anaandika Aegyptiaca` | Lowercase `aegyptiaca` |
| 135 | `peace_security` | “Peace and security!” (1 Thessalonians 5:3, this is one possibility, QfR 26/2, 25/11) | `"Amani na usalama!" (1 Wathesalonike 5:3, huu ni uwezekano mmoja, QfR 26/2, 25/11)` | `"Amani na usalama!" (1 Wathesalonike 5:3, huu ni uwezekano mmoja, Maswali Kutoka kwa Wasomaji 26/2, 25/11)` *(or `MKW 26/2, 25/11`)* | Untranslated English abbreviation `QfR` (*Questions From Readers*) |
| 141 | `great_crowd` | A great crowd survives Armageddon (Revelation 7:9, 14; Psalm 37:9-11) | `Umati mkubwa unanusurika Armageddon (Ufunuo 7: 9, 14; Zaburi 37: 9-11)` | `Umati mkubwa waokoka Har–Magedoni (Ufunuo 7:9, 14; Zaburi 37:9-11)` | Untranslated `Armageddon` (NWT **`Har–Magedoni`**) + stray spaces `7: 9`, `37: 9-11` |
| 147 | `maya_postclassic_c` | Maya civilization – Postclassic period | `Ustaarabu wa Maya - kipindi cha Postclassic` | `Ustaarabu wa Maya – Kipindi cha Baada ya Kiklasiki` *(or `Kipindi cha Postklasiki`)* | Lowercase `kipindi` + untranslated `Postclassic` |
| 149 | `Dionysius_Exiguus` | Dionysius Exiguus, inventor of Anno Domini | `Dionysius Exiguus, mvumbuzi wa Anno Domini` | `Dionisio Mdogo, mvumbuzi wa Anno Domini` *(or keep `Dionysius Exiguus`)* | Latin name `Dionysius Exiguus` |
| 150 | `Umayyad_c` | Umayyad | `Umayyad` | `Waumayya` *(or `Umayyad`)* | Untranslated dynasty/caliphate label |
| 154 | `al-azhar` | Al-Azhar University established in Cairo | `Chuo Kikuu cha Al-Azhar kimeanzishwa huko Cairo` | `Chuo Kikuu cha Al-Azhar kilianzishwa huko Kairo` | English `Cairo` → `Kairo`; tense `kilianzishwa` |
| 162 | `joseph_jacob_reunited` | Joseph and Jacob reunited in Egypt – 1728 B.C.E. (Gen 45:11; 47:9) | `Joseph na Jacob waliungana tena huko Misri - 1728 B.C.E. (Mwa 45:11; 47: 9)` | `Yosefu na Yakobo waungana tena huko Misri – 1728 K.W.K. (Mwa 45:11; 47:9)` | English `Joseph`, `Jacob`, `B.C.E.`, stray space `47: 9` |
| 163–165 | `king_south_light_c`, `king_north_light_c`, `daniel2_iron_c` | `...from Daniel 11` / `Iron legs from Daniel 2` | `...kutoka Daniel 11` / `Miguu ya chuma kutoka kwa Daniel 2` | `...kutoka Danieli 11` / `Miguu ya chuma kutoka Danieli 2` | English `Daniel` → `Danieli`; L165 `kutoka kwa` ("from a person") → `kutoka` |
| 172 | `vandals` | Kingdom of the Vandals and Alans 435 – 534 | `Ufalme wa Vandals na Alans 435 - 534` | `Ufalme wa Wavandali na Waalani 435 – 534` | Untranslated `Vandals` & `Alans` |
| 173 | `francia` | c. 481/509 – 843, Merovingian until 751, then Carolingian | `c. 481/509 - 843, Merovingian hadi 751, kisha Carolingian` | `k. 481/509 – 843, Wamerovingi hadi 751, kisha Wakarolingi` | Untranslated `Merovingian` / `Carolingian` + `c.` |
| 174 | `francia_c` | Kingdom of the Franks | `Ufalme wa Franks` | `Ufalme wa Wafranki` | Untranslated `Franks` |
| 179 | `tribulation` | The Great Tribulation (Mark 13:19; Daniel 12:1; Matt 24:21, 22) | `Dhiki Kuu (Marko 13:19; Danieli 12: 1; Matt 24:21, 22)` | `Dhiki Kuu (Marko 13:19; Danieli 12:1; Mt 24:21, 22)` | Untranslated `Matt` → `Mt` (or `Mathayo`), stray space `12: 1` |
| 441 | `Medopersia_c` | Medo-Persia | `Medo-Persia` | `Umedi na Uajemi` *(or `Umedi-Uajemi`)* | Untranslated English (cf. L233 `Uajemi`) |
| 444 | `Angloamerica_c` | Anglo-America | `Anglo-America` | `Uingereza na Marekani` *(or `Anglo-Amerika`)* | Untranslated `America` |
| 450 | `daniel2_6` | Alexander the Great | `Alexander Mkuu` | `Aleksanda Mkuu` | English `Alexander` |
| 497–498, 501 | `Julius`, `Caligula`, `Vespasian` | Roman emperors | `Julius`, `Caligula`, `Vespasian` | `Yulio`, `Kaligula`, `Vespasiano` | Untranslated Latin/English spellings *(optional if keeping Latin names)* |
| 504 | `oxyrhynchus` | Oxyrhynchus Papyri | `Oxyrhynchus papyri` | `Hati za Mafunjo za Oxyrhynchus` | Untranslated `papyri` |
| 507 | `ming-dynasty_c` | Ming dynasty in imperial China | `Nasaba ya Ming katika Imperial China` | `Nasaba ya Ming katika China ya Kifalme` | Untranslated `Imperial China` |
| 511, 518 | `western-xia_c`, `western-han_c` | `Western Xia`, `Western Han` | `Western Xia`, `Western Han` | `Xia ya Magharibi`, `Han ya Magharibi` | Untranslated `Western` |
| 519 | `eastern-han_c` | Eastern Han | `Mashariki Han` | `Han ya Mashariki` | Inverted English word order `Mashariki Han` |
| 512, 514 | `Copernicus`, `Newton` | `Nicolaus Copernicus`, `Isaac Newton` | `Nicolaus Copernicus`, `Isaac Newton` | `Nikolao Koperniko`, `Isaka Newton` *(or keep `Nicolaus Copernicus`, `Isaac Newton`)* | Untranslated Latin/English first names |
| 530 | `Teotihuacan_c` | Teotihuacan | `Teotihuacan` | `Teotihuakani` *(or keep `Teotihuacan`)* | Optional Swahili adaptation |
| 532 | `Mamluk_c` | Mamluk Sultanate | `Mamluk Sultanate` | `Usultani wa Mamluki` | Untranslated `Sultanate` |
| 540 | `lombard_c` | Lombard Kingdom | `Ufalme wa Lombard` | `Ufalme wa Walombardi` | Untranslated `Lombard` |

### B. Footnotes Cluster (L349–L369)

Unlike most other languages, **19 of the 21 rows** in L349–L369 (`Ham_fn`, `Canaan_fn`, `Aram_fn`, `Elam_fn`, `Asshur_fn`, `Casluh_fn`, `Edom_fn`, `Moab_fn`, `Ammon_fn`, `Midian_fn`, `Amalek_fn`, `Teman_fn`, `Sidon_fn`, `Heth_fn`, `Jebusite_fn`, `Lud_fn`, `Ishmael_fn`, `Amorite_fn`, `Hivite_fn`) are already properly translated into Swahili with clean verse formatting (`1) Wamisri: Zaburi 105:23`, `2) Wakanaani: Yoshua 13:3`, etc.). Only **2 rows** in this block need correction:

| Line | Key | English | Current `text` | Proposed Fix | Issue |
|---:|---|---|---|---|---|
| 355 | `Cush_fn` | 7) Ethiopians [Cushites]: 2 Kings 19:9 | `7) Mwethiopia [Mkushi]: 2 Wafalme 19:9` | `7) Waethiopia [Wakushi]: 2 Wafalme 19:9` | Singular `Mwethiopia [Mkushi]` instead of plural `Waethiopia [Wakushi]` (all 19 other footnotes use plural `Wa-`) |
| 365 | `Judith` | Judith? | `Judith?` | `Yudithi?` | Untranslated English; JW Swahili NWT (Mwanzo 26:34) uses **`Yudithi`** |

### C. Untranslated & Non-NWT Biblical Proper Names (150 rows in L181–L434)

Most of the genealogy, judge, king, and prophet entries in L181–L434 were left in raw English (`Adam`, `Seth`, `Jacob`, `Joseph`, `David`, `Esther`, `Girgashite`, `Hivite`, etc.) or given ALL-CAPS (`TEMAN`, `ZEPHO`, `AMOS`). Below is the verified JW Swahili NWT (*Biblia Takatifu—Tafsiri ya Ulimwengu Mpya*, `jw.org/sw`) mapping across all **150** rows (excluding L184, L185, L208, L226, L244, L282, L400, L401, L420, L431 in Section 1; L190, L371 in Section 4; L382 in Section 5; and the 12 names identical in English and Swahili NWT: `Reu`, `Tola`, `Ezra`, `Esau/`, `Mishma`, `Tema`, `Timna`, `Baasha`, `Zimri`, `Elisha`, `Hoshea`, `Hosea`):

- **Patriarchs & Genesis 11 (L181–L199):** `Adam` (L181) → `Adamu`, `Seth` (L182) → `Sethi`, `Enosh` (L183) → `Enoshi`, `Jared` (L186) → `Yaredi`, `Methuselah` (L188) → `Methusela`, `Lamech` (L189) → `Lameki`, `Shem` (L191) → `Shemu`, `Arpachshad` (L192) → `Arpakshadi`, `Shelah` (L193) → `Shela`, `Eber` (L194) → `Eberi`, `Peleg` (L195) → `Pelegi`, `Serug` (L197) → `Serugi`, `Nahor` (L198) → `Nahori`, `Terah` (L199) → `Tera`.
- **Patriarchs, Judges & Post-Exilic Figures (L202–L237):** `Jacob` (L202) → `Yakobo`, `Joseph` (L203) → `Yosefu`, `Othniel` (L205) → `Othnieli`, `Ehud` (L206) → `Ehudi`, `Shamgar` (L207) → `Shamgari`, `Gideon` (L209) → `Gideoni`, `Jair` (L211) → `Yairi`, `Jephthah` (L212) → `Yeftha`, `Ibzan` (L213) → `Ibzani`, `Elon` (L214) → `Eloni`, `Abdon` (L215) → `Abdoni`, `Samson` (L216) → `Samsoni`, `David` (L219) → `Daudi`, `Esther` (L225) → `Esta`, `Joshua` (L228) → `Yoshua`, `Augustus` (L230) → `Augusto`, `Tiberius` (L231) → `Tiberio`, `Claudius` (L232) → `Klaudio`, `Jehoiada` (L234) → `Yehoyada`, `Haggai` (L235) → `Hagai`, `Zerubbabel (Luka 3:27)` (L236) → `Zerubabeli (Luka 3:27)`, `Jacob/` (L237) → `Yakobo/`.
- **Jacob's Family, Tribes & Nahor/Keturah/Ishmael/Esau Lineages (L239–L313):** `Sarah` (L239) → `Sara`, `Hagar` (L240) → `Hagari`, `Haran` (L241) → `Harani`, `Reumah` (L242) → `Reuma`, `Milcah` (L243) → `Milka`, `Bethuel` (L246) → `Bethueli`, `Rebekah` (L247) → `Rebeka`, `Laban` (L248) → `Labani`, `Leah` (L249) → `Lea`, `Bilhah` (L251) → `Bilha`, `Zilpah` (L252) → `Zilpa`, `Reuben` (L253) → `Rubeni`, `Simeon` (L254) → `Simeoni`, `Issachar` (L257) → `Isakari`, `Zebulun` (L258) → `Zabuloni`, `Dinah` (L259) → `Dina`, `Ishmael` (L262) → `Ishmaeli`, `Benjamin` (L265) → `Benyamini`, `Dan` (L266) → `Dani`, `Naphtali` (L267) → `Naftali`, `Asher` (L269) → `Asheri`, `Uz, Buz, Kemuel,` (L270) → `Usi, Buzi, Kemueli,`, `Chesed, Hazo,` (L271) → `Kesedi, Hazo,`, `Pildash, Jidlaph` (L272) → `Pildashi, Yidlafu`, `Tebah` (L273) → `Teba`, `Gaham` (L274) → `Gahamu`, `Tahash` (L275) → `Tahashi`, `Maacah` (L276) → `Maaka`, `Mahalath/` (L277) → `Mahalathi/`, `Basemath` (L278) → `Basemathi`, `Reuel` (L279) → `Reueli`, `Nahath` (L280) → `Nahathi`, `Zerah` (L281) → `Zera`, `Mizzah` (L283) → `Miza`, `Adah` (L284) → `Ada`, `Eliphaz` (L285) → `Elifazi`, `TEMAN` (L286) → `Temani` (all-caps), `Omar` (L287) → `Omari`, `ZEPHO` (L288) → `Sefo` (all-caps), `Kenaz` (L289) → `Kenasi`, `Amalek` (L292) → `Amaleki`, `Oholibamah` (L293) → `Oholibama`, `Jeush` (L294) → `Yeushi`, `Jalam` (L295) → `Yalamu`, `Nebaioth` (L296) → `Nebayothi`, `Kedar` (L297) → `Kedari`, `Adbeel, Mibsam` (L299) → `Adbeeli, Mibsamu`, `Duma, Massa` (L300) → `Duma, Masa`, `Hadad` (L301) → `Hadadi`, `Jetur` (L303) → `Yeturi`, `Naphish` (L304) → `Nafishi`, `Kedemah` (L305) → `Kedema`, `Keturah` (L306) → `Ketura`, `Zimran` (L307) → `Zimrani`, `Jokshan` (L308) → `Yokshani`, `Medan` (L309) → `Medani`, `Midian` (L310) → `Midiani`, `Ishbak` (L311) → `Ishbaki`, `Shuah` (L312) → `Shua`.
- **Table of Nations & Cain's Line (L315–L379):** `Ham` (L315) → `Hamu`, `Wayebusi` (L319) → `Myebusi` (singular, matching `Mwamori`/`Mhamathi` and NWT Gen 10:16), `Girgashite` (L321) → `Mgirgashi`, `Hivite` (L322) → `Mhivi`, `Arkite` (L323) → `Mwarkia` (verified Gen 10:17), `Sinite` (L324) → `Msini`, `Arvadite` (L325) → `Mwarvadi`, `Zemarite` (L326) → `Msemari` (verified Gen 10:17), `Mizraim` (L330) → `Misraimu`, `Casluh` (L331) → `Kasluhimu` (verified Gen 10:14), `Lud` (L334) → `Ludi`, `Joktan` (L337) → `Yoktani`, `Almodad` (L338) → `Almodadi`, `Sheleph` (L339) → `Shelefu`, `Jerah` (L341) → `Yera`, `Hadoram` (L342) → `Hadoramu`, `Uzal` (L343) → `Uzali`, `Havilah` (L347) → `Havila`, `Jobabu` (L348) → `Yobabu`, `Irad` (L372) → `Iradi`, `Mehujaeli` (L373) → `Mehuyaeli`, `Jabal` (L375) → `Yabali`, `Jubali` (L376) → `Yubali`, `Zillah` (L377) → `Zila`, `Naamah` (L379) → `Naama`.
- **Kings & Prophets (L380–L434):** `Rehoboam` (L380) → `Rehoboamu`, `Abijah (Abijam)` (L381) → `Abiya (Abiyamu)`, `Jehoshaphat` (L383) → `Yehoshafati`, `Malkia Athaliah` (L386) → `Malkia Athalia`, `Yehoash` (L387) → `Yehoashi`, `Amasiah` (L388) → `Amazia`, `Uzziah (Azaria)` (L389) → `Uzia (Azaria)`, `Jeroboam` (L390) → `Yeroboamu`, `Nadab` (L391) → `Nadabu`, `Elah` (L393) → `Ela`, `Yehoash (peke yake)` (L402) → `Yehoashi (peke yake)`, `Jeroboam II` (L403) → `Yeroboamu II`, `AMOS` (L407) → `Amosi` (all-caps), `Joel` (L408) → `Yoeli`, `Jothamu` (L409) → `Yothamu`, `Ahaz` (L410) → `Ahazi`, `Amon` (L413) → `Amoni`, `Yehoahaz` (L415) → `Yehoahazi`, `Jehoiakim` (L416) → `Yehoyakimu`, `Jehoiachin` (L417) → `Yehoyakini`, `Zedekiah` (L418) → `Sedekia`, `Menahem` (L421) → `Menahemu`, `Pekahiah` (L422) → `Pekahia`, `Pekah` (L423) → `Peka`, `Zephania` (L428) → `Sefania`, `Nahum` (L429) → `Nahumu`, `Jeremiah` (L430) → `Yeremia`, `Daniel` (L432) → `Danieli`, `Ezekiel` (L433) → `Ezekieli`, `Obadiah` (L434) → `Obadia`.

---

## 4. Era Markers, Circa / Verse Markers & JW Swahili NWT Consistency

### A. Era Markers (`K.W.K.` / `W.K.`)
Verified on `jw.org/sw` (NWT Appendix B9 *Serikali Kuu za Ulimwengu Zilizotabiriwa na Danieli*): official JW Swahili uses **`K.W.K.`** (*Kabla ya Wakati wa Kawaida*) and **`W.K.`** (*Wakati wa Kawaida*), both with periods. Currently, **0 of 80 era rows** in `dictionary_sw.csv` use `K.W.K.` / `W.K.`:
- **49 rows** keep raw English `B.C.E.` / `C.E.`, including lowercase `b.c.e.` / `b.c.e` (L47, L78, L81), missing final period `B.C.E` (L75, L83), and periodless `CE` (L41, L57, L123–125, L468–470), plus `checked=True` L5 `BCE` (`B.C.E.`) and L6 `CE` (`C.E.`).
- **12 rows** use secular Swahili **`KK`** without periods (L106, L107, L109–111, L113, L120, L123, L129, L130, L159, L466).
- **2 rows** use **`KWK`** without periods (L43, L85).
- **2 rows** use English **`BC`** (L121 `c. 1046-771 BC`, L122 `Qin 221-207 BC`).
- **1 row** uses **`AD`** (L73 `AD 1008`).
- **3 rows** have a **stray extra `C.E.`** added where `english` has no era marker: L30 `ww1` (`1914-1918 C.E.`), L31 `ww2` (`1939-1945 C.E.`), L145 `mongol_empire` (`1206 - 1294 C.E.`).
- **Recommended:** Standardize all valid era markers to **`K.W.K.`** / **`W.K.`** (including L5 `BCE` and L457–L463, L467–L470) and drop the stray `C.E.` on L30, L31, L145.

### B. Circa (`c.`) & Verse Reference Spacing
- **29 rows** retain raw Latin/English **`c.`** (including `C 100` without period on L108, and unspaced `c.563-c.483` / `c.551-c.479` on L75, L78). → Standardize to Swahili **`k.`** (*karibu*, or Latin **`ca.`** if preferred — see `SW-3`).
- **3 rows** use uppercase English verse letters **`(V5)`**, **`(V10)`**, **`(V18, 19)`**, **`(V20)`**, **`(V21-24)`**, **`(V11, 12)`**, **`(V15, 16)`**, **`(V28)`**, **`(V29)`**, **`(V30B)`**, **`(V31A)`** (L86, L88, L92). → Standardize to Swahili **`(m. 5)`** / **`(mst. 5)`**, etc.
- **26 rows** have stray spaces after `:` inside Scripture citations (`6: 1`, `4: 5`, `3: 1`, `37: 2`, `7: 6`, `11: 3`, `11: 2`, `11: 32-39`, `24: 3`, `3: 1`, `17: 3`, `18: 9, 10`, `38: 1`, `25: 31-33`, `15: 50-53`, `4: 15-17`, `13: 9`, `5: 9, 10`, `20: 4, 6`, `7: 9, 14`, `37: 9-11`, `47: 9`, `12: 1`, `7: 4`, `7: 5`, `7: 6`, `7: 7`, `12: 9`, `7: 6` across L23, L45, L57, L82–85, L94, L96, L134, L136–141, L162, L179, L435–438, L464, L465). → Close all spaces (`6:1`, `4:5`, etc.).

### C. JW Swahili NWT (*Tafsiri ya Ulimwengu Mpya*) Consistency
Verified against the current revised Swahili NWT (`t-u-m`, `jw.org/sw`):
- **L12 `Deluge`:** `Mafuriko` → **`Gharika`** (NWT term for the Flood).
- **L14 `temple1` & L25 `jesus_service`:** `Nisan` / `ZIV` → **`Nisani`** / **`Zivu`** (NWT Appendix B15).
- **L24 `69weeks2`:** `Wiki 69 kwa Masihi - Danieli 9:25` → `Majuma 69 hadi kwa Masihi – Danieli 9:25` (or `Wiki 69 hadi kwa Masihi`).
- **L66 `jehovahs_witnesses` & L69 `new_world_translation2`:** `Bibilia` → **`Biblia`**; L69 `"Tafsiri ya Ulimwengu Mpya ya Maandiko Matakatifu" Iliyorekebishwa...` (move modifier after head noun, fix `kwa dijiti` → `kidijiti`).
- **L134 `destruction_babylon`, L440 `Babylon_c`, L445 `daniel2_1`, L447 `daniel2_3`:** `Babeli` / `Babeli Mkuu` / `Nebukadreza` → revised NWT uses **`Babiloni`**, **`Babiloni Mkubwa`** (Ufunuo 17:5), and **`Nebukadneza`** (Danieli 2:1).
- **L137–L140 (`sheep_goat`, `anointed`, `armageddon`, `millennium`):** Fix `Wakazi wa Dunia` → `Wakazi wa dunia`; `Kukusanya kwa Watawala` → `Kukusanywa kwa watawala` (passive); `Vita ya Amagedoni` → `Vita vya Har–Magedoni` (concord `vita vya` + NWT `Har–Magedoni`); `utawala wake wa miaka 1000` → `utawala wake wa miaka 1,000`.
- **L190 `Noah` & L371 `Abel`:** `Nuhu` (Islamic/older Protestant usage) → **`Noa`**; `Habili` (Islamic/Quranic usage) → **`Abeli`** (verified `1 Mambo ya Nyakati 1:3` & `Waebrania 11:4` on `jw.org/sw`).

---

## 5. Grammar, Capitalization, Typography & Script Cleanup

| Line | Key | Current `text` | Proposed Fix | Issue |
|---:|---|---|---|---|
| 11 | `to` | `kwa` | `hadi` | Used in date spans (`born to died` in `6000.py`); `kwa` is unnatural for time ranges (cf. L13, L20, L21, L27 `hadi`) |
| 54 | `luther` | `Tafsiri ya Bibilia ya Luther mnamo Septemba 1522` | `Tafsiri ya Biblia ya Luther mnamo Septemba 1522` | Non-standard `Bibilia` → **`Biblia`** |
| 55 | `tyndale` | `Tafsiri ya Bibilia ya Kiingereza na Tyndale 1536` | `Tafsiri ya Biblia ya Kiingereza ya Tyndale 1536` | Non-standard `Bibilia` + `na` ("by" agent) → `ya` |
| 58 | `ransom` | `Katikati ya wiki "dhabihu ya kukomesha" Danieli 9:27` | `Katikati ya juma "dhabihu na toleo vitakoma" (Danieli 9:27)` *(or `... "dhabihu kukoma" Danieli 9:27`)* | Unnatural `dhabihu ya kukomesha` ("sacrifice of stopping") |
| 61 | `declaration_independence` | `Azimio la Uhuru wa koloni 13 huko Amerika 1776` | `Azimio la Uhuru la makoloni 13 huko Amerika 1776` | Plural of `koloni` is **`makoloni`**; concord `Azimio ... la` |
| 64 | `septuagint` | `Septuagint LXX iliyotafsiriwa` | `Septuaginta LXX ilitafsiriwa` | Participial fragment `iliyotafsiriwa` → finite `ilitafsiriwa` |
| 71 | `codex_sinaiticus` | `Codex sinaiticus imeandikwa` | `Codex Sinaiticus iliandikwa` | Lowercase `sinaiticus`; tense `iliandikwa` |
| 72 | `codex_vaticanus` | `Codex Vaticanus imeandikwa` | `Codex Vaticanus iliandikwa` | Tense `iliandikwa` (historical past) |
| 97 | `time_of_end2` | `Siku za mwisho` | `Siku za Mwisho` | Match title capitalization in L96 (`Siku za Mwisho`) |
| 100 | `babel` | `Mnara wa Babeli Kujengwa` | `Mnara wa Babeli ulijengwa` | Capitalized infinitive `Kujengwa` → finite past `ulijengwa` |
| 144 | `holy_roman_empire_c` | `Milki Takatifu ya Roma - inayojulikana kama Dola Takatifu ya Roma ya Taifa la Ujerumani baada ya 1512` | `Dola Takatifu ya Roma – iliyojulikana kama Dola Takatifu ya Roma ya Taifa la Ujerumani baada ya 1512` | Mixes `Milki` and `Dola` in the same sentence |
| 175 | `100_years_war` | `Vita vya Miaka Mia 1337-1453` | `Vita vya Miaka Mia Moja 1337–1453` | Missing `Moja` (`Mia Moja` = "Hundred") |
| 177 | `sui_dynasty` | `581-618 nasaba ya Sui` | `581-618 Nasaba ya Sui` | Lowercase `nasaba` |
| 382 | `Asa` | `ASA` | `Asa` | All-caps `ASA` |
| 449 | `daniel2_5` | `ya Wayahudi kwenda Yerusalemu` | `wa Wayahudi Yerusalemu` *(following `amri ya kurudi`)* | Concord alignment with L448 |
| 453 | `daniel2_9` | `Huharibu Yerusalemu` | `Anaharibu Yerusalemu` | Person/empire concord matching L452 `Anatawala` |
| 454 | `daniel2_10` | `Wakati wa Vita vya Kwanza vya Dunia,` | `Wakati wa Vita vya Kwanza vya Ulimwengu,` | Consistency with L30 `Vita vya Kwanza vya Ulimwengu` |
| 500 | `Galba-Otho-Vitellius` | `Galba, Otho na Vitellius (Mwaka wa Watawala wanne)` | `Galba, Otho na Vitellius (Mwaka wa Watawala Wanne)` | Capitalize `Wanne` in title |
| 503 | `nicaea1` | `Baraza la kwanza la Nicaea` | `Baraza la Kwanza la Nisea` | Capitalize `Kwanza`; Swahili `Nisea` |
| 516 | `western-zhou_c` | `Zhou Magharibi` | `Zhou ya Magharibi` | Harmonize with L517 `Zhou ya Mashariki` |
| 522 | `northern-dynasties_c` | `Nasaba za kaskazini` | `Nasaba za Kaskazini` | Capitalize proper-noun phrase |
| 523 | `southern-dynasties_c` | `Nasaba za kusini` | `Nasaba za Kusini` | Capitalize proper-noun phrase |

---

## Questions Before Applying Changes

1. **`SW-1` — Apply the unambiguous fixes?** (Sections 1–3 & 5: restoring dropped Deborah & Jael on L208, truncated `pdf_subject` on L4, duplicated `Kutoka kutoka` on L42, `Job`/`Lot`/`Song`/`Vandals` homonyms, `Schammah`/`Schallum`/`Jeoahaz`/`Habakuk`/`Socates` corruptions, voice/syntax blunders on L15/L82/L99/L148/L448/L452, `Lachish reliefs` L115, `Idara`→`Mgawanyiko` L43/L45, `Unyogovu`→`Mateso` L83/L101, `inachukua`→`inarudisha` L68, untranslated English prose/names, L355/L365, and grammar/typography/capitalization cleanup.)
2. **`SW-2` — Era markers (`K.W.K.` / `W.K.` vs `B.C.E.` / `C.E.`):** Standardize all 80 era rows (currently mixing `B.C.E.`, `b.c.e.`, `B.C.E`, `C.E.`, `CE`, `KK`, `KWK`, `BC`, and `AD`, including `checked=True` L5 `BCE`) to official JW Swahili NWT **`K.W.K.`** and **`W.K.`** (verified in Appendix B9 on `jw.org/sw`), and strip the stray `C.E.` added to L30, L31, and L145?
3. **`SW-3` — Circa (`k.` vs `ca.` vs `c.`) & verse/Watchtower markers:** Standardize all 29 circa markers (`c.`, `C `) to Swahili **`k.`** (*karibu*), Latin **`ca.`** (also seen on `jw.org/sw`), or keep **`c.`**? And standardize `(V5)`–`(V31A)` (L86, L88, L92) and `(W20 Mei)` (L95) to **`(m. 5)`** / **`(mst. 5)`** and **`(w20 Mei)`**?
4. **`SW-4` — JW Swahili NWT biblical spellings & terminology (`t-u-m` revised NWT vs. older/traditional usage):** Standardize all biblical names and terms to the current revised JW Swahili NWT (`jw.org/sw`) — e.g., **`Noa`** (L190 vs. `Nuhu`), **`Abeli`** (L371 vs. `Habili`), **`Babiloni`** / **`Babiloni Mkubwa`** (vs. `Babeli` / `Babeli Mkuu`), **`Nebukadneza`** (vs. `Nebukadreza`), **`Har–Magedoni`** (L141 vs. `Armageddon`), **`Gharika`** (L12 vs. `Mafuriko`), **`Serikali Kuu ya Ulimwengu ya Uingereza na Marekani`** (L90, L132, L455), and full Swahili NWT genealogy spellings across L181–L434?
