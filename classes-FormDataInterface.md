## FormDataInterface
Full name:     **\SKien\Formgenerator\FormDataInterface**    

---

**Interface that must be implementet by the Data object that is passed
as form data to the formgenerator**








## Overview
| Method | Description |
|:---  |:---         |
| [getSelectOptions](#getselectoptions) |The FormGenerator tries to get the select options for select fields through this method by the name of the input element.|
| [getValue](#getvalue) |The FormGenerator tries to get the value for each input element through this method by the name of the input element.|


## Methods

### getSelectOptions
The FormGenerator tries to get the select options for select fields through this
method by the name of the input element.
```php
public FormDataInterface::getSelectOptions(string $strName) : array

```
The FormGenerator expects an associative array, where the key must contain the available
option names and the value the associated value.

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `strName` | **string** |  |

**Return Type:** *array*



<div style="text-align: right"><a href="#formdatainterface">[go to top]</a></div>

---
### getValue
The FormGenerator tries to get the value for each input element through this
method by the name of the input element.
```php
public FormDataInterface::getValue(string $strName) : mixed

```
The return type depends on the type of input element, the data is fetched for.

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `strName` | **string** |  |

**Return Type:** *mixed*



<div style="text-align: right"><a href="#formdatainterface">[go to top]</a></div>

---


---
> 2021-06-10 using [phpDocumentor](http://www.phpdoc.org/) / Stefanius <s.kientzler@online.de>
