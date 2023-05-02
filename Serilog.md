## Overview

Serilog is a third-party logging framework that enable us to use the concept of [semantic logging](https://softwareengineering.stackexchange.com/questions/312197/benefits-of-structured-logging-vs-basic-logging) (structured logging).

## Setup

In order to setup the way we log information using Serilog, we can create a configuration in the `appsettings.json` file that will be used by Serilog to handle logs. It looks like this one here:

```
  "Serilog": { // Serilog configuration setup
    "MinimumLevel": {
      "Default": "Information",
      "Override": {
        "Microsoft.AspNetCore": "Warning",
        "Demo.Api": "Debug",
        "Demo.Application": "Debug",
        "Demo.Domain": "Debug",
        "Demo.Infra.Repository": "Debug",
        "System": "Warning",
        "Microsoft.Hosting.Diagnostics": "Warning"
      }
    }
  }
```

`Program.cs` file:

```
builder.Logging.ClearProviders();
//builder.Logging.AddJsonConsole();
//builder.Logging.AddDebug();

builder.Host.UseSerilog((context, loggerConfig) =>
{
    loggerConfig
        .ReadFrom.Configuration(context.Configuration)
        .WriteTo.Console()
        .Enrich.WithExceptionDetails()
        .Enrich.FromLogContext()
        .Enrich.With<ActivityEnricher>()
        .WriteTo.EventCollector(@"http://localhost:8088", "c6a495bb-187d-4ee6-89e4-b29c08b1980f");
});
```

## Providers

ℹ️ this section is just for explanation, the final setup is covered in the setup section above.

A provider is the same as a destination of the logs. So, we can send our logs to the console, debug, etc. In the codes below (filter section) we show some examples of providers.

## Filters

ℹ️ this section is just for explanation, the final setup is covered in the setup section above.

Filters are used to define the log levels we're planning to show on each defined provider.

When using filters we must be aware that it's composed by the following structure: `Provider + Category + Minimum Level`

Here is an example on how we can setup filters in the `appsettings.json` file:

```
  "Logging": {
    "Console": { //Provider
      "LogLevel": {
        "Default": "Information", //Minimum level
        "Demo.Api": "Debug", //Category
        "Demo.Application": "Debug", //Category
        "Demo.Domain": "Debug", //Category
        "Demo.Infra.Repository": "Debug", //Category
        "Microsoft.AspNetCore": "Warning" //Category
      },
      "FormatterName": "json",
      "FormatterOptions": {
        "SingleLine": true,
        "IncludeScopes": true,
        "TimestampFormat": "HH:mm:ss",
        "UseUtcTimestamp": true,
        "JsonWriterOptions": {
          "Indented": true
        }
      }
    },
    "Debug": { //Provider
      "LogLevel": {
        "Default": "Debug",
        "Microsoft.AspNetCore": "Information"
      }
    }
  }
```

It's also possible to define a global setup for the logging. With this, we avoid replicating the categories and minimum levels in different filters.

```
  "Logging": {
    "LogLevel": { // Global setup
      "Default": "Information",
      "Demo.Api": "Debug",
      "Demo.Application": "Debug",
      "Demo.Domain": "Debug",
      "Demo.Infra.Repository": "Debug",
      "Microsoft.AspNetCore": "Warning"
    },
    "Console": { // Provider
      "FormatterName": "json",
      "FormatterOptions": {
        "SingleLine": true,
        "IncludeScopes": true,
        "TimestampFormat": "HH:mm:ss",
        "UseUtcTimestamp": true,
        "JsonWriterOptions": {
          "Indented": true
        }
      }
    }
  }
```

## External Refs.
- [Logging in .NET Core](https://learn.microsoft.com/en-us/aspnet/core/fundamentals/logging/?view=aspnetcore-6.0) - Microsoft Official Doc.
- [Serilog](https://serilog.net/) - Framework Official Doc.
- [Serilog.Sinks.Splunk](https://github.com/serilog-contrib/serilog-sinks-splunk) - Framework Official Doc.
- [.NET Core 6 - Logging and Exception Handling](https://medium.com/codex/asp-net-core-6-logging-ad721d4b0cde) - Medium Article