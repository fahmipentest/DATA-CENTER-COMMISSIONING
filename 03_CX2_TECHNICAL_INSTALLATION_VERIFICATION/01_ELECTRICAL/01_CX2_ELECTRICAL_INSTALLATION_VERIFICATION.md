[01_CX2_ELECTRICAL_INSTALLATION_VERIFICATION.md](https://github.com/user-attachments/files/37012505/01_CX2_ELECTRICAL_INSTALLATION_VERIFICATION.md)
# Cx2 Electrical — Installation Verification

## 1. Pendahuluan
Cx2 Electrical memverifikasi instalasi peralatan dan distribusi listrik di data center terhadap approved design, vendor submittal, spesifikasi, dan persyaratan OEM. Fokusnya bukan hanya memastikan equipment sudah berada di tempat, tetapi juga memeriksa identitas, kondisi fisik, mounting, clearance, cable routing, grounding/bonding yang terlihat, dan kelengkapan evidence.

**Terminologi:** Cx2 sebagai Installation Verification adalah konvensi repository ini. Ikuti Commissioning Plan dan ITP proyek untuk pembagian tahap sebenarnya.

## 2. Sistem dan equipment
```mermaid
flowchart LR
 U[Utility] --> T[Transformer] --> MV[MV Switchgear] --> LV[LV Switchgear]
 G[Generator] --> ATS[ATS / Paralleling] --> LV
 LV --> UPS[UPS] --> PDU[PDU / RPP] --> IT[IT Loads]
 LV --> M[Mechanical Loads]
```
Equipment yang umum diperiksa: transformer, MV/LV switchgear, UPS, battery cabinet/rack, generator, ATS/STS, PDU/RPP, panelboard, MCC, busway, cable tray/ladder, conduit, power cable, grounding dan bonding.

## 3. Tujuan
1. Memastikan tag, model, rating, dan equipment sesuai submittal.
2. Memeriksa kerusakan akibat transportasi/penyimpanan.
3. Memastikan lokasi, orientasi, foundation, anchorage, dan clearance sesuai dokumen.
4. Memeriksa routing, support, segregation, gland, label, dan interface.
5. Mencatat deficiency dan memastikan re-inspection sesuai workflow.

## 4. Dokumen referensi
| Dokumen | Kegunaan |
|---|---|
| Approved IFC/layout drawings | Lokasi dan konfigurasi instalasi |
| Vendor drawings/submittals & datasheet | Dimensi, rating, koneksi, clearance |
| Single Line Diagram (SLD) | Arsitektur distribusi listrik |
| Cable schedule/routing | Identitas dan jalur kabel |
| Termination schedule | Referensi terminasi |
| Grounding/bonding drawings | Jalur dan titik pembumian |
| Approved ITP/checklist | Inspection point dan record |
| Method statement, RA/JSA, permit | Metode dan kontrol risiko |
| OEM installation manual | Persyaratan pabrikan |

Gunakan revisi dokumen yang berlaku. Jika ada konflik, eskalasi melalui supervisor/document control; jangan memilih sendiri dokumen yang dianggap benar.

## 5. Proses pemeriksaan

### 5.1 Persiapan
- Tentukan equipment tag dan batas inspeksi.
- Review drawing, datasheet, ITP, checklist, dan OEM manual.
- Pastikan area aman dan inspeksi dikoordinasikan dengan pihak yang diwajibkan ITP.

### 5.2 Receiving dan kondisi fisik
Periksa nameplate, serial number, model, tag, enclosure, pintu, insulator, bushing, terminal cover, aksesori, korosi, kelembapan, kontaminasi, dan tanda benturan. Pastikan kondisi penyimpanan sesuai OEM. Jangan membuka enclosure tanpa izin dan prosedur keselamatan.

### 5.3 Lokasi dan mounting
Periksa lokasi/orientasi, foundation atau plinth, level/alignment sesuai persyaratan, anchorage, ruang operasi, akses pintu, emergency control, jalur evakuasi, ventilasi, serta ruang pemeliharaan. Bandingkan dengan approved layout dan vendor drawing.

### 5.4 Cable tray, conduit, dan kabel
Periksa routing dan ukuran tray, support/bracket/hanger, sambungan, segregasi power-control-instrumentation-communication, tepi tajam, conduit, gland, sealing, cable tag, dan firestop pada penetrasi sesuai approved detail. Visual inspection tidak membuktikan kualitas internal termination atau hasil pengujian kabel.

### 5.5 Grounding dan bonding
Periksa secara visual keberadaan earth bar, grounding conductor, bonding jumper, koneksi enclosure/equipment, label, rute, dan mechanical protection terhadap grounding drawing. **Pemeriksaan visual tidak membuktikan kontinuitas bonding atau earth resistance.** Pengukuran adalah aktivitas terpisah oleh personel kompeten sesuai metode dan kriteria yang disetujui.

### 5.6 Equipment-specific focus
| Equipment | Fokus inspeksi |
|---|---|
| Transformer | Foundation, anchorage, clearance, ventilation, enclosure, cable/busduct interface, earthing, label |
| MV/LV switchgear | Alignment lineup, anchorage, access, cable entry, busduct interface, earthing, label |
| UPS | Lokasi, ventilation/clearance, anchorage, battery/cable interface, label |
| Battery system | Layout, anchorage, akses, proteksi fisik, identifikasi |
| Generator | Foundation, enclosure, exhaust/fuel/cooling interfaces, ventilation, earthing, access |
| ATS/STS | Mounting, cable entry, source/load identification, interface |
| PDU/RPP/panel | Lokasi, anchorage, clearance, circuit identification, grounding |
| Busway | Rute, support, joint enclosure, tap-off, clearance, identification |

## 6. Pengujian terpisah
Insulation resistance, continuity, earth/bonding tests, cable testing, torque verification, phase checks, relay testing, dan functional checks dapat diwajibkan, tetapi tahap dan prosedurnya mengikuti ITP. Jangan menganggap semuanya otomatis bagian Cx2. Jangan melakukan switching, energization, atau pengujian berisiko tanpa kewenangan dan prosedur yang berlaku.

## 7. Peran Commissioning Technician
- Menyiapkan checklist dan dokumen revisi berlaku.
- Walkdown bersama tim terkait.
- Membandingkan kondisi aktual dengan drawing/submittal.
- Mencatat tag, lokasi, referensi drawing, hasil, dan foto evidence.
- Mengangkat deficiency dan memantau corrective action/re-inspection.
- Tidak mengubah instalasi, melakukan switching, atau mengubah protection setting tanpa otorisasi.

## 8. Tools
Approved drawing/tablet, checklist, camera sesuai aturan site, flashlight, measuring tape/laser meter, spirit level, label reference, dan PPE sesuai risk assessment. Alat uji listrik hanya digunakan personel kompeten dengan prosedur dan status kalibrasi/validasi yang sesuai.

## 9. Acceptance criteria
Gunakan approved drawings, project specifications, vendor submittals, OEM manuals, approved ITP, dan standar proyek yang berlaku. Jangan menetapkan sendiri nilai torque, clearance, insulation resistance, atau earth resistance.

## 10. Common deficiencies
| Temuan | Dampak potensial | Tindak lanjut |
|---|---|---|
| Tag/nameplate tidak cocok | Salah identifikasi equipment | Verifikasi submittal dan koreksi |
| Clearance terhalang | Operasi/maintenance sulit | Review layout dan koreksi |
| Cable tray support kurang | Risiko mekanis | Periksa dan koreksi sesuai drawing |
| Kabel tidak berlabel | Sulit ditelusuri | Lengkapi tagging |
| Segregation tidak sesuai | Risiko gangguan/ketidakpatuhan | Review routing |
| Grounding jumper tidak tampak/terpasang | Bonding mungkin tidak lengkap | Verifikasi oleh tim berwenang |
| Firestop belum selesai | Integritas fire barrier terdampak | Selesaikan sesuai approved detail |
| Enclosure rusak/korosi | Risiko kerusakan equipment | Deficiency dan evaluasi OEM |

## 11. Contoh checklist
**Ilustrasi pembelajaran — bukan checklist resmi proyek.**
| No. | Item | Referensi | Status | Evidence/remarks |
|---:|---|---|---|---|
| 1 | Tag/nameplate sesuai | Submittal | Open/Pass/Fail | |
| 2 | Lokasi dan orientasi sesuai | Layout | | |
| 3 | Foundation/anchorage diperiksa | Vendor drawing | | |
| 4 | Working clearance tersedia | OEM/layout | | |
| 5 | Tray dan support sesuai | Routing drawing | | |
| 6 | Cable identification tersedia | Cable schedule | | |
| 7 | Grounding/bonding terlihat sesuai | Grounding drawing | | |
| 8 | Penetration/firestop diperiksa | Approved detail | | |
| 9 | Kerusakan fisik dicatat | OEM | | |
| 10 | Deficiency direkam | Project workflow | | |

**Contoh deficiency:** Tag LV-SWG-01; lokasi Electrical Room; label feeder outgoing belum terpasang; referensi panel schedule/labeling requirement; status Open; evidence foto dan lokasi drawing. Tindak lanjut: tim Electrical melengkapi label, lalu dilakukan re-inspection.

## 12. Safety
Patuhi site induction, permit, RA/JSA, toolbox talk, dan LOTO oleh personel berwenang. Anggap equipment berpotensi bertegangan sampai status aman diverifikasi sesuai prosedur. Jangan membuka panel/menyentuh konduktor tanpa otorisasi. Jaga clearance, housekeeping, dan jalur evakuasi; gunakan PPE sesuai bahaya aktual.

## 13. Studi kasus
Panel LV telah terpasang, tetapi bagian depannya terhalang material dan kabel masuk belum memiliki label yang dapat dicocokkan dengan schedule. Catat tag/lokasi, rujuk clearance dan cable schedule, dokumentasikan, buat deficiency, eskalasi, lalu lakukan re-inspection setelah koreksi. Jangan menyatakan accepted hanya karena panel sudah terpasang.

## 14. Knowledge assessment
1. Apa tujuan utama Cx2 Electrical?
2. Mengapa nameplate dibandingkan dengan submittal?
3. Apakah visual grounding membuktikan earth resistance?
4. Apa tindakan saat clearance panel terhalang?
5. Siapa yang boleh melakukan switching/pengujian berisiko?
6. Mengapa revisi drawing harus diperiksa?

**Jawaban:** (1) Verifikasi instalasi terhadap dokumen approved. (2) Memastikan unit yang benar. (3) Tidak, perlu pengujian terpisah. (4) Catat deficiency dan eskalasi. (5) Personel kompeten dan berwenang. (6) Agar inspeksi memakai acuan berlaku.

## 15. Glossary
SLD: Single Line Diagram; cable schedule: daftar identitas/informasi kabel; bonding: penghubung bagian konduktif; anchorage: pengikatan equipment ke struktur; clearance: ruang bebas; deficiency/punch item: temuan yang perlu tindakan; LOTO: Lockout/Tagout; ITP: Inspection and Test Plan.
