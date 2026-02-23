# Day 33: Security Best Practices

## Training Session (1 hour)

### Session Objectives
- Understand OWASP Top 10 for APIs
- Implement input validation and sanitization
- Prevent SQL injection, XSS, and CSRF attacks
- Configure security headers
- Manage secrets securely
- Apply security best practices

---

## Part 1: OWASP Top 10 for APIs (12 minutes)

### Understanding API Security Risks

```csharp
/*
OWASP API Security Top 10 (2023):

1. Broken Object Level Authorization (BOLA)
2. Broken Authentication
3. Broken Object Property Level Authorization
4. Unrestricted Resource Consumption
5. Broken Function Level Authorization
6. Unrestricted Access to Sensitive Business Flows
7. Server Side Request Forgery (SSRF)
8. Security Misconfiguration
9. Improper Inventory Management
10. Unsafe Consumption of APIs

We'll focus on the most critical ones for .NET APIs
*/

// 1. BROKEN OBJECT LEVEL AUTHORIZATION (BOLA)
// ❌ BAD: No authorization check
[HttpGet("{id}")]
public async Task<IActionResult> GetOrder(int id)
{
    var order = await _repository.GetByIdAsync(id);
    return Ok(order); // Any user can access any order!
}

// ✅ GOOD: Verify ownership
[HttpGet("{id}")]
[Authorize]
public async Task<IActionResult> GetOrder(int id)
{
    var userId = User.FindFirst(ClaimTypes.NameIdentifier)?.Value;
    var order = await _repository.GetByIdAsync(id);
    
    if (order == null)
        return NotFound();
    
    // Check if user owns this order
    if (order.UserId != userId && !User.IsInRole("Admin"))
        return Forbid();
    
    return Ok(order);
}

// 2. BROKEN AUTHENTICATION
// ❌ BAD: Weak password requirements
public class WeakPasswordValidator
{
    public bool IsValid(string password)
    {
        return password.Length >= 4; // Way too weak!
    }
}

// ✅ GOOD: Strong password requirements
public class StrongPasswordValidator
{
    public ValidationResult Validate(string password)
    {
        var errors = new List<string>();
        
        if (password.Length < 12)
            errors.Add("Password must be at least 12 characters");
        
        if (!password.Any(char.IsUpper))
            errors.Add("Password must contain uppercase letter");
        
        if (!password.Any(char.IsLower))
            errors.Add("Password must contain lowercase letter");
        
        if (!password.Any(char.IsDigit))
            errors.Add("Password must contain digit");
        
        if (!password.Any(ch => !char.IsLetterOrDigit(ch)))
            errors.Add("Password must contain special character");
        
        return errors.Any() 
            ? ValidationResult.Failure(errors) 
            : ValidationResult.Success();
    }
}

// 3. BROKEN FUNCTION LEVEL AUTHORIZATION
// ❌ BAD: No role check for admin function
[HttpDelete("{id}")]
[Authorize] // Any authenticated user can delete!
public async Task<IActionResult> DeleteUser(string id)
{
    await _userService.DeleteAsync(id);
    return NoContent();
}

// ✅ GOOD: Require admin role
[HttpDelete("{id}")]
[Authorize(Roles = "Admin")]
public async Task<IActionResult> DeleteUser(string id)
{
    await _userService.DeleteAsync(id);
    return NoContent();
}

// ✅ BETTER: Use policy-based authorization
[HttpDelete("{id}")]
[Authorize(Policy = "RequireAdministratorRole")]
public async Task<IActionResult> DeleteUser(string id)
{
    await _userService.DeleteAsync(id);
    return NoContent();
}
```

### Authorization Policies

```csharp
public static class AuthorizationPolicies
{
    public static void ConfigurePolicies(AuthorizationOptions options)
    {
        // Policy: Must be admin
        options.AddPolicy("RequireAdministratorRole", policy =>
            policy.RequireRole("Admin"));
        
        // Policy: Must be manager or admin
        options.AddPolicy("RequireManagerRole", policy =>
            policy.RequireRole("Manager", "Admin"));
        
        // Policy: Must have specific claim
        options.AddPolicy("CanEditProducts", policy =>
            policy.RequireClaim("Permission", "Products.Edit"));
        
        // Policy: Custom requirement
        options.AddPolicy("Over18Only", policy =>
            policy.Requirements.Add(new MinimumAgeRequirement(18)));
        
        // Policy: Combined requirements
        options.AddPolicy("SeniorManager", policy =>
        {
            policy.RequireRole("Manager");
            policy.RequireClaim("Seniority", "Senior");
            policy.RequireAssertion(context =>
                context.User.HasClaim(c => c.Type == "Department" && c.Value == "Sales"));
        });
    }
}

// Custom authorization requirement
public class MinimumAgeRequirement : IAuthorizationRequirement
{
    public int MinimumAge { get; }
    
    public MinimumAgeRequirement(int minimumAge)
    {
        MinimumAge = minimumAge;
    }
}

public class MinimumAgeHandler : AuthorizationHandler<MinimumAgeRequirement>
{
    protected override Task HandleRequirementAsync(
        AuthorizationHandlerContext context,
        MinimumAgeRequirement requirement)
    {
        var dateOfBirthClaim = context.User.FindFirst(c => c.Type == "DateOfBirth");
        
        if (dateOfBirthClaim == null)
            return Task.CompletedTask;
        
        if (DateTime.TryParse(dateOfBirthClaim.Value, out var dateOfBirth))
        {
            var age = DateTime.Today.Year - dateOfBirth.Year;
            
            if (age >= requirement.MinimumAge)
                context.Succeed(requirement);
        }
        
        return Task.CompletedTask;
    }
}
```

---

## Part 2: Input Validation & Sanitization (12 minutes)

### Comprehensive Input Validation

```csharp
public class SecureInputValidator
{
    // Validate and sanitize string input
    public static string SanitizeString(string input, int maxLength = 1000)
    {
        if (string.IsNullOrWhiteSpace(input))
            return string.Empty;
        
        // Remove control characters
        input = Regex.Replace(input, @"[\x00-\x08\x0B\x0C\x0E-\x1F]", "");
        
        // Trim to max length
        if (input.Length > maxLength)
            input = input.Substring(0, maxLength);
        
        // Trim whitespace
        return input.Trim();
    }
    
    // Validate email with strict regex
    public static bool IsValidEmail(string email)
    {
        if (string.IsNullOrWhiteSpace(email))
            return false;
        
        try
        {
            var addr = new System.Net.Mail.MailAddress(email);
            return addr.Address == email;
        }
        catch
        {
            return false;
        }
    }
    
    // Validate URL
    public static bool IsValidUrl(string url)
    {
        if (string.IsNullOrWhiteSpace(url))
            return false;
        
        return Uri.TryCreate(url, UriKind.Absolute, out var uriResult) &&
               (uriResult.Scheme == Uri.UriSchemeHttp || uriResult.Scheme == Uri.UriSchemeHttps);
    }
    
    // Sanitize HTML (remove dangerous tags)
    public static string SanitizeHtml(string html)
    {
        if (string.IsNullOrWhiteSpace(html))
            return string.Empty;
        
        // Remove script tags and their content
        html = Regex.Replace(html, @"<script[^>]*>.*?</script>", "", RegexOptions.IgnoreCase | RegexOptions.Singleline);
        
        // Remove potentially dangerous attributes
        html = Regex.Replace(html, @"\s(on\w+)\s*=", "", RegexOptions.IgnoreCase);
        
        // Remove javascript: protocol
        html = Regex.Replace(html, @"javascript:", "", RegexOptions.IgnoreCase);
        
        return html;
    }
}

// FluentValidation with security in mind
public class SecureProductRequestValidator : AbstractValidator<CreateProductRequest>
{
    public SecureProductRequestValidator()
    {
        RuleFor(x => x.Name)
            .NotEmpty()
            .MaximumLength(200)
            .Must(BeValidProductName)
            .WithMessage("Product name contains invalid characters");
        
        RuleFor(x => x.Description)
            .MaximumLength(2000)
            .Must(NotContainScripts)
            .WithMessage("Description contains potentially dangerous content");
        
        RuleFor(x => x.Price)
            .GreaterThan(0)
            .LessThanOrEqualTo(1000000);
        
        RuleFor(x => x.Url)
            .Must(url => url == null || SecureInputValidator.IsValidUrl(url))
            .WithMessage("Invalid URL format");
        
        RuleFor(x => x.Email)
            .Must(email => email == null || SecureInputValidator.IsValidEmail(email))
            .WithMessage("Invalid email format");
    }
    
    private bool BeValidProductName(string name)
    {
        // Only allow alphanumeric, spaces, and common punctuation
        return Regex.IsMatch(name, @"^[a-zA-Z0-9\s\-_.,'&]+$");
    }
    
    private bool NotContainScripts(string? description)
    {
        if (description == null) return true;
        
        // Check for script tags or javascript:
        return !Regex.IsMatch(description, @"<script|javascript:", RegexOptions.IgnoreCase);
    }
}
```

### Path Traversal Prevention

```csharp
public class SecureFileService
{
    private readonly string _basePath;
    
    public SecureFileService(IConfiguration configuration)
    {
        _basePath = configuration["FileStorage:BasePath"] ?? "./uploads";
    }
    
    // ❌ VULNERABLE to path traversal
    public async Task<byte[]> ReadFileUnsafe(string filename)
    {
        var path = Path.Combine(_basePath, filename); // User could pass "../../etc/passwd"
        return await File.ReadAllBytesAsync(path);
    }
    
    // ✅ SAFE: Validate filename
    public async Task<byte[]> ReadFileSafe(string filename)
    {
        // Validate filename
        if (string.IsNullOrWhiteSpace(filename))
            throw new ArgumentException("Filename cannot be empty");
        
        // Remove any path components
        filename = Path.GetFileName(filename);
        
        // Check for invalid characters
        if (filename.IndexOfAny(Path.GetInvalidFileNameChars()) >= 0)
            throw new ArgumentException("Filename contains invalid characters");
        
        // Resolve full path
        var fullPath = Path.GetFullPath(Path.Combine(_basePath, filename));
        
        // Ensure the path is still within base directory
        if (!fullPath.StartsWith(_basePath))
            throw new UnauthorizedAccessException("Access denied");
        
        // Check file exists
        if (!File.Exists(fullPath))
            throw new FileNotFoundException("File not found");
        
        return await File.ReadAllBytesAsync(fullPath);
    }
}
```

---

## Part 3: SQL Injection Prevention (12 minutes)

### Safe Database Queries

```csharp
public class SecureDatabaseAccess
{
    private readonly ApplicationDbContext _context;
    
    // ❌ VULNERABLE: SQL Injection
    public async Task<List<Product>> SearchProductsUnsafe(string searchTerm)
    {
        // NEVER DO THIS!
        var sql = $"SELECT * FROM Products WHERE Name LIKE '%{searchTerm}%'";
        return await _context.Products.FromSqlRaw(sql).ToListAsync();
        // User could pass: '; DROP TABLE Products; --
    }
    
    // ✅ SAFE: Parameterized query
    public async Task<List<Product>> SearchProductsSafe(string searchTerm)
    {
        return await _context.Products
            .Where(p => p.Name.Contains(searchTerm))
            .ToListAsync();
    }
    
    // ✅ SAFE: FromSqlRaw with parameters
    public async Task<List<Product>> SearchProductsSafeRaw(string searchTerm)
    {
        return await _context.Products
            .FromSqlRaw("SELECT * FROM Products WHERE Name LIKE {0}", $"%{searchTerm}%")
            .ToListAsync();
    }
    
    // ✅ SAFE: Stored procedure with parameters
    public async Task<List<Product>> SearchProductsStoredProc(string searchTerm)
    {
        return await _context.Products
            .FromSqlInterpolated($"EXEC SearchProducts {searchTerm}")
            .ToListAsync();
    }
    
    // ✅ SAFE: Dapper with parameters
    public async Task<IEnumerable<Product>> SearchProductsDapper(
        string searchTerm,
        IDbConnection connection)
    {
        var sql = "SELECT * FROM Products WHERE Name LIKE @SearchTerm";
        return await connection.QueryAsync<Product>(
            sql,
            new { SearchTerm = $"%{searchTerm}%" });
    }
}

// Dynamic queries done safely
public class DynamicQueryBuilder
{
    public async Task<List<Product>> SearchWithFilters(ProductSearchRequest request)
    {
        var query = _context.Products.AsQueryable();
        
        // Safe: Using LINQ (parameterized automatically)
        if (!string.IsNullOrWhiteSpace(request.Name))
            query = query.Where(p => p.Name.Contains(request.Name));
        
        if (request.MinPrice.HasValue)
            query = query.Where(p => p.Price >= request.MinPrice.Value);
        
        if (request.MaxPrice.HasValue)
            query = query.Where(p => p.Price <= request.MaxPrice.Value);
        
        if (!string.IsNullOrWhiteSpace(request.Category))
            query = query.Where(p => p.Category == request.Category);
        
        return await query.ToListAsync();
    }
}
```

---

## Part 4: XSS, CSRF & Security Headers (12 minutes)

### XSS Prevention

```csharp
// ✅ ASP.NET Core automatically encodes output in Razor
@* This is automatically HTML encoded - safe from XSS *@
<p>@Model.UserInput</p>

// If you need to render HTML, sanitize it first
public class XssProtection
{
    public static string SanitizeHtml(string html)
    {
        // Use HtmlSanitizer library
        var sanitizer = new HtmlSanitizer();
        
        // Allow only safe tags
        sanitizer.AllowedTags.Clear();
        sanitizer.AllowedTags.Add("p");
        sanitizer.AllowedTags.Add("br");
        sanitizer.AllowedTags.Add("strong");
        sanitizer.AllowedTags.Add("em");
        
        return sanitizer.Sanitize(html);
    }
}

// API: Ensure responses are JSON (not HTML)
[ApiController]
[Route("api/[controller]")]
[Produces("application/json")] // Only produce JSON
public class ProductsController : ControllerBase
{
    [HttpGet("{id}")]
    public async Task<ActionResult<Product>> Get(int id)
    {
        // Response is serialized as JSON, not HTML
        var product = await _service.GetByIdAsync(id);
        return Ok(product);
    }
}
```

### CSRF Protection

```csharp
// CSRF protection configuration
public class Startup
{
    public void ConfigureServices(IServiceCollection services)
    {
        services.AddAntiforgery(options =>
        {
            options.HeaderName = "X-XSRF-TOKEN";
            options.Cookie.Name = "XSRF-TOKEN";
            options.Cookie.HttpOnly = false; // Allow JavaScript to read
            options.Cookie.SecurePolicy = CookieSecurePolicy.Always;
            options.Cookie.SameSite = SameSiteMode.Strict;
        });
    }
}

// Require antiforgery token for state-changing operations
[HttpPost]
[ValidateAntiForgeryToken]
public async Task<IActionResult> Create([FromBody] CreateProductRequest request)
{
    var product = await _service.CreateAsync(request);
    return CreatedAtAction(nameof(Get), new { id = product.Id }, product);
}

// For APIs, use SameSite cookies instead
services.AddAuthentication()
    .AddCookie(options =>
    {
        options.Cookie.SameSite = SameSiteMode.Strict; // Prevent CSRF
        options.Cookie.SecurePolicy = CookieSecurePolicy.Always;
        options.Cookie.HttpOnly = true;
    });
```

### Security Headers Middleware

```csharp
public class SecurityHeadersMiddleware
{
    private readonly RequestDelegate _next;
    
    public SecurityHeadersMiddleware(RequestDelegate next)
    {
        _next = next;
    }
    
    public async Task InvokeAsync(HttpContext context)
    {
        // Content Security Policy
        context.Response.Headers.Add("Content-Security-Policy",
            "default-src 'self'; " +
            "script-src 'self'; " +
            "style-src 'self' 'unsafe-inline'; " +
            "img-src 'self' data: https:; " +
            "font-src 'self'; " +
            "connect-src 'self'; " +
            "frame-ancestors 'none'");
        
        // X-Frame-Options (prevent clickjacking)
        context.Response.Headers.Add("X-Frame-Options", "DENY");
        
        // X-Content-Type-Options (prevent MIME sniffing)
        context.Response.Headers.Add("X-Content-Type-Options", "nosniff");
        
        // Referrer-Policy
        context.Response.Headers.Add("Referrer-Policy", "strict-origin-when-cross-origin");
        
        // Permissions-Policy
        context.Response.Headers.Add("Permissions-Policy",
            "accelerometer=(), camera=(), geolocation=(), gyroscope=(), magnetometer=(), microphone=(), payment=(), usb=()");
        
        // Strict-Transport-Security (HSTS)
        context.Response.Headers.Add("Strict-Transport-Security",
            "max-age=31536000; includeSubDomains; preload");
        
        // Remove server header
        context.Response.Headers.Remove("Server");
        context.Response.Headers.Remove("X-Powered-By");
        
        await _next(context);
    }
}

// Register middleware
public class Program
{
    public static void Main(string[] args)
    {
        var builder = WebApplication.CreateBuilder(args);
        var app = builder.Build();
        
        // Add security headers
        app.UseMiddleware<SecurityHeadersMiddleware>();
        
        // Or use a library like NWebsec
        app.UseHsts();
        app.UseXContentTypeOptions();
        app.UseReferrerPolicy(opts => opts.StrictOriginWhenCrossOrigin());
        app.UseXXssProtection(opts => opts.EnabledWithBlockMode());
        app.UseXfo(opts => opts.Deny());
        
        app.Run();
    }
}
```

---

## Part 5: Secrets Management (12 minutes)

### Configuration & Secrets

```csharp
// ❌ BAD: Hardcoded secrets
public class BadService
{
    private readonly string _apiKey = "sk_live_51234567890abcdef"; // NEVER DO THIS!
    private readonly string _connectionString = "Server=prod;Database=db;User=sa;Password=Password123"; // BAD!
}

// ✅ GOOD: Use configuration
public class GoodService
{
    private readonly string _apiKey;
    private readonly string _connectionString;
    
    public GoodService(IConfiguration configuration)
    {
        _apiKey = configuration["ExternalApi:ApiKey"] 
            ?? throw new InvalidOperationException("API key not configured");
        
        _connectionString = configuration.GetConnectionString("DefaultConnection")
            ?? throw new InvalidOperationException("Connection string not configured");
    }
}

// appsettings.json (for development only)
{
  "ConnectionStrings": {
    "DefaultConnection": "Server=localhost;Database=mydb;Trusted_Connection=true"
  },
  "ExternalApi": {
    "ApiKey": "" // Leave empty, use user secrets or environment variables
  }
}

// User Secrets (for local development)
// Right-click project -> Manage User Secrets
{
  "ExternalApi": {
    "ApiKey": "sk_test_12345..."
  }
}

// Environment Variables (for production)
// Set in Azure App Service, Kubernetes, etc.
export ExternalApi__ApiKey="sk_live_12345..."
export ConnectionStrings__DefaultConnection="..."
```

### Azure Key Vault Integration

```csharp
public class Program
{
    public static void Main(string[] args)
    {
        var builder = WebApplication.CreateBuilder(args);
        
        // Add Azure Key Vault
        if (!builder.Environment.IsDevelopment())
        {
            var keyVaultUrl = builder.Configuration["KeyVault:Url"];
            
            builder.Configuration.AddAzureKeyVault(
                new Uri(keyVaultUrl),
                new DefaultAzureCredential());
        }
        
        var app = builder.Build();
        app.Run();
    }
}

// Access secrets same as configuration
public class SecureService
{
    private readonly string _apiKey;
    
    public SecureService(IConfiguration configuration)
    {
        // Reads from Key Vault in production, user secrets in development
        _apiKey = configuration["ExternalApiKey"];
    }
}
```

### Protecting Sensitive Data

```csharp
public class DataProtectionService
{
    private readonly IDataProtectionProvider _dataProtectionProvider;
    
    public DataProtectionService(IDataProtectionProvider dataProtectionProvider)
    {
        _dataProtectionProvider = dataProtectionProvider;
    }
    
    // Encrypt sensitive data
    public string EncryptSensitiveData(string plainText)
    {
        var protector = _dataProtectionProvider.CreateProtector("SensitiveData");
        return protector.Protect(plainText);
    }
    
    // Decrypt sensitive data
    public string DecryptSensitiveData(string cipherText)
    {
        var protector = _dataProtectionProvider.CreateProtector("SensitiveData");
        return protector.Unprotect(cipherText);
    }
}

// Configuration
services.AddDataProtection()
    .PersistKeysToAzureBlobStorage(new Uri("..."))
    .ProtectKeysWithAzureKeyVault(new Uri("..."), new DefaultAzureCredential());

// Hash passwords (never store plain text!)
public class PasswordHasher
{
    public string HashPassword(string password)
    {
        // Use ASP.NET Core Identity's password hasher
        var hasher = new Microsoft.AspNetCore.Identity.PasswordHasher<string>();
        return hasher.HashPassword(null, password);
    }
    
    public bool VerifyPassword(string hashedPassword, string providedPassword)
    {
        var hasher = new Microsoft.AspNetCore.Identity.PasswordHasher<string>();
        var result = hasher.VerifyHashedPassword(null, hashedPassword, providedPassword);
        return result == PasswordVerificationResult.Success;
    }
}
```

---

## Key Takeaways

1. **Always authorize**: Check both authentication and object-level authorization
2. **Validate all input**: Never trust user input
3. **Use parameterized queries**: Prevent SQL injection
4. **Encode output**: Prevent XSS
5. **Set security headers**: Defense in depth
6. **Never hardcode secrets**: Use configuration and Key Vault
7. **Hash passwords**: Never store passwords in plain text
8. **Least privilege**: Give users minimum required permissions
9. **Fail securely**: Don't reveal sensitive information in errors
10. **Keep dependencies updated**: Regular security updates

---

## Additional Resources

- [OWASP API Security Top 10](https://owasp.org/www-project-api-security/)
- [ASP.NET Core Security](https://docs.microsoft.com/en-us/aspnet/core/security/)
- [Azure Key Vault](https://docs.microsoft.com/en-us/azure/key-vault/)
- [Data Protection in ASP.NET Core](https://docs.microsoft.com/en-us/aspnet/core/security/data-protection/)
