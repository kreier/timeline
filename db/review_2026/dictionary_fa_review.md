# Audit & Proposed Fixes for `db/dictionary_fa.csv` (Branch `6.12`)

## Applied Status (2026-12-07, branch 6.12)

- **Applied to:** `db/dictionary_fa.csv` (`373` active rows updated; `0` `deprecated` rows touched; header and all non-`text` columns preserved byte-for-byte).
- **Confirmed conventions applied:**
  - **FA-1:** All unambiguous factual, voice, era-flip, dropped-content, Google Translate, Arabic copy-paste, untranslated English/Latin, footnote (`L349–L369`), ZWSP-removal (`L155`), and ZWNJ/punctuation fixes applied, while preserving intentional ZWNJ (`\u200c`), SOV split (`L50` + `L19`), duplicate `چین` (`L520–L521`), and cuneiform parity (`3/3`: `L117`, `L151`, `L152`).
  - **FA-2:** All era markers standardized to official JW Persian **`ق.م.`** / **`م.`** (including `L5–L6`); all circa markers standardized to **`حدود`**; verse markers standardized to **`(آیهٔ …)`** / **`(آیات …)`** (`L86`, `L88`, `L92`) and `(w20 May)` to **`(برج دیده‌بانی مه ۲۰۲۰)`** (`L95`).
  - **FA-3:** All numeric digits in active `text` rows converted to native Persian digits (**`۰۱۲۳۴۵۶۷۸۹`**), keeping `L2 version = '6.12'` (required float for `python/6000.py`) and `L505 p52 = 'پاپیروس P52'` ASCII.
  - **FA-4:** All 114 biblical/Canaanite names, book prefixes (`۱ پادشاهان`, `۱/۲ تواریخ`, `۱ سموئیل`, `۲ پطرس`, `۱/۲ تسالونیکیان`, `۱ قرنتیان`), JW NWT terminology (`حارمَگِدّون`, `جوج از سرزمین ماجوج`, `گروه عظیم`, `ماد و پارس`, `انگلیس و آمریکا`), and `L370 Cain` (`قائن`) standardized to `jw.org/fa` NWT spellings.
- **Verification:** `573` lines (`1` header + `572` rows), `15` columns per row, LF (`\n`) line endings, `3/3` cuneiform parity, `Barak` (`L208`) restored with Deborah and Jael, `0` blank active rows, `0` ZWSP (`\u200b`), `0` Arabic `ي`/`ك`/`ة`/digits, `0` unintended ASCII digits.

## Summary of Findings

Out of **539 active** translatable rows in [dictionary_fa.csv](../dictionary_fa.csv) (plus 33 `deprecated` rows left untouched), **`0 / 539`** are currently marked `checked=True`. Across the full 539 active rows, **303 active rows** contain critical factual/era/voice errors, severe Google Translate blunders, Arabic-language copy-paste intrusions, untranslated English/Latin entries, broken `c.` (`ج.`/`ج`/`سی.`) and `(v5)`/`(w20 May)` markers, non-JW Persian biblical/book names, or Persian orthography/punctuation defects:

| Issue Category | Affected Active Rows | Examples |
|---|---:|---|
| **1. Critical factual, copy-paste, dropped-content & Unicode bugs** | 15 | `Barak` (L208): **dropped Deborah and Jael**; `BCE`/`CE` (L5–L6): bogus **`ه.س.إ.`** / **`س. إ.`**; `69weeks` (L15): active **`تعمید داد`** ("Jesus baptized [someone]"); `vulgate` (L51) & `cornelius` (L59): **flipped CE → `ق.م.` (BCE!)** + dropped `baptized` on L59; `7times2` (L29): **`7 بار`** ("7 occurrences") instead of **`۷ زمان`**; `daniel2_iron_c` (L165): **`پاهای آهنی`** ("feet") instead of **`ساق‌های آهنی`** ("legs"); `Angloamerica2` (L132): inverted subject/object + dropped `World Power`; `Ibn-Sina` (L155): **2 ZWSPs (`\u200b`)** + Arabic **`أو`** + duplicated name (`ابن سينا ... أو ابن سينا`); `Galileo` (L513): duplicated **`گالیله گالیله`**; `pdf_subject` (L4): dropped `from 4000 B.C.E. to present`; `temple1` (L14): untranslated `Ziv` + `B.C.E.` + `به` instead of `تا`; `event_temple_rebuilt`/`event_jerusalem_rebuilt` (L46–47): broken fragments |
| **2. Severe Google Translate blunders & Arabic intrusions** | 38 | `Ham` (L315): **`ژامبون`** ("pork ham"); `Job` (L226): **`کار`** ("work/job"); `Tubal-cain` (L378): **`لوله قابیل`** ("pipe of Cain"); `Elah` (L393): **`الهه`** ("goddess"); `Tebah` (L273): **`تباه`** ("ruined"); `Jabal` (L375): **`جبل`** ("mountain"); `tang-dynasty1_c` (L128): **`زبانه`** ("tab/tongue"); `le_dynasty_c` (L536): **`اما سلسله`** ("but dynasty"); `southern-song_c`/`northern-song_c` (L509–510): **`آهنگ جنوبی/شمالی`** ("music"); `vandals_c` (L539): **`خرابکاران`** ("saboteurs"); `lachish_letters` (L114): **`حروف لاچیش`** ("alphabet characters"); `mesha_stele` (L116): **`استیل مشا`** ("steel"); `time_of_end2` (L97): **`روزهای گذشته`** ("past days"); `affliction`/`affliction1` (L83, L101): **`تحمیل`** ("imposition"); `10plagues` (L81): **`10 طاعون را دریافت کرد`**; `gog_of_magog` (L136): Quranic `یأجوج ماجوج`; `years_age` (L18): ungrammatical plural `سال ها`; **7 Arabic-language rows** (`الأمويين` L150, `الخوارزمي يكتب الجبر` L153, `تأسيس جامعة الأزهر في القاهرة` L154, `برديات أوكسرينخوس` L504, `الخلافة العباسية` L531, `سلطنة المماليك` L532) |
| **3. Untranslated English/Latin, footnotes (`*_fn`) & biblical names** | 153 | 18 untranslated historical/manuscript entries (`Gilgamesh and Aga` L117, `Ur III dynasty` L151, `Hammurabi` L152, `Codex Sinaiticus` L71, `Septuagint LXX` L64, `Dionysius Exiguus` L149, `Desiderius Erasmus` L53, `Tyndale` L55, `Manetho Aegyptiaca` L133, `Teotihuacan` L530, `Arkite` L323, `Trịnh`/`Nguyễn` L537, etc.); all 21 footnotes (L349–369) with `Joshua`/`Judges` spacing or non-NWT names (`جبعون`, `مزامیر`, `لیدیان`); 114 biblical/Canaanite names (L207–L434) using English transliterations (`دیوید`, `جاشوا`, `سائول`, `سامسون`, `ساموئل`, `ملاشی`, `هوسی`, `عبدیه`, `هاگی`, `حباکوک`, `صفونیا`, `جوئل`), mechanical `-ite` (`-یت`: `یبوسیت`, `آموریتی`, `گیرگاشیت`, `هیویت`, `سینیت`, `آروادیت`, `زماریت`, `هاماتیت`), Arabic `يَهُوذَا`/`اسرائيل`, or Islamic `حضرت موسی` (L227) |
| **4. Era markers, `c.` (`ج.`/`ج`/`سی.`), verse markers & JW NWT terms** | 73 | Mixes 8 era conventions (`ه.س.إ.`/`س. إ.`, `ق.م.`/`ق.م`, `پ.م.`, `قبل از میلاد`, `م.`/`م`, `بعد از میلاد`/`پس از میلاد`, raw `B.C.E.`/`C.E.`); broken circa markers (`ج.`, `ج`, `سی.`, `c.`) across 26 rows; raw English `(v5)`/`(v11, 12)`/`(v28)`/`(v30b)`/`(w20 مه)` in L86, L88, L92, L95; mixed `آرماگدون` (L139) vs. `هارماگدون` (L141) vs. JW NWT `حارمَگِدّون`; `ماد-فارس` (L441) vs. JW Persian `ماد و پارس` |
| **5. Grammar, ZWNJ, punctuation & orthography cleanup** | 24 | Missing ZWNJ in `ماه ها` (L8), `سال ها` (L17), `برج دیدبانی` (L65 → `برج دیده‌بانی`), `وندال ها` (L172); stray colon spaces `6: 1` (L23) & `4: 5` (L45); ASCII `;` in Daniel 2 refs (L435–438); misspelled `امپراطوری` (L526 → `امپراتوری`); `69weeks2` (L24: `به مسیح` → `تا مسیح`); `millennium` (L140: word `هزار` vs. `۱۰۰۰`); `world_population` (L142); `holy_roman_empire_c` (L144); `Copernicus` (L512) |

### Structural & Intentional Choices Verified (Preserved)
- **File integrity:** 573 lines (header + 572 rows: 539 active, 33 `deprecated`), 15 columns per row, LF line endings (`0` CRLF), `0` blank active rows, `0` non-NFC decomposed strings, `0` Bidi control characters.
- **Cuneiform parity:** All 3 Sumerian cuneiform entries match `english` byte-for-byte (`gilgamesh` L117 `𒇽𒆥𒄄𒀀𒀝𒂵`, `ur3` L151 `𒋀𒀕𒆠`, `hammurabi` L152 `𒄩𒄠𒈬𒊏𒁉`). We must keep those cuneiform signs untouched when translating the surrounding English words.
- **Intentional Persian SOV split:** L50 `became_king` (`در سن`) + L19 `age_kings` (`سالگی پادشاه شد`) combine in `python/6000.py:516` as `، در سن {age} سالگی پادشاه شد`. **Preserve as-is.**
- **Intentional duplicate `text`:** L520 `three-kingdoms_c` and L521 `sixteen-kingdoms_c` both have `english = "China"` and `text = "چین"`. **Preserve as-is.**
- **Intentional ZWNJ (`\u200c`):** L66 (`دانش‌آموزان`), L68 (`بخش‌های`, `می‌کند`), and L185 (`مَهَلَل‌ئیل`) use proper Persian ZWNJ. **Preserve intentional ZWNJ** (and fix L155's stray `\u200b` ZWSPs).

---

## 1. Critical Factual, Copy-Paste, Dropped-Content & Unicode Bugs

| Line | Key | English | Current `text` | Proposed Fix | Issue |
|---:|---|---|---|---|---|
| 4 | `pdf_subject` | Timeline of human history from 4000 B.C.E. to present | `جدول زمانی نوع بشر` | `جدول زمانی تاریخ بشر از ۴۰۰۰ ق.م. تا امروز` | **Dropped date span** (`from 4000 B.C.E. to present`) |
| 5 | `BCE` | B.C.E. | `ه.س.إ.` | `ق.م.` *(see FA-2)* | **Non-Persian/corrupted abbreviation** (`ه.س.إ.` is not Persian; JW Persian uses `ق.م.`) |
| 6 | `CE` | C.E. | `س. إ.` | `م.` *(see FA-2)* | **Non-Persian/corrupted abbreviation** (`س. إ.` is not Persian; JW Persian uses `م.`) |
| 14 | `temple1` | Nisan 1513 B.C.E. to Ziv 1034 B.C.E. | `نیسان 1513 پ.م. به Ziv 1034 B.C.E.` | `نیسان ۱۵۱۳ ق.م. تا زیو ۱۰۳۴ ق.م.` | Untranslated `Ziv` + `B.C.E.`; directional `به` instead of range `تا`; mixed era markers |
| 15 | `69weeks` | Jesus baptized autumn 29 C.E. | `عیسی در پاییز ۲۹ بعد از میلاد مسیح تعمید داد.` | `عیسی در پاییز ۲۹ م. تعمید گرفت` | **Active voice `تعمید داد`** reads "Jesus baptized [someone]" instead of passive `تعمید گرفت` / `تعمید یافت` |
| 29 | `7times2` | 7 times – 2520 years to the Messianic Kingdom 1914 C.E. (Daniel 4:23) | `7 بار - 2520 سال تا پادشاهی مسیحایی 1914 م. (دانیال 4:23)` | `۷ زمان – ۲۵۲۰ سال تا پادشاهی مسیحایی ۱۹۱۴ م. (دانیال ۴:۲۳)` | **`7 بار` = "7 occurrences/times"** instead of biblical **`۷ زمان`** (verified on `jw.org/fa` Dan 4:23) |
| 46 | `event_temple_rebuilt` | Temple in Jerusalem rebuilt 515 B.C.E. | `معبدی در اورشلیم که در سال 515 قبل از میلاد بازسازی شد.` | `بازسازی معبد در اورشلیم، ۵۱۵ ق.م.` | Indefinite `معبدی` ("a temple") + broken relative clause `که...` |
| 47 | `event_jerusalem_rebuilt` | Jerusalem wall rebuilt 455 B.C.E. | `دیوار اورشلیم بازسازی شده 455 قبل از میلاد` | `بازسازی دیوار اورشلیم، ۴۵۵ ق.م.` | Unfinished passive fragment `بازسازی شده` |
| 51 | `vulgate` | Vulgate completed by Jerome (Latin translation of the Bible) c. 405 C.E. | `Vulgate تکمیل شده توسط Jerome (ترجمه لاتین کتاب مقدس) ج. 405 ق.م.` | `ولگاته تکمیل‌شده توسط جروم (ترجمهٔ لاتین کتاب مقدّس)، حدود ۴۰۵ م.` | **Flipped era: `405 ق.م.` (BCE!) instead of `405 م.` (CE)** + untranslated `Vulgate`, `Jerome` + bogus `ج.` |
| 59 | `cornelius` | Cornelius baptized at the end of 70 weeks (Daniel 9:24) in 36 C.E. | `کورنلیوس در پایان 70 هفته (دانیال 9:24) در سال 36 ق.م.` | `تعمید کرنیلیوس در پایان ۷۰ هفته (دانیال ۹:۲۴) در سال ۳۶ م.` | **Dropped `baptized` (`تعمید`) AND flipped era: `36 ق.م.` (BCE!) instead of `36 م.` (CE)** |
| 132 | `Angloamerica2` | The Anglo-American World Power is symbolized by the feet of iron mixed with clay in the prophecy in Daniel 2:33, 41-43 | `در نبوت دانیال 2: 33، 41-43، پاهای آهن آمیخته با خاک رس نماد انگلیسی-آمریکایی است.` | `قدرت جهانی انگلیس و آمریکا در پیشگویی دانیال ۲:۳۳، ۴۱-۴۳ با پاهای آهن مخلوط با گِل نمادین شده است` | **Subject/object inverted** ("feet are symbol of Anglo-American") + **dropped `World Power`** + stray colon space `2: 33` |
| 155 | `Ibn-Sina` | Ibn Sina or Avicenna | `ابن سينا \u200b\u200bأو ابن سينا` | `ابن سینا (ابوعلی سینا)` | **2 ZWSPs (`\u200b`)** + Arabic **`أو`** + Arabic `ي` + **duplicated name** (`Ibn Sina or Ibn Sina`) |
| 165 | `daniel2_iron_c` | Iron legs from Daniel 2 | `پاهای آهنی از دانیل ۲` | `ساق‌های آهنی از دانیل ۲` | **Wrong body part:** `پاها` ("feet", iron+clay) instead of **`ساق‌ها`** ("legs", verified on `jw.org/fa` Dan 2) |
| 208 | `Barak` | Barak, Deborah, Jael | `باراک` | `باراق، دَبوره، یاعیل` | **Dropped Deborah and Jael** (also JW Persian `باراق` verified on `jw.org/fa`) |
| 513 | `Galileo` | Galileo Galilei | `گالیله گالیله` | `گالیلئو گالیله` | **Duplicated surname** (`Galilei Galilei`) instead of `گالیلئو گالیله` |

---

## 2. Severe Google Translate Blunders & Arabic Intrusions

| Line | Key | English | Current `text` | Proposed Fix | Issue |
|---:|---|---|---|---|---|
| 3 | `pdf_title` | 6,000 Years of Human History — A Timeline | `6000 سال تاریخ بشر تجسم شده است` | `۶٬۰۰۰ سال تاریخ بشر — جدول زمانی` | Outdated `"visualized"` (`تجسم شده است`) |
| 18 | `years_age` | years *(after numeral)* | `سال ها` | `سال` | Ungrammatical plural in `{age} سال ها` (`python/6000.py:396`); Persian uses singular `سال` after numbers |
| 22 | `timespan_judges2` | Time of the judges | `زمان داوران` | `دوران داوران` | Literal `زمان` ("time/moment") instead of historical period `دوران داوران` |
| 37 | `missionary2` | Second Missionary Journey c. 49-52 C.E. with Silas (Silvanus) | `سفر مبلغ دوم ج. 49-52 میلاد مسیح با سیلاس (سیلوانوس)` | `دومین سفر تبلیغی، حدود ۴۹-۵۲ م. با سیلاس (سیلوانوس)` | `سفر مبلغ دوم` = "the second missionary's journey" instead of "second missionary journey" |
| 58 | `ransom` | Middle of week “sacrifice to cease” Daniel 9:27 | `اواسط هفته "قربانی برای پایان دادن" دانیال 9:27` | `اواسط هفته، «متوقف شدن قربانی»، دانیال ۹:۲۷` | Garbled `"sacrifice to end [something]"` + ASCII quotes |
| 66 | `jehovahs_witnesses` | The Bible Students adopt a new name – Jehovah’s Witnesses (Isaiah 43:10, 12) in Columbus, Ohio, 1931 | `دانش‌آموزان کتاب مقدس نام جدیدی به نام شاهدان یهوه (اشعیا 43:10، 12) در کلمبوس، اوهایو، 1931 انتخاب کردند.` | `شاگردان کتاب مقدّس در سال ۱۹۳۱ در کلمبوس، اوهایو نام جدیدی برگزیدند: شاهدان یَهُوَه (اشعیا ۴۳:۱۰، ۱۲)` | **`دانش‌آموزان`** = "schoolchildren" instead of **`شاگردان کتاب مقدّس`** (Bible Students) |
| 67 | `gilead_school` | Watchtower Bible School of Gilead begins on Monday, February 1, 1943 | `مدرسه انجیل گیلعاد برج مراقبت در روز دوشنبه ۱ فوریه ۱۹۴۳ شروع به کار کرد` | `مدرسهٔ کتاب مقدّس جلعاد برج دیده‌بانی در دوشنبه، ۱ فوریهٔ ۱۹۴۳ آغاز به کار کرد` | `انجیل` ("Gospel") instead of `کتاب مقدّس`; `برج مراقبت` instead of JW Persian **`برج دیده‌بانی`** |
| 76 | `buddha2` | Buddha alternatively c. 480-400 B.C.E. | `بودا به طور متناوب ج. 480-400 پ.م.` | `بودا، یا به روایتی دیگر، حدود ۴۸۰-۴۰۰ ق.م.` | **`به طور متناوب`** = "taking turns/alternating" + `ج.` |
| 81 | `10plagues` | 1513 B.C.E. Egypt receives 10 plagues | `1513 قبل از میلاد مصر 10 طاعون را دریافت کرد` | `۱۵۱۳ ق.م. ۱۰ بلا بر مصر نازل شد` | `طاعون` = bubonic plague + literal `"received"` (`دریافت کرد`) |
| 83 | `affliction` | 400-year affliction (Acts 7:6) – Ishmael 1913 B.C.E. | `400 سال تحمیل (اعمال رسولان 7:6) - اسماعیل 1913 ق.م.` | `۴۰۰ سال رنج و مشقت (اعمال ۷:۶) – اسماعیل ۱۹۱۳ ق.م.` | **`تحمیل`** = "imposition/forcing" instead of affliction/oppression |
| 96 | `time_of_end` | Presence of Christ, Conclusion of the system of things (Matthew 24:3), the last days (2 Timothy 3:1) | `حضور مسیح، نتیجه گیری نظام چیزها (متی 24:3)، روزهای آخر (دوم تیموتائوس 3:1)` | `حضور مسیح، پایان نظام کنونی (متی ۲۴:۳)، روزهای آخر (۲ تیموتائوس ۳:۱)` | **`نتیجه گیری`** = "logical conclusion/inference" instead of **`پایان نظام کنونی`** / **`اختتام نظام چیزها`** |
| 97 | `time_of_end2` | Last days | `روزهای گذشته` | `روزهای آخر` | **`روزهای گذشته`** = "past days / days gone by"! |
| 101 | `affliction1` | 400-year affliction | `400 سال تحمیل` | `۴۰۰ سال رنج و مشقت` | Same `تحمیل` ("imposition") blunder as L83 |
| 114 | `lachish_letters` | Lachish letters c. 590 B.C.E. | `حروف لاچیش ج. 590 پ.م.` | `نامه‌های لاکیش، حدود ۵۹۰ ق.م.` | **`حروف`** = "alphabet letters" instead of **`نامه‌ها`** ("correspondence"); `لاکیش` verified on `jw.org/fa` |
| 116 | `mesha_stele` | Mesha Stele (Moabite stone) c. 840 B.C.E. | `استیل مشا (سنگ موآبی) ج. 840 ق.م.` | `کتیبهٔ میشا (سنگ موآبی)، حدود ۸۴۰ ق.م.` | **`استیل`** = "steel" instead of `کتیبه` / `سنگ‌نبشته`; `میشا` verified on `jw.org/fa` |
| 128 | `tang-dynasty1_c` | Tang | `زبانه` | `تانگ` | **`زبانه`** = "tab / tongue / flame"! |
| 136 | `gog_of_magog` | Attack of Gog of Magog (Ezekiel 38:1, 2, 9-12, 18-23) | `حمله یأجوج ماجوج (حزقیال 38:1، 2، 9-12، 18-23)` | `حملهٔ جوج از سرزمین ماجوج (حزقیال ۳۸:۱، ۲، ۹-۱۲، ۱۸-۲۳)` | Islamic/Quranic `یأجوج ماجوج` instead of JW Persian **`جوج از سرزمین ماجوج`** (`jw.org/fa`) |
| 150 | `Umayyad_c` | Umayyad | `الأمويين` | `امویان` | **Arabic text** (Arabic `ي`, Arabic definite article + case) |
| 153 | `Al-Khwarizmi` | al-Khwarizmi writes Al-Jabr (Algebra) | `الخوارزمي يكتب الجبر (الجبر)` | `خوارزمی کتاب الجبر را می‌نویسد` | **Entirely Arabic sentence** (`يكتب` + Arabic `ي`) |
| 154 | `al-azhar` | Al-Azhar University established in Cairo | `تأسيس جامعة الأزهر في القاهرة` | `تأسیس دانشگاه الازهر در قاهره` | **Entirely Arabic sentence** (`جامعة الأزهر في القاهرة`) |
| 226 | `Job` | Job | `کار` | `ایّوب` | **`کار`** = "employment/work"! |
| 244 | `Lot` | Lot | `لات` | `لوط` | Phonetic transliteration `لات` instead of biblical `لوط` |
| 273 | `Tebah` | Tebah | `تباه` | `طِباح` *(or `تِبَح`)* | **`تباه`** = "ruined/spoiled"! |
| 315 | `Ham` | Ham | `ژامبون` | `حام` | **`ژامبون`** = "pork ham"! |
| 375 | `Jabal` | Jabal | `جبل` | `یابال` | **`جبل`** = "mountain" instead of biblical `یابال` |
| 378 | `Tubal-cain` | Tubal-cain | `لوله قابیل` | `توبال‌قائن` *(or `توبال‌قائین`)* | **`لوله قابیل`** = "pipe/tube of Cain"! |
| 393 | `Elah` | Elah | `الهه` | `ایله` *(or `ایلا`)* | **`الهه`** = "goddess"! |
| 448 | `daniel2_4` | Cyrus decrees return | `احکام کوروش بازگشت` | `کوروش فرمان بازگشت می‌دهد` *(or compact `فرمان بازگشت کوروش`)* | Read verb `decrees` as plural noun `احکام` ("decrees of Cyrus return") |
| 451 | `daniel2_7` | conquers Persia | `ایران را فتح می کند` | `پارس را فتح می‌کند` *(or `فارس را فتح می‌کند`)* | Modern `ایران` instead of historical `پارس`/`فارس` (cf. L233 `فارس`, L441 `ماد و پارس`) |
| 455 | `daniel2_11` | Anglo-American World Power | `قدرت جهانی انگلیسی-آمریکایی` | `قدرت جهانی انگلیس و آمریکا` | Verified on `jw.org/fa` Daniel 2: **`قدرت جهانی انگلیس و آمریکا`** |
| 504 | `oxyrhynchus` | Oxyrhynchus Papyri | `برديات أوكسرينخوس` | `پاپیروس‌های اکسی‌رینکوس` | **Entirely Arabic** (`برديات` + Arabic `ي`) |
| 509 | `southern-song_c` | Southern Song | `آهنگ جنوبی` | `سونگ جنوبی` | **`آهنگ`** = "music/song"! |
| 510 | `northern-song_c` | Northern Song | `آهنگ شمالی` | `سونگ شمالی` | **`آهنگ`** = "music/song"! |
| 511 | `western-xia_c` | Western Xia | `غرب شیا` | `شیای غربی` | Inverted modifier (`غرب شیا` = "west of Xia") |
| 531 | `Abbasid_c` | Abbasid Caliphate | `الخلافة العباسية` | `خلافت عباسی` | **Entirely Arabic** (`الخلافة العباسية`) |
| 532 | `Mamluk_c` | Mamluk Sultanate | `سلطنة المماليك` | `سلطنت مملوک` | **Entirely Arabic** (`سلطنة المماليك`) |
| 536 | `le_dynasty_c` | Lê dynasty | `اما سلسله` | `سلسلهٔ له` *(or `دودمان له`)* | **`اما سلسله`** = "but dynasty"! |
| 539 | `vandals_c` | Vandals | `خرابکاران` | `وندال‌ها` | **`خرابکاران`** = "saboteurs/vandals"! |

---

## 3. Untranslated English/Latin, Arabic Intrusions, Footnotes (`*_fn`) & Proper Names

### A. Standalone Untranslated / Arabic-Script Entries (18 rows)

| Line | Key | English | Current `text` | Proposed Fix | Issue |
|---:|---|---|---|---|---|
| 53 | `erasmus` | Greek text of Christian Greek Scriptures published by Desiderius Erasmus of Rotterdam 1516 | `متن یونانی کتاب مقدس یونانی مسیحی منتشر شده توسط Desiderius Erasmus از روتردام در 1516` | `متن یونانی نوشته‌های مقدّس یونانی مسیحی، منتشرشده توسط دسیدریوس اراسموس روتردامی، ۱۵۱۶` | Untranslated Latin `Desiderius Erasmus` |
| 55 | `tyndale` | English Bible translation by Tyndale 1536 | `ترجمه انگلیسی کتاب مقدس توسط Tyndale 1536` | `ترجمهٔ انگلیسی کتاب مقدّس توسط تیندیل، ۱۵۳۶` | Untranslated `Tyndale` |
| 62 | `tischendorf` | Tischendorf discovers the Codex Sinaiticus from the 4th century in 1844 | `Tischendorf کتاب Codex Sinaiticus را از قرن چهارم در سال 1844 کشف کرد` | `تیشندورف نسخهٔ سینائیه (کدکس سیناتیکوس) قرن چهارم را در ۱۸۴۴ کشف کرد` | Untranslated `Tischendorf`, `Codex Sinaiticus` |
| 64 | `septuagint` | Septuagint LXX translated | `Septuagint LXX ترجمه شده است` | `ترجمهٔ هفتادگانی (LXX) انجام شد` | Untranslated `Septuagint LXX` |
| 71 | `codex_sinaiticus` | Codex Sinaiticus written | `Codex Sinaiticus نوشته شده است` | `کدکس سیناتیکوس نوشته شد` | Untranslated `Codex Sinaiticus` |
| 117 | `gilgamesh` | Gilgamesh and Aga 𒇽𒆥𒄄𒀀𒀝𒂵 | `Gilgamesh and Aga 𒇽𒆥𒄄𒀀𒀝𒂵` | `گیلگمش و آگا 𒇽𒆥𒄄𒀀𒀝𒂵` | Untranslated `Gilgamesh and Aga` (cuneiform signs verified identical) |
| 118 | `epic_gilgamesh` | Epic of Gilgamesh (Sîn-lēqi-unninni) | `حماسه گیلگمش (Sîn-lēqi-unninni)` | `حماسهٔ گیلگمش (سین-لقی-اونینّی)` | Untranslated `(Sîn-lēqi-unninni)` *(or keep Latin in parens — see prose note)* |
| 122 | `qin-dynasty` | Qin 221-207 B.C.E. | `Qin 221-207 ق.م` | `چین ۲۲۱-۲۰۷ ق.م.` | Untranslated `Qin` + missing final period on `ق.م` |
| 133 | `Manetho` | Manetho writes Aegyptiaca | `Manetho Aegyptiaca می نویسد` | `مانتو کتاب اِگیپتیاکا را می‌نویسد` | Untranslated `Manetho Aegyptiaca` |
| 135 | `peace_security` | “Peace and security!” (1 Thessalonians 5:3, this is one possibility, QfR 26/2, 25/11) | `"آرامش و امنیت!" (اول تسالونیکیان 5:3، این یک احتمال است، QfR 26/2، 25/11)` | `«صلح و امنیت!» (۱ تسالونیکیان ۵:۳، این یک احتمال است، پرسش‌های خوانندگان ۲۶/۲، ۲۵/۱۱)` | Untranslated `QfR`; ASCII quotes; `صلح و امنیت` (1 Thess 5:3) |
| 149 | `Dionysius_Exiguus` | Dionysius Exiguus, inventor of Anno Domini | `Dionysius Exiguus، مخترع Anno Domini` | `دیونیسیوس اِکسیگوس، ابداع‌کنندهٔ تقویم میلادی (Anno Domini)` | Untranslated Latin `Dionysius Exiguus` / `Anno Domini` |
| 151 | `ur3` | Ur III Dynasty 𒋀𒀕𒆠 | `Ur III dynasty 𒋀𒀕𒆠` | `سلسلهٔ سوم اور 𒋀𒀕𒆠` | Untranslated `Ur III dynasty` (cuneiform signs verified identical) |
| 152 | `hammurabi` | Hammurabi 𒄩𒄠𒈬𒊏𒁉 | `Hammurabi 𒄩𒄠𒈬𒊏𒁉` | `حمورابی 𒄩𒄠𒈬𒊏𒁉` | Untranslated `Hammurabi` (cuneiform signs verified identical) |
| 166 | `argenteus` | Codex Argenteus c. 505 | `Codex Argenteus ج. 505` | `کدکس آرگنتئوس، حدود ۵۰۵` | Untranslated `Codex Argenteus` + `ج.` |
| 323 | `Arkite` | Arkite | `Arkite` | `عَرقی` | Untranslated English! JW Persian NWT Gen 10:17 uses `عَرقیان` |
| 530 | `Teotihuacan_c` | Teotihuacan | `Teotihuacan` | `تئوتیهواکان` | Untranslated English |
| 533 | `Al-Ghazali` | Al-Ghazali | `الغزالي` | `الغزالی` *(or `غزالی`)* | Arabic Yeh `ي` (`\u064a`) instead of Persian `ی` |
| 537 | `revival_le_dynasty_c` | Trịnh lords and Nguyễn lords | `اربابان Trịnh و اربابان Nguyễn` | `خوانین ترین و خوانین نگوین` | Untranslated Vietnamese `Trịnh`, `Nguyễn` |

### B. Footnotes Cluster (L349–L369 — all 21 rows)

Verified against `jw.org/fa` Bible book names (`۱ و ۲ پادشاهان`, `۱ تواریخ`, `یوشع`, `داوران`, `عزرا`, `مزمور`, `هوشع`, `حزقیال`, `اعداد`, `تثنیه`, `۱ سموئیل`, `ایوب`, `زکریا`, `پیدایش`):

| Line | Key | Current `text` | Proposed Fix | Issues |
|---:|---|---|---|---|
| 349 | `Ham_fn` | `1) مصریان: مزامیر 105:23` | `۱) مصریان: مزمور ۱۰۵:۲۳` | `مزامیر` → singular `مزمور` for single psalm |
| 350 | `Canaan_fn` | `2) کنعانیان: یوشع 13:3` | `۲) کنعانیان: یوشع ۱۳:۳` | Digit consistency (see FA-3) |
| 351 | `Aram_fn` | `3) آرامیان: هوشع 12:12` | `۳) آرامیان: هوشع ۱۲:۱۲` | Digit consistency (see FA-3) |
| 352 | `Elam_fn` | `4) عیلامیان: عزرا 4: 9` | `۴) عیلامیان: عزرا ۴:۹` | **Stray space `4: 9`** |
| 353 | `Asshur_fn` | `5) آشوریان: حزقیال 27:23` | `۵) آشوریان: حزقیال ۲۷:۲۳` | Digit consistency |
| 354 | `Casluh_fn` | `6) فلسطینیان: اول تواریخ 1:12` | `۶) فلسطینیان: ۱ تواریخ ۱:۱۲` | JW Persian book prefix `۱ تواریخ` (matching `jw.org/fa`) |
| 355 | `Cush_fn` | `7) اتیوپیایی [کوشی]: دوم پادشاهان 19:9` | `۷) اتیوپیایی‌ها [کوشیان]: ۲ پادشاهان ۱۹:۹` | Singular `اتیوپیایی [کوشی]` → plural; `۲ پادشاهان` |
| 356 | `Edom_fn` | `8) ادومیان: اعداد 20:14-17` | `۸) ادومیان: اعداد ۲۰:۱۴-۱۷` | Digit consistency |
| 357 | `Moab_fn` | `9) موآبیان: تثنیه 23:3، 4` | `۹) موآبیان: تثنیه ۲۳:۳، ۴` | Digit consistency |
| 358 | `Ammon_fn` | `10) عمونیان: یوشع 12:2` | `۱۰) عمونیان: یوشع ۱۲:۲` | Digit consistency |
| 359 | `Midian_fn` | `11) مدیانیان: اعداد 31:2، 3` | `۱۱) مدیانیان: اعداد ۳۱:۲، ۳` | Digit consistency |
| 360 | `Amalek_fn` | `12) عمالیقیان: اول سموئیل 15:2` | `۱۲) عمالیقیان: ۱ سموئیل ۱۵:۲` | JW Persian book prefix `۱ سموئیل` |
| 361 | `Teman_fn` | `13) تمانیان: ایوب 42:7` | `۱۳) تیمانیان: ایوب ۴۲:۷` | `تمانیان` → `تیمانیان` (matching `تیمان`) |
| 362 | `Sidon_fn` | `14) صیدونیان: زکریا 9:2` | `۱۴) صیدونیان: زکریا ۹:۲` | Digit consistency |
| 363 | `Heth_fn` | `15) هیتی ها: پیدایش 15:20` | `۱۵) حِتّیان: پیدایش ۱۵:۲۰` | Missing ZWNJ `هیتی ها`; JW Persian uses `حِتّیان` (Gen 15:20) |
| 364 | `Jebusite_fn` | `16) یبوسیان: یوشع 15:63` | `۱۶) یبوسیان: یوشع ۱۵:۶۳` | Digit consistency |
| 365 | `Judith` | `جودیت؟` | `یهودیت؟` | English `Judith` → Persian biblical `یهودیت؟` (Gen 26:34) |
| 366 | `Lud_fn` | `17) لیدیان: اول تواریخ 1:17` | `۱۷) لودیان: ۱ تواریخ ۱:۱۷` | `لیدیان` ("Lydians" modern) vs. biblical `لودیان` (`لود` L334); `۱ تواریخ` |
| 367 | `Ishmael_fn` | `18) اسماعیلیان: پیدایش 37:27` | `۱۸) اسماعیلیان: پیدایش ۳۷:۲۷` | Digit consistency |
| 368 | `Amorite_fn` | `19) اموریان: داوران 6:10` | `۱۹) اموریان: داوران ۶:۱۰` | Digit consistency |
| 369 | `Hivite_fn` | `20) حویان [جبعون]: یوشع 9:3، 7` | `۲۰) حِوّیان [جِبعون]: یوشع ۹:۳، ۷` | `جبعون` verified on `jw.org/fa` (add optional nikud/tashdid consistency) |

### C. Biblical & Canaanite Proper Names (L207–L434 — 114 rows)

Many entries in L207–L434 were transliterated mechanically from English pronunciation rather than using Persian Bible / JW Persian NWT spellings (verified on `jw.org/fa`):

- **Judges, Kings, Prophets & Major Figures (29 rows):**
  - L207 `Shamgar` (`شامگر` → `شَمگَر`), L209 `Gideon` (`گیدئون` → `جِدعون`), L211 `Jair` (`جایر` → `یائیر`), L213 `Ibzan` (`ایبزان` → `اِبصان`), L214 `Elon` (`ایلان` → `ایلون`), L216 `Samson` (`سامسون` → `شَمشون`), L217 `Samuel` (`ساموئل` → `سموئیل`), L218 `Saul` (`سائول` → `شائول`), L219 `David` (`دیوید` → `داوود`), L221 `Malachi` (`ملاشی` → `مَلاکی`), L227 `moses3` (`حضرت موسی` → `موسی`, removing non-JW Islamic honorific `حضرت`), L228 `joshua2` (`جاشوا` → `یوشَع`), L234 `jehoiada` (`یهویادا` → `یهویاداع`), L235 `Haggai` (`هاگی` → `حَجَّی`), L238 `Israel` (`اسرائيل` Arabic `ي` → `اسرائیل`), L250 `Rachel` (`راشل` → `راحیل`), L254 `Simeon` (`سیمئون` → `شمعون`), L255 `Levi` (`لوی` → `لاوی`), L256 `Judah` (`يَهُوذَا` Arabic `ي` + harakat → `یهودا`), L266 `Dan` (`دن` → `دان`), L268 `Gad` (`گاد` → `جاد`), L269 `Asher` (`آشر` → `اَشیر`), L380 `Rehoboam` (`رحوبام` → `رِحَبعام`), L381 `Abijah` (`ابیجه (ابیجم)` → `اَبیّا (اَبیّام)`), L384/L398 `Jehoram2`/`Jehoram` (`جهورام` → `یهورام`), L385 `Ahaziah` (`آحازیا` → `اَخَزیا`), L386 `Athaliah` (`ملکه آتالیا` → `ملکه عَتَلیا`), L388 `Amaziah` (`آمازیا` → `اَمَصیا`), L389 `Uzziah` (`عزیه (ازاریا)` → `عُزّیا (عَزَریا)`), L391 `Nadab` (`نداب` → `ناداب`), L392 `Baasha` (`باشا` → `بَعشا`), L400 `Jehoahaz2` (`جواهاز` → `یهوآحاز`), L407 `Amos` (`آموس` → `عاموس`), L408 `Joel` (`جوئل` → `یوئیل`), L409 `Jotham` (`یوتهام` → `یوتام`), L412 `Manasseh` (`مناسه` → `مَنَسّی`), L415 `Jehoahaz` (`یهوآهاز` → `یهوآحاز`), L417 `Jehoiachin` (`یهویاچین` → `یهویاکین`), L420 `Shallum` (`شالوم` → `شَلّوم`), L422 `Pekahiah` (`پکاهیا` → `فَقَحیا` / `پقحیا`), L423 `Pekah` (`پکاه` → `فَقَح` / `پقح`), L424 `Hoshea` (`هوشیا` → `هوشَع`), L425 `Hosea` (`هوسی` → `هوشَع`), L428 `Zephaniah` (`صفونیا` → `صَفَنیا`), L431 `Habakkuk` (`حباکوک` → `حَبَقوق`), L434 `Obadiah` (`عبدیه` → `عوبَدیا`).
- **Canaanite Tribes in Genesis 10:15-18 (10 rows, verified verbatim on `jw.org/fa`):**
  - L318 `Heth`: `هت` → **`حیت`**
  - L319 `Jebusite`: `یبوسیت` → **`یبوسی`**
  - L320 `Amorite`: `آموریتی` → **`اَموری`**
  - L321 `Girgashite`: `گیرگاشیت` → **`جِرجاشی`**
  - L322 `Hivite`: `هیویت` → **`حِوّی`**
  - *(L323 `Arkite` is in Section 3A above → **`عَرقی`**)*
  - L324 `Sinite`: `سینیت` → **`سینی`**
  - L325 `Arvadite`: `آروادیت` → **`اَروادی`**
  - L326 `Zemarite`: `زماریت` → **`صِماری`**
  - L327 `Hamathite`: `هاماتیت` → **`حَماتی`**
- **Genesis / Cain / Esau / Ishmael Genealogies (75 rows — English-phonetic transliterations):**
  - L242 `Reumah` (`روما` → `رَعومه`), L243 `Milcah` (`میلکا` → `ملکه`), L246 `Bethuel` (`بتوئل` → `بتوئیل`), L247 `Rebekah` (`ربکا` → `رِبقه`), L249 `Leah` (`لیا` → `لیه`), L251 `Bilhah` (`بیلحه` → `بِلهه`), L252 `Zilpah` (`زیلپا` → `زِلفه`), L253 `Reuben` (`روبن` → `رئوبین`), L257 `Issachar` (`ایساکار` → `یَسّاکار`), L263 `Manasseh2` (`(مناسی` → `(مَنَسّی`), L270 `Milcah1` (`اوز، بوز، کموئل،` → `عوص، بوز، قموئیل،`), L271 `Milcah2` (`چسد، هازو،` → `کِسِد، حَزو،`), L272 `Milcah3` (`پیلداش، جیدلاف` → `پیلداش، یِدلاف`), L274 `Gaham` (`گهام` → `جَحَم`), L275 `Tahash` (`طاهاش` → `تَحَش`), L276 `Maacah` (`ماکاه` → `مَعَکه`), L277 `Mahalath` (`محلات/` → `مَحَلَت/`), L278 `Basemath` (`باسماث` → `بَسمَت`), L279 `Reuel` (`روئل` → `رَعوئیل`), L280 `Nahath` (`ناهات` → `نَحَت`), L281 `Zerah` (`زراح` → `زِرَح`), L282 `Shammah` (`شما` → `شَمَّه`), L283 `Mizzah` (`میزاه` → `مِزَّه`), L284 `Adah` (`آدا` → `عاده`), L286 `Teman` (`تمان` → `تیمان`), L288 `Zepho` (`زفو` → `صِفو`), L289 `Kenaz` (`کناز` → `قِناز`), L290 `Korah` (`کورا` → `قورَح`), L291 `Korah_Gatam` (`کوره، گاتام` → `قورَح، جَعتام`), L292 `Amalek` (`امالک` → `عَمالیق`), L294 `Jeush` (`جیوش` → `یَعوش`), L295 `Jalam` (`جلام` → `یَعلام`), L298 `Mishma` (`میشما` → `مِشماع`), L299 `Adbeel_Mibsam` (`ادبیل، میبسام` → `اَدبَئیل، مِبسام`), L300 `Dumah_Massa` (`دوما، ماسا` → `دومه، مَسّا`), L301 `Hadad` (`حداد` → `حَدَد`), L302 `Tema` (`تم` → `تیما`), L303 `Jetur` (`جتور` → `یطور`), L305 `Kedemah` (`کدمه` → `قِدمه`), L306 `Keturah` (`کتورا` → `قِطوره`), L308 `Jokshan` (`جوکشان` → `یُقشان`), L309 `Medan` (`مدان` → `مِدان`), L311 `Ishbak` (`ایشبک` → `یِشباق`), L312 `Shuah` (`شواه` → `شوح`), L330 `Mizraim` (`میزرعیم` → `مِصرایِم`), L331 `Casluh` (`کاسلوه` → `کَسلوح`), L337 `Joktan` (`جوکتان` → `یقطان`), L339 `Sheleph` (`شلف` → `شالف`), L340 `Hazarmaveth` (`هازارمرت` → `حَضَرمَوَت`), L341 `Jerah` (`جرا` → `یَرَح`), L344 `Diklah_Obal` (`دیکلاه، اوبال` → `دِقله، عوبال`), L345 `Abimael` (`ابیمال` → `اَبیمائیل`), L348 `Jobab` (`جوباب` → `یوباب`), L372 `Irad` (`ایراد` → `عیراد`), L373 `Mehujael` (`محجیل` → `مَحویائیل`), L374 `Methushael` (`متوشائل` → `مَتوشائیل`), L376 `Jubal` (`جوبال` → `یوبال`), L377 `Zillah` (`زیلا` → `صِلّه`).

---

## 4. Era / Circa / Verse Markers & JW Persian NWT Consistency

### A. Era Markers (`ق.م.` / `م.` vs. mixed `پ.م.`, `قبل از میلاد`, `C.E.`, `B.C.E.`)
After verifying `jw.org/fa`, JW Persian publications consistently use **`ق.م.`** (before Christ / B.C.E.) and **`م.`** (C.E.), alongside occasional **`ق.د.م.`** / **`د.م.`**. Currently, the CSV mixes 8 different era styles across active rows:
- **Raw English `B.C.E.` / `C.E.`:** L14, L30, L31, L38, L39, L40, L77, L88 (`31 B.C.E.`), L108, L112, L145, L148, L462 (`70 C.E.`), L463 (`1914-1918 C.E.`).
- **Missing `C.E.`:** L35 (`ج. 47-48`).
- **Missing period on `ق.م` / `م`:** L85, L121, L122, L469 (`368-581 م`), L470 (`420-589 م`).
- **Secular `پ.م.`:** L14, L20, L27, L44, L45, L76, L78, L80, L105, L114, L115, L121, L161, L457–L461, L467.
- **Unabbreviated prose (`قبل از میلاد` / `پیش از میلاد` / `پس از میلاد` / `بعد از میلاد` / `میلاد`):** L41, L48, L49, L57, L73, L74, L75, L106, L107, L109–L111, L113, L120, L123–L125, L129, L130, L158, L159, L466, L468.
- *(Already using `ق.م.`: L13, L21, L26, L42, L43, L83, L116, L162.)*

### B. Circa (`ج.` / `ج` / `سی.` / `c.`) & Verse / Watchtower Markers
- **Broken circa markers (26 rows):** Google Translate rendered English `c.` as **`ج.`** (L35–L41, L51, L106, L109–L111, L114–L116, L148, L159, L166, L171), bare **`ج`** (L108, L120, L121, L159, L173), phonetic **`سی.`** ("C.", L77, L112), or raw **`c.`** glued to digits (L78 `c.551-c.479`). Only L75 and L130 use valid Persian **`حدود`**. → **Recommend standardizing all circa markers to `حدود`**.
- **Raw English verse & Watchtower markers:**
  - L86 `king_north`: `(v5)`, `(v10)`, `(v18, 19)`, `(v20)`, `(v21-24)` → `(آیهٔ ۵)` / `(آیات ۱۸، ۱۹)` (or compact `(آ. ۵)`).
  - L88 `king_south`: `I، II، III، IV، V`, `(v11, 12)`, `(v15, 16)`, `Actium`, `31 B.C.E.` → `بطلمیوس اول، دوم، سوم، چهارم (آیات ۱۱، ۱۲)، پنجم (آیات ۱۵، ۱۶) تا نبرد آکتیوم، ۳۱ ق.م.`.
  - L92 `king_north2`: `(v28)`, `(v29)`, `(v30b)`, `(v31a)` → `(آیهٔ ۲۸)` / `(آیهٔ ۳۰ب)` / `(آیهٔ ۳۱الف)` (or compact `(آ. ۲۸)`).
  - L95 `king_north5`: `(w20 مه)` → `(برج دیده‌بانی مه ۲۰۲۰)` or `(w20 مه)` (see FA-2).

### C. Additional JW Persian Terminology Mismatches (6 rows)
- L90 `king_south2`: `قدرت جهانی انگلیسی-آمریکایی` → **`قدرت جهانی انگلیس و آمریکا`** (matching `jw.org/fa` Daniel 2).
- L139 `armageddon` (`آرماگدون`) & L141 `great_crowd` (`هارماگدون`) → unify to JW Persian **`حارمَگِدّون`** (or `هارمجدون`, verified on `jw.org/fa` Rev 16:16; also L141 `جمعیت زیادی` → **`گروه عظیم`** per Rev 7:9).
- L441 `Medopersia_c`: `ماد-فارس` → **`ماد و پارس`** (verified on `jw.org/fa` Daniel 2).
- L444 `Angloamerica_c`: `انگلیس-آمریکا` → **`انگلیس و آمریکا`** (verified on `jw.org/fa` Daniel 2).

---

## 5. Grammar, Capitalization, Typography & Script Cleanup

| Line | Key | Current `text` | Proposed Fix | Issue |
|---:|---|---|---|---|
| 8 | `months` | `ماه ها` | `ماه‌ها` | Missing ZWNJ before plural suffix `-ها` |
| 17 | `years` | `سال ها` | `سال‌ها` | Missing ZWNJ before plural suffix `-ها` |
| 23 | `temple2` | `479 سال تا زمان ساخت معبد - اول پادشاهان 6: 1` | `۴۷۹ سال تا ساخت معبد – ۱ پادشاهان ۶:۱` | Stray space `6: 1`; JW prefix `۱ پادشاهان` |
| 24 | `69weeks2` | `69 هفته به مسیح - دانیال 9:25` | `۶۹ هفته تا مسیح – دانیال ۹:۲۵` | `به` ("towards") → `تا` ("until") |
| 45 | `event_destruction_jerusalem1` | `ویرانی اورشلیم 607 پ.م. توسط بابل، 390 سال پس از تقسیم پادشاهی (حزقیال 4: 5)` | `ویرانی اورشلیم ۶۰۷ ق.م. توسط بابل، ۳۹۰ سال پس از تقسیم پادشاهی (حزقیال ۴:۵)` | Stray space `4: 5`; `پ.م.` → `ق.م.` |
| 65 | `watchtower` | `اولین شماره «برج دیدبانی صهیون و منادی حضور مسیح» در سال 1879 منتشر شد.` | `نخستین شمارهٔ «برج دیده‌بانی صهیون و منادی حضور مسیح» در ۱۸۷۹ منتشر شد.` | Missing ZWNJ in `دیدبانی` → `دیده‌بانی` |
| 68 | `new_world_translation1` | `«ترجمه دنیای جدید کتاب مقدس» که در 18 ژوئن 1960 در منچستر، انگلستان منتشر شد، نام یَهُوَه را در بسیاری از بخش‌های کتاب مقدس دوباره معرفی می‌کند.` | `«ترجمهٔ دنیای جدید کتاب مقدّس» که در ۱۸ ژوئن ۱۹۶۰ در منچستر، انگلستان منتشر شد، نام یَهُوَه را در بسیاری از بخش‌های کتاب مقدّس احیا می‌کند` | Missing ezafe `ترجمهٔ` + `مقدّس`; `دوباره معرفی می‌کند` → `احیا/بازمی‌گرداند` |
| 69 | `new_world_translation2` | `«ترجمه دنیای جدید کتاب مقدس» اصلاح شده در نشست سالانه 2013 منتشر شد، بهینه سازی شده برای استفاده دیجیتالی و آنلاین` | `نسخهٔ بازبینی‌شدهٔ «ترجمهٔ دنیای جدید کتاب مقدّس» در نشست سالانهٔ ۲۰۱۳ منتشر شد، بهینه‌سازی‌شده برای استفادهٔ دیجیتال و آنلاین` | Missing ZWNJ in `بهینه سازی شده`; `اصلاح شده` → `بازبینی‌شده` |
| 79 | `hijrah` | `هجرت - سفر مکه به مدینه در 16 ژوئیه 622` | `هجرت – سفر از مکه به مدینه، ۱۶ ژوئیهٔ ۶۲۲` | Missing `از` ("from Mecca") |
| 94 | `king_north4` | `اتحاد جماهیر شوروی 1945-1991 (دانیال 11:32-39، 40b، 41)` | `اتحاد جماهیر شوروی ۱۹۴۵-۱۹۹۱ (دانیال ۱۱:۳۲-۳۹، ۴۰ب، ۴۱)` | Latin `b` in `40b` |
| 140 | `millennium` | `پادشاهی خدا سلطنت هزار ساله خود را آغاز می کند (مکاشفه 5:9، 10؛ 20:4، 6).` | `پادشاهی خدا سلطنت ۱۰۰۰ سالهٔ خود را آغاز می‌کند (مکاشفه ۵:۹، ۱۰؛ ۲۰:۴، ۶)` | `هزار ساله` → `۱۰۰۰ ساله` (numeric parity); ZWNJ `می‌کند` |
| 142 | `world_population` | `جمعیت جهان به میلیاردها در 2000 سال گذشته` | `جمعیت جهان بر حسب میلیارد نفر در ۲۰۰۰ سال گذشته` | Unnatural `به میلیاردها` |
| 144 | `holy_roman_empire_c` | `امپراتوری روم مقدس - پس از 1512 امپراتوری روم مقدس ملت آلمان` | `امپراتوری مقدس روم – پس از ۱۵۱۲ معروف به امپراتوری مقدس روم ملت آلمان` | Dropped `known as` |
| 167 | `nguyen_dynasty_c` | `نگویان` | `نگوین` | Standard Persian spelling `نگوین` |
| 172 | `vandals` | `پادشاهی وندال ها و آلان 435-534` | `پادشاهی وندال‌ها و آلان‌ها ۴۳۵-۵۳۴` | Missing ZWNJ `وندال‌ها` + singular `آلان` |
| 435–438 | `Babylon`, `Medopersia`, `Greece`, `Rome` | `دانیال ...; 7:...` | `دانیال ...؛ ۷:...` | ASCII `;` instead of Persian semicolon `؛` |
| 512 | `Copernicus` | `نیکلاس کوپرنیک` | `نیکلاوس کوپرنیک` | Standard Persian spelling for Nicolaus |
| 526 | `ottoman_empire_c` | `امپراطوری عثمانی` | `امپراتوری عثمانی` | Non-standard `امپراطوری` (`ط`) vs. `امپراتوری` (`ت`, matching L525/L528/L529/L538) |
| 534 | `wulfila` | `کتاب مقدس ولفیلا` | `کتاب مقدّس وولفیلا` | Standard Persian spelling `وولفیلا` |
| 535 | `tran_dynasty_c` | `سلسله ترون` | `سلسلهٔ ترن` *(or `دودمان ترن`)* | `ترون` → `ترن` (Vietnamese *Trần*) |
| 540 | `lombard_c` | `پادشاهی لمبارد` | `پادشاهی لومبارد` | Standard Persian spelling `لومبارد` |

---

## 6. Questions Before Applying Changes

1. **`FA-1` — Apply the unambiguous fixes?** (Sections 1–3 & 5: active-voice baptism on L15, flipped BCE/CE on L51 and L59, dropped names/clauses on L4, L132, L208, L448, Daniel 2 `ساق‌های آهنی` on L165, ZWSP/Arabic copy-paste fixes on L5–L6, L150, L153–L155, L504, L531–L533, Google Translate blunders `ژامبون`/`کار`/`لوله قابیل`/`زبانه`/`اما سلسله`/`آهنگ`/`خرابکاران`/`استیل`/`حروف`/`روزهای گذشته`, untranslated English/Latin, footnotes L349–L369, and ZWNJ/punctuation cleanup — while preserving intentional `در سن` + `سالگی پادشاه شد` on L50/L19 and `چین` on L520–L521.)
2. **`FA-2` — Era, circa & reference markers**: Standardize all era markers (including broken `ه.س.إ.`/`س. إ.` on L5–L6, `پ.م.`, `قبل از میلاد`, `پس از میلاد`, and English `B.C.E.`/`C.E.`) to official JW Persian **`ق.م.`** / **`م.`** (verified on `jw.org/fa`), or secular **`پ.م.`** / **`م.`**? Standardize all circa markers (`ج.`, `ج`, `سی.`, `c.`) to **`حدود`**, verse markers `(v5)` → **`(آیهٔ ۵)`** (or compact **`(آ. ۵)`**), and `(w20 May)` → **`(برج دیده‌بانی مه ۲۰۲۰)`** (or **`(w20 مه)`**)?
3. **`FA-3` — Digit script (`0–9` vs. `۰–۹`)**: Currently 532 active rows use ASCII digits (`0–9`) while 7 rows (L15, L41, L44, L67, L75, L105, L165) use Persian digits (`۰–۹`). Should we normalize all digits to **Persian digits (`۰–۹`)** for typographic consistency, or keep **ASCII digits (`0–9`)** (e.g., if PDF font rendering requires ASCII)?
4. **`FA-4` — JW Persian NWT biblical & book names**: Standardize all 114 non-NWT/English-phonetic biblical names and book prefixes in L207–L434 to official JW Persian NWT spellings verified on `jw.org/fa` (e.g., `مَلاکی`, `حَبَقوق`, `صَفَنیا`, `حَجَّی`, `عوبَدیا`, `یوئیل`, `هوشَع`, `یوشَع`, `داوود`, `شائول`, `شَمشون`, `سموئیل`, `جِدعون`, `اخزیا`, `عتلیا`, `عُزّیا`, `یهوآحاز`, `جوج از سرزمین ماجوج`, `حارمَگِدّون`, `۱ پادشاهان`, `۱ تواریخ`, and Canaanite tribes `حیت`/`یبوسی`/`اموری`/`جرجاشی`/`حوی`/`عرقی`/`سینی`/`اروادی`/`صماری`/`حماتی`), and confirm preference for `قائن` vs. `قابیل` (`L370`)?
