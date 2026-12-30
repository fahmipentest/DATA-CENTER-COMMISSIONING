[03_CX4_PLUMBING_FUNCTIONAL_PERFORMANCE_TESTING.md](https://github.com/user-attachments/files/37013052/03_CX4_PLUMBING_FUNCTIONAL_PERFORMANCE_TESTING.md)
# Cx4 Plumbing — Functional Performance Testing (FPT)

## 1. Pendahuluan
Cx4 Plumbing memverifikasi fungsi sistem plumbing/water sesuai design intent dan acceptance criteria. Lingkup dapat mencakup water tank, pump package, distribution network, water treatment, drainage/sump, dan leak detection interface. Pembagian scope dengan Mechanical/Fire Protection mengikuti proyek.

Modul ini menjelaskan prinsip pengujian dan dokumentasi, bukan instruksi membuka valve, melakukan pressurization, dosing chemical, atau mengoperasikan pump.

## 2. Gambaran sistem
```mermaid
flowchart TD
 S[Water Source] --> T[Storage Tank]
 T --> P[Pump Package]
 P --> D[Distribution Network]
 D --> U[End Use]
 U --> DR[Drainage / Sump]
 D --> LD[Leak Detection]
```

## 3. Tujuan FPT Plumbing
- Membuktikan fungsi equipment dan subsystem sesuai design intent.
- Memverifikasi indikasi level, pressure, flow, status pump, alarm, dan interface yang termasuk scope.
- Memeriksa respons drainage, sump, water treatment, dan leak detection sesuai approved script.
- Membandingkan actual response dengan acceptance criteria.
- Merekam deficiency dan retest.

## 4. Dokumen dan prerequisite
| Dokumen | Kegunaan |
|---|---|
| Approved FPT procedure/test script | Skenario dan metode |
| P&ID/layout/isometric | System boundary/configuration |
| Sequence/control narrative | Expected behavior |
| Pump/tank datasheets dan OEM manuals | Operating requirements |
| Cx2/Cx3 records | Installation/readiness |
| Pressure/leak/flush records | Prerequisite |
| Water quality specification | Parameter mutu |
| Instrument calibration certificates | Validitas pengukuran |
| Alarm/interlock matrix | Alarm/control response |
| Permit/RA/LOTO/chemical handling plan | Safety |

## 5. Prinsip pelaksanaan
Test script harus menjelaskan objective, system boundary, initial condition, prerequisites, scenario, expected response, measurement/data, acceptance criteria, witness, stop criteria, dan retest process.

Catat actual data dan sumbernya: instrument tag, data logger, controller, local gauge, BMS, timestamp, test condition, serta abnormality. Jangan menggabungkan pembacaan dari sumber berbeda tanpa mencatat sumbernya.

## 6. Area FPT Plumbing

| Sistem | Contoh fungsi yang diverifikasi |
|---|---|
| Water tank | Level indication, level alarm, control interface |
| Pump package | Status, pressure/flow indication, duty/standby logic bila termasuk scope |
| Distribution | Pressure/flow behavior pada kondisi uji approved |
| Water treatment | Status, monitoring, alarm dan parameter sesuai spesifikasi |
| Drainage | Drain/sump response sesuai test plan |
| Sump pump | Level/status/alarm/control response |
| Leak detection | Sensor indication, alarm, location identification dan BMS interface |
| Valve/instrument | Feedback, indication, alarm dan response sesuai script |

### 6.1 Tank dan level control
FPT dapat memeriksa pembacaan level, alarm threshold, status, dan control response sesuai approved sequence. Jangan mengisi atau menguras tank untuk simulasi tanpa prosedur, pengawasan, dan kontrol overflow/discharge yang disetujui.

### 6.2 Pump package
Verifikasi dapat mencakup status, indikasi tekanan/aliran, alarm, duty/standby response bila termasuk scope, dan interface ke BMS. Semua perubahan mode/line-up dan pengoperasian dilakukan authorized personnel sesuai prosedur.

### 6.3 Water treatment
FPT dapat memeriksa status equipment, monitoring, alarm, dan parameter water quality yang ditentukan spesifikasi. Chemical dosing dan sampling dilakukan personel kompeten dengan chemical handling controls.

### 6.4 Drainage, sump, dan leak detection
Pengujian dapat menilai indikasi level, pump response, alarm, sensor detection, lokasi alarm, dan interface. Simulasi kebocoran atau penggunaan air hanya dilakukan melalui metode yang disetujui dan dikendalikan agar tidak merusak equipment/ruang IT.

## 7. Peran Commissioning Technician
Memastikan approved test script/prerequisite; memeriksa tag dan test boundary; mengamati test yang dilakukan personel berwenang; merekam actual response dan data source; mengangkat discrepancy; menjaga safety; dan mendukung retest.

## 8. Tools dan instrumen
Pressure gauge/transducer, flow meter, level reference/instrument, water quality meter, data logger, leak detection test accessory, dan BMS trend tools dapat digunakan sesuai prosedur. Pastikan alat sesuai range, calibration/verification valid, dan operator kompeten.

## 9. Acceptance criteria
Gunakan approved FPT procedure, project water quality specification, design criteria, OEM manuals, control sequence, ITP, dan contract documents. Jangan menetapkan sendiri pressure, flow, level, water quality, alarm threshold, response time, atau pump performance limit.

## 10. Common deficiencies
| Temuan | Dampak | Tindak lanjut |
|---|---|---|
| Level indication berbeda dari reference | Kontrol/monitoring diragukan | Verifikasi instrument |
| Pump status tidak tampil di BMS | Monitoring terganggu | Periksa interface |
| Duty/standby response tidak sesuai | Redundancy function belum terbukti | Investigasi/retest |
| Leak detection tidak mengidentifikasi zona | Respons lokasi tidak jelas | Periksa mapping/interface |
| Sump alarm tidak muncul | Risiko genangan tidak terdeteksi | Corrective action |
| Water quality record tidak lengkap | Compliance tidak terbukti | Lengkapi sampling/test |
| Actual value tidak direkam | Hasil tidak objektif | Lengkapi record |

## 11. Contoh FPT record
**Ilustrasi pembelajaran — bukan test procedure.**
| Field | Contoh isi |
|---|---|
| System/equipment | Sump Pump SP-01 |
| Test reference | Approved FPT ID/revision |
| Objective | Verifikasi status/alarm/response sesuai script |
| Initial condition | Catat kondisi aktual |
| Expected response | Kutip approved test script |
| Actual response | Catat status, level, alarm, timestamp |
| Data source | Local instrument/BMS/data logger |
| Result | Pass / Fail / Hold |
| Deficiency | Referensi punch item |
| Witness | Sesuai ITP |

## 12. Safety
Waspadai stored pressure, chemical, biological contamination, slippery floor, confined space, rotating pump parts, dan electrical interface. Jangan sengaja membanjiri area, menguras tank, membuka sistem bertekanan, atau masuk sump/tank tanpa prosedur. Patuhi permit, LOTO, chemical controls, discharge/environmental controls, dan PPE.

## 13. Studi kasus
Pada FPT leak detection, alarm muncul di panel lokal tetapi tidak tampil pada BMS. Catat sensor tag/zona, waktu, local indication, BMS point, dan test reference. Buat discrepancy dan eskalasi untuk pemeriksaan mapping/communication. Jangan melakukan bypass atau mengubah konfigurasi sendiri.

## 14. Knowledge assessment
1. Apa tujuan FPT pada pump package?
2. Mengapa sumber data perlu dicatat?
3. Apakah alarm lokal yang aktif membuktikan alarm BMS berfungsi?
4. Siapa yang boleh melakukan chemical dosing?
5. Bagaimana menangani hasil di luar acceptance criteria?

**Jawaban:** (1) Membuktikan fungsi sesuai design intent. (2) Traceability dan evaluasi. (3) Tidak, interface harus diverifikasi tersendiri. (4) Personel kompeten sesuai prosedur. (5) Catat fail/deficiency, eskalasi, corrective action, dan retest approved.

## 15. Glossary
FPT: Functional Performance Testing; duty/standby: pembagian unit operasi dan cadangan; level control: pengendalian berdasarkan level; sump: bak penampung; water quality: mutu air; leak detection: deteksi kebocoran; data source: sumber pembacaan; retest: pengujian ulang.
