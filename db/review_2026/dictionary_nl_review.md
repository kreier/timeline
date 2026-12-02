# Audit & Proposed Fixes for `db/dictionary_nl.csv` (Branch `6.12`)

## Applied Status (2026-12-02, branch `6.12`)

- **Updated rows:** **147** active rows updated in [dictionary_nl.csv](../dictionary_nl.csv) (column `text` only; header row, 33 `deprecated` rows, and all other columns left byte-for-byte unchanged).
- **Confirmed conventions applied:**
  - **NL-1:** Applied all fixes in Sections 1–3 & 5 (active-voice baptisms `L15`/`L59` + numeric `70`, `Barak, Debora, Jaël` on `L208`, homonyms `Job`/`Lot`/`Milka`/`Gad`/`Lud`/`Song`/`Lê`, cuneiform space on `L152`, `tot` on `L11`, `rechters` on `L22`, `benen` on `L165`, `onderdrukking` on `L83`/`L101`, `besluit` on `L96`, `bokken` on `L137`, `grote menigte` on `L141`, footnotes `L349`/`L355`/`L368`, trailing space on `L410`, Dutch `„...”` quotation marks across `L58`/`L65`/`L69`/`L70`/`L74`/`L135`, and spelling/capitalization/hyphenation fixes).
  - **NL-2:** Standardized all era markers (`v.G.T.`/`G.T.`/`GT`, `BCE`/`CE`, `voor/na Christus`, periodless `v.Chr`/`n.Chr`) to **`v.Chr.`** / **`n.Chr.`**, and stripped gratuitous `G.T.`/`CE` from `L30`, `L31`, `L77`, `L145`, `L172`, `L173`.
  - **NL-3:** Standardized all `c.`/`c`/`C.` circa markers to **`ca.`**, expanded `(v5)`/`(v11, 12)`/`(v28)`/`(v30b)` in `L86`, `L88`, `L92` to **`(vs. ...)`**, and localized `QfR 26/2, 25/11` in `L135` to **`VvL 26/2, 25/11`** (`L95` already had `(w20 mei)`).
  - **NL-4:** Aligned Bible names and book spellings in Sections 3B & 4C to the 2017 *Nieuwewereldvertaling*, and standardized `L132` (`Angloamerica2`) to **`De Engels-Amerikaanse wereldmacht`** (matching `jw.org/nl` and `L455`–`L456`).
- **Verification:** Passed — 573 lines (1 header + 572 rows), 15 columns on all rows, LF (`\n`) line endings, 3/3 cuneiform parity (`gilgamesh`, `ur3`, `hammurabi`), `Barak` (`L208`) verified, and 0 residual era/circa/verse/ZWSP/whitespace issues.

## Summary of Findings

Out of 539 active translatable rows in [dictionary_nl.csv](../dictionary_nl.csv) (plus 33 `deprecated` rows left untouched), **137 are marked `checked=True`** (including core eras `v.Chr.`/`n.Chr.`, Genesis 36 names with NWT underdot pronunciation marks like `E̱nos`/`Sa̱mma`, and the kings/Daniel 2 statue labels). Across the remaining unchecked rows—plus 1 `checked=True` row with a trailing space (`L410 Achaz `)—**147 active rows** contain critical homonym/active-voice mistranslations, dropped content, severe Google Translate blunders, untranslated English words, JW Dutch *Nieuwewereldvertaling* (NWT) mismatches, inconsistent era/circa/verse markers, and spelling/typography defects.

*(Mechanical scan notes: LF line endings, 15 columns on all 573 lines, zero ZWSP/BOM/homoglyphs, and zero NFD decomposed characters. Intentional NWT combining macrons below `\u0331` in L183–L199 and L278–L295, as well as intentional compact split-box labels in `L448`–`L449` and `L454`–`L456` and `L19 age_kings = jaar`, are preserved.)*

| Issue Category | Unique Flagged Rows | Examples |
|---|---:|---|
| **1. Critical factual, dropped-content, homonym & missing-space bugs** | 11 | `cornelius` (L59): active voice `Cornelius doopte` + dropped `70`; `Barak` (L208): **dropped Debora & Jaël**; `Job` (L226): **`Functie`** ("employment"); `Milcah` (L243): **`Melk`** ("milk"); `Lot` (L244): **`Kavel`** ("land lot"); `Gad` (L268): **`Gadver`** ("yuck!"); `Lud` (L334): **`Luid`** ("loud"); `southern-song_c`/`northern-song_c` (L509–L510): **`Zuidelijk/Noordelijk lied`**; `le_dynasty_c` (L536): **`De dynastie`** (`Lê` → French *Le*); `hammurabi` (L152): missing space before cuneiform `Hammurabi𒄩...` |
| **2. Severe Google Translate blunders** | 20 | `to` (L11): **`naar`** instead of **`tot`** (renders `1593 naar 1473`!); `69weeks` (L15): active voice **`Jezus doopte`**; `timespan_judges2` (L22): **`Tijd van de juryleden`** ("jury members"); `jesus_service` (L25): `Jezus-dienst`; `exile2` (L28): **`Verbannen`**; `7times2` (L29): **`7 keer`**; `vulgate` (L51): `aangevuld` ("supplemented"); `affliction`/`affliction1` (L83, L101): **`straf`** / **`400 jaar toebrengen`**; `time_of_end` (L96): `conclusie` → `besluit`; `sheep_goat` (L137): `geiten` → NWT **`bokken`**; `great_crowd` (L141): `grote schare` → NWT **`grote menigte`**; `daniel2_iron_c` (L165): **`IJzeren poten`** ("animal paws/legs"!) |
| **3. Untranslated English, footnotes (`*_fn`) & NWT spelling mismatches** | 36 | `Hijrah` (L79), `The Histories` (L106), `Lachise` (L114–L115), `QfR` (L135), `Oxyrhynchus Papyri` (L504), `Genghis Khan` (L527), `Wulfila Bijbel` (L534); NWT name mismatches: `Shamgar`→`Samgar`, `Samson`→`Simson`, `Solomon`→`Salomo`, `Esra`→`Ezra`, `Haraan`→`Haran`, `Reuma`→`Reüma`, `Ham`→`Cham`, `Gigashiet`→`Girgasiet`, `Arkite`→`Arkiet`, `Kus`→`Kusch`, `Casluh`→`Kasluhim`, `Hazmareth`→`Hazarmaveth`, `Zacharias`→`Zacharia`, `Schallum`→`Sallum`; footnotes L349 (`Psalmen`), L355 (`Ethiopisch [Kushiet]`), L368 (`Richteren`) |
| **4. Era markers, `c.`/`ca.`, verse markers & Bible book consistency** | 65 *(78 total)* | 45 unchecked rows with older `v.G.T.`/`G.T.`/`GT` vs `checked=True` `v.Chr.`/`n.Chr.`; 27 rows with `CE`, `BCE`, `voor/na Christus`, or periodless `v.Chr`/`n.Chr`; 6 rows with gratuitous `G.T.`/`CE` (L30, L31, L77, L145, L172, L173); 20 rows with `c.`/`c`/`C.` → `ca.`; raw `(v5)`/`(v28)` in L86, L88, L92 → `(vs. ...)`; `Matt`/`Marcus` (L179), `Gen` (L82) |
| **5. Grammar, capitalization, hyphenation & typography** | 15 *(20 total)* | `Achaz ` trailing space (`checked=True` L410); `Lot's vrouw` (L102 → `Lots vrouw`); `King Jamesbijbel` (L56); `Dode Zeerollen` (L63); `Notre Dame` (L99); `Siloam-tunnel` (L131); mixed quote styles `„...”`/`“...”`/`‘...’`; inconsistent `rijk`/`Rijk` (L525, L538, L540 vs L526); full-sentence period on L47 |

---

## 1. Critical Factual, Dropped-Content, Homonym & Missing-Space Bugs

| Line | Key | English | Current `text` | Proposed Fix | Issue |
|---:|---|---|---|---|---|
| 59 | `cornelius` | Cornelius baptized at the end of 70 weeks (Daniel 9:24) in 36 C.E. | `Cornelius doopte aan het einde van de zeventig weken (Daniël 9:24) in 36 G.T.` | `Cornelius gedoopt aan het einde van 70 weken (Daniël 9:24) in 36 n.Chr.` | **Active voice `doopte`** ("Cornelius baptized [someone]") + spelled-out `zeventig` dropping numeric `70` |
| 152 | `hammurabi` | Hammurabi 𒄩𒄠𒈬𒊏𒁉 | `Hammurabi𒄩𒄠𒈬𒊏𒁉` | `Hammurabi 𒄩𒄠𒈬𒊏𒁉` | Missing space before Sumerian cuneiform signs (signs themselves match English) |
| 208 | `Barak` | Barak, Deborah, Jael | `Barak` | `Barak, Debora, Jaël` | **Dropped `Debora` and `Jaël`** |
| 226 | `Job` | Job | `Functie` | `Job` | English homonym trap: *job* → "employment/position" (`Functie`) |
| 243 | `Milcah` | Milcah | `Melk` | `Milka` | Machine translation read `Milcah` as *milk* (`Melk`); JW Dutch NWT (Gen 22:20): **`Milka`** |
| 244 | `Lot` | Lot | `Kavel` | `Lot` | English homonym trap: *lot* → "land parcel" (`Kavel`) |
| 268 | `Gad` | Gad | `Gadver` | `Gad` | English homonym trap: *Gad!* → Dutch interjection `Gadver` ("yuck/gross!") |
| 334 | `Lud` | Lud | `Luid` | `Lud` | Corrupted to `Luid` ("loud"); JW Dutch NWT (1 Kron 1:17): **`Lud`** |
| 509 | `southern-song_c` | Southern Song | `Zuidelijk lied` | `Zuidelijke Song` | `Song` (Chinese dynasty) mistranslated as musical `lied` ("song") |
| 510 | `northern-song_c` | Northern Song | `Noordelijk lied` | `Noordelijke Song` | `Song` (Chinese dynasty) mistranslated as musical `lied` ("song") |
| 536 | `le_dynasty_c` | Lê dynasty | `De dynastie` | `Lê-dynastie` | `Lê` misread as French article *Le* ("The") → `De dynastie` |

---

## 2. Severe Google Translate Blunders

| Line | Key | English | Current `text` | Proposed Fix | Issue |
|---:|---|---|---|---|---|
| 11 | `to` | to | `naar` | `tot` | Used in date ranges (`python/6000.py:396`: `1593 naar 1473`); Dutch date ranges require **`tot`** |
| 15 | `69weeks` | Jesus baptized autumn 29 C.E. | `Jezus doopte in de herfst van 29 G.T.` | `Jezus gedoopt in de herfst van 29 n.Chr.` | **Active voice `doopte`** ("Jesus baptized [someone]") instead of passive `gedoopt` |
| 22 | `timespan_judges2` | Time of the judges | `Tijd van de juryleden` | `Tijd van de rechters` | **`juryleden`** = competition jury members instead of biblical **`rechters`** |
| 25 | `jesus_service` | 3.5 years of Jesus’ service, executed Nisan 14, 33 C.E. | `3,5 jaar Jezus-dienst, geëxecuteerd op 14 Nisan 33 G.T.` | `3,5 jaar bediening van Jezus, terechtgesteld op 14 Nisan 33 n.Chr.` | Awkward compound `Jezus-dienst` ("Jesus-service") and dangling modifier |
| 28 | `exile2` | Exile | `Verbannen` | `Ballingschap` | Participle/adjective ("banished") instead of noun **`Ballingschap`** |
| 29 | `7times2` | 7 times – 2520 years to the Messianic Kingdom 1914 C.E. (Daniel 4:23) | `7 keer – 2520 jaar tot het Messiaanse koninkrijk 1914 G.T. (Daniël 4:23)` | `7 tijden – 2520 jaar tot het Messiaanse Koninkrijk, 1914 n.Chr. (Daniël 4:23)` | **`7 keer`** = frequency ("7 times") instead of prophetic **`7 tijden`** |
| 51 | `vulgate` | Vulgate completed by Jerome (Latin translation of the Bible) c. 405 C.E. | `Vulgaat aangevuld door Hiëronymus (Latijnse vertaling van de bijbel) c. 405 CE` | `Vulgaat voltooid door Hiëronymus (Latijnse vertaling van de Bijbel) ca. 405 n.Chr.` | **`aangevuld`** = "supplemented/added to" instead of **`voltooid`** ("completed"); `c.`/`CE` |
| 58 | `ransom` | Middle of week “sacrifice to cease” Daniel 9:27 | `Midden van de week “offer om op te houden” Daniël 9:27` | `Helft van de week „slachtoffer en offergave doen ophouden” (Daniël 9:27)` | Literal broken calque `offer om op te houden`; aligned with JW Dutch NWT Dan 9:27 |
| 74 | `john` | John writes “Revelation” while exiled on Patmos 96-98 C.E. | `Johannes schrijft ‘openbaring’ terwijl hij in ballingschap was op Patmos van 96 tot 98 G.T.` | `Johannes schrijft ‘Openbaring’ tijdens zijn ballingschap op Patmos, 96-98 n.Chr.` | Lowercase `‘openbaring’` + tense clash (`schrijft` present / `was` past) |
| 76 | `buddha2` | Buddha alternatively c. 480-400 B.C.E. | `Boeddha alternatief c. 480-400 v.G.T.` | `Boeddha (alternatief: ca. 480-400 v.Chr.)` | Bare `alternatief` reads ungrammatically; `c.`/`v.G.T.` |
| 83 | `affliction` | 400-year affliction (Acts 7:6) – Ishmael 1913 B.C.E. | `400 jaar durende straf (Handelingen 7:6) – Ismaël 1913 v.G.T.` | `400-jarige onderdrukking (Handelingen 7:6) – Ismaël 1913 v.Chr.` | **`straf`** means "punishment" rather than oppression/affliction |
| 88 | `king_south` | Ptolemy I, II, III, IV (v11, 12), V (v15, 16) to the Battle of Actium 31 B.C.E. | `Ptolemaeus I, II, III, IV (v11, 12), V (v15, 16) naar de slag Actium 31 v.G.T.` | `Ptolemaeus I, II, III, IV (vs. 11, 12), V (vs. 15, 16) tot de Slag bij Actium, 31 v.Chr.` | **`naar`** instead of **`tot`**, missing `bij` in `slag Actium`, raw `(v11, 12)` |
| 96 | `time_of_end` | Presence of Christ, Conclusion of the system of things (Matthew 24:3), the last days (2 Timothy 3:1) | `Aanwezigheid van Christus, conclusie van het samenstel van dingen (Matteüs 24:3), de laatste dagen (2 Timotheüs 3:1)` | `Aanwezigheid van Christus, besluit van het samenstel van dingen (Mattheüs 24:3), de laatste dagen (2 Timotheüs 3:1)` | **`conclusie`** = "logical deduction"; NWT Matt 24:3 uses **`besluit`** (or *einde*) + **`Mattheüs`** |
| 101 | `affliction1` | 400-year affliction | `400 jaar toebrengen` | `400-jarige onderdrukking` | Leftover GT from old key `infliction1`: "to inflict 400 years" |
| 132 | `Angloamerica2` | The Anglo-American World Power is symbolized by the feet of iron mixed with clay in the prophecy in Daniel 2:33, 41-43 | `Anglo-Amerikaans wordt gesymboliseerd door de voeten van ijzer vermengd met klei in de profetie in Daniël 2:33, 41-43` | `De Anglo-Amerikaanse wereldmacht wordt gesymboliseerd door de voeten van ijzer vermengd met klei in de profetie in Daniël 2:33, 41-43` | Bare adjective `Anglo-Amerikaans`; missing noun **`wereldmacht`** *(or `Engels-Amerikaanse wereldmacht` — see NL-4)* |
| 137 | `sheep_goat` | Earth’s inhabitants are judged, separating sheep and goats (Matthew 25:31-33) | `De bewoners van de aarde worden geoordeeld, waarbij schapen en geiten worden gescheiden (Matteüs 25:31-33)` | `De bewoners van de aarde worden geoordeeld, waarbij schapen en bokken worden gescheiden (Mattheüs 25:31-33)` | Dutch NWT Matt 25:32 uses **`bokken`** (not `geiten`) and **`Mattheüs`** |
| 141 | `great_crowd` | A great crowd survives Armageddon (Revelation 7:9, 14; Psalm 37:9-11) | `Een grote schare overleeft Armageddon (Openbaring 7:9, 14; Psalm 37:9-11)` | `Een grote menigte overleeft Armageddon (Openbaring 7:9, 14; Psalm 37:9-11)` | Revised Dutch NWT Rev 7:9 uses **`grote menigte`** (older NBG/1984: `grote schare`) |
| 154 | `al-azhar` | Al-Azhar University established in Cairo | `De Al-Azhar Universiteit is gevestigd in Caïro` | `De Al-Azhar-universiteit opgericht in Caïro` | **`is gevestigd`** = "is located in" instead of **`opgericht`** ("established") + compound spelling |
| 159 | `xia-dynasty2` | c. 2070 – c. 1600 B.C.E.; era first alluded to during the Western Zhou period | `C. 2070 – ca. 1600 voor Christus; Er werd voor het eerst gezinspeeld tijdens de Westelijke Zhou-periode` | `ca. 2070 – ca. 1600 v.Chr.; tijdperk voor het eerst vermeld tijdens de Westelijke Zhou-periode` | Dropped subject *era* + awkward `gezinspeeld` ("insinuated"); `C.` / `voor Christus` |
| 165 | `daniel2_iron_c` | Iron legs from Daniel 2 | `IJzeren poten uit Daniel 2` | `IJzeren benen uit Daniël 2` | **`poten`** = **animal legs/paws** instead of human **`benen`**; missing diaeresis `Daniël` |

---

## 3. Untranslated English, Footnotes (`*_fn`) & JW NWT Proper-Name Alignments

### A. Historical Entries & Standalone Words

| Line | Key | English | Current `text` | Proposed Fix | Issue |
|---:|---|---|---|---|---|
| 79 | `hijrah` | Hijrah – Journey from Mecca to Medina, July 16, 622 | `Hijrah - Reis van Mekka naar Medina, 16 juli 622` | `Hidzjra – Reis van Mekka naar Medina, 16 juli 622` | English/Arabic `Hijrah` → standard Dutch **`Hidzjra`** |
| 106 | `Herodotus` | Herodotus c. 484–425 B.C.E., writes The Histories | `Herodotus c. 484 - ca. 425 voor Christus, schrijft The Histories` | `Herodotus ca. 484 – ca. 425 v.Chr., schrijft Historiën` | Untranslated `The Histories` → **`Historiën`** (`c.`/`voor Christus`) |
| 114 | `lachish_letters` | Lachish letters c. 590 B.C.E. | `Lachise brieven c. 590 v.G.T.` | `Brieven van Lachis, ca. 590 v.Chr.` | Non-existent Dutch adjective `Lachise`; JW Dutch NWT uses **`Lachis`** |
| 115 | `lachish_reliefs` | Lachish reliefs c. 681 B.C.E. | `Lachise reliëfs c. 681 v.G.T.` | `Reliëfs van Lachis, ca. 681 v.Chr.` | Non-existent Dutch adjective `Lachise`; JW Dutch NWT uses **`Lachis`** |
| 135 | `peace_security` | “Peace and security!” (1 Thessalonians 5:3, this is one possibility, QfR 26/2, 25/11) | `“Vrede en veiligheid!” (1 Tessalonicenzen 5:3, dit is één mogelijkheid, QfR 26/2, 25/11)` | `„Vrede en veiligheid!” (1 Thessalonicenzen 5:3, dit is één mogelijkheid, VvL 26/2, 25/11)` | Untranslated **`QfR`** (*Questions from Readers* → Dutch *Vragen van lezers* **`VvL`** — see NL-3); NWT **`1 Thessalonicenzen`** |
| 504 | `oxyrhynchus` | Oxyrhynchus Papyri | `Oxyrhynchus Papyri` | `Oxyrhynchus-papyri` | Untranslated English capitalization/spacing → Dutch **`Oxyrhynchus-papyri`** |
| 527 | `Genghis` | Genghis Khan | `Genghis Khan` | `Dzjengis Khan` | English spelling → standard Dutch **`Dzjengis Khan`** |
| 534 | `wulfila` | Wulfila Bible | `Wulfila Bijbel` | `Wulfila-bijbel` | English spacing/capitalization → Dutch compound **`Wulfila-bijbel`** |

### B. Biblical Proper Names & Footnotes (Verified on `jw.org/nl`)

All items below were verified directly against the online *Nieuwewereldvertaling (studie-uitgave)* on `jw.org/nl`:

| Line | Key | English | Current `text` | Proposed Fix | NWT Verification / Issue |
|---:|---|---|---|---|---|
| 207 | `Shamgar` | Shamgar | `Shamgar` | `Samgar` | NWT Judges 3:31: **`Samgar`** |
| 216 | `Samson` | Samson | `Samson` | `Simson` | NWT Judges 14: **`Simson`** |
| 220 | `Solomon` | Solomon | `Solomon` | `Salomo` | NWT 1 Kings: **`Salomo`** |
| 223 | `Ezra` | Ezra | `Esra` | `Ezra` | NWT book name is **`Ezra`** (already used at L352 `Ezra 4:9`) |
| 241 | `Haran` | Haran | `Haraan` | `Haran` | NWT Gen 11:27: **`Haran`** (typo/GT `Haraan`) |
| 242 | `Reumah` | Reumah | `Reuma` | `Reüma` | NWT Gen 22:24: **`Reüma`** (`Reuma` = "rheumatism" in Dutch!) |
| 270 | `Milcah1` | Uz, Buz, Kemuel, | `Uz, Buz, Kemuel,` | `Uz, Buz, Kemuël,` | NWT Gen 22:21: **`Kemuël`** |
| 272 | `Milcah3` | Pildash, Jidlaph | `Pildash, Jidlaph` | `Pildas, Jidlaf` | NWT Gen 22:22: **`Pildas, Jidlaf`** |
| 275 | `Tahash` | Tahash | `Tahash` | `Tahas` | NWT Gen 22:24: **`Tahas`** |
| 276 | `Maacah` | Maacah | `Maacha` | `Maächa` | NWT Gen 22:24: **`Maächa`** |
| 305 | `Kedemah` | Kedemah | `Kedema` | `Kedma` | NWT Gen 25:15: **`Kedma`** *(NWT 1984: `Kedema`)* |
| 308 | `Jokshan` | Jokshan | `Jokshan` | `Joksan` | NWT Gen 25:2: **`Joksan`** |
| 311 | `Ishbak` | Ishbak | `Isbak` | `Jisbak` | NWT Gen 25:2: **`Jisbak`** |
| 312 | `Shuah` | Shuah | `Shua` | `Suah` | NWT Gen 25:2: **`Suah`** |
| 315 | `Ham` | Ham | `Ham` | `Cham` | NWT 1 Chron 1:8 / Ps 105:23: **`Cham`** |
| 321 | `Girgashite` | Girgashite | `Gigashiet` | `Girgasiet` | Typo (dropped `r`); NWT 1 Chron 1:14: **`Girgasiet`** |
| 323 | `Arkite` | Arkite | `Arkite` | `Arkiet` | Untranslated English; NWT 1 Chron 1:15: **`Arkiet`** |
| 328 | `Cush` | Cush | `Kus` | `Kusch` | NWT 1 Chron 1:8: **`Kusch`** |
| 330 | `Mizraim` | Mizraim | `Mizraim` | `Mizraïm` | NWT 1 Chron 1:8: **`Mizraïm`** |
| 331 | `Casluh` | Casluh | `Casluh` | `Kasluhim` | NWT 1 Chron 1:12: **`Kasluhim`** *(or `Kasluh`)* |
| 340 | `Hazarmaveth` | Hazarmaveth | `Hazmareth` | `Hazarmaveth` | Corrupted spelling `Hazmareth`; NWT Gen 10:26: **`Hazarmaveth`** |
| 349 | `Ham_fn` | 1) Egyptians: Psalm 105:23 | `1) Egyptenaren: Psalmen 105:23` | `1) Egyptenaren: Psalm 105:23` | Plural `Psalmen` instead of singular **`Psalm 105:23`** (L141, L314 use `Psalm`) |
| 355 | `Cush_fn` | 7) Ethiopians [Cushites]: 2 Kings 19:9 | `7) Ethiopisch [Kushiet]: 2 Koningen 19:9` | `7) Ethiopiërs [Kuschieten]: 2 Koningen 19:9` | Adjective `Ethiopisch` + singular `Kushiet` instead of plural nouns |
| 368 | `Amorite_fn` | 19) Amorites: Judges 6:10 | `19) Amorieten: Richteren 6:10` | `19) Amorieten: Rechters 6:10` | Older `Richteren` → revised 2017 NWT **`Rechters`** |
| 373 | `Mehujael` | Mehujael | `Mehujael` | `Mehujaël` | NWT Gen 4:18: **`Mehujaël`** |
| 379 | `Naamah` | Naamah | `Naama` | `Naäma` | NWT Gen 4:22: **`Naäma`** *(or `Naëma`)* |
| 419 | `Zechariah` | Zechariah | `Zacharias` | `Zacharia` | NWT 2 Kings 15:8: **`Zacharia`** |
| 420 | `Shallum` | Shallum | `Schallum` | `Sallum` | German `Sch-` spelling left in; NWT 2 Kings 15:13: **`Sallum`** |

*(Note on `L424 Hoshea = Hosea` & `L425 Hosea = Hosea`: Confirmed on `jw.org/nl` that both King Hoshea in 2 Kings 17:1 and the prophet Hosea are spelled **`Hosea`** in Dutch NWT — not a copy-paste bug!)*

---

## 4. Era Markers, `c.`/`ca.`, Verse Markers & Bible Book Consistency

### A. Era Markers (`v.Chr.` / `n.Chr.` vs. `v.G.T.` / `G.T.`)
Lines `L4`–`L6` and `L457`–`L463` (`checked=True`, verified by Matthias) establish **`v.Chr.`** and **`n.Chr.`**, matching the current *Nieuwewereldvertaling (studie-uitgave)* on `jw.org/nl`. Unchecked rows currently mix **6 inconsistent systems**:
- **45 rows** use older **`v.G.T.` / `G.T.`** (L13–15, L20–21, L25–27, L29–30, L35, L38–42, L44–49, L59, L74–78, L80–81, L83, L88, L105, L108, L114–116, L145, L158, L161–162, L172–173, L467 — plus `L75` missing final period `v.G.T` and `L57` bare `29 GT`).
- **9 rows** leave untranslated English **`CE`** / **`BCE`**: `L31` (`1939–1945 CE`), `L36` (`49 CE`), `L37` (`49-52 CE`), `L51` (`405 CE`), `L85` (`490 BCE`/`480 BCE`), `L112` (`100 CE`), `L124` (`220-280 CE`), `L125` (`304-439 CE`), `L148` (`200 CE`), `L469` (`368-581 CE`), `L470` (`420-589 CE`) *(11 rows total!)*.
- **3 rows** spell out **`voor Christus`** / **`na Christus`**: `L73` (`1008 na Christus`), `L106` (`425 voor Christus`), `L159` (`1600 voor Christus`).
- **13 rows** drop the final period on **`v.Chr` / `n.Chr`**: `L43`, `L107`, `L109`–`L111`, `L113`, `L120`–`L123`, `L129`, `L466`, `L468`.
- **6 rows** gratuitously inject `G.T.` / `CE` even though the English source has **no era marker**: `L30` (`1914–1918 G.T.`), `L31` (`1939–1945 CE`), `L77` (`570-632 G.T.`), `L145` (`1206 – 1294 G.T.`), `L172` (`435 – 534 G.T.`), `L173` (`843 G.T.`). Recommend removing those extraneous markers (especially on WWI & WWII!).

### B. Circa (`c.` / `ca.`) & Verse (`(v5)` → `(vs. 5)`) Markers
- **Circa (`ca.`):** 20 rows use raw `c.` (`L37`–`L39`, `L51`, `L76`, `L77`, `L106`, `L109`–`L112`, `L114`–`L116`, `L148`, `L166`, `L171`), bare `c` (`L108`: `c 100`), or capitalized `C.` (`L120`, `L121`, `L159`, `L173`) instead of standard Dutch **`ca.`** (already used on `L35`, `L36`, `L40`, `L41`, `L75`, `L78`, `L130`).
- **Verse markers (`(vs. ...)`):** On `jw.org/nl`, **`vs.`** is standard for Bible verse (whereas `v.` means *voor*). Three rows retain raw English `(v...)`:
  - `L86` (`king_north`): `(v5)`, `(v10)`, `(v18, 19)`, `(v20)`, `(v21-24)` → **`(vs. 5)`**, **`(vs. 10)`**, **`(vs. 18, 19)`**, **`(vs. 20)`**, **`(vs. 21-24)`** *(also `Syrië tot` → `, Syrië, tot`)*
  - `L88` (`king_south`, also Sec 2): `(v11, 12)`, `(v15, 16)` → **`(vs. 11, 12)`**, **`(vs. 15, 16)`**
  - `L92` (`king_north2`): `(v28)`, `(v29)`, `(v30b)`, `(v31a)` → **`(vs. 28)`**, **`(vs. 29)`**, **`(vs. 30b)`**, **`(vs. 31a)`**

### C. Bible Book Naming Consistency (`jw.org/nl` NWT)
- `L179` (`tribulation`): `Marcus 13:19; Daniël 12:1; Matt 24:21, 22` → NWT **`Markus 13:19; Daniël 12:1; Mattheüs 24:21, 22`** (matches `L96`, `L137`, `L138` if standardized).
- `L82` (`joseph_sold`): `Gen 37:2` → **`Genesis 37:2`** (consistent with `L162 Genesis 45:11; 47:9`).

---

## 5. Grammar, Capitalization, Hyphenation & Typography

| Line | Key | Current `text` | Proposed Fix | Issue |
|---:|---|---|---|---|
| 32 | `30_year_war` | `Dertigjarige oorlog in Europa 1618-1648` | `Dertigjarige Oorlog in Europa 1618-1648` | Dutch historical war capitalization (`Oorlog`) |
| 47 | `event_jerusalem_rebuilt` | `De muur van Jeruzalem werd in 455 v.G.T. herbouwd.` | `Muur van Jeruzalem herbouwd 455 v.Chr.` | Full sentence + trailing period inconsistent with terse headline style of `L44`–`L46` |
| 56 | `king_james` | `King Jamesbijbel 1611` | `King James-bijbel 1611` | Missing hyphen in Dutch compound |
| 63 | `dead_sea_scrolls` | `Dode Zeerollen geschreven` | `Dode-Zeerollen geschreven` | Official Dutch / `jw.org/nl` spelling (`Dode-Zeerollen`) |
| 68–70 | `new_world_translation1`/`2`, `cold_war` | Mixed `„...”`, `‘...’`, `“...”` | Standardize to Dutch `„...”` (or `‘...’`) | File mixes 3 quotation styles (`„...”` L68; `‘...’` L69, L70, L74; `“...”` L58, L65, L135) |
| 73 | `leningrad_codex` | `Leningrad Codex geschreven in Caïro in 1008 na Christus` | `Codex van Leningrad geschreven in Caïro in 1008 n.Chr.` | English word order `Leningrad Codex` + `na Christus` |
| 99 | `notre-dame` | `Notre Dame de Paris, gebouwd tussen 1163 en 1260` | `Notre-Dame de Paris, gebouwd 1163-1260` | Missing hyphen in `Notre-Dame` |
| 102 | `Lots_wife` | `Lot's vrouw` | `Lots vrouw` | Invalid English apostrophe in Dutch possessive (`Lots`, no apostrophe) |
| 105 | `rosetta` | `Rosetta-steen 196 v.G.T.` | `Steen van Rosetta 196 v.Chr.` | Standard Dutch name `Steen van Rosetta` |
| 116 | `mesha_stele` | `Mesha Stele (Moabitische steen) c. 840 v.G.T.` | `Stele van Mesha (Moabitische steen) ca. 840 v.Chr.` | English capitalization/spacing `Mesha Stele` |
| 131 | `siloam-tunnel` | `Hizkia breidt de Siloam-tunnel uit` | `Hizkia breidt de Siloamtunnel uit` | Unnecessary hyphen; `jw.org/nl` uses **`Siloamtunnel`** |
| 175 | `100_years_war` | `Honderdjarige oorlog 1337 – 1453` | `Honderdjarige Oorlog 1337 – 1453` | Dutch historical war capitalization (`Oorlog`) |
| 176 | `black_death` | `Zwarte dood 1346-1353` | `Zwarte Dood 1346-1353` | Dutch historical period capitalization (`Zwarte Dood`) |
| 410 | `Ahaz` | `'Achaz '` *(checked=True)* | `'Achaz'` | Trailing space |
| 525, 538, 540 | `byzantine_empire_c`, `seljuk_empire_c`, `lombard_c` | `Byzantijnse rijk`, `Seltsjoekse rijk`, `Lombardisch koninkrijk` | `Byzantijnse Rijk`, `Seltsjoekse Rijk`, `Lombardisch Koninkrijk` | Inconsistent capitalization vs `Ottomaanse Rijk` (L526), `Heilige Roomse Rijk` (L144), `Mongoolse Rijk` (L145) |

---

## Questions Before Applying Changes

1. **NL-1 (Unambiguous fixes):** Apply all unambiguous fixes in Sections 1–3 & 5 (active-voice baptisms `L15`/`L59` + dropped `70`, dropped `Debora, Jaël` on `L208`, homonyms `Job`/`Lot`/`Milcah`/`Gad`/`Lud`/`Song`/`Lê`, missing cuneiform space on `L152`, `to` → `tot` on `L11`, `juryleden` → `rechters` on `L22`, `poten` → `benen` on `L165`, `conclusie` → `besluit` on `L96`, `straf`/`toebrengen` → `onderdrukking` on `L83`/`L101`, `geiten` → `bokken` on `L137`, `grote schare` → `grote menigte` on `L141`, footnotes `L349`/`L355`/`L368`, trailing space on `L410`, and Dutch spelling/typography)?
2. **NL-2 (Era marker convention):** `checked=True` rows (`L4`–`L6`, `L457`–`L463`) and the online *Nieuwewereldvertaling* on `jw.org/nl` use **`v.Chr.`** / **`n.Chr.`**, while 45 unchecked rows use older **`v.G.T.` / `G.T.`** (and 27 rows use `CE`, `BCE`, `voor/na Christus`, or periodless `v.Chr`/`n.Chr`). Should we standardize all era markers to **`v.Chr.`** / **`n.Chr.`** (or prefer `v.G.T.` / `G.T.`), and remove the gratuitous `G.T.`/`CE` added to `L30`, `L31`, `L77`, `L145`, `L172`, `L173` where the English source has none?
3. **NL-3 (Circa, verse & `QfR` abbreviations):** Standardize all 20 raw `c.`/`c`/`C.` markers to Dutch **`ca.`**, expand `(v5)`/`(v11, 12)`/`(v28)`/`(v30b)` in `L86`, `L88`, `L92` to **`(vs. 5)`** / **`(vs. 11, 12)`** (matching `jw.org/nl`), and localize `QfR 26/2, 25/11` in `L135` to **`VvL 26/2, 25/11`** (*Vragen van lezers*) or keep `QfR`?
4. **NL-4 (JW Dutch NWT proper & book names + Anglo-America phrasing):** Align all unchecked Bible names and book spellings in Section 3B & 4C with the 2017 *Nieuwewereldvertaling* (`Samgar`, `Simson`, `Salomo`, `Ezra`, `Haran`, `Reüma`, `Cham`, `Girgasiet`, `Arkiet`, `Kusch`, `Mizraïm`, `Kasluhim`, `Hazarmaveth`, `Zacharia`, `Sallum`, `Mattheüs`, `1 Thessalonicenzen`, `Markus`, `Rechters`), and standardize `L132` as **`De Anglo-Amerikaanse wereldmacht`** (matching `L90`) or **`De Engels-Amerikaanse wereldmacht`** (matching `jw.org/nl` and `L455`–`L456`)?
