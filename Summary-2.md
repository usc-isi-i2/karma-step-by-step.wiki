Here is the summary of ouf mapping so far
([larger](images/63-language-model-nice.gif)):

[[images/63-language-model-nice.gif|center|frame|]]

You can restore this mapping by re-loading the Karma page, importing the `museum-data.json` file and invoking `Apply R2RML Model`, and selecting `museum-data-model-4.txt` from the `models` folder.

## museum-data.json

### PyTransforms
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

#### _language_uri_
From column: _doc / indexedStructured / language / values_
>``` python
return languageUri()
```

#### _information_object_uri_
From column: _doc / descriptiveNonRepeating / record_ID_
>``` python
return informationObjectUri()
```


### Semantic Types
| Column | Property | Class |
|  ----- | -------- | ----- |
| _content_ | `rdfs:label` | `crm:E35_Title1`|
| _information_object_uri_ | `uri` | `crm:E73_Information_Object1`|
| _language_uri_ | `uri` | `crm:E56_Language1`|
| _record_ID_ | `rdfs:label` | `crm:E42_Identifier1`|
| _record_identifier_uri_ | `uri` | `crm:E42_Identifier1`|
| _record_title_uri_ | `uri` | `crm:E35_Title1`|
| _record_uri_ | `uri` | `crm:E22_Man-Made_Object1`|


### Links
| From | Property | To |
|  --- | -------- | ---|
| `crm:E22_Man-Made_Object1` | `crm:P102_has_title` | `crm:E35_Title1`|
| `crm:E22_Man-Made_Object1` | `crm:P128_carries` | `crm:E73_Information_Object1`|
| `crm:E22_Man-Made_Object1` | `crm:P1_is_identified_by` | `crm:E42_Identifier1`|
| `crm:E73_Information_Object1` | `crm:P72_has_language` | `crm:E56_Language1`|