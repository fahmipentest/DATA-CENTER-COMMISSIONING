# Cx4 Controls & Instrumentation — Functional Performance Testing (FPT)

## 1. Pendahuluan
Cx4 Controls & Instrumentation membuktikan bahwa sensor, actuator, controller, sequence, alarm, interlock, trend, dan interface bekerja sesuai control narrative serta acceptance criteria yang disetujui. Modul ini fokus pada prinsip verifikasi dan evidence, bukan instruksi melakukan forcing, bypass, override, atau perubahan logic.

## 2. Arsitektur konseptual
```mermaid
flowchart TD
 S[Field Sensor] --> C[DDC / PLC]
 C --> A[Actuator / Equipment]
 C --> N[Control Network]
 N --> B[BMS / EPMS]
 B --> O[Operator Workstation]
```

## 3. Tujuan FPT
- Memverifikasi input, output, status, dan point mapping.
- Memastikan sequence of operation sesuai design intent.
- Memeriksa alarm, interlock, fail-safe behavior, trend, dan communication interface.
- Merekam actual response dan membandingkan dengan expected response.
- Mengendalikan discrepancy, configuration change, dan retest.

## 4. Dokumen dan prerequisite
| Dokumen | Kegunaan |
|---|---|
| Approved FPT procedure/test script | Skenario dan metode |
| Control narrative/sequence | Expected behavior |
| Cause-and-effect / alarm matrix | Respons alarm/interlock |
| I/O list / point list | Point reference |
| Loop diagrams | Loop configuration |
| Network architecture/interface schedule | Communication boundary |
| Cx2/Cx3 records | Installation/readiness |
| Calibration certificates | Validitas instrument |
| Approved software/configuration baseline | Version control |
| OEM manuals | Device requirements |
| Permit/RA/access approval | Safety/security controls |

## 5. Prinsip pelaksanaan FPT
Test script harus menyebut objective, system boundary, initial condition, prerequisite, scenario, expected response, actual data to record, acceptance criteria, witness, stop criteria, dan retest requirements.

Catat tag, point name, timestamp, initial value/status, expected response, actual response, alarm/event, trend, data source, software/configuration reference, dan witness. Perubahan konfigurasi harus melalui change control dan approval.

## 6. Area FPT Controls & Instrumentation

### 6.1 Sensor dan analog input
FPT dapat memverifikasi nilai yang terbaca, scaling, engineering unit, status quality, dan kesesuaian tampilan terhadap reference instrument sesuai prosedur. Akurasi dinilai berdasarkan calibration/test criteria, bukan hanya karena angka terlihat masuk akal.

### 6.2 Digital input dan status
Verifikasi status contact, equipment run/fault, breaker status, valve/damper status, dan alarm input sesuai point list. Jangan membuat jumper atau memanipulasi contact tanpa metode test approved.

### 6.3 Actuator dan analog/digital output
Verifikasi command, feedback, position/status, dan response sesuai test script. Stroke test, manual override, atau perubahan output harus dilakukan oleh personel berwenang dengan pengendalian risiko.

### 6.4 Sequence of operation
FPT dapat membuktikan sequence seperti staging, lead/lag, enable/disable, temperature control, pressure control, dan mode operation jika tercantum dalam approved sequence. Jangan mengasumsikan urutan atau setpoint universal.

### 6.5 Alarm, interlock, dan fail-safe
Verifikasi alarm priority, text, timestamp, routing, acknowledgement, interlock response, dan fail-safe behavior sesuai approved matrix/cause-and-effect. Simulasi fault atau bypass hanya boleh dilakukan jika ada prosedur khusus yang disetujui, risk assessment, dan otorisasi.

### 6.6 Trend, graphics, dan communication
Periksa data point, engineering unit, timestamp, trend interval, graphic representation, communication status, dan alarm/event history sesuai requirements. Pastikan hasil diuji terhadap source/reference yang ditetapkan.

## 7. Peran Commissioning Technician
- Review test script, sequence, point list, dan acceptance criteria.
- Pastikan instrument, software baseline, access approval, dan witness siap.
- Mengamati aktivitas yang dilakukan personel berwenang.
- Merekam actual response, timestamp, point/tag, dan data source.
- Tidak melakukan forcing, bypass, override, logic edit, atau network change tanpa otorisasi.
- Mencatat deficiency dan mendukung retest setelah approval.

## 8. Tools
Calibrator, loop tester, multimeter, data logger, network tester/analyzer, engineering workstation yang disetujui, dan BMS/EPMS trend tools dapat digunakan sesuai prosedur. Pastikan calibration/verification status valid dan perangkat telah mendapat persetujuan OT/IT.

## 9. Acceptance criteria
Gunakan approved control narrative, I/O list, alarm/interlock matrix, FPT procedure, OEM documentation, project specification, dan ITP. Jangan menetapkan sendiri setpoint, tolerance, alarm delay, response time, trend interval, atau fail-safe state.

## 10. Common deficiencies
| Temuan | Dampak | Tindak lanjut |
|---|---|---|
| Point mapping salah | Monitoring/control salah | Koreksi melalui change control |
| Engineering unit salah | Pembacaan menyesatkan | Verifikasi scaling |
| Alarm text/priority salah | Operator salah memahami kondisi | Review alarm matrix |
| Timestamp tidak sinkron | Event sequence sulit dianalisis | Review time synchronization |
| Trend tidak merekam | Evidence historis tidak tersedia | Periksa trend setup |
| Command/feedback tidak cocok | Actuator response belum terbukti | Investigasi device/wiring/config |
| Communication intermittent | Data tidak andal | Investigasi network/interface |
| Fail-safe response tidak sesuai | Risiko sistem | Hold dan eskalasi |

## 11. Contoh FPT record
**Ilustrasi pembelajaran — bukan test procedure.**
| Field | Contoh isi |
|---|---|
| System | BMS — Mechanical Plant |
| Point/tag | Sesuai approved point list |
| Test reference | Approved FPT ID/revision |
| Objective | Verifikasi point/alarm/sequence |
| Initial condition | Catat kondisi awal |
| Expected response | Kutip sequence/matrix |
| Actual response | Nilai, status, alarm, timestamp |
| Data source | Field device/controller/BMS |
| Result | Pass / Fail / Hold |
| Configuration reference | Approved baseline/revision |
| Deficiency | Punch item bila ada |

## 12. Safety dan cybersecurity
Patuhi electrical safety, LOTO, permit, RA/JSA, OT access control, dan change management. Jangan menghubungkan perangkat tidak disetujui, membagikan credential, mengubah IP/logic, melakukan bypass/forcing/override, atau memicu kondisi fault tanpa prosedur dan otorisasi. Simulasi dapat berdampak pada equipment nyata dan layanan kritis.

## 13. Studi kasus
Pada FPT, command valve di BMS berubah sesuai skenario, tetapi feedback position tidak berubah. Commissioning Technician mencatat point/tag, command, feedback, timestamp, kondisi awal, dan test reference. Temuan dieskalasi untuk investigasi actuator, wiring, feedback signal, atau configuration. Tidak dilakukan override atau forcing sendiri.

## 14. Knowledge assessment
1. Apa perbedaan expected response dan actual response?
2. Mengapa point mapping perlu diverifikasi?
3. Apakah alarm di controller otomatis membuktikan alarm tampil di BMS?
4. Mengapa forcing/bypass berisiko?
5. Apa yang harus dilakukan bila fail-safe response tidak sesuai?

**Jawaban:** (1) Respons yang ditentukan vs yang benar-benar terjadi. (2) Untuk memastikan point yang tepat dipantau/dikendalikan. (3) Tidak, interface harus diuji. (4) Dapat mengubah perilaku sistem dan memengaruhi equipment nyata. (5) Catat deficiency, hentikan/hold sesuai prosedur, eskalasi, corrective action dan retest approved.

## 15. Glossary
- **FPT:** Functional Performance Testing.
- **Point mapping:** Pemetaan point field/controller ke platform monitoring.
- **Scaling:** Konversi raw signal menjadi engineering value.
- **Sequence of operation:** Urutan perilaku sistem yang dirancang.
- **Interlock:** Logika pengunci/ketergantungan antar kondisi.
- **Fail-safe:** Kondisi aman yang dirancang saat terjadi kegagalan.
- **Trend:** Rekaman nilai/status terhadap waktu.
- **Acknowledgement:** Tindakan operator mengakui alarm.
- **Configuration baseline:** Versi konfigurasi approved sebagai referensi.
- **Change control:** Pengendalian perubahan yang terdokumentasi.
