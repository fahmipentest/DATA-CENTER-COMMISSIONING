[README.md](https://github.com/user-attachments/files/36990135/README.md)
# Cx1 — Factory Verification / Factory Acceptance Test (FAT)

## Tujuan folder

Folder ini berisi materi teknis pembelajaran Cx1 untuk empat kelompok sistem:

1. Electrical
2. Mechanical
3. Plumbing
4. Controls & Instrumentation

Materi dirancang untuk membantu pembaca memahami tujuan FAT, dokumen yang perlu ditinjau, jenis pemeriksaan yang mungkin dilakukan, peran Commissioning Technician/witness, pencatatan hasil, serta pengelolaan temuan.

## Isi folder

| File | Cakupan |
|---|---|
| `01_CX1_ELECTRICAL_FACTORY_VERIFICATION.md` | Transformer, MV/LV switchgear, UPS, battery, generator, ATS/STS, PDU, busway, MCC |
| `02_CX1_MECHANICAL_FACTORY_VERIFICATION.md` | Chiller, CRAH/CRAC, cooling tower, pump, heat exchanger, AHU, precision cooling |
| `03_CX1_PLUMBING_FACTORY_VERIFICATION.md` | Water tank, pump package, expansion/pressurization package, water treatment, valve, leak detection, sump/drainage |
| `04_CX1_CONTROLS_INSTRUMENTATION_FACTORY_VERIFICATION.md` | BMS/EPMS controllers, PLC/DDC, sensors, actuators, meters, gateways, HMI, communication interfaces |

## Posisi Cx1 dalam kerangka pembelajaran

Dalam repository ini, Cx1 digunakan sebagai istilah pembelajaran untuk **Factory Verification / FAT**. Pembagian Cx1–Cx5 tidak universal. Pada proyek nyata, definisi tahapan, batas scope, witness point, hold point, acceptance criteria, dan deliverable harus mengikuti kontrak, Project Commissioning Plan, approved ITP, FAT procedure, spesifikasi, approved submittal, dan arahan pihak proyek yang berwenang.

FAT dilakukan pada tahap manufaktur atau di fasilitas pabrik/vendor sesuai scope yang disepakati. FAT tidak membuktikan bahwa transportasi, instalasi, koneksi lapangan, integrasi antarsistem, atau performa di site sudah benar. Pemeriksaan site dan pengujian berikutnya tetap diperlukan sesuai proyek.

## Cara menggunakan materi

1. Mulai dari file sesuai disiplin.
2. Pelajari fungsi dan komponen peralatan.
3. Pahami dokumen acuan FAT.
4. Pelajari pemeriksaan visual, verifikasi dokumen, dan pengujian yang mungkin termasuk scope.
5. Bandingkan expected result dengan actual result berdasarkan acceptance criteria yang disetujui.
6. Latih cara mencatat hasil dan deficiency secara objektif.
7. Jangan menggunakan contoh dalam materi sebagai prosedur FAT resmi.

## Prinsip keselamatan dan akurasi

- Jangan melakukan test, switching, energization, bypass, perubahan setting, atau membuka enclosure tanpa otorisasi, kompetensi, permit, risk assessment, dan prosedur yang berlaku.
- Pengujian listrik bertegangan dan pengujian energi tinggi hanya dilakukan oleh personel yang kompeten dan berwenang sesuai prosedur OEM/proyek.
- Nilai tegangan uji, arus, torsi, tekanan, temperatur, durasi, toleransi, dan acceptance limit tidak ditentukan dalam materi ini. Nilainya harus berasal dari dokumen resmi yang berlaku.
- Commissioning Technician dapat berperan sebagai observer/witness/recorder sesuai penugasan; kehadiran di FAT tidak otomatis memberikan kewenangan untuk mengoperasikan atau menyetujui peralatan.
- Hasil FAT harus dicatat apa adanya. Temuan dan hasil FAIL tidak boleh dihilangkan atau diubah agar terlihat PASS.
- Status release, acceptance, dan closure ditetapkan oleh pihak yang berwenang menurut kontrak dan prosedur proyek.

## Alur umum FAT

```text
FAT SCOPE & REQUIREMENTS
          |
          v
DOCUMENT REVIEW
          |
          v
FAT PROCEDURE / ITP APPROVAL
          |
          v
FAT READINESS CONFIRMATION
          |
          v
FACTORY INSPECTION & TEST
          |
          v
RECORD ACTUAL RESULTS
          |
          v
REVIEW DEFICIENCIES
       /       \\
    PASS       FAIL / HOLD
     |            |
     v            v
REVIEW &      CORRECTIVE ACTION
RELEASE            |
                   v
              RETEST / REVIEW
                   |
                   v
             FINAL DISPOSITION
```

## Referensi utama yang harus diprioritaskan

- Contract and technical specifications.
- Owner's Project Requirements (OPR), bila berlaku.
- Basis of Design (BoD), bila berlaku.
- Approved vendor submittals and datasheets.
- Approved FAT procedure and Inspection & Test Plan (ITP).
- Applicable drawings and schematics.
- OEM manuals and factory test documentation.
- Project Quality Plan and document-control procedure.
- Applicable codes and standards explicitly adopted by the project.

Standar seperti IEC, IEEE, ISO, ASHRAE, NFPA, API, atau standar nasional hanya digunakan jika relevan dengan peralatan dan secara resmi berlaku pada proyek. Jangan mengasumsikan satu edisi standar berlaku untuk semua proyek.
