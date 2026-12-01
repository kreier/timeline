# Audit & Proposed Fixes for `db/dictionary_lo.csv` (Branch `6.12`)

## Applied Status (2026-12-01, commit `fedb777` on branch `6.12`)
- **Applied:** 288 active rows updated in `text` column (271 mapped fixes + 17 ZWSP-only cleanups); `deprecated` rows untouched.
- **Confirmed conventions:**
  - Standardized to **JW Lao NWT** (`ຄຳປາກົດ` for Revelation, `ຜູ້ຕັດສິນ` / `ພວກຜູ້ຕັດສິນ` for Judges, `ພະບັນຍັດ`, `ເອຊາຢາ`, `ເຢເຣມີຢາ`, `2 ຕີໂມທຽວ`, `1 ໂກຣິນໂທ`, `1 ເທຊະໂລນີກ`, `ອະລະມະເຄໂດນ`, `ຊາອູນ`, `ເຮເຊກີຢາ`, `ຮັກກາຍ`, `ໂຢເຊັບ`, `ກາເລັບ`, keeping `ແຊມຊັນ`).
  - Kept **parenthetical Latin names** for manuscripts/codices and specialized terms (e.g., `ໂຄເດັກ ຊີໄນຕິຄຸສ (Codex Sinaiticus)`, `ປາປີຣຸສ P52`, `COVID-19`, `w20`).
  - Kept **compact Chinese/regional dynasty labels** (`ຖັງ`, `ຊົ້ງໃຕ້`, `ຊົ້ງເໜືອ`, `ເຊຍຕາເວັນຕົກ`, `ໂຈວຕາເວັນຕົກ`, `ໂຈວຕາເວັນອອກ`, `ຮັ້ນຕາເວັນຕົກ`, `ຮັ້ນຕາເວັນອອກ`, `ສິນ 221-207 ກ່ອນ ຄ.ສ.`, `690-705 ອູ່ໂຈວ`, `ອຸໄມຢັດ`).

---

## Summary of Findings

Out of **572 rows** in [dictionary_lo.csv](../dictionary_lo.csv) (539 active non-deprecated rows, of which 26 are numeric `timespan` rows marked `checked=True` and 1 is `version`):

| Issue Category | Affected Active Rows | Examples |
|---|---:|---|
| **Severe semantic mistranslations** | ~35 | `Job` → `ວຽກ` ("work"), `Lot` → `ຫຼາຍ` ("many/a lot"), `Southern/Northern Song` → `ເພງພາກໃຕ້/ເຫນືອ` ("music song"), `Maya civilization` → `ພົນລະເຮືອນ Maya` ("civilian"), `autumn` → `ລະດູໃບໄມ້ປົ່ງ` ("spring"), `Rules over Israel` → `ກົດລະບຽບຂອງອິດສະຣາເອນ` ("regulations"), `Lachish reliefs` → `ການບັນເທົາທຸກ Lachish` ("disaster relief"), `Circumcision issue` → `ບັນຫາຕັດສິນ` ("decision issue") |
| **Broken era & circa (`B.C.E.` / `C.E.` / `c.`) markers** | ~45 | `63 B.C.E.` → `63 ປີ ຄ.ສ.` (flipped to **CE**!), `1914 C.E.` → `1914 ຈ.ສ.` (Chula Sakarat!), `29 C.E.` → `29 ສ.` / `29 ສ.ສ.`, `2 B.C.E.` → `2 ປີ ກ່ອນ ຄ.` (truncated), `c.` ("circa") → `ຄ.` or `ຄ.ສ.` (yielding contradictions like `ຄ.ສ. 495 ປີ ກ່ອນ ຄ.ສ`) |
| **Untranslated Latin words & proper names** | 159 total (153 needing fixes) | Biblical names (`Ham`, `Ruth`, `Caleb`, `Zilpah`, `Cush`, `Jebusite`, `Amorite`, `Serug`, `Elon`, `Abdon`, `Schallum`, etc.), historical figures (`Aristotle`, `Plato`, `Socrates`, `Cicero`, `Copernicus`, `Genghis Khan`, `Julius`, `Caligula`, `Mohammed`, `Hammurabi`), empires/dynasties (`Ming`, `Zhou`, `Han`, `Tang`, `Xia`, `Byzantine`, `Ottoman`, `Inca`, `Gupta`), Bible book names (`Exodus`, `Galatians`, `Ezekiel`, `Isaiah`, `2 Peter`, `Daniel`), and full English phrases (`King James Bible 1611`, `Epic of Gilgamesh`, `Hijrah - Journey Mecca to Medina`, `Dead Sea Scrolls`) |
| **Corrupted text, typos, dropped words/cuneiform, wrong word order** | ~25 | `gilgamesh` dropped 2 Sumerian cuneiform signs (`𒄄𒀀`); `john` dropped "on Patmos"; `Peleg` → `Pleg`; `Hadad` → `ຮາດ`; `Jeush` → `ເຢຊ`; `Gatam` → `ກາດມ`; `Hazarmaveth` → `ຮາຊາມາເຣັດ`; `Trịnh` → `Trunh`; `Western Zhou/Han/Xia` in backwards Lao word order (`ຕາເວັນຕົກ Zhou`); passive voice turned active (`ໂປໂລໄດ້ປະຫານຊີວິດ` = "Paul executed [someone]") |
| **Biblical terminology, book names & footnotes** | ~30 | `Genesis` → `ຕົ້ນເດີມ` ("origin"), `Deuteronomy` → `ພຣະບັນຍັດສອງ`, `Judges` → `ຜູ້ຕັດສິນ`/`ຜູ້ພິພາກສາ`, `Revelation` → `"ການເປີດເຜີຍ"`, `Hezekiah` → `ເອເຊເກຍເຊ`, `Haggai` → `ແຮກກີ`, `Saul` (king) → `ໂຊໂລ`, `Midian` → `ມີເດຍ` ("Media"), archaic Thai-style `ພຣະ` mixed with modern Lao `ພະ`, missing `ຊາວ` prefix on tribal footnotes |
| **Google Translate zero-width spaces (`U+200B`)** | 67 | Invisible `\u200b` inserted between syllables/words by Google Translate (e.g., `ອິດ​ສະ​ຣາ​ເອນ​ໃນ​ຖິ່ນ​ແຫ້ງ​ແລ້ງ​ກັນ​ດານ`); should be stripped for clean PDF/NotoLao rendering |

> [!NOTE]
> **Orthographic principles used in the proposals below** (using the existing `gemini`/`claude` columns as inspiration while correcting their occasional flaws):
> - **Modern standard Lao orthography**: `ພະ` (not pre-1975/Thai-style `ພຣະ`), final `-ນ` rather than Claude's Thai-style final `-ລ` (e.g. `ດານີເອນ`, `ອິດສະຣາເອນ`, `ຊາມູເອນ`, `ອາເບນ`).
> - **Standard Lao Bible / JW Lao terminology**: `ປະຖົມມະການ` (Genesis), `ອົບພະຍົບ` (Exodus), `ຈົດເຊັນບັນຊີ` (Numbers — avoiding Claude's hallucinated `ເລກາຂໍ`), `ພະບັນຍັດ` (Deuteronomy), `ໂຢຊວຍ` (Joshua), `ຜູ້ວິນິດໄສ` (Judges), `1 ຂ່າວຄາວ` (1 Chronicles — avoiding Claude's `1 ພະຄານຸກມ`), `ຄຳເພງ` (Psalms), `ຄຳປາກົດ` or `ພະນິມິດ` (Revelation).
> - **Accurate historical terms**: Avoiding Gemini's `ໜັງສືໃບລານ` ("palm-leaf manuscript") for Mediterranean parchment codices (`Codex Sinaiticus`, `Codex Vaticanus`, `Aleppo Codex`, etc.) — using `ໂຄເດັກ` (`Codex`) instead.
> - **Consistent era & circa markers**: `ກ່ອນ ຄ.ສ.` (BCE), `ຄ.ສ.` (CE), `ປະມານ` (c. / circa).

---

## 1. Severe Semantic Mistranslations & Major Blunders

| Line | Key | English | Current `text` | Proposed Fix | Issue |
|---:|---|---|---|---|---|
| 3 | `pdf_title` | 6,000 Years of Human History — A Timeline | `6,000 ປີປະຫວັດສາດຂອງມະນຸດເຫັນ` | `6,000 ປີແຫ່ງປະຫວັດສາດຂອງມະນຸດ — ເສັ້ນເວລາ` | Stray `ເຫັນ` ("see"); missing "— A Timeline" |
| 4 | `pdf_subject` | Timeline of human history from 4000 BCE to present | `ໄລຍະເວລາຂອງມະນຸດ` | `ເສັ້ນເວລາປະຫວັດສາດຂອງມະນຸດຕັ້ງແຕ່ປີ 4000 ກ່ອນ ຄ.ສ. ຈົນເຖິງປັດຈຸບັນ` | Truncated (dropped "history from 4000 BCE to present"); `ໄລຍະເວລາ` = duration, not timeline |
| 11 | `to` | to | `ກັບ` | `ເຖິງ` | `ກັບ` means "with", not "to" in date ranges |
| 12 | `Deluge` | Deluge | `ນໍ້າຖ້ວມ` | `ນ້ຳຖ້ວມໂລກ` | Generic "flood" instead of the Great Flood/Deluge |
| 15 | `69weeks` | Jesus baptized autumn 29 C.E. | `ພະ​ເຍຊູ​ຮັບ​ບັບເຕມາ​ໃນ​ລະດູ​ໃບ​ໄມ້​ປົ່ງ​ໃນ​ປີ 29 ສ.` | `ພະເຍຊູຮັບບັບເຕມາໃນລະດູໃບໄມ້ຫຼົ່ນ ປີ 29 ຄ.ສ.` | `ລະດູໃບໄມ້ປົ່ງ` = **spring** (not autumn `ລະດູໃບໄມ້ຫຼົ່ນ`); `29 ສ.` → `29 ຄ.ສ.` |
| 25 | `jesus_service` | 3.5 years of Jesus service, executed Nisan 14th, 33 C.E. | `3.5 ປີ​ຂອງ​ການ​ຮັບໃຊ້​ພະ​ເຍຊູ, ຖືກ​ປະຫານ​ຊີວິດ​ໃນ​ວັນ​ທີ 14 ເດືອນ​ນີຊານ, 33 ສ.` | `ການຮັບໃຊ້ຂອງພະເຍຊູ 3.5 ປີ, ຖືກປະຫານຊີວິດໃນວັນທີ 14 ເດືອນນີຊານ ປີ 33 ຄ.ສ.` | Current wording reads "3.5 years of serving Jesus"; `33 ສ.` → `33 ຄ.ສ.` |
| 29 | `7times2` | 7 times – 2520 years to the Messianic Kingdom 1914 C.E. (Daniel 4:23) | `7 ຄັ້ງ – 2520 ປີ​ເຖິງ​ລາຊະອານາຈັກ​ເມຊີ​ໃນ​ປີ 1914 CE (ດາ​ນີ​ເອນ 4:23)` | `7 ວາລະ – 2520 ປີ ຈົນເຖິງລາຊະອານາຈັກຂອງພະເມຊີອາ ປີ 1914 ຄ.ສ. (ດານີເອນ 4:23)` | `7 ຄັ້ງ` = "7 occurrences" (not prophetic times); `ເມຊີ` truncated; `CE` untranslated |
| 36 | `circumcision` | Circumcision issue at Antioch, conference in Jerusalem c. 49 C.E. | `ບັນຫາ​ຕັດ​ສິນ​ຢູ່​ເມືອງ​ອັນຕີອົກ, ກອງ​ປະຊຸມ​ໃນ​ນະຄອນ​ເຢຣູຊາເລັມ ຄ. 49 ຄ.ສ.` | `ບັນຫາເລື່ອງການເຂົ້າສຸໜັດຢູ່ເມືອງອັນຕີອົກ, ກອງປະຊຸມຢູ່ເຢຣູຊາເລັມ ປະມານ 49 ຄ.ສ.` | `ບັນຫາຕັດສິນ` means **"decision/judgment issue"**, not circumcision (`ການເຂົ້າສຸໜັດ`); `ຄ.` → `ປະມານ` |
| 41 | `rome2` | Paul’s second imprisonment in Rome c. 65 C.E., 2 Timothy written, Paul executed | `ການ​ຈໍາ​ຄຸກ​ຄັ້ງ​ທີ​ສອງ​ຂອງ​ໂປ​ໂລ​ໃນ Rome ຄ. 65 CE, 2 ຕີໂມເຕຂຽນ, ໂປໂລໄດ້ປະຫານຊີວິດ` | `ໂປໂລຖືກຈຳຄຸກຄັ້ງທີສອງຢູ່ກຸງໂຣມ ປະມານ 65 ຄ.ສ., ຂຽນ 2 ຕີໂມເຕ, ໂປໂລຖືກປະຫານຊີວິດ` | `ໂປໂລໄດ້ປະຫານຊີວິດ` is **active voice** ("Paul executed [someone]") instead of passive `ຖືກປະຫານຊີວິດ`; Latin `Rome`/`CE`; `ຄ.` |
| 45 | `event_destruction_jerusalem1` | Destruction of Jerusalem 607 B.C.E. by Babylon, 390 years after the division of the kingdom (Ezekiel 4:5) | `ການທໍາລາຍເຢຣູຊາເລັມ 607 ກ່ອນ ຄ.ສ. ໂດຍ Babylon, 390 ປີ​ຫຼັງ​ຈາກ​ການ​ແບ່ງ​ປັນ​ຂອງ​ອາ​ນາ​ຈັກ (Ezekiel 4:5​)` | `ການທຳລາຍເຢຣູຊາເລັມ 607 ກ່ອນ ຄ.ສ. ໂດຍບາບີໂລນ, 390 ປີ ຫຼັງຈາກການແບ່ງແຍກລາຊະອານາຈັກ (ເອເຊກຽນ 4:5)` | `ການແບ່ງປັນ` means **"sharing"** (not division `ການແບ່ງແຍກ`); Latin `Babylon`, `Ezekiel` |
| 58 | `ransom` | Middle of week “sacrifice to cease” Daniel 9:27 | `ໃນ​ກາງ​ອາ​ທິດ “ການ​ເສຍ​ສະ​ລະ​ເພື່ອ​ຢຸດ” ດາ​ນີ​ເອນ 9:27` | `ເຄິ່ງອາທິດ “ການຖວາຍເຄື່ອງບູຊາຈະຢຸດເຊົາ” ດານີເອນ 9:27` | Literal calque: "self-sacrifice in order to stop" |
| 60 | `columbus` | End of the pre-columbian period in the Americas 1492 | `ການສິ້ນສຸດຂອງຍຸກກ່ອນໂຄລໍາເບຍໃນອາເມລິກາ 1492` | `ສິ້ນສຸດຍຸກກ່ອນໂຄລຳບັສໃນທະວີບອາເມຣິກາ 1492` | `ໂຄລໍາເບຍ` = **Colombia** (the country), not Columbus (`ໂຄລຳບັສ`) |
| 74 | `john` | John writes “revelation” while exiled on Patmos 96-98 C.E. | `ໂຢຮັນ​ຂຽນ “ການ​ເປີດ​ເຜີຍ” ໃນ​ຂະນະ​ທີ່​ຖືກ​ເນລະ​ເທດ​ໃນ​ວັນ​ທີ 96-98 ​ສ.` | `ໂຢຮັນຂຽນພະທຳ “ຄຳປາກົດ” ໃນຂະນະທີ່ຖືກເນລະເທດຢູ່ເກາະປັດໂມ 96-98 ຄ.ສ.` | **Dropped "on Patmos"** completely and turned it into "on date 96-98"; literal `"ການເປີດເຜີຍ"` instead of `ຄຳປາກົດ` / `ພະນິມິດ`; `ສ.` → `ຄ.ສ.` |
| 76 | `buddha2` | Buddha alternatively c. 480-400 B.C.E. | `ພຣະພຸດທະອົງໃນທາງກົງກັນຂ້າມ ຄ. 480-400 ກ່ອນ ຄ.ສ.` | `ພະພຸດທະເຈົ້າ ອີກທັດສະນະໜຶ່ງ ປະມານ 480-400 ກ່ອນ ຄ.ສ.` | `ໃນທາງກົງກັນຂ້າມ` means **"on the contrary / opposite"** instead of "alternatively"; `ຄ.` → `ປະມານ` |
| 83 | `infliction` | 400 year infliction (Acts 7:6) – Ishmael 1913 B.C.E | `ການ​ຂົ່ມ​ຂູ່ 400 ປີ (ກິດ​ຈະ​ການ 7:6) – ອິດ​ຊະ​ມາ​ເອນ 1913 BC.` | `ການຖືກຂົ່ມເຫັງ 400 ປີ (ກິດຈະການ 7:6) – ອິດຊະມາເອນ 1913 ກ່ອນ ຄ.ສ.` | `ການຂົ່ມຂູ່` = "threats/intimidation" (not affliction/oppression `ການຖືກຂົ່ມເຫັງ`); `BC.` untranslated |
| 96 | `time_of_end` | Presence of Christ, Conclusion of the system of things (Matthew 24:3), the last days (2 Timothy 3:1) | `ການ​ສະ​ຖິດ​ຢູ່​ຂອງ​ພຣະ​ຄຣິດ, ສະ​ຫຼຸບ​ຂອງ​ລະ​ບົບ​ຂອງ​ສິ່ງ​ຕ່າງໆ (ມັດ​ທາຍ 24:3), ຍຸກ​ສຸດ​ທ້າຍ (2 ຕີ​ໂມ​ທຽວ 3:1).` | `ການປະທັບຂອງພະຄຣິດ, ຊ່ວງສຸດທ້າຍຂອງລະບົບໂລກນີ້ (ມັດທາຍ 24:3), ສະໄໝສຸດທ້າຍ (2 ຕີໂມທຽວ 3:1)` | `ສະຫຼຸບ` means **"summary"** (not conclusion/end); `ພຣະ` → `ພະ` |
| 97 | `time_of_end2` | Last days | `ມື້ສຸດທ້າຍ` | `ສະໄໝສຸດທ້າຍ` | `ມື້ສຸດທ້າຍ` = literally "the final day" (singular); biblical phrase is `ສະໄໝສຸດທ້າຍ` |
| 98 | `suryavaman2` | King Suryavarman II builds Angkor Wat 1113-1150 | `ພະເຈົ້າສຸລິຍະຈັກກະພັດ 2 ສ້າງອັງກໍວັດ 1113-1150` | `ພະເຈົ້າສຸລິຍະວໍລະມັນທີ II ສ້າງນະຄອນວັດ 1113-1150` | Hallucinated **"Surya-Emperor"** (`ສຸລິຍະຈັກກະພັດ`) instead of **Suryavarman** (`ສຸລິຍະວໍລະມັນ`); `ນະຄອນວັດ` is standard Lao for Angkor Wat |
| 101 | `infliction1` | 400 year infliction | `ຄວາມ​ເສຍ​ຫາຍ 400 ປີ` | `ການຖືກຂົ່ມເຫັງ 400 ປີ` | `ຄວາມເສຍຫາຍ` means **"damage/losses"**, not biblical affliction (`ການຖືກຂົ່ມເຫັງ`) |
| 114 | `lachish_letters` | Lachish letters c. 590 B.C.E. | `ຕົວອັກສອນ Lachish ຄ. 590 ກ່ອນ ຄ.ສ.` | `ຈົດໝາຍລາຄີດ ປະມານ 590 ກ່ອນ ຄ.ສ.` | `ຕົວອັກສອນ` means **"alphabet characters"**, not epistolary letters (`ຈົດໝາຍ`); Latin `Lachish`; `ຄ.` |
| 115 | `lachish_reliefs` | Lachish reliefs c. 681 B.C.E. | `ການບັນເທົາທຸກ Lachish ຄ. 681 ກ່ອນ ຄ.ສ.` | `ພາບແກະສະຫຼັກລາຄີດ ປະມານ 681 ກ່ອນ ຄ.ສ.` | `ການບັນເທົາທຸກ` means **"humanitarian/disaster relief"** (not carved reliefs `ພາບແກະສະຫຼັກ`); Latin `Lachish`; `ຄ.` |
| 142 | `world_population` | World population in billions in the last 2000 years | `ປະຊາກອນໂລກຫຼາຍຕື້ຄົນໃນ 2000 ປີທີ່ຜ່ານມາ` | `ປະຊາກອນໂລກເປັນພັນລ້ານຄົນໃນຮອບ 2000 ປີທີ່ຜ່ານມາ` | `ຫຼາຍຕື້ຄົນ` = "many billions of people" instead of "in billions" (`ເປັນພັນລ້ານຄົນ` / `ເປັນຕື້ຄົນ`) |
| 144 | `holy_roman_empire_c` | Holy Roman Empire – known as Holy Roman Empire of the German Nation after 1512 | `ຈັກກະພັດໂຣມັນບໍລິສຸດ - ເປັນທີ່ຮູ້ຈັກໃນນາມຈັກກະພັດໂລມັນບໍລິສຸດຂອງຊາດເຢຍລະມັນຫຼັງປີ 1512` | `ຈັກກະພັດໂຣມັນອັນສັກສິດ – ເປັນທີ່ຮູ້ຈັກໃນນາມຈັກກະພັດໂຣມັນອັນສັກສິດແຫ່ງຊາດເຢຍລະມັນ ຫຼັງປີ 1512` | `ບໍລິສຸດ` = "pure/innocent" instead of `ອັນສັກສິດ` ("Holy"); inconsistent `ໂຣມັນ` vs `ໂລມັນ` |
| 146 | `maya_classic_c` | Maya civilization – Classic period | `ພົນລະເຮືອນ Maya - ໄລຍະເວລາຄລາສສິກ` | `ອາລະຍະທຳມາຢາ – ສະໄໝຄລາສສິກ` | `ພົນລະເຮືອນ` means **"civilian"** (not civilization `ອາລະຍະທຳ`!); Latin `Maya` |
| 156 | `life-expectancy` | Life expectancy 75 years | `ອາຍຸຍືນ 75 ປີ` | `ອາຍຸຍືນສະເລ່ຍ 75 ປີ` | `ອາຍຸຍືນ` = "long life / longevity" (missing "average/expectancy" `ສະເລ່ຍ`) |
| 176 | `black_death` | Black death 1346-1353 | `ການເສຍຊີວິດສີດໍາ 1346-1353` | `ກາລະໂລກລະບາດ 1346-1353` | Literal word-for-word **"black-colored death"** instead of `ກາລະໂລກລະບາດ` (plague/Black Death) |
| 226 | `Job` | Job | `ວຽກ` | `ໂຢບ` | Translated biblical **Job** as **"work/job"** (`ວຽກ`)! |
| 244 | `Lot` | Lot | `ຫຼາຍ` | `ໂລດ` | Translated biblical **Lot** as **"a lot / many"** (`ຫຼາຍ`)! (Even though lines 102–103 use `ໂລດ`.) |
| 277 | `Mahalath` | Mahalath/ | `ມະຫາລາດ/` | `ມາຮາລັດ/` | Confused **Mahalath** with Lao **`ມະຫາລາດ`** ("the Great / Maharaja")! |
| 310 | `Midian` | Midian | `ມີເດຍ` | `ມີດຽນ` | Confused **Midian** with **"Media"** (`ມີເດຍ`)! |
| 448 | `daniel2_4` | Cyrus decrees return | `ລັດຖະດຳລັດຂອງໄຊຣັດກັບຄືນມາ` | `ໄຊຣັສອອກລາຊະໂອງການໃຫ້ກັບຄືນ` | Reads **"Cyrus's decree comes back"** (noun-verb inversion) |
| 449 | `daniel2_5` | of Jews to Jerusalem | `ຂອງ​ຊາວ​ຢິວ​ກັບ​ເຢ​ຣູ​ຊາ​ເລັມ​` | `ຂອງຊາວຢິວໄປເຢຣູຊາເລັມ` | `ກັບ` means **"with"** instead of **"to"** (`ໄປ` / `ສູ່`) |
| 452 | `daniel2_8` | Rules over Israel | `ກົດ​ລະ​ບຽບ​ຂອງ​ອິດ​ສະ​ຣາ​ເອນ​` | `ປົກຄອງອິດສະຣາເອນ` | `ກົດລະບຽບ` means **"regulations/rules"** (noun) instead of verb **"rules over"** (`ປົກຄອງ`)! |
| 456 | `daniel2_12` | comes into being | `ມາເປັນ` | `ໄດ້ກຳເນີດຂຶ້ນ` | Awkward literal calque "come to be" |
| 461 | `63BCE` | 63 B.C.E. | `63 ປີ ຄ.ສ.` | `63 ກ່ອນ ຄ.ສ.` | **Dropped `ກ່ອນ`** — flipped **63 BCE** to **63 CE**! |
| 509 | `southern-song_c` | Southern Song | `ເພງພາກໃຕ້` | `ລາຊະວົງຊົ້ງໃຕ້` (or `ຊົ້ງໃຕ້`) | Translated Song dynasty as **"southern song/music"** (`ເພງ`)! |
| 510 | `northern-song_c` | Northern Song | `ເພງພາກເຫນືອ` | `ລາຊະວົງຊົ້ງເໜືອ` (or `ຊົ້ງເໜືອ`) | Translated Song dynasty as **"northern song/music"** (`ເພງ`)! |
| 532 | `Mamluk_c` | Mamluk Sultanate | `ມຳລັກ ສຸນທານີ` | `ລັດສຸລຕ່ານມຳລຸກ` | Turned "Sultanate" into a Lao/Thai personal name **`ສຸນທານີ`** ("Sunthani")! |

---

## 2. Broken Era Markers (`B.C.E.`/`C.E.`/`BC`/`CE`) & Circa (`c.` → `ຄ.`)

In addition to the rows already covered in Section 1 (`15, 25, 29, 36, 41, 45, 74, 76, 83, 114, 115, 461`), the following rows have garbled or untranslated era/circa markers (and often untranslated Latin names as well):

| Line | Key | English | Current `text` | Proposed Fix | Issue |
|---:|---|---|---|---|---|
| 14 | `temple1` | Nisan 1513 B.C.E. to Ziv 1034 B.C.E. | `ນີຊານ 1513 ກ່ອນ ຄ.ສ. ເຖິງ Ziv 1034 B.C.E.` | `ນີຊານ 1513 ກ່ອນ ຄ.ສ. ເຖິງ ຊີບ 1034 ກ່ອນ ຄ.ສ.` | Latin `Ziv`, `B.C.E.` |
| 20 | `wilderness` | Israel in the wilderness 1513 to 1473 B.C.E. – 40 years | `ອິດ​ສະ​ຣາ​ເອນ​ໃນ​ຖິ່ນ​ແຫ້ງ​ແລ້ງ​ກັນ​ດານ 1513 ຫາ 1473 BC. – 40 ປີ` | `ອິດສະຣາເອນໃນຖິ່ນແຫ້ງແລ້ງກັນດານ 1513 ຫາ 1473 ກ່ອນ ຄ.ສ. – 40 ປີ` | Latin `BC.`, ZWSP |
| 26 | `jesus_life` | Jesus born 2 B.C.E. | `ພະ​ເຍຊູ​ເກີດ 2 ປີ ກ່ອນ ຄ.` | `ພະເຍຊູເກີດ 2 ກ່ອນ ຄ.ສ.` | Truncated `ກ່ອນ ຄ.` + stray `ປີ` ("2 years before...") |
| 35 | `missionary1` | First Missionary Journey of Paul, c. 47-48 C.E. with Barnabas and John Mark | `ການເດີນທາງເຜີຍແຜ່ຄັ້ງທໍາອິດຂອງໂປໂລ, ຄ. 47-48 CE ກັບ Barnabas ແລະ John Mark` | `ການເດີນທາງເຜີຍແຜ່ຄັ້ງທຳອິດຂອງໂປໂລ, ປະມານ 47-48 ຄ.ສ. ຮ່ວມກັບບານາບາ ແລະ ໂຢຮັນ ມາຣະໂກ` | `ຄ.` for `c.`, Latin `CE`, `Barnabas`, `John Mark` |
| 37 | `missionary2` | Second Missionary Journey c. 49-52 C.E with Silas (Silvanus) | `ການເດີນທາງເຜີຍແຜ່ຄັ້ງທີສອງ ຄ. 49-52 C.E ກັບ Silas (Silvanus)` | `ການເດີນທາງເຜີຍແຜ່ຄັ້ງທີສອງ ປະມານ 49-52 ຄ.ສ. ຮ່ວມກັບຊີລາ (ຊີລະວາໂນ)` | `ຄ.`, Latin `C.E`, `Silas (Silvanus)` |
| 38 | `missionary3` | Third Missionary Journey c. 52-56 C.E. | `ການເດີນທາງເຜີຍແຜ່ຄັ້ງທີສາມ ຄ. 52-56 ຄ.ສ.` | `ການເດີນທາງເຜີຍແຜ່ຄັ້ງທີສາມ ປະມານ 52-56 ຄ.ສ.` | `ຄ.` for `c.` |
| 39 | `caesarea` | Paul in custody in Caesarea c. 56-58 C.E. | `ໂປໂລ​ຖືກ​ຄຸມ​ຂັງ​ຢູ່​ໃນ​ເມືອງ Caesarea ຄ. 56-58 ຄ.ສ.` | `ໂປໂລຖືກຄຸມຂັງຢູ່ເມືອງເຊຊາເຣຍ ປະມານ 56-58 ຄ.ສ.` | Latin `Caesarea`, `ຄ.` for `c.`, ZWSP |
| 40 | `rome1` | Paul’s first imprisonment in Rome c. 59-61 C.E. | `ການ​ຈໍາ​ຄຸກ​ຄັ້ງ​ທໍາ​ອິດ​ຂອງ​ໂປ​ໂລ​ໃນ Rome ຄ. 59-61 ຄ.ສ.` | `ໂປໂລຖືກຈຳຄຸກຄັ້ງທຳອິດຢູ່ກຸງໂຣມ ປະມານ 59-61 ຄ.ສ.` | Latin `Rome`, `ຄ.` for `c.`, ZWSP |
| 43 | `event_division_kingdom` | Division of Israel 997 BCE | `ການ​ແບ່ງ​ແຍກ​ອິດ​ສະ​ຣາ​ເອນ 997 BC` | `ການແບ່ງແຍກອິດສະຣາເອນ 997 ກ່ອນ ຄ.ສ.` | Latin `BC`, ZWSP |
| 47 | `event_jerusalem_rebuilt` | Jerusalem wall rebuilt 455 B.C.E. | `ກໍາ​ແພງ​ເຢ​ຣູ​ຊາ​ເລັມ​ໄດ້​ສ້າງ​ຂຶ້ນ​ໃຫມ່​ໃນ 455 BC.` | `ກຳແພງເຢຣູຊາເລັມຖືກສ້າງຂຶ້ນໃໝ່ 455 ກ່ອນ ຄ.ສ.` | Latin `BC.`, ZWSP |
| 48 | `event_destruction_jerusalem2` | Destruction of Jerusalem 70 C.E. by Rome under Titus | `ການທໍາລາຍເຢຣູຊາເລັມ 70 CE ໂດຍ Rome ພາຍໃຕ້ Titus` | `ການທຳລາຍເຢຣູຊາເລັມ 70 ຄ.ສ. ໂດຍໂຣມພາຍໃຕ້ການນຳຂອງຕີຕຸດ` | Latin `CE`, `Rome`, `Titus` |
| 49 | `event_1914` | End of the time of the nations (Luke 21:24), God’s Kingdom starts to rule in heaven 1914 C.E. | `ສິ້ນ​ສຸດ​ເວລາ​ຂອງ​ຊາດ (ລືກາ 21:24), ລາຊະອານາຈັກ​ຂອງ​ພະເຈົ້າ​ເລີ່ມ​ປົກຄອງ​ໃນ​ສະຫວັນ​ໃນ​ປີ 1914 ຈ.ສ.` | `ສິ້ນສຸດຍຸກສະໄໝຂອງຊົນຕ່າງຊາດ (ລູກາ 21:24), ລາຊະອານາຈັກຂອງພະເຈົ້າເລີ່ມປົກຄອງໃນສະຫວັນ ປີ 1914 ຄ.ສ.` | **`ຈ.ສ.` (Chula Sakarat era!)** instead of `ຄ.ສ.`; typo `ລືກາ` → `ລູກາ` |
| 57 | `69weeks3` | Jesus starts his service 29 CE (Luke 3:1, 21) | `ພະ​ເຍຊູ​ເລີ່ມ​ຮັບໃຊ້​ໃນ​ປີ 29 ສ.ສ. (ລືກາ 3:1, 21)` | `ພະເຍຊູເລີ່ມການຮັບໃຊ້ໃນປີ 29 ຄ.ສ. (ລູກາ 3:1, 21)` | `29 ສ.ສ.` → `29 ຄ.ສ.`; typo `ລືກາ` → `ລູກາ` |
| 59 | `cornelius` | Cornelius baptized at the end of 70 weeks (Daniel 9:24) in 36 C.E. | `ໂຄເນເລຍ​ໄດ້​ຮັບ​ບັບເຕມາ​ໃນ​ຕອນ​ທ້າຍ​ຂອງ 70 ອາ​ທິດ (ດາ​ນີ​ເອນ 9:24) ໃນ 36 CE.` | `ໂກເນລີໂອຮັບບັບເຕມາໃນຕອນທ້າຍຂອງ 70 ອາທິດ (ດານີເອນ 9:24) ໃນປີ 36 ຄ.ສ.` | Latin `CE.`; `ໂຄເນເລຍ` (sounds feminine "Cornelia") → `ໂກເນລີໂອ` |
| 75 | `buddha` | The Buddha – Siddhartha Gautama c.563-c.483 B.C.E | `ພຣະພຸດທະເຈົ້າ - Siddhartha Gautama c.563-c.483 B.C.E` | `ພະພຸດທະເຈົ້າ – ສິດທັດຖະ ໂຄຕະມະ ປະມານ 563-ປະມານ 483 ກ່ອນ ຄ.ສ.` | Latin name, `c.`, `B.C.E`, archaic `ພຣະ` |
| 77 | `mohammed` | Mohammed c. 570-632 | `Mohammed ຄ. 570-632` | `ມູຮຳມັດ ປະມານ 570-632` | Latin `Mohammed`, `ຄ.` |
| 78 | `confucius` | Confucius c.551-c.479 B.C.E. | `ຂົງຈື້ ຄ.551-c.479 ກ່ອນ ຄ.ສ.` | `ຂົງຈື້ ປະມານ 551-ປະມານ 479 ກ່ອນ ຄ.ສ.` | Mixed `ຄ.` and Latin `c.` |
| 106 | `Herodotus` | Herodotus c. 484 – c. 425 BC, writes The Histories | `Herodotus ຄ. 484 – ຄ. 425 BC, ຂຽນປະຫວັດສາດ` | `ເຮໂຣໂດຕຸສ ປະມານ 484 – ປະມານ 425 ກ່ອນ ຄ.ສ., ຂຽນໜັງສືປະຫວັດສາດ` | Latin `Herodotus`, `BC`, `ຄ.` |
| 107 | `Aristotle` | Aristotle 384 – 322 BC | `Aristotle 384 – 322 BC` | `ອາຣິສໂຕເຕິນ 384 – 322 ກ່ອນ ຄ.ສ.` | Completely untranslated |
| 108 | `Ptolemy` | Ptolemy c 100 – c. 170 C.E. | `Ptolemy ຄ 100 – ຄ. 170 ຄ.ສ.` | `ປໂຕເລມີ ປະມານ 100 – ປະມານ 170 ຄ.ສ.` | Latin `Ptolemy`, `ຄ` / `ຄ.` |
| 109 | `Pythagoras` | Pythagoras c. 570 – c. 495 BC | `Pythagoras ຄ. 570 – ຄ.ສ. 495 ປີ ກ່ອນ ຄ.ສ` | `ປີທາໂກຣັສ ປະມານ 570 – ປະມານ 495 ກ່ອນ ຄ.ສ.` | Latin `Pythagoras`; contradictory **`ຄ.ສ. 495 ປີ ກ່ອນ ຄ.ສ`** ("CE 495 years BCE"!) |
| 110 | `Plato` | Plato c. 427 – c. 348 BC | `Plato ຄ. 427 – ຄ. 348 BC` | `ເພລໂຕ ປະມານ 427 – ປະມານ 348 ກ່ອນ ຄ.ສ.` | Latin `Plato`, `BC`, `ຄ.` |
| 111 | `Socrates` | Socrates c. 470 – c. 399 BC | `Socrates ຄ. 470 – ຄ. 399 BC` | `ໂຊຄຣາຕີສ ປະມານ 470 – ປະມານ 399 ກ່ອນ ຄ.ສ.` | Latin `Socrates`, `BC`, `ຄ.` |
| 112 | `Josephus` | Josephus c. 37 – c. 100 C.E. | `ໂຢເຊບ ຄ. 37 – ຄ. 100 ຄ.ສ.` | `ໂຢເຊຟຸສ ປະມານ 37 – ປະມານ 100 ຄ.ສ.` | Collapsed Josephus into biblical `ໂຢເຊບ` (Joseph); `ຄ.` |
| 113 | `Cicero` | Cicero 106–43 BC | `Cicero 106–43 BC` | `ຊີເຊໂຣ 106–43 ກ່ອນ ຄ.ສ.` | Completely untranslated |
| 116 | `mesha_stele` | Mesha Stele (Moabite stone) c. 840 B.C.E. | `Mesha Stele (ຫີນ Moabite) ຄ. 840 ກ່ອນ ຄ.ສ.` | `ສີລາຈາລຶກເມຊາ (ສີລາໂມອາບ) ປະມານ 840 ກ່ອນ ຄ.ສ.` | Latin `Mesha Stele`, `Moabite`; `ຄ.` |
| 120 | `shang-dynasty` | c. 1600-1046 BC | `ຄ. 1600-1046 ກ່ອນ ຄ.ສ` | `ປະມານ 1600-1046 ກ່ອນ ຄ.ສ.` | `ຄ.` for `c.`, missing period on `ຄ.ສ.` |
| 121 | `western-zhou` | c. 1046-771 BC | `ຄ. 1046-771 BC` | `ປະມານ 1046-771 ກ່ອນ ຄ.ສ.` | `ຄ.` and Latin `BC` |
| 122 | `qin-dynasty` | Qin 221-207 BC | `Qin 221-207 BC` | `ລາຊະວົງສິນ 221-207 ກ່ອນ ຄ.ສ.` (or `ສິນ 221-207 ກ່ອນ ຄ.ສ.`) | Completely untranslated |
| 123 | `western-han` | 207 BC – 9 CE | `207 ກ່ອນ ຄ.ສ. – 9 ສ.ສ` | `207 ກ່ອນ ຄ.ສ. – 9 ຄ.ສ.` | `ສ.ສ` → `ຄ.ສ.` |
| 124 | `three-kingdoms` | Three kingdoms 220-280 CE | `ສາມອານາຈັກ 220-280 CE` | `ຍຸກສາມກົກ 220-280 ຄ.ສ.` | Latin `CE`; Chinese Three Kingdoms is `ສາມກົກ` in Lao |
| 125 | `sixteen-kingdoms` | Sixteen kingdoms 304-439 CE | `ສິບຫົກອານາຈັກ 304-439 CE` | `ຍຸກສິບຫົກແຄວ້ນ 304-439 ຄ.ສ.` | Latin `CE` |
| 129 | `gonghe` | Gonghe Regency 841-828 BC | `Gonghe Regency 841-828 BC` | `ຍຸກຜູ້ສຳເລັດລາຊະການກົງເຫີ 841-828 ກ່ອນ ຄ.ສ.` | Completely untranslated |
| 130 | `Ashoka` | Ashoka (c. 304-232 BC) promotes Buddhism | `ອະໂສກ (ຄ.ສ 304-232 ກ່ອນ ຄ.ສ.) ສົ່ງເສີມພຸດທະສາສະໜາ` | `ພະເຈົ້າອະໂສກ (ປະມານ 304-232 ກ່ອນ ຄ.ສ.) ສົ່ງເສີມພຸດທະສາສະໜາ` | Contradictory **`ຄ.ສ 304-232 ກ່ອນ ຄ.ສ.`** (`c.` became `ຄ.ສ`!) |
| 148 | `Teotihuacan` | Largest city in the Americas, pyramids build c. 200 C.E. | `ເມືອງທີ່ໃຫຍ່ທີ່ສຸດໃນອາເມລິກາ, pyramids ກໍ່ສ້າງ c. 200 ຄ.ສ.` | `ເມືອງທີ່ໃຫຍ່ທີ່ສຸດໃນທະວີບອາເມຣິກາ, ພີຣາມິດຖືກສ້າງຂຶ້ນ ປະມານ 200 ຄ.ສ.` | Latin `pyramids`, `c.`; active instead of passive |
| 158 | `maya_calendar` | Calculated beginning of Maya calendar August 11, 3114 B.C.E. | `ການ​ຄິດ​ໄລ່​ການ​ເລີ່ມ​ຕົ້ນ​ຂອງ​ປະ​ຕິ​ທິນ Maya ເດືອນ​ສິງ​ຫາ 11, 3114 B.C.E.` | `ຈຸດເລີ່ມຕົ້ນທີ່ຄຳນວນໄດ້ຂອງປະຕິທິນມາຢາ ວັນທີ 11 ສິງຫາ 3114 ກ່ອນ ຄ.ສ.` | Latin `Maya`, `B.C.E.`; English date order `ເດືອນສິງຫາ 11` |
| 159 | `xia-dynasty2` | c. 2070 – c. 1600 BC; Era first alluded during the Western Zhou period | `ຄ. 2070 – ຄ. 1600 BC; ຍຸກ​ທຳອິດ​ເວົ້າ​ເຖິງ​ສະໄໝ​ໂຈ່​ວຕາເວັນຕົກ` | `ປະມານ 2070 – ປະມານ 1600 ກ່ອນ ຄ.ສ.; ຍຸກສະໄໝທີ່ຖືກກ່າວເຖິງຄັ້ງທຳອິດໃນສະໄໝໂຈວຕາເວັນຕົກ` | `ຄ.`, Latin `BC`, awkward clause |
| 166 | `argenteus` | Codex Argenteus c. 505 | `Codex Argenteus ຄ. 505` | `ໂຄເດັກ ອາເຈນເຕອຸສ (Codex Argenteus) ປະມານ 505` | Latin, `ຄ.` |
| 171 | `aleppo_codex` | Aleppo Codex c. 920 | `Aleppo Codex ຄ. 920` | `ໂຄເດັກ ອາເລັບໂປ (Aleppo Codex) ປະມານ 920` | Latin, `ຄ.` |
| 173 | `francia` | c. 481/509 – 843, Merovingian till 751, then Carolingian | `ຄ. 481/509 – 843, Merovingian ຈົນເຖິງ 751, ຈາກນັ້ນ Carolingian` | `ປະມານ 481/509 – 843, ລາຊະວົງເມໂຣແວັງຈຽນ ຈົນເຖິງ 751, ຈາກນັ້ນ ກາໂຣແລັງຈຽນ` | `ຄ.`, Latin dynasty names |
| 466 | `eastern-zhou` | 770-256 BC | `770-256 ກ່ອນ ຄ.ສ` | `770-256 ກ່ອນ ຄ.ສ.` | Missing period on `ຄ.ສ.` |
| 468 | `eastern-han` | 25-220 CE | `25-220 ສ.ສ` | `25-220 ຄ.ສ.` | `ສ.ສ` → `ຄ.ສ.` |
| 469 | `northern-dynasties` | 368-581 CE | `368-581 ສ.ສ` | `368-581 ຄ.ສ.` | `ສ.ສ` → `ຄ.ສ.` |
| 470 | `southern-dynasties` | 420-589 CE | `420-589 ສ.ສ` | `420-589 ຄ.ສ.` | `ສ.ສ` → `ຄ.ສ.` |

---

## 3. Untranslated Latin Names, Historical Events, Empires & Books

### 3A. Historical Events, Manuscripts, Empires & Dynasties (`text`, `B9`, `wiki`)

| Line | Key | English | Current `text` | Proposed Fix | Notes |
|---:|---|---|---|---|---|
| 51 | `vulgate` | Vulgate completed by Jerome (Latin translation of the bible) c. 405 C.E. | `Vulgate ສໍາເລັດໂດຍ Jerome (ຄໍາແປລາຕິນຂອງຄໍາພີໄບເບິນ) ຄ. 405 ຄ.ສ.` | `ຄຳພີວັນເກດ (Vulgate) ສຳເລັດໂດຍເຈໂຣມ (ສະບັບແປພາສາລາຕິນຂອງຄຳພີໄບເບິນ) ປະມານ 405 ຄ.ສ.` | Latin `Vulgate`, `Jerome`; `ຄ.` |
| 52 | `gutenberg` | Gutenberg Bible printed 1455 | `ຄໍາພີ Gutenberg ພິມໃນປີ 1455` | `ຄຳພີໄບເບິນກູເຕັນເບີກຖືກພິມຂຶ້ນ ປີ 1455` | Latin `Gutenberg` |
| 53 | `erasmus` | Greek text of Christian Greek Scriptures published by Desiderius Erasmus of Rotterdam 1516 | `ຂໍ້​ຄວາມ​ຂອງ​ພະ​ຄຳພີ​ຄລິດສະຕຽນ​ພາສາ​ເກັຣກ​ທີ່​ພິມ​ຈຳໜ່າຍ​ໂດຍ Desiderius Erasmus ແຫ່ງ Rotterdam ປີ 1516` | `ພະຄຳພີຄລິດສະຕຽນພາກພາສາກຣີກສະບັບພາສາກຣີກ ຈັດພິມໂດຍ ເດຊີເດຣີອຸສ ເອຣາສມຸສ ແຫ່ງຣອດເຕີດຳ ປີ 1516` | Latin names; typo `ເກັຣກ` → `ກຣີກ` |
| 54 | `luther` | Luther Bible translation in September 1522 | `ການແປພຣະຄໍາພີ Luther ໃນເດືອນກັນຍາ 1522` | `ຄຳພີໄບເບິນສະບັບແປຂອງລູເທີ ໃນເດືອນກັນຍາ 1522` | Latin `Luther`, archaic `ພຣະ` |
| 55 | `tyndale` | English Bible translation by Tyndale 1536 | `ການ​ແປ​ພາ​ສາ​ອັງ​ກິດ​ພະ​ຄໍາ​ພີ​ໂດຍ Tyndale 1536​` | `ຄຳພີໄບເບິນສະບັບແປພາສາອັງກິດໂດຍທິນເດລ ປີ 1536` | Garbled word order + Latin `Tyndale` |
| 56 | `king_james` | King James Bible 1611 | `King James Bible 1611` | `ຄຳພີໄບເບິນສະບັບຄິງເຈມສ໌ 1611` | Completely untranslated |
| 62 | `tischendorf` | Tischendorf discovers the Codex Sinaiticus from the 4th century in 1844 | `Tischendorf ຄົ້ນພົບ Codex Sinaiticus ຈາກສະຕະວັດທີ 4 ໃນປີ 1844` | `ທິສເຊນດອຟ ຄົ້ນພົບໂຄເດັກ ຊີໄນຕິຄຸສ (Codex Sinaiticus) ຈາກສະຕະວັດທີ 4 ໃນປີ 1844` | Latin names (note: avoid Gemini's `ໜັງສືໃບລານ` = palm-leaf manuscript) |
| 63 | `dead_sea_scrolls` | Dead Sea Scrolls written | `Dead Sea Scrolls ຂຽນ` | `ມ້ວນໜັງສືທະເລຕາຍຖືກຂຽນຂຶ້ນ` | Latin + active instead of passive |
| 64 | `septuagint` | Septuagint LXX translated | `Septuagint LXX ແປ` | `ສະບັບແປເຊັບຕົວຈິນ (LXX) ຖືກແປຂຶ້ນ` | Latin + active instead of passive |
| 67 | `gilead_school` | Watchtower Bible School of Gilead begins on Monday, February 1, 1943 | `ໂຮງ​ຮຽນ Watchtower Bible of Gilead ເລີ່ມ​ຕົ້ນ​ໃນ​ວັນ​ຈັນ ທີ 1 ກຸມພາ 1943` | `ໂຮງຮຽນຄຳພີໄບເບິນກິລຽດຂອງຫໍສັງເກດການເລີ່ມຕົ້ນໃນວັນຈັນ ທີ 1 ກຸມພາ 1943` | Latin English phrase |
| 71 | `codex_sinaiticus` | Codex Sinaiticus written | `Codex Sinaiticus ຂຽນ` | `ໂຄເດັກ ຊີໄນຕິຄຸສ (Codex Sinaiticus) ຖືກຂຽນຂຶ້ນ` | Latin + active instead of passive |
| 72 | `codex_vaticanus` | Codex Vaticanus written | `Codex Vaticanus ຂຽນ` | `ໂຄເດັກ ວາຕິການຸສ (Codex Vaticanus) ຖືກຂຽນຂຶ້ນ` | Latin + active instead of passive |
| 73 | `leningrad_codex` | Leningrad Codex written in Cairo AD 1008 | `Leningrad Codex ຂຽນໃນ Cairo AD 1008` | `ໂຄເດັກ ເລນິນກຣາດ (Leningrad Codex) ຖືກຂຽນຂຶ້ນທີ່ກຸງໄຄໂຣ ຄ.ສ. 1008` | Latin `Leningrad Codex`, `Cairo`, `AD` |
| 79 | `hijrah` | Hijrah - Journey Mecca to Medina 16 July 622 | `Hijrah - Journey Mecca to Medina 16 ກໍລະກົດ 622` | `ຮິດຈະເຣາະ – ການເດີນທາງຈາກເມັກກາໄປເມດີນາ 16 ກໍລະກົດ 622` | Almost completely untranslated |
| 85 | `persia` | Cyrus the Great, Cambyses II, Darius I 490 BCE, Xerxes I 480 BCE (husband of Esther, Daniel 11:2) | `Cyrus the Great, Cambyses II, Darius I 490 BCE, Xerxes I 480 BCE (ຜົວ​ຂອງ Esther, Daniel 11:2)` | `ໄຊຣັສມະຫາລາດ, ແຄມໄບຊີສທີ II, ດາຣີອຸສທີ I 490 ກ່ອນ ຄ.ສ., ເຊີກຊີສທີ I 480 ກ່ອນ ຄ.ສ. (ສາມີຂອງເອສະເທີ, ດານີເອນ 11:2)` | Almost completely untranslated |
| 86 | `king_north` | Seleucus I Nicator (v5) Syria to Antiochus III (v10) and Seleucus IV (v18, 19) down to Octavian (v20) and Tiberius (v21-24) | `Seleucus I Nicator (v5) Syria ເຖິງ Antiochus III (v10) ແລະ Seleucus IV (v18, 19) ລົງໄປ Octavian (v20) ແລະ Tiberius (v21-24)` | `ເຊລູຄຸສທີ I ນິເຄເຕີ (ຂໍ້ 5) ຊີເຣຍ ເຖິງ ອັນຕີໂອຄຸສທີ III (ຂໍ້ 10) ແລະ ເຊລູຄຸສທີ IV (ຂໍ້ 18, 19) ລົງມາເຖິງ ອອກຕາວຽນ (ຂໍ້ 20) ແລະ ຕີເບຣີອຸສ (ຂໍ້ 21-24)` | All names & `v5`/`v10`... left in English |
| 88 | `king_south` | Ptolemy I, II, III, IV (v11, 12), V (v15, 16) to the battle Actium 31 B.C.E. | `Ptolemy I, II, III, IV (v11, 12), V (v15, 16) ກັບຮົບ Actium 31 B.C.E.` | `ປໂຕເລມີທີ I, II, III, IV (ຂໍ້ 11, 12), V (ຂໍ້ 15, 16) ຈົນເຖິງສົງຄາມອັກຕີອຸມ 31 ກ່ອນ ຄ.ສ.` | Latin names/`v`/`B.C.E.`; `ກັບ` ("with") instead of `ຈົນເຖິງ` ("to") |
| 92 | `king_north2` | Germany with Emperor William I 1871 (v28), 1914 (v29), 1935 (v30b), 1939 (v31a) | `ເຢຍລະມັນກັບ Emperor William I 1871 (v28), 1914 (v29), 1935 (v30b), 1939 (v31a)` | `ເຢຍລະມັນ ພາຍໃຕ້ຈັກກະພັດວິນລຽມທີ I ປີ 1871 (ຂໍ້ 28), 1914 (ຂໍ້ 29), 1935 (ຂໍ້ 30ຂ), 1939 (ຂໍ້ 31ກ)` | Latin `Emperor William`, `v28`... |
| 94 | `king_north4` | Soviet Union 1945-1991 (Daniel 11:32-39, 40b, 41) | `ສະຫະພາບໂຊວຽດ 1945-1991 (ດານຽນ 11:32-39, 40b, 41)` | `ສະຫະພາບໂຊວຽດ 1945-1991 (ດານີເອນ 11:32-39, 40ຂ, 41)` | `ດານຽນ` → `ດານີເອນ`, `40b` → `40ຂ` |
| 99 | `notre-dame` | Notre-Dame de Paris built 1163-1260 | `Notre-Dame de Paris ສ້າງ 1163-1260` | `ມະຫາວິຫານນອດເຕີ-ດາມ ແຫ່ງປາຣີ ຖືກສ້າງຂຶ້ນ 1163-1260` | Latin + active instead of passive |
| 100 | `babel` | Tower of Babel built | `ສ້າງ Tower of Babel` | `ຫໍຄອຍບາເບນຖືກສ້າງຂຶ້ນ` (or `ສ້າງຫໍບາເບນ`) | Latin `Tower of Babel` |
| 105 | `rosetta` | Rosetta stone 196 B.C.E. | `ຫີນ Rosetta 196 ກ່ອນ ຄ.ສ.` | `ສີລາຈາລຶກໂຣເຊັດຕາ 196 ກ່ອນ ຄ.ສ.` | Latin `Rosetta` |
| 117 | `gilgamesh` | Gilgamesh and Aga 𒇽𒆥𒄄𒀀𒀝𒂵 | `Gilgamesh ແລະ Aga 𒇽𒆥𒀝𒂵` | `ກິລກາເມຊ ແລະ ອາກາ 𒇽𒆥𒄄𒀀𒀝𒂵` | Latin names **AND dropped 2 cuneiform signs (`𒄄𒀀`)**! |
| 118 | `epic_gilgamesh` | Epic of Gilgamesh (Sîn-lēqi-unninni) | `Epic of Gilgamesh (Sîn-lēqi-unninni)` | `ມະຫາກາບກິລກາເມຊ (ຊິນ-ເລຄີ-ອຸນນິນນີ)` | Completely untranslated |
| 119 | `gregorian` | Gregorian calendar 1582 | `ປະຕິທິນ Gregorian 1582` | `ປະຕິທິນເກຣກໍຣຽນ 1582` | Latin `Gregorian` |
| 127 | `wu-zhou` | 690-705 Wu Zhou | `690-705 Wu Zhou` | `690-705 ລາຊະວົງອູ່ໂຈວ` | Latin `Wu Zhou` |
| 128 | `tang-dynasty1_c` | Tang | `ຕັງ` | `ຖັງ` (or `ລາຊະວົງຖັງ`) | `ຕັງ` = stool/money; Tang dynasty is `ຖັງ` |
| 132 | `Angloamerica2` | Anglo-American is symbolized by the feet of iron mixed with clay in the prophecy in Daniel 2:33, 41-43 | `Anglo-American ແມ່ນສັນຍາລັກໂດຍຕີນຂອງທາດເຫຼັກປະສົມກັບດິນເຜົາໃນຄໍາພະຍາກອນໃນດານີເອນ 2: 33, 41-43.` | `ອັງກິດ-ອາເມຣິກາ ຖືກເປັນສັນຍາລັກດ້ວຍຕີນທີ່ເຮັດດ້ວຍເຫຼັກປົນດິນໜຽວໃນຄຳພະຍາກອນໃນດານີເອນ 2:33, 41-43` | Latin `Anglo-American`; `ທາດເຫຼັກ` = chemical element Fe; `ດິນເຜົາ` = fired pottery/clay |
| 133 | `Manetho` | Manetho writes Aegyptiaca | `Manetho ຂຽນ Aegyptiaca` | `ມາເນໂທ ຂຽນໜັງສື ແອກິບຕີອາກາ (Aegyptiaca)` | Latin names |
| 135 | `peace_security` | “Peace and security!” (1 Thessalonians 5:3, this is one possibility, QfR 26/2, 25/11) | `"ສັນຕິພາບແລະຄວາມປອດໄພ!" (1 ເທຊະໂລນີກ 5:3, ນີ້ແມ່ນຄວາມເປັນໄປໄດ້ຫນຶ່ງ, QfR 26/2, 25/11)` | `“ສັນຕິພາບ ແລະ ຄວາມປອດໄພ!” (1 ເທສະໂລນິກ 5:3, ນີ້ແມ່ນຄວາມເປັນໄປໄດ້ຢ່າງໜຶ່ງ, ຄຳຖາມຈາກຜູ້ອ່ານ 26/2, 25/11)` | Latin `QfR`; straight ASCII quotes; `ຫນຶ່ງ` → `ຢ່າງໜຶ່ງ` |
| 139 | `armageddon` | Battle of Armageddon (Revelation 16:14, 16; Isaiah 13:9; 2 Peter 3:12) | `ຮົບ​ຂອງ Armageddon (ພະ​ນິມິດ 16:14, 16; Isaiah 13:9; 2 Peter 3:12)` | `ສົງຄາມອາມາເກດໂດນ (ພະນິມິດ 16:14, 16; ເອຊາຢາ 13:9; 2 ເປໂຕ 3:12)` | Latin `Armageddon`, `Isaiah`, `2 Peter` |
| 147 | `maya_postclassic_c` | Maya civilization – Postclassic period | `ອາ​ລະ​ຍະ​ທໍາ Maya – ໄລ​ຍະ​ເວ​ລາ Postclassic​` | `ອາລະຍະທຳມາຢາ – ສະໄໝຫຼັງຄລາສສິກ` | Latin `Maya`, `Postclassic`, ZWSP |
| 149 | `Dionysius_Exiguus` | Dionysius Exiguus, inventor of Anno Domini | `Dionysius Exiguus, ຜູ້ປະດິດສ້າງຂອງ Anno Domini` | `ດີໂອນີຊີອຸສ ເອັກຊີກູອຸສ, ຜູ້ຄິດຄົ້ນປີ ຄ.ສ. (Anno Domini)` | Latin `Dionysius Exiguus`, `Anno Domini` |
| 150 | `Umayyad_c` | Umayyad | `Umayyad` | `ລາຊະວົງອຸໄມຢັດ` (or `ອຸໄມຢັດ`) | Completely untranslated |
| 151 | `ur3` | Ur III Dynasty 𒋀𒀕𒆠 | `ລາຊະວົງ Ur III 𒋀𒀕𒆠` | `ລາຊະວົງອູຣ໌ທີ III 𒋀𒀕𒆠` | Latin `Ur` |
| 152 | `hammurabi` | Hammurabi 𒄩𒄠𒈬𒊏𒁉 | `Hammurabi 𒄩𒄠𒈬𒊏𒁉` | `ຮຳມູຣາບີ 𒄩𒄠𒈬𒊏𒁉` | Latin `Hammurabi` |
| 153 | `Al-Khwarizmi` | al-Khwarizmi writes Al-Jabr (Algebra) | `al-Khwarizmi ຂຽນ Al-Jabr (Algebra)` | `ອານ-ຄວາຣິຊມີ ຂຽນໜັງສື ອານ-ຈາບ (ພຶດຊະຄະນິດ)` | Latin names & `Algebra` |
| 154 | `al-azhar` | Al-Azhar University is established in Cairo | `ມະຫາວິທະຍາໄລ Al-Azhar ຖືກສ້າງຕັ້ງຂຶ້ນໃນ Cairo` | `ມະຫາວິທະຍາໄລອານ-ອັສຮາ ຖືກສ້າງຕັ້ງຂຶ້ນທີ່ກຸງໄຄໂຣ` | Latin `Al-Azhar`, `Cairo` |
| 155 | `Ibn-Sina` | Ibn Sina or Avicenna | `Ibn Sina ຫຼື Avicenna` | `ອິບນ໌ ຊີນາ ຫຼື ອາວີເຊນນາ` | Latin names |
| 157 | `430years_c` | 430 years: Exodus 12:41, Galatians 3:17 | `430 ປີ: Exodus 12:41, Galatians 3:17` | `430 ປີ: ອົບພະຍົບ 12:41, ຄາລາເຕຍ 3:17` | Untranslated Bible book names |
| 160 | `xia-dynasty2_c` | Xia dynasty in China | `ລາຊະວົງ Xia ໃນປະເທດຈີນ` | `ລາຊະວົງເຊຍໃນປະເທດຈີນ` | Latin `Xia` |
| 165 | `daniel2_iron_c` | Iron legs from Daniel 2 | `ຂາທາດເຫຼັກຈາກ Daniel 2` | `ຂາເຫຼັກຈາກດານີເອນ 2` | Latin `Daniel`; `ທາດເຫຼັກ` = chemical element Fe |
| 168 | `edo_c` | Edo period in Japan | `ໄລຍະ Edo ໃນຍີ່ປຸ່ນ` | `ສະໄໝເອໂດະໃນປະເທດຍີ່ປຸ່ນ` | Latin `Edo` |
| 172 | `vandals` | Kingdom of the Vandals and Alans 435 – 534 | `ອານາຈັກຂອງ Vandals ແລະ Alans 435 – 534` | `ລາຊະອານາຈັກຂອງຊາວແວນດັລ ແລະ ອາລັນ 435 – 534` | Latin `Vandals`, `Alans` |
| 174 | `francia_c` | Kingdom of the Franks | `ອານາຈັກຂອງ Franks ໄດ້` | `ລາຊະອານາຈັກຂອງຊາວແຟຣັງ` | Latin `Franks` + stray sentence-final `ໄດ້` |
| 177 | `sui_dynasty` | 581-618 Sui dynasty | `581-618 ລາຊະວົງ Sui` | `581-618 ລາຊະວົງສຸຍ` | Latin `Sui` (line 178 already has `ສຸຍ`!) |
| 444 | `Angloamerica_c` | Anglo-America | `Anglo-America` | `ອັງກິດ-ອາເມຣິກາ` | Completely untranslated |
| 450 | `daniel2_6` | Alexander the Great | `Alexander the Great` | `ອາເລັກຊານເດີມະຫາລາດ` | Completely untranslated |
| 451 | `daniel2_7` | conquers Persia | `ເອົາ​ຊະ​ນະ Persia​` | `ພິຊິດເປີເຊຍ` (or `ເອົາຊະນະເປີເຊຍ`) | Latin `Persia`, ZWSP |
| 497 | `Julius` | Julius | `Julius` | `ຈູລຽສ` | Completely untranslated |
| 498 | `Caligula` | Caligula | `Caligula` | `ຄາລີກູລາ` | Completely untranslated |
| 500 | `Galba-Otho-Vitellius` | Galba, Otho and Vitellius (Year of the Four Emperors) | `Galba, Otho ແລະ Vitellius (ປີຂອງສີ່ Emperors)` | `ກາລບາ, ໂອໂທ ແລະ ວິເທລລີອຸສ (ປີແຫ່ງສີ່ຈັກກະພັດ)` | Latin names & `Emperors` |
| 501 | `Vespasian` | Vespasian | `ວີສະປາຊຽນ` | `ເວສປາຊຽນ` | Awkward vowel `ວີ-` ("Veespasian") |
| 503 | `nicaea1` | First Council of Nicaea | `ສະພາທໍາອິດຂອງ Nicaea` | `ສະພາສັງຄາຍະນາແຫ່ງນີເຊຍຄັ້ງທີໜຶ່ງ` | Latin `Nicaea` |
| 504 | `oxyrhynchus` | Oxyrhynchus Papyri | `Oxyrhynchus Papyri` | `ເອກະສານປາປີຣຸສອັອກຊີຣິນຄຸສ` | Completely untranslated |
| 505 | `p52` | Papyrus P52 | `Papyrus P52` | `ປາປີຣຸສ P52` | Latin `Papyrus` (keep `P52`) |
| 507 | `ming-dynasty_c` | Ming dynasty in imperial China | `ລາຊະວົງ Ming ໃນຈັກກະພັດຈີນ` | `ລາຊະວົງໝິງໃນຈັກກະພັດຈີນ` | Latin `Ming` |
| 511 | `western-xia_c` | Western Xia | `ຕາເວັນຕົກ Xia` | `ລາຊະວົງເຊຍຕາເວັນຕົກ` (or `ເຊຍຕາເວັນຕົກ`) | Latin `Xia` + **backwards Lao word order** |
| 512 | `Copernicus` | Nicolaus Copernicus | `Nicolaus Copernicus` | `ນິໂຄລັສ ໂຄເປີນິຄັສ` | Completely untranslated |
| 513 | `Galileo` | Galileo Galilei | `ກາລິເລໂອ ຄາລີເລ` | `ກາລິເລໂອ ກາລິເລອີ` | Inconsistent `ກ` vs `ຄ` and dropped final `-i` |
| 514 | `Newton` | Isaac Newton | `ອີຊາກ ນິວຕັນ` | `ໄອແຊັກ ນິວຕັນ` | Biblical `ອີຊາກ` instead of standard Lao `ໄອແຊັກ ນິວຕັນ` |
| 516 | `western-zhou_c` | Western Zhou | `ຕາເວັນຕົກ Zhou` | `ລາຊະວົງໂຈວຕາເວັນຕົກ` (or `ໂຈວຕາເວັນຕົກ`) | Latin `Zhou` + **backwards Lao word order** |
| 517 | `eastern-zhou_c` | Eastern Zhou | `Zhou ຕາ​ເວັນ​ອອກ​` | `ລາຊະວົງໂຈວຕາເວັນອອກ` (or `ໂຈວຕາເວັນອອກ`) | Latin `Zhou`, ZWSP |
| 518 | `western-han_c` | Western Han | `ຕາເວັນຕົກ Han` | `ລາຊະວົງຮັ້ນຕາເວັນຕົກ` (or `ຮັ້ນຕາເວັນຕົກ`) | Latin `Han` + **backwards Lao word order** |
| 519 | `eastern-han_c` | Eastern Han | `ຕາເວັນອອກ Han` | `ລາຊະວົງຮັ້ນຕາເວັນອອກ` (or `ຮັ້ນຕາເວັນອອກ`) | Latin `Han` + **backwards Lao word order** |
| 524 | `tang-dynasty2_c` | Tang dynasty | `ລາຊະວົງ Tang` | `ລາຊະວົງຖັງ` | Latin `Tang` |
| 525 | `byzantine_empire_c` | Byzantine Empire | `ອານາຈັກ Byzantine` | `ຈັກກະພັດໄບແຊນທາຍ` | Latin `Byzantine`; `ຈັກກະພັດ` = Empire |
| 526 | `ottoman_empire_c` | Ottoman Empire | `ອານາຈັກ Ottoman` | `ຈັກກະພັດອອດໂຕມັນ` | Latin `Ottoman`; `ຈັກກະພັດ` = Empire |
| 527 | `Genghis` | Genghis Khan | `Genghis Khan` | `ເຈງກິສ ຂ່ານ` | Completely untranslated |
| 528 | `inca_empire_c` | Inca empire | `ອານາຈັກ Inca` | `ຈັກກະພັດອິນຄາ` | Latin `Inca`; `ຈັກກະພັດ` = Empire |
| 529 | `gupta_empire_c` | Gupta Empire | `ຈັກກະພັດ Gupta` | `ຈັກກະພັດຄຸບຕະ` | Latin `Gupta` |
| 530 | `Teotihuacan_c` | Teotihuacan | `Teotihuacan` | `ເຕໂອຕີວາກັນ` | Completely untranslated |
| 531 | `Abbasid_c` | Abbasid Caliphate | `Abbasid Caliphate` | `ກາຫຼິບອັບບາຊິດ` | Completely untranslated |
| 533 | `Al-Ghazali` | Al-Ghazali | `Al-Ghazali` | `ອານ-ກາຊາລີ` | Completely untranslated |
| 534 | `wulfila` | Wulfila Bible | `Wulfila ພະຄໍາພີ` | `ຄຳພີໄບເບິນວຸລຟິລາ` (or `ພະຄຳພີວຸລຟິລາ`) | Latin `Wulfila` + backwards Lao word order |
| 537 | `revival_le_dynasty_c` | Trịnh lords and Nguyễn lords | `ເຈົ້ານາຍ Trunh ແລະເຈົ້ານາຍ Nguyễn` | `ຂຸນນາງຈິ້ງ ແລະ ຂຸນນາງຫງວຽນ` (or `ເຈົ້າຈິ້ງ ແລະ ເຈົ້າຫງວຽນ`) | Latin + typo **`Trunh`** for `Trịnh`; `ເຈົ້ານາຍ` = boss |
| 539 | `vandals_c` | Vandals | `Vandals` | `ຊາວແວນດັລ` | Completely untranslated |
| 540 | `lombard_c` | Lombard Kingdom | `ອານາຈັກ Lombard` | `ລາຊະອານາຈັກລອມບາດ` | Latin `Lombard` |

*(Optional: L502 `covid19` `COVID-19` → `ໂຄວິດ-19`, though `COVID-19` is also widely used in Lao; L95 `king_north5` `w20 ພຶດສະພາ` keeps JW publication code `w20` or can be `ຫສ 20 ພຶດສະພາ`.)*

---

### 3B. Untranslated Latin Biblical Names (`bible`, `A6-A`, `A6-B`)

| Line | Key | English | Current `text` | Proposed Fix |
|---:|---|---|---|---|
| 195 | `Peleg` | Peleg | `Pleg` *(also misspelled!)* | `ເປເລັກ` |
| 197 | `Serug` | Serug | `Serug` | `ເຊຣຸກ` |
| 214 | `Elon` | Elon | `Elon` | `ເອໂລນ` |
| 215 | `Abdon` | Abdon | `Abdon` | `ອັບໂດນ` |
| 222 | `Ruth` | Ruth | `Ruth` | `ຣູດ` (or `ນາງຣູດ`) |
| 229 | `caleb2` | Caleb | `Caleb` | `ຄາເລັບ` |
| 230 | `Augustus` | Augustus | `Augustus` | `ອອກກຸສຕຸສ` |
| 232 | `Claudius` | Claudius | `Claudius` | `ຄລໍດີອຸສ` |
| 252 | `Zilpah` | Zilpah | `Zilpah` | `ຊິນປາ` |
| 264 | `Ephraim` | and Ephraim) | `ແລະ Ephraim)` | `ແລະ ເອຟຣາອິມ)` |
| 270 | `Milcah1` | Uz, Buz, Kemuel, | `Uz, Buz, Kemuel,` | `ອຸດ, ບຸດ, ເຄມູເອນ,` |
| 271 | `Milcah2` | Chesed, Hazo, | `Chesed, Hazo,` | `ເຄເຊັດ, ຮາໂຊ,` |
| 272 | `Milcah3` | Pildash, Jidlaph | `Pildash, Jidlaph` | `ປິນດັດ, ຢິດລັບ` |
| 279 | `Reuel` | Reuel | `Reuel` | `ເຣອູເອນ` |
| 289 | `Kenaz` | Kenaz | `Kenaz` | `ເຄນັດ` |
| 296 | `Nebaioth` | Nebaioth | `Nebaioth` | `ເນບາໂຢດ` |
| 299 | `Adbeel_Mibsam` | Adbeel, Mibsam | `Adbeel, Mibsam` | `ອັດເບເອນ, ມິບຊຳ` |
| 300 | `Dumah_Massa` | Dumah, Massa | `Dumah, Massa` | `ດູມາ, ມັດຊາ` |
| 303 | `Jetur` | Jetur | `Jetur` | `ເຢທູ` |
| 306 | `Keturah` | Keturah | `Keturah` | `ເຄທູຣາ` |
| 311 | `Ishbak` | Ishbak | `Ishbak` | `ອິດສະບັກ` |
| 315 | `Ham` | Ham | `Ham` | `ຮາມ` |
| 319 | `Jebusite` | Jebusite | `Jebusite` | `ຊາວເຢບຸດ` |
| 320 | `Amorite` | Amorite | `Amorite` | `ຊາວອາໂມຣີ` |
| 321 | `Girgashite` | Girgashite | `Girgashite` | `ຊາວກີກາຊີ` |
| 322 | `Hivite` | Hivite | `Hivite` | `ຊາວຮີວີ` |
| 323 | `Arkite` | Arkite | `Arkite` | `ຊາວອາຄີ` |
| 324 | `Sinite` | Sinite | `Sinite` | `ຊາວຊີນີ` |
| 325 | `Arvadite` | Arvadite | `Arvadite` | `ຊາວອາວາດີ` |
| 328 | `Cush` | Cush | `Cush` | `ຄູດ` |
| 330 | `Mizraim` | Mizraim | `Mizraim` | `ມິດສະຣາອິມ` |
| 331 | `Casluh` | Casluh | `Casluh` | `ຄັດສະລູຮິມ` (or `ຄັດສະລູ`) |
| 338 | `Almodad` | Almodad | `Almodad` | `ອັນໂມດັດ` |
| 339 | `Sheleph` | Sheleph | `Sheleph` | `ເຊເລັບ` |
| 343 | `Uzal` | Uzal | `Uzal` | `ອູຊານ` |
| 344 | `Diklah_Obal` | Diklah, Obal | `Diklah, Obal` | `ດິກລາ, ໂອບານ` |
| 365 | `Judith` | Judith? | `Judith?` | `ຢູດິດ?` |
| 376 | `Jubal` | Jubal | `Jubal` | `ຢູບານ` |
| 377 | `Zillah` | Zillah | `Zillah` | `ຊິນລາ` |
| 378 | `Tubal-cain` | Tubal-cain | `Tubal-cain` | `ທູບານ-ກາອິນ` (or `ທູບານ-ຄາອິນ`) |
| 395 | `OmriTibni` | Omri and Tibni together | `Omri ແລະ Tibni ຮ່ວມກັນ` | `ອອມຣີ ແລະ ທິບນີ ຮ່ວມກັນ` |
| 420 | `Schallum` | Schallum | `Schallum` | `ຊັນລູມ` |

---

## 4. Garbled / Mistransliterated Biblical Names, Books & Footnotes

| Line | Key | English | Current `text` | Proposed Fix | Issue |
|---:|---|---|---|---|---|
| 22 | `timespan_judges2` | Time of the judges | `ເວລາຂອງຜູ້ພິພາກສາ` | `ສະໄໝຂອງພວກຜູ້ວິນິດໄສ` | Secular court judge (`ຜູ້ພິພາກສາ`) vs biblical Judges (`ຜູ້ວິນິດໄສ`) |
| 23 | `temple2` | 479 years until the temple construction – 1 Kings 6:1 | `479 ປີ​ຈົນ​ກວ່າ​ການ​ສ້າງ​ພຣະ​ວິຫານ—1 ກະສັດ 6:1` | `479 ປີ ຈົນເຖິງການກໍ່ສ້າງວິຫານ – 1 ກະສັດ 6:1` | `ຈົນກວ່າ` (conditional) → `ຈົນເຖິງ` (temporal); `ພຣະ` → `ວິຫານ` |
| 24 | `69weeks2` | 69 weeks to the Messiah – Daniel 9:25 | `69 ອາທິດ​ຕໍ່​ພຣະ​ເມ​ຊີ​ອາ—ດານຽນ 9:25` | `69 ອາທິດ ຈົນເຖິງພະເມຊີອາ – ດານີເອນ 9:25` | `ຕໍ່` ("per/against") → `ຈົນເຖິງ` ("to/until"); `ພຣະ` → `ພະ`; `ດານຽນ` → `ດານີເອນ` |
| 27 | `exile` | 607 to 537 B.C.E. – 70 years (Jeremiah 25:11) | `607 ຫາ 537 ກ່ອນ ຄ.ສ. — 70 ປີ (ເຢ​ເລ​ມີ 25:11)` | `607 ຫາ 537 ກ່ອນ ຄ.ສ. – 70 ປີ (ເຢເຣມີຢາ 25:11)` | `ເຢເລມີ` inconsistent with L430 `ເຢເຣມີຢາ` |
| 44 | `event_destruction_samaria` | Destruction of Samaria 740 B.C.E. by Assyria | `ການທໍາລາຍຊາມາເລຍ 740 ກ່ອນ ຄ.ສ. ໂດຍ ອັດ ຊີ ເຣຍ` | `ການທຳລາຍເມືອງຊາມາເຣຍ 740 ກ່ອນ ຄ.ສ. ໂດຍອັດຊີເຣຍ` | Broken spacing `ອັດ ຊີ ເຣຍ` |
| 131 | `siloam-tunnel` | Hezekiah extends Siloam tunnel | `ເອເຊເກຍເຊຂະຫຍາຍອຸໂມງສີໂລອາມ` | `ເຮເຊກີຢາຂະຫຍາຍອຸໂມງຊີໂລອາມ` | Garbled name `ເອເຊເກຍເຊ` for Hezekiah |
| 184 | `Kenan` | Kenan (Cainan) | `ເຄນານ (ເຄນານ)` | `ເຄນານ (ໄຄນານ)` | Both variants collapsed to identical `ເຄນານ` |
| 192 | `Arpachshad` | Arpachshad | `ອາ​ປາ​ຊ​ຊາດ` | `ອາປັກຊັດ` (or `ອາປາກຊາດ`) | ZWSP + awkward double `ຊ` |
| 194 | `Eber` | Eber | `ອີເບີ` | `ເອເບີ` | English vowel pronunciation ("Ee-ber") |
| 196 | `Reu` | Reu | `ຣູ` | `ເຣອູ` | Collapsed to 1 syllable ("Ru") |
| 203 | `Joseph` | Joseph | `ໂຈເຊັບ` | `ໂຢເຊັບ` | English J (`ໂຈ-`) inconsistent with L82/L162 (`ໂຢເຊບ`/`ໂຢເຊັບ`) |
| 212 | `Jephthah` | Jephthah | `ເຢບເທ` | `ເຢັບທາ` | Wrong final vowel `-ເທ` |
| 216 | `Samson` | Samson | `ແຊມຊັນ` | `ຊຳໂຊນ` | English pronunciation vs Lao Bible `ຊຳໂຊນ` |
| 218 | `Saul` | Saul *(1 Samuel 9:2)* | `ໂຊໂລ` | `ຊາອູນ` | `ໂຊໂລ` is NT Greek *Saulos* (Paul); King Saul is `ຊາອູນ` |
| 231 | `Tiberius` | Tiberius | `ທິເບຣີສ` | `ຕີເບຣີອຸສ` | Dropped `-u-` syllable |
| 234 | `jehoiada` | Jehoiada | `ເຢໂຮຍອາດາ` | `ເຢໂຮຢາດາ` | Garbled `ຍອາ` cluster instead of `ຢາ` |
| 235 | `Haggai` | Haggai | `ແຮກກີ` | `ຮັກກາຍ` | Google Translate "Haggy" |
| 242 | `Reumah` | Reumah | `ຣູມາ` | `ເຣອູມາ` | Dropped first vowel |
| 266 | `Dan` | Dan | `ແດນ` | `ດານ` | English vowel (`ແດນ` = border/territory) vs Lao Bible `ດານ` |
| 278 | `Basemath` | Basemath | `ເບສມາດ` | `ບາເຊມັດ` | English pronunciation ("Base-math") |
| 286 | `Teman` | Teman | `ເຕແມນ` | `ເທມານ` | English vowel (`-ແມນ`), inconsistent with L361 `ເຕມານ`/`ເທມານ` |
| 291 | `Korah_Gatam` | Korah, Gatam | `ໂຄຣາ, ກາດມ` | `ໂຄຣາ, ກາທຳ` (or `ໂຄຣາ, ກາຕາມ`) | Typo `ກາດມ` (missing vowel between `ດ` and `ມ`!) |
| 294 | `Jeush` | Jeush | `ເຢຊ` | `ເຢອຸດ` | Missing `-u-` vowel! |
| 295 | `Jalam` | Jalam | `ຈາລາມ` | `ຢາລຳ` (or `ຢາລາມ`) | English J (`ຈ`) instead of Hebrew/Lao Bible `ຢ` |
| 301 | `Hadad` | Hadad | `ຮາດ` | `ຮາດັດ` (or `ຮາດາດ`) | Dropped second syllable ("Had") |
| 308 | `Jokshan` | Jokshan | `ໂຈຊານ` | `ໂຢກຊານ` | Dropped `k` + English J |
| 326 | `Zemarite` | Zemarite | `ເຊມາຣີດ` | `ຊາວເຊມາຣີ` | Missing `ຊາວ` tribal prefix |
| 327 | `Hamathite` | Hamathite | `ຮາມາທິ` | `ຊາວຮາມັດ` | Missing `ຊາວ` tribal prefix |
| 333 | `Asshur` | Asshur | `ແອສເຊີ` | `ອັດຊູ` | Reads like "Asher" instead of Asshur |
| 337 | `Joktan` | Joktan | `ໂຈຕັນ` | `ໂຢກທານ` (or `ໂຢກຕານ`) | Dropped `k` + English J |
| 340 | `Hazarmaveth` | Hazarmaveth | `ຮາຊາມາເຣັດ` | `ຮາຊາມາເວັດ` | Typo **`ຣ`** instead of **`ວ`** (`v`) |
| 351 | `Aram_fn` | 3) Arameans: Hosea 12:12 | `3) ອາຣາມ: ໂຮເສອາ 12:12` | `3) ຊາວອາຣາມ: ໂຮເຊອາ 12:12` | Missing `ຊາວ`; `ໂຮເສອາ` → `ໂຮເຊອາ` |
| 352 | `Elam_fn` | 4) Elamites: Ezra 4:9 | `4) ເອລາມີ: ເອຊະຣາ 4:9` | `4) ຊາວເອລາມ: ເອສະຣາ 4:9` | Awkward `ເອລາມີ` |
| 353 | `Asshur_fn` | 5) Assyrians: Ezekiel 27:23 | `5) ອັດຊີເຣຍ: ເອເຊກຽນ 27:23` | `5) ຊາວອັດຊີເຣຍ: ເອເຊກຽນ 27:23` | Missing `ຊາວ` |
| 354 | `Casluh_fn` | 6) Philistines: 1 Chronicles 1:12 | `6) ຟີລິດສະຕິນ: 1 ຂ່າວຄາວ 1:12` | `6) ຊາວຟີລິດສະຕິນ: 1 ຂ່າວຄາວ 1:12` | Missing `ຊາວ` |
| 355 | `Cush_fn` | 7) Ethiopian [Cushite]: 2 Kings 19:9 | `7) ເອ​ທິ​ໂອ​ເປຍ [ກູ​ຊີ]: 2 ກະສັດ 19:9` | `7) ຊາວເອທິໂອເປຍ [ຊາວຄູດ]: 2 ກະສັດ 19:9` | Missing `ຊາວ`, ZWSP, `ກູຊີ` → `ຊາວຄູດ` |
| 356 | `Edom_fn` | 8) Edomites: Numbers 20:14-17 | `8) ເອໂດມ: ຈົດເຊັນບັນຊີ 20:14-17` | `8) ຊາວເອໂດມ: ຈົດເຊັນບັນຊີ 20:14-17` | Missing `ຊາວ` |
| 357 | `Moab_fn` | 9) Moabites: Deuteronomy 23:3, 4 | `9) ໂມອາບ: ພຣະບັນຍັດສອງ 23:3, 4` | `9) ຊາວໂມອາບ: ພະບັນຍັດ 23:3, 4` | `ພຣະບັນຍັດສອງ` (calque!) → `ພະບັນຍັດ`; missing `ຊາວ` |
| 359 | `Midian_fn` | 11) Midianites: Numbers 31:2, 3 | `11) ມີເດຍ: ຈົດເຊັນບັນຊີ 31:2, 3` | `11) ຊາວມີດຽນ: ຈົດເຊັນບັນຊີ 31:2, 3` | `ມີເດຍ` ("Media"!) → `ຊາວມີດຽນ` |
| 360 | `Amalek_fn` | 12) Amalekites: 1 Samuel 15:2 | `12) ຊາວ​ອາມາລີ: 1 ຊາມູເອນ 15:2` | `12) ຊາວອາມາເລັກ: 1 ຊາມູເອນ 15:2` | Dropped `-k` ("Amali"!) |
| 362 | `Sidon_fn` | 14) Sidonians: Zechariah 9:2 | `14) ຊີໂດເນຍ: ຊາກາຣີຢາ 9:2` | `14) ຊາວຊີໂດນ: ຊາກາຣີຢາ 9:2` | English `-ian` transliterated as `ຊີໂດເນຍ` |
| 363 | `Heth_fn` | 15) Hittites: Genesis 15:20 | `15) ຊາວຮິດຕີ: ຕົ້ນເດີມ 15:20` | `15) ຊາວຮິດຕີ: ປະຖົມມະການ 15:20` | **`ຕົ້ນເດີມ`** ("origin") instead of Genesis `ປະຖົມມະການ`! |
| 364 | `Jebusite_fn` | 16) Jebusites: Joshua 15:63 | `16) ເຢບຸດ: ໂຢຊວຍ 15:63` | `16) ຊາວເຢບຸດ: ໂຢຊວຍ 15:63` | Missing `ຊາວ` |
| 366 | `Lud_fn` | 17) Lydians: 1 Chronicles 1:17 | `17) ລີດຽນ: 1 ຂ່າວຄາວ 1:17` | `17) ຊາວລີເດຍ: 1 ຂ່າວຄາວ 1:17` | Missing `ຊາວ` |
| 367 | `Ishmael_fn` | 18) Ishmaelites: Genesis 37:27 | `18) ອິດຊະມາເອນ: ຕົ້ນເດີມ 37:27` | `18) ຊາວອິດຊະມາເອນ: ປະຖົມມະການ 37:27` | **`ຕົ້ນເດີມ`** instead of `ປະຖົມມະການ`; missing `ຊາວ` |
| 368 | `Amorite_fn` | 19) Amorites: Judges 6:10 | `19) ອາໂມຣີດ: ຜູ້ຕັດສິນ 6:10` | `19) ຊາວອາໂມຣີ: ຜູ້ວິນິດໄສ 6:10` | `ຜູ້ຕັດສິນ` ("referee") → `ຜູ້ວິນິດໄສ` (Judges); missing `ຊາວ` |
| 369 | `Hivite_fn` | 20) Hivites [Gibeon]: Joshua 9:3, 7 | `20) ຮີວີ [ກີເບໂອນ]: ໂຢຊວຍ 9:3, 7` | `20) ຊາວຮີວີ [ກີເບໂອນ]: ໂຢຊວຍ 9:3, 7` | Missing `ຊາວ` |
| 371 | `Abel` | Abel | `ອາເບວ` | `ອາເບນ` | English pronunciation ("Ay-bel") vs Lao Bible `ອາເບນ` |
| 372 | `Irad` | Irad | `ໄອຣາດ` | `ອີຣາດ` | English pronunciation ("Eye-rad") |
| 375 | `Jabal` | Jabal | `ຈາບານ` | `ຢາບານ` | English J (`ຈ`) instead of `ຢ` |
| 381 | `Abijah` | Abijah (Abijam) | `ອາບີຢາ (ອາບີຢາ)` | `ອາບີຢາ (ອາບີຢຳ)` (or `ອາບີຢາ (ອາບີຢາມ)`) | Both variants collapsed to identical `ອາບີຢາ` |
| 392 | `Baasha` | Baasha | `ບາຊາ` | `ບາອາຊາ` | Dropped `-a-` syllable |
| 411 | `Hezekiah` | Hezekiah | `ເອເຊເກຍເຊ` | `ເຮເຊກີຢາ` | Garbled Google Translate name |
| 416 | `Jehoiakim` | Jehoiakim | `ເຢໂຮຍອາກິມ` | `ເຢໂຮຢາຄິມ` (or `ເຢໂຮຢາກິມ`) | Garbled `ຍອາ` cluster (compare L417 `ເຢໂຮຢາກິນ`) |

---

## 5. Minor Polish, Formatting & Zero-Width Space (`\u200b`) Cleanup

1. **Strip `\u200b` (Zero-Width Space) from all 67 affected rows**: Google Translate inserts invisible `\u200b` characters between Lao syllables/words (e.g., lines `15, 20, 23–27, 29, 36, 39–41, 43, 45–49, 53, 55, 57–59, 65–68, 70, 74, 80, 82–85, 87, 96, 101, 134, 136–141, 147, 158–159, 162, 164, 179, 192, 236, 349–350, 355, 358, 360–361, 449, 451–452, 517`, plus deprecated rows). Removing `\u200b` makes strings consistent with the rest of the file and avoids NotoLao/PDF rendering artifacts.
2. **Minor polish items** (not strictly broken, worth cleaning up in the same pass):
   - **L28 `exile2`**: `ເນລະເທດ` (verb) → `ການເນລະເທດ` (noun "Exile").
   - **L66 `jehovahs_witnesses`**: `ເອຊາອີ` → `ເອຊາຢາ` (consistent with L426 `ເອຊາຢາ`).
   - **L68 `new_world_translation1`** & **L69 `new_world_translation2`**: Drop relative-clause fragment `ທີ່...` so they read as clean complete statements; use `ດິຈິຕອນ` / `ອອນລາຍ`.
   - **L143 `khmer_empire_c`**, **L145 `mongol_empire`**, **L538 `seljuk_empire_c`**: Use `ຈັກກະພັດ` ("Empire") consistently instead of `ອານາຈັກ` ("Kingdom").
   - **L180 `timeline_created`**: `ໄລຍະເວລານີ້ຖືກສ້າງຂື້ນ...` → `ເສັ້ນເວລານີ້ຖືກສ້າງຂຶ້ນ...` (`ໄລຍະເວລາ` = duration, not timeline; `ຂື້ນ` is a misspelling of `ຂຶ້ນ`).
   - **L396 `Omri`** (`ໂອມຣີ (ຄົນດຽວ)`) & **L402 `Jehoash2`** (`ໂຢອາດ (ຜູ້ດຽວ)`): Optionally use royal classifier `ອົງດຽວ` (`ອອມຣີ (ອົງດຽວ)`, `ໂຢອາດ (ອົງດຽວ)`).
   - **L442 `Greece_c`**: `ປະເທດເກຣັກ` → `ເກຣັກ` (or `ກຣີກ`) to match `ບາບີໂລນ`, `ເມໂດ-ເປີເຊຍ`, `ໂຣມ` (without modern `ປະເທດ` prefix).
   - **L443 `Rome_c`**: `ໂລມ` → `ໂຣມ` (consistent with `ໂຣມັນ`).
3. **Deprecated rows (L541–L573)**: Contains additional untranslated Latin names (`Terah`, `Gatam`, `Adbeel`, `Massa`, `Xia`) and `ພຣະບັນຍັດສອງ` / `ຊາວອາມາລີ` / `ຄ.`, left untouched unless you also want deprecated rows cleaned up.
