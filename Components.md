# Components
## HMI
### Overview
The HMI is the web pages or app that is used to access Radius. The HMI can be a combination of third party interfaces and software developed for Radius. For example, there might be map data that is integrated into the interface that may or may not be consuming resources from the API
The HMI (Human Machine Interface) is the user to machine interface. Since the Web technology has withstood the test of time and provides the most common interface, a Web API was chosen as the gatekeeper. The interface can be virtually anything that can consume a RESTful Web API.

![Radius Web Access. The HMI can be one or many interface types.](https://github.com/Radius-HMI/RadiusCore/blob/master/Documents/Images/WebApiGateway.png)
_Radius Web Access. The HMI can be one or many interface types._.
### Design Highlights
* Anything that is specific to a company or situation will be handled in the HMI.
* There should be a configuration interface for modifying and creating Objects in Radius.

***

## Radius Core
### Overview
The Radius Core is the center of Radius. Everything pivots off the Radius Core. The Radius Core is responsible for providing the platform for the Plugins and API.

![Radius Core. Everything pivots on the Radius Core.](https://github.com/Radius-HMI/RadiusCore/blob/master/Documents/Images/RadiusUserOverviewCore.png)
_Radius Core. Everything pivots on the Radius Core._

### Application Programming Interface (API)
The API is an HTTP RESTful API and is what gives access to the data. Any requests (such as inserting or getting values) external to Radius will be done through the API.
Note: The API will be developed using Microsoft’s most recent C# Web API in .Net Core.

### Design Highlights
* The API should be thought of as resources for any external entity to access or manage.
* The API will be generalized for every resource. Anything specific will be handled in the interface.
* Every resource in the API will be accessible through a RESTful HTTP interface.
* The API should be maintained and used across all customer base. There should be nothing specific about the API.

![Example Write Cycle. All requests pass through the API.](https://github.com/Radius-HMI/RadiusCore/blob/master/Documents/Images/WriteRequestCycle.png)

_Example Write Cycle. All requests pass through the API._

***

## Plugins
### Overview
Plugins are the internal moving parts within Radius. Plugins are micro applications that handle the workload. If something needs to be done, a plugin is responsible. The key is to make the plugins very specific to one task. For example, the plugin for sending out emails should not be the same plugin for checking alarm conditions.

![Core Plugins. Microservice Applications that operate in Radius HMI.](https://github.com/Radius-HMI/RadiusCore/blob/master/Documents/Images/RadiusUserOverviewPlugins.png)
_Core Plugins. Microservice Applications that operate in Radius HMI._

![Radius Plugins. Plugins should be able to run on a server or in a cloud environment.](https://github.com/Radius-HMI/RadiusCore/blob/master/Documents/Images/ServerToCloud.png)
_Radius Plugins. Plugins should be able to run on a server or in a cloud environment._
### Plugin List
Plugins include, but not limited to:
* History Data Manager
  * The history data manager is responsible for gathering configured historical data and creating database views. There will be a SQL table containing the tag names of the desired data and the intervals. For example, one configuration will aggregate monthly averages and place it in a view for accessibility.
* ACM to Signal
  * The ACM to Signal Plugin takes the OPC values from ACM and places them in the Signals table. The quality, timestamp, and scaling are handled by this Plugin. If the value is different from the value in the Signals table, it also inserts the value into the Signal History.
* SQL to Signal
  * The SQL to Signal Plugin looks at a configuration table to determine what columns it needs to monitor. It takes the most recent value from the table and makes it available on the Signal table. It also verifies that all the values from the originating table are pushed to the Signal History table.
* Alarms
  * The Alarm Plugin looks at a configuration table to determine what the ranges are for a Signal value. If the value falls out of range it places the timestamp, value, and status in a table. The status is used for things such as acknowledgement.
* Email Alert
  * The Email Alert will look at a configuration table to determine who will receive an email. It determines the content by looking at another table that contains all of the current and past email content.
* Text Alert
  * The Text Alert will look at a configuration table to determine who will receive a text. It determines what needs to be sent by looking at another table that contains all of the current and past text content.

### Design Points
* Plugins will only have one function.
* Ultimately the role of the Plugin is to process the Data.
* Unless necessary (such as an email or text service), Plugins will not have direct access to any software external to Radius. 
* Plugins work directly with the Data or the API depending on the circumstance.
* Plugins can be developed using any language, but the preferred language will be C# using the .Net Core framework.

***

## Objects
## Overview
Objects are anything that is configurable for presentation. They generally have a parent child relationship with other Objects. Objects should represent real world items. An example is a well. The well may have meter, device, tank, compressor, and many other Objects as children. 

Object Properties should be very specific. The well Object has properties only associated with that well such as the well name, pipeline company, status, and other properties specific to a well. The meter Object will have properties only associated with the meter such as the meter ID and device meter ID. It’s important to note that an Object can be anything including houses, cars, or any other potential IoT Objects. 
![Objects. Relationships can be one to one or many to one depending on the properties.](https://github.com/Radius-HMI/RadiusCore/blob/master/Documents/Images/Objects.png)

_Objects. Relationships can be one to one or many to one depending on the properties._

### Design Highlights
* All ID’s will follow a convention of [ObjectType]ID. For example, a Well Object will have a property of WellID with the appropriate ID as the value.
* An enable and show will always be included in all Objects for HMI purposes.
* There will be a type for every object type. This allows for easy grouping.
* The Objects will be associated with an ID that is referenced from an ID table. 
* The type and ID will be used to traverse the objects.

***

## Object Recipes
### Overview
Object Recipes are used to generate like Objects. The Recipe may also have a variety of configurations. For example, there might be a RTU type Recipe for multiple RTU types that have different properties. 

***

## Signals
### Overview
Signals contain all the current values of any process variable. The process variable may be from any source. An example of a source includes ACM and a database.

![Signal to Object Reference. Signals are assigned to an Object.](https://github.com/Radius-HMI/RadiusCore/blob/master/Documents/Images/Signals.png)

_Signal to Object Reference. Signals are assigned to an Object._

### Design Highlights
* A Signal will have a device ID associated with it. The device ID identifies the source for things such as referencing the parent Object.
* The Signal will have associated properties to identify things such as scaling, enabled, and other properties specific to a process variable.

***

## Signal Recipe
The Signal Recipe is used to generate signals. Any generic properties associated with the respective Object will exist in the Signal Recipe.

***

## Signal History
### Overview
The Signal History is a singular SQL table that contains all of the historical data for the Signals. It is characterized by a tag name, timestamp, and value.

***

## Alarms
Alarms are managed by a Plugin. The alarms look at the Signal value and compare it against set points. If the value is above, below, or not equal to the set points the time will get logged and Alarm triggered.

***

## Alerts
Alerts are responsible for sending out messages in the form of email or text. An Alarm may trigger an Alert or an Alert can be a status.