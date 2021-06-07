The package is structured with the following class hierarchy:

<img src="https://raw.githubusercontent.com/Stefanius67/Formgenerator/main/doc/Formgenerator.svg" alt="Formgenerator"/>

### The Formelements <a name="The-FormElements"/>

#### FormElementInterface <a name="FormElementInterface"/>
This is the basic interface on which all available elements are based.

#### FormElement <a name="FormElement"/>
The abstract class contains all methods that are needed by each of the available 
elements.

#### FormCollection <a name="FormCollection"/>
This abstract class ist the base for all structural elements and can hold any count 
of child elements of any element class to arrange the form elements in cols, fieldsets 
and lines. The FormGenerator class itself is also a collection element since it is 
the starting point for each form.
