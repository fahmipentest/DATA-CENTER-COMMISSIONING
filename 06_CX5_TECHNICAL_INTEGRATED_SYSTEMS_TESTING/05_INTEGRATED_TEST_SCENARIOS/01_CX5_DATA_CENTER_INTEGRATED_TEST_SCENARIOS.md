[01_CX5_DATA_CENTER_INTEGRATED_TEST_SCENARIOS.md](https://github.com/user-attachments/files/37013303/01_CX5_DATA_CENTER_INTEGRATED_TEST_SCENARIOS.md)
# Cx5 — Data Center Integrated Test Scenarios

## 1. Tujuan
Dokumen ini menjelaskan cara berpikir dalam menyusun skenario IST lintas-disiplin. Skenario di bawah merupakan **contoh konseptual pembelajaran**, bukan prosedur siap-eksekusi. Setiap skenario aktual harus disusun, direview, disetujui, dan dikendalikan melalui dokumen proyek.

## 2. Cx4 vs Cx5
| Cx4 — FPT | Cx5 — IST |
|---|---|
| Menguji fungsi/performa peralatan atau sistem dalam batas uji | Menguji koordinasi antar-sistem |
| Contoh: respons satu UPS sesuai prosedur FPT | Contoh: koordinasi UPS, generator, transfer, EPMS, dan pendinginan dalam skenario terpadu |
| Fokus pada hasil fungsi sistem yang diuji | Fokus pada end-to-end response, interface, redundansi, dan pemulihan |

Cx5 tidak menggantikan Cx4. Sistem harus memenuhi prasyarat pengujian individual yang berlaku sebelum masuk IST.

## 3. Kerangka Penyusunan Skenario
Setiap skenario sebaiknya mendefinisikan:
1. Scenario ID, tujuan, dan revisi.
2. OPR/BoD/SOO atau requirement yang dibuktikan.
3. Sistem yang terlibat dan batas pengujian.
4. Risiko, dampak layanan, serta stakeholder.
5. Prasyarat dan kondisi awal.
6. Metode pengujian yang disetujui (tanpa improvisasi di lapangan).
7. Expected response per sistem dan interface.
8. Data yang direkam dan sumber bukti.
9. Kriteria Pass/Fail/Inconclusive.
10. Abort/stop criteria.
11. Recovery dan restoration plan.
12. Witness, approval, deficiency, dan retest process.

## 4. Contoh Tema Skenario Terintegrasi

### IST-01 — Utility Source Disturbance / Loss (Konseptual)
**Sistem terkait:** utility, MV/LV switchgear, generator, ATS/STS, UPS, PDU/RPP, EPMS, BMS, cooling plant.

**Tujuan:** mengevaluasi respons terkoordinasi sistem daya dan sistem pendukung sesuai filosofi desain.

**Hal yang diharapkan untuk dievaluasi:**
- Indikasi kondisi sumber daya pada perangkat terkait.
- Respons sistem generator/transfer sesuai SOO.
- Respons UPS dan kontinuitas beban sesuai desain.
- Status distribusi beban kritis.
- Informasi alarm dan event pada EPMS/BMS.
- Respons pendinginan terhadap status daya.
- Kronologi kejadian dan pemulihan.

**Bukti:** event log, UPS/generator/transfer records, metering, BMS trends, operator log, witness sheet.

**Batas keselamatan:** tidak ada instruksi untuk memutus utilitas atau melakukan transfer. Pengujian hanya berdasarkan prosedur resmi yang telah disetujui dan kontrol risiko lengkap.

### IST-02 — Cooling Resilience / Loss of Cooling Component (Konseptual)
**Sistem terkait:** chiller, pumps, CRAH/CRAC, valve, BMS, EPMS, sensor data hall.

**Tujuan:** mengevaluasi apakah kapasitas/konfigurasi alternatif dan sequence pendinginan merespons sesuai desain ketika satu komponen tidak tersedia dalam skenario yang disetujui.

**Hal yang dievaluasi:**
- Deteksi dan indikasi komponen tidak tersedia.
- Alarm dan sequence yang relevan.
- Respons peralatan alternatif/redundan sesuai SOO.
- Tren temperatur/tekanan/flow yang ditentukan.
- Dampak pada kondisi ruang IT.
- Pemulihan dan stabilisasi.

**Bukti:** BMS trend, equipment log, sensor data, EPMS status, operator log.

**Batas keselamatan:** jangan mematikan peralatan atau membuat kondisi thermal abnormal tanpa prosedur formal dan persetujuan.

### IST-03 — Water Leak Detection and Facility Response (Konseptual)
**Sistem terkait:** leak detection, BMS, operator, plumbing, electrical/mechanical area interface.

**Tujuan:** memastikan deteksi, lokasi, alarm, komunikasi, dan respons fasilitas mengikuti alarm matrix serta prosedur darurat yang disetujui.

**Hal yang dievaluasi:**
- Identifikasi zona/lokasi alarm.
- Penerusan alarm ke platform yang ditentukan.
- Kesesuaian deskripsi/prioritas alarm.
- Acknowledgement dan pencatatan respons operator.
- Koordinasi lintas-tim sesuai prosedur.
- Status sistem setelah skenario ditutup.

**Bukti:** controller log, BMS event, alarm history, operator response record, witness sheet.

**Batas keselamatan:** jangan menumpahkan air atau menciptakan kebocoran. Metode simulasi harus disetujui, aman, dan tidak membahayakan peralatan.

### IST-04 — Fire Alarm / Fire Protection Interface (Konseptual)
**Sistem terkait:** fire alarm, fire protection, BMS, HVAC, dampers, electrical interfaces, operator.

**Tujuan:** memeriksa interface dan cause-and-effect yang disetujui, termasuk notifikasi, status, dan tindakan sistem yang dirancang.

**Hal yang dievaluasi:**
- Alarm/status dari sistem fire alarm diterima sesuai interface.
- Cause-and-effect dan respons HVAC/damper/equipment sesuai dokumen.
- Status dan feedback ditampilkan dengan benar.
- Informasi diteruskan kepada operator yang ditetapkan.
- Prosedur koordinasi dan pemulihan dipahami.

**Bukti:** approved cause-and-effect, event logs, status/feedback records, witness records.

**Batas keselamatan:** jangan mengaktifkan sistem suppression, melepas agen, atau memicu shutdown/actuation tanpa prosedur resmi, izin, persetujuan, dan personel berwenang. Metode uji interface harus dirancang agar aman bagi fasilitas dan personel.

### IST-05 — Loss and Restoration of Monitoring/Communication (Konseptual)
**Sistem terkait:** BMS, EPMS, controller, gateway, network, operator workstation.

**Tujuan:** mengevaluasi bagaimana sistem menunjukkan kehilangan komunikasi, mempertahankan/menandai kualitas data, menghasilkan alarm, dan pulih sesuai desain.

**Hal yang dievaluasi:**
- Indikasi komunikasi hilang.
- Identifikasi point/device terdampak.
- Penandaan stale/bad quality bila didukung desain.
- Alarm dan eskalasi.
- Pemulihan komunikasi dan kualitas data.
- Retensi event dan kronologi.

**Bukti:** controller/gateway logs, network/communication status, BMS/EPMS event exports, operator record.

**Batas keselamatan:** jangan memutus jaringan produksi atau mengubah konfigurasi tanpa change approval dan metode uji yang disetujui.

## 5. Contoh Integrated Test Script — Template Pembelajaran
| Bagian | Isi yang harus dilengkapi |
|---|---|
| Scenario ID / Title | ID dan nama skenario |
| Objective | Requirement yang dibuktikan |
| Reference | OPR, SOO, drawing, cause-and-effect, prosedur |
| Systems involved | Semua sistem dan interface |
| Test boundary | Batas sistem yang diuji |
| Stakeholders | Owner, CxA, vendor, MEP, controls, operator, safety |
| Preconditions | Status kesiapan dan bukti prasyarat |
| Initial condition | Kondisi awal yang telah disetujui |
| Approved method | Referensi prosedur resmi; bukan improvisasi |
| Expected response | Respons yang diharapkan per sistem |
| Actual response | Hasil observasi/data aktual |
| Evidence | Log, trend, metering, foto yang diizinkan, witness |
| Acceptance criteria | Kriteria dari dokumen resmi |
| Abort criteria | Kondisi untuk menghentikan pengujian |
| Recovery plan | Rencana restorasi yang disetujui |
| Result | Pass / Fail / Inconclusive / Not Tested |
| Deficiency / Retest | ID, tindakan, bukti retest |

## 6. Contoh Matriks Respons Lintas-Sistem (Ilustratif)
| Skenario | Electrical | Mechanical | Plumbing | Controls |
|---|---|---|---|---|
| Utility disturbance | Daya, UPS, generator, transfer | Ketersediaan daya pendinginan | Status pompa/utility terkait | Alarm, event, trend |
| Cooling component unavailable | Status daya peralatan | Redundansi dan kapasitas alternatif | Status aliran/valve terkait | Sequence dan alarm |
| Leak detection | Interface area terkait | Dampak pada area/peralatan | Deteksi, zona, sump | Alarm dan operator display |
| Fire alarm interface | Interface yang disetujui | HVAC/damper/equipment response | Interface yang ditetapkan | Cause-and-effect/event |
| Communication loss | Status monitoring daya | Status monitoring plant | Status monitoring water | Quality, stale data, recovery |

## 7. Event Chronology dan Korelasi
Untuk setiap skenario, kumpulkan sumber waktu yang relevan. Contoh format:

| Timestamp | Source | Event / Status | Evidence ID | Catatan |
|---|---|---|---|---|
| Diisi aktual | EPMS | Diisi aktual | EV-001 | Jangan mengasumsikan urutan |
| Diisi aktual | BMS | Diisi aktual | EV-002 | Perhatikan time synchronization |
| Diisi aktual | Equipment controller | Diisi aktual | EV-003 | Catat zona waktu dan sumber |

Jangan menyimpulkan sebab-akibat hanya dari urutan timestamp jika sinkronisasi waktu belum diverifikasi.

## 8. Abort / Stop Criteria
Abort criteria wajib ditentukan dan disetujui sebelum pengujian. Contoh kategori yang perlu dipertimbangkan oleh tim proyek:
- Risiko terhadap keselamatan personel.
- Risiko kehilangan atau gangguan beban IT di luar batas yang disetujui.
- Parameter lingkungan mendekati batas penghentian yang ditetapkan.
- Perangkat menunjukkan perilaku tak terduga.
- Komunikasi atau monitoring penting tidak tersedia.
- Kondisi sistem tidak dapat dipulihkan sesuai rencana.
- Instruksi penghentian dari pihak berwenang.

Daftar ini bukan kriteria operasional lengkap. Nilai batas dan tindakan harus berasal dari prosedur proyek.

## 9. Recovery dan Restoration
Sebelum uji, tim harus menyepakati:
- kondisi normal yang dituju;
- personel yang berwenang mengembalikan sistem;
- prosedur pemulihan yang berlaku;
- pemeriksaan pasca-uji;
- konfirmasi alarm/status normal;
- pemeriksaan beban dan kondisi lingkungan;
- pencatatan perubahan sementara dan penghapusannya;
- persetujuan penutupan skenario.

Tidak boleh ada jumper, override, bypass, temporary setting, atau konfigurasi sementara yang tertinggal tanpa kontrol dan pencatatan.

## 10. Deficiency dan Retest
Deficiency harus menjelaskan:
- requirement atau expected response yang tidak terpenuhi;
- kondisi aktual dan dampaknya;
- bukti pendukung;
- sistem/interface terkait;
- owner tindakan korektif dan target penyelesaian sesuai proses proyek;
- kebutuhan analisis dampak terhadap skenario lain;
- hasil retest dan bukti penutupan.

Perbaikan pada satu interface dapat memengaruhi skenario lain. Tim commissioning perlu menilai kebutuhan regression/retest sesuai arahan CxA dan prosedur proyek.

## 11. Peran dalam IST
Peran umum dapat mencakup Owner, CxA, Commissioning Manager, MEP contractors, controls integrator, OEM/vendor, operations, IT/OT, dan HSE. Pembagian kewenangan harus ditentukan dalam project commissioning plan, permit system, dan prosedur site. Teknisi tidak boleh mengambil alih otoritas switching atau operasi yang tidak diberikan kepadanya.

## 12. Checklist Kesiapan Skenario
- [ ] Skenario dan revisi telah disetujui.
- [ ] Tujuan dan requirement yang dibuktikan jelas.
- [ ] Batas sistem dan interface terdefinisi.
- [ ] Prasyarat Cx1–Cx4 terkait diterima.
- [ ] Deficiency penghalang telah ditutup/disposisi.
- [ ] Stakeholder dan witness dikonfirmasi.
- [ ] Risk assessment dan permit tersedia.
- [ ] Komunikasi dan escalation path diuji sesuai prosedur.
- [ ] Expected response dan acceptance criteria terdokumentasi.
- [ ] Abort criteria dan recovery plan disetujui.
- [ ] Data logger, event export, dan bukti siap.
- [ ] Kondisi operasi dan dampak terhadap IT telah ditinjau.

## 13. Knowledge Assessment
1. Mengapa Cx5 tidak dapat menggantikan Cx4?
2. Sebutkan lima sistem yang dapat terlibat dalam skenario kehilangan sumber utilitas.
3. Apa yang harus ditentukan sebelum pengujian terkait keselamatan?
4. Mengapa event log dari beberapa platform perlu dikorelasikan?
5. Apa arti hasil *Inconclusive*?
6. Mengapa perlu recovery plan sebelum IST?
7. Apa yang perlu dilakukan jika actual response berbeda dari expected response?

**Jawaban ringkas:**
1. Cx5 menguji koordinasi sistem, sedangkan Cx4 membuktikan fungsi/performa sistem dalam batas uji.
2. Utility/switchgear, generator, ATS/STS, UPS, PDU, EPMS/BMS, cooling plant.
3. Risk assessment, permit, batas uji, personel berwenang, abort criteria, komunikasi, recovery.
4. Untuk membangun kronologi dan memahami interface; sinkronisasi waktu harus diperhatikan.
5. Bukti belum cukup untuk menyatakan Pass atau Fail.
6. Agar sistem dapat dikembalikan secara aman dan terkendali.
7. Hentikan/eskalasi sesuai prosedur, dokumentasikan fakta, buat deficiency, dan jangan improvisasi.

## 14. Glosarium
- **IST:** Integrated Systems Testing.
- **FPT:** Functional Performance Testing.
- **CxA:** Commissioning Authority.
- **OPR:** Owner's Project Requirements.
- **BoD:** Basis of Design.
- **SOO:** Sequence of Operation.
- **Cause-and-effect:** hubungan kondisi/input dengan tindakan/output yang dirancang.
- **Regression test:** pengujian ulang untuk memastikan perubahan tidak merusak fungsi lain.
- **Abort criteria:** kondisi yang mengharuskan pengujian dihentikan.
- **Witness:** pihak yang menyaksikan dan mencatat pelaksanaan sesuai peran proyek.
