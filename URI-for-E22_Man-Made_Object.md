In the previous steps we mapped the `record_ID` column to a `crm:E42_Identifier`.
In the next steps we will specify that the `record_ID` corresponds to a man-made object.

There are multiple ways to do this.
We could first add `crm:E22_Man-Made_Object` to the model and then define a URI for it.
Here we will do it the other way around, first specify the URI and then adjust the model.

To define the URI, we will use the `Pytransform` command on the `record_URI` column.
Click on the heading for the `record_ID` column, and then select the `PyTransform` command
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

Click `Save` in the `PyTransform` screen to apply the transformation. 
Your screen will have the new `record_uri` column as the second column.
([larger](images/26-record-uri.gif)):

[[images/26-record-uri.gif|center|frame|record_uri added to the worksheet]]

_Aside: _ on my screen I clicked on the cell in the second row. Karma shows me a box to edit the value, and in case the value is too long to view in the cells I would be able to see the whole value in the popup box.


([larger](images/27-uri-of-e22-man-made-object.gif)):

[[images/27-uri-of-e22-man-made-object.gif|center|frame|]]



([larger](images/28-e22-man-made-object-default.gif)):

[[images/28-e22-man-made-object-default.gif|center|frame|]]





([larger](images/.gif)):

[[images/.gif|center|frame|]]


