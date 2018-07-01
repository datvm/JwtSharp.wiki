# Installing

You need to install the [ASP.NET Core package](https://www.nuget.org/packages/JwtSharp.AspNetCore/):

`Install-Package JwtSharp.AspNetCore`

The namespace for Extension method is `JwtSharp.AspNetCore`:

`using JwtSharp.AspNetCore;`

For a full demo project, visit: https://github.com/datvm/JwtSharp/tree/master/Demo/JwtSharp.Demo.AspNetCore

# Add Service

## Helper Method

You can register the service using the `AddJwtIssuerAndBearer` method in the `ConfigureServices` (in `Startup.cs`):

```
        public void ConfigureServices(IServiceCollection services)
        {
            // Other services

            services.AddJwtIssuerAndBearer(options =>
            {
                options.Audience = "https://localhost:44375/";
                options.Issuer = "https://localhost:44375/";
                options.SecurityKey = "PUT-YOUR-KEY-HERE";
            });

            // Other services
        }
```

## `AddJwtIssuerAndBearer` helper method explained

The current implementation of `AddJwtIssuerAndBearer` does the below task. If it does not work for you, simply put the code with your desired changes instead:

### Register a singleton of `JwtIssuer` to the DI container

```
            var jwtIssuer = new JwtIssuer(options);
            services.AddSingleton(jwtIssuer);
```

### Register Authentication with JwtBearer scheme

```
            services
                .AddAuthentication(JwtBearerDefaults.AuthenticationScheme)
                .AddJwtBearer(jwtOptions =>
                {
                    jwtOptions.TokenValidationParameters = jwtIssuer.TokenValidationParameters;
                });

            return services;
```

# Register Authentication

Don't forget to register the Authentication middleware in your `Configure` method:

```
        public void Configure(IApplicationBuilder app, IHostingEnvironment env)
        {
            // Other code
            app.UseAuthentication();
            // Other code
        }
```