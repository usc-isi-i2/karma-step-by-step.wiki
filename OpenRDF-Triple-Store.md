:arrow_down: Clicking on the `OpenRDF` link in the top right corner of the Karma screen opens a new browser window showing the OpenRDF workbench. 
Mine looks like the screenshot below. Yours is probably simpler ([larger](images/19-karmadata.gif)):

[[images/18-openrdf.gif|center|frame|OpenRDF]]

This window shows all the repositories defined on the OpenRDF triple store installed with Karma.
Mine has many repositories; yours probably has fewer.
In addition to the `SYSTEM` repository there are two repositories that Karma uses:

- `karma_models` where Karma stores the mappings/models that Karma produces when you use the `Publish Model` command. Karma uses this repository for some of the more advanced features, and unless you are a R2RML geek, you don't need to know more about it.
- `karma_data` where Karma stores the RDF that Karma produces when you use the `Publish RDF` command.
We will explore this repository in more detail below.

:arrow_down: Click on the `karma_data` link to tell OpenRDF to activate the `karma_data` repository. Notice that the URL  changes to select the repository ([larger](20-excom-context.gif)):

[[images/19-karmadata.gif|center|frame|OpenRDF]]

:arrow_down: Click on the `Contexts` on the navigation panel on the left.
The resulting view shows all the contexts defined in the `karma_data` repository.
Find `<http://ex.com/museum-data_json>` (or the context you defined when you published your RDF) and :arrow_down: click on it.
OpenRDF will show the RDF in this context ([larger](https://github.com/InformationIntegrationGroup/karma-step-by-step/wiki/images/20-excom-context.gif)):

[[images/20-excom-context.gif|center|frame|OpenRDF]]

You will see the "identifier" triples that Karma produces from the mapping you defined earlier.
You can click around to browse the data, and you can also test SPARQL queries.
