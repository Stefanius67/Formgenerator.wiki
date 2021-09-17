<a name="formflags"></a>
Full name:     **\SKien\Formgenerator\FormFlags**    

---

### Class to handle all the different flags to control the form elements.






## Constants

| Constant  | Description |
|:---       |:---  |
|<a name="mandatory">`MANDATORY`|mandatory/required field. Attribute 'required' is set|
|<a name="required">`REQUIRED`|mandatory/required field. Attribute 'required' is set|
|<a name="hidden">`HIDDEN`|hidden field|
|<a name="read_only">`READ_ONLY`|readonly field|
|<a name="align_right">`ALIGN_RIGHT`|right text-align (buttons: align of the button)|
|<a name="add_dtu">`ADD_DTU`|field is extended with DTU (Date-Time-User) Button|
|<a name="add_selbtn">`ADD_SELBTN`|field is extendet with selectbutton (click calls javascript function OnSelect(strField) with fieldname|
|<a name="hint">`HINT`|static field is displayed as hint (set CSS class `.hint`)|
|<a name="error">`ERROR`|static field is displayed as error (set CSS class `.error`)|
|<a name="select_btn">`SELECT_BTN`|button with selectlist|
|<a name="show_value">`SHOW_VALUE`|display value for range/progress/meter element|
|<a name="browse_server">`BROWSE_SERVER`|connect edit/image with filemanager|
|<a name="disabled">`DISABLED`|field is disabled|
|<a name="info">`INFO`|display static field as info (set CSS class `.info`)|
|<a name="align_center">`ALIGN_CENTER`|center text-align (buttons: align of the button)|
|<a name="add_date_picker">`ADD_DATE_PICKER`|field is extended with Calendar-Button for datepicker|
|<a name="add_time_picker">`ADD_TIME_PICKER`|field is extended with Clock-Button for timepicker|
|<a name="no_zero">`NO_ZERO`|suppress zero-values|
|<a name="password">`PASSWORD`|input for password|
|<a name="file">`FILE`|file input|
|<a name="add_cur">`ADD_CUR`|add Currency - Suffix|
|<a name="trim">`TRIM`|trim content (leading / trailing blanks)|
|<a name="set_json_data">`SET_JSON_DATA`|set data for CKEdit through JS|
|<a name="bold">`BOLD`|font-weight: bold|
|<a name="replace_br_cr">`REPLACE_BR_CR`|replace '&lt;br/&gt;' / '&lt;br&gt; with CR|
|<a name="horz_arrange">`HORZ_ARRANGE`|arrange radio - buttons horizontal in a row|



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
| `wFlags` | **int**  | any combination of FormFlag constants |


[[go to top]](#formflags)

---

