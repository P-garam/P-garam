<div align="center">

# Garam Park · 박가람

**AI Product & Platform Developer**

I build AI-powered products and platforms, from multi-LLM APIs and real-time inference systems to full-stack web services.

Dongguk University · MonoFlow · MEVI

[LinkedIn](https://www.linkedin.com/in/p-garam/) · [CampusScanner](https://campusscanner.com/) · [SOVIS](https://sovis-team.github.io/) · [MEVI](https://mevi-team.github.io/)

[한국어](README.md) · **English**

</div>

---

## Experience

| Organization | Role | Period |
| :--- | :--- | :--- |
| **MonoFlow** | AI Product & Platform Development Intern | Sep 2026 – Present |
| **[MEVI](https://mevi-team.github.io/)** | Co-founder · Developer | 2026 – Present |

### MonoFlow — AI Product & Platform Development

Working on enterprise generative AI quality improvement and multi-LLM API platform development. Participated in B2B customer meetings, demonstrations and AI service training, and received an offer to continue working alongside university studies after the internship.

Projects: [MonoRouter](#monorouter) · [MonoGPT](#monogpt)

## Awards

| Award | Competition | Project |
| :--- | :--- | :--- |
| **Silver Prize** | 2026 Dalseo National University Student AI Idea Contest | [SoundVisualizer](https://sovis-team.github.io/) |
| **Encouragement Prize** | 13th National ICT Convergence Competition | [SoundVisualizer](https://sovis-team.github.io/) |
| **Selected Entry** | Korea Foundation for Persons with Disabilities 2026 Hackathon — Digital Inclusion | [SoundVisualizer](https://sovis-team.github.io/) |

## Featured Projects

| Project | Organization / Program | Role | Highlights |
| :--- | :--- | :--- | :--- | :--- |
| **[MonoRouter](#monorouter)** | MonoFlow internship | AI Platform Developer | Multi-LLM API · authentication · routing · billing · AWS deployment |
| **[MonoGPT](#monogpt)** | MonoFlow internship | AI Developer | Image-generation input preprocessing and quality improvement |
| **[SoundVisualizer](#soundvisualizer)** | SOVIS · University team project | AI Inference Engineer | Real-time audio AI · Windows/Android releases · three competition distinctions |
| **[MARC 2026](#marc-2026)** | Meta-Sejong AI Robotics Challenge · SOVIS | Team Leader · AI System Lead | Multi-camera detection · spatial reasoning · 3D coordinates |
| **[CampusScanner](#campusscanner)** | MEVI team | Co-founder · Developer | International program discovery · data pipeline · public beta |
| **[TravelBirdy](#travelbirdy)** | Korea Student Aid Foundation · Social Leader University Student Mentoring | AI & Data Lead | Tourism data normalization · AI recommendation server · integration |
| **[A Cinematic Journey](#a-cinematic-journey)** | Personal project | Solo Developer | AI itineraries · usage passes · PDF · web deployment |
| **[BDA Power Forecasting](#bda-power-forecasting)** | 4th B.D.A. Recruitment-linked Data Analysis Competition | Data & ML Developer | Prophet + XGBoost time-series forecasting |

---

<a name="monorouter"></a>

## 01. MonoRouter

**Multi-LLM API Gateway**

**Organization / Program:** MonoFlow internship

**Role:** AI Platform Developer

A multi-provider LLM gateway offering an OpenAI-compatible API with integrated authentication, routing, usage and cost management.

**Key implementations**

- API gateway, model/provider catalog, adapters, routing selection and failure handling.
- API key issuance, validation, revocation and BYOK management structure.
- Usage events, cost reservation, settlement, recovery, credits and payment flows.
- Operations console, enterprise inquiry form and email notifications.
- AWS deployment and domain connection; internal testing in progress.

`TypeScript` `Node.js` `PostgreSQL` `SQLite` `AWS` `LLM APIs`

**[Official documentation](https://monogpt.kr/support/kr/collections/monorouter)**

---

<a name="monogpt"></a>

## 02. MonoGPT

**Generative AI Quality Improvement**

**Organization / Program:** MonoFlow internship

**Role:** AI Developer

An enterprise generative AI service where I worked on image-generation input quality and service reliability.

**Key implementations and improvements**

- Reproduced image-generation failures and analyzed requests and model invocation conditions.
- Developed input preprocessing to adjust requests before model invocation.
- Compared before/after results under the same conditions and performed service QA.
- Checked audit-log CSV issues, evaluated LLM Wiki personalization and investigated external MCP integration.

`Generative AI` `Input Preprocessing` `QA` `MCP`

**[Service](https://monogpt.kr/) · [Product overview](https://monogpt.kr/about)**

---

<a name="soundvisualizer"></a>

## 03. SoundVisualizer

**Real-time Audio AI & Accessibility**

**Organization / Program:** SOVIS · University team project

A Windows and Android accessibility product that visualizes sound direction, intensity and categories in real time for deaf and hard-of-hearing users.

<p align="center">
  <a href="https://github.com/SOVIS-TEAM/SoundVisualizer-Windows"><img src="https://raw.githubusercontent.com/SOVIS-TEAM/SoundVisualizer-Windows/main/docs/images/readme_screens.png" alt="SoundVisualizer Windows overlay" width="48%"></a>
  <a href="https://github.com/SOVIS-TEAM/SoundVisualizer-Android"><img src="https://raw.githubusercontent.com/SOVIS-TEAM/SoundVisualizer-Android/develop/docs/images/readme_banner.png" alt="SoundVisualizer Android overlay" width="48%"></a>
</p>

**Role:** AI Inference Engineer · Windows / Android AI

**Key implementations and improvements**

- Implemented audio preprocessing, including 16 kHz mono conversion, log-mel alignment and training data normalization.
- Mapped 521 YAMNet ONNX classes into three categories, experimented with transfer learning and integrated a Gunshot Booster.
- Improved detection of short danger sounds using top-k evidence, confidence thresholds, gating, fallback and temporal stabilization.
- Developed Android preprocessing, Silero VAD integration and AI evaluation tools.

**Product outcomes:** Windows and Android releases, 18 supported languages, three competition distinctions, three rounds of user testing at Seoul National School for the Deaf, meetings and feedback with sign-language interpreting centers in Seoul and Jung-gu, with an event introduction planned. Covered by Game Chosun and listed by HearingTracker and AlternativeTo.

`Python` `YAMNet` `ONNX Runtime` `Audio Processing` `Silero VAD`

[Official website](https://sovis-team.github.io/) · [Windows source](https://github.com/SOVIS-TEAM/SoundVisualizer-Windows) · [Android source](https://github.com/SOVIS-TEAM/SoundVisualizer-Android)  
[Microsoft Store](https://apps.microsoft.com/detail/9ngh48vcrfw2) · [ONE Store](https://m.onestore.co.kr/v2/ko-kr/app/0001013096) · [Press coverage](https://www.gamechosun.co.kr/webzine/article/view.php?bid=11&from=articlelist&no=227860) · [HearingTracker](https://www.hearingtracker.com/apps/sound-alerts) · [AlternativeTo](https://alternativeto.net/software/soundvisualizer/about/)

---

<a name="marc-2026"></a>

## 04. MARC 2026

**Multi-Camera Vision-Language Grounding**

**Organization / Program:** Meta-Sejong AI Robotics Challenge · SOVIS

An AI robotics competition project associated with IEEE MetaCom 2026. The system interprets natural-language spatial relationships, locates target objects across camera views and estimates their 3D coordinates.

**Role:** Five-member Team Leader · AI System & Submission Lead

**Key implementations and improvements**

- Combined YOLOE multi-camera detection with MobileCLIP2 scene ranking and refined detection.
- Implemented evidence preservation, spatial relationship revalidation, coordinate estimation and uncertainty-aware abstention.
- Led experiment planning, regression evaluation, system integration, manuscript preparation and Stage 1 submission.

`Python` `ROS 2` `YOLOE` `MobileCLIP2` `Docker` `3D Geometry`

---

<a name="campusscanner"></a>

## 05. CampusScanner

**International University Program Discovery**

**Organization / Program:** MEVI team

A discovery and comparison platform for international university summer and winter schools, initiated from my experience studying at Grenoble INP.

**Role:** Co-founder · Product & Full-stack Developer

**Key implementations and improvements**

- Co-developed program search, filters, comparisons, bookmarks and user features.
- Built data collection, normalization, source tracking, review and update workflows using official university sources.
- Contributed to UI/UX, deployment, operations and marketing planning. Public beta launched on November 27, 2026.

`Next.js` `React` `TypeScript` `Python` `Supabase` `PostgreSQL` `Render`

[Live service](https://campusscanner.com/) · [MEVI website](https://mevi-team.github.io/) · [GitHub organization](https://github.com/MEVI-TEAM)

---

<a name="travelbirdy"></a>

## 06. TravelBirdy

**AI Domestic Travel Recommendations**

**Organization / Program:** Korea Student Aid Foundation · Social Leader University Student Mentoring

**Role:** AI & Data Lead

An AI service recommending domestic travel destinations and itineraries according to user preferences.

**Key implementations**

- Tourism data normalization, place mapping and Gemini-based itinerary recommendation.
- FastAPI recommendation server and Pydantic response validation.
- Spring Boot callback integration and coordination of AI/data development.

`Python` `FastAPI` `Gemini` `Pydantic` `REST API`

---

<a name="a-cinematic-journey"></a>

## 07. A Cinematic Journey

**Personalized AI Travel Itineraries**

**Organization / Program:** Personal project

**Role:** Solo Developer

An AI web service turning destination, duration and preferences into a personalized, cinematic travel itinerary.

**Key implementations**

- End-to-end product planning, UI/UX and full-stack development.
- Gemini itinerary generation, Supabase Edge Functions response normalization and API key protection.
- OAuth, usage passes, saved itineraries, PDF export, responsive UI and Vercel deployment.

`React` `TypeScript` `Vite` `Supabase` `Gemini` `Vercel`

**[Live service](https://my-travel-app-zeta.vercel.app/) · [GitHub](https://github.com/P-garam/my-travel-app)**

---

<a name="bda-power-forecasting"></a>

## 08. BDA Power Forecasting

**Smart Factory Power Consumption Forecasting**

**Organization / Program:** 4th B.D.A. Recruitment-linked Data Analysis Competition

**Role:** Time-series & Machine Learning

Analyzed power consumption across 13 smart-factory machines and forecast future energy usage, estimated electricity costs and carbon emissions.

**Key implementations**

- Time-series preprocessing, hourly aggregation and machine-level consumption analysis.
- Hybrid Prophet seasonality forecasting with XGBoost residual correction.

| Validation MAE | Validation RMSE | Validation SMAPE |
| :---: | :---: | :---: |
| **89.67 W** | **113.1 W** | **0.23%** |

`Python` `pandas` `Prophet` `XGBoost` `Time-series Analysis`

**[GitHub](https://github.com/P-garam/BDA-power-consumption-analysis)**

---

## Education & Activities

| Institution / Activity | Details |
| :--- | :--- |
| **Dongguk University** | Computer & AI studies, Mar 2024 – Present |
| **Grenoble INP – Ensimag, France** | MIAI Summer School in Artificial Intelligence, Jun–Jul 2025. Earned 3 ECTS, received two major-course credits at Dongguk University and a university scholarship. [AI & Health lab](https://github.com/P-garam/Healthcare-ML-Grenoble_Summer_Program) |
| **Math Academy Teaching Assistant** | Seven months of student support, problem explanations, grading and administrative work; received an instructor offer. |

## Certifications

`ADsP` · `SQLD` · `AWS Certified AI Practitioner`

## Tech Stack

| Area | Technologies |
| :--- | :--- |
| Languages | Python, TypeScript, JavaScript, SQL |
| AI / ML | LLM APIs, ONNX Runtime, YAMNet, YOLOE, MobileCLIP2 |
| Full-stack | React, Next.js, Tailwind CSS, Node.js, FastAPI |
| Data & Infrastructure | PostgreSQL, Supabase, AWS, Docker, GitHub Actions |
| AI-assisted engineering | Codex, Claude Code, ChatGPT, MCP |

## AI-Assisted Engineering

I use AI agents for requirements specification, implementation, independent code review, testing and deployment. My workflow emphasizes explicit context, bounded responsibilities, cross-checking and reliable verification.

## GitHub Activity

<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://github-profile-summary-cards.vercel.app/api/cards/profile-details?username=P-garam&theme=github_dark">
  <img alt="GitHub contribution activity" src="https://github-profile-summary-cards.vercel.app/api/cards/profile-details?username=P-garam&theme=github">
</picture>

</div>
