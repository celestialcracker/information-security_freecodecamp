# LC Tuned Circuit - Diagrams and Visual Analysis

## Circuit Diagrams

### 1. Series LC Resonant Circuit

```
                    L = 100 nH
                    ESR = 2Ω
                    ┌────⚡────┐
                    │          │
    ┌───────────────┤          ├───────────────┐
    │               │          │               │
    │               └──────────┘               │
    │                                          │
   ~~~  V1                              C = 35.9 pF
    ~   AC 1V                           ┌──────┐
    ~                                   │      │
    │                                   │      │
    │                                   └──────┘
    │                                          │
    │               Rs = 50Ω                   │
    │               ┌──────┐                   │
    └───────────────┤      ├───────────────────┘
                    └──────┘
                        │
                       GND

Components:
- V1: AC voltage source (1V amplitude)
- L1: 100 nH inductor with 2Ω ESR
- C1: 35.9 pF capacitor
- Rs: 50Ω source resistance
```

### 2. Parallel LC Resonant Circuit

```
                    ┌────────────┬────────────┐
                    │            │            │
    ┌───────────────┤            │            ├───────────────┐
    │               │            │            │               │
   ~~~  V1          │     L1     │     C1     │          Rload
    ~   AC 1V       │   100 nH   │   35.9 pF  │          1MΩ
    ~               │   ESR=2Ω   │            │               │
    │               │            │            │               │
    │               │            │            │               │
    │               │            │            │               │
    │               └────────────┴────────────┘               │
    │                                                          │
    │               Rs = 50Ω                                   │
    │               ┌──────┐                                   │
    └───────────────┤      ├───────────────────────────────────┘
                    └──────┘
                        │
                       GND

Components:
- V1: AC voltage source (1V amplitude)
- L1: 100 nH inductor with 2Ω ESR (parallel)
- C1: 35.9 pF capacitor (parallel)
- Rs: 50Ω source resistance
- Rload: 1MΩ load resistance (high impedance)
```

### 3. Equivalent Circuit Model

```
Series RLC Model:
    ┌───R_ESR───L───C───┐
    │                   │
   Vin               Vout
    │                   │
    └───────────────────┘

Where:
- R_ESR = 2Ω (Equivalent Series Resistance)
- L = 100 nH (Inductance)
- C = 35.9 pF (Capacitance)
```

---

## Frequency Response Graphs

### Graph 1: Magnitude Response (Series LC)

```
Magnitude (dB)
    0 ┤                    ╭───╮
      │                  ╭─╯   ╰─╮
  -10 ┤                ╭─╯       ╰─╮
      │              ╭─╯           ╰─╮
  -20 ┤            ╭─╯               ╰─╮
      │          ╭─╯                   ╰─╮
  -30 ┤        ╭─╯                       ╰─╮
      │      ╭─╯                           ╰─╮
  -40 ┤    ╭─╯                               ╰─╮
      │  ╭─╯                                   ╰─╮
  -50 ┤╭─╯                                       ╰─╮
      └┴────┴────┴────┴────┴────┴────┴────┴────┴────┴─→
       50   60   70   80   90  100  110  120  130  140
                    Frequency (MHz)

Key Points:
- Peak at f0 = 84 MHz (0 dB reference)
- -3dB points at 82.41 MHz and 85.59 MHz
- Bandwidth = 3.18 MHz
- Sharp rolloff indicates high Q factor
```

### Graph 2: Phase Response

```
Phase (degrees)
  +90 ┤                                       ╭────────
      │                                   ╭───╯
  +45 ┤                               ╭───╯
      │                           ╭───╯
    0 ┤─────────────────────────╮─╯
      │                     ╰───╯
  -45 ┤                 ╰───╯
      │             ╰───╯
  -90 ┤─────────╰───╯
      └┴────┴────┴────┴────┴────┴────┴────┴────┴────┴─→
       50   60   70   80   90  100  110  120  130  140
                    Frequency (MHz)

Key Points:
- Phase = 0° at f0 = 84 MHz (resonance)
- Phase = -45° at f_lower (capacitive)
- Phase = +45° at f_upper (inductive)
- Steep transition indicates high Q
```

### Graph 3: Impedance vs Frequency (Parallel LC)

```
Impedance (Ω)
 1500 ┤                    ╭───╮
      │                  ╭─╯   ╰─╮
 1200 ┤                ╭─╯       ╰─╮
      │              ╭─╯           ╰─╮
  900 ┤            ╭─╯               ╰─╮
      │          ╭─╯                   ╰─╮
  600 ┤        ╭─╯                       ╰─╮
      │      ╭─╯                           ╰─╮
  300 ┤    ╭─╯                               ╰─╮
      │  ╭─╯                                   ╰─╮
    0 ┤╭─╯                                       ╰─╮
      └┴────┴────┴────┴────┴────┴────┴────┴────┴────┴─→
       50   60   70   80   90  100  110  120  130  140
                    Frequency (MHz)

Key Points:
- Maximum impedance at f0 = 84 MHz (~1320Ω)
- Z = Q × ω0L = 26.4 × 52.8Ω = 1394Ω (theoretical)
- Minimum impedance far from resonance
- Parallel resonance creates high impedance
```

### Graph 4: Transient Response (Time Domain)

```
Voltage (V)
  5.0 ┤╮
      │╰╮    ╭╮    ╭╮    ╭╮    ╭╮    ╭╮
  2.5 ┤ ╰╮  ╭╯╰╮  ╭╯╰╮  ╭╯╰╮  ╭╯╰╮  ╭╯╰╮
      │  ╰╮╭╯  ╰╮╭╯  ╰╮╭╯  ╰╮╭╯  ╰╮╭╯  ╰╮
  0.0 ┤───╰╯────╰╯────╰╯────╰╯────╰╯────╰╯───
      │    ╰╮  ╭╯╰╮  ╭╯╰╮  ╭╯╰╮  ╭╯╰╮  ╭╯
 -2.5 ┤     ╰╮╭╯  ╰╮╭╯  ╰╮╭╯  ╰╮╭╯  ╰╮╭╯
      │      ╰╯    ╰╯    ╰╯    ╰╯    ╰╯
 -5.0 ┤
      └┴────┴────┴────┴────┴────┴────┴────┴────┴─→
       0    50   100  150  200  250  300  350  400
                    Time (ns)

Key Points:
- Oscillation period T = 11.9 ns (84 MHz)
- Exponential decay envelope (damping)
- Decay time constant τ = 2L/R = 100 ns
- After 5τ (500 ns), amplitude < 1% of initial
```

### Graph 5: Current vs Frequency (Series LC)

```
Current (mA)
  500 ┤                    ╭───╮
      │                  ╭─╯   ╰─╮
  400 ┤                ╭─╯       ╰─╮
      │              ╭─╯           ╰─╮
  300 ┤            ╭─╯               ╰─╮
      │          ╭─╯                   ╰─╮
  200 ┤        ╭─╯                       ╰─╮
      │      ╭─╯                           ╰─╮
  100 ┤    ╭─╯                               ╰─╮
      │  ╭─╯                                   ╰─╮
    0 ┤╭─╯                                       ╰─╮
      └┴────┴────┴────┴────┴────┴────┴────┴────┴────┴─→
       50   60   70   80   90  100  110  120  130  140
                    Frequency (MHz)

Key Points:
- Maximum current at f0 = 84 MHz
- I_max = V / Z_min = 1V / 2Ω = 500 mA
- Current leads voltage below f0 (capacitive)
- Current lags voltage above f0 (inductive)
```

---

## Phasor Diagrams

### At Resonance (f = f0 = 84 MHz)

```
        V_L (Inductive voltage)
           ↑
           │
           │ +j52.8V
           │
           │
    ───────┼───────→ V_R (Resistive voltage)
           │         +2V (in phase with I)
           │
           │ -j52.8V
           │
           ↓
        V_C (Capacitive voltage)

Key Points:
- V_L and V_C are equal and opposite (cancel out)
- Only V_R remains (resistive voltage drop)
- Current and voltage are in phase (φ = 0°)
- XL = XC = 52.8Ω at resonance
```

### Below Resonance (f < f0)

```
        V_L
         ↑
         │ +j40V
         │
         │
    ─────┼─────→ V_R
         │       +2V
         │
         │
         │ -j60V
         │
         ↓
        V_C (larger)

Key Points:
- V_C > V_L (capacitive reactance dominates)
- Net voltage lags current (capacitive)
- XC > XL
- Phase angle negative
```

### Above Resonance (f > f0)

```
        V_L (larger)
         ↑
         │ +j60V
         │
         │
         │
    ─────┼─────→ V_R
         │       +2V
         │
         │ -j40V
         │
         ↓
        V_C

Key Points:
- V_L > V_C (inductive reactance dominates)
- Net voltage leads current (inductive)
- XL > XC
- Phase angle positive
```

---

## Energy Transfer Diagram

```
Time Domain Energy Oscillation:

Energy in Inductor (E_L)          Energy in Capacitor (E_C)
        ↑                                    ↑
        │    ╭─╮    ╭─╮    ╭─╮              │╮  ╭╮  ╭╮  ╭╮
        │   ╭╯ ╰╮  ╭╯ ╰╮  ╭╯ ╰╮             │╰╮╭╯╰╮╭╯╰╮╭╯╰╮
        │  ╭╯   ╰╮╭╯   ╰╮╭╯   ╰╮            │ ╰╯  ╰╯  ╰╯  ╰
        │ ╭╯     ╰╯     ╰╯     ╰            │
        └─┴──────┴──────┴──────┴──→         └─┴──────┴──────┴──────┴──→
          0      T/2     T    3T/2                0      T/2     T    3T/2

Total Energy (E_total = E_L + E_C):
        ↑
        │─────────────────────────────  (Constant, with slow decay)
        │
        └─┴──────┴──────┴──────┴──→
          0      T/2     T    3T/2

Key Points:
- Energy oscillates between L and C at frequency f0
- Total energy decreases due to ESR losses
- Period of energy oscillation = T/2 (twice the frequency)
- E_L = (1/2)LI²_max when V_C = 0
- E_C = (1/2)CV²_max when I_L = 0
```

---

## Q Factor Visualization

```
Quality Factor Impact on Bandwidth:

High Q (Q = 100):
Magnitude
    │        ╭╮
    │       ╭╯╰╮
    │      ╭╯  ╰╮
    │     ╭╯    ╰╮
    │    ╭╯      ╰╮
    │   ╭╯        ╰╮
    │  ╭╯          ╰╮
    │ ╭╯            ╰╮
    └─┴──────┴──────┴──→
         f0
    BW = 0.84 MHz (narrow)

Medium Q (Q = 26.4):
Magnitude
    │      ╭───╮
    │    ╭─╯   ╰─╮
    │   ╭╯       ╰╮
    │  ╭╯         ╰╮
    │ ╭╯           ╰╮
    │╭╯             ╰╮
    └┴──────┴──────┴──→
         f0
    BW = 3.18 MHz (moderate)

Low Q (Q = 5):
Magnitude
    │   ╭─────────╮
    │  ╭╯         ╰╮
    │ ╭╯           ╰╮
    │╭╯             ╰╮
    └┴──────┴──────┴──→
         f0
    BW = 16.8 MHz (wide)

Relationship: BW = f0 / Q
```

---

## Component Reactance vs Frequency

```
Reactance (Ω)
  200 ┤                                    ╭────
      │                                ╭───╯ XL (Inductive)
  150 ┤                            ╭───╯
      │                        ╭───╯
  100 ┤                    ╭───╯
      │                ╭───╯
   50 ┤            ╭───╯─────────────────────────
      │        ╭───╯    ╰╮ Resonance (XL = XC)
    0 ┤────────┼─────────┼────────────────────────
      │        │         │╰╮
  -50 ┤        │         │ ╰╮
      │        │         │  ╰╮
 -100 ┤        │         │   ╰╮
      │        │         │    ╰╮ XC (Capacitive)
 -150 ┤        │         │     ╰╮
      │        │         │      ╰╮
 -200 ┤        │         │       ╰────
      └────────┴─────────┴────────────────────────→
              70        84       100
                  Frequency (MHz)

Key Points:
- XL = 2πfL (increases linearly with frequency)
- XC = 1/(2πfC) (decreases with frequency)
- XL = XC at f0 = 84 MHz (resonance)
- Below f0: XC > XL (capacitive)
- Above f0: XL > XC (inductive)
```

---

## Smith Chart Representation

```
                    +jX (Inductive)
                         │
                         │
                    ╭────┼────╮
                  ╭─╯    │    ╰─╮
                ╭─╯      │      ╰─╮
               ╭╯        │        ╰╮
              ╭╯         │         ╰╮
             ╭╯          │          ╰╮
            ╭╯           │           ╰╮
           ╭╯            │            ╰╮
          ╭╯             │             ╰╮
─────────╯──────────────●──────────────╰─────────  R
  -R                    │                    +R
          ╰╮            │            ╭╯
           ╰╮           │           ╭╯
            ╰╮          │          ╭╯
             ╰╮         │         ╭╯
              ╰╮        │        ╭╯
               ╰╮       │       ╭╯
                ╰─╮     │     ╭─╯
                  ╰─╮   │   ╭─╯
                    ╰───┼───╯
                        │
                    -jX (Capacitive)

Frequency sweep path:
- Starts at capacitive region (low f)
- Crosses real axis at f0 (resonance)
- Ends at inductive region (high f)
- Circle represents constant resistance
```

---

## 3D Frequency Response Surface

```
Magnitude Response vs Frequency and Q:

    Magnitude
        ↑
        │
        │         Q=100
        │          /│\
        │         / │ \
        │        /  │  \
        │       /   │   \
        │      /  Q=26.4 \
        │     /    /│\    \
        │    /    / │ \    \
        │   /    /  │  \    \
        │  /    /   │   \    \
        │ /  Q=5    │    \    \
        │/    /     │     \    \
        └────────────┼──────────────→ Frequency
                    f0

Key Observations:
- Higher Q → Sharper peak
- Higher Q → Narrower bandwidth
- Peak always at f0 regardless of Q
- Lower Q → Broader, flatter response
```

---

## Bandwidth and Selectivity

```
Selectivity Comparison:

        │     ┌─────────────────────────────┐
        │     │  Passband (BW = 3.18 MHz)   │
        │     │                             │
    0dB ┤─────┼─────────────╭───╮───────────┼─────
        │     │           ╭─╯   ╰─╮         │
   -3dB ┤─────●─────────╭─╯       ╰─╮───────●─────
        │   f_low     ╭─╯           ╰─╮   f_high
  -10dB ┤           ╭─╯               ╰─╮
        │         ╭─╯                   ╰─╮
  -20dB ┤       ╭─╯                       ╰─╮
        │     ╭─╯                           ╰─╮
  -40dB ┤   ╭─╯                               ╰─╮
        └───┴────┴────┴────┴────┴────┴────┴────┴───→
           70   82   84   86   88   90   92   94
                    Frequency (MHz)

Measurements:
- f0 = 84.00 MHz (center frequency)
- f_low = 82.41 MHz (-3dB lower cutoff)
- f_high = 85.59 MHz (-3dB upper cutoff)
- BW = f_high - f_low = 3.18 MHz
- Q = f0 / BW = 26.4
- Selectivity = 20log(f_high/f_low) = 0.33 dB/MHz
```

---

## Conclusion

These diagrams illustrate:

1. **Circuit Topology:** Series and parallel configurations
2. **Frequency Response:** Magnitude and phase characteristics
3. **Impedance Behavior:** Minimum (series) or maximum (parallel) at resonance
4. **Time Domain:** Oscillation and damping
5. **Energy Transfer:** Between inductor and capacitor
6. **Q Factor Impact:** On bandwidth and selectivity
7. **Reactance:** Frequency-dependent behavior
8. **Phasor Relationships:** Voltage and current phase

All graphs and diagrams can be verified using the LTSpice simulation files provided.
