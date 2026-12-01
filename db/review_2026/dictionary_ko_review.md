# Audit & Proposed Fixes for `db/dictionary_ko.csv` (Branch `6.12`)

## Applied Status (2026-12-01, branch `6.12`)
- **Applied:** 128 active rows updated in `text` column; `deprecated` rows untouched.
- **Confirmed conventions:**
  - Standardized to **JW Korean NWT** (`하느님`, `재판관기`, `계시록`, `이집트`, `바빌론`, `바스맛`, `레위`, `기원전`/`기원`).
  - Standardized circa (`c.`, `ㄷ.`, `다.`, `기음.`) to `~경` and verse markers `(v5)` → `(5절)` (`(30절 하)`, `(31절 상)`).
  - Preserved intentional Korean SOV layout (`became_king` empty + `age_kings = 세에 왕이 됨`).

## Summary of Findings

Out of 539 active translatable rows in [dictionary_ko.csv](../dictionary_ko.csv), 120 are marked `checked=True`. The remaining unchecked rows contain some of the most severe Google Translate blunders in the entire repository — including literal food/dictionary-gloss/word-split errors — affecting **~100 active rows**:

| Issue Category | Affected Active Rows | Examples |
|---|---:|---|
| **Hall-of-fame Google Translate blunders** | 15 | **`Ham` → `햄`** (ham/pork meat instead of `함`!); **`Basemath` → `기초·수학`** ("Basic · Mathematics" — split `Base`+`math` instead of `바스맛`!); **`Levi` → `남자 이름`** ("Male Name" instead of `레위`!); **`Vandals` → `파괴자`** ("Destroyers" instead of `반달족`!); **`day` → `낮`** ("daytime" instead of `일`); **`Arameans` → `아람어`** ("Aramaic language"!); **`w20 May` → `(5월 20일)`** ("May 20th"!); **`Gonghe` → `공허섭정`** ("Emptiness Regency" instead of `공화 섭정`!); **`c.` → `ㄷ.` / `다.` / `기음.`** (phonetic/musical C note!); **`daniel2_11` → `등장하다 등장하다`** (duplicated verb!) |
| **Dropped content & missing years/scriptures** | 6 | `maya_calendar` (L158): **dropped year `3114`** and wrote `기원전` twice; `Barak` (L208): **dropped Deborah & Jael**; `jehovahs_witnesses` (L66): **dropped `(이사야 43:10, 12)`**; `new_world_translation1` (L68): **dropped Jehovah's name clause**; `new_world_translation2` (L69): **dropped digital/online clause**; `pdf_subject` (L4): truncated |
| **Broken Chinese dynasties & era/circa/verse markers** | 34 | `Southern Song` → `송나라 남쪽` (`남송`), `Northern Song` → `송나라 북쪽` (`북송`), `Western Xia` → `하왕조 서쪽` (`서하`), `Western/Eastern Zhou` → `서부 저우`/`저우 동부` (`서주`/`동주`), `Western/Eastern Han` → `서부 한`/`한 동부` (`전한`/`후한` or `서한`/`동한`), `중국의 Xia 왕조` (`중국의 하나라`), `우저우` (`무주`), `16개 왕국` (`오호십육국`); untranslated `B.C.E.`/`CE` (L124, L125, L173, L467, L469, L470), `c.` (L35–41, L51, L75–78, L106–121, L148, L159, L166, L171, L173), `(v5)`/`(v28)` (L86, L92) |
| **Stray particles, English transliterations & JW Korean NWT consistency** | ~45 | Stray particles on names: `돌라와` (`돌라`), `입산과` (`입산`), `에스라가` (`에스라`), `에스더가` (`에스더`); English names: `조셉` (`요셉`), `레이첼` (`라헬`), `애셔` (`아셀`), `주디스?` (`유딧?`), `카인` (`가인`), `팀 나` (`딤나`), `기르가스테`/`아르카이트`/`신나이트`/`아르바디테`/`제마라이트`; typo `하살마렛` → `하살마웻`; Latin `Dionysius Exiguus`, `al-Khwarizmi`, `Al-Azhar University`, `Trịnh`/`Nguyễn`; JW Korean NWT `하느님` (not `하나님`), `재판관기` (not `사사기`), `계시록`, `이집트`, `바빌론` |

---

## 1. Severe Google Translate Blunders & Dropped Content

| Line | Key | English | Current `text` | Proposed Fix | Issue |
|---:|---|---|---|---|---|
| 4 | `pdf_subject` | Timeline of human history from 4000 BCE to present | `인류의 타임라인` | `기원전 4000년부터 현재까지의 인류 역사 연대표` | Truncated |
| 9 | `day` | day | `낮` | `일` | `낮` = "daytime" (opposite of night), not unit `일` (matching L10 `일`) |
| 48 | `event_destruction_jerusalem2` | Destruction of Jerusalem 70 C.E. by Rome under Titus | `70년 티투스 휘하의 로마에 의해 예루살렘을 멸망` | `기원 70년 티투스 휘하의 로마에 의해 예루살렘 멸망` | Ungrammatical object particle `예루살렘을 멸망` |
| 66 | `jehovahs_witnesses` | The Bible Students adopt a new name – Jehovah’s Witnesses (Isaiah 43:10, 12) in Columbus, Ohio, 1931 | `1931년 오하이오주 콜럼버스에서 성경 연구생들은 여호와의 증인이라는 새로운 이름 채택` | `1931년 오하이오주 콜럼버스에서 성경 연구생들이 여호와의 증인이라는 새 이름 채택(이사야 43:10, 12)` | **Dropped `(이사야 43:10, 12)`** (note: `include scripture`) |
| 68 | `new_world_translation1` | “New World Translation of the Holy Scriptures” released in Manchester, England on June 18, 1960, reintroduces the name Jehovah in many parts of the Bible | `1960년 6월 18일 영국 맨체스터에서 “신세계역 성경” 발표` | `1960년 6월 18일 영국 맨체스터에서 “신세계역 성경” 발표, 성경 여러 곳에 여호와라는 이름을 복원` | **Dropped Jehovah's name clause** (note: `hightlight reintroduction of Jehovah's name`) |
| 69 | `new_world_translation2` | Revised “New World Translation of the Holy Scriptures” released at annual meeting 2013, optimized to be used digitally and online | `2013년 연례 총회에서 개정판 “신세계역 성경”이 발표` | `2013년 연례 총회에서 디지털 및 온라인 사용에 최적화된 개정판 “신세계역 성경” 발표` | **Dropped digital/online clause** |
| 76 | `buddha2` | Buddha alternatively c. 480-400 B.C.E. | `대안으로 부처님 c. 기원전 480년~400년` | `붓다(다른 연대설) 기원전 480~400년경` | Awkward `대안으로 부처님` + `c.` |
| 95 | `king_north5` | Russia since 2017 (w20 May) | `2017년 이후 러시아 (5월 20일)` | `2017년 이후 러시아(파20 5월)` *(or `(w20 5월)`)* | Turned `(w20 May)` into **"May 20th"** (`5월 20일`)! |
| 129 | `gonghe` | Gonghe Regency 841-828 BC | `공허섭정(기원전 841-828년)` | `공화 섭정(기원전 841~828년)` | **`공허`** = "emptiness/void" (`空虛`) instead of `공화` (`共和`)! |
| 142 | `world_population` | World population in billions in the last 2000 years | `지난 2000년간 수십억의 세계 인구` | `지난 2000년간의 세계 인구(10억 명 단위)` | `수십억의` = "several billion" instead of "in billions" |
| 158 | `maya_calendar` | Calculated beginning of Maya calendar August 11, 3114 B.C.E. | `Maya Calendar의 시작 계산 기원전 8 월 11 일 기원전.` | `마야 달력의 계산된 시작일: 기원전 3114년 8월 11일` | **Dropped year `3114`**, duplicated `기원전`, untranslated `Maya Calendar` |
| 159 | `xia-dynasty2` | c. 2070 – c. 1600 BC; Era first alluded during the Western Zhou period | `기음. 2070 - c. 기원전 1600 년, 서부 Zhou 기간 동안 가장 초기의 언급` | `기원전 2070년경~1600년경; 서주 시대에 처음 언급된 시대` | **`기음.`** (phonetic/musical term for `c.`), `서부 Zhou` |
| 173 | `francia` | c. 481/509 – 843, Merovingian till 751, then Carolingian | `기음. 481/509 – 843 C.E., 메로빙거 왕조는 751년까지, 이후 카롤링거 왕조` | `기원 481/509년경~843년, 751년까지 메로빙거 왕조, 이후 카롤링거 왕조` | **`기음.`** + Latin `C.E.` |
| 208 | `Barak` | Barak, Deborah, Jael | `바락` | `바락, 드보라, 야엘` | **Dropped Deborah and Jael** |
| 255 | `Levi` | Levi | `남자 이름` | `레위` | Translated **Levi** as dictionary gloss **"Male Name"**! |
| 278 | `Basemath` | Basemath | `기초·수학` | `바스맛` | Split **Base+math** into **"Basic · Mathematics"**! |
| 315 | `Ham` | Ham | `햄` | `함` | Translated **Ham** as **pork ham (`햄`)**! |
| 351 | `Aram_fn` | 3) Arameans: Hosea 12:12 | `3) 아람어: 호세아 12:12` | `3) 아람 사람: 호세아 12:12` | **`아람어`** = "Aramaic language" instead of Arameans! |
| 455 | `daniel2_11` | Anglo-American World Power | `영미 세계 강국이 등장하다 등장하다` | `영미 세계 강국이` *(pairs with L456 `등장하다`)* | **Duplicated verb `등장하다 등장하다`**! |
| 539 | `vandals_c` | Vandals | `파괴자` | `반달족` | **`파괴자`** = "Destroyers" instead of Vandal tribe! |

---

## 2. Broken Chinese Dynasties, Untranslated Latin & Era/Circa/Verse Markers

| Line | Key | English | Current `text` | Proposed Fix | Issue |
|---:|---|---|---|---|---|
| 35–41, 51, 75, 77–78, 120–121, 148, 166, 171 | `missionary1`–`rome2`, `vulgate`, `buddha`, `mohammed`, `confucius`, `shang-dynasty`, `western-zhou`, `Teotihuacan`, `argenteus`, `aleppo_codex` | *(various with `c.`)* | Latin `c.` (e.g., `c. 47년~48년`, `c. 기원전 1600-1046년`) | Standard Korean `~경` (e.g., `기원 47~48년경`, `기원전 1600~1046년경`) | Untranslated `c.` |
| 106, 108–112, 114–116 | `Herodotus`, `Ptolemy`, `Pythagoras`, `Plato`, `Socrates`, `Josephus`, `lachish_letters`, `lachish_reliefs`, `mesha_stele` | *(various with `c.`)* | **`ㄷ.`**, **`다.`**, **`c`** (e.g. `헤로도토스 ㄷ. 484 – 다. 기원전 425년`) | Standard Korean `~경` (e.g. `헤로도토스 기원전 484년경~425년경, 『역사』 집필`) | Garbled `c.` → Hangul `ㄷ.`/`다.` |
| 86, 92 | `king_north`, `king_north2` | *(with `(v5)`, `(v28)`...)* | `(v5)`, `(v28)`, `(v29)`, `(v30b)`, `(v31a)` | `(5절)`, `(28절)`, `(29절)`, `(30절 하)`, `(31절 상)` | Untranslated English `v` |
| 124 | `three-kingdoms` | Three kingdoms 220-280 CE | `삼국시대 220-280 CE` | `삼국 시대 기원 220~280년` | Latin `CE` |
| 125 | `sixteen-kingdoms` | Sixteen kingdoms 304-439 CE | `16개 왕국 304-439 CE` | `오호십육국 기원 304~439년` | Latin `CE` + literal `16개 왕국` |
| 127 | `wu-zhou` | 690-705 Wu Zhou | `690-705 우저우` | `690~705 무주` | Pinyin `우저우` instead of Korean Sino-Korean `무주` |
| 149 | `Dionysius_Exiguus` | Dionysius Exiguus, inventor of Anno Domini | `Anno Domini의 발명가인 Dionysius Exiguus` | `서기(Anno Domini) 기원법의 창시자 디오니시우스 엑시구스` | Untranslated Latin |
| 153 | `Al-Khwarizmi` | al-Khwarizmi writes Al-Jabr (Algebra) | `al-Khwarizmi는 Al-Jabr(대수학)을 씁니다.` | `알콰리즈미, 알자브르(Al-Jabr, 대수학) 저술` | Untranslated Latin |
| 154 | `al-azhar` | Al-Azhar University is established in Cairo | `Al-Azhar University가 카이로에 설립됨` | `카이로에 알아즈하르 대학교 설립` | Untranslated English |
| 160 | `xia-dynasty2_c` | Xia dynasty in China | `중국의 Xia 왕조` | `중국의 하나라` | Untranslated `Xia` |
| 467 | `430years` | 1943 – 1513 B.C.E. | `1943 - 1513 B.C.E.` | `기원전 1943~1513년` | Untranslated `B.C.E.` |
| 469 | `northern-dynasties` | 368-581 CE | `368-581 CE` | `기원 368~581년` | Untranslated `CE` |
| 470 | `southern-dynasties` | 420-589 CE | `420-589 CE` | `기원 420~589년` | Untranslated `CE` |
| 506 | `qing-dynasty_c` | Qing dynasty | `청왕조` | `청나라` | Consistent with `상나라`/`당나라`/`원나라`/`명나라`/`수나라` |
| 509 | `southern-song_c` | Southern Song | `송나라 남쪽` | `남송` | Literal "south of Song" |
| 510 | `northern-song_c` | Northern Song | `송나라 북쪽` | `북송` | Literal "north of Song" |
| 511 | `western-xia_c` | Western Xia | `하왕조 서쪽` | `서하` | Literal "west of Xia" |
| 516 | `western-zhou_c` | Western Zhou | `서부 저우` | `서주` | English Pinyin |
| 517 | `eastern-zhou_c` | Eastern Zhou | `저우 동부` | `동주` | English Pinyin |
| 518 | `western-han_c` | Western Han | `서부 한` | `서한` *(or `전한`)* | Literal |
| 519 | `eastern-han_c` | Eastern Han | `한 동부` | `동한` *(or `후한`)* | Literal |
| 522 | `northern-dynasties_c` | Northern dynasties | `북부 왕조` | `북조` | Standard Korean historical term |
| 523 | `southern-dynasties_c` | Southern dynasties | `남부 왕조` | `남조` | Standard Korean historical term |
| 537 | `revival_le_dynasty_c` | Trịnh lords and Nguyễn lords | `Trịnh 영주와 Nguyễn 영주` | `찐 가와 응우옌 가` | Untranslated Vietnamese Latin |

---

## 3. Stray Particles, Biblical Names & JW Korean NWT Standardization

| Line | Key | Current `text` | Proposed Fix | Issue |
|---:|---|---|---|---|
| 45 | `event_destruction_jerusalem1` | `... 바벨론에 의해 ...` | `... 바빌론에 의해 ...` | JW Korean NWT uses `바빌론` (matching L134, L440, L447) |
| 49 | `event_1914` | `... 하나님의 왕국이 ...` | `1914년 나라들의 때의 끝(누가 21:24), 하느님의 왕국이 하늘에서 통치 시작` | JW Korean NWT uses **`하느님`** (matching L140), never `하나님` |
| 80 | `moses_escape` | `... 모세는 애굽에서 탈출 ...` | `기원전 1553년 모세가 이집트에서 도망함 – 출애굽기 2:15, 사도행전 7:23` | JW Korean NWT uses `이집트` (matching L42, L81, L162) |
| 139 | `armageddon` | `아마겟돈 전쟁 (요한계시록 16:14, 16; ...)` | `아마겟돈 전쟁(계시록 16:14, 16; 이사야 13:9; 베드로 후서 3:12)` | JW Korean NWT book title: `계시록` |
| 162 | `joseph_jacob_reunited` | `조셉과 야곱은 이집트에서 재결합했다 - 1728 년 기원전. (창 45:11; 47 : 9)` | `요셉과 야곱이 이집트에서 재회함 – 기원전 1728년(창세기 45:11; 47:9)` | English `조셉` → `요셉`; backwards `1728 년 기원전.`; stray spaces |
| 163–165 | `king_south_light_c`, `king_north_light_c`, `daniel2_iron_c` | `다니엘 11 장에서 남쪽 왕`, `다니엘 11에서 북쪽 왕`, `다니엘 2의 철 다리` | `다니엘 11장의 남방 왕`, `다니엘 11장의 북방 왕`, `다니엘 2장의 철 다리` | Awkward calques (`에서`, `의`); match `남방 왕`/`북방 왕` (L87, L89) |
| 185 | `Mahalalel` | `마할랄레엘(마할랄레엘)` | `마할랄렐(마할랄레엘)` | Collapsed both forms into identical `마할랄레엘` |
| 210, 213, 223, 225 | `Tola`, `Ibzan`, `Ezra`, `Esther` | `돌라와`, `입산과`, `에스라가`, `에스더가` | `돌라`, `입산`, `에스라`, `에스더` | **Stray Korean particles (`와`, `과`, `가`)** attached to standalone names! |
| 221, 222, 224, 226 | `Malachi`, `Ruth`, `Nehemiah`, `Job` | `말라기서`, `룻기`, `느헤미야서`, `욥기` | `말라기`, `룻`, `느헤미야`, `욥` | Person bars, not book titles (compare `에스라`, `에스더`, `학개`) |
| 250 | `Rachel` | `레이첼` | `라헬` | English pronunciation → Korean Bible `라헬` |
| 264 | `Ephraim` | `그리고 에브라임)` | `및 에브라임)` *(or `와 에브라임)`)* | Literal `그리고` inside `(므낫세 ... 에브라임)` |
| 269 | `Asher` | `애셔` | `아셀` | English pronunciation → Korean Bible `아셀` |
| 270–305 | Terah/Esau/Ishmael names | English transliterations (`케무엘`, `헤세드`, `필다쉬, 지들라프`, `테바`, `타하쉬`, `샤마`, `미자`, `제포`, `케나즈`, `잘람`, `케달`, `미슈마`, `아드벨`, `하다드`, `테마`, `제투르`, `나피쉬`) | Korean Bible/NWT (`그무엘`, `게셋`, `빌다스, 이들랍`, `데바`, `다하스`, `삼마`, `미사`, `스보`, `그나스`, `얄람`, `게달`, `미스마`, `앗브엘`, `하닷`, `데마`, `여두르`, `나비스`) | Standard Korean Bible forms |
| 313 | `Timna` | `팀 나` | `딤나` | Stray space + English pronunciation |
| 316 | `Canaan` | `가나안 땅` | `가나안` | Person name (son of Ham), not "Land of Canaan" |
| 321, 323–326 | Canaanite tribes | `기르가스테`, `아르카이트`, `신나이트`, `아르바디테`, `제마라이트` | `기르가스 사람`, `아르가 사람`, `신 사람`, `아르왓 사람`, `스마르 사람` | Raw English `-ite` transliterations |
| 331, 334, 337, 339, 340, 343, 344 | `Casluh`, `Lud`, `Joktan`, `Sheleph`, `Hazarmaveth`, `Uzal`, `Diklah_Obal` | `카슬루`, `루드`, `욕탄`, `셀레프`, **`하살마렛`** (typo!), `우잘`, `디클라, 오발` | `가슬루힘`, `룻`, `욕단`, `셀렙`, `하살마웻`, `우살`, `디글라, 오발` | Typo `하살마렛` + English transliterations |
| 349, 357, 368 | `Ham_fn`, `Moab_fn`, `Amorite_fn` | `1) 애굽인`, `9) 모압:`, `사사기 6:10` | `1) 이집트인: 시편 105:23`, `9) 모압 사람: 신명기 23:3, 4`, `19) 아모리 족속: 재판관기 6:10` | JW Korean NWT `이집트인`, `재판관기`, demonym `모압 사람` |
| 365, 370, 372, 373, 377 | `Judith`, `Cain`, `Irad`, `Mehujael`, `Zillah` | `주디스?`, `카인`, `이라드`, `메후야엘`, `질라` | `유딧?`, `가인`, `이랏`, `므후야엘`, `실라` | English transliterations → Korean Bible |
| 464 | `7times` | `요한 계시록 12:9` | `계시록 12:9` | JW Korean NWT book title |

*(Note: L19 `age_kings` = `세에 왕이 됨` + L50 `became_king` = blank is intentional Korean SOV layout — keep untouched!)*
