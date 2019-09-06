
```
# WW II weather data is in pandas dataframe called dataset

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

Define an entity type with
```
et = metadata.EntityType('weather', db, Column('MinTemp',Float()), Column('MaxTemp',Float()),
                          bif.EntityDataGenerator(output_item='generator_ok'),
                          GenValue(['MinTemp','MaxTemp'],['MinTemp','MaxTemp']),
                          #GenValue(input_item='MaxTemp'),
                          estimator.SimpleRegressor(features = ['MinTemp'], targets = ['MaxTemp'], predictions = ['max_pred']),
                          **{'_timestamp' : 'evt_timestamp','_db_schema' : db_schema})
```

and execute the mini-pipeline of the chained functions (arguments of the entityType).

```
et.register(raise_error=True)
start_date = dt.datetime.utcnow() - dt.timedelta(days=30)
et.exec_local_pipeline(start_ts = start_date, **job_settings)"
```

Output is found in the notebook's current directory. In my example this is auto_trace_weather_20190906072904.json in `~/src/jupyter`.

Currently I haven't specified any credentials to Cloud Object Store so the model data are not saved.