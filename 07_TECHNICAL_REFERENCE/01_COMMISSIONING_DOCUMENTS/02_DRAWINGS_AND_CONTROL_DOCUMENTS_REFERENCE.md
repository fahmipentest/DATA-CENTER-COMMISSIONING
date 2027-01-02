[02_DRAWINGS_AND_CONTROL_DOCUMENTS_REFERENCE.md](https://github.com/user-attachments/files/37098488/02_DRAWINGS_AND_CONTROL_DOCUMENTS_REFERENCE.md)
# Drawings and Control Documents Reference

Panduan mengenali dokumen engineering yang sering digunakan dalam commissioning. Simbol, format, dan kedalaman dokumen mengikuti standar serta konvensi proyek.

## 1. Electrical

| Dokumen | Fungsi | Hal yang dipahami Commissioning Technician |
|---|---|---|
| SLD | Gambaran distribusi daya satu garis | Sumber, bus, breaker, transformer, UPS, generator, ATS/STS, PDU/RPP sesuai desain |
| Electrical schematic | Menjelaskan rangkaian kontrol/daya | Komponen, interlock, contact, coil, terminal |
| Wiring / termination diagram | Menunjukkan koneksi kabel dan terminal | Cable ID, core, terminal, polarity, shield/earthing sesuai desain |
| Cable schedule | Daftar kabel dan rute/terminasi | Identitas, asal-tujuan, tipe, ukuran sesuai dokumen |
| Equipment datasheet | Data teknis equipment | Rating dan batas operasi yang disetujui |

## 2. Mechanical and Plumbing

| Dokumen | Fungsi | Hal yang dipahami |
|---|---|---|
| P&ID | Menunjukkan proses, pipa, instrumen, valve, dan koneksi | Flow path, tag, valve, instrument, line number |
| Mechanical schematic | Gambaran hubungan komponen | Equipment, flow, control interface |
| Equipment layout / GA | Lokasi dan dimensi equipment | Access, clearance, orientation, maintenance space |
| Pipe / valve schedule | Data pipa dan valve | Tag, material, size, rating sesuai spesifikasi |
| Equipment datasheet | Persyaratan teknis equipment | Kapasitas dan operating limits sesuai OEM/proyek |

## 3. Controls & Instrumentation

| Dokumen | Fungsi | Hal yang dipahami |
|---|---|---|
| Instrument index | Daftar instrumen | Tag, service, type, range, location |
| I/O list | Daftar titik input/output controller | Point ID, type, signal, panel/controller |
| Loop diagram | Menggambarkan jalur loop instrumen | Field device, junction box, marshalling, controller |
| Control schematic | Rangkaian kontrol | Wiring, terminal, relay, controller interface |
| SOO | Menjelaskan urutan operasi | Mode, permissive, sequence, alarm, response |
| C&E matrix | Menunjukkan hubungan cause dan effect | Input/event dan output/response yang disetujui |
| Alarm matrix | Daftar alarm dan tindakan terkait | Priority, message, condition, response sesuai proyek |
| Network topology | Gambaran konektivitas | Segment, device, switch, protocol, IP/port sesuai desain |

## 4. Membaca tag

Tag seperti `PT-101`, `TT-201`, atau `P-301` hanya contoh ilustratif. Arti huruf dan format tag harus diperiksa pada project legend / tagging standard.

Saat membaca tag:
1. Cari tag pada drawing.
2. Cocokkan dengan instrument index atau equipment schedule.
3. Periksa lokasi dan service.
4. Cocokkan koneksi dengan wiring/loop diagram.
5. Periksa point mapping di I/O list.
6. Telusuri sequence/alarm yang relevan pada SOO dan matrix.

## 5. Traceability

Contoh alur penelusuran satu sensor:

`P&ID → Instrument Index → Loop Diagram → I/O List → Controller Configuration → BMS Graphic / Alarm / Trend → Approved Test Record`

Alur tersebut adalah konsep penelusuran. Dokumen aktual dan urutannya dapat berbeda menurut proyek.

## 6. Pertanyaan saat review

- Apakah tag konsisten di seluruh dokumen?
- Apakah field device dan controller point dapat ditelusuri?
- Apakah signal type dan range dinyatakan?
- Apakah unit engineering dan scaling dijelaskan?
- Apakah alarm, delay, deadband, dan setpoint memiliki sumber persetujuan?
- Apakah network interface dan protocol dinyatakan?
- Apakah SOO dan C&E saling konsisten?
- Apakah revisi dokumen sudah sesuai?
