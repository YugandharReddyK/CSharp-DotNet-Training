# Day 17: Advanced Routing & Model Binding

## Training Session (1 hour)

### Session Objectives
- Master advanced routing patterns
- Understand attribute routing in depth
- Work with route constraints
- Master model binding from multiple sources
- Handle complex binding scenarios

---

## Part 1: Advanced Routing (15 minutes)

### Route Constraints

```csharp
[ApiController]
[Route("api/[controller]")]
public class ProductsController : ControllerBase
{
    // Integer constraint
    [HttpGet("{id:int}")]
    public IActionResult GetById(int id)
    {
        return Ok($"Product {id}");
    }
    
    // String/alpha constraint
    [HttpGet("{code:alpha}")]
    public IActionResult GetByCode(string code)
    {
        return Ok($"Product code: {code}");
    }
    
    // Length constraint
    [HttpGet("{code:length(5)}")]
    public IActionResult GetByExactCode(string code)
    {
        return Ok($"5-character code: {code}");
    }
    
    // Range constraint
    [HttpGet("page/{page:int:min(1):max(1000)}")]
    public IActionResult GetPage(int page)
    {
        return Ok($"Page {page}");
    }
    
    // Regex constraint
    [HttpGet("sku/{sku:regex(^[A-Z]{{2}}\\d{{4}}$)}")]
    public IActionResult GetBySku(string sku)
    {
        // Matches: AB1234
        return Ok($"SKU: {sku}");
    }
    
    // GUID constraint
    [HttpGet("order/{orderId:guid}")]
    public IActionResult GetOrder(Guid orderId)
    {
        return Ok($"Order: {orderId}");
    }
    
    // DateTime constraint
    [HttpGet("reports/{date:datetime}")]
    public IActionResult GetReport(DateTime date)
    {
        return Ok($"Report for: {date:yyyy-MM-dd}");
    }
}
```

### Common Route Constraints

| Constraint | Example | Matches |
|------------|---------|---------|
| `int` | `{id:int}` | 123, -456 |
| `long` | `{id:long}` | 123456789 |
| `decimal` | `{price:decimal}` | 19.99 |
| `alpha` | `{code:alpha}` | abc, XYZ |
| `length(n)` | `{code:length(5)}` | Exactly 5 chars |
| `minlength(n)` | `{name:minlength(3)}` | At least 3 chars |
| `maxlength(n)` | `{name:maxlength(50)}` | Max 50 chars |
| `min(n)` | `{age:min(18)}` | 18 or greater |
| `max(n)` | `{age:max(100)}` | 100 or less |
| `range(min,max)` | `{age:range(18,65)}` | Between 18 and 65 |
| `regex(expr)` | `{ssn:regex(^\\d{{3}}-\\d{{2}}-\\d{{4}}$)}` | 123-45-6789 |
| `guid` | `{id:guid}` | UUID format |
| `bool` | `{active:bool}` | true, false |

### Custom Route Constraints

```csharp
public class WeekdayConstraint : IRouteConstraint
{
    public bool Match(
        HttpContext? httpContext,
        IRouter? route,
        string routeKey,
        RouteValueDictionary values,
        RouteDirection routeDirection)
    {
        if (values.TryGetValue(routeKey, out var value))
        {
            var day = value?.ToString();
            return day is "monday" or "tuesday" or "wednesday" 
                or "thursday" or "friday";
        }
        return false;
    }
}

// Register in Program.cs
builder.Services.Configure<RouteOptions>(options =>
{
    options.ConstraintMap.Add("weekday", typeof(WeekdayConstraint));
});

// Usage
[HttpGet("schedule/{day:weekday}")]
public IActionResult GetSchedule(string day)
{
    return Ok($"Schedule for {day}");
}
```

### Route Ordering

```csharp
[ApiController]
[Route("api/products")]
public class ProductsController : ControllerBase
{
    // Order matters! More specific routes first
    
    [HttpGet("featured")]  // Matches: /api/products/featured
    [Route(Order = 1)]
    public IActionResult GetFeatured()
    {
        return Ok("Featured products");
    }
    
    [HttpGet("new")]       // Matches: /api/products/new
    [Route(Order = 1)]
    public IActionResult GetNew()
    {
        return Ok("New products");
    }
    
    [HttpGet("{id:int}")]  // Matches: /api/products/123
    [Route(Order = 2)]
    public IActionResult GetById(int id)
    {
        return Ok($"Product {id}");
    }
    
    [HttpGet("{*path}")]   // Catch-all (lowest priority)
    [Route(Order = 3)]
    public IActionResult GetByPath(string path)
    {
        return Ok($"Path: {path}");
    }
}
```

---

## Part 2: Model Binding Sources (15 minutes)

### Binding from Different Sources

```csharp
[ApiController]
[Route("api/[controller]")]
public class OrdersController : ControllerBase
{
    // [FromRoute] - URL segments
    [HttpGet("{id}")]
    public IActionResult Get([FromRoute] int id)
    {
        return Ok($"Order {id}");
    }
    
    // [FromQuery] - Query string
    [HttpGet]
    public IActionResult Search(
        [FromQuery] string? term,
        [FromQuery] int page = 1,
        [FromQuery] int pageSize = 10)
    {
        return Ok(new { term, page, pageSize });
    }
    
    // [FromBody] - Request body (JSON)
    [HttpPost]
    public IActionResult Create([FromBody] CreateOrderRequest request)
    {
        return CreatedAtAction(nameof(Get), new { id = 1 }, request);
    }
    
    // [FromHeader] - HTTP headers
    [HttpGet("validate")]
    public IActionResult Validate(
        [FromHeader(Name = "X-API-Key")] string apiKey,
        [FromHeader(Name = "X-Request-ID")] string? requestId)
    {
        return Ok(new { apiKey, requestId });
    }
    
    // [FromForm] - Form data
    [HttpPost("upload")]
    public IActionResult Upload(
        [FromForm] string title,
        [FromForm] IFormFile file)
    {
        return Ok(new { title, fileName = file.FileName });
    }
    
    // [FromServices] - Dependency injection
    [HttpGet("config")]
    public IActionResult GetConfig(
        [FromServices] IConfiguration config)
    {
        return Ok(config["AppSettings:Version"]);
    }
    
    // Multiple sources
    [HttpPut("{id}")]
    public IActionResult Update(
        [FromRoute] int id,
        [FromBody] UpdateOrderRequest request,
        [FromHeader(Name = "If-Match")] string? etag)
    {
        return Ok(new { id, request, etag });
    }
}
```

### Complex Model Binding

```csharp
// Binding complex objects from query string
public class ProductFilter
{
    public string? Category { get; set; }
    public decimal? MinPrice { get; set; }
    public decimal? MaxPrice { get; set; }
    public List<string>? Tags { get; set; }
    public SortOptions? Sort { get; set; }
}

public class SortOptions
{
    public string Field { get; set; } = "Name";
    public string Direction { get; set; } = "asc";
}

[HttpGet]
public IActionResult Search([FromQuery] ProductFilter filter)
{
    // URL: /api/products?category=electronics&minPrice=100&maxPrice=500
    //      &tags=new&tags=featured&sort.field=price&sort.direction=desc
    
    return Ok(filter);
}
```

### Custom Model Binding

```csharp
// Custom binder for comma-separated values
public class CommaSeparatedModelBinder : IModelBinder
{
    public Task BindModelAsync(ModelBindingContext bindingContext)
    {
        var value = bindingContext.ValueProvider
            .GetValue(bindingContext.ModelName).FirstValue;
        
        if (string.IsNullOrEmpty(value))
        {
            return Task.CompletedTask;
        }
        
        var elementType = bindingContext.ModelType.GetElementType() 
            ?? bindingContext.ModelType.GenericTypeArguments[0];
        
        var converter = TypeDescriptor.GetConverter(elementType);
        var values = value.Split(',', StringSplitOptions.RemoveEmptyEntries)
            .Select(x => converter.ConvertFromString(x.Trim()))
            .ToArray();
        
        var typedValues = Array.CreateInstance(elementType, values.Length);
        values.CopyTo(typedValues, 0);
        
        bindingContext.Result = ModelBindingResult.Success(typedValues);
        return Task.CompletedTask;
    }
}

// Binder provider
public class CommaSeparatedModelBinderProvider : IModelBinderProvider
{
    public IModelBinder? GetBinder(ModelBinderProviderContext context)
    {
        if (context.Metadata.ModelType.IsArray ||
            (context.Metadata.ModelType.IsGenericType &&
             context.Metadata.ModelType.GetGenericTypeDefinition() == typeof(List<>)))
        {
            return new CommaSeparatedModelBinder();
        }
        
        return null;
    }
}

// Register in Program.cs
builder.Services.AddControllers(options =>
{
    options.ModelBinderProviders.Insert(0, new CommaSeparatedModelBinderProvider());
});

// Usage
[HttpGet]
public IActionResult GetByIds([ModelBinder(typeof(CommaSeparatedModelBinder))] int[] ids)
{
    // URL: /api/products?ids=1,2,3,4,5
    return Ok(ids);
}
```

---

## Part 3: File Upload Handling (12 minutes)

### Single File Upload

```csharp
[HttpPost("upload")]
public async Task<IActionResult> UploadFile(IFormFile file)
{
    if (file == null || file.Length == 0)
    {
        return BadRequest("No file provided");
    }
    
    // Validate file type
    var allowedExtensions = new[] { ".jpg", ".png", ".pdf" };
    var extension = Path.GetExtension(file.FileName).ToLowerInvariant();
    
    if (!allowedExtensions.Contains(extension))
    {
        return BadRequest("Invalid file type");
    }
    
    // Validate file size (max 10MB)
    if (file.Length > 10 * 1024 * 1024)
    {
        return BadRequest("File too large");
    }
    
    // Generate safe filename
    var fileName = $"{Guid.NewGuid()}{extension}";
    var filePath = Path.Combine("uploads", fileName);
    
    // Save file
    using (var stream = new FileStream(filePath, FileMode.Create))
    {
        await file.CopyToAsync(stream);
    }
    
    return Ok(new { fileName, size = file.Length });
}
```

### Multiple Files Upload

```csharp
[HttpPost("upload-multiple")]
public async Task<IActionResult> UploadMultiple(List<IFormFile> files)
{
    if (files == null || files.Count == 0)
    {
        return BadRequest("No files provided");
    }
    
    var results = new List<object>();
    
    foreach (var file in files)
    {
        if (file.Length > 0)
        {
            var fileName = $"{Guid.NewGuid()}{Path.GetExtension(file.FileName)}";
            var filePath = Path.Combine("uploads", fileName);
            
            using (var stream = new FileStream(filePath, FileMode.Create))
            {
                await file.CopyToAsync(stream);
            }
            
            results.Add(new
            {
                originalName = file.FileName,
                savedName = fileName,
                size = file.Length
            });
        }
    }
    
    return Ok(results);
}
```

### File with Additional Data

```csharp
public class FileUploadRequest
{
    public string Title { get; set; } = string.Empty;
    public string? Description { get; set; }
    public List<string> Tags { get; set; } = new();
    public IFormFile File { get; set; } = null!;
}

[HttpPost("upload-with-data")]
public async Task<IActionResult> UploadWithData([FromForm] FileUploadRequest request)
{
    // Validate
    if (request.File == null || request.File.Length == 0)
    {
        return BadRequest("File is required");
    }
    
    if (string.IsNullOrWhiteSpace(request.Title))
    {
        return BadRequest("Title is required");
    }
    
    // Process file
    var fileName = $"{Guid.NewGuid()}{Path.GetExtension(request.File.FileName)}";
    var filePath = Path.Combine("uploads", fileName);
    
    using (var stream = new FileStream(filePath, FileMode.Create))
    {
        await request.File.CopyToAsync(stream);
    }
    
    return Ok(new
    {
        title = request.Title,
        description = request.Description,
        tags = request.Tags,
        file = new
        {
            name = fileName,
            size = request.File.Length
        }
    });
}
```

---

## Part 4: Content Negotiation (10 minutes)

### Multiple Response Formats

```csharp
[ApiController]
[Route("api/[controller]")]
public class ProductsController : ControllerBase
{
    // Supports both JSON and XML
    [HttpGet("{id}")]
    [Produces("application/json", "application/xml")]
    public IActionResult Get(int id)
    {
        var product = new Product
        {
            Id = id,
            Name = "Sample Product",
            Price = 99.99m
        };
        
        return Ok(product);
    }
    
    // JSON only
    [HttpGet("json/{id}")]
    [Produces("application/json")]
    public IActionResult GetJson(int id)
    {
        return Ok(new { id, format = "json" });
    }
    
    // Custom format handling
    [HttpGet("custom/{id}")]
    public IActionResult GetCustom(int id)
    {
        var product = GetProduct(id);
        
        // Check Accept header
        var acceptHeader = Request.Headers["Accept"].ToString();
        
        if (acceptHeader.Contains("application/xml"))
        {
            return new ContentResult
            {
                Content = SerializeToXml(product),
                ContentType = "application/xml",
                StatusCode = 200
            };
        }
        
        return Ok(product);  // Default to JSON
    }
}

// Configure in Program.cs for XML support
builder.Services.AddControllers()
    .AddXmlSerializerFormatters();
```

### Custom Formatters

```csharp
public class CsvOutputFormatter : TextOutputFormatter
{
    public CsvOutputFormatter()
    {
        SupportedMediaTypes.Add("text/csv");
        SupportedEncodings.Add(Encoding.UTF8);
    }
    
    public override Task WriteResponseBodyAsync(
        OutputFormatterWriteContext context,
        Encoding selectedEncoding)
    {
        var response = context.HttpContext.Response;
        var csv = ConvertToCsv(context.Object);
        
        return response.WriteAsync(csv, selectedEncoding);
    }
    
    private string ConvertToCsv(object? obj)
    {
        if (obj is IEnumerable<Product> products)
        {
            var sb = new StringBuilder();
            sb.AppendLine("Id,Name,Price");
            
            foreach (var product in products)
            {
                sb.AppendLine($"{product.Id},{product.Name},{product.Price}");
            }
            
            return sb.ToString();
        }
        
        return string.Empty;
    }
}

// Register
builder.Services.AddControllers(options =>
{
    options.OutputFormatters.Add(new CsvOutputFormatter());
});

// Usage
[HttpGet]
[Produces("application/json", "text/csv")]
public IActionResult GetAll()
{
    var products = GetProducts();
    return Ok(products);  // Returns CSV if Accept: text/csv
}
```

---

## Part 5: Best Practices (8 minutes)

### Route Design Guidelines

```csharp
// ✅ GOOD - RESTful routes
[HttpGet]                           // GET /api/products
[HttpGet("{id}")]                   // GET /api/products/123
[HttpPost]                          // POST /api/products
[HttpPut("{id}")]                   // PUT /api/products/123
[HttpDelete("{id}")]                // DELETE /api/products/123
[HttpGet("{id}/reviews")]           // GET /api/products/123/reviews

// ❌ BAD - Non-RESTful
[HttpGet("GetAllProducts")]
[HttpPost("CreateNewProduct")]
[HttpGet("DeleteProduct/{id}")]    // Wrong verb!
```

### Model Binding Best Practices

```csharp
// ✅ GOOD - Clear binding sources
[HttpPost]
public IActionResult Create(
    [FromBody] CreateProductRequest request,
    [FromHeader(Name = "X-API-Version")] string apiVersion)
{
    // Clear where data comes from
}

// ❌ BAD - Implicit binding (less clear)
[HttpPost]
public IActionResult Create(CreateProductRequest request)
{
    // Where does this come from? Body? Query?
}

// ✅ GOOD - Validate file uploads
[HttpPost("upload")]
public async Task<IActionResult> Upload(IFormFile file)
{
    if (file == null || file.Length == 0)
        return BadRequest("File required");
    
    if (file.Length > 10_000_000)
        return BadRequest("File too large");
    
    var allowedTypes = new[] { "image/jpeg", "image/png" };
    if (!allowedTypes.Contains(file.ContentType))
        return BadRequest("Invalid file type");
    
    // Process file
}

// ✅ GOOD - Use DTOs for requests/responses
public class CreateProductRequest
{
    public string Name { get; set; } = string.Empty;
    public decimal Price { get; set; }
    public string Category { get; set; } = string.Empty;
}

public class ProductResponse
{
    public int Id { get; set; }
    public string Name { get; set; } = string.Empty;
    public decimal Price { get; set; }
    public DateTime CreatedAt { get; set; }
}
```

---

## Key Takeaways

1. **Route Constraints**: Use built-in constraints for type safety
2. **Binding Sources**: Be explicit with [FromRoute], [FromQuery], [FromBody]
3. **File Uploads**: Always validate type, size, and content
4. **Content Negotiation**: Support multiple formats when needed
5. **RESTful Design**: Follow REST principles for route design

---

## Comparison: Python Flask/Java Spring vs C# ASP.NET

### Python Flask
```python
@app.route('/products/<int:id>')
def get_product(id):
    return jsonify({'id': id})

@app.route('/upload', methods=['POST'])
def upload():
    file = request.files['file']
    file.save(os.path.join('uploads', file.filename))
```

### Java Spring
```java
@GetMapping("/products/{id}")
public ResponseEntity<Product> getProduct(@PathVariable int id) {
    return ResponseEntity.ok(product);
}

@PostMapping("/upload")
public ResponseEntity<String> upload(@RequestParam("file") MultipartFile file) {
    file.transferTo(new File("uploads/" + file.getOriginalFilename()));
}
```

### C# ASP.NET
```csharp
[HttpGet("{id:int}")]
public IActionResult GetProduct(int id)
{
    return Ok(product);
}

[HttpPost("upload")]
public async Task<IActionResult> Upload(IFormFile file)
{
    await file.CopyToAsync(stream);
}
```

---

## Next Session Preview
Tomorrow: Validation and error handling in Web APIs
