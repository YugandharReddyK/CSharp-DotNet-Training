# Day 40: Training Session - Deployment & Final Review

## Session Duration: 60 minutes

---

## Part 1: Docker Containerization (12 minutes)

### Create Dockerfile

**File: src/ECommerce.Api/Dockerfile**

```dockerfile
# Build stage
FROM mcr.microsoft.com/dotnet/sdk:8.0 AS build
WORKDIR /src

# Copy solution and project files
COPY ["ECommerceAPI.sln", "./"]
COPY ["src/ECommerce.Api/ECommerce.Api.csproj", "src/ECommerce.Api/"]
COPY ["src/ECommerce.Application/ECommerce.Application.csproj", "src/ECommerce.Application/"]
COPY ["src/ECommerce.Infrastructure/ECommerce.Infrastructure.csproj", "src/ECommerce.Infrastructure/"]
COPY ["src/ECommerce.Core/ECommerce.Core.csproj", "src/ECommerce.Core/"]

# Restore dependencies
RUN dotnet restore

# Copy everything else
COPY . .

# Build the application
WORKDIR "/src/src/ECommerce.Api"
RUN dotnet build "ECommerce.Api.csproj" -c Release -o /app/build

# Publish stage
FROM build AS publish
RUN dotnet publish "ECommerce.Api.csproj" -c Release -o /app/publish /p:UseAppHost=false

# Runtime stage
FROM mcr.microsoft.com/dotnet/aspnet:8.0 AS final
WORKDIR /app
EXPOSE 80
EXPOSE 443

# Copy published files
COPY --from=publish /app/publish .

# Set environment
ENV ASPNETCORE_URLS=http://+:80

ENTRYPOINT ["dotnet", "ECommerce.Api.dll"]
```

### Docker Compose Configuration

**File: docker/docker-compose.yml**

```yaml
version: '3.8'

services:
  # SQL Server
  sqlserver:
    image: mcr.microsoft.com/mssql/server:2022-latest
    container_name: ecommerce-sqlserver
    environment:
      - ACCEPT_EULA=Y
      - SA_PASSWORD=YourStrong@Passw0rd
      - MSSQL_PID=Express
    ports:
      - "1433:1433"
    volumes:
      - sqlserver-data:/var/opt/mssql
    networks:
      - ecommerce-network
    healthcheck:
      test: /opt/mssql-tools/bin/sqlcmd -S localhost -U sa -P "YourStrong@Passw0rd" -Q "SELECT 1"
      interval: 10s
      timeout: 5s
      retries: 5

  # Redis (optional)
  redis:
    image: redis:7-alpine
    container_name: ecommerce-redis
    ports:
      - "6379:6379"
    volumes:
      - redis-data:/data
    networks:
      - ecommerce-network
    healthcheck:
      test: ["CMD", "redis-cli", "ping"]
      interval: 10s
      timeout: 5s
      retries: 5

  # ECommerce API
  api:
    build:
      context: ..
      dockerfile: src/ECommerce.Api/Dockerfile
    container_name: ecommerce-api
    environment:
      - ASPNETCORE_ENVIRONMENT=Production
      - ASPNETCORE_URLS=http://+:80
      - ConnectionStrings__DefaultConnection=Server=sqlserver;Database=ECommerceDB;User Id=sa;Password=YourStrong@Passw0rd;TrustServerCertificate=True
      - ConnectionStrings__Redis=redis:6379
      - CacheSettings__UseRedis=true
      - JwtSettings__SecretKey=YourSuperSecretKeyThatIsAtLeast32CharactersLong!
    ports:
      - "5000:80"
    depends_on:
      sqlserver:
        condition: service_healthy
      redis:
        condition: service_healthy
    networks:
      - ecommerce-network
    restart: unless-stopped

volumes:
  sqlserver-data:
  redis-data:

networks:
  ecommerce-network:
    driver: bridge
```

### .dockerignore File

**File: .dockerignore**

```
**/.dockerignore
**/.git
**/.gitignore
**/.vs
**/.vscode
**/bin
**/obj
**/out
**/logs
**/*.md
**/docker-compose*
**/Dockerfile*
```

### Build and Run with Docker

```powershell
# Build the image
docker build -t ecommerce-api:latest -f src/ECommerce.Api/Dockerfile .

# Run with Docker Compose
docker-compose -f docker/docker-compose.yml up -d

# View logs
docker-compose -f docker/docker-compose.yml logs -f api

# Stop containers
docker-compose -f docker/docker-compose.yml down

# Stop and remove volumes
docker-compose -f docker/docker-compose.yml down -v
```

---

## Part 2: Cloud Deployment (Azure) (12 minutes)

### Azure App Service Deployment

**Prerequisites:**
- Azure CLI installed
- Azure subscription

### Deploy to Azure App Service

```powershell
# Login to Azure
az login

# Create resource group
az group create --name rg-ecommerce --location eastus

# Create App Service plan
az appservice plan create `
  --name plan-ecommerce `
  --resource-group rg-ecommerce `
  --sku B1 `
  --is-linux

# Create Web App
az webapp create `
  --resource-group rg-ecommerce `
  --plan plan-ecommerce `
  --name ecommerce-api-yourname `
  --runtime "DOTNETCORE:8.0"

# Create SQL Database
az sql server create `
  --name sql-ecommerce-yourname `
  --resource-group rg-ecommerce `
  --location eastus `
  --admin-user sqladmin `
  --admin-password "YourStrong@Passw0rd"

az sql db create `
  --resource-group rg-ecommerce `
  --server sql-ecommerce-yourname `
  --name ECommerceDB `
  --service-objective S0

# Configure firewall for Azure services
az sql server firewall-rule create `
  --resource-group rg-ecommerce `
  --server sql-ecommerce-yourname `
  --name AllowAzureServices `
  --start-ip-address 0.0.0.0 `
  --end-ip-address 0.0.0.0

# Set connection string
az webapp config connection-string set `
  --resource-group rg-ecommerce `
  --name ecommerce-api-yourname `
  --connection-string-type SQLAzure `
  --settings DefaultConnection="Server=tcp:sql-ecommerce-yourname.database.windows.net,1433;Database=ECommerceDB;User ID=sqladmin;Password=YourStrong@Passw0rd;Encrypt=True;TrustServerCertificate=False;"

# Set application settings
az webapp config appsettings set `
  --resource-group rg-ecommerce `
  --name ecommerce-api-yourname `
  --settings JwtSettings__SecretKey="YourSuperSecretKeyThatIsAtLeast32CharactersLong!"

# Deploy from local Git or GitHub
az webapp deployment source config-local-git `
  --name ecommerce-api-yourname `
  --resource-group rg-ecommerce

# Or deploy from GitHub
az webapp deployment source config `
  --name ecommerce-api-yourname `
  --resource-group rg-ecommerce `
  --repo-url https://github.com/yourusername/ecommerce-api `
  --branch main
```

### Deploy Using Visual Studio

1. Right-click on `ECommerce.Api` project
2. Select **Publish**
3. Choose **Azure**
4. Select **Azure App Service (Windows/Linux)**
5. Sign in to Azure
6. Create new or select existing App Service
7. Click **Publish**

---

## Part 3: CI/CD Pipeline (12 minutes)

### GitHub Actions Workflow

**File: .github/workflows/deploy.yml**

```yaml
name: Deploy to Azure

on:
  push:
    branches: [ main ]
  pull_request:
    branches: [ main ]

jobs:
  build-and-test:
    runs-on: ubuntu-latest

    steps:
    - uses: actions/checkout@v3

    - name: Setup .NET
      uses: actions/setup-dotnet@v3
      with:
        dotnet-version: '8.0.x'

    - name: Restore dependencies
      run: dotnet restore

    - name: Build
      run: dotnet build --no-restore --configuration Release

    - name: Run unit tests
      run: dotnet test tests/ECommerce.UnitTests/ECommerce.UnitTests.csproj --no-build --configuration Release --verbosity normal

    - name: Run integration tests
      run: dotnet test tests/ECommerce.IntegrationTests/ECommerce.IntegrationTests.csproj --no-build --configuration Release --verbosity normal

    - name: Publish
      run: dotnet publish src/ECommerce.Api/ECommerce.Api.csproj -c Release -o ${{env.DOTNET_ROOT}}/publish

    - name: Upload artifact
      uses: actions/upload-artifact@v3
      with:
        name: api-artifact
        path: ${{env.DOTNET_ROOT}}/publish

  deploy:
    runs-on: ubuntu-latest
    needs: build-and-test
    if: github.ref == 'refs/heads/main'

    steps:
    - name: Download artifact
      uses: actions/download-artifact@v3
      with:
        name: api-artifact

    - name: Login to Azure
      uses: azure/login@v1
      with:
        creds: ${{ secrets.AZURE_CREDENTIALS }}

    - name: Deploy to Azure Web App
      uses: azure/webapps-deploy@v2
      with:
        app-name: 'ecommerce-api-yourname'
        package: .

    - name: Run database migrations
      run: |
        # TODO: Add migration script execution
        echo "Running database migrations"
```

### Azure DevOps Pipeline

**File: azure-pipelines.yml**

```yaml
trigger:
- main

pool:
  vmImage: 'ubuntu-latest'

variables:
  buildConfiguration: 'Release'
  azureSubscription: 'YourAzureSubscription'
  webAppName: 'ecommerce-api-yourname'

stages:
- stage: Build
  jobs:
  - job: Build
    steps:
    - task: UseDotNet@2
      inputs:
        version: '8.0.x'

    - task: DotNetCoreCLI@2
      displayName: 'Restore'
      inputs:
        command: 'restore'

    - task: DotNetCoreCLI@2
      displayName: 'Build'
      inputs:
        command: 'build'
        arguments: '--configuration $(buildConfiguration)'

    - task: DotNetCoreCLI@2
      displayName: 'Run Tests'
      inputs:
        command: 'test'
        projects: '**/*Tests/*.csproj'
        arguments: '--configuration $(buildConfiguration)'

    - task: DotNetCoreCLI@2
      displayName: 'Publish'
      inputs:
        command: 'publish'
        publishWebProjects: true
        arguments: '--configuration $(buildConfiguration) --output $(Build.ArtifactStagingDirectory)'

    - task: PublishBuildArtifacts@1
      inputs:
        PathtoPublish: '$(Build.ArtifactStagingDirectory)'
        ArtifactName: 'drop'

- stage: Deploy
  condition: and(succeeded(), eq(variables['Build.SourceBranch'], 'refs/heads/main'))
  jobs:
  - deployment: Deploy
    environment: 'production'
    strategy:
      runOnce:
        deploy:
          steps:
          - task: AzureWebApp@1
            inputs:
              azureSubscription: '$(azureSubscription)'
              appName: '$(webAppName)'
              package: '$(Pipeline.Workspace)/drop/**/*.zip'
```

---

## Part 4: API Documentation (12 minutes)

### Enhanced Swagger Configuration

```csharp
// Program.cs
using Microsoft.OpenApi.Models;
using System.Reflection;

builder.Services.AddSwaggerGen(options =>
{
    options.SwaggerDoc("v1", new OpenApiInfo
    {
        Title = "ECommerce API",
        Version = "v1",
        Description = "A comprehensive E-Commerce API built with ASP.NET Core",
        Contact = new OpenApiContact
        {
            Name = "Your Name",
            Email = "your.email@example.com",
            Url = new Uri("https://yourwebsite.com")
        },
        License = new OpenApiLicense
        {
            Name = "MIT License",
            Url = new Uri("https://opensource.org/licenses/MIT")
        }
    });

    // Include XML comments
    var xmlFile = $"{Assembly.GetExecutingAssembly().GetName().Name}.xml";
    var xmlPath = Path.Combine(AppContext.BaseDirectory, xmlFile);
    if (File.Exists(xmlPath))
    {
        options.IncludeXmlComments(xmlPath);
    }

    // JWT Authentication
    options.AddSecurityDefinition("Bearer", new OpenApiSecurityScheme
    {
        Description = @"JWT Authorization header using the Bearer scheme. 
                      Enter 'Bearer' [space] and then your token in the text input below.
                      Example: 'Bearer 12345abcdef'",
        Name = "Authorization",
        In = ParameterLocation.Header,
        Type = SecuritySchemeType.ApiKey,
        Scheme = "Bearer"
    });

    options.AddSecurityRequirement(new OpenApiSecurityRequirement
    {
        {
            new OpenApiSecurityScheme
            {
                Reference = new OpenApiReference
                {
                    Type = ReferenceType.SecurityScheme,
                    Id = "Bearer"
                }
            },
            Array.Empty<string>()
        }
    });

    // Custom operation filters
    options.OperationFilter<SwaggerDefaultValues>();
});

// Enable XML documentation in project file
// <PropertyGroup>
//   <GenerateDocumentationFile>true</GenerateDocumentationFile>
//   <NoWarn>$(NoWarn);1591</NoWarn>
// </PropertyGroup>
```

### XML Documentation Examples

```csharp
/// <summary>
/// Products management endpoints
/// </summary>
[ApiController]
[Route("api/[controller]")]
[Produces("application/json")]
public class ProductsController : ControllerBase
{
    /// <summary>
    /// Get all products with optional filtering and pagination
    /// </summary>
    /// <param name="query">Search and filter parameters</param>
    /// <returns>Paged list of products</returns>
    /// <response code="200">Returns the list of products</response>
    [HttpGet]
    [ProducesResponseType(typeof(PagedResult<ProductDto>), StatusCodes.Status200OK)]
    public async Task<ActionResult<PagedResult<ProductDto>>> GetProducts(
        [FromQuery] ProductSearchQuery query)
    {
        var result = await _productService.SearchProductsAsync(query);
        return Ok(result);
    }

    /// <summary>
    /// Get a specific product by ID
    /// </summary>
    /// <param name="id">Product ID</param>
    /// <returns>Product details</returns>
    /// <response code="200">Returns the product</response>
    /// <response code="404">Product not found</response>
    [HttpGet("{id}")]
    [ProducesResponseType(typeof(ProductDto), StatusCodes.Status200OK)]
    [ProducesResponseType(StatusCodes.Status404NotFound)]
    public async Task<ActionResult<ProductDto>> GetProduct(int id)
    {
        var product = await _productService.GetByIdAsync(id);
        if (product == null)
            return NotFound();

        return Ok(product);
    }

    /// <summary>
    /// Create a new product (Admin only)
    /// </summary>
    /// <param name="request">Product creation data</param>
    /// <returns>Created product</returns>
    /// <response code="201">Product created successfully</response>
    /// <response code="400">Invalid product data</response>
    /// <response code="401">Unauthorized</response>
    [Authorize(Policy = "Admin")]
    [HttpPost]
    [ProducesResponseType(typeof(ProductDto), StatusCodes.Status201Created)]
    [ProducesResponseType(StatusCodes.Status400BadRequest)]
    [ProducesResponseType(StatusCodes.Status401Unauthorized)]
    public async Task<ActionResult<ProductDto>> CreateProduct(
        [FromBody] CreateProductRequest request)
    {
        try
        {
            var product = await _productService.CreateAsync(request);
            return CreatedAtAction(nameof(GetProduct), new { id = product.Id }, product);
        }
        catch (InvalidOperationException ex)
        {
            return BadRequest(new { message = ex.Message });
        }
    }
}
```

---

## Part 5: Production Readiness Checklist (12 minutes)

### Security Checklist

- [ ] **HTTPS enforced** in production
- [ ] **JWT secrets** stored securely (Azure Key Vault, AWS Secrets Manager)
- [ ] **SQL injection** prevention with parameterized queries
- [ ] **XSS/CSRF protection** implemented
- [ ] **Input validation** on all endpoints
- [ ] **Rate limiting** configured
- [ ] **CORS** properly configured
- [ ] **Security headers** configured (HSTS, CSP, etc.)
- [ ] **Passwords** properly hashed (BCrypt)
- [ ] **API keys** not in source code

### Performance Checklist

- [ ] **Database indexes** on frequently queried columns
- [ ] **Caching** implemented (Memory/Redis)
- [ ] **Connection pooling** configured
- [ ] **Response compression** enabled
- [ ] **Lazy loading** disabled (N+1 queries prevented)
- [ ] **Pagination** on large datasets
- [ ] **Async/await** used throughout
- [ ] **Load testing** completed

### Monitoring & Observability

- [ ] **Application Insights** or equivalent configured
- [ ] **Health checks** implemented
- [ ] **Structured logging** with Serilog
- [ ] **Error tracking** configured
- [ ] **Performance monitoring** set up
- [ ] **Alerts** configured for critical issues

### Documentation

- [ ] **README** with setup instructions
- [ ] **API documentation** (Swagger)
- [ ] **Architecture documentation**
- [ ] **Deployment guide**
- [ ] **Environment variables** documented
- [ ] **Database schema** documented

### Testing

- [ ] **Unit tests** >80% coverage
- [ ] **Integration tests** for critical paths
- [ ] **Load tests** completed
- [ ] **Security testing** done
- [ ] **All tests passing** in CI/CD

### Deployment

- [ ] **CI/CD pipeline** configured
- [ ] **Database migrations** automated
- [ ] **Environment configurations** separated
- [ ] **Rollback strategy** defined
- [ ] **Backup strategy** implemented
- [ ] **Monitoring** post-deployment

### Production Configuration

**appsettings.Production.json:**

```json
{
  "Logging": {
    "LogLevel": {
      "Default": "Warning",
      "Microsoft.AspNetCore": "Warning"
    }
  },
  "AllowedHosts": "yourdomain.com,www.yourdomain.com",
  "ConnectionStrings": {
    "DefaultConnection": "#{ConnectionString}#"
  },
  "JwtSettings": {
    "SecretKey": "#{JwtSecretKey}#",
    "Issuer": "ECommerceAPI",
    "Audience": "ECommerceClient",
    "ExpirationInMinutes": 60,
    "RefreshTokenExpirationInDays": 7
  },
  "CacheSettings": {
    "UseRedis": true,
    "DefaultExpirationMinutes": 10
  }
}
```

---

## Key Takeaways

1. **Docker**: Containerize for consistent deployment
2. **Cloud Deployment**: Use Azure/AWS for scalability
3. **CI/CD**: Automate build, test, and deployment
4. **Documentation**: Comprehensive API docs with Swagger
5. **Monitoring**: Track performance and errors
6. **Security**: Follow best practices
7. **Testing**: Comprehensive test coverage
8. **Production Ready**: Complete checklist before going live

## Congratulations! 🎉

You've completed the 8-week C# and .NET training program! You've built a complete, production-ready E-Commerce API from scratch.

### What You've Accomplished:

- ✅ Mastered C# and OOP principles
- ✅ Built RESTful APIs with ASP.NET Core
- ✅ Implemented Entity Framework Core
- ✅ Created secure authentication with JWT
- ✅ Applied advanced patterns (Repository, UoW, CQRS concepts)
- ✅ Implemented caching, logging, and monitoring
- ✅ Written comprehensive tests
- ✅ Deployed to production with Docker and Azure
- ✅ Built a complete capstone project

### Next Steps:

1. **Enhance the project**: Add more features (wishlists, recommendations, etc.)
2. **Explore microservices**: Break down into smaller services
3. **Learn advanced topics**: gRPC, SignalR, GraphQL
4. **Contribute to open source**: Apply your skills
5. **Build your portfolio**: Showcase your capstone project

**Well done!** 🚀
