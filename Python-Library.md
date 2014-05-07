When mapping collections of related sources, one often needs to define the same URIs over and over.
For example, suppose we have multiple files with `Record_ID`. In an earlier step, we defined the URI for `Record_ID` using the following expression:
```
return "object/"+getValue("record_ID")
```
We need to make sure that we generate the URIs consistently, so in each file where we define the corresponding `PyTransform` we have to type-in the same expression.
This can get tedious if the expression is more complex, and it can also lead to errors and maintenance issues.

Karma allows you to define a library of Python transformations that makes it convenient to share `PyTransforms`.
Here is how it is set up on my machine.
Let's start at the user home folder:
``` bash
szeke:~ szekely> cd ~
```
Now go to the `karma` folder:
``` bash
szeke:~ szekely> cd karma
szeke:karma szekely> ls
AlignmentGraph		UserPrefs		history
CRF_Models		UserUploadedFiles	preloaded-ontologies
JSON			datasets		python
README.md		documentation
```
There is a `python` folder there. Put your Python scripts there:
``` bash
szeke:karma szekely> cd python/
szeke:python szekely> ls
museum.py
```
In that directory you see `museum.py`. 
That is where I put all the Python scripts for this tutorial.
You can have multiple files and name them as you wish.

Here are the contents of `museum.py`:
``` python
def recordUri():
	return "record/"+getValue("record_ID")

def recordIdentifierUri():
	return recordUri()+"/identifier"

def titleUri():
	return recordUri()+"/title"

def informationObjectUri():
	return recordUri()+"/informationobject"

def languageUri():
	if getValue("values"):
  		return "thesauri/language/"+getValue("values").lower().replace(' ','')

def objectTypeUri():
	return "thesauri/objecttype/"+getValue("values").lower().replace(' ','')
```

In the next step we will use the functions defined in this library.