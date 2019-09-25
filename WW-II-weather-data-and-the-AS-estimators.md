For the related notebook please see [here](https://github.com/sedgewickmm18/mmfunctions/raw/master/AS-ww2-weatherdata.ipynb)

To drive an estimator with the weather data example from the section before, we need even more libraries imported.

```
import pandas as pd  
import numpy as np  
import matplotlib.pyplot as plt  
import seaborn as seabornInstance
from sqlalchemy import Column, Integer, String, Float, DateTime, Boolean, func
from iotfunctions import base
from iotfunctions import bif
from iotfunctions import entity
from iotfunctions import metadata
from iotfunctions.metadata import EntityType
from iotfunctions.db import Database
from iotfunctions.enginelog import EngineLogging
from iotfunctions import estimator
from iotfunctions.ui import (UISingle, UIMultiItem, UIFunctionOutSingle,
                 UISingleItem, UIFunctionOutMulti, UIMulti, UIExpression,
                 UIText, UIStatusFlag, UIParameters)
import datetime as dt
from sklearn.model_selection import train_test_split 
from sklearn.linear_model import LinearRegression
from sklearn import metrics
%matplotlib inline
```

Specify credentials as follows to connect to Analytics Services API for metadata and DB2 

```
credentials = {
  "tenantId": "AnalyticsServiceDev",
  "as_api_host": "https://api-dev.connectedproducts.internetofthings.ibmcloud.com",
  "as_api_key": "*******************",
  "as_api_token": "******************",
  "config" : {
      "objectStorageEndpoint" : "https://s3-api.us-geo.objectstorage.softlayer.net",
      "bos_runtime_bucket" : "analytics-runtime-analyticsservicedev-799d2008b460",
      "bos_logs_bucket" : "analytics-logs-analyticsservicedev-32703c52ec8b"
  },
  "objectStorage": {
      "username" : "***** HMAC APIKEY ***************",
      "password" : "********* HMAC API SECRET ***************",
      "region" : "us",
      "endpoint" : "https://s3-api.us-geo.objectstorage.softlayer.net"
  },
  "db2": {
    "username": "bluadmin",
    "password": "****************",
    "databaseName": "BLUDB",
    "port": 50000,
    "httpsUrl": "https://dashdb-enterprise-yp-dal13-74.services.dal.bluemix.net:50000",
    "host": "dashdb-enterprise-yp-dal13-74.services.dal.bluemix.net"
  }
}
```

and open database and connect to Analytics Service REST API.

![import](https://github.com/sedgewickmm18/mmfunctions/raw/master/images/Notebook12.png)

Now we load the CSV weather data as before

```
dataset = pd.read_csv('./Weather.csv', dtype={"Snowfall":object, "PoorWeather":object, "SNF": object, "TSHDSBRSGF":object})
```

With the WW II weather data is in a pandas dataframe `dataset` we can start digging deeper.

First we create a mini helper class that delivers minimal and maximal temperatures from `dataset` to an arbitrary dataframe.

We prepare a global variable dataframe first
```
result = pd.DataFrame()
result['MinTemp'] = df['MinTemp']
result['MaxTemp'] = df['MaxTemp']
```

to store predictions.

The following mini function defines a data source that copies columns from 'dataset' into the working dataframe. It also store predictions in the global variable

```
# 
class GenValue(base.BaseTransformer):
    count = -1
    def __init__ (self, input_items, output_items):
        super().__init__()
        self.dataset = dataset # full dataframe as fixed input
        self.input_items  = input_items # columns
        self.output_items = output_items
        self._output_list = output_items
        if len(output_items) == 0:
            self._output_list = ['MaxTemp']  # pipeline doesn't like transformers without an output list
        self.count += 1
        self.cnt = self.count
        print (self.cnt)
        
    def execute(self, df):
        dff = df.copy()
        if (len(self.output_items) > 0 and len(self.output_items) == len(self.input_items)):
            print (self.output_items)
            dff[self.output_items] = self.dataset[self.input_items]
            print (dff.head(3))
        elif self.input_items[0] in df.columns:
            print ("Copy predictor: ",self.cnt, "  input item ", self.input_items[0])
            # allow for "shorter" columns than original data, fill with NaN
            arr = df[self.input_items[0]].to_numpy()
            result['MaxPred' + str(self.cnt)] = pd.Series(arr)
        else:
            print ('Input item 0: ', self.input_items[0])
        return dff
    
    @classmethod
    def build_ui(cls):
        # define arguments that behave as function inputs
        inputs = []
        inputs.append(UIMultiItem(name='input_items',
                                  datatype=float,
                                  description="Columns to get data from",
                                  is_output_datatype_derived = True)
                            
                      )
        outputs = []
        return (inputs, outputs)
```
Call it with `gv = GenValue(['MinTemp','MaxTemp'], ['MinTemp','MaxTemp'])` to copy the input columns (1st argument) to the working dataframe's output columns (2nd argument).

Now we test GenValue to avoid typos.

```
dff = pd.DataFrame()
gv = GenValue(['MinTemp','MaxTemp'], ['MinTemp','MaxTemp'])
dff = gv.execute(dff)
gv = GenValue(['MinTemp'],[])
dff2 = gv.execute(dff)
print (dff.head(10))
print (dff2.head(10))
```


Finally run the estimator with parameter `job_settings = {'delete_existing_models' : True }`

```
job_settings = {
    'delete_existing_models' : True
}
```

First we define a new EntityType called 'weather' with 3 columns for temperature and prediction and a chain of functions. This chain of functions starts with the entity data generator to create the working dataframe without having to resort to DB2. (The pipeline's main purpose is to pull metric and dimension data from DB2 and entity data generators are the only way around it - and it only works for metric data. Dimensions have to be reflected in DB2.)
The next steps in the chain to be executed locally in the pipeline are a call to GenValue to copy temperature data into the working dataframe followed by the estimator itself and finally another call to GenValue to copy predictions back to a global variable.

```
et = metadata.EntityType('weather', db,
                          Column('MinTemp',Float()), Column('MaxTemp',Float()), Column('MaxPred',Float()),
                          bif.EntityDataGenerator(output_item='generator_ok'),
                          #bif.EntityDataGenerator(output_item='MaxTemp'),
                          GenValue(['MinTemp','MaxTemp'],['MinTemp','MaxTemp']),
                          #GenValue(input_item='MaxTemp'),
                          estimator.SimpleRegressor(features = ['MinTemp'], targets = ['MaxTemp'], predictions = ['MaxPred']),
                          GenValue(['MaxPred'],[]),
                          **{'_timestamp' : 'evt_timestamp','_db_schema' : db_schema})

et.register(raise_error=True)
start_date = dt.datetime.utcnow() - dt.timedelta(days=30)
et.exec_local_pipeline(start_ts = start_date, **job_settings)
```

Output is found in the notebook's current directory. In my example this is auto_trace_weather_20190906072904.json in `~/src/jupyter`.

The global `result` variable now holds normalized temperature values and predictions for the maximal temperature for 4 iterations to find the model with the best fit. These particular iterations are caused by Jobcontroller chunking with a default chunk size of 7 days, so we end up with 4 runs.

![results](https://github.com/sedgewickmm18/mmfunctions/raw/master/images/Notebook2a1.png)

The BaseRegressor class, super class of SimpleRegressor used here ,defines 2 estimators, gradient boosted regressor and stochastic gradient descent, and a parameter space for both algorithms. It then runs random forest cross validation 5 times (experiments_per_execution) to find the best model for each estimator. For more details about searching for the best model, resp. hyperparameter tuning, see [here](https://towardsdatascience.com/hyperparameter-tuning-the-random-forest-in-python-using-scikit-learn-28d2aa77dd74)

Currently I haven't specified any _valid_ credentials to Cloud Object Store so the model data from training is not saved.


As stated before the problem is quite artificial - we already know a strong linear correlation between min and max temperatures, so applying plain linear regression would be the preferred approach.
