# Controls & Instrumentation — Instrument and Signal Reference

## 1. Common field devices

| Device | Fungsi | Contoh parameter |
|---|---|---|
| Temperature sensor / transmitter | Mengukur temperatur | °C |
| Pressure transmitter | Mengukur tekanan | bar, kPa, psi sesuai proyek |
| Differential pressure transmitter | Mengukur beda tekanan | Pa, kPa |
| Flow meter / transmitter | Mengukur flow | L/s, m³/h |
| Level transmitter | Mengukur level | %, mm, m |
| Humidity sensor | Mengukur kelembapan relatif | %RH |
| Current transformer (CT) | Menyediakan representasi arus untuk metering/protection | A ratio sesuai desain |
| Voltage transformer (VT/PT) | Menyediakan representasi tegangan | Ratio sesuai desain |
| Limit switch | Memberi status posisi | DI/status |
| Actuator | Menggerakkan valve/damper | Open/close/modulating |
| Power meter | Mengukur parameter listrik | V, A, kW, kWh, PF, frequency |

## 2. I/O overview

- DI (Digital Input): status dua keadaan, misalnya run/trip atau open/closed.
- DO (Digital Output): perintah diskrit, misalnya enable/command, sesuai desain.
- AI (Analog Input): nilai kontinu dari sensor/transmitter.
- AO (Analog Output): perintah analog ke perangkat, misalnya modulating actuator.

Point type, signal, scaling, unit, fail state, dan controller mapping harus diverifikasi pada dokumen proyek.

## 3. 4–20 mA scaling concept

Untuk transmitter linear:
`Engineering Value = LRV + [(mA - 4) / 16] × (URV - LRV)`

Contoh pembelajaran:
- LRV = 0 bar
- URV = 10 bar
- Signal = 12 mA
- Engineering value = 5 bar

Contoh ini hanya ilustrasi matematika. Range aktual, live-zero behavior, fault current, scaling, damping, dan alarm limits harus mengikuti datasheet serta konfigurasi yang disetujui.

## 4. Point-to-point traceability

`Field Device → Cable / Terminal → I/O Channel → Controller Point → BMS/EPMS Database → Graphic / Alarm / Trend`

Periksa konsistensi:
- Tag dan description.
- Signal type dan electrical characteristics.
- Range, unit, scaling.
- Normal state dan fail state.
- Alarm mapping dan priority.
- Trend configuration.
- Timestamp dan source of time.

## 5. Controls verification record — fields

| Field | Value |
|---|---|
| Point tag | |
| System / equipment | |
| Device type | |
| I/O type | DI / DO / AI / AO |
| Signal / protocol | |
| Range and unit | |
| Source document and revision | |
| Approved test procedure | |
| Expected behavior | |
| Actual observation / value | |
| BMS/EPMS indication | |
| Alarm/trend evidence reference | |
| Instrument ID (if applicable) | |
| Result / deficiency reference | |

## 6. Safety and production-system boundary

- Jangan melakukan force, override, bypass, write command, setpoint change, controller download, atau failure simulation pada sistem produksi tanpa written authorization dan approved procedure.
- Jangan menghubungkan laptop/adaptor ke OT network tanpa persetujuan dan pengendalian keamanan proyek.
- Gunakan simulator atau isolated lab untuk latihan protocol dan control logic.
- Pastikan setiap perubahan konfigurasi memiliki approval, backup/rollback plan, dan change record bila diwajibkan proyek.
