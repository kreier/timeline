# Audit & Proposed Fixes for db/dictionary_jv.csv (Branch 6.12)

## Applied Status (2026-12-08, branch `6.12`)

- **Status:** Applied to [dictionary_jv.csv](../dictionary_jv.csv) (`text`, column 1) across **432 updated active rows** (out of 539 active rows; 107 active rows were already identical to their final target value — 26 `checked=True` numeric spans `L471–L496`, `L2 version`, `L126 tang-dynasty2`, `L19`/`L50` existing Javanese layout strings, `L431 Habakuk`, and 76 proper names/dynasty labels whose Javanese spelling matches English). All 33 `deprecated` rows, the header row, and all columns `c != 1` remain byte-for-byte unchanged.
- **Confirmed Conventions Applied:**
  - **JV-1 (Base & Overrides):** Populated `text` using audited `gemini` (`col 11`) as base plus all Section 1–5 overrides: `L208 Barak` (`Barak, Débora, Yael`), 3/3 cuneiform parity (`L117 gilgamesh`, `L151 ur3`, `L152 hammurabi`), GT/base blunders fixed (`L20`, `L36`, `L68`, `L73`, `L80`, `L82`, `L129`, `L130`, `L132`, `L137`, `L157`, `L175`, `L328`, `L357`, `L366`, `L400–401`, `L424–425`, `L452`), `L319–323` unified with `Wong` prefix, `Tiongkok` standardized across Chinese dynasty boxes (`L160`, `L507`, `L520–521`), `Kakaisaran` unified across empires (`L143–145`, `L525–529`, `L538`), and paired curly quotes `“...”` (`L58`, `L65`, `L68–70`, `L74`, `L135`).
  - **JV-2 (Era Markers):** Standardized all abbreviated era markers to periodless **`SM` / `M`**, `L5 BCE` = `Sadurungé Masèhi (SM)`, `L6 CE` = `Masèhi (M)`, `L73` = `1008 M`, with no spurious `M` on `L30 ww1`, `L31 ww2`, `L77 mohammed`, or `L145 mongol_empire`.
  - **JV-3 (ASCII Digits & NWT Books):** Preserved ASCII digits `0–9` (including `L2='6.12'` and `L505='Papirus P52'`). Standardized Bible book names and biblical names/diacritics to JW Javanese NWT (`Purwaning Dumadi`, `Pangentasan`, `Wilangan`, `Pangandharing Torèt`, `Para Hakim`, `1/2 Para Raja`, `1 Babad`, `Mazmur`, `Kisah`, `1 Korintus`, `1 Tésalonika`, `Danièl`, `Yèhèzkièl`, `Matéus`, `Yésus`, `Yéhuwah`, `Yérusalèm`, `Israèl`, `Ismaèl`, `Hosyéa`/`Hoséa`, `Korèsy`, `Ahasywéros`, `Simson`, `Daud`, `Salomo`, `Ribkah`, `Yéhoyada`, `Yéhoram`, `Yéhoas`, `Yéhoahaz`, `Média-Pèrsia`, and footnotes `L349–L369`).
  - **JV-4 (Circa, Verses, Watchtower, QfR):** Standardized all circa markers (`watara`/`kisar`) to **`udakara`** (dropping redundant `taun` and fixing `L106` `484 – 425 SM`), preserved `(ayat ...)` on Daniel 11 markers (`L86`, `L88`, `L92`), `(w20 Mei)` on `L95`, and `QfR 26/2, 25/11` on `L135`.
- **Verification:** Passed (573 lines, 15 columns per row, LF `\n` line endings, 0 edits to deprecated rows or non-text columns, 0 blank active rows, 0 ZWSP/BOM `\u200b`/`\ufeff`, 0 non-ASCII digits, 3/3 cuneiform parity, `L208 Barak` includes `Débora` and `Yael`).

## Summary of Findings

Out of **539 active translatable rows** in [dictionary_jv.csv](../dictionary_jv.csv) (572 total data rows; 33 `deprecated`), **26 rows** (`L471–L496`, pure numeric date ranges) are marked `checked=True`. Across the active `text` column:

- **483 / 539 rows** are still identical to `english` (of which **28 rows** are pure numeric/code strings: `L2 version = 6.12`, `L126 tang-dynasty2 = 618-690, 705-907`, and `L471–L496`).
- **54 / 539 rows** hold **stale pre-sync English** text (predating the `a9af930` / `e1542cd` English reference updates, e.g., `Schammah`, `Schallum`, `Habakuk`, `Jeoahaz`, `400 year infliction`, `AD 1008`, `BC`/`CE`).
- **Only 2 / 539 rows** currently contain Javanese in `text`: `L19 age_kings` (`taun`) and `L50 became_king` (`dadi ratu nalika umur`).
- **Total flagged active rows in `text`: 509 / 539** (all 455 untranslated English prose/name/label rows + all 54 stale pre-sync English rows; the remaining 30 active rows are the 28 pure numeric/version rows and the 2 existing Javanese layout rows `L19`/`L50`).

### Base-Column Evaluation (`gemini` vs. `claude` vs. `google`)

Because `text` is 94.4% untranslated English, all three machine/LLM columns (`gemini` col 11, `claude` col 12, `google` col 9) were audited across all 539 active rows to select the cleanest base for one-pass population:

- **Recommended Base: `gemini` (`col 11`)** — Covers 512/539 active rows (only `L2` and `L471–L496` are blank, all pure numeric/version strings). Uses authentic Javanese vocabulary and morphology (`Lelungan`, `Siksa`, `Wong`, `Kraton`, `Perang Sedulur`, `Cacah jiwa`, `Tanggalan`, `Para Pangeran`, `Yéhuwah`, `Kitab Suci Terjemahan Donya Anyar`, `Purwaning Dumadi`, `Wilangan`, `dadi ratu nalika umur` + `taun`). However, **`gemini` requires ~95+ targeted overrides** before copying into `text` (2 dropped-digit bugs on `L68`/`L366`, 4 wrong-book/blunder translations on `L20`/`L36`/`L80`/`L82`/`L157`, 1 merged homonym `Hoshea`/`Hosea`, typos on `L23`/`L57`/`L66`/`L73`/`L74`/`L175`/`L328`/`L400–401`, right-only curly quotes `”...`, inconsistent `SM`/`S.M.` and `watara`/`udakara`/`kisar`, and JW Javanese NWT book/name alignment).
- **Why not `claude` (`col 12`)?** — Although `claude` consistently uses `S.M.`/`M.` and `kira-kira`, it suffers from **severe semantic inversions** (`L447` `Ngluwari Babilon` and `L451` `ngluwari Persia` mean **"frees/rescues"** instead of **"conquers"**!), duplicated tokens (`L68–L69` `Kitab Suci Suci`), Hindu temple terminology (`L23`/`L46` `Pura`), untranslated English (`L65` `Zion's Watch Tower...`, `L67` `Watchtower Bible School of Gilead`, `L129` `Regency Gonghe`), missing sheep on `L137` (`wedhus lan wedhus jawa` = "goats and Javanese goats"), blank `L19`, awkward reduplicated unit labels (`L8`/`L10`/`L17–18`), and systematic **Indonesianisms** (`Orang` across 29 rows, `Kejadian`, `Bilangan`, `Ulangan`, `Kaluwaran`, `Yehuwa`, `Perjalanan`, `Penderitaan`, `Kekuatan`, `Kekaisaran`).
- **Why not `google` (`col 9`)?** — Only 167/539 active rows are populated, and it triggers classic Google Translate traps: `L15` `Yésus mbaptis` (active voice), `L83`/`L101` raw `infliction`/`inflict`, `L114` `Aksara Lakhis` ("alphabet characters"), `L117` emoji `💇` hallucinated for Sumerian cuneiform, `L129` `Kabupaten Gonghe` ("Gonghe District/Regency"), and `L176` `Black pati`.

| Issue Category | Affected Active Rows | Examples |
|---|---:|---|
| **1. Critical factual, copy-paste, dropped-content & cuneiform bugs** | 12 (in `gemini` base) + 509 untranslated in `text` | `gemini` `L68`: dropped `8` (`1 Juni 1960` vs `18 Juni 1960`); `L366`: dropped `1` (`Tawarikh 1:17` vs `1 Babad 1:17`); `L20`: `pasamuhan suci` ("holy congregation" for wilderness); `L80`: `Piwulang 2:15` (Proverbs for Exodus); `L82`: `Katingal 37:2` (for Genesis); `L157`: `Metu 12:41` (verb "go out" for Exodus); `L424`/`L425`: merged `Hoshea` & `Hosea` → `Hosea`; `L400–401`: `Yeoahas` typo from pre-sync `Jeoahaz`; `claude` `L447`/`L451` `Ngluwari` inversion & `L68–69` `Kitab Suci Suci`; `google` `L117` `💇` replacing cuneiform |
| **2. Severe Google Translate & base-column blunders** | 10 (in `gemini` base) | `gemini` `L36`: `tetak atine` ("circumcision of the heart"); `L137`: `wedhus gembel lan wedhus gibas` ("sheep and sheep"); `L132`: drops `World Power`; `L175`: `Perang Sedatus` (garbled); `L73`: `Kodéks Leninglad`; `L130`/`L148`/`L159`: Indonesian `kisar`; `L357`: `Pangandika Ulangan`; `google` traps on `L15`, `L83`, `L101`, `L114`, `L129`, `L176` |
| **3. Untranslated English, footnotes (`*_fn`) & proper names** | 509 in `text` (+ ~28 overrides on `gemini`) | 509/539 active rows in `text` are raw/pre-sync English; on `gemini` base: NWT names (`L216` `Simson`, `L219` `Daud`, `L220` `Salomo`, `L247` `Ribkah`, `L85` `Ahasywéros I`/`Korèsy`, `L234` `Yéhoyada`, `L384`/`L398` `Yéhoram`, `L387`/`L402` `Yéhoas`, `L415` `Yéhoahaz`, `L441` `Média-Pèrsia`), `L319–323` missing `Wong` prefix, `L106`/`L149`/`L512` raw Latin/English |
| **4. Era markers, circa/verse markers & JW Javanese NWT consistency** | ~75 (across `gemini` base) | `gemini` mixes `SM`/`M` (31 rows), `S.M.`/`M.` (18 rows), and `Masehi`/`Sadurunge Masehi` (L5–6, L73) — `jw.org/jv` uses **`SM` / `M`**; mixed `watara` / `udakara` / `kisar` for `c.`; non-NWT Bible book names (`Tawarikh`, `Raja-raja`, `Hakim-hakim`, `Ezra`, `Mazmur`/`Jabur`, `Para Rasul`/`Kisah`) |
| **5. Grammar, capitalization, typography & Unicode** | 13 (in `gemini` base) | 0 ZWSP/NFD/homoglyphs across `text`/`gemini`/`claude`; `gemini` right-only quotes `”...` (`L58`, `L65`, `L68–70`, `L74`); stray spaces (`L23`, `L74`, `L162`, `L366`); casing typos (`L57` `ngLadosi`, `L66` `yérsaya`, `L328` `KusY`); `China` vs `Tiongkok` (`L160`/`L507` vs `L520–521`) |

---

## 1. Critical Factual, Copy-Paste, Dropped-Content & Cuneiform Bugs

### A. Critical Bugs in `gemini` (Proposed Base) & `text`
*(`text` currently holds raw/pre-sync English on all these rows; proposed fixes target the final `text` value built on top of `gemini`.)*

| Line | Key | English | `gemini` (`col 11`) | Proposed Fix for `text` | Issue |
|---:|---|---|---|---|---|
| 20 | `wilderness` | Israel in the wilderness 1513 to 1473 B.C.E. – 40 years | `Israel ing pasamuhan suci 1513 nganti 1473 SM – 40 taun` | `Israèl ing ara-ara samun 1513 nganti 1473 SM – 40 taun` | **`pasamuhan suci`** means **"holy congregation/church"**, not "wilderness" (`ara-ara samun` / `padhang gurun`)! |
| 68 | `new_world_translation1` | “New World Translation of the Holy Scriptures” released in Manchester, England on June 18, 1960, reintroduces the name Jehovah in many parts of the Bible | `”Kitab Suci Terjemahan Donya Anyar” dibabar ing Manchester, Inggris tanggal 1 Juni 1960, mbalèkaké jeneng Yéhuwah ing pirang-pirang bagéan Alkitab` | `“Kitab Suci Terjemahan Donya Anyar” dibabar ing Manchester, Inggris tanggal 18 Juni 1960, mbalèkaké jeneng Yéhuwah ing pirang-pirang bagéan Alkitab` | **Dropped digit `8`** (`1 Juni 1960` instead of **`18 Juni 1960`**) + starts with closing quote `”` |
| 80 | `moses_escape` | 1553 B.C.E. Moses has to escape Egypt – Exodus 2:15, Acts 7:23 | `1553 S.M. Musa kudu nyingkir saka Mesir – Piwulang 2:15, Para Rasul 7:23` | `1553 SM Musa kudu nyingkir saka Mesir – Pangentasan 2:15, Kisah 7:23` *(or `Para Rasul 7:23` — see Q3)* | **`Piwulang`** means **Proverbs**, NOT **Exodus** (`Pangentasan`)! |
| 82 | `joseph_sold` | Joseph sold as a slave at the age of 17 – Gen 37:2 | `Yusuf didol dadi batur tikel nalika umur 17 taun – Katingal 37:2` | `Yusuf didol dadi batur tukon nalika umur 17 taun – Purwaning Dumadi 37:2` | **`Katingal`** ("seen/visible") is a hallucinated book name instead of **`Purwaning Dumadi`** (Genesis); **`batur tikel`** is garbled for **`batur tukon`** (slave) |
| 157 | `430years_c` | 430 years: Exodus 12:41, Galatians 3:17 | `430 taun: Metu 12:41, Galatia 3:17` | `430 taun: Pangentasan 12:41, Galatia 3:17` | Literal verb **`Metu`** ("go out") instead of Bible book **`Pangentasan`** (Exodus) |
| 282 | `Shammah` | Shammah | `Syamah` *(text: `Schammah`)* | `Syama` *(or `Syamah`)* | `text` has German `Sch-` spelling (`Schammah`); update to Javanese `Syama` / `Syamah` |
| 366 | `Lud_fn` | 17) Lydians: 1 Chronicles 1:17 | `17) Wong Lidia:  Tawarikh 1:17` | `17) Wong Lidia: 1 Babad 1:17` *(or `1 Tawarikh 1:17` — see Q3)* | **Dropped `1`** before Chronicles (`Tawarikh 1:17`) + double space |
| 400 | `Jehoahaz2` | Jehoahaz | `Yeoahas` *(text: `Jeoahaz`)* | `Yéhoahaz` *(or `Yoahas`)* | `gemini` dropped `h` from pre-sync `Jeoahaz` typo (`Yeoahas` → **`Yéhoahaz`**, verified on `jw.org/jv`) |
| 401 | `JehoahazJehoash` | Jehoahaz and Jehoash | `Yeoahas lan Yehoash` *(text: `Jeoahaz and Jehoash`)* | `Yéhoahaz lan Yéhoas` | Same dropped `h` (`Yeoahas` → **`Yéhoahaz`**) + NWT **`Yéhoas`** |
| 420 | `Shallum` | Shallum | `Syalum` *(text: `Schallum`)* | `Syalum` *(or `Salum`)* | `text` has German `Sch-` spelling (`Schallum`); adopt Javanese `Syalum` / `Salum` |
| 424 | `Hoshea` | Hoshea | `Hosea` | `Hosyéa` | **Merged homonym**: both `gemini` and `claude` translate `Hoshea` (king of Israel) and `Hosea` (prophet) identically as `Hosea`; `jw.org/jv` (*2 Para Raja 17*) distinguishes **`Hosyéa`** |
| 425 | `Hosea` | Hosea | `Hosea` | `Hoséa` | Distinguished from L424 `Hosyéa` (`jw.org/jv` uses **`Hoséa`**) |

### B. Cuneiform Parity & Rejected Blunders in `claude` / `google`
- **Cuneiform parity (3/3 preserved in `gemini` & `claude`, broken in `google`):**
  - `L117 gilgamesh`: `gemini` & `claude` preserve `Gilgamesh lan Aga 𒇽𒆥𒄄𒀀𒀝𒂵` byte-for-byte, whereas `google` replaces the cuneiform with a haircut emoji (`Gilgamesh lan Aga 💇`).
  - `L151 ur3`: `Dinasti Ur III 𒋀𒀕𒆠` (intact in all).
  - `L152 hammurabi`: `Hammurabi 𒄩𒄠𒈬𒊏𒁉` (intact in `gemini`, `claude`, `text`).
- **Critical `claude` defects avoided by choosing `gemini`:**
  - `L447 daniel2_3` (`Conquers Babylon`): `claude` = **`Ngluwari Babilon`** ("frees/rescues Babylon"!) vs. `gemini` = **`Nelukake Babil`**.
  - `L451 daniel2_7` (`conquers Persia`): `claude` = **`ngluwari Persia`** ("frees/rescues Persia"!) vs. `gemini` = **`nelukake Persia`**.
  - `L68 new_world_translation1` & `L69 new_world_translation2`: `claude` has duplicated word **`Kitab Suci Suci`**.

---

## 2. Severe Google Translate & Base-Column Blunders

| Line | Key | English | `gemini` (`col 11`) / `google` (`col 9`) | Proposed Fix for `text` | Issue |
|---:|---|---|---|---|---|
| 15 | `69weeks` | Jesus baptized autumn 29 C.E. | `google`: `Yésus mbaptis ing musim gugur taun 29 M.` | `Yésus dibaptis musim gugur 29 M` | `google` uses active voice (`mbaptis` = "Jesus baptized [someone]"); `gemini` passive `dibaptis` is right |
| 36 | `circumcision` | Circumcision issue at Antioch, conference in Jerusalem c. 49 C.E. | `gemini`: `Masalah tetak atine ing Antiokhia, konferensi ing Yerusalem watara taun 49 M` | `Masalah sunat ing Antiokhia, konferensi ing Yérusalèm udakara 49 M` | **`tetak atine`** means **"circumcision of the heart"** (hallucinated `atine` = "its heart") instead of `masalah sunat` / `tetak`! |
| 73 | `leningrad_codex` | Leningrad Codex written in Cairo 1008 C.E. | `gemini`: `Kodéks Leninglad ditulis ing Kairo Masehi 1008` | `Kodéks Leningrad ditulis ing Kairo 1008 M` | Typo **`Leninglad`** (`r`→`l`), non-standard `Masehi 1008`, and `text` still has `AD 1008` |
| 83 | `infliction` / `affliction` | 400-year affliction (Acts 7:6) – Ishmael 1913 B.C.E. | `google`: `400 taun infliction...`; `text`: `400 year infliction` | `Siksa 400 taun (Kisah 7:6) – Ismaèl 1913 SM` *(or `Para Rasul 7:6`)* | `google` left `infliction` raw; `text` has stale pre-sync `infliction` |
| 101 | `affliction1` | 400-year affliction | `google`: `400 taun inflict`; `text`: `400 year infliction` | `Siksa 400 taun` | Same `google`/pre-sync defect as L83 |
| 114 | `lachish_letters` | Lachish letters c. 590 B.C.E. | `google`: `Aksara Lakhis c. 590 B.C.E.` | `Layang Lakhis udakara 590 SM` | `google` translated `letters` as `Aksara` ("alphabet characters"); `gemini` `Layang` ("letters") is right |
| 129 | `gonghe` | Gonghe Regency 841-828 B.C.E. | `google`: `Kabupaten Gonghe...`; `claude`: `Regency Gonghe...` | `Pamréntahan Bersama Gonghe 841-828 SM` *(or `Regensi Gonghe 841-828 SM`)* | `google` translated `Regency` as **`Kabupaten`** (Indonesian administrative regency/district!); `claude` left `Regency` raw |
| 130 | `Ashoka` | Ashoka (c. 304-232 B.C.E.) promotes Buddhism | `gemini`: `Ashoka (kisar 304-232 SM) nyebarake agama Buddha` | `Ashoka (udakara 304-232 SM) nyebaraké agama Buddha` | **`kisar`** is a clipped Indonesianism (*berkisar*), not standard Javanese (`udakara` / `kira-kira`) — also on `L148` and `L159` |
| 132 | `Angloamerica2` | The Anglo-American World Power is symbolized by the feet of iron mixed with clay in the prophecy in Daniel 2:33, 41-43 | `gemini`: `Anglo-Amérika disimbolake minangka sikil wesi kecampur lempung ing nubuat Daniel 2:33, 41-43` | `Kakuwatan Donya Anglo-Amérika disimbolaké déning sikil wesi kecampur lempung ing nubuat Danièl 2:33, 41-43` | `gemini` dropped **`World Power`** (unlike `L90` / `L455`); `text` still has pre-sync `Anglo-American` |
| 137 | `sheep_goat` | Earth’s inhabitants are judged, separating sheep and goats (Matthew 25:31-33) | `gemini`: `Penduduk bumi diadili, misahake wedhus gembel lan wedhus gibas (Mateus 25:31-33)` | `Pendhudhuk bumi diadili, misahaké wedhus gembèl lan wedhus (Matéus 25:31-33)` | Both **`wedhus gembel`** and **`wedhus gibas`** mean **"sheep"** in Javanese! Goat is simply **`wedhus`** (or `wedhus jawa`) |
| 175 | `100_years_war` | Hundred Years’ War 1337 – 1453 | `gemini`: `Perang Sedatus 1337 – 1453` | `Perang Satus Taun 1337 – 1453` | Garbled **`Sedatus`** (blending `sedasa` + `satus`) instead of **`Satus Taun`** (as in `claude`/`google`) |
| 176 | `black_death` | Black Death 1346-1353 | `google`: `Black pati 1346-1353` | `Pati Ireng 1346-1353` *(or `Wabah Ireng 1346-1353`)* | `google` left `Black` in English |
| 357 | `Moab_fn` | 9) Moabites: Deuteronomy 23:3, 4 | `gemini`: `9) Wong Moab: Pangandika Ulangan 23:3, 4` | `9) Wong Moab: Pangandharing Torèt 23:3, 4` | `Pangandika Ulangan` awkwardly blends Javanese `Pangandharing Torèt` with Indonesian `Ulangan` |

---

## 3. Untranslated English, Footnotes (`*_fn`) & Proper Names

### A. Untranslated `text` Column (509 Active Rows)
In `db/dictionary_jv.csv`, **509 active rows** in `text` are currently raw English (455 matching `english` + 54 matching pre-sync `english`), including `exile2` (`Exile`), all prose rows (`L3–L180`, except `L19`/`L50`), all genealogies/kings/prophets (`L181–L434`), all footnotes (`L349–L369`), all Daniel 2 labels (`L435–L470`), and all dynasty/figure boxes (`L497–L540`). Populating `text` from audited `gemini` (`col 11`) resolves all 509 rows in one pass once the overrides below are applied.

### B. Foreign / Untranslated Terms & Proper Names Remaining in `gemini`

| Line | Key | English | `gemini` (`col 11`) | Proposed Override | Notes |
|---:|---|---|---|---|---|
| 85 | `persia` | Cyrus the Great, Cambyses II, Darius I 490 B.C.E., Xerxes I 480 B.C.E. (husband of Esther, Daniel 11:2) | `Koresh Agung, Kambises II, Darius I 490 SM, Xerxes I 480 SM (garwane Ester, Daniel 11:2)` | `Korèsy Agung, Kambisès II, Darius I 490 SM, Ahasywéros I (Xèrxès I) 480 SM (garwané Èster, Danièl 11:2)` | `jw.org/jv` uses **`Korèsy`** and **`Ahasywéros`** (also `L448` `Korèsy`) |
| 92 | `king_north2` | Germany with Emperor William I 1871 (v28), 1914 (v29), 1935 (v30b), 1939 (v31a) | `Jerman bareng Kaisar William I 1871 (ayat 28)...` | `Jerman karo Kaisar Wilhelm I 1871 (ayat 28)...` | German emperor is standardly **`Wilhelm I`** (as in `claude`), not English `William I` |
| 106 | `Herodotus` | Herodotus c. 484–425 B.C.E., writes The Histories | `Herodotus udakara 484 – udakara 425 SM, nulis The Histories` | `Herodotus udakara 484 – 425 SM, nulis The Histories` *(or `Sajarah`)* | Note: `gemini` kept `udakara 425` even though `english` updated `c. 484–425` (dropped second `c.`); book title `The Histories` may stay italicized/Latin or translate |
| 118 | `epic_gilgamesh` | Epic of Gilgamesh (Sîn-lēqi-unninni) | `Epos Gilgamesh (Sin-leqi-unninni)` | `Epos Gilgamesh (Sîn-lēqi-unninni)` | Preserve scholarly Akkadian diacritics `Sîn-lēqi-unninni` (as in `claude`/`google`) |
| 149 | `Dionysius_Exiguus` | Dionysius Exiguus, inventor of Anno Domini | `Dionysius Exiguus, penemu Anno Domini` | `Dionysius Exiguus, penemu Anno Domini` | Keep standard Latin scholarly name (standard in Indonesian/Javanese) |
| 196 | `Reu` | Reu | `Reu` | `Réu` *(or `Reu`)* | Verified on `jw.org/jv` (*Purwaning Dumadi 11:18*): **`Réu`** (NOT `claude`'s `Regu`) |
| 216 | `Samson` | Samson | `Samson` | **`Simson`** | Verified on `jw.org/jv` (*Terjemahan Donya Anyar*) |
| 219 | `David` | David | `David` | **`Daud`** | Verified on `jw.org/jv` (*Terjemahan Donya Anyar* uses **`Daud`**) |
| 220 | `Solomon` | Solomon | `Suleman` | **`Salomo`** | Verified on `jw.org/jv` (*Terjemahan Donya Anyar* uses **`Salomo`**, as in `claude`) |
| 234 | `jehoiada` | Jehoiada | `Yoyada` | **`Yéhoyada`** | Verified on `jw.org/jv` (*Terjemahan Donya Anyar* uses **`Yéhoyada`** for the High Priest) |
| 245 | `Ammon` | Ben-ammi (Ammon) | `Ben-ammi (Ammon)` | `Ben-ami (Amon)` *(or keep `Ben-ammi (Amon)`)* | Match `L358` `Wong Amon` |
| 247 | `Rebekah` | Rebekah | `Rebekah` | **`Ribkah`** | Verified on `jw.org/jv` (*Terjemahan Donya Anyar* uses **`Ribkah`**) |
| 319–323 | `Jebusite`..`Arkite` | Jebusite, Amorite, Girgashite, Hivite, Arkite | `Yebusi`, `Amori`, `Girgasi`, `Hiwi`, `Arki` | `Wong Yebusi`, `Wong Amori`, `Wong Girgasi`, `Wong Hiwi`, `Wong Arki` *(or drop `Wong` on L324–327)* | `gemini` omits `Wong` on `L319–323` but adds `Wong` on `L324–327` (`Wong Sini`, `Wong Arvad`, `Wong Zemar`, `Wong Hamat`) — unify both halves! |
| 384, 398 | `Jehoram2`, `Jehoram` | Jehoram | `Yehoram` | **`Yéhoram`** | Verified on `jw.org/jv` (*Terjemahan Donya Anyar*) |
| 387, 402 | `Jehoash`, `Jehoash2` | Jehoash / Jehoash (alone) | `Yehoash` / `Yehoash (dhewekan)` | **`Yéhoas`** / **`Yéhoas (dhèwèkan)`** | Verified on `jw.org/jv` (*Terjemahan Donya Anyar*) |
| 415 | `Jehoahaz` | Jehoahaz | `Yehoahas` | **`Yéhoahaz`** | Verified on `jw.org/jv` (*Terjemahan Donya Anyar*) |
| 441 | `Medopersia_c` | Medo-Persia | `Medo-Persia` | **`Média-Pèrsia`** | Verified on `jw.org/jv` (*Lampiran B9*) |
| 504 | `oxyrhynchus` | Oxyrhynchus Papyri | `Papirus Oxyrhynchus` | `Papirus Oxyrhynchus` | Standard scholarly Latin/Greek papyrus name (optional `Papirus Oksirinkhus`) |
| 512 | `Copernicus` | Nicolaus Copernicus | `Nicolaus Copernicus` | `Nikolaus Kopernikus` *(or keep `Nicolaus Copernicus`)* | `claude` adapts to `Nikolaus Kopernikus`; either is acceptable in Javanese |

### C. Footnotes Cluster (`*_fn`, L349–L369) in `gemini`
`gemini` correctly uses authentic Javanese **`Wong ...`** (vs. `claude`'s Indonesian `Orang ...`) and clean `:` spacing (0 stray `:\s+\d` errors). However, book names in `gemini` mix traditional Javanese, Indonesian, and English forms (`Jabur`, `Tawarikh`, `Raja-raja`, `Hakim-hakim`, `Ezra`, `Pangandika Ulangan`):

- **`L349` `Ham_fn`**: `1) Wong Mesir: Jabur 105:23` → align `Jabur` vs. **`Mazmur`** (see Q3)
- **`L352` `Elam_fn`**: `4) Wong Elam: Ezra 4:9` → `Èzra 4:9` (or `Ezra 4:9`)
- **`L353` `Asshur_fn`**: `5) Wong Asyur: Yehezkiel 27:23` → **`Yèhèzkièl 27:23`** (and `Wong Asiria` or `Wong Asyur` to match `L44`/`L333`)
- **`L354` `Casluh_fn`**: `6) Wong Filistin: 1 Tawarikh 1:12` → **`1 Babad 1:12`** (verified JW Javanese NWT)
- **`L355` `Cush_fn`**: `7) Wong Etiopia [Kusy]: 2 Raja-raja 19:9` → **`2 Para Raja 19:9`** (verified JW Javanese NWT)
- **`L356` `Edom_fn`**: `8) Wong Edom: Wilangan 20:14-17` (already NWT `Wilangan`)
- **`L357` `Moab_fn`**: `9) Wong Moab: Pangandika Ulangan 23:3, 4` → **`Pangandharing Torèt 23:3, 4`** (verified JW Javanese NWT)
- **`L359` `Midian_fn`**: `11) Wong Midian: Wilangan 31:2, 3` (already NWT `Wilangan`)
- **`L363` `Heth_fn` & `L367` `Ishmael_fn`**: `Purwaning Dumadi` (already NWT)
- **`L366` `Lud_fn`**: `17) Wong Lidia:  Tawarikh 1:17` → **`17) Wong Lidia: 1 Babad 1:17`** (fixes dropped `1` and double space!)
- **`L368` `Amorite_fn`**: `19) Wong Amori: Hakim-hakim 6:10` → **`Para Hakim 6:10`** (verified JW Javanese NWT)

---

## 4. Era Markers, Circa/Verse Markers & JW Javanese NWT Consistency

### A. Era Markers (`SM` / `M` vs. `S.M.` / `M.`)
Verified on `jw.org/jv` (*Kitab Suci Terjemahan Donya Anyar*, Lampiran B9 *Pamréntahan Paling Kuwat sing Diramalké Danièl*, and chronological articles such as `4026 SM`, `607 SM`, `1914 M`):
- **Official JW Javanese NWT convention is `SM` (*Sadurungé Masèhi*) and `M` (*Masèhi*) without periods.**
- Currently, `gemini` mixes **`SM`/`M`** (31 rows, e.g. `L13–15`, `L20–21`, `L25–27`, `L29`, `L35–43`, `L85–88`, `L105–116`, `L120–130`, `L158–162`), **`S.M.`/`M.`** with periods (18 rows: `L44–49`, `L51`, `L57`, `L59`, `L74–76`, `L78`, `L80–81`, `L83`, `L457–470`), and **`Masehi 1008`** (`L73`), plus full forms `Sadurunge Masehi` / `Masehi` on `L5`–`L6`.
- **Recommended**: Standardize all abbreviated era markers across `text` to **`SM`** / **`M`** (no periods), while keeping `L5 BCE` = `Sadurungé Masèhi (SM)` (or `SM`) and `L6 CE` = `Masèhi (M)` (or `M`). *(See Question JV-1.)*

### B. Circa (`c.`), Verse (`(v5)`) & Watchtower (`(w20 May)`) Markers
- **Circa (`c.`)**: `gemini` mixes `watara` (12 rows: `L35–41`, `L51`, `L75–78`), `udakara` (10 rows: `L106`, `L108–112`, `L114–116`, `L120–121`, `L166`, `L171`, `L173`), and Indonesian `kisar` (3 rows: `L130`, `L148`, `L159`), whereas `jw.org/jv` prose commonly uses `kira-kira` or `udakara`.
  - **Recommended**: Standardize all circa markers to **`udakara`** (high-register/natural Javanese, concise enough for tight boxes) or **`kira-kira`** (matching `jw.org/jv` prose), removing all 3 `kisar` occurrences and redundant `watara taun` → `udakara`. *(See Question JV-2.)*
- **Verse markers (`(v5)`, `(v10)`, `(v18, 19)`, `(v28)`, `(v30b)`, `(v31a)` on `L86`, `L88`, `L92`)**: `gemini` cleanly expands all of them to **`(ayat 5)`**, **`(ayat 11, 12)`**, **`(ayat 28)`**, **`(ayat 30b)`**, etc. (natural and clear in Javanese; compact `(ay. 5)` is optional if box width is tight).
- **Watchtower citation (`L95` `(w20 May)`)**: Both `gemini` and `claude` correctly preserve **`(w20 Mei)`** (did NOT fall into the "May 20" date trap).

### C. JW Javanese NWT Bible Books & Theological Terms (`jw.org/jv`)
Verified against *Kitab Suci Terjemahan Donya Anyar* (released Nov 28, 2020 on `jw.org/jv`):

| English | Currently in `gemini` | Verified JW Javanese (`jw.org/jv`) | Affected Lines |
|---|---|---|---|
| Genesis | `Purwaning Dumadi` / `Katingal` (`L82`) | **`Purwaning Dumadi`** | `L82`, `L162`, `L363`, `L367` |
| Exodus | `Piwulang` (`L80`) / `Metu` (`L157`) | **`Pangentasan`** | `L80`, `L157` |
| Numbers | `Wilangan` | **`Wilangan`** | `L356`, `L359` |
| Deuteronomy | `Pangandika Ulangan` | **`Pangandharing Torèt`** | `L357` |
| Judges | `Hakim-hakim` | **`Para Hakim`** | `L368` |
| 1–2 Kings | `1 Raja-raja`, `2 Raja-raja` | **`1 Para Raja`**, **`2 Para Raja`** | `L23`, `L355` |
| 1 Chronicles | `1 Tawarikh` / `Tawarikh` (`L366`) | **`1 Babad`** | `L354`, `L366` |
| Psalms | `Jabur` (`L349`) / `Mazmur` (`L141`, `L314`) | `Mazmur` (JW NWT online) / `Jabur` (traditional Javanese) | `L141`, `L314`, `L349` *(see Q3)* |
| Ezekiel | `Yèhèzkièl` | **`Yèhèzkièl`** | `L45`, `L136`, `L353`, `L433` |
| Daniel | `Danièl` (`L58–59`) / `Daniel` (rest) | **`Danièl`** | `L24`, `L29`, `L58–59`, `L84–85`, `L94`, `L132`, `L163–165`, `L179`, `L432`, `L435–439` |
| Hosea / Hoshea | `Hosea` (both `L424` & `L425`) | **`Hosyéa`** (`L424` king) / **`Hoséa`** (`L425` prophet) | `L424`, `L425` |
| Matthew | `Mateus` | **`Matéus`** / `Mateus` | `L96`, `L137`, `L138`, `L179` |
| Acts | `Para Rasul` | `Kisah` (*Kisah Para Rasul* in JW NWT) / `Para Rasul` (traditional) | `L80`, `L83`, `L465` *(see Q3)* |
| 1 Corinthians | `1 Korinta` | **`1 Korintus`** | `L138` |
| 1 Thessalonians | `1 Tesalonika` | **`1 Tésalonika`** | `L135`, `L138` |
| 2 Peter | `2 Pétrus` | **`2 Pétrus`** / `2 Petrus` | `L139` |
| Temple | `padalem an suci` (`L23`), `Bait Allah` (`L46`) | **`Bait Suci`** / **`Bait`** (JW NWT) or `Padaleman Suci` (traditional) | `L23`, `L46` |
| Great crowd (`L141`) | `Wong akeh banget` | **`Kumpulan gedhé wong akèh`** (*Wahyu 7:9*) / `Wong akèh banget` | `L141` |

---

## 5. Grammar, Capitalization, Typography & Unicode

- **Unicode / Encoding Scan**: **0** ZWSP (`\u200b`, `\ufeff`), **0** ZWJ/ZWNJ (`\u200c`, `\u200d`), **0** non-NFC decomposed strings, **0** cross-script homoglyphs, and **0** blank active rows across `text`, `gemini`, and `claude`.
- **Intentional Layout Rows Preserved**:
  - `L19 age_kings` = `'taun'` and `L50 became_king` = `'dadi ratu nalika umur'` (already valid Javanese in both `text` and `gemini`, forming natural SVO `dadi ratu nalika umur <N> taun`; keep intact).
  - `L2 version` = `'6.12'` and `L471–L496` (`checked=True` numeric spans) + `L126 tang-dynasty2` (`'618-690, 705-907'`) keep ASCII digits unchanged.
- **Typography & Spacing Fixes on `gemini` Base**:

| Line | Key | `gemini` (`col 11`) | Proposed Fix | Issue |
|---:|---|---|---|---|
| 23 | `temple2` | `479 taun nganti pambangunan padalem an suci – 1 Raja-raja 6:1` | `479 taun nganti pambangunan Bait Suci – 1 Para Raja 6:1` *(or `padaleman suci`)* | Stray space inside `padalem an` |
| 57 | `69weeks3` | `Yésus wiwit ngLadosi 29 M. (Lukas 3:1, 21)` | `Yésus wiwit ngladosi 29 M (Lukas 3:1, 21)` | CamelCase typo `ngLadosi` |
| 58, 65, 68, 69, 70, 74 | `ransom`, `watchtower`, `new_world_translation1`, `new_world_translation2`, `cold_war`, `john` | Uses `”...` on opening side | `“...”` (proper paired curly quotes) | Right-only closing curly quotes `”` used as opening quotes (`L135` uses straight `"..."`) |
| 66 | `jehovahs_witnesses` | `...(yérsaya 43:10, 12)...` | `...(Yésaya 43:10, 12)...` | Lowercase + stray `r` in `yérsaya` |
| 74 | `john` | `Yohanes nulis ”wahyu” nalika di buwang ing Patmos 96-98 M.` | `Yohanes nulis “Wahyu” nalika dibuwang ing Patmos 96-98 M` | Lowercase `wahyu` + stray space in `di buwang` |
| 160, 507 vs. 520–521 | `xia-dynasty2_c`, `ming-dynasty_c` vs. `three-kingdoms_c`, `sixteen-kingdoms_c` | `China` (`L160`, `L507`) vs. `Tiongkok` (`L520`, `L521`) | Standardize all 4 to **`Tiongkok`** (or all to **`China`**) | Inconsistent country name across Chinese dynasty boxes |
| 162 | `joseph_jacob_reunited` | `...1728 SM ( Purwaning Dumadi 45:11; 47:9)` | `...1728 SM (Purwaning Dumadi 45:11; 47:9)` | Stray space after opening parenthesis `(` |
| 328 | `Cush` | `KusY` | `Kusy` *(or `Kus`)* | Uppercase typo `Y` at end of `KusY` |
| 366 | `Lud_fn` | `17) Wong Lidia:  Tawarikh 1:17` | `17) Wong Lidia: 1 Babad 1:17` | Double space after `:` + dropped `1` |
| 525–538 | `byzantine_empire_c`..`seljuk_empire_c` | `Kakaisaran` (`L525–529`, `L538`) vs. `Kraton` (`L143–145`) | Consistent (`Kraton` for kingdoms, `Kakaisaran` for empires — note `L143–145` can optionally align to `Kakaisaran`) | Minor register variation (`Kakaisaran` vs `Kraton`) |

---

## Questions Before Applying Changes

- **JV-1 (Base population & era markers):** Approve populating the 509 untranslated/pre-sync English rows in `text` from **`gemini` (`col 11`)** with all Section 1–5 overrides applied (preserving `L19` `'taun'` and `L50` `'dadi ratu nalika umur'`), and standardizing all abbreviated era markers (`S.M.`/`M.`/`Masehi`) to **`SM` / `M`** (matching `jw.org/jv` *Terjemahan Donya Anyar* and *Lampiran B9*)?
- **JV-2 (Circa marker):** Standardize all circa markers (`watara`, `udakara`, `kisar`) to **`udakara`** (concise standard Javanese) or **`kira-kira`** (frequent in `jw.org/jv` prose)?
- **JV-3 (Bible book names — JW Javanese NWT vs. traditional Javanese):** On `jw.org/jv` (*Terjemahan Donya Anyar*), Old Testament books are **`Purwaning Dumadi`**, **`Pangentasan`**, **`Wilangan`**, **`Pangandharing Torèt`**, **`Para Hakim`**, **`1/2 Para Raja`**, and **`1 Babad`**, while `Mazmur` (vs. traditional `Jabur`) and `Kisah` (vs. traditional `Para Rasul`) appear in JW NWT citations. Should we standardize all Bible book names to **JW Javanese NWT** (`1 Babad`, `1 Para Raja`, `Para Hakim`, `Pangandharing Torèt`, `Mazmur`, `Kisah`) or keep traditional Javanese **`Jabur`** / **`Para Rasul`** alongside them?
- **JV-4 (Javanese `é`/`è` diacritics & `Wong` prefix):** Standardize JW Javanese NWT `é`/`è` diacritics across all prose and biblical names (`Yéhuwah`, `Yésus`, `Yérusalèm`, `Danièl`, `Yèhèzkièl`, `Matéus`, `Réu`, `Simson`, `Daud`, `Salomo`, `Ribkah`, `Yéhoahaz`, `Yéhoas`, `Yéhoram`, `Yéhoyada`, `Hosyéa`/`Hoséa`), and unify `L319–323` (`Wong Yebusi`..`Wong Arki`) with `L324–327` (`Wong Sini`..`Wong Hamat`)?
