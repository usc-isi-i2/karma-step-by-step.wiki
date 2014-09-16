A Semantic Type defines the mapping from a column in your data to a class or a property on your ontology.
We are using the [CRM Ontology](http://www.cidoc-crm.org/comprehensive_intro.html). The docs are daunting, but Karma makes it pretty easy to do the mapping. Let's start with the `record_ID` column.

:arrow_down: Click on the `record_ID` heading and select `Set Semantic Type`:

[[images/05-invoke-semantic-type.png|center|frame|Invoke Semantic Type]]

Karma shows you a dialog to define the Semantic Type for `record_ID`
Karma has a learning module to suggest possible Semantic Types for columns based on Semantic Types that you defined previously (your screen may look different from mine depending on what you did with Karma previously):

([larger](images/06-semantic-type-dialog.png))
[[images/06-semantic-type-dialog.png|center|frame|Semantic Type dialog]]

Hopefully, you will get the same dialog as I did, and in mine the first option is correct.
We want to map the `record_ID` column to the `rdfs:label` of a `crm:E42_Identifier`.
This means that, for example, the value in the first cell `siris_arc_20944` is the label of an identifier object. So, :arrow_down: click on the first checkbox and and then :arrow_down: click `Save`.

If all goes well, your screen will look like this ([larger](images/07-e42-label.png)):

[[images/07-e42-label.png|center|frame|E42 Semantic Type]]

Since this is the first time you are using Karma, most probably it will have no specific suggestions for you. So your screen probably will look like below:

[[images/karmaStep5-Fig2.png|center|frame|General Mapping Options]]

Karma presents two generic mapping options: map as a URI of a Class, or as a Property of a Class. By changing an existing option, you can create your own semantic type. You want to state that `record_ID` column is  the property `rdfs:label` of class `crm:E42_Identifier`. So, :arrow_down: click on the second checkbox (Property of a Class) and then :arrow_down: click on `Edit`.


Now you can type the name of the property and the name of the class you want. As a convenience, you can partially type the names of the property/class you are looking for, and Karma will provide you with suggestions. For example, you can type only `label` in the property box, and `E42`in the Class box, and then you can select among the suggestions.  :arrow_down: Click on `rdfs:label` for property, and :arrow_down: click on `crm:E42_Identifier`for class, and then :arrow_down: click on `Save`. You will learn more details on how to define Semantic Types later.  

[[images/karmaStep5-Fig3.png|center|frame|Selecting a property and a class]] 

The next step is to define the URI for our `E42_Identifier`