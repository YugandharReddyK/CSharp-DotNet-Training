# Day 16: Practice Exercises

## Exercise 1: Build a Simple Products API (90 minutes)

### Task
Create a complete products API with in-memory storage.

### Requirements
```csharp
/*
1. Product model: Id, Name, Description, Price, Category, Stock
2. Controller with all CRUD operations
3. Input validation
4. Proper HTTP status codes
5. Search by name
6. Filter by category
*/
```

### Create Project
```bash
dotnet new webapi -n ProductsAPI
cd ProductsAPI
dotnet run
```

### Models/Product.cs
```csharp
namespace ProductsAPI.Models
{
    public class Product
    {
        public int Id { get; set; }
        public string Name { get; set; } = string.Empty;
        public string Description { get; set; } = string.Empty;
        public decimal Price { get; set; }
        public string Category { get; set; } = string.Empty;
        public int Stock { get; set; }
    }
    
    public class CreateProductDto
    {
        public required string Name { get; set; }
        public string Description { get; set; } = string.Empty;
        public decimal Price { get; set; }
        public required string Category { get; set; }
        public int Stock { get; set; }
    }
    
    public class UpdateProductDto
    {
        public string? Name { get; set; }
        public string? Description { get; set; }
        public decimal? Price { get; set; }
        public string? Category { get; set; }
        public int? Stock { get; set; }
    }
}
```

### Controllers/ProductsController.cs
```csharp
using Microsoft.AspNetCore.Mvc;
using ProductsAPI.Models;

namespace ProductsAPI.Controllers
{
    [ApiController]
    [Route("api/[controller]")]
    public class ProductsController : ControllerBase
    {
        private static List<Product> products = new()
        {
            new Product { Id = 1, Name = "Laptop", Description = "High-performance laptop", Price = 999.99m, Category = "Electronics", Stock = 10 },
            new Product { Id = 2, Name = "Mouse", Description = "Wireless mouse", Price = 25.50m, Category = "Electronics", Stock = 50 },
            new Product { Id = 3, Name = "Desk", Description = "Wooden desk", Price = 299.99m, Category = "Furniture", Stock = 15 }
        };
        
        private static int nextId = 4;
        
        // GET api/products
        [HttpGet]
        public ActionResult<IEnumerable<Product>> GetAll([FromQuery] string? category)
        {
            if (!string.IsNullOrEmpty(category))
            {
                var filtered = products.Where(p => 
                    p.Category.Equals(category, StringComparison.OrdinalIgnoreCase));
                return Ok(filtered);
            }
            
            return Ok(products);
        }
        
        // TODO: GET api/products/5
        [HttpGet("{id}")]
        public ActionResult<Product> GetById(int id)
        {
            // Find product by id
            // Return 404 if not found
            return Ok();
        }
        
        // TODO: GET api/products/search?name=laptop
        [HttpGet("search")]
        public ActionResult<IEnumerable<Product>> Search([FromQuery] string name)
        {
            // Search products by name (partial match, case-insensitive)
            return Ok();
        }
        
        // TODO: POST api/products
        [HttpPost]
        public ActionResult<Product> Create([FromBody] CreateProductDto dto)
        {
            // Validate input
            // Create new product
            // Return 201 Created with location header
            return Ok();
        }
        
        // TODO: PUT api/products/5
        [HttpPut("{id}")]
        public ActionResult Update(int id, [FromBody] UpdateProductDto dto)
        {
            // Find product
            // Update non-null fields
            // Return 204 No Content
            return Ok();
        }
        
        // TODO: DELETE api/products/5
        [HttpDelete("{id}")]
        public ActionResult Delete(int id)
        {
            // Find and remove product
            // Return 204 No Content or 404
            return Ok();
        }
        
        // TODO: PATCH api/products/5/stock
        [HttpPatch("{id}/stock")]
        public ActionResult UpdateStock(int id, [FromBody] int quantity)
        {
            // Update stock quantity
            // Validate quantity is not negative
            return Ok();
        }
    }
}
```

### Test with Swagger
1. Run the API: `dotnet run`
2. Open: https://localhost:5001/swagger
3. Test all endpoints

---

## Exercise 2: Todo API with Status Management (90 minutes)

### Task
Build a Todo API with status tracking and filtering.

### Requirements
```csharp
/*
1. Todo model: Id, Title, Description, DueDate, Status, Priority
2. Status enum: Pending, InProgress, Completed
3. Priority enum: Low, Medium, High
4. Filter by status and priority
5. Mark as complete endpoint
6. Get overdue todos
*/
```

### Models/Todo.cs
```csharp
namespace TodoAPI.Models
{
    public enum TodoStatus
    {
        Pending,
        InProgress,
        Completed
    }
    
    public enum Priority
    {
        Low,
        Medium,
        High
    }
    
    public class Todo
    {
        public int Id { get; set; }
        public string Title { get; set; } = string.Empty;
        public string Description { get; set; } = string.Empty;
        public DateTime? DueDate { get; set; }
        public TodoStatus Status { get; set; } = TodoStatus.Pending;
        public Priority Priority { get; set; } = Priority.Medium;
        public DateTime CreatedAt { get; set; } = DateTime.Now;
        public DateTime? CompletedAt { get; set; }
    }
    
    public class CreateTodoDto
    {
        public required string Title { get; set; }
        public string Description { get; set; } = string.Empty;
        public DateTime? DueDate { get; set; }
        public Priority Priority { get; set; } = Priority.Medium;
    }
}
```

### Implementation Tasks
```csharp
// TODO: Implement these endpoints

// GET api/todos
// Get all todos with optional filters

// GET api/todos/{id}
// Get single todo

// GET api/todos/overdue
// Get todos past due date

// GET api/todos/status/{status}
// Get todos by status

// POST api/todos
// Create new todo

// PUT api/todos/{id}
// Update todo

// PATCH api/todos/{id}/status
// Update status

// POST api/todos/{id}/complete
// Mark as completed (sets status and completedAt)

// DELETE api/todos/{id}
// Delete todo
```

---

## Exercise 3: Books API with Categories (120 minutes)

### Task
Create a books management API with category relationships.

### Requirements
```csharp
/*
Models:
1. Book: Id, Title, Author, ISBN, PublishedDate, CategoryId, Category
2. Category: Id, Name, Description

Endpoints:
- CRUD for books
- CRUD for categories
- Get books by category
- Get books by author
- Search books
*/
```

### Starter Code
```csharp
// Models/Category.cs
public class Category
{
    public int Id { get; set; }
    public string Name { get; set; } = string.Empty;
    public string Description { get; set; } = string.Empty;
}

// Models/Book.cs
public class Book
{
    public int Id { get; set; }
    public string Title { get; set; } = string.Empty;
    public string Author { get; set; } = string.Empty;
    public string ISBN { get; set; } = string.Empty;
    public DateTime PublishedDate { get; set; }
    public int CategoryId { get; set; }
    public string CategoryName { get; set; } = string.Empty;
}

// TODO: Implement both controllers
// Controllers/CategoriesController.cs
// Controllers/BooksController.cs
```

---

## Exercise 4: Route Parameters and Constraints (60 minutes)

### Task
Practice different routing scenarios.

### Requirements
```csharp
/*
Create a UserController with various route patterns:
1. GET api/users/{id:int} - Get by ID (integer only)
2. GET api/users/{username:alpha} - Get by username (letters only)
3. GET api/users/{id:int:min(1)} - ID must be >= 1
4. GET api/users/born/{year:int:range(1900,2024)} - Birth year
5. GET api/users/{country:alpha:length(2)}/cities - Country code
*/
```

### Implementation
```csharp
[ApiController]
[Route("api/[controller]")]
public class UsersController : ControllerBase
{
    [HttpGet("{id:int}")]
    public ActionResult GetById(int id)
    {
        return Ok(new { id, message = "Get by ID" });
    }
    
    // TODO: Implement other route constraints
    
    [HttpGet("{username:alpha}")]
    public ActionResult GetByUsername(string username)
    {
        // Only accepts letters
        return Ok();
    }
    
    [HttpGet("{id:int:min(1)}")]
    public ActionResult GetValidId(int id)
    {
        // ID must be at least 1
        return Ok();
    }
    
    // Test these routes:
    // /api/users/123          -> GetById
    // /api/users/john         -> GetByUsername
    // /api/users/john123      -> No match (has numbers)
}
```

---

## Exercise 5: Status Codes Practice (45 minutes)

### Task
Create an API that demonstrates all common HTTP status codes.

### Requirements
```csharp
/*
Endpoints that return different status codes:
- 200 OK
- 201 Created
- 204 No Content
- 400 Bad Request
- 401 Unauthorized
- 403 Forbidden
- 404 Not Found
- 409 Conflict
- 500 Internal Server Error
*/
```

### Template
```csharp
[ApiController]
[Route("api/[controller]")]
public class StatusCodesController : ControllerBase
{
    [HttpGet("ok")]
    public ActionResult GetOk()
    {
        return Ok(new { message = "200 OK" });
    }
    
    [HttpPost("created")]
    public ActionResult PostCreated()
    {
        return Created("/api/resource/1", new { id = 1, name = "New Resource" });
    }
    
    [HttpDelete("no-content")]
    public ActionResult DeleteNoContent()
    {
        return NoContent();  // 204
    }
    
    [HttpGet("bad-request")]
    public ActionResult GetBadRequest()
    {
        return BadRequest(new { error = "Invalid input" });
    }
    
    // TODO: Implement other status codes
    
    [HttpGet("not-found/{id}")]
    public ActionResult GetNotFound(int id)
    {
        // Simulate resource not found
        return NotFound(new { error = $"Resource {id} not found" });
    }
    
    [HttpPost("conflict")]
    public ActionResult PostConflict()
    {
        // Simulate conflict (e.g., duplicate email)
        return Conflict(new { error = "Resource already exists" });
    }
}
```

---

## Challenge Exercise 6: E-Commerce API (180 minutes)

### Task
Build a mini e-commerce API with multiple related resources.

### Requirements
```csharp
/*
Models:
1. Product (Id, Name, Price, Stock)
2. Order (Id, CustomerId, OrderDate, Status, Total)
3. OrderItem (OrderId, ProductId, Quantity, Price)

Endpoints:
- Products CRUD
- Create order (validates stock, calculates total)
- Get order with items
- Update order status
- Get customer orders
- Cancel order (restores stock)

Business Rules:
- Check stock before creating order
- Decrease stock when order is created
- Restore stock if order is cancelled
- Calculate order total automatically
*/
```

### Expected Workflow
```
POST /api/products -> Create products
POST /api/orders -> Create order (decreases stock)
GET /api/orders/1 -> Get order with items
PATCH /api/orders/1/status -> Update status
DELETE /api/orders/1 -> Cancel (restores stock)
```

---

## Self-Study

### Topics to Research
1. **Content negotiation** - XML vs JSON
2. **API versioning** - Different strategies
3. **Response compression** - Gzip
4. **CORS** - Cross-origin requests

### Test Your API
Use Postman or cURL:
```bash
# GET request
curl https://localhost:5001/api/products

# POST request
curl -X POST https://localhost:5001/api/products \
  -H "Content-Type: application/json" \
  -d '{"name":"Laptop","price":999.99}'

# PUT request
curl -X PUT https://localhost:5001/api/products/1 \
  -H "Content-Type: application/json" \
  -d '{"name":"Updated Laptop","price":899.99}'

# DELETE request
curl -X DELETE https://localhost:5001/api/products/1
```

---

**Tomorrow**: Advanced routing, model binding, and action filters
