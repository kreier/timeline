# Audit & Proposed Fixes for `db/dictionary_ar.csv` (Branch `6.12`)

## Applied Status (2026-12-07, branch 6.12)

- **Status:** Applied to `db/dictionary_ar.csv` (**318** active rows updated in column `text`; 0 deprecated rows and 0 non-`text` columns modified).
- **Confirmed conventions:**
  - **AR-1:** Applied all unambiguous fixes across Sections 1–3 & 5 (including `L141 great_crowd` Bidi chapter:verse fix, `L208 Barak` with `بَارَاق، دَبُورَة، يَاعِيل`, `L382 Asa` → `آسا`, homonym fixes, voice/idiom fixes, untranslated `gilgamesh`/`ur3`/`hammurabi`/`Manetho`/`QfR`, removed 2 ZWSPs + duplication on `L155 Ibn-Sina`, removed duplication on `L64 septuagint`, `-ite` ethnonyms `L320–327`, NWT biblical names, and footnote/grammar fixes).
  - **AR-2:** Standardized all era markers (including `L6 CE`) to JW Arabic NWT **`ق.م.` / `ب.م.`** without invisible ZWNJ (`\u200c`) characters, and removed spurious `م` on `L30 ww1` and `L31 ww2`.
  - **AR-3:** Standardized circa markers (`ج.`/`ج`/`حوالي`) to **`نحو`**, verse markers `(v…)` to **`(ع …)`**, and converted all numeric digits in active `text` rows to native Eastern Arabic-Indic digits (**`٠١٢٣٤٥٦٧٨٩`**), keeping `L2 version` as ASCII `6.12` and `L505 p52` manuscript siglum as ASCII `P52`, with zero mixed-digit cells.
  - **AR-4:** Stripped inconsistent Bible-verse case endings on `L205–L220` and standardized `القدس` / `اورشليم` to JW Arabic NWT **`أورشليم`**.
- **Integrity checks passed:** 573 lines (1 header + 572 data rows), 15 columns per row, LF (`\n`) endings, cuneiform parity 3/3 (`gilgamesh`, `ur3`, `hammurabi`), `Barak` includes Deborah & Jael, zero blank active rows, zero accidental ZWSP/ZWNJ.

## Summary of Findings

Out of **539 active** translatable rows in [dictionary_ar.csv](../dictionary_ar.csv) (572 data rows total; 33 `deprecated`), **93 / 539** are marked `checked=True` (including Genesis 5/11 patriarchs, Judges/early kings, select biblical names, and empire/dynasty date spans). Across the active rows — **including 17 rows already marked `checked=True`** (`L205`–`L210`, `L212`–`L220`, `L226`, `L372`) — **221 active rows** have critical factual/homonym errors, Bidi chapter:verse reversals, dropped content, severe Google Translate blunders, untranslated English/Latin labels, broken era/circa/verse markers, mixed Eastern/Western numerals, invisible Unicode characters (`\u200b` / `\u200c`), and non-NWT biblical spellings:

| Issue Category | Affected Active Rows | Examples |
|---|---:|---|
| **1. Critical factual, copy-paste, dropped-content, Bidi & homonym bugs** | 25 | `Asa` (L382): single letter **`ك`**; `Barak` (L208, `checked=True`): **dropped Deborah & Jael**; `great_crowd` (L141): **Bidi chapter:verse reversal** (`٩:٧` = 9:7 instead of 7:9, `٩:٣٧-١١` = 9:37-11 instead of 37:9-11); `Job` (L226, `checked=True`): **`وظيفة`** ("employment"); `Lot` (L244): **`كثير`** ("many"); `Ham` (L315): **`لحم خنزير`** ("pork"); `Baasha` (L392): **`الباشا`** ("the Pasha"); `Jabal`/`Jubal`/`Zillah` (L375–377): **`جبل`/`جبال`/`زلة`** ("mountain/mountains/slip"); `Tiberius` (L231): **`طبريا`** ("Tiberias"); `Laban` (L248): **`لبن`** ("milk"); `Mahalath`/`Basemath`/`Medan`/`Jeush`/`Kedemah`/`Tebah`: "shops/smiling/plaza/army/old/good"; `southern-song_c`/`northern-song_c` (L509–510): **`الأغنية الجنوبية/الشمالية`** ("music song"); `vandals_c` (L539): **`المخربون`** ("saboteurs"); `revival_le_dynasty_c` (L537): `أباطرة نجوين` ("emperors" instead of lords); `septuagint` (L64): duplicated `السبعينية`; `Ibn-Sina` (L155): **2 ZWSPs (`\u200b\u200b`) + duplicated `"Ibn Sina or Ibn Sina"`**; `pdf_subject` (L4): truncated |
| **2. Severe Google Translate blunders** | 20 | `to` (L11): isolated **`ل`** rendered between years; `Deluge` (L12): `غمر` → **`الطوفان`**; `69weeks` (L15) & `cornelius` (L59): **active voice** `عمَّد` ("baptized someone"); `jesus_service` (L25): **`تم تنفيذها`** ("the service was carried out" instead of executed); `ransom` (L58): **`"ذبيحة التوقف"`** ("sacrifice of stopping"); `7times2` (L29): `٧ مرات` ("7 occurrences") → **`٧ أزمنة`**; `missionary2` (L37): **`في عهد سيلاس`** ("during the reign of Silas"); `king_north5` (L95): `(w20 May)` → **`(20 مايو)`** ("May 20th"); `affliction`/`affliction1` (L83, L101): `عقاب` ("punishment") / `العار` ("shame"); `Angloamerica2` (L132): `الأنجلو-أمريكيين` + plural `أقدام`; `sheep_goat` (L137): active `يفصلون` + `الماعز` instead of NWT **`الجداء`**; `argenteus` (L166): **`المخطوطة الأرجنتينية`** ("Argentine Codex"); `p52` (L505): **`ص52`** ("page 52"); `inca_empire_c` (L528): inverted `إنكا الإمبراطورية` |
| **3. Untranslated English/Latin, footnotes (`*_fn`) & biblical proper names** | 80 | Untranslated `Gilgamesh and Aga` (L117), `Ur III dynasty` (L151), `Hammurabi` (L152), `Aegyptiaca` (L133), `QfR` (L135), `ريجنسي` (L129), `أنو دوميني` (L149); 6 footnotes (L350, L351, L355, L358, L363, L369) with oblique `-ين` (`الكنعانيين`/`الآراميين`/`الحثيين`), singular `الحبشي`, `بني عمون`, or mixed Eastern digits (`٢٠)`); 8 mangled `-ite` ethnonyms (L320–327: `أموريت`, `هيفيت`, `أركيت`, etc.); `سايروس` (L448); Quranic `يونس` (L406 → **`يونان`**); 50+ Genesis/Kings/Judges NWT name mismatches (`بيكاه`, `شالوم`, `أهاب`, `جويل`, `إراد`, `تُولَا`, `هيث`, `هزارماريث`, `روبن`, `ليفي`, etc.) |
| **4. Era markers, `ج.`/circa, verse markers, mixed digits & JW NWT consistency** | 65 | 8 mixed era styles (`ق.م.`, `ق‌م` with `\u200c`, `قم`, `قبل الميلاد`, `م.`, `م`, `بم`, `ب‌م` with `\u200c`) + spurious `م` on L30–31; 21+ non-standard `ج.`/`ج` circa markers (instead of **`نحو`** / **`حوالي`**); 7 cells mixing Eastern (`٠–٩`) & Western (`0–9`) digits (L21, L45, L162, L435–438); `القدس` vs. JW NWT **`أورشليم`** (L36, L46–47, L446, L449, L453); `جوج ماجوج` missing `من` (L136) |
| **5. Grammar, case endings, hamzas & typography** | 31 | 14 `checked=True` (and L211) standalone names (L205–207, L209, L211–220) carrying inconsistent mid-sentence Bible-verse case endings (`-u`/`-a`); missing hamzas/taa marbuta (`للاسفار`, `اشعياء`, `انكلترا`, `الاول`); gender mismatch `الممالك الستة عشر` (L125, counted in Sec 4) / `أمويين` (L150); stray leading `و` (`وحزقيا` L131); stray space `( منسى` (L263); passive-participle phrasing `مكتوبة` (L63, L71–72) |

> **Intentional layout & structural checks passed:**
> - **Row & encoding structure:** 572 data rows (573 lines, LF endings, 15 columns per row), 0 blank active rows, 0 NFD decomposed sequences, 0 cross-script homoglyphs.
> - **Sumerian cuneiform signs:** Verified byte-for-byte intact in `gilgamesh` (L117 `𒇽𒆥𒄄𒀀𒀝𒂵`), `ur3` (L151 `𒋀𒀕𒆠`), and `hammurabi` (L152 `𒄩𒄠𒈬𒊏𒁉`).
> - **`became_king` + `age_kings` (L50 + L19):** `أصبح ملكاً في سن` + `{age}` + `عاماً` aligns cleanly with `python/6000.py:516` and `python/reportlab_6000.py:526` and should be preserved.

---

## 1. Critical Factual, Copy-Paste, Dropped-Content, Bidi & Homonym Bugs

| Line | Key | English | Current `text` | Proposed Fix | Issue |
|---:|---|---|---|---|---|
| 4 | `pdf_subject` | Timeline of human history from 4000 B.C.E. to present | `الجدول الزمني للبشرية` | `الجدول الزمني للتاريخ البشري من 4000 ق.م. إلى الوقت الحاضر` | Truncated; **dropped `from 4000 B.C.E. to present`** |
| 64 | `septuagint` | Septuagint LXX translated | `الترجمة السبعينية السبعينية مترجمة` | `تُرجمت الترجمة السبعينية (LXX)` | **Duplicated token `السبعينية`** + dropped `(LXX)` |
| 141 | `great_crowd` | A great crowd survives Armageddon (Revelation 7:9, 14; Psalm 37:9-11) | `نجا جمع كبير من هرمجدون (رؤيا ٩:٧، ١٤؛ مزمور ٩:٣٧-١١).` | `ينجو جمع كثير من هرمجدون (رؤيا 7: 9، 14؛ مزمور 37: 9-11)` *(or Eastern digits)* | **CRITICAL Bidi chapter:verse reversal**: `٩:٧` = **9:7** instead of **7:9**, `٩:٣٧-١١` = **9:37-11** instead of **37:9-11**! Plus past tense `نجا` and NWT `جمع كثير` (verified `jw.org/ar` Rev 7:9) |
| 155 | `Ibn-Sina` | Ibn Sina or Avicenna | `ابن سينا \u200b\u200bأو ابن سينا` | `ابن سينا (أو أفيسينا)` *(or `ابن سينا`)* | **2 invisible ZWSPs (`\u200b\u200b`)** + **duplicated `"Ibn Sina or Ibn Sina"`** (dropped `Avicenna`) |
| 208 | `Barak` | Barak, Deborah, Jael | `بَارَاقَ` | `بَارَاق، دَبُورَة، يَاعِيل` *(or unvoweled `باراق، دبورة، ياعيل`)* | **`checked=True`!** **Dropped Deborah and Jael** + accusative `-a` ending (verified `jw.org/ar`) |
| 226 | `Job` | Job | `وظيفة` | `أيوب` | **`checked=True`!** Homonym trap: `"employment / occupation"` |
| 231 | `Tiberius` | Tiberius | `طبريا` | `طيباريوس` *(or `تيبيريوس`)* | Confused Emperor **Tiberius** with the city/sea **Tiberias** (`طبريا`); `jw.org/ar` Luke 3:1 uses `طيباريوس` |
| 244 | `Lot` | Lot | `كثير` | `لوط` | Homonym trap: `"a lot / many"` |
| 248 | `Laban` | Laban | `لبن` | `لابان` | Homonym trap: `"milk / yogurt"` (verified `jw.org/ar`) |
| 273 | `Tebah` | Tebah | `طيبة` | `طابح` *(or `طباح`)* | Homonym/paronym trap: `"Taybah / good [fem.]"` (Gen 22:24) |
| 277 | `Mahalath` | Mahalath/ | `المحلات/` | `محلة/` | Homonym trap: `"the shops / stores"` (verified `jw.org/ar`) |
| 278 | `Basemath` | Basemath | `الباسمة` | `بسمة` | Homonym trap: `"the smiling one [fem.]"` (verified `jw.org/ar`) |
| 294 | `Jeush` | Jeush | `جيش` | `يعوش` | Homonym trap: `"army"` (verified `jw.org/ar`, Gen 36:5, 14) |
| 305 | `Kedemah` | Kedemah | `قديمة` | `قدمة` | Homonym trap: `"old / ancient [fem.]"` (Gen 25:15 NWT) |
| 309 | `Medan` | Medan | `ميدان` | `مدان` | Homonym trap: `"public square / field"` (verified `jw.org/ar`, Gen 25:2) |
| 315 | `Ham` | Ham | `لحم خنزير` | `حام` | Homonym trap: `"pork"` (verified `jw.org/ar`) |
| 375 | `Jabal` | Jabal | `جبل` | `يابال` | Homonym trap: `"mountain"` (verified `jw.org/ar`, Gen 4:20) |
| 376 | `Jubal` | Jubal | `جبال` | `يوبال` | Homonym trap: `"mountains"` (verified `jw.org/ar`, Gen 4:21) |
| 377 | `Zillah` | Zillah | `زلة` | `صلَّة` *(or `صلة`)* | Homonym trap: `"slip / misstep"` (verified `jw.org/ar`, Gen 4:19, 22) |
| 382 | `Asa` | Asa | `ك` | `آسا` | **Catastrophic MT bug**: single Arabic preposition letter **`ك`** ("like / as a")! (verified `jw.org/ar`) |
| 392 | `Baasha` | Baasha | `الباشا` | `بعشا` | Homonym trap: `"The Pasha"` (Ottoman title)! (verified `jw.org/ar`) |
| 509 | `southern-song_c` | Southern Song | `الأغنية الجنوبية` | `سلالة سونغ الجنوبية` *(or `سونغ الجنوبية`)* | Homonym trap: `"the southern song [music]"` |
| 510 | `northern-song_c` | Northern Song | `الأغنية الشمالية` | `سلالة سونغ الشمالية` *(or `سونغ الشمالية`)* | Homonym trap: `"the northern song [music]"` |
| 537 | `revival_le_dynasty_c` | Trịnh lords and Nguyễn lords | `أمراء ترانه وأباطرة نجوين` | `أمراء ترينه وأمراء نجوين` | Mistranslated `Nguyễn lords` as **`أباطرة نجوين`** ("Nguyễn emperors") |
| 539 | `vandals_c` | Vandals | `المخربون` | `الوندال` | Homonym trap: `"vandals / saboteurs"` (cf. L172 `مملكة الوندال والألان`) |

---

## 2. Severe Google Translate Blunders

| Line | Key | English | Current `text` | Proposed Fix | Issue |
|---:|---|---|---|---|---|
| 11 | `to` | to | `ل` | `إلى` | Isolated letter `ل` rendered between dates (`python/6000.py:396`: `4026 ل 3096 ق.م.`)! |
| 12 | `Deluge` | Deluge | `غمر` | `الطوفان` | Unidiomatic literal `"flooding"`; JW Arabic NWT uses **`الطوفان`** |
| 15 | `69weeks` | Jesus baptized autumn 29 C.E. | `عمَّد يسوع في خريف سنة ٢٩ بم` | `اعتمد يسوع في خريف سنة 29 ب.م.` | **Active voice `عمَّد يسوع`** ("Jesus baptized [someone]") instead of passive `اعتمد يسوع` (verified `jw.org/ar`) + `بم` |
| 24 | `69weeks2` | 69 weeks to the Messiah – Daniel 9:25 | `69 أسبوعًا للمسيح – دانيال 9: 25` | `69 أسبوعًا حتى المسيّا – دانيال 9: 25` | `للمسيح` = "for the Messiah" instead of "until/to the Messiah" |
| 25 | `jesus_service` | 3.5 years of Jesus’ service, executed Nisan 14, 33 C.E. | `ثلاث سنوات ونصف من خدمة يسوع، تم تنفيذها في ١٤ نيسان القمري سنة ٣٣ بم` | `3.5 سنوات من خدمة يسوع، أُعدم في 14 نيسان سنة 33 ب.م.` | **`تم تنفيذها`** = "the service was implemented/carried out" instead of **`أُعدم`** ("executed"); unnecessary `القمري` + `بم` |
| 29 | `7times2` | 7 times – 2520 years to the Messianic Kingdom 1914 C.E. (Daniel 4:23) | `٧ مرات — ٢٥٢٠ سنة حتى الملكوت المسيَّاني ١٩١٤ م (دانيال ٤: ٢٣)` | `7 أزمنة – 2520 سنة حتى الملكوت المسيَّاني 1914 ب.م. (دانيال 4: 23)` | **`٧ مرات`** = "7 occurrences/times"; JW Arabic NWT Daniel 4:23 uses **`7 أزمنة`** (`سبعة أزمنة`) |
| 37 | `missionary2` | Second Missionary Journey c. 49-52 C.E. with Silas (Silvanus) | `الرحلة التبشيرية الثانية ج. ٤٩-٥٢ بم في عهد سيلاس (سيلفانوس)` | `الرحلة التبشيرية الثانية نحو 49-52 ب.م. مع سيلاس (سيلفانوس)` | **`في عهد سيلاس`** = "during the reign of Silas" instead of `مع سيلاس`; also `ج.` and `بم` |
| 56 | `king_james` | King James Bible 1611 | `الملك جيمس الكتاب المقدس 1611` | `ترجمة الملك جيمس للكتاب المقدس 1611` | Word-for-word English order ("The King James The Bible") |
| 58 | `ransom` | Middle of week “sacrifice to cease” Daniel 9:27 | `منتصف الأسبوع "ذبيحة التوقف" دانيال 9: 27` | `نصف الأسبوع «يُبطل الذبيحة» دانيال 9: 27` | **`"ذبيحة التوقف"`** = "the sacrifice of stopping"; NWT Dan 9:27 uses **`يُبطل الذبيحة`** |
| 59 | `cornelius` | Cornelius baptized at the end of 70 weeks (Daniel 9:24) in 36 C.E. | `عمد كرنيليوس في نهاية ٧٠ اسبوعا (دانيال ٩:٢٤) سنة ٣٦ بم.` | `اعتمد كرنيليوس في نهاية 70 أسبوعًا (دانيال 9: 24) سنة 36 ب.م.` | **Active voice `عمد كرنيليوس`** ("Cornelius baptized [someone]") + missing hamza `اسبوعا`, missing space `٩:٢٤`, `بم` |
| 76 | `buddha2` | Buddha alternatively c. 480-400 B.C.E. | `بوذا بدلا من ذلك ج. 480-400 قبل الميلاد` | `بوذا (تأريخ بديل) نحو 480-400 ق.م.` | Literal `"instead of that"` (`بدلا من ذلك`) + `ج.` + `قبل الميلاد` |
| 83 | `affliction` | 400-year affliction (Acts 7:6) – Ishmael 1913 B.C.E. | `٤٠٠ سنة عقاب (أعمال ٧: ٦) – إسماعيل ١٩١٣ ق.م.` | `400 سنة من الإذلال (أعمال 7: 6) – إسماعيل 1913 ق.م.` | **`عقاب`** = "punishment" (relic of `infliction`); NWT Acts 7:6 uses **`يُذلّونه`** (`إذلال` / `اضطهاد`) |
| 95 | `king_north5` | Russia since 2017 (w20 May) | `روسيا منذ عام 2017 (20 مايو)` | `روسيا منذ 2017 (برج المراقبة أيار/مايو 2020)` *(or `(ب20 أيار/مايو)`)* | **`(w20 May)` mistranslated as `"May 20th"`**! |
| 101 | `affliction1` | 400-year affliction | `400 سنة من العار` | `400 سنة من الإذلال` *(or `400 سنة من الاضطهاد`)* | **`العار`** = "shame / disgrace" |
| 132 | `Angloamerica2` | The Anglo-American World Power is symbolized by the feet of iron mixed with clay in the prophecy in Daniel 2:33, 41-43 | `ويُرمز إلى الأنجلو-أمريكيين بأقدام من حديد ممزوجة بخزف في النبوة في دانيال 2: 33، 41-43.` | `يُرمز إلى القوة العالمية الأنجلو-أمريكية بالقدمين من حديد ممزوج بخزف في نبوة دانيال 2: 33، 41-43` | **`الأنجلو-أمريكيين`** = individual people instead of `القوة العالمية الأنجلو-أمريكية` (`jw.org/ar`), plural `أقدام` instead of dual **`بالقدمين`**, stray leading `و` |
| 137 | `sheep_goat` | Earth’s inhabitants are judged, separating sheep and goats (Matthew 25:31-33) | `سيُدان سكان الأرض ويفصلون بين الخراف والماعز (متى 25: 31-33).` | `يُدان سكان الأرض ويُفصل بين الخراف والجداء (متى 25: 31-33)` | Active **`يفصلون`** ("they separate") + **`الماعز`** instead of NWT Matthew 25:32 **`الجداء`** (verified `jw.org/ar`) |
| 166 | `argenteus` | Codex Argenteus c. 505 | `المخطوطة الأرجنتينية ج. 505` | `المخطوطة الفضية (أرجنتيوس) نحو 505` | **`المخطوطة الأرجنتينية`** = "the Argentine Codex"! |
| 456 | `daniel2_12` | comes into being | `يأتي إلى حيز الوجود` | `تأتي إلى حيز الوجود` *(or `تبرز إلى الوجود`)* | Masculine verb **`يأتي`** disagrees with feminine subject `القوة العالمية` in L455 |
| 505 | `p52` | Papyrus P52 | `البردي ص52` | `البردية P52` *(or `بردية P52`)* | **`ص52`** (`ص` = "page 52"!) instead of `P52` + masc. `البردي` instead of `البردية` |
| 528 | `inca_empire_c` | Inca Empire | `إنكا الإمبراطورية` | `إمبراطورية الإنكا` | Inverted Arabic *iḍāfah* word order |

---

## 3. Untranslated English/Latin, Footnotes (`*_fn`) & Proper Names

### A. Untranslated English/Latin & Historical Entries (7 rows)

| Line | Key | English | Current `text` | Proposed Fix | Issue |
|---:|---|---|---|---|---|
| 117 | `gilgamesh` | Gilgamesh and Aga 𒇽𒆥𒄄𒀀𒀝𒂵 | `Gilgamesh and Aga 𒇽𒆥𒄄𒀀𒀝𒂵` | `جلجامش وأغا 𒇽𒆥𒄄𒀀𒀝𒂵` | Untranslated English title (preserve cuneiform byte-for-byte) |
| 129 | `gonghe` | Gonghe Regency 841-828 B.C.E. | `ريجنسي غونغهي 841-828 ق.م` | `وصاية غونغهي 841-828 ق.م.` | Transliterated English `Regency` (`ريجنسي`) + missing period on `ق.م.` |
| 133 | `Manetho` | Manetho writes Aegyptiaca | `مانيتو يكتب Aegyptiaca` | `مانيتو يكتب «إيجيبتياكا» (تاريخ مصر)` | Untranslated Latin `Aegyptiaca` |
| 135 | `peace_security` | “Peace and security!” (1 Thessalonians 5:3, this is one possibility, QfR 26/2, 25/11) | `"السلام والأمن!" (1 تسالونيكي 5: 3، هذا أحد الاحتمالات، QfR 26/2، 25/11)` | `«سلام وأمن!» (1 تسالونيكي 5: 3، هذا أحد الاحتمالات، أسئلة من القراء 26/2، 25/11)` | Untranslated **`QfR`** (`أسئلة من القراء`); NWT 1 Thess 5:3 uses `«سلام وأمن!»` (`jw.org/ar`) |
| 149 | `Dionysius_Exiguus` | Dionysius Exiguus, inventor of Anno Domini | `ديونيسيوس إكسيجوس، مخترع أنو دوميني` | `ديونيسيوس الصغير، واضع التقويم الميلادي (أنو دوميني)` | Raw transliteration `إكسيجوس` / `أنو دوميني` without Arabic meaning |
| 151 | `ur3` | Ur III Dynasty 𒋀𒀕𒆠 | `Ur III dynasty 𒋀𒀕𒆠` | `سلالة أور الثالثة 𒋀𒀕𒆠` | Untranslated English (preserve cuneiform byte-for-byte) |
| 152 | `hammurabi` | Hammurabi 𒄩𒄠𒈬𒊏𒁉 | `Hammurabi 𒄩𒄠𒈬𒊏𒁉` | `حمورابي 𒄩𒄠𒈬𒊏𒁉` | Untranslated English (preserve cuneiform byte-for-byte) |

### B. Footnotes Cluster (L349–L369 — 6 flagged rows)

Most footnotes in L349–L369 are well-translated and use correct Arabic Bible book names (`مزمور`, `يشوع`, `هوشع`, `عزرا`, `حزقيال`, `1 أخبار الأيام`, `2 ملوك`, `عدد`, `تثنية`, `1 صموئيل`, `أيوب`, `زكريا`, `تكوين`, `قضاة`), but 6 rows have grammatical case/number mismatches or digit-script inconsistency:

| Line | Key | Current `text` | Proposed Fix | Issue |
|---:|---|---|---|---|
| 350 | `Canaan_fn` | `2) الكنعانيين: يشوع 13: 3` | `2) الكنعانيون: يشوع 13: 3` | Oblique plural `-ين` instead of nominative `-ون` |
| 351 | `Aram_fn` | `3) الآراميين: هوشع 12: 12` | `3) الآراميون: هوشع 12: 12` | Oblique plural `-ين` instead of nominative `-ون` |
| 355 | `Cush_fn` | `7) الحبشي [الكوشي]: 2 ملوك 19: 9` | `7) الإثيوبيون [الكوشيون]: 2 ملوك 19: 9` *(or `الحبشيون [الكوشيون]`)* | Singular instead of plural `Ethiopians [Cushites]` |
| 358 | `Ammon_fn` | `10) بني عمون: يشوع 12: 2` | `10) العمونيون: يشوع 12: 2` *(or `بنو عمون`)* | Oblique `بني` instead of nominative `العمونيون` / `بنو عمون` |
| 363 | `Heth_fn` | `15) الحثيين: تكوين 15: 20` | `15) الحثيون: تكوين 15: 20` | Oblique plural `-ين` instead of nominative `-ون` |
| 369 | `Hivite_fn` | `٢٠) الحويون [جبعون]: يشوع ٩: ٣، ٧` | `20) الحويون [جبعون]: يشوع 9: 3، 7` *(if standardizing to Western digits)* | Switches to Eastern Arabic digits (`٢٠`, `٩: ٣، ٧`) while L349–L368 all use Western digits |

### C. Mangled `-ite` Ethnonyms (Gen 10:15–18) & Non-NWT Biblical Proper Names (67 rows)

Verified against `jw.org/ar` (New World Translation & *Insight on the Scriptures* «أصل الأمم»):

| Line | Key | English | Current `text` | Proposed Fix | Issue |
|---:|---|---|---|---|---|
| 114 | `lachish_letters` | Lachish letters c. 590 B.C.E. | `رسائل لاشيش ج. 590 قبل الميلاد` | `رسائل لخيش نحو 590 ق.م.` | NWT Arabic spelling is **`لخيش`** (verified `jw.org/ar`) + `ج.` / `قبل الميلاد` |
| 115 | `lachish_reliefs` | Lachish reliefs c. 681 B.C.E. | `نقوش لاشيش ج. 681 قبل الميلاد` | `نقوش لخيش نحو 681 ق.م.` | NWT Arabic spelling **`لخيش`** + `ج.` / `قبل الميلاد` |
| 210 | `Tola` | Tola | `تُولَا` | `تُولَع` *(or `تولع`)* | **`checked=True`!** Missing final `ع` (`تولا` instead of NWT **`تولع`**, verified `jw.org/ar`) |
| 239 | `Sarah` | Sarah | `ساره` | `سارة` | Final `ه` instead of taa marbuta `ة` |
| 242 | `Reumah` | Reumah | `رومة` | `رؤومة` | NWT Gen 22:24 **`رؤومة`** (`jw.org/ar`), not `رومة` |
| 249 | `Leah` | Leah | `ليا` | `ليئة` | Secular/English `ليا` → NWT **`ليئة`** (`jw.org/ar`) |
| 250 | `Rachel` | Rachel | `راشيل` | `راحيل` | Secular/French `راشيل` → NWT **`راحيل`** (`jw.org/ar`) |
| 253 | `Reuben` | Reuben | `روبن` | `رأوبين` | English `روبن` → NWT **`رأوبين`** (`jw.org/ar`) |
| 255 | `Levi` | Levi | `ليفي` | `لاوي` | English `ليفي` → NWT **`لاوي`** (`jw.org/ar`) |
| 262 | `Ishmael` | Ishmael | `اسماعيل` | `إسماعيل` | Missing hamza `إ` (cf. L83, L367 `إسماعيل`) |
| 270 | `Milcah1` | Uz, Buz, Kemuel, | `أوز، بوز، كيمويل،` | `عوص، بوز، قموئيل،` | NWT Gen 22:21: **`عوص، بوز، قموئيل،`** (`jw.org/ar`) |
| 271 | `Milcah2` | Chesed, Hazo, | `تشيسد، هازو،` | `كاسد، حزو،` | NWT Gen 22:22: **`كاسد، حزو،`** (`jw.org/ar`) |
| 272 | `Milcah3` | Pildash, Jidlaph | `بيلداش، جيدلاف` | `فلداش، يدلاف` | NWT Gen 22:22: **`فلداش، يدلاف`** (`jw.org/ar`) |
| 274 | `Gaham` | Gaham | `جهام` | `جاحم` | Gen 22:24 **`جاحم`** |
| 275 | `Tahash` | Tahash | `طهاش` | `تاحش` | Gen 22:24 **`تاحش`** |
| 279 | `Reuel` | Reuel | `رويل` | `رعوئيل` | NWT Gen 36:13 **`رعوئيل`** (`jw.org/ar`) |
| 280 | `Nahath` | Nahath | `ناحت` | `نحث` | NWT Gen 36:13 **`نحث`** (`jw.org/ar`) |
| 281 | `Zerah` | Zerah | `زارا` | `زارح` | NWT Gen 36:13 **`زارح`** (`jw.org/ar`) |
| 282 | `Shammah` | Shammah | `شمامة` | `شمَّة` *(or `شمة`)* | NWT Gen 36:13 **`شمَّة`** (`jw.org/ar`) |
| 284 | `Adah` | Adah | `آدا` | `عادة` | Gen 36:2 **`عادة`** (`jw.org/ar`) |
| 287 | `Omar` | Omar | `عمر` | `أومار` | NWT Gen 36:11 **`أومار`** (`jw.org/ar`); `عمر` is the Islamic name Umar |
| 288 | `Zepho` | Zepho | `زيفو` | `صفو` | NWT Gen 36:11 **`صفو`** (`jw.org/ar`) |
| 290 | `Korah` | Korah | `كورة` | `قورح` | NWT **`قورح`** (`jw.org/ar`); `كورة` = "ball/district" |
| 291 | `Korah_Gatam` | Korah, Gatam | `كوره، جاتام` | `قورح، جعثام` | NWT Gen 36:11 **`قورح، جعثام`** (`jw.org/ar`) |
| 293 | `Oholibamah` | Oholibamah | `أوهوليباما` | `أهوليبامة` | NWT **`أهوليبامة`** (`jw.org/ar`) |
| 295 | `Jalam` | Jalam | `جلام` | `يعلام` | NWT **`يعلام`** (`jw.org/ar`) |
| 296 | `Nebaioth` | Nebaioth | `نبايوث` | `نبايوت` | NWT Gen 25:13 **`نبايوت`** (`jw.org/ar`) |
| 297 | `Kedar` | Kedar | `كيدار` | `قيدار` | NWT Gen 25:13 **`قيدار`** (`jw.org/ar`) |
| 298 | `Mishma` | Mishma | `مشما` | `مشماع` | NWT Gen 25:14 **`مشماع`** (`jw.org/ar`) |
| 299 | `Adbeel_Mibsam` | Adbeel, Mibsam | `أدببيل، مبسام` | `أدبئيل، مبسام` | Typo `أدببيل` → NWT Gen 25:13 **`أدبئيل، مبسام`** (`jw.org/ar`) |
| 300 | `Dumah_Massa` | Dumah, Massa | `دوما، ماسا` | `دومة، مسا` | NWT Gen 25:14 **`دومة، مسا`** (`jw.org/ar`) |
| 303 | `Jetur` | Jetur | `جيتور` | `يطور` | NWT Gen 25:15 **`يطور`** (`jw.org/ar`) |
| 308 | `Jokshan` | Jokshan | `جوكشان` | `يقشان` | NWT Gen 25:2 **`يقشان`** (`jw.org/ar`) |
| 311 | `Ishbak` | Ishbak | `إشباق` | `يشباق` | NWT Gen 25:2 **`يشباق`** (`jw.org/ar`) |
| 312 | `Shuah` | Shuah | `شواه` | `شوح` | NWT Gen 25:2 **`شوح`** (`jw.org/ar`) |
| 318 | `Heth` | Heth | `هيث` | `حث` | NWT Gen 10:15 **`حث`** (`jw.org/ar`) |
| 320 | `Amorite` | Amorite | `أموريت` | `الأموري` | Mangled English `-ite` transliteration → NWT **`الأموري`** (`jw.org/ar`) |
| 321 | `Girgashite` | Girgashite | `الجرجاشيت` | `الجرجاشي` | Mangled `-ite` → NWT **`الجرجاشي`** (`jw.org/ar`) |
| 322 | `Hivite` | Hivite | `هيفيت` | `الحوي` | Mangled `-ite` → NWT **`الحوي`** (`jw.org/ar`) |
| 323 | `Arkite` | Arkite | `أركيت` | `العرقي` | Mangled `-ite` → NWT **`العرقي`** (`jw.org/ar`) |
| 324 | `Sinite` | Sinite | `سينيت` | `السيني` | Mangled `-ite` → NWT **`السيني`** (`jw.org/ar`) |
| 325 | `Arvadite` | Arvadite | `ارفاديت` | `الأروادي` | Mangled `-ite` → NWT **`الأروادي`** (`jw.org/ar`) |
| 326 | `Zemarite` | Zemarite | `الزماريت` | `الصماري` | Mangled `-ite` → NWT **`الصماري`** (`jw.org/ar`) |
| 327 | `Hamathite` | Hamathite | `هاماتيت` | `الحماثي` | Mangled `-ite` → NWT **`الحماثي`** (`jw.org/ar`) |
| 331 | `Casluh` | Casluh | `كاسلوه` | `كسلوح` *(or `كسلوحيم`)* | English transliteration → NWT Gen 10:14 **`كسلوحيم`** / `كسلوح` (`jw.org/ar`) |
| 338 | `Almodad` | Almodad | `الموداد` | `ألموداد` | Missing initial hamza `أ` (NWT Gen 10:26 `ألموداد`, `jw.org/ar`) |
| 339 | `Sheleph` | Sheleph | `شيليف` | `شالف` | NWT Gen 10:26 **`شالف`** (`jw.org/ar`) |
| 340 | `Hazarmaveth` | Hazarmaveth | `هزارماريث` | `حضرموت` *(or `حضرماوت`)* | NWT **`حضرموت`** (`jw.org/ar`) |
| 341 | `Jerah` | Jerah | `جيرا` | `يارح` | NWT Gen 10:26 **`يارح`** (`jw.org/ar`) |
| 342 | `Hadoram` | Hadoram | `هادورام` | `هدورام` | NWT Gen 10:27 **`هدورام`** (`jw.org/ar`) |
| 343 | `Uzal` | Uzal | `اوزال` | `أوزال` | Missing initial hamza `أ` (NWT `أوزال`) |
| 344 | `Diklah_Obal` | Diklah, Obal | `دقلة، أوبال` | `دقلة، عوبال` | NWT Gen 10:27 **`دقلة، عوبال`** (`jw.org/ar`) |
| 346 | `Sheba_Ophir` | Sheba, Ophir | `شيبا، أوفير` | `سبأ، أوفير` | NWT Gen 10:28 **`سبأ، أوفير`** (`jw.org/ar`) |
| 348 | `Jobab` | Jobab | `جوباب` | `يوباب` | NWT Gen 10:29 **`يوباب`** (`jw.org/ar`) |
| 365 | `Judith` | Judith? | `جوديث؟` | `يهوديت؟` | English name → biblical **`يهوديت؟`** (Gen 26:34) |
| 372 | `Irad` | Irad | `إراد` | `إيراد` *(or `عيراد`)* | **`checked=True`!** NWT Gen 4:18 uses **`إيراد`** (`jw.org/ar`) |
| 386 | `Athaliah` | Queen Athaliah | `الملكة أثليا` | `الملكة عثليا` | NWT **`عثليا`** (`jw.org/ar`) |
| 393 | `Elah` | Elah | `إلاه` | `إيلة` | NWT **`إيلة`** (`jw.org/ar`); `إلاه` looks like "god/deity" |
| 397 | `Ahab` | Ahab | `أهاب` | `أخآب` | NWT **`أخآب`** (`jw.org/ar`) |
| 400 | `Jehoahaz2` | Jehoahaz | `جوآحاز` | `يهوآحاز` | English `J-` spelling → NWT **`يهوآحاز`** (matches L415) |
| 401 | `JehoahazJehoash` | Jehoahaz and Jehoash | `يوآحاز ويهوآش` | `يهوآحاز ويهوآش` | Missing `ه` in `يوآحاز` (matches L415 `يهوآحاز`) |
| 406 | `Jonah` | Jonah | `يونس` | `يونان` | Islamic/Quranic `يونس` → biblical NWT **`يونان`** (`jw.org/ar`) |
| 408 | `Joel` | Joel | `جويل` | `يوئيل` | English `جويل` → biblical NWT **`يوئيل`** (`jw.org/ar`) |
| 420 | `Shallum` | Shallum | `شالوم` | `شلوم` | NWT **`شلوم`** (`jw.org/ar`) |
| 421 | `Menahem` | Menahem | `مناحيم` | `منحيم` | NWT **`منحيم`** (`jw.org/ar`) |
| 423 | `Pekah` | Pekah | `بيكاه` | `فقح` | English `بيكاه` → NWT **`فقح`** (`jw.org/ar`) |
| 448 | `daniel2_4` | Cyrus decrees return | `سايروس يأمر بالعودة` | `كورش يأمر بعودة` | English `سايروس` → NWT **`كورش`** (matches L85 `كورش الكبير`); `بعودة` connects cleanly with L449 `اليهود` |

*(Note: L424 `Hoshea` and L425 `Hosea` both read `هوشع`, which is authentic in Arabic Bibles including NWT.)*

---

## 4. Era Markers, `ج.` / Circa, Verse Markers, Digit Mixing & JW NWT Consistency

### A. Era Markers (`ق.م.` / `ب.م.` vs. `ق‌م` / `ب‌م` vs. `م.`)
Across active rows, **8 incompatible era formats** appear:
1. **`ق.م.` / `م.`** (used on L5 `BCE` = `ق.م.` and L6 `CE` = `م.`, plus L13–14, L20–21, L27, L40, L46–47, L77, L83, L105, L107–108, L112–113, L120–121, L145, L148, L159, L161–162, L457–461, L467). Note L122 (`qin-dynasty`) has `ق.م` missing the final dot.
2. **`ق‌م` / `ب‌م` with invisible ZWNJ (`\u200c`)**: L26 (`jesus_life`), L42 (`event_exodus`), L44 (`event_destruction_samaria`), L45 (`event_destruction_jerusalem1`), L74 (`john`). Verified on `jw.org/ar`, JW Arabic NWT uses `ق‌م` and `ب‌م` (or `ق.م.` / `ب.م.`) to keep `ق`/`ب` visually separate from `م`, though ZWNJ risks rendering issues in PDFs compared to `ق.م.` / `ب.م.`.
3. **Joined `قم` / `بم` without ZWNJ or periods**: L88 (`٣١ قم.` — `قم` literally means *"stand up!"*), L35 (`٤٧-٤٨ بم`), L48 (`٧٠ بم`) — plus L15, L25, L37, L59 in Section 2 (`بم` literally means *"with what?"*).
4. **Full secular `قبل الميلاد`**: L43, L80, L81, L85, L106, L109–111, L116, L130, L158, L466 (plus L76, L114–115 in Sections 2–3).
5. **Bare `م` without period**: L38, L39, L41, L49, L51, L57, L73, L123–125, L462–463, L468–470 (plus L29 in Section 2).
6. **Spurious `م` added where English has no `C.E.`**: L30 `ww1` (`1914–1918م`) and L31 `ww2` (`1939-1945م`).

### B. Circa (`ج.` / `ج` / `حوالي`) & Verse Markers
- **Circa (`c.`)**: 20+ rows use a non-standard abbreviation **`ج.`** (and L108 `Ptolemy` uses bare **`ج`** without a period: `بطليموس ج 100 – ج. 170 م.`), whereas standard Arabic and `jw.org/ar` use **`نحو`** or **`حوالي`** (already used on L75 `buddha` and L130 `Ashoka`):
  - Standalone `ج.`/`ج` rows not already counted above: L35, L36, L38, L39, L40, L41, L51, L77, L78, L106, L108, L109, L110, L111, L112, L116, L120, L121, L148, L159, L171, L173.
- **Verse markers (`(v5)`, etc.)**: L86 (`king_north`), L88 (`king_south`), and L92 (`king_north2`) spell out `(آية ٥)`, `(آية ١٠)`, `(آية ٣٠ب)`, `(آية ٣١ أ)` — readable, though compact JW Arabic `(ع ٥)` or consistent spacing in `(آية ٣١أ)` can be aligned.

### C. Mixed Digit Scripts (`0–9` vs. `٠–٩`)
- 163 active rows use **Western Arabic digits (`0–9`)**, 28 use **Eastern Arabic-Indic digits (`٠–٩`)**, and **7 rows mix both scripts inside the same cell**:
  - L21 `timespan_judges`: `من ١٤٧٣ إلى ١١١٧ ق.م. – 356 سنة`
  - L45 `event_destruction_jerusalem1`: `٦٠٧` + `390` + `4: 5`
  - L162 `joseph_jacob_reunited`: `١٧٢٨` + `45: 11؛ 47: 9`
  - L435–438 (`Babylon`, `Medopersia`, `Greece`, `Rome`): `دانيال ٢: ٣٢، ٣٦-٣٨؛ 7:4`–`7:7` (Daniel 2 in Eastern digits, Daniel 7 in Western digits!).

### D. JW Arabic NWT Terminology (`أورشليم` vs. `القدس`, `جوج من ماجوج`)
- **`أورشليم` vs. `القدس`**: JW Arabic NWT consistently uses **`أورشليم`** (`أورشليم`), whereas 6 unchecked rows use **`القدس`** (L36 `مؤتمر في القدس`, L46 `معبد في القدس` — also indefinite `معبد` instead of `الهيكل في أورشليم`, L47 `سور القدس`, L446 `يدمر القدس`, L449 `اليهود إلى القدس`, L453 `يدمر القدس`), and L45/L48 write `اورشليم` without hamza (`أورشليم`).
- **L136 `gog_of_magog`**: `هجوم جوج ماجوج` drops `of` (`من` / `الذي من أرض`) → **`هجوم جوج من ماجوج`** (or `جوج الذي من أرض ماجوج`, verified `jw.org/ar` Ezek 38:2).

---

## 5. Grammar, Case Endings, Hamzas & Typography

### A. Inconsistent Bible-Verse Case Endings (`i‘rāb`) on `checked=True` Names (L205–L220)
Lines L205–L220 (all `checked=True` except L211) were copied verbatim from mid-sentence Bible verses (e.g., Hebrews 11:32) and retain **random nominative (`-u`) and accusative/genitive (`-a`) case endings** on standalone labels, unlike L181–L204 (`آدَم`..`مُوسَى`) and L221–L225 (`ملاخي`..`أستير`) which have no final case endings:

| Lines | Keys | Current `text` (with case endings) | Proposed Fix (strip final case vowels or unvoweled) |
|---|---|---|---|
| 205–207 | `Othniel`, `Ehud`, `Shamgar` | `عُثْنِيئِيلُ`, `إِهُودَ`, `شَمْجَرُ` | `عُثْنِيئِيل`, `إِهُود`, `شَمْجَر` |
| 209, 211–215 | `Gideon`, `Jair`, `Jephthah`, `Ibzan`, `Elon`, `Abdon` | `جِدْعُونُ`, `يَائِيرُ`, `يَفْتَاحُ`, `إِبْصَانُ`, `إِيلُونُ`, `عَبْدُونُ` | `جِدْعُون`, `يَائِير`, `يَفْتَاح`, `إِبْصَان`, `إِيلُون`, `عَبْدُون` |
| 216–220 | `Samson`, `Samuel`, `Saul`, `David`, `Solomon` | `شَمْشُونَ`, `صَمُوئِيلَ`, `شَاوُلُ`, `دَاوُدَ`, `سُلَيْمَانَ` | `شَمْشُون`, `صَمُوئِيل`, `شَاوُل`, `دَاوُد`, `سُلَيْمَان` |

### B. Grammar, Missing Hamzas & Typography (17 rows)

| Line | Key | Current `text` | Proposed Fix | Issue |
|---:|---|---|---|---|
| 28 | `exile2` | `منفى` | `السبي` *(or `المنفى`)* | Indefinite `منفى`; standard biblical Arabic for the Exile is `السبي` |
| 53 | `erasmus` | `النص اليوناني للاسفار اليونانية المسيحية التي نشرها ديزيديريوس ايراسموس من روتردام عام ١٥١٦` | `النص اليوناني للأسفار اليونانية المسيحية الذي نشره ديزيديريوس إيراسموس من روتردام عام 1516` | Missing hamzas (`للأسفار`, `إيراسموس`); `التي نشرها` agrees with `الأسفار` instead of `النص` (`الذي نشره`) |
| 63 | `dead_sea_scrolls` | `مخطوطات البحر الميت مكتوبة` | `كُتبت مخطوطات البحر الميت` | Awkward adjectival `مكتوبة` ("are written") instead of passive verb |
| 65 | `watchtower` | `صدر العدد الاول من «برج مراقبة صهيون ومبشر بحضور المسيح» سنة ١٨٧٩` | `صدر العدد الأول من «برج مراقبة صهيون ومبشر بحضور المسيح» سنة 1879` | Missing hamza `الأول` |
| 66 | `jehovahs_witnesses` | `اعتمد تلاميذ الكتاب المقدس اسما جديدا — شهود يهوه (اشعياء ٤٣: ١٠، ١٢) في كولومبوس، أوهايو، ١٩٣١` | `اعتمد تلاميذ الكتاب المقدس اسمًا جديدًا — شهود يهوه (إشعياء 43: 10، 12) في كولومبوس، أوهايو، 1931` | Missing hamza `إشعياء` + tanwin placement `اسمًا جديدًا` |
| 68 | `new_world_translation1` | `«ترجمة العالم الجديد للاسفار المقدسة» الصادرة في مانشستر، انكلترا في ١٨ حزيران (يونيو) ١٩٦٠، تعيد تقديم الاسم يهوه في اجزاء كثيرة من الكتاب المقدس` | `«ترجمة العالم الجديد للأسفار المقدسة» الصادرة في مانشستر، إنجلترا في 18 حزيران (يونيو) 1960، تعيد إدخال الاسم يهوه في أجزاء كثيرة من الكتاب المقدس` | Missing hamzas (`للأسفار`, `أجزاء`, `إنكلترا`/`إنجلترا`); `تعيد تقديم` ("re-presents") → `تعيد إدخال` |
| 71 | `codex_sinaiticus` | `المخطوطة السينائية مكتوبة` | `كُتبت المخطوطة السينائية` | Same as L63 (`مكتوبة` → `كُتبت`) |
| 72 | `codex_vaticanus` | `المخطوطة الفاتيكانية مكتوبة` | `كُتبت المخطوطة الفاتيكانية` | Same as L63 (`مكتوبة` → `كُتبت`) |
| 79 | `hijrah` | `الهجرة - رحلة مكة إلى المدينة المنورة 16 يوليو 622` | `الهجرة – رحلة من مكة إلى المدينة المنورة، 16 يوليو 622` | Missing preposition **`من`** ("from Mecca") |
| 93 | `king_north3` | `شمال` | `الشمال` | Indefinite `شمال` → definite heading `الشمال` |
| 125 | `sixteen-kingdoms` | `الممالك الستة عشر 304-439 م` | `الممالك الست عشرة 304-439 ب.م.` | Gender agreement (`الممالك` is fem. → `الست عشرة`, not `الستة عشر`; counted in Sec 4) |
| 131 | `siloam-tunnel` | `وحزقيا يوسع نفق سلوام` | `حزقيا يوسّع نفق سلوام` *(or `سلوان`)* | Stray leading conjunction **`و`** ("And Hezekiah...") |
| 144 | `holy_roman_empire_c` | `الإمبراطورية الرومانية المقدسة – بعد 1512 الإمبراطورية الرومانية المقدسة للأمة الألمانية` | `الإمبراطورية الرومانية المقدسة – عُرفت بعد 1512 باسم الإمبراطورية الرومانية المقدسة للأمة الألمانية` | Dropped `known as` (`عُرفت ... باسم`) |
| 150 | `Umayyad_c` | `الأمويين` | `الأمويون` *(or `الدولة الأموية`)* | Oblique `-ين` instead of nominative `-ون` |
| 153 | `Al-Khwarizmi` | `الخوارزمي يكتب الجبر (الجبر)` | `الخوارزمي يؤلف كتاب الجبر` | Redundant `(الجبر)` translating `(Algebra)` |
| 263 | `Manasseh2` | `( منسى` | `(منسى` | Stray space after opening parenthesis |
| 444 | `Angloamerica_c` | `الأنجلو أمريكا` | `أنجلو-أمريكا` *(or `القوة الأنجلو-أمريكية`)* | Ungrammatical `الـ` on compound proper noun |
| 534 | `wulfila` | `الكتاب المقدس وولفيلا` | `ترجمة وولفيلا للكتاب المقدس` *(or `الكتاب المقدس لوولفيلا`)* | Missing possessive `لـ` in definite *iḍāfah* |

---

## 6. Questions Before Applying Changes

1. **AR-1: Apply the unambiguous fixes?** (Sections 1–3 & 5: L141 `great_crowd` Bidi chapter:verse reversal `٩:٧`/`٩:٣٧-١١`, L208 `Barak` dropped Deborah & Jael, L382 `Asa` = `ك` → `آسا`, catastrophic homonyms `Job`/`Lot`/`Ham`/`Baasha`/`Jabal`/`Jubal`/`Zillah`/`Tiberius`/`Laban`/`Mahalath`/`Basemath`/`Medan`/`Jeush`/`Kedemah`/`Tebah`/Song dynasties/`Vandals`, voice/idiom blunders on `69weeks`/`cornelius`/`jesus_service`/`ransom`/`7times2`/`missionary2`/`king_north5` `(w20 May)`/`argenteus`/`p52`/`affliction`, untranslated `gilgamesh`/`ur3`/`hammurabi`/`Manetho`/`QfR`, ZWSP + duplicate on L155 `Ibn-Sina`, duplicated token on L64 `septuagint`, mangled `-ite` ethnonyms L320–L327, NWT biblical names, and footnote/grammar fixes.)
2. **AR-2: Era marker standard (`ق.م.` / `ب.م.` vs. `ق.م.` / `م.` vs. `ق‌م` / `ب‌م`)**: Standardize all 8 mixed era variants (`ق.م.`, `ق‌م` with ZWNJ, `قم`, `قبل الميلاد`, `م.`, `م`, `بم`, `ب‌م` with ZWNJ) to **`ق.م.` / `ب.م.`** (JW Arabic NWT standard without invisible ZWNJ characters, avoiding `قم`/`بم` homographs) or **`ق.م.` / `م.`** (matching existing L5 `ق.م.` and L6 `م.`), and remove the spurious `م` on L30 (`ww1`) and L31 (`ww2`)?
3. **AR-3: Circa marker & numeral script (`نحو` vs. `حوالي`; `0–9` vs. `٠–٩`)**:
   - Standardize all `ج.`/`ج`/`حوالي` circa markers to **`نحو`** (compact, used on `jw.org/ar`) or **`حوالي`** (already on L75, L130)?
   - Standardize dictionary digits to **Western Arabic (`0–9`)** (majority, 163 rows) or **Eastern Arabic-Indic (`٠–٩`)** (28 rows, matching `reportlab_6000.py`), eliminating the 7 mixed-digit cells (L21, L45, L162, L435–L438)?
4. **AR-4: Standalone Judges/Kings case endings & `أورشليم` vs. `القدس`**:
   - Strip the inconsistent Bible-verse grammatical case endings (`-u`/`-a`) on `checked=True` rows L205–L220 (keeping either internal-only tashkeel like L181–L204 or clean unvoweled names)?
   - Standardize `القدس` (L36, L46, L47, L446, L449, L453) to JW Arabic NWT **`أورشليم`** (and fix missing hamza `اورشليم` on L45, L48)?
