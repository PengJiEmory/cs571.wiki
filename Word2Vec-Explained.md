Explain how the negative sampling works for _bag-of-words_ and _skip-grams_ in terms of our codes in:
* [Word2Vec](https://github.com/emory-courses/cs571/blob/master/src/main/java/edu/emory/mathcs/nlp/vsm/Word2Vec.java)
* [NegtiveSampling](https://github.com/emory-courses/cs571/blob/master/src/main/java/edu/emory/mathcs/nlp/vsm/optimizer/NegativeSampling.java)

***

**In Word2Vec** 

In the method bag-of-words, within the window of current word, we first calculate the sum of the weights for each bit in the vectors of every words except current word, then the average is taken for each bit,these averaged weight is stored in "neul". During the training with the neural network, optimized weights are stored in "neule" which is used to update the weights after the training for each word.

As to the method skip-grams, although we don't compute the average of weights (W), we still train the model based on the similarity between current word and all its surrounding words. Weight vectors are learned based on both W(input<->hidden) and V(hidden<->output). 

**In NegativeSampling**

For both bag-of-words and skip-grams, a method called getNegtiveSamples is employed to provide sample_size number of random samples from a distribute table (words with higher frequency possessed more entris) to compute the similarity for training. During the training with the neural network, the target word has a label 1 while all its surrounding words have the label 0. Thus the computation is much simpler and less than the algorithm in Word2Vac which compare all surrounding words within the window.