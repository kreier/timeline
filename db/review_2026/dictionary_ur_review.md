# Audit & Proposed Fixes for `db/dictionary_ur.csv` (Branch `6.12`)

## Applied Status (2026-12-07, branch 6.12)

- **Status:** Applied to [dictionary_ur.csv](../dictionary_ur.csv) (`329` active rows updated; `0` deprecated rows modified; `0` non-`text` columns modified).
- **Confirmed conventions (`UR-1` – `UR-4`):**
  - **UR-1:** Applied all unambiguous fixes across Sections 1–3 & 5 (stripped `\u200b\u200b` on `L135`, restored Deborah & Jael `برق، دبورہ، یاعیل` on `L208`, fixed homonym traps `Asa`/`Elah`/`Manasseh`/`Seth`/`Ehud`/`Esther`/`Lot`/`Gad`/`Tebah`/`Job`/`Milcah` (`ملکاہ`) and `Southern/Northern Song`, fixed syntax/doctrinal inversions on `L14`/`L15`/`L29`/`L41`/`L96`/`L99`/`L136`/`L448`/`L449`, translated all untranslated English/Latin entries and all 20 footnotes, fixed `L11` `to` → `تا`, preserved intentional SOV empty `L50 became_king` + `L19 age_kings` and intentional ZWNJ `\u200c`).
  - **UR-2:** Standardized all era markers (including `L5` `BCE`, `L6` `CE`, `L457–L463`, and raw `B.C.E.`/`BC`/`AD`) to full Urdu **`قبل مسیح` / `عیسوی`**, and dropped spurious `عیسوی` on `L30`, `L31`, `L77`, `L145`.
  - **UR-3:** Standardized all circa markers (and restored dropped ones) to **`تقریباً`** (fixing misplaced `سی۔` on `L35`), and standardized verse markers in `L86`, `L88`, `L92` to **`(آیت ...)`**.
  - **UR-4:** Applied JW Urdu NWT naming conventions (`یسوع`, `دانی‌ایل`/`حزقی‌ایل` with ZWNJ across all occurrences including `L435–L439`, `ہرمجدون`, `عزرا`, `یُوایل`, `یُوناہ`, `غتنی‌ایل`, `ملکاہ`, and standard Urdu Bible/NWT spellings across `L181–L434`).
- **Verification:** Passed all integrity checks (`573` lines, `15` columns/row, LF line endings, `L2 version = '6.12'`, `3/3` Sumerian cuneiform parity, NFC-normalized, `0` `\u200b` in active rows).

## Summary of Findings

Out of **539 active translatable rows** in [dictionary_ur.csv](../dictionary_ur.csv) (572 total data rows; 33 `deprecated`), only **29** are marked `checked=True` (`L5`, `L6`, `L16`, and the 26 numeric `timespan` rows `L471–L496`). Across the entire active set, **323 active rows** (including 2 `checked=True` era rows `L5–L6`) contain ZWSP artifacts, dropped biblical names, severe Google Translate homonym/voice/preposition inversions, doctrinal reversals, untranslated English/Latin terms, broken footnotes (`*_fn`), Anglicized or non-NWT biblical proper names, mixed `c.`/`B.C.E.`/`(v5)` markers, and Urdu typography/punctuation defects:

| Issue Category | Affected Active Rows | Examples |
|---|---:|---|
| **1. Critical factual, dropped-content, homonym & Unicode bugs** | 16 | `Barak` (L208): **dropped `Deborah, Jael`**; `peace_security` (L135): **2 `\u200b` ZWSPs**; `Asa` (L382): **`کی طرح`** ("as a"!); `Elah` (L393): **`الٰہ`** ("deity/god"!); `Manasseh` (L412): **`منشی`** ("clerk"!); `time_of_end` (L96): **`نظامِ الٰہی`** ("divine system" instead of `نظامِ عالَم`!); `gog_of_magog` (L136): Islamic **`یاجوج ماجوج`** instead of `ماجوج کا جوج`; `southern/northern-song_c` (L509–510): **`جنوبی/شمالی گانا`** ("song/music"!); `daniel2_4`/`5` (L448–449): **`سائرس کے فرمان واپس آتے ہیں`** ("decrees come back"); `temple1` (L14) & `7times2` (L29): reversed `سے` ("from")/wrong `مسیحی بادشاہت`; `king_north`/`south` (L86, L88): literal `نیچے`, inverted `سے جنگ`; `pdf_subject` (L4): truncated date span |
| **2. Severe Google Translate blunders** | 25 | `69weeks` (L15): **active `بپتسمہ دیا`** ("Jesus baptized [someone]"); `rome2` (L41): **`2 تیمتھیس نے لکھا`** ("2 Timothy wrote"!); `notre-dame` (L99): active `تعمیر کیا`; `timespan_judges2` (L22): **`ججوں کا وقت`** (court judges); `Teman_fn` (L361): **`نوکری 42: 7`** (`Job` → "employment"!); `Seth` (L182): **`سیٹھ`** (merchant); `Ehud` (L206): **`اُحد`** (Mount Uhud); `Esther` (L225): **`ایسٹر`** (Easter); `Lot` (L244): **`لاٹ`**; `Gad` (L268): **`گاڈ`** ("God"); `Tebah` (L273): **`طیبہ`** (Medina); `Milcah` (L243): **`ملکہ`** ("queen"); `john` (L74): **`پیٹرموس`** (garbled Patmos); `columbus` (L60): **`کولمبیا`** (Colombia); `affliction`/`1` (L83, L101): **`سزا`** ("punishment"); `to` (L11): dative **`کو`**; `daniel2_8`/`12` (L452, L456); `maya_calendar` (L158); `xia-dynasty2` (L159) |
| **3. Untranslated English/Latin, footnotes (`*_fn`) & proper names** | 225 | 57 standalone/historical entries with raw English/Latin (`Gilgamesh and Aga`, `Ur III dynasty`, `Hammurabi`, `Oxyrhynchus Papyri`, `Teotihuacan`, `Dionysius Exiguus, Anno Domini`, `Pythagoras`, `nguyễn`, `Lê خاندان`, `trịnh لارڈز اور nguyễn لارڈز`, `لومبارڈ کنگڈم`, `Uz، Buz، Kemuel،`, `Mibsam`, `Heth`, `Hivite`, `Asshur`, `LUD`) & English Bible book names (`1 کنگز`, `ڈینیل`, `میٹ`, `2 پیٹر`, `جنرل`); **20 footnotes** (L349–L369, plus L361 in §2) with raw `-ite` plurals, `جوشوا`, `نمبر`, `ججز`, `2 کنگز`, `HIVITES [Gibeon]`, and stray colons `13: 3`; **148 biblical proper names** Anglicized (`جیکب`, `جوزف`, `ڈیوڈ`, `سیمسن`, `جاب`, `جوشوا`, `کین`, `شیم`, `ہام`, `جیفیتھ`, `لیوی`, `ڈین`) or raw `-ite` (`جیبسائٹ`, `امورائٹ`) |
| **4. Era markers, `c.`, verse markers & JW NWT consistency** | 32 | Mixed `بی سی ای`/`سی۔ای۔` (`checked=True` L5–L6), `B.C.E.`/`BC`/`AD` (L73, L88, L130, L158, L161, L162, L467, etc.), and `قبل مسیح`/`عیسوی`; 7 different broken circa forms (`c.`, `c`, `سی۔`, `سی.`, `سی`, `ج.`, or dropped — plus misplaced `سی۔` before `برناباس` on L35); extra `عیسوی` on L30, L31, L77, L145; raw `(v5)`/`(وی 28)` markers |
| **5. Grammar, capitalization, punctuation & typography** | 25 | `pdf_title` (L3: `کا تصور`), `Deluge` (L12: `سیلاب`), `100_years_war` (L175: stray `’` in `سو سال ’جنگ`), stray spaces before `،` and after `:` (`3: 17` on L157), stray trailing `۔` on chart fragments (L47, L446–L447, L451, L453), awkward postpositions (`اسوری کی طرف سے`, `بابل کی طرف سے`), `تھیسالونیکیوں` vs `تھسلنیکیوں` (L138), `ورلڈ پاور` (L455), `نیکیہ` → `نیقیہ` (L503) |

### Intentional Layout & Technical Checks (Preserved)
- **Intentional SOV split (`L50` + `L19`):** `L50` (`became_king`, `english`: `'becomes king at age'`) is intentionally blank (`' '`), while `L19` (`age_kings`) holds `'سال کی عمر میں بادشاہ بنا'`. In `python/6000.py:516` (`", " + dict["became_king"] + f" {age} " + dict["age_kings"]`), Urdu SOV word order places the entire phrase after the age numeral (`",  25 سال کی عمر میں بادشاہ بنا"`). **Do not fill `L50`.**
- **Sumerian cuneiform parity:** All three cuneiform rows (`L117 gilgamesh` `𒇽𒆥𒄄𒀀𒀝𒂵`, `L151 ur3` `𒋀𒀕𒆠`, `L152 hammurabi` `𒄩𒄠𒈬𒊏𒁉`) match `english` byte-for-byte (only the English prefixes require Urdu translation).
- **Unicode & digits:** All 539 active rows are NFC-normalized (`unicodedata.normalize('NFC', t) == t`), free of Arabic `ي`/`ك`/`ة` substitutions, and use standard ASCII digits (`0–9`). Only **1 active row** (`L135 peace_security`) contains zero-width spaces (`\u200b\u200b`).
- **JW Urdu NWT verification (`jw.org/ur`):** Verified official terminology on `jw.org/ur` (*کتابِ‌مُقدس—ترجمہ نئی دُنیا*):
  - Era markers: `قبل‌ازمسیح` (`ق‌م` with ZWNJ) and `عیسوی` (or `ء`).
  - Daniel 2 world powers: `بابل`, `ماد و فارس` / `مادی و فارس`, `یونان`, `روم`, `اینگلو امریکہ` / `اینگلو-امریکی عالمی طاقت`.
  - Key terms & books: `نظامِ عالَم` (Matthew 24:3), `ماجوج کا جوج` (Ezekiel 38), `بابلِ عظیم` / `عظیم بابل`, `ہرمجدون` (also `ارمجدون`), `بڑی بھیڑ`, `پیدائش`, `خروج`, `گنتی`, `استثنا`, `یشوع`, `قضاۃ`, `روت`, `1-سلاطین`/`2-سلاطین`, `1-تواریخ`/`2-تواریخ`, `عزرا`, `نحمیاہ`, `آستر`, `ایوب`, `زبور`, `یسعیاہ`, `یرمیاہ`, `حزقی‌ایل`, `دانی‌ایل`, `ہوسیع`, `یُوایل`, `عاموس`, `عبدیاہ`, `یُوناہ` (also `یونس`), `میکاہ`, `ناحوم`, `حبقّوق`, `صِفَنیاہ`, `حجّی`, `زکریاہ`, `ملاکی`, `متی`, `مرقس`, `لوقا`, `یوحنا`, `اعمال`, `1-تھسلنیکیوں`, `2-تیمتھیس`, `2-پطرس`, `مکاشفہ`.

---

## 1. Critical Factual, Dropped-Content, Homonym & Unicode Bugs

| Line | Key | English | Current `text` | Proposed Fix | Issue |
|---:|---|---|---|---|---|
| 4 | `pdf_subject` | Timeline of human history from 4000 B.C.E. to present | `انسانیت کی ٹائم لائن` | `4000 قبل مسیح سے حال تک انسانی تاریخ کی ٹائم لائن` | **Truncated/dropped date span** (`from 4000 B.C.E. to present`) |
| 14 | `temple1` | Nisan 1513 B.C.E. to Ziv 1034 B.C.E. | `نیسان 1513 قبل مسیح زیو سے 1034 قبل مسیح` | `نیسان 1513 قبل مسیح سے زیو 1034 قبل مسیح تک` | **Misplaced `سے` ("from")**: currently reads "1513 B.C.E. from Ziv 1034 B.C.E." |
| 29 | `7times2` | 7 times – 2520 years to the Messianic Kingdom 1914 C.E. (Daniel 4:23) | `7 بار - مسیحی بادشاہت سے 2520 سال 1914 عیسوی (دانیال 4:23)` | `7 اوقات – مسیحائی بادشاہت تک 2520 سال، 1914 عیسوی (دانی‌ایل 4:23)` | **Reversed preposition `سے`** ("from Messianic Kingdom" instead of `تک` "to") + literal `7 بار` ("7 occurrences") + `مسیحی` ("Christian") instead of `مسیحائی` ("Messianic") |
| 86 | `king_north` | Seleucus I Nicator (v5) Syria to Antiochus III (v10) and Seleucus IV (v18, 19) down to Octavian (v20) and Tiberius (v21-24) | `Seleucus I Nicator (v5) شام سے Antiochus III (v10) اور Seleucus IV (v18, 19) نیچے Octavian (v20) اور Tiberius (v21-24)` | `سیلیوکس اول نیکٹر (آیت 5) شام سے انطیوکس سوم (آیت 10) اور سیلیوکس چہارم (آیت 18، 19) سے آکٹیوین (آیت 20) اور ٹائبیریس (آیت 21-24) تک` | **Literal `"نیچے"` ("downward")** + 5 untranslated English names + raw `(v5)`/`(v10)`/`(v18, 19)`/`(v20)`/`(v21-24)` |
| 88 | `king_south` | Ptolemy I, II, III, IV (v11, 12), V (v15, 16) to the Battle of Actium 31 B.C.E. | `بطلیمی I, II, III, IV (v11, 12), V (v15, 16) سے جنگ Actium 31 B.C.E.` | `بطلیموس اول، دوم، سوم، چہارم (آیت 11، 12)، پنجم (آیت 15، 16) جنگِ ایکٹیئم 31 قبل مسیح تک` | **Inverted preposition `سے جنگ`** ("from the Battle" instead of `تک`) + untranslated `Actium`, `B.C.E.`, Roman numerals `I–V`, raw `(v11, 12)`/`(v15, 16)` |
| 96 | `time_of_end` | Presence of Christ, Conclusion of the system of things (Matthew 24:3), the last days (2 Timothy 3:1) | `مسیح کی موجودگی، نظامِ الٰہی کا اختتام (متی 24:3)، آخری ایام (2 تیمتھیس 3:1)` | `مسیح کی موجودگی، نظامِ عالَم کا اختتام (متی 24:3)، آخری ایام (2 تیمتھیس 3:1)` | **Doctrinal reversal:** `نظامِ الٰہی` means **"divine system"** instead of JW Urdu NWT **`نظامِ عالَم`** (`jw.org/ur` Matt 24:3) |
| 135 | `peace_security` | “Peace and security!” (1 Thessalonians 5:3, this is one possibility, QfR 26/2, 25/11) | `"امن اور سلامتی!" (1 تھسلنیکیوں 5:3، یہ \u200b\u200bایک امکان ہے، QfR 26/2، 25/11)` | `”امن اور سلامتی!“ (1 تھسلنیکیوں 5:3، یہ ایک امکان ہے، QfR 26/2، 25/11)` | **Contains 2 zero-width spaces (`\u200b\u200b`)** before `ایک` |
| 136 | `gog_of_magog` | Attack of Gog of Magog (Ezekiel 38:1, 2, 9-12, 18-23) | `یاجوج ماجوج کا حملہ (حزقی ایل 38:1، 2، 9-12، 18-23)` | `ماجوج کے جوج کا حملہ (حزقی‌ایل 38:1، 2، 9-12، 18-23)` | **Islamic/Quranic dual name `یاجوج ماجوج`** ("Gog and Magog") instead of JW Urdu NWT **`ماجوج کا جوج`** ("Gog of Magog", verified on `jw.org/ur`) |
| 208 | `Barak` | Barak, Deborah, Jael | `برق` | `برق، دبورہ، یاعیل` *(or `باراق، دبورہ، یاعیل`)* | **Dropped `Deborah, Jael`** (`jw.org/ur` uses `برق` / `باراق`, `دبورہ`, `یاعیل`) |
| 382 | `Asa` | Asa | `کی طرح` | `آسا` | **Google Translate homonym trap:** read King `Asa` as English `"As a"` = **`کی طرح`** ("like/as a")! |
| 393 | `Elah` | Elah | `الٰہ` | `ایلہ` | **Homonym trap:** read Israelite king `Elah` as Arabic/Urdu **`الٰہ`** ("deity/god")! |
| 412 | `Manasseh` | Manasseh | `منشی` | `منسی` | **Homonym trap:** read King `Manasseh` as **`منشی`** ("clerk/scribe"); inconsistent with L263 `منسی` and JW Urdu NWT (`منسی`) |
| 448 | `daniel2_4` | Cyrus decrees return | `سائرس کے فرمان واپس آتے ہیں۔` | `سائرس واپسی کا حکم دیتا ہے` | **Inverted syntax:** reads **"Cyrus's decrees come back"** (parsing `decrees` as plural subject + `return` as intransitive verb) |
| 449 | `daniel2_5` | of Jews to Jerusalem | `یروشلم میں یہودیوں کا` | `یہودیوں کی یروشلم واپسی کا` | **Wrong preposition `میں` ("in") & dropped "return"**: reads "of Jews in Jerusalem" |
| 509 | `southern-song_c` | Southern Song | `جنوبی گانا` | `جنوبی سونگ` | **Homonym trap:** translated `Song` dynasty as **`گانا`** ("song/music")! |
| 510 | `northern-song_c` | Northern Song | `شمالی گانا` | `شمالی سونگ` | **Homonym trap:** translated `Song` dynasty as **`گانا`** ("song/music")! |

---

## 2. Severe Google Translate Blunders

| Line | Key | English | Current `text` | Proposed Fix | Issue |
|---:|---|---|---|---|---|
| 11 | `to` | to | `کو` | `تا` *(or `سے`)* | Used in `python/6000.py:396` between two dates (`4000 {to} 3070`); **`کو`** is the dative marker ("to a person"), producing `"4000 کو 3070"` |
| 15 | `69weeks` | Jesus baptized autumn 29 C.E. | `یسوع نے خزاں 29 عیسوی میں بپتسمہ دیا۔` | `یسوع نے خزاں 29 عیسوی میں بپتسمہ لیا` | **Active voice `بپتسمہ دیا`** ("Jesus baptized [someone]") instead of **`بپتسمہ لیا`** ("was baptized") |
| 22 | `timespan_judges2` | Time of the judges | `ججوں کا وقت` | `قضاۃ کا دور` *(or `قاضیوں کا زمانہ`)* | Literal courtroom **`ججوں`** ("court judges") instead of biblical **`قضاۃ`** |
| 25 | `jesus_service` | 3.5 years of Jesus’ service, executed Nisan 14, 33 C.E. | `یسوع کی خدمت کے 3.5 سال، 14 نیسان، 33 عیسوی کو پھانسی دی گئی۔` | `یسوع کی خدمت کے 3.5 سال، 14 نیسان 33 عیسوی کو انہیں سزائے موت دی گئی` | Missing pronoun object (`انہیں`), making it read as if `"3.5 years ... were executed"` |
| 41 | `rome2` | Paul’s second imprisonment in Rome c. 65 C.E., 2 Timothy written, Paul executed | `روم میں پولس کی دوسری قید c. 65 عیسوی، 2 تیمتھیس نے لکھا، پال کو پھانسی دی گئی۔` | `روم میں پولس کی دوسری قید تقریباً 65 عیسوی، 2 تیمتھیس لکھی گئی، پولس کو پھانسی دی گئی` | **Active voice `2 تیمتھیس نے لکھا`** ("2 Timothy wrote [something]"!) + mixed `پولس`/`پال` + raw `c.` |
| 58 | `ransom` | Middle of week “sacrifice to cease” Daniel 9:27 | `ہفتے کے وسط میں "بند ہونے کے لیے قربانی" ڈینیئل 9:27` | `ہفتے کے وسط میں ”قربانی کا موقوف ہونا“ دانی‌ایل 9:27` | Awkward literal `"بند ہونے کے لیے قربانی"` ("sacrifice in order to stop") + English `ڈینیئل` |
| 60 | `columbus` | End of the pre-Columbian period in the Americas 1492 | `امریکہ 1492 میں کولمبیا سے پہلے کے دور کا اختتام` | `امریکہ میں قبل از کولمبس دور کا اختتام 1492` | **Country trap:** `"کولمبیا سے پہلے"` ("before Colombia") + misplaced `"امریکہ 1492 میں"` |
| 74 | `john` | John writes “Revelation” while exiled on Patmos 96-98 C.E. | `جان پیٹرموس 96-98 عیسوی میں جلاوطنی کے دوران "مکاشفہ" لکھتا ہے۔` | `یوحنا پتموس پر جلاوطنی کے دوران 96-98 عیسوی میں ”مکاشفہ“ لکھتے ہیں` | **Garbled island name `"پیٹرموس"`** ("Petrmos") for Patmos + English `جان` (`یوحنا`) + missing `پر` ("on") |
| 81 | `10plagues` | 1513 B.C.E. Egypt receives 10 plagues | `1513 قبل مسیح مصر کو 10 طاعون موصول ہوئیں` | `1513 قبل مسیح مصر پر 10 آفات نازل ہوئیں` | Literal **`موصول ہوئیں`** ("received" like a letter/parcel) for plagues |
| 83 | `affliction` | 400-year affliction (Acts 7:6) – Ishmael 1913 B.C.E. | `400 سال کی سزا (اعمال 7:6) - اسماعیل 1913 قبل مسیح` | `400 سالہ مصیبت (اعمال 7:6) – اسماعیل 1913 قبل مسیح` | Translated `affliction` as **`سزا`** ("punishment"); Acts 7:6 (`jw.org/ur`) uses **`مصیبت`** / **`تکلیف`** |
| 95 | `king_north5` | Russia since 2017 (w20 May) | `روس سے 2017 (w20 مئی)` | `روس 2017 سے (w20 مئی)` | Inverted word order: reads **"From Russia 2017"** instead of **"Russia since 2017"** |
| 99 | `notre-dame` | Notre-Dame de Paris built 1163-1260 | `نوٹری ڈیم ڈی پیرس نے 1163-1260 میں تعمیر کیا۔` | `نوٹرے ڈیم ڈی پیرس 1163-1260 میں تعمیر ہوئی` | **Active voice `نے ... تعمیر کیا`** ("Notre-Dame built [something]") instead of passive |
| 101 | `affliction1` | 400-year affliction | `400 سال کی سزا` | `400 سالہ مصیبت` | Same `سزا` ("punishment") blunder as L83 |
| 158 | `maya_calendar` | Calculated beginning of Maya calendar August 11, 3114 B.C.E. | `مایا کیلنڈر کا حساب کتاب 11 اگست ، 3114 B.C.E.` | `مایا کیلنڈر کا حسابی آغاز 11 اگست 3114 قبل مسیح` | Translated `Calculated beginning` as **`حساب کتاب`** ("accounting/calculations"), dropping `"beginning"` (`آغاز`) + raw `B.C.E.` + space before `،` |
| 159 | `xia-dynasty2` | c. 2070 – c. 1600 B.C.E.; era first alluded to during the Western Zhou period | `c 2070 - سی. 1600 قبل مسیح ؛ ایرا نے مغربی چاؤ دور کے دوران پہلی بار اشارہ کیا` | `تقریباً 2070 – تقریباً 1600 قبل مسیح؛ اس دور کا پہلی بار تذکرہ مغربی ژو دور میں ملتا ہے` | Untranslated **`ایرا`** ("Era") + active voice `"ایرا نے ... اشارہ کیا"` + broken `c` / `سی.` + `چاؤ` |
| 182 | `Seth` | Seth | `سیٹھ` | `سیت` | **Homonym trap:** South Asian merchant title **`سیٹھ`** (`Seth`); JW Urdu NWT: **`سیت`** |
| 206 | `Ehud` | Ehud | `اُحد` | `ایہود` | **Proper-name trap:** Mount **`اُحد`** (Medina) instead of biblical judge **`ایہود`** (`jw.org/ur`) |
| 225 | `Esther` | Esther | `ایسٹر` | `آستر` *(or `استر`)* | Transliterated as **Easter** (`ایسٹر`); JW Urdu NWT: **`آستر`** |
| 243 | `Milcah` | Milcah | `ملکہ` | `ملکہ` *(or `ملکا` — verify NWT)* | Literally means **"Queen"** (`ملکہ`); see `UR-4` |
| 244 | `Lot` | Lot | `لاٹ` | `لوط` | Transliterated English **`Lot`** (`لاٹ` = allotment) instead of **`لوط`** (cf. L102–103 `لوط`) |
| 268 | `Gad` | Gad | `گاڈ` | `جد` | Transliterated as **"God"** (`گاڈ`); JW Urdu NWT: **`جد`** |
| 273 | `Tebah` | Tebah | `طیبہ` | `طباح` *(or `طبح`)* | **Proper-name trap:** Islamic honorific **`طیبہ`** (Medina) instead of Genesis 22:24 **`طباح`** |
| 361 | `Teman_fn` | 13) Temanites: Job 42:7 | `13) تیمانیٹس: نوکری 42: 7` | `13) تیمانی: ایوب 42:7` | **Google Translate trap:** read book of `Job` as **`نوکری`** ("employment/job")! Also raw `-ites` & `42: 7` |
| 452 | `daniel2_8` | Rules over Israel | `اسرائیل پر حکمرانی` | `اسرائیل پر حکومت کرتا ہے` | Noun phrase `"Rule over Israel"` instead of finite verb matching L446/447/451/453 |
| 456 | `daniel2_12` | comes into being | `وجود میں آتا ہے` | `وجود میں آتی ہے` | Masculine **`آتا ہے`** disagrees with feminine subject `عالمی طاقت` ("World Power", L455) |

---

## 3. Untranslated English/Latin, Footnotes (`*_fn`) & Proper Names

### A. Standalone, Historical & Bible Book-Name Entries (57 rows)

| Line | Key | English | Current `text` | Proposed Fix | Issue |
|---:|---|---|---|---|---|
| 23 | `temple2` | 479 years until the temple construction – 1 Kings 6:1 | `ہیکل کی تعمیر تک 479 سال – 1 کنگز 6:1` | `ہیکل کی تعمیر تک 479 سال – 1-سلاطین 6:1` | English book name **`1 کنگز`** |
| 24 | `69weeks2` | 69 weeks to the Messiah – Daniel 9:25 | `مسیحا کے لیے 69 ہفتے – ڈینیل 9:25` | `مسیحا تک 69 ہفتے – دانی‌ایل 9:25` | English **`ڈینیل`** + `کے لیے` ("for") vs `تک` ("to") |
| 53 | `erasmus` | Greek text of Christian Greek Scriptures published by Desiderius Erasmus of Rotterdam 1516 | `عیسائی یونانی صحیفے کا یونانی متن 1516 کے روٹرڈیم کے ڈیسیڈیریئس ایراسمس کے ذریعہ شائع ہوا` | `مسیحی یونانی صحائف کا یونانی متن 1516 میں روٹرڈیم کے ڈیسیڈیریئس ایراسمس نے شائع کیا` | Awkward calque `"1516 کے روٹرڈیم کے ... کے ذریعہ"` |
| 64 | `septuagint` | Septuagint LXX translated | `سیپٹوجینٹ LXX ترجمہ` | `سیپٹواجنٹ (LXX) کا ترجمہ` | Missing `کا` + spelling `سیپٹواجنٹ` |
| 65 | `watchtower` | First issue of “Zion’s Watch Tower and Herald of Christ’s Presence” published in 1879 | `زیونز واچ ٹاور اینڈ ہیرالڈ آف کرائسٹ پریزنس کا پہلا شمارہ 1879 میں شائع ہوا` | `”زیونز واچ ٹاور اینڈ ہیرالڈ آف کرائسٹس پریزنس“ کا پہلا شمارہ 1879 میں شائع ہوا` | Missing quotation marks + `کرائسٹ` possessive `کرائسٹس` |
| 67 | `gilead_school` | Watchtower Bible School of Gilead begins on Monday, February 1, 1943 | `واچ ٹاور بائبل سکول آف گیلاد پیر، فروری 1، 1943 کو شروع ہوا۔` | `واچ ٹاور بائبل اسکول آف گلعاد پیر، 1 فروری 1943 کو شروع ہوا` | English date order `فروری 1،` + `گیلاد` → `گلعاد` |
| 68 | `new_world_translation1` | “New World Translation of the Holy Scriptures” released in Manchester, England on June 18, 1960, reintroduces the name Jehovah in many parts of the Bible | `18 جون، 1960 کو مانچسٹر، انگلستان میں جاری ہونے والی "نیو ورلڈ ٹرانسلیشن آف دی ہولی سکرپچرز" بائبل کے بہت سے حصوں میں یہوواہ نام کو دوبارہ متعارف کراتی ہے۔` | `18 جون 1960 کو مانچسٹر، انگلستان میں جاری ہونے والی ”نیو ورلڈ ٹرانسلیشن آف دی ہولی اسکرپچرز“ بائبل کے کئی حصوں میں یہوواہ کا نام دوبارہ متعارف کراتی ہے` | `اسکرپچرز`, `یہوواہ کا نام`, stray comma after month |
| 69 | `new_world_translation2` | Revised “New World Translation of the Holy Scriptures” released at annual meeting 2013, optimized to be used digitally and online | `نظر ثانی شدہ "نیو ورلڈ ٹرانسلیشن آف دی ہولی سکرپچرز" سالانہ میٹنگ 2013 میں جاری کی گئی، جو ڈیجیٹل اور آن لائن استعمال کرنے کے لیے موزوں ہے۔` | `نظرثانی شدہ ”نیو ورلڈ ٹرانسلیشن آف دی ہولی اسکرپچرز“ 2013 کے سالانہ اجلاس میں جاری کی گئی، جو ڈیجیٹل اور آن لائن استعمال کے لیے موزوں ہے` | Anglicism `میٹنگ` → `اجلاس`; `استعمال کرنے کے لیے موزوں` → `استعمال کے لیے موزوں` |
| 82 | `joseph_sold` | Joseph sold as a slave at the age of 17 – Gen 37:2 | `جوزف کو 17 سال کی عمر میں غلام کے طور پر فروخت کیا گیا - Gen 37:2` | `یوسف کو 17 سال کی عمر میں غلام کے طور پر بیچا گیا – پیدائش 37:2` | English **`جوزف`** & **`Gen`** |
| 84 | `Alexander` | Alexander the Great (Daniel 11:3) | `سکندر اعظم (دانیال 11:3)` | `سکندر اعظم (دانی‌ایل 11:3)` | Standardize `دانی‌ایل` (matching `jw.org/ur`) |
| 85 | `persia` | Cyrus the Great, Cambyses II, Darius I 490 B.C.E., Xerxes I 480 B.C.E. (husband of Esther, Daniel 11:2) | `سائرس دی گریٹ، کیمبیسز II، ڈیریوس اول 490 قبل مسیح، زرکسیز اول 480 بی سی ای (ایسٹر کا شوہر، ڈینیئل 11:2)` | `سائرس اعظم، کمبوجیہ دوم، دارا اول 490 قبل مسیح، زرکسیز اول 480 قبل مسیح (آستر کا شوہر، دانی‌ایل 11:2)` | Untranslated `دی گریٹ`, `II`, `بی سی ای`, **`ایسٹر`** ("Easter"), **`ڈینیئل`** |
| 92 | `king_north2` | Germany with Emperor William I 1871 (v28), 1914 (v29), 1935 (v30b), 1939 (v31a) | `شہنشاہ ولیم اول کے ساتھ جرمنی 1871 (وی 28)، 1914 (وی 29)، 1935 (وی 30 بی)، 1939 (وی 31 اے)` | `شہنشاہ ولیم اول کے ساتھ جرمنی 1871 (آیت 28)، 1914 (آیت 29)، 1935 (آیت 30ب)، 1939 (آیت 31الف)` | Transliterated **`(وی 28)`**, **`بی`**, **`اے`** |
| 94 | `king_north4` | Soviet Union 1945-1991 (Daniel 11:32-39, 40b, 41) | `سوویت یونین 1945-1991 (ڈینیل 11:32-39، 40b، 41)` | `سوویت یونین 1945-1991 (دانی‌ایل 11:32-39، 40ب، 41)` | English **`ڈینیل`** & Latin **`b`** |
| 109 | `Pythagoras` | Pythagoras c. 570 – c. 495 B.C.E. | `Pythagoras c. 570 - سی۔ 495 قبل مسیح` | `فیثاغورث تقریباً 570 – تقریباً 495 قبل مسیح` | Untranslated **`Pythagoras`** + `c.`/`سی۔` |
| 114 | `lachish_letters` | Lachish letters c. 590 B.C.E. | `لکش حروف ج. 590 قبل مسیح` | `لاکیش کے خطوط تقریباً 590 قبل مسیح` | **`حروف`** = alphabet characters instead of **`خطوط`** (letters); `لکش` → `لاکیش`/`لکیش`; `ج.` → `تقریباً` |
| 115 | `lachish_reliefs` | Lachish reliefs c. 681 B.C.E. | `لچش ریلیفز c. 681 قبل مسیح` | `لاکیش کے ابھرے ہوئے نقوش تقریباً 681 قبل مسیح` | Transliterated `لچش ریلیفز` + raw `c.` |
| 117 | `gilgamesh` | Gilgamesh and Aga 𒇽𒆥𒄄𒀀𒀝𒂵 | `Gilgamesh and Aga 𒇽𒆥𒄄𒀀𒀝𒂵` | `گلگامیش اور آگا 𒇽𒆥𒄄𒀀𒀝𒂵` | Untranslated **`Gilgamesh and Aga`** (preserve cuneiform) |
| 118 | `epic_gilgamesh` | Epic of Gilgamesh (Sîn-lēqi-unninni) | `گلگامیش کا مہاکاوی (Sîn-lēqi-unninni)` | `گلگامیش کی رزمیہ داستان (سِن-لیقی-اُنِنّی)` | Untranslated Latin **`(Sîn-lēqi-unninni)`** |
| 122 | `qin-dynasty` | Qin 221-207 B.C.E. | `کن 221-207 قبل مسیح` | `چن 221-207 قبل مسیح` | English phonetic `کن` instead of `چن` |
| 127 | `wu-zhou` | 690-705 Wu Zhou | `690-705 وو زو` | `690-705 وو ژو` | Standard Urdu pinyin `وو ژو` |
| 129 | `gonghe` | Gonghe Regency 841-828 B.C.E. | `گونگے ریجنسی 841-828 قبل مسیح` | `گونگھے ریجنسی 841-828 قبل مسیح` | `گونگے` means "mute/dumb" in Urdu! Use `گونگھے` |
| 132 | `Angloamerica2` | The Anglo-American World Power is symbolized by the feet of iron mixed with clay in the prophecy in Daniel 2:33, 41-43 | `ڈینیئل 2:33، 41-43 میں پیشینگوئی میں اینگلو امریکن کو مٹی کے ساتھ ملے ہوئے لوہے کے پاؤں سے نشان زد کیا گیا ہے۔` | `دانی‌ایل 2:33، 41-43 کی پیشینگوئی میں اینگلو امریکی عالمی طاقت کی علامت لوہے اور مٹی سے ملے ہوئے پاؤں ہیں` | Missing **`عالمی طاقت`** ("World Power") + English **`ڈینیئل`** |
| 139 | `armageddon` | Battle of Armageddon (Revelation 16:14, 16; Isaiah 13:9; 2 Peter 3:12) | `آرماجیڈون کی جنگ (مکاشفہ 16:14، 16؛ یسعیاہ 13:9؛ 2 پیٹر 3:12)` | `ہرمجدون کی جنگ (مکاشفہ 16:14، 16؛ یسعیاہ 13:9؛ 2-پطرس 3:12)` | English **`2 پیٹر`** (`2-پطرس`) + `آرماجیڈون` vs JW `ہرمجدون` |
| 149 | `Dionysius_Exiguus` | Dionysius Exiguus, inventor of Anno Domini | `Dionysius Exiguus، Anno Domini کا موجد` | `ڈائیونیسیئس ایکزیگوؤس، اینو ڈومینی (عیسوی سن) کا موجد` | Untranslated Latin **`Dionysius Exiguus`**, **`Anno Domini`** |
| 151 | `ur3` | Ur III Dynasty 𒋀𒀕𒆠 | `Ur III dynasty 𒋀𒀕𒆠` | `اُر سوم خاندان 𒋀𒀕𒆠` | Untranslated **`Ur III dynasty`** (preserve cuneiform) |
| 152 | `hammurabi` | Hammurabi 𒄩𒄠𒈬𒊏𒁉 | `Hammurabi 𒄩𒄠𒈬𒊏𒁉` | `حمورابی 𒄩𒄠𒈬𒊏𒁉` | Untranslated **`Hammurabi`** (preserve cuneiform) |
| 160 | `xia-dynasty2_c` | Xia dynasty in China | `چین میں ژیا خاندان` | `چین میں شیا خاندان` | Standard Urdu `شیا خاندان` (consistent with L511) |
| 162 | `joseph_jacob_reunited` | Joseph and Jacob reunited in Egypt – 1728 B.C.E. (Gen 45:11; 47:9) | `جوزف اور جیکب نے مصر میں دوبارہ اتحاد کیا - 1728 B.C.E. (جنرل 45:11 ؛ 47: 9)` | `یوسف اور یعقوب مصر میں دوبارہ ملے – 1728 قبل مسیح (پیدائش 45:11؛ 47:9)` | **`جوزف`**, **`جیکب`**, **`B.C.E.`**, **`جنرل`** ("General" for `Gen`!), `47: 9` |
| 163 | `king_south_light_c` | King of the South from Daniel 11 | `ڈینیئل 11 سے جنوب کا بادشاہ` | `دانی‌ایل 11 سے جنوب کا بادشاہ` | English **`ڈینیئل`** |
| 164 | `king_north_light_c` | King of the North from Daniel 11 | `ڈینیئل 11 سے شمال کا بادشاہ` | `دانی‌ایل 11 سے شمال کا بادشاہ` | English **`ڈینیئل`** |
| 165 | `daniel2_iron_c` | Iron legs from Daniel 2 | `ڈینیئل 2 سے لوہے کی ٹانگیں` | `دانی‌ایل 2 سے لوہے کی ٹانگیں` | English **`ڈینیئل`** |
| 167 | `nguyen_dynasty_c` | Nguyễn | `nguyễn` | `نگوین` | Untranslated lowercase **`nguyễn`** |
| 168 | `edo_c` | Edo period in Japan | `جاپان میں ایڈو پیریڈ` | `جاپان میں ایڈو دور` | English **`پیریڈ`** ("period") |
| 172 | `vandals` | Kingdom of the Vandals and Alans 435 – 534 | `وینڈلز اور الانز کی بادشاہی 435 - 534` | `وینڈلز اور ایلنز کی بادشاہی 435 – 534` | Minor: `الانز`/`ایلنز` + spacing |
| 174 | `francia_c` | Kingdom of the Franks | `فرانک کی بادشاہی` | `فرینکس کی بادشاہی` | Singular `فرانک` ("Frank") → plural `فرینکس` |
| 179 | `tribulation` | The Great Tribulation (Mark 13:19; Daniel 12:1; Matt 24:21, 22) | `بڑی مصیبت (مرقس 13:19؛ ڈینیل 12:1؛ میٹ 24:21، 22)` | `بڑی مصیبت (مرقس 13:19؛ دانی‌ایل 12:1؛ متی 24:21، 22)` | English **`ڈینیل`** & **`میٹ`** (`Matt`) |
| 270 | `Milcah1` | Uz, Buz, Kemuel, | `Uz، Buz، Kemuel،` | `عُوض، بوز، قموئیل،` | Untranslated English **`Uz, Buz, Kemuel`** |
| 299 | `Adbeel_Mibsam` | Adbeel, Mibsam | `اڈبل ، Mibsam` | `ادبایل، مبسام` | Untranslated **`Mibsam`** + stray space before `،` |
| 318 | `Heth` | Heth | `Heth` | `حت` *(or `حث`)* | Untranslated **`Heth`** |
| 322 | `Hivite` | Hivite | `Hivite` | `حوی` | Untranslated **`Hivite`** |
| 333 | `Asshur` | Asshur | `Asshur` | `اشور` *(or `آشور`)* | Untranslated **`Asshur`** |
| 334 | `Lud` | Lud | `LUD` | `لود` | Untranslated uppercase **`LUD`** |
| 403 | `Jeroboam2` | Jeroboam II | `یروبعام II` | `یربعام دوم` | Latin Roman numeral **`II`** + `یروبعام` → `یربعام` |
| 504 | `oxyrhynchus` | Oxyrhynchus Papyri | `Oxyrhynchus Papyri` | `آکسی رنکس پیپائری` | Untranslated **`Oxyrhynchus Papyri`** |
| 505 | `p52` | Papyrus P52 | `پیپائرس پی 52` | `پیپائرس P52` | Transliterated **`پی 52`** |
| 506 | `qing-dynasty_c` | Qing dynasty | `قنگ خاندان` | `چنگ خاندان` | Standard Urdu pinyin `چنگ` |
| 511 | `western-xia_c` | Western Xia | `مغربی زیا` | `مغربی شیا` | Standard Urdu `شیا` (consistent with L160) |
| 516 | `western-zhou_c` | Western Zhou | `مغربی چاؤ` | `مغربی ژو` | Standard Urdu pinyin `ژو` (consistent with L127 `وو ژو` / L159) |
| 517 | `eastern-zhou_c` | Eastern Zhou | `مشرقی چاؤ` | `مشرقی ژو` | Standard Urdu pinyin `ژو` |
| 530 | `Teotihuacan_c` | Teotihuacan | `Teotihuacan` | `تیوتیواکان` | Untranslated **`Teotihuacan`** |
| 534 | `wulfila` | Wulfila Bible | `ولفلا بائبل` | `وولفیلا بائبل` | Vowel spelling `ولفیلا` / `وولفیلا` |
| 535 | `tran_dynasty_c` | Trần dynasty | `ٹرن خاندان` | `تران خاندان` | Standard Urdu `تران خاندان` |
| 536 | `le_dynasty_c` | Lê dynasty | `Lê خاندان` | `لے خاندان` | Untranslated **`Lê`** |
| 537 | `revival_le_dynasty_c` | Trịnh lords and Nguyễn lords | `trịnh لارڈز اور nguyễn لارڈز` | `ترنہ لارڈز اور نگوین لارڈز` | Untranslated lowercase **`trịnh`** & **`nguyễn`** |
| 538 | `seljuk_empire_c` | Seljuk Empire | `سلجوک سلطنت` | `سلجوق سلطنت` | Standard Urdu **`سلجوق`** |
| 539 | `vandals_c` | Vandals | `وانڈلز` | `وینڈلز` | Consistent with L172 `وینڈلز` |
| 540 | `lombard_c` | Lombard Kingdom | `لومبارڈ کنگڈم` | `لومبارڈ بادشاہت` | English **`کنگڈم`** ("Kingdom") |

### B. Footnotes Cluster (L349–L369 — 20 rows here, plus L361 in §2)

Every single footnote contains raw English `-ite`/`-an` demonyms, untranslated English Bible book names (`جوشوا`, `2 کنگز`, `نمبر`, `ججز`, `نوکری`, `عذرا`, `1 تاریخ`, `ہوسیہ`, `زکریا`), Urdu oblique plural nouns without postpositions (`کنعانیوں`, `اسوریوں`, `سڈونیوں`), and/or malformed spaces inside verse references (`13: 3`) and before Urdu commas (`3 ، 4`):

| Line | Key | Current `text` | Proposed Fix | Issues |
|---:|---|---|---|---|
| 349 | `Ham_fn` | `1) مصری: زبور 105: 23` | `1) مصری: زبور 105:23` | Stray space `105: 23` |
| 350 | `Canaan_fn` | `2) کنعانیوں: جوشوا 13: 3` | `2) کنعانی: یشوع 13:3` | Oblique `کنعانیوں`; English `جوشوا`; `13: 3` |
| 351 | `Aram_fn` | `3) ارمینز: ہوسیہ 12:12` | `3) ارامی: ہوسیع 12:12` | English **`ارمینز`**; spelling `ہوسیع` |
| 352 | `Elam_fn` | `4) ایلامائٹس: عذرا 4: 9` | `4) عیلامی: عزرا 4:9` | English **`ایلامائٹس`**; `عزرا`; `4: 9` |
| 353 | `Asshur_fn` | `5) اسوریوں: حزقی ایل 27:23` | `5) اشوری: حزقی‌ایل 27:23` | Oblique `اسوریوں`; `حزقی‌ایل` |
| 354 | `Casluh_fn` | `6) فلسٹائنز: 1 تاریخ 1: 12` | `6) فلستی: 1-تواریخ 1:12` | English **`فلسٹائنز`**; singular `تاریخ` instead of `تواریخ`; `1: 12` |
| 355 | `Cush_fn` | `7) ایتھوپیا [کشائٹ]: 2 کنگز 19: 9` | `7) حبشی [کوشی]: 2-سلاطین 19:9` | Country `ایتھوپیا` + English `کشائٹ` + English `2 کنگز` + `19: 9` |
| 356 | `Edom_fn` | `8) ایڈومائٹس: نمبر 20: 14-17` | `8) ادومی: گنتی 20:14-17` | English **`ایڈومائٹس`** + **`نمبر`** ("Numbers") + `20: 14-17` |
| 357 | `Moab_fn` | `9) موآبائٹس: استثنا 23: 3 ، 4` | `9) موآبی: استثنا 23:3، 4` | English **`موآبائٹس`** + `23: 3 ، 4` |
| 358 | `Ammon_fn` | `10) امونائٹس: جوشوا 12: 2` | `10) عمونی: یشوع 12:2` | English **`امونائٹس`** + **`جوشوا`** + `12: 2` |
| 359 | `Midian_fn` | `11) مڈیانیٹس: نمبر 31: 2 ، 3` | `11) مدیانی: گنتی 31:2، 3` | English **`مڈیانیٹس`** + **`نمبر`** + `31: 2 ، 3` |
| 360 | `Amalek_fn` | `12) امالائکائٹس: 1 سموئیل 15: 2` | `12) عمالیقی: 1-سموئیل 15:2` | English **`امالائکائٹس`** + `15: 2` |
| 362 | `Sidon_fn` | `14) سڈونیوں: زکریا 9: 2` | `14) صیدونی: زکریاہ 9:2` | Oblique `سڈونیوں` + `زکریاہ` + `9: 2` |
| 363 | `Heth_fn` | `15) ہیٹائٹس: پیدائش 15:20` | `15) حتی: پیدائش 15:20` | English **`ہیٹائٹس`** |
| 364 | `Jebusite_fn` | `16) جیبسائٹس: جوشوا 15:63` | `16) یبوسی: یشوع 15:63` | English **`جیبسائٹس`** + **`جوشوا`** |
| 365 | `Judith` | `جوڈتھ؟` | `یہودیت؟` | English phonetic `جوڈتھ؟` → Urdu Bible `یہودیت؟` |
| 366 | `Lud_fn` | `17) لیڈینز: 1 تاریخ 1:17` | `17) لودی: 1-تواریخ 1:17` *(or `لیدی`)* | English **`لیڈینز`** + singular `تاریخ` |
| 367 | `Ishmael_fn` | `18) اسماعیلائٹس: پیدائش 37:27` | `18) اسمعیلی: پیدائش 37:27` *(or `اسماعیلی`)* | English **`اسماعیلائٹس`** |
| 368 | `Amorite_fn` | `19) امورائٹس: ججز 6: 10` | `19) اموری: قضاۃ 6:10` | English **`امورائٹس`** + **`ججز`** + `6: 10` |
| 369 | `Hivite_fn` | `20) HIVITES [Gibeon]: جوشوا 9: 3 ، 7` | `20) حوی [جبعون]: یشوع 9:3، 7` | Untranslated **`HIVITES [Gibeon]`** + **`جوشوا`** + `9: 3 ، 7` |

### C. Biblical Proper Names in Judges, Kings, Prophets & Genealogies (148 rows)

Across `L184–L434`, 148 active rows use English phonetic transliterations, raw `-ite` suffixes, or stray spacing/punctuation instead of standard JW Urdu NWT / Urdu Bible forms:

- **Core Patriarchs, Judges, Kings & Prophets (high priority):**
  - `Jacob` (L202: `جیکب` → **`یعقوب`**), `Jacob2` (L237: `جیکب/` → **`یعقوب/`**), `Israel` (L238: `اسرا ییل` → **`اسرائیل`**, internal space!), `Joseph` (L203: `جوزف` → **`یوسف`**), `David` (L219: `ڈیوڈ` → **`داؤد`**), `joshua2` (L228: `جوشوا` → **`یشوع`**), `Job` (L226: `جاب` → **`ایوب`**), `Samson` (L216: `سیمسن` → **`شمشون`**), `Ruth` (L222: `روتھ` → **`روت`**), `Ezra` (L223: `عذرا` → **`عزرا`**), `Cain` (L370: `کین` → **`قائن`**), `Tubal-cain` (L378: `ٹیوبل کین` → **`توبل قائن`**).
  - `Shem` (L191: `شیم` → **`سم`**), `Ham` (L315: `ہام` → **`حام`**), `Japheth` (L332: `جیفیتھ` → **`یافت`**), `Levi` (L255: `لیوی` → **`لاوی`**), `Dan` (L266: `ڈین` → **`دان`**), `Asher` (L269: `عاشر` → **`آشر`**).
  - `Othniel` (L205: `اوتھنیل` → **`غتنی‌ایل`** / `عتنی‌ایل`), `Shamgar` (L207: `شمگار` → **`شمجر`**), `Gideon` (L209: `جدون` → **`جدعون`**), `Tola` (L210: `تولہ` → **`تولع`**), `Jair` (L211: `جیر` → **`یائیر`**), `Jephthah` (L212: `افتاح` → **`یفتاح`**), `Ibzan` (L213: `ابزان` → **`ابصان`**).
  - `Haggai` (L235: `ہاگئی` → **`حجّی`**), `Elisha` (L405: `الیشا` → **`الیشع`**), `Jonah` (L406: `یونس` → **`یُوناہ`** / `یونس`), `Amos` (L407: `آموس` → **`عاموس`**), `Joel` (L408: `جوئل` → **`یُوایل`**), `Nahum` (L429: `نہم` → **`ناحوم`**), `Habakkuk` (L431: `حبقوک` → **`حبقّوق`**), `Daniel` (L432: `دانیال` → **`دانی‌ایل`**), `Ezekiel` (L433: `حزقیل` → **`حزقی‌ایل`**), `Obadiah` (L434: `عبادیہ` → **`عبدیاہ`**).
  - `Hoshea` (L424: `ہوشیا۔` → **`ہوشع`**, stray `۔`!), `Hosea` (L425: `ہوسیا۔` → **`ہوسیع`**, stray `۔`!).
  - `Rehoboam`/`Jeroboam` (L390 `یروبعام` → **`یربعام`**), `Abijah` (L381 `ابیہہ (ابیجام)` → **`ابیاہ (ابیم)`**), `Athaliah` (L386 `ملکہ اتھلیاہ` → **`ملکہ عتلیاہ`**), `Amaziah` (L388 `امازیہ` → **`امصیاہ`**), `Uzziah` (L389 `عزیہ (عزیریہ)` → **`عزیاہ (عزریاہ)`**), `Nadab` (L391 `نداب` → **`ناداب`**), `Baasha` (L392 `باشا` → **`بعشا`**), `Ahab` (L397 `احاب` → **`اخی‌اب`**), `Jehoahaz2`/`JehoahazJehoash`/`Jehoahaz` (L400 `جیوآہاز` → **`یہوآحاز`**, L401 `جیوآحز اور یوآس` → **`یہوآحاز اور یہوآش`**, L415 `یہوہاز` → **`یہوآحاز`**), `Jotham` (L409 `جوتھم` → **`یوتام`**), `Ahaz` (L410 `آہز` → **`آحز`**), `Amon` (L413 `امون` → **`آمون`**), `Jehoiakim` (L416 `یہویاکیم` → **`یہویاقیم`**), `Jehoiachin` (L417 `یہویاچین` → **`یہویاکین`**), `Zedekiah` (L418 `صدقیہ` → **`صدقیاہ`**), `Zechariah` (L419 `زکریا` → **`زکریاہ`**), `Shallum` (L420 `شالم` → **`شلوم`**), `Menahem` (L421 `مینہیم` → **`منحم`**), `Pekahiah` (L422 `پیکاہیا` → **`فقحیاہ`**), `Pekah` (L423 `پیکاہ` → **`فقح`**).
- **Roman Emperors & Officials (L231–L234):** `Tiberius` (L231: `ٹائبیریئس` → `تیبریس` / `طیبریوس`), `Claudius` (L232: `کلاڈیوس` → `کلودیوس`), `jehoiada` (L234: `یہوئیدا` → `یہویدع`).
- **Canaanite Tribes & Genesis 10 (`-ite` suffixes & phonetic spellings):**
  - L319–L321, L323–L327: `Jebusite` (`جیبسائٹ` → **`یبوسی`**), `Amorite` (`امورائٹ` → **`اموری`**), `Girgashite` (`گرگشائٹ` → **`جرجاشی`** / `جرگاشی`), `Arkite` (`آرکائٹ` → **`عرقی`**), `Sinite` (`سینائٹ` → **`سینی`**), `Arvadite` (`اروڈائٹ` → **`اروادی`**), `Zemarite` (`زیمرائٹ` → **`صماری`**), `Hamathite` (`حماتھائٹ` → **`حماتی`**).
  - L317 `Sidon` (`سیڈن` → **`صیدون`**), L328 `Cush` (`کش` → **`کوش`**), L329 `Nimrod` (`نمروڈ` → **`نمرود`**), L330 `Mizraim` (`میزریم` → **`مصرائیم`**), L331 `Casluh` (`کاسلوہ` → **`کسلوح`**), L335 `Aram` (`ارم` → **`ارام`**), L336 `Elam` (`ایلم` → **`عیلام`**), L337 `Joktan` (`جوکٹن` → **`یقطان`**), L339–L342, L344–L348 (`شیلف` → `شالف`, `ہزرماریتھ` → **`حضرموت`**, `جیرہ` → `یرح`, `ہڈورام` → `ہدورام`, `ڈیکلہ ، اوبل` → `دقلہ، عوبال`, `ابیمیل` → `ابیمائیل`, `شیبہ ، اوفر` → `شبا، اوفیر`, `حولہ` → `حویلہ`, `جاباب` → `یوباب`).
- **Genesis 5/11/22/25/35/36 & Cain Genealogies (remaining 57 rows):**
  - L184–L186, L188–L189, L192–L197, L199: `کینان` → `قینان`, `مہلالیل` → `مہلل‌ایل`, `جیرڈ` → **`یارد`**, `میتھوسیلہ` → **`متوسلح`**, `لامچ` → **`لمک`**, `ارپچشاد` → **`ارفکشاد`**, `شیلہ` → `سالح`, `ایبر` → **`عبر`**, `پیلگ` → `فلج`, `ریو` → `رعو`, `سرگ` → `سروج`, `تیراہ` → **`تارح`**.
  - L241, L245–L247, L249, L251, L253, L257: `حران` → `ہاران`, `بن امّی (امون)` → `بن عمی (عمون)`, `بیتوئیل` → `بتوئیل`, `ریبقہ` → `ربقہ`, `لیہ` → `لیاہ`, `بلحہ` → `بلہاہ`, `روبین` → `روبن`, `اساچار` → `یساکار`.
  - L271–L272, L274–L285, L288–L291, L293–L298, L300, L303–L311, L313, L372–L377, L379: `چیسڈ، ہازو،` → `کسد، حزو،`, `پلداش، جدلاف` → `فلداش، یدلف`, `گہم` → `جحم`, `طہاش` → `تحش`, `ماکہ` → `معکہ`, `مہالتھ/` → `محلت/`, `بیسمتھ` → `بسمت`, `ریوئل` → `رعوئیل`, `نہات` → `نحت`, `زیرہ` → `زرح`, `شمامہ` → `شمہ`, `مزاہ` → `مزہ`, `اداہ` → `عدہ`, `الیفاز` → `الیفز`, `زیفو` → `صفو`, `کنیز` → `قنز`, `کورہ` → `قورح`, `کورہ ، گاتم` → `قورح، جتام`, `اوہولیبامہ` → `اہلی بامہ`, `جیوش` → `یعوش`, `جالم` → `یعلام`, `نیبوتھ` → `نبایوت`, `کیدار` → `قیدار`, `مشمہ` → `مشماع`, `دوماہ ، ماسا` → `دومہ، مسا` (stray space before `،`), `جیٹور` → `یطور`, `نافش` → `نفیش`, `کیڈیمہ` → `قدمہ`, `کیتورہ` → `قطورہ`, `زیمران` → `زمران`, `جوکشن` → `یقشان`, `میڈان` → `مدان`, `مڈیان` → `مدیان`, `ایشبک` → `یشباق`, `ٹمنا` → `تمنع`, `آئرڈ` → `عیراد`, `میہوجیل` → `محویائیل`, `میتھوشیل` → `متوشائیل`, `جبل` → `یابل`, `جوبل` → `یوبال`, `زللہ` → `زلہ`, `نامہ` → `نعمہ`.

---

## 4. Era Markers, Circa Abbreviations, Verse Markers & JW NWT Consistency

### A. Era Markers (`قبل مسیح` / `عیسوی` vs. JW `ق‌م` vs. `بی سی ای` / `سی۔ای۔`)
The CSV currently mixes **4 incompatible era conventions**:
1. **Transliterated English acronyms** on `checked=True` rows `L5` (`BCE` → `بی سی ای`) and `L6` (`CE` → `سی۔ای۔`), plus `L85` (`480 بی سی ای`, mixing `قبل مسیح` and `بی سی ای` in the same row!).
2. **Raw English/Latin** (`B.C.E.`, `BC`, `AD`) on `L73` (`AD 1008`), `L88` (`31 B.C.E.`), `L130` (`BC`), `L158` (`3114 B.C.E.`), `L161` (`32 B.C.E.`), `L162` (`1728 B.C.E.`), `L467` (`1943 - 1513 B.C.E.`).
3. **Full Urdu** **`قبل مسیح`** and **`عیسوی`** across ~45 active rows (e.g., `L13–L49`, `L74–L83`, `L105–L129`, `L457–L463`, `L466`, `L468–L470`).
4. **Spurious `عیسوی` added** where `english` has no era marker on `L30` (`1914-1918 عیسوی`), `L31` (`1939-1945 عیسوی`), `L77` (`570-632 عیسوی`), and `L145` (`1206 - 1294 عیسوی`).

*(Note: On `jw.org/ur`, JW Urdu publications use **`قبل‌ازمسیح`** / compact **`ق‌م`** (with ZWNJ) and **`عیسوی`**; see `UR-2`.)*

### B. Circa (`c.`) & Verse (`(v5)`) Standardization
Across **25 active rows**, English `c.` is fractured into **7 broken variants**:
- Raw `c.`: `L36`, `L39`, `L41`, `L76`, `L109`, `L115`, `L130`, `L148`.
- Bare `c`: `L120`, `L121`, `L159`, `L173`.
- Transliterated `سی۔` / `سی.` / `سی`: `L35` (**misplaced before `برناباس`** instead of before `47-48`!), `L51`, `L106`, `L108`, `L109`, `L110`, `L111`, `L112`, `L159`, `L166`, `L171`.
- Arabic/Persian `ج.`: `L37`, `L77`, `L106`, `L110`, `L111`, `L112`, `L114`, `L116`.
- Completely dropped: `L38` (`52-56`), `L40` (`59-61`), `L75` (`563-483`), `L78` (`551-479`), `L108` (second `c.` before `170`).
- **Proposed:** Standardize all circa markers (and restore dropped ones) to **`تقریباً`** (or compact **`ت.`**; see `UR-3`), and move misplaced `سی۔` on `L35` (`missionary1`) from before `برناباس` to before `47-48`.
- **Verse markers** (`L86`, `L88`, `L92`): Standardize `(v5)`, `(v10)`, `(v11, 12)`, `(وی 28)`, etc. to **`(آیت 5)`**, **`(آیت 10)`**, **`(آیت 11، 12)`**, **`(آیت 28)`**, **`(آیت 30ب)`**, **`(آیت 31الف)`**.

---

## 5. Grammar, Capitalization, Punctuation & Typography Cleanup

| Line | Key | Current `text` | Proposed Fix | Issue |
|---:|---|---|---|---|
| 3 | `pdf_title` | `6000 سال انسانی تاریخ کا تصور` | `6,000 سال کی انسانی تاریخ — ایک ٹائم لائن` | `کا تصور` ("concept") instead of `— ایک ٹائم لائن` ("— A Timeline") |
| 12 | `Deluge` | `سیلاب` | `طوفانِ نوح` | Generic flood (`سیلاب`) → biblical **`طوفانِ نوح`** |
| 44 | `event_destruction_samaria` | `سامریہ کی تباہی 740 قبل مسیح اسوری کی طرف سے` | `740 قبل مسیح میں اسوریہ کے ہاتھوں سامریہ کی تباہی` | Awkward `اسوری کی طرف سے` |
| 45 | `event_destruction_jerusalem1` | `یروشلم کی تباہی 607 قبل مسیح بابل کی طرف سے، سلطنت کی تقسیم کے 390 سال بعد (حزقی ایل 4:5)` | `607 قبل مسیح میں بابل کے ہاتھوں یروشلم کی تباہی، سلطنت کی تقسیم کے 390 سال بعد (حزقی‌ایل 4:5)` | `بابل کی طرف سے` → `بابل کے ہاتھوں` + `حزقی‌ایل` |
| 47 | `event_jerusalem_rebuilt` | `یروشلم کی دیوار 455 قبل مسیح میں دوبارہ تعمیر کی گئی۔` | `یروشلم کی دیوار 455 قبل مسیح میں دوبارہ تعمیر کی گئی` | Stray trailing `۔` (inconsistent with L42–L46) |
| 48 | `event_destruction_jerusalem2` | `یروشلم کی تباہی 70 عیسوی میں روم کے ذریعے ٹائٹس کے تحت` | `70 عیسوی میں ٹائٹس کے ماتحت روم کے ہاتھوں یروشلم کی تباہی` | Calque `"روم کے ذریعے ٹائٹس کے تحت"` |
| 55 | `tyndale` | `ٹنڈیل 1536 کا انگریزی بائبل ترجمہ` | `1536 میں ٹنڈیل کا انگریزی بائبل ترجمہ` | Word order `"ٹنڈیل 1536 کا"` |
| 57 | `69weeks3` | `یسوع 29 عیسوی میں اپنی خدمت شروع کرتا ہے (لوقا 3:1، 21)` | `یسوع 29 عیسوی میں اپنی خدمت شروع کرتے ہیں (لوقا 3:1، 21)` | Non-honorific singular verb `کرتا ہے` for `یسوع` |
| 59 | `cornelius` | `کارنیلیس نے 36 عیسوی میں 70 ہفتوں کے آخر میں (دانیال 9:24) بپتسمہ لیا۔` | `کورنیلیئس نے 36 عیسوی میں 70 ہفتوں کے آخر میں (دانی‌ایل 9:24) بپتسمہ لیا` | `کارنیلیس` → `کورنیلیئس`, `دانی‌ایل`, stray `۔` |
| 62 | `tischendorf` | `ٹیشینڈورف نے 1844 میں چوتھی صدی سے کوڈیکس سینائیٹکس دریافت کیا۔` | `ٹیشینڈورف نے 1844 میں چوتھی صدی کا کوڈیکس سینائیٹیکس دریافت کیا` | Calque `چوتھی صدی سے` ("from 4th c.") → `چوتھی صدی کا` |
| 71 | `codex_sinaiticus` | `کوڈیکس سینائیٹکس لکھا گیا ہے` | `کوڈیکس سینائیٹیکس لکھا گیا` | Unnecessary present perfect `ہے` (matches L72) |
| 72 | `codex_vaticanus` | `کوڈیکس ویٹیکنس لکھا` | `کوڈیکس ویٹیکنس لکھا گیا` | Missing passive auxiliary **`گیا`** (reads active "Codex Vaticanus wrote") |
| 138 | `anointed` | `بادشاہی حکمرانوں کا اجتماع (متی 24:31؛ 1 کرنتھیوں 15:50-53؛ 1 تھیسالونیکیوں 4:15-17)` | `بادشاہت کے حکمرانوں کا اجتماع (متی 24:31؛ 1-کرنتھیوں 15:50-53؛ 1-تھسلنیکیوں 4:15-17)` | Spelling `تھیسالونیکیوں` inconsistent with L135 `تھسلنیکیوں` |
| 141 | `great_crowd` | `ایک بڑی بھیڑ آرماجیڈون سے بچ گئی (مکاشفہ 7:9، 14؛ زبور 37:9-11)` | `ایک بڑی بھیڑ ہرمجدون سے بچ نکلے گی (مکاشفہ 7:9، 14؛ زبور 37:9-11)` | Past tense `بچ گئی` for future event + `ہرمجدون` |
| 144 | `holy_roman_empire_c` | `مقدس رومن سلطنت - 1512 کے بعد جرمن قوم کی مقدس رومن سلطنت` | `مقدس رومی سلطنت – 1512 کے بعد جرمن قوم کی مقدس رومی سلطنت کے نام سے معروف` | Missing `"known as"` + `رومن` → `رومی` |
| 157 | `430years_c` | `430 سال: خروج 12:41 ، گلتیوں 3: 17` | `430 سال: خروج 12:41، گلتیوں 3:17` | Stray spaces before `،` and in `3: 17` |
| 175 | `100_years_war` | `سو سال ’جنگ 1337 - 1453` | `سو سالہ جنگ 1337 – 1453` | Stray English apostrophe `’` instead of `سو سالہ جنگ` |
| 180 | `timeline_created` | `یہ ٹائم لائن 2023 میں بنائی گئی تھی، جو انسانی تاریخ کا گرم ترین سال اور گزشتہ 125,000 سال تھا۔` | `یہ ٹائم لائن 2023 میں بنائی گئی، جو انسانی تاریخ اور گزشتہ 125,000 سالوں کا گرم ترین سال تھا` | Garbled phrasing `"تاریخ کا گرم ترین سال اور گزشتہ 125,000 سال تھا"` |
| 441 | `Medopersia_c` | `میڈو فارس` | `مادی و فارس` *(or `ماد و فارس`)* | Hybrid `میڈو فارس` → JW Urdu NWT `مادی و فارس` / `ماد و فارس` |
| 446 | `daniel2_2` | `یروشلم کو تباہ کرتا ہے۔` | `یروشلم کو تباہ کرتا ہے` | Stray trailing `۔` on chart fragment |
| 447 | `daniel2_3` | `بابل کو فتح کرتا ہے۔` | `بابل کو فتح کرتا ہے` | Stray trailing `۔` on chart fragment |
| 451 | `daniel2_7` | `فارس کو فتح کرتا ہے۔` | `فارس کو فتح کرتا ہے` | Stray trailing `۔` on chart fragment |
| 453 | `daniel2_9` | `یروشلم کو تباہ کرتا ہے۔` | `یروشلم کو تباہ کرتا ہے` | Stray trailing `۔` on chart fragment |
| 455 | `daniel2_11` | `اینگلو امریکن ورلڈ پاور` | `اینگلو امریکی عالمی طاقت` | Anglicism `ورلڈ پاور` → `عالمی طاقت` (matching L90) |
| 503 | `nicaea1` | `نیکیہ کی پہلی کونسل` | `نیقیہ کی پہلی کونسل` | Standard Urdu spelling `نیقیہ` |

---

## Questions Before Applying Changes

- **UR-1**: Apply all unambiguous fixes in Sections 1–3 and 5 (strip `\u200b\u200b` on L135, restore Deborah & Jael on L208, fix homonym traps `Asa`/`Elah`/`Manasseh`/`Seth`/`Ehud`/`Esther`/`Lot`/`Gad`/`Tebah`/`Job` and `Southern/Northern Song`, fix doctrinal/syntax inversions on L14/L15/L29/L41/L96/L99/L136/L448/L449, translate untranslated English/Latin entries and all 20 footnotes, fix `to` L11 → `تا`/`سے`, and preserve the intentional SOV empty `became_king` L50 + `age_kings` L19)?
- **UR-2**: Standardize all era markers — including `checked=True` `L5` (`بی سی ای`), `L6` (`سی۔ای۔`), and `L457–L463`, plus raw `B.C.E.`/`BC`/`AD` in L73, L85, L88, L130, L158, L161, L162, L467 — to full Urdu **`قبل مسیح` / `عیسوی`** (already used in ~45 active rows) or compact JW Urdu NWT **`ق‌م` (`ق\u200cم`) / `عیسوی`**? Also, should `L30` (`ww1`), `L31` (`ww2`), `L77` (`mohammed`), and `L145` (`mongol_empire`) drop their added `عیسوی` to match the English source?
- **UR-3**: Standardize all circa markers (`c.`, `c`, `سی۔`, `سی.`, `سی`, `ج.`, and dropped `c.` on L38/L40/L75/L78/L108) to full **`تقریباً`** or compact **`ت.`** (fixing misplaced `سی۔` on L35), and standardize English verse markers (`(v5)`, `(وی 28)`, etc. in L86, L88, L92) to **`(آیت 5)`**?
- **UR-4**: Confirm JW Urdu NWT naming conventions (`jw.org/ur`): keep **`یسوع`** (rather than `عیسیٰ`), standardize **`دانی‌ایل`** / **`حزقی‌ایل`** (with ZWNJ, matching `jw.org/ur`) vs. `دانیال`/`حزقیل`, **`ہرمجدون`** vs. `آرماجیڈون`, **`عزرا`** vs. `عذرا`, **`یُوایل`** vs. `جوئل`, and standard Urdu Bible / NWT spellings for the 148 Genesis/Judges/Kings/Prophets names (including `Milcah` L243 `ملکہ` vs. `ملکا`)?
