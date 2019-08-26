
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
Finally there is the execute() method that takes a pandas dataframe with at least these two columns (pipeline space optimization could strip all other content away to make the dataframe as small as possible).








