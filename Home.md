## Under Construction 
***
This Project on one hand created to lower the initial workload in an new Project by giving some predefined Components. On the other hand it allows you to decouple your design from you application code.

To Understand this project better i'll give you a short description. 
To Decouple most of the Design from the application it was necessary to create an interface between your actual application and the design to give the design an idea of what you want to have available at run-time. 
For that I create the Class `WebAppDescription` in which you predefine the structure of your website (to Build a WebAppDescription you may use the `WebAppDescriptionBuilder`).

Your App sould be initialized by the `WebApplicationUI` (At least a class which inherits it). 
The `WebApplicationUI` processes the `WebAppDescription` initializes the necessary Views and the `WebsiteNavigator`.

The WebsiteNavigator the Navigation (but not its visual representation) and class and the necessary Methods.

The DesktopDesign

## Components
* Container
* Container
* Container
* Container