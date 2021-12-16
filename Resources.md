# Flag
A feature flag/toggle

## Properties
| Property | Type | Description |
| :--- | :--- | :--- |
| name | String | Name of the feature flag. 1 tenant cannot have 2 flags with the same name.  |
| description | String | Description of the feature flag.  |
| enabled | Boolean | Indicates whether the feature flag is enabled for evaluation. A disabled feature flag will always return `false` during evaluation.  |
| conditions | [Flag Condition](https://github.com/microsoft/FeatureFlightingManagement/wiki/Resources/#flag-condition) | Conditions for evaluating the feature flag  |

# Flag Condition
Contains the conditions for evaluating a feature flag/toggle
| Property | Type | Description |
| :--- | :--- | :--- |
| Client_Filters | [Filter](https://github.com/microsoft/FeatureFlightingManagement/wiki/Resources/#filter) collection | List of filters used for evaluating the feature flag. The flag is evaluated as `true` if any of the filter evaluates to `true`  |

# Filter
Represents a rule or a condition that needs to be executed for evaluating a feature flag
| Property | Type | Description |
| :--- | :--- | :--- |
| Name | String | Name of the filter. One flag can have many filters of the same name  |
| Parameters | [FilterSettings](https://github.com/microsoft/FeatureFlightingManagement/wiki/Resources/#filter-settings) | Filter settings, contains the condition that needs to be evaluated. |

# Filter Settings
Represents the rule and other attributes associated with a filter
| Property | Type | Description |
| :--- | :--- | :--- |
| Operator | String | Operator that needs to be performed |
| Value | String | Configured value against which the context value will be operated |
| IsActive | String | `True or False`. Determines if this filter is active (associated with Rings) |
| StageId | String | `Number`. ID of the [stage or ring]() |
| StageName | String | Display name of the [stage or ring]() |
| FlightContextKey | String | Key of property that will used to extract the value from flight context, which will be used to operate against the `Value`. See [this scenario](https://github.com/microsoft/FeatureFlightingManagement/wiki/Feature-Toggle-Settings-Scenarios#scenario-3---setting-up-a-feature-flag-with-condition-that-users-email-must-belong-to-a-list-of-emails-but-flight-context-key-is-different) for more details |

See the [scenarios](https://github.com/microsoft/FeatureFlightingManagement/wiki/Feature-Toggle-Settings-Scenarios) to get a better understanding of the values