[DATA_CENTER_COMMISSIONING_CX1_CX5_FIELD_QUICK_REFERENCE.md](https://github.com/user-attachments/files/37097318/DATA_CENTER_COMMISSIONING_CX1_CX5_FIELD_QUICK_REFERENCE.md)
# DATA CENTER COMMISSIONING — Cx1–Cx5 FIELD QUICK REFERENCE
## Master Flowchart, Discipline Workflows, and Daily Commissioning Template

> **Purpose:** A practical memory aid for understanding the commissioning lifecycle and organizing work as a Commissioning Technician, especially in Controls & Instrumentation (BMS/EPMS).
>
> **Important:** This is a learning and field-reference template, not an approved test procedure. Project Commissioning Plan, contract, specifications, approved ITP, test scripts, method statements, risk assessments, OEM manuals, and Cx Authority instructions govern the actual work. Cx terminology and stage allocation can vary by project.

---

# 1. THE WHOLE COMMISSIONING PROCESS AT A GLANCE

```mermaid
flowchart TD
    A[Design Intent / Owner Project Requirements] --> B[Commissioning Planning]
    B --> C1[Cx1 — Factory Verification / FAT]
    C1 --> G1{Factory evidence and requirements acceptable?}
    G1 -- No --> D1[Record deficiency / resolve / retest]
    D1 --> C1
    G1 -- Yes --> C2[Cx2 — Installation Verification]
    C2 --> G2{Installed correctly and documentation complete?}
    G2 -- No --> D2[Record deficiency / correct / reinspect]
    D2 --> C2
    G2 -- Yes --> C3[Cx3 — Pre-Commissioning & Startup]
    C3 --> G3{Approved readiness conditions met and authorized?}
    G3 -- No --> D3[Hold point / resolve readiness issue]
    D3 --> C3
    G3 -- Yes --> C4[Cx4 — Functional Performance Testing]
    C4 --> G4{Equipment / system performs as specified?}
    G4 -- No --> D4[Record deficiency / troubleshoot / retest]
    D4 --> C4
    G4 -- Yes --> C5[Cx5 — Integrated Systems Testing]
    C5 --> G5{Systems respond correctly together in approved scenarios?}
    G5 -- No --> D5[Record deficiency / coordinate interfaces / retest]
    D5 --> C5
    G5 -- Yes --> H[Final Documentation / Training / Handover]
    H --> I[Operational Readiness]
```

## Memory sentence

**Cx1 = Is the product proven at the factory?**  
**Cx2 = Is it installed correctly at site?**  
**Cx3 = Is it ready and safe for startup?**  
**Cx4 = Does each equipment/system function as designed?**  
**Cx5 = Do the connected systems work together during integrated scenarios?**

| Stage | Main question | Main evidence |
|---|---|---|
| Cx1 — FAT | Does supplied equipment meet specified requirements before delivery? | FAT report, test records, certificates, approved submittals, punch list |
| Cx2 — Installation Verification | Has equipment/system been installed in accordance with approved documents? | Inspection checklist, marked-up drawings, installation records, deficiencies |
| Cx3 — Pre-Commissioning & Startup | Are prerequisites complete and is the system authorized/readied for startup? | Readiness checklist, pre-commissioning records, approved startup records |
| Cx4 — FPT | Does equipment/system perform its intended functions and meet acceptance criteria? | Approved test script, actual readings, trends, alarm records, test report |
| Cx5 — IST | Do multiple systems and interfaces respond correctly to integrated scenarios? | IST script, event timeline, system response evidence, integrated test report |

---

# 2. THE UNIVERSAL WORKFLOW — USE AT EVERY STAGE

```mermaid
flowchart TD
    A[1. Receive scope / assignment] --> B[2. Confirm latest approved documents]
    B --> C[3. Understand requirement and acceptance criteria]
    C --> D[4. Confirm prerequisites, permits and safety controls]
    D --> E{Ready and authorized?}
    E -- No --> F[Stop / hold / escalate / record gap]
    F --> D
    E -- Yes --> G[5. Attend briefing and coordinate stakeholders]
    G --> H[6. Observe or perform only assigned approved activity]
    H --> I[7. Record actual condition, readings and evidence]
    I --> J{Meets approved criteria?}
    J -- Yes --> K[8. Record result and submit evidence]
    J -- No --> L[9. Raise deficiency / NCR as applicable]
    L --> M[10. Assign owner and track corrective action]
    M --> N[11. Re-inspect / retest under approved procedure]
    N --> J
    K --> O[12. Review, sign-off and close documentation]
```

## 12-step memory checklist

1. **Scope** — What equipment, system, tag, room, panel, or interface is assigned?
2. **Documents** — Am I using the latest approved revision?
3. **Requirement** — What does the design/specification require?
4. **Prerequisites** — What must be complete before this activity?
5. **Safety** — What are the hazards, permit requirements, LOTO boundaries, and authorized-person requirements?
6. **Coordination** — Who is leading, witnessing, operating, and approving?
7. **Activity** — What does the approved checklist or test script ask me to inspect/observe?
8. **Evidence** — What actual readings, status, photos, screenshots, trends, or records are required?
9. **Evaluation** — Compare evidence with the approved acceptance criteria.
10. **Deficiency** — If it fails, document facts; do not conceal, guess, or independently change settings.
11. **Retest** — Confirm corrective action and retest only when authorized and prerequisites are restored.
12. **Closeout** — Ensure records, signatures, and open items are tracked.

---

# 3. WHAT EACH DISCIPLINE DOES AT EACH Cx STAGE

The four discipline groups below are a practical organizing model. Actual scope boundaries and responsibilities must be confirmed against the project organization, ITP, and Commissioning Plan.

## 3.1 Electrical

| Stage | Typical commissioning focus | What a technician may inspect / witness / document |
|---|---|---|
| Cx1 — FAT | Switchgear, transformer, UPS, battery system, generator, ATS/STS, PDU/RPP, protection and monitoring features | Review approved FAT scope and results; verify equipment identity/nameplate and documented test evidence; record deviations for the responsible engineer |
| Cx2 — Installation | Equipment placement, access/clearance, cable and busway installation, labeling, earthing/bonding, terminations, interfaces | Visual verification against approved drawings and checklists; verify labels, physical condition, routing, accessibility, and completion records; do not infer electrical test results from visual inspection |
| Cx3 — Pre-Commissioning & Startup | Readiness of electrical equipment and supporting systems | Verify required inspection/test records and readiness documents are available; witness authorized activities; record status and exceptions; switching/energization only by authorized personnel under approved procedures |
| Cx4 — FPT | Individual equipment/system functional performance | Witness approved functional tests; record actual values and status such as alarms, indications, operating modes, and response; compare with approved criteria |
| Cx5 — IST | Integrated power-system response | Witness approved scenarios involving utility/generator, ATS/STS, UPS, distribution, EPMS and relevant cooling/control interfaces; record sequence and timestamps; never initiate failure scenarios independently |

**Electrical memory:** Factory proof → installation condition → readiness → individual function → integrated power response.

## 3.2 Mechanical / HVAC

| Stage | Typical commissioning focus | What a technician may inspect / witness / document |
|---|---|---|
| Cx1 — FAT | Chillers, pumps, CRAH/CRAC, cooling towers, fans, valves, packaged equipment | Review factory test scope, performance evidence, equipment data, control points and deviations |
| Cx2 — Installation | Equipment installation, pipework, supports, insulation, valves, ductwork, drains, access, identification | Visual inspection against approved drawings; verify equipment tags, flow-direction markings, access, supports, insulation condition, and required records |
| Cx3 — Pre-Commissioning & Startup | Mechanical completion and readiness of systems | Verify required flushing/cleaning, pressure/leak-test, water-treatment, balancing, and readiness records as applicable; witness authorized startup activities |
| Cx4 — FPT | Equipment and subsystem performance | Witness approved operation tests; record temperatures, pressures, flow/status and control response where included in the approved script |
| Cx5 — IST | Cooling response across multiple systems | Witness approved scenarios involving cooling plant, pumps, CRAH/CRAC, valves, sensors, BMS, electrical supply and alarms; capture sequence and actual response |

**Mechanical memory:** Factory performance → installed condition → mechanical readiness → equipment function → coordinated cooling response.

## 3.3 Plumbing / Water Systems

| Stage | Typical commissioning focus | What a technician may inspect / witness / document |
|---|---|---|
| Cx1 — FAT | Pumps, tanks, valves, packaged water equipment, treatment equipment | Review factory test reports, material/equipment data, and specified performance evidence |
| Cx2 — Installation | Pipe routes, supports, joints, valves, tanks, drains, labels, access and flow direction | Inspect visible installation against approved drawings; record defects and missing identification; verify test certificates/records are available |
| Cx3 — Pre-Commissioning & Startup | Cleaning, flushing, pressure/leak-test records, water quality and system readiness | Verify approved records and readiness status; witness authorized activities; do not independently pressurize, operate, or modify the system |
| Cx4 — FPT | Pump/valve operation and water-system function | Witness approved functional tests; record actual flow/pressure/level/status where specified by the test script |
| Cx5 — IST | Water-system interaction with cooling, controls, alarms and other relevant systems | Witness approved integrated scenarios and record whether the correct system-level response occurs |

**Plumbing memory:** Factory proof → pipework installed → clean/tested/ready → water-system function → integrated response.

## 3.4 Controls & Instrumentation — BMS / EPMS

This is the key discipline for a Controls & Instrumentation pathway. It connects field devices, control panels, controllers, networks, supervisory software, alarms, trends, and other MEP systems.

| Stage | Typical commissioning focus | What a technician may inspect / witness / document |
|---|---|---|
| Cx1 — FAT | BMS/EPMS panels, controllers, meters, gateways, software, graphics, I/O, communications and control logic | Review approved FAT scripts; verify point lists, I/O mapping, graphics, alarm/trend functions, communications and SOO evidence within the agreed FAT scope |
| Cx2 — Installation | Sensors, transmitters, meters, actuators, control panels, cable, terminals, labels, network and device installation | Verify tag and location, mounting, orientation, wiring/termination records, cable labels, panel identification, network connection details and as-built markups |
| Cx3 — Pre-Commissioning & Startup | Device/controller readiness, point-to-point checks, configuration and communications readiness | Verify approved point-to-point and configuration records; witness authorized calibration/configuration/energization activities; document point status and communication exceptions |
| Cx4 — FPT | Individual points, sequences, alarms, trends, interlocks and control-loop behavior | Witness approved point/sequence tests; compare field indication with controller/BMS/EPMS display; record actual values, alarm behavior, timestamps, trend evidence and test result |
| Cx5 — IST | Cross-system cause-and-effect and integrated control response | Witness approved scenarios involving BMS, EPMS, electrical, HVAC, fire/life-safety interfaces and other systems; record event chronology, commands/statuses, alarms and recovery behavior |

### Controls & Instrumentation — what to remember by layer

```mermaid
flowchart TD
    A[Field Layer] --> B[Control Layer]
    B --> C[Communication Layer]
    C --> D[Supervisory Layer]
    D --> E[Integrated Systems Layer]
    A1[Sensors / meters / switches / actuators] --> A
    B1[DDC / PLC / controllers / I/O] --> B
    C1[Modbus / BACnet / IP / gateways] --> C
    D1[BMS / EPMS graphics, alarms, trends] --> D
    E1[Power + cooling + fire/life safety + operational scenarios] --> E
```

**Field layer:** Is the correct device installed, tagged, located, and connected according to approved documents?  
**Control layer:** Is the correct I/O mapped and is the controller/configuration evidence available?  
**Communication layer:** Is the intended device-to-controller or controller-to-supervisor communication healthy?  
**Supervisory layer:** Are points, graphics, alarms, trends, units, status and timestamps represented correctly?  
**Integrated layer:** Does the intended cross-system response occur in the approved scenario?

### BMS vs EPMS quick recall

| Area | BMS | EPMS |
|---|---|---|
| Main purpose | Monitor/control building and mechanical systems | Monitor electrical power systems and power quality/energy |
| Common assets | Chiller, pump, CRAH/CRAC, fan, valve, temperature/humidity/pressure devices | UPS, generator, ATS/STS, switchgear, transformer, PDU/RPP, power meters |
| Common data | Temperature, humidity, pressure, flow, equipment status, alarms | Voltage, current, frequency, kW, kVA, power factor, energy, breaker/meter status |
| Common interfaces | DDC/PLC, BACnet, Modbus, IP gateways | Power meters, protection devices, UPS/generator interfaces, Modbus, BACnet, SNMP or vendor interfaces |
| Commissioning evidence | Point-to-point, SOO/FPT, alarms, trends, graphics, sequence records | Meter/point verification, status/alarm checks, communications, trends, electrical-system sequence evidence |

> Protocols and point availability depend on the actual equipment, design, licensed options, and approved integration scope. Do not assume every device supports every protocol or point.

---

# 4. ONE EQUIPMENT THROUGH Cx1–Cx5

Example: a CRAH unit. Adapt the same logic to a UPS, pump, generator, meter, or controller.

| Stage | Ask yourself | Example of evidence |
|---|---|---|
| Cx1 | Was this model/type tested and documented at the factory as required? | Factory test report, nameplate, approved submittal |
| Cx2 | Is this exact unit installed correctly at the project site? | Tag, location, mounting, connections, labels, installation checklist |
| Cx3 | Are the required prerequisites complete and is startup authorized? | Readiness records, pre-commissioning records, approved startup record |
| Cx4 | Does this unit perform its specified functions? | Approved test script, actual readings, alarm/status/trend evidence |
| Cx5 | Does this unit respond correctly as part of the wider data center scenario? | Integrated scenario record, event timeline, BMS/EPMS evidence |

**Key distinction:** Cx1–Cx4 progressively verify the product, installation, readiness, and functional performance. Cx5 verifies coordinated behavior across system boundaries. This is a memory model; follow the project's actual stage definitions.

---

# 5. CONTROLS & INSTRUMENTATION FIELD MEMORY — POINT-TO-POINT

Use this as a conceptual checklist, not as an instruction to energize, inject signals, force points, or change controller settings.

```mermaid
flowchart TD
    A[Approved point schedule / I/O list] --> B[Identify point tag and intended function]
    B --> C[Locate field device and control panel]
    C --> D[Check installation / label / wiring records]
    D --> E[Confirm approved point-to-point evidence]
    E --> F[Compare field indication with controller and BMS/EPMS]
    F --> G[Check units, range, status and alarm mapping]
    G --> H[Review trend / timestamp where required]
    H --> I{Evidence meets approved criteria?}
    I -- Yes --> J[Record result and evidence]
    I -- No --> K[Record discrepancy and raise deficiency]
    K --> L[Responsible controls / vendor team investigates]
    L --> M[Authorized correction and approved retest]
    M --> I
```

## Point verification record — fields to capture

- Project / building / area:
- System: BMS / EPMS / other:
- Panel / controller / gateway:
- Point tag:
- Point description:
- Point type: AI / AO / DI / DO / network point (as applicable):
- Field device / equipment:
- Drawing / I/O schedule / SOO reference and revision:
- Expected range, unit, state or behavior (from approved documents):
- Actual field indication:
- Actual controller / BMS / EPMS indication:
- Communication status (if applicable):
- Alarm / trend evidence (if applicable):
- Acceptance criteria reference:
- Result: Pass / Fail / Not Tested / Not Applicable:
- Evidence reference (photo / screenshot / trend / report):
- Deficiency number (if applicable):
- Witness / date / time:
- Remarks:

**Do not use “Pass” just because a value appears on the screen.** Confirm that the correct point, unit, range, state, timestamp, and approved behavior are being evaluated.

---

# 6. FPT VS IST — THE MOST IMPORTANT DISTINCTION

```mermaid
flowchart LR
    A[Cx4 — FPT] --> B[Verify one equipment or subsystem]
    B --> C[Does it perform its own intended function?]
    D[Cx5 — IST] --> E[Verify multiple connected systems]
    E --> F[Do they respond correctly together in the scenario?]
```

| Example | Cx4 — FPT | Cx5 — IST |
|---|---|---|
| UPS | Verify approved UPS functional behavior and indications | Verify approved integrated power scenario and relevant downstream/system interfaces |
| Generator / ATS | Verify individual equipment functions within approved test scope | Verify coordinated source-transfer scenario and required downstream response |
| CRAH | Verify unit operation, alarms, controls and performance within scope | Verify cooling response as part of an integrated power/cooling scenario |
| BMS | Verify individual points, graphics, alarms, trends and SOO | Verify BMS response and coordination with other systems |
| EPMS | Verify meter/status/alarm/communication points | Verify integrated electrical event visibility and required system interactions |

Do not initiate utility loss, equipment trips, fire signals, breaker operations, control overrides, or other failure simulations yourself. Such scenarios require approved scripts, authorization, risk assessment, coordination, and competent personnel.

---

# 7. DAILY FIELD WORK TEMPLATE

## A. Daily assignment

| Field | Entry |
|---|---|
| Project / site | |
| Date / shift | |
| Cx stage | Cx1 / Cx2 / Cx3 / Cx4 / Cx5 |
| Discipline | Electrical / Mechanical / Plumbing / Controls & Instrumentation |
| System / equipment | |
| Equipment tag / panel / location | |
| Assigned activity | |
| Lead / supervisor | |
| Vendor / subcontractor | |
| Approved procedure / checklist no. and revision | |

## B. Before the activity

- [ ] I understand the scope and my assigned role.
- [ ] Latest approved drawing / checklist / test script is available.
- [ ] Acceptance criteria are identified from an approved source.
- [ ] Prerequisites and hold points are understood.
- [ ] Permit, risk assessment, toolbox talk and safety controls are confirmed as applicable.
- [ ] LOTO / isolation boundaries are understood where applicable.
- [ ] Required competent and authorized personnel are present.
- [ ] Instruments are suitable and calibration status is valid where required.
- [ ] Required stakeholders and witnesses are coordinated.
- [ ] The activity is approved to proceed.

**If a safety control, prerequisite, approval, or acceptance criterion is unclear: stop and ask the responsible lead.**

## C. During the activity

| Time | Equipment / point | Activity / observation | Expected requirement reference | Actual result / reading | Evidence reference | Remark |
|---|---|---|---|---|---|---|
| | | | | | | |
| | | | | | | |
| | | | | | | |

## D. After the activity

- [ ] Actual results recorded, not just Pass/Fail.
- [ ] Photos / screenshots / trends / reports labeled and referenced.
- [ ] Deficiencies recorded factually.
- [ ] Open items assigned to the responsible party.
- [ ] Retest requirement and status identified.
- [ ] Test sheet / checklist updated.
- [ ] Witness and reviewer sign-off obtained as required.
- [ ] Equipment and work area left in the agreed safe condition.
- [ ] Next action communicated to the lead.

## E. Daily learning reflection

1. What system/equipment did I learn about today?
2. Which Cx stage was involved, and why?
3. What document did I use?
4. What did I inspect, witness, or record?
5. What abnormality or deficiency did I observe?
6. What did I learn from the engineer/vendor/technician?
7. What do I need to study or clarify before the next activity?

---

# 8. DEFICIENCY / PUNCH LIST MEMORY TEMPLATE

A deficiency report should describe an observable fact, not an assumption or accusation.

| Field | Entry |
|---|---|
| Deficiency ID | |
| Date / time | |
| Cx stage / discipline | |
| System / equipment tag | |
| Location | |
| Drawing / specification / procedure reference | |
| Requirement / expected condition | |
| Observed condition / actual evidence | |
| Impact / risk (as assessed by responsible team) | |
| Photo / screenshot / evidence reference | |
| Responsible party | |
| Corrective action proposed by responsible party | |
| Target date / status | |
| Re-inspection / retest reference | |
| Closure approval | |

### Good description example

“Panel label for point tag [tag] is not visible at the inspected location. The approved drawing [drawing number, revision] identifies the point at [location]. Photo [evidence ID] attached. Refer to the responsible controls lead for correction and re-inspection.”

Avoid writing “BMS rusak” or “wiring salah” unless evidence and competent investigation establish that conclusion.

---

# 9. DOCUMENTS TO RECOGNIZE QUICKLY

| Document | Why it matters |
|---|---|
| Owner's Project Requirements (OPR) / Employer's Requirements | Describes owner needs and required outcomes |
| Basis of Design (BoD) / Design Narrative | Explains design approach and intent |
| Commissioning Plan | Defines project commissioning approach, roles and process |
| ITP / Inspection and Test Plan | Identifies inspections, tests, stages, hold/witness points and records |
| Approved shop drawings / IFC drawings | Reference for intended installation |
| Single Line Diagram (SLD) | Electrical distribution architecture |
| P&ID / flow diagrams | Mechanical and water process arrangement |
| Equipment submittal / datasheet | Equipment specification and approved configuration |
| I/O schedule / point list | Defines control and monitoring points |
| Instrument index / loop diagram | Identifies instruments and loop connections |
| Sequence of Operation (SOO) | Defines intended control sequence |
| Cause & Effect Matrix | Defines required response to specified inputs/events |
| Network architecture / communication schedule | Defines intended control-system communication arrangement |
| FAT / SAT / pre-commissioning / FPT / IST scripts | Defines approved test method and evidence requirements |
| Calibration / test certificates | Provides traceable evidence where required |
| As-built drawings | Records final installed configuration |
| Deficiency / punch list | Tracks outstanding issues and closure |
| O&M manuals / training records | Supports handover and operations |

**Revision discipline:** Always record the document number and revision used. If two documents conflict, do not choose one yourself; raise the conflict through the project's document-control and engineering process.

---

# 10. QUICK DECISION TREE — SHOULD I PROCEED?

```mermaid
flowchart TD
    A[Have I received an assigned activity?] -->|No| B[Clarify scope with lead]
    A -->|Yes| C[Do I have the latest approved procedure and criteria?]
    C -->|No| D[Request approved documents; do not improvise]
    C -->|Yes| E[Are prerequisites and safety controls complete?]
    E -->|No| F[Hold activity and escalate]
    E -->|Yes| G[Am I competent and authorized for this task?]
    G -->|No| H[Observe only if permitted; request authorized personnel]
    G -->|Yes| I[Proceed only within approved scope]
    I --> J[Record actual evidence]
    J --> K[Pass / Fail / Not Tested / Hold based on criteria]
```

---

# 11. COMMON MISTAKES TO AVOID

1. Treating Cx stages as identical on every project without checking the project plan.
2. Starting a test before prerequisites, permits, approvals, and safety controls are ready.
3. Using an obsolete drawing, I/O list, or test script.
4. Assuming visual inspection proves electrical continuity, insulation integrity, calibration, or functional performance.
5. Recording only “Pass” without actual readings or evidence.
6. Confusing Cx4 equipment-level FPT with Cx5 integrated system testing.
7. Changing controller settings, alarm limits, protection settings, or network configuration without authorization.
8. Forcing points, bypassing interlocks, simulating failures, or operating breakers without approved authority and procedure.
9. Closing a deficiency without objective re-inspection/retest evidence and required approval.
10. Treating a screenshot as sufficient evidence without confirming tag, units, timestamp, range, and context.
11. Assuming BMS and EPMS have identical functions or that all points are available.
12. Signing a test record for work that you did not witness or cannot verify.

---

# 12. POCKET SUMMARY — READ THIS BEFORE EVERY SHIFT

## Cx1–Cx5 in five lines

- **Cx1:** Verify factory product and documented factory test evidence.
- **Cx2:** Verify site installation against approved documents.
- **Cx3:** Verify pre-commissioning readiness and authorized startup prerequisites.
- **Cx4:** Verify individual equipment/system functional performance.
- **Cx5:** Verify integrated response across connected systems.

## Four discipline lenses

- **Electrical:** Power equipment, distribution, protection, backup power, electrical measurements and EPMS interfaces.
- **Mechanical:** Cooling equipment, air/water movement, HVAC controls and BMS interfaces.
- **Plumbing:** Water supply/return, tanks, pumps, valves, drainage, water quality and relevant controls.
- **Controls & Instrumentation:** Field devices, sensors, meters, I/O, controllers, communications, graphics, alarms, trends, SOO, BMS/EPMS and system interfaces.

## The technician's operating habit

**Read → Understand → Confirm readiness → Work within authorization → Observe/measure → Record evidence → Compare with criteria → Report deficiency → Retest → Close records.**

## One final rule

If you cannot identify the approved requirement, acceptance criterion, safe boundary, or person authorizing the activity, **do not guess and do not proceed independently**. Pause and clarify with the responsible Commissioning Lead / Cx Authority / engineer.
