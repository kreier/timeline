# Audit & Proposed Fixes for `db/dictionary_fr.csv` (Branch `6.12`)

## Applied Status (2026-12-01, branch `6.12`)
- **Applied:** 90 active rows updated in `text` column; `deprecated` rows untouched.
- **Confirmed conventions:**
  - Standardized circa (`c.`, `c `, `ch.`, `vers.`, `vers`) to compact **`v.`** and verse markers `(v5)` → **`(v. 5)`**.
  - Standardized era markers (`CE`, `après JC`, `avant JC`, `av.n.è`, `av. J.-C.`, `n. è.`) to **`av. n. è.`** / **`de n. è.`**.
  - Standardized JW French NWT book names: `Ésaïe` → **`Isaïe`** and `Apocalypse` / `« révélation »` → **`Révélation`**.

## Summary of Findings

Out of 539 active translatable rows in [dictionary_fr.csv](../dictionary_fr.csv), 149 are marked `checked=True` (including core eras `av. n. è.` / `de n. è.`, biblical names, and timeline boxes). Across the remaining unchecked prose, historical entries, footnotes, and era/circa strings, **~85 active rows** contain Google Translate artifacts, missing era markers, dropped names, untranslated English words, broken `c.`/`(v5)` abbreviations, and JW French NWT inconsistencies:

| Issue Category | Affected Active Rows | Examples |
|---|---:|---|
| **Critical factual, dropped-content & missing-era bugs** | 5 | `Barak` (L208): **dropped Débora et Jaël**; `event_temple_rebuilt` (L46, `en 515`) & `event_jerusalem_rebuilt` (L47, `en 455`): **dropped `av. n. è.`**; `wu-zhou` (L127): `Wu Zetian` (empress name instead of dynasty `Wu Zhou`); `Schammah` (L282): German `Sch-` spelling left in instead of French NWT `Shamma` |
| **Severe Google Translate blunders** | 13 | `69weeks` (L15): **`Jésus baptisa`** (active voice = "Jesus baptized [someone]"!); `cornelius` (L59): **`Corneille s'est baptisé`** (reflexive = "baptized himself"!); `jesus_service` (L25): **`service auprès de Jésus, exécutées`** ("serving Jesus" + fem. pl. participle agreeing with *années*!); `timespan_judges2` (L22): **`L'heure des juges`** ("Hour of the judges"); `infliction`/`infliction1` (L83, L101): **`d'infliction`** (Anglicism → `d'affliction`); `Herodotus`/`Plato`/`Josephus` (L106, L110, L112): **`ch.`** ("chapitre"!) hallucinated for `c.`; `Pythagoras`/`Socrates` (L109, L111): bogus period on **`vers.`**; `Angloamerica2` (L132): **`L'Anglo-Américain`** (a person → `La puissance anglo-américaine`); `sheep_goat` (L137): `moutons` → biblical `brebis`; `king_south` (L88): `à la bataille` → `jusqu'à la bataille` |
| **Untranslated English, footnotes (`*_fn`), & foreign proper names** | 21 | `exile2` (L28): **`Exile`**; 14 footnotes (L350–L369) with English **`Canaanites`**, **`Arameans`**, **`Elamites`**, **`Edomites`**, **`Midianites`**, **`Amalekites`**, **`Temanites`**, **`Cushite`**, **`Joshua`**, **`Ezra`**, **`Zachariah`**, **`Gibeon`** + stray spaces in verse refs (`13: 3`); `Hijrah` (L79 → `Hégire`); `Dionysius Exiguus` (L149 → `Denys le Petit`); `Nicolaus Copernicus` (L512 → `Nicolas Copernic`); `Papyrus Oxyrhynchus` (L504 → `Papyrus d'Oxyrhynque`); `Desiderius Erasmus` (L53 → `Érasme de Rotterdam`) |
| **Inconsistent era markers, `c.`/`v.`/`vers`, verse markers & NWT naming** | ~30 | Mixed `CE` (L41), `après JC` (L73), `avant JC` (L106), `av.n.è` (L113), `av. J.-C.` (L162), `n. è.` (L463) vs. standard JW `av. n. è.` / `de n. è.`; mixed `c.` / `c ` / `v.` / `vers` / `vers.` / `ch.` across 24 rows; English `(v5)`/`(v11, 12)`/`(v28)` in L86, L88, L92; mixed `Ésaïe` (L66, L139) vs `Isaïe` (L426) and `Apocalypse` (L134, L139–141, L464) vs lowercase `« révélation »` (L74) |
| **Grammar, capitalization, missing articles & typography** | ~18 | Missing article `par Assyrie` (L44 → `par l'Assyrie`); stray periods `avant notre ère. à` (L14) & `avant notre ère. -` (L20); missing space `7 temps–` (L29); lowercase starts in L58, L60, L61, L97, L100, L148, L368; French capitalization in `Mer Morte` (L63), `empire Byzantin` (L525), `Empire Inca` (L528), `Royaume Lombard` (L540), `mérovingien`/`carolingien` (L173); inconsistent singular/plural in `Xia occidental`/`Zhou oriental` vs `Han occidentaux`/`Han orientaux` |

---

## 1. Critical Factual, Dropped-Content & Missing-Era Bugs

| Line | Key | English | Current `text` | Proposed Fix | Issue |
|---:|---|---|---|---|---|
| 46 | `event_temple_rebuilt` | Temple in Jerusalem rebuilt 515 B.C.E. | `Temple de Jérusalem reconstruit en 515` | `Temple de Jérusalem reconstruit en 515 av. n. è.` | **Dropped `av. n. è.`** |
| 47 | `event_jerusalem_rebuilt` | Jerusalem wall rebuilt 455 B.C.E. | `Mur de Jérusalem reconstruit en 455` | `Mur de Jérusalem reconstruit en 455 av. n. è.` | **Dropped `av. n. è.`** |
| 127 | `wu-zhou` | 690-705 Wu Zhou | `690-705 Wu Zetian` | `690-705 Wu Zhou` | Substituted empress's personal name (`Wu Zetian`) for dynasty name (`Wu Zhou`) |
| 208 | `Barak` | Barak, Deborah, Jael | `Barak` | `Barak, Débora, Jaël` | **Dropped Débora and Jaël** |
| 282 | `Schammah` | Schammah | `Schammah` | `Shamma` | German `Sch-` spelling left in; JW French NWT (Genèse 36:13) uses **`Shamma`** |

---

## 2. Severe Google Translate Blunders

| Line | Key | English | Current `text` | Proposed Fix | Issue |
|---:|---|---|---|---|---|
| 3 | `pdf_title` | 6,000 Years of Human History — A Timeline | `6000 ans d'histoire humaine visualisés` | `6 000 ans d'histoire humaine — Chronologie` | Outdated phrasing (`visualisés`) |
| 4 | `pdf_subject` | Timeline of human history from 4000 BCE to present | `Chronologie de l'humanité` | `Chronologie de l'histoire humaine de 4000 av. n. è. à nos jours` | Truncated (missing date span) |
| 15 | `69weeks` | Jesus baptized autumn 29 C.E. | `Jésus baptisa à l’automne 29 de notre ère.` | `Jésus baptisé à l’automne 29 de n. è.` | **Active voice `baptisa`** reads "Jesus baptized [someone]" instead of passive `baptisé` |
| 22 | `timespan_judges2` | Time of the judges | `L'heure des juges` | `Époque des juges` | Literal `"heure"` ("hour/o'clock") instead of `"Époque"` |
| 25 | `jesus_service` | 3.5 years of Jesus service, executed Nisan 14th, 33 C.E. | `3,5 années de service auprès de Jésus, exécutées le 14 Nisan 33 de notre ère.` | `3,5 ans de ministère de Jésus, exécuté le 14 nisan 33 de n. è.` | **`auprès de Jésus`** = "serving Jesus" + fem. pl. **`exécutées`** agreeing with *années* ("the years were executed"!) |
| 59 | `cornelius` | Cornelius baptized at the end of 70 weeks (Daniel 9:24) in 36 C.E. | `Corneille s'est baptisé au bout de 70 semaines (Daniel 9:24) en 36 de notre ère.` | `Corneille est baptisé à la fin des 70 semaines (Daniel 9:24) en 36 de n. è.` | **Reflexive `s'est baptisé`** = "baptized himself"! |
| 74 | `john` | John writes “revelation” while exiled on Patmos 96-98 C.E. | `Jean écrit « révélation » alors qu’il était en exil à Patmos (96-98 de notre ère).` | `Jean écrit la Révélation alors qu’il est exilé à Patmos (96-98 de n. è.)` *(or `l'Apocalypse` — see Q4)* | Lowercase literal `« révélation »` |
| 83 | `infliction` | 400 year infliction (Acts 7:6) – Ishmael 1913 B.C.E | `400 ans d'infliction (Actes 7:6) – Ismaël 1913 av. n. è.` | `400 ans d'affliction (Actes 7:6) – Ismaël 1913 av. n. è.` | **`infliction`** is an Anglicism (in French = inflicting punishment, not suffering oppression) |
| 86 | `king_north` | Seleucus I Nicator (v5) Syria to Antiochus III (v10) and Seleucus IV (v18, 19) down to Octavian (v20) and Tiberius (v21-24) | `Séleucus I Nicator (v5) de la Syrie à Antiochus III (v10) et Séleucus IV (v18, 19) jusqu'à Octavien (v20) et Tibère (v21-24)` | `Séleucos Ier Nicator (v. 5), Syrie, jusqu'à Antiochos III (v. 10) et Séleucos IV (v. 18, 19), puis Octavien (v. 20) et Tibère (v. 21-24)` | Garbled `de la Syrie à Antiochus III`; missing ordinal `Ier`; raw English `(v5)` |
| 88 | `king_south` | Ptolemy I, II, III, IV (v11, 12), V (v15, 16) to the battle Actium 31 B.C.E. | `Ptolémée I, II, III, IV (v11, 12), V (v15, 16) à la bataille d'Actium 31 avant notre ère.` | `Ptolémée Ier, II, III, IV (v. 11, 12), V (v. 15, 16) jusqu'à la bataille d'Actium en 31 av. n. è.` | `à la bataille` ("at the battle") instead of `jusqu'à la bataille`; missing ordinal `Ier`; raw `(v11, 12)` |
| 101 | `infliction1` | 400 year infliction | `400 ans d'infliction` | `400 ans d'affliction` | Same Anglicism as L83 |
| 106 | `Herodotus` | Herodotus c. 484 – c. 425 BC, writes The Histories | `Hérodote c. 484 – ch. 425 avant JC, écrit Les Histoires` | `Hérodote v. 484 – v. 425 av. n. è., écrit Les Histoires` | **`ch.`** ("chapitre"!) hallucinated for `c.`; `avant JC` → `av. n. è.` |
| 109 | `Pythagoras` | Pythagoras c. 570 – c. 495 BC | `Pythagore v. 570 – vers. 495 av. n. è.` | `Pythagore v. 570 – v. 495 av. n. è.` | Bogus period on `vers.` (not an abbreviation) + mixed `v.`/`vers.` |
| 110 | `Plato` | Plato c. 427 – c. 348 BC | `Platon c. 427 – ch. 348 av. n. è.` | `Platon v. 427 – v. 348 av. n. è.` | **`ch.`** hallucinated for `c.` |
| 111 | `Socrates` | Socrates c. 470 – c. 399 BC | `Socrate c. 470 – vers. 399 av. n. è.` | `Socrate v. 470 – v. 399 av. n. è.` | Bogus `vers.` + mixed `c.`/`vers.` |
| 112 | `Josephus` | Josephus c. 37 – c. 100 C.E. | `Josèphe c. 37 – ch. 100 de n. è.` | `Josèphe v. 37 – v. 100 de n. è.` | **`ch.`** hallucinated for `c.` |
| 132 | `Angloamerica2` | Anglo-American is symbolized by the feet of iron mixed with clay in the prophecy in Daniel 2:33, 41-43 | `L'Anglo-Américain est symbolisé par des pieds de fer mélangés à de l'argile dans la prophétie de Daniel 2:33, 41-43.` | `La puissance anglo-américaine est symbolisée par les pieds de fer mêlé d'argile dans la prophétie de Daniel 2:33, 41-43` | `L'Anglo-Américain` = an individual person; `des pieds` → `les pieds` |
| 137 | `sheep_goat` | Earth’s inhabitants are judged, separating sheep and goats (Matthew 25:31-33) | `Les habitants de la Terre seront jugés en séparant les moutons des chèvres (Matthieu 25:31-33)` | `Les habitants de la Terre sont jugés, séparant les brebis des chèvres (Matthieu 25:31-33)` | French NWT Matthew 25:32 uses **`brebis`** (not `moutons`) |

---

## 3. Untranslated English, Footnotes (`*_fn`) & Foreign Proper Names

### A. Standalone Entries & Historical Figures

| Line | Key | English | Current `text` | Proposed Fix | Issue |
|---:|---|---|---|---|---|
| 28 | `exile2` | Exile | `Exile` | `Exil` | Untranslated English! |
| 53 | `erasmus` | Greek text of Christian Greek Scriptures published by Desiderius Erasmus of Rotterdam 1516 | `Texte grec des Écritures grecques chrétiennes publié par Desiderius Erasmus de Rotterdam 1516` | `Texte grec des Écritures grecques chrétiennes publié par Érasme de Rotterdam en 1516` | Latin/English name `Desiderius Erasmus` → French **`Érasme de Rotterdam`** |
| 73 | `leningrad_codex` | Leningrad Codex written in Cairo AD 1008 | `Codex de Leningrad écrit au Caire en 1008 après JC` | `Codex de Léningrad écrit au Caire en 1008 de n. è.` | Missing accent `Léningrad`; `après JC` → `de n. è.` |
| 76 | `buddha2` | Buddha alternatively c. 480-400 B.C.E. | `Bouddha alternativement c. 480-400 av. n. è.` | `Bouddha, ou selon une autre datation, v. 480-400 av. n. è.` *(or compact: `Bouddha, autrement v. 480-400 av. n. è.`)* | Anglicism `alternativement` (in French = "taking turns") + English `c.` |
| 79 | `hijrah` | Hijrah - Journey Mecca to Medina 16 July 622 | `Hijrah - Voyage de La Mecque à Médine 16 juillet 622` | `Hégire – Voyage de La Mecque à Médine, 16 juillet 622` | Untranslated Arabic/English `Hijrah` → French **`Hégire`** |
| 114 | `lachish_letters` | Lachish letters c. 590 B.C.E. | `Lettres de Lachish c. 590 av. n. è.` | `Lettres de Lakish v. 590 av. n. è.` | French NWT spelling is **`Lakish`** (also `c.` → `v.`) |
| 115 | `lachish_reliefs` | Lachish reliefs c. 681 B.C.E. | `Reliefs de Lachish c. 681 av. n. è.` | `Reliefs de Lakish v. 681 av. n. è.` | Same as L114 |
| 149 | `Dionysius_Exiguus` | Dionysius Exiguus, inventor of Anno Domini | `Dionysius Exiguus, inventeur d'Anno Domini` | `Denys le Petit, inventeur de l'Anno Domini` | Latin name → standard French **`Denys le Petit`** |
| 504 | `oxyrhynchus` | Oxyrhynchus Papyri | `Papyrus Oxyrhynchus` | `Papyrus d'Oxyrhynque` | Standard French name |
| 512 | `Copernicus` | Nicolaus Copernicus | `Nicolaus Copernicus` | `Nicolas Copernic` | Standard French name (matching L513 `Galilée`) |

### B. Footnotes Cluster (L349–L369)

Nearly every footnote has untranslated English demonyms/book names and/or malformed spaces after `:` in verse references (`13: 3` instead of `13:3`):

| Line | Key | Current `text` | Proposed Fix | Issues |
|---:|---|---|---|---|
| 349 | `Ham_fn` | `1) Égyptiens: Psaumes 105: 23` | `1) Égyptiens : Psaume 105:23` | Stray space `105: 23` |
| 350 | `Canaan_fn` | `2) Canaanites: Joshua 13: 3` | `2) Cananéens : Josué 13:3` | English `Canaanites`, `Joshua`, `13: 3` |
| 351 | `Aram_fn` | `3) Arameans: Osée 12:12` | `3) Araméens : Osée 12:12` | English `Arameans` |
| 352 | `Elam_fn` | `4) Elamites: Ezra 4: 9` | `4) Élamites : Esdras 4:9` | English `Elamites`, `Ezra`, `4: 9` |
| 353 | `Asshur_fn` | `5) Assyriens: Ézéchiel 27:23` | `5) Assyriens : Ézéchiel 27:23` | French colon spacing (optional consistency) |
| 354 | `Casluh_fn` | `6) Philistins: 1 Chroniques 1:12` | `6) Philistins : 1 Chroniques 1:12` | French colon spacing |
| 355 | `Cush_fn` | `7) Ethiopien [Cushite]: 2 Rois 19: 9` | `7) Éthiopiens [Koushites] : 2 Rois 19:9` | Missing accent `É`, singular, English `Cushite` (L328 uses `Koush`), `19: 9` |
| 356 | `Edom_fn` | `8) Edomites: Nombres 20: 14-17` | `8) Édomites : Nombres 20:14-17` | Missing accent `É`, `20: 14-17` |
| 357 | `Moab_fn` | `9) Moabites: Deutéronome 23: 3, 4` | `9) Moabites : Deutéronome 23:3, 4` | Stray space `23: 3, 4` |
| 358 | `Ammon_fn` | `10) Ammonites: Joshua 12: 2` | `10) Ammonites : Josué 12:2` | English `Joshua`, `12: 2` |
| 359 | `Midian_fn` | `11) Midianites: Nombres 31: 2, 3` | `11) Madianites : Nombres 31:2, 3` | English `Midianites` (L310 uses `Madian`), `31: 2, 3` |
| 360 | `Amalek_fn` | `12) Amalekites: 1 Samuel 15: 2` | `12) Amalécites : 1 Samuel 15:2` | English `Amalekites` (L292 uses `Amalec`), `15: 2` |
| 361 | `Teman_fn` | `13) Temanites: Job 42: 7` | `13) Témanites : Job 42:7` | Missing accent `é`, `42: 7` |
| 362 | `Sidon_fn` | `14) Sidoniens: Zachariah 9: 2` | `14) Sidoniens : Zacharie 9:2` | English `Zachariah`, `9: 2` |
| 363 | `Heth_fn` | `15) Hittites: Genèse 15:20` | `15) Hittites : Genèse 15:20` | French colon spacing |
| 364 | `Jebusite_fn` | `16) Jébusites: Joshua 15:63` | `16) Jébuséens : Josué 15:63` | English `Joshua`; align `Jébusites` with L319 `Jébuséen` (JW NWT uses `Jébuséens`) |
| 366 | `Lud_fn` | `17) Lydiens: 1 Chroniques 1:17` | `17) Lydiens : 1 Chroniques 1:17` | French colon spacing |
| 367 | `Ishmael_fn` | `18) Ismaélites: Genèse 37:27` | `18) Ismaélites : Genèse 37:27` | French colon spacing |
| 368 | `Amorite_fn` | `19) Amorites: juges 6:10` | `19) Amorites : Juges 6:10` | Lowercase `juges` → `Juges` |
| 369 | `Hivite_fn` | `20) Hivites [Gibeon]: Joshua 9: 3, 7` | `20) Hivites [Gabaon] : Josué 9:3, 7` | English `Gibeon` (`Gabaon`), `Joshua` (`Josué`), `9: 3, 7` |

---

## 4. Era Markers, `c.` / `v.` / `vers`, Verse Markers & JW French NWT Consistency

### A. Era Markers (`av. n. è.` / `de n. è.`)
Lines L5–L6 (`checked=True`) establish **`av. n. è.`** and **`de n. è.`** (standard JW French NWT abbreviations). Several unchecked rows still use English or secular variants:
- L41 `rome2`: `v. 65 CE` → `v. 65 de n. è.`
- L73 `leningrad_codex`: `1008 après JC` → `1008 de n. è.`
- L106 `Herodotus`: `avant JC` → `av. n. è.`
- L113 `Cicero`: `106-43 av.n.è` → `106-43 av. n. è.` (missing spaces and final period)
- L162 `joseph_jacob_reunited`: `1728 av. J.-C.` → `1728 av. n. è.`
- L463 `1914CE`: `1914-1918 n. è.` → `1914-1918 de n. è.` (missing `de`, inconsistent with L6 & L462 `70 de n. è.`)

*(Note: Long forms `avant notre ère` / `de notre ère` appear in several long prose rows like L13, L14, L20, L21, L26, L27, L35–L40, L49, L51, L77, L80, L81, L85, L145, L148 — those are grammatically valid, though shortening to `av. n. è.` / `de n. è.` in tight lines or fixing stray periods like L14/L20 is recommended.)*

### B. Circa (`c.` / `v.` / `vers`) & Verse (`(v5)`) Standardization
Currently the file mixes 6 different circa markers: `v.` (L35–41, L78, L109, L116, L171), `vers` (L75, L130, L159), `vers.` (L109, L111 — wrong!), `c.` (L51, L75–77, L106, L108, L110–112, L114–115, L120–121, L148, L166, L173), bare `c` (L108 `c 100`), and `ch.` (L106, L110, L112 — wrong!).
- **Recommended**: Standardize all circa markers to compact French **`v.`** (already used in L35–41, L78, L116, L171; e.g., `v. 405`, `v. 1600-1046 av. n. è.`, `Codex Argenteus v. 505`), or **`vers`** where space permits.
- **Verse markers** in L86, L88, L92: `(v5)` → **`(v. 5)`**, `(v10)` → **`(v. 10)`**, `(v18, 19)` → **`(v. 18, 19)`**, `(v28)` → **`(v. 28)`**, `(v30b)` → **`(v. 30b)`**, etc.

### C. JW French NWT Book Names (`Révélation` vs. `Apocalypse`, `Isaïe` vs. `Ésaïe`)
Verified on `jw.org/fr` (*Traduction du monde nouveau*):
- **`Isaïe`** is the official JW French NWT book name (already used in L426 `Isaiah`), while L66 (`jehovahs_witnesses`) and L139 (`armageddon`) currently use **`Ésaïe`**. → Recommend standardizing L66 and L139 to **`Isaïe`**.
- **`Révélation`** is the official JW French NWT book name, whereas L134, L139, L140, L141, and L464 (`checked=True`) currently use **`Apocalypse`**, and L74 uses lowercase `« révélation »`. → Recommend deciding whether to standardize all 6 rows to **`Révélation`** (matching JW French NWT) or keep **`Apocalypse`** (and update L74 accordingly).

---

## 5. Grammar, Capitalization, Missing Articles & Typography

| Line | Key | Current `text` | Proposed Fix | Issue |
|---:|---|---|---|---|
| 14 | `temple1` | `Nisan 1513 avant notre ère. à Ziv 1034 avant notre ère.` | `Nisan 1513 av. n. è. à Ziv 1034 av. n. è.` *(or remove stray period before `à`)* | Stray period after `ère.` mid-sentence! |
| 20 | `wilderness` | `Israël dans le désert, 1513 à 1473 avant notre ère. - 40 ans` | `Israël dans le désert, 1513 à 1473 avant notre ère – 40 ans` | Stray period after `ère.` before dash |
| 29 | `7times2` | `7 temps– 2 520 ans jusqu’au Royaume messianique 1914 de notre ère (Daniel 4 :23)` | `7 temps – 2 520 ans jusqu’au Royaume messianique en 1914 de n. è. (Daniel 4:23)` | Missing space before `–`; stray space in `4 :23` |
| 44 | `event_destruction_samaria` | `Destruction de Samarie 740 av. n. è. par Assyrie` | `Destruction de Samarie en 740 av. n. è. par l'Assyrie` | Missing article `l'` (`par Assyrie` → `par l'Assyrie`) |
| 58 | `ransom` | `milieu de la semaine « le sacrifice doit cesser » Daniel 9:27` | `Milieu de la semaine : « le sacrifice doit cesser » (Daniel 9:27)` | Lowercase start |
| 60 | `columbus` | `fin de la période précolombienne dans les Amériques 1492` | `Fin de la période précolombienne dans les Amériques, 1492` | Lowercase start |
| 61 | `declaration_independence` | `déclaration d'indépendance de 13 colonies en Amérique 1776` | `Déclaration d'indépendance des 13 colonies d'Amérique, 1776` | Lowercase start + `de 13` → `des 13` |
| 63 | `dead_sea_scrolls` | `Manuscrits de la Mer Morte écrits` | `Manuscrits de la mer Morte écrits` | French geography capitalization: `mer Morte` |
| 97 | `time_of_end2` | `derniers jours` | `Derniers jours` | Lowercase start (title box) |
| 100 | `babel` | `tour de Babel construite` | `Tour de Babel construite` | Lowercase start |
| 148 | `Teotihuacan` | `plus grande ville des Amériques, les pyramides sont construites c. 200 de notre ère` | `Plus grande ville des Amériques, pyramides construites v. 200 de n. è.` | Lowercase start + `c.` → `v.` |
| 159 | `xia-dynasty2` | `Vers 2070 – vers 1600 av. n. è.; ère mentionnée pour la première fois pendant la période des Zhou occidentaux` | `v. 2070 – v. 1600 av. n. è. ; ère mentionnée pour la première fois sous les Zhou occidentaux` | Semicolon spacing + cleaner phrasing |
| 173 | `francia` | `c. 481/509 – 843, mérovingien jusqu'en 751, puis carolingien` | `v. 481/509 – 843, Mérovingiens jusqu'en 751, puis Carolingiens` | `c.` → `v.`, dynasties as proper nouns `Mérovingiens` / `Carolingiens` |
| 511 | `western-xia_c` | `Xia occidental` | `Xia occidentaux` | Consistency with L518 `Han occidentaux` / L519 `Han orientaux` (standard French plural for Chinese dynasties) |
| 517 | `eastern-zhou_c` | `Zhou oriental` | `Zhou orientaux` | Consistency with L159 `Zhou occidentaux` and L518–519 |
| 525 | `byzantine_empire_c` | `empire Byzantin` | `Empire byzantin` | Inverted French capitalization (matches L526 `Empire ottoman`) |
| 528 | `inca_empire_c` | `Empire Inca` | `Empire inca` | French adjective lowercase (`Empire inca`, matching `Empire ottoman`, `Empire khmer`, `Empire mongol`) |
| 540 | `lombard_c` | `Royaume Lombard` | `Royaume lombard` | French adjective lowercase |

---

## 6. Questions Before Applying Changes

1. **Apply the unambiguous fixes?** (Sections 1–3 & 5: active/reflexive baptisms, `service auprès de Jésus, exécutées`, `ch.`/`vers.`, dropped `av. n. è.` on L46–47, dropped Débora/Jaël on L208, untranslated `Exile`/footnotes, `Hégire`/`Denys le Petit`/`Nicolas Copernic`, `Shamma`, grammar/capitalization.)
2. **Circa marker**: Standardize all circa markers (`c.`, `c `, `vers.`, `ch.`, `vers`) to compact **`v.`** (already used on L35–41, L78, L116, L171), and verse markers `(v5)` → **`(v. 5)`**?
3. **Era marker**: Standardize secular/English `CE`, `après JC`, `avant JC`, `av.n.è`, `av. J.-C.`, `n. è.` to **`av. n. è.`** / **`de n. è.`**?
4. **JW French NWT book names**: Standardize `Ésaïe` (L66, L139) → **`Isaïe`** (matching L426 and JW NWT), and standardize `Apocalypse` (L134, L139–141, L464) + `« révélation »` (L74) → **`Révélation`** (JW NWT) or keep **`Apocalypse`**?
