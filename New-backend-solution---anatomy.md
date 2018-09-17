## New backend solution
New backend is a complete serverside solution that aims at exposing customised functionality via .net core web api.
The bare minimum is a .net core web api project exposing new functionality, but it is advised to provide the API only as an interface to the custom logic defined in standalone libraries. The api project will usually be built on MapHive.Core.Api.
One can use the MapHive.Core.Cmd in order to simplify the administrative tasks such as: new application / api registration in the MapHive environment and general platform management (orgs management, users management, etc).

This guide aims at providing an information on how to set up a custom solution to quickly expose a new web api that utilises all the built in MapHive goodies such as api authorization, automated crud, etc.

This guide provides a detailed information that may be useful to full grasp what happens behind the scenes.
It refers to https://github.com/cartomatic/MapHive.Server2/wiki/New-backend-solution---fast-track for some more detailed examples.
Basically you should start with a working example from https://github.com/cartomatic/MapHive.Server2/wiki/New-backend-solution---fast-track and deploy it either locally or remotely.
This way you will have a complete code example at a hand; this guide only shows excerpts.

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
```c#
using System;
using System.Reflection;
using MapHive.Core.DataModel;

namespace ManholeInspector.Core.DataModel
{
    /// <summary>
    /// Project is a representation of a data collectio contract performed for a customer.
    /// It defines the customer, users that can work within this project and other settings such as data collection dictionaries
    /// </summary>
    public partial class Project: MapHive.Core.DataModel.Base
    {
        static Project()
        {
            BaseObjectTypeIdentifierExtensions.RegisterTypeIdentifier(MethodInfo.GetCurrentMethod().DeclaringType, Guid.Parse("e8a21445-007b-4330-be73-281733bbf6fc"));
        }

        /// <summary>
        /// Project name
        /// </summary>
        public string Name { get; set; }

        /// <summary>
        /// Project description
        /// </summary>
        public string Description { get; set; }

        /// <summary>
        /// Identifier of a customer for whom this project is contracted
        /// </summary>
        public Guid? CustomerId { get; set; }

        //TODO - dictionaries
    }
}
```

### III. Data Access Layer
Once data models are declared, one needs to provide a Data Access Layer for them. DAL related code will be kept in the DAL folder.

1. within the DAL folder, let's create the following sub folders: DbContext (here the custom models will be kept), Migrations (all the EF migrations will end up here), TypeConfiguration (model customizations)

2. **DbContext**: in the DbContext folder, a custom DbContext should be created
* custom db context is the EF data access approach
* custom db context should inherit from MapHive.Core.DAL.ApplicationDbContext.
* In a scenario the db context will be used in the API, one should also implement the IProvideDbContextFactory interface. This interface enforces the presence of methods that allow creating a valid, properly confogured custom DbContext instance
```c#
using Cartomatic.Utils.Data;
using Cartomatic.Utils.Ef;
using ManholeInspector.Core.DataModel;
using ManholeInspector.Core.DAL.TypeConfiguration;
using Microsoft.EntityFrameworkCore;

namespace ManholeInspector.Core.DAL
{
    public class ManholeInspectorDbContext : MapHive.Core.DAL.ApplicationDbContext, IProvideDbContextFactory
    {
        public ManholeInspectorDbContext()
            : this("ManholeInspector")
        {
        }

        /// <inheritdoc />
        public ManholeInspectorDbContext(DbContextOptions opts) : base(opts)
        {
        }

        /// <summary>
        /// Creates instance with either a specified conn str name or an actual connection str
        /// By default uses npgsql db provider
        /// </summary>
        /// <param name="connStrName"></param>
        /// <param name="isConnStr"></param>
        /// <param name="provider">db provider</param>
        public ManholeInspectorDbContext(string connStrName, bool isConnStr = false, DataSourceProvider provider = DataSourceProvider.Npgsql)
            : base(DbContextFactory.GetDbContextOptions<ManholeInspectorDbContext>(connStrName, isConnStr, provider))
        {
        }

        /// <inheritdoc />
        public Microsoft.EntityFrameworkCore.DbContext ProduceDbContextInstance(string connStrName = null, bool isConnStr = false,
            DataSourceProvider provider = DataSourceProvider.EfInMemory)
        {
            return new ManholeInspectorDbContext(connStrName, isConnStr, provider);
        }

        /// <inheritdoc />
        public Microsoft.EntityFrameworkCore.DbContext ProduceDefaultDbContextInstance()
        {
            return new ManholeInspectorDbContext();
        }


        public DbSet<Project> Projects { get; set; }


        /// <summary>
        /// hooks up into model creating pipeline to provide required customizations
        /// </summary>
        /// <param name="modelBuilder"></param>
        protected override void OnModelCreating(ModelBuilder modelBuilder)
        {
            //important to set up schema prior to calling base, so base is aware of the desired schema
            modelBuilder.HasDefaultSchema("manhole_inspector");

            base.OnModelCreating(modelBuilder);

            

            //type configs
            modelBuilder.ApplyConfiguration(new ProjectConfiguration());
        }
    }
}
```

3. **Type configurations**
* in order to overwrite the EF defaults one can hook into OnModelCreating of the DbContext and from there perform the required customizations
* In this example, a custom schema is used for the models, and also a custom table & field mapping declared for the 'Project' object; base object configuration is enforced via call to ApplyIBaseConfiguration
```c#
using ManholeInspector.Core.DataModel;
using MapHive.Core.DAL.TypeConfiguration;
using Microsoft.EntityFrameworkCore;
using Microsoft.EntityFrameworkCore.Metadata.Builders;

namespace ManholeInspector.Core.DAL.TypeConfiguration
{
    public class ProjectConfiguration : IEntityTypeConfiguration<Project>
    {
        public void Configure(EntityTypeBuilder<Project> builder)
        {
            builder.ApplyIBaseConfiguration(nameof(Project), "projects", "manhole_inspector");

            builder.Property(en => en.Name).HasColumnName("name");
            builder.Property(en => en.Description).HasColumnName("description");
            builder.Property(en => en.CustomerId).HasColumnName("customer_id");
        }
    }
}
```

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
```c#
using System;
using System.Threading.Tasks;

namespace ManholeInspector.Cmd
{
    class Program
    {
        static void Main(string[] args)
        {
            Task.WaitAll(
                Task.Run(() => MainAsync(args))
            );
        }

        static async Task MainAsync(string[] args)
        {
            var cmdWatcher = new Cartomatic.CmdPrompt.Core.CmdWatcher(new CommandHandler())
            {
                Prompt = "ManholeInspector...>",
                PromptColor = ConsoleColor.DarkBlue
            };

            //setup if needed
            MapHive.Core.Identity.UserManagerUtils.Configure("MapHiveIdentity");

            await cmdWatcher.Init(false);


            Console.ReadLine();
        }
    }
}
```
* and wiring up a cmd handler that inherits from MapHive.Core.Cmd.CommandHandler
```
namespace ManholeInspector.Cmd
{
    public partial class CommandHandler : MapHive.Core.Cmd.CommandHandler
    {

    }
}
```


In order to make the cmd actually useful, it should provide as a bare minimum the following:
* db setup command for the local environment - this will keep the local template db up to date for migrations; this should be treated as a required functionality, as manually keeping db in sync would be at least cumbersome
```c#
using System;
using System.Collections.Generic;
using System.Threading.Tasks;
using Cartomatic.CmdPrompt.Core;
using ManholeInspector.Core.DAL;

namespace ManholeInspector.Cmd
{
    public partial class CommandHandler
    {
        /// <summary>
        /// Handles setting up a local dev manhole inspector db
        /// </summary>
        /// <param name="args"></param>
        /// <returns></returns>
        protected override async Task Handle_SetUpDb(IDictionary<string, string> args)
        {
            var cmd = GetCallerName();

            if (GetHelp(args))
            {
                Console.WriteLine(
                    $"'{cmd}' : sets up the manhole inspector environment database: manhole_inspector scheme.");
                Console.WriteLine("Most often used for keeping local dev db intact so generating migrations is possible; can update any db though as configured via dsc.");

                Console.WriteLine($"syntax: {cmd} space separated params: ");
                Console.WriteLine("\t[mhi]; manhole_inspector should be created/ugraded");
                Console.WriteLine("\t[xmhi]; manhole_inspector should be dropped");
                Console.WriteLine("\t[clean:bool]; when dropping mh db, org dbs should also be dropped; defaults to true;");

                Console.WriteLine($"example: {cmd} mhi xmhi");
                Console.WriteLine();

                return;
            }

            var dbsToDrop = new List<string>();
            var ctxsToMigrate = new Dictionary<string, List<Type>>();

            if (ContainsParam("mhi", args))
            {
                ctxsToMigrate["manhole_inspector"] = new List<Type> { typeof(ManholeInspectorDbContext) };
            }

            if (ContainsParam("xmhi", args))
            {
                dbsToDrop.Add("manhole_inspector");
            }
            
            var clean = !ContainsParam("clean", args) || ExtractParam<bool>("clean", args);


            if (dbsToDrop.Count == 0 && ctxsToMigrate.Count == 0)
            {
                ConsoleEx.WriteLine(
                    "Looks like i have nothing to do... Type 'setup help' for more details on how to use this command.",
                    ConsoleColor.DarkYellow);
            }
            else
            {
                //check if the default confirmDrop should be waved off
                var confirmDrop = !ContainsParam("suppressDropConfirmation", args);

                SetupDatabases(dbsToDrop, ctxsToMigrate, confirmDrop);
            }

            Console.WriteLine();
        }
    }
}
```
* apps registration command, so the new applications can be registered in the MapHive environment and therefore be accessible to other users; this should be treated as required functionality, as otherwise APIS will not be consumable (they check the apps presence on orgs!)
```c#
using System;
using System.Collections.Generic;
using System.Linq;
using System.Threading.Tasks;
using Cartomatic.CmdPrompt.Core;

namespace ManholeInspector.Cmd
{
    public partial class CommandHandler
    {
        /// <summary>
        /// provides manhole inspector specific app registration command; this registers manhole inspector apps against a remote maphive endpoint
        /// </summary>
        /// <param name="args"></param>
        /// <returns></returns>
        protected override async Task Handle_AddApps(IDictionary<string, string> args)
        {
            var cmd = GetCallerName();

            if (GetHelp(args))
            {
                Console.WriteLine(
                    $"'{cmd}' : registers manhole inspector apps in the system.");
                Console.WriteLine($"syntax: {cmd} space separated params: ");
                Console.WriteLine("\t[a:{string}; comma separated app names]");
                Console.WriteLine("\t[all; adds all apps]");
                Console.WriteLine("\t[list; lists apps that can be added via this command]");
                Console.WriteLine("\t[morg; registers the apps to master organization]");

                Console.WriteLine($"example: {cmd} a:manhole-inspector,manhole-api");
                Console.WriteLine();
                
                return;
            }

            var manholeInspectorApps = ManholeInspector.Core.Applications.GetApps();

            if (ContainsParam("list", args))
            {
                Console.WriteLine("The following apps are available:");
                foreach (var app in manholeInspectorApps)
                {
                    ConsoleEx.Write($"{app.ShortName}:", ConsoleColor.DarkRed);
                    ConsoleEx.Write($" {app.Name}; {app.Description}" + Environment.NewLine, ConsoleColor.DarkYellow);
                }
                Console.WriteLine();
                return;
            }

            var all = ContainsParam("all", args);
            var apps = (ExtractParam<string>("a", args) ?? "").Split(',');
            var appsToAdd = manholeInspectorApps.Where(a => all || apps.Contains(a.ShortName)).ToArray();

            if (appsToAdd.Length > 0)
            {
                ConsoleEx.Write($"Registering apps: {string.Join(",", appsToAdd.Select(a => a.ShortName))}... ", ConsoleColor.DarkGray);

                await RegisterAppsRemoteAsync(appsToAdd);

                ConsoleEx.WriteOk("Done!");
            }
            else
            {
                ConsoleEx.WriteErr("No apps to add.");
            }

            //register apps with the default master organization
            if (ContainsParam("morg", args))
            {
                ConsoleEx.Write($"Registering apps with master org... ", ConsoleColor.DarkGray);
                var slug = MapHive.Core.Utils.Slug.GetOrgSlug(MasterOrgName, null);
                var org = await GetOrgRemoteAsync(slug);
                if (org == null)
                {
                    //slug would be auto created anyway, and should be exactly the same as the one used above
                    await CreateOrgRemoteAsync(MasterOrgName, MasterOrgDesc, null, true, true, MasterOrgEmail,
                        MasterOrgPass);
                    org = await GetOrgRemoteAsync(MasterOrgName);
                }

                await RegisterAppsWithMasterOrgRemoteAsync(org, appsToAdd);

                ConsoleEx.WriteOk("Done!");
            }

            Console.WriteLine();
        }
    }
}
```

One can extend the cmd further to include more functionality such as:
* email template customisation
* extra users / organisations creation
* custom, app specific logic

Once the cmd provides its minimal functionality, it is time to use it:
* to create a local dev db for tracking migrations state:
![image](https://user-images.githubusercontent.com/712528/45598653-d9ef8a00-b9df-11e8-9441-7cf5777a13e1.png)

* and to register apps in the MapHive environment (locally)
![image](https://user-images.githubusercontent.com/712528/45613209-d4d51e00-ba65-11e8-98a1-a5dc279607ed.png)

* and remotely
![image](https://user-images.githubusercontent.com/712528/45613295-21b8f480-ba66-11e8-846e-e8b873c53e00.png)

**Info**
* in order to register apps against remote api, one needs to specify the endpoints first
* in order to register the apps to a master org in the same pass add the 'morg' switch


### V. API
API is the actual entry point for the client apps. So it is the final step before a customised serverside becomes operational.

1. Create an empty .net core web api app.
2. If you are about to use the XML docs as a source for the swagger documentation, make sure to output the XML docs to a location you will set up in the Startup class.
3. Create appsettings.json configuration file (and if required a appsettings.Production.json version of it for the deploys):
```json
{
  "ConnectionStrings": {
    "MapHiveMetadata": "Server=localhost;Database=maphive2_meta;Port=5434;user id=postgres;password=postgres;",
    "MapHiveIdentity": "Server=localhost;Database=maphive2_identity;Port=5434;user id=postgres;password=postgres;"
  },
  /**
   * Identity options for aspnet identity
   */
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
  /**
   * idsrv info required to authenticate via token client
   */
  "IdSrvTokenClientOpts": {
    "Authority": "http://localhost:5000",
    "ClientId": "maphive-apis-client",
    "ClientSecret": "maphive-apis-client-test-secret",
    "RequiredScopes": "maphive_apis offline_access"
  },
  /**
   * idsrv token bearer opts - for api authentication
   */
  "IdSrvTokenBearerOpts": {
    "Authority": "http://localhost:5000",
    "ApiName": "maphive_apis",
    "ApiSecret": "maphive-apis-resource-test-secret"
  },
  /**
   * endpoints for m2m chit chats
   */
  "Endpoints": {
    "Auth": "https://localhost:44358/",
    "Core": "https://localhost:44358/",
    "Localization": "https://localhost:44358/"
  },
  /**
   * need to send emails, right?
   */
  "ServiceEmail": {
    "Sender": "",
    "SmtpHost": "smtp.office365.com",
    "SmtpPort": 587,
    "User": "",
    "Pass": "",
    "Ssl": true
  },
  "CorsCfg": {
    "Origins": ["*"],
    "Headers": ["*"],
    "Methods":  ["*"] 
  }
}
```

3. create web.config file for the iis deploy
```xml
<?xml version="1.0" encoding="utf-8"?>
<configuration>

  <!-- To customize the asp.net core module uncomment and edit the following section. 
  For more info see https://go.microsoft.com/fwlink/?linkid=838655 -->
  
  <!--Need explicitly defined web config so can dynamically adjust the env name from publish profiles!-->
  <system.webServer>
    <handlers>
      <remove name="aspNetCore"/>
      <add name="aspNetCore" path="*" verb="*" modules="AspNetCoreModule" resourceType="Unspecified"/>
    </handlers>
    <aspNetCore processPath="%LAUNCHER_PATH%" arguments="%LAUNCHER_ARGS%" stdoutLogEnabled="false" stdoutLogFile=".\logs\stdout">
      <environmentVariables>
        <environmentVariable name="ASPNETCORE_ENVIRONMENT" value="Development" />
      </environmentVariables>
    </aspNetCore>
  </system.webServer>

</configuration>
```

4. Create a startup class:
```c#
using MapHive.Core.Api;
using MapHive.Core.Api.StartupExtensions;
using Microsoft.AspNetCore.Builder;
using Microsoft.AspNetCore.Hosting;
using Microsoft.Extensions.DependencyInjection;

namespace ManholeInspector.Api
{
    public class Startup
    {
        /// <summary>
        /// Api settings
        /// </summary>
        protected static ApiConfigurationSettings Settings => new ApiConfigurationSettings
        {
            AppShortNames = "manhole-client,manhole-api",
            XmlCommentsPath = @"ManholeInspector.Api.xml",
            ApiTitle = "ManholeInspector.Api",
            UseGitVersion = true,
            AllowApiTokenAccess = true,
            UsesIdentityUserManagerUtils = true
        };

        /// <summary>
        /// This method gets called by the runtime. Use this method to add services to the container.
        /// For more information on how to configure your application, visit https://go.microsoft.com/fwlink/?LinkID=398940
        /// </summary>
        /// <param name="services"></param>
        public void ConfigureServices(IServiceCollection services)
        {
            services.ConfigurMapHiveApiServices(Settings);
        }

        /// <summary>
        /// This method gets called by the runtime. Use this method to configure the HTTP request pipeline.
        /// </summary>
        /// <param name="app"></param>
        /// <param name="env"></param>
        public void Configure(IApplicationBuilder app, IHostingEnvironment env)
        {
            app.ConfigureMapHiveApi(env, Settings);
        }
    }
}
```

5. And plug all into the program class:
```c#
using System;
using System.IO;
using Microsoft.AspNetCore.Hosting;
using Microsoft.Extensions.Configuration;

namespace MapHive.Core.Api
{
    public class Program
    {
        public static void Main(string[] args)
        {
            BuildWebHost(args).Run();
        }

        public static IWebHost BuildWebHost(string[] args) =>
            new WebHostBuilder()
                .UseKestrel()
                .UseContentRoot(Directory.GetCurrentDirectory())
                .ConfigureAppConfiguration(AddAppConfiguration)
                .ConfigureLogging(
                    (hostingContext, logging) => { })
                .UseIISIntegration()
                .UseDefaultServiceProvider((context, options) => { })
                .UseStartup<Startup>()
                .Build();

        public static void AddAppConfiguration(WebHostBuilderContext hostingContext, IConfigurationBuilder config)
        {
            config.AddJsonFile("appsettings.json", optional: true);
            config.AddJsonFile($"appsettings.{Environment.GetEnvironmentVariable("ASPNETCORE_ENVIRONMENT")}.json", optional: true);
        }
    }
}
```

6. If required, plug in docx configuration (see example from https://github.com/cartomatic/MapHive.Server2/wiki/New-backend-solution---fast-track)

7. Create client configuration controller - this is an endpoint where a customised user configuration is output and also where the default automated organization db migrations take place; for customised scenarios it is possible to opt out and skip the cfg controller; see example from https://github.com/cartomatic/MapHive.Server2/wiki/New-backend-solution---fast-track

8. Create controllers to expose the required functionality. In MapHive environment most controllers are OrgControllers - controllers scoped to a particular organization; this means an organization lvl data encapsulation is provided:
```c#
using System;
using System.Collections.Generic;
using System.Threading.Tasks;
using ManholeInspector.Api.BaseControllers;
using ManholeInspector.Core.DataModel;
using MapHive.Core.Api;
using Microsoft.AspNetCore.Mvc;

namespace MapHive.Api.Core.Controllers
{
    /// <summary>
    /// Organization Projects APIs
    /// </summary>
    [Route("organizations/{" + OrganizationContextActionFilterAttribute.OrgIdPropertyName + "}/projects")]
    public class OrganisationProjectsController : OrganizationCrudController<Project>
    {
        /// <summary>
        /// Gets a collection of organization Projects
        /// </summary>
        /// <param name="organizationuuid"></param>
        /// <param name="sort"></param>
        /// <param name="filter"></param>
        /// <param name="start"></param>
        /// <param name="limit"></param>
        /// <returns></returns>
        [HttpGet]
        [Route("")]
        [ProducesResponseType(typeof(IEnumerable<Project>), 200)]
        [ProducesResponseType(400)]
        [ProducesResponseType(404)]
        [ProducesResponseType(500)]
        public async Task<IActionResult> GetAsync([FromRoute] Guid organizationuuid, [FromQuery] string sort = null, [FromQuery] string filter = null, [FromQuery] int start = 0,
            [FromQuery] int limit = 25)
        {
            return await base.GetAsync(sort, filter, start, limit, GetDefaultDbContext());
        }

        /// <summary>
        /// Gets an organization Project by id
        /// </summary>
        /// <param name="organizationuuid"></param>
        /// <param name="uuid"></param>
        /// <returns></returns>
        [HttpGet]
        [Route("{uuid}")]
        [ProducesResponseType(typeof(Project), 200)]
        [ProducesResponseType(400)]
        [ProducesResponseType(404)]
        [ProducesResponseType(500)]
        public async Task<IActionResult> GetAsync([FromRoute] Guid organizationuuid, [FromQuery] Guid uuid)
        {
            return await base.GetAsync(uuid, GetDefaultDbContext());
        }

        /// <summary>
        /// Updates an organization Project
        /// </summary>
        /// <param name="organizationuuid"></param>
        /// <param name="obj"></param>
        /// <param name="uuid"></param>
        /// <returns></returns>
        [HttpPut]
        [Route("{uuid}")]
        [ProducesResponseType(typeof(Project), 200)]
        [ProducesResponseType(400)]
        [ProducesResponseType(404)]
        [ProducesResponseType(500)]
        public async Task<IActionResult> PutAsync([FromRoute] Guid organizationuuid, [FromBody] Project obj, [FromRoute] Guid uuid)
        {
            return await base.PutAsync(obj, uuid, GetDefaultDbContext());
        }

        /// <summary>
        /// Creates a new organization Project
        /// </summary>
        /// <param name="organizationuuid"></param>
        /// <param name="obj"></param>
        /// <returns></returns>
        [HttpPost]
        [Route("")]
        [ProducesResponseType(typeof(Project), 200)]
        [ProducesResponseType(400)]
        [ProducesResponseType(500)]
        public async Task<IActionResult> PostAsync([FromRoute] Guid organizationuuid, Project obj)
        {
            return await base.PostAsync(obj, GetDefaultDbContext());
        }

        /// <summary>
        /// Deletes an organization Project
        /// </summary>
        /// <param name="organizationuuid"></param>
        /// <param name="uuid"></param>
        /// <returns></returns>
        [HttpDelete]
        [Route("{uuid}")]
        [ProducesResponseType(typeof(Project), 200)]
        [ProducesResponseType(400)]
        [ProducesResponseType(500)]
        public async Task<IActionResult> DeleteAsync([FromRoute] Guid organizationuuid, Guid uuid)
        {
            return await base.DeleteAsync(uuid, GetDefaultDbContext());
        }
    }
}
```
