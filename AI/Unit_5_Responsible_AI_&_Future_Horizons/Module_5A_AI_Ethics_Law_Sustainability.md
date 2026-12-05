# 📘 AI Fundamentals — Study Notes (Part 5)

## Ethics, Bias, Privacy, Professional Conduct & Green AI

---

## 1. Algorithmic Bias

> **Definition:** AI produces **systematically unfair outcomes** for certain groups — not from prejudice, but because it learns patterns from **historical human data containing inequality, blind spots, or unequal representation.**
> ML models act like **mirrors of their datasets** → biased history = automated, scaled discrimination at software speed.

### Three Pathways Bias Enters (Even After Removing Sensitive Columns)

| Pathway | What Happens | Example |
|---|---|---|
| **Historical Bias** | Flawed past decisions get learned as "truth" | 15 yrs of mostly-male engineering hires → AI penalizes equally qualified women |
| **Representation Bias** | Missing voices in data | Urban-metro medical/voice data → fails rural accents, environments, health profiles |
| **Proxy Variables** | Neutral data points strongly correlated with protected identities | PIN codes/districts, school names, surname patterns, employment gaps (maternity breaks) |

### 🇮🇳 India-Specific Bias Challenges

- **Language & Dialect Exclusion** — Global models trained on English/urban Hindi fail Bhojpuri, Maithili, Magahi, Chhattisgarhi, Northeastern languages → citizens locked out of voice-based banking/grievance apps
- **Region & PIN Code Proxies in Credit** — Fintech using smartphone/transaction/PIN data may penalize rural Bihar/Odisha applicants or those without high-end phones → reinforces financial exclusion
- **Gender & Socio-Economic Proxies in Hiring** — Resume screeners downgrade Tier-2/3 colleges, career breaks, non-elite linguistic phrasing
- **Healthcare Dataset Skew** — Western or urban-private-hospital data → miscalculated risk for rural patients (different nutrition, genetics, environment)

### Designing Inclusive & Fair AI (Across the Lifecycle)

| Stage | Inclusive Practice |
|---|---|
| **1. Diverse Data Collection** | Balanced datasets across gender, region, rural/urban, dialects (e.g., AI4Bharat's IndicVoices, Project Vaani) |
| **2. Proxy Auditing** | Test whether neutral features (PIN codes, device models, college tiers) act as proxies |
| **3. Disaggregated Evaluation** | Never rely on one overall accuracy score — break down error rates by demographic |
| **4. Human-in-the-Loop Appeals** | High-stakes decisions (loans, welfare, jobs) need explanations + accessible human review |

---

## 2. Synthetic Media & Deepfake Safety

> AI-generated video deepfakes, cloned voices, fabricated images → scammers impersonate officials, relatives, public figures with alarming realism.

### Common Threats

| Threat | Description |
|---|---|
| **Video Deepfakes** | Face-swapping/lip-syncing → fake investment endorsements, fabricated political speeches, **"digital arrest" scams** (fraudsters posing as police/CBI) |
| **Voice Cloning (Audio)** | A few seconds of scraped audio → mimic family/boss in urgent "accident / transfer money now" scams |
| **Coordinated Disinformation** | Synthetic images/clips → panic, communal tension, market rumors during elections/disasters |

### ✅ 3-Step Verification Check

1. **Check Source & Lateral Reading** — Don't judge by headline/watermark; search the claim across credible outlets & **PIB Fact Check**. Real breaking news → established outlets report it.
2. **Inspect Provenance & AI Watermarks** — Look for **C2PA Content Credentials**, "AI-generated" labels; check uploader history (new accounts + sensational handles = red flag).
3. **Reverse Image Search** — Screenshot a frame → Google Images / TinEye / Yandex → find original source & whether recycled.

**Extra habits:**
- **Look/listen for glitches:** unnatural blinking, blurry jawline/spectacles edges, mismatched lips, robotic breathing, zero background noise
- **Family Safe Word:** For urgent money calls → hang up, call back on saved number, or ask a pre-agreed verification question AI can't answer from public social media

### 🇮🇳 Official Reporting Channels

| Channel | When & How |
|---|---|
| **Helpline 1930** | Call immediately on money lost to voice-cloning/deepfake/"digital arrest" scam — **Golden Hour (1–2 hrs)** lets cyber police freeze scammer accounts |
| **cybercrime.gov.in** | Formal complaints: financial fraud, deepfake impersonation, non-consensual synthetic imagery, identity theft (attach screenshots, URLs, transaction IDs) |
| **Chakshu (sancharsaathi.gov.in)** | Report suspected fraud calls/SMS/WhatsApp impersonation **proactively** (even before money lost) → telecom authorities block numbers |
| **PIB Fact Check (factcheck.pib.gov.in)** | Submit viral content claiming to represent Govt of India for official verification |

---

## 3. India's DPDP Act, 2023 & DPDP Rules, 2025

> **Foundation:** Supreme Court's 2017 recognition of **Privacy as a Fundamental Right (Article 21)** → operationalized into practical data rules.
> **For citizens:** control shifts back to the individual. **For engineers:** **Privacy-by-Design becomes mandatory.**

### Core Roles

| Role | Who | Key Points |
|---|---|---|
| **Data Principal** | You — the citizen (or parent/guardian for under-18s, persons with disabilities) | Own your data; rights to **access, correct, erase, nominate** |
| **Data Fiduciary** | Company/app/AI builder deciding why & how data is processed | Legal duty of trust; penalties **up to ₹250 crore** for security failures |
| **Consent Manager** | Registered interoperable platform (from Nov 2026) | Single dashboard to view/grant/revoke permissions across apps |

### Core Principles — **SARAL** (Simple, Accessible, Rational, Actionable)

| Principle | Rule | Engineer Takeaway |
|---|---|---|
| **Informed, Affirmative Consent** | No pre-ticked boxes or buried legalese; standalone plain-language notice (English or 22 scheduled languages); withdrawal as easy as giving | — |
| **Purpose Limitation** | Data for one purpose can't be secretly reused | KYC ID photo ≠ training data for facial-recognition AI without fresh consent |
| **Data Minimization & Storage Limitation** | Collect minimum needed; delete when purpose fulfilled (48-hr advance notice before erasure) | — |
| **Security & 72-Hour Breach Reporting** | Encryption, masking/tokenization, access controls, 1-year activity logs; notify citizens + **Data Protection Board of India** (detailed report within 72 hrs) | — |
| **Algorithmic Due Diligence** (Significant Data Fiduciaries) | Large platforms: annual **DPIAs** + verify AI algorithms don't risk Data Principals' rights | — |

### Phased Timeline (Notified Nov 13, 2025)

| Phase | Date | What Goes Live |
|---|---|---|
| **Phase 1** | Nov 13, 2025 (immediate) | **Data Protection Board of India (DPBI)** constituted + core definitions |
| **Phase 2** | Nov 13, 2026 (12 months) | Consent Manager registration & operational framework |
| **Phase 3** | May 13, 2027 (18 months) | **Full compliance** — notices, consent workflows, security safeguards, breach reporting, erasure rights |

### What This Means

- **As a Citizen:** Right to demand *"What data do you hold?"*, *"Delete my profile & chat history now,"* *"Stop using my data"* — backed by digital grievance + penalty mechanism
- **As an AI Engineer:** Strip **PII** before training; build automated **data-deletion pipelines**; treat user data as **borrowed property, not free fuel**

---

## 4. Professional AI Ethics

> **Foundational Rule:** Software cannot bear moral or legal responsibility — **humans remain strictly accountable** for every system they build, deploy, or rely on.

### 1. Human Oversight in Safety-Critical Systems

- **Human-in-the-Loop (HITL) Governance** — Qualified expert reviews/validates/approves high-stakes AI recommendations (AI flags crack/vibration → licensed engineer verifies & authorizes)
- **No "Automation Bias" Excuse** — Over-relying on AI without independent physical checks = breach of professional due diligence; can't blame the algorithm
- **Fail-Safe & Override Mechanisms** — Confidence thresholds (flag "uncertain" to humans) + instant manual overrides

### 2. Copyright & IP in AI-Generated Work

- **Training Data & Fair Use Debates** — Many models trained on copyrighted text/code/art without permission; check licenses (avoid copying **GPL** snippets into proprietary projects)
- **Ownership of AI Outputs** — Under **Copyright Act, 1957** (and most global frameworks), copyright requires **human authorship**; purely AI-generated work ≠ exclusive human copyright
- **Confidentiality & Trade Secret Leaks** — Pasting proprietary designs/research/blueprints/source code into public chatbots → violates **NDAs** and IP policies

### 3. Academic Integrity & Research Ethics (AICTE, UGC, IEEE)

| ✅ Permissible | ❌ Misconduct |
|---|---|
| Brainstorming outlines, grammar checks, translating concepts, debugging syntax, practice questions — **if you understand & verify every detail** | Submitting AI essays/lab reports/CAD/code as original; fabricating citations or datasets; hiding required AI disclosure |

- **Mandatory Transparency:** Disclose which AI tools & for what purpose (e.g., *"Used LLM X for language editing and code refactoring; all data and analysis verified by authors"*)
- **AI can never be a co-author** — cannot take legal/ethical responsibility

### 4. Engineering Codes of Conduct (IEI, IEEE)

| Principle | What It Demands |
|---|---|
| **1. Public Safety & Welfare Above All** | Never deploy unverified/overfitted models into infrastructure, healthcare, grids to meet deadlines |
| **2. Honesty & Competence** | Communicate limitations, error rates, uncertainty; don't oversell probabilistic tools as infallible |
| **3. Fairness & Non-Discrimination** | Audit datasets/algorithms for exclusion by language, dialect, gender, region, socio-economic background |
| **4. Privacy & Data Stewardship** | Respect consent & data minimization (aligned with DPDP Act) |

---

## 5. Green AI

> **Definition:** Designing, training, and deploying AI to minimize **electricity, water, and e-waste** — from *"maximum accuracy at any environmental cost"* → to **high efficiency per unit of energy.**

### The Three Physical Footprints

**⚡ Energy & Carbon (Training + Inference)**
- **Two-phase:** Training = thousands of GPUs for weeks (gigawatt-hours). **Inference = majority of lifetime energy** — a generative AI query uses **5–10× more electricity** than a keyword web search
- **Grid strain:** AI hubs (Mumbai, Chennai, Hyderabad, Noida) → heavy localized demand; carbon rises unless paired with solar/wind/nuclear

**💧 Water Consumption (Cooling)**
- Evaporative cooling towers → millions of liters of freshwater daily — competes with agriculture/municipal supply in water-stressed regions
- **Indirect water use:** generating thermal electricity also consumes water at power plants

**🗑️ E-waste & Embodied Carbon (Hardware)**
- Chip generations every **12–24 months** → frequent replacement of functional GPUs
- Mining rare earths (cobalt, lithium, silicon, gold) = heavy **embodied carbon**; rapid turnover → toxic e-waste without refurbish/repurpose/recycle

### Qualitative Footprint Estimation (4 Dimensions)

| Dimension | 🟢 Low | 🟡 Medium | 🔴 High |
|---|---|---|---|
| **1. Model Size & Type** | Traditional ML / SLMs on laptop/phone | Fine-tuned 7B–30B models, domain tasks | Trillion-parameter multimodal for simple queries |
| **2. Output Modality** | Short text classification, numbers, brief summaries | Long code generation, multi-turn analysis, audio transcription | High-res AI video, 3D rendering, batch image generation |
| **3. Lifecycle Frequency** | Pre-trained API use or LoRA fine-tuning | Periodic nightly retraining | Training foundation model from scratch over weeks |
| **4. Infrastructure & Cooling** | Renewable-powered, closed-loop/air cooling | Standard grid-powered regional DCs | Old inefficient server rooms, coal-heavy grid, evaporative freshwater cooling |

### The Push for Net-Zero & Sustainable Computing

| Shift | What It Means |
|---|---|
| **"Right-Sizing" Models** | SLMs + **Quantization** (compress model math) → 90%+ accuracy at fraction of power |
| **Next-Gen Cooling** | **Direct-to-Chip Liquid Cooling** & **Immersion Cooling** (servers in non-conductive dielectric fluid) → near-zero water evaporation + waste-heat recapture |
| **Carbon-Aware Scheduling & Renewable PPAs** | 24/7 renewable **Power Purchase Agreements** (solar + battery); schedule non-urgent training during sunny midday peaks |
| **Circular Hardware Lifecycles** | Extend server life 3 → 5–6 years; cascade older chips to lighter inference; certified e-waste recycling for precious metals |

---

## 🔑 Quick Revision Keywords
`Historical / Representation / Proxy Bias` · `PIN code proxies` · `Disaggregated evaluation` · `Digital arrest scams` · `C2PA Content Credentials` · `Golden Hour (1930)` · `Chakshu` · `PIB Fact Check` · `DPDP Act 2023 / Rules 2025` · `Data Principal vs. Data Fiduciary` · `Consent Manager (2026)` · `SARAL` · `Purpose Limitation` · `72-hr breach reporting` · `DPIA / Significant Data Fiduciary` · `Phases: Nov 2025 / Nov 2026 / May 2027` · `HITL · Automation Bias` · `Human authorship (Copyright Act 1957)` · `GPL contamination` · `IEI / IEEE codes` · `Green AI` · `Inference = majority energy` · `Quantization / SLMs` · `Immersion cooling` · `Carbon-aware scheduling` · `Circular hardware`

---

## 📋 COMPLETE SERIES RECAP

| Part | Topics Covered |
|---|---|
| **1** | What is AI · History · Misconceptions · ANI vs. AGI · Traditional vs. ML paradigm · AI Triad · Data encoding (pixels/audio/tokens) · AI Lifecycle |
| **2** | 3 Learning paradigms · Classification vs. Regression · Clustering · Decision Trees · Overfitting · False Alarms vs. Missed Dangers |
| **3** | Predictive vs. Generative AI · Foundation Models · How LLMs work · Context Windows · Hallucinations · RTCCF Prompt Engineering · Shot prompting · Ethical AI use |
| **4** | India's National AI Strategy (#AIForAll → IndiaAI Mission) · AIKosh & BHASHINI · AI4Bharat · AI on UPI/AgriStack/ABDM · 5-Part Case Template · Cross-domain case studies |
| **5** | Algorithmic Bias · India-specific bias · Fair AI design · Deepfake safety & reporting · DPDP Act 2023 / Rules 2025 · Professional ethics · Copyright/IP · Academic integrity · Engineering codes · Green AI |

---

✅ **The full curriculum arc is complete** — AI Fundamentals → ML & Prompt Craft → India's National Strategy & DPI → Industrial Case Studies → Bias, Synthetic Media Safety, Privacy (DPDP), Professional Ethics & Green AI.

Want a **one-page master cheat sheet** condensing all 5 parts, or a **scenario-based capstone quiz** to test your readiness?