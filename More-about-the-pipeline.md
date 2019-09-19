The following [notebook](https://github.com/sedgewickmm18/mmfunctions/blob/master/Test_Postgres.ipynb) explores the link between EntityTypes and database tables.

As in other examples we import a lot of libraries first

```
import logging
import threading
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
from iotfunctions.enginelog import EngineLogging
from iotfunctions import pipeline as pp
from iotfunctions.pipeline import Db2DataWriter

import datetime as dt
from sklearn.model_selection import train_test_split 
from sklearn.linear_model import LinearRegression
from sklearn import metrics
%matplotlib inline
```

Then we define the credentials for DB2 (or Postgres later), Cloud Object Store and Analytics Services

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

Turn on full logging first before we connect 

```
EngineLogging.configure_console_logging(logging.DEBUG)
db_schema = None
db = Database(credentials=credentials)
```

Now we generate 6 rows of data with 8 columns, 7 mandatory columns from TIMESTAMP and device_id and a few others to the single optional one called 'TestData'

```
# Generate 5 mins of data in table 'testdata' with a single additional column of TestData
EngineLogging.configure_console_logging(logging.DEBUG)
jobsettings = {'_timestamp' : 'TIMESTAMP'}
et = metadata.EntityType('markus_testdata', db, 
                         bif.EntityDataGenerator(output_item='my_test_gen'),
                         Column('TestData',Float()),
                         **jobsettings)

#start_date = dt.datetime.utcnow() - dt.timedelta(days=1)
#et.exec_local_pipeline(start_ts = start_date)
df = et.generate_data()
```

The data is reflected in the database and locally in the EntityType instance `et`.

A quick glance at DBeaver shows

![data in db](https://github.com/sedgewickmm18/mmfunctions/raw/master/images/Notebook2b1.png). 

We can read it back from the database and compare it with the original data.

```
# read it back
table = db.get_table("testdata")
start_ts = dt.datetime.utcnow() - dt.timedelta(days=1)
end_ts = dt.datetime.utcnow()
df_in = db.read_table(table, None, None, None, "evt_timestamp", start_ts, end_ts)
#print (table)
print (df_in.shape)
# check whether the data for the last 5 minutes is the same - must return True
print (np.array_equal(df['TestData'].tail(5), df_in['TestData'].tail(5)))
```

This block should return `True`.


Now we replace the EntityDataGenerator function in `et` with the following function `et._functions = [bif.PythonExpression('5*df["TestData"]','TestOut')]`, so that an additional column called `TestOut` will be generated from `TestData`.

Then we invoke the JobController with

```
jobsettings = {'writer_name' : Db2DataWriter, 'db_connection' : db_conn, '_db_schema': 'BLUADMIN', 'save_trace_to_file' : True}
job = pp.JobController(et, **jobsettings)
job.execute()
```

to actually perform this operation.

Actually writing back the data fails with

```
2019-09-18T21:19:58.679 WARNING iotfunctions.pipeline.write Supplied connection object Parameter is invalid
2019-09-18T21:19:58.681 WARNING iotfunctions.pipeline.write Traceback (most recent call last):
  File "/home/markus/.local/lib/python3.7/site-packages/iotfunctions/pipeline.py", line 2230, in execute_stages
    end_ts=end_ts)
  File "/home/markus/.local/lib/python3.7/site-packages/iotfunctions/pipeline.py", line 2386, in execute_stage
    entities = entities)
  File "/home/markus/.local/lib/python3.7/site-packages/iotfunctions/pipeline.py", line 803, in execute
    self._delete_and_prepare(df, start_ts, end_ts)
  File "/home/markus/.local/lib/python3.7/site-packages/iotfunctions/pipeline.py", line 834, in _delete_and_prepare
    stmt_delete = ibm_db.prepare(self.db_connection, sql_delete)
Exception: Supplied connection object Parameter is invalid
```

because the Db2DataWriter does not support the SQL Alchemy connection object - it needs an ibm_db connection object that in turn doesn't satisfy other calls in the JobController.
So currently only the FileDataWriter is supported.