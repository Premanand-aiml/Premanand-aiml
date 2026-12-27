<a href="https://premanand.vercel.app">
  <img src="assets/banner.png" width="100%" alt="Premanand Gawali — AI/ML Engineer: agentic AI workflows, applied deep learning, FastAPI + React">
</a>

<img src="assets/at-a-glance.png" width="100%" alt="At a glance: 7 public repositories, 3 live demos deployed, 1 co-authored paper (IRJMETS, April 2026), 30 mocked tests in CI">

## Hi, I'm Premanand 👋

I'm an **AI/ML engineer** building **agentic AI workflows** and **applied deep learning** systems end to end — model training and evaluation, FastAPI services, React interfaces, and documentation that states what is actually proven.

[**Portfolio**](https://premanand.vercel.app) · [**LinkedIn**](https://www.linkedin.com/in/premanand-gawali-4a3401419) · [**Email**](mailto:premanandgawali@gmail.com)

---

## 🚀 Featured work

### 🔬 Pneumonia Detection — Chest X-Ray Research Prototype

`DenseNet-121` · `PyTorch` · `FastAPI` · `React` — [**Code**](https://github.com/Premanand-aiml/pneumonia-detection) · [**Live demo**](https://pneumonia-detection-8l1f.onrender.com) · [**Paper**](https://www.irjmets.com/paperdetail.php?paperId=beae9a5e7e0e51ba28a5889f383afa76)

A 15-label chest X-ray research prototype with Grad-CAM attention overlays, DICOM/PNG/JPG uploads, batch scoring, PDF summaries, and a documented heuristic threshold.

- **Co-authored paper** (*IRJMETS*, April 2026): **94.75% sensitivity**, **83.11% specificity**, **74.52% precision**, **0.8343 F1** on 3,000 held-out images — these are the paper's reported results, not independently re-validated in the repo.
- **Engineering:** evaluation scripts and threshold analysis, FastAPI inference API, React UI, Docker image, API smoke tests, and a README that separates measured results from limitations.

> ⚠️ Research prototype for education and research only. Not a medical device, not clinically validated, and not for diagnosis.

<a href="https://github.com/Premanand-aiml/pneumonia-detection">
  <img src="assets/project-pneumonia.jpg" width="100%" alt="Pneumonia Detection research prototype — detailed analysis view with Grad-CAM heatmap, 15-label score panel and research-prototype disclaimer">
</a>

### 🧭 Talent Market Scout Agent

`LangGraph` · `LangChain` · `FastAPI` · `Pydantic` — [**Code**](https://github.com/Premanand-aiml/talent-market-scout) · [**Live demo**](https://task1-sfn3.onrender.com) · [**CI**](https://github.com/Premanand-aiml/talent-market-scout/actions/workflows/ci.yml)

A LangGraph `StateGraph` agent that turns a one-line hiring request (e.g. *"Data Analyst, Bangalore"*) into an evidence-backed talent market brief from live Adzuna job postings.

- **Agent design:** human-in-the-loop clarification with `interrupt()` / `Command(resume=...)`, bounded broadening retries, deduplication, batched analysis of up to 200 postings, salary normalisation, and Pydantic-validated JSON/Markdown briefs.
- **Quality:** **30 mocked tests** in pytest, run in GitHub Actions CI (passing). The live demo is hosted on Render's free tier — bring your own LLM + Adzuna keys; the first request may take ~1 minute to wake.

<a href="https://github.com/Premanand-aiml/talent-market-scout">
  <img src="assets/project-talent-scout.png" width="100%" alt="Talent Market Scout dashboard — Data Analyst market brief with salary band, top skills and top employers">
</a>

### 💼 Portfolio Website

`React 18` · `TypeScript` · `Vite` · `Three.js` · `GSAP` — [**Live**](https://premanand.vercel.app) · [**Code**](https://github.com/Premanand-aiml/premanand-portfolio)

Personal portfolio with an interactive 3D character, scroll-driven animations, and project write-ups backed by live demos and source links.

<a href="https://premanand.vercel.app">
  <img src="assets/project-portfolio.jpg" width="100%" alt="Portfolio website — My Work section featuring the Talent Market Scout Agent">
</a>

> Live demo apps are hosted on Render's free tier and may take up to ~1 minute to wake on the first request.

---

## 🧰 Toolkit

**Languages & notebooks**

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)
![Jupyter](https://img.shields.io/badge/Jupyter-F37626?style=flat-square&logo=jupyter&logoColor=white)

**Deep learning & data**

![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white)
![TensorFlow](https://img.shields.io/badge/TensorFlow-FF6F00?style=flat-square&logo=tensorflow&logoColor=white)
![Keras](https://img.shields.io/badge/Keras-D00000?style=flat-square&logo=keras&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=flat-square&logo=scikitlearn&logoColor=white)
![pandas](https://img.shields.io/badge/pandas-150458?style=flat-square&logo=pandas&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-013243?style=flat-square&logo=numpy&logoColor=white)
![OpenCV](https://img.shields.io/badge/OpenCV-5C3EE8?style=flat-square&logo=opencv&logoColor=white)
![Hugging Face](https://img.shields.io/badge/Hugging%20Face-FFD21E?style=flat-square&logo=huggingface&logoColor=black)

**Agentic AI & backend**

![LangGraph](https://img.shields.io/badge/LangGraph-1C3C3C?style=flat-square&logo=langgraph&logoColor=white)
![LangChain](https://img.shields.io/badge/LangChain-1C3C3C?style=flat-square&logo=langchain&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white)
![Pydantic](https://img.shields.io/badge/Pydantic-E92063?style=flat-square&logo=pydantic&logoColor=white)
![pytest](https://img.shields.io/badge/pytest-0A9EDC?style=flat-square&logo=pytest&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub%20Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white)

**Frontend & deployment**

![React](https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB)
![Three.js](https://img.shields.io/badge/Three.js-000000?style=flat-square&logo=threedotjs&logoColor=white)
![GSAP](https://img.shields.io/badge/GSAP-88CE02?style=flat-square&logo=greensock&logoColor=white)
![Vite](https://img.shields.io/badge/Vite-646CFF?style=flat-square&logo=vite&logoColor=white)
![Vercel](https://img.shields.io/badge/Vercel-000000?style=flat-square&logo=vercel&logoColor=white)
![Render](https://img.shields.io/badge/Render-000000?style=flat-square&logo=render&logoColor=white)

---

## 📂 Repository map

| Repository | What it is |
|---|---|
| [pneumonia-detection](https://github.com/Premanand-aiml/pneumonia-detection) | DenseNet-121 chest X-ray research prototype — 15 labels, Grad-CAM, FastAPI + React, Docker |
| [talent-market-scout](https://github.com/Premanand-aiml/talent-market-scout) | LangGraph agent for evidence-backed talent market briefs from live job postings |
| [premanand-portfolio](https://github.com/Premanand-aiml/premanand-portfolio) | Personal portfolio website — React, TypeScript, Three.js, GSAP |
| [deep-learning-notebooks](https://github.com/Premanand-aiml/deep-learning-notebooks) | Practice notebooks — neural networks, CNNs, LSTM/GRU, transfer learning, Hugging Face |
| [ml-practice-notebooks](https://github.com/Premanand-aiml/ml-practice-notebooks) | Practice notebooks — regression, classification, clustering, dimensionality reduction |
| [dsa-practice-notebooks](https://github.com/Premanand-aiml/dsa-practice-notebooks) | Python and data-structure practice notebooks, mostly implemented from scratch |

---

## 💡 How I work

- **Evidence over adjectives** — READMEs separate what was measured (with provenance) from what was not.
- **Test the seams** — mocked pytest suites, API smoke tests, and CI before demo links go public.
- **State the limits** — the pneumonia project is labelled a research prototype, not a clinical tool.

---

## 📫 Let's connect

- **Email:** [premanandgawali@gmail.com](mailto:premanandgawali@gmail.com)
- **LinkedIn:** [in/premanand-gawali-4a3401419](https://www.linkedin.com/in/premanand-gawali-4a3401419)
- **Portfolio:** [premanand.vercel.app](https://premanand.vercel.app)
