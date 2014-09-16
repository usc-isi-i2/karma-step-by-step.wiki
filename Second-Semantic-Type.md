Now that we have our new column `record_identifier_uri`, we are going to specify that it represents the URI for our `E42_Identifier`.
:arrow_down: Click on the `record_identifier_uri` column heading and invoke the `Set Semantic Type` command. I get the following screen, where Karma provides me suggestions based on the training it has had ([larger](images/karmaStep7-Fig1.png)). 

#old name of the picture - you can rename if you want
#[[images/11-semantic-type-for-record-identifier-uri.png|center|frame|Semantic Type for record_identifier_uri]]
[[images/karmaStep7-Fig1.png|center|frame|Semantic Type for record_identifier_uri]]

I want to map the column as an URI of class `crm:E42_Identifier1`. So :arrow_down: Click on the second checkbox to select `uri of Class` and then :arrow_down: click `Edit' to specify the `E42_Identifier` class. You can type the whole class name, or simply part of its name (E42) and Karma will provide suggestions for you (([larger](images/karmaStep7-Fig2.png)). :arrow_down: click `Save' after completing the class name.

[[images/karmaStep7-Fig2.png|center|frame|Semantic Type for record_identifier_uri]]

Your screen should now look like this ([larger](images/12-e42-identifier-complete.png)):

[[images/12-e42-identifier-complete.png|center|frame|E42_Identifier complete]]

Note that this Semantic Type looks a bit different. The arrow is green and the label is `uri`. This indicates that the column contains URIs for the RDF triples, and the values will be used in the subject position of the triple. The other semantic type `label` will be used for the predicate and object position of the triples: `rdfs:label` is the predicate, and the values in the column will be the objects.

This is a good time to save our work.