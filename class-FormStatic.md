<a name="formstatic"></a>
Full name:     **\SKien\Formgenerator\FormStatic**    
Parent class:    **[\SKien\Formgenerator\FormElement](./class-FormElement)**  

---

**Static Text element.**








## Overview
| Method | Description |
|:---  |:---         |
| [__construct](#__construct) |Create a static text element.|
| [addAttribute](#addattribute) |Add any attribute.|
| [addClass](#addclass) |Add additional class to element.|
| [addFlags](#addflags) |Add flags to element.|
| [addStyle](#addstyle) |Add any style.|
| [fromXML](#fromxml) |{@inheritDoc}|
| [getHTML](#gethtml) |Build the HTML-notation for the static text|
| [setClass](#setclass) |Set the CSS class of the element.|
| [setID](#setid) |Set ID for the element.|
| [setLabelFor](#setlabelfor) |Set the control for which a label should be created.|
| [setTitle](#settitle) |Set text for the elements title attribute.|


## Methods

### __construct
Create a static text element.
```php
public FormStatic::__construct(string $strText, int $wFlags, string $strLabelFor = '')
```


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `strText` | **string** | text to display |
| `wFlags` | **int** | any combination of FormFlag constants |
| `strLabelFor` | **string** | crate label for this element |


[[go to top]](#formstatic)

---
### fromXML
{@inheritDoc}
```php
public static FormStatic::fromXML(\DOMElement $oXMLElement, \SKien\Formgenerator\FormCollection $oFormParent) : ?\SKien\Formgenerator\FormElement

```


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `oXMLElement` | **\DOMElement** |  |
| `oFormParent` | **\SKien\Formgenerator\FormCollection** |  |

**Return Type:** *?\SKien\Formgenerator\FormElement*



**See Also:**
* [\SKien\Formgenerator\FormElement::fromXML()](class-FormElement#fromxml())  

[[go to top]](#formstatic)

---
### getHTML
Build the HTML-notation for the static text
```php
public FormStatic::getHTML() : string

```



**Return Type:** *string*



[[go to top]](#formstatic)

---
### setLabelFor
Set the control for which a label should be created.
```php
public FormStatic::setLabelFor(string $strLabelFor) : void

```


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `strLabelFor` | **string** |  |


[[go to top]](#formstatic)

---


## Inherited methods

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


[[go to top]](#formstatic)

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


[[go to top]](#formstatic)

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


[[go to top]](#formstatic)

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


[[go to top]](#formstatic)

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


[[go to top]](#formstatic)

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


[[go to top]](#formstatic)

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


[[go to top]](#formstatic)

---

