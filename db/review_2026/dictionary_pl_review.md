# Audit & Proposed Fixes for `db/dictionary_pl.csv` (Branch `6.12`)

## Applied Status (2026-12-07, branch 6.12)

- **Applied to `db/dictionary_pl.csv`:** **205 active rows** updated strictly in column 1 (`text`); header row, 33 `deprecated` rows, and all non-text columns (`c != 1`) preserved byte-for-byte (`573` lines, `15` columns, LF line endings, `version = 6.12`).
- **PL-1 (Sections 1–3 & 5):** Restored 3/3 Sumerian cuneiform strings (`L117 gilgamesh`, `L151 ur3`, `L152 hammurabi`) matching `english` byte-for-byte; fixed 11 homonym/mistranslation blunders (`Rut`, `Hiob`, `Lot`, `Beniamin`, `Basemat`, `Amalek`, `Tema`, `Cham`, `Panuje nad Izraelem`, `Południowa/Północna dynastia Song`); fixed historical/MT errors (`narada w Jerozolimie`, `Egipt dotyka 10 plag`, `owiec od kóz`, `Kodeks z Aleppo`, `Galileusz`, `Oton`, `Szamma`, `Joktan`, `Jabal`, `Papirusy z Oksyrynchos`, `Wandalowie`, `Królestwo Longobardów`, `Zachodnia/Wschodnia dynastia Zhou/Han`, `Anglo-amerykańska potęga światowa`); translated 50 biblical/historical names; fixed 8 footnote book names (`Ozeasza`, `Ezdrasza`, `Ezechiela`, `Liczb`, `Hioba`, `Zachariasza`, `Sędziów`) + `L355 Etiopczycy [Kuszyci]`; added `r.` to bare CE years (`L52–56`, `L60–62`, `L65–69`, `L79`, `L90`, `L92`, `L95`, `L144`, `L180`), spaces in `(w. 5)` citations and `w20.05`, lowercase `nisan`/`ziw`, `L3 6 000 lat`, `L41 2 Tymoteusza`, `L514 Isaac Newton`, and en-dashes (`–`) in year ranges.
- **PL-2 (Era markers):** Standardized all 63 `r. p.n.e.` / `r. n.e.` rows to **`p.n.e.` / `n.e.`** matching 2018 Polish NWT Appendix B9 (0 `r. p.n.e.`/`r. n.e.` remaining).
- **PL-3 (Bible book style):** Standardized `L435–L439` `Księga Daniela` → **`Daniela`** and `L465` `Dzieje Apostolskie 7:6` → **`Dzieje 7:6`**.
- **PL-4 (2018 Polish NWT names):** Standardized to revised 2018 Polish NWT forms (`Metuszelach`, `Ismael`/`Ismaelici` including `L83`, `Jehoszafat`, `Jehoasz`, `Jehoachaz`, `Jehojakim`, `Król Nebukadneccar`; keeping `Jehoram` and `Jehojachin` which already match 2018 Polish NWT).
- **Post-edit verification:** Passed (`573` lines, `15` columns, LF only, 3/3 cuneiform parity, `L208 Barak` includes `Debora, Jael`, 0 blank active rows, 0 invisible/ZWSP characters, NFC normalized).

## Summary of Findings

Out of **539 active translatable rows** in [dictionary_pl.csv](../dictionary_pl.csv) (plus 33 `deprecated` rows, 572 data rows total), **26** are marked `checked=True` (solely numeric empire/dynasty date ranges at L471–L496). Structural and Unicode checks confirm clean LF line endings, 15 columns on every row, zero invisible/ZWSP characters (`\u200b`, `\ufeff`, `\u200c`, `\u200d`), zero non-NFC strings, zero cross-script homoglyphs, and zero blank active rows.

However, **160 active rows** require fixes (plus a global stylistic decision on `r. p.n.e.` / `r. n.e.` across 63 rows). The file was largely populated with unverified machine translation (`google` / `gemini`), resulting in **0/3 Sumerian cuneiform parity**, **138 rows still identical to English** (dozens of untranslated biblical names), severe homonym blunders (`Ham` → *Szynka* "pork ham", `Ruth` → *Litość* "pity", `Job` → *Stanowisko* "job/position", `Lot` → *Działka* "land plot", `Benjamin` → *Benzoes* "benzoin", `Basemath` → *Matematyka bazowa* "base math", `Tema` → *Temat* "topic", `Southern/Northern Song` → *Pieśń* "song"), and inconsistencies with the official JW Polish *Pismo Święte w Przekładzie Nowego Świata* (2018).

| Issue Category | Flagged Active Rows | Examples |
|---|---:|---|
| **1. Critical factual, copy-paste, dropped-content & cuneiform bugs** | 14 | **0/3 cuneiform parity**: `gilgamesh` (L117, corrupted + bogus `”` inside signs), `ur3` (L151), `hammurabi` (L152); **homonym mistranslations**: `Ham` (L315 `Szynka`), `Ruth` (L222 `Litość`), `Job` (L226 `Stanowisko`), `Lot` (L244 `Działka`), `Benjamin` (L265 `Benzoes`), `Basemath` (L278 `Matematyka bazowa`), `Tema` (L302 `Temat`), `southern-song_c` / `northern-song_c` (L509–510 `Pieśń`); `Amalek` (L292 `Amalekici` plural demonym); `daniel2_8` (L452 `Zasady nad Izraelem` noun "principles"!) |
| **2. Severe Google Translate & historical blunders** | 23 | `circumcision` (L36 Catholic `sobór` instead of JW `narada`); `10plagues` (L81 plural verb `dotykają` with `10 plag`); `king_north`/`king_south`/`king_north2` (L86, L88, L92 `(w.5)` missing space + `Od...`); `king_north5` (L95 `(w20 maja)` → `(w20.05)`); `Angloamerica2` (L132 drops "World Power"); `sheep_goat` (L137 `kozłów` → NWT `kóz`); `aleppo_codex` (L171 `Kodeks aleppijski`); `Shammah` (L282 German `Schammah`); `Joktan`/`Jabal` (L337 `Dżoktan`, L375 `Dżabal`); `Cush_fn` (L355 `Etiopski [Kuszyta]`); `Jehoahaz2` (L400 `Jeoahaz`); `oxyrhynchus` (L504 `Papirusy Oxyrhynchus`); `Galileo` (L513 `Galileusz Galilei`); `western/eastern-zhou/han_c` (L516–519 masculine `Zachodni Zhou`); `vandals_c` (L539 modern `Wandale`); `lombard_c` (L540 `Królestwo Lombardów`) |
| **3. Untranslated English, footnotes (`*_fn`) & biblical proper names** | 58 | 50 untranslated/half-translated proper names (`Seth`, `Enoch`, `Caleb`, `Persia`, `Leah`, `Rachel`, `Zilpah`, `Reuben`, `Dinah`, `Asher`, `Chesed, Hazo,`, `Pildasz, Jidlaph`, `Arkite`, `Cush`, `Mizraim`, `Casluh`, `Szeleph`, `Zillah`, `Abijah (Abijam)`, `Pekahiah`, etc.) + 8 footnotes (L351–353, L356, L359, L361–362, L368) with nominative book names (`Ozeasz`, `Ezdrasz`, `Ezechiel`, `Hiob`, `Zachariasz`, `Sędziowie`) or abbreviated `Lb` |
| **4. Era/circa/verse markers & JW Polish NWT consistency** | 20 *(+63 era split)* | Inconsistent `Księga Daniela` (L435–439) vs `Daniela` (L24, L29, L84); `Dzieje` (L80, L83) vs `Dzieje Apostolskie` (L465); 1997/traditional vs 2018 NWT names (`Matuzalem`, `Izmael`/`Izmaelici`, `Jozafat`, `Joasz`, `Joachaz`, `Jojakim`, `Nabuchodonozor`); plus split between `r. p.n.e.`/`r. n.e.` (63 rows) and NWT Appendix B9 `p.n.e.`/`n.e.` (14 rows) |
| **5. Grammar, bare years, capitalization & typography** | 45 | 17 rows with bare English-style years after `w`/`od`/`po` (`w 1844`, `w 1931`, `od 1914` missing `r.`); lowercase `nisan`/`ziw` (L14, L25, L42); `6000` (L3 `6 000`); `Izaak Newton` (L514); historical empire/dynasty capitalization (L522–523, L525–526, L529, L538); date comma/dash/spacing cleanup |

---

## 1. Critical Factual, Copy-Paste, Dropped-Content & Cuneiform Bugs

All 3 cuneiform entries (`gilgamesh`, `ur3`, `hammurabi`) fail byte-for-byte parity because the `text` column copied hallucinated signs from `gemini` (including a stray `”` quotation mark inside `gilgamesh`!), even though `google` / `chatgpt` / `deepl` preserved the exact signs from `english`. Meanwhile, 11 single-word or short-label entries fell into classic Google Translate homonym traps.

| Line | Key | English | Current `text` | Proposed Fix | Issue |
|---:|---|---|---|---|---|
| 117 | `gilgamesh` | Gilgamesh and Aga 𒇽𒆥𒄄𒀀𒀝𒂵 | `Gilgamesz i Aga 𒇽𒆜𒄄𒀀”𒄵` | `Gilgamesz i Aga 𒇽𒆥𒄄𒀀𒀝𒂵` | **Corrupted Sumerian cuneiform** (copied `gemini` hallucination + stray `”`) |
| 151 | `ur3` | Ur III Dynasty 𒋀𒀕𒆠 | `III dynastia z Ur 𒄣𒅁𒇕` | `III dynastia z Ur 𒋀𒀕𒆠` | **Corrupted Sumerian cuneiform** (copied `gemini` hallucination) |
| 152 | `hammurabi` | Hammurabi 𒄩𒄠𒈬𒊏𒁉 | `Hammurabi 𒁲𒄁𒄞𒆌𒄊𒁉` | `Hammurabi 𒄩𒄠𒈬𒊏𒁉` | **Corrupted Sumerian cuneiform** (copied `gemini` hallucination) |
| 222 | `Ruth` | Ruth | `Litość` | `Rut` | Homonym blunder ("ruth/pity" instead of biblical **Rut**) |
| 226 | `Job` | Job | `Stanowisko` | `Hiob` | Homonym blunder ("job/position" instead of **Hiob**) |
| 244 | `Lot` | Lot | `Działka` | `Lot` | Homonym blunder ("plot of land" instead of **Lot**) |
| 265 | `Benjamin` | Benjamin | `Benzoes` | `Beniamin` | MT hallucination ("benzoin" instead of **Beniamin**) |
| 278 | `Basemath` | Basemath | `Matematyka bazowa` | `Basemat` | Split `Base`+`math` ("base mathematics"! NWT Gen 36:3: **Basemat**) |
| 292 | `Amalek` | Amalek | `Amalekici` | `Amalek` | Plural demonym ("Amalekites") instead of the patriarch **Amalek** |
| 302 | `Tema` | Tema | `Temat` | `Tema` | Homonym blunder ("topic/theme" instead of **Tema**, Gen 25:15) |
| 315 | `Ham` | Ham | `Szynka` | `Cham` | Homonym blunder ("pork ham" instead of Noah's son **Cham**) |
| 452 | `daniel2_8` | Rules over Israel | `Zasady nad Izraelem` | `Panuje nad Izraelem` | Noun `"Zasady"` ("principles/rules") instead of verb **Panuje** ("rules") |
| 509 | `southern-song_c` | Southern Song | `Pieśń południowa` | `Południowa dynastia Song` | `"Song"` translated as music (`Pieśń`) instead of Chinese **Song** dynasty |
| 510 | `northern-song_c` | Northern Song | `Pieśń Północna` | `Północna dynastia Song` | `"Song"` translated as music (`Pieśń`) instead of Chinese **Song** dynasty |

---

## 2. Severe Google Translate & Historical Blunders

| Line | Key | English | Current `text` | Proposed Fix | Issue |
|---:|---|---|---|---|---|
| 36 | `circumcision` | Circumcision issue at Antioch, conference in Jerusalem c. 49 C.E. | `Kwestia obrzezania w Antiochii, sobór w Jerozolimie ok. 49 r. n.e.` | `Kwestia obrzezania w Antiochii, narada w Jerozolimie ok. 49 r. n.e.` | Catholic term `sobór` ("ecumenical council"); JW Polish (`jw.org/pl`, Acts 15) uses **`narada w Jerozolimie`** |
| 81 | `10plagues` | 1513 B.C.E. Egypt receives 10 plagues | `1513 r. p.n.e. Egipt dotykają 10 plag` | `1513 r. p.n.e. na Egipt spada 10 plag` *(or `Egipt dotyka 10 plag`)* | Polish agreement error: `10 plag` requires 3rd sg. neuter verb (`dotyka`/`spada`), not plural `dotykają` |
| 86 | `king_north` | Seleucus I Nicator (v5) Syria to Antiochus III (v10) and Seleucus IV (v18, 19) down to Octavian (v20) and Tiberius (v21-24) | `Od Seleukosa I Nikatora (w.5), Syria, do Antiocha III (w.10) i Seleukosa IV (w.18, 19), aż po Oktawiana (w.20) i Tyberiusza (w.21-24)` | `Seleukos I Nikator (w. 5), Syria, do Antiocha III (w. 10) i Seleukosa IV (w. 18, 19), aż po Oktawiana (w. 20) i Tyberiusza (w. 21-24)` | Stray `Od` forces genitive on first ruler; missing space in `(w.5)`/`(w.10)`/`(w.18, 19)`/`(w.20)`/`(w.21-24)` |
| 88 | `king_south` | Ptolemy I, II, III, IV (v11, 12), V (v15, 16) to the Battle of Actium 31 B.C.E. | `Ptolemeusz I, II, III, IV (w.11, 12), V (w.15, 16) do bitwy pod Akcjum w 31 r. p.n.e.` | `Ptolemeusz I, II, III, IV (w. 11, 12), V (w. 15, 16) do bitwy pod Akcjum w 31 r. p.n.e.` | Missing space after `w.` in verse citations `(w.11, 12)`, `(w.15, 16)` |
| 92 | `king_north2` | Germany with Emperor William I 1871 (v28), 1914 (v29), 1935 (v30b), 1939 (v31a) | `Niemcy z cesarzem Wilhelmem I w 1871 (w.28), 1914 (w.29), 1935 (w.30b), 1939 (w.31a)` | `Niemcy z cesarzem Wilhelmem I w 1871 r. (w. 28), 1914 r. (w. 29), 1935 r. (w. 30b), 1939 r. (w. 31a)` | Missing `r.` after bare years + missing space in `(w.28)`–`(w.31a)` |
| 95 | `king_north5` | Russia since 2017 (w20 May) | `Rosja od 2017 (w20 maja)` | `Rosja od 2017 r. (w20.05)` | JW Polish *Watchtower* citation format is **`w20.05`** (verified on `jw.org/pl`), not literal `w20 maja`; missing `r.` after `2017` |
| 132 | `Angloamerica2` | The Anglo-American World Power is symbolized by the feet of iron mixed with clay in the prophecy in Daniel 2:33, 41-43 | `Anglo-Ameryka jest symbolizowana przez stopy z żelaza zmieszanego z gliną w proroctwie z Daniela 2:33, 41-43` | `Anglo-amerykańska potęga światowa jest symbolizowana przez stopy z żelaza zmieszanego z gliną w proroctwie z Daniela 2:33, 41-43` | Dropped `"World Power"` (compare L90 & L455 `anglo-amerykańska potęga światowa`) |
| 137 | `sheep_goat` | Earth’s inhabitants are judged, separating sheep and goats (Matthew 25:31-33) | `Mieszkańcy ziemi są sądzeni, oddzielenie owiec od kozłów (Mateusza 25:31-33)` | `Mieszkańcy ziemi są sądzeni, oddzielenie owiec od kóz (Mateusza 25:31-33)` | Verified Polish NWT Matthew 25:32 uses **`owiec od kóz`** ("goats"), not `kozłów` ("he-goats") |
| 171 | `aleppo_codex` | Aleppo Codex c. 920 | `Kodeks aleppijski, ok. 920` | `Kodeks z Aleppo, ok. 920` | Non-standard adjective `aleppijski`; Polish standard is **`Kodeks z Aleppo`** |
| 282 | `Shammah` | Shammah | `Schammah` | `Szamma` | German `Sch-` spelling left in; Polish NWT (Gen 36:13) uses **`Szamma`** |
| 337 | `Joktan` | Joktan | `Dżoktan` | `Joktan` | Anglicized pronunciation `Dż-`; Polish NWT (Gen 10:25) uses **`Joktan`** |
| 355 | `Cush_fn` | 7) Ethiopians [Cushites]: 2 Kings 19:9 | `7) Etiopski [Kuszyta]: 2 Królów 19:9` | `7) Etiopczycy [Kuszyci]: 2 Królów 19:9` | Singular adjective `Etiopski` + singular `Kuszyta` instead of plural demonyms |
| 375 | `Jabal` | Jabal | `Dżabal` | `Jabal` | Anglicized pronunciation `Dż-`; Polish NWT (Gen 4:20) uses **`Jabal`** |
| 400 | `Jehoahaz2` | Jehoahaz | `Jeoahaz` | `Jehoachaz` *(or `Joachaz` — see Sec. 4)* | Typo `Jeo-` carried over from old key `Jeoahaz` |
| 500 | `Galba-Otho-Vitellius` | Galba, Otho and Vitellius (Year of the Four Emperors) | `Galba, Otho i Witeliusz (Rok czterech cesarzy)` | `Galba, Oton i Witeliusz (Rok czterech cesarzy)` | Standard Polish name for Roman Emperor Otho is **`Oton`** |
| 504 | `oxyrhynchus` | Oxyrhynchus Papyri | `Papirusy Oxyrhynchus` | `Papirusy z Oksyrynchos` | Untranslated Latin/English `Oxyrhynchus` |
| 513 | `Galileo` | Galileo Galilei | `Galileusz Galilei` | `Galileusz` *(or `Galileo Galilei`)* | Awkward hybrid combining Latinized `Galileusz` with surname `Galilei` |
| 516 | `western-zhou_c` | Western Zhou | `Zachodni Zhou` | `Zachodnia dynastia Zhou` *(or `Zachodnie Zhou`)* | Masculine `Zachodni Zhou` reads as an individual person instead of a dynasty (compare L159 `zachodniej dynastii Zhou`) |
| 517 | `eastern-zhou_c` | Eastern Zhou | `Wschodni Zhou` | `Wschodnia dynastia Zhou` *(or `Wschodnie Zhou`)* | Same as L516 |
| 518 | `western-han_c` | Western Han | `Zachodni Han` | `Zachodnia dynastia Han` *(or `Zachodnie Han`)* | Same as L516 |
| 519 | `eastern-han_c` | Eastern Han | `Wschodni Han` | `Wschodnia dynastia Han` *(or `Wschodnie Han`)* | Same as L516 |
| 539 | `vandals_c` | Vandals | `Wandale` | `Wandalowie` | `Wandale` in Polish = modern vandals/hooligans; the Germanic people is **`Wandalowie`** (matching L172 `Wandalów`) |
| 540 | `lombard_c` | Lombard Kingdom | `Królestwo Lombardów` | `Królestwo Longobardów` | Early medieval kingdom (568–774) in Polish historiography is **`Królestwo Longobardów`** (`Lombard` = pawnshop / modern Lombardy) |

---

## 3. Untranslated English, Footnotes (`*_fn`) & Foreign Proper Names

### A. Untranslated or Half-Translated Biblical & Historical Names (50 rows)

Verified against JW Polish *Przekład Nowego Świata* (2018 edition, `jw.org/pl`) for Genesis 4, 5, 10, 11, 22, 25, 36, 46, Judges, Kings, and Chronicles:

| Line | Key | English | Current `text` | Proposed Fix (Polish NWT) | Issue |
|---:|---|---|---|---|---|
| 182 | `Seth` | Seth | `Seth` | `Set` | Untranslated English |
| 184 | `Kenan` | Kenan (Cainan) | `Kenan (Cainan)` | `Kenan (Kainan)` | English `Cainan` |
| 187 | `Enoch` | Enoch | `Enoch` | `Henoch` | Untranslated English |
| 229 | `caleb2` | Caleb | `Caleb` | `Kaleb` | Untranslated English |
| 233 | `persia2` | Persia | `Persia` | `Persja` | Untranslated English |
| 249 | `Leah` | Leah | `Leah` | `Lea` | Untranslated English |
| 250 | `Rachel` | Rachel | `Rachel` | `Rachela` | Untranslated English |
| 252 | `Zilpah` | Zilpah | `Zilpah` | `Zilpa` | Untranslated English |
| 253 | `Reuben` | Reuben | `Reuben` | `Ruben` | Untranslated English |
| 259 | `Dinah` | Dinah | `Dinah` | `Dina` | Untranslated English |
| 269 | `Asher` | Asher | `Asher` | `Aszer` | Untranslated English |
| 270 | `Milcah1` | Uz, Buz, Kemuel, | `Uz, Buz, Kemuel,` | `Uc, Buc, Kemuel,` | Polish NWT Gen 22:21 uses `Uc, Buc` (`Uz, Buz` are English) |
| 271 | `Milcah2` | Chesed, Hazo, | `Chesed, Hazo,` | `Kesed, Chazo,` | Untranslated English |
| 272 | `Milcah3` | Pildash, Jidlaph | `Pildasz, Jidlaph` | `Pildasz, Jidlaf` | Half-translated (`-ph` → `-f`, Gen 22:22) |
| 273 | `Tebah` | Tebah | `Tebah` | `Tebach` | Untranslated English (Gen 22:24) |
| 274 | `Gaham` | Gaham | `Gaham` | `Gacham` | Untranslated English (Gen 22:24) |
| 275 | `Tahash` | Tahash | `Tahasz` | `Tachasz` | Half-translated (`Tachasz` in Gen 22:24) |
| 277 | `Mahalath` | Mahalath/ | `Mahalath/` | `Mahalat/` | Untranslated English |
| 280 | `Nahath` | Nahath | `Nahath` | `Nachat` | Untranslated English |
| 281 | `Zerah` | Zerah | `Zerah` | `Zerach` | Untranslated English |
| 283 | `Mizzah` | Mizzah | `Mizzah` | `Mizza` | Untranslated English |
| 284 | `Adah` | Adah | `Adah` | `Ada` | Untranslated English |
| 288 | `Zepho` | Zepho | `Zepho` | `Zefo` | Untranslated English (Gen 36:11) |
| 291 | `Korah_Gatam` | Korah, Gatam | `Korah, Gatam` | `Korach, Gatam` | Untranslated `Korah` (L290 above already has `Korach`) |
| 293 | `Oholibamah` | Oholibamah | `Oholibamah` | `Oholibama` | Untranslated English (Gen 36:2) |
| 294 | `Jeush` | Jeush | `Jeush` | `Jeusz` | Untranslated English (Gen 36:5) |
| 300 | `Dumah_Massa` | Dumah, Massa | `Dumah, Massa` | `Duma, Massa` | Untranslated `Dumah` (Gen 25:14) |
| 301 | `Hadad` | Hadad | `Hadad` | `Chadad` | Polish NWT Gen 25:15 uses `Chadad` |
| 304 | `Naphish` | Naphish | `Naphish` | `Nafisz` | Untranslated English (Gen 25:15) |
| 305 | `Kedemah` | Kedemah | `Kedemah` | `Kedma` | Polish NWT Gen 25:15 uses `Kedma` |
| 311 | `Ishbak` | Ishbak | `Iszbak` | `Jiszbak` | Polish NWT Gen 25:2 uses `Jiszbak` |
| 318 | `Heth` | Heth | `Heth` | `Chet` | Untranslated English (Gen 10:15) |
| 323 | `Arkite` | Arkite | `Arkite` | `Arkita` | Untranslated English (Gen 10:17 `Arkitów`) |
| 324 | `Sinite` | Sinite | `Sinit` | `Synyta` | Half-translated (Gen 10:17 `Synitów`) |
| 325 | `Arvadite` | Arvadite | `Arwadyt` | `Arwadyta` | Missing `-a` (Gen 10:18 literally `Arwadyta`) |
| 326 | `Zemarite` | Zemarite | `Zemaryt` | `Cemaryta` | Polish NWT Gen 10:18 `Cemarytów` |
| 328 | `Cush` | Cush | `Cush` | `Kusz` | Untranslated English (compare L355 `[Kuszyta]`) |
| 330 | `Mizraim` | Mizraim | `Mizraim` | `Micraim` | Untranslated English (Gen 10:6 `Micraim`) |
| 331 | `Casluh` | Casluh | `Casluh` | `Kasluch` | Untranslated English (Gen 10:14 `Kasluchim`) |
| 339 | `Sheleph` | Sheleph | `Szeleph` | `Szelef` | Half-translated (`-ph` → `-f`) |
| 340 | `Hazarmaveth` | Hazarmaveth | `Hazarmaveth` | `Chasarmawet` | Untranslated English (Gen 10:26) |
| 341 | `Jerah` | Jerah | `Jerah` | `Jerach` | Untranslated English (Gen 10:26) |
| 344 | `Diklah_Obal` | Diklah, Obal | `Diklah, Obal` | `Dikla, Obal` | Untranslated `Diklah` (Gen 10:27) |
| 347 | `Havilah` | Havilah | `Hawila` | `Chawila` | Polish NWT Gen 10:7, 29 uses `Chawila` |
| 373 | `Mehujael` | Mehujael | `Mehujael` | `Mechujael` | Untranslated English (Gen 4:18) |
| 374 | `Methushael` | Methushael | `Matuszael` | `Metuszael` | Polish NWT Gen 4:18 uses `Metuszael` |
| 377 | `Zillah` | Zillah | `Zillah` | `Cylla` | Untranslated English (Gen 4:19 NWT `Cylla`) |
| 378 | `Tubal-cain` | Tubal-cain | `Tubal-kain` | `Tubal-Kain` | Polish NWT Gen 4:22 capitalizes `Tubal-Kain` |
| 381 | `Abijah` | Abijah (Abijam) | `Abijah (Abijam)` | `Abiasz (Abijam)` | Untranslated `Abijah` |
| 422 | `Pekahiah` | Pekahiah | `Pekahiah` | `Pekachiasz` | Untranslated English (2 Kings 15:23) |

*(Note: `L424 Hoshea` and `L425 Hosea` are both legitimately **`Ozeasz`** in Polish NWT — not a duplicate bug. Verified via `jw.org/pl` for 2 Kings 17:1 and Hosea 1:1. Also `L369 Gibeon` is legitimately **`Gibeon`** in Polish NWT Joshua 9:3.)*

### B. Footnotes Cluster (`*_fn`, L349–L369) — Book Name Case & Abbreviations (8 rows)

All other Bible book citations in `dictionary_pl.csv` use the **full genitive** Polish NWT book name (e.g., `Rodzaju`, `Jozuego`, `1 Kronik`, `2 Królów`, `1 Samuela`, `Powtórzonego Prawa`, `Daniela`, `Ezechiela`). Eight footnote lines mix in **nominative** forms or the abbreviation **`Lb`**:

| Line | Key | Current `text` | Proposed Fix | Issue |
|---:|---|---|---|---|
| 351 | `Aram_fn` | `3) Aramejczycy: Ozeasz 12:12` | `3) Aramejczycy: Ozeasza 12:12` | Nominative `Ozeasz` → genitive **`Ozeasza`** |
| 352 | `Elam_fn` | `4) Elamici: Ezdrasz 4:9` | `4) Elamici: Ezdrasza 4:9` | Nominative `Ezdrasz` → genitive **`Ezdrasza`** |
| 353 | `Asshur_fn` | `5) Asyryjczycy: Ezechiel 27:23` | `5) Asyryjczycy: Ezechiela 27:23` | Nominative `Ezechiel` → genitive **`Ezechiela`** (matching L45) |
| 356 | `Edom_fn` | `8) Edomici: Lb 20:14-17` | `8) Edomici: Liczb 20:14-17` | Abbreviated **`Lb`** → full **`Liczb`** |
| 359 | `Midian_fn` | `11) Midianici: Lb 31:2, 3` | `11) Midianici: Liczb 31:2, 3` | Abbreviated **`Lb`** → full **`Liczb`** |
| 361 | `Teman_fn` | `13) Temanici: Hiob 42:7` | `13) Temanici: Hioba 42:7` | Nominative `Hiob` → genitive **`Hioba`** |
| 362 | `Sidon_fn` | `14) Sydończycy: Zachariasz 9:2` | `14) Sydończycy: Zachariasza 9:2` | Nominative `Zachariasz` → genitive **`Zachariasza`** |
| 368 | `Amorite_fn` | `19) Amoryci: Sędziowie 6:10` | `19) Amoryci: Sędziów 6:10` | Nominative `Sędziowie` → NWT **`Sędziów`** |

*(Also see L355 `Cush_fn` in Section 2 and L367 `Ishmael_fn` in Section 4.)*

---

## 4. Era / Circa / Verse Markers & JW Polish NWT Consistency

### A. Era Markers (`p.n.e.` / `n.e.` vs. `r. p.n.e.` / `r. n.e.`)
Verified on `jw.org/pl` (*Przekład Nowego Świata* 2018, **Dodatek B9** *„Potęgi światowe z posągu z Księgi Daniela”*):
- JW Polish Appendix B9 uses **`p.n.e.`** and **`n.e.`** without `r.` (`607 p.n.e.`, `539 p.n.e.`, `537 p.n.e.`, `331 p.n.e.`, `63 p.n.e.`, `70 n.e.`, `1914–1918 n.e.`).
- **14 active rows** (L5 `p.n.e.`, L6 `n.e.`, L457–L463 Daniel 2 chart, L466–L470 Chinese dynasties & 430 years) already match **`p.n.e.` / `n.e.`**.
- **63 active rows** (L4, L13–L15, L20–L21, L25–L27, L29, L35–L49, L51, L57, L59, L73–L76, L78, L80–L81, L83, L85, L88, L105–L116, L120–L125, L129–L130, L148, L158–L159, L161–L162) use **`r. p.n.e.` / `r. n.e.`**, including date ranges where singular `r.` is awkward in Polish (e.g., `1593–1473 r. p.n.e.`, `ok. 47-48 r. n.e.`, `ok. 563-483 r. p.n.e.`). Dropping `r.` in ranges—or everywhere for compact timeline parity with Appendix B9—is asked in **PL-2**.

### B. Circa (`ok.`) & Verse Markers (`(w. 5)`)
- Circa markers are already consistently **`ok.`** across the file (no broken `c.` or `ch.` remains).
- Verse markers `(w.5)`–`(w.31a)` in L86, L88, L92 need a space after the period: **`(w. 5)`**, **`(w. 11, 12)`**, **`(w. 28)`**, **`(w. 30b)`**, etc. (flagged in Section 2).

### C. Bible Book Name Consistency (8 rows)
- **L435–L439** (`Babylon`–`Angloamerica`): Use `Księga Daniela 2:32...`, whereas L24, L29, L84, L85, L94, L132, L163, L164, L179 all use concise **`Daniela ...`** (matching English `Daniel ...`). Recommend standardizing L435–L439 to **`Daniela ...`**.
- **L80 `moses_escape` & L83 `affliction`**: Use **`Dzieje 7:23`** / **`Dzieje 7:6`**, whereas **L465 `affliction2`** uses **`Dzieje Apostolskie 7:6`**. Standardize all three to either `Dzieje` (compact) or `Dzieje Apostolskie` (official NWT title).

### D. 2018 Polish NWT vs. Traditional / 1997 Proper Names (12 rows — see PL-4)

| Line | Key | English | Current `text` (Traditional/1997) | Official 2018 Polish NWT (`jw.org/pl`) |
|---:|---|---|---|---|
| 188 | `Methuselah` | Methuselah | `Matuzalem` | `Metuszelach` |
| 262 | `Ishmael` | Ishmael | `Izmael` | `Ismael` *(note L83 `affliction` also has `Izmael`)* |
| 367 | `Ishmael_fn` | 18) Ishmaelites: Genesis 37:27 | `18) Izmaelici: Rodzaju 37:27` | `18) Ismaelici: Rodzaju 37:27` |
| 383 | `Jehoshaphat` | Jehoshaphat | `Jozafat` | `Jehoszafat` |
| 384 | `Jehoram2` | Jehoram | `Jehoram` | `Joram` *(or `Jehoram`; inconsistent with `Joasz`/`Joachaz`)* |
| 387 | `Jehoash` | Jehoash | `Joasz` | `Jehoasz` *(L402 already uses `Jehoasz`!)* |
| 398 | `Jehoram` | Jehoram | `Jehoram` | `Joram` *(or `Jehoram`)* |
| 401 | `JehoahazJehoash` | Jehoahaz and Jehoash | `Joachaz i Joasz` | `Jehoachaz i Jehoasz` |
| 415 | `Jehoahaz` | Jehoahaz | `Joachaz` | `Jehoachaz` |
| 416 | `Jehoiakim` | Jehoiakim | `Jojakim` | `Jehojakim` *(2 Kings 23:34–24:6)* |
| 417 | `Jehoiachin` | Jehoiachin | `Jehojachin` | `Jehojachin` *(consistent with NWT; listed here for `Jojakim`/`Jehojachin` contrast)* |
| 445 | `daniel2_1` | King Nebuchadnezzar | `Król Nabuchodonozor` | `Król Nebukadneccar` |

---

## 5. Grammar, Capitalization, Bare Years & Typography

1. **Bare years after Polish prepositions `w`, `od`, `po` without `r.` (17 rows not already listed above, plus L92, L95, L4, L29, L49, L73):**
   In Polish, `w 1844` or `od 1914` without `r.` (or `roku`) is an unidiomatic anglicism:
   - L52 `gutenberg`: `wydrukowana w 1455` → `wydrukowana w 1455 r.`
   - L53 `erasmus`: `w 1516` → `w 1516 r.`
   - L55 `tyndale`: `w 1536` → `w 1536 r.`
   - L56 `king_james`: `w 1611` → `w 1611 r.`
   - L60 `columbus`: `w 1492` → `w 1492 r.`
   - L61 `declaration_independence`: `w 1776` → `w 1776 r.`
   - L62 `tischendorf`: `w 1844` → `w 1844 r.`
   - L65 `watchtower`: `w 1879` → `w 1879 r.`
   - L66 `jehovahs_witnesses`: `w 1931` → `w 1931 r.`
   - L67 `gilead_school`: `1 lutego 1943` → `1 lutego 1943 r.`
   - L68 `new_world_translation1`: `18 czerwca 1960` → `18 czerwca 1960 r.`
   - L69 `new_world_translation2`: `w 2013` → `w 2013 r.`
   - L90 `king_south2`: `w 1870, ... od 1914` → `w 1870 r., ... od 1914 r.`
   - L99 `notre-dame`: `w 1163-1260` → `w latach 1163–1260`
   - L144 `holy_roman_empire_c`: `po 1512` → `po 1512 r.`
   - L180 `timeline_created`: `stworzona w 2023, ... i w ostatnich 125 000 lat` → `stworzona w 2023 r., ... i w ciągu ostatnich 125 000 lat`

2. **Hebrew month capitalization (`nisan`, `ziw`) & date commas (4 rows):**
   - L14 `temple1`: `Nisan 1513 r. p.n.e. do Ziw 1034 r. p.n.e.` → `Od nisan 1513 p.n.e. do ziw 1034 p.n.e.` *(or `Nisan 1513 r. p.n.e. do ziw 1034 r. p.n.e.`)* — Polish months are lowercase (`ziw` verified in NWT Appendix B15).
   - L25 `jesus_service`: `14 Nisan` → `14 nisan` (verified in `jw.org/pl` `nwtsty`).
   - L42 `event_exodus`: `14 Nisan` → `14 nisan`.
   - L161 `tres_zapotes`: `3 września, 32 r. p.n.e.` → `3 września 32 r. p.n.e.` (no comma between month and year in Polish).

3. **Number formatting, typography & naming polish (24 rows):**
   - L3 `pdf_title`: `6000 lat` → `6 000 lat` (optional Polish thousands space; compare L180 `125 000 lat`).
   - L41 `rome2`: `2 Listu do Tymoteusza` → `2 Tymoteusza` *(or keep `2 Listu do Tymoteusza` — note Polish NWT cites `2 Tymoteusza`)*.
   - L106, L108–L112, L118, L135, L145, L159, L166, L170, L172, L175–L177: standard Polish en-dashes `–` for year ranges where mixed with `-` (e.g., `1861-1865`, `1346-1353`, `581-618`, `ok. 484 – 425` with spaces vs `384–322`), and L135 `QfR 26/2, 25/11` (keep `QfR` or localize to `Pytania czytelników`? Kept as reference code unless localized).
   - L514 `Newton`: `Izaak Newton` → `Isaac Newton` (standard Polish encyclopedic spelling; `Izaak` is archaic).
   - L522–L523 `northern-dynasties_c` / `southern-dynasties_c`: `Dynastie północne` / `Dynastie południowe` (already good lowercase adjectives, consistent!).
   - L525 `byzantine_empire_c`, L526 `ottoman_empire_c`, L529 `gupta_empire_c`, L538 `seljuk_empire_c`: Polish orthography capitalizes all words in official state names (`Cesarstwo Bizantyjskie`, `Imperium Osmańskie`) or uses lowercase adjectives for historical realms (`Cesarstwo bizantyjskie`, `Imperium osmańskie`, `Imperium seldżuckie`). Currently L145 (`Imperium Mongolskie`), L525, L526, L538 capitalize the adjective while L522–L523, L62, L71–L73 (`Kodeks synajski`) use lowercase. *(Keep consistent capitalization convention.)*

*(Note: L19 `age_kings` = `lat` paired with L50 `became_king` = `zostaje królem w wieku` is an intentional Polish grammatical template (`zostaje królem w wieku X lat`) and must NOT be modified.)*

---

## Questions Before Applying Changes

- **PL-1 (Unambiguous Critical, MT & Untranslated Name Fixes):** Apply all unambiguous fixes in Sections 1–3 & 5 (restore the 3 corrupted cuneiform strings in L117/L151/L152; fix the 11 homonym blunders like `Szynka`/`Litość`/`Stanowisko`/`Działka`/`Benzoes`/`Matematyka bazowa`/`Temat`/`Pieśń`/`Zasady`; fix `sobór`→`narada` L36, `dotykają` L81, `kozłów`→`kóz` L137, `Wandale`→`Wandalowie` L539, `Królestwo Lombardów`→`Królestwo Longobardów` L540, `Papirusy z Oksyrynchos` L504, `Kodeks z Aleppo` L171, `Galileusz` L513, `Oton` L500, `Szamma` L282, `Joktan`/`Jabal`; translate all 50 untranslated/half-translated proper names; fix the 8 footnote book names; add `r.` to bare years and spaces to `(w. 5)` and lowercase `nisan`/`ziw`)?
- **PL-2 (Era Marker Format — `p.n.e.` / `n.e.` vs. `r. p.n.e.` / `r. n.e.`):** Official JW Polish *NWT* Appendix B9 (`jw.org/pl`) and lines L5–L6, L457–L470 use **`p.n.e.` / `n.e.`** (without `r.`), while 63 prose/range rows currently use `r. p.n.e.` / `r. n.e.` (including awkward singular `r.` on multi-year spans like `1593–1473 r. p.n.e.`). Should we standardize **all** era markers to **`p.n.e.` / `n.e.`** (matching Appendix B9), or keep `r. p.n.e.` / `r. n.e.` for single-year prose dates and drop `r.` only on year ranges (`1593–1473 p.n.e.`)?
- **PL-3 (Bible Book Citation Style):** Standardize `Księga Daniela` (L435–L439) to concise **`Daniela`** (matching L24, L29, L84, L85, L94, L132, L163–164, L179), and unify `Dzieje` (L80, L83) vs. `Dzieje Apostolskie` (L465) to **`Dzieje`** (or **`Dzieje Apostolskie`**)?
- **PL-4 (2018 Polish NWT vs. Traditional Biblical Names):** For the 12 rows where older Polish/1997 usage diverges from the revised 2018 Polish NWT (`jw.org/pl`), should we standardize to the **2018 Polish NWT** forms (`Metuszelach`, `Ismael`/`Ismaelici`, `Jehoszafat`, `Jehoasz`, `Jehoachaz`, `Jehojakim`, `Król Nebukadneccar`)?
