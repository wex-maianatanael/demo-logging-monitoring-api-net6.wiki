## Overview

> _"OpenTelemetry is a collection of tools, APIs, and SDKs. Use it to instrument, generate, collect, and export telemetry data (metrics, logs, and traces) to help you analyze your software’s performance and behavior."_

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
ℹ️ This setup is applicable to these package versions:

 - Notice they are release candidate versions
 - For newer package versions, the setup can possibly be different

```
    <PackageReference Include="OpenTelemetry.Contrib.Instrumentation.EntityFrameworkCore" Version="1.0.0-beta2" />
    <PackageReference Include="OpenTelemetry.Exporter.OpenTelemetryProtocol" Version="1.2.0-rc2" />
    <PackageReference Include="OpenTelemetry.Extensions.Hosting" Version="1.0.0-rc9" />
    <PackageReference Include="OpenTelemetry.Instrumentation.AspNetCore" Version="1.0.0-rc9" />
```

In the `BaseDomainService.cs` class there are some events that were added so, we'll be able to visualize them in the jaeger tool.

```
        public virtual async Task<List<TEntity>> GetAllAsync()
        {
            _logger.LogDebug("Getting all {TEntity}s from database.", typeof(TEntity).Name);

            Activity.Current?.AddEvent(new ActivityEvent("Event - Getting data from database"));
            
            var result = await _repository.GetAllAsync();
            
            Activity.Current?.AddEvent(new ActivityEvent("Event - Retrieved data from database"));

            return result;
        }
```

## Understanding some log information

The fields below are returned by the logs so here goes a brief explanation about them.

![image](https://user-images.githubusercontent.com/97063562/235555113-108e2bec-d6ff-4385-a422-c63fc0a9ed77.png)

## External Refs.
- [OpenTelemetry](https://opentelemetry.io/) - Framework Official website.