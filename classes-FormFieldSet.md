## FormFieldSet
Full name:     **\SKien\Formgenerator\FormFieldSet**    
Parent class:    **[\SKien\Formgenerator\FormCollection](./classes-FormCollection)**  

---

Class to create fieldset as parent of lines.






## Constants

| Constant | Value |
|:---      |:---  |
|`TEXT`|0|
|`IMAGE`|1|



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
public FormFieldSet::__construct(string $strLegend, string $strID = &#039;&#039;, int $iType = self::TEXT)
```

If legend should display an image with height other than 12px, this height
must be set with setImageHeight().






**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `strLegend` | **string** | text or image for the legend |
| `strID` | **string** |  |
| `iType` | **int** |  |




---
### fromXML

{@inheritDoc}

```php
public static FormFieldSet::fromXML(\DOMElement $oXMLElement, \SKien\Formgenerator\FormCollection $oFormParent)
: ?\SKien\Formgenerator\FormElement
```



* This method is **static**.




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `oXMLElement` | **\DOMElement** |  |
| `oFormParent` | **\SKien\Formgenerator\FormCollection** |  |


**Return Type:** *?\SKien\Formgenerator\FormElement*




**See Also:**

* \SKien\Formgenerator\FormElement::fromXML() -   


---
### getHTML

Build the HTML-notation for the fieldset.

```php
public FormFieldSet::getHTML()
: string
```









**Return Type:** *string*





---
### readAdditionalXML

{@inheritDoc}

```php
public FormFieldSet::readAdditionalXML(\DOMElement $oXMLElement)
: void
```








**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `oXMLElement` | **\DOMElement** |  |



**See Also:**

* \SKien\Formgenerator\FormElement::readAdditionalXML() -   


---
### setImageHeight

Set height of legend image in pixels.

```php
public FormFieldSet::setImageHeight(int $iHeight)
: void
```

The default-height is 12px.






**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `iHeight` | **int** |  |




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
