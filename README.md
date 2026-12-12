# EcoScan USC: AI-Powered Campus Waste & Single-Use Plastic Auditor

An AI-powered multimodal sustainability web application designed for students, canteen vendors, and student organization officers at the **University of San Carlos (USC)** in Cebu, Philippines. Powered by **Google AI Studio** and the **Gemini API (`gemini-3-flash-preview`)**, EcoScan USC classifies campus packaging waste, audits event procurement lists against single-use plastic rules, estimates lifecycle carbon footprints (`kg CO2e`), and recommends locally accessible Cebuano alternatives.

* **Live Web App:** [https://emiltonbontia.github.io/ecoscan-usc-sdg12/](https://emiltonbontia.github.io/ecoscan-usc-sdg12/)
* **Primary SDG Alignment:** **SDG 18** — *Campus Waste Reduction & Single-Use Plastic Elimination* (USC Laudato Si' Institutional Priority Action Goal)
* **Co-Aligned UN Goal:** **UN SDG 12** — *Responsible Consumption & Production* (Target 12.5)

---

## Problem & Campus Context

Across the USC Talamban Campus (TC) and Downtown Campus (DC), daily canteen dining, iced beverage takeaways, and student organization assemblies generate significant single-use plastic and composite packaging waste. Even with color-coded campus segregation bins, students and event organizers frequently misclassify composite items (such as polyethylene-lined cups or food-soiled containers) or unintentionally procure disposable plastics during event planning.

**EcoScan USC** bridges this gap at the point of disposal and procurement by providing instant, campus-calibrated AI audits with strict structured JSON outputs.

---

## Key Features

1. **Visual Waste & Packaging Scanner (Multimodal Vision):**
   * Drag-and-drop or upload photos (`JPG`, `PNG`, `WEBP` up to `5 MB`) of food containers, beverage cups, or wrappers alongside optional context notes.
   * Encodes images to Base64 and analyzes material composition via `gemini-3-flash-preview`.
2. **Event & Supply Zero-Plastic Auditor:**
   * Audits proposed student organization supply lists and canteen vendor inventories before purchasing.
   * Includes **4 one-click Quick-Test Campus Scenarios** (Iced Milk Tea PET Cup, Styrofoam Meal Box, Banana Leaf & Kraft Paper Wrapper, and a 100-Pax Student Org Assembly Supply List).
3. **Structured AI Audit Result Card:**
   * Enforces an OpenAPI `responseSchema` to display Material Category, exact **USC Campus Segregation Stream** (`Recyclable`, `Compostable`, `Residual / Non-Recyclable`, or `Hazardous / E-Waste`), a **Single-Use Plastic Detected** warning pill, estimated **`kg CO2e`**, step-by-step disposal instructions, locally available **Cebu sustainable alternatives**, and an encouraging **Cebuano (Bisaya) Eco-Tip**.
4. **Persistent Campus Audit History Ledger & Export:**
   * Stores audit records locally in browser `localStorage` and updates live Hero KPI counters (**Total Audits**, **Plastics Flagged**, and **Cumulative `kg CO2e`**).
   * Supports clicking any historical row to reload its full Result Card, copying formatted summaries to the clipboard, and exporting `.csv` audit logs.
5. **Built-In Guardrails & AI Studio Inspector:**
   * Includes an **AI Studio Config** modal displaying active model parameters, safety settings, and JSON schema, plus a session-scoped **API Key** modal with zero hardcoded secrets.

---

## Tech Stack & Gemini API Configuration

* **Frontend:** HTML5, Tailwind CSS (v3 CDN), Vanilla JavaScript (ES6+), Google Fonts (`Plus Jakarta Sans` & `JetBrains Mono`)
* **AI Engine:** Google Gemini REST API (`v1beta/models/gemini-3-flash-preview:generateContent`)
* **Model Parameters:** `Temperature: 0.2` | `Top-P: 0.95` | `Top-K: 40` | `responseMimeType: "application/json"`
* **Safety & Reliability:** `BLOCK_MEDIUM_AND_ABOVE` across all four harm categories, untrusted-data prompt delimiters, pre-flight file/text validation guards, and exponential backoff retries (`1s -> 2s -> 4s`).

---

## Repository Structure

```text
ecoscan-usc-sdg12/
├── index.html      # Complete single-page application (UI, Gemini API client, JSON schema & CSV ledger)
├── README.md       # Project documentation, SDG alignment, and setup instructions
├── .gitignore      # Excludes local environment secrets, OS files, and editor directories
└── LICENSE         # MIT License
```

---

## How to Run & Use

### Option 1: Use the Live Hosted App
1. Open [https://emiltonbontia.github.io/ecoscan-usc-sdg12/](https://emiltonbontia.github.io/ecoscan-usc-sdg12/).
2. Click **API Key** in the top-right navigation bar and enter your [Google AI Studio](https://aistudio.google.com/) Gemini API key (stored only in your browser session).
3. Choose **Visual Waste Scanner** to upload a waste/packaging photo, or switch to **Event & Supply Audit** and select a Quick-Test Campus Scenario.
4. Click **Run EcoScan Audit** to inspect the structured result and export your `.csv` ledger.

### Option 2: Run Locally
```bash
git clone [https://github.com/emiltonbontia/ecoscan-usc-sdg12.git](https://github.com/emiltonbontia/ecoscan-usc-sdg12.git)
cd ecoscan-usc-sdg12
```
Open `index.html` directly in any modern browser (Chrome, Edge, Firefox, or Safari) or serve it with any static server (`npx serve .` or VS Code Live Server).

---

## Author

* **Emilton Longakit Bontia** — 2nd-Year BS Computer Science Student, University of San Carlos (Cebu, Philippines)
* **Course:** GE-FEL-AIS (AI Solutions & SDLC Framework)
