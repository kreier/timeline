# 2026 Dictionary Translation Review (`db/review_2026/`)

This folder tracks the 2026 quality audit of translation dictionaries (`db/dictionary_<lang>.csv`) and the English source (`db/dictionary_en.csv` + `db/dictionary_reference.csv`) on branch `6.12`, plus reusable review instructions distilled from Batch 1 so future batches can follow the same methodology.

> **Completion Status:** **56 / 56** language dictionaries (**Batches 1–4** + English reference source) have now been audited, applied, structurally/Unicode-verified, and PDF-rendered cleanly on branch `6.12`.

---

## 1. Review Status (Batch 1 — 8 Languages + Reference Source)

Every dictionary on `6.12` has **572 data rows** (**539 active**, 33 `deprecated`). Only column 1 (`text`) of active rows is edited in language dictionaries (plus `english` in `dictionary_en.csv` and `dictionary_reference.csv`); keys, `deprecated` rows, and all other columns remain untouched.

| Language | File | `checked=True` (before audit) | Status | Rows Changed / Flagged | Commit | Review Log |
|---|---|---:|---|---:|---|---|
| **English** (`en` + `reference`) | [dictionary_en.csv](../dictionary_en.csv) / [dictionary_reference.csv](../dictionary_reference.csv) | 536 / 539 | **Applied & Pushed** | 57 updated (54 ref) | `a9af930` | [dictionary_en_review.md](./dictionary_en_review.md) |
| **Lao** (`lo`) | [dictionary_lo.csv](../dictionary_lo.csv) | 26 / 539 | **Applied & Pushed** | 288 updated | `fedb777` | [dictionary_lo_review.md](./dictionary_lo_review.md) |
| **Vietnamese** (`vi`) | [dictionary_vi.csv](../dictionary_vi.csv) | 499 / 539 | **Applied & Pushed** | 80 updated | `7260f45` | [dictionary_vi_review.md](./dictionary_vi_review.md) |
| **German** (`de`) | [dictionary_de.csv](../dictionary_de.csv) | 538 / 539 | **Applied & Pushed** | 49 updated | `043bca1` | [dictionary_de_review.md](./dictionary_de_review.md) |
| **Russian** (`ru`) | [dictionary_ru.csv](../dictionary_ru.csv) | 271 / 539 | **Applied & Pushed** | 110 updated | `6c70072` | [dictionary_ru_review.md](./dictionary_ru_review.md) |
| **Korean** (`ko`) | [dictionary_ko.csv](../dictionary_ko.csv) | 120 / 539 | **Applied & Pushed** | 128 updated | `855bce9` | [dictionary_ko_review.md](./dictionary_ko_review.md) |
| **Chinese** (`zh`) | [dictionary_zh.csv](../dictionary_zh.csv) | 61 / 539 | **Applied & Pushed** | 161 updated | `b222c28` | [dictionary_zh_review.md](./dictionary_zh_review.md) |
| **French** (`fr`) | [dictionary_fr.csv](../dictionary_fr.csv) | 149 / 539 | **Applied & Pushed** | 90 updated | `ee3376e` | [dictionary_fr_review.md](./dictionary_fr_review.md) |

### Cross-Repo Follow-up (`6.12`)
- **Reference `english` sync:** Synced all 54 updated `english` cells from [dictionary_reference.csv](../dictionary_reference.csv) across all 55 non-English dictionaries (2,970 cells updated, preserving existing `text` and `checked` values).
- **Misspelled key renames (11 keys across 57 dictionaries, 8 data CSVs, `python/6000.py`, and `python/reportlab_6000.py`):** `Jeoahaz` → `Jehoahaz2` (preserving `Jehoahaz` for Judah at `kings.csv` L21), `JeoahazJehoash` → `JehoahazJehoash`, `Schallum` → `Shallum`, `Habakuk` → `Habakkuk`, `Schammah` → `Shammah`, `suryavaman2` → `suryavarman2`, `annointed` → `anointed`, `millenium` → `millennium`, and `infliction` / `infliction1` / `infliction2` → `affliction` / `affliction1` / `affliction2` (`e1542cd`).

## Batch 2 Review Status (15 Languages)

| Language | File | `checked=True` (before audit) | Status | Rows Changed | Commit | Review Log |
|---|---|---:|---|---:|---|---|
| **Greek** (`el`) | [dictionary_el.csv](../dictionary_el.csv) | 77 / 539 | **Applied & Pushed** | 222 updated | `b9ea238` | [dictionary_el_review.md](./dictionary_el_review.md) |
| **Finnish** (`fi`) | [dictionary_fi.csv](../dictionary_fi.csv) | 212 / 539 | **Applied & Pushed** | 136 updated | `8d72a95` | [dictionary_fi_review.md](./dictionary_fi_review.md) |
| **Armenian** (`hy`) | [dictionary_hy.csv](../dictionary_hy.csv) | 143 / 539 | **Applied & Pushed** | 268 updated | `68fcb55` | [dictionary_hy_review.md](./dictionary_hy_review.md) |
| **Italian** (`it`) | [dictionary_it.csv](../dictionary_it.csv) | 200 / 539 | **Applied & Pushed** | 233 updated | `b5e1f5b` | [dictionary_it_review.md](./dictionary_it_review.md) |
| **Dutch** (`nl`) | [dictionary_nl.csv](../dictionary_nl.csv) | 137 / 539 | **Applied & Pushed** | 147 updated | `8e1480e` | [dictionary_nl_review.md](./dictionary_nl_review.md) |
| **Norwegian** (`no`) | [dictionary_no.csv](../dictionary_no.csv) | 33 / 539 | **Applied & Pushed** | 238 updated | `73c48b7` | [dictionary_no_review.md](./dictionary_no_review.md) |
| **Japanese** (`ja`) | [dictionary_ja.csv](../dictionary_ja.csv) | 27 / 539 | **Applied & Pushed** | 165 updated | `1c90b64` | [dictionary_ja_review.md](./dictionary_ja_review.md) |
| **Sinhala** (`si`) | [dictionary_si.csv](../dictionary_si.csv) | 29 / 539 | **Applied & Pushed** | 197 updated | `55dbb9c` | [dictionary_si_review.md](./dictionary_si_review.md) |
| **Igbo** (`ig`) | [dictionary_ig.csv](../dictionary_ig.csv) | 78 / 539 | **Applied & Pushed** | 312 updated | `52db746` | [dictionary_ig_review.md](./dictionary_ig_review.md) |
| **Khmer** (`km`) | [dictionary_km.csv](../dictionary_km.csv) | 28 / 539 | **Applied & Pushed** | 265 updated | `35a3e29` | [dictionary_km_review.md](./dictionary_km_review.md) |
| **Khmer (Arabic numerals)** (`kman`) | [dictionary_kman.csv](../dictionary_kman.csv) | 29 / 539 | **Applied & Pushed** | 299 updated | `72fe436` | [dictionary_kman_review.md](./dictionary_kman_review.md) |
| **Cebuano** (`ceb`) | [dictionary_ceb.csv](../dictionary_ceb.csv) | 26 / 539 | **Applied & Pushed** | 219 updated | `65d4ee3` | [dictionary_ceb_review.md](./dictionary_ceb_review.md) |
| **Iloko** (`ilo`) | [dictionary_ilo.csv](../dictionary_ilo.csv) | 168 / 539 | **Applied & Pushed** | 185 updated | `1b00a9d` | [dictionary_ilo_review.md](./dictionary_ilo_review.md) |
| **Tagalog** (`tl`) | [dictionary_tl.csv](../dictionary_tl.csv) | 33 / 539 | **Applied & Pushed** | 152 updated | `d37eeb3` | [dictionary_tl_review.md](./dictionary_tl_review.md) |
| **Kankana-ey** (`kne`) | [dictionary_kne.csv](../dictionary_kne.csv) | 128 / 539 | **Applied & Pushed** | 241 updated | `edb8daa` | [dictionary_kne_review.md](./dictionary_kne_review.md) |

- **Igbo (`ig`) era verification:** Standardized all active era markers to **`T.O.N.K.` / `O.N.K.`** after verifying the official JW Igbo NWT Appendix B Daniel 2 chart (`jw.org/ig`).
- **Blank-row & variant completions:** Populated all **109** blank active rows in `kman` from corrected `km` text using Arabic numerals (`0–9`, stripping edge/punctuation `\u200b` while keeping internal Khmer word-segmentation `\u200b`), and populated all **89** blank active rows in `kne` plus fixed `years_age` (L18 `ay tawen`).

## Batch 3 Review Status (17 Languages — European, Middle East/RTL, African)

| Language | File | `checked=True` (before audit) | Status | Rows Changed | Commit | Review Log |
|---|---|---:|---|---:|---|---|
| **Spanish** (`es`) | [dictionary_es.csv](../dictionary_es.csv) | 528 / 539 | **Applied & Pushed** | 94 updated | `d750e72` | [dictionary_es_review.md](./dictionary_es_review.md) |
| **Portuguese** (`pt`) | [dictionary_pt.csv](../dictionary_pt.csv) | 270 / 539 | **Applied & Pushed** | 198 updated | `e6fbbe5` | [dictionary_pt_review.md](./dictionary_pt_review.md) |
| **Estonian** (`et`) | [dictionary_et.csv](../dictionary_et.csv) | 190 / 539 | **Applied & Pushed** | 250 updated | `c433f57` | [dictionary_et_review.md](./dictionary_et_review.md) |
| **Hungarian** (`hu`) | [dictionary_hu.csv](../dictionary_hu.csv) | 57 / 539 | **Applied & Pushed** | 290 updated | `586773a` | [dictionary_hu_review.md](./dictionary_hu_review.md) |
| **Ukrainian** (`uk`) | [dictionary_uk.csv](../dictionary_uk.csv) | 38 / 539 | **Applied & Pushed** | 229 updated | `c17ea7e` | [dictionary_uk_review.md](./dictionary_uk_review.md) |
| **Bulgarian** (`bg`) | [dictionary_bg.csv](../dictionary_bg.csv) | 26 / 539 | **Applied & Pushed** | 159 updated (+ `daniel2_shift`) | `2e27f4f` | [dictionary_bg_review.md](./dictionary_bg_review.md) |
| **Polish** (`pl`) | [dictionary_pl.csv](../dictionary_pl.csv) | 26 / 539 | **Applied & Pushed** | 205 updated (+ `daniel2_shift`) | `9e13a40` | [dictionary_pl_review.md](./dictionary_pl_review.md) |
| **Belarusian** (`be`) | [dictionary_be.csv](../dictionary_be.csv) | 26 / 539 | **Applied & Pushed** | 507 updated | `6064419` | [dictionary_be_review.md](./dictionary_be_review.md) |
| **Swedish** (`sv`) | [dictionary_sv.csv](../dictionary_sv.csv) | 26 / 539 | **Applied & Pushed** | 418 updated | `0686440` | [dictionary_sv_review.md](./dictionary_sv_review.md) |
| **Kikongo** (`kg`) | [dictionary_kg.csv](../dictionary_kg.csv) | 75 / 539 | **Applied & Pushed** | 460 updated | `66e0f98` | [dictionary_kg_review.md](./dictionary_kg_review.md) |
| **Swahili** (`sw`) | [dictionary_sw.csv](../dictionary_sw.csv) | 27 / 539 | **Applied & Pushed** | 356 updated | `acc2c13` | [dictionary_sw_review.md](./dictionary_sw_review.md) |
| **Hausa** (`ha`) | [dictionary_ha.csv](../dictionary_ha.csv) | 26 / 539 | **Applied & Pushed** | 377 updated | `e77290b` | [dictionary_ha_review.md](./dictionary_ha_review.md) |
| **Arabic** (`ar`) | [dictionary_ar.csv](../dictionary_ar.csv) | 93 / 539 | **Applied & Pushed** | 318 updated | `617a272` | [dictionary_ar_review.md](./dictionary_ar_review.md) |
| **Urdu** (`ur`) | [dictionary_ur.csv](../dictionary_ur.csv) | 29 / 539 | **Applied & Pushed** | 329 updated | `952b083` | [dictionary_ur_review.md](./dictionary_ur_review.md) |
| **Persian** (`fa`) | [dictionary_fa.csv](../dictionary_fa.csv) | 28 / 539 | **Applied & Pushed** | 373 updated | `6e9ae52` | [dictionary_fa_review.md](./dictionary_fa_review.md) |
| **Hebrew** (`he`) | [dictionary_he.csv](../dictionary_he.csv) | 26 / 539 | **Applied & Pushed** | 241 updated | `b8b1492` | [dictionary_he_review.md](./dictionary_he_review.md) |
| **Turkish** (`tr`) | [dictionary_tr.csv](../dictionary_tr.csv) | 26 / 539 | **Applied & Pushed** | 432 updated | `1cfe0fc` | [dictionary_tr_review.md](./dictionary_tr_review.md) |

- **Base populations (`be`, `sv`, `ha`, `tr`):** Populated untranslated English `text` rows from audited `claude` (`be`, `ha`, `tr`) and `gemini` (`sv`) bases with JW NWT overrides, preserving intentional SOV/layout rows (`L19`/`L50`).
- **Kikongo (`kg`):** Replaced 247 Swahili-copied rows and populated all 89 blank active rows from verified `jw.org/kg` Kikongo.
- **RTL & typography:** Converted active numeric digits to native Eastern Arabic-Indic (`٠–٩`) in `ar` and native Persian (`۰–۹`) in `fa` (keeping `L2 version = '6.12'` and `L505 P52` ASCII), preserved valid Hebrew nikud in `he` and intentional ZWNJ (`\u200c`) in `ur`/`fa`, applied Hungarian phonetic Chinese dynasties in `hu`, restored cuneiform signs in `pl` (0/3 → 3/3) and `hu` (2/3 → 3/3), and fixed pre-existing blank `daniel2_shift` (`' '` → `'0'`) in `bg` and `pl` so all 34 Batch 3 PDFs render cleanly.

## Batch 4 Review Status (16 Languages — South Asian, East/SE Asian & Pacific)

| Language | File | `checked=True` (before audit) | Status | Rows Changed | Commit | Review Log |
|---|---|---:|---|---:|---|---|
| **Bengali** (`bn`) | [dictionary_bn.csv](../dictionary_bn.csv) | 26 / 539 | **Applied & Pushed** | 216 updated | `0394e91` | [dictionary_bn_review.md](./dictionary_bn_review.md) |
| **Hindi** (`hi`) | [dictionary_hi.csv](../dictionary_hi.csv) | 26 / 539 | **Applied & Pushed** | 188 updated | `141dfbf` | [dictionary_hi_review.md](./dictionary_hi_review.md) |
| **Punjabi** (`pa`) | [dictionary_pa.csv](../dictionary_pa.csv) | 27 / 539 | **Applied & Pushed** | 325 updated | `aee062a` | [dictionary_pa_review.md](./dictionary_pa_review.md) |
| **Kannada** (`kn`) | [dictionary_kn.csv](../dictionary_kn.csv) | 26 / 539 | **Applied & Pushed** | 509 updated | `4043a11` | [dictionary_kn_review.md](./dictionary_kn_review.md) |
| **Malayalam** (`ml`) | [dictionary_ml.csv](../dictionary_ml.csv) | 26 / 539 | **Applied & Pushed** | 509 updated | `f7d87ec` | [dictionary_ml_review.md](./dictionary_ml_review.md) |
| **Marathi** (`mr`) | [dictionary_mr.csv](../dictionary_mr.csv) | 26 / 539 | **Applied & Pushed** | 536 updated | `342f61b` | [dictionary_mr_review.md](./dictionary_mr_review.md) |
| **Tamil** (`ta`) | [dictionary_ta.csv](../dictionary_ta.csv) | 26 / 539 | **Applied & Pushed** | 509 updated | `ebe411f` | [dictionary_ta_review.md](./dictionary_ta_review.md) |
| **Telugu** (`te`) | [dictionary_te.csv](../dictionary_te.csv) | 26 / 539 | **Applied & Pushed** | 509 updated | `804f7c3` | [dictionary_te_review.md](./dictionary_te_review.md) |
| **Mongolian** (`mn`) | [dictionary_mn.csv](../dictionary_mn.csv) | 33 / 539 | **Applied & Pushed** | 180 updated | `1400dba` | [dictionary_mn_review.md](./dictionary_mn_review.md) |
| **Cantonese** (`yue`) | [dictionary_yue.csv](../dictionary_yue.csv) | 28 / 539 | **Applied & Pushed** | 350 updated | `568300d` | [dictionary_yue_review.md](./dictionary_yue_review.md) |
| **Indonesian** (`id`) | [dictionary_id.csv](../dictionary_id.csv) | 38 / 539 | **Applied & Pushed** | 190 updated | `c2cd121` | [dictionary_id_review.md](./dictionary_id_review.md) |
| **Malay** (`ms`) | [dictionary_ms.csv](../dictionary_ms.csv) | 192 / 539 | **Applied & Pushed** | 230 updated | `c281ff0` | [dictionary_ms_review.md](./dictionary_ms_review.md) |
| **Thai** (`th`) | [dictionary_th.csv](../dictionary_th.csv) | 56 / 539 | **Applied & Pushed** | 219 updated | `bed459c` | [dictionary_th_review.md](./dictionary_th_review.md) |
| **Javanese** (`jv`) | [dictionary_jv.csv](../dictionary_jv.csv) | 26 / 539 | **Applied & Pushed** | 432 updated | `7bef95c` | [dictionary_jv_review.md](./dictionary_jv_review.md) |
| **Myanmar (Burmese)** (`my`) | [dictionary_my.csv](../dictionary_my.csv) | 26 / 539 | **Applied & Pushed** | 536 updated | `c9bd1f7` | [dictionary_my_review.md](./dictionary_my_review.md) |
| **Fijian** (`fj`) | [dictionary_fj.csv](../dictionary_fj.csv) | 26 / 539 | **Applied & Pushed** | 341 updated | `d56dee8` | [dictionary_fj_review.md](./dictionary_fj_review.md) |

- **Base populations & completions:** Populated untranslated/stale `text` rows from audited `claude` (`kn`, `ml`, `mr`, `te`, `my`; plus 269 broken rows in `pa`) and `gemini` (`ta`, `jv`) with JW NWT overrides, populated all **147** blank active rows in `fj`, restored **3/3** Sumerian cuneiform parity in `fj` (0/3 → 3/3) and `yue` (1/3 → 3/3), and restored `Barak` with Deborah & Jael across all 16 languages while preserving intentional SOV (`bn`/`hi`/`pa`/`kn`/`ml`/`mr`/`ta`/`te`/`mn`/`yue`/`my`) and VSO (`fj`) `L19`/`L50` layouts.
- **Script numerals, eras & Unicode hygiene:** Standardized active numeric digits to native Bengali (`০–৯`) in `bn`, Devanagari (`०–९`) in `mr`, and Burmese (`၀–၉`) in `my` (keeping `L2 version = '6.12'` and `L505 P52` ASCII) and ASCII `0–9` in the remaining 13 languages; standardized JW NWT eras (including `सा.यु.पू.`/`सा.यु.` in `hi`, periodless `SM`/`M` in `id`/`ms`/`jv`, `ก่อน ค.ศ.`/`ค.ศ.` in `th`, `B.G.V.`/`G.V.` in `fj`); preserved Cantonese particles + 2019 JW Traditional Chinese NWT names in `yue`; and stripped harmful `\u200b` ZWSP (`pa`, `th`) while preserving script-essential chillu/conjunct ZWJ (`\u200d` in `ml`, `hi`, `my`). All 32 Batch 4 PDFs render cleanly via `6000.py`.

---

## 2. Common Cross-Language Failure Patterns

Across all 7 languages — even heavily checked ones like German and Vietnamese — the same high-risk rows and machine-translation failure modes recur repeatedly:

### A. English Homonym & Literal-Word Traps
Machine translation consistently misreads short biblical/historical proper nouns and idioms as common English words:

| Key / English Source | Recurring Mistranslation | Seen In |
|---|---|---|
| `Ham` (L315) | Pork / bacon (`햄`, `火腿`) | `ko`, `zh` |
| `Lot` (L245) | "Many / a lot" (`ຫຼາຍ`, `很多`) | `lo`, `zh` |
| `Job` (L227) | "Work / employment" (`ວຽກ`) | `lo` |
| `Dan` (L266), `Medan` (L309), `Levi` (L255), `Basemath` (L278), `Mahalath` (L277) | Units (`担`), "media" (`媒体`), "male name" (`남자 이름`), split `Base`+`math` (`기초·수학`), "great king" (`ມະຫາລາດ`) | `lo`, `ko`, `zh` |
| `southern-song_c` / `northern-song_c` (L509–510) | "Song" → music (`ເພງ`) | `lo` |
| `vandals` / `vandals_c` (L172, L539) | Modern "vandals / destroyers" (`파괴자`, `破坏者`) instead of the Germanic tribe | `ko`, `zh` |
| `lombard_c` (L540) | "Pawnshop" (`Ломбардское` instead of `Лангобардское`) | `ru` |
| `oxyrhynchus` (L504) | Botanical genus (`尖嘴草属`) instead of the Egyptian town Oxyrhynchus | `zh` |
| `lachish_letters` (L114) | "Alphabet characters" (`ຕົວອັກສອນ`, `Chữ`, `буквы`, `字母`) instead of correspondence/letters | `lo`, `vi`, `ru`, `zh` |
| `lachish_reliefs` (L115) | "Disaster relief" instead of bas-relief carvings | `lo` |
| `timespan_judges2` (`Time of the judges`, L22) | "Hour of the judges" (`L'heure`) or "competition judges' time" (`评委时间`) | `fr`, `zh` |
| `infliction` / `infliction1` (L83, L101) | "Punishment" (`наказание`), "causing" (`причинения`), or Anglicism (`infliction`) | `ru`, `fr`, `zh` |
| `columbus` (`pre-columbian`, L60) | "Before Colombia" (the country) | `lo`, `vi` |
| `epic_gilgamesh` (`Sîn-lēqi-unninni`, L118) | Akkadian deity `Sîn` translated as "Son" (`Сын`) | `ru` |
| `maya_calendar` (`Maya`, L158) | Girl's name (`Майи`) instead of Mesoamerican Maya | `ru` |

### B. Voice, Case & Preposition Inversions
Compact headline-style English ("Jesus baptized autumn 29 C.E.", "3.5 years of Jesus service, executed...") lacks auxiliary verbs and causes systematic inversions:
- **`69weeks` (L15 — `Jesus baptized`)**: Translated in active voice ("Jesus baptized [autumn/someone]") in `ru`, `fr`.
- **`cornelius` (L59 — `Cornelius baptized`)**: Translated active ("Cornelius baptized [others]") in `zh` or reflexive ("baptized himself") in `fr`.
- **`jesus_service` (L25 — `3.5 years of Jesus service, executed`)**: `Jesus service` → "serving Jesus" (`lo`, `vi`, `ru`, `zh`, `fr`); `executed` → "carried out/implemented" (`vi`, `fr`).
- **`gog_of_magog` (L136 — `Attack of Gog of Magog`)**: Inverted to "Gog attacking Magog" (`ru`).
- **`daniel2_8` (`Rules over Israel`, L452)**: `Rules` read as noun "regulations" (`lo`).
- **`Angloamerica2` (L132)**: `Anglo-American` read as a person/nationality (`L'Anglo-Américain`, `англо-американцы`) instead of the world power.

### C. Broken Abbreviations (`c.`, `(v5)`, `(w20 May)`) & Era Markers
- **Circa `c.`**: Mistranslated as `ຄ.`/`ຄ.ສ.` (CE in `lo`), `ㄷ.`/`다.`/`기음.` (`ko`), `в.` ("century" in `ru`), `ch.` ("chapitre" in `fr`), `vers.` (bogus period in `fr`), or left as raw `c.`/`C.`/`c。` (`de`, `ru`, `zh`, `fr`).
- **Verse `(v5)`, `(v11, 12)`, `(v28)`, `(v30b)`** (L86, L88, L92): Mistranslated as `(т. 5)` ("volume" in `ru`), left untranslated as English `(v5)` (`de`, `ko`, `zh`, `fr`), or inconsistent with local convention (`V.` in `de`, `ст.` in `ru`, `v.` in `fr`, `câu` in `vi`, `节` in `zh`, `절` in `ko`).
- **Watchtower citation `(w20 May)`** (L95): Misread as calendar date "May 20th" (`5월 20일` in `ko`, `5 月 20 日` in `zh`)!
- **Era markers**: Dropped `B.C.E.`/`C.E.` on L46, L47, L112, L113, L123, L148; flipped BCE→CE (`63 ປີ ຄ.ສ.` in `lo`, `207 – 9 н.э.` in `ru`, `1943年 - 公元前1513年` in `zh`); mixed secular `BC`/`AD`/`av. J.-C.`/`après JC` vs. JW `B.C.E.`/`C.E.` equivalents; wrong local calendar (`ຈ.ສ.` Chula Sakarat in `lo`).

### D. Dropped Content, Copy-Paste Errors & Duplications
Always verify numbers, proper-name counts, and parallel English meaning — even in `checked=True` rows:
- **`Barak` (L208)**: Dropped `Deborah, Jael` in **4 of 7** languages (`ru`, `ko`, `zh`, `fr`)!
- **Copy-paste errors**: `western-zhou` copying Shang dates (`ru`), `Ammon_fn` copying `Edom_fn` (`vi`), `Ahaz` copying `Ahaziah` (`vi`), `daniel2_iron_c` saying `Füße` ("feet") instead of `Beine` ("legs") (`de`).
- **Dropped text**: Missing cuneiform signs in `gilgamesh` (`lo`), dropped `3114` in `maya_calendar` (`ko`), dropped Patmos in `john` (`lo`), dropped 4th century in `tischendorf` (`vi`), dropped "great" in `great_crowd` (`vi`), dropped clauses in `jehovahs_witnesses`/`new_world_translation1`/`2` (`ko`).
- **Duplicated words**: `등장하다 등장하다` (`ko`), `七十士译本七十士译本` (`zh`).

### E. High-Error Sections: Footnotes (`*_fn`, L349–369) & Genealogies (L240–379)
- Footnotes almost always have untranslated English book names (`Joshua`, `Ezra`, `Zachariah`, `Джошуа`), wrong Bible book numbers (e.g., `2 Царств` = 2 Samuel instead of 2 Kings in `ru`), raw English `-ite` demonyms (`Джебузиты`, `아르카이트`, `阿尔凯特`), or stray spaces (`13: 3`).
- Genesis/Cain genealogies frequently contain secular vs. NWT name mismatches, merged/reversed name pairs (`Milcah3` in `zh`), or German `Sch-` spelling carried over from the English source (`Schammah` L282, `Schallum` L420).

### F. Script, Encoding & Unicode Artifacts
- **Zero-width spaces** (`\u200b` — 67 rows in `lo`).
- **Decomposed NFD accents** (`Bắc` instead of NFC `Bắc` in `vi`).
- **Cross-script homoglyphs** (Latin `C`, `a`, `b` embedded in Cyrillic strings in `ru`).
- **Wrong quotation marks** (straight `"..."` or English `“...”` instead of language-standard `„...“` in `de`, `« ... »` in `fr`/`ru`).

---

## 3. Reusable Review Playbook for Future Language Batches

Follow this checklist whenever auditing a new `db/dictionary_<lang>.csv`:

### Step 1: Automated First-Pass Scan (Python)
Run a quick read-only Python scan over all active rows (`row[4].strip() != 'deprecated'`) to catch mechanical defects before manual reading:
1. **Structural & encoding checks**:
   - Confirm 572 data rows, 15 columns, LF endings.
   - Detect invisible characters (`\u200b`, `\ufeff`, `\u200c`, `\u200d`), non-NFC Unicode (`unicodedata.normalize('NFC', text) != text`), and cross-script homoglyphs (Latin letters inside Cyrillic/Greek/CJK/Lao/Korean words).
2. **Numeric & symbol parity**:
   - Compare all numbers (`\d+`) in `english` vs. `text` — immediately catches dropped dates (`3114`, `4th`), copy-pasted dates (`1600-1046` in `western-zhou`), and `(w20 May)` → `May 20`.
   - Confirm Sumerian cuneiform signs in `gilgamesh` (L117), `ur3` (L151), `hammurabi` (L152) match `english` byte-for-byte.
3. **Pattern checks**:
   - Untranslated English/Latin words (especially `BCE`, `CE`, `AD`, `BC`, `c.`, `(v\d+)`, `Joshua`, `Ezra`, `Zechariah`/`Zachariah`, `Exile`, `King`, `dynasty`, `Codex`).
   - Duplicate `text` values across distinct `english` rows (immediately catches copy-paste bugs like `Ammon_fn` = `Edom_fn` or `Ahaz` = `Ahaziah`).
   - Duplicated consecutive tokens (`\b(\w+)\s+\1\b`).
   - Broken era/circa/verse markers and stray spaces in verse refs (`:\s+\d`).

### Step 2: Targeted High-Risk Row Inspection
Always read **every active row** of the CSV, paying special attention to the historically error-prone groups:
- **Metadata & UI templates**: L3–L29, L50 (`became_king`), L19 (`age_kings`).
  - *Watch for intentional layout tricks!* Do **not** break SOV/post-numeral splits (e.g., empty `became_king` + filled `age_kings` in `ko`/`zh`), intentional compact abbreviations in tight timeline boxes (`N. Đ.`, `TQ`, `Umayyad` in `vi`; compact `v.u.Z.` in `de`), or intentional pronunciation/stress marks (NWT underdots in `de`, stress accents in `ru`).
- **Headline prose & theology**: L13–L180 (especially `69weeks`, `jesus_service`, `cornelius`, `event_temple_rebuilt`, `event_jerusalem_rebuilt`, `infliction`, `king_north`/`king_south`, `king_north5` `(w20 May)`, `Angloamerica2`, `gog_of_magog`, `sheep_goat`, `great_crowd`, `new_world_translation1`/`2`, `daniel2_iron_c`).
- **Judges, Kings, Prophets & Genealogies**: L181–L435 (especially `Barak` L208, `Job` L227, `Lot` L245, `Ham` L315, `Levi` L255, `Dan` L266, `Basemath` L278, `Schammah` L282, `Schallum` L420).
- **Footnotes**: L349–L369 (`*_fn`).
- **Empires & Chinese dynasties**: L120–L129, L466–L540 (especially `western-zhou`, `western-han`, `wu-zhou`, `southern-song_c`, `northern-song_c`, `vandals_c`, `lombard_c`, `oxyrhynchus`, `Copernicus`).

### Step 3: Verify Official JW NWT Terminology Online
Before flagging a biblical book name, proper name, or theological term as wrong, **verify it on `jw.org/<lang>`** (New World Translation / Study Bible):
- This prevents false "corrections" of authentic NWT spellings that differ from secular or older Protestant/Catholic Bibles (e.g., Lao `ຜູ້ຕັດສິນ` & `ແຊມຊັນ`, Vietnamese `Ê-lát` & `Cham`, Russian `1 Царей` / `2 Царей` / `1 Летопись`, Korean `재판관기` / `하느님`, Chinese `吕便` / `上帝` / `受浸`, French `Révélation` / `Isaïe` / `Shamma`).
- When a language has two valid NWT editions or a split between NWT and traditional usage (e.g., German NWT 1986 vs. 2018, Russian NWT vs. Synodal, French `Révélation` vs. `Apocalypse`), **document both clearly and ask the user** rather than unilaterally switching.

### Step 4: Write the Review Report Before Editing
1. Save the proposed audit to `db/review_2026/dictionary_<lang>_review.md` (using relative link `../dictionary_<lang>.csv`).
2. Group findings by severity:
   1. Critical factual, copy-paste & missing-era bugs
   2. Severe Google Translate blunders
   3. Untranslated English/Latin, footnotes & proper names
   4. Era / circa / verse markers & JW NWT consistency
   5. Grammar, capitalization, typography & script cleanup
3. End with 3–4 crisp decision questions covering any stylistic or space-constrained choices (compact vs. full labels, parenthetical Latin on manuscripts, NWT edition preference).
4. **Wait for user confirmation** before modifying the CSV.

### Step 5: Apply Approved Edits & Verify CSV Integrity
When applying approved changes with a Python script:
- Read with `csv.reader` (`encoding='utf-8', newline=''`) and write with `csv.writer(..., lineterminator='\n')`.
- Only modify `row[1]` (`text`) for rows where `row[4].strip() != 'deprecated'`.
- Run a post-edit verification script asserting:
  - Exactly 573 lines (header + 572 rows), 15 columns on every row, LF line endings.
  - Zero edits to `deprecated` rows and zero edits to any column other than `text` (`row[1]`).
  - Zero remaining ZWSP / homoglyphs / broken era or circa markers / non-NFC strings.
  - Spot-check `git diff db/dictionary_<lang>.csv` row by row.
- Prepend an `> **Applied Status**` note to `db/review_2026/dictionary_<lang>_review.md` with the final row count and user decisions, update the status table in this `README.md`, and commit cleanly on branch `6.12`.
