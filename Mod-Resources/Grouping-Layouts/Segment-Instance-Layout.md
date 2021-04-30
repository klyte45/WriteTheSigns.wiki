*Segment Instance Layouts* are used as model for placing in city network segments, like roads, railroads, pedestrian paths and others. As they are instance dependencies, they only exists outside a container in the city savegame if it gets exported into the [library](WTS-Libraries).

# Attributes
| **Field**                                 |**Valid values**| **Description** |
|:------------------------------------------|:-------:|-----------------|
|`saveName`|free text| The name of the layout. Must be unique if in a [Library](WTS-Libraries), but may repeat in a segment instance container (not recommended).|
|`propLayoutName`|[Prop layout's `saveName` value](Prop-Layout)|The prop layout to be used.|
|`simplePropName`|prop internal name| The simple prop to be used. Ignored if `propLayoutName` is set.|
|`inverted`|`true`<BR>`false`| If true, it will rotate the prop 180° in Y axis from the middle of segment width.|
|`segmentPosition`|`0.000` to `1.000`| Position relative of lenght of the path, being `0.000` the middle of the start node and `1.000` the middle of end node. Intermediate values will follow the segment curve format.|

# Element `TextParameters`
See [the specific page about it](Text-Spot-XML;-Text-Parameters)

# Elements `position`, `scale` and `rotation`

All them are `Vector3` instances, so them have attributes `x`, `y` and `z` that represents:

* `position`: the relative position from the point of the segment curve at `segmentPosition` position, ***coming from `segmentPosition="0.000"`, at border of the halfwidth at right side (left side if `inverted=true`)***.     
    * `x` is the axis **left/right** (if equals to `segment halfwidth * -1`, then will be placed at center of the segment)
    * `y` is the axis **up/down**
    * `z` is the axis **front/behind** (not considering the segment curve)
* `rotation`: the relative rotation from the center of the ***prop layout***. 
    * `x` is the axis **left/right**, so rotates in cycle **Back/Down/Front/Up**
    * `y` is the axis **up/down**, so rotates in cycle **Back/Left/Front/Right** (Paralel to the ground)
    * `z` is the axis **front/behind**, so rotates in cycle **Up/Left/Down/Right** 
* `scale`: the scale of the prop/prop layout relative to the ***prop original size***. 
    * `x` is the axis **left/right**
    * `y` is the axis **up/down**
    * `z` is the axis **front/behind**




