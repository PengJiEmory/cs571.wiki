> label_coutooff = 4, feature_cutoff = 3, reset_weights = false, bias = 0.0:

|Algorithm|average|batch_ratio|learning_rate|decaying_rate|Score|
|:--------|:------|----------:|------------:|------------:|----:|
|AdaDelta-mini-batch|false|0.1|0.01|0.4|97.19|
|AdaGrad-mini-batch |false|0.1|0.01|-  |97.22|
|AdaGrad            |false|-  |0.01|-  |97.10|
|Perceptron         |true |-  |0.01|-  |96.96|

|Algorithm|LossType|Thread_Size|Cost|Tolerance|Score|
|:--------|:-------|----------:|---:|--------:|----:|
|LIBLINEAR-L2-SVC|L1|2|1|0.1|96.96|