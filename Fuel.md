# Fuel Type

Fuels must be placed in `data/<namespace>/northstar/fuel_type/<name>.json`

| Field                   | Type                                              | Default    | Description                                                                                                    |
|-------------------------|---------------------------------------------------|------------|----------------------------------------------------------------------------------------------------------------|
| `fluids`                | List&lt;Either&lt;Tag&lt;Fluid&gt;, Fluid&gt;&gt; | Empty List | A list of fluids for which this fuel properties apply to. If empty, defaults to the file's location as a fluid |
| `combustion_engine_rpm` | Float                                             | 0          | Speed at which the combustion engine rotates, if zero fuel cannot be used with the combustion engine           |
| `combustion_engine_use` | Float                                             | 0          | Amount of fuel used each tick by the combustion engine, if zero fuel cannot be used with combustion engine     |
| `gj_per_mb`             | Float                                             | 0          | How many gJ of energy is stored is 1 mB of fuel, for rockets, if zero fuel cannot be used with rockets         |

## Duplicate behaviour

If multiple fuel types reference the same fluid then the fuel with the best score is applied to that fluid, possible scores are the following:

- 3: File has no `fluids` field and matches directly to the fluid name. Those are defined by datapack load order.
- 2: `fluids` field matches the fluid directly.
- 1: `fluids` field matches the fluid through a fluid tag.

## Requirement calculation

The fuel calculation depends on the weight of the rocket, the gravity of the origin and destination planets as well as their distance at the time of launch.

The fuel cost is split into three parts that are added for the final fuel cost:
- Takeoff cost: `RocketWeight * Max(OriginPlanetGravity, 0.05) * TakeoffCostConfig`
- Travel cost: `RocketWeight * DistanceBetweenPlanetsInAU * TravelCostConfig`
- Landing cost: `RocketWeight * Max(TargetPlanetGravity, 0.05) * LandingCostConfig`

Using the following variables:
- `RocketWeight`: The weight of the rocket, the sum of the weight of all blocks on rocket. A block's weight is determined by the base weight (see Tags) and its volume (`Block#getShape`)
- `OriginPlanetGravity`: The gravity of the origin planet in m/s^2
- `DistanceBetweenPlanetsInAU`: The distance between the planets in AU, calculated from their orbit positions as the time of launch.
- `TargetPlanetGravity`: The gravity of the destination planet in m/s^2
- `*Config`: Global configuration values that can be accessed on Northstar's server config.

The gravity of the planets has a minimum of 0.05m/s^2 to prevent dimensions like orbit to be accessed for free as the thrusters are still required to accelerate and decelerate.

The actual implementation can be found [here](https://github.com/Astronauts-of-Create/Northstar-Redux/blob/1.20.1/dev/src/main/java/com/lightning/northstar/contraption/rocket/RocketContraption.java#L190-L207).

## KubeJS registration

Fuels can be registered via KubeJS using Northstar's data event under the name `fuel`.
The builder definition can be found [here](https://github.com/Astronauts-of-Create/Northstar-Redux/blob/1.20.1/dev/src/main/java/com/lightning/northstar/contraption/FuelType.java).
See the [KubeJS wiki page](KubeJS) on how to access a builder and register entries.

## Revisions

- **0.5.0**:
  - Made it so that if `fluids` isn't present or empty it defaults to using the file's location as a fluid id
  - Changed the `fluids` field from a `Tag<Fluid>` to an optional `List<Either<Tag<Fluid>, Fluid>>`
  - Changed the `combustion_engine_use` field from int to float
  - Added defaults values for `combustion_engine_use`, `combustion_engine_rpm` and `gj_per_mb`
- **0.4.2**:
  - Changed the `fluids` field from a list of fluid keys to a single fluid tag
- **0.4.1**:
  - Renamed `rocket_multiplier` to `gj_per_mb`
- **0.3.0**:
  - Added data-driven fuels
