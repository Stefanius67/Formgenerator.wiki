<a name="xmlform"></a>
Full name:     **\SKien\Formgenerator\XMLForm**    
Parent class:    **[\SKien\Formgenerator\FormGenerator](./Class-FormGenerator)**  

---

### An instance of this class is the starting point of each form based on XML definition.




**See Also:**
- [\SKien\Formgenerator\FormGenerator](Class-FormGenerator)



## Constants

| Constant  | Description |
|:---       |:---  |
|<a name="e_ok">`E_OK`|no xml/xsd error occurred|
|<a name="e_file_not_exist">`E_FILE_NOT_EXIST`|the specified file does not exist|
|<a name="e_xml_error">`E_XML_ERROR`|any xml syntax error|
|<a name="e_xsd_error">`E_XSD_ERROR`|error while xsd schema validation|
|<a name="e_missing_root">`E_MISSING_ROOT`|the root element &lt;FormGenerator&gt; is missing|
|<a name="e_missing_form">`E_MISSING_FORM`|no &lt;Form&gt; element found|
|<a name="e_unknown_form_element">`E_UNKNOWN_FORM_ELEMENT`|an unknown form element found|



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
public XMLForm::getErrorMsg() : string

```
May contain multiple lines in case of any XML formating errors.


**Return Type:** *string*



[[go to top]](#xmlform)

---
### loadXML
Load form from the given XML file.

```php
public XMLForm::loadXML(string $strXMLFile) : int

```


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `strXMLFile` | **string**  |  |

**Return Type:** *int*



[[go to top]](#xmlform)

---
### setPlainError
Format error message as plain text (\n instead of <br/> for multiline errors)

```php
public XMLForm::setPlainError(bool $bPlainError) : void

```


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `bPlainError` | **bool**  |  |


[[go to top]](#xmlform)

---
### setSchemaValidation
enable/disable the schema validation (default set to true)

```php
public XMLForm::setSchemaValidation(bool $bSchemaValidate) : void

```


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `bSchemaValidate` | **bool**  |  |


[[go to top]](#xmlform)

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
| `wFlags` | **int**  | any combination of FormFlag constants |


**See Also:**
- [\SKien\Formgenerator\FormFlags](Class-FormFlags)

[[go to top]](#xmlform)

---
### add
Add a child to this element.

```php
public FormCollection::add(\SKien\Formgenerator\FormElementInterface $oElement) : \SKien\Formgenerator\FormElementInterface

```
Some properties of the element to add (parent, tabindex, ...) are changed/set
with the call of this method.

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `oElement` | **\SKien\Formgenerator\FormElementInterface**  | element to add |

**Return Type:** *\SKien\Formgenerator\FormElementInterface*

added element

[[go to top]](#xmlform)

---
### addAttribute
Add any attribute.

```php
public FormElement::addAttribute(string $strName, string $strValue = '') : void

```
Attributes with null value are ignored!
If the attribute allready exist, the value will be overwritten.

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `strName` | **string**  | attribute name |
| `strValue` | **string**  | attribute value |


[[go to top]](#xmlform)

---
### addClass
Add additional class to element.

```php
public FormElement::addClass(string $strClass) : void

```
Class is added to the existing classname separated with a blank

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `strClass` | **string**  |  |


[[go to top]](#xmlform)

---
### addDiv
Add a new div as child.

```php
public FormCollection::addDiv(int $iWidth, int $iAlign = FormDiv::CLEAR, string $strID = '') : \SKien\Formgenerator\FormDiv

```


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `iWidth` | **int**  | width of the div in percent |
| `iAlign` | **int**  | align (`FormDiv::NONE`, `FormDiv::LEFT`, `FormDiv::RIGHT`, `FormDiv::CLEAR`) |
| `strID` | **string**  | ID of the div |

**Return Type:** *\SKien\Formgenerator\FormDiv*

created div element

**See Also:**
- [\SKien\Formgenerator\FormDiv](Class-FormDiv)

[[go to top]](#xmlform)

---
### addFieldSet
Add a new fieldset to the element.

```php
public FormCollection::addFieldSet(string $strLegend, string $strID = '', int $iType = FormFieldSet::TEXT) : \SKien\Formgenerator\FormFieldSet

```


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `strLegend` | **string**  | text or image of the legend |
| `strID` | **string**  | ID of the fieldset |
| `iType` | **int**  | type of the legend (FormFieldSet::TEXT or FormFieldSet::IMAGE) |

**Return Type:** *\SKien\Formgenerator\FormFieldSet*



**See Also:**
- [\SKien\Formgenerator\FormFieldSet](Class-FormFieldSet)

[[go to top]](#xmlform)

---
### addFlags
Add flags to element.

```php
public FormElement::addFlags(int $wFlags) : void

```


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `wFlags` | **int**  |  |


[[go to top]](#xmlform)

---
### addLine
Add new line to this fieldset

```php
public FormCollection::addLine(string $strLabel = '&nbsp;') : \SKien\Formgenerator\FormLine

```


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `strLabel` | **string**  | (default: '&nbsp;') |

**Return Type:** *\SKien\Formgenerator\FormLine*



**See Also:**
- [\SKien\Formgenerator\FormLine](Class-FormLine)

[[go to top]](#xmlform)

---
### addStyle
Add any style.

```php
public FormElement::addStyle(string $strName, string $strValue) : void

```
If the style allready exist, the value will be overwritten.

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `strName` | **string**  | style |
| `strValue` | **string**  | value |


[[go to top]](#xmlform)

---
### adjustColHeight
Adjust the height of the two specified columns.

```php
public FormGenerator::adjustColHeight(string $strCol1, string $strCol2) : void

```
If we have two columns containing fieldset, the height pf both (... and the border)
usually differs dependent on the contents. To prettify the output, the height of the
smaller columns is set to the height of the bigger one.

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `strCol1` | **string**  |  |
| `strCol2` | **string**  |  |


[[go to top]](#xmlform)

---
### getConfig
Get the configuration.

```php
public FormGenerator::getConfig() : \SKien\Config\ConfigInterface

```



**Return Type:** *\SKien\Config\ConfigInterface*



[[go to top]](#xmlform)

---
### getData
Get the form data.

```php
public FormGenerator::getData() : \SKien\Formgenerator\FormDataInterface

```



**Return Type:** *\SKien\Formgenerator\FormDataInterface*



[[go to top]](#xmlform)

---
### getDebugMode
Get state of the debug mode.

```php
public FormGenerator::getDebugMode() : bool

```



**Return Type:** *bool*



[[go to top]](#xmlform)

---
### getForm
Create HTML for defined form.

```php
public FormGenerator::getForm() : string

```



**Return Type:** *string*



[[go to top]](#xmlform)

---
### getScript
Build needed configuration for JS scripts.

```php
public FormGenerator::getScript() : string

```
- for validation
- scripts of all childs that have own script


**Return Type:** *string*



[[go to top]](#xmlform)

---
### getStyle
Build needed CSS styles.

```php
public FormGenerator::getStyle() : string

```
- body, if form width defined
- styles of all childs that have own styles


**Return Type:** *string*



[[go to top]](#xmlform)

---
### setAction
Set the action executed when submit the form.

```php
public FormGenerator::setAction(string $strAction) : void

```
If not changed here, <i><b>$_SERVER['QUERY_STRING']</b></i> is used.

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `strAction` | **string**  | (default = '') |


[[go to top]](#xmlform)

---
### setClass
Set the CSS class of the element.

```php
public FormElement::setClass(string $strClass) : void

```
Any previously setting will be overwritten.

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `strClass` | **string**  |  |


[[go to top]](#xmlform)

---
### setColWidth
Set width for the cols included in this element.

```php
public FormCollection::setColWidth(array $aColWidth, string $strDim = '%') : void

```
> <b>Note:</b><br/>
If the colwidth is not set for a collection, the element tries to get
these settings from its parent element. If no colwidth is set there,
the system continues with the next parent element until the property
is set or the form generator element is reached.

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `aColWidth` | **array**  | numeric array of width for each col |
| `strDim` | **string**  | dimension of the width values ('%', 'px', 'em') |


[[go to top]](#xmlform)

---
### setConfig
Set the configuration.

```php
public FormGenerator::setConfig(\SKien\Config\ConfigInterface $oConfig) : void

```


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `oConfig` | **\SKien\Config\ConfigInterface**  |  |


[[go to top]](#xmlform)

---
### setData
Set the form data.

```php
public FormGenerator::setData(\SKien\Formgenerator\FormDataInterface $oData) : void

```


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `oData` | **\SKien\Formgenerator\FormDataInterface**  |  |


[[go to top]](#xmlform)

---
### setDebugMode
Sets the debug mode to output more information.

```php
public FormGenerator::setDebugMode(bool $bDebugMode) : void

```
Especialy for some elements, that need additional JS it can be helpfull to
turn on the debug mode.

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `bDebugMode` | **bool**  |  |


[[go to top]](#xmlform)

---
### setFormWidth
Set explicit width of the form.

```php
public FormGenerator::setFormWidth(int $iWidth) : void

```


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `iWidth` | **int**  | width (-1 for default) |


[[go to top]](#xmlform)

---
### setID
Set ID for the element.

```php
public FormElement::setID(string $strID) : void

```


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `strID` | **string**  |  |


[[go to top]](#xmlform)

---
### setImagePath
Set the path to images.

```php
public FormGenerator::setImagePath(string $strPath) : void

```


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `strPath` | **string**  |  |


[[go to top]](#xmlform)

---
### setReadOnly
Sets the whole form to readonly.

```php
public FormGenerator::setReadOnly(bool $bReadOnly) : void

```
All elements of the form set to disabled, Save/Cancel-Buttons are replaced
with Close-Button

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `bReadOnly` | **bool**  |  |


[[go to top]](#xmlform)

---
### setTarget
Set the target

```php
public FormGenerator::setTarget(string $strFormTarget) : void

```


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `strFormTarget` | **string**  |  |


[[go to top]](#xmlform)

---
### setTitle
Set text for the elements title attribute.

```php
public FormElement::setTitle(string $strTitle) : void

```


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `strTitle` | **string**  |  |


[[go to top]](#xmlform)

---

