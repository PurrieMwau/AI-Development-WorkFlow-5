Part 1: Short Answer Questions (30 points)
1. Problem Definition (6 pts)
AI Problem: Predicting employee turnover within 6 months.

Objectives (3):

Identify employees at high risk of leaving.

Improve retention strategies.

Reduce hiring and onboarding costs.

Stakeholders (2):

HR department.

Employees.

KPI (1):

Reduction in voluntary turnover rate over 12 months.

2. Data Collection & Preprocessing (8 pts)
Data Sources (2):

HR information system (tenure, salary, performance).

Employee engagement surveys.

Potential Bias (1):

Historical discrimination (e.g., unequal promotions) may cause the model to unfairly predict higher turnover for certain demographic groups.

Preprocessing Steps (3):

Impute missing values.

Encode categorical variables.

Normalize numerical features.

3. Model Development (8 pts)
Model Choice: Gradient Boosted Trees (e.g., XGBoost). Justification: Handles mixed data types, captures nonlinear patterns, provides interpretability.

Data Split:

70% training

15% validation

15% test

Hyperparameters to Tune (2):

Number of trees — controls model complexity.

Maximum depth — prevents overfitting.

4. Evaluation & Deployment (8 pts)
Evaluation Metrics (2):

ROC-AUC — measures ranking ability on imbalanced data.

F1-score — balances precision and recall.

Concept Drift:

When relationships between features and target change over time.

Monitor by tracking performance metrics and feature distribution shifts.

Deployment Challenge:

Scalability when serving predictions in real time.

Part 2: Case Study Application (40 points)
Problem Scope (5 pts)
Problem: Predict 30‑day hospital readmission risk.

Objectives:

Identify high-risk patients.

Reduce avoidable readmissions.

Lower hospital costs and penalties.

Stakeholders:

Patients, clinicians, hospital administrators.

Data Strategy (10 pts)
Data Sources:
Electronic Health Records (diagnoses, labs, vitals, medications).

Demographics and social determinants.

Discharge summaries and follow-up scheduling data.

Ethical Concerns (2):
Patient privacy and confidentiality.

Algorithmic bias affecting vulnerable groups.

Preprocessing Pipeline:
Clean and merge EHR data; handle missing labs.

Feature engineering:

Number of prior admissions

Comorbidity index

Length of stay

Follow-up appointment indicator

Aggregated lab features

Encode categorical variables; scale numerical features; create binary target label.

Model Development (10 pts)
Model Choice:
Gradient Boosted Trees (XGBoost). Reason: Strong performance on tabular clinical data, interpretable, handles missing values.

Confusion Matrix (Hypothetical):
Actual +	Actual –
Predicted +	120 (TP)	130 (FP)
Predicted –	80 (FN)	670 (TN)

Precision:

120/(120 + 130) = 0.48

Recall:

120/(120 + 80) = 0.60


Deployment (10 pts)
Integration Steps:
Package model as an internal service/API.

Connect to EHR to pull patient data at discharge.

Display risk scores in clinician dashboards.

Trigger interventions for high-risk patients.

Monitor performance and update regularly.

Regulatory Compliance:
Encrypt data, enforce access controls, use de-identified data for training, maintain audit logs, follow HIPAA privacy and security rules.

Optimization (5 pts)
Method to Reduce Overfitting:

Use cross-validation with regularization and early stopping.

Part 3: Critical Thinking (20 points)
Ethics & Bias (10 pts)
Impact of Biased Data:

Certain groups may be incorrectly labeled high or low risk, leading to unequal care, missed interventions, and worsened health disparities.

Mitigation Strategy:

Evaluate model fairness across demographic groups and apply rebalancing or fairness constraints.

Trade-offs (10 pts)
Interpretability vs Accuracy:

Highly accurate models (e.g., deep learning) may be too opaque for clinical use.

More interpretable models build trust and support clinical decision-making even if slightly less accurate.

Limited Computational Resources:

Hospital may need simpler models (logistic regression, small tree ensembles) that are faster to train and deploy.

✅ Part 4: Reflection & Workflow Diagram (10 points)
Reflection (5 pts)
Most Challenging Part:

Data preprocessing due to messy, inconsistent EHR data.

Improvement with More Resources:

More clinician collaboration, better data pipelines, deeper fairness analysis.

Workflow Diagram (5 pts)
AI Development Workflow 

1.Business Understanding

2.Data Understanding

3.Data Preparation

4.Modeling

5.Evaluation

6.Deployment

7.Monitoring & Maintenance

