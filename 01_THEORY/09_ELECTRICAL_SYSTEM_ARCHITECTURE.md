[09_ELECTRICAL_SYSTEM_ARCHITECTURE.md](https://github.com/user-attachments/files/36972207/09_ELECTRICAL_SYSTEM_ARCHITECTURE.md)
# MODULE 09 — ELECTRICAL SYSTEM ARCHITECTURE FOR DATA CENTERS

> **Kategori:** Data Center Commissioning — Theory  
> **Disiplin:** Electrical  
> **Level:** Fundamental hingga intermediate  
> **Tujuan:** Memahami arsitektur distribusi daya Data Center, fungsi komponen utama, konsep redundancy, proteksi, monitoring, serta interface yang perlu dipahami Commissioning Technician.

---

## 1. Tujuan Pembelajaran

Setelah mempelajari modul ini, Anda diharapkan mampu:

1. Menjelaskan alur daya dari utility hingga IT rack.
2. Mengenali fungsi MV switchgear, transformer, LV switchgear, generator, UPS, battery, PDU, RPP, busway, dan rack PDU.
3. Memahami perbedaan jalur daya normal, jalur backup, dan jalur distribusi downstream.
4. Memahami konsep single path, dual path, redundancy, dan maintainability.
5. Memahami fungsi dasar circuit breaker, protection relay, metering, dan grounding.
6. Membaca konsep dasar Single Line Diagram (SLD).
7. Memahami hubungan sistem Electrical dengan Mechanical, BMS, EPMS, dan Fire/Life Safety.
8. Mengetahui area pemeriksaan Commissioning Technician tanpa melampaui kewenangan dan kompetensi.

> **Penting:** Modul ini membahas prinsip arsitektur. Tegangan, rating, konfigurasi, urutan operasi, proteksi, dan acceptance criteria harus mengikuti dokumen proyek, studi engineering, standar yang diadopsi, serta instruksi OEM.

---

## 2. Mengapa Electrical System Sangat Kritis?

Data Center bergantung pada pasokan listrik untuk menjalankan:
- Server dan storage.
- Network equipment.
- Sistem pendinginan.
- Sistem kontrol dan monitoring.
- Fire/life safety.
- Security dan fasilitas pendukung.

Gangguan listrik tidak hanya berpotensi menghentikan perangkat IT. Gangguan juga dapat memengaruhi pendinginan, kontrol, pompa, dan sistem pendukung lain.

Karena itu, arsitektur Electrical Data Center biasanya mempertimbangkan:
- Capacity — kapasitas daya yang dibutuhkan.
- Availability — ketersediaan daya.
- Reliability — keandalan sistem.
- Maintainability — kemampuan pemeliharaan.
- Protection — perlindungan terhadap kondisi abnormal.
- Power quality — kualitas daya.
- Monitoring — visibilitas terhadap kondisi sistem.
- Safety — keselamatan personel dan fasilitas.

---

## 3. Gambaran Umum Jalur Distribusi Daya

Diagram di bawah adalah contoh konseptual sederhana. Bukan single line diagram untuk konstruksi.

```text
                 UTILITY / GRID
                       |
                       v
                MV SWITCHGEAR
                       |
                       v
                  TRANSFORMER
                       |
                       v
               LV MAIN SWITCHBOARD
                       |
              +--------+---------+
              |                  |
              v                  v
         UPS SYSTEM          MECHANICAL
              |              DISTRIBUTION
              v                  |
         UPS OUTPUT              v
              |             CHILLER / PUMP /
              v              CRAH / FAN
         PDU / RPP
              |
              v
         BUSWAY / CABLE
              |
              v
          RACK PDU
              |
              v
          IT LOAD
```

Dalam konfigurasi nyata, dapat terdapat generator, beberapa transformer, beberapa UPS, static transfer switch (STS), automatic transfer switch (ATS), bus coupler, redundant feeder, dan jalur distribusi yang lebih kompleks.

---

# BAGIAN A — SUMBER DAYA DAN DISTRIBUSI UTAMA

## 4. Utility / Grid Supply

Utility adalah sumber listrik dari jaringan penyedia tenaga listrik.

Hal yang perlu dipahami:
- Titik sambung utility.
- Jumlah sumber yang tersedia.
- Tegangan dan frekuensi nominal.
- Kapasitas daya yang disepakati.
- Batas kepemilikan dan tanggung jawab.
- Skema metering dan proteksi.
- Filosofi operasi ketika sumber utility terganggu.

Dua feeder yang terlihat terpisah belum tentu benar-benar independen. Kemandirian sumber harus dinilai dari desain dan analisis engineering, termasuk kemungkinan common point of failure.

### Fokus Commissioning
- Memahami titik masuk utility pada SLD.
- Memeriksa identifikasi incoming feeder.
- Memastikan dokumen interface utility tersedia.
- Memahami batas pekerjaan dan otorisasi switching.

Commissioning Technician tidak boleh melakukan switching pada sistem utility atau MV tanpa kewenangan, kompetensi, izin, dan prosedur resmi.

## 5. Medium Voltage (MV) Switchgear

MV switchgear digunakan untuk switching, isolasi, pengendalian, dan proteksi pada sistem tegangan menengah.

Komponen yang dapat dijumpai:
- Circuit breaker atau switching device.
- Busbar.
- Protection relay.
- Current transformer (CT).
- Voltage transformer (VT) atau voltage sensor sesuai desain.
- Metering.
- Earthing switch.
- Interlocking.
- Control circuit.
- Indication dan alarm.

### Fungsi umum

1. Menghubungkan atau memutus rangkaian sesuai kebutuhan operasi.
2. Mengisolasi bagian sistem untuk pemeliharaan.
3. Membantu melindungi sistem dari kondisi gangguan.
4. Menyediakan indikasi dan data untuk Operator.

### Hal yang dipahami saat Commissioning

- Rating switchgear dan circuit breaker.
- Nameplate dan equipment tag.
- Susunan panel dan compartment.
- Interlock dan mekanisme operasi.
- Grounding/earthing arrangement.
- CT/VT ratio sesuai dokumen.
- Protection relay dan approved setting documentation.
- Control wiring dan indikasi.
- Sertifikat dan laporan pengujian yang relevan.

Pengujian MV memiliki risiko tinggi. Pekerjaan harus dilakukan oleh personel kompeten dan berwenang dengan metode, PPE, batas area, LOTO, dan prosedur keselamatan yang disetujui.

## 6. Transformer

Transformer memindahkan energi listrik melalui induksi elektromagnetik dan mengubah level tegangan AC sesuai desain.

Contoh alur:
- Sisi primer menerima tegangan dari MV.
- Sisi sekunder memasok LV switchboard.

### 6.1 Komponen dan istilah yang umum

- Primary winding.
- Secondary winding.
- Core.
- Insulation system.
- Cooling arrangement.
- Bushing/terminal.
- Tap changer atau tap links sesuai desain.
- Temperature monitoring.
- Protection accessories.
- Enclosure atau tank.

### 6.2 Jenis transformer yang dapat ditemukan

- Oil-immersed transformer.
- Dry-type transformer.

Pemilihan bergantung pada desain, lokasi, kapasitas, lingkungan, keselamatan, dan persyaratan proyek.

### 6.3 Parameter nameplate

Contoh informasi:
- Rated power (kVA/MVA).
- Primary voltage.
- Secondary voltage.
- Frequency.
- Number of phases.
- Vector group.
- Impedance.
- Cooling class.
- Temperature rise.
- Tap range.

Jangan menganggap dua transformer dengan rating kVA sama dapat saling menggantikan. Tegangan, vector group, impedance, tap, cooling, dan karakteristik lain juga harus sesuai.

### 6.4 Vector Group

Vector group menunjukkan konfigurasi hubungan winding dan pergeseran fasa antara sisi primer dan sekunder.

Contoh notasi dapat berupa Dyn11. Arti lengkapnya harus dipahami berdasarkan simbol dan standar yang digunakan. Verifikasi vector group melalui nameplate dan dokumen vendor, bukan tebakan dari bentuk fisik.

### 6.5 Fokus Commissioning

- Memeriksa nameplate terhadap approved submittal.
- Memeriksa kondisi fisik dan akses.
- Memeriksa koneksi dan grounding sesuai dokumen.
- Memeriksa indikator, sensor, dan alarm.
- Meninjau test report dari pihak yang berwenang.
- Memastikan clearance dan ventilasi sesuai persyaratan.

Pengujian transformer seperti winding resistance, turns ratio, insulation, atau pengujian lain hanya dilakukan sesuai lingkup, prosedur yang disetujui, dan kompetensi personel.

## 7. Low Voltage (LV) Switchgear / Switchboard

LV switchgear menerima daya dari transformer atau sumber lain, lalu mendistribusikannya ke feeder downstream.

Komponen yang umum:
- ACB/MCCB/MCB sesuai desain.
- Busbar.
- Protection relay atau trip unit.
- Metering.
- CT.
- Control circuit.
- Breaker indication.
- Interlocking.
- Surge protective device jika disediakan.

### 7.1 Fungsi Circuit Breaker

Circuit breaker dirancang untuk:
- Menghubungkan dan memutus rangkaian.
- Membuka rangkaian pada kondisi tertentu sesuai karakteristik proteksi.
- Membantu mengisolasi bagian sistem.

Rating dan setting harus sesuai hasil studi dan dokumen yang disetujui. Jangan mengubah setting trip unit atau relay tanpa otorisasi formal.

### 7.2 Protection Coordination

Protection coordination bertujuan agar perangkat proteksi bekerja secara terkoordinasi untuk membatasi dampak gangguan dan mengisolasi bagian sistem yang tepat.

Dokumen engineering yang dapat terkait:
- Short-circuit study.
- Protection coordination study.
- Arc-flash study.
- Approved protection setting schedule.

Commissioning Technician harus memastikan referensi dan rekaman pengujian yang ditugaskan sesuai dokumen. Penetapan atau perubahan setting merupakan pekerjaan personel berwenang.

### 7.3 Fokus Commissioning

- Pemeriksaan panel dan equipment tag.
- Pemeriksaan rating/nameplate.
- Pemeriksaan akses dan clearance.
- Pemeriksaan cable entry, termination, dan labeling.
- Pemeriksaan grounding/bonding sesuai desain.
- Pemeriksaan dokumen torque dan test record.
- Pengujian fungsi sesuai prosedur.
- Pemeriksaan alarm dan monitoring interface.

---

# BAGIAN B — BACKUP POWER DAN UPS

## 8. Generator System

Generator menyediakan sumber daya cadangan ketika sumber normal tidak tersedia atau ketika skenario operasi mengharuskannya.

### 8.1 Komponen utama

- Diesel engine atau prime mover lain.
- Alternator.
- Starting battery/system.
- Fuel system.
- Cooling system.
- Lubrication system.
- Exhaust system.
- Control panel.
- Generator circuit breaker.
- Monitoring dan protection.
- Acoustic enclosure atau ruang generator sesuai desain.

### 8.2 Konsep operasi

Dalam sistem standby, generator dapat menerima perintah start ketika sistem mendeteksi hilangnya atau tidak terpenuhinya kondisi sumber normal. Setelah generator memenuhi kondisi yang ditentukan, sistem transfer dapat mengalihkan beban sesuai Sequence of Operation.

Urutan sebenarnya bergantung pada desain, kontrol, dan filosofi operasi proyek.

### 8.3 Fokus Commissioning

- Memeriksa nameplate dan rating.
- Memeriksa instalasi, foundation, dan akses.
- Memeriksa fuel, cooling, exhaust, dan starting system sesuai lingkup.
- Memeriksa status battery dan charger sesuai prosedur.
- Memeriksa control, alarm, dan interface.
- Meninjau hasil test dan laporan OEM.
- Memastikan area dan prosedur keselamatan tersedia sebelum pengujian.

Generator test dapat menimbulkan bahaya listrik, mekanis, panas, gas buang, kebisingan, dan bahan bakar. Jangan melakukan startup atau load test tanpa otorisasi dan prosedur yang disetujui.

## 9. UPS — Uninterruptible Power Supply

UPS menyediakan daya yang dikondisikan dan membantu menjaga kontinuitas suplai untuk beban kritis sesuai desain.

### 9.1 Fungsi UPS

- Menjaga suplai ke beban ketika sumber input mengalami gangguan dalam batas kemampuan sistem.
- Menyediakan power conditioning sesuai karakteristik UPS.
- Menjembatani waktu sampai sumber cadangan tersedia atau sampai tindakan operasi berikutnya.
- Memberikan monitoring dan alarm.

UPS tidak otomatis menyediakan backup tanpa batas waktu. Durasi dukungan bergantung pada kapasitas baterai/energy storage, kondisi, beban, temperatur, dan konfigurasi.

### 9.2 Online Double-Conversion UPS — Konsep Umum

Pada topologi online double-conversion, alur energi normal secara konseptual:

```text
AC INPUT
   |
   v
RECTIFIER
   |
   v
DC LINK  <------ BATTERY SYSTEM
   |
   v
INVERTER
   |
   v
AC OUTPUT
   |
   v
CRITICAL LOAD
```

Static bypass dapat menyediakan jalur alternatif sesuai kondisi dan desain. Maintenance bypass dapat disediakan untuk kebutuhan pemeliharaan.

Topologi UPS lain juga ada. Selalu periksa topologi unit dan vendor manual.

### 9.3 Bagian UPS

- Rectifier/charger.
- DC link.
- Inverter.
- Battery/energy storage.
- Static bypass.
- Maintenance bypass, jika tersedia.
- Control panel.
- Monitoring interface.
- Input/output breaker sesuai desain.

### 9.4 Mode Operasi yang Umum

Nama dan perilaku mode bergantung pada manufacturer dan model. Istilah yang mungkin ditemukan:
- Normal / online mode.
- Battery mode.
- Static bypass mode.
- Maintenance bypass mode.
- ECO mode, jika didukung dan diizinkan desain.

Jangan mengasumsikan seluruh UPS memiliki mode, transfer behavior, atau batas operasi yang sama.

### 9.5 Fokus Commissioning

- Memeriksa nameplate dan konfigurasi.
- Memeriksa koneksi input/output sesuai drawing.
- Memeriksa battery string dan identifikasi.
- Memeriksa status alarm dan monitoring.
- Memeriksa bypass arrangement.
- Meninjau pre-commissioning dan startup records.
- Mengikuti approved UPS FPT procedure.
- Memastikan load bank atau beban uji disiapkan sesuai prosedur jika diperlukan.

Pengujian baterai, DC bus, dan UPS melibatkan energi tinggi. Hanya personel yang kompeten dan berwenang boleh melaksanakan aktivitas teknisnya.

## 10. Battery System

Battery menyimpan energi DC untuk mendukung UPS atau sistem lain sesuai desain.

### 10.1 Teknologi umum

- VRLA lead-acid.
- Flooded lead-acid.
- Lithium-ion.

Setiap teknologi memiliki karakteristik, sistem monitoring, kebutuhan ventilasi, penanganan, dan persyaratan keselamatan yang berbeda.

### 10.2 Parameter yang dapat dipantau

- String voltage.
- Cell/block voltage.
- Current.
- Temperature.
- State of charge (SoC), jika tersedia.
- State of health (SoH), jika tersedia.
- Alarm dan status battery monitoring system.

### 10.3 Fokus Commissioning

- Memeriksa tipe dan model terhadap approved submittal.
- Memeriksa polarity dan identifikasi sesuai prosedur.
- Memeriksa rack/cabinet dan restraint.
- Memeriksa ventilasi dan lingkungan sesuai OEM.
- Memeriksa battery monitoring.
- Memeriksa dokumen test dan commissioning.
- Memastikan area dan PPE sesuai risiko.

Jangan melakukan short-circuit test, membuka koneksi, atau mengukur bagian bertegangan tanpa prosedur, kompetensi, dan otorisasi yang sesuai.

---

# BAGIAN C — DISTRIBUSI MENUJU IT LOAD

## 11. PDU dan RPP

### 11.1 PDU

Istilah PDU dapat merujuk pada perangkat distribusi daya dengan fungsi dan posisi yang berbeda dalam arsitektur.

PDU tertentu dapat memiliki transformer, breaker, metering, atau monitoring. PDU lain memiliki fungsi distribusi yang berbeda. Periksa datasheet, SLD, dan equipment schedule.

### 11.2 RPP

Remote Power Panel umumnya mendistribusikan sirkuit downstream ke beban tertentu, termasuk rack atau area IT sesuai desain.

Fitur yang dapat dijumpai:
- Branch circuit breaker.
- Metering.
- Monitoring.
- Circuit identification.
- Busbar atau terminal distribution.

### 11.3 Fokus Commissioning

- Memastikan tag dan lokasi.
- Memeriksa rating dan nameplate.
- Memeriksa circuit schedule.
- Memeriksa labeling.
- Memeriksa koneksi dan grounding.
- Memeriksa metering/monitoring.
- Memastikan dokumentasi dan test record lengkap.

## 12. Busway / Busduct

Busway adalah sistem distribusi listrik yang menggunakan busbar dalam enclosure.

Keuntungan potensial:
- Distribusi modular.
- Fleksibilitas tapping sesuai desain.
- Penggunaan ruang yang efisien pada konfigurasi tertentu.

Hal yang diperiksa:
- Alignment dan support.
- Joint/connection sesuai prosedur.
- Enclosure dan IP rating sesuai spesifikasi.
- Tap-off unit.
- Ground continuity sesuai prosedur.
- Label dan arah distribusi.
- Hasil inspeksi/test record.

Pekerjaan sambungan busway harus mengikuti torque requirement dan metode OEM. Jangan mengasumsikan nilai torsi dari produk lain.

## 13. Rack PDU

Rack PDU mendistribusikan daya ke perangkat IT di dalam rack.

Fitur dapat mencakup:
- Outlet.
- Branch monitoring.
- Current/voltage monitoring.
- Remote monitoring.
- Environmental sensor interface pada model tertentu.

Pada desain dual power supply, perangkat IT dapat menerima suplai dari dua jalur independen, misalnya A dan B. Namun, ketersediaan dua kabel saja tidak membuktikan independensi jalur. Topologi harus ditelusuri pada SLD dan rack power design.

---

# BAGIAN D — REDUNDANCY DAN AVAILABILITY

## 14. Apa Itu Redundancy?

Redundancy adalah penyediaan komponen, kapasitas, atau jalur tambahan untuk mengurangi dampak kegagalan atau memungkinkan pemeliharaan sesuai design intent.

Redundancy tidak selalu berarti semua komponen memiliki cadangan identik. Filosofi desain menentukan bagaimana kapasitas dan jalur alternatif disediakan.

### 14.1 N

N adalah kapasitas minimum yang diperlukan untuk memenuhi kebutuhan beban yang ditentukan.

Contoh konseptual:
- Jika kebutuhan beban adalah 1 unit kapasitas, maka kapasitas total minimum yang dibutuhkan disebut N.

### 14.2 N+1

N+1 berarti tersedia satu unit atau elemen kapasitas tambahan di luar kebutuhan N.

Contoh konseptual:
- Jika kebutuhan adalah 3 unit kapasitas, konfigurasi N+1 menyediakan total 4 unit kapasitas yang sesuai.

Makna N harus ditentukan dengan jelas: dapat merujuk pada unit, kapasitas, atau elemen tertentu sesuai desain.

### 14.3 2N

2N secara umum menggambarkan dua sistem/jalur penuh yang masing-masing dirancang memenuhi kebutuhan kapasitas yang ditentukan. Implementasi aktual dan independensi kedua jalur harus diperiksa.

### 14.4 2N+1

Istilah ini dapat digunakan untuk menggambarkan konfigurasi dengan kapasitas/jalur tambahan di atas dua kebutuhan penuh, tetapi definisi proyek harus diperiksa karena penerapannya tidak selalu identik.

### 14.5 Single Path dan Dual Path

- **Single path:** Beban bergantung pada satu jalur distribusi utama.
- **Dual path:** Beban memiliki dua jalur distribusi yang dirancang untuk memberikan alternatif sesuai filosofi sistem.

Dual path hanya bermanfaat bila elemen penting, kontrol, sumber, dan routing benar-benar memenuhi persyaratan independensi desain.

## 15. Maintainability dan Concurrent Maintenance

Maintainability adalah kemampuan sistem untuk dipelihara tanpa menimbulkan dampak yang tidak dapat diterima terhadap layanan, sesuai desain.

Concurrent maintenance mengacu pada kemampuan melakukan aktivitas pemeliharaan pada bagian tertentu sementara sistem tetap mendukung layanan sesuai filosofi yang dirancang.

Pertanyaan yang perlu dipahami:
- Komponen apa yang dapat diisolasi?
- Apakah tersedia jalur alternatif?
- Apakah kapasitas tersisa cukup?
- Apakah terdapat common point of failure?
- Apa dampak terhadap Mechanical load?
- Bagaimana Operator mengendalikan perpindahan beban?

Jangan menyimpulkan suatu Data Center concurrent maintainable hanya dari adanya dua UPS atau dua feeder. Analisis harus melihat keseluruhan arsitektur dan prosedur operasi.

---

# BAGIAN E — PROTEKSI, GROUNDING, DAN POWER QUALITY

## 16. Electrical Protection

Proteksi listrik membantu mendeteksi dan mengisolasi kondisi abnormal, misalnya:
- Overcurrent.
- Short circuit.
- Earth fault.
- Over/undervoltage.
- Over/underfrequency.
- Differential protection pada aplikasi tertentu.
- Temperature atau kondisi lain sesuai equipment.

Komponen proteksi dapat meliputi:
- Fuse.
- Circuit breaker trip unit.
- Protection relay.
- CT/VT.
- Sensor.
- Trip circuit.

Setting proteksi harus berdasarkan engineering study dan dokumen yang disetujui. Jangan mengubah setting tanpa proses perubahan dan otorisasi.

## 17. Grounding dan Bonding

Grounding dan bonding merupakan bagian penting keselamatan dan desain sistem listrik.

- **Grounding/Earthing:** hubungan sistem atau bagian instalasi ke bumi sesuai filosofi desain.
- **Bonding:** menghubungkan bagian konduktif agar memiliki hubungan listrik yang ditentukan untuk tujuan keselamatan dan fungsi sistem.

Contoh yang dapat diperiksa:
- Grounding conductor.
- Bonding jumper.
- Equipment grounding connection.
- Ground bar.
- Connection point.
- Label dan dokumentasi.

Perlu dibedakan:
- Visual inspection.
- Continuity test.
- Earth resistance test.

Ketiganya bukan aktivitas yang sama dan tidak saling menggantikan. Metode pengujian dan kriteria harus mengikuti prosedur yang disetujui.

## 18. Power Quality

Power quality menggambarkan karakteristik suplai listrik yang memengaruhi operasi equipment.

Parameter yang dapat dibahas:
- Voltage magnitude.
- Frequency.
- Voltage imbalance.
- Harmonics.
- Transients.
- Voltage dips/swells.
- Power factor.
- Flicker pada konteks tertentu.

Power quality dipengaruhi oleh sumber, distribusi, beban, converter, UPS, dan kondisi sistem lainnya.

Pengukuran power quality memerlukan alat, durasi, titik ukur, dan metode yang sesuai tujuan analisis.

---

# BAGIAN F — MONITORING DAN INTERFACE

## 19. EPMS

EPMS memantau parameter dan status sistem daya.

Contoh:
- Voltage.
- Current.
- Frequency.
- kW, kVA, kVAR.
- Power factor.
- Energy.
- Breaker status.
- Alarm dan event.
- Power quality data jika didukung.

Commissioning dapat memverifikasi:
- Meter terpasang pada titik yang benar.
- CT/VT ratio sesuai dokumen.
- Point mapping benar.
- Nilai dan satuan tampil sesuai.
- Alarm dan event diterima.
- Timestamp dan komunikasi sesuai persyaratan.

## 20. Interface Electrical dengan BMS dan Mechanical

Contoh interface:
- LV switchboard memasok chiller.
- Panel memasok pump.
- UPS memasok kontrol atau beban tertentu.
- Generator menyediakan sumber backup.
- EPMS memonitor meter dan breaker.
- BMS menerima status equipment Mechanical.
- Fire alarm mengirim sinyal yang memengaruhi operasi sistem tertentu sesuai cause-and-effect.

Interface harus diverifikasi menggunakan approved drawings, point list, SOO, alarm matrix, dan test procedure yang sesuai.

---

## 21. Cara Membaca Single Line Diagram (SLD)

SLD adalah diagram representasi sistem listrik dengan garis tunggal untuk menggambarkan hubungan dan alur distribusi tiga fasa atau sistem lainnya secara sederhana.

### 21.1 Mulai dari sumber

Cari:
- Utility incomer.
- Generator incomer jika ada.
- MV switchgear.
- Transformer.
- LV main switchboard.

### 21.2 Ikuti jalur downstream

Telusuri:
- Feeder.
- Circuit breaker.
- Bus section.
- Bus coupler.
- UPS input/output.
- PDU/RPP.
- Rack distribution.

### 21.3 Identifikasi proteksi dan metering

Perhatikan:
- Breaker tag.
- Rating.
- CT/VT.
- Relay.
- Meter.
- Interlock.
- Grounding symbol.

### 21.4 Pahami batas diagram

SLD mungkin tidak menampilkan seluruh detail wiring, terminal, kontrol, atau instalasi fisik. Gunakan schematic, wiring diagram, cable schedule, layout, dan dokumen terkait untuk informasi yang lebih rinci.

### 21.5 Latihan membaca SLD

Untuk setiap feeder, coba jawab:
1. Dari mana sumbernya?
2. Melalui breaker atau perangkat apa?
3. Apa rating yang ditampilkan?
4. Ke panel atau equipment mana daya dikirim?
5. Apakah ada sumber alternatif?
6. Apakah terdapat metering atau proteksi?
7. Dokumen lain apa yang dibutuhkan untuk memahami detailnya?

---

## 22. Peran Commissioning Technician pada Electrical System

### Sebelum pekerjaan
- Memahami scope dan batas pekerjaan.
- Memeriksa drawing dan revisi.
- Memeriksa approved submittal dan OEM manual.
- Memastikan ITP dan test procedure tersedia.
- Memahami bahaya dan persyaratan izin kerja.
- Memastikan alat ukur sesuai dan statusnya memenuhi ketentuan.

### Selama pekerjaan
- Memeriksa identitas dan kondisi equipment.
- Memeriksa instalasi sesuai checklist.
- Mencatat kondisi aktual.
- Mengambil bukti sesuai prosedur.
- Mengikuti arahan personel yang berwenang.
- Menghentikan dan melaporkan kondisi tidak aman atau ketidaksesuaian.

### Setelah pekerjaan
- Memastikan data dan test sheet lengkap.
- Mencatat deficiency.
- Menyimpan bukti dan referensi dokumen.
- Menyerahkan hasil untuk review.
- Mendukung retest sesuai penugasan.

### Batas kewenangan

Commissioning Technician tidak otomatis berwenang melakukan:
- Switching MV/LV.
- Energization.
- Protection setting changes.
- Live electrical testing.
- Bypass interlock.
- Simulasi kehilangan sumber.
- Pengujian yang berisiko terhadap beban IT.

Aktivitas tersebut membutuhkan kompetensi, otorisasi, prosedur, permit, LOTO, risk assessment, dan pengawasan sesuai ketentuan proyek.

---

## 23. Contoh Checklist Electrical — Pemeriksaan Dokumen dan Visual

Contoh ini hanya checklist pembelajaran. Gunakan checklist proyek yang disetujui untuk pekerjaan nyata.

| No. | Item pemeriksaan | Referensi yang mungkin digunakan | Hasil |
|---:|---|---|---|
| 1 | Equipment tag sesuai | Approved drawing / equipment schedule | |
| 2 | Nameplate sesuai submittal | Vendor submittal | |
| 3 | Lokasi dan orientasi sesuai | Layout / GA | |
| 4 | Clearance dan akses sesuai | Specification / layout | |
| 5 | Enclosure tidak rusak | OEM / specification | |
| 6 | Cable entry dan gland sesuai | Installation detail | |
| 7 | Cable identification tersedia | Cable schedule | |
| 8 | Grounding/bonding terpasang | Grounding drawing | |
| 9 | Label dan warning tersedia | Specification / safety requirement | |
| 10 | Dokumen test tersedia | ITP / test procedure | |

Item inspeksi dan acceptance criteria harus disesuaikan dengan jenis equipment dan proyek.

---

## 24. Contoh Skenario untuk Memahami Arsitektur

### Skenario A — Utility Failure

Pertanyaan analisis:
- Apa perangkat yang mendeteksi gangguan?
- Bagaimana generator menerima perintah start?
- Bagaimana sistem transfer bekerja?
- Apa peran UPS selama transisi?
- Apakah Mechanical load menerima daya?
- Bagaimana EPMS dan BMS menampilkan status?

Gunakan SLD, SOO, control schematic, alarm matrix, dan IST procedure.

### Skenario B — UPS Tidak Tersedia

Pertanyaan analisis:
- Apakah terdapat UPS alternatif?
- Bagaimana beban IT didistribusikan?
- Apakah perangkat IT memiliki dual power supply?
- Apakah jalur A dan B benar-benar independen?
- Apa risiko common point of failure?
- Apa prosedur operasi dan pemeliharaan yang berlaku?

### Skenario C — Breaker Trip

Pertanyaan analisis:
- Alarm apa yang muncul?
- Feeder atau beban mana yang terdampak?
- Apa informasi relay atau trip unit?
- Apakah terdapat sumber alternatif?
- Apa prosedur investigasi dan pemulihan?

Jangan melakukan reset atau re-energization hanya untuk menghilangkan alarm. Ikuti prosedur investigasi, otorisasi, dan keselamatan.

---

## 25. Latihan Pemahaman

### A. Pertanyaan

1. Jelaskan alur daya dari utility sampai ke IT rack.
2. Apa fungsi MV switchgear?
3. Apa fungsi transformer?
4. Apa perbedaan fungsi generator dan UPS?
5. Apa fungsi rectifier dan inverter pada online double-conversion UPS?
6. Mengapa UPS memiliki battery system?
7. Apa perbedaan PDU, RPP, busway, dan rack PDU secara umum?
8. Apa yang dimaksud N, N+1, dan 2N?
9. Mengapa dual path tidak otomatis menjamin independensi?
10. Apa fungsi protection coordination?
11. Apa perbedaan grounding dan bonding?
12. Apa perbedaan continuity test dan earth resistance test?
13. Apa fungsi EPMS?
14. Mengapa Commissioning Technician perlu memahami SLD?
15. Mengapa pengujian kehilangan utility tidak boleh dilakukan secara improvisasi?

### B. Studi Kasus

**Kasus 1 — Dua Jalur A dan B**

Satu rack memiliki dua Rack PDU, tetapi keduanya ternyata berasal dari panel downstream yang sama.

- Apakah dua PDU otomatis berarti dua jalur independen?
- Dokumen apa yang perlu ditelusuri?
- Apa risiko yang perlu dijelaskan kepada tim?

**Kasus 2 — UPS Beroperasi pada Battery Mode**

UPS menunjukkan Battery Mode dan beban IT tetap mendapat suplai.

- Apa yang sedang dilakukan UPS secara umum?
- Mengapa kondisi ini tidak boleh dibiarkan tanpa batas waktu?
- Informasi apa yang perlu dipantau?
- Siapa yang harus diberi informasi sesuai prosedur operasi?

**Kasus 3 — Breaker Trip**

Sebuah feeder Mechanical mengalami trip.

- Sistem apa yang mungkin terdampak?
- Dokumen apa yang perlu digunakan untuk menelusuri sumber dan beban?
- Mengapa teknisi tidak boleh langsung melakukan reset tanpa investigasi dan otorisasi?

**Kasus 4 — Pemeriksaan Transformer**

Nameplate transformer berbeda dari data pada submittal yang tersedia.

- Informasi apa yang harus dibandingkan?
- Apa yang harus dicatat?
- Kepada siapa ketidaksesuaian harus dieskalasikan?

### C. Tugas Praktik

Buat diagram SLD konseptual sederhana dengan komponen berikut:
- Utility.
- MV switchgear.
- Transformer.
- LV main switchboard.
- Generator.
- UPS.
- PDU/RPP.
- Rack PDU.
- IT load.
- Mechanical load.

Tandai:
- Sumber normal.
- Sumber backup.
- Jalur UPS.
- Titik metering/protection secara konseptual.

Gunakan label:

**CONCEPTUAL TRAINING DIAGRAM — NOT FOR CONSTRUCTION**

Jangan mencantumkan rating, setting proteksi, atau detail teknis seolah-olah berlaku untuk proyek nyata tanpa dasar dokumen.

---

## 26. Glosarium

| Istilah | Penjelasan |
|---|---|
| Utility | Sumber listrik dari jaringan penyedia |
| MV | Medium Voltage |
| LV | Low Voltage |
| Switchgear | Peralatan switching, isolasi, dan proteksi |
| Transformer | Peralatan pengubah level tegangan |
| Generator | Sumber listrik cadangan |
| UPS | Uninterruptible Power Supply |
| Rectifier | Mengubah AC menjadi DC |
| Inverter | Mengubah DC menjadi AC |
| Static Bypass | Jalur bypass elektronik pada UPS sesuai desain |
| Maintenance Bypass | Jalur bypass untuk kebutuhan pemeliharaan jika tersedia |
| PDU | Power Distribution Unit |
| RPP | Remote Power Panel |
| Busway | Sistem distribusi menggunakan busbar dalam enclosure |
| Rack PDU | Distribusi daya di dalam rack |
| CT | Current Transformer |
| VT | Voltage Transformer |
| Protection Relay | Perangkat proteksi yang mendeteksi kondisi tertentu |
| SLD | Single Line Diagram |
| N | Kapasitas kebutuhan dasar sesuai definisi desain |
| N+1 | N ditambah satu elemen kapasitas |
| 2N | Dua sistem/jalur penuh sesuai definisi desain |
| EPMS | Electrical Power Monitoring System |
| Grounding | Sistem pembumian sesuai desain |
| Bonding | Pengikatan listrik antarbagian konduktif |
| Power Quality | Karakteristik kualitas suplai listrik |
| Common Point of Failure | Titik kegagalan bersama yang dapat memengaruhi beberapa jalur |

---

## 27. Ringkasan Modul

Poin utama Module 09:

1. Electrical architecture membawa daya dari utility menuju beban IT dan fasilitas.
2. MV switchgear, transformer, dan LV switchgear membentuk bagian penting distribusi utama.
3. Generator dan UPS memiliki fungsi berbeda dalam strategi kontinuitas daya.
4. Battery mendukung UPS sesuai kapasitas dan kondisi sistem.
5. PDU, RPP, busway, dan rack PDU mendistribusikan daya ke downstream load.
6. Redundancy harus dinilai dari keseluruhan arsitektur, bukan jumlah equipment saja.
7. Proteksi, grounding, bonding, dan power quality merupakan aspek penting keselamatan dan keandalan.
8. SLD adalah dokumen utama untuk memahami hubungan dan jalur distribusi.
9. EPMS membantu monitoring sistem Electrical.
10. Commissioning harus membuktikan fungsi equipment dan interface berdasarkan prosedur yang disetujui.

> **Mindset Commissioning Technician:** “Saya harus mampu menelusuri sumber daya, jalur distribusi, proteksi, backup, dan beban yang disuplai. Saya juga harus memahami dampak suatu perubahan atau kegagalan terhadap sistem lain.”

---

## 28. Referensi dan Dokumen Acuan

Gunakan dokumen dan standar sesuai kontrak, desain, serta penerapan proyek:

- Project Electrical Design Basis.
- Approved Electrical Single Line Diagram (SLD).
- Electrical Load List dan Equipment Schedule.
- Short-Circuit Study.
- Protection Coordination Study.
- Arc-Flash Study.
- Grounding and Bonding Drawings.
- Cable Schedule dan Wiring Diagrams.
- Approved Vendor Submittals.
- Transformer, switchgear, generator, UPS, dan battery OEM manuals.
- Approved ITP, pre-commissioning checklist, startup procedure, FPT, dan IST procedure.
- EPMS point list dan monitoring architecture.
- Applicable IEC, IEEE, NFPA, local electrical codes, dan standar lain yang secara resmi diadopsi proyek.

**Catatan akhir:** Daftar standar di atas merupakan kategori referensi, bukan pernyataan bahwa seluruhnya otomatis berlaku pada setiap proyek. Edisi dan standar yang berlaku harus dikonfirmasi melalui kontrak, spesifikasi, regulasi setempat, dan dokumen proyek.
