## FormScript
Full name:     **\SKien\Formgenerator\FormScript**    
Parent class:    **[\SKien\Formgenerator\FormElement](./classes-FormElement)**  

---

**Class to insert a script tag inside of the form.**








## Overview
| Method | Description |
|:---  |:---         |
| [__construct](#__construct) |Create any kind of form element.|
| [addAttribute](#addattribute) |Add any attribute.|
| [addClass](#addclass) |Add additional class to element.|
| [addFlags](#addflags) |Add flags to element.|
| [addStyle](#addstyle) |Add any style.|
| [fromXML](#fromxml) |{@inheritDoc}|
| [getHTML](#gethtml) |Insert the script at current position of the form.|
| [setClass](#setclass) |Set the CSS class of the element.|
| [setID](#setid) |Set ID for the element.|
| [setTitle](#settitle) |Set text for the elements title attribute.|


## Methods

### __construct
Create any kind of form element.
```php
public FormScript::__construct(string $strScript)
```


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `strScript` | **string** |  |


<div style="text-align: right"><a href="#formscript">[go to top]</a></div>

---
### fromXML
{@inheritDoc}
```php
public static FormScript::fromXML(\DOMElement $oXMLElement, \SKien\Formgenerator\FormCollection $oFormParent) : ?\SKien\Formgenerator\FormElement

```


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `oXMLElement` | **\DOMElement** |  |
| `oFormParent` | **\SKien\Formgenerator\FormCollection** |  |

**Return Type:** *?\SKien\Formgenerator\FormElement*



**See Also:**
* \SKien\Formgenerator\FormElement::fromXML() -   
<div style="text-align: right"><a href="#formscript">[go to top]</a></div>

---
### getHTML
Insert the script at current position of the form.
```php
public FormScript::getHTML() : string

```



**Return Type:** *string*



<div style="text-align: right"><a href="#formscript">[go to top]</a></div>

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


<div style="text-align: right"><a href="#formscript">[go to top]</a></div>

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


<div style="text-align: right"><a href="#formscript">[go to top]</a></div>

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


<div style="text-align: right"><a href="#formscript">[go to top]</a></div>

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


<div style="text-align: right"><a href="#formscript">[go to top]</a></div>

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


<div style="text-align: right"><a href="#formscript">[go to top]</a></div>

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


<div style="text-align: right"><a href="#formscript">[go to top]</a></div>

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


<div style="text-align: right"><a href="#formscript">[go to top]</a></div>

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


<div style="text-align: right"><a href="#formscript">[go to top]</a></div>

---


---
> 2021-06-10 using [phpDocumentor](http://www.phpdoc.org/) / Stefanius <s.kientzler@online.de>
