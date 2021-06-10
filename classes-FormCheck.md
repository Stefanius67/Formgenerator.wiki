## FormCheck
Full name:     **\SKien\Formgenerator\FormCheck**    
Parent class:    **[\SKien\Formgenerator\FormInput](./classes-FormInput)**  

---

**Checkbox input field.**








## Overview
| Method | Description |
|:---  |:---         |
| [__construct](#__construct) |Create a checkbox.|
| [addAttribute](#addattribute) |Add any attribute.|
| [addClass](#addclass) |Add additional class to element.|
| [addFlags](#addflags) |Add flags to element.|
| [addStyle](#addstyle) |Add any style.|
| [fromXML](#fromxml) |{@inheritDoc}|
| [getHTML](#gethtml) |Build the HTML-markup for the checkbox.|
| [readAdditionalXML](#readadditionalxml) |{@inheritDoc}|
| [setBtnValue](#setbtnvalue) |Set the value that is posted, when the element is checked.|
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
Create a checkbox.
```php
public FormCheck::__construct(string $strName, int $wFlags, string $strSuffix = '')
```
As default, the value 'on' is submitted for a checked element. This value can be
changed with the setBtnValue() method.<br/>

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `strName` | **string** | name AND id of the element |
| `wFlags` | **int** | (default: 0) |
| `strSuffix` | **string** | Text after the checkbox (default: &#039;&#039;) |


<div style="text-align: right"><a href="#formcheck">[go to top]</a></div>

---
### fromXML
{@inheritDoc}
```php
public static FormCheck::fromXML(\DOMElement $oXMLElement, \SKien\Formgenerator\FormCollection $oFormParent) : ?\SKien\Formgenerator\FormElement

```


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `oXMLElement` | **\DOMElement** |  |
| `oFormParent` | **\SKien\Formgenerator\FormCollection** |  |

**Return Type:** *?\SKien\Formgenerator\FormElement*



**See Also:**
* \SKien\Formgenerator\FormElement::fromXML() -   
<div style="text-align: right"><a href="#formcheck">[go to top]</a></div>

---
### getHTML
Build the HTML-markup for the checkbox.
```php
public FormCheck::getHTML() : string

```
Checkbox is a special case, as it behaves particularly with regard to the transferred
value and does not support read-only mode.
There is special treatment for both cases, which is explained in more detail in the
respective code areas bolow.


**Return Type:** *string*



<div style="text-align: right"><a href="#formcheck">[go to top]</a></div>

---
### readAdditionalXML
{@inheritDoc}
```php
public FormCheck::readAdditionalXML(\DOMElement $oXMLElement) : void

```


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `oXMLElement` | **\DOMElement** |  |


**See Also:**
* \SKien\Formgenerator\FormElement::readAdditionalXML() -   
<div style="text-align: right"><a href="#formcheck">[go to top]</a></div>

---
### setBtnValue
Set the value that is posted, when the element is checked.
```php
public FormCheck::setBtnValue(string $strBtnValue) : void

```


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `strBtnValue` | **string** |  |


<div style="text-align: right"><a href="#formcheck">[go to top]</a></div>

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


<div style="text-align: right"><a href="#formcheck">[go to top]</a></div>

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


<div style="text-align: right"><a href="#formcheck">[go to top]</a></div>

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


<div style="text-align: right"><a href="#formcheck">[go to top]</a></div>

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


<div style="text-align: right"><a href="#formcheck">[go to top]</a></div>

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


<div style="text-align: right"><a href="#formcheck">[go to top]</a></div>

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
<div style="text-align: right"><a href="#formcheck">[go to top]</a></div>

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
<div style="text-align: right"><a href="#formcheck">[go to top]</a></div>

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
<div style="text-align: right"><a href="#formcheck">[go to top]</a></div>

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


<div style="text-align: right"><a href="#formcheck">[go to top]</a></div>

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


<div style="text-align: right"><a href="#formcheck">[go to top]</a></div>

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


<div style="text-align: right"><a href="#formcheck">[go to top]</a></div>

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


<div style="text-align: right"><a href="#formcheck">[go to top]</a></div>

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


<div style="text-align: right"><a href="#formcheck">[go to top]</a></div>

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


<div style="text-align: right"><a href="#formcheck">[go to top]</a></div>

---
### setSuffix

```php
public FormInput::setSuffix(string $strSuffix) : void

```


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `strSuffix` | **string** |  |


<div style="text-align: right"><a href="#formcheck">[go to top]</a></div>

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

<div style="text-align: right"><a href="#formcheck">[go to top]</a></div>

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


<div style="text-align: right"><a href="#formcheck">[go to top]</a></div>

---


---
> 2021-06-10 using [phpDocumentor](http://www.phpdoc.org/) / Stefanius <s.kientzler@online.de>
