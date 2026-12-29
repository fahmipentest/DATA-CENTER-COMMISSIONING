[13_CX1_FACTORY_VERIFICATION_FAT.md](https://github.com/user-attachments/files/36975269/13_CX1_FACTORY_VERIFICATION_FAT.md)
# MODULE 13 — Cx1: FACTORY VERIFICATION & FACTORY ACCEPTANCE TEST (FAT)
## Teori, Persiapan, Witness, Dokumentasi, dan Peran Commissioning pada Tahap Pabrik

> **Jenis materi:** Teori Commissioning — Cx1  
> **Fokus:** Memahami tujuan factory verification, FAT, review dokumen vendor, test procedure, inspection, witness, deficiency, retest, dan handover evidence sebelum equipment dikirim ke lokasi proyek.
>
> **Catatan penting:** Dalam modul pembelajaran ini, Cx1 digunakan sebagai istilah untuk factory verification/FAT. Penamaan dan pembagian Cx1–Cx5 tidak universal. Sebagian proyek menggunakan istilah atau pemetaan berbeda. Commissioning Plan, kontrak, approved ITP, vendor quality plan, approved FAT procedure, dan arahan Cx Authority proyek adalah acuan yang berlaku.
>
> FAT tidak membuktikan bahwa equipment telah terpasang dengan benar di site, terhubung dengan sistem lain, atau telah memenuhi seluruh performa operasional pada kondisi aktual data center. Verifikasi tersebut memerlukan aktivitas lanjutan sesuai tahapan proyek.

---

## 1. Tujuan Pembelajaran

Setelah mempelajari modul ini, peserta diharapkan mampu:

1. Menjelaskan pengertian dan tujuan Cx1/factory verification.
2. Membedakan Factory Acceptance Test (FAT), Site Acceptance Test (SAT), installation inspection, FPT, dan IST.
3. Memahami alur umum FAT dari persiapan sampai laporan dan release equipment.
4. Mengenali dokumen yang perlu ditinjau sebelum FAT.
5. Memahami perbedaan inspection, document review, functional test, dan performance test.
6. Menjelaskan peran Owner, Vendor/OEM, Contractor, QA/QC, CxA, dan Commissioning Technician.
7. Memahami bagaimana witness point, hold point, dan review point digunakan dalam ITP.
8. Mengenali kategori temuan, deficiency, retest, dan close-out.
9. Mengetahui jenis bukti yang harus dikumpulkan dalam FAT dossier.
10. Memahami batas FAT: apa yang dapat dan tidak dapat disimpulkan dari hasil pengujian di pabrik.

---

## 2. Apa Itu Cx1 dan Factory Verification?

Factory verification adalah proses pemeriksaan dan pengujian equipment di fasilitas pabrikan sebelum equipment dikirim ke lokasi proyek. Salah satu bentuk aktivitasnya adalah FAT.

Tujuannya adalah memeriksa apakah equipment yang dibuat telah sesuai dengan persyaratan pembelian, approved submittal, spesifikasi teknis, drawing, standar yang berlaku, serta fungsi yang telah disepakati.

Contoh equipment Data Center yang dapat memiliki aktivitas factory verification/FAT:

### Electrical
- Medium Voltage (MV) switchgear.
- Low Voltage (LV) switchgear dan switchboard.
- Transformer.
- UPS dan battery system.
- Generator package.
- Busway/busduct.
- PDU atau RPP.
- Protection relay dan metering package.

### Mechanical
- Chiller.
- CRAH/CRAC atau packaged cooling unit.
- Pump package.
- Cooling tower package.
- Heat exchanger.
- Air handling equipment.
- Control panel untuk mechanical package.

### Plumbing / Water System
- Water treatment package.
- Booster pump package.
- Sump pump package.
- Tank package dengan instrumentasi.
- Valve package atau skid tertentu.

Tidak semua equipment harus menjalani FAT dengan format yang sama. Kebutuhan, cakupan, dan kedalaman test ditentukan oleh criticality, kontrak, spesifikasi, standar, vendor capability, dan Commissioning Plan.

---

## 3. Mengapa FAT Penting untuk Data Center?

Data center membutuhkan fasilitas yang stabil, dapat dipelihara, dan memenuhi design intent. Kegagalan equipment utama dapat memengaruhi ketersediaan listrik, pendinginan, dan operasional fasilitas.

FAT membantu menemukan masalah sebelum equipment dikirim dan dipasang. Memperbaiki masalah di pabrik sering kali lebih mudah daripada setelah equipment berada di site, terpasang, dan terintegrasi dengan sistem lain.

### 3.1 Tujuan FAT

- Memastikan equipment sesuai spesifikasi dan approved submittal.
- Memverifikasi identitas, model, rating, dan konfigurasi.
- Memeriksa workmanship dan kondisi fisik.
- Memverifikasi fungsi dasar dan kontrol sesuai prosedur.
- Memeriksa alarm, indication, interlock, dan interface yang termasuk dalam scope FAT.
- Memeriksa dokumen, sertifikat, dan hasil pengujian.
- Mengidentifikasi deficiency sebelum pengiriman.
- Menghasilkan bukti objektif untuk proses acceptance/release sesuai kontrak.

### 3.2 Manfaat FAT

| Manfaat | Penjelasan |
|---|---|
| Early defect detection | Menemukan ketidaksesuaian sebelum equipment tiba di site |
| Reduced rework | Mengurangi risiko pekerjaan perbaikan di lokasi |
| Design compliance | Membantu memverifikasi kesesuaian terhadap spesifikasi |
| Functional confidence | Memberi bukti fungsi yang diuji di pabrik |
| Documentation | Menyediakan test record dan evidence |
| Delivery readiness | Membantu proses keputusan release sesuai ketentuan kontrak |

### 3.3 Batas FAT

FAT tidak otomatis membuktikan:

- Instalasi equipment di site sudah benar.
- Foundation, alignment, piping, cable termination, dan grounding di site sudah benar.
- Equipment telah beroperasi pada kondisi lingkungan aktual.
- Semua interface dengan equipment lain telah berfungsi.
- Sistem redundant telah bekerja sesuai skenario fasilitas.
- Respons seluruh MEP telah teruji secara terintegrasi.
- Equipment pasti bebas masalah selama masa operasi.

Karena itu, FAT harus diikuti pemeriksaan dan pengujian lanjutan sesuai project commissioning strategy.

---

## 4. Perbedaan FAT, SAT, Installation Verification, FPT, dan IST

| Aktivitas | Lokasi/fokus umum | Tujuan utama |
|---|---|---|
| FAT | Pabrik/vendor | Memeriksa equipment sebelum pengiriman |
| SAT | Site | Memverifikasi equipment setelah tiba/terpasang sesuai cakupan SAT |
| Installation Verification | Site | Memeriksa kesesuaian instalasi terhadap dokumen |
| Pre-Commissioning / Startup | Site | Memeriksa kesiapan dan menjalankan aktivitas awal sesuai prosedur |
| FPT | Site atau kondisi test yang ditentukan | Memverifikasi fungsi dan performa equipment/sistem terhadap persyaratan |
| IST | Site | Memverifikasi interaksi beberapa sistem pada skenario terintegrasi |

Istilah dan urutan aktivitas dapat berbeda. Ada proyek yang menggabungkan sebagian SAT dengan installation verification atau pre-commissioning. Ikuti dokumen proyek.

### Contoh sederhana: UPS

1. Di pabrik: FAT dapat memeriksa konfigurasi, fungsi, alarm, parameter, dan pengujian yang disepakati.
2. Di site: SAT/installation verification memeriksa kondisi saat tiba, pemasangan, koneksi, dan kelengkapan sesuai scope.
3. Pre-commissioning/startup: pihak berwenang memeriksa kesiapan dan menjalankan prosedur startup.
4. FPT: fungsi UPS diuji sesuai skenario dan acceptance criteria.
5. IST: respons UPS sebagai bagian dari sistem listrik Data Center diuji bersama sistem terkait.

FAT UPS tidak menggantikan pemeriksaan instalasi dan pengujian integrasi di site.

---

## 5. Siapa yang Terlibat dalam FAT?

Tanggung jawab aktual ditentukan kontrak, ITP, vendor quality plan, dan project responsibility matrix.

| Pihak | Peran umum |
|---|---|
| Owner / Client | Menetapkan kebutuhan dan menerima evidence sesuai kontrak |
| Owner's Engineer / Consultant | Meninjau aspek teknis dan kesesuaian desain sesuai penugasan |
| Main Contractor / EPC | Mengkoordinasikan procurement, vendor, jadwal, dan project quality |
| Vendor / OEM | Menyediakan equipment, fasilitas test, personel, dokumen, dan pelaksanaan test |
| QA/QC | Memastikan proses inspeksi dan rekaman kualitas mengikuti ITP/quality plan |
| CxA / Commissioning Authority | Meninjau dan/atau menyaksikan aktivitas sesuai Commissioning Plan dan kewenangan |
| Commissioning Manager / Lead | Mengkoordinasikan strategi commissioning dan status readiness |
| Commissioning Engineer | Meninjau teknis, test procedure, hasil, dan deficiency sesuai scope |
| Commissioning Technician | Membantu pemeriksaan, witness, pencatatan data, evidence, dan pelaporan sesuai penugasan |

### 5.1 Peran Commissioning Technician

Commissioning Technician dapat diminta untuk:

- Membaca equipment datasheet dan approved submittal.
- Memahami test procedure sebelum witness.
- Mencocokkan nameplate dan equipment tag.
- Mengikuti inspeksi visual.
- Mengamati test sesuai scope dan kompetensi.
- Mencatat hasil pada form resmi.
- Mengambil foto evidence bila diizinkan.
- Mencatat discrepancy dan deficiency.
- Memastikan status retest dan dokumen close-out tercatat.
- Melaporkan kondisi tidak aman atau test yang menyimpang dari prosedur.

Technician tidak otomatis berwenang mengoperasikan test rig, mengubah relay setting, mengenergize equipment, membuka panel bertegangan, mengubah logic, atau menyatakan equipment accepted. Keputusan acceptance mengikuti otoritas proyek.

---

## 6. Dokumen yang Harus Dipahami Sebelum FAT

FAT yang baik dimulai dari review dokumen, bukan hanya datang ke pabrik dan melihat equipment.

### 6.1 Dokumen Desain dan Pengadaan

- Owner's Project Requirements (OPR), bila berlaku.
- Basis of Design (BoD), bila berlaku.
- Technical specification.
- Purchase order dan technical requisition.
- Approved vendor submittal.
- Datasheet.
- General arrangement drawing (GA).
- Schematic/wiring diagram.
- Single Line Diagram (SLD) untuk equipment listrik.
- P&ID untuk equipment piping/process.
- Equipment schedule.
- Approved deviation/technical clarification.

### 6.2 Dokumen Quality dan Test

- Inspection and Test Plan (ITP).
- Vendor Quality Plan.
- FAT procedure.
- Test checklist dan test form.
- Calibration certificate alat ukur.
- Type test/routine test certificate, jika disyaratkan.
- Material certificate, bila relevan.
- Inspection report.
- Non-Conformance Report (NCR), jika ada.
- Deficiency/punch list.
- Previous test record, jika ada.

### 6.3 Dokumen Operasi dan Handover

- Operation and Maintenance (O&M) manual.
- Installation manual.
- Maintenance recommendation.
- Spare parts list.
- Recommended consumables.
- Warranty document.
- Training material, bila termasuk scope.
- Packing, preservation, dan storage instruction.

### 6.4 Pemeriksaan Revisi Dokumen

Sebelum test, pastikan:

1. Nomor dokumen dan judul sesuai equipment.
2. Revisi yang digunakan adalah revisi yang disetujui/berlaku.
3. Status dokumen jelas.
4. Perubahan teknis telah melalui approval/change control.
5. FAT procedure merujuk ke persyaratan yang benar.
6. Perbedaan dokumen telah diklarifikasi melalui jalur resmi.

Jangan memakai drawing lama hanya karena tersedia di meja vendor.

---

## 7. ITP: Inspection and Test Plan

ITP adalah dokumen yang menjelaskan tahapan inspeksi/pengujian, karakteristik yang diperiksa, referensi, acceptance criteria, rekaman, serta keterlibatan pihak terkait.

ITP dapat menetapkan jenis titik pemeriksaan seperti:

- **Hold Point (H):** pekerjaan tidak boleh dilanjutkan melewati titik tersebut sebelum release/approval dari pihak yang ditetapkan.
- **Witness Point (W):** pihak yang ditunjuk diberi kesempatan untuk menyaksikan aktivitas sesuai aturan pemberitahuan dalam ITP.
- **Review Point (R):** dokumen atau hasil diperiksa oleh pihak yang ditentukan.
- **Surveillance (S):** pemantauan aktivitas secara berkala sesuai quality plan.

Penggunaan kode dan definisinya dapat berbeda antarproyek. Selalu baca legenda dan ketentuan ITP yang berlaku.

### Contoh tabel ITP ilustratif

| Tahap | Aktivitas | Referensi | Jenis titik | Record |
|---|---|---|---|---|
| 1 | Document review | Approved submittal | R | Document review record |
| 2 | Visual inspection | GA/specification | W | Inspection checklist |
| 3 | Nameplate verification | Datasheet/PO | W | Nameplate record |
| 4 | Functional test | Approved FAT procedure | W/H sesuai ITP | FAT test sheet |
| 5 | Final documentation review | Contract/ITP | R/H sesuai ITP | FAT dossier |

Tabel ini hanya contoh struktur, bukan ITP proyek yang siap digunakan.

---

## 8. Alur Umum FAT

Alur berikut adalah gambaran pembelajaran. Urutan aktual mengikuti vendor procedure, ITP, dan Commissioning Plan.

```text
[PROCUREMENT / EQUIPMENT SUBMITTAL APPROVAL]
                     |
                     v
          [FAT SCOPE & REQUIREMENTS]
                     |
                     v
          [FAT PROCEDURE REVIEW]
                     |
                     v
             [FAT READINESS]
                     |
                     v
          [FACTORY INSPECTION]
                     |
                     v
          [FUNCTIONAL / ROUTINE TEST]
                     |
                     v
          [RESULTS & EVIDENCE REVIEW]
                     |
              +------+------+
              |             |
              v             v
          [ACCEPTABLE]   [DEFICIENCY]
              |             |
              v             v
       [RECOMMEND RELEASE] [CORRECTIVE ACTION]
              |             |
              v             v
        [FAT REPORT]      [RETEST]
              |             |
              v             v
        [SHIPMENT /      [CLOSE-OUT]
         PRESERVATION]       |
                             v
                       [REASSESSMENT]
```

Keputusan shipment/release tidak selalu sama dengan FAT acceptance. Kontrak dapat menetapkan syarat tambahan, outstanding item, atau approval terpisah.

---

## 9. FAT Readiness Review

Sebelum FAT dilaksanakan, tim perlu memastikan kesiapan.

### 9.1 Kesiapan Dokumen

- Approved submittal tersedia.
- FAT procedure telah direview/disetujui sesuai proses.
- ITP dan witness/hold point dipahami.
- Acceptance criteria dapat ditelusuri ke spesifikasi/standar/OEM.
- Drawing dan test form menggunakan revisi yang benar.
- Daftar peserta dan tanggung jawab jelas.

### 9.2 Kesiapan Equipment

- Equipment selesai diproduksi sesuai status yang dinyatakan vendor.
- Equipment tag dan serial number tersedia.
- Akses inspeksi dan test aman.
- Komponen dan aksesori yang termasuk scope tersedia.
- Kondisi penyimpanan dan preservation sesuai.
- Deficiency produksi yang diketahui telah diinformasikan.

### 9.3 Kesiapan Test Facility

- Test bench dan sumber daya tersedia.
- Instrumentasi test sesuai kebutuhan.
- Sertifikat kalibrasi masih valid sesuai ketentuan.
- Kondisi keselamatan dan emergency arrangement tersedia.
- Test area dan exclusion zone ditetapkan bila diperlukan.
- Personel yang kompeten dan berwenang tersedia.

### 9.4 Kesiapan Tim

- Jadwal dan agenda FAT disepakati.
- Witness/hold point telah diberitahukan.
- Peserta memahami scope dan batas perannya.
- Jalur komunikasi dan eskalasi ditentukan.
- Mekanisme pencatatan deficiency disepakati.

Jika prasyarat penting belum terpenuhi, status dapat ditetapkan HOLD atau FAT dijadwalkan ulang sesuai proses proyek.

---

## 10. Jenis Pemeriksaan dan Pengujian di Pabrik

Tidak semua equipment menjalani test yang sama. Berikut kategori umum yang dapat muncul sesuai equipment dan scope.

### 10.1 Document Review

Memastikan dokumen equipment, rating, material, konfigurasi, sertifikat, dan test procedure sesuai persyaratan.

### 10.2 Visual and Workmanship Inspection

Pemeriksaan kondisi fisik, finishing, assembly, label, nameplate, enclosure, aksesori, dan workmanship sesuai spesifikasi.

Contoh pemeriksaan:

- Tidak ada kerusakan fisik yang terlihat.
- Identifikasi equipment dan komponen jelas.
- Nameplate sesuai approved data.
- Enclosure, door, gasket, dan cover sesuai desain.
- Terminal, gland plate, dan cable entry sesuai drawing.
- Komponen dan aksesori yang disyaratkan tersedia.
- Label bahaya dan identifikasi sesuai ketentuan.

### 10.3 Dimensional Inspection

Memeriksa dimensi dan arrangement terhadap GA drawing atau toleransi yang ditentukan. Metode ukur dan toleransi harus mengikuti dokumen yang berlaku.

### 10.4 Electrical Tests

Tergantung equipment, test dapat mencakup pemeriksaan wiring, continuity, insulation resistance, dielectric/withstand test, functional test, relay test, metering verification, atau routine test lain.

**Penting:** Jenis, urutan, tegangan test, batas penerimaan, metode discharge, isolasi komponen sensitif, dan keselamatan harus mengikuti prosedur OEM/standar/proyek. Modul ini tidak menetapkan nilai test atau instruksi pelaksanaan.

### 10.5 Mechanical Tests

Untuk equipment mekanikal, test yang mungkin termasuk pemeriksaan assembly, rotation verification sesuai prosedur, vibration/noise measurement, pressure/leak test, performance test, dan functional operation.

### 10.6 Controls and Instrumentation Tests

Dapat mencakup:

- Pemeriksaan control panel.
- Point verification.
- Alarm and indication.
- Sensor/transmitter verification.
- Actuator operation.
- Interlock/permissive test sesuai scope.
- Communication/interface test.

### 10.7 Performance Test

Performance test memeriksa parameter performa terhadap kriteria yang ditetapkan, misalnya kapasitas, flow, pressure, efficiency, temperature, atau electrical performance. Parameter dan kondisi test harus ditetapkan dalam dokumen yang disetujui.

---

## 11. Contoh Area FAT per Equipment

Bagian ini membantu peserta memahami jenis bukti yang mungkin diperiksa. Bukan daftar test wajib untuk setiap vendor.

### 11.1 MV/LV Switchgear

Area yang mungkin diperiksa:

- Equipment rating dan nameplate.
- Enclosure dan compartment.
- Busbar arrangement dan insulation barrier sesuai desain.
- Circuit breaker identification dan mechanical operation sesuai prosedur.
- Protection relay configuration dan test records.
- Metering and indication.
- Interlock dan auxiliary contact sesuai scope.
- Wiring dan schematic verification.
- Routine/type test documentation sesuai kontrak.

**Batas penting:** FAT switchgear tidak membuktikan kualitas instalasi kabel, termination, grounding, atau kondisi site. Pengujian listrik berbahaya hanya dilakukan oleh personel kompeten dengan test procedure dan kontrol keselamatan yang disetujui.

### 11.2 Transformer

Area yang mungkin diperiksa:

- Rating, vector group, impedance, dan nameplate.
- Winding/material data sesuai submittal.
- Accessories dan protection devices.
- Temperature indicator atau sensor.
- Cooling arrangement.
- Routine test certificate sesuai standar dan kontrak.
- Visual condition, terminal, enclosure, dan accessories.

### 11.3 UPS dan Battery System

Area yang mungkin diperiksa:

- UPS rating dan configuration.
- Rectifier, inverter, static bypass, dan maintenance bypass arrangement.
- Display, alarm, event, dan communication.
- Operating mode yang termasuk FAT scope.
- Battery type/configuration dan monitoring interface.
- Test record dan OEM documentation.

FAT tidak otomatis membuktikan autonomy baterai pada kondisi site kecuali test tersebut secara eksplisit dilakukan dan disepakati dalam FAT scope. Battery discharge test memiliki risiko dan harus mengikuti prosedur OEM/proyek.

### 11.4 Generator Package

Area yang mungkin diperiksa:

- Engine/alternator rating.
- Control panel dan instrumentation.
- Starting system.
- Cooling/lubrication/fuel package interface.
- Alarm, shutdown, dan protection functions.
- Load bank/performance test bila termasuk scope.
- Emission/noise documentation jika dipersyaratkan.

Test dengan bahan bakar, bagian berputar, panas, gas buang, dan beban listrik memerlukan kontrol keselamatan khusus dan personel berwenang.

### 11.5 Chiller

Area yang mungkin diperiksa:

- Model, capacity, refrigerant, dan rating.
- Compressor dan motor data.
- Control panel dan controller.
- Sensor, alarm, dan safety function.
- Water/refrigerant connection details.
- Factory performance test sesuai kondisi yang ditetapkan.
- Vibration/noise atau parameter lain jika disyaratkan.

Factory test condition tidak selalu sama dengan kondisi ambient dan water condition di site.

### 11.6 Pump Package

Area yang mungkin diperiksa:

- Model, material, rated flow/head.
- Motor rating.
- Seal, coupling, baseplate, dan accessories.
- Instrumentation.
- Performance curve/test record bila termasuk scope.
- Vibration/noise data sesuai prosedur.
- Control panel/VFD interface bila termasuk package.

### 11.7 CRAH/CRAC atau Cooling Unit

Area yang mungkin diperiksa:

- Unit configuration dan rating.
- Fan/motor.
- Filter dan coil.
- Control panel.
- Temperature/humidity sensor.
- Valve/actuator interface.
- Alarm dan communication.
- Airflow/capacity test bila termasuk scope.

### 11.8 Water Treatment Package

Area yang mungkin diperiksa:

- Skid arrangement.
- Pump, tank, filter, dosing equipment.
- Instrumentation dan control panel.
- Chemical compatibility documentation.
- Alarm/status interface.
- Package functional test sesuai scope.

Penanganan bahan kimia dan test dosing hanya dilakukan oleh personel terlatih sesuai SDS dan prosedur yang disetujui.

---

## 12. Menjalankan FAT sebagai Witness

Commissioning Technician yang ditugaskan sebagai witness harus memahami bahwa tugasnya bukan sekadar hadir atau mengambil foto. Ia harus tahu apa yang sedang dibuktikan, dokumen apa yang menjadi dasar, dan bagaimana hasil dicatat.

### 12.1 Sebelum Test

1. Konfirmasi equipment tag, model, serial number, dan scope.
2. Pastikan dokumen yang digunakan memiliki revisi yang benar.
3. Baca langkah dan acceptance criteria pada approved FAT procedure.
4. Pahami titik witness/hold yang berlaku.
5. Pastikan test instrument dan status kalibrasi tercatat.
6. Pahami batas keselamatan dan area yang tidak boleh dimasuki.
7. Pastikan form pencatatan tersedia.

### 12.2 Selama Test

- Ikuti urutan FAT procedure.
- Amati bahwa test yang dilakukan sesuai metode yang disetujui.
- Catat kondisi awal dan konfigurasi yang relevan.
- Catat pembacaan aktual, unit, waktu, dan identitas alat ukur bila form memintanya.
- Bandingkan hasil hanya dengan acceptance criteria yang disetujui.
- Catat setiap penyimpangan tanpa mengubah data.
- Ambil foto/screenshot hanya jika diizinkan dan sesuai aturan vendor/proyek.
- Segera eskalasi kondisi tidak aman atau test yang menyimpang.

### 12.3 Setelah Test

- Pastikan semua test item memiliki status.
- Periksa kelengkapan test record.
- Catat deficiency dan referensi bukti.
- Pastikan outstanding item diberi status dan owner.
- Tinjau kebutuhan retest.
- Pastikan laporan FAT ditandatangani pihak yang ditentukan.
- Catat rekomendasi atau status release sesuai otoritas proyek.

---

## 13. Deficiency, NCR, Punch List, dan Retest

Tidak semua temuan memiliki klasifikasi yang sama. Gunakan definisi proyek.

### 13.1 Deficiency

Deficiency adalah kondisi ketika hasil inspeksi/test tidak memenuhi persyaratan atau terdapat kekurangan yang perlu diselesaikan.

Contoh:
- Nameplate tidak sesuai approved submittal.
- Alarm yang diwajibkan tidak muncul.
- Label atau aksesori yang dipersyaratkan tidak tersedia.
- Dimensi tidak sesuai drawing.
- Hasil test di luar acceptance criteria.

### 13.2 NCR — Non-Conformance Report

NCR digunakan untuk mendokumentasikan ketidaksesuaian terhadap persyaratan yang berlaku. Proses NCR dapat mencakup containment, root cause, corrective action, approval, dan verification.

Tidak semua deficiency otomatis menjadi NCR. Klasifikasi mengikuti quality procedure proyek.

### 13.3 Punch List

Punch list adalah daftar item outstanding yang perlu diselesaikan. Kategori, prioritas, dan pengaruhnya terhadap acceptance/release mengikuti kontrak dan prosedur proyek.

### 13.4 Retest

Retest dilakukan untuk memverifikasi bahwa corrective action telah menyelesaikan masalah. Retest harus memiliki bukti dan hasil baru yang dapat ditelusuri.

### 13.5 Alur Deficiency

```text
[OBSERVATION / TEST RESULT]
             |
             v
     [RECORD THE FACTS]
             |
             v
 [CLASSIFY PER PROJECT PROCESS]
             |
             v
 [ASSIGN RESPONSIBLE PARTY]
             |
             v
 [CORRECTIVE ACTION]
             |
             v
          [RETEST]
             |
       +-----+-----+
       |           |
       v           v
   [PASS]       [FAIL]
       |           |
       v           v
 [CLOSE-OUT] [FURTHER ACTION]
```

### 13.6 Contoh Penulisan Deficiency

**Kurang baik:**  
“Panel jelek dan tidak sesuai.”

**Lebih baik:**  
“Pada visual inspection FAT untuk equipment tag LV-SWG-01, label identifikasi pada compartment outgoing feeder F-03 tidak ditemukan pada lokasi yang ditunjukkan approved GA/label schedule revisi yang berlaku. Temuan dicatat untuk klarifikasi dan corrective action vendor. Foto evidence: FAT-LVSWG01-IMG-004.”

Gunakan fakta yang dapat diverifikasi. Hindari opini, asumsi penyebab, atau kata-kata yang tidak terukur.

---

## 14. FAT Report dan FAT Dossier

FAT report merangkum ruang lingkup, metode, hasil, temuan, dan status aktivitas. FAT dossier adalah kumpulan dokumen dan rekaman yang menjadi bukti proses verifikasi.

### 14.1 Isi FAT Report yang Umum

- Project dan package/equipment.
- Vendor dan lokasi factory.
- Equipment tag, model, serial number.
- Tanggal dan peserta.
- Dokumen referensi dan revisi.
- Scope dan batas FAT.
- Daftar test yang dilakukan.
- Hasil aktual dan acceptance criteria.
- Test instrument dan calibration details jika relevan.
- Deficiency/NCR/punch list.
- Retest dan close-out status.
- Kesimpulan/status sesuai kewenangan.
- Tanda tangan pihak yang ditentukan.

### 14.2 Isi FAT Dossier yang Mungkin Diminta

- Approved FAT procedure.
- ITP dan inspection record.
- Approved submittal/datasheet.
- GA drawing dan schematic.
- Test report.
- Calibration certificates.
- Type/routine test certificates.
- Material certificates bila relevan.
- NCR dan corrective action records.
- Deficiency/punch list dan retest evidence.
- O&M manual.
- Spare parts list.
- Warranty.
- Packing/preservation instruction.
- Release/shipping documentation sesuai kontrak.

### 14.3 Traceability

Setiap record harus dapat dihubungkan dengan equipment yang benar. Identitas minimum dapat mencakup project, package, equipment tag, serial number, tanggal, dokumen/revisi, dan test reference.

Tanpa traceability, hasil test sulit dibuktikan sebagai milik equipment yang sedang dinilai.

---

## 15. Keputusan Acceptance dan Release

Istilah seperti accepted, accepted with comments, conditional acceptance, rejected, atau release for shipment dapat digunakan berbeda antarproyek.

Poin yang perlu dipahami:

- FAT result dan shipment release bisa merupakan keputusan berbeda.
- Outstanding item dapat memengaruhi release sesuai kontrak.
- Pihak yang berwenang memberikan approval harus jelas.
- Commissioning Technician tidak boleh menyatakan equipment accepted atas inisiatif pribadi.
- Status test harus mencerminkan bukti aktual, bukan tekanan jadwal.
- Setiap concession/deviation harus melalui proses approval resmi.

---

## 16. Penyimpanan, Packing, dan Preservation Setelah FAT

Equipment dapat mengalami kerusakan setelah FAT jika packing, transport, atau storage tidak sesuai.

Hal yang perlu diperhatikan dalam dokumen vendor:

- Packing method.
- Lifting point dan handling instruction.
- Shock/tilt indicator jika disyaratkan.
- Moisture protection.
- Desiccant atau humidity control bila ditentukan.
- Protection untuk terminal, flange, opening, dan instrument.
- Storage temperature/humidity requirement.
- Periodic inspection atau preservation maintenance.
- Transport orientation dan securing requirement.

Commissioning Technician di site dapat menggunakan FAT dossier sebagai referensi, tetapi tetap harus melakukan receiving inspection dan verifikasi kondisi aktual saat equipment tiba.

---

## 17. Keselamatan Saat FAT

FAT dapat melibatkan listrik, tekanan, fluida, bagian berputar, temperatur tinggi, bahan kimia, bahan bakar, dan energi tersimpan.

### 17.1 Prinsip Keselamatan

- Ikuti factory safety induction dan site/factory rules.
- Ikuti permit dan risk assessment yang berlaku.
- Patuhi barricade dan exclusion zone.
- Jangan menyentuh bagian bergerak atau permukaan panas.
- Jangan membuka panel atau enclosure tanpa otorisasi.
- Jangan mengoperasikan equipment/test rig tanpa kompetensi dan penugasan.
- Jangan mengubah setting proteksi atau kontrol tanpa approval.
- Gunakan PPE sesuai hazard assessment.
- Ketahui emergency stop, jalur evakuasi, dan prosedur darurat.
- Hentikan keterlibatan dan eskalasi bila kondisi tidak aman.

### 17.2 Bahaya yang Mungkin Dijumpai

| Bahaya | Contoh risiko | Kontrol umum |
|---|---|---|
| Electrical energy | Shock, arc flash, short circuit | Authorized personnel, isolation, barriers, PPE, approved procedure |
| Stored pressure | Pelepasan energi, komponen terpental | Approved test plan, exclusion zone, controlled depressurization |
| Rotating equipment | Terjepit/terseret | Guarding, restricted access, authorized operation |
| Hot surfaces | Luka bakar | Warning, barriers, PPE |
| Chemicals | Paparan, reaksi, tumpahan | SDS, training, PPE, spill response |
| Fuel/exhaust | Kebakaran, paparan gas buang | Ventilation, fire controls, restricted area |
| Lifting/handling | Beban jatuh/terjepit | Approved lifting plan, certified equipment, competent personnel |

Tabel ini bukan pengganti HSE plan atau risk assessment spesifik pekerjaan.

---

## 18. Contoh Skenario FAT

### Kasus 1 — Nameplate Tidak Sesuai

**Situasi:** Rating pada nameplate equipment berbeda dengan approved datasheet.

**Respons yang tepat:**
1. Jangan menganggap perbedaan tersebut dapat diterima.
2. Catat equipment tag, serial number, dan data yang terbaca.
3. Bandingkan dengan approved submittal dan purchase requirement.
4. Dokumentasikan bukti.
5. Ajukan discrepancy kepada vendor/QA/QC/Cx Lead.
6. Tunggu disposition resmi sebelum status ditetapkan.

### Kasus 2 — Alarm Tidak Muncul

**Situasi:** Dalam test yang disetujui, alarm tertentu tidak muncul di local HMI.

**Hal yang perlu diverifikasi:**
- Apakah test condition benar-benar terpenuhi?
- Apakah alarm termasuk scope FAT?
- Apakah point/alarm disable atau inhibit sesuai konfigurasi test?
- Apakah alarm ditampilkan lokal atau melalui interface eksternal?
- Apakah test procedure dan acceptance criteria menyatakan alarm tersebut harus muncul?

Commissioning Technician mencatat hasil aktual dan mengeskalasi. Jangan mengubah logic atau memaksa kondisi tanpa otorisasi.

### Kasus 3 — Test Instrument Tidak Valid

**Situasi:** Sertifikat kalibrasi alat ukur yang digunakan tidak tersedia atau statusnya tidak memenuhi ketentuan.

**Respons:**
- Catat identitas alat dan kondisi dokumen.
- Informasikan kepada test lead/QA/QC.
- Jangan menganggap hasil otomatis valid.
- Ikuti keputusan pihak berwenang mengenai penggantian alat dan pengulangan test.
- Pastikan keputusan terdokumentasi.

### Kasus 4 — Deficiency Diperbaiki tetapi Belum Retest

**Situasi:** Vendor menyatakan masalah sudah diperbaiki, tetapi belum ada bukti retest.

**Pelajaran:** Pernyataan corrective action selesai tidak sama dengan verifikasi keberhasilan. Status harus tetap mengikuti proses proyek sampai bukti retest dan close-out diterima.

### Kasus 5 — FAT Lulus, tetapi Equipment Rusak Saat Pengiriman

**Situasi:** FAT report menunjukkan hasil lulus, tetapi receiving inspection di site menemukan kerusakan fisik.

**Pelajaran:** FAT menggambarkan kondisi pada saat factory test. Receiving inspection tetap diperlukan untuk memeriksa kondisi setelah transportasi. Catat kerusakan, preservation, dan klaim sesuai proses proyek/vendor.

---

## 19. Checklist Pembelajaran FAT

Checklist berikut merupakan contoh untuk belajar. Checklist resmi harus mengikuti ITP dan approved procedure.

### A. Document Readiness

- [ ] Approved submittal tersedia.
- [ ] Datasheet dan specification tersedia.
- [ ] GA drawing/schematic/P&ID yang relevan tersedia.
- [ ] FAT procedure telah direview/disetujui sesuai proses.
- [ ] ITP tersedia dan titik H/W/R dipahami.
- [ ] Acceptance criteria dapat ditelusuri.
- [ ] Test forms tersedia.
- [ ] Dokumen menggunakan revisi yang benar.

### B. Equipment Identification

- [ ] Equipment tag sesuai.
- [ ] Model/type sesuai.
- [ ] Serial number tercatat.
- [ ] Nameplate/rating sesuai dokumen.
- [ ] Accessories dan options sesuai scope.
- [ ] Kondisi fisik dan finishing diperiksa.
- [ ] Label dan warning tersedia sesuai persyaratan.

### C. Test Readiness

- [ ] Test facility siap.
- [ ] Test instruments sesuai kebutuhan.
- [ ] Calibration record valid sesuai ketentuan.
- [ ] Personel kompeten tersedia.
- [ ] Safety control dan exclusion zone tersedia.
- [ ] Witness/hold point telah dikoordinasikan.

### D. Test Execution and Record

- [ ] Test dilakukan sesuai approved procedure.
- [ ] Kondisi awal dan konfigurasi dicatat.
- [ ] Actual reading dicatat dengan unit.
- [ ] Hasil dibandingkan dengan acceptance criteria.
- [ ] Deviation/abnormal condition dicatat.
- [ ] Evidence dikumpulkan sesuai aturan.
- [ ] Deficiency diberi identitas dan status.

### E. Close-Out

- [ ] Semua test item memiliki status.
- [ ] Deficiency/punch list tersedia.
- [ ] Corrective action tercatat.
- [ ] Retest evidence tersedia bila diperlukan.
- [ ] FAT report direview.
- [ ] FAT dossier lengkap sesuai requirement.
- [ ] Release/shipment status diputuskan oleh pihak berwenang.
- [ ] Packing/preservation instruction tersedia.

---

## 20. Contoh Format FAT Observation Record

| Field | Isi |
|---|---|
| Project | Nama proyek |
| Package | Nama package |
| Equipment Tag | Tag equipment |
| Model / Serial No. | Identitas vendor |
| FAT Procedure | Nomor dan revisi |
| ITP Reference | Nomor dan revisi |
| Test Step | Nomor langkah |
| Requirement | Referensi persyaratan |
| Expected Result | Dari approved acceptance criteria |
| Actual Result | Hasil aktual yang diamati |
| Status | PASS / FAIL / HOLD / N/A sesuai prosedur |
| Observation ID | Nomor temuan |
| Evidence | Foto/test record/dokumen |
| Responsible Party | Pihak tindak lanjut |
| Retest Status | Open / Retest / Closed sesuai sistem proyek |
| Remarks | Catatan faktual |

Jangan mengisi acceptance criteria berdasarkan perkiraan. Gunakan dokumen yang disetujui.

---

## 21. Kesalahan Umum yang Harus Dihindari

1. Menganggap FAT sama dengan commissioning lengkap.
2. Menganggap FAT lulus berarti instalasi site pasti benar.
3. Melakukan witness tanpa membaca test procedure.
4. Menggunakan dokumen dengan revisi yang tidak berlaku.
5. Menerima hasil tanpa mengetahui acceptance criteria.
6. Menganggap sertifikat alat ukur tidak penting.
7. Tidak mencatat serial number dan equipment tag.
8. Mengubah data hasil test agar terlihat lulus.
9. Menutup deficiency hanya berdasarkan pernyataan verbal vendor.
10. Menganggap semua deficiency otomatis menjadi NCR, atau sebaliknya.
11. Mengambil foto di area terlarang atau tanpa izin.
12. Mengoperasikan equipment/test rig tanpa otorisasi.
13. Menganggap factory test condition identik dengan kondisi site.
14. Menganggap FAT acceptance otomatis berarti release shipment.
15. Tidak melakukan receiving inspection setelah equipment tiba di site.

---

## 22. Ringkasan Modul

- Cx1 dalam kurikulum ini dipakai untuk factory verification/FAT, tetapi pemetaan Cx dapat berbeda antarproyek.
- FAT memverifikasi equipment di pabrik sebelum pengiriman sesuai scope yang disetujui.
- FAT membantu menemukan deficiency lebih awal dan menghasilkan bukti kualitas.
- FAT tidak menggantikan installation verification, SAT, startup, FPT, atau IST.
- Persiapan FAT membutuhkan review submittal, datasheet, drawing, ITP, procedure, dan acceptance criteria.
- ITP dapat menetapkan hold point, witness point, review point, dan surveillance.
- Jenis test berbeda sesuai equipment dan spesifikasi.
- Commissioning Technician membantu witness, mencatat hasil, mengumpulkan evidence, dan mengeskalasi discrepancy sesuai penugasan.
- Deficiency perlu dicatat, ditindaklanjuti, dan diverifikasi melalui retest bila diperlukan.
- FAT report dan dossier harus memiliki traceability terhadap equipment.
- Keputusan acceptance/release mengikuti kontrak dan pihak yang berwenang.
- Keselamatan merupakan persyaratan utama pada seluruh aktivitas FAT.

---

## 23. Latihan Soal

### Bagian A — Pilihan Ganda

**1. Apa tujuan utama FAT?**

A. Memastikan instalasi di site sudah benar  
B. Memverifikasi equipment di pabrik terhadap persyaratan yang disetujui  
C. Menguji seluruh sistem data center secara terintegrasi  
D. Menggantikan seluruh tahap commissioning

**2. FAT umumnya dilakukan di:**

A. Data hall  
B. Factory/vendor facility  
C. Ruang operator site  
D. Area parkir

**3. Dokumen yang menetapkan aktivitas inspeksi/test dan titik keterlibatan pihak terkait adalah:**

A. ITP  
B. Attendance list  
C. Payroll  
D. Packing label

**4. Apa arti Witness Point secara umum?**

A. Test harus selalu dibatalkan  
B. Pihak yang ditunjuk diberi kesempatan menyaksikan aktivitas sesuai aturan ITP  
C. Equipment otomatis diterima  
D. Vendor tidak perlu membuat record

**5. Apa fungsi Hold Point secara umum?**

A. Pekerjaan dapat dilanjutkan tanpa pemeriksaan  
B. Aktivitas tidak boleh melewati titik tersebut sebelum release/approval sesuai ITP  
C. Hanya untuk foto  
D. Sama dengan warranty

**6. Apakah FAT lulus membuktikan instalasi site benar?**

A. Ya, selalu  
B. Tidak; instalasi site perlu diverifikasi tersendiri  
C. Hanya untuk equipment listrik  
D. Hanya jika vendor menyatakan demikian

**7. Apa yang harus dilakukan bila calibration certificate alat test tidak memenuhi ketentuan?**

A. Tetap gunakan dan abaikan  
B. Catat dan eskalasi; ikuti keputusan pihak berwenang mengenai validitas/pengulangan test  
C. Ubah hasil test  
D. Hapus identitas alat

**8. Apa fungsi retest?**

A. Mengulangi test tanpa alasan  
B. Memverifikasi corrective action telah menyelesaikan deficiency  
C. Mengganti FAT report lama tanpa jejak  
D. Menghindari dokumentasi

**9. Siapa yang menetapkan acceptance/release sesuai kontrak dan otoritas proyek?**

A. Commissioning Technician secara pribadi  
B. Pihak yang ditunjuk dalam kontrak/prosedur proyek  
C. Pengunjung factory  
D. Pengemudi kendaraan

**10. Mengapa receiving inspection tetap diperlukan setelah FAT?**

A. Karena kondisi equipment dapat berubah atau rusak selama transportasi/penyimpanan  
B. Karena FAT tidak pernah dilakukan  
C. Karena nameplate tidak diperlukan  
D. Karena semua equipment harus dibongkar

### Bagian B — Pertanyaan Uraian

1. Jelaskan tujuan dan batas FAT.
2. Apa perbedaan FAT, SAT, FPT, dan IST?
3. Mengapa Commissioning Technician perlu membaca FAT procedure sebelum witness?
4. Jelaskan perbedaan Hold Point, Witness Point, Review Point, dan Surveillance sesuai definisi ITP proyek.
5. Sebutkan dokumen utama yang perlu disiapkan sebelum FAT.
6. Mengapa serial number dan equipment tag penting dalam FAT dossier?
7. Jelaskan proses deficiency sampai retest dan close-out.
8. Apa perbedaan FAT report dan FAT dossier?
9. Mengapa hasil factory test tidak otomatis sama dengan performa equipment di site?
10. Jelaskan batas kewenangan Commissioning Technician saat FAT.

### Bagian C — Studi Kasus

**Kasus A — Rating Tidak Sesuai**  
Nameplate sebuah UPS menunjukkan rating yang berbeda dari approved datasheet. Jelaskan langkah pencatatan dan eskalasi.

**Kasus B — Test Step Gagal**  
Satu test step tidak memenuhi acceptance criteria. Vendor menyatakan bahwa hasil tersebut “masih aman”. Apa yang harus dilakukan witness?

**Kasus C — Dokumen Revisi Lama**  
Vendor menggunakan FAT procedure dengan revisi yang lebih lama daripada revisi yang disetujui. Jelaskan tindakan yang tepat.

**Kasus D — Corrective Action Belum Diverifikasi**  
Vendor menyatakan deficiency sudah diperbaiki tetapi belum ada retest. Bagaimana status temuan seharusnya dikelola?

**Kasus E — Kerusakan Saat Pengiriman**  
Equipment lulus FAT, tetapi receiving inspection di site menemukan kerusakan pada enclosure. Jelaskan mengapa temuan ini tetap harus dicatat dan ditindaklanjuti.

---

## 24. Kunci Jawaban Pilihan Ganda

1. B  
2. B  
3. A  
4. B  
5. B  
6. B  
7. B  
8. B  
9. B  
10. A

Jawaban uraian dan studi kasus dinilai berdasarkan pemahaman scope FAT, penggunaan dokumen yang berlaku, ketepatan evidence, keselamatan, serta eskalasi sesuai tanggung jawab.

---

## 25. Glosarium

| Istilah | Arti |
|---|---|
| Cx1 | Istilah tahap dalam pemetaan pembelajaran ini untuk factory verification/FAT |
| FAT | Factory Acceptance Test |
| SAT | Site Acceptance Test |
| ITP | Inspection and Test Plan |
| OEM | Original Equipment Manufacturer |
| Vendor Submittal | Dokumen teknis yang diajukan vendor untuk review/approval |
| Datasheet | Dokumen data teknis equipment |
| GA Drawing | General Arrangement Drawing |
| SLD | Single Line Diagram |
| P&ID | Piping and Instrumentation Diagram |
| Hold Point | Titik yang memerlukan release/approval sebelum pekerjaan dilanjutkan |
| Witness Point | Titik ketika pihak yang ditunjuk diberi kesempatan menyaksikan aktivitas |
| Review Point | Titik pemeriksaan dokumen/rekaman |
| Surveillance | Pemantauan aktivitas sesuai quality plan |
| Deficiency | Kekurangan atau ketidaksesuaian yang perlu ditindaklanjuti |
| NCR | Non-Conformance Report |
| Punch List | Daftar item outstanding |
| Corrective Action | Tindakan untuk mengatasi penyebab ketidaksesuaian |
| Retest | Pengujian ulang untuk memverifikasi hasil corrective action |
| FAT Report | Laporan hasil aktivitas FAT |
| FAT Dossier | Kumpulan dokumen dan bukti FAT |
| Traceability | Kemampuan menelusuri record ke equipment, test, dan dokumen yang tepat |
| Acceptance Criteria | Kriteria penerimaan yang ditetapkan dalam dokumen resmi |
| Preservation | Tindakan menjaga kondisi equipment selama penyimpanan/transportasi |
| Receiving Inspection | Pemeriksaan equipment ketika diterima di site |

---

## 26. Referensi dan Dokumen untuk Dipelajari

Gunakan dokumen dan edisi yang berlaku pada proyek:

1. Project Commissioning Plan.
2. Contract, technical specification, dan purchase order.
3. Approved vendor submittal dan equipment datasheet.
4. Approved ITP dan Vendor Quality Plan.
5. Approved FAT procedure dan test forms.
6. GA drawing, SLD, wiring diagram, P&ID, serta control schematic yang relevan.
7. OEM installation, operation, maintenance, dan preservation manuals.
8. Calibration certificates dan test equipment records.
9. Applicable IEC, IEEE, ASME, ISO, atau standar lain yang secara eksplisit ditentukan proyek untuk equipment terkait.
10. Project HSE plan, permit-to-work, dan risk assessment.
11. Project document control, NCR, deficiency, dan change management procedures.

**Catatan:** Daftar ini adalah kategori referensi. Standar, edisi, metode test, dan acceptance criteria yang berlaku harus diidentifikasi dari kontrak, spesifikasi, regulasi, serta dokumen proyek yang disetujui. Jangan memilih standar atau angka penerimaan sendiri.

---

## 27. Penutup

Cx1/factory verification adalah kesempatan untuk memeriksa equipment sebelum dikirim ke site. Nilai utama FAT bukan sekadar mendapatkan tanda tangan “PASS”, melainkan memperoleh bukti yang dapat ditelusuri bahwa pemeriksaan dan pengujian telah dilakukan sesuai persyaratan yang disetujui.

Sebagai Commissioning Technician, biasakan tiga hal: **pahami apa yang sedang diuji, ketahui dokumen yang menjadi dasar, dan catat apa yang benar-benar diamati.** Jika ada ketidaksesuaian atau kondisi tidak aman, jangan menebak atau mengubah hasil—dokumentasikan dan eskalasikan melalui jalur proyek.
