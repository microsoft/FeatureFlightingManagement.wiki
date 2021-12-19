# Setup
In this section we will discuss how you can setup your Feature Flighting System. You can setup the Feature Flighting API in an on-premise system or any Cloud environment. However, for this section we will concentrate only on Azure.

## Pre-Requisites
1. Azure Subscription


## Infrastructure Setup
The following Azure infrastructure is required
1. [Azure App Configuration](https://docs.microsoft.com/en-us/azure/azure-app-configuration/) - Mandatory

   Azure App Configuration is the backbone of the system and is used for maintaining the feature flags. We also use Azure App Configuration to keep the external configuration required for running the system.
2. [Azure Key Vault](https://azure.microsoft.com/en-in/services/key-vault/) - Mandatory

   Used for storing the secrets in the application. For using any other solution code changes are required.
3. [Azure App Service](https://azure.microsoft.com/en-in/services/app-service/) - Optional but recommended

   Hosts the API. You can use other hosting mechanism like VM, Kubernetes (AKS) or other cloud offerings. However, the hosting process in such infrastructure is not in this documentation's scope.
4. [Application Insights](https://docs.microsoft.com/en-us/azure/azure-monitor/app/app-insights-overview) - Optional but recommended.

   Stores the instrumentation data for telemetry and monitoring. For using any other offering, code changes are required.
5. [Azure Front Door](https://docs.microsoft.com/en-us/azure/frontdoor/front-door-overview) - Optional (mainly Production)

   Used for load balancing the workloads between multiple regions. You can use any load balancing solutions.