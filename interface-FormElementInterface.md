<a name="formelementinterface"></a>
Full name:     **\SKien\Formgenerator\FormElementInterface**    

---

**Interface all elements of a form have to implement.**








## Overview
| Method | Description |
|:---  |:---         |
| [getFG](#getfg) |Return the FormGenerator this element belongs to.|
| [getHTML](#gethtml) |Get the HTML marlup for the element|
| [getStyle](#getstyle) |Get styles related to this element.|
| [setCol](#setcol) |Set the current col.|
| [setParent](#setparent) |Set the parent of this element.|
| [setTabindex](#settabindex) |Set the tab index of the element.|

## Methods

### getFG
Return the FormGenerator this element belongs to.

```php
public FormElementInterface::getFG() : \SKien\Formgenerator\FormGenerator

```



**Return Type:** *\SKien\Formgenerator\FormGenerator*



[[go to top]](#formelementinterface)

---
### getHTML
Get the HTML marlup for the element

```php
public FormElementInterface::getHTML() : string

```



**Return Type:** *string*



[[go to top]](#formelementinterface)

---
### getStyle
Get styles related to this element.

```php
public FormElementInterface::getStyle() : string

```
This method gives each element the chance to add special styles to the current page. <br/>
<b>This method is only called for elements having member bCreateStyle set to true!</b>


**Return Type:** *string*



[[go to top]](#formelementinterface)

---
### setCol
Set the current col.

```php
public FormElementInterface::setCol(int $iCol) : void

```
If this element is added as a child of a FormLine, the column is set in
order to be able to calculate the correct width of the element.

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `iCol` | **int** |  |


[[go to top]](#formelementinterface)

---
### setParent
Set the parent of this element.

```php
public FormElementInterface::setParent(\SKien\Formgenerator\FormCollection $oParent) : void

```
The Formgenerator of the parent is adopted for this element.
If there are global flags set for the FormGenerator, this flags are added.

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `oParent` | **\SKien\Formgenerator\FormCollection** |  |


[[go to top]](#formelementinterface)

---
### setTabindex
Set the tab index of the element.

```php
public FormElementInterface::setTabindex(int $iTabindex) : int

```
Method is called from the PageGenerator after an element is added to the form.

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `iTabindex` | **int** |  |

**Return Type:** *int*

the number of indexes, the element needs

[[go to top]](#formelementinterface)

---

