# Audit & Proposed Fixes for db/dictionary_es.csv (Branch 6.12)

## Applied Status (2026-12-07, branch 6.12)

- **Updated rows:** **94** active rows in `db/dictionary_es.csv` (column `text` only; header, `L2 version = 6.12`, all 33 `deprecated` rows, and all non-`text` columns preserved byte-for-byte).
- **Confirmed conventions applied:**
  - **ES-1:** Applied all critical, Google Translate, untranslated/typo, and grammar/typography fixes across Sections 1–3 & 5 (`Jamón` → `Cam`, `Jesús bautizó` → `Jesús fue bautizado`, `servicio a Jesús` → `ministerio de Jesús`, `La hora de los jueces` → `Época de los jueces`, `Inflicción`/`imposición` → `Aflicción`, `Letras` → `Cartas`, `do.` → `c.`, `(w20 de mayo)` → `(w20.05)`, `Joseph` → `José`, `(SalmoS 90:10)` → `(Salmo 90:10)`, space after `Hammurabi`, dropped facts on `L4`/`L54`/`L61`/`L355`, `Dionisio el Exiguo`, and RAE/punctuation fixes).
  - **ES-2:** Standardized era markers across 15 rows to compact `a.e.c.` / `e.c.` (matching `L5`–`L6`), circa markers to `c. `, and verse markers to `(v. 5)`.
  - **ES-3:** Standardized `L74` (`“revelación”`) and `L139`–`L141` (`Revelación`) to **`Apocalipsis`** (matching `L134` `Ap` and `L464` `Apocalipsis`, with `L141` `Salmos` → `Salmo`), and aligned `L114`–`L115` (`Lakís`) and Genesis 10 names/demonyms (`L318`–`L347`) with the 2019 JW Spanish *Traducción del Nuevo Mundo*.
  - **ES-4:** Applied review recommendations on `L143` (`Imperio jemer - Período de Angkor`), `L56` (`Biblia del Rey Jacobo 1611`), `L65` (`“La Torre del Vigía de Sión y Heraldo de la Presencia de Cristo” (Zion’s Watch Tower)`), and `L511` (`Xia occidental`).
- **Post-write verification:** 573 lines (1 header + 572 rows), 15 columns per row, LF line endings, 3/3 cuneiform parity (`gilgamesh`, `ur3`, `hammurabi`), `Barak` (`L208`) = `Barac, Débora, Jael`, 0 blank active rows, and 0 ZWSP (`\u200b`).

## Summary of Findings

Out of 539 active translatable rows in [dictionary_es.csv](../dictionary_es.csv) (572 total data rows, 33 `deprecated`), **528** are marked `checked=True` and **11** are `checked=False` (`L2`, `L4`, `L65–L67`, `L135`, `L169`, `L173`, `L349–L351`). Structural and Unicode checks are clean (LF line endings, 15 columns per row, 0 invisible characters, 0 non-NFC strings, 0 cross-script homoglyphs, 0 blank active rows, and 0 copy-paste duplicates across distinct `english` keys).

Despite the high `checked=True` rate, a full row-by-row audit and verification against the 2019 Spanish *Traducción del Nuevo Mundo* on `jw.org/es` flagged **95 active rows** with factual/dropped-content issues, severe Google Translate blunders (`Jamón` for `Ham`, `Jesús bautizó`, `servicio a Jesús`, `La hora de los jueces`, `do.` for `c.`, `(w20 de mayo)`), untranslated English/Latin, inconsistent era/circa/verse markers, a typo in `(SalmoS 90:10)`, and capitalization/NWT terminology mismatches:

| Issue Category | Affected Active Rows | Examples |
|---|---:|---|
| **1. Critical factual, dropped-content, cuneiform & copy-paste bugs** | 8 | `Ham` (L315): **`Jamón`** ("pork ham" → `Cam`); `hammurabi` (L152): missing space before Sumerian cuneiform; `jesus_service` (L25): **`servicio a Jesús`** ("serving Jesus") + `33 E.C.`; `pdf_subject` (L4), `luther` (L54), `declaration_independence` (L61): dropped date span / month / `13 colonias`; `khmer_empire_c` (L143): outdated extra text; `Cush_fn` (L355): singular `Etíope [cusita]` |
| **2. Severe Google Translate blunders** | 11 | `69weeks` (L15): **`Jesús bautizó`** (active voice → `Jesús fue bautizado`); `timespan_judges2` (L22): **`La hora de los jueces`** ("Hour of the judges"); `affliction` / `affliction1` (L83, L101): **`Inflicción`** / **`imposición`** (→ `Aflicción`); `king_north5` (L95): **`(w20 de mayo)`** (read `w20 May` as May 20 → `w20.05`); `lachish_letters` (L114): **`Letras`** (→ `Cartas`); `king_south` (L88): `a la batalla Actium`; `Angloamerica2` (L132): missing `La potencia mundial`; `xia-dynasty2` (L159) & `francia` (L173): **`do.`** hallucinated for `c.`; `pdf_title` (L3): `visualizados` |
| **3. Untranslated English/Latin, proper names & Genesis 10 NWT names** | 16 | `joseph_jacob_reunited` (L162): **`Joseph`** + `Gen` + `47: 9`; `Dionysius_Exiguus` (L149): `Dionisio Exiguus` (→ `Dionisio el Exiguo`); `Sheleph` (L339), `Hazarmaveth` (L340), `Casluh` (L331) untranslated; `Jerah` (L341), `Diklah_Obal` (L344), `Sheba_Ophir` (L346), `Havilah` (L347) non-NWT; `american_civil_war` (L170), `black_death` (L176), `erasmus` (L53), `king_james` (L56), `watchtower` (L65), `lachish_reliefs` (L115), `mesha_stele` (L116) |
| **4. Era / circa / verse markers & JW NWT consistency** | 25 | Secular/mixed eras (`a.C.`, `aC`, `a. C.`, `a.c.`, `d.C.`, `d.c.`, `E.C.`) vs. `a.e.c.`/`e.c.`; broken `c.563`, `c 100`; raw English `(v5)`/`(v28)`; mixed `Ap`/`Apocalipsis` (L134, L464) vs. `Revelación` (L139–L141) & lowercase `“revelación”` (L74); typo **`(SalmoS 90:10)`** (L314); abbreviated `Mar`/`Dan`/`Mat` (L179) |
| **5. Grammar, capitalization & typography** | 35 | Lowercase geographic **`las américas`** + lowercase starts (`L58`, `L60`); 12 lowercase Genesis 10 names/demonyms (`L318–L327`, `L329`, `L343`, `L345`); RAE adjective capitalization (`Zhou Occidental`/`Oriental`, `Imperio Bizantino`/`Otomano`, `Reino Lombardo`); English commas in Spanish dates (`L158`, `L161`); trailing periods (`L52`, `L66`, `L68`, `L81`, `L180`); phrasing (`L20`, `L36`, `L41`, `L49`, `L76`, `L87`, `L511`, `L537`) |

> **Verified Authentic JW Spanish NWT Items (Do Not Change):**
> - **L19 `age_kings`** (`años`, `english` = `' '`): Intentional layout setting for Spanish post-numeral age phrasing (`a la edad de X años`).
> - **L208 `Barak`** (`Barac, Débora, Jael`): Complete and matches `jw.org/es`.
> - **L380–L434 (Kings & Prophets)**: `Rehoboam` (L380), `Jehoram` (L384, L398), `Jehoacaz` (L400, L415), `Jehosafat` (L383), `Jehoás` (L387, L402), `Jehoiaquim` (L416), `Pécah` (L423), `Pecahías` (L422), `Hosea` (L424, verified in JW Spanish Appendix A6-B), `Salum` (L420), and `Menahem` (L421) all match the official JW Spanish NWT Appendix A6-A / A6-B on `jw.org/es`.
> - **L445–L456 (`daniel2_1`–`daniel2_12`)**: Cleanly localized to match JW Spanish NWT Appendix B9.
> - **L135 `peace_security`** (`PdL 26/2, 25/11`): `PdL` accurately localizes `QfR` (*Preguntas de los lectores*).

---

## 1. Critical Factual, Dropped-Content, Cuneiform & Copy-Paste Bugs

| Line | Key | English | Current `text` | Proposed Fix | Issue |
|---:|---|---|---|---|---|
| 4 | `pdf_subject` | Timeline of human history from 4000 B.C.E. to present | `Cronología de la humanidad` | `Cronología de la historia humana desde 4000 a.e.c. hasta la actualidad` | Truncated; **dropped date span `from 4000 B.C.E. to present`** (`checked=False`) |
| 25 | `jesus_service` | 3.5 years of Jesus’ service, executed Nisan 14, 33 C.E. | `Tres años y medio de servicio a Jesús, ejecutado el 14 de Nisán de 33 E.C.` | `3,5 años de ministerio de Jesús, ejecutado el 14 de nisán de 33 e.c.` *(or `Tres años y medio de servicio de Jesús...`)* | Inverted meaning **`servicio a Jesús`** ("serving Jesus" instead of Jesus' own ministry/service) + uppercase `E.C.` |
| 54 | `luther` | Luther Bible translation in September 1522 | `Traducción de la Biblia de Lutero 1522` | `Traducción de la Biblia de Lutero en septiembre de 1522` | **Dropped month `September`** |
| 61 | `declaration_independence` | Declaration of Independence of 13 colonies in America 1776 | `Declaración de independencia en América 1776` | `Declaración de Independencia de las 13 colonias en América, 1776` | **Dropped `of 13 colonies`** |
| 143 | `khmer_empire_c` | Khmer Empire - Angkor period | `Imperio Jemer - Edad dorada: Suryavarman II - Angkor Wat` | `Imperio jemer - Período de Angkor` *(or keep extra context; see ES-4)* | Diverges from `english` (`Edad dorada: Suryavarman II - Angkor Wat` duplicates L98) + capitalized `Jemer` |
| 152 | `hammurabi` | Hammurabi 𒄩𒄠𒈬𒊏𒁉 | `Hammurabi𒄩𒄠𒈬𒊏𒁉` | `Hammurabi 𒄩𒄠𒈬𒊏𒁉` | **Missing space** before Sumerian cuneiform signs (contrast L117, L151, and `english`) |
| 315 | `Ham` | Ham | `Jamón` | `Cam` | **Critical Google Translate homonym error**: `Jamón` ("pork ham") instead of Noah's son **`Cam`** (Génesis 10, `jw.org/es`) |
| 355 | `Cush_fn` | 7) Ethiopians [Cushites]: 2 Kings 19:9 | `7) Etíope [cusita]: 2 Reyes 19:9` | `7) Etíopes [cusitas]: 2 Reyes 19:9` | Singular `Etíope [cusita]` while `english` and all other footnotes (L349–L369) are plural |

---

## 2. Severe Google Translate Blunders

| Line | Key | English | Current `text` | Proposed Fix | Issue |
|---:|---|---|---|---|---|
| 3 | `pdf_title` | 6,000 Years of Human History — A Timeline | `6000 años de historia humana visualizados` | `6000 años de historia humana — Una línea de tiempo` | Outdated phrasing (`visualizados`) from pre-sync `english` |
| 15 | `69weeks` | Jesus baptized autumn 29 C.E. | `Jesús bautizó en el otoño de 29 e.c.` | `Jesús fue bautizado en el otoño de 29 e.c.` | **Active voice `bautizó`** means "Jesus baptized [someone]" instead of passive `fue bautizado` |
| 22 | `timespan_judges2` | Time of the judges | `La hora de los jueces` | `Época de los jueces` | Literal **`La hora`** ("hour/o'clock") instead of `Época` |
| 83 | `affliction` | 400-year affliction (Acts 7:6) – Ishmael 1913 B.C.E. | `Inflicción de 400 años (Hechos 7:6) – Ismael 1913 a.e.c.` | `Aflicción de 400 años (Hechos 7:6) – Ismael 1913 a.e.c.` | False friend **`Inflicción`** from former `infliction` key; Spanish NWT Acts 7:6 uses **`aflicción`** |
| 88 | `king_south` | Ptolemy I, II, III, IV (v11, 12), V (v15, 16) to the Battle of Actium 31 B.C.E. | `Ptolomeo I, II, III, IV (v11, 12), V (v15, 16) a la batalla Actium 31 a.e.c.` | `Ptolomeo I, II, III, IV (v. 11, 12), V (v. 15, 16) hasta la batalla de Accio, 31 a.e.c.` | Garbled **`a la batalla Actium`** (missing `hasta` + `de`) + raw `(v11, 12)`, `(v15, 16)` |
| 95 | `king_north5` | Russia since 2017 (w20 May) | `Rusia desde 2017 (w20 de mayo)` | `Rusia desde 2017 (w20.05)` *(or `(w20 mayo)`)* | Misread Watchtower ref `(w20 May)` as calendar date **"20 de mayo"** (`jw.org/es` uses `w20.05` / mayo 2020) |
| 101 | `affliction1` | 400-year affliction | `400 años de imposición` | `400 años de aflicción` | Mistranslated **`imposición`** ("imposition") instead of **`aflicción`** |
| 114 | `lachish_letters` | Lachish letters c. 590 B.C.E. | `Letras de Laquis c. 590 a.e.c.` | `Cartas de Lakís c. 590 a.e.c.` *(or `Cartas de Laquis`)* | **`Letras`** ("alphabet characters") instead of **`Cartas`** ("correspondence") |
| 132 | `Angloamerica2` | The Anglo-American World Power is symbolized by the feet of iron mixed with clay in the prophecy in Daniel 2:33, 41-43 | `Anglo-americano está simbolizado por los pies de hierro mezclados con barro en la profecía de Daniel 2:33, 41-43` | `La potencia mundial angloamericana está simbolizada por los pies de hierro mezclado con barro en la profecía de Daniel 2:33, 41-43` | Dropped `World Power` (`Anglo-americano` alone reads like an adjective/person); `jw.org/es` uses `potencia mundial angloamericana` |
| 159 | `xia-dynasty2` | c. 2070 – c. 1600 B.C.E.; era first alluded to during the Western Zhou period | `do. 2070 - c. 1600 aC, menciones más tempranas durante el período de Zhou occidental` | `c. 2070 – c. 1600 a.e.c.; época aludida por primera vez durante el período Zhou occidental` | Google Translate hallucinated **`do.`** for `c.`; `aC` → `a.e.c.`; awkward `menciones más tempranas` |
| 173 | `francia` | c. 481/509 – 843, Merovingian until 751, then Carolingian | `do. 481/509 – 843, merovingio hasta 751, luego carolingio` | `c. 481/509 – 843, merovingios hasta 751, luego carolingios` | Same Google Translate hallucination **`do.`** for `c.` (`checked=False`) |

---

## 3. Untranslated English/Latin, Proper Names & Genesis 10 NWT Alignment

| Line | Key | English | Current `text` | Proposed Fix | Issue |
|---:|---|---|---|---|---|
| 53 | `erasmus` | Greek text of Christian Greek Scriptures published by Desiderius Erasmus of Rotterdam 1516 | `Texto griego de las Escrituras Griegas Cristianas publicado por Desiderio Erasmo de Rotterdam 1516` | `Texto griego de las Escrituras Griegas Cristianas publicado por Desiderio Erasmo de Róterdam en 1516` | Missing accent on `Róterdam` (RAE) and preposition `en` |
| 56 | `king_james` | King James Bible 1611 | `Biblia King James 1611` | `Biblia del Rey Jacobo 1611` *(or keep `Biblia King James 1611`; see ES-4)* | Untranslated title; `jw.org/es` uses *Versión del Rey Jacobo* |
| 65 | `watchtower` | First issue of “Zion’s Watch Tower and Herald of Christ’s Presence” published in 1879 | `El primer número de “Zion’s Watch Tower and Herald of Christ’s Presence” se publica en 1879` | `El primer número de “La Torre del Vigía de Sión y Heraldo de la Presencia de Cristo” (Zion’s Watch Tower) se publica en 1879` *(or keep English title; see ES-4)* | Untranslated magazine title (`checked=False`) |
| 115 | `lachish_reliefs` | Lachish reliefs c. 681 B.C.E. | `Relieves de Laquis c. 681 a.e.c.` | `Relieves de Lakís c. 681 a.e.c.` *(see ES-3)* | `jw.org/es` uses **`Lakís`** (vs. secular `Laquis`) |
| 116 | `mesha_stele` | Mesha Stele (Moabite stone) c. 840 B.C.E. | `Estela de Mesha (piedra moabita) c. 840 a.e.c.` | `Estela de Mesá (piedra moabita) c. 840 a.e.c.` | `jw.org/es` uses **`Estela de Mesá`** |
| 149 | `Dionysius_Exiguus` | Dionysius Exiguus, inventor of Anno Domini | `Dionisio Exiguus, inventor del Anno Domini` | `Dionisio el Exiguo, inventor del Anno Domini` | Hybrid Spanish-Latin `Dionisio Exiguus`; `jw.org/es` uses **`Dionisio el Exiguo`** |
| 162 | `joseph_jacob_reunited` | Joseph and Jacob reunited in Egypt – 1728 B.C.E. (Gen 45:11; 47:9) | `Joseph y Jacob se reunieron en Egipto - 1728 a.e.c. (Gen 45:11; 47: 9)` | `José y Jacob se reunieron en Egipto – 1728 a.e.c. (Génesis 45:11; 47:9)` | Untranslated English **`Joseph`** (L82, L203 use `José`), unaccented English **`Gen`**, and stray space **`47: 9`** |
| 170 | `american_civil_war` | American Civil War 1861-1865 | `Guerra civil americana 1861-1865` | `Guerra de Secesión estadounidense 1861-1865` *(or `Guerra Civil estadounidense 1861-1865`)* | Anglicism `americana` instead of `estadounidense` |
| 176 | `black_death` | Black Death 1346-1353 | `Muerte negra 1346-1353` | `Peste negra 1346-1353` | Literal calque `Muerte negra` instead of standard Spanish `Peste negra` |
| 331 | `Casluh` | Casluh | `Casluh` | `Casluhim` *(or keep `Casluh`)* | Spanish NWT (Génesis 10:14) uses **`Casluhim`** (also note L354 footnote uses `Casluh_fn`) |
| 339 | `Sheleph` | Sheleph | `Sheleph` | `Sélef` | Untranslated English; Spanish NWT (Génesis 10:26) uses **`Sélef`** |
| 340 | `Hazarmaveth` | Hazarmaveth | `Hazarmaveth` | `Hazarmávet` | Untranslated English; Spanish NWT (Génesis 10:26) uses **`Hazarmávet`** |
| 341 | `Jerah` | Jerah | `Jerá` | `Jérah` | Spanish NWT (Génesis 10:26) uses **`Jérah`** |
| 344 | `Diklah_Obal` | Diklah, Obal | `Diklá, Obal` | `Diclá, Obal` | Foreign `k`; Spanish NWT (Génesis 10:27) uses **`Diclá, Obal`** |
| 346 | `Sheba_Ophir` | Sheba, Ophir | `Saba, Ofir` | `Seba, Ofir` | Protestant `Saba` vs. Spanish NWT (Génesis 10:28-29) **`Seba, Ofir`** |
| 347 | `Havilah` | Havilah | `Havila` | `Havilá` | Missing accent; Spanish NWT (Génesis 10:29) uses **`Havilá`** |

---

## 4. Era Markers, Circa / Verse Markers & JW Spanish NWT Consistency

### A. Era Markers (`a.e.c.` / `e.c.`)
Lines L5–L6 (`checked=True`) establish compact **`a.e.c.`** and **`e.c.`** (used across ~45 rows), whereas **15 rows** mix secular, uppercase, or unpunctuated era forms (note `jw.org/es` prose uses spaced `a. e. c.` / `e. c.` — see **ES-2**):

| Lines | Current Era Forms | Proposed `a.e.c.` / `e.c.` |
|---|---|---|
| L25 *(Sec. 1)*, L108, L148 | `33 E.C.`, `170 E.C.`, `200 E.C.` | `33 e.c.`, `170 e.c.`, `200 e.c.` |
| L73, L112 | `1008 d.c.`, `100 d.C.` | `1008 e.c.`, `100 e.c.` |
| L105, L107, L110, L111 | `196 a.C.`, `322 a.C.`, `348 a.C.`, `399 a.C.` | `196 a.e.c.`, `322 a.e.c.`, `348 a.e.c.`, `399 a.e.c.` |
| L106, L109, L159 *(Sec. 2)* | `425 aC`, `495 aC`, `1600 aC` | `425 a.e.c.`, `495 a.e.c.`, `1600 a.e.c.` |
| L113, L130 | `43 a. C.`, `232 a. C.` | `43 a.e.c.`, `232 a.e.c.` |
| L466 | `770-256 a.c.` | `770-256 a.e.c.` |

### B. Circa (`c.`) & Verse (`(v5)`) Standardization
- **Missing space / period in `c.`**:
  - L75 `buddha`: `c.563-c.483` → **`c. 563 – c. 483`**
  - L78 `confucius`: `c.551-c.479` → **`c. 551 – c. 479`**
  - L106 `Herodotus`, L109 `Pythagoras`, L110 `Plato`, L111 `Socrates`, L112 `Josephus`: `484-c. 425` (etc.) → **`c. 484 – c. 425`** (add spaces around en-dash; note L106 `english` has `484–425` while Spanish already includes second `c.`)
  - L108 `Ptolemy`: `c 100 – c. 170 E.C.` → **`c. 100 – c. 170 e.c.`** (missing period on first `c`)
  - L159, L173 *(Sec. 2)*: `do.` → **`c.`**
- **Raw English verse markers `(v5)`**:
  - L86 `king_north`: `(v5)`, `(v10)`, `(v18, 19)`, `(v20)`, `(v21-24)` → **`(v. 5)`, `(v. 10)`, `(v. 18, 19)`, `(v. 20)`, `(v. 21-24)`** (or `vv. 18, 19`, `vv. 21-24`)
  - L88 `king_south` *(Sec. 2)*: `(v11, 12)`, `(v15, 16)` → **`(v. 11, 12)`, `(v. 15, 16)`**
  - L92 `king_north2`: `(v28)`, `(v29)`, `(v30b)`, `(v31a)` → **`(v. 28)`, `(v. 29)`, `(v. 30b)`, `(v. 31a)`**

### C. JW Spanish NWT Book Names & Typo Fixes
Verified on `jw.org/es` (2019 *Traducción del Nuevo Mundo*):
- **`Apocalipsis` vs. `Revelación`**: The 2019 revised Spanish NWT adopted **`Apocalipsis`** (already used on L464 `Apocalipsis 12:9` and L134 `Ap 17:3, 15-18; 18:9, 10`), replacing older `Revelación`. Four rows still use the older/lowercase name:
  - L74 `john`: `Juan escribe “revelación”...` → **`Juan escribe “Apocalipsis”...`** (or `el Apocalipsis`)
  - L134 `destruction_babylon`: `(Ap 17:3, 15-18; 18:9, 10)` → spell out **`(Apocalipsis 17:3, 15-18; 18:9, 10)`** for consistency (or keep `Ap` if compact box)
  - L139 `armageddon`: `(Revelación 16:14, 16; ...)` → **`(Apocalipsis 16:14, 16; ...)`**
  - L140 `millennium`: `(Revelación 5:9, 10; 20:4, 6)` → **`(Apocalipsis 5:9, 10; 20:4, 6)`**
  - L141 `great_crowd`: `(Revelación 7:9, 14; Salmos 37:9-11)` → **`(Apocalipsis 7:9, 14; Salmo 37:9-11)`**
- **Book-name typo & abbreviations**:
  - L314 `life-expectancy2`: `(SalmoS 90:10)` → **`(Salmo 90:10)`** (capital **`S`** typo + singular `Salmo`)
  - L179 `tribulation`: `(Mar 13:19; Dan 12:1; Mat 24:21, 22)` → **`(Marcos 13:19; Daniel 12:1; Mateo 24:21, 22)`** (unpunctuated abbreviations `Mar`, `Dan`, `Mat` inconsistent with spelled-out names elsewhere)
  - L300 `Dumah_Massa`: `Duma, Massa` → **`Dumá, Masá`** (Spanish NWT Génesis 25:14)

---

## 5. Grammar, Capitalization & Typography

| Line | Key | Current `text` | Proposed Fix | Issue |
|---:|---|---|---|---|
| 20 | `wilderness` | `Israel en el desierto 1513 a 1473 a.e.c. - 40 años` | `Israel en el desierto 1513 a 1473 a.e.c. – 40 años` | ASCII hyphen `-` instead of en-dash `–` (compare L13, L21, L27) |
| 36 | `circumcision` | `Cuestión de circuncisión en Antioquía, conferencia en Jerusalén c. 49 e.c.` | `Cuestión de la circuncisión en Antioquía, conferencia en Jerusalén c. 49 e.c.` | Missing article `la` |
| 41 | `rome2` | `El segundo encarcelamiento de Pablo en Roma c. 65 e.c., 2 Timoteo escrito, Pablo ejecutado` | `Segundo encarcelamiento de Pablo en Roma c. 65 e.c., se escribe 2 Timoteo, Pablo es ejecutado` | Unnatural passive calque `2 Timoteo escrito` |
| 49 | `event_1914` | `Fin del tiempo de las naciones (Lucas 21:24), el reino de Dios comienza a gobernar en el cielo 1914 e.c.` | `Fin del tiempo de las naciones (Lucas 21:24), el Reino de Dios comienza a gobernar en el cielo en 1914 e.c.` | Capitalize `Reino de Dios` (matching L29, L140) |
| 52 | `gutenberg` | `Biblia de Gutenberg impresa en 1455.` | `Biblia de Gutenberg impresa en 1455` | Stray trailing period |
| 58 | `ransom` | `mitad de semana “el sacrificio cesará” Daniel 9:27` | `Mitad de semana: “el sacrificio cesará” (Daniel 9:27)` | Lowercase start |
| 60 | `columbus` | `fin del periodo precolombino en las américas 1492` | `Fin del periodo precolombino en América, 1492` | Lowercase start **`fin`** + lowercase proper noun **`américas`** |
| 66 | `jehovahs_witnesses` | `Los Estudiantes de la Biblia adoptaron un nuevo nombre: Testigos de Jehová (Isaías 43:10, 12) en Columbus, Ohio, 1931.` | `Los Estudiantes de la Biblia adoptaron un nuevo nombre: Testigos de Jehová (Isaías 43:10, 12) en Columbus, Ohio, 1931` | Stray trailing period (`checked=False`) |
| 68 | `new_world_translation1` | `La “Traducción del Nuevo Mundo de las Santas Escrituras”, publicada en Manchester, Inglaterra, el 18 de junio de 1960, reintroduce el nombre Jehová en muchas partes de la Biblia.` | `La “Traducción del Nuevo Mundo de las Santas Escrituras”, publicada en Manchester, Inglaterra, el 18 de junio de 1960, reintroduce el nombre Jehová en muchas partes de la Biblia` | Stray trailing period |
| 76 | `buddha2` | `Buda alternativamente c. 480-400 a.e.c.` | `Buda, según otra datación, c. 480-400 a.e.c.` | Literal calque `alternativamente` ("taking turns") |
| 81 | `10plagues` | `1513 a.e.c. Egipto recibe 10 plagas.` | `1513 a.e.c. Egipto recibe 10 plagas` | Stray trailing period |
| 87 | `king_north1` | `Rey del norte` | `Rey del Norte` | Capitalization consistency with L89/L91 `Rey del Sur` and L164 `Rey del Norte` |
| 158 | `maya_calendar` | `El comienzo calculado del calendario maya 11 de agosto, 3114 a.e.c.` | `Inicio calculado del calendario maya: 11 de agosto de 3114 a.e.c.` | English comma before year (`agosto, 3114` → `agosto de 3114`) + article `El` |
| 161 | `tres_zapotes` | `3 de septiembre, 32 a.e.c.` | `3 de septiembre de 32 a.e.c.` | English comma before year in Spanish date |
| 180 | `timeline_created` | `Línea de tiempo creada en 2023, el año más caluroso de la historia y los últimos 125.000 años.` | `Línea de tiempo creada en 2023, el año más caluroso de la historia y los últimos 125.000 años` | Stray trailing period |
| 318–327 | `Heth` … `Hamathite` | `heth`, `jebuseo`, `amorreo`, `girgasita`, `hevita`, `Arquita`, `sinita`, `arvadita`, `zemarita`, `hamatita` | `Het`, `Jebuseo`, `Amorreo`, `Guirgaseo`, `Heveo`, `Arqueo`, `Sineo`, `Arvadeo`, `Zemareo`, `Hamateo` | 9 lowercase entries + non-NWT `-ita` endings vs. Génesis 10:15-18 (`jw.org/es`) |
| 329 | `Nimrod` | `nimrod` | `Nimrod` | Lowercase proper name |
| 343 | `Uzal` | `uzal` | `Uzal` | Lowercase proper name |
| 345 | `Abimael` | `abimael` | `Abimael` | Lowercase proper name |
| 511 | `western-xia_c` | `Imperio tangut` | `Xia occidental` *(or keep `Imperio tangut`; see ES-4)* | Uses ethnic empire name while L509–L519 use dynasty names |
| 516 | `western-zhou_c` | `Zhou Occidental` | `Zhou occidental` | RAE lowercase adjective (matching L159, L518–L519) |
| 517 | `eastern-zhou_c` | `Zhou Oriental` | `Zhou oriental` | RAE lowercase adjective (matching L159, L518–L519) |
| 525 | `byzantine_empire_c` | `Imperio Bizantino` | `Imperio bizantino` | RAE lowercase gentilicio (matching L145 `Imperio mongol`, L528 `Imperio incaico`) |
| 526 | `ottoman_empire_c` | `Imperio Otomano` | `Imperio otomano` | RAE lowercase gentilicio |
| 537 | `revival_le_dynasty_c` | `Señorío Trịnh y Señorío Nguyễn` | `Señores Trịnh y señores Nguyễn` | `Señorío` ("lordship/domain") vs. plural rulers `Señores` (`lords`) |
| 540 | `lombard_c` | `Reino Lombardo` | `Reino lombardo` | RAE lowercase gentilicio |

---

## Questions Before Applying Changes

- **ES-1:** Apply all unambiguous critical, Google Translate, untranslated/typo, and grammar fixes (Sections 1–3 & 5: `Jamón` → `Cam`, `Jesús bautizó` → `Jesús fue bautizado`, `servicio a Jesús` → `ministerio de Jesús`, `La hora de los jueces` → `Época de los jueces`, `Inflicción`/`imposición` → `Aflicción`, `Letras` → `Cartas`, `do.` → `c.`, `(w20 de mayo)` → `(w20.05)`, `Joseph` → `José`, `(SalmoS 90:10)` → `(Salmo 90:10)`, space after `Hammurabi`, dropped facts on L4/L54/L61/L355, `Dionisio el Exiguo`, and capitalization/typography)?
- **ES-2:** Standardize all secular/uppercase/unpunctuated era markers (`a.C.`, `aC`, `a. C.`, `a.c.`, `d.C.`, `d.c.`, `E.C.`) across 15 rows to compact **`a.e.c.`** / **`e.c.`** (matching L5–L6) or to spaced **`a. e. c.`** / **`e. c.`** (as printed in prose on `jw.org/es`), and standardize all circa/verse markers to **`c. `** and **`(v. 5)`**?
- **ES-3:** Standardize L74 (`“revelación”`) and L139–L141 (`Revelación`) to **`Apocalipsis`** (2019 JW Spanish NWT, matching L134 and L464), and align L114–L115 (`Laquis` → **`Lakís`**) and Genesis 10 names/demonyms (`L318–L347`: `Het`, `Guirgaseo`, `Heveo`, `Arqueo`, `Sineo`, `Arvadeo`, `Zemareo`, `Hamateo`, `Casluhim`, `Sélef`, `Hazarmávet`, `Diclá`, `Seba`, `Havilá`) with the 2019 Spanish NWT?
- **ES-4:** On L143 (`khmer_empire_c`), replace the outdated subtitle `Imperio Jemer - Edad dorada: Suryavarman II - Angkor Wat` with `Imperio jemer - Período de Angkor` (matching `english`) or keep the extra context; and on L56 (`Biblia King James 1611` vs. `Biblia del Rey Jacobo 1611`), L65 (`Zion’s Watch Tower...` vs. Spanish title), and L511 (`Imperio tangut` vs. `Xia occidental`), keep the existing familiar forms or align literally with `english`?
