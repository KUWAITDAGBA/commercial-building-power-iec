# Commercial Building Power Distribution Design (`230/400V, 50Hz` — IEC / BS 7671)

A practical electrical design package for a small commercial office building, following **IEC 60364 / BS 7671** (`230V` single-phase / `400V` three-phase, `50 Hz`).

Built as **Project 1** of my 90-day Power Systems portfolio sprint.

---

## Project Scope
- **System:** `400V / 230V`, 3-phase + Neutral + Earth, `50 Hz`
- **Supply:** Utility feed + backup diesel generator with Automatic Transfer Switch (ATS)
- **Key Deliverables:**
  - Load schedule (lighting, sockets, HVAC, IT/server room, pumps) with demand & diversity factors
  - Main transformer / supply & generator sizing
  - Cable & circuit breaker sizing (MCB / MCCB) with derating & voltage-drop checks
  - Single-Line Diagram (SLD) exported to PDF & DXF
  - Load-flow / voltage-drop verification using Python (`pandapower`)
  - Final design summary report (PDF)

---

## Folder Structure
```text
commercial-building-power-iec/
├── 01_calculations/   # Load schedule, cable & breaker sizing (Sheets/Excel/Python)
├── 02_drawings/       # Single-Line Diagrams (PDF + DXF/CAD)
├── 03_simulation/     # pandapower Python scripts, notebooks & plots
└── 04_report/         # Final PDF design package
```

---

## Progress Checklist
- [ ] Building assumptions & load list
- [ ] Load schedule (connected vs. demand load)
- [ ] Supply, transformer & backup generator sizing
- [ ] Cable & breaker sizing + voltage-drop check (`IEC / BS 7671`)
- [ ] Earthing / grounding arrangement notes
- [ ] Single-Line Diagram (SLD) drafted & exported
- [ ] `pandapower` voltage-drop & loading check
- [ ] Final PDF report & screenshots embedded here

---

## Tools Used
- **LibreCAD / AutoCAD 2D** — SLD drafting
- **Google Sheets / Excel** — engineering calculation sheets
- **Python (`pandapower`)** — network modeling & verification
