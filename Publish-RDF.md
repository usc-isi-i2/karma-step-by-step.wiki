The `Publish RDF` command converts the data in your worksheet into RDF according the mapping you defined. 
You can invoke the `Publish RDF` command at any time to take a look at the RDF that Karma produces.
`Publish RDF` will produce RDF for all the data you imported to your worksheet, even if it is not visible on the screen. 
If you have a very large data source you can import part of it into your worksheet to help you define the mapping and when you are finished, you can apply the mapping in batch/offline mode to the whole dataset (see [batch mode](https://github.com/InformationIntegrationGroup/Web-Karma/wiki/Batch-Mode) in the Karma documentation).

Click on the name of your source to invoke the `Publish RDF` command ([larger](https://github.com/InformationIntegrationGroup/karma-step-by-step/wiki/images/15-publish-rdf-menu.gif)):

[[images/15-publish-rdf-menu.gif|center|frame|Publish RDF command]]

When you invoke the `Publish RDF` command, Karma shows a dialogue that allows you to load the generated RDF directly in a triple store.
If you only care about the raw RDF file, don't worry about the arguments and click `Publish`. 

[[images/16-publish-rdf-dialog.gif|center|frame|Publish RDF command]]

Here are the arguments to the `Publish RDF` command:

- **RDF Namespace** is the base URI for relative URIs. In our tutorial we defined relative URIs such as `<object/siris_jul_64838/identifier>`. Here is our chance to tell the triple store the base of the URI to make it an absolute URI. You can use whatever base URI you want; I chose `http://ex.com/`
- **RDF Prefix** is the prefix we want to use for our URIs. You can use whatever prefix you want; I chose `ex`.
- **SPARQL End Point** is the URL for a SPQRQL endpoint where you want to load your RDF. 
Karma comes with a built-in [OpenRDF Sesame](http://www.openrdf.org/) triple store, and in this tutorial we will use this triple store, so don't change the default. You can use other triple stores as long as they support the [Sesame REST Api](http://openrdf.callimachus.net/sesame/2.7/docs/system.docbook?view#The_Sesame_REST_HTTP_Protocol).

[[images/17-rdf-link.png|center|frame|Publish RDF command]]
