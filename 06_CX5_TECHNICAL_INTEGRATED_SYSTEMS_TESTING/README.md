[README.md](https://github.com/user-attachments/files/37013198/README.md)
# Cx5 — Integrated Systems Testing (IST)

## Tujuan Modul
Modul ini membahas **Cx5 — Integrated Systems Testing (IST)** pada data center. Fokusnya adalah membuktikan bahwa sistem-sistem yang telah diuji secara individual dapat bekerja bersama sesuai *Owner's Project Requirements (OPR)*, *Basis of Design (BoD)*, desain yang disetujui, *Sequence of Operation (SOO)*, dan dokumen proyek.

Cx5 bukan pengulangan Cx4. Cx4 menguji fungsi dan performa peralatan/sistem dalam batas uji yang ditetapkan. Cx5 memeriksa respons lintas-sistem terhadap skenario operasi terintegrasi, termasuk alarm, perpindahan sumber daya, redundansi, mode degradasi, pemulihan, dan respons operator.

> **Catatan terminologi:** pemetaan Cx1–Cx5 dalam repository ini adalah konvensi pembelajaran. Definisi dan pembagian tahapan dapat berbeda antarproyek. Commissioning Plan, kontrak, ITP, prosedur pengujian yang disetujui, manual OEM, dan arahan Cx Authority proyek tetap menjadi acuan.

## Prasyarat Sebelum IST
Sebelum skenario Cx5 dijalankan, pastikan sesuai persyaratan proyek:
- Pengujian Cx1–Cx4 yang relevan telah selesai dan diterima.
- Deficiency kritis/major yang menghalangi pengujian telah ditutup atau memiliki disposisi tertulis yang disetujui.
- Sistem, perangkat proteksi, kontrol, komunikasi, alarm, dan monitoring telah siap.
- Dokumen *as-built*, SOO, cause-and-effect, diagram satu garis, diagram kontrol, serta daftar titik yang diperlukan tersedia dan terkendali.
- Risiko, batas pengujian, izin kerja, isolasi, komunikasi, personel berwenang, kriteria abort, serta rencana pemulihan telah ditinjau dan disetujui.

## Struktur Paket
| File | Isi |
|---|---|
| `01_ELECTRICAL/01_CX5_ELECTRICAL_INTEGRATED_SYSTEMS_TESTING.md` | Integrasi sumber listrik, UPS, generator, ATS/STS, distribusi, EPMS/BMS |
| `02_MECHANICAL/02_CX5_MECHANICAL_INTEGRATED_SYSTEMS_TESTING.md` | Respons sistem pendingin terhadap kondisi kelistrikan dan kontrol |
| `03_PLUMBING/03_CX5_PLUMBING_INTEGRATED_SYSTEMS_TESTING.md` | Integrasi air, drainase, leak detection, alarm, dan respons fasilitas |
| `04_CONTROLS_INSTRUMENTATION/04_CX5_CONTROLS_INSTRUMENTATION_INTEGRATED_SYSTEMS_TESTING.md` | BMS/EPMS, komunikasi, alarm, sequence, timestamp, feedback |
| `05_INTEGRATED_TEST_SCENARIOS/01_CX5_DATA_CENTER_INTEGRATED_TEST_SCENARIOS.md` | Skenario lintas-disiplin, test script, bukti, dan contoh pencatatan |

## Peran Commissioning Technician
Commissioning Technician membantu persiapan, verifikasi kesiapan, observasi, pencatatan data, pengumpulan bukti, identifikasi deficiency, dan retest sesuai penugasan. Teknisi tidak otomatis berwenang melakukan switching, energization, perubahan setting proteksi, bypass, forcing, trip, atau simulasi kegagalan.

## Batas Keselamatan yang Wajib Dipahami
Contoh skenario dalam paket ini bersifat **konseptual untuk pembelajaran**, bukan instruksi operasi. Jangan melakukan injeksi kegagalan, pemutusan utilitas, transfer generator/ATS/STS, UPS bypass, aktivasi fire alarm/suppression, simulasi kebocoran, atau shutdown hanya berdasarkan modul ini. Pelaksanaan hanya boleh dilakukan melalui skenario formal yang disetujui, izin dan risk assessment yang berlaku, persetujuan pihak berwenang/owner, personel kompeten, serta prosedur proyek dan OEM.

## Prinsip Bukti IST
Setiap hasil perlu ditelusuri terhadap:
- nomor skenario dan revisi prosedur;
- tanggal, waktu, lokasi, sistem dan batas uji;
- kondisi awal dan prasyarat;
- expected response dan actual response;
- data aktual, alarm/event, trend, status, feedback, serta kronologi;
- instrumen dan status kalibrasinya bila digunakan;
- saksi/pihak yang menyetujui;
- deficiency, dampak, tindakan, retest, dan status akhir.

## Cara Menggunakan
Pelajari README ini, lalu baca modul per disiplin dan modul skenario terintegrasi. Gunakan checklist dan contoh sebagai bahan belajar. Sesuaikan seluruh pekerjaan nyata dengan dokumen proyek yang disetujui.
