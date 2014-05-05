So far we mapped the `Record_ID` and the `title` columns to produce the following mapping
([larger](images/56-mapping-e35-title-organized.gif)):

[[images/56-mapping-e35-title-organized.gif|center|frame|]]

We saved the R2RML model in `museum-data-model-3.txt`, which contains the following information (in a machine readable format):

>### PyTransforms
#### _record_identifier_uri_
From column: _doc / descriptiveNonRepeating / record_ID_
>``` python
return "object/"+getValue("record_ID")+"/identifier"
```

#### _record_uri_
From column: _doc / descriptiveNonRepeating / record_ID_
>``` python
return "object/"+getValue("record_ID")
```

#### _record_title_uri_
From column: _doc / descriptiveNonRepeating / record_ID_
>``` python
return "object/"+getValue("record_ID")+"/title"
```


>### Semantic Types
| Column | Property | Class |
|  ----- | -------- | ----- |
| _record_identifier_uri_ | `http://isi.edu/integration/karma/dev#classLink` | `http://www.cidoc-crm.org/cidoc-crm/E42_Identifier1`|
| _record_ID_ | `http://www.w3.org/2000/01/rdf-schema#label` | `http://www.cidoc-crm.org/cidoc-crm/E42_Identifier1`|
| _record_uri_ | `http://isi.edu/integration/karma/dev#classLink` | `http://www.cidoc-crm.org/cidoc-crm/E22_Man-Made_Object1`|
| _content_ | `http://www.w3.org/2000/01/rdf-schema#label` | `http://www.cidoc-crm.org/cidoc-crm/E35_Title1`|
| _record_title_uri_ | `http://isi.edu/integration/karma/dev#classLink` | `http://www.cidoc-crm.org/cidoc-crm/E35_Title1`|


>### Links
| From | Property | To |
|  --- | -------- | ---|
| `crm:E22_Man-Made_Object1` | `http://www.cidoc-crm.org/cidoc-crm/P102_has_title` | `crm:E35_Title1`|
| `crm:E22_Man-Made_Object1` | `http://www.cidoc-crm.org/cidoc-crm/P1_is_identified_by` | `crm:E42_Identifier1`|