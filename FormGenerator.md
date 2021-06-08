extends `FormCollection`

***

An instance of this class is the starting point of each form.
Before doing the formdefinition, some minimum prerequisites have to be fulfilled:
- specify the [configuration](#setConfig)
- specify the [formaction](#setAction)

## Methods of the class

<table><tbody>
    <tr>
        <th>Method</th>
        <th>Description</th>
    </tr>
    <tr>
        <td><a href="#__construct">__construct()</a> : mixed</td>
        <td>Create a FormGenerator.</td>
    </tr>
    <tr>
        <td><a href="#add">add()</a> : FormElementInterface</td>
        <td>Add a child to this element.</td>
    </tr>
    <tr>
        <td><a href="#addAttribute">addAttribute()</a> : void</td>
        <td>Add any attribute.</td>
    </tr>
    <tr>
        <td><a href="#addClass">addClass()</a> : void</td>
        <td>Add additional class to element.</td>
    </tr>
    <tr>
        <td><a href="#addDiv">addDiv()</a> : FormDiv</td>
        <td>Add a new div as child.</td>
    </tr>
    <tr>
        <td><a href="#addFieldSet">addFieldSet()</a> : FormFieldSet</td>
        <td>Add a new fieldset to the element.</td>
    </tr>
    <tr>
        <td><a href="#addLine">addLine()</a> : FormLine</td>
        <td>Add new line to this fieldset</td>
    </tr>
    <tr>
        <td><a href="#addStyle">addStyle()</a> : void</td>
        <td>Add any style.</td>
    </tr>
    <tr>
        <td><a href="#adjustColHeight">adjustColHeight()</a> : void</td>
        <td>Adjust the height of the two specified columns.</td>
    </tr>
    <tr>
        <td><a href="#getConfig">getConfig()</a> : ConfigInterface</td>
        <td></td>
    </tr>
    <tr>
        <td><a href="#getData">getData()</a> : FormDataInterface</td>
        <td></td>
    </tr>
    <tr>
        <td><a href="#getDebugMode">getDebugMode()</a> : bool</td>
        <td>Get state of the debug mode.</td>
    </tr>
    <tr>
        <td><a href="#getForm">getForm()</a> : string</td>
        <td>Create HTML for defined form.</td>
    </tr>
    <tr>
        <td><a href="#getScript">getScript()</a> : string</td>
        <td>Build needed configuration for JS scripts.</td>
    </tr>
    <tr>
        <td><a href="#getStyle">getStyle()</a> : string</td>
        <td>Build needed CSS styles.</td>
    </tr>
    <tr>
        <td><a href="#setAction">setAction()</a> : void</td>
        <td>Set the action executed when submit the form.</td>
    </tr>
    <tr>
        <td><a href="#setClass">setClass()</a> : void</td>
        <td>Set the CSS class of the element.</td>
    </tr>
    <tr>
        <td><a href="#setColWidth">setColWidth()</a> : void</td>
        <td>Set width for the cols included in this element.</td>
    </tr>
    <tr>
        <td><a href="#setConfig">setConfig()</a> : void</td>
        <td></td>
    </tr>
    <tr>
        <td><a href="#setData">setData()</a> : void</td>
        <td></td>
    </tr>
    <tr>
        <td><a href="#setDebugMode">setDebugMode()</a> : void</td>
        <td>Sets the debug mode to output more information.</td>
    </tr>
    <tr>
        <td><a href="#setFormWidth">setFormWidth()</a> : void</td>
        <td>Set explicit width of the form.</td>
    </tr>
    <tr>
        <td><a href="#setID">setID()</a> : void</td>
        <td>Set ID for the element.</td>
    </tr>
    <tr>
        <td><a href="#setReadOnly">setReadOnly()</a> : void</td>
        <td>Sets the whole form to readonly.</td>
    </tr>
    <tr>
        <td><a href="#setTarget">setTarget()</a> : void</td>
        <td>Set the target</td>
    </tr>
</tbody></table>

***

### __construct()
Create a FormGenerator.
```php
public __construct(FormDataInterface $oData[, string $strID = 'FormGenerator' ]) : mixed
```
#### Parameters

`$oData : FormDataInterface`

`$strID : string = 'FormGenerator'`

