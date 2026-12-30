[README.md](https://github.com/user-attachments/files/37012999/README.md)
# Cx4 — Technical Functional Performance Testing (FPT)

## Tujuan
Folder ini berisi materi pembelajaran Cx4 untuk empat disiplin utama proyek data center:
1. Electrical
2. Mechanical
3. Plumbing
4. Controls & Instrumentation

Dalam repository ini, **Cx4 digunakan sebagai konvensi pembelajaran untuk Functional Performance Testing (FPT)**. Terminologi, urutan, dan pembagian aktivitas commissioning dapat berbeda antarproyek. Commissioning Plan, kontrak, approved ITP, approved FPT procedure, project specifications, OEM manuals, dan arahan Cx Authority merupakan acuan pekerjaan aktual.

## Apa yang dipelajari?
Cx4 berfokus pada pembuktian bahwa equipment atau sistem individual menjalankan fungsi dan memenuhi design intent serta acceptance criteria yang telah disetujui. Pengujian dilakukan berdasarkan skenario, kondisi awal, instrumen, batas aman, dan prosedur yang disetujui.

Contoh cakupan:
- Electrical: fungsi UPS, generator, ATS/STS, switchgear, PDU, metering dan alarm;
- Mechanical: fungsi chiller, CRAH/CRAC, pump, cooling tower, AHU dan kontrol terkait;
- Plumbing: fungsi pump package, tank level control, water treatment, drainage dan leak detection interface;
- Controls & Instrumentation: sensor, actuator, sequence, alarm, interlock, trend, point mapping dan komunikasi.

## Alur umum FPT
```mermaid
flowchart TD
 A[Approved FPT procedure] --> B[Readiness & safety review]
 B --> C{Prerequisites accepted?}
 C -- No --> D[Hold / resolve deficiency]
 D --> C
 C -- Yes --> E[Record initial condition]
 E --> F[Authorized test execution]
 F --> G[Observe and record actual response]
 G --> H{Meets acceptance criteria?}
 H -- No --> I[Deficiency / investigation]
 I --> J[Corrective action]
 J --> K[Approved retest]
 K --> G
 H -- Yes --> L[Review and approve test record]
 L --> M[System ready for next commissioning stage]
```

## Perbedaan Cx2–Cx5
| Tahap | Fokus repository |
|---|---|
| Cx2 | Verifikasi instalasi terhadap dokumen approved |
| Cx3 | Readiness, pre-functional checks, dan startup awal terkontrol |
| Cx4 | Functional Performance Testing equipment/system secara individual atau subsystem |
| Cx5 | Integrated Systems Testing lintas sistem dan respons terhadap skenario terintegrasi |

## Batasan keselamatan dan akurasi
- Modul ini menjelaskan prinsip FPT, test planning, observasi, evidence, dan dokumentasi. Ini **bukan prosedur switching, energization, failure simulation, bypass, atau pengoperasian equipment**.
- Pengujian hanya dilakukan oleh personel kompeten/berwenang sesuai prosedur approved, permit, risk assessment/JSA, toolbox talk, LOTO/isolation, dan pengawasan yang diwajibkan.
- Jangan melakukan intentional failure, trip, bypass, load transfer, shutdown, atau simulasi kehilangan utility berdasarkan contoh di modul ini. Semua skenario harus dirancang, disetujui, dan dikendalikan oleh pihak berwenang.
- Jangan mengarang setpoint, toleransi, response time, pressure, flow, temperature, autonomy, voltage, frequency, alarm delay, atau acceptance criteria. Gunakan approved project/OEM documents.
- Hasil pengujian harus merekam actual value/response, bukan hanya “Pass”.
- Contoh test matrix dan record di modul adalah **ilustrasi pembelajaran**, bukan test procedure resmi.

## Struktur folder
| File | Disiplin | Fokus |
|---|---|---|
| `01_ELECTRICAL/01_CX4_ELECTRICAL_FUNCTIONAL_PERFORMANCE_TESTING.md` | Electrical | Functional tests untuk power systems dan equipment |
| `02_MECHANICAL/02_CX4_MECHANICAL_FUNCTIONAL_PERFORMANCE_TESTING.md` | Mechanical | Performance dan control response peralatan mekanikal |
| `03_PLUMBING/03_CX4_PLUMBING_FUNCTIONAL_PERFORMANCE_TESTING.md` | Plumbing | Pump, tank, water, drainage, dan leak detection function |
| `04_CONTROLS_INSTRUMENTATION/04_CX4_CONTROLS_INSTRUMENTATION_FUNCTIONAL_PERFORMANCE_TESTING.md` | Controls & Instrumentation | Point, loop, sequence, alarm, interlock, trend dan interface |
