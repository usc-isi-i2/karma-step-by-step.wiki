A SKOS Concept Scheme is a group of related SKOS Concepts.
We are going to add a `skos:ConceptScheme` class to the mapping we have so far, which currently looks as follows
([larger](images/76-language-skos-preflabel.gif)):

[[images/76-language-skos-preflabel.gif|center|frame|]]

The first step is to add an outgoing link from `skos:Concept` to link it with the `skos:ConceptScheme` it belongs to.
:arrow_down: Click on `skos:Concept` and select `Add Outgoing Link` from the menu.
Then, fill out the form as follows
([larger](images/77-language-skos-scheme-link.gif)):

[[images/77-language-skos-scheme-link.gif|center|frame|]]

:arrow_down: Click `Save` to record the new link, and your screen will looks like this
([larger](images/78-language-skos-scheme.gif)):

[[images/78-language-skos-scheme.gif|center|frame|]]

Our `skos:Concept` now has an `inScheme` link to a `ConceptScheme`.
But we are not done. 
Our `ConceptScheme` needs a URI.
In all the previous cases when we defined URIs, there was a column that we could `PyTransform` into a URI.
This time there is no such column, so we are going to add one.

Given that we are adding a column, we might as well populate it with the URI we want for the Concept Scheme so that we don't have to do a `PyTransform`.
Our source is hierarchical, containing a top level `doc`, nested inside it is a `indexedStructured`, and nested inside it is `language` and finally `values`. 
We can add the new column at any level of this hierarchy and it would produce the same end result.

We are going to add the new column at the top level so that we only create one cell for it. You will see what I mean.
:arrow_down: Click on `doc` and select `Add Column` from the menu
([larger](images/79-language-add-column.gif)):

[[images/79-language-add-column.gif|center|frame|]]

Karma shows a form where you can specify the name of your column and a default value for filling in all the cells in the new column.
Fill out the form as follows:
- Name the column `scheme_uri` (you can use whatever name you want).
- Specify `thesauri/language` as the default value
([larger](images/80-language-fill-column.gif)):

[[images/80-language-fill-column.gif|center|frame|]]

You can use whatever URI you want to identify your Concept Scheme. 
However, it is good practice to use the URI of the prefix of every Concept in your scheme.
We had used URIs such as `thesauri/language/siksikalanguage` for our languages, so we are using `thesauri/language` as the URI for the corresponding Concept Scheme.

:arrow_down: Click `Save` to add the new column, and the screen will look like this
([larger](images/81-language-scheme-column-added.gif)):

[[images/81-language-scheme-column-added.gif|center|frame|]]

The next step is to map the new `scheme_uri` column to SKOS.
As always, we do this using `Set Semantic Type`. :arrow_down: Click on `scheme_uri`, select `Set Semantic Type` and fill out the form as follows
([larger](images/82-language-scheme-semantic-type.gif)):

[[images/82-language-scheme-semantic-type.gif|center|frame|]]

:arrow_down: Click `Save` to record your Semantic Type, and the screen will look like this
([larger](images/83-language-scheme-mapped.gif)):

[[images/83-language-scheme-mapped.gif|center|frame|]]

Now the mapping is complete.
I will leave it as an exercise to add a new column to record the name of the thesaurus and to map it to `rdfs:label`
([larger](images/84-language-scheme-with-label.gif)):

[[images/84-language-scheme-with-label.gif|center|frame|]]