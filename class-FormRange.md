<a name="formrange"></a>
Full name:     **\SKien\Formgenerator\FormRange**    
Parent class:    **[\SKien\Formgenerator\FormInput](./class-FormInput)**  

---

**Range slider element**








## Overview
| Method | Description |
|:---  |:---         |
| [__construct](#__construct) |Create a simple input element.|
| [addAttribute](#addattribute) |Add any attribute.|
| [addClass](#addclass) |Add additional class to element.|
| [addFlags](#addflags) |Add flags to element.|
| [addStyle](#addstyle) |Add any style.|
| [fromXML](#fromxml) |{@inheritDoc}|
| [getHTML](#gethtml) |Build the HTML-notation for the input element.|
| [readAdditionalXML](#readadditionalxml) |{@inheritDoc}|
| [setClass](#setclass) |Set the CSS class of the element.|
| [setExpandFolder](#setexpandfolder) |Set the folder to expand when call the filemanager.|
| [setID](#setid) |Set ID for the element.|
| [setMaxLength](#setmaxlength) |Set the maxlength attribute of the element.|
| [setMinMax](#setminmax) |Set min/max value accepted by input field.|
| [setPlaceholder](#setplaceholder) |Set placeholder to display on empty input element.|
| [setSelectImg](#setselectimg) |Set image and title for select-button.|
| [setStep](#setstep) |Set step width to be performed by slider.|
| [setSuffix](#setsuffix) |Set a suffix that is outputed after the element.|
| [setTitle](#settitle) |Set text for the elements title attribute.|


## Methods

### __construct
Create a simple input element.
```php
public FormRange::__construct(string $strName, string $strWidth, int $iMin, int $iMax = 100, int $wFlags)
```


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `strName` | **string** | name of input |
| `strWidth` | **string** | width |
| `iMin` | **int** |  |
| `iMax` | **int** |  |
| `wFlags` | **int** | flags (default = 0) |


[[go to top]](#formrange)

---
### fromXML
{@inheritDoc}
```php
public static FormRange::fromXML(\DOMElement $oXMLElement, \SKien\Formgenerator\FormCollection $oFormParent) : ?\SKien\Formgenerator\FormElement

```


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `oXMLElement` | **\DOMElement** |  |
| `oFormParent` | **\SKien\Formgenerator\FormCollection** |  |

**Return Type:** *?\SKien\Formgenerator\FormElement*



**See Also:**
* [\SKien\Formgenerator\FormElement::fromXML()](class-FormElement#fromXML())  

[[go to top]](#formrange)

---
### getHTML
Build the HTML-notation for the input element.
```php
public FormRange::getHTML() : string

```
{@inheritDoc}


**Return Type:** *string*



**See Also:**
* [\SKien\Formgenerator\FormElement::getHTML()](class-FormElement#getHTML())  

[[go to top]](#formrange)

---
### readAdditionalXML
{@inheritDoc}
```php
public FormRange::readAdditionalXML(\DOMElement $oXMLElement) : void

```


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `oXMLElement` | **\DOMElement** |  |


**See Also:**
* [\SKien\Formgenerator\FormElement::readAdditionalXML()](class-FormElement#readAdditionalXML())  

[[go to top]](#formrange)

---
### setMinMax
Set min/max value accepted by input field.
```php
public FormRange::setMinMax(int $iMin, int $iMax) : void

```


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `iMin` | **int** | - set to null, if no limitation wanted |
| `iMax` | **int** | - set to null, if no limitation wanted |


[[go to top]](#formrange)

---
### setStep
Set step width to be performed by slider.
```php
public FormRange::setStep(int $iStep) : void

```


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `iStep` | **int** |  |


[[go to top]](#formrange)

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


[[go to top]](#formrange)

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


[[go to top]](#formrange)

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


[[go to top]](#formrange)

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


[[go to top]](#formrange)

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


[[go to top]](#formrange)

---
### setExpandFolder
Set the folder to expand when call the filemanager.
```php
public FormInput::setExpandFolder(string $strExpandFolder) : void

```
The `FormFlag::BROWSE_SERVER` flag have to be set with the constructor or with the
`addFlags()` method.
Only available, if the richfilemanager is configured.

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `strExpandFolder` | **string** |  |


**See Also:**
* [\SKien\Formgenerator\FormFlags::BROWSE_SERVER](class-FormFlags#BROWSE_SERVER)  

[[go to top]](#formrange)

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


[[go to top]](#formrange)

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


[[go to top]](#formrange)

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


[[go to top]](#formrange)

---
### setSelectImg
Set image and title for select-button.
```php
public FormInput::setSelectImg(string $strImg, string $strTitle = '') : void

```
The `FormFlag::ADD_SELBTN` flag have to be set with the constructor or with the
`addFlags()` method.
To handle the select button click, define  JS function `OnSelect(strField)`. The
handler is called with the name of the element the select-button belongs to.

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `strImg` | **string** | image to display (leave blank for default &#039;search&#039; - button) |
| `strTitle` | **string** | (default = &#039;&#039;) |


**See Also:**
* [\SKien\Formgenerator\FormFlags::ADD_SELBTN](class-FormFlags#ADD_SELBTN)  

[[go to top]](#formrange)

---
### setSuffix
Set a suffix that is outputed after the element.
```php
public FormInput::setSuffix(string $strSuffix) : void

```


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `strSuffix` | **string** |  |


[[go to top]](#formrange)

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


[[go to top]](#formrange)

---

