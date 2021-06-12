<a name="formbuttonbox"></a>
Full name:     **\SKien\Formgenerator\FormButtonBox**    
Parent class:    **[\SKien\Formgenerator\FormElement](./class-FormElement)**  

---

**Button-Box with standard buttons to control the form.**

Supports the most used 'control' buttons for a form like
`[OK]` `[Save]` `[Cancel]` ... <br/>
Custom defined buttons can also be added.<br/>
Language can be configured through the config file.




## Constants

| Constant | Value | Description |
|:---      |:---  |:---  |
|<a name="none">`NONE`|0||
|<a name="first">`FIRST`|0||
|<a name="last">`LAST`|-1||
|<a name="ok">`OK`|0x1||
|<a name="open">`OPEN`|0x2||
|<a name="save">`SAVE`|0x4||
|<a name="yes">`YES`|0x8||
|<a name="no">`NO`|0x10||
|<a name="cancel">`CANCEL`|0x20||
|<a name="close">`CLOSE`|0x40||
|<a name="discard">`DISCARD`|0x80||
|<a name="apply">`APPLY`|0x100||
|<a name="reset">`RESET`|0x200||
|<a name="retry">`RETRY`|0x400||
|<a name="ignore">`IGNORE`|0x800||
|<a name="back">`BACK`|0x1000||
|<a name="yes_no_cancel">`YES_NO_CANCEL`|self::YES &#124; self::NO &#124; self::CANCEL||
|<a name="save_cancel">`SAVE_CANCEL`|self::SAVE &#124; self::CANCEL||



## Overview
| Method | Description |
|:---  |:---         |
| [__construct](#__construct) |Create a FormButtonBox.|
| [addAttribute](#addattribute) |Add any attribute.|
| [addButton](#addbutton) |Add custom button to the buttonbox.|
| [addClass](#addclass) |Add additional class to element.|
| [addFlags](#addflags) |Add flags to element.|
| [addStyle](#addstyle) |Add any style.|
| [setClass](#setclass) |Set the CSS class of the element.|
| [setID](#setid) |Set ID for the element.|
| [setTitle](#settitle) |Set text for the elements title attribute.|


## Methods

### __construct
Create a FormButtonBox.
```php
public FormButtonBox::__construct(int $iBtns, int $wFlags)
```


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `iBtns` | **int** | any combination of the FormButtonBox::XXX constants |
| `wFlags` | **int** | any combination of FormFlag constants |


[[go to top]](#formbuttonbox)

---
### addButton
Add custom button to the buttonbox.
```php
public FormButtonBox::addButton(string $strText, string $strID, int $iAfterBtn = self::LAST, bool $bSubmit = false) : void

```
Position of the button inside the box can be specified with the param $iAfterBtn: <ul>
<li> self::FIRST </li>
<li> self::LAST </li>
<li> other valid Button const: the custom Button appears after this button </li></ul>

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `strText` | **string** | Test to display |
| `strID` | **string** | ID of the button |
| `iAfterBtn` | **int** | Position where to insert in the range of buttons |
| `bSubmit` | **bool** | if true, the button submits the form. |


[[go to top]](#formbuttonbox)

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


[[go to top]](#formbuttonbox)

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


[[go to top]](#formbuttonbox)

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


[[go to top]](#formbuttonbox)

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


[[go to top]](#formbuttonbox)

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


[[go to top]](#formbuttonbox)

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


[[go to top]](#formbuttonbox)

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


[[go to top]](#formbuttonbox)

---

