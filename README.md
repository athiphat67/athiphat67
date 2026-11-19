## 👋 Hi, I'm Athiphat Sunsit

🎓 3rd-year Computer Engineering student at **Thammasat University** (TSE) · graduating 2028
🤖 Working on **ML, computer vision, time series, and LLM agents** — from fraud detection and medical imaging to live trading signals
🔬 I care about honest evaluation: fixed test rules, leakage checks, and strong baselines
💼 Looking for a **Data Science / AI internship** — May to July 2027

---

## 💻 Tech Stack

**Languages**
[![My Skills](https://skillicons.dev/icons?i=python,java,js,html,css)](https://skillicons.dev)

**AI / ML**
[![My Skills](https://skillicons.dev/icons?i=pytorch,tensorflow,opencv,sklearn)](https://skillicons.dev)
&nbsp;![XGBoost](https://img.shields.io/badge/XGBoost-FF6600?logo=xgboost&logoColor=white)
![YOLOv8](https://img.shields.io/badge/YOLOv8-00FFFF?logo=yolo&logoColor=black)
![LightGBM](https://img.shields.io/badge/LightGBM-02569B?logoColor=white)
![SHAP](https://img.shields.io/badge/SHAP-FF0051?logoColor=white)

**Time Series & LLM Agents**
![Chronos](https://img.shields.io/badge/Chronos-555555)
![TimesFM](https://img.shields.io/badge/TimesFM-4285F4?logo=google&logoColor=white)
![PatchTST](https://img.shields.io/badge/PatchTST-555555)
![ReAct](https://img.shields.io/badge/ReAct_Agents-7B61FF)
![Pydantic](https://img.shields.io/badge/Pydantic-E92063?logo=pydantic&logoColor=white)

**Backend & Web**
[![My Skills](https://skillicons.dev/icons?i=fastapi,flask,react,postgres,supabase)](https://skillicons.dev)

**Tools & Platforms**
[![My Skills](https://skillicons.dev/icons?i=docker,git,github,gcp,vscode,androidstudio,figma)](https://skillicons.dev)

---

## 🚀 Projects

> 📚 Projects tagged with a **CN-course badge** (CN230 / CN240 / CN332 / CN340) were built as **academic coursework** at the Department of Computer Engineering, Thammasat University.

### 🤖 Kibo Robot Programming Challenge 2025 (JAXA · NSTDA)

![Role](https://img.shields.io/badge/Role-Team_Leader-blue?style=for-the-badge)
![Rank](https://img.shields.io/badge/Rank-6th_of_92_Teams_(Thailand_National_Round)-success?style=for-the-badge)
![Award](https://img.shields.io/badge/Award-Best_Presentation-gold?style=for-the-badge)

**Theme:** Space Treasure Hunt with NASA's Astrobee Robot 🤖🛰️

As **Team Leader** of team **"SENSUAY"**, I managed the project timeline and led development of autonomous navigation and vision systems in **Java (Android)**. We placed **6th of 92 teams** (280.27 points, 3.1% behind 1st) and won the **Best Presentation Award** for outstanding technical communication.

**Key technical work:**
- **Computer Vision (OpenCV):** Lens undistortion, ArUco marker tracking, and perspective warping (homography) to turn angled camera feeds into precise bird's-eye views.
- **ML pipeline:** Curated a custom 2,500-image dataset and trained **YOLOv8n**, then converted and deployed it as **TensorFlow Lite (.tflite)** for on-device inference.
- **Route planning:** Covered 4 search areas from 3 camera stops under a 5-minute limit, trading bonus time against time-remaining points.
- **Control:** Quaternion-based kinematics and vector translation for accurate movement in a microgravity simulation.

🔗 [KiboTeamSENSUAY repository](https://github.com/athiphat67/KiboTeamSENSUAY)

---

### 🛡️ Zero Scam Shield — NITMX Fintech Bootcamp 2026

![Role](https://img.shields.io/badge/Role-Team_Lead-blue?style=for-the-badge)
![Rank](https://img.shields.io/badge/Finalist-Top_15_of_306_Teams-success?style=for-the-badge)

**Theme:** Stopping authorized-push-payment scams before the money leaves 💸🚨

As **Team Lead** (research, data science & pitch), I built the detection model behind our *Trust Provenance* idea: check when the trust between two accounts was formed and how, then brake a transfer that looks like a staged scam.

**Key technical work:**
- **Case research:** Analyzed 185 real scam cases — the 15% that used small fake payouts before escalating caused **43% of losses**.
- **Detection model:** A **LightGBM** detector with **TreeSHAP reason codes** that flags staged scams *before* the largest transfer.
- **Results:** **60.6% recall** at 20 alerts per 10,000 payments on 1.4M simulated payments, against **3.9%** for the rule-based baseline and **30.3%** for a new-payee control.
- **Evaluation rigor:** Pre-registered the test with 48 leakage checks. Found a tie-handling bug that had inflated an earlier result (22.7% reported as 46.5%) and corrected it.

**Stack:** Python · LightGBM · SHAP · pandas

---

### 🦴 Pediatric Knee X-ray Prognosis — BRIDGE-AI Summit 2026 (Chulalongkorn Medicine)

![Role](https://img.shields.io/badge/Role-Tech_Lead-blue?style=for-the-badge)
![Selected](https://img.shields.io/badge/Selected_Exhibitor-90_of_230%2B_Projects-success?style=for-the-badge)

A prototype that helps assess children's knee X-rays. I led research and system design for a team of 4.

- **Detection:** **YOLOv8n** growth-plate detector — **mAP@0.5 0.928**.
- **Classification:** **ResNet-18** fracture classifier on 55 X-rays (18 fractures); 5-fold CV accuracy **0.902** vs 0.804 baseline, fracture recall 0.67.
- **Documentation:** Wrote a model card with the full cross-validation results and limits of the small dataset.

**Stack:** PyTorch · YOLOv8 · ResNet-18

🔗 [Demo repository](https://github.com/athiphat67/bridge-ai-demo)

---

### 📈 Intraday Close Price Forecasting — KBANK & ADVANC

![Course](https://img.shields.io/badge/CN340-Machine_Learning-B71C1C?style=for-the-badge)
![Role](https://img.shields.io/badge/Role-Price_Regression_Lead-blue?style=for-the-badge)

Predicts the morning close and official close for two Thai stocks from overnight futures and closing-auction signals.

- **Models:** Huber regression (morning close) and HistGradientBoosting (official close) cut MSE vs a no-change baseline by **6.4%** and **4.1%** over ~890 held-out days.
- **Benchmark:** Fixed the selection rules *before* testing, then compared 37 alternatives (LSTM, PatchTST, CNNs, Chronos, TimesFM) — none clearly beat the chosen models.

**Stack:** Python · scikit-learn · PyTorch · Chronos · TimesFM

---

### 🏅 นักขุดทอง (Gold Digger) — Gold Trading AI Signal Generator

![Course](https://img.shields.io/badge/CN240-Data_Science_for_Signal_Processing-4A148C?style=for-the-badge)
![Status](https://img.shields.io/badge/Status-Deployed-blue?style=for-the-badge)

Two **independent** signal engines — an **XGBoost LambdaMART** ranker and a **ReAct LLM agent** (with news sentiment) — that watch live HSH965 gold prices and push **BUY / SELL / HOLD** signals to Discord & Telegram roughly every 10 minutes. It advises a human trader; **it never places a trade automatically.**

- **Team Lead** of a 10-person team.
- The LambdaMART ranker was profitable in **8 of 9 walk-forward folds**.
- The ReAct agent uses Pydantic outputs and retries across 7 LLM providers.
- Traded live with real money for 4 weeks (78 trades) and compared live results with the backtest.

**Stack:** XGBoost · FastAPI · Gradio · React · Supabase

🔗 [Source repository](https://github.com/athiphat67/CN240_DATA-SCIENCE-FOR-SIGNAL-PROCESSING_PROJECT) 

---

### 🐱 Purrfect Stay — Pet Hotel Management System

![Course](https://img.shields.io/badge/CN230-Database_Systems-336791?style=for-the-badge)

Full-stack web app for running a pet boarding hotel — room booking, check-in/out, daily care logging, billing, inventory, staff management, and analytics. Built with emphasis on relational database design and **raw SQL**.

**Stack:** PostgreSQL (Supabase) · Flask · psycopg2 · JWT auth · Docker

🔗 [Repository](https://github.com/athiphat67/CN230-Group-Project)

---

### 🏠 BaanHao — Smart Living Management System

![Course](https://img.shields.io/badge/CN332-OO_Analysis_&_Design-2E7D32?style=for-the-badge)

Property-management platform for housing estates and condominiums that streamlines juristic-person workflows and improves the resident experience — including a **LINE OA chatbot powered by RAG** for handling resident inquiries.

**Focus:** Object-Oriented Analysis & Design · RAG chatbot

🔗 [Repository](https://github.com/theepop66/CN332-group-project)

---

## 📊 GitHub Stats

![Athiphat's GitHub stats](https://github-readme-stats.vercel.app/api?username=athiphat67&show_icons=true&hide_border=true)
![Top Languages](https://github-readme-stats.vercel.app/api/top-langs/?username=athiphat67&layout=compact&hide_border=true)

---

## 📫 Contact

[![Email](https://img.shields.io/badge/Email-athiphatsunsit@gmail.com-D14836?style=for-the-badge&logo=gmail&logoColor=white)](mailto:athiphatsunsit@gmail.com)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Athiphat_Sunsit-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/athiphat-sunsit-39737934b)
[![GitHub](https://img.shields.io/badge/GitHub-athiphat67-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/athiphat67)
