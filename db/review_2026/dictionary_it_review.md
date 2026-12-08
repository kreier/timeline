# Audit & Proposed Fixes for `db/dictionary_it.csv` (Branch `6.12`)

## Applied Status (2026-12-02, branch `6.12`)

- **Updated active rows**: **233** active rows updated in `text` (`row[1]`) in [dictionary_it.csv](../dictionary_it.csv) (out of 240 flagged rows; 7 Genesis genealogy rows at L263 `(Manasse`, L279 `Reuel`, L286 `Teman`, L287 `Omar`, L302 `Tema`, L307 `Zimran`, and L309 `Medan` already matched the recommended Italian NWT spellings and required no edit).
- **Confirmed conventions applied**:
  - **IT-1**: Applied all critical, dropped-content, mistranslation, untranslated prose/footnote/genealogy, and grammar/typography fixes across Sections 1–3 & 5 (including `Tang`, `Lot`, `Song meridionali`/`Song settentrionali`, `Barac, Debora, Iael`, `1008`, `nisan`, `4000 a.E.V. ad oggi`, `Watchtower`/`Galaad`, `in esilio a Patmos`, `giustiziato`, `Afflizione`, `Rotoli`, `Concilio di Nicea`, `Potenza mondiale anglo-americana`, `capri`, and all 16 `*_fn` rows).
  - **IT-2**: Standardized all circa markers to official JW Italian **`ca.`** and localized uppercase/compact verse markers in L86, L88, and L92 to **`(v. 5)`**, **`(v. 18, 19)`**, **`(v. 30b)`**, **`(v. 31a)`**.
  - **IT-3**: Standardized all era markers to **`a.E.V.`** / **`E.V.`**, restored `E.V.` on `1914CE` (L463), and stripped spurious `E.E.`/`E.V.` from L30 (`ww1`), L31 (`ww2`), L77 (`mohammed`), and L145 (`mongol_empire`).
  - **IT-4**: Standardized JW Italian NWT terminology (`Apocalisse` → **`Rivelazione`** in L74, L134, L139–L141, L464; `Armageddon` → **`Armaghedon`** in L139, L141) and applied the review's recommended Italian NWT genealogy spellings (L239–L312, L373–L379).
- **Post-edit verification**: Passed all integrity checks — 573 lines (1 header + 572 rows), 15 columns on every row, LF (`\n`) line endings, 0 changes to header/deprecated rows/non-text columns, 3/3 cuneiform parity (`gilgamesh`, `ur3`, `hammurabi`), `Barak` (L208) includes `Debora, Iael`, and 0 accidental leftovers (`a.C.`/`d.C.`/`BC`/`CE`/`E.E.`/`c.`/`(V...)`/`Apocalisse`/`Armageddon`/stray `:\s+\d`/ZWSP/untranslated English).

---

## Summary of Findings

Out of **539 active translatable rows** (plus 33 `deprecated` rows) in [dictionary_it.csv](../dictionary_it.csv), **200 / 539** are marked `checked=True` (concentrated in core era tokens `a.E.V.`/`E.V.`, Judges, Kings, Prophets, Daniel 2/7, and the Genesis 10 table of nations). Automated Unicode/numeric/cuneiform scans confirmed **0 ZWSP/invisible characters, 0 NFD-decomposed strings, 0 cross-script homoglyphs, 0 consecutive duplicate tokens, and 100% Sumerian cuneiform parity** on `gilgamesh` (L117), `ur3` (L151), and `hammurabi` (L152).

Across the 339 unchecked rows (plus 1 `checked=True` row at L463), **240 active rows** require fixes for dropped content, severe Google Translate blunders, untranslated English prose/footnotes/genealogies, broken era/circa/verse markers, JW Italian NWT terminology mismatches, and Italian grammar/typography:

| Issue Category | Affected Active Rows | Examples |
|---|---:|---|
| **1. Critical factual, dropped-content & missing-era bugs** | 15 | `Barak` (L208): **dropped Debora, Iael**; `tang-dynasty1_c` (L128): **`Codolo`** (tool tang instead of `Tang`!); `Lot` (L244): **`Quantità`** ("a lot" instead of `Lot`!); `southern-song_c`/`northern-song_c` (L509–510): **`Canzone`** ("song"/music instead of `Song`!); `leningrad_codex` (L73): **dropped `1008`**; `event_exodus` (L42): **dropped `nisan`** (`14 °`); `pdf_subject` (L4): **truncated** (dropped `4000 a.E.V.` to present); `ww1`/`ww2` (L30–31): bogus **`E.E.`** added; `1914CE` (L463, `checked=True`): **dropped `E.V.`**; `Ammon` (L245): `Ben-Amir`; `Shammah` (L282): German `Schammah`; `Naphish` (L304): `Nafo` |
| **2. Severe Google Translate blunders** | 24 | `gilead_school` (L67): **`scuola biblica di orologeria`** ("watchmaking" for Watchtower!); `john` (L74): **`mentre si esibì su Patmos`** ("while he performed on stage" instead of *in esilio*!); `jesus_service` (L25): **`eseguito`** ("carried out" instead of *giustiziato*); `rome2` (L41): **`Paul ha eseguito`** (active voice "Paul executed [someone]"!); `7times2` (L29): **`7 volte`** ("7 times" frequency instead of *7 tempi*); `affliction`/`affliction1` (L83, L101): **`Inflizione`** (inflicting punishment, not *Afflizione*); `ransom` (L58): garbled `Sacrificio per cessare ... "Daniel 9:27`; `dead_sea_scrolls` (L63): **`Scrotoli`**; `nicaea1` (L503): `consiglio di NICEAA`; `Angloamerica2` (L132): `L'anglo-americano`; `notre-dame` (L99) & `Teotihuacan` (L148): active voice (`ha costruito`, `costruiscono`); `king_south` (L88): `al Battle Actium`; `sheep_goat` (L137): `capre` → NWT `capri` |
| **3. Untranslated English/Latin, footnotes (`*_fn`), & genealogies** | 139 | **56** standalone prose/historical rows (`69weeks2`, `missionary1`, `vulgate`, `gutenberg`, `king_james`, `cornelius`, `septuagint`, `new_world_translation1`/`2`, `hijrah`, `lachish_*`, `destruction_babylon`, `gog_of_magog`, `anointed`, `tribulation`, `oxyrhynchus`, `Copernicus`, `wulfila`, etc.); **16** footnote rows in L349–L369 (`Joshua`, `Ezra`, `Cushite`, `Amalekites`, `Sidonians`, `Jebusites`, `Lydians`, `Hivites [Gibeon]`, `Judith?`, stray `: ` spaces); **67** untranslated English Genesis/Cain genealogy names in L239–L312 & L373–L379 |
| **4. Era markers, `c.`/`ca.`, verse markers & JW NWT consistency** | 34 | Mixed `a.C.`/`BC`/`d.C.`/`CE`/`C.E.`/`E.E.`/`E.E` vs. standard JW **`a.E.V.`** / **`E.V.`**; mixed `c.`/`C.`/`C.563`/`C 100` vs. JW Italian **`ca.`** (or `c.`); uppercase English `(V5)`..`(V31A)` in L86, L92; `testimoni di Geova` lowercase (L66); `potere` vs. `Potenza` (L90); `(W20 maggio)` → `(w20 maggio)` (L95); `Apocalisse` (L74, L134, L139–141, L464) vs. official JW Italian NWT **`Rivelazione`** |
| **5. Grammar, capitalization, dashes & typography** | 28 | `to` (L11): uppercase `A` renders mid-span (`1956 A 1897`) → `a`; `temple1` (L14): ALL CAPS `NISAN` / `ZIV`; stray space in verse refs `:\s+\d` across L23, L465 (plus 16 rows in Sections 2–4); missing articles/prepositions (`nell'autunno`, `delle 13 colonie`, `in inglese`); `ur3` (L151): `Ur III Dinastia` → `Dinastia di Ur III 𒋀𒀕𒆠`; Italian casing (`Figlie di lot`, `GAD`, `Impero Inca` → `Impero inca`, `Regno Longobardo` → `Regno longobardo`, `al-jabr`, `Re del sud` → `Re del Sud`) |

*(Note: Intentional layout choices in `checked=True` rows are preserved untouched — specifically the SOV/word-order split across `daniel2_10`–`daniel2_12` at L454–L456, `age_kings`=`anni` at L19 paired with `became_king` at L50, Genesis 10:16–18 prepositions `ai gebusei`..`agli amatei` at L319–L327, and JW Italian NWT stress/pronunciation accents on L183–L189, L234, L236, and L316–L348.)*

---

## 1. Critical Factual, Dropped-Content & Missing-Era Bugs

| Line | Key | English | Current `text` | Proposed Fix | Issue |
|---:|---|---|---|---|---|
| 4 | `pdf_subject` | Timeline of human history from 4000 B.C.E. to present | `Cronologia dell'umanità` | `Cronologia della storia umana dal 4000 a.E.V. ad oggi` | **Truncated**: dropped `4000 B.C.E. to present` |
| 30 | `ww1` | World War I – 1914–1918 | `Prima guerra mondiale - 1914–1918 E.E.` | `Prima guerra mondiale – 1914–1918` | **Bogus `E.E.` added** (not in English; invalid Italian era marker) |
| 31 | `ww2` | World War II – 1939–1945 | `Seconda Guerra Mondiale - 1939–1945 E.E.` | `Seconda guerra mondiale – 1939–1945` | **Bogus `E.E.` added** + unnecessary title case |
| 42 | `event_exodus` | Exodus from Egypt on Nisan 14th, 1513 B.C.E. | `Esodo dall'Egitto il 14 °, 1513 a.E.V.` | `Esodo dall'Egitto il 14 nisan 1513 a.E.V.` | **Dropped `nisan`** (`14 °` is nonsensical) |
| 73 | `leningrad_codex` | Leningrad Codex written in Cairo 1008 C.E. | `Codice Leningrad scritto nel Cairo d.C.` | `Codice di Leningrado scritto al Cairo nel 1008 E.V.` | **Dropped year `1008`**, untranslated `Leningrad`, wrong prep `nel Cairo`, secular `d.C.` |
| 128 | `tang-dynasty1_c` | Tang | `Codolo` | `Tang` | **Homonym blunder**: "tang" of a blade/tool (*codolo*) instead of the Tang dynasty |
| 145 | `mongol_empire` | Mongol Empire 1206 – 1294 | `Mongol Empire 1206 - 1294 E.V.` | `Impero mongolo 1206 – 1294` | Untranslated `Mongol Empire` + spurious `E.V.` added |
| 208 | `Barak` | Barak, Deborah, Jael | `Barac` | `Barac, Debora, Iael` | **Dropped `Debora, Iael`** (verified `Iael` in Italian NWT Judges 4 on `jw.org/it`) |
| 244 | `Lot` | Lot | `Quantità` | `Lot` | **Homonym blunder**: "a lot / quantity" (*Quantità*) instead of biblical `Lot` |
| 245 | `Ammon` | Ben-ammi (Ammon) | `Ben-Amir (Ammon)` | `Ben-Ammi (Ammon)` | **Corrupted name**: `Ben-Amir` instead of Italian NWT `Ben-Ammi` (Genesi 19:38) |
| 282 | `Shammah` | Shammah | `Schammah` | `Samma` | **German `Sch-` spelling** carried over; Italian NWT (Genesi 36:13) uses **`Samma`** |
| 304 | `Naphish` | Naphish | `Nafo` | `Nafis` | **Corrupted/truncated name**: `Nafo` instead of Italian NWT `Nafìs` / `Nafis` (Genesi 25:15) |
| 463 | `1914CE` | 1914-1918 C.E. | `1914-1918` | `1914-1918 E.V.` | **Dropped `E.V.`** (marked `checked=True`; inconsistent with L462 `70 E.V.`) — *see IT-3* |
| 509 | `southern-song_c` | Southern Song | `Canzone del sud` | `Song meridionali` *(or `Song del Sud`)* | **Homonym blunder**: "Song" translated as music (*Canzone*) |
| 510 | `northern-song_c` | Northern Song | `Canzone settentrionale` | `Song settentrionali` *(or `Song del Nord`)* | **Homonym blunder**: "Song" translated as music (*Canzone*) |

---

## 2. Severe Google Translate Blunders

| Line | Key | English | Current `text` | Proposed Fix | Issue |
|---:|---|---|---|---|---|
| 25 | `jesus_service` | 3.5 years of Jesus’ service, executed Nisan 14, 33 C.E. | `3,5 anni di servizio di Gesù, eseguito Nisan 14, 33 E.V.` | `3,5 anni di ministero di Gesù, giustiziato il 14 nisan 33 E.V.` | **`eseguito`** = "carried out/performed" instead of `giustiziato` ("executed"); English date order `Nisan 14` |
| 29 | `7times2` | 7 times – 2520 years to the Messianic Kingdom 1914 C.E. (Daniel 4:23) | `7 volte - 2520 anni al Regno messianico 1914 E.V. (Daniel 4:23)` | `7 tempi – 2520 anni fino al Regno messianico nel 1914 E.V. (Daniele 4:23)` | **`7 volte`** ("7 times" multiplier) instead of prophetic **`7 tempi`**; English `Daniel` |
| 41 | `rome2` | Paul’s second imprisonment in Rome c. 65 C.E., 2 Timothy written, Paul executed | `La seconda prigionia di Paul a Roma c. 65 E.E., 2 Timothy scritto, Paul ha eseguito` | `Seconda prigionia di Paolo a Roma ca. 65 E.V., stesura di 2 Timoteo, Paolo giustiziato` | **Active voice `Paul ha eseguito`** ("Paul executed [someone]") + `Paul`, `2 Timothy`, `E.E.` |
| 44 | `event_destruction_samaria` | Destruction of Samaria 740 B.C.E. by Assyria | `Distruzione di Samaria 740 a.E.V. di Assiria` | `Distruzione di Samaria nel 740 a.E.V. da parte dell'Assiria` | Wrong preposition **`di Assiria`** ("of Assyria") instead of agent **`da parte dell'Assiria`** |
| 45 | `event_destruction_jerusalem1` | Destruction of Jerusalem 607 B.C.E. by Babylon, 390 years after the division of the kingdom (Ezekiel 4:5) | `Distruzione di Gerusalemme 607 a.E.V. Di Babylon, 390 anni dopo la divisione del regno (Ezechiele 4: 5)` | `Distruzione di Gerusalemme nel 607 a.E.V. da parte di Babilonia, 390 anni dopo la divisione del regno (Ezechiele 4:5)` | **`Di Babylon`** (wrong prep + capitalized + English), stray space `4: 5` |
| 46 | `event_temple_rebuilt` | Temple in Jerusalem rebuilt 515 B.C.E. | `Tempio a Gerusalemme ricostruita 515 a.E.V.` | `Tempio di Gerusalemme ricostruito nel 515 a.E.V.` | Gender mismatch (`Tempio` masc. + **`ricostruita`** fem.) |
| 47 | `event_jerusalem_rebuilt` | Jerusalem wall rebuilt 455 B.C.E. | `Gerusalemme muro ricostruito 455 a.E.V.` | `Mura di Gerusalemme ricostruite nel 455 a.E.V.` | English noun-adjunct order `Gerusalemme muro` |
| 48 | `event_destruction_jerusalem2` | Destruction of Jerusalem 70 C.E. by Rome under Titus | `Distruzione di Gerusalemme 70 E.V. di Roma sotto Titus` | `Distruzione di Gerusalemme nel 70 E.V. da parte di Roma sotto Tito` | Wrong agent prep `di Roma` + untranslated `Titus` |
| 58 | `ransom` | Middle of week “sacrifice to cease” Daniel 9:27 | `Sacrificio per cessare a metà settimana "Daniel 9:27` | `A metà della settimana: «farà cessare sacrificio» (Daniele 9:27)` | Garbled clause order ("sacrifice in order to cease"), stray unmatched `"`, English `Daniel` (Italian NWT Dan 9:27: *«Alla metà della settimana farà cessare sacrificio e offerta»*) |
| 62 | `tischendorf` | Tischendorf discovers the Codex Sinaiticus from the 4th century in 1844 | `Tischendorf scopre il Codice Sinaiticus dal IV secolo del 1844` | `Tischendorf scopre il Codice Sinaitico del IV secolo nel 1844` | Garbled prepositions **`dal IV secolo del 1844`** ("from the 4th century of 1844") + Latin `Sinaiticus` |
| 63 | `dead_sea_scrolls` | Dead Sea Scrolls written | `Scrotoli del Mar Morto scritto` | `Rotoli del Mar Morto scritti` | **Typo `Scrotoli`** (EN `Scrolls` + IT `Rotoli`) + singular `scritto` |
| 67 | `gilead_school` | Watchtower Bible School of Gilead begins on Monday, February 1, 1943 | `La scuola biblica di orologeria di Gilead inizia lunedì 1 febbraio 1943` | `La Scuola Biblica di Galaad (Watchtower) inizia lunedì 1° febbraio 1943` | **`orologeria`** ("watchmaking") mistranslates `Watchtower`; `Gilead` → JW Italian `Galaad` |
| 74 | `john` | John writes “Revelation” while exiled on Patmos 96-98 C.E. | `John scrive "Apocalisse" mentre si esibì su Patmos 96-98 E.V.` | `Giovanni scrive “Rivelazione” mentre era esiliato a Patmos, 96-98 E.V.` *(or `“Apocalisse”` — see IT-4)* | **`mentre si esibì`** ("while he performed on stage"!) instead of `esiliato`; `John` → `Giovanni`; `su Patmos` → `a Patmos` |
| 83 | `affliction` | 400-year affliction (Acts 7:6) – Ishmael 1913 B.C.E. | `Inflizione di 400 anni (Atti 7: 6) - Ishmael 1913 a.C.` | `Afflizione di 400 anni (Atti 7:6) – Ismaele 1913 a.E.V.` | **`Inflizione`** = inflicting punishment (not suffering oppression); `Ishmael` → `Ismaele`; `a.C.` → `a.E.V.`; `7: 6` |
| 88 | `king_south` | Ptolemy I, II, III, IV (v11, 12), V (v15, 16) to the Battle of Actium 31 B.C.E. | `Tolomeo I, II, III, IV (V11, 12), V (V15, 16) al Battle Actium 31 a.E.V.` | `Tolomeo I, II, III, IV (v. 11, 12), V (v. 15, 16) fino alla battaglia di Azio nel 31 a.E.V.` | `al Battle Actium` (untranslated + missing `fino alla` & Italian `Azio`) + `(V11, 12)` |
| 99 | `notre-dame` | Notre-Dame de Paris built 1163-1260 | `Notre-Dame de Paris ha costruito 1163-1260` | `Notre-Dame de Paris costruita nel 1163-1260` | **Active voice `ha costruito`** ("Notre-Dame built [something]") |
| 101 | `affliction1` | 400-year affliction | `Inflizione di 400 anni` | `Afflizione di 400 anni` | Same `Inflizione` mistranslation as L83 |
| 118 | `epic_gilgamesh` | Epic of Gilgamesh (Sîn-lēqi-unninni) | `Epico di Gilgamesh (Sîn-lēqi-unninni)` | `Epopea di Gilgamesh (Sîn-lēqi-unninni)` | Adjective **`Epico`** instead of noun **`Epopea`** |
| 132 | `Angloamerica2` | The Anglo-American World Power is symbolized by the feet of iron mixed with clay in the prophecy in Daniel 2:33, 41-43 | `L'anglo-americano è simboleggiato dai piedi del ferro mescolati con argilla nella profezia in Daniele 2:33, 41-43` | `La Potenza mondiale anglo-americana è simboleggiata dai piedi di ferro mescolati con argilla nella profezia di Daniele 2:33, 41-43` | **`L'anglo-americano`** (an individual person) instead of `La Potenza mondiale anglo-americana` (cf. L444/L456); `del ferro` → `di ferro` |
| 137 | `sheep_goat` | Earth’s inhabitants are judged, separating sheep and goats (Matthew 25:31-33) | `Gli abitanti della Terra sono giudicati, separando pecore e capre (Matteo 25: 31-33)` | `Gli abitanti della Terra sono giudicati, separando le pecore dai capri (Matteo 25:31-33)` | Italian NWT Matthew 25:32 uses **`capri`** (not `capre`); stray space `25: 31-33` |
| 148 | `Teotihuacan` | Largest city in the Americas, pyramids built c. 200 C.E. | `La più grande città delle Americhe, le piramidi costruiscono c. 200 E.V.` | `La più grande città delle Americhe, piramidi costruite ca. 200 E.V.` | **Active voice `costruiscono`** ("the pyramids build") + `c.` |
| 159 | `xia-dynasty2` | c. 2070 – c. 1600 B.C.E.; era first alluded to during the Western Zhou period | `C. 2070 - c. 1600 a.C.; Era alluso per la prima volta durante il periodo di Zhou occidentale` | `ca. 2070 – ca. 1600 a.E.V.; epoca menzionata per la prima volta nel periodo dei Zhou occidentali` | Garbled **`Era alluso`** (impersonal passive without subject) + `C.`/`a.C.` |
| 180 | `timeline_created` | This timeline was created in 2023, the hottest year in human history and the last 125,000 years | `Questa sequenza temporale è creata nel 2023, l'anno più caldo della storia umana e negli ultimi 125.000 anni` | `Questa linea del tempo è stata creata nel 2023, l'anno più caldo della storia umana e degli ultimi 125.000 anni` | Present passive `è creata` → `è stata creata`; `negli ultimi` ("in the last") → `degli ultimi` ("of the last") |
| 503 | `nicaea1` | First Council of Nicaea | `Primo consiglio di NICEAA` | `Primo Concilio di Nicea` | **`consiglio`** ("advice/board" instead of `Concilio`) + ALL CAPS typo **`NICEAA`** |

---

## 3. Untranslated English/Latin, Footnotes (`*_fn`) & Proper Names

### A. Standalone Prose, Proper Names & Historical Figures (56 rows)

| Line | Key | English | Current `text` | Proposed Fix | Issue |
|---:|---|---|---|---|---|
| 24 | `69weeks2` | 69 weeks to the Messiah – Daniel 9:25 | `69 settimane al Messia - Daniel 9:25` | `69 settimane fino al Messia – Daniele 9:25` | English `Daniel` |
| 35 | `missionary1` | First Missionary Journey of Paul, c. 47-48 C.E. with Barnabas and John Mark | `Primo viaggio missionario di Paolo, c. 47-48 E.V. con Barnabas e John Mark` | `Primo viaggio missionario di Paolo, ca. 47-48 E.V. con Barnaba e Giovanni Marco` | English `Barnabas`, `John Mark`, `c.` |
| 36 | `circumcision` | Circumcision issue at Antioch, conference in Jerusalem c. 49 C.E. | `Problema sulla circoncisione ad Antioch, conferenza a Gerusalemme c. 49 E.V.` | `Questione della circoncisione ad Antiochia, concilio di Gerusalemme ca. 49 E.V.` | English `Antioch`, `c.` |
| 39 | `caesarea` | Paul in custody in Caesarea c. 56-58 C.E. | `Paolo in custodia a Cesarea c. 56-58 E.V.` | `Paolo in custodia a Cesarea ca. 56-58 E.V.` | `c.` (plus `detenzione` optional) |
| 40 | `rome1` | Paul’s first imprisonment in Rome c. 59-61 C.E. | `La prima prigionia di Paul a Roma c. 59-61 C.E.` | `Prima prigionia di Paolo a Roma ca. 59-61 E.V.` | English `Paul`, `C.E.`, `c.` |
| 51 | `vulgate` | Vulgate completed by Jerome (Latin translation of the Bible) c. 405 C.E. | `Vulgata completata da Jerome (traduzione latina della Bibbia) c. 405 E.V.` | `Vulgata completata da Girolamo (traduzione latina della Bibbia) ca. 405 E.V.` | English `Jerome` → **`Girolamo`**, `c.` |
| 52 | `gutenberg` | Gutenberg Bible printed 1455 | `Gutenberg Bible stampata 1455` | `Bibbia di Gutenberg stampata nel 1455` | Untranslated `Gutenberg Bible` |
| 53 | `erasmus` | Greek text of Christian Greek Scriptures published by Desiderius Erasmus of Rotterdam 1516 | `Testo greco di Scritture greche cristiane pubblicate da Desiderius Erasmus di Rotterdam 1516` | `Testo greco delle Scritture Greche Cristiane pubblicato da Erasmo da Rotterdam nel 1516` | Latin `Desiderius Erasmus` → **`Erasmo da Rotterdam`** + fem. pl. `pubblicate` agreeing with *Scritture* instead of *Testo* |
| 56 | `king_james` | King James Bible 1611 | `King James Bible 1611` | `Bibbia di re Giacomo 1611` *(or `Versione di re Giacomo (King James) 1611`)* | Untranslated `King James Bible` |
| 59 | `cornelius` | Cornelius baptized at the end of 70 weeks (Daniel 9:24) in 36 C.E. | `Cornelius battezzato alla fine di 70 settimane (Daniele 9:24) nel 36 E.V.` | `Cornelio battezzato alla fine delle 70 settimane (Daniele 9:24) nel 36 E.V.` | Untranslated `Cornelius` → **`Cornelio`** |
| 64 | `septuagint` | Septuagint LXX translated | `Septuagint LXX tradotto` | `Settanta (LXX) tradotta` | Untranslated `Septuagint` → JW Italian **`Settanta`** + gender |
| 65 | `watchtower` | First issue of “Zion’s Watch Tower and Herald of Christ’s Presence” published in 1879 | `Il primo numero di "Zion’s Watch Tower and Herald of Christ's Presence" è pubblicato nel 1879` | `Il primo numero di “Torre di Guardia di Sion e Araldo della presenza di Cristo” pubblicato nel 1879` *(or keep English title in parens)* | Untranslated magazine title (official JW Italian title verified on `jw.org/it`) |
| 68 | `new_world_translation1` | “New World Translation of the Holy Scriptures” released in Manchester, England on June 18, 1960, reintroduces the name Jehovah in many parts of the Bible | `New World Translation of the Holy Scritture rilasciato a Manchester, in Inghilterra, il 18 giugno 1960, reintroduce il nome Geova in molte parti della Bibbia` | `“Traduzione del Nuovo Mondo delle Sacre Scritture” pubblicata a Manchester, in Inghilterra, il 18 giugno 1960; reintroduce il nome Geova in molte parti della Bibbia` | Mixed EN+IT title + masc. `rilasciato` |
| 69 | `new_world_translation2` | Revised “New World Translation of the Holy Scriptures” released at annual meeting 2013, optimized to be used digitally and online | `Reviso "New World Translation of the Holy Scritture" rilasciato durante la riunione annuale 2013, ottimizzata per essere utilizzata digitalmente e online` | `Edizione riveduta della “Traduzione del Nuovo Mondo delle Sacre Scritture” presentata all'adunanza annuale del 2013, ottimizzata per l'uso digitale e online` | Non-word **`Reviso`**, mixed EN+IT title, gender clash |
| 71 | `codex_sinaiticus` | Codex Sinaiticus written | `Codex sinaiticus scritto` | `Codice Sinaitico scritto` | Latin `Codex sinaiticus` → JW Italian **`Codice Sinaitico`** |
| 72 | `codex_vaticanus` | Codex Vaticanus written | `Codice Vaticanus scritto` | `Codice Vaticano scritto` | Mixed `Codice Vaticanus` → JW Italian **`Codice Vaticano`** |
| 79 | `hijrah` | Hijrah – Journey from Mecca to Medina, July 16, 622 | `Hijrah - Journey Mecca a Medina 16 luglio 622` | `Egira – Viaggio dalla Mecca a Medina, 16 luglio 622` | Untranslated `Hijrah` and `Journey` |
| 82 | `joseph_sold` | Joseph sold as a slave at the age of 17 – Gen 37:2 | `Joseph è stato venduto come schiavo all'età di 17 anni - Gen 37: 2` | `Giuseppe venduto come schiavo all'età di 17 anni – Gen 37:2` | English `Joseph` → `Giuseppe` + `37: 2` |
| 84 | `Alexander` | Alexander the Great (Daniel 11:3) | `Alexander the Great (Daniel 11: 3)` | `Alessandro Magno (Daniele 11:3)` | Fully untranslated English + `11: 3` |
| 85 | `persia` | Cyrus the Great, Cambyses II, Darius I 490 B.C.E., Xerxes I 480 B.C.E. (husband of Esther, Daniel 11:2) | `Cyrus the Great, Cambyses II, Darius I 490 a.C., Xerxes I 480 a.C. (marito di Esther, Daniele 11: 2)` | `Ciro il Grande, Cambise II, Dario I 490 a.E.V., Serse I 480 a.E.V. (marito di Ester, Daniele 11:2)` | English names (`Cyrus the Great`, `Cambyses II`, `Darius I`, `Xerxes I`, `Esther`), `a.C.`, `11: 2` |
| 92 | `king_north2` | Germany with Emperor William I 1871 (v28), 1914 (v29), 1935 (v30b), 1939 (v31a) | `Germania con imperatore William I 1871 (V28), 1914 (V29), 1935 (V30b), 1939 (V31A)` | `Germania con l'imperatore Guglielmo I 1871 (v. 28), 1914 (v. 29), 1935 (v. 30b), 1939 (v. 31a)` | English `William I` → `Guglielmo I`; uppercase `(V28)`..`(V31A)` |
| 94 | `king_north4` | Soviet Union 1945-1991 (Daniel 11:32-39, 40b, 41) | `Unione Sovietica 1945-1991 (Daniel 11: 32-39, 40b, 41)` | `Unione Sovietica 1945-1991 (Daniele 11:32-39, 40b, 41)` | English `Daniel` + `11: 32-39` |
| 98 | `suryavarman2` | King Suryavarman II builds Angkor Wat 1113-1150 | `King Suryavarman II Costruisce Angkor Wat 1113-1150` | `Il re Suryavarman II costruisce Angkor Wat 1113-1150` | English `King` + uppercase `Costruisce` |
| 105 | `rosetta` | Rosetta stone 196 B.C.E. | `Rosetta Stone 196 a.E.V.` | `Stele di Rosetta 196 a.E.V.` | Untranslated `Rosetta Stone` |
| 112 | `Josephus` | Josephus c. 37 – c. 100 C.E. | `Josephus c. 37 - c. 100 E.V.` | `Giuseppe Flavio ca. 37 – ca. 100 E.V.` | Latin/English `Josephus` → **`Giuseppe Flavio`** + `c.` |
| 114 | `lachish_letters` | Lachish letters c. 590 B.C.E. | `Lettere di lachish c. 590 a.E.V.` | `Lettere di Lachis ca. 590 a.E.V.` | Italian NWT spelling **`Lachis`** (lowercase `lachish`) + `c.` |
| 115 | `lachish_reliefs` | Lachish reliefs c. 681 B.C.E. | `Rilievi lachish c. 681 a.E.V.` | `Rilievi di Lachis ca. 681 a.E.V.` | Same as L114 + missing `di` |
| 116 | `mesha_stele` | Mesha Stele (Moabite stone) c. 840 B.C.E. | `Mesha Stele (MOABITE STONE) c. 840 a.E.V.` | `Stele di Mesa (pietra moabita) ca. 840 a.E.V.` | Untranslated ALL CAPS `(MOABITE STONE)`, word order, `c.` |
| 129 | `gonghe` | Gonghe Regency 841-828 B.C.E. | `Gonghe Regency 841-828 BC` | `Reggenza di Gonghe 841-828 a.E.V.` | English `Gonghe Regency` + `BC` |
| 131 | `siloam-tunnel` | Hezekiah extends Siloam tunnel | `Hezekiah estende il tunnel siloam` | `Ezechia amplia il tunnel di Siloe` | English `Hezekiah` (cf. L411 `Ezechia`) + `siloam` → Italian NWT `Siloe` |
| 133 | `Manetho` | Manetho writes Aegyptiaca | `Manetho scrive Aegyptiaca` | `Manetone scrive Aegyptiaca` | Latin/English `Manetho` → Italian **`Manetone`** |
| 134 | `destruction_babylon` | Destruction of Babylon the Great (Revelation 17:3, 15-18; 18:9, 10) | `Distruzione di Babylon the Great (Apocalisse 17: 3, 15-18; 18: 9, 10)` | `Distruzione di Babilonia la Grande (Rivelazione 17:3, 15-18; 18:9, 10)` *(or `Apocalisse` — see IT-4)* | Untranslated `Babylon the Great` + stray spaces + `Apocalisse` |
| 136 | `gog_of_magog` | Attack of Gog of Magog (Ezekiel 38:1, 2, 9-12, 18-23) | `Attacco di Gog of Magog (Ezechiele 38: 1, 2, 9-12, 18-23)` | `Attacco di Gog di Magog (Ezechiele 38:1, 2, 9-12, 18-23)` | English `of` + `38: 1` |
| 138 | `anointed` | Gathering of Kingdom rulers (Matthew 24:31; 1 Corinthians 15:50-53; 1 Thessalonians 4:15-17) | `Gathering of Kingdom Rulers (Matteo 24:31; 1 Corinzi 15: 50-53; 1 Tessalonicesi 4: 15-17)` | `Radunamento dei governanti del Regno (Matteo 24:31; 1 Corinzi 15:50-53; 1 Tessalonicesi 4:15-17)` | Untranslated `Gathering of Kingdom Rulers` + stray spaces |
| 139 | `armageddon` | Battle of Armageddon (Revelation 16:14, 16; Isaiah 13:9; 2 Peter 3:12) | `Battaglia di Armageddon (Apocalisse 16:14, 16; Isaia 13: 9; 2 Pietro 3:12)` | `Battaglia di Armaghedon (Rivelazione 16:14, 16; Isaia 13:9; 2 Pietro 3:12)` *(see IT-4)* | NWT `Armaghedon` / `Rivelazione` + `13: 9` |
| 140 | `millennium` | God’s Kingdom begins its 1000-year reign (Revelation 5:9, 10; 20:4, 6) | `Il regno di Dio inizia il suo regno di 1000 anni (Apocalisse 5: 9, 10; 20: 4, 6)` | `Il Regno di Dio inizia il suo regno di 1000 anni (Rivelazione 5:9, 10; 20:4, 6)` *(see IT-4)* | Stray spaces + lowercase `regno di Dio` + `Apocalisse` |
| 141 | `great_crowd` | A great crowd survives Armageddon (Revelation 7:9, 14; Psalm 37:9-11) | `Una grande folla sopravvive ad Armageddon (Apocalisse 7: 9, 14; Salmo 37: 9-11)` | `Una grande folla sopravvive ad Armaghedon (Rivelazione 7:9, 14; Salmo 37:9-11)` *(see IT-4)* | Stray spaces + `Armageddon`/`Apocalisse` |
| 143 | `khmer_empire_c` | Khmer Empire - Angkor period | `Khmer Empire - periodo di Angkor` | `Impero khmer – periodo di Angkor` | Untranslated `Khmer Empire` |
| 146 | `maya_classic_c` | Maya civilization – Classic period | `Maya Civilization - periodo classico` | `Civiltà maya – periodo classico` | Untranslated `Maya Civilization` |
| 147 | `maya_postclassic_c` | Maya civilization – Postclassic period | `Maya Civilization - periodo postclassico` | `Civiltà maya – periodo postclassico` | Untranslated `Maya Civilization` |
| 149 | `Dionysius_Exiguus` | Dionysius Exiguus, inventor of Anno Domini | `Dionysius exiguus, inventore di Anno Domini` | `Dionigi il Piccolo, inventore dell'Anno Domini` | Latin `Dionysius exiguus` (lowercase `e`) → Italian **`Dionigi il Piccolo`** |
| 150 | `Umayyad_c` | Umayyad | `Omayyad` | `Omayyadi` | English/mixed spelling `Omayyad` → Italian **`Omayyadi`** (or `Ommayyadi`) |
| 162 | `joseph_jacob_reunited` | Joseph and Jacob reunited in Egypt – 1728 B.C.E. (Gen 45:11; 47:9) | `Joseph e Jacob si riunirono in Egitto - 1728 a.E.V. (Gen 45:11; 47: 9)` | `Giuseppe e Giacobbe si riuniscono in Egitto – 1728 a.E.V. (Gen 45:11; 47:9)` | English `Joseph e Jacob` + `47: 9` |
| 165 | `daniel2_iron_c` | Iron legs from Daniel 2 | `Gambe di ferro da Daniel 2` | `Gambe di ferro di Daniele 2` | English `Daniel` + `da` → `di` |
| 166 | `argenteus` | Codex Argenteus c. 505 | `Codex Argenteus c. 505` | `Codice Argenteo ca. 505` *(or `Codex Argenteus ca. 505`)* | Latin `Codex Argenteus` + `c.` |
| 179 | `tribulation` | The Great Tribulation (Mark 13:19; Daniel 12:1; Matt 24:21, 22) | `The Great Tribolation (Marco 13:19; Daniele 12: 1; Matt 24:21, 22)` | `La grande tribolazione (Marco 13:19; Daniele 12:1; Matt 24:21, 22)` | Untranslated `The Great Tribolation` (hybrid) + `12: 1` |
| 498 | `Caligula` | Caligula | `Caligula` | `Caligola` | Latin/English `Caligula` → Italian **`Caligola`** |
| 500 | `Galba-Otho-Vitellius` | Galba, Otho and Vitellius (Year of the Four Emperors) | `Galba, Otho e Vitellius (anno dei quattro imperatori)` | `Galba, Otone e Vitellio (Anno dei quattro imperatori)` | Latin/English `Otho`, `Vitellius` |
| 504 | `oxyrhynchus` | Oxyrhynchus Papyri | `Oxyrhynchus papiri` | `Papiri di Ossirinco` | Untranslated `Oxyrhynchus` + English word order |
| 507 | `ming-dynasty_c` | Ming dynasty in imperial China | `Ming Dynasty nella Cina imperiale` | `Dinastia Ming nella Cina imperiale` | Untranslated `Ming Dynasty` |
| 512 | `Copernicus` | Nicolaus Copernicus | `Nicolaus Copernicus` | `Niccolò Copernico` | Latin `Nicolaus Copernicus` → Italian **`Niccolò Copernico`** (cf. L513 `Galileo Galilei`) |
| 524 | `tang-dynasty2_c` | Tang dynasty | `Tang Dynasty` | `Dinastia Tang` | Untranslated `Tang Dynasty` |
| 527 | `Genghis` | Genghis Khan | `Genghis Khan` | `Gengis Khan` | English `Genghis` → Italian **`Gengis Khan`** |
| 529 | `gupta_empire_c` | Gupta Empire | `Gupta Empire` | `Impero Gupta` | Untranslated `Gupta Empire` |
| 532 | `Mamluk_c` | Mamluk Sultanate | `Mamluk Sultanato` | `Sultanato mamelucco` *(or `Sultanato dei Mamelucchi`)* | Untranslated `Mamluk` + English word order |
| 534 | `wulfila` | Wulfila Bible | `Wulfila Bible` | `Bibbia di Wulfila` *(or `Bibbia di Ulfila`)* | Untranslated `Wulfila Bible` |

### B. Footnotes Cluster (L349–L369 — 16 flagged rows out of 21)

*(Rows L351, L353, L354, L363, and L367 are already clean Italian. The remaining 16 contain untranslated English book names/demonyms, non-Italian forms, and/or stray spaces after `:` in verse references.)*

| Line | Key | Current `text` | Proposed Fix | Issues |
|---:|---|---|---|---|
| 349 | `Ham_fn` | `1) Egiziani: Salmi 105: 23` | `1) Egiziani: Salmo 105:23` | Plural `Salmi` → `Salmo`, stray space `105: 23` |
| 350 | `Canaan_fn` | `2) Canaaniti: Joshua 13: 3` | `2) Cananei: Giosuè 13:3` | English/anglicized `Canaaniti` (`Cananei`), `Joshua` (`Giosuè`), `13: 3` |
| 352 | `Elam_fn` | `4) Elamiti: Ezra 4: 9` | `4) Elamiti: Esdra 4:9` | English `Ezra` (`Esdra`), `4: 9` |
| 355 | `Cush_fn` | `7) Etiopiano [Cushite]: 2 Re 19: 9` | `7) Etiopi [Cusiti]: 2 Re 19:9` | Singular `Etiopiano`, English `Cushite` (`Cusiti`, cf. L328 `Cus`), `19: 9` |
| 356 | `Edom_fn` | `8) Edomiti: Numeri 20: 14-17` | `8) Edomiti: Numeri 20:14-17` | Stray space `20: 14-17` |
| 357 | `Moab_fn` | `9) Moabiti: Deuteronomio 23: 3, 4` | `9) Moabiti: Deuteronomio 23:3, 4` | Stray space `23: 3, 4` |
| 358 | `Ammon_fn` | `10) Amoniti: Joshua 12: 2` | `10) Ammoniti: Giosuè 12:2` | Misspelled `Amoniti` (`Ammoniti` in NWT Gen 19:38), `Joshua`, `12: 2` |
| 359 | `Midian_fn` | `11) Madianiti: Numeri 31: 2, 3` | `11) Madianiti: Numeri 31:2, 3` | Stray space `31: 2, 3` |
| 360 | `Amalek_fn` | `12) Amalekites: 1 Samuele 15: 2` | `12) Amalechiti: 1 Samuele 15:2` | English `Amalekites` (JW Italian NWT: `amalechiti`), `15: 2` |
| 361 | `Teman_fn` | `13) Temaniti: Giobbe 42: 7` | `13) Temaniti: Giobbe 42:7` | Stray space `42: 7` |
| 362 | `Sidon_fn` | `14) Sidonians: Zaccaria 9: 2` | `14) Sidoni: Zaccaria 9:2` | English `Sidonians` (JW Italian NWT: `sidoni`), `9: 2` |
| 364 | `Jebusite_fn` | `16) Jebusites: Joshua 15:63` | `16) Gebusei: Giosuè 15:63` | English `Jebusites` (`Gebusei`, cf. L319 `ai gebusei`), `Joshua` |
| 365 | `Judith` | `Judith?` | `Giuditta?` | Untranslated English `Judith?` |
| 366 | `Lud_fn` | `17) Lydians: 1 Cronache 1:17` | `17) Lidi: 1 Cronache 1:17` | English `Lydians` → `Lidi` |
| 368 | `Amorite_fn` | `19) Amoriti: Giudici 6:10` | `19) Amorrei: Giudici 6:10` | Anglicized `Amoriti` → JW Italian NWT `Amorrei` (cf. L320 `agli amorrei`) |
| 369 | `Hivite_fn` | `20) Hivites [Gibeon]: Joshua 9: 3, 7` | `20) Ivvei [Gabaon]: Giosuè 9:3, 7` | English `Hivites` (`Ivvei`, cf. L322 `agli ivvei`), `Gibeon` (`Gabaon`), `Joshua`, `9: 3, 7` |

### C. Untranslated Genesis & Cain Genealogy Names (67 rows)

Most patriarchal descendants of Abraham, Isaac, Jacob, Esau, Ishmael, Keturah (L239–L312), and Cain (L373–L379) were left in raw English. All proposed Italian forms below are verified against `jw.org/it` (*Traduzione del Nuovo Mondo*, Genesi 4, 11, 22, 25, 29–30, 36, 46):

- **Abraham, Sarah, Jacob, Leah & Rachel's families (L239–L269 — 19 flagged rows; plus L268 in Section 5):**
  - L239 `Sarah`: `Sarah` → **`Sara`**
  - L240 `Hagar`: `Hagar` → **`Agar`** *(or `Àgar`)*
  - L241 `Haran`: `Haran` → **`Hàran`** *(Gen 11:27 NWT)*
  - L242 `Reumah`: `Reumah` → **`Reuma`**
  - L243 `Milcah`: `Milcah` → **`Milca`**
  - L246 `Bethuel`: `Bethuel` → **`Betuel`** *(or `Betuèl`)*
  - L247 `Rebekah`: `Rebekah` → **`Rebecca`**
  - L249 `Leah`: `Leah` → **`Lea`**
  - L250 `Rachel`: `Rachel` → **`Rachele`**
  - L251 `Bilhah`: `Bilhah` → **`Bila`**
  - L252 `Zilpah`: `Zilpah` → **`Zilpa`**
  - L253 `Reuben`: `Reuben` → **`Ruben`**
  - L254 `Simeon`: `Simeon` → **`Simeone`**
  - L257 `Issachar`: `Issachar` → **`Issacar`**
  - L258 `Zebulun`: `Zebulun` → **`Zabulon`**
  - L259 `Dinah`: `Dinah` → **`Dina`**
  - L263 `Manasseh2`: `(Manasse` → **`(Manasse`** *(actually `Manasse` is already Italian; wait — L264 `ed Ephraim)` has English `Ephraim`! Note: L263 `(Manasse` is valid Italian, so only L264 `Ephraim` needs fixing! Let's recount L263 carefully — keeping `(Manasse` unchanged leaves 66 or 67; see note below)*
  - L264 `Ephraim`: `ed Ephraim)` → **`ed Efraim)`**
  - L265 `Benjamin`: `Benjamin` → **`Beniamino`**
  - L269 `Asher`: `Asher` → **`Aser`**
- **Nahor's sons & Esau's descendants (L270–L295 — 26 rows):**
  - L270 `Milcah1`: `Uz, Buz, Kemuel,` → **`Uz, Buz, Chemuel,`**
  - L271 `Milcah2`: `Chesed, Hazo,` → **`Chesed, Azo,`**
  - L272 `Milcah3`: `Pildash, Jidlaph` → **`Pildas, Gidlaf`** *(Gen 22:22 NWT: `Pildàs, Gidlàf`)*
  - L273 `Tebah`: `Tebah` → **`Teba`**
  - L274 `Gaham`: `Gaham` → **`Gaam`**
  - L275 `Tahash`: `Tahash` → **`Taas`**
  - L276 `Maacah`: `Maacah` → **`Maaca`**
  - L277 `Mahalath`: `Mahalath/` → **`Maalat/`**
  - L278 `Basemath`: `Basemath` → **`Basemat`**
  - L279 `Reuel`: `Reuel` → **`Reuel`** *(already matches NWT Italian; optionally keep or omit from edits)*
  - L280 `Nahath`: `Nahath` → **`Naat`**
  - L281 `Zerah`: `Zerah` → **`Zera`**
  - L283 `Mizzah`: `Mizzah` → **`Mizza`**
  - L284 `Adah`: `Adah` → **`Ada`**
  - L285 `Eliphaz`: `Eliphaz` → **`Elifaz`**
  - L286 `Teman`: `Teman` → **`Teman`** *(already Italian)*
  - L287 `Omar`: `Omar` → **`Omar`** *(already Italian)*
  - L288 `Zepho`: `Zepho` → **`Zefo`**
  - L289 `Kenaz`: `Kenaz` → **`Chenaz`**
  - L290 `Korah`: `Korah` → **`Cora`**
  - L291 `Korah_Gatam`: `Korah, Gatam` → **`Cora, Gatam`**
  - L292 `Amalek`: `Amalek` → **`Amalec`**
  - L293 `Oholibamah`: `Oholibamah` → **`Oolibama`**
  - L294 `Jeush`: `Jeush` → **`Ieus`**
  - L295 `Jalam`: `Jalam` → **`Ialam`**
- **Ishmael & Keturah's sons (L296–L312 — 15 flagged rows):**
  - L296 `Nebaioth`: `Nebaioth` → **`Nebaiot`** *(or `Nebaiòt`)*
  - L297 `Kedar`: `Kedar` → **`Chedar`** *(or `Chedàr`)*
  - L298 `Mishma`: `Mishma` → **`Misma`**
  - L299 `Adbeel_Mibsam`: `Adbeel, Mibsam` → **`Adbeel, Mibsam`** *(fix lowercase `mibsam` → `Mibsam`!)*
  - L300 `Dumah_Massa`: `Dumah, Massa` → **`Duma, Massa`**
  - L301 `Hadad`: `Hadad` → **`Adad`** *(Gen 25:15 NWT: `Adàd`)*
  - L302 `Tema`: `Tema` → **`Tema`** *(already Italian)*
  - L303 `Jetur`: `Jetur` → **`Ietur`** *(Gen 25:15 NWT: `Ietùr`)*
  - L305 `Kedemah`: `Kedemah` → **`Chedema`** *(Gen 25:15 NWT: `Chedèma`)*
  - L306 `Keturah`: `Keturah` → **`Chetura`** *(Gen 25:1 NWT: `Chetùra`)*
  - L307 `Zimran`: `Zimran` → **`Zimran`** *(already Italian)*
  - L308 `Jokshan`: `Jokshan` → **`Iocsan`** *(Gen 25:2 NWT: `Iocsàn`)*
  - L309 `Medan`: `Medan` → **`Medan`** *(already Italian)*
  - L311 `Ishbak`: `Ishbak` → **`Isbac`** *(Gen 25:2 NWT: `Isbàc`)*
  - L312 `Shuah`: `Shuah` → **`Sua`** *(or `Suah`, Gen 25:2 NWT: `Suah`)*
- **Cain's line (L373–L379 — 7 rows):**
  - L373 `Mehujael`: `Mehujael` → **`Mehuiael`** *(Gen 4:18 NWT)*
  - L374 `Methushael`: `Methushael` → **`Metusael`**
  - L375 `Jabal`: `Jabal` → **`Iabal`** *(Gen 4:20 NWT: `Iabàl`)*
  - L376 `Jubal`: `Giubal` → **`Iubal`** *(Gen 4:21 NWT: `Iubàl`, matching `Iabàl`)*
  - L377 `Zillah`: `Zillah` → **`Zilla`**
  - L378 `Tubal-cain`: `Tubal-Caino` → **`Tubal-Cain`** *(Gen 4:22 NWT: `Tubal-Cain`, not `-Caino`)*
  - L379 `Naamah`: `Naamah` → **`Naama`**

*(Note: Notice that L263 `(Manasse`, L279 `Reuel`, L286 `Teman`, L287 `Omar`, L302 `Tema`, L307 `Zimran`, L309 `Medan`, and L312 `Suah` already match Italian orthography without accents, so only ~59 of the 67 listed genealogy rows actually require a character change if NWT accent marks are omitted on L239–L313/L370–L379; see Question **IT-4**.)*

---

## 4. Era Markers, Circa (`c.` / `ca.`), Verse Markers & JW Italian NWT Consistency

### A. Era Markers (`a.E.V.` / `E.V.`)
Lines L5–L6 (`checked=True`) and L457–L462 (`checked=True`) establish **`a.E.V.`** (*avanti l'era volgare*) and **`E.V.`** (*era volgare*) as the official JW Italian convention. Unchecked rows currently mix 7 inconsistent variants:
- **English `CE` / `C.E.`**: L38 (`52-56 C.E.`), L40 (`59-61 C.E.`), L57 (`29 CE`), L123 (`9 CE`), L125 (`304-439 CE`), L468 (`25-220 CE`), L469 (`368-581 CE`), L470 (`420-589 CE`) → **`E.V.`**
- **English `BC`**: L111 (`399 BC`), L129 (`841-828 BC`) → **`a.E.V.`**
- **Bogus `E.E.` / `E.E`**: L30 (`1914–1918 E.E.`, remove), L31 (`1939–1945 E.E.`, remove), L37 (`49-52 E.E`, missing period + wrong letters → **`E.V.`**), L41 (`65 E.E.` → **`E.V.`**)
- **Secular Italian `a.C.` / `d.C.`**: L43 (`997 a.C.`), L73 (`d.C.`), L75 (`c. 483 a.C.`), L81 (`1513 a.C.`), L83 (`1913 a.C.`), L85 (`490 a.C.`, `480 a.C.`), L106 (`425 a.C.`), L107 (`384 - 322 a.C.`), L109 (`495 a.C.`), L110 (`348 a.C.`), L113 (`106–43 a.C.`), L120 (`1600-1046 a.C.`), L121 (`1046-771 a.C.`), L122 (`221-207 a.C.`), L123 (`207 a.C.`), L124 (`220-280 d.C.`), L130 (`c. 304-232 a.C.`), L159 (`1600 a.C.`), L466 (`770-256 a.C.`) → **`a.E.V.`** / **`E.V.`**
- **Added `E.V.` not in English**: L77 (`Mohammed c. 570-632 E.V.`, EN has `Mohammed c. 570-632`), L145 (`1206 - 1294 E.V.`, EN has `1206 – 1294`).
- **Missing `E.V.`**: L463 (`1914CE`, `checked=True`: `1914-1918`, EN has `1914-1918 C.E.`).

### B. Circa Markers (`c.` / `C.` → `ca.`) & Verse Markers (`(V5)` → `(v. 5)`)
- **Circa (`c.` / `C.`)**: Verified on `jw.org/it`, Watchtower publications use **`ca.`** (e.g., *ca. 1020 a.E.V.*, *ca. 2 a.E.V.*). Currently `dictionary_it.csv` mixes `c.`, uppercase `C.`, missing-space `C.563-C.483` (L75) and `C.551-C.479` (L78), and periodless `C 100` (L108) across 24 rows (L35–41, L51, L75–78, L106, L108–112, L114–116, L120–121, L130, L148, L159, L166, L171, L173). Also note L106 (`Herodotus`) hallucinated a second `c.` (`c. 484 - c. 425 a.C.` vs. EN `c. 484–425 B.C.E.`) and lowercased `le storie` (*Le Storie*).
- **Verse markers**: L86 (`king_north`) has `(V5)`, `(V10)`, `(V18, 19)`, `(V20)`, `(V21-24)` (plus English `Seleucus`, `Octavian`); L88 (`king_south`) has `(V11, 12)`, `(V15, 16)`; L92 (`king_north2`) has `(V28)`, `(V29)`, `(V30b)`, `(V31A)`. Standardize to lowercase **`(v. 5)`**, **`(v. 18, 19)`**, **`(v. 30b)`**, **`(v. 31a)`** (or `(vv. 18, 19)`).

### C. JW Italian NWT Book Names & Doctrinal Terms
Verified on `jw.org/it` (*Traduzione del Nuovo Mondo delle Sacre Scritture*):
- **`Rivelazione` vs. `Apocalisse`**: The official JW Italian NWT book title is **`Rivelazione`**, whereas L74 (`john`), L134 (`destruction_babylon`), L139 (`armageddon`), L140 (`millennium`), L141 (`great_crowd`), and L464 (`7times`, `Apocalisse 12: 9`) currently use **`Apocalisse`** (and L139, L141 use `Armageddon` instead of NWT **`Armaghedon`**).
- **L66 (`jehovahs_witnesses`)**: `Gli studenti biblici adottano un nuovo nome: i testimoni di Geova...` → capitalize **`Studenti Biblici`** and **`Testimoni di Geova`**.
- **L90 (`king_south2`)**: `potere mondiale anglo-americano` → **`Potenza mondiale anglo-americana`** (matching L444 & L456 `checked=True`).
- **L95 (`king_north5`)**: `Russia dal 2017 (W20 maggio)` → lowercase **`(w20 maggio)`** (JW Watchtower citation convention).

*(Summary of the 34 rows classified primarily in Section 4: L37, L38, L43, L57, L66, L75, L76, L77, L78, L81, L86, L90, L95, L106, L107, L108, L109, L110, L111, L113, L120, L121, L122, L123, L124, L125, L130, L171, L173, L464, L466, L468, L469, L470.)*

---

## 5. Grammar, Capitalization, Hyphens & Typography (28 primary rows)

| Line | Key | Current `text` | Proposed Fix | Issue |
|---:|---|---|---|---|
| 3 | `pdf_title` | `6000 anni di storia umana visualizzata` | `6.000 anni di storia umana — Una cronologia` | Outdated phrasing (`visualizzata`) + missing subtitle & separator |
| 11 | `to` | `A` | `a` | Uppercase `A` renders mid-span (`1956 A 1897 a.E.V.`) in `python/6000.py` |
| 13 | `moses2` | `Dal 1593 al 1473 a.E.V. - 120 anni` | `Dal 1593 al 1473 a.E.V. – 120 anni` | Hyphen `-` → en-dash `–` |
| 14 | `temple1` | `NISAN 1513 a.E.V. a ZIV 1034 a.E.V.` | `Da nisan 1513 a.E.V. a ziv 1034 a.E.V.` | ALL CAPS `NISAN` / `ZIV`; missing `Da` |
| 15 | `69weeks` | `Gesù battezzato l'autunno 29 E.V.` | `Gesù battezzato nell'autunno del 29 E.V.` | Missing prepositions `nell'... del` |
| 20 | `wilderness` | `Israele nel deserto dal 1513 al 1473 a.E.V. - 40 anni` | `Israele nel deserto dal 1513 al 1473 a.E.V. – 40 anni` | Hyphen `-` → en-dash `–` |
| 21 | `timespan_judges` | `1473-1117 a.E.V. - 356 anni` | `Dal 1473 al 1117 a.E.V. – 356 anni` | Hyphen `-` → en-dash `–` + phrasing |
| 23 | `temple2` | `479 anni fino alla costruzione del tempio - 1 Re 6: 1` | `479 anni fino alla costruzione del tempio – 1 Re 6:1` | Stray space `6: 1` + en-dash `–` |
| 27 | `exile` | `607 a 537 a.E.V. - 70 anni (Geremia 25:11)` | `Dal 607 al 537 a.E.V. – 70 anni (Geremia 25:11)` | Missing `Dal`/`al` + en-dash `–` |
| 32 | `30_year_war` | `Trent'anni di guerra in Europa 1618-1648` | `Guerra dei trent'anni in Europa 1618-1648` | Historical name is *Guerra dei trent'anni* |
| 34 | `caleb` | `Più di 85 anni` | `più di 85 anni` | Capitalized `Più` mid-phrase (cf. EN `more than 85 years`) |
| 49 | `event_1914` | `Fine del tempo delle nazioni (Luca 21:24), il regno di Dio inizia a governare in cielo 1914 E.V.` | `Fine dei tempi delle nazioni (Luca 21:24), il Regno di Dio inizia a governare in cielo nel 1914 E.V.` | Lowercase `regno` → `Regno`; missing `nel` |
| 55 | `tyndale` | `Traduzione della Bibbia inglese di Tyndale 1536` | `Traduzione della Bibbia in inglese di Tyndale 1536` | `Bibbia inglese` → `Bibbia in inglese` |
| 61 | `declaration_independence` | `Dichiarazione di indipendenza di 13 colonie in America 1776` | `Dichiarazione d'indipendenza delle 13 colonie in America 1776` | Missing definite article `delle 13 colonie` |
| 80 | `moses_escape` | `1553 a.E.V. Mosè deve sfuggire all'Egitto - Esodo 2:15, Atti 7:23` | `1553 a.E.V. Mosè deve fuggire dall'Egitto – Esodo 2:15, Atti 7:23` | **`sfuggire all'Egitto`** → `fuggire dall'Egitto` ("flee from Egypt") |
| 96 | `time_of_end` | `Presenza di Cristo, conclusione del sistema delle cose (Matteo 24: 3), negli ultimi giorni (2 Timoteo 3: 1)` | `Presenza di Cristo, conclusione del sistema di cose (Matteo 24:3), gli ultimi giorni (2 Timoteo 3:1)` | Stray spaces `24: 3`, `3: 1`; JW Italian NWT phrase is `sistema di cose` |
| 103 | `Lots_daughters` | `Figlie di lot` | `Figlie di Lot` | Lowercase `lot` → `Lot` |
| 151 | `ur3` | `Ur III Dinastia 𒋀𒀕𒆠` | `Dinastia di Ur III 𒋀𒀕𒆠` | English noun order `Ur III Dinastia` (preserve cuneiform byte-for-byte) |
| 153 | `Al-Khwarizmi` | `Al-Khwarizmi scrive al-jabr (algebra)` | `Al-Khwarizmi scrive Al-Jabr (Algebra)` | Lowercase book title `al-jabr` |
| 161 | `tres_zapotes` | `3 settembre, 32 a.E.V.` | `3 settembre 32 a.E.V.` | Unnecessary English comma before year |
| 163 | `king_south_light_c` | `Re del sud di Daniele 11` | `Re del Sud di Daniele 11` | Lowercase `sud` (inconsistent with L89, L91, L164 `Re del Nord`) |
| 164 | `king_north_light_c` | `Re del Nord da Daniele 11` | `Re del Nord di Daniele 11` | `da Daniele 11` → `di Daniele 11` |
| 268 | `Gad` | `GAD` | `Gad` | ALL CAPS `GAD` |
| 465 | `affliction2` | `Atti 7: 6` | `Atti 7:6` | Stray space `7: 6` |
| 467 | `430years` | `1943 - 1513 a.E.V.` | `1943 – 1513 a.E.V.` | Hyphen `-` → en-dash `–` |
| 528 | `inca_empire_c` | `Impero Inca` | `Impero inca` | Lowercase ethnic adjective (`Impero inca`, matching L525 `Impero bizantino`, L526 `Impero ottomano`) |
| 537 | `revival_le_dynasty_c` | `Sovrani Trịnh, Sovrani Nguyễn` | `Signori Trịnh e signori Nguyễn` | EN `Trịnh lords and Nguyễn lords` → `Signori` |
| 540 | `lombard_c` | `Regno Longobardo` | `Regno longobardo` | Lowercase adjective `longobardo` |

---

## 6. Questions Before Applying Changes

- **IT-1**: Apply all unambiguous fixes in Sections 1–3 & 5 (critical blunders like `Codolo`/`Quantità`/`Canzone`/`orologeria`/`si esibì`/`eseguito`/`ha eseguito`, dropped `Debora, Iael`/`1008`/`nisan`/`4000 a.E.V.`–`oggi`, untranslated English prose, 16 footnote fixes, and Italian grammar/colon spacing/typography)?
- **IT-2**: Standardize all circa markers (`c.`, `C.`, `C.563`, `C 100`) to official JW Italian **`ca.`** (verified on `jw.org/it`) or keep compact **`c.`**? And standardize all uppercase/compact verse markers `(V5)`..`(V31A)` (L86, L88, L92) to **`(v. 5)`**, **`(v. 18, 19)`**, **`(v. 30b)`**, **`(v. 31a)`**?
- **IT-3**: Standardize all inconsistent era markers (`a.C.`, `BC`, `d.C.`, `CE`, `C.E.`, `E.E.`, `E.E`) to JW Italian **`a.E.V.`** / **`E.V.`** (matching `checked=True` L5–L6 and L457–L462), restore dropped **`E.V.`** on `1914CE` (L463, `checked=True`), and remove spurious `E.E.`/`E.V.` from WW1/WW2/Mongol Empire (L30, L31, L145)?
- **IT-4**: Switch **`Apocalisse`** (L74, L134, L139–141, L464) → **`Rivelazione`** and **`Armageddon`** (L139, L141) → **`Armaghedon`** to match the official JW Italian *Traduzione del Nuovo Mondo*, or retain **`Apocalisse`** / **`Armageddon`**? Also, for the Genesis/Cain genealogies (L239–L312, L373–L379), keep clean unaccented Italian NWT spellings (`Iabal`, `Iubal`, `Nafis`, `Pildas`, `Gidlaf`) or add NWT pronunciation accents (`Iabàl`, `Iubàl`, `Nafìs`) matching L183–L189 & L316–L348?
