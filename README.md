<!--
  Profile README for github.com/BrishavDebnath
  Repo: BrishavDebnath/BrishavDebnath (name must match the username exactly)
  Portfolio: docs/index.html → https://brishavdebnath.github.io/BrishavDebnath/
-->

<p align="center">
  <a href="https://brishavdebnath.github.io/BrishavDebnath/">
    <img src="assets/banner.svg" width="100%" alt="Brishav Debnath — B.Tech CSE (Big Data), UPES" />
  </a>
</p>

<p align="center">
  <a href="https://brishavdebnath.github.io/BrishavDebnath/"><img src="https://img.shields.io/badge/Portfolio-brishavdebnath.github.io-3DDC97?style=flat-square&logo=googlechrome&logoColor=white&labelColor=0A1730" alt="Portfolio" /></a>
  <a href="https://www.linkedin.com/in/brishav-debnath-b06148222"><img src="https://img.shields.io/badge/LinkedIn-brishav--debnath-3DDC97?style=flat-square&labelColor=0A1730" alt="LinkedIn" /></a>
  <a href="mailto:brishavdevnath@gmail.com"><img src="https://img.shields.io/badge/Email-brishavdevnath%40gmail.com-3DDC97?style=flat-square&logo=gmail&logoColor=white&labelColor=0A1730" alt="Email" /></a>
  <a href="docs/Brishav_Debnath_Resume.pdf"><img src="https://img.shields.io/badge/Resume-PDF-3DDC97?style=flat-square&labelColor=0A1730" alt="Resume" /></a>
</p>

<br>

<img src="assets/h-about.svg" width="100%" alt="About" />

Final-year **B.Tech CSE (Hons.) in Big Data** student at **UPES Dehradun** (CGPA 9.30/10, ≈3.72/4.0 GPA, graduating 2027).
My domain is **Big Data** and currently I am leaning more towards working on Data Science and Engineering for Machine Learning based applications.
Alongside coursework I have completed two **research internships**: AI for urban heat-island mitigation at **MNIT Jaipur** and fuzzy/statistical modelling of soil quality at **Tezpur University**.

<img src="assets/h-projects.svg" width="100%" alt="Selected projects" />

<table>
<tr>
<td width="50%" valign="top">

#### 🩺 [Health Claim Verifier](https://github.com/BrishavDebnath/health-claim-verifier) <sub>· [Live demo](https://health-claim-verifier.streamlit.app)</sub>
Retrieval-augmented health-claim verification. Finds evidence from MedlinePlus, NCI and WHO, labels a claim **supported**, **contradicted** or **insufficient evidence**, and says so when no relevant source exists.

- BioBERT fine-tuned on 10,399 real fact-checked claims (PUBHEALTH + HealthVer)
- **72.1 ± 0.7** macro-F1 · **77.6%** accuracy on 1,019 unseen real claims (3 seeds)
- Temperature-scaled confidence (ECE 0.122 → 0.058) · hybrid retrieval over ChromaDB · LIME explanations
- Beats a keyword (TF-IDF) baseline by **15.3** macro-F1 on the same test set

`PyTorch` `Hugging Face` `ChromaDB` `LIME`

</td>
<td width="50%" valign="top">

#### 🛒 [Streaming Product Affinity Pipeline](https://github.com/BrishavDebnath/streaming-product-affinity) <sub>· [v1.0.0](https://github.com/BrishavDebnath/streaming-product-affinity/releases/tag/v1.0.0)</sub>
Finds products that shoppers view together in the same visit, as the clicks stream in. Kafka feeds Spark Structured Streaming, which writes to MongoDB, and FastAPI serves the results.

- Tested on 2.7M real RetailRocket events: **35.7%** hit-rate@10 vs. a **20.4%** category-bestseller baseline
- **15,000 events/s** sustained on a laptop, and every event counted exactly once after a crash
- 160 tests, CI, CodeQL, and the whole stack starts with one `docker compose up`

`Kafka` `Spark` `MongoDB` `FastAPI` `Docker`

</td>
</tr>
<tr>
<td width="50%" valign="top">

#### 📚 [Research Agent: Literature Review Workspace](https://brishavdebnath.github.io/research-agent-download/) <sub>· [Download for Windows](https://brishavdebnath.github.io/research-agent-download/)</sub>
Team major project. A literature-review workspace for Obsidian, built as an 8-package TypeScript monorepo (v0.8.7, Windows installer).

- Integrates React canvas, local server, Obsidian vault, OpenAlex and Semantic Scholar
- 67 MCP tools · 139 API routes · token auth
- Activity log for AI-agent edits with conflict resolution
- Local LLM router via Ollama

`TypeScript` `MCP` `Obsidian` `Ollama`

</td>
<td width="50%" valign="top">

#### 💬 EmotiSense <sub>· repo coming soon</sub>
AI mood-tracking desktop app. A Java Swing front end calls a fine-tuned sentiment model and stores entries in SQLite.

- DistilBERT fine-tuned on Sentiment140: **84%** accuracy
- Pre-processing for slang, URLs, mentions, hashtags
- Java ↔ Python bridge; persistence over JDBC

`Java` `Python` `DistilBERT` `SQLite`

</td>
</tr>
</table>

<img src="assets/h-research.svg" width="100%" alt="Research experience" />

| Where | What |
|---|---|
| **MNIT Jaipur**, Dept. of Management Studies<br><sub>Research Intern · May–Jul 2026</sub> | Reviewed 90+ peer-reviewed papers on AI for urban heat-island mitigation (remote sensing, PINNs, fuzzy control, deep RL). Built a six-capability gap matrix, designed a four-layer closed-loop architecture (GAN → PINN thermal model → 150-rule fuzzy safety layer → multi-agent Soft Actor-Critic), and wrote a 3-year DST proposal under the 2026 BRICS call. |
| **Tezpur University**, Dept. of Environmental Sciences<br><sub>Research Intern · Jun–Jul 2025</sub> | Used PCA to pick 5 low-correlation soil indicators from 23 features and built a 125-rule fuzzy inference model for soil-quality classes. Validated it with an RBF-SVM over 500 runs (accuracy 82.5% → 88.0%). Implemented Stochastic Frontier Analysis on 720 observations (mean technical efficiency 93.5%). |

<img src="assets/h-toolbox.svg" width="100%" alt="Toolbox" />

| | |
|---|---|
| **Languages** | ![Python](https://img.shields.io/badge/Python-0A1730?style=flat-square&logo=python&logoColor=3DDC97) ![Java](https://img.shields.io/badge/Java-0A1730?style=flat-square&logo=openjdk&logoColor=3DDC97) ![SQL](https://img.shields.io/badge/SQL-0A1730?style=flat-square&logo=sqlite&logoColor=3DDC97) ![C](https://img.shields.io/badge/C-0A1730?style=flat-square&logo=c&logoColor=3DDC97) |
| **ML & NLP** | ![PyTorch](https://img.shields.io/badge/PyTorch-0A1730?style=flat-square&logo=pytorch&logoColor=3DDC97) ![Hugging Face](https://img.shields.io/badge/Hugging%20Face%20Transformers-0A1730?style=flat-square&logo=huggingface&logoColor=3DDC97) ![BioBERT](https://img.shields.io/badge/BioBERT-0A1730?style=flat-square) ![DistilBERT](https://img.shields.io/badge/DistilBERT-0A1730?style=flat-square) |
| **Big Data** | ![Kafka](https://img.shields.io/badge/Apache%20Kafka-0A1730?style=flat-square&logo=apachekafka&logoColor=3DDC97) ![Spark](https://img.shields.io/badge/Spark%20Structured%20Streaming-0A1730?style=flat-square&logo=apachespark&logoColor=3DDC97) |
| **Data & Serving** | ![MongoDB](https://img.shields.io/badge/MongoDB-0A1730?style=flat-square&logo=mongodb&logoColor=3DDC97) ![SQLite](https://img.shields.io/badge/SQLite-0A1730?style=flat-square&logo=sqlite&logoColor=3DDC97) ![FastAPI](https://img.shields.io/badge/FastAPI-0A1730?style=flat-square&logo=fastapi&logoColor=3DDC97) ![Streamlit](https://img.shields.io/badge/Streamlit-0A1730?style=flat-square&logo=streamlit&logoColor=3DDC97) |
| **Tools** | ![Git](https://img.shields.io/badge/Git-0A1730?style=flat-square&logo=git&logoColor=3DDC97) ![GitHub](https://img.shields.io/badge/GitHub-0A1730?style=flat-square&logo=github&logoColor=3DDC97) ![Docker](https://img.shields.io/badge/Docker-0A1730?style=flat-square&logo=docker&logoColor=3DDC97) |
| **Core CS** | OOP · Data Structures & Algorithms · DBMS |

---

<details>
<summary><b>Coursework & lab repositories</b></summary>
<br>

| Repository | Contents |
|---|---|
| [Python](https://github.com/BrishavDebnath/Python) | Python programming notebooks |
| [AI-ML_LAB](https://github.com/BrishavDebnath/AI-ML_LAB) | AI/ML lab exercises |
| [Algorithm_Lab_3rd_Sem-500127120-](https://github.com/BrishavDebnath/Algorithm_Lab_3rd_Sem-500127120-) | Design & Analysis of Algorithms lab (Sem 3) |
| [END-SEM-Final-Project-Submission](https://github.com/BrishavDebnath/END-SEM-Final-Project-Submission) | Animal Encyclopaedia, end-semester project |
| [Mid-Semester-Assignment](https://github.com/BrishavDebnath/Mid-Semester-Assignment) | Mid-semester project submission |

</details>

<img src="assets/footer.svg" width="100%" alt="" />

<p align="center"><sub>Open to data engineering and ML roles for the 2027 batch · <a href="mailto:brishavdevnath@gmail.com">brishavdevnath@gmail.com</a></sub></p>
