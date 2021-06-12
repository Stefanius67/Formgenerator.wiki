<a name="formflags"></a>
Full name:     **\SKien\Formgenerator\FormFlags**    

---

**Class to handle all the different flags to control the form elements.**






## Constants

| Constant | Value | Description |
|:---      |:---  |:---  |
|<a name="mandatory">`MANDATORY`|0x1|mandatory/required field. Attribute 'required' is set|
|<a name="required">`REQUIRED`|0x1|mandatory/required field. Attribute 'required' is set|
|<a name="hidden">`HIDDEN`|0x2|hidden field|
|<a name="read_only">`READ_ONLY`|0x4|readonly field|
|<a name="align_right">`ALIGN_RIGHT`|0x8|right text-align (buttons: align of the button)|
|<a name="add_dtu">`ADD_DTU`|0x10|field is extended with DTU (Date-Time-User) Button|
|<a name="add_selbtn">`ADD_SELBTN`|0x20|field is extendet with selectbutton (click calls javascript function OnSelect(strField) with fieldname|
|<a name="hint">`HINT`|0x40|static field is displayed as hint (set CSS class `.hint`)|
|<a name="error">`ERROR`|0x80|static field is displayed as error (set CSS class `.error`)|
|<a name="select_btn">`SELECT_BTN`|0x100|button with selectlist|
|<a name="show_value">`SHOW_VALUE`|0x100|display value for range/progress/meter element|
|<a name="browse_server">`BROWSE_SERVER`|0x200|connect edit/image with filemanager|
|<a name="disabled">`DISABLED`|0x400|field is disabled|
|<a name="info">`INFO`|0x800|display static field as info (set CSS class `.info`)|
|<a name="align_center">`ALIGN_CENTER`|0x1000|center text-align (buttons: align of the button)|
|<a name="add_date_picker">`ADD_DATE_PICKER`|0x2000|field is extended with Calendar-Button for datepicker|
|<a name="add_time_picker">`ADD_TIME_PICKER`|0x4000|field is extended with Clock-Button for timepicker|
|<a name="no_zero">`NO_ZERO`|0x8000|suppress zero-values|
|<a name="password">`PASSWORD`|0x10000|input for password|
|<a name="file">`FILE`|0x20000|file input|
|<a name="add_cur">`ADD_CUR`|0x40000|add Currency - Suffix|
|<a name="trim">`TRIM`|0x80000|trim content (leading / trailing blanks)|
|<a name="set_json_data">`SET_JSON_DATA`|0x200000|set data for CKEdit through JS|
|<a name="bold">`BOLD`|0x400000|font-weight: bold|
|<a name="replace_br_cr">`REPLACE_BR_CR`|0x800000|replace '&lt;br/&gt;' / '&lt;br&gt; with CR|
|<a name="horz_arrange">`HORZ_ARRANGE`|0x1000000|arrange radio - buttons horizontal in a row|



## Overview
| Method | Description |
|:---  |:---         |
| [__construct](#__construct) |create a flag object|


## Methods

### __construct
create a flag object
```php
public FormFlags::__construct(int $wFlags)
```


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `wFlags` | **int** | any combination of FormFlag constants |


[[go to top]](#formflags)

---

