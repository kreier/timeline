# Audit & Proposed Fixes for `db/dictionary_mn.csv` (Branch `6.12`)

## Applied Status (2026-12-08, branch `6.12`)

- **Updated active rows:** **180 / 539** active rows in `db/dictionary_mn.csv` (`L445 daniel2_1` and `L511 western-xia_c` already matched the confirmed forms and remained unchanged; all 33 `deprecated` rows, header row, `L2 version`=`'6.12'`, `L505 p52`=`'Папирус P52'`, and all non-`text` columns were preserved byte-for-byte).
- **Confirmed conventions applied:**
  - **MN-1:** Applied all Sections 1–5 fixes (replaced hallucinated names `Б.Энх-Эрдэнэ`/`Ц.Элбэгдорж:` with `МЭӨ`/`МЭ`, restored Deborah & Jael on `L208 Barak`, restored dropped clauses/references, fixed `L506 qing-dynasty_c` to `Чин улс`, fixed GT blunders/homonyms, translated English/Latin/Vietnamese rows & tokens, replaced Latin `o` in `L112 Josephus`, fixed Canaanite `-ite` demonyms & footnotes including `jw.org/mn` `Хивичүүд`, aligned JW NWT book/proper names, preserved intentional SOV `L19`/`L50`).
  - **MN-2:** Standardized all era markers to JW Mongolian NWT **`МЭӨ` / `МЭ`** (with `L462 70CE` aligned to `МЭ 70 он`), and standardized all 29 circa markers to **`орч.`**.
  - **MN-3:** Preserved **ASCII digits (`0–9`)** across all active rows, replaced spatial `L11 to` (`руу`) with **`–`**, and standardized `L17 years` & `L18 years_age` to **`жил`**.
  - **MN-4:** Normalized Daniel 11 verse markers to **`(N-р з.)`** / **`(30б-р з.)`** / **`(31а-р з.)`**, localized `L95` `(w20 May)` to **`(хц20 5-р сар)`**, and localized `L135` `QfR` to **`УА`**.
- **Verification:** Passed (573 lines, 15 columns per row, LF `\n` line endings, 3/3 cuneiform parity on `gilgamesh`/`ur3`/`hammurabi`, `Barak` includes `Дебора` & `Иаел`, zero unintended blank active rows, zero ZWSP/BOM/NFD characters, ASCII digits only).

## Summary of Findings

Out of 539 active translatable rows in [dictionary_mn.csv](../dictionary_mn.csv) (572 data rows total; 33 `deprecated`), **0 / 539** are marked `checked=True`. Across the active rows, **182 active rows** contain critical Google Translate hallucinations, dropped clauses/names/references, wrong dynasty/era markers, untranslated English/Latin/Vietnamese strings, a Latin-in-Cyrillic homoglyph (`Иoсеф` on L112), broken circa/verse markers, and JW Mongolian NWT inconsistencies.

> **Preserved intentional SOV layout & verified NWT usage:**
> - `became_king` (L50 `' '`) + `age_kings` (L19 `насандаа хаан болсон`) is an intentional SOV split used by `python/6000.py:516` (`25 насандаа хаан болсон`) and is preserved untouched.
> - Sumerian cuneiform signs in `gilgamesh` (L117), `ur3` (L151), and `hammurabi` (L152) match `english` byte-for-byte.
> - Zero invisible Unicode characters (`\u200b`, `\ufeff`, `\u200c`, `\u200d`) and zero NFD-decomposed characters were found.
> - Online verification on `jw.org/mn` confirmed authentic JW Mongolian spellings such as **`Корнел`** (L59, *not* `Корнели`), **`МЭӨ` / `МЭ`** (era markers), **`1 Хаад` / `2 Хаад`**, **`1 Шастир`**, **`Илчлэлт`**, **`Египетээс гарсан нь`**, **`Шүүгчид`**, **`Бурхны Хаант төр`**, and **`Меде-Перс`**.

| Issue Category | Affected Active Rows | Examples |
|---|---:|---|
| **1. Critical factual, copy-paste, dropped-content & cuneiform bugs** | 13 | `BCE` (L5: **`Б.Энх-Эрдэнэ`**) & `CE` (L6: **`Ц.Элбэгдорж:`** — hallucinated Mongolian personal names!); `Barak` (L208: **dropped Дебора & Иаел**); `confucius` (L78: **dropped Конфуций/Күнз**); `king_north` (L86: **dropped Антиох**, leaving `Сири iii`); `event_1914` (L49: dropped `(Лук 21:24)` & `МЭ`); `jehovahs_witnesses` (L66: dropped `(Исаиа 43:10, 12)`); `new_world_translation1`/`2` (L68–L69: dropped second clauses); `affliction`/`affliction1` (L83: **`инфляц`** "inflation" + dropped `МЭӨ`; L101: nonsense **`тирл`**); `qing-dynasty_c` (L506: **`Цинь улс`** = Qin instead of Qing `Чин улс`); `gilgamesh` (L117: typo **`Гигамеш`**) |
| **2. Severe Google Translate blunders** | 36 | `king_south1`/`king_south3` (L89, L91: **`Өмнөговь аймгийн хаан`** "King of Ömnögovi Province"!); `southern-song_c`/`northern-song_c` (L509–L510: **`Уртын дуу`** "Long song" / **`Умардын дуу`** "Northern music"); `Uzziah` (L389: **`Азарга`** "stallion"); `Tola` (L210: **`Толбо`** "spot/stain"); `Basemath` (L278: **`Баз·математик`**); `Esau` (L260: **`Есүй/`**); `Peleg` (L195: **`Пэлжээ`**); `Ham` (L315: **`Хэм`**); `Shammah` (L282: **`Шамбара`**); `Angloamerica_c`/`daniel2_11` (L444, L455: **`Ангилал:Америк`** / **`Ангилал:Дэлхийн эзэнт гүрэн`**); `to` (L11: spatial **`руу`**); `years`/`years_age` (L17–L18: **`он жилүүд`**); `lachish_letters`/`reliefs` (L114–L115: "alphabet letters" / "discounts"); `daniel2_4`/`daniel2_8` (L448, L452) |
| **3. Untranslated English/Latin/Vietnamese, footnotes & proper names** | 36 | Untranslated rows: `millennium` (L140), `maya_classic_c` (L146), `Amon` (L413); untranslated tokens: `Cairo AD` (L73), `Gen` (L82), `Xerxes`/`БС` (L85), `Ptolemy` (L108), `Sîn-lēqi-unninni` (L118), `Qin` (L122), `QfR` (L135), `Codex Argenteus` (L166), `Trịnh` (L537); Latin homoglyph `o` in `Иoсеф` (L112); raw English `-ite` demonyms (L319–L327, L356); inconsistent footnote book names (L354–L355) & `Solomon` (`Соломо` L220) |
| **4. Era / circa / verse markers & JW NWT consistency** | 68 | Mixed/missing era markers (`CE`, `Мэ`, `БС`, or omitted) across 22 rows; 7 broken circa variants (`с.`, `с.з`, `х.`, `в.`, `c.`, `c`, dropped) across 28 rows; mixed verse markers `(v5)`/`(в11, 12)`/`(v29)`/`(w20 May)`; non-NWT book/proper names (`Хаадын дээд`, `Даниэль`/`Даниэл`, `Жейкоб`, `Жошуа`, `Лэе`, `Рэйчел`, `Элижа`, `Жоэл`, `Жотам`, `Шаллюм`, `Хабакук`, `Бабилон`, `Медо-Перс`, `Бурхны Хаанчлал`) |
| **5. Grammar, capitalization, typography & script cleanup** | 29 | ASCII quotes `"..."` (L58, L70, L106, L135, L153); dash spacing (`1593- 1473`, `607 –537`, `14 - нд`); lowercase starts (`цөллөг` L28, `сүүлийн өдрүүд` L97, `Зху` L94); `Сонгодогоос` (L147), `зөвлөлгөөн` (L503), `Васпасиан` (L501); missing passive/genitive/accusative suffixes (L47, L54, L55, L56, L62, L64, L71, L72, L98) |

---

## 1. Critical Factual, Copy-Paste, Dropped-Content & Cuneiform Bugs

| Line | Key | English | Current `text` | Proposed Fix | Issue |
|---:|---|---|---|---|---|
| 5 | `BCE` | B.C.E. | `Б.Энх-Эрдэнэ` | `МЭӨ` | **Hallucinated Mongolian personal name (`B. Enkh-Erdene`)** for `B.C.E.`; JW Mongolian (`jw.org/mn`) uses **`МЭӨ`** |
| 6 | `CE` | C.E. | `Ц.Элбэгдорж:` | `МЭ` | **Hallucinated former Mongolian President's name (`Ts. Elbegdorj:`)** for `C.E.`; JW Mongolian (`jw.org/mn`) uses **`МЭ`** |
| 49 | `event_1914` | End of the time of the nations (Luke 21:24), God’s Kingdom starts to rule in heaven 1914 C.E. | `Үндэстнүүдийн цаг дуусахад Бурхны Хаанчлал 1914 онд тэнгэрт захирч эхэлсэн. ` | `Үндэстнүүдийн цаг дуусаж (Лук 21:24), Бурхны Хаант төр МЭ 1914 онд тэнгэрт захирч эхэлсэн` | **Dropped `(Лук 21:24)`** + **dropped `МЭ`** + trailing space; JW NWT uses `Бурхны Хаант төр` |
| 66 | `jehovahs_witnesses` | The Bible Students adopt a new name – Jehovah’s Witnesses (Isaiah 43:10, 12) in Columbus, Ohio, 1931 | `Библи Судлаачид шинэ нэр авсан нь Еховагийн Гэрчүүд юм. Охайо мужийн Колумбус хотод 1931` | `Библи Судлаачид 1931 онд Охайо мужийн Колумбус хотод Еховагийн Гэрчүүд гэдэг шинэ нэр авчээ (Исаиа 43:10, 12)` | **Dropped `(Исаиа 43:10, 12)`** Bible reference |
| 68 | `new_world_translation1` | “New World Translation of the Holy Scriptures” released in Manchester, England on June 18, 1960, reintroduces the name Jehovah in many parts of the Bible | `«Ариун Судрын шинэ ертөнцийн орчуулга» 1960 оны 6-р сарын 18-нд Английн Манчестер хотноо гарсан` | `«Ариун Судрын шинэ ертөнцийн орчуулга» 1960 оны 6-р сарын 18-нд Английн Манчестер хотноо гарч, Библийн олон хэсэгт Ехова нэрийг дахин сэргээсэн` | **Dropped entire second clause** (*"reintroduces the name Jehovah in many parts of the Bible"*) |
| 69 | `new_world_translation2` | Revised “New World Translation of the Holy Scriptures” released at annual meeting 2013, optimized to be used digitally and online | `2013 оны жил тутмын уулзалтаас гаргасан «Ариун Судрын шинэ ертөнцийн орчуулга» шинэчлэгдсэн` | `Дижитал болон цахимаар ашиглахад зориулан сайжруулсан «Ариун Судрын шинэ ертөнцийн орчуулга»-ын шинэчилсэн хувилбар 2013 оны жил тутмын уулзалт дээр гарсан` | **Dropped second clause** (*"optimized to be used digitally and online"*) |
| 78 | `confucius` | Confucius c. 551–c. 479 B.C.E. | `МЭӨ 551-с.479` | `Күнз орч. МЭӨ 551–479` | **Dropped `Күнз` (`Confucius`)** completely + broken `с.` |
| 83 | `affliction` | 400-year affliction (Acts 7:6) – Ishmael 1913 B.C.E. | `400 жилийн инфляц (Үйлс 7:6) – Ишмэил 1913 он` | `400 жилийн зовлон (Үйлс 7:6) – Ишмаел МЭӨ 1913` | **`инфляц` = "inflation"** instead of `зовлон` ("affliction") + **dropped `МЭӨ`** + `Ишмэил` → `Ишмаел` |
| 86 | `king_north` | Seleucus I Nicator (v5) Syria to Antiochus III (v10) and Seleucus IV (v18, 19) down to Octavian (v20) and Tiberius (v21-24) | `Селевк I Никатор (v5) Сири iii (v10) болон Селевк IV (v18, 19) хүртэл Октавиан (v20) болон Тибери (v21-24) хүртэл` | `Сирийн Селевк I Никатор (5-р з.), Антиох III (10-р з.), Селевк IV (18, 19-р з.), улмаар Октавиан (20-р з.) ба Тиберий (21–24-р з.)` | **Dropped `Антиох`** leaving bare `Сири iii (v10)`, raw `(v5)`/`(v10)`/`(v18, 19)`/`(v20)`/`(v21-24)`, duplicated `хүртэл` |
| 101 | `affliction1` | 400-year affliction | `400 жилийн тирл` | `400 жилийн зовлон` | Corrupted nonsense token **`тирл`** |
| 117 | `gilgamesh` | Gilgamesh and Aga 𒇽𒆥𒄄𒀀𒀝𒂵 | `Гигамеш, Ага 𒇽𒆥𒄄𒀀𒀝𒂵` | `Гильгамеш ба Ага 𒇽𒆥𒄄𒀀𒀝𒂵` | Cuneiform signs match byte-for-byte, but hero's name misspelled **`Гигамеш`** (missing `-л-` → **`Гильгамеш`**) |
| 208 | `Barak` | Barak, Deborah, Jael | `Барак` | `Барак, Дебора, Иаел` | **Dropped Deborah and Jael** (JW Mongolian `jw.org/mn` uses `Барак`, `Дебора`, `Иаел`) |
| 506 | `qing-dynasty_c` | Qing dynasty | `Цинь улс` | `Чин улс` | **Wrong dynasty:** `Цинь улс` is the Qin dynasty (221–207 BCE), not the Qing dynasty (`Чин улс`, 1636–1912) |

---

## 2. Severe Google Translate Blunders

| Line | Key | English | Current `text` | Proposed Fix | Issue |
|---:|---|---|---|---|---|
| 3 | `pdf_title` | 6,000 Years of Human History — A Timeline | `6000 жилийн хүн төрөлхтний түүхийг төсөөлсөн нь` | `Хүн төрөлхтний 6,000 жилийн түүх — Он цагийн хэлхээс` | Outdated phrasing (*"Visualizing/Imagining 6,000 years..."*) |
| 4 | `pdf_subject` | Timeline of human history from 4000 B.C.E. to present | `Хүн төрөлхтний цагийн хуваарь` | `МЭӨ 4000 оноос өнөөг хүртэлх хүн төрөлхтний түүхийн он цагийн хэлхээс` | Truncated (dropped *"history from 4000 B.C.E. to present"*) |
| 11 | `to` | to | `руу` | `–` *(or `хүртэл` — see MN-3)* | Spatial postposition `"toward [a place]"` breaks all `born to died` ranges (`4026 руу 3096 МЭӨ`) |
| 17 | `years` | years | `он жилүүд` | `жил` | Plural `"eras/years"` is ungrammatical after numerals in Mongolian |
| 18 | `years_age` | years | `он жилүүд` | `жил` | Same; breaks lifespan & parent-age strings (`930 он жилүүд`, `130 он жилүүд`) |
| 22 | `timespan_judges2` | Time of the judges | `Шүүгчдийн цаг` | `Шүүгчдийн үе` | Literal clock `"цаг"` instead of historical era **`үе`** |
| 24 | `69weeks2` | 69 weeks to the Messiah – Daniel 9:25 | `Мессиаг 69 долоо хоног – Даниел 9:25` | `Мессиа хүртэлх 69 долоо хоног – Даниел 9:25` | Accusative `Мессиаг` missing `хүртэл` ("until") |
| 43 | `event_division_kingdom` | Division of Israel 997 B.C.E. | `Израйлийн хэсэг 997 МЭӨ` | `МЭӨ 997 онд Израиль хуваагдсан нь` | `"A part/piece of Israel"` instead of division of the kingdom + `Израйл` spelling |
| 44 | `event_destruction_samaria` | Destruction of Samaria 740 B.C.E. by Assyria | `МЭӨ 740 оны Ассирийн Самарийн сүйрэл` | `МЭӨ 740 онд Ассири Самарийг устгасан нь` | Ambiguous double-genitive (*"Assyria's Samaria's destruction"*) |
| 45 | `event_destruction_jerusalem1` | Destruction of Jerusalem 607 B.C.E. by Babylon, 390 years after the division of the kingdom (Ezekiel 4:5) | `МЭӨ 607 оны Иерусалимыг Вавилоны мөхөл, хаант улс хуваагдсанаас хойш 390 жилийн дараа (Езекиел 4:5)` | `МЭӨ 607 онд Вавилон Иерусалимыг устгасан нь (хаант улс хуваагдсанаас хойш 390 жилийн дараа, Езекиел 4:5)` | Garbled `Иерусалимыг Вавилоны мөхөл` (accusative + `"Babylon's downfall"`) |
| 53 | `erasmus` | Greek text of Christian Greek Scriptures published by Desiderius Erasmus of Rotterdam 1516 | `Роттердамын Дэзидриус Эрасмусын хэвлүүлсэн Грек Грек Судрын грек бичвэр 1516` | `Роттердамын Дезидериус Эразмусын 1516 онд хэвлүүлсэн Христиан Грек Судрын грек эх бичвэр` | **Duplicated `Грек Грек`**, dropped `Христиан` ("Christian"), typo `Дэзидриус` |
| 58 | `ransom` | Middle of week “sacrifice to cease” Daniel 9:27 | `Долоо хоногийн дундуур "зогсоох золиослол" Даниел 9:27` | `Долоо хоногийн дундуур «тахил өргөх нь зогсоно» (Даниел 9:27)` | Reads `"a sacrifice that stops [something]"` + ASCII quotes |
| 67 | `gilead_school` | Watchtower Bible School of Gilead begins on Monday, February 1, 1943 | `«Гилеад» сургуулийн Библийн сургууль 1943 оны 2-р сарын 1-ний даваа гаригт эхэлсэн` | `Харуулын цамхгийн «Гилеад» Библийн сургууль 1943 оны 2-р сарын 1-ний даваа гарагт эхэлсэн` | Duplicated **`сургуулийн Библийн сургууль`**, dropped `Watchtower`, `гариг` → `гараг` |
| 79 | `hijrah` | Hijrah – Journey from Mecca to Medina, July 16, 622 | `Хижра - Медина руу аялсан Мекка 16 Долоодугаар сарын 622` | `Хижра – 622 оны 7-р сарын 16-нд Меккагаас Медина руу нүүсэн нь` | Inverted word order (*"Mecca that traveled to Medina"*) |
| 88 | `king_south` | Ptolemy I, II, III, IV (v11, 12), V (v15, 16) to the Battle of Actium 31 B.C.E. | `Птолемей I, II, III, IV (в11, 12), В (в15, 16) тулаанд МЭӨ 31 оны Актиумын тулалдаан.` | `Птолемей I, II, III, IV (11, 12-р з.), V (15, 16-р з.) нар МЭӨ 31 оны Акциумын тулалдаан хүртэл` | **Roman numeral `V` turned into Cyrillic `В`**, garbled `тулаанд ... тулалдаан`, `(в11, 12)` |
| 89 | `king_south1` | King of the South | `Өмнөговь аймгийн хаан` | `Өмнөдийн хаан` *(or `Өмнө зүгийн хаан`)* | **Hallucinated `"King of Ömnögovi Province"`** (South Gobi province of Mongolia)! |
| 90 | `king_south2` | British Empire 1870, Anglo-American World Power since 1914 | `Их Британийн эзэнт гүрэн 1870, Англи-Америкийн эзэнт гүрэн 1914 оноос хойш` | `Британийн эзэнт гүрэн 1870, Англи-Америкийн дэлхийн гүрэн 1914 оноос хойш` | `World Power` translated as `эзэнт гүрэн` ("Empire") instead of `дэлхийн гүрэн` |
| 91 | `king_south3` | King of the South | `Өмнөговь аймгийн хаан` | `Өмнөдийн хаан` *(or `Өмнө зүгийн хаан`)* | Same **`Өмнөговь аймгийн хаан`** hallucination as L89 |
| 114 | `lachish_letters` | Lachish letters c. 590 B.C.E. | `Лаашийн үсэг с. МЭӨ 590` | `Лахишийн захидлууд орч. МЭӨ 590` | `"Letters"` mistranslated as **`үсэг`** ("alphabet characters") instead of `захидлууд` ("correspondence") |
| 115 | `lachish_reliefs` | Lachish reliefs c. 681 B.C.E. | `Лакишийн хөнгөлөлтүүд c. МЭӨ 681` | `Лахишийн товоймол сийлбэрүүд орч. МЭӨ 681` | `"Reliefs"` mistranslated as **`хөнгөлөлтүүд`** ("discounts / relief aid") |
| 132 | `Angloamerica2` | The Anglo-American World Power is symbolized by the feet of iron mixed with clay in the prophecy in Daniel 2:33, 41-43 | `Англи-Америкийг Даниел 2:33, 41–43-т байдаг зөгнөлд шавартай хольсон төмөр хөлөөр бэлэгддэг` | `Англи-Америкийн дэлхийн гүрнийг Даниел 2:33, 41–43-ын зөгнөлд шавартай холилдсон төмөр хөлөөр бэлгэддэг` | Dropped `World Power`, spelling typo `бэлэгддэг` → **`бэлгэддэг`** |
| 141 | `great_crowd` | A great crowd survives Armageddon (Revelation 7:9, 14; Psalm 37:9-11) | `Армагеддоныг маш олон хүн амьд үлджээ (Илчлэлт 7:9, 14; Дуулал 37:9-11)` | `Үй олон хүн Армагеддоноос эсэн мэнд гарна (Илчлэлт 7:9, 14; Дуулал 37:9-11)` | Past tense `үлджээ` ("already survived") for future event + wrong case `Армагеддоныг` + JW NWT `үй олон хүн` |
| 195 | `Peleg` | Peleg | `Пэлжээ` | `Пелег` | Hallucinated Mongolian personal name **`Пэлжээ`** (`Peljee`) instead of JW NWT **`Пелег`** |
| 210 | `Tola` | Tola | `Толбо` | `Тола` | Mistranslated as **`Толбо`** ("spot/stain") instead of judge **`Тола`** (`jw.org/mn`) |
| 260 | `Esau` | Esau/ | `Есүй/` | `Есав/` | Hallucinated Mongolian Empress **`Есүй`** (`Yesüi`) instead of JW NWT **`Есав`** |
| 278 | `Basemath` | Basemath | `Баз·математик` | `Басемат` | Split into `Base` + `math` (**`Баз·математик`**) instead of JW NWT **`Басемат`** |
| 282 | `Shammah` | Shammah | `Шамбара` | `Шамма` | Garbled (`Shambhala`/hemorrhoids) instead of JW NWT **`Шамма`** |
| 315 | `Ham` | Ham | `Хэм` | `Хам` | Mistranslated as **`Хэм`** ("measure" / English ham) instead of JW NWT **`Хам`** |
| 389 | `Uzziah` | Uzziah (Azariah) | `Уззиа (Азарга)` | `Уззиа (Азариа)` | **`Азарга` = "stallion"** in Mongolian! JW NWT (`jw.org/mn`) uses **`Азариа`** |
| 444 | `Angloamerica_c` | Anglo-America | `Ангилал:Америк` | `Англи-Америк` | Hallucinated Wikipedia prefix **`Ангилал:Америк`** (`Category:America`) |
| 448 | `daniel2_4` | Cyrus decrees return | `Сайрусын зарлиг эргэн ирлээ` | `Кир буцаж очих зарлиг гаргасан` | `"Cyrus's decree came back"` + English `Сайрус` instead of **`Кир`** |
| 449 | `daniel2_5` | of Jews to Jerusalem | `иудейчуудаас Иерусалим хүртэл` | `иудейчүүдийг Иерусалим руу` | Ablative `-аас` reads `"from the Jews to Jerusalem"` instead of `"of the Jews to Jerusalem"` |
| 452 | `daniel2_8` | Rules over Israel | `Израилийн талаарх дүрэм` | `Израилийг захирна` | Noun `"regulation about Israel"` instead of verb `"rules over Israel"` |
| 455 | `daniel2_11` | Anglo-American World Power | `Ангилал:Дэлхийн эзэнт гүрэн` | `Англи-Америкийн дэлхийн гүрэн` | Hallucinated **`Ангилал:`** (`Category:`), dropped `Anglo-American` |
| 509 | `southern-song_c` | Southern Song | `Уртын дуу` | `Өмнөд Сүн` | Mistranslated Song dynasty as Mongolian folk song **`Уртын дуу`** ("Long song")! |
| 510 | `northern-song_c` | Northern Song | `Умардын дуу` | `Умард Сүн` | Mistranslated Song dynasty as **`Умардын дуу`** ("Northern music")! |

---

## 3. Untranslated English/Latin/Vietnamese, Footnotes (`*_fn`) & Foreign Proper Names

### A. Untranslated Rows, Tokens, Homoglyphs & Historical Names

| Line | Key | English | Current `text` | Proposed Fix | Issue |
|---:|---|---|---|---|---|
| 73 | `leningrad_codex` | Leningrad Codex written in Cairo 1008 C.E. | `Cairo AD 1008-д бичсэн Ленинградын кодекс` | `МЭ 1008 онд Каир хотод бичигдсэн Ленинградын кодекс` | Untranslated **`Cairo AD`**, active `бичсэн` |
| 76 | `buddha2` | Buddha alternatively c. 480-400 B.C.E. | `Будда альтернатив c. МЭӨ 480-400` | `Будда (өөр хувилбараар орч. МЭӨ 480–400)` | Anglicism `альтернатив` + Latin `c.` |
| 82 | `joseph_sold` | Joseph sold as a slave at the age of 17 – Gen 37:2 | `Иосеф 17 настайдаа боол болон худалдагдсан – Gen 37:2` | `Иосеф 17 настайдаа боол болон худалдагдсан – Эхлэл 37:2` | Untranslated **`Gen`** |
| 85 | `persia` | Cyrus the Great, Cambyses II, Darius I 490 B.C.E., Xerxes I 480 B.C.E. (husband of Esther, Daniel 11:2) | `Агуу Их Кирус, Камбис II, Дариус I 490 БС, Xerxes I 480 МЭӨ (Естерийн нөхөр, Даниел 11:2)` | `Их Кир, Камбис II, Дариус I МЭӨ 490, Ксеркс I МЭӨ 480 (Естерийн нөхөр, Даниел 11:2)` | Untranslated **`Xerxes`** + phonetic **`БС`** for `BC` + `Кирус` → `Кир` |
| 108 | `Ptolemy` | Ptolemy c. 100 – c. 170 C.E. | `Ptolemy c 100 – с. 170.` | `Птолемей орч. МЭ 100 – орч. 170` | Untranslated **`Ptolemy`**, bare `c`, Cyrillic `с.`, missing `МЭ` |
| 112 | `Josephus` | Josephus c. 37 – c. 100 C.E. | `Иoсеф с. 37 – с. 100.` | `Иосеф Флавий орч. МЭ 37 – орч. 100` | **Latin homoglyph `o` (U+006F) inside `Иoсеф`**, broken `с.`, missing `МЭ` |
| 118 | `epic_gilgamesh` | Epic of Gilgamesh (Sîn-lēqi-unninni) | `Гилгамын эпик (Sîn-lēqi-unninni)` | `Гильгамешийн туульс (Син-леки-уннинни)` | Untranslated Latin **`(Sîn-lēqi-unninni)`** + mangled `Гилгамын эпик` |
| 122 | `qin-dynasty` | Qin 221-207 B.C.E. | `Qin 221-207 МЭӨ` | `Цинь МЭӨ 221–207` | Untranslated **`Qin`** + `МЭӨ` placement |
| 135 | `peace_security` | “Peace and security!” (1 Thessalonians 5:3, this is one possibility, QfR 26/2, 25/11) | `"Энх тайван, аюулгүй байдал!" (1 Тесалоник 5:3, энэ бол нэг боломж, QfR 26/2, 25/11)` | `«Энх тайван, аюулгүй байдал!» (1 Тесалоник 5:3, энэ бол нэг боломжит тайлбар, УА 26/2, 25/11)` | Untranslated **`QfR`** (*Уншигчдын асуулт* — see MN-4) + ASCII quotes |
| 140 | `millennium` | God’s Kingdom begins its 1000-year reign (Revelation 5:9, 10; 20:4, 6) | `God’s Kingdom begins its 1000-year reign (Revelation 5:9, 10; 20:4, 6)` | `Бурхны Хаант төр 1000 жилийн засаглалаа эхлүүлнэ (Илчлэлт 5:9, 10; 20:4, 6)` | **Completely untranslated English** |
| 146 | `maya_classic_c` | Maya civilization – Classic period | `Maya civilization – Classic period` | `Маяагийн соёл иргэншил – Сонгодог үе` | **Completely untranslated English** |
| 149 | `Dionysius_Exiguus` | Dionysius Exiguus, inventor of Anno Domini | `Дионисиус Эксигус, Анно Доминигийн зохион бүтээгч` | `Дионисий Эксигуус, Анно Домини тооллыг зохиогч` | `зохион бүтээгч` ("gadget inventor") → `зохиогч` |
| 166 | `argenteus` | Codex Argenteus c. 505 | `Codex Argenteus c. 505` | `Мөнгөн кодекс орч. 505` | Untranslated Latin **`Codex Argenteus`** + `c.` |
| 220 | `Solomon` | Solomon | `Соломо` | `Соломон` | Truncated name **`Соломо`** (dropped final `-н`) |
| 340 | `Hazarmaveth` | Hazarmaveth | `Хазармарет` | `Хазармавет` | Typo `р` for `в` (`Хазармарет` → `Хазармавет`) |
| 413 | `Amon` | Amon | `Amon` | `Амон` | **Completely untranslated English** |
| 504 | `oxyrhynchus` | Oxyrhynchus Papyri | `Оксирхинчус Папири` | `Оксиринхусын папирусууд` | Garbled transliteration of *Oxyrhynchus Papyri* |
| 507 | `ming-dynasty_c` | Ming dynasty in imperial China | `Мин улс Эзэн хааны Хятад дахь` | `Эзэнт гүрний үеийн Хятадын Мин улс` | English word-order calque |
| 512 | `Copernicus` | Nicolaus Copernicus | `Николаус Коперник` | `Николай Коперник` | Standard Mongolian historical spelling (`Николай Коперник`) |
| 515 | `shang-dynasty_c` | Shang dynasty | `Шанг династи` | `Шан улс` | Standard Mongolian historiography uses `Шан улс` (no `-г`, matching L516–519) |
| 523 | `southern-dynasties_c` | Southern dynasties | `Өмнөдийн династууд` | `Өмнөд хаант улсууд` | Match L522 `Хойд хаант улсууд` / standard `Өмнөд ба Умард улсууд` |
| 524 | `tang-dynasty2_c` | Tang dynasty | `Танг династи` | `Тан улс` | Standard Mongolian uses `Тан улс` (no `-г`) |
| 537 | `revival_le_dynasty_c` | Trịnh lords and Nguyễn lords | `Trịnh ноёд ба Нгуен ноёд` | `Чинь ноёд ба Нгуен ноёд` | Untranslated Vietnamese Latin **`Trịnh`** |

### B. Canaanite Nations / `-ite` Demonyms & Footnotes (L319–L327, L354–L356, L369)

Lines L319–L327 mechanically transliterate English `-ite` endings (`Жебусит`, `Аморит`, `Гиргашит`, `Хивит`, `Аркит`, `Синит`, `Арвадит`, `Земарит`, `Хаматит`), while the footnote block L349–L369 uses Mongolian demonyms (`-чууд`/`-үүд`, e.g., `Иебусчууд` L364, `Аморичууд` L368, `Хивитүүд` L369). Four footnotes also have book-name or demonym inconsistencies:

| Line | Key | Current `text` | Proposed Fix | Issue |
|---:|---|---|---|---|
| 319–327 | `Jebusite` … `Hamathite` | `Жебусит`, `Аморит`, `Гиргашит`, `Хивит`, `Аркит`, `Синит`, `Арвадит`, `Земарит`, `Хаматит` | `Иебусчууд` *(or `Иебусит`)*, `Аморичууд`, `Гиргашчууд`, `Хивитүүд`, `Аркичууд`, `Синичууд`, `Арвадчууд`, `Земарчууд`, `Хаматчууд` | Mechanical English `-ite` transliterations; `Жебусит` mismatches L364 `Иебусчууд` |
| 354 | `Casluh_fn` | `6) Филистчүүд: Шастирын дээд 1:12` | `6) Филистчүүд: 1 Шастир 1:12` | Inconsistent with L366 `1 Шастир 1:17` and `jw.org/mn` NWT (`1 Шастир`) |
| 355 | `Cush_fn` | `7) Этиоп [Кушит]: 2 Хаад 19:9` | `7) Этиопчууд [Кушчууд]: 2 Хаад 19:9` | Singular `Этиоп` + English `-ite` `Кушит` |
| 356 | `Edom_fn` | `8) Эдомитчууд: Тооллого 20:14-17` | `8) Эдомчууд: Тооллого 20:14-17` | Hybrid English `-ite` + Mongolian `-чууд` (`Эдомитчууд` → `Эдомчууд`, matching L357 `Моабчууд`, L358 `Аммончууд`) |
| 369 | `Hivite_fn` | `20) Хивитүүд [Гибеон]: Иошуа 9:3, 7` | `20) Хивчүүд [Гибеон]: Иошуа 9:3, 7` *(if aligning with JW NWT `Хив`)* | Check `Хивитүүд` vs `Хивчүүд` |

---

## 4. Era Markers, Circa/Verse Markers & JW Mongolian NWT Consistency

### A. Era Markers (`МЭӨ` / `МЭ`)
Verified on `jw.org/mn`, official JW Mongolian NWT uses **`МЭӨ`** (B.C.E.) and **`МЭ`** (C.E.). Aside from L5–L6 (`Б.Энх-Эрдэнэ` / `Ц.Элбэгдорж:`), L49, L73, L83, L85, L108, L112, and L122 already listed above, **19 additional rows** omit `МЭӨ`/`МЭ` or use English/mis-cased markers:
- **Missing `МЭӨ`:** L13 `moses2` (`1593- 1473 он` → `МЭӨ 1593–1473`), L21 `timespan_judges` (`1473-1117 он` → `МЭӨ 1473–1117`), L466 `eastern-zhou` (`770-256 МЭӨ` → `МЭӨ 770–256`).
- **Missing `МЭ`:** L35 `missionary1`, L37 `missionary2`, L38 `missionary3`, L40 `rome1`, L51 `vulgate`, L463 `1914CE` (`1914-1918 он.` → `МЭ 1914–1918`).
- **Mis-cased `Мэ`:** L39 `caesarea` (`Мэ 56–58 онд` → `орч. МЭ 56–58 онд`).
- **Untranslated English `CE`:** L41 `rome2` (`65 CE` → `орч. МЭ 65`), L57 `69weeks3` (`29 CE` → `МЭ 29`), L123 `western-han` (`МЭӨ 207 – 9 CE` → `МЭӨ 207 – МЭ 9`), L124 `three-kingdoms` (`220-280 CE` → `МЭ 220–280`), L125 `sixteen-kingdoms` (`304-439 CE` → `МЭ 304–439`), L468 `eastern-han` (`25-220 CE` → `МЭ 25–220`), L469 `northern-dynasties` (`368-581 CE` → `МЭ 368–581`), L470 `southern-dynasties` (`420-589 CE` → `МЭ 420–589`).
- **Inconsistent `он` suffix on bare year labels:** L462 `70CE` (`МЭ 70` vs L457–461 `МЭӨ 607 он`…`МЭӨ 63 он`).

### B. Circa (`c.`) & Verse (`(v5)`) Markers
Across the 29 active rows whose English source contains `c.`, `dictionary_mn.csv` uses **7 broken/inconsistent forms**:
- Cyrillic `с.` (L75, L77, L106, L109, L110, L111, L114, L116, plus L78, L108, L112 already listed)
- Garbled `с.з` (L37, L109, L110, L111)
- Meaningless `х.` (L35, L38, L51 `х. 405 х.`)
- Russian `в.` (L159, L171, L173)
- Untranslated Latin `c.` / `c` (L115, L120, L121, L148, L159, and L76, L108, L166)
- Completely dropped `c.` (L36, L39, L40, L41, L130)
- **Proposed:** Standardize all 29 circa markers to compact **`орч.`** (short for *орчим* / *ойролцоогоор*; see `MN-2`).

Verse markers in **L86, L88, L92** mix raw English `(v5)`, `(v10)`, `(v18, 19)`, `(v20)`, `(v21-24)`, `(v29)`, `(v30b)`, `(v31a)` and Cyrillic transliterations `(в11, 12)`, `(в15, 16)`, `(в28)`.
- **Proposed:** Standardize to Mongolian **`(5-р з.)`** / **`(11, 12-р з.)`** / **`(30б-р з.)`** (see `MN-2`).
- Watchtower citation **`(w20 May)`** (L95): left untranslated (`Орос улс 2017 оноос хойш (w20 May)` — see `MN-4`).

### C. JW Mongolian NWT Book & Biblical Proper Names (`jw.org/mn` Verified)
In addition to the major blunders in Sections 1–2, **27 active rows** have spelling mismatches against JW Mongolian (`jw.org/mn`):
- **Book names & titles:**
  - L23 `temple2`: `Хаадын дээд 6:1` → **`1 Хаад 6:1`** (matching `jw.org/mn` and L355 `2 Хаад 19:9`).
  - L29 `7times2`: `7 удаа` ("7 repetitions"!) → `7 үе`, `Мэссиагийн Хаанчлал` → **`Мессиагийн Хаант төр`**, add missing `хүртэл`.
  - L74 `john`: lowercase `«илчлэлт»` → **`«Илчлэлт»`**, `Патмд` → `Патмос аралд`.
  - L84 `Alexander`: `Даниэль 11:3` → **`Даниел 11:3`**; L432 `Daniel`: `Даниэл` → **`Даниел`** (matching all other 16 Daniel refs in the file).
- **Biblical proper names (verified on `jw.org/mn`):**
  - L14 `temple1`: `Нисан 1513-МЭӨ 1034 оны Зев хүртэл` → `МЭӨ 1513 оны Нисанаас МЭӨ 1034 оны Зив хүртэл` (`Зев` → **`Зив`**, add `МЭӨ` on 1513).
  - L182 `Seth`: `Сэт` → **`Сет`**.
  - L192 `Arpachshad`: `Арпачшад` → **`Арпаксад`**.
  - L202 `Jacob` & L237 `Jacob2`: `Жейкоб` / `Жейкоб/` → **`Иаков`** / **`Иаков/`** (matching L162 `Иаков`).
  - L228 `joshua2`: `Жошуа` → **`Иошуа`** (matching L350, L358, L364, L369).
  - L249 `Leah`: `Лэе` → **`Леа`**.
  - L250 `Rachel`: `Рэйчел` → **`Рахел`**.
  - L251 `Bilhah`: `Билхаг` → **`Билха`**; L252 `Zilpah`: `Зилпах` → **`Зилпа`**.
  - L257 `Issachar`: `Искахар` → **`Иссахар`**.
  - L259 `Dinah`: `Динах` → **`Дина`**.
  - L262 `Ishmael`: `Ишмэил` → **`Ишмаел`** (matching L367 `Ишмаелчууд`).
  - L265 `Benjamin`: `Бенжамин` → **`Бениамин`**.
  - L267 `Naphtali`: `Нафталий` → **`Нафтали`**.
  - L381 `Abijah`: `Абыжа (Абыжам)` → **`Абиа (Абиам)`**.
  - L404 `Elijah`: `Элижа` → **`Елиа`**.
  - L408 `Joel`: `Жоэл` → **`Иоел`**.
  - L409 `Jotham`: `Жотам` → **`Иотам`**.
  - L420 `Shallum`: `Шаллюм` → **`Шаллум`**.
  - L421 `Menahem`: `Менхем` → **`Менахем`**.
  - L431 `Habakkuk`: `Хабакук` → **`Хабаккук`**.
- **Daniel 2 & historical consistency:**
  - L440 `Babylon_c`: `Бабилон` → **`Вавилон`**, L447 `daniel2_3`: `Бабилоныг ялсан нь` → **`Вавилоныг эзэлсэн нь`** (matching L45, L134 `Вавилон`).
  - L441 `Medopersia_c`: `Медо-Перс` → **`Меде-Перс`** (matching `jw.org/mn`).
  - L445 `daniel2_1`: `Небухаднезар хаан` (already matches `jw.org/mn` `Небухаднезар`, though note word order `Хаан Небухаднезар` vs `Небухаднезар хаан` — Mongolian `Небухаднезар хаан` is idiomatic!).
  - L160 `xia-dynasty2_c`: `Хятад дахь Шиа гүрэн` vs L511 `Баруун Шя` (standardize Xia transliteration to **`Шя`** or **`Ся`**).

---

## 5. Grammar, Capitalization, Typography & Script Cleanup

| Line | Key | Current `text` | Proposed Fix | Issue |
|---:|---|---|---|---|
| 20 | `wilderness` | `МЭӨ 1513 – 1473 оны цөл дэх Израиль – 40 жил` | `Израиль цөлд МЭӨ 1513–1473 онд – 40 жил` | Awkward genitive `оны цөл` ("years' desert") |
| 27 | `exile` | `МЭӨ 607 –537 он – 70 жил (Иеремиа 25:11)` | `МЭӨ 607–537 он – 70 жил (Иеремиа 25:11)` | Asymmetric dash spacing `607 –537` |
| 28 | `exile2` | `цөллөг` | `Цөллөг` | Lowercase start |
| 42 | `event_exodus` | `МЭӨ 1513 оны нисан сарын 14 - нд Египетээс гарсан нь` | `МЭӨ 1513 оны Нисан сарын 14-нд Египетээс гарсан нь` | Stray spaces `14 - нд` + lowercase `нисан` |
| 47 | `event_jerusalem_rebuilt` | `Иерусалимын хэрэм МЭӨ 455 онд сэргээн босгов.` | `Иерусалимын хэрмийг МЭӨ 455 онд сэргээн босгов` | Missing accusative `-ийг` on transitive `босгов` |
| 54 | `luther` | `Лютер Библийн орчуулга 1522 оны 9-р сард` | `Лютерийн Библийн орчуулга 1522 оны 9-р сард` | Missing genitive `-ийн` |
| 55 | `tyndale` | `Тиндале 1536-ийн Англи Библийн орчуулга` | `1536 онд Тиндейлийн орчуулсан англи Библи` | `1536-ийн` ("of 1536") + word order |
| 56 | `king_james` | `Хаан Жеймс Библи 1611` | `Жеймс хааны Библи 1611` | English word-order calque (`King James` → `Жеймс хааны`) |
| 62 | `tischendorf` | `Тишендорф 1844 онд 4-р зуунаас Кодекс Синайтыг нээжээ` | `Тишендорф 1844 онд 4-р зууны Синайн кодексийг нээжээ` | Ablative `4-р зуунаас` ("from 4th c.") → genitive `4-р зууны` |
| 64 | `septuagint` | `Септуагинт LXX орчуулсан` | `Септуагинт LXX орчуулагдсан` | Active `орчуулсан` → passive `орчуулагдсан` |
| 70 | `cold_war` | `Геополитикийн нөхцөл байдал "Хүйтэн дайн" 1945-1991` | `«Хүйтэн дайн» гэгдэх геополитикийн нөхцөл байдал 1945–1991` | ASCII quotes `"..."` → `«...»` |
| 71 | `codex_sinaiticus` | `Кодекс Синайтик бичсэн` | `Синайн кодекс бичигдсэн` | Active `бичсэн` → passive `бичигдсэн` |
| 72 | `codex_vaticanus` | `Кодекс Ватикан бичсэн` | `Ватиканы кодекс бичигдсэн` | Active `бичсэн` → passive `бичигдсэн` |
| 94 | `king_north4` | `Зху 1945-1991 (Дани 11:32-39, 40б, 41)` | `ЗХУ 1945–1991 (Даниел 11:32-39, 40б, 41)` | Lowercase `Зху` → **`ЗХУ`**, truncated `Дани` → **`Даниел`** |
| 97 | `time_of_end2` | `сүүлийн өдрүүд` | `Эцсийн өдрүүд` | Lowercase start + match L96 `Эцсийн өдрүүд` |
| 98 | `suryavarman2` | `II Суряварман хаан Ангкор Ват 1113-1150` | `II Сурьяварман хаан 1113–1150 онд Ангкор Ватыг барьсан` | Dropped verb `барьсан` ("builds") |
| 128 | `tang-dynasty1_c` | `Танг` | `Тан` | Standard Mongolian spelling `Тан` (no `-г`) |
| 129 | `gonghe` | `Гонгэ Реженси 841-828 МЭӨ` | `Гүнхэгийн төр барилт МЭӨ 841–828` | Untranslated loanword `Реженси` + `МЭӨ` placement |
| 133 | `Manetho` | `Манэто Эгиптиака гэж бичдэг` | `Манефон «Эгиптиака»-г бичсэн` | `гэж бичдэг` ("says/writes that Aegyptiaca") |
| 147 | `maya_postclassic_c` | `Маяагийн соёл иргэншил - Сонгодогоос хойшхи үе` | `Маяагийн соёл иргэншил – Сонгодог үеийн дараах үе` | Spelling `Сонгодогоос` / `хойшхи` (standard `Сонгодгоос` / `хойших`) |
| 153 | `Al-Khwarizmi` | `аль-Хорезми "Аль-Жабр" (Алгебр) бичжээ.` | `аль-Хорезми «Аль-Жабр» (Алгебр) бүтээлийг бичжээ` | ASCII quotes `"..."` → `«...»`, trailing period |
| 163 | `king_south_light_c` | `Даниел 11-ээс өмнө зүгийн хаан` | `Даниел 11 дэх Өмнө зүгийн хаан` | `-ээс` ("from") → `дэх` ("in") |
| 164 | `king_north_light_c` | `Даниел 11-ээс хойд зүгийн хаан` | `Даниел 11 дэх Хойд зүгийн хаан` *(or `Умардын хаан`)* | `-ээс` ("from") → `дэх` ("in") |
| 264 | `Ephraim` | `Ефраим)` | `ба Ефраим)` | Dropped `ба` (`and`) |
| 456 | `daniel2_12` | `бий болдог.` | `бий болдог` | Stray trailing period on continuation fragment |
| 501 | `Vespasian` | `Васпасиан` | `Веспасиан` | Spelling typo (`Ва-` → **`Ве-`**) |
| 503 | `nicaea1` | `Никейн анхдугаар зөвлөлгөөн` | `Никейн анхдугаар зөвлөгөөн` | Spelling typo `зөвлөлгөөн` → **`зөвлөгөөн`** |
| 511 | `western-xia_c` | `Баруун Шя` | `Баруун Шя` *(or `Баруун Ся` — align with L160)* | Align Xia spelling across L160 & L511 |
| 522 | `northern-dynasties_c` | `Хойд хаант улсууд` | `Умард хаант улсууд` | Align with L523 `Өмнөд` (`Умард` / `Өмнөд`) |

---

## 6. Questions Before Applying Changes

1. **MN-1:** Apply all unambiguous fixes in Sections 1–3 & 5 (replacing `Б.Энх-Эрдэнэ`/`Ц.Элбэгдорж:` with `МЭӨ`/`МЭ` on L5–L6, restoring dropped `Дебора, Иаел` on L208, restoring dropped clauses/refs on L49/L66/L68/L69/L78/L86, fixing `Qing` vs `Qin` on L506, fixing `Өмнөговь аймгийн хаан`/`Уртын дуу`/`Умардын дуу`/`инфляц`/`тирл`/`Азарга`/`Толбо`/`Баз·математик`/`Пэлжээ`/`Есүй/`/`Хэм`/`Шамбара`/`Ангилал:*`, translating L140/L146/L413, replacing Latin `o` in L112 `Иoсеф`, and cleaning up grammar/typography)?
2. **MN-2:** For circa (`c.`) across 29 rows, standardize all 7 broken variants (`с.`, `с.з`, `х.`, `в.`, `c.`, `c`, dropped) to compact **`орч.`** (short for *орчим*), **`ойр.`**, or full **`ойролцоогоор`**? And for verse markers `(v5)`/`(в11, 12)`/`(v30b)` in L86, L88, L92, use **`(5-р з.)`** / **`(11, 12-р з.)`** / **`(30б-р з.)`**?
3. **MN-3:** For SOV lifespan/age templates, replace broken spatial `руу` (`to`, L11) with **`–`** (or `хүртэл`), standardize `он жилүүд` (`years`, L17; `years_age`, L18) to singular **`жил`**, and keep `became_king` (L50 `' '`) + `age_kings` (L19 `насандаа хаан болсон`) unchanged?
4. **MN-4:** Standardize all era markers to JW Mongolian **`МЭӨ` / `МЭ`**, align Bible books/names with `jw.org/mn` (`1 Хаад`, `1 Шастир`, `Даниел`, `Иаков`, `Иошуа`, `Есав`, `Пелег`, `Сет`, `Леа`, `Рахел`, `Ишмаел`, `Бурхны Хаант төр`, `Меде-Перс`, `Вавилон`), and should `(w20 May)` (L95) and `(QfR 26/2, 25/11)` (L135) be kept compact or localized (e.g., `(хц20 5-р сар)`, `(УА 26/2, 25/11)`)?
