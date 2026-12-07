# Audit & Proposed Fixes for `db/dictionary_tr.csv` (Branch `6.12`)

## Applied Status (2026-12-07, branch 6.12)

- **Applied to:** `db/dictionary_tr.csv` (column 1 `text` on active rows only; header, 33 `deprecated` rows, and all columns `c != 1` preserved unchanged).
- **Updated rows:** **432** active rows updated in `text` (remaining **107** active rows are already valid as-is: 26 `checked=True` numeric ranges `L471–L496`, 2 pure numeric rows `L2`/`L126`, 2 SOV template rows `L19`/`L50`, and 77 international/biblical proper nouns and scripture references identical in English and Turkish).
- **Confirmed conventions applied:**
  - **TR-1 (Base & Structural Fixes):** Populated `text` using `claude` (`col 12`) as structural base merged with `gemini` (`col 11`) and verified JW Turkish NWT overrides; preserved `L19 age_kings = 'yaşında kral oldu'`, `L50 became_king = ' '`, `L117` Sumerian cuneiform (3/3 parity with `L151` and `L152`), `L208 Barak = 'Barak, Debora, Yael'`, `L11 to = 'ila'`, `L497–L499`/`L504` Turkish localizations, `L506`/`L515` consistent Pinyin (`Qing`/`Shang`), `L533 Gazâlî`, and fixed Cyrillic `о` (`\u043e`) homoglyph at `L288` (`Tsefo`).
  - **TR-2 (Era Markers):** Standardized all era markers (`L5–L6` and ~80 dated rows) to dotless JW Turkish / TDK **`MÖ` / `MS`** placed before the year, and removed spurious `MS` markers not present in English (`L166`, `L171`).
  - **TR-3 (Circa & Verse Markers):** Localized all 29 circa markers to compact **`yak.`**, verse markers on `L86`, `L88`, `L92` to **`(ay. ...)`**, and `L95` `(w20 May)` to **`(w20 Mayıs)`**.
  - **TR-4 (JW Turkish NWT Overrides):** Applied all `jw.org/tr` (*Kutsal Kitap – Yeni Dünya Çevirisi*) book, term, and proper-name overrides (`Başlangıç`, `Sayılar`, `Kanunun Tekrarı`, `İşaya`, `Kutsal Kitap` replacing `İncil`, `7 vakit`, `hazır bulunuşu`, `bu ortamın sonu`, `Barış ve güvenlik`, `Okuyucuların Soruları`, `Magog diyarından Gog`, `Mukaddes Kitap Tetkikçileri`, `Vaizlik Turu`, `Armagedon`, `eziyet`, `Lakiş`, `Şit`, `Reu`, `Terah`, `Kaleb`, `Rebeka`, `Manasse`, `Tsidon`/`Sayda`/`Saydalılar`, `Filistiler`, `Arvadlılar`, `Tsemariler`, `Hamatiler`, `Ludlular`, `İsmailoğulları`, `Gibeon`, `Nimrod`, `Mitsraim`, `Amatsya`, `İlya`, `Tsedekiya`, `Obadya`, `Koreş`, `Yunan`, `Kara Ölüm`).
- **Verification:** Passed (573 lines, 15 columns per row, LF `\n` line endings, 0 ZWSP `\u200b`, 0 Cyrillic homoglyphs, 3/3 cuneiform parity, 0 unintended blank active rows).

## Summary of Findings

Out of **539 active translatable rows** in [dictionary_tr.csv](../dictionary_tr.csv) (572 data rows total; 33 `deprecated`), only **26 rows** (`L471–L496`, all pure numeric `timespan` ranges) are marked `checked=True`. Across the remaining 513 unchecked active rows, **only 1 row (`L19 age_kings`: `yaşında kral oldu`) actually contains Turkish text** (paired with intentional blank `L50 became_king: ' '` for SOV word order), **2 rows (`L2` `6.12`, `L126` `618-690, 705-907`) are pure numeric**, **62 rows are international/biblical proper nouns or scripture refs identical in English and Turkish**, and **447 active rows in `text` remain raw or stale English** (509 total non-numeric non-SOV rows minus the 62 identical proper-noun/scripture rows).

Because `text` is 94.4% untranslated (`509 / 539`), this audit also evaluates all candidate machine/LLM translation columns (`google` 168 rows, `chatgpt` 169 rows, `gemini` 511 rows, `claude` 511 rows; `deepl` 0 rows):
- **Recommended base column:** **`claude` (`col 12`)**, merged with targeted **`gemini` (`col 11`)** and **verified JW Turkish NWT (`jw.org/tr`) overrides**.
- **Why `claude` beats `gemini` as the structural base:** `claude` preserves the Sumerian cuneiform in `L117 gilgamesh` (which `gemini` dropped), preserves layout punctuation (`/`, `(`, `)`, `,` on `L237`, `L260`, `L263–264`, `L270–271`, `L277` which `gemini` stripped), uses consistent prefix era markers (`M.Ö.` / `M.S.` vs. `gemini`'s mixed `MÖ`/`M.Ö.`/`MS`/`M.S.` and prefix/suffix flips plus verbose `MÖ (Milattan Önce)` on `L5–L6`), translates `(v5)` and `QfR` (which `gemini` left as raw English), and matches `jw.org/tr` on key Genesis/Kings/Daniel 2 forms (`Hâkimler`, `Yared`, `Yeroboam`, `Tsefanya`, `Nebukadnetsar`, `Ptolemaios`, `Kuş`, `Zebulun`, `Şimeon`, `Laban`, `Yebusiler`/`Amoriler`/`Girgaşiler`/`Hiviler`/`Arkiler`/`Siniler`).
- **Required overrides on top of `claude`:** Fix the Cyrillic homoglyph in `L288` (`Zefо`), restore `gemini`'s SOV split on `L19`/`L50` (`age_kings`/`became_king`), fix `L11 to` (`ila`), override `claude`'s non-JW theological terms (`İncil` → `Kutsal Kitap`, `Yecüc ve Mecüc` → `Magog diyarından Gog`, `7 dönem` → `7 vakit`, `Esenlik ve güvenlik` → `Barış ve güvenlik`, `Armageddon` → `Armagedon`, `Misyonerlik Yolculuğu` → `Vaizlik Turu`, `Kutsal Kitap Öğrencileri` → `Mukaddes Kitap Tetkikçileri`, `Mesih'in varlığı, düzenlerin sonu` → `Mesih'in hazır bulunuşu, bu ortamın sonu`), standardize Bible books (`Başlangıç`, `Sayılar`, `Kanunun Tekrarı`, `İşaya`) and ~25 biblical names verified against *Kutsal Kitap – Yeni Dünya Çevirisi* on `jw.org/tr`, translate untranslated `L497–L499`/`L504`, and standardize `MÖ`/`MS` (dotless TDK/JW standard) and compact circa/verse abbreviations.

| Issue Category | Flagged Active Rows | Summary / Examples |
|---|---:|---|
| **1. Critical factual, copy-paste, dropped-content & cuneiform bugs** | 15 | `text` has 53 stale pre-sync English strings (`400 year infliction`, `Schammah`, `Jeoahaz`, `Schallum`, `Habakuk`); `claude` `L19`/`L50` reverses SOV `became_king`/`age_kings` rendering and `L288` embeds Cyrillic `о` (`\u043e`); `gemini` drops cuneiform (`L117`), drops `/`, `(`, `)`, `,` (`L237`, `L260`, `L263–264`, `L270–271`, `L277`), shifts words across `L448–L449`, and duplicates `Kenan` (`L184`/`L316`) & `Yakup` (`L202`/`L237`) |
| **2. Severe Google Translate & LLM theological blunders** | 21 | `google` traps: active-voice `vaftiz etti` (`L15`, `L59`), `7 kez` (`L29`), `Lakiş harfleri` (`L114`), `20 Mayıs` for `(w20 May)` (`L95`), `400 yıllık ceza` (`L83`, `L101`); `claude` traps: `Yecüc ve Mecüc` (`L136`), `7 dönem` (`L29`), `İncil` for whole Bible (`L51–56`, `L68`, `L534`), `ile` for `to` (`L11`), `düzenlerin sonu` (`L96`), `Esenlik ve güvenlik` (`L135`), `Veba salgını` (`L176`), `Yunanistan` (`L442`); `gemini` traps: `Kayseri` for Caesarea (`L39`), `Batlamyus` (`L88`) |
| **3. Untranslated English, footnotes (`*_fn`) & proper names** | 447 *(text)* / ~65 *(base)* | **447** active rows in `text` are untranslated/stale English (`509` total non-numeric/non-SOV minus `62` identical international/biblical proper nouns); `claude` leaves `Julius`, `Caligula`, `Nero` (`L497–L499`) and `Oxyrhynchus` (`L504`) untranslated; footnotes `L349–L369` & genealogies need JW NWT book/name overrides |
| **4. Era, circa, verse markers & JW Turkish NWT consistency** | ~125 | `M.Ö.`/`M.S.` (`claude`) vs. `MÖ`/`MS` (`jw.org/tr` & TDK) vs. mixed (`gemini`); `yaklaşık` vs. compact `yak.`; `(5. ayet)` (`claude`) vs. raw `(v5)` (`gemini`) vs. `(ay. 5)`; `Başlangıç` / `Sayılar` / `Kanunun Tekrarı` / `İşaya` & ~25 NWT proper-name fixes |
| **5. Grammar, capitalization, typography & script cleanup** | ~18 | `claude` `L288` Cyrillic `о` (`\u043e`), `google` `L106` ZWSP (`\u200b`), `L507` `Çin'inde`, `L506`/`L515` Pinyin consistency (`Çing`/`Şang` vs. `Qing`/`Shang`), `L528`/`L538` lowercase `imparatorluğu` in `gemini`, `L533` `el-Gazâlî` |

*(Total active rows flagged in `text` for translation/update: **447**; total active rows already valid as-is: **92**, comprising 28 pure numeric/date/version rows, 2 SOV template rows `L19`/`L50`, and 62 proper-noun/scripture rows identical in English and Turkish.)*

---

## 1. Critical Factual, Copy-Paste, Dropped-Content & Cuneiform Bugs

### A. SOV Layout & Structural Defects in Candidate Base Columns
| Line | Key | English | Problem in `claude` / `gemini` | Recommended Target (`text`) | Issue |
|---:|---|---|---|---|---|
| 19 | `age_kings` | `' '` | `claude`: `''` (blank); `gemini`: `'yaşında kral oldu'` | `yaşında kral oldu` *(keep existing `text`!)* | `python/6000.py` L516 formats `", " + became_king + f" {age} " + age_kings`; using `claude` prints `", yaşında kral oldu 25"` (backwards!) |
| 50 | `became_king` | `becomes king at age` | `claude`: `'yaşında kral oldu'`; `gemini`: `' '` | `' '` *(keep existing `text`!)* | Intentional blank SOV slot paired with `L19` |
| 117 | `gilgamesh` | `Gilgamesh and Aga 𒇽𒆥𒄄𒀀𒀝𒂵` | `gemini`: `Gılgamış ve Agga` (**dropped cuneiform!**) | `Gılgamış ve Aga 𒇽𒆥𒄄𒀀𒀝𒂵` *(from `claude`)* | `gemini` stripped all 6 Sumerian cuneiform signs |
| 237 | `Jacob2` | `Jacob/` | `gemini`: `Yakup` (dropped `/`; collides with `L202`) | `Yakup/` *(from `claude`)* | Dropped slash separator for `Jacob/Israel` |
| 260 | `Esau` | `Esau/` | `gemini`: `Esav` (dropped `/`) | `Esav/` *(from `claude`)* | Dropped slash separator for `Esau/Edom` |
| 263 | `Manasseh2` | `(Manasseh` | `gemini`: `Manaşşe` (dropped `(`; collides with `L412`) | `(Manasse` *(fix `claude`'s `(Manaşe` to NWT `Manasse`)* | Dropped opening parenthesis |
| 264 | `Ephraim` | `and Ephraim)` | `gemini`: `ve Efrayim` (dropped `)`) | `ve Efrayim)` *(from `claude`)* | Dropped closing parenthesis |
| 270 | `Milcah1` | `Uz, Buz, Kemuel,` | `gemini`: `Uz, Buz, Kemuel` (dropped trailing `,`) | `Uz, Buz, Kemuel,` *(from `claude`)* | Dropped trailing comma in multi-line list |
| 271 | `Milcah2` | `Chesed, Hazo,` | `gemini`: `Kesed, Hazo` (dropped trailing `,`) | `Kesed, Hazo,` *(from `claude`)* | Dropped trailing comma in multi-line list |
| 277 | `Mahalath` | `Mahalath/` | `gemini`: `Mahalat` (dropped `/`) | `Mahalat/` *(from `claude`)* | Dropped slash separator |
| 288 | `Zepho` | `Zepho` | `claude`: `Zefо` (**Cyrillic `\u043e`!**); `gemini`: `Sefo` | `Tsefo` *(or `Sefo` — see NWT note)* | Cross-script Cyrillic homoglyph `о` (`U+043E`) in `claude` |
| 448 | `daniel2_4` | `Cyrus decrees return` | `gemini`: `Koreş'in fermanıyla Yahudiler`; `claude`: `Kiros, dönüşe izin verdi` | `Koreş, dönüş fermanı çıkarır:` *(or `Koreş, Yahudilerin Yeruşalim'e` / `dönmesi için ferman çıkarır`)* | `gemini` shifted `Yahudiler` from `L449` into `L448`; `claude` uses secular `Kiros` instead of NWT `Koreş` |
| 449 | `daniel2_5` | `of Jews to Jerusalem` | `gemini`: `Yeruşalim'e geri döner`; `claude`: `Yahudilerin Yeruşalim'e dönmesi için` | `Yahudilerin Yeruşalim'e dönmesi` *(paired with `L448`)* | Word-order pairing with `L448` in Daniel 2 chart (`B9`) |

### B. Duplicate Values Across Distinct English Keys & Stale Pre-Sync `text`
- **Duplicate values in `gemini`:** `Kenan` (`L184 Kenan (Cainan)` vs. `L316 Canaan`), `Yakup` (`L202` vs. `L237`), `Manaşşe` (`L263` vs. `L412`), `Hoşea` (`L424 Hoshea` vs. `L425 Hosea`), `Yeruşalim'i yıkar` (`L446` vs. `L453`). Note: in Turkish NWT, both `Hoshea` (king) and `Hosea` (prophet) are legitimately `Hoşea`, and `L446` (`destroys Jerusalem`) / `L453` (`Destroys Jerusalem`) differ only by English capitalization — the `Kenan` / `Yakup` / `Manaşşe` collisions in `gemini` are fixed by using `claude`'s `Kenan (Kaynan)`, `Yakup/`, and `(Manasse`.
- **Stale pre-sync English in `text` (53 rows):** Before populating Turkish, note that `text` still preserves old uncorrected English typos from before the reference sync: `L83`/`L101` `400 year infliction`, `L282` `Schammah`, `L400` `Jeoahaz`, `L401` `Jeoahaz and Jehoash`, `L420` `Schallum`, `L431` `Habakuk`, `L349` `Psalms`, `L355` `Ethiopian [Cushite]`, plus `BC`/`BCE`/`CE`/`AD` on 24 rows (`L4`, `L43`, `L57`, `L73`, `L85`, `L106–L107`, `L109–L111`, `L120–L125`, `L129–L130`, `L159`, `L466`, `L468–L470`). Populating `text` from the audited `claude`+NWT composite eliminates all 53 automatically.

---

## 2. Severe Machine-Translation & Theological Blunders

Every major trap from `README.md` appears in at least one candidate column (`google`, `chatgpt`, `gemini`, or `claude`). Below are the blunders that **must** be overridden when building `text` from `claude` (or avoided from `google`/`gemini`):

| Line | Key | English | Bad Candidate Translation | Recommended Fix (`text`) | Issue |
|---:|---|---|---|---|---|
| 11 | `to` | `to` | `claude`/`google`: `ile` ("with"); `gemini`: `-e kadar` | `ila` *(from `chatgpt`)* | `python/6000.py` L396 inserts `to` between two bare numbers (`4000 {to} 3070 MÖ`); `ile` means "with/and", and `-e kadar` lacks vowel harmony on digits |
| 15 | `69weeks` | `Jesus baptized autumn 29 C.E.` | `google`: `İsa MS 29 sonbaharında vaftiz etti.` | `İsa MÖ/MS` → `İsa MS 29 sonbaharında vaftiz edildi` | `google` uses active voice `vaftiz etti` ("Jesus baptized [someone]")! `claude` has passive `vaftiz edildi` |
| 29 | `7times2` | `7 times – 2520 years to the Messianic Kingdom 1914 C.E. (Daniel 4:23)` | `google`/`chatgpt`: `7 kez` ("7 occurrences"); `claude`: `7 dönem` | `7 vakit – Mesih Krallığı'na kadar 2520 yıl, MS 1914 (Daniel 4:23)` | JW Turkish NWT Daniel 4:23 & `jw.org/tr` use **`7 vakit`** (`gemini` got `7 vakit` right) |
| 35 | `missionary1` | `First Missionary Journey of Paul, c. 47-48 C.E. with Barnabas and John Mark` | `gemini`: `Müjdeleme Yolculuğu`; `claude`: `Misyonerlik Yolculuğu` | `Pavlus'un Barnaba ve Yuhanna Markos ile Birinci Vaizlik Turu, yak. MS 47-48` | Verified on `jw.org/tr`: JW Turkish uses **`vaizlik turu`** (*Pavlus'un vaizlik turları*) |
| 37 | `missionary2` | `Second Missionary Journey c. 49-52 C.E. with Silas (Silvanus)` | `gemini`: `Müjdeleme Yolculuğu`; `claude`: `Misyonerlik Yolculuğu` | `İkinci Vaizlik Turu, yak. MS 49-52, Silas (Silvanus) ile` | Same as `L35` |
| 38 | `missionary3` | `Third Missionary Journey c. 52-56 C.E.` | `gemini`: `Müjdeleme Yolculuğu`; `claude`: `Misyonerlik Yolculuğu` | `Üçüncü Vaizlik Turu, yak. MS 52-56` | Same as `L35` |
| 39 | `caesarea` | `Paul in custody in Caesarea c. 56-58 C.E.` | `gemini`: `Kayseri'de` (modern city in central Turkey!) | `Pavlus yak. MS 56-58'de Sezare'de tutuklu` *(or `Sezariye`)* | `gemini` confused biblical Caesarea Maritima with Turkish Kayseri (`claude` `Sezare` is accurate) |
| 51 | `vulgate` | `Vulgate completed by Jerome (Latin translation of the Bible) c. 405 C.E.` | `claude`: `Yeronimus ... (İncilin Latince çevirisi)` | `Hieronymus tarafından tamamlanan Vulgata (Kutsal Kitabın Latince çevirisi), yak. MS 405` | `İncil` means only the Gospels/NT in Turkish; JW Turkish always uses **`Kutsal Kitap`** for the whole Bible (also affects `L52`, `L54`, `L55`, `L56`, `L68`, `L534`) |
| 59 | `cornelius` | `Cornelius baptized at the end of 70 weeks (Daniel 9:24) in 36 C.E.` | `google`: `Kornelius ... vaftiz etti.` | `Kornelyus 70 haftanın sonunda (Daniel 9:24) MS 36'da vaftiz edildi` | `google` uses active voice `vaftiz etti` ("Cornelius baptized [others]")! `claude` has passive `vaftiz edildi` |
| 66 | `jehovahs_witnesses` | `The Bible Students adopt a new name – Jehovah’s Witnesses (Isaiah 43:10, 12) in Columbus, Ohio, 1931` | `gemini`/`claude`: `Kutsal Kitap Öğrencileri` + `Yeşaya` | `Mukaddes Kitap Tetkikçileri 1931'de Columbus, Ohio'da yeni bir isim benimsedi: Yehova'nın Şahitleri (İşaya 43:10, 12)` | Verified on `jw.org/tr`: official historical name is **`Mukaddes Kitap Tetkikçileri`** and NWT book is **`İşaya`** |
| 67 | `gilead_school` | `Watchtower Bible School of Gilead begins on Monday, February 1, 1943` | `gemini`: `Gilead Gözcü Kulesi Kutsal Kitap Okulu` | `Watchtower Gilead Kutsal Kitap Okulu 1 Şubat 1943 Pazartesi günü başladı` | Verified on `jw.org/tr`: official name retains `Watchtower` (**`Watchtower Gilead Kutsal Kitap Okulu`**) |
| 83 | `affliction` | `400-year affliction (Acts 7:6) – Ishmael 1913 B.C.E.` | `google`: `400 yıllık ceza` ("punishment"); `claude`: `400 yıllık baskı` | `400 yıllık eziyet (Elçilerin İşleri 7:6) – İsmail MÖ 1913` | Verified in NWT `Elçilerin İşleri 7:6` on `jw.org/tr`: **`400 yıl boyunca eziyet`** |
| 88 | `king_south` | `Ptolemy I, II, III, IV (v11, 12), V (v15, 16) to the Battle of Actium 31 B.C.E.` | `gemini`: `Batlamyus I, II, ...` | `I., II., III., IV. Ptolemaios (ay. 11, 12), V. Ptolemaios (ay. 15, 16) MÖ 31'deki Aktium Savaşı'na kadar` | `gemini` used medieval Islamic `Batlamyus`; `jw.org/tr` (*Daniel’in Peygamberliğine Dikkat Edin!*) uses **`Ptolemaios`** (`claude` got this right) |
| 95 | `king_north5` | `Russia since 2017 (w20 May)` | `google`: `2017'den beri Rusya (20 Mayıs)` | `2017'den bu yana Rusya (w20 Mayıs)` | `google` misread `(w20 May)` Watchtower issue as calendar date "May 20"; verified `w20 Mayıs` on `jw.org/tr` |
| 96 | `time_of_end` | `Presence of Christ, Conclusion of the system of things (Matthew 24:3), the last days (2 Timothy 3:1)` | `claude`: `Mesih'in varlığı, düzenlerin sonu`; `google`: `bu ortamın sonu` | `Mesih'in hazır bulunuşu, bu ortamın sonu (Matta 24:3), son günler (2. Timoteos 3:1)` | Verified on `jw.org/tr`: JW Turkish NWT uses **`hazır bulunuşu`** and **`bu ortamın sonu`** |
| 101 | `affliction1` | `400-year affliction` | `google`: `400 yıllık ceza`; `claude`: `400 yıllık baskı` | `400 yıllık eziyet` | Same as `L83` |
| 114 | `lachish_letters` | `Lachish letters c. 590 B.C.E.` | `google`: `Lakiş harfleri` ("alphabet letters"); `claude`: `Laşiş` | `Lakiş mektupları yak. MÖ 590` | `google` misread `letters` as alphabet characters; `gemini`/`chatgpt` `Lakiş mektupları` is correct (Turkish `Lakiş`, not French-style `Laşiş`) |
| 135 | `peace_security` | `“Peace and security!” (1 Thessalonians 5:3, this is one possibility, QfR 26/2, 25/11)` | `gemini`/`claude`: `Esenlik ve güvenlik!` + `gemini`: `QfR` | `“Barış ve güvenlik!” (1. Selanikliler 5:3, bu bir olasılıktır, Okuyucuların Soruları 26/2, 25/11)` | Verified on `jw.org/tr`: NWT 1. Selanikliler 5:3 says **`Barış ve güvenlik`**, and JW column title is **`Okuyucuların Soruları`** |
| 136 | `gog_of_magog` | `Attack of Gog of Magog (Ezekiel 38:1, 2, 9-12, 18-23)` | `claude`: `Yecüc ve Mecüc'ün saldırısı`; `chatgpt`: `Gog'un Magog'dan saldırısı` | `Magog diyarından Gog'un saldırısı (Hezekiel 38:1, 2, 9-12, 18-23)` | `claude` substituted Islamic Quranic names `Yecüc ve Mecüc`; `chatgpt` inverted attacker/place; verified **`Magog diyarından Gog`** on `jw.org/tr` |
| 139 | `armageddon` | `Battle of Armageddon (Revelation 16:14, 16; Isaiah 13:9; 2 Peter 3:12)` | `claude`: `Armageddon` + `Yeşaya` | `Armagedon Savaşı (Vahiy 16:14, 16; İşaya 13:9; 2. Petrus 3:12)` | JW Turkish NWT uses single-`d` **`Armagedon`** and book **`İşaya`** (`L139`, `L141`) |
| 176 | `black_death` | `Black Death 1346-1353` | `claude`: `Veba salgını 1346-1353` (generic) | `Kara Ölüm 1346-1353` *(from `gemini`)* | Historical proper name is **`Kara Ölüm`** |
| 442 | `Greece_c` | `Greece` | `claude`: `Yunanistan` (modern country) | `Yunan` *(from `gemini`)* | Verified Daniel 2 chart on `jw.org/tr`: **`Yunan`** (ancient empire, not modern `Yunanistan`) |

---

## 3. Untranslated English, Footnotes (`*_fn`) & Proper Names

### A. Untranslated English in `text` and Remaining Untranslated Entries in `claude`
- **`text` column:** **447 active rows** (plus 62 identical international/biblical proper-noun or scripture rows) are still raw or stale English.
- **Untranslated proper names in `claude` (`col 12`)** that must be overridden (using `gemini` or standard Turkish):
  - `L497 Julius`: `claude` `Julius` → **`Jül Sezar`** (`gemini`)
  - `L498 Caligula`: `claude` `Caligula` → **`Kaligula`** (`gemini`)
  - `L499 Nero`: `claude` `Nero` → **`Neron`** (`gemini`)
  - `L504 oxyrhynchus`: `claude` `Oxyrhynchus Papirüsleri` → **`Oksirinkus Papirüsleri`** (`gemini`)
  - `L533 Al-Ghazali`: `claude` `el-Gazâlî` → **`Gazâlî`** (`gemini`)
  - `L53 L512` optional Turkish/Latin alignment: `L53` `Desiderius Erasmus`, `L149` `Dionysius Exiguus`, `L512` `Nikolaus Kopernik` (`claude` already localized Kopernik!).
  - `L5–L6 BCE/CE`: `gemini` wrote verbose `MÖ (Milattan Önce)` / `MS (Milattan Sonra)`, which overflows timeline labels; `claude` uses compact `M.Ö.` / `M.S.` (recommend dotless **`MÖ` / `MS`**, see Section 4 and `TR-2`).

### B. Footnotes Cluster (`L349–L369`) — Audited Against `jw.org/tr`
Both `gemini` and `claude` used older/non-NWT Bible book names (`Yaratılış`, `Çölde Sayım`, `Yasa'nın Tekrarı`) and several non-NWT demonyms. Verified against *Kutsal Kitap – Yeni Dünya Çevirisi* (`Başlangıç 10`, `1. Tarihler 1:12`, `Yeşu 9:3, 7`, `Başlangıç 37:27`):

| Line | Key | `claude` | Proposed Fix (JW Turkish NWT) | Issues Fixed |
|---:|---|---|---|---|
| 349 | `Ham_fn` | `1) Mısırlılar: Mezmur 105:23` | `1) Mısırlılar: Mezmur 105:23` | Clean (NWT uses `Mezmur` in verse refs; `gemini` had `Mezmurlar`) |
| 350 | `Canaan_fn` | `2) Kenanlılar: Yeşu 13:3` | `2) Kenanlılar: Yeşu 13:3` | Clean |
| 351 | `Aram_fn` | `3) Aramlılar: Hoşea 12:12` | `3) Aramlılar: Hoşea 12:12` | Clean |
| 352 | `Elam_fn` | `4) Elamlılar: Ezra 4:9` | `4) Elamlılar: Ezra 4:9` | Clean |
| 353 | `Asshur_fn` | `5) Asurlular: Hezekiel 27:23` | `5) Asurlular: Hezekiel 27:23` | Clean |
| 354 | `Casluh_fn` | `6) Filistliler: 1. Tarihler 1:12` | `6) Filistiler: 1. Tarihler 1:12` | NWT 1. Tarihler 1:12 uses **`Filistiler`** (not `Filistliler`) |
| 355 | `Cush_fn` | `7) Etiyopyalılar [Kuşlular]: 2. Krallar 19:9` | `7) Etiyopyalılar [Kuşlular]: 2. Krallar 19:9` | Clean (`gemini` had non-NWT `Kûşlular`) |
| 356 | `Edom_fn` | `8) Edomlular: Çölde Sayım 20:14-17` | `8) Edomlular: Sayılar 20:14-17` | NWT book name is **`Sayılar`** (not `Çölde Sayım`) |
| 357 | `Moab_fn` | `9) Moablılar: Yasa'nın Tekrarı 23:3, 4` | `9) Moablılar: Kanunun Tekrarı 23:3, 4` | NWT book name is **`Kanunun Tekrarı`** (not `Yasa'nın Tekrarı`) |
| 358 | `Ammon_fn` | `10) Ammonlular: Yeşu 12:2` | `10) Ammonlular: Yeşu 12:2` | Clean |
| 359 | `Midian_fn` | `11) Midyanlılar: Çölde Sayım 31:2, 3` | `11) Midyanlılar: Sayılar 31:2, 3` | NWT book name is **`Sayılar`** |
| 360 | `Amalek_fn` | `12) Amalekliler: 1. Samuel 15:2` | `12) Amalekliler: 1. Samuel 15:2` | Clean |
| 361 | `Teman_fn` | `13) Temanlılar: Eyüp 42:7` | `13) Temanlılar: Eyüp 42:7` | Clean |
| 362 | `Sidon_fn` | `14) Sidonlular: Zekeriya 9:2` | `14) Saydalılar: Zekeriya 9:2` | NWT Zekeriya 9:2 / Başlangıç 10:19 uses **`Sayda`** (`Saydalılar`) |
| 363 | `Heth_fn` | `15) Hititler: Yaratılış 15:20` | `15) Hititler: Başlangıç 15:20` | NWT book name is **`Başlangıç`** (not `Yaratılış`) |
| 364 | `Jebusite_fn` | `16) Yebusiler: Yeşu 15:63` | `16) Yebusiler: Yeşu 15:63` | Clean |
| 366 | `Lud_fn` | `17) Lidyalılar: 1. Tarihler 1:17` | `17) Ludlular: 1. Tarihler 1:17` *(or `Lidyalılar`)* | `1. Tarihler 1:17` refers to `Lud` (`L334`); `gemini` has `Ludlular`, `claude` has `Lidyalılar` |
| 367 | `Ishmael_fn` | `18) İsmaililer: Yaratılış 37:27` | `18) İsmailoğulları: Başlangıç 37:27` | NWT Başlangıç 37:27 uses **`İsmailoğulları`** and **`Başlangıç`** |
| 368 | `Amorite_fn` | `19) Amoriler: Hâkimler 6:10` | `19) Amoriler: Hâkimler 6:10` | Clean (`gemini` dropped circumflex `Hakimler`) |
| 369 | `Hivite_fn` | `20) Hiviler [Givon]: Yeşu 9:3, 7` | `20) Hiviler [Gibeon]: Yeşu 9:3, 7` | NWT Yeşu 9:3 uses **`Gibeon`** (not `Givon`) |

---

## 4. Era, Circa, Verse Markers & JW Turkish NWT Consistency

### A. Era Markers (`MÖ` / `MS` vs. `M.Ö.` / `M.S.`)
- `jw.org/tr` (*Kutsal Kitap – Yeni Dünya Çevirisi*, *Watchtower Online Kütüphane*, and Daniel 2 charts) as well as the Turkish Language Association (TDK) use dotless **`MÖ`** and **`MS`** placed **before** the year (e.g., `MÖ 607`, `MS 1914`, `MÖ 207 – MS 9`).
- `claude` uses dotted **`M.Ö.` / `M.S.`** uniformly across all 80 dated rows (`L4–L6`, `L13–L15`, `L20–L21`, `L25–L27`, `L29`, `L35–L49`, `L51`, `L57`, `L59`, `L73–L76`, `L78`, `L80–L83`, `L85`, `L88`, `L105–L116`, `L120–L125`, `L129–L130`, `L148`, `L158–L159`, `L161–L162`, `L166`, `L171`, `L457–L463`, `L466–L470`), whereas `gemini` inconsistently mixes `MÖ` (32×), `M.Ö.` (17×), `MS` (17×), and `M.S.` (12×) and places them after the year on 9 rows (`220-280 MS`, `841-828 MÖ`).
- **Recommendation:** Standardize all 80+ era markers to **`MÖ`** / **`MS`** before the year (see Question `TR-2`).

### B. Circa (`yak.` vs. `yaklaşık`) & Verse Markers (`(ay. 5)` vs. `(5. ayet)`)
- Both `gemini` and `claude` convert all 29 `c.` strings to `yaklaşık` (zero stray `c.` remain). In tight timeline labels (`L35–41`, `L51`, `L75–78`, `L106`, `L108–112`, `L114–116`, `L120–121`, `L130`, `L148`, `L159`, `L166`, `L171`, `L173`), either `yaklaşık` or compact **`yak.`** works cleanly.
- On `L86`, `L88`, `L92`, `gemini` left raw English `(v5)`, `(v10)`, `(v18, 19)`, `(v28)`, `(v30b)`, whereas `claude` wrote `(5. ayet)`, `(18, 19. ayetler)`, `(30b. ayet)`. Compact **`(ay. 5)`** / **`(ay. 18, 19)`** (or `claude`'s `(5. ayet)`) avoids raw English `(v5)` and keeps box labels concise (see Question `TR-3`).

### C. Verified JW Turkish NWT Bible Books & Proper Names (`jw.org/tr`)
Spot-checking *Kutsal Kitap – Yeni Dünya Çevirisi* (`jw.org/tr`) revealed **28 biblical book/name overrides** needed on top of `claude` (and even more on `gemini`):

- **Bible book names:**
  - `Genesis` (`L82`, `L162`, `L363`, `L367`): `Yaratılış` / `Yar` → **`Başlangıç`**
  - `Numbers` (`L356`, `L359`): `Çölde Sayım` → **`Sayılar`**
  - `Deuteronomy` (`L357`): `Yasa'nın Tekrarı` → **`Kanunun Tekrarı`**
  - `Isaiah` (`L66`, `L139`, `L426`): `Yeşaya` → **`İşaya`**
  - `Judges` (`L22`, `L368`): keep `claude`'s **`Hâkimler`** (with circumflex)
  - `Psalms` (`L141`, `L314`, `L349`): keep `claude`'s **`Mezmur`**
- **Genesis, Judges, Kings & Prophets overrides on `claude`:**
  - `L181 Adam`: `Âdem` *(or `Adem` — both appear in Turkish, NWT `Başlangıç 5:1` uses `Âdem`)*
  - `L182 Seth`: `Şet` → **`Şit`** (`Başlangıç 5:3`)
  - `L196 Reu`: `Regu` → **`Reu`** (`Başlangıç 11:18`)
  - `L199 Terah`: `Tera` → **`Terah`** (`Başlangıç 11:24`)
  - `L229 caleb2`: `Kalev` → **`Kaleb`** (`jw.org/tr`)
  - `L247 Rebekah`: `Rebekka` → **`Rebeka`** (`jw.org/tr`)
  - `L263 Manasseh2` & `L412 Manasseh`: `(Manaşe` / `Manaşe` → **`(Manasse`** / **`Manasse`** (`jw.org/tr`)
  - `L317 Sidon`: `Sidon` → **`Tsidon`** (`Başlangıç 10:15`; city `Sayda` at `L362`)
  - `L325 Arvadite`: `Arvadiler` → **`Arvadlılar`** (`Başlangıç 10:18`)
  - `L326 Zemarite`: `Zemariler` → **`Tsemariler`** (`Başlangıç 10:18`)
  - `L327 Hamathite`: `Hamatlılar` → **`Hamatiler`** (`Başlangıç 10:18`)
  - `L329 Nimrod`: `Nemrut` → **`Nimrod`** (`Başlangıç 10:8`)
  - `L330 Mizraim`: `Mısrayim` → **`Mitsraim`** (`Başlangıç 10:6`)
  - `L388 Amaziah`: `Amazya` → **`Amatsya`** (`jw.org/tr`)
  - `L404 Elijah`: `Eliya` → **`İlya`** (`jw.org/tr`)
  - `L418 Zedekiah`: `Tsidkiya` → **`Tsedekiya`** (`jw.org/tr`)
  - `L434 Obadiah`: `Ovadya` → **`Obadya`** (`jw.org/tr`)
  - `L448 daniel2_4`: `Kiros` → **`Koreş`** (`jw.org/tr`)

*(Note: For remaining less-attested Genesis 10/22/25/36 names where `claude` and `gemini` differ — e.g., `L273 Tebah` `Tevah`/`Teba`, `L288 Zepho` `Zefo`/`Sefo`, `L311 Ishbak` `Yişbak`/`İşbak`, `L331 Casluh` `Kasluhlular`/`Kasluh`, `L333 Asshur` `Aşur`/`Asur`, `L340 Hazarmaveth` `Hatsarmavet`/`Hasarmavet`, `L346 Sheba_Ophir` `Şeba, Ofir`/`Seva, Ofir`, `L348 Jobab` `Yobab`/`Yovav`, `L375 Jabal` `Yabal`/`Yaval`, `L376 Jubal` `Yubal`/`Yuval`, `L377 Zillah` `Zilla`/`Silla` — `claude` consistently follows Hebrew-to-Turkish transliteration matching NWT's `Ts-`/`Y-`/`K-` pattern, while `gemini` drops consonants or uses older Kitabı Mukaddes forms; see Question `TR-4`.)*

---

## 5. Grammar, Capitalization, Typography & Script Cleanup

| Line | Key | Candidate Text | Proposed Fix (`text`) | Issue |
|---:|---|---|---|---|
| 106 | `Herodotus` | `google`: `Herodot c. 484 – c. MÖ 425, Tarihleri \u200b\u200byazıyor` | `Herodotos yak. MÖ 484 – 425, Tarihler'i yazdı` | `google` injects two ZWSP (`\u200b`) characters; also align `claude` `484 – 425` with synced English `c. 484–425 B.C.E.` |
| 122 | `qin-dynasty` | `claude`: `Qin M.Ö. 221-207`; `gemini`: `Çin Hanedanı MÖ 221-207` | `Qin MÖ 221-207` *(from `claude`)* | `gemini` translated `Qin` as `Çin Hanedanı` ("Chinese dynasty"), blurring it with the country name |
| 128, 178, 508 | `tang-dynasty1_c`, `sui_dynasty_c`, `yuan-dynasty_c` | `Tang`, `Sui`, `Yuan` | Keep as-is | Clean Pinyin short box labels |
| 288 | `Zepho` | `claude`: `Zefо` (`о` = Cyrillic `\u043e`) | `Tsefo` *(or Latin `Zefo`)* | Remove Cyrillic homoglyph `U+043E` |
| 506 | `qing-dynasty_c` | `gemini`: `Çing hanedanı`; `claude`: `Qing hanedanı` | `Qing hanedanı` *(or `Çing hanedanı`)* | Harmonize with `L515` (`Shang hanedanı` vs. `Şang hanedanı`) — `claude` mixes Pinyin `Qing` (`L506`) with phonetic `Şang` (`L515`) |
| 507 | `ming-dynasty_c` | `claude`: `İmparatorluk Çin'inde Ming hanedanı`; `gemini`: `İmparatorluk Çinindeki Ming hanedanı` | `İmparatorluk Çin'inde Ming hanedanı` | Proper apostrophe in `Çin'inde` (`gemini` omitted apostrophe) |
| 515 | `shang-dynasty_c` | `claude`: `Şang hanedanı`; `gemini`: `Shang hanedanı` | `Shang hanedanı` *(matching `L506 Qing`, `L516–524 Zhou/Han/Tang`)* | Consistent Pinyin across all Chinese dynasty boxes |
| 528, 538 | `inca_empire_c`, `seljuk_empire_c` | `gemini`: `İnka imparatorluğu`, `Selçuklu imparatorluğu` | `İnka İmparatorluğu`, `Selçuklu İmparatorluğu` *(from `claude`)* | Turkish proper-noun capitalization (`İmparatorluğu`, matching `L525 Bizans İmparatorluğu` and `L526 Osmanlı İmparatorluğu`) |
| 533 | `Al-Ghazali` | `claude`: `el-Gazâlî`; `gemini`: `Gazâlî` | `Gazâlî` | Standard Turkish encyclopedic form |

---

## 6. Questions Before Applying Changes

- **TR-1 (Base Population Strategy):** Populate the **447 untranslated/stale English rows** (and verify/mark the **62 identical proper-noun/scripture rows**) in `text` using **`claude` (`col 12`) as the structural base**, with the **`gemini` + verified JW Turkish NWT overrides** documented in Sections 1–5 (preserving `L19 age_kings = 'yaşında kral oldu'` and `L50 became_king = ' '`, `L117` cuneiform, `L288` Latin fix, `L497–L499`/`L504` translations, and `jw.org/tr` NWT books/terms)?
- **TR-2 (Era Markers):** Standardize all era markers (`L5–L6` and ~80 dated rows) to dotless **`MÖ` / `MS`** placed before the year (matching `jw.org/tr` and TDK rules, e.g., `MÖ 607`, `MS 1914`), or keep `claude`'s dotted **`M.Ö.` / `M.S.`**?
- **TR-3 (Circa & Verse Markers):** Keep full **`yaklaşık`** or compact **`yak.`** for `c.` across the 29 circa rows; and use compact **`(ay. 5)`** / **`(ay. 18, 19)`** or `claude`'s **`(5. ayet)`** / **`(18, 19. ayetler)`** on `L86`, `L88`, `L92`?
- **TR-4 (JW Turkish NWT Book & Name Overrides):** Apply all `jw.org/tr` (*Kutsal Kitap – Yeni Dünya Çevirisi*) overrides listed in Sections 2–4 (`Başlangıç`, `Sayılar`, `Kanunun Tekrarı`, `İşaya`, `7 vakit`, `hazır bulunuşu`, `bu ortamın sonu`, `Barış ve güvenlik`, `Magog diyarından Gog`, `Mukaddes Kitap Tetkikçileri`, `vaizlik turu`, `Armagedon`, `Şit`, `Reu`, `Terah`, `Kaleb`, `Rebeka`, `Manasse`, `Tsidon`/`Sayda`, `Nimrod`, `Mitsraim`, `Amatsya`, `İlya`, `Tsedekiya`, `Obadya`, `Koreş`)?
