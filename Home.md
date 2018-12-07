**Table of Contents**
* [Home (Introduction)](https://github.com/Radius-HMI/RadiusCore/wiki#introduction)
* [Layers](https://github.com/Radius-HMI/RadiusCore/wiki/Layers#radius-layers)
* [Components](https://github.com/Radius-HMI/RadiusCore/wiki/Components#components)
* [Containers](https://github.com/Radius-HMI/RadiusCore/wiki/Containers#containers)


# Introduction
Radius HMI is a highly scalable, modular solution designed to provide a complete solution to manage and operate devices. Heavy emphasis was placed on cloud environments, stability, scalability, and flexibility with flexibility being the primary focus. Radius HMI stands on the foundation that the only constant in life is change. Radius was designed in such a manner that, as new technologies emerge, the software needs to adapt to those changes. 

The main branch uses ASP.Net 4.5.2. I'm currently working on a branch that adds the option of ASP.Net Core 2.1. When I first started this project, Core was barely in its infancy. Now that it's fleshed out more it's clearly the better choice due the portability and efficiency. Additionally, the Core 2 project uses MongoDB as the main database instead of SQL Server. MongoDB has proven to be much better at handling time series data.

Following the completion of the Core 2 project, I plan on transitioning to AWS using Lambdas in place of containers. Transitioning to a server-less environment is ultimately where I think this design will shine, but I wanted to complete the Core project first in order to remain vendor agnostic.

## Cloud Environments
With the introduction of Cloud Computing, the limits of traditional computing have been reinvented. However, we also must reinvent how we handle software. Radius HMI embraces Microservice Application Architecture to leverage the strengths of Cloud Computing.
## Stability
With mission critical information, downtime can cost a tremendous amount of resources. Since Radius HMI is so modular, components can operate independent of each other. This independence increasing stability. 
## Scalability
Another advantage of the Radius HMI Microservice Application Architecture is scalability. Not only does the limitations of computing get reinvented, but a group of developers can easily divide and conquer tasks.
## Flexibility
Radius HMI is flexible enough to handle any device needs. A Plugin can adapt to the needs of the new requirement.
