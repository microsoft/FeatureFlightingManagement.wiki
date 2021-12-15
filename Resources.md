# Flag
A feature flag/toggle

## Properties
| Property | Type | Description |
| :--- | :--- | :--- |
| name | String | Name of the feature flag. 1 tenant cannot have 2 flags with the same name.  |
| description | String | Description of the feature flag.  |
| enabled | Boolean | Indicates whether the feature flag is enabled for evaluation. A disabled feature flag will always return `false` during evaluation.  |
| conditions | [Flag Condition]() | Conditions for evaluating the feature flag  |
