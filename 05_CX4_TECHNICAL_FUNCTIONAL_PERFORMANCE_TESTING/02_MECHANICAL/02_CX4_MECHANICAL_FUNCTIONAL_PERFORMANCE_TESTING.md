# Cx4 Mechanical — Functional Performance Testing (FPT)

## 1. Pendahuluan
Cx4 Mechanical memverifikasi apakah equipment dan subsystem mekanikal beroperasi sesuai design intent, sequence, operating envelope, dan acceptance criteria yang disetujui. Pengujian dapat mencakup cooling equipment, pumps, fans, valves, dampers, dan monitoring/control interface.

Cx4 dalam repository ini adalah konvensi pembelajaran. Modul ini bukan instruksi startup atau pengoperasian equipment.

## 2. Gambaran sistem
```mermaid
flowchart LR
 IT[IT Heat Load] --> CRAH[CRAH / CRAC]
 CRAH --> CHW[Chilled Water Loop]
 CHW --> P[Pump]
 P --> CH[Chiller]
 CH --> HR[Heat Rejection]
 BMS[BMS] -. monitoring/control .-> CRAH
 BMS -. monitoring/control .-> CH
```

## 3. Tujuan FPT Mechanical
- Membuktikan fungsi equipment sesuai sequence dan design intent.
- Mengamati parameter operasi yang ditetapkan prosedur.
- Memverifikasi respons kontrol, alarm, status, dan interface.
- Memastikan hasil aktual dibandingkan dengan acceptance criteria.
- Mengidentifikasi deficiency dan melakukan retest terkendali.

## 4. Dokumen dan prerequisite
| Dokumen | Kegunaan |
|---|---|
| Approved FPT procedure/test script | Metode dan skenario |
| P&ID, layout, control schematic | Batas sistem dan konfigurasi |
| Sequence of operation/control narrative | Expected behavior |
| Equipment datasheet/OEM manual | Operating envelope |
| Cx2/Cx3 records | Instalasi dan readiness |
| Pressure/leak/flush records | Prerequisite piping |
| Calibration certificates | Validitas alat ukur |
| Approved design criteria | Performance requirement |
| Alarm/interlock matrix | Proteksi dan alarm |
| Permit/RA/LOTO | Safety controls |

## 5. Prinsip FPT
Test script harus menjelaskan objective, system boundary, initial condition, prerequisites, scenario, expected response, data to record, acceptance criteria, witness, stop criteria, dan retest approach.

Selama uji, rekam kondisi awal, equipment status, parameter aktual, trend, alarm, response time bila disyaratkan, kondisi lingkungan/load, instrumen/sumber data, dan abnormality.

## 6. Equipment-specific FPT focus

| Equipment | Contoh fungsi yang diverifikasi sesuai procedure |
|---|---|
| Chiller | Operating status, capacity/performance parameters yang disyaratkan, alarm, safeties, control response |
| CRAH/CRAC | Fan status, temperature/humidity response, valve/control response, alarm, condensate indication |
| CHW/condenser pump | Status, flow/pressure indication, control response, alarm, vibration/noise observation bila disyaratkan |
| Cooling tower | Fan/pump status, temperature-related response, level/alarm interface |
| Heat exchanger | Temperature/flow-related performance sesuai design criteria |
| AHU/fan | Airflow-related indicators, fan status, damper response, filter/alarm indication |
| Valve/damper | Command/feedback, position response, fail-safe behavior sesuai approved test |
| BMS interface | Monitoring, trends, alarms, equipment status |

Tabel ini hanya menunjukkan area verifikasi. Jangan menjadikan contoh sebagai skenario uji mandiri atau mengubah operating condition tanpa prosedur approved.

### 6.1 Chiller
FPT dapat menilai kemampuan chiller merespons kondisi uji yang disetujui, status, parameter operasi, alarm/protection, dan komunikasi ke BMS. Kapasitas, efficiency, leaving/entering water temperature, flow, pressure, dan stability dinilai hanya berdasarkan kriteria proyek/OEM.

### 6.2 CRAH/CRAC
Verifikasi dapat mencakup status fan, temperature/humidity response, valve/expansion control indication, alarm filter/fan, condensate-related indication, dan BMS points sesuai test script. Hindari mengubah setpoint atau memaksa kondisi tanpa approval.

### 6.3 Pumps dan cooling tower
FPT dapat memeriksa status, indikasi flow/pressure, control response, alarm, dan parameter mekanikal yang disyaratkan. Getaran, suara, kebocoran, dan temperatur dapat dicatat bila prosedur menentukan metode dan batas evaluasinya.

### 6.4 Valve, damper, dan actuator
Verifikasi command/feedback, position indication, response, alarm, dan fail-safe behavior hanya melalui prosedur yang disetujui. Jangan melakukan manual override atau simulasi kegagalan secara mandiri.

## 7. Peran Commissioning Technician
Memeriksa approved script dan prerequisite; memastikan alat/witness tersedia; mengamati dan mencatat actual data; memverifikasi tag dan data source; mengangkat discrepancy; menjaga test boundary; dan mendukung retest setelah tindakan korektif disetujui.

## 8. Tools dan instrumen
Temperature/humidity logger, pressure gauge/transducer, flow meter, vibration analyzer, tachometer, power meter, dan BMS trend tools dapat digunakan sesuai test plan. Instrumen harus sesuai range dan memiliki calibration/verification status. Penggunaan dilakukan personel kompeten.

## 9. Acceptance criteria
Gunakan approved design criteria, FPT procedure, OEM operating envelope, project specifications, control sequence, dan ITP. Jangan mengarang flow, pressure, temperature, humidity, vibration, noise, capacity, efficiency, atau response-time limits.

## 10. Common deficiencies
| Temuan | Dampak | Tindak lanjut |
|---|---|---|
| Flow/temperature data tidak tersedia | Performance tidak dapat dibuktikan | Lengkapi pengukuran sah |
| Sensor reading tidak konsisten | Kontrol berpotensi salah | Verifikasi sensor/calibration |
| Valve command dan feedback berbeda | Kontrol tidak terbukti | Investigasi actuator/feedback |
| Alarm tidak sesuai matrix | Proteksi/monitoring terganggu | Corrective action/retest |
| Equipment hunting/unstable | Operasi tidak stabil | Investigasi oleh engineer/vendor |
| Trend tidak merekam data | Evidence kurang | Periksa point/trend configuration |
| Test condition tidak tercatat | Hasil tidak reproducible | Lengkapi test record |

## 11. Contoh FPT record
**Ilustrasi pembelajaran — bukan test procedure.**
| Field | Contoh isi |
|---|---|
| Equipment | CRAH-01 |
| Test reference | Approved FPT ID/revision |
| Objective | Verifikasi respons kontrol sesuai sequence |
| Initial condition | Catat kondisi aktual yang disetujui |
| Expected response | Kutip approved sequence/test script |
| Actual response | Catat parameter, status, alarm, trend |
| Instrument/data source | ID alat atau BMS point |
| Result | Pass / Fail / Hold |
| Deficiency | Nomor punch item jika ada |
| Witness/approval | Sesuai project workflow |

## 12. Safety
Waspadai rotating parts, pressure, refrigerant, hot/cold surfaces, chemical, water leakage, noise, dan electrical hazards. Jangan melepas guard, membuka sistem bertekanan, mengubah setpoint, atau menjalankan equipment tanpa otorisasi. Patuhi permit, LOTO, exclusion zone, RA/JSA, OEM procedure, dan emergency arrangements.

## 13. Studi kasus
Pada FPT CRAH, temperatur yang ditampilkan BMS berubah tetapi local controller menunjukkan nilai berbeda. Catat kedua sumber, timestamp, kondisi uji, sensor tag, dan instrument reference. Eskalasi untuk verifikasi sensor, scaling, point mapping, atau komunikasi oleh pihak kompeten. Jangan mengubah setpoint atau kalibrasi sendiri.

## 14. Knowledge assessment
1. Apa yang dibuktikan oleh FPT Mechanical?
2. Mengapa initial condition harus dicatat?
3. Apakah visual fan rotation cukup untuk menyatakan airflow memenuhi desain?
4. Apa yang dilakukan bila command/feedback actuator berbeda?
5. Dari mana acceptance criteria diambil?

**Jawaban:** (1) Fungsi/performance sesuai design intent. (2) Agar hasil dapat dievaluasi dan ditelusuri. (3) Tidak, perlu metode pengukuran/kriteria yang disetujui. (4) Catat discrepancy dan eskalasi. (5) Approved procedure, design, OEM, specification, dan ITP.

## 15. Glossary
FPT: Functional Performance Testing; CRAH: Computer Room Air Handler; CRAC: Computer Room Air Conditioner; CHW: Chilled Water; operating envelope: batas operasi yang diizinkan; hunting: kondisi kontrol berosilasi/tidak stabil; feedback: informasi posisi/status aktual; trend: rekaman nilai terhadap waktu.
