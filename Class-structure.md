So, I want classes to:

* hold the information needed for quickstatements
* provide methods for converting the informations to quickstatements. 

We need a way to account for item creation and update of previous items. 

## Attributes for the base class

We are going to build a class around statements for a single item. 
We need to capture the following infos: 
* Subject item ID
* Common reference for all statements 

The reference will be the same for **all** statements (that is the use case I generally have).
Then, instances of this class can be decorated with statements of interest. 

Something like 

`subject_item.state_that(property="P31", object= "Q5")`

And this gets stored in the class. A dictionary is the natural option ( `{"P31":"Q5"}`).However, a dictionary would not handle multiple statements to same property. 

Solution: store dictionary entries as a list! `{"P31":["Q5", "QX"]}` looks good. 

Now we need to think about qualifiers.  The state that function can have space for qualifiers too. 

`subject_item.state_that(property="P31", object= "Q5", qualifier_property = "P__", qualifier_object= "Q__")`

That makes it verbose, though, when adding multiple qualifiers for the same statement.

## "Loading" methods for the base class
(TBD)
## Printing methods for the class
(TBD)