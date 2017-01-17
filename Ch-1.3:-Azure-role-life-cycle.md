### Ch 1.3: Azure role life-cycle (recheck everything)

* Azure is **a stateless system** (virtual machines are stateless), so any changes to the system **whenever a role is run** is not persisted to the next run.

[Session state in Azure App Service](https://docs.microsoft.com/en-us/azure/app-service-web/web-sites-dotnet-session-state-caching): If your ASP.NET web app uses session state, you will need to configure an external session state provider (either **the Redis Cache Service** or **a SQL Server session** state provider). **If you use session state**, and don't use an external provider, **you will be limited to one instance of your web app**. The Redis Cache Service is the fastest and simplest to enable.

|                | Packaged software | IaaS (Infrastructure) | PaaS (Platform) | SaaS (Software) |
| :---           |     :---:         |     :---:     |     :---:     |          ---: |
| Applications   | +                 | +             | +             | -             |
| Data           | +                 | +             | +             | -             |
| Runtime        | +                 | +             | -             | -             |
| Middleware     | +                 | +             | -             | -             |
| O/S            | +                 | +             | -             | -             |
| Virtualization | +                 | -             | -             | -             |
| Servers        | +                 | -             | -             | -             |
| Storage        | +                 | -             | -             | -             |
| Networking     | +                 | -             | -             | -             |
Note: this information is different in different sources. The [source](https://channel9.msdn.com/posts/Windows-Azure-Jump-Start-03-Windows-Azure-Lifecycle-Part-1) of this table.

<img src="http://www.opensourceazure.com/blog/wp-content/uploads/2014/01/image6.png" />

**Three types of solutions** available in Azure:
* **Virtual Machines** give you the most control over the environment, so they are generally a good choice for development and testing, and for running off-the-shelf (close to being shipped) applications in the cloud;
* **Web Sites** - is a good choice for simple web hosting **without the overhead of maintaining a full virtual machine**;
* Cloud Services - **initial deployment model** (?) for Azure;

***
Azure Vocabulary

* IT High Availability **Disaster recovery (DR)** is a holistic strategy including people, processes, policies, and technologies. It focuses on restoring the IT systems critical to supporting business functions. [Source](https://www.rackspace.com/disaster-recovery-planning);
* Scalability;
* Performance;
* Reliability;

***

### Startup Tasks

* **Purpose**. **Startup tasks** are used to perform actions **before a role starts** such as:
     * install a component;
     * set registry keys (VM are stateless => registry information will not be persisted the next time the role restarts);
     * commonly used for starting long-running processes;
* A typical startup task is **a console application** or **a batch file**:
     * that start one or more Windows PowerShell scripts;
     * can use environment variables to pass information into the task;
     * can store a file on the file-system;
     * runs each time role recycles or server reboots;
     * marking task **background task**: `< Startup >< Task ... taskType="background" /></ Startup >`;
     * **AppCmd.exe** command-line tool is used in Windows Azure to manage IIS settings at startup;

| Role           | Usage | Startup tasks |
| :---           |      :---         | :---: |
| Web    | When you plan to **run IIS in Azure**. | + |
| Worker | Suitable for middle-tier applications **without IIS**. | + |
| VM     | Complete access to VM. | - |

***

### Start, Run, Stop events


|  \ Role | Web | Worker | VM |
| :---         |     :---:      | :---: | :---: |
| OnStart   | + | ? | ? | 
| git diff     | git diff       | git diff      |

* **Web role** can include initialization code in _the ASP.NET Application_Start method_ instead of the **OnStart method**;
* **Run** method is equivalent to the **Main** method;
* **OnStart method** and **a startup task** are different notions: **a startup task** runs in a different process, it can be configured as either **a background** or **foreground task** (startup tasks run before a role starts, these startup tasks can be batch files, console files, or batch files that run Windows PowerShell scripts);
* **The life-cycle of role**: 
     * Provision Hardware > 
     * Run Startup Tasks > 
     * Role starts: { OnStart() > Run() > OnEnd() };