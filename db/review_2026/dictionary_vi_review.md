# Audit & Proposed Fixes for `db/dictionary_vi.csv` (Branch `6.12`)

## Applied Status (2026-12-01, branch `6.12`)
- **Applied:** 80 active rows updated in `text` column; `deprecated` rows and intentional compact layout abbreviations (`N. Đ.`, `TQ`, `n. Vandal`, `CH-ĐG`, `Umayyad`) untouched.
- **Confirmed conventions:**
  - Replaced English `c.` with full Vietnamese `khoảng` and verse markers `(v...)` with `(câu ...)`.
  - Standardized German/Latin philosopher names (`Aristoteles`, `Ptolemaeus`, `Platon`) to standard Vietnamese/English `Aristotle`, `Ptolemy`, `Plato`.
  - Kept `Umayyad` compact in `Umayyad_c`.
  - Standardized to **JW Vietnamese NWT** (`Kinh Thánh`, `Khải huyền`, `Thi thiên`, `Dân số`, `Phục truyền luật lệ`, `1 Sử ký`, `Đấng Ki-tô`, `cắt bì`, `đám đông lớn`, `Sin-vanh`, `A-cha`).

---

## Summary of Findings

Unlike Lao, [dictionary_vi.csv](../dictionary_vi.csv) has already received substantial human review (**473 of 512** active translatable rows are marked `checked=True`, with `0` zero-width spaces and intact authentic Vietnamese Bible names like `Cham`, `Ê-lát`, `Xim-ram`, `Dích-bác`, `A-su-rơ`, `Điệt-la`).

However, a full line-by-line audit still uncovered **~65 active rows** with genuine bugs, Google Translate artifacts, copy-paste errors, untranslated English/Latin tokens, and JW Vietnamese NWT inconsistencies:

| Issue Category | Affected Active Rows | Examples |
|---|---:|---|
| **Critical factual & copy-paste bugs** | 2 | `Ammon_fn` (L358) has **`Edom_fn` copy-pasted** (`10) Người Ê-đôm: Dân số ký 20:14-17` instead of Ammonites / Joshua 12:2); `Ahaz` (L410) says **`A-cha-xia`** (Ahaziah!) instead of **`A-cha`** |
| **Severe Google Translate blunders** | 9 | `jesus_service`: `executed` → **`được thực hiện`** ("carried out [a task]"); `circumcision`: clinical **`cắt bao quy đầu`** instead of biblical `cắt bì` + English `Antioch`/`Jerusalem`; `ransom`: `“hy sinh để chấm dứt”`; `columbus`: **`tiền Colombia`** (the country!); `buddha2`: **`Đức Phật thay thế`** ("replacement Buddha"!); `lachish_letters`: **`Chữ Lachish`** ("alphabet characters"); `maya_calendar`: broken lowercase fragment; `Dionysius_Exiguus`: awkward `nhà phát minh của Anno Domini`; `pdf_subject`: truncated |
| **Untranslated English/foreign tokens** | 9 | `690-705 Wu Zhou` → `690-705 Võ Chu`; `Ur III Dynasty` → `Triều đại Ur III`; `Chân sắt từ Daniel 2` → `Đa-ni-ên 2`; `Meiji` → `Minh Trị`; `Umayyad` → `Nhà Umayyad`; `(v5)/(v10)/(v11, 12)...` English verse markers in L86, L88, L92; `Silvanus` → `Sin-vanh`; German/Latin `Aristoteles`/`Ptolemaeus`/`Platon` |
| **English `c.` ("circa") left untranslated** | 28 | `c.` (and `c 100` missing period in L108) instead of Vietnamese `k.` or `khoảng` (whereas L130 & L159 already use `khoảng`) |
| **Typos, dropped words, NWT consistency & formatting** | ~25 | `1 Sư Ký` → `1 Sử ký` (L354); `Đấng Ki tô` → `Đấng Ki-tô` (L96); `Ngày cuối cùng` → `Những ngày sau cùng` (L97); dropped `"from the 4th century"` (L62); dropped `"lớn"` in `đám đông lớn` (L141); missing `CN` after `1914` (L49); `Vương quốc` vs `Nước Đức Chúa Trời`; `Ai-Cập` → `Ai Cập`; `Ba-by-lon` → `Ba-by-lôn`; `kinh thánh` → `Kinh Thánh`; NFD `Bắc` → NFC `Bắc` (L93); stray spaces (L29, L470); missing comma (L271) |

---

## 1. Critical Factual & Copy-Paste Bugs

| Line | Key | English | Current `text` | Proposed Fix | Issue |
|---:|---|---|---|---|---|
| 358 | `Ammon_fn` | 10) Ammonites: Joshua 12:2 | `10) Người Ê-đôm: Dân số ký 20:14-17` | `10) Dân Am-môn: Giô-suê 12:2` | **Copy-paste bug** from `Edom_fn` (L356)! (Deprecated L567 had the right wording `Dân Am-môn: Giô-suê 12:2`.) |
| 410 | `Ahaz` | Ahaz | `A-cha-xia` | `A-cha` | **Wrong king!** `A-cha-xia` is Ahaziah (L385); King Ahaz is `A-cha` in JW Vietnamese NWT. |

---

## 2. Severe Google Translate Blunders & Awkward Calques

| Line | Key | English | Current `text` | Proposed Fix | Issue |
|---:|---|---|---|---|---|
| 4 | `pdf_subject` | Timeline of human history from 4000 BCE to present | `Dòng thời gian của loài người` | `Dòng thời gian lịch sử nhân loại từ năm 4000 TCN đến nay` | Truncated (missing "history from 4000 BCE to present") |
| 22 | `timespan_judges2` | Time of the judges | `Thời gian của Quan xét` | `Thời kỳ các Quan xét` | Literal Google Translate ("time of Judge"); natural Vietnamese is `Thời kỳ các Quan xét` |
| 23 | `temple2` | 479 years until the temple construction – 1 Kings 6:1 | `479 năm mới xây dựng đền – 1 Các vua 6:1` | `479 năm cho đến khi xây dựng đền thờ – 1 Các vua 6:1` | `đền` (shrine) → `đền thờ` (temple); awkward `mới xây dựng` |
| 25 | `jesus_service` | 3.5 years of Jesus service, executed Nisan 14th, 33 C.E. | `3,5 năm phục vụ Giê-su, được thực hiện 14 Ni-san 33 CN` | `3,5 năm thánh chức của Chúa Giê-su, bị xử tử ngày 14 Ni-san năm 33 CN` | **`được thực hiện`** means "implemented/carried out" (Google Translate of "executed"!); `phục vụ Giê-su` reads "serving Jesus" |
| 36 | `circumcision` | Circumcision issue at Antioch, conference in Jerusalem c. 49 C.E. | `Vấn đề cắt bao quy đầu tại Antioch, hội nghị ở Jerusalem c. 49 CN` | `Vấn đề cắt bì tại An-ti-ốt, hội nghị ở Giê-ru-sa-lem khoảng 49 CN` | Clinical **`cắt bao quy đầu`** instead of biblical **`cắt bì`**; untranslated `Antioch`, `Jerusalem`, `c.` |
| 48 | `event_destruction_jerusalem2` | Destruction of Jerusalem 70 C.E. by Rome under Titus | `Sự phá hủy thành Giê-ru-sa-lem vào năm 70 CN bởi La Mã dưới thời Titus` | `Giê-ru-sa-lem bị La Mã dưới quyền Titus hủy diệt năm 70 CN` | `dưới thời Titus` implies Titus was emperor in 70 CE (Vespasian was emperor; Titus commanded the siege) |
| 58 | `ransom` | Middle of week “sacrifice to cease” Daniel 9:27 | `Giữa tuần “hy sinh để chấm dứt” Đa-ni-ên 9:27` | `Giữa tuần lễ “vật tế lễ phải chấm dứt” Đa-ni-ên 9:27` | Literal Google Translate: "self-sacrifice in order to end" |
| 60 | `columbus` | End of the pre-columbian period in the Americas 1492 | `Kết thúc thời kỳ tiền Colombia ở châu Mỹ 1492` | `Kết thúc thời kỳ tiền Columbus ở châu Mỹ 1492` | **`tiền Colombia`** = pre-Colombia (the country!), not pre-Columbian (`tiền Columbus`) |
| 76 | `buddha2` | Buddha alternatively c. 480-400 B.C.E. | `Đức Phật thay thế c. 480-400 TCN` | `Đức Phật (niên đại khác) khoảng 480-400 TCN` | **`Đức Phật thay thế`** means **"replacement/substitute Buddha"**! |
| 114 | `lachish_letters` | Lachish letters c. 590 B.C.E. | `Chữ Lachish c. 590 TCN` | `Các bức thư Lachish khoảng 590 TCN` | **`Chữ`** means "alphabet/script", not letters/correspondence (`Các bức thư` / `Thư`) |
| 148 | `Teotihuacan` | Largest city in the Americas, pyramids build c. 200 C.E. | `Thành phố lớn nhất châu Mỹ, xây dựng kim tự tháp c. 200 CN` | `Thành phố lớn nhất châu Mỹ, các kim tự tháp được xây dựng khoảng 200 CN` | Active verb instead of passive + English `c.` |
| 149 | `Dionysius_Exiguus` | Dionysius Exiguus, inventor of Anno Domini | `Dionysius Exiguus, nhà phát minh của Anno Domini` | `Dionysius Exiguus, người khởi xướng cách tính Công Nguyên (Anno Domini)` | Awkward literal `nhà phát minh của Anno Domini` |
| 158 | `maya_calendar` | Calculated beginning of Maya calendar August 11, 3114 B.C.E. | `tính ngày bắt đầu của lịch Maya là ngày 11 tháng 8 năm 3114 TCN.` | `Khởi điểm được tính toán của lịch Maya: ngày 11 tháng 8 năm 3114 TCN` | Lowercase verb fragment + stray trailing period |

---

## 3. Untranslated English / Foreign Tokens & Verse/Circa Markers

### 3A. Untranslated Words, Names & Verse Abbreviations

| Line | Key | English | Current `text` | Proposed Fix | Issue |
|---:|---|---|---|---|---|
| 37 | `missionary2` | Second Missionary Journey c. 49-52 C.E with Silas (Silvanus) | `Chuyến hành trình truyền giáo thứ hai của Phao-lô c. 49-52 CN với Si-la (Silvanus)` | `Chuyến hành trình truyền giáo thứ hai của Phao-lô khoảng 49-52 CN với Si-la (Sin-vanh)` | Untranslated `Silvanus` (JW Vietnamese NWT uses `Sin-vanh`) + `c.` |
| 44 | `event_destruction_samaria` | Destruction of Samaria 740 B.C.E. by Assyria | `Sự hủy diệt Sa-ma-ri 740 TCN bởi người Assyria` | `Sa-ma-ri bị A-si-ri hủy diệt năm 740 TCN` | English `Assyria` → JW Vietnamese `A-si-ri` (optional if you prefer keeping `Assyria`) |
| 86 | `king_north` | Seleucus I Nicator (v5) Syria to Antiochus III (v10) and Seleucus IV (v18, 19) down to Octavian (v20) and Tiberius (v21-24) | `Seleukos I Nicator (v5) Syria đến Antiochus III (v10) và Seleukos IV (v18, 19) xuống Octavian (v20) và Tiberius (v21-24)` | `Seleucus I Nicator (câu 5) Syria đến Antiochus III (câu 10) và Seleucus IV (câu 18, 19) cho đến Octavian (câu 20) và Tiberius (câu 21-24)` | English `(v5)`...; literal `xuống Octavian`; mixed Greek `Seleukos` with Latin `Antiochus` |
| 88 | `king_south` | Ptolemy I, II, III, IV (v11, 12), V (v15, 16) to the battle Actium 31 B.C.E. | `Ptolemy I, II, III, IV (v11, 12), V (v15, 16) tới Trận Actium 31 TCN` | `Ptolemy I, II, III, IV (câu 11, 12), V (câu 15, 16) cho đến Trận Actium 31 TCN` | English `(v11, 12)`, `(v15, 16)` |
| 92 | `king_north2` | Germany with Emperor William I 1871 (v28), 1914 (v29), 1935 (v30b), 1939 (v31a) | `Đức với Hoàng đế William I 1871 (v28), 1914 (v29), 1935 (v30b), 1939 (v31a)` | `Đức dưới thời Hoàng đế William I 1871 (câu 28), 1914 (câu 29), 1935 (câu 30b), 1939 (câu 31a)` | English `(v28)`...; literal `với` ("with") |
| 127 | `wu-zhou` | 690-705 Wu Zhou | `690-705 Wu Zhou` | `690-705 Võ Chu` | Untranslated `Wu Zhou` (note: Google's `Ngô Chu` is wrong — Wu Zetian's dynasty is `Võ Chu`!) |
| 150 | `Umayyad_c` | Umayyad | `Umayyad` | *(kept `Umayyad` — tight box)* | Compact box layout |
| 151 | `ur3` | Ur III Dynasty 𒋀𒀕𒆠 | `Ur III Dynasty 𒋀𒀕𒆠` | `Triều đại Ur III 𒋀𒀕𒆠` | Untranslated `Dynasty` |
| 165 | `daniel2_iron_c` | Iron legs from Daniel 2 | `Chân sắt từ Daniel 2` | `Chân sắt từ Đa-ni-ên 2` | Untranslated `Daniel` (L163–164 use `Đa-ni-ên 11`) |
| 169 | `meiji_c` | Meiji | `Meiji` | `Minh Trị` | Standard Vietnamese name for the Meiji period |
| 173 | `francia` | c. 481/509 – 843, Merovingian till 751, then Carolingian | `c. 481/509 – 843, Vương triều Meroving đến 751, sau đó là Carolingian` | `khoảng 481/509 – 843, triều Merovingian đến 751, sau đó là Carolingian` | `c.` + inconsistent `Meroving` vs `Carolingian` |

*(Optional secular Greek names in L107/108/110: German/Latin `Aristoteles`, `Ptolemaeus`, `Platon` → standard Vietnamese `Aristotle`, `Ptolemy`, `Plato`, matching `Herodotus`, `Pythagoras`, `Socrates`, `Josephus`, `Cicero`, `Alexander`.)*

### 3B. English `c.` ("circa") → Vietnamese `k.` (compact) or `khoảng`

28 active rows currently leave Latin/English `c.` (and L108 has `c 100` missing the period):
- Lines: `35, 36, 37, 38, 39, 40, 41, 51, 75, 76, 77, 78, 106, 108, 109, 110, 111, 112, 114, 115, 116, 120, 121, 148, 166, 171, 173` (plus L159 uses verbose `khoảng năm 2070 – khoảng năm 1600 trước Công nguyên` instead of `khoảng 2070 – khoảng 1600 TCN` or `khoảng 2070 – khoảng 1600 TCN`).
- Compact `k.` (e.g., `khoảng 47-48 CN`, `khoảng 1600-1046 TCN`) keeps timeline labels tight, matching `gemini`'s convention (`k.`).

---

## 4. Typos, Dropped Words & JW Vietnamese NWT Consistency

| Line | Key | English | Current `text` | Proposed Fix | Issue |
|---:|---|---|---|---|---|
| 15 | `69weeks` | Jesus baptized autumn 29 C.E. | `Giê-su báp-têm mùa thu 29 CN` | `Chúa Giê-su chịu phép báp-têm mùa thu 29 CN` | Missing honorific `Chúa` (used in L26, L57) and verb (`chịu phép` / `làm`) |
| 27 | `exile` | 607 to 537 B.C.E. – 70 years (Jeremiah 25:11) | `70 năm Dân Y-sơ-ra-ên bị lưu đày tại Ba-by-lon (607 - 537 TCN) (Giê-rê-mi 25:11)` | `70 năm dân Y-sơ-ra-ên bị lưu đày tại Ba-by-lôn (607–537 TCN) (Giê-rê-mi 25:11)` | `Ba-by-lon` → `Ba-by-lôn` (consistent with L45, L134, L440, L447); `Dân` → `dân` |
| 28 | `exile2` | Exile | `lưu đày` | `Lưu đày` | Capitalization |
| 29 | `7times2` | 7 times – 2520 years to the Messianic Kingdom 1914 C.E. (Daniel 4:23) | `Bảy kỳ , “các kỳ dân ngoại” (Đa-ni-ên 4:16) – 2520 năm đến khi Nước Trời cai trị (thành lập) năm 1914 CN (Đa-ni-ên 4:23)` | `Bảy kỳ, “các kỳ dân ngoại” (Đa-ni-ên 4:16) – 2520 năm đến khi Nước Trời cai trị (thành lập) năm 1914 CN (Đa-ni-ên 4:23)` | Stray space before comma (`Bảy kỳ ,`) |
| 42 | `event_exodus` | Exodus from Egypt on Nisan 14th, 1513 B.C.E. | `Ra khỏi xứ Ai-Cập vào ngày 14 tháng Ni-san năm 1513 TCN` | `Ra khỏi xứ Ai Cập vào ngày 14 tháng Ni-san năm 1513 TCN` | Hyphenated `Ai-Cập` → `Ai Cập` (consistent with L80, L81, L162, L349) |
| 49 | `event_1914` | End of the time of the nations (Luke 21:24), God’s Kingdom starts to rule in heaven 1914 C.E. | `Cuối thời kỳ của các dân ngoại (Lu-ca 21:24), Vương quốc của Đức Chúa Trời bắt đầu cai trị trên trời 1914` | `Cuối thời kỳ của các dân ngoại (Lu-ca 21:24), Nước Đức Chúa Trời bắt đầu cai trị trên trời 1914 CN` | Missing **`CN`** after `1914`; JW NWT uses `Nước Đức Chúa Trời` (matching L140) |
| 51 | `vulgate` | Vulgate completed by Jerome (Latin translation of the bible) c. 405 C.E. | `Vulgate được hoàn thành bởi Jerome (bản dịch kinh thánh bằng tiếng Latin) c. 405 CN` | `Bản Vulgate do Jerome hoàn thành (bản dịch Kinh Thánh tiếng La-tinh) khoảng 405 CN` | Lowercase `kinh thánh` → `Kinh Thánh`; awkward passive; `c.` |
| 52 | `gutenberg` | Gutenberg Bible printed 1455 | `Kinh thánh Gutenberg in năm 1455` | `Kinh Thánh Gutenberg được in năm 1455` | `Kinh thánh` → `Kinh Thánh` |
| 53 | `erasmus` | Greek text of Christian Greek Scriptures published by Desiderius Erasmus of Rotterdam 1516 | `Năm 1516, Desiderius Erasmus xuất bản phần tân ước của kinh thánh trong tiếng Hy lạp ở Rotterdam.` | `Năm 1516, Desiderius Erasmus ở Rotterdam xuất bản bản văn tiếng Hy Lạp của phần Kinh Thánh tiếng Hy Lạp` | `kinh thánh` → `Kinh Thánh`; `Hy lạp` → `Hy Lạp`; JW NWT uses `phần Kinh Thánh tiếng Hy Lạp` instead of `tân ước` |
| 54 | `luther` | Luther Bible translation in September 1522 | `Bản dịch Kinh thánh Luther vào tháng 9 năm 1522` | `Bản dịch Kinh Thánh của Luther vào tháng 9 năm 1522` | `Kinh thánh` → `Kinh Thánh` |
| 55 | `tyndale` | English Bible translation by Tyndale 1536 | `Bản dịch Kinh thánh tiếng Anh của Tyndale 1536` | `Bản dịch Kinh Thánh tiếng Anh của Tyndale 1536` | `Kinh thánh` → `Kinh Thánh` |
| 56 | `king_james` | King James Bible 1611 | `Kinh thánh King James 1611` | `Kinh Thánh King James 1611` | `Kinh thánh` → `Kinh Thánh` |
| 62 | `tischendorf` | Tischendorf discovers the Codex Sinaiticus from the 4th century in 1844 | `Tischendorf phát hiện ra Codex Sinaiticus năm 1844` | `Tischendorf phát hiện Codex Sinaiticus từ thế kỷ thứ 4 vào năm 1844` | **Dropped `"from the 4th century"`** |
| 67 | `gilead_school` | Watchtower Bible School of Gilead begins on Monday, February 1, 1943 | `Trường Kinh Thánh Ga-la-át của Tháp Canh bắt đầu vào thứ Hai 1. 2. 1943` | `Trường Kinh Thánh Ga-la-át của Tháp Canh khai giảng vào thứ Hai, ngày 1 tháng 2 năm 1943` | German-style dot date `1. 2. 1943` |
| 68 | `new_world_translation1` | “New World Translation of the Holy Scriptures” released in Manchester, England on June 18, 1960... | `“Kinh Thánh—Bản dịch Thế Giới Mới” ra mắt tại Manchester, Anh quốc vào ngày 18. 6. 1960, khôi phục lại danh Giê-hô-va trong nhiều phần của Kinh Thánh` | `“Kinh Thánh—Bản dịch Thế Giới Mới” ra mắt tại Manchester, Anh quốc vào ngày 18 tháng 6 năm 1960, khôi phục lại danh Giê-hô-va trong nhiều phần của Kinh Thánh` | German-style dot date `18. 6. 1960` |
| 79 | `hijrah` | Hijrah - Journey Mecca to Medina 16 July 622 | `Hijrah - Mecca đến Medina 16. 7. 622` | `Hijrah – Hành trình từ Mecca đến Medina ngày 16 tháng 7 năm 622` | Dropped "Journey" + German-style dot date `16. 7. 622` |
| 93 | `king_north3` | North | `Bắc` *(NFD decomposed)* | `Bắc` *(NFC precomposed)* | Combining accent `U+0103`+`U+0301` instead of `U+1EAE` |
| 96 | `time_of_end` | Presence of Christ, Conclusion of the system of things (Matthew 24:3), the last days (2 Timothy 3:1) | `Sự hiện diện của Đấng Ki tô, Sự kết thúc của hệ thống mọi sự (Ma-thi-ơ 24:3), ngày sau cùng (2 Ti-mô-thê 3:1)` | `Sự hiện diện của Đấng Ki-tô, sự kết thúc của hệ thống mọi sự (Ma-thi-ơ 24:3), những ngày sau cùng (2 Ti-mô-thê 3:1)` | Missing hyphen in `Đấng Ki-tô` (L65 has `Đấng Ki-tô`); singular `ngày sau cùng` → `những ngày sau cùng` |
| 97 | `time_of_end2` | Last days | `Ngày cuối cùng` | `Những ngày sau cùng` | Singular → plural + JW Vietnamese NWT phrase `Những ngày sau cùng` |
| 106 | `Herodotus` | Herodotus c. 484 – c. 425 BC, writes The Histories | `Herodotus c. 484 – c. 425 TCN, viết Lịch sử` | `Herodotus khoảng 484 – khoảng 425 TCN, viết tác phẩm Lịch sử (The Histories)` | `c.` + clearer book title |
| 129 | `gonghe` | Gonghe Regency 841-828 BC | `Chu Thiệu cộng hòa 841-828 TCN` | `Chu Triệu cộng hòa 841-828 TCN` | Standard Vietnamese Sino-Vietnamese reading for 召公 is `Triệu` (`Chu Triệu cộng hòa`) |
| 131 | `siloam-tunnel` | Hezekiah extends Siloam tunnel | `Ê-xê-chia mở rộng đường hầm Siloam` | `Ê-xê-chia mở rộng đường hầm Si-lô-am` *(or `Si-lô-ê`)* | Untranslated `Siloam` (JW NWT uses `Si-lô-am` / `Si-lô-ê`) |
| 134 | `destruction_babylon` | Destruction of Babylon the Great (Revelation 17:3, 15-18; 18:9, 10) | `Sự hủy diệt Ba-by-lôn Lớn (Khải Huyền 17:3, 15-18; 18:9, 10)` | `Sự hủy diệt Ba-by-lôn Lớn (Khải huyền 17:3, 15-18; 18:9, 10)` | Capitalization consistency with L74, L139, L141, L464 (`Khải huyền`) |
| 136 | `gog_of_magog` | Attack of Gog of Magog (Ezekiel 38:1, 2, 9-12, 18-23) | `Cuộc tấn công của Gót ở xứ Ma-gót (Êxê 38:1, 2, 9-12, 18-23)` | `Cuộc tấn công của Gót ở xứ Ma-gót (Ê-xê-chi-ên 38:1, 2, 9-12, 18-23)` | Non-standard abbreviation `Êxê` → `Ê-xê-chi-ên` |
| 140 | `millenium` | God’s Kingdom begins its 1000-year reign (Revelation 5:9, 10; 20:4, 6) | `Nước Đức Chúa Trời bắt đầu trị vì 1.000 năm (Khải Huyền 5:9, 10; 20:4, 6)` | `Nước Đức Chúa Trời bắt đầu trị vì 1.000 năm (Khải huyền 5:9, 10; 20:4, 6)` | Capitalization consistency (`Khải huyền`) |
| 141 | `great_crowd` | A great crowd survives Armageddon (Revelation 7:9, 14; Psalm 37:9-11) | `Một đám đông sống sót sau Ha-ma-ghê-đôn (Khải huyền 7:9, 14; Thi thiên 37:9-11)` | `Một đám đông lớn sống sót qua Ha-ma-ghê-đôn (Khải huyền 7:9, 14; Thi thiên 37:9-11)` | **Dropped `lớn`** (`đám đông lớn` is the JW Vietnamese NWT term for "great crowd") |
| 156 | `life-expectancy` | Life expectancy 75 years | `tuổi thọ trung bình 75 năm` | `Tuổi thọ trung bình 75 năm` | Capitalization |
| 159 | `xia-dynasty2` | c. 2070 – c. 1600 BC; Era first alluded during the Western Zhou period | `khoảng năm 2070 – khoảng năm 1600 trước Công nguyên, những đề cập sớm nhất trong thời kỳ Tây Chu` | `khoảng 2070 – khoảng 1600 TCN; thời kỳ lần đầu được đề cập vào thời Tây Chu` | Verbose `trước Công nguyên` → `TCN`; cleaner clause |
| 166 | `argenteus` | Codex Argenteus c. 505 | `Codex argenteus c. 505` | `Codex Argenteus khoảng 505` | Lowercase `argenteus` + `c.` |
| 271 | `Milcah2` | Chesed, Hazo, | `Kê-sết, Ha-xô` | `Kê-sết, Ha-xô,` | Missing trailing comma (continuing list from L270 to L272) |
| 314 | `life-expectancy2` | (Psalm 90:10) | `(Thi Thiên 90:10)` | `(Thi thiên 90:10)` | Consistency with L141, L349 (`Thi thiên`) |
| 354 | `Casluh_fn` | 6) Philistines: 1 Chronicles 1:12 | `6) Người Phi-li-tia: 1 Sư Ký 1:12` | `6) Người Phi-li-tia: 1 Sử ký 1:12` | **Typo `Sư Ký`** (missing hỏi tone) → `Sử ký` (compare L366 `1 Sử ký 1:17`) |
| 356 | `Edom_fn` | 8) Edomites: Numbers 20:14-17 | `8) Người Ê-đôm: Dân số ký 20:14-17` | `8) Người Ê-đôm: Dân số 20:14-17` | Consistency with JW Vietnamese NWT (`Dân số`, matching L359) |
| 357 | `Moab_fn` | 9) Moabites: Deuteronomy 23:3, 4 | `9) Dân Mô-áp: Phục 23:3, 4` | `9) Dân Mô-áp: Phục truyền luật lệ 23:3, 4` | Abbreviated `Phục` → full JW NWT name `Phục truyền luật lệ` |
| 470 | `southern-dynasties` | 420-589 CE | `'420-589 CN '` | `'420-589 CN'` | Stray trailing space |
| 534 | `wulfila` | Wulfila Bible | `Kinh thánh Wulfila` | `Kinh Thánh Wulfila` | `Kinh thánh` → `Kinh Thánh` |

---

## Notes on Rows Intentionally Left Untouched
- **Authentic JW Vietnamese NWT names**: `Cham` (Ham), `Ê-lát` (Elah), `Xim-ram` (Zimran), `Dích-bác` (Ishbak), `A-su-rơ` (Asshur), `Giai-rơ` (Jair), `Díp-xan` (Ibzan), `Ma-đi-an` (Midian), `Cút-sơ` (Cush), `Hếch` (Heth), `Hê-vít` (Hivite), `Điệt-la, Ô-banh`, `Gia-banh`/`Giu-banh`/`Tu-banh-ca-in`, `Ô-sê`/`Hô-sê`, etc. — all verified authentic Vietnamese Bible forms.
- **Intentional compact abbreviations** already tuned for the Vietnamese PDF layout: `N. Đ.` (`tang-dynasty1_c`), `Nhà Đường (N. Đ.)` (`tang-dynasty2_c`), `TQ` (`three-kingdoms_c`), `n. Vandal` (`vandals_c`), `CH-ĐG` (`peace_security`, Vietnamese JW abbreviation for *Câu hỏi của độc giả*).
- **Vietnamese-specific localized note** in L69 (`new_world_translation2`): `(bằng tiếng Việt ngày 02/04/2017)` — clearly added intentionally for the Vietnamese edition!
- **Deprecated rows (L541–L573)**: untouched.
