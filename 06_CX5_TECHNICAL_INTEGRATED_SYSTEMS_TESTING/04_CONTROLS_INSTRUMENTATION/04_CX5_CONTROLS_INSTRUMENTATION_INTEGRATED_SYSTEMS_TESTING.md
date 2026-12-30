[04_CX5_CONTROLS_INSTRUMENTATION_INTEGRATED_SYSTEMS_TESTING.md](https://github.com/user-attachments/files/37013282/04_CX5_CONTROLS_INSTRUMENTATION_INTEGRATED_SYSTEMS_TESTING.md)
# Cx5 Controls & Instrumentation — Integrated Systems Testing (IST)

## 1. Pendahuluan
Controls & Instrumentation menjadi penghubung penting antar-sistem. BMS, EPMS, PLC, DDC, sensor, actuator, gateway, dan jaringan komunikasi membantu fasilitas mendeteksi kondisi, menjalankan sequence, menampilkan status, dan memberi informasi kepada operator. Dalam Cx5, fokusnya adalah membuktikan koordinasi lintas-sistem, bukan hanya menguji satu point atau controller.

## 2. Arsitektur Konseptual
```mermaid
flowchart TB
  F[Field Sensors / Switches] --> C[PLC / DDC / Local Controllers]
  C --> B[BMS]
  E[Electrical Devices] --> EP[EPMS]
  EP <--> B
  B <--> I[Integration Gateway / Network]
  I --> O[Operator Workstation]
  B --> A[Alarm / Event / Trend]
  EP --> A
```

Topologi, segmentasi jaringan, protokol, dan batas keamanan harus mengikuti desain dan kebijakan proyek.

## 3. Tujuan Cx5 Controls
- Memverifikasi pertukaran informasi antar-platform.
- Memeriksa konsistensi command, status, feedback, alarm, dan event.
- Memastikan sequence lintas-sistem mengikuti SOO dan cause-and-effect.
- Memeriksa timestamp, trend, alarm priority, acknowledgement, dan event chronology.
- Memastikan operator dapat memahami keadaan sistem dan melakukan respons sesuai prosedur.

## 4. Interface Kritis
| Interface | Aspek verifikasi |
|---|---|
| EPMS–BMS | Status daya/alarm yang dipertukarkan |
| BMS–Mechanical | Command, status, feedback, sensor, alarm |
| BMS–Plumbing | Leak, tank, sump, pump status |
| Fire alarm–BMS | Interface sesuai approved cause-and-effect |
| Controller–Gateway | Mapping, kualitas data, komunikasi |
| Gateway–Workstation | Tampilan, alarm, event, trend |
| Semua sistem–Time source | Sinkronisasi waktu sesuai desain |

## 5. Dokumen dan Prasyarat
- Controls architecture, network topology, point list, I/O schedule.
- SOO, control narrative, cause-and-effect, alarm matrix.
- Protocol/interface register dan approved mapping.
- Cx2/Cx3/Cx4 records, loop/point-to-point records yang relevan.
- Access control, cybersecurity requirements, backup/configuration baseline.
- Risk assessment, permit, approved test script, abort criteria, recovery plan.

## 6. Konsep Pengujian Lintas-Sistem
Periksa secara terencana apakah:
- Sumber data yang tepat menghasilkan status yang benar.
- Informasi melewati interface yang dirancang.
- Alarm memiliki identitas, prioritas, deskripsi, dan tujuan yang benar.
- Command dan feedback tidak tertukar.
- Event chronology dapat disusun lintas-platform.
- Kondisi komunikasi hilang/pulih ditangani sesuai desain dan prosedur.
- Tampilan operator menyampaikan keadaan sistem secara jelas.

Simulasi kehilangan komunikasi, forcing point, override, atau perubahan konfigurasi hanya boleh dilakukan melalui prosedur yang disetujui dan oleh personel berwenang.

## 7. Command, Status, dan Feedback
- **Command:** perintah yang dikirim oleh controller/operator ke perangkat.
- **Status:** keadaan yang dilaporkan oleh perangkat atau controller.
- **Feedback:** sinyal konfirmasi keadaan/hasil tindakan, sesuai desain interface.
- **Alarm:** pemberitahuan kondisi yang membutuhkan perhatian.
- **Event:** catatan perubahan atau kejadian; tidak semua event merupakan alarm.

Contoh konseptual: BMS mengirim command sesuai SOO. Sistem kemudian menerima status/feedback dari perangkat. IST memeriksa apakah command, feedback, alarm, dan kronologi yang terlihat konsisten dengan desain.

## 8. Timestamp dan Event Chronology
Waktu yang tidak sinkron dapat menyebabkan tim salah membaca urutan kejadian. Periksa sumber waktu, zona waktu, format timestamp, kualitas event log, dan sinkronisasi sesuai arsitektur proyek. Catat perbedaan yang ditemukan; jangan mengubah konfigurasi time server tanpa persetujuan.

## 9. Alarm Management
Perhatikan:
- alarm description dan point tag;
- priority/severity sesuai alarm matrix;
- lokasi/zona dan sistem asal;
- penerusan alarm ke workstation yang ditentukan;
- acknowledgement dan status return-to-normal;
- alarm flood, duplicate, stale, atau chattering bila terjadi;
- retensi event dan kemampuan ekspor bukti.

## 10. Acceptance Criteria
Gunakan approved point list, SOO, cause-and-effect, alarm matrix, network/interface design, cybersecurity requirements, dan test procedure. Jangan mengarang latency, polling interval, toleransi sensor, atau target availability.

## 11. Deficiency Umum
- Point mapping salah atau tertukar.
- Status stale ditampilkan seolah-olah aktual.
- Alarm tidak diteruskan antar-platform.
- Timestamp antar-sistem berbeda.
- Command terkirim tetapi feedback tidak diterima.
- Alarm priority tidak sesuai matrix.
- Komunikasi pulih tetapi data tidak kembali normal.
- Perubahan konfigurasi tidak tercatat atau tidak memiliki backup/baseline.

## 12. Contoh Catatan Hasil (Ilustratif)
| Field | Isi |
|---|---|
| Scenario ID | IST-C-EX-01 |
| Source point | Tag sesuai point list |
| Destination platform | BMS / EPMS |
| Expected mapping | Referensi approved mapping |
| Actual display | Hasil observasi |
| Timestamp comparison | Catatan sumber waktu |
| Evidence | Event export, screenshot yang diizinkan, trend |
| Result | Pass / Fail / Inconclusive / Not Tested |

## 13. Keselamatan, Keamanan, dan Tata Kelola
Jangan melakukan forcing, override, bypass, perubahan logic, perubahan alamat jaringan, atau pengubahan setting tanpa otorisasi formal. Terapkan kontrol akses, change management, backup, dokumentasi konfigurasi, dan koordinasi dengan tim OT/IT sesuai kebijakan fasilitas. Pengujian kontrol dapat berdampak pada sistem fisik.

## 14. Studi Kasus
**Situasi:** EPMS mencatat event lebih awal daripada BMS, tetapi perbedaan tersebut mungkin berasal dari jam perangkat yang tidak sinkron.

**Langkah pembelajaran:** kumpulkan event export dari kedua platform; catat sumber waktu dan zona waktu; bandingkan event yang sama; dokumentasikan selisih; eskalasi kepada controls/OT engineer; jangan mengubah time source sendiri; verifikasi ulang setelah koreksi disetujui.

## 15. Knowledge Assessment
1. Apa perbedaan command dan feedback?
2. Mengapa event tidak selalu sama dengan alarm?
3. Apa dampak timestamp yang tidak sinkron?
4. Sebutkan empat dokumen acuan Controls IST.
5. Mengapa forcing point tidak boleh dilakukan tanpa otorisasi?

**Jawaban:** (1) Command adalah perintah; feedback adalah indikasi hasil/keadaan. (2) Event mencatat kejadian, alarm menandai kondisi yang perlu perhatian. (3) Kronologi lintas-sistem dapat salah. (4) Point list, SOO, cause-and-effect, alarm matrix, interface design. (5) Karena dapat mengubah perilaku sistem fisik dan menimbulkan risiko operasional.

## 16. Glosarium
- **BMS:** Building Management System.
- **EPMS:** Electrical Power Monitoring System.
- **PLC:** Programmable Logic Controller.
- **DDC:** Direct Digital Controller.
- **I/O:** Input/Output.
- **Point mapping:** pemetaan tag/sinyal dari sumber ke platform tujuan.
- **Stale data:** data yang tidak diperbarui sesuai kondisi komunikasi/refresh yang diharapkan.
- **OT:** Operational Technology.
