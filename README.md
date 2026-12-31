Bank Marketing Campaign Analysis: Term Deposit Subscription Prediction


Executive Summary & Business Objective

Retail banking outbound telemarketing campaigns face high operational costs and low conversion rates (~11.3% subscription rate). The goal of this project is to build and compare classification models—Logistic Regression, Decision Trees, K-Nearest Neighbors (KNN), and Support Vector Machines (SVM)—to predict whether a client will subscribe to a long-term deposit (y = 'yes') prior to placing a call, enabling marketing teams to prioritize high-propensity leads and reduce customer call fatigue.
• Full Analysis & Code: View Jupyter Notebook

Key Findings & Model Comparison

Because the dataset (bank-additional-full.csv, 41,188 records across 17 Portuguese banking campaigns) is heavily imbalanced (~88.7% "no" vs. ~11.3% "yes"), raw accuracy alone is misleading. Models were evaluated using ROC-AUC alongside F1-score, Accuracy, and Training Time, while excluding duration to prevent data leakage:

Model	Best Hyperparameters	Test Accuracy	Test F1	Test ROC-AUC	Key Takeaway
Logistic Regression
	C=1.0, class_weight='balanced'	~0.83	~0.46	0.8044	Best overall model: highest ROC-AUC, sub-second training, and clear coefficient interpretability
Decision Tree
	max_depth=5, class_weight='balanced'	~0.84	~0.47	0.7936	Strong runner-up with transparent if-then business rules
SVM (RBF Kernel)
	C=1.0, kernel='rbf', class_weight='balanced'	~0.85	~0.48	0.7866	Competitive performance, but significantly slower training time on >30k rows
KNN
	n_neighbors=21, weights='distance'	~0.89	~0.37	0.7601	High raw accuracy driven by majority "no" class; lowest discrimination (ROC-AUC)

Key Findings & Model ComparisonExport to Sheets

Actionable Recommendations & Next Steps

1. Deploy Logistic Regression for Lead Scoring: Rank outbound call lists by predicted subscription probability to focus agent capacity on top-decile prospects.
2. Prioritize Warm & Macro-Favorable Segments: Target clients with prior campaign success (poutcome = 'success') and time outreach during favorable interest-rate windows (euribor3m).
3. Cap Repeat Calls: Limit excessive follow-up calls within a single campaign (campaign count) to prevent customer fatigue and improve ROI.
4. Next Steps: Partner with finance/marketing teams to calibrate the classification probability threshold based on call cost vs. deposit revenue, and test tree-based ensembles (Random Forest, Gradient Boosting).

Repository Structure

├── README.md                        # Project overview, findings, and notebook link
├── bank_marketing_analysis.ipynb    # Completed CRISP-DM Jupyter Notebook with EDA, modeling, and plots
└── data/
    └── bank-additional-full.csv     # UCI Bank Marketing dataset

