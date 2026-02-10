# Elevate_Lab8
# Task 8: Decision Tree – Bank Marketing Subscription Prediction

## Objective
To build an interpretable Machine Learning model using a Decision Tree to predict whether a customer will subscribe to a term deposit based on marketing campaign data.

---

## Dataset
- **Primary:** UCI Bank Marketing Dataset  
- **File Used:** `bank.csv`

---

## Tools & Technologies
- Python  
- Scikit-learn  
- Pandas  
- Matplotlib  
- Google Colab  

---

## Workflow
1. Loaded and explored the Bank Marketing dataset.
2. Cleaned data by handling `unknown` and missing values.
3. Encoded categorical features using One-Hot Encoding.
4. Split data into training and testing sets with a fixed `random_state`.
5. Trained a Decision Tree Classifier with controlled `max_depth` to avoid overfitting.
6. Visualized the Decision Tree and saved it as an image.
7. Evaluated the model using accuracy and classification report.
8. Compared training and testing accuracy to detect overfitting.
9. Extracted decision rules to explain customer subscription behavior.

---

## Model Evaluation
- **Train Accuracy:** Compared with test accuracy to check overfitting.
- **Metrics Used:** Accuracy, Precision, Recall, F1-score.
- **Evaluation Report:** Saved as `classification_report.txt`.

---

## Key Decision Rules (Insights)
1. Customers with longer call durations are more likely to subscribe.
2. Previous campaign outcomes strongly influence subscription decisions.
3. Job type and contact history impact customer response.

---

## Files Included
- `Task_8_Decision_Tree_Bank_Marketing.ipynb` – Complete implementation
- `bank.csv` – Dataset
- `decision_tree.png` – Decision Tree visualization
- `classification_report.txt` – Model evaluation metrics
- `decision_rules.txt` – Extracted decision rules
- `key_rules.txt` – Business insights from the model

---
##output:

<img width="1521" height="415" alt="Image" src="https://github.com/user-attachments/assets/05628185-6dea-4274-86ad-9100be33b5c4" />
<img width="769" height="343" alt="Image" src="https://github.com/user-attachments/assets/c29cd5ff-dcbf-4ba9-a0cd-d117e22dd37b" />
<img width="1735" height="477" alt="Image" src="https://github.com/user-attachments/assets/27e7277c-7751-4373-bcc0-ccd272984e96" />
<img width="735" height="364" alt="Image" src="https://github.com/user-attachments/assets/a15c258a-2987-4dec-ba4d-42eacb99f587" />
<img width="703" height="362" alt="Image" src="https://github.com/user-attachments/assets/9e7e552b-ecfd-431b-aa38-44052d1a73d7" />
<img width="643" height="110" alt="Image" src="https://github.com/user-attachments/assets/1779a6c5-e2e2-49c6-a8f2-f178aa447162" />
<img width="685" height="408" alt="Image" src="https://github.com/user-attachments/assets/70f293b0-8ce8-4679-bd65-e99f567a4a34" />
<img width="716" height="408" alt="Image" src="https://github.com/user-attachments/assets/7de20979-765d-4f87-9093-ea63fe928950" />
<img width="1747" height="802" alt="Image" src="https://github.com/user-attachments/assets/e55be143-9a25-43e3-acb4-047ed56d2422" />
