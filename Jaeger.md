## Overview

> _Jaeger, inspired by Dapper and OpenZipkin, is a distributed tracing system released as open source by Uber Technologies. It is used for monitoring and troubleshooting microservices-based distributed systems, including:_
> - _Distributed context propagation_
> - _Distributed transaction monitoring_
> - _Root cause analysis_
> - _Service dependency analysis_
> - _Performance / latency optimization_

## Setup

ℹ️ The jaeger tool will be listening the events in the `4317` port defined when running the docker image for jaeger. So, the setup for jaeager is implemented in the same place as the opentelemetry in the `progrma.cs` class.

## External Refs.
- [Jaeger](https://www.jaegertracing.io/) - Tool Official website.