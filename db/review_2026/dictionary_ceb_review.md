# Audit & Proposed Fixes for `db/dictionary_ceb.csv` (Branch `6.12`)

## Applied Status (2026-12-02, branch `6.12`)

- **Applied:** **219 active rows** updated in column `text` (`row[1]`) of [dictionary_ceb.csv](../dictionary_ceb.csv). Header row, all 33 `deprecated` rows, and all non-text columns (`c != 1`) were preserved unchanged.
- **Confirmed Conventions Applied:**
  - **CEB-1:** Standardized all era markers across the file (including `L5`, `L6`, and prose rows) to official JW Cebuano **`W.K.P.`** / **`K.P.`**, and removed spurious `C.E.`/`c.e.` markers where English has none (`L30`, `L31`, `L77`, `L145`).
  - **CEB-2:** Standardized all circa markers (`c.`/`C.`/`C`) to natural JW Cebuano **`mga`**, verse markers in `L86`, `L88`, `L92` to **`(b. 5)`** etc., and `(W20 Mayo)` to **`(w20 Mayo)`** (`L95`).
  - **CEB-3:** Applied official JW Cebuano NWT spellings across biblical proper names (`Rebeca`, `Lea`, `Dina`, `Aser`, `Tahas`, `Mahalat`, `Basemat`, `Nahat`, `Zera`, `Sama`, `Jeus`, `Zila`, `Pildas, Jidlap`, `Midian`, etc.).
  - **CEB-4:** Applied all unambiguous fixes across Sections 1–5 (`Barak, Debora, Jael`, `rome2`, `new_world_translation1`/`2`, `daniel2_iron_c` `mga bitiis`, `daniel2_8` `Nagmando sa Israel`, `king_south`/`king_north`, `Tang`/`Panahon sa Angkor`/`Panahon sa Edo`/`Caligula`/`Habagatang Song`, `King James`, all 12 footnote fixes, stray verse-reference spaces, JW Cebuano NWT book names `1 Corinto`/`Buhat`/`Salmo`/`Maghuhukom`/`Mateo`, `gibawtismohan`, and `kalibotan`).
- **Verification:** Passed all structural and content checks (573 LF-terminated lines, 15 columns per row, 0 edits to deprecated rows or non-text columns, 3/3 cuneiform parity on `gilgamesh`/`ur3`/`hammurabi`, `Barak` restored, 0 accidental residual English/circa/era/verse-space/ZWSP issues).

## Summary of Findings

Out of **539 active translatable rows** (572 total data rows, 33 `deprecated`) in [dictionary_ceb.csv](../dictionary_ceb.csv), **26 / 539** are marked `checked=True` — and all 26 are purely numeric date spans (`L471`–`L496`). None of the prose, biblical name, footnote, or era rows have been checked yet (`0` non-numeric rows checked).

A full read-only scan and row-by-row inspection (confirmed against official JW Cebuano *Bag-ong Kalibotang Hubad sa Balaang Kasulatan* on `jw.org/ceb`) identified **207 active rows** with critical semantic inversions, dropped names, Google Translate homonym/phonetic corruptions, untranslated English/French fragments, stray spaces in Bible verse references, and inconsistent era/circa/NWT conventions (plus 14 additional purely `B.C.E.`/`C.E.` rows if switching to JW Cebuano `W.K.P.`/`K.P.`):

> **Structural & Unicode Check (Clean):** 573 LF-terminated lines, 15 columns on every row, zero invisible characters (`\u200b`, `\ufeff`, `\u200c`, `\u200d`), zero non-NFC characters, zero cross-script homoglyphs, and byte-exact Sumerian cuneiform signs on `gilgamesh` (`L117`), `ur3` (`L151`), and `hammurabi` (`L152`).
>
> **Intentional Layout Choices Preserved:** Do **not** alter the Cebuano numeral linker fragments (`ka bulan`, `ka adlaw`, `ka tuig` at `L7`–`L10`, `L16`–`L18`), blank `age_kings` (`L19`), or the natural Cebuano VSO/passive multi-line box splits in `daniel2_1`–`daniel2_2` (`L445`–`L446`: `Jerusalem gilaglag ni / Haring Nabucodonosor`), `daniel2_6`–`daniel2_7` (`L450`–`L451`: `Persia gisakop ni / Alejandrong Bantogan`), and `daniel2_10`–`daniel2_12` (`L454`–`L456`). Also note that `Hoshea` (`L424`) and `Hosea` (`L425`) both validly translate as `Oseas` in JW Cebuano NWT (`2 Hari 17` and book of `Oseas`).

| Issue Category | Affected Active Rows | Examples |
|---|---:|---|
| **1. Critical factual, dropped-content, copy-paste & semantic-inversion bugs** | 33 | `Barak` (`L208`): **dropped Deborah & Jael**; `rome2` (`L41`): **dropped `2`** and inverted `2 Timothy written` → `gisulat ni Timoteo` ("written by Timothy"!); `new_world_translation1` (`L68`): `nag-usab sa ngalan nga Jehova` ("changed the name Jehovah" instead of reintroduced!); `daniel2_iron_c` (`L165`): `mga tiil` ("feet") instead of **`mga bitiis`** ("legs"); `daniel2_8` (`L452`): `Israel gisakop` ("conquered Israel") instead of `Nagmando sa Israel`; `Amalek` (`L292`) & `Jeush` (`L294`): duplicate nonsense **`Sia`**; `Lot` (`L244`): **`Daghan`** ("many"); `Israel` (`L238`): **`Sinultihan`** ("language"); `Teman` (`L286`): **`Talawan`** ("coward"); `Caligula` (`L498`): **`Kalma`** ("calm"); `tang-dynasty1_c` (`L128`): **`Tango`**; `khmer_empire_c` (`L143`): **`Ang Baryo`** ("The Village"); `edo_c` (`L168`): **`EDO PERO SA JAPAN`** ("EDO BUT IN JAPAN"); `southern-song_c` (`L509`): **`Song-Song`**; `northern-dynasties_c` (`L522`): **`Mga Dinuko`** ("bowed down") |
| **2. Severe Google Translate blunders, garbled names & typos** | 46 | `timespan_judges2` (`L22`): `Oras` ("hour") → `Panahon`; `7times2` (`L29`): `7 nga mga higayon` ("occasions") → `7 ka panahon`; `king_james` (`L56`): `King Santiago Biblia` (`Santiago` for `James`!); `ransom` (`L58`): garbled `Sakripisyo aron mohunong sa`; `declaration_independence` (`L61`): Tagalog `Kalayaan` → `Kagawasan`; `affliction1` (`L101`): `pag-inflicktion`; `lachish_letters` (`L114`): `Lachish Vine`; `lachish_reliefs` (`L115`): `Lachish nga kahupayan` ("comfort"); `Manetho` (`L133`): `aegyptiacaaca`; 17 corrupted biblical names (`L240` `Hag`, `L247` `Rabekah`, `L249` `Lahing`, `L259` `Dino`, `L260` `Eau /`, `L269` `Asura`, `L275` `Tibhing`, `L280` `Pagkahath`, `L281` `Arah`, `L282` `Scommah`, `L287` `Iyo`, `L310` `Mananahom`, etc.) |
| **3. Untranslated English/French, footnotes (`*_fn`) & foreign proper names** | 42 | `ww2` (`L31`: `World War II`); `Alexander` (`L84`); `septuagint` (`L64`: `Translated`); `byzantine_empire_c` (`L525`); `gupta_empire_c` (`L529`: `GUPTA EMPIRE`); `oxyrhynchus` (`L504`); `Nero` (`L499`: French `Néron`); Chinese dynasties (`L510`–`L519` `Northern Song`, `Western Xia`, `Western Zhou`, `Western Han`, `Eastern Han`); 12 footnotes (`L349`–`L368`) with English `-ite` demonyms (`Elamite`, `Cushite`, `Ammonite`, `Temanite`), missing `Mga`, country-for-demonym (`Etiopia`), and stray spaces (`105: 23`) |
| **4. Era markers, `c.`/`mga`, verse markers & JW Cebuano NWT consistency** | 51 | Mixed `B.C.E.` / `C.E.` / `c.e.` / `BC` / `Ad` / `WKP` / `KP` (JW Cebuano uses **`W.K.P.`** / **`K.P.`**); mixed `c.` / `C.` / `C`; uppercase `(V5)`, `(V30B)` in `L86`, `L88`, `L92`; `W20 Mayo` (`L95`); stray spaces after `:` in 24+ Bible verse references (`L23`, `L45`, `L57`, `L82`, `L84`, `L85`, `L94`, `L96`, `L134`, `L136`–`L141`, `L162`, `L179`, `L349`–`L358`, `L464`–`L465`); NWT book names `1 Mga Taga-Corinto` → `1 Corinto`, `Mga Buhat` → `Buhat`, `Mga Salmo` → `Salmo`, `Bautismohan` → `bawtismohan` |
| **5. Grammar, capitalization, word order & typography** | 35 | English noun-modifier order (`Qing Dinastiya`, `Mongol Imperyo`, `Gutenberg Bibliya`), Title Case / ALL CAPS (`UmayYAD`, `IBN Sina`, `Al-ghazali`, `WU Zhou`), English ordinals (`14th`, `3rd`), `upat nga emperador` → `upat ka emperador` (`L500`), ASCII `-` vs en-dash `–`, missing `ang`/`ni`/`pinaagi sa` particles |

---

## 1. Critical Factual, Dropped-Content, Copy-Paste & Semantic-Inversion Bugs

| Line | Key | English | Current `text` | Proposed Fix | Issue |
|---:|---|---|---|---|---|
| 4 | `pdf_subject` | Timeline of human history from 4000 B.C.E. to present | `Timeline sa Katawhan` | `Timeline sa kasaysayan sa tawo gikan sa 4000 W.K.P. hangtod karon` *(or `B.C.E.` — see CEB-1)* | Truncated: dropped `history from 4000 B.C.E. to present` |
| 25 | `jesus_service` | 3.5 years of Jesus’ service, executed Nisan 14, 33 C.E. | `3.5 ka tuig sa pag-alagad ni Jesus, gipahamtang ang Nisan 14th, 33 c.e.` | `3.5 ka tuig nga pag-alagad ni Jesus, gipatay sa Nisan 14, 33 K.P.` | `gipahamtang ang Nisan 14th` = "Nisan 14th was imposed/enacted"; English ordinal `14th`; `c.e.` |
| 40 | `rome1` | Paul’s first imprisonment in Rome c. 59-61 C.E. | `Ang Una nga Bilanggo ni Pablo sa Roma C. 59-61 C.E.` | `Unang pagkabilanggo ni Pablo sa Roma, mga 59-61 K.P.` | `Bilanggo` = "prisoner" instead of `pagkabilanggo` ("imprisonment") |
| 41 | `rome2` | Paul’s second imprisonment in Rome c. 65 C.E., 2 Timothy written, Paul executed | `Ikaduha nga pagkabilanggo ni Pablo sa Roma C. 65 KP, gisulat ni Timoteo, gipatay si Pablo` | `Ikaduhang pagkabilanggo ni Pablo sa Roma, mga 65 K.P., gisulat ang 2 Timoteo, gipatay si Pablo` | **Dropped `2`** from `2 Timothy` AND inverted `gisulat ni Timoteo` ("written *by* Timothy")! |
| 46 | `event_temple_rebuilt` | Temple in Jerusalem rebuilt 515 B.C.E. | `Templo sa Jerusalem gitukod pag-usab ang 515 B.C.E.` | `Templo sa Jerusalem gitukod pag-usab niadtong 515 W.K.P.` | `ang 515 B.C.E.` makes the year the grammatical subject ("515 B.C.E. was rebuilt"!) |
| 47 | `event_jerusalem_rebuilt` | Jerusalem wall rebuilt 455 B.C.E. | `Ang bungbong sa Jerusalem nagtukod pag-usab sa 455 B.C.E.` | `Ang paril sa Jerusalem gitukod pag-usab niadtong 455 W.K.P.` | **Active voice** `nagtukod` ("the wall rebuilt [something]") + `bungbong` (house wall) instead of `paril` (city wall) |
| 68 | `new_world_translation1` | “New World Translation of the Holy Scriptures” released in Manchester, England on June 18, 1960, reintroduces the name Jehovah in many parts of the Bible | `Bag-ong Kalibotang Hubad sa Balaang Kasulatan nga gipagawas sa Manchester, England kaniadtong Hunyo 18, 1960, nag-usab sa ngalan nga Jehova sa daghang mga bahin sa Bibliya` | `Ang “Bag-ong Kalibotang Hubad sa Balaang Kasulatan” nga giluwatan sa Manchester, England niadtong Hunyo 18, 1960, nagpasig-uli sa ngalang Jehova sa daghang bahin sa Bibliya` | **Theological inversion:** `nag-usab` = **"changed/altered** the name Jehovah" instead of `nagpasig-uli` ("restored/reintroduced") |
| 73 | `leningrad_codex` | Leningrad Codex written in Cairo 1008 C.E. | `Gisulat sa Leningrad Codex sa Cairo Ad 1008` | `Gisulat ang Leningrad Codex sa Cairo niadtong 1008 K.P.` | `sa Leningrad Codex` = "written *in* Leningrad Codex" (wrong case marker) + `Ad 1008` |
| 83 | `affliction` | 400-year affliction (Acts 7:6) – Ishmael 1913 B.C.E. | `400 ka tuig nga pagpamulong (Mga Buhat 7: 6) - Ishmael 1913 B.C.E` | `400 ka tuig nga pagpaantos (Buhat 7:6) – Ismael 1913 W.K.P.` | **`pagpamulong`** = "speaking/discourse" (completely unrelated to `affliction`!) + stray space `7: 6` |
| 86 | `king_north` | Seleucus I Nicator (v5) Syria to Antiochus III (v10) and Seleucus IV (v18, 19) down to Octavian (v20) and Tiberius (v21-24) | `Seleucus I Nicator (V5) Syria sa Antioquia III (V10) ug Seleucus IV (V18, 19) hangtod sa Octavian (V20) ug Tiberius (V21-24)` | `Seleucus I Nicator (b. 5) sa Sirya hangtod kang Antiochus III (b. 10) ug Seleucus IV (b. 18, 19) hangtod kang Octavian (b. 20) ug Tiberius (b. 21-24)` | Mistranslated **`Antiochus III`** as **`Antioquia III`** (the city Antioch!) + uppercase `(V5)` etc. (see CEB-2) |
| 88 | `king_south` | Ptolemy I, II, III, IV (v11, 12), V (v15, 16) to the Battle of Actium 31 B.C.E. | `Ptolemy I, II, III, IV (V11, 12), V (V15, 16) hangtod sa panggubatan nga aktor 31 B.C.E.` | `Ptolemy I, II, III, IV (b. 11, 12), V (b. 15, 16) hangtod sa Gubat sa Actium, 31 W.K.P.` | **`panggubatan nga aktor`** = **"battle actor"** (Actium misread as "actor"!) + uppercase `(V11, 12)` |
| 99 | `notre-dame` | Notre-Dame de Paris built 1163-1260 | `Ang Notre-Dame de Paris nagtukod 1163-1260` | `Gitukod ang Notre-Dame de Paris, 1163-1260` | **Active voice** `nagtukod` ("Notre-Dame built [something]") |
| 128 | `tang-dynasty1_c` | Tang | `Tango` | `Tang` | **Google Translate homonym:** Tang dynasty → **`Tango`** (the dance!) |
| 131 | `siloam-tunnel` | Hezekiah extends Siloam tunnel | `Si Ezechias naghatag Siloam Tunnel` | `Gipalapdan ni Ezequias ang tunel sa Siloam` | **`naghatag`** = "gave" instead of "extended"; `Ezechias` → NWT `Ezequias`; untranslated `Siloam Tunnel` |
| 141 | `great_crowd` | A great crowd survives Armageddon (Revelation 7:9, 14; Psalm 37:9-11) | `Ang usa ka dakung panon nga nagpabiling armagedon (Pinadayag 7: 9, 14; Salmo 37: 9-11)` | `Usa ka dakong panon ang maluwas sa Armagedon (Pinadayag 7:9, 14; Salmo 37:9-11)` | **`nagpabiling armagedon`** = "remaining Armageddon" (loses "survives" + lowercase `armagedon` + missing `ang`) |
| 143 | `khmer_empire_c` | Khmer Empire - Angkor period | `Khmer Imperyo - Ang Baryo` | `Imperyong Khmer – Panahon sa Angkor` | **`Ang Baryo`** = **"The Village / Barrio"** (corrupted `Angkor period`!) |
| 148 | `Teotihuacan` | Largest city in the Americas, pyramids built c. 200 C.E. | `Labing dako nga lungsod sa Amerika, ang mga piramide nagtukod c. 200 c.e.` | `Kinadak-ang siyudad sa Amerika, gitukod ang mga piramide mga 200 K.P.` | **Active voice** `nagtukod` ("pyramids built [something]") + `c.e.` |
| 159 | `xia-dynasty2` | c. 2070 – c. 1600 B.C.E.; era first alluded to during the Western Zhou period | `c. 2070 - c. 1600 BC; Ang una nga natapos sa panahon sa panahon sa Western Zhou` | `mga 2070 – mga 1600 W.K.P.; yugto nga unang gihisgotan panahon sa Kasadpang Zhou` | Mistranslated `era first alluded to` as **`una nga natapos`** ("first ended"!) + duplicated `sa panahon sa panahon` + `Western Zhou` |
| 165 | `daniel2_iron_c` | Iron legs from Daniel 2 | `Puthaw nga mga tiil gikan sa Daniel 2` | `Puthaw nga mga bitiis gikan sa Daniel 2` | **Factual error:** `mga tiil` = **feet** (Anglo-America), whereas Rome is `mga bitiis` (**legs**) per JW Cebuano Daniel 2:33! |
| 168 | `edo_c` | Edo period in Japan | `EDO PERO SA JAPAN` | `Panahon sa Edo sa Japan` | **`PERO`** = **"BUT"** (Spanish/Cebuano conjunction for `period`!) + ALL CAPS |
| 208 | `Barak` | Barak, Deborah, Jael | `Barak` | `Barak, Debora, Jael` | **Dropped `Deborah` and `Jael`** |
| 238 | `Israel` | Israel | `Sinultihan` | `Israel` | **`Sinultihan`** = **"language / speech"**! |
| 244 | `Lot` | Lot | `Daghan` | `Lot` | **Google Translate homonym:** `Lot` → **`Daghan`** ("many / a lot") |
| 286 | `Teman` | Teman | `Talawan` | `Teman` | **`Talawan`** = **"coward"**! |
| 292 | `Amalek` | Amalek | `Sia` | `Amalek` | **Copy-paste / garbage token `Sia`** (identical to `L294`) |
| 294 | `Jeush` | Jeush | `Sia` | `Jeus` *(or `Jeush` — see CEB-3)* | **Copy-paste / garbage token `Sia`** (identical to `L292`) |
| 452 | `daniel2_8` | Rules over Israel | `Israel gisakop` | `Nagmando sa Israel` | `gisakop` = "conquered" (copying `L447`/`L450`) instead of "Rules over" |
| 498 | `Caligula` | Caligula | `Kalma` | `Caligula` | **`Kalma`** = **"calm"**! |
| 509 | `southern-song_c` | Southern Song | `Song-Song` | `Habagatang Song` | Dropped `Southern` and duplicated `Song-Song` |
| 522 | `northern-dynasties_c` | Northern dynasties | `Mga Dinuko sa Northern` | `Amihanang mga Dinastiya` | **`Mga Dinuko`** = **"bowed/stooped down"** + untranslated `Northern` |
| 523 | `southern-dynasties_c` | Southern dynasties | `Dinastante sa Southern` | `Habagatang mga Dinastiya` | Garbled non-word **`Dinastante`** + untranslated `Southern` |
| 536 | `le_dynasty_c` | Lê dynasty | `Dê Dinastiya` | `Dinastiya sa Lê` | Corrupted dynasty name **`Dê`** instead of **`Lê`** + word order |
| 537 | `revival_le_dynasty_c` | Trịnh lords and Nguyễn lords | `Revival Lê Dinastiya` | `Mga Ginoong Trịnh ug mga Ginoong Nguyễn` | **Outdated source:** still translates old key `Revival Lê` instead of updated `Trịnh lords and Nguyễn lords` |

---

## 2. Severe Google Translate Blunders, Garbled Names & Typos

### A. Prose, Idioms & Historical Terms

| Line | Key | English | Current `text` | Proposed Fix | Issue |
|---:|---|---|---|---|---|
| 3 | `pdf_title` | 6,000 Years of Human History — A Timeline | `6000 ka tuig ang kasaysayan sa tawo mahanduraw` | `6,000 ka Tuig sa Kasaysayan sa Tawo — Usa ka Timeline` | Outdated phrasing (`mahanduraw` = "can be imagined"); dropped comma & `Timeline` |
| 14 | `temple1` | Nisan 1513 B.C.E. to Ziv 1034 B.C.E. | `Nisan 1513 B.C.E. sa Ziv 1034 B.C.E.` | `Nisan 1513 W.K.P. hangtod Ziv 1034 W.K.P.` | `sa` alone ("at/in") drops `to` (`hangtod`) |
| 22 | `timespan_judges2` | Time of the judges | `Oras sa Mga Maghuhukom` | `Panahon sa mga maghuhukom` | **`Oras`** = clock hour/o'clock (literal for `Time`) |
| 24 | `69weeks2` | 69 weeks to the Messiah – Daniel 9:25 | `69 ka semana sa Mesiyas - Daniel 9:25` | `69 ka semana hangtod sa Mesiyas – Daniel 9:25` | `sa Mesiyas` ("of the Messiah") drops `to` (`hangtod sa`) |
| 28 | `exile2` | Exile | `Paghingilin` | `Pagkadestiyero` *(or `Pagkabihag`)* | `Paghingilin` = "banishment/expulsion"; `L74` uses `gidestiyero` |
| 29 | `7times2` | 7 times – 2520 years to the Messianic Kingdom 1914 C.E. (Daniel 4:23) | `7 nga mga higayon - 2520 ka tuig sa Mesiyanikong Gingharian 1914 C.E. (Daniel 4:23)` | `7 ka panahon – 2520 ka tuig hangtod sa Mesiyanikong Gingharian 1914 K.P. (Daniel 4:23)` | **`mga higayon`** = "occasions" (JW Cebuano Daniel 4:23 uses **`panahon`**) + missing `hangtod` |
| 56 | `king_james` | King James Bible 1611 | `King Santiago Biblia 1611` | `Bibliya ni King James 1611` | **`Santiago`** = Spanish/Tagalog Saint James substituted for English monarch `King James`! |
| 58 | `ransom` | Middle of week “sacrifice to cease” Daniel 9:27 | `Tunga sa Semana "Sakripisyo aron mohunong sa" Daniel 9:27` | `Tungatunga sa semana “pahunongon ang paghalad” Daniel 9:27` | Garbled `"Sakripisyo aron mohunong sa"` + straight quotes (verified Daniel 9:27 on `jw.org/ceb`) |
| 61 | `declaration_independence` | Declaration of Independence of 13 colonies in America 1776 | `Pahayag sa Kalayaan sa 13 Koloniya sa Amerika 1776` | `Deklarasyon sa Kagawasan sa 13 ka Kolonya sa Amerika 1776` | Tagalog **`Kalayaan`** instead of Cebuano **`Kagawasan`** + missing linker `ka` |
| 63 | `dead_sea_scrolls` | Dead Sea Scrolls written | `Gisulat ang mga linukot nga mga scroll sa Patay nga Dagat` | `Gisulat ang Mga Linukot nga Basahon sa Patayng Dagat` | Redundant `mga linukot nga mga scroll` ("scrolls of scrolls"); `jw.org/ceb` uses `Mga Linukot nga Basahon sa Patayng Dagat` |
| 75 | `buddha` | The Buddha – Siddhartha Gautama c. 563–c. 483 B.C.E. | `Ang Buddha - Siddhatha Gautama C.563-C.483 B.C.E` | `Ang Buddha – Siddhartha Gautama, mga 563–mga 483 W.K.P.` | Typo **`Siddhatha`** (missing `r`), `C.563`, missing period on `B.C.E` |
| 76 | `buddha2` | Buddha alternatively c. 480-400 B.C.E. | `Buddha Alternatibo c. 480-400 B.C.E.` | `Buddha, sa laing banabana mga 480-400 W.K.P.` | Awkward literal noun/adj `Alternatibo` |
| 79 | `hijrah` | Hijrah – Journey from Mecca to Medina, July 16, 622 | `Hijrah - Pagbiyahe Mecca sa Medina 16 Hulyo 622` | `Hijrah – Panaw gikan sa Mecca paingon sa Medina, Hulyo 16, 622` | Missing `gikan sa ... paingon sa` ("from ... to") |
| 80 | `moses_escape` | 1553 B.C.E. Moses has to escape Egypt – Exodus 2:15, Acts 7:23 | `1553 B.C.E. Si Moises makaikyas sa Ehipto - Exodo 2:15, Buh. 7:23` | `1553 W.K.P. Kinahanglang moikyas si Moises gikan sa Ehipto – Exodo 2:15, Buhat 7:23` | `makaikyas` ("can escape") drops `has to` (`kinahanglang`); `Buh.` abbreviated |
| 98 | `suryavarman2` | King Suryavarman II builds Angkor Wat 1113-1150 | `Gitukod ni King Suralivarman II ang Angkor Wat 1113-1150` | `Gitukod ni Haring Suryavarman II ang Angkor Wat, 1113-1150` | Misspelled **`Suralivarman II`** + untranslated `King` |
| 101 | `affliction1` | 400-year affliction | `400 ka tuig nga pag-inflicktion` | `400 ka tuig nga pagpaantos` | Garbled non-word Anglicism **`pag-inflicktion`** |
| 114 | `lachish_letters` | Lachish letters c. 590 B.C.E. | `Lachish Vine c. 590 B.C.E.` | `Mga Sulat sa Lakis, mga 590 W.K.P.` | **`Vine`** hallucinated for `letters`; `jw.org/ceb` uses **`Mga Sulat sa Lakis`** |
| 115 | `lachish_reliefs` | Lachish reliefs c. 681 B.C.E. | `Lachish nga kahupayan c. 681 B.C.E.` | `Mga kinulit sa Lakis, mga 681 W.K.P.` | **`kahupayan`** = emotional comfort / disaster relief instead of carved bas-reliefs |
| 116 | `mesha_stele` | Mesha Stele (Moabite stone) c. 840 B.C.E. | `Mesha Stle (Moabite Stone) c. 840 B.C.E.` | `Mesha Stele (Bato sa Moab), mga 840 W.K.P.` | Typo **`Stle`** (missing `e`) + untranslated `Moabite Stone` |
| 133 | `Manetho` | Manetho writes Aegyptiaca | `Gisulat ni Manetho ang aegyptiacaaca` | `Gisulat ni Manetho ang Aegyptiaca` | Corrupted word **`aegyptiacaaca`** |
| 136 | `gog_of_magog` | Attack of Gog of Magog (Ezekiel 38:1, 2, 9-12, 18-23) | `Pag-atake sa Gog sa Magog (Ezequiel 38: 1, 2, 9-12, 18-23)` | `Pag-atake ni Gog sa Magog (Ezequiel 38:1, 2, 9-12, 18-23)` | `sa Gog` is ambiguous ("attack *on* Gog" instead of `ni Gog` = "attack *by* Gog") + stray space `38: 1` |
| 142 | `world_population` | World population in billions in the last 2000 years | `Ang populasyon sa kalibutan sa bilyon-bilyon sa katapusan nga 2000 ka tuig` | `Populasyon sa kalibotan sa bilyon sa miaging 2000 ka tuig` | `katapusan nga` = "final" instead of `miaging` ("past/last") |
| 156 | `life-expectancy` | Life expectancy 75 years | `Ang gipaabut sa kinabuhi 75 ka tuig` | `Gilaomang gitas-on sa kinabuhi 75 ka tuig` | `gipaabut` = "expected/awaited" drops "length/expectancy" |
| 162 | `joseph_jacob_reunited` | Joseph and Jacob reunited in Egypt – 1728 B.C.E. (Gen 45:11; 47:9) | `Si Jose ug Jacob nagkuyog sa Egypt - 1728 B.C.E. (Gen 45:11; 47: 9)` | `Si Jose ug Jacob nagkita pag-usab sa Ehipto – 1728 W.K.P. (Gen 45:11; 47:9)` | `nagkuyog` = "went together" misses `reunited`; untranslated `Egypt`; stray space `47: 9` |
| 180 | `timeline_created` | This timeline was created in 2023, the hottest year in human history and the last 125,000 years | `Kini nga timeline gihimo sa 2023, ang labing kainit nga tuig sa kasaysayan sa tawo ug ang katapusan nga 125,000 ka tuig` | `Kini nga timeline gihimo niadtong 2023, ang kinainitang tuig sa kasaysayan sa tawo ug sa miaging 125,000 ka tuig` | `katapusan nga` = "final" instead of `miaging` ("past/last") |
| 233 | `persia2` | Persia | `PERSION` | `Persia` | Garbled typo + ALL CAPS |
| 395 | `OmriTibni` | Omri and Tibni together | `Omri ug Tibni` | `Omri ug Tibni (nagdungan)` *(or `uban si Omri ug Tibni`)* | Dropped `together` |

### B. Corrupted Biblical Proper Names (L240–L377)

*(Note: 18 proper names in the patriarchal/Edomite/Ishmaelite genealogies were mangled by machine translation or typos. Proposed fixes below restore accurate names; see **CEB-3** regarding alignment to JW Cebuano NWT orthography.)*

| Line | Key | English | Current `text` | Proposed Fix | Issue |
|---:|---|---|---|---|---|
| 240 | `Hagar` | Hagar | `Hag` | `Hagar` | Truncated (`-ar` dropped) |
| 247 | `Rebekah` | Rebekah | `Rabekah` | `Rebeca` *(or `Rebekah`)* | Typo `Ra-` |
| 249 | `Leah` | Leah | `Lahing` | `Lea` | Google Translate corruption (`lahi` = race/kind) |
| 259 | `Dinah` | Dinah | `Dino` | `Dina` | Gender-flipped typo `Dino` |
| 260 | `Esau` | Esau/ | `Eau /` | `Esau/` | Dropped `s` (leaving French `Eau` = "water"!) + space before `/` |
| 269 | `Asher` | Asher | `Asura` | `Aser` | Garbled (`Asura`) |
| 272 | `Milcah3` | Pildash, Jidlaph | `Si Phildash, Jidlaph` | `Pildas, Jidlap` *(or `Pildash, Jidlaph`)* | Stray personal article `Si` + `Phildash` typo |
| 274 | `Gaham` | Gaham | `Ghaham` | `Gaham` | Typo `Gh-` |
| 275 | `Tahash` | Tahash | `Tibhing` | `Tahas` | Garbled (`tibhing` = chipped); `jw.org/ceb` Gen 22:24 uses **`Tahas`** |
| 277 | `Mahalath` | Mahalath/ | `Mahatath /` | `Mahalat/` *(or `Mahalath/`)* | Typo `t` for `l` + space before `/` |
| 278 | `Basemath` | Basemath | `Basehath` | `Basemat` *(or `Basemath`)* | Typo `h` for `m` |
| 279 | `Reuel` | Reuel | `Reeluel` | `Reuel` | Typo `Reel-` |
| 280 | `Nahath` | Nahath | `Pagkahath` | `Nahat` *(or `Nahath`)* | Attached Cebuano prefix `Pagka-` to `hath` |
| 281 | `Zerah` | Zerah | `Arah` | `Zera` *(or `Zerah`)* | Truncated `Ze-` |
| 282 | `Shammah` | Shammah | `Scommah` | `Sama` *(or `Shammah`)* | Corrupted `Sc-` typo |
| 287 | `Omar` | Omar | `Iyo` | `Omar` | Mistranslated as Cebuano `Iyo` ("yours / uncle") |
| 302 | `Tema` | Tema | `Tma` | `Tema` | Typo (missing `e`) |
| 310 | `Midian` | Midian | `Mananahom` | `Midian` *(or `Madian`)* | Garbled (`mananahom` = fortune-teller?) |
| 377 | `Zillah` | Zillah | `Si Zilla` | `Zila` *(or `Zilla`)* | Stray personal article `Si` |

---

## 3. Untranslated English/French, Footnotes (`*_fn`) & Foreign Proper Names

### A. Standalone Entries, Historical Figures & Dynasties

| Line | Key | English | Current `text` | Proposed Fix | Issue |
|---:|---|---|---|---|---|
| 31 | `ww2` | World War II – 1939–1945 | `World War II - 1939-1945 C.E.` | `Ikaduhang Gubat sa Kalibotan – 1939–1945` | Untranslated `World War II` + bogus `C.E.` added |
| 32 | `30_year_war` | Thirty Years’ War in Europe 1618-1648 | `Katloan ka Tuig nga Gubat sa Europe 1618-1648` | `Katloan ka Tuig nga Gubat sa Uropa 1618-1648` | Untranslated `Europe` |
| 53 | `erasmus` | Greek text of Christian Greek Scriptures published by Desiderius Erasmus of Rotterdam 1516 | `Griego nga teksto sa Christian Greek nga Kasulatan nga gipatik ni Desiderius Erasmus sa Rotterdam 1516` | `Gregong teksto sa Kristohanong Gregong Kasulatan nga gipatik ni Desiderius Erasmus sa Rotterdam, 1516` | Untranslated `Christian Greek`; `Griego` → `Gregong` |
| 64 | `septuagint` | Septuagint LXX translated | `Septuagint LXX Translated` | `Gihubad ang Septuagint LXX` | Untranslated `Translated` |
| 65 | `watchtower` | First issue of “Zion’s Watch Tower and Herald of Christ’s Presence” published in 1879 | `Ang una nga isyu sa "Zion's Watch Tower ug Herald sa presensya ni Kristo" gipatik sa 1879` | `Ang unang isyu sa “Zion’s Watch Tower and Herald of Christ’s Presence” gipatik niadtong 1879` | Half-translated English publication title (`ug Herald sa presensya ni Kristo`) |
| 70 | `cold_war` | Geopolitical situation labeled “Cold War” 1945-1991 | `Geopolitical nga kahimtang nga gimarkahan nga "Cold War" 1945-1991` | `Geopolitikal nga kahimtang nga gitawag ug “Cold War” 1945-1991` | Untranslated `Geopolitical` + straight quotes |
| 82 | `joseph_sold` | Joseph sold as a slave at the age of 17 – Gen 37:2 | `Gibaligya si Joseph ingon ulipon sa edad nga 17 - Gen 37: 2` | `Gibaligya si Jose ingong ulipon sa edad nga 17 – Gen 37:2` | English `Joseph` (L162 uses `Jose`) + stray space `37: 2` |
| 84 | `Alexander` | Alexander the Great (Daniel 11:3) | `Alexander the Great (Daniel 11: 3)` | `Alejandrong Bantogan (Daniel 11:3)` | Untranslated `Alexander the Great` (L451 uses `Alejandrong Bantogan`) + stray space `11: 3` |
| 85 | `persia` | Cyrus the Great, Cambyses II, Darius I 490 B.C.E., Xerxes I 480 B.C.E. (husband of Esther, Daniel 11:2) | `Si Ciro nga Bantogan, Cambyses II, Darius I 490 WKP, Xerxes I 480 WKP (bana sa Ester, Daniel 11: 2)` | `Si Ciro nga Bantogan, Cambyses II, Dario I 490 W.K.P., Xerxes I 480 W.K.P. (bana ni Ester, Daniel 11:2)` | `bana sa Ester` ("husband *in* Esther" → `bana ni Ester`); `WKP` → `W.K.P.`; stray space `11: 2` |
| 92 | `king_north2` | Germany with Emperor William I 1871 (v28), 1914 (v29), 1935 (v30b), 1939 (v31a) | `Si Germany kauban si Emperor William I 1871 (V28), 1914 (V29), 1935 (V30B), 1939 (V31A)` | `Ang Alemanya uban ni Emperador William I 1871 (b. 28), 1914 (b. 29), 1935 (b. 30b), 1939 (b. 31a)` | Untranslated `Germany`, `Emperor`, `Si Germany` (personal marker on country!), uppercase `(V30B)`/`(V31A)` |
| 94 | `king_north4` | Soviet Union 1945-1991 (Daniel 11:32-39, 40b, 41) | `Sobyet Union 1945-1991 (Daniel 11: 32-39, 40b, 41)` | `Unyon Sobyet 1945-1991 (Daniel 11:32-39, 40b, 41)` | Half-translated `Sobyet Union` + stray space `11: 32-39` |
| 124 | `three-kingdoms` | Three kingdoms 220-280 C.E. | `Tulo nga mga Kingdoms 220-280 KP` | `Tulo ka Gingharian 220-280 K.P.` | Untranslated `Kingdoms` + `KP` |
| 125 | `sixteen-kingdoms` | Sixteen kingdoms 304-439 C.E. | `Napulo ug unom nga mga Kingdom 304-439 KP` | `Napulog-unom ka Gingharian 304-439 K.P.` | Untranslated `Kingdom` + `KP` |
| 129 | `gonghe` | Gonghe Regency 841-828 B.C.E. | `Gonghe Regency 841-828 BC` | `Rehensiya sa Gonghe 841-828 W.K.P.` | Untranslated `Regency` + `BC` |
| 144 | `holy_roman_empire_c` | Holy Roman Empire – known as Holy Roman Empire of the German Nation after 1512 | `Balaan nga Imperyo sa Roma - nailhan nga Holy Roman Empire sa Aleman nga Nasod pagkahuman sa 1512` | `Balaang Imperyo sa Roma – nailhang Balaang Imperyo sa Roma sa Nasod nga Aleman human sa 1512` | Untranslated `Holy Roman Empire` in second half |
| 147 | `maya_postclassic_c` | Maya civilization – Postclassic period | `Maya sibilisasyon - Postclassic nga panahon` | `Sibilisasyong Maya – Postklasikong panahon` | Untranslated `Postclassic` + English word order |
| 158 | `maya_calendar` | Calculated beginning of Maya calendar August 11, 3114 B.C.E. | `Kinalkula nga Sinugdanan sa Maya Calendar Agosto 11, 3114 B.C.E.` | `Gikalkulong sinugdanan sa kalendaryo sa Maya, Agosto 11, 3114 W.K.P.` | Untranslated `Maya Calendar` |
| 173 | `francia` | c. 481/509 – 843, Merovingian until 751, then Carolingian | `c. 481/509 – 843, Merovingian hangtod 751, dayon Carolingian` | `mga 481/509 – 843, Merovingio hangtod 751, dayon Carolingio` | Untranslated English dynastic forms |
| 174 | `francia_c` | Kingdom of the Franks | `Gingharian sa mga Frank` | `Gingharian sa mga Franco` | Untranslated `Frank` |
| 499 | `Nero` | Nero | `Néron` | `Nero` | **French spelling `Néron`** |
| 504 | `oxyrhynchus` | Oxyrhynchus Papyri | `Oxyrhynchus Papyri` | `Mga Papiro sa Oxyrhynchus` | Untranslated `Oxyrhynchus Papyri` |
| 510 | `northern-song_c` | Northern Song | `Northern Song` | `Amihanang Song` | Untranslated (compare `L517` `Sidlakang Zhou`) |
| 511 | `western-xia_c` | Western Xia | `Western Xia` | `Kasadpang Xia` | Untranslated |
| 516 | `western-zhou_c` | Western Zhou | `Western Zhou` | `Kasadpang Zhou` | Untranslated |
| 518 | `western-han_c` | Western Han | `Western Han` | `Kasadpang Han` | Untranslated |
| 519 | `eastern-han_c` | Eastern Han | `Eastern Han` | `Sidlakang Han` | Untranslated |
| 525 | `byzantine_empire_c` | Byzantine Empire | `Byzantine Empire` | `Imperyong Bisantino` *(or `Imperyo sa Byzantium`)* | Untranslated |
| 529 | `gupta_empire_c` | Gupta Empire | `GUPTA EMPIRE` | `Imperyo sa Gupta` | Untranslated + ALL CAPS |
| 531 | `Abbasid_c` | Abbasid Caliphate | `Abbasid caliphate` | `Kalipato sa Abbasid` | Untranslated + lowercase `caliphate` |
| 532 | `Mamluk_c` | Mamluk Sultanate | `Mamluk Sultanate` | `Sultanato sa Mamluk` | Untranslated |

### B. Footnotes Cluster (`L349`–`L369`)

Out of 20 numbered footnotes (`*_fn`), 12 have English `-ite` demonyms (`Elamite`, `Cushite`, `Ammonite`, `Temanite`), missing plural marker `Mga`, country-for-demonym (`Etiopia`), stray spaces after `:` (`105: 23`, `13: 3`, `4: 9`, `12: 2`), or unaligned JW Cebuano NWT book/demonym forms (verified on `jw.org/ceb`: **`Ammonhanon`**, **`Edomhanon`**, **`Elamihanon`**, **`Ismaelinhon`**, **`Jebusihanon`**, **`Salmo`**, **`Maghuhukom`**):

| Line | Key | Current `text` | Proposed Fix | Issues |
|---:|---|---|---|---|
| 349 | `Ham_fn` | `1) Mga Egiptohanon: Mga Salmo 105: 23` | `1) Mga Egiptohanon: Salmo 105:23` | Stray space `105: 23`; NWT uses `Salmo` |
| 350 | `Canaan_fn` | `2) Mga Canaanhon: Josue 13: 3` | `2) Mga Canaanhon: Josue 13:3` | Stray space `13: 3` |
| 352 | `Elam_fn` | `4) Mga Elamite: Esdras 4: 9` | `4) Mga Elamihanon: Esdras 4:9` | English `Elamite` (`jw.org/ceb` uses `Elamihanon`) + stray space `4: 9` |
| 355 | `Cush_fn` | `7) Etiopia [Cushite], 2 Hari 19:9` | `7) Mga Etiopianhon [Cusanhon]: 2 Hari 19:9` | `Etiopia` is the country (needs `Mga Etiopianhon`), English `Cushite`, comma `,` instead of `:` |
| 356 | `Edom_fn` | `8) Mga Edomita: Numeros 20:14-17` | `8) Mga Edomhanon: Numeros 20:14-17` | `jw.org/ceb` uses `Edomhanon` (matches `-hanon` pattern in `L319`–`L327`) |
| 358 | `Ammon_fn` | `10) Mga Ammonite: Josue 12: 2` | `10) Mga Ammonhanon: Josue 12:2` | English `Ammonite` (`jw.org/ceb` uses `Ammonhanon`) + stray space `12: 2` |
| 360 | `Amalek_fn` | `12) Amalekanhon: 1 Samuel 15:2` | `12) Mga Amalekanhon: 1 Samuel 15:2` | Missing plural marker `Mga` |
| 361 | `Teman_fn` | `13) Mga Temanite: Job 42:7` | `13) Mga Temanhanon: Job 42:7` | English `Temanite` |
| 364 | `Jebusite_fn` | `16) Mga Jebusnon: Josue 15:63` | `16) Mga Jebusihanon: Josue 15:63` | Align with `L319` & `jw.org/ceb` **`Jebusihanon`** |
| 366 | `Lud_fn` | `17) Mga Lydiano: 1 Cronicas 1:17` | `17) Mga taga-Lud: 1 Cronicas 1:17` *(or `Mga Lidyanhon`)* | Mixed English/Spanish `Lydiano` |
| 367 | `Ishmael_fn` | `18) Ismaelita: Genesis 37:27` | `18) Mga Ismaelinhon: Genesis 37:27` | Missing `Mga`; `jw.org/ceb` uses **`Ismaelinhon`** |
| 368 | `Amorite_fn` | `19) Amorihanon: Mga Maghuhukom 6:10` | `19) Mga Amorihanon: Maghuhukom 6:10` | Missing `Mga`; NWT uses `Maghuhukom` |

---

## 4. Era Markers, Circa (`c.` / `mga`), Verse Markers & JW Cebuano NWT Consistency

### A. Era Markers (`W.K.P.` / `K.P.` vs. `B.C.E.` / `C.E.`)
Verified on `jw.org/ceb`: official JW Cebuano publications use **`W.K.P.`** (*Wala pa ang Kristohanong Panahon* = B.C.E.) and **`K.P.`** (*Kristohanong Panahon* = C.E.). Currently, [dictionary_ceb.csv](../dictionary_ceb.csv) mixes **seven** different conventions:
- `B.C.E.` / `C.E.` (`L5`, `L6`, `L13`, `L14`, `L20`, `L21`, `L26`, `L27`, `L29`, `L35`–`L37`, `L40`, `L42`, `L44`–`L48`, `L59`, `L75`–`L78`, `L80`, `L81`, `L83`, `L88`, `L105`, `L114`–`L116`, `L158`, `L161`, `L162`, `L457`–`L461`, `L463`, `L467`)
- Lowercase `c.e.` (`L15`, `L25`, `L38`, `L39`, `L49`, `L51`, `L74`, `L108`, `L112`, `L145`, `L148`, `L462`)
- `WKP` / `KP` without periods (`L41`, `L43`, `L57`, `L85`, `L123`–`L125`, `L468`–`L470`)
- English secular `BC` (`L106`, `L107`, `L109`–`L111`, `L113`, `L120`–`L123`, `L129`, `L130`, `L159`, `L466`)
- `Ad 1008` (`L73`)
- **Spurious `C.E.` added** where English has none: `L30` (`ww1`: `1914-1918 C.E.`), `L31` (`ww2`: `1939-1945 C.E.`), `L77` (`mohammed`: `c. 570-632 C.E.`), `L145` (`mongol_empire`: `1206 - 1294 c.e.`).

→ **Recommendation (see CEB-1):** Standardize all era labels across the file to **`W.K.P.`** / **`K.P.`** (fixing `L5`, `L6`, `c.e.`, `BC`, `Ad`, periodless `WKP`/`KP`, and all `B.C.E.`/`C.E.` rows, while removing the spurious `C.E.`/`c.e.` on `L30`, `L31`, `L77`, `L145`). *(Note: 14 rows that currently have clean `B.C.E.`/`C.E.` only—`L26`, `L105`, `L457`–`L461`, `L463`, `L467`, etc.—would also be updated if `W.K.P.`/`K.P.` is selected.)*

### B. Circa (`c.` / `mga`) & Verse Markers (`(v5)`, `(w20 May)`)
- **Circa (`c.`):** Mixed `c.` (`L35`–`38`, `L51`, `L76`, `L77`, `L109`–`112`, `L114`–`116`, `L120`–`121`, `L130`, `L148`, `L159`, `L166`, `L171`, `L173`), uppercase `C.` (`L39`–`41`, `L75`, `L78`, `L106`), and periodless `C` (`L108`). On `jw.org/ceb`, prose uses **`mga`** (e.g., *mga 49 K.P.*), while compact chronological lists occasionally keep **`c.`**. (See **CEB-2**.)
- **Verse markers in `L86`, `L88`, `L92`:** Uppercased to `(V5)`, `(V10)`, `(V11, 12)`, `(V18, 19)`, `(V20)`, `(V21-24)`, `(V28)`, `(V29)`, `(V30B)`, `(V31A)`. In JW Cebuano, verse abbreviation is **`b.`** (*bersikulo*, e.g. `(b. 5)`) or lowercase `(v5)`/`(b. 30b)`. (See **CEB-2**.)
- **Watchtower citation (`L95` `king_north5`):** `Russia sukad 2017 (W20 Mayo)` → lowercase `w`: **`(w20 Mayo)`**.
- **Stray spaces in verse references (24+ rows):** Remove space after `:` in `L23` (`6: 1`), `L45` (`4: 5`), `L57` (`3: 1, 21`), `L82` (`37: 2`), `L83` (`7: 6`), `L84` (`11: 3`), `L85` (`11: 2`), `L94` (`11: 32-39`), `L96` (`24: 3`, `3: 1`), `L134` (`17: 3`, `18: 9, 10`), `L136` (`38: 1`), `L137` (`25: 31-33`), `L138` (`15: 50-53`, `4: 15-17`), `L139` (`13: 9`), `L140` (`5: 9, 10`, `20: 4, 6`), `L141` (`7: 9`, `37: 9-11`), `L162` (`47: 9`), `L179` (`12: 1`), `L349` (`105: 23`), `L350` (`13: 3`), `L352` (`4: 9`), `L358` (`12: 2`), `L464` (`12: 9`), `L465` (`7: 6`).

### C. JW Cebuano NWT Book Names & Theological Terms
Verified on `jw.org/ceb`:
- **Bible book names:** Use **`1 Corinto`** (not `L138` `1 Mga Taga-Corinto`), **`Buhat`** (not `L83`/`L465` `Mga Buhat` or `L80` `Buh.`), **`Salmo`** (not `L349` `Mga Salmo`), **`Maghuhukom`** (not `L22`/`L368` `Mga Maghuhukom`), and **`Mateo`** (not `L179` `Mat`).
- **Baptism:** JW Cebuano NWT uses **`bawtismo` / `gibawtismohan`** (`L15` currently has `Gibautismohan` with `u` → `gibawtismohan`; `L59` has `nabawtismohan` → `gibawtismohan`).
- **World power (`L90`, `L132`):** `jw.org/ceb` uses **`Anglo-Amerikanong Gahom sa Kalibotan`** (`L90` currently has `Anglo-Amerikano nga Gahum sa Kalibutan`; `L132` drops `World Power` altogether: `Ang Anglo-Amerikano` → `Ang Anglo-Amerikanong Gahom sa Kalibotan`).
- **Revised 2013 NWT (`L69`):** `Gibag-o nga ...` ("Changed") → `Girebisar nga “Bag-ong Kalibotang Hubad sa Balaang Kasulatan”...` ("Revised").
- **`Kalibutan` vs. `Kalibotan`:** Modern JW Cebuano orthography consistently uses **`kalibotan`** (matching `L456` `pagmando sa kalibotan`), whereas `L30`, `L90`, `L142` use `kalibutan`.

---

## 5. Grammar, Capitalization, Word Order & Typography

| Line | Key | Current `text` | Proposed Fix | Issue |
|---:|---|---|---|---|
| 13, 20, 21, 27 | `moses2`, `wilderness`, `timespan_judges`, `exile` | `... - ...` | `... – ...` | ASCII hyphen `-` instead of en-dash `–` |
| 34 | `caleb` | `Labaw sa 85 ka tuig` | `kapin sa 85 ka tuig` | Lowercase start + natural `kapin sa` ("more than") |
| 42 | `event_exodus` | `Exodo gikan sa Egypt sa Nisan 14th, 1513 B.C.E.` | `Exodo gikan sa Ehipto niadtong Nisan 14, 1513 W.K.P.` | Untranslated `Egypt`, English `14th`, `sa` → `niadtong` |
| 44 | `event_destruction_samaria` | `Pagkalaglag sa Samaria 740 B.C.E. sa Asiria` | `Pagkalaglag sa Samaria niadtong 740 W.K.P. pinaagi sa Asiria` | `sa Asiria` ("in Assyria") → `pinaagi sa Asiria` ("by Assyria") |
| 48 | `event_destruction_jerusalem2` | `Pagkalaglag sa Jerusalem 70 C.E. Ni Roma Ubos sa Tito` | `Pagkalaglag sa Jerusalem niadtong 70 K.P. pinaagi sa Roma ubos ni Tito` | Title Case `Ni Roma Ubos sa Tito`; `sa Tito` → `ni Tito` |
| 49 | `event_1914` | `Katapusan sa Panahon sa mga Nasud (Lucas 21:24), ang Gingharian sa Diyos nagsugod sa pagmando sa langit 1914 c.e.` | `Kataposan sa panahon sa mga nasod (Lucas 21:24), ang Gingharian sa Diyos nagsugod sa pagmando sa langit niadtong 1914 K.P.` | `Nasud` → `nasod`, `c.e.` → `K.P.` |
| 52 | `gutenberg` | `Gutenberg Bibliya nga gipatik 1455` | `Bibliya ni Gutenberg nga gipatik niadtong 1455` | English noun order `Gutenberg Bibliya` |
| 54 | `luther` | `Hubad sa Luther Bible kaniadtong Septyembre 1522` | `Hubad sa Bibliya ni Luther niadtong Septiyembre 1522` | Untranslated `Luther Bible` |
| 55 | `tyndale` | `Hubad sa Bibliya sa Ingles Ni Tyndale 1536` | `Hubad sa Bibliya sa Iningles ni Tyndale, 1536` | Title Case `Ni`, `Ingles` → `Iningles` |
| 60 | `columbus` | `Katapusan sa Pre-Columbian Panahon sa Amerika 1492` | `Kataposan sa pre-Columbian nga panahon sa Amerika, 1492` | Weird word order & capitalization `Pre-Columbian Panahon` |
| 97 | `time_of_end2` | `Katapusan nga mga Adlaw` | `Kataposang mga adlaw` | Title Case + `Kataposang` |
| 118 | `epic_gilgamesh` | `Epiko sa Gilgamesh (Sîn-Lēqi-Unninni)` | `Epiko sa Gilgamesh (Sîn-lēqi-unninni)` | Over-capitalized Akkadian name |
| 127 | `wu-zhou` | `690-705 WU Zhou` | `690-705 Wu Zhou` | ALL CAPS `WU` |
| 146 | `maya_classic_c` | `Maya Sibilisasyon - Klasikong Panahon` | `Sibilisasyong Maya – Klasikong panahon` | English word order + ASCII `-` |
| 149 | `Dionysius_Exiguus` | `Si Dionysius Exiguus, Inventor sa Anno Domini` | `Dionysius Exiguus, imbentor sa Anno Domini` | Stray `Si` + capitalized English `Inventor` |
| 150 | `Umayyad_c` | `UmayYAD` | `Umayyad` | Broken casing `UmayYAD` |
| 153 | `Al-Khwarizmi` | `Ang Al-Khwarizmi nagsulat al-jabr (algebra)` | `Si al-Khwarizmi nagsulat sa Al-Jabr (Algebra)` | Wrong article `Ang` (for objects) instead of `Si`; missing `sa` |
| 154 | `al-azhar` | `Ang Al-Azhar University natukod sa Cairo` | `Ang Unibersidad sa Al-Azhar natukod sa Cairo` | Untranslated `University` |
| 155 | `Ibn-Sina` | `IBN Sina o Avicenna` | `Ibn Sina o Avicenna` | ALL CAPS `IBN` |
| 160 | `xia-dynasty2_c` | `Xia Dinastiya sa China` | `Dinastiya sa Xia sa China` | English noun order |
| 172 | `vandals` | `Gingharian sa mga Vandal ug Alans 435 - 534` | `Gingharian sa mga Vandal ug Alan 435 – 534` | Inconsistent English `-s` on `Alans` + ASCII `-` |
| 175 | `100_years_war` | `Usa ka Gatos ka Tuig nga Gubat 1337 - 1453` | `Gubat sa Usa ka Gatos ka Tuig 1337 – 1453` | ASCII `-` + word order |
| 176 | `black_death` | `Itom nga kamatayon 1346-1353` | `Itom nga Kamatayon 1346-1353` | Lowercase `kamatayon` |
| 177 | `sui_dynasty` | `581-618 Sui dinastiya` | `581-618 Dinastiya sa Sui` | English noun order |
| 237 | `Jacob2` | `Jacob /` | `Jacob/` | Stray space before `/` (matches English `Jacob/`) |
| 500 | `Galba-Otho-Vitellius` | `Galba, Otho ug Vitellius (tuig sa upat nga emperador)` | `Galba, Otho ug Vitellius (Tuig sa Upat ka Emperador)` | Numeral linker must be `ka` (`upat ka emperador`), not `nga` |
| 502 | `covid19` | `Covid 19` | `Covid-19` | Dropped hyphen |
| 506, 507, 515, 524 | `qing-dynasty_c`, `ming-dynasty_c`, `shang-dynasty_c`, `tang-dynasty2_c` | `Qing Dinastiya`, `Ming Dinastiya sa Imperial China`, `Shang Dinastiya`, `Tang Dinastiya` | `Dinastiya sa Qing`, `Dinastiya sa Ming sa Imperyal nga China`, `Dinastiya sa Shang`, `Dinastiya sa Tang` | English noun-modifier order (`X Dinastiya` → `Dinastiya sa X`, matching `L535` `Dinastiya sa Trần`) |
| 533 | `Al-Ghazali` | `Al-ghazali` | `Al-Ghazali` | Lowercase `g` in `Al-ghazali` |

---

## 6. Questions Before Applying Changes

- **CEB-1 (Era Markers — JW `W.K.P.`/`K.P.` vs. `B.C.E.`/`C.E.`):** Official JW Cebuano publications use **`W.K.P.`** (*Wala pa ang Kristohanong Panahon*) and **`K.P.`** (*Kristohanong Panahon*), and the file already contains `WKP`/`KP` on 10 rows alongside `B.C.E.`/`C.E.`/`c.e.`/`BC`/`Ad`. Should we standardize **all** era markers (including `L5`, `L6`, and the 14 currently clean `B.C.E.`/`C.E.` rows) to **`W.K.P.`** / **`K.P.`**, or standardize everything to **`B.C.E.`** / **`C.E.`**?
- **CEB-2 (Circa & Verse Markers):** For `c.` (currently mixed `c.`, `C.`, `C`), should we standardize to natural JW Cebuano **`mga`** (e.g., `mga 49 K.P.`) or keep compact **`c.`**? And for verse citations in `L86`, `L88`, `L92` (currently uppercase `(V5)`, `(V30B)`), should we use JW Cebuano **`(b. 5)`** (*bersikulo*) or lowercase **`(v5)`**?
- **CEB-3 (Biblical Proper Names Orthography):** The non-corrupted rows in `L181`–`L434` currently mix Cebuano/Spanish forms (`Isaias`, `Ezequias`, `Oseas`, `Josue`, `Matusalem`) with English-style spellings (`Bethuel`, `Bilhah`, `Eliphaz`, `Oholibamah`, `Korah`). When fixing the 18 corrupted names in Section 2B (e.g., `Daghan`→`Lot`, `Sinultihan`→`Israel`, `Talawan`→`Teman`, `Sia`→`Amalek`/`Jeus`), should we use JW Cebuano NWT spellings (`Rebeca`, `Lea`, `Dina`, `Aser`, `Tahas`, `Mahalat`, `Basemat`, `Nahat`, `Zera`, `Sama`, `Jeus`, `Zila`), or keep English-orthography consistency with the surrounding rows (`Rebekah`, `Mahalath`, `Basemath`, `Nahath`, `Zerah`, `Shammah`, `Jeush`, `Zillah`)?
- **CEB-4 (Apply Unambiguous Fixes & `kalibotan` Spelling):** Approve applying all unambiguous fixes in Sections 1–5 (`Barak, Debora, Jael`, `rome2`, `new_world_translation1`, `daniel2_iron_c` `mga bitiis`, `daniel2_8` `Nagmando sa Israel`, `king_south` `Gubat sa Actium`, `king_north` `Antiochus III`, `Tang`/`Panahon sa Angkor`/`Panahon sa Edo`/`Caligula`/`Habagatang Song`, `King James`, footnotes, stray spaces in verse refs, JW Cebuano book names `1 Corinto`/`Buhat`/`Salmo`/`Maghuhukom`, and standardizing `kalibutan` → `kalibotan`)?
