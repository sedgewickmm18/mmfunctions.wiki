
Based on the following [article](https://charlesreid1.com/wiki/Pyreverse) about pyreverse I've created a class diagram for iotfunctions. Please see [here](http://witkowskibartosz.com/blog/modelling-tools-for-software-pyreverse-for-bikingendorpines.html) for more background on software modelling tools and what they are good for.

All it takes is to install pylint (which installs pyreverse along with it). Then navigate into the iotfunctions subdirectory and run

`pyreverse -ASmy -p base base.py`

This will generate a graphviz dot file; the linux command to display it is `xdot` (part of the Ubuntu distro).

Now transform the graphviz dot file with

`dot -T png classes_base.dot > classes_base.png`

for this result:

![class hierarchy](https://raw.githubusercontent.com/sedgewickmm18/mmfunctions/master/images/classes_base.png)


#### BaseTransformer

The most prominent class family derives from BaseTransformer; this class is used to add, remove and modify columns to the time series data in the underlying SQL database. </br>
In its simplest form it requires build_ui class method to define the interaction with the Analytics UI: these interactions allow to specify input and output columns and the class constructor's signature in turn depends on the specified columns. The `AggregateItemStatsT` example expects two input and one output column and computes the pearson correlation coefficient from the two input columns to determine the output. </br>
Finally there is the execute() method that takes a pandas dataframe with at least these two columns (pipeline space optimization could strip all other content away to make the dataframe as small as possible).</br>

<details><summary>KMeans2D example</summary>
<p>

```
class KMeans2D(BaseTransformer):
    '''
    Fills a new column with the labels with K-Means centroids for the two input columns
    '''
    def __init__(self, nr_centroids, input_item_1, input_item_2, label):
        super().__init__()
        self.nr_centroids = nr_centroids
        self.input_item_1 = input_item_1
        self.input_item_2 = input_item_2
        self.label = label 

    def execute(self, df):
        dff = df[[self.input_item_1, self.input_item_2]]
        
        k_means = KMeans(init='k-means++', n_clusters = self.nr_centroids)

        dff = dff.fillna(0)
        #print (dff)

        k_means.fit(dff)
        df[self.label] = k_means.labels_

        msg = 'KMeans20'
        self.trace_append(msg)
        return df

    @classmethod
    def build_ui(cls):
        #define arguments that behave as function inputs
        inputs = []
        inputs.append(ui.UISingle(
                name = 'nr_centroids',
                datatype=int,
                description = 'Number of centroids'
                                              ))
        inputs.append(ui.UISingleItem(
                name = 'input_item_1',
                datatype=float,
                description = 'First column for correlation'
                                              ))
        inputs.append(ui.UISingleItem(
                name = 'input_item_2',
                datatype=float,
                description = 'Second column for correlation'
                                              ))
        #define arguments that behave as function outputs
        outputs = []
        outputs.append(ui.UIFunctionOutSingle(
                name = 'label',
                datatype=int,
                description='K-Means label'
                ))
        return (inputs,outputs)
```

</p>
</details>

### Pipeline

Applying the same approach to the pipeline classes yields the following class hierarchy

<img text="class hierarchy" src="https://raw.githubusercontent.com/sedgewickmm18/mmfunctions/master/images/classesPipeline.png" width="100%" height="100%"/>

</br></br>
Thus zooming in on the job controller shows 4 prominent instance variables, Db2DataWriter, DataAggregator, DataMerge and JobLog. These 4 classes implement

* how data from previous pipeline steps is merged with the results of the most recent execution. Data for that purpose is kept in memory in dataframes.
* how data is aggregated along a pandas dataframes groupby/apply method
* how data after merging and aggregation is written to a SQL database and
* how job logs are stored for later usage; by default the job log is stored on Cloud Object Store.

Job execution starts with constructing a JobController object from an EntityType with jobsettings parameter as in the following example

```
jobsettings = {'writer_name' : Db2DataWriter, 'db_connection' : db_conn, '_db_schema': 'BLUADMIN', 'save_trace_to_file' : True}
job = pp.JobController(et, **jobsettings)
job.execute()
```

Functions to run sequentially, dimensions to filter and the columns 'layout' are kept in instance variables of the entity type object and thus accessible to the JobController object.

During JobController construction the above mentioned instance variables of the JobController instance, namely the data_writer, are initialized; this is by default a Db2 writer, but for local execution there is a file writer alternative. </br>
Reading data in contrast is tied to the Database object, stored in the entity type on construction. The database object provides an `execute_job` method that creates a `ServerEntityType` object from the entity type name by reaching out to the Analytics Service REST API and pulling the related metadata and then creates and runs a JobController instance for this entity type.

Prior to execution the JobController builds a job spec: it builds a sequential list of functions to operate on a dataframe, starting with a controller generated function to read data from a data source (usually the shared Db2) and drop null objects and ending with a likewise controller generated step to merge and write back the modified dataframe via data_writer.
This JobSpec list takes into account dependencies (step A depends on data computed in step B) and pares down columns in its internal data frame to save memory (optional and transient columns not used are dropped).

DataMerge allows to fit results from the various stages, functions in the ordered list to be executed, back into the job controller's internal dataframe. DataMerge can deal with various types of python objects from scalars, numpy arrays to pandas dataframes as long as columns fit.

Here a simplified flowchart of job execution: </br>

<kbd>
<img text="class hierarchy" src="https://raw.githubusercontent.com/sedgewickmm18/mmfunctions/master/images/PipelineAndData.png" width="100%" height="80%"/>
</kbd>

</br>
So far it doesn't capture aggregation and dropping of the `Timestamp` column for output tables.
</br>

### DB: Handling data

The DB module provides a database object and a set of table objects all derived from the BaseTable class.

<img alt="class hierarchy" src="https://raw.githubusercontent.com/sedgewickmm18/mmfunctions/master/images/classesDB.png" width="60%" height="60%" />



<!--
![class hierarchy](https://raw.githubusercontent.com/sedgewickmm18/mmfunctions/master/images/classesPipeline1.png)
-->
