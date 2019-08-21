
Based on the following [article](https://charlesreid1.com/wiki/Pyreverse) I've created a class diagram for iotfunctions

All it takes is to install pylint (which installs pyreverse along with it). Then navigate into the iotfunctions subdirectory and run

`pyreverse -ASmy -p base base.py`

This will generate a graphviz dot file; the linux command to display it is `xdot` (part of the Ubuntu distro).

Now transform the graphviz dot file with

`dot -T png classes_base.dot > classes_base.png`

for this result:

![class hierarchy](https://raw.githubusercontent.com/sedgewickmm18/mmfunctions/master/images/classes_base.png)

