# Audit & Proposed Fixes for `db/dictionary_mr.csv` (Branch `6.12`)

## Applied Status (2026-12-08, branch `6.12`)

- **Updated rows:** **536** active rows in `text` (`col 1`) — **510** previously untranslated/stale active rows populated from audited `claude` (`col 12`) with all verified Section 1–5 overrides, plus **26** `checked=True` numeric range rows (`L471–L496`) converted to Devanagari digits (`०–९`).
- **Preserved unchanged:** `L2` (`version` = `6.12`), `L19` (`age_kings` = `व्या वर्षी राजा झाला`), `L50` (`became_king` = `' '`), all **33** `deprecated` rows (`L541–L573`), the header row, and all non-`text` columns (`c != 1`).
- **Confirmed conventions applied:**
  - **MR-1:** Audited `claude` (`col 12`) base + all Section 1–5 overrides (`L80` `१५५३`, `L132` `जागतिक सत्ता`, `L136` `मागोगच्या गोगचा हल्ला`, `L141` `मोठा लोकसमुदाय`, `L425`/`L351` `होशेय`, `L448–L449` Daniel 2 SOV split, `L68–L69` `“पवित्र शास्त्र नवे जग भाषांतर”`, `L58` `“बलिदान व अर्पण बंद पडेल”`, `L208` `बाराक, दबोरा, याएल`, `L59` `कॉर्नेलियसचा`, `L328`/`L355` `कूश`/`कूशी`, `L441` `मेद-पारस`, `L149`/`L155` `ॲनो`/`ॲव्हिसेना`, `L158`/`L161` day-month order, `L48`/`L49` NWT phrasing & postposition, typographic `“...”` quotes, `3/3` Sumerian cuneiform parity).
  - **MR-2:** Standardized all era markers to JW Marathi NWT **`सा.यु.पू.`** / **`सा.यु.`** (`L5`, `L6`, `L73`, and all dated rows) and Bible book names (`प्रेषितांची कार्यं`, `शास्ते`, `होशेय`, `निर्गम`).
  - **MR-3:** Native Devanagari digits (`०–९`) across all numeric active rows including `L471–L496`, keeping `L2` (`6.12`) and `L505` (`पॅपिरस P52`) ASCII.
  - **MR-4:** Normalized `सु.` circa markers, `(व. ...)` Daniel 11 verse markers, `(w२० मे)` (`L95`), and `QfR २६/२, २५/११` (`L135`).
- **Verification:** Passed (`573` LF lines, `15` columns/row, `0` changes to header/deprecated/non-`text` columns, `3/3` cuneiform parity, `L208` `Barak` complete, `0` ZWSP/NFD/unintended blanks).

## Summary of Findings

Out of **539 active translatable rows** in [dictionary_mr.csv](../dictionary_mr.csv) (plus 33 `deprecated` rows at L541–L573), only **26 rows** are marked `checked=True` (L471–L496, all pure numeric date ranges in ASCII digits). Across the remaining **513 unchecked active rows**:
- **Only 1 row** in `text` is currently translated into Marathi Devanagari: `L19` (`age_kings` = `व्या वर्षी राजा झाला`).
- **1 row** is intentionally blank for Marathi SOV word order paired with `L19`: `L50` (`became_king` = `' '`, verified in `python/6000.py` L516).
- **1 row** is the non-translatable version string: `L2` (`version` = `6.12`).
- **510 active rows** in `text` are still **raw untranslated English** (456 unchecked rows identical to `english`, plus 54 unchecked rows holding older pre-reference-sync English strings such as `Schammah`, `Jeoahaz`, `Schallum`, `Habakuk`, `400 year infliction`, and `BCE`/`BC`/`CE`/`AD` variants).

### Base Column Recommendation (`claude` col 12 vs. `gemini` col 11 vs. `google`/`chatgpt`/`deepl`)

All 511 translatable rows (`L3–L470`, `L497–L540`, excluding `L2`, `L19`, `L50`, and `L471–L496`) already have candidate Marathi translations in **`claude` (`col 12`)** and **`gemini` (`col 11`)**, whereas `google` (`col 9`, 173 rows), `chatgpt` (`col 10`, 175 rows), and `deepl` (`col 13`, 175 rows) cover only ~1/3 of the dictionary.

**Recommendation:** Use **`claude` (`col 12`)** as the base to populate the 510 untranslated English rows in `text` (preserving `L2`, `L19`, `L50`, and `L471–L496`), with the targeted overrides audited below:
- **`claude` (`col 12`)** has **zero** cross-script hallucinations, **zero** invisible characters (`\u200b`/`\ufeff`/`\u200c`/`\u200d`), **zero** NFD decomposed characters, **3/3** Sumerian cuneiform parity (`L117`, `L151`, `L152`), consistent Devanagari digits (`०–९`), consistent `सु.` circa markers, and strong alignment with official JW Marathi NWT names (`दानीएल`, `यिर्मया`, `गलतीकर`, `थेस्सलनीकाकर`, `पेत्र`, `यहोशवा`, `ईयोब`, `मवाब`, `अदोम`, `कोलंबसपूर्व`, `७ काळ`).
- **`gemini` (`col 11`)** is **not safe as a base** because it contains **6 cross-script hallucinations** (Bengali `ূ` in `L306` `कतূरा`; Bengali `िलि` in `L513` `गॅलिलिओ गॅलিলি`; Cyrillic `зд` in `L352` `एзд्रा`; Arabic `يشوع` in `L364` `Jebusite_fn`; Arabic `سلطنة` in `L532` `Mamluk_c`; Persian `۱` in `L23` `temple2`), **1 corrupted HTML escape** (`L84` `ड\\">\\नियल ११:३`), **1 wrong date** (`L73` `१०००` instead of `1008`), **severe proper-name/book errors** (`L203` `योहाफ`, `L208` `बालाक`, `L228` `यशू` for Joshua, `L365` `यहूदी?`, `L419` `जपान्या` for Zechariah, `L465` `प्रेक्षकांची कृत्ये`), **gibberish verbs** (`L447`/`L451` `जिंकोत्से`), **hallucinated citation** (`L135` `प्रकटीकरण २६/२` for `QfR 26/2`), **3 ZWJs** (`L377`, `L386`, `L388`), **1 NFD** (`L131`), and **5 inconsistent BCE forms**.

| Issue Category | Affected Active Rows | Examples |
|---|---:|---|
| **1. Critical factual, SOV-layout, duplicate & dropped-content overrides** | 7 (on `claude` base) | `L80` `moses_escape`: **`११५३` → `१५५३`** (`1553 B.C.E.` typo in `claude`); `L19`/`L50` SOV layout (`L50` blank `' '` + `L19` `'व्या वर्षी राजा झाला'` must be preserved); `L448–L449` `daniel2_4`/`5` awkward SOV split; `L425` `Hosea` colliding as `होशे` with `L424` `Hoshea` (should be NWT `होशेय`); `L132` `Angloamerica2` dropped `World Power` (`जागतिक सत्ता`) |
| **2. Severe MT & theological/grammar blunders (on `claude` base)** | 11 | `L136` `gog_of_magog`: **`मागोगचा गोगचा हल्ला`** (`-चा -चा` error → `मागोगच्या गोगचा हल्ला`); `L141` `great_crowd`: `एक मोठी गर्दी` → NWT **`एक मोठा लोकसमुदाय`**; `L58` `ransom`: `"यज्ञ बंद करणे"` → NWT Daniel 9:27 `बलिदान व अर्पण`; `L68–L69` `"न्यू वर्ल्ड ट्रान्सलेशन"` + gender mismatch in `L69` → NWT **`“पवित्र शास्त्र नवे जग भाषांतर”`**; `L22` `न्यायाधीशांचा काळ` → NWT `शास्त्यांचा काळ`; `L86`/`L88`/`L92` `(श्लोक ५)` → `(व. ५)` / `(वचन ५)`; `L95` `(w२० मे)` |
| **3. Raw English in `text` (510 rows), footnotes (`*_fn`) & proper names** | 510 in `text` (incl. 20 footnotes) | 510 active rows in `text` are raw English (456 matching `english` + 54 pre-sync English strings); `claude` overrides for footnotes `L351` (`होशेय`), `L368` (`शास्ते`), `L355` (`कूशी`); NWT proper names `L208` `दबोरा`, `L59` `कॉर्नेलियसचा`, `L441` `मेद-पारस`, `L42/80/81/162/349` `मिसर` vs `इजिप्त` |
| **4. Era markers, circa, verse markers, Bible books & numeral script** | ~65 in `claude` (+26 `checked=True` if Devanagari) | `claude` uses `ईसापूर्व` / `स.यु.` (and `इ.स.` in `L73`, `सामान्य युग (स.यु.)` in `L6`) vs. official JW Marathi NWT **`सा.यु.पू.`** / **`सा.यु.`** (`jw.org/mr`); book names `प्रेषितांची कृत्ये` → **`प्रेषितांची कार्यं`** (`L80`, `L83`, `L465`), `निर्गमन` → **`निर्गम`** (`L80`, `L157`), `होशे` → **`होशेय`** (`L351`, `L425`), `न्यायाधीश` → **`शास्ते`** (`L368`); Devanagari `०–९` vs. ASCII `0–9` in `L471–L496` |
| **5. Grammar, date order, quotes & typography** | 12 | Straight ASCII quotes `"` in 7 rows (`L58`, `L65`, `L68–70`, `L74`, `L135`) → `“...”`; US Month-Day order in `L158` (`ऑगस्ट ११`) & `L161` (`सप्टेंबर ३`) → `११ ऑगस्ट` / `३ सप्टेंबर`; `L149` `अॅनो` → `ॲनो`; `L48` missing `मध्ये` |

---

## 1. Critical Factual, SOV-Layout, Duplicate & Dropped-Content Overrides

All checks below audit `text` (current raw English) and the proposed **`claude` (`col 12`)** base:

| Line | Key | English | Current `text` | Proposed `claude` Base | Required Override / Action | Issue |
|---:|---|---|---|---|---|---|
| 19 | `age_kings` | `' '` | `व्या वर्षी राजा झाला` | `' '` *(blank)* | **Keep current `text`** (`व्या वर्षी राजा झाला`) | Intentional Marathi SOV layout (`python/6000.py:516`); `claude` is blank |
| 50 | `became_king` | `becomes king at age` | `' '` *(blank)* | `वयाच्या ... व्या वर्षी राजा होतो` | **Keep current `text` blank** (`' '`) | Intentional SOV counterpart to `L19`; overwriting breaks `python/6000.py:516` |
| 80 | `moses_escape` | `1553 B.C.E. Moses has to escape Egypt – Exodus 2:15, Acts 7:23` | *Raw English* | `११५३ ईसापूर्व मोशेला मिसर सोडावे लागले – निर्गमन २:१५, प्रेषितांची कृत्ये ७:२३` | `१५५३ सा.यु.पू. मोशेला मिसर सोडावे लागले – निर्गम २:१५, प्रेषितांची कार्यं ७:२३` | **Wrong year `११५३` instead of `१५५३`** in `claude` (+ NWT era & book overrides) |
| 132 | `Angloamerica2` | `The Anglo-American World Power is symbolized by the feet of iron mixed with clay in the prophecy in Daniel 2:33, 41-43` | *Pre-sync English* | `अँग्लो-अमेरिकन दानीएल २:३३, ४१–४३ मधील लोखंड मिश्रित चिखलाच्या पायाच्या भविष्यवाणीने दर्शविले आहे` | `दानीएल २:३३, ४१–४३ मधील भविष्यवाणीत लोखंड व मातीमिश्रित पायांनी अँग्लो-अमेरिकन जागतिक सत्ता दर्शवली आहे` | **`claude` dropped `World Power` (`जागतिक सत्ता`)** and inverted subject/instrument |
| 425 | `Hosea` | `Hosea` | *Raw English* | `होशे` | `होशेय` | **Duplicate collision** with `L424` `Hoshea` (`होशे`); official JW Marathi NWT (`jw.org/mr`) book/prophet name is **`होशेय`** |
| 448 | `daniel2_4` | `Cyrus decrees return` | *Raw English* | `सायरस यहुद्यांना परत येण्याची आज्ञा देतो` | `सायरस यहुद्यांना यरुशलेमला` *(or `कोरेश यहुद्यांना यरुशलेमला`)* | Two-line SOV split with `L449`: `claude` puts the full verb on line 1 and leaves `यरुशलेमला` dangling on line 2 |
| 449 | `daniel2_5` | `of Jews to Jerusalem` | *Raw English* | `यरुशलेमला` | `परत येण्याची आज्ञा देतो` | Completes natural two-line Marathi SOV flow with `L448` |

*Trap verification (`claude` passes these cleanly):* `L117` (`गिलगामेश आणि अगा 𒇽𒆥𒄄𒀀𒀝𒂵`), `L151` (`उर तिसरे राजघराणे 𒋀𒀕𒆠`), and `L152` (`हम्मुराबी 𒄩𒄠𒈬𒊏𒁉`) preserve all Sumerian cuneiform signs identically. Known MT homonym traps are handled correctly in `claude`: `L315` `Ham` (`हाम`), `L244` `Lot` (`लोट`), `L226` `Job` (`ईयोब`), `L266` `Dan` (`दान`), `L309` `Medan` (`मेदान`), `L255` `Levi` (`लेवी`), `L278` `Basemath` (`बासमत`), `L277` `Mahalath` (`महलत/`), `L172`/`L539` `Vandals` (`व्हँडल्स`), `L540` `Lombard` (`लोंबार्ड राज्य`), `L504` `Oxyrhynchus` (`ऑक्सिरिंकस पापिरी`), `L509–510` `Southern/Northern Song` (`दक्षिण सोंग`/`उत्तर सोंग`), `L60` `pre-Columbian` (`कोलंबसपूर्व`), and `L114–115` `Lachish` (`लाखिश पत्रे`, `लाखिश शिल्पे`).

---

## 2. Severe Machine-Translation, Theological & Grammar Blunders (on `claude` Base)

| Line | Key | English | Proposed `claude` Base | Proposed Fix | Issue |
|---:|---|---|---|---|---|
| 22 | `timespan_judges2` | `Time of the judges` | `न्यायाधीशांचा काळ` | `शास्त्यांचा काळ` | Secular `न्यायाधीश` ("court judge") instead of JW Marathi NWT **`शास्ते`** / `शास्ता` (`jw.org/mr`) |
| 58 | `ransom` | `Middle of week “sacrifice to cease” Daniel 9:27` | `आठवड्याच्या मध्यात "यज्ञ बंद करणे" दानीएल ९:२७` | `आठवड्याच्या मध्यात “बलिदान व अर्पण बंद पडेल” दानीएल ९:२७` *(or `“बलिदान बंद पडेल”`)* | `jw.org/mr` Daniel 9:27 explicitly renders this **`बलिदान व अर्पण बंद करेल`** (`बलिदान`, not Hindu/Sanskrit `यज्ञ`) |
| 68 | `new_world_translation1` | `“New World Translation of the Holy Scriptures” released in Manchester, England on June 18, 1960, reintroduces the name Jehovah in many parts of the Bible` | `"पवित्र शास्त्राचे न्यू वर्ल्ड ट्रान्सलेशन" १८ जून १९६० रोजी मँचेस्टर, इंग्लंड येथे प्रकाशित झाले, बायबलच्या अनेक भागांत यहोवा हे नाव पुन्हा समाविष्ट केले` | `“पवित्र शास्त्र नवे जग भाषांतर” १८ जून १९६० रोजी मँचेस्टर, इंग्लंड येथे प्रकाशित झाले, ज्याने बायबलच्या अनेक भागांत यहोवा हे नाव पुन्हा समाविष्ट केले` | Left English title transliterated (`न्यू वर्ल्ड ट्रान्सलेशन`) instead of official JW Marathi title **`पवित्र शास्त्र नवे जग भाषांतर`** (`jw.org/mr`) |
| 69 | `new_world_translation2` | `Revised “New World Translation of the Holy Scriptures” released at annual meeting 2013, optimized to be used digitally and online` | `"पवित्र शास्त्राचे न्यू वर्ल्ड ट्रान्सलेशन" चे सुधारित आवृत्ती २०१३ च्या वार्षिक सभेत प्रकाशित झाले, डिजिटल आणि ऑनलाइन वापरासाठी अनुकूलित` | `सुधारित “पवित्र शास्त्र नवे जग भाषांतर” २०१३ च्या वार्षिक सभेत प्रकाशित झाले, डिजिटल व ऑनलाइन वापरासाठी अनुकूलित` | Untranslated title + **gender mismatch** (`चे सुधारित आवृत्ती ... प्रकाशित झाले` mixes neuter `चे`/`झाले` with feminine `आवृत्ती`) |
| 83 | `affliction` | `400-year affliction (Acts 7:6) – Ishmael 1913 B.C.E.` | `४०० वर्षांचे पीडन (प्रेषितांची कृत्ये ७:६) – इश्माएल १९१३ ईसापूर्व` | `४०० वर्षांचा छळ (प्रेषितांची कार्यं ७:६) – इश्माएल १९१३ सा.यु.पू.` | `पीडन` is stiff/unnatural compared to `छळ` (`gemini`), plus `प्रेषितांची कृत्ये` → NWT `प्रेषितांची कार्यं` and `ईसापूर्व` → `सा.यु.पू.` |
| 86 | `king_north` | `Seleucus I Nicator (v5) Syria to Antiochus III (v10) and Seleucus IV (v18, 19) down to Octavian (v20) and Tiberius (v21-24)` | `सेलेयुकस पहिला निकेटर (श्लोक ५) सीरिया ते अँटिओकस तिसरा (श्लोक १०) आणि सेलेयुकस चौथा (श्लोक १८, १९) ऑक्टेव्हियन (श्लोक २०) आणि टायबेरियसपर्यंत (श्लोक २१–२४)` | `सेल्यूकस पहिला निकेटर (व. ५) सीरिया ते अँटिओकस तिसरा (व. १०) आणि सेल्यूकस चौथा (व. १८, १९) ऑक्टेव्हियन (व. २०) ते टायबेरियसपर्यंत (व. २१–२४)` | `(श्लोक ...)` is Hindu/Sanskrit verse terminology; Marathi NWT uses **`वचन`** / compact **`(व. ५)`**; also `सेलेयुकस` → `सेल्यूकस` |
| 88 | `king_south` | `Ptolemy I, II, III, IV (v11, 12), V (v15, 16) to the Battle of Actium 31 B.C.E.` | `टॉलेमी पहिला, दुसरा, तिसरा, चौथा (श्लोक ११, १२), पाचवा (श्लोक १५, १६) ते ऍक्टियमची लढाई ३१ ईसापूर्व` | `टॉलेमी पहिला, दुसरा, तिसरा, चौथा (व. ११, १२), पाचवा (व. १५, १६) ते ॲक्टियमची लढाई ३१ सा.यु.पू.` | `(श्लोक ...)` → `(व. ...)`, `ऍक्टियमची` → `ॲक्टियमची` (`ॲ` U+0972), `ईसापूर्व` → `सा.यु.पू.` |
| 92 | `king_north2` | `Germany with Emperor William I 1871 (v28), 1914 (v29), 1935 (v30b), 1939 (v31a)` | `सम्राट विल्यम पहिला सह जर्मनी १८७१ (श्लोक २८), १९१४ (श्लोक २९), १९३५ (श्लोक ३०ब), १९३९ (श्लोक ३१अ)` | `सम्राट विल्यम पहिल्यांसह जर्मनी १८७१ (व. २८), १९१४ (व. २९), १९३५ (व. ३०ब), १९३९ (व. ३१अ)` | `(श्लोक ...)` → `(व. ...)` + oblique inflection `पहिल्यांसह` |
| 95 | `king_north5` | `Russia since 2017 (w20 May)` | `२०१७ पासून रशिया (w२० मे)` | `२०१७ पासून रशिया (w२० मे)` *(or `(w20 मे)` — see Q4)* | Keep publication code `w20` distinct (unlike `gemini`'s `(२० मे w२०)` which reads as "May 20"); decide Latin `w` vs. Devanagari |
| 101 | `affliction1` | `400-year affliction` | `४०० वर्षांचे पीडन` | `४०० वर्षांचा छळ` | Consistency with `L83` |
| 136 | `gog_of_magog` | `Attack of Gog of Magog (Ezekiel 38:1, 2, 9-12, 18-23)` | `मागोगचा गोगचा हल्ला (यहेज्केल ३८:१, २, ९–१२, १८–२३)` | `मागोगच्या गोगचा हल्ला (यहेज्केल ३८:१, २, ९–१२, १८–२३)` | **Duplicated `-चा` suffix (`मागोगचा गोगचा`)**; oblique `मागोगच्या` is required before `गोगचा` |
| 141 | `great_crowd` | `A great crowd survives Armageddon (Revelation 7:9, 14; Psalm 37:9-11)` | `एक मोठी गर्दी आर्मागेदोनमधून वाचते (प्रकटीकरण ७:९, १४; स्तोत्र ३७:९–११)` | `एक मोठा लोकसमुदाय आर्मागेदोनमधून वाचतो (प्रकटीकरण ७:९, १४; स्तोत्र ३७:९–११)` | `एक मोठी गर्दी` ("a big crowd") misses the official JW Marathi NWT Revelation 7:9 term **`मोठा लोकसमुदाय`** (`jw.org/mr`) |

---

## 3. Raw English in `text` (510 Rows), Footnotes (`*_fn`) & Proper Names

### A. Untranslated English in `text` (510 Active Rows)
All **510** unchecked non-layout translatable rows in `text` are still raw English (456 matching `english` + 54 pre-reference-sync English strings, including `Schammah` at L282, `Jeoahaz` at L400–401, `Schallum` at L420, `Habakuk` at L431, `400 year infliction` at L83/L101, and old `BCE`/`BC`/`CE`/`AD` variants). Populating all 510 rows from `claude` (`col 12`) resolves every raw English string in `text` cleanly in one pass, subject to the overrides in Sections 1–5.

### B. Footnotes Cluster (`L349–L369`) on `claude` Base
`claude` translates all 20 footnotes cleanly with zero English demonyms/book names and zero stray colon spaces (`१३:३`), requiring only 3–4 JW Marathi NWT overrides:

| Line | Key | English | Proposed `claude` Base | Override / Note |
|---:|---|---|---|---|
| 349 | `Ham_fn` | `1) Egyptians: Psalm 105:23` | `१) मिसरी: स्तोत्र १०५:२३` | Clean (or `इजिप्शियन` if aligning `मिसर` → `इजिप्त`) |
| 351 | `Aram_fn` | `3) Arameans: Hosea 12:12` | `३) अरामी: होशे १२:१२` | Override **`होशे` → `होशेय`** (official JW Marathi NWT book name) |
| 355 | `Cush_fn` | `7) Ethiopians [Cushites]: 2 Kings 19:9` | `७) इथिओपियन [कुशी]: २ राजे १९:९` | Align vowel length **`[कूशी]`** with `L328` `कूश` (or keep `कुश`/`कुशी` consistently) |
| 368 | `Amorite_fn` | `19) Amorites: Judges 6:10` | `१९) अमोरी: न्यायाधीश ६:१०` | Override **`न्यायाधीश` → `शास्ते`** (official JW Marathi NWT book name) |

### C. Proper Names & Historical Figures (on `claude` Base)
- **`L208` `Barak`**: `claude` has `बाराक, देबोरा, याएल` → override `देबोरा` to JW Marathi NWT **`दबोरा`** (`बाराक, दबोरा, याएल`, verified on `jw.org/mr`).
- **`L59` `cornelius`**: `claude` has `करनेल्यसचा` → `jw.org/mr` uses **`कॉर्नेलियसचा`** (whereas traditional Marathi BSI Bible uses `करनेल्य`).
- **`L441` `Medopersia_c`**: `claude` has `मेदो-पर्शिया` → `jw.org/mr` uses **`मेद-पारस`** (though `मेदो-पर्शिया` is also understood).
- **`L42`, `L80`, `L81`, `L162`, `L349` (`मिसर` vs. `इजिप्त`)**: `claude` uses traditional Marathi `मिसर` (`मिसरमधून`, `मिसरला`, `मिसरी`), while modern `jw.org/mr` articles and NWT prose predominantly use **`इजिप्त`**. Either is valid Marathi; pick one consistently.
- **`L139`, `L141` (`आर्मागेदोन` vs. `हर्मगिदोन`)**: Both appear on `jw.org/mr`; `claude` uses `आर्मागेदोन`.
- **`L85` `persia` / `L448` `daniel2_4` (`सायरस` vs. `कोरेश`)**: `claude` uses English-derived `सायरस`, while `jw.org/mr` often uses traditional Marathi NWT **`कोरेश`** (and `gemini` used `कोरेश` in `L85`). Both are clear.

---

## 4. Era Markers, Circa (`सु.`), Verse Markers, Bible Books & Numeral Script

### A. Era Markers (`सा.यु.पू.` / `सा.यु.` vs. `ईसापूर्व` / `स.यु.`)
`claude` (`col 12`) uses **`ईसापूर्व`** (Hindi-leaning "before Jesus") for `B.C.E.` and **`स.यु.`** for `C.E.` across almost all dated rows — EXCEPT **`L73`** (`leningrad_codex`), which uses **`इ.स. १००८`**, and **`L6`** (`CE`), which reads **`सामान्य युग (स.यु.)`** (mixing `सामान्य` = `सा.` with `स.यु.`).

Verified on **`jw.org/mr`**, official JW Marathi NWT publications use:
- **`सा.यु.पू.`** (*साधारण युगापूर्वी* = `B.C.E.`)
- **`सा.यु.`** (*साधारण युग* = `C.E.`)

Standardizing `L5`, `L6`, and all ~45 era-marked rows (`L4`, `L13–15`, `L20–21`, `L25–27`, `L29`, `L35–49`, `L51`, `L57`, `L59`, `L73–76`, `L78`, `L80–81`, `L83`, `L85`, `L88`, `L105–116`, `L120–125`, `L129–130`, `L148`, `L158–159`, `L161–162`, `L457–463`, `L466–470`) to **`सा.यु.पू.`** and **`सा.यु.`** (with `L5` = `सा.यु.पू.` and `L6` = `सा.यु.`) aligns the entire timeline with official JW Marathi NWT (see **MR-2**).

### B. Circa & Verse Markers
- **Circa (`सु.`):** `claude` consistently uses **`सु.`** (abbreviation of *सुमारे*) across all 20 circa entries (`L35–41`, `L51`, `L75–78`, `L106`, `L108–112`, `L114–116`, `L120–121`, `L130`, `L148`, `L159`, `L166`, `L171`, `L173`). No mixed `c.`/`अंदाजे` remain.
- **Verse markers (`(v5)`, `(v10)`, `(v28)`, `(v30b)` in `L86`, `L88`, `L92`):** Replace `claude`'s `(श्लोक ५)` with Marathi Christian/JW **`(व. ५)`** (compact, matching English `(v5)`) or `(वचन ५)`.

### C. Official JW Marathi NWT Bible Book Names (`jw.org/mr`)
Four book names in `claude` differ from the official JW Marathi NWT book list verified on `jw.org/mr`:
- **Acts (`L80`, `L83`, `L465`):** `प्रेषितांची कृत्ये` → **`प्रेषितांची कार्यं`**
- **Judges (`L368` + `L22`):** `न्यायाधीश` → **`शास्ते`**
- **Hosea (`L351`, `L425`):** `होशे` → **`होशेय`** (also disambiguates from King `Hoshea` at `L424`)
- **Exodus (`L80`, `L157`):** `निर्गमन` → **`निर्गम`** (in book citations; `L42` `मिसरमधून निर्गमन` is the historical noun and may remain `निर्गमन`)

### D. Numeral Script: Devanagari (`०–९`) vs. Western Arabic (`0–9`)
- `claude` (and `gemini`) use **Devanagari digits (`०–९`)** across all 172 numeric rows (`L3–L470`, `L502`, `L505`).
- The **26 `checked=True` rows** (`L471–L496`) are pure numeric date ranges in **Western Arabic digits (`0–9`)** (e.g., `804 – 1431`), and `L2` (`version`) is `6.12`.
- On `jw.org/mr`, Devanagari digits (`१ राजे ६:१`, `दानीएल ११:४०`) are standard in NWT Bible text, while Western Arabic digits also appear in some web articles. Populating `text` from `claude` without aligning `L471–L496` would mix Devanagari digits in `L3–L470` with ASCII digits in `L471–L496` (see **MR-3**).

---

## 5. Grammar, Date Order, Quotes & Typography (on `claude` Base)

| Line | Key | Proposed `claude` Base | Proposed Fix | Issue |
|---:|---|---|---|---|
| 48 | `event_destruction_jerusalem2` | `टीटसच्या नेतृत्वाखाली रोमने ७० स.यु. यरुशलेमाचा नाश केला` | `टीटसच्या नेतृत्वाखाली रोमने ७० सा.यु. मध्ये यरुशलेमाचा नाश केला` | Missing postposition `मध्ये` after era marker |
| 49 | `event_1914` | `राष्ट्रांच्या काळाचा अंत (लूक २१:२४), देवाचे राज्य १९१४ स.यु. मध्ये स्वर्गात राज्य करू लागले` | `परराष्ट्रांच्या नेमलेल्या काळांचा अंत (लूक २१:२४), देवाचे राज्य १९१४ सा.यु. मध्ये स्वर्गात राज्य करू लागले` | JW Marathi NWT Luke 21:24 phrasing (`परराष्ट्रांच्या नेमलेल्या काळांचा अंत`) |
| 58, 65, 68, 69, 70, 74, 135 | *7 quoted rows* | ASCII `"..."` | Typographic `“...”` | Replace straight ASCII double quotes with standard typographic quotes matching `english` |
| 149 | `Dionysius_Exiguus` | `डायोनिशियस एक्झिग्युस, अॅनो डोमिनीचा शोधक` | `डायोनिशियस एक्झिग्युस, ॲनो डोमिनीचा शोधक` | Decomposed `अॅ` → single Marathi vowel `ॲ` (`U+0972`, matching `L90`, `L107`, `L132`) |
| 158 | `maya_calendar` | `माया दिनदर्शिकेची गणना केलेली सुरुवात ऑगस्ट ११, ३११४ ईसापूर्व` | `माया दिनदर्शिकेची गणना केलेली सुरुवात ११ ऑगस्ट, ३११४ सा.यु.पू.` | American Month-Day order (`ऑगस्ट ११`) → Marathi Day-Month order (`११ ऑगस्ट`) |
| 161 | `tres_zapotes` | `सप्टेंबर ३, ३२ ईसापूर्व` | `३ सप्टेंबर, ३२ सा.यु.पू.` | American Month-Day order (`सप्टेंबर ३`) → Marathi Day-Month order (`३ सप्टेंबर`) |
| 505 | `p52` | `पापिरस पी५२` | `पॅपिरस पी५२` *(or `पॅपिरस P52`)* | Standard Marathi spelling `पॅपिरस` (matching `L504` / loanword `papyrus`) |

---

## 6. Questions Before Applying Changes

1. **MR-1 — Populate `text` from `claude` (`col 12`) + overrides?** Approve populating the 510 raw English active rows in `text` from `claude` (`col 12`) while preserving `L2` (`6.12`), `L19` (`व्या वर्षी राजा झाला`), `L50` (blank `' '` for SOV layout), and `L471–L496`, together with the factual/NWT/grammar overrides in Sections 1–5 (`L80` `११५३` → `१५५३`, `L132` `जागतिक सत्ता`, `L136` `मागोगच्या गोगचा हल्ला`, `L141` `मोठा लोकसमुदाय`, `L425`/`L351` `होशेय`, `L448–449` Daniel 2 SOV split, `L68–69` `पवित्र शास्त्र नवे जग भाषांतर`, `L58` `बलिदान व अर्पण`, `L208` `दबोरा`, `L59` `कॉर्नेलियसचा`)?
2. **MR-2 — Era markers & JW Marathi NWT book names:** Standardize all era markers to official JW Marathi NWT **`सा.यु.पू.`** / **`सा.यु.`** (`jw.org/mr`) instead of `claude`'s `ईसापूर्व` / `स.यु.` (and `L73` `इ.स.`), and align all Bible book citations (`प्रेषितांची कार्यं`, `शास्ते`, `होशेय`, `निर्गम`) and `(व. ५)` verse markers with `jw.org/mr`?
3. **MR-3 — Numeral script (`०–९` vs. `0–9`):** Keep **Devanagari digits (`०–९`)** across all translated rows AND convert the 26 `checked=True` numeric ranges (`L471–L496`, keeping `L2` `6.12` and optionally `L505` `P52` ASCII) for script consistency—or convert all `claude` Devanagari digits to **Western Arabic (`0–9`)** to match `L471–L496`?
4. **MR-4 — Traditional vs. modern `jw.org/mr` loanwords & codes:** Prefer `claude`'s traditional Marathi Bible `मिसर`/`मिसरी` (`L42`, `L80`, `L81`, `L162`, `L349`) or modern `jw.org/mr` `इजिप्त`/`इजिप्शियन` (and `L441` `मेदो-पर्शिया` vs. `jw.org/mr` `मेद-पारस`), and keep `(w२० मे)` or `(w20 मे)` for `L95` (`king_north5`)?
