**Contents** [Getting started][GettingStarted] | [Application settings][ApplicationSettings] | [Connection strings][ConnectionStrings] | [Custom files][CustomFiles] | [Summary][Summary]

Independently of how weird it is to lock an advanced abstraction to its legacy roots, by using these providers you can easily load your existing `Web.config`, `app.config` or other [custom][CustomFiles] [classic XML configuration files][XML] to wire up the [application settings][ApplicationSettings] and [connection strings][ConnectionStrings] in the new system.

## Getting started

To get started, just reference the [ConfigurationManager NuGet package][NuGet] in your project and import the default `Microsoft.Extensions.Configuration` namespace.

## Application settings

Add your application settings and build the configuration:

```csharp
var configurationBuilder = new ConfigurationBuilder();
configurationBuilder.AddAppSettings();
var configuration = configurationBuilder.Build();
```

Given that you have a configuration file like:

```xml
<appSettings>
  <add key="Key" value="Value" />
</appSettings>
```

You can retrieve the value as:

```csharp
var value = configuration["AppSettings:Key"];
```

One of the real strengths of the new framework is having a [configuration binder][Options] supporting typed mapping even to complex hierarchies. Given the sample settings of:

```xml
<appSettings>
  <add key="Host" value="http://localhost" />
  <add key="Connection:TimesOutIn" value="00:01:00" />
  <add key="Connection:RetryCount" value="5" />
</appSettings>
```

And the target like:

```csharp
public class AppSettings
{
  public Uri Host { get; set; }
  public ConnectionSettings Connection { get; set; }
}

public class ConnectionSettings
{
  public TimeSpan TimesOutIn { get; set; }
  public int RetryCount { get; set; }
}
```

Reading the values is as simples as:

```csharp
var appSettings = configuration.Get<AppSettings>("AppSettings");
```

In most cases, the configuration keys are not set up with the default delimiter character `:` of the new system. To support getting these values easier, in a configuration like:

```xml
<appSettings>
  <add key="Host" value="http://localhost" />
  <add key="Connection.TimesOutIn" value="00:01:00" />
  <add key="ConnectionRetryCount" value="5" />
</appSettings>
```

You can specify the custom delimiters and prefixes to use when loading settings:

```csharp
configurationBuilder.AddAppSettings(".", "Connection");
```

This will result in the same values as if the keys were properly separated by `:`.

## Connection strings

Besides the application settings, you can add your connection strings too:

```csharp
var configurationBuilder = new ConfigurationBuilder();
configurationBuilder.AddConnectionStrings();
var configuration = configurationBuilder.Build();
```

Having the usual setup like:

```xml
<connectionStrings>
  <add name="DefaultConnection" connectionString="data source=.\SQLEXPRESS;Integrated Security=SSPI;AttachDBFilename=|DataDirectory|aspnetdb.mdf;User Instance=true" providerName="System.Data.SqlClient" />
</connectionStrings>
```

Retrieving the values is simply like:

```csharp
var connectionString = configuration["Data:DefaultConnection:ConnectionString"];
var providerName = configuration["Data:DefaultConnection:ProviderName"];
```

## Custom files

Besides the default application configuration files, you can load your settings from any custom XML file too:

```csharp
var configurationBuilder = new ConfigurationBuilder();
configurationBuilder.AddAppSettings(
  System.Configuration.ConfigurationManager.OpenExeConfiguration(
    "<configuration file path>"));
var configuration = configurationBuilder.Build();
```

This version, of course, also supports the custom delimiters and prefixes for application setting keys and the connection strings setup, too.

## Summary

If you like the capabilities of the new configuration subsystem, don't forget to actually migrate your settings to the new, more flexible providers, supporting, for example, working with JSON or loading multiple layers of providers. These libraries are intended to be used only as the very first step of that process.

See the [samples project][Samples] for a complete example of all the various options.

[GettingStarted]: #getting-started
[ApplicationSettings]: #application-settings
[ConnectionStrings]: #connection-strings
[CustomFiles]: #custom-files
[Summary]: #summary

[AspNet5]: https://docs.asp.net/en/latest/
[AspNet5Configuration]: https://docs.asp.net/en/latest/fundamentals/configuration.html

[XML]: https://msdn.microsoft.com/en-us/library/1xtk877y(v=vs.110).aspx
[NuGet]: https://www.nuget.org/packages/Microsoft.Extensions.Configuration.Contrib.GV.ConfigurationManager
[Options]: https://docs.asp.net/en/latest/fundamentals/configuration.html#using-options-and-configuration-objects
[Samples]: ../tree/develop/samples/ConfigurationManager.Samples.Host
