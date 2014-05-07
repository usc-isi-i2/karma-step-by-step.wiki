Our `museum-data.json` file has a `language` column that specifies the language for records about books, songs, etc. Many entries are empty. When we map this column we have to be careful to generate RDF triples only for the non-empty entries.

We are going to model the language using the CRM `E56_Language` class.
We can add the class first and then define it's URI, but this time we are going to define the URI first.

The list of different languages come from a controlled vocabulary.
I don't have the complete list of languages, but it does not matter. 
With Karma we can infer the controlled vocabulary from the data and define a thesaurus for it.

The first step is to decide on the URI scheme for thesauri.
Typically, datasets use several controlled vocabularies, so we are going to use URIs like the following.
```
thesauri/language/dakotalanguage
``` 
The `thesauri/` prefix indicates that the URI belongs to a controlled vocabulary.
The `language/` part indicates that the term belongs to a controlled vocabulary that we are calling "language".
The `dakotalanguage` part is the URI suffix for a particular language.

Our task now is to define these URIs in Karma.
You've done this several times before.
:arrow_down: Click on the `values` heading under the `language` column to invoke `PyTransform`.

_Aside:_ Remember that `PyTransform` is available for the lowest-level columns in your worksheet. 
In this case, because a record can have multiple languages, the language is inside a `values` column nested within the `language` column.

Fill in the `PyTransform` dialog as follows:
- Enter `language_uri` in the name of the new column.
- Enter `return languageUri()` in the box for the Python script
([larger](images/57-language-uri.gif)):

[[images/57-language-uri.gif|center|frame|]]

`languageUri()` is a function in our `museum.py` library of Python functions for this project. 
It is defined as follows:
``` Python
def languageUri():
	if getValue("values"):
  		return "thesauri/language/"+getValue("values").lower().replace(' ','')
```
We use an `if` statement to test whether the `values` column has a value.
If it does, then we concatenate `"thesauri/language/"` with a cleaned-up representation of value of the `values` column.
We use the `lower` function to convert the text to lowercase, and then use the `replace` function to remove spaces.

_Aside:_ In a production system we would do additional cleanup to remove special characters and consolidate minor variations in spelling.

Our `languageUri()` will transform `Dakota language` into 
`thesauri/language/dakotalanguage`

When you are done with the `PyTransform`, :arrow_down: click `Save` and let's proceed to define the Semantic Type for `language_uri`as shown below
([larger](images/58-language-uri-semantic-type.gif)):

[[images/58-language-uri-semantic-type.gif|center|frame|]]

After filling out the Semantic Type dialog, :arrow_down: click `Save`.
Karma will add it to the mapping, but we need to change the incoming `P1i_identifies` link to `E56_Language1`.

This is going to be a bit complicated because CRM is complicated (or precise). In CRM, man-made objects don't have a language, so we are not allowed to have a link from `E22_Man-made_Object` to `E56_Language`.
Man-made objects can carry an information object, and this information object can have a language.
So, we need to introduce an `E73_Information_Object`.

This is easy to do in Karma.
:arrow_down: Click on `P1i_identifies`, select `Change From` and fill out the dialog as follows
([larger](images/59-e56-language-link.gif)):

[[images/59-e56-language-link.gif|center|frame|]]

After filling out the `Change From` dialog, :arrow_down: click `Save` and your model will look like this
([larger](images/59a-after-language-link.gif)):

[[images/59a-after-language-link.gif|center|frame|]]

The links are not correct. We need a link from `E22_Man-made_Object` to our new `E73_Information_Object`.
:arrow_down: Click on `E73_Information_Object`, select `Add Incoming Link` and fill out the form as follows
([larger](images/60-e73-information-object-link.gif)):

[[images/60-e73-information-object-link.gif|center|frame|]]

Note that when you select `E22_Man-made_Object` in the `From Class` section, the `P128_carries` property appears in the section for `Compatible Properties`.
This is always a good indication that you are using the ontology as it was intended.
Not all ontologies are as well designed as CRM, so often the correct property is in the `All Properties` section.

When you are done filling out the form, :arrow_down: click `Save` and the for language now looks good: all the classes are connected the way we want 
([larger](images/60a-after-information-object-link.gif)):

[[images/60a-after-information-object-link.gif|center|frame|]]

_Aside:_ Karma automatically deleted the `P1i_identifies` link that we had in a previous version of the mapping because it realized that we don't need this link anymore.

The mapping for language is not complete:

1. We defined the URI for our language thesaurus, but we didn't define the thesaurus yet: we will define the thesaurus using SKOS later.
1. Our `E73_Information_Object` doesn't have a URI, so when we generate RDF it will produce a blank nodes, and we rather make a URI for every node.

Let's tackle the second issue first.
Our `E73_Information_Object` is associated with the man-made object, so we will define it's URI based on `Record_ID`.
:arrow_down: Click on the `record_ID` column, and select `PyTransform`.
Fill out the form as follows:
- Enter `information_object_uri` in the name of the new column.
- Enter `return informationObjectUri()` in the box for the Python script
([larger](images/61-information-object-uri.gif)):

[[images/61-information-object-uri.gif|center|frame|]]

The mapping of language is now half-complete. We modeled the language of the different records, but we still need to define the thesaurus
([larger](images/62-language-model.gif)):

[[images/62-language-model.gif|center|frame|]]

My model looks a bit messy, so I am going to `Organize Columns` before we tackle the SKOS model
([larger](images/63-language-model-nice.gif)):

[[images/63-language-model-nice.gif|center|frame|]]


