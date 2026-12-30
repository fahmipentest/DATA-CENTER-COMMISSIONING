[README.md](https://github.com/user-attachments/files/37012778/README.md)
# Cx3 — Technical Pre-Commissioning & Startup

## Tujuan
Folder ini berisi materi pembelajaran Cx3 untuk empat disiplin utama proyek data center:
1. Electrical
2. Mechanical
3. Plumbing
4. Controls & Instrumentation

Dalam repository ini, **Cx3 digunakan sebagai konvensi pembelajaran untuk Pre-Commissioning & Startup**. Penamaan, urutan, dan pembagian aktivitas Cx pada proyek nyata dapat berbeda. Dokumen yang mengatur pekerjaan aktual adalah Commissioning Plan, kontrak, approved ITP, approved method statement/test procedure, project specifications, OEM manuals, permit, dan arahan Cx Authority.

## Apa yang dipelajari?
Cx3 merupakan tahap ketika instalasi yang telah diverifikasi dipersiapkan untuk pengujian awal dan startup yang telah disetujui. Fokusnya mencakup:
- memastikan prerequisite dan dokumen siap;
- memastikan deficiency yang menghalangi aktivitas telah ditutup;
- memeriksa kesiapan sistem, utilities, consumables, proteksi, dan personel;
- melakukan atau menyaksikan pre-functional checks sesuai prosedur;
- mendukung startup awal oleh personel yang berwenang;
- merekam hasil, abnormality, dan status readiness.

## Isi folder
| File | Disiplin | Fokus |
|---|---|---|
| `01_ELECTRICAL/01_CX3_ELECTRICAL_PRECOMMISSIONING_STARTUP.md` | Electrical | Readiness, electrical checks, protection/control readiness, UPS, generator, switchgear dan startup governance |
| `02_MECHANICAL/02_CX3_MECHANICAL_PRECOMMISSIONING_STARTUP.md` | Mechanical | Mechanical readiness, lubrication, alignment evidence, piping readiness, chiller, CRAH, pump dan startup |
| `03_PLUMBING/03_CX3_PLUMBING_PRECOMMISSIONING_STARTUP.md` | Plumbing | Cleaning, flushing, pressure/leak test readiness, tank, pump, water treatment, drainage dan system readiness |
| `04_CONTROLS_INSTRUMENTATION/04_CX3_CONTROLS_INSTRUMENTATION_PRECOMMISSIONING_STARTUP.md` | Controls & Instrumentation | Instrument checks, calibration records, loop checks, controller/network readiness, point verification dan startup |

## Alur umum
```mermaid
flowchart TD
 A[Installation verification record tersedia] --> B[Review prerequisite & approved procedure]
 B --> C{Deficiency penghalang sudah ditutup?}
 C -- Tidak --> D[Hold / corrective action]
 D --> C
 C -- Ya --> E[Pre-functional checks]
 E --> F{Readiness disetujui?}
 F -- Tidak --> G[Investigasi dan tindak lanjut]
 G --> E
 F -- Ya --> H[Authorized startup sesuai prosedur]
 H --> I[Record hasil dan abnormality]
 I --> J[Handover ke tahap pengujian berikutnya]
```

## Batasan keselamatan dan kewenangan
- Modul ini menjelaskan konsep, readiness, peran, dan dokumentasi. Modul ini **bukan switching procedure, energization procedure, startup method statement, atau test procedure**.
- Jangan menggunakan materi ini untuk melakukan switching, energization, live testing, membuka panel, mengubah protection setting, memutar valve, menjalankan pump/fan, atau memulai equipment secara mandiri.
- Aktivitas tersebut hanya dilakukan personel kompeten dan berwenang berdasarkan prosedur proyek/OEM yang disetujui, permit, risk assessment/JSA, toolbox talk, LOTO/isolation, dan kontrol keselamatan yang berlaku.
- Jangan mengarang nilai torque, insulation resistance, earth resistance, pressure, flow, vibration, alignment, setpoint, alarm delay, atau acceptance criteria. Gunakan dokumen proyek dan OEM yang disetujui.
- Visual inspection bukan bukti bahwa sistem telah lulus pengujian.
- Contoh checklist dan sample records adalah **ilustrasi pembelajaran**, bukan dokumen resmi untuk pelaksanaan proyek.

## Perbedaan Cx2, Cx3, Cx4, dan Cx5
| Tahap | Fokus dalam repository |
|---|---|
| Cx2 | Memverifikasi instalasi terhadap dokumen approved |
| Cx3 | Memastikan readiness, pre-functional checks, dan startup awal yang terkontrol |
| Cx4 | Functional Performance Testing pada equipment/system |
| Cx5 | Integrated Systems Testing lintas sistem |

Pembagian aktivitas aktual harus mengikuti Commissioning Plan dan ITP proyek.
