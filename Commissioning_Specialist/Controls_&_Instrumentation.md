# ROADMAP BELAJAR & PRAKTIK
# CONTROLS & INSTRUMENTATION COMMISSIONING SPECIALIST
## Fokus: Data Center BMS + EPMS

> Panduan ini disusun untuk trainee Commissioning Data Center yang ingin membangun kompetensi Controls & Instrumentation dengan fokus BMS dan EPMS. Ini adalah roadmap belajar dan praktik, bukan prosedur kerja proyek, bukan instruksi switching/energization, bukan instruksi mengubah controller, dan bukan pengganti approved procedure, arahan supervisor/CxA, manual OEM, permit, atau risk assessment.

## Tujuan akhir

Roadmap ini membantu Anda membangun kemampuan untuk:
- Memahami arsitektur BMS dan EPMS di data center.
- Memahami sensor, transmitter, actuator, controller, I/O, panel, gateway, network, server, dan workstation.
- Membaca P&ID, control schematic, wiring/loop diagram, point list, I/O schedule, network topology, SLD, SOO, cause-and-effect, dan alarm matrix.
- Memahami bagaimana data bergerak dari field device ke BMS/EPMS.
- Mengikuti inspeksi, verifikasi, testing, dan dokumentasi Controls pada Cx1–Cx5.
- Membedakan command, status, feedback, alarm, event, dan trend.
- Mengumpulkan evidence yang dapat ditelusuri.
- Menulis deficiency berdasarkan fakta.
- Melakukan troubleshooting awal secara aman dan sesuai kewenangan.
- Memahami dasar OT networking dan OT cybersecurity.

## Cara menggunakan roadmap

Pelajari setiap topik melalui empat lapisan:

| Lapisan | Pertanyaan |
|---|---|
| Teori | Apa perangkat/sistem ini dan bagaimana prinsip kerjanya? |
| Dokumen | Di drawing atau dokumen mana perangkat/point ini dijelaskan? |
| Praktik | Apa yang dapat diamati atau diverifikasi dengan aman? |
| Evidence | Bukti apa yang menunjukkan hasil verifikasi? |

Gunakan urutan: **Understand → Identify → Read Documents → Observe → Verify → Record → Analyze → Report → Retest under Approval.**

---

# 1. Memahami spesialisasi dan batas peran

## 1.1 Apa itu Controls & Instrumentation Commissioning?

Bidang ini memverifikasi bahwa instrumentasi, controller, komunikasi, software platform, dan interface bekerja sesuai desain serta persyaratan proyek. Pekerjaan bukan hanya melihat layar BMS. Anda harus memahami hubungan antara perangkat fisik, sinyal, controller, logic, platform, dan sistem MEP.

## 1.2 BMS dan EPMS

**BMS (Building Management System)** umumnya digunakan untuk monitoring dan supervisory control fasilitas gedung, khususnya sistem mekanikal/HVAC. Cakupan aktual mengikuti desain proyek.

Contoh sistem/point:
- Chiller, CRAH/CRAC, AHU, cooling tower, pump.
- Temperature, humidity, pressure, differential pressure, flow, level.
- Valve, damper, fan status.
- Leak detection interface.
- Fire alarm status/interface sesuai cause-and-effect yang disetujui.

**EPMS (Electrical Power Monitoring System)** berfokus pada monitoring sistem tenaga listrik dan distribusi daya.

Contoh sistem/point:
- Power meter.
- UPS dan battery monitoring interface.
- Generator controller.
- ATS/STS status.
- MV/LV switchgear status.
- PDU/RPP.
- Breaker status, alarm, metering, event.

EPMS bukan pengganti sistem proteksi listrik. Monitoring, command/switching, dan protection adalah fungsi berbeda. Jangan menganggap semua EPMS memiliki fungsi kontrol.

## 1.3 Perbedaan BMS dan EPMS

| Aspek | BMS | EPMS |
|---|---|---|
| Fokus | Building/mechanical facilities | Electrical power monitoring |
| Data umum | Temperature, humidity, pressure, flow, equipment status | Voltage, current, kW, kVA, kVAR, PF, kWh, breaker status |
| Perangkat | DDC, PLC, sensor, actuator, HVAC controller | Meter, UPS, generator controller, switchgear interface |
| Protocol | BACnet, Modbus, proprietary | Modbus, OPC, SNMP, proprietary; tergantung perangkat |
| Fungsi | Monitoring/control sesuai desain | Monitoring dan reporting kondisi daya |

## 1.4 Arsitektur konseptual

```text
FIELD DEVICE
(sensor / switch / meter / actuator)
       |
       v
SIGNAL / COMMUNICATION
(4-20 mA, 0-10 V, DI/DO, Modbus, BACnet)
       |
       v
CONTROLLER / GATEWAY
(DDC / PLC / meter gateway)
       |
       v
BMS / EPMS SERVER + DATABASE
       |
       v
OPERATOR WORKSTATION
(graphics, alarm, event, trend, report)
       |
       v
COMMISSIONING EVIDENCE
(test record, logs, trend, approved screenshots)
```

Tidak semua sistem memakai seluruh lapisan tersebut. Arsitektur aktual harus mengacu pada dokumen proyek.

## 1.5 Batas kewenangan trainee

Aktivitas pembelajaran yang mungkin ditugaskan:
- Mengikuti briefing dan membaca scope pekerjaan.
- Membaca drawing dan approved test procedure.
- Mengamati inspeksi panel, sensor, actuator, dan perangkat.
- Mencocokkan tag number dengan dokumen.
- Mengamati point-to-point test atau loop check.
- Mencatat hasil pengamatan dan mengumpulkan evidence yang diizinkan.
- Membantu checklist, test record, dan deficiency log.

Jangan melakukan tanpa kompetensi, otorisasi, prosedur, dan pengawasan yang sesuai:
- Switching, energization, isolation, atau de-energization.
- Membuka panel atau menyentuh terminal bertegangan.
- Mengubah protection setting, PLC/DDC logic, firmware, IP, database, atau network configuration.
- Force, override, bypass, jumper, atau fault simulation.
- Memutus komunikasi jaringan produksi.
- Mengaktifkan fire alarm/suppression untuk simulasi.
- Mengubah setpoint yang dapat memengaruhi ruang IT.
- Melakukan calibration/injection test sendiri.

Jika tindakan dapat mengubah kondisi fisik, operasi, proteksi, komunikasi, atau availability fasilitas, jangan improvisasi. Minta arahan supervisor dan ikuti prosedur yang disetujui.

---

# 2. Fondasi electrical dan mechanical

Controls specialist tidak harus menjadi design engineer Electrical atau Mechanical, tetapi wajib memahami sistem yang dimonitor dan dikendalikan.

## 2.1 Electrical fundamentals untuk EPMS

Pelajari:
1. Voltage (V), current (A), resistance (Ω).
2. AC, DC, frequency (Hz), single-phase dan three-phase.
3. Active power (kW), reactive power (kVAR), apparent power (kVA).
4. Power factor dan energy (kWh).
5. CT (Current Transformer) dan PT/VT (Potential/Voltage Transformer).
6. Transformer, MV/LV switchgear, breaker, UPS, generator, ATS, STS, PDU, RPP.
7. Perbedaan breaker status, alarm, trip indication, dan protection function.

Praktik belajar:
- Baca SLD dan identifikasi perangkat yang dimonitor EPMS.
- Baca meter datasheet dan communication register list.
- Pelajari CT/PT ratio dan pengaruh scaling.
- Bandingkan data lokal dengan EPMS hanya melalui metode dan kriteria yang disetujui.
- Pahami bahwa perbedaan angka dapat dipengaruhi waktu update, phase, scaling, CT/PT ratio, accuracy, dan kondisi beban.

**Peringatan:** CT secondary dapat berbahaya jika ditangani tidak benar. Jangan membuka atau memutus rangkaian CT. Pemeriksaan wiring dilakukan personel kompeten sesuai prosedur.

## 2.2 Mechanical fundamentals untuk BMS

Pelajari:
- Basic HVAC cycle.
- Chiller dan chilled water system.
- CRAH/CRAC, AHU, cooling tower.
- Pump, fan, valve, damper.
- Temperature, humidity, pressure, differential pressure, flow.
- Supply/return air dan water.
- Duty/standby, lead/lag, redundancy, degraded mode.
- Basic heat transfer dan psychrometrics.

Praktik belajar:
- Identifikasi sensor yang digunakan oleh satu sistem HVAC.
- Temukan sensor pada drawing dan equipment.
- Pelajari fungsi valve/damper.
- Pahami command dan feedback.
- Baca SOO dan tentukan kondisi normal/alarm berdasarkan dokumen.

---

# 3. Instrumentation fundamentals

## 3.1 Istilah dasar

| Istilah | Makna |
|---|---|
| Sensor | Elemen yang merespons parameter fisik |
| Transmitter | Mengubah pengukuran menjadi sinyal standar/komunikasi |
| Transducer | Mengubah satu bentuk energi/sinyal menjadi bentuk lain |
| Switch | Memberikan status diskrit saat kondisi tertentu terpenuhi |
| Indicator | Menampilkan nilai/status |
| Controller | Memproses input dan menghasilkan output sesuai logic |

Istilah bisa dipakai berbeda antarvendor. Datasheet dan drawing adalah rujukan perangkat yang sebenarnya.

## 3.2 Instrumen umum

| Instrumen | Parameter | Contoh aplikasi |
|---|---|---|
| Temperature sensor/transmitter | Temperature | Supply/return air atau water |
| Humidity sensor | Relative humidity | Data hall/area tertentu |
| Pressure transmitter | Pressure | Pipa/duct |
| Differential pressure transmitter | Pressure difference | Filter/ruang/duct |
| Flow meter | Flow | Chilled water/utility |
| Level transmitter | Liquid level | Tank |
| Level switch | High/low state | Tank/sump |
| Leak detection sensor/cable | Presence of liquid | Area berisiko |
| Power meter | Electrical parameters | Panel/distribution |

## 3.3 Datasheet yang harus bisa dibaca

Cari informasi:
- Manufacturer/model dan tag number.
- Measurement range dan engineering unit.
- Accuracy.
- Output signal/protocol.
- Supply voltage.
- Terminal/wiring.
- Process connection dan installation requirements.
- Environmental/IP rating.
- Calibration requirements.
- Configuration requirements.
- Certificates jika diwajibkan proyek.

Jangan menyimpulkan perangkat cocok hanya dari bentuk atau nama. Cocokkan model dan spesifikasi dengan approved submittal.

## 3.4 Sinyal 4–20 mA dan scaling

Untuk transmitter linear dengan range 0–100 unit dan output 4–20 mA:
- 4 mA = 0 unit.
- 12 mA = 50 unit.
- 20 mA = 100 unit.

Rumus linear:

`Engineering Value = (Measured Signal - Signal Minimum) / (Signal Maximum - Signal Minimum) × Engineering Span + Engineering Minimum`

Contoh: measured signal 12 mA pada range 4–20 mA dan engineering range 0–100 menghasilkan 50 unit.

Ini hanya contoh linear. Perangkat dapat memiliki scaling, offset, atau karakteristik khusus. Gunakan datasheet dan konfigurasi yang disetujui.

## 3.5 Calibration dan verification

Pahami perbedaan:
- Calibration: membandingkan respons alat dengan standard/reference dan mendokumentasikan hasil.
- Adjustment: mengubah setting/karakteristik alat.
- Verification: memeriksa apakah hasil memenuhi kriteria.
- As-found: kondisi sebelum adjustment.
- As-left: kondisi setelah adjustment.

Saat membaca calibration certificate, periksa instrument ID/serial number, tanggal, due date, reference standard, hasil, uncertainty/tolerance jika dicantumkan, laboratorium/teknisi, dan traceability.

Sebagai trainee, mulai dengan membaca sertifikat dan mengamati proses. Melakukan kalibrasi memerlukan kompetensi, alat, dan prosedur yang sesuai.

## 3.6 Praktik

- Identifikasi instrumen dari tag dan datasheet.
- Cocokkan range, signal, dan tag.
- Catat serial number.
- Baca calibration certificate.
- Bandingkan nilai BMS dengan reference reading yang diperoleh melalui metode resmi.
- Catat perbedaan; jangan mengubah setting.

---

# 4. I/O, wiring, dan signal path

## 4.1 Jenis I/O

| I/O | Nama | Contoh |
|---|---|---|
| DI | Digital Input | Pump run status, breaker status |
| DO | Digital Output | Enable/start command sesuai desain |
| AI | Analog Input | Temperature, pressure, flow |
| AO | Analog Output | Modulating valve/damper command |

## 4.2 Signal path

```text
TRANSMITTER --4-20mA--> DDC AI --> Scaling --> BMS Point --> Graphic/Trend/Alarm
AUX CONTACT ----------> DDC DI ---------------------------> BMS Status
Controller AO --------> Actuator -------------------------> Valve/Damper
```

## 4.3 Konsep wiring yang harus dipahami

- Dry contact dan wet contact.
- Normally Open (NO) dan Normally Closed (NC).
- Source/sink concepts sesuai perangkat.
- 2-wire, 3-wire, 4-wire transmitter.
- Shielding dan grounding practice sesuai desain.
- Cable segregation.
- Terminal numbering dan polarity.
- Signal common/reference.
- Analog scaling dan signal fail behavior.

Jangan melakukan continuity, insulation, injection, atau pekerjaan terminal pada rangkaian aktif tanpa otorisasi dan prosedur.

## 4.4 I/O schedule

Biasanya berisi point tag, description, equipment, I/O type, signal, controller/panel, terminal/channel, engineering unit/range, normal state, alarm/action, dan remarks.

Latihan: pilih lima point dari I/O schedule yang boleh dipelajari. Jelaskan sumber sinyal, tipe I/O, unit, controller, tujuan point, dan tampilan BMS/EPMS.

---

# 5. PLC, DDC, control logic, dan SOO

## 5.1 PLC dan DDC

PLC banyak digunakan untuk kontrol mesin/proses dan otomasi industri. DDC umum digunakan dalam building automation untuk HVAC/fasilitas. Fungsi keduanya dapat tumpang tindih; arsitektur proyek yang menentukan perangkatnya.

Pelajari komponen controller:
- CPU/controller.
- Power supply.
- I/O modules.
- Communication ports.
- Firmware dan application program.
- Local/remote I/O.
- Network interface.
- Backup/restore.
- Redundancy jika digunakan.

## 5.2 Control logic

Pelajari:
- AND/OR/NOT.
- Boolean logic.
- Compare blocks.
- Timers/counters.
- Latches.
- Permissive dan interlock.
- Alarm logic.
- Lead/lag.
- Duty/standby.
- PID control.
- Setpoint, deadband, hysteresis.
- Manual/Auto.
- Fail-safe behavior sesuai desain.

Contoh konsep permissive:

```text
START PERMISSIVE =
Power Available
AND No Critical Fault
AND Required Flow Condition
AND Controller Ready
```

Ini hanya ilustrasi, bukan logic siap-program. Logic aktual harus mengikuti approved SOO, control narrative, dan vendor design.

## 5.3 Sequence of Operation

Saat membaca SOO, tandai:
1. Tujuan sistem.
2. Mode operasi.
3. Initial condition.
4. Start/stop criteria.
5. Permissive.
6. Interlock.
7. Lead/lag rotation.
8. Alarm.
9. Failure response.
10. Recovery.
11. Manual/Auto behavior.
12. Interface dengan sistem lain.

Latihan: pilih satu equipment (misalnya pump atau CRAH), lalu buat tabel kondisi, input/trigger, expected logic, output/response, dan evidence. Isi berdasarkan dokumen, bukan asumsi.

---

# 6. BMS fundamentals

## 6.1 Komponen

- Field sensors dan actuators.
- DDC/PLC/local controllers.
- I/O modules.
- Communication network, switch, gateway.
- BMS server dan database/historian.
- Engineering workstation.
- Operator workstation.
- Graphics, alarm/event, trend, reporting.

## 6.2 Fungsi

- Monitoring.
- Supervisory control sesuai desain.
- Alarm management.
- Event logging.
- Trend collection.
- Reporting.
- Scheduling.
- User/role management.
- Integration dengan sistem lain.

## 6.3 BMS graphic dan point verification

Periksa berdasarkan prosedur:
- Equipment tag dan point description.
- Live value dan engineering unit.
- Equipment status.
- Command dan feedback.
- Alarm indicator.
- Communication/quality status.
- Timestamp.
- Trend link dan navigation.

Jangan menganggap warna graphic memiliki arti universal; baca legend dan graphic standard proyek.

## 6.4 Alarm dan trend

Periksa alarm terhadap alarm matrix:
- Description dan point tag.
- Priority/severity.
- Location/zone.
- Routing ke workstation.
- Acknowledgement.
- Return-to-normal.
- Event timestamp.

Trend:
- Point yang direkam.
- Sampling/polling interval.
- Retention.
- Time range.
- Data gap.
- Timestamp.
- Export capability.

Jangan menonaktifkan alarm untuk menghilangkan alarm yang mengganggu tanpa proses resmi.

---

# 7. EPMS fundamentals

## 7.1 Parameter electrical

| Parameter | Unit umum | Hal yang dipelajari |
|---|---|---|
| Voltage | V | Phase-to-phase/phase-to-neutral sesuai sistem |
| Current | A | Per phase/neutral jika tersedia |
| Frequency | Hz | Frekuensi |
| Active Power | kW | Daya aktif |
| Reactive Power | kVAR | Daya reaktif |
| Apparent Power | kVA | Daya semu |
| Power Factor | - | Leading/lagging convention |
| Energy | kWh | Energi terakumulasi |
| Demand | kW/kVA | Demand interval |
| THD | % | Harmonic distortion jika tersedia |
| Breaker status | State | Status sesuai definisi point |

## 7.2 CT/PT dan metering

Pelajari:
- Fungsi CT/PT.
- Primary/secondary ratings dan ratio.
- Meter input configuration.
- Phase association dan polarity concept.
- Meter scaling dan unit conversion.
- Wiring diagram dan register mapping.

Jangan mengubah wiring atau konfigurasi meter tanpa otorisasi.

## 7.3 Modbus register mapping

Pelajari:
- Register address.
- Function code.
- Data type.
- Signed/unsigned.
- 16-bit/32-bit.
- Word/byte order.
- Scaling factor dan unit.
- Read-only/read-write property.
- Exception dan communication status.

Kesalahan yang mungkin terjadi: address salah, register salah, word order salah, scaling salah, unit salah, data type salah, device ID salah.

Jangan melakukan write ke perangkat produksi untuk latihan.

## 7.4 Membandingkan meter lokal dengan EPMS

Pastikan parameter, phase, unit, waktu pembacaan, scaling, CT/PT ratio, update interval, accuracy, dan kondisi beban sebanding. Perbedaan nilai tidak otomatis berarti EPMS salah.

---

# 8. Industrial communication dan networking

## 8.1 Networking fundamentals

Kuasai:
- OSI model dan TCP/IP.
- IPv4, subnet mask, gateway.
- DNS dan DHCP.
- VLAN.
- Routing dan switching.
- TCP vs UDP.
- Ports/services.
- Firewall rules.
- Network redundancy.
- NTP/PTP time synchronization sesuai desain.

## 8.2 Modbus RTU

Pelajari serial communication, RS-485, device address, baud rate, parity, stop bits, function codes, coil, discrete input, input register, holding register, CRC, termination dan biasing concept.

## 8.3 Modbus TCP

Pelajari Ethernet/IP, TCP connection, port sesuai implementasi, unit identifier, register mapping, timeout, polling, exception response, dan serial-to-Ethernet gateway.

## 8.4 BACnet

Pelajari BACnet/IP, BACnet MS/TP, device instance, object type/instance, object properties, Present Value, Status Flags, Reliability, Priority Array, COV, BBMD jika relevan, dan discovery/network configuration.

## 8.5 Protocol lain

| Protocol | Area |
|---|---|
| SNMP | Monitoring network/device status |
| OPC UA | Industrial data exchange |
| MQTT | Publish/subscribe bila digunakan |
| HTTP/HTTPS API | Application integration bila tersedia |
| Proprietary | Vendor-specific interface |

Pelajari protokol yang benar-benar digunakan di site terlebih dahulu.

## 8.6 Praktik aman

- Gunakan simulator atau isolated lab.
- Latih IP/subnetting di jaringan pribadi.
- Capture traffic hanya pada lab atau traffic yang secara eksplisit diizinkan.
- Jangan scanning, discovery aktif, fuzzing, write command, packet injection, atau memutus jaringan OT produksi tanpa persetujuan tertulis, scope, risk assessment, dan pengawasan.

---

# 9. Graphics, alarm, event, trend, historian, dan waktu

## 9.1 Perbedaan istilah

- **Command:** perintah yang dikirim.
- **Status:** keadaan yang dilaporkan perangkat/controller.
- **Feedback:** konfirmasi keadaan/hasil tindakan sesuai desain.
- **Alarm:** pemberitahuan kondisi yang memerlukan perhatian.
- **Event:** catatan kejadian/perubahan; tidak semua event adalah alarm.
- **Trend:** data point dari waktu ke waktu.
- **Historian:** penyimpanan data historis.

Command terkirim tidak membuktikan perangkat sudah melakukan tindakan. Status/feedback harus diperiksa sesuai desain.

## 9.2 Time synchronization

Untuk analisis kronologi lintas-sistem, catat timestamp, timezone, time source, clock offset jika diketahui, export time, dan sumber perangkat/platform. Jangan mengubah NTP/PTP configuration tanpa otorisasi.

---

# 10. Dokumen yang harus bisa dibaca

| Dokumen | Kegunaan |
|---|---|
| P&ID | Pipa, instrumen, valve, tag |
| Control schematic | Wiring/control circuit |
| Wiring diagram | Terminal dan kabel |
| I/O schedule | Daftar input/output |
| Instrument index | Daftar instrumen |
| Instrument datasheet | Detail perangkat/range/output |
| Loop diagram | Hubungan instrumen ke controller |
| Cable schedule | Informasi kabel |
| Panel layout | Susunan panel |
| Network topology | Arsitektur jaringan |
| IP schedule | Identitas/alamat jaringan |
| Protocol/interface register | Source/destination mapping |
| SOO | Sequence operasi |
| Control narrative | Filosofi kontrol |
| Cause-and-effect | Hubungan kondisi dan respons |
| Alarm matrix | Alarm, prioritas, routing/respons |
| Equipment schedule | Data peralatan |
| SLD | Distribusi daya |
| FAT report | Bukti factory test |
| SAT/FPT/IST procedure | Metode pengujian |
| As-built drawing | Kondisi akhir terpasang |

### Cara menelusuri satu point

1. Cari tag pada equipment schedule.
2. Cari perangkat pada P&ID/SLD/layout.
3. Cari instrumen pada instrument index.
4. Cari signal pada I/O schedule.
5. Cari koneksi pada wiring/loop diagram.
6. Cari mapping pada interface register.
7. Cari behavior pada SOO.
8. Cari alarm pada alarm matrix.
9. Cari bukti pada FAT/Cx2/Cx3/Cx4/Cx5 records.

Satu dokumen biasanya tidak menjelaskan keseluruhan perangkat.

---

# 11. Tools dan software

## 11.1 Instruments

| Tool | Fungsi umum | Hal yang harus dipelajari |
|---|---|---|
| Digital Multimeter | Pengukuran listrik dasar | Category/rating, safe use |
| Clamp Meter | Pengukuran arus | Measurement type dan limitations |
| Loop Calibrator | Source/measure loop signal | Mode dan penggunaan |
| Process Calibrator | Verifikasi parameter proses | Range, reference, procedure |
| Temperature Calibrator | Referensi temperatur | Sensor compatibility |
| Pressure Calibrator | Referensi tekanan | Range dan safe handling |
| HART Communicator | Device diagnostics/configuration | Compatibility dan authorization |
| Network Cable Tester | Pemeriksaan kabel | Test scope/limitations |
| RS-485 USB Adapter | Lab serial communication | Pinout, isolation, driver |
| Laptop | Software dan dokumentasi | Approved software/access |

## 11.2 Software

- Wireshark: analisis packet capture pada lab/traffic yang diizinkan.
- Modbus simulator/client: latihan register pada simulator.
- BACnet explorer/simulator: latihan device/object pada lab.
- PLC simulator: latihan control logic offline.
- Vendor engineering software: sesuai platform, lisensi, dan izin.
- Spreadsheet: point list, test record, comparison.
- Diagram tool: architecture dan signal path.
- Git/Markdown editor: dokumentasi pribadi.

## 11.3 Safety alat ukur

Periksa kondisi alat dan lead, rating/category, status kalibrasi jika diwajibkan, PPE, dan prosedur site. Jangan mengukur rangkaian bertegangan atau membuka terminal bila tidak kompeten/berwenang.

---

# 12. Controls Commissioning Cx1–Cx5

Pemetaan di bawah merupakan konvensi pembelajaran. Definisi dan pembagian resmi mengikuti Commissioning Plan, kontrak, ITP, approved procedures, OEM, dan arahan CxA proyek.

## 12.1 Cx1 — Factory Verification / FAT

Fokus:
- Controller hardware dan I/O modules.
- Panel assembly dan power supply.
- Firmware/software revision.
- Point database dan mapping.
- Graphics.
- Alarm configuration.
- Communication interface.
- Backup/configuration record.

Aktivitas trainee:
- Baca FAT procedure.
- Cocokkan daftar perangkat dengan approved submittal.
- Amati I/O test dan simulasi yang disetujui.
- Catat expected vs actual.
- Review deficiency dan retest evidence.

Evidence: FAT checklist, I/O test sheet, point test report, alarm test record, communication test record, configuration revision.

## 12.2 Cx2 — Installation Verification

Fokus:
- Panel location, label, access/clearance.
- Controller/module installation.
- Cable routing/segregation/identification.
- Terminal labels.
- Sensor tag/location/orientation.
- Actuator installation.
- Network cable/device labels.
- Earthing/bonding observation sesuai scope.

Aktivitas trainee:
- Cocokkan tag fisik dengan drawing.
- Cocokkan panel dengan schedule.
- Catat label/kabel tidak sesuai.
- Amati pemasangan sensor/actuator.
- Buat deficiency dengan lokasi dan drawing reference.

Evidence: installation checklist, drawing mark-up, permitted photos, cable/terminal inspection record, deficiency report.

Visual inspection bukan bukti calibration, loop integrity, atau functional performance.

## 12.3 Cx3 — Pre-Commissioning & Startup Readiness

Fokus:
- Calibration records.
- Loop check dan point-to-point records.
- Controller readiness.
- Communication readiness.
- Network/configuration records.
- Backup.
- Alarm setup.
- Sensor scaling dan I/O mapping.

Aktivitas trainee:
- Review kelengkapan dokumen.
- Cocokkan calibration certificate dengan tag.
- Amati loop check oleh personel berwenang.
- Catat point yang belum siap.
- Pastikan revisi drawing/software tercatat.

Evidence: calibration record, loop check, point-to-point test, communication readiness, backup record, checklist.

## 12.4 Cx4 — Functional Performance Testing

Fokus:
- Sensor reading/scaling.
- Alarm activation/return-to-normal sesuai metode uji.
- Command/status/feedback.
- Manual/Auto.
- Lead/lag dan duty/standby.
- PID response sesuai kriteria proyek.
- Interlock/permissive.
- Communication alarm.
- Trend capture dan fail-state behavior.

Aktivitas trainee:
- Baca test script.
- Pahami initial condition dan expected response.
- Amati actual response.
- Catat nilai, status, timestamp.
- Kumpulkan evidence.
- Catat deviation dan ikuti retest yang disetujui.

Jangan melakukan forcing, override, perubahan setpoint, atau fault simulation sendiri.

## 12.5 Cx5 — Integrated Systems Testing

Fokus:
- EPMS dengan electrical equipment.
- BMS dengan HVAC.
- BMS dengan EPMS.
- BMS dengan leak detection.
- Fire alarm interface sesuai cause-and-effect.
- Monitoring platform dan operator workstation.

Verifikasi:
- Source event.
- Interface transmission.
- Destination point.
- Alarm/event.
- Timestamp.
- Command/status/feedback.
- Trend.
- Operator notification.
- Recovery status.

Cx5 tidak menggantikan Cx4. Sistem harus memenuhi prasyarat individual sebelum IST.

---

# 13. Praktik dan home lab yang aman

Semua latihan berikut dilakukan dengan data dummy, simulator, atau isolated lab. Jangan menghubungkan eksperimen ke sistem produksi.

## Lab 1 — 4–20 mA scaling spreadsheet

Tujuan: memahami hubungan sinyal dengan engineering value.

Langkah:
1. Buat kolom signal minimum/maksimum.
2. Buat engineering minimum/maksimum.
3. Masukkan measured signal.
4. Terapkan rumus scaling linear.
5. Tambahkan status out-of-range.
6. Catat asumsi dan batas model.

Output: spreadsheet dan penjelasan scaling.

## Lab 2 — I/O mapping

Buat data dummy: tag, description, equipment, I/O type, signal, controller, channel, unit/range, BMS point, alarm/trend requirement.

Output: I/O mapping sheet dan diagram signal path.

## Lab 3 — Modbus simulator

1. Gunakan simulator lokal.
2. Buat register dummy.
3. Baca holding/input register.
4. Bandingkan raw value dan engineering value.
5. Pelajari signed/unsigned, 16/32-bit, word order.
6. Dokumentasikan exception/error pada simulator.

Jangan write ke perangkat produksi.

## Lab 4 — BACnet explorer/simulator

- Temukan device pada lab.
- Identifikasi device instance.
- Baca object type/instance.
- Periksa Present Value.
- Periksa status/reliability properties jika tersedia.
- Hubungkan object dengan dummy point list.

## Lab 5 — Control logic simulation

Buat simulasi offline:
- Input: simulated temperature.
- Setpoint: dummy value.
- Output: simulated valve command.
- Alarm: simulated high temperature.
- Mode: Auto/Manual.

Dokumentasikan input, logic, output, expected response, test case, dan result. Jangan hubungkan ke equipment fisik.

## Lab 6 — Alarm/trend analysis

Gunakan dataset dummy dengan timestamp, point tag, value, status, alarm state, dan event description. Cari data gap, out-of-range, chattering, susun event chronology, dan tulis analisis.

## Lab 7 — EPMS data analysis

Gunakan dataset dummy voltage, current, kW, kVA, kVAR, PF, frequency, kWh. Periksa unit, missing value, scaling, dan konsistensi data.

## Lab 8 — BMS/EPMS event chronology

Gabungkan event dummy dari EPMS, BMS, controller, dan workstation. Catat timezone, kemungkinan clock offset, kronologi, fakta vs hipotesis.

## Lab 9 — Documentation practice

Buat paket dokumen dummy: point list, I/O schedule, SOO excerpt, alarm matrix, test script, test record, deficiency report, dan retest record.

---

# 14. Troubleshooting methodology

## 14.1 Prinsip

Troubleshooting dimulai dari bukti, bukan tebakan.

1. Define: apa gejalanya?
2. Verify: apakah gejala dapat dibuktikan?
3. Locate: di layer mana masalah muncul?
4. Compare: dokumen vs kondisi aktual.
5. Record: catat fakta, timestamp, evidence.
6. Escalate: laporkan ke pihak berwenang.
7. Correct: tindakan korektif oleh personel yang ditunjuk.
8. Retest: verifikasi ulang melalui prosedur disetujui.

## 14.2 Layer-by-layer

```text
Field Device
   |
Signal / Communication
   |
Controller / Gateway
   |
Network
   |
BMS / EPMS Server
   |
Graphic / Alarm / Trend
```

Jika nilai salah di BMS, kemungkinan area investigasi dapat meliputi sensor, signal, I/O, scaling, logic, mapping, gateway, network, database, graphic, atau stale data. Ini adalah area analisis, bukan instruksi untuk mengubah konfigurasi.

## 14.3 Gejala dan area pemeriksaan

| Gejala | Area yang dapat ditinjau |
|---|---|
| Nilai sensor tidak masuk | Device, signal path, I/O, communication |
| Nilai salah skala | Range, scaling, unit, mapping |
| Status equipment salah | Auxiliary contact, point definition, logic, mapping |
| Alarm tidak muncul | Alarm configuration, threshold, enable, routing |
| Alarm lokal tidak muncul di BMS | Interface, gateway, network, mapping |
| EPMS berbeda dari meter lokal | CT/PT ratio, scaling, phase, update time, accuracy |
| Data berhenti update | Communication, device health, server, stale-data handling |
| Timestamp berbeda | Time source, timezone, clock synchronization |

## 14.4 Deficiency report

Minimal berisi ID, date/time, location, system/equipment, point/tag, reference requirement, expected condition, actual condition, evidence, impact, responsible party sesuai proses proyek, corrective action, retest, dan closure evidence.

Tuliskan fakta. Hindari “BMS rusak” tanpa bukti. Contoh lebih baik: “Point tag X menampilkan nilai Y pada workstation; reference record Z menunjukkan nilai berbeda pada waktu pengamatan yang sama. Perlu verifikasi scaling dan source mapping.”

---

# 15. OT Cybersecurity

## 15.1 Mengapa relevan?

BMS dan EPMS termasuk lingkungan Operational Technology. Gangguan availability, integrity, atau komunikasi dapat berdampak pada operasi fasilitas.

Pengetahuan cybersecurity dapat menjadi nilai tambah, tetapi commissioning harus tetap menjadi kompetensi inti.

## 15.2 Topik

- IT vs OT priorities.
- OT asset inventory.
- Network segmentation.
- Zones and conduits.
- Firewall/access control.
- Secure remote access.
- Least privilege.
- Configuration backup.
- Change management.
- Logging/monitoring.
- Time synchronization.
- Vulnerability/patch management.
- Incident response.
- Vendor access governance.

## 15.3 Batas praktik

Jangan melakukan vulnerability scanning, port scanning, password testing, exploitation, packet injection, fuzzing, atau active discovery pada OT production network tanpa persetujuan tertulis, scope, jadwal, risk assessment, dan pengawasan. Gunakan simulator/isolated lab untuk belajar.

---

# 16. Rencana belajar 12 bulan

Rencana ini fleksibel. Sesuaikan dengan training, penugasan, akses sistem, dan arahan mentor.

| Bulan | Fokus teori | Praktik/hasil yang ditargetkan |
|---|---|---|
| 1 | BMS/EPMS overview, data center systems | Diagram arsitektur, glossary, satu sistem HVAC dan electrical |
| 2 | Instrumentation, sensor, transmitter, signal | 10 datasheet review, scaling exercise, calibration certificate review |
| 3 | Wiring, I/O, loop diagram | 10 point walkthrough, I/O mapping |
| 4 | PLC/DDC, logic, SOO, PID | SOO breakdown, logic flowchart, simulator exercise |
| 5 | BMS, graphics, alarm, trend | BMS point review, alarm matrix review, trend analysis |
| 6 | TCP/IP, RS-485, Modbus | Modbus simulator report, network diagram |
| 7 | BACnet dan integration | BACnet object mapping dan lab report |
| 8 | EPMS, meter, CT/PT, register | Meter point list, CT/PT concept notes, dummy data review |
| 9 | Cx1/Cx2 Controls | FAT checklist review, installation inspection record, deficiency sample |
| 10 | Cx3/Cx4 Controls | FPT observation record, test script review, retest evidence review |
| 11 | Cx5 dan troubleshooting | IST observation report, event chronology, interface matrix |
| 12 | Consolidation dan portfolio | Competency matrix, portfolio aman, development plan |

## 16.1 Prioritas tiap fase

**Bulan 1–3:** fondasi perangkat dan dokumen.  
**Bulan 4–7:** controller, protocol, BMS.  
**Bulan 8:** EPMS.  
**Bulan 9–11:** penerapan commissioning Cx1–Cx5.  
**Bulan 12:** evaluasi, portfolio, dan gap kompetensi.

---

# 17. Strategi selama training dan kontrak kerja

Kesempatan training dan kemungkinan kontrak satu tahun dapat menjadi kesempatan membangun kompetensi lapangan. Jangan hanya mengejar penyelesaian tugas; pahami sistem dan dokumentasikan pembelajaran.

## 17.1 Sebelum pekerjaan

- Baca scope dan dokumen relevan.
- Cari drawing, procedure, tag/equipment.
- Pahami risiko, batas pekerjaan, dan siapa yang berwenang.
- Siapkan pertanyaan teknis.

## 17.2 Saat pekerjaan

- Amati urutan kerja.
- Catat istilah dan tag baru.
- Catat expected vs actual observation.
- Tanyakan alasan teknis pada waktu yang tepat.
- Jangan mengubah perangkat/konfigurasi sendiri.

## 17.3 Setelah pekerjaan

- Tulis ulang hal yang dipelajari.
- Gambar signal path/interface.
- Cocokkan dengan dokumen.
- Catat pertanyaan yang belum terjawab.
- Minta mentor memeriksa pemahaman.

## 17.4 Pertanyaan bagus untuk mentor

- Point ini berasal dari perangkat apa dan masuk ke controller mana?
- Signal-nya analog, digital, atau communication?
- Dokumen mana yang menjadi acuan?
- Bagaimana membedakan command dan feedback?
- Bagaimana memastikan scaling benar?
- Evidence apa yang diwajibkan?
- Acceptance criteria berasal dari dokumen mana?
- Siapa yang berwenang mengubah konfigurasi?
- Bagaimana proses deficiency dan retest?

## 17.5 Satu equipment, satu learning sheet

Untuk setiap perangkat, catat:
1. Equipment name.
2. Tag (anonim untuk portfolio).
3. Function.
4. Manufacturer/model (jangan publikasi bila rahasia).
5. Related drawing.
6. Input/output.
7. Signal/protocol.
8. Controller/gateway.
9. BMS/EPMS point.
10. SOO reference.
11. Alarm/trend.
12. Cx stage.
13. Evidence.
14. Learning notes.

## 17.6 Confidentiality

Jangan mengunggah drawing, IP address, network topology, password, server name, serial number, security configuration, atau dokumen owner ke GitHub tanpa izin. Gunakan data dummy dan diagram generik. Ikuti NDA dan kebijakan perusahaan.

---

# 18. Portfolio yang disarankan

Struktur repository:

```text
CONTROLS-INSTRUMENTATION-COMMISSIONING/
├── README.md
├── 01_FUNDAMENTALS/
├── 02_INSTRUMENTATION/
├── 03_PLC_DDC_CONTROL_LOGIC/
├── 04_BMS/
├── 05_EPMS/
├── 06_PROTOCOLS_NETWORKING/
├── 07_COMMISSIONING_CX1_CX5/
├── 08_LABS/
├── 09_TEMPLATES/
└── 10_OT_SECURITY/
```

Deliverables yang bisa dibuat dengan data dummy:
- Diagram arsitektur BMS generik.
- Diagram arsitektur EPMS generik.
- Instrument datasheet review.
- I/O mapping exercise.
- Scaling calculation.
- Modbus simulator report.
- BACnet simulator report.
- SOO breakdown.
- Alarm matrix review.
- Trend analysis.
- Cx2 sample inspection record.
- Cx4 sample observation record.
- Cx5 event chronology.
- Deficiency report dummy.

Portfolio menunjukkan cara berpikir teknis, bukan sekadar daftar materi yang dibaca.

---

# 19. Checklist kompetensi

Gunakan skala:
- 0 = belum dipelajari.
- 1 = memahami teori.
- 2 = dapat menjelaskan dan membaca dokumen.
- 3 = pernah mengamati praktik.
- 4 = dapat melakukan tugas dalam scope/pengawasan sesuai.
- 5 = kompeten dan diakui melalui evaluasi perusahaan/proyek.

Jangan memberi nilai 4 atau 5 hanya karena pernah melihat pekerjaan dilakukan.

## Fundamental
- [ ] Memahami BMS vs EPMS.
- [ ] Memahami field-to-server architecture.
- [ ] Memahami dasar HVAC.
- [ ] Memahami dasar electrical distribution.
- [ ] Memahami tag dan equipment hierarchy.

## Instrumentation
- [ ] Sensor/transmitter/switch.
- [ ] 4–20 mA dan 0–10 V.
- [ ] DI/DO/AI/AO.
- [ ] Datasheet.
- [ ] Calibration certificate.
- [ ] Scaling dan engineering unit.
- [ ] Loop diagram.

## Controls
- [ ] PLC/DDC.
- [ ] I/O schedule.
- [ ] Control logic.
- [ ] Permissive/interlock.
- [ ] SOO.
- [ ] PID concept.
- [ ] Lead/lag dan duty/standby.

## BMS
- [ ] BMS architecture.
- [ ] Graphics.
- [ ] Point mapping.
- [ ] Alarm matrix.
- [ ] Event log.
- [ ] Trend/historian.
- [ ] User access concept.

## EPMS
- [ ] Electrical parameters.
- [ ] Power meter.
- [ ] CT/PT ratio.
- [ ] Register map.
- [ ] Breaker status points.
- [ ] Meter vs EPMS comparison.
- [ ] Alarm/event EPMS.

## Communication
- [ ] TCP/IP dan subnet.
- [ ] VLAN/switching.
- [ ] RS-485.
- [ ] Modbus RTU/TCP.
- [ ] BACnet/IP dan MS/TP.
- [ ] Gateway dan point mapping.
- [ ] Time synchronization.

## Commissioning
- [ ] FAT.
- [ ] Installation verification.
- [ ] Calibration/loop records.
- [ ] Point-to-point.
- [ ] FPT.
- [ ] IST.
- [ ] Test record.
- [ ] Deficiency report.
- [ ] Retest dan closure evidence.

---

# 20. Kesalahan umum yang harus dihindari

1. Menganggap BMS dan EPMS sama.
2. Menganggap semua perangkat memakai BACnet atau Modbus.
3. Menganggap nilai di graphic pasti benar.
4. Menganggap command berarti perangkat sudah beroperasi.
5. Menganggap feedback selalu membuktikan kondisi mekanis sebenarnya tanpa memahami sumbernya.
6. Mengubah scaling tanpa datasheet/approved configuration.
7. Mengubah controller logic tanpa change control.
8. Menganggap semua alarm harus langsung di-reset.
9. Menganggap communication failure selalu masalah jaringan.
10. Mengabaikan CT/PT ratio.
11. Menggunakan visual inspection sebagai bukti functional performance.
12. Menggunakan screenshot tanpa timestamp/tag sebagai satu-satunya evidence.
13. Menetapkan acceptance criteria sendiri.
14. Menguji sistem produksi dengan tool lab.
15. Scanning OT network tanpa izin.
16. Mengunggah dokumen confidential ke GitHub.
17. Menghafal prosedur tanpa memahami alasan teknis.
18. Mengabaikan recovery plan dan dampak terhadap beban IT.

---

# 21. Sumber belajar dan referensi

Gunakan dokumen resmi dan manual vendor sebagai rujukan utama. Versi, lisensi, dan akses dapat berubah.

## Standards dan panduan
- ASHRAE: HVAC, thermal environment, dan data center cooling.
- IEC 62443: industrial automation and control systems security.
- NIST SP 800-82: Guide to Operational Technology Security.
- BACnet / ASHRAE 135: building automation communication.
- Modbus specifications.
- TIA-942: data center infrastructure; bukan pengganti desain/prosedur controls proyek.

Standar lengkap dapat berlisensi. Ringkasan internet bukan pengganti dokumen resmi.

## Vendor documentation
Pelajari platform yang benar-benar digunakan:
- Siemens Desigo/Building Technologies.
- Schneider Electric EcoStruxure.
- Johnson Controls Metasys.
- Tridium Niagara.
- Honeywell Building Solutions.
- Vendor UPS, meter, switchgear, generator, dan controller yang digunakan proyek.

Jangan menganggap menu, point naming, atau workflow sama pada semua vendor.

## Referensi online
- NIST SP 800-82 Rev. 3: https://csrc.nist.gov/pubs/sp/800/82/r3/final
- Modbus specifications: https://www.modbus.org/specs.php
- BACnet International: https://bacnetinternational.org/
- IEC: https://www.iec.ch/
- ASHRAE: https://www.ashrae.org/
- Tridium: https://www.tridium.com/
- Siemens: https://www.siemens.com/
- Schneider Electric: https://www.se.com/
- Johnson Controls: https://www.johnsoncontrols.com/

---

# 22. Glossary

| Istilah | Arti |
|---|---|
| AI | Analog Input |
| AO | Analog Output |
| BMS | Building Management System |
| BACnet | Building Automation and Control Network |
| CxA | Commissioning Authority |
| DDC | Direct Digital Controller |
| DI | Digital Input |
| DO | Digital Output |
| EPMS | Electrical Power Monitoring System |
| FPT | Functional Performance Testing |
| FAT | Factory Acceptance Test |
| HMI | Human-Machine Interface |
| I/O | Input/Output |
| IST | Integrated Systems Testing |
| PLC | Programmable Logic Controller |
| PID | Proportional-Integral-Derivative |
| P&ID | Piping and Instrumentation Diagram |
| SOO | Sequence of Operation |
| OT | Operational Technology |
| CT | Current Transformer |
| PT/VT | Potential/Voltage Transformer |
| COV | Change of Value |
| Historian | Historical process data storage |
| Point mapping | Pemetaan signal/object ke point tujuan |
| Stale data | Data tidak diperbarui sebagaimana diharapkan |
| Loop check | Verifikasi instrument loop sesuai prosedur |
| Point-to-point | Verifikasi point dari sumber ke tujuan |
| Interlock | Logic yang mencegah/mengizinkan tindakan berdasarkan kondisi |
| Permissive | Kondisi yang harus terpenuhi sebelum tindakan diizinkan |
| Cause-and-effect | Hubungan kondisi/input dengan respons/output |
| As-found | Kondisi sebelum adjustment |
| As-left | Kondisi setelah adjustment |

---

# 23. Template catatan belajar dan praktik

## 23.1 Daily learning log

```markdown
# Daily Learning Log
- Date:
- Project/Area: (anonim untuk portfolio)
- Discipline:
- System/Equipment:
- Cx Stage:

## Aktivitas yang diikuti
-

## Dokumen yang dipelajari
-

## Perangkat/point
- Tag (anonim):
- Function:
- Signal/Protocol:
- Controller/Gateway:
- BMS/EPMS Point:

## Hal teknis yang dipahami
-

## Observasi dan evidence
-

## Pertanyaan yang belum terjawab
-

## Safety / authorization notes
-

## Rencana belajar berikutnya
-
```

## 23.2 Equipment learning sheet

```markdown
# Equipment Learning Sheet
- Equipment:
- Generic Tag:
- System:
- Function:
- Related Drawing:
- Related SOO:

## Inputs
-

## Outputs
-

## Sensors / Instruments
-

## Controller / Gateway
-

## Protocol / Signal
-

## BMS / EPMS Points
-

## Alarm / Event / Trend
-

## Cx1-Cx5 relevance
-

## Evidence reviewed
-

## Questions / learning notes
-
```

## 23.3 Point verification record

```markdown
# Point Verification Record — Learning Example
- Point Tag:
- Point Description:
- System:
- Source Device:
- Controller/Gateway:
- I/O Type or Protocol:
- Engineering Unit:
- Expected Value/State Reference:
- Actual Display:
- Timestamp:
- Quality/Communication Status:
- Alarm/Trend Requirement:
- Evidence ID:
- Result: Pass / Fail / Inconclusive / Not Tested
- Remarks:

Acceptance criteria must come from approved project documents.
```

## 23.4 Deficiency report

```markdown
# Deficiency Report — Learning Example
- Deficiency ID:
- Date/Time:
- System:
- Equipment/Point:
- Location:
- Reference Document and Revision:

## Expected Condition
-

## Actual Condition
-

## Evidence
-

## Impact / Risk
-

## Required Follow-up
-

## Retest Reference
-

## Closure Evidence
-

## Status
Open / Under Review / Corrected / Retested / Closed
```

---

# PENUTUP — STRATEGI UNTUK PERJALANAN ANDA

Anda sedang menjalani training Commissioning Data Center dan berharap memperoleh kontrak satu tahun. Gunakan masa ini untuk memahami sistem nyata, membaca dokumen, mengamati pekerjaan yang benar, dan mencatat pembelajaran secara konsisten.

Prioritas:
1. Pahami sistem yang ditemui di site: perangkat, fungsi, tag, drawing, dan interface.
2. Kuasai dokumentasi: SOO, I/O schedule, point list, wiring diagram, network topology, dan test record.
3. Bangun instrumentation fundamentals: sensor, transmitter, signal, scaling, calibration.
4. Pelajari controller dan protocol: DDC/PLC, Modbus, BACnet.
5. Pelajari BMS terlebih dahulu, lalu EPMS; setelah fondasi kuat, dalami integrasi.
6. Ikuti Cx1–Cx5 dari sisi Controls dan pahami evidence setiap tahap.
7. Catat pengalaman setiap hari dan minta mentor memvalidasi pemahaman.
8. Jaga keselamatan, confidentiality, dan batas otorisasi.
9. Bangun portfolio dengan data dummy atau materi yang sudah diizinkan.
10. Evaluasi gap kompetensi secara berkala.

Targetnya bukan sekadar bisa mengoperasikan tampilan BMS atau membaca angka EPMS. Targetnya adalah mampu menelusuri point dari perangkat lapangan hingga platform monitoring, memahami expected behavior, mengumpulkan evidence yang benar, dan menjelaskan temuan secara teknis serta bertanggung jawab.

**Prinsip utama: pahami sistemnya, ikuti dokumennya, verifikasi dengan bukti, dan jangan pernah mengorbankan keselamatan demi menyelesaikan pengujian.**
