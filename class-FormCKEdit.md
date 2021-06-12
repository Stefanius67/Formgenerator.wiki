<a name="formckedit"></a>
Full name:     **\SKien\Formgenerator\FormCKEdit**    
Parent class:    **[\SKien\Formgenerator\FormTextArea](./class-FormTextArea)**  

---

**WYSIWYG - HTML input using CKEditor.**

uses CKEditor Version 4.15

For more information about download, install and integration of the CKEditor, see
CKEditorIntegration.md

To enable filebrowsing on the server for the insert mage and insert link functionality
the RichFilemanager is used. For more information see
RichFilemanager.md




## Constants

| Constant | Value | Description |
|:---      |:---  |:---  |
|<a name="tb_source">`TB_SOURCE`|0x2|'Source' - Button|
|<a name="tb_basic_styles">`TB_BASIC_STYLES`|0x4|Basic Styles:  Bold, Italic, Underline, Subscript, Superscript, RemoveFormat|
|<a name="tb_paragraph">`TB_PARAGRAPH`|0x8|Paragraph Formation: NumberedList, BulletedList, Outdent, Indent, JustifyLeft, -Center, -Right'|
|<a name="tb_links">`TB_LINKS`|0x10|Links: link, Unlink|
|<a name="tb_image">`TB_IMAGE`|0x20|Insert Image|
|<a name="tb_color">`TB_COLOR`|0x40|Colors: Text-, Backgroundcolor|
|<a name="tb_table">`TB_TABLE`|0x80|insert Table|
|<a name="tb_styles_select">`TB_STYLES_SELECT`|0x100|SelectBox for defined Styles|
|<a name="tb_templates">`TB_TEMPLATES`|0x200|Select predefined Templates|
|<a name="tb_placeholders">`TB_PLACEHOLDERS`|0x400|SelectBox for Placeholders|
|<a name="tb_snippet">`TB_SNIPPET`|0x800|Insert Codesnippet|
|<a name="tb_special_char">`TB_SPECIAL_CHAR`|0x1000|Insert Special Chars|
|<a name="tb_iframe">`TB_IFRAME`|0x2000|Insert Iframe|
|<a name="tb_small">`TB_SMALL`|0x4|small toolbar (only basic styles)|
|<a name="tb_insert">`TB_INSERT`|0x38a0|insert objects|
|<a name="tb_content">`TB_CONTENT`|0xfffff53d|toolbar for content edit (no colors, templates and objects)|
|<a name="tb_full">`TB_FULL`|0xfffffdfd|full toolbar (no templates)|
|<a name="btn_text">`BTN_TEXT`|0x1|custom button only with text|
|<a name="btn_icon">`BTN_ICON`|0x2|custom button only with icon|
|<a name="btn_text_icon">`BTN_TEXT_ICON`|0x3|custom button with text and icon|



## Overview
| Method | Description |
|:---  |:---         |
| [__construct](#__construct) |Creates a WYSIWYG editor.|
| [addAttribute](#addattribute) |Add any attribute.|
| [addClass](#addclass) |Add additional class to element.|
| [addCustomButton](#addcustombutton) |Add custom button to the beginning of the toolbar.|
| [addFlags](#addflags) |Add flags to element.|
| [addStyle](#addstyle) |Add any style.|
| [fromXML](#fromxml) |{@inheritDoc}|
| [getHTML](#gethtml) |Build the HTML-notation for the textarea|
| [getStyle](#getstyle) |Build CKEditor specific styles.|
| [getToolbar](#gettoolbar) |Returns currently defined toolbar.|
| [readAdditionalXML](#readadditionalxml) |{@inheritDoc}|
| [setAllowedContent](#setallowedcontent) |Specify allowed content (see documentation of CKEdit for details)|
| [setBodyID](#setbodyid) |Set the ID of the body.|
| [setBrowseFolderImageLinkURL](#setbrowsefolderimagelinkurl) ||
| [setBrowseFolderImageURL](#setbrowsefolderimageurl) ||
| [setBrowseFolderLinkURL](#setbrowsefolderlinkurl) ||
| [setClass](#setclass) |Set the CSS class of the element.|
| [setContentsCss](#setcontentscss) |Set the CSS file to use in the edit area.|
| [setExpandFolder](#setexpandfolder) |Set the folder to expand when call the filemanager.|
| [setID](#setid) |Set ID for the element.|
| [setMaxLength](#setmaxlength) |Set the maxlength attribute of the element.|
| [setPlaceholder](#setplaceholder) |Set placeholder to display on empty input element.|
| [setSelectImg](#setselectimg) |Set image and title for select-button.|
| [setSuffix](#setsuffix) |Set a suffix that is outputed after the element.|
| [setTitle](#settitle) |Set text for the elements title attribute.|
| [setToolbar](#settoolbar) |Define toolbar to display.|


## Methods

### __construct
Creates a WYSIWYG editor.
```php
public FormCKEdit::__construct(string $strName, int $iRows, string $strWidth = '100%', int $wFlags)
```


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `strName` | **string** |  |
| `iRows` | **int** |  |
| `strWidth` | **string** |  |
| `wFlags` | **int** |  |


[[go to top]](#formckedit)

---
### addCustomButton
Add custom button to the beginning of the toolbar.
```php
public FormCKEdit::addCustomButton(string $strName, string $strFunction, string $strIcon = '', int $iType = self::BTN_TEXT) : void

```
If icon specified take care it the path is absolute or relative to the script that
containing this CKEditor.

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `strName` | **string** | Name (Text) of the Button |
| `strFunction` | **string** | JS-Function to handle click (func gets editor as paramter) |
| `strIcon` | **string** | Icon for the button |
| `iType` | **int** | Type of the button (FormCKEdit::BTN_TEXT, FormCKEdit::BTN_ICON or FormCKEdit::BTN_TXET_ICON) |


[[go to top]](#formckedit)

---
### fromXML
{@inheritDoc}
```php
public static FormCKEdit::fromXML(\DOMElement $oXMLElement, \SKien\Formgenerator\FormCollection $oFormParent) : ?\SKien\Formgenerator\FormElement

```


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `oXMLElement` | **\DOMElement** |  |
| `oFormParent` | **\SKien\Formgenerator\FormCollection** |  |

**Return Type:** *?\SKien\Formgenerator\FormElement*



**See Also:**
* [\SKien\Formgenerator\FormElement::fromXML()](class-FormElement#fromxml())  

[[go to top]](#formckedit)

---
### getStyle
Build CKEditor specific styles.
```php
public FormCKEdit::getStyle() : string

```



**Return Type:** *string*



[[go to top]](#formckedit)

---
### getToolbar
Returns currently defined toolbar.
```php
public FormCKEdit::getToolbar() : int

```



**Return Type:** *int*



[[go to top]](#formckedit)

---
### readAdditionalXML
{@inheritDoc}
```php
public FormCKEdit::readAdditionalXML(\DOMElement $oXMLElement) : void

```


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `oXMLElement` | **\DOMElement** |  |


**See Also:**
* [\SKien\Formgenerator\FormElement::readAdditionalXML()](class-FormElement#readadditionalxml())  

[[go to top]](#formckedit)

---
### setAllowedContent
Specify allowed content (see documentation of CKEdit for details)
```php
public FormCKEdit::setAllowedContent(string $strAllowedContent = '') : void

```


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `strAllowedContent` | **string** | leave empty to allow everything (default) |


[[go to top]](#formckedit)

---
### setBodyID
Set the ID of the body.
```php
public FormCKEdit::setBodyID(string $strBodyID) : void

```
This is the ID of the 'Container' element in which the text to be edited here
should be displayed. This ID is required so that the correct CSS selectors are
used for the display here in the editor.

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `strBodyID` | **string** |  |


[[go to top]](#formckedit)

---
### setBrowseFolderImageLinkURL

```php
public FormCKEdit::setBrowseFolderImageLinkURL(string $strBrowseFolderImageLinkURL) : void

```


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `strBrowseFolderImageLinkURL` | **string** |  |


[[go to top]](#formckedit)

---
### setBrowseFolderImageURL

```php
public FormCKEdit::setBrowseFolderImageURL(string $strBrowseFolderImageURL) : void

```


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `strBrowseFolderImageURL` | **string** |  |


[[go to top]](#formckedit)

---
### setBrowseFolderLinkURL

```php
public FormCKEdit::setBrowseFolderLinkURL(string $strBrowseFolderLinkURL) : void

```


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `strBrowseFolderLinkURL` | **string** |  |


[[go to top]](#formckedit)

---
### setContentsCss
Set the CSS file to use in the edit area.
```php
public FormCKEdit::setContentsCss(string $strContentsCss) : void

```


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `strContentsCss` | **string** |  |


[[go to top]](#formckedit)

---
### setToolbar
Define toolbar to display.
```php
public FormCKEdit::setToolbar(int $lToolbar) : void

```


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `lToolbar` | **int** |  |


[[go to top]](#formckedit)

---


## Inherited methods

### addAttribute
Add any attribute.
```php
public FormElement::addAttribute(string $strName, string $strValue = '') : void

```
If the attribute allready exist, the value will be overwritten.

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `strName` | **string** | attribute name |
| `strValue` | **string** | attribute value |


[[go to top]](#formckedit)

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
| `strClass` | **string** |  |


[[go to top]](#formckedit)

---
### addFlags
Add flags to element.
```php
public FormElement::addFlags(int $wFlags) : void

```


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `wFlags` | **int** |  |


[[go to top]](#formckedit)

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
| `strName` | **string** | style |
| `strValue` | **string** | value |


[[go to top]](#formckedit)

---
### fromXML
{@inheritDoc}
```php
public static FormTextArea::fromXML(\DOMElement $oXMLElement, \SKien\Formgenerator\FormCollection $oFormParent) : ?\SKien\Formgenerator\FormElement

```


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `oXMLElement` | **\DOMElement** |  |
| `oFormParent` | **\SKien\Formgenerator\FormCollection** |  |

**Return Type:** *?\SKien\Formgenerator\FormElement*



**See Also:**
* [\SKien\Formgenerator\FormElement::fromXML()](class-FormElement#fromxml())  

[[go to top]](#formckedit)

---
### getHTML
Build the HTML-notation for the textarea
```php
public FormTextArea::getHTML() : string

```



**Return Type:** *string*



[[go to top]](#formckedit)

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
| `strClass` | **string** |  |


[[go to top]](#formckedit)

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
| `strExpandFolder` | **string** |  |


**See Also:**
* [\SKien\Formgenerator\FormFlags::BROWSE_SERVER](class-FormFlags#browse_server)  

[[go to top]](#formckedit)

---
### setID
Set ID for the element.
```php
public FormElement::setID(string $strID) : void

```


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `strID` | **string** |  |


[[go to top]](#formckedit)

---
### setMaxLength
Set the maxlength attribute of the element.
```php
public FormInput::setMaxLength(int $iMaxLength) : void

```


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `iMaxLength` | **int** |  |


[[go to top]](#formckedit)

---
### setPlaceholder
Set placeholder to display on empty input element.
```php
public FormInput::setPlaceholder(string $strPlaceholder) : void

```


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `strPlaceholder` | **string** |  |


[[go to top]](#formckedit)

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
| `strImg` | **string** | image to display (leave blank for default &#039;search&#039; - button) |
| `strTitle` | **string** | (default = &#039;&#039;) |


**See Also:**
* [\SKien\Formgenerator\FormFlags::ADD_SELBTN](class-FormFlags#add_selbtn)  

[[go to top]](#formckedit)

---
### setSuffix
Set a suffix that is outputed after the element.
```php
public FormInput::setSuffix(string $strSuffix) : void

```


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `strSuffix` | **string** |  |


[[go to top]](#formckedit)

---
### setTitle
Set text for the elements title attribute.
```php
public FormElement::setTitle(string $strTitle) : void

```


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `strTitle` | **string** |  |


[[go to top]](#formckedit)

---

