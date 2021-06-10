## XMLForm
Full name:     **\SKien\Formgenerator\XMLForm**    
Parent class:    **[\SKien\Formgenerator\FormGenerator](./classes-FormGenerator)**  

---

An instance of this class is the starting point of each form.






## Constants

| Constant | Value |
|:---      |:---  |
|`E_OK`|0|
|`E_FILE_NOT_EXIST`|1|
|`E_XML_ERROR`|2|
|`E_XSD_ERROR`|3|
|`E_MISSING_ROOT`|4|
|`E_MISSING_FORM`|5|
|`E_UNKNOWN_FORM_ELEMENT`|6|
|`XML_SCHEMA`|&#039;FormGenerator.xsd&#039;|



## Overview
| Method | Description |
|:---  |:---         |
| [__construct](#__construct) |Create any kind of form element.|
| [add](#add) |Add a child to this element.|
| [addAttribute](#addattribute) |Add any attribute.|
| [addClass](#addclass) |Add additional class to element.|
| [addDiv](#adddiv) |Add a new div as child.|
| [addFieldSet](#addfieldset) |Add a new fieldset to the element.|
| [addFlags](#addflags) |Add flags to element.|
| [addLine](#addline) |Add new line to this fieldset|
| [addStyle](#addstyle) |Add any style.|
| [adjustColHeight](#adjustcolheight) |Adjust the height of the two specified columns.|
| [getConfig](#getconfig) |Get the configuration.|
| [getData](#getdata) |Get the form data.|
| [getDebugMode](#getdebugmode) |Get state of the debug mode.|
| [getErrorMsg](#geterrormsg) |Get message to error occured.|
| [getForm](#getform) |Create HTML for defined form.|
| [getScript](#getscript) |Build needed configuration for JS scripts.|
| [getStyle](#getstyle) |Build needed CSS styles.|
| [loadXML](#loadxml) |Load form from the given XML file.|
| [setAction](#setaction) |Set the action executed when submit the form.|
| [setClass](#setclass) |Set the CSS class of the element.|
| [setColWidth](#setcolwidth) |Set width for the cols included in this element.|
| [setConfig](#setconfig) |Set the configuration.|
| [setData](#setdata) |Set the form data.|
| [setDebugMode](#setdebugmode) |Sets the debug mode to output more information.|
| [setFormWidth](#setformwidth) |Set explicit width of the form.|
| [setID](#setid) |Set ID for the element.|
| [setImagePath](#setimagepath) |Set the path to images.|
| [setPlainError](#setplainerror) |Format error message as plain text (\n instead of <br/> for multiline errors)|
| [setReadOnly](#setreadonly) |Sets the whole form to readonly.|
| [setSchemaValidation](#setschemavalidation) |enable/disable the schema validation (default set to true)|
| [setTarget](#settarget) |Set the target|
| [setTitle](#settitle) |Set text for the elements title attribute.|


## Methods

### getErrorMsg

Get message to error occured.

```php
public XMLForm::getErrorMsg()
: string
```

May contain multiple lines in case of any XML formating errors.







**Return Type:** *string*





---
### loadXML

Load form from the given XML file.

```php
public XMLForm::loadXML(string $strXMLFile)
: int
```








**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `strXMLFile` | **string** |  |


**Return Type:** *int*





---
### setPlainError

Format error message as plain text (\n instead of <br/> for multiline errors)

```php
public XMLForm::setPlainError(bool $bPlainError)
: void
```








**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `bPlainError` | **bool** |  |




---
### setSchemaValidation

enable/disable the schema validation (default set to true)

```php
public XMLForm::setSchemaValidation(bool $bSchemaValidate)
: void
```








**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `bSchemaValidate` | **bool** |  |




---


## Inherited methods

### __construct

Create any kind of form element.

```php
public FormElement::__construct(int $wFlags)
```








**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `wFlags` | **int** |  |




---
### add

Add a child to this element.

```php
public FormCollection::add(\SKien\Formgenerator\FormElementInterface $oElement)
: \SKien\Formgenerator\FormElementInterface
```








**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `oElement` | **\SKien\Formgenerator\FormElementInterface** |  |


**Return Type:** *\SKien\Formgenerator\FormElementInterface*





---
### addAttribute

Add any attribute.

```php
public FormElement::addAttribute(string $strName, string $strValue = &#039;&#039;)
: void
```

If the attribute allready exist, the value will be overwritten.






**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `strName` | **string** |  |
| `strValue` | **string** |  |




---
### addClass

Add additional class to element.

```php
public FormElement::addClass(string $strClass)
: void
```

Class is added to the existing classname separated with a blank






**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `strClass` | **string** |  |




---
### addDiv

Add a new div as child.

```php
public FormCollection::addDiv(int $iWidth, int $iAlign = FormDiv::CLEAR, string $strID = &#039;&#039;)
: \SKien\Formgenerator\FormDiv
```








**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `iWidth` | **int** | width of the div in percent |
| `iAlign` | **int** | align (FormDiv::NONE, FormDiv::LEFT, FormDiv::RIGHT, FormDiv::CLEAR) |
| `strID` | **string** | ID of the div |


**Return Type:** *\SKien\Formgenerator\FormDiv*

created div element



---
### addFieldSet

Add a new fieldset to the element.

```php
public FormCollection::addFieldSet(string $strLegend, string $strID = &#039;&#039;, int $iType = FormFieldSet::TEXT)
: \SKien\Formgenerator\FormFieldSet
```








**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `strLegend` | **string** | text or image of the legend |
| `strID` | **string** |  |
| `iType` | **int** | type of the legend (FormFieldSet::TEXT or FormFieldSet::IMAGE) |


**Return Type:** *\SKien\Formgenerator\FormFieldSet*





---
### addFlags

Add flags to element.

```php
public FormElement::addFlags(int $wFlags)
: void
```








**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `wFlags` | **int** |  |




---
### addLine

Add new line to this fieldset

```php
public FormCollection::addLine(string $strLabel = &#039;&amp;nbsp;&#039;)
: \SKien\Formgenerator\FormLine
```








**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `strLabel` | **string** | (default: &#039;&amp;nbsp;&#039;) |


**Return Type:** *\SKien\Formgenerator\FormLine*





---
### addStyle

Add any style.

```php
public FormElement::addStyle(string $strName, string $strValue)
: void
```

If the attribute allready exist, the value will be overwritten.






**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `strName` | **string** |  |
| `strValue` | **string** |  |




---
### adjustColHeight

Adjust the height of the two specified columns.

```php
public FormGenerator::adjustColHeight(string $strCol1, string $strCol2)
: void
```

If we have two columns containing fieldset, the height pf both (... and the border)
usually differs dependent on the contents. To prettify the output, the height of the
smaller columns is set to the height of the bigger one.






**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `strCol1` | **string** |  |
| `strCol2` | **string** |  |




---
### getConfig

Get the configuration.

```php
public FormGenerator::getConfig()
: \SKien\Config\ConfigInterface
```









**Return Type:** *\SKien\Config\ConfigInterface*





---
### getData

Get the form data.

```php
public FormGenerator::getData()
: \SKien\Formgenerator\FormDataInterface
```









**Return Type:** *\SKien\Formgenerator\FormDataInterface*





---
### getDebugMode

Get state of the debug mode.

```php
public FormGenerator::getDebugMode()
: bool
```









**Return Type:** *bool*





---
### getForm

Create HTML for defined form.

```php
public FormGenerator::getForm()
: string
```









**Return Type:** *string*





---
### getScript

Build needed configuration for JS scripts.

```php
public FormGenerator::getScript()
: string
```

- for validation
- scripts of all childs that have own script







**Return Type:** *string*





---
### getStyle

Build needed CSS styles.

```php
public FormGenerator::getStyle()
: string
```

- body, if form width defined
- styles of all childs that have own styles







**Return Type:** *string*





---
### setAction

Set the action executed when submit the form.

```php
public FormGenerator::setAction(string $strAction)
: void
```

If not changed here, <i><b>$_SERVER['QUERY_STRING']</b></i> is used.






**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `strAction` | **string** | (default = &#039;&#039;) |




---
### setClass

Set the CSS class of the element.

```php
public FormElement::setClass(string $strClass)
: void
```

Any previously setting will be overwritten.






**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `strClass` | **string** |  |




---
### setColWidth

Set width for the cols included in this element.

```php
public FormCollection::setColWidth(array $aColWidth, string $strDim = &#039;%&#039;)
: void
```








**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `aColWidth` | **array** |  |
| `strDim` | **string** |  |




---
### setConfig

Set the configuration.

```php
public FormGenerator::setConfig(\SKien\Config\ConfigInterface $oConfig)
: void
```








**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `oConfig` | **\SKien\Config\ConfigInterface** |  |




---
### setData

Set the form data.

```php
public FormGenerator::setData(\SKien\Formgenerator\FormDataInterface $oData)
: void
```








**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `oData` | **\SKien\Formgenerator\FormDataInterface** |  |




---
### setDebugMode

Sets the debug mode to output more information.

```php
public FormGenerator::setDebugMode(bool $bDebugMode)
: void
```

Especialy for some elements, that need additional JS it can be helpfull to
turn on the debug mode.






**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `bDebugMode` | **bool** |  |




---
### setFormWidth

Set explicit width of the form.

```php
public FormGenerator::setFormWidth(int $iWidth)
: void
```








**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `iWidth` | **int** | width (-1 for default) |




---
### setID

Set ID for the element.

```php
public FormElement::setID(string $strID)
: void
```








**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `strID` | **string** |  |




---
### setImagePath

Set the path to images.

```php
public FormGenerator::setImagePath(string $strPath)
: void
```








**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `strPath` | **string** |  |




---
### setReadOnly

Sets the whole form to readonly.

```php
public FormGenerator::setReadOnly(bool $bReadOnly)
: void
```

All elements of the form set to disabled, Save/Cancel-Buttons are replaced
with Close-Button






**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `bReadOnly` | **bool** |  |




---
### setTarget

Set the target

```php
public FormGenerator::setTarget(string $strFormTarget)
: void
```








**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `strFormTarget` | **string** |  |




---
### setTitle

Set text for the elements title attribute.

```php
public FormElement::setTitle(string $strTitle)
: void
```








**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `strTitle` | **string** |  |




---


---
> 2021-06-10 using [phpDocumentor](http://www.phpdoc.org/) / Stefanius <s.kientzler@online.de>
