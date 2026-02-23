# Day 19: Practice Exercises

## Exercise 1: JWT Token Authentication (90 minutes)

Build a complete authentication system using JWT tokens.

### Requirements

Implement user registration, login, and JWT token generation with secure practices.

### Models

```csharp
public class User
{
    public int Id { get; set; }
    public string Username { get; set; } = string.Empty;
    public string Email { get; set; } = string.Empty;
    public string PasswordHash { get; set; } = string.Empty;
    public string Role { get; set; } = "User";
    public DateTime CreatedAt { get; set; }
    public DateTime? LastLoginAt { get; set; }
    public List<string> Permissions { get; set; } = new();
}

public class RegisterRequest
{
    public string Username { get; set; } = string.Empty;
    public string Email { get; set; } = string.Empty;
    public string Password { get; set; } = string.Empty;
    public string ConfirmPassword { get; set; } = string.Empty;
}

public class LoginRequest
{
    public string Username { get; set; } = string.Empty;
    public string Password { get; set; } = string.Empty;
}

public class AuthResponse
{
    public string Token { get; set; } = string.Empty;
    public string RefreshToken { get; set; } = string.Empty;
    public DateTime ExpiresAt { get; set; }
    public UserInfo User { get; set; } = null!;
}

public class UserInfo
{
    public int Id { get; set; }
    public string Username { get; set; } = string.Empty;
    public string Email { get; set; } = string.Empty;
    public string Role { get; set; } = string.Empty;
}
```

### TODO: Services/IAuthService.cs

```csharp
public interface IAuthService
{
    // TODO: Implement these methods
    Task<AuthResponse> RegisterAsync(RegisterRequest request);
    Task<AuthResponse> LoginAsync(LoginRequest request);
    Task<AuthResponse> RefreshTokenAsync(string refreshToken);
    Task<bool> ValidateTokenAsync(string token);
    string GenerateJwtToken(User user);
    string GenerateRefreshToken();
    string HashPassword(string password);
    bool VerifyPassword(string password, string hash);
}
```

### TODO: Services/AuthService.cs

```csharp
using System.IdentityModel.Tokens.Jwt;
using System.Security.Claims;
using System.Security.Cryptography;
using System.Text;
using Microsoft.IdentityModel.Tokens;

public class AuthService : IAuthService
{
    private readonly IConfiguration _configuration;
    private static readonly List<User> _users = new();
    private static readonly Dictionary<string, RefreshTokenData> _refreshTokens = new();
    private static int _nextUserId = 1;
    
    public AuthService(IConfiguration configuration)
    {
        _configuration = configuration;
    }
    
    public async Task<AuthResponse> RegisterAsync(RegisterRequest request)
    {
        // TODO: 
        // 1. Validate that username and email are unique
        // 2. Validate password complexity (min 8 chars, uppercase, lowercase, digit, special char)
        // 3. Verify password matches confirm password
        // 4. Hash the password using BCrypt or PBKDF2
        // 5. Create user with default "User" role
        // 6. Generate JWT token and refresh token
        // 7. Return AuthResponse
        
        throw new NotImplementedException();
    }
    
    public async Task<AuthResponse> LoginAsync(LoginRequest request)
    {
        // TODO:
        // 1. Find user by username
        // 2. Verify password hash
        // 3. Update LastLoginAt
        // 4. Generate JWT token and refresh token
        // 5. Return AuthResponse
        
        throw new NotImplementedException();
    }
    
    public string GenerateJwtToken(User user)
    {
        // TODO:
        // 1. Get JWT settings from configuration (secret, issuer, audience, expiration)
        // 2. Create claims: sub (user id), unique_name (username), email, role
        // 3. Add custom claims for permissions
        // 4. Create SecurityTokenDescriptor with claims, signing credentials, expiration
        // 5. Generate token using JwtSecurityTokenHandler
        // 6. Return token string
        
        throw new NotImplementedException();
    }
    
    public string GenerateRefreshToken()
    {
        // TODO:
        // 1. Generate random 32-byte token using RandomNumberGenerator
        // 2. Convert to Base64 string
        // 3. Store with expiration date (7 days)
        
        throw new NotImplementedException();
    }
    
    public string HashPassword(string password)
    {
        // TODO: Implement using BCrypt or PBKDF2
        // Use BCrypt: BCrypt.Net.BCrypt.HashPassword(password)
        // Or implement PBKDF2 with salt
        
        throw new NotImplementedException();
    }
    
    public bool VerifyPassword(string password, string hash)
    {
        // TODO: Verify password against hash
        // Use BCrypt: BCrypt.Net.BCrypt.Verify(password, hash)
        
        throw new NotImplementedException();
    }
}

public class RefreshTokenData
{
    public int UserId { get; set; }
    public DateTime ExpiresAt { get; set; }
}
```

### TODO: Controllers/AuthController.cs

```csharp
[ApiController]
[Route("api/[controller]")]
public class AuthController : ControllerBase
{
    private readonly IAuthService _authService;
    
    public AuthController(IAuthService authService)
    {
        _authService = authService;
    }
    
    [HttpPost("register")]
    public async Task<ActionResult<AuthResponse>> Register(RegisterRequest request)
    {
        // TODO: Call auth service and handle errors
        throw new NotImplementedException();
    }
    
    [HttpPost("login")]
    public async Task<ActionResult<AuthResponse>> Login(LoginRequest request)
    {
        // TODO: Call auth service and handle errors
        throw new NotImplementedException();
    }
    
    [HttpPost("refresh")]
    public async Task<ActionResult<AuthResponse>> RefreshToken([FromBody] string refreshToken)
    {
        // TODO: Validate and refresh token
        throw new NotImplementedException();
    }
    
    [HttpGet("me")]
    [Authorize]
    public ActionResult<UserInfo> GetCurrentUser()
    {
        // TODO: Get user info from claims
        throw new NotImplementedException();
    }
}
```

### TODO: Program.cs Configuration

```csharp
// Add JWT authentication
builder.Services.AddAuthentication(JwtBearerDefaults.AuthenticationScheme)
    .AddJwtBearer(options =>
    {
        // TODO: Configure token validation parameters
        // - ValidateIssuer
        // - ValidateAudience
        // - ValidateLifetime
        // - ValidateIssuerSigningKey
        // - Set IssuerSigningKey from configuration
    });

builder.Services.AddScoped<IAuthService, AuthService>();

// Add after var app = builder.Build();
app.UseAuthentication();
app.UseAuthorization();
```

### appsettings.json

```json
{
  "Jwt": {
    "Secret": "your-super-secret-key-min-32-characters-long",
    "Issuer": "your-app",
    "Audience": "your-app-users",
    "ExpirationMinutes": 60,
    "RefreshTokenExpirationDays": 7
  }
}
```

### Expected Behavior

```http
### Register new user
POST http://localhost:5000/api/auth/register
Content-Type: application/json

{
  "username": "john_doe",
  "email": "john@example.com",
  "password": "SecurePass123!",
  "confirmPassword": "SecurePass123!"
}

### Response
{
  "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
  "refreshToken": "base64-encoded-token",
  "expiresAt": "2024-03-15T10:30:00Z",
  "user": {
    "id": 1,
    "username": "john_doe",
    "email": "john@example.com",
    "role": "User"
  }
}

### Login
POST http://localhost:5000/api/auth/login
Content-Type: application/json

{
  "username": "john_doe",
  "password": "SecurePass123!"
}

### Get current user (requires token)
GET http://localhost:5000/api/auth/me
Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...
```

### Test Cases

1. **Registration**: Valid user, duplicate username, duplicate email, weak password
2. **Login**: Valid credentials, invalid username, invalid password
3. **Token Generation**: Valid token format, correct claims, proper expiration
4. **Protected Endpoint**: Access with valid token, without token, with expired token
5. **Refresh Token**: Valid refresh, expired refresh, invalid refresh

### Bonus Challenges

1. Implement email verification before login
2. Add password reset functionality
3. Implement account lockout after failed login attempts
4. Add two-factor authentication (TOTP)
5. Implement token blacklist for logout

---

## Exercise 2: Role-Based Authorization (75 minutes)

Implement role-based access control with multiple roles and permissions.

### Requirements

Create a product management system with different access levels based on user roles.

### Roles and Permissions

```csharp
public static class Roles
{
    public const string Admin = "Admin";
    public const string Manager = "Manager";
    public const string User = "User";
    public const string Guest = "Guest";
}

public static class Permissions
{
    // Product permissions
    public const string ProductsView = "products.view";
    public const string ProductsCreate = "products.create";
    public const string ProductsEdit = "products.edit";
    public const string ProductsDelete = "products.delete";
    
    // User permissions
    public const string UsersView = "users.view";
    public const string UsersManage = "users.manage";
    
    // Report permissions
    public const string ReportsView = "reports.view";
    public const string ReportsExport = "reports.export";
}

public static class RolePermissions
{
    public static readonly Dictionary<string, List<string>> Permissions = new()
    {
        {
            Roles.Admin, new List<string>
            {
                // TODO: Add all permissions
            }
        },
        {
            Roles.Manager, new List<string>
            {
                // TODO: Add manager permissions
            }
        },
        {
            Roles.User, new List<string>
            {
                // TODO: Add user permissions
            }
        },
        {
            Roles.Guest, new List<string>
            {
                // TODO: Add guest permissions
            }
        }
    };
}
```

### TODO: Controllers/ProductsController.cs

```csharp
[ApiController]
[Route("api/[controller]")]
[Authorize] // All endpoints require authentication
public class ProductsController : ControllerBase
{
    private static List<Product> _products = GenerateSampleProducts();
    
    // TODO: Anyone authenticated can view products
    [HttpGet]
    [Authorize(Roles = "Admin,Manager,User")]
    public ActionResult<IEnumerable<Product>> GetAll()
    {
        // Return all products
        throw new NotImplementedException();
    }
    
    // TODO: Anyone authenticated can view a single product
    [HttpGet("{id}")]
    [Authorize(Roles = "Admin,Manager,User")]
    public ActionResult<Product> GetById(int id)
    {
        // Return product by id
        throw new NotImplementedException();
    }
    
    // TODO: Only Admin and Manager can create products
    [HttpPost]
    [Authorize(Roles = "Admin,Manager")]
    public ActionResult<Product> Create(CreateProductDto dto)
    {
        // Create product
        throw new NotImplementedException();
    }
    
    // TODO: Only Admin and Manager can update products
    [HttpPut("{id}")]
    [Authorize(Roles = "Admin,Manager")]
    public ActionResult<Product> Update(int id, UpdateProductDto dto)
    {
        // Update product
        throw new NotImplementedException();
    }
    
    // TODO: Only Admin can delete products
    [HttpDelete("{id}")]
    [Authorize(Roles = "Admin")]
    public ActionResult Delete(int id)
    {
        // Delete product
        throw new NotImplementedException();
    }
    
    // TODO: Only Admin can bulk delete
    [HttpPost("bulk-delete")]
    [Authorize(Roles = "Admin")]
    public ActionResult BulkDelete([FromBody] List<int> ids)
    {
        // Delete multiple products
        throw new NotImplementedException();
    }
}
```

### TODO: Controllers/UsersController.cs

```csharp
[ApiController]
[Route("api/[controller]")]
[Authorize(Roles = "Admin")] // Only Admin can access user management
public class UsersController : ControllerBase
{
    // TODO: Get all users
    [HttpGet]
    public ActionResult<IEnumerable<UserInfo>> GetAll()
    {
        throw new NotImplementedException();
    }
    
    // TODO: Update user role
    [HttpPut("{id}/role")]
    public ActionResult UpdateRole(int id, [FromBody] string role)
    {
        throw new NotImplementedException();
    }
    
    // TODO: Delete user
    [HttpDelete("{id}")]
    public ActionResult Delete(int id)
    {
        throw new NotImplementedException();
    }
}
```

### Test Scenarios

```http
### Login as Admin
POST http://localhost:5000/api/auth/login
Content-Type: application/json

{
  "username": "admin",
  "password": "Admin123!"
}

### Create product as Admin (should succeed)
POST http://localhost:5000/api/products
Authorization: Bearer {{admin_token}}
Content-Type: application/json

{
  "name": "New Product",
  "price": 99.99,
  "stock": 100
}

### Login as User
POST http://localhost:5000/api/auth/login
Content-Type: application/json

{
  "username": "user",
  "password": "User123!"
}

### Create product as User (should fail with 403)
POST http://localhost:5000/api/products
Authorization: Bearer {{user_token}}
Content-Type: application/json

{
  "name": "New Product",
  "price": 99.99,
  "stock": 100
}

### Delete product as User (should fail with 403)
DELETE http://localhost:5000/api/products/1
Authorization: Bearer {{user_token}}
```

### Expected Behavior

1. **Admin**: Full access to all endpoints
2. **Manager**: Can view, create, and update products; cannot delete
3. **User**: Can only view products
4. **Guest**: Can view limited public information
5. **Unauthorized**: Returns 401
6. **Insufficient Permissions**: Returns 403

### Bonus Challenges

1. Create a role hierarchy system
2. Implement dynamic role assignment
3. Add role-based data filtering (users can only see their own data)
4. Create an audit log for role changes
5. Implement temporary role elevation

---

## Exercise 3: Policy-Based Authorization (90 minutes)

Implement complex authorization policies with custom requirements.

### Requirements

Create a document management system with policy-based authorization.

### Models

```csharp
public class Document
{
    public int Id { get; set; }
    public string Title { get; set; } = string.Empty;
    public string Content { get; set; } = string.Empty;
    public int OwnerId { get; set; }
    public string Department { get; set; } = string.Empty;
    public SecurityLevel SecurityLevel { get; set; }
    public DateTime CreatedAt { get; set; }
    public DateTime? LastModifiedAt { get; set; }
    public bool IsPublished { get; set; }
}

public enum SecurityLevel
{
    Public = 0,
    Internal = 1,
    Confidential = 2,
    Secret = 3
}

public class UserClaims
{
    public int UserId { get; set; }
    public string Department { get; set; } = string.Empty;
    public int SecurityClearance { get; set; }
    public DateTime EmploymentDate { get; set; }
    public bool IsContractor { get; set; }
}
```

### TODO: Authorization/Requirements.cs

```csharp
using Microsoft.AspNetCore.Authorization;

// Requirement: User must have minimum security clearance
public class MinimumSecurityClearanceRequirement : IAuthorizationRequirement
{
    public int MinimumClearance { get; }
    
    public MinimumSecurityClearanceRequirement(int minimumClearance)
    {
        MinimumClearance = minimumClearance;
    }
}

// Requirement: User must be in same department as resource
public class SameDepartmentRequirement : IAuthorizationRequirement
{
}

// Requirement: User must be document owner or admin
public class DocumentOwnerRequirement : IAuthorizationRequirement
{
}

// Requirement: User must have been employed for minimum duration
public class MinimumEmploymentDurationRequirement : IAuthorizationRequirement
{
    public int MinimumDays { get; }
    
    public MinimumEmploymentDurationRequirement(int minimumDays)
    {
        MinimumDays = minimumDays;
    }
}

// Requirement: Contractors cannot access confidential documents
public class NoContractorForConfidentialRequirement : IAuthorizationRequirement
{
}
```

### TODO: Authorization/Handlers.cs

```csharp
using Microsoft.AspNetCore.Authorization;

public class MinimumSecurityClearanceHandler 
    : AuthorizationHandler<MinimumSecurityClearanceRequirement>
{
    protected override Task HandleRequirementAsync(
        AuthorizationHandlerContext context,
        MinimumSecurityClearanceRequirement requirement)
    {
        // TODO:
        // 1. Get security clearance claim from user
        // 2. Parse clearance level
        // 3. Compare with requirement.MinimumClearance
        // 4. Call context.Succeed(requirement) if passes
        
        throw new NotImplementedException();
    }
}

public class SameDepartmentHandler 
    : AuthorizationHandler<SameDepartmentRequirement, Document>
{
    protected override Task HandleRequirementAsync(
        AuthorizationHandlerContext context,
        SameDepartmentRequirement requirement,
        Document resource)
    {
        // TODO:
        // 1. Get user department from claims
        // 2. Compare with resource.Department
        // 3. Admin role bypasses this check
        // 4. Call context.Succeed(requirement) if passes
        
        throw new NotImplementedException();
    }
}

public class DocumentOwnerHandler 
    : AuthorizationHandler<DocumentOwnerRequirement, Document>
{
    protected override Task HandleRequirementAsync(
        AuthorizationHandlerContext context,
        DocumentOwnerRequirement requirement,
        Document resource)
    {
        // TODO:
        // 1. Get user id from claims
        // 2. Check if user id matches resource.OwnerId OR user is Admin
        // 3. Call context.Succeed(requirement) if passes
        
        throw new NotImplementedException();
    }
}

public class MinimumEmploymentDurationHandler 
    : AuthorizationHandler<MinimumEmploymentDurationRequirement>
{
    protected override Task HandleRequirementAsync(
        AuthorizationHandlerContext context,
        MinimumEmploymentDurationRequirement requirement)
    {
        // TODO:
        // 1. Get employment date claim
        // 2. Calculate days since employment
        // 3. Compare with requirement.MinimumDays
        // 4. Call context.Succeed(requirement) if passes
        
        throw new NotImplementedException();
    }
}

public class NoContractorForConfidentialHandler 
    : AuthorizationHandler<NoContractorForConfidentialRequirement, Document>
{
    protected override Task HandleRequirementAsync(
        AuthorizationHandlerContext context,
        NoContractorForConfidentialRequirement requirement,
        Document resource)
    {
        // TODO:
        // 1. Check if user is contractor (claim)
        // 2. Check if document is confidential or secret
        // 3. Fail if contractor AND confidential
        // 4. Call context.Succeed(requirement) if passes
        
        throw new NotImplementedException();
    }
}
```

### TODO: Program.cs - Register Policies

```csharp
builder.Services.AddAuthorization(options =>
{
    // Policy: Can view internal documents
    options.AddPolicy("CanViewInternal", policy =>
    {
        // TODO: Require authentication and minimum clearance of 1
    });
    
    // Policy: Can view confidential documents
    options.AddPolicy("CanViewConfidential", policy =>
    {
        // TODO: Require minimum clearance of 2, employment > 90 days, not contractor
    });
    
    // Policy: Can edit document
    options.AddPolicy("CanEditDocument", policy =>
    {
        // TODO: Require document owner OR admin role
    });
    
    // Policy: Can delete document
    options.AddPolicy("CanDeleteDocument", policy =>
    {
        // TODO: Require document owner AND admin role
    });
    
    // Policy: Can access department resources
    options.AddPolicy("SameDepartmentAccess", policy =>
    {
        // TODO: Require same department OR admin role
    });
});

// Register handlers
builder.Services.AddSingleton<IAuthorizationHandler, MinimumSecurityClearanceHandler>();
builder.Services.AddSingleton<IAuthorizationHandler, SameDepartmentHandler>();
builder.Services.AddSingleton<IAuthorizationHandler, DocumentOwnerHandler>();
builder.Services.AddSingleton<IAuthorizationHandler, MinimumEmploymentDurationHandler>();
builder.Services.AddSingleton<IAuthorizationHandler, NoContractorForConfidentialHandler>();
```

### TODO: Controllers/DocumentsController.cs

```csharp
[ApiController]
[Route("api/[controller]")]
[Authorize]
public class DocumentsController : ControllerBase
{
    private readonly IAuthorizationService _authorizationService;
    private static List<Document> _documents = GenerateSampleDocuments();
    
    public DocumentsController(IAuthorizationService authorizationService)
    {
        _authorizationService = authorizationService;
    }
    
    [HttpGet]
    public ActionResult<IEnumerable<Document>> GetAll()
    {
        // TODO: Filter documents based on user's clearance level
        throw new NotImplementedException();
    }
    
    [HttpGet("{id}")]
    public async Task<ActionResult<Document>> GetById(int id)
    {
        var document = _documents.FirstOrDefault(d => d.Id == id);
        if (document == null) return NotFound();
        
        // TODO: Check authorization based on document security level
        // Use _authorizationService.AuthorizeAsync()
        
        throw new NotImplementedException();
    }
    
    [HttpPut("{id}")]
    public async Task<ActionResult<Document>> Update(int id, UpdateDocumentDto dto)
    {
        var document = _documents.FirstOrDefault(d => d.Id == id);
        if (document == null) return NotFound();
        
        // TODO: Check CanEditDocument policy with document as resource
        
        throw new NotImplementedException();
    }
    
    [HttpDelete("{id}")]
    public async Task<ActionResult> Delete(int id)
    {
        var document = _documents.FirstOrDefault(d => d.Id == id);
        if (document == null) return NotFound();
        
        // TODO: Check CanDeleteDocument policy with document as resource
        
        throw new NotImplementedException();
    }
    
    [HttpGet("department/{department}")]
    [Authorize(Policy = "SameDepartmentAccess")]
    public ActionResult<IEnumerable<Document>> GetByDepartment(string department)
    {
        // TODO: Return documents for specified department
        throw new NotImplementedException();
    }
}
```

### Test Cases

```http
### Get public documents (any authenticated user)
GET http://localhost:5000/api/documents?level=0
Authorization: Bearer {{user_token}}

### Get confidential document (requires clearance)
GET http://localhost:5000/api/documents/5
Authorization: Bearer {{admin_token}}

### Edit document as owner
PUT http://localhost:5000/api/documents/1
Authorization: Bearer {{owner_token}}
Content-Type: application/json

{
  "title": "Updated Title",
  "content": "Updated content"
}

### Try to edit document as non-owner (should fail)
PUT http://localhost:5000/api/documents/1
Authorization: Bearer {{other_user_token}}

### Delete document as admin owner
DELETE http://localhost:5000/api/documents/1
Authorization: Bearer {{admin_token}}
```

### Bonus Challenges

1. Implement time-based access (documents accessible only during business hours)
2. Create location-based policies (access from specific IP ranges)
3. Add document sharing with permission levels
4. Implement approval workflow for sensitive documents
5. Create audit trail for failed authorization attempts

---

## Exercise 4: Custom Authorization Requirements (75 minutes)

Build custom authorization requirements for complex business rules.

### Requirements

Implement authorization for a project management system with complex access rules.

### TODO: Create Custom Requirements

```csharp
// Requirement: User must be project member
public class ProjectMemberRequirement : IAuthorizationRequirement
{
}

// Requirement: User must have specific project role
public class ProjectRoleRequirement : IAuthorizationRequirement
{
    public List<string> AllowedRoles { get; }
    
    public ProjectRoleRequirement(params string[] roles)
    {
        AllowedRoles = roles.ToList();
    }
}

// Requirement: Action must be performed during project active phase
public class ProjectActivePhaseRequirement : IAuthorizationRequirement
{
}

// Requirement: User must have completed training
public class RequiredTrainingRequirement : IAuthorizationRequirement
{
    public List<string> RequiredTrainingModules { get; }
    
    public RequiredTrainingRequirement(params string[] modules)
    {
        RequiredTrainingModules = modules.ToList();
    }
}

// Requirement: User daily action limit not exceeded
public class ActionRateLimitRequirement : IAuthorizationRequirement
{
    public int MaxActionsPerDay { get; }
    
    public ActionRateLimitRequirement(int maxActions)
    {
        MaxActionsPerDay = maxActions;
    }
}
```

### TODO: Implement Handlers

```csharp
public class ProjectMemberHandler 
    : AuthorizationHandler<ProjectMemberRequirement, Project>
{
    private readonly IProjectRepository _projectRepository;
    
    public ProjectMemberHandler(IProjectRepository projectRepository)
    {
        _projectRepository = projectRepository;
    }
    
    protected override async Task HandleRequirementAsync(
        AuthorizationHandlerContext context,
        ProjectMemberRequirement requirement,
        Project resource)
    {
        // TODO:
        // 1. Get user id from claims
        // 2. Check if user is member of project
        // 3. Use _projectRepository.IsUserMemberAsync(resource.Id, userId)
        // 4. Succeed if member or admin
        
        throw new NotImplementedException();
    }
}

public class ProjectRoleHandler 
    : AuthorizationHandler<ProjectRoleRequirement, Project>
{
    private readonly IProjectRepository _projectRepository;
    
    public ProjectRoleHandler(IProjectRepository projectRepository)
    {
        _projectRepository = projectRepository;
    }
    
    protected override async Task HandleRequirementAsync(
        AuthorizationHandlerContext context,
        ProjectRoleRequirement requirement,
        Project resource)
    {
        // TODO:
        // 1. Get user id from claims
        // 2. Get user's role in project
        // 3. Check if role is in requirement.AllowedRoles
        // 4. Succeed if role matches or user is admin
        
        throw new NotImplementedException();
    }
}

public class ProjectActivePhaseHandler 
    : AuthorizationHandler<ProjectActivePhaseRequirement, Project>
{
    protected override Task HandleRequirementAsync(
        AuthorizationHandlerContext context,
        ProjectActivePhaseRequirement requirement,
        Project resource)
    {
        // TODO:
        // 1. Check resource.Status is "Active" or "InProgress"
        // 2. Check current date is between StartDate and EndDate
        // 3. Succeed if project is active
        
        throw new NotImplementedException();
    }
}

public class RequiredTrainingHandler 
    : AuthorizationHandler<RequiredTrainingRequirement>
{
    private readonly IUserTrainingRepository _trainingRepository;
    
    public RequiredTrainingHandler(IUserTrainingRepository trainingRepository)
    {
        _trainingRepository = trainingRepository;
    }
    
    protected override async Task HandleRequirementAsync(
        AuthorizationHandlerContext context,
        RequiredTrainingRequirement requirement)
    {
        // TODO:
        // 1. Get user id from claims
        // 2. Get completed training modules for user
        // 3. Check if all required modules are completed
        // 4. Succeed if all training completed
        
        throw new NotImplementedException();
    }
}

public class ActionRateLimitHandler 
    : AuthorizationHandler<ActionRateLimitRequirement>
{
    private readonly IActionLogRepository _actionLogRepository;
    
    public ActionRateLimitHandler(IActionLogRepository actionLogRepository)
    {
        _actionLogRepository = actionLogRepository;
    }
    
    protected override async Task HandleRequirementAsync(
        AuthorizationHandlerContext context,
        ActionRateLimitRequirement requirement)
    {
        // TODO:
        // 1. Get user id from claims
        // 2. Get action count for user today
        // 3. Compare with requirement.MaxActionsPerDay
        // 4. Succeed if under limit
        
        throw new NotImplementedException();
    }
}
```

### TODO: Define Complex Policies

```csharp
builder.Services.AddAuthorization(options =>
{
    options.AddPolicy("CanViewProject", policy =>
    {
        // TODO: User must be project member
    });
    
    options.AddPolicy("CanEditProject", policy =>
    {
        // TODO: User must be project member with Manager or Lead role
    });
    
    options.AddPolicy("CanDeleteProject", policy =>
    {
        // TODO: User must be project Lead AND have DeleteProjects training
    });
    
    options.AddPolicy("CanCreateTask", policy =>
    {
        // TODO: User must be project member, project in active phase, 
        //       under action rate limit (50/day)
    });
    
    options.AddPolicy("CanApproveTask", policy =>
    {
        // TODO: User must be Manager or Lead, have Approval training
    });
});
```

### Expected Implementation

Full implementation with repositories, controllers, and test scenarios.

### Bonus Challenges

1. Implement cascading authorization (team > project > task)
2. Add conditional policies based on resource state
3. Create authorization middleware for logging
4. Implement temporary permission grants
5. Add authorization caching for performance

---

## Exercise 5: API Key Authentication (60 minutes)

Implement API key-based authentication for service-to-service communication.

### Requirements

Create an authentication system that supports both JWT (for users) and API keys (for services).

### TODO: Models

```csharp
public class ApiKey
{
    public int Id { get; set; }
    public string Key { get; set; } = string.Empty;
    public string Name { get; set; } = string.Empty;
    public string Owner { get; set; } = string.Empty;
    public DateTime CreatedAt { get; set; }
    public DateTime? ExpiresAt { get; set; }
    public bool IsActive { get; set; }
    public List<string> AllowedEndpoints { get; set; } = new();
    public int RequestsPerDay { get; set; }
    public int RequestsToday { get; set; }
    public string IpWhitelist { get; set; } = string.Empty;
}
```

### TODO: Authentication/ApiKeyAuthenticationHandler.cs

```csharp
using Microsoft.AspNetCore.Authentication;
using Microsoft.Extensions.Options;
using System.Security.Claims;
using System.Text.Encodings.Web;

public class ApiKeyAuthenticationOptions : AuthenticationSchemeOptions
{
    public const string DefaultScheme = "ApiKey";
    public string HeaderName { get; set; } = "X-API-Key";
}

public class ApiKeyAuthenticationHandler 
    : AuthenticationHandler<ApiKeyAuthenticationOptions>
{
    private readonly IApiKeyRepository _apiKeyRepository;
    
    public ApiKeyAuthenticationHandler(
        IOptionsMonitor<ApiKeyAuthenticationOptions> options,
        ILoggerFactory logger,
        UrlEncoder encoder,
        ISystemClock clock,
        IApiKeyRepository apiKeyRepository)
        : base(options, logger, encoder, clock)
    {
        _apiKeyRepository = apiKeyRepository;
    }
    
    protected override async Task<AuthenticateResult> HandleAuthenticateAsync()
    {
        // TODO:
        // 1. Check if X-API-Key header exists
        // 2. Validate API key format
        // 3. Lookup API key in repository
        // 4. Verify key is active and not expired
        // 5. Check rate limit (RequestsPerDay)
        // 6. Verify IP whitelist if configured
        // 7. Check if endpoint is in AllowedEndpoints
        // 8. Create claims principal with key information
        // 9. Return AuthenticateResult.Success or Fail
        
        throw new NotImplementedException();
    }
}
```

### TODO: Configure Multiple Authentication Schemes

```csharp
// Program.cs
builder.Services.AddAuthentication(options =>
{
    options.DefaultScheme = "MultiScheme";
    options.DefaultChallengeScheme = "MultiScheme";
})
.AddJwtBearer(options =>
{
    // JWT configuration for user authentication
})
.AddScheme<ApiKeyAuthenticationOptions, ApiKeyAuthenticationHandler>(
    ApiKeyAuthenticationOptions.DefaultScheme, 
    options => { })
.AddPolicyScheme("MultiScheme", "Multi Scheme", options =>
{
    options.ForwardDefaultSelector = context =>
    {
        // TODO: Choose scheme based on request
        // If has X-API-Key header, use ApiKey scheme
        // Otherwise use JWT scheme
        throw new NotImplementedException();
    };
});
```

### TODO: API Key Management Controller

```csharp
[ApiController]
[Route("api/[controller]")]
[Authorize(Roles = "Admin")]
public class ApiKeysController : ControllerBase
{
    private readonly IApiKeyRepository _repository;
    
    public ApiKeysController(IApiKeyRepository repository)
    {
        _repository = repository;
    }
    
    [HttpPost]
    public async Task<ActionResult<ApiKeyResponse>> CreateApiKey(CreateApiKeyRequest request)
    {
        // TODO:
        // 1. Generate secure API key (32+ random bytes, Base64)
        // 2. Hash the key for storage
        // 3. Save API key with configuration
        // 4. Return unhashed key (only time it's shown)
        
        throw new NotImplementedException();
    }
    
    [HttpGet]
    public async Task<ActionResult<IEnumerable<ApiKeyInfo>>> GetAll()
    {
        // TODO: Return all API keys (without actual key values)
        throw new NotImplementedException();
    }
    
    [HttpPut("{id}/revoke")]
    public async Task<ActionResult> RevokeApiKey(int id)
    {
        // TODO: Deactivate API key
        throw new NotImplementedException();
    }
    
    [HttpPut("{id}/rotate")]
    public async Task<ActionResult<ApiKeyResponse>> RotateApiKey(int id)
    {
        // TODO: Generate new key, invalidate old key
        throw new NotImplementedException();
    }
}

public class CreateApiKeyRequest
{
    public string Name { get; set; } = string.Empty;
    public string Owner { get; set; } = string.Empty;
    public int ExpirationDays { get; set; }
    public List<string> AllowedEndpoints { get; set; } = new();
    public int RequestsPerDay { get; set; } = 1000;
    public string? IpWhitelist { get; set; }
}

public class ApiKeyResponse
{
    public int Id { get; set; }
    public string Key { get; set; } = string.Empty; // Only returned on creation
    public string Name { get; set; } = string.Empty;
    public DateTime ExpiresAt { get; set; }
}
```

### Test Cases

```http
### Create API Key (Admin only)
POST http://localhost:5000/api/apikeys
Authorization: Bearer {{admin_jwt_token}}
Content-Type: application/json

{
  "name": "Mobile App Service",
  "owner": "mobile-team",
  "expirationDays": 365,
  "allowedEndpoints": ["/api/products", "/api/orders"],
  "requestsPerDay": 5000,
  "ipWhitelist": "192.168.1.0/24,10.0.0.0/8"
}

### Use API Key to access products
GET http://localhost:5000/api/products
X-API-Key: your-api-key-here

### Use JWT to access products (should also work)
GET http://localhost:5000/api/products
Authorization: Bearer {{jwt_token}}

### Rate limit test (exceed daily limit)
GET http://localhost:5000/api/products
X-API-Key: {{rate_limited_key}}
```

### Expected Behavior

1. API keys work for service-to-service calls
2. JWT tokens work for user authentication
3. Both can access same endpoints (different auth schemes)
4. Rate limiting enforced per API key
5. IP whitelist enforced if configured
6. Endpoint restrictions enforced

### Bonus Challenges

1. Implement API key scopes (read, write, delete)
2. Add usage analytics per API key
3. Implement key rotation reminder notifications
4. Create API key hierarchy (master/sub keys)
5. Add webhook signing with API keys

---

## Summary

These exercises cover:
- JWT token generation and validation
- Role-based authorization with multiple roles
- Policy-based authorization with custom requirements
- Complex custom authorization handlers
- API key authentication for services
- Multi-scheme authentication support
- Rate limiting and IP restrictions
- Security best practices

Total estimated time: 480 minutes (8 hours)
