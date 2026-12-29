[20_REPORTING_HANDOVER_OPERATIONAL_READINESS.md](https://github.com/user-attachments/files/36976571/20_REPORTING_HANDOVER_OPERATIONAL_READINESS.md)
# MODULE 20 — REPORTING, HANDOVER & OPERATIONAL READINESS
## Pelaporan Commissioning, Serah Terima Sistem, dan Kesiapan Operasional Data Center

> **Tujuan modul:** Memahami bagaimana hasil commissioning dikumpulkan, diperiksa, dilaporkan, diserahkan, dan digunakan oleh tim operasi (Operations & Maintenance/O&M) sebelum sistem data center dinyatakan siap memasuki tahap operasional sesuai persyaratan proyek.
>
> **Catatan penting:** Persyaratan handover, dokumen wajib, format laporan, kriteria kesiapan, pihak yang menyetujui, dan batas tanggung jawab berbeda antarproyek. Gunakan kontrak, Project Commissioning Plan, Quality Plan, approved procedures, handover requirements, serta arahan Owner/Commissioning Authority (CxA) dan pihak proyek yang berwenang sebagai acuan. Contoh dalam modul ini adalah materi pembelajaran, bukan daftar persyaratan universal.

---

## 1. Learning Objectives

Setelah mempelajari modul ini, peserta diharapkan mampu:

1. Menjelaskan tujuan commissioning reporting dan handover.
2. Memahami perbedaan laporan harian, laporan inspeksi, test report, commissioning summary, dan handover dossier.
3. Mengenali dokumen penting yang perlu dikumpulkan selama Cx1–Cx5.
4. Memahami konsep turnover package dan system handover.
5. Menjelaskan peran O&M dalam proses handover.
6. Memahami Operational Readiness dan kaitannya dengan commissioning.
7. Mengetahui cara mengelola outstanding items dan dokumen yang belum lengkap.
8. Memahami pentingnya as-built drawing, O&M manual, training, warranty, spare parts, serta asset register.
9. Mengetahui kontribusi Commissioning Technician dalam dokumentasi dan serah terima.
10. Menggunakan checklist pembelajaran untuk meninjau kesiapan handover secara sistematis.

---

## 2. Mengapa Reporting dan Handover Penting?

Commissioning tidak berhenti ketika peralatan berhasil dinyalakan atau satu test memperoleh hasil PASS. Hasil pekerjaan harus direkam, ditinjau, dan diserahkan agar Owner serta tim operasi mengetahui:

- Sistem apa yang telah dipasang dan diuji.
- Dokumen dan revisi apa yang menjadi dasar pekerjaan.
- Pengujian apa saja yang telah dilakukan.
- Hasil aktual dan status penerimaan pengujian.
- Deficiency apa yang ditemukan dan bagaimana statusnya.
- Batasan, pengecualian, atau outstanding item apa yang masih ada.
- Bagaimana sistem dioperasikan dan dipelihara.
- Siapa pihak yang dapat dihubungi untuk dukungan, warranty, dan eskalasi.

Tanpa dokumentasi yang baik, tim operasi mungkin menerima peralatan tanpa informasi memadai mengenai konfigurasi, batas operasi, alarm, maintenance, dan riwayat pengujian.

### 2.1 Reporting vs Handover vs Operational Readiness

| Istilah | Makna umum | Pertanyaan yang dijawab |
|---|---|---|
| Reporting | Merekam dan menyampaikan aktivitas, hasil, temuan, serta status commissioning | Apa yang dikerjakan dan apa hasilnya? |
| Handover | Proses formal penyerahan sistem, dokumen, tanggung jawab, dan informasi kepada pihak penerima | Apa yang diserahkan dan kepada siapa? |
| Operational Readiness | Kesiapan organisasi, personel, prosedur, fasilitas, dan sistem untuk menjalankan operasi | Apakah tim dan sistem siap dioperasikan? |

Ketiganya saling berkaitan, tetapi bukan hal yang sama. Sistem dapat memiliki test report lengkap namun tim operasi belum menyelesaikan pelatihan. Sebaliknya, tim operasi dapat sudah mengikuti training tetapi dokumen as-built belum lengkap.

---

## 3. Posisi Reporting dan Handover dalam Commissioning Lifecycle

Gambaran umum hubungan tahapan commissioning:

```text
REQUIREMENTS & DESIGN
        |
        v
PLANNING & DOCUMENT CONTROL
        |
        v
Cx1 — FACTORY VERIFICATION / FAT
        |
        v
Cx2 — INSTALLATION VERIFICATION
        |
        v
Cx3 — PRE-COMMISSIONING & STARTUP
        |
        v
Cx4 — FUNCTIONAL PERFORMANCE TESTING
        |
        v
Cx5 — INTEGRATED SYSTEMS TESTING
        |
        v
DEFICIENCY RESOLUTION & FINAL VERIFICATION
        |
        v
REPORTING & HANDOVER
        |
        v
OPERATIONAL READINESS / ACCEPTANCE
        |
        v
OPERATIONS & MAINTENANCE
```

> Diagram tersebut merupakan gambaran pembelajaran. Urutan, overlap, dan batas tiap tahapan dapat berbeda sesuai strategi serta dokumen proyek. Dokumentasi sebaiknya dibuat sepanjang proyek, bukan baru dikumpulkan menjelang handover.

### 3.1 Dokumentasi harus berjalan sejak awal

Contoh:
- Cx1: FAT report, factory inspection record, daftar temuan, dan dokumen vendor.
- Cx2: receiving/installation inspection record, foto, checklist, dan status deficiency.
- Cx3: readiness checklist, pre-commissioning record, startup record, dan hasil pemeriksaan.
- Cx4: approved functional test procedure, test sheet, hasil aktual, serta deficiency.
- Cx5: approved IST procedure, skenario, event log, hasil pengamatan, dan laporan IST.
- Penutupan: retest record, closure evidence, final commissioning summary, dan handover package.

Tidak semua dokumen tersebut wajib dalam format atau nama yang sama pada setiap proyek.

---

## 4. Jenis Laporan Commissioning

### 4.1 Daily Commissioning Report

Laporan harian mencatat aktivitas dan kondisi pekerjaan pada hari tersebut.

Informasi yang mungkin dimuat:
- Tanggal, waktu, dan area kerja.
- Sistem/peralatan yang menjadi scope.
- Aktivitas inspeksi atau pengujian.
- Personel dan organisasi yang terlibat.
- Dokumen/prosedur yang digunakan beserta revisinya.
- Hasil atau status pekerjaan.
- Deficiency atau hambatan.
- Permit, safety observation, atau kondisi khusus sesuai aturan pelaporan proyek.
- Rencana tindak lanjut.

Contoh narasi:

> Aktivitas hari ini meliputi installation verification pada peralatan di Electrical Room ER-02. Pemeriksaan dilakukan dengan mengacu pada approved drawing dan checklist inspeksi yang berlaku. Satu temuan terkait identifikasi feeder dicatat pada deficiency register untuk ditindaklanjuti oleh pihak terkait. Pengujian fungsi belum termasuk dalam scope aktivitas hari ini.

Narasi harus sesuai kegiatan yang benar-benar dilakukan. Jangan menulis aktivitas yang belum dilakukan atau mengklaim hasil yang belum diverifikasi.

### 4.2 Inspection Report

Inspection Report mencatat hasil pemeriksaan kondisi fisik, instalasi, identifikasi, dokumen, atau aspek lain yang termasuk scope inspeksi.

Contoh informasi:
- Checklist yang digunakan.
- Lokasi dan tag peralatan.
- Referensi drawing/specification.
- Item yang diperiksa.
- Kondisi aktual.
- Status hasil inspeksi.
- Foto atau bukti.
- Temuan dan tindak lanjut.
- Nama/otorisasi pemeriksa sesuai prosedur.

### 4.3 Test Report

Test Report mencatat pelaksanaan dan hasil pengujian.

Informasi yang umumnya relevan:
- Identitas sistem/peralatan.
- Tujuan dan ruang lingkup pengujian.
- Referensi prosedur dan revisi.
- Acceptance criteria yang disetujui.
- Prasyarat dan kondisi awal.
- Personel dan witness bila diperlukan.
- Instrumen yang digunakan serta informasi kalibrasi jika diwajibkan.
- Langkah pengujian sesuai prosedur.
- Expected result dan actual result.
- Timestamp, event log, trend, atau hasil pengukuran.
- PASS/FAIL/HOLD/N/A sesuai definisi proyek.
- Deficiency dan retest reference.
- Review serta approval.

**Penting:** Test report harus mencatat hasil aktual. Jangan mengubah data, menghilangkan hasil FAIL, atau mengganti acceptance criteria setelah pengujian untuk membuat hasil terlihat lulus.

### 4.4 Commissioning Progress Report

Laporan progress merangkum status commissioning dalam periode tertentu.

Contoh isi:
- Milestone dan progress per sistem.
- Aktivitas yang telah selesai.
- Aktivitas yang sedang berlangsung.
- Aktivitas yang tertunda dan penyebabnya.
- Jumlah temuan berdasarkan status/prioritas proyek.
- Retest yang belum selesai.
- Dokumen yang masih tertunda.
- Risiko dan isu interface.
- Kebutuhan keputusan atau eskalasi.

Progress tidak boleh hanya diukur dari jumlah checklist yang dicentang. Status harus mencerminkan pekerjaan, bukti, dan persetujuan yang sebenarnya.

### 4.5 Final Commissioning Report

Final Commissioning Report merangkum proses dan hasil commissioning untuk scope yang ditentukan proyek.

Isi yang mungkin mencakup:
1. Executive summary.
2. Project and system overview.
3. Scope dan batasan commissioning.
4. Referensi dokumen.
5. Ringkasan Cx1–Cx5 yang relevan.
6. Daftar peralatan/sistem yang diuji.
7. Ringkasan hasil test.
8. Daftar deficiency dan statusnya.
9. Retest dan verifikasi.
10. Deviation, exception, atau outstanding item.
11. Batasan dan asumsi.
12. Kesimpulan terhadap kriteria yang disetujui.
13. Lampiran test record, checklist, dan bukti pendukung.

Laporan final tidak boleh menyatakan seluruh sistem memenuhi persyaratan apabila masih ada pengecualian yang belum dijelaskan atau belum memperoleh keputusan resmi.

---

## 5. Dokumen Penting untuk Handover

Dokumen handover sering disusun dalam satu atau beberapa paket. Nama dan struktur folder berbeda antarproyek.

### 5.1 Dokumen desain dan konfigurasi

| Dokumen | Kegunaan |
|---|---|
| Approved drawings | Menunjukkan rancangan yang disetujui sebagai acuan proyek |
| As-built drawings | Mencatat kondisi akhir instalasi sesuai hasil pekerjaan dan proses verifikasi |
| Single-Line Diagram (SLD) | Menunjukkan arsitektur dan hubungan distribusi listrik |
| P&ID | Menunjukkan piping, instrumentasi, dan hubungan proses |
| Control schematic | Menjelaskan rangkaian kontrol terkait |
| Network architecture | Menjelaskan topologi dan hubungan komunikasi sistem |
| Point list / I/O list | Daftar point monitoring dan kontrol |
| Sequence of Operation (SOO) | Menjelaskan urutan dan logika operasi yang disetujui |
| Equipment schedule | Daftar peralatan dan data identifikasinya |

As-built harus menggambarkan kondisi aktual yang telah diverifikasi melalui proses proyek. Jangan mengubah drawing menjadi “as-built” hanya dengan mengubah judul file.

### 5.2 Dokumen vendor dan peralatan

Contoh dokumen:
- Vendor submittal yang disetujui.
- Technical datasheet.
- Installation manual.
- Operation and Maintenance (O&M) manual.
- FAT report.
- Certificate of conformity atau sertifikat lain jika dipersyaratkan.
- Warranty certificate.
- Spare parts list.
- Recommended maintenance schedule.
- Troubleshooting guidance dari OEM.
- Training material dari vendor.

### 5.3 Dokumen inspeksi dan pengujian

Contoh:
- Receiving inspection.
- Installation verification checklist.
- ITP dan inspection record.
- Pre-commissioning checklist.
- Startup record.
- FAT/SAT report sesuai scope proyek.
- FPT report.
- IST report.
- Test instrument records.
- Calibration certificate jika dipersyaratkan.
- Retest record.
- Deficiency register dan closure evidence.

### 5.4 Dokumen operasi dan pemeliharaan

Contoh:
- Operating procedures.
- Standard Operating Procedure (SOP).
- Emergency Operating Procedure (EOP).
- Method of Procedure (MOP), bila digunakan proyek.
- Preventive maintenance procedures.
- Maintenance schedule.
- Asset register.
- Equipment criticality information.
- Spare parts inventory.
- Warranty contact dan escalation matrix.
- Training attendance dan competency record bila dipersyaratkan.

Dokumen operasi harus ditinjau dan disahkan oleh pihak yang bertanggung jawab. Commissioning Technician tidak boleh membuat instruksi operasi final berdasarkan asumsi pribadi.

---

## 6. As-Built Drawing

### 6.1 Apa itu as-built drawing?

As-built drawing adalah dokumen gambar yang menggambarkan kondisi instalasi akhir sebagaimana dibangun, setelah perubahan lapangan diproses dan diverifikasi sesuai prosedur proyek.

Perubahan dapat terjadi karena:
- Approved design change.
- Field change yang telah melalui approval.
- Perubahan routing kabel atau pipa.
- Perubahan lokasi peralatan.
- Perubahan tag atau identifikasi.
- Perubahan detail instalasi yang disetujui.

### 6.2 Mengapa as-built penting?

Tim O&M menggunakannya untuk:
- Mengetahui lokasi peralatan.
- Memahami jalur kabel, pipa, dan distribusi.
- Menelusuri hubungan antarsistem.
- Merencanakan maintenance.
- Melakukan troubleshooting.
- Mengelola perubahan di masa depan.
- Menilai dampak pekerjaan terhadap sistem lain.

### 6.3 Peran Commissioning Technician

Commissioning Technician dapat membantu:
- Membandingkan kondisi lapangan dengan drawing yang berlaku.
- Mencatat perbedaan aktual.
- Mengambil bukti sesuai aturan proyek.
- Mengomunikasikan perubahan kepada tim engineering/document control.
- Memeriksa apakah drawing yang diperbarui tersedia saat kegiatan verifikasi.

Technician tidak otomatis berwenang mengubah atau menyetujui desain. Perubahan harus mengikuti design change/document control process.

---

## 7. O&M Manual dan Asset Information

### 7.1 Apa itu O&M Manual?

O&M Manual adalah dokumentasi dari OEM/vendor atau pihak yang ditunjuk yang menjelaskan informasi operasi dan pemeliharaan peralatan.

Informasi yang mungkin terdapat di dalamnya:
- Equipment description.
- Technical specifications.
- Installation information.
- Operating limits.
- Operating modes.
- Alarm and fault information.
- Maintenance requirements.
- Inspection requirements.
- Recommended spare parts.
- Troubleshooting guidance.
- OEM support information.

### 7.2 Contoh dokumen O&M berdasarkan peralatan

| Peralatan | Informasi yang penting bagi O&M |
|---|---|
| Transformer | Datasheet, batas operasi, inspeksi, maintenance, dan instruksi OEM |
| Switchgear/LV panel | Identifikasi, diagram, interlock information, maintenance, dan safety instruction |
| UPS | Operating mode, alarm, maintenance, battery information, dan OEM procedure |
| Generator | Operating information, maintenance, alarm, dan dokumen pengujian |
| Chiller | Operating mode, alarm, maintenance, water requirements, dan OEM instruction |
| CRAH/CRAC | Filter, fan, coil, sensor, alarm, dan maintenance |
| Pump | Datasheet, operating information, maintenance, dan spare parts |
| BMS/EPMS | Architecture, point list, SOO, user documentation, backup/configuration information sesuai kebijakan |

Jangan menggunakan tabel ini sebagai pengganti manual OEM yang spesifik terhadap model peralatan.

### 7.3 Asset Register

Asset Register adalah daftar aset yang dikelola organisasi. Field yang mungkin digunakan:
- Asset ID.
- Equipment tag.
- Equipment name.
- Manufacturer.
- Model.
- Serial number.
- Location.
- System.
- Installation/commissioning date.
- Warranty information.
- Criticality.
- Maintenance reference.
- O&M document reference.

Informasi serial number, lokasi, dan identitas aset harus diperiksa agar tidak terjadi duplikasi atau salah identifikasi.

---

## 8. Handover Dossier dan Turnover Package

### 8.1 Apa itu handover dossier?

Handover dossier adalah kumpulan dokumen dan bukti yang disusun untuk mendukung penyerahan sistem atau scope pekerjaan kepada pihak penerima.

Struktur dapat berbeda antarproyek. Contoh susunan:

```text
HANDOVER_PACKAGE/
│
├── 00_INDEX_AND_TRANSMITTAL/
│   ├── Document_Index
│   └── Handover_Transmittal
│
├── 01_DESIGN_AND_AS_BUILT/
│   ├── Approved_Drawings
│   ├── As_Built_Drawings
│   ├── SLD
│   ├── PID
│   └── Control_Drawings
│
├── 02_VENDOR_AND_EQUIPMENT/
│   ├── Datasheets
│   ├── Vendor_Submittals
│   ├── Certificates
│   └── Warranty
│
├── 03_COMMISSIONING_RECORDS/
│   ├── FAT
│   ├── Installation_Verification
│   ├── Precommissioning_Startup
│   ├── FPT
│   └── IST
│
├── 04_DEFICIENCY_AND_RETEST/
│   ├── Deficiency_Register
│   ├── Retest_Reports
│   └── Closure_Evidence
│
├── 05_OPERATION_AND_MAINTENANCE/
│   ├── OandM_Manuals
│   ├── SOP
│   ├── EOP
│   └── Maintenance_Schedule
│
├── 06_TRAINING_AND_ASSET/
│   ├── Training_Records
│   ├── Asset_Register
│   └── Spare_Parts
│
└── 07_FINAL_REPORTS/
    ├── Commissioning_Summary
    └── Handover_Acceptance
```

Struktur di atas merupakan contoh organisasi file, bukan kewajiban universal.

### 8.2 Document Index

Document Index membantu penerima mengetahui dokumen apa saja yang diserahkan.

Kolom yang dapat digunakan:
- Document ID.
- Document title.
- System/discipline.
- Revision.
- Document status.
- Date.
- File name/location.
- Prepared by.
- Reviewed/approved by jika berlaku.
- Remarks.

### 8.3 Document Transmittal

Transmittal adalah catatan formal pengiriman atau penyerahan dokumen. Informasi yang mungkin dicatat:
- Nomor transmittal.
- Pengirim dan penerima.
- Tanggal.
- Daftar dokumen.
- Revisi dan status.
- Tujuan pengiriman.
- Konfirmasi penerimaan sesuai proses document control.

Mengirim file melalui email atau folder bersama tidak otomatis berarti dokumen telah diterima atau disetujui secara formal.

---

## 9. Outstanding Items dan Handover dengan Pengecualian

Tidak semua proyek menyelesaikan seluruh item pada waktu yang sama. Ada proyek yang mengizinkan sebagian item tertentu tetap terbuka dengan persetujuan formal, batasan, mitigasi, owner, dan target penyelesaian. Ada pula item yang wajib diselesaikan sebelum system handover atau energization.

### 9.1 Contoh outstanding item

- Dokumen vendor belum diterima.
- As-built drawing belum memperoleh status final.
- Training tertentu belum selesai.
- Spare parts belum diserahkan.
- Deficiency masih terbuka.
- Retest belum dilakukan.
- Dokumen warranty belum lengkap.
- Item minor finishing belum selesai.

### 9.2 Informasi yang perlu dicatat

- ID outstanding item.
- Deskripsi dan lokasi.
- Sistem/peralatan terdampak.
- Alasan masih terbuka.
- Dampak terhadap keselamatan, fungsi, operasi, dan pemeliharaan.
- Risiko dan mitigasi yang disetujui.
- Penanggung jawab.
- Target penyelesaian.
- Bukti penyelesaian.
- Pihak yang menyetujui status tersebut.

### 9.3 Jangan menyamakan “outstanding” dengan “boleh diterima”

Status outstanding bukan persetujuan otomatis untuk mengoperasikan sistem. Apakah sistem boleh diterima atau dioperasikan dengan item terbuka harus diputuskan oleh pihak yang berwenang berdasarkan kontrak, risiko, dan prosedur proyek.

Temuan yang berdampak pada keselamatan, proteksi, fungsi kritis, redundancy, atau acceptance criteria dapat menjadi penghalang handover. Penilaian dan keputusan harus mengikuti proses formal.

---

## 10. Operational Readiness

### 10.1 Apa itu Operational Readiness?

Operational Readiness adalah kesiapan sistem dan organisasi untuk mengoperasikan serta memelihara fasilitas secara aman dan sesuai kebutuhan Owner.

Kesiapan tidak hanya berarti peralatan sudah terpasang. Kesiapan juga mencakup:
- Personel yang kompeten.
- SOP dan prosedur darurat.
- Dokumen yang benar.
- Sistem monitoring dan alarm.
- Akses serta kewenangan operasi.
- Maintenance planning.
- Spare parts dan dukungan vendor.
- Safety arrangements.
- Komunikasi dan escalation process.

### 10.2 Pilar Operational Readiness

```text
             OPERATIONAL READINESS
                       |
       +---------------+---------------+
       |               |               |
       v               v               v
   PEOPLE           PROCESS          SYSTEMS
   Personel         SOP/EOP          Equipment
   Training         MOP              BMS/EPMS
   Competency       Escalation       Alarm/Monitoring
       |               |               |
       +---------------+---------------+
                       |
                       v
             DOCUMENTS & RESOURCES
             As-built / O&M / Asset
             Spare parts / Tools
             Vendor support / Warranty
                       |
                       v
              SAFE OPERATIONS
```

### 10.3 People — Personel

Hal yang perlu dipertimbangkan:
- Struktur organisasi operasi.
- Peran dan tanggung jawab.
- Kompetensi teknis.
- Training vendor/OEM.
- Pemahaman sistem dan interdependensi.
- Shift handover.
- Emergency response.
- Daftar kontak dan escalation matrix.

Training harus memiliki bukti sesuai persyaratan proyek, misalnya agenda, materi, daftar hadir, dan evaluasi bila dipersyaratkan.

### 10.4 Process — Prosedur

Contoh prosedur:
- SOP: Standard Operating Procedure.
- EOP: Emergency Operating Procedure.
- MOP: Method of Procedure, jika digunakan.
- Preventive Maintenance Procedure.
- Incident Reporting Procedure.
- Permit to Work.
- LOTO.
- Shift Handover.
- Escalation Procedure.

Prosedur harus disetujui, terkendali revisinya, sesuai kondisi aktual, dan tersedia bagi personel yang membutuhkannya.

### 10.5 Systems — Sistem dan fasilitas

Kesiapan dapat meliputi:
- Sistem Electrical.
- Sistem Mechanical.
- Sistem Plumbing/Water.
- Fire detection dan fire protection.
- BMS/EPMS/DCIM.
- Security dan access control.
- Monitoring dan alarm.
- Komunikasi antarsistem.

Status kesiapan setiap sistem harus didukung bukti dan approval yang berlaku.

### 10.6 Documents & Resources

Contoh:
- As-built drawings.
- O&M manuals.
- Asset register.
- Maintenance schedule.
- Spare parts.
- Tools dan test equipment.
- Warranty dan vendor contacts.
- Training records.
- Emergency contacts.

---

## 11. Operational Handover: Contoh Per Sistem

### 11.1 Electrical

Informasi yang mungkin diperlukan tim operasi:
- SLD dan as-built distribution drawings.
- Equipment tag dan asset register.
- Datasheet transformer, switchgear, UPS, generator, PDU, dan peralatan terkait.
- Approved test records.
- Protection/coordination documentation sesuai scope proyek.
- Operating limits dan OEM instructions.
- Maintenance schedule.
- Alarm dan monitoring reference.
- Emergency procedure.
- Warranty dan vendor support.

Commissioning Technician dapat membantu memastikan test record dan identitas peralatan dapat ditelusuri. Pengoperasian dan switching dilakukan oleh personel yang berwenang sesuai prosedur.

### 11.2 Mechanical

Informasi yang mungkin diperlukan:
- Chilled water P&ID.
- Cooling system drawings.
- Equipment schedule.
- Chiller, CRAH/CRAC, pump, cooling tower, dan valve documentation.
- TAB report jika termasuk scope.
- Water treatment information.
- SOO dan control interface.
- Alarm/trend reference.
- Maintenance schedule.
- OEM O&M manual.

### 11.3 Plumbing dan Water

Informasi yang mungkin diperlukan:
- Plumbing drawings dan P&ID.
- Line list dan valve schedule.
- Tank/pump information.
- Drainage drawings.
- Water treatment records.
- Leak detection layout.
- Test/flushing/pressure-test records sesuai scope dan prosedur.
- Maintenance dan emergency response information.

### 11.4 BMS/EPMS/Controls

Informasi yang mungkin diperlukan:
- System architecture.
- Network diagram.
- Approved point list.
- SOO.
- Alarm matrix.
- Cause & effect matrix.
- Integration/interface matrix.
- Functional test dan IST records.
- User/role information sesuai kebijakan keamanan.
- Backup/configuration handover sesuai prosedur IT/OT.
- Vendor support dan maintenance information.

Informasi sensitif seperti kredensial, secret, atau konfigurasi keamanan harus diserahkan melalui proses aman yang ditentukan organisasi, bukan dimasukkan ke laporan umum atau repository publik.

---

## 12. Training dan Knowledge Transfer

Handover yang baik harus memastikan penerima memahami sistem yang akan dioperasikan.

### 12.1 Materi training yang mungkin dibutuhkan

- Overview arsitektur data center.
- Fungsi setiap sistem.
- Normal operating modes.
- Alarm dan event response.
- Interaksi Electrical–Mechanical–Controls.
- Maintenance requirements.
- Safety dan LOTO.
- Emergency response.
- Vendor escalation.
- Penggunaan BMS/EPMS/DCIM sesuai hak akses.

### 12.2 Bukti training

Bukti dapat mencakup:
- Training agenda.
- Materi presentasi.
- Nama trainer dan peserta.
- Tanggal dan durasi.
- Daftar hadir.
- Evaluasi atau competency assessment bila dipersyaratkan.
- Catatan pertanyaan dan tindak lanjut.

Kehadiran training saja tidak selalu membuktikan kompetensi. Metode evaluasi harus mengikuti ketentuan Owner/proyek.

---

## 13. Warranty, Spare Parts, dan Vendor Support

### 13.1 Warranty

Informasi yang perlu diperiksa:
- Equipment dan serial number yang tercakup.
- Masa berlaku warranty.
- Tanggal mulai warranty dan dasar penentuannya.
- Syarat dan pengecualian.
- Proses klaim.
- Kontak vendor/OEM.
- Dokumen pendukung.

Jangan mengasumsikan masa warranty dimulai pada tanggal FAT, delivery, startup, atau handover. Periksa kontrak dan dokumen warranty yang berlaku.

### 13.2 Spare Parts

Informasi yang mungkin dibutuhkan:
- Spare part number.
- Description.
- Manufacturer.
- Quantity yang diserahkan.
- Storage requirement.
- Shelf life bila relevan.
- Lokasi penyimpanan.
- Identitas penerima.

### 13.3 Vendor Support

Tim operasi mungkin memerlukan:
- Kontak service desk.
- Escalation route.
- Response arrangement sesuai kontrak.
- Daftar authorized service provider.
- Warranty claim process.
- Remote support policy.
- Batas akses vendor ke sistem.

---

## 14. Peran Commissioning Technician dalam Reporting dan Handover

Peran spesifik mengikuti organisasi proyek, tetapi kontribusi umum meliputi:

### 14.1 Saat pengumpulan data

- Mencatat aktivitas inspeksi dan test.
- Mengisi checklist sesuai hasil aktual.
- Mengumpulkan foto dan bukti yang diizinkan.
- Mencatat tag, lokasi, tanggal, dan referensi dokumen.
- Menyimpan hasil pengujian sesuai aturan document control.
- Melaporkan kondisi yang belum sesuai.

### 14.2 Saat review dokumen

- Memastikan dokumen yang digunakan memiliki revisi yang benar.
- Memastikan test record memiliki identitas peralatan yang jelas.
- Memeriksa kelengkapan kolom dan bukti.
- Mengidentifikasi data yang belum lengkap.
- Mengomunikasikan ketidaksesuaian kepada engineer/lead yang berwenang.

### 14.3 Saat handover

- Membantu mengumpulkan commissioning records.
- Memastikan daftar deficiency dan retest diperbarui.
- Membantu menelusuri bukti untuk setiap sistem.
- Mendukung walkdown sesuai penugasan.
- Menyampaikan kondisi aktual dan batasan yang diketahui.
- Membantu memastikan dokumen diserahkan melalui jalur resmi.

### 14.4 Batas kewenangan

Commissioning Technician tidak otomatis berwenang untuk:
- Menyatakan seluruh proyek diterima.
- Menyetujui deviation atau concession.
- Menyetujui as-built design.
- Menyetujui O&M manual.
- Menetapkan bahwa sistem boleh beroperasi.
- Menutup semua deficiency.
- Mengambil alih tanggung jawab operasi.

Keputusan formal dilakukan oleh pihak yang ditunjuk dalam kontrak dan prosedur proyek.

---

## 15. Walkdown dan Handover Meeting

### 15.1 Apa itu handover walkdown?

Walkdown adalah pemeriksaan bersama di lokasi untuk meninjau kondisi sistem, identifikasi peralatan, akses, housekeeping, label, dokumen, serta outstanding items sesuai scope.

Contoh hal yang ditinjau:
- Equipment tag sesuai asset register.
- Akses operasi dan maintenance.
- Label dan signage.
- Kondisi fisik dan housekeeping.
- Guarding dan safety signage.
- Akses ke isolator/valve sesuai ketentuan.
- Kondisi kebocoran atau kerusakan yang terlihat.
- Status deficiency.
- Kesesuaian kondisi aktual dengan dokumen yang diserahkan.

Walkdown tidak menggantikan pengujian teknis yang diwajibkan.

### 15.2 Handover meeting

Agenda yang mungkin digunakan:
1. Konfirmasi scope dan batas penyerahan.
2. Review commissioning summary.
3. Review test status.
4. Review deficiency/outstanding items.
5. Review as-built drawings.
6. Review O&M documentation.
7. Review training dan competency records.
8. Review warranty dan spare parts.
9. Review operational procedures.
10. Review risiko, pengecualian, dan mitigasi.
11. Konfirmasi pihak penerima dan persetujuan.
12. Pencatatan action items dan target penyelesaian.

---

## 16. Contoh Handover Readiness Checklist

Checklist berikut merupakan contoh pembelajaran. Kriteria resmi dan status yang digunakan harus mengikuti prosedur proyek.

### A. Commissioning Completion

- [ ] Scope commissioning telah didefinisikan.
- [ ] FAT record yang termasuk scope tersedia.
- [ ] Installation verification record tersedia.
- [ ] Pre-commissioning/startup record tersedia.
- [ ] FPT record tersedia.
- [ ] IST record tersedia jika dipersyaratkan.
- [ ] Retest record tersedia.
- [ ] Hasil pengujian telah direview oleh pihak yang berwenang.
- [ ] Pengecualian dan batasan telah dicatat.

### B. Deficiency Management

- [ ] Deficiency register terbaru tersedia.
- [ ] Setiap temuan memiliki ID dan lokasi.
- [ ] Owner temuan telah ditetapkan.
- [ ] Bukti tindakan perbaikan tersedia.
- [ ] Retest telah dilakukan bila diwajibkan.
- [ ] Outstanding item telah dinilai dan disetujui sesuai prosedur.
- [ ] Tidak ada temuan yang ditutup tanpa bukti/approval yang diwajibkan.

### C. Technical Documentation

- [ ] Approved drawings tersedia.
- [ ] As-built drawings tersedia sesuai status yang dipersyaratkan.
- [ ] SLD/P&ID/control drawings tersedia sesuai scope.
- [ ] Equipment datasheet tersedia.
- [ ] O&M manual tersedia.
- [ ] SOO dan point list tersedia jika relevan.
- [ ] Test records dan certificate tersedia sesuai persyaratan.
- [ ] Document index diperbarui.

### D. Operations & Maintenance

- [ ] SOP tersedia dan disetujui.
- [ ] EOP tersedia jika dipersyaratkan.
- [ ] Maintenance plan tersedia.
- [ ] Asset register diperbarui.
- [ ] Spare parts diserahkan sesuai ketentuan.
- [ ] Warranty documents tersedia.
- [ ] Vendor support contacts tersedia.
- [ ] Training telah dilakukan sesuai persyaratan.
- [ ] Shift handover dan escalation arrangements dipahami.

### E. Safety and Operational Controls

- [ ] Safety documentation relevan tersedia.
- [ ] Permit dan LOTO process dipahami oleh personel terkait.
- [ ] Emergency response arrangements ditetapkan.
- [ ] Access control dan authorization sesuai kebijakan.
- [ ] Alarm response responsibilities jelas.
- [ ] Risiko dan outstanding item telah dikomunikasikan.
- [ ] Keputusan operational acceptance dibuat oleh pihak berwenang.

---

## 17. Contoh Format Handover Summary

```text
SYSTEM HANDOVER SUMMARY

A. PROJECT INFORMATION
Project Name:
Building / Area:
System:
Equipment / Package:
Handover Package Reference:
Date:

B. SCOPE
Description of System:
Included Equipment:
Interfaces / Boundaries:
Excluded Items:

C. COMMISSIONING STATUS
Cx1 / FAT Status:
Cx2 / Installation Verification Status:
Cx3 / Pre-Commissioning & Startup Status:
Cx4 / FPT Status:
Cx5 / IST Status:
Relevant Test Report References:

D. DEFICIENCY STATUS
Total Open Items:
Critical / High Items (project classification):
Other Outstanding Items:
Approved Exceptions:
Deficiency Register Reference:

E. DOCUMENTATION
As-Built Drawing Status:
O&M Manual Status:
SLD / P&ID / Control Drawing Status:
Asset Register Status:
Warranty Documents:
Spare Parts Records:
Training Records:

F. OPERATIONAL READINESS
SOP Status:
EOP Status:
Maintenance Plan:
Operations Training:
Vendor Support:
Safety / Permit / LOTO Arrangements:
Known Limitations:

G. HANDOVER DECISION
Handover Status:
Conditions / Exceptions:
Required Follow-up:
Responsible Party:
Target Date:

H. REVIEW & APPROVAL
Prepared By:
Reviewed By:
Receiving Representative:
Approving Authority:
Date:
```

Form ini hanya contoh struktur. Gunakan template resmi Owner/proyek jika tersedia.

---

## 18. Contoh Studi Kasus

### Case Study 1 — Test PASS, O&M Manual Belum Ada

**Situasi:** UPS telah menyelesaikan pengujian sesuai scope dan hasilnya memenuhi acceptance criteria. Namun O&M manual final belum diterima.

**Pertanyaan:**
1. Apakah test PASS otomatis berarti handover lengkap?
2. Apa tindakan yang perlu dicatat?
3. Siapa yang menentukan apakah item ini menghalangi handover?

**Pembahasan:**
1. Tidak. Hasil pengujian dan kelengkapan handover merupakan aspek yang berbeda.
2. Catat dokumen yang belum tersedia, vendor/peralatan terkait, status permintaan, owner, target, dan dampak terhadap operasi.
3. Keputusan dibuat oleh pihak berwenang sesuai kontrak dan handover procedure.

### Case Study 2 — As-Built Berbeda dari Lapangan

**Situasi:** Saat walkdown, jalur pipa aktual tidak sama dengan as-built drawing yang diserahkan.

**Pembahasan:**
- Catat lokasi, line/tag, drawing number, revisi, dan kondisi aktual.
- Lampirkan bukti yang diizinkan.
- Eskalasi kepada engineering/document control.
- Pastikan perubahan diproses melalui approval yang benar.
- Perbarui dan verifikasi as-built sebelum dinyatakan memenuhi persyaratan handover.

### Case Study 3 — Training Belum Lengkap

**Situasi:** Peralatan telah diuji, tetapi sebagian personel operasi belum mengikuti training yang dipersyaratkan.

**Pembahasan:**
- Catat topik training, peserta/kelompok yang belum mengikuti, dan persyaratan yang berlaku.
- Tentukan jadwal dan penanggung jawab.
- Simpan training record.
- Lakukan evaluasi kompetensi bila diwajibkan.
- Keputusan kesiapan operasi mengikuti kriteria Owner/proyek.

### Case Study 4 — Deficiency Masih Terbuka

**Situasi:** Satu deficiency terkait fungsi monitoring masih terbuka ketika paket sistem akan diserahkan.

**Pembahasan:**
- Tinjau dampak pada monitoring, alarm response, keselamatan, dan fungsi sistem.
- Pastikan klasifikasi serta risiko ditetapkan sesuai prosedur.
- Jangan menganggap item dapat diterima hanya karena diberi label “minor”.
- Jika handover dengan outstanding item diizinkan, harus ada persetujuan formal, mitigasi, owner, dan target penyelesaian.
- Jika item menghalangi acceptance, selesaikan dan verifikasi terlebih dahulu.

### Case Study 5 — Dokumen Banyak tetapi Tidak Terkendali

**Situasi:** Folder handover berisi banyak file, tetapi beberapa file tidak memiliki revisi, status, atau identitas sistem yang jelas.

**Pembahasan:**
- Susun document index.
- Verifikasi document number, title, revision, status, dan system reference.
- Identifikasi dokumen superseded.
- Terapkan document control dan transmittal.
- Jangan menganggap jumlah file yang banyak sebagai bukti handover yang berkualitas.

---

## 19. Kesalahan Umum dalam Reporting dan Handover

1. Mengumpulkan dokumen hanya menjelang akhir proyek.
2. Menggunakan drawing atau test procedure yang sudah superseded.
3. Mengisi test report tanpa mencatat actual result.
4. Mengubah data atau menghilangkan hasil FAIL.
5. Menulis “system complete” tanpa menjelaskan scope dan pengecualian.
6. Tidak menghubungkan deficiency dengan retest evidence.
7. Menganggap as-built sama dengan approved design drawing.
8. Menyerahkan O&M manual yang tidak sesuai model peralatan.
9. Tidak memperbarui asset register.
10. Tidak mencatat warranty dan spare parts.
11. Menganggap kehadiran training otomatis membuktikan kompetensi.
12. Menyerahkan dokumen tanpa index dan transmittal.
13. Mengabaikan outstanding items.
14. Menganggap test PASS berarti sistem otomatis siap operasi.
15. Mengambil keputusan acceptance di luar kewenangan.

---

## 20. Kualitas Data dan Document Control

Dokumen handover harus:
- Memiliki identitas yang jelas.
- Menggunakan nomor dokumen dan revisi yang benar.
- Memiliki status yang dapat dipahami.
- Terhubung dengan sistem/peralatan yang tepat.
- Dapat ditelusuri ke test, inspection, dan deficiency terkait.
- Disimpan di lokasi yang ditetapkan.
- Memiliki approval jika diwajibkan.
- Dilindungi sesuai klasifikasi keamanan informasi proyek.

### 20.1 Traceability

Contoh hubungan data:

```text
EQUIPMENT TAG
     |
     +---- Approved Drawing
     |
     +---- Installation Inspection
     |
     +---- FAT / Vendor Record
     |
     +---- Startup Record
     |
     +---- FPT Test Report
     |
     +---- IST Scenario (if applicable)
     |
     +---- Deficiency / Retest
     |
     +---- O&M Manual
     |
     +---- Asset Register
     |
     +---- Handover Package
```

Dengan traceability, penerima dapat menelusuri riwayat suatu peralatan tanpa harus mencari informasi secara acak di banyak folder.

### 20.2 File naming — contoh

Contoh pola nama file, jika diizinkan oleh document control proyek:

```text
PROJECT_SYSTEM_DOCUMENTTYPE_TAG_REVISION_DATE
```

Contoh ilustratif:

```text
DC01_ELEC_FPT_UPS-01_REV-A_2026-12-30.pdf
DC01_MECH_INSTALL_CHWP-01_REV-B_2026-12-30.pdf
DC01_CTRL_POINTTEST_BMS-01_REV-A_2026-12-30.pdf
```

Gunakan format penamaan resmi proyek jika telah ditentukan.

---

## 21. Ringkasan Modul

- Reporting mencatat aktivitas, kondisi, hasil, dan temuan commissioning.
- Handover adalah proses formal penyerahan sistem, dokumen, dan informasi kepada pihak penerima.
- Operational Readiness mencakup kesiapan sistem, personel, prosedur, dokumen, dan sumber daya.
- Dokumentasi harus dikumpulkan sejak Cx1 hingga Cx5, bukan hanya pada akhir proyek.
- Test report harus menunjukkan expected result, actual result, acceptance criteria, bukti, dan status yang benar.
- As-built drawing harus menggambarkan kondisi akhir yang telah diverifikasi.
- O&M manual, asset register, warranty, spare parts, dan training records mendukung operasi dan pemeliharaan.
- Outstanding items harus dinilai dan diproses sesuai prosedur; status outstanding bukan persetujuan otomatis untuk beroperasi.
- Handover dossier perlu memiliki document index dan proses transmittal yang terkendali.
- Commissioning Technician berkontribusi melalui dokumentasi akurat, bukti, traceability, walkdown, dan koordinasi.
- Keputusan formal acceptance dan operational readiness berada pada pihak yang berwenang sesuai proyek.

---

## 22. Latihan Soal

### A. Pilihan Ganda

**1. Apa tujuan utama commissioning reporting?**

A. Membuat jumlah dokumen sebanyak mungkin  
B. Merekam dan menyampaikan aktivitas, hasil, status, serta temuan secara dapat ditelusuri  
C. Menggantikan semua test procedure  
D. Menghindari review  

**2. Apa perbedaan utama reporting dan handover?**

A. Tidak ada perbedaan  
B. Reporting merekam hasil; handover adalah proses penyerahan sistem dan informasi kepada penerima  
C. Reporting hanya untuk vendor  
D. Handover hanya berupa foto  

**3. Apa fungsi as-built drawing?**

A. Menunjukkan konsep awal saja  
B. Menggambarkan kondisi akhir instalasi sesuai hasil pekerjaan dan verifikasi proyek  
C. Menggantikan O&M manual  
D. Menjadi bukti semua test telah PASS  

**4. Apa isi penting test report?**

A. Hanya nama peralatan  
B. Expected result, actual result, acceptance criteria, bukti, dan status hasil  
C. Opini pribadi  
D. Hanya tanda tangan  

**5. Apakah test PASS otomatis berarti handover lengkap?**

A. Ya, selalu  
B. Tidak, handover juga mencakup dokumen, training, asset, prosedur, dan persyaratan lain  
C. Ya, jika peralatan sudah menyala  
D. Ya, jika vendor hadir  

**6. Apa fungsi O&M manual?**

A. Menjelaskan informasi operasi dan pemeliharaan peralatan  
B. Menggantikan seluruh prosedur site  
C. Menjadi daftar deficiency  
D. Menentukan semua acceptance criteria proyek  

**7. Apa fungsi asset register?**

A. Daftar aset dan identitas/informasi pengelolaannya  
B. Daftar pengunjung gedung  
C. Daftar alarm saja  
D. Daftar semua email proyek  

**8. Apa yang harus dilakukan terhadap outstanding item?**

A. Dihapus dari laporan  
B. Dianggap selesai jika jadwal mendesak  
C. Dicatat, dinilai, diberi owner, dan diproses sesuai prosedur serta approval  
D. Diserahkan tanpa penjelasan  

**9. Apa yang dimaksud Operational Readiness?**

A. Hanya peralatan sudah menyala  
B. Kesiapan sistem, personel, proses, dokumen, dan sumber daya untuk operasi  
C. Hanya ruang server sudah dingin  
D. Hanya vendor sudah meninggalkan lokasi  

**10. Siapa yang memutuskan formal acceptance?**

A. Siapa pun yang membuat laporan  
B. Selalu Commissioning Technician  
C. Pihak yang berwenang sesuai kontrak dan prosedur proyek  
D. Siapa pun yang hadir dalam walkdown  

### B. Pertanyaan Esai

1. Jelaskan hubungan reporting, handover, dan operational readiness.
2. Sebutkan dokumen utama yang perlu dipertimbangkan dalam handover data center.
3. Mengapa as-built drawing harus sesuai kondisi aktual yang telah diverifikasi?
4. Apa saja informasi penting yang sebaiknya tersedia dalam O&M manual?
5. Mengapa test PASS tidak otomatis membuktikan seluruh proses handover selesai?
6. Jelaskan fungsi handover dossier, document index, dan transmittal.
7. Apa yang harus dilakukan jika masih ada outstanding item?
8. Jelaskan peran Commissioning Technician dalam proses handover.
9. Apa saja pilar Operational Readiness?
10. Mengapa traceability penting bagi tim O&M?

### C. Kunci Jawaban Pilihan Ganda

| Nomor | Jawaban | Penjelasan |
|---|---|---|
| 1 | B | Reporting menyimpan informasi aktivitas, hasil, dan temuan secara terstruktur |
| 2 | B | Reporting adalah pencatatan; handover adalah penyerahan formal |
| 3 | B | As-built merepresentasikan kondisi akhir yang diverifikasi |
| 4 | B | Test report harus menunjukkan hasil yang dapat ditinjau |
| 5 | B | Handover memiliki persyaratan lebih luas daripada hasil test |
| 6 | A | O&M manual mendukung operasi dan maintenance peralatan |
| 7 | A | Asset register mengidentifikasi dan mengelola informasi aset |
| 8 | C | Outstanding item harus dikelola dan disetujui sesuai prosedur |
| 9 | B | Readiness mencakup sistem dan organisasi |
| 10 | C | Acceptance merupakan keputusan pihak berwenang sesuai proyek |

---

## 23. Glosarium

| Istilah | Penjelasan |
|---|---|
| Reporting | Pencatatan dan penyampaian aktivitas, hasil, serta status |
| Handover | Penyerahan sistem, dokumen, dan informasi kepada pihak penerima |
| Operational Readiness | Kesiapan sistem dan organisasi untuk menjalankan operasi |
| Daily Report | Laporan aktivitas harian |
| Inspection Report | Catatan hasil pemeriksaan |
| Test Report | Catatan pelaksanaan dan hasil pengujian |
| Commissioning Summary | Ringkasan aktivitas dan hasil commissioning |
| Handover Dossier | Kumpulan dokumen dan bukti untuk serah terima |
| Turnover Package | Paket dokumen/rekaman untuk penyerahan scope atau sistem |
| As-built Drawing | Gambar yang merepresentasikan kondisi akhir instalasi |
| O&M Manual | Manual operasi dan pemeliharaan |
| Asset Register | Daftar aset beserta identitas dan informasi pengelolaannya |
| Warranty | Jaminan sesuai syarat dan ketentuan vendor/kontrak |
| Spare Parts | Suku cadang |
| Document Index | Daftar dokumen dalam suatu paket |
| Transmittal | Catatan formal pengiriman/penyerahan dokumen |
| Outstanding Item | Item yang belum selesai atau belum ditutup |
| Walkdown | Pemeriksaan bersama di lokasi |
| SOP | Standard Operating Procedure |
| EOP | Emergency Operating Procedure |
| MOP | Method of Procedure |
| O&M | Operations and Maintenance |
| CxA | Commissioning Authority |

---

## 24. Referensi dan Dokumen yang Perlu Dipelajari

Prioritaskan dokumen resmi proyek dan OEM yang berlaku:

1. Project Commissioning Plan.
2. Project Quality Plan dan handover/turnover procedure.
3. Contract handover requirements dan Owner requirements.
4. Document Control Procedure.
5. Approved drawings dan as-built requirements.
6. Approved ITP dan test procedures.
7. FAT, installation verification, pre-commissioning, FPT, dan IST records.
8. Deficiency register dan retest records.
9. Vendor datasheets, installation manuals, dan O&M manuals.
10. SOP, EOP, MOP, maintenance plans, dan emergency procedures.
11. Asset register dan spare parts documentation.
12. Training records dan competency requirements.
13. Warranty certificates dan vendor support agreements.
14. Pedoman Commissioning Process dari ASHRAE serta standar/pedoman yang secara resmi ditetapkan dalam kontrak proyek.

> **Prinsip akhir:** Commissioning yang baik tidak hanya membuktikan bahwa sistem pernah diuji. Commissioning yang baik meninggalkan bukti yang akurat, dokumen yang dapat ditelusuri, temuan yang dikelola, serta informasi yang cukup agar pihak operasi dapat menerima dan mengelola sistem sesuai tanggung jawabnya.
