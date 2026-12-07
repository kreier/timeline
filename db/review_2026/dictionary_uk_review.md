# Audit & Proposed Fixes for db/dictionary_uk.csv (Branch 6.12)

## Applied Status (2026-12-07, branch 6.12)

- **Applied to:** `db/dictionary_uk.csv` (column `text` on active rows only; **229** active rows updated out of 539 active rows; 33 `deprecated` rows, header row, `version = 6.12`, and all non-`text` columns preserved unchanged).
- **Confirmed conventions applied:**
  - **UK-1:** Applied all factual, translation, footnote (`L349–L369`), genealogy, and grammar fixes in Sections 1–3 and 5 (`Барак, Девора, Яїл`, `Басма́т` L278, `Тан` L128, `Потоп` L12, `Написано сувої Мертвого моря` L63, `Південна/Північна Сун`, `Лангобардське королівство`, active/passive voice fixes, untranslated cuneiform/English strings with 3/3 cuneiform parity preserved, L284 `А́да` Cyrillic fix, and L513 `Галілео Галілей`).
  - **UK-2:** Standardized all era markers across active rows to JW Ukrainian NWT `до н. е.` / `н. е.` with consistent regular ASCII spaces (normalizing `U+202F` narrow no-break spaces across all 37 previously affected active rows including `L5–L6` and `L458–L462`, plus fixing `р.` → `рр.` on date ranges).
  - **UK-3:** Standardized all circa markers to `бл.`, verse markers `(V5)`–`(V31A)` to `(в. 5)`–`(в. 31а)`, `40b` to `40б`, `(W20 травня)` to `(w20.05)`, `QfR` to `«Запитання читачів»`, removed stray colon spaces in Scripture references, and preserved official `jw.org/uk` stress-mark encoding `\u0131\u0301` (`ı́` on 12 names including `Рахı́ль` L250 and `Цı́лла` L377).
  - **UK-4:** Updated `became_king` (L50 → `стає царем у віці`), Daniel 11 titles (`Цар Півночі` / `Цар Півдня`), and aligned all Bible book names and doctrinal terms (`1 Царів`, `2 Царів`, `Повторення Закону`, `Ісуса Навина`, `1 Самуїла`, `1 Хронік`, `1 Фессалонікійців`, `Даниїла`, `Ісаї`, `Великий натовп`, `закінчення системи речей`, `утиску`) with official JW Ukrainian NWT (`jw.org/uk`).
- **Verification:** Passed (573 lines, 15 columns per row, LF line endings, 0 changes to header/`deprecated` rows/non-`text` columns, 3/3 cuneiform parity, 0 blank active rows, 0 ZWSP `\u200b`).

## Summary of Findings

Out of 539 active translatable rows in [dictionary_uk.csv](../dictionary_uk.csv), **38 / 539** are marked `checked=True` (limited to `L5–L11`, `L16–L19`, `L50`, and numeric date ranges `L471–L496`). Across the remaining 501 unchecked rows—and 1 `checked=True` row (`L50`)—**222 active rows** contain critical truncations/copy-paste bugs, severe Google Translate blunders (active/passive voice inversions, homonym traps), untranslated English/Latin phrases, malformed footnotes (`*_fn`), inconsistent era/circa/verse markers, JW Ukrainian NWT mismatches, or Unicode/script issues:

| Issue Category | Affected Active Rows | Examples |
|---|---:|---|
| **1. Critical factual, copy-paste, dropped-content & missing-era bugs** | 16 | `Barak` (L208): **dropped Девора & Яїл**; `Basemath` (L278): **copy-pasted `Оголіва́ма`** instead of **`Басма́т`**; `tang-dynasty1_c` (L128): **`Дерен`** ("dogwood"!) instead of **`Тан`**; `dead_sea_scrolls` (L63): gibberish **`Супрониз мертвого моря`**; `event_destruction_jerusalem2` (L48): truncated **`70 C.`** (dropped Rome/Titus); `revival_le_dynasty_c` (L537): stale source **`Відродження династії Lê`** instead of `Правителі Чінь та Нгуєн`; `Galileo` (L513): **`Галілей Галілей`**; missing eras/words on L4, L42, L49, L109, L113, L118, L125, L170, L463 |
| **2. Severe Google Translate blunders** | 29 | `Deluge` (L12): **`Зливати`** ("to pour out") → `Потоп`; `69weeks` (L15): **`Ісус охрестив`** (active voice); `jesus_service` (L25): **`виконував`** + **`33 р.е.`**; `7times2` (L29): **`7 разів`** ("7 times/occurrences") → `7 часів`; `circumcision` (L36): **`Випуск обрізання`** ("edition"); `rome2` (L41): **`Павло виконано`**; `joseph_sold` (L82): **`Йосиф продав`**; `affliction` (L83, L101): **`заподіяння`** ("inflicting") → `утиску`; `king_south` (L88): **`до бойового акту`** ("combat act" for Battle of Actium); `time_of_end` (L96): **`Висновок системи речей`**; `Angloamerica2` (L132): **`Англо-американець`** (a person); `sheep_goat` (L137): **`Мешканці Землі судять`** (active); `nicaea1` (L503): **`Перша рада Нікеї`**; `southern-song_c` / `northern-song_c` (L509–510): **`Південна/Північна пісня`** ("song"); `lombard_c` (L540): **`Ломбардське королівство`** → `Лангобардське королівство` |
| **3. Untranslated English/Latin, footnotes (`*_fn`) & proper names** | 81 | Untranslated cuneiform rows `gilgamesh` (L117), `ur3` (L151), `hammurabi` (L152); untranslated `Nisan`/`ZIV` (L14), `Silas (Silvanus)` (L37), `Tyndale` (L55), `Tischendorf` (L62), `Septuagint lxx` (L64), `Gilead Watchtower` (L67), `Codex sinaiticus`/`vaticanus`/`Leningrad Codex` (L71–73), `Patmos` (L74), `Siddhartha Gautama` (L75), `Confucius` (L78), `Hijrah` (L79), `Cyrus The Great...` (L85), `Seleucus` (L86), `Angkor Wat` (L98), `QIN` (L122), `Gonghe Regency` (L129), `Gog of Magog` (L136), `Ibn sina` (L155), `Sui` (L178), `Lê` (L536); 19 malformed footnotes (L349–369); wrong case/non-NWT names in L186–312, L371–378 (`Абель`, `Джабал`, `Джубал`, `Джокшан`, `Медана`), L499, L500, L512, L527, L535 (`Трầн`) |
| **4. Era markers, circa (`бл.`), verse markers & JW NWT consistency** | 59 | Mixed `C.E.`, `CE`, `B.C.E.`, `AD`, `р. Н. Е.`, `р.е.`, `Cн.е.`, `До н.е.`, `до н.е.`, `до н.\u202fе.`; mixed `c.`, `c`, `C.`, `С.`, `в.`, `бл.`; English `(V5)`–`(V31A)`, `(W20 травня)`; non-NWT book/term forms (`1 Царі`, `Даніель`, `Ісая`, `2 Петро`, `1 Салонійці`, `Галатам`, `Ген`, `Король Півночі/Півдня`, `стає королем у віці` L50, `Велика юрба`, `Студенти Біблії`) + stray colon spaces (`12: 9`) |
| **5. Grammar, capitalization, typography & Unicode/script cleanup** | 37 | Latin `a` homoglyph in `А́дa` (L284); Cyrillic `ІІ` in `Єровоам ІІ` (L403); `Північні/Південні династій` gen. pl. (L522–523); masculine Chinese dynasties `Західний/Східний` (L516–519); uninflected/inverted phrases (`Гутенберг Біблія`, `Мамлюк султанат`, `Вульфіла Біблія`); straight quotes `"..."`; missing periods on `рр` (L172, L175); `Свята` → `Священна Римська імперія` (L144) |

*(Note: 11 biblical names at L243, L250–L252, L263, L283, L298, L304, L329, L346, and L347 use `ı́` (`\u0131\u0301`, Latin dotless `ı` + combining acute). Verification on `jw.org/uk` confirms the official Ukrainian NWT uses `ı́` (e.g., `Цı́лла`, `Рахı́ль`, `Нı́мрод`) to prevent dot-accent collision on `і`, so these are intentional NWT stress marks rather than accidental homoglyphs—only L250 `Рахı́л` is missing final `ь`, and L284 `А́дa` has a genuine stray Latin `a`.)*

---

## 1. Critical Factual, Copy-Paste, Dropped-Content & Missing-Era Bugs

| Line | Key | English | Current `text` | Proposed Fix | Issue |
|---:|---|---|---|---|---|
| 4 | `pdf_subject` | Timeline of human history from 4000 B.C.E. to present | `Графік людства` | `Хронологія історії людства від 4000 р. до н. е. до сьогодні` | Truncated (dropped `4000 B.C.E. to present`); `Графік людства` = "Chart of humanity" |
| 42 | `event_exodus` | Exodus from Egypt on Nisan 14th, 1513 B.C.E. | `Вихід з Єгипту 14 -го, 1513 р. до н. е.` | `Вихід з Єгипту 14 нісана 1513 р. до н. е.` | **Dropped month `нісана`**; stray space in `14 -го` |
| 48 | `event_destruction_jerusalem2` | Destruction of Jerusalem 70 C.E. by Rome under Titus | `Знищення Єрусалиму 70 C.` | `Знищення Єрусалима 70 н. е. Римом під проводом Тита` | **Truncated:** dropped `by Rome under Titus` and corrupted `C.E.` to `C.` |
| 49 | `event_1914` | End of the time of the nations (Luke 21:24), God’s Kingdom starts to rule in heaven 1914 C.E. | `Кінець часу Націй (Лука 21:24) Царство Боже починає правити на небі 1914 р.` | `Кінець визначених часів народів (Луки 21:24), Боже Царство починає правити на небі 1914 н. е.` | **Dropped `н. е.`** after `1914 р.`; `Націй` → `народів`; `Лука` → `Луки`; missing comma |
| 63 | `dead_sea_scrolls` | Dead Sea Scrolls written | `Супрониз мертвого моря` | `Написано сувої Мертвого моря` | **Gibberish `Супрониз`** (garbled `Сувої`) + **dropped `written`** + lowercase `мертвого` |
| 109 | `Pythagoras` | Pythagoras c. 570 – c. 495 B.C.E. | `Pythagoras c. 570 - c. 495` | `Піфагор бл. 570 – бл. 495 рр. до н. е.` | **Dropped `до н. е.`**; untranslated `Pythagoras` and `c.` |
| 113 | `Cicero` | Cicero 106–43 BC | `Цицерон 106–43` | `Цицерон 106–43 рр. до н. е.` | **Dropped `до н. е.`** |
| 118 | `epic_gilgamesh` | Epic of Gilgamesh (Sîn-lēqi-unninni) | `Епос про Гільгамеша` | `Епос про Гільгамеша (Сін-лекі-уннінні)` | **Dropped `(Sîn-lēqi-unninni)`** |
| 125 | `sixteen-kingdoms` | Sixteen kingdoms 304-439 C.E. | `Шістнадцять королівств 304-439 Cн.е.` | `Шістнадцять держав 304–439 рр. н. е.` *(or `Шістнадцять царств 304–439 н. е.`)* | **Corrupted era `Cн.е.`** (stray Latin `C`) + `королівств` |
| 128 | `tang-dynasty1_c` | Tang | `Дерен` | `Тан` | **Severe lexical hallucination:** translated `Tang` as `Дерен` ("dogwood / tart")! |
| 170 | `american_civil_war` | American Civil War 1861-1865 | `Громадянська війна США 1861-65` | `Громадянська війна в США 1861–1865 рр.` | **Truncated year `1861-65`** (fails numeric parity with `1865`) |
| 208 | `Barak` | Barak, Deborah, Jael | `Барак` | `Барак, Девора, Яїл` | **Dropped Девора and Яїл** (verified on `jw.org/uk` Judges 4) |
| 278 | `Basemath` | Basemath | `Оголіва́ма` | `Басма́т` | **Copy-paste bug from L293 (`Oholibamah`)!** JW Ukrainian NWT (Буття 36:3) uses **`Басма́т`** |
| 463 | `1914CE` | 1914-1918 C.E. | `1914—1918` | `1914–1918 н. е.` | **Dropped `н. е.`** |
| 513 | `Galileo` | Galileo Galilei | `Галілей Галілей` | `Галілео Галілей` | **Duplicated token `Галілей Галілей`**, dropped given name `Галілео` |
| 537 | `revival_le_dynasty_c` | Trịnh lords and Nguyễn lords | `Відродження династії Lê` | `Правителі Чінь та Нгуєн` | **Stale translation** of old `Revival Lê dynasty` source + untranslated `Lê` |

---

## 2. Severe Google Translate Blunders

| Line | Key | English | Current `text` | Proposed Fix | Issue |
|---:|---|---|---|---|---|
| 3 | `pdf_title` | 6,000 Years of Human History — A Timeline | `6000 років людська історія візуалізована` | `6 000 років історії людства — Хронологія` | Broken grammar (`людська історія візуалізована` nominative) + outdated `візуалізована` |
| 12 | `Deluge` | Deluge | `Зливати` | `Потоп` | Verb infinitive `"to pour out / drain"` instead of noun **`Потоп`** |
| 15 | `69weeks` | Jesus baptized autumn 29 C.E. | `Ісус охрестив осінь 29 н. е.` | `Ісус охрестився восени 29 н. е.` *(or `Ісус охрещений восени 29 н. е.`)* | **Active voice `охрестив`** reads "Jesus baptized autumn"! |
| 25 | `jesus_service` | 3.5 years of Jesus’ service, executed Nisan 14, 33 C.E. | `3,5 роки служби Ісуса, виконував Нісан 14 -го, 33 р.е.` | `3,5 року служіння Ісуса, страчений 14 нісана 33 н. е.` | **`виконував`** ("he carried out") + **`служби`** (`служіння`) + bogus **`33 р.е.`** + `14 -го` |
| 29 | `7times2` | 7 times – 2520 years to the Messianic Kingdom 1914 C.E. (Daniel 4:23) | `7 разів - 2520 років до Месіанського королівства 1914 р. Н. Е. (Даніель 4:23)` | `7 часів — 2520 років до Месіанського Царства, 1914 н. е. (Даниїла 4:23)` | **`7 разів`** ("7 occurrences") instead of **`7 часів`**; `королівства` → `Царства`; `р. Н. Е.`; `Даніель` → `Даниїла` |
| 36 | `circumcision` | Circumcision issue at Antioch, conference in Jerusalem c. 49 C.E. | `Випуск обрізання в Антіохії, конференція в Єрусалимі c. 49 C.E.` | `Питання обрізання в Антіохії, нарада в Єрусалимі бл. 49 н. е.` | **`Випуск`** = "issue/edition of a magazine" instead of **`Питання`**; `c.` / `C.E.` |
| 41 | `rome2` | Paul’s second imprisonment in Rome c. 65 C.E., 2 Timothy written, Paul executed | `Друге ув'язнення Павла в Римі c. 65 CE, 2 Тімоті написано, Павло виконано` | `Друге ув’язнення Павла в Римі бл. 65 н. е., написано 2 Тимофія, Павла страчено` | **`Павло виконано`** ("Paul performed") instead of **`Павла страчено`**; `2 Тімоті` → `2 Тимофія`; `c. 65 CE` |
| 43 | `event_division_kingdom` | Division of Israel 997 B.C.E. | `Відділ Ізраїлю 997 р. до н. е.` | `Поділ Ізраїлю 997 до н. е.` | **`Відділ`** = "department/office section" instead of **`Поділ`** |
| 58 | `ransom` | Middle of week “sacrifice to cease” Daniel 9:27 | `Середина тижня "Жертва, щоб припинити" Даніель 9:27` | `Середина тижня — «припиниться жертва», Даниїла 9:27` | Literal `"Жертва, щоб припинити"` ("sacrifice in order to stop") + `Даніель` + straight quotes |
| 65 | `watchtower` | First issue of “Zion’s Watch Tower and Herald of Christ’s Presence” published in 1879 | `Перший випуск "Сіонської вежі та Геральд Христового присутності" опубліковано в 1879 році` | `Перший випуск «Сіонської Вартової башти і вісника Христової присутності» опубліковано в 1879 році` | Missing `Вартової`, untranslated `Геральд`, gender mismatch `Христового присутності` |
| 80 | `moses_escape` | 1553 B.C.E. Moses has to escape Egypt – Exodus 2:15, Acts 7:23 | `1553 р. B.C.E. Мойсей повинен уникнути Єгипту - Вихід 2:15, Дії 7:23` | `1553 до н. е. Мойсей змушений втекти з Єгипту — Вихід 2:15, Дії 7:23` | **`уникнути Єгипту`** ("avoid Egypt") instead of **`втекти з Єгипту`**; raw `B.C.E.` |
| 81 | `10plagues` | 1513 B.C.E. Egypt receives 10 plagues | `1513 р. До н.е. Єгипет отримує 10 чум` | `1513 до н. е. На Єгипет спадають 10 кар` *(or `Єгипет зазнає 10 кар`)* | **`10 чум`** ("10 bubonic plagues") instead of biblical **`10 кар`**; `До н.е.` |
| 82 | `joseph_sold` | Joseph sold as a slave at the age of 17 – Gen 37:2 | `Йосиф продав як раба у віці 17 років - Ген 37: 2` | `Йосипа продано в рабство у віці 17 років — Буття 37:2` | **Active voice `Йосиф продав`** ("Joseph sold someone") + untranslated **`Ген`** (`Gen`) + `37: 2` + `Йосиф` |
| 83 | `affliction` | 400-year affliction (Acts 7:6) – Ishmael 1913 B.C.E. | `400 років заподіяння (Дії 7: 6) - Ізмаїл 1913 р. До н.е.` | `400 років утиску (Дії 7:6) — Ізмаїл, 1913 до н. е.` | **`заподіяння`** ("inflicting harm" from old `infliction` key!) → JW NWT **`утиску`**; `7: 6`; `До н.е.` |
| 88 | `king_south` | Ptolemy I, II, III, IV (v11, 12), V (v15, 16) to the Battle of Actium 31 B.C.E. | `Птолемея I, II, III, IV (V11, 12), V (V15, 16) до бойового акту 31 до н. е.` | `Птолемей I, II, III, IV (в. 11, 12), V (в. 15, 16) до битви при Акції 31 до н. е.` | **`до бойового акту`** ("to the combat act"!) instead of **`до битви при Акції`**; genitive `Птолемея`; `(V11...)` |
| 96 | `time_of_end` | Presence of Christ, Conclusion of the system of things (Matthew 24:3), the last days (2 Timothy 3:1) | `Присутність Христа, Висновок системи речей (Матвія 24: 3), останні дні (2 Тимофія 3: 1)` | `Присутність Христа, закінчення системи речей (Матвія 24:3), останні дні (2 Тимофія 3:1)` | **`Висновок`** ("logical conclusion/inference") → JW NWT **`закінчення системи речей`**; colon spaces |
| 99 | `notre-dame` | Notre-Dame de Paris built 1163-1260 | `Нотр-Дам де Париж побудував 1163-1260` | `Собор Паризької Богоматері збудовано 1163–1260` | **Active voice `побудував`** ("Notre-Dame built [something]") |
| 100 | `babel` | Tower of Babel built | `Бабельна вежа побудована` | `Збудовано Вавилонську вежу` *(or `Вавилонська вежа збудована`)* | **`Бабельна вежа`** (anglicism from `Babel`) instead of **`Вавилонська вежа`** |
| 101 | `affliction1` | 400-year affliction | `400 років заподіяння` | `400 років утиску` | Same mistranslation **`заподіяння`** as L83 |
| 132 | `Angloamerica2` | The Anglo-American World Power is symbolized by the feet of iron mixed with clay in the prophecy in Daniel 2:33, 41-43 | `Англо-американець символізується ногами заліза, змішаним з глиною в пророцтві в Даниїлі 2:33, 41-43` | `Англо-Американську світову державу символізують ступні із заліза, змішаного з глиною, у пророцтві з Даниїла 2:33, 41–43` | **`Англо-американець`** = an individual person; `ногами` → JW NWT **`ступні`**; `в Даниїлі` → `з Даниїла` |
| 137 | `sheep_goat` | Earth’s inhabitants are judged, separating sheep and goats (Matthew 25:31-33) | `Мешканці Землі судять, розділяючи овець та кіз (Матвія 25: 31-33)` | `Мешканців землі судять, відділяючи овець від кіз (Матвія 25:31–33)` | **Active voice `Мешканці Землі судять`** ("Earth's inhabitants judge [others]") + `25: 31-33` |
| 148 | `Teotihuacan` | Largest city in the Americas, pyramids built c. 200 C.E. | `Найбільше місто в Америці, піраміди будують c. 200 н. е.` | `Найбільше місто в Америці, піраміди збудовані бл. 200 н. е.` | **Active present `піраміди будують`** ("pyramids build") + `c.` |
| 154 | `al-azhar` | Al-Azhar University established in Cairo | `У Каїрі університет Аль-Азхар створений у Каїрі` | `У Каїрі засновано університет Аль-Азхар` | **Duplicated `У Каїрі ... у Каїрі`** at start and end |
| 159 | `xia-dynasty2` | c. 2070 – c. 1600 B.C.E.; era first alluded to during the Western Zhou period | `c. 2070 - c. 1600 р. До н.е.; Епоха спочатку згадується в західний період Чжоу` | `бл. 2070 – бл. 1600 до н. е.; епоха вперше згадується в період Західної Чжоу` | **`спочатку`** ("at first") instead of **`вперше`** ("first"); `c.`; `р. До н.е.`; word order |
| 497 | `Julius` | Julius | `Юлія` | `Юлій` | **Feminine/genitive `Юлія`** instead of masculine nominative **`Юлій`** |
| 503 | `nicaea1` | First Council of Nicaea | `Перша рада Нікеї` | `Перший Нікейський собор` | **`рада Нікеї`** ("city council") instead of **`Перший Нікейський собор`** |
| 509 | `southern-song_c` | Southern Song | `Південна пісня` | `Південна Сун` | **`пісня`** ("music song") instead of Chinese dynasty **`Сун`** |
| 510 | `northern-song_c` | Northern Song | `Північна пісня` | `Північна Сун` | **`пісня`** ("music song") instead of Chinese dynasty **`Сун`** |
| 540 | `lombard_c` | Lombard Kingdom | `Ломбардське королівство` | `Лангобардське королівство` | Historical misnomer (`Ломбардське` = modern Lombardy vs **`Лангобардське королівство`**) |

---

## 3. Untranslated English/Latin, Footnotes (`*_fn`) & Proper Names

### A. Standalone Entries, Historical Figures & Genealogical Names (62 rows)

| Line | Key | English | Current `text` | Proposed Fix | Issue |
|---:|---|---|---|---|---|
| 14 | `temple1` | Nisan 1513 B.C.E. to Ziv 1034 B.C.E. | `Nisan 1513 до н. е.. до ZIV 1034 до н. е.` | `Нісан 1513 до н. е. — зів 1034 до н. е.` | Untranslated `Nisan`, `ZIV` + stray double period `..` + `до ... до` |
| 35 | `missionary1` | First Missionary Journey of Paul, c. 47-48 C.E. with Barnabas and John Mark | `Перша місіонерська подорож Павла, c. 47-48 C.E. з Барнаба та Джоном Марком` | `Перша місіонерська подорож Павла, бл. 47–48 н. е., з Варнавою та Іваном Марком` | `Барнаба` → `Варнавою`, `Джоном Марком` → `Іваном Марком`, `c.`, `C.E.` |
| 37 | `missionary2` | Second Missionary Journey c. 49-52 C.E. with Silas (Silvanus) | `Друга місіонерська подорож c. 49-52 C.E з Silas (Silvanus)` | `Друга місіонерська подорож бл. 49–52 н. е. із Силою (Сильваном)` | Untranslated `Silas (Silvanus)`, `c.`, `C.E` |
| 51 | `vulgate` | Vulgate completed by Jerome (Latin translation of the Bible) c. 405 C.E. | `Вулгейт завершений Джеромом (латинський переклад Біблії) c. 405 C.E.` | `Вульгата завершена Єронімом (латинський переклад Біблії) бл. 405 н. е.` | Anglicized `Вулгейт`/`Джеромом` → `Вульгата`/`Єронімом`, `c.`, `C.E.` |
| 53 | `erasmus` | Greek text of Christian Greek Scriptures published by Desiderius Erasmus of Rotterdam 1516 | `Грецький текст християнських грецьких Писань, опублікований Десайдієм Еразмом Роттердама 1516` | `Грецький текст Християнських Грецьких Писань, опублікований Дезідерієм Еразмом Роттердамським у 1516 році` | Garbled **`Десайдієм Еразмом Роттердама`** |
| 55 | `tyndale` | English Bible translation by Tyndale 1536 | `Англійський переклад Біблії від Tyndale 1536` | `Англійський переклад Біблії Тиндейла 1536` | Untranslated `Tyndale` |
| 56 | `king_james` | King James Bible 1611 | `Король Джеймс Біблія 1611` | `Біблія короля Якова 1611` | Anglicism `Король Джеймс Біблія` |
| 62 | `tischendorf` | Tischendorf discovers the Codex Sinaiticus from the 4th century in 1844 | `Tischendorf виявляє кодекс Синайтік з 4 століття 1844 року` | `Тішендорф відкриває Синайський кодекс IV століття в 1844 році` | Untranslated `Tischendorf` + garbled `кодекс Синайтік` |
| 64 | `septuagint` | Septuagint LXX translated | `Septuagint lxx перекладений` | `Переклад Септуагінти (LXX)` | Untranslated `Septuagint lxx` |
| 67 | `gilead_school` | Watchtower Bible School of Gilead begins on Monday, February 1, 1943 | `Біблійна школа Gilead Watchtower починається в понеділок, 1 лютого 1943 року` | `Біблійна школа «Вартової башти» Ґілеад розпочинає роботу в понеділок, 1 лютого 1943 року` | Untranslated `Gilead Watchtower` |
| 71 | `codex_sinaiticus` | Codex Sinaiticus written | `Codex sinaiticus написаний` | `Написано Синайський кодекс` | Untranslated `Codex sinaiticus` |
| 72 | `codex_vaticanus` | Codex Vaticanus written | `Codex vaticanus написано` | `Написано Ватиканський кодекс` | Untranslated `Codex vaticanus` |
| 73 | `leningrad_codex` | Leningrad Codex written in Cairo 1008 C.E. | `Leningrad Codex, написаний у Каїрі AD 1008` | `Ленінградський кодекс, написаний у Каїрі 1008 н. е.` | Untranslated `Leningrad Codex`, `AD` |
| 74 | `john` | John writes “Revelation” while exiled on Patmos 96-98 C.E. | `Джон пише "Об'явлення", засланий на Patmos 96-98 C.E.` | `Іван пише «Об’явлення» на засланні на острові Патмос 96–98 н. е.` | English **`Джон`** → `Іван`, untranslated `Patmos`, `C.E.` |
| 75 | `buddha` | The Buddha – Siddhartha Gautama c. 563–c. 483 B.C.E. | `Будда-Siddhartha Gautama C.563-C.483 до н. е.` | `Будда — Сіддхартха Ґаутама, бл. 563 – бл. 483 до н. е.` | Untranslated `Siddhartha Gautama`, `C.` |
| 78 | `confucius` | Confucius c. 551–c. 479 B.C.E. | `Confucius C.551-C.479 до н. е.` | `Конфуцій, бл. 551 – бл. 479 до н. е.` | Untranslated `Confucius`, `C.` |
| 79 | `hijrah` | Hijrah – Journey from Mecca to Medina, July 16, 622 | `Hijrah - Подорож Мекка до Медіни 16 липня 622` | `Хіджра — подорож з Мекки до Медини, 16 липня 622` | Untranslated `Hijrah`, missing `з` before `Мекки` |
| 85 | `persia` | Cyrus the Great, Cambyses II, Darius I 490 B.C.E., Xerxes I 480 B.C.E. (husband of Esther, Daniel 11:2) | `Cyrus The Great, Cambyses II, Darius I 490 до н. е., Xerxes I 480 до н. е. (чоловік Естер, Даніель 11: 2)` | `Кір Великий, Камбіз II, Дарій I 490 до н. е., Ксеркс I 480 до н. е. (чоловік Естер, Даниїла 11:2)` | Untranslated Persian kings + `Даніель 11: 2` |
| 86 | `king_north` | Seleucus I Nicator (v5) Syria to Antiochus III (v10) and Seleucus IV (v18, 19) down to Octavian (v20) and Tiberius (v21-24) | `Seleucus I Nicator (V5) Сирія до Антіоха III (V10) та Seleucus IV (V18, 19) аж до Октавіана (V20) та Тіберія (V21-24)` | `Селевк I Никатор (в. 5), Сирія, до Антіоха III (в. 10) та Селевка IV (в. 18, 19), аж до Октавіана (в. 20) та Тиберія (в. 21–24)` | Untranslated `Seleucus... Nicator`, English `(V5)`–`(V21-24)` |
| 92 | `king_north2` | Germany with Emperor William I 1871 (v28), 1914 (v29), 1935 (v30b), 1939 (v31a) | `Німеччина з імператором Вільямом I 1871 (V28), 1914 (V29), 1935 (V30B), 1939 (V31A)` | `Німеччина з імператором Вільгельмом I: 1871 (в. 28), 1914 (в. 29), 1935 (в. 30б), 1939 (в. 31а)` | English `Вільямом` → `Вільгельмом`, `(V28)`–`(V31A)` |
| 98 | `suryavarman2` | King Suryavarman II builds Angkor Wat 1113-1150 | `Король Сураварман II будує Angkor Wat 1113-1150` | `Цар Сур’яварман II будує Ангкор-Ват 1113–1150` | Untranslated `Angkor Wat`, typo `Сураварман` |
| 114 | `lachish_letters` | Lachish letters c. 590 B.C.E. | `Ліші листи бл. 590 до н. е.` | `Листи з Лахіша бл. 590 до н. е.` | Garbled **`Ліші`** (`Лахіша`) |
| 115 | `lachish_reliefs` | Lachish reliefs c. 681 B.C.E. | `Лахіші рельєфи бл. 681 до н. е.` | `Рельєфи з Лахіша бл. 681 до н. е.` | Uninflected `Лахіші` |
| 117 | `gilgamesh` | Gilgamesh and Aga 𒇽𒆥𒄄𒀀𒀝𒂵 | `Gilgamesh and Aga 𒇽𒆥𒄄𒀀𒀝𒂵` | `Гільгамеш і Ага 𒇽𒆥𒄄𒀀𒀝𒂵` | Untranslated English (preserve cuneiform verbatim) |
| 122 | `qin-dynasty` | Qin 221-207 B.C.E. | `QIN 221-207 р. до н. е.` | `Цінь 221–207 рр. до н. е.` | Untranslated `QIN` |
| 129 | `gonghe` | Gonghe Regency 841-828 B.C.E. | `Gonghe Regency 841-828 до н. е.` | `Регентство Гунхе 841–828 до н. е.` | Untranslated `Gonghe Regency` |
| 133 | `Manetho` | Manetho writes Aegyptiaca | `Мането пише aegyptiaca` | `Манефон пише «Єгиптіаку»` *(or `«Aegyptiaca»`)* | Untranslated lowercase `aegyptiaca`, `Мането` → `Манефон` |
| 135 | `peace_security` | “Peace and security!” (1 Thessalonians 5:3, this is one possibility, QfR 26/2, 25/11) | `«Мир і безпека!» (1 Фессалонікійців 5:3, це одна з можливостей, QfR 26/2, 25/11)` | `«Мир і безпека!» (1 Фессалонікійців 5:3, це одна з можливостей, «Запитання читачів» 26/2, 25/11)` *(or `ЗЧ 26/2, 25/11`)* | Untranslated English abbreviation `QfR` |
| 136 | `gog_of_magog` | Attack of Gog of Magog (Ezekiel 38:1, 2, 9-12, 18-23) | `Атака Gog of Magog (Єзекіїль 38: 1, 2, 9-12, 18-23)` | `Напад Ґоґа з Маґоґа (Єзекіїля 38:1, 2, 9–12, 18–23)` *(or `Гога з Магога`)* | Untranslated `Gog of Magog` + `Єзекіїль 38: 1...` |
| 149 | `Dionysius_Exiguus` | Dionysius Exiguus, inventor of Anno Domini | `Діонісій Енгуус, винахідник Анно Доміні` | `Діонісій Малий, винахідник Anno Domini` | Garbled `Енгуус`, transliterated `Анно Доміні` |
| 150 | `Umayyad_c` | Umayyad | `Умейяд` | `Омеяди` | Anglicized singular `Умейяд` → **`Омеяди`** |
| 151 | `ur3` | Ur III Dynasty 𒋀𒀕𒆠 | `Ur III Dynasty 𒋀𒀕𒆠` | `Третя династія Уру 𒋀𒀕𒆠` *(or `Династія Ур III 𒋀𒀕𒆠`)* | Untranslated English (preserve cuneiform verbatim) |
| 152 | `hammurabi` | Hammurabi 𒄩𒄠𒈬𒊏𒁉 | `Hammurabi 𒄩𒄠𒈬𒊏𒁉` | `Хаммурапі 𒄩𒄠𒈬𒊏𒁉` | Untranslated English (preserve cuneiform verbatim) |
| 153 | `Al-Khwarizmi` | al-Khwarizmi writes Al-Jabr (Algebra) | `Аль-Хваріцмі пише Аль-Джабр (Алгебра)` | `Аль-Хорезмі пише «Аль-Джабр» (Алгебра)` | Misspelled **`Аль-Хваріцмі`** |
| 155 | `Ibn-Sina` | Ibn Sina or Avicenna | `Ibn sina або avicenna` | `Ібн Сіна або Авіценна` | Untranslated `Ibn sina`, `avicenna` |
| 178 | `sui_dynasty_c` | Sui | `Sui` | `Суй` | Untranslated `Sui` |
| 186 | `Jared` | Jared | `Яре́да` | `Яре́д` | Genitive case `Яре́да` → nominative **`Яре́д`** |
| 202 | `Jacob` | Jacob | `Яков` | `Яків` | Non-standard/Russian `Яков` → **`Яків`** (matches L162, L237) |
| 212 | `Jephthah` | Jephthah | `Їфтаха` | `Їфтах` | Genitive case `Їфтаха` → nominative **`Їфтах`** |
| 221 | `Malachi` | Malachi | `Малахії` | `Малахія` | Genitive case `Малахії` → nominative **`Малахія`** |
| 236 | `Zerubbabel` | Zerubbabel (Luke 3:27) | `Зорова́вел (Луки 3:27)` | `Зорова́вель (Луки 3:27)` | Missing soft sign `ь` (JW NWT Луки 3:27: `Зорова́вель`) |
| 250 | `Rachel` | Rachel | `Рахı́л` | `Рахı́ль` | Missing soft sign `ь` (JW NWT Буття 30:1: `Рахı́ль`) |
| 259 | `Dinah` | Dinah | `Дина` | `Діна` | JW Ukrainian NWT uses **`Діна`** |
| 276 | `Maacah` | Maacah | `Маа́ху` | `Маа́ха` | Accusative case `Маа́ху` (from Буття 22:24) → nominative **`Маа́ха`** |
| 308 | `Jokshan` | Jokshan | `Джокшан` | `Йокша́н` | English `J-` (`Джокшан`); JW NWT Буття 25:2: **`Йокша́н`** |
| 309 | `Medan` | Medan | `Медана` | `Меда́н` | Genitive/accusative `Медана` (Буття 25:2) → nominative **`Меда́н`** |
| 310 | `Midian` | Midian | `Мідіан` | `Мідія́н` | JW NWT Буття 25:2: **`Мідія́н`** |
| 311 | `Ishbak` | Ishbak | `Ішбак` | `Їшба́к` | JW NWT Буття 25:2: **`Їшба́к`** |
| 312 | `Shuah` | Shuah | `Шуа` | `Шуа́х` | Dropped `-х`; JW NWT Буття 25:2: **`Шуа́х`** |
| 371 | `Abel` | Abel | `Абель` | `Авель` | English spelling `Абель` → JW NWT Буття 4:2: **`Авель`** |
| 373 | `Mehujael` | Mehujael | `Мехуджаель` | `Мегуяї́л` | English `J-` (`Мехуджаель`) → JW NWT Буття 4:18: **`Мегуяї́л`** |
| 374 | `Methushael` | Methushael | `Мафушаель` | `Метушаї́л` | Hybrid spelling → JW NWT Буття 4:18: **`Метушаї́л`** |
| 375 | `Jabal` | Jabal | `Джабал` | `Ява́л` | English `J-` (`Джабал`) → JW NWT Буття 4:20: **`Ява́л`** |
| 376 | `Jubal` | Jubal | `Джубал` | `Юва́л` | English `J-` (`Джубал`) → JW NWT Буття 4:21: **`Юва́л`** |
| 377 | `Zillah` | Zillah | `Зілла` | `Цı́лла` *(or `Цілла`)* | JW NWT Буття 4:19, 22: **`Цı́лла`** |
| 378 | `Tubal-cain` | Tubal-cain | `Тубал-каїн` | `Тува́л-Ка́їн` | Lowercase `к` + `б` → JW NWT Буття 4:22: **`Тува́л-Ка́їн`** |
| 499 | `Nero` | Nero | `Неро` | `Нерон` | English `Nero` → Ukrainian **`Нерон`** |
| 500 | `Galba-Otho-Vitellius` | Galba, Otho and Vitellius (Year of the Four Emperors) | `Гальба, Ото та Вітеллій (рік чотирьох імператорів)` | `Гальба, Отон та Вітеллій (Рік чотирьох імператорів)` | `Ото` → Ukrainian **`Отон`**; capitalization |
| 512 | `Copernicus` | Nicolaus Copernicus | `Ніколаус Коперник` | `Миколай Коперник` | Latin `Ніколаус` → Ukrainian **`Миколай Коперник`** |
| 527 | `Genghis` | Genghis Khan | `Гінгіс Хан` | `Чингісхан` | Garbled **`Гінгіс Хан`** → **`Чингісхан`** |
| 535 | `tran_dynasty_c` | Trần dynasty | `Династія Трầн` | `Династія Чан` | **Mixed Cyrillic + Vietnamese Latin `Трầн`** |
| 536 | `le_dynasty_c` | Lê dynasty | `Династія Lê` | `Династія Ле` | Untranslated Vietnamese `Lê` |

### B. Footnotes Cluster (L349–L369 — 19 flagged rows)

*(L363 `15) Хетти: Буття 15:20` and L365 `Єгуди́т?` are already clean. Every other footnote has untranslated English book names/calques, singular demonyms, or non-NWT book titles verified against `jw.org/uk`.)*

| Line | Key | Current `text` | Proposed Fix | Issues |
|---:|---|---|---|---|
| 349 | `Ham_fn` | `1) Єгиптяни: Псалми 105:23` | `1) Єгиптяни: Псалом 105:23` | `Псалми` → singular `Псалом 105:23` (matching L141, L314) |
| 350 | `Canaan_fn` | `2) Ханаанітяни: Джошуа 13:3` | `2) Ханаанці: Ісуса Навина 13:3` | English **`Джошуа`** (`Joshua`); NWT demonym `ханаанці` |
| 351 | `Aram_fn` | `3) Арамейці: Осія 12:12` | `3) Арамеї: Осії 12:12` | NWT `арамеї`; nominative `Осія` → genitive `Осії` |
| 352 | `Elam_fn` | `4) Еламіт: Езра 4:9` | `4) Еламіти: Ездри 4:9` | Singular `Еламіт`; English `Езра` → `Ездри` |
| 353 | `Asshur_fn` | `5) Ассирійці: Єзекіїль 27:23` | `5) Ассирійці: Єзекіїля 27:23` | Nominative `Єзекіїль` → genitive `Єзекіїля` |
| 354 | `Casluh_fn` | `6) Филістин: 1 Хроніки 1:12` | `6) Філістимляни: 1 Хронік 1:12` | Garbled singular `Филістин`; `1 Хроніки` → NWT `1 Хронік` |
| 355 | `Cush_fn` | `7) Ефіопський [Кушит]: 2 Царі 19:9` | `7) Ефіопи [кушити]: 2 Царів 19:9` | Adjective `Ефіопський` + singular `Кушит`; `2 Царі` → NWT `2 Царів` |
| 356 | `Edom_fn` | `8) Едомити: числа 20:14-17` | `8) Едомляни: Числа 20:14–17` | English `-ite` calque `Едомити`; lowercase `числа` |
| 357 | `Moab_fn` | `9) Моабіт: Второзаконня 23:3, 4` | `9) Моавітяни: Повторення Закону 23:3, 4` | Singular `Моабіт`; `Второзаконня` → JW NWT **`Повторення Закону`** |
| 358 | `Ammon_fn` | `10) Аммоніти: Ісуса Навина 12:2` | `10) Аммонітяни: Ісуса Навина 12:2` | `Аммоніти` → NWT `Аммонітяни` |
| 359 | `Midian_fn` | `11) Мадіанії: Числа 31:2, 3` | `11) Мідіянітяни: Числа 31:2, 3` | Garbled `Мадіанії` → NWT `Мідіянітяни` |
| 360 | `Amalek_fn` | `12) Амалекіт: 1 Самуїл 15:2` | `12) Амаликітяни: 1 Самуїла 15:2` | Singular `Амалекіт`; nominative `1 Самуїл` → `1 Самуїла` |
| 361 | `Teman_fn` | `13) Теманіти: Йов 42:7` | `13) Теманітяни: Йова 42:7` | `Теманіти` → `Теманітяни`; nominative `Йов` → `Йова` |
| 362 | `Sidon_fn` | `14) Сідонці: Захарія 9:2` | `14) Сидоняни: Захарія 9:2` | `Сідонці` → NWT `Сидоняни` |
| 364 | `Jebusite_fn` | `16) Єбузити: Ісуса Навина 15:63` | `16) Євусеї: Ісуса Навина 15:63` | English `-ite` calque `Єбузити` → JW NWT Josh 15:63 `євусеї` |
| 366 | `Lud_fn` | `17) Лідіани: 1 Хронік 1:17` | `17) Лідійці: 1 Хронік 1:17` | English `-ian` calque `Лідіани` → `Лідійці` |
| 367 | `Ishmael_fn` | `18) Ізмаеліти: Буття 37:27` | `18) Ізмаїльтяни: Буття 37:27` | English `-ite` calque `Ізмаеліти` → `Ізмаїльтяни` |
| 368 | `Amorite_fn` | `19) Аморити: Судді 6:10` | `19) Амореї: Суддів 6:10` | `Аморити` → NWT Judg 6:10 `амореї`; `Судді` → `Суддів` |
| 369 | `Hivite_fn` | `20) Хіввея́ни [Гіво́н]: Ісуса Навина 9:3, 7` | `20) Хіввея́ни [Гів’он]: Ісуса Навина 9:3, 7` | JW NWT Josh 9:3 uses **`Гів’он`** (not `Гіво́н`) |

---

## 4. Era Markers, Circa (`бл.`), Verse Markers & JW Ukrainian NWT Consistency

### A. Era Markers (`до н. е.` / `н. е.`)
Official JW Ukrainian publications (`jw.org/uk`, Daniel 2 Appendix B) use **`до н. е.`** and **`н. е.`** (with `р.` / `рр.` optional in full-sentence prose). Note that `L5`, `L6`, and `L458–L462` currently encode a narrow no-break space `U+202F` (`до н.\u202fе.` / `н.\u202fе.`), whereas other rows have raw English, missing spaces, uppercase `Н. Е.`, or bogus `р.е.` / `Cн.е.`:
- **English/Latin era markers left in:** `L35–L41`, `L51`, `L74`, `L77` (`C.E.` / `CE`), `L73` (`AD`), `L80`, `L467` (`B.C.E.`).
- **Corrupted/malformed era markers:** `L25` (`33 р.е.`), `L29` & `L59` (`р. Н. Е.`), `L48` (`70 C.`), `L125` (`Cн.е.`), `L130`, `L158`, `L159`, `L162` (`р. До н.е.`).
- **Missing space `до н.е.` / `н.е.`:** `L26`, `L27`, `L45–L47`, `L76`, `L123`, `L161`, `L457`, `L468–L470`.
- **Inconsistent `р.`/`рр.` with `U+202F`:** `L13`, `L20`, `L21`, `L106`, `L107`, `L466` (`1593 по 1473 р. до н.\u202fе.`, `770-256 р. до н.\u202fе.` — singular `р.` for a date range instead of `рр.` or omitting `р.`).

### B. Circa (`бл.`), Verse Markers (`в.`) & Watchtower References
- **Circa markers:** Currently mixes `c.` (L35–39, L41, L51, L76–77, L106, L110–111, L120–121, L148, L159, L166, L171), bare `c` (L108 `c 100`), `C.` without space (L75, L78 `C.563-C.483`), Cyrillic `С.` (L40), bogus `в.` (L173 `в. 481/509`), and standard Ukrainian **`бл.`** (already used on L112, L114–116, L130). → Recommend standardizing all circa markers to **`бл.`**
- **Verse markers:** L86, L88, L92 leave raw uppercase English `(V5)`, `(V10)`, `(V11, 12)`, `(V18, 19)`, `(V20)`, `(V21-24)`, `(V28)`, `(V29)`, `(V30B)`, `(V31A)`. → Standardize to **`(в. 5)`**, **`(в. 10)`**, **`(в. 11, 12)`**, **`(в. 18, 19)`**, **`(в. 20)`**, **`(в. 21–24)`**, **`(в. 28)`**, **`(в. 29)`**, **`(в. 30б)`**, **`(в. 31а)`**; also `40b` → `40б` in L94.
- **Watchtower citation (`L95`):** `(W20 травня)` → **`(w20.05)`** (or `(w20 травня)`).
- **Stray colon spaces in Scripture refs:** `L23`, `L45`, `L57`, `L82`, `L84`, `L85`, `L94`, `L96`, `L134`, `L136–L141`, `L162`, `L179`, `L464` have `4: 5`, `12: 9`, etc. → remove space after `:` (`4:5`, `12:9`).

### C. JW Ukrainian NWT Terminology & Bible Book Names (Verified on `jw.org/uk`)
- **Kings vs. European `Король`:**
  - `L50` (`became_king`, `checked=True`): `стає королем у віці` → **`стає царем у віці`** (ancient Israel/Judah monarchs are **`цар`**, matching L445 `Цар Навуходоносор`).
  - `L87`, `L89`, `L91`, `L163`, `L164`: `Король Півночі` / `Король Півдня` → **`Цар Півночі`** / **`Цар Півдня`** (or **`Північний цар`** / **`Південний цар`**; and `від Даніеля 11` → `з Даниїла 11`).
  - `L90`: `англо-американська світова влада` → **`Англо-Американська світова держава`** (matching L455–456 and `jw.org/uk`).
- **Key doctrinal terms & book names:**
  - `L23`, `L355`: `1 Царі` / `2 Царі` → **`1 Царів`** / **`2 Царів`**.
  - `L24`, `L29`, `L58`, `L59`, `L84`, `L85`, `L94`, `L165`, `L179`: `Даніель` / `Даниїл` / `Даніеля` → **`Даниїла`**.
  - `L27`: `Єремія 25:11` → **`Єремії 25:11`**.
  - `L45`, `L136`, `L353`: `Єзекіїль` → **`Єзекіїля`**.
  - `L57`: `Лука 3: 1, 21` → **`Луки 3:1, 21`**.
  - `L66`: `Студенти Біблії ... свідки Єгови (Ісая 43:10, 12)` → **`Дослідники Біблії ... Свідки Єгови (Ісаї 43:10, 12)`**.
  - `L138`: `правителів королівства ... 1 Салонійці` → **`правителів Царства ... 1 Фессалонікійців`** (matching L135).
  - `L139`: `Ісая 13: 9; 2 Петро 3:12` → **`Ісаї 13:9; 2 Петра 3:12`**.
  - `L141`: `Велика юрба виживає` → **`Великий натовп переживає`** (verified on `jw.org/uk`).
  - `L157`: `Галатам 3:17` → **`Галатів 3:17`**.
  - `L162`: `Йосиф ... (Ген 45:11; 47: 9)` → **`Йосип ... (Буття 45:11; 47:9)`** (matching L203 and `jw.org/uk`).
  - `L179`: `Марк 13:19; Даниїл 12: 1; Мт 24:21, 22` → **`Марка 13:19; Даниїла 12:1; Матвія 24:21, 22`**.

---

## 5. Grammar, Capitalization, Typography & Unicode/Script Cleanup

| Line | Key | Current `text` | Proposed Fix | Issue |
|---:|---|---|---|---|
| 28 | `exile2` | `Заслання` | `Вигнання` *(or keep `Заслання`)* | `Вигнання` matches L74 & JW NWT style for Babylonian exile |
| 32 | `30_year_war` | `Тридцять років війни в Європі 1618-1648` | `Тридцятилітня війна в Європі 1618–1648` | Standard Ukrainian historical name |
| 34 | `caleb` | `Більше 85 років` | `понад 85 років` | Lowercase start matching English `more than`; idiomatic `понад` |
| 44 | `event_destruction_samaria` | `Знищення Самарії 740 р. до н. е. від Ассирії` | `Знищення Самарії 740 до н. е. Ассирією` | `від Ассирії` ("from Assyria") → instrumental `Ассирією` |
| 52 | `gutenberg` | `Гутенберг Біблія надрукована 1455` | `Біблія Гутенберга надрукована 1455` | English word order → Ukrainian genitive `Біблія Гутенберга` |
| 68 | `new_world_translation1` | `Переклад Нового Світу Святого Письма, випущений у Манчестері...` | `«Переклад нового світу Святого Письма», випущений у Манчестері...` | Missing guillemets `«...»`; JW Ukrainian casing (`нового світу`) |
| 69 | `new_world_translation2` | `Переглянуто "Переклад Нового Світу Святого Письма", опублікований на щорічних зборах 2013 року...` | `Переглянутий «Переклад нового світу Святого Письма», випущений на щорічних зборах 2013 року...` | Voice/participle clash (`Переглянуто ... опублікований`); quotes `"..."` → `«...»` |
| 70 | `cold_war` | `Геополітична ситуація позначена "Холодна війна" 1945-1991` | `Геополітична ситуація під назвою «Холодна війна», 1945–1991` | Quotes `"..."` → `«...»`; awkward `позначена` |
| 103 | `Lots_daughters` | `Дочки лота` | `Дочки Лота` | Lowercase proper name `лота` → `Лота` |
| 116 | `mesha_stele` | `Стела Меша (моабітський камінь) бл. 840 до н. е.` | `Стела Меша (Моавітський камінь) бл. 840 до н. е.` | Russian `б` in `моабітський` → Ukrainian `Моавітський` (matches L104 `Моав`) |
| 119 | `gregorian` | `Грегоріанський календар 1582` | `Григоріанський календар 1582` | Typo `Грегоріанський` → `Григоріанський` |
| 124 | `three-kingdoms` | `Три королівства 220-280 н.е.` | `Три царства 220–280 н. е.` *(or `Епоха трьох держав 220–280 н. е.`)* | Chinese states are `царства` / `держави`, not `королівства` |
| 127 | `wu-zhou` | `690-705 Ву Чжоу` | `690–705 У Чжоу` | Standard Ukrainian pinyin transliteration `У Чжоу` |
| 131 | `siloam-tunnel` | `Єзекія розширює силоам -тунель` | `Єзекія розширює Сілоамський тунель` | Lowercase + stray hyphen `силоам -тунель` |
| 142 | `world_population` | `Всесвітнє населення в мільярдах за останні 2000 років` | `Населення світу в мільярдах за останні 2000 років` | More natural `Населення світу` |
| 144 | `holy_roman_empire_c` | `Свята Римська імперія - відома як Свята Римська імперія німецької нації після 1512 року` | `Священна Римська імперія — відома як Священна Римська імперія германської нації після 1512 року` | **`Свята`** → **`Священна`** Римська імперія |
| 145 | `mongol_empire` | `Монгольська імперія 1206 - 1294 н. е.` | `Монгольська імперія 1206 – 1294` *(or `...н. е.`)* | Extra `н. е.` not in English; `-` → `–` |
| 146 | `maya_classic_c` | `Майя Цивілізація - Класичний період` | `Цивілізація майя — класичний період` | Word order & capitalization (matching L147) |
| 172 | `vandals` | `Королівство вандалів і аланів 435 – 534 рр` | `Королівство вандалів і аланів 435 – 534 рр.` | Missing period after `рр` |
| 175 | `100_years_war` | `Столітня війна 1337-1453 рр` | `Столітня війна 1337–1453 рр.` | Missing period after `рр` |
| 180 | `timeline_created` | `Ця часова шкала створена 2023, найгарячіший рік в історії людства та останні 125 000 р.` | `Ця хронологія створена у 2023 році, найспекотнішому році в історії людства та за останні 125 000 років` | Ungrammatical nominative `найгарячіший рік` + abbreviated `р.` |
| 284 | `Adah` | `А́дa` | `А́да` | **Latin `a` (`\u0061`) homoglyph** at end → Cyrillic `а` (`\u0430`) |
| 403 | `Jeroboam2` | `Єровоам ІІ` | `Єровоам II` | Cyrillic `ІІ` (`\u0406\u0406`) → Latin Roman numeral `II` (matching L85–98) |
| 502 | `covid19` | `COVID 19` | `COVID-19` | Missing hyphen |
| 507 | `ming-dynasty_c` | `Династія Мін в Імператорському Китаї` | `Династія Мін в імператорському Китаї` | Unnecessary capitalization `Імператорському` |
| 516 | `western-zhou_c` | `Західний Чжоу` | `Західна Чжоу` | Feminine gender agreeing with `династія` (matching L511 `Західна Ся`) |
| 517 | `eastern-zhou_c` | `Східний Чжоу` | `Східна Чжоу` | Same as L516 |
| 518 | `western-han_c` | `Західний Хань` | `Західна Хань` | Same as L516 |
| 519 | `eastern-han_c` | `Східний Хань` | `Східна Хань` | Same as L516 |
| 522 | `northern-dynasties_c` | `Північні династій` | `Північні династії` | Wrong case ending `династій` (gen. pl.) → `династії` |
| 523 | `southern-dynasties_c` | `Південні династій` | `Південні династії` | Wrong case ending `династій` (gen. pl.) → `династії` |
| 528 | `inca_empire_c` | `Імперія Інка` | `Імперія інків` | Standard Ukrainian `Імперія інків` |
| 529 | `gupta_empire_c` | `Імперія Гупта` | `Імперія Гуптів` | Standard Ukrainian `Імперія Гуптів` |
| 531 | `Abbasid_c` | `Аббасідний халіфат` | `Аббасидський халіфат` | Malformed adjective `Аббасідний` → `Аббасидський` |
| 532 | `Mamluk_c` | `Мамлюк султанат` | `Мамлюцький султанат` | Uninflected noun modifier → `Мамлюцький султанат` |
| 534 | `wulfila` | `Вульфіла Біблія` | `Біблія Вульфіли` | English word order → genitive `Біблія Вульфіли` |
| 538 | `seljuk_empire_c` | `імперія сельджуків` | `Імперія Сельджуків` *(or `Сельджуцька імперія`)* | Lowercase start |

---

## Questions Before Applying Changes

1. **UK-1:** Apply all unambiguous factual, translation, footnote, genealogy, and grammar fixes in Sections 1–3 and 5 (including `Барак, Девора, Яїл`, `Басма́т` on `Basemath` L278, `Тан` on L128, `Потоп` on L12, `Написано сувої Мертвого моря` on L63, `Південна/Північна Сун`, `Лангобардське королівство`, active/passive voice fixes, untranslated cuneiform/English strings, L349–L369 footnotes, L284 Latin `a` homoglyph, and L513 `Галілео Галілей`)?
2. **UK-2:** Standardize all inconsistent/English era markers (`C.E.`, `CE`, `B.C.E.`, `AD`, `р. Н. Е.`, `р.е.`, `Cн.е.`, `До н.е.`, `до н.е.`, `н.е.`) to JW Ukrainian NWT **`до н. е.`** / **`н. е.`** (with `р.` / `рр.` in prose sentences where natural, or compact **`до н. е.`** / **`н. е.`** everywhere matching Daniel 2 Appendix B on `jw.org/uk`), and should the narrow no-break space `U+202F` in `до н.\u202fе.` / `н.\u202fе.` (currently on `checked=True` L5–L6 and 35 other rows) be kept or normalized to a regular ASCII space?
3. **UK-3:** Standardize all circa markers (`c.`, `c`, `C.`, `С.`, `в.`) to **`бл.`**, verse markers `(V5)`–`(V31A)` to **`(в. 5)`**–**`(в. 31а)`**, Watchtower `(W20 травня)` to **`(w20.05)`** (or `(w20 травня)`), and `QfR 26/2, 25/11` to **`«Запитання читачів» 26/2, 25/11`** (or keep `QfR`); and should we preserve the official `jw.org/uk` NWT stress-mark encoding `\u0131\u0301` (`ı́` in 11 names: `Мı́лка`, `Рахı́ль`, `Бı́лга`, `Зı́лпа`, `Манасı́я`, `Мı́зза`, `Мı́шма`, `Нафı́ш`, `Нı́мрод`, `Офı́р`, `Хавı́ла`)?
4. **UK-4:** Update `became_king` (L50, `checked=True`: `стає королем у віці` → **`стає царем у віці`**) and `Король Півночі`/`Король Півдня` (L87, L89, L91, L163, L164 → **`Цар Півночі` / `Цар Півдня`** or **`Північний цар` / `Південний цар`**), and align all Bible book names and doctrinal terms (`1 Царів`, `2 Царів`, `Повторення Закону`, `Ісуса Навина`, `1 Самуїла`, `1 Хронік`, `1 Фессалонікійців`, `Даниїла`, `Ісаї`, `Великий натовп`, `закінчення системи речей`, `утиску`) with official JW Ukrainian NWT (`jw.org/uk`)?
