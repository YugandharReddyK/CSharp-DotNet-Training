# Day 38: Practice Exercises - Authentication & Core APIs

## Exercise 1: Complete Authentication Implementation

### TODO: Implement RefreshToken Storage

**File: src/ECommerce.Core/Entities/RefreshToken.cs**

```csharp
namespace ECommerce.Core.Entities;

public class RefreshToken
{
    public int Id { get; set; }
    public int UserId { get; set; }
    public string Token { get; set; } = string.Empty;
    public DateTime ExpiresAt { get; set; }
    public DateTime CreatedAt { get; set; }
    public DateTime? RevokedAt { get; set; }
    public bool IsExpired => DateTime.UtcNow >= ExpiresAt;
    public bool IsRevoked => RevokedAt != null;
    public bool IsActive => !IsRevoked && !IsExpired;

    // Navigation properties
    public User User { get; set; } = null!;
}
```

### TODO: Add RefreshToken to DbContext

**File: src/ECommerce.Infrastructure/Data/ECommerceDbContext.cs**

```csharp
// Add DbSet
public DbSet<RefreshToken> RefreshTokens => Set<RefreshToken>();

// Add configuration in OnModelCreating
modelBuilder.Entity<RefreshToken>(entity =>
{
    entity.HasKey(e => e.Id);
    entity.Property(e => e.Token).IsRequired().HasMaxLength(500);
    entity.HasIndex(e => e.Token).IsUnique();

    entity.HasOne(e => e.User)
          .WithMany()
          .HasForeignKey(e => e.UserId)
          .OnDelete(DeleteBehavior.Cascade);
});
```

### TODO: Update IUnitOfWork Interface

```csharp
public interface IUnitOfWork : IDisposable
{
    // ... existing repositories
    IRepository<RefreshToken> RefreshTokens { get; }
    
    // ... rest of interface
}
```

### TODO: Update UnitOfWork Implementation

```csharp
private IRepository<RefreshToken>? _refreshTokens;

public IRepository<RefreshToken> RefreshTokens =>
    _refreshTokens ??= new Repository<RefreshToken>(_context);
```

### TODO: Update AuthService to Store Refresh Tokens

```csharp
// In RegisterAsync and LoginAsync methods, save refresh token:
public async Task<AuthResponse> LoginAsync(LoginRequest request)
{
    // ... existing validation code

    // Generate tokens
    var token = GenerateJwtToken(user);
    var refreshToken = GenerateRefreshToken();

    // Save refresh token to database
    var refreshTokenEntity = new RefreshToken
    {
        UserId = user.Id,
        Token = refreshToken,
        ExpiresAt = DateTime.UtcNow.AddDays(_jwtSettings.RefreshTokenExpirationInDays),
        CreatedAt = DateTime.UtcNow
    };

    await _unitOfWork.RefreshTokens.AddAsync(refreshTokenEntity);
    await _unitOfWork.SaveChangesAsync();

    return new AuthResponse(
        user.Id,
        user.Email,
        user.FirstName,
        user.LastName,
        user.Role,
        token,
        refreshToken,
        DateTime.UtcNow.AddMinutes(_jwtSettings.ExpirationInMinutes)
    );
}

// Update RefreshTokenAsync to validate stored token:
public async Task<AuthResponse> RefreshTokenAsync(RefreshTokenRequest request)
{
    var principal = GetPrincipalFromExpiredToken(request.Token);
    var email = principal.FindFirst(ClaimTypes.Email)?.Value;

    if (string.IsNullOrEmpty(email))
        throw new UnauthorizedAccessException("Invalid token");

    var user = await _unitOfWork.Users
        .FirstOrDefaultAsync(u => u.Email == email);

    if (user == null || !user.IsActive)
        throw new UnauthorizedAccessException("Invalid token");

    // Validate refresh token
    var storedToken = await _unitOfWork.RefreshTokens
        .FirstOrDefaultAsync(rt => rt.Token == request.RefreshToken && rt.UserId == user.Id);

    if (storedToken == null || !storedToken.IsActive)
        throw new UnauthorizedAccessException("Invalid or expired refresh token");

    // Revoke old token
    storedToken.RevokedAt = DateTime.UtcNow;
    _unitOfWork.RefreshTokens.Update(storedToken);

    // Generate new tokens
    var newToken = GenerateJwtToken(user);
    var newRefreshToken = GenerateRefreshToken();

    // Save new refresh token
    var newRefreshTokenEntity = new RefreshToken
    {
        UserId = user.Id,
        Token = newRefreshToken,
        ExpiresAt = DateTime.UtcNow.AddDays(_jwtSettings.RefreshTokenExpirationInDays),
        CreatedAt = DateTime.UtcNow
    };

    await _unitOfWork.RefreshTokens.AddAsync(newRefreshTokenEntity);
    await _unitOfWork.SaveChangesAsync();

    return new AuthResponse(
        user.Id,
        user.Email,
        user.FirstName,
        user.LastName,
        user.Role,
        newToken,
        newRefreshToken,
        DateTime.UtcNow.AddMinutes(_jwtSettings.ExpirationInMinutes)
    );
}
```

### TODO: Implement Logout with Token Revocation

```csharp
// Add to IAuthService
Task LogoutAsync(string userId, string refreshToken);

// Add to AuthService
public async Task LogoutAsync(string userId, string refreshToken)
{
    var tokens = await _unitOfWork.RefreshTokens
        .FindAsync(rt => rt.UserId == int.Parse(userId) && rt.Token == refreshToken);

    foreach (var token in tokens)
    {
        token.RevokedAt = DateTime.UtcNow;
        _unitOfWork.RefreshTokens.Update(token);
    }

    await _unitOfWork.SaveChangesAsync();
}

// Update AuthController Logout method
[Authorize]
[HttpPost("logout")]
public async Task<ActionResult> Logout([FromBody] RefreshTokenRequest request)
{
    var userId = User.FindFirst(ClaimTypes.NameIdentifier)?.Value;
    if (userId != null)
    {
        await _authService.LogoutAsync(userId, request.RefreshToken);
    }
    return Ok(new { message = "Logged out successfully" });
}
```

### TODO: Create Migration

```powershell
dotnet ef migrations add AddRefreshToken
dotnet ef database update
```

---

## Exercise 2: Categories API

### TODO: Create Category Service

**File: src/ECommerce.Application/Interfaces/ICategoryService.cs**

```csharp
using ECommerce.Application.DTOs;

namespace ECommerce.Application.Interfaces;

public interface ICategoryService
{
    Task<IEnumerable<CategoryDto>> GetAllAsync();
    Task<CategoryDto?> GetByIdAsync(int id);
    Task<CategoryDto?> GetBySlugAsync(string slug);
    Task<CategoryDto> CreateAsync(CreateCategoryRequest request);
    Task<CategoryDto> UpdateAsync(int id, UpdateCategoryRequest request);
    Task<bool> DeleteAsync(int id);
}
```

### TODO: Create Category DTOs

**File: src/ECommerce.Application/DTOs/CategoryDtos.cs**

```csharp
namespace ECommerce.Application.DTOs;

public record CategoryDto(
    int Id,
    string Name,
    string? Description,
    string Slug,
    int? ParentCategoryId,
    string? ParentCategoryName,
    int SubCategoriesCount,
    int ProductsCount
);

public record CreateCategoryRequest(
    string Name,
    string? Description,
    string Slug,
    int? ParentCategoryId
);

public record UpdateCategoryRequest(
    string Name,
    string? Description,
    string Slug,
    int? ParentCategoryId
);
```

### TODO: Implement Category Service

**File: src/ECommerce.Application/Services/CategoryService.cs**

```csharp
using ECommerce.Application.DTOs;
using ECommerce.Application.Interfaces;
using ECommerce.Core.Entities;
using ECommerce.Core.Interfaces;

namespace ECommerce.Application.Services;

public class CategoryService : ICategoryService
{
    private readonly IUnitOfWork _unitOfWork;

    public CategoryService(IUnitOfWork unitOfWork)
    {
        _unitOfWork = unitOfWork;
    }

    public async Task<IEnumerable<CategoryDto>> GetAllAsync()
    {
        var categories = await _unitOfWork.Categories.GetAllAsync();

        return categories.Select(c => new CategoryDto(
            c.Id,
            c.Name,
            c.Description,
            c.Slug,
            c.ParentCategoryId,
            c.ParentCategory?.Name,
            c.SubCategories.Count,
            c.Products.Count
        ));
    }

    public async Task<CategoryDto?> GetByIdAsync(int id)
    {
        var category = await _unitOfWork.Categories.GetByIdAsync(id);
        if (category == null) return null;

        return new CategoryDto(
            category.Id,
            category.Name,
            category.Description,
            category.Slug,
            category.ParentCategoryId,
            category.ParentCategory?.Name,
            category.SubCategories.Count,
            category.Products.Count
        );
    }

    public async Task<CategoryDto?> GetBySlugAsync(string slug)
    {
        var category = await _unitOfWork.Categories
            .FirstOrDefaultAsync(c => c.Slug == slug);

        if (category == null) return null;

        return new CategoryDto(
            category.Id,
            category.Name,
            category.Description,
            category.Slug,
            category.ParentCategoryId,
            category.ParentCategory?.Name,
            category.SubCategories.Count,
            category.Products.Count
        );
    }

    public async Task<CategoryDto> CreateAsync(CreateCategoryRequest request)
    {
        // Check if slug already exists
        var existingCategory = await _unitOfWork.Categories
            .FirstOrDefaultAsync(c => c.Slug == request.Slug);

        if (existingCategory != null)
            throw new InvalidOperationException("Category with this slug already exists");

        var category = new Category
        {
            Name = request.Name,
            Description = request.Description,
            Slug = request.Slug,
            ParentCategoryId = request.ParentCategoryId,
            CreatedAt = DateTime.UtcNow
        };

        await _unitOfWork.Categories.AddAsync(category);
        await _unitOfWork.SaveChangesAsync();

        return await GetByIdAsync(category.Id) 
            ?? throw new Exception("Failed to retrieve created category");
    }

    public async Task<CategoryDto> UpdateAsync(int id, UpdateCategoryRequest request)
    {
        var category = await _unitOfWork.Categories.GetByIdAsync(id);
        if (category == null)
            throw new KeyNotFoundException($"Category with ID {id} not found");

        // Check if slug is taken by another category
        var existingCategory = await _unitOfWork.Categories
            .FirstOrDefaultAsync(c => c.Slug == request.Slug && c.Id != id);

        if (existingCategory != null)
            throw new InvalidOperationException("Category with this slug already exists");

        category.Name = request.Name;
        category.Description = request.Description;
        category.Slug = request.Slug;
        category.ParentCategoryId = request.ParentCategoryId;
        category.UpdatedAt = DateTime.UtcNow;

        _unitOfWork.Categories.Update(category);
        await _unitOfWork.SaveChangesAsync();

        return await GetByIdAsync(category.Id)
            ?? throw new Exception("Failed to retrieve updated category");
    }

    public async Task<bool> DeleteAsync(int id)
    {
        var category = await _unitOfWork.Categories.GetByIdAsync(id);
        if (category == null) return false;

        // Check if category has products
        if (category.Products.Any())
            throw new InvalidOperationException("Cannot delete category with products");

        _unitOfWork.Categories.Remove(category);
        await _unitOfWork.SaveChangesAsync();

        return true;
    }
}
```

### TODO: Create Categories Controller

**File: src/ECommerce.Api/Controllers/CategoriesController.cs**

```csharp
using ECommerce.Application.DTOs;
using ECommerce.Application.Interfaces;
using Microsoft.AspNetCore.Authorization;
using Microsoft.AspNetCore.Mvc;

namespace ECommerce.Api.Controllers;

[ApiController]
[Route("api/[controller]")]
public class CategoriesController : ControllerBase
{
    private readonly ICategoryService _categoryService;

    public CategoriesController(ICategoryService categoryService)
    {
        _categoryService = categoryService;
    }

    [HttpGet]
    public async Task<ActionResult<IEnumerable<CategoryDto>>> GetCategories()
    {
        var categories = await _categoryService.GetAllAsync();
        return Ok(categories);
    }

    [HttpGet("{id}")]
    public async Task<ActionResult<CategoryDto>> GetCategory(int id)
    {
        var category = await _categoryService.GetByIdAsync(id);
        if (category == null)
            return NotFound();

        return Ok(category);
    }

    [HttpGet("slug/{slug}")]
    public async Task<ActionResult<CategoryDto>> GetCategoryBySlug(string slug)
    {
        var category = await _categoryService.GetBySlugAsync(slug);
        if (category == null)
            return NotFound();

        return Ok(category);
    }

    [Authorize(Policy = "Admin")]
    [HttpPost]
    public async Task<ActionResult<CategoryDto>> CreateCategory([FromBody] CreateCategoryRequest request)
    {
        try
        {
            var category = await _categoryService.CreateAsync(request);
            return CreatedAtAction(nameof(GetCategory), new { id = category.Id }, category);
        }
        catch (InvalidOperationException ex)
        {
            return BadRequest(new { message = ex.Message });
        }
    }

    [Authorize(Policy = "Admin")]
    [HttpPut("{id}")]
    public async Task<ActionResult<CategoryDto>> UpdateCategory(int id, [FromBody] UpdateCategoryRequest request)
    {
        try
        {
            var category = await _categoryService.UpdateAsync(id, request);
            return Ok(category);
        }
        catch (KeyNotFoundException)
        {
            return NotFound();
        }
        catch (InvalidOperationException ex)
        {
            return BadRequest(new { message = ex.Message });
        }
    }

    [Authorize(Policy = "Admin")]
    [HttpDelete("{id}")]
    public async Task<ActionResult> DeleteCategory(int id)
    {
        try
        {
            var deleted = await _categoryService.DeleteAsync(id);
            if (!deleted)
                return NotFound();

            return NoContent();
        }
        catch (InvalidOperationException ex)
        {
            return BadRequest(new { message = ex.Message });
        }
    }
}
```

### TODO: Register Service in Program.cs

```csharp
builder.Services.AddScoped<ICategoryService, CategoryService>();
```

---

## Exercise 3: Shopping Cart API

### TODO: Create Cart Service Interface

**File: src/ECommerce.Application/Interfaces/ICartService.cs**

```csharp
using ECommerce.Application.DTOs;

namespace ECommerce.Application.Interfaces;

public interface ICartService
{
    Task<CartDto> GetCartAsync(int userId);
    Task<CartDto> AddItemAsync(int userId, AddCartItemRequest request);
    Task<CartDto> UpdateItemAsync(int userId, int itemId, UpdateCartItemRequest request);
    Task<CartDto> RemoveItemAsync(int userId, int itemId);
    Task ClearCartAsync(int userId);
}
```

### TODO: Create Cart DTOs

**File: src/ECommerce.Application/DTOs/CartDtos.cs**

```csharp
namespace ECommerce.Application.DTOs;

public record CartDto(
    int Id,
    int UserId,
    List<CartItemDto> Items,
    decimal SubTotal,
    int ItemCount
);

public record CartItemDto(
    int Id,
    int ProductId,
    string ProductName,
    string ProductSku,
    decimal Price,
    int Quantity,
    decimal Total,
    int AvailableStock,
    string? ImageUrl
);

public record AddCartItemRequest(
    int ProductId,
    int Quantity
);

public record UpdateCartItemRequest(
    int Quantity
);
```

### TODO: Implement Cart Service

**File: src/ECommerce.Application/Services/CartService.cs**

```csharp
using ECommerce.Application.DTOs;
using ECommerce.Application.Interfaces;
using ECommerce.Core.Entities;
using ECommerce.Core.Interfaces;

namespace ECommerce.Application.Services;

public class CartService : ICartService
{
    private readonly IUnitOfWork _unitOfWork;

    public CartService(IUnitOfWork unitOfWork)
    {
        _unitOfWork = unitOfWork;
    }

    public async Task<CartDto> GetCartAsync(int userId)
    {
        var cart = await _unitOfWork.ShoppingCarts
            .FirstOrDefaultAsync(c => c.UserId == userId);

        if (cart == null)
        {
            // Create cart if it doesn't exist
            cart = new ShoppingCart
            {
                UserId = userId,
                CreatedAt = DateTime.UtcNow
            };

            await _unitOfWork.ShoppingCarts.AddAsync(cart);
            await _unitOfWork.SaveChangesAsync();
        }

        return MapToDto(cart);
    }

    public async Task<CartDto> AddItemAsync(int userId, AddCartItemRequest request)
    {
        // Get or create cart
        var cart = await _unitOfWork.ShoppingCarts
            .FirstOrDefaultAsync(c => c.UserId == userId);

        if (cart == null)
        {
            cart = new ShoppingCart
            {
                UserId = userId,
                CreatedAt = DateTime.UtcNow
            };
            await _unitOfWork.ShoppingCarts.AddAsync(cart);
            await _unitOfWork.SaveChangesAsync();
        }

        // Get product
        var product = await _unitOfWork.Products.GetByIdAsync(request.ProductId);
        if (product == null)
            throw new KeyNotFoundException($"Product with ID {request.ProductId} not found");

        if (!product.IsActive)
            throw new InvalidOperationException("Product is not available");

        if (product.StockQuantity < request.Quantity)
            throw new InvalidOperationException($"Only {product.StockQuantity} items available in stock");

        // Check if item already exists in cart
        var existingItem = cart.Items.FirstOrDefault(i => i.ProductId == request.ProductId);

        if (existingItem != null)
        {
            // Update quantity
            existingItem.Quantity += request.Quantity;

            if (product.StockQuantity < existingItem.Quantity)
                throw new InvalidOperationException($"Only {product.StockQuantity} items available in stock");

            _unitOfWork.CartItems.Update(existingItem);
        }
        else
        {
            // Add new item
            var cartItem = new CartItem
            {
                ShoppingCartId = cart.Id,
                ProductId = request.ProductId,
                Quantity = request.Quantity,
                PriceAtAdd = product.DiscountPrice ?? product.Price,
                AddedAt = DateTime.UtcNow
            };

            await _unitOfWork.CartItems.AddAsync(cartItem);
        }

        cart.UpdatedAt = DateTime.UtcNow;
        await _unitOfWork.SaveChangesAsync();

        return await GetCartAsync(userId);
    }

    public async Task<CartDto> UpdateItemAsync(int userId, int itemId, UpdateCartItemRequest request)
    {
        var cart = await _unitOfWork.ShoppingCarts
            .FirstOrDefaultAsync(c => c.UserId == userId);

        if (cart == null)
            throw new KeyNotFoundException("Cart not found");

        var cartItem = cart.Items.FirstOrDefault(i => i.Id == itemId);
        if (cartItem == null)
            throw new KeyNotFoundException("Cart item not found");

        if (request.Quantity <= 0)
            throw new InvalidOperationException("Quantity must be greater than 0");

        // Check stock
        var product = await _unitOfWork.Products.GetByIdAsync(cartItem.ProductId);
        if (product == null || !product.IsActive)
            throw new InvalidOperationException("Product is not available");

        if (product.StockQuantity < request.Quantity)
            throw new InvalidOperationException($"Only {product.StockQuantity} items available in stock");

        cartItem.Quantity = request.Quantity;
        _unitOfWork.CartItems.Update(cartItem);

        cart.UpdatedAt = DateTime.UtcNow;
        await _unitOfWork.SaveChangesAsync();

        return await GetCartAsync(userId);
    }

    public async Task<CartDto> RemoveItemAsync(int userId, int itemId)
    {
        var cart = await _unitOfWork.ShoppingCarts
            .FirstOrDefaultAsync(c => c.UserId == userId);

        if (cart == null)
            throw new KeyNotFoundException("Cart not found");

        var cartItem = cart.Items.FirstOrDefault(i => i.Id == itemId);
        if (cartItem == null)
            throw new KeyNotFoundException("Cart item not found");

        _unitOfWork.CartItems.Remove(cartItem);

        cart.UpdatedAt = DateTime.UtcNow;
        await _unitOfWork.SaveChangesAsync();

        return await GetCartAsync(userId);
    }

    public async Task ClearCartAsync(int userId)
    {
        var cart = await _unitOfWork.ShoppingCarts
            .FirstOrDefaultAsync(c => c.UserId == userId);

        if (cart != null)
        {
            _unitOfWork.CartItems.RemoveRange(cart.Items);
            await _unitOfWork.SaveChangesAsync();
        }
    }

    private CartDto MapToDto(ShoppingCart cart)
    {
        var items = cart.Items.Select(i => new CartItemDto(
            i.Id,
            i.ProductId,
            i.Product.Name,
            i.Product.Sku,
            i.PriceAtAdd,
            i.Quantity,
            i.PriceAtAdd * i.Quantity,
            i.Product.StockQuantity,
            i.Product.ImageUrl
        )).ToList();

        return new CartDto(
            cart.Id,
            cart.UserId,
            items,
            items.Sum(i => i.Total),
            items.Sum(i => i.Quantity)
        );
    }
}
```

### TODO: Create Cart Controller

**File: src/ECommerce.Api/Controllers/CartController.cs**

```csharp
using ECommerce.Application.DTOs;
using ECommerce.Application.Interfaces;
using Microsoft.AspNetCore.Authorization;
using Microsoft.AspNetCore.Mvc;
using System.Security.Claims;

namespace ECommerce.Api.Controllers;

[Authorize]
[ApiController]
[Route("api/[controller]")]
public class CartController : ControllerBase
{
    private readonly ICartService _cartService;

    public CartController(ICartService cartService)
    {
        _cartService = cartService;
    }

    private int GetUserId()
    {
        var userIdClaim = User.FindFirst(ClaimTypes.NameIdentifier)?.Value;
        return int.Parse(userIdClaim ?? "0");
    }

    [HttpGet]
    public async Task<ActionResult<CartDto>> GetCart()
    {
        var cart = await _cartService.GetCartAsync(GetUserId());
        return Ok(cart);
    }

    [HttpPost("items")]
    public async Task<ActionResult<CartDto>> AddItem([FromBody] AddCartItemRequest request)
    {
        try
        {
            var cart = await _cartService.AddItemAsync(GetUserId(), request);
            return Ok(cart);
        }
        catch (KeyNotFoundException ex)
        {
            return NotFound(new { message = ex.Message });
        }
        catch (InvalidOperationException ex)
        {
            return BadRequest(new { message = ex.Message });
        }
    }

    [HttpPut("items/{itemId}")]
    public async Task<ActionResult<CartDto>> UpdateItem(int itemId, [FromBody] UpdateCartItemRequest request)
    {
        try
        {
            var cart = await _cartService.UpdateItemAsync(GetUserId(), itemId, request);
            return Ok(cart);
        }
        catch (KeyNotFoundException ex)
        {
            return NotFound(new { message = ex.Message });
        }
        catch (InvalidOperationException ex)
        {
            return BadRequest(new { message = ex.Message });
        }
    }

    [HttpDelete("items/{itemId}")]
    public async Task<ActionResult<CartDto>> RemoveItem(int itemId)
    {
        try
        {
            var cart = await _cartService.RemoveItemAsync(GetUserId(), itemId);
            return Ok(cart);
        }
        catch (KeyNotFoundException ex)
        {
            return NotFound(new { message = ex.Message });
        }
    }

    [HttpDelete]
    public async Task<ActionResult> ClearCart()
    {
        await _cartService.ClearCartAsync(GetUserId());
        return NoContent();
    }
}
```

### TODO: Register Service in Program.cs

```csharp
builder.Services.AddScoped<ICartService, CartService>();
```

---

## Exercise 4: Testing the APIs

### TODO: Test Authentication

```powershell
# Register a new user
curl -X POST https://localhost:7000/api/auth/register `
  -H "Content-Type: application/json" `
  -d '{
    "email": "user@example.com",
    "password": "Test@1234",
    "firstName": "John",
    "lastName": "Doe"
  }'

# Login
curl -X POST https://localhost:7000/api/auth/login `
  -H "Content-Type: application/json" `
  -d '{
    "email": "user@example.com",
    "password": "Test@1234"
  }'

# Save the token from the response

# Get profile (with token)
curl -X GET https://localhost:7000/api/auth/profile `
  -H "Authorization: Bearer YOUR_TOKEN_HERE"
```

### TODO: Test Products API

```powershell
# Get all products
curl -X GET https://localhost:7000/api/products

# Get single product
curl -X GET https://localhost:7000/api/products/1

# Search products
curl -X GET "https://localhost:7000/api/products?searchTerm=mouse&categoryId=1&minPrice=20"

# Create product (Admin only)
curl -X POST https://localhost:7000/api/products `
  -H "Authorization: Bearer ADMIN_TOKEN" `
  -H "Content-Type: application/json" `
  -d '{
    "name": "USB Cable",
    "description": "USB-C to USB-A cable",
    "sku": "CABLE-USB-001",
    "price": 9.99,
    "stockQuantity": 500,
    "categoryId": 1
  }'
```

### TODO: Test Categories API

```powershell
# Get all categories
curl -X GET https://localhost:7000/api/categories

# Get category by slug
curl -X GET https://localhost:7000/api/categories/slug/electronics

# Create category (Admin only)
curl -X POST https://localhost:7000/api/categories `
  -H "Authorization: Bearer ADMIN_TOKEN" `
  -H "Content-Type: application/json" `
  -d '{
    "name": "Laptops",
    "slug": "laptops",
    "description": "Laptop computers",
    "parentCategoryId": 1
  }'
```

### TODO: Test Cart API

```powershell
# Get cart (requires authentication)
curl -X GET https://localhost:7000/api/cart `
  -H "Authorization: Bearer YOUR_TOKEN"

# Add item to cart
curl -X POST https://localhost:7000/api/cart/items `
  -H "Authorization: Bearer YOUR_TOKEN" `
  -H "Content-Type: application/json" `
  -d '{
    "productId": 1,
    "quantity": 2
  }'

# Update cart item
curl -X PUT https://localhost:7000/api/cart/items/1 `
  -H "Authorization: Bearer YOUR_TOKEN" `
  -H "Content-Type: application/json" `
  -d '{
    "quantity": 3
  }'

# Remove cart item
curl -X DELETE https://localhost:7000/api/cart/items/1 `
  -H "Authorization: Bearer YOUR_TOKEN"
```

---

## Exercise 5: Write Unit Tests

### TODO: Create AuthService Tests

**File: tests/ECommerce.UnitTests/Services/AuthServiceTests.cs**

```csharp
using ECommerce.Application.DTOs;
using ECommerce.Application.Services;
using ECommerce.Core.Configuration;
using ECommerce.Core.Entities;
using ECommerce.Core.Interfaces;
using FluentAssertions;
using Moq;
using Xunit;

namespace ECommerce.UnitTests.Services;

public class AuthServiceTests
{
    private readonly Mock<IUnitOfWork> _mockUnitOfWork;
    private readonly JwtSettings _jwtSettings;
    private readonly AuthService _authService;

    public AuthServiceTests()
    {
        _mockUnitOfWork = new Mock<IUnitOfWork>();
        _jwtSettings = new JwtSettings
        {
            SecretKey = "YourSuperSecretKeyThatIsAtLeast32CharactersLong!",
            Issuer = "TestIssuer",
            Audience = "TestAudience",
            ExpirationInMinutes = 60,
            RefreshTokenExpirationInDays = 7
        };
        _authService = new AuthService(_mockUnitOfWork.Object, _jwtSettings);
    }

    [Fact]
    public async Task RegisterAsync_WithValidData_ShouldCreateUser()
    {
        // Arrange
        var request = new RegisterRequest(
            "test@example.com",
            "Test@1234",
            "John",
            "Doe",
            null
        );

        _mockUnitOfWork.Setup(x => x.Users.FirstOrDefaultAsync(It.IsAny<System.Linq.Expressions.Expression<Func<User, bool>>>()))
            .ReturnsAsync((User?)null);

        _mockUnitOfWork.Setup(x => x.Users.AddAsync(It.IsAny<User>()))
            .Returns(Task.CompletedTask);

        _mockUnitOfWork.Setup(x => x.ShoppingCarts.AddAsync(It.IsAny<ShoppingCart>()))
            .Returns(Task.CompletedTask);

        _mockUnitOfWork.Setup(x => x.SaveChangesAsync())
            .ReturnsAsync(1);

        // Act
        var result = await _authService.RegisterAsync(request);

        // Assert
        result.Should().NotBeNull();
        result.Email.Should().Be(request.Email);
        result.FirstName.Should().Be(request.FirstName);
        result.LastName.Should().Be(request.LastName);
        result.Token.Should().NotBeEmpty();
        result.RefreshToken.Should().NotBeEmpty();

        _mockUnitOfWork.Verify(x => x.Users.AddAsync(It.IsAny<User>()), Times.Once);
        _mockUnitOfWork.Verify(x => x.ShoppingCarts.AddAsync(It.IsAny<ShoppingCart>()), Times.Once);
        _mockUnitOfWork.Verify(x => x.SaveChangesAsync(), Times.Exactly(2));
    }

    [Fact]
    public async Task RegisterAsync_WithExistingEmail_ShouldThrowException()
    {
        // Arrange
        var request = new RegisterRequest(
            "existing@example.com",
            "Test@1234",
            "John",
            "Doe",
            null
        );

        var existingUser = new User { Email = request.Email };

        _mockUnitOfWork.Setup(x => x.Users.FirstOrDefaultAsync(It.IsAny<System.Linq.Expressions.Expression<Func<User, bool>>>()))
            .ReturnsAsync(existingUser);

        // Act & Assert
        await Assert.ThrowsAsync<InvalidOperationException>(() => _authService.RegisterAsync(request));
    }

    [Fact]
    public async Task LoginAsync_WithValidCredentials_ShouldReturnAuthResponse()
    {
        // Arrange
        var request = new LoginRequest("test@example.com", "Test@1234");
        
        var user = new User
        {
            Id = 1,
            Email = request.Email,
            PasswordHash = BCrypt.Net.BCrypt.HashPassword(request.Password),
            FirstName = "John",
            LastName = "Doe",
            Role = "Customer",
            IsActive = true
        };

        _mockUnitOfWork.Setup(x => x.Users.FirstOrDefaultAsync(It.IsAny<System.Linq.Expressions.Expression<Func<User, bool>>>()))
            .ReturnsAsync(user);

        _mockUnitOfWork.Setup(x => x.SaveChangesAsync())
            .ReturnsAsync(1);

        // Act
        var result = await _authService.LoginAsync(request);

        // Assert
        result.Should().NotBeNull();
        result.Email.Should().Be(request.Email);
        result.Token.Should().NotBeEmpty();
    }

    [Fact]
    public async Task LoginAsync_WithInvalidPassword_ShouldThrowException()
    {
        // Arrange
        var request = new LoginRequest("test@example.com", "WrongPassword");

        var user = new User
        {
            Email = request.Email,
            PasswordHash = BCrypt.Net.BCrypt.HashPassword("CorrectPassword"),
            IsActive = true
        };

        _mockUnitOfWork.Setup(x => x.Users.FirstOrDefaultAsync(It.IsAny<System.Linq.Expressions.Expression<Func<User, bool>>>()))
            .ReturnsAsync(user);

        // Act & Assert
        await Assert.ThrowsAsync<UnauthorizedAccessException>(() => _authService.LoginAsync(request));
    }
}
```

### TODO: Run Tests

```powershell
cd tests/ECommerce.UnitTests
dotnet test
```

---

## Testing Checklist

- [ ] Authentication endpoints working (register, login, refresh)
- [ ] JWT tokens generated correctly
- [ ] Refresh tokens stored and validated
- [ ] Categories CRUD operations working
- [ ] Products CRUD with search/filter working
- [ ] Shopping cart operations working
- [ ] Authorization policies enforced (Admin/Customer)
- [ ] Input validation working with FluentValidation
- [ ] Global exception handler catching errors
- [ ] Unit tests passing

---

## Success Criteria

- Complete authentication system with JWT
- Refresh token storage and validation
- All CRUD APIs implemented (Categories, Products, Cart)
- Authorization policies working
- Input validation implemented
- Unit tests passing
- APIs tested with curl/Postman

**Day 38 Complete!** Tomorrow we'll add advanced features: caching, logging, and comprehensive testing!
