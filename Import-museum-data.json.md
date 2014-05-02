Karma can import a variety of file formats. In this tutorial you will use a JSON file.

Use the `Import` command:

[[images/02-import-command.png|center|frame|Import a museum-data.json]]

Locate the `museum-data.json` file in the `datasets` folder in your `karma` folder in your home directory and open it:
- Karma identifies the file as a JSON file. Click `Next`.
- You can import a small portion of a large file, but let's import the whole file, so type `0` in the `Objects to import` and click `Import`.

Your screen will look like this:

[[images/03-import-museum-data.png|center|frame|museum-data.json]]

The screen has several parts:
- The `Command History` shows all the commands you invoked and allows you to undo and redo.
- The worksheet area has two parts.
    - The top part in blue has the schema of your file. If you are curious, open the `museum-data.json` file in the browser so you can see how the worksheet corresponds to the structure of the JSON file. The file consists of an array of `doc`. Each object in the array has two attributes, `descriptiveNonRepeating` and `indexedStructured`, and so on.
    - The bottom part shows the data.

Scroll to the bottom of the worksheet. You will see `66 additional records, load more...`. Karma is only showing you part of the data on the browser, and you can ask Karma to show you more. However, all the commands you invoke operate on all the data you loaded, even if it is not visible on the screen.

However, if you had a really huge file and only imported a limited number of objects, then your commands operate only in the objects you loaded. To operate on the whole dataset you can use Karma in batch mode (see [the Karma documentation](https://github.com/InformationIntegrationGroup/Web-Karma/wiki/Batch-Mode)).

In the next step we are going to map this file to CIDOC CRM.