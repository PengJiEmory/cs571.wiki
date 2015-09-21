The highest score from my experiments is 97.24 from AdaGrad-mini-batch;

> label_coutooff = 4, feature_cutoff = 3, reset_weights = false, bias = 0.0:

|Algorithm|Best Score|
|:--------|---------:|
|AdaDelta-mini-batch|97.23|
|AdaGrad-mini-batch |97.24|
|AdaGrad            |97.12|
|Perceptron         |96.96|
|LIBLINEAR-L2-SVC   |96.99|

|Algorithm|average|batch_ratio|learning_rate|decaying_rate|Score|
|:--------|:------|----------:|------------:|------------:|----:|
|AdaDelta-mini-batch|true |0.1|0.01|0.4|97.22|
|AdaDelta-mini-batch|false|0.1|0.01|0.4|97.19|
|AdaDelta-mini-batch|false|0.1|0.01|0.5|97.21|
|AdaDelta-mini-batch|false|0.1|0.01|0.6|97.21|
|AdaDelta-mini-batch|false|0.3|0.01|0.5|97.23|
|AdaDelta-mini-batch|false|0.4|0.01|0.5|97.21|
|AdaDelta-mini-batch|true |0.3|0.01|0.5|97.22|

|Algorithm|average|batch_ratio|learning_rate|decaying_rate|Score|
|:--------|:------|----------:|------------:|------------:|----:|
|AdaGrad-mini-batch + 6 extra features|false|0.1|0.01|0.5|97.21|

|Algorithm|average|batch_ratio|learning_rate|Score|
|:--------|:------|----------:|------------:|----:|
|AdaGrad-mini-batch|false|0.1|0.01|97.22|
|AdaGrad-mini-batch|false|0.2|0.01|97.23|
|AdaGrad-mini-batch|false|0.4|0.01|97.24|
|AdaGrad-mini-batch|false|0.4|0.02|97.23|
|AdaGrad-mini-batch|true |0.4|0.01|97.22|

|Algorithm|average|batch_ratio|learning_rate|Score|
|:--------|:------|----------:|------------:|----:|
|AdaGrad-mini-batch + 6 extra features|true |0.1|0.01|97.24|
|AdaGrad-mini-batch + 6 extra features|false|0.1|0.01|97.22|

|Algorithm|average|learning_rate|Score|
|:--------|:------|------------:|----:|
|AdaGrad|false|0.01|97.10|
|AdaGrad|false|0.02|97.12|
|AdaGrad|false|0.03|97.10|

|Algorithm|average|learning_rate|Score|
|:--------|:------|------------:|----:|
|Perceptron|true|0.01|96.96|
|Perceptron|true|0.02|96.39|
|Perceptron|true|0.03|96.33|

|Algorithm|LossType|Thread_Size|Cost|Tolerance|Score|
|:--------|:-------|----------:|---:|--------:|----:|
|LIBLINEAR-L2-SVC|L1|         2|   1|      0.1|96.62|
|LIBLINEAR-L2-SVC|L2|         4|   1|      0.1|96.66|
|LIBLINEAR-L2-SVC|L2|         4| 0.1|     0.01|96.99|
|LIBLINEAR-L2-SVC|L2|         4| 0.1|      0.0|96.99|