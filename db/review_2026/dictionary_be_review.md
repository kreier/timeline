# Audit & Proposed Fixes for `db/dictionary_be.csv` (Branch `6.12`)

## Applied Status (2026-12-07, branch 6.12)

- **Updated active rows:** **507** active rows in `col 1` (`text`) of [dictionary_be.csv](../dictionary_be.csv) were populated/corrected from the audited `claude` (`col 12`) composite base (out of 539 active rows total; 32 active rows remained unchanged: `L2 version = '6.11'`, 26 `checked=True` numeric date spans `L471–L496`, and 5 already clean Cyrillic rows `L19 age_kings = 'гадоў'`, `L370–L372`, `L379`; all 33 `deprecated` rows `L541–L573`, header row, and all columns `c != 1` across the 573-line / 14-column LF CSV were preserved byte-for-byte unchanged).
- **Confirmed conventions applied:**
  - **BE-1 (Composite Base & Factual/Orthography Fixes):** Populated `text` from `claude` while preserving `L19 age_kings = 'гадоў'` and `L2 version = '6.11'`, fixing `L23` (`1 Цароў 6:1`), `L526` (`Асманская імперыя`), `L337` (`Іактан`), `L128` (`Тан`), `L354` (`6) Філістымляне: 1 Летапісаў 1:12`), `L366` (`17) Лідзяне: 1 Летапісаў 1:17`), `L355` (`7) Эфіопы [кушыты]: 2 Цароў 19:9`), `L25` (`3,5 года`), `L50` (`царом`), `L213` (`Ібцан`), `L423` (`Пеках`), `L430` (`Ерамія`), `L537` (`Князі Чынь і князі Нгуен`), plus all Section 3 & 5 orthography, proper-name, and en-dash fixes.
  - **BE-2 (Era, Circa, Dates & Verse Markers):** Standardized all era abbreviations (including `L5–L6`) to **`да н. э.`** / **`н. э.`** with space, added `г.`/`гг.` in prose and date spans, preserved `каля` for circa, normalized verse markers to `(в. 5)` / `(в. 30б)`, and normalized range hyphens to en-dash `–`.
  - **BE-3 (JW Belarusian & OT Forms):** Standardized to verified `jw.org/be` terminology (`Ягова` / `Сведкі Яговы`, `Мацвея`, `Адкрыццё`, `Ян` / `Янам`, `Дзеі`, `Другі закон`, `Лікі`, `Вялікае мноства`, `Вялікае бедства`, `Данііла` genitive, `Ёў`, `Ісая`) and Belarusian NWT/Syomukha-style OT names (`Сэт`, `Матусалах`, `Аўраам`, `Эхуд`, `Ефта`, `Эзра`, `Эстэр`, `Абакум`, `Аўдзей`).
  - **BE-4 (Citations & Loanwords):** Applied `(«Вартавая вежа», травень 2020)` with `г.` on `L95`, expanded `QfR` → `«Пытанні чытачоў»` on `L135` (keeping `магчымасцей`), kept `(Codex Argenteus)` on `L166` (`Срэбны кодэкс (Codex Argenteus), каля 505 г.`), and standardized `L502` to `COVID-19`.
- **Verification:** Confirmed 573 lines, 14 columns per row, LF (`\n`) line endings, 3/3 cuneiform parity (`L117` `gilgamesh`, `L151` `ur3`, `L152` `hammurabi`), `L208 Barak` includes `Дэбора` and `Яіль`, zero blank active rows, zero ZWSP/BOM, and NFC normalization.

## Summary of Findings

Out of **539 active** translatable rows in [dictionary_be.csv](../dictionary_be.csv) (plus 33 `deprecated` rows left untouched), only **26** are marked `checked=True` — all of them pure numeric date spans (`804 – 1431`, `1636-1912`, etc. on **L471–L496**). Only **15** active rows in `text` currently contain Cyrillic (`L5–L6`, `L19`, `L50`, `L135`, `L370–L379`), while **497 active rows** remain raw untranslated English (437 exact matches to `english` plus 60 older/divergent English strings). Including **8** defective Cyrillic rows (`L50`, `L135`, `L373–L378`) and **2** era-spacing normalizations (`L5–L6`), **507 / 539 active rows** require population or correction (leaving 26 `checked=True` numeric spans `L471–L496`, 1 version row `L2`, and 5 clean Cyrillic rows `L19`, `L370–L372`, `L379` unchanged).

### Recommended Base Column for One-Pass Population: `claude` (Composite with Targeted Overrides)

Both `gemini` (512 populated rows) and `claude` (511 populated rows) cover virtually all non-numeric active rows, while `google` (175), `chatgpt` (177), and `deepl` (174) are only partially populated:

- **Why `claude` is the cleaner primary base (over `gemini`):**
  - **Zero cuneiform corruption:** `claude` preserves all three Sumerian strings (`gilgamesh` L117, `ur3` L151, `hammurabi` L152) byte-for-byte, whereas `gemini` corrupts `hammurabi` into `Хамурапі 𒄩ам𒈬𒊏𒁉` (replacing `𒄠` with Cyrillic `ам`).
  - **Zero untranslated English biblical names:** `gemini` leaves `Zedekiah` (L418) untranslated and duplicates `Асія` across `Hoshea` (L424) and `Hosea` (L425).
  - **No severe footnote hallucinations:** `gemini` hallucinates `[Гібсон]` ("Gibson") for `[Gibeon]` in `Hivite_fn` (L369), coins `Хецямляне` (L363), typos `Мдыяніты` (L359), and uses raw English `-іты` calques (`Эдоміты`, `Маабіты`, `Аманіты` = fossil ammonites), whereas `claude` uses natural Slavic/Belarusian demonyms and `[Гіваон]`.
  - **Fewer broken prose/historical traps:** `claude` renders `Angloamerica2` (L132) as `Англа-амерыканская дзяржава... ступнямі` (whereas `gemini` drops "World Power" and writes `нагамі` = "legs"), avoids `gemini`'s broken `Своі` for "scrolls" (L63), `найціплейшым` (L180), Russian `Китаі` (L507), `Альтернатыўныя` (L76), `Акірынхскія` (L504), `Абавідскі` (L531), `Сярод князёў Чрын` (L537), and future-tense `Заваявае` (L447, L451).
- **Mandatory overrides on top of `claude`** (detailed in Sections 1–5 below):
  - Preserve `L19 age_kings = 'гадоў'` from `text`/`gemini` (empty in `claude`).
  - Fix ~38 factual, script, typo, calque, and Belarusian-orthography errors in `claude` (including critical `1 Царстваў 6:1` → `1 Цароў 6:1` at L23, `Атаманская` → `Асманская` at L526, `Якtan` → `Іактан`/`Яктан` at L337, `Філісціміяне` / `1 Летапіс`, `Пека`, `Ераміа`, `Іцан`, `Тімна`, `Дікла`, `постклассічны`, `Розетскі`, `даколумбавай`).
  - Standardize JW Belarusian (`jw.org/be`) era spacing (`да н. э.` / `н. э.`), date units (`г.`/`год`), and verified JW Belarusian terminology (`Ягова`, `Мацвея`, `Адкрыццё`, `Дзеі`, `Другі закон`, `Лікі`, `вялікае мноства`, `вялікае бедства`).

| Issue Category | Affected Active Rows | Key Findings & Examples |
|---|---:|---|
| **1. Critical factual, copy-paste, cuneiform & dropped-content bugs** | 9 (in `claude`/base) + 6 (`gemini` traps avoided) | `claude` L23 (`temple2`): **`1 Царстваў 6:1`** (= 1 Samuel instead of 1 Kings `1 Цароў 6:1`!); `claude` L526: **`Атаманская імперыя`** ("Ataman" calque → `Асманская`); `claude` L19 (`age_kings`): **empty** (keep `гадоў`); `claude` L128==L524: duplicate `Дынастыя Тан`; `claude` L354/366: incomplete `1 Летапіс` + typo `Філісціміяне`; `claude` L355: singular `Эфіоп [Кушыт]` for plural English; `claude` L430 `Ераміа`, L423 `Пека`, L213 `Іцан`; (`gemini` L152 corrupted cuneiform `𒄩ам𒈬𒊏𒁉`, L369 `[Гібсон]`, L418 `Zedekiah`, L424==L425 `Асія`) |
| **2. Severe machine-translation blunders & trap audit** | 6 (in `text`/`claude`) + 14 (`google`/`deepl`/`gemini` traps) | `text` L50 `became_king`: `каралём` → biblical `царом`; `claude` L25: ungrammatical `3,5 гады` → `3,5 года`; `claude` L537: `Лорды Чын` → `Князі Чынь`; `claude` L136: ambiguous `Напад Гога з Магога` → `з зямлі Магог`; `claude` L138: `кіраўнікоў` vs `сукіраўнікоў`; (`google` L15 active `Ісус хрысціў`, L25 `служэння Ісусу, выканана`, L59 reflexive `хрысціцца`, L114 `літары` "alphabet characters", L132 `Англаамерыканская мова` "language"!, `deepl` L86 `(стр. 5)` "page 5"!) |
| **3. Untranslated English/Latin, footnotes (`*_fn`) & proper names** | 497 (`text`) + 6 (`text` L373–378) + ~20 (`claude` overrides) | **497** active rows in `text` are still raw English; `text` L135 has `QfR`; `text` L373–378 (`Мехуджаэль`, `Мафушаіл`, `Джабал`, `Джубал`, `Зіла`, `Тубал-каін`) are English transliterations; `claude` leaves Latin in L64 `Septuaginta`, L166 `(Codex Argenteus)`, L502 `Covid-19`, plus non-standard/Russianized names (`Разецкі`, `Веньямін`, `Ота`, `Ісак`, `Навухаданосар`, `Заходняе/Усходняе Чжоу`, `Тэатыўакан`) |
| **4. Era / circa / verse markers & JW Belarusian (`jw.org/be`) consistency** | ~65 | Verified on `jw.org/be` / `wol.jw.org/be`: **`да н. э.`** / **`н. э.`** (with space; `claude` mostly omits space and drops `г.`/`год`), **`Ягова` / `Сведкі Яговы`** (`claude` uses Russian `Іегова`), **`Мацвея`** (`claude` uses `Матфея`), **`Адкрыццё`** (`claude` uses `Адкравенне` 5×), **`Ян`** (`claude` uses `Іаан`), **`Дзеі`**, **`Другі закон`**, **`Лікі`**, **`вялікае мноства`**, **`вялікае бедства`**; `(v5)` → `(в. 5)` / `(в. 30б)`; `(w20 May)` → `(«Вартавая вежа», травень 2020)` or `(w20 мая)` |
| **5. Grammar, orthography, typography & mixed-script cleanup** | ~25 | `claude` L337: mixed-script Latin **`Якtan`** → `Іактан`/`Яктан`; Russian orthography in `claude`: L147 `постклассічны` → `посткласічны`, L60 `даколумбавай` → `дакалумбавай`, L313 `Тімна` → `Цімна`, L344 `Дікла` → `Дыкла`, L257 `Іссахар` → `Ісахар`; declension L35 `з Варнавам` → `з Варнавай`, L37 `з Сілам (Сілуанам)` → `з Сілай (Сільванам)`; L158 `майя` → `мая`; L159 lowercase `заходняй` → `Заходняй`; L467 `1943 – 1513 г.` → `гг.`; normalize hyphen ranges to en-dash `–` |

---

## 1. Critical Factual, Copy-Paste, Cuneiform & Dropped-Content Bugs

Every structural, numeric, cuneiform, duplicate-key, and factual check was run across `text`, `gemini`, and `claude`:

### A. Critical Overrides Required on Top of `claude` (and `text`)

| Line | Key | English | Current `text` / `claude` | Proposed Fix | Issue |
|---:|---|---|---|---|---|
| 19 | `age_kings` | *(empty — post-age unit)* | `text`: `гадоў` / `claude`: *(empty)* | `гадоў` | **`claude` is empty!** Preserve `гадоў` from `text`/`gemini` so `became_king` + `<age> гадоў` renders properly |
| 23 | `temple2` | 479 years until the temple construction – 1 Kings 6:1 | `claude`: `479 гадоў да пабудовы храма – 1 Царстваў 6:1` | `479 гадоў да пабудовы храма – 1 Цароў 6:1` | **Wrong Bible book!** In Russian/Belarusian Synodal numbering, `1 Царстваў` = **1 Samuel** (1 Kings is `3 Царстваў`), whereas NWT/Belarusian Protestant numbering (`1 Цароў`, also used by `claude` in L355 `2 Цароў 19:9` and `gemini` in L23) puts 1 Kings = **`1 Цароў`** |
| 128 | `tang-dynasty1_c` | Tang | `claude`: `Дынастыя Тан` | `Тан` | **Duplicate value** identical to L524 `tang-dynasty2_c` (`Tang dynasty`); `gemini` rightly uses `Тан` (matching L169 `Мэйдзі`, L178 `Суй`) |
| 213 | `Ibzan` | Ibzan | `claude`: `Іцан` | `Ібцан` | **Dropped consonant `б`** (`gemini` has `Ібцан`) |
| 354 | `Casluh_fn` | 6) Philistines: 1 Chronicles 1:12 | `claude`: `6) Філісціміяне: 1 Летапіс 1:12` | `6) Філістымляне: 1 Летапісаў 1:12` | **Typo `Філісціміяне`** (`Філістымляне`) + incomplete book title `1 Летапіс` → **`1 Летапісаў`** (also fix `1 Летапіс` in L366 `Lud_fn`) |
| 355 | `Cush_fn` | 7) Ethiopians [Cushites]: 2 Kings 19:9 | `claude`: `7) Эфіоп [Кушыт]: 2 Цароў 19:9` | `7) Эфіопы [кушыты]: 2 Цароў 19:9` | Translated from older singular `Ethiopian [Cushite]`; `english` is plural **`Ethiopians [Cushites]`** |
| 423 | `Pekah` | Pekah | `claude`: `Пека` | `Пеках` | **Dropped final `-х`** (`gemini` has `Пеках`) |
| 430 | `Jeremiah` | Jeremiah | `claude`: `Ераміа` | `Ерамія` *(or `Іерамія` — see Sec. 4)* | **Typo / dropped `-я`** in `claude` (`Ераміа`) |
| 526 | `ottoman_empire_c` | Ottoman Empire | `claude`: `Атаманская імперыя` | `Асманская імперыя` | **False-friend calque** from English *Ottoman* (`Атаманская` = "ataman/hetman"); standard Belarusian is **`Асманская імперыя`** (as in `gemini`) |

### B. Severe `gemini` Defects Avoided by Choosing `claude` as Base

*(Documented so `gemini` is NOT copied blindly on these rows.)*

- **L152 `hammurabi`**: `gemini` corrupts the cuneiform `𒄩𒄠𒈬𒊏𒁉` into `𒄩ам𒈬𒊏𒁉` (inserting Cyrillic `ам` in place of Sumerian `𒄠`). `claude` (`Хамурапі 𒄩𒄠𒈬𒊏𒁉`) is 100% intact.
- **L369 `Hivite_fn`**: `gemini` hallucinates `20) Хівеі [Гібсон]: Ісус Навін 9:3, 7` ("Gibson"!) instead of `[Гіваон]` / `[Гаваон]`. `claude` has `[Гіваон]`.
- **L418 `Zedekiah`**: `gemini` leaves raw English `Zedekiah`; `claude` has `Седэкія`.
- **L424 `Hoshea` & L425 `Hosea`**: `gemini` duplicates `Асія` on both keys; `claude` distinguishes `Асія` (king) / `Осія` (prophet) — though note both share the Hebrew root הוֹשֵׁעַ (*Асія* in Belarusian).
- **L63 `dead_sea_scrolls`**: `gemini` writes `Напісаны Своі Мёртвага мора` (`Своі` = "one's own" instead of `сувоі` = "scrolls").
- **L537 `revival_le_dynasty_c`**: `gemini` hallucinates `Сярод князёў Чрын...` ("Among the lords...").

---

## 2. Severe Machine-Translation Blunders & Known-Trap Audit

All known traps from `README.md` were verified across `text`, `claude`, `gemini`, `google`, `chatgpt`, and `deepl`:

### A. Fixes Needed in `text` / `claude`

| Line | Key | English | Current `text` / `claude` | Proposed Fix | Issue |
|---:|---|---|---|---|---|
| 25 | `jesus_service` | 3.5 years of Jesus’ service, executed Nisan 14, 33 C.E. | `claude`: `3,5 гады служэння Ісуса, пакараны смерцю 14 нісана 33 н.э.` | `3,5 года служэння Ісуса, пакараны смерцю 14 нісана 33 г. н. э.` | **Ungrammatical plural `3,5 гады`**: after decimal fractions in Belarusian, genitive singular **`3,5 года`** is required (as in `gemini`/`gpt`). (`google` has active dative blunder `служэння Ісусу, выканана` = "serving Jesus, carried out"!) |
| 50 | `became_king` | becomes king at age | `text`: `становіцца каралём ва ўзросце` | `становіцца царом ва ўзросце` | Current `text` uses European `каралём`; biblical Israel/Judah kings on `jw.org/be` and in `claude`/`google`/`gpt` use **`царом`** (matching `Цар Паўночны`, `Цар Навухаданасар`) |
| 136 | `gog_of_magog` | Attack of Gog of Magog (Ezekiel 38:1, 2, 9-12, 18-23) | `claude`: `Напад Гога з Магога (Езэкііля 38:1, 2, 9-12, 18-23)` | `Напад Гога з зямлі Магог (Езэкііля 38:1, 2, 9–12, 18–23)` | `з Магога` is ambiguous (reads like a place/person name); `gemini`/`gpt` `з зямлі Магог` is clearer and unambiguous |
| 138 | `anointed` | Gathering of Kingdom rulers (Matthew 24:31; 1 Corinthians 15:50-53; 1 Thessalonians 4:15-17) | `claude`: `Збор кіраўнікоў Царства (Матфея 24:31; ...)` | `Збор кіраўнікоў Царства (Мацвея 24:31; 1 Карынфянам 15:50–53; 1 Фесаланікійцаў 4:15–17)` | `claude` uses `Матфея` instead of `jw.org/be` **`Мацвея`**; `gemini` uses `сукіраўнікоў` ("co-rulers") and `1 Карынфянам` (dative) vs `1 Фесаланікійцаў` (genitive) |
| 141 | `great_crowd` | A great crowd survives Armageddon (Revelation 7:9, 14; Psalm 37:9-11) | `claude`: `Вялікі натоўп выжывае пасля Армагедона (Адкравенне 7:9, 14; Псальма 37:9-11)` | `Вялікае мноства перажывае Армагедон (Адкрыццё 7:9, 14; Псалом 37:9–11)` | `jw.org/be` theological term is **`вялікае мноства`** (not `Вялікі натоўп`), **`Адкрыццё`** (not `Адкравенне`), and **`Псалом`** (consistent with `claude` L314, L349) |
| 179 | `tribulation` | The Great Tribulation (Mark 13:19; Daniel 12:1; Matt 24:21, 22) | `claude`: `Вялікая скруха (Марка 13:19; Данііл 12:1; Матфея 24:21, 22)` | `Вялікае бедства (Марка 13:19; Данііла 12:1; Мацвея 24:21, 22)` | `jw.org/be` uses **`Вялікае бедства`** (`Вялікая скруха` in `claude` is Russian-influenced; `Вялікі смутак` in `gemini` is non-JW); also `Матфея` → `Мацвея` |
| 537 | `revival_le_dynasty_c` | Trịnh lords and Nguyễn lords | `claude`: `Лорды Чын і лорды Нгуен` | `Князі Чынь і князі Нгуен` | Anglicism `Лорды` ("British lords") instead of Vietnamese historical title **`Князі Чынь і князі Нгуен`** |

### B. `google` / `deepl` / `gemini` Trap Audit Summary

- **Passed cleanly in `claude` (and `gemini`)**: `Ham` (`Хам`), `Lot` (`Лот`), `Job` (`Іоў`/`Ёў`), `Dan` (`Дан`), `Medan` (`Мэдан`/`Медан`), `Levi` (`Левій`), `Basemath` (`Басмат`), `Mahalath` (`Магалаф/`/`Махалат/`), `southern-song_c`/`northern-song_c` (`Паўднёвая/Паўночная Сун`), `vandals`/`vandals_c` (`Каралеўства вандалаў і аланаў`/`Вандалы`), `lombard_c` (`Лангабардскае каралеўства`), `lachish_letters`/`lachish_reliefs` (`Лахішскія лісты/рэльефы`), `timespan_judges2` (`Час суддзяў`), `affliction`/`affliction1` (`прыгнечанне`/`прыгнёту`), `69weeks` (`Ісус ахрышчаны`), `cornelius` (`Карнілій ахрышчаны`), `Barak` (`Барак, Дэбора, Яіль`), `daniel2_8` (`Устанаўлівае ўладу над Ізраілем` / `Валадарыць над Ізраілем`), `c.` (`каля`), Chinese dynasties (`120–129`).
- **Traps caught in `google` / `deepl` / `gemini` (do NOT pull from these columns)**:
  - `google`: L15 `Ісус хрысціў` (active), L59 `хрысціцца` (reflexive), L29 `7 разоў` ("7 times" repetition!), L114 `літары` ("alphabet characters"), L118 raw `Sîn-lēqi-unninni`, L132 `Англаамерыканская мова` ("Anglo-American language"!), L149 `вынаходнік Года Госпада` (literal "Year of the Lord"), L106–112 raw `c.`/`в.`/`бл.`.
  - `deepl`: L86 `(стр. 5)` ("page 5" for `(v5)`!), L88 raw `(v11, 12)`, L92 raw `(v28)`, L95 `па стане на 20 мая` ("as of May 20"!).

---

## 3. Untranslated English/Latin, Footnotes (`*_fn`) & Proper Names

### A. Current `text` Column (497 Untranslated Rows + Raw English Transliterations)

- **497 active rows** in `text` are still raw English (`L3–4`, `L7–18`, `L20–49`, `L51–134`, `L136–369`, `L380–470`, `L497–540`), including 60 outdated English strings not yet re-synced (`6000 years human history visualized`, `Timeline of humankind`, `400 year infliction`, `Schammah`, `Jeoahaz`, `Schallum`, `Habakuk`, `BC`/`CE`, etc.).
- **L135 `peace_security`** in `text` already has Belarusian (`«Мір і бяспека!» (1 Фесаланікійцаў 5:3, гэта адна з магчымасцей, QfR 26/2, 25/11)`), but leaves **`QfR`** untranslated (`claude` translates it as `«Пытанні чытачоў»`).
- **L373–L378 (Cain's genealogy in `text`)** contain raw English-phonetic transliterations instead of Belarusian biblical names:
  - L373 `Mehujael`: `Мехуджаэль` → `Мехуіяэл` / `Мехіяэл`
  - L374 `Methushael`: `Мафушаіл` → `Метушаэл` / `Мафусал` *(note: Methushael ≠ Methuselah L188! `Метушаэл` / `Мэтушаэл` avoids conflating them)*
  - L375 `Jabal`: `Джабал` → `Явал`
  - L376 `Jubal`: `Джубал` → `Ювал`
  - L377 `Zillah`: `Зіла` → `Ціла` / `Цыла`
  - L378 `Tubal-cain`: `Тубал-каін` → `Тувал-Каін`

### B. Untranslated Latin/English & Proper-Name Overrides Needed on `claude`

| Line | Key | English | `claude` | Proposed Fix | Issue |
|---:|---|---|---|---|---|
| 64 | `septuagint` | Septuagint LXX translated | `Пераклад Septuaginta (LXX)` | `Пераклад Септуагінты (LXX)` *(or `Перакладзена Септуагінта (LXX)`)* | Untranslated Latin **`Septuaginta`** |
| 105 | `rosetta` | Rosetta stone 196 B.C.E. | `Розетскі камень 196 да н.э.` | `Разецкі камень, 196 г. да н. э.` | Russian `о` (`Розетский`) → Belarusian `а` (**`Разецкі`**) + `г.` |
| 118 | `epic_gilgamesh` | Epic of Gilgamesh (Sîn-lēqi-unninni) | `Эпас пра Гільгамеша (Сін-лека-унінні)` | `Эпас пра Гільгамеша (Сін-лекі-унніні)` | `лека` → **`лекі`** (matching `lēqi`, as in `gpt`/`dpl`) |
| 149 | `Dionysius_Exiguus` | Dionysius Exiguus, inventor of Anno Domini | `Дыянісій Малы, стваральнік сістэмы Anno Domini` | `Дыянісій Малы, стваральнік сістэмы Anno Domini` *(keep Latin `Anno Domini` as technical term)* | Clean (`Дыянісій` is standard Narkamauka; `gemini` has `Дзіянісій`) |
| 166 | `argenteus` | Codex Argenteus c. 505 | `Срэбны кодэкс (Codex Argenteus) каля 505` | `Срэбны кодэкс (Codex Argenteus), каля 505 г.` *(or drop parenthetical Latin — see Q4)* | Parenthetical Latin `(Codex Argenteus)` |
| 265 | `Benjamin` | Benjamin | `Веньямін` | `Беніямін` *(or `Веніямін`)* | Russian `Веньямин` (`-ья-`) instead of Belarusian `Веніямін` / `Беніямін` (`gemini`: `Бенямін`) |
| 445 | `daniel2_1` | King Nebuchadnezzar | `Цар Навухаданосар` | `Цар Навухаданасар` | Russian `о` → Belarusian аканне **`Навухаданасар`** (as in `gemini`) |
| 499 | `Nero` | Nero | `Нерон` | `Нерон` | Clean (`gemini` has `Нэрон`) |
| 500 | `Galba-Otho-Vitellius` | Galba, Otho and Vitellius (Year of the Four Emperors) | `Гальба, Ота і Вітэлій (Год чатырох імператараў)` | `Гальба, Атон і Вітэлій (Год чатырох імператараў)` | Roman Emperor Otho in Belarusian historiography is **`Атон`** (`Ота` is modern German) |
| 501 | `Vespasian` | Vespasian | `Веспасіян` | `Веспасіян` | Clean (`gemini` over-akanne `Вяспасіян` is non-standard) |
| 502 | `covid19` | Covid-19 | `Covid-19` | `COVID-19` *(or `Кавід-19` — see Q4)* | Mixed-case `Covid-19` |
| 514 | `Newton` | Isaac Newton | `Ісак Ньютан` | `Ісаак Ньютан` | Standard Belarusian spelling is **`Ісаак`** (as in `gemini`) |
| 516 | `western-zhou_c` | Western Zhou | `Заходняе Чжоу` | `Заходняя Чжоу` | Feminine agreement with *дынастыя* (matching L518 `Заходняя Хань`, L511 `Заходняя Ся`, and `gemini`) |
| 517 | `eastern-zhou_c` | Eastern Zhou | `Усходняе Чжоу` | `Усходняя Чжоу` | Same as L516 (matching L519 `Усходняя Хань` and `gemini`) |
| 530 | `Teotihuacan_c` | Teotihuacan | `Тэатыўакан` | `Тэатыуакан` | Hypercorrection `ў` before vowel `а` in loanword → standard **`Тэатыуакан`** (`gemini`) |
| 534 | `wulfila` | Wulfila Bible | `Біблія Вульфілы` | `Біблія Ульфілы` *(or `Біблія Вульфілы`)* | `Ульфіла` (`gemini`) is standard in Belarusian encyclopedias |

### C. Footnotes Cluster (L349–L369) Overrides on `claude`

- **L354 `Casluh_fn` & L366 `Lud_fn`**: `1 Летапіс` → **`1 Летапісаў`** (and L354 `Філісціміяне` → **`Філістымляне`**).
- **L355 `Cush_fn`**: `7) Эфіоп [Кушыт]: 2 Цароў 19:9` → **`7) Эфіопы [кушыты]: 2 Цароў 19:9`** (matching plural `english`).
- **L356 `Edom_fn` & L359 `Midian_fn`**: `Лічбы` → **`Лікі`** (verified on `jw.org/be`; also `Едамцы` → `Эдомцы` / `Эдомяне` and `Мідыянцы` → `Мадыяніцяне` / `Мідыяніцяне` to align with L261 `Эдом` / L310 `Мідыян`).
- **L357 `Moab_fn`**: `Другазаконне` → **`Другі закон`** (verified on `jw.org/be`).
- **L363 `Heth_fn`**: `Хеты` is cleaner than `gemini`'s `Хецямляне`.
- **L369 `Hivite_fn`**: `20) Хівеі [Гіваон]: Ісус Навін 9:3, 7` (clean in `claude`, avoiding `gemini`'s `[Гібсон]`; note `[Гаваон]` is the Synodal form).

---

## 4. Era / Circa / Verse Markers & JW Belarusian (`jw.org/be`) Verification

Web verification against `jw.org/be` and `wol.jw.org/be` confirmed the following official JW Belarusian conventions, while also revealing that **a complete Belarusian NWT Bible (`Пераклад новага свету`) is not indexed online on `jw.org/be`** (publications quote verses using Belarusian JW terminology alongside traditional Belarusian translations such as Syomukha/Charniauski). Where online Belarusian JW data is sparse or split across traditions, both variants are documented below and raised in Section 6:

### A. Verified JW Belarusian (`jw.org/be` / `wol.jw.org/be`) Conventions
- **Era abbreviations:** **`да н. э.`** and **`н. э.`** **with space** before `э.` (verified verbatim on `wol.jw.org/be`: *«Скарачэнне „да н. э.“ азначае „да нашай эры“, а скарачэнне „н. э.“ — „нашай эры“»* and *«у 539 годзе да н. э.»*).
  - In `dictionary_be.csv`, `text` L5–L6 currently have `да н.э.` / `н.э.` (no space); `gemini` uses `да н. э.` / `н. э.` (47×/19×); `claude` mixes `да н.э.`/`н.э.` (42×/24×) with `да н. э.`/`н. э.` (7×/5× on Daniel 2 L457–463, L466–470) and drops `г.`/`год` on many dates (`у 1844`, `29 н.э.`). Standard Belarusian typography & JW `jw.org/be` require **`да н. э.`** / **`н. э.`** with `г.`/`год`/`гг.` where idiomatic (e.g., `29 г. н. э.`, `607 г. да н. э.`, `1593–1473 гг. да н. э.`).
- **God's name & Organization:** **`Ягова`** and **`Сведкі Яговы`** (verified verbatim on `jw.org/be` / `wol.jw.org/be`), whereas `claude` uses Russian-Synodal **`Іеговы` / `Іегова`** (`L66`, `L68`) and `gemini` uses **`Егавы` / `Егава`**.
- **Verified JW Belarusian (`jw.org/be`) Bible book names vs. `claude`:**
  - **`Мацвея`** (verified on `jw.org/be`: *Мацвея 6:9, 6:10, 7:13, 14*), whereas `claude` uses Russian **`Матфея`** (4×: L96, L137, L138, L179) and `gemini` mixes `Мацвея` (L96) with `Матфея` (3×).
  - **`Адкрыццё`** (verified on `jw.org/be`: *Адкрыццё 21:4*, locative *Адкрыцці 20:4*), whereas `claude` uses Russianism **`Адкравенне`** (5×: L74, L134, L139, L140, L141) and `Адкрыццё` only on L464!
  - **`Ян` / `Яна`** (verified on `jw.org/be`: *Яна 1:18, 17:26*), whereas `claude` uses Russian **`Іаан` / `Іаанам`** (L35, L74).
  - **`Дзеі`** (verified on `jw.org/be`: *Дзеі 1:8, 17:11*), matching `claude` (L80, L83, L465; `gemini` uses `Дзеянні` on L80, L83).
  - **`Другі закон`** and **`Лікі`** (verified on `jw.org/be`: *Другі закон 6:4—9*, *Лікі 23:19*), whereas `claude` uses **`Другазаконне`** (L357) and **`Лічбы`** (L356, L359).
  - **`Ісая` / `Ісаі`** (verified on `jw.org/be`: *Ісаі 45:18*), matching `claude` (L66, L139, L426 uses `Ісаія`).
  - **`Данііла`** (genitive in verse citations on `jw.org/be`: *Данііла 2:44*), whereas `claude` mixes nominative `Данііл` (L24, L29, L58, L59, L84, L85, L94, L179, L435–439) and genitive `Данііла` (L132, L163–165).
  - **`1 Цароў` / `2 Цароў`** vs `1 Валадарстваў`: `jw.org/be` uses `1 Цароў` / `2 Цароў` (or `1 Самуіла` for 1 Samuel), matching `claude` L355 (`2 Цароў 19:9`) and `gemini` L23 (`1 Цароў 6:1`) — fixing `claude` L23 `1 Царстваў 6:1`.
- **Verified JW Belarusian theological phrases (`jw.org/be`):**
  - `great_crowd` (L141): **`Вялікае мноства`** (instead of `Вялікі натоўп`).
  - `tribulation` (L179): **`Вялікае бедства`** (instead of `Вялікая скруха` / `Вялікі смутак`).
  - `king_north` / `king_south` (L87, L89, L91, L163, L164): verified May 2020 Watchtower (`jw-cdn.org`) uses **`паўночны цар`** / **`паўднёвы цар`** (and **`Цар Поўначы` / `Цар Поўдня`** in `claude` are also idiomatic).

### B. Uncertain / Split Biblical Proper Names (No Full Online Belarusian NWT)
Because `jw.org/be` lacks a full online NWT Bible index, several Old Testament personal names vary between traditional Belarusian Protestant/JW usage (Syomukha/NWT-style) and Russian-Synodal-influenced usage (`claude`):
- L182 `Seth`: `Сэт` (`gemini`) vs `Сіф` (`claude`)
- L188 `Methuselah`: `Матусалах` (`gemini`) vs `Мафусал` (`claude`)
- L200 `Abraham`: `Аўрагам` (`gemini`, typo for `Аўраам`) vs `Абрагам` (`claude`, standard Belarusian is `Аўраам` or `Абрагам`)
- L206 `Ehud`: `Эхуд` (`gemini`) vs `Аод` (`claude`)
- L208 `Barak`: `Барак, Дэбора, Яіль` (`claude`) vs `Варак, Дэвара, Яіль` (`gemini`) — `jw.org/be` shows `Барак` and `Дэбора`
- L212 `Jephthah`: `Ефта` (`gemini`) vs `Іэфтай` (`claude`)
- L223 `Ezra`: `Эзра` (`gemini`/`claude` L352) vs `Ездра` (`claude` L223)
- L225 `Esther`: `Эстэр` (`gemini`, L85 `goo`/`gpt`/`dpl`) vs `Эсфір` (`claude`, `gemini` L85)
- L226 `Job`: `Ёў` (`gemini` L226, `claude` L361) vs `Іоў` (`claude` L226) — `Ёў` is standard Belarusian Narkamauka (and already consistent in `claude` L361!)
- L351/424–425 `Hosea`/`Hoshea`: `Асія` (`gemini` L351/424/425, `claude` L424) vs `Осія` (`claude` L351/425)
- L431 `Habakkuk`: `Абакум` (`gemini`) vs `Авакум` (`claude`)
- L434 `Obadiah`: `Аўдзей` (`gemini`) vs `Авдзій` (`claude`)

### C. Circa, Verse & Watchtower Reference Markers
- **Circa `c.`:** Consistently **`каля`** in both `claude` and `gemini` (clean!).
- **Verse `(v5)`, `(v30b)` (L86, L88, L92):** Standardize to **`(в. 5)`**, **`(в. 10)`**, **`(в. 18, 19)`**, **`(в. 28)`**, **`(в. 30б)`**, **`(в. 31а)`** (matching `claude`'s Cyrillic `б`/`а`; also L94 `40b` → `40б` or keep Latin `b` if preferred).
- **Watchtower citation `(w20 May)` (L95):** `claude` expands to **`Расія з 2017 г. («Вартавая вежа», травень 2020)`**, whereas `gemini` keeps `(w20 травень)` (see Q4).

---

## 5. Grammar, Orthography, Typography & Script Cleanup

| Line | Key | `claude` (Current Base) | Proposed Fix | Issue |
|---:|---|---|---|---|
| 3 | `pdf_title` | `6000 гадоў гісторыі чалавецтва — храналогія` | `6 000 гадоў гісторыі чалавецтва — Храналогія` | Space thousands separator `6 000` (matching `gemini`/`gpt`) + capitalized subtitle |
| 14 | `temple1` | `нісан 1513 да н.э. – зіў 1034 да н.э.` | `Нісан 1513 г. да н. э. – Зіў 1034 г. да н. э.` | Capitalize initial `Нісан` (and `Зіў`), add `г.` and space in `да н. э.` |
| 35 | `missionary1` | `...з Варнавам і Іаанам Маркам` | `...з Варнавай і Янам Маркам` | Masc. `-а` declension: instrumental **`з Варнавай`** (not `Варнавам`); `Іаанам` → `Янам` |
| 36 | `circumcision` | `Пытанне абразання ў Антыёхіі, канферэнцыя ў Іерусаліме каля 49 н.э.` | `Пытанне пра абразанне ў Антыёхіі, сустрэча ў Іерусаліме, каля 49 г. н. э.` | `сустрэча` ("meeting/council") is more natural than `канферэнцыя` |
| 37 | `missionary2` | `Другое місіянерскае падарожжа каля 49–52 н.э. з Сілам (Сілуанам)` | `Другое місіянерскае падарожжа, каля 49–52 гг. н. э. з Сілай (Сільванам)` | `Silas` is masc. `-а` declension (`з Сілай`); `Silvanus` in Belarusian is **`Сільванам`** (`Сілуан` is Russian) |
| 60 | `columbus` | `Заканчэнне даколумбавай эпохі ў Амерыцы ў 1492` | `Заканчэнне дакалумбавай эпохі ў Амерыцы, 1492 г.` | Russian `о` in `даколумбавай` → Belarusian аканне **`дакалумбавай`** |
| 147 | `maya_postclassic_c` | `Цывілізацыя майя — постклассічны перыяд` | `Цывілізацыя мая — посткласічны перыяд` | Russian double `сс` + `і` (`постклассічны`) → **`посткласічны`**; `майя` → **`мая`** (also L146, L158) |
| 159 | `xia-dynasty2` | `каля 2070 – каля 1600 да н.э.; эпоха ўпершыню згадана ў перыяд заходняй Чжоу` | `каля 2070 – каля 1600 гг. да н. э.; эпоха ўпершыню згадана ў перыяд Заходняй Чжоу` | Lowercase `заходняй` → proper noun **`Заходняй Чжоу`** |
| 180 | `timeline_created` | `Гэтая храналогія створана ў 2023 годзе, самым спякотным годзе ў гісторыі чалавецтва і за апошнія 125 000 гадоў` | `Гэтая храналогія створана ў 2023 годзе, самым гарачым годзе ў гісторыі чалавецтва за апошнія 125 000 гадоў` | `самым гарачым` (`google`/`gpt`/`dpl`) fits climate records more idiomatically than `спякотным` |
| 257 | `Issachar` | `Іссахар` | `Ісахар` | Double `сс` → single `с` in Belarusian (`gemini`: `Ісахар`) |
| 313 | `Timna` | `Тімна` | `Цімна` | Russian/Ukrainian **`Ті`** → Belarusian **`Цімна`** (`gemini`: `Цімна`) |
| 337 | `Joktan` | `Якtan` | `Іактан` *(or `Яктан`)* | **Mixed-script Latin `tan`** inside Cyrillic! |
| 344 | `Diklah_Obal` | `Дікла, Овал` | `Дыкла, Обал` *(or `Дыкла, Авал`)* | Russian/Ukrainian **`Ді`** → Belarusian **`Дыкла`** (`gemini`: `Дыкла`) |
| 467 | `430years` | `1943 – 1513 г. да н. э.` | `1943 – 1513 гг. да н. э.` | Singular `г.` on a two-date span → **`гг.`** |
| 120–129, 176, 435–439, 463, 466, 468–470 | *hyphen ranges* | `1600–1046`, `41-43`, `1914-1918`, etc. | `–` (en-dash) consistently | Normalize remaining ASCII hyphens in year/verse ranges (e.g., L94, L132, L134, L138–141, L356, L435–439, L463, L466, L468–470) to en-dash `–` |

*(Zero invisible characters `\u200b`/`\ufeff`/`\u200c`/`\u200d` and zero non-NFC decomposed strings were found in `text`, `gemini`, or `claude`. Rows **L2** `6.11` and **L471–L496** `checked=True` numeric spans should remain untouched.)*

---

## 6. Questions Before Applying Changes

1. **BE-1: Populate `text` from `claude` composite base?** Approve populating the 505 active translatable/defective rows of `text` from `claude` while preserving `L19 age_kings = 'гадоў'` (from `text`/`gemini`) and applying all unambiguous factual, typo, calque, script, and Belarusian-orthography fixes in Sections 1–3 & 5 (including `L23 1 Цароў 6:1`, `L526 Асманская імперыя`, `L337 Іактан`, `L354 1 Летапісаў` / `Філістымляне`, `L50 царом`, `L25 3,5 года`, `L105 Разецкі`, `L147 посткласічны`, `L213 Ібцан`, `L423 Пеках`, `L430 Ерамія`, `L537 Князі Чынь і князі Нгуен`)?
2. **BE-2: Era spacing (`да н. э.` / `н. э.`) and date units (`г.` / `год`)?** Standardize all era markers (including L5–L6) to **`да н. э.`** / **`н. э.`** (with space before `э.`, matching `jw.org/be` and Belarusian orthography) and add **`г.`/`гг.`** on prose/span dates where `claude` omits it (e.g., `29 г. н. э.`, `1593–1473 гг. да н. э.`), or keep compact `да н.э.` / `н.э.` without space?
3. **BE-3: JW Belarusian (`jw.org/be`) terminology vs. Russian-Synodal forms?** Standardize to verified `jw.org/be` forms (**`Ягова` / `Сведкі Яговы`**, **`Мацвея`**, **`Адкрыццё`**, **`Ян`**, **`Дзеі`**, **`Другі закон`**, **`Лікі`**, **`Вялікае мноства`**, **`Вялікае бедства`**, **`Данііла`** genitive, **`Ёў`**), and for Old Testament names without an online Belarusian NWT index (`Seth` `Сэт`/`Сіф`, `Methuselah` `Матусалах`/`Мафусал`, `Abraham` `Аўраам`/`Абрагам`, `Ehud` `Эхуд`/`Аод`, `Jephthah` `Ефта`/`Іэфтай`, `Esther` `Эстэр`/`Эсфір`, `Habakkuk` `Абакум`/`Авакум`), prefer Belarusian NWT-style/Syomukha (`Сэт`, `Аўраам`, `Эстэр`, `Ёў`) or keep `claude`'s Synodal forms?
4. **BE-4: Citation & Latin/loanword preferences (`L95`, `L135`, `L166`, `L502`)?**
   - `L95 king_north5` (`(w20 May)`): use `claude`'s explicit **`(«Вартавая вежа», травень 2020)`** or compact **`(w20 мая)`**?
   - `L135 peace_security`: expand `QfR` → **`«Пытанні чытачоў»`** (as in `claude`) or keep `QfR`?
   - `L166 argenteus`: keep parenthetical **`(Codex Argenteus)`** or use **`Срэбны кодэкс`** only?
   - `L502 covid19`: **`COVID-19`** (international Latin) or **`Кавід-19`** (Cyrillic, as in `gemini`)?
