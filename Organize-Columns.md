Karma has features that make it easier to view mappings in the screen, namely :

- `view model using straight lines`
- `Organize Columns`

In a previous step of the tutorial, we changed the visualization of the arrows by untoggling `view model using straight lines` feature, because a `uri` link landed on top of the `P1_is_identified_by` link, making it difficult to see the sources and targets of the links. Using diagonal lines made it easier to see the source and target of all the links.

The `Organize Columns` feature is useful to reorder columns to bring related columns close to each other and to hide columns that we don't want to map to the ontology.

:arrow_down: Click on the worksheet title and select `Organize Columns`
([larger](images/35-organize-columns-1.png)):

[[images/35-organize-columns-1.png|center|frame|]]

Karma displays a window that shows the columns in our data source, organized in a hierarchy corresponding to the hierarchical structure of our source
([larger](images/36-organize-columns-title-1.png)):

[[images/36-organize-columns-title-1.png|center|frame|]]

Next to each element you will see two icons: and eye, and a `-`.

By clicking on the "-" icons, you will collapse the hierarchy.
Doing so only has effect in the `Organize Columns` dialog window: it does not collapse the columns in the worksheet. For example, I'll collapse the hierarchy of all the nested columns that I do not care about right now, namely `title` and `indexedStructure`. The resulting dialog window will be like this : ([larger](images/STLStep3Fig2.png)):

[[images/STLStep3Fig2.png|center|frame|]]

On the other hand, if you click in an "eye" icon, it will change your model, by removing the corresponding columns. For example, if you want to hide the column `title` in the worksheet, I you have to click in the "eye" icon next to it. If I do so, and move  my mouse over the thin line just above `indexedStructured`, and Karma shows a tooltip called `Title`.
This means that the source contains a `Title` column that was hidden.
:arrow_down: Click on it
([larger](images/37-organize-columns-title-2.png)):

[[images/37-organize-columns-title-2.png|center|frame|]]

The thin line expands to show that there is a `title` column with a nested column called `content`.

We'll show how this feature can be useful later on in this tutorial. For now, try it and make `title` visible again. 

Notice that "eye" icons on some columns are dimmed, 
meaning that you cannot hide them: when a column is mapped to the ontology, Karma does not allow you to hide it.

In our display, the lines lines between the classes look messy.
We can fix this by moving the `record_identifier_uri` column ahead of the `record_uri` column.
To rearrange the columns, drag the columns up and down:
:arrow_down: drag `record_identifier_uri` above `record_uri`
([larger](images/38-organize-columns-drag.gif)):

[[images/38-organize-columns-drag.gif|center|frame|]]

When you release the mouse, the columns appear in the new order
([larger](images/39-organize-columns-2.gif)):

[[images/39-organize-columns-2.gif|center|frame|]]

:arrow_down: Click `Save` to apply the changes to your worksheet
([larger](images/40-e22-model-completed.gif)):

[[images/40-e22-model-completed.gif|center|frame|]]

Now the display is neatly organized. 
The next step is to map the `title` column, but before we do that, do `Publish Model` to save our changes.
Save the R2RML file as `museum-data-model-2`. 
If you lose it, don't worry, I put a copy of it in the `models` folder of the tutorial.