<a name="formimage"></a>
Full name:     **\SKien\Formgenerator\FormImage**    
Parent class:    **[\SKien\Formgenerator\FormElement](./Class-FormElement)**  

---

### Element to display image inside of a form.

The image can be bound to an input field that contains the filename (-&gt; `src`)
of the image. This field can be readonly or hidden.
If an image is bound to an input field, there is also the posibilty to set a default
image, that is displayed, when the bounded field is empty.

> <b>Example:</b><br/>
  The image is bounded to the field 'strPortrait' that contains the path of a
  portrait comming from a databaase record. For an empty/new record or even if
  no portrait has been selected so far, an specified default image will be displayed
  (e.g. an placeholder)


 An example for a bounded image can be found in ColumnForm.php and ColumnFormXML.php in
 the example directory.




## Constants

| Constant  | Description |
|:---       |:---  |
|<a name="img_delete">`IMG_DELETE`|standard delete image|
|<a name="img_search">`IMG_SEARCH`|standard search image|
|<a name="img_browse">`IMG_BROWSE`|standard search image|
|<a name="img_date_picker">`IMG_DATE_PICKER`|standard image for date picker|
|<a name="img_time_picker">`IMG_TIME_PICKER`|standard image for time picker|
|<a name="img_dtu">`IMG_DTU`|standard image for dtu insert (DTU: Date-Time-User)|



## Overview
| Method | Description |
|:---  |:---         |
| [__construct](#__construct) |Create image element.|
| [addAttribute](#addattribute) |Add any attribute.|
| [addClass](#addclass) |Add additional class to element.|
| [addFlags](#addflags) |Add flags to element.|
| [addStyle](#addstyle) |Add any style.|
| [bindTo](#bindto) |Bind the image to an input field that contains the imagepath.|
| [setClass](#setclass) |Set the CSS class of the element.|
| [setDefault](#setdefault) |Set a default image, if no image set or the bounded input contains no data.|
| [setID](#setid) |Set ID for the element.|
| [setTitle](#settitle) |Set text for the elements title attribute.|

## Methods

### __construct
Create image element.

```php
public FormImage::__construct(string $strName, string|int $img, string $strOnClick, int $wFlags, string $strStyle = '')
```


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `strName` | **string**  | Name of the image |
| `img` | **string &#124; int**  | image to display or index to a standard image |
| `strOnClick` | **string**  | JS onclick() handler |
| `wFlags` | **int**  | any combination of FormFlag constants |
| `strStyle` | **string**  | CSS style (default '') |


[[go to top]](#formimage)

---
### bindTo
Bind the image to an input field that contains the imagepath.

```php
public FormImage::bindTo(string $strBoundTo) : void

```


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `strBoundTo` | **string**  | Name of the input element |


[[go to top]](#formimage)

---
### setDefault
Set a default image, if no image set or the bounded input contains no data.

```php
public FormImage::setDefault(string $strDefault) : void

```


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `strDefault` | **string**  |  |


[[go to top]](#formimage)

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


[[go to top]](#formimage)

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


[[go to top]](#formimage)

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


[[go to top]](#formimage)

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


[[go to top]](#formimage)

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


[[go to top]](#formimage)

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


[[go to top]](#formimage)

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


[[go to top]](#formimage)

---

