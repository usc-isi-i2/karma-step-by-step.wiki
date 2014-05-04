The `Publish RDF` command converts the data in your worksheet into RDF according the mapping you defined. 
You can invoke the `Publish RDF` command at any time to take a look at the RDF that Karma produces.
`Publish RDF` will produce RDF for all the data you imported to your worksheet, even if it is not visible on the screen. 
If you have a very large data source you can import part of it into your worksheet to help you define the mapping and when you are finished, you can apply the mapping in batch/offline mode to the whole dataset (see [batch mode](https://github.com/InformationIntegrationGroup/Web-Karma/wiki/Batch-Mode) in the Karma documentation).

:arrow_down: Click on the name of your source to invoke the `Publish RDF` command ([larger](https://github.com/InformationIntegrationGroup/karma-step-by-step/wiki/images/15-publish-rdf-menu.gif)):

[[images/15-publish-rdf-menu.gif|center|frame|Publish RDF command]]

When you invoke the `Publish RDF` command, Karma shows a dialogue that allows you to load the generated RDF directly in a triple store.
If you only care about the raw RDF file, don't worry about the arguments and :arrow_down: click `Publish`. 

[[images/16-publish-rdf-dialog.gif|center|frame|Publish RDF command]]

Here are the arguments to the `Publish RDF` command:

- **RDF Namespace** is the base URI for relative URIs. In our tutorial we defined relative URIs such as `<object/siris_jul_64838/identifier>`. Here is our chance to tell the triple store the base of the URI to make it an absolute URI. You can use whatever base URI you want; I chose `http://ex.com/`
- **RDF Prefix** is the prefix we want to use for our URIs. You can use whatever prefix you want; I chose `ex`.
- **SPARQL End Point** is the URL for a SPQRQL endpoint where you want to load your RDF. 
Karma comes with a built-in [OpenRDF Sesame](http://www.openrdf.org/) triple store, and in this tutorial we will use this triple store, so don't change the default. You can use other triple stores as long as they support the [Sesame REST Api](http://openrdf.callimachus.net/sesame/2.7/docs/system.docbook?view#The_Sesame_REST_HTTP_Protocol).
- **Use existing context** allows you to partition your triple store repository in different contexts (also known as graphs). You can choose an existing context, or create a new one. In this tutorial you will create a new context for your data.
- **Create new context** is where you type in an identifier for your new context. The identifier has to be a URI. You can use whatever URI you want. I chose `http://ex.com/museum-data_json`.
- The next options are self explanatory: you can replace the old data in the context with the data you are about to publish, or you can add to it.
- **Add Inverse Properties** ignore this option as we are deprecating support for it.

When you :arrow_down: click `Publish` two actions will happen.

1. Karma will show a link to your RDF file as shown below. You can click it to download the RDF file and save it wherever you want.
[[images/17-rdf-link.png|center|frame|Publish RDF command]]
1. Karma will load the data in the triple store according to the setting you provided.
You can access the triple store by clicking on the `OpenRDF` link in the top right corner of the Karma screen.

The next page [OpenRDF Triple Store](OpenRDF-Triple-Store) has a small introduction to OpenRDF. If you are curious about it, take a look, otherwise, take a break and then proceed to the next module  where we explore additional Karma features.