Let's first look at the data we imported and the CRM model that we want to build.

This is the data we imported in the previous step ([larger](https://github.com/InformationIntegrationGroup/karma-step-by-step/wiki/images/03-import-museum-data.png)):

[[images/03-import-museum-data.png|center|frame|museum-data.json]]

This is the model that we want to construct ([larger](images/04-museum-data-crm.png)):

[[images/04-museum-data-crm.png|center|frame|CRM model of museum-data.json]]

The model is the part that sits on top of the worksheet. Notice that in the process we added more columns to record the URIs of the various objects. If you are curious, take a look at the [rdf](https://github.com/InformationIntegrationGroup/karma-step-by-step/blob/master/rdf/museum-data-identifier-rdf.txt) file (I gave it extension `.txt` so you can view it easily, normally it would have extension `.ttl`)

Let's define our first Semantic Type.