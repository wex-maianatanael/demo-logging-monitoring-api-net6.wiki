## Overview

> _"Splunk Cloud Platform delivers the benefits of award-winning Splunk® Enterprise as a cloud-based service. Using Splunk Cloud Platform, you gain the functionality of Splunk Enterprise for collecting, searching, monitoring, reporting, and analyzing all of your real-time and historical machine data using a cloud service..."_

## Setup

Part of the setup is done via Serilog setup as we can see below:

- Based on the `Serilog.Sinks.Splunk`, the provider used to integrate with Splunk is `EventCollector`, that's why it was added in the Serilog config. There are other parameters that we could use for the `EventCollector`, but only `HTTP Event Collector` (1st one) and the generated token, see the splunk setup in the docker page in this wiki, were used.

```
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

## Serilog Provided Sinks

[Splunk Sink](https://github.com/serilog/serilog/wiki/Provided-Sinks)

![image](https://user-images.githubusercontent.com/97063562/235688366-4c91a9d6-19cf-44f0-9be6-16d61a7a9038.png)

## External Refs.

Something that would be nice to implement, is about Splunk alerts, here is the link to the docs:

- [Splunk Alerts](https://docs.splunk.com/Documentation/SplunkCloud/latest/Alert/Aboutalerts) - Framework Official Doc.
