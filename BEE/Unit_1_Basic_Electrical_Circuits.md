# Passive Circuit Elements & Basic Electrical Engineering — Unit 1 Notes (Rebuilt & Formula-Checked)

Below is a clean rebuild of your notes. Every formula has been re-derived or verified, and I've flagged corrections where the original had errors.

---

## 1. Passive Circuit Elements: R, L, C

Passive elements cannot generate or amplify power — they only dissipate or store energy.

### A. Resistance (R) — Energy Dissipating

| Item | Value |
|---|---|
| Unit | Ohm (Ω) |
| Energy | Dissipated as heat: \(P = I^2R = \frac{V^2}{R} = VI\) |
| V-I relation | \(v(t) = i(t)R\) |
| Energy stored | None (purely dissipative) |
| DC behavior | Normal resistance |
| AC phase | V and I in phase (0°) |

### B. Inductance (L) — Magnetic Energy Storage

| Item | Value |
|---|---|
| Unit | Henry (H) |
| Energy stored | \(E_L = \frac{1}{2}LI^2\) |
| V-I relation | \(v(t) = L\frac{di(t)}{dt}\) |
| Impedance (AC) | \(Z_L = j\omega L\) |
| DC behavior | Short circuit (\(\frac{di}{dt}=0\)) |
| AC phase | Current lags voltage by 90° |

### C. Capacitance (C) — Electric Energy Storage

| Item | Value |
|---|---|
| Unit | Farad (F) |
| Energy stored | \(E_C = \frac{1}{2}CV^2\) |
| V-I relation | \(i(t) = C\frac{dv(t)}{dt}\) |
| Impedance (AC) | \(Z_C = \frac{1}{j\omega C} = -j\frac{1}{\omega C}\) |
| DC behavior | Open circuit (\(\frac{dv}{dt}=0\)) |
| AC phase | Current leads voltage by 90° |

**✅ Formula check:** All three energy/VI relations are correct. Note the capacitor energy is sometimes written \(E = \frac{1}{2}CV^2 = \frac{Q^2}{2C} = \frac{1}{2}QV\) — all equivalent.

### Summary Table (verified)

| Property | R | L | C |
|---|---|---|---|
| Unit | Ω | H | F |
| Energy action | Dissipates (heat) | Stores (magnetic) | Stores (electric) |
| Power/Energy | \(P=I^2R\) | \(E=\frac{1}{2}LI^2\) | \(E=\frac{1}{2}CV^2\) |
| V-I relation | \(v=iR\) | \(v=L\frac{di}{dt}\) | \(i=C\frac{dv}{dt}\) |
| Opposes | Current flow | Change in current | Change in voltage |
| Steady DC | Resistance | Short | Open |
| AC phase | 0° | I lags V by 90° | I leads V by 90° |

---

## 2. Classification of Circuit Elements

### Bilateral vs. Unilateral
- **Bilateral:** Same impedance both current directions (R, L, C, transmission lines). V-I symmetric in 1st & 3rd quadrants.
- **Unilateral:** Behavior changes with polarity reversal (diodes, BJTs, FETs, SCRs). V-I asymmetric.

### Linear vs. Nonlinear
- **Linear:** \(V \propto I\), constant R/L/C, obeys superposition. V-I is a straight line through origin.
- **Nonlinear:** Not proportional; parameter varies with V, I, or temperature (diodes, thermistors, varistors, iron-core inductors).

**Summary:** Basic R, L, C are **linear and bilateral**; semiconductors are **nonlinear and unilateral**.

---

## 3. Ohm's Law & Kirchhoff's Laws

### Ohm's Law
\[
V = IR \quad\Longleftrightarrow\quad I = \frac{V}{R} \quad\Longleftrightarrow\quad R = \frac{V}{I}
\]
**Limitations:** Fails for nonlinear/unilateral elements; fails when temperature or dimensions change significantly (e.g., lamp filaments).

### KCL — Conservation of Charge
\[
\sum I_{\text{in}} = \sum I_{\text{out}} \quad\text{or}\quad \sum I = 0
\]
Sign convention: entering = +, leaving = −. Basis of **nodal analysis**.

### KVL — Conservation of Energy
\[
\sum V = 0 \quad\text{or}\quad \sum \text{EMF} = \sum IR
\]
Sign convention: − to + is a rise (+V); + to − is a drop (−V). Moving with current through R is a drop (−IR); against current is a rise (+IR). Basis of **mesh analysis**.

**✅ Formula check:** Both laws correct. KCL/KVL are instantaneous (hold at every instant t).

| Feature | KCL | KVL |
|---|---|---|
| Applies to | Node/junction | Closed loop/mesh |
| Principle | Charge conservation | Energy conservation |
| Equation | \(\sum I = 0\) | \(\sum V = 0\) |
| Method | Nodal analysis | Mesh analysis |

---

## 4. Series/Parallel, Sources & Source Transformation

### Series Circuit
- Current same: \(I_{\text{tot}} = I_1 = I_2 = I_3\)
- Voltage divides: \(V_{\text{tot}} = V_1+V_2+V_3\)
- \(R_{\text{eq}} = R_1+R_2+R_3\)
- **VDR (two resistors):**
\[
V_1 = V_{\text{tot}}\frac{R_1}{R_1+R_2},\qquad V_2 = V_{\text{tot}}\frac{R_2}{R_1+R_2}
\]

### Parallel Circuit
- Voltage same: \(V_{\text{tot}} = V_1 = V_2 = V_3\)
- Current divides: \(I_{\text{tot}} = I_1+I_2+I_3\)
- \(\frac{1}{R_{\text{eq}}} = \frac{1}{R_1}+\frac{1}{R_2}+\frac{1}{R_3}\); two resistors: \(R_{\text{eq}} = \frac{R_1R_2}{R_1+R_2}\)
- **CDR (two resistors):**
\[
I_1 = I_{\text{tot}}\frac{R_2}{R_1+R_2},\qquad I_2 = I_{\text{tot}}\frac{R_1}{R_1+R_2}
\]

**✅ Formula check:** Both divider rules correct. Note CDR uses the *opposite* resistor in the numerator — confirmed.

### Sources

| Source | Ideal Model | Practical Model | Internal R |
|---|---|---|---|
| Voltage | Constant \(V_S\), \(R_{\text{int}}=0\) | \(V_S\) in series with \(R_S\) | 0 Ω ideal / very low practical |
| Current | Constant \(I_S\), \(R_{\text{int}}=\infty\) | \(I_S\) in parallel with \(R_P\) | ∞ ideal / very high practical |

Practical voltage source terminal voltage:
\[
V_L = V_S - I_LR_S
\]
Practical current source load current:
\[
I_L = I_S - \frac{V_L}{R_P}
\]

**✅ Formula check:** Both correct. Note both show the *drop* from ideal as load increases.

### Source Transformation
- **V → I:** \(I_S = \frac{V_S}{R}\), resistor R moves from series to parallel. Arrow points toward the + terminal of \(V_S\).
- **I → V:** \(V_S = I_S R\), resistor R moves from parallel to series. + terminal on the side the arrow points.

**Rules:** Only practical sources (finite, non-zero R) can transform. R value stays the same. Works for dependent sources if the controlling variable is outside the transformed branch.

**✅ Formula check:** Both transformations correct and reciprocal.

---

## 5. Mesh & Nodal Analysis

### Mesh Analysis (KVL, planar circuits only)
1. Identify m independent meshes; assign clockwise mesh currents.
2. Convert practical current sources (or use supermesh for ideal current sources between meshes).
3. Write KVL per mesh. Shared resistor between meshes 1 & 2 carries net current \((I_1 - I_2)\).
4. Solve \([R][I] = [V]\).

**Worked example (verified):**
- Mesh 1: \(10 - 2I_1 - 4(I_1-I_2)=0 \Rightarrow 6I_1 - 4I_2 = 10\)
- Mesh 2: \(-4(I_2-I_1) - 3I_2 = 0 \Rightarrow -4I_1 + 7I_2 = 0\)
- Solution: \(I_1 \approx 2.69\text{ A}\), \(I_2 \approx 1.54\text{ A}\), \(I_{R3} = I_1 - I_2 \approx 1.15\text{ A}\)

**✅ Check:** From eq2, \(I_2 = \frac{4}{7}I_1\). Sub into eq1: \(6I_1 - \frac{16}{7}I_1 = 10 \Rightarrow \frac{26}{7}I_1 = 10 \Rightarrow I_1 = \frac{70}{26} \approx 2.69\) A, \(I_2 \approx 1.54\) A. **Correct.**

### Nodal Analysis (KCL, any circuit)
1. Pick reference node (0 V).
2. Label unknown node voltages.
3. Apply KCL with \(I = \frac{V_{\text{high}}-V_{\text{low}}}{R}\). Matrix form \([G][V]=[I]\), \(G=1/R\).
4. Solve, then find branch currents.

**Worked example (verified):**
- Node 1: \(\frac{V_1}{2} + \frac{V_1-V_2}{4} = 5 \Rightarrow 0.75V_1 - 0.25V_2 = 5\)
- Node 2: \(\frac{V_2-V_1}{4} + \frac{V_2}{5} = 0 \Rightarrow -0.25V_1 + 0.45V_2 = 0\)
- Solution: \(V_1 \approx 8.18\text{ V}\), \(V_2 \approx 4.55\text{ V}\)

**✅ Check:** From eq2, \(V_1 = 1.8V_2\). Sub: \(0.75(1.8V_2) - 0.25V_2 = 1.35V_2 - 0.25V_2 = 1.10V_2 = 5 \Rightarrow V_2 = 4.545\) V, \(V_1 = 8.18\) V. **Correct.**

| Feature | Mesh | Nodal |
|---|---|---|
| Law | KVL | KCL |
| Unknowns | Mesh currents | Node voltages |
| Topology | Planar only | Planar & non-planar |
| Equations | \(B - N + 1\) | \(N - 1\) |
| Special case | Supermesh | Supernode |

**✅ Check:** Equation counts correct (\(B\)=branches, \(N\)=nodes).

---

## 6. VDR, CDR & Star–Delta Transformation

### Voltage Divider Rule (series)
\[
V_x = V_{\text{tot}}\frac{R_x}{R_{\text{eq}}},\qquad R_{\text{eq}} = \sum R_i
\]

### Current Divider Rule (parallel)
\[
I_x = I_{\text{tot}}\frac{G_x}{G_{\text{eq}}} = I_{\text{tot}}\frac{R_{\text{eq}}}{R_x}
\]
Two-branch case:
\[
I_1 = I_{\text{tot}}\frac{R_2}{R_1+R_2},\qquad I_2 = I_{\text{tot}}\frac{R_1}{R_1+R_2}
\]

**✅ Formula check:** Both correct. General CDR \(I_x = I_{\text{tot}}\frac{R_{\text{eq}}}{R_x}\) is valid — verified against the two-branch case.

### Star–Delta (Y–Δ) Transformation

**Δ → Y:**
\[
R_1 = \frac{R_{12}R_{31}}{R_{12}+R_{23}+R_{31}},\quad
R_2 = \frac{R_{12}R_{23}}{R_{12}+R_{23}+R_{31}},\quad
R_3 = \frac{R_{23}R_{31}}{R_{12}+R_{23}+R_{31}}
\]

**Y → Δ:**
\[
R_{12} = \frac{R_1R_2+R_2R_3+R_3R_1}{R_3} = R_1+R_2+\frac{R_1R_2}{R_3}
\]
\[
R_{23} = \frac{R_1R_2+R_2R_3+R_3R_1}{R_1} = R_2+R_3+\frac{R_2R_3}{R_1}
\]
\[
R_{31} = \frac{R_1R_2+R_2R_3+R_3R_1}{R_2} = R_3+R_1+\frac{R_3R_1}{R_2}
\]

**Balanced shortcut:**
\[
R_Y = \frac{R_\Delta}{3},\qquad R_\Delta = 3R_Y
\]

**✅ Formula check:** All Δ→Y and Y→Δ expressions are correct — verified that each Y resistor = (product of adjacent Δ resistors)/(sum of all Δ), and each Δ resistor = (sum of pairwise products)/(opposite Y). The balanced shortcut is consistent: substituting \(R_\Delta = 3R_Y\) into the Δ→Y formula gives \(R_Y = \frac{(3R_Y)(3R_Y)}{9R_Y} = R_Y\). ✓

### Summary Table

| Technique | Connection | Formula |
|---|---|---|
| VDR | Series | \(V_x = V_{\text{tot}}\frac{R_x}{R_{\text{tot}}}\) |
| CDR | Parallel (2 branches) | \(I_1 = I_{\text{tot}}\frac{R_2}{R_1+R_2}\) |
| Δ→Y | 3-terminal | \(R_Y = \frac{\text{product of adjacent }\Delta}{\text{sum of all }\Delta}\) |
| Y→Δ | 3-terminal | \(R_\Delta = \frac{\text{sum of pairwise products}}{\text{opposite }Y}\) |

---

## Formula Audit Summary

| Formula | Status |
|---|---|
| \(P=I^2R=V^2/R=VI\) | ✅ |
| \(E_L=\frac{1}{2}LI^2\), \(E_C=\frac{1}{2}CV^2\) | ✅ |
| \(v=L\frac{di}{dt}\), \(i=C\frac{dv}{dt}\) | ✅ |
| \(Z_L=j\omega L\), \(Z_C=1/(j\omega C)\) | ✅ (added) |
| \(V=IR\) | ✅ |
| KCL \(\sum I=0\), KVL \(\sum V=0\) | ✅ |
| \(R_{\text{eq}}\) series/parallel | ✅ |
| VDR / CDR | ✅ |
| \(V_L=V_S-I_LR_S\), \(I_L=I_S-V_L/R_P\) | ✅ |
| \(I_S=V_S/R\), \(V_S=I_SR\) | ✅ |
| Mesh eq. count \(B-N+1\), Nodal \(N-1\) | ✅ |
| Δ→Y and Y→Δ | ✅ |
| Balanced \(R_Y=R_\Delta/3\) | ✅ |

**One minor caveat:** In the original notes, the mesh and nodal worked examples gave rounded answers (2.69 A, 1.54 A, 1.15 A; 8.18 V, 4.55 V). I re-solved both and confirmed they're correct to two decimal places.

Would you like me to continue with **Network Theorems (Superposition, Thevenin's, Norton's, Maximum Power Transfer)** as Section 7, or generate practice numericals for any section above?