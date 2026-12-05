# 📘 AI Fundamentals — Study Notes

---

## 1. What is AI?

**Artificial Intelligence (AI)** = development of computer systems that perform tasks typically requiring human intelligence (speech recognition, decision-making, translation).

> Key distinction: Today's **specialized AI** ≠ hypothetical **human-level AI** of the future.

---

## 2. Brief History of AI

| Era | Key Events |
|---|---|
| **1950s – Birth** | Turing proposes the **Turing Test** (1950); John McCarthy coins "Artificial Intelligence" at **Dartmouth Conference (1956)** |
| **1970s–80s – AI Winters** | Hardware/data limits → funding cuts, slowed progress |
| **1990s–2000s – ML Rise** | Learning from data replaces rigid rules; **IBM Deep Blue beats Kasparov (1997)** |
| **2010s–Present – Deep Learning & GenAI** | Big data + GPUs → neural networks; breakthroughs in vision, voice, generative AI (text, code, images) |

---

## 3. Common Misconceptions ❌

- **"AI thinks like humans"** → No consciousness or comprehension; it's math + probability + pattern matching.
- **"AI is always objective"** → Learns from human data → inherits & amplifies human biases.
- **"AI = automation"** → Automation = fixed pre-programmed rules; AI = adapts & improves with new data.
- **"AI is fully autonomous"** → Still needs humans for data cleaning, training, verification, ethical guardrails.

---

## 4. ANI vs. AGI

| Feature | **ANI** (Narrow) | **AGI** (General) |
|---|---|---|
| Status | Exists today (all current AI) | Theoretical only |
| Capability | One specific task | Any intellectual task a human can do |
| Adaptability | Can't leave its domain without retraining | Transfers knowledge across domains |
| Examples | Google Maps, spam filters, Netflix, ChatGPT, UPI fraud detection | JARVIS (Iron Man), Data (Star Trek) |

---

## 5. Core Paradigm Shift

> **From:** writing explicit instructions → **To:** feeding examples so the machine figures out the rules itself.

### Traditional Programming
- **Formula:** `Data + Rules = Output`
- Human writes rules (if-then-else)
- **Deterministic** — same input → same output
- Fails on unexpected scenarios
- *Example:* Tax/electricity bill calculation

### Machine Learning (Data-Driven)
- **Formula:** `Data + Output = Rules`
- Algorithm finds statistical patterns → builds a **model**
- **Probabilistic** — predicts most likely outcome
- Generalizes to unseen cases
- *Example:* Spam filtering, UPI fraud detection

### Side-by-Side

| Dimension | Traditional | ML |
|---|---|---|
| Human's role | Writes logic | Curates data + picks algorithm |
| Logic nature | Deterministic, rigid | Probabilistic, pattern-based |
| Edge cases | Breaks | Adapts/generalizes |
| Best for | Payroll, calculators, rule-based games | Vision, translation, medical diagnosis, forecasting |

---

## 6. The AI Triad — 3 Pillars of the AI Boom

| Pillar | Analogy | Function | Without It |
|---|---|---|---|
| **Massive Datasets** | Fuel | Examples to learn patterns | Overfitting / failure on new inputs |
| **Hardware (GPUs)** | Engine | Parallel math at scale | Training would take decades |
| **Modern Algorithms** | Blueprint | Define how data is processed | Can't capture context or scale |

**Details:**
- **Data:** Enabled by internet, smartphones, IoT, digital payments (UPI). *"Garbage in, garbage out."*
- **Hardware:** CPUs = few powerful cores (sequential); **GPUs** = thousands of small cores (parallel matrix math). Also TPUs, NPUs.
- **Algorithms:** Deep Neural Networks (hierarchical features: edges → shapes → faces); **CNNs** (vision); **Transformers (2017)** → enabled LLMs.

---

## 7. How Computers Perceive the World (Everything → Numbers)

### 🖼️ Images = Pixels
- Grayscale: 0 (black) – 255 (white); 100×100 image = 10,000 numbers
- Color (RGB): 3 numbers per pixel (e.g., `[255,0,0]` = red)
- AI looks for: **edges → shapes → objects**

### 🔊 Audio = Waveform Samples
- **Sampling:** 44,100 snapshots/sec (44.1 kHz)
- 1 second of audio = 44,100 numbers
- **Spectrograms** turn sound into visuals → AI "sees" speech patterns

### 📝 Text = Tokens
- **Tokenization:** words / word-parts / punctuation
- **Token IDs:** e.g., "hello" = 15496
- **Embeddings:** coordinates placing similar meanings close together ("king" ≈ "queen"; Delhi & Mumbai = cities)
- AI looks for: word order, grammar, context, relationships

### Summary Table

| Data | Building Block | Becomes Numbers Via | AI Looks For |
|---|---|---|---|
| Images | Pixels | Brightness + RGB (0–255) | Edges, textures, shapes |
| Audio | Samples | Wave amplitude thousands/sec | Pitch, rhythm, pauses, tone |
| Text | Tokens | Vocabulary IDs + embeddings | Order, grammar, context |

---

## 8. The AI Lifecycle (4 Stages)

### ① Problem Formulation
- Define a **specific, measurable** task (not "improve farming" → "detect crop disease from leaf photos")
- Check feasibility (is AI even needed?)
- Set success metrics (e.g., "flag fraud in <100 ms with ≥95% accuracy")

### ② Data Collection & Preparation *(70–80% of project time)*
- Gather → Clean (fix duplicates/missing) → **Label** (annotate correct answers) → **Split**
- **Training Set** (teach) + **Testing Set** (unseen final exam)

### ③ Model Training & Evaluation
- Select algorithm → train (minimize errors)
- Evaluate on test set → check **generalization vs. overfitting**
- Iterate & tune until metrics met

### ④ Deployment & Monitoring
- Deploy to cloud / app / edge device
- Watch for **Data Drift** (real-world changes degrade accuracy)
- Retrain with fresh data → cycle restarts

### At a Glance

| Stage | Question | Output |
|---|---|---|
| 1. Formulation | What problem & how measured? | Blueprint + metrics |
| 2. Data Prep | Enough clean, unbiased examples? | Labeled train/test datasets |
| 3. Training & Eval | Reliable on unseen data? | Validated model |
| 4. Deployment | Stays accurate over time? | Live system + feedback loop |

---

## 🔑 Quick Revision Keywords
`Turing Test` · `Dartmouth 1956` · `AI Winters` · `ANI vs AGI` · `Data + Rules = Output` vs `Data + Output = Rules` · `AI Triad` · `GPU parallel processing` · `Transformers (2017)` · `Pixels / Samples / Tokens` · `Embeddings` · `Overfitting` · `Data Drift` · `Garbage in, garbage out`

---

**Next topics to explore:** Supervised / Unsupervised / Reinforcement Learning · Neural Network internals · Data labeling & bias · Real-world applications & AI ethics