# Containers
## Overview
The API and Plugins will run in Docker containers. If possible, the 3rd party software will run in a container as well. This allows for portability between server environments. Containers will write data and status values to the SQL database and be accessible through a Web API depending on the requirements.

![Container Relation to Radius Core](https://github.com/Radius-HMI/RadiusCore/blob/master/Documents/Images/ContainerRadiusRelation.png)

_Container Relation to Radius Core_

## Container Manager
The Plugins will be managed by a Plugin Manager that verifies the status of the container and can start/stop them. The Container Manager will have the ability to start and stop the containers according to state such as an error. Although managing other Plugins, the Plugin Manager is in itself a Plugin.

![Container Manager. The Container Manager itself is a Plugin.](https://github.com/Radius-HMI/RadiusCore/blob/master/Documents/Images/ContainerManager.png)

_Container Manager. The Container Manager itself is a Plugin._

The Container Manager has these values:
* Docker ID
  * Name to reference to reference the container.
* IP Address
  * Once the container Loads, it announces the IP Address.
* Last Update
  * Last time the container reported activity. Can act as a heartbeat.
* Status
  * An enumerated value showing the status.
* Enabled
  * Used to enable/run or disable/stop the container.
* Timeout
  * Amount of time in seconds to determine when the container failed since last update. Used to determine a locked container. 
