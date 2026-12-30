[01_CX5_ELECTRICAL_INTEGRATED_SYSTEMS_TESTING.md](https://github.com/user-attachments/files/37013223/01_CX5_ELECTRICAL_INTEGRATED_SYSTEMS_TESTING.md)
# Cx5 Electrical — Integrated Systems Testing (IST)

## 1. Pendahuluan
Pada Cx5, sistem elektrikal dinilai sebagai bagian dari rangkaian fasilitas. Pertanyaannya bukan hanya apakah UPS, generator, ATS/STS, switchgear, dan PDU dapat berfungsi masing-masing, tetapi apakah koordinasi antarsistem menghasilkan respons yang dirancang ketika terjadi kondisi operasi tertentu.

## 2. Batas Sistem dan Arsitektur Umum
Contoh rantai daya data center:

```mermaid
flowchart LR
  U[Utility] --> MV[MV Switchgear]
  MV --> TX[Transformer]
  TX --> LV[LV Switchgear]
  LV --> UPS[UPS]
  G[Generator] --> ATS[ATS / Paralleling]
  LV --> ATS
  ATS --> UPS
  UPS --> PDU[PDU / RPP / Busway]
  PDU --> IT[IT Loads]
  LV --> EPMS[EPMS]
  UPS --> EPMS
  G --> EPMS
  ATS --> EPMS
  EPMS <--> BMS[BMS / Monitoring]
```

Diagram hanya ilustrasi. Topologi aktual, jalur A/B, STS, konfigurasi paralel, dan batas sistem harus mengikuti *approved single-line diagram* proyek.

## 3. Tujuan Pengujian Terintegrasi
- Memastikan respons daya antar-sistem mengikuti SOO dan desain.
- Memverifikasi status, alarm, command, dan feedback konsisten.
- Memahami respons beban kritis selama kondisi transisi yang direncanakan.
- Memeriksa koordinasi redundansi, mode degradasi, dan pemulihan.
- Memastikan EPMS/BMS memberikan informasi yang cukup bagi operator.

## 4. Sistem dan Interface yang Perlu Dipahami
| Sistem | Interface yang relevan |
|---|---|
| Utility dan MV/LV switchgear | status sumber, indikasi gangguan, metering |
| Generator | available/running/alarm, kapasitas dan status sesuai desain |
| ATS / STS | source available, posisi/status, transfer indication |
| UPS dan baterai | input/output, mode operasi, alarm, kapasitas/status baterai |
| PDU/RPP/busway | breaker status, metering, alarm, distribusi ke beban |
| EPMS/BMS | alarm, event, trend, komunikasi, tampilan operator |
| Mechanical plant | status daya dan koordinasi respons pendinginan |

## 5. Dokumen dan Prasyarat
- Approved SLD dan electrical design drawings.
- SOO, cause-and-effect, protection philosophy, dan approved test script.
- Cx2/Cx3/Cx4 record yang relevan dan diterima.
- Daftar beban kritis dan filosofi redundansi.
- Daftar alarm, point list, komunikasi, serta time synchronization basis.
- Risk assessment, permit, switching/operating authorization, abort criteria, dan recovery plan.

## 6. Konsep Skenario Lintas-Sistem
Contoh tema skenario yang dapat dirancang oleh tim proyek:
1. Perubahan atau kehilangan sumber utilitas yang telah disetujui untuk diuji.
2. Respons generator dan sistem transfer sesuai filosofi proyek.
3. Kontinuitas beban melalui UPS selama kondisi transisi yang dirancang.
4. Perubahan status jalur distribusi dan tampilan EPMS.
5. Kondisi satu komponen/jalur tidak tersedia dan respons redundansi.
6. Pemulihan sumber normal dan transisi kembali sesuai SOO.

Daftar di atas bukan urutan switching atau instruksi melakukan gangguan. Batas, urutan, metode, dan kondisi uji harus ditetapkan dalam prosedur resmi proyek.

## 7. Hal yang Diamati oleh Commissioning Technician
- Apakah status sumber, breaker, generator, ATS/STS, UPS, dan distribusi terbaca konsisten?
- Apakah alarm muncul pada sistem yang benar dan diteruskan ke platform monitoring yang ditetapkan?
- Apakah timestamp dan kronologi event dapat dibandingkan?
- Apakah kondisi beban kritis dan parameter daya tercatat?
- Apakah indikasi command, status, dan feedback sesuai SOO?
- Apakah respons pendinginan dan sistem pendukung yang terkait ikut diamati?
- Apakah sistem kembali ke kondisi normal yang ditetapkan setelah skenario selesai?

Teknisi mencatat fakta dan bukti. Jangan menyimpulkan keberhasilan hanya dari satu lampu indikator atau tampilan HMI.

## 8. Data dan Bukti
| Data/bukti | Mengapa penting |
|---|---|
| Event log EPMS | Membantu membangun kronologi |
| Status sumber dan transfer | Menunjukkan keadaan jalur daya |
| UPS input/output dan alarm | Membantu menilai respons UPS |
| Generator status/alarm | Menunjukkan status unit sesuai interface |
| PDU/RPP metering | Memberi konteks distribusi dan beban |
| Trend dan timestamp | Membantu korelasi antar-sistem |
| Catatan operator/witness | Melengkapi bukti teknis |

## 9. Kriteria Penerimaan
Kriteria harus diambil dari SOO, OPR, spesifikasi, desain yang disetujui, filosofi proteksi, manual OEM, dan prosedur uji proyek. Jangan menetapkan sendiri waktu transfer, batas tegangan/frekuensi, durasi ride-through, kapasitas beban, atau batas alarm.

## 10. Deficiency yang Sering Ditemukan
- Status ATS/STS di EPMS tidak sama dengan kondisi aktual.
- Alarm generator tidak diteruskan atau memiliki deskripsi keliru.
- Timestamp antarperangkat tidak sinkron sehingga kronologi sulit dianalisis.
- Status UPS atau baterai tidak tersedia pada tampilan operator.
- Point mapping atau skala metering salah.
- SOO dan konfigurasi aktual tidak konsisten.
- Jalur redundan tidak terwakili dengan jelas pada diagram/tampilan.

## 11. Contoh Catatan Hasil (Ilustratif)
| Field | Contoh isi |
|---|---|
| Scenario ID | IST-E-EX-01 |
| Test boundary | Sumber daya hingga distribusi beban kritis sesuai prosedur |
| Expected response | Mengikuti SOO proyek yang disetujui |
| Actual response | Diisi dari observasi dan data aktual |
| Evidence | EPMS event export, UPS log, witness sheet |
| Result | Pass / Fail / Inconclusive / Not Tested |
| Deficiency ID | Diisi bila ditemukan ketidaksesuaian |

## 12. Keselamatan
Pengujian sumber daya dapat berdampak langsung pada beban IT dan keselamatan personel. Commissioning Technician tidak boleh melakukan switching, transfer, trip, bypass, perubahan setting, atau simulasi kehilangan daya tanpa otorisasi dan prosedur formal. Pastikan kontrol risiko, komunikasi, batas uji, abort criteria, serta recovery plan dipahami sebelum aktivitas.

## 13. Studi Kasus
**Situasi:** Dalam skenario IST yang disetujui, EPMS mencatat perubahan status sumber, tetapi status yang ditampilkan untuk salah satu perangkat distribusi tidak sesuai dengan feedback perangkat.

**Tindakan pembelajaran:**
1. Catat waktu dan identitas point terkait.
2. Simpan event log dan bukti tampilan.
3. Bandingkan command, status, feedback, dan point mapping terhadap dokumen yang disetujui.
4. Laporkan sebagai deficiency; jangan mengubah konfigurasi tanpa persetujuan.
5. Setelah perbaikan, lakukan retest sesuai prosedur.

## 14. Knowledge Assessment
1. Apa perbedaan fokus Cx4 dan Cx5?
2. Mengapa event timestamp penting dalam IST?
3. Apakah teknisi boleh melakukan transfer sumber daya hanya berdasarkan modul ini?
4. Sebutkan tiga bukti yang dapat digunakan untuk mengevaluasi respons sistem elektrikal.
5. Mengapa command dan feedback harus dibedakan?

**Jawaban singkat:** (1) Cx4 menguji fungsi/performa sistem dalam batasnya; Cx5 menguji koordinasi lintas-sistem. (2) Untuk menyusun kronologi dan korelasi. (3) Tidak. (4) Event log, UPS log, metering/status EPMS, witness record. (5) Command adalah perintah; feedback adalah indikasi keadaan aktual yang dilaporkan perangkat.

## 15. Glosarium
- **ATS:** Automatic Transfer Switch.
- **STS:** Static Transfer Switch.
- **EPMS:** Electrical Power Monitoring System.
- **Ride-through:** kemampuan beban/sistem bertahan selama gangguan atau transisi sesuai desain.
- **Redundancy:** penyediaan kapasitas/jalur alternatif sesuai filosofi desain.
- **SOO:** Sequence of Operation.
