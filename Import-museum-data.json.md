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