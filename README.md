![Sai Manoj Turubilli — Full-Stack AI Engineer](./profile.svg)

**Hyderabad, India** · [LinkedIn](https://www.linkedin.com/in/thurubilli-sai-manoj/) · [Email](mailto:saimanojturubilli@gmail.com)

I build voice assistants and search tools with **Python** and **TypeScript**. At **AAVIL**, I worked on DataGlow, a data quality platform with a React dashboard, FastAPI services and LangGraph agents.

## Selected projects

### [Linden Clinic](https://github.com/ThurubilliSaiManoj2026/linden-clinic) · Voice scheduling

Callers can book or cancel appointments by speaking to a browser-based assistant. If they interrupt the phone number read-back, the server requires a fresh confirmation before updating the schedule.

`Pipecat` `WebRTC` `React` &nbsp; [Booking&nbsp;flow&nbsp;→](https://github.com/ThurubilliSaiManoj2026/linden-clinic/blob/main/docs/architecture.md)

### [ServicePilot](https://github.com/ThurubilliSaiManoj2026/service-pilot) · Incident response

I used BGE embeddings to match short tickets like *“Users can’t sign in”* against **100 sample incident titles**. Four agents triage the issue, propose a fix and draft a root cause analysis and a change request.

`LangGraph` `ChromaDB` &nbsp; [Agent&nbsp;graph&nbsp;→](https://github.com/ThurubilliSaiManoj2026/service-pilot/blob/main/graph.py)

### [CodeGuru India](https://github.com/ThurubilliSaiManoj2026/code-guru-india) · Coding tutor

Students can ask about a Python error in Telugu and run the fix in the same browser. The tutor gives explanations in **six languages**. If Gemini fails, the API retries with Llama through Groq.

`FastAPI` `Gemini` `Groq` &nbsp; [Fallback&nbsp;code&nbsp;→](https://github.com/ThurubilliSaiManoj2026/code-guru-india/blob/main/backend.py)

### [Shipment ETA](https://github.com/ThurubilliSaiManoj2026/aiqon-shipment-eta) · Forecasting

I built a Ridge regression model to forecast delivery times for **300 simulated shipments**. Each prediction shows how much port congestion, arrival delays and dispatch timing shift the estimate in hours.

`scikit-learn` `pytest` &nbsp; [Technical&nbsp;report&nbsp;→](https://github.com/ThurubilliSaiManoj2026/aiqon-shipment-eta/blob/main/reports/technical_report.md)

<details>
<summary>Compare forecast errors</summary>

Mean absolute error in hours, rounded to three decimals. Lower is better.

| Model | Validation | Holdout |
| :--- | ---: | ---: |
| Carry-forward | 7.145 | 7.063 |
| Ridge | 5.328 | 7.123 |

Ridge had a lower error across 120 validation shipments. On the final 60 shipments, the carry-forward baseline performed slightly better, with about 3.6 minutes less error on average. The repository includes **186 tests** covering the data, model and evaluation pipeline.

</details>

<details>
<summary>Speech and computer vision projects</summary>

- **Hindi speech recognition** · I fine-tuned Whisper on the Hindi portion of FLEURS. Word error rate fell from **68% to 28%** in my evaluation.
- **[Image to Spreadsheet](https://github.com/ThurubilliSaiManoj2026/image-to-spreadsheet-ocr)** · I used OpenCV and OCR to turn photos of tables into editable cells for CSV or Excel export.
- **[AI Content Detection](https://github.com/ThurubilliSaiManoj2026/ai-content-detection)** · I built a FastAPI service that estimates how likely text, images and videos are to be AI-generated.

</details>

## Experience

**AAVIL Inc.** · Junior Full-Stack & AI Engineer · May–Sep 2026<br>
I traced unique test markers from the React interface to GPT-4o prompts and fixed a schema mismatch that silently dropped context. I also rebuilt DataGlow’s monitoring dashboard with real-time notifications.

**Zidio Development** · Full-stack internship · Aug–Nov 2025<br>
I built interactive charts for an Excel analytics platform and added JWT authentication to a blogging app using React, Express and MongoDB.

**Infotact Solutions** · AI/ML internship · Apr–Jul 2025<br>
I compared XGBoost, SVM and random forest models for task classification. I also used U-Net to map disaster-affected areas in satellite images.

## Technical skills

- **AI and ML** · Retrieval-augmented generation (RAG), LLM evaluation, PyTorch, Hugging Face
- **Web and data** · React, Next.js, FastAPI, Pydantic, PostgreSQL, Redis, MongoDB
- **Testing and deployment** · pytest, Vitest, Docker, GitHub Actions

## Education

**Woxsen University** · B.Tech in Computer Science and Engineering (AI/ML) · 2022–2026

<details>
<summary>Certifications</summary>

- **Microsoft** · Career Essentials in Generative AI (2025)
- **Google** · Google Analytics Certification (2025)
- **IBM** · Introduction to Deep Learning & Neural Networks with Keras (2024)

</details>

---

**Open to AI engineering and full-stack roles.** [saimanojturubilli@gmail.com](mailto:saimanojturubilli@gmail.com)
