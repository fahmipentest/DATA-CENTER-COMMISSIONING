[04_CX2_CONTROLS_INSTRUMENTATION_INSTALLATION_VERIFICATION.md](https://github.com/user-attachments/files/37012564/04_CX2_CONTROLS_INSTRUMENTATION_INSTALLATION_VERIFICATION.md)
# Cx2 Controls & Instrumentation — Installation Verification

## 1. Pendahuluan
Cx2 Controls & Instrumentation memverifikasi pemasangan control panel, controller, sensor, actuator, instrument, kabel kontrol, network interface, dan komponen lapangan terhadap approved design dan OEM requirements. Cx2 dalam repository ini berarti Installation Verification.

## 2. Arsitektur konseptual
```mermaid
flowchart TD
 F[Field Sensors / Switches] --> C[DDC / PLC]
 A[Actuators / Valves / Dampers] <--> C
 C --> N[Control Network]
 N --> B[BMS / Supervisory Platform]
 M[Electrical Meters / Interfaces] --> E[EPMS]
 E --> N
 B --> O[Operator Workstation]
```
Arsitektur aktual dapat memiliki network/platform terpisah. Jangan mengasumsikan semua BMS/EPMS menggunakan protokol atau desain yang sama.

## 3. Tujuan
Memastikan tag/model sesuai; lokasi/orientasi/mounting/akses benar; cable, conduit, gland, label, termination identification dan segregation sesuai; network/interface terpasang sesuai approved architecture; deficiency terdokumentasi.

## 4. Dokumen
| Dokumen | Kegunaan |
|---|---|
| Controls architecture/network diagram | Controller dan network |
| Approved panel drawings | Layout panel/terminal |
| Instrument index | Tag, tipe, lokasi |
| I/O list / point list | Input-output/point |
| Loop diagrams | Hubungan instrument/controller |
| Cable schedule | Identitas/rute kabel |
| Termination drawings | Tujuan terminasi |
| Sensor/actuator datasheets | Model/pemasangan |
| BMS/EPMS integration drawings | Interface |
| Approved ITP/checklist/OEM manual | Inspeksi/persyaratan |

## 5. Proses verifikasi

### 5.1 Persiapan
Tentukan sistem, panel, controller, dan instrument tag; review revisi instrument index, I/O list, loop diagram, panel drawing, network architecture, dan ITP; koordinasikan akses.

### 5.2 Panel dan controller
Periksa panel tag/model/enclosure/lokasi, mounting/anchorage/level/clearance, pintu dan enclosure condition, gland plate/cable entry, label panel/controller/terminal, segregation, akses operasi dan maintenance, serta kesesuaian panel arrangement. Jangan membuka panel berpotensi bertegangan tanpa izin dan prosedur.

### 5.3 Sensor dan field instrument
Periksa tag/tipe terhadap instrument index; lokasi/orientasi; bracket/support; akses inspeksi/kalibrasi/penggantian; perlindungan terhadap benturan, panas, kelembapan; process connection/impulse tubing bila relevan; label dan persyaratan OEM. Contoh: temperature, humidity, pressure, differential pressure, flow, level, leak detection, smoke, dan status switch.

### 5.4 Actuator, valve, dan damper
Periksa actuator tag/model, mounting, mechanical coupling, posisi terhadap drawing, manual override bila ada, cable/conduit entry, label, clearance, dan ruang gerak. Pemeriksaan fisik tidak membuktikan actuator bergerak atau mencapai commanded position; itu perlu functional test.

### 5.5 Cable, conduit, termination
Periksa routing/support, segregation power-control-instrumentation-communication, cable/core tag, gland/sealing/conduit, terminal identification, perlindungan dari tepi tajam/panas/air/kerusakan mekanis, dan firestop penetrasi sesuai approved detail. Jangan mengubah kabel/terminal tanpa otorisasi.

### 5.6 Network dan interface
Periksa lokasi controller/switch/gateway/converter, cable route dan label, port/connection identification, physical protection, segregation, dan access control. Pemeriksaan fisik bukan bukti komunikasi, addressing, point mapping, alarm, atau trend berfungsi.

## 6. Pengujian terpisah
Cable continuity/insulation checks, loop checks, sensor calibration, actuator stroke/function test, point-to-point verification, network communication test, alarm/trend/graphics verification, dan BMS/EPMS integration test mengikuti ITP/prosedur. Jangan mengubah konfigurasi aktif tanpa persetujuan.

## 7. Peran Commissioning Technician
Review dokumen; walkdown; cocokkan instrument tag dengan index; periksa panel, mounting, cable route, label, dan interface; catat evidence/deficiency; koordinasi lintas disiplin; re-inspection setelah koreksi. Jangan mengubah logic, IP, password, setpoint, alarm setting, atau wiring tanpa kewenangan.

## 8. Tools
Approved drawing, I/O list, instrument index, loop diagram, checklist, camera, flashlight, measuring tape, label reference, dan PPE. Calibrator, loop tester, multimeter, network tester digunakan personel kompeten sesuai prosedur dan status kalibrasi/validasi.

## 9. Acceptance criteria
Gunakan approved instrument index, panel drawings, I/O list, loop diagrams, network architecture, OEM manuals, ITP, dan project specifications. Jangan menetapkan sendiri toleransi sensor, setpoint, response time, atau parameter network.

## 10. Common deficiencies
| Temuan | Dampak | Tindak lanjut |
|---|---|---|
| Instrument tag tidak cocok | Salah identifikasi point | Verifikasi index |
| Sensor salah lokasi/orientasi | Pembacaan tidak representatif | Review layout/OEM |
| Panel clearance kurang | Maintenance sulit | Koreksi obstruction |
| Cable tidak berlabel | Traceability buruk | Lengkapi label |
| Gland/sealing tidak sesuai | Debu/air dapat masuk | Koreksi enclosure entry |
| Cable segregation tidak sesuai | Potensi interference | Review routing |
| Actuator coupling tidak sesuai | Gerak mekanis terganggu | Review vendor detail |
| Network port tidak teridentifikasi | Troubleshooting sulit | Lengkapi label/dokumen |
| Point list tidak sesuai kondisi | Risiko integrasi salah | Update via document control |

## 11. Contoh checklist
**Ilustrasi pembelajaran — bukan checklist resmi proyek.**
| No. | Item | Referensi | Status | Evidence |
|---:|---|---|---|---|
| 1 | Panel/controller tag dan model sesuai | Panel drawing/submittal | Open/Pass/Fail | |
| 2 | Panel mounting dan clearance sesuai | Layout/OEM | | |
| 3 | Instrument tag/lokasi sesuai | Instrument index | | |
| 4 | Sensor mounting/orientation diperiksa | OEM drawing | | |
| 5 | Actuator mounting/coupling diperiksa | Vendor drawing | | |
| 6 | Cable route/segregation sesuai | Routing drawing | | |
| 7 | Cable/terminal identification ada | Schedule | | |
| 8 | Network interface equipment sesuai | Architecture | | |
| 9 | Penetration/sealing diperiksa | Approved detail | | |
| 10 | Deficiency direkam | Workflow | | |

**Contoh deficiency:** Tag TS-DH-014 di Data Hall berbeda dari instrument index. Dokumentasikan tag aktual/lokasi/foto, buat deficiency, eskalasi ke Controls Engineer/supervisor, jangan mengubah wiring atau point mapping sendiri, lalu re-inspect setelah koreksi disetujui.

## 12. Safety dan security
Jangan membuka panel tanpa izin dan kondisi aman. Terapkan LOTO bila diperlukan. Waspadai listrik, moving actuator, area panas/dingin, dan pekerjaan di ketinggian. Jangan menghubungkan laptop/perangkat tidak disetujui ke control network. Jangan mengubah IP, password, logic, setpoint, atau konfigurasi tanpa persetujuan. Patuhi OT/IT security dan access control.

## 13. Studi kasus
Sensor differential pressure sudah terpasang, tetapi tag berbeda dari instrument index dan kabel sudah masuk controller. Catat tag/lokasi/controller, cocokkan instrument index/loop diagram/drawing, foto kondisi, buat deficiency, eskalasi, jangan mengubah kabel atau mapping sendiri, lalu re-inspect setelah identitas diselesaikan.

## 14. Knowledge assessment
1. Fungsi instrument index?
2. Apakah pemasangan sensor benar membuktikan akurasi?
3. Mengapa cable segregation diperiksa?
4. Bedakan inspeksi fisik network dengan communication test.
5. Mengapa logic tidak boleh diubah tanpa persetujuan?

**Jawaban:** (1) Identitas/data instrument. (2) Tidak, perlu kalibrasi/verifikasi. (3) Memenuhi desain dan mengurangi gangguan. (4) Satu memeriksa instalasi fisik, satu membuktikan komunikasi. (5) Perubahan dapat memengaruhi operasi, keselamatan, dan integritas sistem.

## 15. Glossary
BMS: Building Management System; EPMS: Electrical Power Monitoring System; DDC: Direct Digital Controller; PLC: Programmable Logic Controller; I/O: Input/Output; instrument index: daftar identitas instrument; loop diagram: hubungan instrument-kabel-terminal-controller; actuator: perangkat penggerak; point-to-point test: verifikasi koneksi point sesuai prosedur; OT: Operational Technology.
