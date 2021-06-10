## FormFlags
Full name:     **\SKien\Formgenerator\FormFlags**    

---

**Class to handle all the different flags to control the form elements.**

#### History
- *2021-01-18*   initial version




## Constants

| Constant | Value |
|:---      |:---  |
|`ALIGN_LEFT`|0x0|
|`MANDATORY`|0x1|
|`HIDDEN`|0x2|
|`READ_ONLY`|0x4|
|`ALIGN_RIGHT`|0x8|
|`ADD_DTU`|0x10|
|`ADD_SELBTN`|0x20|
|`HINT`|0x40|
|`ERROR`|0x80|
|`SELECT_BTN`|0x100|
|`SHOW_VALUE`|0x100|
|`BROWSE_SERVER`|0x200|
|`DISABLED`|0x400|
|`INFO`|0x800|
|`ALIGN_CENTER`|0x1000|
|`ADD_DATE_PICKER`|0x2000|
|`ADD_TIME_PICKER`|0x4000|
|`NO_ZERO`|0x8000|
|`PASSWORD`|0x10000|
|`FILE`|0x20000|
|`ADD_CUR`|0x40000|
|`TRIM`|0x80000|
|`SET_JSON_DATA`|0x200000|
|`BOLD`|0x400000|
|`REPLACE_BR_CR`|0x800000|
|`HORZ_ARRANGE`|0x1000000|



## Overview
| Method | Description |
|:---  |:---         |
| [__construct](#__construct) |create a flag object|
| [add](#add) |Add specified flags.|
| [getButtonFlags](#getbuttonflags) |Check if one of the selectbutton - flags is specified.|
| [getFlags](#getflags) |Get current flags.|
| [isSet](#isset) |Check if one of the requested flags is set.|
| [remove](#remove) |Remove specified flag(s).|


## Methods

### __construct
create a flag object
```php
public FormFlags::__construct(int $wFlags)
```


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `wFlags` | **int** |  |


<div style="text-align: right"><a href="#formflags">[go to top]</a></div>

---
### add
Add specified flags.
```php
public FormFlags::add(int $wFlags) : void

```


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `wFlags` | **int** |  |


<div style="text-align: right"><a href="#formflags">[go to top]</a></div>

---
### getButtonFlags
Check if one of the selectbutton - flags is specified.
```php
public FormFlags::getButtonFlags() : int

```



**Return Type:** *int*



<div style="text-align: right"><a href="#formflags">[go to top]</a></div>

---
### getFlags
Get current flags.
```php
public FormFlags::getFlags() : int

```



**Return Type:** *int*



<div style="text-align: right"><a href="#formflags">[go to top]</a></div>

---
### isSet
Check if one of the requested flags is set.
```php
public FormFlags::isSet(int $wFlags) : bool

```


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `wFlags` | **int** |  |

**Return Type:** *bool*



<div style="text-align: right"><a href="#formflags">[go to top]</a></div>

---
### remove
Remove specified flag(s).
```php
public FormFlags::remove(int $wFlags) : void

```


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `wFlags` | **int** |  |


<div style="text-align: right"><a href="#formflags">[go to top]</a></div>

---


---
> 2021-06-10 using [phpDocumentor](http://www.phpdoc.org/) / Stefanius <s.kientzler@online.de>
