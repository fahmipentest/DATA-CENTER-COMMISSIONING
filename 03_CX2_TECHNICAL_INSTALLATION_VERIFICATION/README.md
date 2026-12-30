[README.md](https://github.com/user-attachments/files/37012465/README.md)
# Cx2 — Technical Installation Verification

Materi Cx2 untuk empat disiplin: Electrical, Mechanical, Plumbing, dan Controls & Instrumentation.

> Dalam repository ini Cx2 dipakai sebagai konvensi pembelajaran untuk **Installation Verification**. Terminologi dan pembagian tahapan dapat berbeda antarproyek. Acuan utama tetap Commissioning Plan, kontrak, approved ITP, drawing, spesifikasi, arahan Cx Authority, dan dokumen OEM.

## Tujuan
Memverifikasi bahwa equipment, material, dan instalasi di lapangan sesuai dokumen yang disetujui, terpasang dengan benar, memiliki support/anchorage/clearance/identifikasi yang sesuai, serta siap melanjutkan ke aktivitas berikutnya setelah deficiency ditangani.

## Isi
- `01_ELECTRICAL/01_CX2_ELECTRICAL_INSTALLATION_VERIFICATION.md`
- `02_MECHANICAL/02_CX2_MECHANICAL_INSTALLATION_VERIFICATION.md`
- `03_PLUMBING/03_CX2_PLUMBING_INSTALLATION_VERIFICATION.md`
- `04_CONTROLS_INSTRUMENTATION/04_CX2_CONTROLS_INSTRUMENTATION_INSTALLATION_VERIFICATION.md`

## Alur umum
```mermaid
flowchart TD
 A[Review dokumen approved] --> B[Walkdown instalasi]
 B --> C[Catat hasil dan evidence]
 C --> D{Sesuai kriteria?}
 D -- Tidak --> E[Deficiency / punch item]
 E --> F[Corrective action]
 F --> G[Re-inspection]
 G --> D
 D -- Ya --> H[Record sesuai workflow proyek]
 H --> I[Readiness tahap berikutnya]
```

## Catatan keselamatan dan akurasi
- Visual inspection tidak menggantikan pengujian elektrikal, pressure/leak test, kalibrasi, loop check, atau functional test.
- Jangan mengarang nilai torque, insulation resistance, earth resistance, pressure, flow, alignment tolerance, setpoint, atau acceptance criteria. Ambil dari dokumen proyek/OEM yang disetujui.
- Switching, energization, pekerjaan bertegangan, pekerjaan bertekanan, dan pengujian berisiko hanya dilakukan personel kompeten/berwenang berdasarkan prosedur, permit, risk assessment, dan LOTO.
- Checklist dan contoh deficiency di modul adalah **ilustrasi pembelajaran**, bukan prosedur resmi proyek.
