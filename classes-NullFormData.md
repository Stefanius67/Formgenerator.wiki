## NullFormData
Full name:     **\SKien\Formgenerator\NullFormData**    
Parent class:    **[\SKien\Formgenerator\AbstractFormData](./classes-AbstractFormData)**  

---

**Empty FormData used to initialize FormGenerator Data member.**








## Overview
| Method | Description |
|:---  |:---         |
| [__construct](#__construct) |create empty array for both iterators.|
| [getSelectOptions](#getselectoptions) |Get the select options for specified element.|
| [getValue](#getvalue) |Get the value for the specified element.|
| [setSelectOptions](#setselectoptions) |Set select options for specified element.|
| [setValue](#setvalue) |Set value for specified element.|


## Methods

### __construct
create empty array for both iterators.
```php
public NullFormData::__construct()
```




<div style="text-align: right"><a href="#nullformdata">[go to top]</a></div>

---


## Inherited methods

### getSelectOptions
Get the select options for specified element.
```php
public AbstractFormData::getSelectOptions(string $strName) : array

```


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `strName` | **string** | name of the element |

**Return Type:** *array*

empty array, if no options for requested element available

<div style="text-align: right"><a href="#nullformdata">[go to top]</a></div>

---
### getValue
Get the value for the specified element.
```php
public AbstractFormData::getValue(string $strName) : mixed

```


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `strName` | **string** | name of the element |

**Return Type:** *mixed*

empty string, if no value for requested element available

<div style="text-align: right"><a href="#nullformdata">[go to top]</a></div>

---
### setSelectOptions
Set select options for specified element.
```php
public AbstractFormData::setSelectOptions(string $strName, array $aOptions) : void

```


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `strName` | **string** | name of the element |
| `aOptions` | **array** | associative array of &#039;option&#039; =&gt; value |


<div style="text-align: right"><a href="#nullformdata">[go to top]</a></div>

---
### setValue
Set value for specified element.
```php
public AbstractFormData::setValue(string $strName, mixed $value) : void

```


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `strName` | **string** | name of the element |
| `value` | **mixed** | value to set |


<div style="text-align: right"><a href="#nullformdata">[go to top]</a></div>

---


---
> 2021-06-10 using [phpDocumentor](http://www.phpdoc.org/) / Stefanius <s.kientzler@online.de>
