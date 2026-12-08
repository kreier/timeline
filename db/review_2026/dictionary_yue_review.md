# Audit & Proposed Fixes for db/dictionary_yue.csv (Branch 6.12)

## Applied Status (2026-12-08, branch `6.12`)

- **Updated rows:** **350** active rows in `db/dictionary_yue.csv` (column 1 `text` only; header, 33 `deprecated` rows, and all non-text columns `c != 1` preserved unchanged; 573 lines × 15 columns, LF line endings).
- **Confirmed conventions applied:**
  - **YUE-1 & YUE-3:** Preserved natural Cantonese particles (`嘅`, `喺`, `咗`, `同`) in prose while aligning Bible book names, Scripture terms, and biblical proper names to the **2019 JW Traditional Chinese NWT** (e.g., `呂吳`, `流便`, `密迦`, `辟拉`, `基穆理`, `亞黛`, `奧何利巴瑪`, `米比桑`, `度瑪`, `伊突`, `拿非施`, `辛蘭`, `埃蘭`, `阿拉米`, `杜巴該隱`, `挪亞`, `亞摩利人`, `大群人`, `大患難`, `受浸`, `上帝嘅王國`, `平安穩妥`), and converted all Simplified Chinese characters to Traditional Chinese (including 5 additional rows `L230`, `L403`, `L409`, `L410`, `L415`).
  - **YUE-2:** Restored **`3/3` cuneiform parity** (`L117 gilgamesh`, `L151 ur3` `𒋀𒀕𒆠`, `L152 hammurabi` `𒄩𒄠𒈬𒊏𒁉`), fixed `L208 Barak` (`巴拉、底波拉、雅億`), resolved duplicates (`L211`/`L268`, `L522`/`L523`) and hallucinations, fixed all 21 footnotes (`L349–L369`), and preserved intentional SOV layout (`L19 age_kings = '歲即位'`, `L50 became_king = ' '`).
  - **YUE-4 (Era & Numerals):** Standardized era markers to **`公元前` / `公元`**, circa to **`約`**, verse markers to **`（第5節）`** / **`（第30節下）`** / **`（第31節上）`**, `(w20 May)` to **`（《守望台》2020年5月號）`**, `QfR` to **`《讀者來函》`**, and kept **ASCII digits (`0–9`)** throughout (including `L2 version = '6.12'` and `L505 p52 = 'P52'`).

## Summary of Findings

Out of **539 active translatable rows** (plus 33 `deprecated` rows) in [dictionary_yue.csv](../dictionary_yue.csv), only **28 / 539** are marked `checked=True` (26 date-range rows at L471–L496 plus L190 `Noah` and L191 `Shem`, with L190 `諾亞` still differing from JW NWT **`挪亞`**). A full scan of all 539 active rows found **zero** ZWSP/BOM/ZWNJ/ZWJ or non-NFC Unicode defects, and preserved the intentional Chinese SOV layout (`L50 became_king = ' '` paired with `L19 age_kings = '歲即位'`). However, **352 active rows** contain critical defects: corrupted Sumerian cuneiform (`1/3` parity), copy-pasted duplicates (`迨` for both `Jair` and `Gad`; `南北朝` for both `Northern dynasties` and `Southern dynasties`), dropped clauses/names (`Barak` missing Deborah & Jael), severe Cantonese/Mandarin Google Translate hallucinations (`阿屎忽`, `希西屋企`, `耶弗佢`, `佢拉`, `柄腳`, `圖巴犬`, `火腿`, `工作`, `好多`, `擠塞`, `西洋人`, `基礎·數學`), 21 broken footnotes (`*_fn`), secular/reversed Genesis genealogies, raw `B.C.E.`/`C.E.`/`c.`/`(v5)`/`(w20 May)` markers, and **91 active rows** containing **Simplified Chinese** characters (`岁`, `约`, `马`, `罗马`, `亚`, `书`, `于`, etc., including the entire Daniel 2 block L435–L455).

| Issue Category | Affected Active Rows | Examples |
|---|---:|---|
| **1. Critical factual, copy-paste, dropped-content & cuneiform bugs** | 33 | `ur3` (L151): **corrupted cuneiform** `𝋀` (`U+1D2C0` instead of `𒋀` `U+122C0`); `hammurabi` (L152): **corrupted/dropped cuneiform** `𒄩 𝄠 𝊏` (instead of `𒄩𒄠𒈬𒊏𒁉`); `Barak` (L208): **`波利克`** (**dropped Deborah & Jael**); `Jair`/`Gad` (L211, L268): **both `迨`**; `northern-dynasties_c`/`southern-dynasties_c` (L522–523): **both `南北朝`**; `tang-dynasty1_c` (L128): **`柄腳`** ("knife tang"!); `yuan-dynasty_c` (L508): **`文`**; `xia-dynasty2_c` (L160): **`中國中國王朝`** (duplicated `中國`, dropped `夏`); `armageddon` (L139): `彼得前書` (**1 Peter** instead of 2 Peter); `anointed` (L138): `塞薩洛尼亞` (dropped `1`); dropped text in L4, L14, L49, L66, L68, L69, L79, L90, L140, L164, L180; `temple2` (L23) inverted; `430years` (L467) dropped `公元前`; `1914CE` (L463) & `maya_calendar` (L158) duplicated years |
| **2. Severe Google Translate blunders** | 44 | `Asshur` (L333): **`阿屎忽`** (Cantonese slang "buttocks"!); `Hezekiah`/`siloam-tunnel` (L411, L131): **`希西屋企`** ("Heze-home"!); `Terah`/`Jephthah` (L199, L212): **`佢拉` / `耶弗佢`** (`他` translated as Cantonese `佢`!); `Job` (L226): **`工作`** ("employment"); `Lot` (L244): **`好多`** ("many"); `Dan` (L266): **`擔`** ("carry"); `Ham` (L315): **`火腿`** ("pork ham"); `Basemath` (L278): **`基礎·數學`** ("Base + Math"); `Cush` (L328): **`擠塞`** ("traffic jam"); `Sinite` (L324): **`西洋人`** ("Westerners"); `Tubal-cain` (L378): **`圖巴犬`** (*cain* → "dog"!); `timespan_judges2` (L22): **`評委時間`** ("contest jury time"); `69weeks`/`jesus_service` (L15, L25): active `施洗` / `服侍耶穌`; `argenteus` (L166): **`阿根廷科德克斯`** ("Argentina Codex"); `vandals`/`vandals_c` (L172, L539): **`破壞者`** ("destroyers"); `to` (L11): **`自`** ("from" instead of "to") |
| **3. Untranslated English/Latin, footnotes (`*_fn`) & proper names** | 192 | **All 21 footnotes** (L349–L369) with `荒地`, `潮汐`, `安蒙石`, `米迪亞石`, `數字`, `1 慢性`, `法官`, `吉峽`, `Edomites`, `1 : 1 : 17`, missing book names; **~150 secular/garbled biblical names** across L182–L432 (`凱恩`, `阿貝爾`, `艾薩克`, `奧特尼爾`, `塞繆爾`, `索洛莫`, `露絲`, `艾拉`, `喬舒亞`, `莎拉`, `麗貝卡`, `瑞秋`, `魯本`, `利瓦伊`, `本傑明`, `丹尼爾`, `緬`, `熱瓦哈茲`, `果鴻`); untranslated/garbled historical names (`Ur III`, `Manetho`, `Aegyptiaca`, `Oxyrhynchus`, `Tr ầ n 王朝`, `Tr ị nh 主同尼古伊主`, `古伊 · 納`, `拉王朝`, `維拉拉聖經`, `阿根廷/阿勒波科德克斯`) |
| **4. Era markers (`B.C.E.`/`C.E.`), `c.`/verse markers & JW NWT consistency** | 25 | Raw `B.C.E.`/`C.E.` on L5, L6, L75, L108, L148, L462; raw `c.`/`c`/`c 。` on L75, L108, L148, L159, L173; raw `( v5 )`/`（v28）` on L86, L92; untranslated `( w20 May )` on L95 and `QfR` on L135; non-NWT terms (`受洗` → `受浸`, `神國`/`神嘅國度` → `上帝的王國`, `一眾人群` → `大群人`, `和平同安全` → `平安穩妥`, `北方之王`/`南方之王` → `北方王`/`南方王`, `諾亞` → `挪亞`, `阿摩利人` → `亞摩利人`, `服侍` → `傳道`) |
| **5. Simplified Chinese (`簡體`), word splits & typography** | 58 | Remaining Simplified Chinese rows across `L33` (`岁`), `L35–L40`, `L51–L52`, `L96`, `L98`, `L100` (`别`), `L105–L107`, `L110–L111`, `L113`, `L435–L455` (entire Daniel 2 chart in Simplified Chinese); mid-word splits `猶｜太人` (L448–449) and `亞歷山大｜大帝` (L450–451); fullwidth colons/spaces in scripture refs (`24 ： 31`, `11：3 `, `( 詩篇 90 : 10 )`); backwards English date order (`9 月 3 日，公元前 32 年。`, L161) |

---

## 1. Critical Factual, Copy-Paste, Dropped-Content & Cuneiform Bugs (33 Rows)

Only **1 of 3** Sumerian cuneiform rows (`L117 gilgamesh`) currently preserves the exact Unicode cuneiform characters from `english`.

| Line | Key | English | Current `text` | Proposed Fix | Issue |
|---:|---|---|---|---|---|
| 4 | `pdf_subject` | Timeline of human history from 4000 B.C.E. to present | `人類大事記` | `公元前4000年至今嘅人類歷史時間線` *(or `人類歷史時間表`)* | Truncated (missing `4000 B.C.E. to present`) |
| 14 | `temple1` | Nisan 1513 B.C.E. to Ziv 1034 B.C.E. | `公元前1513年尼散至公元前1034年` | `公元前1513年尼散月至公元前1034年西弗月` | **Dropped `Ziv` (`西弗月`)** and `月` after `尼散` |
| 23 | `temple2` | 479 years until the temple construction – 1 Kings 6:1 | `聖殿建成前479年–列王紀上6：1` | `直到開始建造聖殿共479年——列王紀上6:1` | **Inverted meaning** ("479 years before temple completion" instead of start of construction) |
| 41 | `rome2` | Paul’s second imprisonment in Rome c. 65 C.E., 2 Timothy written, Paul executed | `保羅第二次被囚禁在羅馬，約公元65年，提摩太后書，保羅被處決` | `保羅第二次喺羅馬被囚禁，約公元65年，寫成《提摩太後書》，保羅被處決` | Dropped `written` (`寫成`) + `2` + Simplified `后` |
| 45 | `event_destruction_jerusalem1` | Destruction of Jerusalem 607 B.C.E. by Babylon, 390 years after the division of the kingdom (Ezekiel 4:5) | `公元前607年，巴比倫在耶路撒冷分裂390年後，耶路撒冷被巴比倫摧毀（以西結書4：5）` | `公元前607年，巴比倫喺王國分裂390年後摧毀耶路撒冷（以西結書4:5）` | Garbled (`在耶路撒冷分裂` = "after Jerusalem split" instead of `王國分裂`) |
| 49 | `event_1914` | End of the time of the nations (Luke 21:24), God’s Kingdom starts to rule in heaven 1914 C.E. | `萬國時代的終結，神嘅國度開始喺天上統治公元1914年` | `列國嘅時期滿了（路加福音21:24），上帝嘅王國於公元1914年喺天上開始統治` | **Dropped `(Luke 21:24)`** + non-NWT `萬國時代` / `神嘅國度` |
| 58 | `ransom` | Middle of week “sacrifice to cease” Daniel 9:27 | `周中≤停止獻祭桎梏但以理書9：27` | `一七之半「祭祀同供獻止息」（但以理書9:27）` | **Garbled `≤...桎梏`** (corrupted quotes + "shackles"!) |
| 65 | `watchtower` | First issue of “Zion’s Watch Tower and Herald of Christ’s Presence” published in 1879 | `1879年出版了第一期《錫安的守望台和基督同系的先驅》` | `1879年出版第一期《錫安嘅守望台與基督臨在的先驅》` | Typo **`同系`** ("same department") instead of **`臨在`** (`Presence`) |
| 66 | `jehovahs_witnesses` | The Bible Students adopt a new name – Jehovah’s Witnesses (Isaiah 43:10, 12) in Columbus, Ohio, 1931 | `聖經研究者取了一個新名字——耶和華見證人。 1931年，俄亥俄州哥伦布市` | `1931年喺俄亥俄州哥倫布市，聖經研究者採用新名稱——耶和華見證人（以賽亞書43:10, 12）` | **Dropped `(Isaiah 43:10, 12)`** + Simplified `伦` |
| 68 | `new_world_translation1` | “New World Translation of the Holy Scriptures” released in Manchester, England on June 18, 1960, reintroduces the name Jehovah in many parts of the Bible | `1960年6月18日，《聖經新世界譯本》在英國曼徹斯特出版` | `1960年6月18日，《聖經新世界譯本》喺英國曼徹斯特發行，喺聖經多處恢復使用耶和華呢個名字` | **Dropped clause** (`reintroduces the name Jehovah...`) |
| 69 | `new_world_translation2` | Revised “New World Translation of the Holy Scriptures” released at annual meeting 2013, optimized to be used digitally and online | `2013年年會上修訂嘅《聖經新世界譯本》` | `2013年年會發行修訂版《聖經新世界譯本》，專為數碼及網上使用而優化` | **Dropped clause** (`optimized to be used digitally and online`) |
| 79 | `hijrah` | Hijrah – Journey from Mecca to Medina, July 16, 622 | `希吉拉-麥加之旅到麥地622年7月16日` | `希吉拉（遷徙）——從麥加到麥地那，622年7月16日` | **Truncated `麥地那` to `麥地`** + broken syntax |
| 83 | `affliction` | 400-year affliction (Acts 7:6) – Ishmael 1913 B.C.E. | `400年的苦難（使徒行傳7：6）—以實瑪利，公元前1913年，公元前` | `400年受苦期（使徒行傳7:6）——以實瑪利，公元前1913年` | **Stray trailing `，公元前`** |
| 90 | `king_south2` | British Empire 1870, Anglo-American World Power since 1914 | `1870年大英帝国嘅，1914年以來嘅英美世界強國` | `1870年大英帝國，1914年以來嘅英美世界強國` | **Dangling `嘅`** (`大英帝国嘅，`) + Simplified `帝国` |
| 118 | `epic_gilgamesh` | Epic of Gilgamesh (Sîn-lēqi-unninni) | `吉爾伽美什史詩（Són-lóqi-unninni）` | `吉爾伽美什史詩（Sîn-lēqi-unninni）` | Corrupted Akkadian diacritics (`Són-lóqi`) |
| 128 | `tang-dynasty1_c` | Tang | `柄腳` | `唐` *(or `唐朝`)* | Translated dynasty `Tang` as knife/tool **`柄腳`** ("tang")! |
| 138 | `anointed` | Gathering of Kingdom rulers (Matthew 24:31; 1 Corinthians 15:50-53; 1 Thessalonians 4:15-17) | `王國統治者聚會 ( 馬太福音 24 : 31 ; 哥林多前書 15 : 50-53 ; 塞薩洛尼亞 4: 15-17)` | `王國統治者聚集（馬太福音24:31；哥林多前書15:50-53；帖撒羅尼迦前書4:15-17）` | **`塞薩洛尼亞`** (dropped `1`, garbled `1 Thessalonians`) + `聚會` ("party") |
| 139 | `armageddon` | Battle of Armageddon (Revelation 16:14, 16; Isaiah 13:9; 2 Peter 3:12) | `阿馬德多之戰 ( 啟示錄 16 : 14,16 ; 以賽亞書 13: 9 ; 彼得前書 3: 12)` | `哈米吉多頓大戰（啟示錄16:14, 16；以賽亞書13:9；彼得後書3:12）` | **Wrong book `彼得前書` (1 Peter)** instead of `彼得後書` (2 Peter) + garbled `阿馬德多` |
| 140 | `millennium` | God’s Kingdom begins its 1000-year reign (Revelation 5:9, 10; 20:4, 6) | `神國開 1000 年統治 ( 啟示錄 5 : 9,10 ; 20 : 4,6 )` | `上帝嘅王國開始1000年統治（啟示錄5:9, 10；20:4, 6）` | **Truncated `開`** (`開始`) + non-NWT `神國` |
| 151 | `ur3` | Ur III Dynasty `𒋀𒀕𒆠` | `Ur III 王朝 𝋀𒀕𒆠` | `烏爾第三王朝 𒋀𒀕𒆠` | **Corrupted cuneiform `𝋀` (`U+1D2C0` Kaktovik numeral!)** instead of `𒋀` (`U+122C0`) + untranslated `Ur III` |
| 152 | `hammurabi` | Hammurabi `𒄩𒄠𒈬𒊏𒁉` | `哈穆拉比 𒄩 𝄠 𝊏` | `漢謨拉比 𒄩𒄠𒈬𒊏𒁉` | **Corrupted/dropped cuneiform** (`𝄠` musical symbol + `U+1D28F` + dropped 2 signs) |
| 158 | `maya_calendar` | Calculated beginning of Maya calendar August 11, 3114 B.C.E. | `計算由瑪雅曆開始 8 月 11 日 ,3114 年公元前 3114 年。` | `推算嘅瑪雅曆起始日：公元前3114年8月11日` | **Duplicated `3114 年公元前 3114 年`** + garbled syntax |
| 160 | `xia-dynasty2_c` | Xia dynasty in China | `中國中國王朝` | `中國夏朝` *(or `中國夏王朝`)* | **Duplicated `中國中國` & dropped `夏` (`Xia`)** |
| 164 | `king_north_light_c` | King of the North from Daniel 11 | `北從丹尼爾 11` | `但以理書11章嘅北方王` | **Dropped `King of the`** + `丹尼爾` |
| 180 | `timeline_created` | This timeline was created in 2023, the hottest year in human history and the last 125,000 years | `呢條時間綫創建于2023年，係人類歷史上最熱的一年，也是過去125,000年` | `呢條時間線製作於2023年，係人類歷史同過去125,000年來最熱嘅一年` | **Truncated sentence** (missing `來最熱的一年`) + Simplified `于` |
| 208 | `Barak` | Barak, Deborah, Jael | `波利克` | `巴拉、底波拉、雅億` | **Dropped Deborah and Jael** + garbled `波利克` |
| 211 | `Jair` | Jair | `迨` | `崖珥` *(JW NWT Judges 10:3)* | **Duplicate `迨`** (identical to L268 `Gad`!) |
| 268 | `Gad` | Gad | `迨` | `迦得` | **Duplicate `迨`** (identical to L211 `Jair`!) |
| 463 | `1914CE` | 1914-1918 C.E. | `1914-1918 公元 1918 年。` | `公元1914-1918年` | **Duplicated `1918`** + malformed era |
| 467 | `430years` | 1943 – 1513 B.C.E. | `1943 年 - 公元前 1513 年。` | `公元前1943-1513年` | **Dropped `公元前` before 1943** |
| 508 | `yuan-dynasty_c` | Yuan | `文` | `元朝` *(or `元`)* | **Wrong character `文`** instead of `元`/`元朝` |
| 522 | `northern-dynasties_c` | Northern dynasties | `南北朝` | `北朝` | **Copy-paste duplicate** (`南北朝` covers both North & South) |
| 523 | `southern-dynasties_c` | Southern dynasties | `南北朝` | `南朝` | **Copy-paste duplicate** (`南北朝` covers both North & South) |

---

## 2. Severe Google Translate Blunders (44 Rows)

| Line | Key | English | Current `text` | Proposed Fix | Issue |
|---:|---|---|---|---|---|
| 3 | `pdf_title` | 6,000 Years of Human History — A Timeline | `6000年嘅人類歷史可視化` | `人類歷史6,000年——時間線` | Outdated phrasing (`可視化`) |
| 11 | `to` | to | `自` | `至` | **`自` means "from"**, opposite of `to`! |
| 15 | `69weeks` | Jesus baptized autumn 29 C.E. | `耶穌在公元29年秋天施洗。` | `耶穌喺公元29年秋天受浸` | **Active `施洗`** ("baptized someone") instead of passive JW NWT **`受浸`** |
| 22 | `timespan_judges2` | Time of the judges | `評委時間` | `士師時代` | **`評委`** = contest jury/judges! |
| 25 | `jesus_service` | 3.5 years of Jesus’ service, executed Nisan 14, 33 C.E. | `服侍耶穌3.5年，于公元33年尼散月14日被處決。` | `耶穌傳道3.5年，於公元33年尼散月14日被處決` | **`服侍耶穌`** = "serving Jesus"! + Simplified `于` |
| 29 | `7times2` | 7 times – 2520 years to the Messianic Kingdom 1914 C.E. (Daniel 4:23) | `7次–2520年到彌賽亞王國，公元1914年（但以理書4：23）` | `七期——2520年至公元1914年彌賽亞王國建立（但以理書4:23）` | **`7次`** = "7 occurrences" instead of prophetic **`七期`** |
| 42 | `event_exodus` | Exodus from Egypt on Nisan 14th, 1513 B.C.E. | `公元前1513年尼散月14日出埃及記` | `公元前1513年尼散月14日出離埃及` | **`出埃及記`** is the Bible book name, not the event |
| 74 | `john` | John writes “Revelation” while exiled on Patmos 96-98 C.E. | `約翰在公元96-98年被擄到拔摩島時寫下了“啟示錄”。` | `約翰喺公元96-98年被放逐到拔摩島期間寫下《啟示錄》` | **`被擄`** ("taken captive in war") instead of `被放逐` / `遭流放` |
| 101 | `affliction1` | 400-year affliction | `400年受害` | `400年受苦期` | **`受害`** = "victimized" |
| 114 | `lachish_letters` | Lachish letters c. 590 B.C.E. | `約公元前590年嘅拉奇字母` | `拉吉書信 約公元前590年` | **`字母`** = alphabet characters instead of `書信`; JW NWT `拉吉` |
| 129 | `gonghe` | Gonghe Regency 841-828 B.C.E. | `巩河攝政公元前841-828年` | `共和行政 公元前841-828年` | Nonsensical **`巩河`** (Simplified `巩` + "river") |
| 131 | `siloam-tunnel` | Hezekiah extends Siloam tunnel | `希西屋企擴建西罗亚隧道` | `希西家擴建西羅亞水道` | **`希西屋企`** ("Heze-home" — `家` translated into Cantonese `屋企`!) + Simplified `西罗亚` |
| 132 | `Angloamerica2` | The Anglo-American World Power is symbolized by the feet of iron mixed with clay in the prophecy in Daniel 2:33, 41-43 | `但以理書2：33緊，41-43嘅預言中，英美人以鐵腳與粘土混合為象徵` | `喺但以理書2:33, 41-43嘅預言中，英美世界強國由混著泥土嘅鐵腳所象徵` | Garbled **`2：33緊`** + **`英美人`** ("British/American people") |
| 142 | `world_population` | World population in billions in the last 2000 years | `過去 2000 年，世界人口係幾十億` | `過去2000年世界人口（以十億計）` | `"in billions"` mistranslated as `"is several billion"` (`係幾十億`) |
| 148 | `Teotihuacan` | Largest city in the Americas, pyramids built c. 200 C.E. | `美洲最大嘅城市，金字塔係建造 c. 200 C.E.` | `美洲最大城市，金字塔建於約公元200年` | Broken passive `係建造` + raw `c. 200 C.E.` |
| 154 | `al-azhar` | Al-Azhar University established in Cairo | `阿扎爾大學係開羅成立` | `艾資哈爾大學喺開羅成立` | Cantonese **`係`** ("is") used for **`喺`** ("in/at")! |
| 157 | `430years_c` | 430 years: Exodus 12:41, Galatians 3:17 | `430 歲：出埃及記 12 : 41 ，加拉太書 3 : 17` | `430年：出埃及記12:41，加拉太書3:17` | **`430 歲`** = "430 years old"! |
| 162 | `joseph_jacob_reunited` | Joseph and Jacob reunited in Egypt – 1728 B.C.E. (Gen 45:11; 47:9) | `約瑟同雅各喺埃及團聚 – 公元前 1728 年（世代 45 : 11 ； 47 : 9 ）` | `約瑟同雅各喺埃及團聚——公元前1728年（創世記45:11; 47:9）` | **`Gen`** mistranslated as **`世代`** ("generations")! |
| 166 | `argenteus` | Codex Argenteus c. 505 | `阿根廷科德克斯 c. 505` | `《銀抄本》（Codex Argenteus）約公元505年` | **`阿根廷`** = **Argentina**! + raw `c.` |
| 167 | `nguyen_dynasty_c` | Nguyễn | `古伊 · 納` | `阮朝` *(or `阮`)* | Garbled transliteration of `Nguyễn` |
| 172 | `vandals` | Kingdom of the Vandals and Alans 435 – 534 | `破壞者王國與阿蘭斯 435-534` | `汪達爾人與阿蘭人王國 435–534` | **`破壞者`** = "vandals/destroyers"! |
| 176 | `black_death` | Black Death 1346-1353 | `黑色死亡 1346-1353` | `黑死病 1346-1353` | Literal `"black death"` instead of **`黑死病`** |
| 187 | `Enoch` | Enoch | `諾` | `以諾` | Truncated (`以` dropped) |
| 199 | `Terah` | Terah | `佢拉` | `他拉` | Mandarin **`他`** mistranslated into Cantonese **`佢`**! |
| 212 | `Jephthah` | Jephthah | `耶弗佢` | `耶弗他` | Mandarin **`他`** mistranslated into Cantonese **`佢`**! |
| 225 | `Esther` | Esther | `以斯帖記` | `以斯帖` | Book title (`以斯帖記`) instead of person |
| 226 | `Job` | Job | `工作` | `約伯` | **`工作`** = "job / employment"! |
| 244 | `Lot` | Lot | `好多` | `羅得` | **`好多`** = "many / a lot"! |
| 254 | `Simeon` | Simeon | `緬` | `西緬` | Truncated (`西` dropped) |
| 266 | `Dan` | Dan | `擔` | `但` | **`擔`** = "carry on a pole / unit picul"! |
| 278 | `Basemath` | Basemath | `基礎·數學` | `巴實抹` | Split into **`Base` (`基礎`) + `math` (`數學`)**! |
| 292 | `Amalek` | Amalek | `亞瑪力人` | `亞瑪力` | Demonym (`人`) instead of patriarch `亞瑪力` |
| 315 | `Ham` | Ham | `火腿` | `含` | **`火腿`** = "pork ham"! |
| 324 | `Sinite` | Sinite | `西洋人` | `西尼人` | **`西洋人`** = "Westerners / Europeans"! |
| 328 | `Cush` | Cush | `擠塞` | `古實` | **`擠塞`** = "crowded / traffic jam" (from *cushion/crush*)! |
| 333 | `Asshur` | Asshur | `阿屎忽` | `亞述` | **Cantonese slang `屎忽` ("buttocks")** hallucinated from *Ass-*! |
| 378 | `Tubal-cain` | Tubal-cain | `圖巴犬` | `杜巴該隱` *(or `土八該隱`)* | *Cain* read as *canine* → **`犬`** ("dog")! |
| 411 | `Hezekiah` | Hezekiah | `希西屋企` | `希西家` | **`屋企`** ("home") hallucinated for **`家`**! |
| 426 | `Isaiah` | Isaiah | `以賽亞書` | `以賽亞` | Book title (`書`) instead of prophet |
| 429 | `Nahum` | Nahum | `果鴻` | `那鴻` | Mandarin **`那`** garbled as **`果`**! |
| 456 | `daniel2_12` | comes into being | `嚟到存在` | `應運而生` *(or `興起`)* | Literal calque `"comes to exist"` |
| 502 | `covid19` | Covid-19 | `Covid-19嘅` | `Covid-19` *(or `新冠疫情`)* | Stray trailing `嘅` |
| 517 | `eastern-zhou_c` | Eastern Zhou | `東部周` | `東周` | Literal `東部周` instead of **`東周`** (cf. L516 `西周`) |
| 539 | `vandals_c` | Vandals | `破壞者` | `汪達爾人` | **`破壞者`** = "destroyers" |

---

## 3. Untranslated English/Latin, Footnotes (`*_fn`) & Proper Names (192 Rows)

### A. Footnotes Cluster (L349–L369 — 21 Rows)

Every footnote row in L349–L369 has garbled demonyms (`荒地`, `潮汐`, `安蒙石`, `米迪亞石`, `特曼石`, `阿馬利奇特`, `利迪亞人`), literal book-name mistranslations (`數字`, `1 慢性`, `法官`, `1 撒母耳書`), untranslated English (`Edomites`), dropped book/demonym text (L351, L356, L364, L366), or stray spaces around colons and commas (`12 : 12`, `1 : 1 : 17`). All proposed fixes follow `jw.org` Traditional Chinese NWT.

| Line | Key | Current `text` | Proposed Fix | Issues |
|---:|---|---|---|---|
| 349 | `Ham_fn` | `1) 埃及人：詩篇 105:23` | `1) 埃及人：詩篇105:23` | Stray space before `105:23` |
| 350 | `Canaan_fn` | `2 ）迦南：約書亞 13:3` | `2) 迦南人：約書亞記13:3` | Fullwidth `）`, missing `人`/`記` |
| 351 | `Aram_fn` | `3) 阿拉伯人： 12 : 12` | `3) 阿拉米人：何西阿書12:12` *(or `亞蘭人`)* | Wrong people (`阿拉伯人`), **dropped `Hosea`**, stray spaces |
| 352 | `Elam_fn` | `4) 精英：以斯拉 4: 9` | `4) 埃蘭人：以斯拉記4:9` *(or `以攔人`)* | **`精英`** ("elites"!), missing `記`, `4: 9` |
| 353 | `Asshur_fn` | `5) 亞述人：以西結書 27:23` | `5) 亞述人：以西結書27:23` | Stray space before `27:23` |
| 354 | `Casluh_fn` | `6) 非利士： 1 慢性 1:12` | `6) 非利士人：歷代志上1:12` | **`1 慢性`** ("1 chronic" for *1 Chronicles*!), missing `人` |
| 355 | `Cush_fn` | `7) 埃塞俄比亞 [ 荒地 ] : 2 王 19: 9` | `7) 埃塞俄比亞人［古實人］：列王紀下19:9` | **`荒地`** ("wasteland" for *Cushites*!), `2 王` → `列王紀下` |
| 356 | `Edom_fn` | `8 ）以 Edomites ： 20 : 14-17` | `8) 以東人：民數記20:14-17` | Untranslated `Edomites`, **dropped `Numbers`** |
| 357 | `Moab_fn` | `9) 潮汐：申命記 23 : 3 、 4` | `9) 摩押人：申命記23:3, 4` | **`潮汐`** ("tides"!) + stray spaces |
| 358 | `Ammon_fn` | `10) 安蒙石：約書亞 12:2` | `10) 亞捫人：約書亞記12:2` | **`安蒙石`** (`-ite` mineral suffix!) + missing `記` |
| 359 | `Midian_fn` | `11) 米迪亞石：數字 31:2,3` | `11) 米甸人：民數記31:2, 3` | **`米迪亞石`** + **`數字`** ("digits" for *Numbers*!) |
| 360 | `Amalek_fn` | `12) 阿馬利奇特： 1 撒母耳書 15: 2` | `12) 亞瑪力人：撒母耳記上15:2` | `阿馬利奇特` + `1 撒母耳書` → `撒母耳記上` |
| 361 | `Teman_fn` | `13) 特曼石：約伯 42:7` | `13) 提幔人：約伯記42:7` | **`特曼石`** + missing `記` |
| 362 | `Sidon_fn` | `14) 西多尼亞人：撒迦利亞書 9: 2` | `14) 西頓人：撒迦利亞書9:2` | Secular `西多尼亞人` + `9: 2` |
| 363 | `Heth_fn` | `15) 希特人：創世記 15:20` | `15) 赫人：創世記15:20` | `希特人` + stray space |
| 364 | `Jebusite_fn` | `16) 約書亞 15: 63` | `16) 耶布斯人：約書亞記15:63` | **Dropped `Jebusites:`** + missing `記` + `15: 63` |
| 365 | `Judith` | `朱迪斯？` | `猶滴？` | Secular `朱迪斯` |
| 366 | `Lud_fn` | `17) 利迪亞人 : 1 : 1 : 17` | `17) 呂底亞人：歷代志上1:17` | **Dropped `Chronicles`** (`1 : 1 : 17`!) + `利迪亞人` |
| 367 | `Ishmael_fn` | `18) 伊斯馬利派：創世記 37:27` | `18) 以實瑪利人：創世記37:27` | `伊斯馬利派` ("faction") |
| 368 | `Amorite_fn` | `19) 阿摩利人：法官 6:10` | `19) 亞摩利人：士師記6:10` | **`法官`** ("court judge" for *Judges*!) + NWT `亞摩利人` |
| 369 | `Hivite_fn` | `20) 希維特 [ 吉峽 ] : 約書亞 9: 3 、 7` | `20) 希未人［基遍］：約書亞記9:3, 7` | **`希維特`** + **`吉峽`** (`Gibeon`!) + missing `記` |

### B. Untranslated Historical Figures, Manuscripts & Dynasties (25 Rows)

| Line | Key | Current `text` | Proposed Fix | Issue |
|---:|---|---|---|---|
| 53 | `erasmus` | `1516年鹿特丹嘅德西德里乌斯·伊拉斯杓（ Desiderius Erasmus ）出版嘅基督教希臘語聖經嘅希臘文本` | `1516年鹿特丹嘅伊拉斯謨（Desiderius Erasmus）出版《希臘語經卷》希臘語文本` | Garbled `伊拉斯杓` + Simplified `乌` |
| 55 | `tyndale` | `Tyndale 1536年嘅英文聖經翻譯` | `廷代爾（Tyndale）1536年英文聖經譯本` | Untranslated `Tyndale` |
| 62 | `tischendorf` | `Tischendorf於1844年發現咗4世紀嘅西奈抄本` | `蒂申多夫（Tischendorf）於1844年發現咗4世紀嘅西奈抄本` | Untranslated `Tischendorf` |
| 73 | `leningrad_codex` | `列宁格勒抄本，寫於開羅，公元1008年` | `列寧格勒抄本，公元1008年寫於開羅` | Simplified `宁` + awkward word order |
| 75 | `buddha` | `佛陀–悉达多·乔达摩c.563-c.483 B.C.E` | `佛陀——悉達多·喬達摩，約公元前563-483年` | Simplified `达乔` + raw `c.`/`B.C.E` |
| 88 | `king_south` | `托勒密一世、二世、三世、四世（ 11、12節）、五世（ 15節、16節）到公元前31年嘅戰鬥Actium` | `托勒密一世、二世、三世、四世（第11、12節）、五世（第15、16節）至公元前31年亞克興戰役` | Untranslated `Actium` + stray spaces |
| 115 | `lachish_reliefs` | `拉奇浮雕，約公元前681年` | `拉吉浮雕，約公元前681年` | JW NWT uses **`拉吉`** |
| 133 | `Manetho` | `Manetho寫道Aegyptiaca` | `曼內托撰寫《埃及史》（Aegyptiaca）` | Untranslated `Manetho`, `Aegyptiaca` |
| 144 | `holy_roman_empire_c` | `聖羅馬帝國 – 1512 年後，被稱為德國民族聖羅馬帝國` | `神聖羅馬帝國——1512年後稱為德意志民族神聖羅馬帝國` | Missing `神` (`神聖羅馬帝國`), literal `德國民族` |
| 146 | `maya_classic_c` | `瑪雅文明 – 經典時期` | `瑪雅文明——古典時期` | `經典` → `古典` (matching L147) |
| 147 | `maya_postclassic_c` | `瑪雅文明 – 經典後時期` | `瑪雅文明——後古典時期` | `經典後` → `後古典` |
| 149 | `Dionysius_Exiguus` | `迪奧尼西修斯 · 埃克斯古斯，安諾 · 多米尼發明家` | `狄奧尼修斯·埃克西古斯，公元紀年（Anno Domini）創立者` | `安諾 · 多米尼` untranslated |
| 150 | `Umayyad_c` | `烏馬雅` | `倭馬亞王朝` *(or `倭馬亞`)* | Non-standard `烏馬雅` |
| 153 | `Al-Khwarizmi` | `阿爾 - 克瓦利茲米寫道阿爾 · 賈布爾 ( 代數 )` | `花拉子米撰寫《代數》（Al-Jabr）` | Garbled transliteration |
| 155 | `Ibn-Sina` | `伊本新浪或阿維塞納` | `伊本·西那（阿維森納）` | `新浪` (Sina corp!) typo |
| 163 | `king_south_light_c` | `丹尼爾 11 嘅南方王` | `但以理書11章嘅南方王` | Secular `丹尼爾` |
| 165 | `daniel2_iron_c` | `丹尼爾 2 嘅鐵腳` | `但以理書2章嘅鐵腿` | Secular `丹尼爾` (`腳` vs `腿`) |
| 171 | `aleppo_codex` | `阿勒波科德克斯 c. 920` | `《阿勒頗抄本》約公元920年` | `科德克斯` + raw `c.` |
| 497 | `Julius` | `朱利叶斯` | `尤利烏斯` *(or `儒略`)* | Secular `朱利叶斯` + Simplified `叶` |
| 504 | `oxyrhynchus` | `Oxyrhynchus紙莎草紙` | `奧克西林庫斯莎草紙（Oxyrhynchus Papyri）` | Untranslated `Oxyrhynchus` |
| 529 | `gupta_empire_c` | `古普塔帝國` | `笈多帝國` | Standard Chinese **`笈多帝國`** |
| 531 | `Abbasid_c` | `阿巴斯德卡利法` | `阿拔斯哈里發` | Garbled `卡利法` |
| 533 | `Al-Ghazali` | `加扎利` | `安薩里` *(or `阿爾·加扎利`)* | Standard Chinese `安薩里` |
| 534 | `wulfila` | `維拉拉聖經` | `烏爾菲拉聖經` | Typo **`維拉拉`** |
| 535–538, 540 | `tran_dynasty_c`..`lombard_c` | `Tr ầ n 王朝`, `拉王朝`, `Tr ị nh 主同尼古伊主`, `塞爾吉克帝國`, `倫巴德王國` | `陳朝`, `黎朝`, `鄭主與阮主`, `塞爾柱帝國`, `倫巴第王國` | Broken Vietnamese with spaces (`Tr ầ n`, `Tr ị nh`), `尼古伊`, `塞爾吉克`, `倫巴德` |

### C. Secular, Garbled & Simplified Biblical Proper Names (L182–L432 — 146 Rows)

Nearly all Genesis 4, 5, 10, 11, 22, 25, and 36 genealogies, plus many Judges, Kings, and Prophets, contain raw Google Translate phonetic spellings and/or Simplified Chinese characters. All proposed forms below are verified against `jw.org` Traditional Chinese NWT (with 2019 vs. older NWT variants noted where relevant; see Question `YUE-3`):

- **Genesis 5 & 11 Patriarchs (L182–L203, 15 rows):**
  - L182 `Seth`: `賽斯` → `塞特` | L183 `Enosh`: `以諾什` → `以挪士` | L184 `Kenan`: `凱南` → `該南` | L185 `Mahalalel`: `马哈拉雷尔` → `瑪勒列` | L186 `Jared`: `杰瑞德` → `雅列` | L192 `Arpachshad`: `阿帕赫沙德` → `亞法撒` | L193 `Shelah`: `希拉` → `示拉` | L194 `Eber`: `埃伯` → `希伯` | L195 `Peleg`: `佩莱格` → `法勒` | L196 `Reu`: `魯` → `拉吳` *(2019 NWT `呂吳`)* | L197 `Serug`: `塞魯格` → `西鹿` | L198 `Nahor`: `纳霍尔` → `拿鶴` | L200 `Abraham`: `亚伯拉罕` → `亞伯拉罕` | L201 `Isaac`: `艾萨克` → `以撒` | L203 `Joseph`: `約瑟夫` → `約瑟`
- **Judges, Kings, Prophets & NT/Roman names (L205–L236, 17 rows):**
  - L205 `Othniel`: `奥特尼尔` → `俄陀聶` | L206 `Ehud`: `埃胡德` → `以笏` | L207 `Shamgar`: `沙姆加尔` → `珊迦` | L209 `Gideon`: `吉迪恩` → `基甸` | L210 `Tola`: `托拉` → `陀拉` | L213 `Ibzan`: `伊布讚` → `以比讚` | L214 `Elon`: `伊隆` → `以倫` | L215 `Abdon`: `阿布頓` → `押頓` | L217 `Samuel`: `塞缪尔` → `撒母耳` | L220 `Solomon`: `索洛莫` → `所羅門` | L221 `Malachi`: `玛拉基` → `瑪拉基` | L222 `Ruth`: `露絲` → `路得` | L223 `Ezra`: `艾拉` → `以斯拉` | L228 `joshua2`: `乔舒亚` → `約書亞` | L229 `caleb2`: `凱勒` → `迦勒` | L232 `Claudius`: `克劳迪斯` → `革老丟` *(or `克勞狄烏斯`)* | L234 `jehoiada`: `約何亞達` → `耶何亞達` | L236 `Zerubbabel`: `所罗巴伯（路加福音3：27 ）` → `所羅巴伯（路加福音3:27）`
- **Jacob’s Family & Twelve Tribes (L239–L269, 17 rows):**
  - L239 `Sarah`: `莎拉` → `撒拉` | L242 `Reumah`: `鲁玛` → `利瑪` | L243 `Milcah`: `米尔卡` → `密迦` *(older `米迦`)* | L245 `Ammon`: `Ben-ammi （阿蒙）` → `便亞米（亞捫）` *(untranslated `Ben-ammi`!)* | L246 `Bethuel`: `貝休爾` → `彼土利` | L247 `Rebekah`: `麗貝卡` → `利百加` | L250 `Rachel`: `瑞秋` → `拉結` | L251 `Bilhah`: `比爾哈` → `辟拉` *(older `必拉`)* | L252 `Zilpah`: `齐尔帕` → `悉帕` | L253 `Reuben`: `魯本` → `流便` *(older `呂便`)* | L255 `Levi`: `利瓦伊` → `利未` | L258 `Zebulun`: `澤布倫` → `西布倫` | L259 `Dinah`: `黛娜` → `底拿` | L265 `Benjamin`: `本傑明` → `便雅憫` | L267 `Naphtali`: `萘鞘利` → `拿弗他利` | L269 `Asher`: `阿瑟` → `亞設`
- **Nahor, Esau, Ishmael & Keturah Lines (L270–L313, 41 rows):**
  - L270 `Milcah1`: `烏茲、布兹、凯缪尔、` → `烏斯、布斯、基穆理、` *(older `基母利`)* | L271 `Milcah2`: `切塞德，哈佐，` → `基薛、哈瑣、` | L272 `Milcah3`: `皮尔达什，吉德拉夫` → `必達、益拉` | L273 `Tebah`: `特巴` → `提巴` | L274 `Gaham`: `加汉姆` → `迦含` | L275 `Tahash`: `塔哈什` → `他轄` | L276 `Maacah`: `馬加` → `瑪迦` | L277 `Mahalath`: `玛哈拉特/` → `瑪哈拉/` | L279 `Reuel`: `鲁埃尔` → `流珥` | L280 `Nahath`: `那哈特` → `拿哈` | L281 `Zerah`: `泽拉` → `謝拉` | L283 `Mizzah`: `米扎` → `米撒` | L284 `Adah`: `阿达` → `亞黛` *(older `阿大`)* | L286 `Teman`: `特曼` → `提幔` | L287 `Omar`: `奥马尔` → `阿抹` | L288 `Zepho`: `澤福` → `洗坡` | L289 `Kenaz`: `肯纳兹` → `基納斯` | L291 `Korah_Gatam`: `科拉，加塔姆` → `可拉、迦坦` | L293 `Oholibamah`: `奥霍利巴马` → `奧何利巴瑪` *(older `阿何利巴幔`)* | L294 `Jeush`: `杰什` → `耶烏施` | L295 `Jalam`: `贾拉姆` → `雅蘭` | L296 `Nebaioth`: `尼拜奧特` → `尼拜約` | L297 `Kedar`: `凱達爾` → `基達` | L298 `Mishma`: `米什玛` → `米施瑪` | L299 `Adbeel_Mibsam`: `阿德比爾，米布薩姆` → `亞德別、米比桑` *(older `米比衫`)* | L300 `Dumah_Massa`: `杜馬，馬薩` → `度瑪、瑪撒` *(older `杜瑪`)* | L301 `Hadad`: `哈達德` → `哈達` | L302 `Tema`: `特馬` → `提瑪` | L303 `Jetur`: `杰图尔` → `伊突` *(older `捷突`)* | L304 `Naphish`: `纳菲什` → `拿非施` *(older `拿非什`)* | L305 `Kedemah`: `凯德玛` → `基底瑪` | L306 `Keturah`: `凱圖拉` → `基杜拉` | L307 `Zimran`: `齊姆蘭` → `辛蘭` *(older `洗蘭`)* | L308 `Jokshan`: `約克山` → `約珊` | L309 `Medan`: `曼丹` → `米但` | L310 `Midian`: `米迪安` → `米甸` | L311 `Ishbak`: `伊什巴克` → `伊施巴` | L312 `Shuah`: `舒亞` → `書亞` | L313 `Timna`: `蒂姆納` → `亭納`
- **Table of Nations — Gen 10 (L317–L348, 25 rows):**
  - L317 `Sidon`: `錫頓` → `西頓` | L318 `Heth`: `希斯` → `赫` | L319 `Jebusite`: `耶布斯蒂` → `耶布斯人` | L321 `Girgashite`: `吉加西特` → `革迦撒人` | L322 `Hivite`: `希維特` → `希未人` | L323 `Arkite`: `阿克特` → `亞基人` | L325 `Arvadite`: `阿瓦迪特` → `亞瓦底人` | L326 `Zemarite`: `澤馬里特` → `洗瑪利人` | L327 `Hamathite`: `哈馬蒂特` → `哈馬人` | L329 `Nimrod`: `尼姆羅德` → `寧錄` | L330 `Mizraim`: `米茲拉姆` → `麥西` | L331 `Casluh`: `卡斯魯` → `加斯路希` | L332 `Japheth`: `賈菲斯` → `雅弗` | L335 `Aram`: `阿拉姆` → `阿拉米` *(older `亞蘭`)* | L336 `Elam`: `埃蘭` → `埃蘭` *(matches 2019 NWT Gen 10:22; older `以攔`)* | L337 `Joktan`: `約克坦` → `約坍` | L338 `Almodad`: `阿爾莫達德` → `阿摩大` | L339 `Sheleph`: `謝勒夫` → `沙列` | L340 `Hazarmaveth`: `哈薩馬雷斯` → `哈薩瑪非` | L342 `Hadoram`: `哈多拉姆` → `哈多蘭` | L343 `Uzal`: `烏扎爾` → `烏薩` | L344 `Diklah_Obal`: `迪克拉，奧巴爾` → `底拉、俄巴勒` | L345 `Abimael`: `阿比馬埃爾` → `亞比瑪利` | L346 `Sheba_Ophir`: `謝巴，奧菲爾` → `示巴、俄斐` | L347 `Havilah`: `哈維拉` → `哈腓拉` | L348 `Jobab`: `乔巴布` → `約巴`
- **Cain’s Line (L370–L379, 9 rows):**
  - L370 `Cain`: `凱恩` → `該隱` | L371 `Abel`: `阿貝爾` → `亞伯` | L372 `Irad`: `伊拉德` → `以拿` | L373 `Mehujael`: `梅胡賈爾` → `米戶雅利` | L374 `Methushael`: `梅圖沙爾` → `瑪土撒利` | L375 `Jabal`: `賈巴爾` → `雅八` | L376 `Jubal`: `朱巴爾` → `猶八` | L377 `Zillah`: `齊拉` → `齊拉` *(2019 NWT `齊拉`; older `洗拉` — keep or align)* | L379 `Naamah`: `納馬` → `拿瑪`
- **Kings of Judah & Israel + Prophets (L381–L432, 19 rows):**
  - L381 `Abijah`: `阿比雅（阿比雅）` → `亞比雅（亞比央）` *(duplicated `阿比雅`!)* | L382 `Asa`: `阿薩` → `亞撒` | L389 `Uzziah`: `乌西雅（亞撒利雅）` → `烏西雅（亞撒利雅）` | L391 `Nadab`: `納達布` → `拿答` | L394 `Zimri`: `齐姆里` → `心利` | L395 `OmriTibni`: `Omri同Tibni喺一齐` → `暗利同提比尼共同執政` | L396 `Omri`: `Omri （單獨）` → `暗利（單獨執政）` | L400 `Jehoahaz2`: `热瓦哈兹` → `約哈斯` | L401 `JehoahazJehoash`: `约哈斯同约阿施` → `約哈斯同約阿施` | L402 `Jehoash2`: `約阿施（獨自一人）` → `約阿施（單獨執政）` | L407 `Amos`: `阿莫斯` → `阿摩司` | L408 `Joel`: `乔尔` → `約珥` | L413 `Amon`: `阿蒙` → `亞們` | L420 `Shallum`: `沙勒姆` → `沙龍` | L421 `Menahem`: `梅纳赫姆` → `米拿現` | L422 `Pekahiah`: `佩卡希亚` → `比加轄` | L423 `Pekah`: `佩卡` → `比加` | L424 `Hoshea`: `霍謝` → `何細亞` | L432 `Daniel`: `丹尼尔` → `但以理`

---

## 4. Era Markers (`B.C.E.`/`C.E.`), `c.`/Verse Markers & JW NWT Consistency (25 Rows)

Verified against `jw.org` Traditional Chinese NWT (including Appendix B9 Daniel 2 chart):

- **Era markers (`公元前` / `公元`)**:
  - `L5 BCE`: `B.C.E.` → **`公元前`**
  - `L6 CE`: `C.E.` → **`公元`**
  - `L462 70CE`: `70 C.E.` → **`公元70年`**
  - `L108 Ptolemy`: `托勒密c 100–c. 170 C.E.` → **`托勒密 約公元100-170年`** (also fixes broken `c ` / `c.`)
- **Circa (`c.`) & verse (`(v5)`) / Watchtower (`(w20 May)`) markers**:
  - `L159 xia-dynasty2`: `c . 2070 – c 。公元前 1600 年 ;時代先係西周時期暗示` → **`約公元前2070-1600年；該時代最早見於西周時期記載`**
  - `L173 francia`: `c . 481/509 – 843, 梅羅文人到 751, 之後係卡羅林人` → **`約481/509–843年，墨洛溫王朝至751年，其後為加洛林王朝`**
  - `L86 king_north`: `( v5 )`, `( v10 )`, `( v18,19 )`, `( v20 )`, `( v21-24 )` → **`（第5節）`** etc. (matching L88, or compact `（5節）`), plus NWT `安提阿古三世` / `提比略` (`L86` currently `安條克三世`).
  - `L92 king_north2`: `（v28）`..`（v31a）` → **`（第28節）`**, **`（第29節）`**, **`（第30節下）`**, **`（第31節上）`** (or compact `（28節）`..`（31節上）`), plus `威廉一世皇帝`.
  - `L95 king_north5`: `俄羅斯自2017年以來（ w20 May ）` → **`俄羅斯自2017年起（《守望台》2020年5月號）`** *(or JW index `（守20.05）`)*.
  - `L135 peace_security`: `「和平同安全！」 （帖撒羅尼迦前書5:3，呢個係其中一個可能性， QfR 26/2，25/11）` → **`「平安穩妥！」（帖撒羅尼迦前書5:3，呢個係其中一個可能性，《讀者來函》26/2, 25/11）`** (1 Thess 5:3 NWT: `平安穩妥`!).
- **JW Traditional Chinese NWT terminology**:
  - `L12 Deluge`: `洪水` → **`大洪水`**
  - `L57 69weeks3`: `開始服侍（路加福音3：1,21）` → **`開始傳道（路加福音3:1, 21）`** (`服侍` → `傳道`, matching NWT Luke 3:23 & `L25`)
  - `L59 cornelius`: `哥尼流在公元36年70周結束時受洗（但以理書9：24）。` → **`哥尼流喺公元36年70個七結束時受浸（但以理書9:24）`** (`受洗` → **`受浸`**)
  - `L64 septuagint`: `七十士譯本LXX翻譯` → **`《七十子譯本》（LXX）譯成`**
  - `L87, L89, L91` (`king_north1`, `king_south1`, `king_south3`): `北方之王` / `南方之王` → **`北方王`** / **`南方王`** (matching Watchtower 2020 May & L163)
  - `L96 time_of_end`: `末世（提摩太后書3：1）` → **`末後的日子（提摩太後書3:1）`** + Simplified `后` → `後`
  - `L97 time_of_end2`: `最後幾日` → **`最後的日子`** *(or `末後的日子`)*
  - `L136 gog_of_magog`: `瑪各歌革的攻擊` → **`瑪歌革地的歌革發動攻擊`** (Ezekiel 38:2 NWT)
  - `L137 sheep_goat`: `將綿羊和山羊分開` → `將綿羊同山羊分開` (`地上的居民受審判，把綿羊同山羊分開（馬太福音25:31-33）` — note NWT Matt 25:32 uses `綿羊` and `山羊`, minor polish)
  - `L141 great_crowd`: `一眾人群捱過阿瑪吉多頓` → **`大群人渡過哈米吉多頓`** (`大群人` + `哈米吉多頓`)
  - `L179 tribulation`: `大災難` → **`大患難`** (Matt 24:21; Rev 7:14 NWT) + colons `13:19`, `12:1`, `24:21, 22`
  - `L190 Noah` (`checked=True`): `諾亞` → **`挪亞`** (verified on `jw.org` Traditional Chinese NWT!)
  - `L320 Amorite`: `阿摩利人` → **`亞摩利人`** (Gen 10:16 NWT)

---

## 5. Simplified Chinese (`簡體`) Characters, Word Splits & Typography (58 Rows)

Even outside the mistranslated rows above, **58 additional active rows** require conversion from Simplified Chinese to Traditional Chinese, fixing mid-word line breaks in Daniel 2, normalizing fullwidth/spaced scripture punctuation, or correcting English date order:

- **Daniel 2 block (L435–L455 — all 21 rows in Simplified Chinese, 17 remaining here after L444/L445/L449/L451):**
  - L435–439: `但以理书` → **`但以理書`**
  - L440–443: `巴比伦`, `米底亚－波斯`, `希腊`, `罗马` → **`巴比倫`**, **`米底亞－波斯`**, **`希臘`**, **`羅馬`**
  - L446 & L453 (`daniel2_2`, `daniel2_9`): `摧毁耶路撒冷` → **`摧毀耶路撒冷`**
  - L447 (`daniel2_3`): `征服巴比伦` → **`征服巴比倫`**
  - L448–449 (`daniel2_4`, `daniel2_5`): `居鲁士下旨让犹` / `太人返回耶路撒冷` → **`居魯士下旨讓猶太人`** / **`返回耶路撒冷`** (fixes mid-word split `猶｜太人`!)
  - L450–451 (`daniel2_6`, `daniel2_7`): `亚历山大` / `大帝征服波斯` → **`亞歷山大大帝`** / **`征服波斯`** (fixes split `亞歷山大｜大帝`!)
  - L452 (`daniel2_8`): `开始统治以色列` → **`開始統治以色列`**
  - L454 (`daniel2_10`): `第一次世界大战期间，` → **`第一次世界大戰期間，`**
  - L455 (`daniel2_11`): `英美世界霸权崛起` → **`英美世界霸權崛起`**
- **Other Simplified Chinese rows (28 rows):**
  - L33 `joshua`: `110岁` → `110歲`
  - L35 `missionary1`: `约翰·马可` → `約翰·馬可`
  - L36 `circumcision`: `割礼` → `割禮`
  - L40 `rome1`: `罗马` → `羅馬`
  - L44 `event_destruction_samaria`: `撒玛利亚` → `撒馬利亞`
  - L48 `event_destruction_jerusalem2`: `罗马`, `提图斯` → `羅馬`, `提圖斯`
  - L51 `vulgate`: `杰罗姆（ Jerome ）` → `耶柔米（Jerome）` *(or `傑羅姆`)*
  - L52 `gutenberg`: `古腾堡` → `古騰堡`
  - L98 `suryavarman2`: `苏里亚跋摩二世` → `蘇利耶跋摩二世`
  - L100 `babel`: `巴别塔` → `巴別塔` (`別` U+5225)
  - L105 `rosetta`: `罗塞塔石碑` → `羅塞塔石碑`
  - L106 `Herodotus`: `希罗多德` → `希羅多德`
  - L107 `Aristotle`: `亚里士多德384–公元前322年` → `亞里士多德 公元前384-322年` (also fixes backwards `384–公元前322年`!)
  - L110 `Plato`: `柏拉图` → `柏拉圖`
  - L111 `Socrates`: `苏格拉底` → `蘇格拉底`
  - L113 `Cicero`: `西塞罗` → `西塞羅`
  - L127 `wu-zhou`: `690-705吴周` → `690-705 武周` (Simplified `吴` → **`武周`**, Empress Wu Zetian's dynasty!)
  - L205 `Othniel`..L422 `Pekahiah` (already listed in §3C)
  - L503 `nicaea1`: `第一届` → `第一屆`
- **Punctuation, spacing, date order & minor polish (13 rows):**
  - L24 `69weeks2`: `彌賽亞69周–但以理書9：25` → `彌賽亞到來有69個七——但以理書9:25`
  - L27 `exile`: `25：11` → `25:11`
  - L28 `exile2`: `流亡` → `被擄` *(or keep `流亡`)*
  - L56 `king_james`: `欽定版聖經1611` → `英王欽定本聖經 1611` *(optional polish)*
  - L80, L82, L84, L85, L94, L134, L464, L465: normalize fullwidth `：` and stray spaces inside scripture references (`出埃及記2:15`, `創世記37:2`, `但以理書11:3`, `但以理書11:2`, `但以理書11:32-39, 40b, 41`, `啟示錄17:3, 15-18; 18:9, 10`, `啟示錄12:9`, `使徒行傳7:6`)
  - L156 `life-expectancy`: `壽命 75 歲` → `預期壽命75年`
  - L161 `tres_zapotes`: `9 月 3 日，公元前 32 年。` → `公元前32年9月3日` (fixes backwards English date order)
  - L314 `life-expectancy2`: `( 詩篇 90 : 10 )` → `（詩篇90:10）`
  - L507 `ming-dynasty_c`: `中國帝國嘅明朝` → `中國明朝` *(or `明朝`)*

---

## Questions Before Applying Changes

1. **YUE-1: Written Cantonese (`嘅` / `喺` / `咗` / `同`) vs. Standard Traditional Chinese (`的` / `在` / `了` / `與`)?** Currently `dictionary_yue.csv` mixes ~35 Cantonese rows (`嘅`, `喺`, `咗`, `同`) with ~320 Standard Chinese rows and 91 Simplified Chinese rows, while `jw.org`’s Cantonese section (`中文繁體（廣東話）`) uses Standard Traditional Chinese text for the Bible and study publications. Should we preserve natural Cantonese (`嘅`, `喺`, `咗`, `同`) in prose/explanations while converting all Simplified Chinese to Traditional and using JW Traditional Chinese NWT scripture/name forms (matching the `gemini` column's approach), or standardize the entire file to Standard Traditional Chinese?
2. **YUE-2: Apply all unambiguous fixes (cuneiform parity on `ur3` L151 and `hammurabi` L152, duplicate `迨`/`南北朝`, `Barak` L208, `tang-dynasty1_c` `柄腳` → `唐`, `yuan-dynasty_c` `文` → `元朝`, Cantonese/Google hallucinations like `阿屎忽` / `希西屋企` / `耶弗佢` / `佢拉` / `圖巴犬` / `火腿` / `工作` / `好多`, 21 footnotes, and Simplified → Traditional conversion)?**
3. **YUE-3: Traditional Chinese NWT edition preference (`2019` vs. earlier edition)?** On `jw.org`, the current Traditional Chinese NWT uses `流便` (L253), `密迦` (L243), `以笏` (L206), `辟拉` (L251), `基穆理` (L270), `亞黛` (L284), `奧何利巴瑪` (L293), `米比桑` (L299), `度瑪` (L300), `伊突` (L303), `拿非施` (L304), `辛蘭` (L307), `埃蘭` (L336), `阿拉米` (L335), and `杜巴該隱` (L378), whereas earlier Chinese NWT editions (and `dictionary_zh.csv`) use `呂便`, `米迦`, `以戶`, `必拉`, `基母利`, `阿大`, `阿何利巴幔`, `米比衫`, `杜瑪`, `捷突`, `拿非什`, `洗蘭`, `以攔`, `亞蘭`, and `土八該隱`. Should we standardize all biblical names to the current `jw.org` Traditional Chinese NWT (2019) spellings?
4. **YUE-4: Era, circa, verse & Watchtower citation formatting?** Should we standardize `B.C.E.`/`C.E.` (L5, L6, L75, L108, L148, L462) to **`公元前` / `公元`**, `c.` to **`約`**, verse markers `(v5)`/`(v30b)`/`(v31a)` to **`（第5節）`** / **`（第30節下）`** (or compact `（5節）` / `（30節下）`), and `(w20 May)` (L95) to **`（《守望台》2020年5月號）`** (or JW index **`（守20.05）`**)?
