[05_COMMISSIONING_PLANNING.md](https://github.com/user-attachments/files/36970653/05_COMMISSIONING_PLANNING.md)
# MODULE 05 — COMMISSIONING PLANNING
## Perencanaan Commissioning pada Proyek Data Center

> **Kategori:** 01 — Theory  
> **Modul:** 05 dari 20  
> **Fokus:** Memahami bagaimana proses Commissioning direncanakan, dikoordinasikan, dijadwalkan, dan dipersiapkan agar verifikasi serta pengujian dapat berjalan aman, terstruktur, dan terdokumentasi.  
> **Catatan penting:** Format, isi, tahapan persetujuan, dan tanggung jawab Commissioning Plan berbeda antarproyek. Kontrak, Owner's Project Requirements (OPR), Basis of Design (BoD), Commissioning Plan yang disetujui, project schedule, ITP, prosedur pengujian, dan arahan Commissioning Authority merupakan acuan resmi.

---

## 1. Tujuan Pembelajaran

Setelah mempelajari modul ini, peserta diharapkan mampu:

1. Menjelaskan pengertian Commissioning Planning.
2. Memahami mengapa Commissioning harus direncanakan sejak awal proyek.
3. Menjelaskan tujuan dan isi umum Commissioning Plan.
4. Mengidentifikasi ruang lingkup sistem dan peralatan yang akan di-commissioning.
5. Memahami hubungan Commissioning dengan jadwal konstruksi dan pengadaan.
6. Memahami konsep milestone, dependency, readiness, dan hold point.
7. Mengenali kebutuhan personel, vendor, alat ukur, dokumen, serta sumber daya.
8. Memahami perencanaan inspeksi, pengujian, deficiency, retesting, dan handover.
9. Menjelaskan kontribusi Commissioning Technician dalam perencanaan dan persiapan aktivitas.
10. Memahami pentingnya risk assessment, permit, koordinasi, dan keselamatan.

---

## 2. Apa Itu Commissioning Planning?

**Commissioning Planning** adalah proses menetapkan bagaimana kegiatan Commissioning akan dilaksanakan, siapa yang terlibat, sistem apa yang termasuk dalam lingkup, kapan aktivitas dilakukan, dokumen apa yang dibutuhkan, bagaimana kesiapan dinilai, dan bagaimana hasilnya didokumentasikan.

Perencanaan membantu memastikan bahwa aktivitas Commissioning tidak dilakukan secara mendadak atau hanya berdasarkan kebiasaan personel.

Pada proyek data center, Commissioning Planning perlu mempertimbangkan hubungan antara banyak disiplin dan sistem, antara lain:

- Electrical power system.
- Mechanical dan cooling system.
- Plumbing dan water system.
- Fire detection dan fire protection.
- BMS dan EPMS.
- Controls, alarms, interlocks, dan system interfaces.
- IT load atau beban simulasi yang relevan dengan lingkup pengujian.
- Operasional, keselamatan, dan kesiapan handover.

### Prinsip utama

Commissioning harus memiliki **tujuan, ruang lingkup, urutan kerja, tanggung jawab, prosedur, sumber daya, kriteria penerimaan, serta bukti yang jelas**.

Perencanaan bukan sekadar membuat kalender pengujian. Perencanaan juga memastikan bahwa setiap pengujian dapat dilaksanakan dalam kondisi yang tepat dan aman.

---

## 3. Mengapa Commissioning Harus Direncanakan?

Tanpa perencanaan yang baik, proyek dapat menghadapi masalah seperti:

- Peralatan sudah tiba, tetapi dokumen teknis belum disetujui.
- Instalasi belum selesai ketika jadwal pengujian dimulai.
- Vendor tidak tersedia pada tanggal pengujian.
- Test procedure belum disetujui.
- Alat ukur yang dibutuhkan belum tersedia atau status kalibrasinya tidak memenuhi persyaratan.
- Sistem pendukung belum siap.
- Pengujian beberapa sistem saling berbenturan.
- Tim operasi belum dilibatkan.
- Risiko pengujian belum dievaluasi.
- Deficiency tidak memiliki pihak penanggung jawab.
- Hasil pengujian tidak terdokumentasi secara konsisten.

### Contoh sederhana

Tim menjadwalkan pengujian fungsi UPS. Namun, pada tanggal yang direncanakan:

- Pekerjaan instalasi terkait belum dinyatakan siap.
- Vendor belum tersedia.
- Prosedur pengujian belum disetujui.
- Sumber daya pendukung belum dikonfirmasi.

Dalam kondisi tersebut, jadwal saja tidak cukup untuk menyatakan pengujian siap dilakukan. Tim perlu mengevaluasi readiness berdasarkan persyaratan proyek.

---

## 4. Commissioning Plan

### 4.1 Apa itu Commissioning Plan?

**Commissioning Plan** adalah dokumen yang menjelaskan strategi, organisasi, ruang lingkup, proses, tanggung jawab, jadwal tingkat Commissioning, dokumentasi, dan metode koordinasi aktivitas Commissioning.

Dokumen ini menjadi panduan bagi pihak-pihak yang terlibat agar memahami bagaimana proses Commissioning akan dijalankan.

### 4.2 Isi umum Commissioning Plan

Isi aktual dapat berbeda, tetapi umumnya mencakup:

1. Project overview.
2. Tujuan dan sasaran Commissioning.
3. Referensi dan persyaratan proyek.
4. Ruang lingkup sistem dan peralatan.
5. Organisasi dan stakeholder.
6. Peran dan tanggung jawab.
7. Strategi serta tahapan Commissioning.
8. Jadwal dan milestone.
9. Persyaratan dokumen.
10. Proses review dan persetujuan test procedure.
11. Persyaratan readiness sebelum inspeksi atau pengujian.
12. Koordinasi contractor dan vendor.
13. Persyaratan alat ukur dan instrumen.
14. Proses risk assessment dan keselamatan.
15. Deficiency dan corrective action management.
16. Retesting dan verifikasi penutupan temuan.
17. Reporting dan document control.
18. Handover dan operational readiness.

Tidak semua Commissioning Plan memiliki susunan atau judul bagian yang sama.

---

## 5. Menentukan Commissioning Scope

### Apa itu Commissioning Scope?

Commissioning Scope adalah batas pekerjaan dan sistem yang termasuk dalam proses Commissioning berdasarkan persyaratan proyek.

Scope menjawab pertanyaan:

- Sistem apa yang termasuk?
- Peralatan apa yang harus diverifikasi?
- Interface apa yang perlu diuji?
- Area atau lokasi mana yang termasuk?
- Aktivitas apa yang menjadi tanggung jawab tim tertentu?
- Apa yang secara eksplisit berada di luar lingkup?

### Contoh sistem dalam data center

| Disiplin | Contoh sistem/peralatan |
|---|---|
| Electrical | Transformer, MV/LV switchgear, switchboard, UPS, battery, generator, PDU |
| Mechanical | Chiller, CRAH/CRAC, pump, cooling tower jika digunakan, heat rejection system |
| Plumbing | Water supply, chilled water piping, drainage, leak detection jika termasuk scope |
| Fire Protection | Fire alarm, fire suppression, interface terkait sesuai lingkup |
| Controls | BMS, EPMS, control panel, sensors, alarms, network interfaces |

Daftar tersebut hanya contoh. Scope proyek dapat berbeda dan harus mengacu pada kontrak serta Commissioning Plan.

### Mengapa scope harus jelas?

Scope yang tidak jelas dapat menyebabkan:
- Sistem penting terlewat.
- Pengujian dilakukan dua kali tanpa alasan.
- Aktivitas tidak memiliki penanggung jawab.
- Interface antarsistem tidak diuji.
- Terjadi perselisihan mengenai tanggung jawab dan penerimaan pekerjaan.

### Contoh equipment list

| Equipment ID | System | Location | Discipline | Cx scope | Reference |
|---|---|---|---|---|---|
| UPS-01 | UPS | Electrical Room | Electrical | In scope | Equipment schedule |
| CH-01 | Chiller | Plant Room | Mechanical | In scope | Equipment schedule |
| PMP-01 | Pump | Pump Room | Mechanical | Confirm scope | Equipment schedule |
| BMS-01 | BMS Panel | Control Room | Controls | In scope | Controls drawings |

Contoh ID di atas bukan ID peralatan proyek nyata.

---

## 6. Commissioning Strategy

### Apa itu Commissioning Strategy?

Commissioning Strategy menjelaskan pendekatan yang digunakan untuk mencapai tujuan Commissioning.

Strategi dapat menentukan:
- Tahapan Commissioning yang digunakan proyek.
- Urutan umum aktivitas.
- Cara membagi pekerjaan berdasarkan sistem, area, atau disiplin.
- Cara mengoordinasikan contractor dan vendor.
- Cara menangani interface antarsistem.
- Cara mengelola deficiency dan retesting.
- Cara mengumpulkan bukti dan menyusun laporan.
- Cara mempersiapkan integrated testing dan handover.

### Contoh pembagian strategi

Sebuah proyek dapat mengatur aktivitas berdasarkan:

**A. Disiplin**
- Electrical.
- Mechanical.
- Plumbing.
- Controls.

**B. Area**
- Electrical room.
- Mechanical plant room.
- Data hall.
- External utility area.

**C. Sistem**
- UPS system.
- Generator system.
- Chilled water system.
- BMS/EPMS.

**D. Tahap Commissioning**
- Factory verification.
- Installation verification.
- Pre-commissioning dan startup.
- Functional Performance Testing.
- Integrated Systems Testing.

Pembagian aktual harus mempertimbangkan kontrak, kompleksitas proyek, urutan konstruksi, dan Commissioning Plan yang disetujui.

---

## 7. Commissioning Schedule dan Milestone

### 7.1 Apa itu Commissioning Schedule?

Commissioning Schedule adalah jadwal aktivitas Commissioning yang menunjukkan kapan aktivitas direncanakan, durasi, ketergantungan, pihak yang terlibat, dan milestone yang perlu dicapai.

Jadwal Commissioning harus terhubung dengan jadwal pengadaan, konstruksi, instalasi, penyelesaian dokumen, dan kesiapan operasi.

### 7.2 Contoh milestone

| Milestone | Gambaran pencapaian |
|---|---|
| Design review completion | Review desain dalam lingkup yang ditetapkan telah diselesaikan |
| Vendor document approval | Dokumen vendor yang dipersyaratkan telah melalui proses review/approval |
| FAT completion | FAT sesuai lingkup telah dilaksanakan dan direkam |
| Installation completion | Instalasi dalam lingkup terkait telah dinyatakan selesai sesuai proses proyek |
| Pre-commissioning readiness | Prasyarat pre-commissioning telah diverifikasi |
| Startup completion | Startup yang direncanakan telah dilaksanakan dan dicatat |
| FPT completion | Pengujian fungsi yang direncanakan telah diselesaikan sesuai kriteria |
| IST completion | Skenario integrasi yang disetujui telah dilaksanakan dan direkam |
| Handover readiness | Persyaratan dokumentasi dan kesiapan operasi telah dievaluasi |

Milestone bukan sekadar tanggal. Setiap milestone perlu memiliki definisi penyelesaian dan bukti yang dapat diperiksa.

### 7.3 Dependency atau ketergantungan aktivitas

Satu aktivitas dapat bergantung pada aktivitas lain.

Contoh konseptual:

```text
INSTALLATION COMPLETE
         |
         v
INSTALLATION INSPECTION
         |
         v
DEFICIENCY RESOLVED
         |
         v
PRE-COMMISSIONING READINESS
         |
         v
APPROVED STARTUP ACTIVITY
         |
         v
FUNCTIONAL TESTING
         |
         v
INTEGRATED TESTING
```

Diagram ini hanya menunjukkan hubungan umum. Urutan sebenarnya dapat berbeda sesuai sistem, ITP, prosedur, dan Commissioning Plan proyek.

---

## 8. Readiness Planning

### 8.1 Apa itu Readiness?

Readiness adalah kondisi kesiapan suatu sistem, peralatan, area, personel, dokumen, dan sumber daya untuk melaksanakan aktivitas tertentu sesuai persyaratan yang ditetapkan.

Kesiapan harus dinilai berdasarkan checklist atau kriteria yang disetujui, bukan hanya berdasarkan pernyataan lisan bahwa pekerjaan sudah selesai.

### 8.2 Contoh aspek readiness

| Aspek | Pertanyaan yang perlu dipastikan |
|---|---|
| Scope | Apakah sistem/peralatan termasuk dalam aktivitas yang direncanakan? |
| Installation | Apakah instalasi telah dinyatakan siap sesuai proses proyek? |
| Documentation | Apakah drawing, checklist, dan prosedur yang berlaku tersedia? |
| Deficiency | Apakah temuan yang menjadi prasyarat aktivitas telah ditangani sesuai ketentuan? |
| Personnel | Apakah personel kompeten dan berwenang tersedia? |
| Vendor | Apakah dukungan vendor diperlukan dan telah dikonfirmasi? |
| Instruments | Apakah alat ukur yang diperlukan tersedia dan memenuhi persyaratan? |
| Safety | Apakah risk assessment, permit, briefing, dan kontrol keselamatan tersedia? |
| System interfaces | Apakah sistem pendukung dan interface yang diperlukan siap? |
| Operations | Apakah koordinasi dengan tim operasi diperlukan dan telah dilakukan? |

Daftar ini merupakan contoh konsep. Gunakan readiness checklist proyek yang berlaku.

### 8.3 Status readiness

Proyek dapat menggunakan status seperti:
- **Ready:** Prasyarat yang ditetapkan telah terpenuhi.
- **Not Ready:** Satu atau lebih prasyarat belum terpenuhi.
- **On Hold:** Aktivitas ditahan menunggu keputusan, kondisi, atau persyaratan tertentu.
- **Not Applicable:** Persyaratan tertentu tidak berlaku dan statusnya diterima sesuai proses proyek.

Definisi status harus mengikuti prosedur proyek. Jangan menyatakan aktivitas Ready jika prasyarat wajib belum terpenuhi.

---

## 9. Hold Point, Witness Point, dan Review Point

Istilah dan penggunaannya mengikuti ITP atau prosedur proyek. Secara umum:

### Hold Point
Titik pemeriksaan ketika pekerjaan tidak boleh dilanjutkan melewati tahap tertentu sebelum persyaratan pemeriksaan atau persetujuan yang ditetapkan dipenuhi.

### Witness Point
Titik ketika pihak yang ditentukan diberi kesempatan untuk menyaksikan aktivitas sesuai aturan pemberitahuan dan prosedur proyek.

### Review Point
Titik ketika dokumen atau hasil perlu ditinjau oleh pihak yang ditentukan.

### Mengapa penting?

Ketiga konsep ini membantu mengendalikan urutan pekerjaan dan memastikan pihak yang berkepentingan memiliki kesempatan melakukan pemeriksaan atau review pada tahap yang tepat.

**Catatan:** Arti formal, kewajiban pemberitahuan, dan konsekuensi jika pihak terkait tidak hadir harus mengikuti ITP, kontrak, dan prosedur proyek. Jangan mengasumsikan aturan yang sama berlaku di semua proyek.

---

## 10. Perencanaan Dokumen dan Test Procedure

Pengujian tidak boleh dimulai hanya karena peralatan telah tersedia. Dokumen yang diperlukan harus dipersiapkan dan melalui proses review atau approval sesuai proyek.

### Dokumen yang dapat diperlukan

- Approved drawings.
- Technical specifications.
- Vendor submittals.
- OPR dan BoD yang relevan.
- Sequence of Operation.
- Point list dan alarm matrix.
- ITP.
- Inspection checklist.
- FAT procedure dan report.
- Pre-commissioning checklist.
- Startup procedure.
- FPT procedure.
- IST procedure.
- Risk assessment dan method statement.
- Permit to Work.
- Calibration certificates atau instrument records bila dipersyaratkan.

### Isi umum test procedure

Test procedure dapat memuat:
1. Tujuan pengujian.
2. Ruang lingkup.
3. Referensi dokumen.
4. Identitas sistem/peralatan.
5. Tanggung jawab personel.
6. Prasyarat dan kondisi awal.
7. Alat ukur dan instrumen.
8. Persyaratan keselamatan.
9. Langkah pengujian.
10. Respons atau hasil yang diharapkan.
11. Acceptance criteria.
12. Format pencatatan data.
13. Penanganan hasil tidak sesuai.
14. Persyaratan pemulihan atau restoration setelah pengujian.

Isi dan format aktual harus mengikuti prosedur proyek. Modul ini tidak menetapkan langkah pengujian teknis atau nilai penerimaan.

---

## 11. Perencanaan Personel dan Sumber Daya

Commissioning membutuhkan personel, peralatan, dokumen, waktu, dan fasilitas pendukung.

### 11.1 Personel

Perlu dipertimbangkan:
- Commissioning Authority atau Cx Lead.
- Commissioning Engineer.
- Commissioning Technician.
- Contractor dan MEP subcontractor.
- Vendor/OEM.
- QA/QC.
- Operations Team.
- Safety personnel.
- Pihak lain sesuai sistem dan pengujian.

### 11.2 Alat ukur dan instrumen

Kebutuhan alat bergantung pada jenis aktivitas dan prosedur. Contoh kategori:
- Electrical measurement instruments.
- Temperature dan humidity instruments.
- Pressure measurement instruments.
- Flow measurement instruments.
- Vibration measurement instruments.
- Data logging instruments.

Alat harus sesuai penggunaan, rentang ukur, kondisi, dan persyaratan proyek. Status kalibrasi atau verifikasi alat harus memenuhi ketentuan yang berlaku.

### 11.3 Sumber daya lain

- Area pengujian yang aman.
- Akses ke peralatan.
- Sumber daya listrik atau utilitas yang diperlukan.
- Komunikasi antaranggota tim.
- Dokumen terkini.
- PPE dan perlengkapan keselamatan.
- Dukungan vendor.
- Waktu untuk corrective action dan retesting.

---

## 12. Risk Assessment dan Safety Planning

Perencanaan Commissioning harus memasukkan keselamatan sebagai bagian inti, bukan tambahan setelah jadwal disusun.

Aktivitas Commissioning dapat melibatkan bahaya seperti:
- Electrical shock dan arc flash.
- Energi mekanis tersimpan.
- Tekanan dan fluida.
- Permukaan panas atau dingin.
- Bagian berputar.
- Bahan kimia atau refrigerant sesuai sistem.
- Kebisingan.
- Pekerjaan di ketinggian.
- Area terbatas.
- Gangguan terhadap layanan atau beban kritis.
- Risiko dari simulasi kondisi abnormal atau kehilangan sumber daya.

### Unsur safety planning

Sesuai risiko dan prosedur proyek, perencanaan dapat mencakup:
- Hazard identification.
- Risk assessment.
- Method statement.
- Permit to Work.
- Lockout/Tagout (LOTO) bila berlaku.
- PPE.
- Toolbox talk atau pre-job briefing.
- Barricade dan access control.
- Emergency response arrangements.
- Komunikasi dan koordinasi dengan Operations Team.
- Stop-work authority sesuai aturan proyek.

### Batas kewenangan

Commissioning Technician tidak otomatis berwenang melakukan switching, energization, de-energization, perubahan setting proteksi, atau simulasi kegagalan. Aktivitas tersebut harus dilakukan oleh personel kompeten dan berwenang berdasarkan prosedur yang disetujui, izin kerja, risk assessment, dan kontrol keselamatan yang diwajibkan.

Jika kondisi aktual berbeda dari asumsi risk assessment atau muncul bahaya baru, aktivitas harus dihentikan atau ditahan sesuai prosedur untuk dievaluasi kembali.

---

## 13. Deficiency dan Retesting Planning

Deficiency dapat muncul pada tahap desain, pengadaan, instalasi, pre-commissioning, FPT, maupun IST. Karena itu, perencanaan harus mencakup proses pengelolaan temuan.

### Informasi yang umum dicatat

- Deficiency ID.
- Tanggal ditemukan.
- Sistem dan equipment ID.
- Lokasi.
- Deskripsi kondisi aktual.
- Referensi drawing/specification/procedure.
- Foto atau bukti.
- Kategori atau prioritas sesuai sistem proyek.
- Pihak yang bertanggung jawab.
- Corrective action.
- Target penyelesaian.
- Status verifikasi dan retest.
- Tanggal penutupan dan bukti penutupan.

### Alur umum

```text
INSPECTION / TEST
       |
       v
FINDING IDENTIFIED
       |
       v
DEFICIENCY RECORDED
       |
       v
RESPONSIBLE PARTY ASSIGNED
       |
       v
CORRECTIVE ACTION
       |
       v
RE-INSPECTION / RETEST
       |
       v
VERIFICATION & CLOSE-OUT
```

Penutupan deficiency harus mengikuti proses proyek dan didukung bukti verifikasi. Pernyataan lisan bahwa pekerjaan sudah diperbaiki tidak otomatis cukup untuk menutup temuan.

---

## 14. Koordinasi Antardisiplin dan System Interface

Data center memiliki sistem yang saling berinteraksi. Perencanaan Commissioning harus mengidentifikasi interface yang perlu diverifikasi.

Contoh hubungan:
- Electrical menyediakan daya bagi sistem Mechanical.
- Mechanical menyediakan pendinginan bagi ruang IT.
- Plumbing mendukung kebutuhan air dan drainase pada sistem terkait.
- BMS memonitor dan mengendalikan peralatan sesuai desain.
- EPMS memonitor parameter sistem kelistrikan.
- Fire alarm dapat memiliki interface dengan sistem lain sesuai desain dan regulasi.

### Contoh pertanyaan saat planning

- Sistem mana yang memberikan sinyal?
- Sistem mana yang menerima sinyal?
- Apa kondisi pemicunya?
- Apa respons yang diharapkan?
- Alarm apa yang harus muncul?
- Dokumen mana yang menjelaskan perilaku tersebut?
- Bagaimana interface akan diuji?
- Siapa yang perlu hadir?
- Apa risiko terhadap operasi fasilitas?

Jawaban harus ditelusuri ke drawings, point list, alarm matrix, sequence of operation, dan test procedure yang disetujui.

---

## 15. Perencanaan Integrated Systems Testing (IST)

IST membutuhkan koordinasi yang lebih luas karena skenario dapat melibatkan beberapa sistem dan tim sekaligus.

Perencanaan IST dapat mencakup:
- Tujuan dan batas skenario.
- Persyaratan Owner yang hendak diverifikasi.
- Sistem dan interface yang terlibat.
- Kondisi awal dan prasyarat.
- Urutan skenario yang disetujui.
- Expected response dan acceptance criteria.
- Personel serta peran setiap pihak.
- Komunikasi dan command structure.
- Risk assessment dan permit.
- Dampak terhadap beban IT dan operasi.
- Metode pencatatan event, alarm, dan trend.
- Recovery atau restoration plan.
- Kriteria penghentian pengujian.
- Proses evaluasi hasil dan retesting.

**Peringatan:** Pengujian kehilangan sumber daya, simulasi kegagalan, perubahan konfigurasi, atau aktivitas pada sistem live dapat memiliki risiko tinggi. Jangan melakukan simulasi sendiri atau mengubah kondisi sistem tanpa prosedur dan otorisasi resmi.

---

## 16. Reporting dan Document Control Planning

Sejak awal, tim perlu menetapkan bagaimana dokumen dan hasil Commissioning dicatat, diperiksa, disetujui, disimpan, dan didistribusikan.

Hal yang perlu direncanakan:
- Template checklist dan test report.
- Penomoran dokumen.
- Equipment ID dan system ID.
- Status revisi dokumen.
- Penamaan file dan foto.
- Alur review dan approval.
- Lokasi penyimpanan dokumen.
- Hak akses dan distribusi.
- Status deficiency.
- Retention atau kebutuhan arsip sesuai proyek.

### Mengapa penting?

Jika setiap anggota tim menggunakan format atau revisi berbeda, hasil Commissioning dapat sulit dibandingkan dan ditelusuri.

Commissioning Technician harus memastikan bahwa catatan yang dibuat mengikuti format dan aturan document control proyek.

---

## 17. Peran Commissioning Technician dalam Commissioning Planning

Commissioning Technician umumnya bukan pihak yang menetapkan keseluruhan strategi atau menyetujui Commissioning Plan. Namun, Technician dapat memberikan dukungan penting.

### Sebelum aktivitas
- Memahami scope dan jadwal penugasan.
- Memastikan equipment ID dan lokasi yang akan diperiksa.
- Memeriksa ketersediaan checklist dan prosedur terkini.
- Mengonfirmasi kebutuhan alat ukur yang ditugaskan.
- Memahami prasyarat dan kriteria penerimaan.
- Mengikuti briefing keselamatan.
- Mengonfirmasi jalur komunikasi dan eskalasi.

### Saat aktivitas
- Mengikuti urutan kerja yang disetujui.
- Mencatat kondisi aktual dan hasil pengamatan.
- Melaporkan prasyarat yang belum terpenuhi.
- Menyampaikan perubahan kondisi atau bahaya.
- Tidak melanjutkan pekerjaan di luar otorisasi.

### Setelah aktivitas
- Menyerahkan catatan dan bukti.
- Melaporkan deficiency.
- Memastikan status checklist diperbarui sesuai proses.
- Mendukung persiapan retest bila diperlukan.

Technician juga dapat memberikan masukan berdasarkan pengalaman lapangan, tetapi perubahan scope, jadwal, prosedur, dan acceptance criteria harus melalui proses persetujuan yang berlaku.

---

## 18. Contoh Commissioning Planning untuk UPS

Contoh berikut adalah ilustrasi perencanaan, bukan prosedur teknis pengujian UPS.

| Elemen planning | Hal yang perlu direncanakan |
|---|---|
| Scope | UPS, battery system, panel terkait, monitoring, dan interface sesuai kontrak |
| Requirements | Kebutuhan Owner dan design intent yang relevan |
| Documents | Drawings, specifications, vendor manuals, ITP, approved test procedures |
| Responsibilities | Owner, PM, contractor, vendor, Cx team, operations |
| Schedule | FAT, installation verification, readiness, startup, FPT, IST bila termasuk |
| Readiness | Instalasi, dokumen, personel, sumber daya, permit, dan prasyarat |
| Instruments | Alat ukur yang ditentukan prosedur dan memenuhi persyaratan |
| Safety | Risk assessment, permit, LOTO bila berlaku, PPE, dan koordinasi |
| Acceptance | Kriteria dari spesifikasi dan prosedur yang disetujui |
| Records | Checklist, readings, test report, foto, deficiency, dan retest records |

Sebelum aktivitas apa pun dilakukan, tim harus memastikan bahwa lingkup, prosedur, otorisasi, dan kondisi keselamatan telah sesuai.

---

## 19. Kesalahan yang Harus Dihindari

1. **Menganggap Commissioning Planning hanya membuat jadwal.**  
   Planning juga mencakup scope, tanggung jawab, dokumen, sumber daya, readiness, risiko, dan bukti.

2. **Menganggap semua sistem dapat diuji pada waktu yang sama.**  
   Aktivitas memiliki dependency dan kebutuhan sumber daya yang berbeda.

3. **Menganggap equipment arrival berarti siap diuji.**  
   Kedatangan peralatan tidak membuktikan instalasi, dokumen, personel, dan prasyarat telah siap.

4. **Menganggap jadwal lebih penting daripada keselamatan.**  
   Aktivitas harus ditahan jika persyaratan keselamatan tidak terpenuhi.

5. **Mengabaikan ketersediaan vendor dan Operations Team.**  
   Dukungan pihak terkait perlu direncanakan jika dibutuhkan.

6. **Tidak memasukkan waktu untuk corrective action dan retesting.**  
   Deficiency dapat memengaruhi jadwal dan milestone.

7. **Menggunakan prosedur atau drawing yang sudah tidak berlaku.**  
   Document control harus dipastikan sebelum aktivitas.

8. **Menganggap semua pengujian dapat dilakukan oleh Commissioning Technician.**  
   Kompetensi dan otorisasi harus sesuai jenis pekerjaan.

9. **Tidak merencanakan interface antarsistem.**  
   Pengujian individual tidak otomatis membuktikan integrasi.

10. **Tidak menetapkan bukti yang harus dikumpulkan.**  
    Hasil yang tidak terdokumentasi dengan baik sulit diverifikasi dan ditelusuri.

---

## 20. Latihan Pemahaman

### A. Pertanyaan Dasar

1. Apa yang dimaksud Commissioning Planning?
2. Mengapa Commissioning harus direncanakan sejak awal?
3. Apa tujuan Commissioning Plan?
4. Apa yang dimaksud Commissioning Scope?
5. Mengapa equipment list penting?
6. Apa perbedaan milestone dan aktivitas harian?
7. Apa yang dimaksud dependency dalam jadwal?
8. Apa arti readiness?
9. Apa perbedaan Hold Point dan Witness Point secara umum?
10. Mengapa risk assessment perlu menjadi bagian dari planning?
11. Mengapa waktu corrective action dan retesting harus diperhitungkan?
12. Apa kontribusi Commissioning Technician dalam persiapan aktivitas?

### B. Studi Kasus 1 — Test Dijadwalkan, Sistem Belum Siap

FPT sebuah unit pendingin dijadwalkan minggu depan. Namun, beberapa dokumen belum tersedia dan satu pekerjaan instalasi pendukung belum dinyatakan selesai.

Pertanyaan:
- Apakah tanggal pada jadwal otomatis berarti pengujian boleh dimulai?
- Apa saja readiness item yang perlu diperiksa?
- Siapa yang perlu diberi informasi?
- Bagaimana status aktivitas seharusnya dicatat?

### C. Studi Kasus 2 — Alat Ukur Tidak Memenuhi Persyaratan

Pada hari pengujian, alat ukur yang dibutuhkan tersedia, tetapi status kalibrasi atau verifikasinya tidak dapat dibuktikan sesuai persyaratan proyek.

Pertanyaan:
- Apakah alat tersebut boleh langsung digunakan?
- Dokumen apa yang perlu diperiksa?
- Kepada siapa kondisi ini harus dilaporkan?
- Apa dampaknya terhadap validitas hasil pengujian?

### D. Studi Kasus 3 — Jadwal IST Bertabrakan

Skenario IST membutuhkan beberapa tim, tetapi pada waktu yang sama terdapat pekerjaan lain yang berpotensi memengaruhi sistem terkait.

Pertanyaan:
- Mengapa koordinasi jadwal penting?
- Pihak mana saja yang perlu dilibatkan?
- Apa yang harus dipertimbangkan dalam risk assessment?
- Mengapa skenario tidak boleh dijalankan sebelum konflik diselesaikan?

### E. Latihan Membuat Readiness Checklist

Pilih satu peralatan: UPS, generator, chiller, pump, atau CRAH/CRAC.

Buat checklist perencanaan sederhana:

| No. | Readiness item | Bukti yang dibutuhkan | Status | Catatan |
|---:|---|---|---|---|
| 1 | Scope dan equipment ID jelas | Equipment list / drawing | | |
| 2 | Dokumen yang berlaku tersedia | Approved documents | | |
| 3 | Instalasi siap sesuai proses proyek | Inspection records | | |
| 4 | Prosedur pengujian tersedia dan disetujui | Approved procedure | | |
| 5 | Personel yang diperlukan tersedia | Attendance / assignment | | |
| 6 | Alat ukur memenuhi persyaratan | Instrument record | | |
| 7 | Safety requirements dipenuhi | Permit / risk assessment | | |
| 8 | Vendor/support tersedia jika diperlukan | Confirmation / schedule | | |
| 9 | Sistem pendukung siap | Readiness evidence | | |
| 10 | Form pencatatan dan bukti tersedia | Checklist / report template | | |

Gunakan persyaratan proyek atau materi pelatihan. Jika informasi tidak tersedia, tulis **“Belum tersedia/perlu konfirmasi”**. Jangan mengasumsikan status Ready.

---

## 21. Ringkasan Modul

Commissioning Planning adalah proses menyiapkan seluruh aspek yang dibutuhkan agar Commissioning dapat dilaksanakan secara terstruktur, aman, dan terdokumentasi.

Hal penting:
- Commissioning Plan menjadi panduan pelaksanaan sesuai lingkup proyek.
- Commissioning Scope menentukan sistem dan peralatan yang termasuk.
- Commissioning Strategy menjelaskan pendekatan dan urutan umum.
- Schedule dan milestone harus memiliki definisi penyelesaian.
- Dependency perlu dipahami agar aktivitas dilakukan dalam urutan yang tepat.
- Readiness harus dibuktikan berdasarkan persyaratan yang ditetapkan.
- Hold Point, Witness Point, dan Review Point mengikuti ITP/prosedur proyek.
- Personel, vendor, alat ukur, dokumen, dan sumber daya perlu direncanakan.
- Risk assessment dan keselamatan merupakan bagian inti planning.
- Deficiency dan retesting perlu diperhitungkan dalam jadwal.
- Interface antarsistem perlu diidentifikasi sejak perencanaan.
- Technician mendukung persiapan, pemeriksaan, pencatatan, dan pelaporan sesuai penugasan.

---

## 22. Glosarium

| Istilah | Arti |
|---|---|
| Commissioning Planning | Proses merencanakan kegiatan Commissioning |
| Commissioning Plan | Dokumen strategi, scope, organisasi, proses, dan koordinasi Commissioning |
| Commissioning Scope | Batas sistem, peralatan, area, dan aktivitas dalam lingkup |
| Commissioning Strategy | Pendekatan untuk melaksanakan Commissioning |
| Commissioning Schedule | Jadwal aktivitas Commissioning |
| Milestone | Titik pencapaian penting dalam proyek |
| Dependency | Ketergantungan suatu aktivitas pada aktivitas lain |
| Readiness | Kondisi kesiapan terhadap prasyarat yang ditentukan |
| Hold Point | Titik ketika pekerjaan tidak boleh dilanjutkan sebelum persyaratan tertentu dipenuhi |
| Witness Point | Titik ketika pihak yang ditentukan diberi kesempatan menyaksikan aktivitas |
| Review Point | Titik review dokumen atau hasil |
| ITP | Inspection and Test Plan |
| Risk Assessment | Penilaian risiko pekerjaan |
| Method Statement | Dokumen metode pelaksanaan pekerjaan |
| Permit to Work | Izin kerja sesuai sistem keselamatan proyek |
| Retesting | Pengujian ulang sesuai kebutuhan dan prosedur |
| Deficiency Register | Daftar temuan dan status tindak lanjutnya |

---

## 23. Referensi dan Acuan Belajar

Gunakan dokumen yang berlaku pada proyek atau pelatihan:

1. Project contract dan scope of work.
2. Owner's Project Requirements (OPR).
3. Basis of Design (BoD).
4. Project Commissioning Plan.
5. Project organization chart dan Responsibility Assignment Matrix.
6. Project schedule dan equipment list.
7. Approved drawings dan technical specifications.
8. Inspection and Test Plan (ITP).
9. Approved FAT, pre-commissioning, startup, FPT, dan IST procedures.
10. Vendor/OEM documentation.
11. Site safety procedures, risk assessment, method statement, dan permit requirements.

> **Catatan:** Modul ini menjelaskan prinsip perencanaan. Jangan menggunakan contoh readiness checklist sebagai izin untuk melakukan pekerjaan. Keputusan readiness, acceptance, dan otorisasi harus mengikuti prosedur serta pihak berwenang di proyek.

---

**Learning principle:** Plan the scope. Confirm readiness. Coordinate people and systems. Control risks. Record evidence.
