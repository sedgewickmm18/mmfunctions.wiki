
I'm trying to catch flatlines, areas with a significantly lower rate of changes

[Flatlines, spectral analysis, spectral residuals and training a baby CNN](https://github.com/sedgewickmm18/mmfunctions/blob/master/SpectralResidualCNN.ipynb)

Admittedly I have been cheating on the CNN:

The first CNN tackles prediction: although it's just a hack without proper data scaling prior to training and no scoring, no systematic accuracy checking, just a few random tests. The second CNN addresses flatline detection: it's as hacky as the first one, with utterly imbalanced data. The only remarkable part is that Dropout (of a quarter of the data) makes model performance significantly worse to the point of non-convergence.

