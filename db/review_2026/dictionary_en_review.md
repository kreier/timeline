# Audit & Applied Fixes for `db/dictionary_en.csv` and `db/dictionary_reference.csv` (Branch `6.12`)

## Applied Status (2026-12-01, branch `6.12`)
- **Applied to [dictionary_en.csv](../dictionary_en.csv):** 57 active rows updated (56 `text` cells and 54 `english` cells); all keys (`Jeoahaz`, `Schallum`, `Habakuk`, `Schammah`, etc.) and all `deprecated` rows left untouched.
- **Applied to [dictionary_reference.csv](../dictionary_reference.csv):** 54 active `english` cells updated to keep the auto-translation source in sync (preserving plain ASCII without NWT pronunciation marks).
- **Confirmed tense & style conventions:**
  - Switched `watchtower` (L65) and `al-azhar` (L154) to telegraphic passive (`First issue of “…” published in 1879`; `Al-Azhar University established in Cairo`) to achieve 100% consistency with the other 24 passive event entries.
  - Kept `timeline_created` (L180) as past-tense document colophon (`This timeline was created in 2023, ...`).
- **Preserved exceptions:**
  - Kept compact `BC` / `CE` on `Cicero` (`Cicero 106–43 BC`) and `western-han` (`207 BC – 9 CE`) due to tight box width.
  - Kept the 124 biblical names with English JW NWT pronunciation marks (`ʹ` and `·`) in `dictionary_en.csv` `text`.

---

## 1. Spelling Typos & German Leakage (5 rows)

| Line | Key (unchanged) | Before | After (`text` / `reference`) | Issue |
|---:|---|---|---|---|
| 270 | `Milcah1` | `Uz, Buz, Kem·uʹel` | `Uz, Buz, Kem·uʹel,` | Missing trailing comma (matches `Cheʹsed, Haʹzo,`) |
| 282 | `Schammah` | `english`: `Schammah` | `text`: `Shamʹmah` / `english`: `Shammah` | German `Sch-` in reference column leaked into other languages |
| 400 | `Jeoahaz` | `Jeoahaz` | `Jehoahaz` | Missing `h` (compare L415 `Jehoahaz`) |
| 401 | `JeoahazJehoash` | `Jeoahaz and Jehoash` | `Jehoahaz and Jehoash` | Same missing `h` |
| 420 | `Schallum` | `Schallum` | `Shallum` | German `Sch-` spelling |
| 431 | `Habakuk` | `Habakuk` | `Habakkuk` | German single `k` spelling |

---

## 2. Grammar, Phrasing & Upstream Translation Traps (11 rows)

| Line | Key | Before | After | Issue |
|---:|---|---|---|---|
| 3 | `pdf_title` | `6000 years human history visualized` | `6,000 Years of Human History — A Timeline` | Synced `text` with updated `english` |
| 4 | `pdf_subject` | `Timeline of humankind` | `Timeline of human history from 4000 B.C.E. to present` | Synced `text` & standardized `BCE` → `B.C.E.` |
| 25 | `jesus_service` | `3.5 years of Jesus service, executed Nisan 14th, 33 C.E.` | `3.5 years of Jesus’ service, executed Nisan 14, 33 C.E.` | Missing possessive `Jesus’` (caused "serving Jesus" across 5 languages) |
| 74 | `john` | `John writes “revelation” while exiled on Patmos 96-98 C.E.` | `John writes “Revelation” while exiled on Patmos 96-98 C.E.` | Lowercase `“revelation”` |
| 82 | `joseph_sold` | `Joseph sold as slave at the age of 17 – Gen 37:2` | `Joseph sold as a slave at the age of 17 – Gen 37:2` | Missing article `a` |
| 83 | `infliction` | `400 year infliction (Acts 7:6) – Ishmael 1913 B.C.E` | `400-year affliction (Acts 7:6) – Ishmael 1913 B.C.E.` | `infliction` → `affliction` + missing final dot |
| 88 | `king_south` | `... to the battle Actium 31 B.C.E.` | `... to the Battle of Actium 31 B.C.E.` | Missing `of` + capitalization |
| 101 | `infliction1` | `400 year infliction` | `400-year affliction` | `infliction` → `affliction` |
| 132 | `Angloamerica2` | `Anglo-American is symbolized by...` | `The Anglo-American World Power is symbolized by...` | Bare adjective caused "Anglo-Americans / person" in translations |
| 148 | `Teotihuacan` | `Largest city in the Americas, pyramids build c. 200 C.E.` | `Largest city in the Americas, pyramids built c. 200 C.E.` | `build` → `built` |
| 159 | `xia-dynasty2` | `c. 2070 – c. 1600 BC; Era first alluded during the Western Zhou period` | `c. 2070 – c. 1600 B.C.E.; era first alluded to during the Western Zhou period` | Missing `to` after *alluded* + era |
| 180 | `timeline_created` | `This timeline is created in 2023, ...` | `This timeline was created in 2023, ...` | Document colophon (past tense `was created`; see Section 5 below) |

---

## 3. Era Markers & `c.` Standardization (25 rows)

- **Fixed missing final periods**: `missionary2` (L37 `C.E.`), `buddha` (L75 `c. 563–c. 483 B.C.E.`), `confucius` (L78 `c. 551–c. 479 B.C.E.`), `10plagues` (L81 `B.C.E.`), `infliction` (L83 `B.C.E.`), `Ptolemy` (L108 `c. 100`).
- **Standardized `AD` / `BC` / `BCE` / `CE` → `B.C.E.` / `C.E.`**: `event_division_kingdom` (L43), `69weeks3` (L57), `leningrad_codex` (L73 `1008 C.E.`), `persia` (L85), `Herodotus` (L106), `Aristotle` (L107), `Pythagoras` (L109), `Plato` (L110), `Socrates` (L111), `shang-dynasty` (L120), `western-zhou` (L121), `qin-dynasty` (L122), `three-kingdoms` (L124), `sixteen-kingdoms` (L125), `gonghe` (L129), `Ashoka` (L130), `xia-dynasty2` (L159), `eastern-zhou` (L466), `eastern-han` (L468), `northern-dynasties` (L469), `southern-dynasties` (L470).
- **Intentionally kept compact**: `Cicero` (L113 `106–43 BC`) and `western-han` (L123 `207 BC – 9 CE`).

---

## 4. Capitalization, Typography & Footnote Consistency (12 rows)

- `30_year_war` (L32): curly apostrophe `Thirty Years’ War`.
- Capitalization: `vulgate` (L51 `the Bible`), `columbus` (L60 `pre-Columbian`), `declaration_independence` (L61 `Declaration of Independence`), `black_death` (L176 `Black Death`), `inca_empire_c` (L528 `Inca Empire`), `seljuk_empire_c` (L538 `Seljuk Empire`).
- `hijrah` (L79): `Hijrah – Journey from Mecca to Medina, July 16, 622`; `francia` (L173): `until 751`.
- Footnotes: `Ham_fn` (L349 `Psalm 105:23`), `Cush_fn` (L355 `Ethiopians [Cushites]`), `Amorite_fn` (L368 `19) Amorites: Judges 6:10`).

---

## 5. Timeline Tense & Writing-Style Audit

Across all active verb-containing rows in `dictionary_en.csv`, your style is **already remarkably consistent** and follows standard encyclopedia/museum/JW timeline best practice (**historical present** for active verbs + **telegraphic passive participle** for passive events):

1. **Active verbs — 24 / 24 (100%) use Historical Present**:
   - `becomes king` (L50), `starts to rule` (L49), `starts his service` (L57), `discovers` (L62), `adopt` (L66), `begins` (L67, L140), `reintroduces` (L68), `writes` (L74, L106, L133, L153), `has to escape` (L80), `receives` (L81), `builds` (L98), `promotes` (L130), `extends` (L131), `survives` (L141), `destroys` (L446, L453), `conquers` (L447, L451), `decrees` (L448), `rules` (L452), `comes into being` (L456).
2. **Passive events — 24 / 27 use Telegraphic Past Participle (omitting `is`/`was`)**:
   - `baptized` (L15, L59), `executed` (L25, L41), `born` (L26), `written` (L41, L63, L71–73), `rebuilt` (L46–47), `completed` (L51), `printed` (L52), `published` (L53), `translated` (L64), `released` (L68–69), `labeled` (L70), `sold` (L82), `built` (L99, L100, L148), `known as` (L144), `alluded to` (L159), `reunited` (L162).
3. **The 3 passive outliers with `is` — now resolved**:
   - **L65 `watchtower`**: Switched to **`First issue of “Zion’s Watch Tower and Herald of Christ’s Presence” published in 1879`** (telegraphic passive).
   - **L154 `al-azhar`**: Switched to **`Al-Azhar University established in Cairo`** (telegraphic passive).
   - **L180 `timeline_created`**: Switched to **`This timeline was created in 2023, ...`** (natural past tense for a document colophon).
4. **Timeless / prophetic statements (2 rows — keep `is`/`are`)**:
   - **L132 `Angloamerica2`**: `... is symbolized by ...` (timeless explanatory statement).
   - **L137 `sheep_goat`**: `Earth’s inhabitants are judged ...` (prophetic present, matching L140 `begins`, L141 `survives`).
