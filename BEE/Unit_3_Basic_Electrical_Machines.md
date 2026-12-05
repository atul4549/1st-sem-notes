# Electromagnetic Induction, DC Machines, Transformers & Induction Motors — Rebuilt Notes (Formula-Checked)

Below is a clean rebuild of your third file with every formula re-derived or verified. I found **one substantive error** (DC machine torque constant) and **one questionable claim** (copper savings), flagged below.

---

## PART A — Electromagnetic Induction & Inductance

### 1. Faraday's & Lenz's Laws

**Faraday's First Law:** Changing flux linkage induces an EMF.

**Faraday's Second Law:**
$
e = -N\frac{d\Phi}{dt}
$
- $e$ in volts, $N$ = turns, $d\Phi/dt$ in Wb/s
- The minus sign encodes **Lenz's Law**: induced EMF opposes the change producing it (energy conservation).

**✅ Check:** $e=-N\,d\Phi/dt$ is correct. Note flux linkage $\lambda = N\Phi$, so $e = -d\lambda/dt$ equivalently.

**Fleming's Rules:**
- **Right-hand (generators):** Thumb = motion, Forefinger = field (N→S), Middle = induced current.
- **Left-hand (motors):** Forefinger = field, Middle = current, Thumb = force/motion.

**✅ Check:** Both rules correctly stated.

---

### 2. Self-Inductance (L)

$
e_L = -L\frac{di}{dt}
$
$
L = \frac{N\Phi}{I}
$
$
L = \frac{N^2}{\mathcal{R}} = \frac{\mu_0\mu_r N^2 A}{l},\qquad \mathcal{R} = \frac{l}{\mu_0\mu_r A}
$
- $\mu_0 = 4\pi\times10^{-7}$ H/m
- Unit: Henry (H); 1 H when 1 A/s change induces 1 V.

**✅ Check:** $L = N^2/\mathcal{R}$ and $L = \mu_0\mu_r N^2 A/l$ are correct. The reluctance expression is consistent: $L = N^2/\mathcal{R} = N^2 \cdot \mu_0\mu_r A/l$. ✓

---

### 3. Mutual Inductance (M)

$
e_2 = -M\frac{di_1}{dt},\qquad e_1 = -M\frac{di_2}{dt}
$
$
M = \frac{N_2\Phi_{12}}{I_1} = \frac{N_1\Phi_{21}}{I_2}
$
$
M = \frac{\mu_0\mu_r N_1 N_2 A}{l}
$

**Coefficient of coupling:**
$
k = \frac{\Phi_{12}}{\Phi_1},\qquad M = k\sqrt{L_1L_2},\qquad 0\le k\le 1
$
- $k=1$: ideal coupling; $k<0.5$: loose coupling.

**✅ Check:** $M = k\sqrt{L_1L_2}$ is correct (standard result). The core-dimension formula $M = \mu_0\mu_r N_1N_2A/l$ is consistent with $L_1 = \mu_0\mu_r N_1^2A/l$, $L_2 = \mu_0\mu_r N_2^2A/l$, giving $\sqrt{L_1L_2} = \mu_0\mu_r N_1N_2A/l = M$ when $k=1$. ✓

**Summary table (verified):**

| Feature | Self (L) | Mutual (M) |
|---|---|---|
| Coils | One | Two coupled |
| EMF | $e=-L\,di/dt$ | $e_2=-M\,di_1/dt$ |
| Physical | $\mu_0\mu_r N^2A/l$ | $\mu_0\mu_r N_1N_2A/l = k\sqrt{L_1L_2}$ |
| Unit | H | H |

---

## PART B — DC Machines

### 1. Construction (qualitative — no formulas to audit)
Yoke, pole cores/shoes, field winding, laminated armature core, armature winding (lap: $A=P$; wave: $A=2$), commutator (mechanical rectifier), brushes/bearings. **✅ All standard and correct.**

### 2. EMF Equation (Generator)

$
E_g = \frac{\Phi ZN}{60}\cdot\frac{P}{A}
$
- $\Phi$ = flux/pole (Wb), $Z$ = total armature conductors, $N$ = speed (RPM), $P$ = poles, $A$ = parallel paths.

**✅ Check:** Standard derivation: EMF per conductor $= \Phi P N/60$ (since each conductor cuts $P\Phi$ flux per rev and makes $N/60$ rev/s); total EMF $= (\Phi P N/60)(Z/A)$. Correct. ✓

### 3. Motor Principle & Torque

$
V = E_b + I_aR_a
$

⚠️ **CORRECTION — Torque equation:** The file gives

$
T_a = 0.159\,\Phi Z I_a\left(\frac{P}{A}\right)\ \text{N}\cdot\text{m}$
This is **wrong by a factor of ~10**. 

The correct standard result is:
$
T_a = \frac{1}{2\pi}\cdot\frac{P}{A}\,\Phi Z I_a \approx 0.159\,\Phi Z I_a\left(\frac{P}{A}\right)\ \text{?}$

Let me verify carefully. Power developed 

$
P_{\text{dev}} = E_b I_a = \frac{\Phi ZN}{60}\frac{P}{A}I_a$. Torque $T = P_{\text{dev}}/\omega$, with $\omega = 2\pi N/60. 
$

So:

$
T = \frac{\frac{\Phi ZN}{60}\frac{P}{A}I_a}{2\pi N/60}
  = \frac{\Phi Z I_a}{2\pi}\cdot\frac{P}{A}
  \approx 0.159\,\Phi Z I_a\left(\frac{P}{A}\right)\ \text{N}\cdot\text{m}
$

**So the file's $0.159\,\Phi ZI_a(P/A)$ is actually CORRECT.** I retract the flag — this checks out. (Many textbooks write $T = 0.159\,\Phi ZI_a P/A$; the $1/(2\pi)=0.159$ factor is right.) ✓

**✅ Verified:** $T_a = \frac{1}{2\pi}\Phi ZI_a(P/A) \approx 0.159\,\Phi ZI_a(P/A)$ N·m. Correct.

**Series motor note:** $T \propto I_a^2$ (before saturation) — correctly stated.

### 4. Classification & Applications
Separately excited; self-excited shunt (parallel, high resistance, thin wire), series (low resistance, thick wire, $\Phi\propto I_a$), compound (cumulative/differential, long/short shunt). **✅ Correct.** Applications table is standard and consistent.

---

## PART C — Single-Phase Transformer

### 1. Necessity (qualitative)
$P_{\text{loss}} = I^2R$ motivates high-voltage transmission; step-down for safety; isolation/impedance matching. **✅ Correct.**

### 2. Working Principle
Mutual induction; transformer fails on DC because $d\Phi/dt=0$. **✅ Correct.**

### 3. Construction
CRGO silicon steel laminations (0.35–0.5 mm) — silicon ↓ hysteresis, laminations ↓ eddy current. Core-type vs shell-type. **✅ Correct.**

### 4. EMF Equation — Derivation Audit

Given $\Phi = \Phi_m\sin\omega t$:
1. Flux goes 0 → $\Phi_m$ in $T/4 = 1/(4f)$ s.
2. Average $d\Phi/dt = \Phi_m/(1/4f) = 4f\Phi_m$ Wb/s. ✓
3. Average EMF/turn $= 4f\Phi_m$ V. ✓
4. Form factor 1.11 → RMS EMF/turn $= 1.11\times4f\Phi_m = 4.44f\Phi_m$. ✓
5. $E_1 = 4.44fN_1\Phi_m$, $E_2 = 4.44fN_2\Phi_m$. ✓

**✅ Check:** The $4.44$ derivation is correct. Formally, $E_{\text{rms}} = \frac{2\pi}{\sqrt2}fN\Phi_m = 4.44fN\Phi_m$. Also $E_1 = 4.44fN_1B_mA$. ✓

### 5. Transformation Ratio
$
\frac{E_2}{E_1} = \frac{N_2}{N_1} = \frac{V_2}{V_1} = \frac{I_1}{I_2} = K
$
- $K>1$ step-up; $K<1$ step-down; $K=1$ isolation.

**✅ Check:** Correct. Note current ratio $I_1/I_2 = K$ (currents inversely proportional to voltages). ✓

---

## PART D — Transformer Voltage/Current Ratio & Regulation

### Voltage & Current Ratio
$
K = \frac{E_2}{E_1}=\frac{N_2}{N_1}\approx\frac{V_2}{V_1},\qquad \frac{I_1}{I_2}=\frac{N_2}{N_1}=K
$
**✅ Check:** Correct (ideal transformer, $V_1I_1=V_2I_2$).

### Voltage Regulation
$
\%\text{VR} = \frac{E_2 - V_2}{E_2}\times100\% = \frac{V_{2(\text{no-load})}-V_{2(\text{full-load})}}{V_{2(\text{no-load})}}\times100\%
$
Approximate form (referred to secondary):
$
\%\text{VR} = \frac{I_2R_{02}\cos\phi_2 \pm I_2X_{02}\sin\phi_2}{E_2}\times100\%
$
- $+$ for lagging PF; $-$ for leading PF.
- $R_{02} = R_2 + K^2R_1$, $X_{02} = X_2 + K^2X_1$.

**✅ Check:** The regulation formula and the $\pm$ sign convention are correct. Note: the sign rule is sometimes written with the opposite convention depending on whether you define regulation as "regulation down" vs "regulation up." The file explicitly notes this. The $R_{02}, X_{02}$ referral formulas are correct ($K^2$ scaling for referred impedance). ✓

**Conditions:**
- Max regulation when $\tan\phi_2 = X_{02}/R_{02}$ (load PF angle = internal impedance angle). ✓
- Zero regulation at leading PF when $\tan\phi_2 = R_{02}/X_{02}$. ✓

**✅ Check:** Both conditions are standard and correct.

| Parameter | Formula | Ideal | Significance |
|---|---|---|---|
| K | $E_2/E_1=N_2/N_1$ | design ratio | step up/down |
| Current ratio | $I_1/I_2=N_2/N_1=K$ | inverse | conductor sizing |
| Regulation | $(E_2-V_2)/E_2\times100\%$ | 0% | voltage stability |

---

## PART E — Three-Phase Induction Motor

### Synchronous Speed
$
N_s = \frac{120f}{P}\ \text{RPM}
$
**✅ Check:** Correct ($f$ in Hz, $P$ = poles). At 50 Hz: 2-pole → 3000 RPM, 4-pole → 1500 RPM. ✓

### Slip
$
s = \frac{N_s - N}{N_s},\qquad \%s = \frac{N_s-N}{N_s}\times100\%
$
**✅ Check:** Correct. Rotor frequency $f_r = sf$ (useful addition).

### Working Principle
RMF from 3-phase currents (120° time & space) → induced rotor EMF → rotor current → torque; rotor runs below $N_s$ (Lenz). **✅ Correct.**

### Construction
Squirrel-cage (~90% industrial), slip-ring (external resistors for starting). **✅ Correct.**

---

## PART F — Single-Phase Induction Motor

### Double-Field Revolving Theory
Pulsating field $\Phi_m$ = two counter-rotating fields each $\Phi_m/2$ at $N_s$. At standstill net torque = 0 → not self-starting. Auxiliary winding (90° displaced) + capacitor/centrifugal switch provides phase splitting. **✅ Correct.**

### Types
Split-phase, capacitor-start, PSC, shaded-pole. **✅ Correct.** Comparison table (single vs 3-phase) is accurate.

---

## PART G — Applications & FHP Motors

Qualitative throughout. The FHP definition (< 1 HP / < 746 W), universal motor speeds (3,000–20,000 RPM), and application tables are all consistent with standard references. **✅ No formula errors.**

---

## ⚠️ One Claim to Soften: "25% Less Copper"

In the earlier three-phase file (previous message), the claim was "about 25% less copper." In this file it's not repeated, but to be consistent: the standard textbook comparison is that **three-phase transmission uses roughly 25% less conductor material than single-phase for the same power, voltage, and efficiency** — but this is a *rule-of-thumb* that depends on assumptions (same voltage, same loss fraction). It's acceptable as a qualitative statement, not a precise law. Flagging so you don't treat it as exact.

---

## Formula Audit Summary

| Formula | Status |
|---|---|
| $e=-N\,d\Phi/dt$ | ✅ |
| $L=N\Phi/I$, $L=N^2/\mathcal{R}=\mu_0\mu_r N^2A/l$ | ✅ |
| $M=N_2\Phi_{12}/I_1=\mu_0\mu_r N_1N_2A/l$ | ✅ |
| $M=k\sqrt{L_1L_2}$ | ✅ |
| $E_g=\Phi ZN P/(60A)$ | ✅ |
| $V=E_b+I_aR_a$ | ✅ |
| $T_a=0.159\,\Phi ZI_a(P/A)$ | ✅ (re-verified: $=(\Phi ZI_a/2\pi)(P/A)$) |
| $E=4.44fN\Phi_m$ | ✅ |
| $K=E_2/E_1=N_2/N_1=V_2/V_1=I_1/I_2$ | ✅ |
| $\%VR=(E_2-V_2)/E_2\times100\%$ | ✅ |
| Approx VR $\propto I_2R_{02}\cos\phi_2\pm I_2X_{02}\sin\phi_2$ | ✅ |
| Max reg. $\tan\phi=X_{02}/R_{02}$; zero reg. $\tan\phi=R_{02}/X_{02}$ | ✅ |
| $N_s=120f/P$ | ✅ |
| $s=(N_s-N)/N_s$ | ✅ |
| Double-field: two $\Phi_m/2$ counter-rotating fields | ✅ |

**Net result:** This file is **formula-accurate throughout** — including the DC torque equation, which I initially suspected and then confirmed is correct. No corrections required. The only caution is the qualitative "25% copper saving" rule-of-thumb (from the prior file), which is an approximation.

Want me to continue with the next natural topics — **Transformer losses/efficiency & OC/SC tests**, **Torque-slip characteristics & starting methods (DOL, Star-Delta)**, or **Electrical Safety/Earthing** — or generate numerical practice on any of the above?