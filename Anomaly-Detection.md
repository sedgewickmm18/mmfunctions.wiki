The two examples 

https://github.com/sedgewickmm18/mmfunctions/blob/master/AnomalyFerreira-JB.ipynb

and 

https://github.com/sedgewickmm18/mmfunctions/blob/master/AnomalyLauren.ipynb

make use of Spectral Analysis and K-Means detection to find anomalies.
(Actually it's feature extraction and anomaly detection rolled into a single function for ease-of-use purposes.)

The following notebook shows the integration into the AS Pipeline's JobController

https://github.com/sedgewickmm18/mmfunctions/blob/master/Test_Postgres.ipynb

It uploads Carlos' anomaly data into postgres and initiates a JobController run with the anomaly functions and in the end shows the results.


<br><br>

I've used 

[Chapter 4 of Elegant SciPy](https://www.oreilly.com/library/view/elegant-scipy/9781491922927/ch04.html)

for the Fast Fourier Transform approach to extract features and 

[Anais blog entry about K-Means for time series data](https://www.influxdata.com/blog/why-use-k-means-for-time-series-data-part-one/)

for inspiration. (I prefer skikit-image to split the time series data along overlapping windows - it's much easier)
