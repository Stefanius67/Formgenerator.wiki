<a name="nullformdata"></a>
Full name:     **\SKien\Formgenerator\NullFormData**    
Parent class:    **[\SKien\Formgenerator\AbstractFormData](./class-AbstractFormData)**  

---

**Empty FormData class.**

If no formdata is passed to the formgenerator, instance of this class is
created internaly. This ensures that a valid instance is always set
internally and this not have to be checked at every point in the code
where the data provider is accessed.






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




[[go to top]](#nullformdata)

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

[[go to top]](#nullformdata)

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

[[go to top]](#nullformdata)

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
| `aOptions` | **array** | associative array with &#039;option&#039; =&gt; value elements |


[[go to top]](#nullformdata)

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


[[go to top]](#nullformdata)

---

