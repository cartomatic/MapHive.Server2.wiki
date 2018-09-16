## New backend solution
New backend is a complete serverside solution that aims at exposing customised functionality via .net core web api.
The bare minimum is a .net core web api project exposing new functionality, but it is advised to provide the API only as an interface to the custom logic defined in standalone libraries. The api project will usually be built on MapHive.Core.Api.
One can use the MapHive.Core.Cmd in order to simplify the administrative tasks such as: new application / api registration in the MapHive environment and general platform management (orgs management, users management, etc).

This guide aims at providing an information on how to set up a custom solution to quickly expose a new web api that utilises all the built in MapHive goodies such as api authorization, automated crud, etc.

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

### III. Data Access Layer
Once data models are declared, one needs to provide a Data Access Layer for them. DAL related code will be kept in the DAL folder.

1. within the DAL folder, let's create the following sub folders: DbContext (here the custom models will be kept), Migrations (all the EF migrations will end up here), TypeConfiguration (model customizations)

2. **DbContext**: in the DbContext folder, a custom DbContext should be created
* custom db context is the EF data access approach
* custom db context should inherit from MapHive.Core.DAL.ApplicationDbContext.
* In a scenario the db context will be used in the API, one should also implement the IProvideDbContextFactory interface. This interface enforces the presence of methods that allow creating a valid, properly confogured custom DbContext instance
![image](https://user-images.githubusercontent.com/712528/45595957-93d10100-b9b4-11e8-8710-16c8da8d4e61.png)

3. **Type configurations**
* in order to overwrite the EF defaults one can hook into OnModelCreating of the DbContext and from there perform the required customizations
* In this example, a custom schema is used for the models, and also a custom table & field mapping declared for the 'Project' object; base object configuration is enforced via call to ApplyIBaseConfiguration
![image](https://user-images.githubusercontent.com/712528/45595975-e6aab880-b9b4-11e8-888b-e89a8b075c3d.png)
![image](https://user-images.githubusercontent.com/712528/45595982-fc1fe280-b9b4-11e8-90e4-e27f8f33486a.png)

4. **Migrations**
Migrations are EF way of keeping the backing data model intact. By using migrations automated db data models are achieved.
When developing MapHive.Core based app, one needs a local database in order to store the migrations log and therefore be able to create db migration diffs later.
* in this example dotnet core cli is used to generate migrations (more info on ef cli: (https://docs.microsoft.com/en-us/ef/core/miscellaneous/cli/dotnet):
```cmd
dotnet ef migrations add --project ManholeInspector.Core --startup-project ManholeInspector.Cmd --context ManholeInspector.Core.DAL.ManholeInspectporDbContext --output-dir "DAL\Migrations"
```
**Info**
* it is worth noting that the above command requires a **startup project**. in the example **ManholeInspector.Cmd** is used as a startup project.
-----

* in the ManholeInspector.Cmd one needs to create a configuration file (appsettings.json), where a connection string to the local database can be placed; this configuration should basically be based on the MapHive.Cmd configuration:
```json
{
  "ConnectionStrings": {
    "MapHiveMetadata": "Server=localhost;Database=maphive2_meta;Port=5434;user id=postgres;password=postgres;",
    "MapHiveIdentity": "Server=localhost;Database=maphive2_identity;Port=5434;user id=postgres;password=postgres;",
    "MapHiveIdSrv": "Server=localhost;Database=maphive2_idsrv;Port=5434;user id=postgres;password=postgres;",
    "ManholeInspector": "Server=localhost;Database=maphive2_meta;Port=5434;user id=postgres;password=postgres;"
  },
  "Dsc": {
    "DataSourceProvider": "Npgsql",
    "ServerHost": "localhost",
    "ServerPort": 5434,
    "UseDefaultServiceDb": true,
    "UserName": "postgres",
    "Pass": "postgres"
  },
  "IdentityOptions": {
    "PasswordOptions": { //Microsoft.AspNetCore.Identity.PasswordOptions
      "RequiredLength": 4,
      "RequireLowercase": false,
      "RequireUppercase": false,
      "RequireDigit": false,
      "RequireNonAlphanumeric": false
    },
    "UserOptions": { // Microsoft.AspNetCore.Identity.UserOptions
      "RequireUniqueEmail": true
    },
    "LockoutOptions": {}, //Microsoft.AspNetCore.Identity.LockoutOptions
    "SignInOptions": {} //Microsoft.AspNetCore.Identity.SignInOptions
  },
  "RemoteAdminConfig": {
    "Endpoints": {
      "Auth": "https://localhost:44358/",
      "Core": "https://localhost:44358/",
      "Localization": "https://localhost:44358/"
    },
    "Credentials": {
      "Email": "queen@maphive.net",
      "Password": "test"
    } 
  },
  "ServiceEmail": {
    "Sender": "",
    "SmtpHost": "smtp.office365.com",
    "SmtpPort": 587,
    "User": "",
    "Pass": "",
    "Ssl": true
  }
}
```
**Info**
* make sure your appsettings.json file is output to the build dir upon application build. otherwise dotnet ef cli will notpick it up
* also, make sure you build the cmd project, so the appsettings.json actually makes it to the build folder
* If you do not plan to use your cmd for the maphive management you may not be required to provide all the above configurations. Instead of using 2 cli utils for the env management though, one common may be a better solution
* if your cmd project does not reference Microsoft.EntityFrameworkCore.Design, you will need to install it via _install-package Microsoft.EntityFrameworkCore.Design_
* if you not yet referenced the core project (the one that holds the data models, dal, etc.), you will need to do so.
-----

* with the above ready one can finally generate the initial migration by executing: 
```cmd
dotnet ef migrations add InitialCreate --project ManholeInspector.Core --startup-project ManholeInspector.Cmd --context ManholeInspector.Core.DAL.ManholeInspectporDbContext --output-dir "DAL\Migrations"
```
**Info**
* please note the migration name 'InitialCreate'
-----

* At this stage, migrations should be in place:
![image](https://user-images.githubusercontent.com/712528/45596377-63409580-b9bb-11e8-883b-8beb43af2c31.png)

Please note that at this stage, the project metadata database has not yet been created. By project metadata database one should understood a db that will provide the schema for migration handling.

5. **Seeding**
TODO

6. **Extended read views**
TODO

### IV. CMD
CMD in maphive terminology is a cmd application used for environment setup. One should already be familiar with the default MapHive.Cmd (it has been demonstrated in the env setup guide: https://github.com/cartomatic/MapHive.Server2/wiki/Env-setup---cmd)

Creating a new cmd is a simple process that requires:
* creating a .net core cmd application
![image](https://user-images.githubusercontent.com/712528/45596626-e7e0e300-b9be-11e8-8969-b98289eb8422.png)
* and wiring up a cmd handler that inherits from MapHive.Core.Cmd.CommandHandler
![image](https://user-images.githubusercontent.com/712528/45596630-0515b180-b9bf-11e8-9676-d12fc3266e31.png)


In order to make the cmd actually useful, it should provide as a bare minimum the following:
* db setup command for the local environment - this will keep the local template db up to date for migrations; this should be treated as a required functionality, as manually keeping db in sync would be at least cumbersome
* apps registration command, so the new applications can be registered in the MapHive environment and therefore be accessible to other users; this should be treated as required functionality, as otherwise APIS will not be consumable (they check the apps presence on orgs!)

One can extend the cmd to include more functionality such as:
* email template customisation
* extra users / organisations creation
* custom, app specific logic



### V. API
* auto org db migrations
* auto docs!
* client confoguration!!! i