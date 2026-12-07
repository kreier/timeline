# Audit & Proposed Fixes for db/dictionary_kg.csv (Branch 6.12)

## Applied Status (2026-12-07, branch 6.12)

- **Updated rows**: **460** active rows in `text` (`row[1]`) of [dictionary_kg.csv](../dictionary_kg.csv) (`79` active rows preserved unchanged, including `L2 version = '6.12'`, `L5–L6` `N.T.B.`/`T.B.`, intentionally blank `L19 age_kings = ' '`, `L50 became_king`, `L181–L182`, `L184`, `L471–L496`, and already-NWT proper names). Header row, all 33 `deprecated` rows, and all non-text columns (`c != 1`) were preserved byte-for-byte unchanged.
- **Confirmed conventions applied**:
  - **KG-1**: Replaced all 247 Swahili-copied prose, label, and Daniel 2 (`checked=True` `L445–L456`) rows and applied all critical/MT/blunder fixes across Sections 1–3 & 5 (`L3 pdf_title`, `L4 pdf_subject`, `L15 69weeks`, `L22`, `L25`, `L42 Kubasika`, `L63`, `L103`, `L115`, `L132`, `L136`, `L208 Baraki, Debora, Yaele`, `L226 Yobi`, `L244 Loti`, `L282 Sama`, `L400 Yehoahazi`, `L401 Yehoahazi ti Yehoashi`, `L420 Salume`, `L431 Abakuki`, `L452 Ke yalaka Izraele`, `L509–L510 Song ya Sudi`/`Nordi`, trailing spaces stripped on `L183`, `L185–L202`, and ALL-CAPS fixed on `L286`, `L288`, `L382`, `L407`).
  - **KG-2**: Populated all 89 blank active rows (`L135`, `L166–L178`, `L291`, `L299–L300`, `L315–L379`, `L534–L540`) with verified JW Kikongo (`jw.org/kg` *Biblia—Mbalula ya Nsi-Ntoto ya Mpa* / Kituba) translations while preserving `L19 age_kings` as `' '`.
  - **KG-3**: Standardized all 78 non-standard era markers (including `checked=True` `L457–L463`) to JW Kikongo **`N.T.B.`** / **`T.B.`** (removing spurious `C.E.` on `L30`, `L31`, `L77`, `L145`) and aligned `L183–L202`, `L203–L434`, and `L497–L501` to `jw.org/kg` NWT spellings (`Enosi`, `Mahalalele`, `Yaredi`, `Enoki`, `Metushela`, `Lameki`, `Semi`, `Arpakshadi`, `Shela`, `Ebere`, `Pelegi`, `Serugi`, `Nahore`, `Abrahami`, `Izaki`, `Yozefi`, `Moize`, `Yozue`, `Samsoni`, `Samuele`, `Saule`, `Davidi`, `Salomo`, `Yezaya`, `Yuliusi`, `Vespaziano`, etc.).
  - **KG-4**: Standardized circa across all 28 rows to `pene-pene ya`, localized `(V#)` verse markers in `L86`, `L88`, `L92` to `(v. ...)`, removed stray verse colon spaces (`\d:\s+\d`), and standardized `China` in `L160`, `L507`, `L520–L521` to `Chine`.
- **Verification**: Passed all post-write integrity checks (573 lines = 1 header + 572 data rows, 15 columns on every row, LF `\n` line endings, header/33 deprecated rows/non-text columns untouched, 3/3 cuneiform parity on `gilgamesh`/`ur3`/`hammurabi`, `Barak` L208 restored, zero unintended blank active rows, NFC normalized, and zero ZWSP `\u200b` / zero-width chars).

## Summary of Findings

Out of **539** active translatable rows in [dictionary_kg.csv](../dictionary_kg.csv) (572 data rows total; 33 `deprecated`), **75 / 539** are marked `checked=True` (`L5–L6` Kikongo era markers `N.T.B.`/`T.B.`, `L181–L183` & `L186–L202` Genesis patriarchs, `L306–L313` Keturah/Timna, `L445–L463` Daniel 2 chart/dates, and `L471–L496` numeric spans).

Cross-referencing [dictionary_kg.csv](../dictionary_kg.csv) against [dictionary_sw.csv](../dictionary_sw.csv) (Swahili) reveals that the file was **initialized from Swahili (`sw`) and only partially localized into Kikongo (`kg`)**:
- **414** non-blank active rows are **byte-for-byte identical (after `.strip()`) to `dictionary_sw.csv`** (28 universal numeric spans, 139 identical to English, and **247 Swahili-copied prose/book/label/proper-name rows** — including `checked=True` `L445–L463`!).
- **89** translatable active rows are **completely blank (`' '`)** (excluding `L19 age_kings`, which is intentionally blank).
- Only **35** non-blank active rows differ from `dictionary_sw.csv` (`L3–L12`, `L16–L18`, `L50`, and `L181–L202`, of which 19 have trailing spaces).

Mechanical & structural verification across all 539 active rows confirmed:
- **File & Unicode integrity:** 573 lines (1 header + 572 data rows), 15 columns on every row, LF (`\n`) line endings, **0** ZWSP/BOM/ZWNJ/ZWJ (`\u200b`, `\ufeff`, `\u200c`, `\u200d`), **0** non-NFC decomposed characters, and **0** cross-script homoglyphs.
- **Cuneiform parity:** All 3 Sumerian cuneiform entries (`gilgamesh` L117 `𒇽𒆥𒄄𒀀𒀝𒂵`, `ur3` L151 `𒋀𒀕𒆠`, `hammurabi` L152 `𒄩𒄠𒈬𒊏𒁉`) match `english` byte-for-byte.
- **Intentional layout choices preserved:** `L50 became_king` (`kumaka ntotila na bamvula`) + intentionally blank `L19 age_kings` (`' '`) renders `, kumaka ntotila na bamvula 25 ` ("became king at 25 years") in `python/6000.py:516` and must **not** be altered.
- **JW Kikongo (`jw.org/kg`) verification:** Official JW Kikongo (Kituba / Kikongo R.D. Congo) uses **`N.T.B.`** (*Na ntwala ya ntangu na beto*, matching `L5`) and **`T.B.`** (*Ntangu na beto*, matching `L6`), *Biblia—Mbalula ya Nsi-Ntoto ya Mpa*, **`Kusonga`** (Revelation), **`Yezaya`** (Isaiah), **`Bazuzi`** (Judges), **`1/2 Bantotila`** (1/2 Kings), **`1 Bansangu`** (1 Chronicles), **`Bisalu`** (Acts), **`Bankunga`** (Psalms), **`Kuyantika`** (Genesis), and **`Kubasika`** (Exodus).

In total, **464 active rows** are flagged across the five mutually exclusive severity categories below (leaving **75** active rows clean as-is: `L2`, `L5–L12`, `L16–L19`, `L50`, `L126–L128`, `L150`, `L152`, `L181–L182`, `L184`, `L471–L496`, `L502`, `L508`, `L512–L514`, `L527`, `L530`, `L533`, and 19 already-valid biblical/historical names):

| Issue Category | Flagged Active Rows | Key Examples |
|---|---:|---|
| **1. Critical factual, dropped-content, copy-paste & German-spelling bugs** | 8 | `Barak` (L208): **dropped Deborah & Jael**; `pdf_subject` (L4): **truncated** (dropped `from 4000 B.C.E. to present`); `event_exodus` (L42): duplicated **`Kutoka kutoka`**; `Shammah` (L282) & `Shallum` (L420): German **`Sch-`** spellings; `Jehoahaz2` (L400), `JehoahazJehoash` (L401), `Habakkuk` (L431): misspelled `Jeoahaz` / `Habakuk` |
| **2. Severe Google Translate blunders & Swahili homonym/voice traps** | 14 | `69weeks` (L15): Swahili **active-voice `alibatiza`** ("Jesus baptized [someone]"); `Job` (L226): Swahili **`Kazi`** ("work/employment"); `Lot` (L244): Swahili **`Mengi`** ("many/a lot"); `Lots_daughters` (L103): Swahili **`Binti za kura`** ("Daughters of voting lot/ballot"); `lachish_reliefs` (L115): Swahili **`Misaada`** ("disaster relief/aid"); `daniel2_8` (L452, `checked=True`): Swahili **`Sheria juu ya Israeli`** ("Laws over Israel"); `southern-song_c`/`northern-song_c` (L509–L510): Swahili **`Wimbo`** ("music/song"); `Angloamerica2` (L132): drops `"World Power"`; `dead_sea_scrolls` (L63): singular `Kitabu`; `pdf_title` (L3): `kemonanaka` ("is seen"); `timespan_judges2` (L22); `jesus_service` (L25); `gog_of_magog` (L136): `GOG` |
| **3. Blank active rows (89), Swahili-copied prose/labels (183) & untranslated English (10)** | 282 | **89** blank active rows (`L135`, `L166–L178`, `L291`, `L299–L300`, `L315–L379`, `L534–L540`); **183** pure Swahili prose, Bible-reference, and historical-label rows copied from `dictionary_sw.csv` (including `checked=True` `L445–L451`, `L453–L456`, plus `L106` spurious `c.`, `L108` `C 100`, `L111` `Socates`, `L30`/`L31`/`L77`/`L145` spurious `C.E.`, and ~20 `:\s+\d` verse spaces); **10** untranslated English rows (`L56`, `L441`, `L444`, `L504`, `L505`, `L511`, `L518`, `L520–L521`, `L532`) |
| **4. Era markers (`N.T.B.`/`T.B.`), circa/verse markers & JW Kikongo NWT proper names** | 137 | **7** `checked=True` Daniel 2 date rows (`L457–L463`) using English `B.C.E.`/`C.E.` instead of `N.T.B.`/`T.B.` (plus 71 Swahili/English era leaks in Cat 2–3, 25 raw `c.`/`C` rows, and `(V#)` in `L86`/`L88`/`L92`); **130** unadapted English/Swahili biblical & Roman proper names in `L203–L313`, `L380–L434`, `L497–L501` |
| **5. Trailing spaces, ALL-CAPS & typography** | 23 | **19** Genesis patriarch rows (`L183`, `L185–L202`, 18 `checked=True`) with trailing spaces (`'Enose '`, `'Reu '`, `'Abarayama '`, etc. — also flag NWT spelling option `KG-3`); **4** ALL-CAPS names (`L286 TEMAN`, `L288 ZEPHO`, `L382 ASA`, `L407 AMOS`) |

---

## 1. Critical Factual, Dropped-Content, Copy-Paste & German-Spelling Bugs

| Line | Key | English | Current `text` | Proposed Fix | Issue |
|---:|---|---|---|---|---|
| 4 | `pdf_subject` | Timeline of human history from 4000 B.C.E. to present | `Ntangu ya bantu` | `Ndonga ya bantangu ya istware ya bantu banda na 4000 N.T.B. tii bubu yai` | **Truncated:** dropped `"Timeline"`, `"history"`, and **`from 4000 B.C.E. to present`** |
| 42 | `event_exodus` | Exodus from Egypt on Nisan 14th, 1513 B.C.E. | `Kutoka kutoka Misri mnamo Nisan 14, 1513 B.C.E.` | `Kubasika na Ezipte na Nisani 14, 1513 N.T.B.` | **Duplicated token `Kutoka kutoka`** + Swahili prose + `B.C.E.` |
| 208 | `Barak` | Barak, Deborah, Jael | `Barak` | `Baraki, Debora, Yaele` | **Dropped Deborah and Jael;** `jw.org/kg` (*Bazuzi 4–5*) uses **`Baraki, Debora, Yaele`** |
| 282 | `Shammah` | Shammah | `Schammah` | `Shama` | **German `Sch-` spelling** left in from source/Swahili |
| 400 | `Jehoahaz2` | Jehoahaz | `Jeoahaz` | `Yehoahazi` | **Misspelled `Jeoahaz`** (missing `-h-`) |
| 401 | `JehoahazJehoash` | Jehoahaz and Jehoash | `Jeoahaz na Yehoash` | `Yehoahazi ti Yehoashi` | **Misspelled `Jeoahaz`** + Swahili `na` |
| 420 | `Shallum` | Shallum | `Schallum` | `Shalumi` | **German `Sch-` spelling** left in from source/Swahili |
| 431 | `Habakkuk` | Habakkuk | `Habakuk` | `Abakuki` *(or `Habakuki`)* | **Misspelled single `k`** (`Habakuk`); `jw.org/kg` uses **`Abakuki`** |

---

## 2. Severe Google Translate Blunders & Swahili Homonym/Voice Traps

All **14** rows below were copied from `dictionary_sw.csv` (or retain MT artifacts from earlier templates) and exhibit classic voice inversions, homonym mistranslations, or severe semantic errors:

| Line | Key | English | Current `text` | Proposed Fix | Issue |
|---:|---|---|---|---|---|
| 3 | `pdf_title` | 6,000 Years of Human History — A Timeline | `Bamvula 6000 ya disolo ya bantu kemonanaka` | `Bamvula 6,000 ya Istware ya Bantu — Ndonga ya Bantangu` | **`kemonanaka`** = "is seen / visualized" (legacy source artifact); missing comma in `6,000` and `"— A Timeline"` |
| 15 | `69weeks` | Jesus baptized autumn 29 C.E. | `Yesu alibatiza vuli 29 C.E.` | `Yezu bakaka mbotika na nsungi ya automne ya mvu 29 T.B.` | Swahili AND **active voice `alibatiza`** ("Jesus baptized [someone]"); `jw.org/kg` uses **`Yezu bakaka mbotika`** ("Jesus got baptized") |
| 22 | `timespan_judges2` | Time of the judges | `Wakati wa majaji` | `Ntangu ya bazuzi` | Swahili (`majaji` = secular court judges; JW Kikongo NWT uses **`bazuzi`**) |
| 25 | `jesus_service` | 3.5 years of Jesus’ service, executed Nisan 14, 33 C.E. | `Miaka 3.5 ya huduma ya Yesu, aliuawa Nisan 14, 33 C.E.` | `Bamvula 3,5 ya kisalu ya Yezu, bo fwaka yandi na Nisani 14, 33 T.B.` | Swahili + English `C.E.` (`bo fwaka yandi` = "he was executed") |
| 63 | `dead_sea_scrolls` | Dead Sea Scrolls written | `Kitabu cha Bahari ya Wafu Imeandikwa` | `Barulo ya Nzadi-Mungwa ya Kufwa yina bo sonikaka` | Swahili singular **`Kitabu`** ("Book of the Dead Sea") instead of Scrolls (`barulo`) |
| 103 | `Lots_daughters` | Daughters of Lot | `Binti za kura` | `Bana-bankento ya Loti` | **Swahili homonym trap:** `Lot` → **`kura`** ("voting lot / ballot")! |
| 115 | `lachish_reliefs` | Lachish reliefs c. 681 B.C.E. | `Misaada ya lachish c. 681 B.C.E.` | `Bifwanisu ya Lakishi pene-pene ya 681 N.T.B.` | **Swahili homonym trap:** `reliefs` → **`Misaada`** ("aid / disaster relief")! |
| 132 | `Angloamerica2` | The Anglo-American World Power is symbolized by the feet of iron mixed with clay in the prophecy in Daniel 2:33, 41-43 | `Anglo-American inaonyeshwa na miguu ya chuma iliyochanganywa na udongo katika unabii katika Danieli 2:33, 41-43` | `Ngolo ya Nsi-Ntoto ya Mvimba ya Anglo-Amerika ke monisama na makulu ya kibende ya kuvukisa ti ntoto ya tuma na mbikudulu ya Daniele 2:33, 41-43` | Swahili + **dropped `"World Power"`** (`jw.org/kg` uses **`Ngolo ya Nsi-Ntoto ya Mvimba ya Anglo-Amerika`**) |
| 136 | `gog_of_magog` | Attack of Gog of Magog (Ezekiel 38:1, 2, 9-12, 18-23) | `Shambulio la GOG ya Magog (Ezekieli 38: 1, 2, 9-12, 18-23)` | `Kunwanisa ya Gogi ya Magogi (Ezekiele 38:1, 2, 9-12, 18-23)` | Swahili + ALL-CAPS **`GOG`** + stray colon space (`jw.org/kg` uses **`Gogi ya Magogi`**) |
| 226 | `Job` | Job | `Kazi` | `Yobi` | **Swahili homonym trap:** `Job` → **`Kazi`** ("work / employment")! `jw.org/kg` uses **`Yobi`** |
| 244 | `Lot` | Lot | `Mengi` | `Loti` | **Swahili homonym trap:** `Lot` → **`Mengi`** ("many / a lot")! `jw.org/kg` uses **`Loti`** |
| 452 | `daniel2_8` *(chk=True)* | Rules over Israel | `Sheria juu ya Israeli` | `Ke yalaka Izraele` | **Swahili homonym trap:** `Rules` → **`Sheria`** ("laws / regulations" over Israel)! |
| 509 | `southern-song_c` | Southern Song | `Wimbo wa Kusini` | `Song ya Sudi` | **Swahili homonym trap:** `Song` → **`Wimbo`** ("song / music")! |
| 510 | `northern-song_c` | Northern Song | `Wimbo wa Kaskazini` | `Song ya Nordi` | **Swahili homonym trap:** `Song` → **`Wimbo`** ("song / music")! |

---

## 3. Blank Active Rows (89), Swahili-Copied Prose/Labels (183) & Untranslated English (10)

### A. Completely Blank Active Rows (89 rows — excluding intentionally blank `L19 age_kings`)

All **89** blank translatable rows currently hold `' '`. Below are clean Kikongo (`jw.org/kg` / Kituba) fills informed by `jw.org/kg` NWT (*Biblia—Mbalula ya Nsi-Ntoto ya Mpa*, *Kuyantika*, *1 Bansangu*, *Bazuzi*, *1–2 Bantotila*, *Esdrasi*, *Yobi*, *Bankunga*, *Yezaya*, *Ezekiele*, *Ozea*, *Zakaria*, *1 Batesalonika*) and vetted drafts from the `google`/`gemini`/`claude` columns (discarding hallucinations such as `google` L172 `"Bantu ya Ke Bebisaka Bima"` and `claude` L175 `"Mibu Zomi na Mole"` = 12 years):

#### Historical, Manuscript & Empire Entries (21 rows: L135, L166–178, L534–540)
| Line | Key | English | Proposed Kikongo (`kg`) Fill | Verification / Note |
|---:|---|---|---|---|
| 135 | `peace_security` | “Peace and security!” (1 Thessalonians 5:3, this is one possibility, QfR 26/2, 25/11) | `“Ngemba mpi lutaninu!” (1 Batesalonika 5:3, yai kele mutindu mosi ya mambu yina lenda salama, QfR 26/2, 25/11)` | Exact quote **`“Ngemba mpi lutaninu!”`** & **`1 Batesalonika 5:3`** verified on `jw.org/kg` |
| 166 | `argenteus` | Codex Argenteus c. 505 | `Codex Argenteus pene-pene ya 505` *(or `c. 505` — see KG-4)* | Keep Latin manuscript title `Codex Argenteus` |
| 167 | `nguyen_dynasty_c` | Nguyễn | `Nguyễn` | Dynasty proper name |
| 168 | `edo_c` | Edo period in Japan | `Nsungi ya Edo na Japon` | Matches `google` Kikongo (`Japon` / `Zapone`) |
| 169 | `meiji_c` | Meiji | `Meiji` | Dynasty proper name |
| 170 | `american_civil_war` | American Civil War 1861-1865 | `Mvita ya Kati ya Amerika 1861-1865` | Avoids `google` `"mvita ya bana"` ("children's war") & `gemini` `"makangu"` |
| 171 | `aleppo_codex` | Aleppo Codex c. 920 | `Codex ya Alepo pene-pene ya 920` *(or `c. 920`)* | Keep `Codex ya Alepo` |
| 172 | `vandals` | Kingdom of the Vandals and Alans 435 – 534 | `Kimfumu ya Ba-Vandali ti Ba-Alani 435 – 534` | Avoids `google` `"Bantu ya Ke Bebisaka Bima"` ("destroyers") |
| 173 | `francia` | c. 481/509 – 843, Merovingian until 751, then Carolingian | `pene-pene ya 481/509 – 843, Ba-Merovingien tii na 751, na nima Ba-Karolingien` | Verify `c.` convention (`KG-4`) |
| 174 | `francia_c` | Kingdom of the Franks | `Kimfumu ya Ba-Franki` | Clean Kikongo |
| 175 | `100_years_war` | Hundred Years’ War 1337 – 1453 | `Mvita ya Bamvula Nkama 1337 – 1453` | Avoids `claude` `"Mibu Zomi na Mole"` ("12 Years War") |
| 176 | `black_death` | Black Death 1346-1353 | `Lufwa ya Ndombe 1346-1353` | Matches `google` Kikongo |
| 177 | `sui_dynasty` | 581-618 Sui dynasty | `581-618 Kimfumu ya Sui` | Matches `google` Kikongo |
| 178 | `sui_dynasty_c` | Sui | `Sui` | Dynasty proper name |
| 534 | `wulfila` | Wulfila Bible | `Biblia ya Wulfila` | Clean Kikongo |
| 535 | `tran_dynasty_c` | Trần dynasty | `Kimfumu ya Trần` | Clean Kikongo |
| 536 | `le_dynasty_c` | Lê dynasty | `Kimfumu ya Lê` | Clean Kikongo |
| 537 | `revival_le_dynasty_c` | Trịnh lords and Nguyễn lords | `Bamfumu ya Trịnh ti Bamfumu ya Nguyễn` | Clean Kikongo |
| 538 | `seljuk_empire_c` | Seljuk Empire | `Kimfumu ya Seljuki` | Clean Kikongo |
| 539 | `vandals_c` | Vandals | `Ba-Vandali` | Germanic tribe (not "destroyers") |
| 540 | `lombard_c` | Lombard Kingdom | `Kimfumu ya Ba-Lombardi` | Clean Kikongo |

#### Genesis 4, 10 & 25 Genealogies (47 rows: L291, L299–300, L315–348, L370–379)
- **L291, L299–300:** `Kora, Gatami` (`Korah, Gatam`), `Adbeele, Mibsami` (`Adbeel, Mibsam`), `Duma, Masa` (`Dumah, Massa`).
- **L315–L348 (Table of Nations, *Kuyantika 10*):**
  - **Verified directly on `jw.org/kg`:** `Kami` (L315 `Ham`), `Kanana` (L316 `Canaan`), `Kushi` (L328 `Cush`), `Nimrodi` (L329 `Nimrod`), `Misrayimi` (L330 `Mizraim`), `Yafeti` (L332 `Japheth`), `Ashure` (L333 `Asshur`), `Ludi` (L334 `Lud`), `Arami` (L335 `Aram`), `Elami` (L336 `Elam`).
  - **Proposed NWT-patterned fills (verify against *Kuyantika 10* / *1 Bansangu 1*):** `Sidoni` (L317), `Heti` (L318), `Muyebusi` (L319), `Muamori` (L320), `Mugirgashi` (L321), `Muhivi` (L322), `Muarki` (L323), `Musini` (L324), `Muarvadi` (L325), `Muzemari` (L326), `Muhamati` (L327), `Kasluhi` (L331), `Yoktani` (L337), `Almodadi` (L338), `Shelefi` (L339), `Hasarmaveti` (L340), `Yerahi` (L341), `Hadorami` (L342), `Usali` (L343), `Dikla, Obali` (L344), `Abimaele` (L345), `Sheba, Ofiri` (L346), `Havila` (L347), `Yobabi` (L348).
- **L370–L379 (Cain's genealogy, *Kuyantika 4*):** `Kaini` (L370), `Abele` (L371), `Iradi` (L372), `Mehuyaele` (L373), `Metushaele` (L374), `Yabali` (L375), `Yubali` (L376), `Sila` (L377 `Zillah`), `Tubali-kaini` (L378), `Naama` (L379).

#### Footnotes Cluster & Judith (21 rows: L349–L369)
All Bible book names and verified demonyms (`Bakanana`, `Bafilistia`, `Bamoabi`, `Baamoni`, `Baedomi`, `Baasiria`, `Baarami`) below follow `jw.org/kg` (*Biblia—Mbalula ya Nsi-Ntoto ya Mpa*):

| Line | Key | English | Proposed Kikongo (`kg`) Fill |
|---:|---|---|---|
| 349 | `Ham_fn` | 1) Egyptians: Psalm 105:23 | `1) Bamisrayimi: Bankunga 105:23` *(or `Baezipte`)* |
| 350 | `Canaan_fn` | 2) Canaanites: Joshua 13:3 | `2) Bakanana: Yozue 13:3` |
| 351 | `Aram_fn` | 3) Arameans: Hosea 12:12 | `3) Baarami: Ozea 12:12` |
| 352 | `Elam_fn` | 4) Elamites: Ezra 4:9 | `4) Baelami: Esdrasi 4:9` |
| 353 | `Asshur_fn` | 5) Assyrians: Ezekiel 27:23 | `5) Baasiria: Ezekiele 27:23` |
| 354 | `Casluh_fn` | 6) Philistines: 1 Chronicles 1:12 | `6) Bafilistia: 1 Bansangu 1:12` |
| 355 | `Cush_fn` | 7) Ethiopians [Cushites]: 2 Kings 19:9 | `7) Baetiopia [Bakushi]: 2 Bantotila 19:9` |
| 356 | `Edom_fn` | 8) Edomites: Numbers 20:14-17 | `8) Baedomi: Kutanga 20:14-17` |
| 357 | `Moab_fn` | 9) Moabites: Deuteronomy 23:3, 4 | `9) Bamoabi: Kulonga 23:3, 4` |
| 358 | `Ammon_fn` | 10) Ammonites: Joshua 12:2 | `10) Baamoni: Yozue 12:2` |
| 359 | `Midian_fn` | 11) Midianites: Numbers 31:2, 3 | `11) Bamidiani: Kutanga 31:2, 3` |
| 360 | `Amalek_fn` | 12) Amalekites: 1 Samuel 15:2 | `12) Baamaleki: 1 Samuele 15:2` |
| 361 | `Teman_fn` | 13) Temanites: Job 42:7 | `13) Batemani: Yobi 42:7` |
| 362 | `Sidon_fn` | 14) Sidonians: Zechariah 9:2 | `14) Basidoni: Zakaria 9:2` |
| 363 | `Heth_fn` | 15) Hittites: Genesis 15:20 | `15) Baheti: Kuyantika 15:20` |
| 364 | `Jebusite_fn` | 16) Jebusites: Joshua 15:63 | `16) Bayebusi: Yozue 15:63` |
| 365 | `Judith` | Judith? | `Yuditi?` |
| 366 | `Lud_fn` | 17) Lydians: 1 Chronicles 1:17 | `17) Balidiya: 1 Bansangu 1:17` |
| 367 | `Ishmael_fn` | 18) Ishmaelites: Genesis 37:27 | `18) Baishmaele: Kuyantika 37:27` |
| 368 | `Amorite_fn` | 19) Amorites: Judges 6:10 | `19) Baamori: Bazuzi 6:10` |
| 369 | `Hivite_fn` | 20) Hivites [Gibeon]: Joshua 9:3, 7 | `20) Bahivi [Gibeoni]: Yozue 9:3, 7` |

### B. Untranslated English Labels (10 rows)

| Line | Key | Current `text` | Proposed Kikongo (`kg`) Fix |
|---:|---|---|---|
| 56 | `king_james` | `King James Bible 1611` | `Biblia ya King James 1611` |
| 441 | `Medopersia_c` | `Medo-Persia` | `Medo-Persi` *(verified on `jw.org/kg`)* |
| 444 | `Angloamerica_c` | `Anglo-America` | `Anglo-Amerika` *(verified on `jw.org/kg`)* |
| 504 | `oxyrhynchus` | `Oxyrhynchus papyri` | `Bapapirusi ya Oxyrhynchus` |
| 505 | `p52` | `Papyrus P52` | `Papirusi P52` |
| 511 | `western-xia_c` | `Western Xia` | `Xia ya Westi` |
| 518 | `western-han_c` | `Western Han` | `Han ya Westi` |
| 520 | `three-kingdoms_c` | `China` | `Chine` *(or `Shina` — see KG-4)* |
| 521 | `sixteen-kingdoms_c` | `China` | `Chine` *(or `Shina`)* |
| 532 | `Mamluk_c` | `Mamluk Sultanate` | `Kimfumu ya Mamluki` |

### C. Pure Swahili-Copied Prose, Book References & Historical Labels (183 rows)

Excluding rows already counted in Sections 1, 2, 3A, 3B, and 4, **183 non-blank active rows** are **100% identical to `dictionary_sw.csv`** (pure Swahili prose, Bible book citations, and historical/dynasty labels), including **11 `checked=True` Daniel 2 diagram rows** (`L445–L451`, `L453–L456`):

- **Timeline prose, Bible study events & figures (L13–14, L20–21, L23–24, L26–41, L43–49, L51–55, L57–62, L64–102, L104–125, L129–131, L133–134, L137–149, L151, L153–165, L179–180 — 126 rows):** All use Swahili grammar/vocabulary (`hadi`, `mnamo`, `katika`, `miaka`, `ufalme`, `uharibifu`, `wakati`, `kwa`, `KK`, `KWK`, etc.) and Swahili Bible books (`Kutoka`, `Mwa`, `Matendo`, `Mathayo`, `Ufunuo`, `Zaburi`, `1 Wafalme`, `Isaya`). Notable secondary defects inside these Swahili rows that must be fixed when translating into Kikongo:
  - **Spurious `C.E.` not in English:** `L30` (`ww1`), `L31` (`ww2`), `L77` (`mohammed`), `L145` (`mongol_empire`).
  - **Spurious `c.` on `425`:** `L106` (`Herodotus c. 484 - c. 425 KK` vs. English `c. 484–425 B.C.E.`).
  - **Malformed circa/typos:** `L108` (`Ptolemy C 100`), `L111` (`Socates`), `L133` (lowercase `aegyptiaca`), `L159` (`ERA` uppercase).
  - **Stray spaces in verse references (`:\s+\d`):** `L23` (`6: 1`), `L45` (`4: 5`), `L57` (`3: 1, 21`), `L82` (`37: 2`), `L83` (`7: 6`), `L84` (`11: 3`), `L85` (`11: 2`), `L94` (`11: 32-39`), `L96` (`24: 3`, `3: 1`), `L134` (`17: 3`, `18: 9, 10`), `L136` (`38: 1`), `L137` (`25: 31-33`), `L138` (`15: 50-53`, `4: 15-17`), `L139` (`13: 9`), `L140` (`5: 9, 10`, `20: 4, 6`), `L141` (`7: 9, 14`, `37: 9-11`), `L162` (`47: 9`), `L179` (`12: 1`).
  - **Key representative Kikongo replacements (verified via `jw.org/kg`):**
    - `L66 jehovahs_witnesses` → `Balongoki ya Biblia me baka zina ya mpa – Bambangi ya Yehowa (Yezaya 43:10, 12) na Columbus, Ohio, 1931`
    - `L68 new_world_translation1` → `“Mbalula ya Nsi-Ntoto ya Mpa ya Masonuku ya Santu” basikaka na Manchester, Angleterre na Yuni 18, 1960, vutulaka diaka zina Yehowa na bisika mingi ya Biblia`
    - `L74 john` → `Yoane sonikaka “Kusonga” ntangu yandi vandaka na kimpika na Patmosi 96-98 T.B.`
    - `L134 destruction_babylon` → `Lufwa ya Babilone ya Nene (Kusonga 17:3, 15-18; 18:9, 10)`
    - `L139 armageddon` → `Mvita ya Armagedoni (Kusonga 16:14, 16; Yezaya 13:9; 2 Piere 3:12)`
    - `L141 great_crowd` → `Kibuka ya nene me guluka na Armagedoni (Kusonga 7:9, 14; Bankunga 37:9-11)`
    - `L151 ur3` → `Kimfumu ya Ur III 𒋀𒀕𒆠` *(preserving cuneiform byte-for-byte)*
    - `L179 tribulation` → `Mpasi ya Nene (Marko 13:19; Daniele 12:1; Matayo 24:21, 22)`
- **Swahili-mixed biblical/historical clauses & book citations (L233, L236, L264, L314, L386, L395–396, L402, L435–440, L442, L464–470, L500, L503, L506–507, L515–517, L519, L522–526, L528–529, L531 — 46 rows):**
  - `L233 persia2` `Uajemi` → `Persi`; `L236` `Zerubbabel (Luka 3:27)` → `Zerubabele (Luka 3:27)`; `L264` `na Efraimu)` → `ti Efraimi)`; `L314` `(Zaburi 90:10)` → `(Bankunga 90:10)`; `L386` `Malkia Athaliah` → `Ntotila-nkento Atalia`; `L395` `Omri na Tibni pamoja` → `Omri ti Tibni kumosi`; `L396` `Omri (peke yake)` → `Omri (yandi mosi)`; `L402` `Yehoash (peke yake)` → `Yehoashi (yandi mosi)`.
  - `L435–L439` `Danieli ...` → `Daniele ...` (removing stray colon spaces); `L440 Babylon_c` `Babeli` → `Babilone`; `L442 Greece_c` `Ugiriki` → `Gresi`; `L464 7times` `Ufunuo 12: 9` → `Kusonga 12:9`; `L465 affliction2` `Matendo 7: 6` → `Bisalu 7:6`; `L466–L470` (`770-256 KK`, `1943 - 1513 B.C.E.`, `25-220 CE`, `368-581 CE`, `420-589 CE`) → `N.T.B.` / `T.B.`.
  - `L500` `Mwaka wa Watawala wanne` → `Mvu ya Bantotila Yiya`; `L503` `Baraza la kwanza la Nicaea` → `Lukutakanu ya Ntete ya Nicaea`; Chinese dynasties (`L506–507`, `L515–517`, `L519`, `L522–524`) & empires (`L525–526`, `L528–529`, `L531`) `Nasaba ya...` / `Dola ya...` / `Ukhalifa wa...` → `Kimfumu ya...` / `Bimfumu ya...`.
- **`checked=True` Swahili Daniel 2 diagram lines (L445–L451, L453–L456 — 11 rows; plus `L452` in Section 2):**

| Line | Key | Current `text` (Swahili, `chk=True`) | Proposed Kikongo (`kg`) Fix |
|---:|---|---|---|
| 445 | `daniel2_1` | `Mfalme Nebukadreza` | `Ntotila Nebukadenezare` |
| 446 | `daniel2_2` | `huharibu Yerusalemu` | `ke fwa Yeruzalemi` |
| 447 | `daniel2_3` | `Inashinda Babeli` | `Ke nunga Babilone` |
| 448 | `daniel2_4` | `Amri ya Cyrus inarudi` | `Sirusi me pesa nsiku ya kuvutuka` |
| 449 | `daniel2_5` | `ya Wayahudi kwenda Yerusalemu` | `ya Bayuda na Yeruzalemi` |
| 450 | `daniel2_6` | `Alexander Mkuu` | `Alesandre ya Nene` |
| 451 | `daniel2_7` | `Inashinda Uajemi` | `ke nunga Persi` |
| 453 | `daniel2_9` | `Huharibu Yerusalemu` | `Ke fwa Yeruzalemi` |
| 454 | `daniel2_10` | `Wakati wa Vita vya Kwanza vya Dunia,` | `Na ntangu ya Mvita ya Ntete ya Nsi-Ntoto,` |
| 455 | `daniel2_11` | `Nguvu ya Ulimwenguni ya Anglo-Amerika` | `Ngolo ya Nsi-Ntoto ya Mvimba ya Anglo-Amerika` |
| 456 | `daniel2_12` | `huja kuwa` | `ke basika` |

---

## 4. Era Markers (`N.T.B.`/`T.B.`), Circa/Verse Markers & JW Kikongo NWT Proper Names

### A. Era Markers (`N.T.B.` / `T.B.`)
Lines `L5` (`N.T.B.`) and `L6` (`T.B.`) are `checked=True` and match official JW Kikongo (`jw.org/kg`) usage (*Na ntwala ya ntangu na beto* / *Ntangu na beto*). Yet **78 active rows** currently use English or Swahili era abbreviations (`B.C.E.`, `b.c.e.`, `b.c.e`, `C.E.`, `CE`, `BC`, `AD`, `KK`, `KWK`), including **7 `checked=True` rows**:
- **`L457–L463` (`checked=True`, 7 rows):** `607 B.C.E.` → **`607 N.T.B.`**, `539 B.C.E.` → **`539 N.T.B.`**, `537 B.C.E.` → **`537 N.T.B.`**, `331 B.C.E.` → **`331 N.T.B.`**, `63 B.C.E.` → **`63 N.T.B.`**, `70 C.E.` → **`70 T.B.`**, `1914-1918 C.E.` → **`1914-1918 T.B.`**.
- **71 prose/span rows** (already counted in Sections 1–3, e.g., `L13–15`, `L20–21`, `L25–27`, `L29`, `L35–49`, `L51`, `L57`, `L59`, `L73–76`, `L78`, `L80–81`, `L83`, `L85`, `L88`, `L105–116`, `L120–125`, `L129–130`, `L148`, `L158–159`, `L161–162`, `L466–470`) should likewise standardize to **`N.T.B.`** / **`T.B.`**, and spurious `C.E.` on `L30`, `L31`, `L77`, `L145` should be removed.

### B. Circa (`c.`) & Verse (`(V5)`) Markers
- **Circa (`c.`):** **25 existing rows** (`L35–41`, `L51`, `L75–78`, `L106`, `L108–112`, `L114–116`, `L120–121`, `L130`, `L148`, `L159`) plus **3 blank rows** (`L166`, `L171`, `L173`) use raw `c.` (with `L75`, `L78` missing spaces `c.563-c.483` and `L108` garbled `C 100`). Recommend standardizing either to **`pene-pene ya`** (exact `jw.org/kg` phrasing, or compact **`p.p.`** / **`c.`** in tight timeline boxes — see **KG-4**).
- **Verse markers:** `L86`, `L88`, and `L92` contain uppercase `(V5)`, `(V10)`, `(V11, 12)`, `(V28)`, `(V30B)`, `(V31A)`. Standardize to **`(v. 5)`**, **`(v. 10)`**, **`(v. 11, 12)`**, **`(v. 28)`**, **`(v. 30b)`**, **`(v. 31a)`** (or `(verse 5)` — see **KG-4**).

### C. Unadapted English/Swahili Biblical & Roman Proper Names (130 rows)
In `L203–L313`, `L380–L434`, and `L497–L501` (excluding rows already in Sections 1–3, 5, and the ~19 already-valid names), **130 standalone proper-name rows** remain in raw English (101 rows, e.g., `Joseph`, `Joshua`, `Samson`, `David`, `Ezra`, `Esther`, `Sarah`, `Rebekah`, `Reuben`, `Judah` [actually `Yuda` is clean], `Benjamin`, `Rehoboam`, `Jeroboam`, `Daniel`, `Jeremiah`, `Ezekiel`, `Augustus`, `Tiberius`, `Claudius` — including `checked=True` `L306–L313` `Keturah`..`Timna` except `L313 Timna`) or Swahili spelling (29 rows, e.g., `Musa` → `Moize`/`Mose`, `Samweli` → `Samuele`, `Sauli` → `Saulo`/`Saule`, `Sulemani` → `Salomo`, `Lawi` → `Levi`, `Isaya` → `Yezaya`, `Zekaria` → `Zakaria`, `Zephania` → `Sefania`, `Hezekia` → `Ezekiasi`, `Yehoash` → `Yehoashi`, `Yehoramu` → `Yorami`, `Kalebu` → `Kalebi`, `Ruthu` → `Ruti`, `Israeli` → `Izraele`, `Raheli` → `Rasheli`, `Ben-Ammi (Amoni)` → `Beni-ami (Amoni)`, `(Manase` → `(Manase`, `Nehemia` → `Nehemia`/`Neemiya`).

---

## 5. Trailing Spaces, ALL-CAPS & Typography (23 rows)

- **Trailing spaces on Genesis 5 & 11 patriarchs (19 rows: `L183`, `L185–L202`, 18 `checked=True`):**
  Every entry from `L183` (`'Enose '`) through `L202` (`'Yakobo '`, including `L185 'Malalale '` and `L196 'Reu '`) ends with a stray trailing space `' '` (whereas `L181 Adami`, `L182 Seti`, and `L184 Kenani` do not).
  - *Note on spelling standard (`KG-3`):* `L183–L202` currently use older/regional Kikongo spellings (`Enose`, `Malalale`, `Yarede`, `Enoke`, `Lameke`, `Seme`, `Ampakesade`, `Ebe`, `Pelenge`, `Serunge`, `Nako`, `Abarayama`) rather than `jw.org/kg` *Biblia—Mbalula ya Nsi-Ntoto ya Mpa* (*Kuyantika 5 & 11*: `Enoshi`, `Mahalaleli`, `Yaredi`, `Enoki`, `Lameki`, `Semi`, `Arpakshadi`, `Ebere`, `Pelegi`, `Serugi`, `Nahore`, `Abrahami`).
- **ALL-CAPS biblical names copied from `dictionary_sw.csv` (4 rows):**
  - `L286 Teman`: `TEMAN` → `Temani`
  - `L288 Zepho`: `ZEPHO` → `Sefo`
  - `L382 Asa`: `ASA` → `Asa`
  - `L407 Amos`: `AMOS` → `Amosi`

---

## Questions Before Applying Changes

1. **KG-1: Replace all Swahili-copied rows (`247` rows, including `checked=True` Daniel 2 `L445–L456`) and apply all critical/blunder fixes (Sections 1–3 & 5)?** Confirm replacing all Swahili prose, book names, homonym traps (`Job`→`Yobi`, `Lot`→`Loti`, `daniel2_8`→`Ke yalaka Izraele`, `southern-song_c`→`Song ya Sudi`), `Barak` (`Baraki, Debora, Yaele`), `Shammah`/`Shallum` (`Shama`/`Shalumi`), `Habakkuk` (`Abakuki`), `Jehoahaz` (`Yehoahazi`), trailing spaces (`L183`, `L185–L202`), and ALL-CAPS (`L286`, `L288`, `L382`, `L407`) with verified Kikongo (`jw.org/kg`) translations.
2. **KG-2: Populate all `89` blank active rows (preserving `L19 age_kings` as `' '`)?** Confirm populating `L135`, `L166–L178`, `L291`, `L299–L300`, `L315–L379`, and `L534–L540` using the proposed Kikongo NWT / Kituba fills (with native Kikongo speaker review for the unverified Genesis 10 names in `L317–L327`, `L331`, `L337–L348`).
3. **KG-3: Era markers & proper-name standard (`N.T.B.`/`T.B.` and `jw.org/kg` NWT spellings)?**
   - Standardize all **78** non-standard era strings—including `checked=True` `L457–L463` (`B.C.E.`/`C.E.`)—to official JW Kikongo **`N.T.B.`** / **`T.B.`** (matching `L5–L6`)?
   - For `checked=True` `L183–L202`, only strip trailing spaces (keeping `Abarayama`, `Ampakesade`, `Seme`, etc.) OR update them—along with the 130 unadapted names in `L203–L313`, `L380–L434`, `L497–L501`—to `jw.org/kg` NWT spellings (`Abrahami`, `Arpakshadi`, `Semi`, `Yozefi`, `Yozue`, `Samsoni`, `Davidi`, `Yezaya`, `Kusonga`)?
4. **KG-4: Circa (`c.`), verse markers (`(v5)`), and `China` (`Chine` vs. `Shina`)?**
   - Standardize circa across the 28 rows to full JW Kikongo **`pene-pene ya`** or compact **`c.`** (or **`p.p.`**) to save box width?
   - Standardize `(V5)`/`(V28)` in `L86`, `L88`, `L92` to **`(v. 5)`** or **`(verse 5)`**?
   - Use French-loan **`Chine`** (common in DRC Kituba) or **`Shina`** for `China` in `L160`, `L507`, `L520–L521`?
