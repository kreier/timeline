# Audit & Proposed Fixes for db/dictionary_bg.csv (Branch 6.12)

## Applied Status (2026-12-07, branch 6.12)

- **Updated rows:** **159** active rows in [dictionary_bg.csv](../dictionary_bg.csv) (column 1 `text` only; header, 33 `deprecated` rows, `L2 version = 6.12`, and all non-`text` columns preserved unchanged). *(Of the 166 rows flagged in the audit, 7 needed no change upon verification: `L135 peace_security` retained `QfR 26/2, 25/11`, `L167 nguyen_dynasty_c` retained `Нгуен`, `L246 Bethuel` `Ватуил`, `L277 Mahalath` `Махалат/`, `L296 Nebaioth` `Наваиот`, `L367 Ishmael_fn` `Исмаилтяни` verified against `jw.org/bg` Gen 37:27, and `L517 eastern-zhou_c` `Източна Джоу`.)*
- **Confirmed conventions applied:**
  - **Sections 1–3 & 5:** Applied all unambiguous fixes (homonyms `to`, `affliction`, `gonghe`, `Job`, `Basemath`, `Ham`, `southern-song_c`, `northern-song_c`; `Angloamerica2` `стъпалата` + `световна сила`; `daniel2_5`, `daniel2_8`; `(w20 май)` on `king_north5`; `7times2` `7 времена`; `David`, `joshua2`, `Arkite`, `Arvadite`, `revival_le_dynasty_c`, Genesis/Judges/Kings/Prophets, and grammar/typography fixes).
  - **BG-1 (Era markers):** Standardized all secular/Christian era markers (`г. сл. Хр.`, `г. пр. Хр.`, `г. сл.н.е.`) to JW Bulgarian NWT `г. пр.н.е.` / `г. н.е.`.
  - **BG-2 (Circa & verse markers):** Standardized all `около` circa markers on active rows to compact `ок.`, and localized `(в. ...)` verse markers on L86, L88, L92 to `(ст. ...)`.
  - **BG-3 (JW Bulgarian NWT):** Applied official *Превод на новия свят* Bible book names (`Исаия`, `Исус Навиев`, `1 Самуил` / `2 Царе`), theological phrases (`Вавилон Велики`, `Голямо множество`, `Голямото бедствие`, `Царят на севера/юга`), and Genesis/Judges/Kings names.
  - **BG-4 (Latin titles & untranslated names):** Applied Cyrillic with parenthetical Latin on L133 (`Манетон написва „Египтика“ („Aegyptiaca“)`), L149 (`Дионисий Малки (Ексигус), създател на летоброенето „Anno Domini“`), and L166 (`Сребърният кодекс („Codex Argenteus“), ок. 505 г.`).
- **Verification:** Passed (573 lines, 15 columns, LF line endings, 3/3 cuneiform parity, `Barak` L208 includes Deborah and Jael, 0 blank active rows, 0 ZWSP, all NFC).

## Summary of Findings

Out of **539 active** translatable rows in [dictionary_bg.csv](../dictionary_bg.csv) (plus 33 `deprecated` rows), only **26 / 539** are marked `checked=True` (specifically L471–L496 numeric empire/dynasty date ranges). Automated structural/Unicode checks confirm **0** zero-width/Bidi characters, **0** non-NFC decomposed strings, **0** cross-script Latin-in-Cyrillic homoglyphs, **0** blank active rows, and intact Sumerian cuneiform signs on `gilgamesh` (L117), `ur3` (L151), and `hammurabi` (L152), as well as intentional SOV/suffix layout on `age_kings` (L19 `години`) + `became_king` (L50 `става цар на възраст`).

Across the remaining 513 unchecked active rows, **166 active rows** contain critical Google Translate homonym/inversion blunders, Synodal vs. JW NWT Bible book-number mismatches, Anglicized proper names, untranslated Latin/Vietnamese tokens, mixed secular/JW era markers (`г. сл. Хр.` / `г. пр. Хр.` / `г. сл.н.е.` vs. `пр.н.е.` / `н.е.`), and JW Bulgarian NWT (*Превод на новия свят*) inconsistencies:

| Issue Category | Affected Active Rows | Examples |
|---|---:|---|
| **1. Critical factual, copy-paste, dropped-content & homonym bugs** | 16 | `Job` (L226): **`Работа`** ("Work/Employment"!); `Ham` (L315): **`Шунка`** ("Pork ham"!); `Basemath` (L278): **`Базова математика`** ("Basic mathematics"!); `southern-song_c` / `northern-song_c` (L509–510): **`Южна песен` / `Северна песен`** ("Southern/Northern Song" = music!); `gonghe` (L129): **`Окръг Гонхе`** ("District Gonghe" instead of Regency); `to` (L11): **`към`** ("towards" in `1593 to 1473`); `affliction` (L83): **`изгнание`** ("exile"); `daniel2_5` (L449): **`от евреите до Йерусалим`** ("from the Jews to Jerusalem"); `daniel2_8` (L452): **`Власти над Израел`** ("Authorities over Israel"); `Angloamerica2` (L132): **`железни крака`** (iron *legs* instead of *feet* `стъпалата`); `Cush_fn` / `Amalek_fn` (L355, L360): Synodal **`4 Царе`** / **`1 Царе`** instead of NWT `2 Царе` / `1 Самуил`; `David` (L219 `Дейвид`), `joshua2` (L228 `Джошуа`) |
| **2. Severe Google Translate blunders** | 20 | `king_north5` (L95): **`(20 май)`** ("May 20th" instead of `w20 май`); `7times2` (L29): **`7 пъти`** ("7 times/occurrences" instead of `7 времена`); `69weeks` (L15): reflexive **`се кръсти`** ("baptized himself"); `jesus_service` (L25): `3,5 години служение на Исус, екзекутиран` (ambiguous modifier); `temple2` (L23): **`Остават 479 години`** ("479 years remain"); `new_world_translation1` / `2` (L68–69): wrong NWT book title **`„Преводът на Свещеното Писание в Новия свят“`**; `watchtower` (L65): **`„Зионската...“`**; `gilead_school` (L67): **`на понеделник`**; `destruction_babylon` (L134) / `great_crowd` (L141) / `tribulation` (L179) / `king_north1`–`3` (L87, L89, L91, L163–164) |
| **3. Untranslated English/Latin, footnotes & proper names** | 86 | Untranslated `Cainan` (L184), `Aegyptiaca` (L133), `Anno Domini` (L149), `Codex Argenteus` (L166), Vietnamese `Trịnh` / `Nguyễn` (L537); Anglicized biblical names (`Джаред` L186, `Джаир` L211, `Ребека` L247, `Рейчъл` L250, `Бенджамин` L265, `Джудит?` L365, `Джоел` L408, `Арките` L323, `Арвадита` L325, `Мехуджаел` L373, `Джабал` L375, `Джубал` L376); Synodal vs. NWT Genesis/Judges/Kings names (`Сем`, `Кемуил`, `Ибзан`, `Шалум`, `Менахем`, `Пекахия`, `Пеках`, `Мика`, `Даниел`); `Исус Навин` vs. NWT `Исус Навиев` in footnotes (L350, L358, L364, L369); `Юлиус` (L497), `Ломбардско кралство` (L540), `У Чжоу` (L127), `Западен Джоу` (L516) |
| **4. Era / circa / verse markers & JW NWT consistency** | 37 | Secular `г. сл. Хр.` (22 unchecked rows, e.g. L35–41, L48–49, L51, L57, L73–74, L108, L112, L124–125, L148, L462–463, L468–470), `г. пр. Хр.` (L106), and `г. сл.н.е.` (L123) instead of JW NWT `пр.н.е.` / `н.е.` (`от н.е.`); mixed `ок.` vs. `около` across 9 circa rows (L114, L116, L120–121, L159, L173); verse markers `(в. 5)` vs. JW Bulgarian `(ст. 5)` (L86, L88, L92); `Исая` (L66, L139, L426) vs. JW NWT **`Исаия`** |
| **5. Grammar, capitalization, typography & script** | 7 | `temple1` (L14: missing `от`, capitalized `Нисан`/`Зив`), `event_exodus` (L42: capitalized `Нисан`), `joseph_sold` (L82: unnecessary `е бил продаден`), `sheep_goat` (L137: future tense vs. present), `anointed` (L138: `Събрание` vs. `Събиране`), `joseph_jacob_reunited` (L162: past tense `срещнаха`), `Israel` (L238: `Израел` vs. NWT `Израил`) |

*(Note: Numeric parity flagged L62 `IV век` vs. `4th` and L140 `хилядолетно` vs. `1000-year` — both are idiomatic Bulgarian and not errors.)*

---

## 1. Critical Factual, Copy-Paste, Dropped-Content & Homonym Bugs

| Line | Key | English | Current `text` | Proposed Fix | Issue |
|---:|---|---|---|---|---|
| 11 | `to` | `to` | `към` | `до` *(or `–`)* | Used in `python/6000.py` (`{born} {to} {died} {BCE}` → `1593 към 1473 пр.н.е.`, meaning "towards 1473"!); must be `до` or `–` |
| 83 | `affliction` | `400-year affliction (Acts 7:6) – Ishmael 1913 B.C.E.` | `400-годишно изгнание (Деяния 7:6) – Исмаил, 1913 г. пр.н.е.` | `400-годишно потисничество (Деяния 7:6) – Исмаил, 1913 г. пр.н.е.` | Translated `affliction` as **`изгнание`** ("exile", colliding with L28); Bulgarian NWT Acts 7:6 uses `потискат` (`потисничество`) |
| 129 | `gonghe` | `Gonghe Regency 841-828 B.C.E.` | `Окръг Гонхе, 841–828 г. пр.н.е.` | `Регентство Гунхе, 841–828 г. пр.н.е.` | **`Окръг`** ("district/county") mistranslates "Regency" |
| 132 | `Angloamerica2` | `The Anglo-American World Power is symbolized by the feet of iron mixed with clay in the prophecy in Daniel 2:33, 41-43` | `Англо-американската империя е символизирана от железни крака, смесени с глина, в пророчеството от Даниил 2:33, 41–43` | `Англо-американската световна сила е символизирана от стъпалата от желязо, смесено с глина, в пророчеството от Даниил 2:33, 41–43` | **`железни крака`** = "iron legs" (Rome, L165!) instead of Daniel 2:33 **`стъпалата`** ("feet"); also NWT term is `световна сила` (matching L90, L455) |
| 134 | `destruction_babylon` | `Destruction of Babylon the Great (Revelation 17:3, 15-18; 18:9, 10)` | `Унищожението на Великата Вавилон (Откровение 17:3, 15–18; 18:9, 10)` | `Унищожението на Вавилон Велики (Откровение 17:3, 15–18; 18:9, 10)` | Gender mismatch (`Великата` fem. + `Вавилон` masc.); JW NWT Rev 17:5 / 18:2 uses **`Вавилон Велики`** |
| 219 | `David` | `David` | `Дейвид` | `Давид` | English given-name transliteration instead of biblical King **`Давид`** |
| 226 | `Job` | `Job` | `Работа` | `Йов` | **Google Translate homonym**: `Job` = "work/employment" (`Работа`) instead of **`Йов`** |
| 228 | `joshua2` | `Joshua` | `Джошуа` | `Исус Навиев` *(or `Исус Навин`)* | English given-name transliteration instead of biblical **`Исус Навиев`** (JW NWT) |
| 278 | `Basemath` | `Basemath` | `Базова математика` | `Васемата` *(or `Васемат`)* | **Google Translate split-word hallucination**: `Base` + `math` = "Basic mathematics"! JW NWT Gen 36:3 uses **`Васемата`** |
| 315 | `Ham` | `Ham` | `Шунка` | `Хам` | **Google Translate homonym**: `Ham` = cured pork meat (`Шунка`) instead of Noah's son **`Хам`** |
| 355 | `Cush_fn` | `7) Ethiopians [Cushites]: 2 Kings 19:9` | `7) Етиопски [кушитски]: 4 Царе 19:9` | `7) Етиопци [хусити]: 2 Царе 19:9` | Synodal book numbering **`4 Царе`** (whereas L23 uses NWT `1 Царе` = 1 Kings) + adjective `Етиопски` instead of plural noun `Етиопци` (see Q3) |
| 360 | `Amalek_fn` | `12) Amalekites: 1 Samuel 15:2` | `12) Амаликити: 1 Царе 15:2` | `12) Амаликитци: 1 Самуил 15:2` | Synodal **`1 Царе`** (= 1 Samuel in Synodal, colliding with NWT 1 Kings at L23!) + demonym `Амаликитци` (see Q3) |
| 449 | `daniel2_5` | `of Jews to Jerusalem` | `от евреите до Йерусалим` | `на юдеите в Йерусалим` *(or `на евреите в Йерусалим`)* | Inverted prepositions **`от ... до`** ("from the Jews to Jerusalem") following L448 `Кир постановява завръщането` |
| 452 | `daniel2_8` | `Rules over Israel` | `Власти над Израел` | `Властва над Израил` *(or `Управлява над Израил`)* | **`Власти`** reads `Rules` as plural noun ("Authorities") instead of 3sg verb |
| 509 | `southern-song_c` | `Southern Song` | `Южна песен` | `Южна Сун` | **Google Translate homonym**: `Song` = musical song (`песен`) instead of Chinese dynasty **`Сун`** |
| 510 | `northern-song_c` | `Northern Song` | `Северна песен` | `Северна Сун` | **Google Translate homonym**: `Song` = musical song (`песен`) instead of Chinese dynasty **`Сун`** |

---

## 2. Severe Google Translate Blunders

| Line | Key | English | Current `text` | Proposed Fix | Issue |
|---:|---|---|---|---|---|
| 15 | `69weeks` | `Jesus baptized autumn 29 C.E.` | `Исус се кръсти през есента на 29 г. сл. Хр.` | `Исус е кръстен през есента на 29 г. н.е.` | Reflexive **`се кръсти`** sounds active/self-administered; passive `е кръстен` + JW era `н.е.` |
| 23 | `temple2` | `479 years until the temple construction – 1 Kings 6:1` | `Остават 479 години до започването на строежа на храма – 1 Царе 6:1` | `479 години до започването на строежа на храма – 1 Царе 6:1` | Spurious verb **`Остават`** ("479 years remain") instead of neutral duration |
| 25 | `jesus_service` | `3.5 years of Jesus’ service, executed Nisan 14, 33 C.E.` | `3,5 години служение на Исус, екзекутиран на 14 нисан 33 г. сл. Хр.` | `3,5 години служба на Исус; екзекутиран на 14 нисан 33 г. н.е.` | Awkward attachment of `екзекутиран` after `служение`; semicolon clarifies Jesus is executed + JW `н.е.` |
| 29 | `7times2` | `7 times – 2520 years to the Messianic Kingdom 1914 C.E. (Daniel 4:23)` | `7 пъти – 2520 години до Месианското царство, 1914 г. сл. Хр. (Даниил 4:23)` | `7 времена – 2520 години до Месианското царство, 1914 г. н.е. (Даниил 4:23)` | **`7 пъти`** = "7 occurrences/multiplicative times"; Daniel 4:23 in Bulgarian NWT uses **`времена`** |
| 45 | `event_destruction_jerusalem1` | `Destruction of Jerusalem 607 B.C.E. by Babylon, 390 years after the division of the kingdom (Ezekiel 4:5)` | `Разрушаването на Ерусалим през 607 г. пр.н.е. от Вавилон, 390 години след разделянето на царството (Езекиил 4:5)` | `Разрушаването на Йерусалим през 607 г. пр.н.е. от Вавилон, 390 години след разделянето на царството (Езекиил 4:5)` | Protestant spelling `Ерусалим` inconsistent with **`Йерусалим`** on L36, L46–48, L446, L449, L453 |
| 59 | `cornelius` | `Cornelius baptized at the end of 70 weeks (Daniel 9:24) in 36 C.E.` | `Корнелиус е бил кръстен в края на 70-те седмици (Даниил 9:24) през 36 г. сл. Хр.` | `Корнилий е кръстен в края на 70-те седмици (Даниил 9:24) през 36 г. н.е.` | English `Корнелиус` → Bulgarian NWT **`Корнилий`**; `е бил кръстен` → `е кръстен`; `сл. Хр.` → `н.е.` |
| 65 | `watchtower` | `First issue of “Zion’s Watch Tower and Herald of Christ’s Presence” published in 1879` | `Първият брой на списанието „Зионската стражева кула и вестник за присъствието на Христос“ излиза през 1879 г.` | `Първият брой на „Сионска стражева кула и вестник за присъствието на Христа“ излиза през 1879 г.` | English phonetic **`Зионската`** instead of official JW Bulgarian **`Сионска стражева кула...`** (`jw.org/bg`) |
| 67 | `gilead_school` | `Watchtower Bible School of Gilead begins on Monday, February 1, 1943` | `Библейското училище „Стражевата кула“ в Гилеад започва на понеделник, 1 февруари 1943 г.` | `Библейското училище Гилеад на „Стражева кула“ започва в понеделник, 1 февруари 1943 г.` | Wrong preposition **`на понеделник`** (→ `в понеделник`) + official JW Bulgarian name is `Библейското училище Гилеад на „Стражева кула“` |
| 68 | `new_world_translation1` | `“New World Translation of the Holy Scriptures” released in Manchester, England on June 18, 1960, reintroduces the name Jehovah in many parts of the Bible` | `„Преводът на Свещеното Писание в Новия свят“, издаден в Манчестър, Англия, на 18 юни 1960 г., отново въвежда името Йехова в много части от Библията` | `„Свето писание — Превод на новия свят“, издаден в Манчестър, Англия, на 18 юни 1960 г., възстановява името Йехова на много места в Библията` | Literal mistranslation **`в Новия свят`** ("in the New World") instead of **`Превод на новия свят`** |
| 69 | `new_world_translation2` | `Revised “New World Translation of the Holy Scriptures” released at annual meeting 2013, optimized to be used digitally and online` | `Преработеното издание на „Превод на Свещеното Писание в Новия свят“ беше представено на годишната среща през 2013 г., като е оптимизирано за използване в цифров формат и онлайн` | `Преработеното издание на „Свето писание — Превод на новия свят“ излиза на годишното събрание през 2013 г., оптимизирано за цифрово и онлайн използване` | Same title error **`в Новия свят`** + `годишното събрание` |
| 71 | `codex_sinaiticus` | `Codex Sinaiticus written` | `Написаният „Синайски кодекс“` | `Написването на „Синайския кодекс“` *(or `Написан е „Синайският кодекс“`)* | `Написаният ...` means "The written Codex Sinaiticus" (missing predicate); align with L72 `Написването на „Кодекс Ватиканус“` |
| 87 | `king_north1` | `King of the North` | `Кралят на Севера` | `Царят на севера` | JW Bulgarian NWT Daniel 11 uses **`Царят на севера`** (matching L164 `Царят на Севера`) |
| 89 | `king_south1` | `King of the South` | `Кралят на Юга` | `Царят на юга` | JW Bulgarian NWT Daniel 11 uses **`Царят на юга`** (matching L163 `Царят на Юга`) |
| 91 | `king_south3` | `King of the South` | `Кралят на Юга` | `Царят на юга` | Same as L89 |
| 95 | `king_north5` | `Russia since 2017 (w20 May)` | `Русия от 2017 г. (20 май)` | `Русия от 2017 г. (w20 май)` *(or `(„Стражева кула“, май 2020)`)* | **`(20 май)`** misreads Watchtower code `w20 May` as calendar date "May 20th" |
| 135 | `peace_security` | `“Peace and security!” (1 Thessalonians 5:3, this is one possibility, QfR 26/2, 25/11)` | `„Мир и сигурност!“ (1 Солунци 5:3, това е една от възможностите, QfR 26/2, 25/11)` | `„Мир и сигурност!“ (1 Солунци 5:3, това е една от възможностите, ВЧ 26/2, 25/11)` *(or keep `QfR 26/2, 25/11`)* | Optional localization of `QfR` (*Questions from Readers* → `ВЧ` *Въпроси на читатели*; note `ru`/`fr` kept `QfR`) |
| 141 | `great_crowd` | `A great crowd survives Armageddon (Revelation 7:9, 14; Psalm 37:9-11)` | `Огромно множество оцелява след Армагедон (Откровение 7:9, 14; Псалом 37:9-11)` | `Голямо множество оцелява след Армагедон (Откровение 7:9, 14; Псалм 37:9-11)` | JW Bulgarian NWT Rev 7:9 uses **`Голямо множество`** (not `Огромно`) + `Псалм` (singular, matching L314) |
| 163 | `king_south_light_c` | `King of the South from Daniel 11` | `Царят на Юга от Даниил 11` | `Царят на юга от Даниил 11` | Capitalization of `юга` (Bulgarian NWT uses lowercase `Царят на юга`) |
| 164 | `king_north_light_c` | `King of the North from Daniel 11` | `Царят на Севера от Даниил 11` | `Царят на севера от Даниил 11` | Capitalization of `севера` (Bulgarian NWT uses lowercase `Царят на севера`) |
| 179 | `tribulation` | `The Great Tribulation (Mark 13:19; Daniel 12:1; Matt 24:21, 22)` | `Голямата скръб (Марко 13:19; Даниил 12:1; Матей 24:21, 22)` | `Голямото бедствие (Марко 13:19; Даниил 12:1; Матей 24:21, 22)` | JW Bulgarian NWT Matthew 24:21 uses **`голямото бедствие`** (Synodal uses `голяма скръб` — see Q3) |

---

## 3. Untranslated English/Latin, Footnotes & Proper Names

### A. Untranslated Tokens, Historical Figures, Dynasties & Empires

| Line | Key | English | Current `text` | Proposed Fix | Issue |
|---:|---|---|---|---|---|
| 53 | `erasmus` | `Greek text of Christian Greek Scriptures published by Desiderius Erasmus of Rotterdam 1516` | `Гръцкият текст на „Християнските гръцки писания“, публикуван от Дезидериус Еразъм от Ротердам през 1516 г.` | `Гръцкият текст на „Християнските гръцки писания“, публикуван от Еразъм Ротердамски през 1516 г.` | Standard Bulgarian historical name is **`Еразъм Ротердамски`** (not `Дезидериус Еразъм от Ротердам`) |
| 79 | `hijrah` | `Hijrah – Journey from Mecca to Medina, July 16, 622` | `Хиджра – пътуването от Мека до Медина, 16 юли 622 г.` | `Хиджра – преселението от Мека в Медина, 16 юли 622 г.` | `преселението от Мека в Медина` is more idiomatic Bulgarian for Hijrah |
| 127 | `wu-zhou` | `690-705 Wu Zhou` | `690–705 У Чжоу` | `690–705 У Джоу` | Russian `Чжоу` clashes with Bulgarian `Джоу` on L159, L516–517 |
| 133 | `Manetho` | `Manetho writes Aegyptiaca` | `Мането написва „Aegyptiaca“` | `Манетон написва „Египтика“ („Aegyptiaca“)` *(or `Манетон написва „Египтика“`)* | Untranslated Latin **`Aegyptiaca`** + standard Bulgarian name **`Манетон`** |
| 149 | `Dionysius_Exiguus` | `Dionysius Exiguus, inventor of Anno Domini` | `Дионисий Ексигус, създател на летоброенето „Anno Domini“` | `Дионисий Малки (Ексигус), създател на летоброенето „Anno Domini“` *(or `„от Рождество Христово“`)* | Traditional Bulgarian name is `Дионисий Малки` (see Q4 on parenthetical Latin) |
| 150 | `Umayyad_c` | `Umayyad` | `Умаяд` | `Омаяди` *(or `Омаядски халифат`)* | Standard Bulgarian historical spelling **`Омаяди`** |
| 166 | `argenteus` | `Codex Argenteus c. 505` | `„Codex Argenteus“, ок. 505 г.` | `Сребърният кодекс („Codex Argenteus“), ок. 505 г.` *(or `„Кодекс Аргентеус“, ок. 505 г.`)* | Raw Latin `Codex Argenteus` (see Q4) |
| 167 | `nguyen_dynasty_c` | `Nguyễn` | `Нгуен` | `Династия Нгуен` *(or `Нгуен`)* | Matches compact box label `Нгуен` (optional; fine as is, flagged for consistency check with L178/L508) |
| 178 | `sui_dynasty_c` | `Sui` | `Суи` | `Суй` | Inconsistent with L177 **`Суй`** |
| 497 | `Julius` | `Julius` | `Юлиус` | `Юлий` | Anglicized/Germanic `Юлиус` → standard Bulgarian **`Юлий`** |
| 504 | `oxyrhynchus` | `Oxyrhynchus Papyri` | `Папируси от Оксиринх` | `Оксиринхски папируси` *(or keep `Папируси от Оксиринх`)* | Standard scholarly phrasing `Оксиринхски папируси` |
| 507 | `ming-dynasty_c` | `Ming dynasty in imperial China` | `Династията Мин в имперски Китай` | `Династия Мин в императорски Китай` | `имперски` → `императорски Китай` |
| 516 | `western-zhou_c` | `Western Zhou` | `Западен Джоу` | `Западна Джоу` | Masculine `Западен` mismatches feminine `Източна Джоу` (L517) / `Западна Хан` (L518) / `Източна Хан` (L519) |
| 517 | `eastern-zhou_c` | `Eastern Zhou` | `Източна Джоу` | `Източна Джоу` *(check gender consistency with L516)* | Paired with L516 so both read feminine (`Западна Джоу` / `Източна Джоу`, agreeing with *династия*) |
| 532 | `Mamluk_c` | `Mamluk Sultanate` | `Мамелюкски султанат` | `Мамлюкски султанат` | Standard Bulgarian spelling **`Мамлюкски султанат`** |
| 535 | `tran_dynasty_c` | `Trần dynasty` | `Династия Тран` | `Династия Чан` | Standard Bulgarian Cyrillic rendering of Vietnamese `Trần` is **`Чан`** |
| 537 | `revival_le_dynasty_c` | `Trịnh lords and Nguyễn lords` | `Господарите Trịnh и господарите Nguyễn` | `Владетелите Чин и владетелите Нгуен` *(or `Родовете Чин и Нгуен`)* | **Untranslated Vietnamese Latin tokens** `Trịnh` and `Nguyễn` with diacritics inside Cyrillic dictionary! |
| 540 | `lombard_c` | `Lombard Kingdom` | `Ломбардско кралство` | `Лангобардско кралство` | Standard Bulgarian historical name for the 568–774 kingdom is **`Лангобардско кралство`** |

### B. Genealogies, Judges, Kings & Prophets — Anglicisms & Synodal vs. JW NWT Mismatches

Verification on `jw.org/bg` (*Превод на новия свят*) shows two distinct layers of issues in L181–L434:
1. **Unambiguous English/MT transliterations** (`Дейвид`, `Джошуа`, `Джаред`, `Джаир`, `Ребека`, `Рейчъл`, `Бенджамин`, `Джеуш`, `Джалам`, `Джетур`, `Джокшан`, `Джидлаф`, `Мехуджаел`, `Джабал`, `Джубал`, `Джудит?`, `Джоел`, `Арките`, `Арвадита`) — these are not valid in *any* Bulgarian Bible and must be fixed.
2. **Older Synodal/Protestant spellings vs. official JW Bulgarian NWT (`Превод на новия свят`)** (`Отниил` vs. `Готониил`, `Ехуд` vs. `Аод`, `Шамгар` vs. `Самегар`, `Барак`/`Яел` vs. `Варак`/`Яил`, `Гидеон` vs. `Гедеон`, `Ибзан` vs. `Ивцан`, `Илон` vs. `Елон`, `Сем` vs. `Сим`, `Рубен` vs. `Рувим`, `Леви` vs. `Левий`, `Куш` vs. `Хус`, `Ашур` vs. `Асур`, `Шалум` vs. `Салум`, `Менахем` vs. `Манаим`, `Пекахия` vs. `Факия`, `Пеках` vs. `Факей`, `Мика` vs. `Михей`, `Даниел` vs. `Даниил`) — see **Question BG-3**.

| Line | Key | English | Current `text` | Proposed JW NWT (`jw.org/bg`) | Issue |
|---:|---|---|---|---|---|
| 184 | `Kenan` | `Kenan (Cainan)` | `Кенан (Cainan)` | `Кенан (Каинан)` | Untranslated Latin **`(Cainan)`** |
| 185 | `Mahalalel` | `Mahalalel (Mahalaleel)` | `Махалалел (Махалалеел)` | `Маалалеил (Малелеил)` | Variant spelling vs. NWT `Маалалеил` |
| 186 | `Jared` | `Jared` | `Джаред` | `Яред` | English transliteration **`Джаред`** |
| 191 | `Shem` | `Shem` | `Сем` | `Сим` | NWT Gen 10:1 uses **`Сим`** |
| 193 | `Shelah` | `Shelah` | `Шела` | `Сала` | NWT Gen 11:12 uses **`Сала`** |
| 196 | `Reu` | `Reu` | `Реу` | `Рагав` | NWT Gen 11:18 uses **`Рагав`** |
| 205 | `Othniel` | `Othniel` | `Отниил` | `Готониил` | NWT Judges uses **`Готониил`** |
| 206 | `Ehud` | `Ehud` | `Ехуд` | `Аод` | NWT Judges uses **`Аод`** |
| 207 | `Shamgar` | `Shamgar` | `Шамгар` | `Самегар` | NWT Judges uses **`Самегар`** |
| 208 | `Barak` | `Barak, Deborah, Jael` | `Барак, Девора, Яел` | `Варак, Девора, Яил` | All 3 names present; NWT uses **`Варак, Девора, Яил`** |
| 209 | `Gideon` | `Gideon` | `Гидеон` | `Гедеон` | NWT Judges uses **`Гедеон`** |
| 211 | `Jair` | `Jair` | `Джаир` | `Яир` | English transliteration **`Джаир`** |
| 213 | `Ibzan` | `Ibzan` | `Ибзан` | `Ивцан` *(or `Есевон`)* | NWT uses **`Ивцан`** |
| 214 | `Elon` | `Elon` | `Илон` | `Елон` | English `Elon` (`Илон` = Elon Musk!) → **`Елон`** |
| 246 | `Bethuel` | `Bethuel` | `Ватуил` | `Ватуил` | Valid Bulgarian (matches Gen 22:22 NWT snippet) — flagged only for verification against NWT `Бетуил`/`Ватуил` |
| 247 | `Rebekah` | `Rebekah` | `Ребека` | `Ревека` | English **`Ребека`** → **`Ревека`** |
| 250 | `Rachel` | `Rachel` | `Рейчъл` | `Рахил` | English **`Рейчъл`** → **`Рахил`** |
| 253 | `Reuben` | `Reuben` | `Рубен` | `Рувим` | Modern/English `Рубен` → biblical **`Рувим`** |
| 255 | `Levi` | `Levi` | `Леви` | `Левий` | Modern/English `Леви` → biblical **`Левий`** |
| 265 | `Benjamin` | `Benjamin` | `Бенджамин` | `Вениамин` | English **`Бенджамин`** → **`Вениамин`** |
| 270 | `Milcah1` | `Uz, Buz, Kemuel,` | `Уз, Буз, Кемуил,` | `Уз, Вуз, Камуил,` | NWT Gen 22:21 uses `Вуз, Камуил,` |
| 272 | `Milcah3` | `Pildash, Jidlaph` | `Пилдаш, Джидлаф` | `Пилдаш, Идлаф` | English `J-` → **`Джидлаф`** instead of **`Идлаф`** (Gen 22:22) |
| 277 | `Mahalath` | `Mahalath/` | `Махалат/` | `Маалат/` *(or keep `Махалат/`)* | Check NWT Gen 28:9 `Маалат/` vs `Махалат/` |
| 279 | `Reuel` | `Reuel` | `Руел` | `Рагуил` | NWT Gen 36:4 uses **`Рагуил`** |
| 282 | `Shammah` | `Shammah` | `Шама` | `Сама` | NWT Gen 36:13 uses **`Сама`** |
| 288 | `Zepho` | `Zepho` | `Зефо` | `Сефо` | NWT Gen 36:11 uses **`Сефо`** |
| 291 | `Korah_Gatam` | `Korah, Gatam` | `Корах, Гатам` | `Корей, Готом` | Inconsistent with L290 **`Корей`**; NWT Gen 36:11, 16 uses `Корей, Готом` |
| 293 | `Oholibamah` | `Oholibamah` | `Охоливама` | `Оливема` | NWT Gen 36:2 uses **`Оливема`** |
| 294 | `Jeush` | `Jeush` | `Джеуш` | `Йеус` | English `J-` → **`Джеуш`** instead of **`Йеус`** (NWT Gen 36:5) |
| 295 | `Jalam` | `Jalam` | `Джалам` | `Ялам` | English `J-` → **`Джалам`** instead of **`Ялам`** |
| 296 | `Nebaioth` | `Nebaioth` | `Наваиот` | `Наваиот` | Matches NWT Gen 36:3 (`Наваиот`); check L299/L303 siblings |
| 299 | `Adbeel_Mibsam` | `Adbeel, Mibsam` | `Адбеел, Мибсам` | `Адвеил, Мивсам` | NWT Gen 25:13 / 1 Chr 1:29 |
| 303 | `Jetur` | `Jetur` | `Джетур` | `Итур` *(or `Йетур`)* | English `J-` → **`Джетур`** |
| 308 | `Jokshan` | `Jokshan` | `Джокшан` | `Йоксан` | English `J-` → **`Джокшан`** |
| 311 | `Ishbak` | `Ishbak` | `Ишбак` | `Есвок` *(or `Ишбак`)* | NWT 1 Chr 1:32 uses `Есвок` |
| 312 | `Shuah` | `Shuah` | `Шуа` | `Шуах` | NWT 1 Chr 1:32 uses `Шуах` |
| 319 | `Jebusite` | `Jebusite` | `йевусеец` | `Йевусеец` | Lowercase initial (L320–326 capitalized) |
| 320 | `Amorite` | `Amorite` | `Аморей` | `Амореец` | NWT Gen 10:16 uses `аморейците` (sg. `Амореец`) |
| 321 | `Girgashite` | `Girgashite` | `Гиргашит` | `Гергесеец` | NWT Gen 10:16 uses `гергесейците` (sg. `Гергесеец`) |
| 322 | `Hivite` | `Hivite` | `Хивит` | `Евеец` | NWT Gen 10:17 uses `евейците` (sg. **`Евеец`**, matching L369 `Евейци`) |
| 323 | `Arkite` | `Arkite` | `Арките` | `Арукеец` | **Raw English `-ite` transliterated as `Арките`!** NWT Gen 10:17: `арукейците` |
| 324 | `Sinite` | `Sinite` | `Синит` | `Асенеец` | English transliteration `Синит` vs. NWT Gen 10:17 `асенейците` |
| 325 | `Arvadite` | `Arvadite` | `Арвадита` | `Арвадец` | Malformed **`Арвадита`** vs. NWT Gen 10:18 `арвадците` (sg. `Арвадец`) |
| 326 | `Zemarite` | `Zemarite` | `Земарит` | `Цемареец` | English transliteration vs. NWT Gen 10:18 `цемарейците` |
| 327 | `Hamathite` | `Hamathite` | `хаматец` | `Ематец` | Lowercase initial + NWT Gen 10:18 `ематците` |
| 328 | `Cush` | `Cush` | `Куш` | `Хус` | NWT Gen 10:6 uses **`Хус`** |
| 331 | `Casluh` | `Casluh` | `Каслух` | `Каслухим` | NWT Gen 10:14 uses `Каслухим` |
| 333 | `Asshur` | `Asshur` | `Ашур` | `Асур` | NWT Gen 10:22 uses **`Асур`** |
| 344 | `Diklah_Obal` | `Diklah, Obal` | `Диклах, Обал` | `Дикла, Овал` | English `-h` in `Диклах` |
| 365 | `Judith` | `Judith?` | `Джудит?` | `Юдит?` | English **`Джудит?`** → biblical **`Юдит?`** (Gen 26:34 NWT) |
| 373 | `Mehujael` | `Mehujael` | `Мехуджаел` | `Мехуяил` | English **`Джа`** (`Мехуджаел`) → NWT Gen 4:18 **`Мехуяил`** |
| 375 | `Jabal` | `Jabal` | `Джабал` | `Явал` | English **`Джабал`** → NWT Gen 4:20 **`Явал`** |
| 376 | `Jubal` | `Jubal` | `Джубал` | `Ювал` | English **`Джубал`** → NWT Gen 4:21 **`Ювал`** |
| 377 | `Zillah` | `Zillah` | `Зила` | `Села` | English `Зила` → NWT Gen 4:19 **`Села`** |
| 379 | `Naamah` | `Naamah` | `Наама` | `Ноема` | NWT Gen 4:22 uses **`Ноема`** |
| 408 | `Joel` | `Joel` | `Джоел` | `Йоил` | English **`Джоел`** → biblical **`Йоил`** |
| 420 | `Shallum` | `Shallum` | `Шалум` | `Салум` | NWT uses **`Салум`** |
| 421 | `Menahem` | `Menahem` | `Менахем` | `Манаим` | NWT uses **`Манаим`** |
| 422 | `Pekahiah` | `Pekahiah` | `Пекахия` | `Факия` | NWT uses **`Факия`** |
| 423 | `Pekah` | `Pekah` | `Пеках` | `Факей` | NWT uses **`Факей`** |
| 427 | `Micah` | `Micah` | `Мика` | `Михей` | English **`Мика`** → biblical **`Михей`** |
| 432 | `Daniel` | `Daniel` | `Даниел` | `Даниил` | Inconsistent with **`Даниил`** on all 17 other occurrences (L24, L29, L58–59, L84–85, L94, L132, L163–165, L179, L435–439) |

### C. Footnotes Cluster (L349–L369)

*(L355 `Cush_fn` and L360 `Amalek_fn` are also listed in Section 1 for wrong Synodal book numbering.)*

| Line | Key | Current `text` | Proposed Fix | Issues |
|---:|---|---|---|---|
| 350 | `Canaan_fn` | `2) Ханаанците: Исус Навин 13:3` | `2) Ханаанци: Исус Навиев 13:3` | Definite article `Ханаанците` (all other footnotes use indefinite plural) + NWT book name `Исус Навиев` |
| 352 | `Elam_fn` | `4) Еламити: Ездра 4:9` | `4) Еламци: Ездра 4:9` | Standard Bulgarian demonym `Еламци` |
| 358 | `Ammon_fn` | `10) Амонити: Исус Навин 12:2` | `10) Амонци: Исус Навиев 12:2` | Standard Bulgarian demonym `Амонци` + NWT `Исус Навиев` |
| 364 | `Jebusite_fn` | `16) Йевусейци: Исус Навин 15:63` | `16) Йевусейци: Исус Навиев 15:63` | NWT book name `Исус Навиев` |
| 367 | `Ishmael_fn` | `18) Исмаилтяни: Битие 37:27` | `18) Исмаилтяни: Битие 37:27` *(or `Измаилтяни`)* | Check NWT Gen 37:27 (`измаилтяни` vs `исмаилтяни`) |
| 369 | `Hivite_fn` | `20) Евейци [Гаваон]: Исус Навин 9:3, 7` | `20) Евейци [Гаваон]: Исус Навиев 9:3, 7` | NWT book name `Исус Навиев` |

---

## 4. Era / Circa / Verse Markers & JW NWT Consistency

### A. Era Markers (`пр.н.е.` / `н.е.` vs. `сл. Хр.` / `пр. Хр.` / `сл.н.е.`)
Rows L5 (`BCE` = `пр.н.е.`) and L6 (`CE` = `н.е.`) establish the standard JW Bulgarian NWT era markers (`пр.н.е.` and `н.е.` / `от н.е.`, verified on `jw.org/bg` Daniel 2 & 9 materials), yet **24 unchecked rows** outside Sections 1–2 still use secular/Christian **`г. сл. Хр.`** (`след Христа` = A.D.), **`г. пр. Хр.`** (`преди Христа` = B.C.), or malformed **`г. сл.н.е.`** (together with L15, L25, L29, L59 in Section 2, totaling 28 rows):
- **`г. сл. Хр.` → `г. н.е.` (or `г. от н.е.`)**: L35–L41 (`missionary1`–`rome2`), L48–L49 (`event_destruction_jerusalem2`, `event_1914`), L51 (`vulgate`), L57 (`69weeks3`), L73–L74 (`leningrad_codex`, `john`), L108 (`Ptolemy`), L112 (`Josephus`), L124–L125 (`three-kingdoms`, `sixteen-kingdoms`), L148 (`Teotihuacan`), L462–L463 (`70CE`, `1914CE`), L468–L470 (`eastern-han`, `northern-dynasties`, `southern-dynasties`).
- **`г. пр. Хр.` → `г. пр.н.е.`**: L106 `Herodotus` (`Херодот (ок. 484 – ок. 425 г. пр. Хр.) написва „Истории“`).
- **`г. сл.н.е.` → `г. н.е.`**: L123 `western-han` (`207 г. пр.н.е. – 9 г. сл.н.е.`).

*(Note: Some rows like L126 `618–690, 705–907`, L145 `1206 – 1294`, L172 `435 – 534`, L175 `1337 – 1453`, and checked L471–L496 intentionally omit `C.E.` matching `english`.)*

### B. Circa (`ок.` vs. `около`) & Verse (`(в. 5)` vs. `(ст. 5)`) Standardization
- **Circa markers**: Currently split between compact **`ок.`** (L35, L75–78, L106, L108–112, L115, L130, L166, L171) and spelled-out **`около`** (L36–41, L51, L114, L116, L120–121, L148, L159, L173). Recommend standardizing to **`ок.`** on compact boxes/dates (especially L114, L116, L120, L121, L159, L173) — see **Question BG-2**.
- **Verse markers** in L86 (`king_north`), L88 (`king_south`), L92 (`king_north2`): currently use **`(в. 5)`**, `(в. 10)`, `(в. 18, 19)`, `(в. 28)`, `(в. 30б)`, `(в. 31а)` (calqued from English `(v5)`/`v`!). Standard Bulgarian Bible abbreviation for *стих* ("verse") on `jw.org/bg` is **`ст.`** (`(ст. 5)`, `(ст. 10)`, `(ст. 18, 19)`, `(ст. 28)`, `(ст. 30б)`, `(ст. 31а)` — as also used by Google, ChatGPT, Gemini, and Claude in this CSV!).

### C. JW Bulgarian NWT Book Name: `Исая` vs. `Исаия`
Verified on `jw.org/bg`: official JW Bulgarian NWT uses **`Исаия`** (`jw.org/bg/.../превод-на-новия-свят/исаия/1/`), whereas L66 (`jehovahs_witnesses`), L139 (`armageddon`), and L426 (`Isaiah`) currently use **`Исая`**.

---

## 5. Grammar, Capitalization, Typography & Script

| Line | Key | Current `text` | Proposed Fix | Issue |
|---:|---|---|---|---|
| 14 | `temple1` | `1513 г. пр.н.е. (месец Нисан) до 1034 г. пр.н.е. (месец Зив)` | `от 1513 г. пр.н.е. (месец нисан) до 1034 г. пр.н.е. (месец зив)` | Missing `от` before `1513` (`... до ...`); lowercase Hebrew month names (`нисан`, `зив`, matching L25 `14 нисан`) |
| 42 | `event_exodus` | `Изходът от Египет на 14 Нисан, 1513 г. пр.н.е.` | `Изходът от Египет на 14 нисан 1513 г. пр.н.е.` | Lowercase `нисан` in Bulgarian (matching L25) |
| 82 | `joseph_sold` | `Йосиф е бил продаден като роб на 17-годишна възраст – Битие 37:2` | `Йосиф е продаден като роб на 17-годишна възраст – Битие 37:2` | Unnecessary pluperfect `е бил продаден` (historical present/perfect `е продаден` matches L80 `е принуден`, L148 `са построени`) |
| 137 | `sheep_goat` | `Жителите на Земята ще бъдат съдени, като овцете ще бъдат отделени от козите (Матей 25:31-33)` | `Жителите на Земята са съдени, като овцете се отделят от козите (Матей 25:31–33)` | Future tense `ще бъдат` vs. English present `are judged, separating` (and NWT `отделя овцете от козите`) |
| 138 | `anointed` | `Събрание на владетелите на Царството (Матей 24:31; 1 Коринтяни 15:50–53; 1 Солунци 4:15–17)` | `Събиране на владетелите на Царството (Матей 24:31; 1 Коринтяни 15:50–53; 1 Солунци 4:15–17)` | `Събрание` = "meeting/assembly" instead of `Събиране` = "gathering" (`Gathering of Kingdom rulers`) |
| 162 | `joseph_jacob_reunited` | `Йосиф и Яков се срещнаха отново в Египет – 1728 г. пр.н.е. (Бит. 45:11; 47:9)` | `Йосиф и Яков се събират отново в Египет – 1728 г. пр.н.е. (Битие 45:11; 47:9)` | Aorist `се срещнаха` clashes with headline present tense across the timeline; also expand `Бит.` → `Битие` (matching L82, L363, L367) |
| 238 | `Israel` | `Израел` | `Израил` | JW Bulgarian NWT uses **`Израил`** (matching L20, L43, L452 `Израил`) |

---

## Questions Before Applying Changes

- **BG-1 (Era markers):** Standardize all secular/Christian era markers (`г. сл. Хр.` on 26 active rows, `г. пр. Хр.` on L106, `г. сл.н.е.` on L123) to JW Bulgarian NWT **`г. пр.н.е.`** / **`г. н.е.`** (or **`г. от н.е.`**)?
- **BG-2 (Circa & verse markers):** Standardize all circa markers (`около` / `ок.`) to compact **`ок.`**, and change English-calqued verse markers `(в. 5)` (L86, L88, L92) to standard Bulgarian **`(ст. 5)`**?
- **BG-3 (JW Bulgarian NWT vs. traditional Synodal spellings):** Apply official JW Bulgarian NWT (*Превод на новия свят*) spellings consistently across Bible book names (`Исаия` instead of `Исая`, `Исус Навиев` instead of `Исус Навин`, `1 Самуил` / `2 Царе` instead of Synodal `1 Царе` / `4 Царе` on L355/L360), theological phrases (`Вавилон Велики`, `Голямо множество`, `Голямото бедствие`, `Царят на севера/юга`), and Genesis/Judges/Kings names (`Сим`, `Хус`, `Асур`, `Васемата`, `Готониил`, `Аод`, `Самегар`, `Варак, Девора, Яил`, `Гедеон`, `Ивцан`, `Салум`, `Манаим`, `Факия`, `Факей`, `Михей`, `Даниил`), OR fix only unambiguous Anglicisms/MT blunders (`Дейвид`, `Работа`, `Джошуа`, `Шунка`, `Базова математика`, `Южна/Северна песен`, `Джаред`, `Ребека`, `Рейчъл`, `Бенджамин`, `Джудит?`, `Джоел`, `Юлиус`, `Арките`, `Арвадита`) while keeping traditional Bulgarian forms like `Отниил`/`Исая`/`Ерусалим`?
- **BG-4 (Latin titles & untranslated names):** On L133 (`Aegyptiaca`), L149 (`Anno Domini`), and L166 (`Codex Argenteus`), keep parenthetical Latin alongside Bulgarian (e.g. `Сребърният кодекс („Codex Argenteus“)`), or translate strictly into Cyrillic Bulgarian?
