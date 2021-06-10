## FormImage
Full name:     **\SKien\Formgenerator\FormImage**    
Parent class:    **[\SKien\Formgenerator\FormElement](./classes-FormElement)**  

---

Element to display image inside of a form.






## Constants

| Constant | Value |
|:---      |:---  |
|`IMG_DELETE`|1|
|`IMG_SEARCH`|2|
|`IMG_BROWSE`|3|
|`IMG_DATE_PICKER`|4|
|`IMG_TIME_PICKER`|5|
|`IMG_DTU`|6|



## Overview
| Method | Description |
|:---  |:---         |
| [__construct](#__construct) |Create image element.|
| [addAttribute](#addattribute) |Add any attribute.|
| [addClass](#addclass) |Add additional class to element.|
| [addFlags](#addflags) |Add flags to element.|
| [addStyle](#addstyle) |Add any style.|
| [bindTo](#bindto) |Bind the image to an input field that contains the imagepath.|
| [fromXML](#fromxml) |{@inheritDoc}|
| [getHTML](#gethtml) |Build the HTML-notation for the image.|
| [readAdditionalXML](#readadditionalxml) |{@inheritDoc}|
| [setClass](#setclass) |Set the CSS class of the element.|
| [setDefault](#setdefault) |Set a default image, if no image set or the bounded input contains no data.|
| [setID](#setid) |Set ID for the element.|
| [setTitle](#settitle) |Set text for the elements title attribute.|


## Methods

### __construct

Create image element.

```php
public FormImage::__construct(string $strName, string|int $img, string $strOnClick, int $wFlags, string $strStyle = &#039;&#039;)
```








**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `strName` | **string** |  |
| `img` | **string|int** | image to display or index to a standard image |
| `strOnClick` | **string** | JS onclick() handler |
| `wFlags` | **int** |  |
| `strStyle` | **string** | CSS style (default &#039;&#039;) |




---
### bindTo

Bind the image to an input field that contains the imagepath.

```php
public FormImage::bindTo(string $strBoundTo)
: void
```








**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `strBoundTo` | **string** |  |




---
### fromXML

{@inheritDoc}

```php
public static FormImage::fromXML(\DOMElement $oXMLElement, \SKien\Formgenerator\FormCollection $oFormParent)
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

Build the HTML-notation for the image.

```php
public FormImage::getHTML()
: string
```









**Return Type:** *string*





---
### readAdditionalXML

{@inheritDoc}

```php
public FormImage::readAdditionalXML(\DOMElement $oXMLElement)
: void
```








**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `oXMLElement` | **\DOMElement** |  |



**See Also:**

* \SKien\Formgenerator\FormElement::readAdditionalXML() -   


---
### setDefault

Set a default image, if no image set or the bounded input contains no data.

```php
public FormImage::setDefault(string $strDefault)
: void
```








**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `strDefault` | **string** |  |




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
