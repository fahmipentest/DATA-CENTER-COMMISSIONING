# DATA CENTER COMMISSIONING — MASTER GLOSSARY
## Glosarium Istilah, Singkatan, dan Akronim untuk Cx1–Cx5, MEP, serta Controls & Instrumentation (BMS/EPMS)

> **Tujuan:** Menjadi kamus referensi belajar dan kerja untuk memahami singkatan, istilah teknis, dokumen, equipment, pengujian, dan aktivitas commissioning data center.
>
> **Catatan penggunaan:** Arti singkatan dapat berbeda menurut vendor, negara, standar, atau proyek. Gunakan definisi pada project glossary, contract, approved drawings, specifications, Commissioning Plan, ITP, dan dokumen OEM sebagai acuan resmi. Daftar ini merupakan referensi pembelajaran, bukan pengganti dokumen proyek.

---

# DAFTAR ISI

1. General / Umum dan Commissioning
2. Tahapan Commissioning Cx1–Cx5
3. Dokumen, Engineering, Quality dan Testing
4. Electrical / Sistem Kelistrikan
5. Mechanical / HVAC dan Cooling
6. Plumbing / Water Systems
7. Controls & Instrumentation
8. BMS — Building Management System
9. EPMS — Electrical Power Monitoring System
10. Communication, Networking dan OT
11. Data Center Infrastructure dan IT
12. Safety, Permit dan Work Control
13. Satuan, Parameter dan Simbol Teknik
14. Istilah Lapangan yang Sering Digunakan
15. Ringkasan Hafalan Cepat

---

# 1. GENERAL / UMUM DAN COMMISSIONING

| Singkatan / Istilah | Kepanjangan | Arti dan penjelasan sederhana |
|---|---|---|
| Cx | Commissioning | Proses terencana untuk memverifikasi dan mendokumentasikan bahwa fasilitas, sistem, dan equipment memenuhi kebutuhan serta persyaratan proyek. |
| CxA | Commissioning Authority | Pihak/individu yang memimpin atau mengawasi proses commissioning sesuai penugasan proyek. |
| CxP | Commissioning Provider | Organisasi atau penyedia jasa commissioning. Penggunaan istilah CxA/CxP bergantung pada proyek. |
| Cx Lead | Commissioning Lead | Orang yang mengoordinasikan kegiatan commissioning, tim, jadwal, dokumen, dan pelaporan sesuai struktur proyek. |
| Cx Technician | Commissioning Technician | Personel teknis yang melaksanakan atau membantu inspeksi, witnessing, pencatatan, verifikasi, dan dokumentasi sesuai kompetensi serta otorisasi. |
| Cx Engineer | Commissioning Engineer | Engineer yang melakukan koordinasi dan evaluasi teknis commissioning sesuai tanggung jawabnya. |
| Owner | Owner / Client | Pemilik atau pihak pengguna fasilitas yang menetapkan kebutuhan proyek. |
| Contractor | Contractor | Kontraktor yang bertanggung jawab atas pekerjaan sesuai kontrak dan scope-nya. |
| Subcontractor | Subcontractor | Kontraktor spesialis yang bekerja di bawah kontraktor utama atau sesuai kontrak. |
| OEM | Original Equipment Manufacturer | Pabrikan asli equipment. Manual, batas operasi, dan instruksi OEM menjadi referensi penting. |
| Vendor | Vendor / Supplier | Pemasok equipment, produk, software, atau jasa. Vendor dapat berbeda dari OEM. |
| MEP | Mechanical, Electrical and Plumbing | Kelompok sistem mekanikal, elektrikal, dan plumbing pada bangunan/data center. |
| C&I | Controls & Instrumentation | Bidang perangkat instrumentasi, sensor, controller, I/O, komunikasi, dan sistem kontrol. |
| O&M | Operations and Maintenance | Kegiatan operasi dan pemeliharaan fasilitas/equipment. |
| OR | Operational Readiness | Kesiapan fasilitas, sistem, personel, prosedur, dan dokumen untuk memasuki operasi. |
| Handover | Serah terima | Proses penyerahan fasilitas/sistem beserta dokumen, hasil pengujian, pelatihan, dan daftar pekerjaan tersisa. |
| Design Intent | Maksud desain | Penjelasan mengenai bagaimana sistem seharusnya bekerja untuk memenuhi kebutuhan proyek. |
| System Boundary | Batas sistem | Batas fisik/fungsional yang menentukan bagian mana termasuk dalam suatu sistem atau pengujian. |
| Interface | Antarmuka | Titik hubungan atau pertukaran sinyal/data/aksi antara dua equipment atau sistem. |
| Sequence | Urutan kerja | Susunan kondisi dan tindakan yang menentukan bagaimana sistem beroperasi. |
| Scenario | Skenario | Kondisi atau rangkaian kejadian yang digunakan untuk mengevaluasi respons sistem. |
| Witness | Menyaksikan pengujian | Mengamati aktivitas pengujian dan memastikan hasil/evidence dicatat sesuai peran. Witness tidak otomatis berarti pelaksana atau pemberi persetujuan akhir. |
| Hold Point | Titik tahan | Tahap yang tidak boleh dilanjutkan sebelum persetujuan/pelepasan resmi dari pihak berwenang. |
| Witness Point | Titik witness | Titik kegiatan yang mengharuskan pihak tertentu diberi kesempatan hadir menyaksikan sesuai ITP/prosedur. |
| Review | Tinjauan | Pemeriksaan dokumen atau hasil untuk menilai kelengkapan/kesesuaian. |
| Verification | Verifikasi | Pembuktian bahwa sesuatu memenuhi persyaratan tertentu. |
| Validation | Validasi | Pembuktian bahwa hasil/sistem memenuhi kebutuhan atau tujuan penggunaan yang dimaksud. |
| Acceptance | Penerimaan | Keputusan penerimaan berdasarkan persyaratan, bukti, dan otoritas yang ditetapkan proyek. |
| Traceability | Ketertelusuran | Kemampuan menghubungkan requirement, equipment/tag, prosedur, hasil, evidence, dan persetujuan. |

---

# 2. TAHAPAN COMMISSIONING Cx1–Cx5

> Dalam materi pembelajaran ini digunakan pemetaan Cx1–Cx5 berikut. Proyek lain dapat menggunakan penamaan atau pembagian tahap yang berbeda.

| Singkatan | Kepanjangan | Arti dan fokus |
|---|---|---|
| Cx1 | Factory Verification / Factory Acceptance | Verifikasi di pabrik terhadap equipment, konfigurasi, dan hasil pengujian yang dipersyaratkan sebelum pengiriman. |
| FAT | Factory Acceptance Test | Pengujian/pemeriksaan di pabrik sesuai scope dan prosedur yang disepakati. FAT tidak otomatis membuktikan instalasi di site benar. |
| Cx2 | Installation Verification | Pemeriksaan bahwa equipment dan sistem terpasang sesuai approved documents dan persyaratan proyek. |
| Cx3 | Pre-Commissioning & Startup | Pemeriksaan kesiapan sebelum startup serta witnessing aktivitas startup yang dilakukan personel berwenang. |
| Pre-commissioning | Pre-Commissioning | Aktivitas pemeriksaan dan persiapan sebelum equipment/sistem dioperasikan, sesuai prosedur proyek. |
| Startup | Startup | Proses mengawali operasi equipment/sistem sesuai instruksi OEM dan prosedur yang disetujui. |
| Cx4 | Functional Performance Testing | Pengujian fungsi dan performa equipment/sistem terhadap design intent dan acceptance criteria. |
| FPT | Functional Performance Test / Testing | Pengujian untuk membuktikan fungsi/performa equipment atau sistem sesuai persyaratan. |
| Cx5 | Integrated Systems Testing | Pengujian respons beberapa sistem yang saling terhubung dalam skenario terintegrasi. |
| IST | Integrated Systems Test / Testing | Pengujian terintegrasi untuk membuktikan koordinasi dan respons lintas sistem. |
| SAT | Site Acceptance Test | Pengujian/penerimaan di lokasi proyek. Definisi dan penempatannya dalam Cx lifecycle mengikuti kontrak/prosedur proyek. |
| FAT Report | Factory Acceptance Test Report | Catatan hasil FAT, termasuk hasil, penyimpangan, dan tindak lanjut. |
| Test Script | Test Script / Test Procedure | Dokumen yang menjelaskan tujuan, prasyarat, metode, expected result, evidence, dan kriteria pengujian. |
| Retest | Retesting | Pengujian ulang setelah tindakan koreksi dilakukan dan kondisi siap/otorisasi dipastikan. |
| Re-inspection | Re-inspection | Pemeriksaan ulang setelah perbaikan atau penyelesaian deficiency. |
| Integrated Scenario | Integrated Test Scenario | Skenario pengujian yang melibatkan beberapa equipment/sistem dan interface. |

### Lima pertanyaan untuk mengingat Cx1–Cx5

- **Cx1:** Apakah equipment terbukti sesuai persyaratan di factory?
- **Cx2:** Apakah equipment terpasang sesuai dokumen yang disetujui?
- **Cx3:** Apakah seluruh prasyarat siap dan startup telah diotorisasi?
- **Cx4:** Apakah equipment/sistem berfungsi sesuai design intent?
- **Cx5:** Apakah sistem-sistem terkait merespons dengan benar secara terintegrasi?

---

# 3. DOKUMEN, ENGINEERING, QUALITY DAN TESTING

| Singkatan / Istilah | Kepanjangan | Arti dan penjelasan |
|---|---|---|
| OPR | Owner's Project Requirements | Dokumen kebutuhan dan ekspektasi Owner terhadap fasilitas/sistem. |
| BoD / BOD | Basis of Design | Dasar desain, asumsi, kriteria, dan pendekatan engineering yang digunakan. |
| Cx Plan | Commissioning Plan | Dokumen rencana commissioning: scope, peran, jadwal, tahapan, metode, deliverables, dan koordinasi. |
| ITP | Inspection and Test Plan | Rencana inspeksi dan pengujian yang mengidentifikasi tahapan, titik pemeriksaan, tanggung jawab, dan record. |
| IFC | Issued for Construction | Status gambar yang diterbitkan untuk pelaksanaan konstruksi sesuai proses dokumen proyek. |
| Shop Drawing | Shop Drawing | Gambar detail pelaksanaan/instalasi yang disiapkan kontraktor/vendor dan ditinjau sesuai prosedur proyek. |
| As-built Drawing | As-built Drawing | Gambar yang merekam kondisi akhir instalasi setelah perubahan yang disetujui. |
| Redline Drawing | Redline Drawing | Gambar yang diberi tanda perubahan/penyesuaian lapangan untuk proses pembaruan as-built. |
| SLD | Single Line Diagram | Diagram satu garis yang menunjukkan arsitektur distribusi listrik. |
| P&ID | Piping and Instrumentation Diagram | Diagram pipa dan instrumentasi yang menunjukkan equipment, jalur, valve, dan instrument terkait proses. |
| PFD | Process Flow Diagram | Diagram alur proses yang menggambarkan aliran utama dan equipment proses. |
| GA | General Arrangement | Gambar tata letak umum equipment/ruangan. |
| Layout Drawing | Layout Drawing | Gambar tata letak peralatan, ruang, atau jalur instalasi. |
| Datasheet | Equipment / Instrument Datasheet | Lembar data berisi spesifikasi dan karakteristik equipment/instrument. |
| Submittal | Technical Submittal | Dokumen teknis produk yang diajukan untuk review/approval proyek. |
| OEM Manual | Original Equipment Manufacturer Manual | Manual resmi pabrikan mengenai instalasi, operasi, keselamatan, batas, dan pemeliharaan. |
| Method Statement | Method Statement | Dokumen yang menjelaskan metode pelaksanaan pekerjaan. |
| JSA | Job Safety Analysis | Analisis bahaya dan pengendalian risiko untuk suatu pekerjaan. |
| RA | Risk Assessment | Penilaian risiko pekerjaan/aktivitas. |
| RAMS | Risk Assessment and Method Statement | Dokumen yang menggabungkan penilaian risiko dan metode kerja; istilah ini umum pada sejumlah proyek. |
| T&C | Testing and Commissioning | Pengujian dan commissioning. |
| QA | Quality Assurance | Sistem/proses untuk memastikan pekerjaan dilakukan dengan pendekatan yang menjaga mutu. |
| QC | Quality Control | Pemeriksaan/pengendalian mutu terhadap hasil pekerjaan atau produk. |
| QA/QC | Quality Assurance / Quality Control | Fungsi penjaminan dan pengendalian mutu. |
| NCR | Non-Conformance Report | Laporan ketidaksesuaian terhadap persyaratan yang berlaku. |
| CAR | Corrective Action Request | Permintaan tindakan korektif untuk menangani ketidaksesuaian/masalah. Penggunaan istilah mengikuti prosedur proyek. |
| PAR | Preventive Action Request | Permintaan tindakan pencegahan; istilah dan penerapannya bergantung sistem mutu proyek. |
| RFI | Request for Information | Permintaan klarifikasi/informasi teknis terkait dokumen atau pekerjaan. |
| TQ | Technical Query | Pertanyaan/permintaan klarifikasi teknis. |
| MIR | Material Inspection Request / Report | Formulir/rekaman pemeriksaan material; nama lengkap dapat berbeda menurut proyek. |
| WIR | Work Inspection Request | Permintaan inspeksi pekerjaan. |
| IR | Inspection Request / Inspection Record | Permintaan atau rekaman inspeksi; pastikan definisi pada proyek. |
| ITR | Inspection and Test Record | Rekaman hasil inspeksi dan pengujian. |
| Checklist | Checklist | Daftar item pemeriksaan untuk memastikan poin yang ditetapkan diperiksa dan dicatat. |
| Punch List | Punch List | Daftar pekerjaan/deficiency yang belum selesai atau harus ditindaklanjuti. |
| Deficiency | Deficiency | Kondisi atau hasil yang tidak memenuhi persyaratan/harus dikoreksi atau dievaluasi. |
| Snag List | Snag List | Istilah yang sering digunakan untuk daftar kekurangan/pekerjaan tersisa; maknanya dapat mengikuti praktik proyek. |
| T&C Report | Testing and Commissioning Report | Laporan hasil pengujian dan commissioning. |
| O&M Manual | Operations and Maintenance Manual | Panduan operasi dan pemeliharaan equipment/sistem. |
| SOP | Standard Operating Procedure | Prosedur operasi standar. |
| EOP | Emergency Operating Procedure | Prosedur operasi saat kondisi darurat. |
| MOP | Method of Procedure | Dokumen langkah kerja terencana untuk aktivitas tertentu, sering dipakai pada perubahan/operasi fasilitas kritis. |
| SOW | Scope of Work | Ruang lingkup pekerjaan. |
| MOM / MoM | Minutes of Meeting | Notulen rapat. |
| PIC | Person in Charge | Orang yang ditunjuk bertanggung jawab atas suatu tugas/area. |
| RACI | Responsible, Accountable, Consulted, Informed | Matriks pembagian peran: pelaksana, penanggung jawab akhir, pihak yang dikonsultasikan, dan pihak yang diinformasikan. |
| N/A | Not Applicable | Tidak berlaku untuk item tersebut. |
| N/T | Not Tested | Belum diuji. |
| PASS | Pass | Hasil memenuhi acceptance criteria yang berlaku dan didukung evidence. |
| FAIL | Fail | Hasil tidak memenuhi acceptance criteria. |
| HOLD | Hold | Aktivitas/hasil ditahan menunggu klarifikasi, perbaikan, persetujuan, atau prasyarat. |
| TBD | To Be Determined | Belum ditentukan. |
| TBC | To Be Confirmed | Masih harus dikonfirmasi. |
| Rev. | Revision | Nomor/identitas revisi dokumen. |
| Doc. No. | Document Number | Nomor identifikasi dokumen. |

---

# 4. ELECTRICAL / SISTEM KELISTRIKAN

## 4.1 Distribusi dan equipment listrik

| Singkatan / Istilah | Kepanjangan | Arti dan penjelasan |
|---|---|---|
| HV | High Voltage | Tegangan tinggi; batas nominal mengikuti standar dan regulasi yang berlaku. |
| MV | Medium Voltage | Tegangan menengah. |
| LV | Low Voltage | Tegangan rendah. |
| HV/LV | High Voltage / Low Voltage | Sisi tegangan tinggi/rendah dalam sistem tenaga. |
| AC | Alternating Current | Arus bolak-balik. |
| DC | Direct Current | Arus searah. |
| UPS | Uninterruptible Power Supply | Sistem catu daya tanpa jeda yang menyediakan daya cadangan/kondisioning sesuai desain. |
| PDU | Power Distribution Unit | Unit distribusi daya; pada data center dapat merujuk ke unit distribusi daya di ruang IT atau tipe PDU tertentu. |
| RPP | Remote Power Panel | Panel distribusi daya cabang yang memasok rack/area IT. |
| STS | Static Transfer Switch | Perangkat transfer sumber daya menggunakan switching elektronik statis. |
| ATS | Automatic Transfer Switch | Sakelar transfer otomatis antara sumber daya sesuai desain kontrolnya. |
| MTS | Manual Transfer Switch | Sakelar transfer yang dioperasikan secara manual oleh personel berwenang. |
| MDB | Main Distribution Board | Panel distribusi utama tegangan rendah. |
| MSB | Main Switchboard | Switchboard/papan hubung utama. |
| SMDB | Sub-Main Distribution Board | Panel distribusi sub-utama. |
| DB | Distribution Board | Panel distribusi. |
| MCC | Motor Control Center | Panel/kelompok panel untuk pengendalian dan distribusi daya motor. |
| PCC | Power Control Center | Istilah panel pusat kontrol/distribusi daya; arti spesifik perlu diperiksa pada dokumen proyek. |
| VFD | Variable Frequency Drive | Penggerak motor yang mengatur frekuensi/kecepatan motor. |
| VSD | Variable Speed Drive | Istilah umum penggerak kecepatan variabel; sering digunakan untuk fungsi sejenis VFD. |
| ACB | Air Circuit Breaker | Circuit breaker dengan media pemadam busur listrik udara. |
| MCCB | Moulded Case Circuit Breaker | Circuit breaker dalam molded case. |
| MCB | Miniature Circuit Breaker | Circuit breaker untuk proteksi sirkuit sesuai rating dan karakteristiknya. |
| VCB | Vacuum Circuit Breaker | Circuit breaker dengan media pemadam busur listrik vakum. |
| SF6 CB | Sulfur Hexafluoride Circuit Breaker | Circuit breaker yang menggunakan gas SF₆ sebagai media isolasi/pemadam busur pada desain tertentu. |
| RMU | Ring Main Unit | Unit switchgear untuk jaringan distribusi ring, umumnya pada sistem MV. |
| Switchgear | Switchgear | Perangkat switching, proteksi, kontrol, dan isolasi sistem tenaga listrik. |
| Busbar | Busbar | Konduktor utama untuk mengumpulkan dan mendistribusikan daya listrik dalam panel/switchgear. |
| Busway / Busduct | Busway / Busduct | Sistem distribusi daya menggunakan konduktor dalam enclosure/busbar trunking. |
| Transformer | Transformer | Peralatan untuk mengubah level tegangan AC melalui induksi elektromagnetik. |
| TX | Transformer | Singkatan yang sering dipakai pada drawing untuk transformer; ikuti legenda proyek. |
| Generator / GEN | Generator | Mesin pembangkit listrik cadangan/utama sesuai desain. |
| Genset | Generator Set | Gabungan engine dan generator/alternator beserta sistem pendukungnya. |
| Alternator | Alternator | Bagian mesin listrik yang menghasilkan listrik AC pada genset. |
| AVR | Automatic Voltage Regulator | Pengatur tegangan otomatis pada generator/alternator. |
| AMF | Automatic Mains Failure | Fungsi kontrol yang mendeteksi kegagalan sumber utama dan menginisiasi respons genset/transfer sesuai desain. |
| Synchronizing | Synchronizing | Proses menyamakan parameter sumber listrik sebelum operasi paralel, jika sistem dirancang demikian. |
| Capacitor Bank | Capacitor Bank | Kumpulan kapasitor untuk kompensasi daya reaktif/perbaikan faktor daya. |
| APFC | Automatic Power Factor Correction | Sistem koreksi faktor daya otomatis. |
| SPD | Surge Protective Device | Perangkat proteksi terhadap surge/transien tegangan. |
| ATS Controller | Automatic Transfer Switch Controller | Kontroler yang mengelola logika transfer sumber pada ATS. |
| Earthing / Grounding | Earthing / Grounding | Hubungan sistem/peralatan ke bumi untuk keselamatan dan fungsi sistem. |
| Bonding | Equipotential Bonding | Penghubung konduktif untuk mengurangi beda potensial antara bagian logam. |
| PE | Protective Earth | Konduktor proteksi pembumian. |
| N | Neutral | Konduktor netral. |
| L / Line | Line / Live | Konduktor fasa/hidup. |
| EGC | Equipment Grounding Conductor | Konduktor grounding peralatan; istilah banyak digunakan dalam standar Amerika. |
| Earth Bar / Ground Bar | Earth / Ground Bar | Bar konduktor pembumian di panel/ruang. |
| Bus Coupler | Bus Coupler | Perangkat penghubung dua bagian busbar. |
| Interlock | Interlock | Mekanisme logika/mekanis/elektris untuk mencegah urutan atau kondisi operasi yang tidak diizinkan. |
| Protection Relay | Protection Relay | Relay proteksi yang mendeteksi kondisi abnormal dan memerintahkan tindakan proteksi sesuai setting. |
| CT | Current Transformer | Trafo arus untuk pengukuran/proteksi. |
| PT / VT | Potential Transformer / Voltage Transformer | Trafo tegangan untuk pengukuran/proteksi. |
| Metering | Metering | Pengukuran parameter listrik/energi. |
| Power Meter | Power Meter | Alat ukur parameter daya dan energi listrik. |
| Energy Meter | Energy Meter | Meter untuk mengukur konsumsi energi listrik. |

## 4.2 Parameter listrik

| Singkatan / Simbol | Kepanjangan | Arti |
|---|---|---|
| V | Volt / Voltage | Tegangan listrik. |
| A | Ampere / Current | Arus listrik. |
| Hz | Hertz / Frequency | Frekuensi listrik. |
| W | Watt | Daya aktif. |
| kW | Kilowatt | Seribu watt; satuan daya aktif. |
| VA | Volt-Ampere | Daya semu. |
| kVA | Kilovolt-Ampere | Seribu VA; daya semu. |
| var | Volt-Ampere Reactive | Daya reaktif. |
| kVAR | Kilovolt-Ampere Reactive | Seribu var; daya reaktif. |
| kWh | Kilowatt-hour | Energi listrik yang digunakan selama waktu tertentu. |
| PF | Power Factor | Faktor daya; perbandingan daya aktif terhadap daya semu. |
| THD | Total Harmonic Distortion | Ukuran distorsi harmonisa pada tegangan atau arus. |
| RMS | Root Mean Square | Nilai efektif besaran AC. |
| L-L | Line-to-Line | Tegangan antar-fasa. |
| L-N | Line-to-Neutral | Tegangan antara fasa dan netral. |
| 1Φ | Single Phase | Sistem satu fasa. |
| 3Φ | Three Phase | Sistem tiga fasa. |
| I | Current | Simbol arus listrik pada banyak formula/drawing. |
| P | Active Power | Simbol daya aktif pada banyak formula/drawing. |
| Q | Reactive Power | Simbol daya reaktif pada banyak formula/drawing. |
| S | Apparent Power | Simbol daya semu pada banyak formula/drawing. |
| Δ (Delta) | Delta Connection | Konfigurasi sambungan tiga fasa berbentuk delta. |
| Y / Star | Star Connection | Konfigurasi sambungan tiga fasa berbentuk bintang. |
| Dyn11 | Transformer Vector Group | Penanda konfigurasi sambungan lilitan dan pergeseran fasa transformator; interpretasi harus mengikuti nameplate/dokumen OEM. |

## 4.3 Battery dan UPS

| Singkatan / Istilah | Kepanjangan | Arti |
|---|---|---|
| VRLA | Valve-Regulated Lead-Acid | Jenis baterai timbal-asam tertutup dengan katup pengatur tekanan. |
| VLA | Vented Lead-Acid | Baterai timbal-asam berventilasi. |
| SLA | Sealed Lead-Acid | Istilah umum baterai timbal-asam tertutup. |
| AGM | Absorbent Glass Mat | Teknologi baterai VRLA yang elektrolitnya diserap dalam separator glass mat. |
| SoC | State of Charge | Perkiraan tingkat muatan baterai. |
| SoH | State of Health | Indikator kondisi kesehatan baterai dibanding kondisi acuan. |
| DoD | Depth of Discharge | Kedalaman pengosongan baterai. |
| Ah | Ampere-hour | Satuan kapasitas muatan baterai. |
| Battery String | Battery String | Rangkaian baterai yang disusun sesuai desain untuk memperoleh tegangan/kapasitas sistem. |
| Battery Bank | Battery Bank | Kumpulan baterai/string untuk penyimpanan energi. |
| Rectifier | Rectifier | Konverter AC ke DC. |
| Inverter | Inverter | Konverter DC ke AC. |
| Bypass | Bypass | Jalur alternatif untuk mengalirkan daya melewati bagian tertentu UPS/peralatan sesuai desain; pengoperasian harus mengikuti prosedur resmi. |
| Static Bypass | Static Bypass | Jalur bypass UPS berbasis switching statis. |
| Maintenance Bypass | Maintenance Bypass | Jalur bypass untuk memungkinkan pemeliharaan sesuai desain dan prosedur. |
| Autonomy / Runtime | Battery Autonomy | Lama waktu sistem dapat menyuplai beban dari baterai pada kondisi yang ditentukan. |
| Load Bank | Load Bank | Perangkat untuk memberikan beban uji terkontrol pada sumber daya seperti generator/UPS sesuai prosedur. |

---

# 5. MECHANICAL / HVAC DAN COOLING

## 5.1 HVAC dan peralatan pendinginan

| Singkatan / Istilah | Kepanjangan | Arti dan penjelasan |
|---|---|---|
| HVAC | Heating, Ventilation and Air Conditioning | Sistem pemanasan, ventilasi, dan pengkondisian udara. Pada data center fokus utamanya sering pada pendinginan dan pengelolaan udara. |
| AHU | Air Handling Unit | Unit pengolah udara yang dapat mencakup fan, filter, coil, damper, dan komponen lain. |
| CRAH | Computer Room Air Handler | Unit pengolah udara ruang IT yang umumnya menggunakan chilled water coil. |
| CRAC | Computer Room Air Conditioner | Unit pendingin ruang IT yang pada desain tertentu menggunakan refrigerant/direct expansion. |
| PAC | Precision Air Conditioning | Sistem pengkondisian udara presisi untuk ruang dengan kebutuhan kontrol lingkungan ketat. |
| DX | Direct Expansion | Sistem pendinginan di mana refrigerant menguap langsung pada coil pendingin. |
| Chiller | Chiller | Mesin yang menghasilkan chilled water untuk mengambil panas dari sistem pendinginan. |
| CHW | Chilled Water | Air dingin yang digunakan sebagai media pemindah panas pada sistem chilled water. |
| CHWS | Chilled Water Supply | Jalur suplai chilled water menuju beban pendinginan. |
| CHWR | Chilled Water Return | Jalur balik chilled water dari beban pendinginan. |
| CW | Condenser Water | Air pada sisi kondensor chiller, pada sistem yang menggunakan water-cooled chiller. |
| CWS | Condenser Water Supply | Jalur suplai condenser water. |
| CWR | Condenser Water Return | Jalur balik condenser water. |
| CT | Cooling Tower | Menara pendingin untuk membuang panas dari condenser water ke lingkungan. |
| Pump | Pump | Peralatan untuk memindahkan fluida dan menghasilkan aliran/tekanan. |
| CHWP | Chilled Water Pump | Pompa chilled water. |
| CWP | Condenser Water Pump | Pompa condenser water. |
| Primary Pump | Primary Pump | Pompa pada sirkuit primer sistem chilled water. |
| Secondary Pump | Secondary Pump | Pompa pada sirkuit sekunder, jika sistem menggunakan konfigurasi primary-secondary. |
| CDU | Coolant Distribution Unit | Unit distribusi coolant, sering digunakan pada liquid cooling untuk mendistribusikan fluida ke beban IT. |
| CRAH Fan | CRAH Fan | Kipas pada unit CRAH untuk mengalirkan udara. |
| EC Fan | Electronically Commutated Fan | Kipas dengan motor/elektronika penggerak yang dikendalikan secara elektronik. |
| VAV | Variable Air Volume | Sistem yang mengatur volume aliran udara sesuai kebutuhan. |
| CAV | Constant Air Volume | Sistem yang memasok volume udara relatif konstan. |
| Damper | Damper | Perangkat untuk mengatur atau menutup aliran udara dalam duct. |
| Valve | Valve | Perangkat untuk mengatur, mengisolasi, atau mengarahkan aliran fluida. |
| PICV | Pressure Independent Control Valve | Katup kontrol yang dirancang mengatur aliran relatif independen dari variasi tekanan diferensial dalam rentang operasinya. |
| 2-way Valve | Two-way Valve | Katup dengan dua port utama untuk mengatur aliran. |
| 3-way Valve | Three-way Valve | Katup dengan tiga port untuk mengalihkan atau mencampur aliran sesuai desain. |
| Strainer | Strainer | Saringan untuk menangkap partikel pada jalur fluida. |
| Heat Exchanger | Heat Exchanger | Peralatan pemindah panas antara dua fluida tanpa harus mencampur keduanya. |
| HX | Heat Exchanger | Singkatan umum untuk heat exchanger. |
| Coil | Heat Transfer Coil | Komponen perpindahan panas pada AHU/CRAH/CRAC. |
| Filter | Air/Water Filter | Komponen penyaring partikel dari udara atau air. |
| Duct | Ductwork | Saluran distribusi udara. |
| Plenum | Plenum | Ruang/kompartemen distribusi udara. |
| Hot Aisle | Hot Aisle | Lorong sisi belakang rack tempat udara panas dibuang. |
| Cold Aisle | Cold Aisle | Lorong sisi depan rack tempat udara dingin disuplai. |
| Containment | Aisle Containment | Pemisahan fisik hot aisle/cold aisle untuk mengurangi pencampuran udara. |
| Free Cooling | Free Cooling | Strategi pendinginan yang memanfaatkan kondisi lingkungan atau heat exchanger untuk mengurangi penggunaan kompresor, sesuai desain. |
| Economizer | Economizer | Mode/komponen yang memanfaatkan kondisi luar untuk meningkatkan efisiensi pendinginan. |

## 5.2 Siklus refrigerasi dan istilah termodinamika

| Istilah / Singkatan | Arti | Penjelasan sederhana |
|---|---|---|
| Refrigerant | Refrigerant | Fluida kerja yang menyerap dan melepas panas dalam siklus refrigerasi. |
| Compressor | Compressor | Menaikkan tekanan refrigerant dan mendorong sirkulasi dalam siklus. |
| Condenser | Condenser | Melepaskan panas dari refrigerant sehingga refrigerant mengalami kondensasi. |
| Expansion Valve | Expansion Valve | Menurunkan tekanan refrigerant sebelum masuk evaporator. |
| Evaporator | Evaporator | Menyerap panas sehingga refrigerant menguap. |
| DX Cycle | Direct Expansion Cycle | Siklus refrigerasi di mana refrigerant menyerap panas langsung dari udara/ruang melalui evaporator. |
| COP | Coefficient of Performance | Rasio kapasitas pendinginan/pemanasan terhadap input energi, sesuai definisi sistem. |
| EER | Energy Efficiency Ratio | Ukuran efisiensi pendinginan pada kondisi rating tertentu. |
| kW/RT | Kilowatt per Refrigeration Ton | Ukuran input daya per kapasitas pendinginan. |
| RT / TR | Refrigeration Ton / Ton of Refrigeration | Satuan kapasitas pendinginan. |
| Sensible Heat | Panas sensibel | Panas yang mengubah temperatur tanpa perubahan fase. |
| Latent Heat | Panas laten | Panas yang terkait perubahan fase tanpa perubahan temperatur pada proses ideal tertentu. |
| Enthalpy (h) | Entalpi | Besaran termodinamika yang menggambarkan kandungan energi termal sistem pada kondisi tertentu. |
| Entropy (s) | Entropi | Besaran termodinamika yang berkaitan dengan penyebaran energi/irreversibilitas. |
| Density (ρ) | Densitas | Massa per satuan volume. |
| Pressure (P) | Tekanan | Gaya per satuan luas. |
| Temperature (T) | Temperatur | Ukuran keadaan termal. |
| RH | Relative Humidity | Kelembapan relatif udara. |
| Dew Point | Titik Embun | Temperatur saat udara mencapai kondisi jenuh dan uap air mulai mengembun pada tekanan tertentu. |
| DB | Dry Bulb Temperature | Temperatur udara yang diukur dengan sensor biasa tanpa pengaruh langsung pendinginan evaporatif pada sensor. |
| WB | Wet Bulb Temperature | Temperatur yang berkaitan dengan pendinginan evaporatif pada sensor basah. |
| ΔT | Delta T / Temperature Difference | Perbedaan temperatur antara dua titik, misalnya supply dan return. |
| CFM | Cubic Feet per Minute | Satuan laju aliran volumetrik udara. |
| L/s | Litres per Second | Satuan laju aliran volumetrik. |
| GPM | Gallons per Minute | Satuan laju aliran volumetrik dalam gallon per menit; pastikan US atau Imperial. |
| LPM | Litres per Minute | Liter per menit. |
| ACH | Air Changes per Hour | Jumlah pergantian volume udara per jam. |
| ESP | External Static Pressure | Tekanan statis eksternal pada sistem fan/duct sesuai definisi desain. |
| DP / ΔP | Differential Pressure | Perbedaan tekanan antara dua titik. |
| Bypass Factor | Bypass Factor | Parameter yang menggambarkan bagian udara yang tidak mencapai kondisi coil ideal pada proses pendinginan. |

---

# 6. PLUMBING / WATER SYSTEMS

| Singkatan / Istilah | Kepanjangan | Arti dan penjelasan |
|---|---|---|
| Plumbing | Plumbing | Sistem perpipaan untuk distribusi air, drainase, dan layanan fluida bangunan. |
| Potable Water | Potable Water | Air yang memenuhi persyaratan untuk dikonsumsi manusia. |
| Non-Potable Water | Non-Potable Water | Air yang tidak ditujukan untuk konsumsi manusia. |
| Domestic Water | Domestic Water | Sistem air untuk kebutuhan domestik/bangunan. |
| Process Water | Process Water | Air untuk kebutuhan proses tertentu. |
| RO | Reverse Osmosis | Teknologi pemurnian air menggunakan membran dan tekanan. |
| DI Water | Deionized Water | Air yang ion terlarutnya dikurangi melalui proses deionisasi. |
| WTP | Water Treatment Plant | Instalasi pengolahan air. |
| STP | Sewage Treatment Plant | Instalasi pengolahan air limbah domestik/sewage. |
| WWTP | Wastewater Treatment Plant | Instalasi pengolahan air limbah. |
| Tank | Tank / Storage Tank | Tangki penyimpanan air/fluida. |
| Break Tank | Break Tank | Tangki perantara untuk memutus tekanan/menyediakan buffer sesuai desain. |
| Expansion Tank | Expansion Tank | Tangki untuk mengakomodasi perubahan volume fluida akibat perubahan temperatur/tekanan pada sistem tertutup. |
| Sump | Sump | Bak penampung cairan pada titik rendah. |
| Sump Pump | Sump Pump | Pompa untuk membuang air dari sump. |
| Drain | Drainage | Saluran pembuangan air. |
| Floor Drain | Floor Drain | Titik pembuangan air pada lantai. |
| Vent Pipe | Vent Pipe | Pipa ventilasi untuk sistem drainase/plumbing sesuai desain. |
| Overflow | Overflow | Jalur pembuangan kelebihan cairan dari tangki/peralatan. |
| Backflow Preventer | Backflow Preventer | Perangkat untuk mencegah aliran balik yang dapat mencemari suplai air. |
| PRV | Pressure Reducing Valve | Katup untuk menurunkan/mengendalikan tekanan downstream. |
| PSV | Pressure Safety Valve | Katup pengaman tekanan yang melepaskan tekanan saat kondisi tertentu. |
| NRV | Non-Return Valve | Katup satu arah untuk mencegah aliran balik. |
| Check Valve | Check Valve | Katup yang mengizinkan aliran satu arah. |
| Isolation Valve | Isolation Valve | Katup untuk mengisolasi bagian sistem. |
| Balancing Valve | Balancing Valve | Katup untuk membantu pengaturan/pembatasan aliran agar distribusi sesuai desain. |
| Flow Meter | Flow Meter | Alat ukur laju aliran fluida. |
| Level Sensor | Level Sensor | Sensor untuk mendeteksi/mengukur level cairan. |
| Pressure Gauge | Pressure Gauge | Alat ukur tekanan lokal. |
| Water Hammer | Water Hammer | Lonjakan tekanan akibat perubahan kecepatan aliran secara cepat. |
| Flushing | Flushing | Pembilasan sistem perpipaan untuk mengeluarkan kotoran/partikel sesuai prosedur. |
| Hydrostatic Test | Hydrostatic Pressure Test | Pengujian integritas/kebocoran menggunakan media cair dan tekanan sesuai prosedur. |
| Leak Test | Leak Test | Pengujian untuk mendeteksi kebocoran. |
| Water Treatment | Water Treatment | Proses pengolahan air agar memenuhi kualitas yang diperlukan sistem. |
| Chemical Dosing | Chemical Dosing | Penambahan bahan kimia terkontrol ke dalam sistem sesuai program water treatment. |
| TDS | Total Dissolved Solids | Jumlah padatan terlarut dalam air. |
| pH | Potential of Hydrogen | Ukuran keasaman/kebasaan larutan. |
| Conductivity | Electrical Conductivity | Kemampuan air/larutan menghantarkan listrik, berkaitan dengan kandungan ion. |
| Corrosion | Corrosion | Kerusakan material akibat reaksi kimia/elektrokimia dengan lingkungan. |
| Scale | Scale Formation | Endapan mineral pada permukaan/perpipaan. |

---

# 7. CONTROLS & INSTRUMENTATION

## 7.1 Instrumentasi dan perangkat lapangan

| Singkatan / Istilah | Kepanjangan | Arti dan penjelasan |
|---|---|---|
| Instrumentation | Instrumentation | Perangkat dan metode untuk mengukur, memantau, serta membantu mengendalikan variabel proses. |
| Sensor | Sensor | Elemen yang mendeteksi besaran fisik seperti temperatur, tekanan, kelembapan, level, atau aliran. |
| Transducer | Transducer | Perangkat yang mengubah satu bentuk energi/besaran menjadi bentuk lain yang dapat digunakan sistem. |
| Transmitter | Transmitter | Perangkat yang mengubah hasil pengukuran menjadi sinyal keluaran terstandar untuk sistem kontrol/monitoring. |
| Switch | Switch | Perangkat yang berubah status ketika kondisi tertentu tercapai. |
| Actuator | Actuator | Perangkat yang menggerakkan valve, damper, atau mekanisme lain berdasarkan perintah. |
| RTD | Resistance Temperature Detector | Sensor temperatur yang bekerja berdasarkan perubahan resistansi elemen. |
| PT100 | Platinum RTD, 100 ohm at 0°C | Jenis RTD platinum dengan resistansi nominal 100 ohm pada 0°C. |
| Thermocouple | Thermocouple | Sensor temperatur yang menghasilkan tegangan kecil akibat perbedaan temperatur pada sambungan logam berbeda. |
| TC | Thermocouple | Singkatan thermocouple; pastikan konteks karena TC dapat memiliki arti lain. |
| RH Sensor | Relative Humidity Sensor | Sensor kelembapan relatif. |
| DP Sensor | Differential Pressure Sensor | Sensor perbedaan tekanan. |
| Pressure Transmitter | Pressure Transmitter | Transmitter pengukuran tekanan. |
| Flow Transmitter | Flow Transmitter | Transmitter pengukuran aliran. |
| Level Transmitter | Level Transmitter | Transmitter pengukuran level. |
| Proximity Sensor | Proximity Sensor | Sensor pendeteksi keberadaan/kedekatan objek tanpa kontak langsung. |
| Limit Switch | Limit Switch | Sakelar yang berubah status saat mekanisme mencapai posisi tertentu. |
| Float Switch | Float Switch | Sakelar level yang bekerja menggunakan pelampung. |
| Solenoid Valve | Solenoid Valve | Katup yang digerakkan oleh kumparan elektromagnetik. |
| Control Valve | Control Valve | Katup yang mengatur aliran berdasarkan sinyal kontrol. |
| Damper Actuator | Damper Actuator | Penggerak damper udara. |
| Valve Actuator | Valve Actuator | Penggerak valve. |
| I/P | Current-to-Pressure Converter | Perangkat yang mengubah sinyal arus menjadi tekanan pneumatik pada aplikasi tertentu. |
| HART | Highway Addressable Remote Transducer | Protokol komunikasi untuk instrumentasi, sering menggabungkan sinyal analog 4–20 mA dengan komunikasi digital. |
| 4–20 mA | 4 to 20 milliampere | Sinyal arus analog yang umum digunakan untuk merepresentasikan rentang pengukuran/kontrol. |
| 0–10 V | 0 to 10 Volt | Sinyal tegangan analog yang digunakan pada sebagian sistem kontrol. |
| Dry Contact | Dry Contact | Kontak sakelar tanpa menyediakan tegangan sumber dari perangkat kontak itu sendiri. |
| Wet Contact | Wet Contact | Kontak yang melibatkan tegangan/sumber pada rangkaian; detail wiring harus mengikuti desain. |
| NO | Normally Open | Kontak normal terbuka; kondisi normal ditentukan oleh definisi perangkat/rangkaian. |
| NC | Normally Closed | Kontak normal tertutup; kondisi normal ditentukan oleh definisi perangkat/rangkaian. |
| SPDT | Single Pole Double Throw | Kontak satu pole dengan dua pilihan throw. |
| DPDT | Double Pole Double Throw | Dua pole dengan masing-masing dua pilihan throw. |
| Calibration | Calibration | Proses membandingkan respons alat ukur dengan standar acuan untuk mengetahui deviasi. |
| Adjustment | Adjustment | Tindakan mengubah karakteristik alat agar memenuhi kebutuhan; tidak sama dengan calibration. |
| Verification | Verification | Pemeriksaan untuk membuktikan alat/sinyal memenuhi persyaratan yang ditentukan. |
| Loop Check | Loop Check | Pemeriksaan rangkaian instrumentasi dari field device sampai sistem penerima/indikator sesuai prosedur. |
| Point-to-Point | Point-to-Point Check | Verifikasi hubungan dan pemetaan satu titik/sinyal dari perangkat lapangan menuju sistem kontrol/monitoring. |
| I/O Check | Input/Output Check | Pemeriksaan input dan output controller sesuai daftar I/O dan prosedur. |
| Scaling | Signal Scaling | Pemetaan rentang sinyal mentah ke satuan engineering, misalnya 4–20 mA ke rentang temperatur. |
| Range | Measurement Range | Rentang pengukuran yang ditetapkan untuk instrument. |
| Span | Measurement Span | Selisih nilai maksimum dan minimum rentang pengukuran. |
| Zero | Zero Point | Titik nol/rendah pada rentang pengukuran sesuai konfigurasi. |
| Accuracy | Accuracy | Kedekatan hasil pengukuran dengan nilai benar/acuan. |
| Precision | Precision | Tingkat konsistensi/keterulangan hasil pengukuran. |
| Resolution | Resolution | Perubahan terkecil yang dapat dibedakan oleh alat. |
| Repeatability | Repeatability | Kemampuan menghasilkan pembacaan serupa pada kondisi pengukuran yang sama. |
| Hysteresis | Hysteresis | Perbedaan respons alat pada arah naik dan turun untuk nilai input yang sama. |
| Drift | Drift | Perubahan karakteristik/pembacaan alat seiring waktu atau kondisi. |

## 7.2 Controller, I/O dan kontrol

| Singkatan / Istilah | Kepanjangan | Arti dan penjelasan |
|---|---|---|
| PLC | Programmable Logic Controller | Controller industri yang menjalankan logika kontrol terprogram. |
| DDC | Direct Digital Control | Metode kontrol digital langsung menggunakan controller untuk mengendalikan sistem. |
| BMS Controller | Building Management System Controller | Controller yang menjalankan fungsi kontrol/monitoring BMS. |
| RTU | Remote Terminal Unit | Unit kontrol/akuisisi data jarak jauh; arti dapat berbeda di konteks lain. |
| I/O | Input / Output | Sinyal masuk ke controller dan sinyal keluar dari controller. |
| DI | Digital Input | Input dua keadaan/logika, misalnya status kontak. |
| DO | Digital Output | Output digital untuk memberi perintah/status ke perangkat. |
| AI | Analog Input | Input sinyal analog dari sensor/transmitter. |
| AO | Analog Output | Output sinyal analog untuk perangkat seperti actuator/controller lain. |
| UI | Universal Input | Input yang dapat dikonfigurasi untuk beberapa jenis sinyal, jika didukung controller. |
| UO | Universal Output | Output yang mendukung lebih dari satu jenis sinyal, jika didukung controller. |
| PID | Proportional–Integral–Derivative | Algoritma kontrol yang menggunakan komponen proportional, integral, dan derivative untuk mengatur proses. |
| Setpoint / SP | Setpoint | Nilai target yang ingin dicapai oleh sistem kontrol. |
| PV | Process Variable | Nilai aktual proses yang diukur. |
| MV | Manipulated Variable | Variabel yang diubah oleh controller untuk memengaruhi proses. |
| Error | Control Error | Selisih antara setpoint dan process variable sesuai definisi kontrol. |
| Feedback | Feedback Control | Kontrol berdasarkan hasil pengukuran aktual. |
| Open Loop | Open-loop Control | Kontrol tanpa menggunakan feedback dari output proses untuk mengoreksi perintah. |
| Closed Loop | Closed-loop Control | Kontrol yang menggunakan feedback untuk menyesuaikan output. |
| SOO | Sequence of Operation | Dokumen yang menjelaskan urutan dan logika operasi sistem. |
| C&E | Cause and Effect | Hubungan antara kondisi pemicu dan respons yang diharapkan. |
| C&E Matrix | Cause and Effect Matrix | Matriks yang memetakan input/event terhadap output/respons yang diwajibkan. |
| Interlock | Interlock | Logika/perangkat pengaman yang mengizinkan atau mencegah aksi tertentu berdasarkan kondisi. |
| Permissive | Permissive | Kondisi prasyarat yang harus terpenuhi sebelum suatu operasi diizinkan. |
| Enable | Enable | Status/perintah yang mengizinkan fungsi berjalan. |
| Disable | Disable | Status/perintah yang menonaktifkan fungsi. |
| Override | Override | Penggantian perilaku normal oleh perintah lain; harus dikendalikan dan diotorisasi. |
| Force | Force | Pemaksaan nilai/status I/O dalam controller; aktivitas berisiko dan hanya boleh dilakukan sesuai otorisasi/prosedur resmi. |
| Alarm | Alarm | Pemberitahuan kondisi yang memerlukan perhatian/tindakan. |
| Event | Event | Catatan kejadian/status yang terjadi di sistem. |
| Trend | Trend | Data historis yang direkam terhadap waktu untuk melihat perubahan perilaku sistem. |
| Historian | Historian | Sistem penyimpanan data historis proses/monitoring. |
| Deadband | Deadband | Rentang perubahan kecil yang tidak memicu respons/perubahan status tertentu untuk mengurangi switching berulang. |
| Hysteresis | Hysteresis | Perbedaan ambang aktivasi dan deaktivasi untuk mencegah status berosilasi; juga istilah karakteristik instrumen. |
| Fail-safe | Fail-safe | Kondisi aman yang dirancang dicapai saat terjadi kegagalan tertentu. |
| Fail Open | Fail Open | Posisi valve/damper yang dirancang terbuka saat kehilangan energi/kontrol, jika desain menetapkannya. |
| Fail Closed | Fail Closed | Posisi valve/damper yang dirancang tertutup saat kehilangan energi/kontrol, jika desain menetapkannya. |
| Fail in Place | Fail in Place | Perangkat dirancang mempertahankan posisi terakhir saat kehilangan energi/kontrol, jika desain menetapkannya. |

---

# 8. BMS — BUILDING MANAGEMENT SYSTEM

| Singkatan / Istilah | Kepanjangan | Arti dan penjelasan |
|---|---|---|
| BMS | Building Management System | Sistem untuk memonitor dan/atau mengontrol sistem bangunan, khususnya HVAC dan layanan terkait sesuai scope desain. |
| BAS | Building Automation System | Sistem otomasi bangunan; dalam beberapa proyek digunakan hampir setara dengan BMS, tetapi definisi proyek dapat berbeda. |
| EMS | Energy Management System | Sistem manajemen energi; jangan otomatis disamakan dengan EPMS tanpa melihat konteks proyek. |
| HMI | Human Machine Interface | Antarmuka bagi operator untuk melihat status dan berinteraksi dengan sistem. |
| GUI | Graphical User Interface | Antarmuka grafis software. |
| Graphics | BMS Graphics | Tampilan visual equipment, diagram, nilai, status, dan alarm pada BMS. |
| Operator Workstation | Operator Workstation | Komputer/terminal yang digunakan operator untuk mengakses sistem supervisory. |
| BMS Server | BMS Server | Server yang menyediakan layanan aplikasi, data, atau komunikasi BMS sesuai arsitektur. |
| BMS Client | BMS Client | Komputer/aplikasi yang mengakses layanan BMS. |
| Field Controller | Field Controller | Controller yang terhubung dengan perangkat lapangan dan menjalankan fungsi kontrol lokal. |
| Supervisor | Supervisory Controller / Server | Komponen yang mengoordinasikan atau menyajikan data dari controller di bawahnya, bergantung arsitektur. |
| Alarm Priority | Alarm Priority | Tingkat prioritas alarm sesuai filosofi alarm proyek. |
| Alarm Acknowledgement | Alarm Acknowledgement | Tindakan operator mengakui alarm; tidak selalu berarti kondisi penyebab telah selesai. |
| Alarm Suppression | Alarm Suppression | Penekanan tampilan/pemberitahuan alarm sesuai fungsi dan kebijakan sistem. Harus mengikuti tata kelola proyek. |
| Alarm Flood | Alarm Flood | Jumlah alarm berlebihan dalam waktu singkat sehingga menyulitkan operator. |
| Trend Log | Trend Log | Rekaman nilai/status terhadap waktu. |
| Schedule | Schedule | Jadwal waktu untuk mengaktifkan atau mengubah operasi sistem. |
| Occupancy | Occupancy | Status penggunaan/keberadaan penghuni; relevan untuk kontrol bangunan tertentu. |
| Setpoint Reset | Setpoint Reset | Penyesuaian setpoint berdasarkan kondisi/strategi kontrol yang disetujui. |
| Lead-Lag | Lead-Lag Control | Strategi pembagian peran equipment utama dan cadangan secara bergantian/berurutan. |
| Duty-Standby | Duty-Standby | Konfigurasi satu equipment beroperasi dan satu equipment siaga/cadangan. |
| Auto Changeover | Automatic Changeover | Pergantian otomatis antar equipment/sumber sesuai logika desain. |

---

# 9. EPMS — ELECTRICAL POWER MONITORING SYSTEM

| Singkatan / Istilah | Kepanjangan | Arti dan penjelasan |
|---|---|---|
| EPMS | Electrical Power Monitoring System | Sistem monitoring parameter, status, alarm, dan kejadian pada infrastruktur tenaga listrik. |
| PMS | Power Monitoring System | Istilah umum sistem monitoring daya; bisa memiliki arti lain tergantung proyek. |
| Power Quality | Power Quality | Karakteristik kualitas suplai listrik seperti tegangan, frekuensi, harmonisa, dan gangguan. |
| PQ | Power Quality | Singkatan untuk power quality. |
| Meter Integration | Meter Integration | Integrasi data dari power meter ke sistem supervisory/EPMS. |
| Breaker Status | Breaker Status | Informasi posisi/status circuit breaker, misalnya open/closed/tripped sesuai perangkat. |
| Trip | Trip | Kondisi ketika perangkat proteksi/switching membuka rangkaian akibat perintah atau kondisi tertentu. |
| Alarm Summary | Alarm Summary | Tampilan ringkasan alarm pada EPMS. |
| Event Log | Event Log | Catatan kejadian sistem dengan waktu dan informasi terkait. |
| SOE | Sequence of Events | Rekaman urutan kejadian, sering dengan timestamp untuk analisis urutan respons sistem. |
| Time Synchronization | Time Synchronization | Penyelarasan waktu antar perangkat agar event log dapat dibandingkan secara benar. |
| NTP | Network Time Protocol | Protokol sinkronisasi waktu melalui jaringan. |
| PTP | Precision Time Protocol | Protokol sinkronisasi waktu presisi pada jaringan yang mendukungnya. |
| Meter Register | Meter Register | Data/parameter yang disediakan meter, misalnya energi atau besaran listrik. |
| Demand | Electrical Demand | Besaran kebutuhan daya yang dihitung/diukur dalam periode tertentu sesuai definisi meter. |
| Peak Demand | Peak Demand | Nilai demand tertinggi dalam periode pemantauan. |
| Load Profile | Load Profile | Pola perubahan beban terhadap waktu. |
| Load Shedding | Load Shedding | Pelepasan beban terencana/otomatis untuk menjaga sistem dalam batas yang ditetapkan. Aktivitas harus mengikuti desain dan prosedur resmi. |
| Load Bank Test | Load Bank Test | Pengujian sumber daya menggunakan beban uji yang terkontrol sesuai prosedur. |

---

# 10. COMMUNICATION, NETWORKING DAN OT

| Singkatan / Istilah | Kepanjangan | Arti dan penjelasan |
|---|---|---|
| OT | Operational Technology | Perangkat/sistem yang memonitor atau mengendalikan proses fisik dan infrastruktur. |
| IT | Information Technology | Sistem teknologi informasi untuk pemrosesan, penyimpanan, dan komunikasi data. |
| ICS | Industrial Control System | Sistem kontrol industri; mencakup teknologi kontrol dan supervisi proses. |
| SCADA | Supervisory Control and Data Acquisition | Sistem supervisi dan akuisisi data untuk proses/instalasi. |
| HMI | Human Machine Interface | Antarmuka operator dengan sistem kontrol. |
| LAN | Local Area Network | Jaringan komputer lokal. |
| WAN | Wide Area Network | Jaringan yang mencakup area geografis lebih luas. |
| VLAN | Virtual Local Area Network | Segmentasi logis jaringan Layer 2. |
| IP | Internet Protocol | Protokol pengalamatan dan pengiriman paket pada jaringan IP. |
| IPv4 / IPv6 | Internet Protocol version 4 / 6 | Versi protokol IP. |
| TCP | Transmission Control Protocol | Protokol transport yang berorientasi koneksi dan menyediakan pengiriman data andal. |
| UDP | User Datagram Protocol | Protokol transport tanpa koneksi dengan overhead lebih rendah. |
| TCP/IP | Transmission Control Protocol / Internet Protocol | Kumpulan protokol dasar komunikasi jaringan. |
| MAC Address | Media Access Control Address | Identitas antarmuka jaringan pada Layer 2. |
| DNS | Domain Name System | Sistem pemetaan nama host/domain ke alamat IP dan informasi lain. |
| DHCP | Dynamic Host Configuration Protocol | Protokol pemberian konfigurasi IP secara dinamis. |
| NTP | Network Time Protocol | Protokol sinkronisasi waktu. |
| SNMP | Simple Network Management Protocol | Protokol monitoring/manajemen perangkat jaringan dan perangkat lain yang mendukungnya. |
| Modbus | Modbus Protocol | Protokol komunikasi industri untuk pertukaran data antara perangkat. |
| Modbus RTU | Modbus Remote Terminal Unit | Varian Modbus yang umum berjalan melalui serial, sering RS-485. |
| Modbus TCP | Modbus over TCP/IP | Varian Modbus yang berjalan melalui jaringan TCP/IP. |
| BACnet | Building Automation and Control Networks | Protokol komunikasi untuk sistem otomasi bangunan. |
| BACnet/IP | BACnet over IP | BACnet yang berjalan melalui jaringan IP. |
| BACnet MS/TP | BACnet Master-Slave/Token-Passing | Varian BACnet yang umum berjalan di jaringan serial RS-485. |
| RS-232 | Recommended Standard 232 | Standar komunikasi serial point-to-point. |
| RS-485 | Recommended Standard 485 | Standar komunikasi serial diferensial yang umum digunakan pada jaringan multi-drop. |
| OPC | Open Platform Communications | Keluarga teknologi komunikasi/interoperabilitas industri. |
| OPC UA | OPC Unified Architecture | Arsitektur komunikasi industri yang platform-independent dan mendukung model data serta keamanan. |
| MQTT | Message Queuing Telemetry Transport | Protokol messaging ringan berbasis publish/subscribe. |
| Gateway | Gateway | Perangkat/software yang menghubungkan jaringan atau protokol berbeda. |
| Protocol Converter | Protocol Converter | Perangkat/software untuk menerjemahkan komunikasi antarprotokol. |
| Switch | Network Switch | Perangkat yang menghubungkan perangkat dalam jaringan lokal. |
| Router | Router | Perangkat yang meneruskan paket antarjaringan. |
| Firewall | Firewall | Sistem pengendali lalu lintas jaringan berdasarkan kebijakan keamanan. |
| Port | Network Port | Identitas endpoint layanan transport; jangan disamakan dengan port fisik switch. |
| Bandwidth | Bandwidth | Kapasitas laju data suatu jalur komunikasi. |
| Latency | Latency | Waktu tunda komunikasi. |
| Packet Loss | Packet Loss | Paket data yang hilang dalam proses transmisi. |
| Jitter | Jitter | Variasi waktu tunda paket. |
| Polling | Polling | Metode perangkat meminta data secara berkala dari perangkat lain. |
| Publish / Subscribe | Pub/Sub | Pola komunikasi di mana publisher mengirim data dan subscriber menerima topik yang diminati. |
| OT DMZ | Operational Technology Demilitarized Zone | Zona perantara jaringan untuk mengendalikan pertukaran data antara zona OT dan jaringan lain. |
| Segmentation | Network Segmentation | Pemisahan jaringan menjadi zona/segmen untuk mengelola komunikasi dan risiko. |
| Asset Inventory | Asset Inventory | Daftar perangkat, versi, alamat, lokasi, pemilik, dan informasi aset. |
| Firmware | Firmware | Software tingkat rendah yang tertanam pada perangkat. |
| Configuration Backup | Configuration Backup | Salinan konfigurasi untuk pemulihan sesuai prosedur. |

---

# 11. DATA CENTER INFRASTRUCTURE DAN IT

| Singkatan / Istilah | Kepanjangan | Arti dan penjelasan |
|---|---|---|
| DC | Data Center | Fasilitas yang menampung sistem komputasi, penyimpanan, jaringan, dan infrastruktur pendukung. |
| IT Load | Information Technology Load | Beban daya peralatan IT seperti server, storage, dan network. |
| Rack | Server Rack | Kabinet untuk memasang peralatan IT. |
| U / RU | Rack Unit | Satuan tinggi perangkat rack; 1U adalah satu unit rack standar. |
| Server | Server | Komputer yang menyediakan layanan/aplikasi atau sumber daya jaringan. |
| Storage | Storage System | Sistem penyimpanan data. |
| Network Equipment | Network Equipment | Perangkat jaringan seperti switch, router, firewall. |
| ToR | Top of Rack | Arsitektur/perangkat jaringan yang ditempatkan pada bagian atas rack. |
| EoR | End of Row | Arsitektur jaringan dengan perangkat di ujung baris rack. |
| MMR | Meet-Me Room | Ruang interkoneksi operator/penyedia jaringan. |
| MDF | Main Distribution Frame | Titik distribusi utama kabel telekomunikasi/jaringan. |
| IDF | Intermediate Distribution Frame | Titik distribusi perantara. |
| ODF | Optical Distribution Frame | Frame terminasi/distribusi kabel fiber optik. |
| MDF/IDF | Main / Intermediate Distribution Frame | Ruang/perangkat distribusi jaringan; penggunaan detail tergantung proyek. |
| Fiber Optic | Optical Fiber | Media transmisi data menggunakan cahaya. |
| Patch Panel | Patch Panel | Panel terminasi dan pengelolaan koneksi kabel. |
| Patching | Patching | Menghubungkan port menggunakan patch cord/kabel patch sesuai rencana. |
| Hot Aisle / Cold Aisle | Hot / Cold Aisle | Lorong udara panas dan lorong udara dingin pada tata letak rack. |
| White Space | White Space | Area utama yang menampung peralatan IT. |
| Gray Space | Gray Space | Area pendukung infrastruktur fasilitas seperti electrical/mechanical plant; definisi dapat bervariasi. |
| MMR | Meet-Me Room | Ruang interkoneksi jaringan/carrier. |
| NOC | Network Operations Center | Pusat pemantauan dan operasi jaringan. |
| SOC | Security Operations Center | Pusat pemantauan dan respons keamanan siber. |
| PUE | Power Usage Effectiveness | Metrik efisiensi energi data center: total fasilitas energy dibagi IT equipment energy pada periode yang sama. |
| WUE | Water Usage Effectiveness | Metrik penggunaan air data center terhadap energi IT, sesuai metodologi pengukuran. |
| DCiE | Data Center infrastructure Efficiency | Metrik efisiensi infrastruktur data center yang merupakan kebalikan PUE dalam definisi umum. |
| Tier | Data Center Tier Classification | Klasifikasi topologi/ketahanan fasilitas berdasarkan skema standar tertentu; bukan sekadar jumlah equipment. |
| Redundancy | Redundancy | Penyediaan kapasitas/perangkat/jalur cadangan untuk meningkatkan ketahanan. |
| N | N Capacity | Kapasitas yang dibutuhkan untuk memenuhi beban desain. |
| N+1 | N plus One | Kapasitas kebutuhan N ditambah satu unit/komponen cadangan sesuai arsitektur. |
| 2N | Two Times N | Dua jalur/kapasitas penuh yang masing-masing dirancang mampu memenuhi kebutuhan, sesuai desain. |
| Concurrent Maintainability | Concurrent Maintainability | Kemampuan melakukan pemeliharaan terencana pada komponen tertentu tanpa menghentikan layanan kritis, sesuai topologi dan kriteria. |
| Fault Tolerance | Fault Tolerance | Kemampuan mempertahankan operasi saat terjadi kegagalan tertentu sesuai desain. |
| Single Point of Failure | SPOF | Satu komponen/jalur yang kegagalannya dapat menyebabkan hilangnya fungsi sistem. |
| Availability | Availability | Proporsi waktu layanan/sistem tersedia sesuai definisi pengukuran. |

---

# 12. SAFETY, PERMIT DAN WORK CONTROL

| Singkatan / Istilah | Kepanjangan | Arti dan penjelasan |
|---|---|---|
| HSE | Health, Safety and Environment | Fungsi kesehatan, keselamatan kerja, dan lingkungan. |
| EHS | Environment, Health and Safety | Istilah lain untuk fungsi lingkungan, kesehatan, dan keselamatan. |
| PPE | Personal Protective Equipment | Alat pelindung diri. |
| APD | Alat Pelindung Diri | Istilah bahasa Indonesia untuk PPE. |
| PTW | Permit to Work | Sistem izin kerja untuk mengendalikan aktivitas berisiko. |
| LOTO | Lockout / Tagout | Penguncian dan penandaan sumber energi agar tidak dioperasikan saat pekerjaan berlangsung. |
| LOTOTO | Lockout, Tagout, Tryout | Proses penguncian, penandaan, dan verifikasi kondisi energi nol sesuai prosedur. |
| JSA | Job Safety Analysis | Analisis bahaya dan pengendalian risiko pekerjaan. |
| RA | Risk Assessment | Penilaian risiko. |
| TBT / Toolbox Talk | Toolbox Talk | Briefing singkat sebelum pekerjaan mengenai tugas, bahaya, dan pengendalian. |
| TTM | Toolbox Meeting | Istilah yang digunakan beberapa proyek untuk briefing keselamatan/pekerjaan. |
| ELCB | Earth Leakage Circuit Breaker | Perangkat pemutus berdasarkan deteksi arus bocor; istilah penggunaan dapat berbeda menurut jenis perangkat. |
| RCD | Residual Current Device | Perangkat proteksi yang mendeteksi arus residual/bocor. |
| RCCB | Residual Current Circuit Breaker | Perangkat RCD tanpa proteksi arus lebih terintegrasi pada desain umumnya. |
| RCBO | Residual Current Breaker with Overcurrent Protection | Perangkat yang menggabungkan proteksi arus residual dan arus lebih. |
| Arc Flash | Arc Flash | Pelepasan energi akibat busur listrik yang dapat menimbulkan bahaya panas/tekanan. |
| Arc-rated PPE | Arc-rated Personal Protective Equipment | APD yang memiliki rating perlindungan terhadap bahaya arc flash sesuai hasil penilaian. |
| Shock Hazard | Electrical Shock Hazard | Bahaya sengatan listrik. |
| Energization | Energization | Pemberian energi/tegangan ke equipment atau sistem. |
| De-energization | De-energization | Penghilangan energi sesuai prosedur. |
| Isolation | Isolation | Pemisahan sumber energi atau bagian sistem dari sumbernya. |
| Prove Dead | Prove Dead | Verifikasi bahwa bagian listrik tidak bertegangan menggunakan metode dan alat yang disetujui personel kompeten. |
| Live Work | Live Electrical Work | Pekerjaan pada atau dekat bagian bertegangan; hanya dalam kondisi yang dibenarkan dan dengan otorisasi/pengendalian ketat. |
| Restricted Area | Restricted Area | Area dengan pembatasan akses. |
| Barricade | Barricade | Pembatas fisik untuk mengendalikan akses ke area kerja/berbahaya. |
| Emergency Stop / E-Stop | Emergency Stop | Fungsi penghentian darurat pada equipment tertentu; bukan pengganti isolasi energi. |
| SDS | Safety Data Sheet | Dokumen informasi bahaya dan penanganan bahan kimia. |
| MSDS | Material Safety Data Sheet | Istilah lama/masih digunakan untuk dokumen informasi keselamatan bahan; SDS adalah istilah yang lebih modern. |
| First Aid | First Aid | Pertolongan pertama. |
| Emergency Response | Emergency Response | Respons terhadap keadaan darurat. |

---

# 13. SATUAN, PARAMETER DAN SIMBOL TEKNIK

| Simbol / Satuan | Nama | Keterangan |
|---|---|---|
| °C | Degree Celsius | Satuan temperatur. |
| °F | Degree Fahrenheit | Satuan temperatur. |
| K | Kelvin | Satuan temperatur SI. |
| Pa | Pascal | Satuan tekanan SI. |
| kPa | Kilopascal | Seribu pascal. |
| bar | Bar | Satuan tekanan non-SI yang umum digunakan. |
| psi | Pounds per Square Inch | Satuan tekanan. |
| m | Metre | Satuan panjang. |
| mm | Millimetre | Satuan panjang. |
| m² | Square Metre | Satuan luas. |
| m³ | Cubic Metre | Satuan volume. |
| L | Litre | Satuan volume. |
| kg | Kilogram | Satuan massa. |
| kg/s | Kilogram per Second | Laju aliran massa. |
| m³/h | Cubic Metres per Hour | Laju aliran volumetrik. |
| L/s | Litres per Second | Laju aliran volumetrik. |
| % | Percent | Persen. |
| %RH | Percent Relative Humidity | Persentase kelembapan relatif. |
| dB | Decibel | Satuan logaritmik untuk level tertentu, misalnya suara. |
| dBA | A-weighted Decibel | Level suara dengan pembobotan A. |
| kW | Kilowatt | Daya aktif. |
| kWh | Kilowatt-hour | Energi. |
| kVA | Kilovolt-Ampere | Daya semu. |
| kVAR | Kilovolt-Ampere Reactive | Daya reaktif. |
| RT | Refrigeration Ton | Kapasitas pendinginan. |
| CFM | Cubic Feet per Minute | Laju aliran udara. |
| GPM | Gallons per Minute | Laju aliran fluida; pastikan basis gallon. |
| Δ | Delta | Perubahan/perbedaan suatu nilai. |
| Ø | Diameter | Diameter pipa/komponen. |
| DN | Nominal Diameter | Ukuran nominal pipa/komponen. |
| NPS | Nominal Pipe Size | Sistem ukuran nominal pipa yang umum digunakan pada standar tertentu. |
| SCH | Schedule | Kelas ketebalan dinding pipa menurut sistem standar tertentu. |
| IP | Ingress Protection | Kode tingkat perlindungan enclosure terhadap benda padat dan air; jangan disamakan dengan Internet Protocol tanpa konteks. |
| NEMA | National Electrical Manufacturers Association | Organisasi yang menerbitkan standar, termasuk enclosure rating tertentu. |
| AWG | American Wire Gauge | Sistem ukuran diameter konduktor. |
| mm² | Square Millimetre | Luas penampang konduktor. |

---

# 14. ISTILAH LAPANGAN YANG SERING DIGUNAKAN

| Istilah | Arti dan penjelasan |
|---|---|
| Visual Inspection | Pemeriksaan kondisi yang dapat diamati secara visual. Tidak membuktikan hasil pengujian listrik atau performa fungsi. |
| Physical Inspection | Pemeriksaan fisik equipment/instalasi. |
| Installation Check | Pemeriksaan kesesuaian pemasangan terhadap dokumen yang berlaku. |
| Torque Check | Pemeriksaan/pembuktian torsi pengencangan sesuai metode, nilai, dan alat yang ditetapkan dokumen/OEM. Jangan menebak nilai torsi. |
| Continuity Test | Pengujian kesinambungan jalur listrik/konduktor menggunakan metode dan alat yang sesuai. |
| Insulation Resistance Test | Pengujian resistansi isolasi menggunakan alat dan tegangan uji yang ditetapkan prosedur/OEM/standar. |
| Earth Resistance Test | Pengujian resistansi sistem pembumian dengan metode yang sesuai. |
| Ground Continuity | Verifikasi kesinambungan jalur proteksi grounding/bonding. |
| Megger Test | Sebutan umum untuk pengujian resistansi isolasi menggunakan insulation resistance tester; Megger juga merupakan nama merek. |
| Point-to-Point Test | Pemeriksaan bahwa sinyal/titik terhubung dan terpetakan ke tujuan yang benar. |
| Loop Test | Pemeriksaan loop instrumentasi dari perangkat lapangan hingga sistem kontrol/indikasi. |
| Functional Test | Pengujian fungsi terhadap kriteria yang ditentukan. |
| Performance Test | Pengujian performa terhadap parameter dan kriteria yang ditentukan. |
| Load Test | Pengujian equipment pada beban tertentu sesuai prosedur. |
| No-load Test | Pengujian tanpa beban atau pada kondisi beban yang ditentukan prosedur. |
| Witness Test | Pengujian yang disaksikan pihak yang ditentukan. |
| Pre-start Check | Pemeriksaan sebelum startup. |
| Readiness Review | Tinjauan kesiapan sebelum aktivitas dilanjutkan. |
| Punch Walk | Inspeksi lapangan untuk mengidentifikasi item yang belum selesai/deficiency. |
| Closeout | Penyelesaian administrasi, bukti, dan item terbuka sesuai persyaratan. |
| Snagging | Proses identifikasi kekurangan/deficiency. |
| Troubleshooting | Proses sistematis mencari penyebab masalah. |
| Root Cause | Penyebab mendasar suatu masalah. |
| RCA | Root Cause Analysis | Analisis untuk menemukan penyebab dasar masalah. |
| Corrective Action | Tindakan untuk memperbaiki ketidaksesuaian yang ditemukan. |
| Preventive Action | Tindakan untuk mencegah masalah/ketidaksesuaian berulang atau terjadi. |
| Evidence | Bukti objektif seperti hasil ukur, foto, screenshot, trend, sertifikat, dan rekaman. |
| Actual Reading | Nilai aktual yang diperoleh selama pemeriksaan/pengujian. |
| Expected Result | Hasil yang diharapkan berdasarkan dokumen/prosedur yang disetujui. |
| Acceptance Criteria | Kriteria resmi yang digunakan untuk menentukan apakah hasil dapat diterima. |
| Calibration Certificate | Sertifikat yang merekam status kalibrasi alat ukur sesuai sistem kalibrasi. |
| Instrument Serial Number | Nomor seri alat ukur/instrument untuk identifikasi. |
| Valid Calibration | Status kalibrasi yang masih berlaku dan sesuai kebutuhan pekerjaan. |
| Tag Number | Identitas unik equipment/instrument pada dokumen dan lapangan. |
| Equipment ID | Identitas equipment. |
| Nameplate | Pelat identitas yang berisi data/rating equipment. |
| Labeling | Pemberian label identifikasi pada equipment, kabel, panel, atau titik. |
| Termination | Penyambungan ujung kabel ke terminal/perangkat sesuai desain. |
| Cable Glanding | Pemasangan cable gland untuk mengamankan/menyegel masuknya kabel ke enclosure. |
| Cable Tray | Penyangga/rute kabel berbentuk tray. |
| Cable Ladder | Penyangga kabel berbentuk ladder. |
| Cable Conduit | Pipa pelindung kabel. |
| Redline | Catatan perubahan pada drawing selama pelaksanaan. |
| Mark-up | Penandaan/keterangan tambahan pada dokumen. |
| As-found | Kondisi/hasil sebelum tindakan koreksi atau adjustment. |
| As-left | Kondisi/hasil setelah tindakan koreksi atau adjustment. |
| Calibration Due Date | Tanggal jatuh tempo kalibrasi berikutnya sesuai sertifikat/sistem. |
| Out of Tolerance (OOT) | Hasil pengukuran kalibrasi di luar toleransi yang ditetapkan. |
| Out of Service | Status equipment tidak digunakan/layanan. |
| Under Test | Status equipment/sistem sedang diuji. |
| Available | Status tersedia sesuai definisi sistem. |
| Unavailable | Status tidak tersedia. |
| Normal Condition | Kondisi operasi normal yang didefinisikan proyek. |
| Abnormal Condition | Kondisi di luar kondisi normal. |
| Degraded Mode | Mode operasi dengan kemampuan/kapasitas berkurang. |
| Recovery | Proses kembali ke kondisi operasi yang ditetapkan setelah gangguan. |

---

# 15. RINGKASAN HAFALAN CEPAT

## 15.1 Cx lifecycle

| Cx | Ingat dengan kata |
|---|---|
| Cx1 | FACTORY — FAT |
| Cx2 | INSTALLATION — VERIFY |
| Cx3 | READINESS — STARTUP |
| Cx4 | FUNCTION — PERFORMANCE |
| Cx5 | INTEGRATION — SYSTEMS |

## 15.2 Empat disiplin utama

- **Electrical:** sumber daya, distribusi, proteksi, UPS, generator, switchgear, panel, grounding, pengukuran listrik.
- **Mechanical:** HVAC, chiller, CRAH/CRAC, pump, fan, valve, duct, chilled water, cooling.
- **Plumbing:** pipa, tank, pump, valve, drain, water treatment, flushing, pressure/leak test.
- **Controls & Instrumentation:** sensor, transmitter, actuator, I/O, PLC/DDC, controller, komunikasi, BMS, EPMS, alarm, trend, SOO, C&E.

## 15.3 Dokumen penting

- **OPR:** apa yang Owner butuhkan.
- **BoD:** bagaimana desain direncanakan untuk memenuhi kebutuhan.
- **Cx Plan:** bagaimana commissioning akan dilakukan.
- **ITP:** apa yang diperiksa/diuji, kapan, oleh siapa, dan record apa yang dibutuhkan.
- **SLD:** bagaimana distribusi listrik tersusun.
- **P&ID:** bagaimana pipa, valve, equipment, dan instrument tersusun.
- **I/O List:** titik input/output yang harus dipetakan.
- **SOO:** bagaimana sistem seharusnya beroperasi.
- **C&E Matrix:** respons apa yang harus terjadi terhadap suatu kondisi.
- **Test Script:** bagaimana pengujian resmi dilakukan.
- **As-built:** bagaimana kondisi akhir instalasi direkam.
- **O&M Manual:** bagaimana sistem dioperasikan dan dipelihara.

## 15.4 BMS / EPMS

- **BMS:** fokus pada sistem bangunan/HVAC dan kontrol terkait.
- **EPMS:** fokus pada monitoring sistem tenaga listrik.
- **PLC/DDC:** controller.
- **AI/AO/DI/DO:** jenis input/output.
- **Modbus/BACnet:** protokol komunikasi.
- **SOO:** urutan operasi.
- **Alarm:** pemberitahuan kondisi.
- **Trend:** rekaman nilai/status dari waktu ke waktu.
- **SOE:** urutan kejadian berdasarkan timestamp.
- **FPT:** fungsi sistem/equipment.
- **IST:** respons lintas sistem.

## 15.5 Aturan emas commissioning

1. Gunakan dokumen approved dan revision terbaru.
2. Pahami scope dan acceptance criteria sebelum aktivitas.
3. Pastikan prasyarat, permit, risk assessment, dan otorisasi.
4. Jangan mengambil alih pekerjaan yang memerlukan personel kompeten/berwenang.
5. Catat hasil aktual dan evidence, bukan hanya Pass/Fail.
6. Jangan menebak nilai, setting, toleransi, atau acceptance criteria.
7. Catat deficiency secara faktual dan dapat ditelusuri.
8. Retest hanya setelah tindakan koreksi, readiness, dan otorisasi dipastikan.
9. Jangan mengubah konfigurasi BMS/EPMS, memaksa point, bypass interlock, atau melakukan simulasi kegagalan tanpa prosedur dan izin resmi.
10. Jika istilah atau singkatan ambigu, periksa project glossary, drawing legend, spesifikasi, dan tanyakan kepada lead/engineer.

---

## Cara menggunakan glosarium ini

- Baca satu kategori sesuai disiplin pekerjaan hari itu.
- Saat menemukan singkatan pada drawing, test sheet, panel, atau HMI, cari istilahnya di sini.
- Tambahkan definisi khusus proyek pada catatan pribadi, tetapi tandai sebagai **Project-Specific Definition**.
- Jangan menganggap satu singkatan selalu memiliki satu arti. Contohnya, **CT** dapat berarti Current Transformer atau Cooling Tower; **IP** dapat berarti Internet Protocol atau Ingress Protection; **EMS** dapat berarti Energy Management System atau istilah lain.
- Untuk istilah yang berkaitan dengan keselamatan, switching, proteksi, atau pengujian listrik, selalu gunakan definisi dan prosedur proyek/OEM yang berlaku.

**Dokumen ini adalah living glossary:** perbarui ketika mempelajari equipment, istilah vendor, dan singkatan spesifik dari proyek tempat bekerja.
