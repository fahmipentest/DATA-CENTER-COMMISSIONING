[04_OWNER_REQUIREMENTS_DESIGN_INTENT.md](https://github.com/user-attachments/files/36970551/04_OWNER_REQUIREMENTS_DESIGN_INTENT.md)
# MODULE 04 — OWNER REQUIREMENTS & DESIGN INTENT
## Memahami Kebutuhan Owner dan Tujuan Desain pada Data Center Commissioning

> **Kategori:** 01 — Theory  
> **Modul:** 04 dari 20  
> **Fokus:** Memahami bagaimana kebutuhan Owner diterjemahkan menjadi dasar desain, persyaratan teknis, strategi Commissioning, dan kriteria verifikasi.  
> **Catatan penting:** Istilah, format, proses persetujuan, serta hierarki dokumen dapat berbeda antarproyek. Gunakan kontrak, OPR, BoD, design documents, specifications, Commissioning Plan, dan prosedur proyek yang disetujui sebagai acuan resmi.

---

## 1. Tujuan Pembelajaran

Setelah mempelajari modul ini, peserta diharapkan mampu:

1. Menjelaskan pengertian Owner's Project Requirements (OPR).
2. Menjelaskan pengertian Basis of Design (BoD).
3. Memahami hubungan antara kebutuhan Owner, desain, konstruksi, dan Commissioning.
4. Membedakan OPR, BoD, design drawings, specifications, dan test procedures.
5. Memahami konsep design intent.
6. Menjelaskan bagaimana persyaratan diterjemahkan menjadi verifikasi dan pengujian.
7. Memahami pentingnya traceability atau keterlacakan persyaratan.
8. Mengenali contoh kebutuhan Owner pada sistem Electrical, Mechanical, Plumbing, dan Controls.
9. Memahami peran Commissioning Technician dalam memverifikasi pemenuhan persyaratan tanpa mengambil alih tanggung jawab designer atau Owner.

---

## 2. Mengapa Owner Requirements Penting?

Sebelum sebuah data center dibangun, Owner harus menjelaskan kebutuhan fasilitas yang ingin diwujudkan.

Misalnya, Owner membutuhkan data center yang:
- Mendukung kapasitas beban IT tertentu.
- Memiliki sistem distribusi daya yang andal.
- Memiliki sistem pendinginan yang mampu menjaga kondisi lingkungan sesuai kebutuhan.
- Memiliki strategi redundansi tertentu.
- Dapat dimonitor melalui BMS dan EPMS.
- Memiliki prosedur operasi dan pemeliharaan yang jelas.
- Memenuhi persyaratan keselamatan dan regulasi yang berlaku.

Kebutuhan tersebut tidak cukup hanya disampaikan secara lisan. Kebutuhan perlu didokumentasikan, diterjemahkan ke dalam desain dan spesifikasi, lalu diverifikasi selama pelaksanaan proyek.

**Prinsip utama:** Commissioning harus memverifikasi bahwa fasilitas memenuhi persyaratan yang telah ditetapkan dan disetujui. Tanpa persyaratan yang jelas, tim akan kesulitan menentukan apa yang harus diuji dan bagaimana hasil dinilai.

---

## 3. Apa Itu Owner's Project Requirements (OPR)?

**Owner's Project Requirements (OPR)** adalah dokumen yang menjelaskan kebutuhan, tujuan, kriteria, dan harapan Owner terhadap proyek atau fasilitas.

OPR menjadi salah satu dasar utama bagi tim desain untuk mengembangkan solusi teknis.

OPR dapat mencakup:

- Tujuan bisnis dan fungsi fasilitas.
- Kapasitas dan kebutuhan beban IT.
- Kebutuhan availability dan resilience.
- Kebutuhan sistem Electrical.
- Kebutuhan sistem Mechanical dan cooling.
- Kebutuhan Plumbing dan water management.
- Kebutuhan monitoring, alarm, dan kontrol.
- Persyaratan keselamatan dan kepatuhan.
- Kebutuhan operasi dan pemeliharaan.
- Persyaratan dokumentasi, training, dan handover.
- Kriteria kinerja dan penerimaan yang ditetapkan Owner.

Isi dan tingkat detail OPR bergantung pada skala, jenis, serta kompleksitas proyek.

### Contoh sederhana

Owner menetapkan:

> Fasilitas harus dapat mempertahankan kondisi lingkungan ruang IT sesuai rentang temperatur dan kelembapan yang telah ditentukan dalam persyaratan proyek.

Pernyataan tersebut merupakan kebutuhan pada tingkat Owner. Tim desain kemudian harus menentukan solusi teknis yang sesuai. Tim Commissioning selanjutnya memverifikasi hasil berdasarkan persyaratan dan kriteria yang telah disetujui.

Nilai temperatur, kelembapan, toleransi, lokasi sensor, serta kondisi pengujian tidak boleh ditebak. Semuanya harus merujuk pada dokumen proyek yang berlaku.

---

## 4. Apa Itu Basis of Design (BoD)?

**Basis of Design (BoD)** adalah dokumen yang menjelaskan dasar pemikiran, asumsi, pendekatan, dan keputusan teknis yang digunakan untuk mengembangkan desain agar memenuhi OPR.

Jika OPR menjelaskan **apa yang dibutuhkan Owner**, BoD menjelaskan **bagaimana tim desain merencanakan pemenuhan kebutuhan tersebut**.

BoD dapat menjelaskan:

- Filosofi desain sistem.
- Asumsi dan kriteria desain.
- Pemilihan arsitektur sistem.
- Kapasitas dan konfigurasi.
- Filosofi redundansi.
- Strategi distribusi daya.
- Strategi pendinginan.
- Filosofi kontrol dan monitoring.
- Standar dan regulasi desain yang digunakan.
- Batasan dan pengecualian desain.
- Pertimbangan operasi dan pemeliharaan.

### Contoh

**OPR:** Owner membutuhkan sistem pendinginan yang dapat mendukung beban IT sesuai kebutuhan fasilitas.

**BoD:** Tim desain menjelaskan konsep sistem pendinginan, jenis peralatan, konfigurasi, kapasitas, distribusi, kontrol, dan filosofi redundansi yang dipilih untuk memenuhi kebutuhan tersebut.

BoD harus konsisten dengan OPR dan persyaratan proyek yang telah disetujui. Jika terdapat konflik atau perubahan, penyelesaiannya harus mengikuti proses klarifikasi dan persetujuan proyek.

---

## 5. Apa Itu Design Intent?

**Design intent** adalah tujuan dan perilaku yang dimaksudkan dari suatu desain: bagaimana sistem diharapkan bekerja, dalam kondisi apa, dan bagaimana sistem merespons perubahan atau gangguan yang telah dipertimbangkan dalam desain.

Design intent bukan hanya bentuk fisik peralatan atau gambar instalasi. Design intent juga mencakup filosofi operasi, kontrol, interaksi sistem, kinerja, dan kebutuhan pemeliharaan.

### Contoh sederhana: sistem pendinginan

Design intent dapat menjelaskan bahwa:
- Sistem harus menyediakan kapasitas pendinginan sesuai kebutuhan.
- Peralatan bekerja berdasarkan strategi kontrol yang dirancang.
- Sistem memiliki konfigurasi redundansi sesuai persyaratan.
- Alarm tertentu harus muncul ketika kondisi abnormal terdeteksi.
- Operator harus dapat memantau status sistem.

Rincian perilaku dan kriteria harus ditemukan dalam dokumen desain, sequence of operation, spesifikasi, dan dokumen proyek yang disetujui.

### Mengapa Technician perlu memahami design intent?

Ketika melakukan inspeksi atau mendukung pengujian, Technician perlu memahami bukan hanya apa yang terlihat, tetapi juga tujuan sistem tersebut.

Contoh:
- Apakah pompa harus beroperasi terus-menerus atau bergantian?
- Apakah unit pendingin memiliki unit standby?
- Apa respons yang diharapkan ketika suatu alarm muncul?
- Sistem mana yang seharusnya menerima sinyal dari sistem lain?

Technician tidak boleh menjawab pertanyaan teknis tersebut berdasarkan dugaan. Referensi yang benar adalah dokumen proyek dan klarifikasi dari pihak yang berwenang.

---

## 6. Hubungan OPR, BoD, Design Documents, Construction, dan Commissioning

Secara konseptual, hubungan antarbagian dapat digambarkan sebagai berikut:

```text
┌───────────────────────────────────────┐
│ OWNER'S PROJECT REQUIREMENTS (OPR)    │
│ Apa yang dibutuhkan Owner?            │
└───────────────────┬───────────────────┘
                    │
                    ▼
┌───────────────────────────────────────┐
│ BASIS OF DESIGN (BoD)                 │
│ Dasar dan pendekatan teknis desain    │
└───────────────────┬───────────────────┘
                    │
                    ▼
┌───────────────────────────────────────┐
│ DESIGN DRAWINGS & SPECIFICATIONS      │
│ Bagaimana sistem dirancang?           │
└───────────────────┬───────────────────┘
                    │
                    ▼
┌───────────────────────────────────────┐
│ PROCUREMENT & CONSTRUCTION            │
│ Peralatan disediakan dan dipasang     │
└───────────────────┬───────────────────┘
                    │
                    ▼
┌───────────────────────────────────────┐
│ COMMISSIONING                         │
│ Apakah persyaratan dan fungsi terbukti│
│ melalui inspeksi dan pengujian?       │
└───────────────────┬───────────────────┘
                    │
                    ▼
┌───────────────────────────────────────┐
│ HANDOVER & OPERATIONS                 │
│ Apakah fasilitas siap dioperasikan?   │
└───────────────────────────────────────┘
```

Diagram ini menunjukkan hubungan logis, bukan urutan dokumen yang selalu identik di semua proyek. Pengembangan desain, pengadaan, konstruksi, dan Commissioning dapat berlangsung secara bertahap maupun paralel.

### Penjelasan alurnya

1. Owner menetapkan kebutuhan.
2. Tim desain mengembangkan dasar dan solusi teknis.
3. Solusi dijabarkan dalam gambar dan spesifikasi.
4. Contractor melaksanakan pengadaan dan konstruksi sesuai kontrak.
5. Tim Commissioning memverifikasi pemenuhan persyaratan melalui proses yang disetujui.
6. Hasil dan dokumentasi digunakan untuk mendukung handover dan operasi.

Jika kebutuhan Owner berubah, dampaknya mungkin perlu dievaluasi terhadap desain, kontrak, pengadaan, jadwal, prosedur, dan kriteria pengujian.

---

## 7. Perbedaan Dokumen OPR, BoD, Drawings, Specifications, dan Test Procedures

| Dokumen | Pertanyaan yang dijawab | Isi utama |
|---|---|---|
| OPR | Apa yang dibutuhkan Owner? | Tujuan, kebutuhan, kriteria, dan harapan Owner |
| BoD | Apa dasar pemilihan solusi desain? | Filosofi, asumsi, kriteria, dan pendekatan desain |
| Design Drawings | Bagaimana sistem digambarkan dan ditata? | Diagram, layout, detail, dan koneksi |
| Specifications | Persyaratan teknis apa yang harus dipenuhi? | Material, kapasitas, kualitas, standar, dan persyaratan teknis |
| Sequence of Operation | Bagaimana sistem seharusnya beroperasi? | Urutan kontrol, kondisi, respons, alarm, dan interlock |
| Test Procedure | Bagaimana verifikasi/pengujian dilakukan? | Prasyarat, langkah, kondisi, hasil yang diharapkan, dan kriteria penerimaan |
| Test Report | Apa hasil aktual pengujian? | Data, observasi, status, temuan, dan bukti |

Dokumen tersebut saling melengkapi. Tidak semua proyek menggunakan nama atau format yang sama.

---

## 8. Contoh Owner Requirements pada Sistem Data Center

### 8.1 Electrical System

Contoh kebutuhan Owner:
- Kapasitas daya harus mendukung kebutuhan beban fasilitas.
- Sistem distribusi daya harus mengikuti filosofi redundansi yang ditetapkan.
- Ketersediaan daya cadangan harus memenuhi persyaratan proyek.
- Status dan parameter kelistrikan perlu dimonitor.
- Alarm dan kondisi abnormal harus dapat diidentifikasi oleh tim operasi.

Contoh penerjemahan ke desain:
- Single-line diagram.
- Pemilihan transformer, switchgear, UPS, generator, dan PDU.
- Arsitektur distribusi daya.
- Filosofi proteksi.
- Metering dan EPMS.
- Sequence of operation.

Contoh fokus verifikasi Commissioning:
- Kesesuaian identitas dan konfigurasi peralatan.
- Kesesuaian instalasi terhadap dokumen.
- Pemeriksaan dan pengujian berdasarkan prosedur yang disetujui.
- Verifikasi fungsi, alarm, dan interaksi sistem sesuai lingkup test.

### 8.2 Mechanical / Cooling System

Contoh kebutuhan Owner:
- Sistem harus mendukung beban panas sesuai kebutuhan fasilitas.
- Kondisi lingkungan ruang IT harus dijaga sesuai persyaratan.
- Strategi redundansi pendinginan harus sesuai design intent.
- Status peralatan dan alarm perlu dimonitor.
- Pemeliharaan harus dapat dilakukan dengan aman.

Contoh penerjemahan ke desain:
- Pemilihan chiller, CRAH/CRAC, pump, dan komponen pendukung.
- Perhitungan kapasitas dan beban.
- Jalur chilled water atau sistem pendinginan lain.
- Filosofi kontrol dan redundansi.
- Integrasi dengan BMS.

Contoh fokus verifikasi Commissioning:
- Kesesuaian instalasi dan identitas peralatan.
- Readiness sesuai checklist.
- Pengujian fungsi dan kinerja sesuai kriteria.
- Respons kontrol dan alarm.
- Integrasi dengan sistem terkait sesuai skenario yang disetujui.

### 8.3 Plumbing / Water System

Contoh kebutuhan Owner:
- Ketersediaan air untuk kebutuhan sistem yang ditetapkan.
- Pengelolaan drainase dan pembuangan sesuai desain.
- Pengendalian risiko kebocoran.
- Monitoring kondisi tertentu bila dipersyaratkan.

Contoh penerjemahan ke desain:
- Jalur pipa dan ukuran.
- Valve dan instrumentasi.
- Drainage arrangement.
- Leak detection.
- Sistem pengolahan atau penyimpanan air bila termasuk scope.

Contoh fokus verifikasi Commissioning:
- Kesesuaian jalur dan komponen terhadap dokumen.
- Pemeriksaan label, support, dan akses.
- Pemeriksaan atau pengujian yang disyaratkan dalam ITP dan prosedur.
- Verifikasi alarm atau leak detection jika termasuk lingkup.

### 8.4 BMS / EPMS / Controls

Contoh kebutuhan Owner:
- Operator dapat memantau status sistem.
- Alarm penting dapat ditampilkan dan ditangani.
- Data tertentu dapat direkam atau ditrend sesuai persyaratan.
- Interface antarperalatan dan sistem berfungsi sesuai design intent.

Contoh penerjemahan ke desain:
- Point list.
- Control architecture.
- Network architecture.
- Alarm matrix.
- Sequence of operation.
- Trend dan reporting requirements.

Contoh fokus verifikasi Commissioning:
- Kesesuaian point dan label.
- Verifikasi input/output sesuai lingkup.
- Respons alarm.
- Komunikasi antarperangkat.
- Verifikasi sequence dan interface sesuai prosedur yang disetujui.

---

## 9. Dari Requirement Menjadi Acceptance Criteria

Salah satu tugas penting dalam Commissioning adalah memastikan setiap persyaratan yang harus diverifikasi memiliki metode pembuktian dan kriteria penerimaan yang jelas.

### Contoh alur

```text
OWNER REQUIREMENT
       │
       ▼
DESIGN RESPONSE
       │
       ▼
SPECIFICATION / DRAWING / SEQUENCE
       │
       ▼
VERIFICATION METHOD
       │
       ▼
ACCEPTANCE CRITERIA
       │
       ▼
TEST / INSPECTION RESULT
       │
       ▼
DOCUMENTED EVIDENCE
```

### Contoh konseptual

**Requirement:** Operator harus menerima alarm ketika kondisi tertentu pada sistem pendinginan terjadi.

Pertanyaan yang harus dijawab melalui dokumen proyek:
1. Kondisi apa yang memicu alarm?
2. Sensor atau perangkat apa yang mendeteksi kondisi tersebut?
3. Ke mana alarm dikirim?
4. Bagaimana alarm ditampilkan?
5. Apakah alarm harus direkam?
6. Apa respons yang diharapkan?
7. Bagaimana pengujian dilakukan secara aman?
8. Apa kriteria PASS?

Jawabannya harus berasal dari sequence of operation, alarm matrix, control drawings, specifications, dan test procedure yang disetujui.

**Penting:** Jangan membuat sendiri setpoint, delay, toleransi, atau acceptance criteria. Jika persyaratan tidak jelas atau saling bertentangan, catat sebagai query dan minta klarifikasi melalui jalur proyek.

---

## 10. Requirement Traceability

### Apa itu traceability?

Requirement traceability adalah kemampuan untuk menelusuri hubungan antara kebutuhan awal, desain, dokumen pelaksanaan, metode verifikasi, hasil pengujian, dan bukti penerimaan.

Dengan traceability, tim dapat menjawab:
- Persyaratan ini berasal dari dokumen mana?
- Bagian desain mana yang memenuhinya?
- Bagaimana persyaratan tersebut diverifikasi?
- Di mana hasil pengujiannya?
- Apakah terdapat deficiency?
- Apakah temuan telah diselesaikan dan diverifikasi?

### Contoh matriks traceability sederhana

Tabel berikut adalah ilustrasi pembelajaran:

| ID | Requirement | Referensi desain | Metode verifikasi | Bukti |
|---|---|---|---|---|
| ELEC-001 | Status UPS dapat dimonitor | Control drawing / point list | Point-to-point atau functional test sesuai prosedur | Test record |
| MECH-001 | Kondisi ruang IT dijaga sesuai persyaratan | Mechanical design / sequence | Functional performance test | Recorded readings |
| PLB-001 | Kondisi kebocoran dapat dideteksi jika dipersyaratkan | Plumbing drawing / alarm matrix | Functional test leak detection | Test report |
| CTRL-001 | Alarm tertentu tampil pada BMS | Alarm matrix / point list | Alarm verification | Alarm test record |

ID dan contoh requirement di atas hanya ilustrasi. Gunakan ID, referensi, dan format matriks yang berlaku pada proyek.

### Mengapa traceability penting?

Tanpa traceability:
- Persyaratan dapat terlewat.
- Pengujian tidak memiliki hubungan jelas dengan kebutuhan Owner.
- Hasil pengujian sulit ditelusuri.
- Deficiency dapat terlewat atau salah ditutup.
- Handover menjadi kurang lengkap.

---

## 11. Perubahan Requirement dan Design Change

Selama proyek, kebutuhan Owner atau kondisi proyek dapat berubah. Perubahan dapat berdampak pada desain, pengadaan, konstruksi, Commissioning, biaya, jadwal, dan operasi.

Contoh perubahan:
- Kapasitas IT bertambah.
- Konfigurasi redundansi berubah.
- Jenis peralatan diganti.
- Filosofi kontrol diperbarui.
- Persyaratan monitoring bertambah.
- Layout ruang atau jalur utilitas berubah.

### Prinsip pengelolaan perubahan

1. Perubahan harus dicatat secara formal.
2. Dampak teknis harus dievaluasi pihak yang berwenang.
3. Dokumen desain dan spesifikasi harus diperbarui melalui proses revisi.
4. Dampak terhadap pengadaan, konstruksi, jadwal, dan pengujian harus dinilai.
5. Persetujuan harus diperoleh sesuai prosedur proyek.
6. Tim terkait harus menggunakan revisi dokumen yang berlaku.
7. Test procedure dan acceptance criteria harus ditinjau ulang jika terdampak.

Commissioning Technician dapat menemukan perbedaan dokumen atau kondisi lapangan dan melaporkannya. Technician tidak boleh mengesahkan perubahan requirement atau desain sendiri.

---

## 12. Peran Commissioning Technician terhadap OPR dan Design Intent

Commissioning Technician tidak bertanggung jawab menyusun OPR atau membuat desain sistem. Namun, Technician perlu memahami persyaratan dan design intent yang relevan dengan pekerjaan yang ditugaskan.

### Sebelum inspeksi atau pengujian
- Ketahui sistem dan peralatan yang diperiksa.
- Pahami requirement atau fungsi yang sedang diverifikasi.
- Gunakan drawing dan prosedur dengan revisi yang benar.
- Pahami kriteria penerimaan yang tercantum dalam dokumen resmi.
- Pastikan penugasan dan batas kewenangan jelas.

### Saat aktivitas
- Ikuti checklist atau prosedur yang disetujui.
- Catat kondisi dan hasil aktual.
- Jangan mengganti acceptance criteria.
- Jangan mengasumsikan perilaku sistem yang tidak tercantum dalam dokumen.
- Laporkan konflik, ketidakjelasan, atau kondisi tidak aman.

### Setelah aktivitas
- Pastikan bukti dapat ditelusuri ke requirement atau test item.
- Catat deficiency sesuai proses proyek.
- Serahkan hasil kepada pihak yang ditentukan.
- Dukung verifikasi ulang setelah corrective action.

---

## 13. Contoh Kasus: Redundansi Sistem Pendinginan

### Latar belakang

Owner menginginkan sistem pendinginan dengan konfigurasi redundansi tertentu agar kebutuhan fasilitas tetap terpenuhi ketika salah satu komponen mengalami kondisi tidak tersedia.

### Rantai pemenuhan requirement

1. **OPR:** Menetapkan kebutuhan availability atau redundansi.
2. **BoD:** Menjelaskan filosofi dan pendekatan desain untuk memenuhi kebutuhan tersebut.
3. **Design documents:** Menunjukkan konfigurasi peralatan, jalur, kontrol, dan interface.
4. **Construction:** Contractor memasang sistem sesuai dokumen yang disetujui.
5. **Installation verification:** Tim memeriksa kesesuaian instalasi.
6. **Pre-commissioning:** Kesiapan peralatan diperiksa sesuai prosedur.
7. **FPT:** Fungsi sistem diuji sesuai test procedure.
8. **IST:** Interaksi dengan sistem terkait diuji melalui skenario yang disetujui.
9. **Handover:** Bukti pengujian dan dokumen diserahkan.

### Pertanyaan penting

- Apa definisi redundansi yang digunakan proyek?
- Apakah jalur dan komponen pendukung juga mendukung filosofi tersebut?
- Bagaimana kontrol menentukan unit yang beroperasi?
- Apa respons yang diharapkan ketika satu unit tidak tersedia?
- Bagaimana kondisi tersebut diverifikasi?
- Apa kriteria penerimaan yang disetujui?

Jawaban harus ditelusuri ke OPR, BoD, drawings, specifications, sequence of operation, dan test procedures. Jangan menyimpulkan konfigurasi hanya dari jumlah unit yang terlihat.

---

## 14. Kesalahan Pemahaman yang Harus Dihindari

1. **Menganggap OPR sama dengan desain.**  
   OPR menjelaskan kebutuhan Owner; desain menjelaskan solusi teknis.

2. **Menganggap BoD hanya kumpulan gambar.**  
   BoD menjelaskan dasar dan pertimbangan desain, bukan hanya gambar.

3. **Menganggap design intent selalu terlihat dari instalasi fisik.**  
   Banyak aspek design intent berada dalam sequence, control logic, spesifikasi, dan filosofi operasi.

4. **Menganggap Technician boleh menentukan acceptance criteria.**  
   Kriteria harus berasal dari dokumen resmi yang disetujui.

5. **Menganggap satu test membuktikan seluruh requirement.**  
   Satu requirement dapat membutuhkan beberapa metode verifikasi, dan satu test dapat mendukung beberapa requirement.

6. **Mengabaikan revisi dokumen.**  
   Penggunaan revisi yang salah dapat menghasilkan inspeksi atau pengujian yang tidak valid.

7. **Menganggap perubahan lapangan otomatis menjadi perubahan desain yang disetujui.**  
   Perubahan harus melalui proses formal proyek.

8. **Menganggap hasil PASS tanpa bukti sudah cukup.**  
   Hasil harus didukung data dan dokumentasi yang dapat ditelusuri.

---

## 15. Latihan Pemahaman

### A. Pertanyaan Dasar

1. Apa yang dimaksud dengan OPR?
2. Apa yang dimaksud dengan BoD?
3. Apa perbedaan OPR dan BoD?
4. Apa arti design intent?
5. Mengapa Commissioning perlu memahami OPR?
6. Apa perbedaan design drawing dengan test procedure?
7. Apa yang dimaksud requirement traceability?
8. Mengapa acceptance criteria tidak boleh dibuat berdasarkan perkiraan?
9. Apa yang harus dilakukan jika dua dokumen proyek memberikan informasi yang bertentangan?
10. Apa kontribusi Commissioning Technician dalam menjaga traceability?

### B. Studi Kasus 1 — Persyaratan Tidak Jelas

Dalam dokumen proyek disebutkan bahwa alarm harus muncul ketika kondisi tertentu terjadi, tetapi nilai setpoint atau delay tidak ditemukan pada dokumen yang tersedia.

Pertanyaan:
- Apakah Technician boleh menentukan nilai tersebut sendiri?
- Dokumen apa yang perlu ditelusuri?
- Kepada siapa klarifikasi harus diminta?
- Bagaimana ketidakjelasan tersebut dicatat?

### C. Studi Kasus 2 — Perubahan Peralatan

Peralatan yang tiba di site memiliki model berbeda dari model yang tercantum pada dokumen yang digunakan tim inspeksi.

Pertanyaan:
- Apakah peralatan boleh langsung dinyatakan sesuai?
- Dokumen apa yang perlu diperiksa?
- Siapa yang mengevaluasi perubahan teknis?
- Bagaimana dampak terhadap test procedure dan acceptance criteria dinilai?

### D. Studi Kasus 3 — Hasil Test Tidak Dapat Ditelusuri

Sebuah test record menunjukkan status PASS, tetapi tidak mencantumkan identitas peralatan, revisi prosedur, atau bukti hasil.

Pertanyaan:
- Mengapa record tersebut bermasalah?
- Informasi apa yang perlu dilengkapi sesuai format proyek?
- Mengapa traceability diperlukan saat handover?

### E. Latihan Requirement Traceability

Pilih satu requirement dari contoh sistem UPS, generator, chiller, pompa, atau BMS.

Buat tabel:

| ID | Requirement | Sumber requirement | Referensi desain | Metode verifikasi | Acceptance criteria source | Evidence |
|---|---|---|---|---|---|---|
| | | | | | | |

Gunakan dokumen proyek atau materi pelatihan. Jika informasi tidak tersedia, tulis **“Belum tersedia/perlu klarifikasi”**. Jangan membuat nilai atau kriteria sendiri.

---

## 16. Ringkasan Modul

OPR menjelaskan kebutuhan dan tujuan Owner. BoD menjelaskan dasar serta pendekatan teknis desain untuk memenuhi kebutuhan tersebut. Design drawings, specifications, dan sequence of operation menerjemahkan pendekatan desain menjadi informasi teknis yang dapat digunakan dalam pengadaan, konstruksi, operasi, dan Commissioning.

Commissioning menggunakan persyaratan dan dokumen tersebut untuk merencanakan serta melaksanakan verifikasi. Hasilnya harus didukung bukti yang dapat ditelusuri.

Hal penting:
- OPR menjelaskan apa yang dibutuhkan Owner.
- BoD menjelaskan dasar pendekatan desain.
- Design intent menjelaskan tujuan dan perilaku sistem yang dimaksudkan.
- Drawings dan specifications menjelaskan solusi teknis.
- Test procedure menjelaskan bagaimana verifikasi dilakukan.
- Acceptance criteria harus berasal dari dokumen resmi yang disetujui.
- Requirement traceability menghubungkan kebutuhan, desain, test, hasil, dan bukti.
- Perubahan harus mengikuti proses formal.
- Technician mencatat dan melaporkan; bukan mengubah requirement atau desain tanpa kewenangan.

---

## 17. Glosarium

| Istilah | Arti |
|---|---|
| OPR | Owner's Project Requirements |
| BoD | Basis of Design |
| Design Intent | Tujuan dan perilaku sistem yang dimaksudkan oleh desain |
| Design Criteria | Kriteria yang digunakan dalam pengembangan desain |
| Specification | Dokumen persyaratan teknis |
| Design Drawing | Gambar yang menunjukkan rancangan sistem |
| Sequence of Operation | Penjelasan urutan dan logika operasi sistem |
| Acceptance Criteria | Kriteria untuk menentukan hasil inspeksi atau pengujian dapat diterima |
| Requirement Traceability | Keterlacakan hubungan requirement hingga bukti verifikasi |
| Technical Query | Pertanyaan atau permintaan klarifikasi teknis |
| Design Change | Perubahan terhadap desain yang harus melalui proses persetujuan |
| Revision | Identitas revisi dokumen |
| Evidence | Bukti objektif berupa catatan, data, foto, atau dokumen |

---

## 18. Referensi dan Acuan Belajar

Gunakan dokumen yang berlaku dan disetujui pada proyek atau pelatihan:

1. Owner's Project Requirements (OPR).
2. Basis of Design (BoD).
3. Project contract dan technical specifications.
4. Approved design drawings.
5. Sequence of Operation.
6. Control drawings, point list, dan alarm matrix.
7. Commissioning Plan.
8. Approved Inspection and Test Plan (ITP).
9. Approved test procedures dan acceptance criteria.
10. Formal design clarification dan change records.

> **Catatan:** Jangan menetapkan setpoint, toleransi, kapasitas, konfigurasi, parameter proteksi, atau acceptance criteria berdasarkan perkiraan. Jika persyaratan tidak jelas, gunakan proses klarifikasi resmi proyek.

---

**Learning principle:** Understand the requirement. Follow the design intent. Verify against approved criteria. Preserve traceable evidence.
