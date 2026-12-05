# 📘 AI Fundamentals — Study Notes (Part 2)

---

## 1. The Three Learning Paradigms

| Paradigm | Analogy | Data | Core Goal |
|---|---|---|---|
| **Supervised** | Studying with an answer key | **Labeled** (Input + Correct Output) | Predict known outcomes |
| **Unsupervised** | Sorting an unlabeled pile | **Unlabeled** (Input only) | Discover hidden patterns |
| **Reinforcement** | Training a pet with rewards | **Live environment** | Learn best sequence of actions |

---

## 2. Supervised Learning (Learning by Example)

> Teacher + answer key → machine learns input→output mapping → predicts on new data.

**Two Main Tasks:**

### 🔹 Classification — "Which group?"
- Predicts a **discrete label**
- **Binary:** Yes/No, Safe/Unsafe
- **Multi-class:** digits 0–9; vehicle = car/auto/bus/motorcycle
- *Examples:* Spam filter, X-ray fracture detection, bridge photo "Crack vs. No Crack", diabetic retinopathy Present/Absent, transaction Legitimate/Fraudulent

### 🔹 Regression — "How much?"
- Predicts a **continuous number** (decimals, negatives, large quantities)
- Learns how features push a numerical outcome up/down
- *Examples:* Peak electrical load (MW), crop yield (quintals/hectare), flat price (₹ Lakhs)

### Classification vs. Regression

| Feature | Classification | Regression |
|---|---|---|
| Question | What category? | How much/many? |
| Output | Discrete labels (words, IDs, flags) | Continuous numbers |
| Civil example | Crack vs. No Crack | Structural lifespan (years) |
| Energy example | Transformer Normal vs. Overheating | Peak load forecast (MW) |
| Accuracy metric | % correct labels | Average margin of error (±12 MW) |

> 💡 **Same problem, two framings:** Rainfall → Regression: "42.5 mm" | Classification: "Dry / Light Rain / Heavy Rain Warning"

---

## 3. Unsupervised Learning

> No answer key, no guidance → AI finds hidden structure on its own.

**Two Main Tasks:**
- **Clustering** — group similar items
- **Anomaly Detection** — flag rare items breaking the pattern

*Examples:* E-commerce shopper segments, mood playlists, banks flagging unusual card spending

---

## 4. Clustering (Deep Dive)

**How it works:**
1. Convert every item into **numerical features** → plot on conceptual map
2. Similar items land **close together**, different ones far apart
3. Algorithm draws boundaries around **dense neighborhoods** → Cluster 1, 2, 3…
4. **Human expert** interprets and names each cluster

**Examples:**
- **Geotechnical:** Soil sensor data (moisture, grain size, density, shear strength) → Cluster A: dense clay, B: loose sandy silt, C: waterlogged loam → maps underground strata
- **Predictive Maintenance:** Turbine accelerometer data → Cluster 1: healthy idle, 2: normal heavy load, 3: abnormal wobble (early bearing wear)
- **Urban/Telecom:** Mobile tower density + timestamps → commercial hubs, residential zones, transit corridors

### Classification (Supervised) vs. Clustering (Unsupervised)

| Feature | Classification | Clustering |
|---|---|---|
| Predefined categories? | ✅ Known before training | ❌ Discovered from scratch |
| Training data | Labeled examples | Raw, unlabeled |
| Question | "Which known bucket?" | "What natural groups exist?" |
| Use when | You know target categories | Exploring unknown data |

---

## 5. Decision Trees

> Predictions via a sequence of **yes/no questions** — a transparent flowchart, not a black box.

**Anatomy (like "20 Questions" flipped upside down):**
1. **Root Node** — top, most important splitting question
2. **Branches** — possible answers (Yes/No, High/Low)
3. **Internal Nodes** — follow-up questions
4. **Leaf Nodes** — final prediction/decision

**Example — Pump Inspection:**
`Vibration > 5?` → Yes → `Temperature > 80°C?` → No → **"SCHEDULE Checkup"**
*(Input: Vibration 7 mm/s, Temp 65°C)*

**How it's built (ML way):** Feed thousands of historical records; AI tests cutoff numbers to find questions that separate healthy vs. broken most cleanly → strongest clues at top. *(No human-written rules.)*

### Strengths vs. Limitations

| ✅ Strengths | ❌ Limitations |
|---|---|
| Easy to understand (transparent) | **Overfitting** — deep trees memorize quirks |
| Handles mixed data (numbers + categories) | **Fragility** — small data change → different tree |
| Fast predictions (one path top→bottom) | Struggles with raw images/audio/text |

> 💡 **Fix:** Combine hundreds of trees → **Random Forest** ("committee" where every tree votes)

---

## 6. Overfitting vs. Underfitting

> **Overfitting** = memorizing training noise → 100% in lab, fails in real world.
> *Like a student memorizing practice-test answers without understanding concepts.*

### The Three Modes of Learning

| Mode | Description | Performance |
|---|---|---|
| **Underfitting** (too simple) | Hasn't learned enough; misses obvious trends | Poor in lab AND real world |
| **Good Fit / Generalization** (just right) | Captures true, broad rules; accepts minor imperfections | Good everywhere |
| **Overfitting** (too complex) | Contorts rules to fit every quirk/typo/coincidence | Perfect in lab, fails in real world |

### Real-World Examples

- **🐺 Husky vs. Wolf:** Lab ~100% accurate, failed in real world — wolves were photographed in **snow**, huskies on **grass**. AI learned "snow = wolf."
- **🏗️ Concrete Cracks:** Trained only on sunny-afternoon photos → learned "dark diagonal shadows = crack" → false alarms on overcast days, real cracks missed.
- **⚡ Weather Quirks:** Noticed rain on July Tuesdays spiked load → treats coincidence as law of nature → bad forecasts.

### How Engineers Prevent Overfitting

| Technique | Intuition |
|---|---|
| **Train/Test Split** | Hold back ~20% in a "vault" as a surprise final exam |
| **More Diverse Data** | Varied lighting, angles, seasons, locations → no shortcuts |
| **Simpler Models** | Limit tree depth / complexity → focus on big reliable patterns |
| **Data Augmentation** | Flip, crop, blur images → learn the core object, not camera quirks |

---

## 7. False Alarms vs. Missed Dangers (The Engineering Tradeoff)

> Every AI decision trades off two error types. You **cannot eliminate both** — tune sensitivity based on which mistake costs more.

### The Two Types of Mistakes

| Error | Formal Name | What Happens | Consequences |
|---|---|---|---|
| **False Alarm** | False Positive | AI cries wolf — predicts fault when healthy | Wasted time, unnecessary maintenance, downtime, **alarm fatigue** |
| **Missed Danger** | False Negative | AI silent during real crisis — labels hazard "safe" | Catastrophic failure, injuries, loss of life, regulatory penalties |

### The Sensitivity Dial (Smoke Detector Analogy)

- **Sensitivity UP** → catches every wisp of smoke (≈zero missed dangers) but fires on every toast (high false alarms)
- **Sensitivity DOWN** → peaceful cooking (low false alarms) but a slow electrical fire goes undetected (high missed dangers)

> ⚖️ Moving the **decision threshold** = the core engineering tradeoff: reducing one error almost always increases the other.

### Industry Tradeoffs in Action

| Domain | Cost of False Alarm | Cost of Missed Danger | Priority |
|---|---|---|---|
| **Bridge/Dam Health** | Inspection crew checks harmless stain | Collapse/breach without warning | **Prevent Missed Dangers** (fail-safe) |
| **Power Grid Substation** | 10-min localized outage | Transformer explodes, district blackout for days | **Prevent Missed Dangers** |
| **Factory Quality Line** | Throwing away good cap (₹2) | Stopping line unnecessarily (₹50,000/min) | **Balance** (minimize financial cost) |
| **Email Spam Filter** | Legit job offer lands in Spam | One promo email in Inbox | **Prevent False Alarms** |

### Managing the Tradeoff in Practice (Human-in-the-Loop)

- **Tiered Alerts:** Low threshold → "Yellow Warnings" (routine review); High threshold → "Red Alarms" (emergency shutdown)
- **Multi-Sensor Cross-Checking:** Require two independent models/sensors (e.g., vibration + thermal) to agree before halting critical equipment

---

## 🔑 Quick Revision Keywords
`Labeled vs. Unlabeled` · `Classification (category) vs. Regression (number)` · `Clustering` · `Anomaly Detection` · `Root/Internal/Leaf Nodes` · `Random Forest` · `Overfitting vs. Underfitting vs. Generalization` · `Train/Test Split` · `Data Augmentation` · `False Positive vs. False Negative` · `Decision Threshold` · `Alarm Fatigue` · `Human-in-the-Loop` · `Tiered Alerts`

---

**Next topics to explore:** Neural Networks & Deep Learning (brain-inspired layers) · AI Bias & Ethics · Generative AI & LLMs (how ChatGPT works under the hood)