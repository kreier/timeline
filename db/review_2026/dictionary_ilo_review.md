# Audit & Proposed Fixes for `db/dictionary_ilo.csv` (Branch `6.12`)

## Applied Status (2026-12-02, branch `6.12`)

- **Updated active rows:** **185** (out of 539 active rows; 0 `deprecated` rows, 0 header rows, and 0 non-`text` columns modified).
- **Structural & integrity verification:** 573 lines (1 header + 572 data rows), 15 columns per row, LF (`\n`) line endings, 3/3 Sumerian cuneiform parity (`gilgamesh` L117, `ur3` L151, `hammurabi` L152), `Barak` (L208) restored to `Barak, Debora, Jael`, intentional layout tricks preserved (`L18`–`L19` `years_age`/`age_kings`, `L455`–`L456` VSO split), and 0 accidental leftovers (`c.`/`c`, compact `(b5)`, broken eras, trailing ` .`, ZWSP/NFD).
- **Confirmed conventions applied:**
  - **ILO-1:** Applied all fixes across Sections 1–3 & 5 (including all 72 trailing ` .` artifacts and all 20 footnotes `1)`–`20)`).
  - **ILO-2:** Localized all 29 circa markers (`c.`/`c`) to `agarup` and expanded `(b5)` verse markers on L86, L88, and L92 to `(b. 5)` style.
  - **ILO-3:** Stripped redundant `K.P.` on L30 (`ww1`: `Gubat Sangalubongan I – 1914–1918`) while keeping `K.P.` on L77 (`mohammed`) and L145 (`mongol_empire`) for disambiguation.
  - **ILO-4:** Standardized biblical names to current JW Iloko NWT across both unchecked Genesis 4/10/11 & prophet/apostle rows (`Het`, `Cus`, `Assur`, `Jafet`, `Selef`, `Jera`, `Dicla, Obal`, `Seba, Ofir`, `Havila`, `Jobab`, `Matusael`, `Zilla`, `Tubal-cain`, `Naama`, `Hageo`, `Zorobabel`, `Ezekiel`, `Aramid`) and `checked=True` Kings rows (`Roboam` L380, `Josafat` L383, `Joacaz` L400/L415, `Acaz` L410).

## Summary of Findings

Out of **539 active translatable rows** (572 data rows total, 33 `deprecated`) in [dictionary_ilo.csv](../dictionary_ilo.csv), **168** are marked `checked=True` (mainly core era markers `K.K.P.` / `K.P.`, months/days/years, judges, kings, prophets, and empire date ranges). Across the remaining 371 unchecked rows — plus 5 `checked=True` rows with dropped content or spacing typos (L46, L47, L51, L58, L66, L68) — **172 active rows** contain critical dropped content, directional/factual inversions, Google Translate blunders, untranslated English demonyms and phrases, broken era/circa markers, JW Iloko NWT inconsistencies, and mechanical trailing ` .` artifacts.

All structural checks passed: 573 lines (header + 572 data rows), 15 columns per row, LF line endings, zero invisible/ZWSP characters (`\u200b`, `\ufeff`, `\u200c`, `\u200d`), zero NFD decomposed characters, zero cross-script homoglyphs, and byte-for-byte Sumerian cuneiform parity on L117, L151, and L152. Intentional layout constructs — L18–L19 (`years_age` `iti edad a` + `age_kings` space) and the VSO split across L455–L456 (`daniel2_11` / `daniel2_12`) — are respected and preserved.

| Issue Category | Flagged Active Rows | Key Examples |
|---|---:|---|
| **1. Critical factual, dropped-content & missing-era bugs** | 17 | `Barak` (L208): **dropped Debora & Jael**; `xia-dynasty2` (L159): **`Abagatan a Zhou`** ("Southern Zhou" instead of **Western Zhou** `Laud a Zhou`); `daniel2_iron_c` (L165): **`saka`** ("feet") instead of **`gurong`** ("legs"); `holy_roman_empire_c` (L144): **dropped `Nasantuan` ("Holy")** twice; `event_temple_rebuilt` (L46) & `event_jerusalem_rebuilt` (L47): **dropped `K.K.P.`** & `manen`; `ransom` (L58): **dropped `Daniel 9:27`**; `new_world_translation1`/`2` (L68–69): **dropped clauses**; `affliction` (L83) & `gonghe` (L129): **dropped `K.K.P.`**; `affliction1` (L101): **dropped `a tawen`** ("400 afflictions"!); `event_1914` (L49): **dropped `Pagarian` ("Kingdom")** + typo `rugin`; `Schammah` (L282): German `Sch-` spelling; `Hazarmaveth` (L340): typo `Hazarmareto` |
| **2. Severe Google Translate blunders** | 19 | `69weeks` (L15): **`Nagbautisar`** (active = "Jesus baptized [someone]" vs passive **`Nabautisaran`**); `Teman_fn` (L361): **`trabaho 42:7`** (`Job` → "work/employment"!); `lachish_letters` (L114): **`Dagiti letra ti Lakis`** ("alphabet letters" vs JW **`Dagiti surat ti Lakis`**); `vandals`/`vandals_c` (L172, L539): lowercase **`bandal`** ("hoodlums"); `buddha2` (L76): **`Alternatibo a Buddha`** ("an alternative Buddha"); `time_of_end` (L96): added `Sinyales ti` ("Sign of"); `temple1` (L14) & `event_destruction_samaria` (L44): personal markers `ken Ziv` / `ni Asiria`; `aleppo_codex` (L171): `ALEPPO CODEX c. 920 nga .`; `100_years_war` (L175): English possessive `Tawen’`; `Cush_fn` (L355), `Amalek_fn` (L360), `Jebusite_fn` (L364), `Lud_fn` (L366), `Amorite_fn` (L368): wrong demonyms & non-NWT book titles (`Dagiti Ukom`, `1 Dagiti kronika`) |
| **3. Untranslated English, footnotes (`*_fn`) & foreign proper names** | 39 | `exile2` (L28): **`Exile`**; `affliction2` (L465): **`Acts 7:6`** (`Aramid 7:6`); `king_south2` (L90): **`Anglo-American World Power`**; `dead_sea_scrolls` (L63): **`Dead Sea Scroll`**; `mesha_stele` (L116): **`Mesha Stele (Moabite stone)`**; `Abbasid_c` (L531): **`Abbasid Caliphate`**; `Ephraim` (L264): **`and Ephraim)`**; `gilgamesh` (L117) & `ur3` (L151): untranslated `and` / `Dynasty`; `columbus` (L60): `pre-columbian period jay Americas`; **10 Genesis 10 demonyms** (L318–L327: `Jebusite`, `Amorite`, `Girgashite`, `HIVITE`, `Arkite`, `Sinite`, `Arvadite`, `Zamarite`, `Hamathite`, `Heth`); **6 remaining footnotes** (L350–L351, L356–L357, L359, L369 incl. `HIVITE [GIBEON]`, `Midianite`, `Numero`) |
| **4. Era markers, `c.` / `agarup`, verse markers & JW NWT consistency** | 39 | Non-standard eras: `1914 C.E.` (L29), `AD 1008` (L73), `840 B.C.E.` (L116), missing dot `K.K.P` (L43, L75); **29 rows** with raw Latin `c.` or bare `c` (L35–41, L51, L75–78, L106, L108–112, L114–116, L120–121, L130, L148, L159, L166, L171, L173) vs Iloko **`agarup`**; verse markers `(b5)`/`(b10)` (L86, L88, L92); JW NWT spellings (`Ezequiel` vs `Ezekiel` L136; `Haggeo` → `Hageo` L235; `Zerubabel` → `Zorobabel` L236; `Asshur` → `Assur` L333; `Methushael` L374, `Zillah`/`Tubal-Cain`/`Naamah` L377–379) |
| **5. Grammar, capitalization, orthography & typographical cleanup** | 58 | **72 total rows** (many also in Categories 1–4; 39 solely here) end with a stray **` .`** (`space + period`) across L45, L166–178, L291, L299–300, L315–348, L356–357, L366, L369–379, L534–540; `Panaka`/`panaka-` prefix typos (`pannaka-`, L26, L61); missing spaces (`tiBiblia` L51, `tiAl` L154); unclosed parenthesis `(Gen 45:11; 47:9` (L162); typos `Arin` (L163–164), `Codex Sinaitcus` (L62), `imperio ti inca` (L528), `Al Ghazali` (L533); lowercase starts (L27, L97, L100, L148) |

---

## 1. Critical Factual, Dropped-Content & Missing-Era Bugs

| Line | Key | English | Current `text` | Proposed Fix | Issue |
|---:|---|---|---|---|---|
| 4 | `pdf_subject` | Timeline of human history from 4000 B.C.E. to present | `Timeline ti sangatauan` | `Timeline ti pakasaritaan ti tao manipud 4000 K.K.P. agingga ita` | Truncated (dropped date span `4000 B.C.E. to present` and `human history`) |
| 46 | `event_temple_rebuilt` *(checked=True)* | Temple in Jerusalem rebuilt 515 B.C.E. | `Naibangon ti templo - Jerusalem idi 515` | `Naibangon manen ti templo idiay Jerusalem idi 515 K.K.P.` | **Dropped `K.K.P.`** (`B.C.E.`) and `manen` ("rebuilt") |
| 47 | `event_jerusalem_rebuilt` *(checked=True)* | Jerusalem wall rebuilt 455 B.C.E. | `Naibangon ti pader - Jerusalem idi 455` | `Naibangon manen ti pader ti Jerusalem idi 455 K.K.P.` | **Dropped `K.K.P.`** (`B.C.E.`) and `manen` ("rebuilt") |
| 49 | `event_1914` *(checked=True)* | End of the time of the nations (Luke 21:24), God’s Kingdom starts to rule in heaven 1914 C.E. | `Ngudo ti panawen ti nasnasion (Lucas 21:24), rugin ti turay ti Dios idiay langit 1914 K.P.` | `Ngudo ti panawen dagiti nasion (Lucas 21:24), mangrugin nga agturay ti Pagarian ti Dios idiay langit 1914 K.P.` | **Dropped `Pagarian` ("Kingdom")**; colloquial/typo `rugin` instead of `mangrugin nga agturay` |
| 58 | `ransom` *(checked=True)* | Middle of week “sacrifice to cease” Daniel 9:27 | `kagudua iti makalawas “panagsardeng ti panagdaton”` | `Kagudua ti lawas “agsardeng ti panagdaton” Daniel 9:27` | **Dropped `Daniel 9:27`** + lowercase start |
| 68 | `new_world_translation1` *(checked=True)* | “New World Translation of the Holy Scriptures” released in Manchester, England on June 18, 1960, reintroduces the name Jehovah in many parts of the Bible | `“Baro a Lubong a Patarus ti Nasantuan a Kasuratan” a nairuar idiay Manchester, England idi Hunio 18, 1960` | `“Baro a Lubong a Patarus ti Nasantuan a Kasuratan” a nairuar idiay Manchester, England idi Hunio 18, 1960, nga insublina ti nagan a Jehova iti adu a paset ti Biblia` | **Dropped second clause** (`reintroduces the name Jehovah in many parts of the Bible`) |
| 69 | `new_world_translation2` | Revised “New World Translation of the Holy Scriptures” released at annual meeting 2013, optimized to be used digitally and online | `Narebisar a “Baro a Lubong a Patarus ti Nasantuan a Kasuratan” a nairuar iti tinawen a miting 2013` | `Nairuar ti narebisar a “Baro a Lubong a Patarus ti Nasantuan a Kasuratan” iti tinawen a miting idi 2013, a nadisenio tapno mausar iti digital ken online` | **Dropped second clause** (`optimized to be used digitally and online`) |
| 83 | `affliction` | 400-year affliction (Acts 7:6) – Ishmael 1913 B.C.E. | `400 a tawen a pannagrigat (Aramid 7:6) – Ismael 1913` | `400 a tawen a pannakaparigat (Aramid 7:6) – Ismael 1913 K.K.P.` | **Dropped `K.K.P.`** (`B.C.E.`); JW Iloko Aramid 7:6 uses `parigatento` (`pannakaparigat`) |
| 101 | `affliction1` | 400-year affliction | `400 a panagrigat` | `400 a tawen a pannakaparigat` | **Dropped `a tawen`** ("400 afflictions" instead of "400-year affliction"!) |
| 129 | `gonghe` | Gonghe Regency 841-828 B.C.E. | `Gonghe -Nasuspendi ti turay 841-828` | `Rehensia a Gonghe 841-828 K.K.P.` *(or `Panagturay a Gonghe 841-828 K.K.P.`)* | **Dropped `K.K.P.`** + mistranslated `Regency` as `Nasuspendi ti turay` ("suspended rule") |
| 144 | `holy_roman_empire_c` | Holy Roman Empire – known as Holy Roman Empire of the German Nation after 1512 | `Imperio ti Roma – kalpasan ti 1512 Imperio ti Romano nga kadwa ti nasion ti Aleman` | `Nasantuan nga Imperio a Romano – naam-ammuan kas Nasantuan nga Imperio a Romano ti Nasion nga Aleman kalpasan ti 1512` | **Dropped `Nasantuan` ("Holy")** from both occurrences |
| 159 | `xia-dynasty2` | c. 2070 – c. 1600 B.C.E.; era first alluded to during the Western Zhou period | `c. 2070 – c. 1600 K.K.P.; Panawen a naipakdaar idi kapanawenan ti Abagatan a Zhou` | `agarup 2070 – agarup 1600 K.K.P.; panawen a damo a nadakamat idi kapanawenan ti Laud a Zhou` | **Wrong cardinal direction:** `Abagatan a Zhou` = **Southern Zhou** instead of **Western Zhou (`Laud a Zhou`)**; `naipakdaar` ("proclaimed") → `nadakamat` |
| 165 | `daniel2_iron_c` | Iron legs from Daniel 2 | `Landok a saka- Daniel 2` | `Dagiti landok a gurong – Daniel 2` | **Wrong body part:** `saka` = **"feet"** instead of JW Iloko NWT Daniel 2:33 **`gurong`** ("legs") |
| 180 | `timeline_created` | This timeline was created in 2023, the hottest year in human history and the last 125,000 years | `Naaramid daytoy a timeline idi 2023, ti kabaraan a tawen iti napalabas a 125,000 a taw-tawen` | `Naaramid daytoy a timeline idi 2023, ti kapudotan a tawen iti pakasaritaan ti tao ken iti napalabas a 125,000 a tawen` | **Dropped `in human history`** (`iti pakasaritaan ti tao`); non-standard `taw-tawen` |
| 208 | `Barak` | Barak, Deborah, Jael | `Barak` | `Barak, Debora, Jael` | **Dropped Debora and Jael** (all three confirmed on `jw.org/ilo`) |
| 282 | `Shammah` | Shammah | `Schammah` | `Shammah` | German `Sch-` spelling left in; JW Iloko NWT (1 Cronicas 1:37) uses **`Shammah`** |
| 340 | `Hazarmaveth` | Hazarmaveth | `Hazarmareto .` | `Hazarmavet` | Typo/corrupted spelling (`Hazarmareto`) + trailing ` .`; JW Iloko NWT (Genesis 10:26) uses **`Hazarmavet`** |

---

## 2. Severe Google Translate Blunders

| Line | Key | English | Current `text` | Proposed Fix | Issue |
|---:|---|---|---|---|---|
| 14 | `temple1` | Nisan 1513 B.C.E. to Ziv 1034 B.C.E. | `Nisan 1513 K.K.P. agingga ken Ziv 1034 K.K.P.` | `Nisan 1513 K.K.P. agingga iti Ziv 1034 K.K.P.` | Personal oblique marker **`ken`** treats the month `Ziv` as a person's name instead of **`iti`** |
| 15 | `69weeks` | Jesus baptized autumn 29 C.E. | `Nagbautisar ni Jesus idi Otonio 29 K.P.` | `Nabautisaran ni Jesus idi otonio 29 K.P.` | **Active voice `Nagbautisar`** = "Jesus baptized [someone]" instead of passive **`Nabautisaran`** (confirmed `jw.org/ilo`) |
| 23 | `temple2` | 479 years until the temple construction – 1 Kings 6:1 | `479 a tawen sakbay maibangon ti templo – 1 Ar-ari 6:1` | `479 a tawen agingga iti pannakaibangon ti templo – 1 Ar-ari 6:1` | `sakbay` ("before") instead of `agingga iti pannakaibangon` ("until construction") |
| 44 | `event_destruction_samaria` | Destruction of Samaria 740 B.C.E. by Assyria | `Pannakadadael ti Samaria 740 K.K.P. ni Asiria` | `Pannakadadael ti Samaria idi 740 K.K.P. babaen ti Asiria` | Missing `babaen ti` ("by"); personal marker `ni` treats Assyria as a person |
| 76 | `buddha2` | Buddha alternatively c. 480-400 B.C.E. | `Alternatibo a Buddha c. 480-400 K.K.P.` | `Buddha, iti sabali a pattapatta, agarup 480-400 K.K.P.` | Reads **"An alternative Buddha"** instead of alternative dating |
| 96 | `time_of_end` | Presence of Christ, Conclusion of the system of things (Matthew 24:3), the last days (2 Timothy 3:1) | `Sinyales ti Kaadda ti Cristo, Ngudo ti sistema ti bambanag (Mateo 24:3), maudi nga al-aldaw (2 Timoteo 3:1)` | `Kaadda ni Cristo, Panungpalan ti sistema ti bambanag (Mateo 24:3), dagiti maudi nga al-aldaw (2 Timoteo 3:1)` | Added **`Sinyales ti`** ("Sign of", not in English) + `ti Cristo` instead of personal `ni Cristo` |
| 114 | `lachish_letters` | Lachish letters c. 590 B.C.E. | `Dagiti letra ti Lakis c. 590 K.K.P.` | `Dagiti surat ti Lakis agarup 590 K.K.P.` | **`letra`** = "alphabet characters" instead of JW Iloko **`Dagiti surat ti Lakis`** ("correspondence/letters") |
| 132 | `Angloamerica2` | The Anglo-American World Power is symbolized by the feet of iron mixed with clay in the prophecy in Daniel 2:33, 41-43 | `Ti Anglo-American ket nailadawan babaen kadagiti saka ti landok a nalaokan iti damili iti padto iti Daniel 2:33, 41-43` | `Ti Anglo-Amerikano a Pannakabalin ti Lubong ket iladawan dagiti saka a landok a nalaokan iti pila iti padto iti Daniel 2:33, 41-43` | Truncated `World Power` (`Pannakabalin ti Lubong`); JW Iloko NWT Daniel 2:33 uses **`pila`** ("clay") |
| 158 | `maya_calendar` | Calculated beginning of Maya calendar August 11, 3114 B.C.E. | `Naisukto a rugianan ti Maya a Kalendaryo - Augosto 11, 3114 K.K.P.` | `Nakarkulo a pangrugian ti kalendario a Maya – Agosto 11, 3114 K.K.P.` | Garbled **`Naisukto`** ("inserted/hooked") + misspelled `Augosto` (`Agosto`) |
| 171 | `aleppo_codex` | Aleppo Codex c. 920 | `ALEPPO CODEX c. 920 nga .` | `Codex ti Aleppo agarup 920` *(or `Aleppo Codex agarup 920`)* | ALL CAPS + garbled hanging linker **`nga`** + trailing ` .` |
| 172 | `vandals` | Kingdom of the Vandals and Alans 435 – 534 | `Pagarian dagiti bandal ken Alans 435 – 534 .` | `Pagarian dagiti Vandalo ken Alano 435 – 534` | Lowercase **`bandal`** = modern "vandals/hoodlums" + untranslated `Alans` + trailing ` .` |
| 175 | `100_years_war` | Hundred Years’ War 1337 – 1453 | `Sangagasut a Tawen’ a Gubat 1337 – 1453 .` | `Gubat ti Sangagasut a Tawen 1337 – 1453` | Literal English possessive apostrophe **`Tawen’`** + trailing ` .` |
| 355 | `Cush_fn` | 7) Ethiopians [Cushites]: 2 Kings 19:9 | `7) Etiopia [Cushite]: 2 Ar-ari 19:9.` | `7) Dagiti Etiope [Cusita]: 2 Ar-ari 19:9` | Country **`Etiopia`** instead of people `Dagiti Etiope` + untranslated `[Cushite]` (`Cusita`, confirmed `jw.org/ilo`) |
| 360 | `Amalek_fn` | 12) Amalekites: 1 Samuel 15:2 | `12) Dagiti Amaleta: 1 Samuel 15:2.` | `12) Dagiti Amalecita: 1 Samuel 15:2` | Corrupted/truncated demonym `Amaleta` instead of JW Iloko **`Dagiti Amalecita`** |
| 361 | `Teman_fn` | 13) Temanites: Job 42:7 | `13) Dagiti Temanite: trabaho 42:7.` | `13) Dagiti Temanita: Job 42:7` | **`Job` mistranslated as `trabaho` ("work/employment")!** + untranslated `Temanite` |
| 364 | `Jebusite_fn` | 16) Jebusites: Joshua 15:63 | `16) Dagiti Jebusito: Josue 15:63.` | `16) Dagiti Jebuseo: Josue 15:63` | Pseudo-Spanish `-ito` (`Jebusito`) instead of JW Iloko NWT **`Dagiti Jebuseo`** |
| 366 | `Lud_fn` | 17) Lydians: 1 Chronicles 1:17 | `17) Dagiti Lidiano: 1 Dagiti kronika 1:17 .` | `17) Dagiti Lidio: 1 Cronicas 1:17` *(or `Dagiti Lidiano`)* | Calqued book title `1 Dagiti kronika` instead of JW Iloko NWT **`1 Cronicas`** + trailing ` .` |
| 368 | `Amorite_fn` | 19) Amorites: Judges 6:10 | `19) Dagiti Amorite: Dagiti Ukom 6:10.` | `19) Dagiti Amoreo: Uk-ukom 6:10` | Untranslated `Amorite` (JW **`Amoreo`**) + non-NWT book title `Dagiti Ukom` instead of **`Uk-ukom`** |
| 539 | `vandals_c` | Vandals | `Dagiti bandal .` | `Dagiti Vandalo` | Lowercase **`bandal`** ("hoodlums") + trailing ` .` |

---

## 3. Untranslated English, Footnotes (`*_fn`) & Foreign Proper Names

### A. Standalone Entries, Genealogies & Historical Figures (23 rows)

| Line | Key | English | Current `text` | Proposed Fix | Issue |
|---:|---|---|---|---|---|
| 3 | `pdf_title` | 6,000 Years of Human History — A Timeline | `Ti panaka-iladawan ti 6000 a tawen a pakasaritaan ti tao` | `6,000 a Tawen ti Pakasaritaan ti Tao — Maysa a Timeline` | Outdated phrasing (`Ti panaka-iladawan` = "An illustration of"); `6000` → `6,000`; dropped subtitle |
| 28 | `exile2` | Exile | `Exile` | `Pannakaidestiero` | **Untranslated English** |
| 60 | `columbus` | End of the pre-Columbian period in the Americas 1492 | `Ngudo ti pre-columbian period jay Americas 1492` | `Panagngudo ti panawen sakbay ni Columbus idiay America 1492` | Untranslated `pre-columbian period`, colloquial `jay`, untranslated `Americas` |
| 63 | `dead_sea_scrolls` | Dead Sea Scrolls written | `Naisurat ti Dead Sea Scroll` | `Naisurat dagiti Lukot ti Natay a Baybay` | Untranslated English + singular `Scroll` |
| 79 | `hijrah` | Hijrah – Journey from Mecca to Medina, July 16, 622 | `Hijrah - Panagdaliasat Mecca – Medina 16 Hulio 622` | `Hijrah – Panagdaliasat manipud Mecca agturong Medina, Hulio 16, 622` | Missing preposition `manipud` ("from") |
| 90 | `king_south2` | British Empire 1870, Anglo-American World Power since 1914 | `Imperio ti Britania 1870, Anglo-American World Power manipud idi 1914` | `Imperio ti Britania 1870, Anglo-Amerikano a Pannakabalin ti Lubong manipud idi 1914` | **Untranslated English `Anglo-American World Power`** |
| 105 | `rosetta` | Rosetta stone 196 B.C.E. | `Rosetta stone 196 K.K.P.` | `Bato a Rosetta 196 K.K.P.` | Untranslated `stone` |
| 116 | `mesha_stele` | Mesha Stele (Moabite stone) c. 840 B.C.E. | `Mesha Stele (Moabite stone) c. 840 B.C.E.` | `Estela ni Mesa (bato dagiti Moabita) agarup 840 K.K.P.` | **Completely untranslated English** + `B.C.E.` |
| 117 | `gilgamesh` | Gilgamesh and Aga 𒇽𒆥𒄄𒀀𒀝𒂵 | `Gilgamesh and Aga 𒇽𒆥𒄄𒀀𒀝𒂵` | `Gilgamesh ken Aga 𒇽𒆥𒄄𒀀𒀝𒂵` | Untranslated `and` (preserve cuneiform signs verbatim) |
| 151 | `ur3` | Ur III Dynasty 𒋀𒀕𒆠 | `Ur III Dynasty 𒋀𒀕𒆠` | `Dinastia nga Ur III 𒋀𒀕𒆠` | Untranslated `Dynasty` (preserve cuneiform signs verbatim) |
| 154 | `al-azhar` | Al-Azhar University established in Cairo | `Naipatakdet tiAl Azhar University idiay Cairo` | `Naipasdek ti Unibersidad ti Al-Azhar idiay Cairo` | Untranslated `University`, missing space `tiAl`, typo `Naipatakdet` |
| 161 | `tres_zapotes` | September 3rd, 32 B.C.E. | `Septembre 3rd, 32 K.K.P.` | `Setiembre 3, 32 K.K.P.` | English ordinal `3rd` + typo `Septembre` |
| 263 | `Manasseh2` | (Manasseh | `(Manasseh` | `(Manases` | English spelling (L412 `Manasseh` uses `Manases`) |
| 264 | `Ephraim` | and Ephraim) | `and Ephraim)` | `ken Efraim)` | **Untranslated `and`** + English `Ephraim` |
| 465 | `affliction2` | Acts 7:6 | `Acts 7:6` | `Aramid 7:6` | **Untranslated English book name** (`Aramid` matches L80, L83) |
| 504 | `oxyrhynchus` | Oxyrhynchus Papyri | `Papiro ti Oxyrhynchus` | `Dagiti Papiro ti Oxyrhynchus` | Singular `Papiro` for plural `Papyri` |
| 525 | `byzantine_empire_c` | Byzantine Empire | `Imperio ti Byzantine` | `Imperio a Bizantino` | Untranslated English `Byzantine` |
| 526 | `ottoman_empire_c` | Ottoman Empire | `Imperyio ti Ottoman` | `Imperio nga Otomano` | Typo `Imperyio` + English `Ottoman` |
| 531 | `Abbasid_c` | Abbasid Caliphate | `Abbasid Caliphate` | `Kalipato nga Abbasid` | **Completely untranslated English** |
| 535 | `tran_dynasty_c` | Trần dynasty | `Trần Dinastia .` | `Dinastia a Trần` | English noun-adj word order + trailing ` .` |
| 536 | `le_dynasty_c` | Lê dynasty | `Lê Dinastia .` | `Dinastia a Lê` | English noun-adj word order + trailing ` .` |
| 537 | `revival_le_dynasty_c` | Trịnh lords and Nguyễn lords | `Trịnh Lords ken Nguyễn Lords .` | `Dagiti appo a Trịnh ken dagiti appo a Nguyễn` | Untranslated `Lords` + trailing ` .` |
| 540 | `lombard_c` | Lombard Kingdom | `Pagarian ti Lombard .` | `Pagarian dagiti Lombardo` | Untranslated `Lombard` + trailing ` .` |

### B. Untranslated Genesis 10 Canaanite Names & Demonyms (10 rows: L318–L327)

Verified directly in Iloko NWT **Genesis 10:15-16** (*"Ni Canaan ti ama ni Sidon, ti inauna, ken ni **Het**, kasta met dagiti **Jebuseo, Amoreo, Girgaseo, Heveo, Arkeo, Sineo, Arvadeo, Zemareo, ken Hamateo**"*): all 10 rows were left in English (with trailing ` .`):

| Line | Key | Current `text` | JW Iloko NWT Fix |
|---:|---|---|---|
| 318 | `Heth` | `Heth .` | `Het` |
| 319 | `Jebusite` | `Jebusite .` | `Jebuseo` |
| 320 | `Amorite` | `Amorite .` | `Amoreo` |
| 321 | `Girgashite` | `Girgashite .` | `Girgaseo` |
| 322 | `Hivite` | `HIVITE .` | `Heveo` |
| 323 | `Arkite` | `Arkite .` | `Arkeo` |
| 324 | `Sinite` | `Sinite .` | `Sineo` |
| 325 | `Arvadite` | `Arvadite .` | `Arvadeo` |
| 326 | `Zemarite` | `Zamarite .` | `Zemareo` |
| 327 | `Hamathite` | `Hamathite .` | `Hamateo` |

### C. Remaining Footnotes with Untranslated Terms / Non-NWT Books (6 rows; 6 others in Section 2)

| Line | Key | Current `text` | Proposed Fix | Issues |
|---:|---|---|---|---|
| 350 | `Canaan_fn` | `2) Dagiti Canaanita: Josue 13:3.` | `2) Dagiti Cananeo: Josue 13:3` *(or `Dagiti Canaanita`)* | JW Iloko uses `Cananeo`; added trailing `.` |
| 351 | `Aram_fn` | `3) Dagiti Arameano: Oseas 12:12.` | `3) Dagiti Arameo: Oseas 12:12` | JW Iloko uses `Arameo`; added trailing `.` |
| 356 | `Edom_fn` | `8) Dagiti Edomita: Numero 20:14-17 .` | `8) Dagiti Edomita: Numeros 20:14-17` | JW Iloko NWT book is **`Numeros`** (not `Numero`) + trailing ` .` |
| 357 | `Moab_fn` | `9) Dagiti Moabita: Deuteronomio 23:3, 4 .` | `9) Dagiti Moabita: Deuteronomio 23:3, 4` | Trailing ` .` |
| 359 | `Midian_fn` | `11) Dagiti Midianite: Numero 31:2, 3.` | `11) Dagiti Madianita: Numeros 31:2, 3` | Untranslated **`Midianite`** (JW **`Dagiti Madianita`**) + `Numero` → **`Numeros`** |
| 369 | `Hivite_fn` | `20) Dagiti HIVITE [GIBEON]: Josue 9:3, 7 .` | `20) Dagiti Heveo [Gabaon]: Josue 9:3, 7` | ALL CAPS untranslated **`HIVITE [GIBEON]`** (JW **`Heveo [Gabaon]`**) + trailing ` .` |

*(Note: The remaining 8 footnotes — L349, L352–L354, L358, L362–L363, L367 — are translated accurately, except each has an extra trailing `.` not present in the English source.)*

---

## 4. Era Markers, `c.` / `agarup`, Verse Markers & JW Iloko NWT Consistency

### A. Era Markers (`K.K.P.` / `K.P.`)
Lines L5–L6 (`checked=True`) establish **`K.K.P.`** (*Sakbay ti Panawen ti Kristiano* / B.C.E.) and **`K.P.`** (*Kadawyan a Panawen* / C.E.), confirmed on `jw.org/ilo`. Five rows outside Section 1 still have non-standard or malformed era markers:
- **L29 `7times2`**: `1914 C.E.` → `1914 K.P.`
- **L43 `event_division_kingdom`**: `997 K.K.P` → `997 K.K.P.` (missing final period)
- **L73 `leningrad_codex`**: `AD 1008` → `1008 K.P.` (secular Latin `AD` before year)
- **L75 `buddha`**: `K.K.P` → `K.K.P.` (missing final period, plus `c.563-c.483` missing spaces)
- **L116 `mesha_stele`**: `840 B.C.E.` → `840 K.K.P.` (also in Section 3A)

*(Note: Three rows — L30 `ww1` `1914–1918 K.P.`, L77 `mohammed` `570-632 K.P.`, and L145 `mongol_empire` `1206 – 1294 K.P.` — add `K.P.` where `english` omits `C.E.`; L77 and L145 are helpful disambiguations, while L30 `1914–1918 K.P.` is redundant on World War I.)*

### B. Circa (`c.` / `c`) vs. Iloko `agarup` (29 rows)
Currently **29 rows** retain raw Latin `c.` — with inconsistent spacing (`c.563-c.483` in L75, `c.551-c.479` in L78, bare `c 100` without period in L108) — across:
- L35–L41 (`missionary1`..`rome2`), L51 (`vulgate`, `checked=True`, also missing space `tiBiblia`), L75–L78 (`buddha`..`confucius`), L106 (`Herodotus`), L108–L112 (`Ptolemy`..`Josephus`), L114–L116 (`lachish_letters`..`mesha_stele`), L120–L121 (`shang-dynasty`, `western-zhou`), L130 (`Ashoka`), L148 (`Teotihuacan`), L159 (`xia-dynasty2`), L166 (`argenteus`), L171 (`aleppo_codex`), L173 (`francia`).
- **Recommendation (see Question `ILO-2`)**: Standardize all 29 rows to Iloko **`agarup`** (as used consistently by `jw.org/ilo` and the `gemini` column), or retain `c.` with consistent trailing space (`c. 100`, `c. 563 – c. 483`).

### C. Verse Markers (`(b5)`, `(b10)`, `(b28)`)
Three Daniel 11 prose rows use compact Iloko `(b5)` (`bersikulo`):
- **L86 `king_north`**: `(b5)`, `(b10)`, `(b18, 19)`, `(b20)`, `(b21-24)` (plus `Siria agingga ken Antioco III` → `Siria, agingga ken Antioco III`, and `Octavian` → `Octaviano`)
- **L88 `king_south`**: `(b11, 12)`, `(b15, 16)` (plus `gubat Actium` → `gubat idiay Actium`)
- **L92 `king_north2`**: `Alemania (Emperador Guillermo I)1871 (b28), 1914 (b29), 1935 (b30b), 1939 (b31a)` — missing space before `1871`!
- *(See Question `ILO-2` on keeping compact `(b5)` vs spaced `(b. 5)`.)*

### D. JW Iloko NWT Bible Book & Proper-Name Consistency
Verified against *Baro a Lubong a Patarus ti Nasantuan a Kasuratan* (`jw.org/ilo`):
- **L136 `gog_of_magog`**: uses **`Ezequiel`** while L45, L353, L433 (`checked=True`), and `jw.org/ilo` all use **`Ezekiel`** → standardize L136 to **`Ezekiel`**.
- **L235 `Haggai`**: `Haggeo` → JW Iloko NWT uses **`Hageo`**.
- **L236 `Zerubbabel`**: `Zerubabel (Lucas 3:27)` → JW Iloko NWT uses **`Zorobabel (Lucas 3:27)`**.
- **L333 `Asshur`**: `Asshur .` → JW Iloko NWT (1 Cronicas 1:17) uses **`Assur`**.
- **L374 `Methushael`**, **L377 `Zillah`**, **L378 `Tubal-cain`**, **L379 `Naamah`**: currently English spellings with ` .` (`Methushael .`, `Zillah .`, `Tubal-Cain .`, `Naamah .`); JW Iloko NWT Genesis 4:18, 22 uses **`Matusael`** (or `Metusael`), **`Zilla`**, **`Tubal-cain`**, **`Naama`**.
- *(Note: Many `checked=True` rows in Kings/Prophets preserve older Iloko NWT/traditional orthography such as `Ahaz` L410, `Rehoboam` L380, `Jehosafat` L383, `Jehoahaz` L400/L415, `Zedekias` L418 alongside confirmed JW forms `Ezekias` L411, `Sallum` L420, `Habakuk` L431, `Apocalipsis` L74/L134/L139–141/L464. See Question `ILO-4` before altering any `checked=True` names.)*

---

## 5. Grammar, Capitalization, Orthography & Typographical Cleanup

### A. Mechanical Trailing ` .` (`space + period`) Cluster (72 total active rows; 37 sole-issue rows here)
**72 active rows** end with a stray **` .`** (`space + period`) copied from machine-translation artifacts — 35 already appear in Sections 1–4 above (L45, L166, L171–173, L175, L318–327, L340, L356–357, L366, L369, L535–537, L539–540, plus L172/L340/etc.), and **37 rows** have trailing ` .` (plus minor capitalization/NWT name polish) as their primary issue:
- **Historical & Empire boxes (7 rows):** L167 `Nguyễn .`, L168 `Panawen ti Edo idiay Hapon .`, L169 `Meiji .`, L170 `Gubat Sibil ti Amerika 1861-1865 .`, L174 `Pagarian dagiti Frank .` (`Franko`), L176 `Nangisit nga Ipapatay 1346-1353 .`, L177 `581-618 Dinastia a Sui .`, L178 `Sui .`, L534 `Wulfila nga Biblia .` (`Biblia ni Wulfila`), L538 `Imperio ti Seljuk .` *(10 rows total: L167–170, L174, L176–178, L534, L538)*.
- **Esau / Ishmael / Ham / Shem / Joktan genealogies (21 rows):** L291 `Kora, gatam .` (lowercase `gatam` → `Kora, Gatam`), L299 `Adbeel, Mibsam .`, L300 `Dumah, Massa .`, L315 `Ham .`, L316 `Canaan .`, L317 `Sidon .`, L328 `Cush .` (`Cus`), L329 `Nimrod .`, L330 `Mizraim .`, L331 `Casluh .`, L332 `Japheth .` (`Jafet`), L334 `Lud .`, L335 `Aram .`, L336 `Elam .`, L337 `Joktan .`, L338 `Almodad .`, L339 `Sheleph .` (`Selef`), L341 `Jerah .` (`Jera`), L342 `Hadoram .`, L343 `Uzal .`, L344 `Diklah, OBAL .` (ALL CAPS `OBAL` → `Dicla, Obal`), L345 `Abimael .`, L346 `Sheba, Ophir .` (`Seba, Ofir`), L347 `Havilah .` (`Havila`), L348 `JobAb .` (mixed caps `JobAb` → `Jobab`) *(25 rows total: L291, L299–300, L315–317, L328–332, L334–339, L341–348)*.
- **Cain's genealogy (6 sole-issue rows):** L370 `Cain .`, L371 `Abel .`, L372 `Irad .`, L373 `Mehujael .`, L375 `Jabal .`, L376 `Jubal .` *(6 rows)*.

### B. Spelling, Spacing, Punctuation & Capitalization (17 remaining rows)

| Line | Key | Current `text` | Proposed Fix | Issue |
|---:|---|---|---|---|
| 26 | `jesus_life` | `Panaka iyanak ni Jesus - 2 K.K.P.` | `Pannakaiyanak ni Jesus – 2 K.K.P.` | Misspelled prefix `Panaka iyanak` → **`Pannakaiyanak`** |
| 27 | `exile` | `pannakaidestiero 607 agingga iti 537 K.K.P. – 70 a tawen (Jeremias 25:11)` | `Pannakaidestiero 607 agingga iti 537 K.K.P. – 70 a tawen (Jeremias 25:11)` | Lowercase start `pannakaidestiero` |
| 45 | `event_destruction_jerusalem1` | `Pannakadadael ti Jerusalem 607 K.K.P. babaen ti Babilonia, 390 a tawen kalpasan ti pannakabingbingay ti pagarian (Ezekiel 4:5) .` | `Pannakadadael ti Jerusalem 607 K.K.P. babaen ti Babilonia, 390 a tawen kalpasan ti pannakabingbingay ti pagarian (Ezekiel 4:5)` | Trailing ` .` |
| 48 | `event_destruction_jerusalem2` *(checked=True)* | `Nadadael ti Jerusalem 70 K.P. babaen ken Tito ti Roma` | `Pannakadadael ti Jerusalem 70 K.P. babaen ti Roma iti sidong ni Tito` | Reads "by Titus of Rome" rather than "by Rome under Titus" |
| 61 | `declaration_independence` | `panaka wayawaya ti 13 a kolonia ti Amerika 1776` | `Deklarasion ti wayawaya dagiti 13 a kolonia idiay Amerika 1776` | Lowercase start, `panaka wayawaya`, dropped `Declaration of` (`Deklarasion ti`) |
| 62 | `tischendorf` | `Panakatakuat ti Codex Sinaitcus babaen ken Tischendorf -maika-4 a siglo , 1844` | `Pannakatakuat ni Tischendorf iti Codex Sinaiticus manipud maika-4 a siglo idi 1844` | Typo `Sinaitcus`, `Panakatakuat`, stray `-maika-4` & space before `,` |
| 66 | `jehovahs_witnesses` *(checked=True)* | `Inadaptar dagiti Estudiante ti Biblia ti baro a nagan – Saksi ni Jehova (Isaias 43:10, 12). Idiay Columbus, Ohio, 1931` | `Inawat dagiti Estudiante ti Biblia ti baro a nagan – Saksi ni Jehova (Isaias 43:10, 12) idiay Columbus, Ohio, 1931` | Stray period mid-sentence before `. Idiay` |
| 97 | `time_of_end2` | `maudi nga al-aldaw` | `Maudi nga al-aldaw` | Lowercase start (title box) |
| 99 | `notre-dame` | `Notre-Dame de Paris ket naibangon idi 1163-1260` | `Naibangon ti Notre-Dame de Paris idi 1163-1260` | Natural Iloko VSO word order |
| 100 | `babel` | `Naibangon ti torre ti Babel` | `Naibangon ti Torre ti Babel` | Capitalize `Torre` (proper monument name) |
| 131 | `siloam-tunnel` | `Ezekias-pina-attiddog na ti Siloam tunel` | `Pinatiddog ni Ezekias ti usok ti Siloam` *(or `tunel ti Siloam`)* | Malformed hyphen `Ezekias-pina-attiddog na` + English order `Siloam tunel` |
| 153 | `Al-Khwarizmi` | `insurat ni al Khwarizmi ti Al Jabr (Algebra)` | `Insurat ni al-Khwarizmi ti Al-Jabr (Algebra)` | Lowercase start + missing hyphens |
| 162 | `joseph_jacob_reunited` | `Nagkita manen da Jose ken Jacob idiay Egypto – 1728 K.K.P. (Gen 45:11; 47:9` | `Nagkita manen da Jose ken Jacob idiay Egipto – 1728 K.K.P. (Gen 45:11; 47:9)` | **Unclosed parenthesis** missing `)` + `Egypto` → `Egipto` |
| 163 | `king_south_light_c` | `Arin ti Abagatan - Daniel 11` | `Ari ti Abagatan – Daniel 11` | Typo **`Arin`** → **`Ari`** |
| 164 | `king_north_light_c` | `Arin ti Amianan - Daniel 11` | `Ari ti Amianan – Daniel 11` | Typo **`Arin`** → **`Ari`** |
| 528 | `inca_empire_c` | `imperio ti inca` | `Imperio nga Inca` | Lowercase `imperio ti inca` |
| 533 | `Al-Ghazali` | `Al Ghazali` | `Al-Ghazali` | Missing hyphen |

---

## 6. Questions Before Applying Changes

- **ILO-1**: Apply all unambiguous fixes in Sections 1–3 & 5 (restoring dropped `Debora, Jael`, `Pagarian`, `Daniel 9:27`, `K.K.P.`, `a tawen`, `Nasantuan`, and NWT clauses; fixing `Abagatan a Zhou` → `Laud a Zhou`, `saka` → `gurong`, `Nagbautisar` → `Nabautisaran`, `trabaho 42:7` → `Job 42:7`, `Dagiti letra` → `Dagiti surat`, `bandal` → `Vandalo`, `Schammah` → `Shammah`, `Hazarmareto` → `Hazarmavet`, untranslated English/Genesis 10/footnotes, and all 72 trailing ` .` artifacts)?
- **ILO-2**: For the **29 circa rows** and **3 verse-marker rows** (Section 4B–C), should we translate Latin `c.` / bare `c` to Iloko **`agarup`** (matching `jw.org/ilo`) or keep compact **`c.`** with uniform spacing, and keep compact **`(b5)`** or expand to **`(b. 5)`**?
- **ILO-3**: On **L30** (`ww1`: `1914–1918 K.P.`), **L77** (`mohammed`: `c. 570-632 K.P.`), and **L145** (`mongol_empire`: `1206 – 1294 K.P.`), `K.P.` was added where English has no `C.E.` — should we keep `K.P.` on L77/L145 for disambiguation and remove the redundant `K.P.` on L30, or strip `K.P.` from all three to mirror English?
- **ILO-4**: For **biblical proper-name spellings**, should we update all unchecked Genesis 4/10/11 & prophet/apostle rows (`Het`, `Cus`, `Assur`, `Jafet`, `Selef`, `Jera`, `Dicla, Obal`, `Seba, Ofir`, `Havila`, `Jobab`, `Matusael`, `Zilla`, `Naama`, `Hageo`, `Zorobabel`, `Ezekiel`, `Aramid`) to current JW Iloko NWT while leaving `checked=True` Kings/Prophets spellings (`Ahaz`, `Rehoboam`, `Jehosafat`, `Jehoahaz`) untouched, or also standardize those `checked=True` rows to current JW Iloko NWT (`Acaz`, `Roboam`, `Josafat`, `Joacaz`)?
