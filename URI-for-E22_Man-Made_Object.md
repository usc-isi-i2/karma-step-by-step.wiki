In the previous steps we mapped the `record_ID` column to a `crm:E42_Identifier`.
In the next steps we will specify that the `record_ID` corresponds to a man-made object.

There are multiple ways to do this.
We could first add `crm:E22_Man-Made_Object` to the model and then define a URI for it.
Here we will do it the other way around: first specify the URI and then adjust the model.

To define the URI, we will use the `Pytransform` command on the `record_URI` column.
:arrow_down: Click on the heading for the `record_ID` column, and then select the `PyTransform` command
([larger](images/25-pytransform-record-uri.gif)):

[[images/25-pytransform-record-uri.gif|center|frame|PyTransform for record_uri]]

You need to specify the name of the new column and the Python script:
- Use `record_uri` for the new column, as this column will hold the URI for records. `object_uri` would also be an appropriate name. 
- The Python code is `return "object/"+getValue("record_ID")`

Contrast the URI for records with the URI for identifiers:
- Sample URI of records: `object/siris_arc_209447`
- Sample URI of identifiers: `object/siris_arc_209447/identifier`

You see the scheme. It is good practice to follow a systematic scheme like this one.
In a later step you will see how we define the URI for title objects.

:arrow_down: Click `Save` in the `PyTransform` screen to apply the transformation. 
Your screen will have the new `record_uri` column as the second column
([larger](images/26-record-uri.png)):

[[images/26-record-uri.png|center|frame|record_uri added to the worksheet]]

_Aside:_ on my screen I clicked on the cell in the second row. Karma shows me a box to edit the value, and if the value is too long to view in the cells I would be able to see the whole value in the popup box.

The next step is to map the new `record_uri` column to our ontology.
To map a column to the ontology we always use the `Set Semantic Type` command, so :arrow_down: click on the `record_uri` column and select `Set Semantic Type`.
Karma shows the screen to define Semantic Types
([larger](images/27-uri-of-e22-man-made-object.png)):

[[images/27-uri-of-e22-man-made-object.png|center|frame|]]

Karma is still unable to provide me a correct suggestion, so you can edit one of the available ones. So :arrow_down: click on the checkbox of the first suggestion `uri of crm:E42_Identifier` (or the last one `uri of Class`) and then :arrow_down: click `Edit` to change the class name. You can type part of the class name, say man-made, and Karma will find the right class for you. :arrow_down: click on `crm:E22_Man-Made_Object` and then :arrow_down: `Save`. ([larger](images/STLStep1Fig4.png))

[[images/STLStep1Fig4.png|center|frame|]]

Now the `E22_Man-Made_Object` appears in the model, and it is connected to the `record_uri` column`, as well as to other elements of the model.([larger](images/28-e22-man-made-object-default.png))

[[images/28-e22-man-made-object-default.png|center|frame|]]

As there are some lines superposed, let us change the visualization mode such that you can see clearly all the connections. Karma has an option to display the links using diagonal lines.
:arrow_down: Click on the worksheet title and deselect `view model using straight lines`
([larger](images/images/STLStep1Fig6.png)):

[[images/STLStep1Fig6.png|center|frame|]]

Now Karma displays the mapping using diagonal lines, making it easier to see the source and target of all the links ([larger](images/STLStep1Fig7.png)):

[[images/STLStep1Fig7.png|center|frame|]]

Now you can see that in addition to the mapping of `record_uri` as an `uri of crm:E22_Man-Made_Object`, Karma automatically connected the new `crm:E22_Man-Made_Object` to the `E42_Identifier` that we had previously added to our model. Karma used the `P130_shows_features_of` property in the CRM ontology to connect the two classes.

Even though the domain and range of `P130_shows_features_of` is consistent with the two classes you have in the ontology (see [CRM documentation fpr P130](http://www.cidoc-crm.org/html/5.0.4/cidoc-crm.html#P130)), this is not the property that correctly models the information we have in our worksheet.

In the next section we will adjust the model to use the appropriate property.


