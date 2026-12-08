# Audit & Proposed Fixes for `db/dictionary_hi.csv` (Branch `6.12`)

## Applied Status (2026-12-08, branch `6.12`)

- **Status:** Applied to `db/dictionary_hi.csv` (`188` active rows updated in column `text`; header, `33` `deprecated` rows, and all non-`text` columns preserved unchanged).
- **Confirmed Conventions Applied:**
  - **HI-1:** Applied all Sections 1–5 fixes (fixed 21 flipped/spurious `ई.पू.`/`ई.` era markers on C.E./modern dates, restored `दबोरा, याएल` on `L208 Barak` and the `4000 सा.यु.पू.` span on `L4 pdf_subject`, fixed all 35 GT homonyms/grammar blunders, translated `Gilgamesh and Aga`/`Ur III dynasty`/`Hammurabi`/`Methuselah`/`Elon`/`Nicaea`, localized footnote `-ites`/`-ians` demonyms uniformly, fixed curly quotes and stripped trailing dandas; preserved `L19`/`L50` SOV layout, `L140` ZWJ `\u200d`, `L2` `'6.12'`, and `L505` `'P52'`).
  - **HI-2:** Standardized all era markers to JW Hindi NWT **`सा.यु.पू.`** / **`सा.यु.`** (`L5 BCE`, `L6 CE`, and all dated rows), removing spurious era markers not present in English (`L30 ww1`, `L31 ww2`, `L77 mohammed`, `L145 mongol_empire`).
  - **HI-3:** Retained **ASCII digits (`0–9`)** across all active Hindi rows (`0` Devanagari digits).
  - **HI-4:** Localized circa markers to **`लगभग`**, Daniel 11 verse markers to **`(आयत ...)`** (with `40बी` → `40b`, `30b`, `31a`), kept `(w20 मई)` on `L95`, restored `QfR 26/2, 25/11` on `L135`, and standardized JW Hindi NWT book titles, terms, and biblical proper names (`पवित्र शास्त्र का नयी दुनिया अनुवाद`, `प्रकाशितवाक्य`, `प्रेषितों`, `न्यायियों`, `दानिय्येल`, `यहेजकेल`, `मत्ती`, `यूहन्ना`, `पौलुस`, `इसराएल`, `जलप्रलय`, `बैबिलोन`, `हर-मगिदोन`, `बाइबल`, etc.).
- **Verification:** `573` lines (`1` header + `572` data rows), `15` columns per row, LF (`\n`) line endings, `3/3` cuneiform parity (`L117`, `L151`, `L152`), `Barak` restored (`L208`), zero ZWSP/BOM, zero unintended blanks, and ASCII digits verified.

## Summary of Findings

Out of **539 active translatable rows** (plus 33 `deprecated` rows, 572 data rows total, 15 columns, LF line endings) in [dictionary_hi.csv](../dictionary_hi.csv), **26 / 539** are marked `checked=True` (exclusively numeric date spans L471–L496, all verified valid). Across the remaining **513 unchecked active rows**, **166 active rows** contain critical era-inversion bugs (`C.E.` translated as `ई.पू.` = B.C.E.!), dropped content (`Barak` dropping Deborah & Jael; `pdf_subject` dropping the 4000 B.C.E. span), severe Google Translate homonym blunders (`Tang` → `खटास` "sourness", `Ruth` → `दया` "mercy", `Job` → `काम` "work", `Lot` → `बहुत` "a lot", `Asa` → `के तौर पर` "as a", `Acts` → `अधिनियम` "statute", `Song` → `गीत` "music", `Vandals` → `असभ्य` "uncivilized"), untranslated English entries (`Gilgamesh and Aga`, `Ur III dynasty`, `Hammurabi`, `Methuselah`, `ELON`, `Nicaea`), broken `सी.`/`सी।`/`c.` circa markers, raw `(v5)` verse tags, and non-NWT biblical spellings.

### Verified Structural & Intentional Layout Preservations
- **Unicode & encoding:** Zero NFD decomposed strings, zero `\u200b`/`\ufeff` zero-width spaces, zero cross-script homoglyphs inside Devanagari words.
- **Script-essential ZWJ (`\u200d`):** `L140` (`millennium`) contains `\u200d` in `परमेश्‍वर` (`श्\u200dव`) to form the standard Devanagari half-*sha* conjunct used on `jw.org/hi` — **must be preserved**.
- **Intentional SOV layout (`L50` + `L19`):** `L50` (`became_king`) is intentionally blank/space (`' '`) while `L19` (`age_kings`) holds `साल की उम्र में राजा बना` (*"became king at age [X] years"*), rendering cleanly in Hindi SOV order via `python/6000.py` L516 — **must be preserved**.
- **Numerals:** All 198 numeric active rows consistently use ASCII digits (`0–9`) and 0 rows use Devanagari digits (`०–९`), matching modern `jw.org/hi` digital NWT usage (e.g., `दानिय्येल 2:32`, `सन्‌ 1914`).
- **Sumerian cuneiform parity:** All three cuneiform strings (`L117`, `L151`, `L152`) match `english` byte-for-byte.

### Severity Breakdown

| Issue Category | Flagged Active Rows | Key Examples |
|---|---:|---|
| **1. Critical factual, dropped-content & flipped-era bugs** | **23** | **19 `C.E.` dates flipped to `ई.पू.` (B.C.E.)** (`jesus_service` `33 ई.पू.`, `event_1914` `1914 ई.पू.`, `69weeks3` `29 ई.पू.`, `70CE` `70 ई.पू.`, `eastern-han`/`northern-dynasties`/`southern-dynasties`, `missionary1–3`, `circumcision`, `caesarea`, `rome1`, `vulgate`, `Ptolemy`, `Josephus`, `western-han`, `sixteen-kingdoms`, `Teotihuacan`) + **2 spurious `ई.पू.` additions** (`ww2` `1939-1945 ई.पू.`, `mohammed` `570-632 ई.पू.`); `Barak` (L208) **dropped Deborah & Jael**; `pdf_subject` (L4) **dropped `4000 B.C.E. to present`** |
| **2. Severe Google Translate blunders** | **35** | `tang-dynasty1_c` (L128): **`खटास`** ("sourness"); `Ruth` (L222): **`दया`** ("mercy"); `Job` (L226): **`काम`** ("work"); `Lot` (L244): **`बहुत`** ("a lot"); `Dan` (L266): **`सज्जन`** ("gentleman"); `Gad` (L268): **`घूमना-फिरना`** ("gad about"); `Tema` (L302): **`थीम`** ("theme"); `Ham` (L315): **`जांघ`** ("thigh"); `Arkite` (L323): **`हूशै`** (hallucinated Hushai); `Asa` (L382): **`के तौर पर`** ("as a"); `Jeroboam` (L390): **`बरा प्याला`** (wine bottle); `Jehu` (L399): **`कोचवान`** ("coachman"); `affliction2` (L465): **`अधिनियम 7:6`** ("statute"); `southern-song_c`/`northern-song_c` (L509–510): **`गीत`** ("music"); `Abbasid_c` (L531): **`अबु खलीफा`**; `vandals_c` (L539): **`असभ्य`**; `byzantine_empire_c` (L525): **`यूनानी साम्राज्य`**; `to` (L11): **`को`** → `से`; `joseph_sold` (L82): **`जनरल 37:2`**; `rome2` (L41): **`2 तीमुथियुस ने लिखा`**; `jesus_service` (L25, also in Sec. 1); `lachish_letters`/`reliefs` (L114–115): `अक्षर`/`राहतें` |
| **3. Untranslated English, footnotes (`*_fn`) & proper names** | **14** | `gilgamesh` (L117): `Gilgamesh and Aga`; `ur3` (L151): `Ur III dynasty`; `hammurabi` (L152): `Hammurabi`; `Methuselah` (L188); `ELON` (L214); `nicaea1` (L503): `Nicaea`; 7 footnotes (L352–353, L355, L361–362, L366, L369) with transliterated English `-ites`/`-ians` (`एलामाइट्स`, `तेमानाइट्स`, `हिव्वीट्स`, `लिडियन्स`, etc.); `Amorite_fn` (L368): `न्यायाधीश 6:10` → JW NWT `न्यायियों 6:10` |
| **4. Era markers, `सी.`/`c.`, verse markers & JW Hindi NWT** | **82** | 6 mixed era styles (`ईसा पूर्व`, `ई.पू.`, `ई.पू`, `सी.ई.`, `सा.यु.`, `ई.`, `ई`) vs. JW `jw.org/hi` (`सा.यु.पू.` / `सा.यु.` or `ई.पू.` / `ई.`); broken `सी.`/`सी।`/`सी`/`c.` across 28 rows (mostly also in Sec. 1–2; 16 unique here); raw `(v5)`/`(v11, 12)`/`(v28)`/`(v30b)`/`(v31a)` + `40बी`; non-NWT book & person names (`पवित्र ग्रंथों का नया विश्व अनुवाद`, `रहस्योद्घाटन`, `प्रेरितों`, `डैनियल`, `ईजेकील`, `मैथ्यू`, `जॉन`, `पॉल`, `इज़राइल`, `एडम`, `सेठ`, `हनोक`, `दाविद`, `सुलैमान`, `बिन्यामीन`, `शम्मा`, `शल्लूम`, etc.) |
| **5. Grammar, word order, script & typography** | **12** | `temple1` (L14): `ज़िव से` word-order inversion; `69weeks2` (L24): `मसीहा को` → `मसीहा तक`; `great_crowd` (L141): past tense `बच गई`; `gilead_school` (L67): `फरवरी 1, 1943`; `qing-dynasty_c` (L506): `किंग` → `चिंग`; `oxyrhynchus` (L504): `ऑक्सिरहिन्चस`; `lombard_c` (L540): `साम्राज्य` → `राज्य`; `timeline_created` (L180); straight quotes & trailing dandas |
| **Total flagged active rows** | **166** | *(Disjoint primary-severity counts across 539 active rows)* |

---

## 1. Critical Factual, Dropped-Content & Flipped-Era Bugs

Google Translate systematically mistranslated `C.E.` as **`ई.पू.`** (which in Hindi means **B.C.E.**, *ईसा पूर्व*) across **19 C.E. rows**, and erroneously inserted **`ई.पू.`** into **2 modern/C.E. rows** (`ww2` L31, `mohammed` L77). In addition, `Barak` dropped two names and `pdf_subject` dropped the entire date span.

| Line | Key | English | Current `text` | Proposed Fix | Issue |
|---:|---|---|---|---|---|
| 4 | `pdf_subject` | Timeline of human history from 4000 B.C.E. to present | `मानव जाति की समयरेखा` | `4000 ई.पू. से वर्तमान तक मानव इतिहास की समयरेखा` *(or `सा.यु.पू.`)* | **Dropped `from 4000 B.C.E. to present`** |
| 25 | `jesus_service` | 3.5 years of Jesus’ service, executed Nisan 14, 33 C.E. | `यीशु की सेवा के 3.5 वर्ष, निसान 14वीं, 33 ई.पू. को निष्पादित किए गए।` | `यीशु की सेवा के 3.5 वर्ष, 14 निसान, 33 ई. को मृत्युदंड` *(or `सा.यु. 33`)* | **Flipped `33 C.E.` → `33 ई.पू.` (33 BCE!)** + GT blunder *"3.5 years were executed"* + `14वीं` |
| 31 | `ww2` | World War II – 1939–1945 | `द्वितीय विश्व युद्ध - 1939-1945 ई.पू.` | `द्वितीय विश्व युद्ध – 1939–1945` | **Spurious `ई.पू.` (1939–1945 BCE!)** |
| 35 | `missionary1` | First Missionary Journey of Paul, c. 47-48 C.E. with Barnabas and John Mark | `पॉल की पहली मिशनरी यात्रा, सी. 47-48 ई.पू. बरनबास और जॉन मार्क के साथ` | `पौलुस की पहली मिशनरी यात्रा, लगभग 47-48 ई., बरनबास और यूहन्ना मरकुस के साथ` | **Flipped `ई.पू.` on C.E.** + `सी.` + `पॉल`/`जॉन मार्क` |
| 36 | `circumcision` | Circumcision issue at Antioch, conference in Jerusalem c. 49 C.E. | `अन्ताकिया में खतना का मुद्दा, यरूशलेम में सम्मेलन c. 49 ई.पू.` | `अंताकिया में खतने का मुद्दा, यरूशलेम में सभा, लगभग 49 ई.` | **Flipped `ई.पू.` on C.E.** + raw ASCII `c.` |
| 37 | `missionary2` | Second Missionary Journey c. 49-52 C.E. with Silas (Silvanus) | `दूसरी मिशनरी यात्रा सी. 49-52 ई.पू सिलास (सिलवानस) के साथ` | `दूसरी मिशनरी यात्रा, लगभग 49-52 ई., सिलास (सिलवानुस) के साथ` | **Flipped `ई.पू` on C.E.** + `सी.` + missing period |
| 38 | `missionary3` | Third Missionary Journey c. 52-56 C.E. | `तीसरी मिशनरी यात्रा सी. 52-56 ई.पू.` | `तीसरी मिशनरी यात्रा, लगभग 52-56 ई.` | **Flipped `ई.पू.` on C.E.** + `सी.` |
| 39 | `caesarea` | Paul in custody in Caesarea c. 56-58 C.E. | `पॉल कैसरिया में हिरासत में सी. 56-58 ई.पू.` | `पौलुस कैसरिया में हिरासत में, लगभग 56-58 ई.` | **Flipped `ई.पू.` on C.E.** + `सी.` + `पॉल` |
| 40 | `rome1` | Paul’s first imprisonment in Rome c. 59-61 C.E. | `रोम में पॉल की पहली कैद सी. 59-61 ई.पू.` | `रोम में पौलुस की पहली कैद, लगभग 59-61 ई.` | **Flipped `ई.पू.` on C.E.** + `सी.` + `पॉल` |
| 49 | `event_1914` | End of the time of the nations (Luke 21:24), God’s Kingdom starts to rule in heaven 1914 C.E. | `राष्ट्रों के समय का अंत (लूका 21:24), परमेश्वर का राज्य 1914 ई.पू. स्वर्ग में शासन करना शुरू करता है।` | `राष्ट्रों के ठहराए समय का अंत (लूका 21:24), परमेश्वर का राज्य 1914 ई. में स्वर्ग में शासन करना शुरू करता है` | **Flipped `1914 C.E.` → `1914 ई.पू.` (1914 BCE!)** |
| 51 | `vulgate` | Vulgate completed by Jerome (Latin translation of the Bible) c. 405 C.E. | `वुल्गेट जेरोम द्वारा पूरा किया गया (बाइबिल का लैटिन अनुवाद) सी। 405 ई.पू.` | `जेरोम द्वारा वुल्गेट पूरा किया गया (बाइबल का लैटिन अनुवाद), लगभग 405 ई.` | **Flipped `405 C.E.` → `405 ई.पू.`** + `सी।` |
| 57 | `69weeks3` | Jesus starts his service 29 C.E. (Luke 3:1, 21) | `यीशु ने 29 ई.पू. में अपनी सेवा आरंभ की (लूका 3:1, 21)` | `यीशु ने 29 ई. में अपनी सेवा आरंभ की (लूका 3:1, 21)` | **Flipped `29 C.E.` → `29 ई.पू.` (29 BCE!)** |
| 77 | `mohammed` | Mohammed c. 570-632 | `मोहम्मद सी. 570-632 ई.पू.` | `मुहम्मद, लगभग 570-632` | **Spurious `ई.पू.` (570–632 BCE!)** + `सी.` |
| 108 | `Ptolemy` | Ptolemy c. 100 – c. 170 C.E. | `टॉलेमी सी 100 - सी. 170 ई.पू.` | `टॉलेमी लगभग 100 – लगभग 170 ई.` | **Flipped `170 C.E.` → `170 ई.पू.`** + `सी`/`सी.` |
| 112 | `Josephus` | Josephus c. 37 – c. 100 C.E. | `जोसेफस सी. 37 - सी. 100 ई.पू.` | `जोसेफस लगभग 37 – लगभग 100 ई.` | **Flipped `100 C.E.` → `100 ई.पू.`** + `सी.` |
| 123 | `western-han` | 207 BC – 9 CE | `207 ईसा पूर्व - 9 ई.पू` | `207 ई.पू. – 9 ई.` *(or `सा.यु.पू.`/`सा.यु.`)* | **Flipped `9 CE` → `9 ई.पू` (9 BCE!)** |
| 125 | `sixteen-kingdoms` | Sixteen kingdoms 304-439 C.E. | `सोलह राज्य 304-439 ई.पू` | `सोलह राज्य 304-439 ई.` | **Flipped `304-439 C.E.` → `ई.पू`** |
| 148 | `Teotihuacan` | Largest city in the Americas, pyramids built c. 200 C.E. | `अमेरिका का सबसे बड़ा शहर, पिरामिड का निर्माण सी। 200 ई.पू.` | `अमरीका का सबसे बड़ा शहर, पिरामिडों का निर्माण लगभग 200 ई.` | **Flipped `200 C.E.` → `200 ई.पू.`** + `सी।` |
| 208 | `Barak` | Barak, Deborah, Jael | `बराक` | `बाराक, दबोरा, याएल` | **Dropped Deborah and Jael** (verified on `jw.org/hi` Judges 4) |
| 462 | `70CE` | 70 C.E. | `70 ई.पू.` | `70 ई.` *(or `सा.यु. 70`)* | **Flipped `70 C.E.` → `70 ई.पू.` (70 BCE!)** |
| 468 | `eastern-han` | 25-220 C.E. | `25-220 ई.पू` | `25-220 ई.` | **Flipped `25-220 C.E.` → `ई.पू`** |
| 469 | `northern-dynasties` | 368-581 C.E. | `368-581 ई.पू` | `368-581 ई.` | **Flipped `368-581 C.E.` → `ई.पू`** |
| 470 | `southern-dynasties` | 420-589 C.E. | `420-589 ई.पू` | `420-589 ई.` | **Flipped `420-589 C.E.` → `ई.पू`** |

---

## 2. Severe Google Translate Blunders

| Line | Key | English | Current `text` | Proposed Fix | Issue |
|---:|---|---|---|---|---|
| 3 | `pdf_title` | 6,000 Years of Human History — A Timeline | `6000 वर्ष के मानव इतिहास की कल्पना की गई` | `मानव इतिहास के 6,000 वर्ष — एक समयरेखा` | `"कल्पना की गई"` = *"imagined/visualized"*; missing `— एक समयरेखा` |
| 11 | `to` | to | `को` | `से` | Dative `को` produces `4026 को 3096 ई.पू.` in `python/6000.py` L396; date ranges require **`से`** |
| 22 | `timespan_judges2` | Time of the judges | `जजों का समय` | `न्यायियों का समय` | `जजों` = courtroom judges instead of biblical **`न्यायियों`** |
| 29 | `7times2` | 7 times – 2520 years to the Messianic Kingdom 1914 C.E. (Daniel 4:23) | `7 बार - 2520 वर्ष मसीहाई साम्राज्य 1914 सी.ई. (डैनियल 4:23)` | `7 काल – मसीहाई राज्य तक 2520 वर्ष, 1914 ई. (दानिय्येल 4:23)` | `7 बार` ("7 occurrences") → JW **`7 काल`**; `मसीहाई साम्राज्य` → **`मसीहाई राज्य`**; `डैनियल` → `दानिय्येल`; `सी.ई.` |
| 41 | `rome2` | Paul’s second imprisonment in Rome c. 65 C.E., 2 Timothy written, Paul executed | `रोम में पॉल की दूसरी कैद सी. 65 ई., 2 तीमुथियुस ने लिखा, पॉल को फाँसी दी गई` | `रोम में पौलुस की दूसरी कैद, लगभग 65 ई., 2 तीमुथियुस लिखी गई, पौलुस को मृत्युदंड दिया गया` | **Active voice `2 तीमुथियुस ने लिखा`** ("2 Timothy wrote") + `फाँसी` ("hanged") + `सी.` + `पॉल` |
| 53 | `erasmus` | Greek text of Christian Greek Scriptures published by Desiderius Erasmus of Rotterdam 1516 | `रॉटरडैम 1516 के डेसिडेरियस इरास्मस द्वारा प्रकाशित ईसाई ग्रीक ग्रंथों का ग्रीक पाठ` | `रॉटरडैम के डेसिडेरियस इरास्मस द्वारा 1516 में प्रकाशित मसीही यूनानी शास्त्र का यूनानी पाठ` | Attached year `1516` to city (`"Rotterdam 1516"`) + `ईसाई ग्रीक ग्रंथों` → JW `मसीही यूनानी शास्त्र` |
| 74 | `john` | John writes “Revelation” while exiled on Patmos 96-98 C.E. | `96-98 ई. में पतमोस में निर्वासन के दौरान जॉन ने "रहस्योद्घाटन" लिखा।` | `यूहन्ना ने पतमुस में निर्वासन के दौरान 96-98 ई. में “प्रकाशितवाक्य” लिखा` | Secular `रहस्योद्घाटन` & `जॉन` instead of JW NWT **`प्रकाशितवाक्य`** & **`यूहन्ना`** |
| 80 | `moses_escape` | 1553 B.C.E. Moses has to escape Egypt – Exodus 2:15, Acts 7:23 | `1553 ई.पू. मूसा को मिस्र से भागना होगा - निर्गमन 2:15, प्रेरितों 7:23` | `1553 ई.पू. मूसा को मिस्र से भागना पड़ा – निर्गमन 2:15, प्रेषितों 7:23` | **Future tense `भागना होगा`** ("will have to escape") → `भागना पड़ा` |
| 82 | `joseph_sold` | Joseph sold as a slave at the age of 17 – Gen 37:2 | `जोसेफ को 17 साल की उम्र में गुलाम के रूप में बेच दिया गया - जनरल 37:2` | `यूसुफ को 17 साल की उम्र में गुलाम के रूप में बेचा गया – उत्पत्ति 37:2` | **`Gen` → `जनरल`** ("General 37:2"!) + `जोसेफ` → **`यूसुफ`** |
| 83 | `affliction` | 400-year affliction (Acts 7:6) – Ishmael 1913 B.C.E. | `400 वर्ष का दंड (प्रेरितों 7:6) - इश्माएल 1913 ईसा पूर्व` | `400 वर्ष का अत्याचार (प्रेषितों 7:6) – इश्माएल 1913 ई.पू.` | **`दंड`** ("punishment", from old key `infliction`) → JW Acts 7:6 **`अत्याचार`** (or `कष्ट`) |
| 88 | `king_south` | Ptolemy I, II, III, IV (v11, 12), V (v15, 16) to the Battle of Actium 31 B.C.E. | `टॉलेमी I, II, III, IV (v11, 12), V (v15, 16) युद्ध एक्टियम 31 ई.पू.` | `टॉलेमी I, II, III, IV (आयत 11, 12), V (आयत 15, 16), 31 ई.पू. में एक्टियम के युद्ध तक` | Garbled/dropped `"to the Battle of"` (`युद्ध एक्टियम`) + raw `(v11, 12)` |
| 96 | `time_of_end` | Presence of Christ, Conclusion of the system of things (Matthew 24:3), the last days (2 Timothy 3:1) | `मसीह की उपस्थिति, चीजों की व्यवस्था का निष्कर्ष (मैथ्यू 24:3), अंतिम दिन (2 तीमुथियुस 3:1)` | `मसीह की मौजूदगी, दुनिया की व्यवस्था का आखिरी वक्‍त (मत्ती 24:3), अंतिम दिन (2 तीमुथियुस 3:1)` | Literal `"चीजों की व्यवस्था का निष्कर्ष"` + `मैथ्यू` → JW NWT Matthew 24:3 **`दुनिया की व्यवस्था का आखिरी वक्‍त`**, **`मत्ती`** |
| 97 | `time_of_end2` | Last days | `पिछले दिनों` | `अंतिम दिन` | **`पिछले दिनों`** = *"recently / in past days"* instead of **`अंतिम दिन`** |
| 101 | `affliction1` | 400-year affliction | `400 वर्ष की सजा` | `400 वर्ष का अत्याचार` *(or `कष्ट`)* | **`सजा`** ("punishment") instead of `अत्याचार`/`कष्ट` |
| 114 | `lachish_letters` | Lachish letters c. 590 B.C.E. | `लाकिश अक्षर सी. 590 ई.पू.` | `लाकीश के पत्र, लगभग 590 ई.पू.` | **`अक्षर`** ("alphabet characters") → **`पत्र`** + `सी.` |
| 115 | `lachish_reliefs` | Lachish reliefs c. 681 B.C.E. | `लाकिश राहतें सी. 681 ई.पू.` | `लाकीश की नक्काशी, लगभग 681 ई.पू.` | **`राहतें`** ("disaster relief") → **`नक्काशी`** + `सी.` |
| 128 | `tang-dynasty1_c` | Tang | `खटास` | `तांग` | **`खटास`** = *"sourness / tartness"*! |
| 132 | `Angloamerica2` | The Anglo-American World Power is symbolized by the feet of iron mixed with clay in the prophecy in Daniel 2:33, 41-43 | `डैनियल 2:33, 41-43 की भविष्यवाणी में एंग्लो-अमेरिकन को मिट्टी के साथ मिश्रित लोहे के पैरों का प्रतीक माना गया है।` | `दानिय्येल 2:33, 41-43 की भविष्यवाणी में ब्रिटिश-अमरीकी विश्व शक्ति को लोहे और मिट्टी से मिले हुए पैरों से दर्शाया गया है` | Dropped `"World Power"` + inverted symbol/referent + `डैनियल` |
| 222 | `Ruth` | Ruth | `दया` | `रूत` | **`दया`** = *"mercy / ruth"*! |
| 226 | `Job` | Job | `काम` | `अय्यूब` | **`काम`** = *"work / job"*! |
| 244 | `Lot` | Lot | `बहुत` | `लूत` | **`बहुत`** = *"a lot / many"*! (L102 already uses `लूत`) |
| 266 | `Dan` | Dan | `सज्जन` | `दान` | **`सज्जन`** = *"gentleman"*! |
| 268 | `Gad` | Gad | `घूमना-फिरना` | `गाद` | **`घूमना-फिरना`** = *"to gad about"*! |
| 302 | `Tema` | Tema | `थीम` | `तेमा` | **`थीम`** = *"theme"*! |
| 315 | `Ham` | Ham | `जांघ` | `हाम` | **`जांघ`** = *"thigh / ham"*! |
| 323 | `Arkite` | Arkite | `हूशै` | `अर्की` | Hallucinated **`हूशै`** (*Hushai the Arkite*); JW Gen 10:17 uses **`अर्की`** |
| 382 | `Asa` | Asa | `के तौर पर` | `आसा` | **`के तौर पर`** = *"as a"*! |
| 390 | `Jeroboam` | Jeroboam | `बरा प्याला` | `यारोबाम` | **`बरा प्याला`** = *"large wine goblet (jeroboam)"*! |
| 399 | `Jehu` | Jehu | `कोचवान` | `येहू` | **`कोचवान`** = *"fast coachman (jehu)"*! |
| 465 | `affliction2` | Acts 7:6 | `अधिनियम 7:6` | `प्रेषितों 7:6` *(or `प्रेरितों 7:6`)* | **`अधिनियम`** = *"legal act / statute"*! |
| 509 | `southern-song_c` | Southern Song | `दक्षिणी गीत` | `दक्षिणी सोंग` | **`गीत`** = *"song / music"*! |
| 510 | `northern-song_c` | Northern Song | `उत्तरी गीत` | `उत्तरी सोंग` | **`गीत`** = *"song / music"*! |
| 525 | `byzantine_empire_c` | Byzantine Empire | `यूनानी साम्राज्य` | `बीज़ान्टिन साम्राज्य` *(or `बाइज़ेंटाइन साम्राज्य`)* | **`यूनानी साम्राज्य`** = *"Greek Empire"* (collides with L442 Greece) |
| 531 | `Abbasid_c` | Abbasid Caliphate | `अबु खलीफा` | `अब्बासी ख़िलाफ़त` | **`अबु खलीफा`** = personal name *"Abu Khalifa"*! |
| 539 | `vandals_c` | Vandals | `असभ्य` | `वैंडल` *(or `वंडाल`)* | **`असभ्य`** = *"uncivilized / vandals"*! |

---

## 3. Untranslated English, Footnotes (`*_fn`) & Foreign Proper Names

### A. Standalone Entries & Historical Names

| Line | Key | English | Current `text` | Proposed Fix | Issue |
|---:|---|---|---|---|---|
| 117 | `gilgamesh` | Gilgamesh and Aga 𒇽𒆥𒄄𒀀𒀝𒂵 | `Gilgamesh and Aga 𒇽𒆥𒄄𒀀𒀝𒂵` | `गिलगमेश और अगा 𒇽𒆥𒄄𒀀𒀝𒂵` | Untranslated English (`Gilgamesh and Aga`); cuneiform intact |
| 151 | `ur3` | Ur III Dynasty 𒋀𒀕𒆠 | `Ur III dynasty 𒋀𒀕𒆠` | `उर तृतीय राजवंश 𒋀𒀕𒆠` *(or `उर III राजवंश 𒋀𒀕𒆠`)* | Untranslated English (`Ur III dynasty`); cuneiform intact |
| 152 | `hammurabi` | Hammurabi 𒄩𒄠𒈬𒊏𒁉 | `Hammurabi 𒄩𒄠𒈬𒊏𒁉` | `हम्मुराबी 𒄩𒄠𒈬𒊏𒁉` | Untranslated English (`Hammurabi`); cuneiform intact |
| 188 | `Methuselah` | Methuselah | `Methuselah` | `मतूशेलह` | Untranslated English (verified on `jw.org/hi` Gen 5:25) |
| 214 | `Elon` | Elon | `ELON` | `एलोन` | Untranslated all-caps English (verified on `jw.org/hi` Judges 12:11) |
| 503 | `nicaea1` | First Council of Nicaea | `Nicaea की पहली परिषद` | `नाइसिया की पहली परिषद` | Untranslated English `Nicaea` |

### B. Footnotes Cluster (L349–L369)

7 footnotes transliterate raw English `-ites` / `-ians` demonyms instead of standard Hindi biblical demonyms, and `Amorite_fn` uses secular `न्यायाधीश` instead of JW NWT **`न्यायियों`** (`jw.org/hi` Judges):

| Line | Key | Current `text` | Proposed Fix | Issue |
|---:|---|---|---|---|
| 352 | `Elam_fn` | `4) एलामाइट्स: एज्रा 4:9` | `4) एलामी: एज्रा 4:9` | English `-ites` transliteration (`एलामाइट्स`) |
| 353 | `Asshur_fn` | `5) असीरियन: ईजेकील 27:23` | `5) अश्शूरी: यहेजकेल 27:23` | English `-ian` (`असीरियन`) + non-NWT `ईजेकील` |
| 355 | `Cush_fn` | `7) इथियोपियाई [कुशाइट]: 2 राजा 19:9` | `7) इथियोपियाई [कूशी]: 2 राजा 19:9` | English `-ite` (`कुशाइट` → `jw.org/hi` **`कूशी`**) |
| 361 | `Teman_fn` | `13) तेमानाइट्स: अय्यूब 42:7` | `13) तेमानी: अय्यूब 42:7` | English `-ites` (`तेमानाइट्स`) |
| 362 | `Sidon_fn` | `14) सीदोनियन: जकर्याह 9:2` | `14) सीदोनी: जकर्याह 9:2` | English `-ian` (`सीदोनियन`) |
| 366 | `Lud_fn` | `17) लिडियन्स: 1 इतिहास 1:17` | `17) लूदी: 1 इतिहास 1:17` *(or `लिदियाई`)* | English `-ians` (`लिडियन्स`) |
| 368 | `Amorite_fn` | `19) एमोरी: न्यायाधीश 6:10` | `19) एमोरी: न्यायियों 6:10` | Non-NWT book name `न्यायाधीश` → **`न्यायियों`** |
| 369 | `Hivite_fn` | `20) हिव्वीट्स [गिबोन]: यहोशू 9:3, 7` | `20) हिव्वी [गिबोन]: यहोशू 9:3, 7` | English `-ites` (`हिव्वीट्स`, inconsistent with L322 `हिव्वी`) |

*(Note: L358 `अम्मोनियों` and L360 `अमालेकियों` use oblique plural instead of nominative plural `अम्मोनी` / `अमालेकी` — optional polish for table uniformity.)*

---

## 4. Era Markers, Circa (`सी.`/`c.`), Verse Markers & JW Hindi NWT Consistency

### A. Era Markers (`ई.पू.` / `ई.` vs. `सा.यु.पू.` / `सा.यु.`)
On `jw.org/hi`, the Hindi *New World Translation* uses **`सा.यु.पू.`** (*सामान्य युग पूर्व* = B.C.E.) and **`सा.यु.`** (*सामान्य युग* = C.E.), while timeline articles also use compact **`ई.पू.`** / **`ई.`** (and occasionally gloss `सा.यु.पू. (ई.पू.)`). Currently, `dictionary_hi.csv` mixes **6 incompatible forms**:
- `ईसा पूर्व` (long form): L5 (`BCE`), L42, L43, L81, L83, L85, L106, L123, L130, L158, L159, L162, L457–L460
- `ई.पू.` (compact): L13, L14, L20, L21, L26, L27, L44–L47, L76, L78, L80, L88, L105, L114–L116, L161, L461, L467 *(plus 19 wrong CE uses in Sec. 1!)*
- `ई.पू` (**missing final period**): L75, L107, L109–L111, L113, L120–L122, L129, L466 *(plus L37, L123, L125, L468–470 in Sec. 1)*
- `सी.ई.` (raw English phonetic): L6 (`CE`), L29 (`7times2`)
- `सा.यु.` (JW NWT): L15 (`69weeks`), L59 (`cornelius`)
- `ई.` / `ई` (**missing period on L124**, **spurious `ई.` added on L30 `ww1` and L145 `mongol_empire`**): L30, L41, L48, L73, L74, L124, L145, L463

See **HI-2** to standardize all era markers (including L5–L6) cleanly.

### B. Circa Markers (`सी.` / `सी।` / `c.` / `लगभग`) & Verse Markers (`(v5)`)
Google Translate rendered `c.` as phonetic Hindi **`सी.`** (17 rows), **`सी।`** with a Hindi *danda* (6 rows: L51, L116, L120, L121, L148, L159, L173), bare **`सी`** (L108), or raw ASCII **`c.`** (L36), and only once as proper Hindi **`लगभग`** (L130 `Ashoka`).
- **All 28 circa occurrences** (including L75 `सी.563-सी.483`, L76, L78 `सी.551-सी.479`, L106, L109–L111, L159, L166, L171, L173, plus those in Sec. 1–2) should be standardized to **`लगभग`** (or compact `लग.` — see **HI-3**).
- **Verse markers:** L86 (`(v5)`, `(v10)`, `(v18, 19)`, `(v20)`, `(v21-24)`), L88 (`(v11, 12)`, `(v15, 16)`), L92 (`(v28)`, `(v29)`, `(v30b)`, `(v31a)`), and L94 (`40बी` → `40b`) leave raw English `(v...)` markers untranslated. Standardize to Hindi **`(आयत ...)`** or **`(पद ...)`** (see **HI-3**). Also note L95 (`w20 मई` = Watchtower May 2020).

### C. JW Hindi NWT Book Names & Biblical Proper Names (`jw.org/hi`)

Verified against `jw.org/hi` (*पवित्र शास्त्र का नयी दुनिया अनुवाद*):

| Category | Current `text` (Lines) | Verified `jw.org/hi` NWT Form |
|---|---|---|
| **Bible title** | `"पवित्र ग्रंथों का नया विश्व अनुवाद"` (L69); `"न्यू वर्ल्ड ट्रांसलेशन ऑफ द होली स्क्रिप्चर्स"` (L68) | **`पवित्र शास्त्र का नयी दुनिया अनुवाद`** (L69; optional English/Hindi on L68) |
| **Books** | `रहस्योद्घाटन` (L74); `अधिनियम` (L465) & `प्रेरितों` (L80, L83); `न्यायाधीश` (L368); `डैनियल` (L29, L85, L94, L132, L164–165, L432); `ईजेकील` (L353, L433); `मैथ्यू` (L96, L137–138) & `मैट` (L179); `जनरल` (L82); `एजरा` (L223) | **`प्रकाशितवाक्य`**, **`प्रेषितों`** *(NWT revised)*, **`न्यायियों`**, **`दानिय्येल`**, **`यहेजकेल`**, **`मत्ती`**, **`उत्पत्ति`**, **`एज्रा`** |
| **Terms & NT figures** | `बाढ़` (L12 `Deluge`); `जंगल`/`इज़राइल`/`इजराइल` (L20, L43, L452); `महान बेबीलोन` (L134); `हरमगिदोन` (L139) vs `हर-मगिदोन` (L141); `लोहे के पैर` (L165); `साइरस द ग्रेट` (L85); `जॉन` (L35, L74); `पॉल` (L35, L39–41); `बाइबिल` (L66) | **`जलप्रलय`**, **`इसराएल`**, **`महान बैबिलोन`**, **`हर-मगिदोन`**, **`लोहे की टाँगें`** (Dan 2:33), **`साइरस महान`**, **`यूहन्ना`**, **`पौलुस`**, **`बाइबल`** |
| **Genesis & OT names** | `एडम` (L181), `सेठ` (L182), `केनन` (L184), `एनोह` (L187), `अर्पझद्` (L192, typo `झ` for `क्ष`), `जोसेफ`/`जैकब` (L82, L162, L237), `सैमसन` (L216), `डेविड` (L219), `सोलोमन` (L220), `मालाची` (L221), `हैगर` (L240), `लेवि` (L255), `बेंजामिन` (L265), `शम्माह` (L282), `योझान` (L308, typo `झ` for `क्ष`), `ज़ेमराइट` (L326), `हमाथाइट` (L327), `मिज़राईम` (L330), `थेरह` (L341, typo `थ` for `य`), `जिओहाज़` (L400), `एलिजा` (L404), `जोनाह` (L406), `शल्लम` (L420) | **`आदम`**, **`शेत`**, **`केनान`**, **`हनोक`**, **`अर्पक्षद`**, **`यूसुफ`**/**`याकूब`**, **`शिमशोन`**, **`दाऊद`** *(or `दाविद`)*, **`सुलैमान`**, **`मलाकी`**, **`हाजिरा`**, **`लेवी`**, **`बिन्यामीन`**, **`शम्मा`**, **`योक्षान`**, **`समारी`**, **`हमाती`**, **`मिस्रैम`**, **`येरह`**, **`यहोआहाज`**, **`एलियाह`** *(or `एलिय्याह`)*, **`योना`**, **`शल्लूम`** |

*(Note: Both L424 `Hoshea` and L425 `Hosea` currently translate to `होशे`, which is valid in Hindi NWT; optionally disambiguate `होशे (भविष्यवक्ता)` on L425 if desired. Also note L130 `Ashoka`: `बढ़ावा देता है` → honorific plural `बढ़ावा देते हैं`.)*

---

## 5. Grammar, Word Order, Script & Typography

| Line | Key | Current `text` | Proposed Fix | Issue |
|---:|---|---|---|---|
| 14 | `temple1` | `निसान 1513 ई.पू. ज़िव से 1034 ई.पू.` | `निसान 1513 ई.पू. से ज़िव 1034 ई.पू.` | **Postposition `से` misplaced after `ज़िव`** (reads *"from Ziv 1034 BCE"*!) |
| 24 | `69weeks2` | `मसीहा को 69 सप्ताह - दानिय्येल 9:25` | `मसीहा तक 69 सप्ताह – दानिय्येल 9:25` | `"to"` translated dative `को` instead of **`तक`** (*"until the Messiah"*) |
| 58 | `ransom` | `सप्ताह के मध्य में "बलिदान बंद किया जाए" दानिय्येल 9:27` | `सप्ताह के मध्य में “बलिदान बंद किया जाए” (दानिय्येल 9:27)` | Straight ASCII quotes `"..."` |
| 65 | `watchtower` | `सिय्योन वॉच टावर एंड हेराल्ड ऑफ क्राइस्ट्स प्रेजेंस का पहला अंक 1879 में प्रकाशित हुआ।` | `“ज़ायन्स वॉच टावर एंड हेराल्ड ऑफ क्राइस्ट्स प्रेजेंस” का पहला अंक 1879 में प्रकाशित हुआ` | Missing quotation marks around periodical title + trailing danda `।` |
| 67 | `gilead_school` | `गिलियड का वॉचटावर बाइबल स्कूल सोमवार, फरवरी 1, 1943 को शुरू हुआ` | `गिलियड का वॉचटावर बाइबल स्कूल सोमवार, 1 फरवरी, 1943 को शुरू हुआ` | English month-day order `फरवरी 1` → Hindi `1 फरवरी` |
| 70 | `cold_war` | `भू-राजनीतिक स्थिति को "शीत युद्ध" 1945-1991 का नाम दिया गया` | `भू-राजनीतिक स्थिति को “शीत युद्ध” (1945-1991) नाम दिया गया` | Straight quotes + awkward `का नाम दिया गया` |
| 135 | `peace_security` | `"शांति और सुरक्षा!" (1 थिस्सलुनीकियों 5:3, यह एक संभावना है, क्यूएफआर 26/2, 25/11)` | `“शांति और सुरक्षा!” (1 थिस्सलुनीकियों 5:3, यह एक संभावना है, QfR 26/2, 25/11)` | Straight quotes; `क्यूएफआर` vs. English reference code `QfR` |
| 141 | `great_crowd` | `एक बड़ी भीड़ हर-मगिदोन से बच गई (प्रकाशितवाक्य 7:9, 14; भजन 37:9-11)` | `एक बड़ी भीड़ हर-मगिदोन से जीवित बच निकलती है (प्रकाशितवाक्य 7:9, 14; भजन 37:9-11)` | Past tense `बच गई` for future/prophetic event |
| 180 | `timeline_created` | `यह समयरेखा 2023 में बनाई गई थी, जो मानव इतिहास का सबसे गर्म वर्ष और पिछले 125,000 वर्षों में था` | `यह समयरेखा 2023 में बनाई गई थी, जो मानव इतिहास और पिछले 125,000 वर्षों में सबसे गर्म वर्ष था` | Broken GT clause ordering |
| 504 | `oxyrhynchus` | `ऑक्सिरहिन्चस पपीरी` | `ऑक्सीरिंकस पपाइरी` | Awkward silent-`h` transliteration (`ऑक्सिरहिन्चस`) |
| 506 | `qing-dynasty_c` | `किंग राजवंश` | `चिंग राजवंश` | Pinyin `Q` is `च` (`चिंग`), not `किंग` ("King") |
| 540 | `lombard_c` | `लोम्बार्ड साम्राज्य` | `लोम्बार्ड राज्य` | `"Kingdom"` translated as `साम्राज्य` (*"Empire"*) instead of **`राज्य`** |

*(Note: Trailing Hindi dandas `।` also appear inconsistently on box/timeline labels L15, L25, L49, L51, L59, L65, L68, L74, L132, L158 and can be stripped uniformly during cleanup.)*

---

## Questions Before Applying Changes

- **HI-1**: Apply all unambiguous fixes in Sections 1–3 & 5 (fixing the 21 inverted/spurious `ई.पू.` on C.E. dates, restoring `दबोरा, याएल` on L208 `Barak` and date span on L4 `pdf_subject`, fixing all 35 GT homonym/grammar blunders such as `खटास`, `दया`, `काम`, `बहुत`, `सज्जन`, `घूमना-फिरना`, `थीम`, `जांघ`, `हूशै`, `के तौर पर`, `बरा प्याला`, `कोचवान`, `अधिनियम 7:6`, `दक्षिणी/उत्तरी गीत`, `असभ्य`, `अबु खलीफा`, `यूनानी साम्राज्य`, `को`→`से` on L11, translating `Gilgamesh and Aga`/`Ur III dynasty`/`Hammurabi`/`Methuselah`/`ELON`/`Nicaea`, and fixing footnote `-ites`/`-ians` demonyms) while preserving `L50`/`L19` SOV layout, `L140` `\u200d`, and ASCII digits?
- **HI-2**: For **era markers** (`L5`, `L6`, and all dated rows), standardize the 6 mixed forms (`ईसा पूर्व`, `ई.पू.`, `ई.पू`, `सी.ई.`, `सा.यु.`, `ई.`, `ई`) to compact **`ई.पू.` / `ई.`** (fits tight timeline boxes cleanly) or official JW Hindi NWT **`सा.यु.पू.` / `सा.यु.`**?
- **HI-3**: For **circa markers** (28 rows currently using `सी.`, `सी।`, `सी`, `c.`, `लगभग`) and **verse markers** (`(v5)`, `(v11, 12)`, `(v28)`, `(v30b)`, `(v31a)` in L86, L88, L92 + `40बी` in L94): standardize circa to **`लगभग`** (full Hindi word, as in L130 and `jw.org/hi`) or compact **`लग.`**, and standardize verse tags to **`(आयत 5)`** or **`(पद 5)`**?
- **HI-4**: For **JW Hindi NWT orthography**, standardize all non-NWT names and book titles to `jw.org/hi` NWT forms — **`पवित्र शास्त्र का नयी दुनिया अनुवाद`**, **`प्रकाशितवाक्य`**, **`प्रेषितों`** (or keep traditional **`प्रेरितों`**?), **`न्यायियों`**, **`दानिय्येल`**, **`यहेजकेल`**, **`मत्ती`**, **`यूहन्ना`**, **`पौलुस`**, **`इसराएल`**, and NWT Genesis/Judges/Kings names (`आदम`, `शेत`, `हनोक`, `मतूशेलह`, `अर्पक्षद`, `दाऊद`, `सुलैमान`, `रूत`, `अय्यूब`, `लूत`, `हाम`, `बिन्यामीन`, `शम्मा`, `शल्लूम`, `यहोआहाज`, `एलियाह`, `योना`, `मलाकी`)?
