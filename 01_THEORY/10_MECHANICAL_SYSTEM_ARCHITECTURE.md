[10_MECHANICAL_SYSTEM_ARCHITECTURE.md](https://github.com/user-attachments/files/36972477/10_MECHANICAL_SYSTEM_ARCHITECTURE.md)
# MODULE 10 — MECHANICAL SYSTEM ARCHITECTURE FOR DATA CENTERS

> **Kategori:** Data Center Commissioning — Theory  
> **Disiplin:** Mechanical / HVAC / Cooling  
> **Level:** Fundamental hingga intermediate  
> **Tujuan:** Memahami prinsip perpindahan panas, arsitektur pendinginan Data Center, komponen HVAC utama, aliran udara dan chilled water, kontrol, redundansi, serta pemeriksaan yang relevan bagi Commissioning Technician.

---

## 1. Tujuan Pembelajaran

Setelah mempelajari modul ini, Anda diharapkan mampu:

1. Menjelaskan mengapa Data Center membutuhkan sistem pendinginan.
2. Memahami konsep dasar heat, temperature, heat transfer, sensible heat, dan latent heat.
3. Menjelaskan alur pembuangan panas dari IT rack menuju lingkungan luar.
4. Membedakan fungsi CRAC dan CRAH.
5. Memahami fungsi chiller, chilled water pump, cooling tower, heat exchanger, dan cooling distribution.
6. Memahami konsep air-cooled dan water-cooled chiller.
7. Mengenali prinsip vapor-compression refrigeration cycle.
8. Memahami supply air, return air, hot aisle, cold aisle, dan containment.
9. Memahami konsep kontrol, sensor, actuator, dan Sequence of Operation.
10. Memahami interface Mechanical dengan Electrical, Plumbing, BMS, EPMS, dan Fire/Life Safety.
11. Mengenali pemeriksaan Commissioning pada sistem Mechanical tanpa mengabaikan batas kewenangan dan keselamatan.

> **Catatan:** Konfigurasi Mechanical berbeda antar Data Center. Tidak semua fasilitas menggunakan chiller, cooling tower, CRAH, raised floor, atau liquid cooling. Arsitektur aktual harus dipahami dari dokumen proyek.

---

## 2. Mengapa Data Center Membutuhkan Cooling System?

Server, storage, network switch, dan perangkat IT lainnya menggunakan energi listrik untuk bekerja. Sebagian besar energi listrik yang dikonsumsi perangkat IT pada akhirnya berubah menjadi panas.

Jika panas tidak dibuang secara memadai:
- Temperatur equipment meningkat.
- Perangkat dapat menurunkan performa atau melakukan thermal throttling.
- Alarm temperatur dapat muncul.
- Perangkat dapat shutdown untuk perlindungan.
- Keandalan dan umur equipment dapat terpengaruh.

Sistem pendinginan harus mengelola panas dan menjaga kondisi lingkungan sesuai persyaratan desain serta rekomendasi equipment.

**Tujuan cooling system bukan sekadar membuat ruangan dingin.** Tujuannya adalah mengendalikan temperatur, kelembapan jika dipersyaratkan, aliran udara atau fluida, kapasitas pendinginan, dan respons sistem terhadap perubahan beban.

---

## 3. Fundamental Thermal: Heat dan Temperature

### 3.1 Heat

Heat adalah energi yang berpindah akibat perbedaan temperatur.

Satuan energi yang umum:
- Joule (J).
- Kilojoule (kJ).

Dalam sistem HVAC, kapasitas pendinginan sering dinyatakan dalam:
- Watt (W).
- Kilowatt (kW).
- British Thermal Unit per hour (BTU/h).
- Ton of Refrigeration (TR).

Konversi yang sering digunakan sebagai referensi:
- 1 kW = 3,412 BTU/h (pendekatan).
- 1 TR ≈ 3.517 kW.

Gunakan satuan dan pembulatan sesuai dokumen proyek.

### 3.2 Temperature

Temperature menggambarkan tingkat panas atau dingin suatu benda/fluida.

Satuan:
- Celsius (°C).
- Kelvin (K).
- Fahrenheit (°F).

Temperature bukan jumlah energi panas. Dua benda dengan temperatur sama dapat memiliki energi termal berbeda karena massa, material, dan kondisi lainnya.

### 3.3 Heat Transfer

Panas berpindah melalui tiga mekanisme utama:

1. **Conduction (konduksi):** perpindahan panas melalui material atau kontak langsung.
2. **Convection (konveksi):** perpindahan panas antara permukaan dan fluida yang bergerak.
3. **Radiation (radiasi):** perpindahan energi melalui gelombang elektromagnetik.

Dalam Data Center, konveksi sangat penting karena udara atau cairan pendingin membawa panas dari equipment menuju sistem pembuangan panas.

### 3.4 Sensible Heat

Sensible heat adalah panas yang menyebabkan perubahan temperatur tanpa perubahan fase.

Contoh:
- Udara masuk ke coil pada temperatur tertentu lalu keluar dengan temperatur lebih rendah.
- Chilled water menyerap panas sehingga temperatur air meningkat.

### 3.5 Latent Heat

Latent heat adalah energi yang terlibat dalam perubahan fase tanpa perubahan temperatur zat selama proses perubahan fase ideal.

Contoh:
- Refrigerant menguap di evaporator.
- Refrigerant mengembun di condenser.

Pada sistem HVAC, pengelolaan latent heat berkaitan dengan perubahan kandungan uap air/kelembapan.

### 3.6 Humidity

Istilah yang umum:
- Relative Humidity (RH): perbandingan tekanan parsial uap air aktual terhadap tekanan uap jenuh pada temperatur yang sama.
- Dew Point: temperatur saat udara mencapai kondisi jenuh dan uap air mulai mengembun ketika didinginkan pada tekanan tetap.
- Humidity Ratio: massa uap air per massa udara kering.

Kelembapan penting karena kondisi terlalu lembap dapat meningkatkan risiko kondensasi, sedangkan kondisi terlalu kering dapat meningkatkan risiko electrostatic discharge dalam kondisi tertentu. Batas yang berlaku harus mengikuti design criteria dan rekomendasi equipment.

---

## 4. Heat Load pada Data Center

Sumber panas di Data Center dapat berasal dari:
- IT equipment.
- UPS losses.
- Transformer losses.
- PDU dan electrical distribution losses.
- Lighting.
- Personel.
- Solar gain dan perpindahan panas melalui envelope.
- Peralatan mekanikal dan pendukung.

Beban panas IT biasanya menjadi komponen besar, tetapi perhitungan total cooling load harus mengikuti engineering design.

### 4.1 IT Load

IT load adalah daya yang digunakan perangkat IT. Dalam banyak kondisi operasional, sebagian besar energi listrik IT berubah menjadi panas di ruang atau sistem yang perlu didinginkan.

### 4.2 Mechanical dan Electrical Losses

Peralatan seperti UPS dan transformer menghasilkan losses. Lokasi panas yang dihasilkan bergantung pada penempatan equipment dan desain ventilasi/pendinginannya.

### 4.3 Mengapa Load Profile Penting?

Beban Data Center dapat berubah:
- Ketika server ditambah atau dikurangi.
- Ketika beban IT berpindah.
- Ketika workload berubah.
- Ketika satu cooling unit tidak tersedia.
- Ketika sistem beroperasi dalam mode pemeliharaan.

Sistem harus dievaluasi pada kondisi operasi yang relevan, bukan hanya kondisi tanpa beban.

---

# BAGIAN A — AIRFLOW MANAGEMENT

## 5. Supply Air dan Return Air

Dalam sistem pendinginan berbasis udara:

- **Supply air:** udara yang dikirim oleh cooling unit menuju area yang membutuhkan pendinginan.
- **Return air:** udara yang kembali dari area tersebut menuju cooling unit untuk mengambil panas atau diproses kembali.

Contoh alur:

```text
COOLING UNIT
     |
     | Supply Air (lebih dingin)
     v
COLD AISLE / IT INTAKE
     |
     v
SERVER / IT EQUIPMENT
     |
     | mengambil panas
     v
HOT AISLE / EXHAUST
     |
     v
RETURN AIR
     |
     v
COOLING UNIT
```

Tujuan airflow management adalah memastikan udara yang telah didinginkan mencapai intake equipment, sementara udara panas dari exhaust tidak kembali bercampur secara tidak terkendali dengan supply air.

## 6. Hot Aisle dan Cold Aisle

### 6.1 Cold Aisle

Area di depan rack, tempat udara dingin disuplai menuju intake server.

### 6.2 Hot Aisle

Area di belakang rack, tempat udara panas keluar dari exhaust server.

### 6.3 Aisle Containment

Containment digunakan untuk memisahkan aliran udara panas dan dingin.

Jenis umum:
- Cold aisle containment.
- Hot aisle containment.

Manfaat potensial:
- Mengurangi pencampuran udara.
- Memperbaiki efisiensi airflow.
- Membantu menjaga temperatur intake rack.
- Mendukung pengelolaan kapasitas pendinginan.

Implementasi harus sesuai layout dan fire/life safety design.

## 7. Raised Floor dan Overhead Air Distribution

### 7.1 Raised Floor

Pada desain tertentu, ruang di bawah raised floor digunakan sebagai plenum supply air atau untuk jalur layanan.

Hal yang dapat diperiksa:
- Kondisi panel dan pedestal.
- Floor tile dan perforated tile.
- Obstruction di bawah lantai.
- Kebersihan plenum.
- Penempatan kabel dan layanan.
- Kesesuaian airflow opening dengan desain.

Tidak semua Data Center menggunakan raised floor.

### 7.2 Overhead Distribution

Pada desain lain, supply dan return air disalurkan melalui duct atau jalur overhead.

Hal yang perlu dipahami:
- Duct routing.
- Damper.
- Diffuser/grille.
- Access panel.
- Insulation.
- Fire/smoke damper jika disyaratkan.

---

# BAGIAN B — CRAC, CRAH, DAN COOLING UNIT

## 8. CRAC — Computer Room Air Conditioner

CRAC adalah unit pengondisi udara untuk ruang komputer. Banyak CRAC menggunakan sistem direct expansion (DX), tetapi konfigurasi produk dapat bervariasi.

Komponen yang dapat ditemukan:
- Compressor.
- Evaporator coil.
- Condenser atau koneksi ke condenser system.
- Expansion device.
- Fan.
- Filter.
- Control panel.
- Sensor.
- Condensate management.

### Prinsip kerja umum

1. Udara panas dari ruang masuk ke unit.
2. Udara melewati filter dan evaporator coil.
3. Refrigerant menyerap panas.
4. Udara yang telah didinginkan dikirim kembali ke ruang.
5. Panas refrigerant dibuang melalui condenser ke media/lingkungan sesuai desain.

## 9. CRAH — Computer Room Air Handler

CRAH umumnya menggunakan chilled water coil untuk mendinginkan udara.

Komponen yang dapat ditemukan:
- Chilled water coil.
- Fan.
- Filter.
- Control valve.
- Actuator.
- Temperature sensor.
- Differential pressure sensor.
- Condensate drain.
- Control panel.

### Prinsip kerja umum

1. Return air masuk ke CRAH.
2. Udara melewati filter dan chilled water coil.
3. Panas berpindah dari udara ke chilled water.
4. Fan mengirim supply air kembali ke ruang IT.
5. Chilled water yang menyerap panas kembali menuju plant untuk didinginkan.

## 10. Perbedaan CRAC dan CRAH

| Aspek | CRAC | CRAH |
|---|---|---|
| Prinsip pendinginan umum | Direct expansion pada banyak konfigurasi | Chilled water coil |
| Media di coil ruang | Refrigerant | Chilled water |
| Kebutuhan plant chilled water | Tidak selalu | Umumnya ya |
| Komponen utama | Kompresor/refrigeration components pada konfigurasi DX | Coil, valve, fan, dan kontrol |
| Konfigurasi | Bergantung model/OEM | Bergantung model/OEM |

Jangan hanya mengandalkan nama CRAC/CRAH. Periksa datasheet dan diagram sistem untuk memastikan teknologi unit yang benar-benar dipasang.

---

# BAGIAN C — CHILLER DAN REFRIGERATION

## 11. Apa Itu Chiller?

Chiller adalah equipment yang memindahkan panas dari chilled water ke sistem pembuangan panas melalui siklus refrigerasi atau teknologi pendinginan lain.

Pada chilled water system, air yang telah didinginkan dialirkan ke cooling coil, misalnya pada CRAH atau AHU.

Komponen utama chiller dapat mencakup:
- Evaporator.
- Compressor.
- Condenser.
- Expansion device.
- Refrigerant circuit.
- Control system.
- Sensors dan protection.
- Oil system pada tipe tertentu.

## 12. Jenis Chiller

### 12.1 Air-Cooled Chiller

Pada air-cooled chiller, panas dari refrigerant dibuang ke udara luar melalui condenser coil dan fan.

Karakteristik umum:
- Tidak memerlukan cooling tower untuk proses condenser water.
- Memerlukan aliran udara yang memadai di sekitar unit.
- Performa dipengaruhi kondisi udara luar.
- Dapat memiliki footprint dan kebutuhan ruang outdoor tertentu.

### 12.2 Water-Cooled Chiller

Pada water-cooled chiller, panas dari refrigerant dipindahkan ke condenser water, lalu dibuang melalui cooling tower atau heat rejection system lain.

Karakteristik umum:
- Menggunakan condenser water loop pada konfigurasi umum.
- Membutuhkan cooling tower atau sistem pembuangan panas terkait.
- Memiliki kebutuhan water treatment.
- Memerlukan koordinasi chiller, pump, cooling tower, valve, dan kontrol.

### 12.3 Perbandingan Umum

| Aspek | Air-Cooled | Water-Cooled |
|---|---|---|
| Media pembuangan panas condenser | Udara | Air condenser water |
| Cooling tower | Umumnya tidak diperlukan | Umumnya digunakan pada konfigurasi cooling tower |
| Water treatment condenser loop | Tidak seperti water-cooled tower loop | Biasanya diperlukan |
| Pengaruh kondisi outdoor | Signifikan | Tetap ada, termasuk wet-bulb untuk cooling tower |
| Kompleksitas plant | Sering lebih sederhana | Biasanya lebih banyak equipment dan loop |

Perbandingan ini bersifat umum. Efisiensi dan kesesuaian harus dinilai dari desain dan data OEM.

## 13. Vapor-Compression Refrigeration Cycle

Banyak chiller dan DX cooling unit menggunakan vapor-compression refrigeration cycle.

Empat proses utama:

1. Evaporation.
2. Compression.
3. Condensation.
4. Expansion.

### 13.1 Evaporator

Refrigerant bertekanan rendah menyerap panas dari media yang didinginkan dan berubah fase menjadi uap pada kondisi operasi yang dirancang.

### 13.2 Compressor

Compressor menaikkan tekanan dan temperatur refrigerant vapor untuk memungkinkan proses pembuangan panas pada condenser.

### 13.3 Condenser

Refrigerant melepaskan panas ke udara atau condenser water dan mengalami kondensasi menjadi cairan.

### 13.4 Expansion Device

Expansion device menurunkan tekanan refrigerant sebelum kembali ke evaporator.

### Diagram Siklus Konseptual

```text
        +------------------+
        |                  v
   COMPRESSOR          CONDENSER
        ^                  |
        |                  v
   EVAPORATOR <------- EXPANSION
        |
        +-- absorbs heat
```

Urutan aliran refrigerant yang lebih jelas:

```text
EVAPORATOR
    |
    v
COMPRESSOR
    |
    v
CONDENSER
    |
    v
EXPANSION DEVICE
    |
    v
EVAPORATOR
```

### Mengapa Siklus Ini Penting?

Commissioning Technician tidak selalu melakukan pekerjaan refrigerasi, tetapi memahami siklus ini membantu mengenali:
- Fungsi evaporator dan condenser.
- Hubungan temperatur dan tekanan refrigerant.
- Penyebab umum alarm tertentu.
- Mengapa airflow atau water flow yang buruk dapat memengaruhi performa.
- Mengapa startup dan troubleshooting harus mengikuti OEM procedure.

Penanganan refrigerant memerlukan personel yang kompeten dan mengikuti regulasi serta prosedur lingkungan dan keselamatan yang berlaku.

---

# BAGIAN D — CHILLED WATER SYSTEM

## 14. Apa Itu Chilled Water?

Chilled water adalah air yang didinginkan oleh chiller dan digunakan sebagai media untuk menyerap panas dari coil atau heat exchanger.

Alur sederhana:

```text
CHILLER
   |
   | Chilled Water Supply
   v
CHW PUMP / DISTRIBUTION
   |
   v
CRAH / AHU / HEAT EXCHANGER
   |
   | absorbs heat
   v
CHILLED WATER RETURN
   |
   v
CHILLER
```

Temperatur supply dan return harus mengikuti design criteria serta operating sequence proyek. Jangan menggunakan angka generik sebagai acceptance criteria.

## 15. Chilled Water Pump

Pump mengalirkan chilled water melalui jaringan pipa.

Hal yang perlu dipahami:
- Flow rate.
- Differential pressure.
- Pump head.
- Pump curve.
- Motor power.
- Suction dan discharge.
- Valve arrangement.
- Strainer.
- VFD jika digunakan.
- Duty/standby configuration jika disediakan.

### Fokus pemeriksaan

- Nameplate dan equipment tag.
- Foundation dan mounting.
- Alignment record.
- Piping support.
- Flexible connector jika digunakan.
- Valve orientation.
- Strainer dan akses.
- Motor dan electrical connection.
- Sensor serta control interface.
- Kebocoran dan kondisi sistem.

### Pump Running Bukan Berarti Flow Sudah Benar

Status RUN hanya menunjukkan status tertentu pada kontrol atau feedback. Untuk menilai kinerja hidraulik, perlu melihat parameter yang relevan seperti flow, pressure, differential pressure, dan kondisi sistem sesuai test procedure.

## 16. Valve dan Control Valve

Jenis valve yang mungkin ditemukan:
- Isolation valve.
- Butterfly valve.
- Ball valve.
- Gate valve.
- Check valve.
- Balancing valve.
- Control valve.
- Pressure independent control valve (PICV) pada aplikasi tertentu.

Control valve mengatur aliran berdasarkan sinyal kontrol atau mekanisme yang dirancang.

Commissioning dapat memeriksa:
- Tag dan ukuran.
- Flow direction.
- Posisi pemasangan.
- Actuator.
- Signal.
- Feedback.
- Stroke/functional response sesuai prosedur.

## 17. Heat Exchanger

Heat exchanger memindahkan panas antara dua fluida tanpa harus mencampurkan keduanya dalam konfigurasi umum.

Contoh:
- Plate heat exchanger.
- Shell-and-tube heat exchanger.

Penggunaan dapat mencakup pemisahan loop, transfer panas, atau liquid cooling interface.

Hal yang diperhatikan:
- Design pressure dan temperature.
- Flow arrangement.
- Connection.
- Differential pressure.
- Temperature approach.
- Cleaning dan maintenance access.
- Leak inspection sesuai prosedur.

---

# BAGIAN E — COOLING TOWER DAN HEAT REJECTION

## 18. Cooling Tower

Cooling tower membuang panas dari condenser water ke lingkungan, umumnya dengan memanfaatkan kontak air dan udara serta proses evaporasi.

Komponen umum:
- Fan.
- Fill.
- Water distribution system.
- Drift eliminator.
- Basin.
- Makeup water connection.
- Blowdown.
- Level control.
- Water treatment connection.
- Vibration switch atau monitoring sesuai desain.

### Fokus pemeriksaan

- Equipment tag dan nameplate.
- Foundation dan support.
- Fan dan motor.
- Guard dan akses keselamatan.
- Water distribution.
- Basin dan drain.
- Makeup dan blowdown.
- Level control.
- Vibration monitoring.
- Water treatment arrangement.
- BMS interface.

Cooling tower dapat menimbulkan risiko biologis, kimia, mekanis, dan bekerja di ketinggian. Pengelolaan kualitas air dan pencegahan Legionella harus mengikuti regulasi serta program water management yang berlaku.

## 19. Condenser Water System

Pada water-cooled chiller, condenser water membawa panas dari condenser menuju cooling tower.

Alur konseptual:

```text
CHILLER CONDENSER
       |
       v
CONDENSER WATER PUMP
       |
       v
COOLING TOWER
       |
       v
RETURN TO CHILLER
```

Konfigurasi pompa, header, bypass, dan jumlah cooling tower bergantung pada desain.

---

# BAGIAN F — AIRFLOW, CONTROL, DAN MONITORING

## 20. Fan dan Air Movement

Fan menggerakkan udara melalui unit atau duct system.

Jenis dapat mencakup:
- Supply fan.
- Return fan.
- Exhaust fan.
- Condenser fan.
- Cooling tower fan.

Hal yang diperhatikan:
- Rotation direction sesuai desain.
- Fan condition.
- Guard.
- Vibration.
- Bearing.
- Motor.
- VFD.
- Airflow.
- Control response.

Pemeriksaan arah rotasi dan pengujian motor harus mengikuti prosedur serta dilakukan oleh personel berwenang.

## 21. Sensor dan Instrumentation

Sensor yang umum pada Mechanical:
- Temperature sensor.
- Humidity sensor.
- Pressure sensor.
- Differential pressure sensor.
- Flow meter.
- Level sensor.
- Leak detection sensor.
- Vibration sensor.

Periksa:
- Tag dan lokasi.
- Range dan unit.
- Wiring atau communication.
- Calibration status jika dipersyaratkan.
- Display/point mapping.
- Response sesuai test procedure.

## 22. Actuator dan Control Valve

Actuator mengubah sinyal kontrol menjadi gerakan mekanis, misalnya membuka atau menutup valve/damper.

Contoh pemeriksaan:
- Tag dan mounting.
- Power supply.
- Control signal.
- Feedback.
- Stroke.
- Fail position jika ditentukan desain.
- Respons terhadap perintah kontrol.

Jangan memaksa actuator atau mengubah fail position tanpa otorisasi.

## 23. BMS dan Sequence of Operation

BMS dapat menerima data dan mengendalikan equipment Mechanical sesuai arsitektur.

Contoh:
- Chiller enable/disable.
- Pump status.
- Valve position.
- Supply air temperature.
- Room temperature.
- Differential pressure.
- Alarm.
- Duty/standby rotation.

Sequence of Operation (SOO) menjelaskan bagaimana sistem seharusnya bekerja dalam kondisi normal, abnormal, standby, atau perubahan beban.

Commissioning harus membandingkan perilaku aktual dengan SOO dan approved test procedure, bukan dengan asumsi pribadi.

---

# BAGIAN G — REDUNDANCY DAN OPERATING MODES

## 24. Redundancy pada Mechanical System

Redundancy dapat diterapkan pada:
- Chiller.
- Pump.
- CRAH/CRAC.
- Cooling tower.
- Power supply ke Mechanical equipment.
- Control system atau sensor tertentu.

Contoh istilah:
- N.
- N+1.
- 2N pada konteks arsitektur tertentu.

Definisi dan penerapannya harus dilihat dari desain proyek. Dua pompa belum tentu membentuk N+1 jika kapasitas, header, power supply, valve, atau kontrol tidak mendukung filosofi tersebut.

## 25. Duty dan Standby

Pada konfigurasi duty/standby:
- Unit duty beroperasi memenuhi kebutuhan.
- Unit standby tersedia untuk mengambil alih sesuai logic dan kondisi yang ditentukan.

Hal yang perlu diverifikasi:
- Apakah standby unit siap?
- Bagaimana kondisi yang memicu pergantian?
- Apakah pergantian otomatis atau manual?
- Bagaimana alarm ditampilkan?
- Apakah unit alternatif mendapat daya?
- Apakah kapasitas sistem yang tersisa memenuhi kebutuhan?

Jawaban harus mengacu pada SOO dan test procedure.

## 26. Free Cooling dan Economizer — Konsep Umum

Beberapa Data Center menggunakan strategi free cooling/economizer untuk memanfaatkan kondisi lingkungan agar kebutuhan energi compressor dapat dikurangi.

Bentuknya dapat berupa:
- Air-side economizer.
- Water-side economizer.
- Integrated economizer.

Kelayakan dan operasinya dipengaruhi iklim, kualitas udara, desain, kontrol, serta batas operasi equipment.

Jangan menganggap free cooling selalu tersedia atau selalu lebih efisien dalam setiap kondisi.

## 27. Liquid Cooling

Pada rack dengan densitas panas tinggi, liquid cooling dapat digunakan.

Konsep umum:
- Direct-to-chip cooling.
- Rear-door heat exchanger.
- Immersion cooling.
- Coolant Distribution Unit (CDU).

Interface yang perlu dipahami:
- Facility water loop.
- Technology cooling loop.
- Supply/return temperature.
- Pressure dan flow.
- Fluid compatibility.
- Leak detection.
- Pump dan heat exchanger.
- Monitoring dan alarm.

Liquid cooling memiliki persyaratan OEM dan desain yang spesifik. Jangan mencampur fluida atau mengubah parameter tanpa persetujuan.

---

## 28. Interface Mechanical dengan Sistem Lain

| Sistem | Interface | Contoh |
|---|---|---|
| Electrical | Power supply | Panel memasok chiller, pump, fan, CRAH |
| Electrical | Backup power | Generator/UPS memasok beban Mechanical tertentu sesuai prioritas |
| Plumbing | Water supply | Makeup water untuk cooling tower |
| Plumbing | Drainage | Condensate dan equipment drain |
| BMS | Monitoring/control | Temperature, pressure, flow, alarm |
| EPMS | Power monitoring | Daya dan status feeder Mechanical |
| Fire Alarm | Cause-and-effect | Shutdown/response HVAC sesuai desain |
| Leak Detection | Alarm | Deteksi kebocoran dekat area kritis |
| IT Load | Heat load | Server menghasilkan panas yang harus dibuang |

Interface ini harus diverifikasi melalui drawing, SOO, point list, alarm matrix, cause-and-effect, dan approved test procedure.

---

## 29. Contoh Skenario: CRAH Tidak Beroperasi

Skenario konseptual:
1. CRAH menunjukkan fault atau berhenti.
2. Controller mendeteksi status abnormal.
3. Alarm dikirim ke BMS.
4. Sistem standby merespons jika dirancang demikian.
5. Kondisi temperatur dan airflow dipantau.
6. Operator menjalankan prosedur respons.

Pertanyaan Commissioning:
- Apakah power supply tersedia?
- Apakah status fault terbaca dengan benar?
- Apakah standby unit menerima perintah?
- Apakah airflow dan chilled water tersedia?
- Apakah control valve merespons?
- Apakah alarm dan trend tampil di BMS?
- Apakah sistem memenuhi design intent pada skenario tersebut?

Pengujian kegagalan harus mengikuti IST/FPT procedure yang disetujui, dengan rencana mitigasi risiko terhadap IT load.

## 30. Contoh Skenario: Chilled Water Flow Rendah

Kemungkinan area investigasi yang dapat dipertimbangkan oleh tim berwenang:
- Pump operating condition.
- Valve position.
- Strainer condition.
- Air trapped pada sistem jika relevan.
- Differential pressure.
- Sensor dan flow meter.
- Control sequence.
- Kondisi chiller dan coil.

Daftar ini bukan instruksi troubleshooting atau pembenaran untuk mengubah sistem. Investigasi harus mengikuti prosedur dan arahan personel yang berwenang.

---

## 31. Peran Commissioning Technician — Mechanical

### Sebelum pekerjaan
- Memahami scope dan equipment.
- Memeriksa drawing, P&ID, layout, dan SOO.
- Memeriksa approved submittal dan OEM manual.
- Memastikan ITP dan prosedur tersedia.
- Memastikan readiness dan safety control.
- Memeriksa alat ukur serta kalibrasinya.

### Saat inspection
- Memeriksa nameplate dan tag.
- Memeriksa foundation, support, dan alignment record.
- Memeriksa piping, valve, insulation, dan drain.
- Memeriksa duct, damper, filter, dan access.
- Memeriksa sensor, actuator, dan wiring.
- Mencatat kondisi aktual dan deficiency.

### Saat testing
- Mengikuti test procedure yang disetujui.
- Memastikan precondition terpenuhi.
- Mencatat flow, pressure, temperature, vibration, atau data lain sesuai lingkup.
- Memverifikasi status dan alarm sesuai prosedur.
- Berkoordinasi dengan Electrical, Controls, OEM, dan Operator.

### Setelah pekerjaan
- Memastikan test sheet lengkap.
- Melampirkan bukti.
- Mencatat deficiency dan retest.
- Menyerahkan hasil untuk review dan approval.
- Mengembalikan area ke kondisi aman sesuai prosedur.

### Batas kewenangan

Commissioning Technician tidak otomatis berwenang:
- Melakukan refrigerant handling.
- Mengubah control logic atau setpoint.
- Mengubah valve arrangement.
- Melakukan startup equipment tanpa otorisasi.
- Membuka sistem bertekanan.
- Melakukan pekerjaan listrik pada motor/panel.
- Menjalankan skenario kegagalan yang berpotensi memengaruhi IT load.

---

## 32. Contoh Checklist Visual Mechanical

Checklist berikut hanya contoh pembelajaran. Gunakan checklist proyek yang disetujui untuk pekerjaan nyata.

| No. | Item | Contoh referensi |
|---:|---|---|
| 1 | Equipment tag dan nameplate | Equipment schedule / submittal |
| 2 | Lokasi dan orientation | GA / mechanical layout |
| 3 | Foundation dan support | Approved drawing / OEM |
| 4 | Access dan maintenance clearance | Specification / layout |
| 5 | Piping connection | P&ID / piping drawing |
| 6 | Valve tag dan flow direction | P&ID / valve schedule |
| 7 | Insulation dan vapor barrier | Specification |
| 8 | Drain dan condensate line | Mechanical/plumbing drawing |
| 9 | Filter dan coil condition | OEM manual |
| 10 | Sensor dan actuator | Control drawing / point list |
| 11 | BMS communication | Point list / SOO |
| 12 | Safety guard dan access | OEM / safety requirement |

---

## 33. Latihan Pemahaman

### A. Pertanyaan

1. Mengapa Data Center membutuhkan cooling system?
2. Apa perbedaan heat dan temperature?
3. Jelaskan conduction, convection, dan radiation.
4. Apa perbedaan sensible heat dan latent heat?
5. Apa fungsi hot aisle dan cold aisle?
6. Apa perbedaan CRAC dan CRAH?
7. Apa fungsi evaporator, compressor, condenser, dan expansion device?
8. Apa perbedaan air-cooled dan water-cooled chiller?
9. Apa fungsi chilled water pump?
10. Mengapa pump running tidak membuktikan flow sudah sesuai?
11. Apa fungsi cooling tower?
12. Apa fungsi control valve dan actuator?
13. Apa peran BMS dalam Mechanical system?
14. Mengapa duty/standby harus diuji berdasarkan SOO?
15. Apa perbedaan air cooling dan liquid cooling secara umum?

### B. Studi Kasus

**Kasus 1 — Temperatur Intake Meningkat**

Temperatur di depan beberapa rack meningkat, sedangkan cooling unit menunjukkan status RUN.

- Mengapa status RUN belum membuktikan cooling performance cukup?
- Apa saja area yang perlu dievaluasi oleh tim?
- Dokumen apa yang perlu ditinjau?

**Kasus 2 — CRAH Fan Berjalan, Flow Air Tidak Sesuai**

Fan CRAH berjalan, tetapi aliran udara tidak memenuhi kriteria pengujian.

- Apa perbedaan status fan dan airflow performance?
- Komponen apa yang mungkin perlu diperiksa?
- Bagaimana hasil harus dicatat?

**Kasus 3 — Chiller Alarm**

Chiller menunjukkan alarm dan BMS menerima notifikasi.

- Dokumen apa yang menjelaskan arti alarm dan sequence respons?
- Apa interface Electrical dan Mechanical yang perlu dipahami?
- Mengapa alarm tidak boleh langsung di-reset tanpa investigasi?

**Kasus 4 — Pump Standby Tidak Mengambil Alih**

Duty pump berhenti, tetapi standby pump tidak berjalan.

- Apa yang perlu ditelusuri pada SOO?
- Bagaimana status power supply, control signal, valve, dan alarm diperiksa?
- Siapa yang harus mengotorisasi tindakan koreksi?

### C. Tugas Praktik

Buat diagram konseptual chilled water system yang memuat:
- Chiller.
- Chilled water supply.
- Pump.
- CRAH/AHU coil.
- Chilled water return.
- Cooling tower atau heat rejection jika sistem water-cooled.
- BMS sensor dan control points.

Tambahkan arah aliran dengan panah dan beri label:

**CONCEPTUAL TRAINING DIAGRAM — NOT FOR CONSTRUCTION**

Jangan mencantumkan temperatur, pressure, flow, atau acceptance criteria sebagai nilai proyek nyata tanpa dokumen pendukung.

---

## 34. Glosarium

| Istilah | Penjelasan |
|---|---|
| HVAC | Heating, Ventilation, and Air Conditioning |
| Heat Load | Beban panas yang harus dikelola sistem |
| Sensible Heat | Panas yang mengubah temperatur |
| Latent Heat | Energi yang terlibat dalam perubahan fase |
| Relative Humidity | Kelembapan relatif |
| Dew Point | Temperatur saat udara mencapai kondisi jenuh |
| CRAC | Computer Room Air Conditioner |
| CRAH | Computer Room Air Handler |
| Chiller | Equipment untuk menghasilkan chilled water |
| Evaporator | Komponen yang menyerap panas refrigerant |
| Compressor | Menaikkan tekanan refrigerant |
| Condenser | Tempat refrigerant melepaskan panas |
| Expansion Device | Menurunkan tekanan refrigerant |
| Chilled Water | Air dingin untuk media pendinginan |
| Condenser Water | Air yang membawa panas dari condenser pada sistem terkait |
| Cooling Tower | Equipment pembuangan panas ke lingkungan |
| Heat Exchanger | Peralatan pemindah panas antarfluida |
| Pump Head | Energi per satuan berat fluida yang diberikan pompa |
| Flow Rate | Laju aliran fluida |
| Differential Pressure | Perbedaan tekanan antara dua titik |
| Hot Aisle | Area sisi exhaust rack |
| Cold Aisle | Area sisi intake rack |
| Containment | Pemisahan aliran udara panas dan dingin |
| CDU | Coolant Distribution Unit |
| BMS | Building Management System |
| SOO | Sequence of Operation |
| VFD | Variable Frequency Drive |

---

## 35. Ringkasan Modul

Poin utama Module 10:

1. Cooling system membuang panas yang dihasilkan IT dan equipment fasilitas.
2. Heat dan temperature adalah konsep berbeda.
3. Panas berpindah melalui conduction, convection, dan radiation.
4. Airflow management membantu mengarahkan supply dan return air.
5. CRAC dan CRAH memiliki prinsip pendinginan umum yang berbeda.
6. Chiller, pump, cooling tower, dan heat exchanger membentuk bagian dari cooling plant sesuai desain.
7. Vapor-compression cycle terdiri dari evaporation, compression, condensation, dan expansion.
8. Chilled water membawa panas dari coil kembali ke plant.
9. Sensor, actuator, valve, fan, dan BMS mendukung kontrol sistem.
10. Redundancy harus dinilai dari keseluruhan jalur, kapasitas, power, kontrol, dan sequence.
11. Commissioning memeriksa equipment sekaligus interface dan respons sistem.
12. Semua pengujian harus mengikuti dokumen dan prosedur proyek yang disetujui.

> **Mindset Commissioning Technician:** “Saya harus memahami bagaimana panas dihasilkan, bagaimana panas diambil dari ruang IT, bagaimana panas dipindahkan melalui udara atau fluida, dan bagaimana sistem membuangnya ke lingkungan.”

---

## 36. Referensi dan Dokumen Acuan

Gunakan edisi dan dokumen yang secara resmi berlaku pada proyek:

- Owner's Project Requirements (OPR).
- Basis of Design (BoD).
- Mechanical Design Criteria.
- HVAC Design Drawings dan Equipment Schedules.
- Chilled Water dan Condenser Water P&ID.
- Airflow/ductwork drawings.
- Sequence of Operation (SOO).
- BMS Point List dan Alarm Matrix.
- Approved Vendor Submittals.
- OEM Installation, Operation, and Maintenance Manuals.
- Approved ITP, pre-commissioning checklist, startup procedure, FPT, dan IST procedure.
- ASHRAE Handbook — HVAC Systems and Equipment serta Fundamentals (edisi yang berlaku).
- ASHRAE thermal guidelines yang diadopsi proyek.
- Applicable mechanical, plumbing, fire, environmental, and safety regulations.

**Catatan akhir:** Modul ini adalah bahan pembelajaran konseptual, bukan prosedur startup, balancing, refrigerant handling, atau pengujian lapangan. Parameter operasi dan acceptance criteria harus mengacu pada dokumen proyek dan instruksi OEM yang berlaku.
