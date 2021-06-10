## FormLine
Full name:     **\SKien\Formgenerator\FormLine**    
Parent class:    **[\SKien\Formgenerator\FormCollection](./classes-FormCollection)**  

---

**Class to create a line starting with label.**

- create as child of a FormField using FormFieldSet::addLine().
- create standalone as direct child of the form




## Constants

| Constant | Value |
|:---      |:---  |
|`HR`|'<hr>'|



## Overview
| Method | Description |
|:---  |:---         |
| [__construct](#__construct) |Create new line.|
| [add](#add) |Add a child to the line.|
| [addAttribute](#addattribute) |Add any attribute.|
| [addClass](#addclass) |Add additional class to element.|
| [addDiv](#adddiv) |Add a new div as child.|
| [addFieldSet](#addfieldset) |Add a new fieldset to the element.|
| [addFlags](#addflags) |Add flags to element.|
| [addLine](#addline) |Add new line to this fieldset|
| [addStyle](#addstyle) |Add any style.|
| [fromXML](#fromxml) |{@inheritDoc}|
| [getHTML](#gethtml) |Build the HTML code for the element.|
| [setClass](#setclass) |Set the CSS class of the element.|
| [setColWidth](#setcolwidth) |Set width for the cols included in this element.|
| [setID](#setid) |Set ID for the element.|
| [setTitle](#settitle) |Set text for the elements title attribute.|


## Methods

### __construct
Create new line.
```php
public FormLine::__construct(string $strLabel)
```
Label is allways the first child / col of the line.
With $strLabel = self::HR a horizontal line is created.

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `strLabel` | **string** |  |


<div style="text-align: right"><a href="#formline">[go to top]</a></div>

---
### add
Add a child to the line.
```php
public FormLine::add(\SKien\Formgenerator\FormElementInterface $oElement) : \SKien\Formgenerator\FormElementInterface

```
next col index is passed to the element and the col count is inkremented with
each element added to this line.

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `oElement` | **\SKien\Formgenerator\FormElementInterface** |  |

**Return Type:** *\SKien\Formgenerator\FormElementInterface*



<div style="text-align: right"><a href="#formline">[go to top]</a></div>

---
### fromXML
{@inheritDoc}
```php
public static FormLine::fromXML(\DOMElement $oXMLElement, \SKien\Formgenerator\FormCollection $oFormParent) : ?\SKien\Formgenerator\FormElement

```


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `oXMLElement` | **\DOMElement** |  |
| `oFormParent` | **\SKien\Formgenerator\FormCollection** |  |

**Return Type:** *?\SKien\Formgenerator\FormElement*



**See Also:**
* \SKien\Formgenerator\FormElement::fromXML() -   
<div style="text-align: right"><a href="#formline">[go to top]</a></div>

---
### getHTML
Build the HTML code for the element.
```php
public FormLine::getHTML() : string

```
The line is 'abstract' and representet by a div. <br/>
All direct child elements are generated inside this div.


**Return Type:** *string*



<div style="text-align: right"><a href="#formline">[go to top]</a></div>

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


<div style="text-align: right"><a href="#formline">[go to top]</a></div>

---
### add
Add a child to this element.
```php
public FormCollection::add(\SKien\Formgenerator\FormElementInterface $oElement) : \SKien\Formgenerator\FormElementInterface

```


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `oElement` | **\SKien\Formgenerator\FormElementInterface** |  |

**Return Type:** *\SKien\Formgenerator\FormElementInterface*



<div style="text-align: right"><a href="#formline">[go to top]</a></div>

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
| `strName` | **string** |  |
| `strValue` | **string** |  |


<div style="text-align: right"><a href="#formline">[go to top]</a></div>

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


<div style="text-align: right"><a href="#formline">[go to top]</a></div>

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
| `iAlign` | **int** | align (FormDiv::NONE, FormDiv::LEFT, FormDiv::RIGHT, FormDiv::CLEAR) |
| `strID` | **string** | ID of the div |

**Return Type:** *\SKien\Formgenerator\FormDiv*

created div element

<div style="text-align: right"><a href="#formline">[go to top]</a></div>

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
| `strID` | **string** |  |
| `iType` | **int** | type of the legend (FormFieldSet::TEXT or FormFieldSet::IMAGE) |

**Return Type:** *\SKien\Formgenerator\FormFieldSet*



<div style="text-align: right"><a href="#formline">[go to top]</a></div>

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


<div style="text-align: right"><a href="#formline">[go to top]</a></div>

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



<div style="text-align: right"><a href="#formline">[go to top]</a></div>

---
### addStyle
Add any style.
```php
public FormElement::addStyle(string $strName, string $strValue) : void

```
If the attribute allready exist, the value will be overwritten.

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `strName` | **string** |  |
| `strValue` | **string** |  |


<div style="text-align: right"><a href="#formline">[go to top]</a></div>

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


<div style="text-align: right"><a href="#formline">[go to top]</a></div>

---
### setColWidth
Set width for the cols included in this element.
```php
public FormCollection::setColWidth(array $aColWidth, string $strDim = '%') : void

```


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `aColWidth` | **array** |  |
| `strDim` | **string** |  |


<div style="text-align: right"><a href="#formline">[go to top]</a></div>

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


<div style="text-align: right"><a href="#formline">[go to top]</a></div>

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


<div style="text-align: right"><a href="#formline">[go to top]</a></div>

---


---
> 2021-06-10 using [phpDocumentor](http://www.phpdoc.org/) / Stefanius <s.kientzler@online.de>
