<a name="formbuttonbox"></a>
Full name:     **\SKien\Formgenerator\FormButtonBox**    
Parent class:    **[\SKien\Formgenerator\FormElement](./Class-FormElement)**  

---

### Button-Box with standard buttons to control the form.

Supports the most used 'control' buttons for a form like
`[OK]` `[Save]` `[Cancel]` ... <br/>
Custom defined buttons can also be added.<br/>
Language can be configured through the config file.
<br/>
> Note: <br/>
  Alignment `FormFlags::ALIGN_CENTER` / `FormFlags::ALIGN_RIGHT` dont affect the
  alignment of the text within the buttons but the alignment of the buttons within the line!


All buttons marked as 'submit' causes the submit action for the form. All other buttons
call the JS function `[Btn-Id]Clicked()`  that must be implemented.




## Constants

| Constant  | Description |
|:---       |:---  |
|<a name="first">`FIRST`|insert custom button at first position|
|<a name="last">`LAST`|insert custom button at last position|
|<a name="ok">`OK`|An `[OK]` button for submit.|
|<a name="open">`OPEN`|An `[Open]` button for submit.|
|<a name="save">`SAVE`|A `[Save]` button for submit.|
|<a name="yes">`YES`|A `[Yes]` button for submit.|
|<a name="no">`NO`|A `[No]` button.|
|<a name="cancel">`CANCEL`|A `[Cancel]` button.|
|<a name="close">`CLOSE`|A `[Close]` button.|
|<a name="discard">`DISCARD`|A `[Discard]` button.|
|<a name="apply">`APPLY`|An `[Apply]` button for submit.|
|<a name="reset">`RESET`|A `[Reset]` button.|
|<a name="retry">`RETRY`|A `[Retry]` button for submit.|
|<a name="ignore">`IGNORE`|An `[Ignore]` button.|
|<a name="back">`BACK`|A `[Back]` button.|
|<a name="yes_no_cancel">`YES_NO_CANCEL`|`[Yes]` `[No]` `[Cancel]` buttons.|
|<a name="save_cancel">`SAVE_CANCEL`|`[Save]` `[Cancel]` buttons.|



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
| `iBtns` | **int**  | any combination of the FormButtonBox::XXX constants |
| `wFlags` | **int**  | any combination of FormFlag constants |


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
| `strText` | **string**  | Test to display |
| `strID` | **string**  | ID of the button |
| `iAfterBtn` | **int**  | Position where to insert in the range of buttons |
| `bSubmit` | **bool**  | if true, the button submits the form. |


[[go to top]](#formbuttonbox)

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
| `strClass` | **string**  |  |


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
| `wFlags` | **int**  |  |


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
| `strName` | **string**  | style |
| `strValue` | **string**  | value |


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
| `strClass` | **string**  |  |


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
| `strID` | **string**  |  |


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
| `strTitle` | **string**  |  |


[[go to top]](#formbuttonbox)

---

