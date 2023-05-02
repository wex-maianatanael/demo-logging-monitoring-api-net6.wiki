## Overview

🚧 

## Setup

`Program.cs` class:

```
builder.Services.AddOpenTelemetryTracing(b =>
{
    b.SetResourceBuilder(
        ResourceBuilder.CreateDefault().AddService(builder.Environment.ApplicationName))
    .AddAspNetCoreInstrumentation()
    .AddEntityFrameworkCoreInstrumentation()
    .AddOtlpExporter(options => { options.Endpoint = new Uri("http://localhost:4317"); });
});
```

## Understanding some log information

The fields below are returned by the logs so here goes a brief explanation about them.

![image](https://user-images.githubusercontent.com/97063562/235555113-108e2bec-d6ff-4385-a422-c63fc0a9ed77.png)

## External Refs.
- [OpenTelemetry](https://opentelemetry.io/) - Framework Official website.