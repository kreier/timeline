# Audit & Proposed Fixes for `db/dictionary_fi.csv` (Branch `6.12`)

## Applied Status (2026-12-02, branch `6.12`)

- **Updated rows**: **136** active rows in [dictionary_fi.csv](../dictionary_fi.csv) (column `text` only; header, all 33 `deprecated` rows, and all other columns unchanged).
- **Confirmed conventions applied**:
  - **Sections 1–3 & 5**: Applied all unambiguous factual, era-flip (`7times2`, `mohammed`, `mongol_empire`, `ww1`), active/passive voice (`69weeks`, `joseph_sold`, `xia-dynasty2`), genitive (`Noah`, `Tubal-cain`), dropped-content (`pdf_subject`, `OmriTibni`, `john`), Song dynasty (`southern-song_c`, `northern-song_c`), footnote, and typography/grammar fixes.
  - **FI-1 (Era markers)**: Standardized all era markers across the file to JW Finnish NWT **`eaa.`** and **`jaa.`** (converting `eKr.`/`jKr.`, `AD`, missing-period `eaa`/`jaa`, and restoring dropped eras on L4, L35, L48, L57, L74, L463).
  - **FI-2 (Verse & circa markers)**: Standardized verse markers in L86, L88, L92 to compact **`(j. ...)`** (`(j. 5)`, `(j. 10)`, `(j. 11, 12)`, `(j. 18, 19)`, `(j. 28)`, `(j. 30b)`, etc.) and all circa markers (`c.`, `noin`) to **`n.`**.
  - **FI-3 (JW Finnish NWT alignment)**: Aligned all 32 English/non-NWT biblical names (including L365 `Judith?` → **`Jehudit?`**) and book/group names (`Ilmestys`, `Psalmi`, `1. Moos.`, `4. Moos.`, `Edomilaiset`, `Ismaelilaiset`) to official JW Finnish NWT (*Uuden maailman käännös*).
  - **FI-4 (Watchtower citation)**: Corrected L95 `king_north5` `(w20. toukokuuta)` to **`(w20.05)`**.
- **Verification**: 573 lines (1 header + 572 data rows), 15 columns per row, LF (`\n`) line endings, 3/3 cuneiform parity (`gilgamesh`, `ur3`, `hammurabi`), `Barak` (L208) includes Deborah and Jael, and 0 remaining stray `eKr.`/`jKr.`/`AD`/`c.`/`noin`/`(v...)`/broken-era/ZWSP leftovers.

## Summary of Findings

Out of **539** active translatable rows in [dictionary_fi.csv](../dictionary_fi.csv) (572 data rows total, 33 `deprecated`), **0** are marked `checked=True` (`checked=True` count: **0 / 539**). Structural and encoding checks pass cleanly (0 ZWSP/invisible characters, 0 NFD-decomposed strings, 0 cross-script homoglyphs, 0 consecutive duplicate tokens, and exact cuneiform parity on `gilgamesh` L117, `ur3` L151, and `hammurabi` L152). Intentional layout splits (`age_kings` L19 + `became_king` L50, and `daniel2_1`–`daniel2_12` L445–L456) are preserved.

Across the 539 active rows, **136 active rows** are flagged for critical era-flip/dropped-content bugs, active/passive voice inversions, mistranslated homonyms, untranslated English biblical names and footnotes, inconsistent era/circa/verse markers, and Finnish grammar or typography issues:

| Issue Category | Affected Active Rows | Examples |
|---|---:|---|
| **1. Critical factual, dropped-content, case-grammar & era-flip bugs** | 12 | `Deluge` (L12): **`Hukuttaa`** ("to drown" verb → `Vedenpaisumus`); `7times2` (L29): **`1914 eaa.`** (BCE instead of CE!) + `7 kertaa` (`7 aikaa`); `mohammed` (L77) & `mongol_empire` (L145): hallucinated **`eaa.`** (BCE); `southern-song_c`/`northern-song_c` (L509–510): **`Eteläinen laulu`/`Pohjoinen laulu`** ("song"/music!); `lombard_c` (L540): `Lombardin` → `Langobardien`; `Noah` (L190) & `Tubal-cain` (L378): genitive **`Nooan`/`Tubal-Kainin`**; `OmriTibni` (L395): dropped `yhdessä`; `pdf_subject` (L4): truncated date span; `ww1` (L30): extraneous `jKr.` |
| **2. Severe Google Translate blunders** | 22 | `69weeks` (L15): **`Jeesus kastoi`** (active = "Jesus baptized [someone]"); `joseph_sold` (L82): **`Joosef myi orjaksi`** (active = "Joseph sold [someone]"); `xia-dynasty2` (L159): **`Aikakausi viittasi`** (active); `king_north5` (L95): **`(w20. toukokuuta)`** ("May 20th" instead of Watchtower `w20.05` / `w20 toukokuu`); `lachish_letters` (L114): **`kirjaimet`** ("alphabet letters" instead of `Lakisin kirjeet`); `affliction`/`affliction1` (L83, L101): **`tuho`** ("destruction") / **`vahinko`** ("damage"); `john` (L74): **`”ilmoitusta”`** + `Patmosella` + dropped era; `hijrah` (L79): **`Mekkaan`** ("to Mecca" instead of `Mekasta`); `francia_c` (L174): **`Frankin`** (singular); `Angloamerica2` (L132), `king_north` (L86), `king_south` (L88), `king_north2` (L92), `ransom` (L58), `babel` (L100), `vulgate` (L51), `event_destruction_jerusalem1` (L45), `temple1` (L14), `jesus_service` (L25) |
| **3. Untranslated English/Latin, footnotes (`*_fn`) & proper names** | 53 | Untranslated `King James Bible` (L56), `Leningrad Codex` (L73), `The Histories` (L106), `Umayyad` (L150), `Ur III dynasty` (L151), `Aleppo Codex` (L171), `Oxyrhynchus Papyri` (L504), `Genesis` (L363); 32 English/non-NWT biblical spellings (`Caleb`, `Jehoiada`, `Jacob/`, `Sarah`, `Hagar`, `Reumah`, `Milcah`, `Bethuel`, `Dinah`, `Naphtali`, `Asher`, `Uz, Buz`, `Chesed, Hazo`, `Pildash, Jidlaph`, `Tahash`, `Maacah`, `Mahalath/`, `Basemath`, `Eliphas`, `Nebaioth`, `Mishma`, `Dumah`, `Naphish`, `Kedemah`, `Keturah`, `Zimran`, `Jokshan`, `Ishbak`, `Shuah`, `Metushael`, `Zillah`, `Judith?`); footnote errors in L349, L351, L355 (`Etiopian [kuusilainen]`), L356 (`4Moos.`), L363, L364, L367, L369; `Siloam` (L131), `Mesha Stele` (L116), `Manetho` (L133), `Wulfila` (L534), `Lê dynastia` (L536), `Trịnh herrat` (L537) |
| **4. Era markers, `c.`/`n.`, verse markers & JW NWT consistency** | 36 | Mixed `eaa.`/`jaa.` (L5–6, 43 rows) vs secular `eKr.`/`jKr.` (20 rows) vs `AD` (L73) vs missing period `eaa`/`jaa` (10 rows: L43, L107, L109–111, L120–123, L129) vs dropped era (L35, L48, L57, L463); mixed `c.` (21 rows) / `n.` (13 rows) / `noin` (L78); `Ilmestyskirja` (L134) vs JW NWT `Ilmestys`; `Pohjolan kuningas` (L164) vs `Pohjoisen kuningas` |
| **5. Grammar, capitalization, hyphenation & typography** | 13 | Lowercase box labels (`maanpako` L28, `pohjoinen` L93, `viimeiset päivät` L97); `esikolumbiaanisen ajanjakson lopussa` (L60); `Siionin vartiotornin` (L65); straight/English quotes `"..."`/`“...”` (L70, L135); missing periods on numbered Bible books (`2 Timoteukselle` L96, `1 Tessalonikalaiskirje` L135); `viimeisen 2000 vuoden` (L142); `Daniel luvusta 11` (L163); `Daniel 2:lta` (L165); `vuosi` apposition (L180); `Länsi Zhou` (L516) |
| **Total unique flagged active rows** | **136** | (Out of 539 active rows; 0 overlaps across sections) |

---

## 1. Critical Factual, Dropped-Content, Case-Grammar & Era-Flip Bugs

| Line | Key | English | Current `text` | Proposed Fix | Issue |
|---:|---|---|---|---|---|
| 4 | `pdf_subject` | Timeline of human history from 4000 B.C.E. to present | `Ihmiskunnan aikajana` | `Ihmiskunnan historian aikajana vuodesta 4000 eaa. nykypäivään` | **Truncated**: dropped `from 4000 B.C.E. to present` |
| 12 | `Deluge` | Deluge | `Hukuttaa` | `Vedenpaisumus` | **Verb "to drown"** (`hukuttaa`) instead of noun **`Vedenpaisumus`** |
| 29 | `7times2` | 7 times – 2520 years to the Messianic Kingdom 1914 C.E. (Daniel 4:23) | `7 kertaa – 2520 vuotta messiaaniseen valtakuntaan 1914 eaa. (Daniel 4:23)` | `7 aikaa – 2520 vuotta messiaaniseen valtakuntaan 1914 jaa. (Daniel 4:23)` | **Flipped era `1914 eaa.` (BCE) instead of `1914 jaa.` (CE)** + `7 kertaa` ("7 occasions") instead of JW NWT `7 aikaa` |
| 30 | `ww1` | World War I – 1914–1918 | `Ensimmäinen maailmansota – 1914–1918 jKr.` | `Ensimmäinen maailmansota – 1914–1918` | **Extraneous `jKr.`** not in English source (inconsistent with L31 `ww2`) |
| 77 | `mohammed` | Mohammed c. 570-632 | `Mohammed c. 570-632 eaa.` | `Muhammed n. 570–632` *(or `Mohammed n. 570–632`)* | **Hallucinated `eaa.` (BCE)** on Muhammad (570–632 CE) + `c.` → `n.` |
| 145 | `mongol_empire` | Mongol Empire 1206 – 1294 | `Mongoli-imperiumi 1206 - 1294 eaa.` | `Mongolivaltakunta 1206–1294` *(or `Mongoli-imperiumi 1206–1294`)* | **Hallucinated `eaa.` (BCE)** on the Mongol Empire (1206–1294 CE) |
| 190 | `Noah` | Noah | `Nooan` | `Nooa` | **Genitive case** ("Noah's") instead of nominative **`Nooa`** |
| 378 | `Tubal-cain` | Tubal-cain | `Tubal-Kainin` | `Tubal-Kain` | **Genitive case** ("Tubal-Cain's") instead of nominative **`Tubal-Kain`** |
| 395 | `OmriTibni` | Omri and Tibni together | `Omri ja Tibni` | `Omri ja Tibni yhdessä` | **Dropped `together`** (`yhdessä`); compare L396 `Omri (yksin)` |
| 509 | `southern-song_c` | Southern Song | `Eteläinen laulu` | `Eteläinen Song` *(or `Etelä-Song`)* | **"Song" translated as music (`laulu`)** instead of Song dynasty |
| 510 | `northern-song_c` | Northern Song | `Pohjoinen laulu` | `Pohjoinen Song` *(or `Pohjois-Song`)* | **"Song" translated as music (`laulu`)** instead of Song dynasty |
| 540 | `lombard_c` | Lombard Kingdom | `Lombardin kuningaskunta` | `Langobardien kuningaskunta` | Singular/anglicized `Lombardin` instead of standard Finnish historical name **`Langobardien kuningaskunta`** |

*(Note: L520 `three-kingdoms_c` and L521 `sixteen-kingdoms_c` both correctly share `Kiina` because both English keys are `China`.)*

---

## 2. Severe Google Translate Blunders

| Line | Key | English | Current `text` | Proposed Fix | Issue |
|---:|---|---|---|---|---|
| 3 | `pdf_title` | 6,000 Years of Human History — A Timeline | `6000 vuoden ihmiskunnan historia visualisoituna` | `6 000 vuotta ihmiskunnan historiaa – aikajana` | Outdated phrasing (`visualisoituna`) + dropped "A Timeline" |
| 14 | `temple1` | Nisan 1513 B.C.E. to Ziv 1034 B.C.E. | `Nisan 1513 eaa. Ziviin vuoteen 1034 eaa.` | `Nisan 1513 eaa. – Siv 1034 eaa.` *(or `Nisankuu 1513 eaa. – sivkuu 1034 eaa.`)* | Garbled illative `Ziviin vuoteen` ("into Ziv, to the year 1034") |
| 15 | `69weeks` | Jesus baptized autumn 29 C.E. | `Jeesus kastoi syksyllä 29 jKr.` | `Jeesus kastettiin syksyllä 29 jaa.` | **Active voice `kastoi`** ("Jesus baptized [someone]") instead of passive **`kastettiin`** + `jKr.` → `jaa.` |
| 25 | `jesus_service` | 3.5 years of Jesus’ service, executed Nisan 14, 33 C.E. | `3,5 vuotta Jeesuksen palvelusta, teloitettiin nisanina 14., 33 jKr.` | `3,5 vuotta Jeesuksen palvelusta, teloitettiin 14. nisankuuta 33 jaa.` | Unnatural essive `nisanina 14., 33` (JW Finnish uses `14. nisankuuta`) + `jKr.` → `jaa.` |
| 45 | `event_destruction_jerusalem1` | Destruction of Jerusalem 607 B.C.E. by Babylon, 390 years after the division of the kingdom (Ezekiel 4:5) | `Jerusalemin tuho 607 eaa. Babylon, 390 vuotta valtakunnan jakamisen jälkeen (Hesekiel 4:5)` | `Jerusalemin tuho 607 eaa. Babylonin toimesta, 390 vuotta valtakunnan jakautumisen jälkeen (Hesekiel 4:5)` | Bare nominative **`Babylon`** lacks postposition (`Babylonin toimesta`, matching L44 `Assyrian toimesta`) |
| 51 | `vulgate` | Vulgate completed by Jerome (Latin translation of the Bible) c. 405 C.E. | `Vulgata valmistui Hieronymus (Raamatun latinalainen käännös) c. 405 jKr.` | `Vulgata valmistui Hieronymuksen toimesta (Raamatun latinalainen käännös) n. 405 jaa.` | Bare nominative **`Hieronymus`** floating ("Vulgate completed Jerome") + `c.`/`jKr.` |
| 58 | `ransom` | Middle of week “sacrifice to cease” Daniel 9:27 | `keskellä viikkoa "uhri lopettamiseksi" Daniel 9:27` | `Viikon puolivälissä ”uhri lakkaa” (Daniel 9:27)` | Ungrammatical `"uhri lopettamiseksi"` ("sacrifice in order to stop"), lowercase start, straight quotes |
| 74 | `john` | John writes “Revelation” while exiled on Patmos 96-98 C.E. | `Johannes kirjoittaa ”ilmoitusta” ollessaan maanpaossa Patmosella vuosina 96–98.` | `Johannes kirjoittaa ”Ilmestyksen” ollessaan maanpaossa Patmoksella 96–98 jaa.` | **`”ilmoitusta”`** ("announcement/notification") instead of **`”Ilmestyksen”`**, wrong inflection **`Patmosella`** (`Patmoksella`), and **dropped era marker** |
| 79 | `hijrah` | Hijrah – Journey from Mecca to Medina, July 16, 622 | `Hijrah - Matka Mekkaan Medinaan 16. heinäkuuta 622` | `Hidžra – Matka Mekasta Medinaan 16. heinäkuuta 622` | **`Mekkaan`** (illative = "to Mecca") instead of **`Mekasta`** ("from Mecca") + untranslated `Hijrah` |
| 82 | `joseph_sold` | Joseph sold as a slave at the age of 17 – Gen 37:2 | `Joosef myi orjaksi 17-vuotiaana – 1 Moos 37:2` | `Joosef myytiin orjaksi 17-vuotiaana – 1. Moos. 37:2` | **Active voice `myi`** ("Joseph sold [someone] as a slave") instead of passive **`myytiin`** + `1 Moos` → `1. Moos.` |
| 83 | `affliction` | 400-year affliction (Acts 7:6) – Ishmael 1913 B.C.E. | `400 vuoden tuho (Apostolien teot 7:6) – Ismael 1913 eaa.` | `400 vuoden ahdistus (Apostolien teot 7:6) – Ismael 1913 eaa.` | **`tuho`** = "destruction/ruin"; JW Finnish NWT Acts 7:6 uses *ahdistaisi* (**`ahdistus`**) |
| 86 | `king_north` | Seleucus I Nicator (v5) Syria to Antiochus III (v10) and Seleucus IV (v18, 19) down to Octavian (v20) and Tiberius (v21-24) | `Seleucus I Nicator (v5) Syyria Antiokhos III:lle (v10) ja Seleucus IV (v18, 19) Octavianukselle (v20) ja Tiberiukselle (v21-24)` | `Seleukos I Nikator (j. 5) Syyriasta Antiokhos III:een (j. 10) ja Seleukos IV:ään (j. 18, 19) aina Octavianukseen (j. 20) ja Tiberiukseen (j. 21–24)` | Allative `-lle` ("to" recipient) instead of illative `-een`/`-ään` range; floating `Syyria`; mixed `Seleucus`/JW `Seleukos`; raw `(v5)` |
| 88 | `king_south` | Ptolemy I, II, III, IV (v11, 12), V (v15, 16) to the Battle of Actium 31 B.C.E. | `Ptolemaios I, II, III, IV (v11, 12), V (v15, 16) taisteluun Actium 31 eaa.` | `Ptolemaios I, II, III, IV (j. 11, 12), V (j. 15, 16) Actiumin taisteluun asti 31 eaa.` | Ungrammatical `taisteluun Actium` (missing genitive) + raw `(v11, 12)` |
| 92 | `king_north2` | Germany with Emperor William I 1871 (v28), 1914 (v29), 1935 (v30b), 1939 (v31a) | `Saksa keisari William I:n kanssa 1871 (v28), 1914 (v29), 1935 (v30b), 1939 (v31a)` | `Saksa keisari Vilhelm I:n johdolla 1871 (j. 28), 1914 (j. 29), 1935 (j. 30b), 1939 (j. 31a)` | English `William I` → Finnish **`Vilhelm I`**, `kanssa` → `johdolla`, raw `(v28)` |
| 95 | `king_north5` | Russia since 2017 (w20 May) | `Venäjä vuodesta 2017 (w20. toukokuuta)` | `Venäjä vuodesta 2017 (w20.05)` *(or `(w20 toukokuu)` — see Q4)* | **`w20. toukokuuta`** misreads `w20` (*Watchtower 2020*) as calendar date "May 20th"! |
| 100 | `babel` | Tower of Babel built | `rakennettu Baabelin torni` | `Baabelin torni rakennettiin` *(or `Baabelin tornin rakentaminen`)* | Lowercase participle-first phrasing ("a built Tower of Babel") |
| 101 | `affliction1` | 400-year affliction | `400 vuoden vahinko` | `400 vuoden ahdistus` | **`vahinko`** = "damage/accident"; align with L83 |
| 114 | `lachish_letters` | Lachish letters c. 590 B.C.E. | `Lachish kirjaimet c. 590 eaa.` | `Lakisin kirjeet n. 590 eaa.` | **`kirjaimet`** = alphabet letters/characters (instead of correspondence **`kirjeet`**); JW NWT uses **`Lakis`** + `c.` → `n.` |
| 115 | `lachish_reliefs` | Lachish reliefs c. 681 B.C.E. | `Lachish reliefit c. 681 eaa.` | `Lakisin reliefit n. 681 eaa.` | Missing genitive + JW Finnish **`Lakisin reliefit`** + `c.` → `n.` |
| 132 | `Angloamerica2` | The Anglo-American World Power is symbolized by the feet of iron mixed with clay in the prophecy in Daniel 2:33, 41-43 | `Angloamerikkalaista vertauskuvana ovat saven ja rauta-jalat ennustuksessa Daniel 2:33, 41-43.` | `Angloamerikkalaista maailmanvaltaa kuvaavat raudan ja saven sekaiset jalat Danielin 2:33, 41–43:n profetiassa` | Dropped `maailmanvaltaa` (`Angloamerikkalaista` reads like a person) + broken hyphenation `rauta-jalat` |
| 159 | `xia-dynasty2` | c. 2070 – c. 1600 B.C.E.; era first alluded to during the Western Zhou period | `c. 2070 - n. 1600 eaa.; Aikakausi viittasi ensimmäisen kerran Länsi-Zhou-kauden aikana` | `n. 2070 – n. 1600 eaa.; aikakauteen viitattiin ensimmäisen kerran Länsi-Zhoun kaudella` | **Active voice `viittasi`** ("the era alluded") instead of passive **`aikakauteen viitattiin`** + `c.` → `n.` + lowercase after `;` |
| 174 | `francia_c` | Kingdom of the Franks | `Frankin kuningaskunta` | `Frankkien kuningaskunta` | Singular `Frankin` ("of Frank") instead of plural **`Frankkien kuningaskunta`** |

---

## 3. Untranslated English/Latin, Footnotes (`*_fn`) & Proper Names

### A. Standalone Entries & Historical Figures

| Line | Key | English | Current `text` | Proposed Fix | Issue |
|---:|---|---|---|---|---|
| 56 | `king_james` | King James Bible 1611 | `King James Bible 1611` | `Kuningas Jaakon Raamattu 1611` *(or `King James -raamatunkäännös 1611`)* | Untranslated English `Bible` |
| 73 | `leningrad_codex` | Leningrad Codex written in Cairo 1008 C.E. | `Leningrad Codex kirjoitettu Kairossa AD 1008` | `Leningradin koodeksi kirjoitettu Kairossa 1008 jaa.` | Untranslated `Leningrad Codex` + `AD` |
| 106 | `Herodotus` | Herodotus c. 484–425 B.C.E., writes The Histories | `Herodotos c. 484 - n. 425 eKr., kirjoittaa The Histories` | `Herodotos n. 484 – 425 eaa., kirjoittaa teoksen Historiat` | Untranslated `The Histories` + mixed `c.`/`n.` + `eKr.` |
| 116 | `mesha_stele` | Mesha Stele (Moabite stone) c. 840 B.C.E. | `Mesha Stele (moabittikivi) c. 840 eaa.` | `Mesan steela (Moabin kivi) n. 840 eaa.` | Untranslated `Mesha Stele`, `moabittikivi` → `Moabin kivi`, `c.` → `n.` |
| 131 | `siloam-tunnel` | Hezekiah extends Siloam tunnel | `Hiskia laajentaa Siloam-tunnelia` | `Hiskia laajentaa Siloan tunnelia` *(or `Siloamin tunnelia`)* | English `Siloam` → JW Finnish `Siloa`/`Siloam` |
| 133 | `Manetho` | Manetho writes Aegyptiaca | `Manetho kirjoittaa Aegyptiaca` | `Manetho kirjoittaa teoksen Aegyptiaca` *(or `Aegyptiacan`)* | Missing object case/noun `teoksen` |
| 150 | `Umayyad_c` | Umayyad | `Umayyad` | `Umaijadien kalifaatti` *(or `Umaijadit`, matching L531 `Abbasidin kalifaatti`)* | Untranslated English |
| 151 | `ur3` | Ur III Dynasty 𒋀𒀕𒆠 | `Ur III dynasty 𒋀𒀕𒆠` | `Ur III -dynastia 𒋀𒀕𒆠` | Untranslated English `dynasty` (keep Sumerian cuneiform byte-for-byte) |
| 171 | `aleppo_codex` | Aleppo Codex c. 920 | `Aleppo Codex c. 920` | `Aleppon koodeksi n. 920` | Untranslated `Aleppo Codex` + `c.` |
| 504 | `oxyrhynchus` | Oxyrhynchus Papyri | `Oxyrhynchus Papyri` | `Oksyrhynkhoksen papyrukset` *(or `Oxyrhynchus-papyrukset`)* | Untranslated English |
| 534 | `wulfila` | Wulfila Bible | `Wulfila Raamattu` | `Wulfilan Raamattu` | Missing genitive `-n` |
| 536 | `le_dynasty_c` | Lê dynasty | `Lê dynastia` | `Lê-dynastia` | Missing hyphen (matching L535 `Trần-dynastia`) |
| 537 | `revival_le_dynasty_c` | Trịnh lords and Nguyễn lords | `Trịnh herrat ja Nguyễn herrat` | `Trịnh- ja Nguyễn-herrat` *(or `Trịnh- ja Nguyễn-ruhtinaat`)* | Missing compound hyphens |

### B. Biblical Proper Names (English Spellings vs. JW Finnish NWT Verified on `jw.org/fi`)

All spellings below were verified directly against the Finnish *Uuden maailman käännös* (NWT) on `jw.org/fi`:

| Line | Key | English | Current `text` | JW Finnish NWT Fix |
|---:|---|---|---|---|
| 229 | `caleb2` | Caleb | `Caleb` | `Kaleb` |
| 234 | `jehoiada` | Jehoiada | `Jehoiada` | `Jojada` *(NWT: `Jojada`)* |
| 237 | `Jacob2` | Jacob/ | `Jacob/` | `Jaakob/` *(untranslated English!)* |
| 239 | `Sarah` | Sarah | `Sarah` | `Saara` |
| 240 | `Hagar` | Hagar | `Hagar` | `Haagar` |
| 242 | `Reumah` | Reumah | `Reumah` | `Reuma` *(1. Moos. 22:24)* |
| 243 | `Milcah` | Milcah | `Milcah` | `Milka` *(1. Moos. 22:20)* |
| 246 | `Bethuel` | Bethuel | `Bethuel` | `Betuel` *(1. Moos. 22:22)* |
| 259 | `Dinah` | Dinah | `Dinah` | `Diina` |
| 267 | `Naphtali` | Naphtali | `Naphtali` | `Naftali` |
| 269 | `Asher` | Asher | `Asher` | `Asser` |
| 270 | `Milcah1` | Uz, Buz, Kemuel, | `Uz, Buz, Kemuel,` | `Us, Bus, Kemuel,` *(1. Moos. 22:21)* |
| 271 | `Milcah2` | Chesed, Hazo, | `Chesed, Hazo,` | `Kesed, Haso,` *(1. Moos. 22:22)* |
| 272 | `Milcah3` | Pildash, Jidlaph | `Pildash, Jidlaph` | `Pildas, Jidlaf` *(1. Moos. 22:22)* |
| 275 | `Tahash` | Tahash | `Tahash` | `Tahas` *(1. Moos. 22:24)* |
| 276 | `Maacah` | Maacah | `Maacah` | `Maaka` *(1. Moos. 22:24)* |
| 277 | `Mahalath` | Mahalath/ | `Mahalath/` | `Mahalat/` |
| 278 | `Basemath` | Basemath | `Basemath` | `Basemat` *(1. Moos. 36:3)* |
| 285 | `Eliphaz` | Eliphaz | `Eliphas` | `Elifas` *(1. Moos. 36:11)* |
| 296 | `Nebaioth` | Nebaioth | `Nebaioth` | `Nebajot` *(1. Moos. 25:13)* |
| 298 | `Mishma` | Mishma | `Mishma` | `Misma` *(1. Moos. 25:14)* |
| 300 | `Dumah_Massa` | Dumah, Massa | `Dumah, Massa` | `Duma, Massa` *(1. Moos. 25:14)* |
| 304 | `Naphish` | Naphish | `Naphish` | `Nafis` *(1. Moos. 25:15)* |
| 305 | `Kedemah` | Kedemah | `Kedemah` | `Kedema` *(1. Moos. 25:15)* |
| 306 | `Keturah` | Keturah | `Keturah` | `Ketura` *(1. Moos. 25:1)* |
| 307 | `Zimran` | Zimran | `Zimran` | `Simran` *(1. Moos. 25:2)* |
| 308 | `Jokshan` | Jokshan | `Jokshan` | `Joksan` *(1. Moos. 25:2)* |
| 311 | `Ishbak` | Ishbak | `Ishbak` | `Jisbak` *(1. Moos. 25:2)* |
| 312 | `Shuah` | Shuah | `Shuah` | `Sua` *(1. Moos. 25:2)* |
| 365 | `Judith` | Judith? | `Judith?` | `Jehudit?` *(or `Juudit?` — NWT 1. Moos. 26:34 uses `Jehudit`)* |
| 374 | `Methushael` | Methushael | `Metushael` | `Metusael` *(1. Moos. 4:18)* |
| 377 | `Zillah` | Zillah | `Zillah` | `Sillaa` *(1. Moos. 4:19)* |

*(Note: L319–L327 `jebusilaiset`, `amorilaiset`, `girgasilaiset`, `hivviläiset`, `arkiilaiset`, `siniläiset`, `arvadilaiset`, `semarilaiset`, `hamatilaiset` match `1. Moos. 10:16–18` in Finnish NWT verbatim in lowercase plural — no change needed there.)*

### C. Footnotes Cluster (L349–L369)

| Line | Key | Current `text` | Proposed Fix | Issue |
|---:|---|---|---|---|
| 349 | `Ham_fn` | `1) Egyptiläiset: Psalmit 105:23` | `1) Egyptiläiset: Psalmi 105:23` | Singular `Psalmi` for single-psalm reference (matching L141, L314) |
| 351 | `Aram_fn` | `3) aramilaiset: Hoosea 12:12` | `3) Aramilaiset: Hoosea 12:12` | Inconsistent lowercase start (other footnotes capitalize) |
| 355 | `Cush_fn` | `7) Etiopian [kuusilainen]: 2. Kuninkaiden kirja 19:9` | `7) Etiopialaiset [kuusilaiset]: 2. Kuninkaiden kirja 19:9` | Genitive `Etiopian` + singular `kuusilainen` instead of plural demonyms |
| 356 | `Edom_fn` | `8) Edomiitit: 4Moos. 20:14-17` | `8) Edomilaiset: 4. Moos. 20:14-17` | Missing `. ` in `4Moos.` + JW NWT uses `edomilaiset` |
| 363 | `Heth_fn` | `15) Heettiläiset: Genesis 15:20` | `15) Heettiläiset: 1. Moos. 15:20` *(or `1. Mooseksen kirja 15:20`)* | **Untranslated English `Genesis`** |
| 364 | `Jebusite_fn` | `16) jebusilaiset: Joosua 15:63` | `16) Jebusilaiset: Joosua 15:63` | Inconsistent lowercase start |
| 367 | `Ishmael_fn` | `18) Ismaeliitit: 1. Moos. 37:27` | `18) Ismaelilaiset: 1. Moos. 37:27` | JW NWT uses `ismaelilaiset` |
| 369 | `Hivite_fn` | `20) Hiviläiset [Gibeon]: Joosua 9:3, 7` | `20) Hivviläiset [Gibeon]: Joosua 9:3, 7` | Align `Hiviläiset` with L322 & JW NWT `hivviläiset` |

---

## 4. Era Markers, `c.` / `n.`, Verse Markers & JW Finnish NWT Consistency

### A. Era Markers (`eaa.` / `jaa.` vs. `eKr.` / `jKr.` / `AD`)
Lines L5–L6 (`BCE` = `eaa.`, `CE` = `jaa.`) establish the standard JW Finnish abbreviations (**`eaa.`** = *ennen ajanlaskun alkua*, **`jaa.`** = *jälkeen ajanlaskun alun*, verified on `jw.org/fi`). Currently the file mixes four styles and drops eras on several rows:
- **Secular `eKr.` / `jKr.` (20 rows total; 16 remaining here + L15, L25, L30, L51, L106 in Sections 1–3)**: L36, L37, L38, L39, L40, L41, L49, L59, L108, L112, L113 (`eKr`), L124, L125, L130, L148.
- **Latin `AD`**: L73 (`AD 1008` — in Section 3A).
- **Missing final period on `eaa` / `jaa` (10 rows)**: L43 (`997 eaa`), L107 (`384-322 eaa`), L109 (`n. 495 eaa`), L110 (`n. 348 eaa`), L111 (`n. 399 eaa`), L120 (`1600-1046 eaa`), L121 (`1046-771 eaa`), L122 (`221-207 eaa`), L123 (`207 eaa - 9 jaa`), L129 (`841-828 eaa`).
- **Dropped era markers present in English (4 rows here + L4, L74 in Sections 1–2)**:
  - L35 `missionary1`: `n. 47-48` → `n. 47–48 jaa.`
  - L48 `event_destruction_jerusalem2`: `vuonna 70` → `vuonna 70 jaa.`
  - L57 `69weeks3`: `vuonna 29` → `vuonna 29 jaa.`
  - L463 `1914CE`: `1914-1918` → `1914–1918 jaa.`

### B. Circa Markers (`c.` / `n.` / `noin`) & Verse Markers (`(v5)`)
- **Circa (`c.` → `n.`)**: 21 rows still contain English/Latin `c.`, often mixed with Finnish `n.` in the *same* cell (L106, L109, L110, L111, L159), plus L78 (`n. 551 - noin 479`):
  - Remaining rows in Section 4 (not already listed in Sections 1–3): L36, L37, L38, L75 (`n. 563–483` → `n. 563–n. 483`), L76, L78 (`noin` → `n.`), L108, L109, L110, L111, L112, L120, L121, L148, L166, L173.
  - Standardize all 21 `c.` and 1 `noin` occurrences to Finnish **`n.`** (*noin*).
- **Verse markers** (in L86, L88, L92, already listed in Section 2): English `(v5)`, `(v10)`, `(v11, 12)`, `(v18, 19)`, `(v28)`, `(v30b)` should be standardized to Finnish **`(j. 5)`** (or `(jae 5)` / `(jakeet 18, 19)` — see Q2).

### C. JW Finnish NWT Terminology Consistency
- **L134 `destruction_babylon`**: `Ilmestyskirja` vs. official JW Finnish NWT **`Ilmestys`** (already used on L139, L140, L141, L464; L74 should also be `”Ilmestyksen”`).
- **L164 `king_north_light_c`**: `Pohjolan kuningas Daniel 11:stä` uses `Pohjolan` ("of the Northland/Nordic") instead of **`Pohjoisen kuningas`** (used on L87 `king_north1` and `jw.org/fi`).

---

## 5. Grammar, Capitalization, Hyphenation & Typography

| Line | Key | Current `text` | Proposed Fix | Issue |
|---:|---|---|---|---|
| 28 | `exile2` | `maanpako` | `Maanpako` | Lowercase start (`Exile`) |
| 60 | `columbus` | `esikolumbiaanisen ajanjakson lopussa Amerikassa 1492` | `Esikolumbiaanisen kauden loppu Amerikassa 1492` | Lowercase start + inessive `lopussa` ("at the end") instead of nominative `loppu` |
| 65 | `watchtower` | `Siionin vartiotornin ja Kristuksen läsnäolon kuuluttajan ensimmäinen numero ilmestyy vuonna 1879` | `”Siionin Vartiotornin ja Kristuksen läsnäolon kuuluttajan” ensimmäinen numero ilmestyy vuonna 1879` | Capitalize magazine title `Vartiotornin` + add Finnish quotation marks |
| 70 | `cold_war` | `Geopoliittinen tilanne "kylmä sota" 1945-1991` | `Geopoliittinen tilanne ”kylmä sota” 1945–1991` | Straight quotes `"..."` → Finnish `”...”` |
| 93 | `king_north3` | `pohjoinen` | `Pohjoinen` | Lowercase start (`North`) |
| 96 | `time_of_end` | `Kristuksen läsnäolo, asiainjärjestelmän päättyminen (Matt. 24:3), viimeiset päivät (2 Timoteukselle 3:1)` | `Kristuksen läsnäolo, asiainjärjestelmän päättyminen (Matt. 24:3), viimeiset päivät (2. Timoteukselle 3:1)` | Missing ordinal period in `2 Timoteukselle` → `2. Timoteukselle` |
| 97 | `time_of_end2` | `viimeiset päivät` | `Viimeiset päivät` | Lowercase start (`Last days`) |
| 135 | `peace_security` | `“Rauha ja turvallisuus!” (1 Tessalonikalaiskirje 5:3, tämä on yksi mahdollisuus, QfR 26/2, 25/11)` | `”Rauha ja turvallisuus!” (1. Tessalonikalaiskirje 5:3, tämä on yksi mahdollisuus, QfR 26/2, 25/11)` | English opening quote `“` → Finnish `”`; missing ordinal period in `1 Tessalonikalaiskirje` |
| 142 | `world_population` | `Maailman väkiluku miljardeissa viimeisen 2000 vuoden aikana` | `Maailman väkiluku miljardeina viimeisten 2 000 vuoden aikana` | Singular `viimeisen` disagrees with plural `2000 vuoden` (`viimeisten`); `miljardeissa` → `miljardeina` |
| 163 | `king_south_light_c` | `Etelän kuningas Daniel luvusta 11` | `Etelän kuningas Danielin luvusta 11` | Missing genitive `-in` (`Danielin luvusta 11`) |
| 165 | `daniel2_iron_c` | `Rautaiset jalat Daniel 2:lta` | `Rautaiset jalat Danielin 2. luvusta` *(or `Daniel 2:sta`)* | Wrong case `-lta` ("from off") instead of `-sta` ("from in") |
| 180 | `timeline_created` | `Tämä aikajana luotiin vuonna 2023, ihmiskunnan historian kuumin vuosi ja viimeiset 125 000 vuotta` | `Tämä aikajana luotiin vuonna 2023, joka oli ihmiskunnan historian ja viimeisten 125 000 vuoden kuumin vuosi` | Broken apposition (`vuosi` nominative after `vuonna 2023`) |
| 516 | `western-zhou_c` | `Länsi Zhou` | `Länsi-Zhou` | Missing compound hyphen (compare L159 `Länsi-Zhou`, L511 `Länsi-Xia`, L518 `Länsi-Han`) |

---

## Questions Before Applying Changes

- **FI-1**: Should all era markers (`eKr.`/`jKr.`, `AD`, `eaa`/`jaa` without periods, and dropped eras on L35, L48, L57, L74, L463) be standardized to the JW Finnish NWT abbreviations **`eaa.`** and **`jaa.`** (matching L5–L6 and `jw.org/fi`), or prefer secular `eKr.` / `jKr.`?
- **FI-2**: For verse markers in L86, L88, and L92 (`(v5)`, `(v10)`, `(v11, 12)`, `(v18, 19)`, `(v28)`, `(v30b)`), do you prefer compact **`(j. 5)`** (or spelled-out `(jae 5)` / `(jakeet 18, 19)`)? And should all circa markers (`c.`, `noin`) standardize to **`n.`**?
- **FI-3**: Should all 32 English/non-NWT biblical names (L229–L377) and book names (`Ilmestys` on L74, L134; `Psalmi` on L349; `1. Moos.` on L82, L363; `Edomilaiset`/`Ismaelilaiset` on L356, L367) be aligned to the official JW Finnish NWT (*Uuden maailman käännös*), including L365 `Judith?` → **`Jehudit?`** (1. Moos. 26:34)?
- **FI-4**: On L95 (`Russia since 2017 (w20 May)`), should `(w20. toukokuuta)` be corrected to official JW Finnish citation **`(w20.05)`** (matching `jw.org/fi`) or **`(w20 toukokuu)`**?
