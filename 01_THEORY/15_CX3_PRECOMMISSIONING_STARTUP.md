[15_CX3_PRECOMMISSIONING_STARTUP.md](https://github.com/user-attachments/files/36975791/15_CX3_PRECOMMISSIONING_STARTUP.md)
# MODUL 15 — Cx3: PRE-COMMISSIONING & STARTUP
## Panduan Teori dan Praktik untuk Commissioning Technician Data Center

> **Tujuan modul:** memahami bagaimana sistem dan peralatan dipersiapkan sebelum dioperasikan, bagaimana proses startup dikendalikan, apa yang harus diverifikasi oleh Commissioning Technician, serta bagaimana keselamatan dan dokumentasi dijaga.
>
> **Catatan penting:** pembagian Cx1–Cx5 dalam modul ini mengikuti kerangka pembelajaran repository. Istilah, batas pekerjaan, urutan, dan penamaan tahap Commissioning dapat berbeda antarproyek. Selalu ikuti Commissioning Plan, kontrak, ITP, prosedur yang disetujui, arahan Cx Authority/Commissioning Lead, dan manual OEM yang berlaku di proyek.

---

# 1. Learning Objectives

Setelah mempelajari modul ini, Anda diharapkan mampu:

1. Menjelaskan pengertian Cx3, Pre-Commissioning, dan Startup.
2. Membedakan Pre-Commissioning, Startup, dan Functional Performance Testing (FPT).
3. Memahami persyaratan kesiapan sebelum sistem boleh dioperasikan.
4. Mengidentifikasi dokumen dan bukti pemeriksaan yang harus tersedia.
5. Memahami aspek kesiapan Mechanical, Electrical, Plumbing, Instrumentation, dan Control.
6. Menjelaskan peran Commissioning Technician selama persiapan dan startup.
7. Mengenali kondisi yang mengharuskan pekerjaan ditunda atau dihentikan.
8. Membuat catatan lapangan dan laporan temuan yang dapat ditelusuri.

---

# 2. Memahami Cx3

## 2.1 Apa itu Cx3?

Dalam kerangka pembelajaran ini, **Cx3 adalah tahap Pre-Commissioning dan Startup**. Pada tahap ini, peralatan atau sistem yang telah dipasang dan diverifikasi pada tahap sebelumnya dipersiapkan agar dapat dioperasikan secara terkendali.

Cx3 bukan sekadar menekan tombol ON. Sebelum startup, tim harus memastikan bahwa:

- Instalasi telah dinyatakan cukup lengkap untuk aktivitas yang direncanakan.
- Pemeriksaan dan pengujian pendahuluan yang dipersyaratkan telah selesai.
- Dokumen, prosedur, dan izin kerja tersedia serta disetujui.
- Sistem pendukung dan utilitas yang diperlukan siap.
- Personel yang terlibat kompeten dan memiliki otorisasi yang sesuai.
- Risiko telah dinilai dan pengendalian keselamatan diterapkan.
- Temuan kritis yang menghalangi pengoperasian telah ditutup.

Startup hanya dilakukan oleh personel yang berwenang sesuai prosedur proyek dan ketentuan OEM. Commissioning Technician dapat bertugas mengamati, memeriksa, mencatat, mengumpulkan bukti, atau melaksanakan pekerjaan tertentu jika memang memiliki kompetensi dan otorisasi.

## 2.2 Posisi Cx3 dalam siklus Commissioning

```text
Cx1                 Cx2                     Cx3
Factory             Installation            Pre-Commissioning
Verification  --->  Verification      --->  & Startup
(FAT)               (Site Installation)     (Readiness & Operation)
                                                |
                                                v
                                      Cx4 — Functional
                                      Performance Testing
                                                |
                                                v
                                      Cx5 — Integrated
                                      Systems Testing
```

Diagram tersebut adalah gambaran pembelajaran, bukan urutan universal untuk semua proyek. Beberapa aktivitas dapat tumpang tindih atau ditempatkan pada tahap berbeda berdasarkan strategi Commissioning proyek.

## 2.3 Hasil yang diharapkan dari Cx3

Hasil Cx3 umumnya berupa bukti bahwa:

- Peralatan telah melewati pemeriksaan kesiapan yang diwajibkan.
- Pemeriksaan atau pengujian Pre-Commissioning yang relevan telah direkam.
- Startup dilakukan sesuai prosedur yang disetujui.
- Parameter operasi awal dan kondisi abnormal dicatat.
- Defisiensi yang ditemukan didaftarkan dan ditindaklanjuti.
- Sistem dinyatakan siap untuk tahapan pengujian berikutnya jika seluruh persyaratan pelepasan terpenuhi.

Status “berhasil startup” tidak otomatis berarti sistem telah lulus FPT atau IST.

---

# 3. Tiga Istilah yang Harus Dibedakan

| Aktivitas | Fokus utama | Pertanyaan yang dijawab | Contoh bukti |
|---|---|---|---|
| Pre-Commissioning | Memastikan kesiapan sebelum pengoperasian | Apakah instalasi, pemeriksaan awal, utilitas, dokumen, dan pengamanan sudah siap? | Checklist readiness, hasil pemeriksaan, rekaman flushing, sertifikat kalibrasi |
| Startup | Mengoperasikan peralatan untuk pertama kali atau setelah kondisi tertentu, sesuai prosedur | Apakah peralatan dapat dimulai dan beroperasi dalam kondisi awal yang terkendali? | Startup record, log parameter awal, alarm/event, laporan OEM |
| FPT (umumnya Cx4) | Membuktikan fungsi dan kinerja terhadap persyaratan | Apakah sistem memenuhi fungsi, urutan operasi, respons, dan kriteria penerimaan yang disetujui? | Functional test script, hasil pengujian, trend, witness record |

**Contoh sederhana — pompa chilled water:**

- Pre-Commissioning: memeriksa instalasi, kebersihan jalur, kesiapan pelumasan, valve line-up sesuai prosedur, dan ketersediaan dokumen uji.
- Startup: pompa dioperasikan oleh personel berwenang berdasarkan prosedur OEM/proyek dan kondisi operasi awal direkam.
- FPT: fungsi kontrol, respons terhadap perubahan kondisi, alarm, duty/standby, dan kinerja yang ditentukan diuji melalui prosedur FPT yang disetujui.

---

# 4. Dokumen Acuan Sebelum Pre-Commissioning dan Startup

Commissioning Technician perlu mengetahui dokumen yang menjadi dasar pekerjaan. Jangan menggunakan dokumen lama atau salinan yang status revisinya tidak jelas.

| Dokumen | Kegunaan |
|---|---|
| Commissioning Plan | Menjelaskan strategi, lingkup, tahapan, peran, dan pengendalian Commissioning |
| Approved ITP | Menjelaskan inspeksi, pengujian, titik pemeriksaan, dan rekaman yang diwajibkan |
| Approved Method Statement | Menjelaskan metode pelaksanaan pekerjaan |
| Approved Test / Startup Procedure | Menjelaskan metode pengujian atau startup yang harus diikuti |
| OEM Operation & Maintenance Manual | Memberikan persyaratan pabrikan untuk instalasi, pengoperasian, batas operasi, dan pemeliharaan |
| Approved Drawings | Menjadi acuan konfigurasi dan instalasi yang disetujui |
| Single Line Diagram (SLD) | Menunjukkan arsitektur dan hubungan sistem kelistrikan |
| P&ID | Menunjukkan jalur proses, instrumen, dan komponen perpipaan |
| Equipment Datasheet | Menunjukkan karakteristik dan persyaratan peralatan |
| Inspection Records | Menunjukkan hasil pemeriksaan instalasi |
| Test Certificates / Reports | Menunjukkan hasil pengujian sebelumnya |
| Calibration Certificates | Menunjukkan status kalibrasi instrumen ukur |
| Risk Assessment / JSA | Mengidentifikasi bahaya, risiko, dan pengendaliannya |
| Permit to Work (PTW) | Mengendalikan pekerjaan sesuai sistem izin proyek |
| LOTO Records | Menunjukkan pengendalian sumber energi berbahaya sesuai prosedur |
| Deficiency / Punch List | Menunjukkan temuan yang masih terbuka dan status tindak lanjutnya |

### 4.1 Pemeriksaan dokumen oleh Technician

Sebelum ikut dalam aktivitas, pastikan:

- Nomor dokumen dan revisinya sesuai register proyek.
- Status dokumen mengizinkan penggunaannya untuk pekerjaan tersebut.
- Nama/tag peralatan cocok dengan peralatan di lapangan.
- Prosedur sesuai tipe dan konfigurasi peralatan.
- Kriteria penerimaan tertulis dan memiliki sumber yang jelas.
- Formulir pencatatan tersedia.
- Perubahan atau penyimpangan telah melalui proses persetujuan yang berlaku.

Jika ada konflik antara gambar, spesifikasi, prosedur, dan kondisi aktual, jangan memilih sendiri dokumen yang dianggap benar. Catat konflik dan eskalasikan melalui jalur proyek.

---

# 5. Readiness: Gerbang Sebelum Startup

## 5.1 Apa yang dimaksud readiness?

**Readiness** adalah proses memastikan bahwa semua persyaratan yang diperlukan untuk aktivitas tertentu telah terpenuhi sebelum pekerjaan dilanjutkan.

Readiness harus spesifik terhadap:
- Peralatan yang akan diperiksa atau dioperasikan.
- Lingkup aktivitas.
- Batas sistem dan interface.
- Kondisi operasi yang direncanakan.
- Personel dan otorisasi.
- Risiko serta pengendalian keselamatan.

Satu area yang terlihat selesai belum tentu berarti seluruh sistem siap startup. Contohnya, pompa mungkin telah terpasang, tetapi jalur pipa belum selesai dibersihkan atau sistem kontrol belum siap.

## 5.2 Kategori readiness

```text
                  STARTUP READINESS
                         |
       +-----------------+-----------------+
       |                 |                 |
   Mechanical         Electrical         Controls
       |                 |                 |
   Piping, pump,      Supply, cable,      Instrument,
   valve, fluid       grounding,          interlock,
   cleanliness        protection          communication
       |                 |                 |
       +-----------------+-----------------+
                         |
                  Documentation
                  Safety & Permit
                  Utilities & Interfaces
                         |
                         v
               Authorized Readiness Review
                         |
               +---------+---------+
               |                   |
             READY              NOT READY
               |                   |
        Proceed only per       Resolve issues,
        approved procedure     record and review
```

## 5.3 Readiness bukan formalitas

Readiness review mencegah situasi seperti:
- Peralatan dijalankan ketika pelindung mekanis belum terpasang.
- Pompa dijalankan ketika kondisi jalur belum siap.
- Panel dienergize tanpa izin atau otorisasi.
- Sistem kontrol belum memiliki status input/output yang dapat dipercaya.
- Pekerjaan dilakukan ketika personel lain masih bekerja pada bagian sistem yang sama.
- Sumber energi tersimpan belum dikendalikan.

---

# 6. Mechanical Pre-Commissioning Readiness

Bagian Mechanical mencakup peralatan berputar, sistem pendingin, perpipaan, valve, dan komponen mekanis lainnya. Lingkup aktual mengikuti pembagian paket proyek.

## 6.1 Pemeriksaan umum peralatan mekanis

Periksa bukti dan kondisi yang relevan, misalnya:

- Tag number dan identitas peralatan sesuai dokumen.
- Peralatan terpasang pada lokasi dan orientasi yang disetujui.
- Fondasi, support, anchor, dan mounting telah diperiksa.
- Clearance untuk akses operasi dan pemeliharaan tersedia.
- Komponen yang memerlukan pelindung telah memiliki guard.
- Tidak terlihat kerusakan atau benda asing yang mengganggu.
- Label, arah aliran, dan identifikasi tersedia sesuai persyaratan.
- Catatan alignment tersedia jika dipersyaratkan.
- Catatan pelumasan tersedia jika dipersyaratkan.
- Koneksi dan interface dengan sistem lain telah diperiksa.

Technician tidak boleh menyatakan alignment, kekuatan fondasi, atau kondisi internal peralatan memenuhi syarat hanya berdasarkan pengamatan visual. Gunakan rekaman pengukuran dan pemeriksaan oleh personel yang kompeten.

## 6.2 Kesiapan sistem perpipaan

Sebelum sistem dijalankan, status perpipaan perlu ditinjau sesuai prosedur dan lingkup proyek.

| Item | Hal yang perlu diverifikasi |
|---|---|
| Pipe routing | Jalur sesuai gambar yang disetujui |
| Pipe support | Support, hanger, dan restraint terpasang sesuai desain |
| Flange / joint | Sambungan dan gasket diperiksa sesuai prosedur |
| Valve | Identitas, orientasi, akses, dan status line-up diverifikasi |
| Strainer | Status pemasangan dan kebersihan diverifikasi |
| Vent dan drain | Ketersediaan dan kondisi sesuai desain/prosedur |
| Flushing | Rekaman flushing dan kriteria penyelesaian tersedia jika dipersyaratkan |
| Pressure / leak test | Laporan pengujian tersedia dan diterima sesuai prosedur |
| Insulation | Pemasangan dan penyelesaian sesuai lingkup yang disyaratkan |
| Water treatment | Persyaratan kualitas air dan treatment diverifikasi oleh pihak berwenang |

### Mengapa flushing penting?

Flushing bertujuan menghilangkan kontaminan dari jalur perpipaan, sesuai metode dan kriteria proyek. Partikel, kerak, sisa material, atau kotoran dapat merusak komponen seperti pompa, valve, heat exchanger, dan strainer.

Commissioning Technician memeriksa:
- Apakah prosedur flushing yang disetujui tersedia.
- Apakah batas jalur dan komponen yang dikecualikan jelas.
- Apakah hasil dan rekaman flushing tersedia.
- Apakah kriteria penerimaan dipenuhi berdasarkan prosedur proyek.
- Apakah sistem telah dikembalikan ke konfigurasi yang benar setelah aktivitas.

Jangan menentukan sendiri kecepatan aliran, durasi, kualitas air, atau kriteria kebersihan. Gunakan prosedur proyek dan persyaratan OEM.

## 6.3 Kesiapan pompa

Contoh hal yang perlu ditinjau sebelum startup pompa:

- Identitas pompa dan motor sesuai dokumen.
- Fondasi dan mounting telah diterima.
- Catatan alignment tersedia jika dipersyaratkan.
- Pelumasan sesuai instruksi OEM.
- Coupling guard terpasang.
- Pipa suction dan discharge siap menurut prosedur.
- Strainer dan valve berada pada kondisi yang ditentukan prosedur.
- Kondisi venting dan priming ditangani sesuai desain/OEM.
- Tidak ada kebocoran atau kondisi abnormal yang belum diselesaikan.
- Sistem kontrol dan proteksi siap.
- Personel yang melakukan startup memiliki otorisasi.

**Penting:** pemeriksaan arah rotasi, pengoperasian motor, dan startup pompa hanya boleh dilakukan oleh personel kompeten dan berwenang melalui prosedur yang disetujui. Modul ini tidak memberikan urutan switching atau instruksi energisasi.

## 6.4 Kesiapan chiller dan CRAH/CRAC

Untuk peralatan pendingin, readiness dapat mencakup:

- Instalasi mekanis dan koneksi utilitas telah diperiksa.
- Jalur chilled water atau refrigerant sesuai tipe peralatan telah siap.
- Persyaratan water quality dan treatment telah ditinjau jika relevan.
- Drain, condensate, dan pembuangan air tersedia sesuai desain.
- Filter dan komponen servis berada dalam kondisi yang disyaratkan.
- Sensor, actuator, dan komunikasi kontrol telah diperiksa.
- Persyaratan minimum flow atau kondisi operasi awal tersedia di dokumen OEM.
- Interface dengan pompa, cooling tower, atau sistem lain telah ditinjau.
- Alarm, interlock, dan permissive yang diperlukan telah diverifikasi sesuai lingkup.

Setiap tipe chiller dan CRAH/CRAC memiliki persyaratan yang berbeda. Ikuti manual OEM dan prosedur yang disetujui.

---

# 7. Electrical Pre-Commissioning Readiness

Pekerjaan kelistrikan memiliki risiko serius, termasuk sengatan listrik dan arc flash. Pemeriksaan, pengujian, switching, dan energisasi hanya boleh dilakukan oleh personel yang kompeten serta memiliki otorisasi sesuai aturan proyek dan hukum yang berlaku.

## 7.1 Pemeriksaan umum

Bukti kesiapan kelistrikan dapat mencakup:

- Panel, switchgear, transformer, UPS, generator, dan peralatan lain memiliki identitas yang benar.
- Instalasi kabel dan terminasi telah diperiksa.
- Cable gland, lug, marking, dan routing sesuai persyaratan.
- Grounding dan bonding memiliki rekaman pemeriksaan/pengujian yang dipersyaratkan.
- Hasil pengujian kabel dan peralatan tersedia jika diwajibkan.
- Status proteksi dan setting telah ditinjau serta disetujui pihak berwenang.
- Interlock mekanis/elektris diperiksa sesuai prosedur.
- Area kerja aman dan akses panel terkendali.
- Penutup, barrier, dan enclosure telah dikembalikan pada kondisi yang disyaratkan.
- Sumber energi dan batas isolasi diketahui.
- Dokumen switching dan izin kerja tersedia jika aktivitas memerlukannya.

## 7.2 Electrical tests: memahami bukti, bukan melakukan tanpa otorisasi

Jenis pemeriksaan atau pengujian yang mungkin dijumpai antara lain:

| Jenis pemeriksaan/pengujian | Tujuan umum | Catatan |
|---|---|---|
| Visual inspection | Memeriksa kondisi fisik dan instalasi | Tidak membuktikan kinerja listrik |
| Continuity test | Memeriksa kesinambungan jalur yang relevan | Metode dan batas penerimaan mengikuti prosedur |
| Insulation resistance test | Menilai kondisi isolasi sesuai metode pengujian | Tegangan uji dan kriteria tidak boleh ditebak |
| Phase sequence / phase identification | Memverifikasi identifikasi atau urutan fasa sesuai kebutuhan | Dilakukan personel berwenang |
| Grounding / bonding test | Memverifikasi aspek pembumian dan bonding | Pengamatan visual saja tidak cukup |
| Protection relay verification | Memverifikasi fungsi/setting proteksi sesuai desain | Memerlukan personel dan prosedur kompeten |
| Functional checks | Memeriksa fungsi kontrol/perintah/status | Dapat beririsan dengan tahap pengujian lain |

Nilai batas, tegangan uji, durasi, torque, setting proteksi, dan metode pengujian harus berasal dari dokumen proyek, standar yang dirujuk, serta OEM. Jangan menggunakan angka dari internet atau proyek lain sebagai acceptance criteria.

## 7.3 Kesiapan UPS

Aspek yang dapat ditinjau sebelum startup UPS:

- Konfigurasi dan rating peralatan sesuai dokumen.
- Input, output, bypass, dan jalur distribusi telah diverifikasi.
- Baterai dan battery cabinet telah diperiksa sesuai persyaratan OEM.
- Kondisi lingkungan dan ventilasi sesuai kebutuhan peralatan.
- Grounding dan koneksi telah memiliki bukti pemeriksaan.
- Status proteksi, interlock, dan kontrol telah ditinjau.
- Dokumen pengujian sebelumnya tersedia.
- Prosedur startup disetujui dan personel berwenang tersedia.
- Interface dengan downstream distribution dan monitoring telah ditinjau.

**Perhatian baterai:** sistem baterai dapat menyimpan energi berbahaya meskipun sumber AC telah diisolasi. Risiko dapat mencakup short circuit, arc, panas, bahan kimia, dan gas. Ikuti prosedur OEM, PTW, LOTO, dan ketentuan keselamatan baterai.

## 7.4 Kesiapan generator

Aspek yang dapat ditinjau:

- Instalasi mekanis dan elektris telah diperiksa.
- Sistem bahan bakar, pelumasan, pendinginan, intake, dan exhaust siap sesuai prosedur.
- Ventilasi dan pembuangan gas buang memenuhi persyaratan lokasi.
- Battery starting system telah diperiksa.
- Kebocoran bahan bakar, oli, atau coolant tidak dibiarkan tanpa penyelesaian.
- Interface kontrol dan alarm telah diverifikasi.
- Persyaratan load bank atau pengujian lain telah direncanakan secara formal.
- Area operasi dan pengendalian kebisingan/gas buang telah ditangani.

Startup dan pengujian generator dapat melibatkan energi listrik, bahan bakar, permukaan panas, gas buang, serta komponen bergerak. Pelaksanaan hanya oleh personel yang berwenang sesuai prosedur.

---

# 8. Instrumentation, Controls, BMS, dan EPMS Readiness

Sistem kontrol yang belum siap dapat menyebabkan peralatan tidak merespons dengan benar atau operator menerima informasi yang salah.

## 8.1 Pemeriksaan instrumen

Contoh item:
- Tag instrumen cocok dengan instrument list dan P&ID.
- Lokasi dan orientasi pemasangan sesuai kebutuhan pengukuran.
- Sensor/transmitter memiliki identitas dan rentang yang sesuai dokumen.
- Sertifikat kalibrasi tersedia dan masih berlaku sesuai ketentuan proyek.
- Impulse line, tubing, atau koneksi instrumen telah diperiksa jika relevan.
- Kabel dan termination telah diperiksa.
- Status loop check dan point-to-point tersedia.

## 8.2 Point-to-point dan loop check

**Point-to-point check** memverifikasi bahwa sinyal dari titik lapangan terhubung ke kanal atau titik sistem kontrol yang benar.

**Loop check** memverifikasi rangkaian pengukuran atau kontrol sesuai lingkup prosedur, dari perangkat lapangan hingga sistem penerima/aksi yang ditetapkan.

Contoh alur konseptual:

```text
Temperature Sensor
       |
       v
Transmitter / Signal
       |
       v
Field Cable
       |
       v
I/O Module / Controller
       |
       v
BMS Display / Alarm / Logic
```

Technician dapat memeriksa bukti bahwa:
- Tag dan deskripsi point cocok.
- Nilai atau status tampil pada point yang benar.
- Engineering unit dan skala sesuai dokumen.
- Alarm dan status ditampilkan sesuai cause-and-effect yang disetujui.
- Komunikasi dan kualitas sinyal memenuhi kriteria proyek.

Pengujian output yang dapat menggerakkan peralatan harus dikendalikan melalui prosedur, koordinasi, dan otorisasi yang sesuai.

## 8.3 Interlock, permissive, dan alarm

- **Permissive:** kondisi yang harus terpenuhi agar suatu perintah atau operasi diizinkan.
- **Interlock:** logika atau mekanisme yang mencegah tindakan tertentu ketika kondisi yang ditentukan terjadi.
- **Alarm:** pemberitahuan kondisi yang memerlukan perhatian atau tindakan operator.
- **Feedback:** informasi yang menunjukkan status aktual atau respons perangkat.

Jangan mengubah logika, bypass interlock, atau memaksa output hanya untuk membuat pengujian berjalan. Perubahan harus melalui persetujuan, pengendalian risiko, dan prosedur proyek.

---

# 9. Proses Startup: Gambaran Umum yang Terkendali

Startup adalah aktivitas berisiko dan sangat spesifik terhadap peralatan. Bagian ini menjelaskan kerangka pengendalian, **bukan instruksi switching atau urutan operasi teknis**.

## 9.1 Tahapan konseptual

```text
1. Review dokumen dan prosedur
             |
             v
2. Confirm readiness dan open items
             |
             v
3. Pre-start coordination / toolbox talk
             |
             v
4. Confirm permit, isolation boundary,
   personnel, communication, emergency plan
             |
             v
5. Authorized personnel execute approved
   OEM / project startup procedure
             |
             v
6. Observe, monitor, and record
   within assigned role
             |
             v
7. Review abnormal conditions / alarms
             |
             v
8. Record outcome, deficiencies,
   and required follow-up
             |
             v
9. Formal status review / release decision
```

## 9.2 Pre-start meeting

Sebelum startup, tim yang berwenang perlu memastikan:
- Tujuan dan batas aktivitas dipahami.
- Peralatan dan sistem yang terlibat teridentifikasi.
- Pembagian peran dan otoritas jelas.
- Izin kerja dan risk assessment sesuai.
- Status LOTO/isolation dikelola sesuai prosedur.
- Komunikasi dan jalur eskalasi tersedia.
- Area kerja dan akses dikendalikan.
- Kondisi darurat dan stop-work criteria dipahami.
- Personel lain yang terdampak telah diberi informasi.

## 9.3 Monitoring selama startup

Sesuai peran dan prosedur, Technician dapat membantu mengamati dan merekam:
- Waktu aktivitas dan identitas peralatan.
- Status awal yang relevan.
- Alarm atau event yang muncul.
- Indikasi kebocoran, getaran, suara, bau, atau panas abnormal.
- Nilai parameter yang diminta oleh prosedur.
- Respons kontrol yang diamati.
- Kondisi yang menyebabkan aktivitas dihentikan atau ditunda.

Jangan menyentuh, membuka, mengatur, atau mengoperasikan peralatan di luar tugas dan otorisasi. Jika melihat kondisi berbahaya atau abnormal, segera komunikasikan dan ikuti prosedur stop-work/escalation.

---

# 10. Contoh Peralatan dan Fokus Cx3

Tabel berikut adalah gambaran area perhatian. Ini bukan checklist lengkap atau prosedur startup.

| Peralatan | Fokus readiness | Bukti yang mungkin diperlukan |
|---|---|---|
| Pump | Jalur fluida, kebersihan, alignment record, lubrication, guard, kontrol | Inspection record, flushing record, alignment/lubrication record, approved startup procedure |
| Chiller | Mechanical/electrical readiness, water/refrigerant circuit sesuai tipe, control interface | OEM checklist, installation records, water treatment records, controls checks |
| CRAH/CRAC | Power, airflow path, filter, drain, sensors, control | Inspection record, calibration/loop records, OEM startup report |
| UPS | Input/output/bypass configuration, battery readiness, grounding, protection, controls | Electrical test records, battery inspection, approved startup report |
| Generator | Fuel, lubrication, cooling, exhaust, starting system, controls | Mechanical/electrical inspection, fuel-system records, OEM startup report |
| Transformer | Installation, connections, grounding, protection, test records | Inspection and electrical test reports, approved energization documentation |
| Switchgear | Installation, bus/termination, protection, interlocks, enclosure | Inspection records, test reports, protection review, switching authorization |

## 10.1 Contoh: pompa chilled water

Bayangkan pompa telah selesai dipasang. Tim ingin memulai proses Pre-Commissioning.

Technician tidak langsung menganggap pompa siap hanya karena motor dan pipa sudah terlihat terpasang. Ia perlu memeriksa bukti dan status, antara lain:
1. Tag pompa sesuai daftar peralatan.
2. Inspection record instalasi tersedia.
3. Catatan alignment dan pelumasan tersedia jika diwajibkan.
4. Guard dan akses aman.
5. Status jalur pipa, flushing, strainer, vent, drain, serta valve line-up telah dikonfirmasi sesuai prosedur.
6. Sistem kontrol dan proteksi memiliki bukti kesiapan.
7. Prosedur startup yang disetujui tersedia.
8. Izin, risk assessment, komunikasi, dan personel berwenang telah dikonfirmasi.

Jika salah satu persyaratan kritis belum terpenuhi, statusnya tidak boleh dipaksakan menjadi READY. Catat kekurangan dan eskalasikan.

## 10.2 Contoh: UPS

UPS sudah terpasang, tetapi status pemeriksaan baterai belum lengkap. Dalam kondisi ini, Technician tidak boleh menyimpulkan bahwa UPS siap startup hanya karena panel dan kabel telah selesai.

Tindakan yang tepat:
- Periksa persyaratan readiness pada prosedur yang disetujui.
- Identifikasi dokumen atau pemeriksaan baterai yang belum tersedia.
- Catat sebagai outstanding item/hold sesuai proses proyek.
- Informasikan kepada Commissioning Lead dan pihak terkait.
- Tunggu verifikasi dan keputusan pelepasan dari pihak berwenang.

---

# 11. Peran Commissioning Technician pada Cx3

Peran aktual mengikuti job description, kompetensi, otorisasi, dan pembagian kerja proyek.

## 11.1 Sebelum aktivitas

- Membaca prosedur, gambar, ITP, dan dokumen terkait.
- Memastikan identitas peralatan dan batas lingkup.
- Menyiapkan checklist dan formulir pencatatan.
- Memeriksa status dokumen dan rekaman sebelumnya.
- Mengikuti toolbox talk dan memahami risiko.
- Memastikan alat ukur yang digunakan sesuai dan status kalibrasinya dapat diterima.

## 11.2 Selama aktivitas

- Melaksanakan pemeriksaan yang ditugaskan.
- Mengamati pekerjaan personel berwenang sesuai rencana witness/hold point.
- Mencatat kondisi aktual dan hasil yang dapat dibuktikan.
- Mengambil foto jika diizinkan oleh kebijakan proyek.
- Melaporkan deviasi, kondisi abnormal, dan risiko.
- Tidak mengambil alih kewenangan switching atau startup tanpa penunjukan dan otorisasi.

## 11.3 Setelah aktivitas

- Memastikan formulir dan data terisi.
- Memeriksa identitas alat ukur dan status kalibrasi jika relevan.
- Mengumpulkan bukti pendukung.
- Mencatat deficiency dan status tindak lanjut.
- Mengirimkan rekaman melalui sistem dokumentasi proyek.
- Tidak mengubah hasil pengujian agar tampak memenuhi kriteria.

## 11.4 Contoh batas tanggung jawab

| Aktivitas | Peran Technician yang mungkin | Batas penting |
|---|---|---|
| Review dokumen | Memeriksa kelengkapan dan revisi | Konflik teknis dieskalasikan |
| Visual readiness inspection | Memeriksa item yang ditugaskan | Tidak menggantikan pengujian khusus |
| Menyaksikan pengujian | Mengamati dan merekam | Mengikuti ITP dan arahan witness |
| Pengukuran teknis | Melaksanakan jika kompeten dan ditugaskan | Metode dan alat harus disetujui |
| Switching / energization | Mendukung sesuai penugasan | Hanya oleh personel berwenang |
| Startup equipment | Mengamati/mencatat atau melaksanakan jika berwenang | Wajib mengikuti OEM dan prosedur proyek |
| Acceptance / release | Menyediakan bukti | Keputusan oleh pihak yang ditetapkan proyek |

---

# 12. Safety: Bahaya Utama pada Cx3

Cx3 dapat memperkenalkan energi dan kondisi operasi yang sebelumnya belum ada. Karena itu, pengendalian keselamatan harus menjadi bagian dari readiness.

## 12.1 Electrical hazards

Potensi bahaya:
- Electric shock.
- Arc flash dan arc blast.
- Energi tersimpan pada kapasitor atau baterai.
- Backfeed dari sumber lain.
- Energization yang tidak terkoordinasi.

Pengendalian:
- Ikuti PTW, LOTO, switching procedure, dan batas otorisasi.
- Verifikasi status isolasi oleh personel yang ditunjuk.
- Gunakan PPE dan batas pendekatan sesuai penilaian risiko.
- Jangan membuka enclosure atau melakukan pengukuran live tanpa kewenangan dan prosedur khusus.
- Pastikan sumber alternatif dan backfeed telah dipertimbangkan.

## 12.2 Mechanical hazards

Potensi bahaya:
- Shaft, coupling, fan, belt, dan bagian berputar.
- Start otomatis dari sistem kontrol.
- Getaran atau komponen lepas.
- Permukaan panas.

Pengendalian:
- Pastikan guard terpasang.
- Kendalikan energi sesuai prosedur.
- Pastikan personel dan benda kerja berada di luar area bahaya.
- Komunikasikan status auto/manual dan remote/local sesuai prosedur.
- Jangan menganggap peralatan aman hanya karena sedang berhenti.

## 12.3 Pressure and fluid hazards

Potensi bahaya:
- Tekanan tersimpan.
- Pelepasan fluida panas/dingin.
- Kebocoran atau semburan dari sambungan.
- Pelepasan energi ketika membuka drain atau vent.

Pengendalian:
- Ikuti prosedur depressurization dan isolation yang disetujui.
- Jangan membuka sambungan atau fitting yang masih bertekanan.
- Pastikan jalur pembuangan aman.
- Gunakan PPE sesuai material dan kondisi fluida.

## 12.4 Chemical and water-treatment hazards

Potensi bahaya:
- Bahan kimia treatment.
- Cairan korosif atau iritan.
- Paparan saat pengisian, sampling, atau penanganan tumpahan.

Pengendalian:
- Baca SDS.
- Gunakan PPE dan prosedur penanganan bahan kimia.
- Pastikan eyewash/shower dan spill response tersedia sesuai penilaian risiko.
- Hanya personel terlatih yang menangani bahan kimia.

## 12.5 Generator, fuel, dan exhaust

Potensi bahaya:
- Bahan bakar mudah terbakar.
- Gas buang berbahaya.
- Permukaan panas.
- Kebisingan.
- Komponen bergerak.

Pengendalian:
- Pastikan ventilasi dan exhaust sesuai desain.
- Kendalikan sumber penyalaan.
- Ikuti prosedur fuel handling.
- Batasi akses area dan gunakan perlindungan pendengaran jika diwajibkan.
- Jangan menjalankan generator di area yang tidak memiliki pengendalian gas buang memadai.

## 12.6 Stop-work conditions

Aktivitas harus dihentikan atau tidak dimulai dan segera dieskalasikan jika, misalnya:
- Izin kerja atau prosedur yang diwajibkan tidak tersedia.
- Personel tidak memiliki otorisasi atau kompetensi yang diperlukan.
- Batas isolasi/LOTO tidak jelas.
- Ada orang yang masih bekerja pada area atau sistem yang akan dioperasikan.
- Ditemukan kerusakan, kebocoran, bau terbakar, suara, getaran, atau panas abnormal.
- Guard, barrier, atau proteksi keselamatan tidak tersedia.
- Komunikasi antara pihak terkait gagal.
- Kondisi aktual berbeda secara material dari prosedur yang disetujui.
- Ada alarm atau kondisi yang menunjukkan risiko terhadap manusia/peralatan.

Ikuti prosedur stop-work dan emergency response proyek. Jangan mencoba memperbaiki atau melanjutkan aktivitas di luar kewenangan.

---

# 13. Deficiency, Hold Point, dan Retest

## 13.1 Deficiency pada Cx3

Contoh:
- Dokumen test report belum tersedia.
- Guard pompa belum terpasang.
- Rekaman flushing belum diterima.
- Sertifikat kalibrasi instrumen tidak tersedia.
- Label kabel atau instrumen tidak sesuai.
- Alarm penting belum diverifikasi.
- Ditemukan kebocoran.
- Status baterai belum dinyatakan siap sesuai prosedur.

Setiap temuan harus ditulis secara faktual, spesifik, dan dapat ditindaklanjuti.

## 13.2 Contoh penulisan deficiency

**Kurang baik:**

> Pompa belum bagus dan belum siap.

**Lebih baik:**

> Pada pemeriksaan readiness pompa CHWP-01, coupling guard belum terpasang pada saat inspeksi. Kondisi ini belum memenuhi item keselamatan pada checklist/prosedur yang berlaku. Startup readiness ditahan untuk item tersebut sampai guard terpasang dan diverifikasi. Foto dan referensi checklist dilampirkan.

Contoh tersebut hanya ilustrasi penulisan. Referensi dan klasifikasi temuan harus mengikuti sistem proyek.

## 13.3 Hold point

Hold point adalah titik pemeriksaan yang tidak boleh dilewati sebelum persetujuan atau pelepasan yang ditentukan diperoleh. Hold point dapat ditetapkan dalam ITP atau prosedur proyek.

Jika Technician menemukan hold point belum dilepas:
- Jangan melanjutkan aktivitas yang dibatasi.
- Informasikan kepada pihak yang bertanggung jawab.
- Catat status dan bukti yang tersedia.
- Tunggu release formal sesuai proses proyek.

## 13.4 Retest

Setelah perbaikan:
1. Periksa tindakan korektif dan bukti penyelesaiannya.
2. Tentukan apakah pemeriksaan ulang atau pengujian ulang diperlukan.
3. Gunakan prosedur dan kriteria penerimaan yang disetujui.
4. Catat hasil retest dan referensi temuan awal.
5. Pastikan status temuan diperbarui oleh pihak yang berwenang.

Menutup temuan administratif tidak selalu berarti pengujian teknis telah lulus.

---

# 14. Dokumentasi dan Records Cx3

Dokumentasi membuktikan apa yang diperiksa, siapa yang melaksanakan, prosedur apa yang digunakan, dan hasil yang diperoleh.

## 14.1 Contoh dokumen/rekaman

- Pre-Commissioning checklist.
- Equipment readiness checklist.
- Mechanical completion record.
- Electrical completion record.
- Flushing dan cleaning records.
- Pressure/leak test reports.
- Alignment dan lubrication records.
- Electrical test reports.
- Grounding/bonding records.
- Instrument calibration certificates.
- Point-to-point dan loop check records.
- Approved startup procedure.
- Permit dan risk assessment records.
- Startup observation/report.
- Alarm/event log.
- Deficiency/punch list.
- Retest records.
- Release/readiness approval sesuai prosedur proyek.

## 14.2 Contoh format Startup Observation Record

| Field | Isi |
|---|---|
| Project | Nama proyek |
| Area / System | Area dan sistem |
| Equipment Tag | Tag peralatan |
| Date / Time | Tanggal dan waktu |
| Procedure No. / Revision | Nomor dan revisi prosedur |
| Permit Reference | Referensi izin kerja |
| Personnel / Authority | Personel dan pihak berwenang |
| Initial Condition | Kondisi awal yang diamati |
| Observation | Pengamatan faktual |
| Alarm / Event | Alarm atau event yang muncul |
| Abnormal Condition | Kondisi abnormal jika ada |
| Supporting Evidence | Foto, trend, log, atau dokumen |
| Deficiency Reference | Nomor temuan |
| Outcome / Status | Status sesuai kategori proyek |
| Prepared / Reviewed | Nama dan persetujuan sesuai alur proyek |

## 14.3 Prinsip pencatatan yang baik

- Catat fakta, bukan asumsi.
- Gunakan tag peralatan yang tepat.
- Catat tanggal, waktu, lokasi, dan revisi dokumen.
- Tulis satuan dan sumber nilai jika merekam parameter.
- Jangan menghapus atau mengubah data asli tanpa jejak revisi.
- Lampirkan bukti yang relevan dan diizinkan.
- Ikuti aturan document control proyek.

---

# 15. Contoh Checklist Readiness Cx3

> Checklist berikut adalah contoh pembelajaran. Checklist resmi proyek, ITP, prosedur startup, dan persyaratan OEM tetap menjadi acuan.

## 15.1 General readiness

| No. | Pemeriksaan | Status | Catatan |
|---:|---|---|---|
| 1 | Tag peralatan cocok dengan dokumen | | |
| 2 | Gambar dan prosedur revisi yang berlaku tersedia | | |
| 3 | ITP dan checklist terkait tersedia | | |
| 4 | Inspection record sebelumnya tersedia | | |
| 5 | Deficiency kritis yang menghalangi aktivitas telah ditangani | | |
| 6 | PTW dan risk assessment tersedia jika diwajibkan | | |
| 7 | Personel dan otorisasi telah dikonfirmasi | | |
| 8 | Toolbox talk dan komunikasi telah dilakukan | | |
| 9 | Batas area dan sistem telah ditentukan | | |
| 10 | Emergency response dan stop-work criteria dipahami | | |

## 15.2 Mechanical readiness

| No. | Pemeriksaan | Status | Catatan |
|---:|---|---|---|
| 1 | Instalasi dan mounting telah diperiksa | | |
| 2 | Support dan restraint telah diperiksa | | |
| 3 | Guard dan barrier terpasang | | |
| 4 | Alignment record tersedia jika dipersyaratkan | | |
| 5 | Lubrication record tersedia jika dipersyaratkan | | |
| 6 | Piping cleanliness/flushing record tersedia jika relevan | | |
| 7 | Pressure/leak test record tersedia jika dipersyaratkan | | |
| 8 | Valve line-up dikonfirmasi sesuai prosedur | | |
| 9 | Vent/drain/strainer status dikonfirmasi | | |
| 10 | Tidak ada kondisi abnormal terbuka yang menghalangi startup | | |

## 15.3 Electrical readiness

| No. | Pemeriksaan | Status | Catatan |
|---:|---|---|---|
| 1 | Electrical installation record tersedia | | |
| 2 | Cable/termination inspection selesai | | |
| 3 | Grounding/bonding records tersedia | | |
| 4 | Test reports yang dipersyaratkan tersedia | | |
| 5 | Protection review/approval tersedia jika diwajibkan | | |
| 6 | Enclosure, cover, barrier, dan label sesuai | | |
| 7 | Isolation boundary dan sumber energi diketahui | | |
| 8 | PTW/LOTO/switching documents tersedia jika relevan | | |
| 9 | Personel switching/energization berwenang tersedia | | |
| 10 | Area aman dan akses terkendali | | |

## 15.4 Controls readiness

| No. | Pemeriksaan | Status | Catatan |
|---:|---|---|---|
| 1 | Instrument tag dan instrument list sesuai | | |
| 2 | Calibration records tersedia jika dipersyaratkan | | |
| 3 | Point-to-point records tersedia | | |
| 4 | Loop check records tersedia jika dipersyaratkan | | |
| 5 | Alarm dan interlock checks memiliki bukti sesuai lingkup | | |
| 6 | Komunikasi BMS/EPMS diperiksa | | |
| 7 | Perubahan/bypass kontrol memiliki persetujuan formal | | |

## 15.5 Status yang dapat digunakan

Gunakan kategori status yang ditentukan proyek. Jika proyek belum memberikan format untuk latihan, kategori berikut dapat membantu pembelajaran:

- **READY:** persyaratan untuk lingkup aktivitas telah diverifikasi dan dilepas oleh pihak berwenang.
- **NOT READY:** ada persyaratan yang belum terpenuhi.
- **HOLD:** aktivitas tidak boleh dilanjutkan sampai hold point atau isu tertentu dilepas.
- **N/A:** item tidak berlaku untuk lingkup yang diperiksa, dengan alasan dicatat.

Technician tidak boleh menetapkan status pelepasan final jika kewenangan tersebut berada pada Cx Lead, CxA, Owner, OEM, atau pihak lain sesuai proyek.

---

# 16. Studi Kasus

## Case Study 1 — Pompa belum siap

**Situasi:** Pompa chilled water sudah terpasang. Namun, rekaman flushing belum tersedia dan coupling guard belum terpasang. Tim operasi meminta startup segera dilakukan.

**Pertanyaan:**
1. Apakah pompa dapat dinyatakan READY?
2. Apa yang harus dilakukan Technician?
3. Bukti apa yang perlu diminta?

**Pembahasan:**
1. Belum dapat dinyatakan READY untuk aktivitas yang mensyaratkan dua item tersebut.
2. Catat kondisi aktual, informasikan kepada Commissioning Lead, dan ikuti proses hold/deficiency proyek.
3. Minta rekaman flushing yang diterima sesuai prosedur dan bukti pemasangan guard yang telah diverifikasi. Persyaratan tambahan mengikuti dokumen proyek/OEM.

## Case Study 2 — UPS dengan dokumen baterai belum lengkap

**Situasi:** UPS telah selesai dipasang. Tim menemukan dokumen pemeriksaan baterai belum lengkap.

**Pertanyaan:**
1. Mengapa kondisi ini penting?
2. Apakah Technician boleh mengabaikannya karena UPS terlihat normal?
3. Apa tindakan yang tepat?

**Pembahasan:**
1. Baterai merupakan bagian penting dari sistem UPS dan dapat menyimpan energi berbahaya. Persyaratan readiness baterai harus dipenuhi.
2. Tidak. Tampilan visual tidak menggantikan bukti pemeriksaan yang diwajibkan.
3. Catat dokumen yang belum tersedia, eskalasikan, dan tunggu verifikasi serta pelepasan sesuai prosedur proyek.

## Case Study 3 — Alarm muncul saat startup

**Situasi:** Saat startup oleh personel berwenang, muncul alarm yang tidak diperkirakan dalam prosedur.

**Pertanyaan:**
1. Apakah Technician boleh menghapus alarm agar aktivitas berlanjut?
2. Apa yang perlu dicatat?
3. Siapa yang harus diberi informasi?

**Pembahasan:**
1. Tidak. Jangan menghapus, bypass, atau mengabaikan alarm tanpa evaluasi dan otorisasi.
2. Catat waktu, tag peralatan, alarm/event, kondisi yang diamati, dan referensi prosedur.
3. Informasikan kepada operator/personel startup dan Commissioning Lead sesuai jalur komunikasi proyek. Tindakan berikutnya mengikuti prosedur.

## Case Study 4 — Perbedaan gambar dan kondisi lapangan

**Situasi:** Posisi valve aktual berbeda dari gambar yang digunakan tim startup.

**Pertanyaan:**
1. Apakah Technician boleh menentukan sendiri posisi yang benar?
2. Bagaimana cara menangani konflik tersebut?

**Pembahasan:**
Technician tidak boleh menebak atau mengubah konfigurasi berdasarkan asumsi. Catat perbedaan, hentikan aktivitas yang terdampak jika keselamatan atau fungsi dapat terpengaruh, lalu eskalasikan untuk klarifikasi melalui proses document control/technical query proyek.

---

# 17. Latihan Soal

Pilih jawaban paling tepat.

**1. Fokus utama Cx3 dalam modul ini adalah:**

A. Mendesain ulang sistem  
B. Pre-Commissioning dan Startup  
C. Menyusun kontrak pengadaan  
D. Melakukan operasi harian tanpa batas waktu

**2. Apakah keberhasilan startup otomatis membuktikan sistem lulus FPT?**

A. Ya, selalu  
B. Tidak  
C. Hanya jika peralatan baru  
D. Hanya jika tidak ada alarm

**3. Siapa yang boleh melakukan energization atau switching?**

A. Siapa pun yang memahami panel  
B. Commissioning Technician tanpa otorisasi  
C. Personel kompeten dan berwenang sesuai prosedur  
D. Pengunjung proyek

**4. Jika revisi prosedur tidak jelas, Technician sebaiknya:**

A. Menggunakan dokumen yang paling mudah ditemukan  
B. Mengikuti ingatan dari proyek sebelumnya  
C. Menghentikan penggunaan dokumen yang meragukan dan meminta klarifikasi  
D. Mengubah prosedur sendiri

**5. Mengapa flushing penting pada sistem perpipaan?**

A. Untuk memperindah pipa  
B. Untuk membantu menghilangkan kontaminan sesuai prosedur  
C. Untuk menaikkan tekanan tanpa batas  
D. Untuk menggantikan semua inspeksi

**6. Apa yang harus dilakukan jika coupling guard belum terpasang pada peralatan berputar?**

A. Mengabaikannya  
B. Melakukan startup perlahan  
C. Mencatat dan mengeskalasikan; jangan lanjutkan aktivitas yang terhalang  
D. Meminta orang berdiri dekat coupling

**7. Apa fungsi point-to-point check?**

A. Mengukur kapasitas chiller  
B. Memverifikasi hubungan sinyal dari titik lapangan ke titik sistem yang benar  
C. Menguji ketahanan fondasi  
D. Mengukur kualitas bahan bakar

**8. Apakah visual inspection grounding membuktikan nilai tahanan grounding memenuhi syarat?**

A. Ya  
B. Tidak  
C. Selalu untuk instalasi baru  
D. Hanya jika kabel terlihat besar

**9. Jika alarm abnormal muncul selama startup, Technician harus:**

A. Menghapus alarm agar tes selesai  
B. Mencatat dan melaporkan sesuai prosedur  
C. Bypass interlock  
D. Mengubah setting sendiri

**10. Acceptance criteria harus berasal dari:**

A. Perkiraan Technician  
B. Angka dari proyek lain  
C. Dokumen proyek, prosedur yang disetujui, standar yang dirujuk, dan/atau OEM sesuai ketentuan  
D. Hasil pencarian internet tanpa verifikasi

## Kunci Jawaban

| Nomor | Jawaban | Alasan |
|---:|:---:|---|
| 1 | B | Cx3 pada kerangka ini berfokus pada Pre-Commissioning dan Startup |
| 2 | B | FPT adalah pembuktian fungsi/kinerja yang terpisah |
| 3 | C | Switching/energization memerlukan kompetensi dan otorisasi |
| 4 | C | Revisi dokumen harus diklarifikasi |
| 5 | B | Flushing membantu menghilangkan kontaminan sesuai metode |
| 6 | C | Guard merupakan aspek keselamatan penting |
| 7 | B | Point-to-point memeriksa konektivitas titik sinyal |
| 8 | B | Pengujian yang sesuai diperlukan untuk membuktikan nilai |
| 9 | B | Alarm harus dievaluasi dan dilaporkan, bukan dihapus sembarangan |
| 10 | C | Kriteria harus memiliki dasar formal yang dapat ditelusuri |

---

# 18. Glosarium

| Istilah | Arti |
|---|---|
| Pre-Commissioning | Pemeriksaan dan persiapan sebelum pengoperasian |
| Startup | Pengoperasian awal/terkendali sesuai prosedur |
| Readiness | Status kesiapan untuk aktivitas tertentu |
| Mechanical Completion | Status penyelesaian instalasi mekanis sesuai lingkup dan kriteria proyek |
| Energization | Pemberian energi listrik pada peralatan/sistem |
| LOTO | Lockout/Tagout, metode pengendalian energi berbahaya |
| PTW | Permit to Work atau izin kerja |
| JSA | Job Safety Analysis |
| ITP | Inspection and Test Plan |
| OEM | Original Equipment Manufacturer |
| Flushing | Pembersihan jalur fluida menggunakan metode yang ditentukan |
| Strainer | Komponen penyaring partikel pada jalur fluida |
| Alignment | Pemeriksaan keselarasan poros/komponen terkait |
| Lubrication | Pemberian pelumas sesuai persyaratan |
| Point-to-Point Check | Verifikasi koneksi sinyal antar titik |
| Loop Check | Verifikasi rangkaian instrumen/kontrol sesuai prosedur |
| Permissive | Kondisi prasyarat yang mengizinkan operasi |
| Interlock | Mekanisme/logika pengaman yang mencegah tindakan tertentu |
| FPT | Functional Performance Testing |
| IST | Integrated Systems Testing |
| Hold Point | Titik pemeriksaan yang memerlukan pelepasan/persetujuan sebelum lanjut |
| Deficiency | Kekurangan atau ketidaksesuaian yang perlu ditindaklanjuti |

---

# 19. Ringkasan Modul 15

Hal terpenting yang perlu diingat:

1. Cx3 dalam kurikulum ini adalah tahap Pre-Commissioning dan Startup.
2. Pre-Commissioning memeriksa kesiapan; Startup mengoperasikan peralatan secara terkendali; FPT membuktikan fungsi dan kinerja.
3. Startup tidak boleh dilakukan hanya karena instalasi terlihat selesai.
4. Readiness harus mencakup Mechanical, Electrical, Controls, dokumen, personel, utilitas, dan keselamatan.
5. Dokumen yang digunakan harus sesuai revisi dan status persetujuannya.
6. Switching, energization, dan startup hanya dilakukan oleh personel kompeten dan berwenang.
7. Jangan menebak acceptance criteria, nilai pengujian, setting, atau urutan operasi.
8. Catat fakta, alarm, kondisi abnormal, dan deficiency secara objektif.
9. Jika ada kondisi tidak aman, dokumen tidak jelas, atau persyaratan kritis belum terpenuhi, hentikan/tunda aktivitas dan eskalasikan.
10. Keputusan release mengikuti tata kelola dan kewenangan proyek.

## Checklist pemahaman pribadi

- [ ] Saya dapat menjelaskan perbedaan Pre-Commissioning, Startup, dan FPT.
- [ ] Saya memahami dokumen yang perlu ditinjau sebelum startup.
- [ ] Saya dapat mengenali item readiness Mechanical.
- [ ] Saya dapat mengenali item readiness Electrical.
- [ ] Saya memahami fungsi point-to-point dan loop check.
- [ ] Saya memahami batas kewenangan Commissioning Technician.
- [ ] Saya dapat menulis deficiency secara faktual.
- [ ] Saya memahami kapan aktivitas harus ditunda atau dihentikan.

---

# 20. Referensi dan Sumber Acuan

Gunakan dokumen berikut sesuai ketersediaan dan penerapannya pada proyek:

1. Commissioning Plan dan Commissioning Specification proyek.
2. Approved ITP, Method Statement, Test Procedure, dan Startup Procedure.
3. Approved drawings, SLD, P&ID, equipment datasheets, serta instrument list.
4. OEM Installation, Operation & Maintenance Manuals.
5. Risk Assessment/JSA, PTW, LOTO, dan prosedur keselamatan proyek.
6. Standar teknis yang secara eksplisit dirujuk dalam kontrak atau spesifikasi proyek.
7. Catatan FAT, installation verification, dan test records dari tahap sebelumnya.

> **Prinsip akhir:** modul ini adalah bahan belajar. Untuk pekerjaan aktual, dokumen proyek yang berlaku, prosedur yang disetujui, manual OEM, peraturan keselamatan, dan instruksi personel berwenang selalu menjadi acuan. Jangan menggunakan modul ini sebagai pengganti prosedur switching, energization, atau startup peralatan.
