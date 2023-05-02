🚧 

## Setup

### Providers

### Filters

When using filters we must be aware that it's composed by the following structure: `Provider + Category + Minimum Level`

Here is an example on how we can setup filters in the `appsettings.json` file:

```
  "Logging": {
    "Console": { //Provider
      "LogLevel": {
        "Default": "Information",
        "Demo.Api": "Debug",
        "Demo.Application": "Debug",
        "Demo.Domain": "Debug",
        "Demo.Infra.Repository": "Debug",
        "Microsoft.AspNetCore": "Warning"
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

## External Refs.
- [Serilog](https://serilog.net/)