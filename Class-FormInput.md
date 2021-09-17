<a name="forminput"></a>
Full name:     **\SKien\Formgenerator\FormInput**    
Parent class:    **[\SKien\Formgenerator\FormElement](./Class-FormElement)**  

---

### Base-class for all elements intended to get user input.

If direrctly used, a simple `input` element is created.






## Overview
| Method | Description |
|:---  |:---         |
| [__construct](#__construct) |Create a simple input element.|
| [addAttribute](#addattribute) |Add any attribute.|
| [addClass](#addclass) |Add additional class to element.|
| [addFlags](#addflags) |Add flags to element.|
| [addStyle](#addstyle) |Add any style.|
| [setClass](#setclass) |Set the CSS class of the element.|
| [setExpandFolder](#setexpandfolder) |Set the folder to expand when call the filemanager.|
| [setID](#setid) |Set ID for the element.|
| [setMaxLength](#setmaxlength) |Set the maxlength attribute of the element.|
| [setPlaceholder](#setplaceholder) |Set placeholder to display on empty input element.|
| [setSelectImg](#setselectimg) |Set image and title for select-button.|
| [setSuffix](#setsuffix) |Set a suffix that is outputed after the element.|
| [setTitle](#settitle) |Set text for the elements title attribute.|

## Methods

### __construct
Create a simple input element.

```php
public FormInput::__construct(string $strName, int|string $size, int $wFlags, int $iMaxLength)
```


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `strName` | **string**  | Name (if no ID specified, name is used also as ID) |
| `size` | **int &#124; string**  | integer value set the size-attribute, a string is used for the width attribute |
| `wFlags` | **int**  | any combination of FormFlag constants |
| `iMaxLength` | **int**  | max. input character count |


**See Also:**
- [\SKien\Formgenerator\FormFlags](Class-FormFlags)

[[go to top]](#forminput)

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
| `strExpandFolder` | **string**  |  |


**See Also:**
- [\SKien\Formgenerator\FormFlags::BROWSE_SERVER](Class-FormFlags#browse_server)

[[go to top]](#forminput)

---
### setMaxLength
Set the maxlength attribute of the element.

```php
public FormInput::setMaxLength(int $iMaxLength) : void

```


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `iMaxLength` | **int**  |  |


[[go to top]](#forminput)

---
### setPlaceholder
Set placeholder to display on empty input element.

```php
public FormInput::setPlaceholder(string $strPlaceholder) : void

```


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `strPlaceholder` | **string**  |  |


[[go to top]](#forminput)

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
| `strImg` | **string**  | image to display (leave blank for default 'search' - button) |
| `strTitle` | **string**  | (default = '') |


**See Also:**
- [\SKien\Formgenerator\FormFlags::ADD_SELBTN](Class-FormFlags#add_selbtn)

[[go to top]](#forminput)

---
### setSuffix
Set a suffix that is outputed after the element.

```php
public FormInput::setSuffix(string $strSuffix) : void

```


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `strSuffix` | **string**  |  |


[[go to top]](#forminput)

---


## Inherited methods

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


[[go to top]](#forminput)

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


[[go to top]](#forminput)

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


[[go to top]](#forminput)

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


[[go to top]](#forminput)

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


[[go to top]](#forminput)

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


[[go to top]](#forminput)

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


[[go to top]](#forminput)

---

