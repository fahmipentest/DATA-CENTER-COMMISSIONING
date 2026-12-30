[01_CX4_ELECTRICAL_FUNCTIONAL_PERFORMANCE_TESTING.md](https://github.com/user-attachments/files/37013012/01_CX4_ELECTRICAL_FUNCTIONAL_PERFORMANCE_TESTING.md)
# Cx4 Electrical — Functional Performance Testing (FPT)

## 1. Pendahuluan
Cx4 Electrical memverifikasi apakah peralatan dan sistem distribusi listrik menjalankan fungsi sesuai design intent, approved sequence, protection philosophy, dan acceptance criteria proyek. Berbeda dari Cx2 yang memeriksa instalasi dan Cx3 yang memeriksa readiness/pre-commissioning, Cx4 menilai **respons fungsional** equipment pada kondisi uji yang telah direncanakan.

Cx4 dalam repository ini adalah konvensi pembelajaran. Cakupan aktual harus mengikuti Commissioning Plan dan ITP.

## 2. Sistem dan batas pengujian
```mermaid
flowchart LR
 U[Utility] --> T[Transformer] --> MV[MV Switchgear] --> LV[LV Switchgear]
 G[Generator] --> ATS[ATS / Paralleling] --> LV
 LV --> UPS[UPS] --> PDU[PDU / RPP] --> IT[Critical Loads]
 LV --> M[Mechanical Loads]
```
FPT dapat mencakup UPS, battery system, generator, ATS/STS, switchgear, PDU/RPP, MCC, metering, protection indication, alarm dan monitoring. Pengujian equipment individual/subsystem tidak otomatis membuktikan respons terintegrasi seluruh data center; itu menjadi cakupan Cx5.

## 3. Tujuan FPT Electrical
- Memastikan fungsi equipment sesuai design intent dan approved sequence.
- Membuktikan respons pada kondisi uji yang telah disetujui.
- Memverifikasi indikasi, alarm, status, metering, dan control interfaces yang termasuk scope.
- Membandingkan hasil aktual dengan acceptance criteria.
- Menghasilkan test record yang dapat ditelusuri dan direview.
- Mengidentifikasi deficiency dan mengendalikan retest.

## 4. Dokumen dan prerequisite
| Dokumen | Kegunaan |
|---|---|
| Approved FPT procedure / test script | Skenario dan metode uji resmi |
| Commissioning Plan & ITP | Scope, witness/hold points |
| SLD dan control schematics | Konfigurasi sistem |
| Sequence of operation | Perilaku yang diharapkan |
| Protection philosophy/settings approval | Dasar fungsi proteksi |
| OEM manuals | Operating limits dan test requirements |
| Cx2/Cx3 records | Bukti installation/readiness |
| Calibration certificates | Validitas alat ukur |
| Load bank / test equipment plan bila berlaku | Perencanaan alat uji |
| Risk assessment, permit, LOTO plan | Safety controls |
| Approved acceptance criteria | Dasar evaluasi hasil |
| Deficiency/punch list | Status item terbuka |

Sebelum FPT, pastikan test boundary, initial condition, utility/load availability, test instruments, witness, communication, emergency arrangements, dan stop criteria ditetapkan oleh prosedur.

## 5. Prinsip pelaksanaan FPT

### 5.1 Test script
Test script yang disetujui umumnya menjelaskan:
- tujuan dan equipment/system tag;
- batas sistem dan kondisi awal;
- prerequisite dan safety controls;
- skenario/condition yang akan diuji;
- expected response;
- parameter yang direkam;
- acceptance criteria;
- peran pelaksana dan witness;
- stop/abort criteria;
- record format dan retest requirements.

### 5.2 Observasi dan pencatatan
Catat actual response, waktu pengamatan bila disyaratkan, instrument/source data, alarm/status, kondisi awal, kondisi lingkungan/load, serta setiap penyimpangan. Jangan hanya menulis “normal” tanpa evidence.

### 5.3 Contoh kategori functional verification
| Fungsi | Hal yang dapat diverifikasi sesuai prosedur |
|---|---|
| UPS | Mode/status, output quality, alarm, monitoring, battery-related indications |
| Generator | Status readiness, operating indications, alarms, output parameters sesuai approved test |
| ATS/STS | Indication, control logic response, transfer-related behavior sesuai test script |
| Switchgear | Status indication, control/interlock behavior, relay/alarm interfaces |
| PDU/RPP | Metering, monitoring, breaker status/alarm interfaces |
| MCC | Motor status, control indication, protection/alarm interface |
| EPMS | Data acquisition, alarm/event, trends, equipment status |

Tabel ini bukan urutan pengoperasian atau instruksi untuk memicu transfer/trip. Skenario dan batas uji ditentukan oleh approved procedure.

## 6. Contoh area pengujian equipment

### 6.1 UPS
FPT dapat memeriksa indikasi mode operasi, output parameters, alarm, monitoring, battery status/indication, dan respons yang direncanakan dalam test script. Pengujian autonomy, load, bypass, atau perubahan sumber memiliki risiko dan hanya boleh dilakukan sesuai prosedur approved, OEM, serta pengawasan yang ditetapkan.

### 6.2 Generator
FPT dapat mengevaluasi status operasi, parameter keluaran, alarm, monitoring, dan performa pada kondisi uji yang disetujui. Load bank testing, start/stop, dan perubahan kondisi suplai harus dikendalikan oleh authorized personnel; modul ini tidak memberikan urutan atau instruksi pelaksanaannya.

### 6.3 ATS/STS dan switchgear
FPT dapat memeriksa status indication, control response, interlock behavior, alarm, dan interface monitoring sesuai skenario approved. Jangan melakukan transfer, trip, bypass, atau switching sebagai percobaan mandiri.

### 6.4 Metering dan EPMS
Verifikasi dapat mencakup kesesuaian data yang ditampilkan dengan sumber ukur yang ditetapkan, status komunikasi, timestamp, alarm, event, dan trend. Ketelitian dan toleransi harus berasal dari spesifikasi proyek dan perangkat.

## 7. Peran Commissioning Technician
- Memastikan test script dan revisinya disetujui.
- Memeriksa readiness dan safety briefing.
- Memastikan tag, test boundary, alat ukur, dan witness jelas.
- Mengamati aktivitas yang dilakukan authorized personnel.
- Mencatat actual response dan evidence.
- Menghentikan keterlibatan dan melapor bila kondisi tidak aman/di luar prosedur.
- Membuat deficiency dan mendukung retest setelah corrective action disetujui.

## 8. Tools dan instrumen
Power quality analyzer, multimeter, clamp meter, relay test set, data logger, load bank, dan software monitoring dapat digunakan sesuai kebutuhan proyek. Hanya personel kompeten yang boleh mengoperasikan alat tersebut sesuai prosedur. Pastikan alat sesuai range, memiliki calibration/verification status, dan pemasangannya aman.

## 9. Acceptance criteria
Acuan penerimaan berasal dari approved FPT procedure, project specification, OEM documentation, design intent, approved protection settings, dan ITP. Jangan menetapkan sendiri voltage/frequency tolerance, transfer time, battery autonomy, load percentage, THD, temperature, atau alarm response limit.

## 10. Common deficiencies
| Temuan | Dampak | Tindak lanjut |
|---|---|---|
| Expected response tidak jelas | Hasil tidak dapat dinilai | Klarifikasi test script |
| Data logger tidak valid | Evidence diragukan | Verifikasi alat dan ulangi sesuai prosedur |
| Alarm tidak muncul sesuai matrix | Monitoring/protection visibility terganggu | Investigasi dan retest |
| Indikasi status tidak konsisten | Operator dapat salah memahami status | Periksa interface/configuration |
| Actual value tidak dicatat | Tidak ada bukti objektif | Lengkapi record dari data sah |
| Test boundary berubah tanpa approval | Hasil tidak valid | Stop dan review perubahan |
| Protection setting tidak terkontrol | Risiko operasi | Hold dan eskalasi |

## 11. Contoh FPT record
**Ilustrasi pembelajaran — bukan test procedure.**
| Field | Contoh isi |
|---|---|
| Equipment | UPS-01 |
| Test reference | Approved FPT procedure ID/revision |
| Test objective | Verifikasi fungsi dan indikasi yang ditentukan procedure |
| Initial condition | Diisi dari kondisi aktual yang diverifikasi |
| Expected response | Mengutip kriteria dari approved test script |
| Actual response | Catatan aktual dan referensi data |
| Instrument | ID alat dan calibration status |
| Witness | Nama/role sesuai project record |
| Result | Pass / Fail / Hold |
| Remarks | Alarm, deviation, deficiency reference |

## 12. Safety
FPT Electrical dapat melibatkan energi berbahaya, arc flash, shock, stored energy, rotating generator, fuel, exhaust, dan perubahan sumber daya. Patuhi permit, LOTO, electrical safety rules, arc-flash controls, exclusion zones, emergency plan, dan authorized switching arrangements. Jangan melakukan live testing, switching, transfer, trip, bypass, atau energization berdasarkan modul ini.

## 13. Studi kasus
Pada FPT UPS, status yang tampil di monitoring tidak konsisten dengan status pada local HMI. Commissioning Technician tidak langsung menyimpulkan UPS gagal. Ia mencatat timestamp, tag, kondisi uji, tampilan kedua sumber, dan test reference; kemudian melaporkan discrepancy untuk investigasi oleh pihak berwenang. Setelah koreksi disetujui, retest dilakukan dengan test script yang sama atau revisi approved.

## 14. Knowledge assessment
1. Apa perbedaan tujuan Cx3 dan Cx4?
2. Mengapa test script harus approved?
3. Apakah status “Pass” tanpa actual data cukup?
4. Siapa yang boleh menjalankan switching/transfer test?
5. Apa yang dilakukan jika hasil tidak sesuai acceptance criteria?

**Jawaban:** (1) Cx3 memastikan readiness/startup; Cx4 membuktikan fungsi/performance. (2) Untuk memastikan skenario, risiko, dan kriteria terkendali. (3) Tidak, evidence aktual harus tersedia. (4) Personel kompeten dan berwenang sesuai prosedur. (5) Catat fail/deficiency, eskalasi, corrective action, dan retest approved.

## 15. Glossary
- **FPT:** Functional Performance Testing.
- **Expected response:** Respons yang ditentukan test script.
- **Actual response:** Respons aktual yang diamati/diukur.
- **Load bank:** Peralatan untuk memberikan beban uji terkontrol.
- **THD:** Total Harmonic Distortion.
- **EPMS:** Electrical Power Monitoring System.
- **Transfer:** Perubahan sumber suplai melalui sistem yang dirancang.
- **Retest:** Pengujian ulang setelah tindakan korektif.
