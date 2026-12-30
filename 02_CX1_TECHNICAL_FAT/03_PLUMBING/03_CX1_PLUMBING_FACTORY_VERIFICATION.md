[03_CX1_PLUMBING_FACTORY_VERIFICATION.md](https://github.com/user-attachments/files/36990181/03_CX1_PLUMBING_FACTORY_VERIFICATION.md)
# Cx1 — PLUMBING FACTORY VERIFICATION / FAT
## Materi Teknis Factory Verification untuk Plumbing & Water Systems Data Center

> Materi ini adalah panduan pembelajaran. Pengujian tekanan, kebocoran, kualitas air, bahan kimia, dan peralatan bertekanan harus mengikuti design code, OEM procedure, approved FAT/ITP, regulasi, dan personel berwenang.

## 1. Tujuan Pembelajaran

Peserta diharapkan mampu:
- Memahami fungsi sistem Plumbing/Water dalam data center.
- Mengenali peralatan utama dan komponen package.
- Memahami dokumen dan pemeriksaan pabrik yang mungkin relevan.
- Membedakan pemeriksaan produk di pabrik dari pemeriksaan piping di site.
- Memahami jenis factory test record yang mungkin disyaratkan.
- Mencatat hasil, bukti, dan deficiency dengan benar.

## 2. Ruang Lingkup Plumbing & Water

Pada data center, sistem Plumbing/Water dapat meliputi:
- Domestic water.
- Chilled-water piping interface.
- Condenser-water piping interface.
- Water storage and transfer.
- Water treatment.
- Drainage and sump.
- Leak detection.
- Water monitoring and instrumentation.

Pembagian antara Plumbing dan Mechanical dapat berbeda antarproyek. Materi ini mengelompokkan water storage, water transfer, treatment, drainage, dan leak detection di bagian Plumbing; chilled-water plant dan HVAC equipment dibahas lebih mendalam di Mechanical.

## 3. Dokumen Sebelum FAT

| Dokumen | Kegunaan |
|---|---|
| Equipment datasheet | Rating, capacity, material, design condition |
| Approved submittal | Konfigurasi yang disetujui |
| GA drawing | Dimensi dan arrangement |
| P&ID | Jalur fluida, instrument, valve, interface |
| Valve schedule | Type, size, rating, material, tag |
| Line list | Identifikasi jalur dan design data |
| Control/wiring diagram | Instrumentation dan control interface |
| FAT procedure | Metode dan scope pengujian |
| ITP | Witness/hold/review point |
| OEM manual | Operasi, maintenance, safety |
| Material certificates | Bukti material jika dipersyaratkan |
| Pressure/leak test records | Bukti factory test sesuai scope |

## 4. WATER TANK

### 4.1 Fungsi

Water tank menyimpan air untuk kebutuhan sistem tertentu. Jenisnya dapat berupa domestic water tank, break tank, make-up water tank, atau tank lain sesuai desain.

### 4.2 Komponen

- Tank body/shell.
- Roof/cover.
- Inlet and outlet connections.
- Overflow.
- Drain.
- Vent.
- Access manhole.
- Level indicator/transmitter.
- High/low-level switch.
- Supports/base arrangement.
- Internal lining/coating jika digunakan.

### 4.3 FAT focus

Untuk tank yang dibuat di pabrik:
- Material dan construction documentation.
- Capacity/dimensions.
- Nozzle location and orientation.
- Access and maintenance features.
- Coating/lining documentation.
- Weld inspection/NDT records jika dipersyaratkan.
- Factory leak/pressure test bila desain dan prosedur mensyaratkan.
- Level instrument and alarm interface jika termasuk package.
- Certificates dan inspection dossier.

Tank yang dibuat di site mungkin tidak memiliki FAT package yang sama. Inspeksi fabrikasi dan pengujian site harus mengikuti ITP dan prosedur proyek.

## 5. WATER PUMP PACKAGE

### 5.1 Fungsi

Pump package memindahkan air dari satu titik ke titik lain. Package dapat terdiri dari satu atau beberapa pump, motor, baseframe, control panel, valve, instrument, dan accessories.

### 5.2 Komponen

- Pump and motor.
- Baseframe.
- Coupling and guard.
- Suction/discharge connections.
- Isolation/check valves jika termasuk package.
- Strainer jika termasuk scope.
- Pressure gauges/transmitters.
- Flow instrument jika disediakan.
- Control panel/VFD.
- Level/pressure control interface.

### 5.3 FAT focus

- Pump/motor model and rating.
- Materials and mechanical construction.
- Connection sizes and orientation.
- Baseframe and accessories.
- Factory performance test records sesuai scope.
- Motor electrical test documentation.
- Control panel and VFD functional checks.
- Duty/standby sequence demonstration bila termasuk package.
- Alarm and communication interface.
- Documentation and spare parts.

FAT package tidak membuktikan pipe routing, suction conditions, site alignment, water quality, system pressure, atau final operating point di lokasi.

## 6. EXPANSION TANK / PRESSURIZATION PACKAGE

### 6.1 Fungsi

Expansion tank mengakomodasi perubahan volume fluida akibat perubahan temperatur pada closed-loop system. Pressurization package dapat menjaga tekanan sistem sesuai desain.

### 6.2 Komponen

- Tank vessel.
- Bladder/diaphragm pada tipe tertentu.
- Gas pre-charge connection.
- Water connection.
- Pressure gauge/transmitter.
- Relief/protection arrangement sesuai desain.
- Control panel/pump pada pressurization package.

### 6.3 FAT focus

- Type, capacity, design pressure/temperature.
- Material and construction.
- Nameplate and certification.
- Connection arrangement.
- Pressure vessel documentation bila berlaku.
- Factory inspection/test records.
- Instrumentation and control package test jika disediakan.

Jangan menentukan atau mengubah pre-charge pressure atau pressure setting berdasarkan perkiraan. Ikuti design documentation, OEM procedure, dan personel berwenang.

## 7. WATER TREATMENT PACKAGE

### 7.1 Fungsi

Water treatment mengelola kualitas air untuk mengurangi masalah seperti scaling, corrosion, biological growth, suspended solids, atau kontaminan lain sesuai kebutuhan sistem.

Jenis proses dapat meliputi filtration, softening, chemical dosing, side-stream filtration, conductivity monitoring, atau proses lain sesuai desain.

### 7.2 Komponen

- Filter vessel.
- Pumps.
- Dosing pumps.
- Chemical storage/containment.
- Mixing equipment.
- Flow and pressure instruments.
- Conductivity/pH sensors jika digunakan.
- Controller and alarms.
- Sampling points.

### 7.3 FAT focus

- Package configuration.
- Materials and chemical compatibility documentation.
- Pump and motor datasheets.
- Filter vessel and media documentation.
- Instrument range and type.
- Control panel and sequence demonstration.
- Alarm and interlock demonstration sesuai scope.
- Factory test records.
- SDS dan chemical handling documentation.

FAT tidak membuktikan kualitas air sistem di site. Sampling, flushing, treatment commissioning, dan acceptance water quality dilakukan sesuai prosedur proyek.

## 8. VALVES

### 8.1 Jenis umum

- Gate valve.
- Globe valve.
- Ball valve.
- Butterfly valve.
- Check valve.
- Control valve.
- Pressure-reducing valve.
- Safety/relief valve, bila digunakan.

Pemilihan bergantung pada service, pressure/temperature rating, fluid, material, control requirements, dan design.

### 8.2 Komponen/informasi

- Body and trim material.
- Size and pressure class/rating.
- End connection.
- Flow direction.
- Stem/actuator.
- Position indicator.
- Tag/nameplate.
- Seat/seal materials.

### 8.3 FAT focus

- Type, size, rating, material.
- Nameplate and tag.
- Flow direction where applicable.
- Visual condition and construction.
- Shell/seat leakage test documentation sesuai standard dan procedure.
- Actuator functional test jika supplied.
- Position indication and feedback.
- Certificates and traceability.

Tidak semua valve memerlukan witness test individual. Sampling, test frequency, dan acceptance harus mengikuti ITP dan standard yang berlaku.

## 9. LEAK DETECTION SYSTEM

### 9.1 Fungsi

Leak detection system mendeteksi keberadaan air atau kebocoran pada lokasi yang dipantau dan memberikan alarm kepada controller/BMS sesuai desain.

### 9.2 Komponen

- Spot leak sensor atau sensing cable.
- Controller.
- Zone module.
- Relay/output.
- Communication interface.
- Power supply.
- Alarm indicator.
- Monitoring software/HMI bila termasuk package.

### 9.3 FAT focus

- Controller model and capacity.
- Sensor type and compatibility.
- Zone identification.
- Alarm indication.
- Relay output.
- Communication interface.
- Sensor detection demonstration menggunakan metode OEM yang disetujui.
- Fault/communication alarm jika termasuk scope.
- Configuration and documentation backup sesuai kebijakan.

FAT tidak membuktikan seluruh sensor terpasang pada lokasi benar di site. Sensor location, cable routing, zone mapping, BMS point mapping, dan site test perlu diverifikasi kemudian.

## 10. DRAINAGE / SUMP PACKAGE

### 10.1 Fungsi

Drainage mengalirkan air buangan atau air yang terkumpul menuju titik pembuangan yang dirancang. Sump pump mengeluarkan air dari sump pit ketika kondisi level mengharuskannya.

### 10.2 Komponen

- Sump pump.
- Sump pit/tank.
- Level switch/transmitter.
- Discharge piping.
- Check/isolation valve.
- Control panel.
- High-level alarm.
- Float switch atau sensor level.

### 10.3 FAT focus

- Pump and motor details.
- Construction/material.
- Level instrument type.
- Control panel.
- Start/stop and alarm demonstration sesuai prosedur.
- Duty/standby logic bila termasuk package.
- Factory performance documentation jika disyaratkan.
- Accessories and documentation.

Site drainage slope, floor drain, sump civil works, discharge routing, and final operation harus diverifikasi pada site.

## 11. PIPING MATERIALS, FITTINGS, DAN PREFABRICATED SPOOLS

FAT dapat berlaku untuk prefabricated spool atau material package, bukan untuk seluruh piping network yang baru dipasang di site.

Pemeriksaan dapat meliputi:
- Material grade/specification.
- Pipe schedule/thickness.
- Diameter and length.
- Fittings and flange rating.
- Weld procedure and welder qualification records jika dipersyaratkan.
- NDT records sesuai ITP.
- Coating/lining.
- Dimensional inspection.
- Material traceability.
- Marking and identification.

Hydrostatic/leak test untuk spool atau package harus mengikuti approved procedure dan code. Pengujian site setelah instalasi tetap diperlukan sesuai ITP.

## 12. Contoh FAT Record — Water Pump Package

**Learning example only.**

| Field | Isi |
|---|---|
| Equipment tag | WP-01 |
| Manufacturer/model | Sesuai nameplate |
| FAT procedure | Nomor dan revisi approved |
| Test item | Factory performance documentation review |
| Expected result | Sesuai datasheet/test acceptance criteria |
| Actual result | Nilai aktual dari vendor test sheet |
| Evidence | Certified test report |
| Status | Sesuai status proyek |
| Remarks | Deficiency ID bila ada |

Contoh deficiency:
> Pada review FAT dossier water pump package WP-01, dokumen test performance yang diserahkan belum mencantumkan identitas instrument yang digunakan sebagaimana dipersyaratkan oleh approved procedure. Item dicatat untuk klarifikasi vendor dan review ulang sebelum dossier dinyatakan lengkap.

## 13. Safety

Potensi bahaya:
- Stored pressure/pressurized fluid.
- Chemical exposure.
- Rotating pump.
- Electrical hazards.
- Confined space pada tank/pit.
- Slips and trips.
- Biological contamination.
- Heavy lifting.

Prinsip:
- Jangan membuka pressure boundary tanpa prosedur.
- Jangan memasuki tank/pit/confined space tanpa permit dan kontrol khusus.
- Ikuti SDS dan chemical handling rules.
- Jangan menjalankan pump tanpa kondisi operasi yang disetujui.
- Jangan melakukan leak/pressure test tanpa prosedur dan exclusion zone yang sesuai.
- Ikuti OEM, permit, risk assessment, dan PPE requirements.

## 14. Checklist Pembelajaran FAT Plumbing

- [ ] Tag/model/serial number cocok.
- [ ] Datasheet dan approved submittal tersedia.
- [ ] GA/P&ID dan connection details diperiksa.
- [ ] Material/certification records tersedia sesuai scope.
- [ ] FAT procedure dan ITP disetujui.
- [ ] Construction/visual inspection tercatat.
- [ ] Factory tests sesuai scope tersedia.
- [ ] Instrument/controls interface diperiksa.
- [ ] Expected/actual result tercatat.
- [ ] Deficiency dan follow-up dicatat.
- [ ] Final dossier direview.

## 15. Latihan Soal

1. Apa fungsi water tank dalam data center?
2. Mengapa FAT pump tidak membuktikan system flow di site?
3. Apa fungsi expansion tank pada closed-loop system?
4. Sebutkan beberapa jenis valve dan fungsi umumnya.
5. Apa saja komponen leak detection system?
6. Apa perbedaan factory test untuk package dengan site test piping?
7. Mengapa SDS penting pada water treatment?
8. Mengapa pekerjaan di sump pit/tank dapat memerlukan confined-space controls?

### Kunci jawaban ringkas

1. Menyimpan air untuk kebutuhan sistem sesuai desain.
2. Kondisi pipa, suction/discharge, system resistance, dan operating point di site belum diverifikasi.
3. Mengakomodasi perubahan volume fluida akibat perubahan temperatur.
4. Gate/isolation, globe/control, ball, butterfly, check, pressure-reducing, dan relief valve sesuai aplikasi.
5. Sensor, controller, zone, power, output/communication interface.
6. FAT memeriksa produk/package di pabrik; site test memverifikasi instalasi dan sistem terpasang.
7. SDS memberi informasi bahaya, penanganan, penyimpanan, dan respons paparan.
8. Ruang terbatas dapat memiliki bahaya atmosfer, akses/egress terbatas, dan risiko lain.

## 16. Glosarium

| Istilah | Penjelasan |
|---|---|
| P&ID | Piping and Instrumentation Diagram |
| Pump head | Energi per satuan berat fluida yang diberikan pump |
| Expansion tank | Tangki untuk mengakomodasi ekspansi volume fluida |
| Dosing pump | Pump untuk menginjeksikan bahan kimia |
| Conductivity | Kemampuan air menghantarkan listrik; dapat menjadi indikator kandungan ion terlarut |
| Sump | Area/tangki penampung air |
| Leak detection | Sistem deteksi kebocoran |
| Valve | Perangkat untuk mengisolasi, mengatur, atau mencegah aliran |
| FAT | Factory Acceptance Test |
| SDS | Safety Data Sheet |
| NDT | Non-Destructive Testing |

## 17. Referensi

Gunakan approved project specifications, piping material specifications, P&ID, OEM manuals, pressure equipment documentation, water treatment requirements, serta standar yang secara eksplisit diadopsi proyek. Pastikan klasifikasi dan edisi standar melalui project standards register.
