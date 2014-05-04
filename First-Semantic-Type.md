A Semantic Type defines the mapping from a column in your data to a class or a property on your ontology.
We are using the [CRM Ontology](http://www.cidoc-crm.org/comprehensive_intro.html). The docs are daunting, but Karma makes it pretty easy to do the mapping. Let's start with the `record_ID` column.

:arrow_down: Click on the `record_ID` heading and select `Set Semantic Type`:

[[images/05-invoke-semantic-type.png|center|frame|Invoke Semantic Type]]

Karma shows you a dialog to define the Semantic Type for `record_ID`
Karma has a learning module to suggest possible Semantic Types for columns based on Semantic Types that you defined previously (your screen may look different from mine depending on what you did with Karma previously):

([larger](https://github.com/InformationIntegrationGroup/karma-step-by-step/wiki/images/06-semantic-type-dialog.png))
[[images/06-semantic-type-dialog.png|center|frame|Semantic Type dialog]]

Hopefully, you will get the same dialog as I did, and in mine the first option is correct.
We want to map the `record_ID` column to the `rdfs:label` of a `crm:E42_Identifier`.
This means that, for example, the value in the first cell `siris_arc_20944` is the label of an identifier object. So, :arrow_down: click on the first checkbox and and then :arrow_down: click `Save`.

If all goes well, your screen will look like this ([larger](images/07-e42-label.png)):

[[images/07-e42-label.png|center|frame|E42 Semantic Type]]

If for some reason your Semantic Type dialog didn't contain the correct option, skip this step, and later you will learn how to define your own Semantic Types.

The next step is to define the URI for our `E42_Identifier`