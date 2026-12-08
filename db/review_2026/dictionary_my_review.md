# Audit & Proposed Fixes for `db/dictionary_my.csv` (Branch `6.12`)

## Applied Status (2026-12-08, branch `6.12`)

- **Updated rows:** **536** active rows in `db/dictionary_my.csv` (column `text` only; `L2 version = '6.12'`, `L19 age_kings = 'နှစ်တွင် ဘုရင်ဖြစ်လာခဲ့သည်'`, and `L50 became_king = ' '` preserved unchanged; all 33 `deprecated` rows, header row, and non-text columns unchanged).
- **Confirmed conventions applied:**
  - **MY-1 (Base + Full Overrides):** Populated from audited `claude` (`col[12]`) with all Section 1–5 overrides (`L208 Barak` `ဗာရက်၊ ဒေဗောရ၊ ယေလ`, 3/3 Sumerian cuneiform parity on `L117`/`L151`/`L152`, SOV `L19`/`L50` split preserved, all GT/MT traps, footnotes `L349–L369`, `jw.org/my` NWT spellings incl. `L183 ဧနောရှ်`, `L194 ဧဗာ`, `L195 ဖာလက်`, `L207 ရှံဂါ`, `L209 ဂိဒေါင်`, `L236 ဇေရုဗ္ဗဗေလ`, `L263`/`L412 မနာရှေ`, `L387`/`L401`/`L402 ယောရှ`, `L400`/`L401`/`L415 ယောခတ်`, 11+ tall-AA `ါ` fixes, 3 `U+1025`→`U+1009` fixes, 53 ` ၊` spacing cleanups, and 0 ZWSP/BOM/non-NFC).
  - **MY-2 (Era Markers):** Standardized all valid era markers (and `L5–L6` legends) to JW Burmese NWT **`ဘီစီအီး` / `စီအီး`**, and stripped the 5 spurious `စီအီး` markers on `L90`, `L95`, `L126–127`, `L177`.
  - **MY-3 (Native Digits):** Converted all numeric digits in active `text` rows to native Burmese digits (`၀–၉`), including `L471–L496` date ranges, while keeping `L2 version = '6.12'` and `L505 p52 = 'ပေပီရပ်စ် P52'` (plus technical citation `L135 QfR 26/2, 25/11` and Watchtower code `L95 w20`) in ASCII.
  - **MY-4 (Circa, Daniel 11 Verses, `(w20 May)`, `QfR`):** Localized all 29 valid `c.` markers to **`ခန့်`** (and stripped hallucinated `L527` span), standardized Daniel 11 verse markers on `L86`, `L88`, `L92` to compact **`(ငယ် ...)`**, and preserved `L95` `(w20 မေ)` and `L135` `QfR 26/2, 25/11`.
- **Integrity verification:** Passed (`573` LF-terminated lines, `15` columns/row, `3/3` cuneiform parity, `0` unintended blank active rows, `0` ZWSP/BOM/ZWNJ/non-NFC, `11/11` renamed keys verified).

## Summary of Findings

Out of **539 active translatable rows** in [dictionary_my.csv](../dictionary_my.csv) (572 total data rows; 33 `deprecated`), only **26 / 539** are marked `checked=True` — and all 26 are pure numeric date ranges (`L471–L496`). In column `text` (`col[1]`):
- **1** active row (`L19 age_kings`: `'နှစ်တွင် ဘုရင်ဖြစ်လာခဲ့သည်'`) contains Myanmar (Burmese) text, paired intentionally with blank **`L50 became_king`** (`' '`) for Burmese SOV word order (`<N> နှစ်တွင် ဘုရင်ဖြစ်လာခဲ့သည်`).
- **27** active rows are pure numeric/version strings (`L2 version`: `'6.12'`, and the 26 `checked=True` ranges `L471–L496`).
- **510** active rows in `text` remain **untranslated or stale English**: **456** match current `english` byte-for-byte (`483` raw `english` matches minus `L2` and `L471–L496`), and **54** hold stale pre-sync English strings (`400 year infliction` on `L83`/`L101`, `Schammah` on `L282`, `Jeoahaz` on `L400–401`, `Schallum` on `L420`, `Habakuk` on `L431`, `Psalms` on `L349`, `Ethiopian [Cushite]` on `L355`, `Inca empire` on `L528`, `Seljuk empire` on `L538`, and old `BC`/`BCE`/`CE`/`AD` markers).

Because `text` is **94.6% untranslated (`510 / 539`)**, this audit also evaluates all non-empty candidate translation columns (`claude` `col[12]`: 511 rows; `gemini` `col[11]`: 511 rows; `deepl` `col[13]`: 175 rows; `google` `col[9]`: 171 rows; `chatgpt` `col[10]`: 68 rows):
- **Recommended Base Column:** **`claude` (`col[12]`)**, supplemented by targeted **`gemini` (`col[11]`)** / **`google` (`col[9]`)** selections and **verified JW Burmese NWT (`jw.org/my`) overrides**.
- **Why `claude` beats `gemini` and `google` as the structural base:**
  - **`gemini` (`col[11]`) is unusable as a primary base:** **78 active rows** suffer from severe cross-script Unicode token bleed injecting Thai (`ั`, `อมบาร์ด` in `L3`, `L540`), Khmer (`លូកា`, `ស៊ីដូន`, `បាប៊ីሎန်`, `សេបា`, `ហាវិល` in `L79`, `L236`, `L239`, `L324–328`, `L346–348`, `L353`, `L359`, `L362`, `L397`, `L427`, `L430`, `L447`), Hebrew, Gujarati, Ethiopic, Georgian, Sinhala, Oriya, Hangul, Thaana, Kannada, Gurmukhi, and Tibetan characters inside Burmese words, plus **3 ZWSP** (`L3`), **2 ZWNJ** (inside Sinhala `L251–252`), **4 non-NFC** strings (`L26`, `L28`, `L174`, `L511`), **dropped Sumerian cuneiform** (`L117`), and severe factual hallucinations (`L23`: `၃ မင်းဆက်` "3 Kings"; `L80`: `တမန်တော် ၁:၂၃` "Acts 1:23"; `L101`: `၄၀၁` instead of `400`; `L166`: `ဘီစီအီး ၅၀၅` = BCE instead of CE; `L354`: `ယာခုပ်ပထမစောင်` "1 James" instead of 1 Chronicles; `L86`: `သုံးဆယ်`/`လေးဆယ်` = "30"/"40" for Antiochus III / Seleucus IV).
  - **`google` (`col[9]`)** only covers **171 / 539** rows (completely empty for `L181–L540`), drops cuneiform (`L117`), drops `Daniel 9:24` (`L59`), drops `pre-` (`L60`), mixes Burmese (`၀–၉`) and ASCII (`0–9`) digits across and within rows (`L14`, `L45`, `L80`, `L85`, `L112`, `L159`), and leaves dozens of English names/titles untranslated.
  - **`claude` (`col[12]`)** populates all **511** non-numeric rows (leaving `L2`, `L19`, and `L471–L496` untouched), preserves **3/3 Sumerian cuneiform** strings (`L117`, `L151`, `L152`) byte-for-byte, has **0 ZWSP/ZWNJ/NFD**, uses consistent Burmese digits (`၀–၉`, keeping `L135 QfR 26/2, 25/11` and `L505 P52` ASCII), and has **only 1** foreign-script character (`L127` Telugu `ో`).
- **However, `claude` cannot be copied blindly:** It requires extensive overrides before populating `text` — specifically for `L50 became_king` (keep `text` `' '` for SOV), **14 critical factual/book/hallucination fixes** (`L23`, `L25`, `L29`, `L41`, `L62`, `L70`, `L88`, `L127`, `L166`, `L355`, `L360`, `L414`, `L416–417`, `L445`, `L448–449`, plus hallucinated dates/wrong dynasties in `L506–507`, `L525–527`, `L535–536`), **~28 MT blunders & untranslated Latin words**, **~45 JW Burmese NWT book/name/term alignments**, **82 era markers + 30 `c.` markers**, **11 Myanmar tall-AA (`ါ` vs `ာ`) orthography fixes**, and **53 stray spaces before `၊`**.

| Issue Category | Flagged Active Rows | Summary / Examples |
|---|---:|---|
| **1. Critical factual, copy-paste, dropped-content & cuneiform bugs** | 510 *(in `text`)* / 23 *(`claude` base)* | `text`: 510 untranslated/stale rows (incl. 54 pre-sync English); `claude` overrides: `L50` SOV split, `L23` `၁ ရာဇဝင်ချုပ်` (1 Chr instead of `၁ ဘုရင်များ`), `L25`/`L41` `မွေးကွယ်` (`executed` → `ကွပ်မျက်ခံရ`), `L29` `၇ ပတ်` ("7 weeks" → `ခုနစ်ကာလ`), `L62` `ဒုတိယဇူလျာ ကာလ` (`4th century`), `L70` `ဘူးပူးစစ်ပွဲ` (`စစ်အေးတိုက်ပွဲ`), `L88` `ပွဲဦးပထမတိုက်ပွဲ` (Actium), `L127` Telugu `ో`, `L166` hallucinated `(ဝူလ်ဖီလာ...)`, `L355` `၂ ရာဇဝင်` (`၂ ဘုရင်များ`), `L360` `၁ ရာမု` (`၁ ရှမွေလ`), `L414`/`L416–417` `ယောရှ`/`ယေဟောဝ်ကင် ဒုတိယ`, `L445` `ဗုခဒ်နေဇာ`, `L448–449` shifted `ယုဒလူများ`, `L506–507`/`L525–527`/`L535–536` hallucinated dates & `Trần`/`Lê` dynasties |
| **2. Severe Google Translate & LLM blunders** | ~25 | `deepl`: active-voice `ရေချိုးပေးခဲ့သည်` (`L15`, `L59`), `(၂၀ မေ)` for `(w20 May)` (`L95`); `google`: `အစ္စရေးဌာနခွဲ` (`L43`), `ကိုလံဘီယာခေတ်` (`L60`), `Lachish စာလုံး` (`L114`), `လူမည်းသေဆုံးမှု` (`L176`); `claude`: `လိပ်ခြင်ပေများ` (`L63`), `ကြည့်ရှုမြင်းပြင်` (`L65`), `ဝပ်ကာဝါ` (`L67`), `ကျောက်ဖဲ` (`L105`, `L116`), `ဆိုလောမ် မြောင်းကြော်` (`L131`), `အင်္ဂလုပ်` (`L90`, `L132`, `L444`, `L455`), `ကလပ်သစ်ကာလ` (`L146–147`), `ဖြည်သောင်းကာ` (`L149`), `ကျက်ကွက်` (`L158`), `မဲသေနာ` (`L176`), `ပါပေါင်ပါရီ` (`L504–505`) |
| **3. Untranslated English/Latin, footnotes (`*_fn`) & proper names** | 510 *(text)* / ~62 *(`claude` base)* | 7 untranslated Latin/English titles in `claude` (`L51`, `L64`, `L149`, `L153–154`, `L166`, `L171`); footnotes `L349–L369` (`ဟောရှ`, `၁ ရာမု`, `၂ ရာဇဝင်`, `က`, missing `-လူများ`/`-လူမျိုး`); NWT names (`နောဧ`, `ရှေမ`, `ဗာရက်၊ ဒေဗောရ၊ ယေလ`, `ရှံဆုန်`, `ရှမွေလ`, `လောတ`, `ဗေသွေလ`, `ရာခေလ`, `ဇိလပ`, `ဣရှမေလ`, `မနာရှေ`, `ယောခတ်`, `ယောရှ`, `ဧလိရှဲ`, `အာခတ်`, `ယောရှိ`, `ယောယကိမ်`, `ယောယခိန်`, `ရှလ္လုံ`, `ဟောရှေ`, `ဟဗက္ကုတ်`, `မီဒို-ပါးရှား`) |
| **4. Era markers, `c.`, verse markers & JW NWT consistency** | ~125 | `claude` uses Latin `B.C.E.`/`C.E.` on 82 rows (plus spurious `C.E.` on `L90`, `L95`, `L126–127`, `L177`) vs. `jw.org/my` **`ဘီစီအီး` / `စီအီး`**; raw English `c.` on 30 rows (`L35–41`, `L51`, `L75–78`, `L106`, `L108–112`, `L114–116`, `L120–121`, `L130`, `L148`, `L159`, `L166`, `L171`, `L173`, `L527`) vs. **`ခန့်`**; `(း၅)` vs. `(အခန်းငယ် ၅)`/`(ငယ် ၅)`; `ဘိုင်ဘယ်လ်` → `သမ္မာကျမ်းစာ`, `မာတဲ` → `မဿဲ`, `၁ ကောရိန္တု` → `၁ ကောရိန္သု`, `မာဂုဂ်မှ ဂေါဂ်` → `မာဂေါဂပြည်သား ဂေါဂ`, `လူအများ` → `လူအုပ်ကြီး` |
| **5. Grammar, Myanmar orthography (`ါ` vs `ာ`), & typography** | ~68 | **11** Myanmar tall-AA (`ါ` `U+102B` vs. `ာ` `U+102C`) errors in `claude` (`ပောလု` → `ပေါလု` on `L35`, `L37–41`; `အလက်ဇန္ဒာ` → `အလက်ဇန္ဒါ` on `L84`, `L450`; `ဂာတံ` → `ဂါတံ` `L291`; `ဂိရဂ္ဂာရှိ` → `ဂိရဂ္ဂါရှိ` `L321`; `ဟာဒောရမ်` → `ဟာဒေါရမ်` `L342`); **53** stray leading spaces before `၊` (` ၊`); `L72` stray space (`ကိုဒက်ဗာတီကန်နပ် စ်`); `L135` `QfR 26/2 ၊ 25/11` → `, `; straight `"..."` → `“...”`; `L159`/`L516–517` Zhou (`ဇောင်`/`ဇော` → `ကျိုး`) |

*(Total active rows flagged in `text` for population/update: **510**; remaining **29** active rows are `L2 version`, `L19 age_kings`, `L50 became_king`, and the `26` `checked=True` numeric ranges `L471–L496`.)*

---

## 1. Critical Factual, Copy-Paste, Dropped-Content & Cuneiform Bugs

### A. Structural, Unicode & Cuneiform Scan Across Columns
All 539 active rows were scanned mechanically (`573` LF-terminated lines, `15` columns per row):
- **Cuneiform parity (`L117 gilgamesh`, `L151 ur3`, `L152 hammurabi`):** `text`, `claude`, and `deepl` preserve all Sumerian cuneiform signs byte-for-byte (`𒇽𒆥𒄄𒀀𒀝𒂵`, `𒋀𒀕𒆠`, `𒄩𒄠𒈬𒊏𒁉`). Both **`gemini`** and **`google`** **dropped all 6 cuneiform signs** in `L117 gilgamesh`.
- **ZWSP, ZWNJ, NFD & Foreign-Script Corruption:**
  - `text`: **0** ZWSP/BOM, **0** ZWJ/ZWNJ, **0** non-NFC, **0** Burmese `၀`/Letter `ဝ` confusions.
  - `claude`: **0** ZWSP/BOM, **0** ZWJ/ZWNJ, **0** non-NFC, **0** `၀`/`ဝ` confusions, and **only 1** foreign-script character (`L127 wu-zhou`: Telugu vowel `ో` `U+0C4B` in `ဝူဇో`).
  - `gemini`: **78 rows** corrupted with foreign-script characters (Thai, Khmer, Hebrew, Gujarati, Ethiopic, Georgian, Sinhala, Oriya, Hangul, Thaana, Kannada, Gurmukhi, Tibetan), **3 ZWSP** (`L3`), **2 ZWNJ** (inside Sinhala `L251–252`), and **4 non-NFC** strings (`L26`, `L28`, `L174`, `L511`).
- **Intentional SOV layout (`L19 age_kings` + `L50 became_king`):** `text` already splits these intentionally for Burmese SOV word order (`L19`: `'နှစ်တွင် ဘုရင်ဖြစ်လာခဲ့သည်'`, `L50`: `' '`). **`claude` filled `L50` with `'အသက် — နှစ်တွင် ရှင်ဘုရင်ဖြစ်'` and left `L19` empty** — we must **override `claude` and keep existing `text` on both `L19` and `L50`**.
- **Duplicate values across distinct `english` keys:** In `claude`, `L446 destroys Jerusalem` and `L453 Destroys Jerusalem` both become `ယေရုရှလင် ဖျက်ဆီး` — this is expected because Burmese has no letter case (parallel to `english` differing only in capitalization). However, **`claude` `L414 Josiah` (`ယောရှ`) collides with `jw.org/my` `Jehoash` (`ယောရှ`)** and **`L416–417` collapse `Jehoiakim` and `Jehoiachin` into `ယေဟောဝ်ကင်` / `ယေဟောဝ်ကင် ဒုတိယ`**, which are critical factual errors fixed below.

### B. Critical Overrides Required on Top of the `claude` Base

| Line | Key | English | `claude` Base Value | Proposed Override for `text` | Issue |
|---:|---|---|---|---|---|
| 19 | `age_kings` | `' '` | `''` *(empty)* | `နှစ်တွင် ဘုရင်ဖြစ်လာခဲ့သည်` *(keep `text`)* | Intentional SOV split paired with `L50` |
| 50 | `became_king` | `becomes king at age` | `အသက် — နှစ်တွင် ရှင်ဘုရင်ဖြစ်` | `' '` *(keep `text`)* | Filling `L50` breaks `<N> <age_kings>` rendering |
| 23 | `temple2` | `479 years until the temple construction – 1 Kings 6:1` | `...— ၁ ရာဇဝင်ချုပ် ၆:၁` | `ဗိမာန်တော်တည်ဆောက်သည်အထိ နှစ် ၄၇၉ — ၁ ဘုရင်များ ၆:၁` | **Wrong Bible book:** `claude` wrote `၁ ရာဇဝင်ချုပ်` (**1 Chronicles**) instead of NWT **`၁ ဘုရင်များ`** (`gemini`: `၃ မင်းဆက်`; `google`: `၁ ဓမ္မရာဇဝင်`) |
| 25 | `jesus_service` | `3.5 years of Jesus’ service, executed Nisan 14, 33 C.E.` | `ယေရှု၏ ဝန်ဆောင်မှု နှစ် ၃.၅ ၊ C.E. ၃၃ နိသန်လ ၁၄ ရက် မွေးကွယ်` | `ယေရှု၏ အမှုဆောင်လုပ်ငန်း ၃.၅ နှစ်၊ စီအီး ၃၃ နိသန်လ ၁၄ ရက်တွင် ကွပ်မျက်ခံရ` | **Garbled `မွေးကွယ်`** for `executed` (`ကွပ်မျက်ခံရ`); commercial `ဝန်ဆောင်မှု` → `အမှုဆောင်လုပ်ငန်း` |
| 29 | `7times2` | `7 times – 2520 years to the Messianic Kingdom 1914 C.E. (Daniel 4:23)` | `အချိန် ၇ ပတ် — C.E. ၁၉၁၄ မေရှိယနိုင်ငံတော် နှစ် ၂၅၂၀ (ဒံယေလ ၄:၂၃)` | `ခုနစ်ကာလ — စီအီး ၁၉၁၄ မေရှိယနိုင်ငံတော်သို့ နှစ် ၂,၅၂၀ (ဒံယေလ ၄:၂၃)` | **Critical theological error:** `၇ ပတ်` = **"7 weeks"** instead of `jw.org/my` **`ခုနစ်ကာလ`** (`7 times`) |
| 41 | `rome2` | `Paul’s second imprisonment in Rome c. 65 C.E., 2 Timothy written, Paul executed` | `ပောလု ရောမတွင် ဒုတိယအကြိမ် အချုပ်ကျ c. C.E. ၆၅ ၊ တိမောသေ ဒုတိယစာ ရေးသား ၊ ပောလု မွေးကွယ်` | `ပေါလု ရောမမြို့တွင် ဒုတိယအကြိမ် အချုပ်ကျ (စီအီး ၆၅ ခန့်)၊ ၂ တိမောသေကျမ်း ရေးသား၊ ပေါလု ကွပ်မျက်ခံရ` | **Garbled `မွေးကွယ်`** → `ကွပ်မျက်ခံရ`; dropped `2` in `2 Timothy` (`၂ တိမောသေ`); tall-AA `ပေါလု` |
| 62 | `tischendorf` | `Tischendorf discovers the Codex Sinaiticus from the 4th century in 1844` | `တစ်ချင်ဒေါ့မှ ၁၈၄၄ တွင် ဒုတိယဇူလျာ ကာလ ကိုဒက်ဆိုင်နိုင်တစ်ကို ရှာဖွေတွေ့ရှိ` | `တစ်ရှန်ဒေါ့ဖ်သည် ၁၈၄၄ ခုနှစ်တွင် ၄ ရာစုမှ ကိုဒက်စ် ဆိုင်းနားတစ်ကျမ်းကို ရှာဖွေတွေ့ရှိ` | **Hallucinated `ဒုတိယဇူလျာ ကာလ`** ("second Julian period"!) for `4th century` (`၄ ရာစု` / `စတုတ္ထရာစု`) |
| 70 | `cold_war` | `Geopolitical situation labeled “Cold War” 1945-1991` | `ဘူးပူးစစ်ပွဲ ၁၉၄၅–၁၉၉၁` | `“စစ်အေးတိုက်ပွဲ” ဟု သတ်မှတ်ခေါ်ဝေါ်သော ပထဝီနိုင်ငံရေးအခြေအနေ ၁၉၄၅–၁၉၉၁` | **Hallucinated `ဘူးပူးစစ်ပွဲ`** ("gourd-hot war") + truncated clause; `jw.org/my` uses **`စစ်အေးတိုက်ပွဲ`** |
| 88 | `king_south` | `Ptolemy I, II, III, IV (v11, 12), V (v15, 16) to the Battle of Actium 31 B.C.E.` | `...မှ B.C.E. ၃၁ ပွဲဦးပထမတိုက်ပွဲ အကြိမ်ပတ်ထိ` | `တော်လမီ ပထမ၊ ဒုတိယ၊ တတိယ၊ စတုတ္ထ (ငယ် ၁၁၊ ၁၂)၊ ပဉ္စမ (ငယ် ၁၅၊ ၁၆) မှ ဘီစီအီး ၃၁ အက်တီယမ်တိုက်ပွဲအထိ` | **Hallucinated `ပွဲဦးပထမတိုက်ပွဲ အကြိမ်ပတ်ထိ`** ("first-round match") instead of **Battle of Actium** (`အက်တီယမ်တိုက်ပွဲ`) |
| 127 | `wu-zhou` | `690-705 Wu Zhou` | `C.E. ၆၉၀–၇၀၅ ဝူဇో` | `၆၉၀–၇၀၅ ဝူကျိုး` | **Foreign-script bug:** Telugu `ో` (`U+0C4B`) in `ဝူဇో`; spurious `C.E.` |
| 166 | `argenteus` | `Codex Argenteus c. 505` | `Codex Argenteus c. ၅၀၅ (ဝူလ်ဖီလာ ဘိုင်ဘယ်လ် မိတ္တူ)` | `ကိုဒက်စ် အာဂျင်တီးယပ်စ် (၅၀၅ ခန့်)` | **Hallucinated extra clause** `(ဝူလ်ဖီလာ ဘိုင်ဘယ်လ် မိတ္တူ)` not in `english` |
| 355 | `Cush_fn` | `7) Ethiopians [Cushites]: 2 Kings 19:9` | `၇) ဧသီယိုးပျ [ကုရှိ] — ၂ ရာဇဝင် ၁၉:၉` | `၇) အီသီယိုးပီးယား [ကုရှ] လူမျိုးများ — ၂ ဘုရင်များ ၁၉:၉` | **Ambiguous/wrong book `၂ ရာဇဝင်`** (looks like 2 Chronicles); NWT `2 Kings` is **`၂ ဘုရင်များ`** |
| 360 | `Amalek_fn` | `12) Amalekites: 1 Samuel 15:2` | `၁၂) အာမာလက်လူများ — ၁ ရာမု ၁၅:၂` | `၁၂) အာမာလက်လူများ — ၁ ရှမွေလ ၁၅:၂` | **Garbled book `၁ ရာမု`** instead of NWT **`၁ ရှမွေလ`** |
| 414 | `Josiah` | `Josiah` | `ယောရှ` | `ယောရှိ` | **Wrong king / collision:** `ယောရှ` is `Jehoash`; `jw.org/my` Josiah is **`ယောရှိ`** |
| 416 | `Jehoiakim` | `Jehoiakim` | `ယေဟောဝ်ကင်` | `ယောယကိမ်` | Non-standard spelling; verified on `jw.org/my`: **`ယောယကိမ်`** |
| 417 | `Jehoiachin` | `Jehoiachin` | `ယေဟောဝ်ကင် ဒုတိယ` | `ယောယခိန်` | **Critical factual error:** called `Jehoiachin` "Jehoiakim II"; `jw.org/my` uses **`ယောယခိန်`** |
| 445 | `daniel2_1` | `King Nebuchadnezzar` | `ဗုခဒ်နေဇာ ရှင်ဘုရင်` | `နေဗုခဒ်နေဇာဘုရင်` | **Truncated name:** dropped initial syllable `နေ` (`နေဗုခဒ်နေဇာ`) |
| 448 | `daniel2_4` | `Cyrus decrees return` | `ကုရုမင်း ယုဒလူများ ပြန်ရောက်ရန် ကြေညာ` | `ကုရုမင်း ပြန်သွားရန် အမိန့်ထုတ်` | **Shifted `ယုဒလူများ` ("of Jews")** from `L449` into `L448` |
| 449 | `daniel2_5` | `of Jews to Jerusalem` | `ယေရုရှလင်သို့` | `ယုဒလူများ ယေရုရှလင်မြို့သို့` | **Dropped `ယုဒလူများ`** (shifted to `L448`) |
| 506 | `qing-dynasty_c` | `Qing dynasty` | `ချင်း မင်းဆက် ၁၆၃၆–၁၉၁၂` | `ချင်း မင်းဆက်` | **Hallucinated dates `၁၆၃၆–၁၉၁၂`** not in `english` |
| 507 | `ming-dynasty_c` | `Ming dynasty in imperial China` | `မင် မင်းဆက် ၁၃၆၈–၁၆၄၄` | `တရုတ်အင်ပါယာရှိ မင် မင်းဆက်` | **Hallucinated dates `၁၃၆၈–၁၆၄၄`** + dropped `in imperial China` |
| 525 | `byzantine_empire_c` | `Byzantine Empire` | `ဗိုင်ဇင်တိုင်း အင်ပါယာ ၃၃၀–၁၄၅၃` | `ဗိုင်ဇန်တိုင်း အင်ပါယာ` | **Hallucinated dates `၃၃၀–၁၄၅၃`** not in `english` |
| 526 | `ottoman_empire_c` | `Ottoman Empire` | `အော်တိုမန် အင်ပါယာ ၁၂၉၉–၁၉၂၂` | `အော်တိုမန် အင်ပါယာ` | **Hallucinated dates `၁၂၉၉–၁၉၂၂`** not in `english` |
| 527 | `Genghis` | `Genghis Khan` | `ချင်ဂစ်ခမ် c. ၁၁၆၂ – ၁၂၂၇ ဩဂုတ်` | `ဂျင်ဂစ်ခန်` *(or `ချင်ဂစ်ခန်`)* | **Hallucinated date span `c. ၁၁၆၂ – ၁၂၂၇ ဩဂုတ်`** not in `english` |
| 535 | `tran_dynasty_c` | `Trần dynasty` | `ဆုံး မင်းဆက် ၁၂၂၅–၁၄၀၀` | `ထရန် မင်းဆက်` | **Wrong dynasty `ဆုံး` ("Song"!)** + hallucinated dates `၁၂၂၅–၁၄၀၀` |
| 536 | `le_dynasty_c` | `Lê dynasty` | `ကြဲ မင်းဆက် ၁၄၂၈–၁၅၂၇` | `လေ မင်းဆက်` | **Garbled dynasty `ကြဲ`** + hallucinated dates `၁၄၂၈–၁၅၂၇` |

*(Note: Why `gemini` was not chosen as base — despite good natural prose on some rows, `gemini` fails mechanically on **78 foreign-script rows**, **3 ZWSP**, **2 ZWNJ**, **4 non-NFC**, dropped cuneiform on `L117`, and factual blunders including `L23` `၃ မင်းဆက်` ["3 Kings"], `L80` `တမန်တော် ၁:၂၃` ["Acts 1:23"], `L86` `အန္တိအုတ် သုံးဆယ်` / `ဆီလူးကပ် လေးဆယ်` ["Antiochus 30" / "Seleucus 40"], `L101` `၄၀၁` ["401"], `L166` `ဘီစီအီး ၅၀၅` ["BCE"], and `L354` `ယာခုပ်ပထမစောင်` ["1 James"].)*

---

## 2. Severe Google Translate & Machine-Translation Blunders

Auditing `claude`, `google`, `deepl`, and `gemini` against every 2026 playbook trap reveals classic MT errors that must be overridden so none enter `text`:

| Line | Key | English | MT Trap Found | Proposed Burmese (`text`) | Issue |
|---:|---|---|---|---|---|
| 15, 59 | `69weeks`, `cornelius` | `Jesus baptized...` / `Cornelius baptized...` | `deepl`: `...ရေချိုးပေးခဲ့သည်` | `စီအီး ၂၉ ဆောင်းဦးတွင် ယေရှု နှစ်ခြင်းခံ` / `...ကော်နေလိ ဗတ္တိဇံခံ...` | `deepl` translated active-voice `baptized` as **"washed/bathed someone"** (`claude`'s passive/experiential `ဗတ္တိဇံခံ` is correct) |
| 43 | `event_division_kingdom` | `Division of Israel 997 B.C.E.` | `google`: `ဘီစီ ၉၉၇ တွင် အစ္စရေးဌာနခွဲ` | `ဘီစီအီး ၉၉၇ ဣသရေလနိုင်ငံ ကွဲပြားခြင်း` | `google` read `Division` as **"department / branch office"** (`ဌာနခွဲ`) |
| 60 | `columbus` | `End of the pre-Columbian period...` | `google`: `ကိုလံဘီယာခေတ် 1492 ကုန်ဆုံး` | `အမေရိကတိုက်တွင် ကိုလံဘတ်မတိုင်မီကာလ ကုန်ဆုံးခြင်း (၁၄၉၂)` | `google` dropped `pre-` and read `Columbian` as **Colombia** |
| 63 | `dead_sea_scrolls` | `Dead Sea Scrolls written` | `claude`: `သေဆုံးသောသမုဒ္ဒရာ လိပ်ခြင်ပေများ` | `ပင်လယ်သေ ကျမ်းလိပ်များ ရေးသားခဲ့` | `claude` wrote **"Dead Ocean rolled-mosquito-leaves"** (`လိပ်ခြင်ပေများ`); `deepl` wrote `သေသမုဒ္ဒရာစာရွက်များ` ("dead ocean papers") |
| 65 | `watchtower` | `First issue of “Zion’s Watch Tower and Herald of Christ’s Presence”...` | `claude`: `“ဇိအုန်၏ ကြည့်ရှုမြင်းပြင်နှင့်...”` | `“ဇိအုန်ကင်းမျှော်စင်နှင့် ခရစ်တော်ရောက်ရှိခြင်းသံတော်ဆင့်” ပထမစာစောင် ၁၈၇၉ တွင် ထုတ်ဝေ` | `claude` garbled `Watch Tower` as **`ကြည့်ရှုမြင်းပြင်`** ("looking-horse-field"!) instead of **`ကင်းမျှော်စင်`** |
| 67 | `gilead_school` | `Watchtower Bible School of Gilead...` | `claude`: `ဂိလဒ်ဝပ်ကာဝါ ဘိုင်ဘယ်လ်ကျောင်း` | `ကင်းမျှော်စင် ဂိလဒ် သမ္မာကျမ်းစာကျောင်း ၁၉၄၃ ဖေဖော်ဝါရီ ၁ ရက် တနင်္လာနေ့တွင် စတင်` | `claude` garbled `Watchtower` as phonetic `ဝပ်ကာဝါ` instead of **`ကင်းမျှော်စင်`** |
| 74 | `john` | `John writes “Revelation” while exiled on Patmos 96-98 C.E.` | `claude`: `ပတ်မော့ကျွန်းပေါ်တွင် ကနဦး ဖယ်ထုတ်ခြင်းခံနေသော ဂျွန်...` | `ပတ်မုကျွန်းတွင် ပြည်နှင်ဒဏ်ခံရစဉ် ယောဟန်သည် “ဗျာဒိတ်ကျမ်း” ကို ရေးသားခဲ့သည် (စီအီး ၉၆–၉၈)` | `claude` garbled `exiled` as `ကနဦး ဖယ်ထုတ်ခြင်းခံ` and used secular `ဂျွန်` instead of NWT **`ယောဟန်`** |
| 95 | `king_north5` | `Russia since 2017 (w20 May)` | `deepl`: `(၂၀ မေ)` | `၂၀၁၇ ခုနှစ်မှစ၍ ရုရှား (w20 မေ)` | `deepl` misread Watchtower ref `(w20 May)` as **"20 May"**; `gemini` dropped `w20` (`မေလ၊ ကင်းမျှော်စင်`). Keep `(w20 မေ)` from `claude` |
| 105, 116 | `rosetta`, `mesha_stele` | `Rosetta stone` / `Mesha Stele (Moabite stone)` | `claude`: `...ကျောက်ဖဲ` | `ရိုဇက်တာကျောက်စာ ဘီစီအီး ၁၉၆` / `မေရှာကျောက်စာ (မောဘကျောက်စာ) ဘီစီအီး ၈၄၀ ခန့်` | `claude` translated `stone/stele` as **`ကျောက်ဖဲ`** ("stone playing-card") instead of **`ကျောက်စာ`** |
| 114 | `lachish_letters` | `Lachish letters c. 590 B.C.E.` | `google`: `Lachish စာလုံး`; `claude`: `လာချစ် စာပေများ` | `လာခိရှ် စာလွှာများ ဘီစီအီး ၅၉၀ ခန့်` | `google` read `letters` as **"alphabet characters"** (`စာလုံး`); `claude` wrote **"literature"** (`စာပေများ`) instead of correspondence **`စာလွှာများ`** |
| 131 | `siloam-tunnel` | `Hezekiah extends Siloam tunnel` | `claude`: `ဟေဇကိရ ဆိုလောမ် မြောင်းကြော် တည်ဆောက်` | `ဟေဇကိသည် ရှိလောင်ဥမင်လိုဏ်ခေါင်းကို တိုးချဲ့ဖောက်လုပ်` | `claude` has typo `ဟေဇကိရ`, non-NWT `ဆိုလောမ်` (`jw.org/my`: **`ရှိလောင်`**), and nonsense **`မြောင်းကြော်`** ("fried ditch"!) for `tunnel` |
| 132, 444, 455 | `Angloamerica2`, `Angloamerica_c`, `daniel2_11` | `Anglo-American World Power...` | `claude`: `အင်္ဂလုပ်-အမေရိကန်...` | `အင်္ဂလို-အမေရိကန် ကမ္ဘာ့အာဏာစက်...` | Typo **`အင်္ဂလုပ်`** throughout `claude`; verified `jw.org/my`: **`အင်္ဂလို-အမေရိကန် ကမ္ဘာ့အာဏာစက်`** |
| 136 | `gog_of_magog` | `Attack of Gog of Magog...` | `claude`: `မာဂုဂ်မှ ဂေါဂ်တိုက်ခိုက်ခြင်း`; `gemini`: `ဗာဂေါ့၏ တိုက်ခိုက်မှု` | `မာဂေါဂပြည်သား ဂေါဂ၏ တိုက်ခိုက်ခြင်း (ယေဇကျေလ ၃၈:၁၊ ၂၊ ၉–၁၂၊ ၁၈–၂၃)` | Verified on `jw.org/my`: official JW Burmese term is **`မာဂေါဂပြည်သား ဂေါဂ`** |
| 141 | `great_crowd` | `A great crowd survives Armageddon...` | `claude`: `လူအများ အာမဂေဒုန်ကို...` | `လူအုပ်ကြီးသည် အာမဂေဒုန်ကို အသက်ရှင်ကျော်လွှားရ (ဗျာဒိတ် ၇:၉၊ ၁၄၊ ဆာလံ ၃၇:၉–၁၁)` | `claude` dropped `great` (`လူအများ` = "many people"); `jw.org/my` Rev 7:9 uses **`လူအုပ်ကြီး`** |
| 146, 147 | `maya_classic_c`, `maya_postclassic_c` | `Maya civilization – Classic / Postclassic period` | `claude`: `...ကလပ်သစ်ကာလ` / `နောက်ကလပ်သစ်ကာလ` | `မာယာယဉ်ကျေးမှု — ဂန္ထဝင်ခေတ်` / `မာယာယဉ်ကျေးမှု — ဂန္ထဝင်နောက်ပိုင်းခေတ်` | `claude` garbled `Classic` as **`ကလပ်သစ်`** ("new club"!) instead of **`ဂန္ထဝင်ခေတ်`** (`gemini`) |
| 149 | `Dionysius_Exiguus` | `Dionysius Exiguus, inventor of Anno Domini` | `claude`: `ဒိုင်ဩနီဆပ်ဆပ် ဖြည်သောင်းကာ ၊ Anno Domini ဆင်တင်သူ` | `ဒီယိုနီဆီးယပ်စ် အက်ဇီဂွပ်စ်၊ အန်နို ဒိုမီနီ (Anno Domini) တီထွင်သူ` | Garbled gibberish **`ဖြည်သောင်းကာ`** & **`ဆင်တင်သူ`** |
| 158 | `maya_calendar` | `Calculated beginning of Maya calendar...` | `claude`: `မာယာ ပြက္ခဒိန် အစ ကျက်ကွက်...` | `တွက်ချက်ထားသော မာယာပြက္ခဒိန်အစ ဘီစီအီး ၃၁၁၄ ဩဂုတ် ၁၁ ရက်` | Garbled **`ကျက်ကွက်`** for `Calculated` (`တွက်ချက်ထားသော`) |
| 176 | `black_death` | `Black Death 1346-1353` | `google`: `လူမည်းသေဆုံးမှု`; `claude`: `မဲသေနာ` | `အနက်ရောင် ပလိပ်ရောဂါ ၁၃၄၆–၁၃၅၃` | `google` literally wrote **"Death of Black people"** (`လူမည်းသေဆုံးမှု`); `claude` wrote literal `မဲသေနာ` |
| 504, 505 | `oxyrhynchus`, `p52` | `Oxyrhynchus Papyri` / `Papyrus P52` | `claude`: `...ပါပေါင်ပါရီ` | `အောက်စီရင်ချပ်စ် ပေပီရပ်စ်` / `ပေပီရပ်စ် P52` | Nonsensical phonetic **`ပါပေါင်ပါရီ`** for `Papyri`/`Papyrus` |
| 509, 510 | `southern-song_c`, `northern-song_c` | `Southern Song` / `Northern Song` | `claude`: `တောင် ဆုံး` / `မြောက် ဆုံး` | `တောင်ပိုင်း ဆုန်` / `မြောက်ပိုင်း ဆုန်` *(or `တောင်ဆုန်မင်းဆက်`/`မြောက်ဆုန်မင်းဆက်`)* | `ဆုံး` in Burmese means **"end / die"**; phonetic `ဆုန်` or `ဆုံ` avoids misreading |

---

## 3. Untranslated English/Latin, Footnotes (`*_fn`) & Proper Names

### A. Untranslated / Stale English in `text` & Untranslated Latin in `claude`
- **510 active rows in `text`** are untranslated (`456`) or stale pre-sync (`54`) English and will be populated from the audited `claude`+NWT composite in one pass.
- Inside `claude` (`col[12]`), **7 rows** leave Latin/English words untranslated where Burmese transliteration/gloss is cleaner (excluding intentional `L95 w20`, `L135 QfR 26/2, 25/11`, and `L505 P52`):
  - `L51 vulgate`: `Vulgate` → `ဗာလ်ဂိတ် (Vulgate)`
  - `L64 septuagint`: `Septuagint LXX` → `စက်ပတူအဂျင့် (LXX)`
  - `L149 Dionysius_Exiguus`: `Anno Domini` → `အန်နို ဒိုမီနီ (Anno Domini)`
  - `L153 Al-Khwarizmi`: `Al-Jabr (အဲဂျဘ်ရာ)` → `အယ်လ်-ဂျဗြ် (အက္ခရာသင်္ချာ)`
  - `L154 al-azhar`: `ကာဟိုင်းရ Al-Azhar တက္ကသိုလ်` → `ကိုင်ရိုမြို့ရှိ အယ်လ်-အဇ်ဟာ တက္ကသိုလ်` (also fixes `L73`/`L154` `ကာဟိုင်းရ` → `ကိုင်ရို`)
  - `L166 argenteus`: `Codex Argenteus` → `ကိုဒက်စ် အာဂျင်တီးယပ်စ်`
  - `L171 aleppo_codex`: `Aleppo Codex` → `အလက်ပို ကိုဒက်စ်`

### B. Footnotes Cluster (`L349–L369`) Overrides on `claude`
In `claude`, footnotes `L349–L369` suffer from book-name typos (`L351`, `L355`, `L360`), abbreviated `က` (`L363`, `L367`), stray space before ` ၊`, and inconsistent omission of `-လူများ` ("people") on `L354`, `L355`, `L361`, `L363–364`, `L366–369`:

| Line | Key | `claude` Base | Proposed Burmese (`text`) | Issue |
|---:|---|---|---|---|
| 349 | `Ham_fn` | `၁) အဲဂုတ္တုလူများ — ဆာလံ ၁၀၅:၂၃` | `၁) အဲဂုတ္တုလူများ — ဆာလံ ၁၀၅:၂၃` *(clean)* | Consistent |
| 351 | `Aram_fn` | `၃) အာရမ်လူများ — ဟောရှ ၁၂:၁၂` | `၃) အာရမ်လူများ — ဟောရှေ ၁၂:၁၂` | Typo `ဟောရှ` → NWT **`ဟောရှေ`** |
| 354 | `Casluh_fn` | `၆) ဖိလိတ္တိ — ၁ ရာဇဝင်ချုပ် ၁:၁၂` | `၆) ဖိလိတ္တိလူများ — ၁ ရာဇဝင်ချုပ် ၁:၁၂` | Missing `-လူများ` suffix |
| 355 | `Cush_fn` | `၇) ဧသီယိုးပျ [ကုရှိ] — ၂ ရာဇဝင် ၁၉:၉` | `၇) အီသီယိုးပီးယား [ကုရှ] လူများ — ၂ ဘုရင်များ ၁၉:၉` | Ambiguous `၂ ရာဇဝင်` → NWT **`၂ ဘုရင်များ`** + missing `လူများ` |
| 357 | `Moab_fn` | `၉) မောဘလူများ — တရားဟောရာ ၂၃:၃ ၊ ၄` | `၉) မောဘလူများ — တရားဟောရာ ၂၃:၃၊ ၄` | Remove space before ` ၊` |
| 359 | `Midian_fn` | `၁၁) မိဒ္ဒျံလူများ — တောလည်ရာ ၃၁:၂ ၊ ၃` | `၁၁) မိဒျန်လူများ — တောလည်ရာ ၃၁:၂၊ ၃` | Remove space before ` ၊`; align `မိဒျန်` (`L310`) |
| 360 | `Amalek_fn` | `၁၂) အာမာလက်လူများ — ၁ ရာမု ၁၅:၂` | `၁၂) အာမာလက်လူများ — ၁ ရှမွေလ ၁၅:၂` | Garbled **`၁ ရာမု`** → NWT **`၁ ရှမွေလ`** |
| 361 | `Teman_fn` | `၁၃) တေမနိ — ယောဘ ၄၂:၇` | `၁၃) တေမန်လူများ — ယောဘ ၄၂:၇` | Missing `-လူများ` |
| 363 | `Heth_fn` | `၁၅) ဟိတ္တိ — က ၁၅:၂၀` | `၁၅) ဟိတ္တိလူများ — ကမ္ဘာဦး ၁၅:၂၀` | Missing `-လူများ`; expand `က` → **`ကမ္ဘာဦး`** |
| 364 | `Jebusite_fn` | `၁၆) ယေဗုသိ — ယောရှု ၁၅:၆၃` | `၁၆) ယေဗုသိလူများ — ယောရှု ၁၅:၆၃` | Missing `-လူများ` |
| 366 | `Lud_fn` | `၁၇) လိဒိ — ၁ ရာဇဝင်ချုပ် ၁:၁၇` | `၁၇) လုဒ်လူများ — ၁ ရာဇဝင်ချုပ် ၁:၁၇` | Align `လုဒ်` with `L334`; add `-လူများ` |
| 367 | `Ishmael_fn` | `၁၈) ဣရှ်မာလိ — က ၃၇:၂၇` | `၁၈) ဣရှမေလလူများ — ကမ္ဘာဦး ၃၇:၂၇` | Align `ဣရှမေလ`; expand `က` → **`ကမ္ဘာဦး`** |
| 368 | `Amorite_fn` | `၁၉) အာမောရိ — တရားသူကြီး ၆:၁၀` | `၁၉) အာမောရိလူများ — တရားသူကြီး ၆:၁၀` | Missing `-လူများ` |
| 369 | `Hivite_fn` | `၂၀) ဟိဗိ [ဂိဗောင်] — ယောရှု ၉:၃ ၊ ၇` | `၂၀) ဟီဝိလူများ [ဂိဗောင်] — ယောရှု ၉:၃၊ ၇` | Missing `-လူများ`; remove space before ` ၊` |

### C. Biblical Proper-Name Overrides Verified Against `jw.org/my`
Verified directly against `jw.org/my` (Burmese *New World Translation* and *Watchtower* publications):
- `L190 Noah`: `နော` → **`နောဧ`**
- `L191 Shem`: `ရှေ` → **`ရှေမ`**
- `L208 Barak`: `ဗာရက် ၊ ဒေဗောရ ၊ ယာလ` → **`ဗာရက်၊ ဒေဗောရ၊ ယေလ`** (fixes `ယာလ` → `ယေလ`)
- `L216 Samson`: `ရှိမရှောင်` → **`ရှံဆုန်`**
- `L217 Samuel`: `ရှမောလ` → **`ရှမွေလ`**
- `L218 Saul`: `ရှောလ` → **`ရှောလု`**
- `L102`, `L103`, `L244 Lot`: `လုတ်` → **`လောတ`** (`လောတ၏ ဇနီး`, `လောတ၏ သမီးများ`, `လောတ`)
- `L246 Bethuel`: `ဗာသောလ` → **`ဗေသွေလ`**
- `L247 Rebekah`: `ရေဗကာ` → **`ရေဗက္က`**
- `L250 Rachel`: `ရာချေ` → **`ရာခေလ`**
- `L252 Zilpah`: `ဇိလပါ` → **`ဇိလပ`**
- `L262 Ishmael`: `ဣရှ်မာလ` → **`ဣရှမေလ`**
- `L263 Manasseh2`: `(မနာသေ` → **`(မနာရှေ`** (matching `L412`)
- `L85 persia`: `ဧသာ` → **`ဧသတာ`** (matching `L225`)
- `L400–402`, `L415` (`Jehoahaz`, `Jehoash`): `ယေဟောဝ်ဟာဇ်` / `ယေဟောဝ်ရှ်` → **`ယောခတ်`** (or `ယေဟောအာဇ်`) / **`ယောရှ`**
- `L405 Elisha`: `ဧလိရှာ` → **`ဧလိရှဲ`**
- `L410 Ahaz`: `အာဟာဇ်` → **`အာခတ်`**
- `L414 Josiah`: `ယောရှ` → **`ယောရှိ`**
- `L416–417` (`Jehoiakim`, `Jehoiachin`): `ယေဟောဝ်ကင်` / `ယေဟောဝ်ကင် ဒုတိယ` → **`ယောယကိမ်`** / **`ယောယခိန်`**
- `L420 Shallum`: `ရှလ္လုံ` *(verified `jw.org/my`: `ရှလ္လုံ` / `ရှလုံ`)*
- `L424–425` (`Hoshea`, `Hosea`): `ဟောရှ` / `ဟောဆိ` → **`ဟောရှေ`** (identical NWT Burmese spelling for both king and prophet)
- `L431 Habakkuk`: `ဟဗကု` → **`ဟဗက္ကုတ်`**
- `L441 Medopersia_c`: `မေဒိုပါရသျှ` → **`မီဒို-ပါးရှား`**

*(Uncertain / sparse-hit proper names to confirm in MY-4: `L236 Zerubbabel` [`claude` `ဇေရုဗ္ဗာဗဲ` vs. `ဇေရုဗ္ဗဗေလ`], `L194 Eber` [`ဟေဗာ` vs. `ဧဗာ`], `L195 Peleg` [`ဖာလက်` vs. `ပေလက်`], `L183 Enosh` [`ဧနောရှ်` vs. `ဧနုတ်`], `L207 Shamgar` [`ရှမဂါ` vs. `ရှံဂါ`].)*

---

## 4. Era Markers, `c.`, Verse Markers & JW Burmese NWT Consistency

### A. Numeral Script (`၀–၉` vs. `0–9`)
- `claude` (`col[12]`) and `gemini` (`col[11]`) consistently use native Burmese digits **`၀–၉`** across dated, numbered, and scripture rows (keeping `L2 version = '6.12'` and technical ASCII IDs `L135 QfR 26/2, 25/11` and `L505 P52` in ASCII `0–9`), matching `jw.org/my`.
- Note that the **26 `checked=True` date-range rows (`L471–L496`)** in `text` currently hold ASCII `0–9` (`'804 – 1431'`, etc.) and `google` (`col[9]`) mixes `0–9` and `၀–၉`. See **Question MY-1** on whether to keep `L471–L496` ASCII or convert them to `၀–၉` as well.

### B. Era Markers (`ဘီစီအီး` / `စီအီး` vs. `B.C.E.` / `C.E.`)
- On `jw.org/my`, official JW Burmese publications explicitly define and use **`ဘီစီအီး`** (*Before the Common Era*) and **`စီအီး`** (*Common Era*) placed before the year (e.g., `ဘီစီအီး ၆၀၇`, `စီအီး ၃၃`; older articles also occasionally use `ဘီစီ`/`အေဒီ`).
- **`claude`** currently leaves English **`B.C.E.` / `C.E.`** across **82 rows**, and erroneously adds `C.E.` on **5 rows** where `english` has no era marker (`L90` `1914`, `L95` `2017`, `L126` `618-690, 705-907`, `L127` `690-705 Wu Zhou`, `L177` `581-618 Sui dynasty`). Recommend localizing all valid era markers to **`ဘီစီအီး` / `စီအီး`** (and updating `L5–L6` legends to `ဘီစီအီး (ခရစ်နှစ်မတိုင်မီ)` / `စီအီး (ခရစ်နှစ်)`, or `ဘုံခရစ်နှစ်မတိုင်မီ (ဘီစီအီး)` / `ဘုံခရစ်နှစ် (စီအီး)`), while stripping the 5 spurious `C.E.` additions (see **Question MY-2**).

### C. Circa (`c.`) & Verse (`(v5)`) Standardization
- **Circa `c.` (30 rows in `claude`):** `claude` leaves raw English **`c.`** on `L35–41`, `L51`, `L75–78`, `L106`, `L108–112`, `L114–116`, `L120–121`, `L130`, `L148`, `L159`, `L166`, `L171`, `L173` (plus spurious `L527`). Standard Burmese (and `jw.org/my`) uses **`ခန့်`** after the year/range (e.g., `ဘီစီအီး ၄၈၄ ခန့် – ၄၂၅ ခန့်`).
- **Verse markers (`L86`, `L88`, `L92`):** `claude` uses `(း၅)`, `(း၁၀)`, `(း၁၈၊ ၁၉)`, `(း၃၀ ခ)`, `(း၃၁ က)`; `gemini` uses `(အခန်းငယ် ၅)`. See **Question MY-3** on preferring compact **`(ငယ် ၅)`** / **`(း၅)`** vs. **`(အခန်းငယ် ၅)`**.

### D. JW Burmese NWT Terminology & Book Names
Verified on `jw.org/my`:
- **Bible / NWT title:** `claude` uses English phonetic `ဘိုင်ဘယ်လ်` across **11 rows** (`L51–56`, `L66–69`, `L166`, `L534`) → standardize to **`သမ္မာကျမ်းစာ`** (and `L66` `ကျမ်းစာကျောင်းသားများ`; `L68–69` **`“သန့်ရှင်းသောကျမ်းစာစောင်များ ကမ္ဘာသစ်ဘာသာပြန်ကျမ်း”`**).
- **Book names in `claude`:** `မာတဲ` (`L96`, `L137`, `L138`, `L179`) → **`မဿဲ`**; `၁ ကောရိန္တု` (`L138`) → **`၁ ကောရိန္သု`**; `၁ သက်သာ` (`L135`, `L138`) → **`၁ သက်သာလောနိတ်`**; `၂ ပေတ` (`L139`) → **`၂ ပေတရု`**; `တိမောသေ ဒုတိယစာ` (`L41`) → **`၂ တိမောသေ`**; `ထွက်မြောက်` (`L80`, `L157`) → **`ထွက်မြောက်ရာ`**; `က` (`L162`, `L363`, `L367`) → **`ကမ္ဘာဦး`**.
- **Theological terms:** `L96` `ခေတ်ဟောင်းများကုန်ဆုံးချိန်` → **`အစီအစဉ်စနစ်၏ နိဂုံး`** (`jw.org/my` Matt 24:3); `L135` `"ငြိမ်သက်ခြင်းနှင့် လုံခြုံစိတ်ချမှု!"` → **`“ငြိမ်ဝပ်ခြင်းနှင့် လုံခြုံခြင်း”`**; `L179` `ကြီးစွာသော ဆင်းရဲဒုက္ခ` → **`ကြီးစွာသောဒုက္ခ`** (`google`/`jw.org/my`).

---

## 5. Grammar, Myanmar Orthography (`ါ` vs `ာ`), & Typography Cleanup

| Group / Lines | Current `claude` Issue | Proposed Fix | Rule / Explanation |
|---|---|---|---|
| **11 rows** (`L35`, `L37–41` `ပောလု`; `L84`, `L450` `အလက်ဇန္ဒာ`; `L291` `ဂာတံ`; `L321` `ဂိရဂ္ဂာရှိ`; `L342` `ဟာဒောရမ်`) | Uses round AA **`ာ` (`U+102C`)** instead of tall AA **`ါ` (`U+102B`)** | **`ပေါလု`**, **`အလက်ဇန္ဒါ`**, **`ဂါတံ`**, **`ဂိရဂ္ဂါရှိ`**, **`ဟာဒေါရမ်`** | Myanmar orthography rule: consonants `ခ၊ ဂ၊ င၊ ဒ၊ ပ၊ ဝ` require tall AA `ါ` (`U+102B`), never `ာ` (`U+102C`) |
| **53 rows** (`L25`, `L35–37`, `L41`, `L45`, `L49`, `L53`, `L66`, `L68`, `L79`, `L85–86`, `L88`, `L90`, `L92`, `L94`, `L96`, `L106`, `L126`, `L135`, `L138–141`, `L148–149`, `L157`, `L159`, `L162`, `L173`, `L179–180`, `L208`, `L270–272`, `L291`, `L299–300`, `L344`, `L346`, `L357`, `L359`, `L369`, `L435–439`, `L454`, `L500`) | Space before Myanmar comma **` ၊`** | Remove leading space → **`၊ `** | Standard Myanmar punctuation (`jw.org/my` & `gemini`) never puts a space before `၊` or `။` |
| `L72` `codex_vaticanus` | `ကိုဒက်ဗာတီကန်နပ် စ် ရေးသား` | `ကိုဒက်စ် ဗာတီကာနပ်စ် ရေးသား` | Stray space inside `နပ် စ်` |
| `L58`, `L65`, `L68–69`, `L74`, `L135` | Straight ASCII quotes `"..."` | Curly quotes **`“...”`** | Match typographic quotes in `english` & `jw.org/my` |
| `L135` `peace_security` | `QfR 26/2 ၊ 25/11` | `QfR 26/2, 25/11` | Restore ASCII comma `,` inside technical citation |
| `L142` `world_population` | `ကမ္ဘာ့လူဦးရေ ဘီလီယံဖြင့် နောက်ဆုံးနှစ် ၂၀၀၀ တွင်` | `လွန်ခဲ့သော နှစ် ၂,၀၀၀ အတွင်း ကမ္ဘာ့လူဦးရေ (ဘီလီယံဖြင့်)` | Natural Burmese word order |
| `L159`, `L516–517` (`Zhou`) | `ဇောင်` (`L159`), `ဇော` (`L516–517`) | **`ကျိုး`** (`အနောက် ကျိုး`, `အရှေ့ ကျိုး`) | Standard Burmese transcription of Zhou (`gemini`), avoiding mismatch between `L159` and `L516–517` |
| `L180` `timeline_created` | `လူသားသမိုင်း ၁၂၅,၀၀၀ နှစ်တွင်` | `ဤအချိန်ဇယားကို လူသားသမိုင်းနှင့် လွန်ခဲ့သော နှစ်ပေါင်း ၁၂၅,၀၀၀ အတွင်း အပူဆုံးနှစ်ဖြစ်သည့် ၂၀၂၃ ခုနှစ်တွင် ဖန်တီးခဲ့` | `claude` dropped `and the last` (`နှင့် လွန်ခဲ့သော`) |

---

## 6. Questions Before Applying Changes

- **MY-1 (Numeral Script — `၀–၉` vs. `0–9`):** Standardize all translated active rows on Burmese digits **`၀–၉`** (matching `claude`, `gemini`, and `jw.org/my`, while keeping `L2 version = '6.12'`, `L135 QfR 26/2, 25/11`, and `L505 P52` in ASCII), and should the **26 `checked=True` numeric date ranges (`L471–L496`)** remain ASCII `0–9` or also convert to Burmese `၀–၉`?
- **MY-2 (Era Markers — `ဘီစီအီး` / `စီအီး` vs. `B.C.E.` / `C.E.`):** Standardize all ~77 valid era rows (plus `L5–L6` legends) to official JW Burmese **`ဘီစီအီး` / `စီအီး`** (verified on `jw.org/my`, e.g. `ဘီစီအီး ၆၀၇`, `စီအီး ၃၃`, removing the 5 spurious `C.E.` markers added by `claude` on `L90`, `L95`, `L126–127`, `L177`), or keep Latin `B.C.E.` / `C.E.`?
- **MY-3 (Circa & Verse Markers — `ခန့်` and `(ငယ် ၅)` vs. `(း၅)` / `(အခန်းငယ် ၅)`):** Replace raw English `c.` across 29 rows with standard Burmese **`ခန့်`** (e.g., `ဘီစီအီး ၄၈၄ ခန့်`), and on `L86`, `L88`, `L92` standardize verse markers `(v5)` / `(v30b)` to compact **`(ငယ် ၅)` / `(ငယ် ၃၀ခ)`** or **`(း၅)` / `(း၃၀ခ)`** (versus verbose `(အခန်းငယ် ၅)`)?
- **MY-4 (Populate `text` from `claude` + Full Overrides & Uncertain NWT Spellings):** Approve populating all **510** untranslated/stale rows in `text` from the audited `claude` base with all Section 1–5 overrides applied (preserving `L19`/`L50` SOV layout, 3/3 cuneiform, `L208` `ဗာရက်၊ ဒေဗောရ၊ ယေလ`, `L95` `(w20 မေ)`, and fixing the 11 tall-AA `ါ` errors and 53 ` ၊` spaces), and confirm whether minor unverified proper names (`L236 Zerubbabel`: `ဇေရုဗ္ဗာဗဲ` vs. `ဇေရုဗ္ဗဗေလ`; `L194 Eber`: `ဟေဗာ` vs. `ဧဗာ`; `L195 Peleg`: `ဖာလက်` vs. `ပေလက်`; `L183 Enosh`: `ဧနောရှ်` vs. `ဧနုတ်`) should use the `claude` forms or NWT-updated spellings?
