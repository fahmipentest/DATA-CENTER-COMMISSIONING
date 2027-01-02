[01_TESTING_INSTRUMENTS_REGISTER_AND_CONTROL.md](https://github.com/user-attachments/files/37098518/01_TESTING_INSTRUMENTS_REGISTER_AND_CONTROL.md)
# Testing Instruments Register and Control

## 1. Tujuan

Memastikan alat ukur yang digunakan sesuai dengan aktivitas, memiliki identitas yang jelas, dan status kalibrasi/verifikasinya memenuhi persyaratan proyek.

## 2. Contoh alat dan fungsi umum

| Instrument | Fungsi umum | Contoh aplikasi | Catatan batasan |
|---|---|---|---|
| Digital Multimeter (DMM) | Mengukur parameter listrik tertentu | Voltage, resistance, continuity sesuai rating | Pemilihan kategori/rating dan penggunaan harus sesuai kompetensi serta prosedur |
| Clamp Meter | Mengukur arus tanpa membuka rangkaian pada metode yang sesuai | Pemeriksaan arus | Jenis AC/DC dan kemampuan alat harus diverifikasi |
| Insulation Resistance Tester | Mengukur insulation resistance | Pengujian kabel/equipment sesuai prosedur | Test voltage dan isolasi equipment harus ditentukan dokumen/OEM; bukan pekerjaan tanpa otorisasi |
| Earth Resistance Tester | Pengukuran resistansi sistem grounding dengan metode tertentu | Grounding test | Metode dan acceptance criteria mengikuti prosedur proyek |
| Phase Rotation Meter | Mengidentifikasi urutan fasa | Verifikasi phase sequence | Penggunaan pada sistem bertegangan hanya oleh personel berwenang |
| Torque Wrench | Mengaplikasikan torque mekanis terkendali | Sambungan mekanis/terminal bila disyaratkan | Nilai torque wajib dari OEM/approved document |
| Pressure Gauge / Calibrator | Mengukur atau memberikan referensi tekanan | Instrument verification | Range, accuracy, medium, dan calibration status harus sesuai |
| Temperature Calibrator | Memberi simulasi/referensi temperatur | Sensor/transmitter verification | Gunakan metode dan batas yang disetujui |
| Loop Calibrator | Source/measure signal loop | 4–20 mA loop verification | Pastikan loop isolation, wiring, dan izin aktivitas |
| HART Communicator | Komunikasi dengan perangkat HART | Device configuration/diagnostics | Jangan mengubah konfigurasi tanpa otorisasi |
| Network Cable Tester | Pemeriksaan kabel jaringan tertentu | Copper cable verification | Tidak menggantikan network commissioning atau protocol test |
| Protocol Analyzer / Software | Observasi komunikasi | Troubleshooting Modbus/BACnet/IP pada scope yang disetujui | Hindari scan/write/injection pada jaringan produksi tanpa otorisasi |

## 3. Instrument register template

| No. | Instrument ID | Description | Manufacturer/Model | Serial No. | Range | Accuracy | Calibration Due | Certificate Ref. | Status |
|---|---|---|---|---|---|---|---|---|---|
| 1 | | | | | | | | | |

## 4. Pre-use check

- [ ] Instrument sesuai dengan parameter dan range pekerjaan.
- [ ] Instrument ID dan serial number tercatat.
- [ ] Calibration certificate/status valid sesuai aturan proyek.
- [ ] Kondisi fisik dan accessories baik.
- [ ] Leads, probes, hoses, adapters, dan connectors sesuai.
- [ ] Battery/power cukup.
- [ ] Zero/function check dilakukan jika diwajibkan oleh prosedur.
- [ ] Instrument tidak menunjukkan kerusakan.
- [ ] User kompeten dan berwenang.
- [ ] Metode penggunaan dan safety category dipahami.

## 5. Setelah penggunaan

- [ ] Instrument dikembalikan dan disimpan dengan benar.
- [ ] Kerusakan/abnormality dilaporkan.
- [ ] Hasil pengukuran dan instrument ID tercatat.
- [ ] Status instrument diperbarui bila ditemukan masalah.
- [ ] Certificate dan raw data disimpan sesuai document control.

## 6. Traceability hasil

Setiap hasil pengukuran yang relevan idealnya dapat ditelusuri ke:
`Test Record → Instrument ID → Serial Number → Calibration Certificate → Calibration Validity`

## 7. Penting

Jangan menganggap semua alat yang menyala berarti akurat. Jangan menggunakan instrument dengan status kalibrasi tidak jelas untuk hasil acceptance tanpa persetujuan sesuai prosedur proyek. Jangan melakukan pengukuran listrik berbahaya tanpa kompetensi, otorisasi, PPE, dan prosedur yang sesuai.
