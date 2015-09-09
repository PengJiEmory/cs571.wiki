![quiz1](https://github.com/PengJiEmory/cs571/blob/master/src/test/resources/edu/emory/mathcs/nlp/img/quiz1.png)

As shown in the figure above, Perceptron benefits from averaging, however, AdaGrad shows a decrease of the score when averaging is employed. The reason may be that averaging will alleviate the weight of sparse features which are enhanced by AdaGrad.


Model | Min | Max | Mean | Var
------|------|------|-------|------
Perceptron | 93.70 | 94.74 | 94.39 | 0.035 
Perceptron + Avg | 94.96 | 95.37 | 95.13 | 0.012
AdaGrad | 93.73 | 95.34 | 95.09 | 0.11 
AdaGrad + Avg | 93.71 | 94.63 | 94.08 | 0.038

***
![quiz1—l2](https://github.com/PengJiEmory/cs571/blob/master/src/test/resources/edu/emory/mathcs/nlp/img/l2.png)

Increasing ridge will slow down the algorithm to get to the peak score, however, it can help the score when learning_rate is high, implying the importance of l2 regularization.