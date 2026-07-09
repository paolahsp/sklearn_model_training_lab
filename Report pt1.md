In Part 1, I trained a K-Nearest Neighbors classifier using the breast cancer dataset from sklearn. The workflow included loading the dataset, exploring the data, checking for missing values, splitting the data into training and test sets, training the KNN model, making predictions, and evaluating the results.

The model achieved 91.23% test accuracy with K=5. The confusion matrix showed that the model correctly predicted 38 malignant cases and 66 benign cases. It incorrectly classified 4 malignant tumors as benign and 6 benign tumors as malignant.

After testing different K values, the best performance came from higher K values such as K=9 and K=11, with accuracy close to 93.86%. This shows that changing the number of neighbors can affect model performance.

Overall, the model performed well, but in a medical context, false negatives are especially important because missing a malignant tumor could have serious consequences.