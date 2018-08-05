# Radius Layers
Everything in Radius operates through these layers. For example, a lifecycle of a web page accessing an RTU would operate as such:
1.	A user or device sitting on the HMI layer communicates to the API on the Interface Layer requesting a set point change.
2.	The Interface Layer writes the request to the Data Layer
3.	The Plugin responsible for managing those requests recognizes the change in the data layer and passes the request to the IO layer where it is ultimately sent out to the device.

Notes:
* Security is managed on the Interface layer. 
* Although machine processing is primarily handled on the IO layer, a third party could configure a device to operate on the Interface layer in lieu of the HMI.

![Radius Layers. Layers may require a Plugin to operate within Radius HMI.](https://github.com/Radius-HMI/RadiusCore/blob/master/Documents/Images/Layers.png)

_Radius Layers. Layers may require a Plugin to operate within Radius HMI._

## HMI Layer
The HMI layer is what consumes the interface layer. Anything that accesses Radius externally for humans to use will exist on this layer.
## Interface Layer
Everything exposed externally will be done through API. All web access, tools, and any other external software must be done through the API interface. Everything in the API will be a RESTful interface. It would be useful to start thinking of everything as resources instead of functions. The Interface Layer communicates directly with the Data Layer.
## Data Layer
The Data is the center of Radius. Everything spokes off the Data. The Data will be stored in a Microsoft SQL Server database at least at first. Other database models or systems may be taken into consideration if the situation calls for it. The Data contains all the configuration, current, and historical information. Only tables related directly to Radius should be on this database.
## Plugin Layer
The plugin layer processes the data and interprets various protocols and converts them to Signals.
## IO Layer
This is third party machine communications. Anything that cannot communicate through the Interface layer lives on this layer. Any IO should be considered internal and only accessible to Radius.

