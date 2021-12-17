# Configuration
In this section we will show the different types of configurations needed for running the Feature Flighting System

## Azure App Configuration
Most of the configurations are stored in Azure App Configuration and not in the App Service. Here are the configurations
```
{
    "AllowedHosts": "*",
    "Application": {
        "CorrelationIdHeaderKey": "x-correlationid", // Header for getting the Correlation ID. Keep default.
        "EndToEndTrackingHeaderKey": "x-e2e-trackingid", // Header for getting the Transaction ID. Keep default
        "Environment": "Production", // Environment (Production or NonProduction)
        "TenantIdHeaderKey": "x-application", // Header for getting the client's tenant. Keep default.
        "TransactionIdHeaderKey": "x-messageid" // // Header for getting the Transaction ID. Keep default
    },
    "ApplicationInsights": {
        "InstrumentationKey": "__ADD_INSTRUMENTATION_KEY_OF_YOUR_APPLICATION_INSIGHTS__",
        "TraceLevel": "0"
    },
    "Authentication": {
        "AdditionalAudiences": "", // Comma-separated AAD Application IDs that will be used as Audience
        "Audience": "__AUDIENCE__", // AAD Application ID that will be the primary audience
        "Authority": "__V1_AUTHORITY__", // AAD authority in ADAL format (for MS tenant - https://login.microsoftonline.com/microsoft.onmicrosoft.com)
        "AuthorityV2": "__V2_AUTHORITY__" // AAD authority in MSAL format (for MS tenant - https://login.microsoftonline.com/microsoft.onmicrosoft.com/v2.0)
    },
    "Authorization": { // Used for authorization. Keep default.
        "AdminClaimType": "Experimentation",
        "AdminClaimValue": "All",
        "TenantAdminClaimValue": "manageexperimentation"
    },
    "Env": {
        "Label": "PROD", // Label of all the Feature Flight configuration keys in Azure App Configuration. Values - PROD and PPE.
        "Supported": "Prod" // Supported sub-environments in each environemt. For PROD only 1 env is supported. For non production you can sub-divide into multiple environments (for e.g. Dev,SIT,UAT)
    },
    "FlightingDefaultContextParams": {
        "ContextParam": "ENABLED:1,ENABLE:1,ENABLEFLIGHTING:1" // Used for enabling a feature flag. Keep default.
    },
    "Graph": {
        "Authority": "https://login.microsoftonline.com/{0}/v2.0",
        "CacheExpiration": "240",
        "CachingEnabled": "true",
        "ClientId": "0155af7d-472f-40dc-bc8e-78d2154e7c75",
        "ClientSecretLocation": "MS-Graph-Secret",
        "Scope": "https://graph.microsoft.com/.default",
        "Tenant": "microsoft.onmicrosoft.com"
    },
    "Logging": {
        "AutoTrackingEnabled": "true",
        "ClientSideErrorSuppressionEnabled": "true",
        "EnvironmentInitializerEnabled": "true",
        "LogLevel": {
            "Default": "Debug",
            "Microsoft": "Information",
            "System": "Information"
        },
        "Properties": {
            "CorrelationId": "XCV",
            "Custom": {
                "ClientEnvironment": "x-environment"
            },
            "EndToEnd": "E2E",
            "Tenant": "Tenant",
            "TransactionId": "MessageId",
            "User": "User"
        },
        "RequestTelemetryEnhanced": "true",
        "ResponseCodeTranslationEnabled": "true"
    },
    "Security": {
        "Headers": {
            "NoSniff": "Enabled",
            "PoweredBy": "Disabled",
            "Server": "Disabled"
        }
    }
}
```
