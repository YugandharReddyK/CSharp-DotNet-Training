# Day 33: Practice Exercises

## Exercise 1: Secure API Implementation (90 minutes)

Build a secure API with comprehensive security measures.

### Requirements

Create a product management API with proper authorization, input validation, and security headers.

### Implementation

```csharp
// TODO: Implement secure product model
public class Product
{
    public int Id { get; set; }
    public string Name { get; set; } = string.Empty;
    public string Description { get; set; } = string.Empty;
    public decimal Price { get; set; }
    public string Category { get; set; } = string.Empty;
    public string OwnerId { get; set; } = string.Empty; // User who created it
    public DateTime CreatedAt { get; set; }
    public DateTime? UpdatedAt { get; set; }
}

// TODO: Implement comprehensive validator
public class CreateProductRequestValidator : AbstractValidator<CreateProductRequest>
{
    public CreateProductRequestValidator()
    {
        // TODO: Add validation rules:
        // 1. Name: 3-100 chars, alphanumeric + spaces only
        // 2. Description: max 2000 chars, no script tags
        // 3. Price: 0.01 - 1,000,000
        // 4. Category: must be from predefined list
        // 5. Sanitize all string inputs
        
        throw new NotImplementedException();
    }
}

// TODO: Implement authorization policies
public static class AuthorizationPolicies
{
    public static void ConfigurePolicies(AuthorizationOptions options)
    {
        // TODO: Add policies:
        // 1. RequireProductOwner - user must own the product
        // 2. RequireAdminOrOwner - user must be admin or owner
        // 3. RequireProductEditor - user must have edit permission
        
        throw new NotImplementedException();
    }
}

// TODO: Implement resource-based authorization handler
public class ProductAuthorizationHandler : 
    AuthorizationHandler<OperationAuthorizationRequirement, Product>
{
    protected override Task HandleRequirementAsync(
        AuthorizationHandlerContext context,
        OperationAuthorizationRequirement requirement,
        Product resource)
    {
        // TODO: Check if user can perform operation on product
        // Operations: Read, Create, Update, Delete
        
        throw new NotImplementedException();
    }
}

// TODO: Implement secure controller
[ApiController]
[Route("api/[controller]")]
[Authorize] // All endpoints require authentication
public class ProductsController : ControllerBase
{
    private readonly IProductService _productService;
    private readonly IAuthorizationService _authorizationService;
    
    [HttpGet]
    [AllowAnonymous] // Public endpoint
    public async Task<ActionResult<IEnumerable<Product>>> GetAll(
        [FromQuery] ProductFilterRequest filter)
    {
        // TODO: Implement with input validation
        throw new NotImplementedException();
    }
    
    [HttpGet("{id}")]
    [AllowAnonymous]
    public async Task<ActionResult<Product>> GetById(int id)
    {
        // TODO: Get product
        // TODO: Check read authorization if product is private
        
        throw new NotImplementedException();
    }
    
    [HttpPost]
    public async Task<ActionResult<Product>> Create(
        [FromBody] CreateProductRequest request)
    {
        // TODO: Validate input
        // TODO: Set OwnerId from authenticated user
        // TODO: Create product
        
        throw new NotImplementedException();
    }
    
    [HttpPut("{id}")]
    public async Task<ActionResult<Product>> Update(
        int id,
        [FromBody] UpdateProductRequest request)
    {
        // TODO: Get existing product
        // TODO: Check update authorization (owner or admin)
        // TODO: Validate and update
        
        throw new NotImplementedException();
    }
    
    [HttpDelete("{id}")]
    public async Task<IActionResult> Delete(int id)
    {
        // TODO: Get product
        // TODO: Check delete authorization (owner or admin)
        // TODO: Delete product
        
        throw new NotImplementedException();
    }
}

// TODO: Add security headers middleware
public class SecurityHeadersMiddleware
{
    // TODO: Implement comprehensive security headers
    throw new NotImplementedException();
}
```

---

## Exercise 2: SQL Injection Prevention (45 minutes)

Implement secure database queries and demonstrate SQL injection prevention.

### Requirements

Create a search service that safely handles user input.

### Implementation

```csharp
public interface IProductSearchService
{
    Task<List<Product>> SearchAsync(ProductSearchRequest request);
    Task<List<Product>> AdvancedSearchAsync(AdvancedSearchRequest request);
}

public class ProductSearchRequest
{
    public string? Name { get; set; }
    public string? Category { get; set; }
    public decimal? MinPrice { get; set; }
    public decimal? MaxPrice { get; set; }
    public string? SortBy { get; set; }
    public string? SortOrder { get; set; }
}

public class AdvancedSearchRequest : ProductSearchRequest
{
    public string? Description { get; set; }
    public DateTime? CreatedAfter { get; set; }
    public DateTime? CreatedBefore { get; set; }
    public List<string>? Tags { get; set; }
}

// TODO: Implement secure search service
public class SecureProductSearchService : IProductSearchService
{
    private readonly ApplicationDbContext _context;
    
    // TODO: Implement safe search using LINQ
    public async Task<List<Product>> SearchAsync(ProductSearchRequest request)
    {
        // TODO: Build query safely using LINQ
        // TODO: Handle dynamic sorting securely
        // TODO: Validate sort field to prevent injection
        
        throw new NotImplementedException();
    }
    
    // TODO: Implement advanced search with multiple filters
    public async Task<List<Product>> AdvancedSearchAsync(AdvancedSearchRequest request)
    {
        // TODO: Build complex query safely
        // TODO: Use parameterized queries
        // TODO: Validate all inputs
        
        throw new NotImplementedException();
    }
    
    // TODO: Helper method for safe dynamic sorting
    private IQueryable<Product> ApplySorting(
        IQueryable<Product> query,
        string? sortBy,
        string? sortOrder)
    {
        // TODO: Whitelist allowed sort fields
        // TODO: Apply sorting safely
        
        throw new NotImplementedException();
    }
}

// TODO: Create test cases showing prevention
[ApiController]
[Route("api/search")]
public class SearchController : ControllerBase
{
    private readonly IProductSearchService _searchService;
    
    [HttpGet("products")]
    public async Task<ActionResult<List<Product>>> Search(
        [FromQuery] ProductSearchRequest request)
    {
        // TODO: Implement endpoint
        // TODO: Log search attempts
        // TODO: Rate limit searches
        
        throw new NotImplementedException();
    }
    
    [HttpPost("advanced")]
    public async Task<ActionResult<List<Product>>> AdvancedSearch(
        [FromBody] AdvancedSearchRequest request)
    {
        // TODO: Implement endpoint
        throw new NotImplementedException();
    }
}

// TODO: Create unit tests demonstrating SQL injection prevention
public class SqlInjectionPreventionTests
{
    [Fact]
    public async Task SearchAsync_WithMaliciousInput_DoesNotExecuteInjection()
    {
        // Arrange
        var maliciousInput = "'; DROP TABLE Products; --";
        var request = new ProductSearchRequest { Name = maliciousInput };
        
        // Act
        var results = await _searchService.SearchAsync(request);
        
        // Assert
        // TODO: Verify Products table still exists
        // TODO: Verify no products match malicious input
    }
}
```

---

## Exercise 3: XSS and CSRF Protection (45 minutes)

Implement protection against XSS and CSRF attacks.

### Requirements

Create a comment system with XSS prevention and CSRF protection.

### Implementation

```csharp
public class Comment
{
    public int Id { get; set; }
    public int ProductId { get; set; }
    public string UserId { get; set; } = string.Empty;
    public string Content { get; set; } = string.Empty;
    public string SanitizedContent { get; set; } = string.Empty;
    public DateTime CreatedAt { get; set; }
}

// TODO: Implement XSS sanitization service
public class XssSanitizationService
{
    // TODO: Sanitize HTML content
    public string SanitizeHtml(string html)
    {
        // TODO: Use HtmlSanitizer or implement custom sanitizer
        // TODO: Remove script tags
        // TODO: Remove event handlers
        // TODO: Remove dangerous attributes
        // TODO: Whitelist safe tags only
        
        throw new NotImplementedException();
    }
    
    // TODO: Encode for different contexts
    public string EncodeForHtml(string input)
    {
        // TODO: HTML encode
        throw new NotImplementedException();
    }
    
    public string EncodeForJavaScript(string input)
    {
        // TODO: JavaScript encode
        throw new NotImplementedException();
    }
    
    public string EncodeForUrl(string input)
    {
        // TODO: URL encode
        throw new NotImplementedException();
    }
}

// TODO: Implement comment service with XSS protection
public class CommentService
{
    private readonly ApplicationDbContext _context;
    private readonly XssSanitizationService _sanitizer;
    
    public async Task<Comment> CreateCommentAsync(CreateCommentRequest request, string userId)
    {
        // TODO: Sanitize content
        // TODO: Store both original and sanitized versions
        // TODO: Validate content length
        
        throw new NotImplementedException();
    }
    
    public async Task<List<Comment>> GetCommentsAsync(int productId)
    {
        // TODO: Return sanitized comments only
        throw new NotImplementedException();
    }
}

// TODO: Implement controller with CSRF protection
[ApiController]
[Route("api/comments")]
[Authorize]
public class CommentsController : ControllerBase
{
    private readonly CommentService _commentService;
    
    [HttpGet("product/{productId}")]
    [AllowAnonymous]
    public async Task<ActionResult<List<Comment>>> GetComments(int productId)
    {
        // TODO: Get comments (read-only, no CSRF token needed)
        throw new NotImplementedException();
    }
    
    [HttpPost]
    [ValidateAntiForgeryToken] // CSRF protection
    public async Task<ActionResult<Comment>> CreateComment(
        [FromBody] CreateCommentRequest request)
    {
        var userId = User.FindFirst(ClaimTypes.NameIdentifier)?.Value;
        
        // TODO: Create comment with XSS protection
        throw new NotImplementedException();
    }
    
    [HttpDelete("{id}")]
    [ValidateAntiForgeryToken]
    public async Task<IActionResult> DeleteComment(int id)
    {
        // TODO: Check ownership
        // TODO: Delete comment
        
        throw new NotImplementedException();
    }
}

// TODO: Configure CSRF protection
public class Startup
{
    public void ConfigureServices(IServiceCollection services)
    {
        services.AddAntiforgery(options =>
        {
            // TODO: Configure antiforgery options
            throw new NotImplementedException();
        });
    }
}

// TODO: Create tests for XSS prevention
public class XssPreventionTests
{
    [Theory]
    [InlineData("<script>alert('xss')</script>")]
    [InlineData("<img src=x onerror=alert('xss')>")]
    [InlineData("<a href='javascript:alert(\"xss\")'>Click</a>")]
    public void SanitizeHtml_WithMaliciousScript_RemovesScript(string maliciousHtml)
    {
        // TODO: Test sanitization
        throw new NotImplementedException();
    }
}
```

---

## Exercise 4: Secrets Management (45 minutes)

Implement proper secrets management.

### Requirements

Create a service that uses external APIs with proper secret management.

### Implementation

```csharp
// TODO: Configuration classes
public class ExternalApiSettings
{
    public string ApiKey { get; set; } = string.Empty;
    public string ApiUrl { get; set; } = string.Empty;
    public int TimeoutSeconds { get; set; }
}

public class DatabaseSettings
{
    public string ConnectionString { get; set; } = string.Empty;
    public bool EnableSensitiveDataLogging { get; set; }
}

// TODO: Implement service using secrets
public class ExternalApiService
{
    private readonly HttpClient _httpClient;
    private readonly ExternalApiSettings _settings;
    private readonly ILogger<ExternalApiService> _logger;
    
    public ExternalApiService(
        HttpClient httpClient,
        IOptions<ExternalApiSettings> settings,
        ILogger<ExternalApiService> logger)
    {
        _httpClient = httpClient;
        _settings = settings.Value;
        _logger = logger;
        
        // Validate configuration
        if (string.IsNullOrEmpty(_settings.ApiKey))
            throw new InvalidOperationException("API key not configured");
    }
    
    public async Task<ApiResponse> CallExternalApiAsync(string endpoint)
    {
        // TODO: Use API key from configuration
        // TODO: Never log the API key
        // TODO: Handle errors securely
        
        throw new NotImplementedException();
    }
}

// TODO: Configure secrets in Program.cs
public class Program
{
    public static void Main(string[] args)
    {
        var builder = WebApplication.CreateBuilder(args);
        
        // TODO: Add user secrets in development
        // TODO: Add Azure Key Vault in production
        // TODO: Configure settings classes
        // TODO: Register services
        
        // Example structure:
        /*
        if (builder.Environment.IsDevelopment())
        {
            // User secrets already loaded
        }
        else
        {
            // Add Key Vault
            var keyVaultUrl = builder.Configuration["KeyVault:Url"];
            builder.Configuration.AddAzureKeyVault(...);
        }
        
        builder.Services.Configure<ExternalApiSettings>(
            builder.Configuration.GetSection("ExternalApi"));
        */
        
        throw new NotImplementedException();
    }
}

// TODO: User Secrets (secrets.json) - for development
/*
{
  "ExternalApi": {
    "ApiKey": "dev_key_12345",
    "ApiUrl": "https://api.example.com"
  },
  "ConnectionStrings": {
    "DefaultConnection": "Server=localhost;Database=DevDb;Trusted_Connection=true"
  }
}
*/

// TODO: Environment Variables - for production
/*
ExternalApi__ApiKey=prod_key_67890
ExternalApi__ApiUrl=https://api.production.com
ConnectionStrings__DefaultConnection=...
*/

// TODO: Implement data protection for sensitive stored data
public class SensitiveDataService
{
    private readonly IDataProtectionProvider _protectionProvider;
    
    public SensitiveDataService(IDataProtectionProvider protectionProvider)
    {
        _protectionProvider = protectionProvider;
    }
    
    public string EncryptCreditCard(string creditCard)
    {
        // TODO: Encrypt credit card
        throw new NotImplementedException();
    }
    
    public string DecryptCreditCard(string encryptedCreditCard)
    {
        // TODO: Decrypt credit card
        throw new NotImplementedException();
    }
}

// TODO: Configure data protection
public static class DataProtectionConfiguration
{
    public static IServiceCollection AddSecureDataProtection(
        this IServiceCollection services,
        IConfiguration configuration)
    {
        // TODO: Configure data protection
        // TODO: Persist keys to secure storage
        // TODO: Protect keys with Azure Key Vault or certificate
        
        throw new NotImplementedException();
    }
}
```

---

## Challenge Exercise: Security Audit (90 minutes)

Perform a security audit on an existing codebase and fix vulnerabilities.

### Requirements

Review the provided insecure code and fix all security issues.

### Insecure Code

```csharp
// TODO: This code has multiple security vulnerabilities. Find and fix them all!

public class InsecureController : ControllerBase
{
    private readonly string _apiKey = "sk_live_1234567890"; // Issue #1
    
    [HttpGet("users")]
    public async Task<IActionResult> GetUsers(string search)
    {
        // Issue #2
        var sql = $"SELECT * FROM Users WHERE Name LIKE '%{search}%'";
        var users = await _context.Users.FromSqlRaw(sql).ToListAsync();
        
        return Ok(users); // Issue #3
    }
    
    [HttpPost("login")]
    public async Task<IActionResult> Login(string username, string password)
    {
        // Issue #4
        var user = await _context.Users
            .FirstOrDefaultAsync(u => u.Username == username && u.Password == password);
        
        if (user != null)
        {
            // Issue #5
            Response.Cookies.Append("UserId", user.Id.ToString());
            return Ok(new { message = "Login successful" });
        }
        
        return Unauthorized();
    }
    
    [HttpGet("file")]
    public async Task<IActionResult> DownloadFile(string filename)
    {
        // Issue #6
        var path = Path.Combine("C:\\Files", filename);
        var bytes = await File.ReadAllBytesAsync(path);
        
        return File(bytes, "application/octet-stream", filename);
    }
    
    [HttpDelete("user/{id}")]
    public async Task<IActionResult> DeleteUser(int id)
    {
        // Issue #7
        var user = await _context.Users.FindAsync(id);
        _context.Users.Remove(user);
        await _context.SaveChangesAsync();
        
        return NoContent();
    }
}

// TODO: List all security issues found
// TODO: Provide fixed version of the controller
// TODO: Add security best practices documentation
```

### Tasks

1. Identify all security vulnerabilities
2. Fix each vulnerability
3. Add appropriate security measures
4. Add tests to verify security
5. Document security improvements

---

## Solutions Checklist

### Exercise 1: Secure API
- [ ] Authorization policies implemented
- [ ] Resource-based authorization working
- [ ] Input validation comprehensive
- [ ] Security headers middleware added
- [ ] Owner verification on all operations
- [ ] Proper error handling (no information leakage)

### Exercise 2: SQL Injection
- [ ] All queries use parameterized approach
- [ ] Dynamic sorting whitelist implemented
- [ ] Tests verify SQL injection prevention
- [ ] LINQ used for query building
- [ ] No raw SQL concatenation

### Exercise 3: XSS and CSRF
- [ ] HTML sanitization working
- [ ] CSRF tokens required for state changes
- [ ] XSS tests passing
- [ ] Content Security Policy headers set
- [ ] Both original and sanitized content stored

### Exercise 4: Secrets Management
- [ ] No hardcoded secrets
- [ ] User secrets for development
- [ ] Key Vault for production
- [ ] Data protection configured
- [ ] Secrets never logged

### Challenge: Security Audit
- [ ] All vulnerabilities identified
- [ ] Each issue fixed properly
- [ ] Tests added for security measures
- [ ] Documentation complete

---

## Security Testing Commands

```bash
# Test security headers
curl -I https://localhost:5001/api/products

# Test SQL injection (should be prevented)
curl "https://localhost:5001/api/search/products?name=test%27%20OR%20%271%27=%271"

# Test XSS (should be sanitized)
curl -X POST https://localhost:5001/api/comments \
  -H "Content-Type: application/json" \
  -d '{"productId":1,"content":"<script>alert(\"xss\")</script>"}'

# Test CSRF (should fail without token)
curl -X POST https://localhost:5001/api/products \
  -H "Content-Type: application/json" \
  -d '{"name":"Test"}'
```

---

## Key Learning Points

1. Always validate and sanitize input
2. Use parameterized queries for SQL
3. Implement proper authorization checks
4. Never hardcode secrets
5. Set security headers on all responses
6. Protect against CSRF on state-changing operations
7. Sanitize user content to prevent XSS
8. Follow principle of least privilege
9. Fail securely without revealing information
10. Keep security dependencies updated
