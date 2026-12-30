[03_CX2_PLUMBING_INSTALLATION_VERIFICATION.md](https://github.com/user-attachments/files/37012549/03_CX2_PLUMBING_INSTALLATION_VERIFICATION.md)
# Cx2 Plumbing — Installation Verification

## 1. Pendahuluan
Cx2 Plumbing memverifikasi instalasi sistem air/plumbing dalam lingkup proyek data center: water tank, pump package, distribution piping, valve, water treatment, drainage, sump, dan leak detection interface. Pembagian scope plumbing, mechanical, dan fire protection berbeda antarproyek; ikuti scope matrix dan Commissioning Plan.

## 2. Gambaran sistem
```mermaid
flowchart TD
 S[Water Source] --> T[Storage Tank] --> P[Pump Package]
 P --> D[Distribution Piping] --> U[Water Use / Equipment]
 U --> DR[Drainage] --> SU[Sump / Discharge]
 D --> LD[Leak Detection Interface]
```
Diagram konseptual; konfigurasi aktual dapat memiliki filtration, treatment, redundant pumps, atau jalur terpisah.

## 3. Tujuan
Memastikan material/equipment sesuai dokumen; lokasi, orientasi, support, slope, valve, koneksi, drain, dan akses terpasang sesuai desain; identifikasi dapat ditelusuri; deficiency dan evidence terdokumentasi.

## 4. Dokumen referensi
| Dokumen | Kegunaan |
|---|---|
| Plumbing layout | Lokasi/jalur |
| P&ID | Hubungan sistem, valve, instrument |
| Piping isometric/routing | Detail pipa |
| Pipe support drawings | Support |
| Valve schedule | Jenis/tag/posisi valve |
| Tank/pump datasheet | Persyaratan equipment |
| Material submittal/certificates | Material traceability |
| Drainage drawings | Jalur drain |
| Water treatment specification | Persyaratan treatment |
| Leak detection layout | Lokasi sensor/kabel |
| Approved ITP/checklist/OEM manuals | Inspeksi dan pemasangan |

## 5. Proses verifikasi

### 5.1 Persiapan dan material
Tentukan batas sistem; review revisi drawing, P&ID, ITP, datasheet, dan material submittal. Periksa material, size/rating, marking, kondisi pipa/fitting/flange/gasket/valve, korosi, penyok, retak, kontaminasi, serta perlindungan ujung pipa. Jangan mengidentifikasi material hanya berdasarkan warna; gunakan marking dan traceability document.

### 5.2 Piping installation
Periksa routing/elevasi/slope bila disyaratkan, support/hanger/anchor/guide, penetrasi, valve tag dan orientasi, flow direction, flange/joint yang terlihat, akses valve, insulation/cladding bila termasuk scope, line marking, dan firestop sesuai approved detail.

### 5.3 Tank dan pump package
**Tank:** lokasi, foundation, anchorage, access, manhole, vent, overflow, drain, level interface, nozzle connection, tag, dan akses pembersihan.  
**Pump:** tag/model, foundation, anchorage, access, suction/discharge connection, valve, strainer, flexible connector, support, serta kondisi casing/motor. Walkdown visual tidak membuktikan alignment atau performa pompa.

### 5.4 Drainage dan sump
Periksa jalur drain, floor/trench drain, sump location, cover/grating, slope sesuai detail, sump pump/level interface, obstruction, dan discharge interface. Jangan menyimpulkan kapasitas atau fungsi drain hanya dari tampilan.

### 5.5 Water treatment dan leak detection
Periksa treatment skid, filter, dosing equipment, accessory, piping/valve access, sample/drain point bila disyaratkan. Periksa leak detection cable/sensor terhadap layout, routing, panel, label, dan interface BMS bersama Controls bila termasuk scope.

## 6. Pengujian terpisah
Pressure/leak test, flushing, cleaning, disinfection, water quality test, pump test, drain test, dan leak detection functional test mengikuti ITP dan prosedur approved. Jangan menentukan tekanan, durasi, chemical concentration, atau acceptance limit sendiri. Visual inspection bukan pengganti test record.

## 7. Peran Commissioning Technician
Periksa terhadap drawing/P&ID; telusuri line/equipment tag; amati support, valve, slope, akses, dan koneksi; catat temuan/evidence; koordinasikan interface; pantau corrective action/re-inspection. Jangan mengoperasikan valve/pump atau membuka sistem bertekanan tanpa otorisasi.

## 8. Tools
P&ID/drawing, checklist, camera, flashlight, inspection mirror, measuring tape/laser meter, line list, dan PPE. Pressure gauge, flow meter, water-quality instrument, dan alat uji lain digunakan personel kompeten sesuai prosedur dan kalibrasi yang dipersyaratkan.

## 9. Acceptance criteria
Gunakan approved drawings, specifications, material submittals, OEM manuals, ITP, dan prosedur proyek. Jangan mengarang pressure, slope, flow, water quality, atau installation tolerance.

## 10. Common deficiencies
| Temuan | Dampak potensial | Tindak lanjut |
|---|---|---|
| Line tag tidak ada | Sulit identifikasi | Lengkapi sesuai line list |
| Valve salah orientasi | Operasi tidak sesuai | Verifikasi P&ID |
| Pipe support kurang | Beban tidak sesuai | Review support drawing |
| Pipa rusak/terkontaminasi | Risiko kebocoran/kualitas | Evaluasi dan koreksi |
| Drain terhalang | Genangan | Bersihkan/koreksi |
| Tank access terhalang | Maintenance sulit | Pulihkan akses |
| Sump interface tidak lengkap | Drain system belum siap | Verifikasi interface |
| Leak detection salah rute | Area tidak terpantau | Koreksi sesuai layout |
| Insulation rusak | Kondensasi/kehilangan energi | Perbaiki sesuai spesifikasi |

## 11. Contoh checklist
**Ilustrasi pembelajaran — bukan checklist resmi proyek.**
| No. | Item | Referensi | Status | Evidence |
|---:|---|---|---|---|
| 1 | Material/line ID sesuai | Submittal/line list | Open/Pass/Fail | |
| 2 | Routing/elevasi sesuai | Drawing | | |
| 3 | Pipe support sesuai | Support drawing | | |
| 4 | Valve tag/orientation sesuai | P&ID/schedule | | |
| 5 | Flow marking tersedia | Specification | | |
| 6 | Tank/pump location/access sesuai | Layout/OEM | | |
| 7 | Drainage/sump diperiksa | Drainage drawing | | |
| 8 | Leak detection installation diperiksa | Layout | | |
| 9 | Penetration/firestop diperiksa | Approved detail | | |
| 10 | Deficiency direkam | Workflow | | |

**Contoh deficiency:** Line DR-02, service corridor; label drain line belum terpasang; referensi approved identification specification; status Open; tim terkait memasang label dan meminta re-inspection.

## 12. Safety
Waspadai tekanan tersimpan, air panas/dingin, chemical treatment, permukaan licin, dan confined space. Jangan membuka flange/fitting pada sistem bertekanan tanpa isolasi/prosedur. Entry ke tank/sump memerlukan prosedur dan izin confined-space. Terapkan LOTO/permit dan PPE sesuai risk assessment.

## 13. Studi kasus
Valve terpasang, tetapi flow arrow pada body berlawanan dengan arah aliran P&ID. Catat valve tag/line number, cocokkan revisi P&ID dan valve schedule, foto kondisi, buat deficiency, eskalasi, lalu re-inspect setelah koreksi yang disetujui.

## 14. Knowledge assessment
1. Mengapa warna pipa saja tidak cukup untuk memastikan material?
2. Apa fungsi P&ID?
3. Apakah visual inspection membuktikan pressure test lulus?
4. Mengapa akses manhole perlu diperiksa?
5. Risiko valve salah orientasi?

**Jawaban:** (1) Perlu marking dan traceability. (2) Menunjukkan hubungan komponen/aliran. (3) Tidak, perlu test terpisah. (4) Untuk inspeksi/pembersihan/maintenance aman. (5) Fungsi sistem dapat tidak sesuai desain.

## 15. Glossary
P&ID: Piping and Instrumentation Diagram; line number: identitas jalur; pipe support: penopang pipa; sump: bak penampung; overflow: jalur limpasan; strainer: penyaring partikel; pressure test: pengujian integritas sesuai prosedur; leak detection: deteksi kebocoran.
