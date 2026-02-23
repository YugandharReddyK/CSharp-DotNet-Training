# Day 26: EF Core Introduction & DbContext

## Training Session (1 hour)

### Session Objectives
- Understand Entity Framework Core fundamentals
- Configure DbContext and connection strings
- Use Fluent API and Data Annotations for entity configuration
- Work with DbSet and LINQ queries
- Create and apply basic migrations

---

## Part 1: EF Core Fundamentals & Setup (12 minutes)

### What is Entity Framework Core?

EF Core is a modern object-relational mapper (ORM) for .NET that enables developers to work with databases using .NET objects. It eliminates the need for most data-access code.

```csharp
// Install packages
// dotnet add package Microsoft.EntityFrameworkCore.SqlServer
// dotnet add package Microsoft.EntityFrameworkCore.Tools
// dotnet add package Microsoft.EntityFrameworkCore.Design

// Basic entity
public class Product
{
    public int Id { get; set; }
    public string Name { get; set; } = string.Empty;
    public decimal Price { get; set; }
    public int Stock { get; set; }
    public DateTime CreatedAt { get; set; }
    public bool IsActive { get; set; }
}

// DbContext - the bridge between your entities and database
public class ApplicationDbContext : DbContext
{
    public ApplicationDbContext(DbContextOptions<ApplicationDbContext> options)
        : base(options)
    {
    }
    
    public DbSet<Product> Products { get; set; }
}

// Program.cs configuration
builder.Services.AddDbContext<ApplicationDbContext>(options =>
    options.UseSqlServer(
        builder.Configuration.GetConnectionString("DefaultConnection")));
```

### Connection Strings

```json
// appsettings.json
{
  "ConnectionStrings": {
    "DefaultConnection": "Server=(localdb)\\mssqllocaldb;Database=MyAppDb;Trusted_Connection=True;MultipleActiveResultSets=true",
    "ProductionConnection": "Server=prod-server;Database=MyAppDb;User Id=sa;Password=YourPassword;TrustServerCertificate=True"
  },
  "Logging": {
    "LogLevel": {
      "Default": "Information",
      "Microsoft.EntityFrameworkCore": "Information"
    }
  }
}
```

### Database Providers

```csharp
// SQL Server
builder.Services.AddDbContext<ApplicationDbContext>(options =>
    options.UseSqlServer(connectionString));

// PostgreSQL
// dotnet add package Npgsql.EntityFrameworkCore.PostgreSQL
builder.Services.AddDbContext<ApplicationDbContext>(options =>
    options.UseNpgsql(connectionString));

// SQLite (great for development/testing)
// dotnet add package Microsoft.EntityFrameworkCore.Sqlite
builder.Services.AddDbContext<ApplicationDbContext>(options =>
    options.UseSqlite("Data Source=myapp.db"));

// In-Memory (testing only, no persistence)
builder.Services.AddDbContext<ApplicationDbContext>(options =>
    options.UseInMemoryDatabase("TestDb"));
```

---

## Part 2: Entity Configuration - Data Annotations vs Fluent API (12 minutes)

### Data Annotations Approach

```csharp
using System.ComponentModel.DataAnnotations;
using System.ComponentModel.DataAnnotations.Schema;

[Table("Products")]
public class Product
{
    [Key]
    public int Id { get; set; }
    
    [Required]
    [MaxLength(100)]
    [Column("ProductName")]
    public string Name { get; set; } = string.Empty;
    
    [Column(TypeName = "decimal(18,2)")]
    public decimal Price { get; set; }
    
    [Range(0, int.MaxValue)]
    public int Stock { get; set; }
    
    [MaxLength(500)]
    public string? Description { get; set; }
    
    [Required]
    [MaxLength(50)]
    public string Sku { get; set; } = string.Empty;
    
    public DateTime CreatedAt { get; set; }
    
    [ConcurrencyCheck]
    public DateTime? LastModified { get; set; }
}

public class Category
{
    public int Id { get; set; }
    
    [Required]
    [MaxLength(50)]
    public string Name { get; set; } = string.Empty;
    
    [NotMapped] // Excluded from database
    public string DisplayName => $"Category: {Name}";
}
```

### Fluent API Approach (More Powerful)

```csharp
public class Product
{
    public int Id { get; set; }
    public string Name { get; set; } = string.Empty;
    public decimal Price { get; set; }
    public int Stock { get; set; }
    public string? Description { get; set; }
    public string Sku { get; set; } = string.Empty;
    public DateTime CreatedAt { get; set; }
    public DateTime? LastModified { get; set; }
}

public class ApplicationDbContext : DbContext
{
    public ApplicationDbContext(DbContextOptions<ApplicationDbContext> options)
        : base(options)
    {
    }
    
    public DbSet<Product> Products { get; set; }
    
    protected override void OnModelCreating(ModelBuilder modelBuilder)
    {
        modelBuilder.Entity<Product>(entity =>
        {
            // Table name
            entity.ToTable("Products");
            
            // Primary key
            entity.HasKey(e => e.Id);
            
            // Properties
            entity.Property(e => e.Name)
                .IsRequired()
                .HasMaxLength(100)
                .HasColumnName("ProductName");
            
            entity.Property(e => e.Price)
                .HasColumnType("decimal(18,2)")
                .IsRequired();
            
            entity.Property(e => e.Sku)
                .IsRequired()
                .HasMaxLength(50);
            
            entity.Property(e => e.Description)
                .HasMaxLength(500)
                .IsRequired(false);
            
            entity.Property(e => e.CreatedAt)
                .HasDefaultValueSql("GETUTCDATE()");
            
            entity.Property(e => e.LastModified)
                .IsConcurrencyToken();
            
            // Indexes
            entity.HasIndex(e => e.Sku)
                .IsUnique()
                .HasDatabaseName("IX_Products_Sku");
            
            entity.HasIndex(e => e.Name);
        });
    }
}
```

### Comparison: Data Annotations vs Fluent API

| Feature | Data Annotations | Fluent API |
|---------|-----------------|------------|
| **Configuration Location** | On entity class | In OnModelCreating |
| **Simplicity** | ✅ Simple, readable | ⚠️ More verbose |
| **Power** | ⚠️ Limited features | ✅ Full control |
| **Indexes** | ❌ Limited support | ✅ Full support |
| **Relationships** | ⚠️ Basic only | ✅ Complete control |
| **Composite Keys** | ❌ Not supported | ✅ Supported |
| **Computed Columns** | ❌ Not supported | ✅ Supported |
| **Default Values** | ❌ Limited | ✅ Full support |
| **Separation of Concerns** | ❌ Mixes domain/data | ✅ Keeps separate |

**Recommendation**: Use Fluent API for complex scenarios, Data Annotations for simple cases.

---

## Part 3: DbSet and LINQ Queries (12 minutes)

### Basic CRUD Operations

```csharp
public class ProductService
{
    private readonly ApplicationDbContext _context;
    
    public ProductService(ApplicationDbContext context)
    {
        _context = context;
    }
    
    // CREATE
    public async Task<Product> CreateAsync(Product product)
    {
        product.CreatedAt = DateTime.UtcNow;
        
        _context.Products.Add(product);
        await _context.SaveChangesAsync();
        
        return product; // Id is populated after SaveChanges
    }
    
    public async Task<List<Product>> CreateManyAsync(List<Product> products)
    {
        _context.Products.AddRange(products);
        await _context.SaveChangesAsync();
        
        return products;
    }
    
    // READ
    public async Task<Product?> GetByIdAsync(int id)
    {
        return await _context.Products.FindAsync(id);
    }
    
    public async Task<List<Product>> GetAllAsync()
    {
        return await _context.Products.ToListAsync();
    }
    
    public async Task<List<Product>> GetActiveProductsAsync()
    {
        return await _context.Products
            .Where(p => p.IsActive)
            .OrderBy(p => p.Name)
            .ToListAsync();
    }
    
    // UPDATE
    public async Task<Product> UpdateAsync(Product product)
    {
        product.LastModified = DateTime.UtcNow;
        
        _context.Products.Update(product);
        await _context.SaveChangesAsync();
        
        return product;
    }
    
    // DELETE
    public async Task DeleteAsync(int id)
    {
        var product = await _context.Products.FindAsync(id);
        if (product != null)
        {
            _context.Products.Remove(product);
            await _context.SaveChangesAsync();
        }
    }
    
    public async Task DeleteManyAsync(List<int> ids)
    {
        var products = await _context.Products
            .Where(p => ids.Contains(p.Id))
            .ToListAsync();
        
        _context.Products.RemoveRange(products);
        await _context.SaveChangesAsync();
    }
}
```

### Advanced LINQ Queries

```csharp
public class ProductQueryService
{
    private readonly ApplicationDbContext _context;
    
    public ProductQueryService(ApplicationDbContext context)
    {
        _context = context;
    }
    
    // Filtering
    public async Task<List<Product>> SearchAsync(string searchTerm, decimal? minPrice, decimal? maxPrice)
    {
        var query = _context.Products.AsQueryable();
        
        if (!string.IsNullOrWhiteSpace(searchTerm))
        {
            query = query.Where(p => 
                p.Name.Contains(searchTerm) || 
                p.Description!.Contains(searchTerm));
        }
        
        if (minPrice.HasValue)
        {
            query = query.Where(p => p.Price >= minPrice.Value);
        }
        
        if (maxPrice.HasValue)
        {
            query = query.Where(p => p.Price <= maxPrice.Value);
        }
        
        return await query.ToListAsync();
    }
    
    // Pagination
    public async Task<(List<Product> Items, int TotalCount)> GetPagedAsync(
        int page, int pageSize)
    {
        var query = _context.Products.Where(p => p.IsActive);
        
        var totalCount = await query.CountAsync();
        
        var items = await query
            .OrderBy(p => p.Name)
            .Skip((page - 1) * pageSize)
            .Take(pageSize)
            .ToListAsync();
        
        return (items, totalCount);
    }
    
    // Aggregations
    public async Task<ProductStatistics> GetStatisticsAsync()
    {
        return new ProductStatistics
        {
            TotalProducts = await _context.Products.CountAsync(),
            ActiveProducts = await _context.Products.CountAsync(p => p.IsActive),
            AveragePrice = await _context.Products.AverageAsync(p => p.Price),
            TotalInventoryValue = await _context.Products
                .SumAsync(p => p.Price * p.Stock),
            MostExpensivePrice = await _context.Products.MaxAsync(p => p.Price),
            CheapestPrice = await _context.Products.MinAsync(p => p.Price)
        };
    }
    
    // Grouping
    public async Task<List<PriceRangeGroup>> GetProductsByPriceRangeAsync()
    {
        return await _context.Products
            .GroupBy(p => p.Price < 10 ? "Budget" : 
                         p.Price < 50 ? "Mid-Range" : "Premium")
            .Select(g => new PriceRangeGroup
            {
                Range = g.Key,
                Count = g.Count(),
                AveragePrice = g.Average(p => p.Price)
            })
            .ToListAsync();
    }
    
    // Projection
    public async Task<List<ProductSummary>> GetProductSummariesAsync()
    {
        return await _context.Products
            .Select(p => new ProductSummary
            {
                Id = p.Id,
                Name = p.Name,
                Price = p.Price,
                InStock = p.Stock > 0
            })
            .ToListAsync();
    }
}

public class ProductStatistics
{
    public int TotalProducts { get; set; }
    public int ActiveProducts { get; set; }
    public decimal AveragePrice { get; set; }
    public decimal TotalInventoryValue { get; set; }
    public decimal MostExpensivePrice { get; set; }
    public decimal CheapestPrice { get; set; }
}

public class PriceRangeGroup
{
    public string Range { get; set; } = string.Empty;
    public int Count { get; set; }
    public decimal AveragePrice { get; set; }
}

public class ProductSummary
{
    public int Id { get; set; }
    public string Name { get; set; } = string.Empty;
    public decimal Price { get; set; }
    public bool InStock { get; set; }
}
```

---

## Part 4: Migrations Basics (12 minutes)

### Understanding Migrations

Migrations are EF Core's way to incrementally apply schema changes to the database while preserving existing data.

```bash
# Create initial migration
dotnet ef migrations add InitialCreate

# Apply migration to database
dotnet ef database update

# Create migration for new changes
dotnet ef migrations add AddProductDescription

# View migration SQL without applying
dotnet ef migrations script

# Remove last migration (if not applied)
dotnet ef migrations remove

# List all migrations
dotnet ef migrations list

# Update to specific migration
dotnet ef database update AddProductDescription

# Rollback all migrations
dotnet ef database update 0
```

### Migration Files

```csharp
// 20260223120000_InitialCreate.cs
public partial class InitialCreate : Migration
{
    protected override void Up(MigrationBuilder migrationBuilder)
    {
        migrationBuilder.CreateTable(
            name: "Products",
            columns: table => new
            {
                Id = table.Column<int>(type: "int", nullable: false)
                    .Annotation("SqlServer:Identity", "1, 1"),
                Name = table.Column<string>(type: "nvarchar(100)", maxLength: 100, nullable: false),
                Price = table.Column<decimal>(type: "decimal(18,2)", nullable: false),
                Stock = table.Column<int>(type: "int", nullable: false),
                Description = table.Column<string>(type: "nvarchar(500)", maxLength: 500, nullable: true),
                Sku = table.Column<string>(type: "nvarchar(50)", maxLength: 50, nullable: false),
                CreatedAt = table.Column<DateTime>(type: "datetime2", nullable: false, defaultValueSql: "GETUTCDATE()"),
                LastModified = table.Column<DateTime>(type: "datetime2", nullable: true),
                IsActive = table.Column<bool>(type: "bit", nullable: false)
            },
            constraints: table =>
            {
                table.PrimaryKey("PK_Products", x => x.Id);
            });

        migrationBuilder.CreateIndex(
            name: "IX_Products_Sku",
            table: "Products",
            column: "Sku",
            unique: true);

        migrationBuilder.CreateIndex(
            name: "IX_Products_Name",
            table: "Products",
            column: "Name");
    }

    protected override void Down(MigrationBuilder migrationBuilder)
    {
        migrationBuilder.DropTable(
            name: "Products");
    }
}
```

### Adding Columns with Migrations

```csharp
// Add new property to entity
public class Product
{
    public int Id { get; set; }
    public string Name { get; set; } = string.Empty;
    public decimal Price { get; set; }
    public int Stock { get; set; }
    public string? Description { get; set; }
    public string Sku { get; set; } = string.Empty;
    public DateTime CreatedAt { get; set; }
    public DateTime? LastModified { get; set; }
    public bool IsActive { get; set; }
    
    // New properties
    public string? Category { get; set; }
    public decimal? Weight { get; set; }
}

// Run: dotnet ef migrations add AddCategoryAndWeight
// Generated migration:
public partial class AddCategoryAndWeight : Migration
{
    protected override void Up(MigrationBuilder migrationBuilder)
    {
        migrationBuilder.AddColumn<string>(
            name: "Category",
            table: "Products",
            type: "nvarchar(50)",
            maxLength: 50,
            nullable: true);

        migrationBuilder.AddColumn<decimal>(
            name: "Weight",
            table: "Products",
            type: "decimal(18,2)",
            nullable: true);
    }

    protected override void Down(MigrationBuilder migrationBuilder)
    {
        migrationBuilder.DropColumn(
            name: "Category",
            table: "Products");

        migrationBuilder.DropColumn(
            name: "Weight",
            table: "Products");
    }
}
```

---

## Part 5: DbContext Lifetime & Best Practices (12 minutes)

### DbContext Lifetime Scopes

```csharp
// ✅ CORRECT: Scoped lifetime (default for DI)
builder.Services.AddDbContext<ApplicationDbContext>(options =>
    options.UseSqlServer(connectionString));

// Controller uses dependency injection
[ApiController]
[Route("api/products")]
public class ProductsController : ControllerBase
{
    private readonly ApplicationDbContext _context;
    
    public ProductsController(ApplicationDbContext context)
    {
        _context = context; // New instance per request
    }
    
    [HttpGet]
    public async Task<IActionResult> GetAll()
    {
        var products = await _context.Products.ToListAsync();
        return Ok(products);
    }
}

// ❌ WRONG: Singleton lifetime - causes errors
builder.Services.AddSingleton<ApplicationDbContext>();

// ❌ WRONG: Transient lifetime - creates too many instances
builder.Services.AddTransient<ApplicationDbContext>();
```

### Using Statement Pattern

```csharp
public class ProductService
{
    private readonly IDbContextFactory<ApplicationDbContext> _contextFactory;
    
    public ProductService(IDbContextFactory<ApplicationDbContext> contextFactory)
    {
        _contextFactory = contextFactory;
    }
    
    public async Task<List<Product>> GetLongRunningOperationAsync()
    {
        // Create context only when needed
        await using var context = await _contextFactory.CreateDbContextAsync();
        
        // Use context
        var products = await context.Products.ToListAsync();
        
        return products;
        // Context is disposed here
    }
}

// Register factory in Program.cs
builder.Services.AddDbContextFactory<ApplicationDbContext>(options =>
    options.UseSqlServer(connectionString));
```

### Change Tracking

```csharp
public class ChangeTrackingExamples
{
    private readonly ApplicationDbContext _context;
    
    public ChangeTrackingExamples(ApplicationDbContext context)
    {
        _context = context;
    }
    
    public async Task TrackingBehaviorAsync()
    {
        // Entity is tracked by default
        var product = await _context.Products.FindAsync(1);
        product!.Price = 99.99m; // Change is tracked
        await _context.SaveChangesAsync(); // Change is persisted
        
        // Check tracking state
        var entry = _context.Entry(product);
        Console.WriteLine($"State: {entry.State}"); // Modified
        
        // See what properties changed
        foreach (var property in entry.Properties.Where(p => p.IsModified))
        {
            Console.WriteLine($"{property.Metadata.Name}: {property.OriginalValue} -> {property.CurrentValue}");
        }
    }
    
    public async Task NoTrackingQueryAsync()
    {
        // No tracking - better performance for read-only
        var products = await _context.Products
            .AsNoTracking()
            .ToListAsync();
        
        products[0].Price = 99.99m;
        await _context.SaveChangesAsync(); // Nothing happens!
    }
    
    public async Task AttachAndUpdateAsync()
    {
        // Scenario: Received updated product from API request
        var updatedProduct = new Product 
        { 
            Id = 1, 
            Name = "Updated Name",
            Price = 199.99m 
        };
        
        // Attach and mark as modified
        _context.Products.Update(updatedProduct);
        await _context.SaveChangesAsync();
        
        // Or attach with specific state
        _context.Attach(updatedProduct);
        _context.Entry(updatedProduct).State = EntityState.Modified;
        await _context.SaveChangesAsync();
    }
}
```

### Best Practices Summary

```csharp
// ✅ DO: Use async methods
await _context.Products.ToListAsync();
await _context.SaveChangesAsync();

// ❌ DON'T: Use sync methods in web apps
_context.Products.ToList(); // Blocks thread
_context.SaveChanges(); // Blocks thread

// ✅ DO: Use AsNoTracking for read-only queries
var products = await _context.Products.AsNoTracking().ToListAsync();

// ✅ DO: Dispose contexts properly (handled by DI in ASP.NET Core)
await using var context = new ApplicationDbContext(options);

// ❌ DON'T: Store DbContext in static fields
private static ApplicationDbContext _context; // Never do this!

// ✅ DO: Keep DbContext lifetime short (per request/operation)
// ❌ DON'T: Reuse DbContext across requests

// ✅ DO: Use specific queries
var product = await _context.Products.FindAsync(id);

// ❌ DON'T: Load everything then filter in memory
var allProducts = await _context.Products.ToListAsync();
var product = allProducts.FirstOrDefault(p => p.Id == id);

// ✅ DO: Use SaveChangesAsync once per unit of work
product.Name = "New Name";
product.Price = 99.99m;
await _context.SaveChangesAsync(); // Saves both changes

// ❌ DON'T: Call SaveChanges multiple times unnecessarily
product.Name = "New Name";
await _context.SaveChangesAsync();
product.Price = 99.99m;
await _context.SaveChangesAsync(); // Extra database roundtrip
```

---

## Summary

### Key Takeaways

1. **EF Core Setup**: Install packages, configure DbContext, set connection strings
2. **Entity Configuration**: Choose Data Annotations for simplicity, Fluent API for power
3. **Querying**: Use LINQ with DbSet for type-safe, composable queries
4. **Migrations**: Version control for database schema changes
5. **Best Practices**: Use async, AsNoTracking, scoped lifetime, efficient queries

### Next Steps

Tomorrow we'll cover:
- One-to-One, One-to-Many, Many-to-Many relationships
- Navigation properties
- Cascade delete behavior
- Relationship configuration patterns
