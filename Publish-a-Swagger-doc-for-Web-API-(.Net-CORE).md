# Publishing Swagger Document for Web API 

## Install the Nuget Package
   make sure in Nuget Manager you check the *Pre-Release* checkbox

    `Swashbuckle.swaggerGen` 

    `Swashbuckle.swaggerUi`

## Make the code changes in WebAPI *Startup.cs*:

### In *ConfigureServices()* method

            `var pathToDoc = Configuration["Swagger:Path"];`
            `// Register the Swagger generator, defining one or more Swagger documents`
            `services.AddSwaggerGen();`
            `services.ConfigureSwaggerGen(options =>`
            `{`
                `options.SingleApiVersion(new Info`
                `{`
                    `Version = "v1",`
                    `Title = "My CORE API",`
                    `Description = "A simple api to create Items",`
                    `TermsOfService = "None"`
                `});`
                `//options.IncludeXmlComments(pathToDoc);`
                `options.DescribeAllEnumsAsStrings();`
            `});`

### In *Configure()* method  

            `// Enable middleware to serve generated Swagger as a JSON endpoint.`
            `app.UseSwagger();`

            `// Enable middleware to serve swagger-ui (HTML, JS, CSS etc.), specifying the Swagger JSON endpoint.`
            `app.UseSwaggerUi();`

## Enable CORS

### Install the Nuget package: 

        Install the nuget package Microsoft.ASPNetCore.Cors. Make sure the 'Pre-release' checkbox is checked.

### Code changes in *Startup.cs* in method *ConfigureServices()*: 

        `services.AddCors(options =>`
            `{`
                `options.AddPolicy("MySpecificOriginPolicy",`
                    `builder => builder.WithOrigins("http://localhost"));`
            `});`

        `services.Configure<MvcOptions>(options =>`
            `{`
                 `options.Filters.Add(new CorsAuthorizationFilterFactory("MySpecificOriginPolicy"));`
            `}); // add the CorsAuthorizationFilterFactory filter to the global filter collection`

### Code changes in *Startup.cs* in method *Configure()*: 

       `app.UseCors("MySpecificOriginPolicy");`

## Run the Swagger UI 

     Hit F5 and browse to http://localhost:<port>/swagger/ui


Hope this helps!