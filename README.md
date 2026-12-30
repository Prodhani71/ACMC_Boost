# Average Current Mode Control (ACMC) of a Boost Converter

Dual-loop closed-loop control of an **80 kHz, 12 V → 24 V CCM boost DC-DC converter** in **MATLAB/Simulink**, using Type-II compensators for both the fast inner inductor-current loop and the slower outer output-voltage loop.

*Course Project — EE661 | Dept. of EEE, IIT Guwahati*  
*Supervisor: Dr. Shabari Nath, Associate Professor*

---

## 1. Converter Specifications & Power Stage

> **Note:** The nominal output voltage of `24 V` is estimated from the initial load resistance (`R = 11.519 Ω`, matching `50 W` at `24 V`). Update `Vout` below if your `Vref` step blocks use a different nominal value.

| Parameter | Symbol | Value |
| :--- | :---: | :---: |
| Nominal Input Voltage | $V_{\text{in}}$ | 12 V (step-tested to 10 V) |
| Estimated Output Voltage | $V_o$ | 24 V |
| Initial / Stepped Load Resistance | $R$ | 11.519 Ω (~50 W) → 8 Ω (~72 W) |
| Switching Frequency | $f_s$ | 80 kHz ($T_s = 12.5\ \mu\text{s}$) |
| PWM Sawtooth Carrier | $V_{\text{ramp}}$ | 0–1 V (`[0 1/80000]`) |
| Inductance | $L$ | 135 µH |
| Output Capacitance | $C$ | 81.38 µF |
| MOSFET On-Resistance / Body Diode | $R_{\text{on}}$ / $R_d, V_f$ | 0.1 Ω / 0.01 Ω, 0 V ($R_s = 10^5\ \Omega$) |
| Power Diode | $R_{\text{on}}$ / $V_f$ |
