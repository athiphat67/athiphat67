# Hi, I'm Athiphat Sunsit 👋

**3rd-year Computer Engineering student at Thammasat University. I build machine-learning systems for finance, fraud and medical imaging, and I test them as if they'll handle real money (one of them did).**

📍 Thailand · 🎓 B.Eng. expected 2028 · 💼 **Looking for a Data Science / AI internship, May – Jul 2027**

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Athiphat_Sunsit-0A66C2?logo=linkedin&logoColor=white)](https://www.linkedin.com/in/athiphat-sunsit-39737934b)
[![Email](https://img.shields.io/badge/Email-athiphatsunsit@gmail.com-D14836?logo=gmail&logoColor=white)](mailto:athiphatsunsit@gmail.com)

---

### How I work

- **Start from the decision, not the model.** Who acts on the output, and what does a wrong answer cost them?
- **Report against a baseline.** A number without a rule-based, no-change or majority-class baseline says very little.
- **Fix the test before running it.** Pre-registered rules, leakage checks and walk-forward splits, because a backtest that looks too good usually is.

### Highlights

🏆 **Top 15 of 306 teams**: NITMX Fintech Bootcamp 2026 &nbsp;·&nbsp; 🥇 **6th of 92 + Best Presentation**: Kibo-RPC 2025 (JAXA) &nbsp;·&nbsp; 🩻 **Selected exhibitor, 90 of 230+**: BRIDGE-AI Summit 2026

---

## Selected work

| Project | The problem | Result | My role |
|---|---|---|---|
| 🛡️ **[Zero Scam Shield](https://github.com/athiphat67/zero-scam-shield)**<br><sub>NITMX Fintech Bootcamp 2026</sub> | Banks can confirm *who* pressed "transfer", but not whether the reason they were given is real. Scam victims keep paying for days. | Flags **60.6%** of staged scams *before* the largest transfer at a 0.2% alert rate (rule-based baseline: 3.9%) | Team Lead · research, modelling, pitch |
| 🩻 **[BRIDGE-AI](https://github.com/athiphat67/bridge-ai-demo)**<br><sub>Chulalongkorn Medicine</sub> | A child's first knee X-ray shows the injury but not whether the leg will grow unevenly. | Growth-plate detector **mAP@0.5 0.928**; fracture classifier accuracy **0.902** vs 0.804 baseline | Tech Lead · data science, AI |
| 📈 **[Intraday Close Forecasting](https://github.com/athiphat67/thai-stock-close-forecasting)**<br><sub>CN340 · KBANK & ADVANC</sub> | Predict today's close for two SET stocks, before the market tells you. | **6.4%** / **4.1%** lower MSE than a no-change baseline over ~890 held-out days. ~40 alternative models benchmarked. | Price-regression lead |
| 🏅 **[นักขุดทอง (Gold Digger)](https://github.com/athiphat67/CN240_DATA-SCIENCE-FOR-SIGNAL-PROCESSING_PROJECT)**<br><sub>CN240 · gold signals</sub> | Small retail gold traders need to know *when* an entry is worth the spread. | **4 weeks live** with real money (78 trades) showed that our backtest had **overstated profit**: we had reused the test data, and price spreads were high | Team Lead · team of 10 |
| 🤖 **[Team SENSUAY](https://github.com/athiphat67/KiboTeamSENSUAY)**<br><sub>Kibo-RPC 2025 · Astrobee</sub> | A space robot has 5 minutes to find, identify and report items. Every second and every wrong label costs points. | **280.27 pts**, 3.1% behind 1st; **6th of 92** + Best Presentation | Team Lead · vision, route planning |

<details>
<summary><b>More detail on each project</b></summary>

#### 🛡️ Zero Scam Shield (*Trust Provenance*)
- Analyzed **185 AOC 1441 scam cases**. The 15% that used small fake payouts before escalating caused **43% of losses**. That pattern became the detection target.
- **LightGBM + TreeSHAP reason codes**, so every alert says *why*. On 1.4M simulated payments it roughly doubled a new-payee control (30.3%).
- Pre-registered the test with **48 leakage checks**. We also found a tie-handling bug that had inflated an earlier result (46.5% reported, 22.7% real) and corrected it.
- <sub>The public repo runs on a synthetic simulator only, so no real case or bank data is included.</sub>

#### 🩻 BRIDGE-AI: pediatric knee growth-plate risk
- Two-stage pipeline: YOLOv8n finds the growth plate, ResNet-18 classifies fracture. Both are served as **ONNX via OpenCV**, so no PyTorch runs in production.
- Risk scoring is transparent formulas, not a black box, so a doctor can explain a "High" result.
- Only 55 X-rays (18 fractures), with fracture recall 0.67. That limitation is reported, not hidden.

#### 📈 Intraday close forecasting (KBANK, ADVANC)
- Huber regression (morning close) and HistGradientBoosting (official close) built on overnight futures and closing-auction signals.
- Selection rules were fixed **before** testing. LSTM, PatchTST, CNNs, Chronos and TimesFM were all tried, and none clearly beat the simpler models.
- Deployment bundle with a self-test, a hash-pinned environment and on-time logged predictions. <sub>Licensed raw market data is withheld.</sub>

#### 🏅 Gold Digger: LambdaMART ranker + ReAct LLM agent
- Framed as **learning-to-rank** ("is this bar a good entry?") rather than price prediction.
- Two independent engines: an XGBoost ranker, and a ReAct agent with Pydantic outputs and retries across 7 LLM providers. Signals go to Discord and Telegram. A human places every trade.

#### 🤖 Team SENSUAY: Kibo-RPC 2025
- OpenCV pipeline (undistortion → ArUco pose → homography) feeding a YOLOv8n model trained on 2,500 labelled images and exported to TFLite to run on the robot.

</details>

<sub>Course projects (CN230 / CN240 / CN332 / CN340) are team coursework at the Department of Computer Engineering, Thammasat University. Also built: [Purrfect Stay](https://github.com/athiphat67/CN230-Group-Project) (PostgreSQL schema design, raw SQL, Flask) and [BaanHao](https://github.com/theepop66/CN332-group-project) (OO design, LINE chatbot with RAG).</sub>

---

## Toolbox

| | |
|---|---|
| **ML & vision** | PyTorch · scikit-learn · XGBoost · LightGBM · SHAP · YOLOv8 · OpenCV · TensorFlow Lite · ONNX |
| **Time series** | Walk-forward validation · bootstrap CIs · LSTM · PatchTST · Chronos · TimesFM |
| **LLM agents** | ReAct · Pydantic structured output · Gemini / OpenAI APIs · OpenRouter · FinBERT |
| **Data & backend** | Python (pandas, NumPy) · SQL · PostgreSQL / Supabase · FastAPI · Flask |
| **Ship it** | Docker · React · Git · Android (Java) |
