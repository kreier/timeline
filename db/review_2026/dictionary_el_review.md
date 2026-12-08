# Audit & Proposed Fixes for `db/dictionary_el.csv` (Branch `6.12`)

## Applied Status (2026-12-02, branch `6.12`)

- **Updated rows:** **222** active rows in [dictionary_el.csv](../dictionary_el.csv) (`text` column only; header, 33 `deprecated` rows, and all non-`text` columns preserved unchanged; 573 total lines, 15 columns per row, LF endings).
- **Confirmed conventions applied:**
  - **EL-1:** Applied all unambiguous factual, GT-homonym, dropped-content, untranslated-text, footnote, and grammar/typography fixes across Sections 1–3 & 5.
  - **EL-2:** Standardized all era markers across active rows to `Π.Κ.Χ.` / `Κ.Χ.` (including `63 Π.Κ.Χ.` on L461 and removing the spurious `Κ.Χ.` on L145).
  - **EL-3:** Standardized all circa markers (`γ.`, `ντο.`, `περίπου`, `γύρω στο`) to compact `περ.`; localized verse markers `(v5)`–`(v31a)` in L86, L88, and L92 to `(εδ. 5)`–`(εδ. 31α)`; rendered `(w20 May)` (L95) as `(w20.05)` and `QfR` (L135) as `ΕΑ` (*Ερωτήσεις από Αναγνώστες*).
  - **EL-4:** Updated unchecked biblical proper names and theological phrases in Section 4C to official JW Greek NWT (`jw.org/el`), and normalized `U+0387` (`·`) → `U+00B7` (`·`) on L435–L438 for strict NFC parity.
- **Verification:** Cuneiform parity 3/3 (`gilgamesh`, `ur3`, `hammurabi`), `Barak` (L208) verified (`Βαράκ, Δεββώρα, Ιαήλ`), 0 non-NFC active rows, and 0 leftover broken eras, stray English/circa/verse markers, or ref spaces.

## Summary of Findings

Out of 539 active translatable rows in [dictionary_el.csv](../dictionary_el.csv) (573 total lines: 1 header + 539 active + 33 `deprecated`), **77** are marked `checked=True` (core eras `Π.Κ.Χ.`/`Κ.Χ.`, Adam–Jacob patriarchs, Daniel 2 labels, and date-range boxes). Across the 462 unchecked rows (plus two minor formatting points in `checked=True` rows L435–438 and L461), **220 active rows** have defects ranging from critical flipped eras, dropped words, and hilarious Google Translate homonym blunders (`Δουλειά` for *Job*, `Παρτίδα` for *Lot*, `Ζαμπόν` for *Ham*, `Εχίδα` "viper" for *Ehud*, `Γρουσούζης` "jinx" for *Jonah*, `ντο.` musical note C for *c.*!) to untranslated English/Latin entries and secular vs. JW Greek NWT (*Μετάφραση Νέου Κόσμου*) inconsistencies:

| Issue Category | Affected Active Rows | Examples |
|---|---:|---|
| **1. Critical factual, copy-paste, dropped-content & flipped-era bugs** | 15 | `to` (L11): **`να`** (renders `"4004 να 3074 Π.Κ.Χ."` in `6000.py` → `έως`); `event_destruction_jerusalem2` (L48): **flipped `70 π.Χ.`** (70 BCE instead of 70 CE!); `cornelius` (L59): **flipped `στις 36 π.Χ.`**; `gilead_school` (L67): **`Η Σχολή Γραφής της Γραφής της Γραφής`** (tripled `της Γραφής`, dropped *Watchtower* & *Gilead*); `king_north5` (L95): `(w20 May)` → **`(μέχρι τις 20 Μαΐου)`** ("until May 20"); `Angloamerica2` (L132): **dropped `Παγκόσμια Δύναμη`**; `daniel2_iron_c` (L165): **dropped `σκέλη`** ("legs"); `Mahalalel` (L185): **triplicated `Μααλαλεήλ Μααλαλήλ (Μααλαλήλ)`**; `Galileo` (L513): **duplicated accusative `Γαλιλαίο Γαλιλαίο`**; `shang-dynasty_c` (L515) & `inca_empire_c` (L528): **dropped `Shang` and `Inca`**; `pdf_subject` (L4): truncated; `ww1` (L30): dropped `Α΄` + spurious `C.E.`; `ww2` (L31): accusative + spurious `C.E.`; `mongol_empire` (L145): spurious `Κ.Χ.` |
| **2. Severe Google Translate blunders & homonym traps** | 27 | `pdf_title` (L3): `απεικόνισε` (broken past verb); `timespan_judges2` (L22): `δικαστών` ("courtroom judges" → `Κριτών`); `7times2` (L29): `7 φορές` ("7 occurrences" → `7 καιροί`); `event_division_kingdom` (L43): `Τμήμα` ("department" → `Διαίρεση`); `event_jerusalem_rebuilt` (L47): `Το τοίχο` (house wall → `Το τείχος`); `ransom` (L58): `Μέση εβδομάδα "Θυσία για να σταματήσει"`; `dead_sea_scrolls` (L63): `Γράφτηκε γραπτά κύλινδρα Νεκρά Θάλασσας`; `affliction` (L83): `καταδίκης` ("conviction" → `κάκωσης`/`ταλαιπωρίας`); `Teotihuacan` (L148): active voice `χτίζουν`; **`ντο.`** (L159, L173) and **`γ.`** (L36, L148, L159, L171) for `c.`; `Ehud` (L206): **`Εχίδα`** ("viper"); `Job` (L226): **`Δουλειά`** ("work"); `Jacob2` (L237): `Ιάκωβος/` ("James/"); `Lot` (L244): **`Παρτίδα`** ("batch"); `Gad` (L268): **`Βουκέντρο`** ("ox-goad"); `Tema` (L302): **`Θέμα`** ("topic"); `Ham` (L315): **`Ζαμπόν`** ("pork"); `Jonah` (L406): **`Γρουσούζης`** ("jinx"); `Joel` (L408): `Τζόελ`; `Vespasian` (L501): typo `Εσασιανός`; `nicaea1` (L503): `Συμβούλιο` → `Σύνοδος`; `southern-song_c`/`northern-song_c` (L509–510): **`Νότιο`/`Βόρειο τραγούδι`** ("song"); `Teotihuacan_c` (L530): **`Τζοτιχουένος`** |
| **3. Untranslated English/Latin, foreign proper names & footnotes (`*_fn`)** | 38 | Raw English/Latin in `jesus_service` (`Nisan 14η`, `33 C.E.`), `event_exodus` (`Nisan 14th`), `watchtower` (`Herald of Christ's Presence`), `Maya` (L146–147, L158), `Dionysius exiguus` (L149), `Umayyad` (L150), `Ur iii` (L151), `al-khwarizmi`/`al-jabr` (L153), `Al-Azhar` (L154), `Ibn Sina`/`Avicenna` (L155), `Western Zhou` (L159), `XIA` (L160), `Galba, Otho, Vitellius` (L500), `Oxyrhynchus papyri` (L504), `p52` (L505), `Qing` (L506), `Xia` (L511), `Nicolaus Copernicus` (L512), `Isaac Newton` (L514), `Zhou` (L516–517), `Gupta` (L529), `Abbasid` (L531), `Mamluk` (L532), `Al-Ghazali` (L533), `Wulfila` (L534), `Trần`/`Lê`/`Trịnh`/`Nguyễn` (L535–537); historical names (`Δεσίδηρο`, `Χιτζρά`, `Στήλη του Μωάβ`); footnotes L349, L355, L364, L369 (`Ψαλμοί`, `Αιθιοπικός [Κουσίτης]`, `Ιεβουσαίτες`, `Χεβαίοι`) |
| **4. Era markers, circa (`περ.`), verse markers (`εδ.`) & JW NWT consistency** | 140 | Mixed `π.Χ.`/`μ.Χ.` (38 rows), raw `C.E.`/`B.C.E.`/`CE` (6 rows + 2 spurious), calque `π.Κ.Ε.`/`Κ.Ε.` (4 rows), missing period `63 Π.Κ.Χ` (L461) vs. standard `Π.Κ.Χ.`/`Κ.Χ.`; mixed `γ.`/`ντο.`/`περίπου`/`γύρω στο` vs. `περ.`; raw `(v5)`–`(v31a)` (L86, L88, L92) vs. `(εδ. ...)`; 70+ unchecked biblical names & theological phrases differing from JW Greek NWT (`jw.org/el`) |
| **5. Grammar, capitalization, case endings & typography** | 28 | Stray spaces in verse refs `6: 1`, `4: 5`, `47: 9`, `12: 1`, `12: 9`, `7: 6`; word order `1513 Νισάν` (L14); `Τριάντα χρόνια πολέμου` (L32); genitive `Εξόδου` (L42); monosyllable accent `Τσίν` (L122); accusative `Μετακλασική περίοδο` (L147); tense `δημιουργείται` (L180); lowercase `ναυή` (L228); gender `Δυτικός`/`Ανατολικός Χαν` (L518–519) & `Νότια δυναστείες` (L523); lowercase `αυτοκρατορία` (L525, L526, L538); straight `"..."` vs. `«...»`; `U+0387` (`·`) vs. `U+00B7` (`·`) on L435–438 (`checked=True`) |

*(Note: Total unique flagged active rows across all 5 categories = **220 / 539**.)*

---

## 1. Critical Factual, Copy-Paste, Dropped-Content & Flipped-Era Bugs

| Line | Key | English | Current `text` | Proposed Fix | Issue |
|---:|---|---|---|---|---|
| 4 | `pdf_subject` | Timeline of human history from 4000 B.C.E. to present | `Χρονοδιάγραμμα της ανθρωπότητας` | `Χρονοδιάγραμμα της ανθρώπινης ιστορίας από το 4000 Π.Κ.Χ. έως σήμερα` | Truncated (dropped `human history` and the entire date span `from 4000 B.C.E. to present`) |
| 11 | `to` | to | `να` | `έως` | **Critical template bug**: `python/6000.py:396` interpolates `{born} {dict['to']} {died}`; `να` ("in order to") makes every patriarch span read `4004 να 3074 Π.Κ.Χ.` instead of `4004 έως 3074 Π.Κ.Χ.` |
| 30 | `ww1` | World War I – 1914–1918 | `Παγκόσμιος Πόλεμος - 1914-1918 C.E.` | `Α΄ Παγκόσμιος Πόλεμος – 1914–1918` | **Dropped `Α΄`** ("First") + added spurious English `C.E.` |
| 31 | `ww2` | World War II – 1939–1945 | `Β 'Παγκόσμιο Πόλεμο - 1939-1945 C.E.` | `Β΄ Παγκόσμιος Πόλεμος – 1939–1945` | Wrong case (accusative `Παγκόσμιο Πόλεμο`), stray space `Β '`, + spurious English `C.E.` |
| 48 | `event_destruction_jerusalem2` | Destruction of Jerusalem 70 C.E. by Rome under Titus | `Καταστροφή της Ιερουσαλήμ 70 π.Χ. από τη Ρώμη κάτω από τον Τίτο` | `Καταστροφή της Ιερουσαλήμ το 70 Κ.Χ. από τη Ρώμη υπό τον Τίτο` | **Flipped era (`70 π.Χ.` = 70 BCE instead of 70 CE!)** + literal `κάτω από τον Τίτο` ("underneath Titus") |
| 59 | `cornelius` | Cornelius baptized at the end of 70 weeks (Daniel 9:24) in 36 C.E. | `Ο Κορνήλιος βαφτίστηκε στο τέλος των 70 εβδομάδων (Δανιήλ 9:24) στις 36 π.Χ.` | `Ο Κορνήλιος βαφτίστηκε στο τέλος των 70 εβδομάδων (Δανιήλ 9:24) το 36 Κ.Χ.` | **Flipped era (`36 π.Χ.` = 36 BCE instead of 36 CE!)** + wrong fem. pl. article `στις` |
| 67 | `gilead_school` | Watchtower Bible School of Gilead begins on Monday, February 1, 1943 | `Η Σχολή Γραφής της Γραφής της Γραφής αρχίζει τη Δευτέρα 1 Φεβρουαρίου 1943` | `Η Βιβλική Σχολή Γαλαάδ της Σκοπιάς αρχίζει τη Δευτέρα 1 Φεβρουαρίου 1943` | **Severe hallucination / dropped content**: tripled `της Γραφής` ("Bible School of the Bible of the Bible"), dropped *Watchtower* and *Gilead* (verified on `jw.org/el`) |
| 95 | `king_north5` | Russia since 2017 (w20 May) | `Ρωσία από το 2017 (μέχρι τις 20 Μαΐου)` | `Ρωσία από το 2017 (w20.05)` *(or `(Σκοπιά Μαΐου 2020)` — see EL-3)* | **GT misread `(w20 May)`** (Watchtower May 2020) as **`(μέχρι τις 20 Μαΐου)`** ("until May 20th")! |
| 132 | `Angloamerica2` | The Anglo-American World Power is symbolized by the feet of iron mixed with clay in the prophecy in Daniel 2:33, 41-43 | `Η Αγγλοαμερικανική συμβολίζεται από τα πόδια από σίδερο αναμεμιγμένα με πηλό στην προφητεία του Δανιήλ 2:33, 41-43` | `Η Αγγλοαμερικανική Παγκόσμια Δύναμη συμβολίζεται από τα πόδια από σίδερο αναμεμιγμένο με πηλό στην προφητεία του Δανιήλ 2:33, 41-43` | **Dropped `Παγκόσμια Δύναμη`** ("World Power"), leaving a lone feminine adjective `Η Αγγλοαμερικανική` (cf. L455–456 `checked=True`) |
| 145 | `mongol_empire` | Mongol Empire 1206 – 1294 | `Μογγολική Αυτοκρατορία 1206 - 1294 Κ.Χ.` | `Μογγολική Αυτοκρατορία 1206 – 1294` | Added `Κ.Χ.` not present in English source (or inconsistent with L471–496) |
| 165 | `daniel2_iron_c` | Iron legs from Daniel 2 | `Σίδερο από το Δανιήλ 2` | `Σιδερένια σκέλη από τον Δανιήλ 2` *(or `Σιδηρά σκέλη από τον Δανιήλ 2`)* | **Dropped `legs`** (reads "Iron from Daniel 2") |
| 185 | `Mahalalel` | Mahalalel (Mahalaleel) | `Μααλαλεήλ Μααλαλήλ (Μααλαλήλ)` | `Μααλαλεήλ (Μαλελεήλ)` | **Triplicated / duplicated name** (`Μααλαλεήλ` Gen 5:12 NWT; `Μαλελεήλ` Luke 3:37) |
| 513 | `Galileo` | Galileo Galilei | `Γαλιλαίο Γαλιλαίο` | `Γαλιλαίος Γαλιλέι` *(or `Γαλιλαίος Γαλιλαίου`)* | **Duplicated accusative token** (`Γαλιλαίο Γαλιλαίο`) |
| 515 | `shang-dynasty_c` | Shang dynasty | `Δυναστεία` | `Δυναστεία Σανγκ` | **Dropped `Shang`** (reads just "Dynasty") |
| 528 | `inca_empire_c` | Inca Empire | `Αυτοκρατορία` | `Αυτοκρατορία των Ίνκα` | **Dropped `Inca`** (reads just "Empire") |

*(Note: Sumerian cuneiform parity on `gilgamesh` L117 `𒇽𒆥𒄄𒀀𒀝𒂵`, `ur3` L151 `𒋀𒀕𒆠`, and `hammurabi` L152 `𒄩𒄠𒈬𒊏𒁉` was verified byte-for-byte against `english` and matches.)*

---

## 2. Severe Google Translate Blunders & Homonym Traps

| Line | Key | English | Current `text` | Proposed Fix | Issue |
|---:|---|---|---|---|---|
| 3 | `pdf_title` | 6,000 Years of Human History — A Timeline | `6000 χρόνια ανθρώπινη ιστορία απεικόνισε` | `6.000 Χρόνια Ανθρώπινης Ιστορίας — Χρονοδιάγραμμα` | Broken GT remnant `απεικόνισε` ("depicted") + ungrammatical nominatives |
| 22 | `timespan_judges2` | Time of the judges | `Χρόνος των δικαστών` | `Εποχή των Κριτών` | **`δικαστών`** = modern courtroom judges instead of biblical **`Κριτών`** (cf. L368 `Κριτές 6:10`) |
| 29 | `7times2` | 7 times – 2520 years to the Messianic Kingdom 1914 C.E. (Daniel 4:23) | `7 φορές - 2520 χρόνια στο Μεσσιανικό Βασίλειο 1914 C.E. (Δανιήλ 4:23)` | `7 καιροί – 2.520 χρόνια έως τη Μεσσιανική Βασιλεία το 1914 Κ.Χ. (Δανιήλ 4:23)` | **`7 φορές`** ("7 occurrences/multiplications") instead of Daniel 4:23 NWT **`7 καιροί`** (`εφτά καιροί`), plus raw `C.E.` |
| 36 | `circumcision` | Circumcision issue at Antioch, conference in Jerusalem c. 49 C.E. | `Θέμα περιτομής στην Αντιόχεια, Συνέδριο στην Ιερουσαλήμ γ. 49 C.E.` | `Ζήτημα περιτομής στην Αντιόχεια, σύσκεψη στην Ιερουσαλήμ, περ. 49 Κ.Χ.` | Bogus **`γ.`** (letter gamma) for `c.` + raw `C.E.` |
| 43 | `event_division_kingdom` | Division of Israel 997 B.C.E. | `Τμήμα του Ισραήλ 997 π.Χ.` | `Διαίρεση του Ισραήλ 997 Π.Κ.Χ.` | **`Τμήμα`** = "Department / Section" instead of **`Διαίρεση`** (cf. L45 `διαίρεση του βασιλείου`) |
| 47 | `event_jerusalem_rebuilt` | Jerusalem wall rebuilt 455 B.C.E. | `Το τοίχο της Ιερουσαλήμ ανακατασκευάστηκε 455 π.Χ.` | `Το τείχος της Ιερουσαλήμ ανοικοδομήθηκε το 455 Π.Κ.Χ.` | **`Το τοίχο`** (ungrammatical neuter of `ο τοίχος` = house wall) instead of **`Το τείχος`** (city wall) |
| 58 | `ransom` | Middle of week “sacrifice to cease” Daniel 9:27 | `Μέση εβδομάδα "Θυσία για να σταματήσει" Δανιήλ 9:27` | `Στο μέσο της εβδομάδας «θα πάψει η θυσία» (Δανιήλ 9:27)` | `Μέση εβδομάδα` ("middle week") + `"Θυσία για να σταματήσει"` ("sacrifice in order to stop"); Daniel 9:27 NWT uses `θα κάνει να πάψει η θυσία` |
| 63 | `dead_sea_scrolls` | Dead Sea Scrolls written | `Γράφτηκε γραπτά κύλινδρα Νεκρά Θάλασσας` | `Γράφτηκαν τα Χειρόγραφα της Νεκράς Θάλασσας` | Severe GT garbage ("was-written written cylinders Dead Sea") |
| 83 | `affliction` | 400-year affliction (Acts 7:6) – Ishmael 1913 B.C.E. | `400 χρόνια καταδίκης (Πράξεις 7:6) – Ισμαήλ 1913 π.Χ.` | `400 χρόνια κάκωσης (Πράξεις 7:6) – Ισμαήλ 1913 Π.Κ.Χ.` *(or `ταλαιπωρίας` matching L101)* | **`καταδίκης`** = "of conviction / criminal sentence" instead of affliction/oppression |
| 148 | `Teotihuacan` | Largest city in the Americas, pyramids built c. 200 C.E. | `Η μεγαλύτερη πόλη στην Αμερική, οι πυραμίδες χτίζουν γ. 200 Κ.Χ.` | `Η μεγαλύτερη πόλη στην Αμερική, οι πυραμίδες χτίζονται περ. 200 Κ.Χ.` | **Active voice `χτίζουν`** ("the pyramids build") + bogus **`γ.`** for `c.` |
| 159 | `xia-dynasty2` | c. 2070 – c. 1600 B.C.E.; era first alluded to during the Western Zhou period | `ντο. 2070 - γ. 1600 Π.Κ.Χ. Η εποχή αναφέρθηκε για πρώτη φορά κατά τη διάρκεια της περιόδου Western Zhou` | `περ. 2070 – περ. 1600 Π.Κ.Χ.· η εποχή αναφέρθηκε για πρώτη φορά κατά την περίοδο των Δυτικών Τζόου` | GT turned `c.` into **`ντο.`** (musical note C = Do!) and **`γ.`**, plus untranslated `Western Zhou` |
| 171 | `aleppo_codex` | Aleppo Codex c. 920 | `Κώδικας Χαλεπίου γ. 920` | `Κώδικας Χαλεπίου περ. 920` | Bogus **`γ.`** for `c.` |
| 173 | `francia` | c. 481/509 – 843, Merovingian until 751, then Carolingian | `ντο. 481/509 – 843, Μεροβίγγεια μέχρι το 751, στη συνέχεια Καρολίγγεια` | `περ. 481/509 – 843, Μεροβίγγειοι μέχρι το 751, έπειτα Καρολίγγειοι` | **`ντο.`** (musical note C = Do!) for `c.` + bare feminine/neuter adjectives |
| 206 | `Ehud` | Ehud | `Εχίδα` | `Αώδ` | **`Εχίδα`** = **"Viper / Adder"**! JW Greek NWT uses **`Αώδ`** |
| 226 | `Job` | Job | `Δουλειά` | `Ιώβ` | **`Δουλειά`** = **"Work / employment"** (cf. L361 `Ιώβ 42:7`) |
| 237 | `Jacob2` | Jacob/ | `Ιάκωβος/` | `Ιακώβ/` | **`Ιάκωβος`** = New Testament **James** instead of patriarch **`Ιακώβ`** (matching L202 `checked=True`) |
| 244 | `Lot` | Lot | `Παρτίδα` | `Λωτ` | **`Παρτίδα`** = **"Batch / auction lot"** (cf. L102–103 `Λωτ`) |
| 268 | `Gad` | Gad | `Βουκέντρο` | `Γαδ` | **`Βουκέντρο`** = **"Ox-goad"** (English *gad* = goad; NWT Gen 30:11 `Γαδ`) |
| 302 | `Tema` | Tema | `Θέμα` | `Θεμά` | **`Θέμα`** = **"Topic / theme"** (NWT Gen 25:15 `Θεμά`) |
| 315 | `Ham` | Ham | `Ζαμπόν` | `Χαμ` | **`Ζαμπόν`** = **"Ham (pork)"** |
| 406 | `Jonah` | Jonah | `Γρουσούζης` | `Ιωνάς` | **`Γρουσούζης`** = **"Jinx / bad-luck person"** |
| 408 | `Joel` | Joel | `Τζόελ` | `Ιωήλ` | Modern English given name transliteration instead of biblical **`Ιωήλ`** |
| 501 | `Vespasian` | Vespasian | `Εσασιανός` | `Βεσπασιανός` | **Corrupted spelling** (missing `Β` and `π`) |
| 503 | `nicaea1` | First Council of Nicaea | `Πρώτο Συμβούλιο της Νίκαιας` | `Πρώτη Σύνοδος της Νίκαιας` | **`Συμβούλιο`** = secular board/committee; historical term is **`Σύνοδος`** |
| 509 | `southern-song_c` | Southern Song | `Νότιο τραγούδι` | `Νότια Σονγκ` | **`Νότιο τραγούδι`** = **"Southern music song"** |
| 510 | `northern-song_c` | Northern Song | `Βόρειο τραγούδι` | `Βόρεια Σονγκ` | **`Βόρειο τραγούδι`** = **"Northern music song"** |
| 530 | `Teotihuacan_c` | Teotihuacan | `Τζοτιχουένος` | `Τεοτιουακάν` | Garbled GT hallucination `Τζοτιχουένος` |

---

## 3. Untranslated English/Latin, Foreign Proper Names & Footnotes (`*_fn`)

### A. Untranslated Entries & Historical Proper Names

| Line | Key | English | Current `text` | Proposed Fix | Issue |
|---:|---|---|---|---|---|
| 25 | `jesus_service` | 3.5 years of Jesus’ service, executed Nisan 14, 33 C.E. | `3,5 χρόνια της υπηρεσίας του Ιησού, εκτελέστηκε Nisan 14η, 33 C.E.` | `3,5 χρόνια διακονίας του Ιησού, εκτελέστηκε στις 14 Νισάν, 33 Κ.Χ.` | Untranslated `Nisan`, ordinal `14η`, raw `C.E.`, `υπηρεσίας` → NWT `διακονίας` |
| 42 | `event_exodus` | Exodus from Egypt on Nisan 14th, 1513 B.C.E. | `Εξόδου από την Αίγυπτο στο Nisan 14th, 1513 π.Χ.` | `Έξοδος από την Αίγυπτο στις 14 Νισάν, 1513 Π.Κ.Χ.` | Untranslated `Nisan 14th`, wrong genitive `Εξόδου`, wrong `στο` |
| 53 | `erasmus` | Greek text of Christian Greek Scriptures published by Desiderius Erasmus of Rotterdam 1516 | `Ελληνικό κείμενο των Χριστιανικών Ελληνικών Γραφών που εκδόθηκε από τον Δεσίδηρο Εράσμο του Ρότερνταμ το 1516` | `Ελληνικό κείμενο των Χριστιανικών Ελληνικών Γραφών που εκδόθηκε από τον Δεσίδεριο Έρασμο του Ρότερνταμ το 1516` | Corrupted `Δεσίδηρο` ("iron-like") → `Δεσίδεριο` (or `Ντεζιντέριο`) |
| 65 | `watchtower` | First issue of “Zion’s Watch Tower and Herald of Christ’s Presence” published in 1879 | `Το πρώτο τεύχος του "Πύργου Παρακολούθησης του Σιών" και του Herald of Christ's Presence "δημοσιεύεται το 1879` | `Το πρώτο τεύχος της «Σκοπιάς της Σιών και Κήρυκα της Παρουσίας του Χριστού» δημοσιεύεται το 1879` | Untranslated `Herald of Christ's Presence`, literal `Πύργου Παρακολούθησης`, broken quotes (official JW title verified on `jw.org/el`) |
| 79 | `hijrah` | Hijrah – Journey from Mecca to Medina, July 16, 622 | `Χιτζρά – Το ταξίδι από τη Μέκκα στη Μεδίνα, 16 Ιουλίου 622` | `Εγίρα – Το ταξίδι από τη Μέκκα στη Μεδίνα, 16 Ιουλίου 622` | Standard Greek historical name is **`Εγίρα`** |
| 116 | `mesha_stele` | Mesha Stele (Moabite stone) c. 840 B.C.E. | `Στήλη του Μωάβ (Μωαβίτικη πέτρα) περ. 840 π.Κ.Ε.` | `Στήλη του Μησά (Μωαβιτική λίθος) περ. 840 Π.Κ.Χ.` | `Μωάβ` instead of king **`Μησά`**, plus calque `π.Κ.Ε.` |
| 146 | `maya_classic_c` | Maya civilization – Classic period | `Πολιτισμός Maya - Κλασική περίοδος` | `Πολιτισμός των Μάγια – Κλασική περίοδος` | Untranslated `Maya` |
| 147 | `maya_postclassic_c` | Maya civilization – Postclassic period | `Πολιτισμός Maya - Μετακλασική περίοδο` | `Πολιτισμός των Μάγια – Μετακλασική περίοδος` | Untranslated `Maya` + accusative `περίοδο` |
| 149 | `Dionysius_Exiguus` | Dionysius Exiguus, inventor of Anno Domini | `Dionysius exiguus, εφευρέτης του Anno Domini` | `Διονύσιος ο Μικρός, εφευρέτης του Anno Domini` | Untranslated Latin `Dionysius exiguus` |
| 150 | `Umayyad_c` | Umayyad | `Umayyad` | `Ομεϋάδες` | Untranslated English |
| 151 | `ur3` | Ur III Dynasty 𒋀𒀕𒆠 | `Ur iii δυναστεία 𒋀𒀕𒆠` | `Γ΄ Δυναστεία της Ουρ 𒋀𒀕𒆠` | Untranslated `Ur iii` (preserve cuneiform `𒋀𒀕𒆠`) |
| 153 | `Al-Khwarizmi` | al-Khwarizmi writes Al-Jabr (Algebra) | `Ο al-khwarizmi γράφει al-jabr (άλγεβρα)` | `Ο Αλ-Χουαρίζμι γράφει το Αλ-Τζαμπρ (Άλγεβρα)` | Untranslated Latin transliterations |
| 154 | `al-azhar` | Al-Azhar University established in Cairo | `Το Πανεπιστήμιο Al-Azhar ιδρύθηκε στο Κάιρο` | `Το Πανεπιστήμιο Αλ-Αζχάρ ιδρύθηκε στο Κάιρο` | Untranslated `Al-Azhar` |
| 155 | `Ibn-Sina` | Ibn Sina or Avicenna | `Ibn Sina ή Avicenna` | `Ιμπν Σίνα ή Αβικέννας` | Untranslated Latin names |
| 158 | `maya_calendar` | Calculated beginning of Maya calendar August 11, 3114 B.C.E. | `Υπολογισμένη αρχή του ημερολογίου Maya 11 Αυγούστου 3114 Π.Κ.Χ.` | `Υπολογισμένη αρχή του ημερολογίου των Μάγια 11 Αυγούστου 3114 Π.Κ.Χ.` | Untranslated `Maya` |
| 159 | `xia-dynasty2` | c. 2070 – c. 1600 B.C.E.; era first alluded to during the Western Zhou period | *(see Section 2)* | *(see Section 2)* | Untranslated `Western Zhou` |
| 160 | `xia-dynasty2_c` | Xia dynasty in China | `Δυναστεία XIA στην Κίνα` | `Δυναστεία Σια στην Κίνα` | Untranslated `XIA` |
| 500 | `Galba-Otho-Vitellius` | Galba, Otho and Vitellius (Year of the Four Emperors) | `Galba, Otho και Vitellius (έτος των τεσσάρων αυτοκράτορων)` | `Γάλβας, Όθων και Βιτέλλιος (Έτος των Τεσσάρων Αυτοκρατόρων)` | Untranslated Latin names |
| 504 | `oxyrhynchus` | Oxyrhynchus Papyri | `Oxyrhynchus papyri` | `Πάπυροι της Οξυρρύγχου` | Untranslated English |
| 505 | `p52` | Papyrus P52 | `Παπύρος p52` | `Πάπυρος P52` | Wrong stress (`Παπύρος` → `Πάπυρος`) + lowercase `p52` |
| 506 | `qing-dynasty_c` | Qing dynasty | `Δυναστεία Qing` | `Δυναστεία Τσινγκ` | Untranslated `Qing` |
| 511 | `western-xia_c` | Western Xia | `Δυτική Xia` | `Δυτική Σια` | Untranslated `Xia` |
| 512 | `Copernicus` | Nicolaus Copernicus | `Nicolaus Copernicus` | `Νικόλαος Κοπέρνικος` | Untranslated Latin |
| 514 | `Newton` | Isaac Newton | `Isaac Newton` | `Ισαάκ Νεύτων` | Untranslated English |
| 516 | `western-zhou_c` | Western Zhou | `Δυτικό Zhou` | `Δυτική Τζόου` | Untranslated `Zhou` + gender consistency with dynasty |
| 517 | `eastern-zhou_c` | Eastern Zhou | `Ανατολικός Zhou` | `Ανατολική Τζόου` | Untranslated `Zhou` + gender consistency |
| 529 | `gupta_empire_c` | Gupta Empire | `Gupta αυτοκρατορία` | `Αυτοκρατορία των Γκούπτα` | Untranslated `Gupta` + English word order |
| 531 | `Abbasid_c` | Abbasid Caliphate | `Χαλιφάτο Abbasid` | `Χαλιφάτο των Αββασιδών` | Untranslated `Abbasid` |
| 532 | `Mamluk_c` | Mamluk Sultanate | `Σουλτανάτο Mamluk` | `Σουλτανάτο των Μαμελούκων` | Untranslated `Mamluk` |
| 533 | `Al-Ghazali` | Al-Ghazali | `Al-Ghazali` | `Αλ-Γκαζαλί` | Untranslated Latin |
| 534 | `wulfila` | Wulfila Bible | `Βίβλος Wulfila` | `Βίβλος του Ουλφίλα` | Untranslated `Wulfila` |
| 535 | `tran_dynasty_c` | Trần dynasty | `Δυναστεία των Trần` | `Δυναστεία Τραν` | Untranslated `Trần` |
| 536 | `le_dynasty_c` | Lê dynasty | `Lê δυναστεία` | `Δυναστεία Λε` | Untranslated `Lê` + English word order |
| 537 | `revival_le_dynasty_c` | Trịnh lords and Nguyễn lords | `Άρχοντες Trịnh και άρχοντες Nguyễn` | `Άρχοντες Τριν και άρχοντες Νγκουγιέν` | Untranslated Vietnamese names (contrast L167 `Νγκουέν`) |

### B. Footnotes Cluster (`*_fn`, L349–L369)

The Greek footnotes are generally much cleaner than in other languages (Arabic book numbers `1 Χρονικών`, `2 Βασιλέων`, `1 Σαμουήλ` match JW Greek NWT, and L365 `Ιουδίθ;` correctly uses the Greek question mark `;`), with 4 NWT/grammar fixes needed:

| Line | Key | Current `text` | Proposed Fix | Issue |
|---:|---|---|---|---|
| 349 | `Ham_fn` | `1) Αιγύπτιοι: Ψαλμοί 105:23` | `1) Αιγύπτιοι: Ψαλμός 105:23` | Singular `Ψαλμός` for single Psalm citation (cf. L141 `Ψαλμός 37:9-11`) |
| 355 | `Cush_fn` | `7) Αιθιοπικός [Κουσίτης]: 2 Βασιλέων 19:9` | `7) Αιθίοπες [Χουσίτες]: 2 Βασιλέων 19:9` | Singular adjective `Αιθιοπικός` instead of plural noun `Αιθίοπες`, and NWT Genesis 10 uses `Χουσίτες` (matching L328 `Χους`) |
| 364 | `Jebusite_fn` | `16) Ιεβουσαίτες: Ιησούς του Ναυή 15:63` | `16) Ιεβουσαίοι: Ιησούς του Ναυή 15:63` | English `-ite` calque `Ιεβουσαίτες`; Greek NWT uses **`Ιεβουσαίοι`** (matching L319) |
| 369 | `Hivite_fn` | `20) Χεβαίοι [Γαβαών]: Ιησούς του Ναυή 9:3, 7` | `20) Ευαίοι [Γαβαών]: Ιησούς του Ναυή 9:3, 7` | Greek NWT (Joshua 9:7; Genesis 10:17) uses **`Ευαίοι`** |

---

## 4. Era Markers, Circa (`περ.`), Verse Markers (`εδ.`) & JW Greek NWT Consistency

### A. Era Markers (`Π.Κ.Χ.` / `Κ.Χ.`)
Lines L5–L6 and L457–L463 (`checked=True`) establish the official JW Greek NWT abbreviations **`Π.Κ.Χ.`** (*Προ Κοινής Χρονολογίας*) and **`Κ.Χ.`** (*Κοινής Χρονολογίας*). Unchecked rows currently mix 4 incompatible systems:
- **Missing period in `checked=True` row**: `L461` (`63BCE`): `63 Π.Κ.Χ` → **`63 Π.Κ.Χ.`** (matching L5, L457–460).
- **Raw English `C.E.` / `B.C.E.` / `CE`**: L15 (`29 C.E.`), L25 (`33 C.E.`), L29 (`1914 C.E.`), L36 (`49 C.E.`), L467 (`1943 - 1513 B.C.E.`), L469 (`368-581 CE`), plus spurious `C.E.` added to L30 (`ww1`) and L31 (`ww2`).
- **Literal calque `π.Κ.Ε.` / `Κ.Ε.`**: L116 (`840 π.Κ.Ε.`), L123 (`9 Κ.Ε.`), L124 (`220-280 Κ.Ε.`), L125 (`304-439 Κ.Ε.`) → **`Π.Κ.Χ.`** / **`Κ.Χ.`**.
- **Secular `π.Χ.` / `μ.Χ.` (38 unchecked rows)**: L13–14, L20–21, L26–27, L35, L37–47, L49, L51, L57, L73, L75–76, L78, L80–81, L83, L85, L88, L105–115, L120–123, L129–130, L466, L468, L470 (plus flipped `π.Χ.` on L48 & L59). *(See Question EL-2.)*

### B. Circa (`περ.`) & Verse (`εδ.`) Markers
- **Circa (`περ.`)**: 14 rows already use **`περ.`** (L75, L77–78, L106, L108–112, L115, L120–121, L130, L166). Corrupted **`γ.`** (L36, L148, L159, L171) and **`ντο.`** (L159, L173) should be replaced with **`περ.`**; long prose forms `περίπου` / `γύρω στο` (L35, L37–41, L51, L76, L114) can optionally be unified to `περ.` or kept as `περίπου` in full sentences. *(See Question EL-3.)*
- **Verse markers (`εδ.`)**: Raw English `(v5)`, `(v10)`, `(v11, 12)`, `(v15, 16)`, `(v18, 19)`, `(v20)`, `(v21-24)`, `(v28)`, `(v29)`, `(v30b)`, `(v31a)` in **L86 (`king_north`), L88 (`king_south`), and L92 (`king_north2`)** should be localized to Greek **`(εδ. 5)`**, **`(εδ. 30β)`**, **`(εδ. 31α)`**, etc. (matching `40β` on L94).

### C. JW Greek NWT Theological Phrases & Proper Names (Verified on `jw.org/el`)
Verified against the Greek *Μετάφραση Νέου Κόσμου* and *Ενόραση στις Γραφές* on `jw.org/el`:
- **Phrases & Citations**:
  - `L57 69weeks3`: `το έργο Του` → `τη διακονία του`
  - `L68–69 new_world_translation1/2`: `Νέο Κόσμος μετάφραση` (L68) and `Μετάφραση του Νέου Κόσμου` (L69) → official title **`Μετάφραση Νέου Κόσμου των Αγίων Γραφών`** (and `σε απευθείας σύνδεση` → `διαδικτυακά`)
  - `L96 time_of_end`: `το τέλος του παρόντος κόσμου` → NWT Matthew 24:3 **`η τελική περίοδος του συστήματος πραγμάτων`** (or `η συντέλεια του συστήματος πραγμάτων`), and `έσχατες ημέρες` → `τελευταίες ημέρες`
  - `L135 peace_security`: `ΣΚ 26/2, 25/11` — verify whether `QfR` (*Questions from Readers*) should be rendered `ΣΚ` (*Σκοπιά*), `ΕΑ` (*Ερωτήσεις από Αναγνώστες*), or spelled out *(see Question EL-3)*
- **Biblical Proper Names (Judges, Genesis Patriarchs/Genealogies, Kings & Prophets)**:
  - **Judges & Heroes**: L205 `Othniel` `Οθνίελ` → **`Γοθονιήλ`**; L207 `Shamgar` `Σαμγκάρ` → **`Σαμεγάρ`**; L208 `Barak, Deborah, Jael` `Δεβώρα` → **`Δεββώρα`**; L210 `Tola` `Τόλα` → **`Θωλά`**; L213 `Ibzan` `Ιβζάν` → **`Αβαισάν`**; L214 `Elon` `Έλον` → **`Αιλών`**; L215 `Abdon` `Άμπντον` → **`Αβδών`**; L229 `caleb2` `Κάλεμπ` → **`Χάλεβ`**.
  - **Genesis Patriarchs & Jacob's Family**: L184 `Kenan` `Καϊνάν (Καϊνάν)` → **`Κενάν (Καϊνάν)`**; L239 `Sarah` `Σάρα` → **`Σάρρα`**; L245 `Ammon` `Μπεν-αμμί (Αμμών)` → **`Βεν-αμμί (Αμμών)`**; L249 `Leah` `Λία` → **`Λεία`**; L251 `Bilhah` `Βίλχα` → **`Βαλλά`**; L252 `Zilpah` `Ζιλφά` → **`Ζελφά`**; L253 `Reuben` `Ρούμπεν` → **`Ρουβήν`**; L255 `Levi` `Λεβί` → **`Λευί`**; L259 `Dinah` `Ντίνα` → **`Δείνα`**; L266 `Dan` `Νταν` → **`Δαν`**; L269 `Asher` `Άσερ` → **`Ασήρ`**.
  - **Genesis 10, 22, 25, 36 & Cain's Line (English-phonetic GT → NWT)**:
    - L271 `Milcah2`: `Τσέσεντ, Χάζο` → **`Χεσέδ, Χαζώ`**; L272 `Milcah3`: `Πιλντάς, Τζιντλάφ` → **`Πιλδάς, Ιδλάφ`**
    - L273 `Tebah`: `Τεβά` → **`Τεβάχ`**; L274 `Gaham`: `Γκάχαμ` → **`Γαχάμ`**
    - L278 `Basemath`: `Μπέιζμαθ` → **`Βασεμάθ`**; L279 `Reuel`: `Ρεουέλ` → **`Ραγουήλ`**; L282 `Shammah`: `Σαμά` → **`Σαμμάχ`**; L284 `Adah`: `Άντα` → **`Αδά`**
    - L287 `Omar`: `Ομάρ` → **`Ωμάρ`**; L289 `Kenaz`: `Κενάζ` → **`Κενέζ`**; L291 `Korah_Gatam`: `Κορά` → **`Κορέ`** (matching L290)
    - L294 `Jeush`: `Τζέους` → **`Ιεούς`**; L295 `Jalam`: `Τζαλάμ` → **`Ιαλάμ`**
    - L299 `Adbeel_Mibsam`: `Άμπιλ, Μίμπσαμ` → **`Αδβεήλ, Μιβσάμ`**; L300 `Dumah_Massa`: `Ντούμα, Μάσα` → **`Δουμά, Μασσά`**; L301 `Hadad`: `Χαδάδ` → **`Αδάδ`**
    - L303 `Jetur`: `Τζετούρ` → **`Ιετούρ`**; L305 `Kedemah`: `Κεδάμα` → **`Κεδεμά`**; L306 `Keturah`: `Κετούρα` → **`Χετούρα`**
    - L307 `Zimran`: `Ζιμράν` → **`Ζεμβράν`**; L308 `Jokshan`: `Τζοκσάν` → **`Ιοξάν`**; L309 `Medan`: `Μεντάν` → **`Μαδάν`**; L311 `Ishbak`: `Ισμπάκ` → **`Ιεσβώκ`**; L313 `Timna`: `Τιμνά` → **`Θαμνά`**
    - L320 `Amorite`: `Αμοραίος` → **`Αμορραίος`**; L321 `Girgashite`: `Γεργασίτης` → **`Γεργεσαίος`**; L322 `Hivite`: `Χιβίτης` → **`Ευαίος`**; L327 `Hamathite`: `Αμαθαίος` → **`Αιμαθίτης`**
    - L331 `Casluh`: `Κασλούχ` → **`Χασλουΐμ`**; L334 `Lud`: `Λουντ` → **`Λουδ`**; L340 `Hazarmaveth`: `Χαζαρμαβέθ` → **`Ασαρμαβέθ`**; L342 `Hadoram`: `Χαντοράμ` → **`Χαδωράμ`**; L344 `Diklah_Obal`: `Ντίκλα, Οβάλ` → **`Δικλά, Οβάλ`**; L348 `Jobab`: `Ιωβάμπ` → **`Ιωβάβ`**
    - L372 `Irad`: `Ιράντ` → **`Ιράδ`**; L375 `Jabal`: `Τζαμπάλ` → **`Ιαβάλ`**; L376 `Jubal`: `Τζουμπάλ` → **`Ιουβάλ`**; L377 `Zillah`: `Ζίλα` → **`Ζιλλά`**
  - **Kings & Prophets**:
    - L388 `Amaziah`: `Αμασία` → **`Αμασίας`** (nominative); L395–396 `OmriTibni` / `Omri`: `Όμρι`, `Τιβνί` → **`Αμβρί`**, **`Θαβνί`**; L400 `Jehoahaz2`: `Ιωαχάζ` → **`Ιωάχαζ`** (matching L401, L415); L420 `Shallum`: `Σάλουμ` → **`Σαλλούμ`**; L422 `Pekahiah`: `Φεκαίας` → **`Φεκαΐας`**; L426 `Isaiah`: `Ησάιας` → **`Ησαΐας`** (matching L66, L139); L431 `Habakkuk`: `Αβακούμ` → **`Αββακούμ`**; L434 `Obadiah`: `Οβαδίας` → **`Αβδιού`**
  - *(Verified authentic: L424 `Hoshea` and L425 `Hosea` are **both** **`Ωσηέ`** in Greek NWT — not a copy-paste error.)*

---

## 5. Grammar, Capitalization, Case Endings & Typography

| Line | Key | Current `text` | Proposed Fix | Issue |
|---:|---|---|---|---|
| 14 | `temple1` | `1513 Νισάν π.Χ. έως 1034 Ζιβ π.Χ.` | `Νισάν 1513 Π.Κ.Χ. έως Ζιβ 1034 Π.Κ.Χ.` | Reversed month/year order |
| 23 | `temple2` | `...1 Βασιλέων 6: 1` | `...1 Βασιλέων 6:1` | Stray space in verse ref `6: 1` |
| 32 | `30_year_war` | `Τριάντα χρόνια πολέμου στην Ευρώπη 1618-1648` | `Τριακονταετής Πόλεμος στην Ευρώπη 1618-1648` | Standard Greek historical name (cf. L175 `Εκατονταετής Πόλεμος`) |
| 42 | `event_exodus` | `Εξόδου από την Αίγυπτο...` | `Έξοδος από την Αίγυπτο...` | Wrong genitive `Εξόδου` → nominative `Έξοδος` |
| 45 | `event_destruction_jerusalem1` | `...(Ιεζεκιήλ 4: 5)` | `...(Ιεζεκιήλ 4:5)` | Stray space in verse ref `4: 5` |
| 58, 65, 68, 69 | `ransom`, `watchtower`, `new_world_translation1/2` | Straight ASCII `"..."` | Greek guillemets `«...»` | Inconsistent with `«...»` used in L62, L70–72, L74, L106, L135 |
| 122 | `qin-dynasty` | `Τσίν 221-207 π.Χ.` | `Τσιν 221-207 Π.Κ.Χ.` | Monosyllabic Greek word `Τσιν` should not carry tonos |
| 147 | `maya_postclassic_c` | `Πολιτισμός Maya - Μετακλασική περίοδο` | `Πολιτισμός των Μάγια – Μετακλασική περίοδος` | Accusative `περίοδο` → nominative `περίοδος` |
| 162 | `joseph_jacob_reunited` | `...(Γένεση 45:11 · 47: 9)` | `...(Γένεση 45:11 · 47:9)` | Stray space in verse ref `47: 9` |
| 179 | `tribulation` | `...(Μάρκος 13:19 · Δανιήλ 12: 1, Ματ 24:21, 22)` | `...(Μάρκος 13:19 · Δανιήλ 12:1· Ματθ. 24:21, 22)` | Stray space `12: 1`, `Ματ` → `Ματθ.` |
| 180 | `timeline_created` | `...δημιουργείται το 2023...` | `...δημιουργήθηκε το 2023...` | Present tense `δημιουργείται` → past `δημιουργήθηκε` |
| 228 | `joshua2` | `Ιησούς του ναυή` | `Ιησούς του Ναυή` | Lowercase `ναυή` |
| 435–438 | `Babylon`–`Rome` (`checked=True`) | `Δανιήλ 2:32, 36-38· 7:4` (etc.) | Keep `·` or normalize `U+0387` → `U+00B7` (`·`) | Non-NFC `U+0387` (`GREEK ANO TELEIA`) canonically decomposes to `U+00B7` (`·`, used in L134, L138–141, L162, L179) |
| 461 | `63BCE` (`checked=True`) | `63 Π.Κ.Χ` | `63 Π.Κ.Χ.` | Missing trailing period `.` (cf. L5, L457–460) |
| 464 | `7times` | `Αποκάλυψη 12: 9` | `Αποκάλυψη 12:9` | Stray space `12: 9` |
| 465 | `affliction2` | `Πράξεις 7: 6` | `Πράξεις 7:6` | Stray space `7: 6` |
| 518–519 | `western-han_c`, `eastern-han_c` | `Δυτικός Χαν` / `Ανατολικός Χαν` | `Δυτική Χαν` / `Ανατολική Χαν` | Feminine agreement with implied `δυναστεία` (cf. L511 `Δυτική Σια`) |
| 523 | `southern-dynasties_c` | `Νότια δυναστείες` | `Νότιες δυναστείες` | Neuter sg. `Νότια` with fem. pl. `δυναστείες` (cf. L522 `Βόρειες δυναστείες`) |
| 525, 526, 538 | `byzantine_empire_c`, `ottoman_empire_c`, `seljuk_empire_c` | `Βυζαντινή αυτοκρατορία`, `Οθωμανική αυτοκρατορία`, `αυτοκρατορία των Σελτζούκων` | `Βυζαντινή Αυτοκρατορία`, `Οθωμανική Αυτοκρατορία`, `Αυτοκρατορία των Σελτζούκων` | Lowercase `αυτοκρατορία` (L538 starts lowercase; cf. L143–145 `Αυτοκρατορία`) |

---

## 6. Questions Before Applying Changes

1. **EL-1 (Unambiguous Fixes):** Apply all unambiguous factual, GT-homonym, dropped-content, untranslated-text, footnote, and grammar/typography fixes in Sections 1–3 & 5 (including `to` → `έως`, flipped eras on L48/L59, tripled `της Γραφής` on L67, `Ehud`/`Job`/`Lot`/`Gad`/`Tema`/`Ham`/`Jonah`, `Southern`/`Northern Song`, dropped `Παγκόσμια Δύναμη`/`σκέλη`/`Shang`/`Inca`, duplicated `Μααλαλεήλ`/`Γαλιλαίο`, `ντο.`/`γ.`, untranslated dynasties/scholars, and stray verse-ref spaces)?
2. **EL-2 (Era Marker Standardization):** Standardize **all** era markers (`π.Χ.`/`μ.Χ.` across 38 unchecked rows, raw `C.E.`/`B.C.E.`/`CE`, calque `π.Κ.Ε.`/`Κ.Ε.`, and missing dot on L461 `63 Π.Κ.Χ`) to **`Π.Κ.Χ.`** / **`Κ.Χ.`** (matching `checked=True` L5–6 and L457–463), or keep secular `π.Χ.`/`μ.Χ.` in non-biblical historical rows?
3. **EL-3 (Circa, Verse & Watchtower Citation Markers):** Standardize all circa markers (`γ.`, `ντο.`, `περίπου`, `γύρω στο`) to compact **`περ.`** (already used on 14 rows) — or retain `περίπου` in full prose rows (L35, L37–41) — localize verse markers `(v5)`–`(v31a)` (L86, L88, L92) to **`(εδ. 5)`**–**`(εδ. 31α)`**, render `(w20 May)` (L95) as compact **`(w20.05)`** vs **`(Σκοπιά Μαΐου 2020)`**, and render `QfR` (L135) as **`ΣΚ`** vs **`ΕΑ`** (*Ερωτήσεις από Αναγνώστες*)?
4. **EL-4 (JW Greek NWT Proper Names & `U+0387` NFC Normalization):** Update all ~70 unchecked biblical names and theological phrases in Section 4C to match official JW Greek NWT (`jw.org/el`, e.g. `Γοθονιήλ`, `Αώδ`, `Δεββώρα`, `Θωλά`, `Αβαισάν`, `Αιλών`, `Αβδών`, `Χάλεβ`, `Ρουβήν`, `Λευί`, `Δείνα`, `Δαν`, `Ασήρ`, `Λεία`, `Βαλλά`, `Ζελφά`, `Βασεμάθ`, `Ευαίοι`, `Χουσίτες`, `Αμβρί`, `Σαλλούμ`, `Αββακούμ`, `Αβδιού`), and normalize `U+0387` (`·`) → `U+00B7` (`·`) on `checked=True` L435–438 for strict NFC parity or leave `checked=True` L435–438 untouched?
