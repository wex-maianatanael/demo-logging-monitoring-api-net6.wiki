🚧 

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

## Custom Middleware

There is a custom middleware in the project to handle critical exceptions. The class `ApplicationException` was used just for test purpose, in a real world, a better or more specific class should be used.

```
app.UseMiddleware<CriticalExceptionMiddleware>();
```

