# .NET Standard / .NET Core

## .NET Core

* Deep-dive into .NET Core primitives:
  * deps.json, runtimeconfig.json, and dll's: <https://natemcmaster.com/blog/2017/12/21/netcore-primitives/>
  * the shared framework: <https://natemcmaster.com/blog/2018/08/29/netcore-primitives-2/>
  * runtimeconfig.json in depth: <https://natemcmaster.com/blog/2019/01/09/netcore-primitives-3/>

## Hosting Console Background Services

* <https://jmezach.github.io/2017/10/29/having-fun-with-the-.net-core-generic-host/>
* <https://docs.microsoft.com/en-us/dotnet/standard/microservices-architecture/multi-container-microservice-net-applications/background-tasks-with-ihostedservice>
* **<https://blogs.msdn.microsoft.com/cesardelatorre/2017/11/18/implementing-background-tasks-in-microservices-with-ihostedservice-and-the-backgroundservice-class-net-core-2-x/>**
* **<https://docs.microsoft.com/en-us/aspnet/core/fundamentals/host/hosted-services?view=aspnetcore-2.1>**
* <https://thinkrethink.net/2018/08/02/hostbuilder-ihost-ihostedserice-console-application/>
* <https://thinkrethink.net/2018/02/21/asp-net-core-background-processing/>
* <https://garywoodfine.com/ihost-net-core-console-applications/>
* Scheduled: <https://thinkrethink.net/2018/05/31/run-scheduled-background-tasks-in-asp-net-core/>
* Scoped: <https://thinkrethink.net/2018/07/12/injecting-a-scoped-service-into-ihostedservice/>
* **Windows Service**:
  * <https://www.stevejgordon.co.uk/running-net-core-generic-host-applications-as-a-windows-service>
  * Ctrl+C / SIGTERM: <https://docs.microsoft.com/en-us/dotnet/api/microsoft.extensions.hosting.hostinghostbuilderextensions.useconsolelifetime?view=aspnetcore-2.1>
* **Linux Service** (**init.d**, **systemd**):
  * <https://logankpaschke.com/linux/systemd/dotnet/systemd-dotnet-1/>
  * <https://developers.redhat.com/blog/2017/06/07/writing-a-linux-daemon-in-c/>
  * <http://pmcgrath.net/running-a-simple-dotnet-core-linux-daemon>

* **Support of systemd in .NET Core 3.0**:
  * <https://devblogs.microsoft.com/dotnet/net-core-and-systemd/>
  * <https://github.com/aspnet/Extensions/blob/master/src/Hosting/Systemd/src/SystemdHelpers.cs>

## Architecture

* <http://piotrgankiewicz.com/2018/07/05/net-core-microservices-dshop/>
* <http://piotrgankiewicz.com/2018/07/09/net-core-microservices-theory-dshop-solution-structure/>
* <http://piotrgankiewicz.com/2017/03/13/net-core-continuous-deployment-part-i-travis-ci-integration/>

## Build/Deployment

* Self-contained: <https://www.danielcrabtree.com/blog/496/net-core-self-contained-and-framework-dependent-deployments-explained>
* Multi-targetting: <https://nicksnettravels.builttoroam.com/post/2018/08/08/Speed-up-development-with-Multi-Targeted-Visual-Studio-Projects.aspx>
* <https://github.com/mholo65/depends>

### Reference Assemblies

* <https://oren.codes/2018/07/03/create-and-pack-reference-assemblies/>
* <https://oren.codes/2018/07/09/create-and-pack-reference-assemblies-made-easy/>
* <https://github.com/onovotny/MSBuildSdkExtras>

## Logging

### LoggerMessage

* <https://docs.microsoft.com/en-us/aspnet/core/fundamentals/logging/loggermessage?view=aspnetcore-2.1>
* <https://blogs.msdn.microsoft.com/fkaduk/2018/08/05/benchmarks-of-the-logging-with-loggermessage/>

## .NET Standard / .NET Core migrations

* <https://www.red-gate.com/simple-talk/blogs/first-experience-migrating-net-app-core/>
* <http://www.lhotka.net/weblog/MigratingFromNETToNETStandard.aspx>

### .NET Core 3

* Porting desktop apps to .NET Core: <https://devblogs.microsoft.com/dotnet/porting-desktop-apps-to-net-core/>

* `System.IO.Pipelines`

## Misc

* System.IO.Pipelines: <https://blogs.msdn.microsoft.com/dotnet/2018/07/09/system-io-pipelines-high-performance-io-in-net/>
