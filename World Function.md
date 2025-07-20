# World Function

World functions are functions that output a number based on a world and a position in said world.
They are currently used for planet temperatures/wind multipliers.

### Constant

Constant values can be inlined as numbers directly.

| Field   | Type                 | Description        |
|---------|----------------------|--------------------|
| `type`  | `northstar:constant` | -                  |
| `value` | Float                | The constant value |

Example (inline):
```json
1.0
```
Example (full):
```json
{
  "type": "northstar:constant",
  "value": 1.0
}
```

### Expression

> [!WARNING]
> Expressions will not be available with the initial release of the planet system as the underlying library is still being worked on.  
> Once released, expressions are likely to fully replace World Functions due to the simpler syntax and better performance.

Expression values can be inlined as strings directly if they do not require any variables.  
~~For a list of available operators/functions, see [...]'s documentation.~~  
Please note that expressions are fast (really, really fast) and should be preferred over piling world functions on top of each other. Most that can be achieved from world functions can be done in a single expression without variables.  
See the [expression replacement](#expression-replacement) section for more info.

| Field  | Type                              | Description                  |
|--------|-----------------------------------|------------------------------|
| `type` | `northstar:expression`            | -                            |
| `expr` | String                            | The expression               |
| `vars` | Map&lt;String, World Function&gt; | Variables for the expression |

Example (inline):
```json
"1 + 1"
```
Example (full):
```json
{
  "type": "northstar:constant",
  "expr": "9 + 10", // 21
  "vars": {
    "two": "1 + 1" // inline expression
  }
}
```

### Arithmetic

| Field  | Type                   | Description         |
|--------|------------------------|---------------------|
| `type` | `northstar:arithmetic` | -                   |
| `mode` | Arithmetic operator    | See below           |
| `a`    | World Function         | The first function  |
| `b`    | World Function         | The second function |

#### Arithmetic Operators

| Type   | Value             |
|--------|-------------------|
| `add`  | a + b             |
| `sub`  | a - b             |
| `mul`  | a * b             |
| `div`  | a / b             |
| `mod`  | a % b             |
| `emod` | ((a % b) + b) % b |

Example:
```json
{
  "type": "northstar:arithmetic",
  "mode": "add",
  "a": 1.0,
  "b": 2.0
}
```

### Curve

| Field           | Type                              | Description                                                                 |
|-----------------|-----------------------------------|-----------------------------------------------------------------------------|
| `type`          | `northstar:curve`                 | -                                                                           |
| `interpolation` | String                            | The curve type, see below for possible values                               |
| `points`        | Map&lt;Number, World Function&gt; | Keys must be strings as per json standards but they should parse to numbers |
| `key`           | World Function                    | The key used to evaluate the function                                       |

| Key      | Information                                                                |
|----------|----------------------------------------------------------------------------|
| `linear` | [Linear interpolation](https://en.wikipedia.org/wiki/Linear_interpolation) |

The following example curve linearly interpolates temperature based on the time of day:
```json
{
  "type": "northstar:curve",
  "key": {
    "type": "northstar:time",
    "wrap": true
  },
  "interpolation": "linear",
  "points": {
        "0": 10.0, // 10°C at 6 AM
     "1000": 20.0, // 20°C at 7 AM
    "12000": 20.0, // 20°C at 6 PM
    "13000": 10.0  // 10°C at 7 PM
  }
}
```

### Light

Reads the light level in the world at the sampled position

| Field       | Type              | Default | Description                                          |
|-------------|-------------------|---------|------------------------------------------------------|
| `type`      | `northstar:light` | -       | -                                                    |
| `mode`      | LightMode         | -       | The light mode to get, see below for possible values |
| `normalize` | Boolean           | false   | Whether to normalize the light level                 |

#### Light modes

| Mode         | Info                                                     |
|--------------|----------------------------------------------------------|
| `block`      | Block light level                                        |
| `sky`        | Sky light level                                          |
| `darken`     | Amount of light levels the world is darkened by at night |
| `sky_darken` | `max(0, sky - darken)`                                   |
| `min`        | Minimum of sky or block                                  |
| `max`        | Maximum of sky or block                                  |

### Dispatchable Functions &lt;T&gt;

A default entry must be defined with the key `minecraft:fallback` to be used when no entry is matched.

| Field     | Type                          | Description                           |
|-----------|-------------------------------|---------------------------------------|
| `type`    | Resource Location             | -                                     |
| `entries` | List&lt;DispatchableEntry&gt; | The possible entries of that function |

#### Dispatchable Entry

| Field   | Type                           | Description                                   |
|---------|--------------------------------|-----------------------------------------------|
| `key`   | Either&lt;T, List&lt;T&gt;&gt; | One or more keys this entry applies to        |
| `value` | World Function                 | The value to apply when this entry is matched |

#### Possible types

##### Biome

Type: `northstar:biome`  
Biomes: See the [Minecraft wiki](https://minecraft.wiki/w/Biome#Biome_IDs).

##### Block

Type: `northstar:block`
Blocks: See the [Minecraft wiki](https://minecraft.wiki/w/Block#List_of_blocks).

##### Weather

Type: `northstar:weather`

| Weather                | Notes                                                                                                                        |
|------------------------|------------------------------------------------------------------------------------------------------------------------------|
| `minecraft:clear`      | -                                                                                                                            |
| `minecraft:raining`    | Storms on other different planets currently use rain but will be changed to their own IDs once the weather system is updated |
| `minecraft:thundering` | -                                                                                                                            |

### Time

| Field  | Type             | Default | Description                                                                 |
|--------|------------------|---------|-----------------------------------------------------------------------------|
| `type` | `northstar:time` | -       | -                                                                           |
| `wrap` | Boolean          | true    | Whether the time should be wrap between 0-24000 or be the global world time |
| `days` | Boolean          | false   | Whether to convert from ticks to days                                       |

## Expression replacement

The following expression syntax can be used as a replacement for existing level functions:

- Constants: the value itself.
- Arithmetic: arithmetic in the expression.
- Curve: Use the built-in curve functions, ~~see the expression's wiki~~.
- Light: `LIGHT(pos, mode[, normalized = false])` function, allows for dynamic parameters as well.
- Dispatchable Functions, `SWITCH(value, fallback, ...[key, value])` alongside `BLOCK(pos)`, `BIOME(pos)` and `WEATHER()` functions, for example: `SWITCH(BIOME(pos), 0, "minecraft:plains", 1, "minecraft:ocean", 2)` would match 1 for plains, 2 for the ocean and 0 for other biomes. Keys must be constants but values can be dynamic.
- Time: `time` (total game time), `day_time` (time % 24000) and `days` (time / 24000) variables. Day fraction can be obtained with `days % 1`.

## Revisions

- **0.6.0**:
  - Added world functions
