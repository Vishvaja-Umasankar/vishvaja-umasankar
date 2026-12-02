<h1 align="center">Hi 👋, I'm Vishvaja Umasankar</h1>

<h3 align="center">Software Developer | Artificial Intelligence | Machine Learning | Data Science</h3>

<p align="center">
  Software developer with 4 years of enterprise experience in backend systems, REST APIs, databases and Python automation, now building AI, machine learning and LLM applications. Pursuing a Master's in Artificial Intelligence Design and Development at Seneca Polytechnic, Canada.
</p>

<p align="center">
  <a href="https://github.com/vishvaja-umasankar">GitHub</a> |
  <a href="https://www.linkedin.com/in/vishvaja-umasankar-52933a180/">LinkedIn</a>
</p>

---

## 👨‍💻 About Me

I combine software engineering with artificial intelligence. I build AI, machine learning and LLM applications that go from raw data to a working, evaluated demo, backed by four years of enterprise experience in backend development, REST APIs, database optimization, automation and CI/CD.

Through my graduate studies and practical projects, I am expanding my expertise in Python, data analytics, machine learning, and AI-driven problem-solving.

I am interested in opportunities where software engineering, data processing, and artificial intelligence come together to solve real-world business problems.

- 🎓 Pursuing a Master's in Artificial Intelligence Design and Development at Seneca Polytechnic.
- 💼 Bringing four years of enterprise software development experience: backend systems, APIs, databases, automation and CI/CD.
- 🤖 Building end-to-end machine learning and LLM projects: data collection, modelling, evaluation and a working demo.
- 📊 Careful about evaluation: time-based splits, leakage checks, honest baselines and fairness checks.
- 🌱 Continuously learning about AI systems, data workflows, and responsible AI.
- 🎯 Looking for AI, machine learning, data science and AI-focused software engineering roles.

---

## 🚀 Featured Projects

### 🤖 LLM-Powered Project Copilot: Predict Jira Delays and Auto-Draft Status Reports
An end-to-end AI project: a machine-learning classifier flags Jira tasks likely to be delayed, and a **local LLM (Llama 3.1 8B via Ollama)** drafts the weekly status report, shown in a **Streamlit** dashboard.

- Collected **10,579 resolved tickets** from the Apache public Jira REST API (Kafka, Flink, Cassandra) and cleaned them to 10,472.
- Defined "delayed" per issue type from training data only, used a **time-based train/test split**, and excluded comments, history and assignees to prevent **data leakage**.
- Compared a baseline, logistic regression and random forest on **F1, recall and PR-AUC** (the baseline had the highest accuracy and caught almost no delays). Checked fairness across issue types and documented the weak spots.
- Added **LLM safeguards**: fixed report format, ticket-key citations and an automatic check for invented tickets (0 found). Estimated about **25 minutes saved per report**.

**Technologies:** Python, pandas, scikit-learn, TF-IDF, Streamlit, Ollama, Llama 3.1, Jira REST API

**Repository:** [LLM-Powered-Project-Copilot](https://github.com/Vishvaja-Umasankar/LLM-Powered-Project-Copilot)

### 🏥 Hospital Length of Stay Prediction
An end-to-end data science and machine learning project on **100,000 hospital admissions**: predict how long a patient will stay and flag likely overstays at admission.

- **CatBoost regression** for length of stay (test R² 0.97, MAE 0.28 days) and a **LightGBM classifier** for 6+ day overstays (test recall 0.99, ROC-AUC 0.996).
- Validated and cleaned the data, **detected target leakage**, tuned on train only, picked the decision threshold on validation and scored the test set once.
- Compared 5 regression models and 4 tuned classifiers and tested class-imbalance methods (class weights, oversampling, SMOTE-NC).
- Explained predictions with **SHAP** and estimated the business value (beds freed) under stated assumptions.

**Technologies:** Python, pandas, scikit-learn, CatBoost, LightGBM, XGBoost, SHAP, imbalanced-learn

**Repository:** [Hospital_length_of-stay](https://github.com/Vishvaja-Umasankar/Hospital_length_of-stay)

### 🚗 Used Vehicle Price Prediction and Sale Classification
Two supervised-learning tasks on used-vehicle data: **regression** to predict selling price and **classification** to predict whether a vehicle sells within its listing deadline.

- Cleaned inconsistent categories, missing values and invalid records, then built preprocessing for numerical and categorical features.
- Compared regression models with **MAE, RMSE and R²** and evaluated classifiers with appropriate classification metrics.

**Technologies:** Python, pandas, scikit-learn, seaborn, Jupyter Notebook

**Repository:** [used-vehicle-ml-prediction](https://github.com/Vishvaja-Umasankar/used-vehicle-ml-prediction)

### 🚧 In Progress: Toronto 311 Service Requests, Resolution-Time Prediction
An end-to-end data pipeline and ML project on Toronto 311 data: SQL storage, data-quality checks, EDA, a model, and an API packaged with Docker.

**Repository:** [toronto-311-project](https://github.com/Vishvaja-Umasankar/toronto-311-project)

---

## 🛠️ Technical Skills

### Programming Languages
<p>
  <img src="https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white" alt="Python"/>
  <img src="https://img.shields.io/badge/PHP-777BB4?style=flat&logo=php&logoColor=white" alt="PHP"/>
  <img src="https://img.shields.io/badge/SQL-4479A1?style=flat&logo=mysql&logoColor=white" alt="SQL"/>
  <img src="https://img.shields.io/badge/JavaScript-F7DF1E?style=flat&logo=javascript&logoColor=black" alt="JavaScript"/>
</p>

### Software Development and APIs
<p>
  <img src="https://img.shields.io/badge/Laravel-FF2D20?style=flat&logo=laravel&logoColor=white" alt="Laravel"/>
  <img src="https://img.shields.io/badge/Symfony-000000?style=flat&logo=symfony&logoColor=white" alt="Symfony"/>
  <img src="https://img.shields.io/badge/REST_APIs-02569B?style=flat" alt="REST APIs"/>
  <img src="https://img.shields.io/badge/FastAPI-009688?style=flat&logo=fastapi&logoColor=white" alt="FastAPI"/>
  <img src="https://img.shields.io/badge/Postman-FF6C37?style=flat&logo=postman&logoColor=white" alt="Postman"/>
</p>

### Data Science and Machine Learning
<p>
  <img src="https://img.shields.io/badge/pandas-150458?style=flat&logo=pandas&logoColor=white" alt="pandas"/>
  <img src="https://img.shields.io/badge/NumPy-013243?style=flat&logo=numpy&logoColor=white" alt="NumPy"/>
  <img src="https://img.shields.io/badge/scikit--learn-F7931E?style=flat&logo=scikitlearn&logoColor=white" alt="scikit-learn"/>
  <img src="https://img.shields.io/badge/Jupyter-F37626?style=flat&logo=jupyter&logoColor=white" alt="Jupyter"/>
  <img src="https://img.shields.io/badge/CatBoost-FFCC00?style=flat&logoColor=black" alt="CatBoost"/>
  <img src="https://img.shields.io/badge/LightGBM-02569B?style=flat" alt="LightGBM"/>
  <img src="https://img.shields.io/badge/XGBoost-337AB7?style=flat" alt="XGBoost"/>
  <img src="https://img.shields.io/badge/SHAP-6A1B9A?style=flat" alt="SHAP"/>
</p>

- Data cleaning and preprocessing
- Exploratory data analysis (EDA)
- Feature engineering and feature preparation
- Supervised learning
- Regression and classification
- Model selection and performance comparison
- Hyperparameter tuning concepts
- Imbalanced-class evaluation (class weights, oversampling, SMOTE-NC, threshold tuning)
- Model explainability with SHAP and per-ticket risk reasons
- Leakage control and time-based validation
- Fairness and error analysis across groups
- Data visualization
- Model evaluation using MAE, RMSE, R², accuracy, precision, recall, F1-score, and confusion matrices

### LLM and AI Applications
<p>
  <img src="https://img.shields.io/badge/Ollama-000000?style=flat" alt="Ollama"/>
  <img src="https://img.shields.io/badge/Llama_3.1-0467DF?style=flat&logo=meta&logoColor=white" alt="Llama 3.1"/>
  <img src="https://img.shields.io/badge/Streamlit-FF4B4B?style=flat&logo=streamlit&logoColor=white" alt="Streamlit"/>
  <img src="https://img.shields.io/badge/Jira-0052CC?style=flat&logo=jira&logoColor=white" alt="Jira"/>
</p>

- Local LLM integration, prompt design and hallucination safeguards (fixed formats, citations, automated checks)
- Text features with TF-IDF
- Turning model outputs into dashboards and reports people can act on

### Databases
<p>
  <img src="https://img.shields.io/badge/MySQL-4479A1?style=flat&logo=mysql&logoColor=white" alt="MySQL"/>
</p>

- SQL queries
- Database design and management
- Query optimization
- Indexing and stored procedures

### Development Tools
<p>
  <img src="https://img.shields.io/badge/Git-F05032?style=flat&logo=git&logoColor=white" alt="Git"/>
  <img src="https://img.shields.io/badge/GitHub-181717?style=flat&logo=github&logoColor=white" alt="GitHub"/>
  <img src="https://img.shields.io/badge/Google_Colab-F9AB00?style=flat&logo=googlecolab&logoColor=black" alt="Google Colab"/>
  <img src="https://img.shields.io/badge/VS_Code-007ACC?style=flat&logo=visualstudiocode&logoColor=white" alt="Visual Studio Code"/>
</p>

---

## 🎓 Learning Through My AI Program

My graduate program is helping me develop knowledge and practical experience across the AI development lifecycle.

| Learning Area | Concepts and Skills |
|---|---|
| Mathematical Foundations | Linear algebra, statistics, probability, and mathematical methods for machine learning |
| Data Science | Data preparation, data quality, exploratory analysis, and data visualization |
| Machine Learning | Supervised and unsupervised learning, regression, classification, and model selection |
| Model Optimization | Hyperparameter tuning, overfitting, underfitting, bias–variance trade-offs, and evaluation |
| Deep Learning | Neural networks and foundational deep learning concepts |
| Natural Language Processing | Language processing and generative AI concepts |
| Computer Vision | Foundational methods for image analysis and visual data |
| Responsible AI | Bias, fairness, privacy, explainability, and ethical considerations |
| AI Project Management | Project planning, resource allocation, stakeholder communication, risk management, and business value |
| AI Lifecycle | Understanding requirements, preparing data, developing models, evaluating results, and considering deployment and monitoring |

These are areas of academic learning and continued development. My projects demonstrate selected concepts that I have applied in practice.

---

## 💼 Professional Experience

Four years at Tata Consultancy Services as a software developer for enterprise clients, building web applications, APIs, automation and data-driven tools:

- Built **Python automation** that cut virtual-desktop provisioning time from 60 to 10 minutes per request (**83% faster**) and reduced manual follow-ups by 30%.
- Developed **PHP web applications** (Laravel, Symfony) and **dashboards that forecast product demand from historical sales data**, helping business teams plan production and inventory.
- Optimized database performance: queries, indexes and stored procedures (up to **40% faster**), and Azure database components (**25% faster** queries).
- Built and maintained Azure-hosted **REST APIs** for reliable request processing.
- Delivered through CI/CD and containers: GitHub Actions, Docker, Kubernetes and OpenShift.
- Worked with stakeholders to turn business requirements into practical technical solutions.

---

## 📚 Current Focus

- Strengthening Python and SQL skills for data-focused roles.
- Building reproducible machine learning and LLM projects, from data pipeline to demo.
- Improving data preparation and data quality workflows.
- Going deeper on model evaluation, explainability and responsible AI.
- Taking the Toronto 311 project through SQL, an API and Docker.
- Connecting production engineering experience with data engineering and AI applications.

---

## 🤝 Connect With Me

I am interested in connecting with professionals, collaborating on meaningful projects, and exploring opportunities in machine learning, data science, AI engineering and data engineering.

<p>
  <a href="https://github.com/vishvaja-umasankar">
    <img src="https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white" alt="GitHub"/>
  </a>
  <a href="https://www.linkedin.com/in/vishvaja-umasankar-52933a180/">
    <img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"/>
  </a>
</p>
