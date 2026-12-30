[04_CX1_CONTROLS_INSTRUMENTATION_FACTORY_VERIFICATION.md](https://github.com/user-attachments/files/36990192/04_CX1_CONTROLS_INSTRUMENTATION_FACTORY_VERIFICATION.md)
# Cx1 — CONTROLS & INSTRUMENTATION FACTORY VERIFICATION / FAT
## Materi Teknis Factory Verification untuk BMS, EPMS, PLC/DDC, Sensor, dan Instrumentasi

> Materi ini adalah panduan pembelajaran. FAT controls tidak otomatis membuktikan point-to-point wiring di site, sensor placement, network integration, atau integrated sequence seluruh fasilitas. Gunakan approved point list, SOO, control drawings, alarm matrix, cybersecurity requirements, FAT procedure, dan dokumen proyek yang berlaku.

## 1. Tujuan Pembelajaran

Peserta diharapkan mampu:
1. Memahami peran Controls & Instrumentation pada data center.
2. Mengenali komponen BMS, EPMS, PLC/DDC, sensors, actuators, meters, gateway, dan HMI.
3. Memahami dokumen acuan FAT.
4. Mengetahui verifikasi hardware, I/O, alarm, communication, dan control logic yang mungkin termasuk scope FAT.
5. Membedakan factory demonstration dengan site point-to-point dan integrated testing.
6. Memahami peran Technician dalam observasi, pencatatan, dan deficiency management.
7. Memahami batas akses, cybersecurity, dan change control.

## 2. Peran Controls & Instrumentation

Controls & Instrumentation memungkinkan sistem memonitor kondisi, menerima command, menjalankan sequence, menghasilkan alarm, dan bertukar data.

```text
FIELD DEVICES
(Sensors / Switches / Meters / Actuators)
             |
             v
       I/O MODULES
             |
             v
       PLC / DDC / CONTROLLER
             |
             v
    NETWORK / GATEWAY LAYER
             |
       +-----+------+
       |            |
       v            v
      BMS          EPMS
       |            |
       +-----+------+
             |
             v
      OPERATOR HMI / CLIENT
```

Diagram ini konseptual. Arsitektur, network zones, protocol, redundancy, server arrangement, dan interface aktual harus dibaca dari approved architecture drawings.

## 3. Dokumen yang Perlu Ditinjau

| Dokumen | Kegunaan |
|---|---|
| System architecture | Memahami controller, network, server, client, gateway |
| Control schematic | Wiring dan control arrangement |
| I/O list / point list | Daftar input/output dan point identity |
| SOO | Urutan fungsi dan operasi |
| Alarm matrix | Alarm condition, priority, annunciation, routing sesuai desain |
| Cause & effect matrix | Hubungan sebab-akibat antarperangkat/sistem |
| Network diagram | Topologi dan communication links |
| Protocol/interface schedule | BACnet, Modbus, SNMP, atau protocol lain yang disetujui |
| Datasheets | Range, accuracy, power, output, environmental requirements |
| Approved FAT procedure | Scope dan metode verifikasi |
| Cybersecurity requirements | Account, access, hardening, remote access, backup rules |

Pastikan tag, point name, controller address, I/O channel, scaling, units, alarm limit, dan document revision konsisten. Jangan menggunakan kredensial produksi dalam test record atau repository publik.

---

# 4. PLC / DDC / BMS CONTROLLER

## 4.1 Fungsi

Controller menerima input dari sensor/switch/meter, menjalankan logic yang disetujui, lalu menghasilkan output atau command ke actuator/equipment. DDC lazim digunakan dalam kontrol building/HVAC; PLC dapat digunakan pada berbagai package dan proses. Istilah dan kemampuan produk berbeda menurut vendor.

## 4.2 Komponen

- CPU/controller.
- Power supply.
- I/O modules.
- Communication ports.
- Memory/storage.
- Network interface.
- Terminal blocks.
- Enclosure.
- Status indicators.

## 4.3 FAT focus

**Hardware**
- Model dan part number.
- CPU, I/O count/type.
- Power supply and redundancy jika disediakan.
- Communication ports.
- Enclosure and terminal arrangement.
- Firmware/version documentation sesuai requirement.

**I/O verification**
- Digital input (DI).
- Digital output (DO).
- Analog input (AI).
- Analog output (AO).
- Channel mapping.
- Point naming and addressing.
- Scaling/engineering units.
- Simulation method sesuai approved test procedure.

**Logic/function**
- Sequence demonstration.
- Permissive/interlock logic sesuai test scope.
- Alarm generation.
- Status and feedback.
- Communication loss indication jika termasuk scope.
- Restart/retention behavior sesuai desain dan prosedur.

Jangan mengubah logic, firmware, alarm limit, atau controller configuration tanpa change control dan otorisasi.

---

# 5. BMS — BUILDING MANAGEMENT SYSTEM

## 5.1 Fungsi

BMS memonitor dan/atau mengendalikan sistem bangunan seperti HVAC, water systems, dan interface lain sesuai scope. BMS tidak selalu menjadi controller utama bagi semua equipment; sebagian equipment memiliki controller OEM sendiri.

## 5.2 Komponen

- BMS server.
- Operator workstation/HMI.
- Network controller.
- DDC/PLC.
- I/O modules.
- Gateways.
- Field sensors and actuators.
- Historian/trend services.
- Alarm/event services.

## 5.3 FAT focus

- Server/client architecture demonstration.
- Graphic and navigation review.
- Point database review.
- Point naming/tag consistency.
- Alarm display and acknowledgement.
- Trend/logging functionality.
- User role/permission demonstration sesuai kebijakan.
- Communication interface simulation.
- SOO sequence demonstration menggunakan simulator/test bench bila disetujui.
- Backup/restore documentation demonstration sesuai kebijakan IT/OT.

FAT BMS tidak membuktikan field device telah terpasang pada lokasi yang benar atau wiring site sudah benar. Site point-to-point verification tetap diperlukan.

---

# 6. EPMS — ELECTRICAL POWER MONITORING SYSTEM

## 6.1 Fungsi

EPMS memonitor parameter dan status sistem distribusi listrik. Fungsinya dapat mencakup power metering, status breaker, alarm, event, trend, dan reporting sesuai desain.

## 6.2 Data yang dapat dimonitor

Tergantung meter dan desain:
- Voltage.
- Current.
- Frequency.
- Active/reactive/apparent power.
- Power factor.
- Energy.
- Demand.
- Harmonics/power quality parameters.
- Breaker status.
- Alarm/event.

Tidak semua meter mengukur seluruh parameter tersebut. Periksa meter datasheet dan configured point list.

## 6.3 FAT focus

- Meter model/rating and accuracy class documentation.
- Communication configuration.
- Point mapping.
- Units/scaling.
- Alarm/event display.
- Trend and historian.
- Time synchronization behavior.
- Gateway interface.
- User access and reporting.
- Simulated data verification sesuai procedure.

FAT tidak menggantikan pemeriksaan CT/VT wiring, polarity, meter installation, network cabling, dan point-to-point test di site.

---

# 7. SENSORS DAN TRANSMITTERS

## 7.1 Temperature sensor

FAT/document review:
- Sensor type.
- Measurement range.
- Accuracy specification.
- Output type.
- Wiring/connection.
- Calibration certificate jika disyaratkan.
- Identification and datasheet.

## 7.2 Humidity sensor

Review:
- Relative humidity range.
- Accuracy specification.
- Temperature compensation features jika ada.
- Output/protocol.
- Environmental suitability.
- Calibration documentation.

## 7.3 Pressure / differential pressure transmitter

Review:
- Pressure range.
- Differential or gauge/absolute type.
- Process connection.
- Output signal/protocol.
- Accuracy.
- Wetted materials.
- Calibration documentation.

## 7.4 Flow meter

Jenis dapat mencakup electromagnetic, ultrasonic, vortex, turbine, atau teknologi lain. FAT/document review:
- Technology and model.
- Flow range.
- Pipe size.
- Accuracy specification.
- Fluid compatibility.
- Installation requirements.
- Output/protocol.
- Factory calibration/test certificate jika dipersyaratkan.

## 7.5 Level sensor

Review:
- Measurement technology.
- Range.
- Output.
- Mounting/interface.
- Wetted material compatibility.
- Alarm/switch interface.
- Factory calibration documentation bila diperlukan.

### Prinsip penting

Range dan accuracy harus sesuai datasheet serta design requirement. Jangan menyatakan sensor akurat hanya karena nilai display berubah. Verifikasi harus menggunakan metode dan reference instrument yang sesuai.

---

# 8. ACTUATORS — VALVE DAN DAMPER

## 8.1 Valve actuator

FAT focus:
- Actuator model and torque/thrust rating sesuai valve selection.
- Supply voltage/power.
- Control input.
- Feedback output.
- Position indication.
- Fail position/fail-safe behavior sesuai desain.
- Travel/function test.
- Interface and wiring diagram.

## 8.2 Damper actuator

FAT focus:
- Model and compatibility.
- Torque rating.
- Rotation/travel.
- Control signal.
- Feedback.
- Fail-safe spring return jika tersedia.
- End switch/auxiliary contacts.
- Functional demonstration sesuai procedure.

Fail position tidak boleh diasumsikan selalu open atau closed. Nilainya harus berasal dari design intent, fire strategy jika relevan, SOO, dan approved documentation.

---

# 9. GATEWAY DAN COMMUNICATION INTERFACE

Gateway menghubungkan perangkat atau jaringan dengan protocol/interface berbeda, jika dirancang demikian.

Protocol yang mungkin digunakan:
- BACnet.
- Modbus RTU/TCP.
- SNMP.
- OPC UA.
- Protocol proprietary atau lainnya sesuai vendor.

FAT focus:
- Gateway model and firmware.
- Supported protocol and interface.
- Register/object mapping.
- Addressing and naming.
- Data type and scaling.
- Communication status.
- Timeout/fault indication.
- Data exchange demonstration.
- Cybersecurity configuration sesuai requirement.

Protocol compatibility tidak hanya berarti kedua perangkat mencantumkan nama protocol yang sama. Object/register mapping, baud rate, addressing, data type, encoding, and implementation details harus sesuai.

---

# 10. HMI / OPERATOR WORKSTATION

FAT focus:
- Screen/graphic navigation.
- Equipment status display.
- Alarm list and acknowledgement.
- Trend display.
- User role and permissions.
- Time/date display.
- Report/export function jika termasuk scope.
- Communication status.
- Client/server behavior sesuai test plan.

HMI demonstration tidak membuktikan seluruh data lapangan benar. Data source dan point mapping perlu diverifikasi di site.

---

# 11. ALARM, EVENT, TREND, DAN HISTORIAN

## 11.1 Alarm

Alarm menginformasikan kondisi yang membutuhkan perhatian operator. FAT dapat memverifikasi:
- Alarm condition.
- Alarm text/message.
- Priority/severity sesuai matrix.
- Timestamp.
- Acknowledgement behavior.
- Return-to-normal behavior.
- Routing/notification jika termasuk scope.

## 11.2 Event

Event merekam perubahan status atau aktivitas sistem. Review dapat mencakup:
- Event description.
- Source/tag.
- Timestamp.
- Sequence/order.
- Event retention sesuai requirement.

## 11.3 Trend/historian

Trend menyimpan data dari waktu ke waktu. FAT dapat memverifikasi:
- Point selection.
- Engineering units.
- Sampling/logging configuration.
- Timestamp/time synchronization.
- Data display/export.
- Retention behavior sesuai requirement.

Alarm priority, deadband, sampling interval, retention, dan limit tidak boleh ditentukan sembarangan. Gunakan approved alarm matrix, SOO, dan project requirements.

---

# 12. FAT CONTROL SCENARIO — CONTOH KONSEPTUAL

**Contoh:** Controller menerima simulasi sinyal temperatur dari test simulator.

Tujuan pembelajaran:
- Memastikan point terdaftar dengan nama yang benar.
- Memastikan nilai ditampilkan dengan engineering unit yang benar.
- Memastikan scaling sesuai approved point list.
- Memastikan alarm yang termasuk scope muncul sesuai alarm matrix.
- Memastikan event/trend tercatat sesuai konfigurasi.

Ini hanya contoh konsep. Nilai simulasi, alarm threshold, wiring method, dan acceptance criteria harus berasal dari approved test procedure.

---

# 13. CYBERSECURITY DAN ACCESS CONTROL

Controls system adalah bagian dari OT environment dan harus dilindungi sesuai kebijakan organisasi.

FAT review dapat mencakup:
- Role-based access.
- User account policy.
- Password/security configuration sesuai kebijakan.
- Unused services/ports review jika termasuk scope.
- Remote access controls.
- Backup/restore process.
- Firmware/software version.
- Network segmentation/interface.
- Audit/event logging.

Jangan menaruh password, private key, token, network secret, atau konfigurasi sensitif dalam FAT report yang dibagikan luas atau repository publik. Gunakan mekanisme secure handover yang ditetapkan organisasi.

---

## 14. FACTORY FAT VS SITE TESTING

| Topik | FAT | Site verification/testing |
|---|---|---|
| Controller hardware | Hardware/model/IO review | Panel installation, power, field wiring |
| I/O mapping | Simulator/test bench demonstration | Point-to-point verification dari field device |
| Sensor | Datasheet/calibration documentation | Location, mounting, wiring, reading verification |
| Actuator | Product functional test | Mechanical coupling, valve/damper travel di site |
| BMS graphics | Graphic/database demonstration | Field point mapping dan system integration |
| EPMS | Meter/protocol simulation | CT/VT/meter wiring dan live data validation oleh personel berwenang |
| Alarm | Simulated alarm behavior | End-to-end field alarm verification |
| Network | Interface demonstration | Site network connectivity, segmentation, security verification |

## 15. Contoh FAT Point Verification Record

**Learning example only.**

| Field | Contoh |
|---|---|
| System | BMS |
| Controller | DDC-01 |
| Point | CHW_Supply_Temp |
| Point type | AI |
| Source | Simulator/test bench sesuai prosedur |
| Expected | Sesuai approved point list |
| Actual | Catat nilai dan unit aktual |
| Alarm | Sesuai alarm matrix jika termasuk scope |
| Status | PASS/FAIL/HOLD/N/A sesuai definisi proyek |
| Evidence | Test sheet/screenshot yang diizinkan |
| Remarks | Deficiency ID jika ada |

Contoh deficiency:
> Pada factory point demonstration untuk controller DDC-01, engineering unit pada tampilan point CHW_Supply_Temp tidak konsisten dengan approved point list revisi yang berlaku. Actual display dan referensi point list dicatat. Mohon vendor melakukan verifikasi mapping/scaling melalui proses yang disetujui.

## 16. Safety, Change Control, dan Batas Kewenangan

- Jangan menghubungkan perangkat ke production network tanpa approval.
- Jangan menggunakan akun bersama atau kredensial default di luar prosedur.
- Jangan mengubah logic, alarm limits, IP addressing, firmware, atau network configuration tanpa change control.
- Jangan menguji output yang dapat menggerakkan equipment nyata tanpa memastikan test boundary aman.
- Simulasi I/O harus menggunakan test setup yang disetujui.
- Lindungi data dan konfigurasi sensitif.
- Hentikan dan eskalasi jika test setup tidak sesuai atau dapat berdampak pada peralatan lain.

## 17. Checklist Pembelajaran FAT Controls & Instrumentation

- [ ] Architecture dan scope interface tersedia.
- [ ] Controller/device model sesuai submittal.
- [ ] I/O list dan point list revisi benar.
- [ ] SOO/alarm matrix/control schematic tersedia.
- [ ] Protocol/interface schedule tersedia.
- [ ] FAT procedure dan ITP disetujui.
- [ ] Hardware inspection tercatat.
- [ ] I/O, scaling, units, dan mapping diuji sesuai scope.
- [ ] Alarm/event/trend diverifikasi jika termasuk scope.
- [ ] Communication interface diuji sesuai prosedur.
- [ ] Cybersecurity requirements ditinjau sesuai scope.
- [ ] Actual result dan bukti dicatat.
- [ ] Deficiency/retest ditelusuri.
- [ ] Configuration/documentation diserahkan melalui jalur aman.

## 18. Latihan Soal

1. Apa fungsi PLC/DDC dalam sistem kontrol?
2. Apa perbedaan AI, AO, DI, dan DO?
3. Mengapa FAT point simulation tidak menggantikan site point-to-point test?
4. Apa perbedaan BMS dan EPMS secara umum?
5. Mengapa alarm matrix dan SOO perlu ditinjau sebelum FAT?
6. Sebutkan beberapa protocol yang mungkin digunakan dalam BMS/EPMS.
7. Mengapa sensor harus diverifikasi berdasarkan range dan accuracy?
8. Mengapa credentials tidak boleh dicantumkan dalam dokumen umum?
9. Apa yang harus dilakukan jika actual point mapping tidak sesuai approved point list?
10. Mengapa fail position actuator tidak boleh diasumsikan?

### Kunci jawaban ringkas

1. Membaca input, menjalankan logic, dan menghasilkan output/control.
2. AI/AO adalah analog input/output; DI/DO adalah digital input/output.
3. Simulator tidak membuktikan field wiring, device location, dan koneksi site.
4. BMS umumnya memonitor/mengendalikan building systems; EPMS memonitor electrical power systems.
5. Keduanya menjadi dasar expected behavior dan alarm/function verification.
6. BACnet, Modbus, SNMP, OPC UA, dan protocol lain sesuai desain.
7. Perubahan nilai saja tidak membuktikan akurasi atau kesesuaian range.
8. Untuk melindungi akses dan informasi sensitif.
9. Catat discrepancy, eskalasi, dan ikuti approved correction/change control.
10. Fail position ditentukan design intent dan approved documentation.

## 19. Glosarium

| Istilah | Penjelasan |
|---|---|
| BMS | Building Management System |
| EPMS | Electrical Power Monitoring System |
| PLC | Programmable Logic Controller |
| DDC | Direct Digital Controller |
| HMI | Human-Machine Interface |
| I/O | Input/Output |
| AI | Analog Input |
| AO | Analog Output |
| DI | Digital Input |
| DO | Digital Output |
| SOO | Sequence of Operation |
| Point list | Daftar point monitoring/control |
| Gateway | Perangkat/interface penghubung sistem/protocol |
| Historian | Sistem penyimpanan data historis |
| BACnet | Building automation communication protocol |
| Modbus | Industrial communication protocol |
| SNMP | Simple Network Management Protocol |
| FAT | Factory Acceptance Test |
| OT | Operational Technology |

## 20. Referensi

Gunakan approved system architecture, point list, SOO, alarm matrix, control drawings, vendor manuals, cybersecurity requirements, dan FAT procedure. Standar/protocol seperti BACnet, Modbus, SNMP, OPC UA, IEC, atau pedoman OT security hanya digunakan sesuai versi dan persyaratan yang secara resmi diadopsi proyek.
