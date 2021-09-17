<a name="formmeter"></a>
Full name:     **\SKien\Formgenerator\FormMeter**    
Parent class:    **[\SKien\Formgenerator\FormInput](./Class-FormInput)**  

---

### Meter element.

The meter element represents a scalar measurement within a known range
(defined by min/max), or a fractional value (also known as a gauge). <br/>
The element is particularly suitable when it is desired that the color
display should change dependent on certain boundaries.

> The meter element should not be used to indicate progress (as in a progress bar). Use
> a progress element instead.
> The meter element also does not represent a scalar value of arbitrary range unless
> at least a maximum is known.
>
> Examples:
> - disk usage
> - temperature within defined boundaries
> - relevance of a query result
> - fraction of a voting population to have selected a particular candidate.

In addition to the min / max range, a lower and upper bound (low/high) and an optimum
value for checking and color coding can optionally be specified.

<b>Usage without optimum  value:  </b><br/>
If the value to be displayed is below the lower or above the upper bound, the output
is in a different color than within the bounds.

<b>Usage including optimum  value:  </b><br/>
This means that the color display changes between three categories (bad / middle /
good), depending on the value.
1. *bad-middle-good*, if the optimum value is between the min and low bound.
2. *good-middle-bad*, if the optimum value is between the high and max bound.

![formmeter](./images/FormMeter.png)







## Overview
| Method | Description |
|:---  |:---         |
| [__construct](#__construct) |Create a range slider.|
| [addAttribute](#addattribute) |Add any attribute.|
| [addClass](#addclass) |Add additional class to element.|
| [addFlags](#addflags) |Add flags to element.|
| [addStyle](#addstyle) |Add any style.|
| [setClass](#setclass) |Set the CSS class of the element.|
| [setExpandFolder](#setexpandfolder) |Set the folder to expand when call the filemanager.|
| [setID](#setid) |Set ID for the element.|
| [setMaxLength](#setmaxlength) |Set the maxlength attribute of the element.|
| [setMessureRange](#setmessurerange) |Set the upper/lower bound of the measured range and the optimum value.|
| [setMinMax](#setminmax) |Set min/max value for the slider.|
| [setPlaceholder](#setplaceholder) |Set placeholder to display on empty input element.|
| [setSelectImg](#setselectimg) |Set image and title for select-button.|
| [setSuffix](#setsuffix) |Set a suffix that is outputed after the element.|
| [setTitle](#settitle) |Set text for the elements title attribute.|

## Methods

### __construct
Create a range slider.

```php
public FormMeter::__construct(string $strName, string $strWidth, float $fltMin = self::MIN_DEFAULT, float $fltMax = self::MAX_DEFAULT, int $wFlags)
```


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `strName` | **string**  | name of the Element |
| `strWidth` | **string**  | width |
| `fltMin` | **float**  | min value |
| `fltMax` | **float**  | max value |
| `wFlags` | **int**  | any combination of FormFlag constants |


[[go to top]](#formmeter)

---
### setMessureRange
Set the upper/lower bound of the measured range and the optimum value.

```php
public FormMeter::setMessureRange(float $fltLow, float $fltHigh, float $fltOpt = null) : void

```


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `fltLow` | **float**  |  |
| `fltHigh` | **float**  |  |
| `fltOpt` | **float**  |  |


[[go to top]](#formmeter)

---
### setMinMax
Set min/max value for the slider.

```php
public FormMeter::setMinMax(float $fltMin, float $fltMax) : void

```


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `fltMin` | **float**  |  |
| `fltMax` | **float**  |  |


[[go to top]](#formmeter)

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


[[go to top]](#formmeter)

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


[[go to top]](#formmeter)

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


[[go to top]](#formmeter)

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


[[go to top]](#formmeter)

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


[[go to top]](#formmeter)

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

[[go to top]](#formmeter)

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


[[go to top]](#formmeter)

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


[[go to top]](#formmeter)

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


[[go to top]](#formmeter)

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

[[go to top]](#formmeter)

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


[[go to top]](#formmeter)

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


[[go to top]](#formmeter)

---

