## 5. Classification results

The positive class is a taxi fare **above $20**, as specified in the project proposal.

| Model | Accuracy | Precision | Recall | F1 | ROC AUC | PR AUC |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| **Logistic Regression** | **93.49%** | **0.7081** | 0.8610 | **0.7771** | **0.9613** | **0.8822** |
| Decision Tree Classification | 92.64% | 0.6609 | **0.9075** | 0.7648 | 0.7375 | 0.7342 |

| Model | True positive | True negative | False positive | False negative |
| --- | ---: | ---: | ---: | ---: |
| Logistic Regression | 6,723 | 48,668 | 2,771 | 1,085 |
| Decision Tree Classification | 7,086 | 47,803 | 3,636 | 722 |

![Decision Tree Classification confusion matrix](R4assets/ml/pawan_tree_confusion_matrix.png)

*Figure 8. Confusion matrix for Decision Tree Classification.*

![Logistic Regression confusion matrix](R4assets/ml/pawan_logistic_confusion_from_spark.png)

*Figure 9. Confusion matrix for Logistic Regression.*

![Decision Tree Classification feature importance](R4assets/ml/pawan_tree_importance.png)

*Figure 10. Classification-tree feature importance.*

**Logistic Regression** had stronger F1, precision, and AUC overall. The classification tree found a larger share of expensive rides (**90.75% recall**) but produced more false positives. Class imbalance makes these trade-offs more informative than accuracy alone.
## 8. Conclusions and limitations

Our experiments answered the original research question: **trip distance** showed the strongest association with taxi fare and dominated the regression tree's feature importance. **Pickup time** showed some differences in mean fare, while **passenger count** was much less informative in these models. **Decision Tree Regression** performed best at dollar-fare prediction (**RMSE $4.8803, R² 0.8038**). For the additional above-$20 task, **Logistic Regression** performed best overall (**93.49% accuracy, F1 0.7771, ROC AUC 0.9613**). Adding weather did not materially improve Linear Regression.

Limitations include the approximate straight-line distance (not driving distance), historical rather than current taxi data, an approximately 0.5% sample, a single chronological train/test split, and general hourly weather measurements. Feature importance and group averages indicate predictive associations, **not causation**. Testing more time periods, traffic conditions, and road distances could improve future models.
