# Day 17: Practice Exercises

## Exercise 1: Advanced Routing Implementation (90 minutes)

Build a comprehensive product API with advanced routing features.

### Requirements

Implement an API with:
1. Multiple route patterns for product access
2. Custom route constraints
3. Route ordering
4. Catch-all routes
5. Version-specific routes

### Starter Code

```csharp
[ApiController]
[Route("api/products")]
public class ProductsController : ControllerBase
{
    private static readonly List<Product> Products = GenerateSampleProducts();
    
    // TODO: Implement the following endpoints:
    
    // 1. Get all products
    // GET /api/products
    
    // 2. Get product by ID (integer only)
    // GET /api/products/123
    
    // 3. Get product by SKU (format: XX9999)
    // GET /api/products/sku/AB1234
    
    // 4. Search products
    // GET /api/products/search?q=laptop&minPrice=100&maxPrice=1000
    
    // 5. Get products by category with pagination
    // GET /api/products/category/electronics?page=1&pageSize=20
    
    // 6. Get featured products
    // GET /api/products/featured
    
    // 7. Get new arrivals (products from last 30 days)
    // GET /api/products/new
    
    // 8. Get products by date range
    // GET /api/products/range/2024-01-01/2024-12-31
    
    // 9. Get product with specific version (route constraint)
    // GET /api/products/v2/123
    
    // 10. Catch-all route for unknown paths
    // GET /api/products/anything/goes/here
}

public class Product
{
    public int Id { get; set; }
    public string Sku { get; set; } = string.Empty;
    public string Name { get; set; } = string.Empty;
    public decimal Price { get; set; }
    public string Category { get; set; } = string.Empty;
    public DateTime CreatedDate { get; set; }
    public bool IsFeatured { get; set; }
    public int Stock { get; set; }
}
```

### Custom Constraints to Implement

```csharp
// 1. SKU constraint (format: 2 letters + 4 digits)
public class SkuConstraint : IRouteConstraint
{
    // TODO: Implement validation for format: XX9999
}

// 2. Date range constraint (date must be within last year)
public class RecentDateConstraint : IRouteConstraint
{
    // TODO: Implement validation
}

// Register constraints in Program.cs
builder.Services.Configure<RouteOptions>(options =>
{
    options.ConstraintMap.Add("sku", typeof(SkuConstraint));
    options.ConstraintMap.Add("recentdate", typeof(RecentDateConstraint));
});
```

### Expected Behavior

```http
### Valid Requests
GET /api/products
GET /api/products/123
GET /api/products/sku/AB1234
GET /api/products/search?q=laptop
GET /api/products/category/electronics?page=1&pageSize=10
GET /api/products/featured
GET /api/products/new
GET /api/products/range/2024-01-01/2024-12-31
GET /api/products/v2/123

### Invalid Requests (should return 404)
GET /api/products/abc        # Not an integer
GET /api/products/sku/123    # Invalid SKU format
GET /api/products/range/invalid-date/2024-12-31
```

---

## Exercise 2: Model Binding from Multiple Sources (90 minutes)

Create an order processing API demonstrating various binding techniques.

### Requirements

1. Bind from route parameters
2. Bind from query strings
3. Bind from request body
4. Bind from headers
5. Bind from forms (with file upload)
6. Handle complex nested objects

### Implementation

```csharp
[ApiController]
[Route("api/orders")]
public class OrdersController : ControllerBase
{
    // Task 1: Get order by ID (from route)
    [HttpGet("{id:int}")]
    public IActionResult GetById([FromRoute] int id)
    {
        // TODO: Return order by ID
        throw new NotImplementedException();
    }
    
    // Task 2: Search orders (complex query parameters)
    [HttpGet("search")]
    public IActionResult Search([FromQuery] OrderSearchParams searchParams)
    {
        // TODO: Search with multiple criteria
        // URL: /api/orders/search?customerId=123&status=pending
        //      &minTotal=100&maxTotal=1000&fromDate=2024-01-01
        //      &sortBy=date&sortDirection=desc&page=1&pageSize=20
        throw new NotImplementedException();
    }
    
    // Task 3: Create order (from body)
    [HttpPost]
    public IActionResult Create([FromBody] CreateOrderRequest request)
    {
        // TODO: Validate and create order
        throw new NotImplementedException();
    }
    
    // Task 4: Update order with optimistic concurrency (header + body)
    [HttpPut("{id:int}")]
    public IActionResult Update(
        [FromRoute] int id,
        [FromBody] UpdateOrderRequest request,
        [FromHeader(Name = "If-Match")] string? etag)
    {
        // TODO: Update with ETag validation
        throw new NotImplementedException();
    }
    
    // Task 5: Bulk operations with API key authentication
    [HttpPost("bulk")]
    public IActionResult BulkCreate(
        [FromBody] List<CreateOrderRequest> orders,
        [FromHeader(Name = "X-API-Key")] string apiKey,
        [FromHeader(Name = "X-Idempotency-Key")] string? idempotencyKey)
    {
        // TODO: Validate API key and process bulk orders
        throw new NotImplementedException();
    }
    
    // Task 6: Upload order documents
    [HttpPost("{id:int}/documents")]
    public async Task<IActionResult> UploadDocuments(
        [FromRoute] int id,
        [FromForm] OrderDocumentUpload upload)
    {
        // TODO: Save files and metadata
        throw new NotImplementedException();
    }
    
    // Task 7: Filter with custom binder (comma-separated IDs)
    [HttpGet("batch")]
    public IActionResult GetMultiple(
        [FromQuery][ModelBinder(typeof(CommaSeparatedModelBinder))] int[] ids)
    {
        // TODO: Return multiple orders
        // URL: /api/orders/batch?ids=1,2,3,4,5
        throw new NotImplementedException();
    }
}

public class OrderSearchParams
{
    public string? CustomerId { get; set; }
    public string? Status { get; set; }
    public decimal? MinTotal { get; set; }
    public decimal? MaxTotal { get; set; }
    public DateTime? FromDate { get; set; }
    public DateTime? ToDate { get; set; }
    public string SortBy { get; set; } = "date";
    public string SortDirection { get; set; } = "desc";
    public int Page { get; set; } = 1;
    public int PageSize { get; set; } = 20;
}

public class CreateOrderRequest
{
    public string CustomerId { get; set; } = string.Empty;
    public List<OrderItemRequest> Items { get; set; } = new();
    public ShippingAddress ShippingAddress { get; set; } = new();
    public PaymentInfo PaymentInfo { get; set; } = new();
}

public class OrderItemRequest
{
    public int ProductId { get; set; }
    public int Quantity { get; set; }
    public decimal Price { get; set; }
}

public class ShippingAddress
{
    public string Street { get; set; } = string.Empty;
    public string City { get; set; } = string.Empty;
    public string State { get; set; } = string.Empty;
    public string ZipCode { get; set; } = string.Empty;
    public string Country { get; set; } = string.Empty;
}

public class PaymentInfo
{
    public string Method { get; set; } = string.Empty;
    public string? TransactionId { get; set; }
}

public class UpdateOrderRequest
{
    public string Status { get; set; } = string.Empty;
    public string? Notes { get; set; }
    public ShippingAddress? NewShippingAddress { get; set; }
}

public class OrderDocumentUpload
{
    public string DocumentType { get; set; } = string.Empty;
    public string? Description { get; set; }
    public List<IFormFile> Files { get; set; } = new();
}
```

### Custom Model Binder

```csharp
public class CommaSeparatedModelBinder : IModelBinder
{
    public Task BindModelAsync(ModelBindingContext bindingContext)
    {
        // TODO: Implement comma-separated value binding
        // Should handle: "1,2,3,4,5" -> int[] { 1, 2, 3, 4, 5 }
        throw new NotImplementedException();
    }
}
```

---

## Exercise 3: File Upload with Validation (75 minutes)

Build a document management API with comprehensive file handling.

### Requirements

1. Single file upload with validation
2. Multiple file upload
3. File with metadata
4. Image upload with size constraints
5. Chunked upload for large files

### Implementation

```csharp
[ApiController]
[Route("api/documents")]
public class DocumentsController : ControllerBase
{
    private readonly IWebHostEnvironment env;
    private readonly ILogger<DocumentsController> logger;
    
    public DocumentsController(
        IWebHostEnvironment env,
        ILogger<DocumentsController> logger)
    {
        this.env = env;
        this.logger = logger;
    }
    
    // Task 1: Upload single document with validation
    [HttpPost("upload")]
    public async Task<IActionResult> Upload(IFormFile file)
    {
        // TODO: Validate:
        // - File not null/empty
        // - File type (pdf, docx, xlsx only)
        // - File size (max 10MB)
        // - Scan for malicious content (basic check)
        //
        // Then:
        // - Generate safe filename
        // - Save to disk
        // - Return file info
        
        throw new NotImplementedException();
    }
    
    // Task 2: Upload multiple documents
    [HttpPost("upload-multiple")]
    public async Task<IActionResult> UploadMultiple(List<IFormFile> files)
    {
        // TODO: 
        // - Validate each file
        // - Save all files
        // - Return summary of successful/failed uploads
        
        throw new NotImplementedException();
    }
    
    // Task 3: Upload document with metadata
    [HttpPost("upload-with-metadata")]
    public async Task<IActionResult> UploadWithMetadata(
        [FromForm] DocumentUploadRequest request)
    {
        // TODO:
        // - Validate file and metadata
        // - Save file
        // - Store metadata in database/memory
        // - Return complete document info
        
        throw new NotImplementedException();
    }
    
    // Task 4: Upload image with thumbnail generation
    [HttpPost("upload-image")]
    public async Task<IActionResult> UploadImage(IFormFile image)
    {
        // TODO:
        // - Validate image type (jpg, png only)
        // - Validate image dimensions (max 4096x4096)
        // - Save original
        // - Generate thumbnail (200x200)
        // - Return both URLs
        
        throw new NotImplementedException();
    }
    
    // Task 5: Chunked upload for large files
    [HttpPost("upload-chunk")]
    public async Task<IActionResult> UploadChunk(
        [FromForm] FileChunkRequest chunk)
    {
        // TODO:
        // - Save chunk to temp location
        // - Track chunks received
        // - When all chunks received, combine them
        // - Return progress
        
        throw new NotImplementedException();
    }
    
    // Download document
    [HttpGet("{id}/download")]
    public IActionResult Download(string id)
    {
        // TODO: Return file for download
        throw new NotImplementedException();
    }
}

public class DocumentUploadRequest
{
    public required IFormFile File { get; set; }
    public required string Title { get; set; }
    public string? Description { get; set; }
    public required string Category { get; set; }
    public List<string> Tags { get; set; } = new();
    public bool IsPublic { get; set; }
}

public class FileChunkRequest
{
    public required IFormFile Chunk { get; set; }
    public required string FileId { get; set; }
    public int ChunkNumber { get; set; }
    public int TotalChunks { get; set; }
    public string FileName { get; set; } = string.Empty;
}

public class DocumentInfo
{
    public string Id { get; set; } = string.Empty;
    public string FileName { get; set; } = string.Empty;
    public long FileSize { get; set; }
    public string ContentType { get; set; } = string.Empty;
    public DateTime UploadedAt { get; set; }
    public string DownloadUrl { get; set; } = string.Empty;
}
```

### Validation Helper

```csharp
public static class FileValidation
{
    public static bool IsValidFileType(IFormFile file, string[] allowedExtensions)
    {
        // TODO: Check file extension
        throw new NotImplementedException();
    }
    
    public static bool IsValidFileSize(IFormFile file, long maxSizeBytes)
    {
        // TODO: Check file size
        throw new NotImplementedException();
    }
    
    public static bool IsValidImage(IFormFile file)
    {
        // TODO: Verify it's actually an image
        // Check magic bytes/signature
        throw new NotImplementedException();
    }
    
    public static async Task<(int width, int height)> GetImageDimensions(IFormFile file)
    {
        // TODO: Read image dimensions without loading entire file
        throw new NotImplementedException();
    }
}
```

---

## Exercise 4: Content Negotiation (60 minutes)

Implement an API that returns data in multiple formats.

### Requirements

Support JSON, XML, and CSV formats based on Accept header.

### Implementation

```csharp
[ApiController]
[Route("api/reports")]
public class ReportsController : ControllerBase
{
    // Task 1: Return data in JSON or XML
    [HttpGet("products")]
    [Produces("application/json", "application/xml")]
    public IActionResult GetProducts()
    {
        // TODO: Return product list
        // Supports both JSON and XML based on Accept header
        throw new NotImplementedException();
    }
    
    // Task 2: Export to CSV
    [HttpGet("products/export")]
    [Produces("application/json", "text/csv")]
    public IActionResult ExportProducts()
    {
        // TODO: Return as CSV when Accept: text/csv
        throw new NotImplementedException();
    }
    
    // Task 3: Custom format selection
    [HttpGet("sales")]
    public IActionResult GetSales([FromQuery] string? format)
    {
        // TODO: Return in requested format (json/xml/csv)
        // Use query parameter as fallback to Accept header
        throw new NotImplementedException();
    }
}

// Implement CSV formatter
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
        // TODO: Convert object to CSV format
        throw new NotImplementedException();
    }
}
```

---

## Exercise 5: API Testing (90 minutes)

Write comprehensive tests for your APIs.

### Requirements

Test all endpoints with various scenarios:
1. Valid requests
2. Invalid routes
3. Invalid parameters
4. File uploads
5. Different content types

### Test Implementation

```csharp
public class ProductsControllerTests
{
    private readonly WebApplicationFactory<Program> factory;
    private readonly HttpClient client;
    
    public ProductsControllerTests()
    {
        factory = new WebApplicationFactory<Program>();
        client = factory.CreateClient();
    }
    
    [Fact]
    public async Task GetProduct_WithValidId_ReturnsProduct()
    {
        // TODO: Test successful GET
    }
    
    [Fact]
    public async Task GetProduct_WithInvalidId_Returns404()
    {
        // TODO: Test 404 response
    }
    
    [Fact]
    public async Task GetProduct_WithNonIntegerId_Returns404()
    {
        // TODO: Test route constraint
    }
    
    [Theory]
    [InlineData("AB1234", true)]
    [InlineData("123456", false)]
    [InlineData("ABC123", false)]
    public async Task GetProductBySku_ValidatesSkuFormat(string sku, bool shouldSucceed)
    {
        // TODO: Test SKU validation
    }
    
    [Fact]
    public async Task SearchProducts_WithQueryParams_ReturnsFilteredResults()
    {
        // TODO: Test search functionality
    }
}

public class OrdersControllerTests
{
    [Fact]
    public async Task CreateOrder_WithValidData_ReturnsCreated()
    {
        // TODO: Test POST with JSON body
    }
    
    [Fact]
    public async Task CreateOrder_WithInvalidData_ReturnsBadRequest()
    {
        // TODO: Test validation
    }
    
    [Fact]
    public async Task UpdateOrder_WithETag_UpdatesSuccessfully()
    {
        // TODO: Test If-Match header
    }
    
    [Fact]
    public async Task BulkCreate_WithoutApiKey_ReturnsUnauthorized()
    {
        // TODO: Test header validation
    }
}

public class DocumentsControllerTests
{
    [Fact]
    public async Task Upload_WithValidFile_ReturnsSuccess()
    {
        // TODO: Test file upload
        // Create multipart/form-data request
    }
    
    [Fact]
    public async Task Upload_WithInvalidFileType_ReturnsBadRequest()
    {
        // TODO: Test file type validation
    }
    
    [Fact]
    public async Task Upload_WithLargeFile_ReturnsBadRequest()
    {
        // TODO: Test file size validation
    }
}
```

---

## Bonus Challenge: Versioned API

Implement API versioning with:
1. URL path versioning (`/api/v1/products`, `/api/v2/products`)
2. Query string versioning (`/api/products?version=1.0`)
3. Header versioning (`X-API-Version: 1.0`)

```csharp
// v1 controller
[ApiController]
[Route("api/v1/products")]
public class ProductsV1Controller : ControllerBase
{
    // Old implementation
}

// v2 controller
[ApiController]
[Route("api/v2/products")]
public class ProductsV2Controller : ControllerBase
{
    // New implementation with breaking changes
}
```

---

## Submission Checklist

- [ ] All routing patterns implemented correctly
- [ ] Custom route constraints working
- [ ] Model binding from all sources tested
- [ ] File upload with validation complete
- [ ] Content negotiation implemented
- [ ] Comprehensive tests written
- [ ] Error handling in place
- [ ] Code documented

Good luck! 🚀
