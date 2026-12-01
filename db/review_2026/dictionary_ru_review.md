# Audit & Proposed Fixes for `db/dictionary_ru.csv` (Branch `6.12`)

## Applied Status (2026-12-01, branch `6.12`)
- **Applied:** 110 active rows updated in `text` column (85 explicit fixes + 25 compact `н. э.` → `н.э.` normalizations); `deprecated` rows untouched.
- **Confirmed conventions:**
  - Standardized Bible book names to **JW Russian NWT** (`1 Самуила`, `1 Царей`, `2 Царей`, `1 Летопись`, `Откровение`).
  - Compact era spacing (`до н.э.` / `н.э.`), circa standardized to `ок.`, and verse markers `(т. 5)` → `(ст. 5)`.
  - Preserved intentional NWT stress accents on checked biblical names (e.g., `Отнии́л`, `Ата́лия`, `Вара́к`).

## Summary of Findings

Out of 539 active translatable rows in [dictionary_ru.csv](../dictionary_ru.csv), 271 are marked `checked=True` (mostly the biblical names with authentic Russian NWT stress accents like `Отнии́л`, `Ата́лия`, `Уззия`, `Пекахия`). However, the unchecked prose, historical entries, footnotes, and Cain's genealogy still contain **~75 active rows** with serious Google Translate artifacts, factual/copy-paste errors, dropped era markers, Latin homoglyphs, and broken grammar:

| Issue Category | Affected Active Rows | Examples |
|---|---:|---|
| **Critical factual, copy-paste & missing-era bugs** | 8 | `western-zhou` (L121): **copy-pasted `1600-1046`** from Shang instead of **`1046–771`**; `western-han` (L123): **`207 – 9 н.э.`** (dropped `до н. э.`!); `Cush_fn` (L355): **`2 Царств`** (= 2 Samuel, NOT 2 Kings `2 Царей`/`4 Царств`!); `Barak` (L208): **dropped Deborah & Jael**; `Cicero` (L113), `event_temple_rebuilt` (L46), `Josephus` (L112), `Teotihuacan` (L148): dropped era markers |
| **Severe Google Translate blunders** | 16 | `69weeks` (L15): **`Иисус крестил осень`** ("Jesus baptized autumn"!); `jesus_service` (L25): **`служения Иисусу`** ("serving Jesus"); `gog_of_magog` (L136): **`Гога на Магога`** ("Gog attacking Magog"!); `epic_gilgamesh` (L118): **`Сын-леки-уннинни`** (Akkadian *Sîn* → "Son"!); `Teman_fn` (L361): **`Тяниты`** (hallucination!); `Ammon_fn` (L358): **`Аммониты`** (fossil ammonites!) + **`Джошуа`**; `lombard_c` (L540): **`Ломбардское`** (pawnshop instead of `Лангобардское`!); `lachish_letters` (L114): **`буквы`** ("alphabet letters"); `infliction1` (L101): **`400 лет причинения`**; `maya_calendar` (L158): **`календаря Майи`** (girl's name Maya!); `king_north`/`king_south`/`king_north2`: `(v5)` → **`(т. 5)`** ("volume" instead of `ст.` "verse"!) |
| **Untranslated Latin, homoglyphs & raw English transliterations** | 19 | `Gilgamesh and Aga`, `Ur III dynasty`, `Hammurabi`; Latin homoglyphs **`C`** in `Cемь` (L29), **`a`** in `Иегуди́фa?` (L365), **`b`** in `(т.30b)` (L92); English `c.` / `в.` for `ок.`; raw English `Джошуа`, `Джебузиты`, `Мехуджаэль`, `Джабаль`, `Джубал`, `Зилла`, `Эстер` |
| **Case/grammar errors, typos & NWT consistency** | ~32 | `Noah` (L190): genitive **`Ноя`** instead of **`Ной`**; `Rachel` (L250): **`Рахил`** → `Рахиль`; `southern-song_c`/`northern-song_c`: genitive **`Южной/Северной Сун`**; `eastern-zhou_c`: masculine `Восточный Чжоу`; `event_destruction_samaria`: `Ассирии` → `Ассирией`; `430years_c`: `Галаты` → `Галатам`; `king_south_light_c`/`king_north_light_c`/`daniel2_iron_c`: `от Даниила` → `из Даниила`; `became_king`: `королем` → `царём`; `new_world_translation2`: dropped verb & gender mismatch; `great_crowd`: `Огромное множество` → `Великое множество` |

---

## 1. Critical Factual, Copy-Paste & Missing-Era Bugs

| Line | Key | English | Current `text` | Proposed Fix | Issue |
|---:|---|---|---|---|---|
| 46 | `event_temple_rebuilt` | Temple in Jerusalem rebuilt 515 B.C.E. | `Храм в Иерусалиме восстановлен 515` | `Храм в Иерусалиме восстановлен в 515 г. до н. э.` | Dropped `г. до н. э.` |
| 112 | `Josephus` | Josephus c. 37 – c. 100 C.E. | `Иосиф Флавий ок. 37 – 100` | `Иосиф Флавий ок. 37 – ок. 100 гг. н. э.` | Dropped `гг. н. э.` |
| 113 | `Cicero` | Cicero 106–43 BC | `Цицерон 106–43` | `Цицерон 106–43 гг. до н. э.` | Dropped `гг. до н. э.` |
| 121 | `western-zhou` | c. 1046-771 BC | `ок. 1600-1046 гг. до н.э.` | `ок. 1046–771 гг. до н. э.` | **Copy-pasted Shang dates** from L120! |
| 123 | `western-han` | 207 BC – 9 CE | `207 – 9 н.э.` | `207 г. до н. э. – 9 г. н. э.` | **Dropped `до н. э.`** — reads "207 to 9 CE"! |
| 148 | `Teotihuacan` | Largest city in the Americas, pyramids build c. 200 C.E. | `крупнейший город Америки, пирамиды построены ок. 200` | `Крупнейший город Америки, пирамиды построены ок. 200 г. н. э.` | Dropped `г. н. э.` + lowercase start |
| 208 | `Barak` | Barak, Deborah, Jael | `Вара́к` | `Вара́к, Дево́ра, Иаи́ль` | **Dropped Deborah and Jael** |
| 355 | `Cush_fn` | 7) Ethiopian [Cushite]: 2 Kings 19:9 | `7) Эфиопский [Кушит]: 2 Царств 19:9` | `7) Эфиопы [кушиты]: 2 Царей 19:9` *(or `4 Царств 19:9`)* | **Wrong Bible book!** `2 Царств` is 2 Samuel; 2 Kings is `2 Царей` (NWT) / `4 Царств` (Synodal). Also adjective `Эфиопский` → noun. |

---

## 2. Severe Google Translate Blunders

| Line | Key | English | Current `text` | Proposed Fix | Issue |
|---:|---|---|---|---|---|
| 3 | `pdf_title` | 6,000 Years of Human History — A Timeline | `6000 лет история человечества визуализирована` | `6000 лет истории человечества — Хронология` | Case error (`история` → `истории`) + outdated wording |
| 4 | `pdf_subject` | Timeline of human history from 4000 BCE to present | `Хронология человечества` | `Хронология истории человечества с 4000 г. до н. э. до наших дней` | Truncated |
| 15 | `69weeks` | Jesus baptized autumn 29 C.E. | `Иисус крестил осень 29 г. н. э.` | `Иисус крестился осенью 29 г. н. э.` | Reads **"Jesus baptized autumn"**! |
| 25 | `jesus_service` | 3.5 years of Jesus service, executed Nisan 14th, 33 C.E. | `3,5 года служения Иисусу, казнён 14 нисана 33 года н. э.` | `3,5 года служения Иисуса, казнён 14 нисана 33 г. н. э.` | Dative `Иисусу` reads **"serving Jesus"** instead of `Иисуса` |
| 44 | `event_destruction_samaria` | Destruction of Samaria 740 B.C.E. by Assyria | `Разрушение Самарии 740 г. до н. э. Ассирии` | `Разрушение Самарии Ассирией в 740 г. до н. э.` | Genitive `Ассирии` ("of Assyria") instead of instrumental `Ассирией` |
| 58 | `ransom` | Middle of week “sacrifice to cease” Daniel 9:27 | `середина недели «прекратить жертв.» Даниил 9:27` | `Середина недели: «прекратятся жертва и приношение» (Даниил 9:27)` | Broken truncation `жертв.`, lowercase |
| 64 | `septuagint` | Septuagint LXX translated | `Септуагинта LXX в переводе` | `Переведена Септуагинта (LXX)` | `в переводе` = "in translation" instead of "translated" |
| 69 | `new_world_translation2` | Revised “New World Translation of the Holy Scriptures” released at annual meeting 2013, optimized to be used digitally and online | `Исправленное издание «Священное Писание — Перевод нового мира», на ежегодном собрании в 2013 году, оптимизированный для использования в цифровом формате` | `Пересмотренное издание «Священное Писание — Перевод нового мира» представлено на ежегодном собрании в 2013 г., оптимизировано для цифрового и онлайн-использования` | Dropped verb (`выпущено`/`представлено`), masculine `оптимизированный` with neuter `издание`, dropped "and online" |
| 83 | `infliction` | 400 year infliction (Acts 7:6) – Ishmael 1913 B.C.E | `400-летнее наказание (Деяния 7:6) – Измаил, 1913 г. до н.э.` | `400 лет притеснений (Деяния 7:6) – Измаил, 1913 г. до н. э.` | `наказание` = "punishment", not biblical affliction/oppression (`притеснения`) |
| 86 | `king_north` | Seleucus I Nicator (v5) Syria to Antiochus III (v10) and Seleucus IV (v18, 19) down to Octavian (v20) and Tiberius (v21-24) | `Селевк I Никатор (т. 5) от Сирии до Антиоха III (т. 10) и Селевка IV (т. 18, 19) до Октавиана (т. 20) и Тиберия (т. 21-24)` | `Селевк I Никатор (ст. 5) Сирия до Антиоха III (ст. 10) и Селевка IV (ст. 18, 19), вплоть до Октавиана (ст. 20) и Тиберия (ст. 21–24)` | **`т.`** = *том* ("volume"!) instead of **`ст.`** (*стих* = verse); awkward `от Сирии до Антиоха` |
| 88 | `king_south` | Ptolemy I, II, III, IV (v11, 12), V (v15, 16) to the battle Actium 31 B.C.E. | `Птолемей I, II, III, IV (т11, 12), V (т15, 16) на битву при Акции 31 г. до н.э.` | `Птолемей I, II, III, IV (ст. 11, 12), V (ст. 15, 16) до битвы при Акции 31 г. до н. э.` | **`т11`** ("volume") → `ст. 11`; **`на битву`** → `до битвы` |
| 92 | `king_north2` | Germany with Emperor William I 1871 (v28), 1914 (v29), 1935 (v30b), 1939 (v31a) | `Германия с императором Вильгельмом I 1871 (т.28), 1914 (т.29), 1935 (т.30b), 1939 (т.31а)` | `Германия при императоре Вильгельме I 1871 (ст. 28), 1914 (ст. 29), 1935 (ст. 30б), 1939 (ст. 31а)` | **`т.`** → `ст.`; Latin **`b`** in `30b` → Cyrillic `б` |
| 101 | `infliction1` | 400 year infliction | `400 лет причинения` | `400 лет притеснений` | Broken literal `причинения` ("400 years of causing") |
| 114 | `lachish_letters` | Lachish letters c. 590 B.C.E. | `Лахишские буквы c. 590 г. до н.э.` | `Лахишские письма ок. 590 г. до н. э.` | **`буквы`** = "alphabet characters", not letters (`письма`); English `c.` |
| 118 | `epic_gilgamesh` | Epic of Gilgamesh (Sîn-lēqi-unninni) | `Эпос о Гильгамеше (Сын-леки-уннинни)` | `Эпос о Гильгамеше (Син-леки-уннинни)` | Turned Akkadian deity **`Sîn`** into Russian **`Сын`** ("Son"!) |
| 132 | `Angloamerica2` | Anglo-American is symbolized by the feet of iron mixed with clay in the prophecy in Daniel 2:33, 41-43 | `В пророчестве Даниила 2:33, 41-43 англо-американцы символизируются железными ногами, смешанными с глиной.` | `В пророчестве Даниила 2:33, 41–43 Англо-Американская держава символизируется ступнями из железа, смешанного с глиной` | `англо-американцы` ("the people") + `железными ногами` ("legs" instead of `ступнями` "feet") |
| 136 | `gog_of_magog` | Attack of Gog of Magog (Ezekiel 38:1, 2, 9-12, 18-23) | `Нападение Гога на Магога (Иезекииль 38:1, 2, 9–12, 18–23)` | `Нападение Гога из земли Магог (Иезекииль 38:1, 2, 9–12, 18–23)` | **`Гога на Магога`** means **"Gog attacking Magog"** instead of "Gog of Magog"! |
| 158 | `maya_calendar` | Calculated beginning of Maya calendar August 11, 3114 B.C.E. | `Рассчитанное начало календаря Майи 11 августа 3114 г. до н.э.` | `Расчётное начало календаря майя 11 августа 3114 г. до н. э.` | **`Майи`** = girl's name Maya (genitive); Mesoamerican Maya is indeclinable **`майя`** |
| 159 | `xia-dynasty2` | c. 2070 – c. 1600 BC; Era first alluded during the Western Zhou period | `в 2070 - c. 1600 г. до н.э.; Эра сначала упоминалась в период Западного Чжоу` | `ок. 2070 – ок. 1600 гг. до н. э.; эпоха впервые упоминается в период Западной Чжоу` | `c.` turned into **`в`** ("in") and left as Latin `c.`; `Западного` → `Западной` |
| 173 | `francia` | c. 481/509 – 843, Merovingian till 751, then Carolingian | `в. 481/509 – 843, от Меровингов до 751, затем от Каролингов.` | `ок. 481/509 – 843 гг., Меровинги до 751 г., затем Каролинги` | `c.` turned into **`в.`** ("century"!); garbled `от Меровингов ... от Каролингов` |
| 540 | `lombard_c` | Lombard Kingdom | `Ломбардское королевство` | `Лангобардское королевство` | `ломбард` = pawnshop in Russian; historical tribe is **`Лангобардское королевство`** |

---

## 3. Untranslated Latin, Homoglyphs, Footnotes & Cain's Genealogy

| Line | Key | English | Current `text` | Proposed Fix | Issue |
|---:|---|---|---|---|---|
| 29 | `7times2` | 7 times – 2520 years... | `Cемь времён – 2520 лет до Мессианского Царства, 1914 г. н.э. (Даниил 4:23)` | `Семь времён – 2520 лет до Мессианского Царства, 1914 г. н. э. (Даниил 4:23)` | **Latin homoglyph `C`** at start of `Cемь`! |
| 76 | `buddha2` | Buddha alternatively c. 480-400 B.C.E. | `Будда альтернативно c. 480–400 гг. до н. э.` | `Будда (по другим данным) ок. 480–400 гг. до н. э.` | Latin `c.` + awkward `альтернативно` |
| 117 | `gilgamesh` | Gilgamesh and Aga 𒇽𒆥𒄄𒀀𒀝𒂵 | `Gilgamesh and Aga 𒇽𒆥𒄄𒀀𒀝𒂵` | `Гильгамеш и Агга 𒇽𒆥𒄄𒀀𒀝𒂵` | Untranslated English |
| 151 | `ur3` | Ur III Dynasty 𒋀𒀕𒆠 | `Ur III dynasty 𒋀𒀕𒆠` | `Третья династия Ура 𒋀𒀕𒆠` | Untranslated English |
| 152 | `hammurabi` | Hammurabi 𒄩𒄠𒈬𒊏𒁉 | `Hammurabi 𒄩𒄠𒈬𒊏𒁉` | `Хаммурапи 𒄩𒄠𒈬𒊏𒁉` | Untranslated Latin |
| 166 | `argenteus` | Codex Argenteus c. 505 | `Кодекс Аргентеус c. 505` | `Серебряный кодекс (Codex Argenteus) ок. 505` | Latin `c.` |
| 350 | `Canaan_fn` | 2) Canaanites: Joshua 13:3 | `2) Ханааниты: Джошуа 13:3` | `2) Хананеи: Иисус Навин 13:3` | Raw English **`Джошуа`** + `Ханааниты` |
| 351 | `Aram_fn` | 3) Arameans: Hosea 12:12 | `3) Арамцы: Осия 12:12` | `3) Арамеи: Осия 12:12` | Non-standard demonym `Арамцы` |
| 352 | `Elam_fn` | 4) Elamites: Ezra 4:9 | `4) Эламитяне: Ездра 4:9` | `4) Эламиты: Ездра 4:9` | Standard Russian NWT: `Эламиты` |
| 354 | `Casluh_fn` | 6) Philistines: 1 Chronicles 1:12 | `6) Филистимляне: 1 Хроники 1:12` | `6) Филистимляне: 1 Летопись 1:12` | Calque `1 Хроники` → JW NWT `1 Летопись` (Synodal: `1 Паралипоменон`) |
| 356 | `Edom_fn` | 8) Edomites: Numbers 20:14-17 | `8) Эдомиты: Числа 20:14-17` | `8) Эдомитяне: Числа 20:14–17` | Standard Russian NWT: `Эдомитяне` |
| 357 | `Moab_fn` | 9) Moabites: Deuteronomy 23:3, 4 | `9) Моавиты: Второзаконие 23:3, 4` | `9) Моавитяне: Второзаконие 23:3, 4` | Standard Russian: `Моавитяне` |
| 358 | `Ammon_fn` | 10) Ammonites: Joshua 12:2 | `10) Аммониты: Джошуа 12:2` | `10) Аммонитяне: Иисус Навин 12:2` | **`Аммониты`** = fossil ammonites! + **`Джошуа`** |
| 359 | `Midian_fn` | 11) Midianites: Numbers 31:2, 3 | `11) Мидианиты: Числа 31:2, 3` | `11) Мадианитяне: Числа 31:2, 3` | English transliteration `Мидианиты` (L310 already uses `Мадиа́н`!) |
| 360 | `Amalek_fn` | 12) Amalekites: 1 Samuel 15:2 | `12) Амалекиты: 1 Царств 15: 2` | `12) Амаликитяне: 1 Самуила 15:2` *(or `1 Царств 15:2`)* | `Амалекиты` → `Амаликитяне`; stray space `15: 2`; NWT `1 Самуила` |
| 361 | `Teman_fn` | 13) Temanites: Job 42:7 | `13) Тяниты: Иов 42:7` | `13) Теманитяне: Иов 42:7` *(Synodal: `Феманитяне`)* | **Google Translate hallucination `Тяниты`!** |
| 362 | `Sidon_fn` | 14) Sidonians: Zechariah 9:2 | `14) Сидонцы: Захария 9:2` | `14) Сидоняне: Захария 9:2` | Standard Russian Bible: `Сидоняне` |
| 364 | `Jebusite_fn` | 16) Jebusites: Joshua 15:63 | `16) Джебузиты: Иисус Навин 15:63` | `16) Иевусеи: Иисус Навин 15:63` | Raw English **`Джебузиты`** (L319 already has `иевусе́и`!) |
| 365 | `Judith` | Judith? | `Иегуди́фa?` | `Иегуди́фа?` | **Latin homoglyph `a`** at end of `Иегуди́фa`! |
| 366 | `Lud_fn` | 17) Lydians: 1 Chronicles 1:17 | `17) Лидианцы: 1 Хроники 1:17` | `17) Лидийцы: 1 Летопись 1:17` | Wrong demonym `Лидианцы` + `1 Хроники` |
| 367 | `Ishmael_fn` | 18) Ishmaelites: Genesis 37:27 | `18) Измаилиты: Бытие 37:27` | `18) Измаильтяне: Бытие 37:27` | Standard Russian Bible: `Измаильтяне` |
| 368 | `Amorite_fn` | 19) Amorites: Judges 6:10 | `19) Аморе́и: судьи 6:10` | `19) Аморе́и: Судьи 6:10` | Lowercase `судьи` |
| 373 | `Mehujael` | Mehujael | `Мехуджаэль` | `Мехуяэ́ль` | Raw English transliteration (`-джа-`) |
| 375 | `Jabal` | Jabal | `Джабаль` | `Иава́л` *(NWT: `Ява́л`)* | Raw English transliteration (`Дж-`) |
| 376 | `Jubal` | Jubal | `Джубал` | `Иува́л` *(NWT: `Юва́л`)* | Raw English transliteration (`Дж-`) |
| 377 | `Zillah` | Zillah | `Зилла` | `Ци́лла` | Raw English transliteration (`З-`) |
| 378 | `Tubal-cain` | Tubal-cain | `Тубал-Каин` | `Тувал-Ка́ин` | Raw English transliteration (`-б-`) |

---

## 4. Grammar, Case Errors, Typos & NWT Consistency

| Line | Key | Current `text` | Proposed Fix | Issue |
|---:|---|---|---|---|
| 14 | `temple1` | `Нисан 1513 г. до н.э. до Зива 1034 г. до н. э.` | `С нисана 1513 г. до н. э. по зив 1034 г. до н. э.` | Awkward `Нисан ... до Зива` + spacing |
| 23 | `temple2` | `479 лет до строительства храма – 3 Царств 6:1.` | `479 лет до строительства храма – 1 Царей 6:1` *(if NWT)* | Note: JW Russian NWT uses `1 Царей`, Synodal uses `3 Царств` |
| 35 | `missionary1` | `Первое миссионерское путешествие Павла, ок. 47–48 гг. н. э., Варнава и Иоанн Марк.` | `Первое миссионерское путешествие Павла, ок. 47–48 гг. н. э., с Варнавой и Иоанном Марком` | Dropped preposition `с` ("with") |
| 50 | `became_king` | `стал королем в возрасте` | `стал царём в возрасте` | Biblical kings are `царь`, not European `король` |
| 52 | `gutenberg` | `Библия Гутенберга, напечатанная 1455` | `Библия Гутенберга напечатана в 1455 г.` | Participial fragment missing `в ... г.` |
| 53 | `erasmus` | `Греческий текст Христианских Греческих Писаний, опубликованный Дезидерием Эразмом из Роттердама 1516` | `Греческий текст Христианских Греческих Писаний опубликован Эразмом Роттердамским в 1516 г.` | Participial fragment missing `в ... г.` |
| 60 | `columbus` | `конец доколумбового периода в Америке 1492 г.` | `Конец доколумбового периода в Америке, 1492 г.` | Lowercase start |
| 61 | `declaration_independence` | `провозглашение независимости 13 колоний Америки 1776` | `Провозглашение независимости 13 колоний Америки, 1776 г.` | Lowercase start |
| 72 | `codex_vaticanus` | `Кодекс Ватикана написан` | `Ватиканский кодекс написан` | Standard Russian title |
| 85 | `persia` | `... (муж Эстер, Даниил 11:2)` | `... (муж Эсфири, Даниил 11:2)` | `Эстер` → `Эсфири` (matching L225 `Эсфирь`) |
| 99 | `notre-dame` | `Собор Парижской Богоматери п. в 1163-1260` | `Собор Парижской Богоматери построен в 1163–1260 гг.` | Unclear abbreviation `п.` |
| 100 | `babel` | `построена Вавилонская башня` | `Построена Вавилонская башня` | Lowercase start |
| 106 | `Herodotus` | `Геродот ок. 484 – ок. 425 г. до н. э., пишет «История».` | `Геродот ок. 484 – ок. 425 гг. до н. э., пишет «Историю»` | Nominative `«История»` instead of accusative `«Историю»` |
| 124 | `three-kingdoms` | `Три королевства 220-280 гг. н.э.` | `Троецарствие 220–280 гг. н. э.` | Standard Russian historical term |
| 125 | `sixteen-kingdoms` | `Шестнадцать королевств 304–439 гг. н.э.` | `Шестнадцать царств 304–439 гг. н. э.` | Chinese states are `царства`, not `королевства` |
| 141 | `great_crowd` | `Огромное множество людей переживает Армагеддон (Откр. 7:9, 14; Псалом 37:9-11).` | `Великое множество людей переживает Армагеддон (Откровение 7:9, 14; Псалом 37:9–11)` | JW Russian NWT phrase is `Великое множество` |
| 144 | `holy_roman_empire_c` | `Священная Римская империя - после 1512 г. Священная Римская империя немецкой нации.` | `Священная Римская империя – после 1512 г. Священная Римская империя германской нации` | Standard Russian term: `германской нации` |
| 149 | `Dionysius_Exiguus` | `Дионисий Эксигус, изобретатель Anno Domini` | `Дионисий Малый, создатель летоисчисления от Рождества Христова (Anno Domini)` | Standard Russian name: `Дионисий Малый` |
| 157 | `430years_c` | `430 лет: Исход 12:41, Галаты 3:17` | `430 лет: Исход 12:41, Галатам 3:17` | Book title is dative **`Галатам`**, not nominative `Галаты` |
| 163 | `king_south_light_c` | `Южный царь от Даниила 11` | `Южный царь из Даниила 11` | `от Даниила` → `из Даниила` |
| 164 | `king_north_light_c` | `Северный царь от Даниила 11` | `Северный царь из Даниила 11` | `от Даниила` → `из Даниила` |
| 165 | `daniel2_iron_c` | `Железные ноги от Даниила 2` | `Железные ноги из Даниила 2` | `от Даниила` → `из Даниила` |
| 190 | `Noah` | `Ноя` | `Ной` | **Genitive case `Ноя` instead of nominative `Ной`!** |
| 250 | `Rachel` | `Рахил` | `Рахиль` | Missing soft sign `ь` |
| 504 | `oxyrhynchus` | `Оксиринховые папирусы` | `Оксиринхские папирусы` | Standard Russian adjective |
| 509 | `southern-song_c` | `Южной Сун` | `Южная Сун` | Genitive case instead of nominative |
| 510 | `northern-song_c` | `Северной Сун` | `Северная Сун` | Genitive case instead of nominative |
| 517 | `eastern-zhou_c` | `Восточный Чжоу` | `Восточная Чжоу` | Masculine `Восточный` vs feminine `Западная Чжоу` (L516) |

*(Note on `до н.э.` vs `до н. э.` and Russian NWT stress accents like `Отнии́л`: stress accents in checked biblical names are intentional NWT study markers and should be kept; spacing in `до н. э.` / `н. э.` can be standardized or kept compact.)*
