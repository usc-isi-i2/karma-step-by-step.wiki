In this module we will exercise two Karma features to make it easier to view mappings in the screen

- `view model using straight lines`
- `Organize Columns`

In the previous step of the tutorial we added the `P1_is_identified_by` link and it landed on top of the `uri` link we had before, making it difficult to see the sources and targets of the links.

Karma has an option to display the links using diagonal lines.
:arrow_down: Click on the worksheet title and deselect `view model using straight lines`
([larger](images/33-view-model-using-straight-lines-1.gif)):

[[images/33-view-model-using-straight-lines-1.gif|center|frame|]]

Now Karma displays the mapping using diagonal lines, making it easier to see the source and target of all the links
([larger](images/34-view-model-using-straight-lines-2.gif)):

[[images/34-view-model-using-straight-lines-2.gif|center|frame|]]

The `Organize Columns` feature is useful to reorder columns to bring related columns close to each other and to hide columns that we don't want to map to the ontology.

:arrow_down: Click on the worksheet title and select `Organize Columns`
([larger](images/35-organize-columns-1.gif)):

[[images/35-organize-columns-1.gif|center|frame|]]

Karma displays a window that shows the columns in our data source, organized in a hierarchy corresponding to the hierarchical structure of our source
([larger](images/36-organize-columns-title-1.gif)):

[[images/36-organize-columns-title-1.gif|center|frame|]]

I moved my mouse over the thin line just above `indexedStructured`, and Karma shows a tooltip called `Title`.
This means that the source contains a `Title` column that was hidden.
:arrow_down: Click on it
([larger](images/37-organize-columns-title-2.gif)):

[[images/37-organize-columns-title-2.gif|center|frame|]]

The thin line expands to show that there is a `title` column with a nested column called `content`.
You can hide it again by clicking on the "eye". Try it and then make it visible again.

The "eye" icons on some columns are dimmed, 
meaning that you cannot hide them: when a column is mapped to the ontology, Karma does not allow you to hide it.

You can also click on the "-" icons to collapse the hierarchy.
Doing so only has effect in the `Organize Columns` dialog, and does not collapse the columns in the worksheet.
If you want to hide columns in the worksheet you have to close their eyes.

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