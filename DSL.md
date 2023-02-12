**Note**: Unless stated otherwise, the properties discussed in the following tables are assumed to be optional.

### Primitive Types 

| Name | Description | Examples |
| ---- | ----------- | ------- |
| `real` | A _real_ number (internally, it's an alias to `double`) | `100`, `12.3` |
| `array<T, n>` | An array of any type `T` of an optional size `n`. If `n` is not provided, the array has an unknown size  | `[10, 20, 30]` |
| `color` | The color type. It can either be a name of a predefined color, or an array of `real`s, indicating the respective RGB values | `[0.3, 0.2, 0.4]`, `"white"` |
| `tuple<A, B, C, ...>`| A tuple of the types `A`, `B`, `C`, and so on | `["translate", [1, 1, 1]]` |
| `point` | Represents a point in 3D space, with its `x`, `y`, and `z` coordinates. It's equivalent to `array<real, 3>` | `[0.2, 1, 0]` |
| `vector` | Represents a vector in 3D space, with its `x`, `y`, and `z` coordinates. It's equivalent to `array<real, 3>` | `[0.2, 1, 0]` |
| `transformation` | It can be any of the following transformation matrix: `scale`, `translate`, `rotate_x`, `rotate_y`, `rotate_z`, `shear`. They follow the general form of `[ <name-of-transformation>, value]`. `scale` and `translate` each has the value of type `array<point, 3>`. The rotation matrices each has a value of type `real`, representing the radian. `shear` has the value of type `array<real, 6>` | `["scale", [0.1, 0.2, 1]]`, `["rotate_x", 0.78539816339  /* PI / 4 */]`

The rest of the primitive types (e.g. `string`, `boolean`, etc) are no different from the ones you might already be familiar with in other languages.

### Camera

| Property | Type | Description | Default |
| -------- | ---- | ----------- | ------- |
| `h_size` | `real` | Width of the image | `0` |
| `v_size` | `real` | Height of the image | `0` |
| `field_of_view` | `real` | The angle indicating the parts visible to the camera | `0` |
| `transform` | `tuple<point, point, vector>` | The camera transformations `from`, `to` and `up` respectively | _identity matrix_ |
| `anti-aliasing` | `boolean` | Whether or not to use anti-aliasing | `false` |
| `background` | `color` or `pair<color, color>` | The background color of the scene. If a pair is provided, a linear interpolation is applied to the two colors. | `"black"` |

### World

| Property | Type | Description | Default |
| -------- | ---- | ----------- | ------- |
| `light` | [point_light](#point_light) | The source of light | `null` |
| `objects` | array<[shape](#shape)> | The objects/shapes in the 3D world | `array<shape>() /* empty array of shapes */`|

### Point Light

| Property | Type | Description | Default |
| -------- | ---- | ----------- | ------- |
| `position` | `point` | The position of the point light | `[0, 0, 0]` |
| `intensity`| `color` | The color of the light source | `[0, 0, 0] /* or "black" */` |

### Shape

| Property | Type | Description | Default |
| -------- | ---- | ----------- | ------- |
| `type` | `string` | The type of the shape (see [supported shapes](#supported_shapes)). | `"shape"` |
| `material` | [material](#material) | The type of the shape | `null` |
| `transform` | `array<transformation>` | The transformation applied to the shape | _identity matrix_ |

### Supported Shapes

Ecena supports the following shapes: **Sphere**, **Plane**, **Cube**, **Cylinder**, **Cone**, **Group**, **OBJ** and **Triangle**, and the base type **Shape** itself. The type value is the same as the shape name,
but in lowercase (e.g. `"sphere"` for Sphere, `"triangle"` for Triangle, etc.).

#### Shapes with Additional Properties

**Cylinder-like**

This applies to both Cone and Cylinder:

| Property | Type | Description | Default |
| -------- | ---- | ----------- | ------- |
| `minimum` or `min` | real | The lower value at which the cylinder-like shape is truncated | _-infinity_ |
| `maximum` or `max` | real | The upper value at which the cylinder-like shape is truncated | _infinity_ |
| `closed` | boolean | Whether or not the cylinder-like shape is closed at both ends | `false` |

**Group**

| Property | Type | Description | Default |
| -------- | ---- | ----------- | ------- |
| `children` | array<[shape](#shape)> | The shapes contained in this group | `array<shape>()` |
| `threshold` | `real` | The minimum number of children the group can have to invoke [BVH](https://en.wikipedia.org/wiki/Bounding_volume_hierarchy). If this value is not provided, the engine won't apply _BVH_ | `null` |

**OBJ**

| Property | Type | Description | 
| -------- | ---- | ----------- |
| `path` _[required, unless `source` is provided]_ | `string` | The path to the OBJ model |
| `source` _[required, unless `path` is provided]_| `string` | The OBJ data to render. Use this if you don't want to export from a path |

**Note**: The rest of the fields are similar to that of Group's. After all, OBJ models internally get converted to groups.

**Triangle**

| Property | Type | Description |
| -------- | ---- | ----------- |
| `points` **[required]** | `array<point, 3>` | The points of the triangle | 

### Material

| Property | Type | Description | Default |
| -------- | ---- | ----------- | ------- |
| `color` | `color` | The color of the material. If no pattern is provided, the color of the surface at any given point will be based on this parameter | `"white"` |
| `specular` | `real` | The reflection of the light source | `0.9` |
| `diffuse` | `real` | The reflection of light from a surface, depending on the angle between the light source and the surface normal | `0.9` |
| `ambient` | `real` | The light reflected from other objects in the scene | `0.1` |
| `pattern` | [pattern](#pattern) | The rules that decide how to color an object at a given point | `null` |
| `reflectivity` or `reflective` | `real` |How reflective the surface is. It goes from 0 to 1 inclusive, with 1 indicating a mirror-like surface. | `0` |
| `shininess` | `real` | Controls how small the _specular highlight_ will be. The higher the shininess, the smaller the highlight | `200` |
| `transparency` | `real` | Determines how transparent the material is | `0` |
| `refractive_index`| `real` | Controls the refraction, or how much the light will bend when it enters or exits the material | `1.0` |

### Pattern

TODO: Document patterns