<a name="formcheck"></a>
Full name:     **\SKien\Formgenerator\FormCheck**    
Parent class:    **[\SKien\Formgenerator\FormInput](./Class-FormInput)**  

---

### Checkbox input field.

As default, the value 'on' is submitted for a checked element. This value can be
changed with the `setBtnValue()` method.<br/>


The checkbox element is a special case, as it behaves particularly regarding to the
transferred value and does not support read-only mode.


> <b>transfering 'unchecked' state</b><br/>
  A hidden edit field with same name is inserted BEFORE the checkbox is crated and
  always set its value to 'off'.<br/>
  If the checkbox is activated, 'on' (or the value set with `setBtnValue`) is posted
  as normal.<br/>
  However, since the value of a non-activated checkbox is not transferred at all, in this
  case the hidden field defined in the previous order comes into play and the fixed value
  'off' is transferred.<br/>
  This is particularly helpful/important if a database operation is to be carried out
  dynamically on the basis of the transferred fields: If the 'off' were not transferred,
  the field would not be taken into account either and would therefore never be set from
  'on' to 'off'!!


> <b>workaround for readonly state</b><br/>
  Because checkboxes don't support readonly-attribute and disabled checkboxes
  are not posted to reciever, we insert an hidden field with name and id to keep
  value 'alive'.<br/>






## Overview
| Method | Description |
|:---  |:---         |
| [__construct](#__construct) |Create a checkbox.|
| [addAttribute](#addattribute) |Add any attribute.|
| [addClass](#addclass) |Add additional class to element.|
| [addFlags](#addflags) |Add flags to element.|
| [addStyle](#addstyle) |Add any style.|
| [setBtnValue](#setbtnvalue) |Set the value that is posted, when the element is checked.|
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
Create a checkbox.

```php
public FormCheck::__construct(string $strName, int $wFlags, string $strSuffix = '')
```


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `strName` | **string**  | name AND id of the element |
| `wFlags` | **int**  | any combination of FormFlag constants |
| `strSuffix` | **string**  | Text after the checkbox (default: '') |


[[go to top]](#formcheck)

---
### setBtnValue
Set the value that is posted, when the element is checked.

```php
public FormCheck::setBtnValue(string $strBtnValue) : void

```


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `strBtnValue` | **string**  |  |


[[go to top]](#formcheck)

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


[[go to top]](#formcheck)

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


[[go to top]](#formcheck)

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


[[go to top]](#formcheck)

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


[[go to top]](#formcheck)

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


[[go to top]](#formcheck)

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

[[go to top]](#formcheck)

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


[[go to top]](#formcheck)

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


[[go to top]](#formcheck)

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


[[go to top]](#formcheck)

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

[[go to top]](#formcheck)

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


[[go to top]](#formcheck)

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


[[go to top]](#formcheck)

---

