## Overview

> _Jaeger, inspired by Dapper and OpenZipkin, is a distributed tracing system released as open source by Uber Technologies. It is used for monitoring and troubleshooting microservices-based distributed systems, including:_
> - _Distributed context propagation_
> - _Distributed transaction monitoring_
> - _Root cause analysis_
> - _Service dependency analysis_
> - _Performance / latency optimization_

## Setup

The jaeger tool will be listening the events in the `4317` port defined when running the docker image for jaeger. So, the setup for jaeger is implemented in the same place as the OpenTelemetry in the `progrma.cs` class.

`Program.cs` class (same part of the code when OpenTelemetry is configured):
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

⚠️ For a better tracing experience, would be nice implementing a client to consume the API and setup the OpenTelemetry in there as well. The setup is pretty much the same as it was implemented in the API, except by the `EntityFramework instrumentation`. Once the client is implemented and sending requests to the API, we'll be able to see all the steps traced from the client to the api.

## External Refs.
- [Jaeger](https://www.jaegertracing.io/) - Tool Official website.