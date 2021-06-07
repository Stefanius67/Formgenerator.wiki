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

Available Collections:
- [FormGenerator](): Base for the form to define.
  - [XMLForm](): If formdefinition is made inan XML file, use this class.
- [FormDiv](): To divide the form in multiple areas (hoprizontaly or verticaly)
- [FormFieldSet](): For logical sections of elements belonging together.
- [FormLine](): To arrange multiple elements within one line.

## Static elements
This group contains all elements that are needed to display texts, images or to define 
Javascript, but which are not used for interaction with the user.

These are:
- [FormButtonBox](): A box containing all the buttons to submit, cancel, apply (...) the form.
- [FormHeader](): Insert a header of any level inside of the form.
- [FormImage](): To display an image.
- [FormScript](): If some special script for the form is needed.
- [FormStatic](): For any kind of text - (labels, info, error, hint...)

## Input elements
In this group we find all elements that are required for the interaction with the user 
for entering or changing the form data.

The simplest element is a normal <input> field, which is represented by the FormInput class. 
Although not all further input elements are based on an <input> from the HTML point of view, 
they are all based on the FormInput class in the class hierarchy.

Implemented elements:

- [FormInput](): Single line text input.
- [FormButton](): Button.
- [FormCanvas](): Canvas element.
- [FormCheck](): Checkbox including pre- or suffix.
- [FormCKEdit](): WYSIWYG text editor.
- [FormColor](): Input field for color values with picker.
- [FormDate](): Formated date input with validation and date picker.
- [FormFloat](): Input for floating point values with validation.
  - [FormCur](): Extended floating point input especialy for currency values.
- [FormInt](): Integr input with validation.
- [FormRadioGroup](): Group of radio buttons (horizontally or vertically arranged).
- [FormRange](): A range slider.
- [FormSelect](): Select box (Dropdown or list).
- [FormTextArea](): Multiline Textarea.
- [FormTime](): Formated time input with validation and time picker.
