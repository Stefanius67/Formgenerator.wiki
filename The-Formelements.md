There are in generall three different kinds of elements:
- [Collections](#Collections)
- [Static elements](#Static-elements)
- [Input elements](#Input-elements)

## Collections
Collections are elements that are used to build up the structure of the form.
They can hold any count of child elements of any kind to arrange the form in cols, 
fieldsets and lines. 

The `FormGenerator` class itself is also a collection element since it is the starting 
point for each form.

The abstract class `FormCollection` is defined as the starting point for all collections.

It contains all the functions required to define a hierarchical structure with 
parent-child relationships 

## Static elements
This group contains all elements that are needed to display texts, images or to define 
Javascript, but which are not used for interaction with the user. 

## Input elements
In this group we find all elements that are required for the interaction with the user 
for entering or changing the form data.