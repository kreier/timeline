# Audit & Proposed Fixes for `db/dictionary_ha.csv` (Branch `6.12`)

## Applied Status (2026-12-07, branch 6.12)

All approved fixes have been applied to column `text` (`row[1]`) of [dictionary_ha.csv](../dictionary_ha.csv) (**509 active rows updated**; `L2 version`, `L19 age_kings`, `L50 became_king`, `L126 tang-dynasty2`, the 26 `checked=True` rows `L471–L496`, and all 33 `deprecated` rows preserved unchanged):
- **HA-1 (Base + Audited Overrides):** Populated all 509 untranslated/stale English rows from `claude` (`row[12]`) with all audited critical, MT, JW Hausa NWT, hooked-letter (`ɓ, ɗ, ƙ`), and typographic (`“...”`) overrides applied (including restoring `L135 peace_security` `, QfR 26/2, 25/11`, fixing `L12 Deluge`, `L29 7times2`, `L176 black_death`, `L180 timeline_created`, `L448 daniel2_4`, `L450 daniel2_6` -> `Iskandar Mai Girma`, `L509–L510` Song dynasties, `L511 western-xia_c`, and `L208 Barak` -> `Barak, Debora, Ya’el`).
- **HA-2 (Era Markers):** Standardized all 77 era rows (including `L5 BCE` and `L6 CE`) to JW Hausa **`K.H.Y.` / `B.H.Y.`** (replacing `K.Z.`, `KZ`, `Z.M.`, and `AZ`).
- **HA-3 (Circa & Verse/Reference Markers):** Compacted all 29 circa rows from `kimanin` to **`k.`** (e.g., `k. 563–k. 483 K.H.Y.`), preserving `(a. 5)` verse markers (`L86`, `L88`, `L92`) and `(w20 Mayu)` (`L95`).
- **HA-4 (Hebrew Scriptures Footnotes & Proper Names):** Applied **`1 Labarbaru`** (`L354`, `L366`), **`Littafin Ƙidaya`** (`L356`, `L359`), **`Maimaitawar Shari’a`** (`L357`), **`Joshuwa`** (`L350`, `L358`, `L364`, `L369`), **`Ezekiyel`** (`L353`, `L433`), **`Isma’il`** (`L83`, `L262`), and **`Yunana`** (`L406`).
- **Integrity Verification:** Confirmed 573 lines (1 header + 572 rows), 15 columns per row, LF (`\n`) line endings, 0 edits to deprecated rows or columns `c != 1`, 3/3 Sumerian cuneiform parity (`L117`, `L151`, `L152`), `Barak` (`L208`) preserving all three names, zero unintended blank active rows, and zero ZWSP (`\u200b`).

## Summary of Findings

Out of **539 active translatable rows** in [dictionary_ha.csv](../dictionary_ha.csv) (572 data rows total; 33 `deprecated`), only **26 rows** (`L471–L496`, all pure numeric date spans) are marked `checked=True`. In the `text` column:
- **1** active row (`L50 became_king`: `ya zama sarki yana da shekara`) is translated into Hausa.
- **3** active `checked=False` rows contain only numerals/layout spaces (`L2 version`: `6.12`, `L19 age_kings`: `' '` paired intentionally with `L50`, and `L126 tang-dynasty2`: `618-690, 705-907`).
- **26** active `checked=True` rows (`L471–L496`) are pure numeric date spans.
- **509 active rows** in `text` are **untranslated raw English** (`455` matching current `english` + `54` outdated `english` cells predating the `6.12` reference sync, such as `Schammah`, `Jeoahaz`, `Schallum`, `Habakuk`, `400 year infliction`, `pyramids build`, and `BC`/`BCE`/`CE`/`AD`).

### Base Column Assessment (`claude` vs. `gemini` vs. `google` / `deepl`)

All non-empty machine/LLM candidate columns were audited across all 539 active rows (`claude`: 511 non-empty, `gemini`: 511, `deepl`: 169, `google`: 161, `chatgpt`: 20):
- **Recommended Base Column: `claude` (`row[12]`)** — It is substantially cleaner than `gemini`, `google`, and `deepl`:
  - Zero cross-script character corruption (whereas `gemini` embeds Arabic letters in `L205 Othniel` `Othniyَل` and `google` turns Sumerian cuneiform into emojis on `L117`, `L151`, `L152`).
  - Zero duplicate translations across distinct English keys (whereas `gemini` duplicates `Daular Tang` on `L128` and `L524`).
  - Consistent Hausa hooked letters (`ɓ, ɗ, ƙ`) across most rows, accurate voice on `69weeks`/`cornelius`/`jesus_service`, clean Hausa verse markers `(a. 5)` (`a.` = *aya*), and zero raw English `BC`/`CE`/`AD`/`B.C.E.`/`C.E.` era strings (whereas `gemini` mixes **17** era marker variants including `BC`, `CE`, `AD`, `B.C.E.`, `C.E.`, bogus `HU`, and Islamic `Annabi Isa`, plus factual hallucinations such as `58 HU` for `29 C.E.` on `L15`, `Guguwa` "storm" for `Exile` on `L28`, `Ishaku` "Isaac" for `Ishmael` on `L83`, and `Buzawa` for `Jebusite` on `L319`).
- **However, `claude` cannot be copied blindly:** It still requires **targeted overrides** before/when populating `text` — specifically for 1 dropped citation, 6 severe MT blunders (`Deluge`, `7times2`, `black_death`, `timeline_created`, `daniel2_6`, `southern-song_c`/`northern-song_c`), 1 hallucinated title (`Sarki Cyrus`), unidiomatic JW Hausa NWT terms (`Matiyu`, `Ru’ya ta Yohanna`, `Luka`, `Ayyukan Manzanni`, `Ezekiyel`, `Fassarar Sabuwar Duniya`, `Taro mai girma`, `Mulkin Duniya na Biritaniya da Amirka`), era marker unification (`K.Z.`/`KZ`/`Z.M.`/`AZ` → JW Hausa standard), and minor hooked-letter/typography fixes.

| Issue Category | Affected Active Rows | Examples |
|---|---:|---|
| **Critical: untranslated `text`, stale `english`, dropped text, cuneiform & severe `claude` factual traps** | 509 in `text` (incl. 54 stale EN; 9 critical `claude` overrides) | `text` has **509** untranslated English rows; `claude` overrides needed on `peace_security` (L135: dropped `, QfR 26/2, 25/11`), `daniel2_6` (L450: `Alexander Mahalicci` = "Creator"), `daniel2_4` (L448: hallucinated `Sarki`), `Deluge` (L12: `Ruwan Sama` = "rain"), `7times2` (L29: `Sau 7` = "7×"), `southern-song_c`/`northern-song_c` (L509–510: `Waƙar` = "song/music"), `black_death` (L176: `Mutuwar Baƙar fata`), `timeline_created` (L180: `lokaci-lokaci`); cuneiform (`L117`, `L151`, `L152`) intact in `claude`/`gemini` (broken in `google`) |
| **Severe MT phrasing & JW theological mismatches in `claude` base** | 12 | `new_world_translation1`/`2` (L68–69: ungrammatical `Fassarar Duniya Sabo`), `erasmus` (L53: double `na`), `great_crowd` (L141: `Jama'a mai yawa` → `Taro mai girma`), `Teotihuacan` (L148: `duwatsu-duwatsu`), `daniel2_iron_c` (L165: `Ƙafafun ƙarfe`), `Angloamerica2`/`king_south2`/`daniel2_11` (L90, L132, L455), `time_of_end` (L96), `oxyrhynchus` (L504), `wulfila` (L534), `gog_of_magog` (L136) |
| **Untranslated entries, footnotes (`*_fn`) & proper-name alignment** | 18 | `western-xia_c` (L511: `Western Xia` → `Xia ta Yamma`); `vandals`/`vandals_c` (L172/L539); `Asshur_fn`/`Ezekiel` (L353, L433: Islamic `Hizqiyel` → `Ezekiyel`); `Canaan_fn`/`Ammon_fn`/`Jebusite_fn`/`Hivite_fn` (L350, L358, L364, L369: `Yoshuwa` vs `Joshuwa`, `Gibeyona`); `Edom_fn`/`Moab_fn`/`Midian_fn`/`Casluh_fn`/`Lud_fn` (L354, L356–357, L359, L366); `Jonah` (L406); `affliction`/`Ishmael` (L83, L262) |
| **Era markers, circa (`kimanin`), verse markers & JW NWT book names** | ~95 | `claude` mixes 4 era markers across 77 rows (`K.Z.` 38×, `KZ` 13×, `Z.M.` 18×, `AZ` 11×) vs. JW Hausa `K.H.Y.`/`B.H.Y.` or `K.Z.`/`A.Z.`; `kimanin` (29 rows) vs. compact `k.`; `(a. 5)` verse markers on L86/L88/L92; NWT book names `Matta` → **`Matiyu`**, `Wahayin Yohanna`/`Wahayi` → **`Ru’ya ta Yohanna`**, `Lukas` → **`Luka`**, `Ayukan` → **`Ayyukan`**, `Far.` → **`Farawa`** |
| **Grammar, Hausa hooked letters (`ɓ, ɗ, ƙ`), & typography** | 14 | Missing hooked letters on L3 (`Dan Adam` → `Ɗan Adam`), L90 (`Karfin` → `Ƙarfin`), L454 (`Yakin` → `Yaƙin`), L500 (`Hudu` → `Huɗu`), L507 (`kasar` → `ƙasar`); missing `y` in `Ayukan` (L80, L83); stray space in L104 `( 'yar fari)`; straight quotes `"..."` vs. `“...”` (L58, L65, L68–69, L74, L135); `age_kings` (L19 `' '`) & `became_king` (L50) confirmed valid |

---

## 1. Critical Factual, Dropped-Content, Cuneiform & `claude`-Base Bugs

### A. Status of `text` & Cuneiform Parity
- **509 active rows** in `text` are still untranslated English (455 matching current `english`, 54 outdated pre-sync `english` such as `Schammah` L282, `Jeoahaz` L400, `Jeoahaz and Jehoash` L401, `Schallum` L420, `Habakuk` L431, `400 year infliction` L83/L101, `pyramids build` L148, and old `BC`/`BCE`/`CE`/`AD` markers).
- **Cuneiform signs (`L117 gilgamesh`, `L151 ur3`, `L152 hammurabi`)**: Both `claude` and `gemini` preserve all Sumerian cuneiform signs byte-for-byte (`𒇽𒆥𒄄𒀀𒀝𒂵`, `𒋀𒀕𒆠`, `𒄩𒄠𒈬𒊏𒁉`). *(Do not use `google`, which corrupted them into emojis `💇💆`, `💋💀💆`, `💄𒄠𒈬💊`.)*
- **Non-Latin script check**: `text` and `claude` contain zero unexpected scripts (`ZW=0`, `NFD=0`, `DUP_TOK=0`). `gemini` contains Arabic characters on `L205 Othniel` (`Othniyَل`).

### B. Critical Overrides Required on Top of the `claude` Base

| Line | Key | English | `claude` Base | Proposed Override for `text` | Issue |
|---:|---|---|---|---|---|
| 12 | `Deluge` | Deluge | `Ruwan Sama` | `Ambaliyar Ruwa` | `Ruwan Sama` means ordinary "rain"; `jw.org/ha` uses **`Ambaliyar Ruwa`** (matches `gemini`/`google`/`deepl`) |
| 29 | `7times2` | 7 times – 2520 years to the Messianic Kingdom 1914 C.E. (Daniel 4:23) | `Sau 7 – shekaru 2520 zuwa Mulkin Almasihu 1914 Z.M. (Daniyel 4:23)` | `Lokatai 7 – shekaru 2520 zuwa Mulkin Almasihu 1914 B.H.Y. (Daniyel 4:23)` *(or `A.Z.`, see Q2)* | `Sau 7` means "7×" (multiplication); `jw.org/ha` Daniel 4 uses **`lokatai guda bakwai`** |
| 135 | `peace_security` | “Peace and security!” (1 Thessalonians 5:3, this is one possibility, QfR 26/2, 25/11) | `"Salama da tsaro!" (1 Tasalonikawa 5:3, wannan wata yuwuwar ce)` | `“Salama da tsaro!” (1 Tasalonikawa 5:3, wannan wata yuwuwa ce, QfR 26/2, 25/11)` | **Dropped `, QfR 26/2, 25/11`** (citation & numbers omitted by `claude`) |
| 176 | `black_death` | Black Death 1346-1353 | `Mutuwar Baƙar fata 1346-1353` | `Annobar Baƙar Mutuwa 1346-1353` *(or `Babban Annoba 1346-1353`)* | `Mutuwar Baƙar fata` literally means **"Death of a Black woman/person"**! |
| 180 | `timeline_created` | This timeline was created in 2023, the hottest year in human history and the last 125,000 years | `An ƙirƙiro wannan lokaci-lokaci a shekarar 2023, shekara mafi zafi a tarihin ɗan Adam da kuma a cikin shekaru 125,000 da suka wuce` | `An ƙirƙiri wannan jadawalin lokaci a shekarar 2023, shekara mafi zafi a tarihin ɗan Adam a cikin shekaru 125,000 da suka wuce` | `lokaci-lokaci` means **"occasionally / from time to time"** instead of "timeline" (`jadawalin lokaci`) |
| 448 | `daniel2_4` | Cyrus decrees return | `Sarki Cyrus ya ba da umurnin dawowar` | `Sirus ya ba da umarnin komawar` | **Hallucinated `Sarki` ("King")** not in English; align `Sirus` with L85 (`dawowar`/`komawar` both work with L449) |
| 450 | `daniel2_6` | Alexander the Great | `Alexander Mahalicci` | `Alexander Mai Girma` *(or `Iskandar Mai Girma` matching L84)* | **`Mahalicci` means "the Creator"!** ("Alexander the Creator" instead of "the Great") |
| 509 | `southern-song_c` | Southern Song | `Waƙar Song ta Kudu` | `Song ta Kudu` *(or `Daular Song ta Kudu`)* | **`Waƙar` means "song / music"** (classic MT homonym trap) |
| 510 | `northern-song_c` | Northern Song | `Waƙar Song ta Arewa` | `Song ta Arewa` *(or `Daular Song ta Arewa`)* | Same **`Waƙar` ("song/music")** homonym trap as L509 |

*(Note: Why `gemini` was rejected as base despite 511 non-empty rows — `gemini` fails on L15 `69weeks` [`58 HU` instead of `29`, `bazara` "hot season" instead of `kaka` "autumn"], L28 `exile2` [`Guguwa` "storm"], L57 `69weeks3` [`Isa` instead of `Yesu`], L80 `moses_escape` [`ya ɓata` "got lost"], L83 `affliction` [`Ishaku` "Isaac" instead of `Ishmael`], L100 `babel` [`Haskiyar Babila` typo], L205 `Othniel` [`Othniyَل` Arabic script], L319 `Jebusite` [`Buzawa`], L414 `Josiah` [`Sosiya`], and L128/L524 duplicate `Daular Tang`.)*

---

## 2. Severe Machine-Translation Blunders & JW Theological Mismatches (in `claude` Base)

| Line | Key | English | `claude` Base | Proposed Override for `text` | Issue |
|---:|---|---|---|---|---|
| 51 | `vulgate` | Vulgate completed by Jerome (Latin translation of the Bible) c. 405 C.E. | `An kammala Vulgate ta Girom (fassarar Littafi Mai Tsarki zuwa Latanci) kimanin 405 Z.M.` | `An kammala Vulgate ta Jerome (fassarar Littafi Mai Tsarki zuwa Latanci) kimanin 405 B.H.Y.` | Over-phonetic `Girom` → standard `Jerome` (consistent with `gemini`/`google`/`deepl`) |
| 53 | `erasmus` | Greek text of Christian Greek Scriptures published by Desiderius Erasmus of Rotterdam 1516 | `An buga rubutun Girkanci na Nassosi na Kiristanci na Girkanci ta Desiderius Erasmus na Rotterdam 1516` | `Desiderius Erasmus na Rotterdam ya wallafa rubutun Girkanci na Nassosin Girkanci na Kirista a 1516` | Redundant double `na` (`Nassosi na Kiristanci na Girkanci`); `jw.org/ha` uses **`Nassosin Girkanci na Kirista`** |
| 68 | `new_world_translation1` | “New World Translation of the Holy Scriptures” released in Manchester, England on June 18, 1960, reintroduces the name Jehovah in many parts of the Bible | `An sake fitar da "Fassarar Duniya Sabo ta Nassosi Masu Tsarki" a Manchester, Ingila a ranar Yuni 18, 1960, wanda ya sake gabatar da sunan Jehobah a sassa da yawa na Littafi Mai Tsarki` | `An fitar da “Fassarar Sabuwar Duniya ta Nassosi Masu Tsarki” a Manchester, Ingila a ranar 18 ga Yuni, 1960, wadda ta sake maido da sunan Jehobah a sassa da yawa na Littafi Mai Tsarki` | `An sake fitar da` = "re-released" (wrong); **`Duniya Sabo`** is ungrammatical Hausa word order for **`Sabuwar Duniya`** (verified on `jw.org/ha`) |
| 69 | `new_world_translation2` | Revised “New World Translation of the Holy Scriptures” released at annual meeting 2013, optimized to be used digitally and online | `An sake bitar "Fassarar Duniya Sabo ta Nassosi Masu Tsarki" a taron shekara-shekara na 2013, an inganta ta don amfani ta dijital da ta kan layi` | `An fitar da sabon juyin “Fassarar Sabuwar Duniya ta Nassosi Masu Tsarki” a taron shekara-shekara na 2013, da aka inganta don amfani a na’ura da kan layi` | Same ungrammatical **`Duniya Sabo`** → **`Sabuwar Duniya`** + omitted "released" |
| 90 | `king_south2` | British Empire 1870, Anglo-American World Power since 1914 | `Daular Biritaniya 1870, Karfin Duniya na Anglo-Amirka tun 1914` | `Daular Biritaniya 1870, Mulkin Duniya na Biritaniya da Amirka tun 1914` *(or `Ƙarfin Duniya na Anglo-Amirka`)* | `jw.org/ha` uses **`Mulkin Duniya na Biritaniya da Amirka`**; `Karfin` also lacks hooked `Ƙ` |
| 96 | `time_of_end` | Presence of Christ, Conclusion of the system of things (Matthew 24:3), the last days (2 Timothy 3:1) | `Kasancewar Almasihu, Ƙarshen tsarin mulkin duniya (Matta 24:3), ƙarshen kwanaki (2 Timoti 3:1)` | `Kasancewar Kristi, Ƙarshen zamani (Matiyu 24:3), kwanaki na ƙarshe (2 Timoti 3:1)` | `tsarin mulkin duniya` = "world political system" rather than "system of things" (`zamani` / `tsarin abubuwa`); `Matta` → `Matiyu` |
| 132 | `Angloamerica2` | The Anglo-American World Power is symbolized by the feet of iron mixed with clay in the prophecy in Daniel 2:33, 41-43 | `Daular Anglo-Amurka an wakilta ta da ƙafafun ƙarfe da ke cakuɗe da yumɓu a cikin annabcin da ke Daniyel 2:33, 41-43` | `An kwatanta Mulkin Duniya na Biritaniya da Amirka da ƙafafun ƙarfe cakuɗe da yumɓu a annabcin Daniyel 2:33, 41-43` *(or `Mulkin Duniya na Anglo-Amirka`)* | `Daular` = "Empire" rather than "World Power"; `jw.org/ha` uses **`Mulkin Duniya na Biritaniya da Amirka`** |
| 136 | `gog_of_magog` | Attack of Gog of Magog (Ezekiel 38:1, 2, 9-12, 18-23) | `Hari na Gog na Magog (Ezekiyel 38:1, 2, 9-12, 18-23)` | `Harin Gog na Magog (Ezekiyel 38:1, 2, 9-12, 18-23)` | Idiomatic genitive `Harin Gog` (verified on `jw.org/ha`: `Gog na Magog` / `Gog na ƙasar Magog`) |
| 141 | `great_crowd` | A great crowd survives Armageddon (Revelation 7:9, 14; Psalm 37:9-11) | `Jama'a mai yawa sun tsira daga Armageddon (Wahayin Yohanna 7:9, 14; Zabura 37:9-11)` | `Taro mai girma sun tsira daga Armagedon (Ru’ya ta Yohanna 7:9, 14; Zabura 37:9-11)` | `jw.org/ha` Revelation 7:9 uses **`taro mai girma`** and **`Ru’ya ta Yohanna`** (also `Armagedon` without `dd`) |
| 148 | `Teotihuacan` | Largest city in the Americas, pyramids built c. 200 C.E. | `Birni mafi girma a Amurka, an gina duwatsu-duwatsu kimanin 200 AZ` | `Birni mafi girma a Amurka, an gina dalar duwatsu kimanin 200 B.H.Y.` *(or `pyramids`)* | `duwatsu-duwatsu` means "rocks/stones" rather than pyramids (`dalar duwatsu` / `pyramids`) |
| 165 | `daniel2_iron_c` | Iron legs from Daniel 2 | `Ƙafafun ƙarfe daga Daniyel 2` | `Ƙafafun ƙarfe daga Daniyel 2` *(or `Kwaurin ƙarfe` to distinguish from L132 feet)* | In Hausa `ƙafafu` covers both "legs" and "feet"; clarify if a distinct term (`kwauri`/`ƙafafu`) is preferred from L132 `ƙafafun ƙarfe` |
| 455 | `daniel2_11` | Anglo-American World Power | `Ikon Duniya na Anglo-Amurka` | `Mulkin Duniya na Biritaniya da Amirka` *(or `Mulkin Duniya na Anglo-Amirka`)* | Align with `jw.org/ha` **`Mulkin Duniya na Biritaniya da Amirka`** (and L90, L132) |
| 504 | `oxyrhynchus` | Oxyrhynchus Papyri | `Takardu na Oxyrhynchus` | `Takardun Papyrus na Oxyrhynchus` | Dropped `Papyrus` (compare L505 `Papyrus P52`) |
| 534 | `wulfila` | Wulfila Bible | `Baibul na Wulfila` | `Littafi Mai Tsarki na Wulfila` | Inconsistent loan `Baibul` vs. `Littafi Mai Tsarki` used in L52–L56 (`gemini` uses `Littafi Mai Tsarki na Wulfila`) |

---

## 3. Untranslated Entries, Footnotes (`*_fn`) & Proper Names

### A. Standalone & Historical Names in `claude`
- **`L511 western-xia_c`**: `claude` left raw English `Western Xia` → translate as **`Xia ta Yamma`** (matching `claude`'s `L516 Zhou ta Yamma`, `L517 Zhou ta Gabas`, `L518 Han ta Yamma`, `L519 Han ta Gabas`).
- **`L172 vandals` vs. `L539 vandals_c`**: `claude` uses English `Vandals da Alans` on L172 but Hausa plural **`Vandiyawa`** on L539. Recommend aligning L172 to `Masarautar Vandiyawa da Alaniyawa` (or `Masarautar Vandals da Alans` if English tribal names are kept).
- **`L127 wu-zhou`, `L128 tang-dynasty1_c`, `L150 Umayyad_c`**: Kept concise (`690-705 Wu Zhou`, `Tang`, `Umayyad` — `google` uses `Umayyawa` on L150). Intentional compact box labels; keep or use `Umayyawa` for L150.
- **`L84 Alexander` vs. `L450 daniel2_6`**: `claude` uses `Iskandar Mai Girma` on L84 but `Alexander ...` on L450. Recommend standardizing both (either **`Alexander Mai Girma`** or **`Iskandar Mai Girma`**).
- **`L83 affliction` / `L262 Ishmael`**: `claude` uses `Ishama'ila` (L83) vs. `Ismaila` (L262); `jw.org/ha` uses **`Isma’il`** / **`Isma’ilu`**. Recommend standardizing to **`Isma’il`** (or `Isma’ilu`).
- **`L208 Barak`**: `claude` preserves all three names (`Barak, Deborah, Yayel`), though `jw.org/ha` uses **`Debora`** (without `-h`) and **`Jael`** / **`Ya’el`** → **`Barak, Debora, Ya’el`** (or `Jael`).

### B. Footnotes Cluster (`L349–L369`) & Prophets (`L425–L434`)
`claude` correctly translates all `-ite` demonyms (`Kan'aniyawa`, `Aramiyawa`, `Elamiyawa`, `Assuriyawa`, `Filistiyawa`, `Habashawa [Kushiyawa]`, `Edomiyawa`, `Mowabiyawa`, `Ammoniyawa`, `Madayanawa`, `Amalekiyawa`, `Temaniyawa`, `Sidoniyawa`, `Hittiyawa`, `Yebusiyawa`, `Ludiyawa`, `Ishmaeliyawa`, `Amoriyawa`, `Hiwiyawa`) and keeps clean verse spacing (no `13: 3` errors). The following proper-name / Bible-book alignments are needed:

| Line | Key | English | `claude` Base | Proposed Fix | Reason |
|---:|---|---|---|---|---|
| 350 | `Canaan_fn` | 2) Canaanites: Joshua 13:3 | `2) Kan'aniyawa: Yoshuwa 13:3` | `2) Kan'aniyawa: Joshuwa 13:3` | Align `Yoshuwa` → **`Joshuwa`** (`jw.org/ha` uses `Joshuwa`, matching L228 `joshua2`) |
| 353 | `Asshur_fn` | 5) Assyrians: Ezekiel 27:23 | `5) Assuriyawa: Hizqiyel 27:23` | `5) Assuriyawa: Ezekiyel 27:23` | Islamic `Hizqiyel` → JW Hausa **`Ezekiyel`** (matching L45, L136) |
| 354 | `Casluh_fn` | 6) Philistines: 1 Chronicles 1:12 | `6) Filistiyawa: 1 Tarihi 1:12` | `6) Filistiyawa: 1 Labarbaru 1:12` *(or keep `1 Tarihi` — see Q3)* | `jw.org/ha` uses both **`1 Labarbaru`** and **`1 Tarihi`** |
| 356 | `Edom_fn` | 8) Edomites: Numbers 20:14-17 | `8) Edomiyawa: Lissafi 20:14-17` | `8) Edomiyawa: Littafin Ƙidaya 20:14-17` *(or `Lissafi` — see Q3)* | `jw.org/ha` uses **`Littafin Ƙidaya`** and **`Lissafi`** |
| 357 | `Moab_fn` | 9) Moabites: Deuteronomy 23:3, 4 | `9) Mowabiyawa: Kubawar Shari'a 23:3, 4` | `9) Mowabiyawa: Maimaitawar Shari’a 23:3, 4` *(or `Kubawar Shari’a` — see Q3)* | `jw.org/ha` uses **`Maimaitawar Shari’a`** and **`Kubawar Shari’a`** |
| 358 | `Ammon_fn` | 10) Ammonites: Joshua 12:2 | `10) Ammoniyawa: Yoshuwa 12:2` | `10) Ammoniyawa: Joshuwa 12:2` | Align `Yoshuwa` → **`Joshuwa`** |
| 359 | `Midian_fn` | 11) Midianites: Numbers 31:2, 3 | `11) Madayanawa: Lissafi 31:2, 3` | `11) Madayanawa: Littafin Ƙidaya 31:2, 3` *(or `Lissafi` — see Q3)* | Same as L356 |
| 364 | `Jebusite_fn` | 16) Jebusites: Joshua 15:63 | `16) Yebusiyawa: Yoshuwa 15:63` | `16) Yebusiyawa: Joshuwa 15:63` | Align `Yoshuwa` → **`Joshuwa`** |
| 366 | `Lud_fn` | 17) Lydians: 1 Chronicles 1:17 | `17) Ludiyawa: 1 Tarihi 1:17` | `17) Ludiyawa: 1 Labarbaru 1:17` *(or `1 Tarihi` — see Q3)* | Same as L354 |
| 369 | `Hivite_fn` | 20) Hivites [Gibeon]: Joshua 9:3, 7 | `20) Hiwiyawa [Gibeyona]: Yoshuwa 9:3, 7` | `20) Hiwiyawa [Gibeon]: Joshuwa 9:3, 7` | `Gibeyona` → `Gibeon` (or `Gibiyon`); `Yoshuwa` → `Joshuwa` |
| 406 | `Jonah` | Jonah | `Yunusa` | `Yunana` *(or keep `Yunusa`)* | `jw.org/ha` uses both **`Yunana`** (primary) and `Yunusa` |
| 433 | `Ezekiel` | Ezekiel | `Hizqiyel` | `Ezekiyel` | Islamic `Hizqiyel` → JW Hausa **`Ezekiyel`** (matching L45, L136) |

---

## 4. Era Markers, Circa (`kimanin`), Verse Markers & JW Hausa NWT Consistency

### A. Era Markers (`K.H.Y.` / `B.H.Y.` vs. `K.Z.` / `A.Z.`)
Currently, `claude` mixes **4 inconsistent era abbreviations** across 77 active rows (80 occurrences total):
- **`K.Z.`** (38 occurrences across 35 rows: L4–5, L13–14, L20–21, L26–27, L42–47, L75–76, L78, L80–81, L83, L85, L88, L105, L114–116, L158, L161–162, L457–461, L466–467)
- **`KZ`** without periods (13 rows: L106–107, L109–111, L113, L120–123, L129–130, L159)
- **`Z.M.`** (*Zamaninmu*, 18 rows: L6, L15, L25, L29, L35–41, L48–49, L51, L57, L59, L73–74)
- **`AZ`** without periods (*A Zamaninmu*, 11 rows: L108, L112, L123–125, L148, L462–463, L468–470)

Verification on `jw.org/ha` shows two official JW Hausa conventions in use:
1. **`K.H.Y.` / `B.H.Y.`** (*Kafin Haihuwar Yesu* / *Bayan Haihuwar Yesu*) — widely used in `jw.org/ha` chronological articles (e.g., `4026 K.H.Y.`, `607 K.H.Y.`, `29 B.H.Y.`, `33 B.H.Y.`).
2. **`K.Z.` / `A.Z.`** (*Kafin Zamaninmu* / *A Zamaninmu*) — closer to secular `B.C.E.` / `C.E.` ("Before Common Era" / "Common Era") and also attested on `jw.org/ha` (`1513 kafin zamaninmu`, `33 a zamaninmu`, `29 A.Z.`).
*(See **HA-2** in Questions Before Applying Changes to pick one pair for all 77 era rows, including `L5`/`L6` and `L457–L463`.)*

### B. Circa (`kimanin` vs. `k.`) & Verse Markers (`(a. 5)`)
- **Circa (`29` rows in `claude`)**: `claude` consistently uses `kimanin` across all 29 rows (`L35–41`, `L51`, `L75–78`, `L106`, `L108–112`, `L114–116`, `L120–121`, `L130`, `L148`, `L159`, `L166`, `L171`, `L173`). Note that on compact dual-circa strings (`L75 Buddha`: `kimanin 563-kimanin 483 K.Z.`, `L78 Confucius`, `L106`, `L108–112`, `L159`), `kimanin` repeated twice is long for timeline boxes — **recommend compact `k.`** (`k. 563–k. 483`, as used in `deepl`) or keeping `kimanin` if box width permits (see **HA-3**).
- **Verse markers (`L86`, `L88`, `L92`)**: `claude` already translates `(v5)`, `(v10)`, `(v11, 12)`, `(v28)`, `(v30b)`, etc. cleanly as **`(a. 5)`**, **`(a. 10)`**, **`(a. 11, 12)`**, **`(a. 28)`**, **`(a. 30b)`** (`a.` = *aya* "verse"). Keep this convention!

### C. Verified JW Hausa NWT Bible Book Names (`jw.org/ha`)
Direct verification on `jw.org/ha/karatu/littafi-mai-tsarki/nwt/litattafai/` (Christian Greek Scriptures in Hausa NWT) and `jw.org/ha` confirms:
- **`Matiyu`** (not `Matta`): update `claude` on **L96, L137, L138, L179**.
- **`Ru’ya ta Yohanna`** (not `Wahayi` / `Wahayin Yohanna`): update `claude` on **L74, L134, L139, L140, L141, L464**.
- **`Luka`** (not `Lukas`): update `claude` on **L49, L57** (matching L236).
- **`Ayyukan Manzanni`** (not `Ayukan Manzanni` missing `y`): update `claude` on **L80, L83** (matching L465).
- **`2 Timoti`**: `claude` already uses **`2 Timoti`** on **L41, L96** (verified on `jw.org/ha/karatu/littafi-mai-tsarki/nwt/litattafai/2-timoti/2/`).
- **`Farawa`** (not abbreviated `Far.`): expand `Far.` → **`Farawa`** on **L82, L162** (matching L363, L367).
- **`Ezekiyel`** (not `Hizqiyel`): update `claude` on **L353, L433** (matching L45, L136).

---

## 5. Grammar, Hooked Letters (`ɓ, ɗ, ƙ`), Capitalization & Typography

| Line | Key | `claude` Base | Proposed Fix | Issue |
|---:|---|---|---|---|
| 3 | `pdf_title` | `Shekaru 6,000 na Tarihin Dan Adam — Jadawali` | `Shekaru 6,000 na Tarihin Ɗan Adam — Jadawalin Lokaci` | Missing Hausa hooked **`Ɗ`** in `Ɗan Adam` (L4/L180 use `ɗan`); `Jadawalin Lokaci` ("Timeline") |
| 19, 50 | `age_kings`, `became_king` | `' '` / `'ya zama sarki yana da shekara'` | Keep `' '` (L19) and `'ya zama sarki yana da shekara'` (L50) | Intentional layout split: age numeral follows `shekara` directly (`ya zama sarki yana da shekara 25`) |
| 80, 83 | `moses_escape`, `affliction` | `Ayukan Manzanni` | `Ayyukan Manzanni` | Missing `y` in `Ayyukan` |
| 90 | `king_south2` | `Karfin Duniya na Anglo-Amirka` | `Mulkin Duniya na Biritaniya da Amirka` *(or `Ƙarfin ...`)* | Missing hooked **`Ƙ`** in `Ƙarfin` |
| 104 | `Moab` | `Mowab ( 'yar fari)` | `Mowab ('yar fari)` | Stray space after opening parenthesis `(` |
| 454 | `daniel2_10` | `A lokacin Yakin Duniya na Farko,` | `A lokacin Yaƙin Duniya na Farko,` | Missing hooked **`Ƙ`** in `Yaƙin` (L30 uses `Yaƙin`) |
| 500 | `Galba-Otho-Vitellius` | `Galba, Otho da Vitellius (Shekarar Sarakunan Hudu)` | `Galba, Otho da Vitellius (Shekarar Sarakuna Huɗu)` | Missing hooked **`ɗ`** in `Huɗu` |
| 507 | `ming-dynasty_c` | `Daular Ming a kasar Sin ta Masarautu` | `Daular Ming a ƙasar Sin ta Masarautu` | Missing hooked **`ƙ`** in `ƙasar` |
| 58, 65, 68–69, 74, 135 | *(quoted titles/verses)* | Straight `"..."` | Typographic `“...”` | Match `english` and `jw.org/ha` quotation style (note `L135` also restores `, QfR 26/2, 25/11`) |

---

## Questions Before Applying Changes

1. **HA-1 — Populate `text` from `claude` + audited overrides?** Approve populating all **509 untranslated English rows** in `text` using **`claude` (`row[12]`)** as the base, with all critical/MT/NWT/typography overrides in Sections 1–5 applied in one pass (while leaving `L2 version`, `L19 age_kings`, `L50 became_king`, `L126 tang-dynasty2`, and the 26 `checked=True` rows `L471–L496` untouched)?
2. **HA-2 — Era marker standard (`K.H.Y.` / `B.H.Y.` vs. `K.Z.` / `A.Z.`)?** Standardize all 77 era rows (including `L5`/`L6` and `L457–L463`, replacing `claude`'s mixed `K.Z.`/`KZ`/`Z.M.`/`AZ`) to **`K.H.Y.` / `B.H.Y.`** (*Kafin Haihuwar Yesu* / *Bayan Haihuwar Yesu*, widely used on `jw.org/ha`), or **`K.Z.` / `A.Z.`** (*Kafin Zamaninmu* / *A Zamaninmu*, literal equivalent of `B.C.E.` / `C.E.`)?
3. **HA-3 — Circa marker (`k.` vs. `kimanin`)?** Keep `claude`'s full word **`kimanin`** across all 29 circa rows, or shorten to compact **`k.`** (e.g., `k. 563–k. 483`) to prevent timeline box overflow on dual-circa entries (`L75`, `L78`, `L106`, `L108–112`, `L159`)?
4. **HA-4 — Older Hebrew Scriptures book names (`*_fn` footnotes L354–359, L366)?** Since Hausa NWT on `jw.org/ha` currently covers the Christian Greek Scriptures (`Matiyu`–`Ru’ya ta Yohanna`), `jw.org/ha` publications use both Hausa Bible traditions for the Hebrew Scriptures: prefer **`1 Labarbaru` / `Littafin Ƙidaya` / `Maimaitawar Shari’a`** or **`1 Tarihi` / `Lissafi` / `Kubawar Shari’a`** (and `Yunana` vs. `Yunusa` on `L406`)?
