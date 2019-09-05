
For the full notebook see [here](https://github.com/sedgewickmm18/mmfunctions/raw/master/WhatIsInMyPipeline.ipynb), for a simple way to run Jupyter locally you could use the Jupyter container found [here](https://hub.docker.com/r/jupyter/datascience-notebook/).

Let's install networkx first 

![install](https://github.com/sedgewickmm18/mmfunctions/raw/master/images/Notebook31.png)

before we move on to import the python modules we need later.

![import](https://github.com/sedgewickmm18/mmfunctions/raw/master/images/Notebook32.png)

As usual we need credentials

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

and connect to Analytics Services

![connect](https://github.com/sedgewickmm18/mmfunctions/raw/master/images/Notebook33.png)

Now we read data from the Analytics Service REST API to get a list of entities for our tenant. This is equivalent to the explore tab of the AS dashboard.

![entities](https://github.com/sedgewickmm18/mmfunctions/raw/master/images/Notebook34.png)

Let's introspect the data

![entities](https://github.com/sedgewickmm18/mmfunctions/raw/master/images/Notebook35.png)

But now we narrow down on a particular entity

![entities](https://github.com/sedgewickmm18/mmfunctions/raw/master/images/Notebook36.png)

and pretty-print the contents

![entities](https://github.com/sedgewickmm18/mmfunctions/raw/master/images/Notebook37.png)

Let's explore the pipeline engine input

![entities](https://github.com/sedgewickmm18/mmfunctions/raw/master/images/Notebook38.png)

to get an overview on metrics and derived metrics

![entities](https://github.com/sedgewickmm18/mmfunctions/raw/master/images/Notebook39.png)

Finally let's plot the network graph of dependent derived metrics (for example aa_pearson depends on speed and torque).

![entities](https://github.com/sedgewickmm18/mmfunctions/raw/master/images/Notebook3a.png)
```
dataItems = engineInputJson['dataItems']

G=nx.DiGraph()

# get rid of unneeded stuff an fill dictionary
for el in dataItems:
    if el['type'] not in ('METRIC', 'DERIVED_METRIC'):
        continue
    
    G.add_node(el.get('name'))
    kpiFctDto = el['kpiFunctionDto']
    if kpiFctDto != None and not isinstance(kpiFctDto, str):
        kpiInput = kpiFctDto['input']
        for kpiInputEl in kpiInput:
            attr = kpiInput.get(kpiInputEl)
            #print (kpiInputEl, attr)
            if isinstance(attr, str):
                for el2 in dataItems:
                    if (el2.get('name') == attr):
                        G.add_edge(el2.get('name'), el.get('name'))
            
# remove isolated nodes
G.remove_nodes_from(list(nx.isolates(G)))

#pp.pprint(engineInputJson['dataItems'])
plt.figure(figsize=(7,5))
pos = nx.spring_layout(G)
nx.draw(G, with_labels = True, font_size=14)
#for p in pos:  # raise text positions
#    pos[p][1] += 0.07
#nx.draw_networkx_labels(G, pos)
plt.show()
```

