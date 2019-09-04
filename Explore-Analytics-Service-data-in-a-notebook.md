While Analytics Service offers an `Explore` Tab to analyse data, it might be worthwhile to employ notebooks to get a deeper understanding of the present data as raw event data is accumulated in DB2 (or alternative SQL database).

The typical analytic python libraries such as pandas and sklearn should have been installed already. Also we need the Analytics Services functions package from its github [repository](https://github.com/ibm-watson-iot/functions).

For the full notebook see [here](https://github.com/sedgewickmm18/mmfunctions/raw/master/AS-data-exploration.ipynb), for a simple way to run Jupyter locally you could use the Jupyter container found [here](https://hub.docker.com/r/jupyter/datascience-notebook/).

Then start with importing the libraries

![import](https://github.com/sedgewickmm18/mmfunctions/raw/master/images/Notebook11.png)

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

Now open the database

![import](https://github.com/sedgewickmm18/mmfunctions/raw/master/images/Notebook12.png)

and load the last 30 days of data from it

![load](https://github.com/sedgewickmm18/mmfunctions/raw/master/images/Notebook13.png)

Now start looking at what's in it

![load](https://github.com/sedgewickmm18/mmfunctions/raw/master/images/Notebook14.png)

We have, for example, speed, torque and travel_time as metrics and describe() shows count, max, min, mean, stddev etc.

I'm ignoring dimensions - for example to allow investigating data by country or other dimensions - here.

Maybe there is a correlation between torque and speed

![plot](https://github.com/sedgewickmm18/mmfunctions/raw/master/images/Notebook15.png)

Hmm, maybe there is not ...

Same story for travel time and speed 

![plot](https://github.com/sedgewickmm18/mmfunctions/raw/master/images/Notebook16.png)

Travel time is surprisingly well distributed - which it actually is since we generated the data as normally distributed.

![plot](https://github.com/sedgewickmm18/mmfunctions/raw/master/images/Notebook17.png)

#### Reading raw IoT data

This example reads data from an entire day from DB2 into the notebook - for the full notebook please see [here](https://github.com/sedgewickmm18/mmfunctions/raw/master/AS-raw-data-exploration.ipynb).

```
table = db.get_table("IOT_SIVASENSORTYPE1")
start_ts = dt.datetime.utcnow() - dt.timedelta(days=1)
end_ts = dt.datetime.utcnow()
df = db.read_table(table, None, None, None, "publishedtime", start_ts, end_ts)
```

The sensors generated almost 7000 events

![shape](https://github.com/sedgewickmm18/mmfunctions/raw/master/images/Notebook21.png)

with temperature, humidity and pressure as main metrics

![describe](https://github.com/sedgewickmm18/mmfunctions/raw/master/images/Notebook22.png)

Maybe temperature and humidity are related; let's have a closer look at their bivariate distribution

![bivariate](https://github.com/sedgewickmm18/mmfunctions/raw/master/images/Notebook23.png)