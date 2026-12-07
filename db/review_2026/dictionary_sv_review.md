# Audit & Proposed Fixes for `db/dictionary_sv.csv` (Branch `6.12`)

## Applied Status (2026-12-07, branch 6.12)

- **Applied to `db/dictionary_sv.csv`:** Updated **418** active rows in column `text` (`col[1]`) using `gemini` (`col[11]`) as the base plus **75** verified overrides.
- **Preserved unchanged:** Header row, all **33** `deprecated` rows, all columns `c != 1`, `L2 version` (`'6.12'`), layout rows (`L19 age_kings`, `L50 became_king`), all **26** numeric date range rows (`L471–L496`), and **93** active rows already matching the target Swedish/universal value.
- **Confirmed conventions applied:**
  - **SV-1:** Populated `text` from `gemini` + 75 overrides (`Siloamtunneln` on `L131`, corrected `L138`, `Simeon` on `L254`, `Jakob/` on `L237`, `den 14 nisan` on `L25`/`L42`, `Gog i Magog` on `L136`, NWT spellings `Shela`, `Reguel`, `Sammah`, `Elisa`, `Sallum`, `siv`, `Lakis`, and `Barak, Debora, Jael` on `L208`).
  - **SV-2:** Standardized all era markers to lowercase JW Swedish `f.v.t.` / `v.t.` (including `L5–L6` and all 18 secular `f.Kr.`/`e.Kr.` rows, with zero spurious eras).
  - **SV-3:** Aligned Bible book names and JW terms to the 2017 Swedish NWT *Studiebibeln* (`1 Kungaboken`, `Matteus`, `Lukas`, `1 Korinthierna`, `Galaterna`, `1 Thessalonikerna`, `2 Timoteus`, `2 Petrus`, `Guds rike`, `avslutningen på världsordningen`, `Bibelforskarna`, `Uppenbarelseboken`).
  - **SV-4:** Used indefinite singular Canaanite tribe forms (`Jebusé`–`Hamaté` on `L319–L327`), `King James bibel 1611` (`L56`), `(w20 maj)`/`ca`/`(v. 5)`, and compact `QfR` (`L135`).
- **Verification passed:** 573 LF-terminated lines, 15 columns on every row, header/deprecated/`c != 1` byte-for-byte identical, 3/3 cuneiform parity (`gilgamesh`, `ur3`, `hammurabi`), `Barak` (`L208`) verified, zero unintended blank active rows, and zero ZWSP/homoglyph/NFD anomalies.

## Summary of Findings

Out of **539 active translatable rows** (572 total data rows, 33 `deprecated`) in [dictionary_sv.csv](../dictionary_sv.csv), only **26 / 539** are marked `checked=True` — and all 26 are pure numeric date ranges (`L471–L496`). In column `text` (`col[1]`), **510 active rows** are still untranslated or stale English: **483** match `english` byte-for-byte (27 numeric/version rows `L2`, `L471–L496`, ~92 universal proper names/Bible references, and 364 untranslated prose/name/footnote rows), and **54** hold stale pre-sync English variants (`BCE`/`BC`/`AD`/`CE`, `400 year infliction`, `Jeoahaz`, `Schammah`, `Schallum`, `Habakuk`, etc.). Only **2 active rows** in `text` are currently translated into Swedish (`L19 age_kings`: `'års ålder'`, and `L50 became_king`: `'blir kung vid'`).

Populating `text` cleanly in one pass requires updating **418 active rows** (leaving 27 numeric/version rows, 2 already-translated Swedish rows, and 92 universal proper names/Bible refs that are already identical in Swedish).

- **Recommended base column:** **`gemini` (`col[11]`)** is overwhelmingly the cleanest base to populate `text` from (512/539 active rows populated, 0 ZWSP/NFD/homoglyphs, 0 cuneiform/numeric parity drops, Swedish `ca` and `(v. 5)` verse markers, and strong alignment with JW Swedish terminology like `vildmarken`, `Domartiden`, `Nationernas fastställda tider`, `Nordens kung`/`Söderns kung`, and `1 Moseboken`).
- **Required overrides on top of `gemini`:** Auditing all 539 active rows of `gemini` against `jw.org/sv` (*Nya världens översättning* 2017 *Studiebibeln* and 2003 edition) identified **75 rows** needing targeted corrections/overrides before copying into `text` (plus keeping the 27 empty numeric/version rows `L2`, `L471–L496` as-is).

| Issue Category | Affected Active Rows | Examples |
|---|---:|---|
| **1. Critical factual, dropped-content & MT-base bugs** | 12 *(in `text` / `gemini` / `claude`)* | `text`: German/stale `Schammah` (`L282`), `Schallum` (`L420`), `Jeoahaz` (`L400–401`), `Habakuk` (`L431`), `400 year infliction` (`L83`, `L101`); `gemini`: **`Siloamdammen`** ("pool" instead of `Siloamtunneln`, `L131`), hallucinated **`de övriga kungadömets arvingar`** (`L138`), dropped `/` on **`Jakob`** (`L237`, duplicating `L202`), **`Simon`** for OT `Simeon` (`L254`), raw `Shallum` (`L420`); `claude`: off-by-one century **`400-talet`** (`L62`) & Cyrillic **`Hasarmavет`** (`L340`) |
| **2. Severe Google Translate & MT blunders** | 18 *(across MT cols)* | `google`: active-voice **`Jesus döpte`** (`L15`) & **`Cornelius döpte`** (`L59`), `Israels division` (`L43`), `tar emot 10 plågor` (`L81`), `400 år till följd` (`L83`) / `påföljd` (`L101`), `Lachish bokstäver` (`L114`), `7 gånger` (`L29`); `deepl`: **`(vecka 20 i maj)`** for `(w20 May)` (`L95`), `Svämmande regn` (`L12`), `Gonghe-distriktet` (`L129`), `Sammanträde för rikets härskare` (`L138`); `gemini`: English ordinal calque **`nisan 14:e`** (`L25`, `L42`), `Gog av Magog` (`L136`), `Oxyrhynchus-papyrusarna` (`L504`), `Reuel`/`Sela`/`Samma`/`Elisha` (`L279`, `L193`, `L282`, `L405`) |
| **3. Untranslated English in `text` & `gemini` overrides** | **418** total updates (`75` `gemini` overrides) | 510 untranslated/stale rows in `text` (418 needing concrete edits); 17 `gemini` overrides for Canaanite tribes (`L319–327` `-é`/`-éerna`), footnotes (`L356`, `L367`), `QfR` (`L135`), `King James Bible` (`L56`), dropped parentheticals (`L184–185`), `Cyrus` (`L448`), `Anglo-amerikansk` (`L90`, `L455`) |
| **4. Era markers (`f.v.t.`/`v.t.`) & JW NWT consistency** | 34 *(in `gemini`)* | 20 era fixes in `gemini`: capitalized `F.v.t.`/`V.t.` (`L5–6`) & secular `f.Kr.`/`e.Kr.` (`L85`, `L88`, `L105–116`, `L120–123`) → **`f.v.t.` / `v.t.`**; 14 JW NWT 2017 *Studiebibeln* vs 2003 alignments (`L41`, `L49`, `L66`, `L96`, `L132`, `L137`, `L139`, `L140`, `L157`, `L179`, `L236`, `L355` + `L114–115` `Lakis`) |
| **5. Grammar, typography & Unicode cleanup** | 11 *(in `gemini`)* | Thousands spacing `2 520` / `1 000` / `2 000` (`L29`, `L140`, `L142`); en-dash `–` in verse ranges (`L356`, `L435`, `L439`); `ziv` → **`siv`** (`L14`); `uppfinnare` → `upphovsman` (`L149`); lowercase `ca` (`L159`, `L173`); `Södra Song` (`L509`); Vietnamese diacritics/hyphens `Trần-dynastin` (`L535`) & `Nguyễn-herrarna` (`L537`). **0** ZWSP/NFD/homoglyphs in `text` & `gemini`. |

---

## 1. Critical Factual, Copy-Paste, Dropped-Content & Cuneiform Bugs

All 539 active rows were scanned mechanically for structural integrity (573 LF-terminated lines, 15 columns on every row), Unicode anomalies, numeric parity (`\d+`), cuneiform parity (`gilgamesh` L117, `ur3` L151, `hammurabi` L152), and duplicate values across distinct `english` keys.
- **Cuneiform & numeric parity in `text` and `gemini`:** All three Sumerian cuneiform strings (`L117`, `L151`, `L152`) match `english` byte-for-byte. Every number difference in `gemini` (9 rows) is intentional (Swedish `1–5 Moseboken` adding the book number `1`–`5`, and `L62` `4th century` → `300-talet`).
- **Intentional layout rows preserved:** `L19 age_kings` (`'års ålder'`) and `L50 became_king` (`'blir kung vid'`) are already properly split in `text` and match `gemini` (`claude` leaves `L19` blank and appends `åldern` on `L50`, which would break the `became_king <N> age_kings` template).

However, **both current `text` and the MT candidate columns (`gemini`, `claude`)** contain critical defects that must be fixed when populating `text`:

| Line | Key | Source / Column | Current Value | Proposed Fix | Issue |
|---:|---|---|---|---|---|
| 62 | `tischendorf` | `claude` | `...från 400-talet år 1844` | `Tischendorf upptäcker Codex Sinaiticus från 300-talet år 1844` | **Off-by-one century error in `claude`:** in Swedish, `400-talet` = 5th century (401–500); 4th century is **`300-talet`** (`gemini` is right) |
| 83, 101 | `affliction`, `affliction1` | `text` | `400 year infliction ...` | `400 år av förtryck (Apostlagärningarna 7:6) – Ismael 1913 f.v.t.` / `400 år av lidande` | Stale English typo `infliction` left in `text` |
| 131 | `siloam-tunnel` | `gemini` | `Hiskia förlänger Siloamdammen` | `Hiskia förlänger Siloamtunneln` | **Critical factual error in `gemini`:** translated `tunnel` as **`dammen`** ("pool") instead of **`tunneln`** (`jw.org/sv` uses *Siloamtunneln*) |
| 138 | `anointed` | `gemini` | `Insamlandet av de övriga kungadömets arvingar (...)` | `Insamlandet av rikets härskare (Matteus 24:31; 1 Korinthierna 15:50–53; 1 Thessalonikerna 4:15–17)` | **Hallucinated content in `gemini`:** added *"de övriga ... arvingar"* ("the remaining heirs") instead of `"Gathering of Kingdom rulers"` |
| 237 | `Jacob2` | `gemini` | `Jakob` | `Jakob/` | **Dropped trailing `/` in `gemini`**, creating an exact duplicate with `L202 Jacob` (`Jakob`) |
| 254 | `Simeon` | `gemini` | `Simon` | `Simeon` | **Wrong biblical person in `gemini`:** substituted NT Greek `Simon` for OT patriarch `Simeon` (verified `1 Moseboken 29:33` on `jw.org/sv`: **Simeon**) |
| 282 | `Shammah` | `text` / `gemini` | `Schammah` (`text`) / `Samma` (`gemini`) | `Sammah` | `text` retains German `Sch-`; `gemini` drops `-h`. Verified `1 Moseboken 36:13` on `jw.org/sv`: **`Sammah`** |
| 340 | `Hazarmaveth` | `claude` | `Hasarmavет` | `Hasarmavet` | **Cross-script homoglyph bug in `claude`:** final `е` (`U+0435`) and `т` (`U+0442`) are **Cyrillic**! (`gemini` has clean ASCII `Hasarmavet`) |
| 400, 401 | `Jehoahaz2`, `JehoahazJehoash` | `text` | `Jeoahaz` / `Jeoahaz and Jehoash` | `Joahas` / `Joahas och Joas` | Pre-sync English typo `Jeoahaz` left in `text` |
| 420 | `Shallum` | `text` / `gemini` | `Schallum` (`text`) / `Shallum` (`gemini`) | `Sallum` | `text` retains German `Sch-`; `gemini` left English `Shallum`. Verified `2 Kungaboken 15:10, 13` on `jw.org/sv`: **`Sallum`** |
| 431 | `Habakkuk` | `text` | `Habakuk` | `Habackuk` | Pre-sync typo left in `text`; verified on `jw.org/sv`: **`Habackuk`** |

*(Note: `L424 Hoshea` and `L425 Hosea` both become **`Hosea`** in Swedish, which is NOT a bug — `2 Kungaboken 17:1` on `jw.org/sv` genuinely spells King Hoshea as **`Hosea`**, identical to the prophet.)*

---

## 2. Severe Google Translate & Machine-Translation Blunders

While `text` has not yet been populated with MT output, the `google`, `deepl`, `claude`, and `gemini` columns contain classic traps from the 2026 playbook that must be documented so none slip into `text`:

| Line | Key | English | MT Trap Found | Proposed Swedish | Issue |
|---:|---|---|---|---|---|
| 12 | `Deluge` | `Deluge` | `deepl`: `Svämmande regn` | `Den stora översvämningen` | `deepl` translated as literal "flooding rain"; `jw.org/sv` *Insikt* uses **`Den stora översvämningen`** (`gemini`) |
| 15 | `69weeks` | `Jesus baptized autumn 29 C.E.` | `google`: `Jesus döpte hösten 29 v.t.` | `Jesus döptes hösten 29 v.t.` | **Active voice `döpte`** = "Jesus baptized [someone]" instead of passive **`döptes`** |
| 25 | `jesus_service` | `3.5 years of Jesus’ service, executed Nisan 14, 33 C.E.` | `gemini`: `3,5 år av Jesu tjänst, avrättad nisan 14:e, 33 v.t.` | `Jesu 3,5-åriga tjänst, avrättad den 14 nisan 33 v.t.` | English ordinal calque **`nisan 14:e`** (`14th`) + awkward `3,5 år av Jesu tjänst` |
| 29 | `7times2` | `7 times – 2520 years...` | `google`/`deepl`: `7 gånger` | `7 tider – 2 520 år till det messianska riket 1914 v.t. (Daniel 4:23)` | `gånger` = multiplication/frequency ("7 instances") instead of prophetic **`7 tider`** |
| 42 | `event_exodus` | `Exodus from Egypt on Nisan 14th, 1513 B.C.E.` | `gemini`: `...nisan 14:e, 1513 f.v.t.` | `Uttåget ur Egypten den 14 nisan 1513 f.v.t.` | English ordinal calque **`nisan 14:e`** |
| 43 | `event_division_kingdom` | `Division of Israel 997 B.C.E.` | `google`: `Israels division 997 f.Kr` | `Israels delning 997 f.v.t.` | `division` = military unit / arithmetic division instead of **`delning`** |
| 59 | `cornelius` | `Cornelius baptized at the end of 70 weeks...` | `google`: `Cornelius döpte...` | `Cornelius döps vid slutet av de 70 veckorna (Daniel 9:24) år 36 v.t.` | **Active voice `döpte`** = "Cornelius baptized [others]" |
| 81 | `10plagues` | `1513 B.C.E. Egypt receives 10 plagues` | `google`: `Egypten tar emot 10 plågor` | `1513 f.v.t. Egypten drabbas av de 10 plågorna` | Literal `tar emot` ("accepts/welcomes 10 plagues") instead of **`drabbas av`** |
| 83, 101 | `affliction`, `affliction1` | `400-year affliction...` | `google`: `400 år till följd` / `400 år påföljd` | `400 år av förtryck (Apostlagärningarna 7:6) – Ismael 1913 f.v.t.` / `400 år av lidande` | Completely garbled (`till följd` = "as a result", `påföljd` = "legal penalty") |
| 95 | `king_north5` | `Russia since 2017 (w20 May)` | `deepl`: `(vecka 20 i maj)` | `Ryssland sedan 2017 (w20 maj)` | **`deepl` misread Watchtower ref `(w20 May)` as "week 20 in May"**! (`gemini` preserved `(w20 maj)`) |
| 114 | `lachish_letters` | `Lachish letters c. 590 B.C.E.` | `google`: `Lachish bokstäver...` | `Lakisbreven ca 590 f.v.t.` | **`bokstäver`** = "alphabet characters" instead of correspondence (`-breven`); `jw.org/sv` uses **`Lakis`** |
| 129 | `gonghe` | `Gonghe Regency 841-828 B.C.E.` | `deepl`: `Gonghe-distriktet...` | `Gonghe-regentskapet 841–828 f.v.t.` | `distriktet` ("district") instead of **`regentskapet`** |
| 132 | `Angloamerica2` | `The Anglo-American World Power is symbolized...` | `google`: `Anglo-amerikansk symboliseras av...` | `Det anglo-amerikanska världsväldet symboliseras av fötterna av järn blandat med lera i profetian i Daniel 2:33, 41–43` | Bare adjective without noun (`google`/`gpt`); `gemini` used `Anglosaxisk-amerikanska` instead of `jw.org/sv` **`Det anglo-amerikanska världsväldet`** |
| 136 | `gog_of_magog` | `Attack of Gog of Magog...` | `gemini`: `Gog av Magogs angrepp...` | `Gog i Magogs angrepp (Hesekiel 38:1, 2, 9–12, 18–23)` | Verified on `jw.org/sv`: official JW Swedish term is **`Gog i Magog`** (not `Gog av Magog`) |
| 137 | `sheep_goat` | `...separating sheep and goats...` | `deepl`: `de goda skiljs från de onda` | `Jordens invånare döms, fåren skiljs från getterna (Matteus 25:31–33)` | `deepl` erased the biblical metaphor (`fåren`/`getterna`) |
| 138 | `anointed` | `Gathering of Kingdom rulers...` | `deepl`: `Sammanträde för rikets härskare` | `Insamlandet av rikets härskare (...)` | `Sammanträde` = "committee meeting" |
| 193, 279, 282, 405 | `Shelah`, `Reuel`, `Shammah`, `Elisha` | `Shelah`, `Reuel`, `Shammah`, `Elisha` | `gemini`: `Sela`, `Reuel`, `Samma`, `Elisha` | `Shela`, `Reguel`, `Sammah`, `Elisa` | Verified against `jw.org/sv` (*1 Moseboken 11:12; 36:4, 13*; *2 Kungaboken*): NWT uses **`Shela`**, **`Reguel`**, **`Sammah`**, **`Elisa`** |
| 504 | `oxyrhynchus` | `Oxyrhynchus Papyri` | `gemini`: `Oxyrhynchus-papyrusarna` | `Oxyrhynchus-papyrerna` | Non-standard Swedish plural `papyrusarna`; SAOL plural of *papyrus* is **`papyrer` / `papyrerna`** (`claude`) |

---

## 3. Untranslated English in `text`, Base Column Recommendation & Full Override List

Because **510 / 539** active rows in `text` are still untranslated or stale English (**418** requiring concrete text edits), we audited `gemini` (`col[11]`), `claude` (`col[12]`), `google` (`col[9]`), and `deepl` (`col[13]`) side by side to determine the cleanest base for a single-pass population:

### Base Column Recommendation: Use `gemini` (`col[11]`) + 75 Verified Overrides
1. **Completeness & layout parity:** `gemini` populates **512 / 539** active rows, leaving empty only the **27** language-neutral numeric/version rows (`L2` `6.12` and `L471–L496` date ranges, where existing `text` is kept). Unlike `claude`, `gemini` preserves `L19 age_kings` (`'års ålder'`), matching `L50 became_king` (`'blir kung vid'`).
2. **Clean encoding & zero factual/century/homoglyph traps:** `gemini` has **0** ZWSP, **0** NFD decomposed strings, **0** cross-script homoglyphs (whereas `claude` has Cyrillic `е`/`т` in `L340 Hasarmavет`), **0** off-by-one century errors (whereas `claude` has `400-talet` in `L62`), and **0** dropped cuneiform or numeric values.
3. **Superior JW Swedish & biblical accuracy:** `gemini` correctly uses `1 Moseboken` (whereas `claude` uses non-NWT `1 Mosebok`), `vildmarken` (`L20`), `Den stora översvämningen` (`L12`), `Nationernas fastställda tider` (`L49`), `Nordens kung`/`Söderns kung` (`L87`, `L89`, `L91`, `L163–164`), `Harmageddon` (`L139`, `L141`), `Enos` (`L183`), `Metusael` (`L374`), `Basa` (`L392`), `Samgar` (`L207`), `Kesed, Haso, Pildas, Jidlaf, Teba, Tahas, Maaka` (`L271–276`), `Joksan, Jisbak, Sua, Misma, Nafis, Kedma` (`L298–312`), `Selef, Hasarmavet, Usal, Dikla, Saba, Ofir` (`L339–346`), `ca` for circa, and `(v. 5)` verse markers (`L86`, `L88`, `L92`).

### Complete Override List on Top of `gemini` (`col[11]`)

*(All 75 rows below override `gemini`; Section 4 & 5 also include the 20 era fixes and 14 JW NWT 2017 alignments so every single edit is explicitly listed in one place.)*

#### A. Standalone Proper Names, Idioms & History Overrides (beyond Sections 1 & 2)

| Line | Key | English | `gemini` | Proposed `text` | Reason |
|---:|---|---|---|---|---|
| 56 | `king_james` | `King James Bible 1611` | `King James Bible 1611` | `King James-bibeln 1611` | Untranslated `Bible` (optional if keeping English title — see `SV-4`) |
| 90 | `king_south2` | `British Empire 1870, Anglo-American World Power since 1914` | `Brittiska imperiet 1870, anglo-amerikansk världsmakt sedan 1914` | `Brittiska imperiet 1870, det anglo-amerikanska världsväldet sedan 1914` | Align with `jw.org/sv` **`anglo-amerikanska världsväldet`** & `L132` |
| 135 | `peace_security` | `“Peace and security!” (1 Thessalonians 5:3, this is one possibility, QfR 26/2, 25/11)` | `”Fred och säkerhet!” (1 Thessalonikerbrevet 5:3, detta är en möjlighet, QfR 26/2, 25/11)` | `”Fred och säkerhet!” (1 Thessalonikerna 5:3, detta är en möjlighet, Frågor från läsekretsen 26/2, 25/11)` | Raw English `QfR` → **`Frågor från läsekretsen`** (`jw.org/sv` series title) + 2017 book name (see `SV-4`) |
| 184 | `Kenan` | `Kenan (Cainan)` | `Kenan` | `Kenan (Kainan)` | `gemini` dropped parenthetical alternate spelling `(Kainan)` |
| 185 | `Mahalalel` | `Mahalalel (Mahalaleel)` | `Mahalalel` | `Mahalalel (Mahalaleel)` | `gemini` dropped parenthetical alternate spelling `(Mahalaleel)` |
| 277 | `Mahalath` | `Mahalath/` | `Mahalát/` | `Mahalat/` | Spurious acute accent `á`; verified `1 Moseboken 28:9` on `jw.org/sv`: **`Mahalat`** |
| 448 | `daniel2_4` | `Cyrus decrees return` | `Cyrus utfärdar dekret om återvändande` | `Kyros utfärdar dekret om återvändande` | Consistency with `L85` (`Kyros den store`) and `jw.org/sv` (**`Kyros`**) |
| 455 | `daniel2_11` | `Anglo-American World Power` | `Anglo-amerikansk världsmakt` | `Det anglo-amerikanska världsväldet` | Align with `L132` & Daniel 2 chart on `jw.org/sv` |

#### B. Canaanite Tribes (`L319–L327`) & Footnotes (`L349–L369`)

Verified directly against **1 Moseboken 10:16–18** in *Nya världens översättning* on `jw.org/sv`:
> *”16 Kanaan blev stamfar till **jebuséerna, amoréerna, girgaséerna**, 17 **hivéerna, arkéerna, sinéerna**, 18 **arvadéerna, semaréerna** och **hamatéerna**.”*

In `gemini`, `L319–323` awkwardly use singular definite **`-én`** (`Jebusén`, `Amorén`, etc.), while `L324–327` abruptly switch to secular plural definite **`-iterna`** (`Siniterna`, `Arvaditerna`, etc.). Standardizing all 9 to NWT `-é` (indefinite singular matching `L319–323` source `'Jebusite'`) or `-éerna` (matching `1 Mos 10:16–18`) is much cleaner; below shows indefinite singular **`-é`** for `L319–323` and NWT **`-éerna`** / **`-é`** consistent across all 9 (recommended: **`Jebusé`, `Amoré`, `Girgasé`, `Hivé`, `Arké`, `Siné`, `Arvadé`, `Semaré`, `Hamaté`** — or plural **`-éerna`** across all 9; see `SV-4`):

| Line | Key | English | `gemini` | Proposed `text` | Issue |
|---:|---|---|---|---|---|
| 319–323 | `Jebusite`, `Amorite`, `Girgashite`, `Hivite`, `Arkite` | `Jebusite`, `Amorite`, `Girgashite`, `Hivite`, `Arkite` | `Jebusén`, `Amorén`, `Girgasén`, `Hivén`, `Arkén` | `Jebusé`, `Amoré`, `Girgasé`, `Hivé`, `Arké` *(or `-éerna`)* | Definite `-én` on singular tribe boxes → indefinite **`-é`** (matching English singular) |
| 324–327 | `Sinite`, `Arvadite`, `Zemarite`, `Hamathite` | `Sinite`, `Arvadite`, `Zemarite`, `Hamathite` | `Siniterna`, `Arvaditerna`, `Semariterna`, `Hamatiterna` | `Sinéerna`, `Arvadéerna`, `Semaréerna`, `Hamatéerna` *(or sg. `Siné`...)* | Secular `-iterna` instead of NWT `1 Mos 10:17–18` **`-éerna`** |
| 355 | `Cush_fn` | `7) Ethiopians [Cushites]: 2 Kings 19:9` | `7) Etioper [kushiter]: 2 Konungaboken 19:9` | `7) Etioper [kushiter]: 2 Kungaboken 19:9` | 2003 `2 Konungaboken` → 2017 NWT **`2 Kungaboken`** |
| 356 | `Edom_fn` | `8) Edomites: Numbers 20:14-17` | `8) Edoméer: 4 Moseboken 20:14-17` | `8) Edomiter: 4 Moseboken 20:14–17` | Wrong demonym suffix `Edoméer` → **`Edomiter`** + en-dash `20:14–17` |
| 367 | `Ishmael_fn` | `18) Ishmaelites: Genesis 37:27` | `18) Ismaeliter: Första Moseboken 37:27` | `18) Ismaeliter: 1 Moseboken 37:27` | Spelled-out `Första Moseboken` inconsistent with `1`/`4`/`5 Moseboken` in all other footnotes (`L356–359`, `L363`) |

*(Note: `L369 Hivite_fn` `20) Hivéer [Gibeon]: Josua 9:3, 7` is already accurate — `Gibeon` is spelled identically in Swedish NWT.)*

#### C. Pure Numeric / Version Rows (Keep Existing `text`, Do Not Overwrite with Empty `gemini`)
- `L2 version` (`'6.12'`) and `L471–L496` (26 numeric date ranges, `checked=True`) are blank in `gemini` and must keep their existing `text` values unchanged.

---

## 4. Era Markers, Circa / Verse Markers & JW Swedish NWT Consistency

### A. Era Markers: Standardize All to **`f.v.t.`** / **`v.t.`** (20 rows in `gemini`)
Verified on `jw.org/sv` (*Nya världens översättning*, Appendix B9 Daniel 2 chart): JW Swedish uses lowercase **`f.v.t.`** (*före vår tideräkning*) and **`v.t.`** (*vår tideräkning*). In `gemini`, 32 BCE rows and 26 CE rows correctly use `f.v.t.` / `v.t.`, **but 18 historical/biblical rows** revert to secular **`f.Kr.` / `e.Kr.`** and `L5–6` are capitalized:
- **Capitalization (`L5–6`):** `L5 BCE` `F.v.t.` → **`f.v.t.`**; `L6 CE` `V.t.` → **`v.t.`** (matching inline usage and `claude`).
- **Secular `f.Kr.` / `e.Kr.` → `f.v.t.` / `v.t.` (18 rows):**
  - Biblical / archaeological rows (`L85 persia`, `L88 king_south`, `L105 rosetta`, `L114 lachish_letters`, `L115 lachish_reliefs`, `L116 mesha_stele`) — `f.Kr.` → **`f.v.t.`** (also `Lakishbreven`/`Lakishrelieferna` → **`Lakisbreven` / `Lakisrelieferna`**, verified `Josua 10` & `2 Kungaboken 18:14` on `jw.org/sv`!).
  - Classical & Chinese rows (`L106 Herodotus`, `L107 Aristotle`, `L108 Ptolemy`, `L109 Pythagoras`, `L110 Plato`, `L111 Socrates`, `L112 Josephus`, `L113 Cicero`, `L120 shang-dynasty`, `L121 western-zhou`, `L122 qin-dynasty`, `L123 western-han`) — `f.Kr.`/`e.Kr.` → **`f.v.t.` / `v.t.`** (matching `L124–125`, `L129–130`, `L148`, `L159`, `L466–470`, which already use `f.v.t.`/`v.t.` in `gemini`!).

### B. Circa (`ca`) & Verse Markers (`(v. 5)`)
- **Circa:** `gemini` uses standard Swedish **`ca`** (without period, per SAOL) uniformly across all 30+ circa entries — no `c.`/`c` leaks remain. (See Section 5 for capital `Ca` on `L159` and `L173`.)
- **Verse markers:** `gemini` already formats `(v. 5)`, `(v. 10)`, `(v. 18, 19)`, `(v. 28)`, `(v. 30b)`, etc. cleanly on `L86`, `L88`, `L92`.

### C. JW Swedish NWT 2017 (*Studiebibeln*) vs 2003 Edition Consistency (14 rows in `gemini`)
Verified directly against `jw.org/sv/bibliotek/bibeln/studiebibeln/` (2017 revision) vs older 2003 NWT terminology. Currently `gemini` mixes both editions (`1 Kungaboken` `L23` vs `2 Konungaboken` `L355`; `Matteus` `L96` vs `Matteusevangeliet` `L137–138`; `2 Timoteus` `L96` vs `2 Timoteusbrevet` `L41`). Aligning all rows to **2017 *Studiebibeln***:

| Line | Key | `gemini` (Mixed / 2003) | Proposed 2017 *Studiebibeln* (`jw.org/sv`) |
|---:|---|---|---|
| 41 | `rome2` | `...2 Timoteusbrevet skrivet...` | `Paulus andra fängelsevistelse i Rom ca 65 v.t., 2 Timoteus skrivet, Paulus avrättad` |
| 49 | `event_1914` | `...Guds kungarike börjar styra...` | `Nationernas fastställda tider (Lukas 21:24) slutar, Guds rike börjar styra i himlen 1914 v.t.` |
| 66 | `jehovahs_witnesses` | `Bibelstudenterna antar ett nytt namn...` | `Bibelforskarna antar ett nytt namn – Jehovas vittnen (Jesaja 43:10, 12) i Columbus, Ohio, 1931` |
| 96 | `time_of_end` | `...avslutningen på tingens ordning...` | `Kristi närvaro, avslutningen på världsordningen (Matteus 24:3), de sista dagarna (2 Timoteus 3:1)` |
| 114 | `lachish_letters` | `Lakishbreven ca 590 f.Kr.` | `Lakisbreven ca 590 f.v.t.` |
| 115 | `lachish_reliefs` | `Lakishrelieferna ca 681 f.Kr.` | `Lakisrelieferna ca 681 f.v.t.` |
| 135 | `peace_security` | `...1 Thessalonikerbrevet 5:3... QfR...` | `...1 Thessalonikerna 5:3... Frågor från läsekretsen 26/2, 25/11` |
| 137 | `sheep_goat` | `...Matteusevangeliet 25:31–33` | `Jordens invånare döms, fåren skiljs från getterna (Matteus 25:31–33)` |
| 138 | `anointed` | `...Matteusevangeliet 24:31; 1 Korinthierbrevet...; 1 Thessalonikerbrevet...` | `Insamlandet av rikets härskare (Matteus 24:31; 1 Korinthierna 15:50–53; 1 Thessalonikerna 4:15–17)` |
| 139 | `armageddon` | `...2 Petrusbrevet 3:12` | `Harmageddonkriget (Uppenbarelseboken 16:14, 16; Jesaja 13:9; 2 Petrus 3:12)` |
| 140 | `millennium` | `Guds kungarike inleder sitt 1000-åriga styre...` | `Guds rike inleder sitt 1 000-åriga styre (Uppenbarelseboken 5:9, 10; 20:4, 6)` |
| 157 | `430years_c` | `...Galaterbrevet 3:17` | `430 år: 2 Moseboken 12:41, Galaterna 3:17` |
| 179 | `tribulation` | `...(Mark 13:19; Dan 12:1; Matt 24:21, 22)` | `Den stora vedermödan (Markus 13:19; Daniel 12:1; Matteus 24:21, 22)` |
| 236 | `Zerubbabel` | `Serubbabel (Luk 3:27)` | `Serubbabel (Lukas 3:27)` |
| 355 | `Cush_fn` | `...2 Konungaboken 19:9` | `7) Etioper [kushiter]: 2 Kungaboken 19:9` |

*(Note on `L68–69`: `Nya världens översättning av Den heliga skrift` is preserved for the historical 1960/2013 English releases.)*

---

## 5. Grammar, Capitalization, Typography & Unicode Cleanup

- **Unicode & encoding:** Both `text` and `gemini` have **0** ZWSP (`\u200b`, `\ufeff`), **0** ZWNJ/ZWJ, **0** NFD decomposed sequences, **0** consecutive duplicated tokens, and **0** cross-script homoglyphs. `gemini` consistently uses Swedish right quotation marks `”...”` and en-dashes `–` in date ranges.

| Line | Key | `gemini` | Proposed Fix | Issue |
|---:|---|---|---|---|
| 14 | `temple1` | `Nisan 1513 f.v.t. till ziv 1034 f.v.t.` | `Nisan 1513 f.v.t. till siv 1034 f.v.t.` | Verified `1 Kungaboken 6:1` on `jw.org/sv`: month is **`siv`** (not `ziv`) |
| 29 | `7times2` | `...2520 år...` | `...2 520 år...` | Swedish thousands spacing (matching `L3` `6 000`, `L180` `125 000`) |
| 140 | `millennium` | `...1000-åriga...` | `...1 000-åriga...` | Swedish thousands spacing |
| 142 | `world_population` | `...2000 åren` | `...2 000 åren` | Swedish thousands spacing |
| 149 | `Dionysius_Exiguus` | `Dionysius Exiguus, uppfinnare av Anno Domini` | `Dionysius Exiguus, upphovsman till Anno Domini` | `uppfinnare` ("inventor of a machine") → **`upphovsman till`** |
| 159 | `xia-dynasty2` | `Ca 2070 – ca 1600 f.v.t.; eran...` | `ca 2070 – ca 1600 f.v.t.; eran...` | Lowercase `ca` matching `L120–121` |
| 173 | `francia` | `Ca 481/509–843, merovingerna...` | `ca 481/509–843, merovingerna...` | Lowercase `ca` |
| 356, 435, 439 | `Edom_fn`, `Babylon`, `Angloamerica` | `20:14-17` / `36-38` / `41-43` | `20:14–17` / `36–38` / `41–43` | En-dash `–` in verse ranges matching `L86`, `L94`, `L132–141` |
| 509 | `southern-song_c` | `Södra Songdynastin` | `Södra Song` | Consistency with `L510 Norra Song`, `L511 Västra Xia`, `L516–519` |
| 535 | `tran_dynasty_c` | `Trândynastin` | `Trần-dynastin` | Restores Vietnamese grave accent (`ầ`) stripped by `gemini` (`claude`) |
| 537 | `revival_le_dynasty_c` | `Trịnh-herrarna och Nguyễnherrarna` | `Trịnh-herrarna och Nguyễn-herrarna` | Missing hyphen on `Nguyễnherrarna` inconsistent with `Trịnh-herrarna` (`claude`) |

---

## 6. Questions Before Applying Changes

1. **SV-1 — Populate `text` from `gemini` + 75 verified overrides (418 row updates)?** Confirm replacing the untranslated/stale English in `text` using `gemini` (`col[11]`) as the base plus all **75** overrides documented in Sections 1–5 (while keeping `L2`, `L19`, `L50`, and `L471–L496` untouched).
2. **SV-2 — Era markers (`f.v.t.` / `v.t.` vs `f.Kr.` / `e.Kr.`):** Standardize all **18** secular `f.Kr.`/`e.Kr.` rows in `gemini` (classical philosophers, Mesopotamian steles, early Chinese dynasties, `L85`, `L88`) and `L5–6` (`F.v.t.`/`V.t.`) to uniform lowercase JW Swedish **`f.v.t.` / `v.t.`**?
3. **SV-3 — JW Swedish NWT edition (2017 *Studiebibeln* vs 2003):** Standardize all Bible book names and key terms to the current 2017 *Studiebibeln* on `jw.org/sv` (**`1 Kungaboken`**, **`Matteus`**, **`Lukas`**, **`1 Korinthierna`**, **`Galaterna`**, **`1 Thessalonikerna`**, **`2 Timoteus`**, **`2 Petrus`**, **`Guds rike`**, **`avslutningen på världsordningen`**, **`Bibelforskarna`**), or keep the 2003 forms (`Matteusevangeliet`, `-brevet`, `Guds kungarike`, `tingens ordning`)?
4. **SV-4 — Compact / style choices:**
   - **Canaanite tribes (`L319–327`):** Use indefinite singular **`Jebusé`, `Amoré`, `Girgasé`, `Hivé`, `Arké`, `Siné`, `Arvadé`, `Semaré`, `Hamaté`** (matching English singular) or plural definite **`-éerna`** (matching *1 Moseboken 10:16–18*)?
   - **Minor labels (`L56`, `L135`):** Translate `King James Bible 1611` → **`King James-bibeln 1611`** and expand `QfR 26/2, 25/11` → **`Frågor från läsekretsen 26/2, 25/11`** (or keep compact `QfR`)?
