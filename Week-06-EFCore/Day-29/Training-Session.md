# Day 29: Migrations & Database Management

## Training Session (1 hour)

### Session Objectives
- Create and apply migrations effectively
- Seed data in multiple ways
- Roll back and manage migrations
- Handle multiple environments
- Implement database initialization strategies

---

## Part 1: Creating and Applying Migrations (12 minutes)

### Migration Basics

```bash
# Create a new migration
dotnet ef migrations add InitialCreate

# Apply migrations to database
dotnet ef database update

# Create migration with specific project/startup project
dotnet ef migrations add MigrationName --project MyProject.Data --startup-project MyProject.Web

# Apply to specific migration
dotnet ef database update AddUserTable

# Rollback all migrations
dotnet ef database update 0

# Remove last migration (if not applied)
dotnet ef migrations remove

# List all migrations
dotnet ef migrations list

# Generate SQL script without applying
dotnet ef migrations script

# Generate SQL for specific range
dotnet ef migrations script InitialCreate AddProducts

# Generate idempotent script (safe to run multiple times)
dotnet ef migrations script --idempotent
```

### Migration Anatomy

```csharp
// 20260223120000_AddProductTable.cs
public partial class AddProductTable : Migration
{
    // Applied when updating
    protected override void Up(MigrationBuilder migrationBuilder)
    {
        migrationBuilder.CreateTable(
            name: "Products",
            columns: table => new
            {
                Id = table.Column<int>(nullable: false)
                    .Annotation("SqlServer:Identity", "1, 1"),
                Name = table.Column<string>(maxLength: 100, nullable: false),
                Price = table.Column<decimal>(type: "decimal(18,2)", nullable: false),
                CreatedAt = table.Column<DateTime>(nullable: false, 
                    defaultValueSql: "GETUTCDATE()")
            },
            constraints: table =>
            {
                table.PrimaryKey("PK_Products", x => x.Id);
            });

        migrationBuilder.CreateIndex(
            name: "IX_Products_Name",
            table: "Products",
            column: "Name");
    }

    // Applied when rolling back
    protected override void Down(MigrationBuilder migrationBuilder)
    {
        migrationBuilder.DropTable(name: "Products");
    }
}
```

### Custom Migration Operations

```csharp
public partial class CustomMigration : Migration
{
    protected override void Up(MigrationBuilder migrationBuilder)
    {
        // Add column with default value
        migrationBuilder.AddColumn<bool>(
            name: "IsActive",
            table: "Products",
            nullable: false,
            defaultValue: true);

        // Rename column
        migrationBuilder.RenameColumn(
            name: "OldName",
            table: "Products",
            newName: "NewName");

        // Alter column
        migrationBuilder.AlterColumn<string>(
            name: "Name",
            table: "Products",
            maxLength: 200,
            nullable: false,
            oldMaxLength: 100);

        // Add foreign key
        migrationBuilder.AddForeignKey(
            name: "FK_Products_Categories",
            table: "Products",
            column: "CategoryId",
            principalTable: "Categories",
            principalColumn: "Id",
            onDelete: ReferentialAction.Restrict);

        // Drop foreign key
        migrationBuilder.DropForeignKey(
            name: "FK_Products_Categories",
            table: "Products");

        // Create index
        migrationBuilder.CreateIndex(
            name: "IX_Products_Sku",
            table: "Products",
            column: "Sku",
            unique: true);

        // Execute raw SQL
        migrationBuilder.Sql(@"
            UPDATE Products 
            SET IsActive = 1 
            WHERE CreatedAt > DATEADD(day, -30, GETDATE())
        ");

        // Execute SQL with GO separator
        migrationBuilder.Sql(@"
            CREATE PROCEDURE GetActiveProducts
            AS
            BEGIN
                SELECT * FROM Products WHERE IsActive = 1
            END
            GO
        ");
    }

    protected override void Down(MigrationBuilder migrationBuilder)
    {
        migrationBuilder.DropColumn(name: "IsActive", table: "Products");
        migrationBuilder.Sql("DROP PROCEDURE GetActiveProducts");
    }
}
```

### Handling Existing Data

```csharp
public partial class AddRequiredColumn : Migration
{
    protected override void Up(MigrationBuilder migrationBuilder)
    {
        // Step 1: Add column as nullable
        migrationBuilder.AddColumn<string>(
            name: "Sku",
            table: "Products",
            maxLength: 50,
            nullable: true);

        // Step 2: Set default values for existing rows
        migrationBuilder.Sql(@"
            UPDATE Products 
            SET Sku = 'SKU-' + CAST(Id AS VARCHAR)
            WHERE Sku IS NULL
        ");

        // Step 3: Make column required
        migrationBuilder.AlterColumn<string>(
            name: "Sku",
            table: "Products",
            maxLength: 50,
            nullable: false);

        // Step 4: Add unique index
        migrationBuilder.CreateIndex(
            name: "IX_Products_Sku",
            table: "Products",
            column: "Sku",
            unique: true);
    }

    protected override void Down(MigrationBuilder migrationBuilder)
    {
        migrationBuilder.DropIndex(name: "IX_Products_Sku", table: "Products");
        migrationBuilder.DropColumn(name: "Sku", table: "Products");
    }
}
```

---

## Part 2: Data Seeding (12 minutes)

### Seeding with HasData

```csharp
public class ApplicationDbContext : DbContext
{
    public DbSet<Category> Categories { get; set; }
    public DbSet<Product> Products { get; set; }
    
    protected override void OnModelCreating(ModelBuilder modelBuilder)
    {
        // Seed categories
        modelBuilder.Entity<Category>().HasData(
            new Category { Id = 1, Name = "Electronics", Slug = "electronics" },
            new Category { Id = 2, Name = "Books", Slug = "books" },
            new Category { Id = 3, Name = "Clothing", Slug = "clothing" }
        );

        // Seed products
        modelBuilder.Entity<Product>().HasData(
            new Product 
            { 
                Id = 1, 
                Name = "Laptop", 
                Price = 999.99m, 
                CategoryId = 1,
                Sku = "ELEC-001",
                CreatedAt = new DateTime(2024, 1, 1)
            },
            new Product 
            { 
                Id = 2, 
                Name = "C# Book", 
                Price = 49.99m, 
                CategoryId = 2,
                Sku = "BOOK-001",
                CreatedAt = new DateTime(2024, 1, 1)
            }
        );
    }
}

// Generate migration
// dotnet ef migrations add SeedInitialData
```

### Seeding Relationships

```csharp
protected override void OnModelCreating(ModelBuilder modelBuilder)
{
    // Seed authors
    modelBuilder.Entity<Author>().HasData(
        new Author { Id = 1, Name = "John Doe" },
        new Author { Id = 2, Name = "Jane Smith" }
    );

    // Seed posts
    modelBuilder.Entity<Post>().HasData(
        new Post { Id = 1, Title = "First Post", AuthorId = 1 },
        new Post { Id = 2, Title = "Second Post", AuthorId = 1 },
        new Post { Id = 3, Title = "Third Post", AuthorId = 2 }
    );

    // Seed many-to-many (join table)
    modelBuilder.Entity<Post>()
        .HasMany(p => p.Tags)
        .WithMany(t => t.Posts)
        .UsingEntity<Dictionary<string, object>>(
            "PostTag",
            j => j.HasOne<Tag>().WithMany().HasForeignKey("TagId"),
            j => j.HasOne<Post>().WithMany().HasForeignKey("PostId"),
            j =>
            {
                // Seed join table
                j.HasData(
                    new { PostId = 1, TagId = 1 },
                    new { PostId = 1, TagId = 2 },
                    new { PostId = 2, TagId = 2 },
                    new { PostId = 3, TagId = 3 }
                );
            });

    modelBuilder.Entity<Tag>().HasData(
        new Tag { Id = 1, Name = "CSharp" },
        new Tag { Id = 2, Name = "EFCore" },
        new Tag { Id = 3, Name = "Azure" }
    );
}
```

### Custom Seed Migration

```csharp
public partial class SeedTestData : Migration
{
    protected override void Up(MigrationBuilder migrationBuilder)
    {
        // Simple insert
        migrationBuilder.InsertData(
            table: "Categories",
            columns: new[] { "Id", "Name", "Slug" },
            values: new object[,]
            {
                { 1, "Electronics", "electronics" },
                { 2, "Books", "books" },
                { 3, "Clothing", "clothing" }
            });

        // Complex seed with SQL
        migrationBuilder.Sql(@"
            INSERT INTO Products (Name, Price, CategoryId, Sku, CreatedAt)
            VALUES 
                ('Laptop', 999.99, 1, 'ELEC-001', GETUTCDATE()),
                ('Mouse', 29.99, 1, 'ELEC-002', GETUTCDATE()),
                ('Keyboard', 79.99, 1, 'ELEC-003', GETUTCDATE()),
                ('C# Book', 49.99, 2, 'BOOK-001', GETUTCDATE()),
                ('T-Shirt', 19.99, 3, 'CLOTH-001', GETUTCDATE())
        ");

        // Seed from file
        var sqlFile = File.ReadAllText("SeedData.sql");
        migrationBuilder.Sql(sqlFile);
    }

    protected override void Down(MigrationBuilder migrationBuilder)
    {
        migrationBuilder.DeleteData(table: "Products", keyColumn: "Id", keyValue: 1);
        migrationBuilder.DeleteData(table: "Categories", keyColumn: "Id", keyValue: 1);
    }
}
```

### Programmatic Seeding

```csharp
public class DatabaseSeeder
{
    private readonly ApplicationDbContext _context;
    
    public DatabaseSeeder(ApplicationDbContext context)
    {
        _context = context;
    }
    
    public async Task SeedAsync()
    {
        // Check if already seeded
        if (await _context.Categories.AnyAsync())
        {
            return; // Already seeded
        }

        // Seed categories
        var categories = new List<Category>
        {
            new Category { Name = "Electronics", Slug = "electronics" },
            new Category { Name = "Books", Slug = "books" },
            new Category { Name = "Clothing", Slug = "clothing" }
        };
        
        _context.Categories.AddRange(categories);
        await _context.SaveChangesAsync();

        // Seed products
        var products = new List<Product>
        {
            new Product 
            { 
                Name = "Laptop", 
                Price = 999.99m, 
                CategoryId = categories[0].Id,
                Sku = "ELEC-001"
            },
            new Product 
            { 
                Name = "C# Book", 
                Price = 49.99m, 
                CategoryId = categories[1].Id,
                Sku = "BOOK-001"
            }
        };
        
        _context.Products.AddRange(products);
        await _context.SaveChangesAsync();
    }
}

// Call in Program.cs
using (var scope = app.Services.CreateScope())
{
    var context = scope.ServiceProvider.GetRequiredService<ApplicationDbContext>();
    var seeder = new DatabaseSeeder(context);
    await seeder.SeedAsync();
}
```

---

## Part 3: Migration Rollback and Management (12 minutes)

### Rolling Back Migrations

```bash
# View migration history
dotnet ef migrations list

# Rollback to specific migration
dotnet ef database update PreviousMigrationName

# Rollback all migrations
dotnet ef database update 0

# Remove last migration (if not applied to database)
dotnet ef migrations remove

# Remove multiple unapplied migrations
dotnet ef migrations remove
dotnet ef migrations remove
```

### Handling Migration Conflicts

```csharp
// Scenario: Two developers create migrations simultaneously

// Developer A creates:
// 20260223_AddProductDescription

// Developer B creates:
// 20260223_AddProductCategory

// To resolve:
// 1. Pull latest changes
// 2. Remove your migration: dotnet ef migrations remove
// 3. Update database: dotnet ef database update
// 4. Recreate migration: dotnet ef migrations add YourMigrationName
// Now timestamp will be after the other migration
```

### Migration Scripts for Production

```csharp
public class MigrationService
{
    private readonly ApplicationDbContext _context;
    
    public MigrationService(ApplicationDbContext context)
    {
        _context = context;
    }
    
    // Check pending migrations
    public async Task<List<string>> GetPendingMigrationsAsync()
    {
        var pending = await _context.Database
            .GetPendingMigrationsAsync();
        
        return pending.ToList();
    }
    
    // Check applied migrations
    public async Task<List<string>> GetAppliedMigrationsAsync()
    {
        var applied = await _context.Database
            .GetAppliedMigrationsAsync();
        
        return applied.ToList();
    }
    
    // Apply migrations programmatically
    public async Task ApplyMigrationsAsync()
    {
        var pending = await _context.Database.GetPendingMigrationsAsync();
        
        if (pending.Any())
        {
            Console.WriteLine($"Applying {pending.Count()} migrations...");
            await _context.Database.MigrateAsync();
            Console.WriteLine("Migrations applied successfully.");
        }
        else
        {
            Console.WriteLine("Database is up to date.");
        }
    }
    
    // Safe migration with backup
    public async Task ApplyMigrationsWithBackupAsync(string backupPath)
    {
        try
        {
            // Create backup
            await BackupDatabaseAsync(backupPath);
            
            // Apply migrations
            await _context.Database.MigrateAsync();
            
            Console.WriteLine("Migrations applied successfully.");
        }
        catch (Exception ex)
        {
            Console.WriteLine($"Migration failed: {ex.Message}");
            Console.WriteLine("Restore from backup to rollback.");
            throw;
        }
    }
    
    private async Task BackupDatabaseAsync(string backupPath)
    {
        var sql = $@"
            BACKUP DATABASE [{_context.Database.GetDbConnection().Database}]
            TO DISK = '{backupPath}'
            WITH FORMAT, INIT, NAME = 'Full Backup', SKIP, NOREWIND, NOUNLOAD;
        ";
        
        await _context.Database.ExecuteSqlRawAsync(sql);
    }
}
```

### Idempotent Migrations

```bash
# Generate idempotent script (can run multiple times safely)
dotnet ef migrations script --idempotent --output migration.sql

# The generated script includes:
# - Checks if migration already applied
# - Only applies new migrations
# - Safe for CI/CD pipelines
```

---

## Part 4: Multiple Environments (12 minutes)

### Environment-Specific Configurations

```json
// appsettings.Development.json
{
  "ConnectionStrings": {
    "DefaultConnection": "Server=(localdb)\\mssqllocaldb;Database=MyAppDb_Dev;Trusted_Connection=True"
  },
  "SeedTestData": true
}

// appsettings.Staging.json
{
  "ConnectionStrings": {
    "DefaultConnection": "Server=staging-server;Database=MyAppDb_Staging;User Id=sa;Password=..."
  },
  "SeedTestData": true
}

// appsettings.Production.json
{
  "ConnectionStrings": {
    "DefaultConnection": "Server=prod-server;Database=MyAppDb;User Id=sa;Password=..."
  },
  "SeedTestData": false
}
```

### Environment-Specific Seeding

```csharp
public class EnvironmentSeeder
{
    private readonly ApplicationDbContext _context;
    private readonly IWebHostEnvironment _env;
    private readonly IConfiguration _config;
    
    public EnvironmentSeeder(
        ApplicationDbContext context,
        IWebHostEnvironment env,
        IConfiguration config)
    {
        _context = context;
        _env = env;
        _config = config;
    }
    
    public async Task SeedAsync()
    {
        if (_env.IsDevelopment())
        {
            await SeedDevelopmentDataAsync();
        }
        else if (_env.IsStaging())
        {
            await SeedStagingDataAsync();
        }
        else if (_env.IsProduction())
        {
            await SeedProductionDataAsync();
        }
    }
    
    private async Task SeedDevelopmentDataAsync()
    {
        // Seed with test data
        if (!await _context.Products.AnyAsync())
        {
            var products = Enumerable.Range(1, 100)
                .Select(i => new Product
                {
                    Name = $"Test Product {i}",
                    Price = i * 10m,
                    Sku = $"TEST-{i:000}"
                })
                .ToList();
            
            _context.Products.AddRange(products);
            await _context.SaveChangesAsync();
        }
    }
    
    private async Task SeedStagingDataAsync()
    {
        // Seed with realistic test data
        if (!await _context.Products.AnyAsync())
        {
            // Import from production backup or use realistic data
        }
    }
    
    private async Task SeedProductionDataAsync()
    {
        // Only seed essential reference data
        if (!await _context.Categories.AnyAsync())
        {
            var categories = new[]
            {
                new Category { Name = "Electronics", Slug = "electronics" },
                new Category { Name = "Books", Slug = "books" }
            };
            
            _context.Categories.AddRange(categories);
            await _context.SaveChangesAsync();
        }
    }
}
```

### Multiple Database Providers

```csharp
// Program.cs
var provider = builder.Configuration.GetValue<string>("DatabaseProvider");

if (provider == "SqlServer")
{
    builder.Services.AddDbContext<ApplicationDbContext>(options =>
        options.UseSqlServer(
            builder.Configuration.GetConnectionString("SqlServerConnection")));
}
else if (provider == "PostgreSQL")
{
    builder.Services.AddDbContext<ApplicationDbContext>(options =>
        options.UseNpgsql(
            builder.Configuration.GetConnectionString("PostgreSqlConnection")));
}
else if (provider == "SQLite")
{
    builder.Services.AddDbContext<ApplicationDbContext>(options =>
        options.UseSqlite(
            builder.Configuration.GetConnectionString("SqliteConnection")));
}

// appsettings.json
{
  "DatabaseProvider": "SqlServer",
  "ConnectionStrings": {
    "SqlServerConnection": "Server=...;Database=MyApp;...",
    "PostgreSqlConnection": "Host=...;Database=MyApp;...",
    "SqliteConnection": "Data Source=myapp.db"
  }
}
```

---

## Part 5: Database Initialization Strategies (12 minutes)

### Ensure Created vs Migrate

```csharp
public class DatabaseInitializer
{
    private readonly ApplicationDbContext _context;
    
    public DatabaseInitializer(ApplicationDbContext context)
    {
        _context = context;
    }
    
    // EnsureCreated: Creates database schema without migrations
    // ⚠️ Use only for testing, not production!
    public async Task EnsureCreatedAsync()
    {
        await _context.Database.EnsureCreatedAsync();
        // Creates database and schema based on current model
        // Ignores migrations
        // Cannot update schema later with migrations
    }
    
    // Migrate: Applies all pending migrations
    // ✅ Use for production
    public async Task MigrateAsync()
    {
        await _context.Database.MigrateAsync();
        // Applies all pending migrations
        // Can update schema incrementally
        // Supports rollback
    }
    
    // EnsureDeleted: Drops database
    // ⚠️ Use only for testing!
    public async Task EnsureDeletedAsync()
    {
        await _context.Database.EnsureDeletedAsync();
    }
    
    // Check if database exists
    public async Task<bool> CanConnectAsync()
    {
        return await _context.Database.CanConnectAsync();
    }
}
```

### Startup Initialization

```csharp
// Program.cs - Simple approach
using (var scope = app.Services.CreateScope())
{
    var context = scope.ServiceProvider.GetRequiredService<ApplicationDbContext>();
    
    // Apply migrations
    await context.Database.MigrateAsync();
    
    // Seed data
    var seeder = new DatabaseSeeder(context);
    await seeder.SeedAsync();
}

// Program.cs - With error handling
using (var scope = app.Services.CreateScope())
{
    var services = scope.ServiceProvider;
    var logger = services.GetRequiredService<ILogger<Program>>();
    
    try
    {
        var context = services.GetRequiredService<ApplicationDbContext>();
        
        logger.LogInformation("Applying migrations...");
        await context.Database.MigrateAsync();
        logger.LogInformation("Migrations applied successfully.");
        
        logger.LogInformation("Seeding database...");
        var seeder = new DatabaseSeeder(context);
        await seeder.SeedAsync();
        logger.LogInformation("Database seeded successfully.");
    }
    catch (Exception ex)
    {
        logger.LogError(ex, "An error occurred while initializing the database.");
        throw;
    }
}
```

### Custom Initialization Service

```csharp
public interface IDatabaseInitializer
{
    Task InitializeAsync();
    Task<DatabaseStatus> GetStatusAsync();
}

public class DatabaseInitializer : IDatabaseInitializer
{
    private readonly ApplicationDbContext _context;
    private readonly ILogger<DatabaseInitializer> _logger;
    private readonly IWebHostEnvironment _env;
    
    public DatabaseInitializer(
        ApplicationDbContext context,
        ILogger<DatabaseInitializer> logger,
        IWebHostEnvironment env)
    {
        _context = context;
        _logger = logger;
        _env = env;
    }
    
    public async Task InitializeAsync()
    {
        try
        {
            // Check connection
            if (!await _context.Database.CanConnectAsync())
            {
                _logger.LogWarning("Cannot connect to database. Creating...");
                
                if (_env.IsDevelopment())
                {
                    await _context.Database.EnsureCreatedAsync();
                }
                else
                {
                    throw new Exception("Database does not exist in production!");
                }
            }
            
            // Apply migrations
            var pending = await _context.Database.GetPendingMigrationsAsync();
            if (pending.Any())
            {
                _logger.LogInformation(
                    $"Applying {pending.Count()} pending migrations...");
                await _context.Database.MigrateAsync();
                _logger.LogInformation("Migrations applied successfully.");
            }
            
            // Seed data
            await SeedDataAsync();
        }
        catch (Exception ex)
        {
            _logger.LogError(ex, "Database initialization failed.");
            throw;
        }
    }
    
    public async Task<DatabaseStatus> GetStatusAsync()
    {
        var status = new DatabaseStatus();
        
        status.CanConnect = await _context.Database.CanConnectAsync();
        
        if (status.CanConnect)
        {
            var applied = await _context.Database.GetAppliedMigrationsAsync();
            var pending = await _context.Database.GetPendingMigrationsAsync();
            
            status.AppliedMigrations = applied.ToList();
            status.PendingMigrations = pending.ToList();
            status.IsUpToDate = !pending.Any();
        }
        
        return status;
    }
    
    private async Task SeedDataAsync()
    {
        if (!await _context.Categories.AnyAsync())
        {
            _logger.LogInformation("Seeding initial data...");
            // Seed logic here
            _logger.LogInformation("Initial data seeded.");
        }
    }
}

public class DatabaseStatus
{
    public bool CanConnect { get; set; }
    public bool IsUpToDate { get; set; }
    public List<string> AppliedMigrations { get; set; } = new();
    public List<string> PendingMigrations { get; set; } = new();
}

// Register service
builder.Services.AddScoped<IDatabaseInitializer, DatabaseInitializer>();

// Use in Program.cs
using (var scope = app.Services.CreateScope())
{
    var initializer = scope.ServiceProvider
        .GetRequiredService<IDatabaseInitializer>();
    await initializer.InitializeAsync();
}
```

---

## Summary

### Key Takeaways

1. **Migrations**: Version control for database schema, applied incrementally
2. **Seeding**: HasData for simple data, programmatic for complex scenarios
3. **Rollback**: Use `dotnet ef database update [migration-name]` to rollback
4. **Environments**: Different connection strings and seeding strategies per environment
5. **Initialization**: Use Migrate() in production, EnsureCreated() only for testing

### Migration Best Practices

| Practice | Recommendation |
|----------|----------------|
| **Naming** | Use descriptive names: AddProductTable, UpdateUserEmail |
| **Review** | Always review generated migration before applying |
| **Testing** | Test migrations on copy of production data |
| **Rollback** | Write Down() method for every migration |
| **Production** | Use idempotent scripts in CI/CD |
| **Conflicts** | Coordinate with team, resolve timestamp conflicts |

### Next Steps

Tomorrow we'll cover:
- Repository pattern with EF Core
- Unit of Work pattern
- Specification pattern
- Query objects
- EF Core best practices and common pitfalls
