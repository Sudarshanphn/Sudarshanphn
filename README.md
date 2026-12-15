<!--
  ════════════════════════════════════════════════════════════════
  GitHub Profile README — Sudarshanphn
  Theme: orange (#FF6A2B → #FF9A4D). Every claim here is verifiable.
  SETUP (3 steps, see SETUP.md):
    1. Put assets/ and .github/workflows/snake.yml in the repo
       github.com/Sudarshanphn/Sudarshanphn
    2. Actions tab → run "Generate contribution snake" once
    3. Set the GitHub avatar (Settings → Profile) to the new photo
  ════════════════════════════════════════════════════════════════
-->

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/banner-dark.svg">
    <img src="./assets/banner-light.svg" alt="Sudarshan Pathange — AI/ML Engineer, Data Engineering, Full-Stack" width="100%">
  </picture>
</p>

<p align="center">
  <a href="https://my-portfolio-eta-liart-83.vercel.app"><img src="https://img.shields.io/badge/Portfolio-FF6A2B?style=for-the-badge&logo=vercel&logoColor=white" alt="Portfolio"></a>
  <a href="https://www.linkedin.com/in/hema-naga-sudarshan-pathange-b7a449291/"><img src="https://img.shields.io/badge/LinkedIn-C9340A?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"></a>
  <a href="mailto:sudarshanphn2005@gmail.com"><img src="https://img.shields.io/badge/Email-FF9A4D?style=for-the-badge&logo=gmail&logoColor=white" alt="Email"></a>
  <img src="https://komarev.com/ghpvc/?username=Sudarshanphn&style=for-the-badge&color=FF6A2B&label=PROFILE+VIEWS" alt="Profile views">
</p>

<p align="center">
  <img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=600&size=22&duration=2800&pause=900&color=FF6A2B&center=true&vCenter=true&width=620&lines=Making+large+models+smaller;Teaching+cameras+what+%22unusual%22+looks+like;Shipping+ETL+that+survives+messy+data;Learning+Japanese%2C+one+level+at+a+time" alt="What I work on">
</p>

---

## About

Final-year **B.Tech CSE (AI/ML)** student at **SRM University AP**, graduating 2027.
I like the unglamorous half of machine learning: making a model small enough to run, clean enough to trust, and wrapped in something a person can actually click.

- 🔬 Researching **lightweight video anomaly detection** for low-power devices
- ⚡ Building **structured pruning for LoRA adapters** — same accuracy, smaller model
- 🗾 Preparing for a software career in **Japan** (NAT-TEST N5 → N4, Jan 2027)
- 💬 Ask me about LoRA, optical flow, ETL pipelines or why most of data work is cleaning

```python
class Sudarshan:
    role       = "AI/ML Engineer · Data Engineering"
    university = "SRM University AP  ·  B.Tech CSE (AI/ML)  ·  2023–2027"
    certified  = ["AWS Cloud Practitioner", "Oracle Java SE 17", "Oracle Agentic AI"]
    now        = "pruning LoRA adapters without losing accuracy"
    next       = "NAT-TEST N4  →  2027-01-24"
    open_to    = ["AI / ML Engineer", "Software Engineer", "Data Engineer"]
    locations  = ["Japan", "India", "Remote"]
```

---

## Japan track

<p align="center"><img src="./assets/japan-track.svg" alt="Japanese language progress: N5 passed Aug 2026, N4 exam 24 Jan 2027, N3 goal before graduation" width="100%"></p>

> **Why Japan:** a friend nicknamed me "Sushi" in 7th grade. The curiosity never wore off — it turned into a plan. I want to build a long career there in AI and data engineering.

---

## Tech

**Languages**

[![](https://skillicons.dev/icons?i=python,java,c,cpp,js,php&theme=light)](https://skillicons.dev)

**AI / ML**

[![](https://skillicons.dev/icons?i=pytorch,sklearn,opencv&theme=light)](https://skillicons.dev)
&nbsp;
![Hugging Face](https://img.shields.io/badge/Hugging%20Face-FF6A2B?style=flat-square&logo=huggingface&logoColor=white)
![LoRA / PEFT](https://img.shields.io/badge/LoRA%20%C2%B7%20PEFT-FF9A4D?style=flat-square)
![NumPy](https://img.shields.io/badge/NumPy-C9340A?style=flat-square&logo=numpy&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-FF6A2B?style=flat-square&logo=pandas&logoColor=white)

**Data & Cloud**

[![](https://skillicons.dev/icons?i=aws,gcp,mysql,mongodb&theme=light)](https://skillicons.dev)
&nbsp;
![Pentaho ETL](https://img.shields.io/badge/Pentaho%20PDI%20(ETL)-FF9A4D?style=flat-square)

**Web & Tools**

[![](https://skillicons.dev/icons?i=react,html,css,git,github,vscode&theme=light)](https://skillicons.dev)
&nbsp;
![Streamlit](https://img.shields.io/badge/Streamlit-C9340A?style=flat-square&logo=streamlit&logoColor=white)
![Flask](https://img.shields.io/badge/Flask-FF6A2B?style=flat-square&logo=flask&logoColor=white)

---

## Projects

<table>
<tr>
<td width="50%" valign="top">

### ⚡ LoRA Compression
Fine-tunes a language model with **LoRA**, then physically shrinks the adapters with **structured pruning** — magnitude, gradient, and a combined A×B importance score that most methods miss because they ignore `lora_B`.

Benchmarks accuracy, F1, inference latency, peak memory and compression ratio across three sparsity levels.

`Python` · `PyTorch` · `Transformers` · `PEFT` · `Pytest`

[**→ Repo**](https://github.com/Sudarshanphn/LoRA-Compression)

</td>
<td width="50%" valign="top">

### 🎥 Video Anomaly Detection
Real-time anomaly detection for surveillance video on **resource-constrained devices**. MOG2 background subtraction + Farnebäck optical flow produce 5 motion features per frame, scored by a **One-Class SVM and an autoencoder** in a weighted hybrid, with temporal smoothing to kill false alarms.

Semi-supervised on **UCSD Ped2** — trains on normal motion only.

`Python` · `OpenCV` · `scikit-learn` · `PyTorch`

[**→ Repo**](https://github.com/Sudarshanphn/Resource-Constrained-Video-Anomaly-Detection-using-Motion-Based-Hybrid-Learning-)

</td>
</tr>
<tr>
<td width="50%" valign="top">

### 🛡️ Women Safety Prediction
Scores a route in Vijayawada **0–100%** for safety from time of day, distance, population density, streetlight density and nearby police stations — then suggests a safer alternate route on an interactive map.

`Python` · `scikit-learn` · `Streamlit` · `Folium` · `Geopy`

[**→ Repo**](https://github.com/Sudarshanphn/Women-Safety-Prediction-ML-Model)

</td>
<td width="50%" valign="top">

### 🏥 HealthTrack
Healthcare platform with separate **patient and doctor** dashboards: appointment booking, medical records, prescriptions, medication reminders, health goals and a telemedicine page.

`PHP` · `MySQL` · `JavaScript` · `HTML/CSS`

[**→ Repo**](https://github.com/Sudarshanphn/Healthtrack-)

</td>
</tr>
<tr>
<td width="50%" valign="top">

### 📧 Inbox Spam Detector
Paste an email, get **spam or ham**. TF-IDF features over a stemmed, cleaned corpus feed a trained classifier, served as a Flask `/predict` API behind a small web UI.

`Python` · `scikit-learn` · `NLTK` · `Flask`

[**→ Repo**](https://github.com/Sudarshanphn/Spam_Detection_For_Inbox)

</td>
<td width="50%" valign="top">

### 🎨 Portfolio
Bilingual **English / 日本語** portfolio with dark mode, scroll animations and a live JLPT countdown. Deployed on Vercel.

`React` · `TypeScript` · `Tailwind` · `Framer Motion` · `Vite`

[**→ Live site**](https://my-portfolio-eta-liart-83.vercel.app)

</td>
</tr>
</table>

---

## Experience & research

**Pentaho Data Integration (PDI) Intern** — *SRM University AP* · Jun – Aug 2025
> Built and optimised ETL workflows for extraction, transformation and loading on real datasets. Data cleaning, SQL operations, workflow scheduling and business-analytics tasks. Picked up data-warehousing fundamentals — and learned that most of data engineering is cleaning, not pipelines.

**Research — Resource-Constrained Video Anomaly Detection** · *in progress*
> Motion-based hybrid learning for anomaly detection. Contributing data preprocessing, experiments and evaluation.

**Research — Alzheimer's detection from brain MRI (UROP)** · *in progress*
> Hybrid ANN + fuzzy-logic approach to dementia-severity estimation. Three-student team under faculty supervision.

---

## Certifications

| Certification | Issuer | Date | Credential |
|---|---|---|---|
| **Agentic AI Certified Foundations Associate** | Oracle | Aug 2026 | [`103517405AAI26OFA`](https://catalog-education.oracle.com/pls/certview/sharebadge?id=86CBC8DBA8C5D4F3C2F8F922E80FDDCAA34518475E9DF945FD11216357C53605) |
| **AWS Certified Cloud Practitioner** | Amazon Web Services | Jul 2026 | [`6a51928db77444259ce1679ae23aeb3c`](https://aws.amazon.com/verification) |
| **Oracle Certified Professional: Java SE 17 Developer** | Oracle | Feb 2026 | `103354668OCPJSE17` |
| **Pentaho Data Integration Fundamentals** (PDI1000S) | Pentaho | Aug 2025 | — |
| **Pentaho Business Analytics** (PDI1007S) | Pentaho | Aug 2025 | — |
| **Vertex AI Prompt Design · Gemini Multimodal RAG** | Google Cloud | 2025 | Skill badges |

---

## Analytics

<p align="center">
  <img height="170" src="https://github-readme-stats.vercel.app/api?username=Sudarshanphn&show_icons=true&hide_border=true&title_color=FF6A2B&icon_color=FF9A4D&text_color=4A3328&bg_color=FFF8F4" alt="GitHub stats">
  <img height="170" src="https://github-readme-streak-stats.herokuapp.com/?user=Sudarshanphn&hide_border=true&background=FFF8F4&stroke=FFD2B8&ring=FF6A2B&fire=C9340A&currStreakLabel=FF6A2B&sideNums=4A3328&currStreakNum=4A3328&dates=8A6E5E&sideLabels=4A3328" alt="Streak">
</p>

<p align="center">
  <img height="170" src="https://github-readme-stats.vercel.app/api/top-langs/?username=Sudarshanphn&layout=compact&langs_count=8&hide_border=true&title_color=FF6A2B&text_color=4A3328&bg_color=FFF8F4" alt="Top languages">
</p>

<p align="center">
  <img src="https://github-profile-trophy.vercel.app/?username=Sudarshanphn&theme=flat&no-frame=true&no-bg=true&column=7&margin-w=8&title_color=FF6A2B" alt="Trophies">
</p>

<!-- Contribution snake — generated by .github/workflows/snake.yml. Run the workflow once, then this appears. -->
<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Sudarshanphn/Sudarshanphn/output/snake-dark.svg">
    <img src="https://raw.githubusercontent.com/Sudarshanphn/Sudarshanphn/output/snake-light.svg" alt="Contribution snake">
  </picture>
</p>

---

<p align="center">
  <a href="https://my-portfolio-eta-liart-83.vercel.app"><img src="https://img.shields.io/badge/Portfolio-FF6A2B?style=for-the-badge&logo=vercel&logoColor=white"></a>
  <a href="https://www.linkedin.com/in/hema-naga-sudarshan-pathange-b7a449291/"><img src="https://img.shields.io/badge/LinkedIn-C9340A?style=for-the-badge&logo=linkedin&logoColor=white"></a>
  <a href="mailto:sudarshanphn2005@gmail.com"><img src="https://img.shields.io/badge/Email-FF9A4D?style=for-the-badge&logo=gmail&logoColor=white"></a>
</p>

<p align="center"><sub><b>Open to AI/ML, software and data engineering roles — Japan · India · Remote</b></sub></p>
