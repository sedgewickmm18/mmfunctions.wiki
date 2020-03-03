### Introduction

In general Maximo Asset Monitoring pipeline functions add columns to a pandas dataframe (BaseTransformer) or aggregate dataframes over periods of time (BaseAggregator).

The BaseEstimatorFunction class serves multiple purposes: 

* First of all it is a subclass of a BaseTransformer to add new columns to a pandas dataframe. These new columns reflect predictions.
* Since predictions won't work without models, it keeps track of existing models, loads and instantiates them when invoked. It supports multiple tenants, entity types and aggregation granularities.
* It initiates training runs if there is no existing model or on request and persists models in ObjectStore.
* It allows for multiple sets of hyperparameters and makes use of cross-validation to find the best model (according to a metric you specify, typically r2_score)



### How to provide your own estimator

First derive it from BaseEstimatorFunction as it provides all the infrastructure to deal with your models. 

Then make sure to set `self.auto_train` to `False`. Otherwise BaseEstimatorFunctions automatically initiate a model training run in the pipeline's kubernetes cluster when invoked the first time. 

#### Why this is bad 
The pipeline cluster is set up to support multiple tenants with many different entity types and aggregation granularities. Each combination of tenant, entity type and aggregation granularity is reflected as a cron job. So typically many pods will be sharing the kubernetes cluster, each vying for CPU and memory. And training runs tend to consume lots of both, so you can expect some OOM killer action when the pipeline is hosting a training run by accident.

Proposal is to schedule training runs on a dedicated system, either kubernetes or even PowerAI, whatever approach is more cost-effective, or delegate it to Watson Studio's AutoAI.

Instead set the auto_train instance variable to `True` prior to invoking training. The GradientBoostingInPipeline notebook [here](https://github.com/sedgewickmm18/mmfunctions/blob/master/GradientBoostingInPipeline.ipynb) shows how to invoke a training run. **Caveat** The credential to access database and object store for model load/save need to be copied from the Maximo Asset Monitoring dashboard into the third cell to replace the expression `credentials={}` before running it. Furthermore note that there is no correlation between the input variables and dependent variable (so it's independent).

Make sure your regression function's API is compatible to sklearn's Regressor API to support `RandomizedSearchCV `based model selection.

For an example have a look at `GBMRegressor` class found [here](https://github.com/sedgewickmm18/mmfunctions/blob/master/mmfunctions/anomaly.py)