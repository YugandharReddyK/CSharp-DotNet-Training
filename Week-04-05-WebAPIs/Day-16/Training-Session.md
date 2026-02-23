# Day 16: ASP.NET Core Web API Fundamentals

## Training Session (1 hour)

### Session Objectives
- Understand ASP.NET Core Web API architecture
- Create your first Web API project
- Learn project structure and key files
- Understand controllers and routing basics
- Master HTTP verbs and status codes
- Return data as JSON

---

## Part 1: What is ASP.NET Core Web API? (10 minutes)

### Web API Overview

**Web API** = RESTful service that responds to HTTP requests with data (usually JSON)

```
Client (Browser/Mobile/Postman)
    ↓ HTTP Request (GET /api/products/1)
ASP.NET Core Web API
    ↓ Process request
    ↓ Query database
    ↓ HTTP Response (JSON: {"id": 1, "name": "Laptop"})
Client
```

### Why ASP.NET Core?
- **Cross-platform**: Windows, Linux, macOS
- **High performance**: One of the fastest web frameworks
- **Modern**: Built-in DI, middleware, async by default
- **Flexible**: Minimal APIs or MVC-style controllers

### REST Principles
- **Resources**: Products, Users, Orders (nouns, not verbs)
- **HTTP Methods**: GET, POST, PUT, DELETE
- **Stateless**: Each request is independent
- **JSON**: Standard data format

---

## Part 2: Creating Your First Web API (15 minutes)

### Create Project

```bash
# Create new Web API project
dotnet new webapi -n MyFirstApi
cd MyFirstApi

# Run the project
dotnet run

# Test in browser
# Navigate to: https://localhost:5001/swagger
```

### Project Structure

```
MyFirstApi/
├── Controllers/           # API controllers
│   └── WeatherForecastController.cs
├── Properties/
│   └── launchSettings.json  # Dev server settings
├── appsettings.json      # Configuration
├── appsettings.Development.json
├── Program.cs            # Application entry point & config
├── MyFirstApi.csproj     # Project file
└── WeatherForecast.cs    # Model/DTO
```

### Program.cs (.NET 8)

**This is where everything starts!**

```csharp
var builder = WebApplication.CreateBuilder(args);

// ADD SERVICES to the container
builder.Services.AddControllers();  // MVC controllers
builder.Services.AddEndpointsApiExplorer();  // For Swagger
builder.Services.AddSwaggerGen();  // API documentation

var app = builder.Build();

// CONFIGURE HTTP request pipeline (middleware)
if (app.Environment.IsDevelopment())
{
    app.UseSwagger();       // Swagger JSON endpoint
    app.UseSwaggerUI();     // Swagger UI
}

app.UseHttpsRedirection();  // Redirect HTTP to HTTPS
app.UseAuthorization();     // Authorization middleware
app.MapControllers();       // Map controller routes

app.Run();  // Start the web server
```

**Key Concepts:**
- **builder**: Configure services (DI container)
- **app**: Configure middleware pipeline
- **Middleware**: Components that process HTTP requests/responses

---

## Part 3: Controllers and Routing (20 minutes)

### Controller Basics

```csharp
using Microsoft.AspNetCore.Mvc;

namespace MyFirstApi.Controllers
{
    [ApiController]  // Enables API-specific behaviors
    [Route("api/[controller]")]  // Route template
    public class ProductsController : ControllerBase
    {
        // GET api/products
        [HttpGet]
        public ActionResult<IEnumerable<string>> Get()
        {
            return new string[] { "Product1", "Product2" };
        }
        
        // GET api/products/5
        [HttpGet("{id}")]
        public ActionResult<string> Get(int id)
        {
            return $"Product {id}";
        }
        
        // POST api/products
        [HttpPost]
        public ActionResult Post([FromBody] string value)
        {
            // Create product
            return CreatedAtAction(nameof(Get), new { id = 1 }, value);
        }
        
        // PUT api/products/5
        [HttpPut("{id}")]
        public ActionResult Put(int id, [FromBody] string value)
        {
            // Update product
            return NoContent();  // 204 No Content
        }
        
        // DELETE api/products/5
        [HttpDelete("{id}")]
        public ActionResult Delete(int id)
        {
            // Delete product
            return NoContent();
        }
    }
}
```

### Routing

```csharp
// ATTRIBUTE ROUTING (preferred for APIs)

[Route("api/products")]  // Base route
public class ProductsController : ControllerBase
{
    [HttpGet]  // GET api/products
    public ActionResult GetAll() { }
    
    [HttpGet("{id}")]  // GET api/products/5
    public ActionResult GetById(int id) { }
    
    [HttpGet("search")]  // GET api/products/search
    public ActionResult Search() { }
    
    [HttpGet("{id}/reviews")]  // GET api/products/5/reviews
    public ActionResult GetReviews(int id) { }
}

// ROUTE TEMPLATES
[Route("api/[controller]")]  // Uses controller name
// ProductsController → api/products

[Route("api/v1/[controller]")]  // API versioning
// ProductsController → api/v1/products

[Route("api/products/{id:int}")]  // Route constraint (id must be int)
```

---

## Part 4: HTTP Methods & Status Codes (15 minutes)

### HTTP Methods (Verbs)

| Method | Purpose | Example | Idempotent? |
|--------|---------|---------|-------------|
| GET | Retrieve data | Get product list | Yes |
| POST | Create new resource | Create product | No |
| PUT | Update entire resource | Replace product | Yes |
| PATCH | Partial update | Update product name | No |
| DELETE | Remove resource | Delete product | Yes |

**Idempotent**: Same request can be made multiple times with same result

### Common Status Codes

```csharp
// 2xx - SUCCESS
return Ok(data);                    // 200 OK
return Created($"api/products/{id}", product);  // 201 Created
return CreatedAtAction(nameof(Get), new { id }, product);
return NoContent();                 // 204 No Content (delete, update)

// 3xx - REDIRECTION
return Redirect("/api/products");   // 302 Found

// 4xx - CLIENT ERROR
return BadRequest("Invalid data");  // 400 Bad Request
return Unauthorized();              // 401 Unauthorized
return Forbidden();                 // 403 Forbidden
return NotFound();                  // 404 Not Found
return Conflict("Already exists");  // 409 Conflict

// 5xx - SERVER ERROR
return StatusCode(500, "Server error");  // 500 Internal Server Error
```

### ActionResult Return Types

```csharp
// ActionResult<T> - Strongly typed with automatic serialization
[HttpGet("{id}")]
public ActionResult<Product> Get(int id)
{
    var product = GetProductById(id);
    
    if (product == null)
        return NotFound();  // Returns 404
    
    return product;  // Returns 200 with JSON
}

// IActionResult - When return type varies
[HttpGet("{id}")]
public IActionResult Get(int id)
{
    if (id <= 0)
        return BadRequest("Invalid ID");
    
    var product = GetProductById(id);
    
    if (product == null)
        return NotFound();
    
    return Ok(product);
}

// Specific type (less flexible)
[HttpGet]
public List<Product> GetAll()
{
    return GetProducts();  // Always 200 OK with list
}
```

---

## Complete Example: Products API

```csharp
using Microsoft.AspNetCore.Mvc;

namespace MyFirstApi.Controllers
{
    public class Product
    {
        public int Id { get; set; }
        public string Name { get; set; } = "";
        public decimal Price { get; set; }
    }
    
    [ApiController]
    [Route("api/[controller]")]
    public class ProductsController : ControllerBase
    {
        // In-memory data (we'll use database later)
        private static List<Product> products = new()
        {
            new Product { Id = 1, Name = "Laptop", Price = 999.99m },
            new Product { Id = 2, Name = "Mouse", Price = 25.50m },
        };
        
        // GET api/products
        [HttpGet]
        public ActionResult<IEnumerable<Product>> GetAll()
        {
            return Ok(products);
        }
        
        // GET api/products/1
        [HttpGet("{id}")]
        public ActionResult<Product> GetById(int id)
        {
            var product = products.FirstOrDefault(p => p.Id == id);
            
            if (product == null)
                return NotFound($"Product {id} not found");
            
            return Ok(product);
        }
        
        // POST api/products
        [HttpPost]
        public ActionResult<Product> Create([FromBody] Product product)
        {
            product.Id = products.Max(p => p.Id) + 1;
            products.Add(product);
            
            return CreatedAtAction(
                nameof(GetById),
                new { id = product.Id },
                product
            );
        }
        
        // PUT api/products/1
        [HttpPut("{id}")]
        public ActionResult Update(int id, [FromBody] Product updatedProduct)
        {
            var product = products.FirstOrDefault(p => p.Id == id);
            
            if (product == null)
                return NotFound();
            
            product.Name = updatedProduct.Name;
            product.Price = updatedProduct.Price;
            
            return NoContent();
        }
        
        // DELETE api/products/1
        [HttpDelete("{id}")]
        public ActionResult Delete(int id)
        {
            var product = products.FirstOrDefault(p => p.Id == id);
            
            if (product == null)
                return NotFound();
            
            products.Remove(product);
            
            return NoContent();
        }
    }
}
```

---

## Testing with Swagger

1. Run the API: `dotnet run`
2. Open browser: `https://localhost:5001/swagger`
3. Try operations:
   - GET /api/products - Get all
   - GET /api/products/1 - Get by ID
   - POST /api/products - Create new
   - PUT /api/products/1 - Update
   - DELETE /api/products/1 - Delete

---

## Key Takeaways

1. **Program.cs** configures services and middleware
2. **Controllers** handle HTTP requests, inherit from ControllerBase
3. **[ApiController]** enables automatic model validation and binding
4. **ActionResult<T>** for strongly-typed responses
5. **HTTP verbs** map to CRUD operations
6. **Status codes** communicate result (200, 201, 404, etc.)
7. **Swagger** provides interactive API documentation

---

## Common Patterns

```csharp
// Model binding
[HttpPost]
public ActionResult Create([FromBody] Product product)  // From request body
{ }

[HttpGet]
public ActionResult Search([FromQuery] string name)  // From query string
{ }

[HttpGet("{id}")]
public ActionResult Get([FromRoute] int id)  // From URL path
{ }

// Multiple status codes
[HttpGet("{id}")]
[ProducesResponseType(200)]
[ProducesResponseType(404)]
public ActionResult<Product> Get(int id) { }
```

---

## Next Session Preview
Tomorrow: Advanced routing, route constraints, and action results
