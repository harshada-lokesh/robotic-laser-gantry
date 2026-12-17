# Automated Robotic Laser Hair Removal Gantry System (ME560)

Electromechanical architecture, 3D CAD design, closed-loop sensing and safety control flow, operator console UI prototype, and 5-year pro forma financial model for a 5-axis automated robotic laser hair removal gantry system developed for **ME560** at Boston University.

## System Overview

The system automates planar and contoured treatment delivery over a **12" × 24"** scan region while keeping the laser wand perpendicular ($\perp$) to curved skin surfaces and enforcing continuous hardware/software safety interlocks.

### Key Performance Targets
- **Positioning Accuracy (X/Y):** $\pm 0.010"$
- **Wand Orientation Limit:** $< 1.5^\circ$ tilt error relative to local skin normal
- **Contact Force Window:** $0.4 - 0.6\text{ lb}$ ($0.50 \pm 0.10\text{ lb}$ target)
- **Nominal Session Profile:** 800 spots in ~13m 24s (~1.0 s pulse + alignment per point)

---

## Electromechanical Architecture

### Actuation & Mechanics
| Subsystem | Component / Model | Key Spec |
| :--- | :--- | :--- |
| **X / Y Linear Axes** | StepperOnline `17HS19-2004S1` | NEMA 17 steppers, GT2 6 mm belts & 20T pulleys (`Gates` / `ZYLtech`) |
| **Z Vertical Lift Stages** | StepperOnline `24HP39-5004S` | Dual NEMA 24 steppers, 400 mm vertical rails |
| **Rotary / Wrist Stage** | StepperOnline `17HS15-1684S-PG5` | NEMA 17 with 5:1 planetary gearbox (higher torque & $0.36^\circ$/step resolution) |
| **Motor Drivers** | StepperOnline `DM542T` (×6) | Digital stepper drivers, 18–50 VDC, microstepping up to 25,600 steps/rev |
| **Structural Frame & Rails** | `HIWIN` MGN12H & `McMaster-Carr 8975K132` | 600 mm X-rail, 350 mm Y-rails, 1" × 2" 6061-T6 aluminum crossbeam |

### Sensor Fusion & Safety
- **3D Surface Normal Alignment:** Triad of non-collinear **`VL53L0X`** Time-of-Flight (ToF) sensors around the wand bracket computes the local surface plane and outward normal vector ($\mathbf{v}_1 \times \mathbf{v}_2$) to drive perpendicular wrist alignment within $1.5^\circ$.
- **Contact Verification:** **`FX292X`** compression load cell verifies $0.4 - 0.6\text{ lb}$ contact force before enabling laser firing.
- **Position & Homing:** **`AMT102-V`** encoders and **`EE-SX670`** optical homing switches.
- **Patient Motion Monitoring:** Overhead **`Intel RealSense D415`** depth camera maps the workspace and immediately pauses laser firing if excessive patient movement is detected.
- **Hardware E-Stop:** **`Shopcorp XB2-BS542`** latching 22 mm mushroom button (NC) independently cuts laser power and disables all six `DM542T` drivers.

---

## Operator Interface Workflow (`LaserScan Console`)

Dark-mode, 4-stage clinical touchscreen interface (designed for a `Waveshare 7" HDMI IPS` capacitive display):
1. **Setup:** Select Body Region, Skin Type (I–VI), Hair Color, and Thickness to auto-populate wavelength, pulse width, spot count, and estimated time.
2. **Calibrate:** View 3D contour grid (`Flat` to `Curved`), scan progress, max height/wrist tilt, and pre-treatment safety checklist (eye protection confirmation required).
3. **Treat:** Monitor live shot-grid progress (`Done`, `Current`, `Pending`), contact force, wand tilt angle, and X/Y coordinates.
4. **Summary:** Review completed coverage, average force, max tilt, flagged/failed spots, and export session reports.

---

## Financial Summary & ROI

Pro forma analysis evaluated at a **15% discount rate ($R = 15\%$)** over 5 years:
- **Initial Investment ($C_0$):** **$31,750.00**
  - Itemized Hardware BOM: **$1,750.00** (includes $705.00 mechanical, bed, enclosure & console hardware)
  - Engineering Labor: **$30,000.00** (120 hrs @ $250/hr across Tasks 1–5)
- **Annual Labor Savings:** **$25,000/yr** (500 hrs/yr saved across 2,000 treatments/yr at $50/hr)
- **Net Present Value (NPV):** **+$43,139.02**
- **Payback Period:** **1.41 years**
- **Year-1 ROI:** **70.87%**

---

## Repository Structure

```text
├── cad/                    # SolidWorks assemblies, part files, drawings, and renders
├── control-and-sensors/    # System control flowcharts, ToF normal math, motor/sensor specs
├── ui-console/             # Figma prototype exports and 4-stage UI screen renders
├── financials-and-bom/     # Itemized hardware BOM and 5-year pro forma / NPV model
├── presentation/           # ME560 Final Design Review (FDR) slide deck and speaker notes
└── README.md
