# VayuGrid (वायुग्रिड) — Complete Project, Competition & Engineering Context

> **Purpose of this document:** A comprehensive, self-contained knowledge base covering everything about **VayuGrid**—the competition journey, problem statement, system architecture, atmospheric physics mathematics, AI forensics, dual-mode cloud engineering, bugs/challenges solved, verified test results, and LinkedIn storytelling angles. Designed to be pasted or uploaded directly into any chat for writing LinkedIn posts, case studies, portfolio writeups, or technical interviews.

---

## 1. Competition & Journey Context

* **Project Name:** **VayuGrid (वायुग्रिड)** — *Verifiable Air-Quality Yield & Unified Spatio-Temporal Resilience Architecture* (also subtitled *Planetary-to-Pavement Digital Public Good for Pan-India Air Pollution Governance*).
* **Competition:** **Build with AI: Code for Communities (Second Edition)** (Hack2skill / Google for Developers).
* **Track:** **Track 2 — Clean Air & Climate Resilience**.
* **Outcome:** **Reached the National Grand Finale** (did not win the final prize, finished as a **National Finalist**).
* **Submission / Finale Date:** October 27, 2026 (development sprint & integration across September–October 2026).
* **Team Structure:** **Team VayuGrid** — 4 engineers with equal ownership and clear domain boundaries (Git contributors: `Lochan B` / `Lochan-B-07`, `seeramsujay`, `AdityaTummuri`, `krishna15-25`):
  1. **Member 1 — Frontend & UX Lead:** ULB Command Desk (`/admin`), Citizen Forensic Ingest (`/report`), Public Air Guard (`/citizen`), Landing Hub (`/`), Interactive Pitch Deck (`/pitch`), Leaflet GIS map, charts, and 6-language audio UI.
  2. **Member 2 — Backend & Systems Lead:** FastAPI core, middleware (`X-Request-ID`, `X-Process-Time`, CORS), Pydantic v2 models, SQLite/in-memory ticket lifecycle state machine (`PENDING_AUDIT` → `VERIFIED_HAZARD` → `DISPATCHED` → `RESOLVED`), and REST routing.
  3. **Member 3 — AI/ML & Vernacular Lead:** Google Gemini multimodal forensic pipeline (`temperature=0.0`), anti-spoofing system prompt, 6-class taxonomy, synthetic/real visual evaluation suite, and 6-language vernacular advisory translation + Web Speech synthesis.
  4. **Member 4 — Geospatial, Physics & Cloud Lead:** Vectorized Gaussian plume & transient Lagrangian puff dispersion engine, Briggs plume rise, Irwin wind shear, PBL inversion trapping, Open-Meteo telemetry, sensitive infrastructure catalog, weak-PC benchmarks, Docker, Google Cloud Run, and zero-cost Vercel Serverless parity engine.
* **Key Links:**
  * **GitHub Repository:** `https://github.com/Lochan-B-07/VayuGrid`
  * **Live Production Demo (Vercel Serverless Mode):** `https://vayu-grid.vercel.app` (also referenced as `https://vayugrid.vercel.app` in finale dossier)
  * **Interactive Pitch Deck Route:** `/pitch` (12 built-in interactive slides with speaker scripts)

---

## 2. The Problem We Tackled: India's Triple Air-Monitoring Blind Spot

Under India's **National Clean Air Programme (NCAP)**, air quality is monitored via **Continuous Ambient Air Quality Monitoring Stations (CAAQMS)**. While useful for macro trends, the existing system suffers from three structural failures:

1. **The Capex & Spatial Blind Spot:**
   * A single CAAQMS station costs **₹1.0–1.5 Crore** to procure and maintain.
   * Tier-2/3 cities and industrial corridors often have 0 to 3 stations for millions of residents, leaving most municipal wards in data darkness.
2. **The Elevation Mismatch (15m Rooftop vs. 0–2m Breathing Zone):**
   * Official CAAQMS units are mounted **10–15 meters high** on government rooftops, measuring diluted ambient background air.
   * They miss localized, acute toxic plumes at the **0–2m human breathing zone**—where street vendors, commuters, and schoolchildren inhale open plastic burning, construction dust, and road silt.
3. **Passive Metric Display vs. Action Paralysis (48-Hour Lag):**
   * Existing portals report passive numbers (*"AQI is 342 — Very Poor"*) without identifying the emission source, predicting where the smoke is drifting, or mobilizing municipal teams.
   * By the time manual inspections happen (24–48 hours later), the garbage fire has smoldered out and toxic smoke has already inundated nearby neighborhoods.

**Our Core Thesis:**
> *Current air quality apps act like a thermometer—they tell you the patient has a fever (AQI 385), but don't tell you the infection source, where it's spreading, or administer treatment. VayuGrid closes the loop from **planetary satellites to pavement-level municipal dispatch** in under 3 minutes.*

---

## 3. The Solution: VayuGrid's 3-Tier Federated Digital Public Good

### High-Level Pipeline
1. **Tier A — Macro Planetary Layer:** Satellite observations (Sentinel-5P tropospheric $NO_2$, $SO_2$, $CO$, AOD, plus VIIRS/MODIS thermal hotspots via Google Earth Engine).
2. **Tier B — Meso Terrestrial Calibration:** Official CPCB / OpenAQ baseline stations combined with live micrometeorological vectors from **Open-Meteo** (and OpenWeatherMap support): 10m wind speed, wind bearing, ambient temperature, relative humidity, solar radiation, and Planetary Boundary Layer (PBL) height.
3. **Tier C — Micro Edge Layer:** Crowdsourced smartphone photos + hardware GPS coordinates uploaded via the **Citizen Forensic Ingest (`/report`)** PWA by citizens or municipal sanitation wardens.
4. **Reasoning & Physics Core:**
   * **Google Gemini Multimodal Forensics** verifies authenticity (anti-spoofing), classifies the pollution source into 6 statutory categories, estimates optical smoke opacity (0.0–1.0) and plume radius, and generates municipal action orders in strict JSON.
   * **Vectorized Atmospheric Dispersion Engine** projects downwind concentration contours (`isopleth_contours`), transient puff milestones (`5, 15, 30, 60 min`), and calculates exact **arrival countdowns** for downwind schools, hospitals, and residential wards.
5. **Dual Civic Dispatch Gates:**
   * **Gate 1 — ULB Executive Command Desk (`/admin`):** 3-column tactical portal where authenticated municipal officers (e.g., *Sh. Rajesh Kumar, Exec. Engineer, MCD Delhi via Parichay SSO*) review pre-audited incidents on a live Leaflet GIS map, dispatch anti-smog water cannons / mechanized sweepers, issue **Section 133 CrPC / Air Act 1981 / CAQM GRAP IV** notices, or dismiss false positives under Rule 14.
   * **Gate 2 — Public Air Guard (`/citizen`):** Neighborhood resilience radar with an animated `AqiDonutGauge`, 24-hour diurnal sparkline, live plume map, and **6-language vernacular audio warnings** (`English`, `Hindi`, `Telugu`, `Kannada`, `Tamil`, `Malayalam`) so non-literate citizens, street vendors, and frontline workers can seal windows and protect themselves before the smoke arrives.

---

## 4. Deep Technical & Mathematical Details

### A. Multimodal AI Forensic Pipeline (`backend/app/services/gemini_forensic.py` & `prompts.py`)
* **Model & Determinism:** Uses **Google Gemini (`gemini-1.5-flash` configured as finale standard in `config.py`, with automatic multi-model cascade failover across `gemini-1.5-flash`, `gemini-2.0-flash`, `gemini-1.5-pro`, `gemini-2.0-flash-exp`)** at **`temperature = 0.0`** with `response_mime_type: "application/json"` and strict **Pydantic v2** validation (`ForensicAuditResult`).
* **5-Rule Anti-Spoofing & Outdoor Validity Filter:**
  1. Rejects **indoor scenes** (bedrooms, kitchens, offices, warehouses).
  2. Rejects **selfies / portraits** without environmental hazards.
  3. Rejects **photos of screens** (laptops, monitors, smartphones, printed documents).
  4. Rejects **clean air / no hazard** (clear blue skies, clean highways, normal clouds).
  5. Rejects **memes, artwork, cartoons, or synthetic renders**.
* **6-Class Statutory Indian Pollution Taxonomy:**
  1. `OPEN_MUNICIPAL_WASTE_BURNING` (mixed garbage, plastic, rubber, leaves)
  2. `CONSTRUCTION_DEMOLITION_DUST` (uncovered earthworks, JCBs without misting, dry cement/sand)
  3. `INDUSTRIAL_STACK_EMISSION` (chimneys, boilers, tannery/chemical stacks)
  4. `BIOMASS_STUBBLE_BURNING` (paddy/wheat *parali* field fires)
  5. `HIGH_DENSITY_VEHICULAR_IDLING` (diesel truck/bus traffic canyon haze)
  6. `UNPAVED_ROAD_SUSPENSION` (unpaved dirt shoulders, vehicle tire dust)
* **Extracted Telemetry:** `severity_score` (0–1), `confidence_score` (0–1), `optical_smoke_opacity` (0–1, Ringelmann equivalent), `estimated_plume_spread_radius_meters` (clamped safely to `[5.0, 2000.0]m`), `detected_visual_markers`, and statutory `recommended_ulb_action` (`intervention_type`, `target_department`, `priority_level`).

### B. Vectorized Atmospheric Physics Engine (`backend/app/services/dispersion_engine.py`)
We deliberately chose **analytical atmospheric fluid physics** over black-box neural networks (which hallucinate trajectories and fail legal scrutiny in environmental courts) and over 3D Navier-Stokes CFD (which takes 4–12 hours on GPUs).

1. **Irwin Vertical Wind Shear Power Law:**
   $$u(z) = u_{10} \left(\frac{z}{10}\right)^p$$
   Scales 10m surface wind speed to effective plume/stack height across **12 stability regimes** (Pasquill-Gifford classes A–F × `URBAN` vs. `RURAL_OPEN` terrain roughness).
2. **Briggs Thermal & Momentum Plume Rise ($\Delta H$):**
   Computes buoyancy flux $F_b$ from thermal convective heat release (for open fires) or stack exit velocity/temperature differential (for industrial chimneys), evaluating unstable/neutral and stable nocturnal inversion formulas to get $H_{eff} = H_{stack} + \Delta H$.
3. **Briggs Continuous Rational Dispersion Coefficients ($\sigma_y(x), \sigma_z(x)$):**
   Vectorized 1D NumPy evaluation across $10\text{ m} \le x \le 50\text{ km}$ for both urban canyon turbulence and rural open plains.
4. **5-Term Method of Images Planetary Boundary Layer (PBL) Inversion Trapping:**
   Models winter temperature inversion lids ($z_i \approx 300\text{--}500\text{ m}$ in North India) trapping smoke between the ground ($z=0$) and the inversion ceiling ($z=z_i$) using reflection orders $n \in [-2, +2]$, transitioning smoothly to uniform vertical entrapment ($\frac{\sqrt{2\pi}\sigma_z}{z_i}$) once $\sigma_z \ge 1.6 z_i$. Receptor concentration is evaluated at human breathing height **$z = 1.5\text{ m}$**.
5. **Closed-Form Analytical Statutory Isopleths:**
   Instead of expensive 2D raster grids or marching squares, we invert the Gaussian equation analytically to compute lateral half-width $y_{half}(x)$ for 4 CPCB-aligned regulatory tiers in **< 1 ms**:
   * **HAZARDOUS** ($250\,\mu\text{g/m}^3$, Red `#DC2626`)
   * **SEVERE** ($120\,\mu\text{g/m}^3$, Orange `#EA580C`)
   * **MODERATE** ($60\,\mu\text{g/m}^3$, Amber `#D97706`)
   * **ADVISORY** ($25\,\mu\text{g/m}^3$, Yellow `#CA8A04`)
6. **Dead-Calm Isotropic Puff Fallback ($u < 0.5\text{ m/s}$):**
   When wind drops to dead calm, steady-state cone math breaks down—so the engine automatically switches to an **isotropic radial puff model** instead of dividing by near-zero wind speed.
7. **Transient Lagrangian Gaussian Puff Kinematics & Arrival Countdowns:**
   Generates advancing smoke front snapshots at **5, 15, 30, and 60 minutes** and computes arrival ETAs ($t = d / u_{eff}$) for downwind infrastructure.

### C. Geo-Indexed Sensitive Infrastructure & Multi-City Archetypes
* **18 Pre-Mapped Real-World Sensitive Receptors** (`backend/app/data/sensitive_infrastructure.py`) including government schools, maternity/primary healthcare centers, high-density residential colonies, and informal settlements across **5 flagship regional archetypes**:
  1. **Delhi-NCR (`delhi_ncr` / `delhi`):** Municipal solid waste burning & winter thermal inversion lids.
  2. **Bengaluru (`bengaluru`):** BBMP tech corridor construction dust & road silt resuspension.
  3. **Kanpur (`kanpur`):** KMC tannery clusters & industrial stack emissions.
  4. **Mumbai (`mumbai`):** BMC coastal marine boundary trapping & demolition dust.
  5. **Punjab Agrarian Belt (`punjab`):** Ludhiana–Sangrur post-harvest *parali* stubble burning.
  *(Frontend `cities.js` also includes **Ahmedabad** as an additional selectable regional corridor—Textiles & Petrochemical—with CPCB station metadata.)*

### D. Vernacular Audio Resilience (6 Indian Languages)
* Supports **English (`en-IN`), Hindi (`hi-IN`), Telugu (`te-IN`), Kannada (`kn-IN`), Tamil (`ta-IN`), and Malayalam (`ml-IN`)**.
* **Zero-Credential Client Audio (`frontend/src/hooks/useAudioPlayer.js`):**
  * Synthesizes a dual-tone statutory emergency broadcast chime (**523.25 Hz & 783.99 Hz**) via the **Web Audio API** oscillator before every alert.
  * Speaks localized plain-language safety advisories via Browser **Web Speech API (`window.speechSynthesis`)**, mapped to BCP-47 Indian locales with automatic fallback to `en-IN` if a regional OS voice pack isn't installed (plus optional Google Cloud Translation & Cloud TTS support on the backend).

---

## 5. Key Engineering Challenges & Problems We Solved

This is where the real engineering grit happened during the build and finale prep:

1. **The "Zero-GCP-Credits" Evaluation Dilemma → Dual-Mode Parity Architecture:**
   * *Problem:* Hackathon judges and external reviewers don't have paid GCP billing accounts, and cloud cold starts or expired credits break live demos.
   * *Solution:* Built a **Dual-Mode Architecture** (`docs/DUAL_MODE_DEPLOYMENT.md`):
     * **Mode 1:** Full Python 3.12 / FastAPI + NumPy + Shapely + Gemini Vision + SQLite/PostGIS (ready for Google Cloud Run `asia-south1`).
     * **Mode 2:** Zero-cost (`$0.00/mo`) **Vercel Serverless Node.js API** (`api/_lib/dispersionEngine.js`, `api/v1/...`) featuring a **line-by-line JavaScript port** of the exact same atmospheric physics engine (Irwin shear, Briggs plume rise, 12 stability regimes, 5-term PBL reflection, analytical isopleths) + live Open-Meteo telemetry.
     * Added **intelligent host auto-resolution** in `vayugridApi.js` and `services/api.js` so production (`vayu-grid.vercel.app`) uses same-origin `/api/v1` (eliminating CORS preflights and HTTPS mixed-content blocks) while local dev connects seamlessly to `localhost:8000`.
2. **Gemini API Free-Tier Quotas & Downtime → Cascading Model Failover + PIL Optical Fallback:**
   * *Problem:* Free-tier Gemini API keys hit daily request limits (20 req/day on preview models) or fail under bad venue Wi-Fi.
   * *Solution:* Engineered multi-model cascading in `GeminiForensicService` plus `_fallback_heuristic_audit` using Pillow RGB/brightness pixel heuristics so forensic auditing degrades gracefully instead of crashing during live judging.
3. **False Positives on Clean Air & Spoof Attempts → Explicit Clean-Air & Anti-Spoof States:**
   * *Problem:* Early fallback paths risked classifying non-hazardous photos as waste burning, and spoofed screen/indoor uploads needed clear rejection UX.
   * *Solution:* Added dedicated `NO_HAZARD_DETECTED` (green confirmation banner) and `ANTI_SPOOF_REJECTED` (amber rejection banner) across both backend and `AuditResultCard.jsx`, plus a **Rule 14 "Flag as False Positive / Dismiss Ticket"** workflow (`REJECTED_FALSE_POSITIVE`) for human-in-the-loop municipal oversight on `/admin`.
4. **Upgrading Naive Static Cones Without Breaking the Frontend Map:**
   * *Problem:* The initial prototype drew a naive $\pm 22.5^\circ$ geometric triangle. Upgrading to multi-tier Gaussian isopleths risked breaking teammate frontend code.
   * *Solution:* Maintained full backwards compatibility by wrapping the outermost physical isopleth envelope into the existing `downwind_exposure_cone` field while simultaneously emitting `isopleth_contours` and `time_series_snapshots` (`5, 15, 30, 60 min` puff milestones).
5. **Running Atmospheric Physics on Weak Municipal Laptops (No GPU / No CFD):**
   * *Problem:* Municipal control rooms use budget laptops; 3D CFD takes hours on GPUs.
   * *Solution:* Vectorized 1D analytical math in NumPy/Shapely—achieving **2.46 ms median / 4.93 ms P95** in live verification on the dev machine (and **11.68 ms median / 19.45 ms P95** benchmarked on weak PC hardware, `< 12 MB` RAM, 100% single-core CPU).
6. **Last-Mile Finale Integration, UI Overflow & Runtime Crash Fixes:**
   * Resolved Pydantic v2 deprecation warnings and a Pillow `small.getdata()` bug (`b5e8814` & `9499061`).
   * Clamped `origin_radius_meters` (`[5.0, 2000.0]m`) and widened `SimulationParameters` bounds so large-scale fire inputs never tripped validation errors.
   * Eliminated pixel overflow/text truncation in `AuditResultCard.jsx` and `VernacularAudioPlayer.jsx`, cleaned up merge conflict markers (`1d59a95`), fixed `CitySelector` `z-index` layering over Leaflet maps (`z-50`), bundled 6 real sample test photographs in `frontend/public/samples/` for 1-click judge testing, and built an interactive 12-slide `/pitch` deck directly into the app.

---

## 6. Verified Tech Stack, Endpoints & Test Results

### Tech Stack
* **Frontend:** React 18, Vite 5, Tailwind CSS 3, React Router v6, Leaflet (`leaflet` + `react-leaflet`) & `@vis.gl/react-google-maps`, Lucide React, Browser Web Speech & Web Audio APIs.
* **Backend (Enterprise Mode):** Python 3.12 (`uv`), FastAPI, Uvicorn, Pydantic v2, NumPy, SciPy, Shapely, PyProj, Pillow, `google-generativeai`, `httpx`, SQLite (with PostGIS/Cloud SQL target).
* **Serverless Edge Mode:** Node.js Vercel Functions (`api/v1/*`, `api/_lib/dispersionEngine.js`, `api/_lib/mockDatabase.js`).
* **Data & Weather APIs:** Open-Meteo Forecast API (wind, PBL height, temperature, radiation), OpenWeatherMap API support, CPCB / OpenAQ archetypes, Sentinel-5P / Google Earth Engine layer design.
* **Testing & DevOps:** Pytest (`63 tests`), Vitest + React Testing Library (`18 tests`), Docker & `docker-compose.yml`, Vercel (`vercel.json`), Google Cloud Run config (`asia-south1`).

### Core REST API Endpoints (`/api/v1`)
* `GET /health` — Health status check
* `POST /api/v1/incidents/audit` — Multipart photo + GPS upload → Gemini anti-spoofing & 6-class audit → Gaussian dispersion → receptor intersection → 6-language vernacular advisories → creates `VAYU-{CITY}-...` ticket
* `GET /api/v1/incidents/active` — Active/resolved incidents filtered by city/radius
* `POST /api/v1/incidents/{ticket_id}/action` — Dispatch municipal units / issue statutory notice
* `POST /api/v1/incidents/{ticket_id}/resolve` — Resolve incident ticket
* `POST /api/v1/dispersion/simulate` — Dedicated Gaussian plume + transient puff simulation
* `GET /api/v1/dispersion/receptors` — Spatial lookup of geo-indexed sensitive receptors
* `GET /api/v1/telemetry/weather` — Live Open-Meteo wind, PBL height, and Pasquill-Gifford stability class
* `GET /api/v1/telemetry/cities` — Configured Indian city archetypes & baselines
* `POST /api/v1/vernacular/synthesize` & `POST /api/v1/vernacular/audio` — 6-language advisory synthesis

### Verified Test & Benchmark Results (Directly Observed)
* **Backend Pytest Suite:** **63 / 63 passed** (`tests/test_api_endpoints.py`, `tests/test_benchmark_weak_pc.py`, `tests/test_dispersion.py`, `tests/test_gemini_forensic.py`, `tests/test_physics_calcs_extensive.py`, `tests/test_ticket_lifecycle.py`, `tests/test_weather.py`).
* **Frontend Vitest Suite:** **18 / 18 passed** across 4 test files (`vayugridApi.test.js`, `classifications.test.js`, `cityBroadcasts.test.js`, `AqiDonutGauge.test.jsx`).
* **Weak-PC Physics Benchmark (`test_benchmark_weak_pc.py`, 50 runs):** **2.46 ms median / 4.93 ms P95** (and documented at 11.68 ms median / 19.45 ms P95 on low-spec hardware, `< 12 MB` RAM).

---

## 7. Projected Civic Impact Metrics (From Pitch & Submission Dossier)
*(Note: These are modeled/projected governance impact targets presented in the pitch deck & finale dossier, distinct from software runtime benchmarks above.)*
* **Response Time:** Cuts municipal enforcement loop from **48-hour manual ward rounds to under 3 minutes** (~65%+ faster mitigation).
* **Proactive Vulnerability Window:** Advance downwind plume arrival countdowns (up to 3-hour advance tracking / minute-by-minute ETAs) so schools and maternity hospitals can seal windows before toxic smoke arrives.
* **Capex Efficiency:** Delivers pavement-level diagnostic coverage equivalent to ~35 physical CAAQMS stations (**~₹4.8 Crore capex saved per city**) with zero new municipal hardware.
* **Vernacular Equity:** Reaches non-literate citizens, street vendors, and sanitation workers in **6 Indian languages**.

---

## 8. LinkedIn Post Strategy & Narrative Guide

When posting after reaching the **National Finals without taking the #1 trophy**, the strongest LinkedIn posts avoid sounding bitter or overly formal—instead, they blend **humble pride in the journey**, **a sharp 1-sentence problem hook**, **concrete technical depth that proves you actually built something real**, **a nod to what you learned / solved**, and **team credit**.

### Recommended 5-Part LinkedIn Post Structure
1. **The Hook (2 lines — stops the scroll):**
   * *Example angle:* "We didn’t bring home the trophy from the National Finals of *Build with AI: Code for Communities*—and honestly, I’m still proud of what our 4-person team built."
2. **The Problem in Plain English (2–3 sentences):**
   * Rooftop AQI stations cost ₹1.5 Cr each, sit 15m above where people breathe, and tell you *"AQI is 342"* 48 hours too late. Nobody stops the fire or warns the school 1.5 km downwind.
3. **What We Built — VayuGrid (वायुग्रिड) (Bullet points with real substance):**
   * **Gemini Multimodal Forensics (temp = 0.0):** Verifies citizen/warden photos against spoofing (rejects indoor shots/screens), classifies 6 Indian pollution sources, and drafts statutory municipal orders.
   * **Sub-15ms Atmospheric Physics Engine:** Analytical Gaussian plume + Briggs plume rise + Irwin wind shear + 5-term boundary-layer inversion trapping (benchmarked at **2.5–11.7 ms on CPU**, zero GPU/CFD needed) to project toxic contours and ETA countdowns for nearby schools and hospitals.
   * **Dual Dispatch:** 1-click Urban Local Body command desk (anti-smog truck dispatch, Sec 133 CrPC notices) + **6-language vernacular voice alerts** (EN, HI, TE, KN, TA, ML) via Web Speech & Web Audio chimes.
   * **Zero-Credit Dual-Mode Deployment:** Ported the full Python physics engine to Vercel Serverless JS so judges could test everything live with `$0` cloud cost.
4. **What Finals Taught Us / Hardest Engineering Moment (1–2 sentences):**
   * E.g., Bridging the gap between AI vision, real fluid mechanics (no LLM hallucinations for smoke trajectories), and zero-downtime live judging (model cascading + offline fallbacks + clean-air/Rule-14 false-positive defense).
5. **Gratitude, Team Tag & Call to Action:**
   * Tag your 3 teammates, thank the organizers/mentors/judges for sharp feedback, and drop the **live demo + GitHub repo** links + 2–4 clean screenshots/video clip (e.g., the Leaflet plume map hitting a school, the Citizen Forensic Ingest card, or a photo from the finale).

### Suggested Hashtags
`#BuildWithAI #CleanAir #ClimateTech #CivicTech #GoogleGemini #AtmosphericPhysics #FastAPI #ReactJS #DigitalPublicGoods #HackathonFinalist #SoftwareEngineering`
