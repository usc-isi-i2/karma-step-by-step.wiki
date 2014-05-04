Karma suggested connecting `E42_Identifier` with `E22_Man-Made_Object` using the `P130_shows_features_of` property.
We want to replace this property by one that goes **from**  `E22_Man-Made_Object` **to** `E42_Identifier`.
In Karma you do this by adding a new link, and you have two choices:

1. Add an incoming link to `E42_Identifier`.
1. Add an outgoing link from `E22_Man-Made_Object`.

Let's use the second option. 
:arrow_down: Click on `E22_Man-Made_Object` and select `Add Outgoing Link` 
([larger](images/29-add-outgoing-link-0-menu.gif)):

[[images/29-add-outgoing-link-0-menu.gif|center|frame|Add Outgoing Link]]

Karma shows a dialog to specify an outgoing link from `E22_Man-Made_Object`
([larger](images/29-add-outgoing-link-1.gif)):

[[images/29-add-outgoing-link-1.gif|center|frame|Add Outgoing Link dialog]]

We are starting from `E22_Man-Made_Object`.
In the left part of the dialog you specify the target (`To Class`) of the link, and on the right part you specify the `Property` you want to use.

Let's look at `To Class`. 
You see two panels on the screen:

1. `Classes in Model` shows the classes that already exist on your screen.
If the target of our link is already in the model, you can select it from this panel.
1. `All Classes` shows all the classes in the ontologies you loaded in Karma.
When you select a class from this list, Karma will add a new class to your model.

There are also two panels below `Property`:

1. `Compatible Properties` shows properties whose domain and range are compatible for your choice of source and destination classes. 
1. `All Properties` shows the list of all properties in the ontology.
When a property is missing a domain or range declaration it will appear in this list.

For our dataset, we want the link to go to `E42_Identifier`, so :arrow_down: click on it
([larger](images/30-add-outgoing-link-2.gif)):

[[images/30-add-outgoing-link-2.gif|center|frame|Add Outgoing Link dialog]]

After you select `E42_Identifier`, the list in `Compatible Properties` shrinks to include only the properties compatible with `E22_Man-Made_Object` and `E42_Identifier`.
The first property, `crm:P1_is_identified_by` is the property we want, so :arrow_down: click on it.

You can also type in the boxes and Karma uses auto-completion to filter down the lists as you type.
Give it a try. :arrow_down: Click inside the `Property` type-in box, erase what's there and start typing.
Try typing `p1`, and also try `id`.
It is pretty handy to look for properties and classes in large ontologies.

When you are done experimenting with the type-in box, make sure you select `crm:P1_is_identified_by` and then click :arrow_down: `Save` to add your outgoing link
([larger](images/31-add-outgoing-link-3.gif)):

[[images/31-add-outgoing-link-3.gif|center|frame|Add Outgoing Link dialog]]

After you click `Save`, Karma adds the `crm:P1_is_identified_by` to your model
([larger](images/32-e22-man-made-object-correct.gif)):

[[images/32-e22-man-made-object-correct.gif|center|frame|Model with P1_is_identified_by]]

The `E22` class is now at the top because Karma prefers to show the model with the arrows going down.
The link **you** just added is in blue to indicate that **you added it explicitly**.
In contrast, the `P130_` link that Karma had added by default was in black.
Note that after you added your `P1` link, Karma removed the `P130_` link it had added because it is no longer needed to connect the `E22_` and `E42_` classes.
Karma will never remove blue links automatically because those are the links you added.
If you want them gone, you have to click on them and delete them.

_Aside 1:_ the CRM ontology uses convenient codes such as `E22_` and `P130_` as prefixes to the classes and properties. When the context is clear, I will use these prefixes instead of the full, longer names.

_Aside 2:_ Karma adds a number suffix to classes and properties, e.g., `E22_Man-Made_Object1` instead of just `E22_Man-Made_Object`.
These suffixes allow you to add more than one copy of a class to the model.
For example, if your source had information about an artwork and other artworks related to it you would have `E22_Man-Made_Object1` for the main artwork and `E22_Man-Made_Object2` for the artworks related to it.
We will see examples of this later.

First, let's take a small detour to fix the layout so that the two arrows from `E22_` don't overlap.