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
- [FormGenerator](https://github.com/Stefanius67/Formgenerator/wiki/FormGenerator): Base for the form to define.
  - [XMLForm](https://github.com/Stefanius67/Formgenerator/wiki/XMLForm): If formdefinition is made inan XML file, use this class.
- [FormDiv](https://github.com/Stefanius67/Formgenerator/wiki/FormDiv): To divide the form in multiple areas (hoprizontaly or verticaly)
- [FormFieldSet](https://github.com/Stefanius67/Formgenerator/wiki/FormFieldSet): For logical sections of elements belonging together.
- [FormLine](https://github.com/Stefanius67/Formgenerator/wiki/FormLine): To arrange multiple elements within one line.

## Static elements
This group contains all elements that are needed to display texts, images or to define 
Javascript, but which are not used for interaction with the user.

These are:
- [FormButtonBox](https://github.com/Stefanius67/Formgenerator/wiki/FormButtonBox): A box containing all the buttons to submit, cancel, apply (...) the form.
- [FormHeader](https://github.com/Stefanius67/Formgenerator/wiki/FormHeader): Insert a header of any level inside of the form.
- [FormImage](https://github.com/Stefanius67/Formgenerator/wiki/FormImage): To display an image.
- [FormScript](https://github.com/Stefanius67/Formgenerator/wiki/FormScript): If some special script for the form is needed.
- [FormStatic](https://github.com/Stefanius67/Formgenerator/wiki/FormStatic): For any kind of text - (labels, info, error, hint...)

## Input elements
In this group we find all elements that are required for the interaction with the user 
for entering or changing the form data.

The simplest element is a normal <input> field, which is represented by the FormInput class. 
Although not all further input elements are based on an <input> from the HTML point of view, 
they are all based on the FormInput class in the class hierarchy.

Implemented elements:

- [FormInput](https://github.com/Stefanius67/Formgenerator/wiki/FormInput): Single line text input.
- [FormButton](https://github.com/Stefanius67/Formgenerator/wiki/FormButton): Button.
- [FormCanvas](https://github.com/Stefanius67/Formgenerator/wiki/FormCanvas): Canvas element.
- [FormCheck](https://github.com/Stefanius67/Formgenerator/wiki/FormCheck): Checkbox including pre- or suffix.
- [FormCKEdit](https://github.com/Stefanius67/Formgenerator/wiki/FormCKEdit): WYSIWYG text editor.
- [FormColor](https://github.com/Stefanius67/Formgenerator/wiki/FormColor): Input field for color values with picker.
- [FormDate](https://github.com/Stefanius67/Formgenerator/wiki/FormDate): Formated date input with validation and date picker.
- [FormFloat](https://github.com/Stefanius67/Formgenerator/wiki/FormFloat): Input for floating point values with validation.
  - [FormCur](https://github.com/Stefanius67/Formgenerator/wiki/FormCur): Extended floating point input especialy for currency values.
- [FormInt](https://github.com/Stefanius67/Formgenerator/wiki/FormInt): Integr input with validation.
- [FormRadioGroup](https://github.com/Stefanius67/Formgenerator/wiki/FormRadioGroup): Group of radio buttons (horizontally or vertically arranged).
- [FormRange](https://github.com/Stefanius67/Formgenerator/wiki/FormRange): A range slider.
- [FormSelect](https://github.com/Stefanius67/Formgenerator/wiki/FormSelect): Select box (Dropdown or list).
- [FormTextArea](https://github.com/Stefanius67/Formgenerator/wiki/FormTextArea): Multiline Textarea.
- [FormTime](https://github.com/Stefanius67/Formgenerator/wiki/FormTime): Formated time input with validation and time picker.
