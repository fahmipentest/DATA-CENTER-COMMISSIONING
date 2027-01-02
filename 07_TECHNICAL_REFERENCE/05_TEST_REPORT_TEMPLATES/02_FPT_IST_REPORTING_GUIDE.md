# FPT and IST Reporting Guide

## 1. Tujuan laporan

Laporan harus menunjukkan apa yang diuji, mengapa diuji, kondisi awal, prosedur yang digunakan, expected behavior, actual response, evidence, deficiency, retest, dan approval.

## 2. FPT — Functional Performance Test

FPT memverifikasi fungsi dan kinerja equipment/system terhadap persyaratan yang disetujui. Contoh area yang mungkin diuji bergantung pada scope:
- Equipment operating modes.
- Local/remote control behavior.
- Start/stop command and status feedback.
- Alarm and indication.
- Control sequence and interlocks.
- Operating parameter and performance.
- BMS/EPMS monitoring and point behavior.

Laporan FPT sebaiknya menyertakan:
- Equipment/system boundary.
- Approved SOO atau test procedure reference.
- Preconditions dan operating mode.
- Expected result per test step.
- Actual result/value dan timestamp.
- BMS/EPMS screenshot atau trend reference jika relevan.
- Instrument ID dan calibration traceability.
- Deficiency dan retest reference.

## 3. IST — Integrated Systems Testing

IST mengevaluasi respons beberapa sistem yang saling berinteraksi dalam skenario terintegrasi yang telah direncanakan dan disetujui.

Laporan IST sebaiknya menyertakan:
- Scenario ID dan objective.
- Systems/equipment in scope.
- Approved cause-and-effect / sequence reference.
- Preconditions dan boundary.
- Roles, communication, safety controls, and stop criteria.
- Expected sequence and response.
- Actual event chronology with synchronized timestamps where available.
- BMS/EPMS, equipment, and operator evidence.
- Deviations, deficiency IDs, and retest results.

## 4. FPT vs IST

| Aspect | FPT | IST |
|---|---|---|
| Fokus | Fungsi/performa equipment atau sistem | Interaksi antar sistem |
| Boundary | Equipment/subsystem sesuai test scope | Beberapa sistem dan interface |
| Bukti | Nilai, status, response, trend, alarm | Timeline, sequence, inter-system response, event logs |
| Pertanyaan utama | Apakah fungsi sistem bekerja sesuai requirement? | Apakah sistem-sistem bekerja bersama sesuai skenario? |

## 5. Event chronology example

| Time Stamp | Source | Event / Observation | Expected Response | Actual Response | Evidence |
|---|---|---|---|---|---|
| 10:00:00 | Test controller | Scenario authorized to begin | Per approved script | | |
| 10:00:xx | System A | Event observed | Per approved C&E | | |
| 10:00:xx | BMS/EPMS | Alarm/status received | Per approved alarm matrix | | |
| 10:00:xx | System B | Response observed | Per approved sequence | | |

Times above are placeholders. Real records should use actual timestamps and identify clock source/time synchronization status.

## 6. Reporting quality checks

- Expected criteria have an approved source.
- Actual results are not replaced by assumptions.
- Units and timestamps are included where relevant.
- Evidence can be opened and traced.
- Instrument details are recorded where applicable.
- Deviations are linked to deficiency IDs.
- Retest results are separate and traceable.
- Final status and approval are clear.

## 7. Safety boundary

Do not create or execute failure scenarios, power interruption, loss-of-cooling, fire alarm interface, emergency shutdown, or protection operation merely to populate an IST report. Such activities require approved scenario, written authorization, risk assessment, operational coordination, and qualified supervision.
