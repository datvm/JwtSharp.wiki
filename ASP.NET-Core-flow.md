# Installing

You need to install the [ASP.NET Core package](https://www.nuget.org/packages/JwtSharp.AspNetCore/):

`Install-Package JwtSharp.AspNetCore`

The namespace for Extension method is `JwtSharp.AspNetCore`:

`using JwtSharp.AspNetCore;`

For a full demo project, visit: https://github.com/datvm/JwtSharp/tree/master/Demo/JwtSharp.Demo.AspNetCore

# Add Service

You can register the service using the `AddJwtIssuerAndBearer` method in the `ConfigureServices` (in `Startup.cs`):

