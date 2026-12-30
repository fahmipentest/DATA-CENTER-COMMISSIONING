[01_CX3_ELECTRICAL_PRECOMMISSIONING_STARTUP.md](https://github.com/user-attachments/files/37012790/01_CX3_ELECTRICAL_PRECOMMISSIONING_STARTUP.md)
# Cx3 Electrical — Pre-Commissioning & Startup

## 1. Pendahuluan
Cx3 Electrical berfokus pada kesiapan sistem elektrikal sebelum pengujian fungsi dan operasi lebih lanjut. Setelah instalasi diperiksa pada tahap sebelumnya, tim memastikan dokumen, inspeksi, test record, proteksi, auxiliary supply, interlock, dan kondisi keselamatan telah memenuhi prerequisite untuk aktivitas yang direncanakan.

**Penting:** Cx3 dalam repository ini berarti Pre-Commissioning & Startup. Pembagian aktual berbeda antarproyek. Materi ini bukan instruksi switching atau energization.

## 2. Gambaran sistem
```mermaid
flowchart LR
 U[Utility] --> T[Transformer] --> MV[MV Switchgear] --> LV[LV Switchgear]
 G[Generator] --> ATS[ATS / Paralleling] --> LV
 LV --> UPS[UPS] --> PDU[PDU / RPP] --> IT[Critical Loads]
 LV --> M[Mechanical Loads]
```
Sistem dapat mencakup transformer, MV/LV switchgear, generator, ATS/STS, UPS, battery, PDU/RPP, busway, MCC, protection relays, metering, grounding, dan auxiliary systems.

## 3. Tujuan Cx3 Electrical
- Memastikan prerequisite dokumen dan inspeksi tersedia.
- Memastikan deficiency yang menghalangi pekerjaan telah ditutup atau dikendalikan secara formal.
- Memeriksa kesiapan equipment dan sistem bantu.
- Memastikan test record yang diwajibkan telah tersedia dan ditinjau.
- Mendukung pre-commissioning dan startup sesuai prosedur approved.
- Merekam hasil, alarm, abnormality, dan status readiness secara akurat.

## 4. Dokumen dan prerequisite
| Dokumen / record | Yang diverifikasi |
|---|---|
| Approved SLD dan schematics | Konfigurasi dan batas sistem |
| Approved switching/energization procedure | Otorisasi dan urutan kerja resmi |
| Approved ITP dan test procedures | Scope, hold/witness point, acceptance |
| Cx2 installation records | Status verifikasi instalasi |
| Cable/termination test records | Hasil pengujian yang diwajibkan |
| Insulation/continuity/earthing records | Bukti pengujian sesuai scope |
| Protection relay test/settings records | Status pengujian dan approval setting |
| OEM manuals | Persyaratan startup dan batas operasi |
| Equipment datasheets | Rating dan operating limits |
| Permit, RA/JSA, LOTO plan | Safety control |
| Deficiency/punch list | Item penghalang dan status closure |
| Calibration certificates | Validitas alat ukur yang digunakan |

Dokumen yang diperlukan bergantung pada equipment dan ITP. Jangan menganggap seluruh pengujian harus dilakukan pada satu tahap tertentu.

## 5. Konsep pre-commissioning Electrical

### 5.1 Readiness review
Sebelum aktivitas dimulai, pastikan:
- equipment tag dan system boundary jelas;
- instalasi dan inspeksi terdokumentasi;
- deficiency kritis/hold point telah diselesaikan atau statusnya ditentukan secara resmi;
- prosedur terbaru telah disetujui dan tersedia di lokasi;
- personel, supervisor, switching authority, dan witness yang diperlukan telah ditetapkan;
- permit, risk assessment, toolbox talk, emergency arrangements, dan LOTO/isolation plan siap;
- test instruments sesuai, terverifikasi/terkalibrasi, dan digunakan oleh personel kompeten.

### 5.2 Pemeriksaan kesiapan visual dan administratif
Periksa keberadaan/kelengkapan:
- equipment label, warning signage, circuit identification;
- panel enclosure, covers, barriers, dan access control;
- cable termination record dan test evidence;
- grounding/bonding record;
- protection relay documentation dan approved settings;
- battery documentation, ventilation, monitoring, dan safety provisions;
- generator auxiliary readiness documentation;
- status housekeeping, water ingress protection, dan ruang kerja.

Pemeriksaan visual tidak menggantikan pengujian elektrikal.

### 5.3 Test record review
Commissioning Technician dapat memeriksa apakah record:
- menyebut equipment tag dan lokasi yang tepat;
- mengacu pada prosedur dan revisi yang benar;
- mencantumkan alat ukur dan identitas/kalibrasinya bila dipersyaratkan;
- mencatat hasil aktual, acceptance criteria, tanggal, pelaksana, dan witness;
- memiliki status pass/fail/hold yang jelas;
- telah ditinjau dan ditandatangani sesuai workflow proyek.

Jangan mengubah atau menyalin hasil test tanpa sumber aslinya.

## 6. Equipment-specific readiness

| Equipment | Fokus readiness yang perlu ditinjau |
|---|---|
| Transformer | Installation records, oil/insulation-related test records bila berlaku, accessories, protection, cooling, earthing, OEM readiness |
| MV/LV switchgear | Mechanical completion, barriers/covers, relay and interlock records, control supply, labeling, approved switching plan |
| UPS | Input/output interface records, battery readiness, ventilation, bypass arrangement documentation, alarms/monitoring, OEM startup prerequisites |
| Battery system | Correct configuration documentation, physical condition, ventilation, monitoring, safety provisions, test records |
| Generator | Fuel/lube/cooling/exhaust auxiliary readiness records, battery/starting system, protection, ventilation, permits and OEM checklist |
| ATS/STS | Source/load interface records, control power, status/indication documentation, approved functional/startup procedure |
| PDU/RPP/busway | Installation and test records, circuit identification, grounding, covers/barriers, load interface readiness |
| MCC | Motor/cable records, protection documentation, interlock and control readiness |

Tabel ini adalah panduan review, bukan urutan kerja atau instruksi pengoperasian.

## 7. Startup governance dan batas kewenangan
Startup/energization harus berada di bawah kendali personel yang ditunjuk proyek. Commissioning Technician:
- memastikan checklist dan prerequisite tersedia;
- menghadiri briefing dan memahami batas sistem;
- mengamati pekerjaan dari posisi aman sesuai arahan;
- mencatat status, indikasi, alarm, dan hasil yang disampaikan/diukur oleh personel berwenang;
- segera melaporkan kondisi abnormal;
- tidak mengoperasikan breaker, isolator, earthing switch, bypass, atau control switch tanpa kewenangan eksplisit.

Tidak ada langkah switching atau energization yang dapat disimpulkan dari modul ini. Gunakan approved procedure khusus proyek.

## 8. Peran Commissioning Technician
- Menyiapkan readiness dossier dan checklist.
- Memverifikasi tag, dokumen, revision, dan status deficiency.
- Memastikan test records dapat ditelusuri.
- Mengkoordinasikan witness/hold point sesuai ITP.
- Merekam observation secara faktual.
- Membuat deficiency bila prerequisite belum terpenuhi.
- Mengeskalasi abnormality dan menghentikan keterlibatan bila kondisi tidak aman.

## 9. Tools dan perlengkapan
Dokumen approved, tablet/drawing, checklist, camera sesuai site rules, label/tag reference, dan PPE sesuai risk assessment. Electrical test instruments (misalnya insulation tester, micro-ohmmeter, relay test set, power quality analyzer, multimeter) hanya digunakan oleh personel kompeten berdasarkan prosedur approved dan dengan calibration/verification status yang sesuai.

## 10. Acceptance criteria
Gunakan project specifications, approved test procedure, OEM limits, approved relay settings, approved ITP, dan contract requirements. Jangan menetapkan nilai insulation resistance, contact resistance, earth resistance, torque, battery autonomy, voltage/frequency, atau protection setting secara generik.

## 11. Common Cx3 deficiencies
| Temuan | Dampak | Tindak lanjut |
|---|---|---|
| Test record tidak mencantumkan tag | Hasil tidak dapat ditelusuri | Klarifikasi dan perbaiki record |
| Calibration evidence tidak tersedia | Validitas hasil diragukan | Verifikasi alat/sertifikat |
| Protection setting belum approved | Risiko operasi/proteksi | Hold dan eskalasi |
| Deficiency instalasi masih open | Readiness belum terbukti | Closure sesuai workflow |
| Label/circuit schedule tidak konsisten | Risiko salah identifikasi | Rekonsiliasi dokumen dan label |
| Permit/LOTO plan belum siap | Aktivitas tidak aman | Jangan mulai; lengkapi kontrol |
| OEM prerequisite belum dipenuhi | Risiko startup gagal/kerusakan | Review OEM checklist |

## 12. Contoh checklist Cx3 Electrical
**Ilustrasi pembelajaran — bukan checklist resmi proyek.**
| No. | Readiness item | Evidence/reference | Status | Remarks |
|---:|---|---|---|---|
| 1 | Approved procedure/revision tersedia | Document register | Open/Ready/Hold | |
| 2 | Cx2 installation record tersedia | Cx2 checklist | | |
| 3 | Deficiency penghalang ditutup | Punch list | | |
| 4 | Required electrical test records direview | Test dossier | | |
| 5 | Protection documentation approved | Relay record | | |
| 6 | Grounding/bonding evidence tersedia | Test record | | |
| 7 | OEM prerequisites diperiksa | OEM checklist | | |
| 8 | Permit/RA/LOTO arrangements siap | Safety documents | | |
| 9 | Authorized personnel/witness ditetapkan | Attendance/approval | | |
| 10 | Abnormality dan status direkam | Cx log | | |

### Contoh observation
- **Equipment:** UPS-01
- **Temuan:** Dokumen hasil pengujian baterai belum tercantum pada readiness dossier.
- **Status:** Hold untuk aktivitas yang mensyaratkan dokumen tersebut.
- **Tindakan:** Koordinasi dengan tim Electrical/vendor untuk menyerahkan dan meninjau record sesuai ITP.

## 13. Safety
Electrical hazards dapat menyebabkan fatality, arc flash, shock, fire, dan equipment damage. Patuhi site electrical safety rules, permit, RA/JSA, toolbox talk, LOTO, access restriction, arc-flash controls, dan emergency plan. Jangan menganggap circuit aman hanya karena indikator tampak off. Verifikasi kondisi aman dilakukan oleh personel berwenang menggunakan prosedur yang berlaku. Jangan melakukan switching atau live testing berdasarkan modul belajar ini.

## 14. Studi kasus
Tim menjadwalkan startup UPS, tetapi readiness dossier belum memiliki bukti pengujian baterai yang dipersyaratkan dan status satu deficiency masih open. Commissioning Technician memeriksa ITP/OEM prerequisite, mencatat gap, mengeskalasi, dan menahan readiness confirmation sampai bukti ditinjau dan status deficiency diselesaikan sesuai workflow. Technician tidak mencoba startup sendiri.

## 15. Knowledge assessment
1. Apa perbedaan Cx2 dan Cx3?
2. Mengapa test record harus mencantumkan equipment tag?
3. Siapa yang mengendalikan switching/energization?
4. Apakah visual inspection membuktikan electrical test lulus?
5. Apa yang dilakukan bila prerequisite wajib belum tersedia?

**Jawaban:** (1) Cx2 verifikasi instalasi; Cx3 readiness/pre-functional/startup terkontrol. (2) Traceability. (3) Authorized switching personnel sesuai prosedur proyek. (4) Tidak. (5) Catat gap, eskalasi, dan hold aktivitas yang terdampak.

## 16. Glossary
- **Pre-commissioning:** Aktivitas pemeriksaan/persiapan sebelum pengujian fungsi/operasi lanjutan.
- **Energization:** Pemberian energi listrik ke equipment/sistem.
- **LOTO:** Lockout/Tagout.
- **Protection relay:** Perangkat proteksi yang mendeteksi kondisi abnormal dan menginisiasi aksi proteksi.
- **Auxiliary supply:** Catu daya untuk fungsi bantu/control.
- **Readiness dossier:** Kumpulan dokumen bukti kesiapan.
- **Hold point:** Tahap yang tidak boleh dilanjutkan sebelum persetujuan yang ditetapkan.
