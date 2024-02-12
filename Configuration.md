This is the overview of config hell I've created:

### 0> General

| Name                 | Description                                                                                                   | Default |
| -------------------- | ------------------------------------------------------------------------------------------------------------- | ------- |
| `MapScreenPatch`     | Toggle for patching `SetMapScreenInfoToCurrentLevel`, required for uncertain weathers to work                 | `true`  |
| `TerminalForcePatch` | Toggle for forcefully patching terminal displaying weather conditions - use only when something's not working | false   |

### 1> Uncertain weather

| Name                      | Description                                                | Default |
| ------------------------- | ---------------------------------------------------------- | ------- |
| `UncertainWeatherEnabled` | Enable the [uncertain weather](UncertainWeathers) mechanic | `true`  |

#### 1a> Uncertain weather mechanics

| Name                 | Description                         | Default |
| -------------------- | ----------------------------------- | ------- |
| `UncertainUncertain` | Enable displaying uncertain weather | `true`  |
| `Uncertain5050`      | Enable displaying 50/50 weather     | `true`  |
| `UncertainUnknown`   | Enable displaying unknown weather   | `true`  |

### 2> Multipliers

| Name                    | Description                                                                                          | Default |
| ----------------------- | ---------------------------------------------------------------------------------------------------- | ------- |
| `ScaleDownClearWeather` | Scale down clear weather's weight based on planet's available random weathers to match it's % chance | `true`  |

#### 2a> Difficulty multipliers

| Name                    | Description                                | Default |
| ----------------------- | ------------------------------------------ | ------- |
| `GameLengthMultiplier`  | Multiplier added for every completed quota | `0.05`  |
| `GamePlayersMultiplier` | Multiplier added for every player in lobby | `0.01`  |

### 3> First day

| Name           | Description                       | Default |
| -------------- | --------------------------------- | ------- |
| `FirstDaySeed` | Seed for first day's weather roll | `0`     |

### 4> Special modes

| Name              | Description                   | Default |
| ----------------- | ----------------------------- | ------- |
| `AlwaysUncertain` | Always make weather uncertain | `false` |
| `AlwaysUnknown`   | Always make weather unknown   | `false` |
| `AlwaysClear`     | Always make weather clear     | `false` |

### Weights

| Name                   | Description                                   | Default |
| ---------------------- | --------------------------------------------- | ------- |
| `NoneToNoneWeight`     | Weight for changing from `None` to `None`     | `80`    |
| `NoneToRainyWeight`    | Weight for changing from `None` to `Rainy`    | `50`    |
| `NoneToStormyWeight`   | Weight for changing from `None` to `Stormy`   | `35`    |
| `NoneToFloodedWeight`  | Weight for changing from `None` to `Flooded`  | `10`    |
| `NoneToFoggyWeight`    | Weight for changing from `None` to `Foggy`    | `20`    |
| `NoneToEclipsedWeight` | Weight for changing from `None` to `Eclipsed` | `5`     |

and so on for every weather -> weather combination
