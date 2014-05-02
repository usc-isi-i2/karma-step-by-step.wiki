URIs are unique identifiers for the subjects of RDF triples. 
In most cases we want to assign each subject of our RDF triples a URI because otherwise Karma will assign to it a 'blank node', and we typically don't want that.

Karma allows you to define new columns of data based on values from existing columns. To do that, you need to define a small Python script. If you don't know Python, don't worry. In this tutorial I will give you all the Python scripts you need to type to create the model. Also, Python is so popular now that you can always find examples using Google.

Let's get on with it. Click on `record_ID` and select `PyTransform`:

[[images/08-pytransform.png|center|frame|Invoke PyTransform]]

Karma shows a dialog for you to define a Python script to create a new column. 
It is similar to defining a formula in a spreadsheet, but in Karma the script will apply to all the rows of your worksheet.
The following screenshot shows the `PyTransform` after I filled it in the way we want ([larger](images/09-pytransform.png)):

[[images/09-pytransform.png|center|frame|PyTransform for E42_Identifier]]

Here is what you need to do:
- Click on `Name of new column:` because we want to define a new column to hold the URIs.
- Enter `record_identifier_uri` in the name of the new column. I like to name my columns in lowercase, and give them the suffix `_uri` when they hold URIs (you can name it whatever you want).
- Type `return "object/"+getValue("record_ID")+"/identifier"` in the box.
- Click `Preview results for top 5 rows` to see what your script does in the first five rows.

