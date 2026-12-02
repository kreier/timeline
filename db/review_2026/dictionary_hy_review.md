# Audit & Proposed Fixes for `db/dictionary_hy.csv` (Branch `6.12`)

## Applied Status (2026-12-02, branch `6.12`)

- **Updated rows:** **268** active rows (`text` column `row[1]` only; header row, 33 `deprecated` rows, and all non-text columns `c != 1` preserved unchanged; 573 total lines, 15 columns per row, LF `\n` line endings).
- **Confirmed decisions applied:**
  - **HY-1:** Applied all critical factual, Google Translate homonym, dropped-content, ZWSP (`\u200b`) removal, cuneiform (`gilgamesh` — 3/3 cuneiform parity across `gilgamesh`, `ur3`, `hammurabi`), `Barak` (`Բարակ, Դեբորա, Հայել`), and untranslated-English fixes (Sections 1–3 & 5).
  - **HY-2:** Standardized all era markers to JW Armenian NWT `մ.թ.ա.` (B.C.E.) and `մ.թ.` (C.E.) while preserving the intentional dative `Մ. թ. ա. 607 թ.-ին` style on the Daniel 2 table (`L457–L463`); standardized all circa markers (`c.`, `C.`, `C`, `գ.`) to `մոտ` and English `(v5)`/`(V10)` verse markers to `(հ. 5)`.
  - **HY-3:** Standardized Bible book names and JW Armenian NWT terminology (`Գործեր`, `Գաղատացիներ`, `1 Թեսաղոնիկեցիներ`, `2 Օրենք`, `Օսեե`, `L141` `Մեծ բազմությունը`, `L165` `Երկաթե սրունքներ`, `L188/193/199` `Մաթուսաղա`/`Սաղա`/`Թարա`, `L308/309/312` `Հեկսան`/`Մադան`/`Սովե`, `L395` `Ամրի և Թաբնի միասին`) while keeping verified `L386` `Գոթողիա թագուհի`.
  - **HY-4:** Standardized all 20 rows using Classical digraph `եւ` to Reformed Eastern Armenian `և`, and normalized Armenian verjaket `։` (U+0589) in footnote verse references (`L349–L369`) to ASCII `:`.

## Summary of Findings

Out of **539 active** translatable rows in [dictionary_hy.csv](../dictionary_hy.csv) (plus 33 `deprecated` rows), **143** are marked `checked=True` (mainly Genesis 5/11, Keturah/Ishmael names, Kings & Prophets, Daniel 2 table, and empire date spans) and **396** are `checked=False`. Across all active rows, **261 active rows** have confirmed issues — one of the highest defect rates in the repo — including severe Google Translate homonym disasters (`Ham` → "pork", `China` → "shirt/cover", `Genghis Khan` → "lamentable", `Reuben` → "ruble", `Korah` → "Korea", `Saul` → "love/cream", `Jair` → "horse", `years` → "month", `Sixteen kingdoms` → "Sixty kingdoms", `Ezekiel 38:1` → "Ezeki state 3"), dropped content/cuneiform/verses, flipped BCE→CE dates, ~60 untranslated English/Latin entries, zero-width spaces (`\u200b`), and mixed era/circa/Bible-book conventions.

> **Intentional layout choices preserved (not flagged):**
> - **Armenian singular after numerals (`L7–L10`):** `month`/`months` (`ամիս`) and `day`/`days` (`օր`) are intentionally singular because Armenian uses singular nouns after numbers > 1.
> - **King age split (`L19`/`L50`):** `became_king` (`դառնում է թագավոր`) + `age_kings` (`տարեկանում`) forms natural Armenian word order (`<N> տարեկանում դառնում է թագավոր`).
> - **Daniel 2 three-line SOV block (`L454–L456`, `checked=True`):** `Առաջին համաշխարհային պատերազմի` / `ընթացքում (մ. թ. 1914-1918) առաջ է գալիս` / `անգլո-ամերիկյան աշխարհակալ ուժը` intentionally reorders verb and subject across three stacked lines with `(մ. թ. 1914-1918)` inserted for clarity.

| Issue Category | Affected Active Rows | Examples |
|---|---:|---|
| **1. Critical factual, dropped-content, copy-paste & missing-era bugs** | 14 | `years` (L17): **`ամիս`** ("month"!); `event_division_kingdom` (L43): **`997 մ.թ.`** (**BCE flipped to CE**); `sixteen-kingdoms` (L125): **`Վաթսուն`** ("Sixty" instead of Sixteen); `Barak` (L208): **dropped Deborah & Jael**; `gilgamesh` (L117): **dropped cuneiform** `𒇽𒆥𒄄𒀀𒀝𒂵` + pluralized; `new_world_translation1` (L68): **truncated mid-quote** (dropped "reintroduces the name Jehovah..."); `tribulation` (L179): **dropped `Matt 24:21`** + `\u200b`; `ww1` (L30): dropped "World War" (`I - 1914-1918 C.E.`); `jehovahs_witnesses` (L66): `Օհայո, Օհայո` (dropped Columbus); `king_north5` (L95): dropped `w20` |
| **2. Severe Google Translate & homonym blunders** | 66 | `Ham` (L315): **`Խոզապուխտ`** ("pork"); `China` (L520–521): **`Շապիկ`** ("shirt/cover"); `Genghis` (L527): **`Ողբալի`** ("lamentable"); `gog_of_magog` (L136): **`Եզեկի նահանգ 3`** ("Ezeki state 3" for Ezekiel 38:1); `Reuben` (L253): **`Ռուբլի`** ("ruble"); `Korah` (L290): **`Կորեա`** ("Korea"); `Jair` (L211): **`Ձի`** ("horse"); `Saul` (L218): **`Սեր`** ("love/cream"); `Israel` (L238): **`Նսեմ`** ("dim/faint"); `Mishma` (L298): **`Ոչխար`** ("sheep"); `Eliphaz` (L285): **`Տոհմ`** ("clan"); `Mizzah` (L283): **`Մածուցիկ`** ("viscous"); `tang-dynasty1_c` (L128): **`Շիվ`** ("twig"); `southern/northern-song_c` (L509–510): `Հարավային/Հյուսիսային երգ` ("song/music"); `watchtower` (L65): `ժամացույցի աշտարակի ... հերոս` ("Clock Tower ... hero"); `69weeks3` (L57): bogus `ԵԽ`; `king_south` (L88): `մարտական ​​ակտուալ` + `\u200b`; `joseph_sold`/`joseph_jacob_reunited` (L82, L162): `Հովսեփը ոզեֆը` |
| **3. Untranslated English/Latin, footnotes (`*_fn`) & Anglicized proper names** | 83 | 58 rows with raw English/Latin (`Joshua`, `Tubal-cain`, `Vespasian`, `Inca Empire`, `Umayyad`, `Abbasid Caliphate`, `Teotihuacan`, `Qing Dynasty`, `Dead Sea Scrolls`, `Codex Sinaiticus`, `Codex Vaticanus`, `Leningrad Codex`, `John ոն`, `King եյմս`, `Journey անապարհորդություն`, etc.) + 25 non-Armenian/English-calqued proper names & footnotes (`Գիրգաշիտ`, `Հիվիտ`, `Արկիտե`, `Սինիտ`, `Արվադիտ`, `Զեմարիտ`, `Համաթիտ`, `Քեյլեբ`, `Ռեյչել`, `Բենջամին`, `Յաֆեթ`, `Ջոկտան`, `Ջերա`, `Ջոբաբ`, `Ջաբալ`, `Ջուբալ`, `Ջուդիթի՞ն։`, `Էզրա`, `Էսեր`, `9) Մովաբացիներ. Բ Օրինաց...`, `11) մադիանացիներ`, `7) Եթովպացի [քուշի]`) |
| **4. Era markers, circa (`c.`/`գ.`), verse markers & JW NWT consistency** | 54 | Mixed `Ք.ա.`/`Ք.Ե.` (L5–6), `B.C.E.`/`B.C.e.`/`b.c.e.`, `C.E.`/`CE`/`C.E:`, `մ.թ.ա.`/`մ.թ.`, truncated `մ` (L468, L470), and spurious `C.E.` on AD dates (L31, L77, L145); mixed `c.`/`C.`/`C`/`գ.` instead of `մոտ`; raw `(v5)`/`(V10)`/`(V28)`/`(V30B)`/`(V31A)`; stray spaces in refs (`4: 5`, `7: 4`); non-NWT book names (`Գործք` vs. `Գործեր`, `Գաղատացիս` vs. `Գաղատացիներ`, `Թեսաղոնիկեցիս` vs. `Թեսաղոնիկեցիներ`, `Բ Օրինաց` vs. `2 Օրենք`, `Ովսեա` vs. `Օսեե`) and `Մեծ ամբոխը` (L141) vs. NWT `Մեծ բազմությունը` |
| **5. Grammar, orthography (`եւ`→`և`), punctuation & capitalization** | 44 | 20 rows with Classical digraph `եւ` vs. Eastern Armenian `և`; Armenian `։` vs. ASCII `:` in footnote refs (L349–369); hyphen-space artifacts (`Tischendorf- ը`, `Silas- ի`); backtick `` `1728 `` (L162); definite `-ը`/`-ն` or genitive `-ի` on standalone names (`Հովսեփը`, `Ռեբեկան`, `Լաբանի`, `Եսավը`, `Օլիբաման`, `Ալ-Ղազալին`); `Գալիլեա Գալիլե` (L513); `դեպի` ("towards") for `to` ("until", L11, L24); `թ`/`թթ` missing periods; Classical `-այ` endings on `checked=True` L188/193/199 |

---

## 1. Critical Factual, Dropped-Content, Copy-Paste & Missing-Era Bugs

| Line | Key | English | Current `text` | Proposed Fix | Issue |
|---:|---|---|---|---|---|
| 4 | `pdf_subject` | Timeline of human history from 4000 B.C.E. to present | `Մարդկության ժամանակացույց` | `Մարդկության պատմության ժամանակագրությունը մ.թ.ա. 4000 թ.-ից մինչ օրս` | **Truncated**: dropped `from 4000 B.C.E. to present` |
| 17 | `years` | years | `ամիս` | `տարի` | **Copy-paste / wrong word**: `ամիս` means **"month"** (duplicate of L7–8 `month`/`months`)! |
| 30 | `ww1` | World War I – 1914–1918 | `I - 1914-1918 C.E.` | `Առաջին համաշխարհային պատերազմ — 1914–1918` | **Dropped "World War"** (`I - ...`) + spurious `C.E.` |
| 43 | `event_division_kingdom` | Division of Israel 997 B.C.E. | `Իսրայելի բաժին 997 մ.թ.` | `Իսրայելի բաժանումը՝ մ.թ.ա. 997 թ.` | **BCE flipped to CE** (`997 մ.թ.` instead of `մ.թ.ա. 997`) + `բաժին` ("share/section") → `բաժանումը` |
| 62 | `tischendorf` | Tischendorf discovers the Codex Sinaiticus from the 4th century in 1844 | `Tischendorf- ը 1844-ին հայտնաբերում է Codex Sinaiticus- ը` | `Տիշենդորֆը 1844 թ.-ին հայտնաբերում է 4-րդ դարի Սինայական ձեռագիրը` | **Dropped `from the 4th century`** + untranslated `Tischendorf` & `Codex Sinaiticus` + `- ը` spacing |
| 66 | `jehovahs_witnesses` | The Bible Students adopt a new name – Jehovah’s Witnesses (Isaiah 43:10, 12) in Columbus, Ohio, 1931 | `Աստվածաշունչ ուսումնասիրողները նոր անուն են ընդունում. Եհովայի վկաներ (Եսայիա 43:10, 12) Օհայո, Օհայո, 1931 թ` | `Աստվածաշունչ ուսումնասիրողները նոր անուն են ընդունում՝ Եհովայի վկաներ (Եսայիա 43:10, 12), Կոլումբուս, Օհայո, 1931 թ.` | **Dropped `Columbus`** → duplicated `Օհայո, Օհայո` |
| 68 | `new_world_translation1` | “New World Translation of the Holy Scriptures” released in Manchester, England on June 18, 1960, reintroduces the name Jehovah in many parts of the Bible | `1960-ի հունիսի 18-ին Անգլիայի «Մանչեսթեր» -ի «Սուրբ Գրությունների» նոր աշխարհը թողարկվեց «Նոր աշխարհը` | `«Սուրբ Գրությունների նոր աշխարհ թարգմանությունը» թողարկվում է Մանչեսթերում (Անգլիա) 1960 թ. հունիսի 18-ին՝ վերականգնելով Եհովա անունը Աստվածաշնչի բազմաթիվ հատվածներում` | **Severely truncated mid-quote** (dropped entire clause about reintroducing Jehovah's name) + garbled repetition |
| 85 | `persia` | Cyrus the Great, Cambyses II, Darius I 490 B.C.E., Xerxes I 480 B.C.E. (husband of Esther, Daniel 11:2) | `Cyrus the Great, Cambyses II, Darius I 490 մ.թ.ա., Xerxes I 480 մ.թ.ա. (Եսթեր, Դանիել 11: 2)` | `Կյուրոս Մեծ, Կամբյուսես II, Դարեհ I մ.թ.ա. 490 թ., Քսերքսես I մ.թ.ա. 480 թ. (Եսթերի ամուսինը, Դանիել 11:2)` | **Dropped `husband of`** + 4 untranslated English royal names + `11: 2` space |
| 95 | `king_north5` | Russia since 2017 (w20 May) | `Ռուսաստանը 2017 թվականից (մայիսի)` | `Ռուսաստանը 2017 թ.-ից (w20 մայիս)` | **Dropped `w20`** leaving `(մայիսի)` ("of May") |
| 117 | `gilgamesh` | Gilgamesh and Aga 𒇽𒆥𒄄𒀀𒀝𒂵 | `Գիլգամեշներ եւ Ագա` | `Գիլգամեշ և Ագա 𒇽𒆥𒄄𒀀𒀝𒂵` | **Dropped Sumerian cuneiform** + wrong plural `Գիլգամեշներ` ("Gilgameshes") |
| 125 | `sixteen-kingdoms` | Sixteen kingdoms 304-439 C.E. | `Վաթսուն թագավորություններ 304-439 մ.թ.` | `Տասնվեց թագավորություն 304-439 մ.թ.` | **`Վաթսուն` = "Sixty" instead of "Sixteen" (`Տասնվեց`)**! |
| 179 | `tribulation` | The Great Tribulation (Mark 13:19; Daniel 12:1; Matt 24:21, 22) | `Մեծ նեղությունը (Մարկոս \u200b\u200b13:19; Դանիէլ 12.1; 22)` | `Մեծ նեղությունը (Մարկոս 13:19; Դանիել 12:1; Մատթեոս 24:21, 22)` | **Dropped `Matt 24:21`** + 2 ZWSP `\u200b` before `13:19` + `12.1` dot + Classical `Դանիէլ` |
| 208 | `Barak` | Barak, Deborah, Jael | `Բարագ` | `Բարակ, Դեբորա, Հայել` | **Dropped Deborah and Jael** + wrong consonant `Բարագ` (JW Armenian uses `Բարակ, Դեբորա, Հայել`) |
| 395 | `OmriTibni` | Omri and Tibni together | `Ամրի և Թաբնի` *(chk=True)* | `Ամրի և Թաբնի միասին` *(or keep compact — confirm)* | **Dropped `together`** (`միասին`) |

---

## 2. Severe Google Translate & Homonym Blunders

### A. Prose, Headlines & Historical Titles

| Line | Key | English | Current `text` | Proposed Fix | Issue |
|---:|---|---|---|---|---|
| 3 | `pdf_title` | 6,000 Years of Human History — A Timeline | `6000 տարի մարդկային պատմություն արտացոլվեց` | `Մարդկության պատմության 6000 տարիները — Ժամանակագրություն` | `"արտացոլվեց"` ("was reflected") from old English source `visualized` |
| 25 | `jesus_service` | 3.5 years of Jesus’ service, executed Nisan 14, 33 C.E. | `Հիսուսի ծառայության 3.5 տարի, մահապատժի ենթարկված Նիսան 14-րդ, 33 C.E:` | `Հիսուսի ծառայության 3,5 տարին, մահապատժի ենթարկվեց նիսանի 14-ին, մ.թ. 33 թ.` | Broken participle `մահապատժի ենթարկված` + `Նիսան 14-րդ` + trailing `:` + English `C.E` |
| 41 | `rome2` | Paul’s second imprisonment in Rome c. 65 C.E., 2 Timothy written, Paul executed | `Պողոսի երկրորդ բանտարկությունը Հռոմում գ. 65 մ.թ., 2 Տիմոթեոս գրված, Պողոսը մահապատժի է ենթարկել` | `Պողոսի երկրորդ բանտարկությունը Հռոմում մոտ մ.թ. 65 թ., գրվում է 2 Տիմոթեոսը, Պողոսը մահապատժի է ենթարկվում` | **Active voice `ենթարկել`** = "Paul executed [someone]" instead of passive `ենթարկվում`! |
| 42 | `event_exodus` | Exodus from Egypt on Nisan 14th, 1513 B.C.E. | `Եգիպտոսից Եգիպտոսից 14-րդ, 1513 B.C.e.` | `Ելքը Եգիպտոսից նիսանի 14-ին, մ.թ.ա. 1513 թ.` | **Duplicated `Եգիպտոսից Եգիպտոսից`** + dropped "Exodus" and "Nisan" + `B.C.e.` |
| 57 | `69weeks3` | Jesus starts his service 29 C.E. (Luke 3:1, 21) | `Հիսուսը սկսում է իր ծառայությունը ԵԽ 29-ին (Ղուկաս 3: 1, 21)` | `Հիսուսը սկսում է իր ծառայությունը մ.թ. 29 թ.-ին (Ղուկաս 3:1, 21)` | Bogus **`ԵԽ`** hallucinated for `C.E.` + `3: 1` space |
| 58 | `ransom` | Middle of week “sacrifice to cease” Daniel 9:27 | `Շաբաթվա կեսին «զոհաբերություն դադարեցնելու» Դանիելին 9:27` | `Շաբաթվա կեսին «զոհը կդադարի» (Դանիել 9:27)` | Garbled dative `Դանիելին` + infinitive phrasing |
| 60 | `columbus` | End of the pre-Columbian period in the Americas 1492 | `1492-ում գտնվող նախա-կոլումբիական շրջանի ավարտը` | `Ամերիկայում նախակոլումբոսյան շրջանի ավարտը՝ 1492 թ.` | Reads "pre-Columbian period located in 1492" + **dropped "in the Americas"** |
| 65 | `watchtower` | First issue of “Zion’s Watch Tower and Herald of Christ’s Presence” published in 1879 | `«Սիոնի ժամացույցի աշտարակի եւ Քրիստոսի ներկայության հերոս» -ի առաջին համարը լույս է տեսել 1879 թվականին` | `«Սիոնի Դիտարան և Քրիստոսի ներկայության ավետաբեր» ամսագրի առաջին համարը լույս է տեսել 1879 թ.` | **`Watch Tower` → `ժամացույցի աշտարակ`** ("Clock Tower"!) + **`Herald` → `հերոս`** ("hero"!) |
| 82 | `joseph_sold` | Joseph sold as a slave at the age of 17 – Gen 37:2 | `Հովսեփը ոզեֆը վաճառվել է որպես ստրուկ 17 տարեկան հասակում - Gen 37: 2` | `Հովսեփը վաճառվում է որպես ստրուկ 17 տարեկանում — Ծննդոց 37:2` | Corrupted doubled name **`Հովսեփը ոզեֆը`** ("Joseph ozef") + untranslated `Gen 37: 2` |
| 83 | `affliction` | 400-year affliction (Acts 7:6) – Ishmael 1913 B.C.E. | `400 տարվա բռնություն (Գործք 7: 6) - Իսմայել 1913 B.C.e` | `400 տարվա նեղությունը (Գործեր 7:6) — Իսմայել մ.թ.ա. 1913 թ.` | `բռնություն` ("violence") instead of `նեղություն` ("affliction", Acts 7:6 NWT) + `B.C.e` |
| 86 | `king_north` | Seleucus I Nicator (v5) Syria to Antiochus III (v10) and Seleucus IV (v18, 19) down to Octavian (v20) and Tiberius (v21-24) | `Seleucus i Nicator (v5) Սիրիա Անտիոքոս III (V10) եւ Seleucus IV (V18, 19) դեպի Օկտավյան (V20) եւ Tiberius (V21-24)` | `Սելևկոս I Նիկատոր (հ. 5)՝ Սիրիայից մինչև Անտիոքոս III (հ. 10) և Սելևկոս IV (հ. 18, 19), ապա Օկտավիանոս (հ. 20) և Տիբերիոս (հ. 21-24)` | Garbled `Սիրիա Անտիոքոս III` + untranslated names + `(v5)`/`(V10)` |
| 88 | `king_south` | Ptolemy I, II, III, IV (v11, 12), V (v15, 16) to the Battle of Actium 31 B.C.E. | `Ptolemy I, II, III, IV (V11, 12), v (v15, 16) մարտական \u200b\u200bակտուալ actium 31 b.c.e.` | `Պտղոմեոս I, II, III, IV (հ. 11, 12), V (հ. 15, 16)՝ մինչև Ակտիումի ճակատամարտը մ.թ.ա. 31 թ.` | **`մարտական ակտուալ`** ("combat actual") + 2 ZWSP `\u200b` + untranslated English |
| 90 | `king_south2` | British Empire 1870, Anglo-American World Power since 1914 | `British Empire 1870, անգլո-ամերիկյան աշխարհի իշխանությունը 1914 թվականից ի վեր` | `Բրիտանական կայսրություն 1870 թ., անգլո-ամերիկյան աշխարհակալ ուժը 1914 թ.-ից` | Untranslated `British Empire` + `աշխարհի իշխանությունը` (should match L456 `աշխարհակալ ուժը`) |
| 101 | `infliction1` / `affliction1` | 400-year affliction | `400 տարվա բռնություն` | `400 տարվա նեղությունը` | `բռնություն` ("violence") instead of `նեղություն` |
| 114 | `lachish_letters` | Lachish letters c. 590 B.C.E. | `Լաչիշ տառեր գ. 590 B.C.E.` | `Լաքիշի նամակները մոտ մ.թ.ա. 590 թ.` | **`տառեր`** ("alphabet letters") instead of `նամակներ` ("correspondence") + `Լաչիշ` |
| 128 | `tang-dynasty1_c` | Tang | `Շիվ` | `Թան` *(or `Թանգ`)* | **`Շիվ`** = "shoot / twig / switch" (homonym trap!) |
| 132 | `Angloamerica2` | The Anglo-American World Power is symbolized by the feet of iron mixed with clay in the prophecy in Daniel 2:33, 41-43 | `Անգլո-ամերիկացին խորհրդանշում է Դանիելում 2:33, 41-43-ում մարգարեության մեջ խառնած երկաթի ոտքերով` | `Անգլո-ամերիկյան աշխարհակալ ուժը խորհրդանշվում է Դանիել 2:33, 41-43-ի մարգարեության մեջ կավի հետ խառնված երկաթե ոտնաթաթերով` | `Անգլո-ամերիկացին` (a person!) + active `խորհրդանշում է` ("symbolizes") + `ոտքերով` vs. Daniel 2:33 NWT `ոտնաթաթեր` |
| 136 | `gog_of_magog` | Attack of Gog of Magog (Ezekiel 38:1, 2, 9-12, 18-23) | `Մագոգի Գոգի հարձակումը (Եզեկի նահանգ 3, 2, 9-12, 18-23)` | `Մագոգի Գոգի հարձակումը (Եզեկիել 38:1, 2, 9-12, 18-23)` | **`Եզեկի նահանգ 3`** ("Ezeki state 3") — mangled `Ezekiel 38:1`! |
| 137 | `sheep_goat` | Earth’s inhabitants are judged, separating sheep and goats (Matthew 25:31-33) | `Երկրի բնակիչները դատվում են, ոչխարներ եւ այծեր առանձնացնում են (Մատթեոս 25: 31-33)` | `Երկրի բնակիչները դատվում են, ոչխարները բաժանվում են այծերից (Մատթեոս 25:31-33)` | Active `առանձնացնում են` ("the sheep and goats separate [something]") + `25: 31-33` |
| 148 | `Teotihuacan` | Largest city in the Americas, pyramids built c. 200 C.E. | `Ամերիկայի ամենամեծ քաղաքը, բուրգերը կառուցում են գ. 200 C.E.` | `Ամերիկայի ամենամեծ քաղաքը, բուրգերը կառուցվել են մոտ մ.թ. 200 թ.` | Active `կառուցում են` ("the pyramids build") + `գ.` + `C.E.` |
| 153 | `Al-Khwarizmi` | al-Khwarizmi writes Al-Jabr (Algebra) | `al-khwarizmi- ն ասում է «Ալ-Յաբր» -ը (հանրահաշիվ)` | `Ալ-Խուարիզմին գրում է «Ալ-Ջաբր» (Հանրահաշիվ)` | `ասում է` ("says") instead of `գրում է` ("writes") + untranslated lowercase `al-khwarizmi` |
| 162 | `joseph_jacob_reunited` | Joseph and Jacob reunited in Egypt – 1728 B.C.E. (Gen 45:11; 47:9) | `Հովսեփը ոզեֆը եւ Հակոբը վերամիավորվեցին Եգիպտոսում \`1728 B.C.E. (Gen 45:11; 47: 9)` | `Հովսեփն ու Հակոբը վերամիավորվում են Եգիպտոսում — մ.թ.ա. 1728 թ. (Ծննդոց 45:11; 47:9)` | Corrupted `Հովսեփը ոզեֆը` + stray backtick `` ` `` + `Gen` + `47: 9` |
| 165 | `daniel2_iron_c` | Iron legs from Daniel 2 | `Երկաթե ոտքեր Դանիել 2-ից` | `Երկաթե սրունքներ Դանիել 2-ից` | Armenian NWT Daniel 2:33 specifically uses **`սրունքները`** ("legs/shins", distinct from `ոտնաթաթեր` "feet") |
| 509 | `southern-song_c` | Southern Song | `Հարավային երգ` | `Հարավային Սուն` | **`երգ`** = "song / music"! |
| 510 | `northern-song_c` | Northern Song | `Հյուսիսային երգ` | `Հյուսիսային Սուն` | **`երգ`** = "song / music"! |
| 520 | `three-kingdoms_c` | China | `Շապիկ` | `Չինաստան` | **`Շապիկ`** = "shirt / jacket / book cover"! |
| 521 | `sixteen-kingdoms_c` | China | `Շապիկ` | `Չինաստան` | **`Շապիկ`** = "shirt / jacket / book cover"! |
| 527 | `Genghis` | Genghis Khan | `Ողբալի` | `Չինգիս խան` | **`Ողբալի`** = "lamentable / mournful / pitiful"! |

### B. Garbled Proper Names & Biblical Homonyms (Judges, Kings, Genealogies & Roman Emperors)

*(Verified against `jw.org/hy` Armenian New World Translation and Ararat Bible)*

| Line | Key | English | Current `text` | Proposed Fix | Issue / Literal Meaning |
|---:|---|---|---|---|---|
| 211 | `Jair` | Jair | `Ձի` | `Հայիր` | **`Ձի`** = "horse" (NWT = `Հայիր`) |
| 212 | `Jephthah` | Jephthah | `Շֆթա` | `Հեփթայե` | Garbled (NWT = `Հեփթայե`) |
| 214 | `Elon` | Elon | `Տերոն` | `Եղոն` | Garbled (NWT = `Եղոն`) |
| 218 | `Saul` | Saul | `Սեր` | `Սավուղ` | **`Սեր`** = "love / cream" (NWT = `Սավուղ`) |
| 233 | `persia2` | Persia | `Պարսկերեն` | `Պարսկաստան` | **`Պարսկերեն`** = "Persian [language]" |
| 235 | `Haggai` | Haggai | `Հագ` | `Անգե` | Transliterated `Hag` (NWT = `Անգե`) |
| 238 | `Israel` | Israel | `Նսեմ` | `Իսրայել` | **`Նսեմ`** = "dim / faint / dull" |
| 240 | `Hagar` | Hagar | `Տական` | `Ագար` | Garbled (NWT = `Ագար`) |
| 241 | `Haran` | Haran | `Խավ` | `Խառան` | **`Խավ`** = "layer / nap" (NWT = `Խառան`) |
| 242 | `Reumah` | Reumah | `Ռեվա` | `Ռեումա` | Garbled (NWT Gen 22:24) |
| 243 | `Milcah` | Milcah | `Միլ` | `Մելքա` | Truncated / "mile" (NWT = `Մելքա`) |
| 244 | `Lot` | Lot | `Լերձում` | `Ղովտ` | Garbled (NWT = `Ղովտ`, matching L102) |
| 253 | `Reuben` | Reuben | `Ռուբլի` | `Ռուբեն` | **`Ռուբլի`** = "ruble" (currency!) |
| 257 | `Issachar` | Issachar | `Իսթար` | `Իսաքար` | Garbled / "Ishtar" (NWT = `Իսաքար`) |
| 261 | `Edom` | Edom | `Եռամիկոս` | `Եդոմ` | Nonsense (NWT = `Եդոմ`) |
| 272 | `Milcah3` | Pildash, Jidlaph | `Փալդասը, Հետլափն` | `Փեղդաս, Հեդլափ` | Garbled + definite suffixes `-ը`/`-ն` |
| 273 | `Tebah` | Tebah | `Արբան` | `Թաբեկ` *(or `Տեբախ`)* | Nonsense |
| 274 | `Gaham` | Gaham | `Հայհոա` | `Գահամ` | Garbled |
| 277 | `Mahalath` | Mahalath/ | `Մայելեթին՝/` | `Մահալաթ/` | Dative case `-ին` + bout `՝` + garbled |
| 278 | `Basemath` | Basemath | `Հիմծառկոտ` | `Բասեմաթ` | Nonsense compound from `Base` + `math`! |
| 279 | `Reuel` | Reuel | `Ռեէլա` | `Ռագուել` | Garbled (Gen 36:13 `Ռագուել`) |
| 281 | `Zerah` | Zerah | `Զայան` | `Զարա` *(or `Զարեհ`)* | Garbled (Gen 36:13) |
| 282 | `Shammah` | Shammah | `Շամմ` | `Շամմա` *(or `Սամմա`)* | Truncated |
| 283 | `Mizzah` | Mizzah | `Մածուցիկ` | `Մեզա` *(or `Միզզա`)* | **`Մածուցիկ`** = "viscous / sticky"! |
| 285 | `Eliphaz` | Eliphaz | `Տոհմ` | `Եղիփազ` | **`Տոհմ`** = "tribe / clan"! (NWT = `Եղիփազ`) |
| 290 | `Korah` | Korah | `Կորեա` | `Կորխ` *(or `Կորե`)* | **`Կորեա`** = "Korea"! (NWT = `Կորխ`) |
| 294 | `Jeush` | Jeush | `Շիշ` | `Հեուս` | **`Շիշ`** = "bottle"! (Gen 36:14) |
| 295 | `Jalam` | Jalam | `Հեգլոմ` | `Հեղոմ` *(or `Հագլամ`)* | Garbled (`Յեգղոմ` / `Հեղոմ`) |
| 298 | `Mishma` | Mishma | `Ոչխար` | `Մասմա` *(or `Միշմա`)* | **`Ոչխար`** = "sheep"! |
| 308 | `Jokshan` | Jokshan | `Նոքշան` *(chk=True)* | `Հեքսան` *(or `Յոքսան`)* | Likely `Յ→Ն` typo on `Յոքշան` (NWT 1 Chron 1:32 `Հեկսան`/`Հեքսան` — see HY-3) |
| 309 | `Medan` | Medan | `Մեդայել` *(chk=True)* | `Մադան` *(or `Մեդան`)* | Bogus `-ել` suffix (`Մեդայել` — see HY-3) |
| 312 | `Shuah` | Shuah | `Շուհի` *(chk=True)* | `Սովե` *(or `Շուա`)* | Non-standard `Շուհի` (see HY-3) |
| 315 | `Ham` | Ham | `Խոզապուխտ` | `Քամ` | **`Խոզապուխտ`** = "ham / pork"! (NWT = `Քամ`) |
| 404 | `Elijah` | Elijah | `Ալիխա` | `Եղիա` | Garbled (NWT = `Եղիա`) |
| 405 | `Elisha` | Elisha | `Ալիգա` | `Եղիսե` | Garbled (NWT = `Եղիսե`) |
| 497 | `Julius` | Julius | `Ուլուս` | `Հուլիոս` | Nonsense (`Ulus`) |
| 498 | `Caligula` | Caligula | `Կալիգա` | `Կալիգուլա` | Truncated (`caliga` = Roman boot) |
| 499 | `Nero` | Nero | `Անոր` | `Ներոն` | Nonsense |

---

## 3. Untranslated English/Latin, Footnotes (`*_fn`) & Proper Names

### A. Untranslated English/Latin Entries & Historical Figures (58 rows)

| Line | Key | English | Current `text` | Proposed Fix |
|---:|---|---|---|---|
| 14 | `temple1` | Nisan 1513 B.C.E. to Ziv 1034 B.C.E. | `Nisan 1513 B.C.E. ZIV 1034 B.C.E.` | `Մ.թ.ա. 1513 թ. նիսանից մինչև մ.թ.ա. 1034 թ. զիվ` |
| 35 | `missionary1` | First Missionary Journey of Paul, c. 47-48 C.E. with Barnabas and John Mark | `Պողոսի առաջին միսիոներական ճանապարհորդությունը, գ. 47-48 C.E. Բառնաբասով եւ John ոն Մարկով` | `Պողոսի առաջին միսիոներական ճանապարհորդությունը, մոտ մ.թ. 47-48 թթ., Բառնաբասի և Հովհաննես Մարկոսի հետ` |
| 36 | `circumcision` | Circumcision issue at Antioch, conference in Jerusalem c. 49 C.E. | `Թլփատության հարցը Անտիոքում քաղաքում, Երուսաղեմում կայացած գիտաժողով գ. 49 C.E.` | `Թլփատության հարցը Անտիոքում, խորհրդաժողով Երուսաղեմում մոտ մ.թ. 49 թ.` |
| 37 | `missionary2` | Second Missionary Journey c. 49-52 C.E. with Silas (Silvanus) | `Երկրորդ միսիոներական ճանապարհորդություն գ. 49-52 C.E Silas- ի հետ (Silvanus)` | `Երկրորդ միսիոներական ճանապարհորդությունը մոտ մ.թ. 49-52 թթ.՝ Սիղասի (Սիղվանոսի) հետ` |
| 51 | `vulgate` | Vulgate completed by Jerome (Latin translation of the Bible) c. 405 C.E. | `Վուլգատն ավարտեց Jerome (Աստվածաշնչի լատինական թարգմանությունը) գ. 405 C.E.` | `Վուլգատան ավարտվել է Հերոնիմոսի կողմից (Աստվածաշնչի լատիներեն թարգմանությունը) մոտ մ.թ. 405 թ.` |
| 53 | `erasmus` | Greek text of Christian Greek Scriptures published by Desiderius Erasmus of Rotterdam 1516 | `Քրիստոնեական Հունական Գրությունների հունարեն տեքստը Հրապարակված է Desiderius Erasmus- ի Rotterdam 1516` | `Քրիստոնեական Հունարեն Գրությունների հունարեն տեքստը հրատարակվել է Ռոտերդամցի Դեզիդերիուս Էրազմուսի կողմից 1516 թ.` |
| 55 | `tyndale` | English Bible translation by Tyndale 1536 | `Անգլերեն Աստվածաշնչի թարգմանություն, Tyndale 1536` | `Աստվածաշնչի անգլերեն թարգմանությունը Թինդալի կողմից, 1536 թ.` |
| 56 | `king_james` | King James Bible 1611 | `King եյմս Աստվածաշունչ 1611` | `Ջեյմս թագավորի Աստվածաշունչ, 1611 թ.` *(or `Թագավոր Հակոբոսի Աստվածաշունչ`)* |
| 63 | `dead_sea_scrolls` | Dead Sea Scrolls written | `Dead Sea Scrolls գրված է` | `Մեռյալ ծովի մագաղաթները գրված են` |
| 64 | `septuagint` | Septuagint LXX translated | `Septuagint LXX Թարգմանեց` | `Յոթանասնից (LXX) թարգմանությունը` *(or `Սեպտուագինտան (LXX) թարգմանված է`)* |
| 71 | `codex_sinaiticus` | Codex Sinaiticus written | `Codex Sinaiticus գրված է` | `Սինայական ձեռագիրը գրված է` *(or `Սինայական կոդեքսը (Codex Sinaiticus) գրված է`)* |
| 72 | `codex_vaticanus` | Codex Vaticanus written | `Codex Vaticanus գրված է` | `Վատիկանյան ձեռագիրը գրված է` |
| 73 | `leningrad_codex` | Leningrad Codex written in Cairo 1008 C.E. | `Leningrad Codex գրված է Կահիրեում 1008-ում` | `Լենինգրադյան ձեռագիրը գրվել է Կահիրեում մ.թ. 1008 թ.` |
| 74 | `john` | John writes “Revelation” while exiled on Patmos 96-98 C.E. | `John ոնը գրում է «Հայտնություն», իսկ աքսորվել է Patmos 96-98 C.E- ում:` | `Հովհաննեսը գրում է «Հայտնությունը»՝ Պատմոսում աքսորված լինելով մ.թ. 96-98 թթ.` |
| 78 | `confucius` | Confucius c. 551–c. 479 B.C.E. | `Confucius C.551-C.479 B.C.E.` | `Կոնֆուցիոս, մոտ մ.թ.ա. 551 – մոտ մ.թ.ա. 479 թթ.` |
| 79 | `hijrah` | Hijrah – Journey from Mecca to Medina, July 16, 622 | `Hijrah - Journey անապարհորդություն Մեքքա Մեդինա 16 հուլիսի 622` | `Հիջրա — ճանապարհորդություն Մեքքայից Մեդինա, 622 թ. հուլիսի 16` |
| 92 | `king_north2` | Germany with Emperor William I 1871 (v28), 1914 (v29), 1935 (v30b), 1939 (v31a) | `Գերմանիան Emperor William I 1871 (V28), 1914 (V29), 1935 (V30B), 1939 (V31A)` | `Գերմանիան՝ կայսր Վիլհելմ I-ով 1871 թ. (հ. 28), 1914 (հ. 29), 1935 (հ. 30բ), 1939 (հ. 31ա)` |
| 98 | `suryavarman2` | King Suryavarman II builds Angkor Wat 1113-1150 | `King Suryavarman II- ը կառուցում է Angkor Wat 1113-1150- ը` | `Սուրյավարման II թագավորը կառուցում է Անգկոր Վատը 1113-1150 թթ.` |
| 99 | `notre-dame` | Notre-Dame de Paris built 1163-1260 | `Notre-Dame de Paris- ը կառուցեց 1163-1260` | `Փարիզի Աստվածամոր տաճարը կառուցվել է 1163-1260 թթ.` |
| 105 | `rosetta` | Rosetta stone 196 B.C.E. | `Rosetta Stone 196 B.C.E.` | `Ռոզետայի քարը՝ մ.թ.ա. 196 թ.` |
| 106 | `Herodotus` | Herodotus c. 484–425 B.C.E., writes The Histories | `Herodotus c. 484 - գ. 425 մ.թ.ա., գրում է պատմությունները` | `Հերոդոտոս, մոտ մ.թ.ա. 484 – 425 թթ., գրում է «Պատմություն» աշխատությունը` |
| 107 | `Aristotle` | Aristotle 384 – 322 B.C.E. | `Aristotle 384 - 322 մ.թ.ա.` | `Արիստոտել, մ.թ.ա. 384 – 322 թթ.` |
| 108 | `Ptolemy` | Ptolemy c. 100 – c. 170 C.E. | `Ptoleme C 100 - C. 170 C.E.` | `Պտղոմեոս, մոտ մ.թ. 100 – մոտ 170 թթ.` |
| 109 | `Pythagoras` | Pythagoras c. 570 – c. 495 B.C.E. | `Pythagoras գ. 570 - գ. 495 մ.թ.ա.` | `Պյութագորաս, մոտ մ.թ.ա. 570 – մոտ 495 թթ.` |
| 112 | `Josephus` | Josephus c. 37 – c. 100 C.E. | `Josephus c. 37 - գ. 100 C.E.` | `Հովսեփոս, մոտ մ.թ. 37 – մոտ 100 թթ.` |
| 113 | `Cicero` | Cicero 106–43 BC | `Cicero 106-43 մ.թ.ա.` | `Կիկերոն, մ.թ.ա. 106-43 թթ.` |
| 115 | `lachish_reliefs` | Lachish reliefs c. 681 B.C.E. | `Lachish Reliefs c. 681 B.C.E.` | `Լաքիշի հարթաքանդակները մոտ մ.թ.ա. 681 թ.` |
| 116 | `mesha_stele` | Mesha Stele (Moabite stone) c. 840 B.C.E. | `Mesha stele (Moabite Stone) գ. 840 B.C.E.` | `Մեշայի կոթողը (Մովաբյան քար) մոտ մ.թ.ա. 840 թ.` |
| 118 | `epic_gilgamesh` | Epic of Gilgamesh (Sîn-lēqi-unninni) | `Gilgamesh (sîn-lēqi-unninni) Epic` | `Գիլգամեշի էպոս (Սին-լեքի-ուննինի)` |
| 122 | `qin-dynasty` | Qin 221-207 B.C.E. | `Qin 221-207 մ.թ.ա.` | `Ցին մ.թ.ա. 221-207 թթ.` |
| 129 | `gonghe` | Gonghe Regency 841-828 B.C.E. | `Gonghe Regency 841-828 մ.թ.ա.` | `Գոնհե խնամակալություն մ.թ.ա. 841-828 թթ.` |
| 131 | `siloam-tunnel` | Hezekiah extends Siloam tunnel | `Եզեկիան երկարացնում է Siloam թունելը` | `Եզեկիան երկարացնում է Սիլովամի թունելը` |
| 133 | `Manetho` | Manetho writes Aegyptiaca | `Մանեթոն գրում է Agyptiaca- ն` | `Մանեթոն գրում է «Եգիպտիակա» (Aegyptiaca)` |
| 143 | `khmer_empire_c` | Khmer Empire - Angkor period | `Խմեր կայսրություն - Angkor ժամանակաշրջան` | `Խմերական կայսրություն — Անգկորի ժամանակաշրջան` |
| 145 | `mongol_empire` | Mongol Empire 1206 – 1294 | `Mongol Empire 1206 - 1294 C.E.` | `Մոնղոլական կայսրություն 1206 – 1294` |
| 147 | `maya_postclassic_c` | Maya civilization – Postclassic period | `Մայա քաղաքակրթություն - Postclassic ժամանակաշրջան` | `Մայա քաղաքակրթություն — Հետդասական ժամանակաշրջան` |
| 149 | `Dionysius_Exiguus` | Dionysius Exiguus, inventor of Anno Domini | `Dionysius Exiguus, Anno Domini- ի գյուտարար` | `Դիոնիսիոս Փոքր, Anno Domini-ի ստեղծողը` |
| 150 | `Umayyad_c` | Umayyad | `Umayyad` | `Օմայյաններ` *(or `Ումայյաների խալիֆայություն`)* |
| 151 | `ur3` | Ur III Dynasty 𒋀𒀕𒆠 | `Ur III դինաստիա 𒋀𒀕𒆠` | `Ուր III դինաստիա 𒋀𒀕𒆠` |
| 152 | `hammurabi` | Hammurabi 𒄩𒄠𒈬𒊏𒁉 | `Hammurabi 𒄩𒄠𒈬𒊏𒁉` | `Համմուրաբի 𒄩𒄠𒈬𒊏𒁉` |
| 155 | `Ibn-Sina` | Ibn Sina or Avicenna | `Ibn Sina կամ Avicenna` | `Իբն Սինա կամ Ավիցեննա` |
| 159 | `xia-dynasty2` | c. 2070 – c. 1600 B.C.E.; era first alluded to during the Western Zhou period | `գ. 2070 - գ. Մ.թ.ա. 1600; ERA- ն առաջին անգամ ակնարկեց արեւմտյան Ժոու շրջանում` | `մոտ մ.թ.ա. 2070 – մոտ 1600 թթ.՝ դարաշրջանը առաջին անգամ հիշատակվել է Արևմտյան Չժոու շրջանում` |
| 160 | `xia-dynasty2_c` | Xia dynasty in China | `Xia Dynasty- ը Չինաստանում` | `Սյա դինաստիան Չինաստանում` |
| 166 | `argenteus` | Codex Argenteus c. 505 | `Codex Argenteus գ. 505 թ` | `Արծաթե ձեռագիր (Codex Argenteus), մոտ 505 թ.` |
| 228 | `joshua2` | Joshua | `Joshua` | `Հեսու` |
| 378 | `Tubal-cain` | Tubal-cain | `Tubal-cain` | `Թուբալ-Կայեն` *(or `Թոբել-Կայեն`)* |
| 501 | `Vespasian` | Vespasian | `Vespasian` | `Վեսպասիանոս` |
| 504 | `oxyrhynchus` | Oxyrhynchus Papyri | `Oxyrhynchus պապիրի` | `Օքսիրինխոսի պապիրուսներ` |
| 505 | `p52` | Papyrus P52 | `Papyrus P52` | `Պապիրուս P52` |
| 506 | `qing-dynasty_c` | Qing dynasty | `Qing Dynasty` | `Ցին դինաստիա` |
| 507 | `ming-dynasty_c` | Ming dynasty in imperial China | `Ming Dynasty- ը կայսերական Չինաստանում` | `Մին դինաստիան կայսերական Չինաստանում` |
| 511 | `western-xia_c` | Western Xia | `Արեւմտյան Xia` | `Արևմտյան Սիա` |
| 528 | `inca_empire_c` | Inca Empire | `Inca Empire` | `Ինկերի կայսրություն` |
| 530 | `Teotihuacan_c` | Teotihuacan | `Teotihuacan` | `Տեոտիուական` |
| 531 | `Abbasid_c` | Abbasid Caliphate | `Abbasid Caliphate` | `Աբբասյան խալիֆայություն` |
| 535 | `tran_dynasty_c` | Trần dynasty | `Trần դինաստիա` | `Չան դինաստիա` *(or `Տրան դինաստիա`)* |
| 536 | `le_dynasty_c` | Lê dynasty | `Lê դինաստիա` | `Լե դինաստիա` |
| 537 | `revival_le_dynasty_c` | Trịnh lords and Nguyễn lords | `Trịnh տերերը և Nguyễn տերերը` | `Չին և Նգուեն տոհմերը` *(or `Տրինի և Նգուենի իշխանները`)* |

### B. Anglicized / Russian-Calqued Proper Names & Footnotes (`*_fn`) (25 rows)

| Line | Key | English | Current `text` | Proposed Fix | Issue |
|---:|---|---|---|---|---|
| 103 | `Lots_daughters` | Daughters of Lot | `Լոտի դուստրերը` | `Ղովտի դուստրերը` | Uses Russian-derived `Լոտի` while L102 (`Lots_wife`) uses JW NWT **`Ղովտի`** |
| 223 | `Ezra` | Ezra | `Էզրա` | `Եզրաս` | English form; JW Armenian NWT (and L352) uses **`Եզրաս`** |
| 225 | `Esther` | Esther | `Էսեր` | `Եսթեր` | English/garbled form; JW Armenian NWT (and L85) uses **`Եսթեր`** |
| 229 | `caleb2` | Caleb | `Քեյլեբ` | `Քաղեբ` | English phonetic `Քեյլեբ`; Armenian NWT = **`Քաղեբ`** |
| 234 | `jehoiada` | Jehoiada | `Էհովաադա` | `Հովիադա` | Garbled transliteration; Armenian NWT = **`Հովիադա`** |
| 250 | `Rachel` | Rachel | `Ռեյչել` | `Ռաքել` | English phonetic `Ռեյչել`; Armenian NWT = **`Ռաքել`** |
| 265 | `Benjamin` | Benjamin | `Բենջամին` | `Բենիամին` | English phonetic `Բենջամին`; Armenian NWT = **`Բենիամին`** |
| 321 | `Girgashite` | Girgashite | `Գիրգաշիտ` | `Գերգեսացի` | English `-ite` suffix (`-իտ`); Armenian demonim is `-ացի` |
| 322 | `Hivite` | Hivite | `Հիվիտ` | `Խևացի` | English `-ite`; L369 uses Armenian **`Խևացիներ`** |
| 323 | `Arkite` | Arkite | `Արկիտե` | `Արկացի` | Raw English `-ite` (`-իտե`) |
| 324 | `Sinite` | Sinite | `Սինիտ` | `Սինացի` | English `-ite` |
| 325 | `Arvadite` | Arvadite | `Արվադիտ` | `Արվադացի` | English `-ite` |
| 326 | `Zemarite` | Zemarite | `Զեմարիտ` | `Զեմարացի` | English `-ite` |
| 327 | `Hamathite` | Hamathite | `Համաթիտ` | `Համաթացի` | English `-ite` |
| 332 | `Japheth` | Japheth | `Յաֆեթ` | `Հաբեթ` | Russian/English `Յաֆեթ`; JW Armenian NWT = **`Հաբեթ`** |
| 337 | `Joktan` | Joktan | `Ջոկտան` | `Հոկտան` *(or `Յոկտան`)* | English `J-` (`Ջ-`) |
| 341 | `Jerah` | Jerah | `Ջերա` | `Երահ` | English `J-` (`Ջ-`) |
| 348 | `Jobab` | Jobab | `Ջոբաբ` | `Հոբաբ` | English `J-` (`Ջ-`) |
| 351 | `Aram_fn` | 3) Arameans: Hosea 12:12 | `3) Արամեցիներ՝ Ովսեա 12։12` | `3) Արամեցիներ՝ Օսեե 12:12` | `Ովսեա` vs. NWT **`Օսեե`** (L425) |
| 355 | `Cush_fn` | 7) Ethiopians [Cushites]: 2 Kings 19:9 | `7) Եթովպացի [քուշի]՝ 2 Թագավորներ 19։9` | `7) Եթովպացիներ [քուշացիներ]՝ 2 Թագավորներ 19:9` | Singular + lowercase `[քուշի]` |
| 357 | `Moab_fn` | 9) Moabites: Deuteronomy 23:3, 4 | `9) Մովաբացիներ. Բ Օրինաց 23։3, 4` | `9) Մովաբացիներ՝ 2 Օրենք 23:3, 4` | Period `.` instead of `՝` + Ararat `Բ Օրինաց` vs. JW NWT **`2 Օրենք`** |
| 359 | `Midian_fn` | 11) Midianites: Numbers 31:2, 3 | `11) մադիանացիներ՝ Թվեր 31։2, 3` | `11) Մադիանացիներ՝ Թվեր 31:2, 3` | Lowercase `մադիանացիներ` |
| 365 | `Judith` | Judith? | `Ջուդիթի՞ն։` | `Հուդիթ՞` | English `Ջ-` + accusative/definite `-ին` + trailing `։` |
| 375 | `Jabal` | Jabal | `Ջաբալ` | `Հաբալ` *(or `Յաբաղ`)* | English `J-` (`Ջ-`) |
| 376 | `Jubal` | Jubal | `Ջուբալ` | `Հուբալ` *(or `Յուբաղ`)* | English `J-` (`Ջ-`) |

---

## 4. Era Markers, Circa (`c.`/`գ.`), Verse Markers & JW NWT Consistency

### A. Era Markers (`մ.թ.ա.` / `մ.թ.`)
Verified on `jw.org/hy`: JW Armenian NWT uses **`մ.թ.ա.`** (*մեր թվարկությունից առաջ*, B.C.E.) and **`մ.թ.`** (*մեր թվարկության*, C.E.), avoiding Christian-era `Ք.ա.`/`Ք.Ե.`. Currently the file mixes **9 different forms**:
- **`Ք.ա.` / `Ք.Ե.`** on `L5` (`BCE`), `L6` (`CE`)
- **English `B.C.E.` / `B.C.e.` / `b.c.e.`** on `L13, L14, L20, L21, L26, L27, L42, L44, L45, L46, L47, L75, L76, L78, L80, L81, L83, L88, L105, L114, L115, L116, L158, L161, L162, L467`
- **English `C.E.` / `CE` / `C.E:`** on `L15, L25, L29, L35, L36, L37, L38, L39, L40, L48, L49, L51, L59, L74, L108, L112, L148, L469`
- **Spurious `C.E.` added** where English has no era marker: `L31` (`1939-1945 C.E.`), `L77` (`570-632 C.E.`), `L145` (`1206 - 1294 C.E.`)
- **Truncated `մ`** on `L468` (`25-220 մ`) and `L470` (`420-589 մ`)
- **Missing `մ.թ.`/`C.E.`** on `L73` (`1008-ում`), and **missing range dash** on `L123` (`207 մ.թ.ա. 9 մ.թ.` → `մ.թ.ա. 207 – մ.թ. 9 թթ.`)
- **Note on `L457–L463` (`checked=True`):** Uses `Մ. թ. ա. 607 թ.-ին` / `Մ. թ. 70 թ.-ին` / `մ. թ. 1914-1918` (with spaces and dative `-ին` to fit the Daniel 2 table prose) — intentional in that table.

### B. Circa (`c.` / `C.` / `գ.`) & Verse Markers (`(v5)` / `(V10)`)
- **Circa**: `L35–41, L51, L75–78, L106, L108–112, L114–116, L120–121, L130, L148, L159, L166, L171, L173` mix `c.`, `C.`, `C` (`C 100`), and `գ.` (`գործածական`? non-standard abbreviation). Standard Armenian is **`մոտ`** (matching `claude`/`gemini` and `jw.org/hy`).
- **Verse markers**: `L86, L88, L92` leave raw English `(v5)`, `(V10)`, `(V11, 12)`, `(v15, 16)`, `(V18, 19)`, `(V20)`, `(V21-24)`, `(V28)`, `(V29)`, `(V30B)`, `(V31A)`. Standard Armenian NWT uses **`(հ. 5)`** or **`(հմ. 5)`**, with lowercase Armenian letters `(հ. 30բ)`, `(հ. 31ա)` (matching `L94` `40 բ`).

### C. JW Armenian NWT Book Names & Theological Terminology
Verified on `jw.org/hy` (*Նոր աշխարհ* թարգմանություն):
- **`2 Օրենք`** (not `Բ Օրինաց` in `L357`)
- **`Գործեր`** (not `Գործք` in `L80`, `L83`; `L465` already uses `Գործեր`)
- **`Գաղատացիներ`** (not `Գաղատացիս` in `L157`)
- **`1 Թեսաղոնիկեցիներ`** (not `1 Թեսաղոնիկեցիս` in `L135`; `L138` already uses `1 Թեսաղոնիկեցիներ`)
- **`Օսեե`** (not `Ովսեա` in `L351`; `L425` already uses `Օսեե`)
- **`Մեծ բազմությունը`** (`L141`, Revelation 7:9 NWT) instead of `Մեծ ամբոխը`
- **`Քրիստոսի ներկայությունը, իրերի համակարգի վախճանը`** (`L96`, Matthew 24:3 NWT) instead of literal `առկայություն` / `եզրակացություն`
- **`7 ժամանակ`** (`L29`, Daniel 4:23 NWT) instead of `7 անգամ` ("7 times" = multiplicative!)
- **`Տիտոսի գլխավորությամբ`** (`L48`, `under Titus`) instead of literal `Տիտոսի տակ` ("underneath Titus")
- **In-file `checked=True` discrepancies to confirm (`HY-3`):**
  - `L188` (`Մաթուսաղայ`), `L193` (`Սաղայ`), `L199` (`Թարայ`): Classical `-այ` vs. modern NWT `-ա` (`Մաթուսաղա`, `Սաղա`, `Թարա`).
  - `L301` (`Քոդադ` — matches Gen 25:15!), `L308` (`Նոքշան` — likely `Յ→Ն` typo; NWT 1 Chron 1:32 = `Հեկսան`), `L309` (`Մեդայել` vs. NWT `Մադան`/`Մեդան`), `L312` (`Շուհի` vs. NWT `Սովե`/`Շուա`).
  - `L386` (`Գոթողիա թագուհի`): Verified on `jw.org/hy` — JW Armenian *actually uses* **`Գոթողիա`** (not `Աթալիա`)! Keep `Գոթողիա`.

### D. Stray Spaces in Verse References (24 rows)
`L23, L45, L57, L82, L83, L84, L85, L94, L96, L134, L137, L138, L139, L140, L141, L162, L435, L436, L437, L438, L464, L465` have a stray space after the colon (e.g. `6: 1`, `4: 5`, `7: 4` — even on `checked=True` `L435–L438`!).

---

## 5. Grammar, Orthography (`եւ`→`և`), Punctuation & Capitalization

| Line(s) | Key(s) | Current `text` | Proposed Fix | Issue |
|---|---|---|---|---|
| 11, 24 | `to`, `69weeks2` | `դեպի`, `69 շաբաթ դեպի Մեսիան` | `մինչև`, `69 շաբաթ մինչև Մեսիան` | `դեպի` = spatial "towards" instead of temporal **`մինչև`** ("to/until") |
| 127, 516, 517 | `wu-zhou`, `western-zhou_c`, `eastern-zhou_c` | `690-705 Ուու Ժո`, `Արեւմտյան Ժո`, `Արեւելյան Ժո` | `690-705 Ու Չժոու`, `Արևմտյան Չժոու`, `Արևելյան Չժոու` *(or `Ժոու`)* | Truncated `Ժո` (dropped `-ու`) + `եւ` → `և` |
| 142 | `world_population` | `Բնակչությունը միլիարդներով վերջին 2000 տարիների ընթացքում` | `Աշխարհի բնակչությունը միլիարդներով վերջին 2000 տարիների ընթացքում` | Missing **`Աշխարհի`** ("World") |
| 144 | `holy_roman_empire_c` | `...հայտնի է գերմանական ազգի Սուրբ Հռոմեական կայսրություն` | `...1512 թ.-ից հետո հայտնի է որպես Գերմանական ազգի Սուրբ Հռոմեական կայսրություն` | Missing `որպես` ("as") |
| 154 | `al-azhar` | `Կահիրեում ստեղծվում է ալ-Ազարի համալսարան` | `Կահիրեում հիմնադրվում է ալ-Ազհարի համալսարանը` | Missing `հ` (`Ազհարի`) |
| 170–176 | `american_civil_war`, `vandals`, `100_years_war`, `black_death` | `...թթ` | `...թթ.` | Missing abbreviation period on `թթ.` (and `թ.` on L166, L171) |
| 180 | `timeline_created` | `Այս ժամանակացույցը ստեղծվում է 2023 թվականին...` | `Այս ժամանակացույցը ստեղծվել է 2023 թվականին, մարդկության պատմության և վերջին 125 000 տարիների ամենաշոգ տարում` | Present passive `ստեղծվում է` ("is being created") → past `ստեղծվել է` |
| 203, 247, 248, 260, 293, 533 | `Joseph`, `Rebekah`, `Laban`, `Esau`, `Oholibamah`, `Al-Ghazali` | `Հովսեփը`, `Ռեբեկան`, `Լաբանի`, `Եսավը`, `Օլիբաման`, `Ալ-Ղազալին` | `Հովսեփ`, `Ռեբեկա`, `Լաբան`, `Եսավ/`, `Օհոլիբամա` *(or `Ողիբամա`)*, `Ալ-Ղազալի` | Spurious definite `-ը`/`-ն` or genitive `-ի` (`Լաբանի` = "of Laban") on standalone names; dropped `/` on L260 |
| 284 | `Adah` | `Ադդա` | `Ադա` *(NWT)* | Double `դդ` (Ararat) vs. `Ադա` (NWT) |
| 329 | `Nimrod` | `Նեբրոդ` | `Նեբրովթ` *(NWT)* | Traditional vs. JW NWT **`Նեբրովթ`** (verified on `jw.org/hy`) |
| 363 | `Heth_fn` | `15) Խեթեր՝ Ծննդոց 15։20` | `15) Խեթացիներ՝ Ծննդոց 15:20` *(or keep `Խեթեր`)* | Demonym consistency with L350–369 (`-ացիներ`) |
| 512, 513 | `Copernicus`, `Galileo` | `Նիկոլաուս Կոպեռնիկոս`, `Գալիլեա Գալիլե` | `Նիկողայոս Կոպեռնիկոս` *(or keep `Նիկոլաուս`)*, `Գալիլեո Գալիլեյ` | Feminine `Գալիլեա` instead of **`Գալիլեո Գալիլեյ`** |
| **20 rows** | `L23, 35, 65, 69, 86, 117, 137, 141, 156, 159, 162, 180, 255, 264, 500, 511, 516–519` | Classical digraph `եւ` | Modern ligature **`և`** | File mixes Classical `եւ` (20 rows) and Reformed Eastern Armenian `և` (8 rows) |
| **20 rows** | `L349–369` (except `L365`) | `105։23`, `13։3`, etc. | `105:23`, `13:3`, etc. *(optional — see HY-4)* | Uses Armenian verjaket `։` (U+0589) vs. ASCII `:` used in L23–162, L435–465, and `jw.org/hy` |

---

## Questions Before Applying Changes

- **HY-1**: Apply all unambiguous critical, Google Translate, dropped-content, ZWSP (`\u200b`), and untranslated-English fixes (Sections 1–3 & 5, e.g., `years` → `տարի`, `997` `մ.թ.` → `մ.թ.ա.`, `Sixteen` → `Տասնվեց`, `Barak` restoring `Դեբորա, Հայել`, `gilgamesh` restoring cuneiform `𒇽𒆥𒄄𒀀𒀝𒂵`, `new_world_translation1` restoring the truncated clause, `Ham` → `Քամ`, `China` → `Չինաստան`, `Genghis Khan` → `Չինգիս խան`, `Reuben` → `Ռուբեն`, `Korah` → `Կորխ`, `Ezekiel 38:1`, and translating all ~58 raw English entries)?
- **HY-2**: **Era & Circa markers (`մ.թ.ա.` / `մ.թ.`, `մոտ`)**: Standardize all inconsistent/English/secular era markers (`Ք.ա.`, `Ք.Ե.`, `B.C.E.`, `B.C.e.`, `b.c.e.`, `C.E.`, `CE`, `C.E:`, `ԵԽ`, `մ`) to official JW Armenian NWT **`մ.թ.ա.`** (B.C.E.) and **`մ.թ.`** (C.E.) — while keeping the intentional dative `Մ. թ. ա. 607 թ.-ին` phrasing on the Daniel 2 table `L457–L463` (`checked=True`) — and standardize all circa markers (`c.`, `C.`, `գ.`) to **`մոտ`** and English `(v5)`/`(V10)` to **`(հ. 5)`**?
- **HY-3**: **JW Armenian NWT Bible books & `checked=True` name variants**: Standardize non-NWT book names (`Գործք` → **`Գործեր`**, `Գաղատացիս` → **`Գաղատացիներ`**, `Թեսաղոնիկեցիս` → **`Թեսաղոնիկեցիներ`**, `Բ Օրինաց` → **`2 Օրենք`**, `Ովսեա` → **`Օսեե`**) plus `L141` (`Մեծ բազմությունը`) and `L165` (`Երկաթե սրունքներ`); and on `checked=True` rows, should we keep `L386` **`Գոթողիա`** (verified on `jw.org/hy`), keep or update Classical `-այ` endings on `L188/193/199` (`Մաթուսաղայ`/`Սաղայ`/`Թարայ`), and fix `L308/309/312` (`Նոքշան`, `Մեդայել`, `Շուհի`) + `L395` (`Ամրի և Թաբնի` → add `միասին`)?
- **HY-4**: **Eastern Armenian `եւ` → `և` & verse colon (`:` vs. `։`)**: Standardize all 20 rows using Classical digraph `եւ` to Reformed Eastern Armenian **`և`**, and normalize the Armenian verjaket `։` in footnote references (`L349–L369`) to ASCII **`:`** (matching `L23–L162`, `L435–L465`, and `jw.org/hy`)?
