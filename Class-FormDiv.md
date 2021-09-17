<a name="formdiv"></a>
Full name:     **\SKien\Formgenerator\FormDiv**    
Parent class:    **[\SKien\Formgenerator\FormCollection](./Class-FormCollection)**  

---

### Represents a &lt;div&gt; inside of the form.

Div's can be used to arrange some fieldset horizontally or to group some
elements for JS hide/show operations.

An example of arranging two div / fieldsets horizontally and adjusting the
height of the two can be found in ColumnForm.php and ColumnFormXML.php in
the example directory.




## Constants

| Constant  | Description |
|:---       |:---  |
|<a name="none">`NONE`|'normal' div with no float style|
|<a name="clear">`CLEAR`|Use `CLEAR` div after one or more floating divs|
|<a name="left">`LEFT`|Left floating div|
|<a name="right">`RIGHT`|Right floating div|



## Overview
| Method | Description |
|:---  |:---         |
| [__construct](#__construct) |Create a Div element.|
| [add](#add) |Add a child to this element.|
| [addAttribute](#addattribute) |Add any attribute.|
| [addClass](#addclass) |Add additional class to element.|
| [addDiv](#adddiv) |Add a new div as child.|
| [addFieldSet](#addfieldset) |Add a new fieldset to the element.|
| [addFlags](#addflags) |Add flags to element.|
| [addLine](#addline) |Add new line to this fieldset|
| [addStyle](#addstyle) |Add any style.|
| [setClass](#setclass) |Set the CSS class of the element.|
| [setColWidth](#setcolwidth) |Set width for the cols included in this element.|
| [setID](#setid) |Set ID for the element.|
| [setTitle](#settitle) |Set text for the elements title attribute.|

## Methods

### __construct
Create a Div element.

```php
public FormDiv::__construct(int $iWidth, int $iAlign = self::CLEAR)
```


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `iWidth` | **int**  | width of the div in % |
| `iAlign` | **int**  | align of the div (FormDiv::NONE, FormDiv::LEFT, FormDiv::RIGHT, FormDiv::CLEAR) |


[[go to top]](#formdiv)

---


## Inherited methods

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

[[go to top]](#formdiv)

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


[[go to top]](#formdiv)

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


[[go to top]](#formdiv)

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

[[go to top]](#formdiv)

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

[[go to top]](#formdiv)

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


[[go to top]](#formdiv)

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

[[go to top]](#formdiv)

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


[[go to top]](#formdiv)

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


[[go to top]](#formdiv)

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


[[go to top]](#formdiv)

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


[[go to top]](#formdiv)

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


[[go to top]](#formdiv)

---

