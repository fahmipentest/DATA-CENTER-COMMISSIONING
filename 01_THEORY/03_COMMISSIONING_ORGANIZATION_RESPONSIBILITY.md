[03_COMMISSIONING_ORGANIZATION_RESPONSIBILITY.md](https://github.com/user-attachments/files/36970514/03_COMMISSIONING_ORGANIZATION_RESPONSIBILITY.md)
# MODULE 03 — COMMISSIONING ORGANIZATION & RESPONSIBILITY
## Organisasi, Stakeholder, Peran, dan Tanggung Jawab dalam Commissioning Data Center

> **Kategori:** 01 — Theory  
> **Modul:** 03 dari 20  
> **Fokus:** Memahami pihak-pihak yang terlibat dalam Commissioning, tanggung jawabnya, jalur koordinasi, serta posisi Commissioning Technician.  
> **Catatan:** Struktur organisasi dan kewenangan berbeda antarproyek. Kontrak, project organization chart, Commissioning Plan, Responsibility Assignment Matrix (RAM/RACI), prosedur proyek, dan arahan manajemen proyek merupakan acuan resmi.

---

## 1. Tujuan Pembelajaran

Setelah mempelajari modul ini, peserta diharapkan mampu:

1. Menjelaskan mengapa Commissioning membutuhkan koordinasi banyak pihak.
2. Mengidentifikasi stakeholder utama dalam proyek data center.
3. Memahami peran Owner, Project Manager, Design Consultant, Contractor, Vendor/OEM, QA/QC, Commissioning Authority, dan Operations Team.
4. Membedakan fokus QA/QC dengan Commissioning.
5. Memahami konsep organisasi Commissioning dan jalur komunikasi.
6. Menjelaskan RACI/Responsibility Assignment Matrix.
7. Memahami tanggung jawab dan batas kewenangan Commissioning Technician.
8. Menjelaskan proses pelaporan dan eskalasi temuan.

---

## 2. Mengapa Commissioning Membutuhkan Banyak Pihak?

Data center terdiri dari sistem yang saling bergantung: Electrical, Mechanical, Plumbing, Fire Protection, Controls, BMS, dan EPMS. Masalah pada satu sistem dapat memengaruhi sistem lain.

Contohnya, unit pendingin yang tidak bekerja sesuai kebutuhan belum tentu hanya bermasalah pada unitnya. Penyebab dapat berkaitan dengan pasokan listrik, pompa, aliran air, valve, sensor, control logic, BMS, instalasi, atau desain.

Karena itu, Commissioning membutuhkan koordinasi lintas disiplin dan organisasi. Pembagian tanggung jawab yang jelas mencegah pekerjaan tumpang tindih, temuan tidak tertangani, atau aktivitas dilakukan oleh pihak yang tidak berwenang.

**Prinsip dasar:** Commissioning adalah proses kerja tim yang terkoordinasi. Satu orang atau satu departemen tidak dapat secara mandiri menjamin seluruh fasilitas memenuhi persyaratan proyek.

---

## 3. Gambaran Organisasi Proyek

Diagram berikut hanya ilustrasi umum. Struktur aktual dan jalur pelaporan mengikuti organisasi proyek yang disetujui.

```text
                         OWNER / CLIENT
                               |
                               v
                    PROJECT MANAGEMENT TEAM
                               |
              +----------------+----------------+
              |                |                |
              v                v                v
       DESIGN CONSULTANT   MAIN CONTRACTOR   COMMISSIONING
                                                AUTHORITY
              |                |                |
              v         +------+-------+        v
          DESIGNERS   MEP    QA/QC   VENDORS   Cx TEAM
                     SUBCON.          /OEM       |
                                               Cx LEAD
                                                 |
                                          Cx ENGINEERS
                                                 |
                                          Cx TECHNICIANS

                         OPERATIONS TEAM
                               |
                         TRAINING & HANDOVER
```

Pada sebagian proyek, Commissioning Authority (CxA) ditunjuk langsung oleh Owner atau berasal dari organisasi konsultan independen. Pada proyek lain, strukturnya dapat berbeda.

---

## 4. Stakeholder dan Tanggung Jawab Umum

### 4.1 Owner / Client

Owner adalah pihak pemilik atau pengguna fasilitas yang menetapkan kebutuhan bisnis dan operasional.

Tanggung jawab umum:
- Menetapkan kebutuhan dan tujuan proyek.
- Menetapkan atau menyetujui Owner's Project Requirements (OPR).
- Menentukan kebutuhan kapasitas, availability, resilience, dan operasi.
- Menyetujui keputusan penting sesuai kewenangannya.
- Melibatkan tim operasi dalam proses yang diperlukan.
- Menerima hasil proyek sesuai mekanisme kontrak.

**Contoh:** Owner menetapkan kebutuhan redundansi tertentu. Kebutuhan ini harus diterjemahkan ke dalam desain, spesifikasi, strategi pengujian, dan kriteria penerimaan.

### 4.2 Project Manager (PM)

Project Manager mengoordinasikan pelaksanaan proyek agar sesuai ruang lingkup, jadwal, biaya, mutu, dan ketentuan kontrak.

Tanggung jawab umum:
- Mengelola rencana dan jadwal proyek.
- Mengoordinasikan stakeholder dan sumber daya.
- Memantau kemajuan pekerjaan.
- Mengelola isu dan risiko.
- Menjaga jalur komunikasi dan eskalasi.
- Mengoordinasikan penyelesaian pekerjaan dan handover.

**Contoh:** Jadwal FPT UPS dapat bergantung pada kesiapan instalasi, ketersediaan vendor, prosedur yang disetujui, sumber daya, dan izin pengujian. PM membantu koordinasi lintas pihak.

### 4.3 Design Consultant / Engineer of Record (EOR)

Pihak desain bertanggung jawab atas pekerjaan desain dan keputusan engineering sesuai lingkup penugasannya.

Tanggung jawab umum:
- Mengembangkan desain berdasarkan kebutuhan Owner.
- Menyusun gambar dan spesifikasi.
- Menjelaskan design intent.
- Menjawab technical query sesuai kewenangan.
- Mengevaluasi usulan perubahan desain.
- Mendukung penyelesaian masalah desain.

Commissioning Technician dapat mencatat temuan dan menyampaikan informasi teknis. Technician tidak boleh mengubah desain atau menyetujui perubahan engineering di luar kewenangannya.

### 4.4 Main Contractor

Main Contractor melaksanakan dan mengoordinasikan pekerjaan konstruksi sesuai kontrak.

Tanggung jawab umum:
- Mengelola pekerjaan konstruksi.
- Mengoordinasikan subcontractor.
- Menyediakan tenaga kerja dan sumber daya.
- Melaksanakan pekerjaan sesuai gambar dan spesifikasi berlaku.
- Mengelola keselamatan konstruksi sesuai tanggung jawabnya.
- Menyelesaikan pekerjaan dan deficiency konstruksi.
- Menyediakan dokumentasi pekerjaan.

### 4.5 MEP Subcontractor

MEP Subcontractor melaksanakan pekerjaan sesuai disiplin dan lingkup kontrak, misalnya:

- Electrical.
- Mechanical / HVAC.
- Plumbing.
- Fire Protection.
- Controls atau specialist systems.

Subcontractor dapat bertanggung jawab menyiapkan sistem untuk inspeksi dan pengujian, menyediakan personel teknis, menyelesaikan deficiency, serta mendukung retesting sesuai pembagian tanggung jawab proyek.

### 4.6 Vendor / OEM

Vendor memasok peralatan atau sistem. OEM adalah Original Equipment Manufacturer, yaitu produsen asli peralatan.

Contoh peralatan:
- Transformer, switchgear, switchboard.
- UPS dan battery system.
- Generator dan PDU.
- Chiller dan CRAH/CRAC.
- Pump dan control panel.
- Komponen BMS/EPMS.

Bergantung pada kontrak, vendor/OEM dapat:
- Menyediakan technical submittals, datasheet, dan manual.
- Menjelaskan persyaratan instalasi.
- Melaksanakan atau mendukung FAT.
- Memberikan dukungan teknis.
- Melakukan startup atau service tertentu.
- Mendukung pengujian dan troubleshooting.
- Memberikan training, warranty, dan dokumen terkait.

Prosedur peralatan harus mempertimbangkan manual OEM dan prosedur proyek yang disetujui. Jangan mengasumsikan semua peralatan sejenis memiliki prosedur yang sama.

### 4.7 Commissioning Authority (CxA)

CxA adalah pihak atau fungsi yang memimpin, mengelola, mengawasi, atau mengoordinasikan proses Commissioning sesuai lingkup penugasan proyek.

Tanggung jawab yang mungkin termasuk:
- Mengembangkan atau mengoordinasikan Commissioning Plan.
- Mengidentifikasi sistem dalam lingkup Commissioning.
- Mengoordinasikan kebutuhan verifikasi dan pengujian.
- Meninjau prosedur pengujian.
- Memantau pelaksanaan aktivitas Commissioning.
- Memantau deficiency register.
- Memastikan hasil pengujian terdokumentasi.
- Mengoordinasikan pengujian terintegrasi.
- Menyusun atau mengoordinasikan laporan Commissioning dan handover.

CxA tidak otomatis mengambil alih tanggung jawab desain, konstruksi, instalasi, atau keselamatan dari pihak yang memang bertanggung jawab atas pekerjaan tersebut.

### 4.8 Commissioning Manager / Commissioning Lead

Istilah jabatan dapat berbeda. Posisi ini umumnya memimpin atau mengoordinasikan pelaksanaan Commissioning dalam lingkup tim.

Contoh tanggung jawab:
- Mengoordinasikan Commissioning Engineer dan Technician.
- Memastikan kesiapan dokumen dan jadwal pengujian.
- Berkoordinasi dengan contractor, vendor, dan Owner.
- Memantau status pengujian dan deficiency.
- Mengeskalasi isu yang membutuhkan keputusan.
- Memastikan hasil pekerjaan terdokumentasi.

Sebelum suatu pengujian, Lead dapat mengoordinasikan pemeriksaan kesiapan sistem, prosedur yang disetujui, personel, alat ukur, permit, risk assessment, dan koordinasi operasi.

### 4.9 Commissioning Engineer

Commissioning Engineer mendukung aspek teknis dan koordinasi pengujian sesuai disiplin serta lingkup penugasannya.

Contoh tanggung jawab:
- Memahami desain, spesifikasi, dan sequence of operation.
- Meninjau atau menyiapkan test procedure sesuai kewenangan.
- Mengoordinasikan kebutuhan pengujian.
- Menganalisis hasil pengujian.
- Meninjau data dan temuan teknis.
- Mendukung troubleshooting.
- Memastikan dokumentasi pengujian lengkap.
- Berkoordinasi dengan vendor, contractor, dan tim operasi.

Kewenangan persetujuan akhir tetap mengikuti organisasi dan dokumen proyek.

### 4.10 Commissioning Technician

Commissioning Technician adalah personel teknis yang mendukung aktivitas Commissioning di lapangan atau fasilitas pengujian, sesuai kompetensi, penugasan, prosedur, dan otorisasi.

**Sebelum aktivitas**, Technician dapat:
1. Membaca scope pekerjaan dan checklist.
2. Memahami identitas serta lokasi peralatan.
3. Memastikan dokumen/revisi yang digunakan benar.
4. Memahami prosedur dan kriteria penerimaan.
5. Mengikuti briefing keselamatan.
6. Memeriksa ketersediaan alat bantu atau alat ukur yang ditugaskan.
7. Mengonfirmasi kesiapan dengan Lead atau Engineer.

**Saat inspeksi atau pengujian**, Technician dapat:
1. Melakukan observasi atau pemeriksaan yang diizinkan.
2. Mengikuti langkah checklist/prosedur.
3. Mencatat nilai aktual dan kondisi yang diamati.
4. Mencatat waktu, identitas peralatan, serta informasi pengujian.
5. Mengambil foto jika diizinkan dan aman.
6. Melaporkan kondisi abnormal atau tidak aman.
7. Tidak mengubah hasil atau konfigurasi tanpa otorisasi.

**Setelah aktivitas**, Technician dapat:
1. Memastikan catatan terbaca dan lengkap.
2. Mengumpulkan foto serta bukti pendukung.
3. Menyampaikan temuan melalui jalur yang ditetapkan.
4. Memperbarui status checklist sesuai proses.
5. Mendukung penyusunan laporan.
6. Membantu retest setelah tindakan perbaikan dinyatakan siap.

Kompetensi yang perlu dikembangkan meliputi pemahaman sistem MEP, membaca dokumen teknis, memahami checklist dan test procedure, menggunakan alat ukur sesuai kompetensi, mencatat data, menyusun laporan, komunikasi tim, dan keselamatan kerja.

### 4.11 QA/QC Team

QA/QC merupakan bagian dari pengendalian mutu proyek. Fokusnya berkaitan dengan Commissioning, tetapi tidak identik.

**Quality Assurance (QA)** berfokus pada proses dan sistem untuk memberikan keyakinan bahwa persyaratan mutu diterapkan secara konsisten. Contoh: quality management system, audit proses, dan pemantauan kepatuhan prosedur.

**Quality Control (QC)** berfokus pada pemeriksaan hasil pekerjaan terhadap persyaratan. Contoh: material receiving inspection, installation inspection, pemeriksaan workmanship, dan inspection records.

**Commissioning** berfokus pada verifikasi terdokumentasi bahwa sistem dan peralatan memenuhi persyaratan proyek serta berfungsi sesuai design intent dan kriteria pengujian.

| Aspek | QA | QC | Commissioning |
|---|---|---|---|
| Fokus | Sistem dan proses mutu | Kesesuaian hasil pekerjaan | Pemenuhan persyaratan dan fungsi sistem |
| Pertanyaan | Apakah proses mutu diterapkan? | Apakah pekerjaan sesuai persyaratan? | Apakah sistem berfungsi sesuai design intent dan kriteria? |
| Contoh | Audit proses | Inspeksi instalasi | FPT dan IST sesuai prosedur |
| Bukti | Audit record, quality plan | Inspection record, NCR | Test record, commissioning report |

Pembagian aktual mengikuti kontrak, ITP, Commissioning Plan, dan organisasi proyek. Beberapa inspeksi dapat melibatkan kedua fungsi.

### 4.12 Operations & Maintenance Team

Operations & Maintenance (O&M) Team mengoperasikan dan memelihara fasilitas setelah serah terima. Pada beberapa proyek, tim ini terlibat sejak tahap konstruksi dan Commissioning.

Tanggung jawab umum:
- Memahami filosofi operasi fasilitas.
- Meninjau prosedur operasi dan pemeliharaan.
- Mengikuti training.
- Memahami alarm, interlock, dan respons kondisi abnormal.
- Memastikan dokumentasi tersedia.
- Mendukung readiness review dan handover.
- Mengelola operasi serta pemeliharaan setelah fasilitas diterima.

Keterlibatan sejak awal membantu memastikan fasilitas dapat dioperasikan dan dipelihara dengan baik.

---

## 5. Perbandingan QA, QC, dan Commissioning

| Aspek | QA | QC | Commissioning |
|---|---|---|---|
| Orientasi | Proses | Hasil pekerjaan | Sistem dan kinerja |
| Waktu | Sepanjang proyek | Selama pelaksanaan pekerjaan | Direncanakan sejak awal hingga handover |
| Contoh | Audit proses mutu | Inspeksi instalasi | FPT/IST |
| Keluaran | Audit records | Inspection records | Test reports dan commissioning records |

Contoh sederhana:
- QA memeriksa apakah proses mutu proyek diterapkan.
- QC memeriksa apakah pemasangan panel sesuai persyaratan.
- Commissioning memverifikasi fungsi panel/sistem sesuai prosedur dan kriteria yang ditetapkan.

---

## 6. Responsibility Assignment Matrix (RACI)

RACI membantu menjelaskan tanggung jawab dalam suatu aktivitas.

| Huruf | Istilah | Arti |
|---|---|---|
| R | Responsible | Pihak yang melaksanakan pekerjaan |
| A | Accountable | Pihak yang memiliki akuntabilitas akhir |
| C | Consulted | Pihak yang dimintai masukan |
| I | Informed | Pihak yang perlu diberi informasi |

### Contoh RACI sederhana

Tabel ini hanya ilustrasi untuk belajar, bukan penetapan tanggung jawab universal.

| Aktivitas | Owner | PM | Design | Contractor | Vendor/OEM | Cx Team | Operations |
|---|---|---|---|---|---|---|---|
| Menetapkan OPR | A | C | C | I | I | C | C |
| Mengembangkan desain | C | I | A/R | C | C | C | C |
| Melaksanakan instalasi | I | C | C | A/R | C | I/C | I |
| Menyiapkan peralatan vendor | I | C | C | C | A/R | C | I |
| Menyusun rencana Commissioning | C | C | C | C | C | A/R* | C |
| Mendukung pelaksanaan test | I | C | C | R* | R* | A/C* | C |
| Menyelesaikan deficiency instalasi | I | C | C | A/R* | C* | C | I |
| Mendukung handover | A* | R* | C | R* | C | C/R* | C/R* |

`*` Penetapan aktual harus diperiksa terhadap kontrak dan Responsibility Assignment Matrix proyek. Satu aktivitas dapat memiliki pembagian RACI yang berbeda pada proyek berbeda.

### Mengapa RACI penting?

Tanpa pembagian tanggung jawab, dapat terjadi:
- Dua pihak menganggap pihak lain yang harus bekerja.
- Pekerjaan dilakukan tanpa persetujuan.
- Temuan tidak memiliki owner.
- Dokumen tidak diperiksa pihak yang tepat.
- Pengujian dilakukan tanpa koordinasi.
- Keputusan teknis dibuat oleh personel yang tidak berwenang.

---

## 7. Jalur Komunikasi dan Eskalasi

Contoh alur komunikasi konseptual:

```text
COMMISSIONING TECHNICIAN
          |
          v
COMMISSIONING ENGINEER / LEAD
          |
          v
COMMISSIONING MANAGER / CxA
          |
          v
PROJECT MANAGEMENT / RELEVANT OWNER
```

Untuk temuan yang membutuhkan tindakan contractor atau vendor, Commissioning Lead/Engineer mengoordinasikan tindak lanjut melalui jalur proyek yang ditetapkan.

### Contoh temuan instalasi

Technician menemukan kondisi instalasi yang berbeda dari gambar yang disetujui.

Langkah umum:
1. Jangan mengubah instalasi sendiri.
2. Catat temuan secara objektif.
3. Catat identitas peralatan, lokasi, referensi dokumen, dan kondisi aktual.
4. Ambil foto jika diizinkan dan aman.
5. Laporkan kepada Engineer atau Lead.
6. Temuan diteruskan kepada pihak yang bertanggung jawab untuk evaluasi dan tindakan.
7. Lakukan verifikasi ulang sesuai proses proyek setelah perbaikan dinyatakan siap.

Jika ditemukan kondisi berbahaya, ikuti prosedur stop-work dan eskalasi keselamatan. Jangan menunggu proses administratif jika ada bahaya langsung.

---

## 8. Batas Kewenangan Commissioning Technician

Commissioning Technician tidak otomatis berwenang untuk:
- Melakukan switching pada switchgear atau panel.
- Melakukan energization/de-energization.
- Mengubah relay protection settings.
- Mengubah parameter kontrol atau sequence of operation.
- Melakukan pekerjaan listrik bertegangan.
- Menjalankan atau menghentikan sistem di luar instruksi yang disetujui.
- Melakukan simulasi kegagalan pada sistem live.
- Menyetujui perubahan desain.

Aktivitas tersebut hanya boleh dilakukan oleh personel kompeten dan berwenang, sesuai prosedur, permit, risk assessment, LOTO bila berlaku, serta ketentuan proyek.

**Prinsip praktis:** Jika tidak memahami prosedur, tidak memiliki otorisasi, atau menemukan kondisi tidak aman, berhenti sesuai prosedur keselamatan dan eskalasi kepada supervisor/personel berwenang.

---

## 9. Contoh Koordinasi Pengujian UPS

Contoh berikut menjelaskan koordinasi, bukan prosedur pengujian.

| Pihak | Contoh kontribusi |
|---|---|
| Owner | Menetapkan kebutuhan dan persyaratan penerimaan |
| Project Manager | Mengoordinasikan jadwal dan sumber daya |
| Design Consultant | Memberikan klarifikasi desain bila diperlukan |
| Contractor | Memastikan pekerjaan dalam lingkupnya siap |
| Vendor/OEM | Memberikan dukungan teknis sesuai kontrak |
| Commissioning Lead/Engineer | Mengoordinasikan prosedur, readiness, dan pelaksanaan test |
| Commissioning Technician | Mendukung pemeriksaan, observasi, pencatatan, dan bukti |
| QA/QC | Memastikan catatan mutu mengikuti proses |
| Operations Team | Memahami fungsi, alarm, prosedur, dan kebutuhan operasi |

Satu pengujian dapat melibatkan banyak pihak, tetapi tidak berarti kewenangan mereka sama. Pelaksana, saksi, reviewer, dan pemberi persetujuan harus ditetapkan dalam dokumen proyek.

---

## 10. Kompetensi dan Sikap Profesional

### Kompetensi teknis
- Memahami dasar sistem MEP.
- Membaca gambar dan dokumen sesuai tingkat kompetensi.
- Memahami fungsi dasar peralatan.
- Memahami konsep inspeksi dan pengujian.
- Mencatat hasil dan mengelola bukti.
- Memahami deficiency dan retesting.
- Memahami persyaratan penggunaan dan kalibrasi alat ukur.

### Kompetensi nonteknis
- Komunikasi jelas.
- Ketelitian dan disiplin.
- Kerja sama lintas tim.
- Kemampuan mengikuti instruksi.
- Kemampuan menyampaikan masalah.
- Integritas pencatatan data.
- Kesadaran keselamatan.
- Manajemen waktu dan prioritas.

### Integritas data

Jika hasil pengukuran tidak sesuai acceptance criteria, hasil harus dicatat sebagaimana adanya. Technician tidak boleh menghapus, mengganti, atau memanipulasi data agar pengujian tampak lulus.

---

## 11. Kesalahan yang Harus Dihindari

1. Menganggap Commissioning Technician bertanggung jawab atas seluruh sistem. Tanggung jawab mengikuti scope dan organisasi proyek.
2. Menganggap Commissioning team menggantikan contractor. Contractor tetap bertanggung jawab atas lingkup kontraknya.
3. Menganggap CxA adalah designer. Peran CxA dan Design Consultant berbeda.
4. Menganggap QA/QC sama dengan Commissioning. Fokus dan keluarannya berbeda meskipun dapat beririsan.
5. Menganggap vendor hanya diperlukan saat peralatan rusak. Vendor dapat terlibat sejak submittal, FAT, startup, testing, training, hingga handover.
6. Menganggap semua temuan boleh langsung diperbaiki oleh Technician. Perbaikan dilakukan pihak yang bertanggung jawab dan berwenang.
7. Menganggap RACI hanya formalitas. RACI membantu mencegah tanggung jawab yang tidak jelas.
8. Menganggap semua Technician memiliki otorisasi yang sama. Kompetensi dan kewenangan harus diperiksa untuk setiap aktivitas.

---

## 12. Latihan Pemahaman

### A. Pertanyaan Dasar

1. Mengapa Commissioning membutuhkan banyak stakeholder?
2. Apa peran Owner dalam menetapkan kebutuhan proyek?
3. Apa tanggung jawab umum Project Manager?
4. Apa perbedaan Design Consultant dengan Commissioning Authority?
5. Apa kontribusi Main Contractor dan MEP Subcontractor?
6. Mengapa vendor/OEM dapat diperlukan selama Commissioning?
7. Apa tanggung jawab umum Commissioning Technician?
8. Apa perbedaan QA, QC, dan Commissioning?
9. Apa arti R, A, C, dan I dalam RACI?
10. Mengapa Technician harus memahami batas kewenangannya?

### B. Studi Kasus 1 — Temuan Instalasi

Saat inspeksi, Technician melihat instalasi berbeda dari gambar proyek.

Pertanyaan:
- Informasi apa yang perlu dicatat?
- Kepada siapa temuan dilaporkan?
- Siapa yang mengevaluasi perubahan desain?
- Mengapa Technician tidak boleh langsung mengubah instalasi?

### C. Studi Kasus 2 — Vendor dan Contractor Berbeda Pendapat

Vendor menyatakan peralatan siap, tetapi contractor belum menyelesaikan beberapa pekerjaan pendukung.

Pertanyaan:
- Mengapa pernyataan vendor saja belum tentu cukup untuk memulai pengujian?
- Dokumen apa yang perlu diperiksa?
- Siapa yang mengoordinasikan keputusan readiness sesuai proyek?
- Bagaimana status pekerjaan yang belum selesai dicatat?

### D. Studi Kasus 3 — Hasil Pengujian Tidak Sesuai

Technician memperoleh hasil di luar kriteria penerimaan prosedur yang disetujui.

Pertanyaan:
- Apakah hasil boleh diubah agar PASS?
- Siapa yang harus menerima laporan temuan?
- Apa proses tindak lanjutnya?
- Mengapa bukti aktual harus dipertahankan?

### E. Latihan RACI

Pilih satu aktivitas:
- Installation inspection panel.
- FAT UPS.
- Startup chiller.
- Functional test pompa.
- IST skenario kehilangan sumber daya.

Buat RACI berdasarkan organisasi proyek atau contoh organisasi pelatihan. Identifikasi pihak yang melaksanakan, memiliki akuntabilitas akhir, dikonsultasikan, dan diberi informasi. Jangan menggunakan contoh RACI modul ini sebagai pengganti matriks proyek nyata.

---

## 13. Ringkasan Modul

Commissioning adalah pekerjaan lintas disiplin yang melibatkan Owner, Project Manager, Design Consultant, Contractor, MEP Subcontractor, Vendor/OEM, QA/QC, Commissioning Authority, Commissioning Engineer, Commissioning Technician, dan Operations Team.

Hal penting:
- Setiap stakeholder memiliki peran dan tanggung jawab berbeda.
- Commissioning tidak mengambil alih tanggung jawab desain atau konstruksi.
- QA/QC dan Commissioning saling berhubungan, tetapi fokusnya tidak sama.
- RACI membantu menjelaskan siapa yang melaksanakan, memiliki akuntabilitas, dikonsultasikan, dan diberi informasi.
- Technician bekerja sesuai kompetensi, penugasan, prosedur, dan otorisasi.
- Temuan dicatat dan disampaikan melalui jalur komunikasi proyek.
- Keselamatan dan integritas data tidak boleh dikompromikan.
- Organisasi aktual harus mengacu pada kontrak, Commissioning Plan, organization chart, dan Responsibility Assignment Matrix.

---

## 14. Glosarium

| Istilah | Arti |
|---|---|
| Owner / Client | Pihak pemilik atau pengguna fasilitas |
| Project Manager (PM) | Personel yang mengelola pelaksanaan proyek |
| Design Consultant | Konsultan yang bertanggung jawab atas lingkup desain |
| EOR | Engineer of Record |
| Main Contractor | Kontraktor utama |
| MEP Subcontractor | Subkontraktor Mechanical, Electrical, Plumbing |
| Vendor | Pemasok peralatan atau sistem |
| OEM | Original Equipment Manufacturer |
| CxA | Commissioning Authority |
| Cx Lead | Pimpinan/koordinator tim Commissioning |
| QA | Quality Assurance |
| QC | Quality Control |
| O&M | Operations and Maintenance |
| RACI | Responsible, Accountable, Consulted, Informed |
| Escalation | Meneruskan isu kepada pihak berwenang |
| Deficiency | Temuan atau ketidaksesuaian yang perlu ditindaklanjuti |
| Readiness | Kondisi kesiapan terhadap persyaratan yang ditetapkan |

---

## 15. Referensi dan Acuan Belajar

Gunakan dokumen yang berlaku pada proyek atau pelatihan:
1. Project organization chart.
2. Project contract dan scope of work.
3. Commissioning Plan.
4. Responsibility Assignment Matrix (RAM/RACI).
5. Owner's Project Requirements (OPR).
6. Basis of Design (BoD).
7. Quality Plan dan Inspection and Test Plan (ITP).
8. Approved test procedures.
9. Vendor/OEM technical documentation.
10. Site safety procedures, permit to work, dan risk assessment.

> **Catatan:** Struktur organisasi dan RACI dalam modul ini adalah gambaran umum pembelajaran. Jangan menganggap jabatan atau contoh tanggung jawab sebagai penetapan resmi pada proyek tertentu.

---

**Learning principle:** Know your role. Respect the authority. Communicate clearly. Record objectively. Work safely.
