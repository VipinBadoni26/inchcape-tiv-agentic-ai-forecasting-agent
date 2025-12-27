# Inchcape Agentic AI Forecasting Prototype

## 📌 Project Overview
This project involves the development of an **Agentic AI forecasting solution** for Inchcape, a global automotive distributor. The goal is to predict new vehicle sales volumes (Total Industry Volume - TIV) across distinct national markets (e.g., Chile, Peru). The solution is designed to be scalable, adaptable to different data structures, and highly interpretable to support strategic investment and operational decisions.

## 🚀 Problem Statement
Inchcape operates in ~40 markets and requires accurate short- and medium-term forecasts to guide its strategy of tripling market share. Existing models needed a prototype challenger that:
* Adapts easily to different regions (handling diverse data formats like "wide" vs. "long").
* Incorporates real-world dynamics like seasonality, GDP, and Copper prices.
* Provides clear, explainable results for non-technical stakeholders.

## 🛠️ Approach & Architecture
We implemented a **Multi-Agent System** using the **CrewAI** framework. The pipeline mimics a human data science team, where specific agents handle distinct parts of the workflow:

1.  **Data Engineering Agent**: 
    * Ingests raw Excel files (Sales, EV data, Economic indicators).
    * Standardizes dates and reshapes data.
    * Performs feature engineering (Lags, VIF filtering).
2.  **Forecasting Specialist Agent**: 
    * Runs **SARIMAX** (Statistical Baseline).
    * Runs **TimeGPT** (Foundation Model via Nixtla).
    * Runs **PatchTSMixer** (Deep Learning Transformer).
3.  **Visualizer Agent**: 
    * Once the best model is picked, this agent generates the forecast plots and trend visualizations.
4.  **Lead Analyst Agent**: 
    * Compares models using **WMAPE** (Weighted Mean Absolute Percentage Error).
    * Selects the best-performing model for the specific market.
5.  **Executive Reporter Agent**: 
    * Generates a text-based executive summary highlighting key drivers and the 2026 outlook.

## 🧰 Key Techniques & Stack
* **Python**: Core programming language.
* **CrewAI**: For orchestrating the autonomous agent workflow.
* **Streamlit**: For the user-facing interactive dashboard.
* **Nixtla (TimeGPT)**: For utilizing Generative AI in time-series forecasting.
* **HuggingFace (PatchTSMixer)**: For implementing state-of-the-art Transformer models.
* **Pmdarima**: For automated statistical ARIMA modeling.
* **Scikit-Learn**: For feature selection (Mutual Information) and preprocessing.

## 📊 Outcome
The prototype successfully automates the forecasting process. Key outputs include:
* **Visual Plots**: Historical data vs. Forecasts for 2025-2026.
* **Metrics Report**: A CSV comparing MAE, RMSE, and WMAPE across all models.
* **Executive Report**: A downloadable DOCX file summarizing the strategic outlook.
* **Explainability**: A breakdown of the top economic drivers (e.g., Copper Price, Unemployment) influencing sales.

## 🔧 How to Run
1.  **Install Dependencies**:
    ```bash
    pip install streamlit crewai nixtla pmdarima transformers torch
    ```
2.  **Set API Keys**:
    Ensure `OPENAI_API_KEY` (for agents) and `NIXTLA_API_KEY` (for TimeGPT) are set in your environment.
3.  **Run the App**:
    ```bash
    streamlit run app.py
    ```

---
**Prepared for Inchcape Global Technology, Data & AI Team**