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
        <td>add() : FormElementInterface</td>
        <td>Add a child to this element.</td>
    </tr>
    <tr>
        <td>addAttribute() : void</td>
        <td>Add any attribute.</td>
    </tr>
    <tr>
        <td>addClass() : void</td>
        <td>Add additional class to element.</td>
    </tr>
    <tr>
        <td>addDiv() : FormDiv</td>
        <td>Add a new div as child.</td>
    </tr>
    <tr>
        <td>addFieldSet() : FormFieldSet</td>
        <td>Add a new fieldset to the element.</td>
    </tr>
    <tr>
        <td>addLine() : FormLine</td>
        <td>Add new line to this fieldset</td>
    </tr>
    <tr>
        <td>addStyle() : void</td>
        <td>Add any style.</td>
    </tr>
    <tr>
        <td>adjustColHeight() : void</td>
        <td>Adjust the height of the two specified columns.</td>
    </tr>
    <tr>
        <td>getConfig() : ConfigInterface</td>
        <td></td>
    </tr>
    <tr>
        <td>getData() : FormDataInterface</td>
        <td></td>
    </tr>
    <tr>
        <td>getDebugMode() : bool</td>
        <td>Get state of the debug mode.</td>
    </tr>
    <tr>
        <td>getForm() : string</td>
        <td>Create HTML for defined form.</td>
    </tr>
    <tr>
        <td>getScript() : string</td>
        <td>Build needed configuration for JS scripts.</td>
    </tr>
    <tr>
        <td>getStyle() : string</td>
        <td>Build needed CSS styles.</td>
    </tr>
    <tr>
        <td>setAction() : void</td>
        <td>Set the action executed when submit the form.</td>
    </tr>
    <tr>
        <td>setClass() : void</td>
        <td>Set the CSS class of the element.</td>
    </tr>
    <tr>
        <td>setColWidth() : void</td>
        <td>Set width for the cols included in this element.</td>
    </tr>
    <tr>
        <td>setConfig() : void</td>
        <td></td>
    </tr>
    <tr>
        <td>setData() : void</td>
        <td></td>
    </tr>
    <tr>
        <td>setDebugMode() : void</td>
        <td>Sets the debug mode to output more information.</td>
    </tr>
    <tr>
        <td>setFormWidth() : void</td>
        <td>Set explicit width of the form.</td>
    </tr>
    <tr>
        <td>setID() : void</td>
        <td>Set ID for the element.</td>
    </tr>
    <tr>
        <td>setReadOnly() : void</td>
        <td>Sets the whole form to readonly.</td>
    </tr>
    <tr>
        <td>setTarget() : void</td>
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

