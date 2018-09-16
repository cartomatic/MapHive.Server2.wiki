## Basic MapHive setup

In order to make the MapHive env operational the following components are required:
* DB - a database that will be used to provide a persistence layer. PgSql by default. perhaps at some point other providers will be added.
* MapHive.Api.IdentityServer - a .net core web api that provides authentication backend; this is a customization wrapper around IdentityServer4 & Microsoft.AspNetCore.Identity
* MapHive.Api.Core - a .net core web api that exposes the core APIs of MapHive env


### dotnet MapHive.Core.Cmd.dll
This command fires up the MapHive CLI
![image](https://user-images.githubusercontent.com/712528/45589991-d56b9880-b92f-11e8-9074-f767d71cc1cf.png)

### s full
This command performs a full setup of the MapHive env: databases, master organization, default applications; obviously one does not have to always use the default master org and the default applications; for such scenario, type in help for detailed information on the cli functionality
![image](https://user-images.githubusercontent.com/712528/45590004-1cf22480-b930-11e8-8fb1-d8f5018e3700.png)