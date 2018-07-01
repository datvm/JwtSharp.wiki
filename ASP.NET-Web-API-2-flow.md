# Installing

You need to install the [ASP.NET Core package](https://www.nuget.org/packages/JwtSharp.WebApi/):

`Install-Package JwtSharp.WebApi`

For a full demo project, visit: https://github.com/datvm/JwtSharp/tree/master/Demo/JwtSharp.Demo.WebApi

# Register DI Service

The Web API 2 default package does not include any implementation of DI container (although they have the interface and support for it). You need to choose one for this flow to work. In the example, I use [Autofac](https://autofac.org/). Other includes [Unity](https://docs.microsoft.com/en-us/aspnet/web-api/overview/advanced/dependency-injection), [Ninject](https://github.com/ninject/Ninject.Web.WebApi).

You will need to register an instance (Singleton is good enough) of `JwtIssuer`:

```
        private static void RegisterDI(HttpConfiguration config)
        {
            var builder = new ContainerBuilder();
            builder.RegisterApiControllers(Assembly.GetExecutingAssembly());

            var jwtIssuer = new JwtIssuer(options =>
            {
                options.Audience = "https://localhost:44309/";
                options.Issuer = "https://localhost:44309/";
                options.SecurityKey = "PUT-YOUR-KEY-HERE";
            });
            builder.RegisterInstance(jwtIssuer);

            var container = builder.Build();
            config.DependencyResolver = new AutofacWebApiDependencyResolver(container);
        }
```

Remember to call it in the Web API `Register` method:

```
        public static void Register(HttpConfiguration config)
        {
            // Web API configuration and services
            RegisterDI(config);

            // Other code
        }
```

# Issuing Token

In your `Controller`, issue the token using `JwtIssuer` instance from the DI. In real cases, you will need to check with your database for real credential checking and issue the Claims that you want.

![](https://i.imgur.com/dB2QHmK.png)

```
        private readonly JwtIssuer jwtIssuer;

        public TestController(JwtIssuer jwtIssuer)
        {
            this.jwtIssuer = jwtIssuer;
        }

        [HttpGet, Route("token")]
        public IHttpActionResult RequestToken(string username, string password)
        {
            // Note: this is for testing only, not for production!
            // Assume all usernames are valid and password should be password
            if (password == "password")
            {
                var token = this.jwtIssuer.IssueToken(
                    "id", username,
                    "username", username,
                    "loggedInAt", DateTime.UtcNow.ToString("o"),
                    "isAdmin", (username == "admin").ToString()
                );

                return this.Ok(new
                {
                    Token = token,
                });
            }
            else
            {
                return this.BadRequest(JsonConvert.SerializeObject(new
                {
                    Error = "Incorrect Username or Password",
                }));
            }
        }
```

# Authorized Action

## For all users

Use `JwtAuthenticationAttribute` on `Action`s or `Controller`s you want to protect. In the following example, `/authorized` can only be access when there is `Bearer Token` in the `Authorization` header. A request without valid JWT Bearer token is met with `401 Unauthorized` response.

![](https://i.imgur.com/BlIS2bs.png)

```
        [JwtAuthentication]
        [HttpGet, Route("authorized")]
        public IEnumerable<KeyValuePair<string, string>> Authorized()
        {
            var identity = this.User.Identity as ClaimsIdentity;
            return identity.Claims
                .Select(q => new KeyValuePair<string, string>(q.Type, q.Value));
        }
```

## With specified Claims

Use `JwtAuthenticationAttribute` with `JwtClaimsAuthorizationAttribute` property to limit an `Action` or `Controller` to be used by the tokens that has specific Claims only. Note that the order of the Attributes declaration may matter. You can use multiple `JwtClaimsAuthorizationAttribute` if you want to limit multiple claims (a token must have ALL declared claims). If `JwtClaimsAuthorizationAttribute` does not meet your need, you may need to look at [source code of it](https://github.com/datvm/JwtSharp/blob/master/JwtSharp.WebApi/Filters/JwtClaimsAuthorizationAttribute.cs) and implement an `AuthorizationFilterAttribute` yourself.

In the following example, `/admin` can only be accessed when the Bearer Token has `isAdmin` Claim (and its value is `"true"` or `"True"`) in it

![](https://i.imgur.com/8luQy6M.png)

```
        [JwtAuthentication, JwtClaimsAuthorization("isAdmin", "true", "True")]
        [HttpGet, Route("admin")]
        public IEnumerable<KeyValuePair<string, string>> AdminOnly()
        {
            var identity = this.User.Identity as ClaimsIdentity;
            return identity.Claims
                .Select(q => new KeyValuePair<string, string>(q.Type, q.Value));
        }
```