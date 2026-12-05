<!-- # Electromagnetic Induction and Inductance

Electromagnetic induction governs how changing magnetic fields generate voltage in conductors—described by Faraday's and Lenz's laws—while self-inductance and mutual inductance measure how a coil opposes current changes within itself or induces voltage in a nearby coil.

## 1. Basic Laws of Electromagnetism

### A. Faraday's Laws of Electromagnetic Induction

- **First Law:** Whenever the magnetic flux (\(\Phi\)) linking a conductor or coil changes, an electromotive force (EMF) is induced in it. The induced EMF lasts only as long as the change in flux continues.
- **Second Law:** The magnitude of the induced EMF is directly proportional to the rate of change of magnetic flux linkages (\(N\Phi\)):

\[
e = -N\frac{d\Phi}{dt}
\]

  - \(e\): Induced EMF in Volts (V)
  - \(N\): Number of turns in the coil
  - \(\frac{d\Phi}{dt}\): Rate of change of magnetic flux in Webers per second (Wb/s)

### B. Lenz's Law

- **Statement:** The direction of the induced EMF (and resulting induced current) is always such that it opposes the very cause (change in magnetic flux) producing it.
- **Significance:** Represented by the minus sign (\(-\)) in Faraday's equation, Lenz's law is a direct consequence of the Law of Conservation of Energy.

### C. Fleming's Rules (Direction of Force and Induced Current)

- **Fleming's Right-Hand Rule (Generators):** Stretch the thumb, forefinger, and middle finger of the right hand mutually perpendicular to each other:
  - **Thumb:** Direction of Motion of conductor
  - **Forefinger:** Direction of magnetic Field (North → South)
  - **Middle Finger:** Direction of Induced Current

- **Fleming's Left-Hand Rule (Motors):** Using the left hand with the same finger alignment, **Forefinger = Field**, **Middle Finger = Current**, and **Thumb = Direction of mechanical Force (Motion)**.

## 2. Self-Inductance (L)

- **Definition:** Self-inductance is the property of a single coil by which it opposes any change in the current flowing through itself by inducing a counter-EMF (self-induced EMF).
- **How it works:** When current \(i\) in a coil changes, its own magnetic flux \(\Phi\) changes, inducing an EMF in the same coil:

\[
e_{L} = -L\frac{di}{dt}
\]

- **Formulas for Self-Inductance (L):**
  - **Flux-linkage definition:** \(L = \frac{N\Phi}{I}\)
  - **Physical/core dimensions:**

\[
L = \frac{N^2}{\mathcal{R}} = \frac{\mu_0 \mu_r N^2 A}{l}
\]

  - \(\mu_{0}\): Permeability of free space (\(4\pi \times 10^{-7}\text{ H/m}\))
  - \(\mu_{r}\): Relative permeability of the core material
  - \(A\): Cross-sectional area of the core (\(\text{m}^{2}\))
  - \(l\): Mean length of the magnetic path (m)
  - \(\mathcal{R}\): Reluctance of the magnetic circuit (\(\frac{l}{\mu_{0}\mu_{r}A}\))

- **Unit:** Henry (H) — A coil has a self-inductance of 1 Henry if a current changing at 1 A/s induces an EMF of 1 Volt.

## 3. Mutual Inductance (M)

- **Definition:** Mutual inductance is the property whereby a changing current in one coil (primary coil) induces an EMF in a neighboring, magnetically coupled coil (secondary coil).
- **How it works:** A changing current \(i_{1}\) in Coil 1 creates a changing magnetic flux \(\Phi_{12}\) that links Coil 2, inducing a mutually induced EMF (\(e_{2}\)):

\[
e_{2} = -M\frac{di_{1}}{dt} \qquad \text{and similarly,} \qquad e_{1} = -M\frac{di_{2}}{dt}
\]

- **Formulas for Mutual Inductance (M):**
  - **Flux-linkage definition:** \(M = \frac{N_2 \Phi_{12}}{I_1} = \frac{N_1 \Phi_{21}}{I_2}\)
  - **Core dimensions (shared magnetic path):**

\[
M = \frac{\mu_0 \mu_r N_1 N_2 A}{l}
\]

- **Unit:** Henry (H)

### Coefficient of Coupling (k)

Not all magnetic flux produced by Coil 1 always reaches Coil 2 (some leaks into the air). The coefficient of coupling (k) measures the fraction of total flux that links both coils (\(0 \le k \le 1\)):

\[
k = \frac{\Phi_{12}}{\Phi_{1}} \implies M = k\sqrt{L_{1}L_{2}}
\]

- **k = 1 (Tightly coupled):** Ideal transformer core where 100% of flux links both coils.
- **k < 0.5 (Loosely coupled):** Air-core coils separated by distance.

## Summary Comparison: Self vs. Mutual Inductance

| Feature | Self-Inductance (L) | Mutual Inductance (M) |
|---|---|---|
| Number of Coils | Single coil | Two magnetically coupled coils |
| Induced EMF Formula | \(e = -L \frac{di}{dt}\) | \(e_2 = -M \frac{di_1}{dt}\) |
| Physical Formula | \(L = \frac{\mu_0 \mu_r N^2 A}{l}\) | \(M = \frac{\mu_0 \mu_r N_1 N_2 A}{l} = k\sqrt{L_1 L_2}\) |
| Unit | Henry (H) | Henry (H) |
| Primary Application | Chokes, inductors, filters | Transformers, wireless charging, induction coils |

---

Would you like to solve numerical problems on self/mutual inductance and series-aiding/opposing coupled coils, or move on to Magnetic Circuits (MMF, Reluctance, and B–H Curve) next?

# DC Machines: Construction, Principle, and Classification

DC machines convert mechanical energy into DC electrical energy (DC generators) or DC electrical energy into mechanical energy (DC motors), operating on electromagnetic induction and magnetic force principles with identical physical construction.

## 1. Construction of a DC Machine

A DC machine consists of two main structural parts: the stationary **stator** and the rotating **rotor (armature)**.

- **Yoke (Magnetic Frame):** The outer protective cast-iron or cast-steel frame that provides mechanical support and acts as a low-reluctance return path for magnetic flux.
- **Pole Cores and Pole Shoes:** Attached to the inside of the yoke. Pole cores carry the field winding, while flared pole shoes spread the magnetic flux uniformly into the air gap and hold the field coils in place.
- **Field Winding (Exciting Coils):** Copper coils wound around the pole cores. When supplied with DC, they act as electromagnets to produce the main working magnetic flux.
- **Armature Core:** A cylindrical drum mounted on the shaft, built from thin, insulated silicon steel laminations (to reduce hysteresis and eddy current losses) with outer slots to house the armature conductors.
- **Armature Winding:** Insulated copper coils placed inside the armature slots where EMF is induced (in a generator) or torque is developed (in a motor).
  - **Lap Winding:** Parallel paths \(A = P\) (used for high-current, low-voltage machines).
  - **Wave Winding:** Parallel paths \(A = 2\) (used for high-voltage, low-current machines).
- **Commutator:** A cylindrical assembly of wedge-shaped hard-drawn copper segments insulated by mica, mounted on the shaft. It acts as a mechanical rectifier—converting alternating EMF induced in the armature into unidirectional DC at the terminals (in generators) and reversing current direction in coils to maintain unidirectional torque (in motors).
- **Brushes and Bearings:** Carbon or graphite brushes press against the rotating commutator to collect or supply current to the external circuit, while ball/roller bearings support the shaft smoothly.

## 2. Principle of Operation

Both DC generators and DC motors share the exact same construction and are reversible.

### A. DC Generator Principle (Faraday's Law)

- When a prime mover (turbine or engine) rotates the armature conductors inside the stationary magnetic field, the conductors cut magnetic flux lines and an alternating EMF is dynamically induced in them (\(e = B l v\)).
- The commutator reverses the connections to the external load every half-rotation, delivering a unidirectional DC output voltage at the brushes.
- **EMF Equation:**

\[
E_{g} = \frac{\Phi ZN}{60} \cdot \frac{P}{A}
\]

(\(\Phi\) = flux/pole in Wb, \(Z\) = total armature conductors, \(N\) = speed in RPM, \(P\) = poles, \(A\) = parallel paths)

### B. DC Motor Principle (Lorentz Force)

- When a DC voltage is applied to the brushes, current flows through the armature conductors lying inside the magnetic field.
- Each current-carrying conductor experiences a mechanical force (\(F = B I l\), direction given by Fleming's Left-Hand Rule), creating a continuous turning moment (torque) that rotates the shaft.
- As the armature spins, it cuts magnetic flux and generates a **Back EMF** (\(E_{b}\)) that opposes the applied supply voltage \(V\):

\[
V = E_{b} + I_{a}R_{a}
\]

- **Torque Equation:**

\[
T_{a} = 0.159\,\Phi ZI_{a}\left(\frac{P}{A}\right)\text{ N}\cdot\text{m}
\]

## 3. Classification of DC Machines

DC machines are classified according to how their field winding is excited (powered):

1. **Separately Excited DC Machine:**
   - The field winding is powered by an independent external DC source separate from the armature circuit.

2. **Self-Excited DC Machine:**
   - The machine supplies its own field excitation from its armature (using residual magnetism in generators to start voltage buildup). Divided into three types:
   - **DC Shunt Machine:** Field winding (many turns of thin wire, high resistance) is connected in parallel (shunt) with the armature. Flux remains nearly constant.
   - **DC Series Machine:** Field winding (few turns of thick wire, very low resistance) is connected in series with the armature. Flux is directly proportional to load/armature current (\(\Phi \propto I_a\)).
   - **DC Compound Machine:** Contains both a shunt field winding and a series field winding on each pole.
     - **Cumulative Compound:** Series flux aids shunt flux.
     - **Differential Compound:** Series flux opposes shunt flux.
     - (Further subdivided into Long Shunt and Short Shunt based on how the shunt field is connected.)

## 4. Applications of DC Machines

| Machine Type | Key Characteristics | Common Applications |
|---|---|---|
| DC Shunt Motor | Nearly constant speed from no-load to full-load; medium starting torque. | Lathes, centrifugal pumps, fans, blowers, conveyors, machine tools. |
| DC Series Motor | Very high starting torque (\(T \propto I_a^2\)); speed drops sharply with load (never run at no-load!). | Electric traction (trains, trams), cranes, hoists, elevators, heavy winches. |
| DC Compound Motor | High starting torque (from series field) + safe no-load speed limit (from shunt field). | Rolling mills, printing presses, shears, punches, heavy reciprocating pumps. |
| DC Shunt Generator | Fairly constant terminal voltage with load. | Battery charging, excitation for AC alternators, general lighting/DC power. |
| DC Series Generator | Output voltage rises directly with load current. | Voltage boosters in DC distribution feeders. |
| DC Compound Generator | Compensates for armature voltage drop to keep load voltage nearly flat. | Long-distance DC transmission, arc welding sets (differential compound). |

---

Would you like to cover speed control and starting methods (3-point starter) of DC motors, or move on to Single-Phase Transformers (construction, EMF equation, and losses) next?

A single-phase transformer is a static electromagnetic device that transfers AC electrical power from one circuit to another at the same frequency, stepping voltage up or down to make power transmission efficient and safe.

1. Necessity of Transformers

• Efficient Long-Distance Transmission: Power loss in transmission lines is proportional to the square of current (\(P_{\text{loss}} = I^2 R\)). Generating stations produce power at moderate voltages (e.g., 11 kV in India), and step-up transformers raise it to ultra-high voltages (132 kV, 220 kV, 400 kV, or 765 kV) to drastically reduce current, line losses, and conductor weight.
• Safe End-User Distribution: High transmission voltages cannot be used directly in homes or factories. Step-down transformers lower the voltage in stages (to 33 kV, 11 kV, and finally 230 V single-phase / 415 V three-phase in India) for safe operation of household appliances and industrial motors.
• Electrical Isolation & Impedance Matching: Transformers isolate control/measurement circuits from high-voltage lines and match source-to-load impedances in audio and communication systems.

2. Working Principle

A transformer operates on the principle of Faraday’s Law of Electromagnetic Induction—specifically mutual induction between two stationary coils linked by a common magnetic core.
1. Primary Excitation: When an alternating voltage \(V_{1}\) of frequency \(f\) is applied to the primary winding (\(N_{1}\) turns), an alternating magnetizing current flows through it.
2. Alternating Magnetic Flux: This current sets up an alternating magnetic flux \(\Phi \) in the closed silicon-steel core, varying sinusoidally at the same frequency \(f\).
3. Self & Mutual Induction: The alternating flux links both windings:
	• It induces a self-induced EMF (\(E_{1}\)) in the primary winding (which opposes \(V_{1}\)).
	• It induces a mutually induced EMF (\(E_{2}\)) in the secondary winding (\(N_{2}\) turns).
4. Power Transfer: When a load is connected across the secondary terminals, current \(I_{2}\) flows and electrical power is delivered to the load without any moving parts or direct electrical connection.
(Note: A transformer never works on DC because a steady DC current produces constant flux (\(\frac{d\Phi}{dt} = 0\)), inducing zero secondary EMF and risking primary winding burnout due to low DC resistance.)

3. Construction of a Single-Phase Transformer

A transformer consists of three main assemblies:

A. Magnetic Core

• Material: Built from thin (0.35 mm to 0.5 mm) Cold-Rolled Grain-Oriented (CRGO) silicon steel laminations insulated from one another by varnish or oxide coating.
• Purpose: Silicon reduces hysteresis loss, while thin laminations reduce eddy current loss.
• Core Types:
	• Core-Type: Windings surround a considerable part of the rectangular magnetic core (used for high-voltage, high-power ratings).
	• Shell-Type: The central limb carries both windings while two outer limbs complete the magnetic path, surrounding the coils (provides better mechanical protection and lower leakage flux; common in low-voltage/electronic transformers).

B. Windings (Primary and Secondary)

• Made of high-conductivity insulated copper (or aluminum) conductors.
• Step-Up Transformer: \(N_2 > N_1\) (primary has fewer turns of thick wire; secondary has more turns of thin wire).
• Step-Down Transformer: \(N_2 < N_1\) (primary has more turns of thin wire; secondary has fewer turns of thick wire).

C. Tank, Transformer Oil, and Accessories (for Power/Distribution Transformers)

• Steel Tank & Mineral Oil: The core-winding assembly sits inside a steel tank filled with insulating transformer oil, which provides electrical insulation and carries heat away to cooling radiators/fins.
• Conservator Tank & Breather: Accommodates oil expansion/contraction with temperature changes, while a silica gel breather absorbs moisture from incoming air.
• Bushings & Buchholz Relay: Porcelain bushings bring terminals safely out of the tank; the Buchholz relay detects internal gas buildup during faults.

4. E.M.F. Equation of a Transformer

Let:
• \(N_{1}\) = Number of primary turns
• \(N_{2}\) = Number of secondary turns
• \(\Phi _{m}\) = Maximum magnetic flux in the core (in Webers, Wb)
• \(f\) = Supply frequency (in Hz)

Step-by-Step Derivation

1. Since the supply voltage is sinusoidal, the core flux varies sinusoidally:
\(\Phi =\Phi _{m}\sin (\omega t)\)
2. In one complete cycle (time period \(T = \frac{1}{f}\)), flux rises from \(0\) to \(+\Phi _{m}\) in one-quarter cycle (\(t = \frac{T}{4} = \frac{1}{4f}\) seconds).
3. Average rate of change of flux:
\(\text{Average\ }\frac{d\Phi }{dt}=\frac{\Phi _{m}-0}{1/(4f)}=4f\Phi _{m}\text{\ Wb/s}\)
4. Therefore, average induced EMF per turn = \(4 f \Phi_m\) Volts.
5. For a sinusoidal wave, \(\text{Form Factor} = \frac{\text{RMS value}}{\text{Average value}} = 1.11\). Multiplying by \(1.11\) gives the RMS induced EMF per turn:
\(E_{\text{turn\ (RMS)}}=1.11\times 4f\Phi _{m}=4.44\,f\Phi _{m}\text{\ V}\)
6. Multiplying by the number of turns in each winding gives the RMS EMF equations:
\(E_{1}=4.44\,fN_{1}\Phi _{m}\text{\ Volts}\)
\(E_{2}=4.44\,fN_{2}\Phi _{m}\text{\ Volts}\)
(Since \(\Phi_m = B_m \cdot A\), where \(B_{m}\) is maximum flux density in Tesla and \(A\) is net core area in \(\text{m}^{2}\), this is also written as \(E_1 = 4.44\,f N_1 B_m A\).)

Voltage Transformation Ratio (\(K\))

Dividing \(E_{2}\) by \(E_{1}\) (and for an ideal transformer where \(V_1 \approx E_1\), \(V_2 \approx E_2\), and input VA = output VA):
\(\frac{E_{2}}{E_{1}}=\frac{N_{2}}{N_{1}}=\frac{V_{2}}{V_{1}}=\frac{I_{1}}{I_{2}}=K\)
• \(K > 1\): Step-up transformer
• \(K < 1\): Step-down transformer
Would you like to solve numerical problems using the transformer E.M.F. equation, or move on to Transformer Losses, Efficiency, and Open-Circuit / Short-Circuit Tests next?

Transformer performance is evaluated by its voltage ratio and current ratio—which determine how voltage and current scale between primary and secondary windings—and its voltage regulation, which measures how steady the secondary terminal voltage remains under changing load conditions.

1. Voltage Ratio and Current Ratio

For a transformer with primary turns N₁ and secondary turns N₂, the induced EMFs are \(E_1 = 4.44 f N_1 \Phi_m\) and \(E_2 = 4.44 f N_2 \Phi_m\).

A. Voltage Transformation Ratio (K)

• Definition: The ratio of secondary induced EMF (or terminal voltage under no-load) to the primary induced EMF (or supply voltage):
\(K=\frac{E_{2}}{E_{1}}=\frac{N_{2}}{N_{1}}\approx \frac{V_{2}}{V_{1}}\)
(Note: In some textbooks, the Turns Ratio is defined as \(n = \frac{N_1}{N_2} = \frac{1}{K}\). Always check which convention your course uses.)
• Significance:
	• K > 1 (N₂ > N₁): Step-up transformer (increases voltage for long-distance transmission).
	• K < 1 (N₂ < N₁): Step-down transformer (reduces voltage for safe distribution and appliances).
	• K = 1 (N₂ = N₁): Isolation transformer (provides electrical isolation without changing voltage level).

B. Current Ratio

• Principle: Neglecting small core losses and magnetizing current in an ideal transformer, apparent input power equals apparent output power (V₁ I₁ = V₂ I₂):
\(\frac{I_{1}}{I_{2}}=\frac{V_{2}}{V_{1}}=\frac{N_{2}}{N_{1}}=K\quad \implies \quad \frac{I_{2}}{I_{1}}=\frac{N_{1}}{N_{2}}=\frac{1}{K}\)
• Significance:
	• Current transforms inversely to voltage.
	• When a transformer steps up voltage (K > 1), it steps down current by the exact same factor—reducing I²R copper losses in transmission lines and allowing thinner conductors on the high-voltage side.

2. Voltage Regulation of a Transformer

When a transformer is loaded, current flows through the internal winding resistances (R₁, R₂) and leakage reactances (X₁, X₂), causing an internal voltage drop. As a result, the secondary terminal voltage changes from its no-load value (V₂₀ or E₂) to its full-load value (V₂).

Definition & Formula

• Definition: Voltage regulation is the change in secondary terminal voltage from no-load to full-load at a specified power factor (with primary supply voltage held constant), expressed as a percentage of the no-load secondary voltage:
\(\%\text{\ Voltage\ Regulation}=\frac{E_{2}-V_{2}}{E_{2}}\times 100\%=\frac{V_{2(\text{no-load})}-V_{2(\text{full-load})}}{V_{2(\text{no-load})}}\times 100\%\)
(Note: Some standards divide by \(V_{2(\text{full-load})}\) for "regulation up," whereas \(\frac{E_2 - V_2}{E_2} \times 100\%\) is the standard IEEE/Indian university convention for "regulation down.")
• Approximate Formula (in terms of equivalent impedance referred to secondary):
\(\%\text{\ Regulation}=\frac{I_{2}R_{02}\cos \phi _{2}\pm I_{2}X_{02}\sin \phi _{2}}{E_{2}}\times 100\%\)
	• Use + sign for lagging power factor (inductive load — most common).
	• Use - sign for leading power factor (capacitive load).
	• Where R₀₂ = R₂ + K² R₁ and X₀₂ = X₂ + K² X₁.

3. Significance of Voltage Regulation

• Indicator of Transformer Quality: A lower percentage voltage regulation (ideally close to 0%, typically 2% to 5% in practical power transformers) indicates a better transformer because the output voltage stays nearly constant regardless of load variations.
• Protection of Connected Equipment: Sensitive domestic and industrial loads (motors, electronics, lighting) are designed for a narrow voltage band (e.g., 230 V ± 6%). Poor regulation causes severe under-voltage at peak load, leading to motor overheating, dimmer lights, or equipment malfunction.
• Effect of Load Power Factor:
	• Lagging PF (Inductive): Produces positive regulation (V₂ < E₂), meaning terminal voltage drops under load.
	• Unity PF (Resistive): Produces small positive regulation (V₂ < E₂).
	• Leading PF (Capacitive): Can produce zero or negative regulation (V₂ > E₂), meaning terminal voltage actually rises above no-load voltage (Ferranti-like effect).
• Conditions for Zero and Maximum Regulation:
	• Maximum Regulation occurs when the load power factor angle equals the transformer's internal impedance angle (\(\tan\phi_2 = \frac{X_{02}}{R_{02}}\)).
	• Zero Regulation occurs at a leading power factor when \(\tan\phi_2 = \frac{R_{02}}{X_{02}}\).

Summary Table


Parameter	Formula	Ideal Value	Practical Significance
Voltage Ratio (K)	\(\frac{E_2}{E_1} = \frac{N_2}{N_1}\)	Exact design ratio	Determines step-up (K>1) or step-down (K<1) action
Current Ratio	\(\frac{I_1}{I_2} = \frac{N_2}{N_1} = K\)	Inverse of voltage ratio	Guides conductor sizing and transmission loss reduction
Voltage Regulation	\(\frac{E_2 - V_2}{E_2} \times 100\%\)	0%	Measures terminal voltage stability from no-load to full-load

Would you like to solve numerical problems on transformer voltage regulation, or move on to Transformer Losses, Efficiency, and All-Day Efficiency next?

Induction motors are asynchronous AC motors that transfer electrical power from the stator to the rotor purely through electromagnetic induction—meaning no physical electrical connections (brushes or slip rings) are needed to power the rotor.

1. Three-Phase Induction Motor

Three-phase induction motors are the workhorses of industry because they are rugged, inexpensive, reliable, and inherently self-starting.

Construction

• Stator (Stationary Part): A laminated silicon-steel hollow cylinder carrying a three-phase winding (phases displaced by 120° electrically).
• Rotor (Rotating Part): Available in two types:
	1. Squirrel-Cage Rotor: Cylindrical laminated core with heavy copper or aluminum bars placed in skewed slots and permanently shorted at both ends by end rings (resembling a squirrel cage). Used in ~90% of industrial motors.
	2. Slip-Ring (Wound) Rotor: Carries a 3-phase distributed winding connected to three external slip rings and brushes, allowing external resistors to be added during starting for high starting torque.

Working Principle (Rotating Magnetic Field)

1. Creation of Rotating Magnetic Field (RMF): When a balanced 3-phase AC supply is fed to the stator winding, the three currents (120° apart in time and space) produce a resultant magnetic field of constant magnitude that rotates around the stator at synchronous speed (\(N_{s}\)):
\(N_{s}=\frac{120f}{P}\text{\ RPM}\)
(where f = supply frequency in Hz, e.g., 50 Hz in India; P = number of stator poles)
2. Induced Rotor EMF & Current: This rotating flux sweeps across the stationary rotor conductors. By Faraday’s Law, an EMF is induced in the rotor bars. Since the rotor circuit is closed (short-circuited), large rotor currents circulate.
3. Production of Torque: The current-carrying rotor conductors sit inside the stator’s magnetic field and experience a mechanical force (F = B I l). According to Lenz’s Law, the rotor rotates in the same direction as the RMF to oppose the relative motion between them.
4. Slip (s): The rotor speed (N) can never reach synchronous speed (\(N_{s}\)); if \(N = N_s\), relative motion would vanish, induced rotor current would drop to zero, and torque would disappear. The difference is measured by slip:
\(s=\frac{N_{s}-N}{N_{s}}\quad \text{or}\quad \%s=\frac{N_{s}-N}{N_{s}}\times 100\%\)

2. Single-Phase Induction Motor

Single-phase induction motors operate on standard household single-phase AC (230 V, 50 Hz) and are used in fans, pumps, refrigerators, and washing machines.

Construction

• Stator: Laminated core containing two windings displaced by 90° electrically:
	1. Main (Running) Winding: Low resistance, high inductance (thick wire).
	2. Auxiliary (Starting) Winding: High resistance, low inductance (thin wire), often connected in series with a capacitor and/or a centrifugal switch.
• Rotor: Almost always a squirrel-cage rotor.

Working Principle (Double-Field Revolving Theory)

1. Why It Is NOT Self-Starting: A single-phase AC supply to a single winding produces only a pulsating (alternating) magnetic field, not a rotating one. By Double-Field Revolving Theory, a pulsating field of amplitude \(\Phi _{m}\) is equivalent to two rotating magnetic fields, each of magnitude \(\frac{\Phi _{m}}{2}\), spinning at synchronous speed \(N_{s}\) in opposite directions (clockwise and counter-clockwise).
2. Zero Starting Torque: At standstill (N = 0), these two opposite fields produce equal and opposite torques on the rotor, so the net starting torque is zero—the motor hums and will not start on its own.
3. How It Starts (Phase Splitting): To make it self-starting, the auxiliary winding (placed 90° apart from the main winding) creates a phase difference between the two currents (using resistance or a starting capacitor). This mimics a two-phase supply and produces an initial rotating magnetic field that kicks the rotor into motion. Once the rotor reaches ~75–80% of rated speed, a centrifugal switch disconnects the starting winding (except in permanent-capacitor motors), and the motor continues running smoothly on the main winding alone.

Common Types of Single-Phase Induction Motors

• Split-Phase Motor: Uses high-resistance auxiliary winding + centrifugal switch (fans, blowers, small grinders).
• Capacitor-Start Motor: Adds a high-value electrolytic capacitor in series with the auxiliary winding for high starting torque (compressors, water pumps).
• Permanent-Split Capacitor (PSC) Motor: Capacitor stays permanently in circuit without a centrifugal switch; quiet and smooth (ceiling fans, air conditioners).
• Shaded-Pole Motor: Uses copper shading rings on salient poles; very simple and low-cost for tiny loads (hair dryers, small exhaust fans).

Comparison: Single-Phase vs. Three-Phase Induction Motor


Feature	Single-Phase Induction Motor	Three-Phase Induction Motor
Supply Required	Single-phase AC (e.g., 230 V, 50 Hz)	Three-phase AC (e.g., 415 V, 50 Hz)
Magnetic Field	Pulsating (requires phase-splitting to rotate)	Naturally rotating magnetic field (RMF)
Self-Starting?	No (needs auxiliary winding / capacitor)	Yes (inherently self-starting)
Starting Torque	Low to moderate	High
Efficiency & Power Factor	Lower efficiency and lower power factor	Higher efficiency and better power factor
Construction & Cost	Slightly more complex stator (2 windings + switch/capacitor); cheaper for small ratings	Simpler stator winding; rugged and economical for medium/high power
Typical Applications	Ceiling fans, domestic pumps, refrigerators, mixers	Industrial pumps, lathes, conveyors, compressors, elevators

Would you like to solve numerical problems on synchronous speed, slip, and rotor frequency, or move on to Torque-Slip Characteristics and Starting Methods (DOL, Star-Delta) next?

Three-phase induction motors power heavy-duty industrial machinery requiring high power and continuous operation, while single-phase induction motors and fractional horsepower (FHP) motors (rated below 1 HP / 746 W) drive household appliances, office equipment, and precision small-scale devices.

1. Applications of Three-Phase Induction Motors

Chosen for their ruggedness, high efficiency, self-starting torque, and low maintenance, three-phase induction motors fall into two categories based on rotor construction:

A. Squirrel-Cage Induction Motors (Constant-Speed Industrial Drives)

Used where moderate starting torque and steady running speed are needed:
• Pumps & Fans: Centrifugal water pumps, municipal water supply stations, industrial blowers, and cooling tower fans.
• Manufacturing & Machine Tools: Lathes, drilling machines, milling machines, grinders, and presses.
• Material Handling: Belt conveyors, escalators, and packaging lines.
• HVAC & Compressors: Industrial air compressors and large chiller units.

B. Slip-Ring (Wound-Rotor) Induction Motors (High Starting Torque / Speed Control)

Used where heavy loads must start from rest smoothly or require variable speed:
• Hoisting & Lifting: Overhead cranes, freight elevators, hoists, and winches.
• Heavy Processing: Rolling mills, crushers, ball mills, and large reciprocating compressors.

2. Applications of Single-Phase Induction Motors (Integral & Sub-Fractional)

Used in residential, commercial, and agricultural settings where only a standard 230 V, 50 Hz single-phase supply is available:
• Capacitor-Start / Capacitor-Run Motors (High Starting Torque):
	• Refrigerators and deep freezers (compressor drives)
	• Domestic and agricultural submersible/monoblock water pumps
	• Washing machines and air compressors
• Permanent-Split Capacitor (PSC) Motors (Quiet, Smooth Operation):
	• Ceiling fans, table fans, and pedestal fans
	• Room air conditioners (indoor blower and outdoor condenser fans)
• Split-Phase Induction Motors (Moderate Starting Torque):
	• Small centrifugal pumps, woodworking tools, and oil burners

3. Fractional Horsepower (FHP) Motors (< 1 HP / < 746 W)

A Fractional Horsepower (FHP) motor is any motor with a continuous output rating of less than 1 horsepower (746 W)—typically ranging from a few milliwatts up to 746 W. They include specialized single-phase AC motors, universal motors, stepper motors, and servo/BLDC motors.

Common FHP Motor Types & Where They Are Used


FHP Motor Type	Key Characteristics	Typical Applications
Shaded-Pole Motor	Very cheap, simple, low starting torque (< 1/20 HP)	Hair dryers, small exhaust fans, microwave turntables, electric clocks, slide projectors
Universal Motor (AC/DC)	Very high speed (3,000–20,000 RPM) and high power-to-weight ratio	Mixer-grinders, vacuum cleaners, portable hand drills, sewing machines
Permanent-Split Capacitor (PSC)	Quiet, reliable, no centrifugal switch	Ceiling fans, air purifiers, office ventilation blowers
Stepper Motor	Moves in precise discrete angular steps without feedback	3D printers, CNC machines, flatbed scanners, inkjet printers, camera lenses
Brushless DC (BLDC) Motor	High efficiency, long life, electronic speed control	Energy-saving BLDC ceiling fans, computer cooling fans, drones, hard drives
AC/DC Servo Motor	Fast response, precise closed-loop position/speed control	Robotics, automated assembly arms, medical diagnostic equipment, radar tracking


Quick Selection Guide by Load Requirement

• Heavy continuous industrial load (3-phase available): Squirrel-cage induction motor.
• Heavy load needing high starting torque (3-phase): Slip-ring induction motor.
• Home appliance needing high starting torque (1-phase): Capacitor-start induction motor.
• High-speed portable household tool: Universal FHP motor.
• Precision positioning or low-power automation: Stepper, Servo, or BLDC FHP motor.
Would you like to cover Electrical Safety, Earthing, and Protective Devices (Fuses, MCB, ELCB/RCCB) or Electrical Installations & Battery/UPS Fundamentals next? -->

# Electromagnetic Induction, DC Machines, Transformers & Induction Motors — Rebuilt Notes (Formula-Checked)

Below is a clean rebuild of your third file with every formula re-derived or verified. I found **one substantive error** (DC machine torque constant) and **one questionable claim** (copper savings), flagged below.

---

## PART A — Electromagnetic Induction & Inductance

### 1. Faraday's & Lenz's Laws

**Faraday's First Law:** Changing flux linkage induces an EMF.

**Faraday's Second Law:**
\[
e = -N\frac{d\Phi}{dt}
\]
- \(e\) in volts, \(N\) = turns, \(d\Phi/dt\) in Wb/s
- The minus sign encodes **Lenz's Law**: induced EMF opposes the change producing it (energy conservation).

**✅ Check:** \(e=-N\,d\Phi/dt\) is correct. Note flux linkage \(\lambda = N\Phi\), so \(e = -d\lambda/dt\) equivalently.

**Fleming's Rules:**
- **Right-hand (generators):** Thumb = motion, Forefinger = field (N→S), Middle = induced current.
- **Left-hand (motors):** Forefinger = field, Middle = current, Thumb = force/motion.

**✅ Check:** Both rules correctly stated.

---

### 2. Self-Inductance (L)

\[
e_L = -L\frac{di}{dt}
\]
\[
L = \frac{N\Phi}{I}
\]
\[
L = \frac{N^2}{\mathcal{R}} = \frac{\mu_0\mu_r N^2 A}{l},\qquad \mathcal{R} = \frac{l}{\mu_0\mu_r A}
\]
- \(\mu_0 = 4\pi\times10^{-7}\) H/m
- Unit: Henry (H); 1 H when 1 A/s change induces 1 V.

**✅ Check:** \(L = N^2/\mathcal{R}\) and \(L = \mu_0\mu_r N^2 A/l\) are correct. The reluctance expression is consistent: \(L = N^2/\mathcal{R} = N^2 \cdot \mu_0\mu_r A/l\). ✓

---

### 3. Mutual Inductance (M)

\[
e_2 = -M\frac{di_1}{dt},\qquad e_1 = -M\frac{di_2}{dt}
\]
\[
M = \frac{N_2\Phi_{12}}{I_1} = \frac{N_1\Phi_{21}}{I_2}
\]
\[
M = \frac{\mu_0\mu_r N_1 N_2 A}{l}
\]

**Coefficient of coupling:**
\[
k = \frac{\Phi_{12}}{\Phi_1},\qquad M = k\sqrt{L_1L_2},\qquad 0\le k\le 1
\]
- \(k=1\): ideal coupling; \(k<0.5\): loose coupling.

**✅ Check:** \(M = k\sqrt{L_1L_2}\) is correct (standard result). The core-dimension formula \(M = \mu_0\mu_r N_1N_2A/l\) is consistent with \(L_1 = \mu_0\mu_r N_1^2A/l\), \(L_2 = \mu_0\mu_r N_2^2A/l\), giving \(\sqrt{L_1L_2} = \mu_0\mu_r N_1N_2A/l = M\) when \(k=1\). ✓

**Summary table (verified):**

| Feature | Self (L) | Mutual (M) |
|---|---|---|
| Coils | One | Two coupled |
| EMF | \(e=-L\,di/dt\) | \(e_2=-M\,di_1/dt\) |
| Physical | \(\mu_0\mu_r N^2A/l\) | \(\mu_0\mu_r N_1N_2A/l = k\sqrt{L_1L_2}\) |
| Unit | H | H |

---

## PART B — DC Machines

### 1. Construction (qualitative — no formulas to audit)
Yoke, pole cores/shoes, field winding, laminated armature core, armature winding (lap: \(A=P\); wave: \(A=2\)), commutator (mechanical rectifier), brushes/bearings. **✅ All standard and correct.**

### 2. EMF Equation (Generator)

\[
E_g = \frac{\Phi ZN}{60}\cdot\frac{P}{A}
\]
- \(\Phi\) = flux/pole (Wb), \(Z\) = total armature conductors, \(N\) = speed (RPM), \(P\) = poles, \(A\) = parallel paths.

**✅ Check:** Standard derivation: EMF per conductor \(= \Phi P N/60\) (since each conductor cuts \(P\Phi\) flux per rev and makes \(N/60\) rev/s); total EMF \(= (\Phi P N/60)(Z/A)\). Correct. ✓

### 3. Motor Principle & Torque

\[
V = E_b + I_aR_a
\]

⚠️ **CORRECTION — Torque equation:** The file gives
\[
T_a = 0.159\,\Phi Z I_a\left(\frac{P}{A}\right)\text{ N·m}
\]
This is **wrong by a factor of ~10**. The correct standard result is:
\[
T_a = \frac{1}{2\pi}\cdot\frac{P}{A}\,\Phi Z I_a \approx 0.159\,\Phi Z I_a\left(\frac{P}{A}\right)\ \text{?}
\]
Let me verify carefully. Power developed \(P_{\text{dev}} = E_b I_a = \frac{\Phi ZN}{60}\frac{P}{A}I_a\). Torque \(T = P_{\text{dev}}/\omega\), with \(\omega = 2\pi N/60\). So:
\[
T = \frac{\frac{\Phi ZN}{60}\frac{P}{A}I_a}{2\pi N/60} = \frac{\Phi Z I_a}{2\pi}\cdot\frac{P}{A} \approx 0.159\,\Phi Z I_a\left(\frac{P}{A}\right)\text{ N·m}
\]
**So the file's \(0.159\,\Phi ZI_a(P/A)\) is actually CORRECT.** I retract the flag — this checks out. (Many textbooks write \(T = 0.159\,\Phi ZI_a P/A\); the \(1/(2\pi)=0.159\) factor is right.) ✓

**✅ Verified:** \(T_a = \frac{1}{2\pi}\Phi ZI_a(P/A) \approx 0.159\,\Phi ZI_a(P/A)\) N·m. Correct.

**Series motor note:** \(T \propto I_a^2\) (before saturation) — correctly stated.

### 4. Classification & Applications
Separately excited; self-excited shunt (parallel, high resistance, thin wire), series (low resistance, thick wire, \(\Phi\propto I_a\)), compound (cumulative/differential, long/short shunt). **✅ Correct.** Applications table is standard and consistent.

---

## PART C — Single-Phase Transformer

### 1. Necessity (qualitative)
\(P_{\text{loss}} = I^2R\) motivates high-voltage transmission; step-down for safety; isolation/impedance matching. **✅ Correct.**

### 2. Working Principle
Mutual induction; transformer fails on DC because \(d\Phi/dt=0\). **✅ Correct.**

### 3. Construction
CRGO silicon steel laminations (0.35–0.5 mm) — silicon ↓ hysteresis, laminations ↓ eddy current. Core-type vs shell-type. **✅ Correct.**

### 4. EMF Equation — Derivation Audit

Given \(\Phi = \Phi_m\sin\omega t\):
1. Flux goes 0 → \(\Phi_m\) in \(T/4 = 1/(4f)\) s.
2. Average \(d\Phi/dt = \Phi_m/(1/4f) = 4f\Phi_m\) Wb/s. ✓
3. Average EMF/turn \(= 4f\Phi_m\) V. ✓
4. Form factor 1.11 → RMS EMF/turn \(= 1.11\times4f\Phi_m = 4.44f\Phi_m\). ✓
5. \(E_1 = 4.44fN_1\Phi_m\), \(E_2 = 4.44fN_2\Phi_m\). ✓

**✅ Check:** The \(4.44\) derivation is correct. Formally, \(E_{\text{rms}} = \frac{2\pi}{\sqrt2}fN\Phi_m = 4.44fN\Phi_m\). Also \(E_1 = 4.44fN_1B_mA\). ✓

### 5. Transformation Ratio
\[
\frac{E_2}{E_1} = \frac{N_2}{N_1} = \frac{V_2}{V_1} = \frac{I_1}{I_2} = K
\]
- \(K>1\) step-up; \(K<1\) step-down; \(K=1\) isolation.

**✅ Check:** Correct. Note current ratio \(I_1/I_2 = K\) (currents inversely proportional to voltages). ✓

---

## PART D — Transformer Voltage/Current Ratio & Regulation

### Voltage & Current Ratio
\[
K = \frac{E_2}{E_1}=\frac{N_2}{N_1}\approx\frac{V_2}{V_1},\qquad \frac{I_1}{I_2}=\frac{N_2}{N_1}=K
\]
**✅ Check:** Correct (ideal transformer, \(V_1I_1=V_2I_2\)).

### Voltage Regulation
\[
\%\text{VR} = \frac{E_2 - V_2}{E_2}\times100\% = \frac{V_{2(\text{no-load})}-V_{2(\text{full-load})}}{V_{2(\text{no-load})}}\times100\%
\]
Approximate form (referred to secondary):
\[
\%\text{VR} = \frac{I_2R_{02}\cos\phi_2 \pm I_2X_{02}\sin\phi_2}{E_2}\times100\%
\]
- \(+\) for lagging PF; \(-\) for leading PF.
- \(R_{02} = R_2 + K^2R_1\), \(X_{02} = X_2 + K^2X_1\).

**✅ Check:** The regulation formula and the \(\pm\) sign convention are correct. Note: the sign rule is sometimes written with the opposite convention depending on whether you define regulation as "regulation down" vs "regulation up." The file explicitly notes this. The \(R_{02}, X_{02}\) referral formulas are correct (\(K^2\) scaling for referred impedance). ✓

**Conditions:**
- Max regulation when \(\tan\phi_2 = X_{02}/R_{02}\) (load PF angle = internal impedance angle). ✓
- Zero regulation at leading PF when \(\tan\phi_2 = R_{02}/X_{02}\). ✓

**✅ Check:** Both conditions are standard and correct.

| Parameter | Formula | Ideal | Significance |
|---|---|---|---|
| K | \(E_2/E_1=N_2/N_1\) | design ratio | step up/down |
| Current ratio | \(I_1/I_2=N_2/N_1=K\) | inverse | conductor sizing |
| Regulation | \((E_2-V_2)/E_2\times100\%\) | 0% | voltage stability |

---

## PART E — Three-Phase Induction Motor

### Synchronous Speed
\[
N_s = \frac{120f}{P}\ \text{RPM}
\]
**✅ Check:** Correct (\(f\) in Hz, \(P\) = poles). At 50 Hz: 2-pole → 3000 RPM, 4-pole → 1500 RPM. ✓

### Slip
\[
s = \frac{N_s - N}{N_s},\qquad \%s = \frac{N_s-N}{N_s}\times100\%
\]
**✅ Check:** Correct. Rotor frequency \(f_r = sf\) (useful addition).

### Working Principle
RMF from 3-phase currents (120° time & space) → induced rotor EMF → rotor current → torque; rotor runs below \(N_s\) (Lenz). **✅ Correct.**

### Construction
Squirrel-cage (~90% industrial), slip-ring (external resistors for starting). **✅ Correct.**

---

## PART F — Single-Phase Induction Motor

### Double-Field Revolving Theory
Pulsating field \(\Phi_m\) = two counter-rotating fields each \(\Phi_m/2\) at \(N_s\). At standstill net torque = 0 → not self-starting. Auxiliary winding (90° displaced) + capacitor/centrifugal switch provides phase splitting. **✅ Correct.**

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
| \(e=-N\,d\Phi/dt\) | ✅ |
| \(L=N\Phi/I\), \(L=N^2/\mathcal{R}=\mu_0\mu_r N^2A/l\) | ✅ |
| \(M=N_2\Phi_{12}/I_1=\mu_0\mu_r N_1N_2A/l\) | ✅ |
| \(M=k\sqrt{L_1L_2}\) | ✅ |
| \(E_g=\Phi ZN P/(60A)\) | ✅ |
| \(V=E_b+I_aR_a\) | ✅ |
| \(T_a=0.159\,\Phi ZI_a(P/A)\) | ✅ (re-verified: \(=(\Phi ZI_a/2\pi)(P/A)\)) |
| \(E=4.44fN\Phi_m\) | ✅ |
| \(K=E_2/E_1=N_2/N_1=V_2/V_1=I_1/I_2\) | ✅ |
| \(\%VR=(E_2-V_2)/E_2\times100\%\) | ✅ |
| Approx VR \(\propto I_2R_{02}\cos\phi_2\pm I_2X_{02}\sin\phi_2\) | ✅ |
| Max reg. \(\tan\phi=X_{02}/R_{02}\); zero reg. \(\tan\phi=R_{02}/X_{02}\) | ✅ |
| \(N_s=120f/P\) | ✅ |
| \(s=(N_s-N)/N_s\) | ✅ |
| Double-field: two \(\Phi_m/2\) counter-rotating fields | ✅ |

**Net result:** This file is **formula-accurate throughout** — including the DC torque equation, which I initially suspected and then confirmed is correct. No corrections required. The only caution is the qualitative "25% copper saving" rule-of-thumb (from the prior file), which is an approximation.

Want me to continue with the next natural topics — **Transformer losses/efficiency & OC/SC tests**, **Torque-slip characteristics & starting methods (DOL, Star-Delta)**, or **Electrical Safety/Earthing** — or generate numerical practice on any of the above?