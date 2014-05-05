In this module we are going to map the `title` column to the ontology and in the process illustrate additional features of the `Set Semantic Type` command.

The first thing to know is that Semantic Types are defined for the leaf columns of hierarchical sources.
In our dataset, titles of the artworks are in the `content` column nested under the `title` column, so you need to :arrow_down: click on the `content` column to invoke the `Set Semantic Type` command.
Go ahead 
([larger](images/41-set-semantic-type-menu.gif)):

[[images/41-set-semantic-type-menu.gif|center|frame|]]

Karma shows the `Set Semantic Type` dialog for the `content` column
([larger](images/42-set-semantic-type-1.gif)):

[[images/42-set-semantic-type-1.gif|center|frame|]]

None of the suggestions are correct.
Our `content` column contains the titles of artworks, and Karma is only suggesting URIs.
We need to add a new row to the `Semantic Types` list where we can specify a property and a class.
To do so, :arrow_down: click on `Add Synonym Semantic Type` and in the new row that appears, :arrow_down: click on the `Edit` button.

_Aside:_  `Add Synonym Semantic Type` is not the best name for the command that adds a new row. We will fix this in a future release.
 
Now your dialog should look like this
([larger](images/43-set-semantic-type-2.gif)):

[[images/43-set-semantic-type-2.gif|center|frame|]]

On the left side is a panel to specify a `Property` and on the right is a panel to specify a `Class`.
Our column is about "title", and I know that there is a class in the CRM ontology for titles, but I don't remember its name.
I can search for it by typing `title` in the type-in box for `Class`.

:arrow_down: Click in the type-in box for `Class` and start typing `title`. After a few characters, the list filters down and shows `crm:E35_Title`
([larger](images/44-set-semantic-type-3.gif)):

[[images/44-set-semantic-type-3.gif|center|frame|]]

:arrow_down: Click on `crm:E35_Title`
([larger](images/45-set-semantic-type-4.gif)):

[[images/45-set-semantic-type-4.gif|center|frame|]]

The panel below property changes showing the compatible properties.
We want to use `rdfs:label` as the property.
:arrow_down: Click in the type-in box for `Property` and start typing `label`
([larger](images/46a-set-semantic-type-5.gif)):

[[images/46a-set-semantic-type-5.gif|center|frame|]]

The list quickly filters down and shows the `rdfs:label` property that we want.
:arrow_down: Click on it
([larger](images/46b-set-semantic-type-6.gif)):

[[images/46b-set-semantic-type-6.gif|center|frame|]]

Now the `Set Semantic Type` dialog shows the property and class that we want, namely `rdfs:label` of `crmE35_Title`.
:arrow_down: Click the `Save` button to record the Semantic Type
([larger](images/47-title-mapping-1.gif)):

[[images/47-title-mapping-1.gif|center|frame|]]

`E35_Title` appears in the model, and Karma adds the `P102_has_title` between `E42_Identifier` and our new `E35_Title` class.
This is not quite correct because the link source should be `E22_Man-Made-_Object`.
This is easy to fix: :arrow_down: click on the `P102_has_title` link and select `Change From`
([larger](images/48-change-from.gif)):

[[images/48-change-from.gif|center|frame|]]

Now :arrow_down: click on `E22_Man-Made-_Object` and the :arrow_down: click `Save` to record the change
([larger](images/49-change-from-e22.gif)):

[[images/49-change-from-e22.gif|center|frame|]]

The mapping is now correct
([larger](images/50-title-mapping-correct.gif)):

[[images/50-title-mapping-correct.gif|center|frame|]]

But we are not finished with "title".
It is a good idea to assign a URI to every class, so we ought to assign a URI to `E35_Title`.
Use the `PyTransform` command to do this:

1. :arrow_down: Click on column `record_ID` and select `PyTransform`.
1. :arrow_down: Click on `Name of new column` and give it name `record_title_uri`.
1. :arrow_down: Type `return "object/"+getValue("record_ID")+"/title"`
1. :arrow_down: Click `Preview results for top 5 rows` to see what your script does in the first five rows.

Your `PyTransform` screen should look like this
([larger](images/51-pytransform-title-uri.gif)):

[[images/51-pytransform-title-uri.gif|center|frame|]]

:arrow_down: Click `Save` to apply the `PyTransform`
([larger](images/52-title-uri-column.gif)):

[[images/52-title-uri-column.gif|center|frame|]]

The `record-title-uri` now needs a Semantic Type. 
:arrow_down: Click on the `record-title-uri` label and select `Set Semantic Type`
([larger](images/53-title-uri-semantic-type.gif)):

[[images/53-title-uri-semantic-type.gif|center|frame|]]

None of Karma's suggestion is correct, so let's edit the third one (`uri of crm:E55_Type1 (add)`), where we only need to edit the class name.
:arrow_down: Click `Edit`, then :arrow_down: click on the type-in box and start typing `title`
([larger](images/54-title-uri-semantic-type-filter.gif)):

[[images/54-title-uri-semantic-type-filter.gif|center|frame|]]

The list quickly narrows down to show `crm:E35_Title1` and `crm:E35_Title2 (add)`.
:arrow_down: Click on `crm:E35_Title1` as this is the one you have on the screen. 
Clicking on `crm:E35_Title2 (add)` would allow you to create a new `E35_Title2` on the screen, which we don't want in this case.

:arrow_down: Click `Save` to record the Semantic Type
([larger](images/55-mapping-e35-title.gif)):

[[images/55-mapping-e35-title.gif|center|frame|]]

The model is correct, but a bit messy.
Practice using `Organize Columns` to make it look like this
([larger](images/56-mapping-e35-title-organized.gif)):

[[images/56-mapping-e35-title-organized.gif|center|frame|]]

Finish up by publishing your model and saving a copy for later.
If you want to get back to this step, my saved my published model as `museum-data-model-3.txt` in the `models` folder.
