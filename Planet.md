## Limitations

Some limitations are currently in place as to simplify the planet system:

- The vanilla sun cannot be changed/disabled.
- The day/night cycle on different planets is synchronized to the overworld and cannot be changed.
- Planets are rendered like stars so their visibility cannot be changed.

## Planet

Planets must be placed in `data/<namespace>/northstar/planet/<name>.json`

| Field                     | Type                                       | Default | Description                                                                                                                                                                                    |
|---------------------------|--------------------------------------------|---------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `central_body`            | ResourceKey&lt;[Planet](#planet)&gt;       | null    | The parent planet this planet orbits around, optional.                                                                                                                                         |
| `orbit`                   | [Orbit](#orbit)                            | -       | The orbit provider for this planet                                                                                                                                                             |
| `class`                   | String                                     | planet  | The class of the planet, displayed in the telescope.                                                                                                                                           |
| `science_weight_exp`      | Float [0.0; 1.0]                           | 0.9     | The science decay exponent, see [Science](#science)                                                                                                                                            |
| `required_science`        | Float                                      | -       | The required science to unlock the planet in the space atlas, negative value disable accessing the planet through a space atlas, astronomical readings can still be combined to a space atlas. |
| `can_be_observed`         | Boolean                                    | True    | Whether astronomical readings can be obtained through the telescope.                                                                                                                           |
| `rotation_period_days`    | Float                                      | 1       | The rotation period in earth days                                                                                                                                                              |
| `diameter`                | Float                                      | -       | The diameter, in KM.                                                                                                                                                                           |
| `obliquity`               | Float                                      | 0       | The obliquity/axial tilt, in degrees. Relative to the orbital plane.                                                                                                                           |
| `axial_precession`        | Float                                      | 0       | The axial precession, in degrees per year                                                                                                                                                      |
| `inital_axial_precession` | Float                                      | 0       | The initial precession, in degrees                                                                                                                                                             |
| `renderer`                | [PlanetRenderer](#planet-renderer)         | -       | The renderer used for this planet                                                                                                                                                              |
| `texture`                 | List&lt;[TextureLayer](#texture-layer)&gt; | []      | The texture used to render the planet during takeoffs/landing and orbits                                                                                                                       |
| `notes`                   | Component                                  | null    | Optional notes about the planet. Currently unused but to be displayed in the space atlas once the UI is finished                                                                               |

## Texture Layer

> [!TIP]
> Texture Layers can be inlined as the texture reference directly if other values are left as defaults.  
> `{ "texture": "minecraft:item/redstone" }` would become `"minecraft:item/redstone"`

| Field     | Type                       | Default | Description                                                                       |
|-----------|----------------------------|---------|-----------------------------------------------------------------------------------|
| `texture` | ResourceKey&lt;Texture&gt; | -       | The texture to be used                                                            |
| `speed`   | Float                      | 0       | The amount of days needed for this texture to complete one full loop              |
| `snap`    | Boolean                    | False   | Whether the animation should be snapped to the pixel grid or be smoothly animated |

## Orbit

In Northstar Redux, the plane of reference is Y+ up (0, 1, 0) and the reference direction Z- (Minecraft's North), (0, 0,
-1)

[![Orbital elements reference](https://upload.wikimedia.org/wikipedia/commons/e/eb/Orbit1.svg)](https://en.wikipedia.org/wiki/Orbital_elements#/media/File:Orbit1.svg)

Orbits are defined as an object starting with a `type` field.
Custom types can be registered by other mods, the following types are available in Northstar Redux:

### Fixed orbit

| Field      | Type              | Description                         |
|------------|-------------------|-------------------------------------|
| `type`     | `northstar:fixed` | -                                   |
| `position` | Vector3d          | The position relative to the parent |

### Simple orbit

| Field                      | Type               | Default | Description                             |
|----------------------------|--------------------|---------|-----------------------------------------|
| `type`                     | `northstar:simple` | -       | -                                       |
| `duration_days`            | Float              | -       | Duration of one orbit in earth days     |
| `radius`                   | Float              | -       | Radius in AU                            |
| `inclination_deg`          | Float              | 0       | Orbital inclination, in degrees         |
| `ascending_node_deg`       | Float              | 0       | Angle of the ascending node, in degrees |
| `initial_mean_anomaly_deg` | Float              | 0       | Initial mean anomaly at T=0, in degrees |

### Physical orbit

| Field                       | Type                 | Description                                                                              |
|-----------------------------|----------------------|------------------------------------------------------------------------------------------|
| `type`                      | `northstar:physical` | -                                                                                        |
| `gravitational_parameter`   | Float                | Gravitational parameter, in km^3*s^-2                                                    |
| `semi_major_axis`           | Float                | Semi major axis, in AU                                                                   |
| `eccentricity`              | Float                | [Orbital eccentricity](https://en.wikipedia.org/wiki/Orbital_eccentricity)               |
| `inclination_deg`           | Float                | Orbital inclination, in degrees                                                          |
| `ascending_node_deg`        | Float                | Angle of the ascending node, in degrees                                                  |
| `argument_of_periapsis_deg` | Float                | [Argument of periapsis](https://en.wikipedia.org/wiki/Argument_of_periapsis), in degrees |
| `mean_anomaly_deg`          | Float                | Mean anomaly, in degrees                                                                 |

## Planet Renderer

### Noop Renderer

Does nothing, can be used when a planet should be present as an anchor point for other planets but not be visible.

| Field  | Type              | Description |
|--------|-------------------|-------------|
| `type` | `northstar:no_op` | -           |

### Simple Renderer

Renders a simple 2D texture.

| Field   | Type                       | Description |
|---------|----------------------------|-------------|
| `type`  | `northstar:simple`         | -           |
| `value` | ResourceKey&lt;Texture&gt; | The texture |

### Phased Renderer

Renders different 2D textures based on time.

| Field            | Type                       | Default          | Description                                                                          |
|------------------|----------------------------|------------------|--------------------------------------------------------------------------------------|
| `type`           | `northstar:phase`          | -                | -                                                                                    |
| `texture`        | ResourceKey&lt;Texture&gt; | -                | The texture location                                                                 |
| `phase_duration` | Int                        | 24,000 (1d)      | Duration of one phase in ticks                                                       |
| `time_offset`    | Int                        | -6000 (noon)     | The time offset at which the change happens                                          |
| `phase_count`    | Int                        | `rows * columns` | Number of phases in the texture. Only needed if you have blank spots in your texture |
| `columns`        | Int                        | 4                | Number of columns in the texture                                                     | 
| `rows`           | Int                        | 2                | Number of rows in the texture                                                        | 

### Conditional Renderer

Picks one of two separate renderers based on the current dimension.

| Field       | Type                              | Default | Description                                        |
|-------------|-----------------------------------|---------|----------------------------------------------------|
| `type`      | `northstar:conditional_dimension` | -       | -                                                  |
| `dimension` | ResourceKey&lt;Dimension&gt;      | -       | The dimension to match                             |
| `then`      | Planet Renderer                   | -       | The renderer to use if the dimension matches       |
| `else`      | Planet Renderer                   | -       | The renderer to use if the dimension doesn't match |

### Model renderer

| Field    | Type                     | Default | Description                                                 |
|----------|--------------------------|---------|-------------------------------------------------------------|
| `type`   | `northstar:model`        | -       | -                                                           |
| `model`  | ResourceKey&lt;Model&gt; | -       | The model to be rendered                                    |
| `rotate` | Boolean                  | true    | If the model should be rotated to match the planet rotation |

## Science

The Space Atlas uses an exponential science decay represented by the `science_weight_exp` field.
This makes obtaining many reading from one origin planet worth less and less science points.
A lower value makes the science decay faster while a higher value makes the decay slower, a value of 1 removes the decay completely.

The science decay is intended as a way to force players to obtain readings from different planets to progress onto the next one.

Readings are grouped by origin and destination planets, sorted by science value (descending) before calculating the science with
$\sum_{n=0}^{k-1} \left( reading\\_value_n \times science\\_weight\\_exp^n \right)$

For example, trying to unlock a planet with a science requirement of 5 and a decay of 0.9, with the following readings:

| Origin  | Value | Day | Weight  | Actual value              | Total science so far                                  |
|---------|-------|-----|---------|---------------------------|-------------------------------------------------------|
| Earth   | 1.0   | 0   | $0.9^0$ | $1.0 \times 0.9^0 = 1.0$  | 1.0                                                   |
| Earth   | 1.0   | 1   | $0.9^1$ | $1.0 \times 0.9^1 = 0.9$  | 1.9                                                   |
| Earth   | 1.0   | 1   | $0.9^2$ | $1.0 \times 0.9^2 = 0.81$ | 2.71                                                  |
| Moon    | 1.0   | 4   | $0.9^0$ | $1.0 \times 0.9^0 = 1.0$  | 3.71                                                  |
| Moon    | 1.0   | 5   | $0.9^1$ | $1.0 \times 0.9^1 = 0.9$  | 4.61                                                  |
| Moon    | 1.0   | 5   | $0$     | $1.0 \times 0 = 0.0$      | Worth nothing since the origin and day are duplicates | 
| Mercury | 1.0   | 7   | $0.9^0$ | $1.0 \times 0.9^0 = 1.0$  | 5.61                                                  |

Here is an example on how the science decay affects the value of readings from the same planet, the column represents the reading count and the row the decay.

| -   | 0 | 1   | 2    | 3    | 4    | 5    | Notes                             |
|-----|---|-----|------|------|------|------|-----------------------------------|
| 1.0 | 1 | 1.0 | 1.00 | 1.00 | 1.00 | 1.00 | No decay                          |
| 0.9 | 1 | 0.9 | 0.81 | 0.72 | 0.66 | 0.59 | The default value                 |
| 0.8 | 1 | 0.8 | 0.64 | 0.51 | 0.41 | 0.33 |                                   |
| 0.7 | 1 | 0.7 | 0.49 | 0.34 | 0.24 | 0.17 |                                   |
| 0.6 | 1 | 0.6 | 0.36 | 0.22 | 0.12 | 0.07 | Additional readings have no value |

Astronomical Readings can be obtained via:

- 1.20.1: `/give @s northstar:astronomical_reading{Origin:"some_planet_id",Target:"some_planet_id",Science:1.2,Day:34}`
- 1.21.1: `/give @s northstar:astronomical_reading{northstar:astronomical_reading_data={origin:"some_planet_id",target:"some_planet_id",science:1.2,day:34}}`

## Fuel Cost

See [Fuel](Fuel#Requirement-Calculation)

## KubeJS registration

Planet can be registered via KubeJS using Northstar's data event under the name `planet`.
The builder definition can be found [here](https://github.com/Astronauts-of-Create/Northstar-Redux/blob/1.20.1/dev/src/main/java/com/lightning/northstar/planet/data/PlanetProperties.java).
See the [KubeJS wiki page](KubeJS#data-generation) on how to access a builder and register entries.

## Revisions

- **0.6.4**:
    - Added `can_be_observed` field
- **0.6.0**:
    - Added data-driven planets
