# Day 19: Authentication & Authorization

## Training Session (1 hour)

### Session Objectives
- Understand JWT authentication
- Implement authorization policies
- Use ASP.NET Core Identity
- Secure API endpoints
- Handle authentication errors

---

## Part 1: JWT Authentication Basics (15 minutes)

### JWT Structure

```
Header.Payload.Signature

eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.
eyJzdWIiOiIxMjM0NTY3ODkwIiwibmFtZSI6IkpvaG4gRG9lIiwiaWF0IjoxNTE2MjM5MDIyfQ.
SflKxwRJSMeKKF2QT4fwpMeJf36POk6yJV_adQssw5c
```

**Header**: Algorithm and token type
**Payload**: Claims (user data)
**Signature**: Verification hash

### Installing Dependencies

```bash
dotnet add package Microsoft.AspNetCore.Authentication.JwtBearer
dotnet add package System.IdentityModel.Tokens.Jwt
```

### Basic JWT Configuration

```csharp
// appsettings.json
{
  "Jwt": {
    "Key": "your-256-bit-secret-key-here-must-be-long-enough",
    "Issuer": "https://yourapi.com",
    "Audience": "https://yourapi.com",
    "ExpiryMinutes": 60
  }
}

// Program.cs
builder.Services.AddAuthentication(options =>
{
    options.DefaultAuthenticateScheme = JwtBearerDefaults.AuthenticationScheme;
    options.DefaultChallengeScheme = JwtBearerDefaults.AuthenticationScheme;
})
.AddJwtBearer(options =>
{
    options.TokenValidationParameters = new TokenValidationParameters
    {
        ValidateIssuer = true,
        ValidateAudience = true,
        ValidateLifetime = true,
        ValidateIssuerSigningKey = true,
        ValidIssuer = builder.Configuration["Jwt:Issuer"],
        ValidAudience = builder.Configuration["Jwt:Audience"],
        IssuerSigningKey = new SymmetricSecurityKey(
            Encoding.UTF8.GetBytes(builder.Configuration["Jwt:Key"]!))
    };
});

builder.Services.AddAuthorization();

// In middleware pipeline (after routing, before endpoints)
app.UseAuthentication();
app.UseAuthorization();
```

### Generating JWT Tokens

```csharp
public class TokenService
{
    private readonly IConfiguration configuration;
    
    public TokenService(IConfiguration configuration)
    {
        this.configuration = configuration;
    }
    
    public string GenerateToken(User user)
    {
        var claims = new[]
        {
            new Claim(ClaimTypes.NameIdentifier, user.Id.ToString()),
            new Claim(ClaimTypes.Name, user.Username),
            new Claim(ClaimTypes.Email, user.Email),
            new Claim(ClaimTypes.Role, user.Role),
            new Claim("premium", user.IsPremium.ToString())
        };
        
        var key = new SymmetricSecurityKey(
            Encoding.UTF8.GetBytes(configuration["Jwt:Key"]!));
        var credentials = new SigningCredentials(key, SecurityAlgorithms.HmacSha256);
        
        var token = new JwtSecurityToken(
            issuer: configuration["Jwt:Issuer"],
            audience: configuration["Jwt:Audience"],
            claims: claims,
            expires: DateTime.Now.AddMinutes(
                double.Parse(configuration["Jwt:ExpiryMinutes"]!)),
            signingCredentials: credentials
        );
        
        return new JwtSecurityTokenHandler().WriteToken(token);
    }
    
    public ClaimsPrincipal? ValidateToken(string token)
    {
        var tokenHandler = new JwtSecurityTokenHandler();
        var key = Encoding.UTF8.GetBytes(configuration["Jwt:Key"]!);
        
        try
        {
            var principal = tokenHandler.ValidateToken(token, new TokenValidationParameters
            {
                ValidateIssuerSigningKey = true,
                IssuerSigningKey = new SymmetricSecurityKey(key),
                ValidateIssuer = true,
                ValidIssuer = configuration["Jwt:Issuer"],
                ValidateAudience = true,
                ValidAudience = configuration["Jwt:Audience"],
                ValidateLifetime = true
            }, out SecurityToken validatedToken);
            
            return principal;
        }
        catch
        {
            return null;
        }
    }
}
```

### Authentication Controller

```csharp
[ApiController]
[Route("api/[controller]")]
public class AuthController : ControllerBase
{
    private readonly TokenService tokenService;
    private readonly IUserRepository userRepository;
    
    public AuthController(TokenService tokenService, IUserRepository userRepository)
    {
        this.tokenService = tokenService;
        this.userRepository = userRepository;
    }
    
    [HttpPost("login")]
    public async Task<IActionResult> Login([FromBody] LoginRequest request)
    {
        var user = await userRepository.GetByUsernameAsync(request.Username);
        
        if (user == null || !VerifyPassword(request.Password, user.PasswordHash))
        {
            return Unauthorized(new { message = "Invalid credentials" });
        }
        
        var token = tokenService.GenerateToken(user);
        
        return Ok(new
        {
            token,
            expiresIn = 3600,
            user = new
            {
                user.Id,
                user.Username,
                user.Email,
                user.Role
            }
        });
    }
    
    [HttpPost("register")]
    public async Task<IActionResult> Register([FromBody] RegisterRequest request)
    {
        if (await userRepository.ExistsByUsernameAsync(request.Username))
        {
            return Conflict(new { message = "Username already exists" });
        }
        
        var user = new User
        {
            Username = request.Username,
            Email = request.Email,
            PasswordHash = HashPassword(request.Password),
            Role = "User"
        };
        
        await userRepository.AddAsync(user);
        
        var token = tokenService.GenerateToken(user);
        
        return CreatedAtAction(nameof(GetProfile), new { }, new { token });
    }
    
    [Authorize]
    [HttpGet("profile")]
    public IActionResult GetProfile()
    {
        var userId = User.FindFirst(ClaimTypes.NameIdentifier)?.Value;
        var username = User.FindFirst(ClaimTypes.Name)?.Value;
        var email = User.FindFirst(ClaimTypes.Email)?.Value;
        var role = User.FindFirst(ClaimTypes.Role)?.Value;
        
        return Ok(new { userId, username, email, role });
    }
    
    [Authorize]
    [HttpPost("refresh")]
    public IActionResult RefreshToken()
    {
        var userId = User.FindFirst(ClaimTypes.NameIdentifier)?.Value;
        var user = userRepository.GetById(int.Parse(userId!));
        
        var newToken = tokenService.GenerateToken(user!);
        
        return Ok(new { token = newToken });
    }
}
```

---

## Part 2: Authorization (15 minutes)

### Role-Based Authorization

```csharp
[ApiController]
[Route("api/products")]
public class ProductsController : ControllerBase
{
    // Anyone can view
    [HttpGet]
    public IActionResult GetAll()
    {
        return Ok(GetProducts());
    }
    
    // Authenticated users only
    [Authorize]
    [HttpGet("{id}")]
    public IActionResult GetById(int id)
    {
        return Ok(GetProduct(id));
    }
    
    // Admin only
    [Authorize(Roles = "Admin")]
    [HttpPost]
    public IActionResult Create([FromBody] CreateProductRequest request)
    {
        return CreatedAtAction(nameof(GetById), new { id = 1 }, request);
    }
    
    // Admin or Manager
    [Authorize(Roles = "Admin,Manager")]
    [HttpPut("{id}")]
    public IActionResult Update(int id, [FromBody] UpdateProductRequest request)
    {
        return Ok();
    }
    
    // Admin only
    [Authorize(Roles = "Admin")]
    [HttpDelete("{id}")]
    public IActionResult Delete(int id)
    {
        return NoContent();
    }
}
```

### Policy-Based Authorization

```csharp
// Program.cs
builder.Services.AddAuthorization(options =>
{
    options.AddPolicy("RequireAdmin", policy =>
        policy.RequireRole("Admin"));
    
    options.AddPolicy("RequirePremium", policy =>
        policy.RequireClaim("premium", "True"));
    
    options.AddPolicy("MinimumAge", policy =>
        policy.Requirements.Add(new MinimumAgeRequirement(18)));
    
    options.AddPolicy("SameUserOrAdmin", policy =>
        policy.Requirements.Add(new SameUserOrAdminRequirement()));
});

// Custom requirement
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
        var birthDateClaim = context.User.FindFirst("birthdate");
        
        if (birthDateClaim != null &&
            DateTime.TryParse(birthDateClaim.Value, out var birthDate))
        {
            var age = DateTime.Today.Year - birthDate.Year;
            
            if (birthDate.Date > DateTime.Today.AddYears(-age))
            {
                age--;
            }
            
            if (age >= requirement.MinimumAge)
            {
                context.Succeed(requirement);
            }
        }
        
        return Task.CompletedTask;
    }
}

// Register handler
builder.Services.AddSingleton<IAuthorizationHandler, MinimumAgeHandler>();

// Usage
[Authorize(Policy = "RequirePremium")]
[HttpGet("premium-content")]
public IActionResult GetPremiumContent()
{
    return Ok("Premium content");
}
```

### Resource-Based Authorization

```csharp
public class SameUserOrAdminRequirement : IAuthorizationRequirement { }

public class SameUserOrAdminHandler : 
    AuthorizationHandler<SameUserOrAdminRequirement, Order>
{
    protected override Task HandleRequirementAsync(
        AuthorizationHandlerContext context,
        SameUserOrAdminRequirement requirement,
        Order resource)
    {
        var userId = context.User.FindFirst(ClaimTypes.NameIdentifier)?.Value;
        var isAdmin = context.User.IsInRole("Admin");
        
        if (isAdmin || resource.UserId.ToString() == userId)
        {
            context.Succeed(requirement);
        }
        
        return Task.CompletedTask;
    }
}

// Usage in controller
[Authorize]
[HttpPut("orders/{id}")]
public async Task<IActionResult> UpdateOrder(
    int id,
    [FromBody] UpdateOrderRequest request,
    [FromServices] IAuthorizationService authService)
{
    var order = await orderRepository.GetByIdAsync(id);
    
    if (order == null)
    {
        return NotFound();
    }
    
    var authResult = await authService.AuthorizeAsync(
        User,
        order,
        new SameUserOrAdminRequirement());
    
    if (!authResult.Succeeded)
    {
        return Forbid();
    }
    
    // Update order
    return Ok();
}
```

---

## Part 3: Claims-Based Authorization (12 minutes)

### Working with Claims

```csharp
public class ClaimsService
{
    public string GenerateTokenWithClaims(User user, List<Permission> permissions)
    {
        var claims = new List<Claim>
        {
            new(ClaimTypes.NameIdentifier, user.Id.ToString()),
            new(ClaimTypes.Name, user.Username),
            new(ClaimTypes.Email, user.Email),
            new(ClaimTypes.Role, user.Role),
            new("premium", user.IsPremium.ToString()),
            new("email_verified", user.EmailVerified.ToString())
        };
        
        // Add permission claims
        foreach (var permission in permissions)
        {
            claims.Add(new Claim("permission", permission.Name));
        }
        
        // Add custom claims
        if (!string.IsNullOrEmpty(user.Department))
        {
            claims.Add(new Claim("department", user.Department));
        }
        
        // Generate token with claims...
        return GenerateToken(claims);
    }
}

// Permission-based authorization
builder.Services.AddAuthorization(options =>
{
    options.AddPolicy("CanCreateProducts", policy =>
        policy.RequireClaim("permission", "products.create"));
    
    options.AddPolicy("CanDeleteProducts", policy =>
        policy.RequireClaim("permission", "products.delete"));
    
    options.AddPolicy("CanManageUsers", policy =>
        policy.RequireClaim("permission", "users.manage"));
});

[Authorize(Policy = "CanCreateProducts")]
[HttpPost]
public IActionResult Create([FromBody] CreateProductRequest request)
{
    return Ok();
}
```

### Custom Claims Transformation

```csharp
public class CustomClaimsTransformation : IClaimsTransformation
{
    private readonly IUserPermissionRepository permissionRepository;
    
    public CustomClaimsTransformation(IUserPermissionRepository permissionRepository)
    {
        this.permissionRepository = permissionRepository;
    }
    
    public async Task<ClaimsPrincipal> TransformAsync(ClaimsPrincipal principal)
    {
        var identity = principal.Identity as ClaimsIdentity;
        
        if (identity == null || !identity.IsAuthenticated)
        {
            return principal;
        }
        
        var userId = identity.FindFirst(ClaimTypes.NameIdentifier)?.Value;
        
        if (int.TryParse(userId, out var id))
        {
            var permissions = await permissionRepository.GetByUserIdAsync(id);
            
            foreach (var permission in permissions)
            {
                identity.AddClaim(new Claim("permission", permission.Name));
            }
        }
        
        return principal;
    }
}

// Register
builder.Services.AddTransient<IClaimsTransformation, CustomClaimsTransformation>();
```

---

## Part 4: API Key Authentication (10 minutes)

### API Key Configuration

```csharp
public class ApiKeyAuthenticationHandler : AuthenticationHandler<AuthenticationSchemeOptions>
{
    private const string ApiKeyHeaderName = "X-API-Key";
    private readonly IApiKeyRepository apiKeyRepository;
    
    public ApiKeyAuthenticationHandler(
        IOptionsMonitor<AuthenticationSchemeOptions> options,
        ILoggerFactory logger,
        UrlEncoder encoder,
        IApiKeyRepository apiKeyRepository)
        : base(options, logger, encoder)
    {
        this.apiKeyRepository = apiKeyRepository;
    }
    
    protected override async Task<AuthenticateResult> HandleAuthenticateAsync()
    {
        if (!Request.Headers.ContainsKey(ApiKeyHeaderName))
        {
            return AuthenticateResult.NoResult();
        }
        
        var apiKey = Request.Headers[ApiKeyHeaderName].ToString();
        
        var keyInfo = await apiKeyRepository.ValidateAsync(apiKey);
        
        if (keyInfo == null)
        {
            return AuthenticateResult.Fail("Invalid API Key");
        }
        
        var claims = new[]
        {
            new Claim(ClaimTypes.Name, keyInfo.Owner),
            new Claim("api_key_id", keyInfo.Id.ToString())
        };
        
        var identity = new ClaimsIdentity(claims, Scheme.Name);
        var principal = new ClaimsPrincipal(identity);
        var ticket = new AuthenticationTicket(principal, Scheme.Name);
        
        return AuthenticateResult.Success(ticket);
    }
}

// Register
builder.Services.AddAuthentication("ApiKey")
    .AddScheme<AuthenticationSchemeOptions, ApiKeyAuthenticationHandler>(
        "ApiKey", options => { });

// Usage
[Authorize(AuthenticationSchemes = "ApiKey")]
[HttpGet("external")]
public IActionResult GetExternalData()
{
    return Ok();
}
```

---

## Part 5: Best Practices (8 minutes)

### Security Best Practices

```csharp
// ✅ GOOD - Secure password hashing
public class PasswordHasher
{
    public string HashPassword(string password)
    {
        return BCrypt.Net.BCrypt.HashPassword(password, 12);
    }
    
    public bool VerifyPassword(string password, string hash)
    {
        return BCrypt.Net.BCrypt.Verify(password, hash);
    }
}

// ✅ GOOD - Refresh tokens
public class RefreshTokenService
{
    public async Task<string> GenerateRefreshTokenAsync(int userId)
    {
        var refreshToken = new RefreshToken
        {
            Token = Convert.ToBase64String(RandomNumberGenerator.GetBytes(64)),
            UserId = userId,
            ExpiresAt = DateTime.UtcNow.AddDays(7),
            CreatedAt = DateTime.UtcNow
        };
        
        await repository.AddAsync(refreshToken);
        return refreshToken.Token;
    }
    
    public async Task<User?> ValidateRefreshTokenAsync(string token)
    {
        var refreshToken = await repository.GetByTokenAsync(token);
        
        if (refreshToken == null || refreshToken.ExpiresAt < DateTime.UtcNow)
        {
            return null;
        }
        
        return await userRepository.GetByIdAsync(refreshToken.UserId);
    }
}

// ✅ GOOD - Token revocation
public interface ITokenBlacklistService
{
    Task BlacklistTokenAsync(string token);
    Task<bool> IsBlacklistedAsync(string token);
}

// ✅ GOOD - Rate limiting by user
builder.Services.AddRateLimiter(options =>
{
    options.AddPolicy("perUser", context =>
    {
        var username = context.User.FindFirst(ClaimTypes.Name)?.Value ?? "anonymous";
        
        return RateLimitPartition.GetFixedWindowLimiter(username, _ =>
            new FixedWindowRateLimiterOptions
            {
                PermitLimit = 100,
                Window = TimeSpan.FromMinutes(1)
            });
    });
});

[RequireRateLimiting("perUser")]
[Authorize]
[HttpGet]
public IActionResult GetData()
{
    return Ok();
}
```

### Error Handling for Auth

```csharp
builder.Services.AddAuthentication()
    .AddJwtBearer(options =>
    {
        options.Events = new JwtBearerEvents
        {
            OnAuthenticationFailed = context =>
            {
                if (context.Exception is SecurityTokenExpiredException)
                {
                    context.Response.Headers.Add("Token-Expired", "true");
                }
                return Task.CompletedTask;
            },
            OnChallenge = context =>
            {
                context.HandleResponse();
                context.Response.StatusCode = 401;
                context.Response.ContentType = "application/json";
                
                var result = JsonSerializer.Serialize(new
                {
                    error = "Unauthorized",
                    message = "You are not authorized to access this resource"
                });
                
                return context.Response.WriteAsync(result);
            },
            OnForbidden = context =>
            {
                context.Response.StatusCode = 403;
                context.Response.ContentType = "application/json";
                
                var result = JsonSerializer.Serialize(new
                {
                    error = "Forbidden",
                    message = "You don't have permission to access this resource"
                });
                
                return context.Response.WriteAsync(result);
            }
        };
    });
```

---

## Key Takeaways

1. **JWT**: Stateless authentication with claims
2. **Roles**: Simple role-based access control
3. **Policies**: Flexible authorization rules
4. **Claims**: Fine-grained permissions
5. **Security**: Hash passwords, use refresh tokens, implement rate limiting

---

## Next Session Preview
Tomorrow: Middleware and Filters in ASP.NET Core
