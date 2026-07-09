In Part 2, I built a KNN model to predict customer churn for a telecommunications company. The dataset contained 7,043 customers and 21 original columns. After preprocessing, the dataset had 31 columns because categorical variables were converted into numeric columns using one-hot encoding.

The target variable was Churn, where 0 means the customer did not churn and 1 means the customer churned. The dataset was imbalanced, with 5,174 customers who did not churn and 1,869 customers who churned.

After testing different K values, K=9 and K=15 achieved the highest accuracy, both with 78.85%. However, K=9 had better recall than K=15, so K=9 is the better option for this business problem. Recall is important because the company wants to identify customers who are likely to leave.

The model performs reasonably well, but the recall is still low. This means the model misses many actual churners. For this reason, the model could be used as an early screening tool, but not as the only decision-making tool.

My recommendation is that the company use churn predictions to identify at-risk customers and offer retention actions such as discounts, improved support, contract reviews, or personalized offers. Future improvements should include feature scaling, testing other algorithms, and focusing on improving recall.