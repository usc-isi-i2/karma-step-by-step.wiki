The command to save your work is called `Publish` option `Model`.
This command stores all the commands that you invoked to define the mapping of your data to your ontology. 
You `Publish`as a `Model` because we think of the mapping as a model of your data.
The output of `Publish`option `Model` is a file that you can use later to rebuild the mapping of a source or to apply the mapping to a new source.

:arrow_down: Click on the name of your source to invoke the `Publish`command, and then select option `Model` ([larger](https://github.com/InformationIntegrationGroup/karma-step-by-step/wiki/images/13-publish-model.png)):

[[images/13-publish-model.png|center|frame|Publish Model command]]

The output of `Publish`option `Model` is a link to and "R2RML Model" file (see [R2RML W3C standard](http://www.w3.org/TR/r2rml/)). In the Karma screen, it will be shown as shown before.
It is good practice to :arrow_down: click on the link to download the file and then save it somewhere.

[[images/14-r2rml-link.png|center|frame|R2RML link]]

_Aside 1:_ the R2RML model is an RDF file in turtle format. I usually store it as a `.txt` file so that my computer can open it more easily.

_Aside 2:_ (2014-05-03) We are working on an auto-save feature that will automatically save your model after every command. For now, publish it frequently.

Here is a summary of what is in the R2RML model file, in human-readable form.

>### PyTransforms
#### _record_identifier_uri_
From column: _doc / descriptiveNonRepeating / record_ID_
>``` python
return "object/"+getValue("record_ID")+"/identifier"
```


>### Semantic Types
| Column | Property | Class |
|  ----- | -------- | ----- |
| _record_identifier_uri_ | `uri` | `crm:E42_Identifier1`|
| _record_ID_ | `rdfs:label` | `crm:E42_Identifier1`|


>### Links
| From | Property | To |
|  --- | -------- | ---|
