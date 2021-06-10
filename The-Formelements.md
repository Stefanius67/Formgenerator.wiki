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
- [FormGenerator](./classes-FormGenerator): Base for the form to define.
  - [XMLForm](./classes-XMLForm): If formdefinition is made inan XML file, use this class.
- [FormDiv](./classes-FormDiv): To divide the form in multiple areas (hoprizontaly or verticaly)
- [FormFieldSet](./classes-FormFieldSet): For logical sections of elements belonging together.
- [FormLine](./classes-FormLine): To arrange multiple elements within one line.

## Static elements
This group contains all elements that are needed to display texts, images or to define 
Javascript, but which are not used for interaction with the user.

These are:
- [FormButtonBox](./classes-FormButtonBox): A box containing all the buttons to submit, cancel, apply (...) the form.
- [FormHeader](./classes-FormHeader): Insert a header of any level inside of the form.
- [FormImage](./classes-FormImage): To display an image.
- [FormScript](./classes-FormScript): If some special script for the form is needed.
- [FormStatic](./classes-FormStatic): For any kind of text - (labels, info, error, hint...)

## Input elements
In this group we find all elements that are required for the interaction with the user 
for entering or changing the form data.

The simplest element is a normal <input> field, which is represented by the FormInput class. 
Although not all further input elements are based on an <input> from the HTML point of view, 
they are all based on the FormInput class in the class hierarchy.

Implemented elements:

- [FormInput](./classes-FormInput): Single line text input.
- [FormButton](./classes-FormButton): Button.
- [FormCanvas](./classes-FormCanvas): Canvas element.
- [FormCheck](./classes-FormCheck): Checkbox including pre- or suffix.
- [FormCKEdit](./classes-FormCKEdit): WYSIWYG text editor.
- [FormColor](./classes-FormColor): Input field for color values with picker.
- [FormDate](./classes-FormDate): Formated date input with validation and date picker.
- [FormFloat](./classes-FormFloat): Input for floating point values with validation.
  - [FormCur](./classes-FormCur): Extended floating point input especialy for currency values.
- [FormInt](./classes-FormInt): Integr input with validation.
- [FormRadioGroup](./classes-FormRadioGroup): Group of radio buttons (horizontally or vertically arranged).
- [FormRange](./classes-FormRange): A range slider.
- [FormSelect](./classes-FormSelect): Select box (Dropdown or list).
- [FormTextArea](./classes-FormTextArea): Multiline Textarea.
- [FormTime](./classes-FormTime): Formated time input with validation and time picker.
