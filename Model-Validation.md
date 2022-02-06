1. TP: The predicted result is positive and it's true
2. FN: The predicted result is negative and it's false(Type I error)
3. FP: The predicted result is positive and it's false(Type II error)
4. TN: The predicted result is negative and it's true


***

### Classification Accuracy
> (TP + TN)/(TP + TN + FP + FN)

### Precision(预测成功的正例占所有预测正例的比例）
> TP/(TP + FP)

### Recall(预测成功的正例占所有实际正例的比例）
> TP(TP + FN)

### F1 measure(harmonic mean of Precision and Recall)
> 2/(1/Precision + 1/Recall)

### ROC
> For every given threshold θ, we get a True Positive Rate and a False Positive Rate. Then we have a ROC curve as θ increases from 0 to 1.
* ROC can be broken down into sensitivity and specificity.
* Sensitivity is the true positive rate(i.e. recall).
* Specificity is the true negative rate(TN/(FP + TN) = 1 - false positive rate)
* The x-axis of ROC plot is False Positive Rate, and the y-axis is True Positive Rate
### ROC Curve and AUC
```
from sklearn.metrics import roc_curve, auc
fpr, tpr, thresholds = roc_curve(testY, lr.predict_proba(testX_std)[:,1])
roc_auc = auc(fpr, tpr)
plt.plot(fpr, tpr, marker = 'o', label = 'AUC = %0.3f' % roc_auc)
plt.legend(loc = 'best')
plt.xlim([0.0, 1.0])
plt.ylim([0.0, 1.0])
plt.xlabel('False Positive Rate')
plt.ylabel('True Positive Rate')
plt.show()
```

### AUC
* AUC is the area under ROC
* If AUC = 0.5, it means that the model is almost as same as random guessing
* AUC can be calculated by trapezoid method(梯形法)