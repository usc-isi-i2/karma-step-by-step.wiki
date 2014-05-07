We are going to define our language thesaurus in two steps.
First, we are going to construct a dataset that contains all the languages defined in the original datasets.
Then, we are going to import the new dataset in Karma and map it to [SKOS](http://www.w3.org/TR/skos-reference/).

To get started, reload the Karma page in your browser and import the `museum-data.json` file.
Your screen should look like this
([larger](images/64-museum-data-json.gif)):

[[images/64-museum-data-json.gif|center|frame|]]

The first step is to create a simplified dataset where we only keep the language column.
You can do this with the `Organize Columns` command. 
Hide every column except `language`.
Your screen should now look like this
([larger](images/65-project-language.gif)):

[[images/65-project-language.gif|center|frame|]]

So far, we hid the columns we don't need, but they are still in the dataset.
To construct a new dataset with just this column we are going to use the `Save as JSON` command.
:arrow_down: Click on the worksheet name and select `Save as JSON` from the menu
([larger](images/66-save-json-menu.gif)):

[[images/66-save-json-menu.gif|center|frame|]]

`Save as JSON` will create a new dataset, discarding all the hidden columns.
Karma prompts to as whether you just want to create the dataset, and whether in addition you want to import it in Karma as a new worksheet.
We are simply going to create the dataset, so :arrow_down: click on `No, just Export as JSON`
([larger](images/67-save-json-dialog.gif)):

[[images/67-save-json-dialog.gif|center|frame|]]

Karma will create the new dataset, and show a link to it that you can use to download the JSON file you just created
([larger](images/68-json-link.gif)):

[[images/68-json-link.gif|center|frame|]]

:arrow_down: Click on the link to download the file and then save it.
I saved mine as `language.json` and I put a copy in the `datasets` folder so you can find mine if you misplace yours.

Then, reload the Karma page to obtain a fresh version of Karma and import the `language.json` file we just created
([larger](images/69-load-language-json.gif)):

[[images/69-load-language-json.gif|center|frame|]]

_Aside:_ it is not necessary to reload Karma to do the next step. 
You could have loaded it as a second worksheet in your workspace.
I am asking you to reload Karma so that we don't get confused about which worksheet we are working on (they both look very similar).

In the next step we are going to map this file to SKOS.
