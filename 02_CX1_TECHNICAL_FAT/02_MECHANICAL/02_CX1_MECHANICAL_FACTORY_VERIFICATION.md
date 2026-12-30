[02_CX1_MECHANICAL_FACTORY_VERIFICATION.md](https://github.com/user-attachments/files/36990165/02_CX1_MECHANICAL_FACTORY_VERIFICATION.md)
# Cx1 — MECHANICAL FACTORY VERIFICATION / FAT
## Materi Teknis Factory Verification untuk Peralatan Mechanical Data Center

> Materi ini adalah referensi pembelajaran, bukan prosedur FAT atau instruksi startup. Metode, scope, test condition, acceptance criteria, dan witness point harus mengikuti dokumen proyek dan OEM yang disetujui.

## 1. Tujuan Pembelajaran

Peserta diharapkan mampu:
- Memahami fungsi dan prinsip kerja peralatan Mechanical data center.
- Mengenali komponen utama chiller, CRAH/CRAC, cooling tower, pump, heat exchanger, dan AHU.
- Memahami dokumen dan pengujian pabrik yang mungkin relevan.
- Membedakan inspection, functional test, dan performance test.
- Mengetahui hal yang perlu diamati dan dicatat saat FAT.
- Memahami batas FAT dan kebutuhan verifikasi setelah instalasi di site.

## 2. Peran Mechanical Cooling dalam Data Center

Peralatan Mechanical mengeluarkan panas dari ruang IT dan menjaga kondisi lingkungan sesuai design requirements. Arsitektur dapat berupa chilled-water, direct expansion (DX), air-cooled, water-cooled, atau konfigurasi lain.

```text
IT EQUIPMENT HEAT
       |
       v
ROOM AIR / COOLING UNIT
       |
       +---- DX SYSTEM → REFRIGERATION CIRCUIT → HEAT REJECTION
       |
       +---- CHILLED WATER COIL
                    |
                    v
              CHILLED WATER LOOP
                    |
                    v
                  CHILLER
                    |
                    v
          HEAT REJECTION SYSTEM
       (air-cooled or condenser-water)
```

Diagram hanya konseptual. Konfigurasi aktual harus dibaca dari mechanical flow diagram, P&ID, equipment schedule, dan approved design.

## 3. Dokumen Sebelum FAT

| Dokumen | Kegunaan |
|---|---|
| Equipment datasheet | Rating, capacity, design condition, electrical data |
| Approved vendor submittal | Konfigurasi peralatan yang disetujui |
| GA drawing | Dimensi, arrangement, connection points |
| P&ID / flow diagram | Jalur fluida dan interface |
| Wiring/control diagram | Power, control, sensor, actuator interface |
| Sequence of Operation | Fungsi dan urutan kontrol |
| FAT procedure | Scope, metode, expected result |
| ITP | Witness/hold/review points |
| OEM manuals | Batas operasi dan instruksi pabrik |
| Factory performance report | Bukti hasil pengujian kinerja jika disyaratkan |

Periksa model, serial number, capacity/rating, design conditions, refrigerant atau fluid type bila relevan, connection sizes, electrical requirements, dan revisi dokumen.

---

# 4. CHILLER

## 4.1 Fungsi

Chiller menghasilkan chilled water atau fluida dingin yang digunakan untuk menyerap panas dari cooling coils. Pada sistem water-cooled, panas dibuang melalui condenser water loop dan cooling tower atau heat rejection equipment lain. Pada air-cooled chiller, panas dibuang ke udara sekitar melalui coil dan fan.

## 4.2 Prinsip refrigeration cycle

```text
        HEAT ABSORBED
             |
             v
       [ EVAPORATOR ]
             |
             v
        [ COMPRESSOR ]
             |
             v
        [ CONDENSER ]
             |
             v
     [ EXPANSION DEVICE ]
             |
             +--------> kembali ke EVAPORATOR
```

Diagram menunjukkan siklus kompresi uap secara sederhana. Jenis chiller, refrigerant, kompresor, dan konfigurasi aktual dapat berbeda.

## 4.3 Komponen utama

- Compressor.
- Evaporator.
- Condenser.
- Expansion device.
- Refrigerant circuit.
- Oil system sesuai tipe compressor.
- Control panel/controller.
- Sensors and transmitters.
- Safety/protection devices.
- Fans pada air-cooled type atau interface condenser-water pada water-cooled type.

## 4.4 FAT focus

**Visual/document review**
- Model, serial number, capacity, refrigerant type.
- Compressor type dan arrangement.
- Evaporator/condenser configuration.
- Nozzle/connection locations.
- Control panel and electrical data.
- Insulation, casing, access panels.
- Accessories dan protective devices.
- Approved drawings dan documentation.

**Factory tests sesuai scope**
- Pressure/leak-related factory checks pada refrigerant circuit.
- Electrical checks.
- Control panel functional checks.
- Sensor/indication verification.
- Safety/alarm function checks.
- Performance test pada design/test conditions jika disyaratkan.
- Sound/vibration atau special tests bila tercantum dalam spesifikasi.

Test refrigerant circuit harus dilakukan oleh personel dan fasilitas yang memenuhi persyaratan OEM serta regulasi yang berlaku. Tidak semua test dilakukan atau disaksikan oleh Commissioning Technician.

## 4.5 Data yang perlu dicatat

- Chiller tag/model/serial.
- Rated capacity dan design conditions dari datasheet.
- Test condition yang digunakan.
- Refrigerant designation bila relevan.
- Test report reference.
- Expected vs actual result.
- Alarm/functional test results.
- Deficiency dan disposition.

FAT tidak membuktikan site chilled-water piping, condenser-water piping, water quality, pump integration, heat rejection, airflow, atau BMS interface sudah benar.

---

# 5. CRAH DAN CRAC

## 5.1 Perbedaan umum

**CRAH (Computer Room Air Handler):** umumnya menggunakan chilled-water coil untuk mendinginkan udara.

**CRAC (Computer Room Air Conditioner):** istilah yang sering digunakan untuk unit precision cooling berbasis DX/refrigeration, walaupun penamaan produk vendor dapat bervariasi.

Selalu gunakan datasheet dan model vendor untuk menentukan konfigurasi sebenarnya.

## 5.2 Komponen CRAH

- Fan/blower.
- Chilled-water coil.
- Filter.
- Drain pan.
- Control panel.
- Temperature/humidity sensors.
- Valve/actuator interface.
- Differential pressure or filter monitoring, bila tersedia.

## 5.3 Komponen CRAC

- Compressor atau refrigeration module.
- Evaporator coil.
- Condenser atau remote heat rejection interface.
- Expansion device.
- Fan.
- Filter.
- Condensate management.
- Controller and sensors.

## 5.4 FAT focus

- Unit dimensions, model, capacity, airflow rating.
- Fan and motor details.
- Coil construction and connection arrangement.
- Filter arrangement.
- Drain pan and condensate connection.
- Electrical/control panel.
- Sensors and alarm points.
- Fan operation and speed control, jika termasuk scope.
- Valve/actuator or refrigeration control response.
- Factory performance test report pada kondisi yang ditetapkan.
- Communication interface verification.

FAT unit tidak membuktikan room airflow distribution, containment performance, raised-floor pressure, duct connection, site chilled-water flow, atau thermal performance ruang data center.

---

# 6. COOLING TOWER

## 6.1 Fungsi

Cooling tower membuang panas dari condenser-water loop ke atmosfer, umumnya melalui kontak antara air dan aliran udara. Tipe dan prinsip perpindahan panas bergantung pada desain tower.

## 6.2 Komponen utama

- Casing/structure.
- Fan and motor.
- Fill media.
- Drift eliminator.
- Water distribution system.
- Basin.
- Louvers.
- Gearbox/drive jika digunakan.
- Vibration switch/sensor.
- Level and water treatment interfaces.

## 6.3 FAT focus

- Construction/materials.
- Dimensions and arrangement.
- Fan, motor, gearbox and drive data.
- Fill and drift eliminator documentation.
- Water distribution components.
- Basin and connection points.
- Vibration protection/interface.
- Factory motor/fan functional checks.
- Performance documentation jika factory test disyaratkan.

Banyak cooling tower diuji performanya melalui prosedur khusus atau di site karena kondisi instalasi dan lingkungan memengaruhi hasil. Ikuti spesifikasi dan prosedur yang berlaku.

---

# 7. PUMP PACKAGES

## 7.1 Fungsi

Pump memindahkan fluida melalui sistem. Dalam data center, pump dapat digunakan pada chilled-water loop, condenser-water loop, domestic water, drainage, dan sistem lain.

## 7.2 Komponen

- Casing.
- Impeller.
- Shaft.
- Bearings.
- Mechanical seal/packing.
- Coupling.
- Motor.
- Baseplate.
- Guards.
- Instrument connections.
- VFD/control interface jika disediakan.

## 7.3 FAT focus

- Pump type, model, rated flow/head data.
- Motor nameplate and electrical data.
- Material of construction.
- Seal and bearing details.
- Connection size and orientation.
- Baseplate and coupling arrangement.
- Factory hydrostatic/casing test records jika dipersyaratkan.
- Performance test (flow/head/efficiency/power) sesuai test standard dan scope.
- Vibration/noise records bila disyaratkan.
- Motor functional/electrical test documentation.
- Accessories and instrumentation.

Jangan menyimpulkan performa pump hanya dari motor dapat berputar. Performance harus dinilai berdasarkan test curve, test condition, toleransi, dan standar yang disetujui.

## 7.4 Duty/standby package

FAT package dapat memverifikasi control panel, lead/lag logic, alarm, dan interface bila termasuk scope. Namun konfigurasi lapangan, piping arrangement, valve positions, system flow, dan integrasi BMS perlu diverifikasi pada tahap berikutnya.

---

# 8. HEAT EXCHANGER

## 8.1 Fungsi

Heat exchanger memindahkan panas antara dua fluida tanpa harus mencampurkan kedua fluida tersebut. Tipe umum mencakup plate heat exchanger dan shell-and-tube.

## 8.2 Komponen

- Heat transfer plates atau tube bundle.
- Frame/shell.
- Gaskets, bila digunakan.
- Nozzles.
- Connections.
- Supports.
- Instrument ports.

## 8.3 FAT focus

- Type, model, design duty, design pressure/temperature.
- Material and construction.
- Connection size and orientation.
- Pressure test documentation sesuai tipe dan standar.
- Leakage/quality documentation.
- Thermal performance calculations/test report bila dipersyaratkan.
- Manufacturer documentation and maintenance access information.

Jangan menentukan tekanan uji atau acceptance limit sendiri. Periksa design code, nameplate, OEM procedure, dan project specification.

---

# 9. AIR HANDLING UNIT (AHU) DAN PRECISION COOLING

AHU dapat terdiri dari fan, filter, coil, dampers, casing, sensors, actuator, dan control panel. Precision cooling unit dirancang untuk kontrol lingkungan yang lebih ketat sesuai kebutuhan ruang.

FAT focus:
- Casing and panel construction.
- Fan/motor.
- Filter arrangement.
- Coil data.
- Damper/actuator.
- Sensor/control panel.
- Access and maintenance arrangement.
- Airflow/performance documentation jika disyaratkan.
- Noise/vibration records bila termasuk scope.
- Alarm and communication interface.

---

# 10. INSTRUMENTATION DAN CONTROL INTERFACE MECHANICAL

Peralatan Mechanical dapat memiliki:
- Temperature sensors.
- Pressure transmitters.
- Differential pressure sensors.
- Flow meters/switches.
- Level switches/transmitters.
- Valve actuators.
- Damper actuators.
- Vibration sensors.
- Controller and communication ports.

FAT dapat memverifikasi keberadaan, tipe, range, interface, indication, dan fungsi yang termasuk scope. Kalibrasi atau simulasi sinyal harus mengikuti prosedur yang disetujui dan traceability alat ukur.

---

## 11. FAT vs SITE VERIFICATION

| Topik | FAT | Verifikasi di site |
|---|---|---|
| Chiller construction | Konstruksi dan dokumen pabrik | Kondisi setelah transportasi, placement, connection |
| Chiller performance | Factory condition jika disyaratkan | Performance dalam sistem terpasang sesuai prosedur |
| CRAH/CRAC | Unit construction dan fungsi pabrik | Airflow, piping/refrigerant, drainage, controls di site |
| Pump | Factory curve/test | Alignment, piping, system flow dan operation di site |
| Cooling tower | Construction dan factory records | Structure, piping, water distribution, site operation |
| Heat exchanger | Construction/pressure documentation | Piping, flushing, leak test, system performance |
| BMS interface | Interface/point demonstration sesuai scope | Point-to-point dan integrated sequence di site |

## 12. Contoh FAT Observation Record

**Learning example only.**

| Field | Isi |
|---|---|
| Equipment | CH-01 |
| Test item | Factory visual inspection |
| Reference | Approved submittal dan FAT procedure revision |
| Expected | Sesuai approved GA dan datasheet |
| Actual | Catat kondisi aktual |
| Evidence | Foto/inspection sheet yang diizinkan |
| Status | Sesuai status proyek |
| Remarks | Deficiency reference jika ada |

Contoh deficiency:
> Pada pemeriksaan factory package CH-01, identifikasi salah satu connection point tidak konsisten dengan approved GA drawing revisi yang digunakan. Lokasi dan bukti dicatat pada inspection record. Mohon vendor dan engineering melakukan verifikasi terhadap dokumen yang berlaku sebelum disposition ditetapkan.

## 13. Safety

Potensi bahaya:
- Rotating fan, pump, compressor, dan coupling.
- Pressurized fluid/refrigerant.
- Hot surfaces.
- Chemical/refrigerant exposure.
- Noise and vibration.
- Electrical hazards.
- Stored pressure/energy.

Prinsip:
- Jangan melepas guard saat peralatan beroperasi.
- Jangan membuka sistem refrigerant atau pressure boundary.
- Jangan melakukan pressure test atau startup tanpa prosedur dan personel berwenang.
- Ikuti SDS, OEM manual, permit, risk assessment, dan PPE.
- Hentikan dan eskalasi bila kondisi tidak aman.

## 14. Checklist Pembelajaran FAT Mechanical

- [ ] Equipment model/tag/serial cocok.
- [ ] Datasheet dan approved submittal tersedia.
- [ ] GA dan connection arrangement diperiksa.
- [ ] FAT procedure/ITP disetujui.
- [ ] Component and accessory inspection tercatat.
- [ ] Test conditions diketahui.
- [ ] Factory test records tersedia sesuai scope.
- [ ] Expected/actual results tercatat.
- [ ] Deficiency dicatat dan diberi referensi.
- [ ] Retest/follow-up ditelusuri.
- [ ] Final report dan disposition direview.

## 15. Latihan Soal

1. Apa perbedaan fungsi chiller dan CRAH?
2. Jelaskan secara sederhana siklus refrigeration.
3. Apa perbedaan umum CRAH dan CRAC?
4. Mengapa pump performance tidak dapat disimpulkan hanya dari motor yang berputar?
5. Sebutkan komponen utama cooling tower.
6. Apa perbedaan FAT chiller dengan verifikasi chiller setelah instalasi?
7. Mengapa acceptance criteria tekanan harus mengacu pada dokumen yang disetujui?
8. Apa risiko utama saat pengujian rotating equipment?

### Kunci jawaban ringkas

1. Chiller menghasilkan chilled water; CRAH menggunakan chilled water coil untuk mendinginkan udara.
2. Evaporator menyerap panas, compressor menaikkan tekanan/temperatur refrigerant, condenser membuang panas, expansion device menurunkan tekanan.
3. CRAH umumnya chilled-water; CRAC sering DX, tetapi konfigurasi harus dikonfirmasi dari OEM.
4. Flow/head/performance harus dibandingkan dengan curve dan test conditions.
5. Casing, fan, motor/drive, fill, drift eliminator, water distribution, basin.
6. FAT memeriksa unit di pabrik; site verification mencakup kondisi transportasi, instalasi, koneksi, dan integrasi.
7. Tekanan uji tergantung desain, material, code, OEM, dan prosedur.
8. Entanglement, pinch points, rotating parts, vibration, dan stored energy.

## 16. Glosarium

| Istilah | Penjelasan |
|---|---|
| Chiller | Mesin pendingin fluida |
| CRAH | Computer Room Air Handler |
| CRAC | Computer Room Air Conditioner |
| AHU | Air Handling Unit |
| DX | Direct Expansion |
| Evaporator | Komponen penyerap panas refrigerant |
| Condenser | Komponen pembuang panas refrigerant |
| Compressor | Menaikkan tekanan refrigerant |
| Expansion device | Mengatur ekspansi/penurunan tekanan refrigerant |
| Cooling tower | Peralatan pembuang panas ke atmosfer |
| Heat exchanger | Penukar panas |
| Pump head | Besaran energi per satuan berat fluida yang diberikan pump |
| Flow rate | Laju aliran fluida |
| FAT | Factory Acceptance Test |
| OEM | Original Equipment Manufacturer |

## 17. Referensi

Gunakan approved project documents, OEM manuals, factory test procedure, dan standar yang diadopsi proyek. Referensi dapat mencakup standar pengujian chiller, pump, cooling tower, heat exchanger, HVAC equipment, dan refrigerant safety yang relevan. Pastikan edisi dan applicability melalui project standards register.
