# Audit & Proposed Fixes for `db/dictionary_zh.csv` (Branch `6.12`)

## Applied Status (2026-12-01, branch `6.12`)
- **Applied:** 161 active rows updated in `text` column; `deprecated` rows untouched.
- **Confirmed conventions:**
  - Standardized to **JW Simplified Chinese NWT** (`上帝的王国`, `受浸`, `大群人`, `士师时代`, `启示录`, `吕便`, `西弗月`, `列王纪上`, `北方王`/`南方王`).
  - Standardized circa (`c.`/`C.`/`c。`/`C。`) to `约`, compact verse markers `(v5)` → `（5节）` (`（30节下）`, `（31节上）`), and kept compact dynasty box labels (`西汉`, `东汉`, `南宋`, `北宋`, `南朝`, `北朝`).
  - Preserved intentional Chinese layout (`became_king` empty + `age_kings = 岁即位`).

## Summary of Findings

Only 61 of 539 active translatable rows in [dictionary_zh.csv](../dictionary_zh.csv) are marked `checked=True`, and 175 rows are raw Google Translate outputs. As a result, **~140 active rows** contain severe Google Translate blunders, reversed/merged biblical names, literal translations of Chinese dynasties *into* Chinese, untranslated `c.`/`CE`/`(v5)`, and non-biblical secular transliterations:

| Issue Category | Affected Active Rows | Examples |
|---|---:|---|
| **Hall-of-fame Google Translate blunders** | 22 | **`Ham` → `火腿`** ("pork ham"!); **`Lot` → `很多`** ("a lot / many"!); **`Medan` → `媒体`** ("the media"!); **`Dan` → `担`** ("carry on a pole"!); **`Time of the judges` → `评委时间`** ("contest jury time"!); **`Oxyrhynchus Papyri` → `尖嘴草属纸莎草`** (botanical/fish genus!); **`Vandals` → `破坏者`** ("destroyers"!); **`Three kingdoms` → `三个王国`** (instead of `三国`!); **`Wu Zhou` → `吴洲`** (instead of `武周`!); **`w20 May` → `（5 月 20 日）`** ("May 20th"!); **`Septuagint LXX translated` → `七十士译本七十士译本`** (duplicated, dropped "translated"!); **`Last days` → `最后一天`** ("the last single day"!); **`Era first alluded during Western Zhou` → `时代首先暗示了西部时期`** (dropped `周`!); **`Jesus service` → `侍奉耶稣`** ("serving Jesus"!); **`Cornelius baptized` → `施洗`** (active: "baptized someone"!) |
| **Untranslated Latin, broken `c.`/`(v5)`/`CE` & word order** | 40 | `ishbak`, `Timna`, `Maya日历`, `Silvanus`, `B.C.E`, `CE` (L124, L125, L469), `c.` / `C.` / `c。` / `C。` across 25+ rows, `(v5)`/`(v11, 12)`/`(v28)` in L86/L88/L92; backwards `384 – 322 公元前` (L107, L113, L129), `9月3日，公元前32年` (L161), dropped `公元前` before 1943 in L467; scrambled `《历史》写道，公元前 425 年` (L106); truncated L180 |
| **Secular/reversed biblical names & Canaanite `-ite` tribes** | ~75 | `丹尼尔` (`但以理书`), `塞缪尔` (`撒母耳`), `索洛莫` (`所罗门`), `约瑟夫` (`约瑟`), `雅各布` (`雅各`), `莎拉` (`撒拉`), `丽贝卡` (`利百加`), `雷切尔` (`拉结`), `鲁本` (`吕便`), `西蒙` (`西缅`), `列维` (`利未`), `黛娜` (`底拿`), `本杰明` (`便雅悯`), `亚瑟` (`亚设` — "King Arthur"!), `库什` (`古实`), `宁罗德` (`宁录`), `阿舒尔` (`亚述`), `朱迪思？` (`犹滴？`); **dropped Deborah & Jael** in `Barak` (L208); **reversed/merged pairs** `吉拉夫·皮尔达什` (`必达、益拉`), `米布萨姆·阿德贝尔` (`亚德别、米比衫`), `马萨杜马` (`杜玛、玛撒`), `迪克拉·奥巴尔` (`底拉、俄巴勒`); raw `-ite` tribes (`吉尔迦什特`, `希维特`, `阿尔凯特`, `赛尼特`, `阿瓦迪特`, `洗玛利特`) |
| **Historical & JW Chinese NWT polish** | ~15 | `勒王朝` → `黎朝` (L536); `梵蒂冈法典` → `梵蒂冈抄本` (L72); `经典时期` → `古典时期` (L146); `列王记上` → `列王纪上` (L23); `神的国度` → `上帝的王国` (L49); `受洗` → `受浸` (L15, L59); `一大群人` → `大群人` (L141); `北方之王`/`南方之王` → `北方王`/`南方王` |

---

## 1. Severe Google Translate Blunders & Broken Sentences

| Line | Key | English | Current `text` | Proposed Fix | Issue |
|---:|---|---|---|---|---|
| 3 | `pdf_title` | 6,000 Years of Human History — A Timeline | `6000年的人类历史可视化` | `人类历史6000年——时间轴` | Outdated phrasing |
| 4 | `pdf_subject` | Timeline of human history from 4000 BCE to present | `人类时间轴` | `公元前4000年至今的人类历史时间轴` | Truncated |
| 12 | `Deluge` | Deluge | `洪水` | `大洪水` | Generic flood vs the Great Flood/Deluge |
| 14 | `temple1` | Nisan 1513 B.C.E. to Ziv 1034 B.C.E. | `公元前 1513 年尼散月至公元前 1034 年齐夫` | `公元前1513年尼散月至公元前1034年西弗月` | JW Chinese NWT: `西弗月` (1 Kings 6:1) |
| 22 | `timespan_judges2` | Time of the judges | `评委时间` | `士师时代` | **`评委`** = competition judges/jury! |
| 23 | `temple2` | 479 years until the temple construction – 1 Kings 6:1 | `距离圣殿建造还有 479 年 – 列王记上 6:1` | `直到开始建造圣殿共479年——列王纪上6:1` | Typo `列王记上` → `列王纪上` |
| 25 | `jesus_service` | 3.5 years of Jesus service, executed Nisan 14th, 33 C.E. | `侍奉耶稣 3.5 年，公元 33 年尼散月 14 日被处决` | `耶稣传道3.5年，公元33年尼散月14日被处决` | **`侍奉耶稣`** means "serving Jesus"! |
| 29 | `7times2` | 7 times – 2520 years to the Messianic Kingdom 1914 C.E. (Daniel 4:23) | `7 次 – 公元 1914 年弥赛亚王国 2520 年（但以理书 4:23）` | `七期——2520年至公元1914年弥赛亚王国建立（但以理书4:23）` | **`7 次`** = "7 occurrences" instead of prophetic `七期` |
| 44 | `event_destruction_samaria` | Destruction of Samaria 740 B.C.E. by Assyria | `公元前 740 年撒玛利亚被毁亚述` | `公元前740年亚述摧毁撒马利亚` | Broken grammar `被毁亚述` |
| 45 | `event_destruction_jerusalem1` | Destruction of Jerusalem 607 B.C.E. by Babylon, 390 years after the division of the kingdom (Ezekiel 4:5) | `公元前 607 年耶路撒冷被毁巴比伦王国分裂后 390 年（以西结书 4:5）` | `公元前607年巴比伦摧毁耶路撒冷，在王国分裂后390年（以西结书4:5）` | Reads "Babylonian kingdom split"! |
| 58 | `ransom` | Middle of week “sacrifice to cease” Daniel 9:27 | `周中“牺牲以停止”但以理书 9:27` | `半周时“祭物和礼物必止息”（但以理书9:27）` | Literal "midweek sacrifice in order to stop" |
| 59 | `cornelius` | Cornelius baptized at the end of 70 weeks (Daniel 9:24) in 36 C.E. | `公元 36 年，哥尼流在 70 周结束时施洗（但以理书 9:24）。` | `公元36年，哥尼流在70个七结束时受浸（但以理书9:24）` | **`施洗`** = active ("baptized someone") instead of passive `受浸`! |
| 64 | `septuagint` | Septuagint LXX translated | `七十士译本七十士译本` | `《七十子译本》（LXX）译成` | **Duplicated text** & dropped "translated"! |
| 72 | `codex_vaticanus` | Codex Vaticanus written | `梵蒂冈法典成文` | `《梵蒂冈抄本》成书` | **`法典`** = legal statute code, not manuscript `抄本`! |
| 76 | `buddha2` | Buddha alternatively c. 480-400 B.C.E. | `佛陀或者c.公元前 480-400 年` | `佛陀（另一年代说）约公元前480-400年` | `或者` = "or" + Latin `c.` |
| 95 | `king_north5` | Russia since 2017 (w20 May) | `2017 年起俄罗斯（5 月 20 日）` | `2017年起俄罗斯（2020年5月《守望台》）` *(or `（w20 5月）`)* | Turned `(w20 May)` into **"May 20th"**! |
| 97 | `time_of_end2` | Last days | `最后一天` | `最后的日子` | **`最后一天`** = "the last single day"! |
| 106 | `Herodotus` | Herodotus c. 484 – c. 425 BC, writes The Histories | `希罗多德 C. 484 – c。 《历史》写道，公元前 425 年` | `希罗多德（约公元前484-425年），著《历史》` | Completely scrambled sentence + `C.`/`c。` |
| 114 | `lachish_letters` | Lachish letters c. 590 B.C.E. | `拉吉字母 C.公元前 590 年` | `拉吉书信 约公元前590年` | **`字母`** = "alphabet letters", not `书信`! |
| 124 | `three-kingdoms` | Three kingdoms 220-280 CE | `三个王国 220-280 CE` | `三国 公元220-280年` | Literal **`三个王国`** instead of **`三国`** + Latin `CE`! |
| 127 | `wu-zhou` | 690-705 Wu Zhou | `690-705 吴洲` | `690-705 武周` | **`吴洲`** instead of Wu Zetian's **`武周`**! |
| 146 | `maya_classic_c` | Maya civilization – Classic period | `玛雅文明——经典时期` | `玛雅文明——古典时期` | `经典` ("classic/memorable") vs `古典` (matching L147 `后古典时期`) |
| 149 | `Dionysius_Exiguus` | Dionysius Exiguus, inventor of Anno Domini | `狄奥尼修斯·埃克西古斯（Dionysius Exiguus），纪元多米尼（Anno Domini）的发明者` | `狄奥尼修斯·埃克西古斯，公元纪年（Anno Domini）的创立者` | **`纪元多米尼`** nonsensical half-transliteration |
| 159 | `xia-dynasty2` | c. 2070 – c. 1600 BC; Era first alluded during the Western Zhou period | `c。 2070 - c。公元前1600年;时代首先暗示了西部时期` | `约公元前2070-1600年；该时代最早见于西周时期的记载` | **Dropped 周 (Zhou)**! Reads "first hinted at the Western period" |
| 180 | `timeline_created` | This timeline is created in 2023, the hottest year in human history and the last 125,000 years | `这条时间线创建于2023年，这是人类历史上最热的一年，也是过去125,000年` | `这条时间轴创建于2023年，是人类历史及过去12.5万年来最热的一年` | **Truncated sentence** at end! |
| 208 | `Barak` | Barak, Deborah, Jael | `巴拉克` | `巴拉、底波拉、雅亿` | **Dropped Deborah and Jael** + secular `巴拉克` |
| 244 | `Lot` | Lot | `很多` | `罗得` | Translated **Lot** as **"a lot / many"** (`很多`)! |
| 266 | `Dan` | Dan | `担` | `但` | Translated **Dan** as verb **"carry on a shoulder pole"** (`担`)! |
| 309 | `Medan` | Medan | `媒体` | `米但` | Translated **Medan** as **"the media"** (`媒体`)! |
| 315 | `Ham` | Ham | `火腿` | `含` | Translated **Ham** as **"pork ham"** (`火腿`)! |
| 504 | `oxyrhynchus` | Oxyrhynchus Papyri | `尖嘴草属纸莎草` | `奥克西林库斯莎草纸（Oxyrhynchus Papyri）` | Translated Egyptian town *Oxyrhynchus* as **"sharp-snout grass genus"**! |
| 536 | `le_dynasty_c` | Lê dynasty | `勒王朝` | `黎朝` | English transliteration `勒` instead of historical Chinese **`黎朝`**! |
| 539 | `vandals_c` | Vandals | `破坏者` | `汪达尔人` | Translated tribe as **"destroyers / vandals"** (`破坏者`)! |

---

## 2. Untranslated Latin, Broken `c.`/`(v5)`/`CE` & Date Formatting

| Line | Key | Current `text` | Proposed Fix | Issue |
|---:|---|---|---|---|
| 35, 37–41, 51, 75, 77, 108–112, 115–116, 120–121, 148, 166, 171, 173 | *(22 rows with `c.`/`C.`/`c。`/`C。`)* | `c.`, `c．`, `c。`, `C.`, `C。`, `c`, `B.C.E` (L75, L83) | Standard Chinese `约` + `公元前`/`公元` (e.g., `约公元47-48年`, `约公元前1600-1046年`) | Broken/untranslated `c.` and `B.C.E` |
| 86, 88, 92 | `king_north`, `king_south`, `king_north2` | `(v5)`, `(v10)`, `(v18, 19)`, `(v20)`, `(v21-24)`, `(v11, 12)`, `(v15, 16)`, `(v28)`... | `（第5节）`, `（第10节）`... `（第30节下）`, `（第31节上）` | English `v` verse markers |
| 107, 113, 129, 161 | `Aristotle`, `Cicero`, `gonghe`, `tres_zapotes` | `384 – 322 公元前`, `106–43 公元前`, `841-828 公元前`, `9月3日，公元前32年` | `亚里士多德 公元前384-322年`, `西塞罗 公元前106-43年`, `共和行政 公元前841-828年`, `公元前32年9月3日` | Backwards English date order |
| 125, 469 | `sixteen-kingdoms`, `northern-dynasties` | `十六国 304-439 CE`, `368-581 CE` | `十六国 公元304-439年`, `公元368-581年` | Untranslated `CE` |
| 158 | `maya_calendar` | `公元前3114年8月11日，Maya日历的开头` | `推算的玛雅历法起始日：公元前3114年8月11日` | Untranslated `Maya` + dropped "Calculated" |
| 311, 313 | `Ishbak`, `Timna` | `ishbak`, `Timna` | `伊施巴`, `亭纳` | Completely untranslated Latin |
| 467 | `430years` | `1943年 - 公元前1513年` | `公元前1943-1513年` | Dropped `公元前` before 1943 |

---

## 3. Secular/Reversed Biblical Names & JW Chinese NWT Consistency

- **Book/person mismatches in prose**:
  - **L163–165**: `丹尼尔11的南方国王` / `丹尼尔11的北方国王` / `丹尼尔2的铁腿` → **`但以理书11章的南方王`** / **`但以理书11章的北方王`** / **`但以理书2章的铁腿`**
  - **L162 `joseph_jacob_reunited`**: `约瑟夫和雅各布...（创世45:11; 47：9）` → `约瑟和雅各在埃及团聚——公元前1728年（创世记45:11; 47:9）`
  - **L37 `missionary2`**: `塞拉斯 (Silvanus)` → `西拉（西尔瓦努斯）` (or `西拉（西瓦诺）`)
  - **L49 `event_1914`**: `神的国度` → JW Chinese NWT **`上帝的王国`** (matching L140)
  - **L15 `69weeks`**: `受洗` → JW Chinese NWT **`受浸`**; **L141 `great_crowd`**: `一大群人` → **`大群人`**; **L87/89/91**: `北方之王`/`南方之王` → **`北方王`/`南方王`**
  - **L367 `Ishmael_fn`**: `以实玛利派` ("Ishmaelite faction"!) → **`以实玛利人`**
- **Core biblical names (secular English transliterations → standard Chinese Bible/NWT)**:
  - L217 `Samuel`: `塞缪尔` → `撒母耳`; L220 `Solomon`: `索洛莫` → `所罗门`; L237 `Jacob2`: `雅各布/` → `雅各/`; L239 `Sarah`: `莎拉` → `撒拉`; L242 `Reumah`: `鲁玛` → `利玛`; L243 `Milcah`: `米尔卡` → `米迦`; L245 `Ammon`: `本-阿米（阿蒙）` → `便亚米（亚扪）`; L247 `Rebekah`: `丽贝卡` → `利百加`; L250 `Rachel`: `雷切尔` → `拉结`; L253 `Reuben`: `鲁本` → `吕便`; L254 `Simeon`: `西蒙` → `西缅`; L255 `Levi`: `列维` → `利未`; L259 `Dinah`: `黛娜` → `底拿`; L265 `Benjamin`: `本杰明` → `便雅悯`; L268 `Gad`: `伽德` → `迦得`; L269 `Asher`: `亚瑟` → `亚设`
- **Reversed/merged pairs & Genesis 10–36 genealogy**:
  - L270 `Milcah1`: `乌兹、布兹、凯米尔、` → `乌斯、布斯、基母利、`
  - L271 `Milcah2`: `切塞德，哈佐，` → `基薛、哈琐、`
  - L272 `Milcah3`: `吉拉夫·皮尔达什` *(reversed & merged!)* → `必达、益拉`
  - L273–307: `特巴`→`提巴`, `加汉姆`→`迦含`, `塔哈什`→`他辖`, `玛卡`→`玛迦`, `玛哈拉特/`→`玛哈拉/`, `巴塞马斯`→`巴实抹`, `鲁埃尔`→`流珥`, `拿哈斯`→`拿哈`, `米扎`→`米撒`, `阿达`→`阿大`, `特曼`→`提幔`, `奥马尔`→`阿抹`, `泽福`→`洗坡`, `凯纳兹`→`基纳斯`, `加塔姆`→`迦坦`, `亚玛力人`→`亚玛力` (person, L292), `奥霍利巴马`→`阿何利巴幔`, `耶乌什`→`耶乌施`, `贾拉姆`→`雅兰`, `内巴约特`→`尼拜约`, `凯达`→`基达`, `米什玛`→`米施玛`, **`米布萨姆·阿德贝尔`** *(reversed!)* → `亚德别、米比衫`, **`马萨杜马`** *(reversed!)* → `杜玛、玛撒`, `特马`→`提玛`, `杰图尔`→`捷突`, `纳菲什`→`拿非什`, `凯德玛`→`基底玛`, `辛兰`→`洗兰`
  - L318–348: `赫斯`→`赫`, `吉尔迦什特`→`革迦撒人`, `希维特`→`希未人`, `阿尔凯特`→`亚基人`, `赛尼特`→`西尼人`, `阿瓦迪特`→`亚瓦底人`, `洗玛利特`→`洗玛利人`, `库什`→`古实`, `宁罗德`→`宁录`, `卡斯鲁赫`→`加斯路希`, `阿舒尔`→`亚述`, `埃兰`→`以拦`, `约坦`→`约坍`, `阿尔莫达德`→`阿摩大`, `谢勒夫`→`沙列`, **`哈扎马雷斯`** *(typo!)* → `哈萨玛非`, `杰拉`→`耶拉`, `哈多拉姆`→`哈多兰`, `乌扎尔`→`乌萨`, **`迪克拉·奥巴尔`** *(merged!)* → `底拉、俄巴勒`, `奥菲尔`→`俄斐`, `哈维拉`→`哈腓拉`, `约巴布`→`约巴`
  - L365, L372–379: `朱迪思？`→`犹滴？`, `伊拉德`→`以拿`, `梅胡贾尔`→`米户雅利`, `贾巴尔`→`雅八`, `朱巴尔`→`犹八`, `齐拉`→`洗拉`, `纳玛`→`拿玛`
  - L497 `Julius`: `朱利叶斯` → `尤利乌斯`; L537 `revival_le_dynasty_c`: `郑氏领主和阮氏领主` → `郑主与阮主`; L523 `southern-dynasties_c`: `南朝时期` → `南朝` (matching L522 `北朝`)

*(Note: L19 `age_kings` = `岁即位` + L50 `became_king` = blank is intentional Chinese layout — keep untouched! Also L506–524 Chinese dynasties are mostly checked and clean!)*
