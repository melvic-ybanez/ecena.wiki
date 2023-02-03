**Note**: Unless otherwise stated, the properties discussed in the following tables are assumed to be optional.

### Primitive Types 

| Name | Description | Examples |
| ---- | ----------- | ------- |
| `real` | A _real_ number (internally, it's an alias to the `double`) | `100`, `12.3` |
| `array<T, n>` | An array of any type `T` of an optional size `n`. If `n` is not provided, the array has an unknown size  | `[10, 20, 30]` |
| `color` | The color type. It can either be a name of a predefined color, or an array of `real`s, indicating the respective RGB values | `[0.3, 0.2, 0.4]`, `"white"` |
| `tuple<A, B, C, ...>`| A tuple of the types `A`, `B`, `C`, and so on | `["translate", [1, 1, 1]]` |
| `point` | Represents a point in 3D space, with its `x`, `y`, and `z` coordinates. It's equivalent to `array<real, 3>` | `[0.2, 1, 0]` |
| `vector` | Represents a vector in 3D space, with its `x`, `y`, and `z` coordinates. It's equivalent to `array<real, 3>` | `[0.2, 1, 0]` |

The rest of the primitive types (e.g. `string`, `boolean`, etc) are no different from the ones you might already be familiar with in other languages.

### Camera

| Property | Type | Description | Examples |
| -------- | ---- | ----------- | ------- |
| `h_size` | `real` | Width of the image | `1000` |
| `v_size` | `real` | Height of the image | `563` |
| `field_of_view` | real | The angle indicating the parts visible to the camera | `0.78539816339  /* PI / 4 */` |
| `transform` | `tuple<point, point, vector>` | The camera transformations `from`, `to` and `up` respectively | `[[0, 1.5, -5], [0, 1, 0], [0, 1, 0]]` |
| `anti-aliasing` | `boolean` | Whether or not to use anti-aliasing | `true` |
| `background` | `color` or `pair<color, color>` | The background color of the scene. If a pair is provided, a linear interpolation is applied to the two colors. | `[1, 1, 1]`, `"white"` |

### World

| Property | Type | Description |
| -------- | ---- | ----------- |
| `light` | `point_light` | The source of light |
| `objects` | `array<shape>` | The objects/shapes in the 3D world | 

### Point Light

| Property | Type | Description |
| -------- | ---- | ----------- |
| `position` | point | The position of the point light |
| `intensity`| color | The color of the light source |

### Shape

| Property | Type | Description |
| -------- | ---- | ----------- |
| `type`

| Property | Type | Description |
| -------- | ---- | ----------- |
| `type` | string | The type of the shape (see [supported shapes](#supported_shapes)). |

### Supported Shapes

Ecena supports the following shapes: Sphere, Plane, Cube, Cylinder, Cone, Group, and Triangle. The type value is the same as the shape name,
but in lowercase (e.g. `"sphere"` for Sphere, `"triangle"` for Triangle, etc.).
