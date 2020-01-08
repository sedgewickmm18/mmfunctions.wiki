### Introduction

The AS pipeline is designed to work with new data, i.e. data it hasn't seen before: jobs are run periodically, pick up new data and perform desired computations.

This approach works quite fine for computations not depending on order or historic data, for example to determine operational hours which is mostly a sum. It won't work for operations that 

1. do not satisfy the associative law
2. require more data than presented in a single run and 
3. need specific data, i.e. data from a particular time frame.

 `backtracking` allows to pull in more than the most recent data to cope with "stragglers", i.e. events that come late. This would address requirements (1) and (2) but not (3) and it comes at a cost because more data needs to be pulled out and passed to all functions active for the particular entity type. 

Training a model is a one-time effort that requires (2) and (3): 

You need much more data for training than for predicting and you need to select training data carefully. Furthermore training is a one time effort. Do it once and only redo it if there are significant changes, for example when a piece of equipment is replaced.

As a result model training should be handled outside of the regular periodic job scheduling

### 

