[12_BMS_EPMS_SYSTEM_INTERFACES.md](https://github.com/user-attachments/files/36975133/12_BMS_EPMS_SYSTEM_INTERFACES.md)
# MODULE 12 — BMS, EPMS & SYSTEM INTERFACES
## Building Management System, Electrical Power Monitoring System, dan Integrasi Sistem Data Center

> **Jenis materi:** Teori dan pengenalan teknis untuk Commissioning (Cx)  
> **Fokus:** Memahami fungsi BMS dan EPMS, arsitektur monitoring dan kontrol, sensor, actuator, controller, communication protocol, alarm, trend, sequence of operation, interlock, integrasi MEP, serta verifikasi antarsistem pada proses commissioning.
>
> **Catatan keselamatan dan kewenangan:** Materi ini adalah bahan pembelajaran, bukan instruksi untuk mengubah konfigurasi kontrol, melakukan switching listrik, mengubah protection setting, memaksa output actuator, menonaktifkan alarm, atau menjalankan simulasi gangguan. Seluruh pekerjaan harus mengikuti approved drawings, control narrative, cause-and-effect matrix, approved test procedure, permit, risk assessment, LOTO, dan arahan personel berwenang.

---

## 1. Tujuan Pembelajaran

Setelah mempelajari modul ini, peserta diharapkan mampu:

1. Menjelaskan perbedaan dan hubungan BMS, EPMS, dan sistem kontrol lokal.
2. Memahami arsitektur dasar sensor, field controller, network, server, workstation, dan operator interface.
3. Mengenali perbedaan fungsi monitoring, control, alarm, event, trend, dan interlock.
4. Menjelaskan peran sensor, transmitter, actuator, controller, gateway, dan HMI.
5. Memahami konsep analog signal, digital signal, setpoint, status, command, feedback, dan alarm.
6. Mengenali protokol komunikasi yang umum dijumpai, seperti BACnet, Modbus, dan SNMP.
7. Memahami hubungan BMS/EPMS dengan sistem Electrical, Mechanical, Plumbing, Fire Alarm, dan sistem pendukung lain.
8. Membaca secara konseptual point list, I/O schedule, network architecture, control narrative, sequence of operation, dan cause-and-effect matrix.
9. Mengetahui apa yang perlu diverifikasi Commissioning Technician ketika melakukan point-to-point check, alarm test, trend review, dan integrated test.
10. Memahami batas kewenangan dan risiko ketika menguji sistem kontrol pada fasilitas kritis.

---

## 2. Mengapa BMS dan EPMS Penting pada Data Center?

Data center terdiri dari banyak sistem yang harus bekerja bersama. Contohnya:

- Sistem listrik: utility, transformer, switchgear, generator, UPS, battery, PDU, dan distribution panel.
- Sistem pendinginan: chiller, pump, cooling tower, CRAH, CRAC, AHU, dan valve.
- Sistem air: domestic water, chilled water, condenser water, drainage, dan leak detection.
- Sistem keselamatan: fire alarm, fire suppression, access control, dan monitoring lingkungan.
- Sistem teknologi informasi: server, network, storage, dan rack infrastructure.

Operator memerlukan informasi mengenai kondisi peralatan, alarm, ketersediaan sistem, dan perubahan parameter. BMS dan EPMS membantu menyediakan informasi tersebut melalui sensor, controller, jaringan komunikasi, server, dan tampilan operator.

### 2.1 BMS — Building Management System

BMS adalah sistem untuk memonitor dan, sesuai desain, mengendalikan berbagai fasilitas gedung. Pada data center, BMS sering berfokus pada sistem mekanikal, HVAC, lingkungan, plumbing tertentu, dan integrasi fasilitas lainnya.

Contoh informasi yang dapat dimonitor BMS:

- Temperatur dan kelembapan ruang.
- Temperatur supply/return chilled water.
- Status pompa dan fan.
- Posisi atau feedback control valve.
- Differential pressure.
- Status cooling unit.
- Level tank atau sump.
- Leak detection alarm.
- Status peralatan dan alarm fasilitas.

BMS dapat melakukan kontrol otomatis seperti pengaturan valve atau fan berdasarkan sequence yang disetujui. Namun, tidak semua point BMS adalah command; banyak point hanya untuk monitoring.

### 2.2 EPMS — Electrical Power Monitoring System

EPMS adalah sistem untuk memonitor kondisi dan performa distribusi tenaga listrik. EPMS mengumpulkan data dari power meter, protection relay, UPS, generator controller, switchgear monitoring, dan perangkat listrik lain sesuai desain.

Contoh data EPMS:

- Voltage.
- Current.
- Frequency.
- Active power (kW).
- Apparent power (kVA).
- Reactive power (kvar).
- Power factor.
- Energy (kWh).
- Breaker status.
- Electrical alarm dan event.
- Parameter UPS dan generator yang disediakan perangkat.

EPMS terutama memberi visibilitas terhadap kondisi sistem tenaga. Kemampuan remote control—jika ada—harus ditetapkan secara eksplisit oleh desain, kebijakan operasi, dan otorisasi. Monitoring tidak sama dengan izin untuk melakukan switching.

### 2.3 Perbedaan BMS dan EPMS

| Aspek | BMS | EPMS |
|---|---|---|
| Fokus utama | Building/facility systems, terutama HVAC dan sistem mekanikal sesuai scope | Distribusi dan kualitas tenaga listrik |
| Contoh equipment | Chiller, CRAH, pump, cooling tower, valve, tank | Switchgear, transformer monitoring, UPS, generator, PDU, power meter |
| Data umum | Temperature, humidity, pressure, flow, status, alarm | Voltage, current, frequency, power, energy, breaker status |
| Pengguna | Facility/building operator, engineering, maintenance | Electrical/facility operator, electrical engineer |
| Fungsi | Monitoring dan kontrol sesuai desain | Monitoring, event, analisis listrik; kontrol hanya jika dirancang dan diotorisasi |
| Integrasi | Dapat bertukar data dengan EPMS dan sistem lain | Dapat bertukar data dengan BMS/DCIM atau platform lain |

**Catatan:** Arsitektur, penamaan, dan pembagian fungsi berbeda antarproyek. Ada proyek yang menggunakan platform terintegrasi atau penamaan lain. Ikuti design documents dan scope proyek.

---

## 3. BMS, EPMS, DCIM, dan Sistem Lokal

### 3.1 Sistem Lokal

Banyak equipment memiliki controller lokal. Contohnya:

- Chiller controller.
- Generator controller.
- UPS controller.
- VFD controller.
- CRAH/CRAC controller.
- PLC untuk package system.
- Protection relay atau metering device.

Controller lokal biasanya menjalankan fungsi khusus equipment atau package. BMS/EPMS dapat membaca status dan parameter dari controller tersebut, serta mengirim command tertentu bila diizinkan desain.

### 3.2 DCIM — Data Center Infrastructure Management

DCIM adalah platform untuk membantu mengelola infrastruktur data center, misalnya kapasitas, aset, ruang, rack, power, cooling, dan hubungan antar-resource. Integrasinya dengan BMS/EPMS bergantung pada arsitektur proyek.

BMS/EPMS dan DCIM tidak selalu saling menggantikan:

- BMS/EPMS berfokus pada monitoring dan/atau kontrol sistem fasilitas.
- DCIM berfokus pada pengelolaan infrastruktur data center dan kapasitas/asset visibility.
- Platform tertentu dapat menggabungkan sebagian fungsi tersebut.

### 3.3 Gambaran Arsitektur

```text
                 OPERATOR / ENGINEERING
                          |
                 +-------------------+
                 | HMI / Workstation |
                 | Dashboard / Alarm |
                 +-------------------+
                          |
                 +-------------------+
                 | BMS / EPMS Server |
                 | Historian / Trend |
                 +-------------------+
                          |
                 +-------------------+
                 | Network / Gateway|
                 +-------------------+
                    |             |
              BMS Network     EPMS Network
                    |             |
             +-------------+  +----------------+
             | Field       |  | Meter / Relay  |
             | Controller  |  | UPS / Gen Ctrl |
             +-------------+  +----------------+
                    |             |
              Sensors /       Electrical
              Actuators       Monitoring Devices
                    |             |
              HVAC / Water     Power System
              Equipment       Equipment
```

Diagram ini hanya gambaran konseptual. Sistem nyata dapat memiliki beberapa layer network, redundant server, segregated security zones, protocol gateway, local HMI, dan arsitektur berbeda.

---

## 4. Komponen Utama BMS dan EPMS

### 4.1 Sensor

Sensor mendeteksi kondisi fisik dan menghasilkan sinyal yang dapat dibaca sistem.

Contoh:

- Temperature sensor.
- Humidity sensor.
- Pressure sensor.
- Differential pressure sensor.
- Flow sensor/meter.
- Level sensor.
- Leak detection sensor.
- Smoke detector (umumnya bagian dari fire alarm system, bukan sekadar sensor BMS).
- Door/contact status sensor.

Sensor tidak selalu mengirimkan data langsung ke server. Sinyal dapat masuk lebih dahulu ke transmitter, controller, remote I/O, atau gateway.

### 4.2 Transmitter

Transmitter mengubah hasil pengukuran menjadi sinyal yang dapat diterima perangkat kontrol/monitoring.

Contoh sinyal industri yang umum:

- 4–20 mA.
- 0–10 V.
- Pulse output.
- Digital communication.

Jenis sinyal dan wiring harus mengikuti sensor datasheet, controller I/O specification, serta approved drawings.

### 4.3 Controller

Controller menerima input, menjalankan logika yang diprogram, lalu menghasilkan output atau mengirim data ke sistem lain.

Contoh controller:

- DDC (Direct Digital Controller) untuk kontrol building/HVAC.
- PLC (Programmable Logic Controller) untuk otomasi package atau proses.
- Equipment controller bawaan OEM.
- Generator/UPS controller.
- Protection relay untuk fungsi proteksi listrik.

Jangan menganggap semua controller menjalankan fungsi keselamatan yang sama. Protection relay, fire alarm panel, dan equipment controller memiliki fungsi, standar, dan otoritas yang berbeda.

### 4.4 Actuator

Actuator mengubah sinyal kontrol menjadi gerakan atau tindakan fisik.

Contoh:

- Valve actuator membuka/menutup/modulasi valve.
- Damper actuator mengatur posisi damper.
- Motor starter/VFD menerima perintah sesuai desain.
- Electric actuator pada perangkat tertentu.

Actuator dapat memiliki feedback position atau status. Command “open” tidak otomatis membuktikan valve benar-benar terbuka; feedback atau verifikasi fisik yang disyaratkan tetap perlu diperiksa.

### 4.5 HMI dan Operator Workstation

HMI (Human-Machine Interface) adalah antarmuka untuk melihat status, alarm, trend, dan—bila diizinkan—memberi command.

Contoh informasi pada HMI:

- Graphic mimic.
- Equipment status.
- Alarm summary.
- Trend chart.
- Point detail.
- Communication status.
- Event log.

Tampilan HMI harus jelas, konsisten dengan tag, dan menampilkan informasi yang diperlukan operator.

### 4.6 Gateway

Gateway menghubungkan perangkat atau jaringan yang menggunakan protokol berbeda. Gateway dapat melakukan protocol conversion dan pemetaan data.

Gateway bukan sekadar kabel penghubung. Konfigurasi register, object, scaling, unit, byte order, polling, timeout, dan mapping dapat memengaruhi kebenaran data.

---

## 5. Jenis Point dan Sinyal

Dalam BMS/EPMS, setiap data atau fungsi yang dipantau/dikendalikan sering disebut **point**.

### 5.1 Analog Input (AI)

Input berupa nilai kontinu, misalnya:

- Temperature: 24.5 °C.
- Relative humidity: 50%.
- Pressure: 250 kPa.
- Flow: 12 L/s.
- Current: 125 A.

Nilai analog perlu memiliki engineering unit, range, scaling, dan alarm limit yang benar.

### 5.2 Digital Input (DI)

Input berupa status diskrit, misalnya:

- Pump Run / Stop.
- Breaker Open / Closed.
- Filter Dirty / Normal.
- Leak Alarm / Normal.
- Common Fault / Healthy.

Perhatikan bahwa istilah status dan normal state dapat berbeda menurut perangkat. Verifikasi definisi contact dan point description.

### 5.3 Analog Output (AO)

Output kontinu untuk mengatur nilai, misalnya:

- Valve position command 0–100%.
- Damper position command.
- Speed reference ke VFD, bila dirancang.

Output command harus dibedakan dari feedback aktual.

### 5.4 Digital Output (DO)

Output diskrit, misalnya:

- Start/stop command.
- Enable/disable command.
- Open/close command.

DO dapat memiliki konsekuensi fisik. Pengujian output hanya dilakukan berdasarkan approved procedure dan otorisasi.

### 5.5 Command, Status, dan Feedback

| Istilah | Makna | Contoh |
|---|---|---|
| Command | Perintah yang dikirim sistem | Start pump |
| Status | Kondisi yang dilaporkan perangkat | Pump running |
| Feedback | Konfirmasi kondisi aktual/posisi | Valve position feedback 75% |
| Alarm | Kondisi yang memerlukan perhatian | Pump fail |
| Setpoint | Nilai target kontrol | Supply air temperature setpoint |
| Actual value | Nilai yang terukur | Supply air temperature 22 °C |

Contoh: HMI menampilkan command valve 80%, tetapi feedback position 0%. Ini merupakan indikasi ketidaksesuaian yang harus ditelusuri sesuai prosedur—bukan alasan untuk memaksa actuator secara manual.

---

## 6. Analog Signal dan Digital Signal

### 6.1 4–20 mA

Sinyal 4–20 mA umum digunakan untuk membawa nilai pengukuran analog. Secara konsep:

- 4 mA merepresentasikan batas bawah range yang dikonfigurasi.
- 20 mA merepresentasikan batas atas range yang dikonfigurasi.
- Nilai di antara keduanya merepresentasikan nilai antara sesuai scaling.

Contoh ilustratif: jika transmitter memiliki range 0–100 °C, maka 12 mA secara linear merepresentasikan sekitar 50 °C. Contoh ini hanya untuk memahami konsep; konfigurasi aktual harus diverifikasi.

### 6.2 0–10 V

Sinyal tegangan 0–10 V dapat digunakan untuk input/output analog sesuai spesifikasi perangkat. Panjang kabel, noise, grounding, dan karakteristik input perlu diperhatikan oleh personel yang kompeten.

### 6.3 Digital Contact

Digital contact dapat menggunakan status open/closed untuk merepresentasikan kondisi. Perlu diketahui apakah sistem menggunakan normally open (NO), normally closed (NC), dry contact, atau konfigurasi lain.

**Penting:** NO/NC secara fisik tidak otomatis berarti normal/alarm. Definisi logika harus dibaca dari wiring diagram, I/O list, dan point description.

---

## 7. Communication Protocol

Protokol komunikasi menetapkan bagaimana perangkat bertukar data.

### 7.1 BACnet

BACnet banyak digunakan dalam building automation. Protokol ini mendukung pertukaran informasi antarperangkat building automation melalui object dan service yang ditentukan.

Istilah yang mungkin dijumpai:

- BACnet/IP.
- BACnet MS/TP.
- Device instance.
- Object identifier.
- Present value.
- Binary/analog object.

### 7.2 Modbus

Modbus umum digunakan pada perangkat industri dan electrical monitoring.

Varian yang sering dijumpai:

- Modbus RTU, biasanya melalui serial communication.
- Modbus TCP, melalui Ethernet/IP.

Informasi perangkat dapat dipetakan melalui register atau data address. Perlu verifikasi register map, data type, scaling, signed/unsigned, word order, dan unit.

### 7.3 SNMP

SNMP (Simple Network Management Protocol) digunakan untuk monitoring perangkat jaringan dan beberapa perangkat infrastruktur.

Contoh perangkat yang dapat menyediakan data SNMP:

- Network switch.
- Router.
- Server.
- UPS atau perangkat lain jika mendukung.

Data dapat diambil melalui OID sesuai MIB/perangkat. Versi dan konfigurasi keamanan harus mengikuti kebijakan IT/OT proyek.

### 7.4 Hardwired I/O

Sebagian status atau command dikirim melalui kabel langsung antara perangkat dan controller. Hardwired point dapat digunakan ketika diperlukan interface langsung atau sesuai desain.

### 7.5 Perbandingan Singkat

| Metode | Media umum | Contoh penggunaan | Hal yang perlu diverifikasi |
|---|---|---|---|
| BACnet/IP | Ethernet/IP | HVAC/BMS device | Device/object mapping, network, unit |
| BACnet MS/TP | Serial bus | Field controller | Baud rate, MAC address, wiring/topology |
| Modbus RTU | Serial | Meter, controller | Address, baud/parity, register map |
| Modbus TCP | Ethernet/IP | Meter, UPS, controller | IP, unit ID, register map |
| SNMP | IP network | Network device, UPS | Version, credentials/security, OID/MIB |
| Hardwired I/O | Copper wiring | Status/command | Terminal, polarity, contact logic, I/O mapping |

Protokol yang digunakan harus berasal dari approved network architecture, device submittal, dan integration schedule.

---

## 8. Alarm, Event, Trend, dan Historian

### 8.1 Alarm

Alarm memberi tahu operator bahwa kondisi tertentu memerlukan perhatian.

Contoh:

- High temperature.
- Low pressure.
- Pump fail.
- UPS on battery.
- Generator common alarm.
- Leak detected.
- Communication failure.

Alarm sebaiknya memiliki informasi yang membantu operator memahami apa yang terjadi, lokasi/tag, prioritas, waktu, dan instruksi respons yang telah disetujui.

### 8.2 Alarm Priority

Proyek dapat mengelompokkan alarm berdasarkan prioritas, misalnya critical, high, medium, dan low. Arti serta respons tiap prioritas harus didefinisikan dalam alarm philosophy atau dokumen proyek.

Jangan menyimpulkan prioritas hanya dari warna pada graphic. Periksa alarm list dan prosedur operasi.

### 8.3 Event

Event adalah catatan perubahan atau kejadian pada sistem, misalnya:

- Equipment changed state.
- Operator login/logout.
- Command issued.
- Communication restored.
- Alarm acknowledged.

Event tidak selalu berarti kondisi abnormal; event dapat menjadi jejak aktivitas sistem.

### 8.4 Trend dan Historian

Trend menyimpan atau menampilkan perubahan nilai terhadap waktu. Historian menyimpan data historis untuk analisis.

Contoh trend:

- Chilled-water supply/return temperature.
- Room temperature.
- Pump differential pressure.
- Electrical load.
- UPS output load.
- Generator parameters.

Trend dapat membantu melihat pola, fluktuasi, respons kontrol, dan kejadian sebelum/sesudah alarm.

### 8.5 Alarm Acknowledgement vs Reset

- **Acknowledge:** operator mengakui bahwa alarm telah dilihat.
- **Reset:** mengembalikan status alarm setelah penyebabnya selesai dan sesuai prosedur.

Acknowledge tidak berarti masalah sudah selesai. Reset tidak boleh dilakukan untuk menyembunyikan kondisi yang belum diverifikasi.

---

## 9. Sequence of Operation (SOO)

Sequence of Operation menjelaskan urutan dan logika kerja sistem dalam kondisi normal maupun kondisi tertentu.

Contoh konseptual: duty/standby pump.

1. Controller membaca status dan permissive yang ditentukan.
2. Sistem memilih pompa duty berdasarkan logika yang disetujui.
3. Command start diberikan sesuai sequence.
4. Controller menerima run feedback.
5. Jika kondisi fail terdeteksi, logika dapat meminta pompa standby mengambil alih sesuai desain.
6. Alarm dan event dicatat.
7. Operator memantau kondisi dan melakukan respons berdasarkan SOP.

Urutan di atas hanya ilustrasi konsep. Delay, permissive, interlock, fail criteria, auto-changeover, dan reset logic wajib mengikuti sequence proyek.

### 9.1 Permissive

Permissive adalah kondisi yang harus terpenuhi sebelum suatu operasi diizinkan.

Contoh konseptual:

- Control power available.
- No active trip.
- Valve/flow condition satisfied, jika disyaratkan.
- Equipment available.

### 9.2 Interlock

Interlock mencegah atau membatasi tindakan tertentu ketika kondisi yang ditetapkan belum terpenuhi atau kondisi berbahaya terdeteksi.

Contoh konseptual:

- Mencegah operasi equipment dalam kondisi tertentu.
- Menghentikan sequence ketika protective condition aktif.
- Mencegah dua kondisi operasi yang saling bertentangan.

Interlock dapat berada pada controller lokal, PLC, protection system, atau sistem lain. Jangan mengasumsikan semua interlock berada di BMS.

### 9.3 Fail-Safe dan Fail Position

Pada kondisi kehilangan power atau signal, perangkat dapat dirancang menuju posisi tertentu, mempertahankan posisi terakhir, atau menjalankan perilaku lain. Istilah fail-open, fail-closed, dan fail-in-place harus diverifikasi dari actuator datasheet dan design documents.

Jangan menebak posisi aman tanpa memahami hazard analysis dan design intent.

---

## 10. Integrasi BMS dan EPMS dengan Sistem MEP

### 10.1 Integrasi dengan Electrical

Contoh point monitoring:

- Breaker status.
- Power meter readings.
- UPS status and alarms.
- Generator status.
- Fuel system status.
- Electrical room temperature.

BMS/EPMS dapat menerima status dari perangkat listrik. Proteksi listrik tetap dijalankan oleh perangkat proteksi yang dirancang untuk fungsi tersebut.

### 10.2 Integrasi dengan Mechanical/HVAC

Contoh point:

- Chiller run status dan alarm.
- CHW supply/return temperature.
- Pump run status dan differential pressure.
- CRAH fan status.
- Cooling unit temperature/humidity.
- Control valve command dan feedback.
- Cooling tower status.

### 10.3 Integrasi dengan Plumbing/Water System

Contoh point:

- Tank level.
- Pump status.
- Water pressure.
- Sump high-level alarm.
- Leak detection.
- Water treatment package alarm.

### 10.4 Integrasi dengan Fire Alarm dan Fire Protection

Fire alarm system merupakan sistem keselamatan khusus. BMS dapat menerima status atau alarm untuk monitoring, tetapi BMS tidak boleh dianggap sebagai pengganti fire alarm control panel atau sistem proteksi kebakaran.

Interface, cause-and-effect, prioritas sinyal, dan tanggung jawab harus ditentukan dalam dokumen proyek serta peraturan yang berlaku.

### 10.5 Integrasi dengan IT/Network

Sistem BMS/EPMS dapat bergantung pada jaringan Ethernet, server, switch, firewall, time synchronization, dan layanan pendukung. Gangguan network dapat mengakibatkan hilangnya monitoring atau komunikasi, walaupun controller lokal mungkin tetap menjalankan sequence mandiri—hal ini harus diverifikasi dari desain.

---

## 11. Redundancy dan Resilience pada BMS/EPMS

Sistem monitoring juga dapat dirancang dengan redundansi untuk meningkatkan availability.

Contoh konsep:

- Redundant server.
- Redundant network path.
- Redundant power supply.
- Redundant controller atau communication path.
- Local control tetap berjalan ketika supervisory server tidak tersedia, jika memang dirancang demikian.

### 11.1 Pertanyaan Penting

- Apa yang terjadi jika BMS server down?
- Apakah controller lokal tetap mengontrol equipment?
- Apakah alarm tetap tersedia secara lokal?
- Apakah data historis disimpan atau ada data gap?
- Apakah network path memiliki redundancy?
- Bagaimana sistem pulih setelah komunikasi kembali?

Jawaban harus diambil dari system architecture, functional design, control narrative, dan test procedure proyek.

---

## 12. Cybersecurity dan Segregasi OT

BMS dan EPMS termasuk bagian dari lingkungan operational technology (OT) ketika digunakan untuk memonitor atau mengendalikan proses fisik. Gangguan pada sistem tersebut dapat memengaruhi operasi fasilitas.

Prinsip umum yang relevan:

- Pisahkan jaringan sesuai arsitektur dan kebijakan proyek.
- Batasi akses berdasarkan role dan kebutuhan.
- Gunakan autentikasi yang sesuai.
- Kelola akun dan kredensial secara aman.
- Catat aktivitas operator dan perubahan konfigurasi.
- Terapkan proses backup dan recovery.
- Kendalikan remote access.
- Lakukan patching dan perubahan hanya melalui change management.
- Jangan menghubungkan perangkat tidak dikenal ke jaringan OT.
- Koordinasikan pekerjaan IT/OT dengan pemilik sistem.

Commissioning Technician tidak boleh melakukan scanning, penetration testing, perubahan firewall, atau perubahan konfigurasi jaringan OT tanpa otorisasi tertulis dan prosedur yang disetujui. Pengujian keamanan harus memiliki scope, window, risk assessment, dan pihak penanggung jawab yang jelas.

---

## 13. Dokumen yang Perlu Dikenali

| Dokumen | Kegunaan |
|---|---|
| BMS/EPMS Architecture Diagram | Memahami layer, server, network, controller, dan integrasi |
| Network Topology | Mengetahui koneksi jaringan dan segmentasi |
| Point List | Daftar point monitoring/control, tag, tipe, unit, dan deskripsi |
| I/O Schedule | Daftar input/output controller dan terminal terkait |
| Control Narrative | Menjelaskan tujuan dan filosofi kontrol |
| Sequence of Operation (SOO) | Menjelaskan urutan operasi sistem |
| Cause-and-Effect Matrix | Memetakan kondisi pemicu dan respons yang dirancang |
| Alarm List | Daftar alarm, prioritas, deskripsi, dan respons |
| Graphic/HMI List | Daftar tampilan graphic dan kebutuhan operator |
| Communication/Integration Schedule | Daftar perangkat, protokol, interface, dan data yang ditukar |
| Register Map / Object List | Mapping data pada protokol komunikasi |
| Functional Design Specification | Menjelaskan fungsi sistem secara rinci |
| FAT/SAT/FPT/IST Procedure | Metode pengujian sesuai tahapan proyek |
| Backup & Restore Procedure | Proses backup dan pemulihan sesuai otorisasi |
| O&M Manual | Informasi operasi dan pemeliharaan |

### 13.1 Point List: Contoh Ilustratif

| Point Tag | Equipment | Point Type | Description | Unit |
|---|---|---|---|---|
| CH-01-RUN | Chiller 01 | DI | Chiller run status | Status |
| CH-01-ALM | Chiller 01 | DI | Common alarm | Status |
| CHWST-01 | CHW Header | AI | CHW supply temperature | °C |
| PMP-01-RUN | CHW Pump 01 | DI | Pump run feedback | Status |
| PMP-01-CMD | CHW Pump 01 | DO | Pump start command | Status |
| VLV-01-CMD | CHW Valve 01 | AO | Valve position command | % |
| VLV-01-FBK | CHW Valve 01 | AI | Valve position feedback | % |
| LEAK-Z01 | Leak Detection | DI | Zone 01 leak alarm | Status |
| UPS-01-KW | UPS 01 | AI/Network | UPS output active power | kW |

Tag di atas hanya contoh pembelajaran, bukan tag standar universal. Gunakan tag convention proyek.

---

## 14. Commissioning BMS/EPMS: Apa yang Diverifikasi?

Pembagian tahap FAT, SAT, Cx3, Cx4, dan Cx5 berbeda antarproyek. Jangan menetapkan test hanya berdasarkan nama tahap; gunakan Commissioning Plan dan ITP.

### 14.1 Document Review

Pastikan dokumen yang digunakan:

- Revisi dan statusnya benar.
- Tag konsisten antar-drawing dan point list.
- Unit, range, alarm limit, dan deskripsi point tersedia.
- Control narrative dan SOO telah disetujui.
- Interface dan responsibility boundary jelas.

### 14.2 Point-to-Point Verification

Point-to-point check bertujuan memverifikasi bahwa point di lapangan terbaca atau terkendali dengan benar pada controller/HMI sesuai desain.

Contoh aspek verifikasi:

- Identitas sensor/perangkat.
- Terminal atau communication mapping sesuai dokumen.
- Nilai terbaca dan engineering unit benar.
- Status DI sesuai kondisi yang diuji.
- Command/feedback dibedakan.
- Alarm dan deskripsi point sesuai.

Pengujian command output harus dilakukan oleh personel berwenang dengan kontrol risiko yang sesuai karena dapat menggerakkan equipment.

### 14.3 Sensor Calibration / Verification

Verifikasi sensor dapat melibatkan pembandingan dengan alat referensi yang sesuai. Metode, toleransi, range, dan status kalibrasi alat mengikuti spesifikasi dan prosedur yang disetujui.

Commissioning Technician mencatat bukti dan hasil sesuai form; adjustment dilakukan oleh pihak yang berwenang.

### 14.4 Alarm Verification

Periksa apakah:

- Alarm muncul saat kondisi test yang disetujui terjadi.
- Tag dan deskripsi alarm benar.
- Prioritas sesuai alarm list.
- Timestamp dan event log berfungsi.
- Acknowledgement dan reset mengikuti filosofi yang ditentukan.
- Alarm kembali normal setelah kondisi dipulihkan.

### 14.5 Trend Verification

Periksa:

- Point yang diminta benar-benar masuk ke trend.
- Engineering unit dan skala benar.
- Interval sampling sesuai kebutuhan desain.
- Timestamp/time synchronization benar.
- Data tidak menunjukkan gap yang tidak dijelaskan.
- Trend dapat digunakan untuk analisis sesuai kebutuhan operasi.

### 14.6 Communication Verification

Verifikasi komunikasi dapat mencakup:

- Device online/offline.
- Network path dan port yang disetujui.
- Protocol mapping.
- Register/object mapping.
- Unit, scaling, data type, dan byte/word order.
- Timeout dan communication failure alarm.

Perubahan konfigurasi network atau perangkat hanya dilakukan oleh pihak IT/OT yang berwenang.

### 14.7 Functional Performance Test

FPT memverifikasi fungsi sistem terhadap SOO. Contohnya, sequence duty/standby pump diuji menggunakan skenario yang disetujui. Hasil yang dinilai mencakup command, status, feedback, alarm, timing, dan respons sesuai acceptance criteria.

### 14.8 Integrated Systems Test

IST memverifikasi respons beberapa sistem yang saling berinteraksi pada skenario terencana. Contohnya, respons fasilitas ketika kehilangan sumber listrik atau gangguan cooling tertentu. Simulasi hanya dilakukan melalui approved IST procedure dengan risk assessment dan otorisasi yang tepat.

---

## 15. Contoh Skenario Integrasi

### Skenario 1 — Chilled-Water Pump Failure

**Tujuan pembelajaran:** memahami aliran informasi dan respons kontrol.

```text
[PUMP DUTY FAULT]
       |
       v
[LOCAL CONTROLLER / BMS INPUT]
       |
       v
[SEQUENCE LOGIC - AS DESIGNED]
       |
       +----> [STANDBY PUMP COMMAND] (jika dirancang)
       |
       +----> [ALARM / EVENT]
       |
       v
[OPERATOR MONITORING]
```

Hal yang perlu diverifikasi berdasarkan SOO:

- Sinyal fault yang menjadi pemicu.
- Logika changeover.
- Permissive pompa standby.
- Run feedback.
- Alarm/event.
- Kondisi akhir dan status sistem.

### Skenario 2 — High Temperature di Data Hall

**Tujuan pembelajaran:** memahami hubungan sensor, controller, cooling equipment, dan alarm.

```text
[ROOM TEMPERATURE SENSOR]
             |
             v
      [BMS CONTROLLER]
             |
      +------+------+
      |             |
      v             v
 [TREND DATA]   [HIGH TEMP ALARM]
      |
      v
[OPERATOR / APPROVED CONTROL RESPONSE]
```

Respons kontrol otomatis hanya berlaku bila tercantum pada sequence yang disetujui. Alarm tidak otomatis berarti BMS boleh mengubah semua equipment.

### Skenario 3 — Leak Detection Alarm

**Tujuan pembelajaran:** memahami integrasi sensor dan monitoring.

```text
[LEAK SENSOR ZONE]
        |
        v
[LEAK CONTROLLER]
        |
        v
[BMS ALARM + EVENT]
        |
        v
[OPERATOR RESPONSE PER SOP]
```

Jika desain memiliki automatic isolation, fungsi tersebut harus diverifikasi secara terpisah berdasarkan cause-and-effect dan prosedur yang disetujui.

### Skenario 4 — Utility Power Failure

**Tujuan pembelajaran:** memahami data EPMS dan koordinasi sistem listrik.

```text
[UTILITY / SWITCHGEAR EVENT]
             |
             v
       [EPMS MONITORING]
             |
       +-----+------+
       |            |
       v            v
 [EVENT LOG]   [OPERATOR VIEW]
       |
       v
[GENERATOR / UPS STATUS MONITORING]
```

Urutan transfer sumber listrik dan proteksi dijalankan oleh sistem listrik yang dirancang untuk fungsi tersebut. EPMS menampilkan informasi sesuai interface; tampilan EPMS bukan pengganti perangkat proteksi atau prosedur switching.

---

## 16. Checklist Pembelajaran Commissioning

Checklist ini bersifat contoh pembelajaran. Gunakan checklist resmi proyek untuk aktivitas aktual.

### A. Document and Design Review

- [ ] BMS/EPMS architecture tersedia dan approved.
- [ ] Network topology dan interface boundary jelas.
- [ ] Point list dan I/O schedule tersedia.
- [ ] Control narrative dan SOO tersedia.
- [ ] Cause-and-effect matrix tersedia jika diperlukan.
- [ ] Alarm list dan alarm priority tersedia.
- [ ] Tag convention konsisten.
- [ ] Revisi dokumen telah diverifikasi.

### B. Field Device

- [ ] Device tag sesuai drawing/point list.
- [ ] Lokasi dan orientasi sesuai desain.
- [ ] Sensor/transmitter sesuai datasheet.
- [ ] Actuator dan linkage terpasang sesuai detail.
- [ ] Wiring/communication connection telah diperiksa pihak terkait.
- [ ] Label dan identifikasi tersedia.
- [ ] Status kalibrasi atau verification record tersedia bila disyaratkan.

### C. HMI / BMS / EPMS

- [ ] Point tampil pada graphic yang benar.
- [ ] Tag, deskripsi, dan engineering unit benar.
- [ ] Nilai/status sesuai hasil verifikasi.
- [ ] Command dan feedback ditampilkan terpisah bila diperlukan.
- [ ] Alarm text dan priority sesuai alarm list.
- [ ] Timestamp dan event log berfungsi.
- [ ] Trend point dan interval sesuai kebutuhan.
- [ ] Communication failure dapat terdeteksi sesuai desain.

### D. Integrated Function

- [ ] Skenario test memiliki approved procedure.
- [ ] Risk assessment dan permit telah disetujui.
- [ ] Stakeholder dan operator terkait hadir.
- [ ] Prasyarat dan kondisi awal diverifikasi.
- [ ] Hasil dibandingkan dengan SOO/cause-and-effect.
- [ ] Alarm, event, command, dan feedback dicatat.
- [ ] Sistem dipulihkan ke kondisi yang ditentukan.
- [ ] Deficiency dan retest dicatat.

---

## 17. Contoh Format Pencatatan Point Test

| Field | Contoh Isi |
|---|---|
| Project | Nama proyek |
| System | BMS / EPMS |
| Equipment Tag | PMP-01 |
| Point Tag | PMP-01-RUN |
| Point Type | DI |
| Description | Pump run feedback |
| Expected Result | Sesuai approved point list/procedure |
| Actual Result | Diisi saat test |
| Test Instrument | Jika digunakan, tulis ID dan status kalibrasi |
| Date/Time | Waktu aktual |
| Result | PASS / FAIL / HOLD / N/A |
| Evidence | Foto, trend, screenshot, test record |
| Witness | Nama/role sesuai form proyek |
| Remarks | Catatan dan deficiency reference |

Jangan mengisi expected result dengan asumsi. Ambil dari dokumen yang disetujui.

---

## 18. Kesalahan Umum yang Harus Dihindari

1. Menganggap BMS dan EPMS adalah sistem yang sama.
2. Menganggap semua point BMS merupakan command.
3. Menganggap command yang terkirim membuktikan equipment benar-benar bergerak.
4. Menganggap status DI selalu memiliki logika NO/NC yang sama.
5. Mengabaikan engineering unit dan scaling.
6. Menganggap komunikasi online berarti data pasti benar.
7. Menganggap acknowledge alarm sama dengan menyelesaikan masalah.
8. Menganggap semua interlock berada di BMS.
9. Mengubah setpoint, logic, register, atau network setting tanpa otorisasi.
10. Menguji output yang dapat menggerakkan equipment tanpa approved procedure.
11. Menganggap EPMS menggantikan protection relay atau prosedur switching.
12. Menganggap fire alarm system dapat digantikan oleh BMS.
13. Mengabaikan time synchronization dan kualitas timestamp.
14. Menganggap kehilangan server selalu menghentikan local control—atau sebaliknya—tanpa memeriksa desain.

---

## 19. Ringkasan Modul

- BMS memonitor dan dapat mengendalikan sistem gedung/fasilitas sesuai desain.
- EPMS memonitor parameter dan status sistem tenaga listrik.
- Sistem lokal seperti PLC, DDC, UPS controller, generator controller, dan protection relay memiliki fungsi khusus.
- Sensor, transmitter, controller, actuator, gateway, server, dan HMI membentuk rantai monitoring/kontrol.
- AI, DI, AO, dan DO memiliki karakteristik yang berbeda.
- Command, status, feedback, alarm, setpoint, dan actual value tidak boleh disamakan.
- BACnet, Modbus, SNMP, dan hardwired I/O adalah metode interface yang dapat digunakan sesuai desain.
- Alarm, event, trend, dan historian mendukung monitoring serta analisis.
- SOO, permissive, interlock, dan fail position harus dipahami dari dokumen resmi.
- Integrasi BMS/EPMS dengan MEP perlu diverifikasi melalui point test dan functional test yang disetujui.
- OT cybersecurity, access control, network segregation, dan change management penting untuk keandalan fasilitas.
- Commissioning Technician harus bekerja sesuai dokumen, prosedur, kompetensi, dan batas kewenangan.

---

## 20. Latihan Soal

### Bagian A — Pilihan Ganda

**1. Apa fokus utama BMS?**

A. Mengelola payroll  
B. Monitoring dan kontrol sistem gedung/fasilitas sesuai desain  
C. Menggantikan seluruh protection relay  
D. Mengelola database pelanggan

**2. Apa fokus utama EPMS?**

A. Monitoring distribusi dan parameter tenaga listrik  
B. Mengatur toilet  
C. Mengendalikan akses pengunjung saja  
D. Mengukur kualitas udara luar saja

**3. Contoh Analog Input (AI) adalah:**

A. Pump run status  
B. Breaker open/closed  
C. Temperature reading  
D. Start command

**4. Contoh Digital Output (DO) adalah:**

A. Temperature value  
B. Pump start command  
C. Pressure reading  
D. Humidity value

**5. Apa fungsi actuator?**

A. Mengubah sinyal kontrol menjadi tindakan fisik  
B. Menyimpan dokumen  
C. Mengukur konsumsi energi secara langsung  
D. Menyediakan backup server

**6. Protokol yang umum digunakan pada building automation adalah:**

A. BACnet  
B. SMTP saja  
C. FTP saja  
D. POP3

**7. Apa fungsi trend?**

A. Menghapus alarm  
B. Menampilkan perubahan nilai terhadap waktu  
C. Mengubah wiring  
D. Mengganti controller

**8. Apa arti acknowledge alarm?**

A. Penyebab alarm pasti telah diperbaiki  
B. Operator mengakui bahwa alarm telah dilihat  
C. Alarm otomatis tidak akan muncul lagi  
D. Equipment sudah dinyatakan aman

**9. Dokumen yang menjelaskan urutan operasi sistem adalah:**

A. Sequence of Operation  
B. Purchase Order  
C. Attendance Sheet  
D. Delivery Note

**10. Mengapa point-to-point check dilakukan?**

A. Memastikan point lapangan dipetakan dan ditampilkan dengan benar sesuai desain  
B. Mengubah seluruh konfigurasi network  
C. Menghapus semua alarm  
D. Mengganti sensor tanpa prosedur

### Bagian B — Pertanyaan Uraian

1. Jelaskan perbedaan BMS dan EPMS.
2. Jelaskan hubungan sensor, transmitter, controller, actuator, dan HMI.
3. Apa perbedaan AI, DI, AO, dan DO? Berikan masing-masing satu contoh.
4. Jelaskan perbedaan command, status, dan feedback.
5. Apa fungsi gateway dalam integrasi sistem?
6. Jelaskan perbedaan alarm, event, dan trend.
7. Apa perbedaan permissive dan interlock?
8. Mengapa EPMS tidak boleh dianggap sebagai pengganti protection relay?
9. Apa saja yang perlu diverifikasi pada point-to-point test?
10. Mengapa perubahan konfigurasi BMS/EPMS memerlukan otorisasi dan change management?

### Bagian C — Studi Kasus

**Kasus A — Command dan Feedback Tidak Sama**  
HMI menampilkan valve command 90%, tetapi feedback position 10%. Jelaskan data apa yang perlu dikumpulkan dan bagaimana discrepancy harus dieskalasikan.

**Kasus B — Communication Failure**  
Sebuah power meter tidak memperbarui nilai pada EPMS. Sebutkan kemungkinan kategori penyebab yang perlu diperiksa oleh tim berwenang dan bukti yang perlu dicatat.

**Kasus C — Alarm High Temperature**  
BMS menunjukkan high temperature pada data hall. Jelaskan bagaimana operator/commissioning team menelusuri alarm berdasarkan tag, trend, status cooling equipment, dan prosedur respons.

**Kasus D — Alarm Di-acknowledge tetapi Tetap Aktif**  
Operator telah acknowledge alarm pump fault, tetapi kondisi fault masih ada. Jelaskan mengapa acknowledge bukan berarti fault selesai dan apa yang harus dilakukan.

**Kasus E — Kehilangan BMS Server**  
BMS server tidak dapat diakses. Apakah seluruh equipment otomatis berhenti? Jelaskan mengapa jawabannya harus ditentukan dari arsitektur dan filosofi local control proyek.

---

## 21. Kunci Jawaban Pilihan Ganda

1. B  
2. A  
3. C  
4. B  
5. A  
6. A  
7. B  
8. B  
9. A  
10. A

Pertanyaan uraian dan studi kasus dinilai berdasarkan ketepatan konsep, kemampuan membedakan monitoring dan control, pemahaman dokumen, keselamatan, serta ketepatan eskalasi.

---

## 22. Glosarium

| Istilah | Arti |
|---|---|
| BMS | Building Management System |
| EPMS | Electrical Power Monitoring System |
| DCIM | Data Center Infrastructure Management |
| OT | Operational Technology |
| HMI | Human-Machine Interface |
| PLC | Programmable Logic Controller |
| DDC | Direct Digital Controller |
| Sensor | Perangkat pendeteksi kondisi fisik |
| Transmitter | Perangkat yang mengubah hasil pengukuran menjadi sinyal |
| Actuator | Perangkat yang menghasilkan gerakan/tindakan dari sinyal kontrol |
| Gateway | Perangkat penghubung/konversi komunikasi |
| AI | Analog Input |
| DI | Digital Input |
| AO | Analog Output |
| DO | Digital Output |
| Setpoint | Nilai target kontrol |
| Feedback | Sinyal konfirmasi kondisi/posisi |
| Alarm | Pemberitahuan kondisi yang memerlukan perhatian |
| Event | Catatan kejadian/perubahan status |
| Trend | Data perubahan nilai terhadap waktu |
| Historian | Penyimpanan data historis |
| SOO | Sequence of Operation |
| Permissive | Kondisi prasyarat agar operasi diizinkan |
| Interlock | Logika pembatas/pencegah operasi tertentu |
| BACnet | Protokol komunikasi building automation |
| Modbus | Protokol komunikasi perangkat industri |
| SNMP | Simple Network Management Protocol |
| Point-to-point test | Verifikasi hubungan point lapangan dengan sistem monitoring/kontrol |
| Cause-and-effect | Pemetaan kondisi pemicu dan respons sistem |
| OT network | Jaringan untuk sistem operasional/otomasi |
| Change management | Proses pengendalian perubahan |

---

## 23. Referensi dan Dokumen untuk Dipelajari

Gunakan edisi dan dokumen yang berlaku untuk proyek:

1. Approved BMS/EPMS Functional Design Specification.
2. BMS/EPMS Architecture Diagram dan Network Topology.
3. Point List, I/O Schedule, Alarm List, dan Communication Schedule.
4. Control Narrative, Sequence of Operation, dan Cause-and-Effect Matrix.
5. Controller, sensor, actuator, meter, UPS, generator, dan gateway OEM manuals.
6. Approved FAT, SAT, point-to-point, FPT, dan IST procedures.
7. ASHRAE guidance terkait building automation dan HVAC controls.
8. BACnet protocol resources dari BACnet International/ASHRAE.
9. Modbus specifications dari Modbus Organization.
10. SNMP standards dari IETF.
11. IEC 62443 series untuk konsep cybersecurity industrial automation and control systems, jika ditetapkan relevan oleh proyek.
12. Project OT cybersecurity policy, access control policy, dan change management procedure.

**Catatan:** Penyebutan protokol dan standar tidak berarti semuanya digunakan atau diwajibkan pada setiap proyek. Applicability, versi, dan konfigurasi ditentukan oleh desain, kontrak, spesifikasi, kebijakan keamanan, dan peraturan yang berlaku.

---

## 24. Penutup

BMS dan EPMS memberi operator visibilitas terhadap kondisi fasilitas dan membantu menjalankan fungsi kontrol yang telah dirancang. Keduanya menghubungkan banyak perangkat, protokol, data, dan sistem MEP. Karena itu, commissioning tidak cukup hanya memastikan graphic tampil di workstation. Setiap point harus benar, satuan dan scaling harus tepat, alarm harus memiliki makna, command harus dibedakan dari feedback, dan sequence harus bekerja sesuai dokumen yang disetujui.

Pegangan utama Commissioning Technician adalah: **verifikasi berdasarkan dokumen, pahami fungsi setiap point, jangan mengubah konfigurasi tanpa otorisasi, dokumentasikan bukti, dan selalu utamakan keselamatan serta keandalan fasilitas.**
