We employed [StanfordNLP](http://nlp.stanford.edu/software/corenlp.shtml) to predict the sentiment label for both the training data and testing data. Furthermore, we also employed [nltk trainer](https://github.com/japerk/nltk-trainer) to train 5 scikit-learn machine learning models to predict the sentiment label for both the training data and testing data.

Thus, for each phrase in both training data and testing data we obtained 6 sentiment labels. We treat these 6 sentiment labels as features to do another round of classification and prediction with 3 other scikit-learn machine models

The data for the second round of classification is like this

training:
true-label, label from bernoulliNB, label from MultinomialNB, label from LogisticRegress, label from LinearSVC, label from NuSVC, label from StanfordNLP

example<br>
2, 3, 3, 1, 1, 1, 2

Testing:
label from bernoulliNB, label from MultinomialNB, label from LogisticRegress, label from LinearSVC, label from NuSVC, label from StanfordNLP

example<br>
3, 3, 1, 1, 2 

[Scripts](https://github.com/PengJiEmory/cs571/tree/master/hw3/src) to run the experiment

### Results:<br>

_Accuracy for training data and testing data_

|   |StanfordNLP|Lin. Dis. Ana|Log. Reg.|KNN|
|---|----------:|------------:|--------:|--:|
|training|72.376%|71.762%|60.550%|49.171%|
|testing |64.513%|64.195%|58.227%|45.814%|


**First round classifier training score**<br>

|   |bernoulliNB|MultinomialNB|LogisticRegress|LinearSVC|NuSVC|
|---|---|---|---|---|---|
|accuracy     |0.824000|0.828000|0.872000|0.858000|0.876000|
|neg precision|0.909091|0.910000|0.869048|0.859438|0.873016|
|neg recall   |0.720000|0.728000|0.876000|0.856000|0.880000|
|neg f-measure|0.803571|0.808889|0.872510|0.857715|0.876494|
|pos precision|0.768212|0.773333|0.875000|0.856574|0.879032|
|pos recall   |0.928000|0.928000|0.868000|0.860000|0.872000|
|pos f-measure|0.840580|0.843636|0.871486|0.858283|0.875502|

**StanfordNLP training scores**<br>

|label|0|1|2|3|4|
|-----|---|---|---|---|---|
|precision |0.62761|0.58379|0.82663|0.63521|0.68623|
|recal     |0.17421|0.70329|0.83058|0.71452|0.31621|
|f-measure |0.27272|0.63799|0.82860|0.67254|0.43293|
|support   |7072|27272|79582|32927|9206|

**Second round classifier training score**<br>

_Linear Discriminant Analysis_

|label|0|1|2|3|4|
|-----|---|---|---|---|---|
|precision |0.56465|0.57985|0.82663|0.63591|0.54886|
|recal     |0.13462|0.70442|0.83058|0.68160|0.35694|
|f-measure |0.21740|0.63609|0.82860|0.65796|0.43257|
|support   | 7072  | 27272 | 79582 | 32927 | 9206  |

_Logistic Regression_

|label|0|1|2|3|4|
|-----|---|---|---|---|---|
|precision |0.00000|0.52224|0.62744|0.55265|0.00000|
|recal     |0.00000|0.30357|0.92023|0.39421|0.00000|
|f-measure |0.00000|0.38395|0.74614|0.46017|0.00000|
|support   | 7072  | 27272 | 79582 | 32927 | 9206  |

_K Nearst Neighbor, k=1_

|label|0|1|2|3|4|
|-----|---|---|---|---|---|
|precision |0.03062|0.48382|0.75493|0.55680|0.60289|
|recal     |0.16106|0.50887|0.54397|0.50017|0.21290|
|f-measure |0.05145|0.49603|0.63232|0.52697|0.31468|
|support   | 7072  | 27272 | 79582 | 32927 | 9206  |