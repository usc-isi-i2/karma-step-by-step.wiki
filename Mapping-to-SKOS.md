In this section we are going to map our new `language.json` dataset to SKOS.
Here is `language.json` after you import it in Karma
([larger](images/70-language-worksheet.gif)):

[[images/70-language-worksheet.gif|center|frame|]]

_Aside:_ if you are working with a relational database, it is easy to use a SQL query to retrieve the unique values in a column.

To map a controlled vocabulary to SKOS, we define a `skos:Concept` for each term in the vocabulary.
In the simplest case, we define a URI for each `skos:Concept` and a `skos:prefLabel` for each term.
I more complex cases, we may define `skos:altLabel` to record alternative labels, and if the terms are organized in a hierarchy, we define `skos:brader` and `skos:narrower` properties between them.

The first step is to define URIs for our terms.
We already defined URIs for languages, so it is critical that we use the same URIs here.
To define the URI, :arrow_down: click on the `values` column and invoke the `PyTransform` command.
Fill out the form exactly as you did before (_aside:_ you don't actually need to use the same column name, but it is good practice to be consistent):
- Enter `language_uri` in the name of the new column.
- Enter `return languageUri()` in the box for the Python script
([larger](images/71-language-uri-column.gif)):

[[images/71-language-uri-column.gif|center|frame|]]

After you :arrow_down: click `Save`, the new column appears in your worksheet
([larger](images/72-language-uri.gif)):

[[images/72-language-uri.gif|center|frame|]]

The next step is to map the `language_uri` to SKOS.
:arrow_down: Click on the column and invoke the `Set Semantic Type` command and fill out the form as follows
([larger](images/73-language-uri-semantic-type.gif)):

[[images/73-language-uri-semantic-type.gif|center|frame|]]

Note that this time we are selecting `skos:Concept` rather than `crm:E56_Language` from the list of classes.
:arrow_down: Click `Save` to record the new Semantic Type, and your screen should look like this
([larger](images/74-language-skos-concept.gif)):

[[images/74-language-skos-concept.gif|center|frame|]]

We just mapped the same URIs to two different classes.
This is exactly what we want.
When we generate RDF we will have RDF triples like the following:
```
<thesauri/language/germanlanguage> a skos:Concept .
<thesauri/language/germanlanguage> a crm:E56_Language .
```

The next step is to define the `skos:prefLabel` for our `skos:Concept`
This is easy. The label is in the values column, so all we need to do is to define a Semantic Type for it.
:arrow_down: Click on the `values` column, invoke the `Set Semantic Type` command, and fill out the form as follows
([larger](images/75-language-skos-preflabel-semantic-type.gif)):

[[images/75-language-skos-preflabel-semantic-type.gif|center|frame|]]

:arrow_down: Click `Save` to record your Semantic Type, and the mapping will now look like this
([larger](images/76-language-skos-preflabel.gif)):

[[images/76-language-skos-preflabel.gif|center|frame|]]

Perfect! We have SKOS Concepts with a URI and a `prefLabel`.
But we are not done.
It is good practice to organize your SKOS Concepts in a `skos:ConceptScheme`, so we are going to do that next.

