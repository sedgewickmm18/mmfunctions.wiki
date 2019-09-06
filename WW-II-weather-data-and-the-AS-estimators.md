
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

```
# The following mini function defines a data source that copies columns from 'dataset' into the working dataframe
class GenValue(base.BaseTransformer):
    def __init__ (self, input_items, output_items):
        super().__init__()
        self.dataset = dataset # full dataframe as fixed input
        self.input_items  = input_items # columns
        self.output_items = output_items
        self._output_list = input_items

    def execute(self, df):
        dff = df.copy()
        dff[self.input_items] = self.dataset[self.input_items]
        return dff

    @classmethod\n",
    def build_ui(cls):\n",
        # define arguments that behave as function inputs\n",
        inputs = []\n",
        inputs.append(UIMultiItem(name='input_items',
                                  datatype=float,
                                  description=\"Columns to get data from\",
                                  is_output_datatype_derived = True)
                      )
        outputs = []
        return (inputs, outputs)
```

Call it with `gv = GenValue(['MinTemp','MaxTemp'], ['MinTemp','MaxTemp'])`

Then run the estimator with parameter `job_settings = {'delete_existing_models' : True }`

For that we define an entity type with
```
et = metadata.EntityType('weather', db, Column('MinTemp',Float()), Column('MaxTemp',Float()),
                          bif.EntityDataGenerator(output_item='generator_ok'),
                          GenValue(['MinTemp','MaxTemp'],['MinTemp','MaxTemp']),
                          #GenValue(input_item='MaxTemp'),
                          estimator.SimpleRegressor(features = ['MinTemp'], targets = ['MaxTemp'], predictions = ['max_pred']),
                          **{'_timestamp' : 'evt_timestamp','_db_schema' : db_schema})
```

and execute the short pipeline of the chained functions as arguments of the new entityType, starting with the generator over the data copy step to the estimator:

```
et.register(raise_error=True)
start_date = dt.datetime.utcnow() - dt.timedelta(days=30)
et.exec_local_pipeline(start_ts = start_date, **job_settings)"
```

Output is found in the notebook's current directory. In my example this is auto_trace_weather_20190906072904.json in `~/src/jupyter`.

Currently I haven't specified any credentials to Cloud Object Store so the model data from training is not saved.
