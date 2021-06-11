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

| Constant | Value |
|:---      |:---  |
|`TB_SOURCE`|0x2|
|`TB_BASIC_STYLES`|0x4|
|`TB_PARAGRAPH`|0x8|
|`TB_LINKS`|0x10|
|`TB_IMAGE`|0x20|
|`TB_COLOR`|0x40|
|`TB_TABLE`|0x80|
|`TB_STYLES_SELECT`|0x100|
|`TB_TEMPLATES`|0x200|
|`TB_PLACEHOLDERS`|0x400|
|`TB_SNIPPET`|0x800|
|`TB_SPECIAL_CHAR`|0x1000|
|`TB_IFRAME`|0x2000|
|`TB_SMALL`|0x4|
|`TB_INSERT`|0x38a0|
|`TB_CONTENT`|0xfffff53d|
|`TB_FULL`|0xfffffdfd|
|`BTN_TEXT`|0x1|
|`BTN_ICON`|0x2|
|`BTN_TEXT_ICON`|0x3|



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
| [getHTML](#gethtml) |Build the HTML-notation for the input element.|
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
| [setSelectImg](#setselectimg) |set image and title for select-button (leave strImg blank for default 'search')|
| [setSuffix](#setsuffix) ||
| [setTabindex](#settabindex) |Set the tab index of the element.|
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
* \SKien\Formgenerator\FormElement::fromXML() -   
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
* \SKien\Formgenerator\FormElement::readAdditionalXML() -   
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

### __construct
Create any kind of form element.
```php
public FormElement::__construct(int $wFlags)
```


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `wFlags` | **int** | any combination of FormFlag constants |


**See Also:**
* \SKien\Formgenerator\FormFlags -   
[[go to top]](#formckedit)

---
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
public static FormInput::fromXML(\DOMElement $oXMLElement, \SKien\Formgenerator\FormCollection $oFormParent) : ?\SKien\Formgenerator\FormElement

```


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `oXMLElement` | **\DOMElement** |  |
| `oFormParent` | **\SKien\Formgenerator\FormCollection** |  |

**Return Type:** *?\SKien\Formgenerator\FormElement*



**See Also:**
* \SKien\Formgenerator\FormElement::fromXML() -   
[[go to top]](#formckedit)

---
### getHTML
Build the HTML-notation for the input element.
```php
public FormInput::getHTML() : string

```
{@inheritDoc}


**Return Type:** *string*



**See Also:**
* \SKien\Formgenerator\FormElement::getHTML() -   
[[go to top]](#formckedit)

---
### readAdditionalXML
{@inheritDoc}
```php
public FormInput::readAdditionalXML(\DOMElement $oXMLElement) : void

```


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `oXMLElement` | **\DOMElement** |  |


**See Also:**
* \SKien\Formgenerator\FormElement::readAdditionalXML() -   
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


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `strExpandFolder` | **string** |  |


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
set image and title for select-button (leave strImg blank for default 'search')
```php
public FormInput::setSelectImg(string $strImg, string $strTitle = '') : void

```


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `strImg` | **string** |  |
| `strTitle` | **string** | (default = &#039;&#039;) |


[[go to top]](#formckedit)

---
### setSuffix

```php
public FormInput::setSuffix(string $strSuffix) : void

```


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `strSuffix` | **string** |  |


[[go to top]](#formckedit)

---
### setTabindex
Set the tab index of the element.
```php
public FormInput::setTabindex(int $iTabindex) : int

```
Method is called from the PageGenerator after an element is added to the form.

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `iTabindex` | **int** |  |

**Return Type:** *int*

the number of indexes, the element needs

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

