# Components
## HMI
The HMI (Human Machine Interface) is the user to machine interface. Since the Web technology has withstood the test of time and provides the most common interface, a Web API was chosen as the gatekeeper. The interface can be virtually anything that can consume a RESTful Web API.

![Radius Web Access. The HMI can be one or many interface types.](https://github.com/Radius-HMI/RadiusCore/blob/master/Documents/Images/WebApiGateway.png)
_Radius Web Access. The HMI can be one or many interface types._

***

## Radius Core
The Radius Core is the center of Radius. Everything pivots off the Radius Core. The Radius Core is responsible for providing the platform for the Plugins and API.

![Radius Core. Everything pivots on the Radius Core.](https://github.com/Radius-HMI/RadiusCore/blob/master/Documents/Images/RadiusUserOverviewCore.png)
_Radius Core. Everything pivots on the Radius Core._

***

## Plugins
Plugins are micro applications that handle the workload. If something needs to be done, a plugin is responsible. The key is to make the plugins very specific to one task. For example, the plugin for sending out emails should not be the same plugin for checking alarm conditions.

![Core Plugins. Microservice Applications that operate in Radius HMI.](https://github.com/Radius-HMI/RadiusCore/blob/master/Documents/Images/RadiusUserOverviewPlugins.png)
_Core Plugins. Microservice Applications that operate in Radius HMI._

![Radius Plugins. Plugins should be able to run on a server or in a cloud environment.](https://github.com/Radius-HMI/RadiusCore/blob/master/Documents/Images/ServerToCloud.png)
_Radius Plugins. Plugins should be able to run on a server or in a cloud environment._