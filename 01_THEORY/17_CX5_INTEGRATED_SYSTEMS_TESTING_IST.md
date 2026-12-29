[17_CX5_INTEGRATED_SYSTEMS_TESTING_IST.md](https://github.com/user-attachments/files/36976009/17_CX5_INTEGRATED_SYSTEMS_TESTING_IST.md)
# MODUL 17 — Cx5: INTEGRATED SYSTEMS TESTING (IST)
## Panduan Teori dan Praktik untuk Commissioning Technician Data Center

> **Tujuan modul:** memahami bagaimana sistem-sistem data center diuji secara terintegrasi untuk membuktikan bahwa interaksi, koordinasi, alarm, kontrol, redundansi, dan respons fasilitas berjalan sesuai persyaratan desain serta skenario yang telah disetujui.
>
> **Catatan terminologi:** modul ini menggunakan Cx5 sebagai tahap Integrated Systems Testing (IST) dalam kerangka pembelajaran repository. Tidak semua proyek menggunakan penomoran atau pembagian tahap yang sama. Commissioning Plan, kontrak, approved IST procedure, dokumen desain, OEM manuals, serta arahan Cx Authority/Commissioning Lead adalah acuan proyek aktual.
>
> **Batas keselamatan:** IST dapat melibatkan simulasi gangguan, perubahan sumber daya, perpindahan beban, dan interaksi beberapa sistem kritis. Materi ini menjelaskan konsep, persiapan, observasi, dokumentasi, dan pengendalian. Ini bukan instruksi switching, energization, pemutusan suplai, bypass proteksi, atau pelaksanaan simulasi gangguan. Aktivitas berisiko hanya boleh dilaksanakan oleh personel kompeten dan berwenang sesuai prosedur yang disetujui, izin kerja, risk assessment, LOTO, persetujuan Operations/Owner, dan rencana pemulihan.

---

# 1. Learning Objectives

Setelah mempelajari modul ini, Anda diharapkan mampu:

1. Menjelaskan pengertian, tujuan, dan ruang lingkup IST.
2. Membedakan FPT dan IST.
3. Memahami hubungan OPR, BoD, SOO, cause-and-effect, dan IST procedure.
4. Memahami konsep test scenario, test boundary, prerequisite, expected result, dan acceptance criteria.
5. Menjelaskan interaksi sistem Electrical, Mechanical, Plumbing, BMS, EPMS, Fire Alarm, dan sistem pendukung lain sesuai lingkup proyek.
6. Memahami konsep failure mode, redundancy, failover, recovery, dan operational resilience.
7. Mengetahui peran Commissioning Technician sebelum, selama, dan setelah IST.
8. Memahami pengendalian risiko dan batas otorisasi selama pengujian terintegrasi.
9. Membuat catatan observasi, deficiency, dan laporan hasil IST yang dapat ditelusuri.

---

# 2. Apa Itu Cx5 — Integrated Systems Testing?

## 2.1 Definisi

Dalam kerangka repository ini, **Cx5 adalah Integrated Systems Testing (IST)**. IST merupakan pengujian terencana untuk membuktikan bahwa beberapa sistem yang saling terhubung dapat bekerja bersama dan memberikan respons yang diharapkan pada skenario operasional tertentu.

Pada tahap FPT, fungsi peralatan atau sistem biasanya diverifikasi pada lingkup yang ditentukan. Pada IST, perhatian diperluas ke hubungan dan ketergantungan antar-sistem.

Contoh pertanyaan IST:
- Ketika sumber listrik utama mengalami kondisi yang telah diskenariokan, apakah sistem daya merespons sesuai filosofi desain?
- Apakah sistem pendingin tetap tersedia sesuai strategi redundansi ketika salah satu komponen tidak tersedia?
- Apakah BMS dan EPMS menampilkan status serta alarm yang konsisten selama skenario?
- Apakah sistem kontrol menerima informasi yang benar dari subsistem terkait?
- Apakah prosedur operasi dan komunikasi antar-tim berjalan sesuai rencana?
- Setelah skenario selesai, apakah fasilitas dapat dikembalikan ke kondisi operasi yang disetujui?

IST bukan sekadar menjalankan banyak tes FPT secara bersamaan. IST memeriksa perilaku gabungan dan ketergantungan sistem dalam kondisi yang direncanakan.

## 2.2 Tujuan IST

Tujuan umum IST meliputi:

1. Memverifikasi integrasi antar-sistem.
2. Membuktikan respons fasilitas terhadap skenario normal dan abnormal yang disetujui.
3. Memeriksa koordinasi Electrical, Mechanical, Controls, dan sistem pendukung.
4. Memverifikasi alarm, komunikasi, interlock, permissive, dan urutan respons lintas sistem.
5. Memeriksa strategi redundansi dan pemulihan sesuai desain.
6. Mengidentifikasi kegagalan interface atau asumsi desain yang tidak terlihat pada pengujian individual.
7. Menyediakan bukti bahwa fasilitas dapat beroperasi sesuai persyaratan Owner dalam batas skenario yang diuji.

IST tidak menjamin bahwa semua kemungkinan kegagalan di dunia nyata telah diuji. Cakupan jaminan hanya sebatas skenario, batas, konfigurasi, dan kriteria yang benar-benar disetujui serta diuji.

## 2.3 Posisi IST dalam siklus Commissioning

```text
Cx1                 Cx2                     Cx3
Factory             Installation            Pre-Commissioning
Verification  --->  Verification      --->  & Startup
                                                |
                                                v
                                      Cx4 — Functional
                                      Performance Testing
                                                |
                                                v
                                      Cx5 — INTEGRATED
                                      SYSTEMS TESTING
                                                |
                                                v
                                      Reporting, Deficiency,
                                      Retest & Handover
```

Diagram ini merupakan alur pembelajaran. Penempatan aktivitas dan tahapan release mengikuti Commissioning Plan proyek.

---

# 3. Perbedaan FPT dan IST

| Aspek | FPT (Cx4 dalam kerangka ini) | IST (Cx5 dalam kerangka ini) |
|---|---|---|
| Fokus | Fungsi peralatan atau sistem pada lingkup tes | Interaksi dan respons beberapa sistem |
| Pertanyaan utama | Apakah fungsi sistem bekerja sesuai SOO? | Apakah sistem-sistem bekerja bersama sesuai skenario terintegrasi? |
| Batas pengujian | Umumnya satu peralatan/subsistem atau fungsi tertentu | Melintasi beberapa sistem dan interface |
| Dasar | SOO, test procedure, datasheet, alarm matrix | OPR, BoD, SOO, interface matrix, cause-and-effect, IST procedure |
| Contoh | Memeriksa fungsi duty/standby pump | Memeriksa respons pendinginan dan monitoring saat skenario daya tertentu |
| Hasil | Bukti fungsi dan kinerja lingkup tes | Bukti respons lintas sistem dalam skenario terintegrasi |

### Analogi sederhana

Bayangkan sebuah tim sepak bola:

- FPT memeriksa apakah setiap pemain memahami dan mampu menjalankan tugas individunya.
- IST memeriksa apakah seluruh pemain bekerja sama sebagai satu tim dalam situasi pertandingan.

Peralatan yang lulus pengujian individual belum tentu otomatis membuktikan seluruh interface dan koordinasinya akan bekerja dengan benar.

---

# 4. Sistem yang Dapat Terlibat dalam IST

Lingkup sistem bergantung pada desain dan batas kontrak proyek. Sistem yang dapat berinteraksi antara lain:

## 4.1 Electrical Power Systems

- Utility supply.
- Medium-voltage (MV) switchgear.
- Transformer.
- Low-voltage switchgear/switchboard.
- Generator.
- Automatic Transfer Switch (ATS) atau sistem transfer lain sesuai desain.
- UPS dan battery system.
- PDU, RPP, busway, dan rack distribution.
- Grounding dan protection systems.
- EPMS.

## 4.2 Mechanical / Cooling Systems

- Chiller.
- Chilled water pump.
- Condenser water pump.
- Cooling tower.
- CRAH/CRAC.
- Air handling atau ventilation systems.
- Heat exchanger.
- Cooling controls.
- Leak detection jika terkait.

## 4.3 Plumbing / Water Systems

- Domestic water.
- Water storage tank.
- Cooling tower makeup.
- Chilled water loop.
- Condenser water loop.
- Sump dan drainage.
- Water treatment.
- Leak detection.

## 4.4 Control and Monitoring Systems

- BMS.
- EPMS.
- PLC/controller.
- Sensors and transmitters.
- Gateways and communication networks.
- Alarm/event server.
- Historian/trending.
- DCIM, jika masuk lingkup proyek.

## 4.5 Fire and Life Safety Interfaces

Sesuai desain dan lingkup proyek, IST dapat mencakup interface dengan:
- Fire alarm system.
- Fire suppression system.
- Smoke control atau ventilation interface.
- Access control dan emergency interface.

Pengujian fire/life safety harus dikoordinasikan dengan pihak berwenang, prosedur keselamatan gedung, dan otoritas terkait. Jangan mengaktifkan sistem pemadaman atau membuat kondisi kebakaran nyata untuk kebutuhan latihan.

---

# 5. Fondasi IST: OPR, BoD, SOO, dan Interface Documents

## 5.1 Owner's Project Requirements (OPR)

OPR menjelaskan kebutuhan Owner terhadap fasilitas, termasuk aspek ketersediaan, kapasitas, operasional, pemeliharaan, monitoring, dan ketahanan layanan.

Contoh kebutuhan tingkat tinggi:
- Beban kritis memperoleh suplai sesuai arsitektur yang ditetapkan.
- Sistem pendingin menjaga kondisi ruang IT sesuai kriteria desain.
- Alarm penting tersedia bagi operator.
- Pemeliharaan komponen tertentu tidak menyebabkan dampak yang tidak dapat diterima.
- Sistem dapat dipulihkan sesuai strategi operasi.

## 5.2 Basis of Design (BoD)

BoD menjelaskan bagaimana kebutuhan Owner diterjemahkan menjadi arsitektur dan keputusan desain.

Contoh:
- Konfigurasi daya dan jalur distribusi.
- Kapasitas dan redundansi generator/UPS.
- Konfigurasi chiller dan pompa.
- Strategi airflow dan cooling.
- Filosofi kontrol dan monitoring.
- Pembagian beban dan interface.

## 5.3 Sequence of Operation (SOO)

SOO menjelaskan perilaku sistem pada kondisi tertentu. Untuk IST, SOO dari beberapa sistem perlu dibaca bersama.

Contoh: skenario perubahan kondisi daya dapat melibatkan:
- Sistem deteksi/status sumber.
- Sistem transfer daya.
- Generator atau UPS sesuai arsitektur.
- Sistem distribusi downstream.
- BMS/EPMS.
- Cooling plant dan unit pendingin.
- Operator dan prosedur operasi.

Urutan aktual tidak boleh disimpulkan dari diagram konseptual. Gunakan SOO dan prosedur yang disetujui.

## 5.4 Interface matrix

Interface matrix membantu mengidentifikasi hubungan antara sistem, sinyal, tanggung jawab, dan respons yang diharapkan.

| Sistem sumber | Sistem tujuan | Contoh interface | Bukti yang dicari |
|---|---|---|---|
| Electrical equipment | EPMS | Meter/status/alarm | Point mapping, value, event |
| Cooling equipment | BMS | Status, alarm, sensor, command | Point-to-point, trend, FPT record |
| Fire alarm | BMS / Mechanical | Interface sesuai cause-and-effect | Approved interface test record |
| UPS | EPMS/BMS | Mode, alarm, parameter | Monitoring/communication record |
| Generator | Electrical controls / EPMS | Status dan sinyal kontrol | Approved functional/interface record |

Interface matrix proyek dapat lebih rinci. Pastikan arah sinyal, jenis komunikasi, kondisi pemicu, dan respons yang diharapkan jelas.

---

# 6. Perencanaan IST

IST memerlukan koordinasi lebih luas daripada tes individual. Pengujian dapat berdampak pada beberapa sistem sekaligus sehingga perencanaan dan persetujuan menjadi sangat penting.

## 6.1 Komponen IST Plan

IST Plan atau dokumen setara dapat mencakup:

1. Tujuan dan ruang lingkup.
2. Sistem dan peralatan yang termasuk.
3. Test boundary dan batas pengecualian.
4. Referensi OPR, BoD, SOO, drawings, dan prosedur.
5. Skenario pengujian.
6. Prerequisites/readiness.
7. Test sequence dan expected results.
8. Acceptance criteria.
9. Peran dan tanggung jawab.
10. Risk assessment dan metode pengendalian.
11. Permit dan LOTO requirements.
12. Komunikasi dan koordinasi Operations.
13. Monitoring dan evidence collection.
14. Stop-work criteria.
15. Recovery/rollback plan.
16. Deficiency, retest, dan reporting process.

## 6.2 Test boundary

Test boundary menentukan:
- Sistem apa yang termasuk dalam skenario.
- Peralatan mana yang akan terpengaruh.
- Batas fisik dan fungsional pengujian.
- Interface mana yang diuji.
- Beban atau area mana yang tidak boleh terdampak.
- Siapa yang bertanggung jawab pada tiap batas.

Boundary yang tidak jelas dapat menyebabkan tindakan tes memengaruhi peralatan atau layanan di luar lingkup.

## 6.3 Prerequisites

Contoh persyaratan sebelum IST:
- FPT yang menjadi prasyarat telah diselesaikan dan diterima sesuai proyek.
- Deficiency kritis yang menghalangi skenario telah ditangani.
- Semua prosedur dan skenario telah disetujui.
- Sistem berada pada konfigurasi awal yang ditetapkan.
- Owner/Operations menyetujui waktu dan dampak pengujian.
- Personel dan otoritas tiap sistem tersedia.
- Komunikasi antar-tim telah diuji.
- Alarm, monitoring, dan data logging siap.
- Risk assessment, PTW, dan LOTO sesuai.
- Recovery plan dan kondisi penghentian telah disepakati.
- Pihak witness dan approver telah diberi pemberitahuan.

## 6.4 Readiness review meeting

Sebelum IST, tim perlu meninjau:
- Tujuan dan skenario.
- Kondisi awal fasilitas.
- Batas pengujian.
- Risiko dan mitigasi.
- Peran setiap orang.
- Jalur komunikasi.
- Expected result.
- Kriteria penerimaan.
- Kondisi yang mengharuskan tes dihentikan.
- Rencana pemulihan dan verifikasi kondisi normal.

---

# 7. Skenario IST: Cara Berpikir

Skenario IST harus berangkat dari kebutuhan Owner dan filosofi desain, bukan dari ide spontan untuk membuat sistem mengalami gangguan.

Setiap skenario setidaknya perlu menjawab:

1. **Why:** mengapa skenario ini diuji?
2. **What:** fungsi atau interaksi apa yang ingin dibuktikan?
3. **Where:** sistem dan batas mana yang terlibat?
4. **Who:** siapa yang berwenang melaksanakan, mengamati, dan menyetujui?
5. **When:** kapan tes boleh dilakukan dan siapa yang harus diberi tahu?
6. **How:** prosedur aman apa yang telah disetujui?
7. **Expected result:** apa respons yang seharusnya terjadi?
8. **Acceptance criteria:** bagaimana hasil dinilai?
9. **Recovery:** bagaimana fasilitas dikembalikan ke kondisi yang disetujui?

## 7.1 Kategori skenario

Skenario dapat dikelompokkan menjadi:

- Normal operation.
- Abnormal condition.
- Loss or degradation of a component.
- Redundancy/failover response.
- Control/communication interface.
- Recovery and return to normal.
- Maintenance mode atau planned unavailability, jika masuk lingkup.

Istilah dan skenario spesifik harus mengikuti desain proyek. Tidak semua fasilitas memiliki konfigurasi atau skenario yang sama.

---

# 8. Contoh Skenario Terintegrasi — Konseptual

Contoh di bawah hanya menunjukkan sistem yang mungkin terlibat dan hal yang ingin dibuktikan. Ini **bukan urutan tindakan operasional** dan tidak boleh digunakan untuk melakukan simulasi gangguan.

## 8.1 Skenario A — Kondisi sumber listrik utama berubah

**Tujuan pembelajaran:** memahami hubungan antara sumber listrik, sistem transfer, generator/UPS, distribusi downstream, monitoring, dan operasi.

Sistem yang mungkin terlibat:
- Utility/MV/LV distribution.
- Generator.
- ATS atau sistem transfer sesuai desain.
- UPS dan battery.
- EPMS.
- BMS.
- Cooling equipment dan beban pendukung.

Hal yang ingin dibuktikan:
- Sistem mendeteksi dan melaporkan kondisi sesuai desain.
- Respons sistem daya sesuai SOO yang disetujui.
- Status dan alarm tampil pada monitoring yang benar.
- Beban kritis tetap berada dalam batas yang ditetapkan desain dan prosedur.
- Sistem pendingin serta kontrol tetap merespons sesuai strategi.
- Recovery dan return to normal dapat dilakukan sesuai prosedur.

Bukti potensial:
- Test script dan approved scenario.
- Event log dan timestamp.
- EPMS/BMS trends.
- Status peralatan.
- Catatan operator dan witness.
- Deficiency/retest record.

## 8.2 Skenario B — Salah satu komponen cooling tidak tersedia

**Tujuan pembelajaran:** memeriksa respons sistem pendingin ketika satu komponen tidak tersedia sesuai skenario yang telah disetujui.

Sistem yang mungkin terlibat:
- Chiller.
- Chilled water pumps.
- Cooling tower/condenser water.
- CRAH/CRAC.
- BMS.
- Alarm dan monitoring.

Hal yang ingin dibuktikan:
- Kondisi komponen terdeteksi.
- Alarm dan status ditampilkan sesuai desain.
- Komponen alternatif merespons sesuai SOO jika strategi redundansi mengaturnya.
- Parameter sistem dipantau.
- Tidak terjadi respons kontrol yang bertentangan.
- Recovery mengikuti prosedur.

## 8.3 Skenario C — Kehilangan komunikasi monitoring

**Tujuan pembelajaran:** memahami apa yang terjadi ketika komunikasi antara peralatan/gateway dan sistem monitoring terganggu dalam skenario yang disetujui.

Hal yang ingin dibuktikan:
- Gangguan komunikasi dapat dikenali.
- Alarm komunikasi muncul sesuai desain.
- Data stale/offline tidak disalahartikan sebagai kondisi normal.
- Kontrol lokal tetap mengikuti filosofi desain yang berlaku.
- Operator memiliki informasi dan prosedur yang sesuai.
- Pemulihan komunikasi dapat diverifikasi.

Jangan sengaja memutus jaringan operasional atau mengganggu OT network tanpa prosedur dan persetujuan khusus.

## 8.4 Skenario D — Interface Fire Alarm dengan sistem mekanis

**Tujuan pembelajaran:** memahami integrasi fire/life safety dengan sistem lain sesuai cause-and-effect yang disetujui.

Hal yang ingin dibuktikan:
- Sinyal yang relevan diterima sistem tujuan.
- Respons kontrol sesuai cause-and-effect.
- Alarm dan status ditampilkan pada sistem monitoring yang ditetapkan.
- Prosedur keselamatan gedung dan koordinasi pihak berwenang dipatuhi.

Pengujian harus menggunakan metode resmi dan koordinasi dengan pihak fire/life safety. Jangan mengaktifkan pelepasan media pemadam atau membuat kondisi kebakaran nyata sebagai metode latihan.

## 8.5 Skenario E — Return to normal setelah pengujian

Tujuan:
- Memastikan seluruh sistem kembali pada konfigurasi operasi yang disetujui.
- Memastikan alarm/event yang masih aktif ditangani.
- Memastikan peralatan tidak tertinggal dalam mode atau konfigurasi tes.
- Memastikan status monitoring konsisten.
- Memastikan semua temporary measure dikelola dan ditutup sesuai prosedur.

Recovery bukan langkah informal. Ia harus menjadi bagian dari skenario dan memiliki bukti verifikasi.

---

# 9. Redundancy, Failover, dan Resilience

## 9.1 Redundancy

Redundancy adalah penyediaan kapasitas, komponen, atau jalur alternatif agar fungsi tertentu tetap tersedia ketika komponen lain tidak tersedia, sesuai desain.

Contoh konfigurasi yang dapat dijumpai:
- N.
- N+1.
- 2N.
- 2N+1.

Makna dan penerapannya harus dibaca dalam konteks sistem dan desain proyek. Label redundansi saja tidak membuktikan bahwa failover berjalan benar.

## 9.2 Failover

Failover adalah perpindahan atau respons ke komponen/jalur alternatif ketika kondisi yang ditentukan terjadi.

Hal yang perlu dipahami:
- Apa kondisi pemicunya?
- Komponen/jalur alternatif mana yang tersedia?
- Apakah kapasitasnya sesuai kebutuhan desain?
- Bagaimana sistem mendeteksi kondisi?
- Apakah operator menerima alarm/status?
- Apakah ada batasan atau mode operasi tertentu?
- Bagaimana sistem kembali ke kondisi normal?

## 9.3 Resilience

Resilience adalah kemampuan fasilitas untuk mempertahankan atau memulihkan fungsi ketika menghadapi gangguan, sesuai tujuan desain dan strategi operasional.

Resilience tidak hanya bergantung pada perangkat. Faktor manusia, prosedur, monitoring, komunikasi, pemeliharaan, dan kesiapan operasi juga berpengaruh.

---

# 10. Integrasi Electrical dan Mechanical

Data center membutuhkan daya dan pendinginan secara bersamaan. Karena itu, gangguan pada satu sistem dapat memengaruhi sistem lainnya.

Contoh hubungan konseptual:

```text
          ELECTRICAL SYSTEM
                  |
                  v
          Power to Cooling Plant
                  |
                  v
       Chiller / Pump / CRAH Power
                  |
                  v
           COOLING SYSTEM
                  |
                  v
        Heat Removal from IT Space
                  |
                  v
         IT Equipment Environment
                  |
                  v
        Monitoring via BMS / EPMS
```

Pertanyaan integrasi yang perlu dipahami:
- Apakah peralatan pendingin memperoleh suplai dari jalur yang sesuai desain?
- Bagaimana respons cooling plant terhadap perubahan status daya?
- Apakah kontrol dan monitoring memiliki informasi yang benar?
- Apakah komponen standby tersedia sesuai strategi?
- Apakah alarm lintas sistem diteruskan dengan benar?
- Apakah operasi dan recovery dikoordinasikan?

Jawaban harus ditelusuri ke SLD, mechanical schematic, SOO, interface matrix, dan prosedur tes.

---

# 11. BMS, EPMS, dan Monitoring selama IST

BMS dan EPMS menjadi sumber informasi penting selama pengujian, tetapi data monitoring harus dipahami dengan benar.

## 11.1 Data yang dapat dikumpulkan

- Status peralatan.
- Alarm dan event.
- Timestamp.
- Trend parameter.
- Command dan feedback.
- Mode operasi.
- Communication status.
- Energy/power measurements sesuai lingkup.
- Temperature, pressure, flow, dan parameter lain sesuai instrumentasi.

## 11.2 Korelasi data

Ketika beberapa sistem terlibat, waktu kejadian harus dapat dibandingkan. Perbedaan waktu antar-controller, server, dan workstation dapat menyulitkan analisis.

Periksa sesuai prosedur proyek:
- Sinkronisasi waktu.
- Timestamp dan time zone.
- Identitas point.
- Kualitas dan kontinuitas data.
- Event sequence.
- Apakah data merupakan nilai aktual atau nilai terakhir yang tersimpan.

## 11.3 Command, status, dan feedback

```text
Control Logic / Operator
          |
          v
        COMMAND
          |
          v
     Field Equipment
          |
          v
     Actual Condition
          |
          v
       FEEDBACK
          |
          v
      BMS / EPMS
          |
          v
     Alarm / Trend / Event
```

Perintah yang terkirim tidak membuktikan peralatan telah merespons. Bandingkan command, status aktual, feedback, dan data pendukung.

## 11.4 Monitoring bukan pengganti verifikasi lapangan

BMS/EPMS dapat menampilkan status yang salah akibat:
- Point mapping yang keliru.
- Sensor tidak akurat.
- Komunikasi terputus.
- Scaling atau unit salah.
- Status stale.
- Wiring atau logic error.

Jika data monitoring tidak konsisten dengan kondisi yang diamati, catat perbedaannya dan eskalasikan. Jangan mengasumsikan salah satu sumber benar tanpa verifikasi.

---

# 12. Pelaksanaan IST: Peran dan Alur Konseptual

## 12.1 Alur umum

```text
1. Approved IST Plan and Scenario
                |
                v
2. Prerequisite / Readiness Review
                |
                v
3. Safety, Permit, LOTO and Coordination
                |
                v
4. Confirm Baseline / Initial Conditions
                |
                v
5. Authorized Team Executes Approved Scenario
                |
                v
6. Observe Cross-System Responses
                |
                v
7. Record Data, Alarm, Event and Evidence
                |
                v
8. Evaluate Expected vs Actual Results
                |
                v
9. Deficiency / Retest / Recovery
                |
                v
10. Formal Review and Sign-off
```

Ini adalah kerangka manajemen tes, bukan instruksi teknis untuk menjalankan skenario.

## 12.2 Peran utama

| Peran | Tanggung jawab umum |
|---|---|
| Owner / Operations | Menetapkan kebutuhan operasi dan menyetujui dampak sesuai tata kelola |
| Cx Authority / Cx Lead | Mengarahkan strategi, koordinasi, dan evaluasi Commissioning sesuai penugasan |
| Test Director / Test Coordinator | Mengkoordinasikan pelaksanaan skenario jika ditetapkan proyek |
| System Owner / Discipline Lead | Memastikan kesiapan dan personel sistem terkait |
| OEM / Specialist | Memberikan dukungan teknis sesuai kontrak dan kompetensi |
| Test Performer | Melaksanakan tindakan yang ditetapkan prosedur dan otorisasi |
| Commissioning Technician | Mendukung inspeksi, observasi, pencatatan, evidence, dan tugas teknis yang diotorisasi |
| Witness | Menyaksikan titik tes yang ditentukan |
| Safety Representative | Memantau penerapan kontrol keselamatan sesuai peran proyek |
| Document Control | Mengelola distribusi dan rekaman dokumen |

Penamaan jabatan dan tanggung jawab dapat berbeda antarproyek. RACI dan prosedur proyek menjadi acuan.

## 12.3 Komunikasi selama IST

Sebelum tes, sepakati:
- Siapa yang memberikan instruksi resmi.
- Siapa yang mengonfirmasi kondisi sistem.
- Saluran komunikasi utama dan cadangan.
- Istilah/status komunikasi yang digunakan.
- Siapa yang berhak memerintahkan stop.
- Bagaimana kondisi abnormal dieskalasikan.
- Siapa yang menyatakan recovery selesai.

Hindari instruksi ganda atau komunikasi informal yang tidak tercatat pada aktivitas berisiko tinggi.

---

# 13. Peran Commissioning Technician

## 13.1 Sebelum IST

- Membaca IST Plan dan skenario.
- Memahami test boundary.
- Meninjau SOO dan interface documents.
- Memastikan dokumen revisi yang berlaku tersedia.
- Memeriksa kesiapan checklist dan evidence sheet.
- Mengetahui personel, peran, dan jalur komunikasi.
- Mengikuti briefing keselamatan.
- Memahami kondisi awal, expected result, dan stop-work criteria.

## 13.2 Selama IST

Sesuai penugasan dan otorisasi:
- Mengamati respons peralatan dan sistem.
- Mencatat waktu dan urutan kejadian.
- Merekam status, alarm, event, dan parameter yang diminta.
- Mengambil screenshot/foto sesuai kebijakan proyek.
- Membandingkan pengamatan dengan expected result.
- Melaporkan deviasi dan kondisi abnormal.
- Tidak melakukan switching, bypass, perubahan setting, atau tindakan lain di luar kewenangan.

## 13.3 Setelah IST

- Memastikan evidence lengkap dan dapat ditelusuri.
- Memeriksa konsistensi waktu, tag, dan nomor skenario.
- Mencatat hasil aktual dan status.
- Membuat atau menghubungkan deficiency.
- Memastikan recovery status telah diverifikasi pihak berwenang.
- Mengirimkan rekaman melalui document control.
- Menjaga integritas data dan jejak revisi.

---

# 14. Safety dan Risk Management pada IST

IST dapat memiliki risiko lebih besar daripada pengujian individual karena beberapa sistem dapat berubah kondisi secara bersamaan.

## 14.1 Electrical hazards

- Electric shock.
- Arc flash/arc blast.
- Backfeed.
- Stored energy pada baterai dan kapasitor.
- Perubahan konfigurasi sumber.
- Gangguan suplai ke beban kritis.

Pengendalian:
- PTW, LOTO, switching procedure, dan otorisasi yang berlaku.
- Risk assessment khusus skenario.
- Batas area dan akses terkendali.
- PPE dan pendekatan sesuai penilaian risiko.
- Persetujuan Operations/Owner jika diperlukan.
- Recovery plan dan komunikasi yang jelas.

## 14.2 Mechanical dan cooling hazards

- Komponen berputar.
- Start otomatis/remote.
- Tekanan tersimpan.
- Permukaan panas/dingin.
- Kebocoran air dan permukaan licin.
- Bahan kimia water treatment.
- Kebisingan dan gas buang.

Pengendalian:
- Guard dan barrier.
- Pengendalian energi.
- Prosedur isolasi dan depressurization.
- SDS dan PPE bahan kimia.
- Pengendalian akses dan housekeeping.
- Pengawasan personel kompeten.

## 14.3 IT load dan service continuity

Skenario IST dapat memengaruhi ketersediaan layanan. Sebelum pengujian:
- Tentukan dampak terhadap beban dan area.
- Pastikan persetujuan yang diperlukan.
- Tetapkan batas pengujian.
- Siapkan monitoring dan komunikasi.
- Tetapkan recovery/rollback plan.
- Pastikan operasi mengetahui kondisi awal dan kondisi akhir yang diharapkan.
- Jangan melakukan tes pada sistem live tanpa otorisasi dan kontrol yang disyaratkan.

## 14.4 Fire and life safety

- Koordinasikan pengujian dengan pengelola gedung dan pihak berwenang.
- Pastikan metode pengujian disetujui.
- Lindungi penghuni, pekerja, dan layanan gedung.
- Jangan menonaktifkan atau mengubah proteksi tanpa proses formal.
- Jangan membuat kondisi kebakaran atau discharge media pemadam yang tidak direncanakan.

## 14.5 Stop-work conditions

Hentikan atau jangan mulai aktivitas dan eskalasikan jika:
- Skenario atau prosedur belum disetujui.
- Prerequisites penting belum terpenuhi.
- Test boundary tidak jelas.
- Permit, risk assessment, atau LOTO tidak sesuai.
- Ada pihak yang belum mengetahui atau menyetujui dampak tes.
- Komunikasi utama dan cadangan tidak tersedia.
- Kondisi aktual berbeda dari baseline.
- Alarm atau kondisi abnormal di luar skenario muncul.
- Ada risiko terhadap manusia, fasilitas, atau beban kritis.
- Ada instruksi untuk bypass proteksi atau melakukan tindakan di luar otorisasi.
- Recovery plan tidak tersedia atau tidak dapat dilaksanakan.

Ikuti prosedur emergency response dan stop-work proyek. Jangan mencoba memulihkan sistem sendiri di luar kewenangan.

---

# 15. Recovery dan Return to Normal

Recovery harus direncanakan sebelum tes, bukan dipikirkan setelah terjadi masalah.

## 15.1 Tujuan recovery

- Mengembalikan sistem ke konfigurasi operasi yang disetujui.
- Memastikan peralatan berada pada mode yang benar.
- Memastikan temporary measure telah ditangani.
- Memastikan alarm dan deficiency yang masih aktif diketahui.
- Memastikan monitoring menunjukkan kondisi yang konsisten.
- Mengonfirmasi sistem siap untuk operasi atau tahapan berikutnya.

## 15.2 Recovery checklist konseptual

| Item | Hal yang diverifikasi | Status / Catatan |
|---|---|---|
| Test scenario | Telah dihentikan/ditutup sesuai prosedur | |
| Equipment mode | Mode operasi sesuai kondisi yang disetujui | |
| System configuration | Konfigurasi sistem dikembalikan sesuai rencana | |
| Temporary bypass/inhibit | Status dan penutupan ditangani melalui otorisasi formal | |
| Alarm/event | Alarm aktif ditinjau dan dicatat | |
| BMS/EPMS | Status dan komunikasi konsisten | |
| Electrical system | Status dikonfirmasi oleh personel berwenang | |
| Mechanical system | Status dikonfirmasi oleh personel berwenang | |
| Critical load | Kondisi layanan diverifikasi pihak Operations | |
| Documentation | Log, deficiency, dan sign-off lengkap | |

Checklist ini bukan instruksi untuk mengubah konfigurasi. Verifikasi dan tindakan teknis hanya dilakukan pihak yang berwenang.

---

# 16. Dokumentasi dan IST Report

## 16.1 Dokumen yang umum dijumpai

- Approved IST Plan.
- Approved IST scenario/test script.
- Readiness review record.
- Risk assessment/JSA.
- PTW/LOTO references.
- System boundary/interface matrix.
- SOO dan cause-and-effect.
- Baseline condition record.
- BMS/EPMS trends dan event logs.
- Observation sheets.
- Test data.
- Deficiency/punch list.
- Retest records.
- Recovery/return-to-normal record.
- Final IST report dan sign-off.

## 16.2 Contoh format IST observation log

| Field | Isi |
|---|---|
| Project | Nama proyek |
| Scenario ID | Identitas skenario |
| Test Procedure / Revision | Nomor dan revisi |
| Date / Time | Tanggal dan waktu |
| Test Boundary | Batas sistem |
| Initial Condition | Kondisi awal |
| Event / Observation | Kejadian yang diamati |
| System / Equipment Tag | Sistem dan tag terkait |
| Expected Result | Hasil yang diharapkan |
| Actual Result | Hasil aktual |
| Alarm / Event Reference | Referensi alarm/event |
| Trend / Screenshot | Referensi bukti |
| Status | PASS / FAIL / HOLD / N/A sesuai definisi proyek |
| Deficiency Reference | Nomor temuan |
| Observer | Nama pengamat |
| Remarks | Catatan tambahan |

## 16.3 Menulis observasi yang baik

**Kurang baik:**

> Sistem listrik dan cooling bermasalah.

**Lebih baik:**

> Pada Scenario IST-XX, setelah kondisi yang ditetapkan dalam prosedur dinyatakan oleh Test Coordinator, status unit pendingin CH-XX pada BMS tidak sesuai dengan expected result pada langkah terkait. Waktu pengamatan, point reference, screenshot, dan event log dicatat. Temuan diteruskan kepada System Lead untuk evaluasi. Tidak dibuat kesimpulan akar masalah sebelum pemeriksaan teknis selesai.

Contoh ini hanya ilustrasi gaya pencatatan. Gunakan nomor skenario, tag, dan status proyek yang sebenarnya.

## 16.4 Struktur laporan akhir IST

Laporan akhir dapat mencakup:
1. Executive summary.
2. Tujuan dan ruang lingkup.
3. Referensi dokumen dan revisi.
4. Sistem dan batas yang diuji.
5. Daftar skenario.
6. Prerequisites dan baseline.
7. Personel dan witness.
8. Ringkasan hasil tiap skenario.
9. Bukti dan trend yang relevan.
10. Deficiency dan status penyelesaian.
11. Retest results.
12. Recovery/return-to-normal confirmation.
13. Open items dan batasan pengujian.
14. Kesimpulan sesuai kriteria proyek.
15. Sign-off.

Laporan harus menyebutkan batasan tes. Jangan menyatakan seluruh fasilitas bebas risiko hanya karena skenario yang direncanakan berhasil.

---

# 17. PASS, FAIL, HOLD, N/A pada IST

Gunakan definisi resmi proyek. Secara umum:

| Status | Arti umum | Tindakan |
|---|---|---|
| PASS | Hasil skenario memenuhi acceptance criteria | Lengkapi evidence dan sign-off |
| FAIL | Hasil tidak memenuhi acceptance criteria | Catat deficiency dan evaluasi dampak |
| HOLD | Tes ditunda/dihentikan atau menunggu keputusan/prasyarat | Jangan lanjut sebelum release |
| N/A | Bagian skenario tidak berlaku pada lingkup yang disetujui | Catat alasan dan dasar |

Satu skenario dapat memiliki beberapa langkah dengan status berbeda. Kesimpulan skenario harus mengikuti aturan penerimaan dalam prosedur proyek.

---

# 18. Deficiency, Retest, dan Regression Testing

## 18.1 Contoh deficiency IST

- Alarm lintas sistem tidak diteruskan ke workstation yang ditetapkan.
- Status peralatan pada EPMS tidak konsisten dengan kondisi aktual.
- Cooling standby tidak memberikan respons sesuai SOO.
- Timestamp event antar-sistem tidak dapat dikorelasikan.
- Recovery meninggalkan peralatan pada mode yang tidak sesuai.
- Interface signal tidak diterima oleh sistem tujuan.
- Respons kontrol berbeda dari cause-and-effect yang disetujui.

## 18.2 Format deficiency

**Kurang baik:**

> IST gagal total.

**Lebih baik:**

> Pada Scenario IST-03, test step 05, status feedback peralatan P-02 yang ditampilkan pada BMS tidak sesuai dengan expected result dalam prosedur revisi yang digunakan. Kondisi awal, waktu pengamatan, point reference, dan screenshot dicatat. Temuan memerlukan pemeriksaan interface/control oleh pihak berwenang. Status skenario ditentukan sesuai aturan penerimaan proyek.

## 18.3 Retest

Setelah perbaikan:
1. Pastikan tindakan korektif terdokumentasi.
2. Evaluasi dampak perbaikan terhadap sistem/interface lain.
3. Pastikan readiness dan baseline telah dipulihkan.
4. Revisi test procedure bila disetujui dan diperlukan.
5. Lakukan retest sesuai prosedur.
6. Catat hasil aktual dan evidence.
7. Perbarui deficiency register.

## 18.4 Regression testing

Regression testing dilakukan jika perubahan berpotensi memengaruhi fungsi lain yang sebelumnya telah diuji.

Contoh:
- Perubahan logic controller dapat memengaruhi alarm dan sequence lain.
- Perubahan point mapping dapat memengaruhi tampilan monitoring.
- Perubahan konfigurasi komunikasi dapat memengaruhi beberapa sistem.

Lingkup regression test ditetapkan oleh pihak proyek yang berwenang berdasarkan analisis dampak.

---

# 19. Studi Kasus

## Case Study 1 — Sistem individual lulus, integrasi tidak sesuai

**Situasi:** Pompa dan chiller masing-masing telah lulus FPT. Namun, dalam skenario integrasi yang disetujui, status permissive antara subsistem tidak diterima sesuai expected result.

**Pertanyaan:**
1. Mengapa hal ini dapat terjadi walaupun masing-masing sistem lulus FPT?
2. Apa yang perlu diperiksa?
3. Apa peran Technician?

**Pembahasan:**
1. FPT individual belum tentu membuktikan seluruh interface antar-sistem.
2. Periksa SOO, interface matrix, point mapping, komunikasi, logika, dan test evidence sesuai lingkup.
3. Technician mencatat kondisi aktual, waktu, tag, dan bukti; kemudian melaporkan kepada System Lead/Cx Lead. Perubahan logic dilakukan pihak berwenang.

## Case Study 2 — Status EPMS tidak konsisten

**Situasi:** Dalam IST, status salah satu peralatan terlihat normal pada EPMS, tetapi indikator lokal dan informasi dari operator menunjukkan kondisi berbeda.

**Pertanyaan:**
1. Apakah EPMS boleh langsung dianggap benar?
2. Apa tindakan yang tepat?

**Pembahasan:**
Tidak. Catat perbedaan dan sumber informasi yang diamati. Verifikasi point, komunikasi, timestamp, dan kondisi aktual melalui pihak berwenang. Jangan membuat kesimpulan tanpa pemeriksaan.

## Case Study 3 — Recovery belum dikonfirmasi

**Situasi:** Skenario IST telah selesai, tetapi belum ada konfirmasi bahwa semua sistem kembali ke konfigurasi operasi yang disetujui.

**Pertanyaan:**
1. Apakah laporan skenario dapat langsung dinyatakan selesai?
2. Apa yang harus dilakukan?

**Pembahasan:**
Status recovery harus diverifikasi dan direkam sesuai prosedur. Jangan menganggap sistem kembali normal hanya karena skenario tes berhenti.

## Case Study 4 — Komunikasi terputus

**Situasi:** Saat skenario berlangsung, komunikasi antara Test Coordinator dan salah satu tim sistem terputus.

**Pertanyaan:**
1. Apakah skenario boleh diteruskan?
2. Apa tindakan yang tepat?

**Pembahasan:**
Ikuti stop-work/hold criteria dalam prosedur. Aktivitas yang membutuhkan koordinasi tidak boleh diteruskan tanpa komunikasi yang memadai. Informasikan kepada koordinator dan tunggu komunikasi dipulihkan serta readiness dikonfirmasi.

## Case Study 5 — Skenario berdampak pada beban kritis

**Situasi:** Ada usulan untuk melakukan simulasi kehilangan sumber daya pada fasilitas yang terhubung ke beban operasional.

**Pertanyaan:**
1. Apakah Technician boleh langsung melaksanakannya?
2. Apa yang harus dipastikan?

**Pembahasan:**
Tidak. Harus ada prosedur, risk assessment, persetujuan Owner/Operations, test boundary, mitigasi, otorisasi personel, komunikasi, dan recovery plan yang disetujui. Jika tidak terpenuhi, tes tidak boleh dimulai.

---

# 20. Latihan Soal

Pilih jawaban paling tepat.

**1. Fokus utama IST adalah:**

A. Menguji warna dan finishing peralatan  
B. Membuktikan interaksi beberapa sistem pada skenario terintegrasi  
C. Mengganti seluruh desain  
D. Melakukan pemeliharaan rutin

**2. Apa perbedaan utama FPT dan IST?**

A. FPT memeriksa fungsi pada lingkup sistem; IST memeriksa integrasi lintas sistem  
B. Keduanya selalu identik  
C. IST hanya pemeriksaan visual  
D. FPT hanya untuk Electrical

**3. Dokumen yang membantu menjelaskan hubungan antar-sistem dan sinyal adalah:**

A. Interface matrix  
B. Timesheet  
C. Packing list  
D. Invoice

**4. Apakah lulus FPT individual otomatis membuktikan integrasi seluruh sistem lulus?**

A. Ya, selalu  
B. Tidak  
C. Hanya jika semua peralatan baru  
D. Hanya jika tidak ada alarm

**5. Mengapa recovery plan harus disiapkan sebelum IST?**

A. Agar laporan lebih panjang  
B. Agar sistem dapat dikembalikan secara terkendali ke kondisi yang disetujui  
C. Agar test script tidak diperlukan  
D. Agar semua alarm dapat dihapus

**6. Jika komunikasi tim terputus saat skenario yang membutuhkan koordinasi, Technician harus:**

A. Melanjutkan sendiri  
B. Mengikuti hold/stop-work procedure dan mengeskalasikan  
C. Mengubah sistem sendiri  
D. Mengabaikan kondisi

**7. Apakah monitoring EPMS/BMS selalu benar?**

A. Ya  
B. Tidak; data perlu dibandingkan dengan bukti dan kondisi aktual  
C. Hanya EPMS yang selalu benar  
D. Hanya BMS yang selalu benar

**8. Apa yang harus dilakukan jika recovery belum dikonfirmasi?**

A. Menganggap sistem normal  
B. Mencatat dan menunggu verifikasi pihak berwenang  
C. Menutup semua deficiency  
D. Menghapus event log

**9. Siapa yang boleh melakukan switching atau simulasi gangguan berisiko?**

A. Siapa pun yang berada di lokasi  
B. Technician tanpa otorisasi  
C. Personel kompeten dan berwenang sesuai prosedur dan persetujuan  
D. Pengunjung

**10. Tujuan regression testing adalah:**

A. Mengulang semua tes tanpa alasan  
B. Memeriksa apakah perubahan memengaruhi fungsi lain yang telah diuji  
C. Menghapus deficiency  
D. Mengganti acceptance criteria

## Kunci Jawaban

| Nomor | Jawaban | Alasan |
|---:|:---:|---|
| 1 | B | IST memeriksa respons lintas sistem |
| 2 | A | FPT dan IST memiliki fokus berbeda |
| 3 | A | Interface matrix memetakan hubungan sistem |
| 4 | B | Integrasi perlu dibuktikan melalui pengujian terintegrasi |
| 5 | B | Recovery harus terkendali dan direncanakan |
| 6 | B | Koordinasi adalah bagian dari pengendalian keselamatan |
| 7 | B | Monitoring dapat mengalami kesalahan atau data stale |
| 8 | B | Recovery harus diverifikasi |
| 9 | C | Tindakan berisiko memerlukan kompetensi dan otorisasi |
| 10 | B | Regression test memeriksa dampak perubahan pada fungsi lain |

---

# 21. Glosarium

| Istilah | Arti |
|---|---|
| IST | Integrated Systems Testing |
| FPT | Functional Performance Testing |
| OPR | Owner's Project Requirements |
| BoD | Basis of Design |
| SOO | Sequence of Operation |
| Interface Matrix | Dokumen pemetaan hubungan antar-sistem |
| Test Boundary | Batas lingkup sistem dan aktivitas yang diuji |
| Scenario | Kondisi pengujian terencana |
| Prerequisite | Persyaratan sebelum tes |
| Expected Result | Respons yang diharapkan |
| Acceptance Criteria | Kriteria formal penerimaan |
| Redundancy | Penyediaan komponen/jalur alternatif |
| Failover | Perpindahan/respons ke komponen atau jalur alternatif |
| Resilience | Kemampuan mempertahankan atau memulihkan fungsi |
| Recovery | Proses pemulihan ke kondisi operasi yang disetujui |
| Return to Normal | Konfirmasi kembali ke konfigurasi operasi normal yang ditetapkan |
| BMS | Building Management System |
| EPMS | Electrical Power Monitoring System |
| DCIM | Data Center Infrastructure Management |
| Cause-and-Effect | Pemetaan kondisi pemicu dan respons yang dirancang |
| Event Log | Rekaman kejadian sistem |
| Trend | Rekaman perubahan parameter dari waktu ke waktu |
| Regression Testing | Pengujian dampak perubahan terhadap fungsi lain |
| Deficiency | Ketidaksesuaian yang perlu ditindaklanjuti |
| Test Coordinator | Pihak yang mengoordinasikan pelaksanaan tes sesuai penugasan |

---

# 22. Ringkasan Modul 17

Poin terpenting:

1. Cx5 dalam kurikulum ini adalah Integrated Systems Testing.
2. IST memeriksa interaksi dan respons beberapa sistem pada skenario yang direncanakan.
3. FPT individual yang lulus belum otomatis membuktikan seluruh integrasi lulus.
4. OPR, BoD, SOO, interface matrix, cause-and-effect, dan IST procedure menjadi dasar pengujian.
5. Setiap skenario harus memiliki tujuan, test boundary, prerequisites, expected result, acceptance criteria, dan recovery plan.
6. Electrical, Mechanical, Plumbing, BMS, EPMS, serta sistem fire/life safety dapat saling berinteraksi sesuai desain.
7. Data monitoring perlu dikorelasikan dengan kondisi aktual dan bukti lain.
8. IST memerlukan koordinasi erat dengan Owner/Operations dan personel berwenang.
9. Simulasi gangguan, switching, energization, dan perubahan konfigurasi tidak boleh dilakukan tanpa prosedur serta otorisasi.
10. Recovery dan return to normal merupakan bagian penting dari skenario.
11. Deficiency dan retest harus dapat ditelusuri.
12. Laporan harus menyatakan batasan dan skenario yang benar-benar diuji.

## Checklist pemahaman pribadi

- [ ] Saya dapat menjelaskan tujuan IST.
- [ ] Saya dapat membedakan FPT dan IST.
- [ ] Saya memahami OPR, BoD, SOO, dan interface matrix.
- [ ] Saya dapat menjelaskan test boundary dan prerequisites.
- [ ] Saya memahami contoh interaksi Electrical dan Mechanical.
- [ ] Saya memahami peran BMS/EPMS selama IST.
- [ ] Saya memahami redundancy, failover, dan recovery.
- [ ] Saya dapat mencatat event dan observasi secara objektif.
- [ ] Saya memahami batas otorisasi dan stop-work conditions.
- [ ] Saya memahami bahwa recovery harus diverifikasi dan didokumentasikan.

---

# 23. Referensi dan Sumber Acuan

Gunakan sumber berikut sesuai penerapan pada proyek:

1. Commissioning Plan dan Commissioning Specification proyek.
2. Approved OPR dan Basis of Design.
3. Approved SOO, control narrative, alarm matrix, dan cause-and-effect.
4. Approved IST Plan, scenario, test script, dan ITP.
5. Approved SLD, mechanical schematics, P&ID, interface matrix, dan equipment datasheets.
6. OEM Installation, Operation & Maintenance Manuals.
7. Approved risk assessment/JSA, PTW, LOTO, switching, dan emergency procedures.
8. Standar teknis yang secara eksplisit dirujuk dalam kontrak atau spesifikasi proyek.

> **Prinsip akhir:** IST membuktikan perilaku sistem dalam skenario dan batas yang benar-benar diuji. Jangan menggeneralisasi hasil satu skenario menjadi jaminan semua kondisi. Jangan melakukan switching, simulasi gangguan, bypass proteksi, atau perubahan konfigurasi tanpa prosedur, persetujuan, kompetensi, dan otorisasi yang sesuai.
