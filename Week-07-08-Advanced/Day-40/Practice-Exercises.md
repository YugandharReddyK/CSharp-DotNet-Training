# Day 40: Practice Exercises - Deployment & Final Review

## Exercise 1: Containerization with Docker

### TODO: Create Complete Docker Setup

**File: src/ECommerce.Api/Dockerfile**

Already provided in training session. Make sure to test it!

### TODO: Create .dockerignore

**File: .dockerignore**

```
# Git
.git
.gitignore
.gitattributes

# VS Code
.vscode

# Visual Studio
.vs
*.user
*.userosscache
*.suo

# Build results
[Bb]in/
[Oo]bj/
[Oo]ut/

# Logs
logs/
*.log

# Test Results
TestResults/
[Tt]est[Rr]esult*/

# NuGet
*.nupkg
*.snupkg
**/packages/*

# Docker
docker-compose*.yml
Dockerfile*
.dockerignore

# Documentation
*.md
docs/

# Others
*.swp
*~
.DS_Store
```

### TODO: Test Docker Build

```powershell
# Build the Docker image
docker build -t ecommerce-api:latest -f src/ECommerce.Api/Dockerfile .

# Run the container
docker run -d -p 5000:80 --name ecommerce-api ecommerce-api:latest

# Check logs
docker logs ecommerce-api

# Test the API
curl http://localhost:5000/health

# Stop and remove container
docker stop ecommerce-api
docker rm ecommerce-api
```

### TODO: Test Docker Compose

```powershell
# Start all services
docker-compose -f docker/docker-compose.yml up -d

# Check status
docker-compose -f docker/docker-compose.yml ps

# View logs for all services
docker-compose -f docker/docker-compose.yml logs -f

# View logs for specific service
docker-compose -f docker/docker-compose.yml logs -f api

# Execute commands in container
docker-compose -f docker/docker-compose.yml exec api bash

# Stop all services
docker-compose -f docker/docker-compose.yml down

# Stop and remove volumes (clean slate)
docker-compose -f docker/docker-compose.yml down -v
```

---

## Exercise 2: Azure Deployment

### TODO: Deploy Database to Azure

```powershell
# Login to Azure
az login

# Set subscription (if you have multiple)
az account set --subscription "Your Subscription Name"

# Create resource group
az group create `
  --name rg-ecommerce `
  --location eastus

# Create SQL Server
az sql server create `
  --name sql-ecommerce-[yourname] `
  --resource-group rg-ecommerce `
  --location eastus `
  --admin-user sqladmin `
  --admin-password "YourStrong@Passw0rd123"

# Create database
az sql db create `
  --resource-group rg-ecommerce `
  --server sql-ecommerce-[yourname] `
  --name ECommerceDB `
  --service-objective S0 `
  --backup-storage-redundancy Local

# Configure firewall for your IP
$myIp = (Invoke-WebRequest -Uri "http://ifconfig.me/ip").Content.Trim()
az sql server firewall-rule create `
  --resource-group rg-ecommerce `
  --server sql-ecommerce-[yourname] `
  --name AllowMyIP `
  --start-ip-address $myIp `
  --end-ip-address $myIp

# Allow Azure services
az sql server firewall-rule create `
  --resource-group rg-ecommerce `
  --server sql-ecommerce-[yourname] `
  --name AllowAzureServices `
  --start-ip-address 0.0.0.0 `
  --end-ip-address 0.0.0.0

# Get connection string
az sql db show-connection-string `
  --client ado.net `
  --name ECommerceDB `
  --server sql-ecommerce-[yourname]
```

### TODO: Deploy App Service

```powershell
# Create App Service Plan
az appservice plan create `
  --name plan-ecommerce `
  --resource-group rg-ecommerce `
  --sku B1 `
  --is-linux

# Create Web App
az webapp create `
  --resource-group rg-ecommerce `
  --plan plan-ecommerce `
  --name ecommerce-api-[yourname] `
  --runtime "DOTNETCORE:8.0"

# Configure connection string (replace with your actual values)
az webapp config connection-string set `
  --resource-group rg-ecommerce `
  --name ecommerce-api-[yourname] `
  --connection-string-type SQLAzure `
  --settings DefaultConnection="Server=tcp:sql-ecommerce-[yourname].database.windows.net,1433;Database=ECommerceDB;User ID=sqladmin;Password=YourStrong@Passw0rd123;Encrypt=True;TrustServerCertificate=False;"

# Configure app settings
az webapp config appsettings set `
  --resource-group rg-ecommerce `
  --name ecommerce-api-[yourname] `
  --settings `
    ASPNETCORE_ENVIRONMENT=Production `
    "JwtSettings__SecretKey=YourSuperSecretKeyThatIsAtLeast32CharactersLong!" `
    "JwtSettings__Issuer=ECommerceAPI" `
    "JwtSettings__Audience=ECommerceClient" `
    "JwtSettings__ExpirationInMinutes=60"

# Enable HTTPS only
az webapp update `
  --resource-group rg-ecommerce `
  --name ecommerce-api-[yourname] `
  --https-only true
```

### TODO: Deploy Application

**Option 1: Deploy from Visual Studio**

1. Right-click `ECommerce.Api` project → **Publish**
2. Choose **Azure** → **Azure App Service (Linux)**
3. Sign in to Azure
4. Select your App Service
5. Click **Publish**

**Option 2: Deploy using Azure CLI**

```powershell
# Build and publish locally
dotnet publish src/ECommerce.Api/ECommerce.Api.csproj -c Release -o ./publish

# Create deployment package
Compress-Archive -Path ./publish/* -DestinationPath ./deploy.zip -Force

# Deploy to Azure
az webapp deployment source config-zip `
  --resource-group rg-ecommerce `
  --name ecommerce-api-[yourname] `
  --src ./deploy.zip

# Restart the app
az webapp restart `
  --resource-group rg-ecommerce `
  --name ecommerce-api-[yourname]
```

**Option 3: Deploy from GitHub (CI/CD)**

```powershell
# Configure GitHub deployment
az webapp deployment github-actions add `
  --resource-group rg-ecommerce `
  --name ecommerce-api-[yourname] `
  --repo "yourusername/ecommerce-api" `
  --branch main `
  --login-with-github
```

### TODO: Run Database Migrations

```powershell
# Update connection string in appsettings.json temporarily
# Then run migrations

dotnet ef database update --project src/ECommerce.Api

# Or use SQL script
dotnet ef migrations script --project src/ECommerce.Api --output migration.sql
# Execute migration.sql on Azure SQL Database
```

### TODO: Test Deployed API

```powershell
# Get the URL
$apiUrl = az webapp show `
  --resource-group rg-ecommerce `
  --name ecommerce-api-[yourname] `
  --query defaultHostName `
  --output tsv

# Test health endpoint
curl "https://$apiUrl/health"

# Test API endpoint
curl "https://$apiUrl/api/products"
```

---

## Exercise 3: CI/CD Pipeline Setup

### TODO: Create GitHub Actions Workflow

**File: .github/workflows/main.yml**

```yaml
name: Build, Test, and Deploy

on:
  push:
    branches: [ main, develop ]
  pull_request:
    branches: [ main ]

env:
  AZURE_WEBAPP_NAME: ecommerce-api-yourname
  DOTNET_VERSION: '8.0.x'

jobs:
  build:
    runs-on: ubuntu-latest

    steps:
    - name: Checkout code
      uses: actions/checkout@v3

    - name: Setup .NET
      uses: actions/setup-dotnet@v3
      with:
        dotnet-version: ${{ env.DOTNET_VERSION }}

    - name: Restore dependencies
      run: dotnet restore

    - name: Build
      run: dotnet build --configuration Release --no-restore

    - name: Run Unit Tests
      run: dotnet test tests/ECommerce.UnitTests/ECommerce.UnitTests.csproj --configuration Release --no-build --verbosity normal --logger "trx;LogFileName=unit-tests.trx"

    - name: Run Integration Tests
      run: dotnet test tests/ECommerce.IntegrationTests/ECommerce.IntegrationTests.csproj --configuration Release --no-build --verbosity normal --logger "trx;LogFileName=integration-tests.trx"

    - name: Publish Test Results
      uses: dorny/test-reporter@v1
      if: always()
      with:
        name: Test Results
        path: '**/*.trx'
        reporter: dotnet-trx

    - name: Publish Application
      run: dotnet publish src/ECommerce.Api/ECommerce.Api.csproj -c Release -o ${{env.DOTNET_ROOT}}/publish

    - name: Upload artifact for deployment
      uses: actions/upload-artifact@v3
      with:
        name: api-package
        path: ${{env.DOTNET_ROOT}}/publish

  deploy:
    runs-on: ubuntu-latest
    needs: build
    if: github.ref == 'refs/heads/main' && github.event_name == 'push'
    environment:
      name: 'production'
      url: ${{ steps.deploy-to-webapp.outputs.webapp-url }}

    steps:
    - name: Download artifact
      uses: actions/download-artifact@v3
      with:
        name: api-package

    - name: Deploy to Azure Web App
      id: deploy-to-webapp
      uses: azure/webapps-deploy@v2
      with:
        app-name: ${{ env.AZURE_WEBAPP_NAME }}
        publish-profile: ${{ secrets.AZURE_WEBAPP_PUBLISH_PROFILE }}
        package: .

    - name: Test Deployment
      run: |
        sleep 30
        curl -f https://${{ env.AZURE_WEBAPP_NAME }}.azurewebsites.net/health || exit 1
```

### TODO: Configure GitHub Secrets

1. Go to your GitHub repository
2. Navigate to **Settings** → **Secrets and variables** → **Actions**
3. Add the following secrets:

Get publish profile:
```powershell
az webapp deployment list-publishing-profiles `
  --resource-group rg-ecommerce `
  --name ecommerce-api-[yourname] `
  --xml
```

Add as secret:
- Name: `AZURE_WEBAPP_PUBLISH_PROFILE`
- Value: [paste the XML output]

### TODO: Test CI/CD Pipeline

```powershell
# Make a change and push
git add .
git commit -m "Test CI/CD pipeline"
git push origin main

# Monitor in GitHub Actions
# Go to your repo → Actions tab
```

---

## Exercise 4: Complete Documentation

### TODO: Create Comprehensive README

**File: README.md**

```markdown
# E-Commerce API

A comprehensive RESTful API for e-commerce operations built with ASP.NET Core 8.0.

## Features

- 🔐 JWT Authentication & Authorization
- 📦 Product Management (CRUD)
- 🛒 Shopping Cart
- 📝 Order Management
- ⭐ Product Reviews
- 💳 Payment Processing
- 🚀 Caching (Memory & Redis)
- 📊 Logging with Serilog
- 💪 Health Checks
- 📖 API Documentation (Swagger)
- 🧪 Comprehensive Testing
- 🐳 Docker Support
- ☁️ Azure Deployment Ready

## Tech Stack

- **Framework**: ASP.NET Core 8.0
- **Database**: SQL Server with Entity Framework Core
- **Authentication**: JWT Bearer Tokens
- **Caching**: In-Memory / Redis
- **Logging**: Serilog
- **Testing**: xUnit, Moq, FluentAssertions
- **API Documentation**: Swagger/OpenAPI
- **Containerization**: Docker

## Getting Started

### Prerequisites

- .NET 8.0 SDK
- SQL Server (LocalDB or full version)
- Optional: Docker, Redis

### Installation

1. Clone the repository
```bash
git clone https://github.com/yourusername/ecommerce-api.git
cd ecommerce-api
```

2. Restore packages
```bash
dotnet restore
```

3. Update connection string in `appsettings.Development.json`

4. Run migrations
```bash
cd src/ECommerce.Api
dotnet ef database update
```

5. Run the application
```bash
dotnet run
```

6. Access Swagger UI
```
https://localhost:7000/swagger
```

## Running with Docker

```bash
docker-compose -f docker/docker-compose.yml up -d
```

Access at: http://localhost:5000

## API Endpoints

### Authentication
- `POST /api/auth/register` - Register new user
- `POST /api/auth/login` - Login
- `POST /api/auth/refresh` - Refresh token
- `GET /api/auth/profile` - Get user profile

### Products
- `GET /api/products` - Get all products (with filtering)
- `GET /api/products/{id}` - Get product by ID
- `POST /api/products` - Create product [Admin]
- `PUT /api/products/{id}` - Update product [Admin]
- `DELETE /api/products/{id}` - Delete product [Admin]

### Categories
- `GET /api/categories` - Get all categories
- `GET /api/categories/{id}` - Get category by ID
- `POST /api/categories` - Create category [Admin]
- `PUT /api/categories/{id}` - Update category [Admin]
- `DELETE /api/categories/{id}` - Delete category [Admin]

### Shopping Cart
- `GET /api/cart` - Get user's cart
- `POST /api/cart/items` - Add item to cart
- `PUT /api/cart/items/{id}` - Update cart item
- `DELETE /api/cart/items/{id}` - Remove cart item
- `DELETE /api/cart` - Clear cart

### Health
- `GET /health` - Health check endpoint
- `GET /health/ready` - Readiness check
- `GET /health/live` - Liveness check

## Testing

```bash
# Run all tests
dotnet test

# Run unit tests only
dotnet test tests/ECommerce.UnitTests

# Run integration tests
dotnet test tests/ECommerce.IntegrationTests

# Run with coverage
dotnet test /p:CollectCoverage=true /p:CoverletOutputFormat=opencover
```

## Architecture

```
ECommerceAPI/
├── src/
│   ├── ECommerce.Api/              # Web API (Controllers, Middleware)
│   ├── ECommerce.Application/      # Business Logic (Services, DTOs)
│   ├── ECommerce.Infrastructure/   # Data Access (EF Core, Repositories)
│   └── ECommerce.Core/             # Domain Models, Interfaces
└── tests/
    ├── ECommerce.UnitTests/
    └── ECommerce.IntegrationTests/
```

## Configuration

### Environment Variables

- `ASPNETCORE_ENVIRONMENT` - Development, Staging, Production
- `ConnectionStrings__DefaultConnection` - Database connection string
- `ConnectionStrings__Redis` - Redis connection string
- `JwtSettings__SecretKey` - JWT secret key
- `CacheSettings__UseRedis` - Enable/disable Redis caching

## Deployment

### Azure App Service

See [DEPLOYMENT.md](docs/DEPLOYMENT.md) for detailed instructions.

### Docker

```bash
docker build -t ecommerce-api .
docker run -p 5000:80 ecommerce-api
```

## License

MIT License

## Authors

- Your Name - [GitHub](https://github.com/yourusername)

## Acknowledgments

- Built during HAL-Sperry C# Training Program
- Instructor: [Instructor Name]
```

### TODO: Create Deployment Guide

**File: docs/DEPLOYMENT.md**

```markdown
# Deployment Guide

## Prerequisites

- Azure account
- Azure CLI installed
- .NET 8.0 SDK

## Azure Deployment

### Step 1: Create Azure Resources

```bash
# Resource Group
az group create --name rg-ecommerce --location eastus

# SQL Server
az sql server create \
  --name sql-ecommerce-yourname \
  --resource-group rg-ecommerce \
  --location eastus \
  --admin-user sqladmin \
  --admin-password "YourPassword"

# Database
az sql db create \
  --resource-group rg-ecommerce \
  --server sql-ecommerce-yourname \
  --name ECommerceDB \
  --service-objective S0

# App Service Plan
az appservice plan create \
  --name plan-ecommerce \
  --resource-group rg-ecommerce \
  --sku B1 \
  --is-linux

# Web App
az webapp create \
  --resource-group rg-ecommerce \
  --plan plan-ecommerce \
  --name ecommerce-api-yourname \
  --runtime "DOTNETCORE:8.0"
```

### Step 2: Configure Settings

```bash
# Connection String
az webapp config connection-string set \
  --resource-group rg-ecommerce \
  --name ecommerce-api-yourname \
  --connection-string-type SQLAzure \
  --settings DefaultConnection="[YOUR_CONNECTION_STRING]"

# App Settings
az webapp config appsettings set \
  --resource-group rg-ecommerce \
  --name ecommerce-api-yourname \
  --settings \
    ASPNETCORE_ENVIRONMENT=Production \
    "JwtSettings__SecretKey=[YOUR_SECRET]"
```

### Step 3: Deploy

```bash
dotnet publish -c Release -o ./publish
az webapp deployment source config-zip \
  --resource-group rg-ecommerce \
  --name ecommerce-api-yourname \
  --src ./deploy.zip
```

### Step 4: Verify

```bash
curl https://ecommerce-api-yourname.azurewebsites.net/health
```

## Docker Deployment

```bash
docker build -t ecommerce-api .
docker run -p 5000:80 ecommerce-api
```

## Monitoring

- Application Insights for monitoring
- Health checks at `/health`
- Logs in Azure Portal
```

---

## Exercise 5: Final Testing & Review

### TODO: Complete Testing Checklist

**Security Testing:**
- [ ] Test SQL injection prevention
- [ ] Test XSS prevention
- [ ] Test CSRF protection
- [ ] Test JWT token validation
- [ ] Test authorization policies
- [ ] Test rate limiting
- [ ] Test HTTPS enforcement

**Functional Testing:**
- [ ] Register new user
- [ ] Login and receive JWT token
- [ ] Access protected endpoints with token
- [ ] Create/update/delete products (Admin)
- [ ] Search and filter products
- [ ] Add items to cart
- [ ] Create and manage orders
- [ ] Test all CRUD operations

**Performance Testing:**
- [ ] Run load tests (100+ concurrent users)
- [ ] Check response times (<200ms for cached data)
- [ ] Verify caching working
- [ ] Check database query performance
- [ ] Monitor memory usage

**Integration Testing:**
- [ ] All integration tests passing
- [ ] Database migrations work
- [ ] External services integrated
- [ ] Background services running

### TODO: Code Review Checklist

- [ ] **Code Quality**: Clean, readable, well-structured
- [ ] **SOLID Principles**: Applied throughout
- [ ] **Design Patterns**: Repository, UoW, Decorator patterns used
- [ ] **Error Handling**: Comprehensive exception handling
- [ ] **Validation**: Input validation on all endpoints
- [ ] **Logging**: Appropriate logging at all levels
- [ ] **Comments**: Complex logic documented
- [ ] **Tests**: >80% code coverage
- [ ] **Security**: No hardcoded secrets
- [ ] **Performance**: No N+1 queries, proper indexing

### TODO: Documentation Review

- [ ] README complete
- [ ] API documentation (Swagger)
- [ ] Deployment guide
- [ ] Environment setup instructions
- [ ] Architecture diagram
- [ ] Database schema documented

---

## Final Submission Checklist

### Code Repository
- [ ] All code committed to Git
- [ ] `.gitignore` properly configured
- [ ] README.md complete
- [ ] DEPLOYMENT.md created
- [ ] License file added

### Application
- [ ] Builds successfully
- [ ] All tests passing
- [ ] No compiler warnings
- [ ] Docker image builds
- [ ] Runs in Docker container

### Deployment
- [ ] Deployed to Azure (or equivalent)
- [ ] Database migrations applied
- [ ] Environment variables configured
- [ ] HTTPS enabled
- [ ] Health checks responding

### Documentation
- [ ] API documented with Swagger
- [ ] README comprehensive
- [ ] Deployment guide complete
- [ ] Architecture documented

### Testing
- [ ] Unit tests >80% coverage
- [ ] Integration tests passing
- [ ] Load tests completed
- [ ] Manual testing done

---

## Congratulations! 🎉

You've completed the E-Commerce API capstone project!

### What You've Built:

✅ Complete REST API with 20+ endpoints  
✅ JWT authentication & authorization  
✅ Entity Framework Core with SQL Server  
✅ Caching (Memory & Redis)  
✅ Comprehensive logging (Serilog)  
✅ Health checks & monitoring  
✅ Unit & integration tests  
✅ Docker containerization  
✅ Azure cloud deployment  
✅ CI/CD pipeline  
✅ Complete API documentation  

### Portfolio Showcase:

This project demonstrates:
- Full-stack .NET development
- Clean architecture principles
- RESTful API design
- Database design & optimization
- Security best practices
- Testing & quality assurance
- DevOps & cloud deployment
- Production-ready code

### Share Your Success:

1. **GitHub**: Push to public repository
2. **LinkedIn**: Share your accomplishment
3. **Portfolio**: Add to your developer portfolio
4. **Resume**: List as a major project

### Next Steps:

1. **Enhance**: Add more features (wishlists, notifications)
2. **Scale**: Convert to microservices architecture
3. **Learn**: Explore gRPC, SignalR, GraphQL
4. **Contribute**: Join open-source projects
5. **Build**: Start your next project!

**You did it! Well done!** 🚀

---

## Resources

- [ASP.NET Core Documentation](https://docs.microsoft.com/en-us/aspnet/core/)
- [Entity Framework Core](https://docs.microsoft.com/en-us/ef/core/)
- [Azure Documentation](https://docs.microsoft.com/en-us/azure/)
- [Docker Documentation](https://docs.docker.com/)
- [Clean Architecture](https://blog.cleancoder.com/uncle-bob/2012/08/13/the-clean-architecture.html)
