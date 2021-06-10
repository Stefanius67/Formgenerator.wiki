## FormButtonBox
Full name:     **\SKien\Formgenerator\FormButtonBox**    
Parent class:    **[\SKien\Formgenerator\FormElement](./classes-FormElement)**  

---

**Button-Box with standard buttons to control the form.**

Supports the most used 'control' buttons for a form like
`[OK]` `[Save]` `[Cancel]` ... <br/>
Custom defined buttons can also be added.<br/>
Language can be configured through the config file.




## Constants

| Constant | Value |
|:---      |:---  |
|`NONE`|0|
|`FIRST`|0|
|`LAST`|-1|
|`OK`|0x1|
|`OPEN`|0x2|
|`SAVE`|0x4|
|`YES`|0x8|
|`NO`|0x10|
|`CANCEL`|0x20|
|`CLOSE`|0x40|
|`DISCARD`|0x80|
|`APPLY`|0x100|
|`RESET`|0x200|
|`RETRY`|0x400|
|`IGNORE`|0x800|
|`BACK`|0x1000|
|`YES_NO_CANCEL`|self::YES &#124; self::NO &#124; self::CANCEL|
|`SAVE_CANCEL`|self::SAVE &#124; self::CANCEL|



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
| `wFlags` | **int** |  |


<div style="text-align: right"><a href="#formbuttonbox">[go to top]</a></div>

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


<div style="text-align: right"><a href="#formbuttonbox">[go to top]</a></div>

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


<div style="text-align: right"><a href="#formbuttonbox">[go to top]</a></div>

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


<div style="text-align: right"><a href="#formbuttonbox">[go to top]</a></div>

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


<div style="text-align: right"><a href="#formbuttonbox">[go to top]</a></div>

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


<div style="text-align: right"><a href="#formbuttonbox">[go to top]</a></div>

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


<div style="text-align: right"><a href="#formbuttonbox">[go to top]</a></div>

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


<div style="text-align: right"><a href="#formbuttonbox">[go to top]</a></div>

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


<div style="text-align: right"><a href="#formbuttonbox">[go to top]</a></div>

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


<div style="text-align: right"><a href="#formbuttonbox">[go to top]</a></div>

---


---
> 2021-06-10 using [phpDocumentor](http://www.phpdoc.org/) / Stefanius <s.kientzler@online.de>
