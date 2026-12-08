# Audit & Proposed Fixes for `db/dictionary_no.csv` (Branch `6.12`)

## Applied Status (2026-12-02, branch `6.12`)

- **Updated rows:** **238** active rows in [dictionary_no.csv](../dictionary_no.csv) updated in column `text` (`row[1]`) only; header row, all 33 `deprecated` rows, and all non-`text` columns (`c != 1`) preserved unchanged. *(Note: `L42`, `L48`, and `L49` already used `f.v.t.`/`e.v.t.`; `L57 69weeks3` `e.Kr.` → `e.v.t.` and `L237 Jacob2` `Jacob/` → `Jakob/` were also standardized alongside the reviewed rows.)*
- **Confirmed conventions applied:**
  - **NO-1:** Applied all fixes in Sections 1, 2, 3A–B, and 5 (restored cuneiform `𒋀` in `L151 ur3`; restored `Debora, Jael` in `L208 Barak`; fixed `Skinke`→`Kam`, `Jobb`→`Job`, `Som en`→`Asa`, `Sørens konge`→`Kongen i sør`, `Sørlig/Nordlig sang`→`Sørlige/Nordlige Song`, `Lachish-bokstaver`→`Lakisj-brevene`, active-voice inversions in `L15`/`L59`/`L82`/`L148`, `Kyros-dekretene kommer tilbake`→`Kyros gir påbud om tilbakevending`, `7 ganger`→`7 tider`, `w20. mai`→`w20.05`; removed `U+200B` ZWSP in `L369 Hivite_fn`; translated remaining English entries).
  - **NO-2:** Standardized all era markers to JW Norwegian **`f.v.t.` / `e.v.t.`**.
  - **NO-3:** Standardized all `c.`/`ca` to **`ca.`**, raw `(v5)`/`(v11, 12)`/`(v28)` to **`(v. 5)`** etc., `great_crowd` to **`En stor skare`**, and Daniel 11 (`king_north*` / `king_south*`) to 2018 NWT **`Kongen i nord` / `Kongen i sør`**.
  - **NO-4:** Standardized all 90 biblical proper names in Section 3C (including `L182 Set`, `L183 Enosj`, `L188 Metusjalah` marked `checked=True`) plus `L237 Jacob2` (`Jakob/`) to JW Norwegian NWT 2018 spellings.
- **Verification:** Passed — 573 lines (1 header + 572 rows), 15 columns per row, LF (`\n`) line endings, 3/3 cuneiform parity (`gilgamesh`, `ur3`, `hammurabi`), `Barak` (`L208`) restored, and 0 residual era/`c.`/verse-marker/ZWSP defects.

## Summary of Findings

Out of **539 active translatable rows** in [dictionary_no.csv](../dictionary_no.csv) (572 data rows total; 33 `deprecated`), only **33 / 539** are marked `checked=True` (`L12 Deluge`, `L181–L183`, `L186–L188`, and `L471–L496` numeric empire/dynasty spans). Across the active rows, **239 active rows** contain defects ranging from a kiss-mark emoji replacing a Sumerian cuneiform sign, dropped names, and catastrophic homonym mistranslations (`Skinke` for `Ham`, `Som en` for `Asa`, `Sørens konge` for `King of the South`, `Sørlig/Nordlig sang` for `Southern/Northern Song`) to active/passive voice inversions, invisible zero-width spaces (`U+200B`), untranslated English entries, German `Sch-` spellings, mixed era/circa markers, and unadapted English biblical proper names.

*(Note: Even 3 of the 33 `checked=True` rows—`L182 Seth`, `L183 Enosh`, `L188 Metusalem`—differ from the 2018 Norwegian New World Translation forms `Set`, `Enosj`, `Metusjalah`.)*

| Issue Category | Flagged Active Rows | Examples |
|---|---:|---|
| **1. Critical factual, cuneiform, dropped-content & homonym bugs** | 7 | `ur3` (L151): **cuneiform `𒋀` corrupted to kiss emoji `💋`**; `Barak` (L208): **dropped `Debora, Jael`**; `Ham` (L315): **`Skinke`** ("pork ham"); `Asa` (L382): **`Som en`** ("As a"); `Job` (L226): **`Jobb`** ("employment"); `Shammah` (L282) & `Shallum` (L420): German `Sch-` spelling (`Schammah`, `Schallum`) |
| **2. Severe Google Translate blunders** | 20 | `king_south1`/`3` (L89, L91): **`Sørens konge`** ("Søren's king"!); `southern-song_c`/`northern-song_c` (L509–510): **`Sørlig sang`/`Nordlig sang`** ("song/singing"!); `69weeks` (L15), `cornelius` (L59), `joseph_sold` (L82), `Teotihuacan` (L148): **active-voice inversions**; `affliction`/`affliction1` (L83, L101): `påvirkning`/`påføring`; `lachish_letters` (L114): `Lachish-bokstaver` ("alphabet letters"); `daniel2_4` (L448): `Kyros-dekretene kommer tilbake`; `7times2` (L29): `7 ganger` ("7 times" multiplication); `king_north5` (L95): `(w20. mai)` ("May 20th"); `Angloamerica2` (L132): bare adjective `Anglo-amerikansk`; `pdf_subject` (L4): truncated date span |
| **3. Untranslated English, footnotes (`*_fn`), foreign & biblical proper names** | 123 | **27** standalone/historical rows (`BCE`/`CE` L5–6, `vandals` L172, `watchtower` L65, `gilead_school` L67, `new_world_translation1`/`2` L68–69, `king_james` L56, `hijrah` L79, `gonghe` L129, `Umayyad_c` L150, `al-azhar` L154, `oxyrhynchus` L504, `The Histories` L106, `lombard_c` L540, etc.); **6** footnote rows (`L369` **2× ZWSP `U+200B`** + stray space; `L366` English `Lydians`; `L355` `Etiopisk`; `L357`/`L359` stray spaces; `L360` `1 Samuel`); **90** biblical names/demonyms in English/traditional form (`Asjer`, `Kusj`, `Ketura`, `Josjia`, `Elisja`, `Mika`, `Esra`, `Ester`, `Rut`, `Girgasjitt`, etc.) |
| **4. Era markers, `c.`/`ca.`, verse markers & JW NWT consistency** | 68 | Mixed `B.C.E.`/`B.C.E`/`C.E.` (L26, L75, L88, L105), `f.v.t.`/`fvt`/`e.v.t.` (L42–43, L48–49), and `f.Kr.`/`e.Kr.` (17 rows missing final period, e.g. `f.Kr` L107, `e.Kr` L73); mixed `c.` / `c.563` / `ca` / `ca.`; raw English `(v5)`/`(v11, 12)`/`(v28)` (L86, L88, L92); `great_crowd` (L141): `folkemengde` vs NWT `skare`; `king_north*`/`king_south*` (L87, L163–164) inconsistency |
| **5. Grammar, capitalization, quotes & typography** | 21 | Lowercase starts (`eksil` L28, `columbus` L60, `declaration_independence` L61, `babel` L100, `østlige Han` L519); ASCII quotes `"..."` (L58, L69, L70, L135); stray spaces in refs (`Åpenbaringen 5: 9`, `20: 4` L140); compound/hyphen errors (`Qing dynastiet` L506, `Tang dynastiet` L524, `Wulfila Bibelen` L534, `Frankenes rike` L174); missing articles/genitives (`Luthers` L54, `Det bysantinske riket` L525) |
| **Total flagged active rows** | **239** | *(300 active rows clean as-is)* |

---

## 1. Critical Factual, Cuneiform, Dropped-Content & Homonym Bugs

| Line | Key | English | Current `text` | Proposed Fix | Issue |
|---:|---|---|---|---|---|
| 151 | `ur3` | Ur III Dynasty 𒋀𒀕𒆠 | `Ur III-dynastiet 💋𒀕𒆠` | `Ur III-dynastiet 𒋀𒀕𒆠` | **Cuneiform corruption:** `𒋀` (`U+122C0`, CUNEIFORM SIGN SHESH) replaced with **kiss-mark emoji `💋`** (`U+1F48B`) |
| 208 | `Barak` | Barak, Deborah, Jael | `Barak` | `Barak, Debora, Jael` | **Dropped `Debora, Jael`** |
| 226 | `Job` | Job | `Jobb` | `Job` | **Homonym blunder:** `Jobb` = "work / employment" in Norwegian |
| 282 | `Shammah` | Shammah | `Schammah` | `Sjamma` | German `Sch-` spelling left in; JW Norwegian NWT (1. Mos 36:13) uses **`Sjamma`** |
| 315 | `Ham` | Ham | `Skinke` | `Kam` | **Homonym blunder:** `Skinke` = "pork ham" (meat); JW Norwegian NWT uses **`Kam`** |
| 382 | `Asa` | Asa | `Som en` | `Asa` | **Homonym blunder:** translated `"As a"` ("like a") instead of King **`Asa`** |
| 420 | `Shallum` | Shallum | `Schallum` | `Sjallum` | German `Sch-` spelling left in; JW Norwegian NWT (2. Kong 15:10) uses **`Sjallum`** |

*(Cuneiform parity check: `L117 gilgamesh` `𒇽𒆥𒄄𒀀𒀝𒂵` and `L152 hammurabi` `𒄩𒄠𒈬𒊏𒁉` match `english` byte-for-byte; only `L151 ur3` is corrupted.)*

---

## 2. Severe Google Translate Blunders

| Line | Key | English | Current `text` | Proposed Fix | Issue |
|---:|---|---|---|---|---|
| 4 | `pdf_subject` | Timeline of human history from 4000 B.C.E. to present | `Tidslinje for menneskeheten` | `Tidslinje for menneskehetens historie fra 4000 f.v.t. til i dag` | **Truncated:** dropped date span `from 4000 B.C.E. to present` |
| 15 | `69weeks` | Jesus baptized autumn 29 C.E. | `Jesus døpte høsten 29 e.v.t.` | `Jesus ble døpt høsten 29 e.v.t.` *(or `Jesus døpt ...`)* | **Active-voice inversion:** reads "Jesus baptized [someone]" instead of passive |
| 25 | `jesus_service` | 3.5 years of Jesus’ service, executed Nisan 14, 33 C.E. | `3,5 års tjeneste for Jesus, henrettet 14. nisan, 33 e.v.t.` | `3,5 år med Jesu tjeneste, henrettet 14. nisan 33 e.v.t.` | `tjeneste for Jesus` = "service to/for Jesus" instead of `Jesu tjeneste`; stray comma after `nisan` |
| 29 | `7times2` | 7 times – 2520 years to the Messianic Kingdom 1914 C.E. (Daniel 4:23) | `7 ganger – 2520 år til det messianske riket 1914 C.E. (Daniel 4:23)` | `7 tider – 2520 år til det messianske riket 1914 e.v.t. (Daniel 4:23)` | **`7 ganger`** = multiplication/occurrences ("7 times") instead of **`7 tider`** (Dan 4:23); untranslated `C.E.` |
| 32 | `30_year_war` | Thirty Years’ War in Europe 1618-1648 | `Tretti års krig i Europa 1618-1648` | `Trettiårskrigen i Europa 1618–1648` | Split compound (`Tretti års krig` = "a 30-year war") instead of proper name **`Trettiårskrigen`** |
| 58 | `ransom` | Middle of week “sacrifice to cease” Daniel 9:27 | `midten av uken "offer for å opphøre" Daniel 9:27` | `Midten av uken: «slaktoffer og offergave skal opphøre» (Daniel 9:27)` | Garbled `"offer for å opphøre"` ("sacrifice in order to cease"), lowercase start, ASCII quotes (NWT Dan 9:27: `halvveis i uken skal han få slaktoffer og offergave til å opphøre`) |
| 59 | `cornelius` | Cornelius baptized at the end of 70 weeks (Daniel 9:24) in 36 C.E. | `Cornelius døpte etter 70 uker (Daniel 9:24) i år 36 e.v.t.` | `Kornelius ble døpt ved slutten av de 70 ukene (Daniel 9:24) i 36 e.v.t.` | **Active-voice inversion:** reads "Cornelius baptized [others]"; JW NWT uses **`Kornelius`** |
| 82 | `joseph_sold` | Joseph sold as a slave at the age of 17 – Gen 37:2 | `Josef solgte som slave i en alder av 17 – 1 Mos 37:2` | `Josef ble solgt som slave i en alder av 17 år – 1. Mos 37:2` *(or `Josef solgt ...`)* | **Active-voice inversion:** reads "Joseph sold [someone] as a slave"; missing `år` |
| 83 | `affliction` | 400-year affliction (Acts 7:6) – Ishmael 1913 B.C.E. | `400 år påvirkning (Apg 7:6) – Ismael 1913 f.Kr.` | `400 års trelldom (Apg 7:6) – Ismael 1913 f.v.t.` *(or `400 års lidelse` / `plage`)* | **`påvirkning`** = "influence / impact"! |
| 89 | `king_south1` | King of the South | `Sørens konge` | `Kongen i sør` *(or `Sydens konge` — see Q3)* | **`Sørens konge`** = **"Søren's king"** (Søren is a Norwegian male first name!) |
| 91 | `king_south3` | King of the South | `Sørens konge` | `Kongen i sør` *(or `Sydens konge` — see Q3)* | Same **`Sørens konge`** blunder as L89 |
| 95 | `king_north5` | Russia since 2017 (w20 May) | `Russland siden 2017 (w20. mai)` | `Russland siden 2017 (w20.05)` *(or `(w20 mai)`)* | Period after `20` turns Watchtower citation into **"May 20th"** (`20. mai`) |
| 101 | `affliction1` | 400-year affliction | `400 års påføring` | `400 års trelldom` *(or `400 års lidelse`)* | **`påføring`** = "inflicting/applying [something]" (vestige of old key `infliction1`) |
| 114 | `lachish_letters` | Lachish letters c. 590 B.C.E. | `Lachish-bokstaver c. 590 f.Kr.` | `Lakisj-brevene ca. 590 f.v.t.` | **`bokstaver`** = alphabet characters instead of **`brevene`** (correspondence); JW NWT spelling is **`Lakisj`**; `c.` → `ca.` |
| 132 | `Angloamerica2` | The Anglo-American World Power is symbolized by the feet of iron mixed with clay in the prophecy in Daniel 2:33, 41-43 | `Anglo-amerikansk er symbolisert ved føttene av jern blandet med leire i profetien i Daniel 2:33, 41-43` | `Den britisk-amerikanske verdensmakt er symbolisert ved føttene av jern blandet med leire i profetien i Daniel 2:33, 41-43` | **Dropped "World Power"**: bare adjective `Anglo-amerikansk`; `jw.org/no` uses **`Den britisk-amerikanske verdensmakt`** |
| 137 | `sheep_goat` | Earth’s inhabitants are judged, separating sheep and goats (Matthew 25:31-33) | `Jordens innbyggere vil bli dømt og skille sauer og geiter (Matteus 25:31-33)` | `Jordens innbyggere blir dømt, og sauene skilles fra geitene (Matteus 25:31-33)` | Broken syntax (`vil bli dømt og skille` makes the inhabitants do the separating) |
| 148 | `Teotihuacan` | Largest city in the Americas, pyramids built c. 200 C.E. | `Største by i Amerika, pyramider bygger ca. 200 e.Kr.` | `Største by i Amerika, pyramider bygd ca. 200 e.v.t.` | **Active-voice inversion:** `pyramider bygger` = "pyramids are building" |
| 448 | `daniel2_4` | Cyrus decrees return | `Kyros-dekretene kommer tilbake` | `Kyros gir påbud om tilbakevending` *(or `Kyros utsteder dekret om hjemkomst`)* | **Garbled:** read `decrees` as plural noun and `return` as "come back" ("The Cyrus decrees come back"!) |
| 509 | `southern-song_c` | Southern Song | `Sørlig sang` | `Sørlige Song` | **Homonym blunder:** Song dynasty translated as `sang` ("song/singing") |
| 510 | `northern-song_c` | Northern Song | `Nordlig sang` | `Nordlige Song` | **Homonym blunder:** Song dynasty translated as `sang` ("song/singing") |

---

## 3. Untranslated English, Footnotes (`*_fn`), Foreign & Biblical Proper Names

### A. Standalone Entries & Historical Figures (27 rows)

| Line | Key | English | Current `text` | Proposed Fix | Issue |
|---:|---|---|---|---|---|
| 5 | `BCE` | B.C.E. | `B.C.E.` | `f.v.t.` *(or `fvt.` / `f.Kr.` — see Q2)* | Untranslated English |
| 6 | `CE` | C.E. | `C.E.` | `e.v.t.` *(or `evt.` / `e.Kr.` — see Q2)* | Untranslated English |
| 53 | `erasmus` | Greek text of Christian Greek Scriptures published by Desiderius Erasmus of Rotterdam 1516 | `Gresk tekst til kristne greske skrifter utgitt av Desiderius Erasmus fra Rotterdam 1516` | `Gresk tekst til De kristne greske skrifter utgitt av Desiderius Erasmus fra Rotterdam 1516` | Official JW Norwegian title is `De kristne greske skrifter` (or `Erasmus av Rotterdam`) |
| 56 | `king_james` | King James Bible 1611 | `King James Bible 1611` | `King James-bibelen 1611` | Untranslated `Bible` |
| 65 | `watchtower` | First issue of “Zion’s Watch Tower and Herald of Christ’s Presence” published in 1879 | `Den første utgaven av «Zions Watch Tower and Herald of Christ’s Presence» ble utgitt i 1879` | `Den første utgaven av «Sions Vakttårn og forkynner av Kristi nærvær» ble utgitt i 1879` | English magazine title left untranslated (verified on `jw.org/no`) |
| 67 | `gilead_school` | Watchtower Bible School of Gilead begins on Monday, February 1, 1943 | `Watchtower Bible School of Gilead begynte mandag 1. februar 1943` | `Vakttårnets bibelskole Gilead begynte mandag 1. februar 1943` | Untranslated English school name (verified on `jw.org/no`) |
| 68 | `new_world_translation1` | “New World Translation of the Holy Scriptures” released in Manchester, England on June 18, 1960, reintroduces the name Jehovah in many parts of the Bible | `«New World Translation of the Holy Scriptures» utgitt i Manchester, England 18. juni 1960, gjeninnfører navnet Jehova i mange deler av Bibelen` | `«Ny verden-oversettelsen av De hellige skrifter» utgitt i Manchester i England 18. juni 1960, gjeninnfører navnet Jehova i mange deler av Bibelen` | Untranslated English title (note: if referring specifically to the 1960 English edition, parenthetical `(New World Translation...)` or Norwegian title) |
| 69 | `new_world_translation2` | Revised “New World Translation of the Holy Scriptures” released at annual meeting 2013, optimized to be used digitally and online | `Revidert "New World Translation of the Holy Scriptures" utgitt på årsmøtet 2013, optimalisert for bruk digitalt og online` | `Revidert «Ny verden-oversettelsen av De hellige skrifter» utgitt på årsmøtet 2013, optimalisert for digital og nettbasert bruk` | Untranslated English title + ASCII quotes + Anglicism `online` |
| 73 | `leningrad_codex` | Leningrad Codex written in Cairo 1008 C.E. | `Leningrad Codex skrevet i Kairo 1008 e.Kr` | `Leningrad-kodeksen skrevet i Kairo 1008 e.v.t.` | English `Leningrad Codex` + missing period on `e.Kr` |
| 74 | `john` | John writes “Revelation” while exiled on Patmos 96-98 C.E. | `Johannes skriver «åpenbaring» mens han var i eksil på Patmos 96–98 e.v.t.` | `Johannes skriver «Åpenbaringen» mens han er i eksil på Patmos 96–98 e.v.t.` | Lowercase `«åpenbaring»` (missing `-en` for book name `Åpenbaringen`) + mixed present/past tense |
| 79 | `hijrah` | Hijrah – Journey from Mecca to Medina, July 16, 622 | `Hijrah - Reise Mekka til Medina 16. juli 622` | `Hijra – reisen fra Mekka til Medina 16. juli 622` | English `Hijrah` → Norwegian `Hijra` (or `Hidsjra`); missing prepositions |
| 86 | `king_north` | Seleucus I Nicator (v5) Syria to Antiochus III (v10) and Seleucus IV (v18, 19) down to Octavian (v20) and Tiberius (v21-24) | `Seleucus I Nicator (v5) Syria til Antiochus III (v10) og Seleucus IV (v18, 19) ned til Octavian (v20) og Tiberius (v21-24)` | `Selevkos I Nikator (v. 5), Syria, til Antiokos III (v. 10) og Selevkos IV (v. 18, 19), videre til Oktavian (v. 20) og Tiberius (v. 21-24)` | Latin/English forms (`Seleucus`, `Antiochus`, `Octavian`) vs `jw.org/no` (`Selevkos`, `Antiokos`, `Oktavian`); raw `(v5)` etc. |
| 106 | `Herodotus` | Herodotus c. 484–425 B.C.E., writes The Histories | `Herodot c. 484 – ca. 425 f.Kr., skriver The Histories` | `Herodot ca. 484 – ca. 425 f.v.t., skriver Historier` | Mixed `c.`/`ca.`; untranslated `The Histories` |
| 115 | `lachish_reliefs` | Lachish reliefs c. 681 B.C.E. | `Lachish-relieffer c. 681 f.Kr.` | `Lakisj-relieffene ca. 681 f.v.t.` | JW NWT spelling **`Lakisj`** + `c.` → `ca.` |
| 116 | `mesha_stele` | Mesha Stele (Moabite stone) c. 840 B.C.E. | `Mesha Stele (moabittisk stein) ca. 840 f.Kr.` | `Mesja-stelen (moabittisk stein) ca. 840 f.v.t.` | English `Mesha Stele` → `Mesja-stelen` (NWT uses `Mesja`) |
| 118 | `epic_gilgamesh` | Epic of Gilgamesh (Sîn-lēqi-unninni) | `Epos av Gilgamesh (Sîn-lēqi-unninni)` | `Gilgamesj-eposet (Sîn-lēqi-unninni)` | Literal `Epos av Gilgamesh` → standard Norwegian `Gilgamesj-eposet` (or `Gilgamesh-eposet`) |
| 129 | `gonghe` | Gonghe Regency 841-828 B.C.E. | `Gonghe Regency 841-828 f.Kr` | `Gonghe-regentskapet 841–828 f.v.t.` | Untranslated `Regency` + missing period `f.Kr` |
| 135 | `peace_security` | “Peace and security!” (1 Thessalonians 5:3, this is one possibility, QfR 26/2, 25/11) | `"Fred og sikkerhet!" (1 Tessaloniker 5:3, dette er én mulighet, QfR 26/2, 25/11)` | `«Fred og sikkerhet!» (1. Tessaloniker 5:3, dette er én mulighet, Sfl 26/2, 25/11)` | ASCII quotes; missing ordinal period `1.`; untranslated `QfR` (`Sfl` = *Spørsmål fra leserne* — verify preference) |
| 149 | `Dionysius_Exiguus` | Dionysius Exiguus, inventor of Anno Domini | `Dionysius Exiguus, oppfinneren av Anno Domini` | `Dionysius Exiguus, opphavsmannen til Anno Domini` | `oppfinneren` ("inventor" of a device) → `opphavsmannen` / `innføreren` |
| 150 | `Umayyad_c` | Umayyad | `Umayyad` | `Umayyadene` *(or `Umayyad-kalifatet`)* | Untranslated bare stem |
| 154 | `al-azhar` | Al-Azhar University established in Cairo | `Al-Azhar University er etablert i Kairo` | `Al-Azhar-universitetet grunnlegges i Kairo` | Untranslated `University` + awkward `er etablert` |
| 171 | `aleppo_codex` | Aleppo Codex c. 920 | `Aleppo Codex c. 920` | `Aleppo-kodeksen ca. 920` | English `Codex` + `c.` |
| 172 | `vandals` | Kingdom of the Vandals and Alans 435 – 534 | `Kingdom of the Vandals and Alans 435 – 534` | `Vandalenes og alanernes rike 435 – 534` | **Completely untranslated English!** |
| 504 | `oxyrhynchus` | Oxyrhynchus Papyri | `Oxyrhynchus Papyri` | `Oxyrhynchus-papyriene` *(or `Oxyrhynchus-papyrusene`)* | Untranslated `Papyri` |
| 512 | `Copernicus` | Nicolaus Copernicus | `Nicolaus Copernicus` | `Nikolaus Kopernikus` *(or keep Latin `Nicolaus Copernicus`)* | Standard Norwegian spelling uses `K` (compare `Galileo Galilei` kept in L513) |
| 538 | `seljuk_empire_c` | Seljuk Empire | `Seljuks imperium` | `Seldsjukkriket` | `Seljuks imperium` treats dynasty as a single person; standard Norwegian is **`Seldsjukkriket`** |
| 540 | `lombard_c` | Lombard Kingdom | `Lombardriket` | `Langobardriket` | Standard Norwegian historical name is **`Langobardriket`** |

*(Note: `L71 codex_sinaiticus` `Codex Sinaiticus skrevet`, `L72 codex_vaticanus` `Codex Vaticanus skrevet`, and `L166 argenteus` `Codex Argenteus c. 505` use the standard Latin scholarly names accepted in Norwegian, though `Codex Argenteus` needs `c.` → `ca.` in Section 4.)*

### B. Footnotes Cluster (`*_fn`, L349–L369 — 6 flagged rows)

Most footnotes already have valid Norwegian Bible book names, but 6 rows have defects (including **two invisible ZWSP characters** in L369!):

| Line | Key | Current `text` | Proposed Fix | Issues |
|---:|---|---|---|---|
| 355 | `Cush_fn` | `7) Etiopisk [kusjitt]: 2. Kongebok 19:9` | `7) Etiopiere [kusjitter]: 2. Kongebok 19:9` | Singular adjective `Etiopisk` ("Ethiopian") instead of plural noun `Etiopiere [kusjitter]` |
| 357 | `Moab_fn` | `9) Moabitter: 5. Mosebok 23: 3, 4` | `9) Moabitter: 5. Mosebok 23:3, 4` | Stray space in `23: 3, 4` |
| 359 | `Midian_fn` | `11) Midjanittene: 4. Mosebok 31: 2, 3` | `11) Midjanittene: 4. Mosebok 31:2, 3` | Stray space in `31: 2, 3` |
| 360 | `Amalek_fn` | `12) Amalekittene: 1 Samuel 15:2` | `12) Amalekittene: 1. Samuelsbok 15:2` | Missing ordinal period and `-sbok` (`1 Samuel` vs `2. Kongebok`, `1. Krønikebok`) |
| 366 | `Lud_fn` | `17) Lydians: 1. Krønikebok 1:17` | `17) Lydiere: 1. Krønikebok 1:17` | **Untranslated English `Lydians`** |
| 369 | `Hivite_fn` | `20) Hivitter [Gibeon]: Josva 9: \u200b\u200b3, 7` | `20) Hivitter [Gibeon]: Josva 9:3, 7` | **2 invisible ZWSP (`\u200b`)** + stray space after `:` (`Gibeon` is verified JW NWT) |

*(Optional style cleanup across L349–L369: unify mixed indefinite/definite plural demonyms, e.g., `Kanaaneerne`, `Elamittene`, `Filisterne`, `Edomittene`, `Midjanittene`, `Amalekittene`, `Sidonerne`, `Jebusittene`, `Amorittene` vs. indefinite `Egyptere`, `Arameere`, `Assyrere`, `Etiopiere`, `Moabitter`, `Ammonitter`, `Temanitter`, `Hettitter`, `Lydiere`, `Ismaelitter`, `Hivitter`.)*

### C. Biblical Proper Names & Demonyms (90 rows across L182–L434)

Verified against `jw.org/no` (*Ny verden-oversettelsen* 2018 & *Innsikt i De hellige skrifter*), **90 biblical name/demonym rows** still use English (`sh`, `c`, `-h`, `-ite`) or older traditional spellings (`Elias`, `Jonas`, `Malakias`, `Metusalem`) instead of JW Norwegian NWT forms:

| Group | Lines | Current `text` → JW Norwegian NWT (2018) | Count |
|---|---|---|---:|
| **Antediluvian & Post-Flood Patriarchs** (`L182–L198`) | 182, 183, 184, 185, 188, 189, 191, 192, 193, 198 | `Seth`→`Set` *(checked)*, `Enosh`→`Enosj` *(checked)*, `Kenan`→`Kenan (Kainan)`, `Mahalalel`→`Mahalalel (Mahalaleel)`, `Metusalem`→`Metusjalah` *(checked)*, `Lamech`→`Lamek`, `Shem`→`Sem`, `Arpachshad`→`Arpaksjad`, `Shelah`→`Sjelah`, `Nahor`→`Nakor` | 10 |
| **Judges, Leaders & Post-Exilic Books** (`L202–L232`) | 202, 205, 207, 221, 222, 223, 225, 228, 229, 232 | `Jacob`→`Jakob`, `Othniel`→`Otniel`, `Shamgar`→`Sjamgar`, `Malakias`→`Malaki`, `Ruth`→`Rut`, `Ezra`→`Esra`, `Esther`→`Ester`, `Joshua`→`Josva`, `Caleb`→`Kaleb`, `Claudius`→`Klaudius` | 10 |
| **Jacob/Esau/Ishmael/Keturah Genealogies** (`L239–L312`) | 239, 242, 243, 249, 250, 251, 252, 259, 269, 271, 272, 275, 276, 277, 278, 280, 281, 283, 288, 289, 290, 291, 293, 294, 296, 298, 300, 304, 305, 306, 308, 312 | `Sarah`→`Sara`, `Reumah`→`Re’uma`, `Milcah`→`Milka`, `Leah`→`Lea`, `Rachel`→`Rakel`, `Bilhah`→`Bilha`, `Zilpah`→`Silpa`, `Dinah`→`Dina`, `Asher`→`Asjer`, `Chesed, Hazo,`→`Kesed, Haso,`, `Pildash, Jidlaph`→`Pildasj, Jidlaf`, `Tahash`→`Tahasj`, `Maacah`→`Maaka`, `Mahalath/`→`Mahalat/`, `Basemath`→`Basmat`, `Nahath`→`Nahat`, `Zerah`→`Serah`, `Mizzah`→`Missa`, `Zepho`→`Sefo`, `Kenaz`→`Kenas`, `Korah`→`Kora`, `Korah, Gatam`→`Kora, Gatam`, `Oholibamah`→`Oholibama`, `Jeush`→`Je’usj`, `Nebaioth`→`Nebajot`, `Mishma`→`Misjma`, `Dumah, Massa`→`Duma, Massa`, `Naphish`→`Nafisj`, `Kedemah`→`Kedma`, `Keturah`→`Ketura`, `Jokshan`→`Joksjan`, `Shuah`→`Sjuah` | 32 |
| **Table of Nations & Canaanite Demonyms** (`L318–L365`) | 318, 321, 322, 323, 325, 326, 328, 330, 331, 333, 339, 340, 343, 344, 346, 347, 365 | `Heth`→`Het`, `Girgashite`→`Girgasjitt`, `Hivite`→`Hivitt`, `Arkite`→`Arkitt`, `Arvadite`→`Arvaditt`, `Zemarit`→`Semaritt`, `Cush`→`Kusj`, `Mizraim`→`Misrajim`, `Casluh`→`Kasluh`, `Assur`→`Assjur`, `Sheleph`→`Sjelef`, `Hazarmaveth`→`Hasarmavet`, `Uzal`→`Usal`, `Diklah, Obal`→`Dikla, Obal`, `Sheba, Ofir`→`Sjeba, Ofir` *(or `Saba, Ofir`)*, `Havilah`→`Havila`, `Judith?`→`Judit?` | 17 |
| **Cain's Line** (`L374–L379`) | 374, 377, 379 | `Methushael`→`Metusjael`, `Zillah`→`Silla` *(or `Sillah`)*, `Naamah`→`Naama` | 3 |
| **Kings & Prophets** (`L381–L431`) | 381, 386, 393, 394, 400, 401, 402, 404, 405, 406, 409, 414, 415, 418, 422, 424, 427, 431 | `Abijah (Abijam)`→`Abia (Abiam)`, `Dronning Athalia`→`Dronning Atalja`, `Elah`→`Ela`, `Zimri`→`Simri`, `Jeoahaz`→`Joahas`, `Jeoahaz og Joash`→`Joahas og Joasj`, `Joash (alene)`→`Joasj (alene)`, `Elias`→`Elia`, `Elisha`→`Elisja`, `Jonas`→`Jona`, `Jotham`→`Jotam`, `Josiah`→`Josjia`, `Joahaz`→`Joahas`, `Sidkiah`→`Sidkia`, `Pekahiah`→`Pekahja`, `Hoshea`→`Hosjea`, `Micah`→`Mika`, `Habakuk`→`Habakkuk` | 18 |

*(Note: `L190 Noah`, `L204/L227 Moses`, `L206 Ehud`, `L209–L211 Gideon/Tola/Jair`, `L213–L219`, `L240–L241 Hagar/Haran`, `L244 Lot`, `L245 Ben-ammi (Ammon)`, `L248 Laban`, `L254–L255 Simeon/Levi`, `L260–L262`, `L265–L268`, `L270`, `L273–L274`, `L284`, `L286–L287`, `L292`, `L295`, `L297`, `L299`, `L301–L303`, `L307`, `L309–L311`, `L313`, `L317`, `L319–L320`, `L324`, `L327`, `L329`, `L334–L338`, `L341–L342`, `L345`, `L348`, `L370–L373`, `L375–L376`, `L390–L391`, `L395–L399`, `L403`, `L407–L408`, `L410–L413`, `L416–L417`, `L421`, `L423`, `L425–L426`, `L428–L430`, `L432–L434` already match Norwegian NWT! Notice also `L400–L401` `Jeoahaz` reflects the old misspelled English key `Jeoahaz` before the 6.12 rename.)*

---

## 4. Era Markers, `c.` / `ca.`, Verse Markers & JW Norwegian NWT Consistency (68 rows)

### A. Era Markers (`f.v.t.` / `e.v.t.` vs. `fvt.` / `evt.` vs. `f.Kr.` / `e.Kr.`)
Verified on `jw.org/no`, Jehovas vitner use **`f.v.t.` / `e.v.t.`** (and in the 2018 revised NWT / recent articles, compact **`fvt.` / `evt.`**) for *før/etter vår tidsregning*. Currently `db/dictionary_no.csv` mixes **five** systems across 62 era-marked rows in this section (plus L5–6, L26, L29, L73, L83, L88, L106, L114–116, L129, L148 already counted in Sections 2–3):
- **Untranslated English `B.C.E.` / `B.C.E` / `C.E.`**: `L26` (`2 B.C.E.`), `L75` (`B.C.E` missing period), `L88` (`31 B.C.E.`), `L105` (`196 B.C.E.`) — plus `L5–L6` and `L29`.
- **JW `f.v.t.` / `e.v.t.` / `fvt`**: `L42` (`f.v.t.`), `L43` (`fvt` missing periods), `L48` (`e.v.t.`), `L49` (`e.v.t.`) — plus `L15`, `L25`, `L59`, `L74`.
- **Secular `f.Kr.` / `e.Kr.` with period**: `L13`, `L14`, `L20`, `L21`, `L27`, `L30` *(added `e.Kr.` not in English)*, `L31` *(added `e.Kr.` not in English)*, `L35`, `L36`, `L37`, `L38`, `L39`, `L40`, `L41`, `L44`, `L45`, `L46`, `L47`, `L76`, `L77` *(added `e.Kr.`)*, `L78`, `L80`, `L81`, `L85`, `L108`, `L112`, `L130`, `L158`, `L159`, `L161`, `L162`, `L457–L463`.
- **Broken `f.Kr` / `e.Kr` missing final period (16 rows here + L73, L129)**: `L107` (`f.Kr`), `L109` (`f.Kr`), `L110` (`f.Kr`), `L111` (`f.Kr`), `L113` (`f.Kr`), `L120` (`f.Kr`), `L121` (`f.Kr`), `L122` (`f.Kr`), `L123` (`e.Kr`), `L124` (`e.Kr`), `L125` (`e.Kr`), `L466` (`f.Kr`), `L468` (`e.Kr`), `L469` (`e.Kr`), `L470` (`e.Kr`). *(Plus `L467` `1943 – 1513 f.Kr.` for unification if switching to `f.v.t.`/`fvt.`.)*

### B. Circa (`c.` → `ca.`) & Verse Markers (`(v5)` → `(v. 5)`)
- **Circa mixing**: 22 rows still use English `c.` (L37, L38, L75 `c.563-c.483` without spaces, L76, L77, L106, L109, L110, L111, L112, L114, L115, L120, L121, L159, L166, L171, L173) or periodless `ca` (`L108 Ptolemaios ca 100 - ca. 170 e.Kr.`). Standard Norwegian is **`ca.`** (with period and trailing space).
- **Raw English verse markers** in `L86`, `L88`, and `L92`: `(v5)`, `(v10)`, `(v18, 19)`, `(v20)`, `(v21-24)`, `(v11, 12)`, `(v15, 16)`, `(v28)`, `(v29)`, `(v30b)`, `(v31a)` → standardize to **`(v. 5)`** or **`(vers 5)`**.

### C. JW Norwegian NWT Terminology Consistency
- **L141 `great_crowd`**: `En stor folkemengde overlever Harmageddon (Åpenbaringen 7:9, 14; Salme 37:9-11)` → JW Norwegian NWT Åpenbaringen 7:9 uses **`En stor skare`** (not secular `folkemengde`).
- **L87 `king_north1`, L163 `king_south_light_c`, L164 `king_north_light_c`**: Currently split between `Nordens konge` (1996 NWT: L87, L164) and `Kongen av Sør` (L163 — anglicism for `of the South`). Official 2018 Norwegian NWT uses **`Kongen i nord` / `Kongen i sør`** (1996 NWT: **`Nordens konge` / `Sydens konge`**).

---

## 5. Grammar, Capitalization, Quotes & Typography (21 rows)

| Line | Key | Current `text` | Proposed Fix | Issue |
|---:|---|---|---|---|
| 3 | `pdf_title` | `6000 år menneskelig historie visualisert` | `6 000 år med menneskelig historie — En tidslinje` | Outdated wording (`visualisert`), missing `med`, `6000` → `6 000` |
| 28 | `exile2` | `eksil` | `Eksil` | Lowercase start (`Exile`) |
| 51 | `vulgate` | `... (latinsk oversettelse av bibelen) ca. 405 e.Kr.` | `... (latinsk oversettelse av Bibelen) ca. 405 e.v.t.` | Lowercase `bibelen` → `Bibelen` |
| 54 | `luther` | `Luther bibeloversettelse i september 1522` | `Luthers bibeloversettelse i september 1522` | Missing genitive `-s` (`Luthers`) |
| 60 | `columbus` | `slutten av den før-columbianske perioden i Amerika 1492` | `Slutten av den førkolumbiske perioden i Amerika 1492` | Lowercase start + nonstandard `før-columbianske` |
| 61 | `declaration_independence` | `uavhengighetserklæring av 13 kolonier i Amerika 1776` | `Uavhengighetserklæringen for de 13 koloniene i Amerika 1776` | Lowercase start + preposition `av` → `for de` |
| 70 | `cold_war` | `Geopolitisk situasjon merket "Kald krig" 1945-1991` | `Geopolitisk situasjon merket «Kald krig» 1945-1991` | ASCII quotes `"..."` → Norwegian `«...»` |
| 90 | `king_south2` | `Britisk imperium 1870, anglo-amerikansk verdensmakt siden 1914` | `Det britiske imperiet 1870, den britisk-amerikanske verdensmakt siden 1914` | Missing definite articles + align with `jw.org/no` |
| 100 | `babel` | `Babels tårn bygget` | `Babels tårn bygd` | `bygget` → standard Bokmål participle `bygd` (matching `gjenoppbygd` L46–47, `bygd` L148) |
| 136 | `gog_of_magog` | `Angrep av Gog av Magog (Esekiel 38:1, 2, 9-12, 18-23)` | `Angrep fra Gog av Magog (Esekiel 38:1, 2, 9-12, 18-23)` | Repeated `av` (`av Gog av Magog`) → `fra Gog av Magog` |
| 139 | `armageddon` | `Slaget ved Harmageddon (Åpenbaringen 16:14, 16; Jesaja 13:9; 2 Peter 3:12)` | `Slaget ved Harmageddon (Åpenbaringen 16:14, 16; Jesaja 13:9; 2. Peter 3:12)` | Missing ordinal period `2. Peter` (consistent with `1. Mosebok`, `2. Kongebok`, `1. Krønikebok`) |
| 140 | `millennium` | `Guds rike begynner sitt 1000-årige styre (Åpenbaringen 5: 9, 10; 20: 4, 6)` | `Guds rike begynner sitt 1000-årige styre (Åpenbaringen 5:9, 10; 20:4, 6)` | Stray spaces after colons `5: 9` and `20: 4` |
| 144 | `holy_roman_empire_c` | `Det hellige romerske rike - kjent som det hellige romerske rike av den tyske nasjonen etter 1512` | `Det tysk-romerske rike – kjent som Det hellige romerske rike av den tyske nasjon etter 1512` | Lowercase `det`, `nasjonen` → `nasjon`, ASCII `-` → `–` |
| 173 | `francia` | `c. 481/509 – 843, merovinger til 751, deretter karolingisk` | `ca. 481/509 – 843, merovingerne til 751, deretter karolingerne` | Singular noun `merovinger` + adjective `karolingisk` mismatch; `c.` → `ca.` |
| 174 | `francia_c` | `Frankenes rike` | `Frankernes rike` | Typo: missing `r` (`Frankenes` → `Frankernes`) |
| 506 | `qing-dynasty_c` | `Qing dynastiet` | `Qing-dynastiet` | Missing hyphen (inconsistent with `Ming-dynastiet`, `Shang-dynastiet`) |
| 519 | `eastern-han_c` | `østlige Han` | `Østlige Han` | Lowercase `ø` (inconsistent with `Vestlige Han`, `Vestlige Zhou`, `Østlige Zhou`) |
| 524 | `tang-dynasty2_c` | `Tang dynastiet` | `Tang-dynastiet` | Missing hyphen |
| 525 | `byzantine_empire_c` | `Bysantinske riket` | `Det bysantinske riket` | Missing definite article `Det` (compare L526 `Det osmanske riket`) |
| 531 | `Abbasid_c` | `Abbasid kalifat` | `Abbaside-kalifatet` | Missing hyphen and definite suffix (compare L532 `Mamluk-sultanatet`) |
| 534 | `wulfila` | `Wulfila Bibelen` | `Wulfila-bibelen` *(or `Wulfilas bibel`)* | Split compound + uppercase `Bibelen` |

*(Minor note: `L162` uses compact `1Mo 45:11; 47:9` and `L23`, `L41`, `L135`, `L138` omit the ordinal period in `1 Kongebok`, `2 Timoteus`, `1 Tessaloniker`, `1 Korinter` — harmless in tight boxes, or unify to `1. Mos`, `1. Kongebok`, etc. if space allows.)*

---

## Questions Before Applying Changes

1. **NO-1:** Apply all unambiguous fixes in Sections 1, 2, 3A–B, and 5 (restoring cuneiform `𒋀` in `ur3` L151, restoring `Debora, Jael` in `Barak` L208, fixing `Skinke`→`Kam`, `Jobb`→`Job`, `Som en`→`Asa`, `Sørens konge`→`Kongen i sør`/`Sydens konge`, `Sørlig/Nordlig sang`→`Sørlige/Nordlige Song`, `Lachish-bokstaver`→`Lakisj-brevene`, active-voice inversions in L15/L59/L82/L148, `Kyros-dekretene kommer tilbake`→`Kyros gir påbud om tilbakevending`, `7 ganger`→`7 tider`, `w20. mai`→`w20.05` or `w20 mai`, removing `U+200B` ZWSP in L369, and translating remaining English entries)?
2. **NO-2:** **Era markers (`B.C.E.`/`C.E.`):** Currently the file mixes untranslated `B.C.E.`/`C.E.` (7 rows incl. L5–L6), JW `f.v.t.`/`e.v.t.` (7 rows) + `fvt` (L43), and secular `f.Kr.`/`e.Kr.` (65 rows, 17 missing the final period). Should all era markers be standardized to JW Norwegian **`f.v.t.` / `e.v.t.`** (or 2018 NWT compact **`fvt.` / `evt.`**) or to traditional **`f.Kr.` / `e.Kr.`**?
3. **NO-3:** **Circa, verse markers & Daniel 11 title:** Standardize all `c.`/`ca` to **`ca.`** and raw `(v5)`/`(v11, 12)`/`(v28)` to **`(v. 5)`** (or **`(vers 5)`**); and for Daniel 11 (`king_north*` / `king_south*` L87, L89, L91, L163–L164), standardize to 2018 NWT **`Kongen i nord` / `Kongen i sør`** or 1996 NWT **`Nordens konge` / `Sydens konge`**?
4. **NO-4:** **Biblical proper names & NWT 2018 orthography:** Standardize the 90 English/traditional biblical names in Section 3C (plus `L182 Seth`, `L183 Enosh`, `L188 Metusalem` currently marked `checked=True`) to JW Norwegian NWT 2018 spellings (e.g., `Set`, `Enosj`, `Metusjalah`, `Lamek`, `Sem`, `Arpaksjad`, `Jakob`, `Esra`, `Ester`, `Rut`, `Sara`, `Rakel`, `Kusj`, `Elia`, `Elisja`, `Jona`, `Mika`, `Habakkuk`)?
