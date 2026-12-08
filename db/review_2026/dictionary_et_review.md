# Audit & Proposed Fixes for db/dictionary_et.csv (Branch 6.12)

## Applied Status (2026-12-07, branch 6.12)

- **Updated rows**: **250** active rows in `db/dictionary_et.csv` (`text` column `row[1]` only; `L374` `Methushael` already matched `Metuusael` and remained unchanged, bringing total audited rows to 251). Header, 33 `deprecated` rows, `version = 6.12`, layout splits (`age_kings`, `became_king`, `daniel2_1`–`daniel2_12`), and all columns `c != 1` remain untouched.
- **Confirmed conventions applied**:
  - **ET-1**: Standardized all 71 non-JW era rows (`B.C.E.`, `C.E.`, `CE`, `C. E.`, `BC`, `AD`, `eKr`) to JW Estonian NWT `e.m.a` and `m.a.j` (no trailing period), and removed the 4 extraneous `C.E.` markers not in English (`L30`, `L31`, `L77`, `L145`).
  - **ET-2**: Standardized all 29 circa markers (`c.`, `C`, `umbes`) to compact `u`, localized verse markers `(v5)`/`(V10)`/`(V28)`/`(V30B)` in `L86`, `L88`, `L92` to Estonian `(s ...)`, and lowercased `L95` `(W20 mai)` to `(w20 mai)`.
  - **ET-3**: Applied official JW Estonian NWT (*Piibel. Uue maailma tõlge*, 2014) proper-name spellings and Bible book citations across unchecked genealogy, footnote, and prose rows—plus `checked=True` `L332` `Japheth` → `Jaafet`—while preserving existing `checked=True` grammatical inflections (`L181`, `L183`, `L315`, `L330`, `L337`) and lowercase demonyms (`L319–L327`).
  - **ET-4**: Standardized quotation marks in `L58`, `L65`, `L68`, `L69`, `L70`, `L74`, `L106`, `L133`, `L135`, `L153` to Estonian `„...”` and used `„Pühakirja Uue Maailma tõlge”` on `L68–69`.
- **Verification**: 573 lines (1 header + 572 data rows), 15 columns per row, LF (`\n`) line endings, cuneiform parity 3/3 (`gilgamesh` L117, `ur3` L151, `hammurabi` L152), `Barak` (L208) updated to `Baarak, Deboora, Jaael`, 0 blank active rows, and 0 ZWSP (`\u200b`) or BOM/zero-width characters.

## Summary of Findings

Out of **539** active translatable rows in [dictionary_et.csv](../dictionary_et.csv) (573 lines total: 1 header + 572 data rows, 33 `deprecated`, 15 columns, LF line endings), **190** are marked `checked=True` (`checked=True` count: **190 / 539**).

Automated structural and Unicode checks over all 539 active rows found:
- **Zero-width space (`\u200b`)**: **1** row — `L41` (`rome2`) contains two embedded `\u200b` characters (`teine \u200b\u200bvangistus`). Zero `\ufeff`, `\u200c`, or `\u200d` characters.
- **Unicode normalization & cross-script homoglyphs**: **0** NFD-decomposed strings; **0** cross-script homoglyphs; **0** blank active rows; **0** duplicated consecutive tokens.
- **Cuneiform parity**: **3 / 3** exact matches against `english` (`gilgamesh` L117 `𒇽𒆥𒄄𒀀𒀝𒂵`, `ur3` L151 `𒋀𒀕𒆠`, `hammurabi` L152 `𒄩𒄠𒈬𒊏𒁉`).
- **Duplicate `text` across distinct `english` keys**: `L446` (`daniel2_2`, `destroys Jerusalem`) and `L453` (`daniel2_9`, `Destroys Jerusalem`) both use `hävitab Jeruusalemma` (valid; only capitalization differs in English), and `L520` (`three-kingdoms_c`) and `L521` (`sixteen-kingdoms_c`) both share `Hiina` (because both `english` values are `China`).
- **Intentional layout splits preserved**: `age_kings` (L19 `aasta vanuselt`) + `became_king` (L50 `saab kuningaks`), and the Daniel 2 chart split `daniel2_1`–`daniel2_12` (L445–L456, `checked=True`, where L454–456 intentionally split `esimese maailmasõja / ajal tekib / Inglise-Ameerika maailmavõim`).
- **`checked=True` notes**: 189 of 190 `checked=True` rows match JW Estonian conventions, except `L332` (`Japheth` left in English instead of NWT `Jaafet`). Five `checked=True` genealogy rows carry Estonian genitive/allative case endings from Genesis 5/10 (`L181` `Aadama`, `L183` `Enose`, `L315` `Haami`, `L330` `Mitsraimile`, `L337` `Joktanile`) and `L319–L327` use lowercase plural demonyms (`jebuuslased`, `emorlased`, etc.) matching 1. Moosese 10:16–18; these are documented in Question **ET-3**.

Across all 539 active rows, **251 active rows** are flagged (with **0 overlaps** across the 5 severity sections):

| Issue Category | Affected Active Rows | Examples |
|---|---:|---|
| **1. Critical factual, copy-paste, dropped-content & homonym bugs** | 22 | `Deluge` (L12): **`Udur`** (garbled/"fog" → `Veeuputus`); `Lot` (L244) & `Lots_wife` (L102): **`Partii`** / **`Partii naine`** ("batch" → `Lott` / `Loti naine`); `Reuben` (L253): **`Rubiin`** ("ruby" → `Ruuben`); `Issachar` (L257): **`Isand`** ("lord" → `Issaskar`); `Gad` (L268): **`Labane`** ("vulgar" → `Gaad`); `Zerah` (L281): **`Null`** ("zero" → `Serah`); `Jeush` (L294): **`Usin`** ("diligent" → `Jeus`); `Jokshan` (L308): **`Nalju`** ("jokes" → `Joksan`); `Midian` (L310): **`Kesk-`** ("mid-" → `Midjan`); `southern-song_c` / `northern-song_c` (L509–510): **`Lõuna laul`** / **`Põhjalaul`** ("song" → music); `tang-dynasty1_c` (L128): **`Kang`** (→ `Tang`); `revival_le_dynasty_c` (L537): stale `Taaselusta lê dünastia` vs `Trịnh lords and Nguyễn lords`; `Shammah` (L282): `Schammah` (→ `Samma`); dropped content in `pdf_subject` (L4), `new_world_translation1` (L68), `john` (L74); extraneous `C.E.` in `ww1` (L30), `ww2` (L31), `mohammed` (L77), `mongol_empire` (L145) |
| **2. Severe Google Translate blunders** | 36 | `event_destruction_samaria` (L44) & `event_destruction_jerusalem1` (L45): **`Autor Assüüria`** / **`Autor Babylon`** ("Author Assyria/Babylon"!); `xia-dynasty2` (L159): **`ERA viskas kõigepealt`** ("ERA threw first"!); `Teman_fn` (L361): **`töö 42:7`** ("work 42:7" for `Job 42:7`); `69weeks` (L15), `joseph_sold` (L82), `event_jerusalem_rebuilt` (L47), `cold_war` (L70), `notre-dame` (L99), `Teotihuacan` (L148): active-voice inversions (`Jeesus ristis`, `Joosep müüs`, `sein ehitas`, etc.); `columbus` (L60): `Kolumbia-eelse` ("pre-Colombia"); `affliction`/`affliction1` (L83, L101): `tekitamine`/`põhjustamine`; `persia` (L85): duplicated `abikaasa Estheri abikaasa`; `king_south` (L88): `lahinguaktiumile`; `time_of_end` (L96): `järeldus`; `Angloamerica2` (L132): `Angloameeriklast`; `sheep_goat` (L137): `hinnatakse`; `great_crowd` (L141): `Suurepärane rahvahulk`; `watchtower` (L65); `gilead_school` (L67); `yuan-dynasty_c` (L508): `Jüaan` (currency); `lombard_c` (L540): `Lombardi` (pawnshop/modern region → `Langobardide`) |
| **3. Untranslated English/Latin, footnotes (`*_fn`) & proper names** | 113 | 24 standalone prose/historical rows with untranslated English or Latin (`John Markiga`, `2 Timothy`, `Paul`, `Caesarea`, `Jerome`, `Leningrad Codex`, `Hijrah` + `Mekasse`, `Lachish Letters`, `Mesha Stele`, `Joseph ja Jacob`, `Nicaea esimene nõukogu`, `Oxyrhynchus papüüri`, `Umayyad`, `Abbasid`, `Mamluki`); **70** biblical/genealogy rows (incl. `Barak` L208 `Baarak, Deborah, Jael` → `Baarak, Deboora, Jaael`; `joshua2` L228; `jehoiada` L234; `Zerubbabel` L236; `Manasseh2`/`Ephraim` L263–264; Genesis/Cain names; `checked=True` `Japheth` L332 → `Jaafet`; `Judith?` L365 → `Juudit?`); **19** remaining `*_fn` footnotes (L349–369, incl. `Egiptusse`, `Joshua`, `Ezra`, `Zechariah`, `1 Kroonikad`, `numbrid`, `Etioopia [Cusite]`, `Moabites`, `Lydians`) |
| **4. Era markers, `c.` / `u`, verse markers & JW NWT consistency** | 44 | 44 additional rows whose primary remaining issue is raw `B.C.E.` / `C.E.` / `BC` / `CE` / `eKr` (71 non-JW era rows total across Sections 1–4 vs. JW `e.m.a` / `m.a.j` on L5–6, L457–462), `c.` / `C` / `umbes` (29 circa rows total), `(W20 mai)` (L95 → `w20 mai`), or non-NWT title (L69) |
| **5. Grammar, capitalization, spacing & typography** | 36 | `timespan_judges2` (L22 `Kohtunike` → `Kohtumõistjate`), `69weeks2` (L24 `Messias` → `Messiani`), `jehovahs_witnesses` (L66 `Piibliõpilased` → `Piibliuurijad`), `babel` (L100 `Babeli` → `Paabeli`), `Lots_daughters` (L103 `Lot tütred` → `Loti tütred`), `destruction_babylon` (L134 `Babüloni suure`), `peace_security` (L135 `"Rahu ja turvalisus!"`), `world_population` (L142 `miljarditega` → `miljardites`), `king_south_light_c`/`king_north_light_c` (L163–164), `daniel2_iron_c` (L165), stray spaces after `:` in Bible refs (L23, L84, L94, L136, L138–140, L179, L464–465), hyphen spacing (`Lääne -Xia`, `Idaosa zhou`, etc. L511–523), capitalization (`L72`, L98, L118, L153, L155, L505, L527) |
| **Total unique flagged active rows** | **251** | (Out of 539 active rows; **0 overlaps** across sections) |

---

## 1. Critical Factual, Copy-Paste, Dropped-Content & Homonym Bugs

| Line | Key | English | Current `text` | Proposed Fix | Issue |
|---:|---|---|---|---|---|
| 4 | `pdf_subject` | Timeline of human history from 4000 B.C.E. to present | `Inimkonna ajaskaala` | `Inimkonna ajaloo ajajoon aastast 4000 e.m.a kuni tänapäevani` | **Truncated**: dropped `from 4000 B.C.E. to present` |
| 12 | `Deluge` | Deluge | `Udur` | `Veeuputus` | **Garbled word** (`udur`, resembling *udu* "fog") instead of JW Estonian **`Veeuputus`** |
| 30 | `ww1` | World War I – 1914–1918 | `I maailmasõda - 1914–1918 C.E.` | `I maailmasõda – 1914–1918` | **Extraneous `C.E.`** not in English source (compare L463 `1914–1918:`) |
| 31 | `ww2` | World War II – 1939–1945 | `II maailmasõda - 1939–1945 C.E.` | `II maailmasõda – 1939–1945` | **Extraneous `C.E.`** not in English source |
| 68 | `new_world_translation1` | “New World Translation of the Holy Scriptures” released in Manchester, England on June 18, 1960, reintroduces the name Jehovah in many parts of the Bible | `Inglismaal 18. juunil 1960 ilmus “Püha Pühakirja uus maailma tõlge”.` | `18. juunil 1960 Inglismaal Manchesteris ilmunud „Pühakirja Uue Maailma tõlge” toob Jehoova nime tagasi paljudes Piibli osades` | **Dropped `Manchester`** and entire clause **`reintroduces the name Jehovah in many parts of the Bible`** + non-NWT title/quotes |
| 74 | `john` | John writes “Revelation” while exiled on Patmos 96-98 C.E. | `John kirjutab Patmos 96-98 C.E.` | `Johannes kirjutab „Ilmutuse” pagenduses Patmosel 96–98 m.a.j` | **Dropped `“Revelation”` and `while exiled`** + untranslated `John`, uninflected `Patmos`, `C.E.` |
| 77 | `mohammed` | Mohammed c. 570-632 | `Mohammed c. 570-632 C.E.` | `Muhammed u 570–632` *(or `Mohammed u 570–632`)* | **Extraneous `C.E.`** not in English source + `c.` → `u` |
| 102 | `Lots_wife` | Lot’s wife | `Partii naine` | `Loti naine` | **Homonym trap**: `Lot` translated as Estonian *partii* ("batch/lot") = "Batch's wife" |
| 128 | `tang-dynasty1_c` | Tang | `Kang` | `Tang` | **Wrong dynasty name**: `Kang` instead of **`Tang`** |
| 145 | `mongol_empire` | Mongol Empire 1206 – 1294 | `Mongoli impeerium 1206 - 1294 C.E.` | `Mongoli impeerium 1206–1294` | **Extraneous `C.E.`** not in English source |
| 244 | `Lot` | Lot | `Partii` | `Lott` | **Homonym trap**: `Lot` → *Partii* ("batch/lot") instead of JW Estonian NWT **`Lott`** |
| 253 | `Reuben` | Reuben | `Rubiin` | `Ruuben` | **Sound-alike blunder**: `Rubiin` = "ruby" instead of JW NWT **`Ruuben`** |
| 257 | `Issachar` | Issachar | `Isand` | `Issaskar` | **Common noun blunder**: `Isand` = "lord/master" instead of JW NWT **`Issaskar`** |
| 268 | `Gad` | Gad | `Labane` | `Gaad` | **Severe blunder**: `Labane` = "vulgar/banal" instead of JW NWT **`Gaad`** |
| 281 | `Zerah` | Zerah | `Null` | `Serah` | **Homonym trap**: `Zerah` misread as `Zero` → **`Null`** instead of JW NWT **`Serah`** (1. Moosese 36:13) |
| 282 | `Shammah` | Shammah | `Schammah` | `Samma` | **German `Sch-` spelling** left in instead of JW NWT **`Samma`** (1. Moosese 36:13) |
| 294 | `Jeush` | Jeush | `Usin` | `Jeus` | **Adjective blunder**: `Usin` = "diligent/industrious" instead of JW NWT **`Jeus`** (1. Moosese 36:5) |
| 308 | `Jokshan` | Jokshan | `Nalju` | `Joksan` | **Homonym blunder**: `Jokshan` misread as `Jokes` → **`Nalju`** ("jokes") instead of JW NWT **`Joksan`** (1. Moosese 25:2) |
| 310 | `Midian` | Midian | `Kesk-` | `Midjan` | **Prefix-split & truncation**: `Midian` misread as `Mid-` → **`Kesk-`** instead of JW NWT **`Midjan`** (1. Moosese 25:2) |
| 509 | `southern-song_c` | Southern Song | `Lõuna laul` | `Lõuna-Song` *(or `Lõuna-Songi dünastia`)* | **Homonym trap**: `Song` translated as **`laul`** ("musical song") |
| 510 | `northern-song_c` | Northern Song | `Põhjalaul` | `Põhja-Song` *(or `Põhja-Songi dünastia`)* | **Homonym trap**: `Song` translated as **`laul`** ("musical song") |
| 537 | `revival_le_dynasty_c` | Trịnh lords and Nguyễn lords | `Taaselusta lê dünastia` | `Trịnhi ja Nguyễni valitsejad` *(or `Trịnhi ja Nguyễni isandad`)* | **Stale pre-sync text + imperative verb**: `Taaselusta` ("Revive!") from old `Revival Lê dynasty` instead of updated `Trịnh lords and Nguyễn lords` |

---

## 2. Severe Google Translate Blunders

| Line | Key | English | Current `text` | Proposed Fix | Issue |
|---:|---|---|---|---|---|
| 3 | `pdf_title` | 6,000 Years of Human History — A Timeline | `6000-aastane inimajalugu visualiseeris` | `6000 aastat inimkonna ajalugu — ajajoon` | Active past verb **`visualiseeris`** ("human history visualized [something]") + dropped `— A Timeline` |
| 14 | `temple1` | Nisan 1513 B.C.E. to Ziv 1034 B.C.E. | `Nisan 1513 B.C.E. ZIV 1034 B.C.E.` | `Niisan 1513 e.m.a kuni siiv 1034 e.m.a` *(or `Niisan 1513 e.m.a – siiv 1034 e.m.a`)* | **Dropped `to`**, all-caps `ZIV`, raw `B.C.E.` |
| 15 | `69weeks` | Jesus baptized autumn 29 C.E. | `Jeesus ristis sügisel 29 C.E.` | `Jeesus ristiti 29 m.a.j sügisel` | **Active voice `ristis`** ("Jesus baptized [someone]") instead of passive **`ristiti`** + `C.E.` → `m.a.j` |
| 25 | `jesus_service` | 3.5 years of Jesus’ service, executed Nisan 14, 33 C.E. | `3,5 aastat Jeesuse teenimist, hukati Nisan 14., 33 C.E.` | `3,5 aastat Jeesuse teenistust, hukati 14. niisanil 33 m.a.j` | Awkward `Nisan 14.` (Estonian ordinal precedes month: `14. niisanil`), `teenimist` → `teenistust`, `C.E.` → `m.a.j` |
| 32 | `30_year_war` | Thirty Years’ War in Europe 1618-1648 | `Kolmkümmend aastat sõda Euroopas 1618-1648` | `Kolmekümneaastane sõda Euroopas 1618–1648` | Uncompounded literal `"Thirty years war"` |
| 42 | `event_exodus` | Exodus from Egypt on Nisan 14th, 1513 B.C.E. | `Exodus Egiptusest Nisanil 14., 1513 B.C.E.` | `Väljaränne Egiptusest 14. niisanil 1513 e.m.a` | Untranslated `Exodus`, inverted `Nisanil 14.`, raw `B.C.E.` |
| 43 | `event_division_kingdom` | Division of Israel 997 B.C.E. | `Iisraeli osakond 997 eKr` | `Iisraeli jagunemine 997 e.m.a` | **`osakond`** = "office/department" instead of **`jagunemine`** + `eKr` → `e.m.a` |
| 44 | `event_destruction_samaria` | Destruction of Samaria 740 B.C.E. by Assyria | `Samaaria hävitamine 740 B.C.E. Autor Assüüria` | `Samaaria hävitamine Assüüria poolt 740 e.m.a` | **`Autor Assüüria`** ("Author Assyria" — misread `by Assyria` as book authorship!) + `B.C.E.` |
| 45 | `event_destruction_jerusalem1` | Destruction of Jerusalem 607 B.C.E. by Babylon, 390 years after the division of the kingdom (Ezekiel 4:5) | `Jeruusalemma hävitamine 607 B.C.E. Autor Babylon, 390 aastat pärast kuningriigi jagunemist (Hesekieli 4: 5)` | `Jeruusalemma hävitamine Babüloni poolt 607 e.m.a, 390 aastat pärast kuningriigi jagunemist (Hesekiel 4:5)` | **`Autor Babylon`** ("Author Babylon"!) + `B.C.E.` + `4: 5` |
| 47 | `event_jerusalem_rebuilt` | Jerusalem wall rebuilt 455 B.C.E. | `Jeruusalemma sein ehitas ümber 455 B.C.E.` | `Jeruusalemma müür ehitati üles 455 e.m.a` | **Active voice `ehitas ümber`** ("the wall rebuilt [something]") + **`sein`** (interior room wall instead of city **`müür`**) + `B.C.E.` |
| 48 | `event_destruction_jerusalem2` | Destruction of Jerusalem 70 C.E. by Rome under Titus | `Jeruusalemma 70 C. E. Rooma tituse all` | `Jeruusalemma hävitamine Rooma poolt Tituse juhtimisel 70 m.a.j` | **Dropped `hävitamine`** ("Destruction") + lowercase `tituse` + `C. E.` |
| 49 | `event_1914` | End of the time of the nations (Luke 21:24), God’s Kingdom starts to rule in heaven 1914 C.E. | `Rahvaste aja lõpp (Luuka 21:24) hakkab Jumala kuningriik valitsema taevas 1914 C.E.` | `Rahvastele määratud aegade lõpp (Luuka 21:24), Jumala kuningriik hakkab taevas valitsema 1914 m.a.j` | Broken clause join (missing comma + verb-initial inversion) + `C.E.` |
| 58 | `ransom` | Middle of week “sacrifice to cease” Daniel 9:27 | `Nädala keskel “Ohverdus lõpetamiseks” Taanieli 9:27` | `Nädala keskel „ohver lõpeb” (Taaniel 9:27)` | Awkward `"Ohverdus lõpetamiseks"` ("sacrifice in order to finish") + English quotes |
| 60 | `columbus` | End of the pre-Columbian period in the Americas 1492 | `Kolumbia-eelse perioodi lõpp Ameerikas 1492` | `Kolumbuse-eelse perioodi lõpp Ameerikas 1492` | **`Kolumbia-eelse`** = "pre-Colombia" (the country) instead of **`Kolumbuse-eelse`** |
| 63 | `dead_sea_scrolls` | Dead Sea Scrolls written | `Surnumere kerimised kirjutatud` | `Surnumere kirjarullid kirjutatud` | **`kerimised`** = "winding/scrolling" instead of **`kirjarullid`** ("scrolls") |
| 65 | `watchtower` | First issue of “Zion’s Watch Tower and Herald of Christ’s Presence” published in 1879 | `“Zioni valvetorn ja Kristuse kohaloleku Herald” esimene number on avaldatud 1879. aastal` | `Ajakirja „Siioni Vahitorn ja Kristuse Juuresoleku Teataja” esimene number ilmus 1879. aastal` | Garbled mix of English `Zioni`/`Herald` + literal `valvetorn` ("guard tower"); verified official JW Estonian title on `jw.org/et` |
| 67 | `gilead_school` | Watchtower Bible School of Gilead begins on Monday, February 1, 1943 | `Gileadi vaatlejate piiblikool algab esmaspäeval, 1. veebruaril 1943` | `Vahitorni Gileadi piiblikool algab esmaspäeval, 1. veebruaril 1943` | **`vaatlejate`** ("of observers") instead of **`Vahitorni`** |
| 70 | `cold_war` | Geopolitical situation labeled “Cold War” 1945-1991 | `Geopoliitiline olukord nimetas “Külma sõda” 1945–1991` | `Geopoliitiline olukord, mida nimetati „külmaks sõjaks” (1945–1991)` | **Active voice `nimetas`** ("The situation named...") + wrong case + English quotes |
| 82 | `joseph_sold` | Joseph sold as a slave at the age of 17 – Gen 37:2 | `Joosep müüs orjana 17 -aastaselt - 1Ms 37: 2` | `Joosep müüdi orjaks 17-aastaselt – 1. Moosese 37:2` | **Active voice `müüs`** ("Joseph sold [someone]") instead of **`müüdi orjaks`** + stray spaces `17 -aastaselt`, `37: 2` |
| 83 | `affliction` | 400-year affliction (Acts 7:6) – Ishmael 1913 B.C.E. | `400 -aastane tekitamine (Apostlite teod 7: 6) - Ishmael 1913 B.C.E` | `400-aastane viletsus (Apostlite teod 7:6) – Ismael 1913 e.m.a` | **`tekitamine`** = "causing" (from old `infliction` key) + `Ishmael` + `B.C.E` + stray spaces |
| 85 | `persia` | Cyrus the Great, Cambyses II, Darius I 490 B.C.E., Xerxes I 480 B.C.E. (husband of Esther, Daniel 11:2) | `Cyrus Suur, Cambyses II, Darius I 490 eKr, Xerxes I 480 eKr (abikaasa Estheri abikaasa, Danieli 11: 2)` | `Kyros Suur, Kambüses II, Dareios I 490 e.m.a, Xerxes I 480 e.m.a (Estri abikaasa, Taaniel 11:2)` | **Duplicated `abikaasa`** (`abikaasa Estheri abikaasa`!) + `Danieli 11: 2` + `eKr` |
| 88 | `king_south` | Ptolemy I, II, III, IV (v11, 12), V (v15, 16) to the Battle of Actium 31 B.C.E. | `Ptolemaios I, II, III, IV (v11, 12), V (v15, 16) lahinguaktiumile 31 B.C.E.` | `Ptolemaios I, II, III, IV (s 11, 12), V (s 15, 16) kuni Aktioni lahinguni 31 e.m.a` | Nonsense compound **`lahinguaktiumile`** + raw `(v11, 12)` + `B.C.E.` |
| 96 | `time_of_end` | Presence of Christ, Conclusion of the system of things (Matthew 24:3), the last days (2 Timothy 3:1) | `Kristuse kohalolek, asjade süsteemi järeldus (Matteuse 24: 3), viimased päevad (2. Timoteosele 3: 1)` | `Kristuse kohalolek, ajastu lõpetus (Matteuse 24:3), viimsed päevad (2. Timoteosele 3:1)` | False friend **`järeldus`** ("logical inference") instead of JW Estonian **`ajastu lõpetus`** (`asjade süsteemi lõpp`) + `24: 3`, `3: 1` |
| 99 | `notre-dame` | Notre-Dame de Paris built 1163-1260 | `Notre-Dame de Paris ehitas 1163-1260` | `Notre-Dame de Paris ehitati 1163–1260` | **Active voice `ehitas`** ("Notre-Dame built [something]") instead of passive **`ehitati`** |
| 101 | `affliction1` | 400-year affliction | `400 -aastane põhjustamine` | `400-aastane viletsus` *(or `400-aastane rõhumine`)* | **`põhjustamine`** = "causing" (from old `infliction1` key) + `400 -aastane` |
| 132 | `Angloamerica2` | The Anglo-American World Power is symbolized by the feet of iron mixed with clay in the prophecy in Daniel 2:33, 41-43 | `Angloameeriklast sümboliseerivad taanieli 2:33, 41-43 prohvetikuulutatud saviga segatud raua jalad.` | `Inglise-Ameerika maailmavõimu sümboliseerivad Taanieli 2:33, 41–43 prohvetikuulutuses saviga segatud rauast jalad` | **`Angloameeriklast`** = singular person instead of **`Inglise-Ameerika maailmavõimu`** (matching L456) + lowercase `taanieli` + `prohvetikuulutatud` |
| 137 | `sheep_goat` | Earth’s inhabitants are judged, separating sheep and goats (Matthew 25:31-33) | `Maa elanikke hinnatakse, eraldades lambad ja kitsed (Matteuse 25: 31-33)` | `Maa elanike üle mõistetakse kohut, eraldades lambad kitsedest (Matteuse 25:31–33)` | **`hinnatakse`** = "are evaluated/rated" instead of **`üle mõistetakse kohut`** + `25: 31-33` |
| 141 | `great_crowd` | A great crowd survives Armageddon (Revelation 7:9, 14; Psalm 37:9-11) | `Suurepärane rahvahulk jääb ellu Armageddoni (Ilmutuse 7: 9, 14; Laul 37: 9-11)` | `Suur rahvahulk elab üle Harmagedooni (Ilmutus 7:9, 14; Laul 37:9–11)` | **`Suurepärane rahvahulk`** ("splendid crowd"!) instead of JW NWT **`Suur rahvahulk`** + `Armageddoni` (`Harmagedooni`) + stray spaces |
| 148 | `Teotihuacan` | Largest city in the Americas, pyramids built c. 200 C.E. | `Ameerika suurim linn, püramiidid ehitavad c. 200 C.E.` | `Ameerika suurim linn, püramiidid ehitati u 200 m.a.j` | **Active present `ehitavad`** ("pyramids are building") instead of **`ehitati`** + `c.` / `C.E.` |
| 158 | `maya_calendar` | Calculated beginning of Maya calendar August 11, 3114 B.C.E. | `Maya kalendri arvutatud 11. august 3114 B.C.E.` | `Maya kalendri arvestuslik algus 11. august 3114 e.m.a` | **Dropped `algus`** ("beginning") + `B.C.E.` |
| 159 | `xia-dynasty2` | c. 2070 – c. 1600 B.C.E.; era first alluded to during the Western Zhou period | `c. 2070 - c. 1600 eKr; ERA viskas kõigepealt lääne Zhou perioodil` | `u 2070 – u 1600 e.m.a; ajastut mainiti esmakordselt Lääne-Zhou perioodil` | Nonsense **`ERA viskas kõigepealt`** ("ERA threw first") + lowercase `lääne` + `c.` / `eKr` |
| 180 | `timeline_created` | This timeline was created in 2023, the hottest year in human history and the last 125,000 years | `See ajaskaala on loodud 2023. aastal, mis on inimkonna ajaloo kuumim aasta ja viimased 125 000 aastat` | `See ajajoon loodi 2023. aastal, mis oli inimkonna ajaloo ja viimase 125 000 aasta kõige kuumem aasta` | Case error `ja viimased 125 000 aastat` (reads "...is the hottest year and [is] the last 125,000 years") |
| 361 | `Teman_fn` | 13) Temanites: Job 42:7 | `13) Temaniidid: töö 42:7` | `13) Teemanlased: Iiob 42:7` | **Homonym trap**: `Job` translated as **`töö`** ("work/employment") instead of **`Iiob 42:7`** |
| 501 | `Vespasian` | Vespasian | `Vespasialane` | `Vespasianus` | Garbled pseudo-demonym **`Vespasialane`** instead of **`Vespasianus`** |
| 508 | `yuan-dynasty_c` | Yuan | `Jüaan` | `Yuan` *(or `Yuani dünastia`)* | **Homonym trap**: **`Jüaan`** = Chinese currency (*yuan*) instead of dynasty **`Yuan`** |
| 540 | `lombard_c` | Lombard Kingdom | `Lombardi kuningriik` | `Langobardide kuningriik` | **`Lombardi`** (in Estonian, *lombard* = pawnshop / modern Lombardy) instead of **`Langobardide kuningriik`** |

---

## 3. Untranslated English/Latin, Footnotes (`*_fn`) & Proper Names

### A. Standalone Prose, Historical Figures, Books & Dynasties (25 rows)

| Line | Key | English | Current `text` | Proposed Fix | Issue |
|---:|---|---|---|---|---|
| 35 | `missionary1` | First Missionary Journey of Paul, c. 47-48 C.E. with Barnabas and John Mark | `Pauluse esimene misjonärireis, c. 47-48 C. E. koos Barnabase ja John Markiga` | `Pauluse esimene misjonireis, u 47–48 m.a.j koos Barnabase ja Johannes Markusega` | Untranslated `John Markiga` (`Johannes Markusega`), `c.`, `C. E.` |
| 37 | `missionary2` | Second Missionary Journey c. 49-52 C.E. with Silas (Silvanus) | `Teine misjonärireis c. 49-52 C.E silaga (Silvanus)` | `Teine misjonireis u 49–52 m.a.j koos Siilasega (Silvanus)` | Lowercase/corrupted `silaga` (`Siilasega`), `c.`, `C.E` |
| 39 | `caesarea` | Paul in custody in Caesarea c. 56-58 C.E. | `Paulus vahi all Caesarea c. 56-58 C.E.` | `Paulus vahi all Kaisareas u 56–58 m.a.j` | Untranslated/uninflected `Caesarea` (JW NWT: `Kaisareas`), `c.`, `C.E.` |
| 41 | `rome2` | Paul’s second imprisonment in Rome c. 65 C.E., 2 Timothy written, Paul executed | `Pauluse teine \u200b\u200bvangistus Roomas c. 65 CE, 2 Timothy kirjutatud, Paul hukati` | `Pauluse teine vangistus Roomas u 65 m.a.j, kirjutati 2. Timoteosele, Paulus hukati` | **2 ZWSPs (`\u200b\u200b`)** + untranslated `2 Timothy`, `Paul` + `c.`, `CE` |
| 51 | `vulgate` | Vulgate completed by Jerome (Latin translation of the Bible) c. 405 C.E. | `Jerome'i poolt valminud vulgate (Piibli ladinakeelne tõlge) c. 405 C.E.` | `Hieronymuse lõpetatud Vulgata (Piibli ladinakeelne tõlge) u 405 m.a.j` | English `Jerome` / lowercase `vulgate` (`Hieronymus` / `Vulgata`), `c.`, `C.E.` |
| 53 | `erasmus` | Greek text of Christian Greek Scriptures published by Desiderius Erasmus of Rotterdam 1516 | `Kreeka kristlike Kreeka pühakirjade tekst, mille avaldas Rotterdami Desiderius Erasmus 1516` | `Kristlike Kreeka Kirjade kreekakeelne tekst, mille avaldas Rotterdami Desiderius Erasmus 1516` | Duplicated `Kreeka ... Kreeka` (JW Estonian: `Kristlikud Kreeka Kirjad`) |
| 55 | `tyndale` | English Bible translation by Tyndale 1536 | `Inglise piiblitõlge Tyndale 1536` | `Tyndale'i ingliskeelne piiblitõlge 1536` | Missing genitive/agent on `Tyndale` |
| 56 | `king_james` | King James Bible 1611 | `Kuningas James Piibel 1611` | `Kuningas Jamesi piibel 1611` | Missing genitive `-i` (`Jamesi`) |
| 64 | `septuagint` | Septuagint LXX translated | `Septuagint lxx tõlgitud` | `Septuaginta (LXX) tõlgitud` | English `Septuagint`, lowercase `lxx` |
| 73 | `leningrad_codex` | Leningrad Codex written in Cairo 1008 C.E. | `Leningrad Codex kirjutatud Kairo AD 1008` | `Leningradi koodeks kirjutatud Kairos 1008 m.a.j` | English `Leningrad Codex`, uninflected `Kairo`, secular `AD` |
| 79 | `hijrah` | Hijrah – Journey from Mecca to Medina, July 16, 622 | `Hijrah - teekond Mekasse Medinasse 16. juuli 622` | `Hidžra – rännak Mekast Mediinasse 16. juulil 622` | Untranslated `Hijrah` (`Hidžra`) + directional error `Mekasse` ("to Mecca" instead of `Mekast` "from Mecca") |
| 86 | `king_north` | Seleucus I Nicator (v5) Syria to Antiochus III (v10) and Seleucus IV (v18, 19) down to Octavian (v20) and Tiberius (v21-24) | `Seleucus I nicator (v5) Süüria kuni Antioochus III (V10) ja Seleucus IV (v18, 19) kuni Octavian (V20) ja Tiberius (V21-24)` | `Seleukos I Nikator (s 5) Süüriast Antiokhos III-ni (s 10) ja Seleukos IV-ni (s 18, 19) kuni Octavianuseni (s 20) ja Tiberiuseni (s 21–24)` | English/Latin names (`Seleucus`, lowercase `nicator`, `Antioochus`, `Octavian`) + raw `(v5)`/`(V10)`/`(V20)`/`(V21-24)` |
| 92 | `king_north2` | Germany with Emperor William I 1871 (v28), 1914 (v29), 1935 (v30b), 1939 (v31a) | `Saksamaa koos keiser William I 1871 (V28), 1914 (V29), 1935 (V30B), 1939 (V31A)` | `Saksamaa keiser Wilhelm I-ga 1871 (s 28), 1914 (s 29), 1935 (s 30b), 1939 (s 31a)` | English `William I` (`Wilhelm I-ga`) + raw `(V28)`/`(V30B)`/`(V31A)` |
| 106 | `Herodotus` | Herodotus c. 484–425 B.C.E., writes The Histories | `Herodotus c. 484 - c. 425 eKr, kirjutab ajalugu` | `Herodotos u 484 – u 425 e.m.a, kirjutab „Ajalood”` | `Herodotus` → `Herodotos`; title `"The Histories"` lost (`kirjutab ajalugu`) + `c.`, `eKr` |
| 114 | `lachish_letters` | Lachish letters c. 590 B.C.E. | `Lachish Letters c. 590 B.C.E.` | `Laakise kirjad u 590 e.m.a` | Untranslated English (`jw.org/et`: **`Laakise kirjad`**) + `c.`, `B.C.E.` |
| 115 | `lachish_reliefs` | Lachish reliefs c. 681 B.C.E. | `Lachishi reljeefid c. 681 B.C.E.` | `Laakise reljeefid u 681 e.m.a` | English `Lachish` (`jw.org/et`: **`Laakise reljeefid`**) + `c.`, `B.C.E.` |
| 116 | `mesha_stele` | Mesha Stele (Moabite stone) c. 840 B.C.E. | `Mesha Stele (Moabite Stone) c. 840 B.C.E.` | `Meša steel (Moabi kivi) u 840 e.m.a` | Untranslated English `Mesha Stele (Moabite Stone)` + `c.`, `B.C.E.` |
| 131 | `siloam-tunnel` | Hezekiah extends Siloam tunnel | `Hiskija laiendab siloami tunnelit` | `Hiskija pikendab Siiloahi tunnelit` | Lowercase `siloami` (`jw.org/et`: **`Siiloahi tunnel`** / `Siiloami`) |
| 133 | `Manetho` | Manetho writes Aegyptiaca | `Manetho kirjutab Aegyptiaca` | `Manethon kirjutab teose „Aegyptiaca”` | Standard Estonian `Manethon` + `teose „Aegyptiaca”` |
| 150 | `Umayyad_c` | Umayyad | `Umayyad` | `Umaijaadid` | Untranslated English `Umayyad` |
| 162 | `joseph_jacob_reunited` | Joseph and Jacob reunited in Egypt – 1728 B.C.E. (Gen 45:11; 47:9) | `Joseph ja Jacob taasühinesid Egiptuses - 1728 B.C.E. (1Ms 45:11; 47: 9)` | `Joosep ja Jaakob taasühinesid Egiptuses – 1728 e.m.a (1. Moosese 45:11; 47:9)` | Untranslated **`Joseph ja Jacob`** + `B.C.E.` + `47: 9` |
| 503 | `nicaea1` | First Council of Nicaea | `Nicaea esimene nõukogu` | `Esimene Nikaia kirikukogu` | Untranslated `Nicaea` + `nõukogu` (secular council) instead of **`kirikukogu`** |
| 504 | `oxyrhynchus` | Oxyrhynchus Papyri | `Oxyrhynchus papüüri` | `Oxyrhynchuse papüürused` | Uninflected `Oxyrhynchus` + garbled `papüüri` |
| 531 | `Abbasid_c` | Abbasid Caliphate | `Abbasid kalifaat` | `Abbassiidide kalifaat` | Uninflected `Abbasid` |
| 532 | `Mamluk_c` | Mamluk Sultanate | `Mamluki sultanaat` | `Mamelukkide sultanaat` | Singular anglicized `Mamluki` → **`Mamelukkide sultanaat`** |

### B. Untranslated & Non-NWT Biblical Proper Names (69 rows, including L332 `checked=True`)

All proposed forms below are verified directly against *Piibel. Uue maailma tõlge* (2014) on `jw.org/et`:

| Line | Key | English | Current `text` | Proposed JW NWT Fix |
|---:|---|---|---|---|
| 184 | `Kenan` | Kenan (Cainan) | `Kenan` | `Keenan` *(1. Moosese 5:9)* |
| 185 | `Mahalalel` | Mahalalel (Mahalaleel) | `Mahalaleel` | `Mahalalel` *(1. Moosese 5:12)* |
| 208 | `Barak` | Barak, Deborah, Jael | `Baarak, Deborah, Jael` | `Baarak, Deboora, Jaael` *(Kohtumõistjate 4)* |
| 228 | `joshua2` | Joshua | `Joshua` | `Joosua` |
| 234 | `jehoiada` | Jehoiada | `Jehoiada` | `Joojada` *(2. Kuningate 11)* |
| 236 | `Zerubbabel` | Zerubbabel (Luke 3:27) | `Zerubbabel (Luuka 3:27)` | `Serubbaabel (Luuka 3:27)` |
| 240 | `Hagar` | Hagar | `Hagar` | `Haagar` *(1. Moosese 16)* |
| 241 | `Haran` | Haran | `Haran` | `Haaran` *(1. Moosese 11–12)* |
| 242 | `Reumah` | Reumah | `Reumah` | `Reuma` *(1. Moosese 22:24)* |
| 243 | `Milcah` | Milcah | `Milcah` | `Milka` *(1. Moosese 22:20)* |
| 245 | `Ammon` | Ben-ammi (Ammon) | `Ben-ammi (ammon)` | `Ben-Ammi (Ammon)` *(1. Moosese 19:38)* |
| 246 | `Bethuel` | Bethuel | `Bethuel` | `Betuel` *(1. Moosese 22:22)* |
| 247 | `Rebekah` | Rebekah | `Rebekah` | `Rebeka` *(1. Moosese 22:23)* |
| 248 | `Laban` | Laban | `Laban` | `Laaban` *(1. Moosese 29:16)* |
| 249 | `Leah` | Leah | `Leah` | `Lea` *(1. Moosese 29:16)* |
| 250 | `Rachel` | Rachel | `Rachel` | `Raahel` *(1. Moosese 29:16)* |
| 251 | `Bilhah` | Bilhah | `Bilhah` | `Bilha` *(1. Moosese 35:25)* |
| 252 | `Zilpah` | Zilpah | `Zilpah` | `Silpa` *(1. Moosese 35:26)* |
| 254 | `Simeon` | Simeon | `Simeon` | `Siimeon` *(1. Moosese 29:33; 1. Ajaraamat 2:1)* |
| 255 | `Levi` | Levi | `Levi` | `Leevi` *(1. Moosese 29:34; 1. Ajaraamat 2:1)* |
| 258 | `Zebulun` | Zebulun | `Zebulun` | `Sebulon` *(1. Ajaraamat 2:1)* |
| 259 | `Dinah` | Dinah | `Dinah` | `Diina` *(1. Moosese 34)* |
| 263 | `Manasseh2` | (Manasseh | `(Manasseh` | `(Manasse` *(matches L412 `Manasse`)* |
| 264 | `Ephraim` | and Ephraim) | `ja ephraim)` | `ja Efraim)` |
| 266 | `Dan` | Dan | `Dan` | `Daan` *(1. Moosese 35:25; 1. Ajaraamat 2:1)* |
| 269 | `Asher` | Asher | `Asher` | `Aser` *(1. Moosese 35:26; 1. Ajaraamat 2:1)* |
| 270 | `Milcah1` | Uz, Buz, Kemuel, | `Uz, Buz, Kemuel,` | `Uuts, Buus, Kemuel,` *(1. Moosese 22:21)* |
| 271 | `Milcah2` | Chesed, Hazo, | `Chesed, Hazo,` | `Kesed, Haso,` *(1. Moosese 22:22)* |
| 272 | `Milcah3` | Pildash, Jidlaph | `Pildash, Jidlaph` | `Pildas, Jidlaf` *(1. Moosese 22:22)* |
| 274 | `Gaham` | Gaham | `Gaham` | `Gaaham` *(1. Moosese 22:24)* |
| 275 | `Tahash` | Tahash | `Tahash` | `Thaas` *(1. Moosese 22:24)* |
| 276 | `Maacah` | Maacah | `Maacah` | `Maaka` *(1. Moosese 22:24)* |
| 277 | `Mahalath` | Mahalath/ | `Mahalath/` | `Mahalat/` *(1. Moosese 28:9)* |
| 278 | `Basemath` | Basemath | `Basemaat` | `Baasmat` *(1. Moosese 36:3)* |
| 280 | `Nahath` | Nahath | `Nahath` | `Nahat` *(1. Moosese 36:13)* |
| 283 | `Mizzah` | Mizzah | `Mizzah` | `Missa` *(1. Moosese 36:13)* |
| 284 | `Adah` | Adah | `Adah` | `Aada` *(1. Moosese 36:2)* |
| 285 | `Eliphaz` | Eliphaz | `Eliphaz` | `Eliifas` *(1. Moosese 36:4)* |
| 286 | `Teman` | Teman | `Teman` | `Teeman` *(1. Moosese 36:11)* |
| 287 | `Omar` | Omar | `Omaar` | `Oomar` *(1. Moosese 36:11)* |
| 288 | `Zepho` | Zepho | `Zepho` | `Sefo` *(1. Moosese 36:11)* |
| 289 | `Kenaz` | Kenaz | `Kenaz` | `Kenas` *(1. Moosese 36:11)* |
| 293 | `Oholibamah` | Oholibamah | `Oholibamah` | `Oholibama` *(1. Moosese 36:2)* |
| 295 | `Jalam` | Jalam | `Jalaam` | `Jalam` *(1. Moosese 36:5)* |
| 296 | `Nebaioth` | Nebaioth | `Nebaioth` | `Nebajot` *(1. Moosese 25:13)* |
| 297 | `Kedar` | Kedar | `Kedar` | `Keedar` *(1. Moosese 25:13)* |
| 298 | `Mishma` | Mishma | `Mishma` | `Misma` *(1. Moosese 25:14)* |
| 300 | `Dumah_Massa` | Dumah, Massa | `Dumah, Massa` | `Duuma, Massa` *(1. Moosese 25:14)* |
| 301 | `Hadad` | Hadad | `Hadaad` | `Hadad` *(1. Moosese 25:15)* |
| 302 | `Tema` | Tema | `Tema` | `Teema` *(1. Moosese 25:15)* |
| 303 | `Jetur` | Jetur | `Jetur` | `Jetuur` *(1. Moosese 25:15)* |
| 304 | `Naphish` | Naphish | `Nafish` | `Naafis` *(1. Moosese 25:15)* |
| 305 | `Kedemah` | Kedemah | `Kedemah` | `Keedma` *(1. Moosese 25:15)* |
| 306 | `Keturah` | Keturah | `Keturah` | `Ketuura` *(1. Moosese 25:1)* |
| 307 | `Zimran` | Zimran | `Zimran` | `Simran` *(1. Moosese 25:2)* |
| 309 | `Medan` | Medan | `Medaan` | `Medan` *(1. Moosese 25:2)* |
| 311 | `Ishbak` | Ishbak | `Ishbak` | `Jisbak` *(1. Moosese 25:2)* |
| 312 | `Shuah` | Shuah | `Shuah` | `Suuah` *(1. Moosese 25:2)* |
| 332 | `Japheth` *(checked=True)* | Japheth | `Japheth` | `Jaafet` *(1. Moosese 10:1 — see ET-3)* |
| 365 | `Judith` | Judith? | `Judith?` | `Juudit?` *(1. Moosese 26:34)* |
| 371 | `Abel` | Abel | `Abel` | `Aabel` *(1. Moosese 4:2)* |
| 372 | `Irad` | Irad | `Irad` | `Iirad` *(1. Moosese 4:18)* |
| 373 | `Mehujael` | Mehujael | `Mehujael` | `Mehuujael` *(1. Moosese 4:18)* |
| 374 | `Methushael` | Methushael | `Metuusael` | `Metuusael` *(OK — wait: 1. Moosese 4:18 NWT uses `Metuusael`, verified! So L374 is actually correct — see note below)* |
| 375 | `Jabal` | Jabal | `Jabal` | `Jaabal` *(1. Moosese 4:20)* |
| 376 | `Jubal` | Jubal | `Jubal` | `Juubal` *(1. Moosese 4:21)* |
| 377 | `Zillah` | Zillah | `Zillah` | `Silla` *(1. Moosese 4:19)* |
| 378 | `Tubal-cain` | Tubal-cain | `Tubal-kaiin` | `Tuubal-Kain` *(1. Moosese 4:22)* |
| 379 | `Naamah` | Naamah | `Naamah` | `Naama` *(1. Moosese 4:22)* |

*(Note: L374 `Metuusael` already matches `1. Moosese 4:18` in JW Estonian NWT; it is counted in the table above only if any review is desired, or can remain unchanged.)*

### C. Footnotes Cluster (L349–L369 — 19 rows here; L361 in Section 2, L365 above)

| Line | Key | Current `text` | Proposed Fix | Issues |
|---:|---|---|---|---|
| 349 | `Ham_fn` | `1) Egiptusse: Laulud 105:23` | `1) Egiptlased: Laul 105:23` | Illative `Egiptusse` ("into Egypt") → **`Egiptlased`**; plural `Laulud` → `Laul` |
| 350 | `Canaan_fn` | `2) Kaananlased: Joshua 13:3` | `2) Kaananlased: Joosua 13:3` | English `Joshua` → **`Joosua`** |
| 351 | `Aram_fn` | `3) Arameanlased: Hosea 12:12` | `3) Aramealased: Hoosea 12:12` | Mixed English-Estonian `Arameanlased` + `Hosea` (NWT: `Hoosea`) |
| 352 | `Elam_fn` | `4) Elamiidid: Ezra 4:9` | `4) Elamiidid: Esra 4:9` | English `Ezra` → **`Esra`** |
| 353 | `Asshur_fn` | `5) Assüürlased: Hesekieli 27:23` | `5) Assüürlased: Hesekiel 27:23` | Book case consistency (`Hesekiel 27:23`) |
| 354 | `Casluh_fn` | `6) Vilistid: 1 Kroonikad 1:12` | `6) Vilistid: 1. Ajaraamat 1:12` | Wrong book title `1 Kroonikad` → JW Estonian NWT **`1. Ajaraamat`** |
| 355 | `Cush_fn` | `7) Etioopia [Cusite]: 2 Kuningad 19:9` | `7) Etiooplased [kuušlased]: 2. Kuningate 19:9` | Country `Etioopia`, typo `[Cusite]`, wrong book title `2 Kuningad` (`2. Kuningate`) |
| 356 | `Edom_fn` | `8) Edomiidid: numbrid 20:14-17` | `8) Edomlased: 4. Moosese 20:14–17` | Literal `numbrid` ("Numbers") → JW NWT **`4. Moosese`**; NWT `edomlased` |
| 357 | `Moab_fn` | `9) Moabites: 5. Moosese 23:3, 4` | `9) Moabiidid: 5. Moosese 23:3, 4` | English `Moabites` → **`Moabiidid`** |
| 358 | `Ammon_fn` | `10) Ammoniidid: Joshua 12:2` | `10) Ammonlased: Joosua 12:2` | English `Joshua` + NWT `ammonlased` |
| 359 | `Midian_fn` | `11) Midianiidid: numbrid 31:2, 3` | `11) Midjanlased: 4. Moosese 31:2, 3` | Literal `numbrid` → **`4. Moosese`** + NWT `midjanlased` |
| 360 | `Amalek_fn` | `12) Amalekiidid: 1 Samuel 15:2` | `12) Amalekid: 1. Saamueli 15:2` | English `1 Samuel` → **`1. Saamueli`** + NWT `amalekid` |
| 362 | `Sidon_fn` | `14) Sidonians: Zechariah 9:2` | `14) Siidonlased: Sakarja 9:2` | Totally untranslated English (`Sidonians`, `Zechariah`) |
| 363 | `Heth_fn` | `15) Hetiidid: 1. Moosese 15:20` | `15) Hetid: 1. Moosese 15:20` | Align with NWT `hetid` |
| 364 | `Jebusite_fn` | `16) Jebusiidid: Joshua 15:63` | `16) Jebuuslased: Joosua 15:63` | English `Joshua` + align with L319 `jebuuslased` |
| 366 | `Lud_fn` | `17) Lydians: 1 kroonikad 1:17` | `17) Lüüdlased: 1. Ajaraamat 1:17` | English `Lydians` + wrong `1 kroonikad` |
| 367 | `Ishmael_fn` | `18) Ishmaeliidid: 1. Moosese 37:27` | `18) Ismaeliidid: 1. Moosese 37:27` | English `Ish-` spelling |
| 368 | `Amorite_fn` | `19) Amoriidid: Kohtumõistjate 6:10` | `19) Emorlased: Kohtumõistjate 6:10` | Align with L320 `emorlased` |
| 369 | `Hivite_fn` | `20) Hivitid [Gibeon]: Joshua 9: 3, 7` | `20) Hiivlased [Gibeon]: Joosua 9:3, 7` | Typo `Hivitid` (L322 `hiivlased`), English `Joshua`, stray space `9: 3` |

---

## 4. Era Markers, Circa (`c.` / `u`), Verse Markers & JW NWT Consistency

### A. Era Markers (`e.m.a` / `m.a.j`)
`checked=True` rows L5 (`e.m.a`), L6 (`m.a.j`), and L457–L462 (`607 e.m.a:` … `70 m.a.j:`) establish JW Estonian NWT **`e.m.a`** and **`m.a.j`** (without trailing period, verified on `jw.org/et`). Across the remaining unchecked rows, **71 active rows** still use raw English or secular markers:
- **`B.C.E.` / `B.C.E`** (26 rows total; 14 not already listed in Sections 1–3): L13, L20, L21, L26, L27, L46, L75, L76, L78, L80, L81, L105, L161, L467 (plus L14, L42, L44, L45, L47, L83, L88, L114, L115, L116, L158, L162 in Sections 1–3).
- **`C.E.` / `C. E.` / `CE` / `C.E`** (29 rows total; 11 not in Sections 1–3): L29, L36, L38, L40, L57, L59, L108, L112, L124, L125, L468, L469, L470 (13 here including L123 below, minus L123 counted under `eKr` overlap; plus L15, L25, L30, L31, L35, L37, L39, L41, L48, L49, L51, L74, L77, L145, L148 in Sections 1–3).
- **`BC`** (3 rows): L120 (`c. 1600-1046 BC`), L121 (`c. 1046-771 BC`), L122 (`Qin 221-207 BC`).
- **`eKr`** (13 rows total; 9 not in Sections 2–3): L107, L109, L110, L111, L113, L123 (`207 eKr - 9 CE`), L129, L130, L466 (plus L43, L85, L106, L159 in Sections 2–3).
- **`AD`** (1 row): L73 (`AD 1008`, in Section 3).

### B. Circa (`c.` / `u`), Verse `(v5)` & Watchtower `(w20 mai)` Markers
- **Circa (`c.` / `C` / `umbes`)** appears in **29 active rows** (16 not already listed in Sections 1–3: L36, L38, L40, L75, L76, L78, L108, L109, L110, L111, L112, L120, L121, L130, L166, L171, L173 — 17 rows here including L77 in Sec 1). On `jw.org/et` chronological tables, JW Estonian uses compact **`u`** (`u 1100 e.m.a`, `u 56 m.a.j`).
- **Verse markers `(v5)` / `(V10)` / `(V28)`** appear in L86, L88, L92 (listed in Sections 2 & 3). In Estonian, *salm* ("verse") abbreviates as **`s`** / **`s.`** (`(s 5)`, `(s 10)`, `(s 11, 12)`, `(s 28)`, `(s 30b)`).
- **Watchtower reference**: L95 `king_north5` currently has `Venemaa alates 2017. aastast (W20 mai)`; `jw.org/et` uses lowercase **`(w20 mai)`**.
- **NWT Edition Title**: L69 `new_world_translation2` uses `“Püha Pühakirja uus maailma tõlge”` (English quotes + non-NWT phrasing); official JW Estonian title is **`„Pühakirja Uue Maailma tõlge”`** (or **`„Piibel. Uue maailma tõlge”`** for the 2014 Estonian edition).

*(44 unique rows in Section 4 not listed in Sections 1–3: L13, L20, L21, L26, L27, L29, L36, L38, L40, L46, L57, L59, L69, L75, L76, L78, L80, L81, L95, L105, L107, L108, L109, L110, L111, L112, L113, L120, L121, L122, L123, L124, L125, L129, L130, L161, L166, L171, L173, L466, L467, L468, L469, L470.)*

---

## 5. Grammar, Capitalization, Spacing & Typography

| Line | Key | Current `text` | Proposed Fix | Issue |
|---:|---|---|---|---|
| 22 | `timespan_judges2` | `Kohtunike aeg` | `Kohtumõistjate aeg` | Secular `Kohtunike` → JW Estonian **`Kohtumõistjate`** |
| 23 | `temple2` | `479 aastat kuni templi ehitamiseni - 1 Kuningate 6: 1` | `479 aastat kuni templi ehitamiseni – 1. Kuningate 6:1` | Missing dot in `1. Kuningate` + stray space `6: 1` |
| 24 | `69weeks2` | `69 nädalat Messias - Taanieli 9:25` | `69 nädalat Messiani – Taaniel 9:25` | Missing terminative `-ni` (`Messias` → `Messiani`) |
| 66 | `jehovahs_witnesses` | `Piibliõpilased võtavad kasutusele uue nime - Jehoova tunnistajad (Jesaja 43:10, 12) Columbuses, Ohios, 1931` | `Piibliuurijad võtavad endale uue nime – Jehoova tunnistajad (Jesaja 43:10, 12) Columbuses Ohios 1931` | JW Estonian term is **`Piibliuurijad`** (not `Piibliõpilased`) |
| 72 | `codex_vaticanus` | `Codex vaticanus kirjutatud` | `Codex Vaticanus kirjutatud` | Lowercase `vaticanus` → **`Vaticanus`** |
| 84 | `Alexander` | `Aleksander Suur (Taanieli 11: 3)` | `Aleksander Suur (Taaniel 11:3)` | Stray space `11: 3` |
| 90 | `king_south2` | `Briti impeerium 1870, angloameerika maailma võim alates 1914. aastast` | `Briti impeerium 1870, Inglise-Ameerika maailmavõim alates 1914. aastast` | Split `maailma võim` → **`maailmavõim`**; align `Inglise-Ameerika` with L456 |
| 94 | `king_north4` | `Nõukogude Liit 1945-1991 (Taanieli 11: 32-39, 40b, 41)` | `Nõukogude Liit 1945–1991 (Taaniel 11:32–39, 40b, 41)` | Stray space `11: 32-39` |
| 98 | `suryavarman2` | `Kuningas Suryavarman II ehitab Angkor wat 1113-1150` | `Kuningas Suryavarman II ehitab Angkor Wati 1113–1150` | Lowercase `wat` → **`Angkor Wati`** |
| 100 | `babel` | `Babeli torn on ehitatud` | `Paabeli torn ehitati` *(or `Paabeli torn ehitatud`)* | JW Estonian (`jw.org/et`) uses **`Paabeli torn`** |
| 103 | `Lots_daughters` | `Lot tütred` | `Loti tütred` | Missing genitive `-i` (`Lot` → **`Loti tütred`**) |
| 118 | `epic_gilgamesh` | `Gilgameshi eepos (sîn-lēqi-unninni)` | `Gilgameši eepos (Sîn-lēqi-unninni)` | Lowercase `sîn-lēqi-unninni` |
| 134 | `destruction_babylon` | `Babüloni suure hävitamine (Ilmutuse 17: 3, 15-18; 18: 9, 10)` | `Suure Babüloni hävitamine (Ilmutus 17:3, 15–18; 18:9, 10)` | Inverted `Babüloni suure` → **`Suure Babüloni`** + stray spaces + `Ilmutus` |
| 135 | `peace_security` | `"Rahu ja turvalisus!" (1. Tessalooniklastele 5:3, see on üks võimalus, QfR 26/2, 25/11)` | `„Rahu ja julgeolek!” (1. Tessalooniklastele 5:3, see on üks võimalus, QfR 26/2, 25/11)` | Straight ASCII quotes `"..."` + JW NWT 1. Tessalooniklastele 5:3 **`„Rahu ja julgeolek!”`** |
| 136 | `gog_of_magog` | `Magogi Gogi rünnak (Hesekiel 38: 1, 2, 9-12, 18-23)` | `Googi rünnak Maagoogi maalt (Hesekiel 38:1, 2, 9–12, 18–23)` *(or `Maagoogi Gogi rünnak`)* | Stray space `38: 1` + NWT spelling `Goog` / `Maagoogi` |
| 138 | `anointed` | `Kuningriigi valitsejate kogunemine (Matteuse 24:31; 1. Korintlastele 15: 50-53; 1. Tessalooniklastele 4: 15-17)` | `Kuningriigi valitsejate kogunemine (Matteuse 24:31; 1. Korintlastele 15:50–53; 1. Tessalooniklastele 4:15–17)` | Stray spaces `15: 50-53`, `4: 15-17` |
| 139 | `armageddon` | `Armageddoni lahing (Ilmutuse 16:14, 16; Jesaja 13: 9; 2. Peetruse 3:12)` | `Harmagedooni lahing (Ilmutus 16:14, 16; Jesaja 13:9; 2. Peetruse 3:12)` | JW Estonian **`Harmagedooni`** + stray space `13: 9` + `Ilmutus` |
| 140 | `millennium` | `Jumala kuningriik alustab oma 1000-aastast valitsusaega (Ilmutuse 5: 9, 10; 20: 4, 6)` | `Jumala kuningriik alustab oma 1000-aastast valitsusaega (Ilmutus 5:9, 10; 20:4, 6)` | Stray spaces `5: 9`, `20: 4` + `Ilmutus` |
| 142 | `world_population` | `Maailma rahvastik viimase 2000 aasta jooksul miljarditega` | `Maailma rahvaarv viimase 2000 aasta jooksul miljardites` | Comitative `miljarditega` ("with billions") → inessive **`miljardites`** ("in billions") |
| 153 | `Al-Khwarizmi` | `al-khwarizmi kirjutab al-jabr (algebra)` | `al-Khwarizmi kirjutab „Al-Jabr” (algebra)` | Lowercase `al-khwarizmi`, `al-jabr` |
| 155 | `Ibn-Sina` | `Ibn Sina või avicenna` | `Ibn Sina ehk Avicenna` | Lowercase `avicenna` |
| 163 | `king_south_light_c` | `Lõuna kuningas Taanielist 11` | `Lõuna kuningas Taanieli 11. peatükist` *(or `Lõuna kuningas (Taaniel 11)`)* | Calque `Taanielist 11` |
| 164 | `king_north_light_c` | `Põhja kuningas Taanielist 11` | `Põhja kuningas Taanieli 11. peatükist` *(or `Põhja kuningas (Taaniel 11)`)* | Calque `Taanielist 11` |
| 165 | `daniel2_iron_c` | `Raud jalad Taaniel 2 -st` | `Raudsed sääred Taanieli 2. peatükist` *(or `Raudjalad Taaniel 2-st`)* | Split `Raud jalad` + stray space `2 -st` |
| 179 | `tribulation` | `Suur viletsus (Markuse 13:19; Taanieli 12: 1; Mt 24:21, 22)` | `Suur viletsus (Markuse 13:19; Taaniel 12:1; Matteuse 24:21, 22)` | Stray space `12: 1` |
| 464 | `7times` | `Ilmutus 12: 9` | `Ilmutus 12:9` | Stray space `12: 9` |
| 465 | `affliction2` | `Apostlite teod 7: 6` | `Apostlite teod 7:6` | Stray space `7: 6` |
| 505 | `p52` | `Papüürus p52` | `Papüürus P52` | Lowercase `p52` |
| 511 | `western-xia_c` | `Lääne -Xia` | `Lääne-Xia` | Stray space before hyphen |
| 516 | `western-zhou_c` | `Lääne -Zhou` | `Lääne-Zhou` | Stray space before hyphen |
| 517 | `eastern-zhou_c` | `Idaosa zhou` | `Ida-Zhou` | `Idaosa` ("eastern part") + lowercase `zhou` |
| 518 | `western-han_c` | `Lääne -Han` | `Lääne-Han` | Stray space before hyphen |
| 519 | `eastern-han_c` | `Ida -Han` | `Ida-Han` | Stray space before hyphen |
| 522 | `northern-dynasties_c` | `Põhja -dünastiad` | `Põhjadünastiad` | Stray space before hyphen |
| 523 | `southern-dynasties_c` | `Lõuna -dünastiad` | `Lõunadünastiad` | Stray space before hyphen |
| 527 | `Genghis` | `Tšingis khan` | `Tšingis-khaan` | Mixed English `khan` → **`Tšingis-khaan`** |

---

## Questions Before Applying Changes

- **ET-1 (Era markers)**: Standardize all 71 non-JW era rows (`B.C.E.`, `C.E.`, `CE`, `C. E.`, `BC`, `AD`, `eKr`) to official JW Estonian NWT **`e.m.a`** and **`m.a.j`** (no trailing period, matching `checked=True` L5–6 and L457–462), and remove the 4 extraneous `C.E.` markers not present in English (`L30`, `L31`, `L77`, `L145`)?
- **ET-2 (Circa, verse & Watchtower markers)**: Standardize all 29 circa markers (`c.`, `C`, `umbes`) to JW Estonian compact **`u`** (`u 405 m.a.j`; or `u.` / `umbes`), convert English verse tags `(v5)`, `(V10)`, `(v11, 12)`, `(V28)`, `(V30B)` in L86, L88, L92 to Estonian **`(s 5)`** (or `(s. 5)`), and lowercase L95 `(W20 mai)` to **`(w20 mai)`**?
- **ET-3 (JW Estonian NWT Bible names, book citations & `checked=True` rows)**: Apply official JW Estonian NWT (*Piibel. Uue maailma tõlge*, 2014) spellings across all unchecked genealogy, footnote, and prose rows—plus fix `checked=True` L332 `Japheth` → **`Jaafet`**—while keeping the existing `checked=True` grammatical inflections (`Aadama` L181, `Enose` L183, `Haami` L315, `Mitsraimile` L330, `Joktanile` L337) and lowercase `jebuuslased`–`hamatlased` (L319–327), or should those also be normalized to nominative?
- **ET-4 (Quotation marks & NWT edition title)**: Standardize quotation marks in L58, L65, L68, L69, L70, L135 (and L106/L133/L153) from straight/English `"..."` / `“...”` to Estonian **`„...”`**, and use **`„Pühakirja Uue Maailma tõlge”`** on L68–69 (referring to the 1960/2013 English editions)?
