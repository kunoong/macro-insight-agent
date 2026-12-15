# 📊 Macro Insight AI Agent

> AI-powered macroeconomic time-series analytics system with automated stationarity testing, SARIMAX optimization, and agent-based analytical workflows.

🔗 **Live Demo**:
https://macro-insight-agent-36u7rxpwgjksqvqbdzzugu.streamlit.app

---

# 📌 Overview

Macro Insight AI Agent is a time-series analytics system that operationalizes econometric modeling into an automated analytical workflow.

The system was designed to analyze how global macroeconomic shocks propagate into emerging used-car export markets using:

* SARIMAX statistical modeling
* automated stationarity testing
* lag optimization
* agent-based workflow orchestration

The project combines traditional econometrics with modern AI workflow systems to create a reproducible analytics pipeline.

---

# 🧑‍💻 My Role (solo project, 2026.04–05)

* Designed the LangGraph workflow: FRED API → ADF test → AIC lag search → SARIMAX → impulse response → report
* Deployed the dashboard on Streamlit Cloud
* Built on my statistics undergraduate thesis (47 countries × 85 months panel, DPCA → DTW → VAR → VARX)

---

# 🚀 Key Highlights

| Feature                | Detail                                          |
| ---------------------- | ----------------------------------------------- |
| Statistical Engine     | SARIMAX with exogenous macroeconomic variables  |
| Automated Stationarity | Dynamic ADF-test differencing loop              |
| Lag Optimization       | Automatic AIC-based AR order search             |
| Workflow Orchestration | LangGraph agent pipeline                        |
| Deployment             | Streamlit-based interactive analytics dashboard |

---

# 📈 Core Analysis Result

| Metric                   | Result                          |
| ------------------------ | ------------------------------- |
| Target Market            | Cambodia Used-Car Export Market |
| Statistical Model        | SARIMAX (3,0,0)                 |
| Key Finding              | FedRate → PC1                   |
| Coefficient              | γ = -0.1533                     |
| Statistical Significance | p < 0.05                        |

This γ comes from the app's SARIMAX (3,0,0) on a single market. My thesis used a VARX on panel data and reports a different estimate (γ = −0.2264).

---

# 🏗️ System Architecture

```text id="xfynr1"
User Request
      ↓
LangGraph Orchestrator
      ↓
┌──────────────────────────────┐
│ Stationarity Validation Node │
│ Lag Optimization Node        │
│ SARIMAX Estimation Node      │
│ Analytics Visualization Node │
└──────────────────────────────┘
      ↓
Interactive Streamlit Dashboard
```

---

# 🔬 Statistical Pipeline

## Problem

Macroeconomic time-series data frequently suffers from:

* non-stationarity
* unstable lag structures
* reproducibility issues

Manual analytical workflows are difficult to scale and maintain.

---

# ✅ Solution

Implemented an automated analytical workflow using SARIMAX + LangGraph orchestration.

---

## Pipeline Components

### ① Dynamic Stationarity Validation

Automatically performs:

* ADF testing
* iterative differencing
* stationarity verification

Supported differencing levels:

```python id="zyzgj0"
d = 0, 1, 2
```

---

### ② Lag Optimization Engine

Automatically explores:

```python id="3lmbto"
p = 1 ~ 4
```

Selection criterion:

* minimum AIC score

Benefits:

* reduced overfitting
* reproducible model selection

---

### ③ SARIMAX Estimation

Model structure:

\text{PC1}*t = c + \sum*{k=1}^{p} \phi_k \text{PC1}_{t-k} + \gamma' \mathbf{X}_t + \epsilon_t

Exogenous variables:

* FedRate
* WTI
* DXY
* SCFI

---

### ④ Agent-based Workflow Orchestration

LangGraph coordinates:

* data loading
* stationarity testing
* model estimation
* visualization generation

This architecture improves:

* modularity
* reproducibility
* analytical automation

---

# 📂 Project Structure

```bash
macro-insight-agent/
│
├── agent.py               # LangGraph 파이프라인 (앱이 실제로 쓰는 코드)
├── app.py                 # Streamlit 화면
├── sarimax_baseline.py    # 에이전트 없이 SARIMAX 만 돌리는 기준선
├── data/
│   ├── macro_indicators.xlsx
│   └── pc_scores.xlsx
├── requirements.txt
└── README.md
```

그림(`artifacts/macro_trend_final.png`)은 파이프라인이 만들어 내는 산출물이라
저장소에 없다. `app.py` 를 돌리면 생긴다.

---

# ⚡ Engineering Challenges

## Dynamic Stationarity Handling

Implemented iterative ADF-test loops to automatically resolve non-stationary macroeconomic series.

Benefits:

* improved robustness
* reduced manual preprocessing
* reproducible statistical workflow

---

## Automated Model Selection

Integrated AIC-based iterative lag search to minimize unnecessary model complexity.

---

## Streamlit Deployment Optimization

Optimized:

* dependency management
* memory usage
* build stability

to ensure reliable Streamlit Cloud deployment.

---

# 🧰 Tech Stack

## Backend & Workflow

LangGraph · Streamlit

## Econometrics & Analytics

statsmodels · SARIMAX · ADF Test

## Data Processing

Pandas · NumPy · Openpyxl

## Visualization

Matplotlib

## Language

Python 3.12+

---

# 📚 Lessons Learned

This project demonstrated that reliable analytical systems require not only statistical theory, but also:

* reproducible workflows
* automated validation
* scalable analytical pipelines
* deployment stability
* modular orchestration systems

---

# ⚠️ Limitations

* Single-market time series; statistical significance (p < 0.05) does not imply a causal effect.
* AIC-based automatic lag search can overfit short series; results should be checked with out-of-sample forecasts.

---

# 👤 Author

### Kunwoong Lee (이건웅)

Applied AI Engineer focused on:

* time-series analytics
* AI infrastructure
* statistical learning systems
* deployable analytical workflows
