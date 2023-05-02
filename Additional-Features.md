## Overview

In this page you'll find some features that were included in the project to improve the way we handle exceptions.

## Problem Details

We use this feature to avoid showing unnecessary information about errors to the application users.

```
builder.Services.AddProblemDetails(options =>
{
    options.IncludeExceptionDetails = (context, ex) => false;
    options.OnBeforeWriteDetails = (context, details) =>
    {
        if(details.Status == 500)
        {
            details.Detail = "An error occurred in our API. Use the trace id when contacting us.";
        }
    };
    options.Rethrow<ApplicationException>();
    options.MapToStatusCode<Exception>(StatusCodes.Status500InternalServerError);
}); // using hellang lib

...

app.UseProblemDetails(); // using hellang middleware
```

This is how it looks in the swagger:

![image](https://user-images.githubusercontent.com/97063562/235559746-4347b70d-1a2a-4f16-a00c-3bd94fe9c95b.png)

## Custom Middleware

There is a custom middleware in the project to handle critical exceptions. The class `ApplicationException` was used just for test purpose, in a real world, a better or more specific class should be used (e.g. `DbUpdateException.cs` for EF Core exceptions). This middleware is activated when `Rethrow` method showed above is executed. Note that this method is typed with the same class the middleware is expecting to handle.

`Progrma.cs` class:

```
app.UseMiddleware<CriticalExceptionMiddleware>();
```

The middleware class:

```
    public class CriticalExceptionMiddleware
    {
        private readonly RequestDelegate _next;
        private readonly ILogger<CriticalExceptionMiddleware> _logger;

        public CriticalExceptionMiddleware(RequestDelegate next, ILogger<CriticalExceptionMiddleware> logger)
        {
            _next = next;
            _logger = logger;
        }

        public async Task InvokeAsync(HttpContext context)
        {
            try
            {
                await _next(context);
            }
            catch (ApplicationException ex)
            {
                if(ex.Message.Contains("database"))
                {
                    _logger.LogCritical(ex, "Fatal error occurred in the application.");
                }
            }
        }
    }
```