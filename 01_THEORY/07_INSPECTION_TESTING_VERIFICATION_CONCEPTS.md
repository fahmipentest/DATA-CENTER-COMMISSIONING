[07_INSPECTION_TESTING_VERIFICATION_CONCEPTS.md](https://github.com/user-attachments/files/36971046/07_INSPECTION_TESTING_VERIFICATION_CONCEPTS.md)
# MODULE 07 — INSPECTION, TESTING & VERIFICATION CONCEPTS

> **Kategori:** Data Center Commissioning — Theory  
> **Disiplin:** Electrical, Mechanical, Plumbing, Controls/BMS/EPMS  
> **Level:** Fundamental hingga intermediate  
> **Tujuan:** Memahami perbedaan inspection, testing, verification, validation, dan acceptance; mengenali jenis pemeriksaan serta pengujian; dan memahami cara Commissioning Technician mengumpulkan bukti yang dapat dipertanggungjawabkan.

---

## 1. Tujuan Pembelajaran

Setelah mempelajari modul ini, Anda diharapkan mampu:

1. Menjelaskan perbedaan inspection, testing, verification, validation, dan acceptance.
2. Memahami mengapa pemeriksaan visual saja tidak cukup untuk membuktikan performa suatu sistem.
3. Mengenali jenis inspeksi dan pengujian pada sistem Electrical, Mechanical, dan Plumbing.
4. Memahami acceptance criteria dan sumber penetapannya.
5. Mengetahui konsep PASS, FAIL, HOLD, dan N/A.
6. Memahami peran alat ukur, kalibrasi, kondisi pengujian, serta pencatatan data aktual.
7. Mengetahui cara mendokumentasikan temuan, penyimpangan, dan bukti pengujian.
8. Memahami batas kewenangan dan prinsip keselamatan saat melakukan aktivitas inspeksi maupun testing.

---

## 2. Mengapa Inspection, Testing, dan Verification Penting?

Sebuah equipment dapat terlihat terpasang dengan baik, tetapi belum tentu bekerja sesuai persyaratan.

Contoh:
- Panel listrik terlihat rapi, tetapi koneksi internal belum tentu memiliki torque sesuai persyaratan.
- Pompa sudah terpasang, tetapi arah rotasi motor belum tentu benar.
- Pipa sudah tersambung, tetapi belum tentu bebas kebocoran.
- Sensor temperatur sudah terpasang, tetapi belum tentu membaca nilai dengan akurat.
- UPS dapat menyala, tetapi belum tentu mampu memenuhi kebutuhan operasi ketika terjadi kondisi yang dirancang.

Karena itu, Commissioning menggunakan kombinasi pemeriksaan dokumen, inspeksi fisik, pengukuran, pengujian fungsi, dan evaluasi hasil.

**Prinsip penting:** Setiap metode pemeriksaan hanya membuktikan hal yang memang dapat dibuktikan oleh metode tersebut. Jangan menyimpulkan performa sistem hanya dari pemeriksaan visual atau satu hasil pengukuran.

---

## 3. Memahami Istilah Dasar

### 3.1 Inspection

**Inspection** adalah kegiatan memeriksa kondisi, karakteristik, pemasangan, atau kesesuaian suatu item terhadap persyaratan yang ditentukan.

Contoh:
- Memeriksa kondisi fisik panel.
- Memeriksa nameplate transformer.
- Memeriksa label kabel.
- Memeriksa kondisi support pipa.
- Memeriksa arah pemasangan valve.
- Memeriksa kebersihan coil dan filter HVAC.

Inspection dapat berupa visual inspection, dimensional inspection, document inspection, atau pemeriksaan menggunakan alat bantu tertentu.

### 3.2 Testing

**Testing** adalah kegiatan memberikan kondisi, input, atau stimulus tertentu kepada item/sistem, kemudian mengamati dan mengukur responsnya.

Contoh:
- Mengukur insulation resistance sesuai prosedur yang disetujui.
- Menguji fungsi alarm.
- Menguji operasi pompa.
- Menguji respons sensor.
- Menguji transfer atau respons sistem UPS sesuai test procedure.

Testing harus memiliki metode, kondisi pengujian, alat ukur yang sesuai, acceptance criteria, dan pengendalian keselamatan.

### 3.3 Verification

**Verification** adalah kegiatan memastikan bahwa hasil atau kondisi memenuhi persyaratan yang telah ditentukan.

Pertanyaan sederhananya:

> Apakah pekerjaan atau sistem sudah dibuat/dipasang sesuai persyaratan?

Contoh:
- Memastikan rating breaker sesuai approved design.
- Memastikan ukuran kabel sesuai dokumen yang berlaku.
- Memastikan instalasi pompa sesuai drawing dan vendor requirement.
- Memastikan hasil pengukuran memenuhi acceptance criteria.

Verification dapat menggunakan inspeksi, pengujian, review dokumen, atau kombinasi beberapa metode.

### 3.4 Validation

**Validation** adalah kegiatan memastikan bahwa sistem atau hasil yang dibangun benar-benar memenuhi kebutuhan dan tujuan penggunaan yang dimaksud.

Pertanyaan sederhananya:

> Apakah sistem yang sudah dibuat benar-benar memenuhi kebutuhan operasional Owner?

Contoh:
- Sistem pendinginan mampu mendukung kondisi operasi yang dipersyaratkan.
- Filosofi redundansi bekerja sesuai kebutuhan operasional.
- Respons sistem saat terjadi kondisi tertentu sesuai kebutuhan Owner dan design intent.

Validation sering memerlukan bukti dari beberapa aktivitas Commissioning, termasuk pengujian fungsional dan integrated systems testing.

### 3.5 Acceptance

**Acceptance** adalah keputusan formal bahwa item, sistem, atau pekerjaan diterima berdasarkan kriteria, bukti, dan kewenangan yang ditetapkan proyek.

Acceptance bukan sekadar teknisi menulis PASS. Pihak yang berwenang menerima hasil harus mengikuti kontrak, ITP, Commissioning Plan, dan prosedur proyek.

### 3.6 Ringkasan Perbedaan

| Istilah | Fokus | Pertanyaan utama | Contoh |
|---|---|---|---|
| Inspection | Kondisi atau kesesuaian yang diperiksa | Apakah kondisi fisiknya sesuai? | Memeriksa label kabel |
| Testing | Respons terhadap kondisi/input | Bagaimana item merespons? | Menguji alarm |
| Verification | Kesesuaian terhadap persyaratan | Apakah persyaratan terpenuhi? | Membandingkan hasil ukur dengan kriteria |
| Validation | Kesesuaian terhadap kebutuhan penggunaan | Apakah sistem memenuhi tujuan Owner? | Menilai kemampuan sistem mendukung operasi |
| Acceptance | Keputusan penerimaan formal | Apakah hasil diterima oleh pihak berwenang? | Approval hasil test |

Istilah dan pembagian tanggung jawab dapat berbeda antarorganisasi dan proyek. Gunakan definisi dalam prosedur proyek bila tersedia.

---

## 4. Inspection: Jenis dan Penerapannya

### 4.1 Visual Inspection

Pemeriksaan menggunakan pengamatan langsung atau alat bantu visual.

Contoh Electrical:
- Kondisi enclosure panel.
- Label dan identifikasi circuit.
- Kondisi kabel dan cable gland.
- Indikasi kerusakan atau korosi.
- Kebersihan dan akses kerja di sekitar panel.

Contoh Mechanical:
- Kondisi fisik chiller, pump, CRAH/CRAC.
- Kondisi insulation pipa.
- Kebocoran yang terlihat.
- Kondisi support dan hanger.
- Akses maintenance.

Contoh Plumbing:
- Kondisi pipa dan fitting.
- Identifikasi jalur.
- Posisi valve.
- Kondisi support.
- Kebocoran yang terlihat.

**Batas visual inspection:** Pemeriksaan visual tidak otomatis membuktikan kualitas koneksi internal, nilai tahanan isolasi, kekuatan tekanan, kualitas air, kapasitas aliran, atau performa sistem.

### 4.2 Dimensional Inspection

Memeriksa ukuran, jarak, posisi, atau geometri terhadap persyaratan.

Contoh:
- Jarak bebas di depan panel.
- Dimensi housekeeping pad.
- Jarak support pipa.
- Posisi equipment.
- Clearance untuk maintenance.

Alat dan metode pengukuran harus sesuai kebutuhan serta prosedur yang berlaku.

### 4.3 Document Inspection

Memeriksa dokumen dan rekaman untuk memastikan kelengkapan serta konsistensi.

Contoh:
- Membandingkan equipment nameplate dengan approved submittal.
- Memeriksa calibration certificate.
- Memeriksa checklist instalasi.
- Memeriksa hasil FAT.
- Memeriksa status approval test procedure.

### 4.4 Installation Inspection

Memeriksa apakah equipment dipasang sesuai dokumen dan instruksi yang berlaku.

Contoh:
- Panel terpasang pada lokasi dan orientasi yang benar.
- Cable termination sesuai detail yang disetujui.
- Pompa terpasang dan didukung dengan benar.
- Valve terpasang sesuai arah aliran yang dipersyaratkan.
- Instrument dipasang pada lokasi yang tepat.

### 4.5 Inspection Record

Hasil pemeriksaan sebaiknya dicatat dengan informasi yang cukup untuk ditelusuri:
- Nama aktivitas.
- Tanggal dan waktu.
- Area dan equipment ID.
- Referensi drawing/prosedur serta revisi.
- Item yang diperiksa.
- Hasil aktual atau kondisi yang ditemukan.
- Status.
- Foto atau bukti pendukung jika diwajibkan.
- Nama pelaksana dan reviewer/witness sesuai ketentuan.

---

## 5. Testing: Jenis Pengujian

Jenis pengujian dipilih berdasarkan karakteristik equipment, risiko, persyaratan proyek, dan tahap Commissioning.

### 5.1 Electrical Testing

Contoh kategori pengujian:
- Continuity testing.
- Insulation resistance testing.
- Protective conductor / grounding continuity testing.
- Earth resistance testing.
- Phase sequence verification.
- Voltage measurement.
- Current measurement.
- Functional test.
- Protection relay test.
- Breaker operation test.

Catatan:
- Setiap pengujian memiliki tujuan dan keterbatasan berbeda.
- Metode, test voltage, batas penerimaan, konfigurasi isolasi, dan langkah keselamatan harus mengikuti prosedur yang disetujui serta instruksi OEM.
- Pengujian listrik dapat melibatkan bahaya sengatan, arc flash, energi tersimpan, dan induksi. Hanya personel kompeten dan berwenang yang boleh melaksanakannya sesuai kontrol proyek.
- Pengukuran grounding continuity tidak sama dengan pengukuran earth resistance. Pemeriksaan visual grounding juga tidak membuktikan kedua hal tersebut.

### 5.2 Mechanical Testing

Contoh kategori pengujian:
- Pump operational test.
- Motor rotation check.
- Vibration measurement.
- Temperature measurement.
- Pressure measurement.
- Flow measurement.
- Equipment functional test.
- HVAC control response test.
- Chiller performance test sesuai prosedur.

Catatan:
- Pastikan sistem telah siap, alignment dan kondisi mekanis telah diverifikasi sesuai kebutuhan.
- Perhatikan rotating equipment, tekanan, temperatur, fluida panas/dingin, bahan kimia, dan bagian bergerak.
- Jangan melakukan startup sebelum persyaratan pre-commissioning dan otorisasi terpenuhi.

### 5.3 Plumbing / Piping Testing

Contoh kategori pengujian:
- Pressure test.
- Leak test.
- Flushing verification.
- Flow test.
- Valve functional test.
- Drainage test.
- Water quality sampling, jika menjadi persyaratan.

Catatan:
- Pressure test memiliki risiko energi tersimpan dan kegagalan komponen. Batas tekanan, medium, durasi, area eksklusi, instrumen, serta prosedur harus ditetapkan oleh dokumen yang disetujui.
- Jangan mengasumsikan semua sistem menggunakan metode atau nilai tekanan yang sama.
- Pastikan pembuangan air dan pengendalian lingkungan mengikuti prosedur proyek.

### 5.4 Controls, BMS, dan EPMS Testing

Contoh:
- Sensor input verification.
- Status point verification.
- Alarm test.
- Command verification.
- Interlock test.
- Sequence of Operation test.
- Communication failure response test.
- Trend verification.

Contoh sederhana:
1. Kondisi sensor dibandingkan dengan referensi atau alat ukur yang sesuai.
2. Nilai yang diterima controller diperiksa.
3. Nilai atau status yang tampil di BMS diverifikasi.
4. Alarm atau respons kontrol diuji sesuai prosedur.
5. Hasil dicatat dan dibandingkan dengan acceptance criteria.

Jangan mengubah setpoint, interlock, atau logic tanpa otorisasi dan prosedur perubahan yang berlaku.

---

## 6. Acceptance Criteria

**Acceptance criteria** adalah persyaratan terukur atau kondisi yang harus dipenuhi agar hasil pemeriksaan/pengujian dapat dinilai memenuhi ketentuan.

Contoh sumber acceptance criteria:
- Kontrak dan project specification.
- Approved design documents.
- Approved ITP.
- Approved test procedure.
- OEM documentation.
- Standar atau kode yang secara resmi diadopsi proyek.
- OPR/BoD jika diterjemahkan menjadi kriteria verifikasi yang jelas.

### 6.1 Contoh Konseptual

| Aktivitas | Apa yang dinilai? | Sumber kriteria |
|---|---|---|
| Pemeriksaan label panel | Kesesuaian identifikasi | Approved drawing / specification |
| Pemeriksaan torque | Nilai dan metode pengencangan | OEM / approved procedure |
| Pengujian insulation resistance | Hasil pengukuran sesuai ketentuan | Standard dan approved procedure |
| Pump functional test | Respons dan parameter operasi | Approved FPT procedure / OEM |
| Alarm test | Alarm muncul sesuai kondisi yang ditentukan | Alarm matrix / approved test procedure |

Tabel tersebut tidak memberikan nilai numerik karena nilai penerimaan harus berasal dari dokumen proyek dan equipment yang tepat.

### 6.2 Mengapa Tidak Boleh Menebak Acceptance Criteria?

Dua equipment yang tampak serupa dapat memiliki:
- Rating berbeda.
- Material berbeda.
- Instruksi OEM berbeda.
- Kondisi operasi berbeda.
- Persyaratan kontrak berbeda.

Menggunakan angka dari internet atau proyek lain tanpa verifikasi dapat menyebabkan hasil yang salah dan berisiko terhadap keselamatan.

Jika acceptance criteria tidak tersedia atau ambigu:
1. Jangan membuat angka sendiri.
2. Catat pertanyaan dan referensi dokumen.
3. Eskalasikan kepada Commissioning Engineer/Lead.
4. Gunakan RFI/TQ atau jalur klarifikasi resmi.
5. Lanjutkan setelah instruksi atau kriteria yang sah tersedia.

---

## 7. Status Hasil: PASS, FAIL, HOLD, dan N/A

Status berikut lazim digunakan, tetapi definisi resmi dan cara penggunaannya harus mengikuti form serta prosedur proyek.

| Status | Makna umum | Contoh |
|---|---|---|
| PASS | Kriteria yang berlaku terpenuhi dan bukti memadai | Hasil test sesuai acceptance criteria |
| FAIL | Kriteria tidak terpenuhi | Hasil di luar batas penerimaan |
| HOLD | Aktivitas belum dapat disimpulkan atau harus dihentikan sementara | Dokumen belum disetujui atau kondisi tidak aman |
| N/A | Item tidak berlaku untuk lingkup tersebut | Item tidak terdapat pada konfigurasi equipment |

### Hal yang perlu diperhatikan

- PASS harus didukung bukti.
- FAIL harus dicatat secara jujur dan ditindaklanjuti.
- HOLD bukan cara untuk menyembunyikan kegagalan; status ini menunjukkan aktivitas belum dapat diselesaikan atau diputuskan.
- N/A harus memiliki alasan dan, bila disyaratkan, persetujuan.
- Jangan mengubah FAIL menjadi PASS hanya karena pekerjaan sudah selesai diperbaiki. Lakukan verifikasi atau retest sesuai prosedur.

---

## 8. Test Instrument dan Calibration

Hasil pengujian hanya dapat dipercaya jika alat ukur sesuai, digunakan dengan benar, dan statusnya memenuhi persyaratan.

### 8.1 Contoh Alat Ukur

| Alat | Penggunaan umum |
|---|---|
| Digital Multimeter (DMM) | Pengukuran besaran listrik tertentu sesuai rating alat |
| Clamp Meter | Pengukuran arus tanpa membuka rangkaian, sesuai jenis alat |
| Insulation Resistance Tester | Pengujian tahanan isolasi |
| Earth Resistance Tester | Pengukuran tahanan pembumian dengan metode yang sesuai |
| Torque Wrench | Pengencangan dengan nilai torsi terkontrol |
| Pressure Gauge / Calibrator | Pengukuran atau verifikasi tekanan |
| Temperature Probe | Pengukuran temperatur |
| Anemometer | Pengukuran kecepatan udara |
| Flow Meter | Pengukuran aliran |
| Vibration Meter | Pengukuran getaran |
| Sound Level Meter | Pengukuran tingkat kebisingan |

Alat harus memiliki rating, rentang, resolusi, akurasi, dan kategori keselamatan yang sesuai dengan aktivitas.

### 8.2 Calibration

Calibration adalah proses membandingkan indikasi alat ukur terhadap standar acuan yang sesuai untuk mengetahui karakteristik metrologinya.

Periksa:
- Instrument ID atau serial number.
- Identitas alat dan rentang pengukuran.
- Calibration certificate.
- Tanggal kalibrasi dan masa berlaku sesuai prosedur.
- Kondisi fisik alat.
- Status baterai, probe, kabel, dan aksesori.
- Kesesuaian alat dengan metode pengujian.

Kalibrasi tidak berarti alat pasti bebas dari kesalahan dalam setiap penggunaan. Teknik pengukuran, kondisi lingkungan, resolusi, ketidakpastian, dan kondisi alat tetap perlu diperhatikan.

### 8.3 Traceability Alat Ukur

Pada test record, cantumkan instrument ID dan informasi kalibrasi yang diminta form proyek. Dengan demikian, hasil pengujian dapat ditelusuri ke alat yang digunakan.

---

## 9. Kondisi Pengujian dan Kualitas Data

Hasil pengukuran dapat dipengaruhi oleh kondisi saat pengujian.

Contoh kondisi yang perlu dicatat jika relevan:
- Tanggal dan waktu.
- Temperatur dan kelembapan lingkungan.
- Tegangan suplai.
- Beban equipment.
- Tekanan sistem.
- Flow rate.
- Posisi valve.
- Mode operasi.
- Kondisi sistem sebelum pengujian.
- Status equipment lain yang memengaruhi hasil.

Contoh: hasil pengukuran temperatur ruang tanpa mencatat kondisi beban IT dan status sistem pendinginan mungkin tidak cukup untuk menjelaskan performa ruang pada kondisi operasi tertentu.

**Good data practice:**
1. Catat nilai aktual, bukan hanya status PASS/FAIL.
2. Gunakan satuan yang benar.
3. Catat kondisi pengujian.
4. Jangan menghapus hasil awal yang gagal.
5. Catat perubahan, koreksi, dan retest secara terpisah.
6. Pastikan waktu, lokasi, equipment ID, dan referensi dokumen jelas.

---

## 10. Dari Inspection hingga Acceptance: Alur Umum

```text
1. Review Dokumen dan Persyaratan
                 |
                 v
2. Pastikan Kesiapan dan Keselamatan
                 |
                 v
3. Lakukan Inspection
                 |
                 v
4. Catat Kondisi dan Temuan
                 |
                 v
5. Lakukan Testing (jika disyaratkan)
                 |
                 v
6. Catat Data Aktual dan Bukti
                 |
                 v
7. Bandingkan dengan Acceptance Criteria
                 |
                 v
8. Tentukan Status Sesuai Prosedur
          /      |       \
       PASS     FAIL     HOLD
         |        |        |
         v        v        v
     Review   Deficiency  Klarifikasi /
     & record  & correction readiness
         |
         v
   Approval / Acceptance
   oleh pihak berwenang
```

Alur ini bersifat konseptual. Urutan, titik witness/hold, approval, dan kewenangan penerimaan mengikuti ITP serta prosedur proyek.

---

## 11. Contoh Penerapan pada Sistem MEP

### 11.1 Electrical — LV Distribution Panel

**Contoh inspection:**
- Memeriksa nameplate.
- Memeriksa identitas panel dan circuit.
- Memeriksa kondisi enclosure.
- Memeriksa cable gland dan label.
- Memeriksa akses dan clearance.
- Memeriksa dokumen inspeksi dan sertifikat yang relevan.

**Contoh testing:**
- Pemeriksaan continuity sesuai lingkup.
- Insulation resistance test sesuai prosedur.
- Functional operation test.
- Verification indikasi dan alarm.
- Pengujian proteksi oleh personel yang kompeten dan berwenang sesuai prosedur.

**Bukti yang mungkin diperlukan:**
- Approved drawing.
- Vendor documentation.
- Installation checklist.
- Test sheet.
- Instrument ID dan calibration record.
- Foto dan laporan temuan.

**Batas penting:** Pemeriksaan visual tidak membuktikan integritas listrik internal. Pengujian listrik harus dilakukan oleh personel berwenang dengan isolasi dan kontrol keselamatan yang sesuai.

### 11.2 Mechanical — Chilled Water Pump

**Contoh inspection:**
- Memeriksa tag dan nameplate.
- Memeriksa foundation dan support.
- Memeriksa sambungan pipa.
- Memeriksa valve dan arah aliran.
- Memeriksa kondisi coupling guard.
- Memeriksa dokumen alignment jika disyaratkan.

**Contoh testing:**
- Pemeriksaan arah rotasi sesuai prosedur.
- Pemeriksaan kebocoran.
- Pengukuran tekanan dan flow.
- Pengukuran temperatur dan getaran.
- Functional test dan respons kontrol.

**Bukti yang mungkin diperlukan:**
- Approved P&ID.
- GA drawing.
- Vendor manual.
- Installation checklist.
- Pre-commissioning record.
- Approved test procedure dan test report.

### 11.3 Plumbing — Piping System

**Contoh inspection:**
- Memeriksa material dan identifikasi pipa.
- Memeriksa support dan hanger.
- Memeriksa valve dan akses.
- Memeriksa kondisi sambungan.
- Memeriksa jalur terhadap drawing.

**Contoh testing:**
- Pressure test.
- Leak test.
- Flushing verification.
- Flow test.
- Valve operation test.

**Bukti yang mungkin diperlukan:**
- Approved P&ID.
- Piping layout/isometric.
- Material record.
- Approved test procedure.
- Pressure test record.
- Flushing report.

### 11.4 Controls — BMS Point Verification

**Contoh inspection:**
- Memeriksa tag sensor.
- Memeriksa lokasi pemasangan.
- Memeriksa label kabel dan panel kontrol.
- Memeriksa point list dan wiring reference.

**Contoh testing:**
- Membandingkan input sensor dengan alat referensi.
- Memastikan point terbaca di controller/BMS.
- Memeriksa alarm dan status.
- Menguji command atau interlock sesuai prosedur.

**Bukti yang mungkin diperlukan:**
- Approved point list.
- Control schematic.
- Sequence of Operation.
- Alarm matrix.
- Point-to-point test sheet.
- FPT report.

---

## 12. Menangani Deficiency dan Retesting

Ketika hasil inspection atau testing tidak memenuhi persyaratan, temuan harus dicatat dan ditangani melalui proses proyek.

### 12.1 Informasi Deficiency

Catatan temuan yang baik biasanya mencakup:
- Deficiency ID.
- Tanggal ditemukan.
- Lokasi.
- Equipment ID.
- Disiplin.
- Deskripsi kondisi aktual.
- Persyaratan atau dokumen referensi.
- Foto atau bukti.
- Kategori/prioritas sesuai sistem proyek.
- Pihak yang ditugaskan.
- Target penyelesaian.
- Status.
- Bukti tindakan koreksi.
- Hasil verifikasi atau retest.
- Penutupan oleh pihak berwenang.

### 12.2 Retesting

Setelah tindakan koreksi, verifikasi ulang dilakukan sesuai prosedur yang berlaku.

Hal yang perlu dijaga:
- Simpan hasil pengujian awal.
- Catat tindakan koreksi.
- Gunakan prosedur dan revisi yang berlaku.
- Catat data retest secara terpisah.
- Pastikan lingkup retest memadai untuk membuktikan masalah telah diselesaikan.
- Dapatkan review/approval sesuai kewenangan proyek.

Jangan menghapus sejarah kegagalan dari rekaman Commissioning.

---

## 13. Keselamatan dalam Inspection dan Testing

Sebelum aktivitas dimulai, pahami bahaya dan kontrol yang relevan.

Contoh bahaya:
- Sengatan listrik dan arc flash.
- Energi tersimpan pada kapasitor, baterai, atau sistem mekanis.
- Tekanan pada pipa dan vessel.
- Permukaan panas atau dingin.
- Rotating equipment.
- Kebocoran fluida dan bahan kimia.
- Ketinggian dan benda jatuh.
- Ruang terbatas.
- Kebisingan.
- Aktivitas simultan dari tim lain.

Prinsip keselamatan:
1. Ikuti Permit to Work dan risk assessment/JSA.
2. Terapkan LOTO sesuai prosedur dan otorisasi.
3. Pastikan personel memiliki kompetensi dan izin yang diperlukan.
4. Gunakan PPE sesuai penilaian risiko.
5. Gunakan alat ukur yang tepat dan dalam kondisi layak.
6. Pastikan area kerja dan komunikasi aman.
7. Jangan melakukan switching, energization, bypass interlock, atau simulasi gangguan tanpa otorisasi dan prosedur yang disetujui.
8. Hentikan pekerjaan dan eskalasikan jika kondisi tidak aman.

Modul ini bukan instruksi kerja untuk melakukan pengujian listrik, tekanan, atau startup. Langkah teknis rinci hanya boleh mengikuti prosedur yang disetujui, instruksi OEM, dan pengawasan personel berwenang.

---

## 14. Checklist Ringkas Commissioning Technician

### Sebelum Inspection / Testing
- [ ] Scope aktivitas dipahami.
- [ ] Dokumen dan revisi telah diverifikasi.
- [ ] Acceptance criteria tersedia.
- [ ] Equipment dan area teridentifikasi.
- [ ] Pre-requisite pekerjaan telah dipenuhi.
- [ ] Permit dan risk assessment tersedia jika diwajibkan.
- [ ] LOTO/isolation dikonfirmasi jika relevan.
- [ ] Alat ukur sesuai dan status kalibrasinya memenuhi ketentuan.
- [ ] Witness/hold point telah dikoordinasikan.

### Selama Aktivitas
- [ ] Metode mengikuti prosedur yang disetujui.
- [ ] Kondisi awal dicatat.
- [ ] Data aktual dicatat lengkap dengan satuan.
- [ ] Foto/bukti diambil sesuai aturan.
- [ ] Penyimpangan dicatat.
- [ ] Tidak ada perubahan prosedur atau setting tanpa otorisasi.

### Setelah Aktivitas
- [ ] Hasil dibandingkan dengan acceptance criteria.
- [ ] Status dicatat sesuai prosedur.
- [ ] Deficiency dibuat jika diperlukan.
- [ ] Data dan bukti lengkap.
- [ ] Test sheet diperiksa.
- [ ] Hasil diserahkan untuk review/approval.
- [ ] Area dikembalikan ke kondisi aman sesuai prosedur.

---

## 15. Latihan Pemahaman

### A. Pertanyaan

1. Apa perbedaan inspection dan testing?
2. Mengapa visual inspection tidak cukup untuk membuktikan kualitas koneksi listrik?
3. Apa perbedaan verification dan validation?
4. Siapa yang menetapkan acceptance criteria dalam suatu proyek?
5. Mengapa instrument ID perlu dicatat dalam test report?
6. Apa perbedaan pengukuran grounding continuity dan earth resistance?
7. Apa arti HOLD dan kapan status tersebut dapat digunakan?
8. Mengapa hasil awal yang FAIL tidak boleh dihapus setelah retest PASS?
9. Apa yang harus dilakukan jika acceptance criteria tidak tersedia?
10. Mengapa testing harus mempertimbangkan kondisi operasi dan beban equipment?

### B. Studi Kasus

**Kasus 1 — Panel Terlihat Baik**

Panel LV terlihat rapi dan tidak ada kerusakan fisik. Seseorang menyatakan panel sudah siap dioperasikan.

- Apa yang sudah dibuktikan oleh visual inspection?
- Apa yang belum dibuktikan?
- Dokumen dan pemeriksaan lanjutan apa yang perlu ditinjau sesuai prosedur proyek?

**Kasus 2 — Alat Ukur Kedaluwarsa**

Teknisi menemukan alat ukur dengan label kalibrasi yang sudah melewati tanggal yang tercantum.

- Apa tindakan yang tepat?
- Apakah hasil pengukuran boleh langsung digunakan?
- Siapa yang perlu diberi tahu?

**Kasus 3 — Hasil di Luar Kriteria**

Dalam pengujian pompa, hasil aktual tidak memenuhi acceptance criteria pada prosedur.

- Bagaimana hasil harus dicatat?
- Apakah teknisi boleh mengubah batas penerimaan?
- Apa proses berikutnya sebelum retest?

**Kasus 4 — Kondisi Tidak Aman**

Saat persiapan pengujian, ditemukan pekerjaan lain berlangsung di area yang sama dan berpotensi menimbulkan konflik aktivitas.

- Apa yang harus dilakukan sebelum melanjutkan?
- Mengapa koordinasi dan izin kerja penting?

### C. Tugas Praktik

Buat satu contoh inspection record dan satu test record sintetis untuk equipment pilihan, misalnya panel LV, UPS, pompa chilled water, atau sensor BMS.

Pastikan setiap record memiliki:
- Equipment ID dan lokasi.
- Referensi dokumen dan revisi.
- Aktivitas yang dilakukan.
- Kriteria atau referensi penerimaan.
- Hasil aktual.
- Instrument ID jika menggunakan alat ukur.
- Status.
- Bukti pendukung.
- Nama pelaksana dan reviewer sesuai format latihan.

Gunakan data fiktif yang jelas diberi label **SIMULASI / TRAINING ONLY**. Jangan membuat hasil simulasi seolah-olah merupakan hasil pengujian proyek nyata.

---

## 16. Glosarium

| Istilah | Penjelasan |
|---|---|
| Inspection | Pemeriksaan kondisi atau kesesuaian |
| Testing | Pengujian dengan memberikan kondisi/input dan mengamati respons |
| Verification | Pembuktian bahwa persyaratan yang ditetapkan terpenuhi |
| Validation | Pembuktian bahwa hasil memenuhi kebutuhan penggunaan |
| Acceptance | Keputusan penerimaan formal |
| Acceptance Criteria | Kriteria yang harus dipenuhi |
| Actual Result | Hasil aktual dari pemeriksaan/pengujian |
| Calibration | Proses membandingkan alat ukur dengan standar acuan |
| Traceability | Kemampuan menelusuri hasil ke persyaratan dan bukti |
| Witness Point | Titik aktivitas yang perlu disaksikan pihak terkait sesuai ITP |
| Hold Point | Titik aktivitas yang tidak boleh dilanjutkan sebelum pelepasan/approval yang disyaratkan |
| Deficiency | Temuan atau kekurangan yang perlu ditindaklanjuti |
| Retest | Pengujian ulang setelah tindakan koreksi atau sesuai kebutuhan |
| LOTO | Lockout/Tagout untuk pengendalian energi berbahaya |
| JSA | Job Safety Analysis |
| PTW | Permit to Work |
| FPT | Functional Performance Test |
| IST | Integrated Systems Test |

---

## 17. Ringkasan Modul

Poin utama Module 07:

1. Inspection memeriksa kondisi atau kesesuaian; testing menguji respons.
2. Verification membuktikan pemenuhan persyaratan; validation menilai kesesuaian terhadap kebutuhan penggunaan.
3. Acceptance merupakan keputusan formal oleh pihak yang berwenang.
4. Setiap aktivitas harus memiliki referensi dan acceptance criteria yang sah.
5. Alat ukur harus sesuai, layak, dan memenuhi persyaratan kalibrasi.
6. Data aktual dan kondisi pengujian harus dicatat dengan lengkap.
7. PASS, FAIL, HOLD, dan N/A harus digunakan sesuai definisi proyek.
8. Temuan harus ditangani melalui deficiency dan retesting yang dapat ditelusuri.
9. Keselamatan dan otorisasi selalu menjadi prasyarat aktivitas.

> **Mindset Commissioning Technician:** “Saya tidak hanya melihat apakah equipment tampak baik atau bisa menyala. Saya memastikan setiap pemeriksaan dan pengujian memiliki tujuan, metode, kriteria, bukti, serta hasil yang dapat ditelusuri.”

---

## 18. Referensi dan Dokumen Acuan

Gunakan referensi berikut sesuai edisi dan penerapan yang ditetapkan proyek:

- Project Commissioning Plan.
- Approved Inspection and Test Plan (ITP).
- Approved Inspection Checklist.
- Approved Pre-Commissioning, Startup, FPT, dan IST Procedures.
- Project Technical Specifications.
- Approved Design Drawings dan Vendor Submittals.
- OEM Installation, Operation, and Maintenance Manuals.
- Calibration Certificates dan prosedur pengendalian alat ukur.
- Project Quality Plan dan Non-Conformance Procedure.
- Project Safety Plan, Permit to Work, Risk Assessment/JSA, dan LOTO Procedure.
- ISO 9001 — Quality Management Systems.
- ASHRAE Guideline 0 — The Commissioning Process (periksa edisi yang berlaku).
- ASHRAE Standard 202 — Commissioning Process for Buildings and Systems (periksa edisi yang berlaku).

**Catatan:** Referensi umum tidak menggantikan persyaratan kontrak, prosedur proyek, standar yang diadopsi, maupun instruksi OEM. Jika terdapat konflik atau ketidakjelasan, gunakan jalur klarifikasi resmi.
