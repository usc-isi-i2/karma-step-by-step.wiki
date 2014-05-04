In the previous steps you updated Karma and relaunched it, so you should be looking at the main Karma screen ([larger](https://github.com/InformationIntegrationGroup/karma-step-by-step/wiki/images/21-updated-karma.gif)):

[[images/21-updated-karma.gif|center|frame|Karma home screen]]

Typically, when we update the Karma master version, we bump up the version number. That is the little number after the "Karma" label: on mine it is version `v2.005`.
When you have questions for us, please let us know what version you are running. We may have already fixed your problem in a more recent release.

Let's get back to the tutorial. 
Click `Import`, select `From File` and open the `museum-data.json` file from the `datasets` folder ([larger](images/22-museum-data.gif)):

[[images/22-museum-data.gif|center|frame|museum-data.json screen]]

To get the mapping/model back you need to use the `Apply R2RML Model` command. 
:arrow_down: Click on the worksheet title, and select `Apply R2RML Model` from the menu ([larger](images/23-apply-r2rml-model.gif)):

[[images/23-apply-r2rml-model.gif|center|frame|Apply R2RML Model]]

Find the mapping/model file you saved in the [[Save-Your-Work]] step.
In case you cannot find it, I put a copy of this file in the `models` folder of the tutorial: open `museum-data-model-1.txt`.
Karma will re-apply all the commands that build the mapping/model, and if all goes well, your screen should look like this ([larger](images/24-restored-model.gif)):

[[images/24-restored-model.gif|center|frame|Restored Model]]

Your `E42_Identifier` is back!

_Aside:_ you can apply a previously published model to any file that has the same structure as the file that you used to define the model in the first place.

In the next steps we will flesh out the model.