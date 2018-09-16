### I. Create a new solution and within 3 basic projects:
1. **Core** .net std lib; to enable MapHive run _install-package MapHive.Core_
2. **Cmd** .net core console app; to enable MapHive run _install-package MapHive.Core.Cmd_
3. **API** .net core web api blank app; to enable MapHive run install-package MapHive.Core.Api

![image](https://user-images.githubusercontent.com/712528/45594889-99bde680-b9a2-11e8-8f05-19b7a454e38f.png)

### II. Create the **Core** data models.
The internal class structure may be totally custom, but for this guide, a convenience template is suggested.

**Info**
Although MapHive uses a relational database behind, by default it does not require modeling relations between models. You can however model your data as you see most convenient.
MapHive handles object relations via Links collection. Links are then saved as simple mappings between object type uuids and object uuids. This way it is possible to create any relationships without having to model them in advance with the standard pk/fk approach.

1. Create the DataModel folder - here all the data models will be kept. Add the models that are needed for your solution; for this example, a _Project_ model will be created.
* In order to use the MapHive automated CRUD goodies, models need to inherit from MapHive.Core.DataModel.Base
* Each model should be identified by its unique uuid - this is registered via model's static ctor
* MapHive.Server2 uses EF.Core, and at the time of writing this guide, no complex models were supported. Therefore it is a bit tricky to store fields of complex types, such as lists.
![image](https://user-images.githubusercontent.com/712528/45595045-c0315100-b9a5-11e8-95f9-fbde821cbe04.png)
![image](https://user-images.githubusercontent.com/712528/45595052-d2ab8a80-b9a5-11e8-8dab-26d03e067073.png)


TODO
* how to plug in seeder
* how to created extended views for better read / sort