[04_CX3_CONTROLS_INSTRUMENTATION_PRECOMMISSIONING_STARTUP.md](https://github.com/user-attachments/files/37012854/04_CX3_CONTROLS_INSTRUMENTATION_PRECOMMISSIONING_STARTUP.md)
# Cx3 Controls & Instrumentation — Pre-Commissioning & Startup

## 1. Pendahuluan
Cx3 Controls & Instrumentation memastikan panel kontrol, controller, sensor, actuator, instrument, network, dan interface telah siap untuk pre-commissioning dan startup terkontrol. Fokusnya adalah dokumentasi, calibration evidence, wiring/termination checks, loop/point checks, configuration readiness, dan koordinasi dengan sistem MEP.

Dalam repository ini Cx3 berarti Pre-Commissioning & Startup. Materi ini bukan instruksi untuk mengubah logic, live wiring, network configuration, atau menjalankan sistem.

## 2. Gambaran arsitektur
```mermaid
flowchart TD
 F[Field Sensors] --> C[DDC / PLC]
 C --> N[Control Network]
 N --> B[BMS]
 M[Electrical Metering] --> E[EPMS]
 E --> N
 C --> A[Actuators / Valves / Dampers]
 B --> O[Operator Workstation]
```

## 3. Tujuan Cx3
- Memastikan Cx2 installation records dan prerequisite tersedia.
- Meninjau calibration dan instrument records.
- Memastikan wiring, termination, loop, dan point checks sesuai prosedur.
- Meninjau controller/network/configuration readiness.
- Memastikan alarm, interlock, fail-safe philosophy, dan interface documentation siap untuk pengujian berikutnya.
- Merekam hasil, discrepancy, dan status readiness.

## 4. Dokumen dan prerequisite
| Dokumen/record | Kegunaan |
|---|---|
| Approved control architecture | Batas sistem dan network |
| Cx2 installation records | Status pemasangan |
| Instrument index / I/O list | Identitas dan point |
| Loop/termination diagrams | Wiring dan loop reference |
| Cable test records | Bukti pengujian kabel |
| Calibration certificates | Validitas kalibrasi |
| Approved control narrative / sequence | Design intent operasi |
| Approved point-to-point/loop procedure | Metode pengujian |
| Network addressing/interface schedule | Data konektivitas |
| Alarm/interlock matrix | Persyaratan alarm/interlock |
| OEM manuals | Persyaratan perangkat |
| Permit/RA/access approvals | Kontrol keselamatan dan security |

## 5. Konsep pre-commissioning Controls

### 5.1 Readiness review
Pastikan tag/system boundary, drawing revision, I/O list, loop diagram, approved procedure, deficiency status, authorized personnel, calibration evidence, network access approval, dan permit telah ditinjau.

### 5.2 Instrument readiness
Review:
- instrument tag/type/range sesuai approved instrument index;
- calibration certificate/status dan traceability;
- physical installation, process connection, mounting, dan accessibility;
- instrument power/utility requirements;
- configuration records yang disetujui;
- sensor protection dan environmental suitability.

Pemasangan yang benar tidak membuktikan sensor akurat. Kalibrasi/verifikasi dilakukan sesuai prosedur dan kompetensi.

### 5.3 Wiring dan termination readiness
Review cable schedule, termination drawing, cable/core identification, gland/sealing, terminal records, continuity/insulation test evidence bila diwajibkan, dan status shielding/earthing sesuai desain. Jangan melepas terminal atau melakukan live testing tanpa otorisasi.

### 5.4 Loop check dan point-to-point readiness
Loop check/point-to-point activity membuktikan hubungan field device, wiring, controller I/O, dan sistem supervisory sesuai metode yang disetujui. Commissioning Technician memastikan:
- procedure dan loop reference benar;
- tag dan point dapat ditelusuri;
- instrument dan test equipment siap;
- test boundary dan pihak witness jelas;
- actual result dan discrepancy direkam.

Modul ini tidak memberikan instruksi jumper, forcing I/O, bypass interlock, atau simulasi signal. Aktivitas tersebut hanya sesuai prosedur khusus dan otorisasi proyek.

### 5.5 Controller, network, dan configuration readiness
Review:
- controller/panel identification dan hardware status;
- approved software/firmware/configuration version records;
- backup dan change-control evidence bila disyaratkan;
- network addressing, port, gateway, dan interface schedule;
- time synchronization arrangements;
- access control, account authorization, dan cybersecurity controls;
- BMS/EPMS graphics, alarm, trend, dan point database readiness evidence.

Jangan menghubungkan perangkat pribadi atau mengubah IP/password/logic/configuration tanpa persetujuan.

### 5.6 Alarm, interlock, dan fail-safe readiness
Pastikan design documents tersedia dan dapat ditelusuri: control narrative, cause-and-effect, alarm matrix, interlock matrix, fail-safe philosophy, sequence of operation, dan interface list. Cx3 readiness review bukan bukti bahwa seluruh fungsi telah lulus FPT.

## 6. Startup dan observasi
Startup controller/panel/system dilakukan oleh personel berwenang sesuai approved procedure. Commissioning Technician dapat memeriksa checklist, menyaksikan aktivitas sesuai witness point, mencatat status komunikasi/indikasi/alarm, mendokumentasikan discrepancy, dan mengeskalasi abnormality. Jangan melakukan forcing, bypass, override, logic edit, atau network changes tanpa prosedur dan otorisasi.

## 7. Peran Commissioning Technician
- Menyiapkan readiness dossier.
- Memastikan instrument tag dan point dapat ditelusuri.
- Meninjau calibration/test records.
- Memastikan procedure, witness, dan test equipment tersedia.
- Mengamati dan mencatat hasil sesuai peran.
- Melaporkan discrepancy dan menjaga change control.
- Melindungi keamanan OT/IT.

## 8. Tools
Approved drawings, instrument index, loop diagram, I/O list, checklist, camera, laptop/perangkat yang disetujui, dan PPE. Calibrator, loop tester, multimeter, network analyzer/tester digunakan personel kompeten sesuai prosedur dan calibration requirements.

## 9. Acceptance criteria
Gunakan approved instrument datasheet, calibration procedure, I/O list, loop/point test procedure, control narrative, alarm/interlock matrix, network requirements, OEM manuals, dan ITP. Jangan menetapkan sendiri tolerance, setpoint, response time, alarm delay, atau network parameters.

## 10. Common deficiencies
| Temuan | Dampak | Tindak lanjut |
|---|---|---|
| Calibration certificate tidak valid | Hasil instrument diragukan | Kalibrasi/verifikasi |
| Loop diagram revisi lama | Pengujian salah referensi | Gunakan revisi approved |
| Point/tag tidak konsisten | Salah mapping/identifikasi | Rekonsiliasi dokumen |
| Network approval belum ada | Risiko keamanan/operasi | Hold koneksi terkait |
| Configuration version tidak tercatat | Traceability lemah | Lengkapi change record |
| Alarm/interlock matrix belum approved | Design intent belum jelas | Eskalasi ke engineer |
| Test instrument tidak terkalibrasi | Hasil tidak valid | Ganti/verifikasi alat |
| Deficiency wiring masih open | Readiness belum terpenuhi | Corrective action/retest |

## 11. Contoh checklist Cx3 Controls & Instrumentation
**Ilustrasi pembelajaran — bukan checklist resmi proyek.**
| No. | Readiness item | Evidence/reference | Status | Remarks |
|---:|---|---|---|---|
| 1 | Cx2 record tersedia | Cx2 dossier | Open/Ready/Hold | |
| 2 | Instrument index/I/O list approved | Document register | | |
| 3 | Calibration records ditinjau | Calibration dossier | | |
| 4 | Cable/termination test evidence tersedia | Test record | | |
| 5 | Loop/point procedure approved | Procedure register | | |
| 6 | Network/access approval tersedia | OT/IT approval | | |
| 7 | Configuration/version record tersedia | Change record | | |
| 8 | Alarm/interlock documentation approved | Matrix/narrative | | |
| 9 | Witness/personnel/test tools siap | ITP/attendance | | |
| 10 | Discrepancy dan result dicatat | Cx log | | |

## 12. Safety dan cybersecurity
Patuhi electrical safety, LOTO, permit, RA/JSA, dan access control. Jangan membuka panel tanpa izin. Jangan melakukan live wiring, jumper, forcing, bypass, override, atau logic edit tanpa prosedur dan otorisasi. Gunakan hanya laptop dan media penyimpanan yang disetujui; patuhi kebijakan OT cybersecurity, account control, dan change management.

## 13. Studi kasus
Loop check direncanakan, tetapi loop diagram yang tersedia berbeda revisi dengan I/O list dan calibration certificate instrument telah kedaluwarsa. Commissioning Technician mencatat dua gap, mengeskalasi, dan menahan aktivitas terkait sampai dokumen diselaraskan dan kalibrasi diverifikasi sesuai prosedur. Tidak melakukan jumper atau forcing untuk “mencoba” point.

## 14. Knowledge assessment
1. Apa fungsi instrument index dan I/O list?
2. Apakah sensor terpasang benar berarti sudah terkalibrasi?
3. Apa tujuan loop check?
4. Mengapa network changes harus melalui approval?
5. Apa tindakan bila loop diagram berbeda revisi?

**Jawaban:** (1) Traceability instrument dan controller points. (2) Tidak. (3) Memverifikasi hubungan loop sesuai prosedur. (4) Melindungi availability, integrity, dan security sistem. (5) Hold aktivitas terkait dan klarifikasi dokumen approved.

## 15. Glossary
- **Loop check:** Verifikasi loop instrument dari field hingga sistem kontrol sesuai prosedur.
- **Point-to-point:** Pemeriksaan koneksi point dari perangkat lapangan ke I/O/sistem.
- **I/O list:** Daftar input/output controller.
- **Control narrative:** Penjelasan filosofi dan perilaku kontrol.
- **Cause-and-effect:** Matriks sebab dan respons sistem.
- **Fail-safe:** Kondisi aman yang dirancang ketika terjadi kegagalan.
- **Forcing:** Memaksa nilai/status I/O melalui fungsi engineering; aktivitas terkendali.
- **Change control:** Proses pengendalian perubahan konfigurasi/dokumen.
- **OT:** Operational Technology.
