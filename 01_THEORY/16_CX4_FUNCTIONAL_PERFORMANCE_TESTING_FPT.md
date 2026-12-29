[16_CX4_FUNCTIONAL_PERFORMANCE_TESTING_FPT.md](https://github.com/user-attachments/files/36975880/16_CX4_FUNCTIONAL_PERFORMANCE_TESTING_FPT.md)
# MODUL 16 — Cx4: FUNCTIONAL PERFORMANCE TESTING (FPT)
## Panduan Teori dan Praktik untuk Commissioning Technician Data Center

> **Tujuan modul:** memahami cara membuktikan bahwa peralatan dan sistem data center menjalankan fungsi, sequence of operation, respons kontrol, alarm, dan kinerja sesuai persyaratan proyek yang telah disetujui.
>
> **Catatan penting:** pembagian Cx1–Cx5 dalam repository ini merupakan kerangka pembelajaran. Definisi, urutan, dan pembagian pengujian dapat berbeda antarproyek. Commissioning Plan, kontrak, approved ITP, approved Functional Test Procedure, design documents, OEM manuals, serta arahan Cx Authority/Commissioning Lead adalah acuan pekerjaan aktual.
>
> **Batas keselamatan:** modul ini menjelaskan konsep dan tata kelola FPT, bukan instruksi untuk melakukan switching, energization, simulasi gangguan berbahaya, bypass proteksi, atau pengoperasian peralatan. Pengujian hanya dilakukan oleh personel kompeten dan berwenang berdasarkan prosedur yang disetujui, permit, risk assessment, LOTO, dan kontrol keselamatan proyek.

---

# 1. Learning Objectives

Setelah menyelesaikan modul ini, Anda diharapkan mampu:

1. Menjelaskan pengertian, tujuan, dan ruang lingkup Cx4/FPT.
2. Membedakan inspection, Pre-Commissioning, Startup, FPT, dan IST.
3. Memahami hubungan OPR, Basis of Design, Sequence of Operation (SOO), dan test procedure.
4. Memahami struktur Functional Test Procedure dan acceptance criteria.
5. Menjelaskan prinsip pengujian fungsi peralatan Electrical, Mechanical, Plumbing, BMS, dan EPMS.
6. Memahami konsep normal operation, abnormal condition, alarm, interlock, permissive, dan failover.
7. Mengetahui peran Commissioning Technician sebelum, selama, dan setelah FPT.
8. Membuat catatan hasil tes dan deficiency secara objektif.
9. Memahami batas keselamatan dan kewenangan selama pengujian.

---

# 2. Apa Itu Cx4 — Functional Performance Testing?

## 2.1 Definisi

Dalam kerangka repository ini, **Cx4 adalah tahap Functional Performance Testing (FPT)**. FPT merupakan proses pengujian terencana untuk membuktikan bahwa suatu peralatan atau sistem bekerja sesuai fungsi, urutan operasi, respons, dan kriteria penerimaan yang telah ditetapkan.

FPT tidak hanya memeriksa apakah peralatan dapat menyala. FPT menilai apakah fungsi yang dirancang benar-benar berjalan sebagaimana mestinya.

Contoh pertanyaan FPT:
- Apakah pompa beroperasi sesuai perintah kontrol?
- Apakah pompa standby merespons sesuai SOO ketika kondisi yang ditetapkan terjadi?
- Apakah alarm muncul pada kondisi yang telah ditentukan?
- Apakah status peralatan ditampilkan dengan benar pada BMS/EPMS?
- Apakah UPS menjalankan fungsi yang dirancang ketika kondisi input berubah dalam skenario pengujian yang disetujui?
- Apakah sistem pendingin memberikan respons yang ditentukan oleh sequence of operation?

Jawaban harus didukung oleh bukti pengujian, bukan hanya asumsi atau pernyataan bahwa peralatan terlihat normal.

## 2.2 Tujuan FPT

Tujuan umum FPT meliputi:

1. Memverifikasi fungsi peralatan dan sistem.
2. Memeriksa kesesuaian operasi terhadap SOO.
3. Memastikan alarm, status, permissive, dan interlock berfungsi sesuai desain.
4. Memeriksa respons sistem terhadap kondisi yang direncanakan.
5. Mengidentifikasi deviasi sebelum Integrated Systems Testing.
6. Menyediakan bukti objektif untuk keputusan penerimaan dan tahapan berikutnya.

## 2.3 Posisi FPT dalam siklus Commissioning

```text
Cx1                 Cx2                     Cx3
Factory             Installation            Pre-Commissioning
Verification  --->  Verification      --->  & Startup
                                                |
                                                v
                                      Cx4 — FUNCTIONAL
                                      PERFORMANCE TESTING
                                                |
                                                v
                                      Cx5 — INTEGRATED
                                      SYSTEMS TESTING
```

Secara konseptual, FPT membuktikan fungsi peralatan atau sistem pada lingkup yang ditentukan. IST kemudian memeriksa respons lintas sistem terhadap skenario terintegrasi. Namun, pembagian dan urutan aktual mengikuti Commissioning Plan proyek.

---

# 3. Perbedaan Inspection, Pre-Commissioning, Startup, FPT, dan IST

| Tahap/aktivitas | Fokus | Contoh pertanyaan |
|---|---|---|
| Inspection / Cx2 | Apakah instalasi sesuai dokumen dan persyaratan? | Apakah kabel, pipa, support, label, dan peralatan terpasang benar? |
| Pre-Commissioning | Apakah prasyarat operasi telah dipenuhi? | Apakah pemeriksaan, pembersihan, pengujian awal, dokumen, dan izin siap? |
| Startup | Apakah peralatan dapat mulai beroperasi secara terkendali? | Apakah startup dilakukan sesuai prosedur dan kondisi awal tercatat? |
| FPT / Cx4 | Apakah fungsi dan respons sistem sesuai SOO dan kriteria? | Apakah kontrol, alarm, mode operasi, dan fungsi yang ditentukan bekerja? |
| IST / Cx5 | Apakah beberapa sistem berinteraksi dengan benar pada skenario terintegrasi? | Apakah sistem listrik, pendingin, kontrol, dan pendukung merespons sebagai satu kesatuan? |

### Contoh sederhana — sistem pompa chilled water

- **Inspection:** memeriksa instalasi pompa, motor, pipa, valve, support, dan label.
- **Pre-Commissioning:** meninjau rekaman flushing, alignment, pelumasan, pengujian, dan readiness.
- **Startup:** peralatan mulai dioperasikan oleh personel berwenang berdasarkan prosedur.
- **FPT:** menguji fungsi kontrol, mode operasi, alarm, dan respons pompa sesuai SOO.
- **IST:** menguji respons sistem pendingin bersama sistem lain pada skenario gangguan atau perubahan kondisi terintegrasi yang telah disetujui.

---

# 4. Dasar FPT: OPR, Basis of Design, dan Sequence of Operation

FPT yang baik harus memiliki dasar yang jelas. Tim tidak boleh membuat skenario dan acceptance criteria hanya berdasarkan perkiraan.

## 4.1 Owner's Project Requirements (OPR)

OPR menjelaskan kebutuhan dan hasil yang diharapkan Owner dari fasilitas.

Contoh kebutuhan:
- Ketersediaan daya untuk beban kritis.
- Kondisi lingkungan ruang IT sesuai kebutuhan.
- Monitoring kondisi peralatan.
- Alarm yang dapat ditindaklanjuti operator.
- Kemampuan pemeliharaan sesuai strategi redundansi.

## 4.2 Basis of Design (BoD)

BoD menjelaskan dasar teknis yang digunakan untuk menerjemahkan kebutuhan Owner menjadi desain sistem.

Contohnya:
- Arsitektur distribusi listrik.
- Kapasitas dan konfigurasi sistem pendingin.
- Strategi redundansi.
- Filosofi kontrol dan monitoring.
- Asumsi beban dan kondisi desain.

## 4.3 Sequence of Operation (SOO)

**Sequence of Operation** menjelaskan urutan atau logika bagaimana sistem diharapkan beroperasi dalam kondisi tertentu.

Contoh konseptual SOO pompa duty/standby:

```text
Normal condition
      |
      v
Duty pump operates
      |
      v
Controller monitors defined conditions
      |
      +---- Condition remains normal
      |          |
      |          v
      |     Continue operation
      |
      +---- Defined abnormal condition
                 |
                 v
        Alarm / standby response
        according to approved SOO
```

Diagram ini hanya ilustrasi logika. Kondisi pemicu, timer, permissive, urutan, dan respons aktual harus dibaca dari SOO proyek.

## 4.4 Hubungan dokumen

```text
Owner's Project Requirements (OPR)
                |
                v
         Basis of Design
                |
                v
      Design Drawings / Specs
                |
                v
      Sequence of Operation
                |
                v
     Functional Test Procedure
                |
                v
        Test Evidence / Result
                |
                v
      Acceptance / Deficiency
```

Jika hasil tes tidak sesuai ekspektasi, telusuri persyaratan dan dokumen yang menjadi dasar. Jangan langsung mengubah setting atau logika kontrol.

---

# 5. Functional Test Procedure

## 5.1 Apa itu Functional Test Procedure?

Functional Test Procedure adalah dokumen yang menjelaskan bagaimana fungsi sistem akan diverifikasi, termasuk persiapan, kondisi awal, langkah pengujian, expected result, acceptance criteria, tanggung jawab, keselamatan, dan rekaman hasil.

Prosedur harus disetujui melalui alur proyek sebelum digunakan.

## 5.2 Isi umum test procedure

| Bagian | Isi |
|---|---|
| Document control | Nomor dokumen, revisi, status, persetujuan |
| Purpose | Tujuan pengujian |
| Scope | Peralatan, sistem, dan batas pengujian |
| References | OPR, BoD, SOO, drawing, specification, OEM |
| Roles | Pelaksana, witness, reviewer, approver |
| Prerequisites | Persyaratan kesiapan sebelum pengujian |
| Safety | Hazard, risk control, PTW, LOTO, emergency arrangements |
| Test instruments | Alat ukur, identitas, dan status kalibrasi |
| Initial conditions | Kondisi awal sistem sebelum tes |
| Test scenario | Kondisi atau skenario yang akan diverifikasi |
| Expected results | Respons yang diharapkan |
| Acceptance criteria | Kriteria lulus yang memiliki sumber resmi |
| Evidence | Data, trend, screenshot, foto, log, atau rekaman |
| Deficiency handling | Cara mencatat dan menindaklanjuti hasil tidak sesuai |
| Sign-off | Kolom pelaksana, witness, reviewer, dan persetujuan |

## 5.3 Prerequisites

Sebelum FPT, pastikan persyaratan yang ditetapkan proyek telah dipenuhi, misalnya:

- Cx3/Pre-Commissioning dan startup yang relevan telah diterima.
- Peralatan berada pada kondisi operasi yang disetujui untuk tes.
- Prosedur FPT telah disetujui.
- SOO dan dokumen desain yang relevan tersedia.
- Instrumen ukur dan monitoring siap.
- Kalibrasi alat ukur masih memenuhi ketentuan.
- Sistem kontrol dan komunikasi siap.
- Permit, risk assessment, LOTO, dan pengendalian area telah ditetapkan.
- Pihak yang harus hadir sebagai witness telah diberi pemberitahuan.
- Deficiency terbuka telah ditinjau untuk memastikan tidak menghalangi pengujian.

Tidak semua deficiency otomatis menghalangi seluruh FPT. Dampak dan keputusan mengikuti klasifikasi, prosedur, dan otoritas proyek.

---

# 6. Expected Result dan Acceptance Criteria

Kedua istilah ini berhubungan, tetapi tidak selalu identik.

- **Expected result:** respons yang diharapkan dari sistem pada langkah atau skenario tertentu.
- **Acceptance criteria:** syarat formal yang digunakan untuk menentukan apakah hasil pengujian dapat diterima.

Contoh konseptual:

| Item | Expected result | Sumber acceptance criteria |
|---|---|---|
| Alarm status | Alarm tampil pada point dan kategori yang ditentukan | Approved SOO / alarm matrix / project specification |
| Pump status | Status running dan feedback sesuai kondisi aktual | Approved SOO / control narrative |
| Temperature reading | Nilai tampil dengan unit dan skala yang benar | Instrument datasheet / approved controls documents |
| UPS operating mode | Mode operasi berubah sesuai skenario yang disetujui | OEM procedure / approved UPS functional test |
| Generator status | Status dan alarm terbaca pada monitoring system | Approved control philosophy / interface matrix |

**Jangan mengarang angka.** Nilai temperatur, tekanan, flow, waktu tunda, tegangan, frekuensi, kapasitas baterai, setting proteksi, dan toleransi harus diambil dari dokumen proyek/OEM/standar yang dirujuk. Jika sumbernya tidak jelas, ajukan klarifikasi.

---

# 7. Jenis Fungsi yang Umum Diperiksa dalam FPT

## 7.1 Normal operation

Memeriksa apakah sistem bekerja pada kondisi operasi normal sesuai SOO.

Contoh:
- Status peralatan terbaca dengan benar.
- Perintah kontrol dan feedback sesuai.
- Nilai sensor tampil dengan unit yang tepat.
- Mode operasi normal dapat dikenali operator.

## 7.2 Mode operation

Beberapa sistem mempunyai mode operasi berbeda, misalnya:
- Local / Remote.
- Manual / Auto.
- Normal / Maintenance.
- Duty / Standby.
- Occupied / Unoccupied, jika relevan untuk sistem tertentu.

Mode dan batas penggunaannya harus mengacu pada desain serta prosedur.

## 7.3 Alarm dan event

FPT dapat memverifikasi:
- Alarm muncul pada kondisi yang ditentukan.
- Alarm memiliki deskripsi dan prioritas yang benar.
- Alarm tampil pada workstation atau monitoring system yang ditetapkan.
- Timestamp dan event record tersedia sesuai kebutuhan.
- Proses acknowledgement dan reset mengikuti filosofi alarm.

Alarm tidak boleh dihapus atau dinonaktifkan untuk membuat hasil tes tampak lulus.

## 7.4 Interlock dan permissive

FPT dapat memeriksa apakah interlock dan permissive bekerja sesuai desain.

- **Permissive:** prasyarat yang harus terpenuhi agar operasi diizinkan.
- **Interlock:** fungsi pengaman yang mencegah tindakan tertentu ketika kondisi yang ditetapkan terjadi.

Pengujian harus menggunakan metode yang disetujui. Dilarang melakukan bypass atau memaksa logika tanpa persetujuan formal dan pengendalian risiko.

## 7.5 Feedback dan status

Sistem kontrol sering memiliki:
- Command: perintah dari operator/controller.
- Status: indikasi kondisi perangkat.
- Feedback: konfirmasi respons atau posisi.
- Setpoint: nilai target yang ditentukan.
- Alarm: indikasi kondisi yang memerlukan perhatian.

Command ON tidak selalu membuktikan perangkat benar-benar running. FPT perlu membandingkan perintah, status, dan feedback sesuai desain.

## 7.6 Failover dan redundancy

Untuk sistem redundant, FPT dapat memverifikasi fungsi perpindahan atau respons ke komponen alternatif sesuai skenario yang disetujui.

Contoh konsep:
- Duty/standby pump.
- Redundant cooling unit.
- Redundant power path.
- Controller atau communication path redundancy.

Pengujian failover dapat berdampak pada layanan kritis. Skenario, batas, risiko, mitigasi, dan otorisasi harus disetujui. Jangan menginisiasi kegagalan aktual atau memutus suplai tanpa prosedur dan persetujuan yang tepat.

---

# 8. FPT Electrical Systems

FPT Electrical berfokus pada fungsi dan respons peralatan kelistrikan sesuai desain dan prosedur. Pengujian kelistrikan dapat melibatkan energi berbahaya dan hanya boleh dilakukan oleh personel yang kompeten dan berwenang.

## 8.1 Switchgear dan switchboard

Fungsi yang mungkin diverifikasi sesuai lingkup:
- Indikasi status breaker.
- Indikasi posisi dan status peralatan.
- Alarm dan event.
- Monitoring parameter listrik.
- Interlock dan permissive.
- Interface dengan EPMS/BMS.
- Fungsi kontrol yang secara eksplisit tercakup dalam test procedure.

FPT bukan izin untuk melakukan switching secara bebas. Switching hanya dilakukan sesuai switching program/procedure yang disetujui.

## 8.2 Transformer

Fokus FPT dapat mencakup:
- Status monitoring.
- Alarm temperatur atau kondisi lain sesuai desain.
- Indikasi perangkat proteksi.
- Integrasi sinyal ke EPMS/BMS.
- Fungsi auxiliary yang masuk lingkup pengujian.

Pengujian proteksi dan kelistrikan khusus memerlukan prosedur, alat, dan personel yang sesuai.

## 8.3 UPS

Contoh fungsi yang dapat tercakup:
- Normal operating mode.
- Status rectifier/inverter/bypass.
- Alarm dan event.
- Monitoring baterai.
- Monitoring input/output.
- Respons terhadap skenario yang disetujui.
- Komunikasi dengan EPMS/BMS.

Perubahan mode, pengujian transfer, atau simulasi kehilangan sumber memiliki risiko terhadap beban kritis. Pelaksanaan hanya sesuai prosedur OEM dan proyek, dengan persetujuan serta mitigasi yang ditetapkan.

## 8.4 Generator

Contoh fungsi yang mungkin diperiksa:
- Status available/running.
- Alarm dan event.
- Monitoring parameter operasi.
- Interface kontrol dan monitoring.
- Fungsi yang berhubungan dengan sistem transfer daya sesuai lingkup test procedure.

Pengujian generator dan transfer daya harus direncanakan dengan cermat. Jangan membuat simulasi kegagalan sumber atau melakukan transfer secara spontan.

## 8.5 EPMS

FPT EPMS dapat mencakup:
- Pembacaan parameter yang benar.
- Identitas peralatan dan point mapping.
- Status breaker/peralatan.
- Alarm dan event.
- Trend dan historian.
- Timestamp dan komunikasi.
- Hak akses sesuai kebijakan.

Contoh alur:

```text
Electrical Equipment / Meter
             |
             v
      Communication Network
             |
             v
       EPMS Gateway / Server
             |
             v
      Operator Workstation
             |
             v
      Display / Alarm / Trend
```

Verifikasi bahwa data berasal dari point yang benar, memiliki unit yang sesuai, dan diperbarui sesuai persyaratan sistem.

---

# 9. FPT Mechanical dan Cooling Systems

## 9.1 Chilled water pump

Fungsi yang mungkin diverifikasi:
- Command dan status pompa.
- Duty/standby logic.
- Feedback dan alarm.
- Respons terhadap permissive/interlock.
- Monitoring tekanan/flow jika tersedia dan masuk lingkup.
- Integrasi dengan chiller dan BMS.
- Mode operasi yang tercantum dalam SOO.

## 9.2 Chiller

Fungsi yang dapat diperiksa:
- Status available/running.
- Mode operasi.
- Alarm dan shutdown indication.
- Interface dengan chilled water pump.
- Monitoring temperatur, tekanan, dan flow sesuai instrumentasi.
- Respons kontrol sesuai SOO.
- Komunikasi dengan BMS.

Parameter dan urutan operasi berbeda antar-OEM. Gunakan prosedur dan batas operasi pabrikan.

## 9.3 CRAH / CRAC

Fungsi yang mungkin diverifikasi:
- Unit enable/disable sesuai prosedur.
- Fan status dan feedback.
- Cooling demand/control response.
- Temperature/humidity monitoring jika tersedia.
- Filter, condensate, dan alarm terkait.
- Mode operasi dan komunikasi BMS.
- Redundancy atau standby response jika masuk lingkup.

## 9.4 Cooling tower dan condenser water

Fungsi yang mungkin masuk FPT:
- Status fan dan pump.
- Level, temperature, atau parameter monitoring.
- Alarm dan permissive.
- Kontrol sesuai SOO.
- Interface dengan chiller.
- Respons terhadap kondisi yang direncanakan.

Pengujian yang melibatkan air, bahan kimia, rotating equipment, dan area terbuka harus memperhitungkan risiko spesifik lokasi.

---

# 10. FPT Plumbing dan Water Systems

Lingkup Plumbing dapat mencakup domestic water, cooling tower makeup, condenser water, chilled water, drain, sump, dan leak detection. Pembagian paket mengikuti kontrak proyek.

Contoh fungsi yang mungkin diverifikasi:

| Sistem | Fungsi yang dapat diuji |
|---|---|
| Domestic water | Status pompa, level tank, pressure monitoring, alarm |
| Water storage | Level indication, high/low level alarm, interface kontrol |
| Cooling tower makeup | Level control dan alarm sesuai SOO |
| Sump pump | Level indication, pump status, alarm, duty/standby jika dirancang |
| Leak detection | Deteksi, lokasi/zone indication, alarm, monitoring |
| Drainage | Alarm atau monitoring yang memang dirancang |

FPT tidak menggantikan pressure test, leak test, flushing, water quality test, atau inspeksi instalasi yang menjadi aktivitas tersendiri.

---

# 11. FPT BMS dan Control Systems

BMS mengumpulkan informasi dan mengendalikan fungsi mekanis/pendukung sesuai arsitektur proyek. FPT perlu memeriksa bukan hanya apakah point tampil, tetapi juga apakah perilaku point dan logika sesuai dokumen.

## 11.1 Point verification

Contoh item:
- Point name dan tag.
- Engineering unit.
- Range dan scaling.
- Value/status.
- Alarm configuration.
- Trend configuration.
- Command dan feedback.
- Controller/network communication.

## 11.2 Contoh hubungan command, status, dan feedback

```text
Operator / Control Logic
          |
          v
       COMMAND
          |
          v
     Controller
          |
          v
     Field Device
          |
          v
       STATUS
          |
          v
      FEEDBACK
          |
          v
     BMS Display
```

Contoh: BMS mengirim command kepada sebuah perangkat. Technician perlu memastikan feedback yang ditampilkan sesuai kondisi aktual dan definisi point. Command yang terkirim saja belum membuktikan perangkat berhasil menjalankan perintah.

## 11.3 Alarm matrix dan cause-and-effect

Alarm matrix atau cause-and-effect menjelaskan hubungan kondisi pemicu dengan alarm atau respons yang dirancang.

FPT dapat memeriksa:
- Input yang digunakan benar.
- Alarm muncul pada kondisi yang ditentukan.
- Deskripsi, prioritas, dan lokasi point benar.
- Output/response sesuai cause-and-effect.
- Alarm dapat direkam dan ditelusuri.

Pengujian tidak boleh mengaktifkan kondisi berbahaya secara nyata jika ada metode simulasi aman yang telah disetujui. Metode simulasi dan batasnya harus ditetapkan dalam prosedur.

---

# 12. Menyusun dan Membaca Test Script

Test script adalah daftar langkah pengujian yang terstruktur. Technician harus memahami apa yang akan diverifikasi dan bukti apa yang harus direkam.

## 12.1 Contoh format test script

| Step | Test item | Initial condition | Test method reference | Expected result | Actual result | Status | Evidence |
|---:|---|---|---|---|---|---|---|
| 1 | Equipment status | Kondisi awal sesuai prosedur | Ref. prosedur | Status sesuai SOO | Diisi saat tes | | |
| 2 | Alarm indication | Skenario yang disetujui | Ref. prosedur | Alarm tampil sesuai matrix | Diisi saat tes | | |
| 3 | Feedback | Kondisi kontrol yang ditentukan | Ref. prosedur | Feedback sesuai kondisi aktual | Diisi saat tes | | |
| 4 | Standby response | Prasyarat dan skenario disetujui | Ref. prosedur | Respons sesuai SOO | Diisi saat tes | | |

Tabel ini adalah template belajar, bukan prosedur pengujian siap pakai. Kolom metode harus merujuk ke prosedur yang disetujui dan langkah rinci tidak boleh diimprovisasi.

## 12.2 Cara membaca setiap test step

Sebelum menyaksikan atau melaksanakan langkah:
1. Identifikasi peralatan dan batas sistem.
2. Baca initial condition.
3. Pahami tujuan langkah.
4. Temukan expected result.
5. Periksa acceptance criteria dan sumbernya.
6. Pahami bahaya dan kontrol keselamatan.
7. Ketahui siapa yang berwenang melakukan tindakan.
8. Ketahui data/bukti yang perlu direkam.

Jika langkah tidak jelas, berhenti dan minta klarifikasi sebelum aktivitas dilakukan.

---

# 13. PASS, FAIL, HOLD, dan N/A

Kategori status dapat berbeda antarproyek. Gunakan definisi resmi proyek. Untuk pembelajaran, konsep umumnya:

| Status | Arti umum | Tindakan |
|---|---|---|
| PASS | Hasil memenuhi acceptance criteria | Rekam bukti dan sign-off sesuai proses |
| FAIL | Hasil tidak memenuhi acceptance criteria | Catat deficiency dan tindak lanjut |
| HOLD | Pengujian tidak dapat dilanjutkan atau menunggu kondisi/otorisasi | Jangan lanjutkan sampai dilepas |
| N/A | Item tidak berlaku pada lingkup tes | Catat alasan dan dasar |

**Catatan:** “Tidak ada alarm” tidak otomatis berarti PASS. Harus jelas apakah alarm memang tidak diharapkan pada kondisi tersebut dan apakah fungsi yang diuji memiliki bukti yang cukup.

## 13.1 Contoh hasil FAIL

Misalnya test procedure menyatakan suatu status harus ditampilkan pada point tertentu. Ketika skenario dilakukan, point tidak berubah sesuai expected result.

Catatan yang baik harus menyebut:
- Tag peralatan.
- Nomor test step.
- Waktu pengujian.
- Expected result.
- Actual result.
- Kondisi awal.
- Bukti pendukung.
- Nomor deficiency jika dibuat.

Hindari kalimat umum seperti “BMS error” tanpa penjelasan gejala dan bukti.

---

# 14. Pengelolaan Deficiency Selama FPT

Deficiency adalah ketidaksesuaian antara kondisi/hasil aktual dengan persyaratan yang menjadi dasar pengujian.

## 14.1 Contoh deficiency FPT

- Alarm tidak muncul sesuai alarm matrix.
- Feedback status tidak sesuai kondisi peralatan.
- Point BMS menggunakan tag yang salah.
- Duty/standby response tidak sesuai SOO.
- Parameter monitoring memiliki unit atau scaling yang tidak sesuai.
- Fungsi interlock tidak memberikan respons sesuai prosedur.
- Trend atau event record tidak tersedia sebagaimana dipersyaratkan.

## 14.2 Format deficiency yang baik

**Kurang baik:**

> BMS tidak normal.

**Lebih baik:**

> Pada FPT sistem CRAH-02, test step terkait verifikasi status fan menunjukkan bahwa feedback pada BMS tidak berubah sesuai kondisi aktual yang diamati. Expected result mengacu pada SOO dan point list revisi yang tercantum dalam test procedure. Temuan dicatat untuk pemeriksaan point mapping/wiring/control logic oleh pihak yang berwenang. Bukti berupa catatan test step dan screenshot BMS dilampirkan.

Jangan menyimpulkan akar masalah tanpa bukti. Bedakan gejala yang diamati dari dugaan penyebab.

## 14.3 Retest

Setelah tindakan korektif:
1. Pastikan tindakan perbaikan telah diselesaikan dan direkam.
2. Pastikan sistem kembali ke kondisi aman dan siap tes.
3. Periksa apakah prosedur atau revisi test script perlu diperbarui.
4. Lakukan retest sesuai prosedur yang disetujui.
5. Catat actual result dan bukti terbaru.
6. Hubungkan hasil retest dengan deficiency awal.
7. Perbarui status melalui pihak yang berwenang.

Jika perubahan berpotensi memengaruhi fungsi lain, tentukan kebutuhan regression test melalui proses proyek.

---

# 15. Peran Commissioning Technician dalam FPT

Peran aktual mengikuti job description, kompetensi, dan otorisasi.

## 15.1 Sebelum FPT

- Membaca test procedure dan SOO.
- Memastikan tag dan batas sistem benar.
- Meninjau prerequisites dan readiness.
- Memastikan dokumen revisi yang berlaku tersedia.
- Memeriksa alat ukur dan status kalibrasi jika digunakan.
- Mengetahui siapa test performer, witness, dan approver.
- Memahami risk assessment, permit, dan stop-work conditions.
- Menyiapkan formulir dan metode pengumpulan bukti.

## 15.2 Selama FPT

- Mengikuti test script yang disetujui.
- Mengamati kondisi awal dan respons aktual.
- Mencatat waktu, data, alarm, event, dan status.
- Membandingkan actual result dengan expected result.
- Mengambil bukti sesuai kebijakan proyek.
- Melaporkan kondisi abnormal atau risiko.
- Tidak mengubah setting, bypass interlock, atau mengoperasikan peralatan di luar kewenangan.

## 15.3 Setelah FPT

- Memastikan semua kolom hasil terisi.
- Memastikan data dan bukti dapat ditelusuri.
- Mencatat step PASS, FAIL, HOLD, atau N/A sesuai definisi proyek.
- Membuat atau menghubungkan deficiency.
- Mengumpulkan sign-off sesuai proses.
- Mengirimkan dokumen melalui document control.
- Menjaga rekaman asli dan jejak revisi.

## 15.4 Bedakan pelaksana, witness, reviewer, dan approver

| Peran | Tanggung jawab umum |
|---|---|
| Test performer | Melaksanakan tindakan tes sesuai prosedur dan otorisasi |
| Commissioning Technician | Dapat membantu pelaksanaan, observasi, pencatatan, dan bukti sesuai penugasan |
| Witness | Menyaksikan titik tes yang ditentukan dan mencatat hasil pengamatan |
| Reviewer | Meninjau kelengkapan dan kesesuaian rekaman |
| Approver / Acceptance authority | Memberi persetujuan sesuai kewenangan proyek |

Satu orang dapat memiliki lebih dari satu peran jika tata kelola proyek mengizinkan, tetapi kewenangan harus jelas.

---

# 16. Safety dalam FPT

FPT dapat mengubah kondisi operasi, memicu alarm, menggerakkan peralatan, atau memengaruhi beban kritis. Risiko harus dinilai untuk setiap skenario.

## 16.1 Electrical safety

Potensi bahaya:
- Electric shock.
- Arc flash/arc blast.
- Backfeed.
- Energi tersimpan pada baterai dan kapasitor.
- Perubahan konfigurasi sumber daya.
- Gangguan pada beban kritis.

Pengendalian:
- Ikuti PTW, LOTO, switching program, dan batas otorisasi.
- Pastikan personel yang melakukan tindakan memiliki kompetensi.
- Gunakan PPE dan batas pendekatan sesuai risk assessment.
- Jangan melakukan simulasi kehilangan daya atau transfer sumber tanpa persetujuan dan prosedur.
- Pastikan rencana pemulihan dan komunikasi telah disetujui.

## 16.2 Mechanical safety

Potensi bahaya:
- Fan, pump, motor, coupling, dan bagian berputar.
- Start otomatis/remote.
- Tekanan fluida.
- Permukaan panas atau dingin.
- Kebisingan dan getaran.

Pengendalian:
- Pastikan guard dan barrier.
- Ketahui mode Local/Remote dan Auto/Manual sesuai prosedur.
- Kendalikan energi berbahaya.
- Jaga jarak dari komponen bergerak.
- Jangan membuka sambungan yang masih bertekanan.

## 16.3 Cooling and water system safety

Potensi bahaya:
- Kebocoran air.
- Permukaan licin.
- Tekanan tersimpan.
- Bahan kimia water treatment.
- Area cooling tower dan peralatan berputar.

Pengendalian:
- Ikuti SDS dan prosedur bahan kimia.
- Gunakan PPE yang sesuai.
- Pastikan drain dan spill response.
- Kendalikan akses area dan komunikasi.

## 16.4 IT load dan service continuity

Pada data center aktif atau area yang terhubung dengan beban kritis, pengujian dapat memengaruhi layanan.

Sebelum pengujian:
- Pastikan test boundary dan dampak potensial dipahami.
- Pastikan Owner/Operations menyetujui skenario yang relevan.
- Tetapkan monitoring dan komunikasi.
- Siapkan recovery/rollback plan yang disetujui.
- Pastikan tidak ada perubahan konfigurasi di luar ruang lingkup.
- Jangan melakukan tes yang berisiko pada beban live tanpa persetujuan formal.

## 16.5 Stop-work conditions

Hentikan atau jangan mulai aktivitas dan eskalasikan jika:
- Prosedur tidak disetujui atau revisinya meragukan.
- Prerequisites penting belum dipenuhi.
- Permit atau risk assessment tidak sesuai.
- Batas sistem/isolasi tidak jelas.
- Ada personel yang masih bekerja pada area terdampak.
- Terjadi alarm atau kondisi abnormal yang tidak tercakup dalam prosedur.
- Komunikasi atau koordinasi gagal.
- Ditemukan risiko terhadap keselamatan manusia atau beban kritis.
- Ada instruksi untuk bypass proteksi tanpa persetujuan formal.
- Kondisi lapangan berbeda secara material dari test script.

---

# 17. Contoh FPT Berdasarkan Sistem

Contoh berikut menjelaskan **apa yang ingin dibuktikan**, bukan langkah operasional. Detail skenario, kondisi pemicu, batas parameter, dan metode harus ditentukan dalam prosedur proyek.

## 17.1 Contoh FPT pompa duty/standby

Tujuan:
- Membuktikan status dan command pompa terbaca benar.
- Memverifikasi logika duty/standby sesuai SOO.
- Memeriksa alarm dan feedback yang ditetapkan.
- Memastikan monitoring point sesuai dokumen.

Bukti yang dapat dikumpulkan:
- Approved test procedure.
- SOO.
- Test record.
- BMS trend/event.
- Screenshot status dan alarm.
- Deficiency/retest record jika ada.

## 17.2 Contoh FPT CRAH

Tujuan:
- Memverifikasi status fan dan unit.
- Memeriksa pembacaan sensor yang ditentukan.
- Memverifikasi alarm filter/temperature atau alarm lain yang termasuk lingkup.
- Memeriksa command, feedback, dan BMS interface.
- Memverifikasi mode operasi sesuai SOO.

## 17.3 Contoh FPT UPS

Tujuan:
- Memverifikasi status mode operasi dan monitoring.
- Memeriksa alarm/event sesuai skenario.
- Memeriksa indikasi baterai dan parameter terkait.
- Membuktikan fungsi yang ditetapkan dalam prosedur FPT.

Catatan: pengujian transfer, bypass, atau kondisi kehilangan sumber dapat berdampak besar. Pengujian hanya boleh dilakukan melalui prosedur yang disetujui, oleh personel berwenang, dengan mitigasi risiko dan persetujuan operasi yang sesuai.

## 17.4 Contoh FPT generator

Tujuan:
- Memeriksa status dan monitoring.
- Memverifikasi alarm dan event.
- Memeriksa interface kontrol.
- Membuktikan fungsi yang masuk lingkup test procedure.

Catatan: pengujian yang melibatkan beban, transfer, atau simulasi gangguan sumber memerlukan perencanaan, otorisasi, dan pengendalian khusus.

## 17.5 Contoh FPT leak detection

Tujuan:
- Memastikan input deteksi dikenali.
- Memastikan lokasi/zone yang benar ditampilkan.
- Memastikan alarm diteruskan ke monitoring system yang ditentukan.
- Memeriksa event record dan reset sesuai prosedur.

Gunakan metode simulasi yang disetujui; jangan membuat kebocoran nyata di area peralatan atau ruang IT.

---

# 18. Contoh Format FPT Report

| Field | Isi |
|---|---|
| Project | Nama proyek |
| System | Nama sistem |
| Equipment Tag | Tag peralatan |
| Test Procedure No. | Nomor prosedur |
| Revision | Revisi prosedur |
| Test Date / Time | Tanggal dan waktu |
| Test Boundary | Batas sistem yang diuji |
| Test Performer | Pelaksana |
| Witness | Pihak yang menyaksikan |
| Initial Condition | Kondisi awal |
| Test Step | Nomor langkah |
| Expected Result | Hasil yang diharapkan |
| Actual Result | Hasil aktual |
| Acceptance Criteria | Kriteria dan sumber |
| Status | PASS / FAIL / HOLD / N/A |
| Evidence Reference | Referensi bukti |
| Deficiency No. | Nomor temuan |
| Remarks | Catatan |
| Sign-off | Persetujuan sesuai proses |

## 18.1 Contoh catatan hasil yang objektif

**Kurang baik:**

> Pompa normal.

**Lebih baik:**

> Pada test step yang memeriksa indikasi running pompa CHWP-01, status yang ditampilkan pada BMS berubah sesuai kondisi aktual yang diamati selama skenario tes. Referensi SOO, nomor test step, waktu pengamatan, dan screenshot point dilampirkan. Status penerimaan mengikuti acceptance criteria pada prosedur yang disetujui.

Catatan yang baik menyebutkan apa yang diuji, apa yang diamati, dan bukti apa yang mendukungnya.

---

# 19. Studi Kasus

## Case Study 1 — Command dan feedback tidak cocok

**Situasi:** BMS menunjukkan command RUN untuk sebuah pompa, tetapi feedback running tidak muncul sesuai expected result.

**Pertanyaan:**
1. Apakah command RUN cukup untuk menyatakan pompa berjalan?
2. Apa yang harus dicatat Technician?
3. Apakah Technician boleh memaksa output?

**Pembahasan:**
1. Tidak. Command adalah perintah, sedangkan feedback/status menunjukkan respons atau kondisi yang harus diverifikasi.
2. Catat tag, test step, kondisi awal, command, feedback aktual, waktu, screenshot/log, dan referensi SOO.
3. Tidak. Pemeriksaan dan tindakan korektif dilakukan pihak berwenang melalui prosedur.

## Case Study 2 — Alarm tidak tampil

**Situasi:** Dalam pengujian yang disetujui, kondisi pemicu alarm telah diverifikasi, tetapi alarm tidak muncul pada workstation.

**Pertanyaan:**
1. Apakah hasil dapat dinyatakan PASS?
2. Bukti apa yang perlu dikumpulkan?
3. Bagaimana tindak lanjutnya?

**Pembahasan:**
Hasil tidak memenuhi expected result sampai masalah diselidiki dan kriteria terpenuhi. Catat kondisi pemicu yang benar-benar diverifikasi, point terkait, waktu, log controller/BMS yang tersedia, dan screenshot. Buat deficiency sesuai proses proyek. Jangan mengubah konfigurasi sendiri.

## Case Study 3 — Test script berbeda dari kondisi lapangan

**Situasi:** Test script mencantumkan tag yang berbeda dari label aktual di panel.

**Pertanyaan:**
1. Bolehkah Technician menganggap itu salah ketik?
2. Apa tindakan yang tepat?

**Pembahasan:**
Jangan berasumsi. Hentikan langkah yang terdampak, verifikasi dokumen dan identitas peralatan, lalu eskalasikan untuk klarifikasi dan revisi formal jika diperlukan.

## Case Study 4 — Alarm muncul di luar skenario

**Situasi:** Saat FPT berjalan, muncul alarm yang tidak diperkirakan dan berpotensi memengaruhi sistem lain.

**Pertanyaan:**
1. Haruskah pengujian diteruskan agar jadwal tidak terlambat?
2. Apa yang perlu dilakukan?

**Pembahasan:**
Tidak. Ikuti stop-work dan emergency/escalation procedure. Informasikan kepada operator dan Commissioning Lead, catat alarm serta kondisi aktual, dan tunggu evaluasi pihak berwenang sebelum melanjutkan.

---

# 20. Latihan Soal

Pilih jawaban paling tepat.

**1. Fokus utama FPT adalah:**

A. Memeriksa warna cat peralatan  
B. Membuktikan fungsi dan respons sesuai persyaratan  
C. Mengganti desain sistem  
D. Melakukan pemeliharaan rutin

**2. Dokumen yang menjelaskan urutan operasi sistem disebut:**

A. SOO  
B. Packing list  
C. Timesheet  
D. Delivery note

**3. Apakah startup yang berhasil otomatis membuktikan seluruh fungsi telah lulus FPT?**

A. Ya  
B. Tidak  
C. Hanya pada sistem baru  
D. Hanya jika operator hadir

**4. Command RUN pada BMS membuktikan bahwa motor pasti berjalan.**

A. Benar  
B. Salah

**5. Acceptance criteria harus berasal dari:**

A. Perkiraan Technician  
B. Proyek lain  
C. Dokumen proyek/OEM/standar yang dirujuk sesuai ketentuan  
D. Angka acak dari internet

**6. Jika alarm tidak muncul padahal expected result mensyaratkannya, statusnya:**

A. Otomatis PASS  
B. Perlu dicatat sebagai hasil tidak sesuai dan ditindaklanjuti  
C. Alarm harus dihapus  
D. Test script diabaikan

**7. Siapa yang boleh mengubah setting kontrol atau bypass interlock?**

A. Siapa pun yang memiliki akses komputer  
B. Technician tanpa persetujuan  
C. Personel berwenang melalui proses persetujuan dan prosedur yang berlaku  
D. Pengunjung

**8. Apa fungsi witness dalam FPT?**

A. Mengubah acceptance criteria  
B. Menyaksikan titik tes yang ditetapkan dan mencatat hasil pengamatan  
C. Mengganti seluruh test performer  
D. Menyetel semua peralatan

**9. Jika test script tidak cocok dengan tag di lapangan, Technician harus:**

A. Menebak tag yang benar  
B. Melanjutkan tanpa catatan  
C. Menghentikan langkah terdampak dan meminta klarifikasi  
D. Mengubah label sendiri

**10. IST berbeda dari FPT karena IST terutama berfokus pada:**

A. Integrasi dan respons lintas sistem dalam skenario terencana  
B. Pemeriksaan cat peralatan  
C. Pengukuran dimensi ruangan saja  
D. Pemeriksaan dokumen pengadaan

## Kunci Jawaban

| Nomor | Jawaban | Alasan |
|---:|:---:|---|
| 1 | B | FPT membuktikan fungsi dan respons |
| 2 | A | SOO menjelaskan sequence of operation |
| 3 | B | Startup dan FPT memiliki tujuan berbeda |
| 4 | B | Command tidak sama dengan status/feedback aktual |
| 5 | C | Acceptance criteria harus memiliki sumber resmi |
| 6 | B | Hasil tidak sesuai harus dicatat dan ditindaklanjuti |
| 7 | C | Perubahan memerlukan otorisasi dan prosedur |
| 8 | B | Witness mengamati titik tes sesuai rencana |
| 9 | C | Ketidaksesuaian harus diklarifikasi |
| 10 | A | IST memeriksa integrasi lintas sistem |

---

# 21. Glosarium

| Istilah | Arti |
|---|---|
| FPT | Functional Performance Testing |
| IST | Integrated Systems Testing |
| OPR | Owner's Project Requirements |
| BoD | Basis of Design |
| SOO | Sequence of Operation |
| Functional Test Procedure | Prosedur untuk memverifikasi fungsi sistem |
| Expected Result | Hasil yang diharapkan pada suatu langkah tes |
| Actual Result | Hasil aktual yang diamati/direkam |
| Acceptance Criteria | Syarat formal untuk menerima hasil |
| Test Script | Rangkaian langkah pengujian terstruktur |
| Prerequisite | Persyaratan yang harus dipenuhi sebelum tes |
| Witness | Pihak yang menyaksikan titik tes tertentu |
| Test Performer | Personel yang melaksanakan tes |
| Interlock | Fungsi pengaman yang mencegah tindakan tertentu |
| Permissive | Kondisi prasyarat agar operasi diizinkan |
| Feedback | Konfirmasi status/respons perangkat |
| Command | Perintah kontrol |
| Setpoint | Nilai target yang ditentukan |
| Failover | Perpindahan/respons ke komponen atau jalur alternatif |
| Redundancy | Penyediaan komponen/jalur cadangan |
| Deficiency | Ketidaksesuaian yang perlu ditindaklanjuti |
| Retest | Pengujian ulang setelah tindakan korektif |
| Regression Test | Pengujian tambahan untuk memastikan perubahan tidak merusak fungsi lain |
| EPMS | Electrical Power Monitoring System |
| BMS | Building Management System |

---

# 22. Ringkasan Modul 16

Poin utama:

1. Cx4 dalam kurikulum ini adalah Functional Performance Testing.
2. FPT membuktikan fungsi, urutan operasi, respons, alarm, dan kinerja sesuai persyaratan yang disetujui.
3. FPT harus memiliki dasar yang dapat ditelusuri: OPR, BoD, drawing, SOO, spesifikasi, dan OEM.
4. Functional Test Procedure harus disetujui sebelum digunakan.
5. Expected result dan acceptance criteria harus jelas serta memiliki sumber.
6. Command tidak sama dengan status atau feedback aktual.
7. PASS/FAIL/HOLD/N/A mengikuti definisi resmi proyek.
8. Deficiency harus ditulis berdasarkan fakta dan bukti, bukan dugaan akar masalah.
9. Perubahan setting, bypass interlock, switching, dan simulasi gangguan hanya boleh dilakukan melalui proses dan personel berwenang.
10. FPT bukan IST; IST berfokus pada respons terintegrasi lintas sistem.

## Checklist pemahaman pribadi

- [ ] Saya dapat menjelaskan tujuan FPT.
- [ ] Saya dapat membedakan FPT dan IST.
- [ ] Saya memahami OPR, BoD, dan SOO.
- [ ] Saya dapat membaca struktur Functional Test Procedure.
- [ ] Saya dapat membedakan expected result dan actual result.
- [ ] Saya memahami acceptance criteria dan sumbernya.
- [ ] Saya memahami command, status, feedback, alarm, permissive, dan interlock.
- [ ] Saya dapat menulis catatan FPT dan deficiency secara objektif.
- [ ] Saya memahami batas otorisasi dan stop-work conditions.

---

# 23. Referensi dan Sumber Acuan

Gunakan sumber berikut sesuai penerapan pada proyek:

1. Commissioning Plan dan Commissioning Specification proyek.
2. Approved OPR dan Basis of Design.
3. Approved Sequence of Operation, control narrative, alarm matrix, dan cause-and-effect.
4. Approved Functional Test Procedure dan ITP.
5. Approved drawings, SLD, P&ID, point list, instrument list, dan equipment datasheets.
6. OEM Installation, Operation & Maintenance Manuals.
7. Approved risk assessment/JSA, PTW, LOTO, dan prosedur keselamatan.
8. Standar teknis yang secara eksplisit dirujuk dalam kontrak atau spesifikasi proyek.

> **Prinsip akhir:** FPT harus membuktikan fungsi berdasarkan persyaratan yang disetujui dan bukti yang dapat ditelusuri. Jangan menebak acceptance criteria, mengubah setting, bypass proteksi, atau melakukan simulasi gangguan di luar prosedur dan otorisasi.
