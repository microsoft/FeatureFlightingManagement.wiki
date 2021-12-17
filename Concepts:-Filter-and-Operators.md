# Filters
A feature flag consists of one or more filters. The Filters represents the conditions for evaluating the Feature Flag. For example, if a feature flag needs be `true` if either the user belongs to USA (location) or if the user's UPN belongs to a list of users, then the flag will have 2 filters - Country and UPN. A filter mainly consists of the below attributes
- Filter Name - The name of the filter, like Country, UPN, Region, etc.
- Value - The value against which the condition will be evaluated.
- Operator - The type of operator that needs to be used while evaluating the filter.
- FlightContextKey - Attribute name in the Flight Context whose value will be used to operator with the configured value in the Filter.
- IsActive - Represents if the filter is active. Only active filters are used for evaluation (used for determining Rings).

## Joining Filters
If there are n number of filters in a flag, then at least 1 filter must be `true` for the Feature Flag to be `true`. Currently there is no way to create a complex expression by joining filters using Relational Operators (like `AND`). Check [Rules Engine filter](https://github.com/microsoft/FeatureFlightingManagement/wiki/Concepts:-Rules-Engine-Filter) for authoring complex conditions.

## Preset Filters
Based on the common scenarios that are used for feature flighting in Enterprise application we have provided some of the common type of Filter
- UserUPN - For creating filters based on a user's User Principal Name. The UPN is an unique identifier for a user. The term is used commonly in MS Active Directory.
- Country - Country of a user.
- Region - Similar to country but represents a wide area like Central America, LATAM, Western Europe, etc.
- RoleGroup - A numerical value which represents a user's role (for e.g. Manager, Architect, Consultant. etc.). The Role is represented as a number
- Date - For creating date based filters. For e.g. you might want to light up a feature only for users who has joined in the last 6 months.
- Alias - An alternate User ID. Generally the Alias is the first portion of a user's UPN, before the domain name. So if a user's UPN is jarvis@gmail.com, then 'jarvis' will be the Alias.
- RulesEngine - A special filter for evaluating conditions based on JSON [Rules Engine](https://github.com/microsoft/RulesEngine). Read [more here](https://github.com/microsoft/FeatureFlightingManagement/wiki/Concepts:-Rules-Engine-Filter).