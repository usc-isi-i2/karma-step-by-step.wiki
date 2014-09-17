URIs are unique identifiers for the subjects of RDF triples. 
In most cases we want to assign each subject of our RDF triples a URI because otherwise Karma will assign to it a 'blank node', and we typically don't want that.

Karma allows you to define new columns of data based on values from existing columns. To do that, you need to define a small Python script. If you don't know Python, don't worry. In this tutorial I will give you all the Python scripts you need to type to create the model. Also, Python is so popular now that you can always find examples using Google.

Let's get on with it. :arrow_down: Click on `record_ID` and select `PyTransform`:

[[images/08-pytransform.png|center|frame|Invoke PyTransform]]

Karma shows a dialog for you to define a Python script to create a new column. 
It is similar to defining a formula in a spreadsheet, but in Karma the script will apply to all the rows of your worksheet.
The following screenshot shows the `PyTransform` after I filled it in the way we want ([larger](images/09-pytransform.png)):

[[images/09-pytransform.png|center|frame|PyTransform for E42_Identifier]]

Here is what you need to do:
- :arrow_down: Click on `Name of new column:` because we want to define a new column to hold the URIs.
- Enter `record_identifier_uri` in the name of the new column. I like to name my columns in lowercase, and give them the suffix `_uri` when they hold URIs (you can name it whatever you want).
- Type `return "object/"+getValue("record_ID")+"/identifier"` in the box.
- :arrow_down: Click `Preview results for top 5 rows` to see what your script does in the first five rows.

This script creates a relative URI, i.e., it does not start with `http`. In Karma there is no need to define absolute URIs because you can define the prefix when you load the RDF in your triple store.

The convention I followed here is to use the prefix `object` because our `E42_Identifier` is for an object in the museum collection. Then I appended the value of `record_ID` (this is what `getValue("record_ID")` does), and then I appended the suffix `identifier` to record that this is the URI for the identifier of the object. Later we will define URIs for other features of an object and use different suffixes (you can define URIs in whatever way you want).

If I was doing this for real, I would include additional Python instructions to put everything in lowercase and do other cleanups. I am keeping things simple for the tutorial.

After you :arrow_down: click `Save`, your screen should look like this ([larger](images/10-record-identifier-uri-column.png)):

[[images/10-record-identifier-uri-column.png|center|frame|New column for URI for E42_Identifier]]

Notice that we have a new column called `record_identifier_uri` with our URIs. To highlight it is an added color, it is displayed in a different color. You can move the mouse over them and a tooltip will show the complete value of the cell.

Aside: suppose you have no idea how to concatenate strings in Python. Type `python concatenate strings` in Google: the top 3 hits are good tutorials on how to do it. For me, stackoverflow.com always has a good easy to understand answer.

The next step is to define a new Semantic Type to map our new `record_identifier_uri` column to the `E42_Identifier`.