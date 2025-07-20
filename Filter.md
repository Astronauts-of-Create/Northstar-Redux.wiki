> [!CAUTION]
> WIP Feature  
> This feature hasn't been released yet and is prone to changes, plan at your own risk.

# Filter&lt;X&gt;

Filters are dynamic functions that can be used to test for specific values.
Most filters will be available and work for any type of value being filtered but specific filter can be created for
certain type of values.

Filters use the following format:

```json
{
  "some_filter": {
    "type": "namespace:filter_type",
    "parameter_a": "some value",
    "parameter_b": "another value"
  }
}
```

Except the equality filter which can be inlined as a value for primitives, for example instead of having

```json
{
  "some_filter": {
    "type": "northstar:equal",
    "value": "Hello World"
  }
}
```

You can directly have

```json
{
  "some_filter": "Hello World"
}
```

## Common filters:

### `northstar:true`

Always true, no parameters

### `northstar:false`

Always false, no parameters

### `northstar:not`

| Field   | Type            | Description              |
|---------|-----------------|--------------------------|
| `type`  | `northstar:not` | -                        |
| `value` | Filter&lt;X&gt; | Another filter to invert |

### `northstar:equal`

| Field     | Type              | Description                                                                                        |
|-----------|-------------------|----------------------------------------------------------------------------------------------------|
| `type`    | `northstar:equal` | -                                                                                                  |
| `value`   | X                 | The value to compare                                                                               |
| `epsilon` | Float             | Optional. If the value is a number this defines the maximum difference tolerated, defaults to 1e-6 |

### `northstar:and`, `northstar:or`, `northstar:xor`

| Field  | Type             | Description                                                     |
|--------|------------------|-----------------------------------------------------------------|
| `type` | One of the above | The type of logical operator to perform between the two filters |
| `a`    | Filter&lt;X&gt;  | A first filter                                                  |
| `b`    | Filter&lt;X&gt;  | A second filter                                                 |

### `northstar:in`, `northstar:not_in`

| Field   | Type             | Description                                               |
|---------|------------------|-----------------------------------------------------------|
| `type`  | One of the above | Whether the element should be included in the list or not |
| `value` | List&lt;X&gt;    | A list of elements against which to compare the values    |

## Planet Filters

Filters that apply exclusively to `ResourceKey<Planet>`

### `northstar:close_to`

Tests whether the planet is either the parent or a moon of the specified planet

| Field   | Type                      | Description              |
|---------|---------------------------|--------------------------|
| `type`  | `northstar:close_to`      | -                        |
| `value` | ResourceKey&lt;Planet&gt; | A planet to test against |

### `northstar:planet_class`

| Field   | Type                     | Description             |
|---------|--------------------------|-------------------------|
| `type`  | `northstar:planet_class` | -                       |
| `value` | List&lt;String&gt;       | The class of the planet |

### `northstar:has_moons`

| Field   | Type                     | Description                                                   |
|---------|--------------------------|---------------------------------------------------------------|
| `type`  | `northstar:planet_class` | -                                                             |
| `count` | Int                      | Optional. The minimum required amount of moons, defaults to 1 |

## Revisions

- **0.6.0**:
    - Added filters
