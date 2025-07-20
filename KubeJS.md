# KubeJS compatibility

## Recipes

Recipes can be added via the standard KubeJS recipes event.

### Electrolysis

`event.recipes.northstar.electrolysis(result[2], input[1])`
- `result`: An array of output fluids, must contain exactly 2 elements.
- `input`: An array of input fluids, must contain exactly 1 element.

### Engraving

`event.recipes.northstar.engraving(result[], input[], duration)`
- `result`: An array of output items.
- `input`: An array of input items.
- `time`: The processing time, in ticks.

### Freezing (Ice Box)

`event.recipes.northstar.freezing(result[], input[], min_temperature, max_temperature, duration)`
- `result`: An array of output items/fluids.
- `input`: An array of input items/fluids.
- `min_temperature`: The minimum temperature that this recipe can apply at, inclusive.
- `max_temperature`: The maximum temperature that this recipe can apply at, inclusive.
- `duration`: The processing time, in ticks.

`event.recipes.northstar.freezing(result[], input[], duration): FreezingBuilder`

#### Freezing recipe builder:

- `duration(duration)`: Changes the recipe duration, in ticks.
- `colderThan(temperature)`: Allows for any temperature below `temperature`
- `hotterThan(temperature)`: Allows for any temperature above `temperature`
- `withTemperature(temperature)`: Needs that exact temperature to be processed.
- `withinTemperature(min, max)`: Requires a temperature within `min` (inclusive) and `max` (inclusive).

All builder methods return the builder object for chaining.

## Events

Events can be accessed via the `NorthstarEvents` object, the following events are available:

- `generateData` - [information](#Data-Generation), [definition](https://github.com/Astronauts-of-Create/Northstar-Redux/blob/1.20.1/dev/src/main/java/com/lightning/northstar/compat/kubejs/event/NorthstarKubeDataEvent.java)

## Data Generation

Fired during KubeJS's data event, includes convenience methods to define entries used by Northstar.
All types have methods with the following signatures available:

- `entry(): Builder`
- `entry(path: ResourceLocation): Builder`
- `entry(value: Entry)`
- `entry(value: Entry, path: ResourceLocation)`
- `entry(builder: Builder)`
- `entry(builder: Builder, path: ResourceLocation)`

Information about the method name, entry and builder types can be found on each entry's wiki page.

## Revisions

- **0.6.0**:
  - Added planets and planet dimensions to the `generateData` event
- **0.5.3**:
  - Added `generateData` event for fuels
- **0.5.2**:
  - Initial KubeJS compatibility
  - Added recipe support
