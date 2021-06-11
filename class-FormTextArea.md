<a name="formtextarea"></a>
Full name:     **\SKien\Formgenerator\FormTextArea**    
Parent class:    **[\SKien\Formgenerator\FormInput](./class-FormInput)**  

---

**Text Area element.**








## Overview
| Method | Description |
|:---  |:---         |
| [__construct](#__construct) |Create a textarea element.|
| [addAttribute](#addattribute) |Add any attribute.|
| [addClass](#addclass) |Add additional class to element.|
| [addFlags](#addflags) |Add flags to element.|
| [addStyle](#addstyle) |Add any style.|
| [fromXML](#fromxml) |{@inheritDoc}|
| [getHTML](#gethtml) |Build the HTML-notation for the textarea|
| [readAdditionalXML](#readadditionalxml) |{@inheritDoc}|
| [setClass](#setclass) |Set the CSS class of the element.|
| [setExpandFolder](#setexpandfolder) |Set the folder to expand when call the filemanager.|
| [setID](#setid) |Set ID for the element.|
| [setMaxLength](#setmaxlength) |Set the maxlength attribute of the element.|
| [setPlaceholder](#setplaceholder) |Set placeholder to display on empty input element.|
| [setSelectImg](#setselectimg) |set image and title for select-button (leave strImg blank for default 'search')|
| [setSuffix](#setsuffix) ||
| [setTabindex](#settabindex) |Set the tab index of the element.|
| [setTitle](#settitle) |Set text for the elements title attribute.|


## Methods

### __construct
Create a textarea element.
```php
public FormTextArea::__construct(string $strName, int $iCols, int $iRows, string $strWidth = '95%', int $wFlags)
```


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `strName` | **string** |  |
| `iCols` | **int** |  |
| `iRows` | **int** |  |
| `strWidth` | **string** |  |
| `wFlags` | **int** |  |


[[go to top]](#formtextarea)

---
### fromXML
{@inheritDoc}
```php
public static FormTextArea::fromXML(\DOMElement $oXMLElement, \SKien\Formgenerator\FormCollection $oFormParent) : ?\SKien\Formgenerator\FormElement

```


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `oXMLElement` | **\DOMElement** |  |
| `oFormParent` | **\SKien\Formgenerator\FormCollection** |  |

**Return Type:** *?\SKien\Formgenerator\FormElement*



**See Also:**
* \SKien\Formgenerator\FormElement::fromXML() -   
[[go to top]](#formtextarea)

---
### getHTML
Build the HTML-notation for the textarea
```php
public FormTextArea::getHTML() : string

```



**Return Type:** *string*



[[go to top]](#formtextarea)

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
| `wFlags` | **int** | any combination of FormFlag constants |


**See Also:**
* \SKien\Formgenerator\FormFlags -   
[[go to top]](#formtextarea)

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


[[go to top]](#formtextarea)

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


[[go to top]](#formtextarea)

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


[[go to top]](#formtextarea)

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


[[go to top]](#formtextarea)

---
### fromXML
{@inheritDoc}
```php
public static FormInput::fromXML(\DOMElement $oXMLElement, \SKien\Formgenerator\FormCollection $oFormParent) : ?\SKien\Formgenerator\FormElement

```


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `oXMLElement` | **\DOMElement** |  |
| `oFormParent` | **\SKien\Formgenerator\FormCollection** |  |

**Return Type:** *?\SKien\Formgenerator\FormElement*



**See Also:**
* \SKien\Formgenerator\FormElement::fromXML() -   
[[go to top]](#formtextarea)

---
### getHTML
Build the HTML-notation for the input element.
```php
public FormInput::getHTML() : string

```
{@inheritDoc}


**Return Type:** *string*



**See Also:**
* \SKien\Formgenerator\FormElement::getHTML() -   
[[go to top]](#formtextarea)

---
### readAdditionalXML
{@inheritDoc}
```php
public FormInput::readAdditionalXML(\DOMElement $oXMLElement) : void

```


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `oXMLElement` | **\DOMElement** |  |


**See Also:**
* \SKien\Formgenerator\FormElement::readAdditionalXML() -   
[[go to top]](#formtextarea)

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


[[go to top]](#formtextarea)

---
### setExpandFolder
Set the folder to expand when call the filemanager.
```php
public FormInput::setExpandFolder(string $strExpandFolder) : void

```


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `strExpandFolder` | **string** |  |


[[go to top]](#formtextarea)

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


[[go to top]](#formtextarea)

---
### setMaxLength
Set the maxlength attribute of the element.
```php
public FormInput::setMaxLength(int $iMaxLength) : void

```


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `iMaxLength` | **int** |  |


[[go to top]](#formtextarea)

---
### setPlaceholder
Set placeholder to display on empty input element.
```php
public FormInput::setPlaceholder(string $strPlaceholder) : void

```


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `strPlaceholder` | **string** |  |


[[go to top]](#formtextarea)

---
### setSelectImg
set image and title for select-button (leave strImg blank for default 'search')
```php
public FormInput::setSelectImg(string $strImg, string $strTitle = '') : void

```


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `strImg` | **string** |  |
| `strTitle` | **string** | (default = &#039;&#039;) |


[[go to top]](#formtextarea)

---
### setSuffix

```php
public FormInput::setSuffix(string $strSuffix) : void

```


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `strSuffix` | **string** |  |


[[go to top]](#formtextarea)

---
### setTabindex
Set the tab index of the element.
```php
public FormInput::setTabindex(int $iTabindex) : int

```
Method is called from the PageGenerator after an element is added to the form.

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `iTabindex` | **int** |  |

**Return Type:** *int*

the number of indexes, the element needs

[[go to top]](#formtextarea)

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


[[go to top]](#formtextarea)

---

