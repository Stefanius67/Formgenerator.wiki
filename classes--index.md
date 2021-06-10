---
# Formgenerator
---

## Namespaces


### \SKien\Formgenerator

#### Classes

| Class | Description |
|---    |---          |
| [AbstractFormData](./classes-AbstractFormData) | Abstract class representing data for the FormGenerator.|
| [ArrayFormData](./classes-ArrayFormData) | Data Class for the FormGenerator that can be initialized with arrays.|
| [FormButton](./classes-FormButton) | HTML form button element (inpt type=&quot;button&quot;)|
| [FormButtonBox](./classes-FormButtonBox) | Button-Box with standard buttons to control the form.|
| [FormCKEdit](./classes-FormCKEdit) | WYSIWYG - HTML input using CKEditor.|
| [FormCanvas](./classes-FormCanvas) | Canvas element.|
| [FormCheck](./classes-FormCheck) | Checkbox input field.|
| [FormCollection](./classes-FormCollection) | Base-class for all elements that can have child elements.|
| [FormColor](./classes-FormColor) | Element to select Color.|
| [FormCur](./classes-FormCur) | Input field for currency value.|
| [FormDate](./classes-FormDate) | Input field for date value.|
| [FormDiv](./classes-FormDiv) | Represents a &lt;div&gt; inside of the form.|
| [FormElement](./classes-FormElement) | Base-class for all elements of a form.|
| [FormFieldSet](./classes-FormFieldSet) | Class to create fieldset as parent of lines.|
| [FormFlags](./classes-FormFlags) | Class to handle all the different flags to control the form elements.|
| [FormFloat](./classes-FormFloat) | Input field for float value.|
| [FormGenerator](./classes-FormGenerator) | An instance of this class is the starting point of each form.|
| [FormHeader](./classes-FormHeader) | Class to display a header line inside of the form.|
| [FormImage](./classes-FormImage) | Element to display image inside of a form.|
| [FormInput](./classes-FormInput) | Base-class for all elements intended to get user input.|
| [FormInt](./classes-FormInt) | Input element for integer value.|
| [FormLine](./classes-FormLine) | Class to create a line starting with label.|
| [FormRadioGroup](./classes-FormRadioGroup) | Radiogroup input.|
| [FormRange](./classes-FormRange) | Range slider element|
| [FormScript](./classes-FormScript) | Class to insert a script tag inside of the form.|
| [FormSelect](./classes-FormSelect) | HTML select element.|
| [FormStatic](./classes-FormStatic) | Static Text element.|
| [FormTextArea](./classes-FormTextArea) | Text Area element.|
| [FormTime](./classes-FormTime) | Input field for time value.|
| [NullFormData](./classes-NullFormData) | Empty FormData used to initialize FormGenerator Data member.|
| [XMLForm](./classes-XMLForm) | An instance of this class is the starting point of each form.|


#### Traits

| Trait | Description |
|---    |---          |
| [XMLHelper](./classes/SKien/Formgenerator/XMLHelper.md) | Trait containing some Helper to generate the Form from XML-File|



#### Interfaces

| Interface | Description |
|---    |---          |
| [FormDataInterface](./classes/SKien/Formgenerator/FormDataInterface.md) | Interface that must be implementet by the Data object that is passed<br />as form data to the formgenerator|
| [FormElementInterface](./classes/SKien/Formgenerator/FormElementInterface.md) | Interface all elements of a form have to implement.|



---
> 2021-06-10 using [phpDocumentor](http://www.phpdoc.org/) / Stefanius <s.kientzler@online.de>
