
I'm trying to catch flatlines, areas with a significantly lower rate of changes

[Flatlines, spectral analysis, spectral residuals and training a baby CNN](https://github.com/sedgewickmm18/mmfunctions/blob/master/SpectralResidualCNN.ipynb)

Admittedly I have been cheating on the CNN:

The first CNN tackles prediction: although it's just a hack without proper data scaling prior to training and no scoring, no systematic accuracy checking, just a few random tests. The second CNN addresses flatline detection: it's as hacky as the first one, with utterly imbalanced data. The only remarkable part is that Dropout (of a quarter of the data) makes model performance significantly worse to the point of non-convergence.

Side comments: 

* It took me quite some time to get the dimensions right for the input. You have to reshape your numpy arrays and that's the hardest part - 90% of my google searches were about how to get this right and printing `.shape` became my dear friend.
* Keras is very high-level and it's very easy to define the model to your liking. It's equally easy to mistype and get it utterly wrong: seemingly innocuous typos can take hours to get straightend out. I managed to slip the wrong array for labels into the classification model with floats instead of {0,1} binary labels - took some scratching of the head.
* Printing the model graph never worked for me, it only rendered the first half of the model. In the end I resorted to `model.summary()`.
* Need to score the results (no f1, no accuracy yet)
*


### Here a couple of **external** web pages for convolutional neural networks on timeseries data:

* While the company went downhill their guides on tensorflow and keras are still quite valuable

[https://missinglink.ai/guides/tensorflow/building-convolutional-neural-networks-tensorflow-three-examples/]
[https://missinglink.ai/guides/keras/keras-conv1d-working-1d-convolutional-neural-networks-keras/]

* More on 2d CNNs: more on the conceptual level (this one is **in German**)
[https://jaai.de/convolutional-neural-networks-cnn-aufbau-funktion-und-anwendungsgebiete-1691/]

An example on multi-class classification CNN for detecting heartbeat anomalies
[https://medium.com/@CVxTz/heartbeat-classification-detecting-abnormal-heartbeats-and-heart-diseases-from-ecgs-913449c2665]

The ubiquitous Jason Brownlee on CNN and **code examples to get your input data properly reshaped**
[https://machinelearningmastery.com/convolutional-layers-for-deep-learning-neural-networks/]

... and as example on binary classification.
[https://machinelearningmastery.com/binary-classification-tutorial-with-the-keras-deep-learning-library/]

On **tuning** 
[https://stats.stackexchange.com/questions/352036/what-should-i-do-when-my-neural-network-doesnt-learn]

and this one. I haven't tried this systematic approach yet but will do so before I move CNNs to production !
[https://towardsdatascience.com/hyperparameter-optimization-with-keras-b82e6364ca53]

