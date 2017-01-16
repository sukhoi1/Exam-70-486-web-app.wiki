### Ch 1.3: Azure role life-cycle

* Azure is **a stateless system (?)**, so any changes to the system **whenever a role is run** is not persisted to the next run.

[Session state in Azure App Service](https://docs.microsoft.com/en-us/azure/app-service-web/web-sites-dotnet-session-state-caching): If your ASP.NET web app uses session state, you will need to configure an external session state provider (either **the Redis Cache Service** or **a SQL Server session** state provider). **If you use session state**, and don't use an external provider, **you will be limited to one instance of your web app**. The Redis Cache Service is the fastest and simplest to enable.

* Packaged software manage: 
     * Networking, Storage, Servers, Virtualization | 
     * O/S, Middleware, Runtime | 
     * Data, Applications
* IaaS (infrastructure as a service):
     * O/S, Middleware, Runtime | 
     * Data, Applications
* PaaS (platform as a service)
     * Data, Applications
* SaaS (software as a service)
     * ∅