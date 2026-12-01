# Audit & Proposed Fixes for `db/dictionary_de.csv` (Branch `6.12`)

## Applied Status (2026-12-01, branch `6.12`)
- **Applied:** 49 active rows updated in `text` column; `deprecated` rows untouched.
- **Confirmed conventions:**
  - Compact `v.u.Z.` / `u.Z.` throughout (including `pdf_subject`: `4026 v.u.Z.`).
  - Verse markers standardized to `(V. ...)` for tight layout space.
  - Kept NWT pronunciation underdots (160 rows) and NWT 1986 name spellings (`Moses`, `Joseph`, `Ruth`, `Esther`, `Cyrus`, etc.).

### Reference: German NWT 1986 vs. 2018 Name Differences in `dictionary_de.csv` (Kept as 1986)
For future reference if you ever decide to modernize to the 2018 German NWT revision, these active rows follow NWT 1986 spellings (2018 simplified `ph→f`, `th→t`, `Moses→Mose`, `Joseph→Josef`, `Cyrus→Kyrus`, `Jeho-→Jo-`):
- **Core names:** `Moses` → `Mose` (L80, L204, L227), `Joseph` → `Josef` (L82, L162, L203), `Ruth` → `Rut` (L222), `Esther` → `Ester` (L85, L225), `Cyrus` → `Kyrus` (L85, L448)
- **Kings/Priests (`Jeho-`/`-h-`):** `Jehojada` → `Jojada` (L234), `Josaphat` → `Josafat` (L383), `Athalija` → `Athalja` (L386), `Jehoahas` → `Joahas` (L400, L401, L415), `Jotham` → `Jotam` (L409), `Zephạnja` → `Zefanja` (L428), `Methụsalah` → `Methusala` (L188), `Seth` → `Set` (L182), `Heth` → `Het` (L318)
- **`th→t` / `ph→f` in Genesis 10–36 genealogy:** `Jẹphtha` → `Jephta` (L212), `Bẹthuël` → `Betuel` (L246), `Nạphtali` → `Naftali` (L267), `Jịdlaph` → `Jidlaf` (L272), `Mạhalath` → `Mahalat` (L277), `Bạsemath` → `Basemat` (L278), `Nạhath` → `Nahat` (L280), `Ẹliphas` → `Elifas` (L285), `Zẹpho` → `Zefo` (L288), `Nẹbajoth` → `Nebajot` (L296), `Nạphisch` → `Nafisch` (L304), `Jạphet` → `Jafet` (L332), `Schẹleph` → `Schelef` (L339), `Hazarmạweth` → `Hazarmawet` (L340), `Ọphir` → `Ofir` (L346), `Ọthniël` → `Otniel` (L205), `Ạscher` → `Ascher` (kept), `Ephraim` → `Efraim` (L264)

---

## Summary of Findings

All 539 active rows in [dictionary_de.csv](../dictionary_de.csv) were manually reviewed (`checked_by=Matthias`), so there are no wild machine-translation blunders like in Lao or Vietnamese. However, a systematic pass still caught **~40 active rows** with genuine typos, a factual error, grammar errors, Anglicisms, missing dots/spaces, and formatting inconsistencies:

| Issue Category | Affected Active Rows | Examples |
|---|---:|---|
| **Factual error, typos & grammar** | 7 | `daniel2_iron_c`: **`Füße aus Eisen`** instead of **`Beine aus Eisen`** (English: *Iron legs*, Rome — the *feet* are Anglo-America!); `event_1914`: **`Königkreich`**; `new_world_translation1`: **`and vielen Stellen`** (English *and* instead of *an*) + `18 Juni`; `caesarea`: **`Cäserea`**; `sheep_goat`: **`von Schafe`** (dative error → *von Schafen*); `hijrah`: **`Mecca`** + `16 Juli` + missing *von*; `vulgate`: capitalized `(Lateinische ...)` |
| **Anglicisms & English leftovers** | 12 | `in 1844`, `in 36 u.Z.`, `in 1879`, `4ten Jahrhundert`, `AD 1008`, `Mecca`, `Ptolemy`, `Cambyses`, `Ziv` (NWT German: `Siw`), `(v5)`/`(v11, 12)`/`(v28)` verse markers, `c.` mixed with `ca.` (e.g., `Herodot c. 484 – ca. 425`) |
| **Missing punctuation, spaces & hyphens** | 18 | `1513 v.u.Z` (L14), `29 u.Z` (L15), `455 v.u.Z` (L47), `348v.u.Z.` (L110), `63v.u.Z.` (L461), `ca.563-ca.483` (L75), `ca.551-ca.479` (L78), `207 v.u.Z.– 9 u.Z.` (L123); missing ordinal dots on `1 Thessalonicher`, `1 Chronika`, `2 Könige` and Roman numerals `I`, `II`, `III`, `IV`, `V`; `Shang Dynastie` → `Shang-Dynastie`; `Ur III-Dynastie` → `Ur-III-Dynastie`; `online Benutzung` → `Online-Nutzung` |
| **Quotation marks & minor style** | 10 | English `“...”` (L58, L65, L67–70) vs German `„...“` (L49, L135, L141); `v. Chr.` (L4) and `v. u. Z.` (L158–159) vs `v.u.Z.`; lowercase starts in L148 & L158 |

---

## 1. Factual Error, Typos & Grammar Errors

| Line | Key | English | Current `text` | Proposed Fix | Issue |
|---:|---|---|---|---|---|
| 39 | `caesarea` | Paul in custody in Caesarea c. 56-58 C.E. | `Paulus in Gefangenschaft in Cäserea ca. 56-58 u.Z.` | `Paulus in Gefangenschaft in Cäsarea ca. 56-58 u.Z.` | Typo **`Cäserea`** → `Cäsarea` |
| 49 | `event_1914` | End of the time of the nations (Luke 21:24), God’s Kingdom starts to rule in heaven 1914 C.E. | `Ende der „Zeiten der Nationen“ (Lukas 21:24), Gottes Königkreich beginnt im Himmel zu regieren 1914 u.Z.` | `Ende der „Zeiten der Nationen“ (Lukas 21:24), Gottes Königreich beginnt im Himmel zu regieren 1914 u.Z.` | Typo **`Königkreich`** → `Königreich` |
| 51 | `vulgate` | Vulgate completed by Jerome (Latin translation of the bible) c. 405 C.E. | `Vulgata von Hieronymus fertiggestellt (Lateinische Übersetzung der Bibel) ca. 405 u.Z.` | `Vulgata von Hieronymus fertiggestellt (lateinische Übersetzung der Bibel) ca. 405 u.Z.` | Capitalized adjective `Lateinische` inside parentheses → `lateinische` |
| 68 | `new_world_translation1` | “New World Translation of the Holy Scriptures” released in Manchester, England on June 18, 1960... | `“New World Translation of the Holy Scriptures” wird am 18 Juni 1960 in Manchester, England veröffentlicht; der Name Jehova and vielen Stellen wieder eingefügt` | `„New World Translation of the Holy Scriptures“ wird am 18. Juni 1960 in Manchester, England, veröffentlicht; der Name Jehova an vielen Stellen wieder eingefügt` | Typo **`and`** → `an`; missing ordinal dot `18.`; English quotes `“...”` |
| 79 | `hijrah` | Hijrah - Journey Mecca to Medina 16 July 622 | `Hidschra – Mecca nach Medina 16 Juli 622` | `Hidschra – von Mekka nach Medina 16. Juli 622` | English **`Mecca`** → `Mekka`; missing `von`; missing ordinal dot `16.` |
| 137 | `sheep_goat` | Earth’s inhabitants are judged, separating sheep and goats (Matthew 25:31-33) | `Bewohner der Erde werden gerichtet, Trennung von Schafe und Böcken (Matthäus 25:31-33)` | `Bewohner der Erde werden gerichtet, Trennung von Schafen und Böcken (Matthäus 25:31-33)` | Dative case error **`von Schafe`** → `von Schafen` |
| 165 | `daniel2_iron_c` | Iron legs from Daniel 2 | `Füße aus Eisen aus Daniel 2` | `Beine aus Eisen aus Daniel 2` | **Factual error**: Rome is the iron **legs** (`Beine`), Anglo-America is the **feet** of iron mixed with clay (L132)! |

---

## 2. Anglicisms, Foreign Spellings & Verse/Circa Markers

| Line | Key | English | Current `text` | Proposed Fix | Issue |
|---:|---|---|---|---|---|
| 14 | `temple1` | Nisan 1513 B.C.E. to Ziv 1034 B.C.E. | `Nisan 1513 v.u.Z bis Ziv 1034 v.u.Z.` | `Nisan 1513 v.u.Z. bis Siw 1034 v.u.Z.` | Missing period on `v.u.Z.`; German NWT spelling is `Siw` (1. Könige 6:1) |
| 59 | `cornelius` | Cornelius baptized at the end of 70 weeks (Daniel 9:24) in 36 C.E. | `Kornelius am Ende der 70 Wochen getauft (Daniel 9:24) in 36 u.Z.` | `Kornelius am Ende der 70 Wochen getauft (Daniel 9:24) 36 u.Z.` | Anglicism `in 36 u.Z.` (German: bare year `36 u.Z.` or `im Jahr 36 u.Z.`) |
| 62 | `tischendorf` | Tischendorf discovers the Codex Sinaiticus from the 4th century in 1844 | `Tischendorf entdeckt den Codex Sinaiticus aus dem 4ten Jahrhundert in 1844` | `Tischendorf entdeckt den Codex Sinaiticus aus dem 4. Jahrhundert 1844` | Non-standard `4ten` → `4.`; Anglicism `in 1844` → `1844` (or `im Jahr 1844`) |
| 65 | `watchtower` | The first issue of “Zion’s Watch Tower and Herald of Christ’s Presence” is published in 1879 | `Erste Ausgabe des “Zion’s Watch Tower and Herald of Christ’s Presence” veröffentlicht in 1879` | `Erste Ausgabe von „Zion’s Watch Tower and Herald of Christ’s Presence“ 1879 veröffentlicht` | Anglicism `in 1879`; English quotes `“...”` |
| 69 | `new_world_translation2` | Revised “New World Translation of the Holy Scriptures” released at annual meeting 2013, optimized to be used digitally and online | `Revidierte “New World Translation of the Holy Scriptures” auf Englisch auf der Jahresversammlung 2013 veröffentlicht, optimiert zur digitalen und online Benutzung` | `Revidierte „New World Translation of the Holy Scriptures“ auf Englisch auf der Jahresversammlung 2013 veröffentlicht, optimiert für die digitale und Online-Nutzung` | Compound `online Benutzung` → `Online-Nutzung`; English quotes `“...”` |
| 73 | `leningrad_codex` | Leningrad Codex written in Cairo AD 1008 | `Leningrad Codex geschrieben in Kairo AD 1008` | `Leningrad-Codex geschrieben in Kairo 1008 u.Z.` | English **`AD 1008`** → `1008 u.Z.`; hyphen `Leningrad-Codex` |
| 85 | `persia` | Cyrus the Great, Cambyses II, Darius I 490 BCE, Xerxes I 480 BCE (husband of Esther, Daniel 11:2) | `Cyrus der Große, Cambyses II, Darius I 490 v.u.Z., Xerxes I 480 v.u.Z. (Ehemann von Esther, Daniel 11:2)` | `Cyrus der Große, Kambyses II., Darius I. 490 v.u.Z., Xerxes I. 480 v.u.Z. (Ehemann von Esther, Daniel 11:2)` | English `Cambyses` → `Kambyses`; German NWT `Kyrus` (or keep `Cyrus`); Roman ordinal dots (`II.`, `I.`) |
| 86 | `king_north` | Seleucus I Nicator (v5) Syria to Antiochus III (v10) and Seleucus IV (v18, 19) down to Octavian (v20) and Tiberius (v21-24) | `Seleucus I Nicator (v5) in Syrien, dann Antiochus III (v10) und Seleucus IV (v18, 19) bis zu Octavian (v20) und Tiberius (v21-24)` | `Seleukos I. Nikator (V. 5) in Syrien, dann Antiochus III. (V. 10) und Seleukos IV. (V. 18, 19) bis zu Octavian (V. 20) und Tiberius (V. 21-24)` | English `(v5)` → German `(V. 5)`; Roman ordinal dots; German `Seleukos`/`Nikator` |
| 88 | `king_south` | Ptolemy I, II, III, IV (v11, 12), V (v15, 16) to the battle Actium 31 B.C.E. | `Ptolemy I, II, III, IV (v11, 12), V (v15, 16) bis zur Schlacht bei Actium 31 v.u.Z.` | `Ptolemäus I., II., III., IV. (V. 11, 12), V. (V. 15, 16) bis zur Schlacht bei Actium 31 v.u.Z.` | English **`Ptolemy`** → `Ptolemäus` (matches L108!); English `(v...)` → `(V. ...)`; ordinal dots |
| 92 | `king_north2` | Germany with Emperor William I 1871 (v28), 1914 (v29), 1935 (v30b), 1939 (v31a) | `Deutschland mit Kaiser Wilhelm I 1871 (v28), 1914 (v29), 1935 (v30b), 1939 (v31a)` | `Deutschland mit Kaiser Wilhelm I. 1871 (V. 28), 1914 (V. 29), 1935 (V. 30b), 1939 (V. 31a)` | Ordinal dot `Wilhelm I.`; English `(v...)` → `(V. ...)` |
| 106–115, 166, 173 | `Herodotus`, `Ptolemy`, `Plato`, `Socrates`, `Josephus`, `lachish_letters`, `lachish_reliefs`, `argenteus`, `francia` | *(various with `c.`)* | Mixed English `c.` and German `ca.` (even on the same line: `Herodot c. 484 – ca. 425`, `Platon c. 427 – ca. 348v.u.Z.`, `Sokrates c. 470 – ca. 399`) | Standardize all `c.` → German `ca.` (and `348v.u.Z.` → `348 v.u.Z.`) | Consistent German `ca.` |

---

## 3. Missing Punctuation, Spaces, Hyphens & Capitalization

| Line | Key | Current `text` | Proposed Fix | Issue |
|---:|---|---|---|---|
| 15 | `69weeks` | `Jesus getauft im Herbst 29 u.Z` | `Jesus getauft im Herbst 29 u.Z.` | Missing period after `u.Z.` |
| 47 | `event_jerusalem_rebuilt` | `Jerusalems Mauern aufgebaut 455 v.u.Z` | `Jerusalems Mauern wiederaufgebaut 455 v.u.Z.` | Missing period after `v.u.Z.`; *rebuilt* = `wiederaufgebaut` |
| 58 | `ransom` | `Opfergaben hören zur “Mitte der Woche” auf Daniel 9:27` | `Opfergaben hören zur „Mitte der Woche“ auf – Daniel 9:27` | German quotes `„...“` + dash before scripture ref |
| 67 | `gilead_school` | `Am 1. Februar 1943 beginnt die “Watchtower Bible School of Gilead”` | `Am 1. Februar 1943 beginnt die „Watchtower Bible School of Gilead“` | German quotes `„...“` |
| 70 | `cold_war` | `Geopolitische Situation “Kalter Krieg” 1945-1991` | `Geopolitische Situation „Kalter Krieg“ 1945-1991` | German quotes `„...“` |
| 75 | `buddha` | `Siddhartha Gautama – Buddha ca.563-ca.483 v.u.Z.` | `Siddhartha Gautama – Buddha ca. 563 – ca. 483 v.u.Z.` | Missing space after `ca.` |
| 78 | `confucius` | `Konfuzius ca.551-ca.479 v.u.Z.` | `Konfuzius ca. 551 – ca. 479 v.u.Z.` | Missing space after `ca.` |
| 90 | `king_south2` | `Britisches Imperium 1870, Anglo-Amerikanische Weltmacht seit 1914` | `Britisches Imperium 1870, anglo-amerikanische Weltmacht seit 1914` | Uncapitalized adjective in German (`anglo-amerikanische` / `angloamerikanische`) |
| 98 | `suryavaman2` | `König Suryavarman II erbaut Angkor Wat 1113-1150` | `König Suryavarman II. erbaut Angkor Wat 1113-1150` | Missing German ordinal dot `II.` |
| 123 | `western-han` | `207 v.u.Z.– 9 u.Z.` | `207 v.u.Z. – 9 u.Z.` | Missing space before en-dash |
| 135 | `peace_security` | `„Frieden und Sicherheit!“ (1 Thessalonicher 5:3, das ist eine Möglichkeit, FvL 26/2, 25/11)` | `„Frieden und Sicherheit!“ (1. Thessalonicher 5:3, das ist eine Möglichkeit, FvL 26/2, 25/11)` | Missing ordinal dot `1.` |
| 148 | `Teotihuacan` | `größte Stadt Amerikas, Pyramiden erbaut ca. 200 u.Z.` | `Größte Stadt Amerikas, Pyramiden erbaut ca. 200 u.Z.` | Capitalization at start |
| 151 | `ur3` | `Ur III-Dynastie 𒋀𒀕𒆠` | `Ur-III-Dynastie 𒋀𒀕𒆠` | German `Durchkopplung` hyphenation |
| 158 | `maya_calendar` | `berechneter Beginn des Maya-Kalenders: 11. August 3114 v. u. Z.` | `Berechneter Beginn des Maya-Kalenders: 11. August 3114 v.u.Z.` | Capitalization + consistent `v.u.Z.` |
| 159 | `xia-dynasty2` | `ca. 2070 – ca. 1600 v. u. Z.; früheste Erwähnungen während der Westlichen Zhou-Zeit` | `ca. 2070 – ca. 1600 v.u.Z.; früheste Erwähnungen während der Westlichen Zhou-Zeit` | Consistent `v.u.Z.` (or keep Duden `v. u. Z.`) |
| 354 | `Casluh_fn` | `6) Philister: 1 Chronika 1:12` | `6) Philister: 1. Chronika 1:12` | Missing ordinal dot `1.` |
| 355 | `Cush_fn` | `7) Äthiọpier [Kuschịter]: 2 Könige 19:9` | `7) Äthiọpier [Kuschịter]: 2. Könige 19:9` | Missing ordinal dot `2.` |
| 366 | `Lud_fn` | `17) Lyder: 1 Chronika 1:17` | `17) Lyder: 1. Chronika 1:17` | Missing ordinal dot `1.` |
| 403 | `Jeroboam2` | `Jerobeam II` | `Jerobeam II.` | Missing German ordinal dot `II.` |
| 461 | `63BCE` | `63v.u.Z.` | `63 v.u.Z.` | Missing space before `v.u.Z.` |
| 504 | `oxyrhynchus` | `Oxyrhynchus Papyri` | `Oxyrhynchus-Papyri` | Missing German hyphen |
| 515 | `shang-dynasty_c` | `Shang Dynastie` | `Shang-Dynastie` | Missing German hyphen (all other `*-Dynastie` rows use hyphens) |

---

## 4. Style / Optional Notes (Confirm Before Touching)
- **L4 `pdf_subject`**: Uses `4026 v. Chr.` while the rest of the file uses `v.u.Z.` (and `4026` is intentionally more precise than English `4000`). Change `v. Chr.` → `v.u.Z.` while keeping `4026`?
- **NWT pronunciation underdots (160 biblical rows, e.g., `Ọthniël`, `Schạmgar`, `Kẹnan (Ka̲inan)`)**: Copied directly from the German NWT Study/Reference Bible. Kept intact unless you want them stripped for font rendering.
- **Spacing in `v.u.Z.` / `u.Z.`**: Currently `v.u.Z.` / `u.Z.` (no internal spaces) is used everywhere except L158–159 (`v. u. Z.`). Keeping compact `v.u.Z.` / `u.Z.` throughout saves horizontal space on the timeline; alternatively Duden standard is `v. u. Z.` / `u. Z.`.
- **NWT 2018 vs 1986 name spellings**: Existing `Moses` (vs 2018 `Mose`), `Joseph` (vs `Josef`), `Ruth`/`Esther`/`Cyrus` (vs `Rut`/`Ester`/`Kyrus`), `Jehojada`/`Jehoahas` (vs `Jojada`/`Joahas`) are all valid German NWT forms — left untouched unless you specifically want to modernize to NWT 2018.
- **L505 `p52`**: Currently `Papyrus 52` (English: `Papyrus P52`); can change to `Papyrus P52` or keep `Papyrus 52`.
- **Deprecated rows (L541–L573)**: Untouched (contains `11 Januar`, `October`, `Terach’s`, etc.).
