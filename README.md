# Varun Gupta

**MSc Artificial Intelligence** (University of East London, Distinction, 2026) · London, UK

I build AI and machine-learning systems that are tested, explained and honest about their limits. My focus is applied ML and data work in finance: risk modelling, retrieval-augmented question answering and forecasting.

**Looking for:** AI Engineer, ML Engineer, Data Scientist and Software Engineer roles in the UK (open to relocating anywhere in the UK, and to Europe). I hold a UK Graduate visa valid until 1 October 2028.

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Varun_Gupta-0A66C2?logo=linkedin&logoColor=white)](https://www.linkedin.com/in/varun-gupta-6311202a7/)
[![GitHub](https://img.shields.io/badge/GitHub-Varungupta2003-181717?logo=github&logoColor=white)](https://github.com/Varungupta2003)
[![Portfolio](https://img.shields.io/badge/Portfolio-varungupta2003.github.io-4B5563)](https://varungupta2003.github.io)
[![LeetCode](https://img.shields.io/badge/LeetCode-Varungupta2003-FFA116?logo=leetcode&logoColor=white)](https://leetcode.com/u/Varungupta2003/)
[![Email](https://img.shields.io/badge/Email-varungupta.ml@gmail.com-EA4335?logo=gmail&logoColor=white)](mailto:varungupta.ml@gmail.com)

---

## Featured projects

### [UK Bank Stress Test](https://github.com/Varungupta2003/uk-bank-stress-test) · [live demo](https://uk-bank-stress-test.streamlit.app)
Applies the Bank of England 2025 stress scenario to Barclays, HSBC, Lloyds and NatWest using public reports. In my model each bank's CET1 ratio falls by 1.3 to 1.6 points and none drops below 12.4%. The Bank's own test shows falls of 2.5 to 4.7 points, so my model understates the stress: it spreads losses over five years (12-13% in year 1 against 52%) and leaves out trading losses. Assumptions were fixed before the Bank's results were opened. Includes tests and a two-page risk briefing.
`Python` `pandas` `Streamlit` `pytest` `GitHub Actions`

### [Financial Filings Analyst Agent](https://github.com/Varungupta2003/financial-filings-agent)
An agent that answers questions over 2,267 pages of six bank annual reports, with page-level citations and human approval before a report is exported. Fusing BM25 with dense search raised retrieval hit@5 from 0.53 to 0.71 on 66 hand-checked questions. A LoRA fine-tune of Qwen2.5-1.5B raised cited answers from 5% to 97%, while numeric accuracy fell from 0.67 to 0.59; both results are reported.
`Python` `RAG` `FAISS` `LoRA` `FastAPI` `Docker` `CI`

### [Retail Demand Forecasting](https://github.com/Varungupta2003/retail-demand-forecast)
Weekly forecasts on M5 Walmart data with SQL feature engineering on Postgres and LightGBM. WAPE fell from 0.527 to 0.344 (35% lower) against a same-week-last-year baseline, on 1,000 series over 24 held-out weeks.
`Python` `SQL` `Postgres` `LightGBM` `FastAPI` `Streamlit` `Docker` `CI`

### [Market Risk Engine](https://github.com/Varungupta2003/market-risk-engine)
One-day 99% VaR and expected shortfall (historical, parametric and Monte Carlo) with rolling backtests, and GARCH against LightGBM volatility forecasts.
`Python` `Jupyter` `GARCH` `LightGBM`

### [RAG Document Assistant](https://github.com/Varungupta2003/rag-document-assistant) · [live demo](https://rag-document-assistant-8zgpjczxjkycapgpftb3zm.streamlit.app/)
Upload a PDF, ask questions and get answers grounded in the document, with the source chunks shown. Built without LangChain.
`Python` `FAISS` `sentence-transformers` `Groq` `Streamlit`

### [Fake Review Detection](https://github.com/Varungupta2003/fake-review-detection)
Stylometric baseline against fine-tuned BERT and a hybrid model on the Ott et al. corpus, compared with McNemar tests and explained with SHAP.
`Python` `BERT` `SHAP` `scikit-learn`

---

## Skills

| Area | Tools |
|------|-------|
| Languages | Python, SQL |
| Machine learning | scikit-learn, PyTorch, LightGBM, NLP (TF-IDF, BERT) |
| LLM systems | RAG (FAISS, sentence-transformers), LLM agents, prompt engineering |
| Engineering | FastAPI, Docker, Git and GitHub, pytest, GitHub Actions |
| Data and apps | Postgres, Streamlit, PySpark |

## Certifications

AWS Introduction to Machine Learning · AWS Machine Learning Terminology and Process · Databricks Accredited Generative AI Fundamentals · MATLAB Machine Learning Onramp

---

## More projects

| Project | What it is |
|---------|-----------|
| [AI Code Reviewer](https://github.com/Varungupta2003/AI-CODE-REVIEWER) | Multi-agent code review with structured JSON outputs |
| [Bias Review Agent](https://github.com/Varungupta2003/BIAS-REVIEW-AGENT) | Flags framing risk and bias in text with multi-agent LLM reasoning |
| [Customer Ticket Classifier](https://github.com/Varungupta2003/CUSTOMER-TICKET-CLASSIFIER) | TF-IDF and logistic regression with a Streamlit dashboard |
| [Credit Card Fraud Detection](https://github.com/Varungupta2003/CREDIT-CARD-FRAUD-DETECTION) | Fraud detection on 284,807 transactions with imbalance handling |
| [Urban Transport Spark Benchmark](https://github.com/Varungupta2003/urban-transport-spark-benchmark) | PySpark analytics and dataset-size benchmarking |
| [Customer Churn Analysis](https://github.com/Varungupta2003/CUSTOMER-CHURN-AND-BEHAVIOUR-ANALYSIS) | Agent-based churn prediction pipeline |
| [Spam Email Detection](https://github.com/Varungupta2003/SPAM-EMAIL-DETECTION) | Multi-agent spam and phishing classifier |
| [IT Helpdesk Agent](https://github.com/Varungupta2003/IT-HELPDESK-AGENT) | Ticket classification and escalation summaries |
