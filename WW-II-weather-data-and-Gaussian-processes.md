This time I'm trying to predict max temperature from the minimal temperature *and* precipitation. Notebook is found [here](https://github.com/sedgewickmm18/mmfunctions/blob/master/GaussianProcess.ipynb)

Note that Gaussian processes require a lot of computational power for a large set of observation points - it's complexity is 
<math xmlns="http://www.w3.org/1998/Math/MathML" display="block">
  <mo>O</mo>
  <mo stretchy="true">(</mo>
  <msup>
    <mi>n</mi>
    <sup>3</sup>
  </msup>
  <mo stretchy="true">)</mo>
</math>



<math xmlns="http://www.w3.org/1998/Math/MathML" display="block">
  <mi>&#x03B2;<!-- β --></mi>
  <mo>=</mo>
  <mo stretchy="true">(</mo>
  <msup>
    <mi>X</mi>
    <mo>&#x2032;</mo>
  </msup>
  <mi>X</mi>
  <!-- <sup> -->
    <mo stretchy="true">)</mo>
  <sup>
    <mrow class="MJX-TeXAtom-ORD">
      <mo>&#x2212;<!-- − --></mo>
      <mn>1</mn>
    </mrow>
  </sup>
  <msup>
    <mi>X</mi>
    <mo>&#x2032;</mo>
  </msup>
  <mi>Y</mi>
</math>

#### Background

* [Gaussian Processes for little data](https://medium.com/panoramic/gaussian-processes-for-little-data-2501518964e4) starts with explaining OLS (ordinary least square) across a parameter space (parameters of a polynomial). Then he moves to his main subject, the non-parametric GP and explains the mathematical background. Furthermore he shows how to implement the covariance matrix based on the radial basis kernel.

[Gaussian Processes are not so fancy](https://planspace.org/20181226-gaussian_processes_are_not_so_fancy/) is a more lightweight introduction to the subject.

[Gaussian Process and Big Data](https://arxiv.org/pdf/1807.01065.pdf) deals with scaling Gaussian Processes for big data with lots of observation points.

[Visual Exploration of Gaussian Processes](https://distill.pub/2019/visual-exploration-gaussian-processes/) is the most aesthetically appealing article.

[Tutorial](http://keyonvafa.com/gp-tutorial/)
[Tutorial](http://krasserm.github.io/2018/03/19/gaussian-processes/) with lots of examples how to plot data.


####

As usual we kick of the notebook by importing libraries we need.

```
import pandas as pd  
import numpy as np  
import matplotlib.pyplot as plt  
import seaborn as seabornInstance 
from sklearn.model_selection import train_test_split 
from sklearn.linear_model import LinearRegression
from sklearn import gaussian_process
from sklearn.gaussian_process import GaussianProcessRegressor
from sklearn.gaussian_process.kernels import RBF, WhiteKernel, ExpSineSquared, ConstantKernel as C
from sklearn.preprocessing import StandardScaler
from sklearn.model_selection import ShuffleSplit
import sklearn.decomposition
import sklearn.metrics
%matplotlib inline
```

Let's read the weather data

```
dataset = pd.read_csv('./Weather.csv', dtype={"Snowfall":object, "PoorWeather":object, "SNF": object, "TSHDSBRSGF":object})
```

and fix precipitation data we need later

```
dataset['Precip'] = pd.to_numeric(dataset['Precip'], errors='coerce')                                
dataset = dataset.fillna(0)
dataset.shape
```

The last statement should return `(119040, 31)`



```
np.random.seed(1)

#Predict max temp from min temp and precipitation
kernel = C(1.0, (1e-3, 1e3)) * RBF(10, (1e-2, 1e2))
#kernel = C(1.0, (1e-3, 1e3)) * ExpSineSquared()
gp = GaussianProcessRegressor(kernel=kernel, n_restarts_optimizer=9)

gp.fit(X_train, y_train)

print (gp.score(X_train, y_train))

y_pred, sigma = gp.predict(X, return_std=True)
```
