[19_DEFICIENCY_MANAGEMENT_TROUBLESHOOTING_RETESTING.md](https://github.com/user-attachments/files/36976276/19_DEFICIENCY_MANAGEMENT_TROUBLESHOOTING_RETESTING.md)
# MODULE 19 — DEFICIENCY MANAGEMENT, TROUBLESHOOTING & RETESTING
## Pengelolaan Temuan, Analisis Masalah, Tindakan Perbaikan, dan Pengujian Ulang pada Data Center Commissioning

> **Tujuan modul:** Membekali Commissioning Technician dengan pemahaman sistematis untuk mengenali, mencatat, mengomunikasikan, menindaklanjuti, memverifikasi, dan membantu menutup deficiency selama proses commissioning data center.
>
> **Catatan penting:** Istilah, klasifikasi, alur persetujuan, target penyelesaian, dan kewenangan penutupan temuan berbeda antarproyek. Selalu ikuti Commissioning Plan, Quality Plan, prosedur deficiency/punch list, kontrak, ITP, test procedure, serta arahan personel proyek yang berwenang. Contoh dalam modul ini bersifat pembelajaran, bukan prosedur proyek atau acceptance criteria yang mengikat.

---

## 1. Learning Objectives

Setelah mempelajari modul ini, peserta diharapkan mampu:

1. Menjelaskan arti deficiency dan alasan temuan harus dikelola secara formal.
2. Membedakan deficiency, punch item, NCR, observation, hold point, dan RFI/TQ secara umum.
3. Menulis laporan temuan yang objektif, jelas, dapat ditelusuri, dan memiliki bukti.
4. Memahami alur pengelolaan temuan dari identifikasi sampai penutupan.
5. Memahami pendekatan troubleshooting yang aman dan berbasis bukti.
6. Membedakan symptom, root cause, corrective action, dan preventive action.
7. Memahami verifikasi perbaikan, retest, serta regression testing.
8. Mengetahui peran Commissioning Technician dan kapan harus melakukan eskalasi.
9. Memahami contoh temuan pada sistem Electrical, Mechanical, Plumbing, serta BMS/EPMS.
10. Mengisi deficiency register dan mendukung proses handover dengan catatan yang dapat diaudit.

---

## 2. Apa Itu Deficiency?

**Deficiency** adalah kondisi, ketidaksesuaian, kekurangan, atau hasil pemeriksaan/pengujian yang menunjukkan bahwa suatu item belum memenuhi persyaratan, gambar yang disetujui, spesifikasi, prosedur, design intent, atau kriteria penerimaan yang berlaku.

Dalam commissioning, deficiency dapat ditemukan saat:

- Pemeriksaan dokumen.
- Receiving inspection.
- Installation verification atau Cx2.
- Pre-commissioning dan startup atau Cx3.
- Functional Performance Testing (FPT) atau Cx4.
- Integrated Systems Testing (IST) atau Cx5.
- Pemeriksaan akhir dan proses handover.

### 2.1 Contoh sederhana

Misalnya, pada inspeksi instalasi panel listrik ditemukan label identifikasi feeder tidak sesuai dengan approved drawing.

Temuan tersebut perlu dicatat karena:

- Identifikasi yang salah dapat membingungkan personel operasi dan pemeliharaan.
- Dokumen dan kondisi lapangan tidak konsisten.
- Pemeriksaan atau pekerjaan lanjutan dapat terhambat.
- Temuan perlu diperbaiki dan diverifikasi sebelum dinyatakan selesai.

Commissioning Technician tidak cukup hanya mengatakan, “Label panel salah.” Temuan harus menjelaskan lokasi, identitas panel, label yang terpasang, referensi yang berlaku, serta bukti pendukung.

### 2.2 Mengapa deficiency management penting?

Tanpa pengelolaan temuan yang baik:

- Temuan dapat terlupakan atau ditemukan berulang kali.
- Tidak jelas siapa yang bertanggung jawab memperbaiki.
- Pengujian dapat dilanjutkan ketika prasyarat belum terpenuhi.
- Risiko keselamatan atau keandalan sistem dapat tidak ditangani dengan benar.
- Bukti perbaikan dan pengujian ulang tidak lengkap.
- Tim operasi menerima sistem dengan masalah yang belum diketahui atau belum disepakati.

Deficiency management membuat setiap temuan memiliki identitas, status, penanggung jawab, bukti, dan keputusan penutupan yang dapat ditelusuri.

---

## 3. Perbedaan Istilah yang Sering Digunakan

Istilah di bawah merupakan gambaran umum. Definisi formal harus mengikuti prosedur proyek.

| Istilah | Makna umum | Contoh |
|---|---|---|
| Deficiency | Temuan bahwa kondisi atau hasil belum memenuhi persyaratan | Hasil test menunjukkan fungsi alarm tidak sesuai SOO |
| Punch item / Punch list | Daftar pekerjaan atau item yang masih harus diselesaikan | Label, finishing, dokumentasi, atau item instalasi yang belum lengkap |
| NCR (Non-Conformance Report) | Catatan formal dalam proses quality untuk ketidaksesuaian terhadap persyaratan | Material terpasang berbeda dari material yang disetujui |
| Observation | Catatan pengamatan atau potensi masalah; belum tentu diklasifikasikan sebagai nonconformance | Potensi akses perawatan yang kurang nyaman |
| Hold point | Titik pemeriksaan/persetujuan yang mengharuskan pekerjaan berhenti atau tidak dilanjutkan sebelum release yang diwajibkan | Tahap inspeksi yang mensyaratkan witness atau approval |
| RFI (Request for Information) / TQ (Technical Query) | Permintaan klarifikasi teknis atas informasi yang belum jelas atau bertentangan | Drawing dan spesifikasi memberikan informasi yang tidak konsisten |

**Penting:** Satu kondisi dapat memerlukan lebih dari satu proses. Sebagai contoh, temuan deficiency dapat memicu NCR menurut Quality Plan, sementara pertanyaan tentang solusi desain dapat memerlukan RFI/TQ. Jangan mengubah klasifikasi sendiri tanpa mengikuti prosedur proyek.

### 3.1 Deficiency bukan otomatis NCR

- Deficiency adalah istilah umum untuk kondisi yang ditemukan belum memenuhi persyaratan.
- NCR biasanya merupakan catatan formal ketidaksesuaian dalam sistem Quality.
- Punch item dapat berisi pekerjaan yang belum selesai, termasuk item administratif atau finishing.
- Observation dapat digunakan untuk mencatat kondisi yang perlu diperhatikan.

Gunakan istilah dan formulir yang ditetapkan proyek.

---

## 4. Siklus Pengelolaan Deficiency

Alur umum:

```text
┌─────────────────────────┐
│ 1. IDENTIFY             │
│ Temukan kondisi/masalah │
└────────────┬────────────┘
             │
             v
┌─────────────────────────┐
│ 2. RECORD               │
│ Catat lokasi, referensi,│
│ kondisi aktual, bukti   │
└────────────┬────────────┘
             │
             v
┌─────────────────────────┐
│ 3. CLASSIFY & PRIORITIZE│
│ Klasifikasi dan nilai   │
│ prioritas sesuai proyek │
└────────────┬────────────┘
             │
             v
┌─────────────────────────┐
│ 4. ASSIGN               │
│ Tentukan owner temuan   │
│ dan pihak terkait       │
└────────────┬────────────┘
             │
             v
┌─────────────────────────┐
│ 5. INVESTIGATE          │
│ Analisis bukti dan      │
│ kemungkinan penyebab    │
└────────────┬────────────┘
             │
             v
┌─────────────────────────┐
│ 6. CORRECT              │
│ Lakukan tindakan yang   │
│ disetujui dan aman      │
└────────────┬────────────┘
             │
             v
┌─────────────────────────┐
│ 7. VERIFY / RETEST      │
│ Periksa hasil perbaikan │
│ dan lakukan test ulang  │
└────────────┬────────────┘
             │
             v
┌─────────────────────────┐
│ 8. REVIEW & CLOSE       │
│ Otoritas proyek meninjau│
│ bukti dan menutup item  │
└─────────────────────────┘
```

Temuan dapat kembali ke tahap investigasi atau tindakan perbaikan jika verifikasi gagal. Status “selesai diperbaiki” belum tentu sama dengan “resmi ditutup”.

### 4.1 Tahap 1 — Identify

Temuan dapat berasal dari:

- Ketidaksesuaian antara instalasi aktual dan approved drawing.
- Kerusakan atau kondisi fisik yang tidak dapat diterima.
- Dokumen atau sertifikat yang belum tersedia.
- Hasil inspeksi yang tidak memenuhi persyaratan.
- Hasil pengujian yang tidak sesuai acceptance criteria.
- Alarm, interlock, status, atau feedback yang tidak sesuai prosedur.
- Ketidaksesuaian antarsistem yang ditemukan saat FPT atau IST.

Saat menemukan masalah, jangan langsung menyimpulkan penyebabnya. Catat dahulu fakta yang terlihat atau hasil yang terukur.

### 4.2 Tahap 2 — Record

Catat temuan secepatnya melalui sistem atau formulir resmi proyek. Gunakan bahasa faktual dan hindari tuduhan.

Informasi minimum yang umumnya berguna:

- Nomor ID temuan.
- Tanggal dan waktu ditemukan.
- Gedung, ruang, lantai, area, atau lokasi spesifik.
- Tag number dan identitas peralatan.
- Disiplin: Electrical, Mechanical, Plumbing, Controls, atau lainnya.
- Deskripsi kondisi aktual.
- Persyaratan atau referensi yang relevan.
- Bukti foto, hasil pengukuran, atau test record.
- Dampak atau risiko yang diketahui.
- Nama/organisasi penanggung jawab sesuai penetapan proyek.
- Prioritas dan status sesuai prosedur.
- Target tindak lanjut bila ditetapkan.
- Bukti perbaikan, hasil verifikasi, dan persetujuan penutupan.

### 4.3 Tahap 3 — Classify & Prioritize

Klasifikasi dan prioritas membantu proyek menentukan urutan penanganan. Namun, tidak ada satu skema severity yang berlaku universal untuk semua proyek.

Sebagai **contoh pembelajaran saja**, proyek dapat menggunakan kategori seperti:

| Contoh kategori | Gambaran umum | Contoh ilustratif |
|---|---|---|
| Critical / High | Berpotensi menimbulkan bahaya serius, merusak peralatan, atau mengganggu fungsi kritis | Kondisi yang menunjukkan potensi bahaya listrik atau proteksi kritis tidak berfungsi |
| Major / Medium | Mempengaruhi fungsi, performa, redundansi, atau keberhasilan pengujian | Fungsi failover yang dipersyaratkan belum terbukti |
| Minor / Low | Tidak langsung mengganggu fungsi utama, tetapi tetap harus diselesaikan sesuai ketentuan | Label atau dokumentasi yang belum lengkap |

Kategori di atas bukan standar universal dan tidak boleh digunakan menggantikan matriks risiko proyek.

Prioritas perlu mempertimbangkan:

- Dampak terhadap keselamatan manusia.
- Dampak terhadap aset dan peralatan.
- Dampak terhadap availability dan reliability.
- Dampak terhadap redundancy dan maintainability.
- Dampak terhadap pengujian berikutnya.
- Dampak terhadap jadwal dan handover.
- Persyaratan kontrak dan prosedur proyek.

**Keselamatan selalu menjadi pertimbangan utama.** Jika ada kondisi yang berpotensi membahayakan, jangan melanjutkan pekerjaan atau pengujian yang terdampak. Ikuti stop-work, emergency, permit, dan escalation procedure proyek.

### 4.4 Tahap 4 — Assign

Temuan harus diarahkan kepada pihak yang ditunjuk oleh struktur proyek. Pihak tersebut dapat berupa kontraktor, subcontractor, vendor/OEM, design team, controls contractor, atau pihak lain sesuai tanggung jawab kontrak.

Commissioning Technician:

- Memastikan deskripsi temuan dapat dipahami.
- Mengirimkan atau melaporkan temuan melalui jalur yang ditetapkan.
- Tidak menunjuk pihak yang bertanggung jawab berdasarkan dugaan pribadi.
- Mengeskalasi jika tidak jelas siapa pemilik tindakan.

### 4.5 Tahap 5 — Investigate

Investigasi bertujuan memahami kondisi dan penyebab berdasarkan bukti. Investigasi dapat melibatkan pemeriksaan dokumen, histori alarm, trend, hasil pengukuran, inspeksi, dan wawancara personel terkait.

Jangan melakukan pengujian tambahan, membuka enclosure, mengubah setting, melakukan switching, atau menjalankan peralatan hanya untuk membuktikan dugaan tanpa otorisasi dan prosedur yang sesuai.

### 4.6 Tahap 6 — Correct

Tindakan perbaikan harus:

- Disetujui pihak yang berwenang.
- Sesuai spesifikasi, drawing, prosedur, dan rekomendasi OEM.
- Dilakukan oleh personel yang kompeten dan berwenang.
- Memperhatikan permit, risk assessment, LOTO, dan kontrol keselamatan.
- Didokumentasikan, termasuk perubahan dokumen jika diperlukan.

Commissioning Technician umumnya mengamati, mencatat, dan membantu verifikasi sesuai penugasan. Ia tidak otomatis berwenang melakukan modifikasi instalasi atau perubahan konfigurasi.

### 4.7 Tahap 7 — Verify / Retest

Setelah tindakan perbaikan, periksa apakah:

1. Perbaikan benar-benar telah dilakukan.
2. Kondisi aktual sesuai persyaratan yang berlaku.
3. Bukti perbaikan tersedia.
4. Pengujian ulang yang diwajibkan telah dilaksanakan.
5. Hasil pengujian memenuhi acceptance criteria yang disetujui.
6. Tidak muncul dampak samping yang perlu diperiksa.

### 4.8 Tahap 8 — Review & Close

Penutupan dilakukan oleh pihak yang memiliki kewenangan sesuai prosedur proyek. Bukti yang biasanya ditinjau meliputi:

- Deskripsi awal dan referensi persyaratan.
- Catatan tindakan perbaikan.
- Foto atau bukti kondisi setelah perbaikan.
- Test sheet atau retest report.
- Persetujuan/witness record jika dipersyaratkan.
- Pembaruan drawing atau dokumen jika relevan.

Jangan menyatakan item resmi closed hanya karena pekerjaan fisiknya terlihat selesai. Ikuti approval workflow.

---

## 5. Cara Menulis Deficiency Report yang Baik

Laporan temuan yang baik harus **spesifik, objektif, dapat diverifikasi, dan dapat ditelusuri**.

### 5.1 Struktur deskripsi

Gunakan pola:

**Lokasi + Identitas peralatan + Kondisi aktual + Persyaratan/referensi + Bukti + Dampak/implikasi yang diketahui.**

Contoh kurang baik:

> Panel bermasalah. Tolong diperbaiki.

Masalah dari kalimat tersebut:
- Tidak menyebut lokasi.
- Tidak menyebut tag panel.
- Tidak menjelaskan kondisi yang ditemukan.
- Tidak menyebut persyaratan yang tidak terpenuhi.
- Tidak memiliki bukti yang dapat ditelusuri.

Contoh lebih baik:

> Pada ruang Electrical Room ER-02, panel DB-ER02-01 ditemukan memiliki label identifikasi feeder yang berbeda dari approved single-line diagram revisi yang berlaku saat inspeksi. Foto label aktual dan referensi drawing dilampirkan. Mohon dilakukan verifikasi oleh pihak yang bertanggung jawab dan koreksi sesuai dokumen yang disetujui. Item ini perlu diverifikasi kembali sebelum dinyatakan selesai.

Contoh tersebut tetap harus dilengkapi nomor drawing/revisi dan detail aktual dari proyek.

### 5.2 Checklist kualitas laporan

- [ ] Lokasi spesifik dicantumkan.
- [ ] Tag number/peralatan dicantumkan.
- [ ] Kondisi aktual dijelaskan secara objektif.
- [ ] Referensi persyaratan dan revisi dokumen benar.
- [ ] Bukti foto atau test record dilampirkan.
- [ ] Dampak ditulis berdasarkan fakta, bukan dugaan.
- [ ] Tidak menyalahkan individu atau organisasi tanpa dasar.
- [ ] Tindakan yang diminta jelas, tetapi tidak mendikte solusi desain tanpa otorisasi.
- [ ] Status, prioritas, dan owner mengikuti prosedur proyek.

### 5.3 Foto dan bukti

Foto yang baik sebaiknya:

- Menunjukkan konteks lokasi.
- Memperlihatkan detail temuan dengan jelas.
- Memuat tag/label bila relevan.
- Tidak mengganggu keselamatan atau melanggar aturan keamanan lokasi.
- Diberi nama file atau referensi yang dapat ditelusuri.
- Tidak diedit sehingga mengubah makna bukti.

Untuk hasil pengujian, simpan test sheet, instrument ID, status kalibrasi bila diwajibkan, tanggal, kondisi pengujian, dan identitas personel sesuai prosedur proyek.

---

## 6. Troubleshooting: Memahami Masalah Secara Sistematis

**Troubleshooting** adalah proses sistematis untuk memahami gejala, mengumpulkan bukti, menguji hipotesis secara terkendali, dan membantu menemukan penyebab masalah.

Troubleshooting bukan kegiatan menebak-nebak atau mencoba mengubah berbagai setting sampai sistem terlihat normal.

### 6.1 Bedakan symptom, root cause, dan action

| Istilah | Arti | Contoh |
|---|---|---|
| Symptom | Gejala yang terlihat | Alarm high temperature muncul |
| Root cause | Penyebab mendasar yang telah didukung bukti | Penyebab terkonfirmasi setelah investigasi oleh tim berwenang |
| Correction | Tindakan untuk memperbaiki kondisi yang ditemukan | Mengoreksi kondisi sesuai solusi yang disetujui |
| Corrective action | Tindakan untuk menghilangkan penyebab ketidaksesuaian agar tidak berulang | Memperbaiki proses atau komponen penyebab sesuai hasil analisis |
| Preventive action | Tindakan untuk mencegah potensi masalah serupa | Memperbaiki kontrol proses atau inspeksi berdasarkan risiko |

Jangan menyebut dugaan sebagai root cause sebelum ada bukti yang cukup.

### 6.2 Alur troubleshooting berbasis bukti

```text
GEJALA DITEMUKAN
       |
       v
PASTIKAN KESELAMATAN & OTORISASI
       |
       v
KUMPULKAN FAKTA
(alarm, trend, test record, kondisi visual)
       |
       v
BANDINGKAN DENGAN PERSYARATAN
(SOO, drawing, spesifikasi, OEM)
       |
       v
SUSUN HIPOTESIS
       |
       v
TINJAU HIPOTESIS DENGAN PIHAK BERWENANG
       |
       v
TINDAKAN DISETUJUI & DIKENDALIKAN
       |
       v
VERIFIKASI / RETEST
       |
       v
DOKUMENTASI & REVIEW
```

### 6.3 Metode 5 Whys

Metode 5 Whys mengajukan pertanyaan “mengapa?” secara berulang untuk menggali penyebab yang lebih mendasar. Tidak harus selalu tepat lima pertanyaan. Hentikan ketika penyebab telah didukung bukti dan dapat ditindaklanjuti.

Contoh ilustratif:

- Masalah: status pompa pada BMS tidak sesuai kondisi aktual.
- Mengapa? Sinyal status yang diterima controller tidak berubah sesuai kondisi.
- Mengapa? Jalur feedback atau konfigurasi point diduga tidak sesuai.
- Mengapa? Perlu diperiksa mapping point dan dokumen kontrol.
- Mengapa? Investigasi menemukan dokumen mapping yang digunakan tidak sama dengan revisi yang disetujui.
- Kesimpulan: penyebab harus dikonfirmasi melalui pemeriksaan dokumen dan verifikasi teknis; jangan menetapkannya hanya dari alur pertanyaan.

### 6.4 Fishbone / Ishikawa

Diagram sebab-akibat membantu tim mengelompokkan kemungkinan penyebab. Kategori yang dapat digunakan misalnya:

```text
                 PEOPLE
                   |
METHODS -------- PROBLEM -------- MATERIALS
                   |
              EQUIPMENT
                   |
              MEASUREMENT
                   |
              ENVIRONMENT
```

Contoh kelompok:
- People: kompetensi, komunikasi, atau serah terima informasi.
- Methods: prosedur, urutan kerja, atau metode pengujian.
- Materials: material, komponen, atau part number.
- Equipment: kondisi peralatan atau konfigurasi.
- Measurement: instrumen, metode pengukuran, atau kualitas data.
- Environment: temperatur, kelembapan, debu, getaran, atau kondisi lokasi.

Fishbone menghasilkan daftar kemungkinan, bukan bukti bahwa semua kemungkinan tersebut benar.

---

## 7. Deficiency pada Sistem Electrical

Contoh temuan yang dapat muncul:

| Area | Contoh temuan | Bukti yang mungkin diperlukan |
|---|---|---|
| Switchgear / LV panel | Label feeder tidak sesuai approved drawing | Foto label, drawing revision, inspection record |
| Transformer | Dokumen test report belum tersedia | Document register, FAT/test dossier |
| UPS | Alarm atau status yang diuji tidak sesuai prosedur | Approved test sheet, event log, trend |
| Battery | Identifikasi string atau koneksi tidak sesuai dokumen | Foto, approved drawing, inspection record |
| Generator | Dokumen atau hasil pemeriksaan belum memenuhi persyaratan proyek | Test report, checklist, record vendor |
| Grounding/bonding | Sambungan terlihat belum lengkap atau tidak sesuai detail yang disetujui | Foto, drawing, hasil pengujian oleh personel berwenang |
| EPMS | Data metering tidak konsisten dengan referensi yang disetujui | Trend, meter record, point list |

**Batasan keselamatan:** Pemeriksaan atau troubleshooting pada sistem listrik bertegangan, switching, pengujian proteksi, perubahan setting, dan pengukuran berisiko tinggi hanya boleh dilakukan oleh personel kompeten dan berwenang menggunakan prosedur, permit, risk assessment, serta LOTO yang berlaku. Jangan membuka panel atau menyentuh konduktor untuk mencari penyebab tanpa otorisasi.

### Contoh kasus Electrical

**Temuan:** Status UPS pada EPMS menunjukkan kondisi berbeda dari status yang tercatat pada panel/HMI saat pengujian.

Langkah dokumentasi dan koordinasi:

1. Catat tag UPS, lokasi, waktu, dan kondisi pengujian.
2. Simpan bukti status pada sumber yang diizinkan, misalnya screenshot atau event log sesuai aturan keamanan proyek.
3. Catat point name dan referensi point list/SOO yang berlaku.
4. Laporkan perbedaan tanpa menyimpulkan bahwa UPS rusak.
5. Koordinasikan investigasi dengan tim Controls/EPMS dan vendor terkait.
6. Setelah perbaikan yang disetujui, verifikasi point sesuai prosedur.
7. Lampirkan hasil retest dan minta review sesuai workflow.

---

## 8. Deficiency pada Sistem Mechanical

Contoh temuan:

| Area | Contoh temuan | Bukti yang mungkin diperlukan |
|---|---|---|
| Chiller | Alarm atau status operasi tidak sesuai SOO | Test record, alarm log, trend |
| CRAH/CRAC | Pembacaan sensor tidak konsisten dengan referensi pengukuran | Data sensor, instrumen pembanding yang disetujui |
| Chilled water pump | Feedback status tidak sesuai kondisi yang diamati | Point list, trend, test sheet |
| Valve/actuator | Indikasi posisi tidak sesuai hasil verifikasi | Foto/record posisi, point-to-point record |
| Piping | Identifikasi jalur atau arah aliran tidak sesuai dokumen | P&ID, line list, foto |
| Cooling tower | Dokumen atau hasil pemeriksaan kualitas air belum lengkap | Water treatment record, test report |
| Airflow | Hasil pengujian tidak memenuhi kriteria yang disetujui | TAB report, approved test procedure |

### Contoh kasus Mechanical

**Temuan:** Alarm temperatur supply air muncul saat FPT.

Jangan langsung menyimpulkan bahwa unit pendingin rusak. Informasi yang perlu dikumpulkan sesuai prosedur antara lain:

- Tag unit dan lokasi.
- Mode operasi ketika alarm muncul.
- Timestamp alarm.
- Trend temperatur terkait.
- Setpoint dan batas alarm dari dokumen yang disetujui.
- Status fan, valve, dan sensor yang relevan.
- Kondisi beban dan kondisi lingkungan yang dicatat saat pengujian.

Investigasi dan tindakan teknis dilakukan oleh tim berwenang. Commissioning Technician mendukung pengumpulan data dan pencatatan hasil verifikasi.

---

## 9. Deficiency pada Sistem Plumbing dan Water

Contoh temuan:

| Area | Contoh temuan | Bukti yang mungkin diperlukan |
|---|---|---|
| Chilled water piping | Label jalur tidak sesuai P&ID | Foto, P&ID revision |
| Valve | Tag valve tidak sesuai valve schedule | Foto, valve schedule |
| Pump | Dokumen hasil pemeriksaan belum lengkap | Checklist, test report |
| Drainage | Kondisi drain tidak sesuai detail yang disetujui | Foto, drawing |
| Leak detection | Alarm tidak muncul sesuai test procedure | Test sheet, alarm log |
| Water treatment | Record kualitas air belum lengkap | Water treatment log/report |
| Tank | Identifikasi level atau alarm belum terbukti | Point list, functional test record |

### Contoh kasus Plumbing

**Temuan:** Sistem leak detection tidak menghasilkan alarm pada titik uji yang ditentukan dalam approved test procedure.

Data yang perlu dicatat:

- Lokasi dan tag sensor.
- Referensi test procedure dan revisi.
- Kondisi awal sistem.
- Hasil aktual yang diamati.
- Alarm/event log yang tersedia.
- Identitas titik uji.
- Status perangkat dan integrasi BMS yang relevan.

Jangan melakukan simulasi kebocoran atau mengganggu sistem tanpa metode pengujian yang disetujui. Pastikan metode dan bahan uji sesuai instruksi OEM serta prosedur proyek.

---

## 10. Deficiency pada BMS, EPMS, dan Controls

Masalah Controls sering terlihat sebagai perbedaan antara kondisi fisik, sinyal, command, feedback, alarm, dan tampilan operator.

| Jenis temuan | Contoh |
|---|---|
| Point mapping | Point pada HMI terhubung ke tag yang salah |
| Status | Status RUN tidak sesuai feedback yang diharapkan |
| Command | Command tidak menghasilkan respons sesuai SOO |
| Alarm | Alarm tidak muncul atau muncul dengan kondisi yang tidak sesuai prosedur |
| Trend | Data trend tidak tersedia atau timestamp tidak konsisten |
| Communication | Status komunikasi perangkat tidak sesuai kondisi yang disyaratkan |
| Interlock | Bukti fungsi interlock belum memenuhi test procedure |

Dokumen yang dapat digunakan:
- Approved point list.
- Sequence of Operation (SOO).
- Control schematic.
- Network architecture.
- Alarm matrix.
- Cause & effect matrix.
- Point-to-point test record.
- Functional test procedure.

Perubahan logic, parameter, network configuration, alarm limit, atau interlock tidak boleh dilakukan secara informal. Harus melalui change control dan otorisasi yang berlaku.

---

## 11. Retesting dan Regression Testing

### 11.1 Apa itu retest?

**Retest** adalah pengujian ulang terhadap fungsi atau item yang sebelumnya gagal atau belum dapat diterima, setelah tindakan perbaikan dilakukan.

Contoh:
- Sebelumnya point status tidak sesuai.
- Tim terkait melakukan koreksi yang disetujui.
- Point tersebut diuji ulang menggunakan prosedur yang berlaku.
- Hasil aktual dibandingkan dengan expected result dan acceptance criteria.

Retest harus merujuk pada prosedur yang disetujui. Jangan membuat kriteria baru hanya agar hasil terlihat PASS.

### 11.2 Apa itu regression testing?

**Regression testing** adalah pengujian tambahan untuk memastikan perbaikan tidak menimbulkan masalah pada fungsi lain yang sebelumnya telah bekerja.

Contoh:
- Perbaikan mapping point pada satu unit.
- Tim terkait memeriksa point lain yang mungkin terdampak oleh perubahan tersebut.
- Pengujian dilakukan sesuai batas dan metode yang ditetapkan pihak berwenang.

### 11.3 Retest vs regression testing

| Aspek | Retest | Regression testing |
|---|---|---|
| Tujuan | Membuktikan temuan awal telah diperbaiki | Memastikan fungsi lain tidak terdampak |
| Fokus | Item/fungsi yang sebelumnya gagal | Area atau fungsi terkait yang berpotensi terdampak |
| Dasar | Deficiency dan test procedure | Dampak perubahan/perbaikan dan test scope yang disetujui |
| Hasil | Bukti status temuan | Bukti bahwa fungsi terkait tetap memenuhi persyaratan |

### 11.4 Hal yang harus dipastikan sebelum retest

- [ ] Tindakan perbaikan telah dinyatakan siap oleh pihak pelaksana.
- [ ] Area dan sistem aman untuk pengujian.
- [ ] Permit, risk assessment, LOTO, dan kontrol keselamatan telah ditinjau sesuai kebutuhan.
- [ ] Test procedure dan revisi yang berlaku tersedia.
- [ ] Acceptance criteria jelas dan disetujui.
- [ ] Personel, witness, dan approval yang diwajibkan tersedia.
- [ ] Instrumen yang diperlukan sesuai persyaratan kalibrasi.
- [ ] Kondisi awal dan batas pengujian dipahami.
- [ ] Dampak ke sistem lain dan kebutuhan regression testing telah ditinjau.

### 11.5 Hasil retest

Hasil dapat dicatat menggunakan status proyek, misalnya:

- **PASS:** hasil memenuhi kriteria yang berlaku.
- **FAIL:** hasil tidak memenuhi kriteria.
- **HOLD:** pengujian belum dapat diselesaikan atau menunggu kondisi/persetujuan.
- **N/A:** tidak berlaku, dengan alasan yang dapat ditelusuri.

Definisi status harus mengikuti prosedur proyek. HOLD bukan PASS dan tidak boleh dianggap sebagai penutupan.

---

## 12. Deficiency Register

Deficiency Register adalah daftar terpusat untuk memantau seluruh temuan.

### 12.1 Contoh kolom register

| Kolom | Keterangan |
|---|---|
| ID | Nomor unik temuan |
| Date Raised | Tanggal temuan dibuat |
| Location | Lokasi spesifik |
| System / Discipline | Sistem dan disiplin |
| Equipment Tag | Tag peralatan |
| Description | Deskripsi objektif |
| Requirement Reference | Drawing, spec, SOO, ITP, atau test procedure |
| Priority | Prioritas sesuai skema proyek |
| Responsible Party | Pihak yang ditetapkan menangani |
| Action / Response | Tindakan atau respons |
| Target Date | Target sesuai kesepakatan/prosedur |
| Status | Status sesuai workflow |
| Evidence | Foto, test sheet, log, atau dokumen |
| Retest Result | Hasil pengujian ulang |
| Verified By | Pihak yang melakukan verifikasi |
| Closed By / Date | Persetujuan dan tanggal penutupan |

### 12.2 Contoh register ilustratif

| ID | Lokasi / Tag | Temuan | Prioritas contoh | Status contoh |
|---|---|---|---|---|
| DEF-001 | ER-02 / DB-ER02-01 | Label feeder berbeda dari approved drawing | Medium | Open |
| DEF-002 | Plant Room / CHWP-01 | Bukti feedback status belum sesuai test procedure | Major | Under Investigation |
| DEF-003 | Data Hall / LDS-Z03 | Alarm leak detection belum terbukti pada test point | Major | Retest Required |
| DEF-004 | Electrical Room / UPS-01 | Dokumen pendukung pengujian belum lengkap | Low | Awaiting Document |

Kategori prioritas dan status pada tabel hanya contoh. Gunakan skema resmi proyek.

### 12.3 Status yang mungkin digunakan

Nama status berbeda antarproyek. Contoh alur:

```text
OPEN
  |
  v
ASSIGNED
  |
  v
UNDER INVESTIGATION
  |
  v
ACTION IN PROGRESS
  |
  v
READY FOR VERIFICATION
  |
  v
RETEST REQUIRED (jika perlu)
  |
  v
PENDING REVIEW / APPROVAL
  |
  v
CLOSED
```

Temuan dapat kembali ke status sebelumnya apabila perbaikan atau retest belum berhasil.

---

## 13. Peran Commissioning Technician

Commissioning Technician adalah bagian dari tim yang membantu memastikan temuan dikelola dengan bukti dan tindak lanjut yang benar. Kewenangan pastinya ditentukan oleh struktur proyek dan penugasan.

### 13.1 Tanggung jawab yang umum

1. Mengamati kondisi aktual saat inspeksi atau test.
2. Mengenali indikasi ketidaksesuaian.
3. Menghentikan aktivitas yang terdampak dan melakukan eskalasi bila ada bahaya atau kondisi tidak aman, sesuai prosedur.
4. Mencatat fakta, lokasi, tag, waktu, dan referensi.
5. Mengambil bukti dengan cara yang diizinkan.
6. Menyampaikan temuan melalui jalur pelaporan proyek.
7. Membantu memantau status temuan.
8. Mengamati atau mendukung verifikasi dan retest sesuai penugasan.
9. Memastikan hasil pengamatan dan dokumen disimpan.
10. Mengeskalasi temuan yang belum jelas, berulang, atau berdampak pada pengujian berikutnya.

### 13.2 Hal yang tidak boleh diasumsikan sebagai kewenangan otomatis

Commissioning Technician tidak otomatis berwenang untuk:

- Mengubah desain atau konfigurasi sistem.
- Mengubah protection setting atau control logic.
- Melakukan switching atau energization.
- Membuka peralatan bertegangan.
- Melakukan bypass interlock atau proteksi.
- Menjalankan simulasi kegagalan berisiko tinggi.
- Menetapkan acceptance criteria.
- Menyetujui deviation atau concession.
- Menutup deficiency secara formal.

Tindakan tersebut harus mengikuti kewenangan, kompetensi, prosedur, dan persetujuan proyek.

### 13.3 Komunikasi yang baik

Gunakan pola komunikasi:

- **What:** Apa yang ditemukan?
- **Where:** Di mana lokasinya?
- **When:** Kapan ditemukan?
- **Reference:** Persyaratan atau dokumen apa yang digunakan?
- **Evidence:** Bukti apa yang tersedia?
- **Impact:** Apa dampak yang diketahui?
- **Action needed:** Tindak lanjut atau klarifikasi apa yang diperlukan?

Contoh komunikasi:

> Saat pemeriksaan di Mechanical Room, ditemukan bahwa tag pada valve tidak sama dengan valve schedule revisi yang digunakan untuk inspeksi. Foto kondisi aktual dan referensi dokumen sudah dicatat. Mohon tim terkait melakukan verifikasi dan menentukan tindakan sesuai prosedur proyek. Item ini akan dipantau sampai bukti koreksi dan verifikasi tersedia.

---

## 14. Keselamatan Saat Troubleshooting dan Retesting

Troubleshooting dapat melibatkan sistem listrik, rotating equipment, tekanan, temperatur, fluida, bahan kimia water treatment, sistem kontrol, serta area dengan akses terbatas. Karena itu, keselamatan harus menjadi prasyarat, bukan tambahan.

### 14.1 Prinsip dasar

- Ikuti site safety rules dan instruksi personel yang berwenang.
- Pastikan kompetensi dan otorisasi sesuai aktivitas.
- Gunakan permit to work bila dipersyaratkan.
- Pahami risk assessment/JSA sebelum pekerjaan.
- Terapkan LOTO sesuai prosedur dan kewenangan.
- Jangan menganggap peralatan aman hanya karena indikator menunjukkan OFF.
- Jangan mengubah setpoint, logic, interlock, atau proteksi tanpa change control.
- Jangan melakukan live troubleshooting atau membuka enclosure tanpa otorisasi.
- Jangan melakukan simulasi kehilangan daya, kehilangan cooling, atau kegagalan sistem tanpa approved test procedure dan kontrol risiko.
- Hentikan dan eskalasi jika kondisi aktual berbeda dari prosedur atau menjadi tidak aman.

### 14.2 Stop-work dan escalation

Jika ditemukan kondisi yang berpotensi membahayakan:

1. Jangan melanjutkan aktivitas yang terdampak.
2. Jaga jarak dan jangan menyentuh peralatan jika ada potensi bahaya.
3. Beri tahu supervisor/personel berwenang melalui jalur komunikasi proyek.
4. Ikuti emergency response atau stop-work procedure.
5. Catat kejadian setelah area dinyatakan aman dan sesuai arahan.

Modul ini bukan panduan switching, energization, live electrical work, atau prosedur perbaikan teknis.

---

## 15. Kualitas Penutupan Temuan

Temuan yang ditutup harus memiliki bukti yang cukup. Penutupan yang hanya didasarkan pada pernyataan lisan atau foto tanpa konteks dapat menyulitkan audit dan handover.

### 15.1 Closure checklist

- [ ] Deskripsi awal temuan jelas.
- [ ] Referensi persyaratan dan revisi telah diperiksa.
- [ ] Tindakan perbaikan dijelaskan.
- [ ] Bukti kondisi setelah perbaikan tersedia.
- [ ] Retest dilakukan jika diwajibkan.
- [ ] Hasil retest memenuhi acceptance criteria yang berlaku.
- [ ] Regression testing dipertimbangkan jika perubahan berpotensi memengaruhi fungsi lain.
- [ ] Dokumen terkait diperbarui bila diperlukan.
- [ ] Persetujuan/witness record tersedia jika dipersyaratkan.
- [ ] Penutupan disetujui oleh pihak yang berwenang.

### 15.2 Jangan hanya mengejar closure rate

Jumlah temuan yang ditutup memang dapat menjadi salah satu indikator, tetapi closure rate saja tidak menggambarkan kualitas penyelesaian.

Indikator tambahan yang dapat dipantau proyek:
- Jumlah temuan terbuka berdasarkan prioritas.
- Umur temuan (aging).
- Temuan berulang.
- Temuan yang gagal saat retest.
- Temuan yang menghambat milestone.
- Temuan yang belum memiliki owner.
- Temuan yang belum memiliki bukti atau referensi.
- Temuan yang dibuka kembali setelah penutupan.

Definisi KPI, target, dan metode perhitungan harus mengikuti kebutuhan proyek.

---

## 16. Studi Kasus Terpadu

### Case Study 1 — UPS dan EPMS

**Situasi:** Saat pengujian fungsi, status UPS pada EPMS tidak sesuai dengan status yang diamati pada sumber lokal.

**Pertanyaan:**
1. Apa fakta yang harus dicatat?
2. Dokumen apa yang perlu dibandingkan?
3. Apakah Commissioning Technician boleh langsung mengubah mapping point?
4. Apa bukti yang dibutuhkan untuk penutupan?

**Pembahasan:**
1. Catat lokasi, tag UPS, timestamp, kondisi test, status pada sumber yang diizinkan, point name, dan bukti event/trend.
2. Bandingkan dengan approved point list, SOO, control drawing, dan test procedure yang berlaku.
3. Tidak. Perubahan mapping harus dilakukan pihak berwenang melalui prosedur change control.
4. Catatan tindakan perbaikan, hasil point verification/retest, bukti event/trend, dan approval sesuai workflow proyek.

### Case Study 2 — Chilled Water Pump

**Situasi:** Pada FPT, feedback status pompa tidak sesuai expected result.

**Pembahasan:**
- Jangan langsung menyimpulkan motor atau pompa rusak.
- Catat tag, mode operasi, waktu, kondisi aktual, expected result, dan bukti.
- Tinjau point list, SOO, wiring/control drawing, serta test record.
- Koordinasikan investigasi dengan pihak yang bertanggung jawab.
- Setelah koreksi, lakukan retest sesuai prosedur dan tinjau kebutuhan regression testing.

### Case Study 3 — Leak Detection

**Situasi:** Alarm leak detection tidak muncul pada titik pengujian yang ditetapkan.

**Pembahasan:**
- Catat sensor, lokasi, metode test yang disetujui, kondisi awal, hasil aktual, dan log alarm.
- Jangan melakukan simulasi dengan cairan atau metode lain di luar prosedur.
- Koordinasikan pemeriksaan sensor, wiring, controller, komunikasi, dan integrasi BMS oleh personel yang berwenang.
- Tutup temuan hanya setelah hasil verifikasi memenuhi kriteria proyek dan approval tersedia.

### Case Study 4 — Temuan Berulang

**Situasi:** Beberapa panel memiliki masalah label yang sama.

**Pembahasan:**
- Buat temuan sesuai prosedur untuk setiap lokasi/item atau gunakan mekanisme grouping jika proyek mengizinkan.
- Catat pola temuan dan identifikasi kemungkinan common cause.
- Periksa proses labeling, drawing revision, material, dan inspection workflow.
- Minta pihak terkait menentukan corrective/preventive action.
- Verifikasi cakupan tindakan pada seluruh item terdampak.

---

## 17. Formulir Contoh Deficiency Report

Template pembelajaran berikut dapat disalin dan disesuaikan dengan formulir resmi proyek.

```text
DEFICIENCY / OBSERVATION REPORT

A. IDENTIFICATION
Deficiency ID       :
Date / Time         :
Project             :
Building / Area     :
Room / Location     :
System / Discipline :
Equipment Tag       :

B. FINDING
Title               :
Actual Condition    :
Requirement / Reference:
Drawing / Spec / SOO / ITP / Test Procedure:
Document Revision   :

C. EVIDENCE
Photo Reference     :
Test Record         :
Alarm / Trend Log   :
Other Evidence      :

D. ASSESSMENT
Priority (per project):
Known Impact        :
Immediate Safety Concern:
Required Escalation :

E. ACTION TRACKING
Responsible Party   :
Proposed / Approved Action:
Target Date         :
Current Status      :

F. VERIFICATION
Verification Method :
Retest Procedure    :
Retest Date         :
Actual Result       :
PASS / FAIL / HOLD / N/A:
Evidence Reference  :

G. REVIEW & CLOSURE
Reviewed By         :
Approval By         :
Closure Date        :
Related Documents Updated:
Remarks             :
```

Jangan menggunakan template ini untuk menggantikan form resmi proyek.

---

## 18. Checklist Harian Commissioning Technician

### Sebelum inspeksi atau test
- [ ] Memahami scope dan tujuan aktivitas.
- [ ] Memiliki drawing dan prosedur dengan revisi yang benar.
- [ ] Memahami acceptance criteria.
- [ ] Memastikan area dan sistem aman untuk aktivitas.
- [ ] Memastikan izin, otorisasi, dan personel terkait tersedia.
- [ ] Memastikan alat ukur dan bukti yang diperlukan siap.

### Saat inspeksi atau test
- [ ] Mencatat kondisi aktual, bukan asumsi.
- [ ] Mencatat lokasi dan tag peralatan.
- [ ] Mencatat waktu dan kondisi pengujian.
- [ ] Mengumpulkan bukti sesuai aturan site.
- [ ] Menghentikan dan mengeskalasi jika ada kondisi tidak aman.
- [ ] Mencatat hasil yang tidak sesuai prosedur.

### Setelah inspeksi atau test
- [ ] Memasukkan temuan ke sistem resmi.
- [ ] Memastikan referensi dan bukti dapat ditelusuri.
- [ ] Mengomunikasikan temuan kepada pihak terkait.
- [ ] Memantau status dan tindak lanjut.
- [ ] Mendukung retest sesuai penugasan.
- [ ] Memastikan bukti verifikasi dan approval tersedia sebelum penutupan.

---

## 19. Kesalahan Umum yang Harus Dihindari

1. Menulis temuan terlalu umum, misalnya “system not good”.
2. Menyimpulkan root cause hanya berdasarkan dugaan.
3. Tidak mencantumkan tag atau lokasi.
4. Menggunakan drawing yang sudah superseded.
5. Tidak menyimpan bukti aktual.
6. Mengubah setting atau konfigurasi tanpa otorisasi.
7. Menganggap pekerjaan fisik selesai berarti deficiency sudah closed.
8. Melakukan retest tanpa prosedur atau acceptance criteria yang disetujui.
9. Tidak mempertimbangkan regression testing setelah perubahan.
10. Mengabaikan temuan berulang.
11. Menutup temuan tanpa approval yang dipersyaratkan.
12. Melanjutkan pekerjaan meskipun ditemukan kondisi tidak aman.

---

## 20. Ringkasan Modul

- Deficiency adalah kondisi atau hasil yang belum memenuhi persyaratan yang berlaku.
- Deficiency, NCR, punch item, observation, hold point, dan RFI/TQ memiliki makna serta proses yang berbeda; definisi proyek harus diikuti.
- Setiap temuan perlu dicatat dengan lokasi, tag, kondisi aktual, referensi, dan bukti.
- Siklus umum adalah identify, record, classify, assign, investigate, correct, verify/retest, lalu review dan close.
- Troubleshooting harus sistematis, aman, dan berbasis bukti.
- Symptom tidak sama dengan root cause.
- Corrective action menangani penyebab ketidaksesuaian; preventive action mengurangi kemungkinan masalah serupa.
- Retest memeriksa kembali fungsi yang gagal; regression testing memeriksa dampak pada fungsi terkait.
- Commissioning Technician membantu observasi, dokumentasi, komunikasi, dan verifikasi sesuai kewenangan.
- Penutupan formal dilakukan oleh pihak yang ditunjuk proyek setelah bukti dan persetujuan yang diperlukan tersedia.

---

## 21. Latihan Soal

### A. Pilihan Ganda

**1. Apa tujuan utama deficiency management?**

A. Mengurangi jumlah dokumen proyek  
B. Memastikan setiap temuan dicatat, ditindaklanjuti, diverifikasi, dan ditutup secara terkendali  
C. Menghindari semua pengujian ulang  
D. Mengalihkan seluruh tanggung jawab ke Commissioning Technician  

**2. Apa perbedaan umum deficiency dan NCR?**

A. Keduanya selalu identik  
B. Deficiency adalah istilah umum untuk temuan; NCR adalah catatan formal dalam proses quality  
C. NCR hanya untuk sistem Mechanical  
D. Deficiency hanya ditemukan saat FAT  

**3. Informasi mana yang paling penting dalam laporan temuan?**

A. Opini pribadi  
B. Nama orang yang dianggap bersalah  
C. Lokasi, tag, kondisi aktual, referensi, dan bukti  
D. Perkiraan penyebab tanpa pemeriksaan  

**4. Apa arti symptom?**

A. Penyebab mendasar yang sudah terbukti  
B. Gejala atau kondisi yang terlihat  
C. Persetujuan penutupan  
D. Tindakan pencegahan  

**5. Apa tujuan retest?**

A. Menguji ulang fungsi atau item yang sebelumnya gagal setelah perbaikan  
B. Mengganti semua acceptance criteria  
C. Menghindari dokumentasi  
D. Menutup temuan tanpa bukti  

**6. Apa tujuan regression testing?**

A. Memastikan perbaikan tidak merusak fungsi terkait yang sebelumnya bekerja  
B. Menguji semua sistem tanpa batas  
C. Menghapus temuan lama  
D. Mengganti proses approval  

**7. Jika ditemukan potensi bahaya listrik, tindakan yang tepat adalah:**

A. Membuka panel untuk memastikan penyebab  
B. Mengubah setting proteksi  
C. Menghentikan aktivitas terdampak dan melakukan eskalasi sesuai prosedur  
D. Melanjutkan test agar jadwal tidak terlambat  

**8. Siapa yang berwenang menutup deficiency secara formal?**

A. Siapa saja yang melihat perbaikan  
B. Selalu Commissioning Technician  
C. Pihak yang ditunjuk dan diberi kewenangan oleh prosedur proyek  
D. Operator alat ukur saja  

### B. Pertanyaan Esai

1. Jelaskan siklus deficiency management dari identifikasi sampai penutupan.
2. Mengapa laporan temuan harus menggunakan bahasa objektif?
3. Jelaskan perbedaan symptom, root cause, correction, corrective action, dan preventive action.
4. Apa perbedaan retest dan regression testing?
5. Apa yang harus dilakukan Commissioning Technician jika hasil retest masih FAIL?
6. Mengapa deficiency tidak boleh ditutup hanya berdasarkan pernyataan lisan?
7. Berikan contoh deficiency pada Electrical, Mechanical, Plumbing, dan BMS/EPMS.
8. Mengapa keselamatan dan otorisasi harus diperiksa sebelum troubleshooting?

### C. Kunci Jawaban Pilihan Ganda

| Nomor | Jawaban | Penjelasan |
|---|---|---|
| 1 | B | Temuan harus dikelola dari identifikasi hingga penutupan yang dapat ditelusuri |
| 2 | B | NCR merupakan catatan formal dalam proses Quality, sesuai definisi proyek |
| 3 | C | Informasi faktual memungkinkan temuan diverifikasi |
| 4 | B | Symptom adalah gejala yang diamati |
| 5 | A | Retest membuktikan apakah item yang gagal telah diperbaiki |
| 6 | A | Regression testing memeriksa dampak perubahan pada fungsi terkait |
| 7 | C | Keselamatan didahulukan; ikuti stop-work dan escalation procedure |
| 8 | C | Penutupan harus mengikuti kewenangan dan workflow proyek |

---

## 22. Glosarium

| Istilah | Penjelasan |
|---|---|
| Deficiency | Temuan kondisi atau hasil yang belum memenuhi persyaratan |
| Punch List | Daftar item yang masih harus diselesaikan |
| NCR | Non-Conformance Report; catatan formal ketidaksesuaian dalam proses Quality |
| Observation | Catatan pengamatan atau potensi masalah |
| Hold Point | Titik yang memerlukan pemeriksaan atau release sebelum pekerjaan dilanjutkan |
| RFI | Request for Information |
| TQ | Technical Query |
| Troubleshooting | Proses sistematis untuk memahami dan menemukan penyebab masalah |
| Symptom | Gejala yang terlihat |
| Root Cause | Penyebab mendasar yang didukung bukti |
| Correction | Tindakan memperbaiki kondisi yang ditemukan |
| Corrective Action | Tindakan menghilangkan penyebab ketidaksesuaian agar tidak berulang |
| Preventive Action | Tindakan mencegah potensi masalah |
| Retest | Pengujian ulang setelah perbaikan |
| Regression Testing | Pengujian untuk memastikan fungsi lain tidak terdampak |
| Deficiency Register | Daftar terpusat untuk melacak temuan |
| Closure | Penutupan resmi setelah persyaratan dan approval terpenuhi |
| Aging | Lama waktu suatu temuan masih terbuka |
| LOTO | Lockout/Tagout; pengendalian energi berbahaya sesuai prosedur |

---

## 23. Referensi dan Dokumen yang Perlu Dipelajari

Gunakan dokumen proyek dan sumber resmi yang berlaku. Referensi pembelajaran yang relevan meliputi:

1. Project Commissioning Plan.
2. Project Quality Plan dan prosedur NCR/deficiency/punch list.
3. Approved Inspection and Test Plan (ITP).
4. Approved test procedures: FAT, pre-commissioning, FPT, dan IST.
5. Owner's Project Requirements (OPR).
6. Basis of Design (BoD).
7. Approved drawings, specifications, dan vendor submittals.
8. Sequence of Operation (SOO), point list, alarm matrix, serta cause & effect matrix.
9. OEM operation and maintenance manuals.
10. Site safety procedures, Permit to Work, risk assessment/JSA, dan LOTO procedure.
11. Panduan Commissioning Process dari ASHRAE, serta standar dan pedoman commissioning yang ditetapkan kontrak/proyek.

> **Prinsip akhir:** Temuan yang baik bukan sekadar daftar masalah. Temuan yang baik memiliki fakta, referensi, owner, tindakan, bukti verifikasi, dan keputusan penutupan yang dapat ditelusuri.
