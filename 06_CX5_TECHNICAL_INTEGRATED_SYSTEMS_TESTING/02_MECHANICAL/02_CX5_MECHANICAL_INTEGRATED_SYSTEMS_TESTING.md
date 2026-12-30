# Cx5 Mechanical — Integrated Systems Testing (IST)

## 1. Pendahuluan
Sistem mekanikal data center menjaga kondisi lingkungan yang dibutuhkan peralatan IT. Dalam Cx5, fokusnya adalah bagaimana sistem pendinginan berkoordinasi dengan daya listrik, BMS, alarm, sensor, dan respons operator ketika terjadi skenario fasilitas yang telah disetujui.

## 2. Arsitektur dan Interface
```mermaid
flowchart LR
  P[Electrical Power] --> CH[Chiller / Cooling Plant]
  P --> PUMP[Pumps]
  P --> CRAH[CRAH / CRAC]
  CH --> CW[Chilled Water Network]
  PUMP --> CW
  CW --> CRAH
  CRAH --> ROOM[Data Hall]
  S[Temperature / Pressure / Flow Sensors] --> BMS[BMS]
  CH --> BMS
  PUMP --> BMS
  CRAH --> BMS
  BMS <--> EPMS[EPMS / Power Status]
```

Konfigurasi aktual dapat menggunakan arsitektur berbeda, termasuk direct expansion, chilled water, atau kombinasi. Ikuti desain proyek.

## 3. Tujuan IST Mekanikal
- Memastikan pendinginan merespons kondisi daya dan kontrol sesuai SOO.
- Memeriksa koordinasi chiller, pompa, CRAH/CRAC, valve, dan kontrol.
- Mengamati respons redundansi atau kapasitas alternatif sesuai desain.
- Memastikan alarm, status, dan trend tersedia untuk operator.
- Menilai respons sistem terhadap kondisi degradasi dan pemulihan yang direncanakan.

## 4. Interface Penting
| Interface | Hal yang perlu diverifikasi |
|---|---|
| Electrical–Mechanical | Ketersediaan daya dan status peralatan pendingin |
| BMS–Chiller | Enable/status/alarm/setpoint sesuai point list dan SOO |
| BMS–Pump | Status operasi, alarm, dan feedback |
| BMS–CRAH/CRAC | Fan status, mode, alarm, temperatur, kelembapan bila relevan |
| Hydronic system | Status valve, flow/pressure/temperature indication |
| Data hall | Tren kondisi lingkungan sesuai titik ukur proyek |
| EPMS–BMS | Pertukaran status/alarm yang disepakati |

## 5. Dokumen dan Prasyarat
- Mechanical flow diagram, P&ID, equipment schedule, dan approved layout.
- SOO, control narrative, cause-and-effect, dan BMS point list.
- Cx2 installation record dan Cx3 readiness/startup record.
- Cx4 FPT record untuk peralatan dan subsistem terkait.
- Balancing/commissioning records yang diwajibkan proyek.
- Risk assessment, permit, komunikasi, abort criteria, dan recovery plan.

## 6. Tema Skenario Terintegrasi
- Respons pendinginan ketika sumber daya listrik mengalami kondisi transisi yang direncanakan.
- Koordinasi status chiller, pompa, dan CRAH/CRAC ketika satu komponen tidak tersedia.
- Respons terhadap alarm temperatur atau kondisi lingkungan di luar rentang yang ditetapkan.
- Perpindahan ke konfigurasi redundan atau mode degradasi sesuai desain.
- Pemulihan sistem dan stabilisasi kondisi setelah skenario.

Tema ini tidak memberikan instruksi memutus daya, mematikan peralatan, mengubah setpoint, atau memaksa kondisi alarm.

## 7. Fokus Observasi Teknisi
- Apakah status ketersediaan daya peralatan pendingin diterima oleh BMS?
- Apakah sequence yang disetujui tercermin dalam command dan feedback?
- Apakah status pompa, chiller, valve, fan, dan alarm dapat dikorelasikan?
- Apakah temperatur, tekanan, flow, dan parameter lain yang ditentukan direkam?
- Apakah alarm diteruskan ke operator sesuai filosofi alarm?
- Apakah respons sistem menjaga kondisi lingkungan dalam kriteria proyek?
- Apakah pemulihan berlangsung sesuai urutan dan kondisi yang disetujui?

## 8. Data dan Bukti
| Bukti | Kegunaan |
|---|---|
| BMS trend | Menunjukkan perubahan kondisi dari waktu ke waktu |
| Chiller/pump/CRAH event log | Menunjukkan status dan alarm peralatan |
| Sensor readings | Memberi bukti parameter aktual |
| EPMS event log | Korelasi ketersediaan daya |
| Valve/fan feedback | Membuktikan indikasi posisi/status |
| Operator log | Menjelaskan respons operasional |
| Witness record | Konfirmasi pelaksanaan dan observasi |

## 9. Acceptance Criteria
Gunakan OPR, BoD, spesifikasi, SOO, design sequence, control narrative, batas lingkungan, manual OEM, dan prosedur uji yang disetujui. Jangan mengarang setpoint, waktu pemulihan, temperatur, kelembapan, flow, pressure, atau toleransi.

## 10. Deficiency Umum
- Peralatan pendingin tidak kembali ke mode yang diharapkan setelah kondisi daya pulih.
- Status peralatan di BMS tidak sesuai feedback lokal.
- Alarm kehilangan daya tidak terhubung dengan sequence yang dirancang.
- Valve atau fan feedback tidak tersedia atau salah mapping.
- Trend tidak cukup rapat/tersimpan untuk analisis skenario.
- Sensor memiliki identitas, lokasi, atau skala yang salah.
- Respons redundansi tidak sesuai SOO.

## 11. Contoh Catatan Hasil (Ilustratif)
| Field | Isi |
|---|---|
| Scenario ID | IST-M-EX-01 |
| Systems involved | Chiller, pump, CRAH, BMS, EPMS |
| Initial condition | Diisi dari approved script |
| Expected response | Referensi SOO / test procedure |
| Actual response | Nilai, status, alarm, dan waktu aktual |
| Evidence | Trend BMS, event log, sensor record |
| Result | Pass / Fail / Inconclusive / Not Tested |
| Follow-up | Deficiency ID dan retest reference |

## 12. Keselamatan
Perubahan kondisi pendinginan dapat memengaruhi temperatur ruang IT dan ketersediaan layanan. Jangan mematikan chiller/pompa/CRAH, mengubah setpoint, menutup valve, memaksa alarm, atau membuat kegagalan buatan tanpa prosedur dan persetujuan formal. Pastikan dampak terhadap beban IT, batas temperatur, personel, dan rencana pemulihan dinilai oleh pihak berwenang.

## 13. Studi Kasus
**Situasi:** Setelah kondisi transisi daya dalam skenario yang disetujui, satu unit CRAH menunjukkan status running pada BMS, tetapi feedback lokal tidak mengonfirmasi status yang sama.

**Langkah pembelajaran:** dokumentasikan kedua indikasi beserta timestamp; simpan trend dan event log; periksa point mapping dan definisi feedback terhadap dokumen; laporkan deficiency; jangan mengubah wiring atau konfigurasi tanpa otorisasi; lakukan retest setelah tindakan korektif disetujui.

## 14. Knowledge Assessment
1. Mengapa sistem pendinginan perlu diamati dalam skenario kelistrikan?
2. Apa beda command dan feedback pada BMS?
3. Sebutkan empat jenis bukti untuk IST mekanikal.
4. Mengapa trend penting?
5. Siapa yang menentukan acceptance criteria?

**Jawaban:** (1) Karena pendinginan bergantung pada daya dan kontrol serta menjaga kondisi IT. (2) Command adalah perintah, feedback adalah indikasi keadaan yang dilaporkan. (3) Trend, event log, sensor reading, feedback, operator/witness log. (4) Menunjukkan respons dan kestabilan dari waktu ke waktu. (5) Dokumen proyek yang disetujui dan persyaratan OEM/standar yang berlaku.

## 15. Glosarium
- **CRAH:** Computer Room Air Handler.
- **CRAC:** Computer Room Air Conditioner.
- **BMS:** Building Management System.
- **Hydronic:** sistem yang menggunakan fluida cair untuk perpindahan panas.
- **Degraded mode:** operasi dengan sebagian kapasitas/komponen tidak tersedia.
- **Stabilization:** kondisi sistem mencapai keadaan yang stabil sesuai kriteria proyek.
