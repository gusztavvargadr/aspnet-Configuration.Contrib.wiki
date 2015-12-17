**Contents** [Getting started][GettingStarted] | [Variables][Variables] | [Summary][Summary]

If you already have your settings defined with [Octopus Deploy][Octopus] [variables][OctopusVariables], instead of relying on deployment-time substitution only, with this provider you can load them very easily runtime too. This enables some basic centralized configuration scenarios like reloading settings dynamically and scoping the values based on conventions to environments or machines.

## Getting started

To get started, just reference the [Octopus NuGet package][NuGet] in your project and import the default `Microsoft.Extensions.Configuration` namespace.

## Variables

You will need to define the basic parameters to connect to your Octopus Deploy server. While you can do it manually by instantiating `OctopusConfigurationProviderOptions`, a much elegant way is to load it via the same configuration system we are trying to use. For example, having your settings in the [[classic XML configuration files]]:

```xml
<appSettings>
  <add key="Octopus:ServerAddress" value="https://demo.octopusdeploy.com/" />
  <add key="Octopus:ApiKey" value="API-GUEST" />
  <add key="Octopus:ProjectName" value="OctoFX Rate Service" />
  <add key="Octopus:EnvironmentName" value="Production" />
  <add key="Octopus:MachineName" value="" />
</appSettings>
```

You just load the connection settings like:

```csharp
var configurationBuilder = new ConfigurationBuilder();
configurationBuilder.AddAppSettings();
var configuration = configurationBuilder.Build();
var octopusOptions = configuration.Get<OctopusConfigurationProviderOptions>("AppSettings:Octopus");
```

Then load your variables from Octopus Deploy:

```csharp
var configurationBuilder = new ConfigurationBuilder();
configurationBuilder.AddOctopus(octopusOptions);
var configuration = configurationBuilder.Build();
```

Given that you have your variables set up like:

[![Variables][VariablesScreenshot]][VariablesSource]

You can retrieve the values as:

```csharp
var value = configuration["DatabaseName"];
```

This will load the setting according to the environment and machine scope defined in the connection parameters.

Variable substitution also works as expected, the value like:

```csharp
var value = configuration["OctoFXDatabase"];
```

Will resolve to the variable references correctly, again, according to the requested environment and machine scope.

Binding and mapping to even [complex, typed hierarchies][Options] also works. With a settings definition like:

```csharp
public class DatabaseSettings
{
  public string Name { get; set; }
  public string Server { get; set; }
}
```

And defining the custom hierarchy separators when setting up the configuration provider:

```csharp
var configurationBuilder = new ConfigurationBuilder();
configurationBuilder.AddOctopus(octopusOptions, ".", "Database");
var configuration = configurationBuilder.Build();
```

You just simply load all the values with one call:

```csharp
var databaseSettings = configuration.Get<DatabaseSettings>("Database");
```

## Summary

Although the retrieval of sensitive variables is not supported through this mechanism, this approach might be a very good start for a centralized configuration implementation for most of your application settings.

See the [samples project][Samples] for a complete example of all the various options.

[GettingStarted]: #getting-started
[Variables]: #variables
[Summary]: #summary

[Octopus]: https://octopus.com/
[OctopusVariables]: http://docs.octopusdeploy.com/display/OD/Variables

[NuGet]: https://www.nuget.org/packages/GV.AspNet.Configuration.Contrib.Octopus
[VariablesScreenshot]: https://cloud.githubusercontent.com/assets/1721722/11883029/56ccfcfc-a510-11e5-97ad-36688103addd.png
[VariablesSource]: https://demo.octopusdeploy.com/app#/library/variables/LibraryVariableSets-2
[Options]: https://docs.asp.net/en/latest/fundamentals/configuration.html#using-options-and-configuration-objects
[Samples]: ../tree/develop/samples/Octopus.Samples.Host
