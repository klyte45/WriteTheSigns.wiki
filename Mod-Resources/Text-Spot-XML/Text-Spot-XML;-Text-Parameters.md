# In layouts
The parameterized text descriptors are displayed in XML in the folowing attributes inside the `textDescriptor` or equivalent tag. Example:
```
<textDescriptor  textContent="ParameterizedText" parameterIdx="1" defaultParameterValue="EXIT" parameterDisplayName="Custom message text" ...>
```

There are some values allowed in the `textContent` attribute:
* Value `textContent="ParameterizedText"`: 
This will make the parameter value in the instance to be displayed as is. Useful for texts that could be different depending of the context, like information boards telling about a fixed exit destination in a Highway or a platform access info in a board of a station building.

* Value `textContent="ParameterizedGameSpriteIndexed"`: 
This will make the parameter render a Sprite from the image parameters listed in next section.

* Value `textContent="ParameterizedGameSprite"`: 
It's the codiname for the "Sprite slideshow" parameter. Use the folder as parameter value as listed below

In the UI, each `textContent` value will display a different message in parameter description, showing the default value set in `defaultParameterValue` if it's filled, as well the parameter short description specified in the `parameterDisplayName` attribute.

The `parameterIdx` is used to index the values. It's used in instances at `ValueContainer` tag's `id` attribute, as shown in next topic. Multiple different `textDescriptors` can read the value from the same index, if needed.

# In instances

This element contains the instance parameter slots that can be addressed by [Prop layout](Prop-Layout). They won't appear in the text spot xml element itself, just in the [Building Instance Layouts](Building-Instance-Layout) and [Segment Instance Layouts](Segment-Instance-Layout).

They appear in XML as a sub block inside the `boardDescriptor` element for the Buildings Instance Layouts. Example:
```
    <CustomParameters>
        <ValueContainer id="1">
            <Value>Plataformas 1  &amp; 4 - Saída</Value>
        </ValueContainer>
    </CustomParameters>
```
Also they appear in XML as a sub block inside the `item` element for the Segment Instance Layouts. Example:
```
    <TextParametersV3>
        <ValueContainer id="0">
            <Value>assetImage://&lt;ROOT&gt;/R-04a</Value>
        </ValueContainer>
    </TextParametersV3>
```

`ValueContainer`'s `id` field indicates which parameter will be filled with that information. Since 0.3, the UI only show the parameters that were used at least once in the model, not always a list with 10 parameters, and will display the description informed in the layout data.

# The special parameter values
Since 0.3, some special values, preceeded by a protocol, can be used to address some special values:

| `Value` inner text pattern | Description |
|:-------------------------|--------------|
|`image://[folder]/[file]` | Address to a single file in the Sprites subfolder specified. If the folder is `<ROOT>`, it will search the image in the root of the [Sprites](WTS-Images) folder or get from default game image atlas. The `<ROOT>` folder images will always be preceeded by the `K45_WTS_` prefix in their names.|
|`assetImage://<ROOT>/[file]`| Will search a file in the `K45WTS_Sprites` of the current asset being referenced as base. This folder can be bundled with the asset to send to Workshop and currently have no support to subfolder - only the `<ROOT>` value is valid.|
|`folder://[folder]`| Address to a subfolder in the [Sprites](WTS-Images) folder, or all images in root level of that folder if folder value is `<ROOT>`. Used by slideshow parameters, to know where to source the images. |
|`assetFolder://<ROOT>`| Address to the whole `K45WTS_Sprites` folder images in the current base asset folder.