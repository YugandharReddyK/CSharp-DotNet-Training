# Day 29: Practice Exercises

## Exercise 1: Complex Migration Scenario (90 minutes)

Handle a real-world schema evolution with data preservation.

### Scenario

Your e-commerce application needs to refactor the product catalog. Currently, products have a single `Category` string field. You need to migrate to a proper `Category` entity with relationships.

### Current Schema

```csharp
public class Product
{
    public int Id { get; set; }
    public string Name { get; set; } = string.Empty;
    public decimal Price { get; set; }
    public string Category { get; set; } = string.Empty; // String field
    public string Sku { get; set; } = string.Empty;
}
```

### Target Schema

```csharp
public class Product
{
    public int Id { get; set; }
    public string Name { get; set; } = string.Empty;
    public decimal Price { get; set; }
    public int CategoryId { get; set; } // Foreign key
    public string Sku { get; set; } = string.Empty;
    
    public Category Category { get; set; } = null!;
}

public class Category
{
    public int Id { get; set; }
    public string Name { get; set; } = string.Empty;
    public string Slug { get; set; } = string.Empty;
    public string? Description { get; set; }
    
    public List<Product> Products { get; set; } = new();
}
```

### TODO: Step 1 - Add Category Table

```csharp
// Create migration: dotnet ef migrations add AddCategoryTable

public partial class AddCategoryTable : Migration
{
    protected override void Up(MigrationBuilder migrationBuilder)
    {
        // TODO: Create Categories table
        // - Id (int, identity, primary key)
        // - Name (string, max 100, required, unique index)
        // - Slug (string, max 100, required, unique index)
        // - Description (string, max 500, nullable)
    }

    protected override void Down(MigrationBuilder migrationBuilder)
    {
        // TODO: Drop Categories table
    }
}
```

### TODO: Step 2 - Migrate Data

```csharp
// Create migration: dotnet ef migrations add MigrateCategoryData

public partial class MigrateCategoryData : Migration
{
    protected override void Up(MigrationBuilder migrationBuilder)
    {
        // TODO: Extract unique categories from Products.Category
        // TODO: Insert into Categories table
        // TODO: Generate slug from name (lowercase, replace spaces with hyphens)
        
        migrationBuilder.Sql(@"
            -- Your SQL here
        ");
    }

    protected override void Down(MigrationBuilder migrationBuilder)
    {
        // TODO: Clear Categories table
    }
}
```

### TODO: Step 3 - Add Foreign Key Column

```csharp
// Create migration: dotnet ef migrations add AddProductCategoryId

public partial class AddProductCategoryId : Migration
{
    protected override void Up(MigrationBuilder migrationBuilder)
    {
        // TODO: Add CategoryId column (nullable for now)
        // TODO: Update CategoryId based on Category string
        // TODO: Make CategoryId required
        // TODO: Add foreign key constraint
        // TODO: Add index on CategoryId
    }

    protected override void Down(MigrationBuilder migrationBuilder)
    {
        // TODO: Drop foreign key
        // TODO: Drop CategoryId column
    }
}
```

### TODO: Step 4 - Remove Old Column

```csharp
// Create migration: dotnet ef migrations add RemoveProductCategoryString

public partial class RemoveProductCategoryString : Migration
{
    protected override void Up(MigrationBuilder migrationBuilder)
    {
        // TODO: Drop Category string column
    }

    protected override void Down(MigrationBuilder migrationBuilder)
    {
        // TODO: Re-add Category string column
        // TODO: Populate from CategoryId (join with Categories)
    }
}
```

### TODO: Test Migration Path

```csharp
public class MigrationTests
{
    [Fact]
    public async Task Migration_PreservesAllData()
    {
        // TODO: Create database with old schema
        // TODO: Insert test products with category strings
        // TODO: Apply all migrations
        // TODO: Verify all products have correct CategoryId
        // TODO: Verify no data loss
    }
    
    [Fact]
    public async Task Migration_CanRollback()
    {
        // TODO: Apply all migrations
        // TODO: Rollback step by step
        // TODO: Verify database returns to original state
    }
}
```

---

## Exercise 2: Multi-Environment Database Management (75 minutes)

Set up proper database management for dev, staging, and production environments.

### TODO: Environment Configuration

```json
// appsettings.Development.json
{
  "ConnectionStrings": {
    "DefaultConnection": "Server=(localdb)\\mssqllocaldb;Database=ECommerce_Dev;Trusted_Connection=True"
  },
  "Database": {
    "AutoMigrate": true,
    "SeedTestData": true,
    "RecreateOnStartup": false
  }
}

// appsettings.Staging.json
{
  "ConnectionStrings": {
    "DefaultConnection": "Server=staging-db;Database=ECommerce_Staging;User Id=sa;Password=..."
  },
  "Database": {
    "AutoMigrate": true,
    "SeedTestData": true,
    "RecreateOnStartup": false
  }
}

// appsettings.Production.json
{
  "ConnectionStrings": {
    "DefaultConnection": "Server=prod-db;Database=ECommerce;User Id=sa;Password=..."
  },
  "Database": {
    "AutoMigrate": false,
    "SeedTestData": false,
    "RecreateOnStartup": false
  }
}
```

### TODO: Database Configuration Options

```csharp
public class DatabaseOptions
{
    public bool AutoMigrate { get; set; }
    public bool SeedTestData { get; set; }
    public bool RecreateOnStartup { get; set; }
}

// Register in Program.cs
builder.Services.Configure<DatabaseOptions>(
    builder.Configuration.GetSection("Database"));
```

### TODO: Environment-Aware Initializer

```csharp
public class DatabaseManager
{
    private readonly ApplicationDbContext _context;
    private readonly IWebHostEnvironment _env;
    private readonly IOptions<DatabaseOptions> _options;
    private readonly ILogger<DatabaseManager> _logger;
    
    public DatabaseManager(
        ApplicationDbContext context,
        IWebHostEnvironment env,
        IOptions<DatabaseOptions> options,
        ILogger<DatabaseManager> logger)
    {
        _context = context;
        _env = env;
        _options = options;
        _logger = logger;
    }
    
    public async Task InitializeAsync()
    {
        // TODO: Implement initialization logic
        // 1. Check if RecreateOnStartup (dev only)
        // 2. Apply migrations if AutoMigrate
        // 3. Seed data if SeedTestData
        // 4. Log all actions
        throw new NotImplementedException();
    }
    
    public async Task<MigrationReport> GetMigrationStatusAsync()
    {
        // TODO: Return report with:
        // - Can connect
        // - Applied migrations
        // - Pending migrations
        // - Database provider
        // - Connection string (sanitized)
        throw new NotImplementedException();
    }
}

public class MigrationReport
{
    public bool CanConnect { get; set; }
    public string DatabaseProvider { get; set; } = string.Empty;
    public string DatabaseName { get; set; } = string.Empty;
    public List<string> AppliedMigrations { get; set; } = new();
    public List<string> PendingMigrations { get; set; } = new();
    public bool IsUpToDate => !PendingMigrations.Any();
}
```

### TODO: Environment-Specific Seeders

```csharp
public interface IDataSeeder
{
    Task SeedAsync();
    bool ShouldSeed();
}

public class DevelopmentSeeder : IDataSeeder
{
    private readonly ApplicationDbContext _context;
    
    public DevelopmentSeeder(ApplicationDbContext context)
    {
        _context = context;
    }
    
    public bool ShouldSeed()
    {
        // TODO: Check if already seeded
        return !_context.Products.Any();
    }
    
    public async Task SeedAsync()
    {
        // TODO: Seed large amounts of test data
        // - 100+ products
        // - Multiple categories
        // - Test customers
        // - Sample orders
        throw new NotImplementedException();
    }
}

public class StagingSeeder : IDataSeeder
{
    private readonly ApplicationDbContext _context;
    
    public StagingSeeder(ApplicationDbContext context)
    {
        _context = context;
    }
    
    public bool ShouldSeed()
    {
        return !_context.Products.Any();
    }
    
    public async Task SeedAsync()
    {
        // TODO: Seed realistic production-like data
        // - Import from production backup
        // - Anonymize customer data
        throw new NotImplementedException();
    }
}

public class ProductionSeeder : IDataSeeder
{
    private readonly ApplicationDbContext _context;
    
    public ProductionSeeder(ApplicationDbContext context)
    {
        _context = context;
    }
    
    public bool ShouldSeed()
    {
        // Only seed reference data
        return !_context.Categories.Any();
    }
    
    public async Task SeedAsync()
    {
        // TODO: Seed only essential reference data
        // - Categories
        // - Roles
        // - Settings
        throw new NotImplementedException();
    }
}

// Register appropriate seeder based on environment
builder.Services.AddScoped<IDataSeeder>(sp =>
{
    var env = sp.GetRequiredService<IWebHostEnvironment>();
    var context = sp.GetRequiredService<ApplicationDbContext>();
    
    if (env.IsDevelopment())
        return new DevelopmentSeeder(context);
    else if (env.IsStaging())
        return new StagingSeeder(context);
    else
        return new ProductionSeeder(context);
});
```

### TODO: Migration Status Endpoint

```csharp
[ApiController]
[Route("api/[controller]")]
public class DatabaseController : ControllerBase
{
    private readonly DatabaseManager _dbManager;
    
    public DatabaseController(DatabaseManager dbManager)
    {
        _dbManager = dbManager;
    }
    
    [HttpGet("status")]
    public async Task<IActionResult> GetStatus()
    {
        // TODO: Return migration status
        // Only allow in Development/Staging
        throw new NotImplementedException();
    }
    
    [HttpPost("migrate")]
    public async Task<IActionResult> ApplyMigrations()
    {
        // TODO: Apply pending migrations
        // Only allow in Development/Staging
        // Require authorization in Staging
        throw new NotImplementedException();
    }
    
    [HttpPost("seed")]
    public async Task<IActionResult> SeedData()
    {
        // TODO: Trigger data seeding
        // Only allow in Development/Staging
        throw new NotImplementedException();
    }
}
```

---

## Exercise 3: Data Seeding Strategies (60 minutes)

Implement comprehensive data seeding for testing.

### TODO: Seed with Relationships

```csharp
public class ComprehensiveSeeder
{
    private readonly ApplicationDbContext _context;
    private readonly ILogger<ComprehensiveSeeder> _logger;
    
    public ComprehensiveSeeder(
        ApplicationDbContext context,
        ILogger<ComprehensiveSeeder> logger)
    {
        _context = context;
        _logger = logger;
    }
    
    public async Task SeedAllAsync()
    {
        await SeedCategoriesAsync();
        await SeedProductsAsync();
        await SeedCustomersAsync();
        await SeedOrdersAsync();
        await SeedReviewsAsync();
    }
    
    private async Task SeedCategoriesAsync()
    {
        if (await _context.Categories.AnyAsync()) return;
        
        _logger.LogInformation("Seeding categories...");
        
        // TODO: Seed 10 categories
        throw new NotImplementedException();
    }
    
    private async Task SeedProductsAsync()
    {
        if (await _context.Products.AnyAsync()) return;
        
        _logger.LogInformation("Seeding products...");
        
        // TODO: Seed 100 products
        // - Distributed across categories
        // - Random prices
        // - Random stock levels
        throw new NotImplementedException();
    }
    
    private async Task SeedCustomersAsync()
    {
        if (await _context.Customers.AnyAsync()) return;
        
        _logger.LogInformation("Seeding customers...");
        
        // TODO: Seed 50 customers
        // - With addresses
        throw new NotImplementedException();
    }
    
    private async Task SeedOrdersAsync()
    {
        if (await _context.Orders.AnyAsync()) return;
        
        _logger.LogInformation("Seeding orders...");
        
        // TODO: Seed 200 orders
        // - Random customers
        // - 1-5 items per order
        // - Various statuses
        // - Dates spread over last year
        throw new NotImplementedException();
    }
    
    private async Task SeedReviewsAsync()
    {
        if (await _context.Reviews.AnyAsync()) return;
        
        _logger.LogInformation("Seeding reviews...");
        
        // TODO: Seed reviews for products
        // - Random customers
        // - Random ratings 1-5
        throw new NotImplementedException();
    }
}
```

### TODO: Seed from JSON Files

```csharp
public class JsonSeeder
{
    private readonly ApplicationDbContext _context;
    
    public JsonSeeder(ApplicationDbContext context)
    {
        _context = context;
    }
    
    public async Task SeedFromFilesAsync()
    {
        await SeedCategoriesFromJsonAsync("SeedData/categories.json");
        await SeedProductsFromJsonAsync("SeedData/products.json");
    }
    
    private async Task SeedCategoriesFromJsonAsync(string filePath)
    {
        if (await _context.Categories.AnyAsync()) return;
        
        // TODO: Read JSON file
        // TODO: Deserialize to Category objects
        // TODO: Add to context
        // TODO: Save changes
        throw new NotImplementedException();
    }
    
    private async Task SeedProductsFromJsonAsync(string filePath)
    {
        if (await _context.Products.AnyAsync()) return;
        
        // TODO: Implement similar to categories
        throw new NotImplementedException();
    }
}

// SeedData/categories.json
/*
[
  {
    "name": "Electronics",
    "slug": "electronics",
    "description": "Electronic devices and accessories"
  },
  {
    "name": "Books",
    "slug": "books",
    "description": "Books and e-books"
  }
]
*/
```

### TODO: Faker Integration

```csharp
// Install: dotnet add package Bogus

public class FakerSeeder
{
    private readonly ApplicationDbContext _context;
    
    public FakerSeeder(ApplicationDbContext context)
    {
        _context = context;
    }
    
    public async Task SeedWithFakerAsync()
    {
        if (await _context.Customers.AnyAsync()) return;
        
        // TODO: Use Bogus to generate realistic fake data
        // var faker = new Faker<Customer>()
        //     .RuleFor(c => c.FirstName, f => f.Name.FirstName())
        //     .RuleFor(c => c.LastName, f => f.Name.LastName())
        //     .RuleFor(c => c.Email, f => f.Internet.Email())
        //     .RuleFor(c => c.Phone, f => f.Phone.PhoneNumber())
        //     ... etc
        
        // var customers = faker.Generate(100);
        // _context.Customers.AddRange(customers);
        // await _context.SaveChangesAsync();
        
        throw new NotImplementedException();
    }
}
```

---

## Exercise 4: Migration Testing and Rollback (75 minutes)

Create a comprehensive migration test suite.

### TODO: Migration Test Framework

```csharp
public class MigrationTestBase : IDisposable
{
    protected ApplicationDbContext Context { get; private set; }
    private readonly string _databaseName;
    
    public MigrationTestBase()
    {
        _databaseName = $"TestDb_{Guid.NewGuid()}";
        Context = CreateContext();
    }
    
    protected ApplicationDbContext CreateContext()
    {
        var options = new DbContextOptionsBuilder<ApplicationDbContext>()
            .UseSqlServer($"Server=(localdb)\\mssqllocaldb;Database={_databaseName};Trusted_Connection=True")
            .Options;
        
        return new ApplicationDbContext(options);
    }
    
    protected async Task ApplyMigrationAsync(string migrationName)
    {
        await Context.Database.MigrateAsync();
    }
    
    protected async Task RollbackToMigrationAsync(string migrationName)
    {
        // TODO: Rollback to specific migration
        throw new NotImplementedException();
    }
    
    public void Dispose()
    {
        Context.Database.EnsureDeleted();
        Context.Dispose();
    }
}

public class CategoryMigrationTests : MigrationTestBase
{
    [Fact]
    public async Task AddCategoryTable_CreatesTableCorrectly()
    {
        // TODO: Apply migration
        // TODO: Verify table exists
        // TODO: Verify columns are correct
        // TODO: Verify indexes exist
    }
    
    [Fact]
    public async Task MigrateCategoryData_PreservesAllProducts()
    {
        // TODO: Create old schema
        // TODO: Insert test products with category strings
        // TODO: Apply migration
        // TODO: Verify all products migrated correctly
        // TODO: Verify no data loss
    }
    
    [Fact]
    public async Task Migration_CanRollbackSuccessfully()
    {
        // TODO: Apply all migrations
        // TODO: Insert test data
        // TODO: Rollback each migration
        // TODO: Verify data consistency
    }
}
```

### TODO: Idempotent Migration Script

```bash
# Generate idempotent script
dotnet ef migrations script --idempotent --output migration.sql

# TODO: Create test that:
# 1. Applies script to empty database
# 2. Applies same script again
# 3. Verifies no errors and database is correct
```

### TODO: Production Migration Checklist

```csharp
public class ProductionMigrationChecklist
{
    // TODO: Create automated checklist that verifies:
    
    // [ ] All migrations have Down() method implemented
    // [ ] No migrations drop columns without backing up data
    // [ ] All migrations are tested against production-sized data
    // [ ] Idempotent script generated and tested
    // [ ] Database backup created
    // [ ] Migration time estimated (should be < 5 minutes)
    // [ ] Rollback plan documented
    // [ ] All team members notified
    
    public async Task<ChecklistResult> ValidateMigrationsAsync()
    {
        // TODO: Implement automated validation
        throw new NotImplementedException();
    }
}
```

---

## Exercise 5: Custom Migration Operations (45 minutes)

Implement advanced migration scenarios.

### TODO: Full-Text Search Setup

```csharp
public partial class AddFullTextSearch : Migration
{
    protected override void Up(MigrationBuilder migrationBuilder)
    {
        // TODO: Create full-text catalog
        migrationBuilder.Sql(@"
            CREATE FULLTEXT CATALOG ProductCatalog AS DEFAULT;
        ");
        
        // TODO: Create full-text index on Products
        migrationBuilder.Sql(@"
            CREATE FULLTEXT INDEX ON Products(Name, Description)
            KEY INDEX PK_Products;
        ");
    }

    protected override void Down(MigrationBuilder migrationBuilder)
    {
        // TODO: Drop full-text index and catalog
    }
}
```

### TODO: Computed Columns

```csharp
public partial class AddComputedColumns : Migration
{
    protected override void Up(MigrationBuilder migrationBuilder)
    {
        // TODO: Add computed column for FullName
        migrationBuilder.Sql(@"
            ALTER TABLE Customers
            ADD FullName AS (FirstName + ' ' + LastName) PERSISTED;
        ");
        
        // TODO: Add computed column for OrderTotal
        // Sum of order items
    }

    protected override void Down(MigrationBuilder migrationBuilder)
    {
        // TODO: Drop computed columns
    }
}
```

### TODO: Temporal Tables (SQL Server)

```csharp
public partial class AddTemporalTable : Migration
{
    protected override void Up(MigrationBuilder migrationBuilder)
    {
        // TODO: Add system versioning columns
        // TODO: Enable system versioning
        migrationBuilder.Sql(@"
            ALTER TABLE Products
            ADD 
                ValidFrom DATETIME2 GENERATED ALWAYS AS ROW START HIDDEN NOT NULL,
                ValidTo DATETIME2 GENERATED ALWAYS AS ROW END HIDDEN NOT NULL,
                PERIOD FOR SYSTEM_TIME (ValidFrom, ValidTo);
            
            ALTER TABLE Products
            SET (SYSTEM_VERSIONING = ON (HISTORY_TABLE = dbo.ProductsHistory));
        ");
    }

    protected override void Down(MigrationBuilder migrationBuilder)
    {
        // TODO: Disable system versioning
        // TODO: Drop columns
    }
}
```

---

## Submission Checklist

- [ ] Complex migration completed without data loss
- [ ] All environments configured correctly
- [ ] Environment-specific seeders implemented
- [ ] Migration status endpoint working
- [ ] Comprehensive seeding strategies implemented
- [ ] Migration tests passing
- [ ] Rollback procedures tested
- [ ] Idempotent scripts generated
- [ ] Production checklist completed
- [ ] Advanced migration features implemented
