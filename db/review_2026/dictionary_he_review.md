# Audit & Proposed Fixes for `db/dictionary_he.csv` (Branch `6.12`)

## Applied Status (2026-12-07, branch 6.12)

- **Applied:** **241 active rows** updated in `column 1` (`text`) of [dictionary_he.csv](../dictionary_he.csv); header, 33 `deprecated` rows, `L2 version = '6.12'`, and all non-text columns (`c != 1`) preserved unchanged.
- **Confirmed conventions applied:**
  - **HE-1:** Applied all unambiguous fixes across Sections 1–3 & 5 (`L3 pdf_title` removed `דמיונית`, `L208 Barak` restored `ברק, דבורה, יעל`, `L212` `יפתח`, `L382` `אסא`, footnote fixes `L354`/`L361`/`L363`/`L355` removing `כוסית`, homonyms `חם`/`לוט`/`איוב`/`נח`/`עבר`/`טאנג`/`סונג`/`סין`, active-voice inversions, `L11 to` `ל` → `עד`, untranslated English/Latin/cuneiform entries, OT genealogy names, stripped `\u200b\u200b` on `L368` while preserving valid Hebrew nikud on `L16`, `L233`, `L260`, `L316`, `L440`).
  - **HE-2:** Standardized era markers to JW Hebrew NWT **`לפנה"ס` / `לספירה`** (fixing `L6 CE` and `L88 31 B.C.E.`, dropping hallucinated `לספירה` on `L30`/`L31`/`L77`/`L145`, and compacting `לפני הספירה` boxes to `לפנה"ס`).
  - **HE-3:** Localized 25 broken circa markers (`ג.`/`כ.`/`כ ` → `כ-`, plus `L75`/`L78`), verse markers `(v5)`–`(v31a)` in `L86`/`L88`/`L92` → `(פס׳ 5)` etc., `L95 (w20 May)` → `(המצפה מאי 2020)`, and Scripture citations to JW Hebrew NWT format (`<ספר> <פרק באותיות עם גרש/גרשיים>:<פסוק בספרות>`).
  - **HE-4:** Standardized JW Hebrew NWT terminology (`המשיח`/`ישוע` instead of `ישו` on `L65`, `המון רב` on `L141`, `אחרית הסדר העולמי` on `L96`, `מדי ופרס` on `L441`, `המעצמה העולמית האנגלו-אמריקנית` on `L90`/`L132`/`L455`, `משה` on `L204`/`L227`).
- **Verification:** Passed — 573 lines (1 header + 572 rows), 15 columns per row, LF (`\n`) line endings, 3/3 cuneiform parity (`gilgamesh`, `ur3`, `hammurabi`), `Barak` restored, `L19 age_kings` preserved, zero `\u200b` ZWSP, valid nikud intact.

## Summary of Findings

Out of **539 active translatable rows** in [dictionary_he.csv](../dictionary_he.csv) (plus 33 `deprecated` rows, 572 data rows total, 15 columns, LF line endings), only **26 / 539** are marked `checked=True` (all pure-number date ranges on L471–L496). Across the remaining 513 unchecked active rows, **245 active rows** exhibit critical dropped/wrong content, severe Google Translate homonym & active-voice blunders, untranslated English/Latin/cuneiform labels, garbled footnotes (`*_fn`), English phonetic transliterations of Hebrew biblical names, bogus `ג.`/`כ.` circa markers, `לִספִירַת הַנוֹצרִים` ("Christian era") instead of JW NWT `לספירה`, and two invisible ZWSP characters (`\u200b\u200b` on L368).

*(Note on Unicode NFD & Hebrew nikud: 6 active rows — `L16`, `L233`, `L260`, `L315`, `L316`, `L440` — differ under `unicodedata.normalize('NFC', t)` only because of combining-mark ordering between shin/sin/dagesh dots and vowel points. Five of these (`שָׁנָה`, `פָּרַס`, `עֵשָׂו/`, `כְּנַעַן`, `בָּבֶל`) are valid pointed Hebrew and should **not** be stripped; only `L315` `Ham` (`בְּשַׂר חֲזִיר`, "pork") is a mistranslation that must be replaced with `חם`.)*

| Issue Category | Affected Active Rows | Examples |
|---|---:|---|
| **1. Critical factual, copy-paste & dropped-content bugs** | 8 | `pdf_title` (L3): **`דמיונית`** ("**imaginary** human history"!); `pdf_subject` (L4): truncated (dropped `4000 B.C.E. to present`); `Barak` (L208): **dropped דבורה and יעל**; `Jephthah` (L212): **`יפת`** (= Japheth instead of **`יפתח`**); `Asa` (L382): **`כ`** ("like/as"); `Casluh_fn` (L354): dropped chapter `1:`; `Teman_fn` (L361): wrong chapter **`ל"ב`** (32 instead of 42 `מ"ב`); `Heth_fn` (L363): wrong verse **`כ"א`** (21 instead of 20 `כ'`) |
| **2. Severe Google Translate blunders** | 33 | `Ham` (L315): **`בְּשַׂר חֲזִיר`** ("**pork**"!); `Lot` (L244): **`מִגרָשׁ`** ("**parking lot / land plot**"!); `Job` (L226): **`עבודה`** ("**work/employment**"!); `Noah` (L190): **`נועה`** (modern female **Noa** instead of **`נח`**); `Eber` (L194): **`איבר`** ("**organ/limb**"!); `tang-dynasty1_c` (L128): **`רֵיחַ חָרִיף`** ("**pungent smell**"!); `southern-song_c` / `northern-song_c` (L509–510): **`שיר דרומי`/`צפוני`** ("**musical song**"!); `three-kingdoms_c` / `sixteen-kingdoms_c` (L520–521): **`חרסינה`** ("**porcelain**"!); `69weeks` (L15): **`הטביל את סתיו`** (active voice "Jesus baptized Autumn"!); `joseph_sold` (L82): **`מכר`** (active "Joseph sold"!); `Teotihuacan` (L148): **`בונות`** (active "pyramids build"!); `king_north5` (L95): `(w20 May)` → **`(20 במאי)`** ("May 20th"!); `daniel2_4` (L448): **`גזרות כורש חוזרות`** ("Cyrus's decrees come back"!); `mesha_stele` (L116): **`משה סטלה`** ("Moses Stella"!); `lachish_letters` (L114): **`אותיות לכיש`** ("alphabet letters"!); `Cush_fn` (L355): **`אתיופית [כוסית]`** (fem. sg. + Hebrew slang slur!) |
| **3. Untranslated English/Latin, footnotes (`*_fn`) & biblical/historical names** | 97 | Untranslated `Gilgamesh and Aga` (L117), `Ur III dynasty` (L151), `Hammurabi` (L152), `Desiderius Erasmus` (L53), `Tyndale` (L55), `Suryavarman`/`Angkor Wat` (L98), `The Histories` (L106), `Sîn-lēqi-unninni` (L118), `Wu Zhou` (L127), `Nguyễn` (L167), `Basemath` (L278), `Hivite` (L322), `Arvadite` (L325), `Oxyrhynchus Papyri` (L504), `Teotihuacan` (L530), `Lê` (L536), `Covid 19` (L502); 16 more `*_fn` footnotes (L349–369); 59 garbled/phonetic OT names (`ג'ארד`, `ז'איר`, `סמואל`, `כיילב`, `רייצ'ל`, `ג'ידלאף`, `ג'וש`, `ג'לם`, `ג'טור`, `ג'וקשן`, `ג'וקטן`, `ג'ראח`, `ג'ובב`, `מחוג'אל`, `ג'בל`, `ג'ובל`, `ג'ואחאז`, `אמוריט`, `סיניטי`, etc.); `כתר ארם צובא` (L171), `נקבת השילוח` (L131), `ועידת ניקיאה הראשונה` (L503) |
| **4. Era markers, circa `ג.`/`כ.`, verse markers `(v5)` & JW Hebrew NWT consistency** | 86 | `CE` (L6): **`לִספִירַת הַנוֹצרִים`** ("Christian era" → JW NWT **`לספירה`**); `king_south` (L88): untranslated `31 B.C.E.` + `Actium`; hallucinated `לספירה` on L30, L31, L77, L145; **25 bogus circa markers** (`ג.` in 18 rows, `כ.` in 6 rows, `כ ` in L108) → `כ-` or `בערך`; raw `(v5)`–`(v31a)` in L86, L88, L92; `ישו` → `ישוע` (L65); `קהל גדול` → `המון רב` (L141); `סיום מערכת הדברים` → `אחרית הסדר העולמי` (L96); `משה רבנו` → `משה` (L204, L227); `פיטר ב'` → `פטרוס ב'` (L139); `מאט` → `מתי` (L179); mixed Bible ref styles |
| **5. Grammar, prepositions, typography & Unicode cleanup** | 21 | `to` (L11): dangling prefix `ל` → **`עד`** (`4026 עד 3096`); L368 `\u200b\u200b` ZWSP (counted in §3, fixed in §5); stray periods on L14, L20, L44; missing `ב-` on L180 (`ו-125,000` → `וב-125,000`); missing `תורגם` on L64; missing `ב` on L74 (`בעודו גלות` → `בעודו בגלות`); stative `בנוי` → `נבנה` (L100); Chinese dynasty order/gender (`מערב ג'ואו`→`ג'ואו המערבית`, `האן המערבי`→`האן המערבית`, `שושלות דרום`→`שושלות דרומיות`) |

---

## 1. Critical Factual, Copy-Paste & Dropped-Content Bugs

| Line | Key | English | Current `text` | Proposed Fix | Issue |
|---:|---|---|---|---|---|
| 3 | `pdf_title` | 6,000 Years of Human History — A Timeline | `6000 שנות היסטוריה אנושית דמיונית` | `6,000 שנות היסטוריה אנושית — ציר זמן` | Hallucinated **`דמיונית`** ("**imaginary** human history"!) |
| 4 | `pdf_subject` | Timeline of human history from 4000 B.C.E. to present | `ציר הזמן של המין האנושי` | `ציר זמן של ההיסטוריה האנושית מ-4000 לפנה"ס עד היום` | Truncated (dropped `from 4000 B.C.E. to present`) |
| 208 | `Barak` | Barak, Deborah, Jael | `ברק` | `ברק, דבורה, יעל` | **Dropped Deborah and Jael** |
| 212 | `Jephthah` | Jephthah | `יפת` | `יפתח` | **`יפת` is Japheth** (duplicated L332); Judges 11:1 is **`יפתח`** |
| 354 | `Casluh_fn` | 6) Philistines: 1 Chronicles 1:12 | `6) פלשתים: דברי הימים א' 12` | `6) פלשתים: דברי הימים א׳ א׳:12` | **Dropped chapter `1:`** (reads "1 Chronicles 12") |
| 361 | `Teman_fn` | 13) Temanites: Job 42:7 | `יג) תמני: איוב ל"ב ז` | `13) תימנים: איוב מ״ב:7` | **Wrong chapter `ל"ב` (32)** instead of **`מ״ב` (42)**; also `תמני` ("Yemenite") → `תימנים` and `יג)` → `13)` |
| 363 | `Heth_fn` | 15) Hittites: Genesis 15:20 | `15) חתים: בראשית ט"ו, כ"א` | `15) חתים: בראשית ט״ו:20` | **Wrong verse `כ"א` (21)** instead of **20 (`כ'`)** |
| 382 | `Asa` | Asa | `כ` | `אסא` | Google read `"As a"` as Hebrew prefix **`כ`** ("like/as") |

---

## 2. Severe Google Translate Blunders

| Line | Key | English | Current `text` | Proposed Fix | Issue |
|---:|---|---|---|---|---|
| 15 | `69weeks` | Jesus baptized autumn 29 C.E. | `ישוע הטביל את סתיו 29 לספירה.` | `ישוע נטבל בסתיו 29 לספירה` | **Active voice `הטביל את`** ("Jesus baptized autumn"!) → passive **`נטבל`** |
| 29 | `7times2` | 7 times – 2520 years to the Messianic Kingdom 1914 C.E. (Daniel 4:23) | `7 פעמים – 2520 שנה לממלכת המשיח 1914 לספירה (דניאל ד':23)` | `7 עיתים – 2520 שנה עד למלכות המשיח 1914 לספירה (דניאל ד׳:23)` | **`פעמים`** = "7 occurrences/7×"; JW Hebrew NWT Daniel 4:23 uses **`עיתים`** |
| 58 | `ransom` | Middle of week “sacrifice to cease” Daniel 9:27 | `אמצע השבוע "הקרבה להפסיק" דניאל ט' 27` | `חצי השבוע "זבח ומנחה ישבית" (דניאל ט׳:27)` | Literal gibberish `"offering to stop"`; JW Hebrew NWT Dan 9:27 has **`זבח ומנחה ישבית`** |
| 82 | `joseph_sold` | Joseph sold as a slave at the age of 17 – Gen 37:2 | `יוסף מכר כעבד בגיל 17 - בראשית 37:2` | `יוסף נמכר לעבד בגיל 17 – בראשית ל״ז:2` | **Active voice `מכר`** ("Joseph sold [someone]"!) → passive **`נמכר`** |
| 83 | `affliction` | 400-year affliction (Acts 7:6) – Ishmael 1913 B.C.E. | `גרימת 400 שנה (מעשי השליחים ז':6) - ישמעאל 1913 לפנה"ס` | `עינוי של 400 שנה (מעשי השליחים ז׳:6) – ישמעאל 1913 לפנה"ס` | **`גרימת`** = "causing/inflicting" (leftover from old `infliction` key); JW NWT Acts 7:6 uses **`עינוי`** |
| 95 | `king_north5` | Russia since 2017 (w20 May) | `רוסיה מאז 2017 (20 במאי)` | `רוסיה מאז 2017 (המצפה מאי 2020)` *(or `(w20 מאי)` — see HE-3)* | Google misread Watchtower ref `(w20 May)` as calendar date **"May 20th"** (`20 במאי`)! |
| 101 | `affliction1` | 400-year affliction | `גרימת 400 שנה` | `עינוי של 400 שנה` | Same blunder as L83 |
| 104 | `Moab` | Moab (older daughter) | `מואב (בת גדולה)` | `מואב (הבת הבכורה)` | Literal `"big daughter"` instead of **`הבת הבכורה`** ("older/firstborn daughter") |
| 114 | `lachish_letters` | Lachish letters c. 590 B.C.E. | `אותיות לכיש ג. 590 לפנה"ס` | `מכתבי לכיש כ-590 לפנה"ס` | **`אותיות`** = "alphabet characters" instead of **`מכתבי`** ("letters/epistles") + bogus `ג.` |
| 116 | `mesha_stele` | Mesha Stele (Moabite stone) c. 840 B.C.E. | `משה סטלה (אבן מואבית) ג. 840 לפנה"ס` | `מצבת מישע (האבן המואבית) כ-840 לפנה"ס` | Read `Mesha Stele` as a person **"Moses Stella"** (`משה סטלה`)! |
| 128 | `tang-dynasty1_c` | Tang | `רֵיחַ חָרִיף` | `טאנג` | **`רֵיחַ חָרִיף`** = "pungent smell / sharp flavor" (`tang`)! |
| 148 | `Teotihuacan` | Largest city in the Americas, pyramids built c. 200 C.E. | `העיר הגדולה ביותר ביבשת אמריקה, פירמידות בונות כ. שנת 200 לספירה` | `העיר הגדולה ביותר ביבשת אמריקה, פירמידות נבנות כ-200 לספירה` | **Active voice `בונות`** ("pyramids are building") → passive **`נבנות`** |
| 159 | `xia-dynasty2` | c. 2070 – c. 1600 B.C.E.; era first alluded to during the Western Zhou period | `ג. 2070 - ג. 1600 לפני הספירה; עידן רמז לראשונה בתקופת ג'ואו המערבית` | `כ-2070 – כ-1600 לפנה"ס; תקופה שהוזכרה לראשונה בתקופת ג׳ואו המערבית` | **Active voice `רמז`** ("era hinted") + bogus `ג.` |
| 190 | `Noah` | Noah | `נועה` | `נח` | Feminine modern name **Noa** (`נועה`) instead of biblical **`נח`**! |
| 194 | `Eber` | Eber | `איבר` | `עבר` | **`איבר`** = "body organ / limb"! Biblical name is **`עבר`** |
| 226 | `Job` | Job | `עבודה` | `איוב` | **`עבודה`** = "work / employment"! Biblical name is **`איוב`** |
| 244 | `Lot` | Lot | `מִגרָשׁ` | `לוט` | **`מִגרָשׁ`** = "parking lot / plot of land"! Biblical name is **`לוט`** |
| 271 | `Milcah2` | Chesed, Hazo, | `חסד, חזו,` | `כשד, חזו,` | **`חסד`** = "grace/kindness"; Gen 22:22 is **`כשד`** |
| 282 | `Shammah` | Shammah | `שממה` | `שמה` | **`שממה`** = "desolation/wasteland"; Gen 36:13 is **`שמה`** |
| 283 | `Mizzah` | Mizzah | `מצה` | `מזה` | **`מצה`** = "matzah"; Gen 36:13 is **`מזה`** |
| 290 | `Korah` | Korah | `קורה` | `קרח` | **`קורה`** = "beam / happening"; Gen 36:5 is **`קרח`** |
| 300 | `Dumah_Massa` | Dumah, Massa | `דומה, מאסה` | `דומה, משא` | **`מאסה`** = "mass / essay"; Gen 25:14 is **`משא`** |
| 315 | `Ham` | Ham | `בְּשַׂר חֲזִיר` | `חם` | **`בְּשַׂר חֲזִיר`** = "**pork / pig meat**"!! |
| 330 | `Mizraim` | Mizraim | `מזרחים` | `מצרים` | **`מזרחים`** = "Easterners / Mizrahi Jews"; Gen 10:6 is **`מצרים`** |
| 336 | `Elam` | Elam | `עלם` | `עילם` | **`עלם`** = "lad / youth"; Gen 10:22 is **`עילם`** |
| 340 | `Hazarmaveth` | Hazarmaveth | `הזמררת` | `חצרמות` | Garbled gibberish **`הזמררת`**; Gen 10:26 is **`חצרמות`** |
| 355 | `Cush_fn` | 7) Ethiopians [Cushites]: 2 Kings 19:9 | `7) אתיופית [כוסית]: מלכים ב' יט:9` | `7) אתיופים [כושים]: מלכים ב׳ י״ט:9` | Feminine singular + **`כוסית`** (offensive modern slang!) instead of **`כושים`** |
| 392 | `Baasha` | Baasha | `באשה` | `בעשא` | **`באשה`** ("in a woman / stench") instead of 1 Kgs 15:16 **`בעשא`** |
| 448 | `daniel2_4` | Cyrus decrees return | `גזרות כורש חוזרות` | `כורש מוציא צו לשיבת` | Read `decrees` as plural noun & `return` as verb: **"Cyrus's decrees come back"**! |
| 509 | `southern-song_c` | Southern Song | `שיר דרומי` | `סונג הדרומית` | **`שיר דרומי`** = "Southern song/poem (music)"! |
| 510 | `northern-song_c` | Northern Song | `שיר צפוני` | `סונג הצפונית` | **`שיר צפוני`** = "Northern song/poem (music)"! |
| 520 | `three-kingdoms_c` | China | `חרסינה` | `סין` | **`חרסינה`** = "porcelain / fine china"! |
| 521 | `sixteen-kingdoms_c` | China | `חרסינה` | `סין` | **`חרסינה`** = "porcelain / fine china"! |

---

## 3. Untranslated English/Latin, Footnotes (`*_fn`) & Biblical/Historical Proper Names

### A. Untranslated Entries & Historical Terms (22 rows)

| Line | Key | English | Current `text` | Proposed Fix | Issue |
|---:|---|---|---|---|---|
| 53 | `erasmus` | Greek text of Christian Greek Scriptures published by Desiderius Erasmus of Rotterdam 1516 | `טקסט יווני של כתבים יווניים נוצריים שפורסם על ידי Desiderius Erasmus מרוטרדם 1516` | `הטקסט היווני של כתבי־הקודש המשיחיים היווניים שפרסם דזידריוס ארסמוס מרוטרדם, 1516` | Untranslated `Desiderius Erasmus` + JW term `כתבי־הקודש המשיחיים היווניים` |
| 55 | `tyndale` | English Bible translation by Tyndale 1536 | `תרגום תנ"ך לאנגלית מאת Tyndale 1536` | `תרגום המקרא לאנגלית מאת טינדייל, 1536` | Untranslated `Tyndale` (`טינדייל`) |
| 98 | `suryavarman2` | King Suryavarman II builds Angkor Wat 1113-1150 | `המלך Suryavarman השני בונה את Angkor Wat 1113-1150` | `המלך סוריאוורמן השני בונה את אנגקור ואט 1113–1150` | Untranslated `Suryavarman` and `Angkor Wat` |
| 106 | `Herodotus` | Herodotus c. 484–425 B.C.E., writes The Histories | `הרודוטוס ג. 484 – ג. 425 לפני הספירה, כותב The Histories` | `הרודוטוס כ-484 – כ-425 לפנה"ס, כותב את "ההיסטוריות"` | Untranslated `The Histories` + bogus `ג.` |
| 117 | `gilgamesh` | Gilgamesh and Aga 𒇽𒆥𒄄𒀀𒀝𒂵 | `Gilgamesh and Aga 𒇽𒆥𒄄𒀀𒀝𒂵` | `גילגמש ואגה 𒇽𒆥𒄄𒀀𒀝𒂵` | Untranslated English (cuneiform intact, preserve byte-for-byte) |
| 118 | `epic_gilgamesh` | Epic of Gilgamesh (Sîn-lēqi-unninni) | `אפוס גילגמש (Sîn-lēqi-unninni)` | `עלילות גילגמש (סין-לקי-אוניני)` | Untranslated Akkadian author name |
| 127 | `wu-zhou` | 690-705 Wu Zhou | `690-705 Wu Zhou` | `690-705 וו ג׳ואו` | Untranslated `Wu Zhou` |
| 129 | `gonghe` | Gonghe Regency 841-828 B.C.E. | `גונגה ריג'נסי 841-828 לפני הספירה` | `עוצרות גונגחה 841–828 לפנה"ס` | Anglicism `ריג'נסי` → `עוצרות` |
| 131 | `siloam-tunnel` | Hezekiah extends Siloam tunnel | `חזקיהו מאריך את מנהרת סילועם` | `חזקיהו מאריך את נקבת השילוח` | Misspelled/Anglicized `סילועם` → standard Hebrew **`נקבת השילוח`** |
| 133 | `Manetho` | Manetho writes Aegyptiaca | `מנת'ו כותב אגיפדיאקה` | `מנתון כותב את "אגיפטיאקה"` | Misspelled **`מנת'ו`** (`מנתון`) and **`אגיפדיאקה`** (`אגיפטיאקה`) |
| 149 | `Dionysius_Exiguus` | Dionysius Exiguus, inventor of Anno Domini | `דיוניסיוס אקסיגוס, ממציא אנו דומיני` | `דיוניסיוס אקסיגואוס, ממציא ספירת הנוצרים (Anno Domini)` | Phonetic `אקסיגוס` + unexplained `אנו דומיני` |
| 151 | `ur3` | Ur III Dynasty 𒋀𒀕𒆠 | `Ur III dynasty 𒋀𒀕𒆠` | `שושלת אור השלישית 𒋀𒀕𒆠` | Untranslated English (cuneiform intact, preserve byte-for-byte) |
| 152 | `hammurabi` | Hammurabi 𒄩𒄠𒈬𒊏𒁉 | `Hammurabi 𒄩𒄠𒈬𒊏𒁉` | `חמורבי 𒄩𒄠𒈬𒊏𒁉` | Untranslated English (cuneiform intact, preserve byte-for-byte) |
| 167 | `nguyen_dynasty_c` | Nguyễn | `Nguyễn` | `נגויין` | Untranslated Vietnamese |
| 171 | `aleppo_codex` | Aleppo Codex c. 920 | `קודקס חאלב ג. 920` | `כתר ארם צובא כ-920` | Standard Hebrew name is **`כתר ארם צובא`** (plus bogus `ג.`) |
| 172 | `vandals` | Kingdom of the Vandals and Alans 435 – 534 | `ממלכת הוונדלים והאלנס 435 – 534` | `ממלכת הוונדלים והאלאנים 435–534` | Raw English plural `אלנס` → `אלאנים` |
| 502 | `covid19` | Covid-19 | `Covid 19` | `קוביד-19` | Untranslated Latin script (or `COVID-19` if kept in Latin) |
| 503 | `nicaea1` | First Council of Nicaea | `המועצה הראשונה של ניקאה` | `ועידת ניקיאה הראשונה` | `מועצה` ("municipal council") → **`ועידת ניקיאה הראשונה`** |
| 504 | `oxyrhynchus` | Oxyrhynchus Papyri | `Oxyrhynchus Papyri` | `פפירוסי אוקסירינכוס` | Untranslated English |
| 530 | `Teotihuacan_c` | Teotihuacan | `Teotihuacan` | `טאוטיוואקאן` | Untranslated Latin script |
| 536 | `le_dynasty_c` | Lê dynasty | `שושלת Lê` | `שושלת לה` | Half-untranslated `Lê` |
| 537 | `revival_le_dynasty_c` | Trịnh lords and Nguyễn lords | `אדוני טרונה ואדוני נגויאן` | `אדוני טרין ואדוני נגויין` | `Trịnh` garbled as `טרונה` → `טרין` |

*(Also note L88 `Actium`/`31 B.C.E.` and L135 `QfR` in §4 below.)*

### B. Footnotes Cluster (L349–L369; 16 remaining rows + 4 in §§1–2)

Every footnote mixes numbering (`1)` vs `יג)`/`טז)`/`יט)`), inconsistent citation formats (`105:23`, `יג, ג`, `יב יב`, `כז 23`, `ט 2`), garbled demonyms (`אלמים`, `היווי`, `לידיים`), and L368 contains **two invisible `\u200b` zero-width spaces**:

| Line | Key | Current `text` | Proposed Fix | Issues |
|---:|---|---|---|---|
| 349 | `Ham_fn` | `1) מצרים: תהילים 105:23` | `1) מצרים: תהילים ק״ה:23` | Mixed Arabic chapter (standardize to JW `ק״ה:23` — see HE-3) |
| 350 | `Canaan_fn` | `2) כנענים: יהושע יג, ג` | `2) כנענים: יהושע י״ג:3` | Missing gershayim, comma ref |
| 351 | `Aram_fn` | `3) ארמים: הושע יב יב` | `3) ארמים: הושע י״ב:12` | Missing gershayim & colon |
| 352 | `Elam_fn` | `4) אלמים: עזרא ד ט` | `4) עילמים: עזרא ד׳:9` | Wrong spelling `אלמים` → **`עילמים`** + missing colon/geresh |
| 353 | `Asshur_fn` | `5) אשורים: יחזקאל כז 23` | `5) אשורים: יחזקאל כ״ז:23` | Missing gershayim & colon |
| 356 | `Edom_fn` | `8) אדומים: במדבר כ', י"ד-יז` | `8) אדומים: במדבר כ׳:14–17` | Citation consistency |
| 357 | `Moab_fn` | `9) מואבים: דברים כג, ג, ד` | `9) מואבים: דברים כ״ג:3, 4` | Citation consistency |
| 358 | `Ammon_fn` | `10) בני עמון: יהושע יב, ב` | `10) עמונים: יהושע י״ב:2` | `בני עמון` (or keep) + citation consistency |
| 359 | `Midian_fn` | `11) מדיינים: במדבר 31:2, 3` | `11) מדינים: במדבר ל״א:2, 3` | Biblical spelling `מדינים` + citation consistency |
| 360 | `Amalek_fn` | `12) עמלקים: שמואל א' ט"ו, ב` | `12) עמלקים: שמואל א׳ ט״ו:2` | Citation consistency |
| 362 | `Sidon_fn` | `14) צידונים: זכריה ט 2` | `14) צידונים: זכריה ט׳:2` | Missing geresh & colon |
| 364 | `Jebusite_fn` | `טז) היבוסים: יהושע ט"ו:63` | `16) יבוסים: יהושע ט״ו:63` | Hebrew numeral `טז)` → `16)`, remove definite `ה` |
| 366 | `Lud_fn` | `17) לידיים: דברי הימים א' 1:17` | `17) לודים: דברי הימים א׳ א׳:17` | `לידיים` ("Lydians" phonetic) → biblical **`לודים`** (`לוּדִים`) |
| 367 | `Ishmael_fn` | `18) ישמעאלים: בראשית ל"ז:27` | `18) ישמעאלים: בראשית ל״ז:27` | Consistent geresh/gershayim |
| 368 | `Amorite_fn` | `יט) אמורי: שופטים ו, \u200b\u200bי` | `19) אמורים: שופטים ו׳:10` | **2 ZWSP (`\u200b\u200b`)** + `יט)` → `19)` + sg. `אמורי` → `אמורים` |
| 369 | `Hivite_fn` | `20) היווי [גבעון]: יהושע ט:3, 7` | `20) חיווים [גבעון]: יהושע ט׳:3, 7` | Gibberish **`היווי`** ("Hivite") → **`חיווים`** |

*(L354, L355, L361, L363 are in §§1–2 above; L365 `Judith` `יהודית?` is accurate.)*

### C. Biblical Genealogies, Judges & Kings (59 rows, excluding 14 homonyms in §§1–2)

Google Translate systematically transliterated English phonetic pronunciations (using `ג'` for English `J`, `ט` for `T`, `ק` for `C`, `ס` for `S`) or English `-ite` suffixes instead of the original Hebrew Bible spellings:

- **Patriarchs, Judges & Cain's line:**
  - L182 `Seth`: `סת'` → **`שת`**
  - L186 `Jared`: `ג'ארד` → **`ירד`**
  - L192 `Arpachshad`: `ארפחשד` → **`ארפכשד`**
  - L197 `Serug`: `סרוג` → **`שרוג`**
  - L210 `Tola`: `טולה` → **`תולע`**
  - L211 `Jair`: `ז'איר` → **`יאיר`**
  - L213 `Ibzan`: `איבזן` → **`אבצן`**
  - L217 `Samuel`: `סמואל` → **`שמואל`**
  - L229 `caleb2`: `כיילב` → **`כלב`**
  - L242 `Reumah`: `רעומה` → **`ראומה`**
  - L250 `Rachel`: `רייצ'ל` → **`רחל`**
  - L268 `Gad`: `גאד` → **`גד`**
  - L373 `Mehujael`: `מחוג'אל` → **`מחויאל`**
  - L375 `Jabal`: `ג'בל` → **`יבל`**
  - L376 `Jubal`: `ג'ובל` → **`יובל`**
  - L377 `Zillah`: `זילה` → **`צלה`** *(or `צילה`)*
  - L378 `Tubal-cain`: `טובל-קין` → **`תובל-קין`**
- **Kings of Israel & Judah:**
  - L400 `Jehoahaz2`: `ג'ואחאז` → **`יהואחז`**
  - L423 `Pekah`: `פקה` → **`פקח`**
- **Genesis 10, 22, 25, 36 genealogies & Canaanite nations:**
  - L270 `Milcah1`: `עוז, בוז, קמואל,` → **`עוץ, בוז, קמואל,`**
  - L272 `Milcah3`: `פילדש, ג'ידלאף` → **`פלדש, ידלף`**
  - L274 `Gaham`: `גאהם` → **`גחם`**
  - L275 `Tahash`: `טהאש` → **`תחש`**
  - L277 `Mahalath`: `מהלת/` → **`מחלת/`**
  - L278 `Basemath`: `Basemath` → **`בשמת`** *(untranslated English!)*
  - L279 `Reuel`: `ראואל` → **`רעואל`**
  - L280 `Nahath`: `נהאת` → **`נחת`**
  - L286 `Teman`: `תמן` → **`תימן`**
  - L287 `Omar`: `עומר` → **`אומר`** *(Gen 36:11 `אוֹמָר`)*
  - L288 `Zepho`: `זפו` → **`צפו`**
  - L291 `Korah_Gatam`: `קורח, גתם` → **`קורח, געתם`**
  - L293 `Oholibamah`: `אוהליבאמה` → **`אהליבמה`**
  - L294 `Jeush`: `ג'וש` → **`יעוש`**
  - L295 `Jalam`: `ג'לם` → **`יעלם`**
  - L296 `Nebaioth`: `נבאיות` → **`נביות`**
  - L297 `Kedar`: `קידר` → **`קדר`**
  - L299 `Adbeel_Mibsam`: `אדביל, מיבסם` → **`אדבאל, מבשם`**
  - L302 `Tema`: `תמה` → **`תימא`**
  - L303 `Jetur`: `ג'טור` → **`יטור`**
  - L304 `Naphish`: `נאפיש` → **`נפיש`**
  - L305 `Kedemah`: `קדם` → **`קדמה`**
  - L308 `Jokshan`: `ג'וקשן` → **`יקשן`**
  - L310 `Midian`: `מדיין` → **`מדין`**
  - L311 `Ishbak`: `אישבק` → **`ישבק`**
  - L312 `Shuah`: `שועה` → **`שוח`**
  - L318 `Heth`: `הית'` → **`חת`**
  - L320 `Amorite`: `אמוריט` → **`אמורי`** *(English `-ite`)*
  - L321 `Girgashite`: `ג'ירגאשיט` → **`גרגשי`** *(English `-ite`)*
  - L322 `Hivite`: `Hivite` → **`חיווי`** *(or `חוי`; untranslated English!)*
  - L323 `Arkite`: `ארקיט` → **`ערקי`** *(English `-ite` + wrong initial letter)*
  - L324 `Sinite`: `סיניטי` → **`סיני`** *(English `-ite`)*
  - L325 `Arvadite`: `Arvadite` → **`ארוודי`** *(or `ארודי`; untranslated English!)*
  - L326 `Zemarite`: `זמריט` → **`צמרי`** *(English `-ite` + wrong initial letter)*
  - L331 `Casluh`: `קאסלוח` → **`כסלחים`** *(or `כסלוח`)*
  - L337 `Joktan`: `ג'וקטן` → **`יקטן`**
  - L341 `Jerah`: `ג'ראח` → **`ירח`**
  - L344 `Diklah_Obal`: `דקלה, אובל` → **`דקלה, עובל`** *(Gen 10:28 `עוֹבָל`)*
  - L346 `Sheba_Ophir`: `שיבא, אופיר` → **`שבא, אופיר`**
  - L348 `Jobab`: `ג'ובב` → **`יובב`**

---

## 4. Era Markers, Circa `ג.`/`כ.`, Verse Markers `(v5)` & JW Hebrew NWT Consistency

### A. Era Markers (`לפנה"ס` / `לספירה`)
Verified on `jw.org/he`: official JW Hebrew publications use **`לפנה"ס`** (or full `לפני הספירה`) for B.C.E. and **`לספירה`** for C.E.:
- **L6 `CE` (critical JW NWT fix):** `לִספִירַת הַנוֹצרִים` ("of the Christian era" / AD) → **`לספירה`**! (Used dynamically by `python/6000.py` across period labels.)
- **L88 `king_south`:** untranslated `31 B.C.E.` (and `Actium`) → `31 לפנה"ס` (`...עד קרב אקטיום, 31 לפנה"ס`).
- **Hallucinated `לספירה`** (English has no `C.E.`): L30 (`ww1`: `1914–1918 לספירה`), L31 (`ww2`: `1939–1945 לספירה`), L77 (`mohammed`: `570-632 לספירה`), L145 (`mongol_empire`: `1206 - 1294 לספירה`) → remove `לספירה` for parity with English.
- **Full `לפני הספירה` vs. compact `לפנה"ס`:** Appears in full on L5 (`BCE`), L76, L80, L81, L106, L109–L111, L120, L122, L129, L159, L458 (`539BCE`), L466 (`eastern-zhou`). Recommend standardizing short boxes/labels (especially L458, L466, and optionally L5) to compact **`לפנה"ס`** matching L457, L459–461.

### B. Circa (`ג.` / `כ.` / `כ ` → `כ-` or `בערך`)
The file contains **25 broken circa markers**:
- **18 bogus `ג.` rows** (Google translated `c.` as the 3rd Hebrew letter *Gimel* `ג.`!): L37, L38, L51, L76, L77, L106 (×2), L108, L109 (×2), L110 (×2), L111 (×2), L112 (×2), L114, L115, L116, L120, L121, L159 (×2), L166, L171, L173.
- **6 `כ.` rows** (non-standard abbreviation with period): L35, L36, L39, L40, L41, L148.
- **1 bare `כ `** (missing hyphen): L108 (`תלמי כ 100`).
- **Awkward `בסביבות ה-`** on L75, L78 (`בסביבות ה-563-483` → `כ-563 – כ-483` or `בערך 563–483`).
- **Recommended**: Standardize all circa markers to compact Hebrew **`כ-`** (e.g., `כ-49 לספירה`, `כ-484 – כ-425 לפנה"ס`) or **`בערך`** (already used on L130 and `jw.org/he`).

### C. Verse Markers `(v5)` & Bible Citations
- **Raw English `(v5)`–`(v31a)`** in L86, L88, L92 → convert to **`(פס' 5)`** / **`(פסוק 5)`** (and L88 Roman numerals `I, II, III, IV, V` → `הראשון, השני, השלישי, הרביעי, החמישי`; L94 `40b` → `40ב`).
- **Inconsistent Scripture reference styles:** Currently mixes JW Hebrew NWT style (`דניאל ט׳:25`), Arabic:Arabic (`בראשית 45:11`, `תהילים 90:10`, `ישעיהו 43:10, 12`, `גלטים 3:17`, `דניאל 11:32-39`), and letter:letter (`מלכים א ו, א`, `יחזקאל ל"ח, א, ב...`) across L23–24, L27, L45, L49, L57, L59, L66, L80, L85, L94, L134–141, L157, L162–165, L179, L236, L314, L435–439, L464–465.
- **Book-name errors & mismatches vs. `jw.org/he`:**
  - L139 `armageddon`: **`פיטר ב'`** (English "Peter") → **`פטרוס ב׳`**
  - L179 `tribulation`: **`מאט`** (English "Matt") → **`מתי`**
  - L135 `peace_security`: `1 תסלוניקים` + untranslated `QfR 26/2, 25/11` → **`תסלוניקים א׳`** + `שאלות מהקוראים 26/2, 25/11` (or `שמ״ק`)
  - L138 `anointed`: `א' לקורינתים` / `א' לתסלוניקים` → **`קורינתים א׳`** / **`תסלוניקים א׳`** (matching `jw.org/he` and L41 `טימותיוס ב'`)

### D. JW Hebrew NWT Key Terminology
Verified on `jw.org/he`:
- **L65 `watchtower`**: `נוכחות ישו` + `מגדל השמירה` → JW Hebrew strictly uses **`ישוע`** (never secular `ישו`) / **`המשיח`** (`"המצפה של ציון ומבשר נוכחות המשיח"`).
- **L141 `great_crowd`**: `קהל גדול` → JW NWT Revelation 7:9 is **`המון רב`**.
- **L96 `time_of_end` & L97 `time_of_end2`**: `סיום מערכת הדברים` → JW NWT Matthew 24:3 uses **`אחרית הסדר העולמי`** (or `קץ מערכת הדברים`), and L97 `ימים אחרונים` → **`הימים האחרונים`**.
- **L132 `Angloamerica2`**: `אנגלו-אמריקאי מסומל` (`בחימר`) → **`המעצמה העולמית האנגלו-אמריקנית מסומלת`** (`בחרס`), and L90 (`מעצמה אנגלו-אמריקאית`), L455 (`המעצמה העולמית האנגלו-אמריקנית`).
- **L441 `Medopersia_c`**: `מדו-פרס` → **`מדי ופרס`** (standard JW Hebrew NWT).
- **L204 `Moses` & L227 `moses3`**: `משה רבנו` ("Moses our Rabbi", Rabbinic title) → biblical / JW NWT **`משה`**.
- **L67–L69**: `לתנ"ך` / `התנ"ך` in Christian Greek contexts (`gilead_school`, `new_world_translation1`, `new_world_translation2`) → JW Hebrew uses **`המקרא`** / **`כתבי־הקודש`** (plus quotes around `"תרגום עולם חדש של כתבי־הקודש"`).
- **L137 `sheep_goat`**: `ישפטו` (future) → present **`נשפטים`**, `עיזים` → `עזים` (matching `jw.org/he` Matt 25:32).
- **L462 `70CE`**: `שנת 70 לספירה` → compact `70 לספירה` (matching L457–461, L463).

---

## 5. Grammar, Prepositions, Typography & Script Cleanup

| Line | Key | Current `text` | Proposed Fix | Issue |
|---:|---|---|---|---|
| 11 | `to` | `ל` | `עד` | Dangling prefix `ל` renders `4026 ל 3096 לפני הספירה` in `python/6000.py`! Must be **`עד`** |
| 14 | `temple1` | `ניסן 1513 לפנה"ס לזיו 1034 לפנה"ס.` | `ניסן 1513 לפנה"ס עד זיו 1034 לפנה"ס` | Trailing period + `לזיו` → `עד זיו` |
| 20 | `wilderness` | `ישראל במדבר 1513 עד 1473 לפנה"ס. - 40 שנה` | `ישראל במדבר 1513 עד 1473 לפנה"ס – 40 שנה` | Stray period before dash (`לפנה"ס. -`) |
| 22 | `timespan_judges2` | `זמן השופטים` | `תקופת השופטים` | Literal `זמן` → natural **`תקופת השופטים`** |
| 44 | `event_destruction_samaria` | `חורבן השומרון 740 לפנה"ס. על ידי אשור` | `חורבן שומרון 740 לפנה"ס על ידי אשור` | Stray period mid-sentence (`לפנה"ס.`) + `השומרון` → `שומרון` |
| 46 | `event_temple_rebuilt` | `מקדש בירושלים נבנה מחדש בשנת 515 לפנה"ס.` | `בית המקדש בירושלים נבנה מחדש ב-515 לפנה"ס` | Missing definite `בית המקדש` |
| 47 | `event_jerusalem_rebuilt` | `חומת ירושלים נבנתה מחדש בשנת 455 לפנה"ס.` | `חומת ירושלים נבנתה מחדש ב-455 לפנה"ס` | Trailing period / phrasing consistency with L46 |
| 56 | `king_james` | `קינג ג'יימס תנ"ך 1611` | `תרגום המלך ג׳יימס 1611` | English word order |
| 64 | `septuagint` | `תרגום השבעים LXX` | `תורגם תרגום השבעים (LXX)` | Dropped `translated` |
| 74 | `john` | `יוחנן כותב "התגלות" בעודו גלות בפאטמוס 96-98 לספירה.` | `יוחנן כותב את "ההתגלות" בהיותו בגלות בפטמוס, 96–98 לספירה` | Missing preposition `ב-` (`בעודו גלות`) |
| 100 | `babel` | `מגדל בבל בנוי` | `מגדל בבל נבנה` | Stative adjective `בנוי` ("is built") → passive verb **`נבנה`** |
| 144 | `holy_roman_empire_c` | `האימפריה הרומית הקדושה - לאחר 1512 האימפריה הרומית הקדושה של האומה הגרמנית` | `האימפריה הרומית הקדושה – נודעה לאחר 1512 כהאימפריה הרומית הקדושה של האומה הגרמנית` | Dropped `known as` |
| 158 | `maya_calendar` | `מחושב תחילת לוח השנה של מאיה 11 באוגוסט 3114 לפנה"ס.` | `ראשיתו המחושבת של לוח המאיה, 11 באוגוסט 3114 לפנה"ס` | Ungrammatical masc. `מחושב` before fem. `תחילת` |
| 180 | `timeline_created` | `ציר הזמן הזה נוצר בשנת 2023, השנה החמה ביותר בהיסטוריה האנושית ו-125,000 השנים האחרונות` | `ציר הזמן הזה נוצר ב-2023, השנה החמה ביותר בהיסטוריה האנושית וב-125,000 השנים האחרונות` | Missing preposition `ב-` (`ו-125,000` → **`וב-125,000`**) |
| 368 | `Amorite_fn` | `יט) אמורי: שופטים ו, \u200b\u200bי` | `19) אמורים: שופטים ו׳:10` | *(Counted in §3B)* Remove **2 ZWSP (`\u200b\u200b`)** |
| 449 | `daniel2_5` | `של יהודים לירושלים` | `היהודים לירושלים` | Adjust preposition to pair smoothly with L448 (`כורש מוציא צו לשיבת` + `היהודים לירושלים`) |
| 511 | `western-xia_c` | `מערב שיה` | `שיה המערבית` | Word-order consistency with L159, L518–519 |
| 516 | `western-zhou_c` | `מערב ג'ואו` | `ג׳ואו המערבית` | Word-order consistency with L159 `ג'ואו המערבית` |
| 517 | `eastern-zhou_c` | `מזרח ג'ואו` | `ג׳ואו המזרחית` | Word-order consistency with L516 |
| 518 | `western-han_c` | `האן המערבי` | `האן המערבית` | Gender agreement (`שושלת` is fem., matching L519 `האן המזרחית`) |
| 523 | `southern-dynasties_c` | `שושלות דרום` | `שושלות דרומיות` | Parallel adjective with L522 `שושלות צפוניות` |
| 540 | `lombard_c` | `ממלכת לומברדיה` | `ממלכת הלומברדים` | Parallel ethnic kingdom name (matching L174 `ממלכת הפרנקים`) |

---

## Questions Before Applying Changes

1. **HE-1 — Apply all unambiguous fixes?** (Sections 1–3 & 5: fixing `pdf_title` `דמיונית`, restoring Deborah/Jael on L208, fixing `יפתח`/`אסא`, fixing footnote verse/chapter errors on L354/L361/L363/L355, fixing homonyms `חם`/`לוט`/`איוב`/`נח`/`עבר`/`טאנג`/`סונג`/`סין`/`(המצפה מאי 2020)`, passive voice on L15/L82/L148/L159/L448, `to` `ל`→`עד`, untranslated English/cuneiform entries, OT genealogy names, and removing `\u200b\u200b` on L368 while preserving valid Hebrew nikud.)
2. **HE-2 — Era markers (`לפנה"ס` / `לספירה`)**: Replace `לִספִירַת הַנוֹצרִים` ("Christian era") on L6 and `31 B.C.E.` on L88 with **`לספירה`** / **`לפנה"ס`**, drop hallucinated `לספירה` on L30/L31/L77/L145, and standardize `לפני הספירה` in short boxes (L5, L458, L466, etc.) to compact **`לפנה"ס`** (or keep `לפני הספירה` on L5)?
3. **HE-3 — Circa (`כ-` vs. `בערך`), verse markers & Scripture citations**: Replace bogus `ג.`/`כ.`/`כ ` across 25 rows with compact **`כ-`** (e.g., `כ-484`) or **`בערך`**, replace `(v5)`–`(v31a)` in L86/L88/L92 with **`(פס' 5)`** (or **`(פסוק 5)`**), replace `(w20 May)` on L95 with **`(המצפה מאי 2020)`** or **`(w20 מאי)`**, and standardize mixed Scripture citations to JW Hebrew NWT format (`<ספר> <פרק באותיות>:<פסוק בספרות>`, e.g., `דניאל ט׳:25`, `יהושע י״ג:3`)?
4. **HE-4 — JW Hebrew NWT terminology & rabbinic/secular variants**: Standardize `ישו` (L65) → **`ישוע`**, `קהל גדול` (L141) → **`המון רב`**, `סיום מערכת הדברים` (L96) → **`אחרית הסדר העולמי`**, `מדו-פרס` (L441) → **`מדי ופרס`**, `אנגלו-אמריקאי` (L132) → **`המעצמה העולמית האנגלו-אמריקנית`**, and `משה רבנו` (L204, L227) → **`משה`**?
