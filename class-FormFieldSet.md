<a name="formfieldset"></a>
Full name:     **\SKien\Formgenerator\FormFieldSet**    
Parent class:    **[\SKien\Formgenerator\FormCollection](./class-FormCollection)**  

---

**Class to create fieldset as parent of lines.**






## Constants

| Constant | Value | Description |
|:---      |:---  |:---  |
|<a name="text">`TEXT`|0|legend of the fieldset contains text|
|<a name="image">`IMAGE`|1|legend of the fieldset contains an image|



## Overview
| Method | Description |
|:---  |:---         |
| [__construct](#__construct) |Creates a legend element.|
| [add](#add) |Add a child to this element.|
| [addAttribute](#addattribute) |Add any attribute.|
| [addClass](#addclass) |Add additional class to element.|
| [addDiv](#adddiv) |Add a new div as child.|
| [addFieldSet](#addfieldset) |Add a new fieldset to the element.|
| [addFlags](#addflags) |Add flags to element.|
| [addLine](#addline) |Add new line to this fieldset|
| [addStyle](#addstyle) |Add any style.|
| [fromXML](#fromxml) |{@inheritDoc}|
| [getHTML](#gethtml) |Build the HTML-notation for the fieldset.|
| [readAdditionalXML](#readadditionalxml) |{@inheritDoc}|
| [setClass](#setclass) |Set the CSS class of the element.|
| [setColWidth](#setcolwidth) |Set width for the cols included in this element.|
| [setID](#setid) |Set ID for the element.|
| [setImageHeight](#setimageheight) |Set height of legend image in pixels.|
| [setTitle](#settitle) |Set text for the elements title attribute.|


## Methods

### __construct
Creates a legend element.
```php
public FormFieldSet::__construct(string $strLegend, string $strID = '', int $iType = self::TEXT)
```
If legend should display an image with height other than 12px, this height
must be set with setImageHeight().

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `strLegend` | **string** | text or image for the legend |
| `strID` | **string** |  |
| `iType` | **int** |  |


[[go to top]](#formfieldset)

---
### fromXML
{@inheritDoc}
```php
public static FormFieldSet::fromXML(\DOMElement $oXMLElement, \SKien\Formgenerator\FormCollection $oFormParent) : ?\SKien\Formgenerator\FormElement

```


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `oXMLElement` | **\DOMElement** |  |
| `oFormParent` | **\SKien\Formgenerator\FormCollection** |  |

**Return Type:** *?\SKien\Formgenerator\FormElement*



**See Also:**
* [\SKien\Formgenerator\FormElement::fromXML()](class-FormElement#fromxml())  

[[go to top]](#formfieldset)

---
### getHTML
Build the HTML-notation for the fieldset.
```php
public FormFieldSet::getHTML() : string

```



**Return Type:** *string*



[[go to top]](#formfieldset)

---
### readAdditionalXML
{@inheritDoc}
```php
public FormFieldSet::readAdditionalXML(\DOMElement $oXMLElement) : void

```


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `oXMLElement` | **\DOMElement** |  |


**See Also:**
* [\SKien\Formgenerator\FormElement::readAdditionalXML()](class-FormElement#readadditionalxml())  

[[go to top]](#formfieldset)

---
### setImageHeight
Set height of legend image in pixels.
```php
public FormFieldSet::setImageHeight(int $iHeight) : void

```
The default-height is 12px.

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `iHeight` | **int** |  |


[[go to top]](#formfieldset)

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
| `oElement` | **\SKien\Formgenerator\FormElementInterface** | element to add |

**Return Type:** *\SKien\Formgenerator\FormElementInterface*

added element

[[go to top]](#formfieldset)

---
### addAttribute
Add any attribute.
```php
public FormElement::addAttribute(string $strName, string $strValue = '') : void

```
If the attribute allready exist, the value will be overwritten.

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `strName` | **string** | attribute name |
| `strValue` | **string** | attribute value |


[[go to top]](#formfieldset)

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
| `strClass` | **string** |  |


[[go to top]](#formfieldset)

---
### addDiv
Add a new div as child.
```php
public FormCollection::addDiv(int $iWidth, int $iAlign = FormDiv::CLEAR, string $strID = '') : \SKien\Formgenerator\FormDiv

```


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `iWidth` | **int** | width of the div in percent |
| `iAlign` | **int** | align (`FormDiv::NONE`, `FormDiv::LEFT`, `FormDiv::RIGHT`, `FormDiv::CLEAR`) |
| `strID` | **string** | ID of the div |

**Return Type:** *\SKien\Formgenerator\FormDiv*

created div element

**See Also:**
* [\SKien\Formgenerator\FormDiv](class-FormDiv)  

[[go to top]](#formfieldset)

---
### addFieldSet
Add a new fieldset to the element.
```php
public FormCollection::addFieldSet(string $strLegend, string $strID = '', int $iType = FormFieldSet::TEXT) : \SKien\Formgenerator\FormFieldSet

```


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `strLegend` | **string** | text or image of the legend |
| `strID` | **string** | ID of the fieldset |
| `iType` | **int** | type of the legend (FormFieldSet::TEXT or FormFieldSet::IMAGE) |

**Return Type:** *\SKien\Formgenerator\FormFieldSet*



**See Also:**
* [\SKien\Formgenerator\FormFieldSet](class-FormFieldSet)  

[[go to top]](#formfieldset)

---
### addFlags
Add flags to element.
```php
public FormElement::addFlags(int $wFlags) : void

```


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `wFlags` | **int** |  |


[[go to top]](#formfieldset)

---
### addLine
Add new line to this fieldset
```php
public FormCollection::addLine(string $strLabel = '&nbsp;') : \SKien\Formgenerator\FormLine

```


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `strLabel` | **string** | (default: &#039;&amp;nbsp;&#039;) |

**Return Type:** *\SKien\Formgenerator\FormLine*



**See Also:**
* [\SKien\Formgenerator\FormLine](class-FormLine)  

[[go to top]](#formfieldset)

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
| `strName` | **string** | style |
| `strValue` | **string** | value |


[[go to top]](#formfieldset)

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
| `strClass` | **string** |  |


[[go to top]](#formfieldset)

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
| `aColWidth` | **array** | numeric array of width for each col |
| `strDim` | **string** | dimension of the width values (&#039;%&#039;, &#039;px&#039;, &#039;em&#039;) |


[[go to top]](#formfieldset)

---
### setID
Set ID for the element.
```php
public FormElement::setID(string $strID) : void

```


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `strID` | **string** |  |


[[go to top]](#formfieldset)

---
### setTitle
Set text for the elements title attribute.
```php
public FormElement::setTitle(string $strTitle) : void

```


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `strTitle` | **string** |  |


[[go to top]](#formfieldset)

---

