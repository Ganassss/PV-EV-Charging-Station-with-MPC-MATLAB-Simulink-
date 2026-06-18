# Algorithm – PV-EV Charging Station with Model Predictive Control (MPC)

## System Overview
The system integrates a PV array, MPPT controller, Boost Converter, 
MPC-based DC bus regulator, and a Bidirectional DC-DC converter for 
battery management — all simulated in MATLAB/Simulink.

---

## Step 1 — PV Power Generation
- Input: Solar irradiance (1000 W/m²) and temperature (25°C) to PV Array block
- PV array outputs instantaneous voltage (V_pv) and current (I_pv)

## Step 2 — MPPT Control
- Feed V_pv and I_pv to MPPT block
- MPPT calculates instantaneous power and adjusts reference voltage (Vref)
- Error between Vref and actual V_pv processed through PI controller
- PI output generates PWM signal → controls Boost Converter switching (MOSFET/IGBT)

## Step 3 — Boost Converter (DC-DC)
- Steps up PV voltage to maintain stable DC bus (450V reference)
- LC filter smoothens output voltage and current
- Transfers maximum extracted PV power to DC bus

## Step 4 — MPC Controller (Core)
- Plant modelled as first-order LTI: `G(s) = K/(Ts+1)`, where K=400, T=0.02s
- Discretized at Ts = 1×10⁻⁴ s
- Discrete transfer function: `(0.025z + 0.0025) / (z - 0.995)`
- MPC predicts future DC bus behavior over prediction horizon
- At each time step, minimizes cost function:

| Parameter | Weight |
|---|---|
| Output tracking error | 1 |
| Manipulated Variable (MV) | 0.1 |
| ΔMV Rate | 0.1 |

- **Inputs to MPC:** Measured Vdc + Reference (450V)
- **Output:** Optimal manipulated variable (mv) → PI(z) → PWM for bidirectional converter

## Step 5 — Battery Management
- MPC mv → PI(z) → b_pwm signal
- Bidirectional converter manages charge/discharge:
  - PV surplus → charges battery
  - Low irradiance → battery discharges to DC bus
- NOT gate ensures complementary switching (both switches never ON simultaneously)
- Continuously monitors: SOC, b_voltage, b_current

## Step 6 — DC Bus Voltage Regulation
- Feedback loop compares Vdc with 450V reference
- Error → PI controller → adjusts converter duty cycle
- Maintains stable bus for uninterrupted EV charging

## Step 7 — Output Monitoring & Simulation
- Simulation duration: 5 seconds
- Receding horizon: MPC re-optimizes at every timestep with updated measurements
- Monitored signals: Ir, SOC (%), b_voltage, b_current, Ppv, Vdc

---

## Tools Used
MATLAB | Simulink | MPC Toolbox | Power Electronics Blockset

---

## Key Results
- 85%+ solar energy utilization
- DC bus stabilized at ~450V reference
- Battery SOC steadily increased under constant 1000 W/m² irradiance
- Boost converter output settled at 600–650V mean voltage
- Settling time < 50ms
