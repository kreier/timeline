# Audit & Proposed Fixes for `db/dictionary_ja.csv` (Branch `6.12`)

## Applied Status (2026-12-02, branch `6.12`)

- **Updated rows:** **165 active rows** in `db/dictionary_ja.csv` (`row[1]` `text` only; header, 33 `deprecated` rows, 27 `checked=True` rows, `became_king` L50, and all columns `c != 1` preserved unchanged; 573 lines × 15 columns, LF line endings verified).
- **Confirmed conventions applied:**
  - All critical truncations (`event_temple_rebuilt` L46), dynasty fixes (`wu-zhou` L127 `武周`), dropped content (`Barak` L208 with Deborah & Jael, dropped scriptures/clauses/dates, `daniel2_10`–`12` L454–L456, `430years` L467), swapped pairs (`Adbeel_Mibsam` L299, `Sheba_Ophir` L346), cuneiform titles (L117, L151, L152 with 3/3 byte-for-byte cuneiform parity), footnotes, Genesis genealogies, and Google Translate blunders fixed.
  - **JA-1:** All 19 active occurrences of secular `紀元前` standardized to JW Japanese `西暦前` (matching checked L5); L6 `CE` → `西暦`; compact `前...年` / `...年` box labels kept on L457–L463 with L460 aligned (`西暦前331年` → `前331年`).
  - **JA-2:** All 24 mixed Latin circa markers (`c.`, `c．`, `c。`, `c`, `C.`) replaced with `頃`; verse markers `(v5)`–`(v31a)` in L86, L88, L92 localized to `（...節）`.
  - **JA-3:** Standardized to 2019 JW Japanese NWT terminology (`啓示`, `王国`, `列王第二`, `サムエル第一`, `歴代第一`, `詩編`, `ガラテア`, `ヨシュア`, `テモテ第二`, `ペテロ第二`, `エゼキエル`, `ダニエル`, `マタイ`, `ホセア`, `ゼカリヤ`, `ヨブ`, `400年間の苦しめ`, and Genesis/Acts proper names).
  - **JA-4:** Standard Japanese kanji dynasty names (`前漢`/`後漢` L518–L519; `陳朝`/`黎朝`/`阮朝` L535–L536, L167); L135 `QfR` → `読者からの質問`; L95 `(w20 May)` → `（w20 5月）`.
  - **Verification:** 0 remaining `紀元前`, circa markers, `(v...)` markers, ZWSP/BOM, halfwidth middle dots, or non-NWT terms across active rows; 3/3 cuneiform parity and L208 `Barak` confirmed.

## Summary of Findings

Out of **539 active translatable rows** in [dictionary_ja.csv](../dictionary_ja.csv) (plus 33 `deprecated` rows), only **27 are marked `checked=True`** (26 `timespan` numeric ranges and `L5 BCE` = `西暦前`). Across the 512 unchecked active rows, **160 active rows** contain critical truncations/dropped clauses, reversed biblical name pairs, severe Google Translate hallucinations, untranslated English/cuneiform titles, raw `-ite` demonyms, inconsistent `c.`/`(v5)`/`紀元前` markers, and non-NWT Japanese Bible terminology:

| Issue Category | Affected Active Rows | Examples |
|---|---:|---|
| **1. Critical factual, dropped-content, truncation & reversed-name bugs** | 18 | `event_temple_rebuilt` (L46): **truncated mid-word (`西暦前515年に再`)**; `wu-zhou` (L127): **`呉周`** (wrong surname `呉` instead of **`武周`**); `Barak` (L208): **dropped Deborah & Jael**; `jehovahs_witnesses` (L66), `new_world_translation1`/`2` (L68–L69), `event_1914` (L49), `hijrah` (L79), `pdf_subject` (L4), `shang-dynasty`/`western-zhou` (L120–L121): **dropped scriptures, clauses, dates, or `c.`**; `Adbeel_Mibsam` (L299) & `Sheba_Ophir` (L346): **reversed name pairs**; `Milcah2` (L271): typo **`チケセド`**; `daniel2_10`–`12` (L454–L456): **duplicate verb `存在するようになる生まれる`**; `430years` (L467): `1943 - 紀元前1513年` (drops BCE on `1943`) |
| **2. Severe Google Translate blunders** | 19 | `buddha2` (L76): **`仏陀の代わりに`** ("instead of Buddha"!); `lachish_letters` (L114): **`ラキシュ文字`** ("alphabet characters"); `sixteen-kingdoms` (L125): **`16 の王国`** (`五胡十六国`); `three-kingdoms` (L124): **`三国志`** (book title → `三国時代`); `gonghe` (L129): **`公河摂政`** ("public river" → `共和`); `Angloamerica2` (L132): **`英米人`** (people → `英米世界強国`); `maya_calendar` (L158): **duplicated `の最初の最初の8月11日`**; `xia-dynasty2` (L159): **`ERAは、西部中国時代に最初にほのめかしました`**; `le_dynasty_c` (L536): **`楽王朝`** (`黎朝`); `vandals_c` (L539): **`破壊者`** (`ヴァンダル族`); `Heth` (L318): **`ヒース`** (plant → `ヘテ`); `Ham_fn`/`Aram_fn`/`Asshur_fn` (L349, L351, L353): **`～への手紙`** ("Letter to the Egyptians/Arameans/Assyrians"!); `Ammon_fn` (L358): **`アンモナイト`** (fossil → `アンモン人`); `affliction`/`affliction1` (L83, L101): `苦痛`/`被害` → NWT `苦しめ`; `Manetho` (L133): `アギプティカ`; `maya_postclassic_c` (L147): `古典期以降` → `後古典期` |
| **3. Untranslated English, `-ite` demonyms & foreign/dynasty names** | 25 | `CE` (L6): raw **`CE`** (`西暦`); `gilgamesh` (L117), `ur3` (L151), `hammurabi` (L152): untranslated **`Gilgamesh and Aga`**, **`Ur III Dynasty`**, **`Hammurabi`** (cuneiform signs match English); `king_north`/`king_south`/`king_north2` (L86, L88, L92): raw **`(v5)`/`(v10)`/`(v28)`/`(v30b)`**; `peace_security` (L135): raw **`QfR`**; `joseph_jacob_reunited` (L162) & `Joseph` (L203): secular **`ジョセフ`/`ジェイコブ`** + **`Gen`** (`ヨセフ`/`ヤコブ`/`創世記`); `sui_dynasty_c` (L178): katakana **`スイ`** (`隋`); `Amorite`–`Hamathite` (L320–L327) & `Casluh` (L331): phonetic **`-テ`/`-イト`** (`アモリテ`, `アルカイト`, `キャスルー` → `アモリ人`, `アルキ人`, `カスルヒ`); Chinese/Vietnamese dynasties (`西漢`/`東漢` L518–L519, `チャン王朝` L535, `グエン` L167, `帝国中国の明王朝` L507) |
| **4. Era markers (`紀元前`), `c.`, & JW Japanese NWT consistency** | 71 | 18 additional rows using secular **`紀元前`** instead of JW **`西暦前`**; 22 additional rows with mixed **`c.` / `c．` / `c。` / `c` / `C.`** instead of **`頃`**; `黙示録` (L134, L139–L141) vs NWT **`啓示`** (L74, L464); `御国` (L138) vs NWT **`王国`**; non-NWT book names (`列王下`, `サムエル上`, `歴代誌上`, `詩篇`, `ガラテヤ人`, `テモテ第二書`, `ヨシュア記`, etc.) and Genesis proper-name variants (`ケトゥラ`, `ジョクシャン`, `ジョクタン`, `ハザルマレス`, `ジェラ`, `ジョバブ`, `メフジャエル`, `ジャバル`, `ジュバル`, `ジュディス？`) |
| **5. Grammar, style, spacing & punctuation cleanup** | 27 | Katakana prolonged mark `ー` used as dash (`temple2` L23, `69weeks2` L24); ASCII `~` (`temple1` L14); ratio sign `∶` U+2236 (`7times` L464); fullwidth `，` (`Milcah3` L272); halfwidth `･` (`Ammon` L245, `Medopersia_c` L441); stray space `40 b` (L94); trailing `。` & polite `-ます/-ました` endings mixed into headline style (L25, L74, L180); awkward spaces around ASCII numbers (`2017 年`, `5 月`, `1914 年`); missing `年` (`northern-dynasties` L469); ambiguous `マゴグのゴグの攻撃` (L136) |

*(Note: Structural/Unicode scan confirmed 572 data rows, 15 columns, LF line endings, zero ZWSP/BOM/non-NFC issues, and exact byte-for-byte Sumerian cuneiform parity on `gilgamesh` L117, `ur3` L151, and `hammurabi` L152. `became_king` L50 = `' '` paired with `age_kings` L19 = `'歳で即位'` is an intentional SOV layout choice and must be preserved.)*

---

## 1. Critical Factual, Dropped-Content, Truncation & Reversed-Name Bugs

| Line | Key | English | Current `text` | Proposed Fix | Issue |
|---:|---|---|---|---|---|
| 4 | `pdf_subject` | Timeline of human history from 4000 B.C.E. to present | `人類の年表` | `西暦前4000年から現在までの人類史の年表` | Truncated (dropped `from 4000 B.C.E. to present`) |
| 46 | `event_temple_rebuilt` | Temple in Jerusalem rebuilt 515 B.C.E. | `エルサレムの神殿は西暦前515年に再` | `エルサレムの神殿は西暦前515年に再建される` | **Severely truncated mid-word** (`再`) |
| 49 | `event_1914` | End of the time of the nations (Luke 21:24), God’s Kingdom starts to rule in heaven 1914 C.E. | `西暦 1914 年、諸国民の時代が終わり、神の王国が天で支配を開始する` | `諸国民の時代が終わり（ルカ 21:24）、西暦1914年に神の王国が天で支配を開始する` | **Dropped `(Luke 21:24)`** |
| 66 | `jehovahs_witnesses` | The Bible Students adopt a new name – Jehovah’s Witnesses (Isaiah 43:10, 12) in Columbus, Ohio, 1931 | `1931年 聖書研究者たちはエホバの証人という新しい名前を採用 オハイオ州コロンバスにて` | `1931年 聖書研究者たちは「エホバの証人」（イザヤ 43:10, 12）という新しい名称を採用、オハイオ州コロンバスにて` | **Dropped `(Isaiah 43:10, 12)`** |
| 68 | `new_world_translation1` | “New World Translation of the Holy Scriptures” released in Manchester, England on June 18, 1960, reintroduces the name Jehovah in many parts of the Bible | `『新世界訳聖書』は1960年6月18日にイギリスのマンチェスターで出版された` | `『新世界訳聖書』は1960年6月18日にイギリスのマンチェスターで発表され、聖書の多くの箇所にエホバという名を復元` | **Dropped second clause** (`reintroduces the name Jehovah...`) |
| 69 | `new_world_translation2` | Revised “New World Translation of the Holy Scriptures” released at annual meeting 2013, optimized to be used digitally and online | `改訂版『新世界訳聖書』が2013年の年次総会で発表` | `改訂版『新世界訳聖書』が2013年の年次総会で発表、デジタルおよびオンラインでの利用に最適化` | **Dropped second clause** (`optimized to be used digitally and online`) |
| 79 | `hijrah` | Hijrah – Journey from Mecca to Medina, July 16, 622 | `ヒジュラ - メッカからメディナへの旅 622 年` | `ヒジュラ – メッカからメディナへの移住 622年7月16日` | **Dropped `July 16`** |
| 120 | `shang-dynasty` | c. 1600-1046 B.C.E. | `紀元前 1600 ～ 1046 年` | `西暦前1600～1046年頃` | **Dropped `c.`** + `紀元前` → `西暦前` |
| 121 | `western-zhou` | c. 1046-771 B.C.E. | `紀元前 1046 ～ 771 年` | `西暦前1046～771年頃` | **Dropped `c.`** + `紀元前` → `西暦前` |
| 127 | `wu-zhou` | 690-705 Wu Zhou | `690-705 呉周` | `690-705 武周` | **Wrong dynasty character** (`呉周` uses wrong surname `呉` instead of Empress Wu Zetian's **`武周`**) |
| 208 | `Barak` | Barak, Deborah, Jael | `バラク` | `バラク、デボラ、ヤエル` | **Dropped Deborah and Jael** |
| 271 | `Milcah2` | Chesed, Hazo, | `チケセド、ハゾ` | `ケセド、ハゾ、` | Garbled **`チケセド`** (extra `チ`) + dropped trailing comma (NWT Genesis 22:22: `ケセド`) |
| 299 | `Adbeel_Mibsam` | Adbeel, Mibsam | `ミブサム・アドビール` | `アドベエル、ミブサム` | **Reversed order** (`Mibsam` before `Adbeel`) + wrong spelling (`アドビール` → NWT `アドベエル`) |
| 346 | `Sheba_Ophir` | Sheba, Ophir | `オフィル・シバ` | `シェバ、オフィル` | **Reversed order** (`Ophir` before `Sheba`) + `シバ` → NWT `シェバ` |
| 454 | `daniel2_10` | During World War I, | `第1次世界大戦中に英米世` | `第一次世界大戦中に` | Awkward mid-compound split `英米世` + causes double main verb across L454–L456 |
| 455 | `daniel2_11` | Anglo-American World Power | `界強国が存在するようになる` | `英米世界強国が` | Contains verb `存在するようになる` duplicated by L456 `生まれる` |
| 456 | `daniel2_12` | comes into being | `生まれる` | `誕生する` *(or `存在するようになる`)* | Concatenated output currently reads `…存在するようになる生まれる` |
| 467 | `430years` | 1943 – 1513 B.C.E. | `1943 - 紀元前1513年` | `西暦前1943～1513年` | **Missing BCE before `1943`** (reads as CE 1943 to BCE 1513) |

---

## 2. Severe Google Translate Blunders

| Line | Key | English | Current `text` | Proposed Fix | Issue |
|---:|---|---|---|---|---|
| 76 | `buddha2` | Buddha alternatively c. 480-400 B.C.E. | `仏陀の代わりに c. 西暦前480年から400年` | `仏陀（別説：西暦前480～400年頃）` | **`仏陀の代わりに`** = "Instead of Buddha"! (`alternatively` misread) |
| 83 | `affliction` | 400-year affliction (Acts 7:6) – Ishmael 1913 B.C.E. | `400 年間の苦痛 (使徒 7:6) – イシュマエル 西暦前 1913 年` | `400年間の苦しめ（使徒 7:6）– イシュマエル 西暦前1913年` | `苦痛` ("physical pain") → JW NWT Acts 7:6 uses **`苦しめられる`** (`苦しめ`) |
| 101 | `affliction1` | 400-year affliction | `400年の被害` | `400年間の苦しめ` | `被害` ("damage/casualties") → **`苦しめ`** |
| 114 | `lachish_letters` | Lachish letters c. 590 B.C.E. | `ラキシュ文字 c．西暦前590年` | `ラキシュ書簡 西暦前590年頃` | **`ラキシュ文字`** = "Lachish alphabet characters"; JW Japanese uses **`ラキシュ書簡`** |
| 124 | `three-kingdoms` | Three kingdoms 220-280 C.E. | `三国志 西暦 220 ～ 280 年` | `三国時代 西暦220～280年` | `三国志` is the historical chronicle/novel; the historical era is **`三国時代`** |
| 125 | `sixteen-kingdoms` | Sixteen kingdoms 304-439 C.E. | `16 の王国 西暦 304 ～ 439 年` | `五胡十六国 西暦304～439年` | Literal `"16 kingdoms"` instead of **`五胡十六国`** |
| 129 | `gonghe` | Gonghe Regency 841-828 B.C.E. | `公河摂政 紀元前 841 ～ 828 年` | `共和摂政 西暦前841～828年` *(or `共和`)* | Phonetic MT hallucination **`公河`** ("public river") instead of **`共和`** |
| 132 | `Angloamerica2` | The Anglo-American World Power is symbolized by the feet of iron mixed with clay in the prophecy in Daniel 2:33, 41-43 | `ダニエル書 2:33、41-43 の預言では、英米人は粘土と混ぜられた鉄の足によって象徴されています。` | `ダニエル 2:33, 41-43の預言では、英米世界強国が粘土の混ざった鉄の足によって象徴されている` | **`英米人`** = "British/American people" instead of JW **`英米世界強国`** |
| 133 | `Manetho` | Manetho writes Aegyptiaca | `マネトーはアギプティカを書いています` | `マネトーが『アイギュプティカ』（エジプト史）を著す` | Typo `アギプティカ` (`アイギュプティカ`) + progressive tense `書いています` |
| 147 | `maya_postclassic_c` | Maya civilization – Postclassic period | `マヤ文明 - 古典期以降` | `マヤ文明 – 後古典期` | Literal `"after the Classic period"` instead of **`後古典期`** |
| 158 | `maya_calendar` | Calculated beginning of Maya calendar August 11, 3114 B.C.E. | `マヤカレンダーの最初の最初の8月11日、紀元前3114年8月11日` | `算出されたマヤ暦の始まり 西暦前3114年8月11日` | Garbled + duplicated **`の最初の最初の8月11日`** |
| 159 | `xia-dynasty2` | c. 2070 – c. 1600 B.C.E.; era first alluded to during the Western Zhou period | `c。 2070 - c。紀元前1600年; ERAは、西部中国時代に最初にほのめかしました` | `西暦前2070年頃～1600年頃；西周時代に初めて言及された時代` | Total MT breakdown: untranslated `ERA`, **`西部中国時代`** ("Western China period" for `Western Zhou`), `ほのめかしました` |
| 318 | `Heth` | Heth | `ヒース` | `ヘテ` *(or `ヘト`)* | Botanical **"heath"** plant! JW Japanese NWT (Genesis 10:15 / 1 Chron 1:13) uses **`ヘテ`** / **`ヘト`** |
| 349 | `Ham_fn` | 1) Egyptians: Psalm 105:23 | `1) エジプト人への手紙: 詩篇 105:23` | `1) エジプト人: 詩編 105:23` | **`～への手紙`** ("Letter to the Egyptians"!) hallucinated from `Egyptians:` |
| 351 | `Aram_fn` | 3) Arameans: Hosea 12:12 | `3) アラム人への手紙: ホセア書 12:12` | `3) アラム人: ホセア 12:12` | **`～への手紙`** ("Letter to the Arameans"!) hallucinated |
| 353 | `Asshur_fn` | 5) Assyrians: Ezekiel 27:23 | `5) アッシリア人への手紙: エゼキエル書 27:23` | `5) アッシリア人: エゼキエル 27:23` | **`～への手紙`** ("Letter to the Assyrians"!) hallucinated |
| 358 | `Ammon_fn` | 10) Ammonites: Joshua 12:2 | `10) アンモナイト: ヨシュア記 12:2` | `10) アンモン人: ヨシュア 12:2` | **`アンモナイト`** (marine fossil ammonite!) instead of **`アンモン人`** |
| 536 | `le_dynasty_c` | Lê dynasty | `楽王朝` | `黎朝` *(or `後黎朝`)* | Misread `Lê` as **`楽`** ("music/joy") instead of **`黎朝`** |
| 539 | `vandals_c` | Vandals | `破壊者` | `ヴァンダル族` | Modern **"destroyers/vandals"** instead of Germanic tribe **`ヴァンダル族`** (cf. L172) |

---

## 3. Untranslated English, `-ite` Demonyms & Foreign/Dynasty Names

### A. Standalone Entries, Cuneiform & Dynasty Boxes

| Line | Key | English | Current `text` | Proposed Fix | Issue |
|---:|---|---|---|---|---|
| 6 | `CE` | C.E. | `CE` | `西暦` | Untranslated English **`CE`** (while L5 `BCE` = `西暦前`) |
| 86 | `king_north` | Seleucus I Nicator (v5) Syria to Antiochus III (v10) and Seleucus IV (v18, 19) down to Octavian (v20) and Tiberius (v21-24) | `セレウコス 1 世ニカトル (v5) シリアからアンティオコス 3 世 (v10) およびセレウコス 4 世 (v18、19) からオクタウィアヌス (v20) およびティベリウス (v21-24)` | `セレウコス1世ニカトル（5節）シリア、アンティオコス3世（10節）、セレウコス4世（18, 19節）を経てオクタウィアヌス（20節）、ティベリウス（21-24節）へ` | Raw English `(v5)`–`(v21-24)` + garbled `シリアからアンティオコス3世` |
| 88 | `king_south` | Ptolemy I, II, III, IV (v11, 12), V (v15, 16) to the Battle of Actium 31 B.C.E. | `プトレマイオス I、II、III、IV (v11、12)、V (v15、16) から西暦前 31 年のアクティウムの戦いまで` | `プトレマイオス1, 2, 3, 4世（11, 12節）、5世（15, 16節）から西暦前31年のアクティウムの戦いまで` | Raw English `(v11、12)`, `(v15、16)` |
| 92 | `king_north2` | Germany with Emperor William I 1871 (v28), 1914 (v29), 1935 (v30b), 1939 (v31a) | `皇帝ウィリアム 1 世とドイツ 1871 (v28)、1914 (v29)、1935 (v30b)、1939 (v31a)` | `皇帝ウィルヘルム1世とドイツ 1871年（28節）、1914年（29節）、1935年（30b節）、1939年（31a節）` | Raw `(v28)`–`(v31a)`; Japanese standard **`ウィルヘルム1世`** |
| 117 | `gilgamesh` | Gilgamesh and Aga 𒇽𒆥𒄄𒀀𒀝𒂵 | `Gilgamesh and Aga 𒇽𒆥𒄄𒀀𒀝𒂵` | `ギルガメッシュとアガ 𒇽𒆥𒄄𒀀𒀝𒂵` | Untranslated English (preserve cuneiform byte-for-byte) |
| 135 | `peace_security` | “Peace and security!” (1 Thessalonians 5:3, this is one possibility, QfR 26/2, 25/11) | `「平和と安全を！」 (テサロニケ第一 5:3、これは 1 つの可能性です、QfR 26/2、25/11)` | `「平和と安全だ！」（テサロニケ第一 5:3、1つの可能性、読者からの質問 26/2, 25/11）` | Raw English `QfR`; NWT 1 Thess 5:3 reads **`「平和と安全だ！」`** |
| 151 | `ur3` | Ur III Dynasty 𒋀𒀕𒆠 | `Ur III Dynasty 𒋀𒀕𒆠` | `ウル第3王朝 𒋀𒀕𒆠` | Untranslated English (preserve cuneiform byte-for-byte) |
| 152 | `hammurabi` | Hammurabi 𒄩𒄠𒈬𒊏𒁉 | `Hammurabi 𒄩𒄠𒈬𒊏𒁉` | `ハンムラビ 𒄩𒄠𒈬𒊏𒁉` | Untranslated English (preserve cuneiform byte-for-byte) |
| 162 | `joseph_jacob_reunited` | Joseph and Jacob reunited in Egypt – 1728 B.C.E. (Gen 45:11; 47:9) | `ジョセフとジェイコブはエジプトで再会しました - 紀元前1728年（Gen 45:11; 47：9）` | `ヨセフとヤコブがエジプトで再会 – 西暦前1728年（創世記 45:11; 47:9）` | Secular **`ジョセフ`/`ジェイコブ`**, raw **`Gen`**, `紀元前`, fullwidth `47：9` |
| 167 | `nguyen_dynasty_c` | Nguyễn | `グエン` | `阮朝` *(or `グエン朝`)* | Bare surname without `朝` (cf. `清朝`, `明治`) |
| 178 | `sui_dynasty_c` | Sui | `スイ` | `隋` | Katakana phonetic `スイ` instead of kanji **`隋`** (matching L177 `隋王朝`, L128 `唐`, L508 `元`) |
| 203 | `Joseph` | Joseph | `ジョセフ` | `ヨセフ` | Secular English `Joseph` instead of biblical **`ヨセフ`** (cf. L82 `ヨセフ`) |
| 507 | `ming-dynasty_c` | Ming dynasty in imperial China | `帝国中国の明王朝` | `明朝` *(or `中国の明朝`)* | Unnatural literal `帝国中国` |
| 518 | `western-han_c` | Western Han | `西漢` | `前漢` | Standard Japanese historiography uses **`前漢`** (see Q4) |
| 519 | `eastern-han_c` | Eastern Han | `東漢` | `後漢` | Standard Japanese historiography uses **`後漢`** (see Q4) |
| 535 | `tran_dynasty_c` | Trần dynasty | `チャン王朝` | `陳朝` *(or `チャン朝`)* | Consistency with `黎朝` / `阮朝` |

### B. Raw English `-ite` Demonym Transliterations (Genesis 10 Cluster, L320–L331)

| Line | Key | English | Current `text` | Proposed Fix (JW NWT Gen 10:14–18) | Issue |
|---:|---|---|---|---|---|
| 320 | `Amorite` | Amorite | `アモリテ` | `アモリ人` | English phonetic `-ite` instead of Japanese `-人` |
| 321 | `Girgashite` | Girgashite | `ギルガシテ` | `ギルガシ人` | English phonetic `-ite` |
| 322 | `Hivite` | Hivite | `ヒビテ` | `ヒビ人` | English phonetic `-ite` |
| 323 | `Arkite` | Arkite | `アルカイト` | `アルキ人` | English phonetic `-ite` |
| 324 | `Sinite` | Sinite | `シナイト` | `シニ人` | English phonetic `-ite` |
| 325 | `Arvadite` | Arvadite | `アルバディーテ` | `アルバド人` | English phonetic `-ite` |
| 326 | `Zemarite` | Zemarite | `ゼマライト` | `ゼマリ人` | English phonetic `-ite` |
| 327 | `Hamathite` | Hamathite | `ハマ人` | `ハマト人` | Missing `ト` (NWT Gen 10:18: `ハマト人`) |
| 331 | `Casluh` | Casluh | `キャスルー` | `カスルヒ` | English phonetic guess instead of NWT Gen 10:14 **`カスルヒ`** |

---

## 4. Era Markers (`西暦前`/`紀元前`), `c.`/`頃`, & JW Japanese NWT Consistency

### A. Secular `紀元前` vs. JW Japanese `西暦前`
Line L5 (`checked=True`) establishes **`西暦前`** for `B.C.E.`, matching `jw.org/ja` publications. Eighteen additional active rows (besides L120, L121, L158, L159, L162, L467 already listed above) still use secular **`紀元前`**:
- **Historical & prophecy entries**: L85 `persia` (`紀元前 490 年`, `紀元前 480 年`), L106 `Herodotus`, L107 `Aristotle`, L109 `Pythagoras`, L110 `Plato`, L111 `Socrates`, L113 `Cicero` (`紀元前 106 ～ 43 年`), L130 `Ashoka`, L161 `tres_zapotes` (`紀元前32年9月3日`).
- **Chinese dynasties**: L122 `qin-dynasty` (`秦 紀元前 221 ～ 207` — also missing `年`), L123 `western-han` (`紀元前 207 年 – 西暦 9 年`), L466 `eastern-zhou` (`紀元前 770 ～ 256 年`). *(L120, L121, L129, L159 listed in Sections 1–2).*

### B. Mixed `c.` / `c．` / `c。` / `c` / `C.` vs. Japanese `頃`
Currently 24 rows use Latin `c.` in 5 inconsistent variants (`c.`, `c．`, `c。`, `c`, `C.`), while L75, L78, L130 already use standard Japanese **`頃`**. Rows not already listed in Sections 1–2:
- **L35–L41** (`missionary1`, `circumcision`, `missionary2`, `missionary3`, `caesarea`, `rome1`, `rome2`): e.g. `西暦47～48年頃`, `西暦49年頃`, `西暦49～52年頃` (L37 also uses `シルヴァヌス` → NWT **`シルワノ`**; L41 uses `テモテ第二書` → NWT **`テモテ第二`**).
- **L51** (`vulgate`): `c． 西暦405年` → `西暦405年頃`.
- **L77** (`mohammed`): `モハメッド C. 西暦570年から632年` → `ムハンマド 西暦570～632年頃` (note English is `c. 570-632`; standard modern Japanese name is **`ムハンマド`**).
- **L106, L108–L112** (`Herodotus`, `Ptolemy` [`c 100 – c。`], `Pythagoras`, `Plato`, `Socrates`, `Josephus`): e.g. `ヘロドトス 西暦前484年頃～425年頃`, `プトレマイオス 西暦100年頃～170年頃`.
- **L115–L116** (`lachish_reliefs`, `mesha_stele`): `c．西暦前681年` → `西暦前681年頃`; `c．西暦前840年` → `西暦前840年頃`.
- **L148, L166, L171, L173** (`Teotihuacan`, `argenteus`, `aleppo_codex`, `francia`): `西暦200年頃`, `アルゲンテウス写本 505年頃`, `アレッポ写本 920年頃`, `481/509年頃 – 843年…`.

### C. JW Japanese NWT Book Names, Terms & Proper Names
Verified against `jw.org/ja` (*聖書 新世界訳* 2019 revision & *ものみの塔 オンライン・ライブラリー*):
- **Book name `啓示` vs. `黙示録`**: L74 (`john`) and L464 (`7times`) use JW NWT **`啓示`**, while L134 (`destruction_babylon`), L139 (`armageddon`, also has stray `(` before `2ペテロ3:12`), L140 (`millennium`), and L141 (`great_crowd`) use traditional **`黙示録`**.
- **Kingdom & Great Tribulation**: L138 (`anointed`) uses Protestant **`御国`** instead of JW **`王国`** (`王国の支配者たちの集められる時`) and non-NWT `1コリント`/`1テサロニケ` (`コリント第一`/`テサロニケ第一`); L179 (`tribulation`) uses `大患難時代` (NWT Matt 24:21 uses **`大患難`**) and `マタ` (`マタイ`).
- **Other non-NWT book names / abbreviations**: L45 (`エゼ4:5`), L58 (`ダニ9:27`), L59 (`ダニ9:24`), L96 (`テモ第二 3:1` → `テモテ第二 3:1`), L139 (`2ペテロ3:12` → `ペテロ第二 3:12`), L157 (`ガラテヤ人3:17` → NWT **`ガラテア 3:17`**), L314 (`詩篇 90:10` → 2019 NWT **`詩編 90:10`**).
- **Footnotes L350, L352, L354–L357, L359–L369** *(plus L349, L351, L353, L358 in Section 2)*:
  - Replace Protestant book names with JW Japanese NWT names: `ヨシュア記` → **`ヨシュア`** (L350, L364, L369), `エズラ 4:9` (L352, OK), `歴代誌上` → **`歴代第一`** (L354, L366), `列王下` → **`列王第二`** (L355), `申命記` (L357, OK), `サムエル上` → **`サムエル第一`** (L360), `ヨブ記` → **`ヨブ`** (L361), `ゼカリヤ書` → **`ゼカリヤ`** (L362), `士師記` (L368, OK).
  - L363 `Heth_fn`: `15) ヒッタイト人: 創世記 15:20` → NWT Genesis 15:20 uses **`ヘト人`**.
  - L365 `Judith`: `ジュディス？` → NWT Genesis 26:34 uses **`ユディト？`**.
  - L369 `Hivite_fn`: `ギベオン` → NWT Joshua 9:3, 7 uses **`ギベオン`** (OK; fix `ヨシュア記` → `ヨシュア`).
- **Genesis proper names (L300–L378) vs. `jw.org/ja` NWT**:
  - L300 `Dumah_Massa`: `ドゥマ、マッサ` → **`ドマ、マサ`** (Gen 25:14)
  - L306 `Keturah`: `ケトゥラ` → **`ケトラ`** (Gen 25:1)
  - L308 `Jokshan`: `ジョクシャン` → **`ヨクシャン`** (Gen 25:2)
  - L312 `Shuah`: `シュア` → **`シュアハ`** (Gen 25:2)
  - L337 `Joktan`: `ジョクタン` → **`ヨクタン`** (Gen 10:25)
  - L340 `Hazarmaveth`: `ハザルマレス` → **`ハツァルマベト`** (Gen 10:26 — corrupted spelling)
  - L341 `Jerah`: `ジェラ` → **`エラハ`** (Gen 10:26)
  - L344 `Diklah_Obal`: `ディクラ、オーバル` → **`ディクラ、オバル`** (Gen 10:28)
  - L348 `Jobab`: `ジョバブ` → **`ヨバブ`** (Gen 10:29)
  - L373 `Mehujael`: `メフジャエル` → **`メフヤエル`** (Gen 4:18)
  - L375 `Jabal`: `ジャバル` → **`ヤバル`** (Gen 4:20)
  - L376 `Jubal`: `ジュバル` → **`ユバル`** (Gen 4:21)
  - L378 `Tubal-cain`: `トバルカイン` → **`トバル・カイン`** (Gen 4:22)

---

## 5. Grammar, Style, Spacing & Punctuation Cleanup

| Line | Key | Current `text` | Proposed Fix | Issue |
|---:|---|---|---|---|
| 14 | `temple1` | `西暦前1513年ニサン~西暦前1034年ジウ` | `西暦前1513年ニサン～西暦前1034年ジウ` | ASCII tilde `~` instead of Japanese `～` |
| 23 | `temple2` | `神殿建設まで479年ー列王第一6:1` | `神殿建設まで479年 – 列王第一 6:1` | Katakana prolonged sound mark `ー` (U+30FC) used instead of en-dash `–` |
| 24 | `69weeks2` | `メシアまで69週ーダニ9:25` | `メシアまで69週 – ダニエル 9:25` | Same `ー` instead of `–` + abbreviated `ダニ` |
| 25 | `jesus_service` | `3年半のイエスの奉仕、西暦33年ニサン14日に処刑される。` | `イエスの3年半の奉仕、西暦33年ニサン14日に処刑される` | Natural word order (`イエスの3年半の奉仕`) + drop trailing `。` |
| 27 | `exile` | `西暦前607年から537年 –70年間 （エレミヤ25:11）` | `西暦前607年から537年 – 70年間（エレミヤ 25:11）` | Missing space after `–`; extra space before `（` |
| 29–32 | `7times2`, `ww1`, `ww2`, `30_year_war` | `西暦 1914 年`, `1618 ～ 1648 年`, etc. | `西暦1914年`, `1618～1648年`, etc. | Inconsistent spaces around ASCII digits (L29, L30, L31, L32) |
| 44 | `event_destruction_samaria` | `サマリアの滅亡 西暦前740年 アッシリアによって` | `西暦前740年 アッシリアによるサマリアの滅亡` | MT trailing postposition `によって` |
| 53 | `erasmus` | `1516年にロッテルダムのデジデリウス・エラスムスによって出版されたクリスチャン・ギリシャ語聖書のギリシャ語本文` | `1516年にロッテルダムのデジデリウス・エラスムスにより出版されたクリスチャン･ギリシャ語聖書のギリシャ語本文` | Minor phrasing/middle dot alignment (`クリスチャン･ギリシャ語聖書`) |
| 73 | `leningrad_codex` | `西暦 1008 年にカイロで書かれたレニングラード写本` | `西暦1008年にカイロで書かれたレニングラード写本` | Extra spaces around `1008` |
| 74 | `john` | `ヨハネは西暦96年から98年にパトモス島に流刑中に「啓示」を書きます。` | `ヨハネが西暦96～98年にパトモス島へ流刑中に「啓示」を記す` | Polite `-ます。` ending inconsistent with plain/headline style |
| 75 | `buddha` | `仏陀 – ゴータマ シッダールタ 西暦前 563 年頃～483 年頃` | `仏陀 – ゴータマ・シッダールタ 西暦前563年頃～483年頃` | Missing `・` + spaces around numbers |
| 94 | `king_north4` | `ソビエト連邦1945-1991 (ダニエル 11:32-39、40 b、41)` | `ソビエト連邦 1945-1991（ダニエル 11:32-39, 40b, 41）` | Stray space inside `40 b` |
| 95 | `king_north5` | `2017 年以降のロシア (w20 5 月)` | `2017年以降のロシア（w20 5月）` | Awkward spaces `2017 年`, `5 月` |
| 136 | `gog_of_magog` | `マゴグのゴグの攻撃(エゼキエル38:1、2、9-12、18-23)` | `マゴグのゴグによる攻撃（エゼキエル 38:1, 2, 9-12, 18-23）` | Ambiguous double `の` (`ゴグの攻撃` → `ゴグによる攻撃`) |
| 137 | `sheep_goat` | `地上の住民は裁かれ、羊と山羊が引き離されます(マタイ25:31-33)` | `地上の住民が裁かれ、羊と山羊が分けられる（マタイ 25:31-33）` | Polite `-ます` ending + NWT Matt 25:32 uses `分ける` |
| 144 | `holy_roman_empire_c` | `神聖ローマ帝国 - 1512 年以降 ドイツ国民の神聖ローマ帝国` | `神聖ローマ帝国 – 1512年以降「ドイツ国民の神聖ローマ帝国」` | Spaces around `1512` + clearer quoting |
| 145 | `mongol_empire` | `モンゴル帝国 西暦 1206 ～ 1294 年` | `モンゴル帝国 西暦1206～1294年` | Spaces around numbers |
| 149 | `Dionysius_Exiguus` | `ディオニシウス・エクシグウス、アンノ・ドミニの発明者` | `ディオニシウス・エクシグウス（アンノ・ドミニ［西暦］の考案者）` | `発明者` ("gadget inventor") → `考案者` |
| 180 | `timeline_created` | `このタイムラインは、人類史上、過去 125,000 年間で最も暑い年である 2023 年に作成されました。` | `この年表は、人類史上および過去12万5000年間で最も暑い年であった2023年に作成された` | Missing `および` (`and`), polite `-ました。`, spaces around `125,000` |
| 245 | `Ammon` | `ベン･アミ (アンモン)` | `ベン・アミ（アンモン）` | Halfwidth katakana middle dot `･` (U+FF65) → fullwidth `・` |
| 272 | `Milcah3` | `ピルダシュ，イドラフ` | `ピルダシュ、イドラフ` | Fullwidth Latin comma `，` (U+FF0C) → Japanese `、` (matching L270–L271) |
| 441 | `Medopersia_c` | `メディア･ペルシャ` | `メディア・ペルシャ` | Halfwidth `･` (U+FF65) → fullwidth `・` |
| 464 | `7times` | `啓示12∶9` | `啓示 12:9` | Unicode ratio symbol `∶` (U+2236) instead of ASCII colon `:` |
| 469 | `northern-dynasties` | `西暦368-581` | `西暦368-581年` | Missing `年` (cf. L468 `西暦25-220年`, L470 `西暦420-589年`) |

*(Also minor spacing/dash normalization across L142 `world_population`, L143 `khmer_empire_c`, L170 `american_civil_war`, L172 `vandals`, L435–L439, L465 — optional during cleanup.)*

---

## Questions Before Applying Changes

- **JA-1:** Standardize all 19 occurrences of secular `紀元前` to JW Japanese **`西暦前`** (matching `checked=True` L5 `BCE` = `西暦前`) and translate raw English `CE` (L6) to **`西暦`** (while keeping compact `前...年` / `...年` box labels on L457–L463, or aligning L460 `西暦前331年` → `前331年`)?
- **JA-2:** Replace all 24 mixed Latin circa markers (`c.`, `c．`, `c。`, `c`, `C.`) with Japanese **`頃`** (already used on L75, L78, L130), and localize raw English verse markers `(v5)`, `(v10)`, `(v28)`, `(v30b)` in L86, L88, L92 to **`（5節）`**, **`（10節）`**, **`（28節）`**, **`（30b節）`**?
- **JA-3:** Standardize biblical terms to the 2019 JW Japanese *New World Translation* (`jw.org/ja`): `黙示録` → **`啓示`** (matching L74, L464), `御国` → **`王国`**, Protestant book names (`列王下`, `サムエル上`, `歴代誌上`, `詩篇`, `ガラテヤ人`, `ヨシュア記`, etc.) → NWT forms (`列王第二`, `サムエル第一`, `歴代第一`, `詩編`, `ガラテア`, `ヨシュア`), and Genesis/Acts NWT proper names (`ヘテ`, `カスルヒ`, `ハツァルマベト`, `エラハ`, `ヨクシャン`, `ヨクタン`, `ヤバル`, `ユバル`, `メフヤエル`, `ユディト`, `ケトラ`, `400年間の苦しめ`)?
- **JA-4:** For Chinese and Vietnamese dynasties, should we use standard Japanese kanji names (`前漢`/`後漢` on L518–L519; `陳朝`/`黎朝`/`阮朝` on L535–L536, L167) or katakana (`チャン朝`/`グエン朝` for Vietnamese), and how should `QfR 26/2, 25/11` (L135) and `(w20 May)` (L95) be formatted (`読者からの質問` vs `QfR`; `w20 5月` vs `塔20 5月`)?
