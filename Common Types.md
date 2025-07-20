## Primitives

- Int: A whole number, eg: `1234`
- Float: Any number, eg: `1234.5678`
- Boolean: `true` or `false`
- String: A string, eg: `"Hello !"`
- List&lt;X&gt;: A list of elements of type X, for example a `List<Int>` would look like `[ 1, 2, 3 ]`

## Minecraft Types

- ResourceKey&lt;X&gt;: a [Resource Location](https://minecraft.wiki/w/Resource_location) represented by a string, eg: `minecraft:stone`. X represents which type of data is loaded,
- Tag&lt;X&gt;: a Minecraft [Tag](https://minecraft.wiki/w/Tag_(Java_Edition))
- [Texture](https://minecraft.wiki/w/Textures): a resource location representing a texture
- [Model](https://minecraft.wiki/w/Model)
- [Fluid](https://minecraft.wiki/w/Fluid)

## Other types:

- VectorXY: A vector of X elements of type Y (i is Int, f is Float), represented as a list of X elements. For example a `Vector3f` would be a list of 3 floats so ` [ 1.2, 3.4, 5.6 ] `

## Northstar Types:

- [Planet Dimension](https://github.com/Astronauts-of-Create/Northstar-Redux/wiki/Planet-Dimension)
- [Planet](https://github.com/Astronauts-of-Create/Northstar-Redux/wiki/Planet)
- [Orbit](https://github.com/Astronauts-of-Create/Northstar-Redux/wiki/Planet#-orbit)
- [Planet Visibility Rule](https://github.com/Astronauts-of-Create/Northstar-Redux/wiki/Planet#-visibility-rule)
- [Planet Renderer](https://github.com/Astronauts-of-Create/Northstar-Redux/wiki/Planet#planet-renderer)
- [Filter](https://github.com/Astronauts-of-Create/Northstar-Redux/wiki/Filter)&lt;X&gt;
- [World Function](https://github.com/Astronauts-of-Create/Northstar-Redux/wiki/World-Function)
- [Fuel Type](https://github.com/Astronauts-of-Create/Northstar-Redux/wiki/Fuel)

## Objects

JSON objects are represented as tables on the wiki including their supported fields, type and optional default values.

- Field: The name of the field that must be declared in the object
- The type of the field, see above for more information on specific types. For the `type` field the Type column represents the constant value that must be used.
- Default: the default value that would be used if that field isn't specified. If marked "-" then no default is defined and the field must be specified or else the object will fail to load.
- Description: More details about what the field does

For example given the following definition:

| Field             | Type                     | Default | Description                    |
|-------------------|--------------------------|---------|--------------------------------|
| `type`            | `northstar:example`      | -       | -                              |
| `meaning_of_life` | Int                      | 42      | The meaning of life            |
| `is_it_real`      | Boolean                  | True    | If the meaning of life is real |
| `some_block`      | ResourceKey&lt;Block&gt; | -       | A Minecraft block              |


A value might look like this:

```json
{
  "type": "northstar:example",
  "meaning_of_life": 43,
  "is_it_real": false,
  "some_block": "minecraft:grass"
}
```

### Notes:

All temperatures are in Celsius. They are automatically converted to whichever unit the player is using.
