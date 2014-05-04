Now that we have our new column `record_identifier_uri`, we are going to specify that it represents the URI for our `E42_Identifier`.
:arrow_down: Click on the `record_identifier_uri` column heading and invoke the `Set Semantic Type` command.
I get the following screen, where the first suggestion is the correct one ([larger](images/11-semantic-type-for-record-identifier-uri.png)):

[[images/11-semantic-type-for-record-identifier-uri.png|center|frame|Semantic Type for record_identifier_uri]]

:arrow_down: Click on the first checkbox to select `uri of crm:E42_Identifier1` and then :arrow_down: click `Save'.
Your screen should now look like this ([larger](images/12-e42-identifier-complete.png)):

[[images/12-e42-identifier-complete.png|center|frame|E42_Identifier complete]]

Note that this Semantic Type looks a bit different. The arrow is green and the label is `uri`. This indicates that the column contains URIs for the RDF triples, and the values will be used in the subject position of the triple. The other semantic type `label` will be used for the predicate and object position of the triples: `rdfs:label` is the predicate, and the values in the column will be the objects.

This is a good time to save our work.