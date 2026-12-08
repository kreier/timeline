# Audit & Proposed Fixes for `db/dictionary_kne.csv` (Branch `6.12`)

## Applied Status (2026-12-02, branch `6.12`)

- **Updated rows:** **241** active `text` (`row[1]`) entries updated in [dictionary_kne.csv](../dictionary_kne.csv) (out of 539 active rows; 33 `deprecated` rows, header row, `L19 age_kings`, and all non-text columns left byte-for-byte unchanged). *(L65 `watchtower` and L529 `gupta_empire_c` were verified clean and kept unchanged.)*
- **Confirmed conventions applied:**
  - **KNE-1:** Applied all factual, grammatical, layout, and typographical fixes in Sections 1, 2, and 5 (passive `Nabautisaran si Jesus` on L15; `L18 years_age` `'iti edad a'` → `'ay tawen'`; `Laud ay Zhou` on L159; `Barak, Debora, Jael` on L208; restored `K.K.P.`, `Daniel 9:27`, and missing date spans/clauses on L4, L29, L46–47, L58, L68–69, L83, L129, L180; `Shammah` on L282; `Kenan` on L184; `Turay ed Lubong` on L132; closing `)` and `Egipto` on L162; hyphenation/spacing/capitalization cleanups).
  - **KNE-2:** Populated all **89** blank active rows (preserving `L19 age_kings` as `' '`) and localized all pure Ilocano/Tagalog rows (including `L532 Sultanato di Mamluk` and the 22 mixed-particle rows) into Kankanaey (`ed`, `di`, `ay`, `nan`/`san`/`din`, `edi`, `ken`/`ya`, `Saksi en Jehova`, `I-` demonyms), retaining shared NWT book names (`Apocalipsis`, `Uk-ukom`, `Ar-ari`, `Aramid`, `Salmo`).
  - **KNE-3:** Standardized all `B.C.E.`/`C.E.`/`BC`/`AD` leaks to `K.K.P.`/`K.P.`, dropped redundant `K.P.` on L30 (`ww1`), L77 (`mohammed`), and L145 (`mongol_empire`), retained `Apocalipsis` and the Ilocano NWT title on L68–69, and disambiguated King `Hoshea` (L424) vs. prophet `Oseas` (L425).
  - **KNE-4:** Standardized `c. ` spacing and `(b. N)` verse markers across L86, L88, and L92, and translated remaining English phrases (`Istoria` on L106, `Bato di i-Moab` on L116, `“Nalamiis ay Gubat”` on L70, `Aramid 7:6` on L465).
- **Verification:** `573` lines (`1` header + `572` rows), `15` columns on every row, LF (`\n`) line endings, `3/3` cuneiform parity (`gilgamesh`, `ur3`, `hammurabi`), `Barak` includes `Debora, Jael`, `0` edits to `deprecated` rows or non-text columns, and `0` stray English/Ilocano/era/circa/ZWSP defects.

## Summary of Findings

Out of 539 active translatable rows in [dictionary_kne.csv](../dictionary_kne.csv) (572 data rows total, 33 `deprecated`), **0 / 539 are marked `checked=True`**. Inspection of all 539 active rows (plus comparison with [dictionary_ilo.csv](../dictionary_ilo.csv) and `python/6000.py`) shows that `dictionary_kne.csv` was initialized from `dictionary_ilo.csv` (Ilocano) and only partially localized into Kankanaey (`kne`): **353 non-empty active rows remain byte-for-byte identical to `dictionary_ilo.csv`**, and **89 translatable rows are completely blank (`' '`)**. In total, **243 active rows** are flagged across the five severity categories below:

| Issue Category | Affected Active Rows | Examples |
|---|---:|---|
| **1. Critical factual, dropped-content & missing-era bugs** | 14 | `xia-dynasty2` (L159): **`Abagatan ay Zhou`** ("Southern Zhou" instead of Western Zhou `Laud ay Zhou`); `Barak` (L208): **dropped Deborah, Jael**; `event_temple_rebuilt` (L46), `event_jerusalem_rebuilt` (L47), `affliction` (L83), `gonghe` (L129): **dropped `K.K.P.`**; `pdf_subject` (L4), `7times2` (L29), `ransom` (L58), `new_world_translation1`/`2` (L68–69), `timeline_created` (L180): **dropped date spans, `"years"`, `Daniel 9:27`, or clauses**; `Herodotus` (L106): **spurious `c.` on `425`**; `Shammah` (L282): German **`Schammah`** |
| **2. Severe grammar, voice, layout-rendering & translation blunders** | 10 | `69weeks` (L15): **active-voice `Nagbautisar si Jesus`** ("Jesus baptized [someone]") instead of passive `Nabautisaran`; `years_age` (L18): Ilocano prefix **`iti edad a`** lacks an `ilo`-style prefix branch for `kne` in `python/6000.py`, rendering **`930 iti edad a`** ("930 at the age of"); `Angloamerica2` (L132): drops `"World Power"`; `Kenan` (L184): truncated **`Kena`**; `joseph_jacob_reunited` (L162): missing `)` + `Egypto`; `gog_of_magog` (L136): `Panag raot`; `jesus_service` (L25): `Nisan14`; `maya_calendar` (L158): `Augosto` |
| **3. Untranslated rows, foreign proper names & unlocalized Ilocano/Tagalog prose** | 180 | **89 completely blank active rows** (`' '` in L135, L166–178, L291, L299–300, L315–379, L534–540); **27 rows with untranslated English, Latin, or Tagalog** (`Exile` L28, `and Ephraim)` L264, `Acts 7:6` L465, `Abbasid Caliphate` L531, Tagalog **`Sultanato ng Mamluk`** L532, `pre-columbian period` L60, `Moabite stone` L116, `Septembre 3rd` L161); **64 pure Ilocano prose/label rows** copied verbatim from `dictionary_ilo.csv` (e.g., L81–85, L87, L89, L91–95, L97–99, L134, L137–141, L396, L402, L446–456, L506–524) |
| **4. Era markers, circa, verse markers, Ilocano leaks & JW NWT consistency** | 28 | Mixed `C.E.` / `B.C.E.` / `BC` / `AD` (L73 `AD 1008`, L116, L158–159, L161–162, L467) vs. standard `K.K.P.` / `K.P.`; `c.` spacing/period typos (`c.563-c.483 K.K.P` L75, `c.551-c.479` L78, `c 100` L108); `Hoshea` (L424) as `Hosea`; **22 Kankanaey-adapted rows retaining Ilocano particles/terms** (`ti`, `iti`, `idi`, `ni`, `lawas`, `ngudo`, `a`) |
| **5. Grammar, capitalization, spacing & typography** | 11 | Split prefixes `Panaka iyanak` (L26), `Panaka isurat` (L41), `panaka wayawaya` (L61, also lowercase); `( Luc 3:1, 21 )` (L57); lowercase `imperio di inca` (L528); missing hyphens in `Ibn Sina` (L155) & `Al Ghazali` (L533); extra `K.P.` not in English (L30, L77, L145); compact `Omri ken Tibni` dropping `together` (L395) |

> **Technical & Layout Checks Passed:**
> - **Zero Unicode / encoding defects:** No ZWSP (`\u200b`–`\u200d`, `\ufeff`), no NFD decomposed characters, and no cross-script homoglyphs across all 539 active rows.
> - **Cuneiform parity:** `gilgamesh` (L117 `𒇽𒆥𒄄𒀀𒀝𒂵`), `ur3` (L151 `𒋀𒀕𒆠`), and `hammurabi` (L152 `𒄩𒄠𒈬𒊏𒁉`) match `english` byte-for-byte.
> - **Intentional layout trick preserved:** `L50 became_king` (`nanbalin ay ari sin tawen ay`) + empty `L19 age_kings` (` `) renders `, nanbalin ay ari sin tawen ay 25 ` ("became king at age 25") in `python/6000.py:516` and should **not** be altered. (By contrast, `L18 years_age` **is** broken—see Section 2.)
> - **`king_north5` (L95):** `(w20 Mayo)` correctly preserved the Watchtower citation rather than turning `w20 May` into "May 20".

---

## 1. Critical Factual, Dropped-Content & Missing-Era Bugs

| Line | Key | English | Current `text` | Proposed Fix | Issue |
|---:|---|---|---|---|---|
| 4 | `pdf_subject` | Timeline of human history from 4000 B.C.E. to present | `Timeline di sangatauan` | `Kronolohia di istorian di ipogao manlapu ed 4000 K.K.P. enggana ed wani` *(see KNE-2)* | **Dropped date span** (`from 4000 B.C.E. to present`) |
| 29 | `7times2` | 7 times – 2520 years to the Messianic Kingdom 1914 C.E. (Daniel 4:23) | `7 a panawen – 2520 enggana sin Mesianiko a Pagarian 1914 C.E. (Daniel 4:23)` | `7 ay panawen – 2520 ay tawen enggana sin Mesianiko ay Pagarian 1914 K.P. (Daniel 4:23)` | **Dropped `ay tawen` ("years")** after `2520`; English `C.E.` instead of `K.P.`; Ilocano `a` |
| 46 | `event_temple_rebuilt` | Temple in Jerusalem rebuilt 515 B.C.E. | `Naibangon san templo - Jerusalem idi 515` | `Naibangon kasin san templo ed Jerusalem edi 515 K.K.P.` | **Dropped `K.K.P.`** + Ilocano `idi` |
| 47 | `event_jerusalem_rebuilt` | Jerusalem wall rebuilt 455 B.C.E. | `Naibangon san pader - Jerusalem idi 455` | `Naibangon kasin san pader ed Jerusalem edi 455 K.K.P.` | **Dropped `K.K.P.`** + Ilocano `idi` |
| 58 | `ransom` | Middle of week “sacrifice to cease” Daniel 9:27 | `kagudua di makadominggo “panagsardeng di panagdaton”` | `Kagudua di makadominggo “panagsardeng di panagdaton” (Daniel 9:27)` | **Dropped `Daniel 9:27`** + lowercase `kagudua` |
| 68 | `new_world_translation1` | “New World Translation of the Holy Scriptures” released in Manchester, England on June 18, 1960, reintroduces the name Jehovah in many parts of the Bible | `“Baro a Lubong a Patarus ti Nasantuan a Kasuratan” nairuar ed Manchester, England idi Hunio 18, 1960` | `“Baro a Lubong a Patarus ti Nasantuan a Kasuratan” nairuar ed Manchester, England edi Hunio 18, 1960, insublina nan ngadan ay Jehova sin adu ay paset di Biblia` | **Dropped second clause** (`reintroduces the name Jehovah...`) + Ilocano `idi` |
| 69 | `new_world_translation2` | Revised “New World Translation of the Holy Scriptures” released at annual meeting 2013, optimized to be used digitally and online | `Na-revise nan “Baro a Lubong a Patarus ti Nasantuan a Kasuratan” nairuar iti tinawen a miting 2013` | `Narebisar ay “Baro a Lubong a Patarus ti Nasantuan a Kasuratan” nairuar sin tinawen ay miting 2013, naaramid ay mausar ed digital ya online` | **Dropped second clause** (`optimized to be used digitally and online`) + English `Na-revise` + Ilocano `iti ... a` |
| 83 | `affliction` | 400-year affliction (Acts 7:6) – Ishmael 1913 B.C.E. | `400 a tawen a pannagrigat (Aramid 7:6) – Ismael 1913` | `400 ay tawen ay pannakarigat (Aramid 7:6) – Ismael 1913 K.K.P.` | **Dropped `K.K.P.`** + Ilocano `a` |
| 106 | `Herodotus` | Herodotus c. 484–425 B.C.E., writes The Histories | `Herodotus c. 484 – c. 425 K.K.P., insurat ti The Histories` | `Herodotus c. 484–425 K.K.P., insuratna nan The Histories` *(or translate title — see KNE-4)* | **Added spurious `c.`** before `425`; Ilocano `ti` |
| 129 | `gonghe` | Gonghe Regency 841-828 B.C.E. | `Gonghe -Nasuspendi ti turay 841-828` | `Gonghe – Pansamantala ay Panagturay 841-828 K.K.P.` *(or `Rehensiya di Gonghe 841-828 K.K.P.`)* | **Dropped `K.K.P.`**; **`Nasuspendi ti turay` means "rule was suspended"** instead of "Regency"; spacing typo `-Nasuspendi` |
| 159 | `xia-dynasty2` | c. 2070 – c. 1600 B.C.E.; era first alluded to during the Western Zhou period | `c. 2070 – c. 1600 BC; Panawen ay naibaga sin tiempon di Abagatan ay Zhou ` | `c. 2070 – c. 1600 K.K.P.; panawen ay damo ay naibaga sin tiempon di Laud ay Zhou` | **Factual blunder: `Abagatan ay Zhou` = "Southern Zhou"** instead of **Western Zhou (`Laud ay Zhou`)**; `BC` → `K.K.P.`; trailing space |
| 180 | `timeline_created` | This timeline was created in 2023, the hottest year in human history and the last 125,000 years | `Na-amag nan timeline edi 2023, kappodutan a tawen isnan napalabas ay 125,000 a taw-tawen` | `Na-amag na ay timeline edi 2023, kapudotan ay tawen sin istorian di ipogao ya isnan napalabas ay 125,000 ay taw-tawen` | **Dropped `"in human history and"`**; mixed Ilocano `a` |
| 208 | `Barak` | Barak, Deborah, Jael | `Barak` | `Barak, Debora, Jael` | **Dropped Deborah and Jael** |
| 282 | `Shammah` | Shammah | `Schammah` | `Shammah` *(or `Samma` — see KNE-1)* | **German `Sch-` spelling** carried over from `dictionary_ilo.csv` |

---

## 2. Severe Grammar, Voice, Layout-Rendering & Translation Blunders

| Line | Key | English | Current `text` | Proposed Fix | Issue |
|---:|---|---|---|---|---|
| 15 | `69weeks` | Jesus baptized autumn 29 C.E. | `Nagbautisar si Jesus ed Otonio 29 K.P.` | `Nabautisaran si Jesus ed Otonio 29 K.P.` | **Active-voice `Nagbautisar`** = "Jesus baptized [someone]" instead of passive **`Nabautisaran`** ("was baptized"; compare L59 `Nabautisaran si Cornelio`) |
| 18 | `years_age` | years | `iti edad a` | `ay tawen` | **Rendering bug in `python/6000.py:396,426`:** Only `ilo` reverses the order to `{years_age} {age}`. For `kne`, the script renders `{age} {years_age}`, turning `iti edad a` into **`"930 iti edad a"`** ("930 at the age of")! |
| 25 | `jesus_service` | 3.5 years of Jesus’ service, executed Nisan 14, 33 C.E. | `3.5 a tawen ay panagserbin Jesus, napese ed Nisan14 33 K.P.` | `3.5 ay tawen ay panagserbin Jesus, napese ed Nisan 14, 33 K.P.` | Missing space & comma in `Nisan14 33` → `Nisan 14, 33`; Ilocano `a` |
| 132 | `Angloamerica2` | The Anglo-American World Power is symbolized by the feet of iron mixed with clay in the prophecy in Daniel 2:33, 41-43 | `Anglo-American et nailadawan babaen sin sakan di landok ay nalaokan si damili isnan padton Daniel 2:33, 41-43` | `Nan Turay ed Lubong ay Anglo-Amerikano et nailadawan babaen sin sakan di landok ay nalaokan si damili isnan padton Daniel 2:33, 41-43` | **`Anglo-American` alone drops `"World Power"`** |
| 136 | `gog_of_magog` | Attack of Gog of Magog (Ezekiel 38:1, 2, 9-12, 18-23) | `Panag raot ni Gog ti Magog (Ezequiel 38:1, 2, 9-12, 18-23)` | `Panagraot en Gog di Magog (Ezequiel 38:1, 2, 9-12, 18-23)` | Broken word **`Panag raot`** + Ilocano `ni`, `ti` |
| 153 | `Al-Khwarizmi` | al-Khwarizmi writes Al-Jabr (Algebra) | `insulat Al Khwarizmi nan Al Jabr (Algebra)` | `Insurat en Al-Khwarizmi nan Al-Jabr (Algebra)` | Lowercase `insulat`, missing personal marker `en`/`si`, missing hyphens in `Al-Khwarizmi` & `Al-Jabr` |
| 154 | `al-azhar` | Al-Azhar University established in Cairo | `Al Azhar University et nabangon ed Cairo` | `Nan Unibersidad di Al-Azhar et nabangon ed Cairo` | Missing hyphen `Al-Azhar` + untranslated `University` |
| 158 | `maya_calendar` | Calculated beginning of Maya calendar August 11, 3114 B.C.E. | `Estimado ay rugin di Kalendaryo Maya - Augosto 11, 3114 B.C.E.` | `Nakalkula ay rugin di Kalendaryo Maya – Agosto 11, 3114 K.K.P.` | Typo **`Augosto`** (Spanish/Ilocano/Kankanaey is `Agosto`); English `B.C.E.` → `K.K.P.` |
| 162 | `joseph_jacob_reunited` | Joseph and Jacob reunited in Egypt – 1728 B.C.E. (Gen 45:11; 47:9) | `Nan-in-nila kasin da Jose ken Jacob ed Egypto – 1728 B.C.E. (Gen 45:11; 47:9` | `Nan-innila kasin da Jose ken Jacob ed Egipto – 1728 K.K.P. (Gen 45:11; 47:9)` | **Missing closing parenthesis `)`**; `Egypto` → `Egipto` (matching L42, L80, L81); `B.C.E.` → `K.K.P.` |
| 184 | `Kenan` | Kenan (Cainan) | `Kena` | `Kenan` | **Truncated name** (`Kena` missing final `-n`, inherited from `dictionary_ilo.csv`) |

---

## 3. Untranslated Rows, Foreign Proper Names & Unlocalized Ilocano/Tagalog Prose

### A. Completely Blank Active Rows (89 rows)

The following **89 active translatable rows** contain only a single space `' '` (leaving `L19 age_kings` aside, as its English source is intentionally `' '` to pair with `L50 became_king`). Notice that column 11 (`gemini`) already provides valid Kankanaey drafts for many of these (e.g., Kankanaey `i-` demonyms like `I-Egipto`, `I-Canaan`, `Uk-ukom`, `1 Ar-ari`, `Salmo`), though all should be verified with a native Kankanaey speaker (see **KNE-2**):

- **L135** `peace_security` (`“Peace and security!” (1 Thessalonians 5:3, this is one possibility, QfR 26/2, 25/11)`)
- **L166–L178** (13 rows): `argenteus`, `nguyen_dynasty_c`, `edo_c`, `meiji_c`, `american_civil_war`, `aleppo_codex`, `vandals`, `francia`, `francia_c`, `100_years_war`, `black_death`, `sui_dynasty`, `sui_dynasty_c`
- **L291, L299, L300** (3 rows): `Korah_Gatam`, `Adbeel_Mibsam`, `Dumah_Massa`
- **L315–L348** (34 rows): Genesis 10 Table of Nations (`Ham` through `Jobab`, including `Canaan`, `Jebusite`, `Amorite`, `Cush`, `Nimrod`, `Japheth`, `Asshur`, `Aram`, `Elam`, etc.)
- **L349–L369** (21 rows): Footnotes `1)`–`20)` (`Ham_fn`–`Hivite_fn`) + `Judith` (`L365`)
- **L370–L379** (10 rows): Cain's genealogy (`Cain` through `Naamah`)
- **L534–L540** (7 rows): `wulfila`, `tran_dynasty_c`, `le_dynasty_c`, `revival_le_dynasty_c`, `seljuk_empire_c`, `vandals_c`, `lombard_c`

### B. Non-Blank Rows with Untranslated English, Latin, or Tagalog (27 rows)

| Line | Key | Current `text` | Proposed Fix / Note | Issue |
|---:|---|---|---|---|
| 3 | `pdf_title` | `Picture di 6000 ay tawen ay history di ipogao` | `Ladawan di 6,000 ay Tawen ay Istorian di Ipogao — Kronolohia` | Untranslated English **`Picture`**, **`history`**, dropped `— A Timeline` |
| 28 | `exile2` | `Exile` | `Pannakaidestiero` *(compare L27)* | 100% untranslated English! |
| 60 | `columbus` | `Udi di pre-columbian period ed Americas 1492` | `Udi di panawen sakbay ni Columbus ed Amerika 1492` | Untranslated English **`pre-columbian period`**, **`Americas`** |
| 63 | `dead_sea_scrolls` | `Naisurat din Dead Sea Scroll` | `Naisurat din Lukot ed Natay ay Baybay` *(or `Dead Sea Scrolls`)* | Untranslated English + dropped plural `-s` |
| 64 | `septuagint` | `Nai-translate nan Septuagint LXX` | `Naipatarus nan Septuagint LXX` | English root `translate` (compare `patarus` on L51–55) |
| 65 | `watchtower` | `Umuna ay ruar di “Zion’s Watch Tower and Herald of Christ’s Presence” naipablaak edi 1879` | Keep English journal title in quotes (standard JW practice), verify phrasing | Historical English journal title |
| 66 | `jehovahs_witnesses` | `Inadaptar nan Estudiante di Biblia san baro ay nagan – Saksi ni Jehova (Isaias 43:10, 12). ed Columbus, Ohio, 1931` | `Inawat dadin Estudiante di Biblia san baro ay nagan – Saksi en Jehova (Isaias 43:10, 12) ed Columbus, Ohio, 1931` | Anglicism `Inadaptar`; Ilocano **`Saksi ni Jehova`** (official `wol.jw.org/kne` uses **`Saksi en Jehova`**); stray period before `ed` |
| 67 | `gilead_school` | `Nanrugi nan Watchtower Bible School of Gilead idi Lunes, Pebrero 1, 1943` | `Nanrugi nan Watchtower Bible School of Gilead edi Lunes, Pebrero 1, 1943` | English school name (localize or keep official name); Ilocano `idi` |
| 70 | `cold_war` | `Geopolitikal ay kasasaad - “Cold War” 1945-1991` | `Geopolitikal ay kasasaad – “Cold War” 1945-1991` *(see KNE-4)* | English `“Cold War”` |
| 90 | `king_south2` | `Imperio ti Britania 1870, Anglo-American World Power manipud idi 1914` | `Imperio di Britania 1870, Turay ed Lubong ay Anglo-Amerikano manlapu edi 1914` | Untranslated **`Anglo-American World Power`** + Ilocano |
| 105 | `rosetta` | `Rosetta stone 196 K.K.P.` | `Bato ed Rosetta 196 K.K.P.` | Untranslated `stone` |
| 116 | `mesha_stele` | `Mesha Stele (Moabite stone) c. 840 B.C.E.` | `Mesha Stele (Bato di i-Moab) c. 840 K.K.P.` | Untranslated **`Moabite stone`** + `B.C.E.` → `K.K.P.` |
| 117 | `gilgamesh` | `Gilgamesh and Aga 𒇽𒆥𒄄𒀀𒀝𒂵` | `Da Gilgamesh ken Aga 𒇽𒆥𒄄𒀀𒀝𒂵` | Untranslated English **`and`** (cuneiform matches byte-for-byte) |
| 148 | `Teotihuacan` | `kadakkelan ay siudad ed America, nabangon nan piramid c. 200 K.P.` | `Kadakkelan ay siudad ed Amerika, nabangon nan piramid c. 200 K.P.` | Lowercase `kadakkelan` + English `America` (vs. `Amerika` on L61) |
| 149 | `Dionysius_Exiguus` | `Dionysius Exiguus, imbentor di Anno Domini` | `Dionysius Exiguus, nangimbento sin Anno Domini` | Verify Latin `Anno Domini` / `imbentor` |
| 151 | `ur3` | `Ur III Dynasty 𒋀𒀕𒆠` | `Dinastia ay Ur III 𒋀𒀕𒆠` | Untranslated **`Dynasty`** (cuneiform matches byte-for-byte) |
| 161 | `tres_zapotes` | `Septembre 3rd, 32 B.C.E.` | `Setiembre 3, 32 K.K.P.` | English ordinal **`3rd`**; typo `Septembre`; `B.C.E.` → `K.K.P.` |
| 264 | `Ephraim` | `and Ephraim)` | `ken Efraim)` | Untranslated English **`and`** + spelling `Efraim` |
| 465 | `affliction2` | `Acts 7:6` | `Aramid 7:6` | Untranslated English book **`Acts`** (compare L83 `Aramid 7:6` & `wol.jw.org/kne`) |
| 507 | `ming-dynasty_c` | `Dinastia ti Ming idiay China` | `Dinastia di Ming ed Tsina` | English `China` (compare L160 `Tsina`) + Ilocano `ti ... idiay` |
| 520 | `three-kingdoms_c` | `China` | `Tsina` | English `China` (compare L160 `Tsina`) |
| 521 | `sixteen-kingdoms_c` | `China` | `Tsina` | English `China` (compare L160 `Tsina`) |
| 525 | `byzantine_empire_c` | `Imperio di Byzantine` | `Imperio di Bizantino` | Untranslated English **`Byzantine`** |
| 526 | `ottoman_empire_c` | `Imperio di Ottoman` | `Imperio di Otomano` | Untranslated English **`Ottoman`** |
| 529 | `gupta_empire_c` | `Imperio di Gupta` | *(Kankanaey OK; verify `Gupta`)* | Listed for consistency check |
| 531 | `Abbasid_c` | `Abbasid Caliphate` | `Kalipato di Abbasid` | 100% untranslated English! |
| 532 | `Mamluk_c` | `Sultanato ng Mamluk` | `Sultanato di Mamluk` | **Tagalog `ng`** instead of Kankanaey `di` |

### C. Pure Ilocano Prose & Label Rows Copied Verbatim from `dictionary_ilo.csv` (64 rows)

The following **64 non-blank active rows** (excluding rows already counted in Sections 1–2 and 3B) are **100% identical to `dictionary_ilo.csv`** and contain Ilocano function words, verbs, or directionals rather than Kankanaey (`ti`, `iti`, `dagiti`, `nga`, `a`, `idi`, `idiay`, `ni`, `manipud`, `maymaysana`, `al-aldaw`, `laud`/`daya`, etc.):

- **Ages & dates:** L33 `110 a tawen`, L34 `nasurok a 85 a tawen`, L43 `Dibision ti Israel 997 K.K.P` (also missing `.` on `K.K.P`), L76 `Alternatibo a Buddha c. 480-400 K.K.P.`
- **Biblical & historical prose:** L81 (`1513 K.K.P. immawat ti Egipto iti 10 a saplit`), L82 (`Nailako ni Jose kas adipen idi agtawen iti 17`), L84 (`Alejandro a Dakkel`), L85 (`asawa ni Ester`), L87/L89/L91 (`Ari ti Amianan` / `Ari ti Abagatan`), L92 (`Alemania (Emperador Guillermo I)1871` — also missing space before `1871`), L93 (`Amianan`), L94 (`Union ti Soviet`), L95 (`Rusia manipud idi 2017 (w20 Mayo)`), L97 (`maudi nga al-aldaw`), L98 (`Inbangon ni Ari Suryavarman II ti Angkor Wat`), L99 (`Notre-Dame de Paris ket naibangon idi 1163-1260`), L101 (`400 a panagrigat`), L102 (`Asawa ni Lot`), L103 (`Annak a babbae ni Lot`), L104 (`Moab (ina una nga anak)`), L115 (`Kinitikitan a ladladawan ti Lakis`), L118 (`Daniw ti Gilgamesh`), L119 (`Gregorian a kalendaryo`), L124–125 (`Tallo a pagarian` / `Desisais a pagarian`), L130 (`intantandudo na ti Budismo`), L131 (`Ezekias-pina-attiddog na ti Siloam tunel` — also typo `tunel`), L134, L137–141 (eschatology boxes with `ti`, `dagiti`, `kadagiti`, `a`, `iti`), L179 (`Ti Dakkel a Rigat`), L500 (`Tawen ti 4 nga Emperador`), L504 (`Papiro ti Oxyrhynchus`)
- **Kings & Daniel 2 box stack:** L386 (`Reyna Atalia`), L396 (`Omri (maymaysana)`), L402 (`Jehoas (maymaysana)`), L446–L456 (`dinadael na ti Jerusalem`, `Pinarmekna ti Babilonia`, `Imbilin ni Ciro ti panagsubli`, `dagiti Judio idiay Jerusalem`, `Alejandro a Dakkel`, `Pinarmek na ti Persia`, `Inturayanna ti Israel`, `Dinadaelna ti Jerusalem`, `Bayat ti Gubat Sangalubongan I,`, `timmaud ti Anglo-America`, `a Turay iti Lubong` — note L455–456 intentionally pair the two lines as a single sentence wrap!)
- **Chinese dynasties (11 rows):** L506, L509–511, L515–519, L522–524 (`Dinastia ti ...`, `Abagatan a Song`, `Amianan a Song`, `Laud a ...`, `Daya a ...`, `Dinastia ti Amianan/Abagatan`)

*(Note: Bare biblical proper names like `Adan`, `Noe`, `Moises`, `Uk-ukom`, `Aramid`, `Salmo` that match `dictionary_ilo.csv` are **not** flagged as errors because Kankanaey JW publications share those spellings with Ilocano.)*

---

## 4. Era Markers, Circa, Verse Markers, Ilocano Leaks & JW NWT Consistency

### A. Era Markers (`K.K.P.` / `K.P.`) & Circa (`c.`)
Lines L5–L6 establish **`K.K.P.`** (`B.C.E.`) and **`K.P.`** (`C.E.`), matching `jw.org` northern Philippine convention. Remaining non-standard markers (excluding rows already in Sections 1–3):
- **L73** `leningrad_codex`: `AD 1008` → **`1008 K.P.`**
- **L467** `430years`: `1943 – 1513 B.C.E.` → **`1943 – 1513 K.K.P.`**
- *(Also in Sections 1–3: L29 `C.E.`, L43 `K.K.P` missing period, L116/L158/L161/L162 `B.C.E.`, L159 `BC`.)*
- **Circa spacing/period:** **L75** `buddha` (`c.563-c.483 K.K.P` → `c. 563–c. 483 K.K.P.`), **L78** `confucius` (`c.551-c.479 K.K.P.` → `c. 551–c. 479 K.K.P.`), **L108** `Ptolemy` (`c 100 – c. 170 K.P.` → `c. 100 – c. 170 K.P.`).

### B. Kankanaey-Adapted Rows Retaining Ilocano Particles/Vocabulary (22 rows)
The following rows were partially adapted into Kankanaey (`di`, `ed`, `ay`, `nan`, `san`, `enggana`) but still contain isolated Ilocano particles/nouns (`a`, `ti`, `iti`, `idi`, `ni`, `lawas`, `ngudo`):
- **Ilocano linker `a` (instead of Kankanaey `ay`) or `ti`/`iti`/`idi`/`ni`:** **L13** (`120 a tawen`), **L20** (`40 a tawen`), **L21** (`356 a tawen`), **L23** (`479 a tawen`), **L24** (`69 a domingo`), **L27** (`70 a tawen`), **L32** (`Tawen a Gubat`), **L44** (`ni Asiria`), **L45** (`390 a tawen`, also stray space before `.` and typo `nalapabas`), **L51** (`Latin a patarus`), **L52** (`idi 1455`), **L53** (`idi 1516`), **L59** (`70 a lawas` — Kankanaey uses `dominggo` as in L24/L58! + `idi 36 K.P.`), **L62** (`Codex Sinaitcus` typo + `-maika-4 a siglo , 1844`), **L96** (`Ngudo ti sistema` + `maudi nga al-aldaw` — Kankanaey uses `udi`/`ngudon` & `agew`), **L114** (`Nan letra ti Lakis`), **L142** (`2000 a taw -tawen` — also stray space in `taw -tawen`), **L144** (`kalpasan ti 1512`), **L146** (`klasiko a panawen`), **L163–165** (`Ari ti Abagatan`, `Ari ti Amianan`, `Landok a saka`).

### C. JW Kankanaey (`wol.jw.org/kne`) & NWT Verification
Searches on `site:wol.jw.org/kne` (`lp-kny`) confirm:
- **Official JW Kankanaey uses `Saksi en Jehova`** (not Ilocano `Saksi ni Jehova` in L66) and **`Apocalipsis`** (e.g., `Apocalipsis 4` on `wol.jw.org/kne`, matching L74, L134, L139–141, L464; note that the Protestant *Kalin Diyos* Kankanaey Bible uses `Naipaammo`).
- **Bible book names** on `wol.jw.org/kne` match Ilocano NWT forms (`Uk-ukom`, `1 Ar-ari`, `Aramid`, `Salmo`, `Isaias`, `Exodo`, `Mateo`, `Lucas`), since Kankanaey congregations use the Ilocano *Baro a Lubong a Patarus ti Nasantuan a Kasuratan* (no full Kankanaey NWT exists).
- **L424 `Hoshea`:** Currently `'Hosea'`, while L425 `Hosea` is `'Oseas'`. In Spanish/Philippine NWT, King Hoshea (2 Kings 17:1) is also rendered `Oseas` (or `Hosea` to distinguish from the prophet)—verify preferred disambiguation (see **KNE-3**).
- **Verse markers `(b5)` (`bersikulo`):** L86, L88, L92 use `(b5)`, `(b10)`, `(b18, 19)`, `(b28)`, etc. This is internally consistent, though in Ilocano origin (see **KNE-4**).

---

## 5. Grammar, Capitalization, Spacing & Typography

| Line | Key | Current `text` | Proposed Fix | Issue |
|---:|---|---|---|---|
| 26 | `jesus_life` | `Panaka iyanak Jesus - 2 K.K.P.` | `Naiyanak si Jesus – 2 K.K.P.` *(or `Panakaiyanak en Jesus – 2 K.K.P.`)* | Split prefix `Panaka iyanak`; missing personal marker |
| 30 | `ww1` | `Gubat Sangalubongan I – 1914–1918 K.P.` | `Gubat Sangalubongan I – 1914–1918` *(see KNE-3)* | Added `K.P.` not present in English |
| 41 | `rome2` | `Maikadua ay pannakaibalud Pablo ed Roma c. 65 K.P., Panaka isurat di 2 Timoteo , Napese si Pablo` | `Maikadua ay pannakaibalud en Pablo ed Roma c. 65 K.P., naisurat nan 2 Timoteo, napese si Pablo` | Split prefix `Panaka isurat`; stray space before comma `Timoteo ,`; mid-sentence capitalization |
| 57 | `69weeks3` | `Rugi di panagserbin Jesus - 29 K.P. ( Luc 3:1, 21 )` | `Rugi di panagserbin Jesus – 29 K.P. (Lucas 3:1, 21)` | Stray spaces inside `( Luc 3:1, 21 )` |
| 61 | `declaration_independence` | `panaka wayawaya di 13 ay kolonia ed Amerika 1776` | `Panakawayawaya di 13 ay kolonia ed Amerika 1776` | Lowercase start + split prefix `panaka wayawaya` |
| 77 | `mohammed` | `Mohammed c. 570-632 K.P.` | `Mohammed c. 570-632` *(see KNE-3)* | Added `K.P.` not present in English |
| 145 | `mongol_empire` | `Imperio di Mongol 1206 – 1294 K.P.` | `Imperio di Mongol 1206 – 1294` *(see KNE-3)* | Added `K.P.` not present in English |
| 155 | `Ibn-Sina` | `Ibn Sina o Avicenna` | `Ibn-Sina o Avicenna` | Missing hyphen in `Ibn-Sina` |
| 395 | `OmriTibni` | `Omri ken Tibni` | `Omri ken Tibni ay nankadwa` *(or keep compact `Omri ken Tibni`)* | Dropped `together` |
| 528 | `inca_empire_c` | `imperio di inca` | `Imperio di Inca` | All-lowercase proper noun phrase |
| 533 | `Al-Ghazali` | `Al Ghazali` | `Al-Ghazali` | Missing hyphen in `Al-Ghazali` |

---

## Questions Before Applying Changes

- **KNE-1:** Apply all unambiguous factual, grammatical, and typographical fixes in Sections 1, 2, and 5 (passive `Nabautisaran si Jesus` on L15, fixing `L18 years_age` from Ilocano prefix `iti edad a` to post-numeral `ay tawen` for `python/6000.py`, restoring `Laud ay Zhou` on L159, restoring `Debora, Jael` on L208, restoring missing `K.K.P.`/`Daniel 9:27`/clauses on L4, L29, L46–47, L58, L68–69, L83, L129, L180, fixing `Schammah` → `Shammah` on L282, `Kena` → `Kenan` on L184, `Anglo-American World Power` on L132, closing `)` on L162, and spacing/capitalization cleanups)?
- **KNE-2:** Should the **89 completely blank active rows** (L135, L166–178, L291, L299–300, L315–379, L534–540) and **64 pure Ilocano prose/label rows** (plus the 22 mixed-particle rows in Section 4B) be fully localized into Kankanaey (using `wol.jw.org/kne` and column 11 `gemini` drafts such as `i-` demonyms and `Saksi en Jehova`, pending native-speaker check), or should shared Ilocano phrasing be retained where Kankanaey speakers commonly use Ilocano?
- **KNE-3:** For **JW conventions & era markers**: (a) standardize all `B.C.E.`/`C.E.`/`BC`/`AD` leaks (L29, L73, L116, L158–159, L161–162, L467) to **`K.K.P.`** / **`K.P.`**, and remove or keep the extra `K.P.` on L30, L77, L145? (b) Keep **`Apocalipsis`** (matching `wol.jw.org/kne`) and the Ilocano NWT title **`“Baro a Lubong a Patarus ti Nasantuan a Kasuratan”`** on L68–69, and how should King `Hoshea` (L424 `Hosea`) vs. prophet `Hosea` (L425 `Oseas`) be distinguished?
- **KNE-4:** For **abbreviations & English titles**: standardize `c.` spacing (`c. 563–c. 483`), keep `(b5)` (*bersikulo*) vs. `(v5)` in L86/L88/L92, and translate English phrases (`The Histories` L106, `Moabite stone` L116, `Cold War` L70, `Acts 7:6` → `Aramid 7:6` L465)?
