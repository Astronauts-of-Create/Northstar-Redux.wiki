Planet Dimensions must be placed in `data/<namespace>/northstar/planet_dimension/<name>.json`, they define the properties Northstar uses for each dimension.  
Dimensions do not allow for rockets to land directly, they must reference a valid planet which then has to be used to access the dimension, this might be changed in the future.

| Field                 | Type                                                                                          | Default                                                                                                           | Description                                                                                                                                                                                             |
|-----------------------|-----------------------------------------------------------------------------------------------|-------------------------------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `planet`              | ResourceKey&lt;Planet&gt;                                                                     | None                                                                                                              | The planet this dimension is attached to, used for rendering and telescope access                                                                                                                       |
| `name`                | String                                                                                        | -                                                                                                                 | Name of the dimension, eg `surface`, `orbit`, ... Used for localization as `northstar.planet.dimension.<name>`. Converted to a name if missing, eg: `the_moon` -> `The Moon`                            |
| `dimension`           | ResourceKey&lt;[Level](https://minecraft.wiki/w/Dimension)&gt;                                | -                                                                                                                 | Level attached to this dimension                                                                                                                                                                        |
| `dimension_above`     | ResourceKey&lt;[Level](https://minecraft.wiki/w/Dimension)&gt;                                | null                                                                                                              | The dimension above this one in which entities should be teleported if going high enough. Also used to determine if rockets should approach this dimension from above or below.                         |
| `dimension_below`     | ResourceKey&lt;[Level](https://minecraft.wiki/w/Dimension)&gt;                                | null                                                                                                              | The dimension below this one in which entities should be teleported if falling in the void. Also used to determine if rockets should approach this dimension from above or below.                       |
| `is_orbit`            | Boolean                                                                                       | false                                                                                                             | If this dimension is an orit and the rocket should stop mid-air if no blocks are present. Will likely be replaced with a different kind of access methods in the future to allow more advanced options. |
| `atmosphere`          | [Atmosphere](#Atmosphere)                                                                     | Yes                                                                                                               | The atmosphere of this planet, see below for details.                                                                                                                                                   |
| `gravity`             | Float                                                                                         | 9.807                                                                                                             | Gravity in  m/s^2                                                                                                                                                                                       |
| `average_temperature` | Either&lt;Float, Vector2f&gt;                                                                 | 20(°C)                                                                                                            | The average temperature, displayed in the telescope as one value or a minimum and maximum temperature                                                                                                   |
| `temperature`         | [World Function](https://github.com/Astronauts-of-Create/Northstar-Redux/wiki/World-Function) | 20(°C)                                                                                                            | Dimension temperature                                                                                                                                                                                   |
| `wind`                | [World Function](https://github.com/Astronauts-of-Create/Northstar-Redux/wiki/World-Function) | 1                                                                                                                 | Dimension wind multiplier, used  used for windmills                                                                                                                                                     |
| `sun`                 | [World Function](https://github.com/Astronauts-of-Create/Northstar-Redux/wiki/World-Function) | [sky_darken](https://github.com/Astronauts-of-Create/Northstar-Redux/wiki/World-Function#light-modes), normalized | Dimension sun exposure, used for solar panels                                                                                                                                                           |
| `heat_intercept`      | Float                                                                                         | 0                                                                                                                 | The intercept of the linear function used to calculate the heat shielding requirement                                                                                                                   |
| `heat_gradient`       | Float                                                                                         | 1                                                                                                                 | The slope of the linear function used to calculate the heat shielding requirement                                                                                                                       |
| `longitude_offset`    | Float                                                                                         | 0                                                                                                                 | -                                                                                                                                                                                                       |
| `latitude_offset`     | Float                                                                                         | 0                                                                                                                 | -                                                                                                                                                                                                       |

## Atmosphere

| Field                           | Type                        | Default                      | Description                                                      |
|---------------------------------|-----------------------------|------------------------------|------------------------------------------------------------------|
| `composition`                   | List&lt;AtmosphereFluid&gt; | Oxygen                       | The atmosphere composition                                       |
| `pressure_atm`<br>`pressure_pa` | Float<br>Float              | 1<br>-                       | The pressure in Standard Atmospheres (atm) or Pascals (Pa).      |
| `daytime_star_brightness`       | Float [0; 1]                | 1 if `fluid` is `empty` or 0 | The minimum brightness stars should have at all times, optional. |

### AtmosphereFluid

| Field             | Type                     | Default | Description                                                                             |
|-------------------|--------------------------|---------|-----------------------------------------------------------------------------------------|
| `fluid`           | ResourceKey&lt;Fluid&gt; | -       | The fluid                                                                               |
| `fluid_data`      | NBT Compound¹            | `{}`    | The extra data associated with the fluid when creating a fluidstack, eg: potion effects |
| `collection_rate` | Float                    | 10      | The collection rate in mB/t using an atmospheric concentrator running at 256 RPM        |
| `breathable`      | Boolean                  | true    | If this fluid is considered dense enough to be breathed by entities                     |

1. Data component map on 1.21.1

## KubeJS registration

Planet dimensions can be registered via KubeJS using Northstar's data event under the name `planet`.
The builder definition can be found [here](https://github.com/Astronauts-of-Create/Northstar-Redux/blob/1.20.1/dev/src/main/java/com/lightning/northstar/planet/data/PlanetDimension.java).
See the [KubeJS wiki page](KubeJS#data-generation) on how to access a builder and register entries.

## Revisions

- **0.6.5**:
    - Removed Atmosphere `fluid`, `fluid_nbt` and `collection_rate` fields
    - Added Atmosphere `composition` field
    - Renamed `averageTemperature` to `average_temperature`
    - Added `average_temperature`'s missing default value
- **0.6.0**:
    - Added data-driven planets
