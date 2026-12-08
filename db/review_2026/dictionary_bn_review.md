# Audit & Proposed Fixes for db/dictionary_bn.csv (Branch 6.12)

## Applied Status (2026-12-08, branch `6.12`)

- **Updated active rows**: **216** of 539 active rows in [dictionary_bn.csv](../dictionary_bn.csv) (out of 217 flagged; L64 `septuagint` retained `(LXX)` as recommended).
- **Confirmed conventions applied**:
  - **BN-1 (Sections 1–5 & NWT names)**: Fixed `leningrad_codex` (L73: `১০০৮ খ্রিস্টাব্দে...`), `epic_gilgamesh` (L118), `western-han` (L123), `millennium` (L140), `Kenan` (L184), `Manasseh2` (L263 `(মনঃশি`), `Ammon_fn` (L358); fixed all 11 homonym/mistranslation bugs (`Job`→`ইয়োব`, `Lot`→`লোট`, `southern-song_c`/`northern-song_c`→`দক্ষিণ সং`/`উত্তর সং`, `vandals_c`→`ভ্যান্ডাল`, `ming-dynasty_c`→`সাম্রাজ্যিক...`, `event_destruction_jerusalem2`→`টাইটাসের...`, `daniel2_4`/`5`/`8`, `revival_le_dynasty_c`); updated all 8 Section 3B footnotes (including `এলামীয়রা: ইষ্রা ৪:৯` L352, `ইথিওপীয় [কূশীয়]: ২ রাজাবলি ১৯:৯` L355, `ইমোরীয়রা: বিচারকর্ত্তৃগণের বিবরণ ৬:১০` L368) and all 79 Anglicized Genesis/Judges/Prophets/Kings/gentilic rows (including L208 `Barak` = `বারক, দবোরা, যায়েল`), plus Section 4C NWT terms and Section 5 typography fixes; preserved SOV `became_king` (L50 `' '`) + `age_kings` (L19).
  - **BN-2 (Era markers)**: Standardized all 78 era marker occurrences across 77 rows to `খ্রিস্টপূর্ব` / `খ্রিস্টাব্দ`, stripped trailing `।` on L457–461, and stripped `-এ` on L462.
  - **BN-3 (Native Bengali digits)**: Converted all active `text` digits (including L471–496 `checked=True` ranges, L355, L140, L95, L135, and L502 `কোভিড-১৯`) to native Bengali digits `০–৯`, keeping only `L2 version = '6.12'` ASCII (`L505 p52 = 'প্যাপিরাস পি৫২'` already uses Bengali digits).
  - **BN-4 (Circa, citations, NWT title)**: Kept normalized `আনু.` circa markers and `(পদ ...)` Daniel 11 markers; updated L68 to `“পবিত্র বাইবেল—নতুন জগৎ অনুবাদ”` (dropping redundant `(New World Translation)`), L95 to `(w২০ মে)`, L135 to `QfR ২৬/২, ২৫/১১`, and L149 dropping `(AD)`.
- **Verification**: 573 lines (header + 572 data rows), 15 columns per row, LF (`\n`) line endings, header/33 `deprecated` rows/all non-`text` columns byte-for-byte unchanged, 3/3 cuneiform parity (`gilgamesh`, `ur3`, `hammurabi`), `Barak` (L208) includes `দবোরা` & `যায়েল`, 0 ZWSP/BOM/NFD artifacts, 0 unintended blank active rows, and 0 ASCII digits in active `text` rows outside `L2 version = '6.12'`.

## Summary of Findings

Out of **539** active translatable rows in [dictionary_bn.csv](../dictionary_bn.csv) (572 data rows total; 33 `deprecated`), **26** are marked `checked=True` (exclusively the pure numeric empire/dynasty year ranges at L471–L496, all written in ASCII `0–9`). Across the 539 active rows, **217 unique active rows** are flagged across five severity tiers—covering a wrong century (`108` instead of `1008`), classic Google Translate homonym blunders (`Job` → "employment", `Lot` → "many", `Song` → "music", `Vandals` → "hooligans", `imperial` → "imperialist"), an NT/Roman Titus confusion, broken parentheses, mixed Bengali/ASCII numerals, untranslated English/Latin snippets, a massive split between Anglicized proper nouns and official JW Bengali NWT (*পবিত্র বাইবেল—নতুন জগৎ অনুবাদ*) names, and mixed era spellings (`খ্রিষ্টপূর্ব`/`খ্রিস্টপূর্ব`/`খ্রিস্টপূর্বাব্দ`):

| Issue Category | Unique Flagged Rows | Total in Category | Key Examples |
|---|---:|---:|---|
| **1. Critical factual, wrong-year & structural bugs** | 7 | 7 | `leningrad_codex` (L73: **`১০৮`** [108] instead of **`১০০৮`** [1008] + `(AD 1008)`); `epic_gilgamesh` (L118: `উন্নিবনি` typo); `western-han` (L123: redundant `পশ্চিম হান` on date-only key); `millennium` (L140: mixed `২০:৪, 6`); `Kenan` (L184: `কেনান (কেনান)`); `Manasseh2` (L263: stray `)`); `Ammon_fn` (L358: truncated `যিহোশু`) |
| **2. Severe Google Translate & homonym blunders** | 11 | 11 | `Job` (L226: **`চাকরি`** = "employment"); `Lot` (L244: **`অনেক`** = "many"); `southern-song_c`/`northern-song_c` (L509–510: **`দক্ষিণী গান`/`উত্তরের গান`** = "music"); `vandals_c` (L539: **`ভাঙচুরকারীরা`** = "hooligans"); `ming-dynasty_c` (L507: **`সাম্রাজ্যবাদী`** = "imperialist"); `event_destruction_jerusalem2` (L48: **`তীতের`** = disciple Titus instead of **`টাইটাসের`**); `daniel2_8` (L452: missing verb); `daniel2_4`/`daniel2_5` (L448–449: split SVO); `revival_le_dynasty_c` (L537: `প্রভু`) |
| **3. Untranslated English/Latin, footnotes & Anglicized NWT names** | 93 | 93 | Untranslated `LXX` (L64), `(New World Translation)` (L68), `w20` (L95), `QfR 26/2, 25/11` (L135), `(AD)` (L149), `COVID-19` (L502); 8 additional footnote issues in L351–368 (`7) ইথিওপিয়ান [কুশিট]: 2 কিংস 19:9`, `এজরা`, `তেমীয়রা`, singular demonyms); **79** additional Anglicized names/gentilics (`মোজেস`, `জোসেফ`, `জ্যাকব`, `আইজ্যাক`, `ডেভিড`, `সলোমন`, `কেইন`, `অ্যাবেল`, `হ্যাম`, `জেবুসাইট`, `ড্যানিয়েল`, `ইজেকিয়েল`) vs. JW NWT |
| **4. Era markers, ASCII numerals (`checked=True`) & NWT consistency** | 98 | 101 | Mixed `খ্রিষ্টপূর্ব` (35), `খ্রিস্টপূর্ব` (1), `খ্রিস্টপূর্বাব্দ` (13), `খ্রিষ্টাব্দ` (20), `খ্রিস্টাব্দ` (9); **26 `checked=True` rows** (L471–496) in ASCII `0–9`; non-NWT forms in prose/Daniel 2 (`বাপ্তাইজ হন` L59, `ব্যাবিলন`/`জেরুজালেম`/`অ্যাংলো-আমেরিকা` L440–455) |
| **5. Grammar, spelling, typography & Unicode cleanup** | 8 | 15 | Trailing dari `।` on L457–461; locative `-এ` on L462; `নিশান`→`নিসান` (L42); `আংকর বাট`→`আংকর ভাট` (L98); `বাবিল দুর্গ/স্তূপ` (L100); `জেরোবোয়াম ২` (L403); `গ্রীস`→`গ্রিস` (L442); `পশ্চিম/পূর্ব ঝো`→`চৌ` (L516–517); `-গুলি`→`-সমূহ` (L522–523). **0 ZWSP/NFD/homoglyphs**; intentional SOV `became_king` (L50) & conjunct ZWJ (L250) verified |

*(Positive baseline checks: all 3 Sumerian cuneiform rows `gilgamesh` L117, `ur3` L151, `hammurabi` L152 match `english` byte-for-byte; `Barak` L208 properly retains `বারাক, দেবোরা, যায়েল`; all 29 circa strings consistently use `আনু.`; all 3 Daniel 11 verse markers use localized `(পদ ৫)` / `(পদ ৩০খ)` / `(পদ ৩১ক)`; zero ZWSP/BOM/NFD artifacts; and L50 `became_king = ' '` + L19 `age_kings = 'বছর বয়সে রাজা হন'` is an intentional SOV layout split verified in `python/6000.py` L516.)*

---

## 1. Critical Factual, Wrong-Year & Structural Bugs

| Line | Key | English | Current `text` | Proposed Fix | Issue |
|---:|---|---|---|---|---|
| 73 | `leningrad_codex` | Leningrad Codex written in Cairo 1008 C.E. | `কায়রোতে কোডেক্স লেনিনগ্রাদ লিখিত ১০৮ খ্রিষ্টাব্দ (AD 1008)` | `১০০৮ খ্রিস্টাব্দে কায়রোতে কোডেক্স লেনিনগ্রাদ লিখিত` | **Wrong year `১০৮` (108!) instead of `১০০৮` (1008)**, plus leftover English `(AD 1008)` |
| 118 | `epic_gilgamesh` | Epic of Gilgamesh (Sîn-lēqi-unninni) | `গিলগামেশের মহাকাব্য (সিন-লেকি-উন্নিবনি)` | `গিলগামেশের মহাকাব্য (সিন-লেকি-উন্নিন্নি)` | Typo **`উন্নিবনি`** (*unnibni*) instead of **`উন্নিন্নি`** (*unninni*) |
| 123 | `western-han` | 207 BC – 9 CE | `পশ্চিম হান ২০৭ খ্রিষ্টপূর্ব – ৯ খ্রিষ্টাব্দ` | `২০৭ খ্রিস্টপূর্ব – ৯ খ্রিস্টাব্দ` | Redundant `পশ্চিম হান` prepended to date-only key (box label `Western Han` is at L518 `western-han_c`) |
| 140 | `millennium` | God’s Kingdom begins its 1000-year reign (Revelation 5:9, 10; 20:4, 6) | `ঈশ্বরের রাজ্যের ১০০০ বছরের শাসন শুরু (প্রকাশিত বাক্য ৫:৯, ১০; ২০:৪, 6)` | `ঈশ্বরের রাজ্যের ১০০০ বছরের শাসন শুরু (প্রকাশিত বাক্য ৫:৯, ১০; ২০:৪, ৬)` | Stray ASCII digit `6` inside Bengali verse ref `২০:৪, 6` |
| 184 | `Kenan` | Kenan (Cainan) | `কেনান (কেনান)` | `কেনান (কৈনন)` *(or `কৈনন (কাইনান)`)* | Identical duplicate `কেনান (কেনান)` collapses the two spelling variants |
| 263 | `Manasseh2` | (Manasseh | `(মানাসেহ)` | `(মনঃশি` *(or `(মানাসেহ`)* | Stray closing `)` breaks concatenation with L264 `এবং ইফ্রাইম)` → `(মানাসেহ) এবং ইফ্রাইম)` |
| 358 | `Ammon_fn` | 10) Ammonites: Joshua 12:2 | `১০) অম্মোনীয়রা: যিহোশু ১২:২` | `১০) অম্মোনীয়রা: যিহোশূয় ১২:২` | Truncated book name **`যিহোশু`** (missing final `য়` and `ূ` vs. L350/L364/L369 `যিহোশূয়`) |

---

## 2. Severe Google Translate & Homonym Blunders

| Line | Key | English | Current `text` | Proposed Fix | Issue |
|---:|---|---|---|---|---|
| 48 | `event_destruction_jerusalem2` | Destruction of Jerusalem 70 C.E. by Rome under Titus | `তীতের অধীনে রোম কর্তৃক যিরূশালেমের ধ্বংস ৭০ খ্রিষ্টাব্দ` | `টাইটাসের অধীনে রোম কর্তৃক যিরূশালেমের ধ্বংস ৭০ খ্রিস্টাব্দ` | Uses **`তীতের`** (NT disciple Titus, Paul's companion) instead of Roman general/emperor **`টাইটাসের`** (verified on `jw.org/bn`) |
| 226 | `Job` | Job | `চাকরি` | `ইয়োব` | **Homonym blunder**: translated as "employment / job" instead of biblical **`ইয়োব`** (cf. L361 `ইয়োব ৪২:৭`) |
| 244 | `Lot` | Lot | `অনেক` | `লোট` | **Homonym blunder**: translated as "many / a lot" instead of biblical **`লোট`** (cf. L102–103 `লোটের`) |
| 448 | `daniel2_4` | Cyrus decrees return | `সাইরাস প্রত্যাবর্তনের আদেশ দেন` | `কুরুশ যিরূশালেমে ইহুদিদের` *(paired with L449)* | English SVO line split produces awkward Bengali word order when stacked above L449 |
| 449 | `daniel2_5` | of Jews to Jerusalem | `জেরুজালেমে ইহুদিদের` | `ফিরে যাওয়ার আদেশ দেন` *(paired with L448)* | Completes SOV clause cleanly across the two stacked Daniel 2 lines |
| 452 | `daniel2_8` | Rules over Israel | `ইসরায়েলের উপর শাসন` | `ইস্রায়েলের উপর শাসন করে` *(or `করেন`)* | Noun phrase missing finite verb; inconsistent with parallel L446/L447/L451/L453 (`... করে`) |
| 507 | `ming-dynasty_c` | Ming dynasty in imperial China | `সাম্রাজ্যবাদী চীনে মিং রাজবংশ` | `সাম্রাজ্যিক চীনে মিং রাজবংশ` *(or `চীনা সাম্রাজ্যের মিং রাজবংশ`)* | **`সাম্রাজ্যবাদী`** means "imperialist" (modern political term) instead of "imperial" |
| 509 | `southern-song_c` | Southern Song | `দক্ষিণী গান` | `দক্ষিণ সং` | **Homonym blunder**: `Song` translated as **`গান`** ("music/song") instead of **`সং`** |
| 510 | `northern-song_c` | Northern Song | `উত্তরের গান` | `উত্তর সং` | **Homonym blunder**: `Song` translated as **`গান`** ("music/song") instead of **`সং`** |
| 537 | `revival_le_dynasty_c` | Trịnh lords and Nguyễn lords | `ত্রেন প্রভু এবং নগুয়েন প্রভু` | `ত্রিন ও নুয়েন শাসকবর্গ` *(or `ত্রিন এবং গুয়েন লর্ড`, cf. L167 `গুয়েন`)* | Literal **`প্রভু`** ("Lord/God") for Vietnamese feudal lords + inconsistent `নগুয়েন` vs. L167 `গুয়েন` |
| 539 | `vandals_c` | Vandals | `ভাঙচুরকারীরা` | `ভ্যান্ডাল` *(or `ভ্যান্ডালরা`)* | **Homonym blunder**: translated as modern "vandals/hooligans" instead of the Germanic tribe (cf. L172 `ভ্যান্ডাল`) |

---

## 3. Untranslated English/Latin, Footnotes (`*_fn`), & Anglicized Biblical Names

### A. Untranslated English/Latin & Mixed Abbreviations (6 rows)

| Line | Key | English | Current `text` | Proposed Fix | Issue |
|---:|---|---|---|---|---|
| 64 | `septuagint` | Septuagint LXX translated | `সেপ্টুয়াজিন্ট (LXX) অনূদিত` | Keep `(LXX)` *(or `সেপ্টুয়াজিন্ট (এলএক্সএক্স) অনূদিত`)* | Latin script `LXX` |
| 68 | `new_world_translation1` | “New World Translation of the Holy Scriptures” released in Manchester, England on June 18, 1960... | `১৮ জুন ১৯৬০ সালে ইংল্যান্ডের ম্যানচেস্টারে প্রকাশিত “পবিত্র শাস্ত্রের নতুন জগৎ অনুবাদ” (New World Translation), যা...` | `১৮ জুন ১৯৬০ সালে ইংল্যান্ডের ম্যানচেস্টারে প্রকাশিত “পবিত্র বাইবেল—নতুন জগৎ অনুবাদ”, যা...` | Redundant English `(New World Translation)`; `jw.org/bn` uses **`পবিত্র বাইবেল—নতুন জগৎ অনুবাদ`** |
| 95 | `king_north5` | Russia since 2017 (w20 May) | `২০১৭ সাল থেকে রাশিয়া (w20 মে)` | Keep `(w20 মে)` or `২০১৭ সাল থেকে রাশিয়া (প্রহরীদুর্গ ২০ মে)` *(see BN-4)* | Latin Watchtower shorthand `w20` |
| 135 | `peace_security` | “Peace and security!” (1 Thessalonians 5:3, this is one possibility, QfR 26/2, 25/11) | `“শান্তি ও নিরাপত্তা!” (১ থিষলনীকীয় ৫:৩, এটি একটি সম্ভাবনা, QfR 26/2, 25/11)` | `“শান্তি ও নিরাপত্তা!” (১ থিষলনীকীয় ৫:৩, এটি একটি সম্ভাবনা, QfR ২৬/২, ২৫/১১)` *(or `পাঠকদের থেকে প্রশ্ন`; see BN-4)* | Untranslated `QfR` + ASCII digits `26/2, 25/11` |
| 149 | `Dionysius_Exiguus` | Dionysius Exiguus, inventor of Anno Domini | `ডায়োনিসিয়াস এক্সিগুয়াস, অ্যানো ডোমিনি (AD)-র উদ্ভাবক` | `ডায়োনিসিয়াস এক্সিগুয়াস, অ্যানো ডোমিনি-র উদ্ভাবক` *(or keep `(AD)`)* | Explanatory Latin `(AD)` not in English source |
| 502 | `covid19` | Covid-19 | `COVID-19` | `কোভিড-১৯` *(or keep `COVID-19`; see BN-2)* | All-Latin acronym |

### B. Footnotes Cluster (L349–L369; 8 additional rows beyond L358)

| Line | Key | Current `text` | Proposed Fix | Issues |
|---:|---|---|---|---|
| 351 | `Aram_fn` | `৩) অরামীয়: হোশেয় ১২:১২` | `৩) অরামীয়রা: হোশেয় ১২:১২` | Singular `অরামীয়` (all parallel footnotes use plural `-রা`) |
| 352 | `Elam_fn` | `৪) ইলামীয়রা: এজরা ৪:৯` | `৪) এলামীয়রা: ইষ্রা ৪:৯` *(or `ইলামীয়রা: ইষ্রা ৪:৯`)* | Non-NWT book name `এজরা` (`jw.org/bn` NWT: **`ইষ্রা`**) |
| 355 | `Cush_fn` | `7) ইথিওপিয়ান [কুশিট]: 2 কিংস 19:9` | `৭) ইথিওপীয় [কূশীয়]: ২ রাজাবলি ১৯:৯` | ASCII digits (`7`, `2`, `19:9`), English **`2 কিংস`**, and English demonym **`ইথিওপিয়ান [কুশিট]`** |
| 357 | `Moab_fn` | `৯) মোয়াবীয়েরা: দ্বিতীয় বিবরণ ২৩:৩, ৪` | `৯) মোয়াবীয়রা: দ্বিতীয় বিবরণ ২৩:৩, ৪` | Nonstandard plural **`মোয়াবীয়েরা`** → **`মোয়াবীয়রা`** |
| 361 | `Teman_fn` | `১৩) তেমীয়রা: ইয়োব ৪২:৭` | `১৩) তেমানীয়রা: ইয়োব ৪২:৭` *(or NWT `তৈমনীয়রা`)* | Truncated gentilic **`তেমীয়রা`** (dropped `ন`) |
| 362 | `Sidon_fn` | `১৪) সিদোনীয়: সখরিয় ৯:২` | `১৪) সিদোনীয়রা: সখরিয় ৯:২` *(or `সীদোনীয়রা`)* | Singular `সিদোনীয়` |
| 366 | `Lud_fn` | `১৭) লিদীয়: ১ বংশাবলি ১:১৭` | `১৭) লূদীয়রা: ১ বংশাবলি ১:১৭` *(or `লিদীয়রা`)* | Singular `লিদীয়`; biblical `Ludim` vs. Lydia |
| 368 | `Amorite_fn` | `১৯) অমোরীয়রা: বিচারকগণ ৬:১০` | `১৯) ইমোরীয়রা: বিচারকর্ত্তৃগণের বিবরণ ৬:১০` *(or short `বিচারকগণ`)* | `jw.org/bn` NWT uses **`ইমোরীয়`** & **`বিচারকর্ত্তৃগণের বিবরণ`** |

*(Note: L353 `অসূরীয়রা` and L359 `মিদিয়ানীয়রা` / L369 `হিবীয়রা` also have minor NWT variants `অশূরীয়রা` / `মিদিয়নীয়রা` / `হিব্বীয়রা`.)*

### C. Anglicized Biblical Proper Names & Gentilics vs. JW Bengali NWT (79 additional rows across L181–L445)

The file currently contradicts itself between prose/footnotes (which use verified `jw.org/bn` NWT names like `মোশি`, `যোষেফ`, `যাকোব`, `যিহোশূয়`, `দানিয়েল`, `যিহিষ্কেল`, `সখরিয়`, `যিবূসীয়রা`) and standalone genealogy/judge/king/prophet boxes (which use direct English transliterations):

- **Patriarchs & Genesis (L181–204, L237–269, L315–332, L365–371)**:
  - `Adam` (L181: `অ্যাডাম` → **`আদম`**), `Jared` (L186: `জ্যারেড` → **`যেরদ`**), `Enoch` (L187: `ইনোক` → **`হনোক`**), `Lamech` (L189: `লেমেক` → **`লেমক`**), `Noah` (L190: `নোয়া` → **`নোহ`**), `Arpachshad` (L192: `আরপাচশাদ` → **`অর্পক্‌ষদ`**), `Reu` (L196: `রিউ` → **`রিয়ূ`**)
  - `Abraham` (L200: `আব্রাহাম` → **`অব্রাহাম`**), `Isaac` (L201: `আইজ্যাক` → **`ইসহাক`**), `Jacob` (L202: `জ্যাকব` → **`যাকোব`**; L237 `জ্যাকব/` → **`যাকোব/`**), `Joseph` (L203: `জোসেফ` → **`যোষেফ`**), `Moses` (L204, L227: `মোজেস` → **`মোশি`**)
  - `Rebekah` (L247: `রেবেকা` → **`রিবিকা`**), `Leah` (L249: `লিয়া` → **`লেয়া`**), `Rachel` (L250: `র‍্যাচেল` → **`রাহেল`**), `Reuben` (L253: `রুবেন` → **`রূবেণ`**), `Levi` (L255: `লেভি` → **`লেবি`**), `Issachar` (L257: `ইসসাখার` → **`ইষাখর`**), `Zebulun` (L258: `জেবুলুন` → **`সবূলূন`**), `Dinah` (L259: `দিনাহ` → **`দীণা`**), `Esau` (L260: `এসাও/` → **`এষৌ/`**), `Ishmael` (L262: `ইসমাইল` → **`ইশ্মায়েল`**), `Ephraim` (L264: `এবং ইফ্রাইম)` → **`এবং ইফ্রয়িম)`**), `Benjamin` (L265: `বেঞ্জামিন` → **`বিন্যামীন`**), `Dan` (L266: `ড্যান` → **`দান`**), `Gad` (L268: `গ্যাড` → **`গাদ`**), `Asher` (L269: `অ্যাশার` → **`আশের`**)
  - `Ham` (L315: `হ্যাম` → **`হাম`**), `Canaan` (L316: `কানান` → **`কনান`**), `Sidon` (L317: `সিডন` → **`সীদোন`**), `Nimrod` (L329: `নিমরোড` → **`নম্রোদ`** / `নিম্রোদ`), `Japheth` (L332: `জাফেথ` → **`যেফৎ`**), `Judith` (L365: `জুডিথ?` → **`যিহূদীৎ?`**), `Cain` (L370: `কেইন` → **`কয়িন`**), `Abel` (L371: `অ্যাবেল` → **`হাবিল`** / `হেবল`)
- **Raw English `-ite` Canaanite Gentilics (L319–326)**:
  - `Jebusite` (`জেবুসাইট` → **`যিবূসীয়`**), `Amorite` (`অ্যামোরাইট` → **`ইমোরীয়`**), `Girgashite` (`গিরগাশাইট` → **`গির্গাশীয়`**), `Hivite` (`হাইভাইট` → **`হিব্বীয়`**), `Arkite` (`আর্কাইট` → **`অর্কীয়`**), `Sinite` (`সিনাইট` → **`সীনীয়`**), `Arvadite` (`আরভাদাইট` → **`অর্বাদীয়`**), `Zemarite` (`জেমারাইট` → **`সমারীয়`**) — contrast L327 `হামাথীয়` and L364 `যিবূসীয়রা` which properly use Bengali `-ঈয়`!
- **Judges, Kings, Prophets & NT Figures (L208–232, L400–445)**:
  - `Barak` (L208: `বারাক, দেবোরা, যায়েল` → **`বারক, দবোরা, যায়েল`**), `Gideon` (L209: `গিডিয়ন` → **`গিদিয়োন`**), `Tola` (L210: `টোলা` → **`তোলয়`**), `Jair` (L211: `জাইর` → **`যায়ীর`**), `Jephthah` (L212: `জেফথা` → **`যিপ্তহ`**), `Ibzan` (L213: `ইবজান` → **`ইব্‌সণ`**), `Abdon` (L215: `অ্যাবডন` → **`অবদোন`**), `Samson` (L216: `স্যামসন` → **`শিম্‌শোন`**), `Samuel` (L217: `স্যামুয়েল` → **`শমূয়েল`**)
  - `David` (L219: `ডেভিড` → **`দায়ূদ`**), `Solomon` (L220: `সলোমন` → **`শলোমন`**), `Malachi` (L221: `মালাচি` → **`মালাখি`**), `Ruth` (L222: `রুথ` → **`রূৎ`**), `Ezra` (L223: `এজরা` → **`ইষ্রা`**), `Nehemiah` (L224: `নেহেমিয়া` → **`নহিমিয়`**), `Esther` (L225: `এস্থার` → **`ইষ্টের`**), `joshua2` (L228: `জোশুয়া` → **`যিহোশূয়`**), `caleb2` (L229: `ক্যালেব` → **`কালেব`**)
  - Roman emperors: `Augustus` (L230: `অগাস্টাস` → **`অগস্ত`**), `Tiberius` (L231: `টাইবেরিয়াস` → **`তিবিরিয়`**, cf. L86 `তিবিরিয়`), `Claudius` (L232: `ক্লডিয়াস` → **`ক্লৌদিয়`**)
  - Kings & Prophets: `Jehoahaz2` (L400: `জেওহাজ` → **`যিহোয়াহজ`**, cf. L401/L415), `Jotham` (L409: `জোথাম` → **`যোথম`**), `Hezekiah` (L411: `হেজেকিয়াহ` → **`হিষ্কিয়`**, cf. L131 `হিষ্কিয়`), `Manasseh` (L412: `মানাসেহ` → **`মনঃশি`**), `Zedekiah` (L418: `জেদেকিয়াহ` → **`সিদিকিয়`**), `Zechariah` (L419: `জাকারিয়া` → **`সখরিয়`**, cf. L362 `সখরিয়`), `Shallum` (L420: `শ্যালাম` → **`শল্লুম`**), `Hoshea` (L424: `হোশেয়া` → **`হোশেয়`**), `Micah` (L427: `মাইকা` → **`মীখা`**), `Daniel` (L432: `ড্যানিয়েল` → **`দানিয়েল`**, cf. L24/L29/L435–439), `Ezekiel` (L433: `ইজেকিয়েল` → **`যিহিষ্কেল`**, cf. L45/L136/L353), `Obadiah` (L434: `ওবাদিয়া` → **`ওবদিয়`**), `daniel2_1` (L445: `রাজা নেবুচাদনেজার` → **`রাজা নবূখদ্‌নিৎসর`**)

---

## 4. Era Markers, ASCII Numerals (`checked=True`) & JW NWT Consistency

### A. Era Markers (`খ্রিস্টপূর্ব` / `খ্রিস্টাব্দ` vs. `খ্রিষ্টপূর্ব` / `খ্রিষ্টাব্দ`)
Currently the file mixes **five** era forms across **78** rows:
- **`খ্রিষ্টপূর্ব`** (retroflex `ষ্ট`): **35 rows** (L5, L42–47, L75–76, L78, L80–81, L83, L85, L88, L105–107, L109–111, L113–116, L120–123, L129–130, L158–159, L161–162)
- **`খ্রিস্টপূর্ব`** (alveolar `স্ট`): **1 row** (L4)
- **`খ্রিস্টপূর্বাব্দ`** (long form, alveolar `স্ট`): **13 rows** (L13–14, L20–21, L26–27, L457–461, L466–467)
- **`খ্রিষ্টাব্দ`** (retroflex `ষ্ট`): **20 rows** (L6, L35–41, L48–49, L51, L59, L73–74, L108, L112, L123–125, L148)
- **`খ্রিস্টাব্দ`** (alveolar `স্ট`): **9 rows** (L15, L25, L29, L57, L462–463, L468–470)

Verified on `jw.org/bn` (*পবিত্র বাইবেল—নতুন জগৎ অনুবাদ*), JW Bengali publications consistently use alveolar **`খ্রিস্টপূর্ব`** / **`খ্রিস্টাব্দ`** (matching modern Bangla Academy spelling; occasionally `খ্রি.পূ.` or `সা.কা.পূ.` / `সা.কা.`). Standardizing all 78 era occurrences to **`খ্রিস্টপূর্ব`** / **`খ্রিস্টাব্দ`** eliminates both the `ষ্ট`/`স্ট` orthography split and the `খ্রিস্টপূর্ব`/`খ্রিস্টপূর্বাব্দ` length inconsistency (see **BN-1**).

### B. ASCII Numerals in `checked=True` Empire Ranges (L471–L496)
All **26 `checked=True` rows** (L471 `804 – 1431` through L496 `1868 – 1912`) use ASCII digits `0–9`, whereas the rest of the Bengali dictionary uses Bengali digits `০–৯` (e.g., L30–32 `১৯১৪–১৯১৮`, L126 `৬১৮–৬৯০, ৭০৫–৯০৭`, L145 `১২০৬ – ১২৯৪`, L172 `৪৩৫ – ৫৩৪`). Converting L471–L496 to `৮০৪ – ১৪৩১` ... `১৮৬৮ – ১৯১২` (and L502 `কোভিড-১৯`) would make the entire PDF numeral system uniform (see **BN-2**).

### C. Remaining JW Bengali NWT Consistency (9 rows)
- **L59 `cornelius`**: `কর্নীলিয় বাপ্তাইজ হন` → **`কর্নীলিয় বাপ্তিস্ম নেন`** (matches L15 `বাপ্তিস্ম` and `jw.org/bn` terminology instead of English verb stem `বাপ্তাইজ`)
- **L440 `Babylon_c`** (`ব্যাবিলন`) & **L447 `daniel2_3`** (`ব্যাবিলন জয় করে`) → **`বাবিল`** / **`বাবিল জয় করে`** (matches L45, L134)
- **L444 `Angloamerica_c`** (`অ্যাংলো-আমেরিকা`) & **L455 `daniel2_11`** (`অ্যাংলো-আমেরিকান বিশ্ব শক্তি`) → **`ইঙ্গ-মার্কিন`** / **`ইঙ্গ-মার্কিন বিশ্বশক্তি`** (matches L90, L132)
- **L446 `daniel2_2`** & **L453 `daniel2_9`**: `জেরুজালেম ধ্বংস করে` → **`যিরূশালেম ধ্বংস করে`** (matches L36, L45–48)
- **L450 `daniel2_6`**: `আলেকজান্ডার দ্য গ্রেট` → **`মহামতি আলেকজান্ডার`** (matches L84)
- *(Also note L20 `ইসরায়েল` / L238 `ইসরায়েল` vs. L43 `ইস্রায়েল` and L44 `অশূর` / L45 `যিরূশালেম`.)*

---

## 5. Grammar, Spelling, Typography & Unicode Verification

| Line | Key | Current `text` | Proposed Fix | Issue |
|---:|---|---|---|---|
| 42 | `event_exodus` | `নিশান ১৪, ১৫১৩ খ্রিষ্টপূর্বে মিশর থেকে প্রস্থান (যাত্রাপুস্তক)` | `১৪ নিসান, ১৫১৩ খ্রিস্টপূর্বে মিশর থেকে প্রস্থান` | `নিশান` → **`নিসান`** (match L14/L25); `(যাত্রাপুস্তক)` not in English source |
| 98 | `suryavarman2` | `রাজা দ্বিতীয় সূর্যবর্মণ আংকর বাট নির্মাণ করেন ১১১৩–১১৫০` | `রাজা দ্বিতীয় সূর্যবর্মণ আংকর ভাট নির্মাণ করেন ১১১৩–১১৫০` | Typo **`আংকর বাট`** → **`আংকর ভাট`** (or `অ্যাংকর ওয়াট`) |
| 100 | `babel` | `বাবিল দুর্গ/স্তূপ নির্মিত` | `বাবিলের মিনার নির্মিত` *(or `বাবিলের উচ্চদুর্গ নির্মিত`)* | Slash alternative `দুর্গ/স্তূপ` (`jw.org/bn` uses `বাবিলের মিনার` / `উচ্চদুর্গ`) |
| 403 | `Jeroboam2` | `জেরোবোয়াম ২` | `দ্বিতীয় জেরোবোয়াম` *(or NWT `দ্বিতীয় যারবিয়াম`)* | English `Jeroboam II`; match ordinal style (`দ্বিতীয়`/`প্রথম` in L85–88, L98) |
| 442 | `Greece_c` | `গ্রীস` | `গ্রিস` | Older `ী` spelling → standard modern Bengali / `jw.org/bn` **`গ্রিস`** |
| 457–461 | `607BCE`..`63BCE` | `৬০৭ খ্রিস্টপূর্বাব্দ।` .. `৬৩ খ্রিস্টপূর্বাব্দ।` | `৬০৭ খ্রিস্টপূর্ব` .. `৬৩ খ্রিস্টপূর্ব` | Trailing Bengali dari **`।`** on standalone date labels |
| 462 | `70CE` | `৭০ খ্রিস্টাব্দে` | `৭০ খ্রিস্টাব্দ` | Stray locative suffix **`-এ`** (`in 70 C.E.`) on standalone date label |
| 516–517 | `western-zhou_c` / `eastern-zhou_c` | `পশ্চিম ঝো` / `পূর্ব ঝো` | `পশ্চিম চৌ` / `পূর্ব চৌ` | Harmonize `Zhou` romanization with L127 (`উ চৌ`) and L159 (`পশ্চিম চৌ`) |
| 522–523 | `northern-dynasties_c` / `southern-dynasties_c` | `উত্তরের রাজবংশগুলি` / `দক্ষিণের রাজবংশগুলি` | `উত্তর রাজবংশসমূহ` / `দক্ষিণ রাজবংশসমূহ` | Formal historical plural `-সমূহ` instead of colloquial `-গুলি` |

### Structural & Unicode Scan Summary
- **File integrity**: 573 lines (header + 572 data rows: 539 active, 33 `deprecated`), 15 columns on every row, LF line endings.
- **Unicode hygiene**: `0` ZWSP (`\u200b`), `0` BOM (`\ufeff`), `0` NFD decomposed characters, `0` consecutive duplicated tokens, `0` `:\s+\d` stray colon spaces.
- **Script-essential ZWJ preserved**: L250 `র‍্যাচেল` contains `\u200d` (`র` + ZWJ + `্` + `য` = standard Bengali *ya-phala* conjunct; preserve if kept as `র‍্যাচেল`, though NWT uses `রাহেল`).
- **Intentional SOV layout preserved**: L50 `became_king = ' '` + L19 `age_kings = 'বছর বয়সে রাজা হন'` renders `",  <age> বছর বয়সে রাজা হন"` in [python/6000.py](../python/6000.py#L516); keep untouched.

---

## Questions Before Applying Changes

1. **BN-1 (Era markers)**: Should we standardize all 78 era occurrences (`খ্রিষ্টপূর্ব`, `খ্রিস্টপূর্ব`, `খ্রিস্টপূর্বাব্দ`, `খ্রিষ্টাব্দ`, `খ্রিস্টাব্দ`) to **`খ্রিস্টপূর্ব`** / **`খ্রিস্টাব্দ`** (verified on `jw.org/bn` and matching modern Bangla Academy spelling, while removing trailing `।` on L457–461 and `-এ` on L462), or retain `খ্রিষ্টপূর্ব` / `খ্রিষ্টাব্দ` (L5–6)?
2. **BN-2 (Bengali vs. ASCII numerals in `checked=True` rows)**: Should we convert the **26 `checked=True` empire date-range rows** (L471–L496, currently ASCII `804 – 1431`, etc.) and `COVID-19` (L502) to Bengali digits (`৮০৪ – ১৪৩১`, `কোভিড-১৯`) to match the rest of the Bengali dictionary, or leave L471–L496 in ASCII `0–9`?
3. **BN-3 (JW Bengali NWT proper names & footnotes)**: Should we replace all ~81 Anglicized biblical names and `-ite` gentilics in L181–L445 (e.g., `মোজেস`→`মোশি`, `জোসেফ`→`যোষেফ`, `জ্যাকব`→`যাকোব`, `আইজ্যাক`→`ইসহাক`, `ডেভিড`→`দায়ূদ`, `সলোমন`→`শলোমন`, `হ্যাম`→`হাম`, `জেবুসাইট`→`যিবূসীয়`, `ড্যানিয়েল`→`দানিয়েল`, `ইজেকিয়েল`→`যিহিষ্কেল`) plus L352 (`এজরা`→`ইষ্রা`) and L368 (`বিচারকগণ`→`বিচারকর্ত্তৃগণের বিবরণ` or keep compact `বিচারকগণ`) with verified `jw.org/bn` *পবিত্র বাইবেল—নতুন জগৎ অনুবাদ* spellings?
4. **BN-4 (JW citation codes & NWT title gloss)**: On L95 (`(w20 মে)`) and L135 (`QfR 26/2, 25/11`), keep the compact international codes with Bengali digits (`(w20 মে)`, `QfR ২৬/২, ২৫/১১`) or localize to Bengali (`(প্রহরীদুর্গ ২০ মে)`, `পাঠকদের থেকে প্রশ্ন ২৬/২, ২৫/১১`)? Also confirm removing redundant `(New World Translation)` and updating to `পবিত্র বাইবেল—নতুন জগৎ অনুবাদ` on L68.
