[02_CX2_MECHANICAL_INSTALLATION_VERIFICATION.md](https://github.com/user-attachments/files/37012522/02_CX2_MECHANICAL_INSTALLATION_VERIFICATION.md)
# Cx2 Mechanical — Installation Verification

## 1. Pendahuluan
Cx2 Mechanical memverifikasi pemasangan peralatan dan sistem mekanikal data center terhadap approved drawings, submittals, spesifikasi, dan persyaratan OEM. Pemeriksaan mencakup kondisi equipment, lokasi, foundation, anchorage, clearance, piping/ducting, support, insulation, akses, dan interface.

Dalam repository ini Cx2 berarti Installation Verification; pembagian aktual mengikuti Commissioning Plan dan ITP proyek.

## 2. Gambaran sistem
```mermaid
flowchart LR
 IT[IT Room / Rack] --> CRAH[CRAH / Cooling Unit]
 CRAH --> CHW[Chilled Water Loop]
 CHW --> P[CHW Pumps]
 P --> CH[Chiller]
 CH --> HR[Heat Rejection]
```
Konfigurasi aktual dapat berupa chilled water, DX, air-cooled/water-cooled chiller, atau kombinasi. Equipment umum: chiller, CRAH/CRAC, pump, cooling tower, heat exchanger, AHU, ducting, piping, valve, strainer, flexible connector, vibration isolator, dan support.

## 3. Tujuan
Memastikan equipment sesuai tag/model/submittal; kondisi fisik baik; lokasi, orientasi, foundation, anchorage, dan clearance benar; piping/ducting/support/valve terpasang sesuai dokumen; interface dapat ditelusuri; deficiency tercatat dan ditindaklanjuti.

## 4. Dokumen
| Dokumen | Kegunaan |
|---|---|
| Mechanical layout | Lokasi equipment dan jalur |
| P&ID | Hubungan equipment, pipa, valve, instrument |
| Vendor drawings/datasheets | Detail pemasangan, kapasitas, clearance |
| Piping isometric/routing | Rute dan konfigurasi pipa |
| Pipe support drawings | Tipe dan lokasi support |
| Ducting layout | Rute/ukuran duct |
| Valve schedule | Identitas/jenis valve |
| Insulation specification | Material dan pemasangan insulation |
| Approved ITP/checklist | Inspection point/record |
| OEM manual, method statement, RA | Persyaratan dan kontrol kerja |

## 5. Proses verifikasi

### 5.1 Persiapan dan kondisi fisik
Identifikasi equipment tag dan batas sistem; review revisi dokumen; koordinasikan akses. Periksa nameplate, serial/model/tag, casing, coil, fin, fan guard, panel, nozzle, accessories, korosi, kebocoran, kontaminasi, dan kerusakan transportasi. Ikuti OEM untuk penyimpanan dan perlindungan.

### 5.2 Lokasi, foundation, anchorage
Bandingkan lokasi/orientasi dengan layout; periksa foundation/plinth, anchorage, vibration isolator, level/alignment evidence sesuai dokumen, service clearance, akses filter/coil/motor/panel, drainage, serta potensi konflik dengan instalasi lain.

### 5.3 Piping
Periksa material/ukuran sesuai drawing; rute/elevasi/slope bila disyaratkan; pipe support, anchor, guide; arah aliran dan orientasi valve terhadap P&ID; flange/gasket/coupling/flexible connector; akses valve; insulation/vapor barrier; line identification; dan indikasi kerusakan/kebocoran. Visual inspection bukan pengganti pressure/leak test, flushing, atau cleaning.

### 5.4 Ducting dan airflow components
Periksa ukuran/rute duct, hanger/support, joint, flexible connector, vibration isolation, access door, damper, insulation, sealing, dan obstruction yang terlihat. Fire/smoke damper serta fire barrier interface harus sesuai approved detail dan koordinasi disiplin terkait.

### 5.5 Equipment-specific focus
| Equipment | Fokus |
|---|---|
| Chiller | Foundation, anchorage, clearance, piping/electrical/control interface, ventilation/access |
| CRAH/CRAC | Posisi, level, anchorage, coil/piping, condensate drain, filter/fan access |
| Pump | Foundation, alignment evidence, coupling guard, suction/discharge, support, access |
| Cooling tower | Structure/foundation, access, water piping, fan assembly condition |
| Heat exchanger | Orientation, support, piping, service clearance, tag |
| AHU | Foundation, access door, filter/coil/fan access, duct connection, drain |
| Ducting | Routing, support, joints, insulation, damper, access |

## 6. Pengujian terpisah
Pressure/leak test, flushing/cleaning, water treatment, pump alignment, vibration, airflow/water-flow measurement, startup, dan functional testing diatur dalam ITP/prosedur tersendiri. Cx2 walkdown tidak membuktikan hasil pengujian. Jangan menetapkan sendiri pressure, duration, flow, vibration, atau toleransi.

## 7. Peran Commissioning Technician
Review dokumen; walkdown; verifikasi tag, arah aliran, akses, support, dan interface; catat temuan/evidence; koordinasi antar-disiplin; monitor corrective action dan re-inspection. Jangan mengubah instalasi atau mengoperasikan equipment tanpa otorisasi.

## 8. Tools
Approved drawings/P&ID, checklist, camera, flashlight, measuring tape/laser meter, spirit level, inspection mirror, dan PPE. Pressure/flow/vibration/alignment instruments digunakan personel kompeten sesuai prosedur dan status kalibrasi yang dipersyaratkan.

## 9. Acceptance criteria
Acuan: approved project specifications, vendor drawings, OEM manuals, ITP, dan project standards. Jangan mengarang alignment tolerance, slope, pressure, flow, vibration, atau clearance.

## 10. Common deficiencies
| Temuan | Dampak | Tindak lanjut |
|---|---|---|
| Tag/model tidak cocok | Salah equipment | Verifikasi submittal |
| Service clearance kurang | Maintenance terhambat | Review layout |
| Pipe support tidak sesuai | Beban pada pipa/nozzle | Review support drawing |
| Valve salah orientasi | Operasi tidak sesuai | Verifikasi P&ID |
| Pipa tidak berlabel | Sulit identifikasi | Lengkapi label |
| Insulation/vapor barrier rusak | Kondensasi/kehilangan energi | Perbaiki sesuai spesifikasi |
| Drain tidak sesuai desain | Risiko genangan | Review detail |
| Flexible connector salah | Stress/getaran | Verifikasi vendor detail |
| Access door terhalang | Maintenance sulit | Hilangkan obstruction |

## 11. Contoh checklist
**Ilustrasi pembelajaran — bukan checklist resmi proyek.**
| No. | Item | Referensi | Status | Evidence |
|---:|---|---|---|---|
| 1 | Tag/model/nameplate sesuai | Submittal | Open/Pass/Fail | |
| 2 | Lokasi/orientasi sesuai | Layout | | |
| 3 | Foundation/anchorage diperiksa | Vendor drawing | | |
| 4 | Service clearance tersedia | OEM | | |
| 5 | Pipe support sesuai | Support drawing | | |
| 6 | Valve/flow direction sesuai | P&ID | | |
| 7 | Piping identification tersedia | Specification | | |
| 8 | Insulation/vapor barrier diperiksa | Specification | | |
| 9 | Drain/access diperiksa | Drawing | | |
| 10 | Deficiency dicatat | Workflow | | |

**Contoh deficiency:** CHWP-01, Mechanical Plant Room; pipe support belum terpasang sesuai detail support drawing; status Open; tim Mechanical menyelesaikan support, lalu Commissioning melakukan re-inspection.

## 12. Safety
Waspadai rotating equipment, sharp edges, elevated work, lifting, stored energy, permukaan panas/dingin, refrigerant, dan chemical. Jangan melepas guard atau membuka equipment tanpa izin. Patuhi permit, RA/JSA, LOTO, batas akses, dan PPE. Jangan berdiri di bawah suspended load.

## 13. Studi kasus
CRAH terpasang sesuai layout, tetapi akses menarik filter terhalang pipa. Catat tag/lokasi, periksa vendor drawing/service clearance, dokumentasikan konflik, buat deficiency, koordinasikan solusi yang disetujui, lalu re-inspect setelah koreksi. Jangan memindahkan instalasi sendiri.

## 14. Knowledge assessment
1. Bedakan visual inspection piping dengan pressure test.
2. Mengapa pipe support harus dibandingkan dengan drawing?
3. Dampak service clearance tidak memadai?
4. Dokumen untuk memahami valve dan aliran?
5. Bolehkah technician mengubah routing sendiri?

**Jawaban:** (1) Visual melihat kondisi; pressure test menguji integritas sesuai prosedur. (2) Memastikan konfigurasi/beban sesuai desain. (3) Operasi dan maintenance terganggu. (4) P&ID dan dokumen pendukung. (5) Tidak, perubahan harus disetujui.

## 15. Glossary
P&ID: Piping and Instrumentation Diagram; CRAH: Computer Room Air Handler; CRAC: Computer Room Air Conditioner; CHW: Chilled Water; vibration isolator: pengurang transmisi getaran; flexible connector: sambungan fleksibel; vapor barrier: penghambat uap air.
