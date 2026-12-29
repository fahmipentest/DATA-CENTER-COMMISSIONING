[06_COMMISSIONING_DOCUMENTS_DOCUMENT_CONTROL.md](https://github.com/user-attachments/files/36970880/06_COMMISSIONING_DOCUMENTS_DOCUMENT_CONTROL.md)
# MODULE 06 — COMMISSIONING DOCUMENTS & DOCUMENT CONTROL

> **Kategori:** Data Center Commissioning — Theory  
> **Disiplin:** Electrical, Mechanical, Plumbing, Controls/BMS/EPMS  
> **Level:** Fundamental hingga intermediate  
> **Tujuan:** Memahami dokumen yang digunakan selama proses Commissioning dan cara mengendalikan dokumen agar pekerjaan lapangan dilakukan berdasarkan informasi yang benar, terbaru, disetujui, dan dapat ditelusuri.

---

## 1. Tujuan Pembelajaran

Setelah mempelajari modul ini, Anda diharapkan mampu:

1. Menjelaskan fungsi dokumen utama dalam proyek Data Center Commissioning.
2. Membedakan dokumen desain, dokumen vendor, dokumen inspeksi, dokumen pengujian, dan dokumen handover.
3. Menjelaskan revision, status dokumen, transmittal, document register, dan superseded document.
4. Memeriksa apakah dokumen yang akan digunakan di lapangan merupakan revisi yang berlaku.
5. Mencatat referensi dokumen secara akurat pada checklist, test sheet, dan laporan.
6. Memahami tindakan yang harus dilakukan ketika menemukan dokumen yang tidak sesuai, saling bertentangan, atau belum disetujui.
7. Menjaga traceability antara persyaratan, desain, instalasi, pengujian, hasil, dan handover.

> **Prinsip utama:** Commissioning bukan hanya melakukan pemeriksaan dan pengujian. Setiap aktivitas harus memiliki dasar dokumen yang jelas dan bukti hasil yang dapat ditelusuri.

---

## 2. Mengapa Dokumen Sangat Penting dalam Commissioning?

Bayangkan sebuah tim Commissioning Technician sedang memeriksa instalasi panel LV di ruang elektrikal. Di lokasi terdapat dua gambar:

- Gambar pertama menunjukkan jalur kabel masuk dari sisi atas panel.
- Gambar kedua menunjukkan jalur kabel masuk dari sisi bawah panel.

Jika teknisi menggunakan gambar lama, pemeriksaan dapat menghasilkan kesimpulan yang keliru. Bahkan, pekerjaan bisa dilakukan berdasarkan konfigurasi yang sudah tidak berlaku.

Dokumen membantu tim menjawab pertanyaan berikut:

- **Apa yang harus dipenuhi?** — persyaratan Owner dan spesifikasi proyek.
- **Bagaimana sistem dirancang?** — drawing, design document, dan sequence of operation.
- **Apa yang dipasok?** — vendor submittal dan datasheet.
- **Bagaimana instalasi diperiksa?** — ITP dan installation checklist.
- **Bagaimana pengujian dilakukan?** — test procedure dan test sheet yang disetujui.
- **Apa hasilnya?** — inspection record, test report, dan deficiency register.
- **Apa yang diserahkan kepada Operator?** — as-built drawing, O&M manual, dan handover records.

Dokumen juga melindungi traceability. Ketika seseorang bertanya mengapa sebuah hasil dinyatakan PASS, tim dapat menunjukkan persyaratan, prosedur, alat ukur, data aktual, dan persetujuan yang menjadi dasar keputusan tersebut.

---

## 3. Kelompok Dokumen Commissioning

Dokumen dapat dikelompokkan berdasarkan fungsi dan tahap penggunaannya. Nama, format, serta status dokumen dapat berbeda antarproyek.

### 3.1 Dokumen Persyaratan dan Dasar Desain

| Dokumen | Fungsi | Contoh informasi |
|---|---|---|
| Owner's Project Requirements (OPR) | Menjelaskan kebutuhan dan tujuan Owner | Kapasitas, availability, efisiensi, operasi |
| Basis of Design (BoD) | Menjelaskan dasar dan asumsi desain | Filosofi redundansi, kondisi desain, perhitungan |
| Project Specification | Menentukan persyaratan teknis dan mutu | Material, rating, standar, acceptance criteria |
| Design Criteria | Menjelaskan kriteria yang digunakan dalam desain | Suhu desain, beban, faktor desain |
| Design Narrative | Menjelaskan konsep dan cara kerja sistem | Filosofi distribusi daya dan pendinginan |

**Catatan:** OPR dan BoD saling berkaitan, tetapi bukan dokumen yang sama. OPR menyatakan kebutuhan Owner; BoD menjelaskan pendekatan desain untuk memenuhi kebutuhan tersebut.

### 3.2 Dokumen Desain dan Engineering

| Dokumen | Kegunaan dalam Commissioning |
|---|---|
| Single Line Diagram (SLD) | Memahami jalur distribusi listrik dan hubungan peralatan |
| Electrical Layout | Memeriksa lokasi dan tata letak peralatan listrik |
| Cable Schedule | Memeriksa identitas, ukuran, asal-tujuan kabel, dan informasi terkait |
| Wiring Diagram | Memahami koneksi kabel dan terminal |
| Schematic Diagram | Memahami rangkaian kontrol atau proteksi |
| General Arrangement (GA) | Memeriksa dimensi dan susunan peralatan |
| P&ID | Memahami jalur pipa, valve, instrumentasi, dan hubungan proses |
| Mechanical Layout | Memeriksa posisi equipment dan jalur mekanikal |
| Control Diagram | Memahami hubungan kontrol antarperangkat |
| Sequence of Operation (SOO) | Memahami urutan operasi sistem |
| BMS/EPMS Point List | Memeriksa daftar data point yang dimonitor atau dikontrol |
| Alarm Matrix | Memahami kondisi alarm, prioritas, dan respons yang dirancang |

**Contoh:** Ketika memeriksa pompa chilled water, teknisi dapat menggunakan P&ID untuk memahami jalur pipa dan valve, GA untuk memeriksa penempatan pompa, serta SOO untuk memahami urutan operasi. Dokumen yang digunakan harus sesuai dengan status dan revisi yang berlaku.

### 3.3 Dokumen Vendor dan Equipment

| Dokumen | Fungsi |
|---|---|
| Vendor Submittal | Data teknis peralatan yang diajukan vendor |
| Datasheet | Rating dan karakteristik teknis equipment |
| Technical Manual | Petunjuk teknis dari manufacturer |
| Installation Manual | Persyaratan pemasangan |
| Operation Manual | Petunjuk pengoperasian |
| Maintenance Manual | Petunjuk perawatan |
| Factory Test Procedure | Metode pengujian di pabrik |
| Factory Acceptance Test (FAT) Report | Catatan hasil pengujian pabrik |
| Certificate / Compliance Record | Bukti kesesuaian atau sertifikasi sesuai lingkupnya |
| Warranty Document | Ketentuan garansi |

Contoh equipment yang memiliki dokumen vendor: transformer, switchgear, UPS, battery system, generator, chiller, CRAH/CRAC, pump, cooling tower, valve, dan fire protection equipment.

Periksa kesesuaian antara equipment yang terpasang dengan dokumen yang disetujui. Jangan menganggap datasheet generik otomatis mewakili konfigurasi unit yang benar-benar dikirim ke proyek.

### 3.4 Dokumen Inspeksi dan Instalasi

| Dokumen | Fungsi |
|---|---|
| Inspection and Test Plan (ITP) | Menetapkan tahapan inspeksi/pengujian, kriteria, dan titik kontrol |
| Installation Checklist | Mencatat pemeriksaan pemasangan |
| Material Inspection Record | Mencatat pemeriksaan material |
| Receiving Inspection | Mencatat kondisi dan kesesuaian barang saat diterima |
| Torque Record | Mencatat hasil pemeriksaan/pengencangan torsi sesuai prosedur |
| Cable Test Record | Mencatat hasil pengujian kabel |
| Grounding Inspection Record | Mencatat hasil pemeriksaan sistem grounding |
| Alignment Record | Mencatat pemeriksaan alignment, jika relevan |
| Flushing / Cleaning Record | Mencatat aktivitas pembersihan sistem perpipaan, jika termasuk lingkup |

ITP biasanya mengidentifikasi aktivitas, referensi prosedur, acceptance criteria, pihak yang bertanggung jawab, serta titik kontrol seperti Hold Point atau Witness Point. Arti dan mekanisme setiap titik harus mengikuti ITP dan prosedur proyek.

### 3.5 Dokumen Pre-Commissioning, Startup, dan Testing

| Dokumen | Fungsi |
|---|---|
| Pre-Commissioning Checklist | Memastikan kesiapan awal sebelum startup |
| Startup Procedure | Menjelaskan prosedur startup yang disetujui |
| Functional Performance Test (FPT) Procedure | Menjelaskan metode pengujian fungsi/performa |
| Integrated Systems Test (IST) Procedure | Menjelaskan skenario pengujian antarsistem |
| Test Sheet / Data Sheet | Formulir pencatatan data aktual |
| Calibration Certificate | Bukti status kalibrasi alat ukur |
| Test Report | Ringkasan metode, kondisi, hasil, dan kesimpulan pengujian |
| Permit to Work (PTW) | Otorisasi pekerjaan sesuai sistem izin proyek |
| Risk Assessment / JSA | Identifikasi bahaya dan pengendalian risiko |
| LOTO Record | Catatan isolasi energi sesuai prosedur |

Dokumen keselamatan dan otorisasi bukan formalitas. Sebelum pekerjaan atau pengujian dimulai, pastikan persyaratan izin, isolasi, kompetensi, dan pengawasan telah dipenuhi.

### 3.6 Dokumen Deficiency, Handover, dan Operasional

| Dokumen | Fungsi |
|---|---|
| Deficiency / Punch List Register | Mencatat temuan yang perlu ditindaklanjuti |
| Corrective Action Record | Mencatat tindakan koreksi |
| Retest Record | Mencatat hasil pengujian ulang |
| Non-Conformance Report (NCR) | Mencatat ketidaksesuaian formal sesuai prosedur mutu |
| As-Built Drawing | Menggambarkan kondisi instalasi akhir yang telah diverifikasi |
| O&M Manual | Panduan operasi dan pemeliharaan |
| Training Record | Bukti pelatihan Operator |
| Spare Parts List | Daftar suku cadang |
| Handover Certificate / Record | Bukti serah terima sesuai proses proyek |
| Commissioning Completion Report | Ringkasan status dan hasil Commissioning |

---

## 4. Memahami Document Number dan Identitas Dokumen

Dokumen proyek umumnya memiliki nomor unik. Nomor ini membantu tim mengidentifikasi dokumen dan menghubungkannya dengan register.

Contoh format ilustratif:

`DC01-EL-SLD-001-REV03`

Kemungkinan arti komponennya:

| Bagian | Contoh | Kemungkinan arti |
|---|---|---|
| Project | DC01 | Kode proyek |
| Discipline | EL | Electrical |
| Document Type | SLD | Single Line Diagram |
| Sequence | 001 | Nomor urut |
| Revision | REV03 | Revisi dokumen |

Format tersebut hanya contoh. Jangan mengasumsikan seluruh proyek menggunakan pola yang sama.

Saat mencatat referensi dokumen, usahakan mencantumkan:
- Document number.
- Document title.
- Revision.
- Status atau approval status.
- Tanggal atau identitas penerbitan jika diwajibkan form proyek.

Hindari menulis “mengacu gambar listrik” tanpa nomor dokumen dan revisi, karena referensi tersebut sulit ditelusuri.

---

## 5. Revision dan Status Dokumen

### 5.1 Apa itu Revision?

Revision adalah identitas versi dokumen setelah perubahan. Perubahan dapat terjadi karena:
- Perubahan desain.
- Klarifikasi engineering.
- Perubahan equipment.
- Koordinasi antar-disiplin.
- Temuan lapangan yang disetujui.
- Perubahan persyaratan Owner.

Contoh sederhana:

| Dokumen | Revision | Deskripsi |
|---|---|---|
| Electrical Layout | Rev. 00 | Penerbitan awal |
| Electrical Layout | Rev. 01 | Perubahan lokasi panel |
| Electrical Layout | Rev. 02 | Perubahan rute kabel |

Revisi yang angkanya paling tinggi tidak otomatis boleh digunakan. Pastikan statusnya berlaku untuk tujuan pekerjaan tersebut dan telah diterbitkan melalui jalur document control proyek.

### 5.2 Status Dokumen

Contoh status yang mungkin ditemukan:

| Status | Makna umum |
|---|---|
| For Review | Diajukan untuk ditinjau |
| For Approval | Diajukan untuk persetujuan |
| Approved | Disetujui sesuai tujuan penerbitannya |
| Approved with Comments | Disetujui dengan komentar atau tindak lanjut tertentu |
| For Construction (IFC) | Diterbitkan untuk pelaksanaan konstruksi |
| For Information | Diterbitkan sebagai informasi |
| As-Built | Mencerminkan kondisi akhir terpasang setelah proses verifikasi yang disyaratkan |
| Superseded / Obsolete | Telah digantikan atau tidak berlaku untuk penggunaan yang dimaksud |

**Penting:** Daftar dan arti status di atas bersifat umum. Definisi resmi, kode status, dan izin penggunaan harus mengikuti Document Control Procedure atau Project Execution Plan proyek. Dokumen berstatus Approved belum tentu otomatis menjadi dokumen yang boleh digunakan untuk konstruksi atau pengujian.

### 5.3 Revision Cloud dan Revision History

Pada drawing, perubahan dapat ditandai dengan revision cloud atau simbol lain. Revision history biasanya menjelaskan perubahan yang dilakukan pada setiap revisi.

Teknisi dapat menggunakan informasi tersebut untuk memahami bagian yang berubah. Namun, jangan hanya melihat revision cloud pada satu halaman. Pastikan seluruh drawing set dan referensi terkait merupakan revisi yang berlaku.

---

## 6. Document Register dan Transmittal

### 6.1 Document Register

Document Register adalah daftar pengendalian dokumen. Register membantu tim mengetahui dokumen apa yang tersedia, revisinya, statusnya, dan lokasi penyimpanannya.

Contoh register sederhana berikut hanya untuk latihan:

| No. | Document Number | Title | Rev. | Status | Discipline | Remarks |
|---:|---|---|---|---|---|---|
| 1 | DC01-EL-SLD-001 | LV Single Line Diagram | 03 | IFC | Electrical | Referensi distribusi LV |
| 2 | DC01-ME-PID-004 | Chilled Water P&ID | 02 | Approved | Mechanical | Periksa status penggunaan |
| 3 | DC01-EL-ITP-010 | LV Panel Inspection ITP | 01 | Approved | Electrical | Gunakan sesuai lingkup |
| 4 | DC01-CX-FPT-002 | UPS FPT Procedure | 00 | For Review | Commissioning | Jangan diperlakukan sebagai prosedur disetujui |

Dalam proyek nyata, register dapat memuat lebih banyak kolom, misalnya:
- Originator.
- Reviewer dan approver.
- Issue date.
- Submission date.
- Transmittal number.
- Document location.
- Next action.
- Due date.
- Superseded revision.

### 6.2 Transmittal

Transmittal adalah catatan formal pengiriman atau penerbitan dokumen antar-pihak.

Informasi yang lazim dicantumkan:
- Nomor transmittal.
- Pengirim dan penerima.
- Tanggal pengiriman.
- Daftar dokumen.
- Nomor dan revisi setiap dokumen.
- Tujuan pengiriman.
- Status atau tindakan yang diminta.

Mengapa transmittal penting? Karena tim dapat membuktikan dokumen mana yang dikirim, kapan dikirim, kepada siapa, dan untuk tujuan apa.

---

## 7. Document Hierarchy dan Konflik Dokumen

Dalam proyek, beberapa dokumen dapat memberikan informasi yang terlihat berbeda. Contohnya:
- Project Specification menyebut persyaratan tertentu.
- Vendor datasheet menunjukkan rating equipment.
- Drawing menunjukkan konfigurasi instalasi.
- Test Procedure menetapkan langkah pengujian.

Jangan membuat urutan prioritas universal berdasarkan asumsi pribadi. **Urutan keberlakuan dokumen harus ditentukan oleh kontrak, spesifikasi proyek, dan prosedur pengendalian dokumen.** Dokumen tertentu juga dapat memiliki fungsi berbeda sehingga tidak selalu dapat dibandingkan secara langsung.

### Apa yang dilakukan jika dokumen bertentangan?

1. Hentikan penggunaan informasi yang diragukan untuk keputusan atau pekerjaan yang terdampak.
2. Catat nomor dokumen, revisi, halaman, detail, dan lokasi konflik.
3. Informasikan kepada Commissioning Lead/Engineer atau atasan sesuai jalur proyek.
4. Ajukan Technical Query (TQ), Request for Information (RFI), atau mekanisme klarifikasi resmi yang berlaku.
5. Tunggu jawaban atau instruksi tertulis dari pihak yang berwenang.
6. Pastikan jawaban telah diterbitkan atau diakomodasi ke dokumen terkendali sebelum melanjutkan aktivitas yang terdampak.

Jangan mengubah drawing, acceptance criteria, setting, atau prosedur sendiri untuk “menyesuaikan” dokumen yang bertentangan.

---

## 8. Peran Commissioning Technician dalam Document Control

Commissioning Technician bukan selalu pemilik atau approver dokumen. Namun, teknisi memiliki tanggung jawab penting dalam penggunaan dan pencatatan dokumen.

### Sebelum pekerjaan

- Pastikan dokumen tersedia dari sumber resmi proyek.
- Periksa document number, title, revision, dan status.
- Pastikan dokumen sesuai dengan equipment, area, dan lingkup pekerjaan.
- Periksa apakah prosedur, checklist, dan acceptance criteria yang diperlukan sudah disetujui.
- Periksa izin kerja, risk assessment, LOTO, dan persyaratan keselamatan yang berlaku.

### Selama pekerjaan

- Catat referensi dokumen dan revisi pada form yang digunakan.
- Isi data aktual secara jujur dan terbaca.
- Catat tanggal, waktu, lokasi, equipment ID, dan identitas alat ukur jika diminta.
- Lampirkan foto atau bukti lain sesuai aturan proyek.
- Catat penyimpangan dan kondisi tidak normal; jangan mengubah hasil agar terlihat PASS.

### Setelah pekerjaan

- Periksa kelengkapan checklist dan test sheet.
- Pastikan setiap temuan memiliki referensi lokasi dan bukti yang memadai.
- Serahkan catatan kepada pihak yang ditunjuk.
- Ikuti proses review, approval, dan filing proyek.
- Pastikan dokumen lama tidak digunakan kembali secara tidak sengaja.

### Batas kewenangan

Teknisi tidak boleh secara mandiri:
- Mengubah acceptance criteria.
- Mengubah prosedur pengujian yang telah disetujui.
- Mengubah desain atau drawing resmi.
- Mengubah setting proteksi atau kontrol tanpa otorisasi.
- Melakukan energization, switching, atau simulasi gangguan tanpa kompetensi, otorisasi, prosedur, dan pengendalian keselamatan yang sesuai.

---

## 9. Studi Kasus: Teknisi Menemukan Drawing Lama

### Situasi

Anda ditugaskan melakukan pemeriksaan instalasi panel distribusi. Di folder kerja terdapat:
- Drawing Rev. 01 yang sudah dicetak.
- Drawing Rev. 03 yang tercantum pada document register.
- Salinan PDF Rev. 02 yang dikirim melalui pesan informal.

Ketiganya menunjukkan detail yang berbeda.

### Tindakan yang benar

1. Jangan langsung memilih revisi berdasarkan angka saja.
2. Periksa document register dan sistem penerbitan resmi proyek.
3. Pastikan Rev. 03 memang berstatus dan berlaku untuk aktivitas tersebut.
4. Konfirmasi kepada Document Controller atau Commissioning Lead jika ada keraguan.
5. Tandai salinan lama sebagai tidak terkendali atau tarik dari titik kerja sesuai prosedur proyek.
6. Gunakan dokumen yang telah dikonfirmasi berlaku.
7. Catat referensi revisi yang digunakan pada inspection record.

### Pelajaran

Dokumen yang ditemukan di laptop, grup pesan, email lama, atau hasil cetak belum tentu merupakan salinan terkendali. Sumber dan status dokumen harus diverifikasi.

---

## 10. Traceability: Dari Requirement hingga Handover

Traceability berarti kemampuan menelusuri hubungan antara kebutuhan, desain, instalasi, pengujian, hasil, dan bukti.

Contoh alur sederhana untuk UPS:

```text
Owner's Project Requirements (OPR)
                 |
                 v
        Basis of Design (BoD)
                 |
                 v
       Project Specification
                 |
                 v
     Approved Vendor Submittal
                 |
                 v
       Approved Design Drawing
                 |
                 v
       Installation Inspection
                 |
                 v
     Pre-Commissioning Checklist
                 |
                 v
       Approved UPS FPT Procedure
                 |
                 v
          UPS Test Results
                 |
                 v
       Deficiency / Retest Record
                 |
                 v
       Commissioning Completion
                 |
                 v
        Handover Documentation
```

Diagram ini adalah gambaran konseptual. Alur aktual dan dokumen wajib harus mengikuti Commissioning Plan serta prosedur proyek.

Contoh pertanyaan traceability:
- Persyaratan mana yang sedang diverifikasi?
- Drawing dan revisi apa yang menjadi referensi?
- Checklist atau test procedure mana yang digunakan?
- Siapa yang melaksanakan dan menyaksikan pengujian?
- Alat ukur apa yang digunakan dan bagaimana status kalibrasinya?
- Di mana data aktual dan bukti pengujian disimpan?
- Apakah deficiency telah ditutup dan retest telah diterima?

---

## 11. Contoh Pencatatan Referensi pada Test Sheet

Contoh berikut bersifat ilustratif, bukan form atau kriteria penerimaan resmi proyek.

| Field | Contoh isian |
|---|---|
| Equipment | UPS-01 |
| Location | Electrical Room A |
| Test Activity | Pemeriksaan indikasi status |
| Reference Drawing | DC01-EL-SLD-001 |
| Drawing Revision | Rev. 03 |
| Test Procedure | DC01-CX-FPT-002 |
| Procedure Revision | Rev. 01 |
| Instrument ID | MTR-014 |
| Calibration Due Date | Sesuai label/sertifikat alat |
| Actual Result | Dicatat sesuai hasil pengamatan |
| Status | PASS / FAIL / HOLD / N/A sesuai prosedur |
| Technician | Nama/ID petugas sesuai aturan proyek |
| Date & Time | Tanggal dan waktu pelaksanaan |
| Witness / Reviewer | Sesuai ITP dan prosedur proyek |

Jangan mengisi hasil, status, atau tanda tangan sebelum aktivitas benar-benar dilakukan dan bukti yang diperlukan tersedia.

---

## 12. Document Review Checklist untuk Commissioning Technician

Sebelum menggunakan dokumen, lakukan pemeriksaan berikut:

- [ ] Apakah document number dan title sesuai dengan pekerjaan?
- [ ] Apakah equipment ID dan lokasi sesuai?
- [ ] Apakah revision telah diverifikasi melalui sumber resmi?
- [ ] Apakah status dokumen mengizinkan penggunaannya untuk aktivitas ini?
- [ ] Apakah seluruh halaman dan lampiran tersedia?
- [ ] Apakah referensi silang masih sesuai?
- [ ] Apakah dokumen memiliki approval yang disyaratkan?
- [ ] Apakah acceptance criteria dinyatakan dengan jelas?
- [ ] Apakah alat ukur dan persyaratan kalibrasi telah ditentukan?
- [ ] Apakah permit, risk assessment, dan LOTO yang diperlukan tersedia?
- [ ] Apakah konflik atau komentar yang belum terselesaikan telah ditangani?
- [ ] Apakah form hasil pengujian memiliki tempat untuk mencatat data aktual dan bukti?

Jika informasi penting tidak jelas, jangan menebak. Eskalasikan kepada pihak yang berwenang sebelum melanjutkan aktivitas yang terdampak.

---

## 13. Praktik Penamaan dan Penyimpanan File

Setiap proyek dapat memiliki aturan folder dan penamaan sendiri. Contoh pola nama file untuk latihan:

`PROJECT_DISCIPLINE_DOCTYPE_EQUIPMENT_REVISION_STATUS.pdf`

Contoh:

`DC01_EL_FPT_UPS01_REV01_APPROVED.pdf`

Hal-hal yang perlu dijaga:
- Jangan menghapus metadata atau identitas dokumen resmi.
- Jangan mengganti nama dokumen resmi jika prosedur proyek melarangnya.
- Simpan file pada lokasi resmi sesuai hak akses.
- Pisahkan dokumen terkendali dari catatan kerja pribadi.
- Jangan menyimpan hanya satu salinan lokal sebagai satu-satunya sumber.
- Ikuti aturan keamanan informasi dan kerahasiaan proyek.

**Controlled copy** adalah salinan yang distribusi dan revisinya dikendalikan sesuai prosedur proyek. **Uncontrolled copy** umumnya merupakan salinan yang tidak dijamin pembaruannya. Label dan definisi pastinya mengikuti aturan proyek.

---

## 14. Kesalahan Umum yang Harus Dihindari

1. Menggunakan drawing lama karena sudah terlanjur dicetak.
2. Menganggap revisi dengan angka terbesar pasti berlaku.
3. Menggunakan prosedur berstatus For Review untuk melakukan pengujian resmi.
4. Tidak mencantumkan nomor dan revisi dokumen pada test sheet.
5. Mengubah acceptance criteria berdasarkan pengalaman pribadi.
6. Menganggap vendor datasheet menggantikan seluruh persyaratan proyek.
7. Mengirim foto hasil inspeksi tanpa equipment ID, lokasi, atau konteks.
8. Menutup deficiency tanpa bukti koreksi dan verifikasi yang dipersyaratkan.
9. Mengedit dokumen resmi tanpa jalur perubahan yang disetujui.
10. Melanjutkan pekerjaan saat konflik dokumen yang berdampak pada keselamatan atau hasil belum diklarifikasi.

---

## 15. Latihan Pemahaman

### A. Pertanyaan Pilihan / Singkat

1. Apa perbedaan fungsi OPR dan BoD?
2. Apa fungsi Single Line Diagram dalam Commissioning Electrical?
3. Mengapa revision dan status dokumen perlu diperiksa sebelum pekerjaan?
4. Apa fungsi Document Register?
5. Apa perbedaan umum antara test procedure dan test report?
6. Mengapa transmittal penting?
7. Apa yang harus dilakukan ketika drawing dan vendor submittal menunjukkan informasi berbeda?
8. Mengapa hasil pengujian harus dapat ditelusuri ke alat ukur dan sertifikat kalibrasi?
9. Apakah teknisi boleh mengubah acceptance criteria jika menurutnya kriteria tersebut terlalu ketat? Jelaskan.
10. Apa risiko menggunakan uncontrolled copy?

### B. Studi Kasus

**Kasus 1 — Prosedur Belum Disetujui**

Anda menerima UPS FPT Procedure dengan status For Review. Tim meminta Anda memulai pengujian karena jadwal proyek mendesak.

- Apa yang harus Anda periksa?
- Siapa yang harus Anda hubungi?
- Mengapa Anda tidak boleh menganggap prosedur tersebut otomatis boleh digunakan?

**Kasus 2 — Perbedaan Dokumen**

P&ID menunjukkan valve dengan tag tertentu, sedangkan kondisi lapangan dan dokumen vendor menunjukkan tag berbeda.

- Data apa yang perlu dicatat?
- Aktivitas apa yang perlu ditahan atau diklarifikasi?
- Jalur klarifikasi apa yang dapat digunakan sesuai prosedur proyek?

**Kasus 3 — Hasil Tidak Dapat Ditelusuri**

Sebuah test sheet berisi angka pengukuran, tetapi tidak mencantumkan instrument ID, tanggal, lokasi, atau revisi prosedur.

- Mengapa catatan tersebut lemah?
- Informasi apa yang perlu dilengkapi?
- Siapa yang berwenang menilai apakah pengujian perlu diulang?

### C. Tugas Praktik

Ambil satu contoh dokumen latihan yang aman dan tidak bersifat rahasia, misalnya datasheet UPS atau drawing sederhana dari lab/training. Buat tabel identifikasi:

| Item | Hasil identifikasi |
|---|---|
| Document Number | |
| Document Title | |
| Discipline | |
| Revision | |
| Status | |
| Issue Date | |
| Equipment / Area | |
| Referenced Documents | |
| Intended Use | |
| Questions / Clarifications | |

Jangan mengunggah dokumen proyek yang bersifat rahasia ke repositori publik. Gunakan contoh sintetis atau dokumen yang memang diizinkan untuk dibagikan.

---

## 16. Glosarium

| Istilah | Penjelasan sederhana |
|---|---|
| Document Control | Proses mengelola penerbitan, revisi, distribusi, dan penyimpanan dokumen |
| Document Register | Daftar dokumen beserta informasi pengendaliannya |
| Revision | Identitas versi dokumen |
| Transmittal | Catatan formal pengiriman dokumen |
| Controlled Copy | Salinan yang dikendalikan sesuai prosedur |
| Uncontrolled Copy | Salinan yang tidak dijamin pembaruannya |
| Superseded | Dokumen atau revisi yang telah digantikan |
| IFC | Issued for Construction; status penerbitan untuk konstruksi jika didefinisikan demikian oleh proyek |
| ITP | Inspection and Test Plan |
| FAT | Factory Acceptance Test |
| FPT | Functional Performance Test |
| IST | Integrated Systems Test |
| RFI | Request for Information |
| TQ | Technical Query |
| NCR | Non-Conformance Report |
| As-Built | Dokumen yang menggambarkan kondisi akhir terpasang sesuai proses verifikasi proyek |
| Traceability | Kemampuan menelusuri hubungan antara persyaratan, aktivitas, hasil, dan bukti |

---

## 17. Ringkasan Modul

Hal terpenting dari Module 06:

1. Dokumen merupakan dasar untuk merencanakan, melaksanakan, memeriksa, menguji, dan menerima sistem.
2. Commissioning Technician perlu memahami dokumen persyaratan, desain, vendor, inspeksi, testing, deficiency, dan handover.
3. Nomor dokumen, revisi, status, dan sumber penerbitan harus diperiksa sebelum digunakan.
4. Document Register dan Transmittal membantu menjaga kendali dan riwayat distribusi dokumen.
5. Konflik dokumen harus diklarifikasi melalui jalur resmi, bukan diselesaikan dengan asumsi teknisi.
6. Setiap hasil harus memiliki bukti dan referensi yang dapat ditelusuri.
7. Keselamatan, approval, dan acceptance criteria tidak boleh diimprovisasi.

> **Mindset Commissioning Technician:** “Saya tidak hanya memeriksa equipment. Saya memastikan pemeriksaan dilakukan berdasarkan dokumen yang benar, mencatat hasil secara akurat, dan menjaga agar setiap kesimpulan dapat dibuktikan.”

---

## 18. Referensi dan Dokumen Acuan

Gunakan dokumen berikut sebagai kategori referensi. Edisi, penerapan, dan keberlakuannya harus dikonfirmasi melalui kontrak dan dokumen proyek:

- Project Commissioning Plan.
- Project Document Control Procedure.
- Owner's Project Requirements (OPR).
- Basis of Design (BoD).
- Project Technical Specifications.
- Approved drawings dan vendor submittals.
- Approved Inspection and Test Plans (ITP).
- Approved test procedures dan OEM manuals.
- Project safety procedures, Permit to Work, Risk Assessment, dan LOTO procedures.
- ISO 9001 — Quality Management Systems (sebagai referensi sistem manajemen mutu).
- ASHRAE Guideline 0 — The Commissioning Process (periksa edisi yang berlaku).
- ASHRAE Standard 202 — Commissioning Process for Buildings and Systems (periksa edisi yang berlaku).

**Catatan akhir:** Daftar ini bukan pengganti dokumen kontrak atau prosedur proyek. Bila terdapat perbedaan, gunakan mekanisme klarifikasi dan urutan keberlakuan dokumen yang secara resmi ditetapkan proyek.
