# Cx1 — ELECTRICAL FACTORY VERIFICATION / FAT
## Materi Teknis Factory Verification untuk Peralatan Electrical Data Center

> **Batas penggunaan:** Materi ini merupakan panduan belajar dan referensi konseptual. Ini bukan FAT procedure, switching instruction, energization procedure, atau pengganti dokumen OEM/proyek. Scope dan metode FAT harus ditentukan oleh kontrak, approved submittal, spesifikasi, ITP, FAT procedure, standar yang diadopsi proyek, dan pihak yang berwenang.

---

## 1. Tujuan Pembelajaran

Setelah mempelajari materi ini, peserta diharapkan mampu:

1. Menjelaskan tujuan FAT peralatan Electrical.
2. Mengenali komponen utama peralatan listrik data center.
3. Memahami dokumen yang perlu ditinjau sebelum FAT.
4. Membedakan pemeriksaan visual, pemeriksaan konstruksi, verifikasi wiring, dan functional test.
5. Memahami jenis verifikasi yang mungkin tercantum dalam FAT untuk transformer, switchgear, UPS, battery, generator, ATS/STS, PDU, busway, dan MCC.
6. Mengetahui peran Commissioning Technician sebagai observer, witness, atau recorder.
7. Mencatat hasil aktual dan deficiency secara objektif.
8. Memahami batas kewenangan dan risiko keselamatan saat FAT.

## 2. Posisi FAT dalam Commissioning

FAT dilakukan di pabrik atau fasilitas vendor untuk memverifikasi aspek peralatan yang dapat diperiksa sebelum pengiriman. FAT dapat mencakup pemeriksaan konstruksi, dokumen, wiring, fungsi kontrol, alarm, interlock, dan pengujian kinerja tertentu apabila termasuk scope.

```text
DESIGN / PURCHASE REQUIREMENTS
              |
              v
APPROVED SUBMITTAL & DRAWINGS
              |
              v
FAT PROCEDURE + ITP
              |
              v
FACTORY READINESS
              |
              v
VISUAL / CONSTRUCTION INSPECTION
              |
              v
TESTS INCLUDED IN APPROVED SCOPE
              |
              v
RESULTS, DEFICIENCIES & REVIEW
              |
              v
RELEASE / CONDITIONAL RELEASE / HOLD
              |
              v
DELIVERY → SITE RECEIVING → INSTALLATION VERIFICATION
```

FAT bukan bukti bahwa:
- Peralatan tidak mengalami kerusakan selama transportasi.
- Instalasi di site sudah benar.
- Cable termination lapangan sudah benar.
- Grounding site sudah memenuhi persyaratan.
- Sistem terintegrasi di site sudah berfungsi.
- Seluruh skenario FPT atau IST sudah lulus.

## 3. Dokumen yang Perlu Ditinjau

| Dokumen | Tujuan peninjauan |
|---|---|
| Purchase specification / equipment specification | Memahami persyaratan pembelian |
| Approved technical submittal | Memastikan konfigurasi yang disetujui |
| Datasheet | Memeriksa rating dan karakteristik peralatan |
| General Arrangement (GA) | Memeriksa dimensi, layout, akses, dan arrangement |
| Schematic / wiring diagram | Memahami rangkaian daya dan kontrol |
| Single-Line Diagram (SLD) | Memahami hubungan sistem tenaga |
| Protection/control philosophy | Memahami fungsi proteksi dan kontrol sesuai scope |
| Approved FAT procedure | Mengetahui metode dan urutan pengujian yang disetujui |
| ITP | Mengetahui inspection, witness, review, dan hold point |
| OEM test records | Meninjau hasil pengujian pabrik yang dipersyaratkan |
| Applicable standards list | Mengetahui standar/edisi yang benar-benar diadopsi proyek |

**Pemeriksaan dokumen:** pastikan nomor dokumen, revisi, status approval, equipment tag, model, dan serial number konsisten. Jika dokumen saling bertentangan, jangan memilih sendiri; catat dan eskalasi melalui document control/engineering.

## 4. Alur Umum Pelaksanaan FAT

### 4.1 Sebelum FAT

- Konfirmasi equipment tag, model, rating, dan scope FAT.
- Periksa approved submittal dan drawing yang berlaku.
- Tinjau FAT procedure dan ITP.
- Ketahui witness/hold/review point.
- Pastikan test equipment dan kalibrasinya memenuhi persyaratan prosedur.
- Pastikan personel, fasilitas, safety briefing, dan akses tersedia.
- Pastikan batasan test dan kondisi yang tidak boleh disimulasikan telah jelas.

### 4.2 Saat FAT

- Ikuti agenda dan approved procedure.
- Catat identitas peralatan dan kondisi pengujian.
- Amati pemeriksaan konstruksi dan pengujian sesuai penugasan.
- Catat expected result dan actual result.
- Simpan bukti yang diizinkan.
- Catat deviation, abnormality, dan deficiency.
- Jangan meminta vendor melewati langkah atau mengubah hasil.

### 4.3 Setelah FAT

- Review kelengkapan test record.
- Pastikan seluruh temuan dicatat.
- Catat retest atau follow-up yang diperlukan.
- Pastikan hasil ditandatangani pihak sesuai prosedur.
- Ikuti keputusan release/hold/conditional release dari otoritas proyek.
- Pastikan dokumen final diserahkan dan dikendalikan revisinya.

---

# 5. TRANSFORMER — FACTORY VERIFICATION

## 5.1 Fungsi dan prinsip kerja

Transformer memindahkan energi listrik antara dua atau lebih rangkaian melalui induksi elektromagnetik, umumnya untuk menaikkan atau menurunkan tegangan AC. Pada data center, transformer dapat menjadi bagian dari distribusi MV/LV, tergantung arsitektur proyek.

```text
MV SUPPLY
    |
    v
[ PRIMARY WINDING ]
       ||
   MAGNETIC CORE
       ||
[ SECONDARY WINDING ]
    |
    v
LV DISTRIBUTION
```

## 5.2 Komponen utama

- Magnetic core.
- Primary winding.
- Secondary winding.
- Insulation system.
- Tank/enclosure.
- Cooling arrangement.
- Bushings/terminals.
- Tap changer, bila tersedia.
- Temperature indicators/sensors.
- Pressure-relief/protective devices sesuai desain.
- Nameplate.

## 5.3 Fokus pemeriksaan FAT

**A. Dokumen dan nameplate**
- Manufacturer, model, serial number.
- Rated power, primary/secondary voltage, frequency.
- Vector group.
- Impedance dan parameter lain sesuai datasheet.
- Cooling class/type.
- Applicable standard dan test reference.

**B. Visual dan konstruksi**
- Kondisi tank/enclosure dan finishing.
- Kondisi bushing/terminal.
- Identifikasi terminal dan phase marking.
- Accessories dan protective devices sesuai approved GA.
- Kebocoran atau kerusakan yang terlihat untuk tipe berisi cairan.
- Kesesuaian accessories dengan submittal.

**C. Factory electrical tests — sesuai scope**
Jenis pengujian yang dapat tercantum dalam standar/prosedur untuk tipe transformer tertentu:
- Winding resistance.
- Voltage ratio.
- Polarity/vector group verification.
- Impedance-related tests.
- Insulation-related tests.
- Applied/induced voltage withstand tests.
- No-load/load loss measurements.
- Temperature-rise atau special tests bila disyaratkan.

Daftar ini bukan berarti seluruh test berlaku untuk semua transformer. Jenis, metode, urutan, tegangan uji, dan acceptance limit ditentukan standar yang diadopsi, desain, OEM, dan FAT procedure.

**D. Functional/accessory verification**
- Temperature indication/alarm interface.
- Fan/pump control jika ada.
- Protective device indication.
- Alarm/trip contact interface sesuai approved schematic.

## 5.4 Peran Technician

- Cocokkan nameplate dengan datasheet.
- Periksa identitas dan serial number.
- Amati kondisi fisik dan accessories.
- Ikuti test procedure sebagai observer/witness sesuai penugasan.
- Catat hasil yang ditampilkan dan referensi test sheet.
- Pastikan deficiency didokumentasikan.
- Jangan mengoperasikan test set atau menyentuh terminal pengujian tanpa kompetensi dan otorisasi.

---

# 6. MV SWITCHGEAR — FACTORY VERIFICATION

## 6.1 Fungsi

MV switchgear mengendalikan, melindungi, mengisolasi, dan mendistribusikan tenaga listrik pada level tegangan menengah. Konfigurasi dapat menggunakan circuit breaker, disconnector/earthing switch, protection relay, instrument transformer, busbar, dan control circuit sesuai desain.

## 6.2 Komponen utama

- Metal-enclosed compartment/enclosure.
- Busbar.
- Circuit breaker.
- Disconnector/isolating arrangement, jika desain menggunakannya.
- Earthing switch.
- Current transformer (CT).
- Voltage transformer (VT) atau voltage sensor.
- Protection relay.
- Control and auxiliary circuit.
- Mechanical/electrical interlock.
- Cable compartment.
- Indication and metering.

## 6.3 Fokus FAT

**Konstruksi**
- Panel lineup, compartment, doors, barriers, shutters sesuai desain.
- Nameplate dan equipment identification.
- Busbar arrangement dan phase identification.
- Cable/termination compartment arrangement.
- Mechanical operation dan indication sesuai prosedur.

**Electrical/control verification**
- Wiring continuity sesuai test scope.
- Control circuit dan auxiliary supply verification.
- CT/VT circuit verification sesuai approved drawings.
- Relay configuration/documentation review.
- Indication, alarm, trip/close circuit verification sesuai approved test procedure.
- Interlock verification menggunakan metode pabrik yang disetujui.

**Routine/type/special tests**
Pengujian dapat mencakup power-frequency withstand, insulation-related checks, resistance measurements, mechanical operation, timing, protection relay secondary injection, atau pengujian lain sesuai desain dan standar yang diadopsi. Tidak semua test berlaku untuk setiap switchgear.

## 6.4 Hal yang diamati Technician

- Apakah panel dan cubicle sesuai GA.
- Apakah breaker dan accessories sesuai approved submittal.
- Apakah label dan phase identification konsisten.
- Apakah hasil test dicatat pada form yang benar.
- Apakah interlock diuji sesuai prosedur.
- Apakah temuan memiliki lokasi/compartment yang spesifik.

**Batas keselamatan:** Pengujian MV melibatkan energi berbahaya. Jangan melakukan racking, switching, interlock defeat, atau pengujian listrik tanpa personel berwenang, fasilitas aman, dan prosedur OEM/proyek.

---

# 7. LV SWITCHGEAR / MAIN DISTRIBUTION BOARD

## 7.1 Fungsi

LV switchgear menerima dan mendistribusikan tenaga listrik tegangan rendah ke feeder downstream. Peralatan dapat mencakup ACB/MCCB, busbar, metering, protection, control, dan monitoring.

## 7.2 Komponen

- Enclosure dan compartment.
- Main busbar dan distribution busbar.
- ACB/MCCB.
- Protection trip unit.
- Metering.
- CT.
- Control wiring.
- Auxiliary supply.
- Interlock.
- Terminal blocks.
- PE/grounding bar.

## 7.3 FAT focus

1. Kesesuaian arrangement dengan approved GA.
2. Rating dan model breaker terhadap approved schedule.
3. Busbar identification dan construction.
4. Clearance/barrier dan segregation sesuai desain.
5. Wiring dan terminal identification.
6. Mechanical operation dan indication.
7. Metering dan communication interface.
8. Protection trip unit configuration/documentation review.
9. Functional checks sesuai approved procedure.
10. Routine tests yang dipersyaratkan standar dan kontrak.

**Catatan:** Setting proteksi bukan angka yang boleh ditebak. Review dan perubahan setting hanya dilakukan pihak yang berwenang berdasarkan coordination study dan approved settings.

---

# 8. UPS — UNINTERRUPTIBLE POWER SUPPLY

## 8.1 Fungsi

UPS menyediakan suplai daya yang dikondisikan dan kontinuitas daya untuk beban kritis selama gangguan atau transisi sumber, sesuai desain sistem.

## 8.2 Arsitektur dasar

```text
NORMAL AC INPUT
      |
      v
 [ RECTIFIER ] ------> BATTERY SYSTEM
      |
      v
 [ DC LINK ]
      |
      v
 [ INVERTER ]
      |
      v
 CRITICAL LOAD OUTPUT

ALTERNATE / BYPASS SOURCE
      |
      v
 [ STATIC BYPASS ]
      |
      v
 CRITICAL LOAD OUTPUT

MAINTENANCE BYPASS:
Separate path/configuration according to manufacturer design.
```

Diagram ini bersifat konseptual. Topologi UPS, jalur bypass, isolasi, dan konfigurasi redundansi harus dilihat pada SLD dan OEM documentation.

## 8.3 Komponen utama

- Rectifier/charger.
- DC link.
- Inverter.
- Static bypass switch.
- Maintenance bypass arrangement.
- Battery interface.
- Control logic.
- Cooling system.
- Input/output protection.
- HMI and communication interface.

## 8.4 FAT focus

**Visual/documentation**
- Model, rating, topology, input/output configuration.
- Nameplate dan serial number.
- Cabinet construction dan access.
- Internal component identification.
- Approved schematic dan wiring diagram.
- Battery interface dan monitoring provision.

**Functional tests sesuai scope**
- Rectifier/charger functional verification.
- Inverter operation.
- Static bypass operation.
- Operating mode indication.
- Alarm/event generation.
- Metering and monitoring.
- Communication interface.
- Load-related test atau performance test jika dipersyaratkan.
- Battery-related tests sesuai OEM dan FAT scope.

**Hal yang harus diperhatikan**
- UPS test report harus mengidentifikasi konfigurasi dan test condition.
- Load bank test hanya dilakukan sesuai approved method, fasilitas, dan safety controls.
- Transfer/bypass tests dapat memengaruhi output; hanya dilakukan sesuai prosedur dan pengaturan test yang disetujui.
- FAT tidak menggantikan site integration test dengan generator, ATS, PDU, dan EPMS.

## 8.5 Peran Technician

- Memahami blok diagram UPS.
- Cocokkan rating/nameplate.
- Amati mode/status/alarm yang diuji.
- Catat test condition dan actual result.
- Pastikan setiap hasil merujuk pada test procedure.
- Catat deficiency tanpa menyimpulkan root cause sebelum investigasi.

---

# 9. BATTERY SYSTEM

## 9.1 Fungsi

Battery system menyimpan energi DC untuk mendukung UPS atau sistem DC lain sesuai desain. Teknologi dapat berupa VRLA, flooded lead-acid, nickel-based, lithium-ion, atau teknologi lain yang disetujui proyek.

## 9.2 Komponen dan informasi

- Battery cells/blocks/modules.
- Rack/cabinet.
- Intercell/intermodule connections.
- Battery monitoring system.
- DC protection/disconnect.
- Temperature monitoring.
- Ventilation/thermal management sesuai teknologi.
- Manufacturer labels and safety information.

## 9.3 FAT focus

- Battery chemistry/type dan model sesuai submittal.
- Capacity/rating documentation.
- Cell/module identification.
- Rack/cabinet construction.
- Terminal arrangement dan polarity marking.
- Monitoring capability.
- Protective device/interface.
- OEM factory test/certificate.
- Battery management system functional verification untuk teknologi yang menggunakannya.

Uji kapasitas/discharge, impedance/conductance, atau test lain hanya dilakukan bila tercantum dalam scope dan metode OEM/proyek. Jangan melakukan short-circuit test atau tindakan yang tidak tercantum dalam prosedur.

## 9.4 Safety

Risiko berbeda menurut chemistry. Potensi bahaya dapat mencakup DC arc, short circuit, chemical exposure, corrosive electrolyte, thermal event, dan berat mekanis. Ikuti SDS, OEM safety instructions, PPE, serta prosedur khusus battery technology.

---

# 10. GENERATOR SET

## 10.1 Fungsi

Generator set menyediakan sumber tenaga listrik alternatif/emergency sesuai desain data center. Umumnya terdiri dari engine, alternator, control system, cooling, lubrication, fuel, exhaust, starting system, dan protection.

## 10.2 Komponen utama

- Engine.
- Alternator.
- Governor/control system.
- AVR.
- Starting system.
- Fuel system.
- Lubrication system.
- Cooling system.
- Exhaust system.
- Generator breaker.
- Protection and metering.
- Battery charger/starting batteries.
- Acoustic enclosure, jika ada.

## 10.3 FAT focus

**Dokumen dan konstruksi**
- Rating, model, serial number.
- Engine/alternator datasheet.
- Fuel, cooling, exhaust arrangement.
- Control panel and protection.
- Accessories and enclosure.
- Approved wiring and interface drawings.

**Functional/performance verification sesuai scope**
- Engine start/stop functions.
- Control panel indications.
- Alarm and shutdown simulations yang diizinkan prosedur.
- Voltage/frequency regulation-related tests.
- Load test/performance test jika dipersyaratkan.
- Metering and communication.
- Generator breaker/control interface sesuai prosedur.

Jenis dan urutan pengujian mengikuti OEM, standar yang diadopsi, dan FAT procedure. Jangan melakukan simulasi shutdown/protection atau load test di luar test plan yang disetujui.

## 10.4 Catatan untuk data center

FAT generator tidak membuktikan:
- Fuel storage dan fuel transfer installation di site sudah benar.
- Exhaust installation di site sudah benar.
- Ventilation dan heat rejection ruang generator sudah memadai.
- Integrasi ATS/UPS/EPMS di site sudah benar.
- Site load acceptance telah terpenuhi.

---

# 11. ATS DAN STS

## 11.1 ATS — Automatic Transfer Switch

ATS memindahkan suplai beban antara sumber normal dan sumber alternatif berdasarkan logic dan kondisi yang dirancang.

FAT dapat memverifikasi:
- Enclosure dan switching device.
- Source sensing inputs.
- Controller configuration/documentation.
- Position indication.
- Electrical/mechanical interlocking.
- Transfer logic sesuai test scenario yang disetujui.
- Alarm, event, dan communication interface.

## 11.2 STS — Static Transfer Switch

STS menggunakan perangkat switching elektronik untuk transfer beban antara dua sumber yang memenuhi kondisi transfer sesuai desain.

FAT dapat mencakup:
- Input/output configuration.
- Source monitoring.
- Transfer logic.
- Status/alarm.
- Communication interface.
- Functional/performance tests sesuai OEM dan approved procedure.

Jangan menyamakan ATS dan STS. Karakteristik transfer, batas sumber, aplikasi, dan metode pengujiannya berbeda.

---

# 12. PDU, RPP, DAN BUSWAY

## 12.1 PDU / RPP

FAT focus:
- Enclosure, rating, busbar/distribution arrangement.
- Breaker schedule dan identification.
- Metering and monitoring.
- Internal wiring.
- Protective devices.
- Communication interface.
- Functional checks sesuai scope.

## 12.2 Busway / Busduct

FAT/document review focus:
- Rated current/voltage and short-circuit rating.
- Conductor and enclosure material.
- Joint design and accessories.
- Plug-in unit compatibility.
- IP/environmental classification sesuai spesifikasi.
- Temperature-rise/type-test documentation jika dipersyaratkan.
- Routine test records.
- Installation and jointing instructions.

FAT produk busway tidak membuktikan kualitas joint installation setelah dipasang di site. Pemeriksaan joint, torque record, continuity/insulation tests, dan inspeksi instalasi merupakan kegiatan site sesuai prosedur.

---

# 13. MCC DAN MOTOR CONTROL ASSEMBLY

MCC dapat digunakan untuk distribusi dan kontrol motor pada sistem mekanikal seperti pump, fan, dan cooling tower.

FAT focus:
- Enclosure and compartment arrangement.
- Feeder/starter type.
- Breaker/overload protection components.
- Control circuit.
- Local/remote selector and indication.
- Interlock/control logic sesuai schematic.
- Terminal and cable identification.
- Communication interface.
- Functional checks sesuai approved procedure.

---

## 14. Perbandingan Fokus FAT Antarperalatan

| Peralatan | Konstruksi | Electrical tests | Functional/control | Performance |
|---|---|---|---|---|
| Transformer | Ya | Sesuai standar/scope | Accessories/alarms jika ada | Loss/temperature/special tests jika disyaratkan |
| MV switchgear | Ya | Sesuai standar/scope | Breaker, relay, interlock sesuai prosedur | Sesuai scope |
| LV switchgear | Ya | Sesuai standar/scope | Breaker, metering, control | Sesuai scope |
| UPS | Ya | Sesuai OEM/scope | Operating modes, alarms, bypass | Load/performance jika disyaratkan |
| Battery | Ya | Sesuai teknologi/scope | Monitoring/BMS | Capacity test jika disyaratkan |
| Generator | Ya | Sesuai OEM/scope | Start/control/protection | Load/performance jika disyaratkan |
| ATS/STS | Ya | Sesuai desain/scope | Transfer logic/status | Sesuai OEM/scope |
| PDU/RPP | Ya | Sesuai scope | Metering/monitoring | Sesuai scope |
| Busway | Ya | Routine/type documentation | Plug-in interface jika relevan | Type/rise tests sesuai standar |
| MCC | Ya | Sesuai scope | Starter/control/interlock | Sesuai scope |

---

## 15. Contoh FAT Witness Record

**Learning example — bukan formulir resmi proyek.**

| Field | Contoh isi |
|---|---|
| Project | DC Project — contoh |
| Equipment | UPS-01 |
| Manufacturer | Diisi berdasarkan vendor |
| Model / Serial | Diisi berdasarkan nameplate |
| FAT Procedure | Nomor dokumen dan revisi yang disetujui |
| Test Item | Alarm indication verification |
| Expected Result | Mengacu pada approved FAT procedure |
| Actual Result | Catat hasil yang benar-benar diamati |
| Status | PASS / FAIL / HOLD / N/A sesuai definisi proyek |
| Evidence | Test sheet, event log, foto yang diizinkan |
| Witness | Nama dan peran sesuai prosedur |
| Remarks | Deviation/deficiency/reference |

### Contoh deficiency yang ditulis secara objektif

Kurang baik:
> UPS alarm tidak bagus.

Lebih baik:
> Pada FAT UPS tag UPS-01, test item yang dirujuk pada approved FAT procedure [nomor/revisi] menghasilkan indikasi alarm yang berbeda dari expected result yang tercantum pada test sheet. Actual indication, timestamp, dan bukti test record dicatat pada lampiran. Mohon vendor melakukan investigasi dan mengajukan tindakan sesuai proses proyek.

---

## 16. Status Hasil FAT

Gunakan status yang ditetapkan proyek. Contoh istilah yang sering digunakan:

- PASS: hasil memenuhi acceptance criteria.
- FAIL: hasil tidak memenuhi acceptance criteria.
- HOLD: test belum dapat diselesaikan atau menunggu prasyarat/keputusan.
- N/A: tidak berlaku, dengan alasan.
- OPEN: item/temuan belum ditutup, jika digunakan dalam register.

Jangan mengubah FAIL menjadi PASS hanya karena vendor menyatakan masalah telah diperbaiki. Perbaikan harus diverifikasi dan retest dilakukan bila dipersyaratkan.

## 17. Safety dan Batas Kewenangan

Risiko utama:
- Electric shock dan arc flash.
- Stored electrical energy.
- Rotating machinery.
- Battery chemical/thermal hazards.
- Fuel dan fire hazards.
- Noise dan hot surfaces.
- Test equipment hazards.
- Unexpected operation.

Prinsip:
1. Ikuti site/factory safety induction.
2. Pastikan scope dan role jelas.
3. Pahami risk assessment dan test boundary.
4. Gunakan PPE sesuai penilaian risiko.
5. Jangan menyentuh bagian bertegangan atau membuka enclosure tanpa otorisasi.
6. Jangan melakukan switching, racking, bypass, energization, atau perubahan protection setting tanpa kewenangan.
7. Jangan mengganggu interlock/protection.
8. Hentikan dan eskalasi jika kondisi tidak aman.
9. Ikuti prosedur emergency dan stop-work.

## 18. Checklist Pembelajaran FAT Electrical

- [ ] Equipment tag/model/serial number cocok.
- [ ] Approved datasheet dan submittal tersedia.
- [ ] GA dan schematic dengan revisi benar tersedia.
- [ ] FAT procedure dan ITP telah disetujui.
- [ ] Scope dan witness/hold point dipahami.
- [ ] Test instruments/records memenuhi persyaratan.
- [ ] Visual/construction inspection tercatat.
- [ ] Test dilakukan sesuai prosedur.
- [ ] Expected dan actual result dicatat.
- [ ] Deficiency dicatat dengan bukti.
- [ ] Retest/follow-up tercatat.
- [ ] FAT report ditinjau pihak berwenang.
- [ ] Release decision mengikuti prosedur proyek.

## 19. Latihan Soal

1. Mengapa FAT tidak membuktikan instalasi di site sudah benar?
2. Apa perbedaan fungsi transformer dan UPS dalam arsitektur distribusi data center?
3. Sebutkan komponen utama UPS dan jelaskan fungsi umumnya.
4. Mengapa vector group transformer perlu diverifikasi terhadap dokumen yang disetujui?
5. Apa perbedaan ATS dan STS secara umum?
6. Mengapa hasil FAT harus mencatat expected result dan actual result?
7. Apa yang harus dilakukan jika hasil test tidak sesuai acceptance criteria?
8. Mengapa Commissioning Technician tidak boleh mengubah protection setting atas inisiatif sendiri?

### Kunci jawaban ringkas

1. FAT memverifikasi aspek pabrik; transportasi, instalasi, koneksi lapangan, dan integrasi site belum dibuktikan.
2. Transformer mengubah level tegangan melalui induksi; UPS mendukung kontinuitas/kualitas suplai beban sesuai desain.
3. Rectifier, DC link, inverter, bypass, battery interface, control, protection, dan monitoring.
4. Vector group berhubungan dengan konfigurasi dan hubungan fasa; harus cocok dengan desain serta kebutuhan sistem.
5. ATS umumnya memakai switching mechanism elektromekanis/konvensional sesuai desain; STS menggunakan solid-state switching. Detail transfer mengikuti OEM.
6. Agar hasil dapat dibandingkan dengan persyaratan dan ditelusuri.
7. Catat FAIL/deficiency, eskalasi, tindak lanjut, dan retest sesuai prosedur.
8. Setting harus berdasarkan studi dan dokumen approved serta dilakukan personel berwenang.

## 20. Glosarium

| Istilah | Penjelasan |
|---|---|
| FAT | Factory Acceptance Test |
| SLD | Single-Line Diagram |
| GA | General Arrangement |
| CT | Current Transformer |
| VT | Voltage Transformer |
| ACB | Air Circuit Breaker |
| MCCB | Moulded Case Circuit Breaker |
| UPS | Uninterruptible Power Supply |
| ATS | Automatic Transfer Switch |
| STS | Static Transfer Switch |
| PDU | Power Distribution Unit |
| RPP | Remote Power Panel |
| MCC | Motor Control Center |
| AVR | Automatic Voltage Regulator |
| ITP | Inspection and Test Plan |
| OEM | Original Equipment Manufacturer |
| OPR | Owner's Project Requirements |
| BoD | Basis of Design |

## 21. Referensi

Prioritaskan dokumen proyek dan manual OEM. Referensi standar yang mungkin relevan, bergantung pada jenis peralatan dan edisi yang diadopsi proyek, antara lain keluarga IEC untuk power transformers, switchgear, UPS, low-voltage assemblies, rotating electrical machines, dan installation/testing; serta IEEE/NEMA bila secara kontraktual digunakan. Pastikan nomor, judul, dan edisi standar dari project standards register sebelum menggunakannya sebagai acceptance basis.
