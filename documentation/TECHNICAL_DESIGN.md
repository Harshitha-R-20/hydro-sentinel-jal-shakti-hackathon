# Hydro-Sentinel: Engineering design notes

## 1. Scope and design maturity

The supplied presentations document an **engineering proposal** for a self-powered floating river monitoring node. The 2026 IWMI submission includes concept sketches and a Blender model. The included prototype document describes a **web simulation**, not an instrumentation or field data log. No tested physical prototype, code repository, independent laboratory report or field validation data were supplied.

## 2. Main subsystems

### Flotation, anchoring and river deployment

- Modular trimaran configuration using PVC/HDPE components, central hull and transverse supports.
- Proposed upstream/downstream anchoring to limit movement in currents.
- Preliminary design claims include GM > 1.5 m and up to 2.5 m/s river velocity; these have **not been verified** with measured mass distribution, displacement, freeboard, hydrostatic analysis, anchor forces or field testing.
- Civil field feasibility would require assessment of local flow regime, flood stage, debris impact, bed conditions, maintenance access and navigation permissions.

### Power generation and energy storage

- Concept: modified Savonius turbine using river flow and magnetic coupling with a generator, complemented by solar backup and a battery.
- Slides cite 0.8 W nominal hydro generation and 0.5 W intermittent load. Nominal difference is 0.3 W. This simplification omits transmission peaks, motor duty cycle, losses, battery ageing and hydraulic variability.
- Testing needs: current velocity vs power curve, charging efficiencies, battery endurance, brownout recovery and monsoon/dry season conditions.

### Sensor suite and anti-fouling

- Parameters considered: water level, temperature, pH, turbidity and potentially conductivity/TDS; dissolved oxygen is referenced in the dashboard concept but not evidenced as an integrated physical sensor.
- Mechanical wiper and magnetic torque transfer are conceptual; efficiency, reliability and sealing must be verified with repeated tests and reference instruments.
- Calibration, sampling stability, data validation and sensor replacement protocols are not specified by measured evidence in the supplied material.

### Electronics, telemetry and dashboard

- Proposed ESP32 sensing/control and GSM/GPRS connectivity at a stated 15-minute interval.
- Dashboard prototype document describes simulated readings, station monitoring, alerts, multi-period trends and user roles, implemented with HTML/CSS/JavaScript on Vercel.
- No evidence in the uploaded source files establishes live integration between physical river sensors and the demonstration dashboard.

## 3. Indicative engineering calculations

**Energy:** With the slide's *assumed* 0.8 W generation and 0.5 W demand, estimated nominal margin = 0.8 − 0.5 = 0.3 W. This is **not** an experimentally achieved performance or reliability value.

**Cost:** Source slides contain multiple cost breakdowns and different scopes (structural components, sensors, system estimate). Avoid summing their totals without a consolidated bill of materials, quantities, supplier quotations and tax/installation assumptions.

## 4. Evidence required before deployment claims

- Mass, displacement and metacentric-height calculation supported by geometry and centre-of-gravity data.
- Hydrodynamic force, anchoring and flood-debris load assessment.
- Measured turbine electrical output across river current velocities.
- Battery power and transmission duty-cycle data.
- Biofouling removal and sealing performance benchmarked against a control.
- Sensor calibration and field comparison with laboratory standards.
- Practical installation, service and safety plan.

## 5. Proposed application

Hydro-Sentinel could inform low-cost sensing concepts for river observations and early investigation of abnormal conditions, **subject to engineering verification and government/regulatory approval**. It is not a substitute for official flood warning or certified regulatory monitoring.
