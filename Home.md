# Overview
Feature Flighting Management is used for creating, editing and evaluating Feature Flags for your application. The objective is to build a centralized system for managing feature flags for all applications in an organization. The system leverages Azure App Configuration to maintain the feature flags and for evaluating the content. The data stored in Azure App Configuration is heavily customized to provide multiple features on top of the current set of features available in Azure App Configuration Feature Management

## Capabilities
- REST APIs for evaluating Feature Flags
- Support for multi-tenancy (without additional infrastructure)
- Ring-based feature rollout
- REST APIs for managing feature flights (CRUD)
- Integration with Graph API for evaluating flags based on Groups

We will talk about each feature in details.

## Content
* [Overview](https://github.com/microsoft/FeatureFlightingManagement/wiki)
* [Architecture](https://github.com/microsoft/FeatureFlightingManagement/wiki/Architecture)
* [API Reference](https://github.com/microsoft/FeatureFlightingManagement/wiki/API-Reference)
* [Admin API Reference](https://github.com/microsoft/FeatureFlightingManagement/wiki/Admin-API-Reference)
* [Resources](https://github.com/microsoft/FeatureFlightingManagement/wiki/Resources)
    * [Flag](https://github.com/microsoft/FeatureFlightingManagement/wiki/Resources#flag)
    * [Flag Condition](https://github.com/microsoft/FeatureFlightingManagement/wiki/Resources#flag-condition)
    * [Filter](https://github.com/microsoft/FeatureFlightingManagement/wiki/Resources#filter)
    * [Filter Setting](https://github.com/microsoft/FeatureFlightingManagement/wiki/Resources#filter-settings)
* Concepts
    * [Filters and Operators](https://github.com/microsoft/FeatureFlightingManagement/wiki/Concepts:-Filter-and-Operators)
         * [Preset Filters](https://github.com/microsoft/FeatureFlightingManagement/wiki/Concepts:-Filter-and-Operators#preset-filters)
         * [Flight Context Key](https://github.com/microsoft/FeatureFlightingManagement/wiki/Concepts:-Filter-and-Operators#flightcontextkey)
         * [Generic Filter](https://github.com/microsoft/FeatureFlightingManagement/wiki/Concepts:-Filter-and-Operators#generic-filter)
         * [Operators](https://github.com/microsoft/FeatureFlightingManagement/wiki/Concepts:-Filter-and-Operators#operator)
         * [Special Operators](https://github.com/microsoft/FeatureFlightingManagement/wiki/Concepts:-Filter-and-Operators#special-operators)
    * [Rings](https://github.com/microsoft/FeatureFlightingManagement/wiki/Concepts:-Rings)
    * [Flight Context](https://github.com/microsoft/FeatureFlightingManagement/wiki/Concepts:--Flight-Context)
    * [Always ON Feature Flags](https://github.com/microsoft/FeatureFlightingManagement/wiki/Concepts:--Always-ON-feature-flag)
    * [Graph Integration - Groups](https://github.com/microsoft/FeatureFlightingManagement/wiki/Concepts:-Graph-Integration)
    * [Rules Engine](https://github.com/microsoft/FeatureFlightingManagement/wiki/Concepts:-Rules-Engine-Filter)
    * [Environments](https://github.com/microsoft/FeatureFlightingManagement/wiki/Concepts:--Environment)
    * [Multi Tenancy](https://github.com/microsoft/FeatureFlightingManagement/wiki/Concepts:-Multi-Tenancy)
* [Setup](https://github.com/microsoft/FeatureFlightingManagement/wiki/Setup)
   * [Infrastructure Setup](https://github.com/microsoft/FeatureFlightingManagement/wiki/Setup#infrastructure-setup)
   * [Configuration](https://github.com/microsoft/FeatureFlightingManagement/wiki/Setup:-Configurations)
        * [Tenant Configuration](https://github.com/microsoft/FeatureFlightingManagement/wiki/Setup:-Tenant-Configuration)
   * [Pipelines](https://github.com/microsoft/FeatureFlightingManagement/wiki/Setup:-Pipelines)
* [Common Scenarios](https://github.com/microsoft/FeatureFlightingManagement/wiki/Feature-Toggle-Settings-Scenarios)
* [Control Rollout 🔗](https://www.devcompost.com/post/control-rollout-1)
* [Best Practices 🔗](https://www.devcompost.com/post/control-rollout-2)