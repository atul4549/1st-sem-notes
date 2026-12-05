# Electrical Signals, Waveforms & AC/Three-Phase Fundamentals — Rebuilt Notes (Formula-Checked)

Below is a clean rebuild of your second file, with every formula re-derived or verified. I've flagged **two corrections** where the original had errors.

---

## 1. Basic Waveform Parameters

Every periodic waveform is described by:

| Parameter | Definition | Formula |
|---|---|---|
| Instantaneous value | Value at instant \(t\) | \(v(t)\), \(i(t)\) |
| Peak / amplitude | Max value from zero | \(V_m\), \(I_m\); \(V_{pp}=2V_m\) (symmetrical) |
| Time period | Time for one cycle | \(T\) (s) |
| Frequency | Cycles per second | \(f = 1/T\) (Hz) |
| Angular frequency | Phase rate | \(\omega = 2\pi f = 2\pi/T\) (rad/s) |
| Average value | DC equivalent (half-cycle for symmetrical AC) | \(V_{\text{avg}} = \frac{1}{T/2}\int_0^{T/2}v\,dt\) |
| RMS value | Effective heating value | \(V_{\text{rms}} = \sqrt{\frac{1}{T}\int_0^T v^2\,dt}\) |
| Form factor | Shape ratio | \(K_f = V_{\text{rms}}/V_{\text{avg}}\) |
| Peak factor | Crest ratio | \(K_p = V_m/V_{\text{rms}}\) |

**✅ Check:** \(f=1/T\), \(\omega=2\pi f\), \(V_{pp}=2V_m\) all correct.

---

## 2. Standard Waveforms — Values & Factors

| Waveform | \(V_{\text{avg}}\) (half-cycle) | \(V_{\text{rms}}\) | Form Factor | Peak Factor |
|---|---|---|---|---|
| DC | \(V_{dc}\) | \(V_{dc}\) | 1.00 | 1.00 |
| Sinusoidal | \(\frac{2V_m}{\pi}=0.637V_m\) | \(\frac{V_m}{\sqrt{2}}=0.707V_m\) | \(\frac{\pi}{2\sqrt{2}}=1.11\) | \(\sqrt{2}=1.414\) |
| Square (\(\pm V_m\), 50% duty) | \(V_m\) | \(V_m\) | 1.00 | 1.00 |
| Triangular (symmetric) | \(0.5V_m\) | \(\frac{V_m}{\sqrt{3}}=0.577V_m\) | \(\frac{2}{\sqrt{3}}=1.155\) | \(\sqrt{3}=1.732\) |
| Sawtooth (0 to \(V_m\)) | \(0.5V_m\) | \(\frac{V_m}{\sqrt{3}}=0.577V_m\) | \(\frac{2}{\sqrt{3}}=1.155\) | \(\sqrt{3}=1.732\) |
| Half-wave rectified sine | \(\frac{V_m}{\pi}=0.318V_m\) | \(\frac{V_m}{2}=0.5V_m\) | \(\frac{\pi}{2}=1.571\) | \(2.000\) |

**✅ Check — sinusoidal:** \(V_{\text{avg}} = \frac{1}{\pi}\int_0^\pi V_m\sin\theta\,d\theta = \frac{2V_m}{\pi}\). ✓  
**✅ Check — triangular RMS:** \(V_{\text{rms}}^2 = \frac{1}{T}\int_0^T v^2 dt\). For symmetric triangle \(\pm V_m\), \(V_{\text{rms}} = V_m/\sqrt{3}\). ✓  
**✅ Check — half-wave rectified:** \(V_{\text{avg}} = V_m/\pi = 0.318V_m\); \(V_{\text{rms}} = V_m/2 = 0.5V_m\); \(K_f = (\pi/2) = 1.571\); \(K_p = 2\). ✓

**Form factor derivations:**
\[
K_f(\text{sine}) = \frac{V_m/\sqrt{2}}{2V_m/\pi} = \frac{\pi}{2\sqrt{2}} \approx 1.11 \quad\checkmark
\]
\[
K_p(\text{sine}) = \frac{V_m}{V_m/\sqrt{2}} = \sqrt{2} \approx 1.414 \quad\checkmark
\]

---

## 3. Instantaneous, Peak, Average, RMS Values

### Instantaneous
\[
v(t) = V_m\sin(\omega t),\qquad i(t)=I_m\sin(\omega t)
\]

### Peak / Peak-to-Peak
\[
V_{pp} = 2V_m \quad\text{(symmetrical AC)}
\]

### Average (half-cycle for symmetrical AC)
\[
V_{\text{avg}} = \frac{1}{T/2}\int_0^{T/2}v(t)\,dt = \frac{2V_m}{\pi} \approx 0.637V_m
\]

### RMS
\[
V_{\text{rms}} = \sqrt{\frac{1}{T}\int_0^T [v(t)]^2 dt} = \frac{V_m}{\sqrt{2}} \approx 0.707V_m
\]

**Worked example (230 V mains):**
- \(V_{\text{rms}} = 230\) V
- \(V_m = 230\sqrt{2} \approx 325.3\) V ✓
- \(V_{\text{avg}} = 0.637 \times 325.3 \approx 207.2\) V ✓ (this is the half-cycle average)

**✅ Check:** All three values consistent. Note the full-cycle average of a pure sine is **zero**, not 207 V.

---

## 4. Form Factor & Peak Factor

\[
K_f = \frac{V_{\text{rms}}}{V_{\text{avg}}},\qquad K_p = \frac{V_m}{V_{\text{rms}}}
\]

For a sine wave: \(K_f = \pi/(2\sqrt{2}) = 1.11\), \(K_p = \sqrt{2} = 1.414\).

**Significance:** Rectifier-type meters read average and scale by 1.11 (accurate only for sine). Insulation/capacitor ratings depend on peak voltage, hence \(K_p\).

**✅ Check:** Both factors and their significance statements are correct.

---

## 5. Phase, Phase Difference & Phasors

### Phase relationships
| Circuit | Relationship | Example |
|---|---|---|
| Pure R | In-phase (0°) | \(v=V_m\sin\omega t\), \(i=I_m\sin\omega t\) |
| Pure L | Current lags V by 90° | \(i=I_m\sin(\omega t-90^\circ)\) |
| Pure C | Current leads V by 90° | \(i=I_m\sin(\omega t+90^\circ)\) |

**✅ Check:** "Leading" = reaches peak earlier in time; "lagging" = later. Correct.

### Phasor forms
\[
\mathbf{V} = V\angle\theta \quad\text{(polar)}
\]
\[
\mathbf{V} = x+jy \quad\text{(rectangular)}
\]

### Conversions
| Direction | Formulas |
|---|---|
| Polar → Rectangular | \(x = R\cos\theta,\; y = R\sin\theta\) |
| Rectangular → Polar | \(R=\sqrt{x^2+y^2},\; \theta=\tan^{-1}(y/x)\) (quadrant-adjusted) |

### Multiplication / Division (polar)
\[
(A\angle\theta_1)(B\angle\theta_2) = AB\angle(\theta_1+\theta_2)
\]
\[
\frac{A\angle\theta_1}{B\angle\theta_2} = \frac{A}{B}\angle(\theta_1-\theta_2)
\]

### Example (verified)
\(100\angle30^\circ \to x = 100\cos30^\circ = 86.6\), \(y = 100\sin30^\circ = 50\) \(\Rightarrow 86.6 + j50\) V ✓

**✅ Check:** All phasor formulas and the worked conversion are correct. Note: phasors conventionally use **RMS** magnitude, not peak (the example correctly uses \(141.4/\sqrt{2}=100\) V).

---

## 6. Impedance, Admittance, Power Factor, Power Triangle

### Impedance
\[
\mathbf{Z} = R + j(X_L - X_C)
\]
\[
X_L = 2\pi fL,\qquad X_C = \frac{1}{2\pi fC}
\]
\[
|Z| = \sqrt{R^2 + (X_L-X_C)^2},\qquad \phi = \tan^{-1}\!\left(\frac{X_L-X_C}{R}\right)
\]
\[
\mathbf{Z} = \frac{\mathbf{V}}{\mathbf{I}}
\]

**✅ Check:** All correct. \(X_L\) positive (inductive), \(X_C\) negative (capacitive) in the \(j\) term — consistent.

### Admittance
\[
\mathbf{Y} = \frac{1}{\mathbf{Z}} = G + jB,\qquad |Y| = \frac{1}{|Z|} = \sqrt{G^2+B^2}
\]

⚠️ **CORRECTION NEEDED:** The original notes state \(G = R/Z^2\) and \(B = X/Z^2\). These are only **approximately** true and are actually **wrong in sign/general form**. The rigorous result is:
\[
\mathbf{Y} = \frac{1}{R+jX} = \frac{R-jX}{R^2+X^2}
\]
So:
\[
G = \frac{R}{R^2+X^2} = \frac{R}{|Z|^2},\qquad B = \frac{-X}{R^2+X^2} = \frac{-X}{|Z|^2}
\]
Note the **minus sign** on \(B\) (since \(X = X_L - X_C\), an inductive circuit with \(X>0\) gives \(B<0\), i.e., inductive susceptance is negative — which matches the notes' later statement that \(-jB_L\) is negative). The original's \(B = X/Z^2\) is missing that sign. Also, the notes say "inductive susceptance is negative, capacitive positive" — that is consistent **only** with \(B = -X/|Z|^2\), not \(B = +X/|Z|^2\). So use \(B = -X/(R^2+X^2)\).

### Power Factor
\[
\text{PF} = \cos\phi = \frac{R}{|Z|} = \frac{P}{S}
\]
- Unity (1): purely resistive, \(\phi=0^\circ\)
- Lagging: inductive (current lags V)
- Leading: capacitive (current leads V)
- Zero: purely reactive, \(\phi=\pm90^\circ\)

**✅ Check:** \(\cos\phi = R/|Z| = P/S\) correct.

### Power Triangle
\[
P = VI\cos\phi = I^2R \quad\text{(W)}
\]
\[
Q = VI\sin\phi = I^2X \quad\text{(VAR)}
\]
\[
S = VI = I^2|Z| \quad\text{(VA)}
\]
\[
S^2 = P^2+Q^2,\qquad \cos\phi = P/S,\; \sin\phi = Q/S,\; \tan\phi = Q/P
\]

**✅ Check:** All power-triangle relations correct.

| Parameter | Formula | Unit |
|---|---|---|
| Impedance | \(Z = R+j(X_L-X_C)\) | Ω |
| Admittance | \(Y = 1/Z = G+jB\) | S |
| Active power | \(P = VI\cos\phi = I^2R\) | W |
| Reactive power | \(Q = VI\sin\phi = I^2X\) | VAR |
| Apparent power | \(S = VI = \sqrt{P^2+Q^2}\) | VA |
| Power factor | \(\cos\phi = P/S = R/|Z|\) | — |

---

## 7. Three-Phase AC Systems

### Phase voltages (positive R–Y–B sequence)
\[
V_R = V_m\sin(\omega t)
\]
\[
V_Y = V_m\sin(\omega t - 120^\circ)
\]
\[
V_B = V_m\sin(\omega t - 240^\circ) = V_m\sin(\omega t + 120^\circ)
\]

**✅ Check:** \(-240^\circ \equiv +120^\circ\) ✓. Balanced phasor sum zero ✓.

### Balanced system
\[
|V_R|=|V_Y|=|V_B|,\quad \angle 120^\circ\text{ apart},\quad \mathbf{V}_R+\mathbf{V}_Y+\mathbf{V}_B = 0
\]
\[
\mathbf{Z}_R=\mathbf{Z}_Y=\mathbf{Z}_B,\qquad I_N = I_R+I_Y+I_B = 0
\]

### Unbalanced system
\[
\mathbf{Z}_R \neq \mathbf{Z}_Y \neq \mathbf{Z}_B,\qquad I_N \neq 0
\]

**✅ Check:** Balanced neutral current zero, unbalanced neutral nonzero — correct. The "floating neutral" consequence (over/under-voltage) is correctly described.

### Advantages (qualitative — no formulas to audit)
Constant instantaneous power, ~1.5× power for same frame size, ~25% copper saving, self-starting rotating field, two voltage levels (400 V line / 230 V phase in India), smoother rectification. **These are standard textbook claims and are consistent.**

| Parameter | Balanced | Unbalanced |
|---|---|---|
| Phase voltages | Equal, 120° apart | Unequal / ≠120° |
| Impedances | Equal | Unequal |
| Line currents | Equal, 120° apart | Unequal |
| Neutral current | 0 | ≠0 |
| Neutral wire | Optional | Essential |

**✅ Check:** Comparison table correct.

---

## Formula Audit Summary

| Formula | Status |
|---|---|
| \(f=1/T\), \(\omega=2\pi f\) | ✅ |
| \(V_{pp}=2V_m\) | ✅ |
| \(V_{\text{avg}}=2V_m/\pi\), \(V_{\text{rms}}=V_m/\sqrt{2}\) (sine) | ✅ |
| \(K_f=\pi/(2\sqrt{2})=1.11\), \(K_p=\sqrt{2}=1.414\) | ✅ |
| Triangular/square/sawtooth/half-wave table values | ✅ |
| Polar↔rectangular conversions | ✅ |
| Phasor multiply/divide | ✅ |
| \(Z=R+j(X_L-X_C)\), \(|Z|\), \(\phi\) | ✅ |
| \(X_L=2\pi fL\), \(X_C=1/(2\pi fC)\) | ✅ |
| \(Y=1/Z\), \(|Y|=1/|Z|=\sqrt{G^2+B^2}\) | ✅ |
| **\(G=R/Z^2\), \(B=X/Z^2\)** | ⚠️ **Correction:** should be \(G=R/(R^2+X^2)\), \(B=-X/(R^2+X^2)\) |
| PF \(=\cos\phi=R/|Z|=P/S\) | ✅ |
| \(P=VI\cos\phi=I^2R\), \(Q=VI\sin\phi=I^2X\), \(S=VI\) | ✅ |
| \(S^2=P^2+Q^2\), \(\tan\phi=Q/P\) | ✅ |
| 3-phase voltage equations, \(V_B\) phase | ✅ |
| Balanced \(I_N=0\), unbalanced \(I_N\neq0\) | ✅ |

**Net result:** Everything checks out **except one item** — the admittance component formulas in Section 6. Replace \(B = X/Z^2\) with \(B = -X/(R^2+X^2)\) (and write \(G = R/(R^2+X^2)\) for full rigor). With that single fix, the entire file is formula-accurate.

Want me to continue with **Star/Delta three-phase connections and the \(P=\sqrt{3}V_LI_L\cos\phi\) derivation** (the natural next section), or generate numerical practice on RMS/form-factor/phasors?