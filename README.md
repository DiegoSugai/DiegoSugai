# Hi, I'm Diego Spagnuolo Sugai 

**Computer Science graduate (Mackenzie, 2026) · Data & Applied AI** · São Paulo, Brazil

I work where data meets AI: building and evaluating ML/NLP systems, data pipelines on AWS, and AI agents that automate real business processes. I like finding the root cause of a problem, reporting results honestly (including when they are not significant), and explaining them clearly to non-technical people.

[![LinkedIn](https://img.shields.io/badge/LinkedIn-diegossugai-0A66C2?logo=linkedin&logoColor=white)](https://linkedin.com/in/diegossugai)
[![Email](https://img.shields.io/badge/Email-diegossugai@gmail.com-D14836?logo=gmail&logoColor=white)](mailto:diegossugai@gmail.com)

---

## 🔭 Featured projects

### 🕵️ Fraud Detection
Classifier trained on 523K labeled transactions (3.9% fraud) to flag 44K unlabeled ones.
- Ranked 15 features by PR-AUC; found a **pattern shift in December** (fraud 3.7% → 5.4%) and handled it with temporal validation and a 30-day-half-life recency weight.
- Compared 6 setups: Gradient Boosting with recency weight reached **PR-AUC 0.70** vs 0.36 for logistic regression.
- Cutoff by F1 (0.24): **77% recall, 57% precision**; limits of the approach documented.
- `Python` `pandas` `scikit-learn` `Jupyter` → **[repo](#)**

### 🚗 Mão na Roda — AI vehicle fault diagnosis (capstone)
Hybrid 4-layer system (rules → fine-tuned BERTimbau → validated answers → RAG + Claude Haiku 4.5) that diagnoses faults from free-text reports in Brazilian Portuguese.
- Custom dataset of **3,041 reports**; leakage-free grouped split (a plain split inflated F1 to 0.94–0.95; honest result **macro-F1 0.868**).
- Compared 4 models + TF-IDF baseline with bootstrap CIs (no significant difference, reported as such).
- Ablation with 2 LLM judges: RAG raised the mean answer score **1.17 → 1.77** (p = 0.003).
- `Python` `Hugging Face` `ChromaDB` `bge-m3` `Flask` → **[repo](https://github.com/maonarodagente/TCCAI)**

### ☁️ AWS data pipeline (Airflow · ECS · S3)
Scheduled ingestion (2 DAGs, 3× per day) from a ticketing API into S3 for customer analysis; stabilized a memory-constrained host and traced recurring failures to a Polars schema-inference bug.
- `Airflow` `AWS EC2/ECS/S3` `Python` `Linux` → *(private client work — architecture notes available on request)*

### 📊 Clinic dashboards (Power BI)
Academic project: 2-table model, DAX measures (cancellation rate, average price per procedure) and 2 dashboards over 950 appointments and 1,853 procedures.
- `Power BI` `DAX` `Power Query` → **[repo](#)**

---

## 💼 Experience
- **Oracle** — ERP & SCM Consulting Intern (GenO program): AI agents with Fusion AI Agent Studio consuming REST APIs, SQL data validation, WMS/Inventory setup validation (Bimbo rollout).
- **Atvos** — Procurement Intern: supplier scorecard for 8 units (3 data sources); Power Automate flow that removed manual work on ~100 purchase orders/month.

## 🛠️ Stack
![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-Oracle-F80000?logo=oracle&logoColor=white)
![pandas](https://img.shields.io/badge/pandas-150458?logo=pandas&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?logo=scikitlearn&logoColor=white)
![Hugging Face](https://img.shields.io/badge/Hugging%20Face-FFD21E?logo=huggingface&logoColor=black)
![Airflow](https://img.shields.io/badge/Airflow-017CEE?logo=apacheairflow&logoColor=white)
![AWS](https://img.shields.io/badge/AWS-EC2%20·%20ECS%20·%20S3-FF9900?logo=amazonwebservices&logoColor=white)
![Power BI](https://img.shields.io/badge/Power%20BI-F2C811?logo=powerbi&logoColor=black)
![Git](https://img.shields.io/badge/Git-F05032?logo=git&logoColor=white)

**Also:** RAG · LLM APIs · prompt engineering · Power Automate · REST APIs · Excel · R (basics)

## 🏅 Certifications
Oracle AI Database SQL Certified Associate · Oracle Fusion AI Agent Studio Foundations · Oracle Fusion Cloud ERP & SCM Process Essentials · Oracle WMS Cloud & Inventory Cloud 2025 Implementation Professional · Google — Create Your First Gemini Enterprise Application · Kaggle — Data Cleaning · CSCMP Supply Chain Foundations

## 🌱 Currently learning
Databricks · AWS Cloud Practitioner · PL/SQL · Power BI (deeper)

---
*Open to Data Analyst, Data Scientist and Applied AI roles — feel free to reach out.*
