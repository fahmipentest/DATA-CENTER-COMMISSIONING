[03_CX5_PLUMBING_INTEGRATED_SYSTEMS_TESTING.md](https://github.com/user-attachments/files/37013259/03_CX5_PLUMBING_INTEGRATED_SYSTEMS_TESTING.md)
# Cx5 Plumbing — Integrated Systems Testing (IST)

## 1. Pendahuluan
Dalam data center, sistem plumbing dan water system dapat mencakup tangki, pompa, jaringan air, water treatment, drainase, sump, dan leak detection. Pada Cx5, perhatian diarahkan pada interaksi sistem tersebut dengan BMS, electrical, mechanical, fire protection, serta respons operator.

## 2. Sistem dan Interface
```mermaid
flowchart LR
  T[Water Tank] --> P[Pump Package]
  P --> N[Water Network]
  N --> U[End Users / Plant]
  L[Leak Detection] --> B[BMS]
  S[Sump / Drainage] --> B
  P --> B
  V[Valve Status] --> B
  E[Electrical Status] --> B
  B --> O[Operator]
```

Diagram bersifat konseptual. Jenis air, pemisahan jaringan, dan fungsi sistem harus mengikuti P&ID dan desain proyek.

## 3. Tujuan IST Plumbing
- Memverifikasi alarm dan status water system terintegrasi dengan monitoring.
- Memeriksa koordinasi leak detection, BMS, operator, dan sistem terkait.
- Mengamati respons pompa, tank level, valve indication, sump, dan drainase sesuai skenario.
- Memastikan respons terhadap kondisi abnormal dan pemulihan sesuai prosedur proyek.

## 4. Interface yang Perlu Dipahami
| Interface | Hal yang diperhatikan |
|---|---|
| Tank–Pump | Level, availability, status, alarm |
| Pump–Electrical | Ketersediaan daya, status, alarm |
| Leak detection–BMS | Lokasi deteksi, alarm, zona, timestamp |
| Sump–BMS | Level, pump status, high-level alarm |
| Plumbing–Mechanical | Kebutuhan air/utility sesuai desain |
| Plumbing–Fire Protection | Interface alarm/status sesuai cause-and-effect |
| BMS–Operator | Alarm prioritization, acknowledgement, response record |

## 5. Dokumen dan Prasyarat
- P&ID, plumbing schematic, layout, equipment schedule.
- Valve schedule, instrument index, leak detection layout.
- SOO, cause-and-effect, BMS point list, alarm matrix.
- Cx2/Cx3/Cx4 record terkait.
- Prosedur uji, risk assessment, permit, komunikasi, batas uji, abort criteria, recovery plan.

## 6. Tema Skenario Terintegrasi
- Alarm deteksi kebocoran dan penerusan informasi ke BMS/operator.
- Kondisi level tinggi pada sump dan respons alarm sesuai desain.
- Status pompa atau ketersediaan daya berubah dan indikasi monitoring.
- Alarm tank level atau kondisi water system abnormal.
- Koordinasi alarm plumbing dengan prosedur respons fasilitas.

Tema tersebut bukan instruksi untuk menumpahkan air, membasahi sensor, mengisolasi pipa, mengubah valve, atau memicu alarm secara langsung.

## 7. Fokus Observasi Commissioning Technician
- Apakah alarm menunjukkan zona/lokasi yang benar?
- Apakah alarm muncul pada BMS dengan prioritas dan deskripsi yang benar?
- Apakah timestamp perangkat dan BMS dapat dikorelasikan?
- Apakah status pompa, tank level, valve, dan sump sesuai feedback?
- Apakah operator menerima informasi yang cukup untuk menjalankan prosedur respons?
- Apakah kondisi sistem setelah skenario kembali sesuai status yang ditetapkan?

## 8. Bukti dan Data
- Leak detection controller log dan lokasi/zona alarm.
- BMS event log, alarm history, dan trend.
- Tank level, pump status, sump level, dan feedback terkait.
- Foto/rekaman observasi yang diizinkan dan aman.
- Operator response log dan witness sheet.
- Catatan kondisi awal dan restorasi.

## 9. Acceptance Criteria
Acuan harus berasal dari P&ID, SOO, cause-and-effect, alarm matrix, spesifikasi, desain, manual OEM, serta approved test procedure. Jangan menetapkan sendiri waktu alarm, level tank/sump, sensitivitas deteksi, atau kapasitas pompa.

## 10. Deficiency Umum
- Alarm leak detection muncul tetapi zona tidak akurat.
- Alarm tidak diteruskan ke BMS atau operator.
- High-level alarm sump tidak sesuai cause-and-effect.
- Status pompa tidak konsisten antara panel lokal dan BMS.
- Alarm tidak memiliki prioritas/deskripsi yang tepat.
- Timestamp tidak sinkron.
- Prosedur respons operator tidak jelas atau belum disetujui.

## 11. Contoh Catatan Hasil (Ilustratif)
| Field | Contoh |
|---|---|
| Scenario ID | IST-P-EX-01 |
| Detection zone | Diisi sesuai layout |
| Expected alarm | Referensi alarm matrix |
| Actual indication | Diisi dari controller dan BMS |
| Timestamp | Catat dari sumber yang tersedia |
| Operator response | Catat sesuai prosedur dan log |
| Evidence | Controller log, BMS event, witness record |
| Result | Pass / Fail / Inconclusive / Not Tested |

## 12. Keselamatan
Jangan membuat kebocoran buatan, menumpahkan air, membuka/menutup valve, mengubah konfigurasi pompa, atau memicu alarm fire protection tanpa prosedur resmi dan persetujuan. Pertimbangkan risiko air terhadap peralatan listrik/IT, slip hazard, kontaminasi, serta dampak pada operasi fasilitas.

## 13. Studi Kasus
**Situasi:** Alarm leak detection tampil di panel lokal, tetapi tidak muncul pada BMS.

**Tindakan pembelajaran:** catat zona dan waktu alarm; simpan bukti panel lokal; periksa event BMS dan komunikasi berdasarkan dokumen; identifikasi apakah masalah ada pada point mapping, gateway, jaringan, atau konfigurasi; buat deficiency; retest hanya setelah tindakan korektif disetujui.

## 14. Knowledge Assessment
1. Mengapa lokasi/zona leak detection harus jelas?
2. Apa risiko utama simulasi kebocoran di data center?
3. Sebutkan tiga interface plumbing dengan sistem lain.
4. Dokumen apa yang menentukan respons alarm?
5. Mengapa status lokal dan BMS perlu dibandingkan?

**Jawaban:** (1) Agar respons operator terarah. (2) Air dapat merusak peralatan dan menimbulkan bahaya. (3) Electrical, BMS, mechanical, fire protection. (4) SOO, cause-and-effect, alarm matrix, approved procedure. (5) Untuk memastikan monitoring merepresentasikan kondisi aktual.

## 15. Glosarium
- **Leak detection:** sistem deteksi keberadaan cairan/kebocoran.
- **Sump:** pit/tampungan untuk mengumpulkan cairan.
- **P&ID:** Piping and Instrumentation Diagram.
- **Alarm matrix:** daftar alarm beserta prioritas, tujuan, dan respons yang ditetapkan.
- **Acknowledgement:** tindakan operator mengakui alarm, bukan otomatis berarti masalah selesai.
