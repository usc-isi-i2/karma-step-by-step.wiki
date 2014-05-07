Here is the summary of our language thesaurus mapping.
The mapping looks like this
([larger](images/84-language-scheme-with-label.gif)):

[[images/84-language-scheme-with-label.gif|center|frame|]]

You can restore this mapping by re-loading the Karma page, importing the language.json file and invoking Apply R2RML Model, and selecting language-model-2.txt from the models folder.

### PyTransforms
#### _language_uri_
From column: _doc / indexedStructured / language / values_
>``` python
return languageUri()
```


### Semantic Types
| Column | Property | Class |
|  ----- | -------- | ----- |
| _language_uri_ | `uri` | `skos:Concept1`|
| _scheme_name_ | `rdfs:label` | `skos:ConceptScheme1`|
| _scheme_uri_ | `uri` | `skos:ConceptScheme1`|
| _values_ | `skos:prefLabel` | `skos:Concept1`|


### Links
| From | Property | To |
|  --- | -------- | ---|
| `skos:Concept1` | `skos:inScheme` | `skos:ConceptScheme1`|