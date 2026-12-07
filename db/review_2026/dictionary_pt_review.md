# Audit & Proposed Fixes for db/dictionary_pt.csv (Branch 6.12)

## Applied Status (2026-12-07, branch 6.12)

- **Updated rows:** **198** active rows in `db/dictionary_pt.csv` (column `text` only; header, 33 `deprecated` rows, and all non-`text` columns left untouched).
- **Confirmed conventions applied:**
  - **PT-1:** All unambiguous fixes across Sections 1–3 & 5 applied (`Tang`, `Terceira Dinastia de Ur 𒋀𒀕𒆠`, `Baraque, Débora, Jael`, `Joiada`, `Metusael`, `Onri e Tibni juntos`, `Song do Sul` / `Song do Norte`, `Senhores Trịnh e Senhores Nguyễn`, active/passive voice & MT fixes, untranslated English/Latin terms, footnotes L349–L369, stray verse spaces `:\s+\d`, and grammar/capitalization).
  - **PT-2:** Standardized all era markers to **`AEC`** / **`EC`** (matching L5–L6 & L457–L463) and stripped spurious era markers absent from English (`ww1`, `ww2`, `mohammed`, `mongol_empire`).
  - **PT-3:** Aligned biblical names and terminology with the **2015 revised Portuguese NWT** (`jw.org/pt`: `Quenã (Cainã)`, `Maalalel`, `Matusalém`, `Lia`, `Rúben`, `Zebulom`, `Cuxe`, `Tubalcaim`, `Oseias`, `terminação do sistema de coisas`, singular demonyms `Jebuseu`–`Hamateu`, keeping `Apocalipse`).
  - **PT-4:** Standardized circa to compact **`c.`**, Daniel 11 verse markers to **`(v. 5)`**, **`Viagem Missionária`**, and localized `QfR` (L135) to **`PdL`**.
- **Post-write verification:** Passed (573 lines, 15 columns/row, LF endings, `version = 6.12`, 3/3 cuneiform parity on `gilgamesh`/`ur3`/`hammurabi`, `Barak` restored, 0 blank active rows, 0 ZWSP/BOM/NFD, 0 edits to deprecated rows or non-`text` columns).

## Summary of Findings

Out of **539 active translatable rows** (plus 33 `deprecated` rows, untouched) in [dictionary_pt.csv](../dictionary_pt.csv), **0 / 539** are marked `checked=True` (`checked=True` count before audit: `0`). Mechanical Unicode/structural checks confirm 573 CSV lines (LF endings, 15 columns per row), **0 blank active rows**, **0 ZWSP/BOM/ZWNJ/ZWJ**, **0 NFD decomposed characters**, **0 cross-script homoglyphs**, and intact Sumerian cuneiform signs on `gilgamesh` (L117), `ur3` (L151), and `hammurabi` (L152).

Across the 539 unchecked active rows, **198 active rows** are flagged for factual/copy-paste bugs, Italian language leakage, severe Google Translate voice/idiom blunders, untranslated English/Latin terms, broken footnotes (`*_fn`), inconsistent era/circa/verse markers, and JW Portuguese NWT discrepancies:

| Issue Category | Affected Active Rows | Examples |
|---|---:|---|
| **1. Critical factual, copy-paste, dropped-content & hallucination bugs** | 9 | `tang-dynasty1_c` (L128): **`Espiga`** ("ear of corn") for `Tang`; `ur3` (L151): **`Sua dinastia iii`** ("Your dynasty iii") for `Ur III Dynasty`; `Barak` (L208): **dropped Débora and Jael**; `jehoiada` (L234): **`Jeoás`** (copy-pasted from L387 `Jehoash` instead of **`Joiada`**); `Methushael` (L374): **`Matusalém`** (wrong biblical person instead of **`Metusael`**); `OmriTibni` (L395): dropped `juntos`; `southern-song_c` / `northern-song_c` (L509–L510): **`Música do sul`** / **`Música do norte`**; `revival_le_dynasty_c` (L537): **Italian `Sovrani`** (`Sovrani Trịnh e Sovrani Nguyễn`) |
| **2. Severe Google Translate blunders** | 30 | `69weeks` (L15): **`Jesus batizou o outono`** (active voice); `cornelius` (L59): **`Cornelius batizou`** (active voice); `joseph_sold` (L82): **`Joseph vendeu`** (active voice); `rome2` (L41): **`Paul executou`** (active voice); `notre-dame` (L99): **`construiu`** (active voice); `Teotihuacan` (L148): **`as pirâmides construem`** (active voice); `timespan_judges2` (L22): **`Hora dos juízes`**; `7times2` (L29): **`7 vezes`** instead of `7 tempos`; `circumcision` (L36): **`Edição`** ("magazine issue"); `event_jerusalem_rebuilt` (L47): **`Jerusalém Parede`**; `ransom` (L58): **`Sacrifique para cessar`**; `watchtower` (L65) & `new_world_translation2` (L69) garbled titles; `affliction` (L83): **`Inflicion`**; `king_south` (L88): **`ao actium de batalha`**; `lachish_letters` (L114): **`Letras lachish`**; `destruction_babylon` (L134): masc. **`o Grande`**; `Casluh_fn` (L354): **`Filistinas`**; `nicaea1` (L503): **`Primeiro Conselho`** |
| **3. Untranslated English/Latin, footnotes (`*_fn`), & foreign proper names** | 69 | 54 standalone/historical/genealogy entries (`Scrolls do Mar Morto`, `Septuagint`, `UMAYYAD`, `Western Han`, `Oxyrhynchus papyri`, `Papyrus p52`, `Nicolaus Copernicus`, `John`, `Joseph e Jacob`, `Cyrus`, `Darius`, `Esther`, `Sarah`, `Reuben`, `Benjamin`, `Irad`, `Mehujael`, `Augustus`, `Julius`, `Hijrah - Journey`, `Rosetta Stone`, `Gonghe Regency`, `Maya`) + **15 footnotes** (L349–L369) with English demonyms/books (`Canaanites`, `Elamites`, `Midianites`, `Amalekites`, `Lydians`, `Hosea`, `Ezra`, `Joshua`, `Gibeon`), garbled **`Arãmeanos`**, typo **`Sindonianos`**, and `13: 3` spaces |
| **4. Era / circa / verse markers & JW Portuguese NWT consistency** | 69 | Mixed `B.C.E.`, `B.C.E`, `B.C.`, `BC`, `C.E.`, `C.E`, `CE`, `c.e.`, `A.C.E.`, `a.c.e`, `E.E.`, `AEC.`, `EC.`, `aC`, `dC`, `AD` vs. standard JW `AEC` / `EC` (already on L5–L6, L457–L463); `C.551` / `c 100`; stray spaces in verse refs (`12: 9`, `7: 6`, `4: 5`, `6: 1`, `3: 1`, etc.); 1984 vs. 2015 Portuguese NWT names (`Quenã`, `Maalalel`, `Matusalém`, `Lia`, `Zebulom`, `Cuxe`, `Oseias`, `terminação do sistema de coisas`, singular demonyms L319–L327) |
| **5. Grammar, capitalization, word order & typography** | 21 | English word order (`Gutenberg Bíblia`, `King James Bíblia`); gender mismatches (`lançado` on L68); broken prepositions/tense (`é criada` / `e os últimos` on L180); lowercase/inconsistent capitalization (`Império bizantino`, `Califado abássido` typo for `Abássida`, `Xia ocidental`, `Zhou ocidental`/`oriental`, `Peste negra`, `Ibn sina ou avicena`, `reino`, `o ano mais...`) |

*(Note: Intentional layout choices are preserved and **not** flagged as errors: `age_kings` L19 `'anos'` pairing with `became_king` L50 `'torna-se rei aos'`; `Angloamerica_c` L444 `'Grã-Bretanha e Estados Unidos'`; and natural Portuguese multi-line syntactic splits in the Daniel 2 chart on L448–L449 and L455–L456. Note also that L5–L6 and L457–L463 already use clean `AEC` / `EC`, and are only touched if `a.E.C.` / `E.C.` is chosen in Question `PT-2`.)*

*(Portuguese variant note: `db/dictionary_pt.csv` consistently uses Brazilian Portuguese — e.g., `Gênesis`, `Crônicas`, `bilhões`, `Cesareia`, `18 de junho`. Residual pre-1990 Orthographic Agreement spellings such as `Oséias` on L425 and `Nicéia` on L503 conflict with post-Agreement `Oseias` on L424, `Miqueias` on L427, and `Cesareia` on L39.)*

---

## 1. Critical Factual, Copy-Paste, Dropped-Content & Hallucination Bugs

| Line | Key | English | Current `text` | Proposed Fix | Issue |
|---:|---|---|---|---|---|
| 128 | `tang-dynasty1_c` | Tang | `Espiga` | `Tang` | Google Translate hallucinated `"Espiga"` (ear of corn / spike) for Chinese dynasty `Tang` |
| 151 | `ur3` | Ur III Dynasty 𒋀𒀕𒆠 | `Sua dinastia iii 𒋀𒀕𒆠` | `Terceira Dinastia de Ur 𒋀𒀕𒆠` *(or `Dinastia Ur III 𒋀𒀕𒆠`)* | Translated `"Ur"` as `"Sua"` ("Your dynasty iii"!) with lowercase `iii` |
| 208 | `Barak` | Barak, Deborah, Jael | `Baraque` | `Baraque, Débora, Jael` | **Dropped Débora and Jael** |
| 234 | `jehoiada` | Jehoiada | `Jeoás` | `Joiada` | **Copy-paste / factual bug**: copied King `Jeoás` (`Jehoash`, L387) instead of High Priest **`Joiada`** |
| 374 | `Methushael` | Methushael | `Matusalém` | `Metusael` | **Wrong biblical person**: confused Cainite `Methushael` (Gen 4:18, **`Metusael`** in JW PT NWT) with Sethite `Methuselah` (`Matusalém`) |
| 395 | `OmriTibni` | Omri and Tibni together | `Onri e Tibni` | `Onri e Tibni juntos` | **Dropped `together`** (`juntos`) |
| 509 | `southern-song_c` | Southern Song | `Música do sul` | `Song do Sul` *(or `Dinastia Song do Sul`)* | Translated Chinese dynasty `Song` as `"Música"` ("Southern music") |
| 510 | `northern-song_c` | Northern Song | `Música do norte` | `Song do Norte` *(or `Dinastia Song do Norte`)* | Translated Chinese dynasty `Song` as `"Música"` ("Northern music") |
| 537 | `revival_le_dynasty_c` | Trịnh lords and Nguyễn lords | `Sovrani Trịnh e Sovrani Nguyễn` | `Senhores Trịnh e Senhores Nguyễn` | **Italian leakage**: untranslated Italian `Sovrani` ("sovereigns") |

---

## 2. Severe Google Translate Blunders

| Line | Key | English | Current `text` | Proposed Fix | Issue |
|---:|---|---|---|---|---|
| 3 | `pdf_title` | 6,000 Years of Human History — A Timeline | `6000 anos de história humana visualizada` | `6.000 anos de história humana — Uma linha do tempo` | Outdated `visualizada`, missing subtitle, missing thousands dot |
| 4 | `pdf_subject` | Timeline of human history from 4000 B.C.E. to present | `Linha do tempo da humanidade` | `Linha do tempo da história humana de 4000 AEC até o presente` | Truncated (missing `4000 B.C.E. to present` span) |
| 14 | `temple1` | Nisan 1513 B.C.E. to Ziv 1034 B.C.E. | `Nisan 1513 AEC. para ZIV 1034 AEC.` | `Nisã de 1513 AEC a zive de 1034 AEC` *(or `Nisã 1513 AEC a zive 1034 AEC`)* | `para` ("for/towards") for `to`; all-caps `ZIV` → JW PT `zive` (1 Reis 6:1); `Nisan` → `Nisã`; stray periods `AEC.` |
| 15 | `69weeks` | Jesus baptized autumn 29 C.E. | `Jesus batizou o outono 29 C.E.` | `Jesus batizado no outono de 29 EC` | **Active voice `batizou o outono`** = "Jesus baptized the autumn"! Plus `C.E.` |
| 22 | `timespan_judges2` | Time of the judges | `Hora dos juízes` | `Época dos juízes` *(or `Período dos juízes`)* | Literal `"Hora"` ("hour/o'clock") instead of `"Época"` |
| 24 | `69weeks2` | 69 weeks to the Messiah – Daniel 9:25 | `69 semanas para o Messias - Daniel 9:25` | `69 semanas até o Messias – Daniel 9:25` | `para` ("for") instead of `até` ("until"); hyphen → en-dash |
| 25 | `jesus_service` | 3.5 years of Jesus’ service, executed Nisan 14, 33 C.E. | `3,5 anos de serviço de Jesus, executado Nisan 14º, 33 E.E.` | `3,5 anos do ministério de Jesus, executado em 14 de nisã de 33 EC` | Bogus ordinal `Nisan 14º` (U+00BA) in English order; garbled era **`E.E.`**; `Nisan` → `nisã` |
| 29 | `7times2` | 7 times – 2520 years to the Messianic Kingdom 1914 C.E. (Daniel 4:23) | `7 vezes - 2520 anos para o reino messiânico 1914 EC (Daniel 4:23)` | `7 tempos – 2.520 anos até o Reino Messiânico em 1914 EC (Daniel 4:23)` | **`7 vezes`** ("7 occasions") instead of biblical **`7 tempos`** (Dan 4:23); `para` → `até`; capitalization |
| 32 | `30_year_war` | Thirty Years’ War in Europe 1618-1648 | `Trinta anos de guerra na Europa 1618-1648` | `Guerra dos Trinta Anos na Europa 1618-1648` | Literal `"Trinta anos de guerra"` instead of **`Guerra dos Trinta Anos`** |
| 36 | `circumcision` | Circumcision issue at Antioch, conference in Jerusalem c. 49 C.E. | `Edição da circuncisão em Antioquia, conferência em Jerusalém c. 49 C.E.` | `Questão da circuncisão em Antioquia, conferência em Jerusalém c. 49 EC` | **`Edição`** ("magazine edition") for `issue` instead of **`Questão`**; `C.E.` |
| 41 | `rome2` | Paul’s second imprisonment in Rome c. 65 C.E., 2 Timothy written, Paul executed | `Segunda prisão de Paulo em Roma c. 65 dC, 2 Timothy escrito, Paul executou` | `Segunda prisão de Paulo em Roma c. 65 EC, 2 Timóteo escrita, Paulo executado` | **Active voice `Paul executou`** ("Paul executed [someone]") + untranslated `2 Timothy`, `Paul`, secular `dC` |
| 47 | `event_jerusalem_rebuilt` | Jerusalem wall rebuilt 455 B.C.E. | `Jerusalém Parede reconstruída 455 AEC.` | `Muralha de Jerusalém reconstruída em 455 AEC` | English word order + wrong noun **`Parede`** (indoor wall) instead of **`Muralha de Jerusalém`**; `AEC.` |
| 58 | `ransom` | Middle of week “sacrifice to cease” Daniel 9:27 | `Meio da semana “Sacrifique para cessar” Daniel 9:27` | `Meio da semana: “o sacrifício cessará” (Daniel 9:27)` | Imperative **`Sacrifique para cessar`** ("Make a sacrifice to stop!") instead of noun `o sacrifício cessará` |
| 59 | `cornelius` | Cornelius baptized at the end of 70 weeks (Daniel 9:24) in 36 C.E. | `Cornelius batizou no final de 70 semanas (Daniel 9:24) em 36 EC.` | `Cornélio batizado no final das 70 semanas (Daniel 9:24) em 36 EC` | **Active voice `batizou`** ("Cornelius baptized [others]"); untranslated `Cornelius`; `EC.` |
| 65 | `watchtower` | First issue of “Zion’s Watch Tower and Herald of Christ’s Presence” published in 1879 | `A primeira edição da "Sion's Watch Tower e Herald of Cristo de presença" é publicada em 1879` | `A primeira edição de “A Torre de Vigia de Sião e Arauto da Presença de Cristo” é publicada em 1879` | Garbled English/PT hybrid title (`Sion's Watch Tower e Herald of Cristo de presença`) |
| 69 | `new_world_translation2` | Revised “New World Translation of the Holy Scriptures” released at annual meeting 2013, optimized to be used digitally and online | `Revisado “Novo mundo tradução das Escrituras Sagradas”, lançado na reunião anual de 2013, otimizada para ser usada digitalmente e online` | `“Tradução do Novo Mundo das Escrituras Sagradas” revisada, lançada na reunião anual de 2013, otimizada para uso digital e on-line` | Broken word order `Revisado “Novo mundo tradução...` + mixed masc. `Revisado`/`lançado` vs. fem. `otimizada`/`usada` |
| 82 | `joseph_sold` | Joseph sold as a slave at the age of 17 – Gen 37:2 | `Joseph vendeu como escravo aos 17 anos - Gen 37: 2` | `José vendido como escravo aos 17 anos – Gên. 37:2` | **Active voice `vendeu`** ("Joseph sold [someone]"); untranslated `Joseph`, `Gen`; `37: 2` |
| 83 | `affliction` | 400-year affliction (Acts 7:6) – Ishmael 1913 B.C.E. | `Inflicion de 400 anos (Atos 7: 6) - Ismael 1913 a.c.e` | `Aflição de 400 anos (Atos 7:6) – Ismael 1913 AEC` | Non-existent word **`Inflicion`**; garbled **`a.c.e`**; `7: 6`; hyphen → en-dash |
| 88 | `king_south` | Ptolemy I, II, III, IV (v11, 12), V (v15, 16) to the Battle of Actium 31 B.C.E. | `Ptolomeu I, II, III, IV (V11, 12), V (v15, 16) ao actium de batalha 31 AEC.` | `Ptolomeu I, II, III, IV (v. 11, 12), V (v. 15, 16) até a Batalha de Áccio em 31 AEC` | Word-salad **`ao actium de batalha`**; mixed `(V11, 12)`/`(v15, 16)`; `AEC.` |
| 98 | `suryavarman2` | King Suryavarman II builds Angkor Wat 1113-1150 | `King Suryavarman II Construa Angkor Wat 1113-1150` | `Rei Suryavarman II constrói Angkor Wat 1113-1150` | Untranslated `King`; imperative **`Construa`** instead of `constrói` |
| 99 | `notre-dame` | Notre-Dame de Paris built 1163-1260 | `Notre-Dame de Paris construiu 1163-1260` | `Notre-Dame de Paris construída em 1163-1260` | **Active voice `construiu`** ("Notre-Dame built [something]") |
| 101 | `affliction1` | 400-year affliction | `Inflição de 400 anos` | `Aflição de 400 anos` | False friend `Inflição` ("inflicting punishment") instead of **`Aflição`** |
| 114 | `lachish_letters` | Lachish letters c. 590 B.C.E. | `Letras lachish c. 590 B.C.E.` | `Cartas de Laquis c. 590 AEC` | **`Letras`** ("alphabet letters") instead of **`Cartas`**; untranslated `lachish`, `B.C.E.` |
| 132 | `Angloamerica2` | The Anglo-American World Power is symbolized by the feet of iron mixed with clay in the prophecy in Daniel 2:33, 41-43 | `Anglo-americano é simbolizado pelos pés de ferro misturados com argila na profecia em Daniel 2:33, 41-43` | `A Potência Mundial Anglo-Americana é simbolizada pelos pés de ferro misturado com argila na profecia em Daniel 2:33, 41-43` | `Anglo-americano` (adj./person) missing `A Potência Mundial Anglo-Americana` |
| 134 | `destruction_babylon` | Destruction of Babylon the Great (Revelation 17:3, 15-18; 18:9, 10) | `Destruição da Babilônia, o Grande (Apocalipse 17: 3, 15-18; 18: 9, 10)` | `Destruição de Babilônia, a Grande (Apocalipse 17:3, 15-18; 18:9, 10)` | Masculine **`o Grande`** instead of JW PT feminine **`Babilônia, a Grande`**; stray spaces `17: 3`, `18: 9` |
| 137 | `sheep_goat` | Earth’s inhabitants are judged, separating sheep and goats (Matthew 25:31-33) | `Os habitantes da Terra são julgados, separando ovelhas e cabras (Mateus 25: 31-33)` | `Os habitantes da Terra são julgados, separando ovelhas e cabritos (Mateus 25:31-33)` | JW PT Matthew 25:32 uses **`cabritos`** (not `cabras`); stray space `25: 31-33` |
| 148 | `Teotihuacan` | Largest city in the Americas, pyramids built c. 200 C.E. | `Maior cidade das Américas, as pirâmides construem c. 200 c.e.` | `Maior cidade das Américas, pirâmides construídas c. 200 EC` | **Active voice `as pirâmides construem`** ("the pyramids build [something]"); lowercase `c.e.` |
| 159 | `xia-dynasty2` | c. 2070 – c. 1600 B.C.E.; era first alluded to during the Western Zhou period | `c. 2070 - c. 1600 aC; Era primeiro aludiu durante o período ocidental de Zhou` | `c. 2070 – c. 1600 AEC; era mencionada pela primeira vez durante o período Zhou Ocidental` | Garbled active `Era primeiro aludiu durante o período ocidental de Zhou` + `aC` |
| 354 | `Casluh_fn` | 6) Philistines: 1 Chronicles 1:12 | `6) Filistinas: 1 Crônicas 1:12` | `6) Filisteus: 1 Crônicas 1:12` | **`Filistinas`** (fem./place-like error) instead of **`Filisteus`** |
| 503 | `nicaea1` | First Council of Nicaea | `Primeiro Conselho de Nicéia` | `Primeiro Concílio de Niceia` | Wrong noun **`Conselho`** instead of **`Concílio`** + pre-1990 Orthographic Agreement `Nicéia` |

---

## 3. Untranslated English/Latin, Footnotes (`*_fn`) & Foreign Proper Names

### A. Standalone Entries, Historical Figures & Biblical Names (54 rows)

| Line | Key | English | Current `text` | Proposed Fix | Issue |
|---:|---|---|---|---|---|
| 35 | `missionary1` | First Missionary Journey of Paul, c. 47-48 C.E. with Barnabas and John Mark | `Primeira Jornada Missionária de Paulo, c. 47-48 C.E. Com Barnabas e John Mark` | `Primeira Viagem Missionária de Paulo, c. 47-48 EC, com Barnabé e João Marcos` | English `Barnabas`, `John Mark`, `C.E.`; capitalized `Com` |
| 37 | `missionary2` | Second Missionary Journey c. 49-52 C.E. with Silas (Silvanus) | `Segunda Jornada Missionária c. 49-52 C.E com Silas (Silvanus)` | `Segunda Viagem Missionária c. 49-52 EC com Silas (Silvano)` | Latin `Silvanus` → `Silvano`; `C.E` (missing period) |
| 40 | `rome1` | Paul’s first imprisonment in Rome c. 59-61 C.E. | `A primeira prisão de Paul em Roma c. 59-61 C.E.` | `Primeira prisão de Paulo em Roma c. 59-61 EC` | English `Paul`, `C.E.` |
| 48 | `event_destruction_jerusalem2` | Destruction of Jerusalem 70 C.E. by Rome under Titus | `Destruição de Jerusalém 70 c.e. por Roma sob Titus` | `Destruição de Jerusalém em 70 EC por Roma sob Tito` | English/Latin `Titus` → `Tito`; lowercase `c.e.` |
| 51 | `vulgate` | Vulgate completed by Jerome (Latin translation of the Bible) c. 405 C.E. | `Vulgate concluído por Jerome (tradução latina da Bíblia) c. 405 C.E.` | `Vulgata concluída por Jerônimo (tradução latina da Bíblia) c. 405 EC` | English `Vulgate`, `Jerome`, `C.E.`; masc. `concluído` → fem. `concluída` |
| 53 | `erasmus` | Greek text of Christian Greek Scriptures published by Desiderius Erasmus of Rotterdam 1516 | `Texto grego das escrituras gregas cristãs publicadas por Desiderius Erasmus de Roterdã 1516` | `Texto grego das Escrituras Gregas Cristãs publicado por Desidério Erasmo de Roterdã em 1516` | Latin `Desiderius Erasmus` → `Desidério Erasmo`; `publicadas` → `publicado`; lowercase `escrituras...` |
| 54 | `luther` | Luther Bible translation in September 1522 | `Tradução da Bíblia de Luther em setembro de 1522` | `Tradução da Bíblia de Lutero em setembro de 1522` | English/German `Luther` → `Lutero` |
| 63 | `dead_sea_scrolls` | Dead Sea Scrolls written | `Scrolls do Mar Morto escritos` | `Manuscritos do Mar Morto escritos` *(or `Rolos do Mar Morto escritos`)* | Untranslated English `Scrolls` |
| 64 | `septuagint` | Septuagint LXX translated | `Septuagint LXX traduzido` | `Septuaginta (LXX) traduzida` | Untranslated `Septuagint` + masc. `traduzido` → fem. `traduzida` |
| 67 | `gilead_school` | Watchtower Bible School of Gilead begins on Monday, February 1, 1943 | `A Escola Bíblica da Torre de Vigia de Gilead começa na segunda -feira, 1 de fevereiro de 1943` | `Escola Bíblica de Gileade da Torre de Vigia começa na segunda-feira, 1.º de fevereiro de 1943` *(or `1 de fevereiro`)* | Untranslated `Gilead` → `Gileade`; stray space `segunda -feira` |
| 71 | `codex_sinaiticus` | Codex Sinaiticus written | `Codex Sinaiticus escrito` | `Códice Sinaítico escrito` | Latin `Codex Sinaiticus` (inconsistent with L171 `Códice de Alepo`) |
| 72 | `codex_vaticanus` | Codex Vaticanus written | `Codex Vaticanus escrito` | `Códice Vaticano escrito` | Latin `Codex Vaticanus` |
| 73 | `leningrad_codex` | Leningrad Codex written in Cairo 1008 C.E. | `Leningrado Codex escrito no Cairo AD 1008` | `Códice de Leningrado escrito no Cairo em 1008 EC` | Inverted `Leningrado Codex`; `AD` → `EC` |
| 74 | `john` | John writes “Revelation” while exiled on Patmos 96-98 C.E. | `John escreve "Apocalipse" enquanto exilado no Patmos 96-98 C.E.` | `João escreve “Apocalipse” enquanto exilado em Patmos, 96-98 EC` | Untranslated `John`; wrong article `no Patmos` → `em Patmos`; `C.E.` |
| 75 | `buddha` | The Buddha – Siddhartha Gautama c. 563–c. 483 B.C.E. | `O Buda-Siddhartha Gautama C.563-C.483 B.C.` | `O Buda – Sidarta Gautama, c. 563 – c. 483 AEC` | English `Siddhartha`, `B.C.`, uppercase/unspaced `C.563-C.483` |
| 76 | `buddha2` | Buddha alternatively c. 480-400 B.C.E. | `Buda alternativamente c. 480-400 AEC.` | `Buda, segundo datação alternativa, c. 480-400 AEC` | Anglicism `alternativamente` ("taking turns"); `AEC.` |
| 77 | `mohammed` | Mohammed c. 570-632 | `Mohammed c. 570-632 C.E.` | `Maomé c. 570-632` | English `Mohammed` → `Maomé`; added `C.E.` not in English |
| 79 | `hijrah` | Hijrah – Journey from Mecca to Medina, July 16, 622 | `Hijrah - Journey Meca para Medina, 16 de julho de 622` | `Hégira – Viagem de Meca a Medina, 16 de julho de 622` | Untranslated `Hijrah - Journey` |
| 85 | `persia` | Cyrus the Great, Cambyses II, Darius I 490 B.C.E., Xerxes I 480 B.C.E. (husband of Esther, Daniel 11:2) | `Cyrus, o Grande, Cambises II, Darius I 490 aC, Xerxes I 480 aC (marido de Esther, Daniel 11: 2)` | `Ciro, o Grande, Cambises II, Dario I 490 AEC, Xerxes I 480 AEC (marido de Ester, Daniel 11:2)` | English `Cyrus`, `Darius`, `Esther`; `aC`; `11: 2` |
| 86 | `king_north` | Seleucus I Nicator (v5) Syria to Antiochus III (v10) and Seleucus IV (v18, 19) down to Octavian (v20) and Tiberius (v21-24) | `Seleucus I Nicator (V5) Síria para Antíoco III (V10) e Seleucus IV (V18, 19) até Otaviano (V20) e Tibério (V21-24)` | `Seleuco I Nicátor (v. 5), Síria, até Antíoco III (v. 10) e Seleuco IV (v. 18, 19), até Otaviano (v. 20) e Tibério (v. 21-24)` | Latin `Seleucus` → `Seleuco`; `(V5)` etc. → `(v. 5)`; `para` → `até` |
| 92 | `king_north2` | Germany with Emperor William I 1871 (v28), 1914 (v29), 1935 (v30b), 1939 (v31a) | `Alemanha com o imperador William I 1871 (v28), 1914 (v29), 1935 (v30b), 1939 (v31a)` | `Alemanha com o Imperador Guilherme I 1871 (v. 28), 1914 (v. 29), 1935 (v. 30b), 1939 (v. 31a)` | Untranslated `William I` → `Guilherme I`; `(v28)` → `(v. 28)` |
| 105 | `rosetta` | Rosetta stone 196 B.C.E. | `Rosetta Stone 196 AEC.` | `Pedra de Roseta 196 AEC` | Untranslated `Rosetta Stone`; `AEC.` |
| 113 | `Cicero` | Cicero 106–43 BC | `Cicero 106-43 aC` | `Cícero 106–43 AEC` | Missing accent `Cícero`; `aC` |
| 115 | `lachish_reliefs` | Lachish reliefs c. 681 B.C.E. | `Relevos lachish c. 681 B.C.E.` | `Relevos de Laquis c. 681 AEC` | Untranslated `lachish` → `Laquis`; `B.C.E.` |
| 116 | `mesha_stele` | Mesha Stele (Moabite stone) c. 840 B.C.E. | `Mesha estela (pedra de moabita) c. 840 B.C.E.` | `Estela de Mesa (Pedra Moabita) c. 840 AEC` | Word order `Mesha estela`; bogus `de` in `pedra de moabita`; `Mesa` (JW PT); `B.C.E.` |
| 118 | `epic_gilgamesh` | Epic of Gilgamesh (Sîn-lēqi-unninni) | `Épico de Gilgamesh (Sîn-lēqi-unninni)` | `Epopeia de Gilgamesh (Sîn-lēqi-unninni)` | `Épico` → standard Portuguese `Epopeia` |
| 129 | `gonghe` | Gonghe Regency 841-828 B.C.E. | `Gonghe Regency 841-828 aC` | `Regência de Gonghe 841-828 AEC` | Untranslated `Regency`; `aC` |
| 131 | `siloam-tunnel` | Hezekiah extends Siloam tunnel | `Hezekiah estende o túnel de siloam` | `Ezequias amplia o túnel de Siloé` | Untranslated `Hezekiah` (`Ezequias`) & `siloam` (`Siloé`) |
| 133 | `Manetho` | Manetho writes Aegyptiaca | `Manetho escreve aegyptiaca` | `Manetão escreve Aegyptiaca` *(or `Maneto`)* | English `Manetho` + lowercase `aegyptiaca` |
| 136 | `gog_of_magog` | Attack of Gog of Magog (Ezekiel 38:1, 2, 9-12, 18-23) | `Ataque de Gog de Magog (Ezequiel 38: 1, 2, 9-12, 18-23)` | `Ataque de Gogue de Magogue (Ezequiel 38:1, 2, 9-12, 18-23)` | JW PT spelling **`Gogue de Magogue`**; stray space `38: 1` |
| 138 | `anointed` | Gathering of Kingdom rulers (Matthew 24:31; 1 Corinthians 15:50-53; 1 Thessalonians 4:15-17) | `Encontro de governantes do reino (Mateus 24:31; 1 Coríntios 15: 50-53; 1 Tessalonians 4: 15-17)` | `Reunião dos governantes do Reino (Mateus 24:31; 1 Coríntios 15:50-53; 1 Tessalonicenses 4:15-17)` | Untranslated `Tessalonians`; `Encontro` → `Reunião`; stray spaces `15: 50-53`, `4: 15-17` |
| 146 | `maya_classic_c` | Maya civilization – Classic period | `Civilização Maya - período clássico` | `Civilização Maia – período clássico` | English `Maya` → `Maia` |
| 147 | `maya_postclassic_c` | Maya civilization – Postclassic period | `Civilização Maya - Período pós -clássico` | `Civilização Maia – período pós-clássico` | English `Maya` → `Maia`; stray space `pós -clássico` |
| 149 | `Dionysius_Exiguus` | Dionysius Exiguus, inventor of Anno Domini | `Dionísio Exiguus, inventor de Anno Domini` | `Dionísio, o Exíguo, inventor do Anno Domini` | Latin `Exiguus` → `o Exíguo`; `de` → `do` |
| 150 | `Umayyad_c` | Umayyad | `UMAYYAD` | `Omíada` | Untranslated all-caps English `UMAYYAD` |
| 158 | `maya_calendar` | Calculated beginning of Maya calendar August 11, 3114 B.C.E. | `Início calculado do calendário Maya 11 de agosto de 3114 AEC.` | `Início calculado do calendário maia em 11 de agosto de 3114 AEC` | English `Maya` → `maia`; `AEC.` |
| 162 | `joseph_jacob_reunited` | Joseph and Jacob reunited in Egypt – 1728 B.C.E. (Gen 45:11; 47:9) | `Joseph e Jacob se reuniram no Egito - 1728 AEC. (Gn 45:11; 47: 9)` | `José e Jacó reunidos no Egito – 1728 AEC (Gên. 45:11; 47:9)` | English `Joseph e Jacob`; `AEC.`; `47: 9`; `Gn` → JW `Gên.` |
| 166 | `argenteus` | Codex Argenteus c. 505 | `Codex Argenteus c. 505` | `Códice Argenteus c. 505` | Latin `Codex` → `Códice` |
| 230 | `Augustus` | Augustus | `Augustus` | `Augusto` | Untranslated Latin/English `Augustus` |
| 239 | `Sarah` | Sarah | `Sarah` | `Sara` | English spelling `Sarah` → JW PT `Sara` |
| 245 | `Ammon` | Ben-ammi (Ammon) | `Ben-Ami (amonitas)` | `Ben-Ami (Amom)` | Demonym `(amonitas)` instead of ancestor/nation `(Amom)` |
| 253 | `Reuben` | Reuben | `Reuben` | `Rúben` *(2015 NWT) / `Rubem` (1984 NWT)* | Untranslated English `Reuben` |
| 265 | `Benjamin` | Benjamin | `Benjamin` | `Benjamim` | Untranslated English `Benjamin` (`-n` → `-m`) |
| 365 | `Judith` | Judith? | `Judith?` | `Judite?` | English `Judith` → JW PT `Judite` |
| 372 | `Irad` | Irad | `Irad` | `Irade` | English `Irad` → JW PT `Irade` (Gen 4:18) |
| 373 | `Mehujael` | Mehujael | `Mehujael` | `Meujael` | English `Mehujael` → JW PT `Meujael` (Gen 4:18) |
| 497 | `Julius` | Julius | `Julius` | `Júlio` | Untranslated Latin/English `Julius` |
| 500 | `Galba-Otho-Vitellius` | Galba, Otho and Vitellius (Year of the Four Emperors) | `Galba, Otho e Vitellius (ano dos quatro imperadores)` | `Galba, Otão e Vitélio (Ano dos Quatro Imperadores)` | Untranslated Latin `Otho`, `Vitellius`; capitalization |
| 504 | `oxyrhynchus` | Oxyrhynchus Papyri | `Oxyrhynchus papyri` | `Papiros de Oxirrinco` | Untranslated English `Oxyrhynchus papyri` |
| 505 | `p52` | Papyrus P52 | `Papyrus p52` | `Papiro P52` | Untranslated `Papyrus`; lowercase `p52` |
| 512 | `Copernicus` | Nicolaus Copernicus | `Nicolaus Copernicus` | `Nicolau Copérnico` | Latin/English name → `Nicolau Copérnico` |
| 518 | `western-han_c` | Western Han | `Western Han` | `Han Ocidental` | Untranslated English `Western Han` |
| 527 | `Genghis` | Genghis Khan | `Genghis Khan` | `Gengis Khan` | English spelling `Genghis` → `Gengis` |
| 532 | `Mamluk_c` | Mamluk Sultanate | `Sultanato Mamluk` | `Sultanato Mameluco` | Untranslated `Mamluk` → `Mameluco` |

### B. Footnotes Cluster (L349–L369 — 15 flagged rows; L353, L363, L367, L368 clean, L354 in Section 2)

| Line | Key | Current `text` | Proposed Fix | Issues |
|---:|---|---|---|---|
| 349 | `Ham_fn` | `1) Egípcios: Salmos 105: 23` | `1) Egípcios: Salmo 105:23` *(or `Salmos 105:23`)* | Stray space `105: 23` |
| 350 | `Canaan_fn` | `2) Canaanites: Josué 13: 3` | `2) Cananeus: Josué 13:3` | English `Canaanites`; stray space `13: 3` |
| 351 | `Aram_fn` | `3) Arãmeanos: Hosea 12:12` | `3) Arameus: Oseias 12:12` | Garbled **`Arãmeanos`**; untranslated **`Hosea`** |
| 352 | `Elam_fn` | `4) Elamites: Ezra 4:9` | `4) Elamitas: Esdras 4:9` | English `Elamites`, `Ezra` |
| 355 | `Cush_fn` | `7) Etiópia [Cushite]: 2 Reis 19: 9` | `7) Etíopes [Cuxitas]: 2 Reis 19:9` | Country `Etiópia` → `Etíopes`; English `[Cushite]` → `[Cuxitas]`; `19: 9` |
| 356 | `Edom_fn` | `8) Edomitas: Números 20: 14-17` | `8) Edomitas: Números 20:14-17` | Stray space `20: 14-17` |
| 357 | `Moab_fn` | `9) Moabitas: Deuteronômio 23: 3, 4` | `9) Moabitas: Deuteronômio 23:3, 4` | Stray space `23: 3, 4` |
| 358 | `Ammon_fn` | `10) Amonitas: Josué 12: 2` | `10) Amonitas: Josué 12:2` | Stray space `12: 2` |
| 359 | `Midian_fn` | `11) Midianites: Números 31: 2, 3` | `11) Midianitas: Números 31:2, 3` | English `Midianites`; `31: 2, 3` |
| 360 | `Amalek_fn` | `12) Amalekites: 1 Samuel 15: 2` | `12) Amalequitas: 1 Samuel 15:2` | English `Amalekites`; `15: 2` |
| 361 | `Teman_fn` | `13) Temanitas: Jó 42: 7` | `13) Temanitas: Jó 42:7` | Stray space `42: 7` |
| 362 | `Sidon_fn` | `14) Sindonianos: Zacarias 9: 2` | `14) Sidônios: Zacarias 9:2` | Typo **`Sindonianos`** → **`Sidônios`**; `9: 2` |
| 364 | `Jebusite_fn` | `16) Jebusitas: Josué 15:63` | `16) Jebuseus: Josué 15:63` | JW PT demonym is `Jebuseus` (not `Jebusitas`) |
| 366 | `Lud_fn` | `17) Lydians: 1 Crônicas 1:17` | `17) Lídios: 1 Crônicas 1:17` | English `Lydians` |
| 369 | `Hivite_fn` | `20) Hivitas [Gibeon]: Joshua 9: 3, 7` | `20) Heveus [Gibeão]: Josué 9:3, 7` | `Hivitas` → `Heveus`; English `Gibeon`, `Joshua`; `9: 3, 7` |

---

## 4. Era / Circa / Verse Markers & JW Portuguese NWT Consistency

### A. Era Markers (`AEC` / `EC` vs. `a.E.C.` / `E.C.`)
Verified on `jw.org/pt`: modern JW Portuguese timelines and *Tradução do Novo Mundo* articles widely use **`AEC` / `EC`** (already present on L5 `AEC`, L6 `EC`, and L457–L463 `607 AEC`…`1914-1918 EC`), while some *Bíblia de Estudo* / older publications use dotted **`a.E.C.` / `E.C.`** (or `A.E.C.` / `E.C.`). Currently the file mixes **16 different era variants** across unchecked rows:
- **Untranslated English `B.C.E.` / `B.C.E` / `C.E.` / `CE` / `BC`**:
  - `B.C.E.`: L13 (`moses2`), L21 (`timespan_judges`), L44 (`event_destruction_samaria`), L78 (`confucius`: also `C.551-C.479`), L80 (`moses_escape`), L81 (`10plagues`: `B.C.E` no period), L467 (`430years`).
  - `C.E.` / `CE`: L30–L31 (`ww1`, `ww2` — remove unrequested `C.E.` not in English), L38 (`missionary3` — also capitalize `Viagem Missionária`), L39 (`caesarea`), L57 (`69weeks3`: also `3: 1` → `3:1`), L108 (`Ptolemy`: also `c 100` → `c. 100`), L112 (`Josephus`), L124 (`three-kingdoms`), L125 (`sixteen-kingdoms`), L145 (`mongol_empire` — remove unrequested `C.E.`), L468 (`eastern-han`), L469 (`northern-dynasties`), L470 (`southern-dynasties`).
  - `BC`: L121 (`western-zhou`), L122 (`qin-dynasty`).
- **Garbled hybrid `A.C.E.`**: L27 (`exile`: `607 a 537 A.C.E. - 70 anos`).
- **Stray trailing period on `AEC.` / `EC.`**: L20 (`wilderness`), L26 (`jesus_life`), L42 (`event_exodus`: also `Nisan 14` → `14 de nisã`), L45 (`event_destruction_jerusalem1`: also `4: 5` → `4:5`), L46 (`event_temple_rebuilt`), L49 (`event_1914`: also lowercase `reino` → `Reino`), L161 (`tres_zapotes`: `3 de setembro de 32 AEC`).
- **Secular `aC` / `CE` mix**: L43 (`event_division_kingdom`), L106 (`Herodotus`: also `as histórias` → `As Histórias`), L107 (`Aristotle`), L109 (`Pythagoras`), L110 (`Plato`), L111 (`Socrates`), L120 (`shang-dynasty`), L123 (`western-han`: `207 aC - 9 CE`), L130 (`Ashoka`), L466 (`eastern-zhou`).

### B. Stray Spaces in Verse Refs (`:\s+\d`) & Citation Markers
*(Rows not already counted in Sections 1–3)*
- **Stray space after colon**: L23 (`temple2`: `1 reis 6: 1` → `1 Reis 6:1`), L84 (`Alexander`: `Daniel 11: 3` → `Daniel 11:3`), L94 (`king_north4`: `Daniel 11: 32-39` → `Daniel 11:32-39`), L139 (`armageddon`: `Isaías 13: 9` → `Isaías 13:9`), L140 (`millennium`: `5: 9`, `20: 4`), L141 (`great_crowd`: `7: 9`, `37: 9-11`), L179 (`tribulation`: `12: 1`, `Mt` → `Mat.`), L464 (`7times`: `Apocalipse 12: 9` → `Apocalipse 12:9`), L465 (`affliction2`: `Atos 7: 6` → `Atos 7:6`).
- **JW citations**:
  - L95 (`king_north5`): `Rússia desde 2017 (W20 maio)` → `(w20 maio)` or `(w20.05)` (lowercase `w`).
  - L135 (`peace_security`): `QfR 26/2, 25/11` → keep `QfR` or localize to Portuguese JW `PdL` (*Perguntas dos Leitores*) — see `PT-4`.

### C. JW Portuguese NWT Terminology & 1984 vs. 2015 Name Alignment
Verified on `jw.org/pt` (*Tradução do Novo Mundo*, 2015 revised edition):
- **L96 (`time_of_end`)**: `Conclusão do sistema das coisas (Mateus 24: 3), os últimos dias (2 Timóteo 3: 1)` → JW PT Matthew 24:3 uses **`terminação do sistema de coisas`** (and fix `24: 3` → `24:3`, `3: 1` → `3:1`).
- **L74, L134, L139–L141, L464**: All 6 already consistently use **`Apocalipse`** (matching 2015 PT NWT).
- **2015 NWT vs. 1984 NWT biblical names** (see `PT-3`):
  - L184 (`Kenan`): `Cainã` → `Quenã (Cainã)` (Gen 5:9 uses `Quenã`; Luke 3:37 uses `Cainã`; English has `Kenan (Cainan)`).
  - L185 (`Mahalalel`): `Malaleel` (1984) → **`Maalalel`** (2015 NWT Gen 5:12).
  - L188 (`Methuselah`): `Metusalém` (1984) → **`Matusalém`** (2015 NWT Gen 5:21).
  - L249 (`Leah`): `Leia` (1984) → **`Lia`** (2015 NWT Gen 35:23 / 46:15).
  - L258 (`Zebulun`): `Zebulão` (1984) → **`Zebulom`** (2015 NWT).
  - L328 (`Cush`): `Cuche` (1984) → **`Cuxe`** (2015 NWT Gen 10:6).
  - L378 (`Tubal-cain`): `Tubal-caim` → **`Tubalcaim`** (2015 NWT Gen 4:22).
  - L425 (`Hosea`): `Oséias` (pre-1990 Orthographic Agreement) → **`Oseias`** (2015 NWT, matching L424 `Oseias`).
- **L319–L327 (`Jebusite`–`Hamathite`, 9 rows)**: Currently lowercase plural (`jebuseus`, `amorreus`, `girgaseus`, `heveus`, `arqueus`, `sineus`, `arvadeus`, `zemareus`, `hamateus`) whereas English keys are capitalized singular (`Jebusite`, `Amorite`, ..., `Hamathite`). Standardize to capitalized singular **`Jebuseu`**, **`Amorreu`**, **`Girgaseu`**, **`Heveu`**, **`Arqueu`**, **`Sineu`**, **`Arvadeu`**, **`Zemareu`**, **`Hamateu`** (matching Gen 10:16–18 JW PT singular forms).

---

## 5. Grammar, Capitalization, Word Order & Typography

| Line | Key | Current `text` | Proposed Fix | Issue |
|---:|---|---|---|---|
| 34 | `caleb` | `Mais de 85 anos` | `mais de 85 anos` | Capitalized start despite lowercase English `more than 85 years` |
| 52 | `gutenberg` | `Gutenberg Bíblia impressa 1455` | `Bíblia de Gutenberg impressa em 1455` | English word order `Gutenberg Bíblia` |
| 56 | `king_james` | `King James Bíblia 1611` | `Bíblia King James 1611` | English word order `King James Bíblia` |
| 61 | `declaration_independence` | `Declaração de Independência de 13 Colônias na América 1776` | `Declaração de Independência das 13 colônias na América, 1776` | `de 13 Colônias` → `das 13 colônias` |
| 66 | `jehovahs_witnesses` | `Os estudantes da Bíblia adotam um novo nome - Testemunhas de Jeová (Isaías 43:10, 12) em Columbus, Ohio, 1931` | `Os Estudantes da Bíblia adotam um novo nome – Testemunhas de Jeová (Isaías 43:10, 12) em Columbus, Ohio, 1931` | Capitalize `Estudantes da Bíblia`; hyphen → en-dash |
| 68 | `new_world_translation1` | `Tradução do Novo Mundo das Escrituras Sagradas, lançado em Manchester, Inglaterra em 18 de junho de 1960, reintroduz o nome Jeová em muitas partes da Bíblia` | `“Tradução do Novo Mundo das Escrituras Sagradas”, lançada em Manchester, Inglaterra, em 18 de junho de 1960, reintroduz o nome Jeová em muitas partes da Bíblia` | Masc. `lançado` → fem. **`lançada`** (agreeing with *Tradução*); missing quotes |
| 90 | `king_south2` | `Império Britânico 1870, poder mundial anglo-americano desde 1914` | `Império Britânico 1870, Potência Mundial Anglo-Americana desde 1914` | `poder` → JW PT `Potência Mundial Anglo-Americana` |
| 144 | `holy_roman_empire_c` | `Sacro Império Romano - conhecido como Sacro Império Romano da nação alemã após 1512` | `Sacro Império Romano – conhecido como Sacro Império Romano da Nação Alemã após 1512` | Capitalize `Nação Alemã`; hyphen → en-dash |
| 154 | `al-azhar` | `A Universidade Al-Azhar está estabelecida no Cairo` | `Universidade Al-Azhar é fundada no Cairo` *(or `é estabelecida`)* | Stative `está estabelecida` → historical event `é fundada` / `é estabelecida` |
| 155 | `Ibn-Sina` | `Ibn sina ou avicena` | `Ibn Sina ou Avicena` | Lowercase proper names `sina`, `avicena` |
| 173 | `francia` | `c. 481/509 – 843, Merovíngio até 751, depois Carolíngio` | `c. 481/509 – 843, Merovíngios até 751, depois Carolíngios` | Plural dynastic names `Merovíngios` / `Carolíngios` |
| 176 | `black_death` | `Peste negra 1346-1353` | `Peste Negra 1346-1353` | Capitalize historical event `Peste Negra` |
| 180 | `timeline_created` | `Esta linha do tempo é criada em 2023, o ano mais quente da história da humanidade e os últimos 125.000 anos` | `Esta linha do tempo foi criada em 2023, o ano mais quente da história da humanidade e dos últimos 125.000 anos` | Present `é criada` → past `foi criada`; missing preposition `dos últimos` |
| 507 | `ming-dynasty_c` | `Dinastia Ming na China Imperial` | `Dinastia Ming na China imperial` | Lowercase adjective `imperial` |
| 511 | `western-xia_c` | `Xia ocidental` | `Xia Ocidental` | Capitalization consistency with L519 `Han Oriental` |
| 516 | `western-zhou_c` | `Zhou ocidental` | `Zhou Ocidental` | Capitalization consistency with L519 `Han Oriental` |
| 517 | `eastern-zhou_c` | `Zhou oriental` | `Zhou Oriental` | Capitalization consistency with L519 `Han Oriental` |
| 522 | `northern-dynasties_c` | `Dinastias do norte` | `Dinastias do Norte` | Capitalize `Norte` |
| 523 | `southern-dynasties_c` | `Dinastias do sul` | `Dinastias do Sul` | Capitalize `Sul` |
| 525 | `byzantine_empire_c` | `Império bizantino` | `Império Bizantino` | Capitalization consistency with L526 `Império Otomano`, L528 `Império Inca`, L529 `Império Gupta` |
| 531 | `Abbasid_c` | `Califado abássido` | `Califado Abássida` | Wrong gender/ending **`abássido`** → **`Abássida`** |

---

## Questions Before Applying Changes

1. **PT-1**: Apply all unambiguous fixes in Sections 1–3 & 5 (factual/copy-paste/dropped-content/hallucination fixes for `Tang`, `Ur III`, `Barak`, `Joiada`, `Metusael`, `Onri e Tibni juntos`, `Song do Sul`/`Song do Norte`, and Italian `Sovrani`; severe MT voice/idiom blunders; untranslated English/Latin terms; footnotes L349–L369; stray spaces in verse refs `:\s+\d`; and grammar/capitalization)?
2. **PT-2**: **Era markers (`AEC` / `EC` vs. `a.E.C.` / `E.C.`)**: Standardize all 40+ mixed era strings (`B.C.E.`, `C.E.`, `A.C.E.`, `a.c.e`, `E.E.`, `AEC.`, `EC.`, `aC`, `dC`, `AD`, `BC`, `CE`, `c.e.`) to **`AEC` / `EC`** (matching L5–L6, L457–L463, and modern `jw.org/pt` timelines), or to dotted **`a.E.C.` / `E.C.`** (also seen in `jw.org/pt` study editions)?
3. **PT-3**: **JW Portuguese NWT edition (2015 *Bíblia de Estudo* vs. 1984 *TNM*)**: Align all biblical names and orthography with the **2015 revised Portuguese NWT** on `jw.org/pt` — `Quenã (Cainã)` (L184), `Maalalel` (L185), `Matusalém` (L188), `Lia` (L249), `Rúben` (L253), `Zebulom` (L258), `Cuxe` (L328), `Tubalcaim` (L378), `Oseias` (L425), `terminação do sistema de coisas` (L96), and keep **`Apocalipse`** (already consistent across L74, L134, L139–L141, L464) — or retain 1984 NWT forms (`Leia`, `Zebulão`, `Cuche`, `Malaleel`, `Metusalém`)?
4. **PT-4**: **Abbreviations & compact labels**: Keep compact **`c.`** for circa (fixing `C.563`/`c 100` → `c.`), standardize Daniel 11 verse markers to **`(v. 5)`** (replacing `(V5)`/`(v15, 16)`/`(v28)`), use **`Viagem Missionária`** (standard JW PT) or keep **`Jornada Missionária`** (L35, L37, L38), and localize **`QfR`** (`L135`) to Portuguese JW **`PdL`** (*Perguntas dos Leitores*) or keep **`QfR`**?
