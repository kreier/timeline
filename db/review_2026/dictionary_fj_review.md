# Audit & Proposed Fixes for `db/dictionary_fj.csv` (Branch `6.12`)

## Applied Status (2026-12-08, branch `6.12`)

- **Updated active rows:** **341** rows in [dictionary_fj.csv](../dictionary_fj.csv) (column `text` only; header, 33 `deprecated` rows, and all non-`text` columns preserved unchanged).
- **Confirmed conventions applied:**
  - **FJ-1:** Populated all **147 blank active rows** (`L134–L179`, `L291`, `L299–L300`, `L306–L379` incl. all 20 footnotes `L349–L369`, `L457–L463`, `L467`, `L525–L540`; `L19 age_kings` intentionally preserved blank), restored **`3/3` Sumerian cuneiform parity** (`L117 gilgamesh`, `L151 ur3`, `L152 hammurabi`), fixed `L208 Barak` (`Peraki, Tepora, Jaili`), and applied all Sections 1–5 fixes (`iKarua` → `iMatai` on `L30`/`L454`, GT blunders, JW Fijian NWT biblical names/books, and typography/grammar).
  - **FJ-2:** Standardized all era markers to modern JW Fijian NWT **`B.G.V.` / `G.V.`** and removed spurious era markers not present in English (`L30 ww1`, `L31 ww2`, `L77 mohammed`).
  - **FJ-3:** Kept **ASCII digits (`0–9`)** across all rows (including `L2 version` = `'6.12'` and `L505 p52` = `'Papyrus P52'`).
  - **FJ-4:** Standardized all 24 circa markers to **`r.`** (*rauta ni*), localized Daniel 11 verse markers to **`(tk. ...)`** (`L86`, `L88`, `L92`), kept `(w20 Me)` (`L95`) and `QfR 26/2, 25/11` (`L135`), standardized biblical names/books and Daniel 2 (`Peritania kei Merika`) to JW Fijian NWT while preserving international/classical names.
- **Verification:** Passed — 573 lines (1 header + 572 rows), 15 columns per row, LF line endings, 0 edits to header/deprecated/non-`text` columns, 3/3 cuneiform parity, zero accidental ZWSP/BOM/ZWJ/ZWNJ, ASCII digits only.

## Summary of Findings

Out of **539 active translatable rows** in [dictionary_fj.csv](../dictionary_fj.csv) (out of 572 data rows; 33 are `deprecated`, plus L19 `age_kings` is intentionally blank), **26** are marked `checked=True` (all pure year-range rows L471–L496). Across the remaining **513 unchecked active rows**, **351 active rows** require fixes or population: **147 blank active rows** (`' '`), **0/3 cuneiform parity** (`gilgamesh` missing sign `𒀀`, `ur3` & `hammurabi` blank), **13 critical factual/dropped-content/duplicate bugs** (including `Barak` dropping Deborah & Jael, `ww1` & `daniel2_10` mistranslated as World War II, and `wilderness` using CE-derived `S.K.K.` on a B.C.E. date), **31 severe Google Translate blunders**, **90 non-blank untranslated English/proper-name rows**, **53 era/circa/verse/NWT consistency rows**, and **17 grammar/capitalization/typography rows**.

*(Structural & Unicode checks: LF line endings, 15 columns on all 573 lines, zero ZWSP/ZWJ/ZWNJ/BOM, zero NFD decomposed characters, zero cross-script homoglyphs; 1 row L49 has a trailing space.)*

| Issue Category | Affected Active Rows | Examples |
|---|---:|---|
| **1. Critical factual, copy-paste, dropped-content & cuneiform bugs** | 13 *(+ 2 blank cuneiform in §3)* | `Barak` (L208): **dropped Tepora & Jaili**; `gilgamesh` (L117): **dropped cuneiform `𒀀`** (`ur3` L151 & `hammurabi` L152 blank = **0/3 parity**); `ww1` (L30) & `daniel2_10` (L454): **`iKarua` ("Second") instead of `iMatai` ("First")**; `wilderness` (L20): **`S.K.K.` on 1473 B.C.E.**; `event_1914` (L49), `jehovahs_witnesses` (L66), `new_world_translation1`/`2` (L68–L69): **dropped scripture refs/clauses**; `gilead_school` (L67): **duplicated clause + dropped Watchtower**; `Zerah` (L281): **duplicate of `Sarah` (`Sera`)**; `Shammah` (L282) & `Shallum` (L420): **German `Sch-` spelling** |
| **2. Severe Google Translate blunders** | 31 | `Basemath` (L278): **`Yavu · fika`** ("Foundation · math"); `Lamech` (L189): **`Lokiloki`** ("lame"); `Elon` (L214): **`Balavu`** ("long"); `Milcah3` (L272): **`Pailato`** ("Pilate"); `Angloamerica2` (L132): **`Na vosa vaka-Amerika`** ("The American language"); `Manetho` (L133): **`A hadaca`**; `southern-song_c`/`northern-song_c` (L509–L510): **`Sere ena Ceva/Vualiku`** ("Music/Song"); `lachish_reliefs` (L115): **`Lachish veivuke`** ("help/aid"); `69weeks` (L15): **active `papitaisotaka`**; `jesus_service` (L25): **`vakamatei Nisani`** ("Nisan executed"); `7times2` (L29): **`7 vaka`**; `daniel2_4` (L448): **`Sa lesu mai o Sairusi`** ("Cyrus returned"); `daniel2_8` (L452): **`Lawa vei Isireli`** ("Law to Israel"); `daniel2_12` (L456): truncated **`lako mai ki na`**; `codex_sinaiticus`/`vaticanus` (L71–L72): personal **`o`** ("Codex wrote") |
| **3. Blank active rows (147) & untranslated English / proper names (90)** | 237 | **147 blank rows** (`L134–L179`, `L291`, `L299–L300`, `L306–L379` incl. all 20 footnotes `L349–L369`, `L457–L463`, `L467`, `L525–L540`); **90 non-blank** rows with raw English (`King James Bible`, `British empire`, `Soviet Union`, `Gonghe Regency`, `Luke 3:27`) or unadapted biblical names (`Enosh`, `Shelah`, `Eber`, `Peleg`, `Ehud`, `Ibzan`, `Abdon`, `Dan`, `Naphtali`, `Asher`, `Jotham`, `Menahem`, `Hoshea`) |
| **4. Era / circa / verse markers & JW NWT consistency** | 53 *(+ cross-cutting fixes)* | **10+ inconsistent era markers**: `B.S.K.` / `S.K.` vs. `B.K.E.`, `B.K.K.`, `S.K.K.`, `B.S.K.E`, `B.K.`, `NI S.K.`, `CE`, `BCE`, `AD`; **24 rows** with raw English `c.` / `c`; **3 rows** (L86, L88, L92) with English `(v5)`, `(v11, 12)`, `(v28)`; archaic `Ai Vakatakila` (L464) / `Nai Vakatekivu` (L82) vs. JW NWT `Vakatakila` / `Vakatekivu` |
| **5. Grammar, capitalization, typography & Unicode** | 17 | `L511`, `L516–L519`: **`Ra kei Zhou`** ("West of Zhou") instead of `Zhou ena Ra`; `L500`: paucal `Nodratou`; `L446`: `vakarusa o Jerusalemi`; lowercase starts (`Veivula` L8, `ena` L58, `vakaraitaki` L61, `iotioti` L97, `tara` L100); straight quotes (L58, L65, L70); missing `mai` (L79); trailing space (L49) |
| **Total Unique Flagged Active Rows** | **351 / 539** | **147 blank rows + 204 flawed non-blank rows** |

---

## 1. Critical Factual, Copy-Paste, Dropped-Content & Cuneiform Bugs

| Line | Key | English | Current `text` | Proposed Fix | Issue |
|---:|---|---|---|---|---|
| 20 | `wilderness` | Israel in the wilderness 1513 to 1473 B.C.E. – 40 years | `Isireli ena lekutu 1513 ki na 1473 S.K.K. – 40 na yabaki` | `Isireli ena lekutu 1513 ki na 1473 B.S.K. – 40 na yabaki` | **Bogus CE-derived `S.K.K.` on a B.C.E. date** (and see Q2 on `B.S.K.` vs. `B.G.V.`) |
| 30 | `ww1` | World War I – 1914–1918 | `iKarua ni iValu Levu – 1914–1918 S.K.` | `iMatai ni iValu Levu – 1914–1918` | **Says `iKarua` ("Second" = WWII!) instead of `iMatai` ("First")**; remove extra `S.K.` to match `EN` |
| 49 | `event_1914` | End of the time of the nations (Luke 21:24), God’s Kingdom starts to rule in heaven 1914 C.E. | `Ni sa cava na gauna ni veimatanitu, sa tekivu me veiliutaki na matanitu ni Kalou mai lomalagi 1914 S.K. ` | `Ni sa cava na gauna ni veimatanitu (Luka 21:24), sa tekivu me veiliutaki na Matanitu ni Kalou mai lomalagi ena 1914 S.K.` | **Dropped `(Luke 21:24)`** + trailing space |
| 66 | `jehovahs_witnesses` | The Bible Students adopt a new name – Jehovah’s Witnesses (Isaiah 43:10, 12) in Columbus, Ohio, 1931 | `Era a taura na Gonevuli ni iVolatabu e dua na yaca vou – iVakadinadina i Jiova. Mai Columbus, Ohio, 1931` | `Era a taura na Gonevuli ni iVolatabu e dua na yaca vou – iVakadinadina i Jiova (Aisea 43:10, 12) mai Columbus, Ohio, 1931` | **Dropped `(Isaiah 43:10, 12)`** |
| 67 | `gilead_school` | Watchtower Bible School of Gilead begins on Monday, February 1, 1943 | `A tekivu ena Moniti, 1 Feperueri, 1943, a tekivu na Koronivuli ni iVolatabu e Kiliati ena Moniti, 1 Feperueri, 1943` | `Tekivu na Koronivuli ni iVolatabu ni Watchtower e Kiliati ena Moniti, 1 Feperueri, 1943` | **Duplicated clause (`A tekivu ena Moniti, 1 Feperueri, 1943...` twice)** + dropped `Watchtower` |
| 68 | `new_world_translation1` | “New World Translation of the Holy Scriptures” released in Manchester, England on June 18, 1960, reintroduces the name Jehovah in many parts of the Bible | `"New World Translation of the Holy Scriptures" ka soli mai Manchester, Igiladi ena ika 18 ni June, 1960` | `Sereki na “Vakadewa ni Vuravura Vou ni iVolatabu Tabu” mai Manchester, Igiladi ena ika 18 ni June, 1960, ka vakalesuya tale na yaca i Jiova ena levu na iwase ni iVolatabu` | **Dropped second clause (`reintroduces the name Jehovah...`)**; untranslated title |
| 69 | `new_world_translation2` | Revised “New World Translation of the Holy Scriptures” released at annual meeting 2013, optimized to be used digitally and online | `Vakavoui ni "New World Translation of the Holy Scriptures" ka soli ena soqoni vakayabaki ni 2013` | `Sereki na “Vakadewa ni Vuravura Vou ni iVolatabu Tabu” vakavoui ena soqoni vakayabaki ni 2013, e vakarautaki me vakayagataki ena gacagaca vakalivaliva kei na initaneti` | **Dropped second clause (`optimized to be used digitally and online`)**; untranslated title |
| 117 | `gilgamesh` | Gilgamesh and Aga 𒇽𒆥𒄄𒀀𒀝𒂵 | `Gilgamesh kei Aga 𒇽𒆥𒄄𒀝𒂵` | `Gilgamesh kei Aga 𒇽𒆥𒄄𒀀𒀝𒂵` | **Missing cuneiform sign `𒀀` (`A`)** — 5 signs instead of 6! (Plus L151 `ur3` & L152 `hammurabi` blank = **0/3 cuneiform parity**) |
| 208 | `Barak` | Barak, Deborah, Jael | `Barak` | `Peraki, Tepora, Jaili` | **Dropped Deborah and Jael**; verified JW Fijian NWT (*Dauveilewai* 4:4–17) uses **`Peraki, Tepora, Jaili`** |
| 281 | `Zerah` | Zerah | `Sera` | `Sira` | **Copy-paste collision with `Sarah` (L239 `Sera`)**; Fijian *Vakatekivu* 36:13 uses `Sira` |
| 282 | `Shammah` | Shammah | `Schammah` | `Sama` | **German `Sch-` spelling left in**; Fijian *Vakatekivu* 36:13 uses `Sama` |
| 420 | `Shallum` | Shallum | `Schallum` | `Salumi` | **German `Sch-` spelling left in**; JW Fijian NWT (*2 Tui* 15:13) uses **`Salumi`** |
| 454 | `daniel2_10` | During World War I, | `Ena iKarua ni iValu Levu,` | `Ena iMatai ni iValu Levu,` | **Says `iKarua` ("World War II") instead of `iMatai` ("World War I")** |

*(Also see Section 3A for L151 `ur3` `Ur III Dynasty 𒋀𒀕𒆠` and L152 `hammurabi` `Hammurabi 𒄩𒄠𒈬𒊏𒁉`, which are currently blank `' '` and restore cuneiform parity to `3/3`.)*

---

## 2. Severe Google Translate Blunders

| Line | Key | English | Current `text` | Proposed Fix | Issue |
|---:|---|---|---|---|---|
| 3 | `pdf_title` | 6,000 Years of Human History — A Timeline | `6000 na yabaki ni itukutuku ni kawatamata e raitayaloyalotaki` | `6,000 na Yabaki ni iTukutuku ni Kawatamata — Na iTuvatuva ni Gauna` | Outdated phrasing (`e raitayaloyalotaki` = "visualized") & missing `6,000` comma |
| 4 | `pdf_subject` | Timeline of human history from 4000 B.C.E. to present | `iTuvatuva ni kawatamata` | `iTuvatuva ni itukutuku ni kawatamata mai na 4000 B.S.K. ki na gauna oqo` | Truncated (missing `from 4000 B.C.E. to present`) |
| 15 | `69weeks` | Jesus baptized autumn 29 C.E. | `A papitaisotaka o Jisu na vulaibatabata 29 S.K.` | `A papitaiso o Jisu ena vulaibatabata ni 29 S.K.` | **Active voice `papitaisotaka`** = "Jesus baptized the winter/autumn"! Needs passive/intransitive `papitaiso` |
| 25 | `jesus_service` | 3.5 years of Jesus’ service, executed Nisan 14, 33 C.E. | `3.5 na yabaki ni veiqaravi nei Jisu, a vakamatei Nisani ena ika 14, 33 S.K.` | `3.5 na yabaki ni veiqaravi nei Jisu, a vakamatei ena ika 14 ni Naisani, 33 S.K.` | **Garbled word order `vakamatei Nisani`** reads "Nisan was executed" |
| 29 | `7times2` | 7 times – 2520 years to the Messianic Kingdom 1914 C.E. (Daniel 4:23) | `7 vaka - 2520 na yabaki ki na Matanitu vaka-Mesaia 1914 S.K. (Taniela 4:23)` | `7 na gauna – 2520 na yabaki ki na Matanitu vaka-Mesaia 1914 S.K. (Taniela 4:23)` | **`7 vaka`** = adverbial multiplier ("7x") instead of **`7 na gauna`** ("7 times/periods") |
| 43 | `event_division_kingdom` | Division of Israel 997 B.C.E. | `Tabana ni Isireli 997 B.S.K.` | `Wasei o Isireli 997 B.S.K.` | **`Tabana`** = "branch / department / page" instead of `Wasei` ("division") |
| 44 | `event_destruction_samaria` | Destruction of Samaria 740 B.C.E. by Assyria | `Vakarusai mai Samaria 740 B.S.K. mai vei Asiria` | `Vakarusai o Samaria ena 740 B.S.K. mai vei Asiria` | **`mai Samaria`** = "destroyed from Samaria" |
| 45 | `event_destruction_jerusalem1` | Destruction of Jerusalem 607 B.C.E. by Babylon, 390 years after the division of the kingdom (Ezekiel 4:5) | `Vakarusai kei Jerusalemi 607 B.S.K. mai vei Papiloni, ni oti e 390 na yabaki mai na wasei ni matanitu (Isikeli 4:5)` | `Vakarusai o Jerusalemi ena 607 B.S.K. mai vei Papiloni, ni oti e 390 na yabaki mai na wasei ni matanitu (Isikeli 4:5)` | **`Vakarusai kei Jerusalemi`** = "destroyed with Jerusalem" |
| 53 | `erasmus` | Greek text of Christian Greek Scriptures published by Desiderius Erasmus of Rotterdam 1516 | `iVolatabu Vakirisi Vakirisi Vakarisito tabaka o Desiderius Erasmus mai Rotterdam 1516` | `Tikina Vakirisi ni iVolatabu Vakirisi Vakarisito a tabaka o Desiderius Erasmus mai Rotterdam ena 1516` | **Duplicated `Vakirisi Vakirisi`** + missing `Greek text` |
| 71 | `codex_sinaiticus` | Codex Sinaiticus written | `Vola o Codex Sinaiticus` | `Volai na Codex Sinaiticus` | Active **`Vola o`** ("Codex Sinaiticus wrote [something]!") instead of passive `Volai na` |
| 72 | `codex_vaticanus` | Codex Vaticanus written | `Vola o Codex Vaticanus` | `Volai na Codex Vaticanus` | Same active **`Vola o`** bug as L71 |
| 76 | `buddha2` | Buddha alternatively c. 480-400 B.C.E. | `Buddha me kena isosomi c. 480-400 B.K.` | `Buddha, ena dua tale na itukutuku, r. 480-400 B.S.K.` | **`me kena isosomi`** = "as a substitute/replacement" instead of "alternatively" |
| 83 | `affliction` | 400-year affliction (Acts 7:6) – Ishmael 1913 B.C.E. | `400 na yabaki ni kena vakayacori (Cakacaka 7:6) – Isimeli 1913 B.S.K.` | `400 na yabaki ni veivakararawataki (Cakacaka 7:6) – Isimeli 1913 B.S.K.` | **`kena vakayacori`** = "its fulfillment/execution" instead of `veivakararawataki` ("affliction") |
| 96 | `time_of_end` | Presence of Christ, Conclusion of the system of things (Matthew 24:3), the last days (2 Timothy 3:1) | `Na itikotiko i Karisito, iOtioti ni ivakarau ni veika (Maciu 24:3), na iotioti ni veisiga (2Ti 3:1)` | `Na nona tiko o Karisito, na ivakataotioti ni ivakarau ni veika (Maciu 24:3), na iotioti ni veisiga (2 Timoci 3:1)` | **`itikotiko`** = "village/dwelling" ("Christ's village"!) instead of `nona tiko` ("presence"); `iOtioti` → `ivakataotioti`; `2Ti` → `2 Timoci` |
| 101 | `affliction1` | 400-year affliction | `400 na yabaki ni kena vakayacori` | `400 na yabaki ni veivakararawataki` | Same `kena vakayacori` mistranslation as L83 |
| 115 | `lachish_reliefs` | Lachish reliefs c. 681 B.C.E. | `Lachish veivuke c. 681 B.K.E.` | `iVakatakarakara ceuti ni Lakisi r. 681 B.S.K.` | **`veivuke`** = "help / relief aid" instead of bas-relief carvings |
| 118 | `epic_gilgamesh` | Epic of Gilgamesh (Sîn-lēqi-unninni) | `Na iVakatakilakila ni Gilgamesh (Sîn-lēqi-unninni)` | `iVolatukutuku makawa ni Gilgamesh (Sîn-lēqi-unninni)` | **`iVakatakilakila`** = "sign / omen" instead of "Epic" |
| 131 | `siloam-tunnel` | Hezekiah extends Siloam tunnel | `Dodoka yani o Esekaia na qara e Sailoama` | `Vakarabailevutaka o Esekaia na qara e Sailoama` | **`Dodoka yani`** = "stretches out [one's hand]" instead of "extends/enlarges" |
| 132 | `Angloamerica2` | The Anglo-American World Power is symbolized by the feet of iron mixed with clay in the prophecy in Daniel 2:33, 41-43 | `Na vosa vaka-Amerika e vakatakarakarataki ena yava ni kaukamea ka veicurumaki kei na tete ena parofisai ena Taniela 2:33, 41-43` | `Na Matanitu Qaqa kei Vuravura o Peritania kei Merika e vakatakarakarataki ena yava kaukamea e veiwaki kei na qele ena parofisai ena Taniela 2:33, 41-43` | **`Na vosa vaka-Amerika`** = **"The American language"**! Also `tete` → `qele` ("clay") |
| 133 | `Manetho` | Manetho writes Aegyptiaca | `Vola o Manetho na A hadaca` | `Vola o Manetho na Aegyptiaca` | **Garbled `A hadaca`** |
| 180 | `timeline_created` | This timeline was created in 2023, the hottest year in human history and the last 125,000 years | `Na gauna oqo a tauyavutaki ena 2023, na yabaki katakata duadua ena itukutuku ni kawatamata kei na 125,000 na yabaki sa oti` | `Na ituvatuva ni gauna oqo a caka ena 2023, na yabaki katakata duadua ena itukutuku ni kawatamata kei na iotioti ni 125,000 na yabaki` | **`Na gauna oqo`** = "This time/era" (missing `ituvatuva ni` = timeline) + dropped `last` (`iotioti ni`) |
| 189 | `Lamech` | Lamech | `Lokiloki` | `Lemeki` | **Literal Fijian `lokiloki` = "lame / crippled"**! JW NWT *Vakatekivu* 5:28 uses **`Lemeki`** |
| 214 | `Elon` | Elon | `Balavu` | `Eloni` | **Literal Fijian `balavu` = "long"**! JW NWT *Dauveilewai* 12:11 uses **`Eloni`** |
| 272 | `Milcah3` | Pildash, Jidlaph | `Pailato, Jidlaph` | `Pilitasa, Jetilafi` | **`Pildash` mistranslated as `Pailato` ("Pilate"!)** + raw English `Jidlaph`; JW NWT *Vakatekivu* 22:21 uses **`Pilitasa, Jetilafi`** |
| 278 | `Basemath` | Basemath | `Yavu · fika` | `Pasemaca` | **Split `Base`+`math` → `"Foundation · mathematics"`**! *Vakatekivu* 36:10 uses **`Pasemaca`** |
| 395 | `OmriTibni` | Omri and Tibni together | `Rau sa Tibni vata o Omri kei Tibni` | `Rau veiliutaki vata o Omri kei Tipini` | **Garbled repetition `sa Tibni vata`** (`Tibni` used as a verb) |
| 448 | `daniel2_4` | Cyrus decrees return | `Sa lesu mai o Sairusi` | `Vakarota o Sairusi na lesu` | **Reads `"Cyrus has returned"`** instead of `"Cyrus decrees return"` |
| 452 | `daniel2_8` | Rules over Israel | `Lawa vei Isireli` | `Veiliutaki vei Isireli` | **`Rules` read as noun `"Law"`** (`Lawa`) instead of verb `"Rules"` |
| 456 | `daniel2_12` | comes into being | `lako mai ki na` | `yaco me matanitu` *(or `basika mai`)* | **Truncated fragment** (`"comes to the..."`) |
| 509 | `southern-song_c` | Southern Song | `Sere ena Ceva` | `Song ena Ceva` | **`Sere` = "Music / singing"**! |
| 510 | `northern-song_c` | Northern Song | `Sere ena Vualiku` | `Song ena Vualiku` | **`Sere` = "Music / singing"**! |

---

## 3. Untranslated English, 147 Blank Active Rows, Footnotes (`*_fn`) & Proper Names

### A. Blank Prose, Historical & Chart Rows (L134–L179 — 46 rows, incl. `ur3` & `hammurabi` cuneiform restores)

All 46 rows below are currently blank (`' '`). Proposed Fijian fills follow JW Fijian NWT (`jw.org/fj` verbatim checks for *Vakatakila*, *Cesalonaika*, *Isikeli*, *Maciu*, *Korinica*, *Aisea*, *Same*, *Marika*, *Taniela*, *Lako Yani*, *Kalatia*, *Vakatekivu*) and clean up errors in the `gemini`/`claude` drafts (such as `claude`'s Tongan/Methodist `Ko e`/`Apokalipsi` and `gemini`'s `O Koki kei Mekoki` or missing cuneiform).

| Line | Key | English | Proposed Fijian Fix |
|---:|---|---|---|
| 134 | `destruction_babylon` | Destruction of Babylon the Great (Revelation 17:3, 15-18; 18:9, 10) | `Vakarusai o Papiloni na Ka Levu (Vakatakila 17:3, 15-18; 18:9, 10)` |
| 135 | `peace_security` | “Peace and security!” (1 Thessalonians 5:3, this is one possibility, QfR 26/2, 25/11) | `“Sautu kei na taqomaki!” (1 Cesalonaika 5:3, oqo e dua na ka e rawa ni yaco, QfR 26/2, 25/11)` |
| 136 | `gog_of_magog` | Attack of Gog of Magog (Ezekiel 38:1, 2, 9-12, 18-23) | `Nona ravuravu o Koki mai Mekoki (Isikeli 38:1, 2, 9-12, 18-23)` |
| 137 | `sheep_goat` | Earth’s inhabitants are judged, separating sheep and goats (Matthew 25:31-33) | `Era lewai na lewe i vuravura, tawasei na sipi kei na me (Maciu 25:31-33)` |
| 138 | `anointed` | Gathering of Kingdom rulers (Matthew 24:31; 1 Corinthians 15:50-53; 1 Thessalonians 4:15-17) | `Nodra vakasoqoni na iliuliu ni Matanitu (Maciu 24:31; 1 Korinica 15:50-53; 1 Cesalonaika 4:15-17)` |
| 139 | `armageddon` | Battle of Armageddon (Revelation 16:14, 16; Isaiah 13:9; 2 Peter 3:12) | `iValu ni Amaketoni (Vakatakila 16:14, 16; Aisea 13:9; 2 Pita 3:12)` |
| 140 | `millennium` | God’s Kingdom begins its 1000-year reign (Revelation 5:9, 10; 20:4, 6) | `Tekivu na veiliutaki ni Matanitu ni Kalou me 1000 na yabaki (Vakatakila 5:9, 10; 20:4, 6)` |
| 141 | `great_crowd` | A great crowd survives Armageddon (Revelation 7:9, 14; Psalm 37:9-11) | `Bula ena Amaketoni e dua na isoqosoqo levu (Vakatakila 7:9, 14; Same 37:9-11)` |
| 142 | `world_population` | World population in billions in the last 2000 years | `iWiliwili ni lewe i vuravura ena bilioni ena iotioti ni 2000 na yabaki` |
| 143 | `khmer_empire_c` | Khmer Empire - Angkor period | `Matanitu o Khmer – Gauna ni Angkor` |
| 144 | `holy_roman_empire_c` | Holy Roman Empire – known as Holy Roman Empire of the German Nation after 1512 | `Matanitu Tabu Vakaroma – kilai me Matanitu Tabu Vakaroma ni Matanitu o Jamani ni oti na 1512` |
| 145 | `mongol_empire` | Mongol Empire 1206 – 1294 | `Matanitu o Mongolia 1206 – 1294` |
| 146 | `maya_classic_c` | Maya civilization – Classic period | `iTovo vakavanua ni Maya – Gauna Makawa` |
| 147 | `maya_postclassic_c` | Maya civilization – Postclassic period | `iTovo vakavanua ni Maya – Gauna ni oti na Gauna Makawa` |
| 148 | `Teotihuacan` | Largest city in the Americas, pyramids built c. 200 C.E. | `Koro levu duadua e Amerika, tara na piramidi r. 200 S.K.` |
| 149 | `Dionysius_Exiguus` | Dionysius Exiguus, inventor of Anno Domini | `Dionysius Exiguus, dau tauyavutaka na Anno Domini` |
| 150 | `Umayyad_c` | Umayyad | `Umayyad` |
| 151 | `ur3` | Ur III Dynasty 𒋀𒀕𒆠 | `Matanitu Vakatui o Ur III 𒋀𒀕𒆠` *(restores cuneiform)* |
| 152 | `hammurabi` | Hammurabi 𒄩𒄠𒈬𒊏𒁉 | `Hammurabi 𒄩𒄠𒈬𒊏𒁉` *(restores cuneiform)* |
| 153 | `Al-Khwarizmi` | al-Khwarizmi writes Al-Jabr (Algebra) | `Vola o al-Khwarizmi na Al-Jabr (Algebra)` |
| 154 | `al-azhar` | Al-Azhar University established in Cairo | `Tauyavutaki na Univesiti ni Al-Azhar mai Kairo` |
| 155 | `Ibn-Sina` | Ibn Sina or Avicenna | `Ibn Sina se Avicenna` |
| 156 | `life-expectancy` | Life expectancy 75 years | `Dede ni bula 75 na yabaki` |
| 157 | `430years_c` | 430 years: Exodus 12:41, Galatians 3:17 | `430 na yabaki: Lako Yani 12:41, Kalatia 3:17` |
| 158 | `maya_calendar` | Calculated beginning of Maya calendar August 11, 3114 B.C.E. | `iTekitekivu ni kaleda ni Maya ena 11 Okosita, 3114 B.S.K.` |
| 159 | `xia-dynasty2` | c. 2070 – c. 1600 B.C.E.; era first alluded to during the Western Zhou period | `r. 2070 – r. 1600 B.S.K.; gauna e cavuti taumada ena gauna ni Zhou ena Ra` |
| 160 | `xia-dynasty2_c` | Xia dynasty in China | `Matanitu o Xia e Jaina` |
| 161 | `tres_zapotes` | September 3rd, 32 B.C.E. | `3 Sepiteba, 32 B.S.K.` |
| 162 | `joseph_jacob_reunited` | Joseph and Jacob reunited in Egypt – 1728 B.C.E. (Gen 45:11; 47:9) | `Rau sota tale o Josefa kei Jekope e Ijipita – 1728 B.S.K. (Vakatekivu 45:11; 47:9)` |
| 163 | `king_south_light_c` | King of the South from Daniel 11 | `Tui ni Ceva mai na Taniela 11` |
| 164 | `king_north_light_c` | King of the North from Daniel 11 | `Tui ni Vualiku mai na Taniela 11` |
| 165 | `daniel2_iron_c` | Iron legs from Daniel 2 | `Yava kaukamea mai na Taniela 2` |
| 166 | `argenteus` | Codex Argenteus c. 505 | `Codex Argenteus r. 505` |
| 167 | `nguyen_dynasty_c` | Nguyễn | `Nguyễn` |
| 168 | `edo_c` | Edo period in Japan | `Gauna ni Edo e Japani` |
| 169 | `meiji_c` | Meiji | `Meiji` |
| 170 | `american_civil_war` | American Civil War 1861-1865 | `iValu Vakavanua e Amerika 1861-1865` |
| 171 | `aleppo_codex` | Aleppo Codex c. 920 | `Codex ni Aleppo r. 920` |
| 172 | `vandals` | Kingdom of the Vandals and Alans 435 – 534 | `Matanitu ni Vandal kei Alani 435 – 534` |
| 173 | `francia` | c. 481/509 – 843, Merovingian until 751, then Carolingian | `r. 481/509 – 843, Merovingian me yacova na 751, oti o Carolingian` |
| 174 | `francia_c` | Kingdom of the Franks | `Matanitu ni Franks` |
| 175 | `100_years_war` | Hundred Years’ War 1337 – 1453 | `iValu ni Duanadrau na Yabaki 1337 – 1453` |
| 176 | `black_death` | Black Death 1346-1353 | `Mate Loaloa 1346-1353` |
| 177 | `sui_dynasty` | 581-618 Sui dynasty | `581-618 Matanitu o Sui` |
| 178 | `sui_dynasty_c` | Sui | `Sui` |
| 179 | `tribulation` | The Great Tribulation (Mark 13:19; Daniel 12:1; Matt 24:21, 22) | `Na Veivakararawataki Levu (Marika 13:19; Taniela 12:1; Maciu 24:21, 22)` |

### B. Blank Genealogies & All 20 Footnotes (`*_fn`, L291–L379 — 77 rows)

All 77 rows below are currently blank (`' '`). Proposed names and book titles are verified against JW Fijian NWT (`jw.org/fj` for *Vakatekivu* 4, 10, 25, 36; *Dauveilewai*; *Josua*; *1 Veigauna*; *2 Tui*; *Same*; *Osea*; *Esera*; *Isikeli*; *Tiko Voli*; *Vakarua*; *1 Samuela*; *Jope*; *Sakaraia*):

- **Genesis 36 & 25 & Job/Psalm blanks (L291, L299–L300, L306–L314 — 12 rows):**
  - L291 `Korah_Gatam` (`Korah, Gatam`) → `Kora, Katami`
  - L299 `Adbeel_Mibsam` (`Adbeel, Mibsam`) → `Atipieli, Mipisami`
  - L300 `Dumah_Massa` (`Dumah, Massa`) → `Tuma, Masa`
  - L306 `Keturah` (`Keturah`) → `Ketura`
  - L307 `Zimran` (`Zimran`) → `Simirani`
  - L308 `Jokshan` (`Jokshan`) → `Jokisani`
  - L309 `Medan` (`Medan`) → `Mitani`
  - L310 `Midian` (`Midian`) → `Mitiani`
  - L311 `Ishbak` (`Ishbak`) → `Isipaki`
  - L312 `Shuah` (`Shuah`) → `Sua`
  - L313 `Timna` (`Timna`) → `Timina`
  - L314 `life-expectancy2` (`(Psalm 90:10)`) → `(Same 90:10)`

- **Table of Nations — Genesis 10 (L315–L348 — 34 rows):**
  - L315 `Ham` → `Ame` *(NWT Vakatekivu 10:1 uses `Ame`)*
  - L316 `Canaan` → `Kenani`
  - L317 `Sidon` → `Saitoni`
  - L318 `Heth` → `Eci`
  - L319 `Jebusite` → `Kai Jepusai` *(note: L319–L327 are ethnic demonyms; Fijian uses `Kai ...`)*
  - L320 `Amorite` → `Kai Amori`
  - L321 `Girgashite` → `Kai Kirikasi`
  - L322 `Hivite` → `Kai Ivai`
  - L323 `Arkite` → `Kai Akai`
  - L324 `Sinite` → `Kai Sini`
  - L325 `Arvadite` → `Kai Aravati`
  - L326 `Zemarite` → `Kai Simari`
  - L327 `Hamathite` → `Kai Emati`
  - L328 `Cush` → `Kusa`
  - L329 `Nimrod` → `Nimiroti`
  - L330 `Mizraim` → `Misireimi`
  - L331 `Casluh` → `Kasilui`
  - L332 `Japheth` → `Jefeca`
  - L333 `Asshur` → `Asura`
  - L334 `Lud` → `Luti`
  - L335 `Aram` → `Erami`
  - L336 `Elam` → `Ilama`
  - L337 `Joktan` → `Jokitani`
  - L338 `Almodad` → `Alimotati`
  - L339 `Sheleph` → `Selefi`
  - L340 `Hazarmaveth` → `Esamaveci`
  - L341 `Jerah` → `Jera`
  - L342 `Hadoram` → `Atorami`
  - L343 `Uzal` → `Usali`
  - L344 `Diklah_Obal` → `Tikila, Opali`
  - L345 `Abimael` → `Apimaeli`
  - L346 `Sheba_Ophir` → `Sepa, Ofiri`
  - L347 `Havilah` → `Avila`
  - L348 `Jobab` → `Jopapi`

- **Footnotes Cluster & Judith (L349–L369 — 21 rows):**
  - L349 `Ham_fn` (`1) Egyptians: Psalm 105:23`) → `1) Kai Ijipita: Same 105:23`
  - L350 `Canaan_fn` (`2) Canaanites: Joshua 13:3`) → `2) Kai Kenani: Josua 13:3`
  - L351 `Aram_fn` (`3) Arameans: Hosea 12:12`) → `3) Kai Arame: Osea 12:12`
  - L352 `Elam_fn` (`4) Elamites: Ezra 4:9`) → `4) Kai Ilama: Esera 4:9`
  - L353 `Asshur_fn` (`5) Assyrians: Ezekiel 27:23`) → `5) Kai Asiria: Isikeli 27:23`
  - L354 `Casluh_fn` (`6) Philistines: 1 Chronicles 1:12`) → `6) Kai Filisitia: 1 Veigauna 1:12`
  - L355 `Cush_fn` (`7) Ethiopians [Cushites]: 2 Kings 19:9`) → `7) Kai Iciopea [Kai Kusa]: 2 Tui 19:9`
  - L356 `Edom_fn` (`8) Edomites: Numbers 20:14-17`) → `8) Kai Itomi: Tiko Voli 20:14-17`
  - L357 `Moab_fn` (`9) Moabites: Deuteronomy 23:3, 4`) → `9) Kai Moapi: Vakarua 23:3, 4`
  - L358 `Ammon_fn` (`10) Ammonites: Joshua 12:2`) → `10) Kai Amoni: Josua 12:2`
  - L359 `Midian_fn` (`11) Midianites: Numbers 31:2, 3`) → `11) Kai Mitiani: Tiko Voli 31:2, 3`
  - L360 `Amalek_fn` (`12) Amalekites: 1 Samuel 15:2`) → `12) Kai Amaleki: 1 Samuela 15:2`
  - L361 `Teman_fn` (`13) Temanites: Job 42:7`) → `13) Kai Temani: Jope 42:7`
  - L362 `Sidon_fn` (`14) Sidonians: Zechariah 9:2`) → `14) Kai Saitoni: Sakaraia 9:2`
  - L363 `Heth_fn` (`15) Hittites: Genesis 15:20`) → `15) Kai Eci: Vakatekivu 15:20`
  - L364 `Jebusite_fn` (`16) Jebusites: Joshua 15:63`) → `16) Kai Jepusai: Josua 15:63`
  - L365 `Judith` (`Judith?`) → `Jutici?`
  - L366 `Lud_fn` (`17) Lydians: 1 Chronicles 1:17`) → `17) Kai Liti: 1 Veigauna 1:17`
  - L367 `Ishmael_fn` (`18) Ishmaelites: Genesis 37:27`) → `18) Kai Isimeli: Vakatekivu 37:27`
  - L368 `Amorite_fn` (`19) Amorites: Judges 6:10`) → `19) Kai Amori: Dauveilewai 6:10`
  - L369 `Hivite_fn` (`20) Hivites [Gibeon]: Joshua 9:3, 7`) → `20) Kai Ivai [Kipioni]: Josua 9:3, 7`

- **Cain's Genealogy — Genesis 4 (L370–L379 — 10 rows):**
  - L370 `Cain` → `Keni`
  - L371 `Abel` → `Epeli`
  - L372 `Irad` → `Irati`
  - L373 `Mehujael` → `Meujaeli`
  - L374 `Methushael` → `Metusaeli`
  - L375 `Jabal` → `Jepali`
  - L376 `Jubal` → `Jupali`
  - L377 `Zillah` → `Sila`
  - L378 `Tubal-cain` → `Tupali-keni`
  - L379 `Naamah` → `Neama`

### C. Blank Era Labels (L457–L463, L467 — 8 rows) & Empires/Dynasties (L525–L540 — 16 rows)

- **Daniel 2 & 430-year era labels (8 rows — see Q2 on `B.S.K.` / `S.K.` vs. `B.G.V.` / `G.V.`):**
  - L457 `607BCE` (`607 B.C.E.`) → `607 B.S.K.`
  - L458 `539BCE` (`539 B.C.E.`) → `539 B.S.K.`
  - L459 `537BCE` (`537 B.C.E.`) → `537 B.S.K.`
  - L460 `331BCE` (`331 B.C.E.`) → `331 B.S.K.`
  - L461 `63BCE` (`63 B.C.E.`) → `63 B.S.K.`
  - L462 `70CE` (`70 C.E.`) → `70 S.K.`
  - L463 `1914CE` (`1914-1918 C.E.`) → `1914-1918 S.K.`
  - L467 `430years` (`1943 – 1513 B.C.E.`) → `1943 – 1513 B.S.K.`

- **Empires, Dynasties & Historical Labels (16 rows):**
  - L525 `byzantine_empire_c` (`Byzantine Empire`) → `Matanitu o Bisantium`
  - L526 `ottoman_empire_c` (`Ottoman Empire`) → `Matanitu o Otomani`
  - L527 `Genghis` (`Genghis Khan`) → `Genghis Khan`
  - L528 `inca_empire_c` (`Inca Empire`) → `Matanitu o Inka`
  - L529 `gupta_empire_c` (`Gupta Empire`) → `Matanitu o Gupta`
  - L530 `Teotihuacan_c` (`Teotihuacan`) → `Teotihuacan`
  - L531 `Abbasid_c` (`Abbasid Caliphate`) → `Matanitu Vakakalifa o Abasidi`
  - L532 `Mamluk_c` (`Mamluk Sultanate`) → `Matanitu o Mamaluki`
  - L533 `Al-Ghazali` (`Al-Ghazali`) → `Al-Ghazali`
  - L534 `wulfila` (`Wulfila Bible`) → `iVolatabu nei Wulfila`
  - L535 `tran_dynasty_c` (`Trần dynasty`) → `Matanitu o Trần`
  - L536 `le_dynasty_c` (`Lê dynasty`) → `Matanitu o Lê`
  - L537 `revival_le_dynasty_c` (`Trịnh lords and Nguyễn lords`) → `Turaga ni Trịnh kei na Turaga ni Nguyễn`
  - L538 `seljuk_empire_c` (`Seljuk Empire`) → `Matanitu o Seljuk`
  - L539 `vandals_c` (`Vandals`) → `Kai Vandal`
  - L540 `lombard_c` (`Lombard Kingdom`) → `Matanitu o Lombard`

### D. Non-Blank Untranslated English & Unadapted Proper Names (90 rows)

1. **Historical prose, books, titles & institutions (19 rows):**
   - L51 `vulgate`: `A vakacavara o Jerome...` → `A vakacavara o Jerome na Vulgate (vakadewa vaka-Latina ni iVolatabu) r. 405 S.K.` (restores dropped `Vulgate`)
   - L54 `luther`: `...ni Luther...` → `...nei Luther...` (personal possessive `nei`, not `ni`)
   - L56 `king_james`: `King James Bible 1611` → `iVolatabu ni Tui Jemesa 1611`
   - L60 `columbus`: `mua ni gauna ni bera na Columbian ena Amerika 1492` → `Mua ni gauna ni bera o Kolomuso e Amerika 1492`
   - L73 `leningrad_codex`: `Leningrad Codex volai e Cairo AD 1008` → `Volai na Leningrad Codex mai Kairo 1008 S.K.`
   - L84 `Alexander`: `Alexander na Cecere (Taniela 11:3)` → `Alekisada na Ka Levu (Taniela 11:3)` (matching L450 `Alekisada na Ka Levu`)
   - L90 `king_south2`: `British empire 1870, na kaukauwa ni vuravura ni Anglo-American me tekivu mai na 1914` → `Matanitu o Peritania 1870, Matanitu Qaqa kei Vuravura o Peritania kei Merika me tekivu mai na 1914`
   - L94 `king_north4`: `Soviet Union 1945-1991...` → `Matanitu o Sovieti 1945-1991 (Taniela 11:32-39, 40b, 41)`
   - L98 `suryavarman2`: `King Suryavarman II tara na Angkor Wat 1113-1150` → `Tara o Tui Suryavarman II na Angkor Wat 1113-1150`
   - L106 `Herodotus`: `Herodotus c. 484 – c. 425 B.K. e vola na The Histories` → `Herodotus r. 484 – r. 425 B.S.K., e vola na The Histories`
   - L114 `lachish_letters`: `iVola vaka-Lachish c. 590 B.K.E.` → `iVola ni Lakisi r. 590 B.S.K.`
   - L116 `mesha_stele`: `Mesha Stele (vatu Moabite) c. 840 B.S.K.` → `Vatu ni Mesa (vatu ni Moapi) r. 840 B.S.K.`
   - L119 `gregorian`: `Kaleda ni Gregorian 1582` → `Kaleda vaka-Gregorian 1582`
   - L122 `qin-dynasty`: `Tin 221-207 B.K.` → `Qin 221-207 B.S.K.` (typo **`Tin`** for `Qin`)
   - L129 `gonghe`: `Gonghe Regency 841-828 B.K.` → `Veiliutaki vaka-Regency o Gonghe 841-828 B.S.K.`
   - L503 `nicaea1`: `iMatai ni Matabose e Nicaea` → `iMatai ni Matabose e Naisia` (or keep `Nicaea`)
   - L504 `oxyrhynchus`, L505 `p52`, L512 `Copernicus`, L514 `Newton`: `Oxyrhynchus Papyri` → `Papyrus mai Oxyrhynchus`, `Papyrus P52` (or `Pepa Papyrus P52`), `Nicolaus Copernicus`, `Isaac Newton` *(keep international scholarly names or Fijianize — see Q4)*
   - L497 `Julius`, L498 `Caligula`, L501 `Vespasian`: `Julius` / `Caligula` / `Vespasian` *(keep classical Latin names or Fijianize `Juliasi`/`Kalikula`/`Vesipasieni`)*

2. **Raw English & unadapted biblical names in Genealogies, Judges & Kings (64 rows):**
   - **Genesis 5 & 11 (L183–185, L193–197, L199):** `Inosh` → **`Inosi`**, `Kenan` → **`Keinana`**, `Mahalalel` → **`Melelieli`**, `Shelah` → **`Sela`**, `Eber` → **`Iperi`**, `Peleg` → **`Peleki`**, `Reu` → **`Riu`**, `Serug` → **`Seruke`**, `Terah` → **`Tira`** (all verified verbatim in *Vakatekivu* 5 & 11 on `jw.org/fj`).
   - **Judges (L206–207, L213, L215):** `Ehud` → **`Eute`**, `Shamgar` → **`Samikari`**, `Ibzan` → **`Ipisani`**, `Abdon` → **`Apitoni`** (*Dauveilewai* 3 & 12 on `jw.org/fj`).
   - **High Priest & Luke 3:27 (L234, L236):** `Jehoiada` → **`Jioiata`**, `Serupapeli (Luke 3:27)` → **`Serupapeli (Luka 3:27)`**.
   - **Genesis 22, 25, 36 & 49 (L242–243, L266–271, L273–277, L279, L283–284, L286–289, L292–295, L297–298, L301–305):**
     - `Reumah` → **`Reuma`**, `Milcah` → **`Milika`**, `Dan` → **`Teani`**, `Naphtali` → **`Nafitalai`**, `Gad` → **`Kata`**, `Asher` → **`Aseri`**
     - `Oz, Buz, Kemueli,` → **`Usa, Pusa, Kemueli,`**, `Chesed, Hazo,` → **`Kiseti, Eso,`**
     - `Tebah` → **`Tipa`**, `Gaham` → **`Keama`**, `Tahash` → **`Tasa`**, `Maacah` → **`Maaka`**, `Mahalath/` → **`Malaci/`**, `Reuel` → **`Riueli`**
     - `Mizzah` → **`Misa`**, `Adah` → **`Eta`**, `Teman` → **`Temani`**, `Omar` → **`Omari`**, `Sefio` → **`Sifo`**, `Kenaz` → **`Kenasi`**, `Amelekaiti` (demonym!) → **`Amaleki`**, `Oholibamah` → **`Aolipama`**, `Jeush` → **`Jiusi`**, `Jalam` → **`Jalami`**
     - `Kedar` → **`Kitari`**, `Mishma` → **`Misima`**, `Hadad` → **`Etati`**, `Tema` → **`Tima`**, `Jetur` → **`Jeturi`**, `Naphish` → **`Nefisi`**, `Kedemah` → **`Ketema`**
   - **Kings & Prophets (L384, L387, L392–394, L396, L398, L400–402, L409, L415, L421–424, L431):**
     - `Jehorama` (L384, L398) → **`Jorama`**, `Jehoash` (L387, L402) → **`Jioasi`**, `Baasha` → **`Pasa`**, `Elah` → **`Ela`**, `Zimri` → **`Simirai`**, `Omri (duadua)` → **`Omiri (duadua)`**, `Jeoahaz` / `Jehoahaz` (L400, L401, L415) → **`Jioasa`** / **`Jioasa kei Jioasi`**
     - `Jotham` → **`Jocame`**, `Menahem` → **`Minemi`**, `Pekahia` → **`Pikaya`**, `Pekah` → **`Pika`**, `Hoshea` → **`Osea`**, `Apakuk` → **`Apakuki`**
   - **Roman Emperors (L230–232):** `Augustus` / `Tiberius` / `Claudius` (or Fijianized `Akusito` / `Tiperio` / `Kolodio`).

---

## 4. Era / Circa / Verse Markers & JW Fijian NWT Consistency

### A. Era Markers (`B.S.K.` / `S.K.` vs. `B.G.V.` / `G.V.`)
The file currently mixes **10+ incompatible era notations** across 50+ rows:
- **`B.K.E.`** (L5, L75 missing dot `B.K.E`, L78, L88, L105, L114, L115) — *zero results on `jw.org/fj`*
- **`B.K.K.`** (L13, L21) & **`S.K.K.`** on a BCE date (L20) & **`B.S.K.E`** (L81) — *non-existent machine-translation artifacts*
- **`B.K.`** (L76, L106, L107, L109–L111, L113, L120–L123, L130, L466)
- **`NI S.K.`** (L468), **`S.K`** missing period (L37), **`C.E.` / `CE` / `BCE` / `AD`** (L6, L41, L57, L73, L85, L125, L469, L470)
- **`B.S.K.` / `S.K.`** (L14, L15, L25–L27, L29–L31, L35–L49, L51, L59, L74, L77, L80, L82–L83, L108, L112, L116, L123–L124)

Searches on `jw.org/fj` show both traditional **`B.S.K.` / `S.K.`** (*Bera na Sucu i Karisito* / *Sucu i Karisito*) and newer NWT **`B.G.V.` / `G.V.`** (*Bera na Gauna Vakarisito* / *Gauna Vakarisito*). **Decision Q2** asks which pair to standardize across all active rows (including L5–L6 and blank rows L457–L463, L467).

### B. Circa (`c.` / `c`) & Verse Markers (`(v5)`)
- **24 active rows** leave raw English **`c.`** (or bare `c` without period in L108 `c 100`, or missing space in L75/L78 `c.563`, `c.551`). Recommended: standardize to Fijian **`r.`** (*rauta ni*, compact) or **`rauta ni`** (see Q3).
- **3 active rows** leave raw English verse markers: L86 (`(v5)`, `(v10)`, `(v18, 19)`, `(v20)`, `(v21-24)`), L88 (`(v11, 12)`, `(v15, 16)`), and L92 (`(v28)`, `(v29)`, `(v30b)`, `(v31a)`). Also L86/L88 leave `Seleucus I Nicator`, `Antiochus III`, `Octavian`, `Tiberius`, `Ptolemy` and L92 leaves `William I` in English. Recommend localizing to **`(tk. 5)`** / **`(t. 5)`** (*tikina*) or `(v. 5)` (see Q3).

### C. JW Fijian NWT Book Names & Daniel 2 Terms
- L74 `john`: lowercase `"ivakatakila"` and English `Patmos` → **`Vakatakila`** and **`Patimo`**.
- L82 `joseph_sold`: archaic `Nai Vakatekivu 37:2` → JW NWT **`Vakatekivu 37:2`**.
- L464 `7times`: archaic `Ai Vakatakila 12:9` → JW NWT **`Vakatakila 12:9`**.
- L444 `Angloamerica_c` (`Anglo-Amerika`) & L455 `daniel2_11` (`Kaukauwa ni Vuravura na Anglo-Amerika`): JW Fijian NWT Daniel 2 uses **`Peritania kei Merika`** / **`Matanitu Qaqa kei Vuravura o Peritania kei Merika`** (see Q4).

---

## 5. Grammar, Capitalization, Typography & Unicode

| Line | Key | Current `text` | Proposed Fix | Issue |
|---:|---|---|---|---|
| 8 | `months` | `Veivula` | `veivula` | Capitalized `V` while L7 `vula`, L9–L10 `siga`, L16–L18 `yabaki`/`veiyabaki` are lowercase |
| 24 | `69weeks2` | `69 na macawa vua na Mesaia - Taniela 9:25` | `69 na macawa vua na Mesaia – Taniela 9:25` | ASCII hyphen `-` instead of en-dash `–` |
| 49 | `event_1914` | `...1914 S.K. ` | *(see §1)* | Trailing whitespace |
| 58 | `ransom` | `ena lomadonu ni macawa "na solibula me mudu" Taniela 9:27` | `Lomadonu ni macawa “me mudu na isoro” Taniela 9:27` | Lowercase start + `ena` ("in the") + straight quotes |
| 61 | `declaration_independence` | `vakaraitaki ni bula vakataki koya e 13 na vanua vakaitikotiko e Amerika 1776` | `Vakaraitaki ni bula vakataki koya ni 13 na koloni e Amerika 1776` | Lowercase start + `e 13` → `ni 13` |
| 65 | `watchtower` | `... "Zion's Watch Tower..." ...` | `... “Zion’s Watch Tower and Herald of Christ’s Presence” ...` | Straight quotes/apostrophes |
| 70 | `cold_war` | `... "iValu Batabata" ...` | `... “iValu Batabata” ...` | Straight quotes |
| 79 | `hijrah` | `Hijrah - iLakolako Mecca ki Medina 16 Julai 622` | `Hijrah – iLakolako mai Mecca ki Medina, 16 Julai 622` | Missing preposition `mai` before `Mecca`; hyphen → en-dash |
| 97 | `time_of_end2` | `iotioti ni veisiga` | `iOtioti ni veisiga` | Lowercase start (title box) |
| 100 | `babel` | `tara na vale cecere mai Pepeli` | `Tara na Vale Cecere mai Pepeli` | Lowercase start |
| 446 | `daniel2_2` | `vakarusa o Jerusalemi` | `vakarusai Jerusalemi` | Personal marker `o` makes Jerusalem the subject; match L453 `Vakarusai Jerusalemi` |
| 500 | `Galba-Otho-Vitellius` | `Kalapa, Ocio kei Vitellius (Nodratou Yabaki na Empara e Va)` | `Kalapa, Ocio kei Vitellius (Yabaki ni Va na Empara)` | `Nodratou` is Fijian paucal (3 persons), wrong for 4 emperors |
| 511 | `western-xia_c` | `Ra kei Xia` | `Xia ena Ra` | `Ra kei X` means "West of X"; match L522–523 `Matanitu ena Vualiku/Ceva` |
| 515 | `shang-dynasty_c` | `Matanitu Shang` | `Matanitu o Shang` | Missing proper-noun particle `o` |
| 516 | `western-zhou_c` | `Ra kei Zhou` | `Zhou ena Ra` | Same `Ra kei` reversal as L511 |
| 517 | `eastern-zhou_c` | `Tokalau kei Zhou` | `Zhou ena Tokalau` | Same `Tokalau kei` reversal |
| 518 | `western-han_c` | `Ra kei Han` | `Han ena Ra` | Same `Ra kei` reversal |
| 519 | `eastern-han_c` | `Tokalau kei Han` | `Han ena Tokalau` | Same `Tokalau kei` reversal |

---

## Questions Before Applying Changes

1. **FJ-1 (Apply unambiguous fixes, 147 blank-row fills & 3/3 cuneiform restores):** Apply all unambiguous fixes in Sections 1, 2, 3D, and 5 (`ww1`/`daniel2_10` `iKarua` → `iMatai`, `69weeks` active voice, `7times2` `7 vaka`, `Lamech` `Lokiloki`, `Elon` `Balavu`, `Basemath` `Yavu · fika`, `Milcah3` `Pailato`, `Manetho` `A hadaca`, `Angloamerica2` `Na vosa vaka-Amerika`, `southern/northern-song_c` `Sere`, `lachish_reliefs` `veivuke`, `Barak` restoring `Tepora, Jaili`, `Zerah` → `Sira`, `Schammah`/`Schallum` → `Sama`/`Salumi`, restored dropped scripture refs/clauses on L49/L66/L67/L68/L69, and 3/3 Sumerian cuneiform parity on L117/L151/L152) and populate all 147 blank active rows with the proposed Fijian translations?
2. **FJ-2 (Era abbreviation standard — `B.S.K.` / `S.K.` vs. `B.G.V.` / `G.V.`):** The file mixes 10+ era markers (`B.S.K.`, `S.K.`, `B.K.E.`, `B.K.K.`, `S.K.K.`, `B.S.K.E`, `B.K.`, `NI S.K.`, `CE`, `BCE`, `AD`). Both **`B.S.K.` / `S.K.`** (*Bera na Sucu i Karisito* / *Sucu i Karisito*, already the majority convention in the CSV) and **`B.G.V.` / `G.V.`** (*Bera na Gauna Vakarisito* / *Gauna Vakarisito*) appear in JW Fijian materials on `jw.org/fj`. Should all active era rows (including L5–L6 and blank rows L457–L463, L467) be standardized to **`B.S.K.` / `S.K.`** or **`B.G.V.` / `G.V.`**?
3. **FJ-3 (Circa `c.` & verse `(v5)` markers):** Should all 24 English `c.` / `c` circa markers be standardized to compact Fijian **`r.`** (for *rauta ni*), or **`rauta ni`**, or kept as `c.`? And should verse markers `(v5)`, `(v11, 12)`, `(v28)` in L86, L88, L92 be localized to Fijian **`(tk. 5)`** / **`(t. 5)`** (*tikina*) or **`(v. 5)`**?
4. **FJ-4 (JW Fijian NWT biblical names & Daniel 2 vs. international/classical names):** Should all unadapted English biblical names (`Enosh`, `Shelah`, `Ehud`, `Ibzan`, `Abdon`, `Dan`, `Naphtali`, `Asher`, `Jotham`, `Menahem`, `Hoshea`), archaic book prefixes (`Ai Vakatakila`, `Nai Vakatekivu`), and `Anglo-Amerika` (L444, L455) be standardized to JW Fijian NWT spellings (`Inosi`, `Sela`, `Eute`, `Ipisani`, `Apitoni`, `Teani`, `Nafitalai`, `Aseri`, `Jocame`, `Minemi`, `Osea`, `Vakatakila`, `Vakatekivu`, `Peritania kei Merika`), while keeping classical/modern international names (`Herodotus`, `Aristotle`, `Codex Sinaiticus`, `Nicolaus Copernicus`, `Isaac Newton`) in their familiar international forms?
