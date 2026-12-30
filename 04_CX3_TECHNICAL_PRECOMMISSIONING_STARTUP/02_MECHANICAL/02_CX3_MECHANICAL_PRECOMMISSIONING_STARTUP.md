[02_CX3_MECHANICAL_PRECOMMISSIONING_STARTUP.md](https://github.com/user-attachments/files/37012825/02_CX3_MECHANICAL_PRECOMMISSIONING_STARTUP.md)
# Cx3 Mechanical — Pre-Commissioning & Startup

## 1. Pendahuluan
Cx3 Mechanical memastikan sistem mekanikal telah siap untuk pre-functional checks dan startup awal yang terkontrol. Fokusnya mencakup mechanical completion, kebersihan, lubrication, alignment evidence, piping readiness, utility, safety devices, control interface, dan OEM prerequisites.

Dalam repository ini Cx3 berarti Pre-Commissioning & Startup. Materi ini bukan instruksi rinci untuk mengoperasikan chiller, pump, fan, atau equipment lain.

## 2. Gambaran sistem
```mermaid
flowchart LR
 IT[Data Hall Heat] --> CRAH[CRAH / CRAC]
 CRAH --> CHW[Chilled Water]
 CHW --> P[Pump]
 P --> CH[Chiller]
 CH --> HR[Heat Rejection]
```
Equipment dapat mencakup chiller, CRAH/CRAC, pump, cooling tower, heat exchanger, AHU, fan, valve, piping, ducting, dan mechanical control interface.

## 3. Tujuan Cx3 Mechanical
- Memastikan mechanical completion dan Cx2 records tersedia.
- Memeriksa readiness dokumen dan deficiency.
- Meninjau kebersihan, flushing/cleaning records, lubrication, alignment, dan installation test evidence.
- Memastikan utility, safety protection, dan control interfaces siap.
- Mendukung startup oleh personel berwenang sesuai OEM dan prosedur.
- Mencatat kondisi awal, abnormality, dan hasil observasi.

## 4. Dokumen dan prerequisite
| Dokumen/record | Kegunaan |
|---|---|
| Approved P&ID/layout/isometric | Batas sistem dan konfigurasi |
| Cx2 installation checklist | Status instalasi |
| Approved pre-commissioning/startup procedure | Metode kerja resmi |
| OEM startup checklist/manual | Prasyarat equipment |
| Pressure/leak test records | Bukti integritas piping |
| Flushing/cleaning records | Bukti kebersihan sistem |
| Alignment/lubrication records | Bukti readiness rotating equipment |
| Water treatment/quality records | Persyaratan kualitas fluida |
| Instrument/calibration records | Bukti instrument readiness |
| Permit/RA/JSA/LOTO | Kontrol keselamatan |
| Deficiency/punch list | Status temuan |
| Calibration records | Validitas instrumen ukur |

## 5. Konsep pre-commissioning Mechanical

### 5.1 Readiness review
Pastikan system boundary jelas, drawing revisi berlaku, Cx2 record tersedia, deficiency penghalang ditutup atau dikendalikan resmi, procedure disetujui, personel kompeten tersedia, permit dan risk assessment siap, serta OEM prerequisites telah diperiksa.

### 5.2 Mechanical completion dan cleanliness
Review bukti:
- equipment terpasang dan akses tersedia;
- temporary protection/foreign material telah ditangani sesuai prosedur;
- piping/ducting completion status jelas;
- strainers, filters, screens, dan component cleanliness diperiksa sesuai metode;
- flushing/cleaning record tersedia bila diwajibkan;
- valve position/line-up status diverifikasi oleh personel berwenang sesuai approved procedure.

Jangan membuka sistem, melepas strainer, atau mengubah valve position tanpa izin dan prosedur.

### 5.3 Rotating equipment readiness
Review dokumen dan bukti:
- lubrication type/quantity sesuai OEM record;
- alignment report dan coupling status;
- guard dan protective cover terpasang;
- foundation, anchor, vibration isolator, dan piping strain checks bila dipersyaratkan;
- motor electrical readiness dan control interface;
- bearing/seal condition dan accessory installation;
- instrument dan protection devices tersedia.

Jangan menyimpulkan alignment, lubrication, atau mechanical condition lulus hanya dari inspeksi visual.

### 5.4 Equipment-specific readiness
| Equipment | Readiness yang ditinjau |
|---|---|
| Chiller | Piping cleanliness/pressure records, water quality, flow prerequisite, electrical/control readiness, refrigerant/OEM checks, ventilation, alarms/protection |
| CRAH/CRAC | Filter/coil cleanliness, condensate drain readiness, fan/guard condition, water/refrigerant interface, controls/sensors |
| Pump | Alignment/lubrication records, coupling guard, suction/discharge readiness, strainer/cleanliness evidence, motor/control readiness |
| Cooling tower | Basin cleanliness, water treatment, fan/guard, access, piping and make-up/drain interfaces |
| Heat exchanger | Cleanliness, piping integrity, vent/drain arrangements, instrument readiness |
| AHU/fan | Filter/coil cleanliness, belt/coupling/guard evidence, damper and control readiness, drain |
| Valve/damper | Tag, actuator/interface, position indication and documentation readiness |

Tabel ini bukan urutan startup atau instruksi pengoperasian.

### 5.5 Utility dan interface
Pastikan dokumen menunjukkan ketersediaan utility yang diperlukan: electrical supply, water, drainage, ventilation, fuel/refrigerant where applicable, controls, communications, dan emergency provisions. Konfirmasi interface dengan Electrical, Plumbing, Controls, dan Fire Protection sesuai scope proyek.

## 6. Startup dan observasi
Startup dilakukan oleh personel berwenang sesuai approved procedure/OEM. Peran Commissioning Technician dapat mencakup:
- memastikan readiness checklist dan witness point;
- mengamati dari lokasi aman;
- merekam equipment status, alarm, leakage, unusual noise/vibration, temperature/pressure indications yang disampaikan melalui instrumen/sistem approved;
- segera melaporkan abnormality;
- memastikan hasil dicatat dan ditinjau.

Modul ini tidak memberikan urutan membuka valve, menjalankan pump, mengisi refrigerant, atau memulai chiller/fan. Gunakan prosedur spesifik proyek/OEM.

## 7. Peran Commissioning Technician
Review prerequisite dan record; memverifikasi tag/system boundary; mengonfirmasi deficiency status; menyiapkan checklist; koordinasi vendor/witness; mencatat observasi; mengeskalasi abnormality; dan tidak melakukan pengoperasian di luar kewenangan.

## 8. Tools
Approved documents, checklist, camera, flashlight, label reference, dan PPE. Alignment tools, vibration analyzer, pressure/temperature instruments, flow meters, dan gas/refrigerant instruments digunakan personel kompeten sesuai prosedur dan calibration requirements.

## 9. Acceptance criteria
Gunakan OEM startup checklist, approved method statement, project specifications, approved test procedures, ITP, dan design documents. Jangan mengarang nilai vibration, pressure, flow, temperature, alignment, water quality, atau lubrication quantity.

## 10. Common deficiencies
| Temuan | Dampak | Tindak lanjut |
|---|---|---|
| Flushing record belum tersedia | Cleanliness belum terbukti | Hold aktivitas terkait |
| Alignment report belum approved | Rotating equipment readiness belum terbukti | Review dan lengkapi |
| Lubricant tidak terverifikasi | Risiko kerusakan | Konfirmasi OEM requirement |
| Guard belum terpasang | Bahaya rotating parts | Jangan startup sampai aman |
| Drain belum siap | Risiko overflow/leakage | Koreksi interface |
| Instrument calibration expired | Data tidak dapat diandalkan | Kalibrasi/verifikasi |
| Valve/line-up tidak terkonfirmasi | Risiko operasi salah | Verifikasi resmi sesuai procedure |
| OEM checklist belum lengkap | Prerequisite belum terpenuhi | Lengkapi dengan vendor |

## 11. Contoh checklist Cx3 Mechanical
**Ilustrasi pembelajaran — bukan checklist resmi proyek.**
| No. | Readiness item | Evidence/reference | Status | Remarks |
|---:|---|---|---|---|
| 1 | Cx2 installation record tersedia | Cx2 dossier | Open/Ready/Hold | |
| 2 | Deficiency penghalang ditutup | Punch list | | |
| 3 | Approved startup procedure tersedia | Document register | | |
| 4 | Pressure/leak test record ditinjau | Test dossier | | |
| 5 | Flushing/cleaning evidence tersedia | Cleaning record | | |
| 6 | Alignment/lubrication records ditinjau | OEM/test record | | |
| 7 | Guard dan safety provisions siap | OEM checklist | | |
| 8 | Utility/interface readiness dikonfirmasi | Interface checklist | | |
| 9 | Permit/RA dan authorized team siap | Safety record | | |
| 10 | Observations/abnormalities dicatat | Cx log | | |

## 12. Safety
Waspadai rotating parts, stored pressure, refrigerant, hot surfaces, chemical treatment, water leakage, noise, lifting, dan confined space. Jangan melepas guard, membuka piping, atau mengoperasikan equipment tanpa izin. Pastikan isolation/LOTO dan permit sesuai pekerjaan. Jaga jarak aman selama startup dan ikuti emergency stop/escalation arrangements yang ditetapkan proyek.

## 13. Studi kasus
Pump dijadwalkan startup, tetapi alignment report belum disetujui dan salah satu coupling guard belum terpasang. Commissioning Technician memeriksa OEM/ITP prerequisites, mencatat gap, mengeskalasi, dan tidak menyatakan readiness. Startup ditunda sampai deficiency dan bukti readiness diselesaikan oleh pihak berwenang.

## 14. Knowledge assessment
1. Mengapa flushing record penting?
2. Apakah inspeksi visual membuktikan pump alignment?
3. Siapa yang melakukan startup?
4. Apa tindakan jika guard belum terpasang?
5. Mengapa utility/interface harus diperiksa?

**Jawaban:** (1) Membuktikan aktivitas cleaning sesuai prosedur. (2) Tidak, perlu metode/record yang sesuai. (3) Personel kompeten dan berwenang. (4) Catat deficiency dan hold startup terkait. (5) Equipment bergantung pada utility/interface untuk operasi aman.

## 15. Glossary
- **Mechanical completion:** Status penyelesaian instalasi mekanikal sesuai scope.
- **Flushing:** Pembersihan sistem dengan media/aliran sesuai prosedur.
- **Alignment:** Keselarasan komponen rotating equipment.
- **Lubrication:** Pemberian pelumas sesuai OEM.
- **Strainer:** Penyaring partikel.
- **Foreign material:** Material asing yang tidak seharusnya berada dalam sistem.
- **Stored pressure:** Energi tekanan yang tersimpan.
- **Readiness checklist:** Checklist pembuktian kesiapan.
