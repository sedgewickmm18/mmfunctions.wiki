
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

<img text="class hierarchy" src="https://raw.githubusercontent.com/sedgewickmm18/mmfunctions/master/images/classes_pipelineC.png" width="100%" height="100%"/>

</br></br>
Zooming in on the job controller

![class hierarchy](https://raw.githubusercontent.com/sedgewickmm18/mmfunctions/master/images/classesPipeline2.png)

shows 3 prominent instance variables, Db2DataWriter, DataAggregator and DataMerge. These 3 classes implement

* how data from previous pipeline steps is merged with the results of the most recent execution. Data for that purpose is kept in memory in dataframes.
* how data is aggregated along a pandas dataframes groupby/apply method
* how data after merging and aggregation is written to a SQL database


![class hierarchy](https://raw.githubusercontent.com/sedgewickmm18/mmfunctions/master/images/classesPipeline1.png)

<!--
Here the full class hierarchy with members.

![class hierarchy](https://raw.githubusercontent.com/sedgewickmm18/mmfunctions/master/images/classesPipeline1.png)
-->
