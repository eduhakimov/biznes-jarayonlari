# biznes-jarayonlari — sifat nazorati (QA) jurnali

Topilmalar agentlar tomonidan aniqlanib, qo‘lda tekshirilib tuzatildi. Manba: `darslar/*.html`.

## 2026-11-28 · biznes-jarayonlari_m1.jsonl
- m01 · boshqa · RAD ETILDI: Syllabus has no laboratory work (only amaliy mashg‘ulot); engine names these lessons 'N-amaliy mashg‘ulot', so the reference points to a non-existent lesson typ — kurs laboratoriya turida (AMALIY_TUR=laboratoriya), havolalar to‘g‘ri
- m03 · boshqa · RAD ETILDI: Syllabus has no laboratory work (only amaliy mashg‘ulot); engine names these lessons 'N-amaliy mashg‘ulot', so the reference points to a non-existent lesson typ — kurs laboratoriya turida (AMALIY_TUR=laboratoriya), havolalar to‘g‘ri
- m03 · boshqa · RAD ETILDI: Syllabus has no laboratory work (only amaliy mashg‘ulot); engine names these lessons 'N-amaliy mashg‘ulot', so the reference points to a non-existent lesson typ — kurs laboratoriya turida (AMALIY_TUR=laboratoriya), havolalar to‘g‘ri
- m06 · boshqa · RAD ETILDI: Syllabus has no laboratory work (only amaliy mashg‘ulot); engine names these lessons 'N-amaliy mashg‘ulot', so the reference points to a non-existent lesson typ — kurs laboratoriya turida (AMALIY_TUR=laboratoriya), havolalar to‘g‘ri
- m06 · boshqa · RAD ETILDI: No laboratory lessons exist; the course has 'amaliy mashg‘ulot' (practical 9 does cover DMN). — kurs laboratoriya turida (AMALIY_TUR=laboratoriya), havolalar to‘g‘ri
- m08 · boshqa · RAD ETILDI: Syllabus has no laboratory work (only amaliy mashg‘ulot); engine names these lessons 'N-amaliy mashg‘ulot', so the reference points to a non-existent lesson typ — kurs laboratoriya turida (AMALIY_TUR=laboratoriya), havolalar to‘g‘ri
- m03 · high · vidjet · TUZATILDI: Scenario preset: with these weights BPMN scores 44 and Petri 39, so the widget recommends BPMN for the formal-verification scenario, contradicting the lesson (Petri = formal checking). With [0,0,0,5,0
- m02 · til · RAD ETILDI: Unfinished answer option text in the 5-Whys widget ('Kassir yangi' is cut off). — «Kassir yangi» — to‘liq gap
- m02 · low · fakt · TUZATILDI: 2860 min = 47.7 h, i.e. about two calendar days (matches hook 'ikki kundan keyin'); 'ikki ish kunidan ortiq' is misleading (it would be ~6 working days).
- m06 · low · fakt · TUZATILDI: In CRUD table 6.3 the 'Buyurtma' column has U in only three steps (WMS, cancel, courier); the fourth is C (create).
- m06 · boshqa · ESLATMA (o‘zgartirilmadi): Order contradiction: 6.2 BPMN (fig 6.1) and CRUD table put payment before reserve ('To‘lovni yechish' -> 'Rezerv va yig‘ish'), while the 6.3 simulator reserves first then pays and compensates. Conside
- m07 · low · fakt · TUZATILDI: Table 7.4 pairs 'Qoplash muddati 8 oy' with 'ROI 1-yil 140%': impossible (8-month payback gives at most ~50% first-year ROI). The lesson's own Python example (120/18/3) gives 8 oy and 38%.
- m04 · low · til · TUZATILDI: 'dvijok' is a Russian-sounding distortion; other lessons use 'dvigatel' (engine).
- m04 · low · til · TUZATILDI: 'dvijok' is a Russian-sounding distortion; other lessons use 'dvigatel' (engine).
- m04 · low · til · TUZATILDI: 'dvijok' is a Russian-sounding distortion; other lessons use 'dvigatel' (engine).
- m04 · low · til · TUZATILDI: 'dvijok' is a Russian-sounding distortion; other lessons use 'dvigatel' (engine).
- m04 · low · til · TUZATILDI: 'dvijok' is a Russian-sounding distortion; other lessons use 'dvigatel' (engine).
- m05 · low · til · TUZATILDI: 'dvijok' is a Russian-sounding distortion; other lessons use 'dvigatel' (engine).
- m05 · low · til · TUZATILDI: 'dvijok' is a Russian-sounding distortion; other lessons use 'dvigatel' (engine).
- m08 · low · til · TUZATILDI: Broken phrase: separated suffix 'dan' ('viloyat dan boshqa').
- m08 · low · til · TUZATILDI: Garbled word 'xatolini' (meaning the faulty record).
- a16 · vidjet · TUZATILDI: 8-topshiriq talabidagi api('/yoq') chaqiruvi ushlanmagan Promise rad etilishini (HTTP 404) konsolga chiqarardi — .catch qo‘shildi (brauzer sinovi).

## 2026-11-28 · biznes-jarayonlari_m2.jsonl
- m11 · med · fakt · TUZATILDI: The sample body {"ism":"Aziza","mahsulot":1,"soni":2} is 37 bytes, not 52.
- m14 · low · fakt · TUZATILDI: 1+15+5+40 = 61 minutes, which is more than one hour, so 'less than an hour' is wrong.
- m14 · low · til · TUZATILDI: 'ochta olmaydi' is not a valid Uzbek verb form; should be 'ocha olmaydi'.
- m12 · low · til · TUZATILDI: 'Bir xil' (identical) makes no sense here; the explanation says the syntax is valid, so 'To‘g‘ri JSON' is meant.
- a12 · til · TUZATILDI: ko‘rinmas yumshoq defis (U+00AD) olib tashlandi (1 ta).

## 2026-11-28 · biznes-jarayonlari_a1.jsonl
- a06 · low · vidjet · TUZATILDI: Simulator tie-break contradicts the lesson's own rules: with the slider at 15 the payment is accepted (Bron tasdiqlandi) although PT15M fires at minute 15, while Mustaqil topshiriq 2 ('teng: taymer') 
- a02 · low · fakt · TUZATILDI: Evidence column says 'SQL so‘rovi natijasi', but the lesson's jurnal data and its SQL solution return only 2 cases (K2 malika, K3 aziz).
- a02 · low · fakt · TUZATILDI: Simulator code uses a fixed N=160 arrivals; at 6/hour that is ~26.7 h, not 5 working days (5 days would be ~240 arrivals).
- a01 · low · til · TUZATILDI: Inconsistent spelling within the same sentence (qaerdan ... qayerda); the rest of the course uses 'qayerda'.
- a04 · med · vidjet · TUZATILDI: mini BPMN muharririda elementni ikki marta bosib qayta nomlash ishlamasdi (pointerup’da draw() tugunlarni qayta yaratgani uchun dblclick yetib kelmasdi) — ikki marta bosish pointerdown orqali aniqlanadi; brauzerda sinaldi.

## 2026-11-28 · biznes-jarayonlari_a2.jsonl
- a15 · med · fakt · TUZATILDI: Claim is wrong: Number.isInteger(0) is true, so it does not catch the empty-field case (0); only NaN is caught.
- a19 · med · vidjet · TUZATILDI: Bug-hunt code differs from the solution in 4 places (parol.encode(), bytes.fromhex(tuz), int(n), compare_digest), not 3.
- a21 · med · vidjet · TUZATILDI: Buggy code differs from the solution in only 2 places (missing +1 smoothing, min instead of max); the log call is already correct, so '3 errors' is wrong.
- a20 · low · fakt · TUZATILDI: Widget JS advances 10 simulated minutes every 100 ms (setInterval 100), i.e. 1 s = 100 min, not 10 min.
- a14 · low · fakt · TUZATILDI: SQLite (the engine used in the lesson's editors) accepts aliases in WHERE/GROUP BY; the absolute claim contradicts what students will see (task 5 even uses GROUP BY toifa). Also missing apostrophe in 
- a16 · low · til · TUZATILDI: Typo: 'man etiladi' (is forbidden) has no glottal-stop apostrophe.
- a18 · low · til · TUZATILDI: Missing genitive suffix.
- a11 · reja · RAD ETILDI: Inconsistent visible section label across labs (a11-a14 'N-laboratoriya', a15-a17 'N.1-mavzu', a18-a21 'N.1-ish'); plan section label should follow one scheme w — data-sub faqat bo‘lim yorlig‘i — o‘zgartirilmadi
- a12 · reja · RAD ETILDI: Inconsistent visible section label across labs (a11-a14 'N-laboratoriya', a15-a17 'N.1-mavzu', a18-a21 'N.1-ish'); plan section label should follow one scheme w — data-sub faqat bo‘lim yorlig‘i — o‘zgartirilmadi
- a13 · reja · RAD ETILDI: Inconsistent visible section label across labs (a11-a14 'N-laboratoriya', a15-a17 'N.1-mavzu', a18-a21 'N.1-ish'); plan section label should follow one scheme w — data-sub faqat bo‘lim yorlig‘i — o‘zgartirilmadi
- a14 · reja · RAD ETILDI: Inconsistent visible section label across labs (a11-a14 'N-laboratoriya', a15-a17 'N.1-mavzu', a18-a21 'N.1-ish'); plan section label should follow one scheme w — data-sub faqat bo‘lim yorlig‘i — o‘zgartirilmadi
- a15 · reja · RAD ETILDI: Inconsistent visible section label across labs (a11-a14 'N-laboratoriya', a15-a17 'N.1-mavzu', a18-a21 'N.1-ish'); plan section label should follow one scheme w — data-sub faqat bo‘lim yorlig‘i — o‘zgartirilmadi
- a16 · reja · RAD ETILDI: Inconsistent visible section label across labs (a11-a14 'N-laboratoriya', a15-a17 'N.1-mavzu', a18-a21 'N.1-ish'); plan section label should follow one scheme w — data-sub faqat bo‘lim yorlig‘i — o‘zgartirilmadi
- a17 · reja · RAD ETILDI: Inconsistent visible section label across labs (a11-a14 'N-laboratoriya', a15-a17 'N.1-mavzu', a18-a21 'N.1-ish'); plan section label should follow one scheme w — data-sub faqat bo‘lim yorlig‘i — o‘zgartirilmadi
